# ---------- Stage 1: build the static site ----------
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
# Install all dependencies, because the build tools are devDependencies
RUN npm ci
COPY . .
RUN npm run build

# ---------- Stage 2: serve with nginx as a non-root user ----------
FROM nginxinc/nginx-unprivileged:alpine
# Replace the default site config with one that handles React routes
COPY nginx.conf /etc/nginx/conf.d/default.conf
# Copy only the built files from stage 1
COPY --from=builder /app/dist /usr/share/nginx/html

USER 101
EXPOSE 8080

# Check every 30 seconds that nginx serves the home page
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -qO- http://localhost:8080/ > /dev/null || exit 1