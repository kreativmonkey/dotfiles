# Muster

Regelkonforme Vorlagen zum Abschreiben. Alle Beispiele sind vollständig — was
hier nicht steht, wird nicht geschrieben.

## Task-Anatomie

Die Reihenfolge der Schlüssel ist fix.

```yaml
---
- name: Create local groups for user
  ansible.builtin.group:
    name: "{{ local_user_group.name }}"
    gid: "{{ local_user_group.gid | default(omit) }}"
    system: "{{ local_user_group.system | default(omit) }}"
    state: present
  become: true
  loop_control:
    loop_var: local_user_group
  loop: "{{ local_user_account.groups }}"
  when: local_user_account.groups is defined
```

- `name` beginnt groß, ist ein Imperativ, wiederholt den Rollennamen nicht und
  enthält Jinja **nur am Ende** (`Add rule for port {{ firewall_rule.port }}`).
- Optionale Attribute über `| default(omit)` statt über zwei Tasks mit `when`.
- `become: true` nur an den Tasks, die Privilegien brauchen.

## Zentrale mit öffentlicher API

Die Zentrale besitzt die Ressource. `main.yml` stellt den Grundzustand her,
jeder Subtask ist ein dokumentierter Einstiegspunkt.

`roles/firewall/tasks/add_rule.yml`

```yaml
---
- name: Add rule for port {{ firewall_rule.port }}
  community.general.ufw:
    rule: "{{ firewall_rule.rule | default('allow') }}"
    port: "{{ firewall_rule.port }}"
    proto: "{{ firewall_rule.proto | default(omit) }}"
  become: true
  notify: Reload ufw
```

`roles/firewall/handlers/main.yml` — der Handler gehört der Zentrale, deshalb
funktioniert `notify` auch für Aufrufer von außen:

```yaml
---
- name: Reload ufw
  community.general.ufw:
    state: reloaded
  become: true
```

`roles/firewall/meta/argument_specs.yml` — ein Eintrag **pro** Einstiegspunkt:

```yaml
---
argument_specs:
  main:
    short_description: Establish the base firewall policy of the host
    options:
      firewall_trusted_network:
        type: str
        required: true
        description:
          - CIDR of the network that is allowed unrestricted access.

  add_rule:
    short_description: Add a single firewall rule
    description:
      - Entry point for other roles. Never edit the firewall outside this role.
    options:
      firewall_rule:
        type: dict
        required: true
        description:
          - The rule to add.
        options:
          port:
            type: str
            required: true
            description: Port or service name.
          proto:
            type: str
            required: false
            choices: [tcp, udp]
            description: Protocol, omitted when unset.
          rule:
            type: str
            required: false
            default: allow
            choices: [allow, deny, limit, reject]
            description: ufw rule type.
```

Aufruf aus einer Dienst-Rolle — nie selbst an der Firewall schrauben:

```yaml
- name: Open the web ports for traefik
  ansible.builtin.include_role:
    name: firewall
    tasks_from: add_rule
  vars:
    firewall_rule:
      port: "{{ traefik_port.port }}"
      proto: "{{ traefik_port.proto }}"
  loop_control:
    loop_var: traefik_port
  loop: "{{ traefik_ports }}"
```

## Bibliothek

Kein `tasks/main.yml`, nur Fähigkeiten. Der Parameter ist ein geprefixtes Dict.

`roles/local_user/tasks/add.yml` (Auszug)

```yaml
---
- name: Create local user {{ local_user_account.name }}
  ansible.builtin.user:
    name: "{{ local_user_account.name }}"
    uid: "{{ local_user_account.uid | default(omit) }}"
    group: "{{ local_user_account.group.name }}"
    groups: "{{ local_user_account.groups | default([]) | map(attribute='name') | list }}"
    shell: "{{ local_user_account.shell | default(omit) }}"
    password: "{{ __local_user_password if local_user_account.password is defined else omit }}"
    update_password: "{{ local_user_account.update_password | default('on_create') }}"
  become: true
  vars:
    __local_user_password: >-
      {{ local_user_account.password
         if local_user_account.password is match('^\$\d\$')
         else local_user_account.password | password_hash('sha512') }}
```

