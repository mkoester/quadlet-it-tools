# quadlet-it-tools

Quadlet setup for [IT Tools](https://github.com/CorentinTh/it-tools) — a collection of handy online tools for developers (`docker.io/corentinth/it-tools`).

This project was created with the help of Claude Code and https://github.com/mkoester/quadlet-my-guidelines/blob/main/new_quadlet_with_ai_assistance.md.

## Files in this repo

| File | Description |
|---|---|
| `it-tools.container` | Quadlet unit file |
| `it-tools.env` | Default environment variables |
| `it-tools.override.env.template` | Template for local overrides |

## Setup

```sh
# 1. Create service user (regular user, home in /var/lib)
sudo useradd -m -d /var/lib/it-tools -s /usr/sbin/nologin it-tools

REPO_URL=https://github.com/mkoester/quadlet-it-tools.git
REPO=~it-tools/quadlet-it-tools
```

```sh
# 2. Enable linger
sudo loginctl enable-linger it-tools

# 3. Clone this repo into the service user's home
sudo -u it-tools git clone $REPO_URL $REPO

# 4. Create quadlet directory
sudo -u it-tools mkdir -p ~it-tools/.config/containers/systemd

# 5. Create .override.env from template
sudo -u it-tools cp $REPO/it-tools.override.env.template $REPO/it-tools.override.env

# 6. Symlink all quadlet files from the repo
sudo -u it-tools ln -s $REPO/it-tools.container ~it-tools/.config/containers/systemd/it-tools.container
sudo -u it-tools ln -s $REPO/it-tools.env ~it-tools/.config/containers/systemd/it-tools.env
sudo -u it-tools ln -s $REPO/it-tools.override.env ~it-tools/.config/containers/systemd/it-tools.override.env

# 7. Reload and start
sudo -u it-tools XDG_RUNTIME_DIR=/run/user/$(id -u it-tools) systemctl --user daemon-reload
sudo -u it-tools XDG_RUNTIME_DIR=/run/user/$(id -u it-tools) systemctl --user start it-tools

# 8. Verify
sudo -u it-tools XDG_RUNTIME_DIR=/run/user/$(id -u it-tools) systemctl --user status it-tools
```

## Configuration

### Environment variables

`it-tools.env` contains the defaults:

| Variable | Default | Description |
|---|---|---|
| `TZ` | `Europe/Berlin` | Container timezone |

Override any value in `it-tools.override.env` (created from template).

To apply changes after editing the override file:

```sh
sudo -u it-tools nano ~it-tools/quadlet-it-tools/it-tools.override.env
sudo -u it-tools XDG_RUNTIME_DIR=/run/user/$(id -u it-tools) systemctl --user restart it-tools
```

## Reverse proxy (Caddy)

Add a site block to your Caddyfile:

```
it-tools.example.com {
    reverse_proxy localhost:8088
}
```

After editing the Caddyfile, reload Caddy:

```sh
sudo systemctl reload caddy
```

## Notes

- Port `8088` is bound to `127.0.0.1` only — Caddy handles TLS termination.
- IT Tools is a fully stateless static SPA — no volumes or backup are needed.
- `AutoUpdate=registry` is enabled; activate the timer once to get automatic image updates:
  ```sh
  sudo -u it-tools XDG_RUNTIME_DIR=/run/user/$(id -u it-tools) systemctl --user enable --now podman-auto-update.timer
  ```
- To prune old images automatically, enable the system-wide prune timer (see [image pruning setup](https://github.com/mkoester/quadlet-my-guidelines#image-pruning)). Replace `30` with the desired retention period in days:
  ```sh
  sudo -u it-tools XDG_RUNTIME_DIR=/run/user/$(id -u it-tools) systemctl --user enable --now podman-image-prune@30.timer
  ```
