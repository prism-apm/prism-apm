FROM nginx:1.31.11-alpine@sha256:25a0ee122bb000ec1286aa01f6dd34c8e01fb1a2c730e723398c513093cdc2c8

COPY prism-apm-ui/dist/ /usr/share/nginx/html/
COPY prism-apm-ui/docker/nginx.conf /etc/nginx/templates/default.conf.template

ENV UI_SERVER_URL=http://host.docker.internal:8080

EXPOSE 80 8066
