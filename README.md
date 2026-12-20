# uptimeflare

A Nix flake pinning the upstream source of [UptimeFlare](https://github.com/lyc8503/UptimeFlare), a status page that runs on Cloudflare Workers.

## Artifact

`packages.default`: the upstream source tree at the pinned commit, as fetched by `fetchFromGitHub`. Nothing is built here. The flake pins and verifies source, and the consumer runs UptimeFlare's own build.

## Consuming

```nix
src = uptimeflare.packages.${system}.src;
```

## What you get

- The pin tracks commits rather than releases, so `version` has the form `0.devYYYYMMDD+g<short-revision>` and `sourceRev` records the commit it resolves to.
- UptimeFlare's own build requires Node and `npm install`. The Docker build uses `npx @cloudflare/next-on-pages`; `wrangler` is used for preview tooling. Terraform configuration is deployment tooling, not a build requirement. None of that is supplied here.
- The output is a read-only store path. A build that writes into the tree (`npm install`, or substituting a generated `uptime.config.ts`) needs a writable copy of it first.

See [LICENSE.md](LICENSE.md) for licensing and copyright, and [NOTICE.md](NOTICE.md) for the terms of upstream and distributed artifacts.
