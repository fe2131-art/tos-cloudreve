# Cloudreve for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Cloudreve](https://github.com/cloudreve/Cloudreve)
— a self-hosted file management and private cloud system
with multi-user accounts, share links and WebDAV — for
TerraMaster NAS devices running TOS 7.0+.

Single container with embedded SQLite, no external
database. Packaged from the official Cloudreve container
image, `cloudreve/cloudreve:4.19.1` (free community
edition; no Pro license is included). Files, the database
and configuration live in the TOS data folder. The first
download is large (about 570 MB).

## License

Cloudreve is licensed under the **GNU General Public
License v3.0**; see `upstream-LICENSE.txt`.

## First run

No account or default password is packaged: the first
registered account becomes the administrator, so register
immediately after installing, before anyone else can. It
serves plain HTTP, so credentials and files travel
unencrypted; use it only on a trusted LAN and never expose
it to the internet. The bundled aria2 remote downloader's
peer port is not published, so its peer connectivity is
limited. Back the data folder up with the rest of the NAS
data.

Only the web port is published (18142 → 5212).

## Package contents

The submitted package (`cloudreve-fe2131art.tar.gz`,
attached to this repository's Releases) follows the TOS 7
Application Development Guide: `config.ini`,
`cloudreve-fe2131art.lang`, `cloudreve-fe2131art.svg` and
`docker-compose.yml` at the archive root. Rebuild it
deterministically with:

```bash
python3 build_packages.py
```

## Support

- Cloudreve project:
  https://github.com/cloudreve/Cloudreve