Die aufrufende Rolle macht den `loop_var` direkt zum Parameter der Bibliothek —
kein Umweg über `set_fact` oder eine zweite Variable:

```yaml
- name: Create the configured users
  ansible.builtin.include_role:
    name: local_user
    tasks_from: add
  loop_control:
    loop_var: local_user_account
  loop: "{{ user_accounts }}"
```

## Facts selbst besorgen

Gefiltert und geschützt. Facts werden in `hostvars` gemergt, der Guard macht die
Task zum No-Op, wenn schon gesammelt wurde.

```yaml
- name: Gather network facts for the firewall rules
  ansible.builtin.setup:
    gather_subset:
      - '!all'
      - network
  when: ansible_default_ipv4 is not defined
```

- `'!all'` allein lässt nur das `min`-Subset übrig; jedes weitere Element wird
  dazugesammelt.
- Ohne `become` — Privilegien braucht nur `hardware`/`virtual` (DMI).
- Kein README-Abschnitt „benötigte Facts": diese Task **ist** die Dokumentation.

## command und shell

Nur wenn kein zustandskundiges Modul existiert, und dann mit Abbruchbedingung.

```yaml
- name: Install the beszel agent
  ansible.builtin.command:
    cmd: /tmp/install-agent.sh -p {{ monitoring_agent_port }}
    creates: /opt/beszel-agent/beszel-agent
  become: true

- name: Read the current cluster status
  ansible.builtin.command:
    cmd: microceph status
  changed_when: false
  register: microceph_status
```

Pipes brauchen `pipefail`, sonst schluckt die Shell den Fehler
(`risky-shell-pipe`):

```yaml
- name: Create the wireguard key pair
  ansible.builtin.shell:
    cmd: set -o pipefail && wg genkey | tee privatekey | wg pubkey > publickey
    chdir: "{{ wireguard_config_dir }}"
    creates: "{{ wireguard_config_dir }}/publickey"
    executable: /bin/bash
  become: true
```

## Konfigurationsdateien

**Alleinbesitz → Drop-in.** Die Distributionsdatei bleibt unangetastet,
Rücknahme ist ein `state: absent`.

```yaml
- name: Harden the sshd configuration
  ansible.builtin.template:
    src: sshd_hardening.conf.j2
    dest: /etc/ssh/sshd_config.d/10-hardening.conf
    owner: root
    group: root
    mode: "0600"
    validate: /usr/sbin/sshd -t -f %s
  become: true
  notify: Restart sshd
```

**Geteilter Besitz** — andere Werkzeuge schreiben in dieselbe Datei. `regexp`
zielt auf die aktive Direktive, `insertafter` deckt den Fall ab, dass sie fehlt:

```yaml
- name: Enable ip forwarding in the shared sysctl file
  ansible.builtin.lineinfile:
    path: /etc/sysctl.conf
    regexp: '^\s*net\.ipv4\.ip_forward\s*='
    line: net.ipv4.ip_forward = 1
    insertafter: EOF
    mode: "0644"
    validate: /usr/sbin/sysctl -p %s
  become: true
```

Mehr als eine Zeile in geteiltem Besitz → `ansible.builtin.blockinfile` mit
`marker`, damit der eigene Block wiederfindbar bleibt.

## Playbook

Nur Orchestrierung: Rollenaufrufe, Feature-Toggles, Tags.

```yaml
---
- name: Initial configuration of a linux server
  hosts: servers
  gather_facts: false
  tasks:
    - name: Update the operating system
      ansible.builtin.import_role:
        name: update

    - name: Apply the base system configuration
      ansible.builtin.import_role:
        name: system

    - name: Configure sshd
      ansible.builtin.import_role:
        name: sshd

    - name: Establish the firewall policy
      ansible.builtin.import_role:
        name: firewall
      tags:
        - ufw

    - name: Install docker
      ansible.builtin.import_role:
        name: docker
      tags:
        - docker
      when: '"docker" in host_features'
```

- `import_role` als Standard; `tags` am Aufruf greifen dank statischem Import auf
  alle Tasks der Rolle.
- `include_role` nur dynamisch — Loop über Daten, Rollenname aus Variable, oder
  die Rolle darf bei `when: false` nicht geparst werden.
- Kein `tasks_from`, kein `become`, keine Konfigurationstasks.
