FROM ghcr.io/home-assistant/base:latest

RUN apk add --no-cache nginx openssl

COPY rootfs /

CMD [ "/run.sh" ]
