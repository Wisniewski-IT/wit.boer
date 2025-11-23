# wit.boer

WordPress-Site-Management-Rolle, die `wit.wordpress` mit Aedar-spezifischen Themes, Plugins und Konfigurationen erweitert.

## Funktionen
- Automatisierte WordPress-Site-Bereinigung und -Konfiguration
- Theme- und Plugin-Installation/Verwaltung
- Integration mit DNS-Tools für Domain-Validierung
- Benutzerdefinierte Login-Seiten-Konfiguration
- Erfordert strukturierte host_vars für jede verwaltete Site

## Voraussetzungen
- Ansible >= 2.15
- Python >= 3.10
- `wit.wordpress`-Rolle (wird automatisch eingebunden)
- `wit.dnstools`-Rolle (für DNS-Validierung)

## Host-Variablenstruktur

**ERFORDERLICH:** Jeder Host muss eine `host_vars/{{ inventory_hostname }}/vars.yml`-Datei mit der folgenden Struktur haben:

```yaml
---
# Serverkonfiguration
hostip: "1.2.3.4"                              # IP-Adresse für DNS-Validierung
wp_core_locale: "{{ wp_core_locale_default }}" # WordPress-Sprache
webroot: "{{ webroot_apache_default }}"        # Web-Root-Pfad (optional)

# Site-Metadaten
title: "Site Title"
run_certbot: true                              # SSL-Zertifikat aktivieren
apache_configure_server: false                 # Server-Level-Apache-Konfiguration

# WordPress-Admin
admin_email: "{{ email_admin_default }}"
admin: "{{ vault_admin }}"                     # Aus Vault
initial_password: "{{ vault_initial_password }}" # Aus Vault

# Themes und Plugins
themes_inactive: ""                            # Themes deaktivieren
themes_active: "./wpdata/theme.zip"           # Theme aktivieren
plugins_inactive: "{{ plugins_inactive_default }}"
plugins_active: "{{ plugins_active_default }}"
login_page: "admin"                            # Benutzerdefinierte Login-URL

# WordPress-Site-Kopie (optional)
wp_copy: "source-site.com"                    # Quell-Site zum Kopieren (Standard: "none")
wp_copy_force: false                          # Kopie erzwingen, Ziel zuerst löschen (Standard: false)
wp_copy_source: "localhost"                   # Quell-Host (Standard: "localhost")
wp_copy_dbname: "target_dbname"               # Zieldatenbankname
wp_copy_dbuser: "target_dbuser"               # Zieldatenbankbenutzer
wp_copy_dbpass: "target_dbpass"               # Zieldatenbankpasswort

# Datenbankkonfiguration (aus Vault)
dbname: "{{ vault_dbname }}"
dbuser: "{{ vault_dbuser }}"
dbpass: "{{ vault_dbpass }}"
dbhost: "{{ vault_dbhost }}"
dbprefix: "{{ vault_dbprefix }}"

# DNS-Einträge (optional, für wit.dnstools)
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

Eine Vorlage ist unter `host_vars/.tpl/vars.yml` verfügbar.

## Variablen
- `login_page`: Benutzerdefinierte WordPress-Login-URL (Standard: `wp-login.php`)
- `witwp_maintenance`: Wartungsmodus (`keep`, `aedar`, `remove`)
- `common_skip_dns_check`: DNS-Validierung überspringen (Standard: `false`)
- `wp_copy_force`: WordPress-Site-Kopie erzwingen, indem Zielverzeichnis und Datenbank zuerst gelöscht werden (Standard: `false`). Wenn aktiviert, wird die Kopieraufgabe ausgeführt, auch wenn die Ziel-Site bereits vorhanden ist.

## Testen (Molecule)
- Szenario unter `your_role/molecule/default/`.
- Collections/Rollen werden über den Molecule‑Schritt `dependency` aufgelöst.
- Typischer Ablauf:
  ```bash
  molecule test
  # oder
  molecule converge
  molecule verify
  ```

## Linting
- `ansible-lint` und `yamllint` können über den Lint‑Abschnitt des Szenarios oder manuell ausgeführt werden:
  ```bash
  yamllint .
  ansible-lint .
  ```

## CI
- Ausführen:
  - `ansible-galaxy install -r requirements.yml`
  - `molecule test` im Verzeichnis `your_role/`

## GitHub Actions
- Minimaler Workflow:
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

## Konventionen
- Tasks klein und idempotent halten.
- Für Modularität `include_role`/`import_tasks` verwenden.
- Kritische Operationen taggen, `--skip-tags` unterstützen.
- Harte Rollendependencies vermeiden, wenn möglich. Lieber Variablen/Erwartungen dokumentieren.

## Lizenz
MIT

## Autor
Manfred Wisniewski - WIT Solutions
