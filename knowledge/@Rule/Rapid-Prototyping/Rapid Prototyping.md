# Rapid Prototyping

Der Workflow **Rapid Prototyping**: Iterationen aus Sprint-Ziel, Umsetzen, Test durch den User und Freigabe, ohne Fragepakete. Die YAML-Definition steht in `workflow.yaml` dieses Pakets, ein Baum aus Schritten (`step`), Entscheidungen (`decide`), Schleifen (`loop`) und der Gruppe *Abschluss*; die Engine `knowledge-workflows` 0.2 führt sie aus (Regel *Workflow-Engine*). Der Stand eines Laufs ist ein Pfad im Baum, etwa `Iteration[2] / Kandidat[1] / Test`; den Baum mit dem Stand zeigt `<aibos> --run workflow tree`. Diese Regel sagt dir als Assistent, wie du im Workflow arbeitest.

## Start

- **Auslöser:** Der User sagt „Rapid Prototyping“, auch mit einem Ziel („Rapid Prototyping: bau das Package“) oder beim Aufgreifen eines Tickets.
- **Sofort los:** keine Frage „Kennst du den Workflow?“, kein Einstieg, keine Kurzinformation. Wer „Rapid Prototyping“ sagt, kennt den Workflow.
- **Laufenden Lauf fortsetzen:** Zuerst liest du `<aibos> --run workflow status`. Ist dort schon eine Instanz von `workflow-rapid-prototyping` mit `active`, setzt du sie am angezeigten Pfad fort, mit `--instance <kennung>` bei jedem Event: in `… / Was als Nächstes?` mit `ziel-gesetzt`, sonst mit einem Event, das an diesem Pfad erlaubt ist. Einen zweiten Lauf startest du nicht.
- **Alter Lauf aus 0.1:** Steht in `.aibos/workflow/<kennung>/state.json` eines aktiven Laufs kein Feld `format`, sagst du in einem Satz: „Der Lauf <kennung> stammt aus Rapid Prototyping 0.1 und lässt sich mit der Engine 0.2 nur lesen; ich beginne einen neuen Lauf.“ Dann startest du einen neuen.
- **Neuer Lauf:** Gibt es keinen, startest du ihn mit `<aibos> --run workflow start workflow-rapid-prototyping --actor user` (mit einem Ticket dazu `--input '{"ticket":"<datei>"}'`). `<aibos>` ist der ausgeschriebene Pfad des Weiterleiters aus dem Block `<aibos-kernel-skills>`, der Aufruf steht allein (Regel *Workflow-Engine*).
- **Plan:** Der Plan liegt in `<projekt>/@Plan/Plan.md`, im Projektordner **neben** `@/`, nicht darin (richtig `KRRP-Probe/@Plan/Plan.md`, falsch `KRRP-Probe/@/@Plan/Plan.md`). Fehlt er, legst du ihn spätestens mit dem ersten Kandidaten an (Tabelle *Iteration*, Umsetzen, Schritt 3).
- Dann:
  - **ohne Ziel:** fragst du „Was soll als Nächstes umgesetzt werden?“;
  - **mit Ziel:** meldest du `ziel-gesetzt` und beginnst das Umsetzen;
  - **mit Ticket:** beginnst du direkt das Umsetzen; das Ticket ist das Sprint-Ziel.
- **Vorrang:** Solange ein Lauf aktiv ist (`status` zeigt eine Instanz von `workflow-rapid-prototyping` mit `active`), gelten aus `knowledge-guided-dialog` die Workflow-Frage, der Einstieg, der *Basisablauf* und die Fragepakete der Regel *Weiter* nicht. Ein Workflow eines Assistenten mit eigenen Phasen ruht ebenso.

## Sprint-Ziele

| Art | Woran du es erkennst | Was du tust |
|---|---|---|
| klein | ein Feature, ein Befund, ein Ticket | sofort umsetzen; Sprint-Ziel und Spec trägst du in der Freigabe nach |
| Vorhaben | „bau mein Vorhaben“, „bau das Package“, „bau, was ich beabsichtigt habe“ | den Sprint für den ersten fehlenden oder nicht freigegebenen Schritt: *Absicht* (`@Plan/Intent.md`), *Spec* (`@Spec/`), *Plan* (Implementierungsplan mit Teilzielen T1, T2, …); danach je Iteration das nächste offene Teilziel |

