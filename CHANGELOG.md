# Moodie Foodie – Patchnotes

Die neuesten Änderungen stehen oben. Die kurzen Links öffnen den jeweiligen Commit mit allen Codeänderungen. Die Datumsangaben beziehen sich auf den Stand in GitHub.

## 1.12 · Kreatin, Speicherampel und App-Start

02.01.2027 · [d31dc28](https://github.com/VincentLoehr/mahlzeit/commit/d31dc28a6d24ae7beaa3c9597d7550badfc2ed53)

- Im Tracker direkt unter dem Datum „Kreatin genommen“ abhaken oder zurücknehmen. Das Häkchen gilt pro Tag und Profil, auch rückwirkend.
- Der kleine Punkt neben „Tracker“ ist grün, sobald die Cloud den Stand bestätigt hat. Orange zeigt eine laufende Prüfung, ausstehende Änderungen oder eine unterbrochene Verbindung an. Auf die Statuszeile im Tracker tippen, um den Abgleich erneut zu starten.
- Bei bestehender Sitzung startet die App mit einer Ladeansicht. Zugangsprüfung und Datenabruf laufen parallel. Die App zeigt persönliche Daten erst nach erfolgreicher Prüfung an.

## 1.11 · Zuverlässigeres Speichern im Tracker

01.01.2027 · [967020b](https://github.com/VincentLoehr/mahlzeit/commit/967020b14701f27cd07e0c8106ee2a3437ed8238)

- Im Tracker siehst du, ob die App deine Änderungen auf dem Gerät gesichert hat oder die Cloud sie bereits bestätigt hat. Tippe auf die Anzeige, um die Synchronisierung erneut anzustoßen.
- Ausstehende Änderungen werden bei verfügbarem Browserspeicher lokal für dein Konto gesichert. Nach einem Verbindungsfehler versucht die App es automatisch erneut, auch nach erneutem Anmelden auf demselben Gerät im selben Browser.
- Beim Speichern werden Fotos getrennt von den Mahlzeiten übertragen. Bereits eingebettete Bilder werden beim nächsten Speichern mit den privaten Dateien abgeglichen.
- Die App sendet Änderungen nacheinander und prüft vor dem Überschreiben den Versionsstand. Gleichzeitig hinzugefügte Portionen lassen sich dank eigener Kennungen zusammenführen.
- Die Sicherung gilt für neue Änderungen ab dieser Version. Sie kann frühere fehlgeschlagene Übertragungen nicht nachträglich wiederherstellen.

## 1.10.1 · Lesbare Mahlzeiten im Verlauf

30.12.2026 · [6adc93f](https://github.com/VincentLoehr/mahlzeit/commit/6adc93f2002b4d6b6d8fc10ffa2deda6147a7386)

- Gericht und Nährwerte nutzen die volle Breite der Karte. „Bearbeiten“ und „Weitere Portion“ stehen darunter. So bleiben Namen auf dem Handy lesbar und die Zahlen stehen zusammen mit ihren Einheiten.

## 1.10 · Vier aufklappbare Mahlzeiten

29.12.2026 · [a50c74a](https://github.com/VincentLoehr/mahlzeit/commit/a50c74a7022a30bff757b152df2cc20231ced7a0)

- Frühstück, Mittagessen, Abendessen und Snack zeigen ihre Kalorien und die Zahl der Einträge schon eingeklappt. Geplante Mahlzeiten zählen erst nach dem Abhaken zur Bilanz.
- Tippe auf die Überschrift zum Aufklappen oder direkt auf **+** zum Hinzufügen. Der gewählte Abschnitt öffnet sich nach dem Speichern. Das funktioniert auch an früheren Tagen.
- Bei der Auswahl aus der Bibliothek kannst du vor dem Tracken die Portion bestätigen. Scans und übernommene Mahlzeiten landen direkt im gewählten Abschnitt.
- Pre-Workout, Post-Workout und Sonstiges stehen unter Snack und behalten ihre Bezeichnung. Kalorienverbrauch und Tagesfeedback stehen unter den vier Abschnitten.

## 1.9 · Weitere Portionen am selben Tag

29.12.2026 · [fb73ab5](https://github.com/VincentLoehr/mahlzeit/commit/fb73ab5f42239310db84d97fb3ade3e887044382)

- Tippe bei einer gegessenen Mahlzeit auf **＋ Weitere Portion**. Gib das neue Gewicht ein oder übernimm die bisherige Menge. Bei Rührei und Spiegelei genügt die Stückzahl.
- Die Vorschau zeigt die zusätzlichen Kalorien und Makros. Die neue Portion verwendet dieselbe Charge. Manuelle Nährwertkorrekturen bleiben bei der ursprünglichen Portion.
- Mehrere Portionen desselben Gerichts sind pro Tag nummeriert und einzeln bearbeitbar. Auch im Tagesverlauf kannst du eine Portion nachtragen.
- Der Vorrat der aktuellen Kochcharge berücksichtigt die tatsächlich eingetragene Menge.

## 1.8.2 · Portionsgewicht und Gefäß

29.12.2026 · [8ef59c9](https://github.com/VincentLoehr/mahlzeit/commit/8ef59c9f9304f906000f4f9922553b53e20809cd)

- Beim Anlegen einer Charge schlägt die App das Rezeptgewicht oder die Zutatensumme ohne Gefäß vor. Erst mit der Auswahl eines Gefäßes wird dessen Gewicht abgezogen.
- Die Vorschau zeigt die Kalorien pro Portion. Portionen über dem Nettogewicht werden beim Speichern der Charge abgefangen.
- Manuelle Rezeptgewichte bleiben beim Synchronisieren erhalten. Neue Chargen verwenden ungerundete Nährwerte für die Portionsberechnung.

## 1.8.1 · Anmeldung startet wieder

29.12.2026 · [8ebccd0](https://github.com/VincentLoehr/mahlzeit/commit/8ebccd01dc8d5445ee42511aa8dae9bbb63f4096)

- Die Anmeldung blieb bei „Verbindung wird geprüft …“ hängen. Die korrigierte Prüfsumme erlaubt dem Browser, das Startskript wieder auszuführen. Ein Zurücksetzen des Passworts ist dafür nicht nötig.

## 1.8 · Nachtrag zum Gesamtgewicht

29.12.2026 · [edf5dd9](https://github.com/VincentLoehr/mahlzeit/commit/edf5dd97f2bafd75f38af8b54aef87052037c7df)

- Im Rezept schlägt die App die Summe der Zutaten als Gesamtgewicht vor. Du kannst das tatsächliche Gewicht eingeben und für die Portionsberechnung verwenden.

## 1.8 · Produktbibliothek und Eier nach Stückzahl

29.12.2026 · [1e73d05](https://github.com/VincentLoehr/mahlzeit/commit/1e73d05af15de0500ac0627bba95f147e48a3b48)

- Unter **Bibliothek → Produkte** findest du Basiszutaten, eigene Produkte und Scans. Suche nach Name, Marke oder Barcode und filtere nach Produktart, Händler und maximalem Packungspreis.
- Für ein Produkt kannst du Preise mehrerer Händler speichern und die Liste nach Preis sortieren. Beim Scannen schlägt die App passende Produktarten und, falls erkennbar, einen Händler vor. Preise trägst du selbst ein.
- Produkte lassen sich direkt aus der Übersicht für heute tracken.
- Bei Rührei und Spiegelei genügt die Anzahl der Eier für jedes Profil. Die App rechnet mit 50 g pro Ei ohne Schale. Bratfett wird separat erfasst.

## 1.7 · Portionen für beide Profile

29.12.2026 · [ba05a39](https://github.com/VincentLoehr/mahlzeit/commit/ba05a3989b434068e7ac1eb293ab5c011b94f636)

- Auch bei selbst erstellten Mahlzeiten kannst du die eigene Portion nachträglich ändern.
- Mit **Rest übernehmen** oder einer Grammangabe lässt sich die zweite Portion direkt im anderen Profil eintragen. Eine Korrektur aktualisiert den verknüpften Eintrag.
- Gegessene Mahlzeiten sind farbig hervorgehoben und mit einem Häkchen markiert.

## 1.6 · Mahlzeiten erneut tracken

27.12.2026 · [abecc73](https://github.com/VincentLoehr/mahlzeit/commit/abecc737d70c3fdcc46e542ba734949e14a24f0a)

- **Heute hinzufügen** kopiert eine frühere Mahlzeit mit Portion, Charge und angepassten Nährwerten in den heutigen Tag.
- **Vergangene Mahlzeiten** zeigt den durchsuchbaren Verlauf nach Tagen. Der ursprüngliche Eintrag bleibt erhalten.

## 1.5 · Nachtrag zu Verlauf und Chargen

23.12.2026 · [898b97e](https://github.com/VincentLoehr/mahlzeit/commit/898b97edb9180c0f471b9c15c56b2e11f9abfac9)

- Erfasste Mahlzeiten und Kalorienverbrauch früherer Tage lassen sich korrigieren.
- Nährwerte pro 100 g einer Kochcharge lassen sich kopieren und über WhatsApp teilen.

## 1.5 · Tagesverlauf

22.12.2026 · [753bbe8](https://github.com/VincentLoehr/mahlzeit/commit/753bbe8819e4c3521688b6974592dd8360123477)

- Mit Pfeilen oder der Datumsauswahl wechselst du zwischen Tagesbilanzen. **Heute** führt direkt zurück.

## 1.4 · Anmeldung und Fotos

22.12.2026 · [845a8e1](https://github.com/VincentLoehr/mahlzeit/commit/845a8e1b46c8e71cd3b9dcefae5cef73a2e68c89)

- Persönliche Anmeldung, Sitzungsprüfung und geschützter Zugriff auf Fotos.

## 1.3 · Kochchargen

22.12.2026 · [8ff6886](https://github.com/VincentLoehr/mahlzeit/commit/8ff688657b85cb7723a7ffa63dbe1cd4cbb1d2f9)

- Das Chargendatum ist sichtbar. Bereits gegessene Portionen behalten ihre Nährwerte, wenn du das Gericht erneut kochst.

## 1.2 · Kategorien und Barcodes

21.12.2026 · [573745c](https://github.com/VincentLoehr/mahlzeit/commit/573745c8c69c0f111714b1e73d3a80ba6cc41718)

- Die Bibliothek unterscheidet Gerichte, Zutaten, Beilagen, Snacks, Getränke und Fast Food.
- Bekannte Barcodes rufen gespeicherte Produkte auf. Makros lassen sich mit Dezimalkomma oder Punkt eingeben.

## Frühere Stände ohne Versionsnummer

- 09.11.2026 · [2c59253](https://github.com/VincentLoehr/mahlzeit/commit/2c59253fe25039d08f6bef8354ba805ae536aaf6) · Wochenwechsel, Rezeptimport und Anpassung einzelner Portionen.
- 06.11.2026 · [d15529f](https://github.com/VincentLoehr/mahlzeit/commit/d15529f28cb9a82cf50fc50b85ca3465a00306ae) [7617c5f](https://github.com/VincentLoehr/mahlzeit/commit/7617c5f9f74aa188f64725e13934e4c26f190e3f) · Makroziele, Wochenplanung, Einkaufsliste und Ansicht für große Bildschirme.
- 03.11.2026 · [7132313](https://github.com/VincentLoehr/mahlzeit/commit/71323135e1bf2ebbe145bfefb341f4b490ee05ef) [92eb24d](https://github.com/VincentLoehr/mahlzeit/commit/92eb24d09f97b01a784a55ac7febf6e96e22362b) · Umbenennung in Moodie Foodie und Eingabe des Kalorienverbrauchs.
- 03.11.2026 · [672152c](https://github.com/VincentLoehr/mahlzeit/commit/672152cc4d11210e0397fd42413ffd8b24a80ab7) [207f2dc](https://github.com/VincentLoehr/mahlzeit/commit/207f2dcbab210a2eb9020e665aed1f9bae2b4169) [5d67820](https://github.com/VincentLoehr/mahlzeit/commit/5d6782079eaeada8b88ce9584134f6b62a2ea5b6) · Erste Stände des Essensplaners, Barcode-Scanner für Safari, Kochportionen und Profilfarben.
