FROM lcr.loongnix.cn/loongnix-server/loongnix-server:23.3

RUN set -eux; \
    groupadd --system --gid 27 mysql; \
    useradd --system --uid 27 --gid 27 --home-dir /var/lib/mysql --no-create-home mysql

ENV GOSU_VERSION 1.19
RUN set -eux; \
    curl -fL -o /usr/local/bin/gosu "https://github.com/loongarch64-releases/gosu/releases/download/$GOSU_VERSION/gosu-loong64"; \
    chmod +x /usr/local/bin/gosu; \
    gosu --version; \
    gosu nobody true

RUN set -eux; \
    dnf install -y \
	bzip2 \
	gzip \
	openssl \
	xz \
	zstd \
# Oracle Linux 8+ is very slim :)
	findutils \
	tzdata \
    ; \
    dnf clean all

ENV MYSQL_MAJOR 8.4
ENV MYSQL_VERSION 8.4.0

COPY mysql-rpms.downloads /tmp/mysql-rpms.downloads
RUN set -eux; \
    mkdir /tmp/mysql-rpms; \
    while read -r filename url; do \
        curl --fail --location --retry 3 --connect-timeout 30 "$url" -o "/tmp/mysql-rpms/$filename"; \
    done < /tmp/mysql-rpms.downloads; \
    dnf install -y --setopt=install_weak_deps=False /tmp/mysql-rpms/*.rpm; \
    test "$(rpm -q --qf '%{VERSION}-%{RELEASE}' mysql-community-server)" = "$MYSQL_VERSION"; \
    dnf clean all; \
    rm -rf /tmp/mysql-rpms; \
# the "socket" value in the Oracle packages is set to "/var/lib/mysql" which isn't a great place for the socket (we want it in "/var/run/mysqld" instead)
# https://github.com/docker-library/mysql/pull/680#issuecomment-636121520
    grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; \
    sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; \
    grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; \
    sed -ri 's/^[[:space:]]*log[-_]error[[:space:]]*=/#&/' /etc/my.cnf; \
    { echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; \
    \
# make sure users dumping files in "/etc/mysql/conf.d" still works
    ! grep -F '!includedir' /etc/my.cnf; \
    { echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; \
    mkdir -p /etc/mysql/conf.d; \
# ensure these directories exist and have useful permissions
# the rpm package has different opinions on the mode of `/var/run/mysqld`, so this needs to be after install
    mkdir -p /var/lib/mysql /var/run/mysqld; \
    chown mysql:mysql /var/lib/mysql /var/run/mysqld; \
# ensure that /var/run/mysqld (used for socket and lock files) is writable regardless of the UID our mysqld instance ends up having at runtime
    chmod 1777 /var/lib/mysql /var/run/mysqld; \
    \
    mkdir /docker-entrypoint-initdb.d; \
    \
    mysqld --version; \
    mysql --version

VOLUME /var/lib/mysql

COPY docker-entrypoint.sh /usr/local/bin/
ENTRYPOINT ["docker-entrypoint.sh"]

EXPOSE 3306 33060
CMD ["mysqld"]
