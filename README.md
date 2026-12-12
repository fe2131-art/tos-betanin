# betanin for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for betanin v0.6.3,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/sentriz/betanin
Help / documentation: https://github.com/sentriz/betanin#docker
Source repository: https://github.com/fe2131-art/tos-betanin
Publisher: fe2131-art

## Package contents

The submitted package (`betanin-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `betanin-fe2131art.lang`, `betanin-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-betanin#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-betanin (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: when beets autotagging runs it sends album and artist metadata from your files to MusicBrainz (musicbrainz.org) over HTTPS to find matches, and that service sees this NAS's public IP address. Optional beets plugins and notification services you configure yourself (for example Discogs, Last.fm or Apprise targets such as email, Discord or Telegram) contact those services with the data you set up. Nothing is sent to the Betanin developers and there is no telemetry or update check. Betanin does not download, search for or share files; it only imports music files already on this NAS. Root-start exemption: the container starts as root only so the upstream entrypoint can create the app user, fix ownership of the app data folder and seed the first-start configuration; the Betanin server then drops to the unprivileged user 1000:1000 before serving requests.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: when beets autotagging runs it sends album and artist metadata from your files to MusicBrainz (musicbrainz.org) over HTTPS to find matches, and that service sees this NAS's public IP address. Optional beets plugins and notification services you configure yourself (for example Discogs, Last.fm or Apprise targets such as email, Discord or Telegram) contact those services with the data you set up. Nothing is sent to the Betanin developers and there is no telemetry or update check. Betanin does not download, search for or share files; it only imports music files already on this NAS.
