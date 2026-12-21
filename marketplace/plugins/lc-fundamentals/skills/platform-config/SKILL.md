---
name: platform-config
description: Working with LimaCharlie platform configuration — Hive (generic config store), outputs, extensions, lookups, secrets, YARA rules, API keys, and permissions. The admin toolbox for platform configuration. Use when managing outputs, extensions, lookups, secrets, API keys, or any Hive-based configuration.
allowed-tools:
  - Bash
  - Read
---

# Platform Config

How to work with LimaCharlie's configuration layer — Hive, outputs, extensions, lookups, secrets, YARA rules, API keys, and permissions.

## Hive (Generic Config Store)

Hive provides a single CRUD API for all configuration records. Each record has an envelope (name, enabled flag, metadata) with JSON data.

### Use the Dedicated CLI First

**Reach for the shortcut command before the generic `hive` command** — it's safer (no chance of a wrong `--hive-name`) and the help text is type-specific. The shortcut name does **not** always match the underlying hive name; never construct a hive name from the shortcut.

| Shortcut command | Underlying hive name |
|------------------|----------------------|
| `limacharlie dr` | `dr-general` (also `dr-managed`, `dr-service`) |
| `limacharlie fp` | `fp` |
| `limacharlie lookup` | `lookup` |
| `limacharlie secret` | `secret` |
| (no shortcut: use `limacharlie hive list --hive-name yara`) | `yara` |
| `limacharlie cloud-adapter` | **`cloud_sensor`** ← name mismatch |
| `limacharlie external-adapter` | `external_adapter` |
| `limacharlie playbook` | `playbook` |
| `limacharlie sop` | `sop` |
| (no shortcut: use `limacharlie hive list --hive-name ai_agent`) | `ai_agent` |
| `limacharlie ai-skill` | `ai_skill` |
| `limacharlie ai-memory` | `ai_memory` (partial-merge writes per `--memory-name`) |
| `limacharlie extension config-*` | `extension_config` |
| `limacharlie search saved-*` | `query` |

If unsure of a hive name, run `limacharlie hive list-types --output yaml` for the authoritative list.

### Generic Hive Operations

Only fall back to these when there's no shortcut for the type you need:

```bash
# List records in a hive
limacharlie hive list --hive-name <hive_type> --oid <oid> --output yaml

# Get a record
limacharlie hive get --hive-name <hive_type> --key <name> --oid <oid> --output yaml

# Set a record
limacharlie hive set --hive-name <hive_type> --key <name> --input-file /tmp/data.yaml --oid <oid> --output yaml

# Delete a record
limacharlie hive delete --hive-name <hive_type> --key <name> --confirm --oid <oid>

# Enable/disable a record
limacharlie hive enable --hive-name <hive_type> --key <name> --oid <oid>
limacharlie hive disable --hive-name <hive_type> --key <name> --oid <oid>
```

## Outputs

Stream telemetry to external destinations.

```bash
# List outputs
limacharlie output list --oid <oid> --output yaml

# Create output (write config to file first)
cat > /tmp/output.yaml << 'EOF'
dest_host: siem.example.com:514
EOF
limacharlie output create --name my-syslog --module syslog --type detect --input-file /tmp/output.yaml --oid <oid> --output yaml

# Delete output
limacharlie output delete --name <name> --confirm --oid <oid>
```

Each output subscribes to one or more streams: `event`, `detect`, `audit`, `deployment`.

## Extensions

Optional capabilities enabled per-org.

```bash
# List subscribed extensions
limacharlie extension list --oid <oid> --output yaml

# List ALL available extensions (marketplace — subscribed and unsubscribed)
limacharlie extension list-available --oid <oid> --output yaml

# Subscribe to an extension
limacharlie extension subscribe --name <ext-name> --oid <oid>

# Unsubscribe
limacharlie extension unsubscribe --name <ext-name> --oid <oid>

# Rotate an extension's API key
limacharlie extension rekey --name <ext-name> --oid <oid>

# List all extension configs
limacharlie extension config-list --oid <oid> --output yaml

# Get extension config
limacharlie extension config-get --name <ext-name> --oid <oid> --output yaml

# Set extension config
limacharlie extension config-set --name <ext-name> --input-file /tmp/config.yaml --oid <oid>

# Delete extension config
limacharlie extension config-delete --name <ext-name> --confirm --oid <oid>

# Get extension config schema
limacharlie extension schema --name <ext-name> --oid <oid> --output yaml

# Make extension request (invoke an action)
limacharlie extension request --name <ext-name> --action <action> --oid <oid> --output yaml
limacharlie extension request --name <ext-name> --action <action> --data '<json>' --oid <oid> --output yaml
```

