# STATUS — workflow-rapid-prototyping 0.2.0

Umsetzungsplan: Memo 40 im Konzeptprojekt `K-Knowledge/KR-Rules/KRR-Rapid-Prototyping`, freigegeben von iHux am 2026-12-17 im Chat („ok“). Spec 01 2.0 (Memo 39). Jeder Schritt führt diese Tabelle im eigenen Commit nach; im Tag eines Release-Kandidaten sind alle Schritte ☑.

| # | Schritt | Stand | Ergebnis |
|---|---|---|---|
| U1 | `STATUS.md` für 0.2.0 | ☑ | diese Datei |
| U2 | `workflow.yaml` als Baum (Spec § 3) | ☑ | wörtlich aus Spec § 3; mit der Engine 0.2.0-rc5 von `start` bis `done` durchlaufen, beide Ablehnungen (Pfad, Wächter `stand`) |
| U3 | Manifest `0.2.0-rc1`, `depends ==0.2.0-rc5`; README | ☑ | Manifest `0.2.0` (der Kandidat setzt `-rc1` in U6), `depends ==0.2.0-rc5`, Beschreibung; README: Baum, `tree`, Holen `~=0.2.0`, alte Läufe |
| U4 | Regel nach Spec § 4–§ 9 | ☑ | Baum und Pfad, `tree`, fester Satz zum alten Lauf, Knoten statt Zustände, Zähler nur im Tag, Laufdateien, Events des Abschlusses; `grep` ohne Zustände der flachen Maschine |
| U5 | `anja-pruefen` | ☑ | ohne Befund: Manifest, Name, `contents`, Version über `v0.1.0-rc7`, `knowledge-workflows 0.2.0-rc5` im Hub, Lizenz, Inhalt; Typ `workflow` mit Warnung (Spec 01, § 2) |
| U6 | Kurzprobe A2–A5, Kandidat `v0.2.0-rc1` | ☑ | Wegwerf-Kandidat im Test-Vault: Holen mit Engine 0.2.0-rc5, `start` ohne `--definition` → `Iteration[1] / Was als Nächstes?`, `tree`, zwei Ablehnungen, Start mit Ticket → `Kandidat[1] / Umsetzen`; dieser Commit ist `rc1` |
| S1 | Ticket `2026-12-19-2038`: Freigabe führt Intent und Spec mit Abnahmetest der Zielversion nach, ein Commit ohne Sync | ☑ | rc2: Regel (*Iteration*, *Intent und Abnahmetest*, *Sichern*, *Schlussfrage*), `steps` von *Freigabe*; Kurzprobe 2×, freigegeben (KRR, Memo 43) |
| S2 | Ticket `2026-12-20-0211`: Antwort mit dem Kandidaten beginnt mit der Spiegelzeile | ☑ | rc3: Regel (*Sprint-Ziele*, *Iteration*, Schritte 1 und 5 von *Umsetzen*), `steps` von *Umsetzen*; Kurzprobe 3 von 3, freigegeben (KRR, Memo 45) |
| S3 | Ticket `2026-12-20-0252`: Engine mit Bereich `~=0.2.0` statt `==0.2.0-rc5` | ☑ | rc4: `depends`, README; freigegeben ohne Kurzprobe (KRR, Memo 47) |
