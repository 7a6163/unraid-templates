# unraid-templates

Unraid Community Applications templates. Each file in `templates/` is one app and points at the upstream project's official image.

| App | Image | Upstream |
|---|---|---|
| SmartDNS | `pymumu/smartdns` | https://github.com/pymumu/smartdns |

## Plugins

Each file in `plugins/` installs a tool on the Unraid host. Install from **Plugins → Install Plugin** with the raw URL.

| Plugin | Installs | Upstream | URL |
|---|---|---|---|
| yazi | `yazi` and `ya` static binaries in `/usr/local/bin` | https://github.com/sxyazi/yazi | `https://raw.githubusercontent.com/7a6163/unraid-templates/main/plugins/yazi.plg` |
| zellij | `zellij` static binary in `/usr/local/bin` | https://github.com/zellij-org/zellij | `https://raw.githubusercontent.com/7a6163/unraid-templates/main/plugins/zellij.plg` |

Template problems: open an issue here. Problems with the software itself: report upstream.
