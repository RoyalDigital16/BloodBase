# Documentation BloodBase

Ce répertoire centralise toute la documentation de référence, d'architecture et de planification du projet **BloodBase** (alternative légère à Supabase et Pylon écrite en Blood).

## Sommaire

1. [Référence du langage Blood (Context7)](./blood-reference.md) — Syntaxe, modèle d'ownership, effets typés (`needs`/`fails`/`provide`), concurrence, packages (`http`, `sql`, `sql.sqlite`, `std.json`, `jwt`, `verify`) et pièges courants.
2. [Analyse des concurrents : Supabase & Pylon](./competitors-analysis.md) — Architecture et fonctionnalités de Supabase et Pylon (`pylonsync/pylon`), ce que nous retenons et ce que nous écartons.
3. [Cahier des charges](./cahier-des-charges.md) — Vision, objectifs, périmètre fonctionnel, contraintes techniques et critères de succès.
4. [Spécification technique](./spec.md) — Architecture logicielle, schéma & stockage SQLite, moteur de politiques (RLS), protocole Live Sync (WebSocket/SSE), Auth, Storage et stratégie de test.
5. [Tâches et sous-tâches](./tasks.md) — Découpage complet du développement par phases avec sous-tâches et critères de validation.
