<p align="center">
  <img src="banner.png" alt="Napsy. You sleep. Your apps stay up. A bear asleep on an island across from Stockholm City Hall." width="100%">
</p>

Napsy runs your apps on servers you rent or already own. You write a Dockerfile and a small `napsy.toml`, then run one command.

```sh
napsy deploy
```

- The new version starts next to the old one and takes over only when it passes its health check.
- Every app gets a hostname and an HTTPS certificate.
- Rollbacks, encrypted secrets, volumes with a size limit, logs, alerts and a web console are included.
- It is built on Docker, Caddy, WireGuard, Postgres and Zot.

Coming from Fly.io? `napsy import` turns a `fly.toml` into a `napsy.toml` and lists every setting it changed or dropped.

**The code is not here yet.** We are getting it ready and will publish it in this organisation under the MIT licence. It is early software, so expect things to change.
