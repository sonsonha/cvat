# NOVA CVAT (sonsonha/cvat)

- Fork: https://github.com/sonsonha/cvat
- Branch: `nova/v2.41.0` (from upstream tag `v2.41.0`)
- Baseline images: `sonsonha/cvat-server:v2.41.0-nova.0`, `sonsonha/cvat-ui:v2.41.0-nova.0`  
  (`.0` = vanilla upstream; retagged from `cvat/*:v2.41.0` until first custom build)

## Smoke (parallel, fresh volumes)

```bash
cd /home/sonha/src/cvat
CVAT_HOST=127.0.0.1 CVAT_VERSION=v2.41.0-nova.0 \
  docker compose -p cvatnova -f docker-compose.yml -f docker-compose.nova.yml up -d
# UI/API via Traefik: http://127.0.0.1:28080
```

Smoke verified 2026-12-11: `/api/server/about` and UI return 200 (CVAT 2.41.0). Prod stack untouched.

## Push branch (needs GitHub auth on this machine)

```bash
cd /home/sonha/src/cvat
gh auth login   # or SSH remote
git push -u origin nova/v2.41.0
```

## After custom commits

Build server/UI from this tree, tag `v2.41.0-nova.N`, update `CVAT_VERSION`, redeploy.
