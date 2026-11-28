# Ben & Mia – Das Puppenhaus

Android-Puppenhaus-App für Kinder ab 4–5 Jahren mit Ben, Mia, Mama, Papa, Hund Bello und Kaninchen Flocke.

## Spielen

- **Zuhause:** Wohnzimmer, Kinderzimmer, Elternzimmer, Küche, Badezimmer, Spielzimmer, Garten und „Vor dem Haus“ – unten antippen zum Wechseln.
- **Auto fahren:** Vor dem Haus steht das Familienauto. Figuren aufs Auto ziehen = einsteigen (bis zu 6). Gefahren wird nur, wenn Mama oder Papa mit im Auto sitzt. Auto antippen und Ziel wählen: Schule, Arztpraxis, Restaurant oder Zuhause. Nach der Fahrt steigen alle aus.
  - Schule: Tafel (ABC, 1+1, Bild), Pausenglocke, Globus, Pulte, Lehrerpult, Buch
  - Arztpraxis: Wartestühle, Untersuchungsliege, Stethoskop (Herzschlag), Sehtest, Pflaster aus dem Medizinschrank
  - Restaurant: zwei Tische mit Stühlen, Klingel an der Theke bringt Pizza, Eis, Spaghetti oder Kuchen
- **Figuren ziehen:** Ben, Mia, Bello und Flocke mit dem Finger verschieben.
  - aufs Sofa, auf einen Hocker oder den Sitzsack → sitzen
  - ins Hochbett → schlafen, in die Badewanne → baden
  - aufs Schaukelpferd → wippen, auf die Schaukel → schaukeln
  - oben auf die Rutsche → rutscht von allein runter
  - in den Sandkasten → spielen
  - Bello ins Körbchen oder in die Hundehütte, Flocke aufs Kissen → schlafen
- **Zimmer wechseln:** Figur oder Spielzeug auf einen Zimmer-Knopf unten ziehen.
- **Kleiderschrank (Kinderzimmer):** Schrank antippen oder Ben/Mia auf den Schrank ziehen – je 5 Outfits.
  - Ben: Alltag, Fußball, Pirat, Feuerwehr, Schlafanzug
  - Mia: Alltag, Prinzessin, Sommer, Regen, Schlafanzug
- **Elternzimmer:** Mama und Papa schlafen im Doppelbett, Kinder und Tiere können sich dazusetzen. Der Wecker weckt die Eltern.
- **Kleiderschrank (Elternzimmer):** je 5 Outfits.
  - Papa: Alltag, Anzug, Koch, Sport, Schlafanzug
  - Mama: Alltag, Festkleid, Ärztin, Yoga, Nachthemd
- **Sprechen:** Die Figuren sagen laut, was in ihrer Sprechblase steht – jede mit eigener Stimmlage (Sprachausgabe des Handys). In den Einstellungen abschaltbar; ist der Ton aus, sprechen sie auch nicht.
- **Post:** Briefkasten vor dem Haus antippen, Brief auf Ben, Mia, Mama oder Papa ziehen – die Figur liest ihn vor, danach ist der Brief weg.
- **Kuscheln:** Ben oder Mia auf Mama oder Papa ziehen.
- **Füttern:** Kühlschrank oder Hängeschrank öffnen oder Toaster antippen, dann Essen (auch Kekse und Kakao) auf eine Figur ziehen.
- **Tag und Nacht:** wechselt automatisch (Standard alle 10 Minuten). Unter „Einstellungen“ auf dem Startbildschirm: Automatik an/aus und Dauer in 5-Minuten-Schritten (5–60 Minuten). Mit dem Sonne/Mond-Knopf oben jederzeit selbst umschalten.
- **Spielzeug geben:** Spielzeug auf eine Figur ziehen – sie reagiert (z. B. Knochen zu Bello, Seifenblasen zu Mia).
- **Spielzeug:** Ball, Teddy, Ente, Auto (fährt), Bauklötze A/B/C (zum Turm stapeln), Kreisel, Luftballon (platzt), Knochen (Bello holt ihn), Gießkanne (Blumen wachsen), Seifenblasen.
- **Zum Antippen:** Lampen, Fenster und Sonne (Tag/Nacht), Fernseher, Kuckucksuhr, Blume, Mobile, Spielkiste, Herd, Toaster, Waschbecken, Badewanne, Toilette, Xylophon, Trommel, Staffelei, Radio (alle tanzen!), Sandkasten.
- Alle paar Sekunden wackelt ein Gegenstand, damit Kinder neue Sachen entdecken.
- Der Spielstand wird automatisch gespeichert (alte Spielstände bleiben erhalten). „Neu anfangen“ auf dem Startbildschirm (zweimal tippen) setzt alles zurück.

## APK bauen (ohne Android Studio)

1. Dieses Projekt in ein GitHub-Repository hochladen.
2. Unter **Actions → APK bauen** läuft der Build automatisch (oder per „Run workflow“).
3. Nach ca. 3–5 Minuten unter dem Lauf das Artefakt **puppenhaus-apk** herunterladen, entpacken und `app-debug.apk` aufs Handy kopieren und installieren.

## Aufbau

- `app/src/main/assets/index.html` – das komplette Spiel (Grafik, Töne, Logik), funktioniert auch im Browser
- `app/src/main/java/.../MainActivity.java` – Vollbild-WebView, Querformat, keine Internetverbindung nötig
