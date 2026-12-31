# VCC · Vice City Connected

[**Spielerpaket für Windows x64**](https://github.com/RealLixon/TreLix-Releases/releases/download/v2.0.8/TreLix-Launcher-2.0.8-Spieler.zip) · [Alle Versionen](https://github.com/RealLixon/TreLix-Releases/releases)

**Launcher 2.0.8.0 · Multiplayer 0.8.0 · Spieler-Host 0.6.0 · Kamera4 0.3.0**

## Updates im Launcher

Der grüne Hinweis **Update** neben **Downloads** zeigt an, dass der Launcher eine neuere signierte Version gefunden hat. Bewege die Maus über **Downloads**, um die Versionsnummer zu sehen. Klicke auf **Downloads → Update installieren**, um die Installation zu bestätigen.

Im Hauptprofil kannst du unter **Downloads** die automatische Suche auf GitHub beim Start und alle 30 Minuten einschalten. Mit **Nach Updates suchen** prüfst du jederzeit selbst, ob es eine neue Version gibt. Die automatische Suche lädt nur den Update-Index.

## Deine Server

Unter **Server** lädt der Launcher die öffentliche FasterMP-Liste. Mit dem Stern speicherst du einen Favoriten im aktuellen Launcher-Profil. Zum Entfernen klickst du erneut auf den Stern. Bei vielen Favoriten blätterst du mit den Pfeilen durch die Karten.

Private Einträge sind zu Beginn angeheftet. Das Entfernen des Sterns lässt den gespeicherten Zugang intakt. Du findest ihn über **Mit Code** für FasterMP oder **VCC & Lobbys** für VCC MP. Auf breiten Bildschirmen zeigt der Launcher zwei Spalten. Mit **F11** maximierst du das Fenster.

## Nach einem Vodka-Update

Seit VCC 2.0.6 entfällt die Versionssperre bei Vodka Continued 1.1.5. Innerhalb von 1.x benötigt VCC mindestens 1.1.2, FasterMP mindestens 1.1.4. Der Systemcheck prüft weiterhin die Spielprofile und VISE für klassisches VCC MP. Die Startvorschau für FasterMP wird separat geprüft.

Beende GTA und Vodka. Öffne im Launcher **Downloads** und aktualisiere VCC. Wähle anschließend **Systemcheck → Erneut prüfen**. Wenn „System bereit“ erscheint, kannst du deine bisherigen Module behalten.

## FasterMP

Sichere zuerst deinen GTA-Spielstand. Auch Free Roam kann denselben Spielstand verwenden. Bei einer Neuinstallation die ZIP in einen eigenen Ordner entpacken und TreLixLauncher.exe öffnen. Bestehende Installationen über **Downloads** aktualisieren.

1. Installiere FasterMP in Vodka Continued unter **Multiplayer** und wähle den Vodka-Ordner im VCC-Systemcheck. Beende GTA vor dem Start über VCC.
2. Öffne **Server** und gib deinen Spielernamen ein. Suche einen öffentlichen Server oder gib unter **Mit Code** eine private FasterMP-Einladung ein.
3. **Server merken** speichert eine Einladung verschlüsselt für dein Windows-Konto. Mit **Vergessen** entfernst du sie wieder aus dem Launcher. Gib Codes nur privat weiter.
4. Wähle **Verbinden**. Falls der Beitritt ausbleibt, gib die Einladung im Spiel über **F8 → Direct Connect** ein.

Beim Abruf der Liste sieht FasterMP deine IP-Adresse. Beim Beitritt sieht sie auch der gewählte Betreiber. Server können eigene Spielskripte bereitstellen. Wähle nur vertrauenswürdige Server.

FasterMP wird separat installiert. Geprüft wurden die öffentliche Liste und die Startvorschau mit Vodka Continued 1.1.5. Der automatische Beitritt im Spiel ist noch experimentell. FasterMP und VCC MP verwenden getrennte Charaktere und Einladungen.

## Klassisches VCC MP

1. Sichere deinen Spielstand und beende GTA und Vodka. Öffne im bisherigen Launcher **Downloads** und bestätige das Update. Bei einer Neuinstallation die ZIP in einen eigenen Ordner entpacken und `TreLixLauncher.exe` starten.
2. Prüfe im **Systemcheck** MP 0.8.0 und Host 0.6.0. Fehlt ein Modul, wähle **Module verwalten → Installieren** und prüfe erneut. Persönliche Host-Installationen brauchen den eigenen passenden Begleiter.
3. Für die Ego-Perspektive unter **Mods** das Profil auswählen, **Ego-Kamera** einschalten und **Anwenden** bestätigen. Im freien Spiel mit **V** von Ansicht 1 über 2 und 3 zur Ego-Kamera wechseln. **Strg + F9** beendet die Ego-Ansicht.
4. Unter **Server → VCC & Lobbys → Server hinzufügen** den privaten VCC1-Code speichern. **Verbinden** startet das Spiel über Vodka oder nutzt das laufende Spiel. Den Code nur mit Mitspielern teilen. Der Server sieht bei der Statusabfrage deine IP-Adresse.

## Gemeinsames Freispiel

Mit **Einfg** das Multiplayer-Menü öffnen. Unter **Charakter** die Figur erstellen und auf dem Server speichern. Der Zugang zur Figur ist an dein Windows- und Launcher-Profil gebunden. Die Leitung kann den gemeinsamen Startpunkt festlegen.

**Testversion.** GTA kann automatisch speichern. Vor Missionen, manuellem Speichern oder Trennen die Originalfigur wieder aktivieren. Der Abgleich von NPCs, Fahrzeugen und Waffen ist begrenzt. Ein vollständiger Spieltest dieser Version mit zwei PCs steht aus.

## Voraussetzungen für VCC MP

Windows x64 mit .NET Framework 4.8, eigene Spielinstallation mit Profil 1.0.2.1, Vodka Continued 1.x ab 1.1.2, VISE 1.1.0 und für den Privatserver ein kompatibler MP-0.8.0-Server. Spiel, Vodka und VISE sind separat erforderlich. VCC ist ein unabhängiges Community-Projekt.

## SHA-256

| Datei | Prüfsumme |
| --- | --- |
| `TreLix-Launcher-2.0.8-Spieler.zip` | `1d74dff7ee81730515e1570df68f9440aa452249aea1c7188aab27c5125ba83a` |
| `TreLixLauncher-2.0.8.0.exe` | `d79311af57bcca4093405154d48414f55f6ac9a50e1bd0e19550f5ded93531b0` |
| `TreLix.update` | `0d1a3f8b484473e8a57f39615ab33e2c35c1e055a03f4a406743543c42f2fe7b` |

Für die Erstinstallation genügt die ZIP. Der Launcher prüft den signierten Update-Index und die Prüfsumme der EXE. Die EXE hat keine Windows-Code-Signatur.
