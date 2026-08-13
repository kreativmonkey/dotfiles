---
name: ansible-develop
description: Schreibt und erweitert Ansible-Rollen, Task-Dateien und Playbooks im etablierten Stil dieses Setups — Besitz-Prinzip, zentrale Rollen, geprefixte Verträge, argument_specs, Lint-Gate. Verwenden, sobald Ansible-Code entsteht oder verändert wird — auch bei "Rolle", "Playbook", "Task", "Handler", "Molecule", "Collection".
---

# Ansible entwickeln

Leitwort dieses Stils: **Besitz**. Es entscheidet drei Dinge, und fast jede Frage
beim Schreiben ist eine davon:

- **Wer besitzt einen Zustand** → das ist eine Rolle (Granularität, Rollentyp).
- **Wer besitzt eine geteilte Ressource** → nur die Zentrale ändert sie, alle
  anderen rufen sie auf.
- **Wer besitzt eine Datei** → das entscheidet das Modul (`template` vs. `lineinfile`).

Jede Rolle muss **ohne Play-Kontext lauffähig** sein und **collection-fähig**
bleiben. Beim tatsächlichen Schnitt in eine Collection:
[COLLECTION.md](COLLECTION.md) — vorher nicht laden.

Vollständige Code-Muster für alles unten: [PATTERNS.md](PATTERNS.md).

## Ablauf

### 1. Inventar bilden (vor dem ersten Task)

- Öffentliche Einstiegspunkte auflisten: `roles/*/tasks/*.yml` **ohne**
  `__`-Verzeichnisse. Zu jedem Treffer den erwarteten Parameter aus der Datei
  bzw. aus `meta/argument_specs.yml` lesen.
- Projekt-Ist-Zustand lesen statt raten: Paketmanager, Zielplattformen,
  `ansible.cfg` (`remote_user`, Vault), `group_vars`, vorhandenes `molecule/`.

**Fertig, wenn** die Liste der aufrufbaren Einstiegspunkte samt Parameter steht.

### 2. Besitz und Rollentyp festlegen

| Typ | Besitzt | `tasks/main.yml` |
|---|---|---|
| **Dienst** | die Konfiguration eines Dienstes auf dem Host | Pflicht |
| **Zentrale** | eine geteilte Ressource, die mehrere Rollen anfassen wollen | Pflicht (stellt den Grundzustand her), Subtasks sind die API |
| **Bibliothek** | nichts, bietet nur Fähigkeiten an | entfällt |

Granularität: **eine Rolle = ein Besitzer eines Zustands.** Trennen, wenn zwei
Zustände unabhängig ausgerollt werden könnten; zusammenlegen, wenn eine Rolle
allein nie sinnvoll läuft. Rollenname = Dienst oder Nutzen (`sshd`, `firewall`),
`snake_case`, projektweit eindeutig.

**Zentral verwaltete Ressourcen** (Standard, sofern das Projekt nichts anderes
zeigt): Firewall-Regeln, User/Gruppen, SSH-Konfiguration und -Keys, DNS-Records,
Paket-Repositories, Container-Netzwerke und Compose-Stacks, `sysctl`.

Will eine Rolle so eine Ressource ändern:

1. **Einstiegspunkt existiert** → per `include_role` + `tasks_from` aufrufen,
   Parameter als geprefixtes Dict über `vars:`.
2. **Zentrale existiert, kann es nicht** → **die Zentrale erweitern** (neuer
   Einstiegspunkt + `argument_specs`-Eintrag + ggf. Handler), dann von außen
   aufrufen. Nie inline in der aufrufenden Rolle, auch nicht einmalig.
3. **Keine Zentrale vorhanden** → Test: *könnte plausibel eine zweite Rolle
   dieselbe Datei/Regelkette anfassen?* Ja → neue Zentrale anlegen und das in
   der Antwort benennen. Nein → lokal erledigen.
4. **Lesen darf jeder, schreiben nur die Zentrale.** Braucht eine Rolle nur eine
   Information, holt sie sie über Variablen/Facts.