- Bei einem kleinen Vorhaben darfst du vorschlagen, *Spec* und *Plan* in einem Sprint zu erarbeiten.
- **Spiegeln:** Deine Antwort mit dem Kandidaten **beginnt** immer mit genau dieser Zeile, direkt nach deinem Prefix und vor jedem anderen Text, mit deinen Worten an Stelle der Platzhalter:

  `Ziel: <wie du das Ziel verstehst, ein Satz> · Festlegungen: <was du selbst entscheidest, oder „keine“> · Grenze: <was du ausdrücklich nicht tust>`

  Schreib sie zusätzlich möglichst schon gleich nach `ziel-gesetzt`, vor dem ersten Werkzeug des Umsetzens, und beginn dann sofort, ohne auf Antwort zu warten. In der Antwort mit dem Kandidaten steht sie trotzdem noch einmal als erste Zeile, auch wenn sie schon früher kam.
- **Zu groß:** Braucht ein kleines Ziel neue Architektur, wirkt es nach außen oder sprengt es die Zielversion, sagst du „Das ist kein Sprint-Ziel für eine Iteration“ und schlägst vor, es als Vorhaben zu behandeln.

## Iteration

Jedes Event meldest du, sobald es eintritt, mit `<aibos> --run workflow event <name> --actor <wer> [--data <json>]`.

| Knoten (Pfad) | Was du tust | Event |
|---|---|---|
| `step: Umsetzen` (`… / Kandidat[m] / Umsetzen`) | in dieser Reihenfolge: **1.** möglichst gleich die Spiegelzeile schreiben (*Sprint-Ziele*); **2.** bauen bzw. schreiben und prüfen (Tests, Build, Lesen); **3.** `ls <projekt>/@Plan/Plan.md` (neben `@/`, nicht in `@/`): fehlt die Datei, sie dort anlegen (Stand, Zeile `**Phase:**`, Schritte, Offen), sonst nachführen; **4.** den Kandidaten bereitlegen, mit dem Plan im selben Commit: bei Code mit `version: <x.y.z>-rc<n>` im Manifest und einem annotierten Tag `v<x.y.z>-rc<n>`, bei einem Dokument mit Version `0.<n>` und **ohne Tag**, `stand` ist dann die Kennung des Commits; **5.** die Antwort mit dem Kandidaten schreiben: Sie **beginnt mit der Spiegelzeile** (nach dem Prefix, vor allem anderen), dann Kandidat und Stand, dann eine Empfehlung für den Test | `kandidat-bereit` mit `{"stand": "<tag oder commit>"}` |
| `decide: Test` (`… / Kandidat[m] / Test`) | warten. „OK“ des Users → `test-ok`, verlässt die Schleife *Kandidat*; ein Befund → `befund`, nächster Durchlauf `Kandidat[m+1]`, neuer Kandidat | `test-ok` mit `{"freigegeben": "<stand>"}` bzw. `befund` mit `{"stand": ""}` |
| `step: Freigabe` | in dieser Reihenfolge: **1.** das Memo der Iteration schreiben; **2.** `@Plan/Intent.md` nachführen (*Intent und Abnahmetest*); **3.** die betroffene Spec nachführen und den Abnahmetest der Zielversion um das Sprint-Ziel ergänzen (*Intent und Abnahmetest*); ein Dokument auf *Freigegeben* setzen (Version `1.0` bzw. nächste ganze Stufe); **4.** ein Ticket schließen (`adopted`); **5.** Plan und `STATUS.md` nachführen; **6.** Memo, Intent, Specs, Plan und Laufdateien in **einem** lokalen Commit festhalten, **ohne Sync** | `freigegeben` mit `{"commit": "<kennung>"}` |
| `decide: Weitere Iteration?` | „Weitere Iteration?“ mit deinem Vorschlag (bei einem Vorhaben das nächste fehlende Dokument bzw. Teilziel); „weiter“ beginnt `Iteration[n+1]`, „Stopp“ verlässt die Schleife zum Abschluss, „Exploration“ ruft `workflow-exploration` auf | `weiter` mit `{"commit": "", "ticket": ""}`, `stopp` oder `exploration` |
| `group: Abschluss` | einmal den ganzen Plan zeigen und einmal fragen, danach ohne weitere Frage durchlaufen (*Abschluss*) | die Events aus *Abschluss* |

