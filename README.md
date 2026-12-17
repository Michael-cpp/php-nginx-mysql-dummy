# php-nginx-mysql-dummy
Skeleton project with php, nginx, mysql inside docker compose.

PHP 8.5 (with Xdebug), nginx 1.30 and MySQL 9.7 LTS.

## Project Setup

```sh
docker compose up -d
```
The interface will be accessible at the address
http://127.0.0.1:8080/

To change the port or the database credentials, copy `.env.example` to `.env` and edit it.

## Upgrading from MySQL 26.x

Earlier versions of this project used MySQL 26.7. MySQL 9.7 can't open a data volume
written by a newer version, so the `mysql` container won't start on the old volume.
This project only holds sample data, so recreate the volume:

```sh
docker compose down -v
docker compose up -d
```

`down -v` deletes the database volume. If you added data you want to keep, export it
with `mysqldump` while still on MySQL 26.7 and import it after the upgrade.
