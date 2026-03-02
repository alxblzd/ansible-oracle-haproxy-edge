Reference article: https://wiki.webguardx.com/posts/proj-coraza-owasp-crs-haproxy/

# ansible-oracle-haproxy-edge

Ansible project to deploy a hardened edge stack with:

- WireGuard
- Fail2ban
- Coraza SPOA + OWASP CRS
- ACME (Cloudflare DNS-01 via acme.sh)
- HAProxy (AWS-LC / QUIC capable path on ARM)
- Post-deploy health checks

This repository is sanitized for public sharing: no real hostnames, tokens, private keys, or production inventory values are committed.

## Scope

Supported operating systems:

- Ubuntu 24.04 (`noble`)
- Debian 13 (`trixie`)

Main playbook: [playbook.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/playbook.yml)

Current role order:

1. `wireguard`
2. `fail2ban`
3. `coraza`
4. `acme`
5. `haproxy`
6. `postcheck`

## Repository layout

```text
ansible-oracle-haproxy-edge/
├── ansible.cfg
├── playbook.yml
├── inventory/
│   ├── hosts.ini
│   └── group_vars/
│       ├── all/
│       │   ├── main.yml
│       │   └── secrets.example.yml
│       ├── prod_edge_hetzner.yml
│       ├── prod_edge_oracle.yml
│       └── test_edge_oracle.yml
└── roles/
    ├── wireguard/
    ├── fail2ban/
    ├── coraza/
    ├── acme/
    ├── haproxy/
    └── postcheck/
```

## Inventory

File: [inventory/hosts.ini](/home/alex/Documents/ansible-oracle-haproxy-edge/inventory/hosts.ini)

The repository ships with example hostnames (`*.example.net`).
Replace them with your real targets before deployment.

Groups:

- `edge`
- `edge_oracle`
- `edge_hetzner`

## Variables and secrets

Shared baseline variables:

- [inventory/group_vars/all/main.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/inventory/group_vars/all/main.yml)

Per-host overrides:

- [prod_edge_oracle.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/inventory/group_vars/prod_edge_oracle.yml)
- [test_edge_oracle.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/inventory/group_vars/test_edge_oracle.yml)
- [prod_edge_hetzner.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/inventory/group_vars/prod_edge_hetzner.yml)

Secrets template:

- [inventory/group_vars/all/secrets.example.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/inventory/group_vars/all/secrets.example.yml)

Create your private secrets file (not committed), for example:

- `inventory/group_vars/all/secrets.yml`

Example:

```yaml
vault_cloudflare_api_token: "REPLACE_ME"
vault_haproxy_account_thumbprint_common: ""
vault_haproxy_userlist_password_common: ""
```

## Roles

### wireguard

- Validates WireGuard key format
- Installs WireGuard packages
- Templates `/etc/wireguard/wg0.conf`
- Optionally manages inbound `iptables` rules
- Enables `wg-quick@wg0`

Defaults: [roles/wireguard/defaults/main.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/roles/wireguard/defaults/main.yml)

### fail2ban

- Installs and enables Fail2ban
- Manages `jail.local`
- Installs dedicated filters for Coraza and HAProxy rate-limit events
- Uses nftables dual-protocol actions (TCP + UDP) for `coraza` and `haproxy-rate` jails

Defaults: [roles/fail2ban/defaults/main.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/roles/fail2ban/defaults/main.yml)

### coraza

- Supports auto/source/binary install modes
- Deploys Coraza SPOA (`v0.5.1` default)
- Deploys OWASP CRS (`v4.24.0` default)
- Supports Nextcloud exclusion plugin integration
- Manages Coraza config, exclusions, custom rules, and systemd unit

Layered defaults:

- [0_hardcoded.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/roles/coraza/defaults/main/0_hardcoded.yml)
- [1_main.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/roles/coraza/defaults/main/1_main.yml)
- [9_merge.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/roles/coraza/defaults/main/9_merge.yml)

### acme

- Installs `acme.sh`
- Issues/renews certificates through Cloudflare DNS-01 (`dns_cf`)
- Deploys PEM files into HAProxy cert directory
- Creates renewal helper script + cron
- Can integrate with local firewall helper script if present

Defaults: [roles/acme/defaults/main.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/roles/acme/defaults/main.yml)

### haproxy

- Configures HAProxy package repo
- Uses `haproxy-awslc` when available
- On ARM with missing package, supports AWS-LC + HAProxy source build path
- Validates required HAProxy capabilities (`+OPENSSL_AWSLC`, QUIC when enabled)
- Deploys `haproxy.cfg`, SPOE config, and systemd unit

Defaults: [roles/haproxy/defaults/main.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/roles/haproxy/defaults/main.yml)

### postcheck

- Validates service states
- Validates backend TCP reachability
- Validates certificate expiration horizon
- Checks WireGuard handshake
- Prints migration helper summary

Default sensitive output is disabled:

- `postcheck_wireguard_print_sensitive: false`

Defaults: [roles/postcheck/defaults/main.yml](/home/alex/Documents/ansible-oracle-haproxy-edge/roles/postcheck/defaults/main.yml)

## Usage

From repo root:

```bash
cd /home/alex/Documents/ansible-oracle-haproxy-edge
```

Syntax check:

```bash
ansible-playbook -i inventory/hosts.ini --syntax-check playbook.yml
```

Ping targets:

```bash
ansible -i inventory/hosts.ini edge -m ping
```

Run full stack on one host:

```bash
ansible-playbook -i inventory/hosts.ini playbook.yml --limit edge-oracle-prod-01 --diff
```

Run a single role:

```bash
ansible-playbook -i inventory/hosts.ini playbook.yml --limit edge-oracle-prod-01 --tags haproxy
```

Run only postcheck:

```bash
ansible-playbook -i inventory/hosts.ini playbook.yml --limit edge-oracle-prod-01 --tags postcheck
```

## Publishing safety checklist

Before pushing publicly:

1. Keep `inventory/hosts.ini` on example values.
2. Ensure no real secrets in `inventory/group_vars`.
3. Store secrets only in ignored files.
4. Review [.gitignore](/home/alex/Documents/ansible-oracle-haproxy-edge/.gitignore) coverage (`pass`, `*.key`, `*.pem`, `*vault*.yml`, `.env*`).

## Operational notes

- For stricter reproducibility, pin moving dependencies currently on branch heads:
  - `acme_git_version: master`
  - Nextcloud exclusions plugin `version: main`
- WireGuard role can manage iptables INPUT rules; verify compatibility with existing nftables/UFW policy.
- HAProxy source build path on ARM is intentionally heavier but enables AWS-LC + QUIC when package support is missing.
