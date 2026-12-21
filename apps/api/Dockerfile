# Build stage
FROM node:20-alpine AS builder

WORKDIR /app

# Install OpenSSL for Prisma
RUN apk add --no-cache openssl

# Install pnpm
RUN corepack enable && corepack prepare pnpm@latest --activate

# Copy workspace files
COPY pnpm-workspace.yaml ./
COPY package.json ./
COPY .npmrc ./

# Copy packages
COPY packages/shared/package.json ./packages/shared/

# Copy API
COPY apps/api/package.json ./apps/api/

# Install dependencies
RUN pnpm install --filter @pet360/api...

# Copy source code
COPY packages/shared ./packages/shared
COPY apps/api ./apps/api

# Generate Prisma client
WORKDIR /app/apps/api
RUN /app/node_modules/.bin/prisma generate

# Build using nest cli directly from hoisted node_modules
WORKDIR /app/apps/api
RUN /app/node_modules/.bin/nest build

# Prod deps stage — instala somente deps de producao (pnpm fica FORA da imagem final)
FROM node:20-alpine AS prod-deps

WORKDIR /app

RUN apk add --no-cache openssl
RUN corepack enable && corepack prepare pnpm@latest --activate

# (repo nao versiona pnpm-lock.yaml — install sem --frozen-lockfile, como no builder)
COPY pnpm-workspace.yaml package.json .npmrc ./
COPY apps/api/package.json ./apps/api/
COPY apps/api/prisma ./apps/api/prisma
RUN pnpm install --prod --filter @pet360/api \
    && /app/node_modules/.bin/prisma generate --schema=./apps/api/prisma/schema.prisma

# Production stage — somente node_modules + dist, sem toolchain
FROM node:20-alpine AS production

WORKDIR /app

# OpenSSL para o Prisma + corrige CVEs de OS (musl/busybox/zlib)
# Mude APK_REFRESH para forçar novo apk upgrade quando o cache de build segurar pacotes vulneráveis
ARG APK_REFRESH=2026-12-21
RUN echo "apk refresh: ${APK_REFRESH}" \
    && apk add --no-cache openssl && apk upgrade --no-cache

# Remove toolchain npm/corepack da imagem final (app roda so `node dist/main`)
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
    /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack

COPY --from=prod-deps /app/node_modules ./node_modules
COPY --from=builder /app/apps/api/dist ./dist
COPY --from=builder /app/apps/api/package.json ./
COPY --from=builder /app/apps/api/prisma ./prisma

ENV NODE_ENV=production

EXPOSE 3001

CMD ["sh", "-c", "./node_modules/.bin/prisma migrate deploy || true; node dist/main"]
