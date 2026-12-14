# Changelog for registry-tech-ops

All notable changes to this blueprint are recorded here. The version is also
the catalog revision to upload the blueprint as.

## 1.4.0.0 - 2026-12-14

VMs that move between the nodes of a DDPC cluster, Harbor 2.15.5, and any
administrator password. Same input and capability names as 1.3.0.0. Includes the
changes of 1.3.1.0, which was never released.

- Fixed: after the VM moved to another node, updating, reinstalling or
  uninstalling the registry failed ("Error reading SSH protocol banner"), because
  the node stored at install was used. Every step that connects to the VM now
  looks up the node first (`tech-ops/scripts/vm_node.py`). If that fails, the
  stored node is used, with a warning.
- Changed: new deployments install Harbor 2.15.5 (was 2.15.0). Existing ones keep
  their version until **Harbor Version** changes. Harbor 2.15.2 and later convert
  the built-in database from PostgreSQL 15 to 18 on their first start.
- Fixed: an update from Harbor 2.10 or older to 2.15.2 or later (or from 2.8 or
  older to 2.11 or later) is refused, with the version to go to first. Harbor
  can't take over a database that old, and would start on an empty one without an
  error. The VM checks it as well, also in a reinstall or Heal.
- Changed: `script_url` defaults to harbor-registry-installer `v1.5.0`. Existing
  deployments keep the installer they run until Script URL changes. Moving it to
  this version's default changes nothing in Harbor.
- Changed: `harbor_password` takes any printable character except a single
  quote, up to 128 characters. The installer sets a password Harbor's setup files
  would change (a `$` before a letter, `_`, `{` or `$`; a `#` after a space; a
  space or `"` at the start; a space at the end; `b64:` at the start) through
  Harbor's API, which needs at least 8 characters with a lowercase letter, an
  uppercase letter and a digit, so the form asks for those in that case. A
  single quote stays refused: DAP's fabric plugin passes settings on an
  `export` line that the blueprint single-quotes.
- Changed: a new deployment gets a generated Harbor database password (32
  letters and digits) instead of Harbor's published `root123`. Existing
  deployments keep theirs.
- Changed: the default `projects` include `jkroepke`, for RKE2's monitoring
  images. An empty list still creates no projects (installer `v1.5.0` would
  create its own list).
- Changed: moving a 1.2.0.0 deployment (installer `1bd7b54`) to installer
  `v1.4.0` or later no longer redeploys Harbor. `update_checks` warns of the
  redeploy only for a move to an older installer.

## 1.3.0.0 - 2026-11-11

Moves to harbor-registry-installer `v1.3.0`. Updates can now change Harbor:
upgrade it, create projects, renew its certificate and rotate its CA. Every
other setting stays fixed at install.

- Added: `harbor_version`, `projects`, `script_url`, `duration_days`, `debug`
  and `hide_log_output` can be changed in an update. A higher Harbor version
  upgrades Harbor after the installer dumps its database, and needs installer
  `v1.2.0` or later. A lower version is refused. Projects
  added are created, and projects removed are kept. A new Script URL downloads
  and re-runs that installer.
- Added: `ca_rotations` and `cert_renewals`. Raising one by one in an update
  rotates the CA or renews the server certificate once. An update with no change
  renews a certificate in its last 30 days (hidden input `cert_renew_before_days`).
- Added: capability `harbor_ca_cert`, Harbor's CA in PEM.
- Added: node `update_checks`, which refuses an update Harbor can't take,
  before anything runs, with the reason. The drift checks run on the
  orchestrator from the update's inputs and the state the last run recorded
  (`harbor_facts` on `install_app`), so the update's preview is right.
- Changed: the installer runs through the fabric plugin's `run_script` instead
  of `run_commands`. `run_commands` wrote every setting, the Harbor password
  included, to the deployment's event log. The scripts also delete the env file
  the plugin leaves on the VM, which holds the settings.
- Changed: a failed installer run is no longer retried. It used to re-run the
  installer for 15 minutes or more.
- Changed: in an update, a reinstall of `install_app` refuses an installer older
  than `v1.1.1`.
- Changed: `script_url` defaults to the installer's `v1.3.0` release asset.
  It gives a new CA its own ten-year lifetime (`CA_DURATION_DAYS`), dumps the
  database before an upgrade and removes the old version's images after one,
  and refuses a password docker compose would change.
- Changed: `duration_days` takes 31 to 730 days, where it took 1 to 36500.
  Installer `v1.3.0` issues server certificates for 730 days at most, because
  Apple devices reject longer ones and Harbor's web UI then fails in Safari.
  DAP refuses the update to 1.3.0.0 of a deployment with a Duration over 730
  unless the update sends a new one (tested).
- Fixed: a Harbor password starting with `@` failed when it was published as a
  capability, because the ctx proxy read it as JSON. The capabilities are now
  written as one JSON value.
- Removed: `no_drift.py`, which no node uses any more.

