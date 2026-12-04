# Gewinnspiel-Overlay für Streamer.bot + OBS

Zuschauer schreiben `!join` in den Chat, ein Timer läuft 5 Minuten herunter, danach wird per Zufall ein Gewinner ausgelost (mit Animation und Konfetti). Funktioniert mit Twitch, YouTube und Kick, solange die Plattform in Streamer.bot verbunden ist.

## Einrichtung (ca. 5 Minuten)

### 1. Streamer.bot: WebSocket-Server einschalten
1. In Streamer.bot: **Servers/Clients → WebSocket Server**.
2. Haken bei **Auto Start**, dann **Start Server**.
3. Standard ist `127.0.0.1`, Port `8080`, Endpoint `/`. Wenn du das so lässt, musst du im Overlay nichts einstellen.

### 2. OBS: Browserquelle anlegen
1. `giveaway.html` irgendwo auf deinem PC speichern.
2. In OBS: **Quelle hinzufügen → Browser**.
3. Haken bei **Lokale Datei** und `giveaway.html` auswählen.
4. Breite `1920`, Höhe `1080`. Das Overlay ist transparent und nur sichtbar, solange ein Gewinnspiel läuft.

Willst du Einstellungen ändern (siehe unten), nimm statt „Lokale Datei“ eine URL wie
`file:///C:/Overlays/giveaway.html?duration=300&title=Gewinnspiel`

### 3. (Optional) Ansagen im Chat
Das Overlay kann Nachrichten in den Chat schreiben lassen (Start, „noch 1 Minute“, Gewinner):
1. In Streamer.bot eine neue Aktion anlegen, z. B. **Gewinnspiel Chat**.
2. Sub-Action hinzufügen: **Twitch → Chat → Send Message to Channel**, Text: `%message%`
   (für YouTube/Kick entsprechend deren „Send Message“).
3. In der Overlay-URL `chatAction=Gewinnspiel%20Chat` anhängen (`%20` = Leerzeichen).

## Befehle im Chat

| Befehl | Wer | Was passiert |
|---|---|---|
| `!join` | alle | Nimmt am laufenden Gewinnspiel teil (jeder nur einmal) |
| `!gewinnspiel` | Mods + Streamer | Startet ein Gewinnspiel (5 Minuten) |
| `!gewinnspiel 10 Steam-Key` | Mods + Streamer | Startet mit 10 Minuten und zeigt „Steam-Key“ als Preis |
| `!ziehen` | Mods + Streamer | Beendet die Teilnahme sofort und lost aus |
| `!reroll` | Mods + Streamer | Zieht einen neuen Gewinner (der alte ist raus) |
| `!gwstop` | Mods + Streamer | Bricht ab und blendet das Overlay aus |

Der Streamer selbst kann standardmäßig nicht gewinnen (`allowBroadcaster=1` ändert das).

## Steuerung per Stream Deck / Streamer.bot-Aktion (optional)
Eine Aktion mit der Sub-Action **Core → C# → Execute C# Code**:
```csharp
CPH.WebsocketBroadcastJson("{\"giveaway\":\"start\",\"minutes\":5}");
return true;
```
Statt `start` gehen auch `draw`, `reroll` und `cancel`.

## Alle Einstellungen (URL-Parameter)

| Parameter | Standard | Bedeutung |
|---|---|---|
| `duration` | `300` | Dauer in Sekunden |
| `join` | `!join` | Befehl zum Mitmachen |
| `start` / `draw` / `reroll` / `cancel` | `!gewinnspiel` / `!ziehen` / `!reroll` / `!gwstop` | Steuerbefehle |
| `title` | `Gewinnspiel` | Überschrift |
| `prize` | leer | Standard-Preis, der angezeigt wird |
| `chatAction` | leer | Name der Streamer.bot-Aktion für Chat-Ansagen |
| `winnerTime` | `30` | Sekunden, die der Gewinner angezeigt wird (`0` = bleibt stehen) |
| `drawTime` | `5` | Dauer der Auslosungs-Animation in Sekunden |
| `exclude` | leer | Ausgeschlossene Namen, kommagetrennt (z. B. `nightbot,streamelements`) |
| `allowBroadcaster` | `0` | `1` = Streamer darf selbst teilnehmen |
| `vipControl` | `0` | `1` = VIPs dürfen auch steuern |
| `accent` / `accent2` | `#9146ff` / `#ffb300` | Farben (als `%23ff0000` in der URL) |
| `host` / `port` / `endpoint` / `password` | `127.0.0.1` / `8080` / `/` / leer | Streamer.bot-Verbindung |
| `demo` | `0` | `1` = Testlauf ohne Streamer.bot mit Fake-Teilnehmern |

## Gut zu wissen
- Die Auslosung nutzt `crypto.getRandomValues` und ist damit fair und nicht vorhersagbar.
- Lädt OBS die Quelle neu, bleiben Teilnehmer und Restzeit erhalten.
- Unten links erscheint „Streamer.bot nicht verbunden“, solange keine Verbindung besteht. Das Overlay verbindet sich automatisch neu.
