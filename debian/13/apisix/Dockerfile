ARG APISIX_VERSION=3.18.0

FROM apache/apisix:${APISIX_VERSION}-debian

COPY debian/13/apisix/apisix.yaml /usr/local/apisix/conf/apisix.yaml

EXPOSE 9080 9443 9090
