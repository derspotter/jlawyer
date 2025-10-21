FROM mariadb:10.11
LABEL maintainer="j-lawyer"

# Copy baseline schema (version 1.13.0.16)
# MariaDB automatically runs *.sql files in /docker-entrypoint-initdb.d/ on first startup
COPY create_database.sql /docker-entrypoint-initdb.d/

# Copy MariaDB configuration for j-lawyer compatibility
COPY jlawyer.cnf /etc/mysql/conf.d/

EXPOSE 3306
