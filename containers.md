# Containers

## Build the image

- Use a multi-stage build: compile in an SDK stage, copy only output and production dependencies into a slim or distroless runtime.
```dockerfile
FROM node:24-bookworm-slim AS build
RUN npm ci && npm run build && npm prune --omit=dev
FROM node:24-bookworm-slim AS runtime
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
```
- Copy dependency manifests and install before source so dependency layers stay cached.
```dockerfile
COPY package*.json ./
RUN npm ci
```
- Pin the base image major or digest, never `latest`.
```dockerfile
FROM node:24-bookworm-slim@sha256:<digest>
```
- Run as non-root.
```dockerfile
USER node
```
- Exclude `.git`, dependencies, build output, and env files from the build context.
```text
.git
node_modules
dist
.env*
Dockerfile*
```
- Without a shell, probe the app endpoint instead of `curl`.
- Install ICU and tzdata explicitly when locale or time formatting needs them.
```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends tzdata libicu72 && rm -rf /var/lib/apt/lists/*
```
- Inject secrets at runtime; never copy or bake them into layers.
