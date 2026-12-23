# LV2 plugins: downloads

Builds of Mirabilis, Filigree, Moiré, Nacre and Opaline for MOD devices: Dwarf, Duo and Duo X.

**Download page: https://markmelvin.github.io/lv2-plugins/** · or browse the
[releases](https://github.com/markmelvin/lv2-plugins/releases) directly.

**Install on a MOD unit from the browser: https://markmelvin.github.io/lv2-plugins/deploy/**
(Chrome or Edge 142+, unit connected over USB, no reboot needed).

Each archive holds one plugin folder (`Name.lv2`). To install by hand, extract it and copy
that folder to `/root/.lv2/` on the unit, e.g.
`scp -O -r Name.lv2 root@192.168.51.1:/root/.lv2/` (password `mod`), then reboot the unit.
The `.tar.gz` is the format the MOD units' own installer uses; the `.zip` has the same layout.

## How this repository is fed

It holds binaries only, and only the MOD units' (Dwarf, Duo X, Duo). Each plugin's private
repository builds every platform in GitHub Actions and, when a `v<version>` tag is pushed
there, keeps all of them in a private release of its own and creates a release here, tagged
`<plugin>-v<version>`, with the six MOD archives alone. Other platforms are never
published. That release event rebuilds the page
(`.github/workflows/site.yml` → `tools/build_site.py`). A release event runs on its
tag, which the Pages environment won't deploy from, so it re-runs the workflow on
`main` rather than deploying itself.

## The browser installer (`site/deploy.html`)

The build copies each plugin's newest MOD archives into the site (release downloads
carry no CORS headers, so the page can't fetch them from GitHub) and takes each
face screenshot from its archive. The page sends the archive, base64-encoded, to the
unit's own installer, `POST http://192.168.51.1/sdk/install`.

- The page is https and the unit is plain http on the local network. Chrome and Edge
  allow that once the user grants "local network access" to the site; Firefox and
  Safari block it as mixed content. Serving the page over http instead would not
  help: Chrome denies local network access to insecure pages.
- The unit sends CORS headers only to plain-http pages and mod.audio, so the page
  can't read its reply. It knows the unit received and processed the package, not
  whether it accepted it, and says so.
- The unit refuses to replace a plugin that is on the loaded pedalboard.

Publishing uses a GitHub App installed on this repository only, so the credential
the plugin repositories hold cannot write anywhere else.
