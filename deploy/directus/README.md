# Dashboard-Fn

Stack Directus + PostGIS + Redis via Docker Compose.

## Antes de subir

1. Copie ou recrie a pasta `database/` vazia (ou deixe o Docker criar no primeiro `docker compose up`).
2. Ajuste senhas e URLs em `docker-compose.yml` (ou use variáveis de ambiente) antes de expor em rede pública.

## Uso

Na raiz deste diretório (`deploy/directus`):

```bash
docker compose up -d
```

Directus fica na porta mapeada em `ports` (ex.: 8057).
