ARG BASE_DEBIAN_VERSION=13-slim
ARG REDIS_VERSION=7.4.6

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION} AS build
ARG REDIS_VERSION
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl tar build-essential \
    && rm -rf /var/lib/apt/lists/*

RUN curl -O -L https://github.com/redis/redis/archive/${REDIS_VERSION}.tar.gz \
    && tar zxf ${REDIS_VERSION}.tar.gz

RUN cd redis-${REDIS_VERSION} \
    && make -j"$(nproc)" \
    && make install PREFIX=/usr/local/redis

RUN mkdir -p /usr/local/redis/conf \
    && sed -i 's/bind 127.0.0.1 -::1/bind * -::*/' redis-${REDIS_VERSION}/redis.conf \
    && cp redis-${REDIS_VERSION}/redis.conf /usr/local/redis/conf/

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION}
COPY --from=build /usr/local/redis /usr/local/redis
ENV PATH=/usr/local/redis/bin:$PATH
EXPOSE 6379
CMD ["redis-server", "/usr/local/redis/conf/redis.conf"]
