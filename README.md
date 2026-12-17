# workflow-rapid-prototyping

Workflow **Rapid Prototyping** für AIbex AIBOS: Iterationen aus Sprint-Ziel, Umsetzen, Test durch den User und Freigabe, ohne Fragepakete. Ein kleines Ziel wird sofort gebaut und danach dokumentiert; ein Vorhaben läuft über Sprints für Absicht, Spec und Implementierungsplan und danach je Teilziel über einen Sprint. Solange ein Lauf aktiv ist, ersetzt der Workflow den geführten Dialog (`knowledge-guided-dialog`).

Die Maschine steht in `workflow.yaml` und läuft auf der Engine `knowledge-workflows`.

## Voraussetzung

AIBOS 0.9 oder neuer unter 1.0, Vault gebunden. AIBOS 0.9 kennt den Typ `workflow` noch nicht und lädt das Paket mit einer Warnung wie ein Wissenspaket.

## Holen

Als Beta (Vorabversion) nur mit Bereich:

```bash
AIBOS_PRERELEASE=1 ~/.aibos/bin/aibos --fetch "workflow-rapid-prototyping~=0.1.0"
```

oder mit der genauen Fassung, etwa `~/.aibos/bin/aibos --fetch "workflow-rapid-prototyping==0.1.0-rc<n>"`. Die Engine `knowledge-workflows` kommt als Abhängigkeit mit.

## Benutzen

Im Chat „Rapid Prototyping“ sagen, auch mit einem Ziel („Rapid Prototyping: bau das Package“) oder beim Aufgreifen eines Tickets. Der Assistent legt sofort los.

## Inhalt

| Teil | Zweck |
|---|---|
| `workflow.yaml` | die Maschine: Auswahl, Umsetzen, Test, Freigabe, Fortsetzung, Abschluss |
| `knowledge/@Rule/Rapid-Prototyping/Rapid Prototyping.md` | die Regel für Assistenten |

## Lizenz

Apache-2.0, siehe `LICENSE` und `NOTICE`.
