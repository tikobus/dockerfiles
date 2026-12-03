ARG BASE_DEBIAN_VERSION=13-slim
ARG CADDY_VERSION=2.11.4

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION}

ARG CADDY_VERSION
LABEL maintainer="tikobus"

# 基础依赖
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl tar \
    && rm -rf /var/lib/apt/lists/*

# 创建 caddy 用户和目录
RUN groupadd -r caddy && useradd -r -g caddy caddy && \
    mkdir -p /etc/caddy /var/lib/caddy /var/log/caddy && \
    chown -R caddy:caddy /etc/caddy /var/lib/caddy /var/log/caddy

# 下载解压 caddy
RUN curl -fsSL https://github.com/caddyserver/caddy/releases/download/v${CADDY_VERSION}/caddy_${CADDY_VERSION}_linux_amd64.tar.gz -o /tmp/caddy.tar.gz && \
    tar -xzf /tmp/caddy.tar.gz -C /usr/bin caddy && \
    chmod +x /usr/bin/caddy && \
    rm -f /tmp/caddy.tar.gz

# 验证
RUN caddy version

# 基础Caddyfile配置
COPY debian/13/caddy/Caddyfile /etc/caddy/Caddyfile

# 暴露端口
EXPOSE 80
EXPOSE 443

USER caddy

WORKDIR /var/lib/caddy

CMD ["caddy", "run", "--config", "/etc/caddy/Caddyfile", "--adapter", "caddyfile"]
