FROM ubuntu:xenial
MAINTAINER j-dimension "info@j-lawyer.org"

# Install MySQL 5.7 with proper defaults
RUN echo "mysql-server mysql-server/root_password password root" | debconf-set-selections && \
    echo "mysql-server mysql-server/root_password_again password root" | debconf-set-selections && \
    apt-get update && \
    apt-get -y install mysql-server-5.7 && \
    mkdir -p /var/lib/mysql && \
    mkdir -p /var/run/mysqld && \
    mkdir -p /var/log/mysql && \
    chown -R mysql:mysql /var/lib/mysql && \
    chown -R mysql:mysql /var/run/mysqld && \
    chown -R mysql:mysql /var/log/mysql

# UTF-8 and bind-address
RUN sed -i -e "$ a [client]\n\n[mysql]\n\n[mysqld]"  /etc/mysql/my.cnf && \
    sed -i -e "s/\(\[client\]\)/\1\ndefault-character-set = utf8/g" /etc/mysql/my.cnf && \
    sed -i -e "s/\(\[mysql\]\)/\1\ndefault-character-set = utf8/g" /etc/mysql/my.cnf && \
    sed -i -e "s/\(\[mysqld\]\)/\1\ninit_connect='SET NAMES utf8'\ncharacter-set-server = utf8\ncollation-server=utf8_unicode_ci\nbind-address = 0.0.0.0/g" /etc/mysql/my.cnf

# Add low-memory configuration for initialization
RUN echo "[mysqld]" > /etc/mysql/conf.d/low-memory.cnf && \
    echo "innodb_buffer_pool_size = 128M" >> /etc/mysql/conf.d/low-memory.cnf && \
    echo "innodb_buffer_pool_instances = 1" >> /etc/mysql/conf.d/low-memory.cnf && \
    echo "innodb_log_file_size = 64M" >> /etc/mysql/conf.d/low-memory.cnf && \
    echo "innodb_log_buffer_size = 8M" >> /etc/mysql/conf.d/low-memory.cnf && \
    echo "performance_schema = OFF" >> /etc/mysql/conf.d/low-memory.cnf

VOLUME /var/lib/mysql

COPY ./startup.sh /root/startup.sh
COPY ./create_database.sql /root/create_database.sql
RUN chmod +x /root/startup.sh

ENTRYPOINT ["/root/startup.sh"]

EXPOSE 3306
CMD ["/usr/bin/mysqld_safe"]
