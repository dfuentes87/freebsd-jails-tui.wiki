# ZFS, Snapshots, Destroy, and Upgrade

## ZFS Panel

Open the ZFS panel with `z` from the dashboard or jail detail view, or with `s` from the template manager.

The panel is intended for exact jail datasets and template datasets. It exposes snapshot information and selected dataset properties.

## ZFS Panel Keys

- `j`/`k`: select a snapshot
- `c`: create a snapshot
- `r`: roll back to the selected snapshot after confirmation
- `n`: clone the selected jail snapshot as a new jail
- `e`: edit compression, quota, or reservation on an exact jail dataset
- `x`: refresh the snapshot list
- `esc`: cancel or return

The panel also shows snapshot details such as creation time, used size, and rollback implications.

## Cloning a Jail from a Snapshot

From the ZFS panel, use `n` on a jail snapshot to clone it as a new jail.

The clone flow is intended to create a new jail dataset from the chosen snapshot and, when requested by the workflow, write matching jail configuration for the new jail.

Use this when you want a fast branch-off copy of an existing jail state.

## Destroy Workflow

Destroy can be opened from:

- dashboard: `x`
- jail detail: `x`

The implementation is deliberately conservative. Before anything is removed, the destroy plan inspects:

- jail config location
- jail path
- running state
- ZFS dataset matches
- fallback path-safety rules when an exact dataset is not available
- `fstab` path
- `rctl` cleanup requirements

If the jail is running, the destroy flow stops it first. On failure after stop but before payload removal, the code attempts to restart the jail as rollback protection.

### Destroy Behavior

Depending on what the jail uses, destroy may:

- stop the jail
- remove runtime `rctl` rules
- remove any managed persistent `rctl.conf` block
- destroy an exact jail ZFS dataset with `zfs destroy -r`
- or remove the jail path as a non-ZFS payload only when the path passes strict safety validation
- remove the managed jail config and `fstab` file

### Important Destroy Guardrails

The current code refuses destructive path removal for shared or unsafe paths such as:

- `/`
- `/usr/local/jails`
- `/usr/local/jails/containers`
- `/usr/local/jails/media`
- `/usr/local/jails/templates`
- other clearly shared roots

It also refuses fallback destruction when the jail basename does not match the jail name or when only a non-specific parent ZFS match is available.

## Upgrade Wizard

Open the upgrade wizard with `u` from the dashboard or jail detail view.

The first screen is a workflow selector. After choosing a workflow, the wizard shows the plan and waits for confirmation.

Keys:

- `j`/`k`: select a workflow
- `enter`: confirm or execute
- `esc`: go back or leave

## Supported Upgrade Workflows

### Classic Jail Base Upgrade

Use this for classic thick jails with a dedicated root filesystem.

The workflow runs `freebsd-update` against the jail root and does not require the jail to be running.

### Thin Jail Template Upgrade

Use this for thin jails whose roots are ZFS clones of a template dataset.

The workflow:

- detects the template dataset from the clone origin
- makes the template temporarily writable
- patches the template root with `freebsd-update`
- creates a post-upgrade snapshot
- restores readonly mode

Existing thin jail clones are not automatically re-cloned afterward. Re-clone from the new template snapshot when you want child jails to pick up the new base state.

### Post-Major-Version Package Reinstall

Use this when packages inside the jail need to be rebuilt or reinstalled after a major FreeBSD version change.

The workflow runs `pkg -j <jail> upgrade -f -y`, starting the jail first when needed and stopping it again afterward if it was started by the workflow.
