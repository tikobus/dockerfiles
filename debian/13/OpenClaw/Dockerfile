ARG OPENCLAW_VERSION=2026.4.11

FROM docker.io/library/node:24
ARG OPENCLAW_VERSION
RUN npm i -g openclaw@${OPENCLAW_VERSION} && npm cache clean --force
EXPOSE 18789
