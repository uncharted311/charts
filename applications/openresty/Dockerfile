# Builds CrowdSec's official OpenResty Bouncer directly on top of the minimal
# upstream OpenResty Alpine image so Nginx/OpenSSL security updates arrive without
# waiting for downstream bouncer image rebuilds and without build-tooling bloat
# (no gcc, perl, luarocks, gettext, or curl in the final runtime image).

# renovate: datasource=github-releases depName=crowdsecurity/cs-openresty-bouncer
ARG CS_OPENRESTY_BOUNCER_VERSION=v1.2.5

FROM docker.io/openresty/openresty:1.31.9.1-alpine AS bouncer-src
ARG CS_OPENRESTY_BOUNCER_VERSION

RUN apk add --no-cache git gettext \
    && git clone --depth 1 --branch "${CS_OPENRESTY_BOUNCER_VERSION}" \
        https://github.com/crowdsecurity/cs-openresty-bouncer.git /tmp/cs-openresty-bouncer \
    && LUA_LIB_VERSION="$(sed -n 's/^ARG[[:space:]]\{1,\}LUA_LIB_VERSION=\([^[:space:]]*\).*$/\1/p' /tmp/cs-openresty-bouncer/Dockerfile | head -n1)" \
    && LUA_LIB_VERSION="${LUA_LIB_VERSION:-v1.0.19}" \
    && git clone --depth 1 --branch "${LUA_LIB_VERSION}" \
        https://github.com/crowdsecurity/lua-cs-bouncer.git /tmp/lua-cs-bouncer \
    && SSL_CERTS_PATH=/etc/ssl/certs/ca-certificates.crt envsubst '$SSL_CERTS_PATH' \
        < /tmp/cs-openresty-bouncer/openresty/crowdsec_openresty.conf > /tmp/crowdsec_openresty.conf \
    && sed -i '1 i\resolver local=on ipv6=off;' /tmp/crowdsec_openresty.conf

FROM docker.io/openresty/openresty:1.31.9.1-alpine

RUN apk upgrade --no-cache \
    && apk add --no-cache ca-certificates \
    && mkdir -p /etc/crowdsec/bouncers /var/lib/crowdsec/lua/templates /etc/nginx/conf.d /usr/local/openresty/lualib/plugins/crowdsec \
    && rm -rf /usr/local/openresty/nginx/html/* /etc/nginx/conf.d/default.conf

COPY --from=bouncer-src /tmp/cs-openresty-bouncer/vendor/lua-resty-http/lib/ /usr/local/openresty/lualib/plugins/crowdsec/
COPY --from=bouncer-src /tmp/lua-cs-bouncer/lib/ /usr/local/openresty/lualib/
COPY --from=bouncer-src /tmp/lua-cs-bouncer/templates/ /var/lib/crowdsec/lua/templates/
COPY --from=bouncer-src /tmp/lua-cs-bouncer/config_example.conf /etc/crowdsec/bouncers/crowdsec-openresty-bouncer.conf
COPY --from=bouncer-src /tmp/crowdsec_openresty.conf /etc/nginx/conf.d/crowdsec_openresty.conf
COPY --from=bouncer-src /tmp/cs-openresty-bouncer/docker/docker_start.sh /docker_start.sh

RUN chmod +x /docker_start.sh

ENTRYPOINT ["/bin/sh", "/docker_start.sh"]
