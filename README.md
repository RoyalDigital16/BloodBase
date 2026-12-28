# BloodBase

> Une alternative légère à **Supabase** et **Pylon**, écrite en **Blood** : mono-binaire, un seul port, SQLite embarqué, API REST, Auth (JWT + Argon2id + Passkeys Ed25519), politiques d'accès *fail-closed* (RLS), Live Sync (SSE / WebSocket), Storage local et Admin API.

⚠️ **Statut :** Blood (`v0.0.25`) est un langage pré-alpha ; les modules cryptographiques (`std.crypto`, `pkg/jwt`) sous-jacents sont non audités — **ne pas utiliser en production critique sans audit**.

---

## Fonctionnalités

- **Un seul binaire, un seul port** : pas de Docker Compose multi-services ni de runtime JS externe.
- **Schéma déclaratif & SQLite** (`core/schema.blood`, `db/migrate.blood`) : tables et buckets déclarés en JSON, migrations idempotentes au démarrage.
- **API REST CRUD auto-générée** (`db/query.blood`, `api/collections.blood`) : filtres (`eq`, `neq`, `gt`, `lt`, `like`), tri (`order=col.desc`), pagination (`limit`/`offset`) et requêtes SQL 100 % paramétrées.
- **Politiques RLS *fail-closed*** (`core/policy.blood`) : `deny` (défaut), `public`, `authenticated`, `owner:<col>`, `role:<name>`, bypass `service_role`.
- **Authentification & Passkeys** (`auth/`) : inscription/connexion Email + Argon2id, JWT HS256, API Keys (`X-Api-Key`), et **Passkeys WebAuthn Ed25519** (`alg: -8` EdDSA).
- **Live Sync** (`sync/`) : journal atomique `_bb_changelog`, rattrapage par curseur `since`, flux **SSE** (`/api/v1/sync/stream`) et protocole **WebSocket** (`/api/v1/sync/ws`), filtrés par RLS.
- **Storage local** (`storage/buckets.blood`) : buckets sur disque avec protection *path traversal* et politiques par objet.
- **Admin API** (`api/admin_handlers.blood`) : `/api/v1/admin/schema` et `/api/v1/admin/stats` réservés aux rôles `admin` / `service_role`.

---

## Démarrage rapide

```sh
# Exécuter tous les tests (unitaires, intégration HTTP/SQLite/MemFs, property-based testing)
blood test

# Vérifier les types, l'ownership et les lints
blood check && blood lint

# Compiler le binaire optimisé
blood build --release

# Démarrer le serveur HTTP avec le schéma d'exemple
BLOODBASE_SCHEMA=examples/todos/bloodbase.json \
BLOODBASE_SECRET=change-me-super-secret-32-bytes-key \
blood run -- --serve
```

Voir [`examples/todos/README.md`](./examples/todos/README.md) pour les exemples `curl`.

---

## Documentation

- [Sommaire de la documentation](./docs/README.md)
- [Référence Blood (Context7)](./docs/blood-reference.md)
- [Analyse des concurrents : Supabase & Pylon](./docs/competitors-analysis.md)
- [Cahier des charges](./docs/cahier-des-charges.md)
- [Spécification technique](./docs/spec.md)
- [Plan de développement (Phases 1 à 7)](./docs/tasks.md)