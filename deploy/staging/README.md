# Staging OCPP simulator bundle

MicroOcppSimulator packaged for cloud deploys, pre-pointed at Pitvolt
staging (`wss://staging.ocpp.pitvolt.com`). One instance = ONE simulated
charger (one OCPP connection per station id); run more instances for more
chargers.

Runs the same binary as the upstream repo (built by `deploy/staging/Dockerfile`),
just with a runtime entrypoint that writes `mo_store/ws-conn.jsn` from
`STATION_ID` + `WSS_URL` env vars so one image works for any charger.

## Deploy targets at a glance

| Target             | Cost | Always-on?                      | Sims | Config                     |
| ------------------ | ---- | ------------------------------- | ---- | -------------------------- |
| Render             | free | sleeps 15 min idle, ~30s wake   | 1    | `render.yaml`              |
| Hetzner staging VM | €0\* | yes                             | N    | `docker-compose.vm.yml`    |
| Oracle Always Free | free | yes                             | N    | `oracle-cloud-init.yaml`   |
| Fly.io             | ~€0  | auto-stop/auto-start            | 1    | `fly.toml` (card required) |

\* rides the existing staging VM. **A sleeping sim = an offline charger** —
for chargers that should LOOK online all the time, prefer the VM and
Oracle; use Render for on-demand poking.

(Koyeb was dropped 2026-08: its free Starter tier closed to new signups
after the Mistral AI acquisition, Feb 2026. Google Cloud Run's free quota
is the nearest PaaS substitute if one is ever needed — but Oracle + the
VM already cover N always-on sims each, so extra chargers go there.)

Every instance needs its own station id: create the charger in the
dashboard first (Add Charger wizard shows the id), then point a sim at it.
The sim reconnects on a loop, so create-then-deploy order is forgiving.

## Hetzner staging VM bring-up (N always-on sims, €0)

```bash
ssh ops@pitvolt-staging
git clone --depth 1 https://github.com/Pitvolt/MicroOcppSimulator.git /opt/pitvolt-sim
cd /opt/pitvolt-sim/deploy/staging
cp .env.vm.example .env   # paste station ids
docker compose -f docker-compose.vm.yml up -d --build

# Persist across reboots and manual `compose down` / `docker system prune`:
# install the wrapper systemd unit and let it own the compose lifecycle.
# `restart: unless-stopped` alone only survives Docker daemon crashes -- the
# unit is what brings the fleet back after everything else.
sudo cp pitvolt-sim.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now pitvolt-sim

# UIs over Tailscale: http://pitvolt-staging:8001, :8002 (firewall keeps
# them off the public internet)
```

Add a charger = add a `sim-3` block in `docker-compose.vm.yml` + a
`SIM3_STATION_ID` line in `.env`, then `sudo systemctl restart pitvolt-sim`
(the unit runs `docker compose up -d --remove-orphans`, which picks up new
services and prunes removed ones).

## Oracle Cloud Always Free bring-up (N always-on sims)

1. Sign up at <https://oracle.com/cloud/free> (card for identity check;
   Always Free resources never bill).
2. Create instance: Ubuntu 24.04, shape `VM.Standard.A1.Flex` (1 OCPU /
   6 GB is plenty; arm64 is fine — the image builds from source). Paste
   `oracle-cloud-init.yaml` as user-data — **replace the REPLACE_ME
   station ids first**.
3. UI access: either open 8001-8009 in the VCN security list (public,
   unauthenticated — staging-only stance, same as Render) or tunnel:
   `ssh -L 8001:localhost:8001 ubuntu@<public-ip>`.
4. More chargers = more `docker run` lines (next port, new station id) —
   over SSH or by editing the cloud-init before first boot.

## First-time bring-up (Render.com — no card required)

Free web-service tier, 750 h/month, sleeps after 15 min idle, wakes in ~30s.

1. Log in at <https://dashboard.render.com> (GitHub SSO — no card asked).
2. **New → Blueprint → Connect** the `Pitvolt/MicroOcppSimulator` repo.
3. Render reads `deploy/staging/render.yaml`, creates the service, and
   deploys from `deploy/staging/Dockerfile`. First build takes ~5 min.
4. Public URL: `https://pitvolt-ocpp-sim.onrender.com` — the simulator's
   web UI. Drive charging sessions from the browser; staging
   (`stg.api.pitvolt.com`) treats it as a real charger.

Change the targeted charger from the Render dashboard → Environment →
edit `STATION_ID` → save (Render redeploys automatically).

## Alternative: Fly.io bring-up (requires a card)

```bash
brew install flyctl && flyctl auth login
flyctl launch --no-deploy --copy-config --name pitvolt-ocpp-sim \
  --org personal --region fra --config deploy/staging/fly.toml
flyctl deploy --config deploy/staging/fly.toml \
  --dockerfile deploy/staging/Dockerfile
# URL: https://pitvolt-ocpp-sim.fly.dev
```

## Retarget a different charger

- **Render**: Dashboard → Environment → edit `STATION_ID` (or `WSS_URL`) →
  save. Redeploys automatically.
- **Fly**: `flyctl secrets set STATION_ID=<new-station-id>`.

## Local dry-run without Fly

```bash
docker build -f deploy/staging/Dockerfile -t pitvolt/micro-ocpp-sim:staging .
docker run -p 8000:8000 \
  -e STATION_ID=PVE2-VAJN \
  -e WSS_URL=wss://staging.ocpp.pitvolt.com \
  pitvolt/micro-ocpp-sim:staging
# UI at http://localhost:8000
```

## Cost + safety

- Auto-stops when idle; a warm start is ~2s. Effectively free on Fly's
  hobby tier.
- Publicly reachable (no auth). Fine because it's a staging tool that can
  only drive whatever charger `STATION_ID` names. **Never** point it at
  production without adding a Fly access policy or basic auth in front.
