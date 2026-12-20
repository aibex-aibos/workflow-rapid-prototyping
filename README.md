# workflow-rapid-prototyping

Workflow **Rapid Prototyping** für AIbex AIBOS: Iterationen aus Sprint-Ziel, Umsetzen, Test durch den User und Freigabe, ohne Fragepakete. Ein kleines Ziel wird sofort gebaut und danach dokumentiert; ein Vorhaben läuft über Sprints für Absicht, Spec und Implementierungsplan und danach je Teilziel über einen Sprint. Solange ein Lauf aktiv ist, ersetzt der Workflow den geführten Dialog (`knowledge-guided-dialog`).

Die YAML-Definition in `workflow.yaml` ist ein Baum aus Schritten, Entscheidungen und Schleifen; sie läuft auf der Engine `knowledge-workflows` 0.2 (ab Paketversion 0.2.0, vorher eine flache Zustandsmaschine). Den Baum mit dem Stand eines Laufs zeigt `~/.aibos/bin/aibos --run workflow tree`.

## Voraussetzung

AIBOS 0.9 oder neuer unter 1.0, Vault gebunden. AIBOS 0.9 kennt den Typ `workflow` noch nicht und lädt das Paket mit einer Warnung wie ein Wissenspaket.

## Holen

```bash
~/.aibos/bin/aibos --fetch workflow-rapid-prototyping
```

Spätere Release-Kandidaten (Beta) gibt es nur mit Bereich, etwa `AIBOS_PRERELEASE=1 ~/.aibos/bin/aibos --fetch "workflow-rapid-prototyping~=0.2.1"`, oder mit der genauen Fassung `"workflow-rapid-prototyping==<x.y.z>-rc<n>"`. Die Engine `knowledge-workflows` 0.2 (Bereich `~=0.2.0`) kommt als Abhängigkeit mit. Läufe aus 0.1 lassen sich mit der Engine 0.2 nur lesen; ein neuer Lauf beginnt mit „Rapid Prototyping“.

## Benutzen

Im Chat „Rapid Prototyping“ sagen, auch mit einem Ziel („Rapid Prototyping: bau das Package“) oder beim Aufgreifen eines Tickets. Der Assistent legt sofort los.

## Inhalt

| Teil | Zweck |
|---|---|
| `workflow.yaml` | die YAML-Definition als Baum: Schleife *Iteration* mit Schleife *Kandidat* (Umsetzen, Test), Freigabe, Weitere Iteration?; Gruppe *Abschluss* |
| `knowledge/@Rule/Rapid-Prototyping/Rapid Prototyping.md` | die Regel für Assistenten |

## Lizenz

Apache-2.0, siehe `LICENSE` und `NOTICE`.
