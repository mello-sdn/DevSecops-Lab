FROM nginxinc/nginx-unprivileged:1.30-alpine-slim@sha256:5d8bb9437d74a600ec5dbf90c035451c724dc33eac8d3a71078f6f8612c345f6

# Workaround temporaire : l'image upstream est restée en nginx 1.30.6 (CVE-2026-123007, CVE-2026-123633...)
# et fige cette version dans /etc/apk/world, donc "apk upgrade" seul ne met pas nginx à jour.
# À retirer quand le digest upstream embarque nginx >= 1.30.7 (ligne non suivie par Renovate)
USER root
RUN apk upgrade --no-cache \
    && apk add --no-cache -X https://nginx.org/packages/alpine/v3.24/main nginx=1.30.9-r1
USER 101

COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]
