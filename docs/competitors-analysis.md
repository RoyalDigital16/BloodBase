# Analyse des concurrents : Supabase & Pylon (`pylonsync.com`)

Ce document compare l'architecture et les fonctionnalités de **Supabase** et **Pylon** (`github.com/pylonsync/pylon`), afin de définir précisément ce que **BloodBase** reprend et ce qu'il laisse de côté pour rester une alternative **légère, mono-binaire et idiomatique en Blood**.

---

## 1. Vue d'ensemble des concurrents

### A. Supabase (`supabase/supabase`)
Plateforme BaaS open-source (« The Postgres Development Platform ») assemblée autour d'une constellation de microservices :
- **PostgreSQL** : moteur central, schéma SQL, extensions (`pgvector`, `pg_graphql`).
- **PostgREST** : génère une API REST directement depuis le schéma Postgres (filtres, pagination, projections).
- **GoTrue** : service d'authentification (JWT, email/password, magic links, OAuth, MFA).
- **Realtime (Elixir)** : écoute la réplication logique (WAL / WALRUS) de Postgres et diffuse les changements (`INSERT`/`UPDATE`/`DELETE`), le broadcast et la présence sur WebSockets.
- **Storage API (Node/Fastify)** : stockage de fichiers sur S3/disque avec permissions via RLS Postgres.
- **Edge Functions (Deno)** : exécution de fonctions TypeScript.
- **Kong / Supavisor / Studio** : API gateway, pooler de connexions, dashboard web.

**Force :** Écosystème très complet, SQL standard, Row Level Security (RLS) puissant.
**Limite pour notre cas :** Lourd à auto-héberger (Docker Compose multi-conteneurs, ~2-4 Go RAM minimum, 6+ services à orchestrer).

---

### B. Pylon (`pylonsync/pylon`)
Framework full-stack orienté agents et temps réel (« One Rust binary on one port ») :
- **Cœur Rust mono-binaire** (`crates/core`, `http`, `router`, `query`, `sync`, `realtime`, `policy`, `auth`, `storage`, `workers`, `studio_api`...) + runtime Bun pour TypeScript/SSR.
- **Base de données** : SQLite par défaut (zéro config, un seul fichier), Postgres optionnel pour le multi-réplicas.
- **Schéma déclaratif (`schema`)** : définition d'entités/tables -> migrations auto, types client, OpenAPI.
- **Politiques par ligne (`policy`)** : approche *fail-closed* par défaut (« une table sans règle est fermée »), règles `allowRead`, `allowInsert`, `allowUpdate`, `allowDelete` basées sur `auth.userId` et `data.*`, avec rédaction de champs (*field redaction*).
- **Live Sync (`sync` + `realtime`)** : requêtes temps réel (*live queries*) sur WebSocket et SSE. Le serveur pousse uniquement les changements autorisés par les politiques de lecture, avec reprise par curseur après déconnexion et idempotence (`op_id`).
- **Auth (`crates/auth`)** : sessions, mots de passe, magic codes, 25+ fournisseurs OAuth, OIDC, passkeys, TOTP, SAML, SCIM, API keys, organisations/RBAC.
- **Extras** : React SSR intégré, optimiseur d'images Rust, CRDT (Loro), recherche facettée, background jobs & cron, workflows durables, `/studio`.

**Force :** Expérience développeur unifiée (un seul binaire, un seul port, SQLite par défaut, *fail-closed* RLS, live sync par curseur).
**Limite pour notre cas :** Devenu très vaste (40+ modules dans `crates/auth`, runtime Bun + React SSR + Loro CRDT + optimiseur d'images + cluster/replication).

---

## 2. Matrice : Ce qu'on prend vs Ce qu'on laisse

| Domaine | Ce qu'on **prend** (inspiré de Supabase & Pylon) | Ce qu'on **laisse** (pour rester léger en v1) |
|---|---|---|
| **Architecture** | **Mono-binaire, un seul port** (Pylon) + séparation modulaire interne en Blood via `service`/`layer`. | Stack multi-conteneurs Docker/Kong/Elixir/Deno (Supabase) ; runtime JS/Bun/SSR (Pylon). |
| **Base de données** | **SQLite embarqué par défaut** via `sql.sqlite` (zéro setup, tests en `sql.sqlite.Memory`), abstraction `sql.Db` pour Postgres plus tard. | Clustering multi-réplicas, WALRUS/logical replication Elixir, extensions `pgvector`/`pg_graphql`. |
| **Schéma & API Data** | **Schéma déclaratif JSON/Blood** + **API REST CRUD auto-générée** avec filtres, tri et pagination (PostgREST + Pylon `entity`). | Génération OpenAPI complète, SDKs Swift/Unity/C#, GraphQL. |
| **Sécurité / RLS** | **Politiques *fail-closed* par défaut** (Pylon) par table et opération (`read`, `insert`, `update`, `delete`) avec contexte `auth` (`user_id`, `role`) et filtre sur les lignes. | Moteur d'expressions JS arbitraires ou SQL GUC complexes ; rédaction dynamique multi-niveaux avancée en v1. |
| **Temps réel / Sync** | **Live Sync léger sur WebSocket & SSE** avec curseur de séquence (`seq`/`cursor`), reprise après reconnexion, et filtrage par politiques de lecture (Pylon `sync` + Supabase `Realtime`). | CRDT Loro, mode offline-first complexe avec file d'attente IndexedDB, Presence/Cursors avancés en v1. |
| **Authentification** | **Auth essentielle** : inscription/connexion Email + Mot de passe, tokens JWT (`pkg/jwt`), API Keys (anon / service / user), rôles simples (`anon`, `authenticated`, `admin`). | 25+ providers OAuth, SAML, SCIM, WebAuthn/Passkeys, TOTP, Stripe/Steam auth, Magic Email SMTP intégré. |
| **Stockage fichiers** | **Buckets locaux sur disque** avec métadonnées en SQLite et vérification des politiques d'accès (upload/download/delete). | Backend S3 distribué, transformation/optimisation d'images (AVIF/WebP). |
| **Admin / Inspection** | **Endpoints `/health` & `/admin/*` (JSON)** + CLI d'inspection/migrations simple. | Dashboard web React complet (`/studio`), galerie de composants. |
| **Jobs / Fonctions** | **Hooks/Triggers internes ou tâches planifiées simples** via `Tasks` si besoin en v2. | Runtime serverless Deno (Edge Functions) ou workflows durables crash-safe. |

---

## 3. Avantages différenciants de BloodBase

En développant cette base en **Blood** plutôt qu'en Rust + Bun ou Node/Go/Elixir :
1. **Sécurité mémoire & zéro `unsafe`** sur tout le serveur HTTP, le moteur de politiques et le parseur JSON.
2. **Testabilité native par effets typés (`provide`)** : toute la suite de tests (CRUD, RLS, Auth, Live Sync, Storage) s'exécute en mémoire en quelques millisecondes avec `sql.sqlite.Memory`, `http.Call.Loopback`, `MemFs` et `pkg/verify` (*property-based testing*).
3. **Binaire natif autonome** : pas de dépendance Bun/Node/Docker pour exécuter le serveur.
