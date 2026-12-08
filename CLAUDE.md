# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Unraid Community Applications (CA) content, published from GitHub user `7a6163`. There is no build and no tests: the files are fetched by Unraid straight from `raw.githubusercontent.com/7a6163/unraid-templates/main/...`, so whatever is on `main` is live. The only CI is the daily plugin bump (below).

- `templates/*.xml`: Docker container templates (`<Container version="2">`). Each points at the upstream project's official image; this repo ships only the Unraid configuration.
- `plugins/*.plg`: Unraid plugins that install a tool on the host.
- `plugins/*.xml`: CA wrapper (`<Plugin>`) for each `.plg`, so CA can list it.
- `ca_profile.xml`: the maintainer profile CA shows.

## Validate

The only check is that every file parses:

```sh
for f in ca_profile.xml templates/*.xml plugins/*.xml plugins/*.plg; do xmllint --noout --noent "$f"; done
```

## Adding or changing things

- New container template: add `templates/<app>.xml`, a row in the README table, and the app in the `Apps:` line of `ca_profile.xml`. Set `<TemplateURL>` to its own raw GitHub URL.
- New plugin: add both `plugins/<name>.plg` and `plugins/<name>.xml`, plus a row in the README plugins table. The `.xml` `<PluginURL>` must match the `.plg`'s `pluginURL`.
- Plugin icons: CA shows the `.xml` `<Icon>` URL, but the Unraid Plugins page only shows a local `.png` named in the `.plg`'s `icon=`. So add a ~128px `plugins/images/<name>.png`; the `.plg` downloads it to the flash drive and copies it next to README.md (see yazi.plg).
- Multi-paragraph `<Overview>` text uses `&#xD;` for line breaks.

## Plugin (.plg) pattern

Values live in `<!ENTITY>` declarations at the top and are referenced as `&name;` throughout. `upstream` is the upstream release (used in the download URL); `version` is the plugin version Unraid compares to offer updates. It equals `upstream`, plus `.N` for plugin-only changes (`0.46.1.1`). Every change users should get needs a `version` bump, or installed copies never update.

- New upstream release: `.github/workflows/bump-plugins.yml` checks daily and opens a PR that does this, for every `.plg` whose `<URL>` is `https://github.com/OWNER/REPO/releases/download/v&upstream;/&ENTITY;`. By hand: set `upstream` and `version` to it, download the release asset and put its SHA256 in `sha256` (Unraid refuses the file if it doesn't match).
- Always add a `###<version>` entry at the top of `<CHANGES>`.

The download is cached under `/boot/config/plugins/<name>/<upstream>/` on the flash drive so the plugin reinstalls offline at boot; the install script deletes other cached versions but must keep `config/`. `/root` is in RAM on Unraid, so anything that must survive a reboot (zellij's `/root/.config/zellij`) is symlinked to the flash drive by the install script, which reruns at every boot. Inline scripts are XML: write `&amp;` for a literal `&` (so avoid `&&`). The `Method="remove"` block must undo everything the install did.
