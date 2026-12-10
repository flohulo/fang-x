<h1 align="center">Fang X</h1>

<p align="center">
  <strong>Ein GPS-Fangspiel für draussen – kostenlos*, werbefrei und Open Source.</strong>
</p>

<p align="center">
  <a href="https://github.com/flohulo/fang-x/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/flohulo/fang-x/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="Lizenz: AGPL-3.0-only" src="https://img.shields.io/badge/Lizenz-AGPL--3.0--only-blue.svg"></a>
</p>

<p align="center">
  <a href="https://fang-x.freizeit.workers.dev/">Jetzt spielen</a> ·
  <a href="https://flohulo.github.io/fang-x/handbuch/">Handbuch</a> ·
  <a href="https://flohulo.github.io/fang-x-status/">Status</a>
</p>

<p align="center">
  <sub>* Fang X selbst kostet nichts. Du brauchst aber während der ganzen Runde durchgängig eine
  Internetverbindung; dabei können Kosten für mobile Daten anfallen.</sub>
</p>

---

Eine Person ist **X** und versucht zu entkommen. Die anderen sind **Detektive** und suchen X
mithilfe regelmässiger Standort-Hinweise. Wie ihr den Fang bestätigt, legt ihr vor dem Spiel fest:
automatisch in der Nähe oder gemeinsam per Foto-Fang in der App.

## So startest du eine Runde

1. Öffne [Fang X](https://fang-x.freizeit.workers.dev/) und erstelle ein Spiel.
2. Teile den Spiel-Code oder den QR-Code mit den anderen.
3. Alle treten bei und wählen **X** oder **Detektiv**. Der Host kann die Spielregeln anpassen.
4. Erlaubt den Standortzugriff und startet die Runde. X bekommt einen Vorsprung, danach machen
   sich die Detektive auf die Suche.

Du kannst Fang X auch auf dem Startbildschirm deines Handys installieren. Das Handbuch erklärt
die [ersten Schritte](https://flohulo.github.io/fang-x/handbuch/Erste-Schritte/) und
[alle Spieleinstellungen](https://flohulo.github.io/fang-x/handbuch/Spieleinstellungen/).

## Was du beim Spielen machen kannst

- **Eigene Regeln festlegen:** Der Host wählt unter anderem Spieldauer, Vorsprung, Häufigkeit und
  Genauigkeit der Standort-Hinweise sowie Fangart und Spielgebiet.
- **Im Team suchen:** Detektive können Verdachtsorte und abgesuchte Stellen auf der Karte markieren.
- **In Kontakt bleiben:** Während der Runde gibt es einen Chat. Der Host kann ausserdem den
  Sprechfunk für Detektive einschalten.
- **Den Ping-Trick nutzen:** X kann einmal pro Runde eine Standortmeldung überspringen oder
  verfälschen, wenn der Host die Funktion eingeschaltet lässt.
- **Die Runde anschauen:** Am Ende zeigt Fang X eine Auswertung mit Spielzeit, Sichtungen,
  knappstem Abstand und gelaufener Strecke. Gespeichert werden dabei nur Summen, kein
  Routenverlauf.

Im [Handbuch](https://flohulo.github.io/fang-x/handbuch/) findest du Erklärungen zu den Regeln,
Einstellungen und Funktionen.

## Datenschutz und sicheres Spielen

- Du brauchst kein Benutzerkonto.
- Fang X überträgt Standorte während des Spiels, damit die Karte und die Suche funktionieren.
  Routenverläufe werden nicht gespeichert. Der Spielmittelpunkt wird für die laufende Runde
  benötigt und danach gelöscht.
- Chat-Nachrichten werden nach Spielende verworfen.
- Beim Foto-Fang werden keine Fotos in die App hochgeladen; die Spielenden bestätigen den Fang
  gemeinsam in der App.
- Die Standortfreigabe wird von deinem Browser angefragt. Du kannst sie in den Browser- oder
  Geräteeinstellungen jederzeit widerrufen.
- Spielt an sicheren, öffentlichen Orten, achtet auf den Verkehr und respektiert die Privatsphäre
  anderer. Vereinbart vor dem Start einen Treffpunkt für das Ende der Runde.

Informationen zur Verarbeitung deiner Daten findest du auch in den Datenschutzhinweisen im Menü
der App. Ob der Server läuft und ob eine Störung bekannt ist, siehst du auf der
[Statusseite](https://flohulo.github.io/fang-x-status/).

### Kartendaten

Für Karten nutzt Fang X [OpenFreeMap](https://openfreemap.org/) auf Basis von
[OpenStreetMap](https://www.openstreetmap.org/). Die Kartendaten sind © OpenStreetMap-Mitwirkende.
Über den Karten-Button lässt sich optional eine Satellitenkarte einblenden: Sentinel-2 cloudless
2025 von [EOX](https://cloudless.eox.at/) (© EOX IT Services GmbH, CC BY-NC-SA 4.0). In der
Schweiz wird bei Nahaufnahmen zusätzlich das amtliche Luftbild SWISSIMAGE von
[swisstopo](https://www.swisstopo.admin.ch/en/orthoimage-swissimage-10) eingeblendet
(© swisstopo, freie Geodaten des Bundes).

## Übersetzen

Fang X gibt es auf Deutsch (Quellsprache) und Englisch. Weitere Sprachen werden über
[Weblate](https://translate.codeberg.org/engage/fang-x/) gepflegt – ohne Programmierkenntnisse, direkt
im Browser. Wie das funktioniert und wie eine neue Sprache dazukommt, steht in
[CONTRIBUTING.md](CONTRIBUTING.md#übersetzen).

## Mitmachen

Fehlerberichte und Verbesserungsvorschläge sind willkommen. Nutze dafür die
[Issue-Vorlagen](https://github.com/flohulo/fang-x/issues/new/choose) oder eröffne einen
[Pull Request](https://github.com/flohulo/fang-x/pulls). Bitte teile dabei keine echten
Standortdaten oder privaten Spielcodes. Sicherheitsprobleme sollten privat gemäss
[SECURITY.md](SECURITY.md) gemeldet werden.

## Lizenz

Der Quellcode steht unter der [AGPL-3.0-only](LICENSE).
