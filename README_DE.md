# AzoraHomes 1.1.0 (mit Lizenzsystem)



## Befehle für Spieler (Permission `homes.use`)

| Befehl | Wirkung |
|---|---|
| `/sethome` | Setzt ein Home in den nächsten freien Slot (an deiner Position) |
| `/delhome <Slot>` | Löscht das Home im angegebenen Slot |
| `/home` | Öffnet die Home-GUI (alle deine Slots) |
| `/home <Slot>` | Teleportiert direkt zum Home im Slot |

## Befehle für Admins (Permission `homes.admin`)

| Befehl | Wirkung |
|---|---|
| `/homesadmin <Spieler>` | Öffnet die Home-GUI eines anderen Spielers |
| `/homesadmin reload` | Lädt die Config neu und prüft die Lizenz neu |
| `/homesadmin license` | Zeigt den Lizenzstatus |
| `/homesadmin license check` | Prüft die Lizenz sofort neu |

## Zusätzliche Admin-Permissions

| Permission | Wirkung | Standard |
|---|---|---|
| `homes.use` | Homes benutzen | `true` |
| `homes.admin` | Zugriff auf `/homesadmin` | `op` |
| `homes.admin.teleport` | Darf sich zu Homes anderer teleportieren | `op` |
| `homes.admin.delete` | Darf Homes anderer löschen | `op` |
| `homes.bypass.delay` | Kein 3-Sekunden-Countdown vor dem Teleport | `op` |
| `homes.limit.<Zahl>` | Eigener Home-Slot-Limit (z. B. `homes.limit.5`) | – |

## Konfiguration (`config.yml`)

Wichtige Einstellungen:

- `server-name` – Name dieses Servers (muss exakt zum BungeeCord/Velocity-Servernamen passen, auf jedem Server anders)
- `database.type` – `sqlite` (lokal) oder `mariadb` (Netzwerk)
- `database.file` – Pfad zur SQLite-Datei (bei mehreren Servern auf einem Rechner: gleicher absoluter Pfad)
- `max-slots` – Anzahl der Slots in der GUI (1–9)
- `default-limit` – Standard-Slot-Limit pro Spieler (ohne Permission)
- `teleport-delay` – Countdown in Sekunden vor dem Teleport (Standard 3)



## In der  (config.yml)
In der in `config.yml`:
```yaml
license:
  key: "DEIN-LIZENZSCHLUESSEL"
```
Außerdem sind alle Lizenz-Meldungen (`license.messages.*`) und Ingame-Meldungen (`messages.license-*`) anpassbar.

## Ablauf
1. Start: Key aus der Config wird geprüft. Kein Key / ungültig -> Plugin wird deaktiviert, bevor DB oder Befehle geladen werden.
2. Server nicht erreichbar: Plugin läuft im Offline-Modus weiter (einstellbar), bis `OFFLINE_GRACE_MINUTES` überschritten sind.
3. Im Betrieb: alle `RECHECK_MINUTES` Minuten Neuprüfung (async, blockiert den Server nicht).
4. Der Lizenzschlüssel wird in Logs nur maskiert angezeigt (`ABCD****WXYZ`).
Ohne gültigen Key startet das Plugin nicht.

## Befehle (Permission `homes.admin`)
- `/homesadmin license` zeigt den Lizenzstatus
- `/homesadmin license check` prüft sofort neu
- `/homesadmin reload` lädt die Config neu und prüft die Lizenz neu





## Datenbank-Setup

- **SQLite**: Keine Einrichtung nötig. Die Datei `homes.db` wird automatisch im Plugin-Ordner erstellt.
- **MariaDB/MySQL**: Erstelle eine Datenbank und einen Benutzer, trage die Zugangsdaten in `config.yml` unter `database` ein.

Für mehrere Server auf **verschiedenen Rechnern** nutze MariaDB und trage auf jedem Server denselben Datenbanknamen, Benutzer und Passwort ein. Für mehrere Server auf **einem Rechner** reicht SQLite mit einem gemeinsamen absoluten Pfad.

## Sicherheit

- Der Lizenzschlüssel wird in Logs nur maskiert angezeigt (`ABCD****WXYZ`).
