# Docker Compose example as an OCI Artifact

A minimal nginx Compose distributed as an OCI artifact. Run it straight from the
registry, no need to clone this repo:

```bash
docker compose -f oci://docker.io/cruizba/nginx-oci-example-compose:latest up -d
```
