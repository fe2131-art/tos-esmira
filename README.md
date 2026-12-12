# esmira for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for esmira v3.7.6,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/KL-Psychological-Methodology/ESMira-web
Help / documentation: https://github.com/KL-Psychological-Methodology/ESMira/wiki
Source repository: https://github.com/fe2131-art/tos-esmira
Publisher: fe2131-art

## Package contents

The submitted package (`esmira-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `esmira-fe2131art.lang`, `esmira-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-esmira#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-esmira (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default this server sends nothing to the developers and there is no telemetry; studies, questionnaire answers, uploaded media, participant messages, reward codes, accounts and server configuration stay in the app data folder on this NAS only. The public about page loads its text from esmira.kl.ac.at when a visitor opens it, and participant pages link to the ESMira apps in the Google Play and Apple app stores. Optional fallback-server synchronisation (which copies study data to another ESMira server you configure), plugins and error-report forwarding stay off until an administrator configures them. The ESMira smartphone apps only connect through HTTPS under a domain name, so app-based studies need your own HTTPS reverse proxy in front of this port. Root-start exemption: The upstream image has no USER: its entrypoint chowns the data folders to www-data (33:33) on every start and Apache starts as root to bind container port 80, then its worker processes drop to www-data. Running as 33:33 would break the chown and the port 80 bind. No privileged mode, extra capabilities or docker socket are used.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default this server sends nothing to the developers and there is no telemetry; studies, questionnaire answers, uploaded media, participant messages, reward codes, accounts and server configuration stay in the app data folder on this NAS only. The public about page loads its text from esmira.kl.ac.at when a visitor opens it, and participant pages link to the ESMira apps in the Google Play and Apple app stores. Optional fallback-server synchronisation (which copies study data to another ESMira server you configure), plugins and error-report forwarding stay off until an administrator configures them. The ESMira smartphone apps only connect through HTTPS under a domain name, so app-based studies need your own HTTPS reverse proxy in front of this port.
