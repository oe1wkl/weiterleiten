# Weiterleiten

Kleine Web-App, mit der du Artikel vom iPhone (Feedly) mit einem Fingertipp weiterleitest:

- **Bluesky:** Text prüfen, Hashtags antippen, posten. Linkvorschau mit Bild und klickbare Hashtags werden automatisch erzeugt.
- **Flipboard:** Öffnet das iOS-Teilen-Menü. Dort tippst du auf Flipboard und wählst das Magazin.

Seite: https://oe1wkl.github.io/weiterleiten/

Bluesky-Handle, App-Passwort und Hashtags bleiben nur im Browser des iPhones (localStorage).
Safari und ein Home-Bildschirm-Icon speichern getrennt.

## Kurzbefehl „Weiterleiten“ (iOS 27, funktioniert mit Feedly)

1. **Eingabe:** Nur *Links, URLs und Artikel* aus dem Share-Sheet zulassen, nicht alle Typen. Sonst kommt der Titel statt der URL an. Wenn es keine Eingabe gibt: Fortfahren.
2. **URL codieren:** Kurzbefehleingabe, als Typ URL.
3. **Text:** `https://oe1wkl.github.io/weiterleiten/?url=` + Variable „Codierter Text“.
4. **Öffnen:** Text bzw. URL öffnen.

In den Details muss „Im Share-Sheet anzeigen“ aktiviert sein.

Ohne Kurzbefehl: In Feedly den Link kopieren, die Seite öffnen und auf „Link aus Zwischenablage holen“ tippen.
