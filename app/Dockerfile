FROM nginxinc/nginx-unprivileged:alpine

USER root

RUN apk add --no-cache --upgrade 'brotli-libs>=1.2.1-r0'

COPY index.html /usr/share/nginx/html/index.html

USER 101

EXPOSE 8080