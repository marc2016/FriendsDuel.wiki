# Selbst betreiben

FriendsDuel läuft auf jedem Rechner mit Docker und dem Compose-Plugin, auch auf einem Raspberry Pi. Diese Seite ist der Überblick. **Maßgeblich mit allen Einzelheiten ist [docs/betrieb.md](https://github.com/marc2016/FriendsDuel/blob/main/docs/betrieb.md).**

## In drei Schritten

1. Repository herunterladen und die Einstellungen anlegen: `cp .env.example .env`. In `.env` bei `FRIENDSDUEL_DB_PASSWORD` und `FRIENDSDUEL_SITE_ADMIN_SECRET` eigene, lange Geheimnisse eintragen.
2. Starten:
   ```
   docker compose pull
   docker compose up --detach --wait
   ```
3. <http://localhost:8000> öffnen, oder die Adresse des Rechners mit Port 8000. Alle Handys und Bildschirme nutzen diese eine Adresse.

Es laufen drei Container: `web` (Oberfläche, einzig von außen erreichbar), `server` (Spielregeln) und `db` (PostgreSQL). Die Abbilder baut GitHub für `amd64` und `arm64`.

## Die wichtigsten Handgriffe

| Was | Wie |
|---|---|
| Update | `docker compose pull`, dann `docker compose up --detach --wait`. Räume und Punkte bleiben, ein laufender Abend ist danach angehalten. |
| Läuft alles? | `docker compose ps` |
| Log des Servers | `docker compose logs -f server` |
| Sicherung | `docker compose exec -T db pg_dump --clean --if-exists -U friendsduel friendsduel > friendsduel.sql` |
| Wiederherstellen | Server anhalten, Sicherung mit `psql` einspielen, Server starten; die genauen Befehle stehen in [docs/betrieb.md](https://github.com/marc2016/FriendsDuel/blob/main/docs/betrieb.md#einstellungen-im-compose-betrieb) |

Eine Sicherung enthält auch einen im Admin-Bereich gespeicherten TMDB-Schlüssel im Klartext und gehört nicht in fremde Hände.

## Der Admin-Bereich

Unter `/admin` meldet sich der **Hauptadmin** mit dem Geheimnis aus `FRIENDSDUEL_SITE_ADMIN_SECRET` an. Dort:

- sieht er alle Räume und schließt sie bei Bedarf,
- sieht er alle Konten, setzt vergessene Passwörter zurück und löscht Konten,
- trägt er den **TMDB-Schlüssel** für „Filmplakate“ ein ([Anleitung](https://github.com/marc2016/FriendsDuel/blob/main/docs/betrieb.md#rundentyp-filmplakate)),
- schaltet er das **Musikquiz** ein ([Hinweise](https://github.com/marc2016/FriendsDuel/blob/main/docs/betrieb.md#rundentyp-musikquiz)) und die Testrunde aus oder ein.

In laufende Spiele greift er nicht ein und sieht keine verdeckten Inhalte.

## Im Internet erreichbar machen

FriendsDuel selbst bringt kein HTTPS mit. Wer es aus dem Internet erreichbar macht, setzt einen Reverse-Proxy mit Zertifikat vor den Container `web` (etwa Caddy, Traefik oder nginx), der auch die WebSocket-Verbindungen unter `/ws` weiterreicht. Eine fertige Anleitung dafür gibt es im Repository noch nicht.
