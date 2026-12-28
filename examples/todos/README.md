# Exemple Todos — BloodBase

## Démarrer le serveur avec ce schéma

```sh
BLOODBASE_SCHEMA=examples/todos/bloodbase.json \
BLOODBASE_SECRET=change-me-super-secret-32-bytes-key \
blood run -- --serve
```

## Tester l'API

```sh
# 1. Santé
curl http://127.0.0.1:8080/health

# 2. Inscription
TOKEN=$(curl -s -X POST http://127.0.0.1:8080/api/v1/auth/signup \
  -H 'Content-Type: application/json' \
  -d '{"email":"ada@blood.dev","password":"supersecret123"}' | jq -r .token)

# 3. Créer un todo (owner_id rempli automatiquement)
curl -X POST http://127.0.0.1:8080/api/v1/collections/todos \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"title":"Tester BloodBase"}'

# 4. Lister ses todos
curl "http://127.0.0.1:8080/api/v1/collections/todos?limit=20&order=created_at.desc" \
  -H "Authorization: Bearer $TOKEN"

# 5. Flux Live Sync SSE
curl -N "http://127.0.0.1:8080/api/v1/sync/stream?table=todos&since=0" \
  -H "Authorization: Bearer $TOKEN"

# 6. Upload fichier
curl -X POST http://127.0.0.1:8080/api/v1/storage/attachments \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-Object-Key: note.txt" \
  -H "Content-Type: text/plain" \
  --data-binary "hello bloodbase"
```
