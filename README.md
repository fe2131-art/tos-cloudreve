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

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-cloudreve#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
