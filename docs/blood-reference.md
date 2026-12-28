# Référence Blood (apprise via Context7 `/anomalyco/blood`)

> Document de référence interne pour développer **BloodBase** en Blood (`v0.0.25`).
> En complément : `.agents/skills/blood/SKILL.md`, `blood guide <topic>`, `blood guide std`.

---

## 1. Philosophie et règles fondamentales

- **Zéro `unsafe` en code applicatif** : sécurité mémoire vérifiée à la compilation sans garbage collector ni annotations de lifetimes (`'a`).
- **Effets et erreurs explicites** : chaque fonction déclare les services utilisés (`needs { ... }`) et ses erreurs possibles (`fails { ... }`).
- **Pas d'imports implicites** : seul `@prelude` (`Vec`, `Option`, `Result`, `Map`, `Ordering`, `NotFound`) est disponible sans préfixe ; utiliser les chemins complets (`std.sys.Stdio`, `std.json.encode`, etc.).
- **Boucle de dev** : `blood test` (rapide, incrémental), puis avant de terminer `blood check`, `blood lint` et `blood build`.

---

## 2. Syntaxe de base, types et pattern matching

### Déclarations et visibilité
- `pub` exporte, `priv` cache. Pas de point-virgule final requis.
- Commentaires : `//` et `///` uniquement (pas de `/* */`).
- Variables mutables par défaut : `let x: u64 = 0` puis `x += 1` (ne jamais écrire `let mut`).
- Littéraux et conversions : pas de `as`, utiliser `.to_u64()`, `.to_i64()`, etc. Annoter les littéraux ambigus (`5u64`).

```blood
namespace app.models

@derive(Copy, Eq)
pub enum Role {
    Anon,
    User,
    Admin,
}

@derive(std.Json, Eq, Show)
pub struct Record {
    pub id: i64,
    pub owner_id: str,
    pub active: bool = true,
}

pub fn Record.is_owned_by(r: Record, user_id: str) -> bool {
    r.owner_id == user_id
}
```

### Enums, `Option<T>` et `Result<T, E>`
- Variantes positionnelles ou mono-champ : `.Some(x)`, `.None`, `.Ok(x)`, `.Err(e)`, `.Paid(ts)`.
- Variantes multi-champs nommées : `.Note { tag: "ok", score: 1 }`.
- Unwraps / matching :
  - `o ?? fallback`
  - `let .Some(v) = o else { return }`
  - `if x is .Some(v) { ... }`
  - `match val { .Anon => 0, .User => 1, .Admin => 2 }`

### Boucles et closures
- Boucle avec état : `loop (i: u64 = 0) { if i >= n { break } ... continue(i + 1) }`
- Itération :
  - `for x in xs` (emprunt lecture)
  - `for x in mut xs` (modification en place)
  - `for x in move xs` (consomme le `Vec`)
  - `for i in 0..n` ou `1..=n`
- Closures (second-class, inline) : `xs.filter { x => x.active }` ou `retry() { refresh() }`.

### Traits et génériques
```blood
pub trait HttpStatus {
    fn http_status() -> u16;
}
```
- `<T>` sur `fn`/`impl`/`trait` implique `Discard` (utiliser `<T: ?Discard>` pour accepter les types linéaires).
- `@derive(...)` pour `Copy`, `Eq`, `Ord`, `Show`, `std.Json`, `sql.Row`. Ne jamais dériver `Clone`.

---

## 3. Modèle d'ownership et mémoire (Zero-RC)

- **Propriétaire (Owner)** : libère la mémoire en fin de portée. `.clone()` duplique un propriétaire ; `.to_owned()` convertit une `view` en propriétaire.
- **Vue (`view`)** : emprunt en lecture seule (`view str`, `view T`, slice `s[a..b]`). Ne peut pas survivre à son propriétaire ni être mutée tant qu'une vue est active (`change_under_view`).
- **Passage de paramètres** :
  - `fn f(x: T)` : emprunt en lecture par défaut.
  - `fn f(mut x: T)` : appel `f(mut x)` (sauf appel en point `v.push(x)` où `mut` est automatique).
  - `fn f(move x: T)` : transfert de propriété, appel `f(move x)`.
- **Types linéaires** : `linear struct` / `linear enum` doivent être consommés exactement une fois (idéal pour handles, transactions, `Task<T, E>`).
- **Optimisations anti-clones** :
  - Préférer `v.get_view(i)` / `m.get_view_str(k)` à `.get()` (qui clone).
  - Préférer `v.retain { ... }` à `filter`, `append_move` à `append_cloned`.
  - Utiliser `std.SecureMap<K, V>` pour les maps exposées à des clés réseau (protection HashDoS).

---

## 4. Effets typés, services et gestion d'erreurs

### Signature
L'ordre est strict : `fn nom(args) -> Retour needs { Services } fails { Erreurs }`

```blood
fn get_user(id: str) -> User
    needs { sql.Db, std.sys.Clock }
    fails { sql.Error, std.NotFound }
```

### Opérateurs d'erreur
- `fail .NotFound` ou `fail BadInput { msg: "invalid" }` : lève une erreur déclarée dans `fails`.
- `?` : propage l'erreur à l'appelant.
- `expr ?? alt` : valeur de repli si `.None` ou erreur.
- `expr catch { E { .. } => fallback, _ => ? }` : intercepte une erreur typée.
- `defer { ... }` / `errdefer { ... }` : nettoyage déterministe en sortie de bloc.

