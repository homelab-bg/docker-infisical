# docker-infisical

Self-hosted [Infisical](https://infisical.com) (secrets management) with Postgres, Redis, and a custom-built Caddy fronting it with real Let's Encrypt TLS via Route53 DNS-01 - no separate reverse-proxy stack needed alongside it.

## Services

- **Infisical**: secrets management platform
- **Postgres**: primary datastore (source of truth)
- **Redis**: caching / job queue only - no persistent volume, not primary storage
- **Caddy**: reverse proxy with automatic HTTPS, custom-built with the [`caddy-dns/route53`](https://github.com/caddy-dns/route53) plugin (not in the stock image - Caddy modules are statically linked, there's no runtime plugin loading)

## Quick Start

1. **Copy environment templates:**
```bash
cp .env.example .env
mkdir -p secrets
```

2. **Generate Infisical's master keys** (its own encryption/JWT-signing keys - generate these, don't invent them):
```bash
# Add to .env
echo "ENCRYPTION_KEY=$(openssl rand -hex 16)" >> .env
echo "AUTH_SECRET=$(openssl rand -base64 32)" >> .env
```

3. **Set the remaining values in `.env`**: `SECRETS_HOST` (the domain Caddy requests a cert for), `AWS_REGION`, and `POSTGRES_PASSWORD` - generate the latter with `openssl rand -hex 24`, not `-base64`. It gets embedded directly into `DB_CONNECTION_URI`, and base64's `/`/`+`/`=` characters break the connection string parser (confusingly, as "Invalid URL", not an auth error).

4. **Provide AWS credentials as a secrets file** (not an env var - see [Credentials](#credentials)):
```bash
cat > secrets/aws_credentials <<'EOF'
[default]
aws_access_key_id = your-access-key-id
aws_secret_access_key = your-secret-access-key
EOF
```

5. **Deploy:**
```bash
docker compose up -d --build
```

`--build` matters here, not just `up -d` - Compose won't rebuild the Caddy image just because its Dockerfile changed; without `--build` a version bump silently won't take effect.

## Credentials

Infisical's own `ENCRYPTION_KEY`/`AUTH_SECRET`/database credentials are delivered via a plain, gitignored `.env` file, deliberately not as Docker secrets files - there's no evidence Infisical supports reading these from mounted files (unlike Traefik's AWS SDK or dnsweaver in [`docker-traefik-portainer`](https://github.com/homelab-bg/docker-traefik-portainer), which do), and Infisical's own official self-hosting guide uses `.env` for these too. `.env` is gitignored and never committed - same guarantee as everything else here, just via the mechanism Infisical actually supports.

AWS credentials for Caddy's Route53 DNS-01 challenge *are* file-based (`secrets/aws_credentials`, standard AWS credentials file format) - the `caddy-dns/route53` plugin uses the standard AWS SDK credential chain, which picks up `AWS_SHARED_CREDENTIALS_FILE` automatically. Same pattern as Traefik in `docker-traefik-portainer`.

## Data Persistence

- **Postgres**: `${DATA_DIR}/postgres` - the actual source of truth, needs real persistence
- **Caddy**: `${DATA_DIR}/caddy` - its ACME account key and issued certs; without this, a restart re-issues certs and risks Let's Encrypt rate limits
- **Redis**: no persistent volume - caching/job-queue only, Infisical's own docs note this data as regenerable

`DATA_DIR` defaults to `./data` (local bind mount, fine for standalone testing) - override it in `.env` to point at durable/shared storage for anything meant to survive a host rebuild. If deployed on a Proxmox LXC/VM whose own disk is already on Ceph RBD (shared, replicated storage - what PVE HA requires anyway), the disk itself is already durable and a separate CephFS mount isn't needed on top of it.

## PAM Gateway/Relay support (optional)

Self-hosted PAM Gateways need a Relay to register through, and Infisical's backend rejects
registering a Relay at a private/internal IP address by default (SSRF protection). Since this
deployment has no public IP, `ALLOW_INTERNAL_IP_CONNECTIONS=true` is required in `.env` to allow that
- see the comment there for what else that setting relaxes before enabling it.

The Relay runs as the `relay` service, and a Gateway as the `gateway` service - both using the
official `infisical/cli` image (no separate Relay/Gateway image exists; `relay start`/`gateway start`
are subcommands of the same CLI used elsewhere in this project). Docker isn't an officially-documented
deployment method for either (only systemd/foreground CLI execution are) - this combines an official
image with the documented foreground-mode commands rather than an undocumented shortcut.

Create the Relay in the UI first (Organization Settings > Networking > Gateways - Relays have their
own section there, separate from Gateways), then fill in `RELAY_NAME`/`RELAY_ENROLLMENT_TOKEN` in
`.env`. **The Relay's "Host" field in the UI needs to be a real IP or the relay container's own pinned
name** (`docker-infisical-relay`, matching `container_name` below) - confirmed live: Docker service
names that aren't already-registered Infisical service hostnames work fine, but `127.0.0.1` doesn't
(it's self-referential from inside a *different* container, like `backend`, so the platform's
reachability heartbeat fails against it), and changing the Host value after the Relay has already
enrolled doesn't retroactively reissue its certificate - wipe `${DATA_DIR}/relay` and re-enroll with a
fresh token if the Host was wrong the first time.

Then create a Gateway in the UI, point it at that Relay, generate its own enrollment token, and fill
in `GATEWAY_NAME`/`GATEWAY_ENROLLMENT_TOKEN`. **A Gateway container here can only broker access to
whatever is network-reachable from wherever this stack itself runs** (e.g. other hosts on the same
LAN as the secrets LXC) - a Gateway that needs to reach something on a different network segment would
need to run there instead (same `infisical/cli` pattern, just not necessarily in this repo).

## Why Caddy, custom-built, not a pre-built image

Several pre-built `caddy` + `route53` images exist on Docker Hub. Deliberately not using one: this container terminates TLS in front of a secrets manager, making it one of the more security-sensitive pieces in the stack - trusting an unofficial, personally-maintained image for that is a real supply-chain question, not just a convenience trade-off. `caddy/Dockerfile` uses Caddy's own official `caddy:2.11.4-builder` + `xcaddy` pattern instead, with both the Caddy version and the plugin version pinned explicitly.

## Versions

Every image is pinned to an exact version, not `latest` - `docker-compose.yml` and `caddy/Dockerfile` are the source of truth. Bump deliberately, not automatically.
