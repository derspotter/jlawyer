FROM ubuntu:jammy
MAINTAINER j-dimension "info@j-lawyer.org"

# Install MariaDB 10.6 (more modern, better MySQL 5.7 compatibility, uses mariadb-install-db)
RUN export DEBIAN_FRONTEND=noninteractive && \
    apt-get update && \
    apt-get -y install mariadb-server psmisc && \
    mkdir -p /var/lib/mysql && \
    mkdir -p /var/run/mysqld && \
    mkdir -p /var/log/mysql && \
    chown -R mysql:mysql /var/lib/mysql && \
    chown -R mysql:mysql /var/run/mysqld && \
    chown -R mysql:mysql /var/log/mysql

# UTF-8 and bind-address configuration
RUN sed -i -e "$ a [client]\n\n[mysql]\n\n[mysqld]"  /etc/mysql/my.cnf && \
    sed -i -e "s/\(\[client\]\)/\1\ndefault-character-set = utf8/g" /etc/mysql/my.cnf && \
    sed -i -e "s/\(\[mysql\]\)/\1\ndefault-character-set = utf8/g" /etc/mysql/my.cnf && \
    sed -i -e "s/\(\[mysqld\]\)/\1\ninit_connect='SET NAMES utf8'\ncharacter-set-server = utf8\ncollation-server=utf8_unicode_ci\nbind-address = 0.0.0.0/g" /etc/mysql/my.cnf

# Add low-memory configuration (conservative settings for 4-8GB machines)
RUN echo "[mysqld]" > /etc/mysql/conf.d/low-memory.cnf && \
    echo "innodb_buffer_pool_size = 256M" >> /etc/mysql/conf.d/low-memory.cnf && \
    echo "innodb_log_file_size = 64M" >> /etc/mysql/conf.d/low-memory.cnf && \
    echo "innodb_log_buffer_size = 8M" >> /etc/mysql/conf.d/low-memory.cnf && \
    echo "performance_schema = OFF" >> /etc/mysql/conf.d/low-memory.cnf

VOLUME /var/lib/mysql

COPY ./startup-mysql56.sh /root/startup.sh
COPY ./create_database.sql /root/create_database.sql
RUN chmod +x /root/startup.sh

ENTRYPOINT ["/root/startup.sh"]

EXPOSE 3306
CMD ["/usr/bin/mariadbd-safe"]
