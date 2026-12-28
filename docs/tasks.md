# Plan de développement — Tâches et sous-tâches (BloodBase)

Chaque phase doit passer `blood test`, `blood check` et `blood lint` avant de passer à la suivante.

---

## Phase 1 : Socle, Configuration & Erreurs
- [x] **1.1 Dépendances et manifeste**
  - [x] Ajouter `http`, `sql`, `sql.sqlite`, `jwt` et `verify` (`test_deps`) dans `package.blood` via `blood pkg add` et `blood pkg lock`
  - [x] Configurer les `caps` et `grants` minimales dans `package.blood`
- [x] **1.2 Configuration (`config/config.blood`)**
  - [x] Définir la struct `Config` (`host`, `port`, `db_path`, `storage_dir`, `jwt_secret`, `schema_path`) avec `@derive(std.Json)`
  - [x] Implémenter le chargement depuis `bloodbase.json` + surcharge par variables d'environnement (`BLOODBASE_PORT`, `BLOODBASE_DB`, `BLOODBASE_SECRET`)
  - [x] Tests unitaires de parsing et valeurs par défaut
- [x] **1.3 Erreurs typées (`core/errors.blood`)**
  - [x] Définir `BbError` (`BadRequest`, `Unauthorized`, `Forbidden`, `NotFound`, `Conflict`, `Unprocessable`, `Internal`)
  - [x] Implémenter la conversion `BbError -> http.Response` JSON standardisée

## Phase 2 : Schéma déclaratif, SQLite & Migrations
- [x] **2.1 Modèle de schéma (`core/schema.blood`)**
  - [x] Définir `ColumnType` (`Text`, `Int`, `Float`, `Bool`, `Timestamp`, `Json`), `ColumnDef`, `CollectionDef`, `SchemaDef`
  - [x] Valider les identifiants (tables/colonnes alphanumériques + `_`, rejet des noms réservés `_bb_*`)
  - [x] Tests unitaires + test `verify.property` sur le validateur d'identifiants
- [x] **2.2 Migrations système et applicatives (`db/migrate.blood`)**
  - [x] Créer les tables `_bb_users`, `_bb_api_keys`, `_bb_changelog`, `_bb_storage_objects`
  - [x] Générer et exécuter les `CREATE TABLE IF NOT EXISTS` pour chaque collection du schéma
  - [x] Tests d'idempotence sur `sql.sqlite.Memory`

## Phase 3 : Moteur de politiques (RLS léger) & Auth
- [x] **3.1 Contexte d'authentification et politiques (`core/policy.blood`)**
  - [x] Définir `AuthContext { user_id: Option<str>, role: str }` et `PolicyRule` (`Deny`, `Public`, `Authenticated`, `Owner(str)`, `Role(str)`)
  - [x] Implémenter `can_insert`, `can_update`, `can_delete` et `read_filter_sql` (fail-closed par défaut, bypass `service_role`)
  - [x] Tests unitaires et propriété `verify.property` vérifiant l'isolation entre utilisateurs
- [x] **3.2 Service Auth, JWT & Passkeys (`auth/password.blood`, `auth/token.blood`, `auth/middleware.blood`, `auth/passkey.blood`, `auth/handlers.blood`)**
  - [x] Hashage Argon2id + sel aléatoire + vérification temps constant (`ct_eq`)
  - [x] Émission et vérification JWT HS256 via `pkg/jwt`
  - [x] Middleware HTTP : extraction `Authorization: Bearer` et `X-Api-Key`
  - [x] Handlers `/api/v1/auth/signup`, `/api/v1/auth/login`, `/api/v1/auth/me`
  - [x] Gestion des **Passkeys** (WebAuthn Ed25519 / COSE `-8` EdDSA : challenges à usage unique, vérification `rpIdHash`, flag `UP`, `sign_count` et signature `ed25519_verify_bytes`)
  - [x] Tests d'intégration auth + passkeys sur `sql.sqlite.Memory` + `http.call`

## Phase 4 : API REST CRUD & Changelog
- [x] **4.1 Constructeur de requêtes sécurisé (`db/query.blood`)**
  - [x] Parser les query params (`limit`, `offset`, `order`, filtres `eq`, `neq`, `gt`, `lt`, `like`) avec validation stricte contre le schéma
  - [x] Exécuter `SELECT`, `INSERT`, `UPDATE`, `DELETE` paramétrés avec application des filtres RLS
- [x] **4.2 Journal des changements (`db/changelog.blood`)**
  - [x] Enregistrer chaque `INSERT`/`UPDATE`/`DELETE` dans `_bb_changelog` dans la même transaction SQLite
  - [x] Retourner le `seq` généré pour notifier le hub temps réel
- [x] **4.3 Handlers REST (`api/collections.blood`, `api/router.blood`)**
  - [x] Connecter `/health` et `/api/v1/collections/{table}` (`GET`, `GET /{id}`, `POST`, `PATCH /{id}`, `DELETE /{id}`)
  - [x] Validation des payloads JSON entrants contre les colonnes du schéma
  - [x] Tests CRUD complets avec politiques `Public`, `Authenticated`, `Owner`, `Deny`

## Phase 5 : Live Sync (SSE & WebSocket)
- [x] **5.1 Hub de diffusion (`sync/hub.blood`)**
  - [x] Gérer la liste des abonnés par table (`Shared<Mutex<...>>`) avec canaux de notification
  - [x] Publier les événements `{ seq, table, op, row_id, row_json, owner_id }` après commit
- [x] **5.2 Rattrapage par curseur & SSE (`sync/sse.blood`)**
  - [x] Implémenter `GET /api/v1/sync/stream?table=...&since=...`
  - [x] Rejouer `_bb_changelog WHERE seq > since` filtré par politique `read` avant de streamer le direct
- [x] **5.3 WebSocket Sync (`sync/ws.blood`)**
  - [x] Implémenter `GET /api/v1/sync/ws` avec `http.write_websocket_upgrade`
  - [x] Gérer `subscribe`, `unsubscribe`, `ping` et filtrage RLS par client
  - [x] Tests `verify.property` sur la continuité du curseur `since` sans perte ni fuite RLS

## Phase 6 : Stockage de fichiers (Storage)
- [x] **6.1 Buckets & métadonnées (`storage/buckets.blood`)**
  - [x] Configurer les buckets autorisés et leurs politiques (`read`, `insert`, `delete`)
  - [x] Écrire/lire/supprimer les fichiers via `std.sys.Fs` (testable avec `MemFs`), en évitant tout *path traversal* (`..`)
  - [x] Synchroniser les métadonnées dans `_bb_storage_objects`
- [x] **6.2 Endpoints Storage**
  - [x] `POST /api/v1/storage/{bucket}`, `GET /api/v1/storage/{bucket}/{key}`, `DELETE /api/v1/storage/{bucket}/{key}`
  - [x] Tests unitaires et sécurité (rejet path traversal, vérification RLS)

## Phase 7 : Administration, Documentation finale & Release
- [x] **7.1 Endpoints Admin (`api/admin_handlers.blood`)**
  - [x] `GET /api/v1/admin/schema` et `GET /api/v1/admin/stats` (réservés `service_role` / `admin`)
- [x] **7.2 Finition & Benchmark**
  - [x] Exemple complet d'application (`examples/todos/`) avec `bloodbase.json`
  - [x] Mise à jour du `README.md` racine avec guide de démarrage rapide
  - [x] Vérification finale : `blood check`, `blood lint`, `blood test`, `blood build --release`
