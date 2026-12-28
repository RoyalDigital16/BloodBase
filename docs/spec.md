# Spécification Technique — BloodBase

## 1. Architecture logicielle et modules Blood

BloodBase est structuré en modules sous le namespace `bloodbase` en s'appuyant sur les services/couches Blood (`service`, `layer`, `provide`) afin de séparer le cœur métier de l'infrastructure (SQLite, disque, réseau, horloge).

```text
bloodbase/
├── package.blood          # Dépendances: http, sql, sql.sqlite, jwt (+ verify en test)
├── main.blood             # Bootstrap CLI, chargement config, migrations, http.serve
├── config/
│   └── config.blood       # Config serveur (port, db_path, storage_dir, jwt_secret, keys)
├── core/
│   ├── errors.blood       # Erreurs typées (BbError) + mapping HTTP
│   ├── schema.blood       # Définition des collections, colonnes, types & validation
│   └── policy.blood       # AuthContext, PolicyRule, moteur d'évaluation RLS (fail-closed)
├── db/
│   ├── migrate.blood      # Création tables système (_bb_*) et tables utilisateur
│   ├── query.blood        # Constructeur de requêtes paramétrées SQL + filtres/tri/pagination
│   └── changelog.blood    # Enregistrement atomique des mutations dans _bb_changelog
├── auth/
│   ├── password.blood     # Service PasswordHasher (sel aléatoire + hash)
│   ├── token.blood        # Service TokenProvider (JWT via pkg/jwt)
│   └── middleware.blood   # Extraction Bearer JWT / X-Api-Key -> AuthContext
├── sync/
│   ├── hub.blood          # Broker pub/sub en mémoire (Shared<Mutex<...>>) + abonnés
│   ├── sse.blood          # Flux Server-Sent Events (/api/v1/sync/stream)
│   └── ws.blood           # Upgrade WebSocket RFC 6455 & boucle messages (/api/v1/sync/ws)
├── storage/
│   └── buckets.blood      # Gestion fichiers (Fs / MemFs) + métadonnées _bb_storage_objects
└── api/
    ├── router.blood       # Couche http.App routant /health, /auth, /collections, /sync, /storage
    ├── collections.blood  # Handlers CRUD REST génériques
    ├── auth_handlers.blood# Handlers signup / login / me
    └── admin_handlers.blood# Handlers /admin/schema, /admin/stats
```

---

## 2. Schéma base de données interne (SQLite)

### Tables système
1. **`_bb_users`**
   - `id TEXT PRIMARY KEY` (UUID/ID aléatoire)
   - `email TEXT NOT NULL UNIQUE`
   - `password_hash TEXT NOT NULL` (format `salt_hex:hash_hex`)
   - `role TEXT NOT NULL DEFAULT 'authenticated'`
   - `created_at INTEGER NOT NULL`
2. **`_bb_api_keys`**
   - `id TEXT PRIMARY KEY`
   - `name TEXT NOT NULL`
   - `key_hash TEXT NOT NULL UNIQUE`
   - `role TEXT NOT NULL` (`anon` | `service_role`)
   - `created_at INTEGER NOT NULL`
3. **`_bb_changelog`** (source de vérité pour le Live Sync)
   - `seq INTEGER PRIMARY KEY AUTOINCREMENT`
   - `table_name TEXT NOT NULL`
   - `op TEXT NOT NULL` (`INSERT` | `UPDATE` | `DELETE`)
   - `row_id TEXT NOT NULL`
   - `row_json TEXT` (JSON complet de la ligne pour `INSERT`/`UPDATE`, `NULL` pour `DELETE`)
   - `owner_id TEXT` (extrait si présent pour filtrage rapide)
   - `created_at INTEGER NOT NULL`
4. **`_bb_storage_objects`**
   - `id TEXT PRIMARY KEY`
   - `bucket TEXT NOT NULL`
   - `object_key TEXT NOT NULL`
   - `owner_id TEXT`
   - `content_type TEXT NOT NULL`
   - `size_bytes INTEGER NOT NULL`
   - `created_at INTEGER NOT NULL`
   - `UNIQUE(bucket, object_key)`

---

## 3. Schéma déclaratif des collections & Politiques (RLS)

### 3.1 Définition d'une collection (`bloodbase.json` ou API/code)
```json
{
  "collections": [
    {
      "name": "todos",
      "columns": [
        { "name": "title", "type": "text", "required": true },
        { "name": "done", "type": "bool", "default": false },
        { "name": "owner_id", "type": "text", "required": true }
      ],
      "policies": {
        "read": "authenticated",
        "insert": "owner:owner_id",
        "update": "owner:owner_id",
        "delete": "owner:owner_id"
      }
    }
  ]
}
```
Chaque table utilisateur reçoit automatiquement `id TEXT PRIMARY KEY`, `created_at INTEGER NOT NULL`, `updated_at INTEGER NOT NULL`.