## 1.2.1.0 - 2026-11-06

Moves to harbor-registry-installer `v1.1.1` and fixes what was wrong in 1.2.0.0.
Updating a 1.2.0.0 deployment to it changes nothing on the VM.

- Changed: `script_url` defaults to the installer's `v1.1.1` release asset
  instead of commit `1bd7b54`. `env_precheck` checks a GitHub release asset
  against that release's `SHA256SUMS` and stops on a mismatch, and no longer
  downloads with `curl -k`. With `v1.1.1`, an unchanged re-run (a reinstall or
  Heal of `install_app`) changes nothing, a failed upgrade no longer records the
  new version, and the helper scripts it downloads are pinned too.
- Fixed: text values reached the installer through an unquoted shell `export`,
  so `$`, backticks, `\` and spaces in a password or other value were changed or
  broke the command. They are now single-quoted, and the inputs refuse a single
  quote. Host name, country, subject fields, user name, Docker CIDR and projects
  are validated.
- Fixed: a Harbor password with `$` or a `#` after a space installed, but
  Harbor's own env file expanded the `$` and cut the password at the ` #`, so
  `admin` got a different password and the install failed with HTTP 401. The
  form now refuses those, along with a leading space or `"` and a trailing
  space.
- Fixed: `env_postcheck` checked `/api/v2.0/projects` with the credentials,
  which Harbor answers with 200 for wrong credentials too, so a wrong password
  was reported as working and published. It now checks `/api/v2.0/health`, with
  retries after an install, then the credentials on `/api/v2.0/users/current`,
  and publishes only credentials Harbor accepted.
- Fixed: cleared Registry Projects could arrive as null; an empty value now
  creates no projects.
- Fixed: the README said a reinstall leaves a running Harbor alone; on 1.2.0.0
  it redeploys. The README also listed a `vm_deployment_id` input that doesn't
  exist (the target is chosen in Deploy On).
- Changed: `harbor_version` defaults to 2.15.0, the installer's default, and
  must look like `2.15.0`; `v2.15.0` used to build a broken download URL.
- Changed: in online mode the installer gets `HARBOR_FORCE_ONLINE=true`, so a
  package left on the VM by an earlier `offline-prep` deployment can't switch an
  online install to the offline package.
- Changed: a Harbor Username other than `admin` now works (installer `v1.1.0`):
  it becomes a second system administrator and needs a stronger password. The
  description says so.

## 1.2.0.0 - 2026-10-31

Safe deployment updates (Day-2). Works on a VM from edge-cloudinit-linux
1.0.0 or 1.2.0.0.

- Fixed: an update could delete the registry. `install_app`'s `stop` ran
  `uninstall-harbor`, and an update's automatic reinstall, a reinstall list or
  Heal runs `stop`. Harbor and its data are now removed only when the
  deployment is uninstalled, and only for an `install-harbor` deployment.
- Changed: an update never re-runs the installer. `env_precheck`,
  `install_app` and `env_postcheck` report no drift and have no update
  operation. Changed settings used to be ignored anyway; every input is now
  locked (see "Updating a Deployment" in the README).
- Fixed: `tech-ops/definitions.yaml` set `host_string` twice, a YAML parse
  error for strict readers. The update operation also lacked
  `enable_socks5: false`; it is gone with the update operation.
- Fixed: 13 inputs pointed at display groups that don't exist, so the form
  showed them ungrouped; they now sit in Registry Configuration and
  Self-Signed Certificates.
- Fixed: `offline_package_name` reported the old file name after an upload
  and nothing without one. It now reports the uploaded (timestamped) name,
  or the package's name when it wasn't uploaded.
- Fixed: in airgapped mode the Install Task is hidden and arrived empty, so
  the install command had no task; it now runs `install-harbor`.
- Fixed: the offline download command was logged with its password.
- Changed: `script_url` defaults to a pinned installer commit instead of the
  installer's `main` branch.
- Changed: plugin imports moved to the entry file (fabric only; edge and
  utilities were unused); unused hidden inputs removed; every constraint has
  an error message; the certificate duration, port and debug inputs are
  validated; the version label is corrected (was 4.1.0.0). Lint: the remaining
  findings are the plain-text `harbor_password` input, left for the
  credentials change (secret inputs) that follows this release.

## 1.1.5.0

Release restructure and pinning supported plugins for DAP 2.0.0.1 / DDPC 4.2.0.0 -
untested (2026-11-01).

- On branch `ddpc-4.2.0.0-snapshot`, not on `main`: the 1.2.0.0 code for DAP
  2.0.0.1 with DDPC 4.2.0.0, not tested on that platform.
- Imports only the fabric-plugin, unchanged (no pin needed).
- Tags are now blueprint versions. Each has a GitHub release named after the DAP
  and DDPC versions it was tested on, with upload-ready zips.

## 1.0.0

Catalog revision 1.0.0, before this changelog.
