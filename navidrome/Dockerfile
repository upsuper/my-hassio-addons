FROM ghcr.io/home-assistant/base:latest

ARG NAVIDROME_VERSION=0.65.0
RUN apk add --no-cache ffmpeg pwgen \
    && case "$(uname -m)" in \
        aarch64) ARCH="arm64" ;; \
        x86_64) ARCH="amd64" ;; \
        *) echo "Unsupported architecture: $(uname -m)" >&2; exit 1 ;; \
    esac \
    && URL="https://github.com/navidrome/navidrome/releases/download/v${NAVIDROME_VERSION}/navidrome_${NAVIDROME_VERSION}_linux_${ARCH}.tar.gz" \
    && echo "Downloading ${URL}..." \
    && curl -fsSL "${URL}" | tar -zxvf - navidrome -C / \
    && chmod +x /navidrome

COPY rootfs /

CMD [ "/run.sh" ]
