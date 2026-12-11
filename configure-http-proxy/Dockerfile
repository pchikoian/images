# configurable-http-proxy (CHP), rebuilt on a supported Node/Alpine base.
#
# The upstream 4.x images ship Alpine 3.18 and Node 20, both end-of-life: they
# carry CVEs that can no longer be patched (e.g. curl CVE-2026-9079/8924/8926/8927)
# and that scanners stop reporting once the distro's security feed is frozen.
# So instead of patching the upstream image we take the CHP app files (package.json,
# package-lock.json, entrypoint) from it and reinstall them on a current base.

# Base image arguments
ARG CHP_VERSION=4.6.3
ARG NODE_IMAGE=node:24.23.0-alpine3.23

FROM quay.io/jupyterhub/configurable-http-proxy:${CHP_VERSION} AS upstream

FROM ${NODE_IMAGE} AS build
WORKDIR /srv/configurable-http-proxy
COPY --from=upstream /srv/configurable-http-proxy/ ./
# follow-redirects (pulled in by http-proxy-node16): CVE-2026-40895 (<1.16.0),
# CVE-2026-111755, CVE-2026-111756 (<1.16.1), CVE-2026-116689 (<1.16.2).
RUN rm -rf node_modules test \
  && node -e 'const f="package.json",p=require("./"+f); \
       p.overrides={...p.overrides,"follow-redirects":"1.16.3"}; \
       require("fs").writeFileSync(f,JSON.stringify(p,null,2)+"\n")' \
  && npm install --omit=dev --no-audit --no-fund \
  && npm ls follow-redirects

FROM ${NODE_IMAGE}

LABEL org.opencontainers.image.source="https://github.com/jupyterhub/configurable-http-proxy"

# Pick up Alpine security fixes released since the Node image was built, and
# drop the package managers bundled with the Node image: CHP only needs `node`,
# and npm/yarn/corepack vendor many packages that would show up in scans.
RUN apk upgrade --no-cache \
  && rm -rf /usr/local/lib/node_modules /usr/local/bin/npm /usr/local/bin/npx \
            /usr/local/bin/corepack /usr/local/bin/yarn /usr/local/bin/yarnpkg /opt/yarn-* \
  && rm -rf /var/cache/apk/* /root/.npm

COPY --from=build /srv/configurable-http-proxy /srv/configurable-http-proxy
WORKDIR /srv/configurable-http-proxy

# Same runtime contract as upstream: unprivileged, proxy on 8000, API on 8001
USER 65534
EXPOSE 8000 8001
ENV PATH=/srv/configurable-http-proxy/bin:$PATH
ENTRYPOINT ["/srv/configurable-http-proxy/chp-docker-entrypoint"]
