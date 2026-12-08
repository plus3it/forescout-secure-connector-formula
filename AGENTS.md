# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md



## Repository-specific

### Purpose

This formula installs the ForeScout Secure Connector agent on RedHat-family Linux (`FORMULA` lists RedHat and CentOS). The main states are `forescout-secure-connector` (runs `package`, `service`, and `config`), `forescout-secure-connector.package`, `forescout-secure-connector.service`, `forescout-secure-connector.config`, and `forescout-secure-connector.clean`. The `package` state extracts a ForeScout archive, writes `/etc/systemd/system/SecureConnector.service`, and runs the archive's install command. The `config` state sets up `/var/log/forescout` and fixes ownership of `/usr/lib/forescout`. Required lookup keys are `package:archive:source` and `package:archive:source_hash`. Other keys are `package:install_dir`, `install_cmd`, `installed_test`, `uninstall_cmd`, `uninstall_test`, `package:archive:extract_directory`, `package:daemon:name`, `package:daemon:source`, and `service:name`. CI tests the `forescout-secure-connector` state on AlmaLinux 8 and 9.

### Formula-specific files

- `pillar.example.yml`: the pillar example file. It is named `pillar.example.yml`, not `pillar.example`.
- `forescout-secure-connector/parameters/defaults.yaml`: the only parameter file. There are no per-OS files.
- `tests/pillar/test-forescout-secure-connector/main.sls`: sets the archive `source`, `source_hash`, and `daemon:source` under `lookup`. Setting `daemon:source` makes the test render the daemon install and removal states.

### Deviations from the salt-formula profile

- The `config` states hardcode `/usr/lib/forescout` and `/var/log/forescout`. They do not read `mapdata`, so `package:install_dir` does not change them.
- `forescout-secure-connector.clean` includes only `service.clean` and `package.clean`. It does not include `config`.
