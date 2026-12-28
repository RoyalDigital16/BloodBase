# BloodBase

> Une alternative légère à **Supabase** et **Pylon**, écrite en **Blood** : mono-binaire, un seul port, SQLite embarqué, API REST, Auth, politiques d'accès *fail-closed* (RLS), Live Sync (SSE / WebSocket) et Storage local.

⚠️ **Statut :** en cours de développement (Phase 1). Blood (`v0.0.25`) est un langage pré-alpha ; les modules cryptographiques et JWT sous-jacents sont non audités.

---

## Objectifs

- **Un seul binaire, un seul port** : pas de Docker Compose multi-services ni de runtime JS externe.
- **SQLite par défaut** : zéro configuration au démarrage, tests ultra-rapides en mémoire (`sql.sqlite.Memory`).
- **Sécurité par défaut (*fail-closed*)** : toute collection ou bucket sans politique explicite est fermé.
- **Temps réel léger** : Live Sync par curseur séquentiel (`_bb_changelog`) sur SSE et WebSocket, filtré par les droits de lecture.
- **Vérification intégrée** : effets typés (`needs` / `fails` / `provide`) et *property-based testing* (`pkg/verify`).

---

## Documentation

Toute la documentation d'architecture, de référence et de planification se trouve dans [`docs/`](./docs/README.md) :

- [Référence Blood (Context7)](./docs/blood-reference.md)
- [Analyse des concurrents : Supabase & Pylon](./docs/competitors-analysis.md)
- [Cahier des charges](./docs/cahier-des-charges.md)
- [Spécification technique](./docs/spec.md)
- [Tâches et sous-tâches](./docs/tasks.md)

---

## Démarrage rapide

```sh
blood test
blood check
blood lint
blood run
```