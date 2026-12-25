# Fotos prüfen

Prüf-App der Fotobuch-App: Der PC bereitet die Fotos vor (optimiert, schiefe begradigt) und
schickt sie hierher. Am Handy siehst du jedes Foto groß, vergleichst es mit dem Original und
entscheidest. Der PC holt die Entscheidungen später ab und exportiert.

Die Fotos bleiben im Heimnetz. Von unterwegs erreichst du die App über das WireGuard der
Fritz!Box.

## Einrichtung

1. Unter **Konfiguration** ein `passwort` setzen, speichern und die App starten.
2. `http://<HA-IP>:8766` am Handy öffnen, mit dem Passwort anmelden. Das Handy bleibt
   angemeldet. Tipp: im Browser „Zum Startbildschirm hinzufügen“.

## Mitteilung bei neuen Fotos

1. In Home Assistant unter **Entwicklerwerkzeuge → Aktionen** nach `notify.mobile_app_`
   suchen und den Namen deines Handys notieren, z. B. `notify.mobile_app_pixel_8`.
2. Hier unter **Konfiguration** bei `benachrichtigung` eintragen (mit oder ohne `notify.`).
3. Bei `adresse` die Adresse der App eintragen, z. B. `http://192.168.178.99:8766` –
   ein Tipp auf die Mitteilung öffnet sie dann.
4. Speichern, App neu starten. Die erste Mitteilung kommt, sobald der PC Fotos schickt.

## Verbindung zum PC

In der Fotobuch-App am PC: Projekt öffnen → bei „Fotos prüfen“ unten **Einrichten** (später
**Zugang ändern**). Der PC sucht diese App im Heimnetz → **Mit Pi verbinden**. Am PC steht ein
4-stelliger Code. Am Handy hier die Projektliste öffnen: Die Frage **„PC verbinden?“** zeigt
denselben Code → **Verbinden** (gilt 2 Minuten). Fertig – der PC schickt die Fotos.

Dabei entsteht ein eigener Schlüssel für diesen PC. Er steht nur auf dem PC
(`%APPDATA%\fotobuch\pi.json`); die App merkt sich nur eine Prüfsumme davon.

**Von Hand** (falls der PC die App nicht findet): `token` hier auf eine lange zufällige Zeichenfolge
setzen (mind. 24 Zeichen, z. B. vom Passwort-Manager), speichern, App neu starten. Am PC **Von Hand
einrichten**: Adresse (`http://<HA-IP>:8766`) und dasselbe Token → **Speichern und testen**.
Sonst `token` leer lassen.

## Fehler

| Meldung am PC | Lösung |
|---|---|
| „Pi nicht erreichbar“ | App gestartet? PC im Heimnetz bzw. im VPN? Port `8766` in der Adresse? |
| „Kein Pi im Heimnetz gefunden“ | App gestartet? PC im selben Netz? Sonst **Von Hand einrichten** |
| „Token falsch“ / „PC nicht verbunden“ | am PC **Zugang ändern** → **Mit Pi verbinden** |
| keine Frage „PC verbinden?“ | Projektliste der App öffnen (nicht ein Projekt); die Frage gilt 2 Minuten |
| keine Mitteilung | `benachrichtigung` prüfen – der Grund steht im **Protokoll** der App |
