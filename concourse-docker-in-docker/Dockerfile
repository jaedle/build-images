ARG BINFMT_IMAGE=tonistiigi/binfmt:latest
ARG BASE_IMAGE=jaedle/build-images-base
ARG BASE_TAG=latest

FROM debian:bookworm-slim AS binfmt-image

ARG BINFMT_IMAGE

RUN apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates skopeo && \
    rm -rf /var/lib/apt/lists/* && \
    mkdir -p /opt/binfmt && \
    skopeo copy "docker://${BINFMT_IMAGE}" "docker-archive:/opt/binfmt/binfmt.tar:${BINFMT_IMAGE}"

FROM ${BASE_IMAGE}:${BASE_TAG}

RUN install -m 0755 -d /etc/apt/keyrings && \
    curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc && \
    chmod a+r /etc/apt/keyrings/docker.asc && \
    printf 'Types: deb\nURIs: https://download.docker.com/linux/debian\nSuites: %s\nComponents: stable\nArchitectures: %s\nSigned-By: /etc/apt/keyrings/docker.asc\n' \
      "$(. /etc/os-release && echo "$VERSION_CODENAME")" \
      "$(dpkg --print-architecture)" \
      > /etc/apt/sources.list.d/docker.sources && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
      containerd.io \
      docker-buildx-plugin \
      docker-ce \
      docker-ce-cli \
      docker-compose-plugin \
      fuse-overlayfs \
    && \
    rm -rf /var/lib/apt/lists/*

## Shared libraries Chromium needs at runtime.
##
## Playwright downloads its own browser binaries, but never the system
## libraries they link against — a repo running browser tests here otherwise
## fails at launch with "error while loading shared libraries: libglib-2.0.so.0"
## and exit code 127. The list is exactly what `ldd` reports missing for
## playwright's chrome and chrome-headless-shell on this base; fonts-liberation
## keeps rendered text from collapsing to blank boxes in screenshots.

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      fonts-liberation \
      libasound2 \
      libatk-bridge2.0-0 \
      libatk1.0-0 \
      libatspi2.0-0 \
      libcairo2 \
      libcups2 \
      libdbus-1-3 \
      libgbm1 \
      libglib2.0-0 \
      libnspr4 \
      libnss3 \
      libpango-1.0-0 \
      libx11-6 \
      libxcb1 \
      libxcomposite1 \
      libxdamage1 \
      libxext6 \
      libxfixes3 \
      libxkbcommon0 \
      libxrandr2 \
    && \
    rm -rf /var/lib/apt/lists/*

COPY --from=binfmt-image /opt/binfmt/binfmt.tar /opt/binfmt/binfmt.tar

COPY docker-entrypoint.sh /docker-entrypoint.sh
RUN chmod +x /docker-entrypoint.sh

## Disable progress bars

ENV DOCKER_CLI_PROGRESS=plain
ENV COMPOSE_DOCKER_CLI_BUILD=1
ENV COMPOSE_PROGRESS=plain

ENTRYPOINT ["/docker-entrypoint.sh"]
