ARG BASE_DEBIAN_VERSION=13-slim
ARG SEATUNNEL_VERSION=2.3.2

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION} AS build
ARG SEATUNNEL_VERSION
RUN apt-get update \
    && apt-get install -y --no-install-recommends default-jre-headless maven ca-certificates curl tar \
    && rm -rf /var/lib/apt/lists/*
# 老版本会从 dlcdn 移入 archive, 统一从 archive.apache.org 下载(所有版本长期保留)
RUN curl -O -L https://archive.apache.org/dist/seatunnel/${SEATUNNEL_VERSION}/apache-seatunnel-${SEATUNNEL_VERSION}-bin.tar.gz \
    && tar zxf apache-seatunnel-${SEATUNNEL_VERSION}-bin.tar.gz \
    && cp -r apache-seatunnel-${SEATUNNEL_VERSION} /usr/local/seatunnel
RUN cd /usr/local/seatunnel/bin && sh install-plugin.sh ${SEATUNNEL_VERSION}

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION}
RUN apt-get update \
    && apt-get install -y --no-install-recommends default-jre-headless \
    && rm -rf /var/lib/apt/lists/*
COPY --from=build /usr/local/seatunnel /usr/local/seatunnel
ENV PATH=/usr/local/seatunnel/bin/:$PATH
CMD ["/usr/local/seatunnel/bin/seatunnel.sh", "--config", "/usr/local/seatunnel/config/v2.batch.config.template", "-e", "local"]
