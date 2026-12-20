# wit.firewall

Ansible role for host firewall rules — restrict individual TCP ports to a
list of allowed source IPs/CIDRs. Supports the `iptables`, `firewalld` and
`ufw` backends and covers Docker-published ports via `DOCKER-USER` rules
(plus `INPUT` rules for docker-proxy setups under `ufw`).

## Usage

Apply the whole role with a list of rules:

```yaml
- hosts: server
  roles:
    - wit.firewall
  vars:
    wit_firewall_manage: true
    wit_firewall_backend: iptables
    wit_firewall_rules:
      - name: myapp
        port: 2222
        sources: ["192.0.2.0/24"]
        destination: "192.0.2.10"  # optional, INPUT match
```

Or apply a single port rule via `tasks_from`:

```yaml
- ansible.builtin.include_role:
    name: wit.firewall
    tasks_from: port
  vars:
    wit_firewall_rule_name: myapp
    wit_firewall_rule_port: 2222
    wit_firewall_rule_sources: ["192.0.2.5/32"]
```

## Variables

| Variable | Default | Purpose |
|---|---|---|
| `wit_firewall_manage` | `"no"` | master switch; nothing is applied when false |
| `wit_firewall_backend` | `iptables` | `iptables`, `firewalld` or `ufw` (honors `firewall_backend`) |
| `wit_firewall_install_backend` | `"yes"` | install the backend packages on Debian |
| `wit_firewall_allowed_sources` | `[]` | fallback sources for rules without their own `sources` |
| `wit_firewall_destination` | `hostip` if defined | local IP to match on INPUT rules |
| `wit_firewall_rules` | `[]` | rule list: `name`, `port`, `sources`, optional `destination` |

For docker-published ports, bind the publish address to a specific IP
(`destination`) so the generated `DOCKER-USER` rules can match the
original destination (`--ctorigdst`) and do not filter container egress
to foreign hosts on the same port.

On Debian the role installs `iptables-persistent`/`netfilter-persistent`
and saves rules to `/etc/iptables/rules.v4/v6`.

## License

MIT — see LICENSE.
