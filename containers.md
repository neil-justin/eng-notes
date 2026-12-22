# Containers

## Build the image

- Use a multi-stage build: compile in an SDK stage, then copy only build output and production dependencies into a slim runtime stage.
```text
image build:
  stage build: install deps, copy source, compile, prune dev deps
  stage runtime: copy node_modules and build output from build
  set NODE_ENV=production, user=node, run node dist/server.js
```
- Copy dependency manifests and install before copying source so unchanged dependency layers stay cached.
```text
image build:
  copy manifests; install dependencies
  then copy source and build
```
- Pin the base image major version, never `latest`, and run as non-root; pin the image digest when rebuilds must be immutable.
```text
choose base image major version and digest
run runtime as non-root user
never use latest tag
```
- Keep `.git`, dependency folders, build output, and local env files out of the build context with `.dockerignore`.
```text
.dockerignore:
  exclude .git, node_modules, dist, .env*, Dockerfile*
```
- Prefer a slim or distroless runtime to reduce attack surface; with no shell, probe the app endpoint instead of calling `curl`.
```text
healthcheck:
  request app health endpoint every 30s
  exit 0 if ok else 1
```
- Add ICU and tzdata explicitly when locale or time formatting depends on them.
```text
if locale or time formatting needs system data:
  install tzdata and ICU packages in runtime stage
```
- Inject secrets at runtime; never copy them into the image, pass them as build arguments, or bake them into layers.
```text
deploy:
  inject secrets at runtime
  never copy into image, pass as build args, or bake into layers
```
