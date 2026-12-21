# maxhoesel.caddy.caddy_server

Install and initialize a Caddy server.

This role installs the stable version of `caddy` from the official [repositories](https://caddyserver.com/docs/install) and performs basic configuration.
The role will configure the server so that it can be managed with the modules in this collection.
Alternatively, you can also configure caddy with a Caddyfile by passing it to this role.

## Requirements

- The following distributions are currently supported and tested:
  - Ubuntu: 22.04 LTS, 24.04 LTS, 26.04 LTS
  - Debian: 11, 12, 13
  - RockyLinux: 9, 10
- The following distributions are supported on a best-effort basis (should work but are not tested in CI):
  - Arch Linux
- Supported architectures: Anything supported by upstream caddy should work
- This role requires root access. Make sure to run this role with `become: yes` or equivalent

## Role Variables

##### `caddy_apply_config`
- Whether to apply/modify the caddy configuration.
- Set to false if you only want to install Caddy.
- Default: `true`

##### `caddy_config_mode`
- If set to `json`, the `caddy-api` service will be enabled and the configuration in `caddy_json_config` will be loaded.
- If set to `Caddyfile`, the `caddy` service will be enabled and a Caddyfile (`caddy_caddyfile`) will be installed.
- Default: `json`

##### `caddy_json_config`
- The Caddy configuration in the format expected by the [Caddy API](https://caddyserver.com/docs/json/).
- See below for an example
- Used if `caddy_config_mode` is set to `json` (default)
- Default: `{}`

##### `caddy_caddyfile`
- Contents of the Caddyfile that the server should run
- See below for an example
- Used if `caddy_config_mode` is set to `Caddyfile`
- Default: `""`

##### `caddy_package_state`
- Set to `latest` to upgrade the caddy package to the latest version on every run, `present` only installs it.
- Caddy is restarted after an upgrade.
- Does not affect the custom binary, see `caddy_custom_update_timer_enabled` for that.
- Default: `present`


### Advanced Repository Configuration

By default this role uses the upstream Caddy repositories (cloudsmith/COPR) to install Caddy on your System.
It is possible to overwrite these package repositories for Caddy, for example to use internal mirrors of Caddy.
This is done by overwriting the respective variables:
- `caddy_apt_repo_url` and probably `caddy_apt_key_url` as well for apt/deb based repos.
- `caddy_rpm_repo` and probably `caddy_rpm_key` as well for yum/dnf/rpm based repos.

#### `caddy_apt_repo_url`
- A string containing the repo url for Debian hosts
- Default: `https://dl.cloudsmith.io/public/caddy/stable/deb/debian`

#### `caddy_apt_key_url`
- Url for the apt repo key
- Default: `https://dl.cloudsmith.io/public/caddy/stable/gpg.key`

#### `caddy_rpm_repo`
- Url for the rpm repo
- Default: `https://download.copr.fedorainfracloud.org/results/@caddy/caddy/{{ 'fedora' if ansible_distribution | lower == 'fedora'
  else 'epel' }}-$releasever-$basearch/`

#### `caddy_rpm_key`
- Url for the rpm repo gpg key
- Default: `https://download.copr.fedorainfracloud.org/results/@caddy/caddy/pubkey.gpg`

### Adding Custom Modules/Packages

Caddy can be extended with various modules that must be compiled into the main Caddy binary.
This role supports Caddy new **experimental** `add-package` command to automate this process.
Please note that this command relies on Caddys upstream build server and [may be removed in the future.](https://github.com/caddyserver/caddy/issues/7010)

#### `caddy_custom_additional_modules`
- Additional modules to install using caddy's **experimental** `add-package` command.
- This creates a custom binary independent of the repository binary.
- Note that this relies on Caddys build server for custom binaries and may be removed in the future.
- Default: `[]`

#### `caddy_custom_update_timer_enabled`
- Enable a timer that updates the custom caddy binary using the **experimental** `upgrade` command.
- This does not affect the regular binary.
- Has no effect if `caddy_custom_additional_modules` is empty
- Default: `true`

#### `caddy_custom_update_timer_calendar`
- Systemd Calendar expression when the custom update script should run
- Default `*-*-* 4:00:00`

## Example Playbooks

```
- name: Install Caddy using a JSON config
  hosts: all
  roles:
    - role: maxhoesel.caddy.caddy_server
      become: yes
      caddy_json_config:
        apps:
          http:
            servers:
              example:
                listen:
                  - ":80"
                routes:
                  - handle:
                      - handler: "static_response"
                        body: "Hello, world!"

- name: Install Caddy using a Caddyfile
  hosts
  roles:
    - role: maxhoesel.caddy.caddy_server
      become: yes
      vars:
        caddy_config_mode: Caddyfile
        caddy_caddyfile: |
            localhost:80
            respond "Hello, world!"

- name: Install Caddy using a Caddyfile from an external template
  hosts
  roles:
    - role: maxhoesel.caddy.caddy_server
      become: yes
      vars:
        caddy_caddyfile: "{% include 'path/to/Caddyfile.j2' %}"
```
