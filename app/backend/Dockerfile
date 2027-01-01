FROM node:26-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33 AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

FROM node:26-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33

ENV NODE_ENV=production

# npm is only needed at build time: remove it entirely from the runtime image
# (partially deleting its modules makes the first "npm run" of a new container crash)
# apk upgrade: busybox CVE-2026-124747 is fixed in Alpine but not yet in the base image
RUN apk upgrade --no-cache \
    && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

WORKDIR /app

COPY --from=builder /app/node_modules ./node_modules

COPY . .

USER node

EXPOSE 5000

CMD ["node", "server.js"]
