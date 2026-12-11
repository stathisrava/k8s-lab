# Nginx build that runs as a non-root user (UID 101) and listens on 8080
FROM nginxinc/nginx-unprivileged:1.31-alpine

# Root is needed only to patch OS packages, then we drop it again
USER root
RUN apk upgrade --no-cache
USER 101

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 8080