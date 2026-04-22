# Template Manager

## Purpose

The template manager handles reusable ZFS template datasets for thin jails.

Open it from:

- dashboard: `t`
- thin-jail wizard flow: `ctrl+t`

When opened from the thin-jail wizard, the template manager can return the selected mountpoint back into the wizard.

## Browse Mode

Browse mode shows:

- the discovered parent template dataset
- a list of template datasets on the left
- details and safety status for the selected dataset on the right

## Browse Keys

- `j`/`k`: select a template dataset
- `enter`: apply the selected mountpoint when the manager was opened from the wizard
- `c`: create a template dataset
- `n`: manage snapshots for the selected template
- `r`: rename the selected template dataset
- `x`: destroy the selected template dataset
- `s`: open the selected template in the ZFS panel
- `ctrl+r`: refresh the dataset list
- `esc`: go back

## Creating a Template Dataset

The create flow accepts several source types:

- local directory
- local archive
- release tag
- custom URL
- named userland entry

The preview shows:

- parent dataset and mountpoint
- derived dataset and target mountpoint
- whether patching to the latest level is selected
- resolved source details
- whether the template will be readonly after creation

Keys during create:

- type to edit the source
- `p`: toggle patching
- `enter`: create the dataset, or create the proposed parent dataset first if needed
- `ctrl+r`: refresh the preview
- `ctrl+e`: edit the parent dataset and mountpoint
- `esc`: back

If the templates parent dataset is missing, the manager can propose a parent dataset and mountpoint for you.

## Renaming a Template Dataset

Rename shows the current dataset, current mountpoint, readonly status, and the derived new dataset and mountpoint.

The rename preview also shows whether saved wizard template references will be updated.

Keys:

- type the new name
- `enter`: rename
- `backspace`: edit
- `esc`: back

## Destroying a Template Dataset

Destroy shows:

- destroy scope
- snapshot count
- clone dependents
- saved wizard template references
- safety warnings

The TUI is conservative here. A dataset that is writable or still referenced is highlighted before destruction is allowed.

Keys:

- `enter`: destroy dataset
- `esc`: back

## Template Snapshot Management

Press `n` on a template dataset to enter snapshot management.

The manager lists snapshots for the selected template and supports two main flows:

- clone a snapshot into a new template dataset
- destroy a snapshot

### Snapshot Clone

Keys:

- `up`/`down`: select a snapshot
- type a new dataset name
- `enter`: clone the selected snapshot
- `ctrl+r`: refresh snapshots
- `esc`: back

The preview shows the new dataset, mountpoint, and readonly result after clone.

### Snapshot Destroy

Press `ctrl+x` from snapshot clone mode to switch into snapshot-destroy mode.

Keys:

- `up`/`down`: select a snapshot
- `enter`: destroy the selected snapshot
- `ctrl+r`: refresh snapshots
- `esc`: back

Snapshot destroy is blocked when:

- current jails use datasets cloned from that snapshot
- the snapshot still has clone dependents

## Readonly Expectations

The template manager treats readonly template datasets as the normal steady state. Writable templates are called out as warnings because handbook-style template datasets should generally remain readonly except during controlled maintenance.
