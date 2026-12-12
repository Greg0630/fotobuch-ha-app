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
4. Speichern, App neu starten, in der App unten **Test-Mitteilung senden** antippen.

## Verbindung zum PC

`token` ist der geheime Schlüssel, mit dem die Fotobuch-App am PC Fotos hochlädt. Eine lange
zufällige Zeichenfolge eintragen (mind. 24 Zeichen, z. B. vom Passwort-Manager erzeugt),
speichern und die App neu starten.

In der Fotobuch-App am PC: Projekt öffnen → Schritt **3. Am Handy prüfen (Pi)** → Adresse
(`http://<HA-IP>:8766`) und dasselbe Token eintragen → **Speichern und testen** → **Auf den Pi
schicken**. Das Token steht danach nur auf dem PC (`%APPDATA%\fotobuch\pi.json`).

## Fehler

| Meldung am PC | Lösung |
|---|---|
| „Pi nicht erreichbar“ | App gestartet? PC im Heimnetz bzw. im VPN? Port `8766` in der Adresse? |
| „Token falsch“ | Token hier und am PC vergleichen (am PC „Zugang ändern“) |
| „am Pi ist kein Token eingestellt“ | `token` hier setzen, speichern, App neu starten |
| keine Mitteilung | `benachrichtigung` prüfen, **Test-Mitteilung senden** – der Grund steht in der App |
