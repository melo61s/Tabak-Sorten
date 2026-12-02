# News-Kanal – Bauplan (Design)

Stand: 2026-12-02 · Status: Entwurf, wartet auf Freigabe

## Wozu

Ein privater News-Kanal. Der Betreiber (Admin) postet News mit Titel, Bild und
Beschreibung. Nur Leute, denen er den Link schickt, können sie lesen. Niemand
Außenstehendes – auch nicht der Hosting-Anbieter, Google oder Behörden – soll
die Inhalte lesen können. Rückfragen laufen privat über WhatsApp, nicht über die App.

Komplett neues Projekt, hat nichts mit der Tabak-Seite in diesem Repo zu tun.
Liegt vorerst im Ordner `news-kanal/` (kann später in ein eigenes Repo ziehen).

## Ziele

- Professionell aussehende, übersichtliche News-Seite: Datum, Titel, Bild, Beschreibung,
  schöne Akzentfarbe, hell und dunkel.
- Web-App: öffnet sich per Link, lässt sich auf den Startbildschirm legen (iPhone + Android).
- Admin postet ganz einfach vom Handy: Titel, Text, Bild hochladen, fertig.
- **Ein Link für alle**, aber **begrenzte Plätze** (Start: **120**). Wer den Link zuerst
  öffnet und einen Namen eingibt, belegt einen Platz. Ist alles voll, kommt niemand mehr
  rein, bis der Admin die Zahl erhöht. **Keine Bestätigung** durch den Admin nötig.
- Admin sieht die Liste aller Plätze (Name, Datum), kann Personen entfernen (Platz wird
  frei, Gerät bekommt sofort nichts mehr) und die Platzzahl ändern.
- Ende-zu-Ende-Verschlüsselung: Server speichert nur verschlüsselte Daten.
- Kostenlos betreibbar.

## Nicht-Ziele

- Kein Chat, keine Kommentare, keine Reaktionen (Rückmeldung → WhatsApp-Knopf).
- Keine App im App Store / Play Store.
- Keine Push-Benachrichtigungen in Version 1 (kann später kommen).

## Anti-Ziele (wäre ein Fehlschlag, selbst wenn es „funktioniert“)

- Server oder Hoster kann News im Klartext lesen.
- Jemand ohne Link oder nach Erreichen des Limits sieht News.
- Leser brauchen Konto, Passwort, E-Mail oder Telefonnummer.

## Ansätze (betrachtet)

1. **Eigene kleine Web-App mit kleinem Server (gewählt).** Server zählt Plätze und
   liefert nur verschlüsselte Daten an angemeldete Geräte. Läuft gratis auf eigenem
   Rechner/Raspberry Pi oder Oracle Free, für ~5 €/Monat bei Hetzner.
2. **Rein statische Seite ohne Server** (z. B. GitHub Pages). Gratis, aber Platz-Limit
   und Rauswerfen sind ohne Server nicht möglich → passt nicht.
3. **Signal-Gruppe.** Sehr sicher, aber keine eigene, professionelle News-Seite → verworfen
   zugunsten der Wünsche Aussehen + Übersicht.

## So funktioniert die Sicherheit

- Der Admin richtet den Kanal einmal ein. Dabei erzeugt **sein Browser** einen geheimen
  Kanal-Schlüssel (256 Bit). Der Einladungslink sieht so aus:
  `https://deine-adresse/#k=<schlüssel>`. Der Teil nach `#` wird vom Browser **nie an
  den Server geschickt** – der Server kennt den Schlüssel nicht.
- News und Bilder werden **im Browser des Admins** mit AES-256-GCM verschlüsselt und
  erst dann hochgeladen. Leser entschlüsseln im eigenen Browser.
- Beitritt: Das Gerät beweist, dass es den Link kennt (ein aus dem Schlüssel abgeleiteter
  Beitrittscode, aus dem man den Schlüssel nicht zurückrechnen kann), gibt einen Namen ein
  und bekommt – wenn ein Platz frei ist – ein zufälliges Geräte-Token. Ohne gültiges Token
  liefert der Server nichts aus, auch keine verschlüsselten Daten.
- Rauswerfen: Token wird ungültig, Platz wird frei.
- Admin-Bereich: geschützt durch Admin-Passwort (auf dem Server nur als scrypt-Hash).
- Notfall „Link wurde weitergeleitet“: Knopf **„Neuen Schlüssel erzeugen“** – alle Plätze
  werden geleert, neuer Link muss an alle verschickt werden.

### Ehrliche Grenzen

- Wer im Kanal ist, kann Screenshots machen – dagegen hilft keine Technik.
- Der Server sieht: Gerätenamen, Zeitpunkte, Anzahl/Größe der Beiträge – nicht den Inhalt.
- Bei jeder Web-App muss man dem Server vertrauen, der den App-Code ausliefert. Deshalb:
  eigener Server statt fremder Plattform, kleiner, nachprüfbarer Code ohne fremde Skripte.
- Ein entferntes Gerät kennt den Schlüssel noch; es bekommt nur keine neuen Daten mehr.
  Volle Sicherheit danach → „Neuen Schlüssel erzeugen“.

## Aussehen

- Kopfzeile mit Kanalname und Logo, darunter die News, neueste oben.
- Jede News als Karte: großes Bild (16:9), Datum, fetter Titel, Beschreibung
  (lange Texte mit „Weiterlesen“). Bild antippen → groß.
- Unten fester Knopf „Fragen? Schreib mir auf WhatsApp“.
- Akzentfarbe Gold/Bernstein, sonst ruhige Grau-/Dunkeltöne; hell- und dunkel-Modus
  folgt der Handy-Einstellung. Schriftgröße mindestens 16 px.

## Technik (Entscheidungen des Builders)

- Server: Node.js 22, ohne Framework, SQLite (`node:sqlite`) für Plätze/Beiträge,
  verschlüsselte Bilder als Dateien. Wenig Abhängigkeiten = wenig Angriffsfläche.
- Oberfläche: reines HTML/CSS/JavaScript, Web Crypto API, keine externen Skripte/CDNs,
  strenge Content-Security-Policy.
- Bilder werden vor dem Verschlüsseln im Browser verkleinert (max. ~1600 px, JPEG).
- iPhone: Safari und Startbildschirm-App haben getrennten Speicher. Die Seite zeigt auf
  dem iPhone zuerst „Zum Home-Bildschirm hinzufügen“ und belegt den Platz erst dort
  (Knopf „Trotzdem im Browser lesen“ als Ausweg). Muss auf echtem iPhone getestet werden.
- Läuft in einem Docker-Container → einfacher Umzug zwischen Heim-PC, Oracle, Hetzner.
- Hosting wird entschieden, wenn die App fertig ist.

## Offen für den Builder

- Genaues Layout des Admin-Bereichs (einfach, handytauglich).
- Kanalname/Logo: Platzhalter, bis der Betreiber einen Namen nennt.
