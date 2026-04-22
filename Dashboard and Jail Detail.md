# Dashboard and Jail Detail

## Dashboard

The dashboard is the main landing screen after startup checks complete.

It shows:

- A summary header with total, running, and stopped jail counts plus aggregate CPU and memory
- A left-hand jail list
- A right-hand quick detail panel for the highlighted jail

If no jails are discovered, the dashboard points you to either create one with `c` or open the template manager with `t`.

## Dashboard Keys

- `j`/`k`, arrows, `pgup`/`pgdown`, `g`/`G`: move through the jail list
- `enter` or `d`: open detail view for the highlighted jail
- `c`: open the jail creation wizard
- `i`: rerun the initial config check
- `t`: open the template manager
- `s`: start or stop the highlighted jail, or all selected jails
- `R`: restart the highlighted jail, or all selected jails
- `u`: open the upgrade wizard for the highlighted jail
- `space`: toggle bulk selection on the highlighted jail
- `ctrl+a`: select all jails, or clear the current selection
- `esc`: clear the current selection
- `z`: open the ZFS panel for the highlighted jail
- `x`: open destroy confirmation for the highlighted jail
- `r`: refresh dashboard data

Bulk service actions apply to the current selection if one or more jails are marked.

## Jail Detail View

The detail screen is the main inspection view for one jail.

It combines configured values, runtime state, network information, startup policy, ZFS state, and `rctl` information. The exact sections depend on what the jail exposes and whether it is running.

The detail view is also where Linux bootstrap retry is surfaced for Linux jails.

## Jail Detail Keys

- `j`/`k`, `pgup`/`pgdown`, `g`/`G`: scroll the detail pane
- `a`: toggle advanced runtime and default parameter sections
- `n`: edit the short dashboard note for the jail
- `r`: refresh the jail detail
- `R`: restart the jail
- `u`: open the upgrade wizard
- `b`: retry Linux bootstrap for Linux jails
- `z`: open the ZFS panel
- `x`: open destroy confirmation
- `esc`: return to the dashboard

## Notes

The note editor stores a short note in managed jail configuration metadata. That note is then shown in the dashboard quick-detail panel.

## Destroy Confirmation

Destroy is a separate confirmation screen. It does not immediately delete anything when you first press `x`.

Keys on the confirmation screen:

- `enter` or `y`: stop and destroy the selected jail
- `esc` or `n`: cancel

For safety behavior and caveats around destroy, see [[Operational Notes]] and [[ZFS, Snapshots, Destroy, and Upgrade]].
