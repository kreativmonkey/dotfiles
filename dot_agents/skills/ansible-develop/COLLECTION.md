# Schnitt in eine Collection

Nur laden, wenn aus einem Rollen-Repo tatsächlich eine Collection wird. Die
Regeln aus `SKILL.md` sind so gebaut, dass beim Schnitt kein Rollen-Inhalt
angefasst werden muss.

## Vorher fragen

Namespace und Name **erfragen, nie raten** — sie sind der öffentlichste Name des
Projekts und später nur mit Bruch änderbar. Beides `snake_case`, keine
Bindestriche.

## Layout

```
galaxy.yml                  namespace, name, version, readme, authors, license, tags
meta/runtime.yml            requires_ansible: '>=2.16'
roles/<rolle>/              unverändert übernommen
playbooks/<verb>_<objekt>.yml
plugins/                    nur wenn eigene Module/Filter existieren
```

- `galaxy.yml` ersetzt jedes `galaxy_info` aus `roles/*/meta/main.yml` — die
  Rollen-Metadaten wandern **nicht** mit.
- `meta/runtime.yml` mit `requires_ansible` ist Pflicht, sonst schlägt
  `ansible-lint` (`meta-runtime`) fehl.
- `README.md` der Collection listet die Rollen; die Parameter bleiben in den
  `argument_specs.yml` der Rollen.

## Namensauflösung

- **Innerhalb** der Collection lösen Geschwister-Rollen über den impliziten
  Collection-Suchpfad auf: `include_role: name: firewall` aus `traefik` heraus
  funktioniert unverändert. Kein FQCN-Sweep in den Rollen.
- **Von außen** ist FQCN Pflicht: `namespace.name.firewall`. Betroffen sind nur
  die Playbooks und fremde Projekte.
- `tasks_from` bleibt rollen-intern. Ein Playbook, das `tasks_from` benutzt,
  koppelt sich an die interne Dateiaufteilung einer Rolle und blockiert damit
  jeden Umbau — vor dem Schnitt auflösen.

## Konsumenten

Verbrauchende Projekte binden die Collection über `collections/requirements.yml`
ein (Git-URL mit `version:` auf einem Tag, kein `main`). Der Tag ist die
Versionierung — `galaxy.yml` `version:` und Tag müssen übereinstimmen.

## CI und Molecule

Beim Schnitt lohnt sich das erste Mal echtes Testen, weil die Rollen ab jetzt
fremde Konsumenten haben:

- `molecule/default/` mit Container-Driver, ein Szenario pro Rollentyp, das die
  Idempotenz prüft (`molecule test` fährt `converge` + `idempotence`).
- Pipeline (Forgejo Actions) mit zwei Jobs: `ansible-lint --profile production`
  und `molecule test`. Tooling kommt aus der `flake.nix`, damit lokal und CI
  identisch sind.
- Existiert `molecule/` schon, werden die Szenarien mitgepflegt statt ignoriert.
