# Parcels (binaries)

Do **not** commit multi‑GB `.parcel` files into git.

## Publish

1. Build on lab: `python3 /opt/beat/parcels/build_beat_runtime.py --pack ...`
2. If file &gt; 2 GiB, split (CORE / APPS) before upload.
3. Create a GitHub Release `v3.3.0-1` and attach:
   - `BEAT-3.3.0-1.parcel` (or split parts)
   - `BEAT-3.3.0-1.parcel.sha256`
4. BEAT UI Download URL:
   `https://github.com/tejs3/beat-repo3.0.0-1/releases/latest/download/BEAT-3.3.0-1.parcel`

## Lab mirror (until Release is up)

`http://10.1.0.191:8080/ui/repo/BEAT-3.3.0-1.parcel`