Use `list-available` to discover what extensions exist before subscribing. Use `list` to check what's already subscribed in an org.

### Extension Config as Web UI Features

Several web UI features are configured as extension configs:

| Web UI Feature | Extension Name |
|----------------|---------------|
| Artifact Collection Rules | `ext-artifact` |
| File & Registry Integrity Monitoring | `ext-integrity` |
| EPP / Defender Integration | `ext-epp` |
| Exfil Watch | `ext-exfil` |

### Copying Extension Configs Between Orgs

1. Export: `limacharlie extension config-get --name <ext> --oid <source>`
2. Extract the `data:` section to a file
3. Import: `limacharlie extension config-set --name <ext> --input-file <file> --oid <target>`
4. Enable: `limacharlie hive enable --hive-name extension_config --key <ext> --oid <target>`

The target org must already be subscribed to the extension.

## Lookups

Key-value dictionaries queryable at runtime in D&R rules for enrichment and detection logic. Referenced in rules via the `lookup` operator with `resource: hive://lookup/<name>`.

### CLI Operations

```bash
# List lookups
limacharlie lookup list --oid <oid> --output yaml

# Get a lookup
limacharlie lookup get --key <name> --oid <oid> --output yaml

# Set a lookup
limacharlie lookup set --key <name> --input-file /tmp/lookup.yaml --oid <oid> --output yaml

# Delete a lookup
limacharlie lookup delete --key <name> --confirm --oid <oid>
```

### Lookup Data Formats

Lookups support three data formats in their payload:

| Format | Description | Use Case |
|--------|-------------|----------|
| `lookup_data` | Direct JSON `{ "key": { metadata } }` | Structured data with per-key metadata |
| `newline_content` | Keys separated by newlines (empty metadata) | Simple blocklists/allowlists |
| `yaml_content` | YAML string with dictionary keys and metadata | Human-readable configs |

### How Lookups Work in D&R Rules

When a D&R rule uses `op: lookup`, the value at `path` is looked up in the referenced resource. If the key exists, the rule matches and the **metadata dictionary** for that key is returned. The metadata is accessible in suppression keys via the `.mtd` namespace.

**Gotcha**: lookups return the metadata dict `{}` on match — if the key has no metadata, you get an empty dict. The match itself is the meaningful signal, not the returned value.

**Gotcha**: the metadata of `hive://lookup/my-list` is under the name `my-list` (hyphens are kept). Read it with `index`, as in `{{ (index .mtd "my-list").category }}`: a Go template cannot read a name with a hyphen after a dot. A wrong name renders as `<no value>`, not an error.

### Lookup Manager Extension

