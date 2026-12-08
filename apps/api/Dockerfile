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
RUN pnpm install

# Copy source code
COPY packages/shared ./packages/shared
COPY apps/api ./apps/api

# Generate Prisma client
WORKDIR /app/apps/api
RUN /app/node_modules/.bin/prisma generate

# Build using nest cli directly from hoisted node_modules
WORKDIR /app/apps/api
RUN /app/node_modules/.bin/nest build

# Production stage — instala somente deps de producao (sem devDeps do workspace)
FROM node:20-alpine AS production

WORKDIR /app

# Install OpenSSL for Prisma
RUN apk add --no-cache openssl

# Install pnpm
RUN corepack enable && corepack prepare pnpm@latest --activate

# Somente deps de producao do pacote api (reduz superficie de CVEs e tempo de build)
# (repo nao versiona pnpm-lock.yaml — install sem --frozen-lockfile, como no builder)
COPY pnpm-workspace.yaml package.json .npmrc ./
COPY apps/api/package.json ./apps/api/
RUN pnpm install --prod --filter @pet360/api

# Copy built application
COPY --from=builder /app/apps/api/dist ./dist
COPY --from=builder /app/apps/api/package.json ./
COPY --from=builder /app/apps/api/prisma ./prisma

# Regenera o client Prisma dentro dos node_modules podados
RUN ./node_modules/.bin/prisma generate --schema=./prisma/schema.prisma

# Set environment
ENV NODE_ENV=production

EXPOSE 3001

# Run migrations and start
CMD ["sh", "-c", "./node_modules/.bin/prisma migrate deploy || true; node dist/main"]
