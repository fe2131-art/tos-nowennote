# nowennote for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for nowennote 1.6.5,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/cropflre/nowen-note
Help / documentation: https://github.com/cropflre/nowen-note
Source repository: https://github.com/fe2131-art/tos-nowennote
Publisher: fe2131-art

## Package contents

The submitted package (`nowen-note-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `nowen-note-fe2131art.lang`, `nowen-note-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-nowennote#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-nowennote (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the packaged default sends no data to any third party. The release check queries the GitHub Releases API (api.github.com) only when you open the Settings or Download screen, falling back to the official mirror download.nowen.cn on failure. AI features (OpenAI-compatible API and others) run only if you configure an API key; by default nothing is sent to any AI provider. The built-in MCP server is off by default and requires a Personal API Token to enable. WeChat and MiCloud imports and S3 storage connect only when you configure and use them. No telemetry or analytics is sent. The image bundles a minimal ffmpeg build used only for local media processing. No Docker socket is mounted and online upgrade is off. This package is not affiliated with or endorsed by the Nowen Note project.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the packaged default sends no data to any third party. The release check queries the GitHub Releases API (api.github.com) only when you open the Settings or Download screen, falling back to the official mirror download.nowen.cn on failure. AI features (OpenAI-compatible API and others) run only if you configure an API key; by default nothing is sent to any AI provider. The built-in MCP server is off by default and requires a Personal API Token to enable. WeChat and MiCloud imports and S3 storage connect only when you configure and use them. No telemetry or analytics is sent. The image bundles a minimal ffmpeg build used only for local media processing. No Docker socket is mounted and online upgrade is off. This package is not affiliated with or endorsed by the Nowen Note project.
