# Derived from docker-library/mysql 5.7/Dockerfile.oracle at eb9697a801186d440355c55e81512e0441a5a854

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
	dnf install -y --setopt=install_weak_deps=False \
		bzip2 \
		gzip \
		openssl \
                tar \
		xz \
		zstd \
		findutils \
		tzdata \
		openssl1.1 \
		ncurses-libs \
		libaio \
		numactl-libs \
		libatomic \
		libstdc++ \
		libtirpc \
		zlib \
	; \
	dnf clean all

ENV MYSQL_MAJOR 5.7
ENV MYSQL_VERSION 5.7.39

ENV PATH /usr/local/mysql/bin:$PATH
COPY my.cnf /etc/my.cnf
RUN set -eux; \
        curl -fL -o /tmp/mysql-5.7.39.tar.xz https://cloud.loongnix.cn/releases/loongarch64/mysql/5.7.39/mysql-5.7.39-linux-glibc2.38-loongarch64.tar.xz; \
        mkdir /usr/local/mysql; \
        tar -xf /tmp/mysql-5.7.39.tar.xz -C /usr/local/mysql --strip-components=1; \
        rm -f /tmp/mysql-5.7.39.tar.xz; \
	echo '/usr/local/mysql/lib' > /etc/ld.so.conf.d/mysql.conf; \
	ldconfig; \
	mkdir -p /etc/mysql/conf.d /etc/mysql/mysql.conf.d; \
	mkdir -p /var/lib/mysql /var/lib/mysql-files /var/run/mysqld; \
	chown mysql:mysql /var/lib/mysql /var/lib/mysql-files /var/run/mysqld; \
	chmod 750 /var/lib/mysql-files; \
	chmod 1777 /var/lib/mysql /var/run/mysqld; \
	mkdir /docker-entrypoint-initdb.d; \
	mysqld --version; \
	mysql --version

VOLUME /var/lib/mysql

COPY docker-entrypoint.sh /usr/local/bin/
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat
ENTRYPOINT ["docker-entrypoint.sh"]

EXPOSE 3306 33060
CMD ["mysqld"]
