# Containers

## Build the image

- Use a multi-stage build: compile in an SDK stage, then copy only build output and production dependencies into a slim runtime stage.
```dockerfile
FROM node:24-bookworm-slim AS build
RUN npm ci && npm run build && npm prune --omit=dev
FROM node:24-bookworm-slim AS runtime
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
```
- Copy dependency manifests and install before copying source so unchanged dependency layers stay cached.
```dockerfile
COPY package*.json ./
RUN npm ci
```
- Pin the base image major version, never `latest`, and run as non-root; pin the image digest when rebuilds must be immutable.
```dockerfile
FROM node:24-bookworm-slim@sha256:<digest>
USER node
```
- Keep `.git`, dependency folders, build output, and local env files out of the build context with `.dockerignore`.
```text
.git
node_modules
dist
.env*
Dockerfile*
```
- Prefer a slim or distroless runtime to reduce attack surface; with no shell, probe the app endpoint instead of calling `curl`.
```dockerfile
HEALTHCHECK CMD ["node", "-e", "fetch('http://127.0.0.1:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
```
- Add ICU and tzdata explicitly when locale or time formatting depends on them.
```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends tzdata libicu72 && rm -rf /var/lib/apt/lists/*
```
- Inject secrets at runtime; never copy them into the image, pass them as build arguments, or bake them into layers.
