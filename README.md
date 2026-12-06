# cloady-node

Xray (VLESS + WebSocket) service for deployment on Cloady's free tier.
Cloady terminates HTTPS at its edge and routes the app's public hostname to
the service's published web port (8080).

## Files

- `docker-compose.yml` — one service, built from the Dockerfile, publishing
  port 8080, declared at 0.25 vCPU / 256 MB so the workspace stays inside
  Cloady's free allowance (0.5 vCPU / 1 GB RAM / 5 GB SSD total).
- `Dockerfile` — Alpine + official Xray-core release binary.
- `entrypoint.sh` — writes `config.json` from environment variables, then runs Xray.

## Environment variables (set in the Cloady dashboard, Settings → Environment)

| Name | Notes |
| --- | --- |
| `UUID` | VLESS client id — treat as the node's password, keep private. Set only in the dashboard, never commit it here. |
| `WS_PATH` | `/cloady` (the entrypoint default is the same). |
| `PORT` | Set to `8080` by the compose file. |

## Deploy on Cloady

1. Sign in at cloady.com (email code) — the first sign-in creates a workspace.
2. Deploy the first app in a region that offers the **free tier**
   (Germany `eu1` preferred) so the workspace becomes the free workspace.
3. New application → GitHub repository → this repo. Set the environment
   variables above, then Deploy. The app card must show $0 / free allowance
   before deploying.
