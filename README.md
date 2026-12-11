# json-exporter for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for json-exporter v0.8.0,
packaged unmodified from the official upstream Docker image.
Official site: https://prometheus.io/
Help / documentation: https://github.com/prometheus-community/json_exporter
Publisher: fe2131-art

## Package contents

The submitted package (`json-exporter-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `json-exporter-fe2131art.lang`, `json-exporter-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the exporter connects only to the target URL given in each /probe request, chosen by whoever calls it, sending the headers and body configured in config.yml and the NAS source IP to that target; there is no authentication by default, so anyone who can reach the port can make it fetch arbitrary LAN or loopback URLs (SSRF risk), trusted LAN only. No other third-party API calls, analytics or telemetry. Root-start exemption: the start wrapper must run as root to seed config.yml and web.yml into the TOS data folder and chown it to uid 65534, then drops privileges with setpriv; the exporter itself runs as the unprivileged nobody user uid/gid 65534

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the exporter connects only to the target URL given in each /probe request, chosen by whoever calls it, sending the headers and body configured in config.yml and the NAS source IP to that target; there is no authentication by default, so anyone who can reach the port can make it fetch arbitrary LAN or loopback URLs (SSRF risk), trusted LAN only. No other third-party API calls, analytics or telemetry.
