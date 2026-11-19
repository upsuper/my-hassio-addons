FROM ghcr.io/home-assistant/base:latest

ARG SPEEDTEST_VERSION=1.2.0

RUN apk add --no-cache curl python3 \
    && case "$(uname -m)" in \
        aarch64) SPEEDTEST_ARCH="aarch64"; SPEEDTEST_SHA256="3953d231da3783e2bf8904b6dd72767c5c6e533e163d3742fd0437affa431bd3" ;; \
        x86_64) SPEEDTEST_ARCH="x86_64"; SPEEDTEST_SHA256="5690596c54ff9bed63fa3732f818a05dbc2db19ad36ed68f21ca5f64d5cfeeb7" ;; \
        *) echo "Unsupported architecture: $(uname -m)" >&2; exit 1 ;; \
    esac \
    && SPEEDTEST_URL="https://install.speedtest.net/app/cli/ookla-speedtest-${SPEEDTEST_VERSION}-linux-${SPEEDTEST_ARCH}.tgz" \
    && curl -fsSL "${SPEEDTEST_URL}" -o /tmp/speedtest.tgz \
    && echo "${SPEEDTEST_SHA256}  /tmp/speedtest.tgz" | sha256sum -c - \
    && tar -xzf /tmp/speedtest.tgz -C /usr/local/bin speedtest \
    && chmod 0755 /usr/local/bin/speedtest \
    && rm /tmp/speedtest.tgz

COPY rootfs /

CMD [ "/run.sh" ]
