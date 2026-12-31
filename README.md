# get.torqbit.com

The installer scripts for [Torqbit](https://github.com/torqbit/torqbit), served at https://get.torqbit.com:

```bash
curl -fsSL https://get.torqbit.com | sh              # macOS and Linux
irm https://get.torqbit.com/install.ps1 | iex         # Windows (PowerShell)
```

| File | Serves |
|---|---|
| `docs/index.html` | a copy of `install.sh`, so `/` hands out the script |
| `docs/install.sh` | the macOS / Linux installer |
| `docs/install.ps1` | the Windows installer |
| `docs/CNAME` | the custom domain for GitHub Pages |
| `docs/.nojekyll` | serve the files as they are, without Jekyll |

The scripts download Torqbit from the [GitHub releases](https://github.com/torqbit/torqbit/releases) and verify its SHA-256 checksum. A new release needs no change here.

## Hosting

GitHub Pages, from the `docs/` folder of `main`, so every push publishes. DNS: a `CNAME` record for `get` at Namecheap pointing to `torqbit.github.io`, with **Enforce HTTPS** on in Settings → Pages.

## Updating

The scripts live in [`scripts/`](https://github.com/torqbit/torqbit/tree/main/scripts) of the main repository. Copy them here after a change:

```bash
cp ../torqbit-os/scripts/install.sh docs/install.sh
cp ../torqbit-os/scripts/install.sh docs/index.html
cp ../torqbit-os/scripts/install.ps1 docs/install.ps1
```
