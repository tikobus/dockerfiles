ARG BASE_DEBIAN_VERSION=13-slim
ARG FILEBEAT_VERSION=8.17.4

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION} AS build
ARG FILEBEAT_VERSION
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl tar \
    && rm -rf /var/lib/apt/lists/*
RUN case "$(uname -m)" in \
        x86_64)  FBARCH=x86_64 ;; \
        aarch64) FBARCH=arm64 ;; \
        *) echo "::error::unsupported architecture $(uname -m)" && exit 1 ;; \
    esac \
    && curl -O -L https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-${FILEBEAT_VERSION}-linux-${FBARCH}.tar.gz \
    && mkdir -p /usr/local/filebeat \
    && tar zxf filebeat-${FILEBEAT_VERSION}-linux-${FBARCH}.tar.gz \
    && mv filebeat-${FILEBEAT_VERSION}-linux-${FBARCH}/* /usr/local/filebeat/

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION}
WORKDIR /usr/local/filebeat
COPY --from=build /usr/local/filebeat /usr/local/filebeat
ENV PATH=/usr/local/filebeat/:$PATH
CMD ["filebeat", "-e"]
