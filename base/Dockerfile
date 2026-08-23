FROM debian:bookworm-slim

RUN apt-get update &&  \
    apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      gcc \
      git \
      gnupg \
      iproute2 \
      jq \
      libc6-dev \
      openssh-client \
      unzip \
      zip \
      ## Shared libraries Chromium needs at runtime.
      ## Playwright downloads its own browser binaries, but never the system
      ## libraries they link against — browser tests here otherwise fail at
      ## launch with "error while loading shared libraries: libglib-2.0.so.0"
      ## and exit code 127. fonts-liberation keeps rendered text from
      ## collapsing to blank boxes in screenshots.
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

RUN install -m 0755 -d /etc/apt/keyrings && \
    curl -fsSL https://mise.jdx.dev/gpg-key.pub | gpg --dearmor -o /etc/apt/keyrings/mise.gpg && \
    chmod a+r /etc/apt/keyrings/mise.gpg && \
    echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/mise.gpg] https://mise.jdx.dev/deb stable main" > /etc/apt/sources.list.d/mise.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends mise && \
    rm -rf /var/lib/apt/lists/*

COPY .mise.toml /root/.config/mise/config.toml
RUN mise install

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

## Disable progress bars + colors

ENV TERM=dumb
ENV CI=true
ENV NPM_CONFIG_PROGRESS=false
ENV NO_COLOR=1

ENTRYPOINT ["/entrypoint.sh"]
