# ---------- Stage 1: install dependencies ----------
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
# Install only production dependencies (no devDependencies)
RUN npm ci --omit=dev

# ---------- Stage 2: runtime image ----------
FROM node:20-alpine
ENV NODE_ENV=production
WORKDIR /app

# Create a non-root user and group
RUN addgroup -S app && adduser -S app -G app

# Copy only the installed modules from stage 1, then the app code
COPY --from=builder --chown=app:app /app/node_modules ./node_modules
COPY --chown=app:app . .

USER app
EXPOSE 5000

# Check every 30 seconds that the app answers on /health
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
    CMD wget -qO- http://localhost:5000/healthz || exit 1

CMD ["node", "src/server.js"]