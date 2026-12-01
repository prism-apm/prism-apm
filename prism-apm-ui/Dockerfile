FROM nginx:1.31.10-alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae

COPY prism-apm-ui/dist/ /usr/share/nginx/html/
COPY prism-apm-ui/docker/nginx.conf /etc/nginx/templates/default.conf.template

ENV UI_SERVER_URL=http://host.docker.internal:8080

EXPOSE 80 8066