### Injection de dépendances (`service` / `layer` / `provide`)
- `service S { fn op(...) -> ... }` définit une interface de capacité.
- `layer L: S { ... }` fournit une implémentation (ex: prod vs mémoire pour les tests).
- `provide { Layer1, Layer2 } { ... }` active les couches dans une portée lexicale.

---

## 5. Concurrence structurée (`Tasks`)

- `scope { ... }` ou `scope(max_concurrency = N) { ... }` garantit que toutes les tâches lancées se terminent avant la sortie du bloc.
- `let t = fork { ... }` lance une tâche et retourne un `Task<T, E>` linéaire (`Task.join(move t)`, `Task.join_ok(move t)`, `Task.cancel(move t)`).
- Couche native multi-thread : `provide { std.tasks.PoolTasks } { ... }` (work-stealing pool).
- Synchronisation : `std.sync.Shared<std.sync.Mutex<T>>` avec `std.sync.Shared.with_mutex(...)`, canaux (`Channel<T>` / `Sink<T>`), `WaitFlag`.

---

## 6. Packages clés pour BloodBase

### Manifeste (`package.blood`)
```blood
Package {
    name: "bloodbase"
    version: "0.1.0"
    entry: "bloodbase.main"
    deps: [
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "sql", source: .Blood }
        Dep { name: "sql.sqlite", source: .Blood, caps: [.Fs, .Clock] }
        Dep { name: "jwt", source: .Blood }
    ]
    test_deps: [
        Dep { name: "verify", source: .Blood }
    ]
    grants: [
        Grant { via: ["http", "schedule"], caps: [.Clock] }
    ]
}
```
Commandes : `blood pkg add <nom>`, `blood pkg lock`.

### HTTP & WebSocket (`pkg/http`)
- **Mode déclaratif** (`@derive(http.Api)` sur un `service`) : génère routeur serveur (`Service.Http.App`) + client typé (`Service.Http.Client`) testable sans socket via `http.Call.Loopback`.
  - Mapping automatique des erreurs : `std.NotFound` → 404, `std.Malformed` / `std.Overflow` → 400, `std.sys.IoError` → 500, JSON invalide → 422.
- **Mode bas niveau** (`layer MyApp: http.App`) : contrôle total des routes (`RouterBuilder.add(.Get, "/path/{id}", route_id)`) et des réponses (`http.Response`), incluant SSE et WebSocket (`http.write_websocket_upgrade`).
- `http.serve(port)?` démarre le serveur HTTP/1.1.

### Base de données (`pkg/sql` & `pkg/sql.sqlite`)
```blood
@derive(sql.Row)
pub struct Item { pub id: i64, pub name: str }

provide { std.sys.Clock.Live, sql.sqlite.Memory } {
    sql.exec_script("CREATE TABLE items(id INTEGER PRIMARY KEY, name TEXT NOT NULL)")?
    let name = "alpha"
    let created = sql"INSERT INTO items(name) VALUES($name) RETURNING id, name".returning_one<Item>()?
    let found = sql"SELECT id, name FROM items WHERE id = ${created.id}".query_one<Item>()?
}
```
- Requêtes paramétrées sécurisées via interpolation `sql"..."` ou paramètres explicites (`sql.text(...)`, `sql.int(...)`).
- Couche mémoire `sql.sqlite.Memory` idéale pour des tests unitaires ultra-rapides sans I/O disque.

### JSON (`std.json`)
- `@derive(std.Json)` sur structs et enums avec attributs (`rename`, `rename_all`, `omit_empty`, `default`, `flatten`, `raw`, `tag`, `deny_unknown_fields`).
- `std.json.encode<T>(val)` et `std.json.decode<T>(text)?` (erreur `std.json.Bad`).
- Navigation dynamique sans schéma fixe via `std.json.Value` et `std.json.Cursor`.

### Auth & Crypto (`pkg/jwt`, `std.crypto`)
- `pkg/jwt` : signature/vérification JWT/JWS (HMAC-SHA256/384/512, Ed25519) en Blood pur (`caps: []`).
- **Avertissement pré-alpha** : `pkg/jwt` et `std.crypto` sont non audités ; documenter clairement les limites et isoler la couche auth derrière un `service` pour faciliter le remplacement/durcissement.

### Tests et Vérification (`test` + `pkg/verify`)
- `test "nom" { ... }` avec `provide { ... }` pour injecter des couches en mémoire (`MemFs`, `sql.sqlite.Memory`, `http.Call.Loopback`).
- `verify.property(seed:, trials:) { mut t => ... }` : property-based testing avec shrinking automatique et rejeu déterministe (`--replay`).
- `verify.compare` : tests différentiels contre une implémentation de référence.

---

## 7. Pièges courants à éviter

1. `untyped_literal` : typer les entiers (`let n: u64 = 0`, `1u64`).
2. `std.u64.MAX` (point `.`, jamais `::`).
3. `"hi $name (${u.age + 1})"` pour l'interpolation (pas de `+` sur `str`, utiliser `s.push(other)`).
4. `s[a..b]` piège `utf8_boundary` si l'index coupe un caractère UTF-8 : valider avec `std.bytes.validate_utf8` ou `floor_char_boundary`.
5. `for x in vec` emprunte ; utiliser `std.Vec.take` / `std.Vec.replace` plutôt que `move v[i]`.
6. Toujours utiliser `std.SecureMap` pour les dictionnaires alimentés par des entrées externes.
