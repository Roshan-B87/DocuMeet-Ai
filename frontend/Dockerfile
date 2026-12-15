# syntax=docker/dockerfile:1

# ════════════════════════════════════════════════════════════════
# Stage 1 — deps: install node_modules (cached until lockfile changes)
# ════════════════════════════════════════════════════════════════
FROM node:22-alpine AS deps
WORKDIR /app

COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --no-audit --no-fund


# ════════════════════════════════════════════════════════════════
# Stage 2 — builder: compile the Next.js app (standalone output)
# ════════════════════════════════════════════════════════════════
FROM node:22-alpine AS builder
WORKDIR /app

ENV NEXT_TELEMETRY_DISABLED=1

COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build


# ════════════════════════════════════════════════════════════════
# Stage 3 — runner: only the standalone server + static assets
# (no devDependencies, no source, no full node_modules)
# ════════════════════════════════════════════════════════════════
FROM node:22-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    PORT=3000 \
    HOSTNAME=0.0.0.0

# The official node image already ships a non-root "node" user
COPY --from=builder --chown=node:node /app/public ./public
COPY --from=builder --chown=node:node /app/.next/standalone ./
COPY --from=builder --chown=node:node /app/.next/static ./.next/static

USER node

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD wget -qO- http://127.0.0.1:3000/ >/dev/null || exit 1

CMD ["node", "server.js"]