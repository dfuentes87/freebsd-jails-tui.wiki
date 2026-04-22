# Creating Jails

## Wizard Overview

Press `c` from the dashboard to open the creation wizard.

The wizard collects:

- Jail type and identity
- Root filesystem source
- Networking
- Startup behavior
- Resource limits
- Mount points

Linux jails include an additional Linux bootstrap step before confirmation.

## Wizard Navigation

- `tab`, `shift+tab`, up, down: move between fields
- `pgup`/`pgdown`: scroll longer pages
- `enter` or right arrow: advance to the next step
- left arrow: go back
- `?`: open help
- `esc`: cancel

On wider terminals, the wizard uses a split pane with fields on the left and a field guide on the right. The field guide explains accepted formats, examples, notes, and field-specific shortcuts.

## Supported Jail Types

- `thick`
- `thin`
- `vnet`
- `linux`

The `Type` field controls which fields and prerequisite checks are shown.

## Important Fields

- `Template/Release`: accepts a local path, a release tag, or a custom `https` URL
- `Destination`: full jail root path
- `Interface`: primary network interface used by thick, thin, and Linux jails
- `Bridge`: required for VNET jails
- `Bridge policy`: `auto-create` or `require-existing`
- `Host setup`: `runtime` or `persistent`
- `IPv4` and `IPv6`: CIDR values, or `inherit` where allowed
- `Startup order`: used to update `jail_list` in `rc.conf`
- `Dependencies`: written as `depend` in `jail.conf`
- `CPU %`, `Memory`, `Max processes`: resource-limit fields
- `Mount points`: comma-separated mount targets

## Wizard Helpers

### Userland Selector

Press `ctrl+u` to open the userland selector from the `Template/Release` field.

Use it when you want to pick from discovered local userland or release download options instead of typing the value manually.

### Thin Template Selector

Thin jails require an extracted ZFS template dataset mountpoint rather than a release tag or archive file.

When the jail type is `thin`, press `ctrl+t` from the wizard to open the template manager in selection mode. Choose a template dataset mountpoint and return it to the wizard.

If no template datasets exist yet, the selector points you to create one from the current `Template/Release` value.

### Saved Wizard Templates

On the confirmation step:

- `s`: save the current wizard values as a reusable template
- `l`: load a saved template

Templates are stored in the user config directory, not in jail config files.

## Linux Jails

Linux jails add a Linux Bootstrap step with fields for:

- bootstrap preset
- bootstrap family
- bootstrap method
- release or suite
- mirror mode and mirror URL
- archive source

The wizard supports both `debootstrap`-style and archive-based bootstrap flows.

If bootstrap is skipped or fails, the detail view exposes `b` to retry after you fix the underlying issue.

## Confirmation Step

The final screen shows:

- A summary of the collected values
- Network prerequisite status
- Linux prerequisite status for Linux jails
- Resource limit prerequisite status when relevant
- A generated `jail.conf` preview
- Execution output once creation starts

Keys on the confirmation step:

- `p`: show or hide the generated `jail.conf`
- `enter`: create the jail
- left arrow: go back
- `s`/`l`: save or load templates

## What the Wizard Updates

The current implementation writes or updates:

- managed jail config under the standard jail config locations
- `rc.conf` startup ordering where requested
- `depend` entries in jail config where requested
- Linux bootstrap state needed for retry

For template-backed workflows, also see [[Template Manager]].