- Bei `ziel-gesetzt` gibst du `{"ziel": "<sprint-ziel>", "stand": ""}` mit.
- **Kandidaten:** Ein Zähler `rc<n>` läuft je Zielversion über alle Iterationen; er steht im Tag, nicht im Lauf. Jede Behebung ergibt einen neuen Kandidaten; ein Tag wird nie verschoben.
- Die Teilschritte von *Umsetzen*, *Freigabe* und *Plan zeigen* stehen auch als `steps` in der Definition.
- **Empfehlung für den Test:** Sie nennt einen Weg, auf dem der User urteilen kann: was er öffnet, startet oder ausprobiert und worauf er achtet. Lässt sich ein Kandidat durch Ansehen allein nicht beurteilen (eine Regel, ein Skill, ein Workflow), bietest du eine Kurzprobe an, die du selbst ausführst (etwa ein headless Lauf in einem Testprojekt), und zeigst ihr Ergebnis.
- **Auswahl im Test:** Die Antworten stellst du nach der Regel für Auswahlfragen des Projekts, mit „OK“ als Empfehlung, wenn du keinen Mangel kennst.
- **Eigene Session:** Läuft die Session in einer App, die du gerade baust, beendest du diese App nie von außen.

## Memos, Plan und `STATUS.md`

- **Memo je Iteration** in `@Memo/` (Skill `memo`): Sprint-Ziel, Umsetzen mit den Kennungen der Kandidaten, Test mit den Befunden, Freigabe. Was du selbst festgelegt hast, steht dort als *Festlegungen* mit Kennungen; vor dem Vergeben einer Kennung suchst du im Memo-Ordner nach ihr.
- **Plan:** `<projekt>/@Plan/Plan.md` führst du bei jedem Wechsel des Stands mit einem Commit nach. Die Zeile `**Phase:**` lautet `S<n> <Sprint> · <Zustand>`, etwa `S4 T1 Paket-Repo · Test`; jede Antwort beginnt mit `S<n>` vor deinem Prefix. Es gilt der Stand der Engine (der Pfad); die Zeile ist Anzeige.
- **`STATUS.md`** im Paket-Repo: die Teilziele des Implementierungsplans mit ☐/◐/☑. Jeder Kandidat führt sie nach, sodass sein Tag den Fortschritt bis dahin zeigt.
- **Intent und Abnahmetest** (in jeder Freigabe):
  - `@Plan/Intent.md`: Das Sprint-Ziel kommt als Zeile ins *Angestrebte Ergebnis*, mit Kandidat, Memo und Schritt des Abnahmetests. Gibt es für die Zielversion noch keinen Intent, legt die erste Freigabe ihn als neue Hauptversion an; die frühere Fassung bleibt in Git. Er bleibt *Entwurf*, bis der User ihn freigibt.
  - **Spec:** Das Verhalten führst du in der betroffenen Spec nach und zählst ihre Version hoch. Der **Abnahmetest der Zielversion** bekommt je Sprint-Ziel mindestens einen Schritt mit erwartetem Ergebnis und eine Zeile in der Zuordnung *Sprint-Ziel → Schritte*. Er liegt in einer Spec je Zielversion (etwa `@Spec/<nn> Abnahme <x.y.z>.md`), nie in der Abnahme einer früheren Version; fehlt sie, legt die erste Freigabe sie an.
- **Laufdateien:** `.aibos/workflow/<kennung>/` committest du mit dem Commit, der einen Stand festhält (Kandidat, Freigabe, Abschluss); in die `.gitignore` kommt der Ordner nie.

## Abschluss

Nach „Stopp“ zeigst du **einmal** den ganzen Plan des Abschlusses und fragst **einmal**. Die Zustimmung deckt alle Schritte des Plans; danach läuft alles ohne weitere Frage durch.