**Fertig, wenn** Typ, besitzter Zustand und jeder Zentralen-Aufruf benannt sind.

### 3. Muss-Fragen gesammelt stellen

Gefragt wird nur, was ein **öffentlicher, später teuer zu ändernder Name oder
Vertrag** ist und sich nicht aus dem Repo ableiten lässt:

- Collection-Namespace und -Name
- der Rollenname, wenn mehr als ein sinnvoller Dienstname existiert
- der Name eines neuen öffentlichen Parameters
- welche Zentrale eine Ressource besitzt, wenn zwei in Frage kommen
- Zielplattformen (nur Debian/Ubuntu, oder muss über `ansible_os_family` verzweigt werden)
- Secret-Quelle: Vault, Bitwarden CLI, oder Variable von außen

Alles andere entscheidet der Agent selbst und **benennt die Annahme** in der
Antwort. Alle Fragen in **einem Block, bevor** geschrieben wird — nicht
tröpfchenweise. Zusammen mit den Fragen Rollentyp und Zentrale nennen, damit
früh widersprochen werden kann.

**Fertig, wenn** keine offene Frage aus der Liste mehr existiert.

### 4. Schreiben

Skelett — was nicht in der Tabelle steht, wird nicht angelegt:

| Pfad | Regel |
|---|---|
| `tasks/main.yml` | Default-Einstiegspunkt (Dienst + Zentrale) |
| `tasks/<verb>.yml` | öffentlicher Einstiegspunkt, imperativ, wiederholt den Rollennamen nicht (`add`, `add_rule`, `compose`) |
| `tasks/__<gruppe>/*.yml` | privates Include, nie von außen per `tasks_from` aufrufbar |
| `meta/argument_specs.yml` | **Pflicht**, ein Eintrag pro öffentlichem Einstiegspunkt; einzige Quelle der Wahrheit für Parameter |
| `meta/main.yml` | nur bei echtem Inhalt. `galaxy_info` gehört in die `galaxy.yml` der Collection, **`dependencies:` ist verboten** — Abhängigkeiten werden explizit per `include_role` aufgerufen. Meist existiert die Datei nicht. |
| `defaults/main.yml` | nur echte, sichere Defaults. Keine Platzhalter, keine Testdaten. Pflichtparameter haben **keinen** Default, sondern `required: true` im `argument_spec`. |
| `vars/main.yml` | nur rolleninterne `__`-Konstanten und Berechnungen |
| `handlers/main.yml` | nur Handler für den eigenen Dienst |
| `README.md` | Zweck + ein Beispielaufruf pro Einstiegspunkt. **Keine Parametertabelle** — die verrottet gegen `argument_specs`. |
| `files/`, `templates/` | nach Bedarf, Templates immer `.j2` |

Verträge und Namen:

- Öffentliche Parameter sind **mit dem Rollennamen geprefixte Dicts**:
  `firewall_rule: {port, proto, rule}`, `local_user_account: {name, group, groups}`.
- `__foo` heißt **privat** — für Variablen *und* für `tasks/__gruppe/`. Nie etwas,
  das ein Aufrufer setzt.
- `loop_var` ist bei jeder Schleife Pflicht, geprefixt, nie das nackte `item`.
- Alles `snake_case`, auch Dateinamen.

Ausführung:

- **FQCN immer** (`ansible.builtin.package`, nicht `package`).
- **`become: true` pro Task**, nie auf Play- oder Rollen-Ebene.
- **Idempotenz:** Modul, das den Zustand kennt, vor `command`/`shell`. Bleibt nur
  die Shell, dann **zwingend** `creates:`/`removes:` oder `changed_when:`.
- **Facts:** Die Rolle versorgt sich selbst — gefiltertes `ansible.builtin.setup`
  mit `when`-Guard gegen den Fact, den sie braucht. Nacktes `setup:` ist
  verboten, `become` braucht es nur für `hardware`/`virtual`. Die meisten Facts
  (`ansible_os_family`, `ansible_architecture`, `ansible_lsb`, `ansible_env`)
  liegen im `min`-Subset; teuer sind `network`, `hardware`, `virtual`.
