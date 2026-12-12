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
zufällige Zeichenfolge eintragen und dieselbe einmal in der Fotobuch-App am PC angeben
(kommt mit einer späteren Version).
