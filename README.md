# WordPress em Docker — CV de Rafael Passinhas

Ficha laboratorial nº 6 de Engenharia de Software (ISCTE-IUL, 2026/2027).
Site WordPress com o meu CV, executado numa aplicação multi-contentor (WordPress + MySQL + phpMyAdmin) com Docker Compose.

## Acesso

| Serviço | URL | Porta |
|---|---|---|
| WordPress (site) | http://localhost | 80 |
| WordPress (administração) | http://localhost/wp-admin | 80 |
| phpMyAdmin | http://localhost:8081 | 8081 |

**Credenciais do wp-admin**
- Utilizador: `admin`
- Password: `hWU(x7qixmZ7r0y@z4`

**phpMyAdmin:** utilizador `root`, password definida em `MYSQL_ROOT_PASSWORD` no ficheiro `.env`.

## Estrutura

```
WordPress/
|-- docker-compose.yml   <- 3 contentores (db, wordpress, phpmyadmin) e rede "back"
|-- .env.example         <- modelo das variáveis de ambiente (passwords da BD)
|-- db/
|   `-- backup.sql       <- mysqldump da base de dados "wordpress"
|-- wp-content/          <- temas, plugins, traduções e uploads
`-- README.md
```

## Como executar

```bash
git clone https://github.com/LEI-129881/WordPress.git
cd WordPress
cp .env.example .env
docker compose up -d
```

Na primeira execução, o MySQL importa automaticamente o `db/backup.sql` (montado em `/docker-entrypoint-initdb.d`), por isso o site fica restaurado com o CV.
A pasta `wp-content` está ligada ao contentor do WordPress por um volume (bind mount).

## Como foram gerados os ficheiros

Dump da base de dados:

```bash
docker exec wordpress-db-1 mysqldump -uroot -p<MYSQL_ROOT_PASSWORD> --single-transaction --set-gtid-purged=OFF wordpress > db/backup.sql
```

A pasta `wp-content` não precisou de `docker cp`: o `docker-compose.yml` já a monta como volume (`./wp-content:/var/www/html/wp-content`), por isso o conteúdo fica diretamente no anfitrião.
