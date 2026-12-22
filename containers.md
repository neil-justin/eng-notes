# Containers

## Images

- Multi-stage build: SDK stage compiles and publishes; slim runtime stage copies output only.
- Copy dependency manifests and restore before source; unchanged restore layer stays cached.
- Pin base image major version, never `latest`.
- Run as non-root.
- Use `.dockerignore` to keep build output, `.git`, and local artifacts out of the build context.
- Prefer slim or distroless runtime: smaller attack surface. No shell means healthchecks probe the app endpoint, not `curl`.
- Add ICU/tzdata explicitly when locale or time formatting needs them.
- Secrets are injected at runtime; never copy them, pass as build args, or bake them into layers.
