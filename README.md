# Headless Syncstr deployment

Deploy the standalone Rust node from [Syncstr](https://github.com/asonas/syncstr/tree/bfa3cf0da141f73f19e5cd6eb68b430e1301911e/headless) behind a Tailscale sidecar, as [ADR 0008](https://github.com/asonas/syncstr/blob/bfa3cf0da141f73f19e5cd6eb68b430e1301911e/docs/adr/0008-one-primary-host-over-a-private-network.md) describes. The Compose build uses application source at a fixed commit. Its inline Dockerfile temporarily overrides the upstream recipe to pin `webpki-roots` to 1.0.10 and remove the affected emSign G3 and AAA cross-sign trust paths from the OS store (Mozilla incident 2083449). It builds with the `p2p` feature, which the read API needs to serve playlists, and keeps the upstream dependency notices. This requires Compose with `dockerfile_inline` support. Restore the upstream Dockerfile after the pinned source includes both fixes; do not remove this override based only on an application version bump.

## How it runs

- The `tailscale` sidecar joins the tailnet in userspace and keeps its identity in the NAS state directory. Its Serve configuration publishes HTTPS on port 443 of its tailnet name and proxies every path to `http://127.0.0.2:8441`, and HTTPS on port 8444 to `http://127.0.0.2:8442`.
- The `syncstr` container shares the sidecar's network namespace. It serves the token-free `/api/v1` on `127.0.0.2:8441`, the read-only library search for agents (MCP at `/mcp`) on `127.0.0.2:8442`, and the legacy `/v4` API on `127.0.0.2:8443`. Nothing listens on the NAS's LAN address.
- Userspace tailscaled forwards a tailnet connection to any port that Serve does not handle to `127.0.0.1` at the same port. The node therefore listens on `127.0.0.2`, so a device on the tailnet reaches only what Serve proxies, `/api/v1`, and not `/v4`. This assumes the node advertises no subnet routes and does not run Tailscale SSH. Do not move either listener to `127.0.0.1`.
- The tailnet policy is the only control over who reads the library and who changes album covers. Every device that the effective policy lets reach the sidecar's TCP port 443 reads the whole library and can set or clear an album's cover with `PUT` and `DELETE /api/v1/albums/{id}/artwork`, as the owner accepted in the [host API design](https://github.com/asonas/syncstr/blob/bfa3cf0da141f73f19e5cd6eb68b430e1301911e/docs/host-api-design.md#changes-from-devices). Check the policy before deploying, and allow only TCP 443 to this node.
- An agent such as Muse joins the tailnet as a tagged device and needs only TCP 8444, where it can ask whether the library holds an album and nothing else ([library search for agents](https://github.com/asonas/syncstr/blob/bfa3cf0da141f73f19e5cd6eb68b430e1301911e/docs/host-api-design.md#library-search-for-agents)). Grant the agent's tag TCP 8444 alone, make sure no broader rule gives that tag port 443, and give other devices 8444 only if they need it. The container log records each request to it with the client's `User-Agent`.
- The legacy LAN listener, P2P transfer and rendezvous announcements are gone, and so is the earlier tailnet route to token-authenticated `/v4` catalog and audio reads. Clients that used them stop working until they move to `/api/v1`.

## Coolify

Create a Git-based Docker Compose application with branch `main`, Base Directory `/`, and Compose Location `/docker-compose.yml`. Use the NAS server. Do not assign a proxy domain.

Set `SYNCSTR_API_ADDRESS` to the sidecar's tailnet HTTPS origin, such as `https://music.example.ts.net`; the example is fictional. The node reports it to devices in library information and refuses to start without it. Set `SYNCSTR_UID` and `SYNCSTR_GID` if the data directories are not owned by 1000.

Create the host directories listed under `volumes` in `docker-compose.yml` before the first deployment, owned by the configured numeric UID/GID with mode 0700, and keep them outside Coolify's repository checkout. Absolute bind mounts avoid host-path interpolation and external-volume rewriting in older Coolify parsers.

The Tailscale state directory must hold an enrolled node before the first deployment, because the Compose file passes no auth key. Only one running daemon may use that identity.

`syncstr` runs inside the sidecar's network namespace. Whenever the sidecar container restarts or is recreated, including an automatic restart, recreate both services (`docker compose up -d --force-recreate`). Restarting `syncstr` alone is not enough: it keeps running in the old namespace, where Serve cannot reach it.

Do not reuse an app's SQLite database or an existing music directory. The node stores uploaded originals in its own object store; it does not scan existing music. Do not run two node processes against the same data directory.

## First deployment

The node still needs an identity for its loopback `/v4` listener. Initialize it once before the first start:

```sh
cp .env.example .env
# Edit .env for this host before continuing.
# The identity bind source in docker-compose.yml:
SYNCSTR_IDENTITY_DIRECTORY=/mnt/data/syncstr-headless/identity
docker compose build
docker compose up -d tailscale
docker compose run --rm \
  --volume "$SYNCSTR_IDENTITY_DIRECTORY:/identity:rw" \
  syncstr init --identity /identity --host 127.0.0.2
docker compose up -d
```

`syncstr` needs the sidecar's namespace even for `init`, so start the sidecar first.

Initialization never overwrites an existing identity, so an existing deployment keeps its identity. If Coolify builds first, the first launch fails until initialization is done; run `init` with the built image and restart the application.

The container runs without root or extra capabilities, with a read-only root filesystem, writable `/data`, and read-only `/identity`. Verify these settings in the running container after deployment.

## Verification

From a device the tailnet policy allows, request `https://<tailnet name>/api/v1/library`. Expect 200, the library id this host already had, and `host.address` naming the same origin as `SYNCSTR_API_ADDRESS` (the node normalizes it, so compare the scheme, host and port rather than the exact string); a new library id means `/data` points at the wrong directory. Then request `/api/v1/catalog`. A method other than `GET` on a read route answers 405, and an unknown path answers 404. A `DELETE` to `/api/v1/albums/<any id>/artwork` without `If-Match` answers 428 `precondition-required` and changes nothing (a `PUT` checks its image first, so an empty one answers 422), which confirms that the deployed version has the artwork route. From a device allowed TCP 8444, a `POST` to `https://<tailnet name>:8444/mcp` with a JSON-RPC `initialize` request answers 200 with a `protocolVersion`, and a `GET` answers 405. No connection opens to the tailnet name on ports 8441, 8442 or 8443: it is refused, or times out when the policy blocks those ports. From the NAS's LAN, nothing answers on the old Syncstr ports.

Stop the application before backing up the persistent directories. Redeployments must keep the same mounts.
