# Parcels (binaries)

Do **not** commit multi‑GB `.parcel` files into git.

## GitHub Release `v3.3.0-1`

https://github.com/tejs3/beat-repo3.0.0-1/releases/tag/v3.3.0-1

The full parcel is **~3.2 GiB**, which is over GitHub’s **2 GiB** per-asset limit.
Assets on the release:

- `BEAT-3.3.0-1.parcel.part.00` (~1.9G)
- `BEAT-3.3.0-1.parcel.part.01` (~1.3G)
- `BEAT-3.3.0-1.parcel.sha256`

### Reassemble

```bash
cat BEAT-3.3.0-1.parcel.part.* > BEAT-3.3.0-1.parcel
sha256sum -c BEAT-3.3.0-1.parcel.sha256
```

## Lab mirror

`http://10.1.0.191:8080/ui/repo/BEAT-3.3.0-1.parcel`
