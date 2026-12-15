### Prisma
```bash
# Entra no diretório raiz do projeto Docker na VPS, onde ficam docker-compose.yml, .env e a subpasta app/
cd ~/webserver/sites/prisma

# Atualiza o repositório sem mudar de diretório (-C app) usando --ff-only para aceitar apenas avanço rápido (falha se houver edição local na VPS, evitando merge acidental)
git -C app pull --ff-only

# Recompila as imagens Docker; --profile ferramentas inclui a imagem prisma-ferramentas (etapa ferramentas do Dockerfile) além de prisma-app (standalone)
docker compose --profile ferramentas build

# Sobe um container temporário de prisma-ferramentas, executa drizzle-kit migrate (npm run db:migrar) no banco prisma-db e remove o container ao final (--rm); sem efeito se não houver migrações novas em drizzle/
docker compose run --rm prisma-ferramentas npm run db:migrar

# Recria e inicia em segundo plano (-d) apenas os containers cujas imagens ou configurações mudaram, substituindo o prisma-app pela nova imagem
docker compose up -d

# Lista os containers do compose para confirmar que prisma-app foi recriado após o build e permanece em execução junto ao prisma-db
docker compose ps
```
