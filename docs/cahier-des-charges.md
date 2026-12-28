# Cahier des Charges — BloodBase

## 1. Vision et objectif du projet

**BloodBase** est un Backend-as-a-Service (BaaS) léger, open-source et auto-hébergeable, écrit entièrement en **Blood**.
Il combine la simplicité d'un **serveur mono-binaire sur un seul port avec SQLite** (inspiré de *Pylon*) et le modèle **API REST + Auth + Row-Level Security + Realtime + Storage** (inspiré de *Supabase*), sans la lourdeur d'une stack multi-services ni d'un runtime JavaScript.

### Objectifs principaux
1. **Zéro configuration au démarrage** : lancer `blood run` (ou le binaire compilé) démarre immédiatement l'API REST, l'Auth, le Live Sync et le Storage sur un seul port avec un fichier SQLite local.
2. **Sécurité par défaut (*fail-closed*)** : aucune table ni aucun bucket n'est accessible publiquement sans politique explicite.
3. **Temps réel simple et fiable** : synchronisation des changements via WebSocket et SSE avec reprise par curseur, respectant strictement les droits de lecture de chaque utilisateur.
4. **Haute fiabilité via Blood** : zéro `unsafe`, gestion explicite des erreurs (`fails`), injection de capacités (`needs` / `provide`) et vérification par tests unitaires + *property-based testing* (`pkg/verify`).

---

## 2. Périmètre fonctionnel (MVP / v1)

### 2.1 Gestion de schéma et base de données (Core DB)
- Définition déclarative des collections/tables (types : `text`, `int`, `float`, `bool`, `timestamp`, `json`).
- Création et migration idempotente des tables SQLite au démarrage.
- Journal interne des changements (*change log* séquentiel avec `seq`, `table`, `op`, `row_id`, `payload`, `ts`) alimentant le moteur de synchronisation temps réel.

### 2.2 API REST CRUD automatique
- Endpoints REST génériques par collection (`/api/v1/collections/{table}`) :
  - `GET` (liste avec filtres basiques, tri, limite/offset)
  - `GET /{id}` (lecture par ID)
  - `POST` (création)
  - `PATCH /{id}` (mise à jour partielle)
  - `DELETE /{id}` (suppression)
- Réponses JSON standardisées et codes HTTP cohérents (`200`, `201`, `400`, `401`, `403`, `404`, `422`, `500`).

### 2.3 Moteur de politiques d'accès (RLS léger)
- Politiques configurables par table et par action (`read`, `insert`, `update`, `delete`).
- Règles supportées en v1 :
  - `deny` (défaut absolu)
  - `public` (ouvert à tous, y compris `anon`)
  - `authenticated` (tout utilisateur connecté)
  - `owner(field)` (l'utilisateur authentifié correspond au champ `field` de la ligne, ex. `owner_id`)
  - `role(name)` (utilisateur ayant un rôle donné, ex. `admin`)
- Application des filtres de lecture directement dans les requêtes SQL et vérification avant écriture/suppression.

### 2.4 Authentification et identité
- Inscription (`POST /api/v1/auth/signup`), connexion (`POST /api/v1/auth/login`), profil (`GET /api/v1/auth/me`).
- Hashage sécurisé des mots de passe avec sel aléatoire par utilisateur.
- Émission et vérification de JWT (`pkg/jwt`) pour les sessions utilisateurs.
- Support des **API Keys** (clé publique `anon` et clé `service_role` admin pour les accès serveur-à-serveur).

### 2.5 Live Sync (Temps réel)
- Flux **SSE** (`GET /api/v1/sync/stream`) et **WebSocket** (`GET /api/v1/sync/ws`).
- Abonnement à une ou plusieurs tables avec paramètre `since=<seq>` pour rattraper les événements manqués.
- Filtrage temps réel : chaque événement poussé est vérifié contre la politique `read` du client connecté (un utilisateur ne reçoit jamais une ligne qu'il n'a pas le droit de lire).

### 2.6 Stockage de fichiers (Storage)
- Gestion de buckets locaux configurés.
- Endpoints : upload (`POST /api/v1/storage/{bucket}`), téléchargement (`GET /api/v1/storage/{bucket}/{key}`), suppression (`DELETE /api/v1/storage/{bucket}/{key}`).
- Métadonnées stockées en SQLite (taille, content-type, propriétaire) et protégées par les mêmes règles RLS (`owner`, `public`, `authenticated`).

### 2.7 Observabilité et Administration
- `GET /health` : état du serveur, version, état de la base SQLite.
- Endpoints admin protégés par clé `service_role` ou rôle `admin` (inspection des tables, statistiques basiques).

---

## 3. Contraintes techniques et non-fonctionnelles

1. **Langage & Toolchain** : Blood (`v0.0.25+`), zéro bloc `unsafe`, pas de FFI custom hors packages officiels (`sql.sqlite`, `http`, `jwt`).
2. **Sécurité pré-alpha Blood** :
   - Les packages `std.crypto` et `pkg/jwt` de Blood étant officiellement marqués **pré-alpha et non audités**, BloodBase doit **isoler** la cryptographie derrière des `service` dédiés et documenter explicitement que la v1 est destinée au prototypage/auto-hébergement non critique tant que la stdlib crypto n'est pas auditée.
3. **Performance & Empreinte** :
   - Aucune allocation/clone inutile sur les chemins chauds (utilisation de `view str`, `get_view`, `std.SecureMap` pour les headers/paramètres).
   - Concurrence structurée via `Tasks` / `PoolTasks` pour servir les clients HTTP et diffuser les événements temps réel sans blocage.
4. **Qualité & Vérification** :
   - Tests rapides en mémoire (`sql.sqlite.Memory`, `http.Call.Loopback`, `MemFs`).
   - Tests par propriétés (`pkg/verify`) sur le moteur de politiques, le parseur de filtres et le rattrapage de curseur Sync.
   - Validation continue : `blood test`, `blood check`, `blood lint`.

---

## 4. Hors périmètre (v1)
- Interface graphique Studio web (reportée en v2).
- Connecteur PostgreSQL distribué (l'abstraction `sql.Db` le permettra ultérieurement).
- OAuth multi-fournisseurs, Passkeys, SAML/SCIM.
- Edge Functions / exécution de code utilisateur dynamique.
- CRDT multi-maîtres complexes.
