# mypanel-go-http-demo

A tiny Go HTTP service used to verify mypanel deployment flows.

- `main` branch: no Dockerfile, built by Railpack
- `docker` branch: includes a Dockerfile

Endpoints:

- `/` returns JSON
- `/healthz` returns `ok`