- **Konfigurationsdateien nach Besitz:** Ansible besitzt die Datei → Drop-in
  (`/etc/ssh/sshd_config.d/`, `/etc/sysctl.d/`, systemd-Override) oder
  `ansible.builtin.template`. Geteilter Besitz mit anderen Werkzeugen →
  `lineinfile`/`blockinfile`, `regexp` auf die **aktive** Direktive, nie auf einen
  Kommentar. `template` **niemals** auf eine Datei, die Ansible nicht besitzt.
- Jede geschriebene Datei: `mode` explizit als String (`"0644"`), `owner`/`group`
  explizit, `validate:` wo das Werkzeug es kann (`sshd -t -f %s`, `visudo -cf %s`).
  `backup:` ist kein Ersatz für `validate`.
- **Task-Anatomie** (Reihenfolge fix): `name` → FQCN-Modul + Argumente → `become`
  → `register`/`notify` → `loop_control` → `loop` → `when` → `vars`. Task-Namen
  beginnen groß, wiederholen den Rollennamen nicht, Jinja steht **nur am Ende**.

Playbooks:

- Playbooks **orchestrieren nur** — keine Konfigurationstasks, die in eine Rolle
  gehören.
- `ansible.builtin.import_role` ist Standard (statisch, `tags` am Aufruf greifen
  auf alle Tasks). `include_role` nur wenn dynamisch nötig: Loop über Daten,
  Rollenname aus Variable, oder die Rolle darf bei `when: false` nicht geparst werden.
- **`tasks_from` ist rollen-intern.** Playbooks binden Rollen ein, nie Subtasks.
  Iteration über eine Liste gehört in eine Rolle.
- Play-Name Pflicht, `gather_facts: false` als Default, `hosts:` nie `all`, wenn
  eine Gruppe reicht. Dateiname `<verb>_<objekt>.yml` mit `initialize_`,
  `setup_`, `update_`, `check_`.

**Fertig, wenn** jede geschriebene Datei diese Regeln erfüllt und jeder
Pflichtparameter im `argument_spec` steht.

### 5. Gate

- `ansible-lint --profile production` muss grün sein. Fehlt die Konfiguration,
  [assets/.ansible-lint](assets/.ansible-lint) ins Projektwurzelverzeichnis legen.
  yamllint läuft darin eingebettet (`yaml`-Regel) — kein zweiter Aufruf nötig.
- Fehlt das Tooling: `ansible-lint` und `yamllint` in die `flake.nix` des
  Projekts aufnehmen (Skill `nix-dev-env`), nicht global installieren. Lint läuft
  in der Dev-Shell.
- **Molecule** nur anfassen, wenn `molecule/` schon existiert (dann Szenarien
  mitpflegen und grün halten) oder es explizit gewünscht ist.
- Dynamische Prüfung gehört dem Menschen: zweimal echt laufen lassen, der zweite
  Lauf muss `changed=0` liefern. Diesen Hinweis mit dem konkreten Befehl in der
  Antwort mitgeben.

**Fertig, wenn** Lint grün ist — nicht vorher.

### 6. Fundliste

Regelbrüche in Altcode, über die der Weg führt, werden **benannt und nicht
ungefragt angefasst**. Am Ende der Antwort als Liste mit `pfad:zeile`, getrennt
von der eigentlichen Änderung.

## Verboten

`tests/`-Verzeichnisse (Galaxy-Boilerplate) · `galaxy_info`-Platzhalter ·
`dependencies:` · nacktes `item` · nacktes `setup:` · `become` am Play ·
`command`/`shell` ohne `creates`/`removes`/`changed_when` · `template` auf
fremdbesessene Dateien · `tasks_from` aus einem Playbook · Zugriff auf Dateien
fremder Rollen · repo-relative Pfade in einer Rolle · Parametertabellen im README