### 3.2 Modèle de sécurité (*fail-closed*)
```blood
@derive(Eq, Show)
pub enum PolicyRule {
    Deny,
    Public,
    Authenticated,
    Owner(str),       // nom de la colonne propriétaire (ex: "owner_id")
    Role(str),        // rôle requis (ex: "admin")
}
```
- **Règle par défaut :** si une opération n'a pas de politique définie, elle vaut `.Deny` (`403 Forbidden`).
- **Bypass `service_role` :** les requêtes authentifiées avec `role == "service_role"` contournent les politiques RLS.
- **Injection SQL impossible :** les noms de tables/colonnes sont validés contre le schéma chargé (liste blanche alphanumérique), et toutes les valeurs passent par des paramètres SQL liés (`sql.text`, `sql.int`, etc.).

---

## 4. Spécification des API HTTP & Sync

### 4.1 Authentification & En-têtes
- `Authorization: Bearer <jwt>` → résout `AuthContext { user_id: Some(id), role }`
- `X-Api-Key: <key>` → résout `anon` ou `service_role`
- Sans en-tête → `AuthContext { user_id: None, role: "anon" }`

### 4.2 Endpoints REST

| Méthode | Chemin | Description | Codes retour |
|---|---|---|---|
| `GET` | `/health` | Statut serveur + ping SQLite | `200`, `500` |
| `POST` | `/api/v1/auth/signup` | Création compte `{ email, password }` → `{ token, user }` | `201`, `400`, `409`, `422` |
| `POST` | `/api/v1/auth/login` | Connexion `{ email, password }` → `{ token, user }` | `200`, `401`, `422` |
| `GET` | `/api/v1/auth/me` | Profil utilisateur courant | `200`, `401` |
| `GET` | `/api/v1/collections/{table}` | Liste paginée (`?limit=50&offset=0&order=created_at.desc&col=eq.val`) | `200`, `400`, `403`, `404` |
| `GET` | `/api/v1/collections/{table}/{id}` | Lecture d'une ligne par ID | `200`, `403`, `404` |
| `POST` | `/api/v1/collections/{table}` | Insertion d'une ligne (JSON) | `201`, `400`, `403`, `422` |
| `PATCH` | `/api/v1/collections/{table}/{id}` | Mise à jour partielle | `200`, `400`, `403`, `404`, `422` |
| `DELETE` | `/api/v1/collections/{table}/{id}` | Suppression d'une ligne | `200`, `403`, `404` |
| `POST` | `/api/v1/storage/{bucket}` | Upload fichier (`X-Object-Key` ou query `?key=...`) | `201`, `400`, `403`, `413` |
| `GET` | `/api/v1/storage/{bucket}/{key}` | Téléchargement fichier | `200`, `403`, `404` |
| `DELETE` | `/api/v1/storage/{bucket}/{key}` | Suppression fichier | `200`, `403`, `404` |
| `GET` | `/api/v1/admin/schema` | Introspection schéma (nécessite `service_role` ou `admin`) | `200`, `401`, `403` |

### 4.3 Protocole Live Sync (SSE & WebSocket)
- **SSE :** `GET /api/v1/sync/stream?table=todos&since=0`
  - Envoie d'abord les événements manqués depuis `_bb_changelog WHERE seq > since` (filtrés par la politique `read` de l'utilisateur).
  - Puis pousse les nouveaux événements en temps réel au format :
    ```text
    id: 42
    event: change
    data: {"seq":42,"table":"todos","op":"INSERT","row_id":"...","row":{...}}
    ```
- **WebSocket :** `GET /api/v1/sync/ws`
  - Upgrade RFC 6455 via `http.write_websocket_upgrade`.
  - Messages client → serveur :
    - `{"type":"subscribe","table":"todos","since":42}`
    - `{"type":"unsubscribe","table":"todos"}`
    - `{"type":"ping"}`
  - Messages serveur → client :
    - `{"type":"ready","seq":42}`
    - `{"type":"change","seq":43,"table":"todos","op":"UPDATE","row_id":"...","row":{...}}`
    - `{"type":"error","code":"forbidden","message":"..."}`

---

## 5. Format des erreurs JSON

Toutes les erreurs API retournent un objet uniforme :
```json
{
  "error": {
    "code": "forbidden",
    "message": "Read access denied by table policy"
  }
}
```

---

## 6. Stratégie de test et vérification

1. **Tests unitaires & intégration rapide (en mémoire)** :
   - `provide { sql.sqlite.Memory, MemFs, http.Call.Loopback, ... }` pour exécuter tous les tests HTTP + SQL + Storage sans disque ni socket réseau.
2. **Tests par propriétés (`pkg/verify`)** :
   - Invariant RLS : aucun utilisateur non-propriétaire ne peut lire/modifier/supprimer une ligne protégée par `Owner(col)`.
   - Invariant Sync : pour toute séquence d'opérations `INSERT`/`UPDATE`/`DELETE`, un client se reconnectant avec `since = k` reçoit exactement les événements `seq > k` autorisés par sa politique `read`.
   - Invariant Constructeur SQL : aucune chaîne de filtre utilisateur ne peut produire une requête non paramétrée ou accéder à une colonne hors schéma.
3. **Portes de qualité** :
   - `blood test` pendant le développement
   - `blood check` + `blood lint` + `blood build` avant chaque jalon.
