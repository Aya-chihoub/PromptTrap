FROM mysql:8.0


COPY init-db.sql /docker-entrypoint-initdb.d/
COPY general-log.cnf /etc/mysql/conf.d/