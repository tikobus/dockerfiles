ARG BASE_DEBIAN_VERSION=13-slim
ARG MYSQL_VERSION=8.0.46

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION}
ARG MYSQL_VERSION
# 使用 MySQL 官方 glibc2.28 预编译二进制包(兼容 glibc >= 2.28 的 Debian 12/13),
# 替代 Rocky 镜像的源码编译方案,大幅缩短构建时间
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates curl xz-utils tar \
        libaio1t64 libnuma1 libtinfo6 libssl3t64 libcurl4t64 \
    && rm -rf /var/lib/apt/lists/*

RUN MAJOR=${MYSQL_VERSION%.*} \
    && curl -O -L https://dev.mysql.com/get/Downloads/MySQL-${MAJOR}/mysql-${MYSQL_VERSION}-linux-glibc2.28-x86_64.tar.xz \
    && tar xf mysql-${MYSQL_VERSION}-linux-glibc2.28-x86_64.tar.xz \
    && mv mysql-${MYSQL_VERSION}-linux-glibc2.28-x86_64 /usr/local/mysql \
    && rm -f mysql-${MYSQL_VERSION}-linux-glibc2.28-x86_64.tar.xz

RUN groupadd -r mysql && useradd -r -g mysql mysql \
    && mkdir -p /usr/local/mysql/data \
    && chown -R mysql:mysql /usr/local/mysql

ENV PATH=/usr/local/mysql/bin/:$PATH
USER mysql
EXPOSE 3306 33060
VOLUME ["/usr/local/mysql/data"]
CMD ["mysqld"]
