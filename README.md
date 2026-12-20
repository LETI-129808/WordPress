# WordPress (Docker Compose)

Ambiente local multi-contentor com WordPress, MySQL e phpMyAdmin.

## Acesso
- **WordPress:** http://localhost
- **wp-admin:** http://localhost/wp-admin/
- **phpMyAdmin:** http://localhost:8081 (utilizador: `root`, password do MySQL no `.env`)
- **Utilizador wp-admin:** <UTILIZADOR_WP_ADMIN>
- **Password wp-admin:** <PASSWORD_WP_ADMIN>

## Arranque e restauro
1. Subir serviços: `docker compose up -d`
2. Restaurar base de dados: `Get-Content .\db\backup.sql | docker exec -i wordpress-db-1 mysql -uroot -pantonio2 wordpress`