The Lookup Manager extension (`ext-lookup-manager`) auto-refreshes lookups every 24 hours from remote sources (URLs or ARLs). Pre-configured public lookups are available from the [lc-public-lookups GitHub repo](https://github.com/refractionpoint/lc-public-lookups), including Tor exit nodes, AlienVault IP reputation, and more.

### IaC Format

```yaml
hives:
  lookup:
    my-blocklist:
      data:
        lookup_data:
          8.8.8.8: {}
          1.1.1.1: { category: dns }
      usr_mtd:
        enabled: true
        expiry: 0
        tags: [blocklist]
```

## Secrets

Secure credential storage. Referenced via `hive://secret/<name>`.

```bash
# List secrets (shows names only, not values)
limacharlie secret list --oid <oid> --output yaml

# Set a secret
limacharlie secret set --key <name> --oid <oid>
# (prompts for value, or use --input-file)

# Delete a secret
limacharlie secret delete --key <name> --confirm --oid <oid>
```

## YARA Rules

YARA rules live in the `yara` hive: one record per rule set, whose data is `{rule: "<YARA rule text>"}`. The `ext-yara` extension scans sensors with them, on demand or continuously through scanners; on-demand scans are delivered through `ext-reliable-tasking`, so both extensions must be subscribed. There is no `yara` CLI command: use the generic `hive` commands, and `extension request` for scans. `scan` is ext-yara's only request action (ignore `list_rules`, `add_rule` or `remove_rule` if a help text lists them); rules change through the yara hive and scanners through `extension config-set`.

```bash
# List YARA rule records
limacharlie hive list --hive-name yara --oid <oid> --output yaml

# Get a YARA rule record
limacharlie hive get --hive-name yara --key <name> --oid <oid> --output yaml

# Add or update a YARA rule record (file content: `rule: |` followed by the YARA text)
limacharlie hive set --hive-name yara --key <name> --input-file /tmp/rule.yaml --enabled --oid <oid> --output yaml

# Delete a YARA rule record
limacharlie hive delete --hive-name yara --key <name> --confirm --oid <oid>

# Scan one sensor on demand with one or more yara hive records (needs ext-yara and ext-reliable-tasking subscribed)
limacharlie extension request --name ext-yara --action scan --data '{"sid": "<sid>", "sources": ["<name>"]}' --oid <oid> --output yaml

# Scan every sensor matching a selector instead (use sid or selector, not both)
limacharlie extension request --name ext-yara --action scan --data '{"selector": "plat == windows", "sources": ["<name>"], "yara_scan_ttl": 86400}' --oid <oid> --output yaml

# Continuous scanners (which rules run on which sensors) are the ext-yara extension config
limacharlie extension config-get --name ext-yara --oid <oid> --output yaml
```

The scan response returns a `job_id`. Results are events, not detections (a detection appears only if a D&R rule matches them): `YARA_DETECTION` events on the scanned sensor, and `yara_hit`, `yara_scan_completed` and `yara_scan_failed` events carrying that `job_id` from the ext-yara extension's adapter. Search those events to read the outcome; no detection does not mean no hit.

## API Keys

```bash
# List API keys
limacharlie api-key list --oid <oid> --output yaml

# Create an API key
limacharlie api-key create --name <name> --permissions <perm1,perm2> --oid <oid> --output yaml

# Delete an API key
limacharlie api-key delete --key-hash <hash> --confirm --oid <oid>
```

## Permissions

### Check Auth and Permissions

```bash
# Check current auth
limacharlie auth whoami --output yaml

# Check specific permission (MUST include --oid)
limacharlie auth whoami --oid <oid> --check-perm ai_agent.operate --output yaml

# Show all permissions
limacharlie auth whoami --show-perms --oid <oid> --output yaml
```

**IMPORTANT:** `--check-perm` without `--oid` always returns `has_perm: false`.

## Organizations

```bash
# List accessible orgs
limacharlie org list --output yaml

# Get org info
limacharlie org info --oid <oid> --output yaml

# Get org usage stats
limacharlie org stats --oid <oid> --output yaml

# Check org errors
limacharlie org errors --oid <oid> --output yaml
```

## Billing

```bash
# Get billing details
limacharlie billing details --oid <oid> --output yaml

# Get an invoice for a month (includes the invoice URL)
limacharlie billing invoice --year <year> --month <month> --oid <oid> --output yaml
```

## Artifacts

Manage uploaded logs, memory dumps, and other forensic data.

```bash
# List artifacts
limacharlie artifact list --oid <oid> --output yaml

# List by type
limacharlie artifact list --type velociraptor --oid <oid> --output yaml

# Download an artifact
limacharlie artifact download --id <artifact_id> --output-path <path> --oid <oid>
```

## Playbooks

Python scripts that run in LimaCharlie's serverless execution environment with full SDK access. Triggered by D&R rules, the API, feedback responses, or other extensions.

```bash
# List playbooks
limacharlie playbook list --oid <oid> --output yaml

# Get a playbook
limacharlie playbook get --key <name> --oid <oid> --output yaml

# Create/update a playbook
limacharlie playbook set --key <name> --input-file /tmp/playbook.yaml --oid <oid> --output yaml

# Delete a playbook
limacharlie playbook delete --key <name> --confirm --oid <oid>

# Enable/disable
limacharlie playbook enable --key <name> --oid <oid>
limacharlie playbook disable --key <name> --oid <oid>
```

Playbook data contains a `python` field with the script source code. Requires the `ext-playbook` extension to be subscribed.

## Standard Operating Procedures (SOPs)

```bash
# List SOPs
limacharlie sop list --oid <oid> --output yaml

# Get SOP details
limacharlie sop get --key <name> --oid <oid> --output yaml
```

SOPs guide how tasks are performed. Before running operations, check if relevant SOPs exist.

## Infrastructure Sync

```bash
# Push local config to cloud
limacharlie sync push --config-file <path> --oid <oid>

# Pull cloud config to local
limacharlie sync pull --config-file <path> --oid <oid>
```

**Avoid `--force`** on push unless certain — it deletes cloud resources not present in the local config file.

## Gotchas Summary

| Gotcha | Detail |
|--------|--------|
| REST API `usr_mtd` REPLACES entirely | Hive metadata updates via API replace the full metadata object, they don't merge. Always read current state first. |
| `--check-perm` needs `--oid` | `limacharlie auth whoami --check-perm X` without `--oid` always returns `has_perm: false` |
| Secret values are write-only | `secret list` shows names only, you cannot read back secret values |
| Prefer dedicated CLI over hive | Use `limacharlie dr`, `limacharlie fp`, `limacharlie lookup` etc. instead of generic `limacharlie hive` when available |
| Extension config = web UI features | Artifact collection, FIM, EPP, exfil are all extension configs, not separate APIs |
