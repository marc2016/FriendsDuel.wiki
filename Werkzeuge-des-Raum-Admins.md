# Werkzeuge des Raum-Admins

Wer einen Raum eröffnet, ist sein **Raum-Admin**. Er hat in jeder Phase den Knopf **„Einstellungen“** und während des Abends eine Bedienleiste unter dem Spiel. Alle anderen sehen die Playlist, ändern können sie nichts.

<img src="https://raw.githubusercontent.com/marc2016/FriendsDuel/8a1dfdabff7838cee8d210743fdaabbe4b94937e/docs/screenshots/phone-playlist.png" width="220" alt="Einstellungen, Abschnitt Playlist"> <img src="https://raw.githubusercontent.com/marc2016/FriendsDuel/8a1dfdabff7838cee8d210743fdaabbe4b94937e/docs/screenshots/phone-spiele.png" width="220" alt="Einstellungen einer Runde">

## Die Einstellungen

| Abschnitt | Was man dort tut |
|---|---|
| **Raum** | Raum-Code und Einladungslink; in der Lobby die Zahl der Spielerplätze (2 bis 12) und „Raum schließen“. |
| **Playlist** | Spiele hinzufügen, verschieben, entfernen, Multiplikator ×1 bis ×5; Reihenfolge und Vorschau wählen. Während des Abends steht die Playlist fest. |
| **Spiele** | Die Einstellungen jeder Runde, etwa Zahl der Fragen, Paket oder Kategorie, Zeitlimits und Punkte. Nur in der Lobby änderbar. |
| **Spieler** | Spieler ins andere Team verschieben (nicht während einer Runde), entfernen, zum Raum-Admin machen; in der Lobby Bots dazuholen. |
| **Punkte** | Punkte je Runde, übersprungene Runden und alle Korrekturen; während des Abends den Stand eines Teams korrigieren. |

## Reihenfolge und Vorschau

- **Feste Reihenfolge:** Die Spiele laufen so, wie sie in der Playlist stehen.
- **Glücksrad:** Vor jedem Spiel dreht ein Rad mit allen Spielen, die noch nicht dran waren.
- **Zeigen:** Alle sehen die Spiele des Abends schon in der Lobby.
- **Überraschung:** Die anderen sehen nur verdeckte Karten, jedes Spiel wird erst zu Beginn enthüllt.

## Während des Abends

- **Anhalten und Fortsetzen:** Alle Zeitlimits stehen still, niemand kann buzzern. Geht auch in der Rundenpause.
- **Runde überspringen:** beendet die laufende Runde ohne Punkte.
- **Nächste Runde starten:** in der Rundenpause, ohne auf alle „Bereit“ zu warten.
- **Punkte korrigieren:** unter „Punkte“; alle sehen kurz einen Hinweis wie „Punkte korrigiert: Rot +20“.
- **Nachwerten:** Hat das Spiel eine richtige Antwort nicht erkannt, gibt es je nach Spiel eigene Knöpfe, etwa „Doch richtig“ beim Umfragebrett oder das Zusammenlegen zweier gleich gemeinter Antworten bei Mehrheit gewinnt.

Verliert ein Team seinen letzten verbundenen Spieler, hält das Spiel von selbst an. Der Raum-Admin entscheidet, ob er wartet oder ohne das Team fortsetzt.

## Bots

Bots holt der Raum-Admin in der Lobby unter **„Spieler“ → „Bot dazuholen“**: Stärke Leicht, Mittel oder Schwer, Team Rot, Blau oder „Auto“ (das kleinere Team). Sie belegen einen Spielerplatz, tragen ein grünes Schild „Bot“ und lassen sich verschieben und entfernen wie jeder Spieler.

Bots spielen **Umfragebrett, Filmplakate, Schätzduell und Mehrheit gewinnt** mit. In allen anderen Spielen setzen sie aus; die Playlist markiert diese Einträge mit „Bots setzen aus“. Bots bringen ihrem Team Punkte, landen aber in keiner Bestenliste.

## Den Raum abgeben

Unter „Spieler“ macht der Raum-Admin einen anderen Spieler zum Raum-Admin, zum Beispiel wenn er früher gehen muss.

## Gut zu wissen

- Ein Raum, in dem **24 Stunden** lang kein Spieler verbunden war, wird gelöscht.
- Nach einem **Neustart des Servers** ist ein laufender Abend angehalten; der Raum-Admin setzt ihn fort, die Restzeiten bleiben erhalten.
- Genauer beschrieben ist alles in [docs/entwicklung.md](https://github.com/marc2016/FriendsDuel/blob/main/docs/entwicklung.md#lokal-starten).