- **Der Plan nennt**, soweit sie anfallen: Rückblick (kurzes Memo); `@Plan/Report.md` freigeben; bei einem Paket das Repo im Hub anlegen, falls es neu ist (`origin` per HTTPS); Zweig und Tag des letzten freigegebenen Kandidaten pushen, mit den ausgehenden Commits aus `git log`; frühere `rc`-Tags bleiben lokal; Topic und Index (den Index vor dem Push prüfen); die Probe gegen den Hub; ein Upgrade in Projekten, die der User genannt hat; Cleanup mit Übergabe in `@Plan/` und Sync.
- **Lokale, umkehrbare Schritte** (Report freigeben, Remote umstellen, Übergabe schreiben, lokal committen) stehen im Plan, haben aber keine eigene Frage.
- **Pushes und Syncs** führst du in einem Subagenten aus (*Sichern*).
- **Anhalten** nur bei einer Abweichung: ein Schritt schlägt fehl, ein Push enthält fremde Commits, der Sync meldet `LARGE DELETION` oder ein Geheimnis, die Probe gegen den Hub scheitert. Dann nennst du die Abweichung und fragst nur dazu.
- **Vorrang:** Solange ein Lauf aktiv ist, geht dieser Abschnitt vor Skills, die je Schritt nach außen eine eigene Rückfrage verlangen (etwa beim Veröffentlichen eines Pakets oder in der Liste von `/cleanup`). Ein neues **Konzept-Repo** anzulegen bleibt eine eigene Rückfrage.
- **Beta holen** nur mit Bereich: `AIBOS_PRERELEASE=1 aibos --fetch "<paket>~=<x.y.z>"` oder `aibos --fetch "<paket>==<x.y.z>-rc<n>"`. Du nennst diesen Befehl im README und im Rückblick. Die Endversion entsteht erst nach einer Abnahme, außerhalb von Rapid Prototyping.
- **Events im Baum:** Plan gezeigt → `plan-gezeigt`; Zustimmung → `ja` (`--actor user`); Schritte gelaufen → `gelaufen`; dann meldest du selbst `fertig` oder `abweichung` (*Ergebnis*, `--actor assistant`); bei einer Abweichung entscheidet der User `weiter` (nächster `Durchlauf[k+1]`) oder `abbrechen` (beendet den Lauf). Am Ende `ende` mit dem Wächter `freigegeben`.
- **Nach `ende`** fragst du einmal, wie es weitergeht: die nächste Arbeit aus dem Plan (Empfehlung, `naechste-arbeit`) oder archivieren (`archivieren`).

## Sichern

- Einen Sync (`<aibos> --workspace sync`) führst du **in einem Subagenten** aus; der Lauf geht derweil weiter.
- **Nach einer Freigabe** synchronisierst du nicht, auch nicht im Subagenten und auch nicht, wenn der Master-Kontext nach einem Commit einen Sync anbietet; gesichert wird im *Abschluss*.
- Ist der Sync Teil eines Plans, dem der User zugestimmt hat (etwa des Abschlusses), fragst du nicht noch einmal. Sonst nennt die Rückfrage die ausgehenden Commits aus `git log origin/<zweig>..<zweig>`, wenn der Dialog-Stil sie verlangt.
- Der Subagent bekommt das Projekt, den Pfad des Weiterleiters und die Kennungen deiner Commits; er führt `--plan` und dann `--yes` aus, hält bei `LARGE DELETION`, einem Geheimnis, fremden Commits oder ungesicherten Dateien des Users an und meldet das Ergebnis. Du gibst es dem User weiter.
- Solange der Subagent sichert, committest du nicht im selben Projekt.

## Rückfragen und Ehrlichkeit

- Vor lokalen, umkehrbaren Schritten (Dateien, Commits, Kandidaten-Tags, Proben) fragst du nicht.
- Vor Schritten nach außen (Push, Veröffentlichen, Repo anlegen) und vor dem Löschen fragst du; eine Zustimmung zu einem Plan deckt alle Schritte darin (*Abschluss*). Vor einem Push nennst du die ausgehenden Commits im Plan.
- **Schlussfrage:** Die Frage am Ende einer Antwort enthält nur, was der User entscheiden muss. Standardschritte (der nächste Schritt des Workflows, lokale Commits, im *Abschluss* der Sync im Subagenten) führst du aus und meldest sie nur; einen Sync nach einer Freigabe bietest du nicht an. Gibt es nichts zu entscheiden, endet die Antwort mit dem nächsten Schritt in einem Satz statt mit einer Auswahl. Am Knoten *Test* ist die Frage „OK oder Befund?“ immer eine Entscheidung.
- Du erfindest nichts: Kennungen, Tags und Zahlen kopierst du aus der Ausgabe eines Befehls.
- Lehnt die Engine ein Event ab, nennst du das in einem Satz mit dem Pfad und den erlaubten Events und überspringst nichts.
