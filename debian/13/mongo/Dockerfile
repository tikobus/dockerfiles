ARG BASE_DEBIAN_VERSION=13-slim
ARG MONGO_VERSION=8.0.7

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION} AS build
ARG MONGO_VERSION
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl tar \
    && rm -rf /var/lib/apt/lists/*

# MongoDB 官方预编译包按目标系统发布,依次尝试 debian12 -> debian11 -> rhel93 等
RUN TARBALL="" ; \
    for VARIANT in debian12 debian11 rhel93 rhel87 rhel8 ; do \
        URL="https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-${VARIANT}-${MONGO_VERSION}.tgz" ; \
        if curl -f -O -L "${URL}" ; then TARBALL="mongodb-linux-x86_64-${VARIANT}-${MONGO_VERSION}.tgz" ; break ; fi ; \
    done ; \
    test -n "${TARBALL}" || (echo "::error::MongoDB ${MONGO_VERSION} 没有可用的 x86_64 预编译包" && exit 1) ; \
    tar zxf "${TARBALL}" \
    && mv mongodb-linux-x86_64-*-${MONGO_VERSION} mongodb \
    && rm -f "${TARBALL}"
COPY debian/13/mongo/mongod.conf mongodb/

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION}
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates libcurl4t64 libssl3t64 \
    && rm -rf /var/lib/apt/lists/*
COPY --from=build /mongodb /usr/local/mongodb
RUN groupadd -r mongodb && useradd -r -g mongodb mongodb \
    && mkdir -p /var/lib/mongo \
    && chown -R mongodb:mongodb /var/lib/mongo
USER mongodb
CMD ["/usr/local/mongodb/bin/mongod", "--config", "/usr/local/mongodb/mongod.conf"]
EXPOSE 27017
