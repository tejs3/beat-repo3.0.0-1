# BEAT Parcel Repository 3.0.0-1

Public parcel + logo repo for **BEAT Manager**.

## Use this URL in BEAT UI

**Parcels repo:** `https://github.com/tejs3/beat-repo3.0.0-1`

Set the parcel repository URL in BEAT Manager, then Activate. Active parcel symlink:
`/opt/beat/parcels/BEAT`. Agent/server install packages use a **separate BEAT platform repo** (not listed here).

## Layout

```text
beat-repo3.0.0-1/
  README.md
  catalog.json              # parcel + component index
  logos/                    # per-service icons (no Bigtop branding)
    hdfs.png yarn.png hive.png ...
  meta/
    parcel.json             # BEAT runtime metadata
  parcels/
    README.md               # where binary .parcel lives (GitHub Releases)
```

## Binary parcels (large)

GitHub git cannot hold multi‑GB binaries. Publish `.parcel` files as
**[GitHub Releases](https://github.com/tejs3/beat-repo3.0.0-1/releases)** assets
(each file must be **&lt; 2 GiB** — split core/apps if needed).

Until the Release is uploaded, lab mirror:

`http://10.1.0.191:8080/ui/repo/BEAT-3.3.0-1.parcel`

## Stacks vs parcels

| | Path on manager | Contents |
|--|-----------------|----------|
| **Service blueprints** | `/opt/beat-manager/stacks/beat/3.3.0/services/` | role + config templates (internal) |
| **Parcels** | `/opt/beat/parcels/BEAT/` | `jars/` + `lib/<component>/` (what you install) |
| **This GitHub repo** | URL in UI | logos + catalog + release downloads |

## Role-level processes

Each component (e.g. `yarn_resourcemanager`) gets its own process dir under
`/var/run/beat-agent/process/<epoch>-yarn-yarn_resourcemanager/` with conf,
keytabs, and certs — not one process for the whole YARN service.
