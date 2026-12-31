# get.torqbit.com

The installer scripts for [Torqbit](https://github.com/torqbit/torqbit), served at https://get.torqbit.com:

```bash
curl -fsSL https://get.torqbit.com | sh              # macOS and Linux
irm https://get.torqbit.com/install.ps1 | iex         # Windows (PowerShell)
```

| File | Serves |
|---|---|
| `public/index.html` | a copy of `install.sh`, so `/` hands out the script |
| `public/install.sh` | the macOS / Linux installer |
| `public/install.ps1` | the Windows installer |

The scripts download Torqbit from the [GitHub releases](https://github.com/torqbit/torqbit/releases) and verify its SHA-256 checksum. A new release needs no change here.

## Hosting

DigitalOcean App Platform, as a static site with output directory `public`, deployed on every push to `main`. DNS: a `CNAME` record for `get` at Namecheap pointing to the app's `.ondigitalocean.app` address.

## Updating

The scripts live in [`scripts/`](https://github.com/torqbit/torqbit/tree/main/scripts) of the main repository. Copy them here after a change:

```bash
cp ../torqbit-os/scripts/install.sh public/install.sh
cp ../torqbit-os/scripts/install.sh public/index.html
cp ../torqbit-os/scripts/install.ps1 public/install.ps1
```
