FROM lcr.loongnix.cn/library/debian:forky

RUN set -eux; \
    groupadd --system --gid 999 mysql; \
    useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql

ENV MYSQL_MAJOR=8.4 MYSQL_VERSION=8.4.0-1debian14

COPY mysql-debs.downloads /tmp/mysql-debs.downloads
RUN set -eux; \
    printf '#!/bin/sh\nexit 101\n' > /usr/sbin/policy-rc.d; \
    chmod +x /usr/sbin/policy-rc.d; \
    apt-get update; \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends curl ca-certificates; \
    mkdir /tmp/mysql-debs; \
    while read -r filename url; do \
        curl --fail --location --retry 3 --connect-timeout 30 "$url" -o "/tmp/mysql-debs/$filename"; \
    done < /tmp/mysql-debs.downloads; \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        adduser \
        base-passwd \
        bzip2 \
        debconf \
        findutils \
        gcc-16-base \
        gosu \
        gzip \
        libacl1 \
        libaio1t64 \
        libaudit-common \
        libaudit1 \
        libbsd0 \
        libbz2-1.0 \
        libc-gconv-modules-extra \
        libc6 \
        libcap-ng0 \
        libcbor0.10 \
        libcom-err2 \
        libcrypt1 \
        libdb5.3t64 \
        libdebconfclient0 \
        libfido2-1 \
        libgcc-s1 \
        libgdbm-compat4t64 \
        libgdbm6t64 \
        libgssapi-krb5-2 \
        libk5crypto3 \
        libkeyutils1 \
        libkrb5-3 \
        libkrb5support0 \
        liblz4-1 \
        liblzma5 \
        libmd0 \
        libmecab2 \
        libnuma1 \
        libpam-modules-bin \
        libpam-modules \
        libpam0g \
        libpcre2-8-0 \
        libperl5.44 \
        libsasl2-2 \
        libsasl2-modules-db \
        libselinux1 \
        libsemanage-common \
        libsemanage2 \
        libsepol2 \
        libssl3t64 \
        libstdc++6 \
        libsystemd0 \
        libtinfo6 \
        libtirpc-common \
        libtirpc3t64 \
        libudev1 \
        libxxhash0 \
        libzstd1 \
        login.defs \
        openssl-provider-legacy \
        openssl \
        passwd \
        perl-base \
        perl-modules-5.44 \
        perl \
        psmisc \
        tzdata-legacy \
        tzdata \
        xz-utils \
        zlib1g \
        zstd \
        /tmp/mysql-debs/*.deb; \
    rm /usr/sbin/policy-rc.d; \
    find /etc/mysql -type f -name '*.cnf' -exec sed -ri 's/^[[:space:]]*(bind-address|mysqlx-bind-address|log[_-]error)[[:space:]]*=/#&/' '{}' +; \
    rm -rf /var/lib/mysql; \
    mkdir -p /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; \
    chown mysql:mysql /var/lib/mysql /var/run/mysqld; \
    chmod 1777 /var/lib/mysql /var/run/mysqld; \
    gosu --version; \
    gosu nobody true; \
    mysqld --version; \
    mysql --version; \
    test "$(dpkg-query -W -f='${Version}' mysql-community-server-core)" = "$MYSQL_VERSION"; \
    rm -rf /tmp/mysql-debs /var/lib/apt/lists/*

VOLUME /var/lib/mysql

COPY docker-entrypoint.sh /usr/local/bin/
ENTRYPOINT ["docker-entrypoint.sh"]

EXPOSE 3306 33060
CMD ["mysqld"]
