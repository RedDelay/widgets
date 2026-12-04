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

## Steuer-App (OBS-Dock)
Mit `control.html` steuerst du das Gewinnspiel per Klick: Preis eintragen, Überschrift, Befehl und Dauer wählen, starten, verlängern, auslosen, neu ziehen und Teilnehmer entfernen. Du siehst live Timer und Teilnehmerliste.

Unter **Wer darf mitmachen?** wählst du „Alle“ oder nur Subs, VIPs und/oder Mods, trägst Namen ein, die ausgeschlossen sind (z. B. Bots), und kannst dich selbst zum Testen zulassen. Das gilt auch, wenn du es während eines laufenden Gewinnspiels änderst. Unter der Teilnehmerliste steht bei jeder Chat-Nachricht, ob sie gezählt wurde und falls nicht, warum.

1. `control.html` in denselben Ordner wie `giveaway.html` legen.
2. In OBS: **Docks → Benutzerdefinierte Browser-Docks**, Name `Gewinnspiel`, URL z. B. `file:///C:/Overlays/control.html`.
3. Das Dock frei in OBS andocken.

Die Steuerung spricht direkt mit dem Overlay in OBS (kein Streamer.bot nötig). Sie funktioniert deshalb nur als OBS-Dock, nicht in einem normalen Browserfenster.

## Auslosung
Die Teilnehmer laufen als Namenskarten über eine Walze, die immer langsamer wird und unter der Markierung auf dem Gewinner stehen bleibt, mit Ticken, Fanfare und Konfetti. Der Gewinner steht vorher per `crypto.getRandomValues` fest; die Walze zeigt ihn nur an.

## Befehle im Chat
Zuschauer schreiben `!join` (oder den Befehl, den du im Dock einstellst). Jeder zählt nur einmal.

Starten, Auslosen und Abbrechen geht **nur über das OBS-Dock oder dein Stream Deck**, nicht über den Chat. Wer die alten Chat-Befehle (`!gewinnspiel`, `!ziehen`, `!reroll`, `!gwstop` für Mods) trotzdem will, hängt `chatControl=1` an die Overlay-URL.

## Nur Follower (Streamer.bot-Aktion)
Twitch schickt im Chat nicht mit, ob jemand folgt. Wenn du unter „Wer darf mitmachen?“ **Follower** auswählst, fragt das Overlay deshalb Streamer.bot. Dafür brauchst du einmalig eine Aktion mit dem Namen **Gewinnspiel Follow-Check** (ohne Trigger) und der Sub-Action **Core → C# → Execute C# Code**:
```csharp
using System;
public class CPHInline
{
    public bool Execute()
    {
        CPH.TryGetArg("gwUserId", out string userId);
        bool following = false;
        try
        {
            var info = CPH.TwitchGetExtendedUserInfoById(userId);
            following = info != null && info.IsFollowing;
        }
        catch (Exception) { }
        CPH.WebsocketBroadcastJson("{\"giveawayFollow\":true,\"userId\":\"" + userId + "\",\"following\":" + (following ? "true" : "false") + "}");
        return true;
    }
}
```
Subs, VIPs und Mods werden direkt erkannt, nur bei allen anderen wird der Follow geprüft. Die Prüfung gibt es nur für Twitch.

## Stream Deck (über Streamer.bot)
Für jede Taste legst du in Streamer.bot eine Aktion an, mit der Sub-Action **Core → C# → Execute C# Code**:
```csharp
using System;
public class CPHInline
{
    public bool Execute()
    {
        CPH.WebsocketBroadcastJson("{\"giveaway\":\"start\"}");
        return true;
    }
}
```
Statt `start` geht auch `draw` (auslosen), `reroll` (neu ziehen), `extend` (+1 Minute), `hide` (ausblenden) und `cancel` (abbrechen). Beim Start per Stream Deck gelten Preis, Befehl, Dauer und „Wer darf mitmachen?“ so, wie sie zuletzt im Dock eingestellt waren; eine eigene Dauer geht mit `{\"giveaway\":\"start\",\"minutes\":10}`.

Im Stream Deck legst du dann mit dem **Streamer.bot-Plugin** eine Taste „Run Action“ an und wählst die Aktion aus.

## Alle Einstellungen (URL-Parameter)

| Parameter | Standard | Bedeutung |
|---|---|---|
| `duration` | `300` | Dauer in Sekunden |
| `join` | `!join` | Befehl zum Mitmachen |
| `chatControl` | `0` | `1` = Mods dürfen per Chat-Befehl steuern |
| `start` / `draw` / `reroll` / `cancel` | `!gewinnspiel` / `!ziehen` / `!reroll` / `!gwstop` | Chat-Steuerbefehle (nur mit `chatControl=1`) |
| `title` | `Gewinnspiel` | Überschrift |
| `prize` | leer | Standard-Preis, der angezeigt wird |
| `chatAction` | leer | Name der Streamer.bot-Aktion für Chat-Ansagen |
| `winnerTime` | `30` | Sekunden, die der Gewinner angezeigt wird (`0` = bleibt stehen) |
| `drawTime` | `7` | Dauer der Auslosungs-Animation in Sekunden |
| `sound` | `1` | `0` = ohne Ticken und Fanfare |
| `volume` | `0.35` | Lautstärke der Sounds (0 bis 1) |
| `exclude` | leer | Ausgeschlossene Namen, kommagetrennt (z. B. `nightbot,streamelements`) |
| `allowBroadcaster` | `0` | `1` = Streamer darf selbst teilnehmen |
| `vipControl` | `0` | `1` = VIPs dürfen auch steuern |
| `accent` / `accent2` | `#e50914` / `#ffffff` | Farben (als `%23ff0000` in der URL) |
| `host` / `port` / `endpoint` / `password` | `127.0.0.1` / `8080` / `/` / leer | Streamer.bot-Verbindung |
| `demo` | `0` | `1` = Testlauf mit Fake-Teilnehmern, `2` = Fake-Teilnehmer erst nach Start über die Steuer-App |

## Gut zu wissen
- Die Auslosung nutzt `crypto.getRandomValues` und ist damit fair und nicht vorhersagbar.
- Lädt OBS die Quelle neu, bleiben Teilnehmer und Restzeit erhalten.
- Unten links erscheint „Streamer.bot nicht verbunden“, solange keine Verbindung besteht. Das Overlay verbindet sich automatisch neu.
