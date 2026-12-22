# web/deploy/oci -- Arkham Cards web on the Oracle VM (planned, not live)

`web/compose.azure.yaml` for the `oci-a1` Oracle VM (Ampere A1, arm64). Same project name, services (`api`, `web`, `cloudflared`), container names
and `state` volume (`arkhamcards_state`). The tunnel's ingress stays `http://web:80`, with Access required. This is on the `web-poc` branch of
`roshne/arkhamcards` only, never upstream.

**Nothing here runs today.** Merging these files publishes no image (releases are a `v*` tag push; the arm64 images come from the manual
`web-release-arm64` workflow) and changes nothing on Azure, whose timer pulls images and whose stack dir holds its own copy of the compose file.

| File | What |
|---|---|
| `compose.yaml` | `api` (`ghcr.io/roshne/arkhamcards-api`), `web` (`ghcr.io/roshne/arkhamcards-web`), both `0.2.0-arm64`, and `cloudflared` (pinned, `tunnel` profile) |

## Variables (`.env` beside `compose.yaml`, git-ignored; names only)
`ACCESS_TEAM_DOMAIN`, `ACCESS_AUD` (required); `CLOUDFLARE_TUNNEL_TOKEN` (only for `--profile tunnel`); optionally `IMAGE_TAG_ARM64` (default `0.2.0-arm64`; not
`IMAGE_TAG`, so an `.env` copied from Azure cannot pick the amd64 tag). The packages are public, so no registry login is needed.

## Memory limits
`api` 128m (about 13 MiB idle in the 2026-12-22 test), `web` 64m (about 3 MiB), `cloudflared` 64m; each equals its swap limit.

## Data and beyond compose
The `state` volume holds everyone's saved decks and settings. The phase 1 test found no database in it, but copy it anyway at cutover (`docker run --rm -v ...`
or `docker cp`). No timer is installed here: the Azure `arkhamcards-deploy` timer follows `latest`, which has no arm64 build, so bump `IMAGE_TAG_ARM64` by hand.

## Install and check
In a checkout of this branch on the VM: `cd web/deploy/oci`, create `.env`, then `docker compose up -d` (no public name; `api` and `web` must show `healthy`). Add
`--profile tunnel` only at cutover.

## Rollback
`docker compose --profile tunnel down` here, `docker compose start` on Azure, re-enable `arkhamcards-deploy.timer` if it was stopped, copy back the `state` volume if anything was written since.
