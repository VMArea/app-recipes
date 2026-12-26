<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
  <img src=".github/assets/banner-light.png" alt="VMArea app recipes: self-hosted apps on a fresh Ubuntu 24.04 server" width="100%">
</picture>

# App recipes

[![lint](https://img.shields.io/github/actions/workflow/status/VMArea/app-recipes/lint.yml?branch=main&label=lint&style=flat-square&labelColor=0B0C0E)](https://github.com/VMArea/app-recipes/actions/workflows/lint.yml)
[![Number of apps](https://img.shields.io/github/directory-file-count/VMArea/app-recipes/apps?type=dir&label=apps&style=flat-square&labelColor=0B0C0E&color=C6F432)](apps)
[![Last commit](https://img.shields.io/github/last-commit/VMArea/app-recipes?style=flat-square&labelColor=0B0C0E&color=C6F432)](https://github.com/VMArea/app-recipes/commits/main)
[![License: MIT](https://img.shields.io/github/license/VMArea/app-recipes?style=flat-square&labelColor=0B0C0E&color=C6F432)](LICENSE)

Install scripts for self-hosted apps on a fresh Ubuntu 24.04 server. One command installs one app, creates its admin account and prints the login once.

<p>
  <a href="#apps"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/docs-dark.svg"><img src=".github/assets/docs-light.svg" alt="" width="16" height="16" align="absmiddle"></picture>&nbsp;Apps</a>&nbsp;&nbsp;
  <a href="SECURITY.md"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/security-dark.svg"><img src=".github/assets/security-light.svg" alt="" width="16" height="16" align="absmiddle"></picture>&nbsp;Security</a>&nbsp;&nbsp;
  <a href="https://github.com/VMArea/app-recipes/issues"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/support-dark.svg"><img src=".github/assets/support-light.svg" alt="" width="16" height="16" align="absmiddle"></picture>&nbsp;Issues</a>
</p>

## Quick start

Use a new x86_64 server with root access. The scripts install packages, write service configuration and use ports 80 and 443, so do not run them on a server that already does something else.

```sh
git clone https://github.com/VMArea/app-recipes.git
cd app-recipes
sudo ./install.sh --list
sudo ./install.sh nextcloud --domain cloud.example.com
```

The DNS record of the domain must already point to the server. Leave `--domain` out to use the server's IP address; most apps then have a self-signed certificate.

| Option | Meaning |
|---|---|
| `--domain <name>` | Use this domain, with a certificate from Let's Encrypt |
| `--public-ip <ipv4>` | The address to show when the server is behind NAT |
| `--credentials-file <path>` | Write the login to this file instead of the screen |

The scripts do not set up a firewall. Open SSH and the ports in the table yourself.

## Apps

| App | Name | Version | Ports |
|---|---|---|---|
| AnythingLLM | [`anythingllm`](apps/anythingllm) | 1.18.0 | 80, 443 |
| Docker CE | [`docker-ce`](apps/docker-ce) | 29.9.2 | none |
| Ghost | [`ghost`](apps/ghost) | 6.72.0 | 80, 443 |
| Gitea | [`gitea`](apps/gitea) | 28.2.0 | 80, 443 |
| Grafana + Prometheus | [`grafana-prometheus`](apps/grafana-prometheus) | 13.2.4, Prometheus 3.15.1 | 80, 443 |
| LEMP stack | [`lemp`](apps/lemp) | Ubuntu 24.04 packages | 80 |
| LibreChat | [`librechat`](apps/librechat) | 0.8.8 | 80, 443 |
| Nextcloud | [`nextcloud`](apps/nextcloud) | 35.0.2 | 80, 443 |
| Ollama + Open WebUI | [`ollama-open-webui`](apps/ollama-open-webui) | Open WebUI 0.12.3, Ollama 0.40.11 | 80, 443 |
| Portainer CE | [`portainer-ce`](apps/portainer-ce) | 2.45.3 | 80, 443 |
| Uptime Kuma | [`uptime-kuma`](apps/uptime-kuma) | 2.5.7 | 80, 443 |
| Vaultwarden | [`vaultwarden`](apps/vaultwarden) | 1.37.4 | 80, 443 |
| WireGuard (wg-easy) | [`wg-easy`](apps/wg-easy) | 15.4.0 | 80, 443, 51820/udp |
| WordPress | [`wordpress`](apps/wordpress) | 7.1.3 | 80 |

The `recipe.json` in each folder has the smallest server it was tested on, the versions of its other parts and their licenses.

## Good to know

- Versions are pinned. Container images are pinned by digest, and other downloads are checked against a published checksum or fingerprint.
- Passwords are generated on the server and do not leave it. They are not in the install log.
- Databases and other internal services do not listen on the public address.
- After a failure you can run the script again. There is no uninstaller.

The scripts work on any server you control, at [VMArea](https://vmarea.com/en/vms/) or elsewhere.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add or update an app. Report security problems as described in [SECURITY.md](SECURITY.md).

## License

The scripts are [MIT](LICENSE) licensed. Copyright 2026 RENEWBYTE LABS LTD.

The apps are installed unmodified from their own projects and keep their own licenses. Check them before you rely on an app: Open WebUI, for example, does not allow you to remove its name and logo, and the AGPL apps (Grafana, Nextcloud, Vaultwarden, wg-easy) ask you to offer the source of a modified version to its users. Product names and logos belong to their owners, who are not affiliated with this project and do not endorse it.
