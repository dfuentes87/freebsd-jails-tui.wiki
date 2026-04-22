# Getting Started

## Requirements

- FreeBSD host
- Root privileges, or equivalent access through `doas` or `sudo`
- Go version compatible with the repository `go.mod` when building from source

## Build and Run

```sh
go build .
./freebsd-jails-tui
```

For development:

```sh
go run .
```

## Configuration Sources

The TUI reads configured jails from the standard FreeBSD locations:

- `/etc/jail.conf`
- `/usr/local/etc/jail.conf`
- `/etc/jail.conf.d/*`
- `/usr/local/etc/jail.conf.d/*`

User-specific TUI state is stored under:

- `$XDG_CONFIG_HOME/freebsd-jails-tui`
- or `~/.config/freebsd-jails-tui`

Saved wizard templates are stored in `templates.json` under that config directory.

## Startup Flow

On startup, the application runs an initial configuration check before opening the dashboard. This setup flow is intended to catch missing or inconsistent host configuration early.

The initial check can also be reopened later from the dashboard with `i`.

## Global Keys

These keys are available broadly outside active text-entry prompts:

- `?` or `h`: open help
- `esc`: cancel the current prompt or go back
- `ctrl+c`: quit immediately
- `q`: quit outside text input

## Navigation Conventions

Most screens reuse the same small set of controls:

- `j`/`k` or arrow keys: move through lists or scroll content
- `pgup`/`pgdown`: page through longer views
- `g`/`G`: jump to top or bottom where supported
- `enter`: open, confirm, or execute the selected action

## Main Areas

- Dashboard: list jails and launch workflows
- Jail detail: inspect one jail in depth
- Creation wizard: create thick, thin, VNET, or Linux jails
- Template manager: manage reusable ZFS templates for thin jails
- ZFS panel: inspect snapshots and dataset properties
- Upgrade wizard: run guided upgrade workflows

For screen-specific usage, continue with [[Dashboard and Jail Detail]] and [[Creating Jails]].
