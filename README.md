# WordPress (Ficha 6)

- **WordPress:** http://localhost (porta 80)
- **phpMyAdmin:** http://localhost:8081 (porta 8081)
- **wp-admin:** utilizador `admin_local` (password definida na instalação)
- **MySQL:** `root` / `antonio2` (ver `.env`)

## Como executar
1. Colocar o ficheiro `.env` na mesma pasta do `docker-compose.yml`.
2. Executar `docker compose up -d`.
3. Caso necessário, restaurar `db/backup.sql` na base de dados `wordpress`.
