ARG BASE_DEBIAN_VERSION=13-slim
ARG KAFKA_VERSION=3.5.0

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION} AS build
ARG KAFKA_VERSION
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl tar \
    && rm -rf /var/lib/apt/lists/*

# Kafka 4.x 之前的二进制包带 scala 后缀 (kafka_2.13-x.y.z), 4.x 起为 kafka-x.y.z;
# 老版本会从 dlcdn 移入 archive, 统一从 archive.apache.org 下载(所有版本长期保留)
RUN if [ "${KAFKA_VERSION%%.*}" -lt 4 ] ; then PKG=kafka_2.13-${KAFKA_VERSION}.tgz ; else PKG=kafka-${KAFKA_VERSION}.tgz ; fi \
    && curl -f -O -L https://archive.apache.org/dist/kafka/${KAFKA_VERSION}/${PKG} \
    && tar zxf ${PKG} \
    && DIR=$(tar tzf ${PKG} | head -n1 | cut -d/ -f1) \
    && mv ${DIR} /usr/local/kafka

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION}
RUN apt-get update \
    && apt-get install -y --no-install-recommends default-jre-headless \
    && rm -rf /var/lib/apt/lists/*
COPY --from=build /usr/local/kafka /usr/local/kafka
RUN /usr/local/kafka/bin/kafka-storage.sh format -t $(/usr/local/kafka/bin/kafka-storage.sh random-uuid) -c /usr/local/kafka/config/kraft/server.properties
ENV PATH=/usr/local/kafka/bin/:$PATH
CMD ["/usr/local/kafka/bin/kafka-server-start.sh", "/usr/local/kafka/config/kraft/server.properties"]
EXPOSE 9092
