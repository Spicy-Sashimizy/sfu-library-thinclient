# Self-hosted ntfy on TrueNAS — off-network alerts via your existing Cloudflare → NPM

> **CLOSED DEAD 2026-12-02** — archived with the OCI demo broker, its only client in this repository (`docs/deprecated/oci_demo/OCI_DEMO_DEPLOYMENT.md`). The ntfy container on the NAS is not part of OCI and was not touched by the teardown; whether it keeps running is the owner's call.

> Moved 2026-10-11 from `deploy/ntfy/` to sit beside its only consumer, the demo broker
> (`scripts/archive/demo_broker/notify.py`, `DEMO_NOTIFY_WEBHOOK`).

A tiny (256 MB / 0.5 CPU) ntfy server for private push notifications under your
own domain. Locked down (`auth-default-access: deny-all` + token) so it's safe
to expose. Reuses your **existing Cloudflare → NPM** path — no new tunnel.

> Recon (2026-05-25): no `cloudflared` runs on the NAS, but NPM does, so your
> Cloudflare is fronting NPM via DNS. These steps add ntfy to that same chain.
> If you actually expose things via a **Cloudflare Tunnel elsewhere**, use the
> "Tunnel route" note in step 4 instead.

## 1. Deploy the container (GATED — run on the NAS; docker needs sudo)
```bash
sudo mkdir -p /mnt/MAIN/sfu-library-mcp/ntfy
# put your domain in config.env (gitignored):
printf 'NTFY_BASE_URL=https://ntfy.YOURDOMAIN\nNTFY_PORT=30280\n' | sudo tee /mnt/MAIN/sfu-library-mcp/ntfy-deploy/config.env
# copy this folder to the NAS then:
cd <this folder on NAS> && sudo docker compose --env-file config.env up -d
sudo docker logs sfu-ntfy --tail 20         # expect "Listening on :80"
```

## 2. Create a token-scoped publisher (what makes exposure safe)
```bash
# a user the monitor + your phone authenticate as, limited to the alert topics:
sudo docker exec -it sfu-ntfy ntfy user add monitor          # set a password
sudo docker exec sfu-ntfy ntfy access monitor 'sfu-truenas-*' rw
sudo docker exec sfu-ntfy ntfy token add monitor             # -> prints tk_xxptoken
```
Keep that `tk_...` token. It goes in the monitor secrets and the phone app.

## 3. Point the monitor at it
```bash
echo -n "https://ntfy.YOURDOMAIN/<ntfy-topic>" | sudo tee /mnt/MAIN/sfu-library-training/secrets/notify_webhook
echo -n "tk_xxptoken"                                       | sudo tee /mnt/MAIN/sfu-library-training/secrets/notify_token
```
(The monitor's `notify()` sends `Authorization: Bearer <token>` when `notify_token` exists.)

## 4. Expose via your existing Cloudflare → NPM
> CONFIRMED topology: Cloudflare DNS → the **NPM ix-app on TrueNAS** (the app you
> already manage the reverse proxy through) → services. No standalone cloudflared.
> So this is just **one more proxy host added in the NPM app's UI** — same as your
> other apps. The NPM admin creds (`TRUENAS_NPM_ADMIN`) are yours; this doc never
> uses them — you add the host in the UI.

**Cloudflare DNS:** add an **A record `ntfy` → your home/origin IP, DNS-only (grey
cloud)** — matching the other app subdomains (gcradarr/goonpn/wg/…). NOTE: do NOT
CNAME to the apex or proxy it (orange cloud): the apex points at a different
server (landing page) whose nginx returns 404, and the apps are served DNS-only
direct to NPM behind the home IP. (This bit us on first setup, 2026-05-25.)

**NPM → New Proxy Host:**
- Domain: `ntfy.YOURDOMAIN`
- Forward: `http`  →  `<nas-ip>`  :  `30280`
- **Enable "Websockets Support"** (ntfy's app uses a persistent WS connection — required for instant push).
- SSL tab: request a Let's Encrypt cert (or use your Cloudflare origin cert), Force SSL.

> **Tunnel route (only if you front things with a Cloudflare Tunnel instead):**
> add a Public Hostname `ntfy.YOURDOMAIN` → service `http://<nas-ip>:30280`,
> and enable WebSockets in the tunnel's settings. Everything else is identical.

Cloudflare supports WebSockets through the proxy, so instant push works off-network.

## 5. Phone app
ntfy app → Settings → add server `https://ntfy.YOURDOMAIN`, log in as `monitor`
(or paste the token), then subscribe to topic `<ntfy-topic>`.

## Test
```bash
curl -H "Authorization: Bearer tk_xxptoken" -H "Title: test" \
     -d "hello from the NAS" https://ntfy.YOURDOMAIN/<ntfy-topic>
```
Should buzz your phone from anywhere.

## Don't-impede notes
256 MB / 0.5 CPU cap, own dataset directory, single host port in your free range. Does
not touch the 18 production containers or NPM's existing hosts (it only *adds* one).
