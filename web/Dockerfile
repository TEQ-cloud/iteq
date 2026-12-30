FROM node:24-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# nginx 1.30 is the current stable branch (1.29 is end-of-life and its image no
# longer gets rebuilt). The slim variant leaves out curl, libxml2, libxslt, tiff
# and friends: iTEQ only serves files and proxies, so they were never used and
# only showed up as scanner findings. `apk upgrade` patches what remains, but
# only at build time — a published image still ages until the next release.
FROM nginx:1.30-alpine-slim
RUN apk upgrade --no-cache
# Shipped as a template: the entrypoint substitutes ${API_UPSTREAM} at startup.
COPY nginx.conf /etc/nginx/templates/default.conf.template
COPY security-headers.conf /etc/nginx/snippets/security-headers.conf
ENV API_UPSTREAM=iteq-api:8080
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
