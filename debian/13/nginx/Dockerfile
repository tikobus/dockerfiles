ARG BASE_DEBIAN_VERSION=13-slim
ARG NGINX_VERSION=1.30.8

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION} AS build
ARG NGINX_VERSION
ENV NJS_VERSION=1.0.2
ENV ACME_VERSION=0.4.2
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates curl tar gcc g++ make perl rustc cargo \
        libpcre2-dev libssl-dev zlib1g-dev libxml2-dev libxslt1-dev build-essential git pkg-config zlib1g-dev libssl-dev libclang-dev \
    && rm -rf /var/lib/apt/lists/*
RUN curl -O -L https://github.com/nginx/njs/archive/refs/tags/${NJS_VERSION}.tar.gz && tar zxf ${NJS_VERSION}.tar.gz
RUN curl -O -L https://github.com/nginx/nginx-acme/releases/download/v${ACME_VERSION}/nginx-acme-${ACME_VERSION}.tar.gz && tar zxf nginx-acme-${ACME_VERSION}.tar.gz
RUN curl -O https://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz \
    && tar -zxf nginx-${NGINX_VERSION}.tar.gz \
    && cd nginx-${NGINX_VERSION} \
    && sed -i 's:CFLAGS="$CFLAGS -g":# CFLAGS="$CFLAGS -g":g' auto/cc/gcc \
    && ./configure --prefix=/usr/local/nginx \
    --with-http_stub_status_module --with-http_ssl_module --with-http_gzip_static_module --with-http_sub_module \
    --with-stream --with-stream_ssl_module --with-http_v2_module --with-http_v3_module \
    --with-http_mp4_module --with-http_secure_link_module --with-http_auth_request_module \
    --with-threads --with-file-aio \
    --add-module=../njs-${NJS_VERSION}/nginx \
    --add-module=../nginx-acme-${ACME_VERSION} \
    && make -j"$(nproc)" \
    && make install

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION}
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates libpcre2-8-0 zlib1g libssl3t64 \
    && rm -rf /var/lib/apt/lists/*
COPY --from=build /usr/local/nginx /usr/local/nginx
ENV PATH=/usr/local/nginx/sbin/:$PATH
EXPOSE 80 443
CMD ["nginx", "-g", "daemon off;"]
