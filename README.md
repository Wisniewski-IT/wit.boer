# wit.boer

WordPress site management role that extends `wit.wordpress` with Aedar-specific themes, plugins, and configurations.

## Features
- Automated WordPress site cleanup and configuration
- Theme and plugin installation/management
- Integration with DNS tools for domain validation
- Custom login page configuration
- Requires structured host_vars for each managed site

## Requirements
- Ansible >= 2.15
- Python >= 3.10
- `wit.wordpress` role (included automatically)
- `wit.dnstools` role (for DNS validation)

## Host Variables Structure

**REQUIRED:** Each host must have a `host_vars/{{ inventory_hostname }}/vars.yml` file with the following structure:

```yaml
---
# Server configuration
hostip: "1.2.3.4"                              # IP address for DNS validation
wp_core_locale: "{{ wp_core_locale_default }}" # WordPress locale
webroot: "{{ webroot_apache_default }}"        # Web root path (optional)

# Site metadata
title: "Site Title"
run_certbot: true                              # Enable SSL certificate
apache_configure_server: false                 # Server-level Apache config

# WordPress admin
admin_email: "{{ email_admin_default }}"
admin: "{{ vault_admin }}"                     # From vault
initial_password: "{{ vault_initial_password }}" # From vault

# Themes and plugins
themes_inactive: ""                            # Themes to deactivate
themes_active: "./wpdata/theme.zip"           # Theme to activate
plugins_inactive: "{{ plugins_inactive_default }}"
plugins_active: "{{ plugins_active_default }}"
login_page: "admin"                            # Custom login URL

# WordPress site copy (optional)
wp_copy: "source-site.com"                    # Source site to copy from (default: "none")
wp_copy_force: false                          # Force copy, delete target first (default: false)
wp_copy_source: "localhost"                   # Source host (default: "localhost")
wp_copy_dbname: "target_dbname"               # Target database name
wp_copy_dbuser: "target_dbuser"               # Target database user
wp_copy_dbpass: "target_dbpass"               # Target database password

# Database configuration (from vault)
dbname: "{{ vault_dbname }}"
dbuser: "{{ vault_dbuser }}"
dbpass: "{{ vault_dbpass }}"
dbhost: "{{ vault_dbhost }}"
dbprefix: "{{ vault_dbprefix }}"

# DNS records (optional, for wit.dnstools)
dns_domain: "{{ inventory_hostname }}"
dns_records_to_update:
  - hostname: "@"
    type: "A"
    destination: "{{ hostip }}"
    ttl: "300"
  - hostname: "www"
    type: "A"
    destination: "{{ hostip }}"
    ttl: "300"
```

A template is available at `host_vars/.tpl/vars.yml`.

## Variables
- `site_type`: Site type managed by `wit.boer`: `wordpress` (default) or `html`.
  - `wordpress` includes `wit.wordpress` and runs the WordPress cleanup, addon, and configuration tasks.
  - `html` skips all WordPress-specific tasks. Apache vhosts and certificates remain available.
- `login_page`: Custom WordPress login URL (default: `wp-login.php`)
- `witwp_maintenance`: Maintenance mode (`keep`, `aedar`, `remove`)
- `common_skip_dns_check`: Skip DNS validation (default: `false`)
- `wp_copy_force`: Force WordPress site copy by deleting target directory and database first (default: `false`). When enabled, the copy task will proceed even if the target site already exists.

## Testing (Molecule)
- Scenario at `your_role/molecule/default/`.
- Collections/roles resolved via Molecule `dependency` step.
- Typical flow:
  ```bash
  molecule test
  # or
  molecule converge
  molecule verify
  ```
## Linting
- `ansible-lint` and `yamllint` can be invoked from the scenario’s `lint` section or manually:
  ```bash
  yamllint .
  ansible-lint .
  ```

## CI
- Run:
  - `ansible-galaxy install -r requirements.yml`
  - `molecule test` inside `your_role/`

## GitHub Actions
- You can add a minimal workflow like:
  ```yaml
  name: Molecule
  on:
    push:
    pull_request:
  jobs:
    test:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
        - uses: actions/setup-python@v5
          with:
            python-version: '3.x'
        - name: Install dependencies
          run: |
            python -m pip install --upgrade pip
            pip install ansible molecule-plugins[docker] docker ansible-lint yamllint
            ansible-galaxy install -r roles/requirements.yml
        - name: Run Molecule
          working-directory: roles/your_role
          run: |
            molecule test
  ```

## Conventions
- Keep tasks small and idempotent.
- Use `include_role`/`import_tasks` for modularity.
- Tag critical operations, support `--skip-tags`.
- Avoid role hard-dependencies unless absolutely necessary; prefer documenting variables and expectations.

## License
MIT

## Author
Manfred Wisniewski - WIT Solutions
