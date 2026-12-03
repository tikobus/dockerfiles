ARG BASE_DEBIAN_VERSION=13-slim
ARG RUSTDESK_VERSION=1.1.15

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION} AS build
ARG RUSTDESK_VERSION
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl unzip \
    && rm -rf /var/lib/apt/lists/*
RUN curl -O -L https://github.com/rustdesk/rustdesk-server/releases/download/${RUSTDESK_VERSION}/rustdesk-server-linux-amd64.zip \
    && mkdir -p /usr/local/rustdesk \
    && unzip -o rustdesk-server-linux-amd64.zip \
    && mv amd64/* /usr/local/rustdesk/

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION}
WORKDIR /usr/local/rustdesk
COPY --from=build /usr/local/rustdesk /usr/local/rustdesk
ENV PATH=/usr/local/rustdesk/:$PATH
EXPOSE 21115 21116 21118
CMD ["/usr/local/rustdesk/hbbs"]
