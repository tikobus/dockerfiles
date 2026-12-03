ARG BASE_DEBIAN_VERSION=13-slim
ARG MITMPROXY_VERSION=11.0.2

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION} AS build
ARG MITMPROXY_VERSION
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl tar \
    && rm -rf /var/lib/apt/lists/*
RUN curl -O -L https://downloads.mitmproxy.org/${MITMPROXY_VERSION}/mitmproxy-${MITMPROXY_VERSION}-linux-x86_64.tar.gz \
    && mkdir -p /out \
    && tar zxf mitmproxy-${MITMPROXY_VERSION}-linux-x86_64.tar.gz -C /out

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION}
COPY --from=build /out /usr/local/bin
EXPOSE 1080 8080
CMD ["mitmproxy"]
