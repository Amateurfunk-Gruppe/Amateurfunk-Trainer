# Änderungsprotokoll — Amateurfunk-Trainer

Entwickler und Urheber: Dietmar Reh. Lizenz: [PolyForm Noncommercial 1.0.0](LICENSE).

Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), SemVer. Je Version: Hinzugefügt, Geändert, Behoben.
Die oberste Versionsnummer ist die des nächsten Baus: `version.js` liest sie von hier
und legt sie in `package.json` ab, `Build-DIREKT.bat` übernimmt sie in den Namen des Windows-ZIP.
Die Zeile „Stand N · Datum“ unter der obersten Version zählt jede Lieferung, auch ohne neue Versionsnummer;
Index.html trägt dieselbe Nummer (`TRAINER_STAND`), angezeigt als 2.0NN (Stand 37 = 2.037): in der App als „Version 2.037“
unten auf der Startseite und unter Mehr, am PC als „Stand 2.037“ neben der Versionsnummer; das Update-Fenster vergleicht sie.

---

## [1.306.0]

Stand 529 · 23.11.2026

Nächste App-Fassung für den Play Store (Produktion). Enthält alle Stände seit 1.305.0 (Stand 446 bis 483): u. a. „Bist du bereit?“ mit „X von 10 Prüfungen bestanden“ und Punkten je Teil, Verlauf mit richtig beantworteten Fragen, Vorlesen in Polar wie in Arktis, Vorlesen-Knopf in Hell lesbar, Gruppenraum-Knöpfe am PC lesbar, Auto-Weiter wartet auf Maja (mit Zeitlimit), Majas Nachaufnahmen Klasse N, bessere Kontraste in Polar, Reiter „Leistung“, kleinere Lücke über dem Fußtext, Funk-Effekt nach der Frage in der App, Maja liest jede Antwort mit der richtigen Aufnahme, kein leerer Kasten mehr in der Knopfzeile, Formelblatt-X in Polar ohne Viereck, Startbild auch im Stil Sachlich mit Maja im Weltraum, richtig/falsch in Polar deckend grün/rot, Lupe neben kleinen Fragebildern, Fragebild beim Vorlesen auch in der App groß mit Sekundenzähler.

## Stand 567 (27.11.2026)

### Behoben
- Bei den Display-Fragen (BE207-209, NE209, NF101-106, NG302) blieb das Bild bei manchen Nutzern leer (weisses Feld). Die SVG dieser Bilder lädt ohne Fehler, wird aber nicht gezeichnet, deshalb griff der Ausweich-Versuch mit der PNG nie. Jetzt wird für diese elf Fragen zuerst die PNG geladen.

## Stand 566 (25.11.2026)

### Neu
- "Hier ist ein Tipp für dich." mit Dietmars eigener Aufnahme (maja_hier_ist_ein_tipp.mp3). Bei den Tipps, die Dietmar selbst aufgenommen hat (QTH, YL/XYL, QRZ), spricht Maja zuerst diesen Anfang und dann seine Aufnahme des Tipps.

## Stand 565 (25.11.2026)

### Behoben
- Kam der QTH-Tipp nach einem Begrüßungssatz ("Maja meldet sich zum Dienst! | QTH ..."), wurde DN9REH vor dem Abgleich mit den Aufnahmen in "Delta November neun ..." umgeschrieben, und die Aufnahme wurde nicht gefunden (Computerstimme, oder gar nichts). Die Umformungen (Maja-Name, Rufzeichen buchstabieren) laufen jetzt je Teil und lassen aufgenommene Teile unverändert.

## Stand 564 (25.11.2026)

### Geändert
- QRZ-Tipp: neue Aufnahme von Dietmar (maja_tipp_qrz.mp3 ersetzt).

## Stand 563 (25.11.2026)

### Neu
- Maja-Frage "Weißt du, was mein QTH ist? Tipp mich an!" mit Dietmars eigener Aufnahme (maja_frage_qth.mp3).

## Stand 562 (25.11.2026)

### Behoben
- Der QTH-Tipp mit Rufzeichen kam nicht mehr (Stand 557 hatte ihn auf einen kurzen Anstoß gekürzt). Er ist wieder der volle Tipp und wird mit Dietmars Aufnahme gesprochen, dieselbe wie unter "Erklär mir was". Der erste Tipp nach dem Start ist wieder dieser.

## Stand 561 (25.11.2026)

### Neu
- Tipp zu QRZ? mit Dietmars eigener Aufnahme (maja_tipp_qrz.mp3).

## Stand 560 (25.11.2026)

### Neu
- Tipp zu YL/XYL mit Dietmars eigener Aufnahme (maja_tipp_yl_xyl.mp3). Gibt es einen Tipp als eigene Aufnahme ohne "Hier ist ein Tipp für dich.", spricht Maja diese, sonst die Fassung mit dem Anfang.

## Stand 559 (25.11.2026)

### Behoben
- Bei "Noch ein Tipp" (und beim Tipp nach der Runde) sprach für fünf Tipps (CQ, YL/XYL, QRZ, QRM/QRN, DX) eine fremde Computerstimme, weil der Satz ohne "Hier ist ein Tipp für dich." gesprochen wurde und nur die Fassung mit diesem Anfang als Maja-Aufnahme vorliegt. Jetzt sagt Maja immer "Hier ist ein Tipp für dich." davor; alle Tipps kommen aus den Aufnahmen.
- Funk-ABC-Wort beim Auftritt: Der Satz "Das Wort des Tages: ..." gab es für kein Wort als Aufnahme. Maja spricht jetzt die aufgenommene Frage zum Wort ("Weißt du, was ... ist? Tipp mich an!"). Der erste Tipp nach dem Start ist wieder der QTH-Tipp.

## Stand 558 (25.11.2026)

### Behoben
- Majas Begrüßung "Huhu!" und "Na, du?" gab es nicht als Aufnahme; eine fremde Computerstimme sprach sie kurz vor Majas Satz. Beide sind aus der Begrüßung genommen, es bleiben die drei aufgenommenen.

## Stand 557 (25.11.2026)

### Geändert
- Majas Tipp zu QTH war doppelt (eigener Text, andere Stimme). Er ist jetzt nur noch der Anstoß "Weißt du, was mein QTH ist? Tipp mich an!" (schon als Maja-Aufnahme im Paket); die Erklärung mit DN9REH kommt nur noch unter "Erklär mir was" aus Dietmars Aufnahme.

## Stand 556 (25.11.2026)

### Neu
- Funki/Maja "QTH" mit Dietmars eigener Aufnahme: Der Satz mit DN9REH, Ebelsbach, JN59IX und B37 kommt jetzt aus dem Maja-Paket (maja_qth_dn9reh.mp3) statt aus der Computerstimme.

## Stand 555 (25.11.2026)

### Geändert
- Erklärung der Diodenaufgaben EC509 bis EC512 ("Bei welcher Antwort ist die Diode leitend?"): Vorgehen in drei Schritten (Anode finden, Anode minus Kathode rechnen, leitend ab etwa +0,7 V) und jedes Bild einzeln durchgerechnet. Anlass: Rückmeldung eines Nutzers zu EC511.

## Stand 554 (25.11.2026)

### Neu
- Verlauf und Übungszeit sind je Klasse getrennt. Wer auf Klasse E wechselt, fängt dort bei 0 an: eigene Runden, eigene Probeprüfungen, eigene Übungszeit. Neue Verlaufseinträge tragen die Klasse; bisherige Einträge zählen zu Klasse N. Löschen (einzeln, Auswahl, alles) betrifft nur die gewählte Klasse. Die Übungszeit der anderen Klassen liegt nur auf dem Gerät, wie die XP.

## Stand 553 (25.11.2026)

### Neu
- App-Blatt "Neue Runde": Hat die Klasse mehrere Technikteile (zum Beispiel Direkteinstieg E), gibt es bei Prüfungsteile zusätzlich "Technik N" und "Technik E" (bei Aufstieg auch "Technik A"). Stand 550 hatte das nur in der klassischen Auswahlliste.

## Stand 552 (25.11.2026)

### Geändert
- Maja/Funki: Bei "Weißt du, was mein QTH ist?" (Anzeige, Sprachausgabe, Tipp und Quizfrage) steht jetzt das Rufzeichen DN9REH dabei: "Hier ist DN9REH, mein QTH ist Ebelsbach in JN59IX, B37".

## Stand 551 (25.11.2026)

### Geändert
- Punkte (XP) und Stufe sind jetzt je Prüfungsziel getrennt: Klasse N behält ihre bisherigen Punkte, jede andere Klasse (E, N → E, N → A, E → A) fängt bei 0 an und zählt für sich. Zurücksetzen löscht alle. Hinweis eines Nutzers.
- Fehler waren schon je Prüfungsziel getrennt (Stand 433). Bei Direkteinstieg E zählen die N-Fragen bewusst mit.

## Stand 550 (25.11.2026)

### Neu
- Teil-Auswahl beim Üben: Hat die gewählte Klasse mehr als einen Technikteil (z. B. N + E), gibt es zusätzlich "Technik N", "Technik E" (und "Technik A"). Der Eintrag "Technik (alle Teile)" bleibt. Hinweis eines Nutzers.

## Stand 549 (23.11.2026)

### Neu
- Lernpfad: Tippt man auf ein fertiges Kapitel, kommt eine Auswahl "Kapitel nochmal üben" oder "QSL-Karte ansehen". "Kapitel nochmal üben" startet eine Runde mit allen Fragen des Kapitels (auch den schon gelernten). Vorher öffnete sich nur das QSL-Album, und ein Teilnehmer fand keinen Weg, ein einzelnes Kapitel nochmal zu üben.

## Stand 548 (23.11.2026)

### Geändert
- "Bist du bereit?": Die Karte zählt jetzt weiter als bis 30. Nach 30 Prüfungen je Teil geht sie auf "Alle 40", danach auf "Alle 50 Prüfungen bestanden". Mehr als 50 gibt es nicht (gespeichert werden die letzten 60 je Teil).

## Stand 547 (23.11.2026)

### Geändert
- Ausdruck: Das Deckblatt (mit Hinweisen zu Bestehensgrenze und mündlicher Nachprüfung) entfällt, es gab es in der echten Prüfung nicht. Der Ausdruck beginnt mit dem Antwortbogen. Damit ist auch der Text zur mündlichen Nachprüfung aus dem Ausdruck raus.

## Stand 546 (23.11.2026)

### Geändert
- Antwortbogen und Schablone: Ankreuzfelder viereckig (8,5 x 8,5 mm), Raster zusammen 42,5 mm breit.

## Stand 545 (23.11.2026)

### Geändert
- Antwortbogen: Der unscharfe Platzhaltertext links reicht weiter nach unten, etwa bis zum Ende des Rasters.

## Stand 544 (23.11.2026)

### Geändert
- Antwortbogen und Schablone: Felder deutlich rechteckig (12 x 8,5 mm), Nr-Spalte 6 mm (Raster zusammen 54 mm). Mehr Abstand unter der Überschrift (8 mm).

## Stand 543 (23.11.2026)

### Geändert
- Antwortbogen und Schablone: Ankreuzfelder rechteckig (11 x 9 mm, Raster zusammen 5 cm breit). Der Text links reicht bis etwa 1 cm an das Raster. Die Unterstriche links bei Name, Vorname usw. sind weg.

## Stand 542 (23.11.2026)

### Geändert
- Antwortbogen: Links unter den Feldern ein unscharfer Textblock wie im Original (nur Platzhalter, nicht lesbar), damit das Blatt voll wirkt.

## Stand 541 (23.11.2026)

### Geändert
- Antwortbogen und Schablone: Raster füllt das Blatt bis fast unten (Zeilen 9 mm hoch, Zahlen größer), nicht mehr gedrückt. Rechts nur knapp 2 cm Rand.

## Stand 540 (23.11.2026)

### Geändert
- Fragenbogen (Ausdruck): Die Kennung (VD609 - Frage 3 [V]) über der Frage ist weg. Es steht nur die Nummer, fett und etwas größer (14 pt), wie im echten Fragenbogen.

## Stand 539 (23.11.2026)

### Geändert
- Antwortbogen und Schablone: Inhalt 55 mm tiefer auf dem Blatt, ausgewogener wie in der echten Prüfung.

## Stand 538 (23.11.2026)

### Geändert
- Antwortbogen und Schablone: Alle Rahmen und Trennlinien außenrum sind weg. Das Ankreuz-Raster steht frei auf dem Blatt, etwa 2 cm vom rechten Rand.

## Stand 537 (23.11.2026)

### Geändert
- Antwortbogen und Schablone: Die Spalte mit den Fragen-Kennungen (VD301 - Frage 1 [V]) ist wieder weg, wie auf dem echten Bogen. Es steht nur noch 1 bis 25 und A–D.

## Stand 536 (23.11.2026)

### Geändert
- Antwortbogen und Schablone: Raster weiter nach links, die Beschriftung (z. B. VD301 - Frage 1 [V]) steht jetzt mit im Rahmen der Tabelle.

## Stand 535 (23.11.2026)

### Geändert
- Antwortbogen und Schablone: Ankreuzfelder schmaler (6 x 5,5 mm, gerade Platz für ein X), Nummernspalte 7 mm; Raster zusammen 31 mm.

## Stand 534 (23.11.2026)

### Geändert
- Antwortbogen und Schablone: Das Ankreuz-Raster ist nur noch 5 cm breit (Spalte Nr mit 1, 2, 3 ... und A–D je 1 cm). Die Beschriftung "VC118 - Frage 1 [V]" steht ohne Rahmen links vom Raster.

## Stand 533 (23.11.2026)

### Geändert
- Trainer-Knopf (Doktorhut) und Majas Fehler-Ansage gibt es nur noch in der Prüfungssimulation (vom Trainer geführte Prüfung). Im Lernmodus ist der Knopf weg, Maja verhält sich dort wie vorher. Der Knopf "Verklickt" bleibt in beiden.

## Stand 532 (23.11.2026)

### Geändert
- Antwortbogen und Schablone: Ankreuzbereich A–D insgesamt 5 cm breit (je Feld 12,5 x 5,5 mm), wie im Original.

## Stand 531 (23.11.2026)

### Geändert
- Lösungsschablone: gleiches Raster wie der Antwortbogen (Zeilen und Felder 5,5 mm), richtige Antwort als X im Feld; lässt sich neben den Antwortbogen legen.

## Stand 530 (23.11.2026)

### Neu
- Antwortbogen: Hinweis zur Korrektur wie in der echten Prüfung (durchstreichen, neu ankreuzen, sonst Buchstabe links neben die Zeile; rechts frei für die BNetzA).

## Stand 529 (23.11.2026)

### Geändert
- Ausdruck der Probeprüfung: Keine Angaben zu farbigem Papier mehr auf Deckblatt und Antwortbogen (in der echten Prüfung gibt es kein farbiges Papier). Der farbige Kasten ist weiß.

## Stand 528 (23.11.2026)

### Geändert
- Antwortbogen: Die Ankreuzfelder A bis D sind nur noch etwa 5,5 mm groß, gerade so, dass ein X hineinpasst, wie im Original.

## Stand 527 (23.11.2026)

### Geändert
- Ausdruck der Probeprüfung, Antwortbogen: Jede Zeile trägt jetzt dieselbe Beschriftung wie im Fragenbogen (z. B. „VD204 - Frage 1 [V]“) statt nur der Nummer. Die Ankreuzfelder A bis D sind schmal wie im Original, die Beschriftungsspalte dafür breiter.

## Stand 526 (20.11.2026)

### Geändert
- „Verklickt“: Jede falsche Antwort beim Lernen wird automatisch im Lernstand als „verklickt“ vermerkt (Knopf orange). Ein Klick nimmt den Vermerk zurück, ein weiterer setzt ihn wieder. Im Prüfungssimulator wird nichts automatisch vermerkt.

## Stand 525 (20.11.2026)

### Geändert
- „Verklickt“: Ein zweiter Klick am selben Tag nimmt den Vermerk wieder zurück.

## Stand 524 (20.11.2026)

### Behoben
- Trainer-Knopf und „Verklickt“-Knopf wurden beim Einschalten nicht farbig (die Farbregeln des grünen Hakens überschrieben sie). Jetzt blau bzw. orange. Bei eingeschaltetem Trainer und falscher Antwort spricht Maja nur noch die Fehler-Ansage, nicht mehr zusätzlich „falsche Antwort“.

## Stand 523 (20.11.2026)

### Hinzugefügt
- Trainer-Knopf (Doktorhut mit Quaste) links neben dem grünen Haken, beim Lernen und im Prüfungssimulator. Ein Klick schaltet ein oder aus (blau = an). Ist er an und die Antwort falsch, hört Maja sofort auf und spricht „Das ist ein Fehler! Nimm dir einen Moment und lies die Frage und die Antworten einmal neu durch.“ (Aufnahme `sounds/maja-fehler.mp3`). Im Simulator bleiben Kacheln und Haken dabei neutral.
- Knopf „Verklickt“ (Hand): Nach einer falschen Antwort (im Prüfungssimulator nach jeder beantworteten Frage) vermerkt er die Frage mit Datum im Lernstand. Der Eintrag bleibt stehen, auch wenn später etwas zurückgenommen wird, und geht in den Lernstand-Export.

### Geändert
- Prüfungssimulator: Der grüne „Gelernt“-Haken ist dort weg, weil seine Farbe einen Fehler verriet. Beim Lernen bleibt er.

## Stand 522 (19.11.2026)

### Geändert
- Prüfungssimulator, Ziehung der Fragen: Der Trainer merkt sich jetzt zusätzlich, wie oft und wann eine Frage gezogen wurde (im Lernstand, neben dem Zähler „richtig beantwortet“). Gezogen wird zuerst, was am seltensten dran war, bei gleicher Zahl das, was am längsten nicht mehr dran war. Fragen aus dem letzten Bogen kommen damit zuletzt, alles durchmischt sich gleichmäßig. Falsch beantwortete Fragen stehen wie bisher wieder vorn. Die Verteilung nach Lernzielen bleibt. Test mit Pool 172 bis 204: 16 Bögen nacheinander ohne eine einzige Frage aus dem Bogen davor, jede Frage 1 bis 4 Mal.
- Lernstand: Der Eintrag je Frage hat jetzt vier Werte (richtig, Zeit, gezogen, zuletzt gezogen). Ältere Lernstand-Dateien mit zwei Werten bleiben gültig, beim Zusammenführen gilt je Wert der größere.

## Stand 521 (19.11.2026)

### Behoben
- Prüfungssimulator: Beim Klick auf „Weiter zu Betrieb“ (oder zur nächsten Runde) und auf „Hauptmenü“ wird die Ergebnis-Ansage („Herzlichen Glückwunsch …“) sofort beendet, Aufnahme wie Stimme. Vorher sprach sie in die nächste Runde hinein, weil das Beenden in den ersten 1,5 Sekunden und zwischen zwei Aufnahmen nicht griff. Das Vorlesen der Fragen startet danach wie eingestellt.

## Stand 520 (19.11.2026)

### Geändert
- Einstellungen, „Von selbst weiterblättern“: Die Wartezeiten sind jetzt 1, 2, 3, 5, 6 und 7 Sekunden (vorher 2, 3, 5, 8 und 12). Ein früher gespeicherter Wert von 8 oder 12 Sekunden wird auf 7 gesetzt, damit Auswahlfeld, Text und Uhr dasselbe zeigen.

## Stand 519 (19.11.2026)

### Hinzugefügt
- Tastatur: Die Leertaste springt zur nächsten Frage, wie Enter und Pfeil rechts. Sie gilt, wenn „Bedienung per Tastatur“ in den Einstellungen an ist. Gehaltene Taste springt nur einmal, ein Fokus auf einem Antwortknopf löst keinen zusätzlichen Klick aus.

## Stand 518 (18.11.2026)

### Geändert
- Verlauf: Die Karte „Meine Probeprüfungen“ (Statistik mit den drei Kurven) ist einklappbar und beim Öffnen zugeklappt, damit sie den Verlauf darunter nicht verdeckt. Ein Tipp auf die Kopfzeile klappt sie auf und zu, die Wahl bleibt beim Neuzeichnen erhalten.

## Stand 517 (18.11.2026)

### Geändert
- Kopfzeile am PC (Verspielt): Das Stufen-Abzeichen am Profilbild (z. B. S9+80) ist kleiner und sitzt in der rechten unteren Ecke, das Gesicht bleibt frei. Bei eckiger Form ist das Abzeichen ebenfalls eckig, bei runder Form eine Pille.

## Stand 516 (18.11.2026)

### Geändert
- Kopfzeile am PC (Verspielt): Das Profilbild ist genau so groß wie die Knöpfe daneben (44 × 44 Punkte), die Kopfzeile wieder normal hoch.

## Stand 515 (18.11.2026)

### Behoben
- PC-App (Verspielt und Sachlich): Der Vollbild-Knopf fehlte in der Kopfzeile. Er sitzt jetzt links neben den drei Punkten, schaltet wie F11 um und wechselt sein Zeichen.

## Stand 514 (18.11.2026)

### Geändert
- Kopfzeile am PC, Stil Verspielt: Profilbild nochmal deutlich größer (58 statt 44 Punkte), die Kopfzeile ist dafür etwas höher (66 Punkte).

## Stand 513 (18.11.2026)

### Geändert
- Kopfzeile am PC, Stil Verspielt: Die zweite Suche (Lupe rechts) ist weg, weil das Suchfeld links schon da ist. Dafür ist das Profilbild größer (44 statt 30 Punkte).

## Stand 512 (17.11.2026)

### Geändert
- „Deine Übungszeit“ am PC: Fenster breiter (860 statt 660 px), Säulen höher, Kacheln größer. Am Handy unverändert.

## Stand 511 (17.11.2026)

### Geändert
- „Deine Übungszeit“: Die Säulen „Die letzten acht Wochen“ sind entfallen. Oben stehen jetzt die letzten vier Wochen (28 Tage) statt 14 Tage, darunter die vier Kacheln.

## Stand 510 (17.11.2026)

### Geändert
- „Deine Übungszeit“: neue Farben, „Ruhiges Grün“. Werktage grün, Wochenende helleres Grün, heute und die laufende Woche gelb; in hell und dunkel, bei den 14 Tagen und den acht Wochen. Leere Tage und Wochen bleiben grau.

## Stand 509 (14.11.2026)

### Behoben
- Umschalten zwischen Polar und Arktis in einer laufenden Runde: Die Schriftstufe der Frage wird danach neu bestimmt, damit die Antworten nicht kleiner stehen bleiben als nötig (gemeldet bei „Fehler üben“).

### Geändert
- „Fehler üben“ und „Lernbedarf“: Beim erneuten Öffnen beginnt die Runde wieder bei Frage 1, mit den Fragen, die noch auf der Liste stehen, und ohne die alten Antworten. Vorher stand beim Öffnen eine Frage schon beantwortet da. In „Fehler üben“ fehlen richtig beantwortete Fragen weiterhin (sie sind von der Liste), in „Lernbedarf“ bleibt die Frage, bis sie drei Mal richtig beantwortet ist.
- Punktleiste: Eine als gelernt abgehakte Frage ist jetzt voll grün, genau wie eine richtig beantwortete, im Dunkelmodus und in Arktis (vorher dunkelgrün mit Ring beziehungsweise blassgrün).

## Stand 508 (14.11.2026)

### Behoben
- „Antwort zurücknehmen“: Auch für Fragen, die du in einer früheren Sitzung beantwortet hast und deren Runde du fortsetzt, gibt es jetzt „Zurücknehmen“. Neu gespeicherte Runden behalten den genauen Stand vor der Antwort. Bei älteren gespeicherten Runden gilt eine Näherung: In „Fehler üben“ steht die Frage danach wieder auf der Fehlerliste, Lernbedarf und Lernfortschritt bleiben unverändert.

## Stand 507 (14.11.2026)

### Behoben
- „Antwort zurücknehmen“ (Haken unter Lernen / Nachteilsausgleich): Der Knopf „Zurücknehmen“ und Strg+Z gelten jetzt auch für eine Frage, die du über „Zurück“ oder die Punktleiste (zum Beispiel eine rote Zahl) wieder öffnest. Bisher ging es nur für die gerade beantwortete Frage; nach „Weiter“ und „Zurück“ war der Knopf weg. Zurückgenommen wird nur diese eine Frage, die anderen Antworten bleiben.

## Stand 506 (14.11.2026)

### Behoben
- Am Desktop im Dunkelmodus: Der Buchstabe der Antwort (A bis D) behält beim Überfahren mit der Maus seine Farbe mit weißer Schrift, statt dunkel zu werden.

## Stand 505 (14.11.2026)

### Hinzugefügt
- „Meine Probeprüfungen“ mit Tendenz im Verlauf (App-Blatt und klassische Spalte). Wunsch aus dem Forum (Sabine): die Simulationen auswerten, „sodass man eine Tendenz sieht“; Dietmar zum Vorschlag „eine Kurve nur über die Simulationen mit der 19er-Grenze“: „Das bitte mit einbauen“. Drei kleine Kurven, je Prüfungsteil eine (Dietmar zu sechs Entwürfen: „ich möchte 1“): jede Probeprüfung ein Punkt (richtige von 25), gestrichelt die Grenze 19, darunter Schnitt und Tendenz des Teils (steigend / gleichbleibend / fallend, letzte 5 gegen die 5 davor). Gezeigt werden genau die Teile, die der Simulator für die gewählte Klasse prüft (Dietmar: „3 Ansichten mit Betrieb, Vorschriften und Technik nur bei der Klasse N und Direkteinstieg auf E. Bei N auf E und von E auf A nur ein Diagramm mit Technik. Und das soll die komplette Breite von dem Fenster einnehmen.“); am Handy und in der schmalen klassischen Spalte stehen die Kurven untereinander. Die Karte erscheint ab dem ersten Prüfungsteil, die Tendenz ab vier Ergebnissen je Teil (`probePruefungenHtml`).

### Behoben
- Verlauf: Öffnen von „Fehler üben“ oder „Lernbedarf“ ohne zu antworten trug eine Teilrunde mit Fehlern ein. Dietmar: „Nur Fehler oder Lernbedarf öffnen, ohne etwas zu beantworten, löst viele Fehler aus.“ – „Alles, was nicht beantwortet wurde, darf niemals als Fehler deklariert werden.“ Ursache (seit Stand 503): Eine fortgesetzte Runde bringt die Antworten von früher mit, und die wurden beim Verlassen erneut als Teilrunde gebucht. Jetzt zählt beim Abbruch nur, was seit dem Öffnen beantwortet wurde; ohne neue Antwort gibt es keinen Eintrag (`rundeFortsetzen` markiert `q._vorher`, `verlaufBeiAbbruch` lässt sie aus).

### Geändert
- Ergebnis-Ansage nach Prüfung und Prüfungssimulation als Aufnahme statt mit der Piper-Stimme. Dietmar: „Der Trainer sagt mit Piper Stimme, sie haben die Prüfung bestanden.“ – „Kurz würde mir langen. Da würde ich eine männliche Stimme auswählen.“ – „Es soll so klingen, als wäre es ein Mitarbeiter der Bundesnetzagentur.“ Acht Aufnahmen von Dietmar in `sounds/ergebnis-ansage/` (`ergebnis_01.mp3` bis `ergebnis_08.mp3`, MP3 mono 24 kHz 80 kbit/s, −19 LUFS): alle drei Teile bestanden, ein Teil bestanden, zwei Teile bestanden, Prüfung nicht bestanden, ein Teil nicht bestanden, Grauzone mit Nachprüfung, mehrere Teile knapp ohne Nachprüfung, dazu der Anhang „Die Einzelergebnisse entnehmen Sie bitte der Anzeige.“ nach jeder Ansage. Die Zahlen werden nicht mehr gesprochen, sie stehen auf dem Bildschirm. Fehlt eine Datei oder lässt sie sich nicht abspielen, spricht wie bisher die eingestellte Stimme den ganzen Satz (`speakExamResult` → `ergebnisAnsageSpielen`, Ersatz `speakExamResultStimme`); `stopTTS` beendet auch die Aufnahme.

## Stand 504 (13.11.2026)

### Hinzugefügt
- Konfetti, wenn eine Frage sitzt (nur am PC, abschaltbar, von Haus aus aus). Dietmar: „nur am Desktop. Baue mir Konfetti ein, wenn eine Frage als Gelernt erkannt oder als gelernt abgehakt wird. Ich möchte das in den Einstellungen zum Ein- und Ausschalten. Standardmäßig ist es deaktiviert.“ Neuer Haken unter Einstellungen → Sounds, direkt unter „Belohnung: Ton, wenn eine Frage sitzt“: „Belohnung: Konfetti, wenn eine Frage sitzt“ (`einstellungen.konfettiGelernt`). Eingeschaltet gibt es einen kurzen Konfetti-Regen, wenn eine Frage zum dritten Mal hintereinander richtig beantwortet ist (`handleMasteryOnAnswer`) oder von Hand als gelernt abgehakt wird (`alsGelerntMarkieren`); beim Einschalten einmal zur Probe. Dietmar nach dem ersten Bau: „Konfetti könnte breiter sein.“ – statt eines Wurfs aus der Mitte kommen jetzt fünf über die ganze Fensterbreite. Nur am PC: Maus, Fenster ab 900 Punkten, klassische Ansicht und App-Ansicht; nicht in der Android-App, nicht in der Handy-Ansicht, dort fehlt auch der Haken. Nicht in der Prüfung, im Prüfungssimulator und im Gruppenraum, weil das Konfetti sonst die richtige Antwort verriete.

## Stand 503 (13.11.2026)

### Geändert
- „Fehler üben“ lädt immer alle Fehler. Dietmar (Bilder: Kachel „Fehler üben 118“, Runde mit 25 Fragen): „Fehler üben zeigt 118 Fehler und nur 25 werden geladen.“ – „Ich möchte, wenn ich Fehler übe, auch alle Fehler haben und nicht noch woanders was einstellen.“ Die Fehler-Runde richtete sich bisher nach der eingestellten Rundengröße und zog daraus zufällig. Jetzt enthält sie alle Fehler des Ziels (bei gewähltem Prüfungsteil: alle Fehler dieses Teils). Mit Rundengröße „alle“ kamen vorher sogar alle Fragen statt nur der Fehler; auch das ist behoben. Normale Runden bleiben bei ihrer Größe.
- „Fehler üben“ und „Lernbedarf“ gehen nach dem Unterbrechen dort weiter, wo man aufgehört hat. Dietmar: „Wenn ich unterbreche, geht es genau da weiter, wo ich aufgehört habe. Das gleiche möchte ich auch bei Lernbedarf.“ Beide Runden haben einen eigenen Merkposten (`…_fehler`, `…_lernbedarf`, neben dem der normalen Runde und der Merkliste). Der nächste Klick auf die Kachel setzt ohne Rückfrage bei derselben Frage fort, auch nach dem Schließen des Trainers. Was inzwischen nicht mehr auf der Liste steht (richtig beantwortet, als gelernt markiert), fällt heraus; neu Hinzugekommenes steht hinten. Erst wenn die Runde durchgespielt ist, beginnt der nächste Klick eine neue mit allen Fragen.
- Als gelernt markiert heißt: raus aus Fehlerliste und Lernbedarf. Dietmar: „Markiere ich eine Frage als gelernt, ist sie in Fehler üben und Lernbedarf raus.“ Der Haken nahm die Frage bisher nur aus dem Lernstapel; in der Fehlerliste blieb sie stehen.

### Behoben
- Zucken beim Anklicken einer Antwort am PC. Dietmar, mit Video (NB605): „beim Anklicken einer Frage zuckt das Bild. Kann man das ändern?“ Im Video werden die Antworten nach dem Klick für vier Bilder (130 ms) kleiner und dann wieder groß. Nachgestellt und je Bild mitgeschrieben (`pruef/zuck502.js`, `zuck502b.js`): Der Klick zeichnet die Frage neu; dabei geht die eingepasste Größe von Frage und Antworten (`frageEinpassen`) verloren und kam erst 10 bis 250 ms später zurück, und die Schriftstufe wurde jedes Mal von oben neu ausprobiert. Jetzt wird noch im selben Zug nach dem Zeichnen eingepasst, bevor der Browser malt, und die Schriftstufe bleibt stehen, solange dieselbe Frage im selben Fenster steht. Gemessen in einer echten Runde der App-Ansicht (30 Fragen, drei Fenstergrößen, hell und dunkel): vorher Zucken bei 29 von 30 Antworten und Nachsprung bei 30 von 30 neuen Fragen, jetzt bei 3 von 29 und 2 von 29 – dort ändert sich die Größe einmal, weil nach der Antwort anders Platz ist, ohne Hin und Her.

## Stand 502 (13.11.2026)

### Hinzugefügt
- „Alle markieren“ in den Fenstern „Alle Stolpersteine“ und „Woran es liegt“. Dietmar (Bilder beider Fenster): „Ich möchte hier unbedingt die Option alle zu Markieren … ggf. auch zusätzlich unter Fehler / Lernbedarf aufzunehmen. Das sind die Fragen, die ich unbedingt lernen muss.“ In der Knopfzeile beider Fenster stehen jetzt:
  - „Alle N markieren“: setzt das Herz an jede Frage der Liste (ein Speichervorgang, die Liste bleibt an ihrer Stelle stehen). Sind alle markiert, heißt der Knopf „Alle abwählen“ und nimmt nur die Herzen dieser Liste wieder weg; andere Fragen der Merkliste bleiben.
  - „N markierte zu Fehler / Lernbedarf“: nimmt die markierten Fragen der Liste in die Fehlerliste und in den Lernbedarf auf. Wie „Übernehmen“ im Verlauf wird kein zusätzlicher Fehler gezählt; was als gelernt galt, kommt wieder zum Üben dran. Davor steht eine Rückfrage mit den Zahlen („89 davon gelten heute als gelernt …“).
  - Geordnete Knopfzeile. Dietmar (Bild der Handy-Ansicht): „Wenn das die Ansicht von der App ist, muss da Ordnung rein gebracht werden.“ Am Handy ein Raster mit zwei Spalten: „Die N hartnäckigsten üben“ über die ganze Breite, darunter „markierte üben“ und „Alle markieren“ gleich breit nebeneinander, dann „zu Fehler / Lernbedarf“ über die ganze Breite. Am PC eine Reihe. Die Zeile „x von N markiert“ entfällt (Dietmar: „wird nicht benötigt. In den Buttons steht auch noch mal die Zahl.“). Die Knöpfe stehen immer da; ohne Markierung sind „Markierte üben“ und „Markierte zu Fehler / Lernbedarf“ ausgegraut.
  Geprüft mit Dietmars Lernstand vom 13.11. (109 Stolpersteine, 66 Befunde) in PC-App-Ansicht, klassisch und Handy, hell und dunkel (`pruef/merk502.js`).

### Geändert
- „Bist du bereit?“ geht nach zehn Prüfungen weiter. Dietmar (Bild „Alle zehn Prüfungen bestanden“, je Teil „10 Pr.“): „Wenn man über 10 ist, soll es auf 20 weiter gehen. Danach auf 30. Mehr als 30 ist Blödsinn.“ – und auf Nachfrage: „Alle 10 Prüfungen bestanden, ändert sich zu Alle 20 Prüfungen bestanden.“ Die Karte und der Kasten in der Auswertung haben jetzt drei Stufen nach der Zahl der gemachten Prüfungen je Teil (`reifeStufe()`): bis 10 Prüfungen „von 10“, ab der 11. „von 20“, ab der 21. „von 30“, mehr nicht. Die Vorhersage steht auf dieser Skala („Alle 20 Prüfungen bestanden“, „19 von 20 Prüfungen bestanden“; „Alle“ gilt wie bisher ab 99,5 %), und die Teile rechnen mit den letzten 10, 20 oder 30 Prüfungen („19 Pr.“). Die Zahl steht als Ziffer („Alle 10“ statt „Alle zehn“), weil „Alle zwanzig“ am Handy umbrach. Geprüft mit 10, 11, 19, 20, 21 und 45 Prüfungen (`pruef/reife502.js`).
- Formelblatt am PC: Vergrößern mit dem Mausrad, ohne dass das Blatt springt. Dietmar (Bild vom Bandplan im Formelblatt-Fenster): „kann man das so einrichten, das vergrößern auch mit dem Mausrad von dem Blatt kommt?“, „Beim Vergrößern mit + springt das Blatt auf eine andere Seite.“, „Mit Strg und Mausrad ist es das gleiche.“ Das Springen macht der PDF-Betrachter des Browsers (Edge) selbst; dort kommt bei der Seite weder das Mausrad noch ein Klick an, es lässt sich im PDF-Fenster also nicht beheben. Am PC (Maus, Fenster ab 820 Punkten) zeigt das Fenster das Blatt deshalb jetzt als Bild mit eigener Bedienung:
  - Mausrad vergrößert und verkleinert an der Stelle des Zeigers (auch mit Strg), von „ganzes Blatt“ bis 400 %.
  - Plus und Minus mit festen Stufen (… 80, 100, 120, 150, 200 …), daneben die Stufe in Prozent. Das Blatt bleibt dabei stehen.
  - Mit gedrückter linker Maustaste auf dem Blatt verschieben; Blättern mit den Pfeilen (Stufe bleibt, das neue Blatt steht oben und mittig).
  - Die Leiste liegt oben, wie beim PDF-Betrachter. Dietmar: „ich möchte Markieren und die Buttons zum Blättern oben behalten.“ Links Markieren (Hand zum Verschieben, Stift, Textmarker, Radierer, „alle Markierungen auf diesem Blatt löschen“), in der Mitte Blättern („Blatt 8 von 20“), rechts Verkleinern, Stufe, Vergrößern. Die Striche liegen als Vektoren über dem Blatt, wachsen beim Vergrößern mit und bleiben je Blatt stehen, solange der Trainer offen ist (gespeichert wird nichts, wie im PDF-Betrachter). Der Radierer nimmt den Strich unter dem Zeiger weg.
  - Stark vergrößert wird das Blatt in doppelter Auflösung nachgeladen (neuer Ordner `formelsammlung/gross/`, 20 Bilder, 2234 × 3158, zusammen 4,3 MB, aus `Formelsammlung.pdf` erzeugt). Erst laden, dann tauschen – es blitzt nichts. Fehlt der Ordner, bleibt das bisherige Bild.
- Das PDF bleibt wählbar. Frühere Vorgaben von Dietmar: „Es muss das PDF bleiben“ und „Die Werkzeuge zum Markieren und Zeichnen müssen drin bleiben“. Links in der Griffleiste steht ein Umschalter „Blatt | PDF mit Stift“. „PDF mit Stift“ zeigt das Blatt wie bisher im Betrachter des Browsers (Suche, Drucken, Stift); die Wahl wird gemerkt (`afu_formel_art`). Der Umschalter erscheint nur, wo der Browser PDFs anzeigen kann.
- Das Blatt öffnet am PC gleich etwas größer. Dietmar (Bild: Tabelle füllt die Breite): „Von Haus aus, gleich etwas größer wäre auch noch gut.“ Start mit 120 %, waagerecht mittig; die leeren Seitenränder fallen weg. Nicht 125 %: auf Blatt 8 beginnt der Text schon bei 10,5 % der Breite und stieße an den Rand.
- Unverändert: Handy, Tablet, schmale Fenster (Bild mit „Größer“ und Fingergesten) und die Android-App (malt das Blatt selbst). Gemessen gegen Stand 501: gleiche Maße, gleiche Knöpfe.

## Stand 501 (12.11.2026)

### Behoben
- Verlauf in der App-Ansicht am PC: Die Balken reichten nur bis zur Mitte. Dietmar (Bild vom Verlauf-Fenster, 97 Runden): „Die grünen Balken hören in der Desktop-Version in der Hälfte von dem Bild auf.“ Gezeigt wurden immer die letzten 12 Runden, je Balken höchstens 26 Punkte breit; am Handy füllt das die Breite, im 780 Punkte breiten PC-Fenster nur die Hälfte (gemessen: 289 von 608 Punkten frei). Auf die Frage „mehr Runden zeigen oder die 12 Balken breiter machen?“ wählte er: mehr Runden zeigen. Jetzt stehen so viele der letzten Runden da, wie in die Breite passen (`kurveEinpassen()`, mindestens 12, höchstens 60): am PC 23 statt 12 (je 25,5 Punkte breit, rechts bündig), am Handy im Hochformat weiter 12. Bei geänderter Fensterbreite und beim Drehen des Handys wird neu gezählt. Wer weniger Runden hat, als hineinpassen, sieht wie bisher nur seine Runden von links. Die klassische PC-Ansicht hat dieses Fenster nicht.
- In der Web-Fassung steht jetzt auch die Korrektur der Frage NH305 („Bei welcher Ausbreitungsart“, Leerzeichen fehlte): Sie ist seit dem 11.11. bei GitHub, war in `trainer-cloud-2.500.zip` aber noch nicht enthalten, weil die damalige Bauumgebung einen älteren Abzug von `fragen.json` benutzte (444168 statt 444169 Bytes).

## Stand 500 (12.11.2026)

### Geändert
- Durchsicht der Handy-App nach allem, was das Bild unruhig machen kann. Dietmar: „Ich würde empfehlen, du gehst die ganze App nochmal durch und suchst nach Schwachstellen, die ein Blinken auslösen könnten. Darunter auch Weichzeichner, Glaseffekte, alles, was dieses Problem auslösen könnte.“ Gemessen mit `pruef/blink500.js` in Polar/Hell und Verspielt/Sachlich auf 13 Seiten (Startseite, vier Reiter, Einstellungen, Runde offen/Erklärung/richtig/falsch, Ergebnisseite, Prüfung): laufende Animationen, Schreibvorgänge im Leerlauf, Filter, Weichzeichner, große Schatten, Bewegtbilder, Leinwände. Geändert:
  - Verdeckte Daueranimationen angehalten. Hinter den Reitern Prüfung/Gruppe/Fortschritt/Mehr und hinter den Einstellungen liefen in „Verspielt“ bis zu acht Daueranimationen der Startseite weiter (Majas Visier-Glanz, Lampe, Wellen, Funkelstern der Stufe). `html.start-ruht` wird jetzt auch gesetzt, wenn ein Reiter die Startkarte verdeckt (drei Tastpunkte), und hält dann alle Animationen in `#appHeute` und `#appWerk` an; ebenso in der Runde. Nachher: 0 laufende Animationen auf diesen Seiten.
  - `soundSchnellMarkieren()` schrieb alle 0,6 s den Haken am Ton-Knopf neu (3 Schreibvorgänge je Sekunde, sobald die Einstellungen einmal offen waren – auch in jeder Runde danach). Jetzt nur noch bei Änderung. Nachher: 0 Schreibvorgänge im Leerlauf der Einstellungen, 0 bis 2 in der Runde.
  - Kein Schlagschatten-Filter (`drop-shadow`) mehr auf der bewegten Maja in der Handy-App (`#roboHelfer .mk`, `.erg-maja .mk`, `#appAstro`, `.erg-siegel`); am PC unverändert.
  - Keine großen weichen Schatten mehr an bildschirmgroßen Flächen der Handy-App (`#ahRunde`, `#roboBlase`, `.exam-info`, `.am-blatt`, `.erg-karte`, `.q-text-row`); in Polar zusätzlich nicht an den 35 Symbolen, Kacheln und Karten der Startseite (auf dunklem Grund ohnehin kaum sichtbar).
  - Nirgends in der Handy-App mehr ein Weichzeichner hinter Flächen (`backdrop-filter`); in „Sachlich hell“ trugen ihn noch die Werkzeug-Kacheln.
  - Die Konfetti-Leinwand (`#confettiCanvas`) blieb nach dem Konfetti als leere, bildschirmgroße Ebene liegen; sie wird nach 8 Sekunden ausgeblendet.
- Gefunden, aber nicht geändert: Der Seitenhintergrund der App ist ein feststehender Farbverlauf (`background … fixed`); manche Handys zeichnen ihn beim Rollen neu. Ein Umbau auf eine eigene feste Ebene ist möglich, ändert aber das Aussehen aller Stile und gehört auf dem Gerät geprüft.

## Stand 499 (12.11.2026)

### Behoben
- Blinken in der Android-App: Ursache gefunden. Dietmar (Xiaomi, auch das Samsung seiner Frau): Das Display blinkt in festem Abstand, auch in den Einstellungen bei ruhigem Modus – und nie während einer Bildschirmaufnahme. Mit fest 60 Hz in den Handy-Einstellungen: „Jetzt blinkt nichts mehr.“ Es ist also das Umschalten des Handys zwischen 60 und 120 Hz, nicht der Trainer. Die App hält ihr Fenster jetzt auf einer festen Bildwiederholrate (`MainActivity.bildrateSetzen`, `preferredDisplayModeId`), Vorgabe: fest die höchste Rate des Displays, schon beim Start (Dietmar: „Wenn das Handy auf 120 Hertz läuft, kann die App auch gerne auf 120 Hz laufen. Sie darf aber nicht ständig umspringen.“).
- Formelblatt am Handy: Blinken beim Zoomen. Dietmar (App, Formelblatt): „Blinkt beim Verschieben und Zoomen.“ Beim Aufziehen mit zwei Fingern bekam das Bild bei jeder Fingerbewegung eine neue Breite; das Handy musste das große Blatt jedes Mal neu anordnen und neu zeichnen und kam nicht nach. Jetzt wird während der Geste nur die fertige Bildebene gestreckt und verschoben (`transform`), Breite und Rollstand werden einmal beim Loslassen gesetzt (`formelGestenAnbringen`, gilt für App und Handy-Browser). Das Bild liegt auf einer eigenen Ebene (`will-change: transform`, ohne Schatten), und das scharf nachgezeichnete Blatt wird erst getauscht, wenn es fertig entschlüsselt ist. Nur auf dem Gerät prüfbar.

### Hinzugefügt
- Einstellungen → Leistung → „Bildwiederholrate“ (nur in der App, ab der AAB mit `AndroidApp.bildrate`). Dietmar: „Kann man einen Schalter einbauen und auf 60 Hz und 120 Hz erzwingen?“ Wahl: Fest 120 Hz (bzw. die höchste Rate, die das Display kann – `AndroidApp.bildraten()`) / Fest 60 Hz (für ältere Handys) / Handy entscheidet. Schlüssel `afu_bildrate`. In einer älteren App fehlt der Kasten.

## Stand 498 (11.11.2026)

### Behoben
- Prüfung ließ sich mit offenen Fragen beenden, ohne Hinweis. Dietmar: „Wenn eine ausgelassen wurde, muss der Hinweis erfolgen, dass eine ausgelassen wurde. Niemand gibt eine Frage ohne Antwort ab.“ „Weiter“ auf der letzten Frage beendete den Prüfungsteil auch dann, wenn Fragen übersprungen waren; die offene zählte still als Fehler. Jetzt meldet `nextQuestion()` in Prüfungssimulator und Prüfungsdurchgang „Frage 2 ist noch nicht beantwortet. Abgeben kannst du erst, wenn alle Fragen beantwortet sind.“ und springt zur ersten offenen Frage. Abgegeben wird erst mit „Abgeben“ (alles beantwortet) oder wenn die Uhr abläuft. Gilt in allen Ansichten.

## Stand 497 (11.11.2026)

### Behoben
- Ergebnisseite der Prüfung: Die Marke „Fehler: 2“ und der Hinweis „Gesamt 3 Fehler“ widersprachen sich, wenn eine Frage offen geblieben war. In der Prüfung zählt eine offen gelassene Frage als Fehler; die Marke zählte nur falsch angekreuzte. Jetzt zählt die Marke in der Prüfung (`o.teile`) die offenen mit, und über den Fragenkacheln steht zusätzlich „· 1 offen“. Lernrunden unverändert.

## Stand 496 (11.11.2026)

### Geändert
- Ergebnisseite am PC kleiner. Dietmar, mit Bild der Ergebnisseite des Simulators: „Ich möchte hier eine andere Ansicht. Mir ist das zu groß.“ – auf Nachfrage: alles kleiner, gleicher Aufbau. Die Seite (`.egn-pc`) wird als Ganzes verkleinert (`egnEinpassen()`): höchstens 85 %, und so weit darunter (nicht unter 55 %), dass sie von ihrer Oberkante bis zum unteren Fensterrand passt. Gerechnet wird beim Zeigen und bei geänderter Fenstergröße, nicht beim Aufklappen von „Deine Fragen“ oder der Stufe. Handy und App unverändert.

## Stand 495 (11.11.2026)

### Geändert
- Antworten nutzen am PC den freien Platz der Karte. Dietmar, mit Bild (NI401, halbe Karte leer): „Die Antworten können den Platz besser ausnutzen.“ `frageEinpassen()` stellte eine zu hohe Frage bisher nur kleiner; jetzt wachsen die Antworten (`#optionsContainer`) umgekehrt in Schritten von 5 % bis höchstens 125 %, solange in der Karte Platz frei ist. Gewachsen wird nur in den freien Raum: wird die Karte selbst höher, reicht etwas unter die Knopfleiste oder entsteht ein Rollbalken, gilt der Schritt davor. Bildantworten bleiben unverändert (die rechnet `bilderGroesseAnpassen()`), ebenso Handy und App. Mit aufgeklappter Merkhilfe wird wie bisher verkleinert, nach dem Zuklappen wieder vergrößert.

## Stand 494 (11.11.2026)

### Hinzugefügt
- Lupe in der Kopfzeile (nur am PC, nur in der Runde). Dietmar, mit Bild aus einer Runde: „Baue mir bitte oben in der Liste bei den Icons links daneben eine Lupe, wenn ich da draufklicke, öffnet sich ein Feld wo ich die Frage Nummer eingeben kann, aber nur am Desktop.“ – „in der ganz oberen Reihe. Da, wo auch Amateurfunktrainer steht.“ Die Lupe steht links neben der Uhr (`#kopfSuche` mit `#kopfSucheBtn` und `#kopfSucheFeld`). Klick öffnet links daneben das Feld, die Schreibmarke steht darin; Eingabetaste oder ein zweiter Klick auf die Lupe sucht mit `searchQuestion()` – also wie das Suchfeld der Startseite: Nummer (auch ein Teil, klein geschrieben) springt zur Frage, ein Wort öffnet die Trefferliste. Esc, ein Klick daneben oder die Lupe schließen das leere Feld. Das Feld schwebt über der Zeile (kein Knopf verrutscht, die Kopfzeile bleibt einzeilig). Tasten im Feld gehen nicht an die Runde (Pfeile blättern nicht, Ziffern kreuzen nichts an). Zu sehen ab 1025 Punkten Breite, nicht in der Handy-Ansicht und nicht auf der Startseite (dort steht das Suchfeld). In Prüfungssimulator und Prüfungsdurchgang, Gruppenraum, Unterricht und Hausaufgabe bleibt die Lupe weg (`kopfSucheGesperrt()`, gesetzt in `simulatorAufraeumen()`), weil ein Sprung dort die Runde zerreißen würde.

### Behoben
- Antworten blieben am PC klein, nachdem eine Merkhilfe wieder zugeklappt war. Dietmar, mit Video (NB503, URI-Dreieck): „Wenn ich das dann wieder schließe, bleiben die Antworten klein. Die Antworten müssen wieder groß werden nach dem Schließen.“ Ursache: `frageEinpassen()` stellt die Frage kleiner, wenn die aufgeklappte Merkhilfe sonst unter die Knopfleiste reicht, und wurde nur vom Größenwächter der Fragenfläche neu gerufen. Füllt die Fläche das Fenster ohnehin, ändert das Zuklappen ihre Größe nicht – die Verkleinerung blieb bis zur nächsten Frage. Jetzt passt jedes Auf- und Zuklappen in der Frage (`toggle` der `<details>`) neu ein.

## Stand 493 (11.11.2026)

### Hinzugefügt
- Majas Einzeldateien: einzelne Aufnahmen lassen sich ohne neuen Bau ersetzen. Dietmar: „Ich würde es gerne selbst hinzufügen können. Wenn man das so aufdröseln würde: Frage: VD735.mp3, Antwort A: VD735_A.mp3 … Antwort D: VD735_D.mp3. Nur so kann ich selbst ohne dich ein MP3 ersetzen.“ – „Eine BAT-Datei würde auch gehen.“ Bisher steckte jede Nachaufnahme in einem Paket-Teil mit Verzeichnis (`N-fragen-k4.bin` …), das kann nur der Bau. Jetzt gibt es im Cloudflare-Projekt „maja-sprache“ einen Ordner `einzeln`: `VD735.mp3` ist die Frage, `VD735_A.mp3` bis `VD735_D.mp3` sind die Antworten (A bis D = Reihenfolge der Fragendatei, im Sprachpaket -1 bis -4). Daneben liegt `liste.json` mit Name, Größe und Zeit jeder Datei; sie wird von `_Maja-Aufnahmen.bat` geschrieben (siehe nächster Punkt). Der Trainer liest die Liste nach dem Start (`https://maja-sprache.pages.dev/einzeln/liste.json`, Ausweichadresse `sprache.amateurfunk-trainer.com`) und nimmt eine gelistete Datei statt der Aufnahme aus dem Paket. Die Adresse trägt Größe und Zeit (`?v=…`), eine ersetzte Datei gilt also sofort; die Dateien werden still in den Speicher gelegt und sind auch ohne Netz da, die letzte Liste merkt sich der Trainer. Fehlt die Liste oder eine Datei, bleibt es bei der Aufnahme aus dem Paket. Datei löschen, BAT starten, hochladen: Es gilt wieder das Paket; fehlt der Ordner `einzeln` dort ganz, leert der Trainer seine gemerkte Liste ebenfalls. Geprüft in Handy-App, PC-App und klassischer Ansicht: ohne Liste, mit Frage und Antwort D, Quelle nicht erreichbar (Liste bleibt, Speicher liefert), Datei ersetzt, Datei gelistet aber nicht vorhanden, Datei entfernt, Ordner entfernt. Dazu geprüft: Die 12 Paket-Teile in Dietmars Ordner `_Maja-Sprachpakete\maja-sprache-cloudflare` sind byte-gleich mit dem, was der Trainer erwartet (Größe und SHA-1) – der Ordner kann mit dem neuen Unterordner `einzeln` wieder in das Projekt gezogen werden.
- Werkzeug `_Maja-Aufnahmen.bat` (mit `_maja_aufnahmen.js`, nicht Teil des Trainers, geht nicht zu GitHub): alle Aufnahmen einzeln und nach Dietmars Muster benannt. Dietmar: „Ich möchte, dass alle MP3 nach meinem Format automatisch umgesetzt werden. Ein Klick und alle Dateien haben die richtige Zuordnung.“ – „Ich habe MP3-Dateien. Die schiebe ich in den Ordner und ersetze die und lade die hoch.“ Die erste Fassung (`_Maja-Einzeln.bat`: leerer Ordner, Namen selbst vergeben, Rückfrage im Fenster) hat er abgelehnt („Ich komme mit deiner BAT nicht klar“). Jetzt: Ein Klick packt alle 8442 Aufnahmen (1750 Fragen, 6692 Antworten; 308 Bild-Antworten haben keine) aus den Sprachpaketen in den Ordner `_Maja-Aufnahmen` – `VD735.mp3` = Frage, `VD735_A.mp3` bis `VD735_D.mp3` = Antworten in der Reihenfolge der Fragendatei; dazu `_Zuordnung.txt` mit dem Text zu jeder Datei (im Trainer stehen die Antworten gemischt, maßgeblich ist der Text). Ersetzt Dietmar dort eine Datei, erkennt derselbe Klick das, legt sie nach `_Maja-Sprachpakete\maja-sprache-cloudflare\einzeln`, schreibt `liste.json` und lädt selbst zu Cloudflare hoch (Projekt „maja-sprache“). Dietmar: „Ich schiebe eine MP3-Datei in den Ordner, drücke die BAT-Datei, die erkennt, was neu ist, und lädt es automatisch auf Cloudflare hoch.“ Anlass: Beim Hochladen von Hand hatte er im Cloudflare-Fenster den ganzen Desktop (27.210 Dateien) bzw. `_Maja-Aufnahmen` gewählt – das hätte die Sprachpakete im Projekt ersetzt. Das Hochladen geht denselben Weg wie `wrangler pages deploy` (Upload-Token, `check-missing`, `assets/upload`, `upsert-hashes`, Bereitstellung mit Manifest und `_headers`; Prüfsumme BLAKE3 in reinem JavaScript, gegen die Referenz geprüft) und ist zweistufig: erst eine Probe-Bereitstellung (Zweig „pruefung“), dort wird jede Datei von außen nachgeprüft (Inhalt, Größe, Freigabe für den Trainer), erst dann wird dieselbe Dateiliste scharf geschaltet und noch einmal geprüft; stimmt etwas nicht, Rückfall auf die vorige Bereitstellung. Es wird nichts hochgeladen, wenn im Ordner ein Paket-Teil fehlt oder nicht der erwartete ist. Einmalig fragt die BAT nach einem API-Token (Cloudflare Pages: Bearbeiten; die Cloudflare-Seite geht vorausgefüllt auf, die Eingabe bleibt unsichtbar) und merkt ihn in `_cloudflare-token.txt`. Ob hochgeladen werden muss, entscheidet der Vergleich mit `einzeln/liste.json` auf dem Server. Ist der Trainer im Netz älter als Stand 493, sagt die BAT das dazu. Gegen das echte Cloudflare konnte das Hochladen im Bau nicht getestet werden, nur gegen eine nachgebaute Schnittstelle (Gutfall, Fehler beim Hochladen, abgelaufener Schlüssel, kaputte Datei in der Probe, fehlende Freigabe, falsche Auslieferung nach dem Scharfschalten mit Rückfall, abgelehnte Bereitstellung, falscher Token, Server nicht erreichbar). Gelöschte Datei: Das Original kommt zurück. Gleiche Aufnahme wie im Paket: wird gemeldet, nichts hochzuladen. Keine MP3, falscher Name: wird gemeldet, nicht verwendet. Quellen: `_Maja-Sprachpakete\trainer-sprache` (pakete.json, Verzeichnisse, Korrektur-Teile aus dem Trainer – bei neuen Paket-Teilen hier ersetzen, die Originale im Ordner ziehen dann von selbst nach, Ersetztes bleibt) und die großen Teile in `maja-sprache-cloudflare`. Sicherungen: Jeder Paket-Teil wird vor dem Auspacken geprüft (Größe, SHA-1), jede Antwort gegen ihren Text in der Fragendatei (derselbe Vergleichstext wie im Trainer). Geprüft: 8442 Dateien Byte für Byte gegen die Pakete (unabhängig nachgerechnet), 0 Abweichungen; 30 zufällige Dateien aller Klassen und Buchstaben durch die Spracherkennung, Text passt jeweils zur Datei; alle 20 großen Paket-Teile in Dietmars Ordner sind byte-gleich mit dem, was der Trainer erwartet.

## Stand 492 (11.11.2026)

### Geändert
- Ende der Prüfungssimulation: Die Zeile „Bestanden! – Alle 3 geprüften Teile bestanden. Gesamt 73/75.“ steht jetzt über „Ergebnis teilen“ statt darunter. Dietmar (Bild): „Kannst du bitte das Bestanden unter teilen darüber setzen?“ Vorher stand die Zeile zwischen „Ergebnis teilen“ und „Nochmal Simulator“ und trennte die drei Knöpfe. Jetzt: Ergebniszeile, Bild zum Teilen, dann die drei Knöpfe ohne Unterbrechung. Gilt wie bisher nicht im Gruppenraum.
- Ergebnisseite nach einer Lernrunde: „Startseite“ flach und über die ganze Breite. Dietmar, mit Bild vom Handy: „Der Button Startseite muss schmäler und über die ganze Breite gehen.“ Stand der Knopf allein in der unteren Zweierreihe (immer dann, wenn darüber „Fehler üben“ steht), war er eine hohe Kachel über die halbe Breite, Zeichen oben, Text darunter. Ein einzelner Knopf ist dort jetzt flach (Handy 380 × 47 px statt 185 × 80 px), geht über die ganze Breite, Zeichen und Text stehen nebeneinander. Gilt am Handy und am PC, in Hell und Polar. Stehen zwei Knöpfe nebeneinander, bleiben es Kacheln.
- Ergebnisseite am PC in Polar: „Startseite“ ist jetzt weiß. Dietmar (Bild, PC, Polar): „Hier möchte ich den Button bei Polar in Weiß haben.“ Vorher dunkelblau (#1b2738) mit heller Schrift und hellblauem Zeichen; jetzt wie die Knöpfe am Prüfungsende seit Stand 491: Grund #e9eef4, Schrift und Zeichen #0f2745, Rand #c3ccd7. Hell und die Handy-App bleiben, wie sie waren (dort war der Knopf schon weiß).
- Ergebnisseite am PC in Polar: die Fragenfelder in voller Farbe. Dietmar (Bild): „Die Fehler in rot und die richtigen in grün ohne Glas Effekt.“ Vorher dunkel getönte Felder (richtig #16301f, falsch #3a1b1b) mit heller Schrift, das wirkte wie Glas. Jetzt richtig = Grün #17803f, falsch = Rot #c93a3a, jeweils mit weißer Schrift; die Fragennummer in der Liste „Hier hat es gehakt“ (z. B. VA101) hat dasselbe Rot. Offene Felder bleiben grau. Hell und die Handy-App sind unverändert (helle Felder mit grüner bzw. roter Schrift).

### Behoben
- Majas Aufnahmen zu VD735 (Sendeleistung Klasse A im Bereich 1240–1300 MHz): Dietmar: „In der Frage müssen wir das MP3 an 2 Stellen verändern, da die Zahlen nicht richtig ausgesprochen werden.“ Dietmar hat die Frage und die Antwort D („75 W PEP, jedoch nur maximal 5 W EIRP im Teilbereich 1247–1263 MHz“) neu aufgenommen (MP3, mono, 24 kHz, 80 kbit/s). Eingebaut als `N-fragen-k4.bin` und `N-antworten-k6.bin` mit den Verzeichnissen k4/k6, Paketstand „11.11.2026“. Neue Dateinamen, damit kein alter Zwischenspeicher greift; der Trainer holt die beiden kleinen Korrektur-Teile beim nächsten Start von selbst nach. Antworten A bis C unverändert.

## Stand 491 (10.11.2026)

### Geändert
- Ende der Prüfungssimulation: „Ergebnis teilen“ sieht jetzt genauso aus wie „Nochmal Simulator“ und „Hauptmenü“. Dietmar (Bild, Handy-App, Polar): „Ergebnis teilen, den Button möchte ich genauso haben wie die anderen auch und auch weiß.“ – „Bitte achte darauf dass es in der hellen Version dann farblich auch zusammenpasst. Alle Buttons.“ Vorher war „Ergebnis teilen“ ein eigener eckiger Knopf (Polar: dunkler Verlauf, 80 px hoch, Schrift 17 px; Hell: blauer Verlauf), die beiden anderen in Polar hell mit 12 px Rundung und in Hell dunkelblaue Pillen mit 22 px Rundung und 12,8 px Schrift. Jetzt haben alle drei dieselbe Form (12 px Rundung, 46 px Mindesthöhe, Schrift 15,2 px fett, kein Schatten): in Polar hell (#e9eef4) mit dunkelblauer Schrift, in Hell dunkelblau (#0f2745) mit weißer Schrift. In Hell stehen „Nochmal Simulator“ und „Hauptmenü“ jetzt wie in Polar gleich breit über die ganze Breite (Regeln 450/451 galten bisher nur in Polar). Gemessen in Handy-App, PC-App und klassisch, Hell und Polar, Verspielt und Sachlich: alle drei Knöpfe je Ansicht gleich. Die Ergebnisseite nach normalen Runden (`.erg-buehne`) ist nicht betroffen (Style-Block `ergKnoepfe491`).
- Ruhe im Leerlauf (alle Ansichten, gedacht für die Handy-App). Dietmar (Bildschirmvideo, Handy-App, Lernmodus, Frage VD735): „Es blinkt. Ist doch irgendwo ein Weichzeichner oder ein Glasfilter, irgendwas überlastet sogar mein modernes Handy.“ – „Es blinkt auch vollgeladen und ohne Ladegerät.“ Im Video fällt die App-Fläche dreimal für ein bis zwei Bilder aus (einmal ganz weiß, einmal nur teilweise gezeichnet, einmal fehlt die Leiste Zurück/Weiter). Gemessen auf der Fragenseite: kein `backdrop-filter`, kein Filter, keine Daueranimation. Aber die Seite schrieb im Leerlauf rund 1000-mal in 20 Sekunden in sich selbst – dieselben Klassen, Titel und Texte noch einmal (Kopfzeile 120-mal, Texte 471-mal). Jedes solche Schreiben meldet der Browser an die Beobachter (MutationObserver), und die stießen weitere Arbeit an: `kopfEinpassen()` berechnete jede Sekunde das Layout der Kopfzeile neu. Jetzt: (1) Schreibwächter `ruhe491` ganz vorn im `<head>` – ein Schreiben, das nichts ändert, findet nicht statt (`classList.add/remove`, `className`, `title`, `tabIndex`, ARIA-Eigenschaften, `setAttribute` für class/title/role/tabindex/style/aria-/data-, `textContent`, `innerText`, `innerHTML` nur bei reinem Text). `innerHTML` mit Markup, `src`, `href`, `value` bleiben unberührt. (2) `serverSchalterZeichnen()` entfernte jede Sekunde drei Klassen und setzte eine wieder – wechselt jetzt nur bei Änderung. (3) Der Handy-Zähler „Frage 3 von 50“ wurde alle 1,5 s neu geschrieben, weil der Vergleich am Leerzeichen hinter dem Symbol scheiterte, und gab dafür jedes Mal die ganze Frage als Text aus (`innerHTML.trim()`). (4) `balkenSetzen()` schreibt `data-ziel` nur noch bei Änderung. Ergebnis gemessen: 4 statt rund 1000 Schreibvorgänge in 20 Sekunden. Ob das Blinken damit verschwindet, lässt sich nur auf dem Gerät prüfen – im Browser ist es nicht nachstellbar.
- Zähler der bestandenen Prüfungssimulationen läuft über 10 hinaus weiter. Dietmar (Bild Stufenliste, „10 / 10“): „Hier möchte ich, dass der Counter weiterläuft. 11 von 10 Prüfungen bestanden.“ Gezählt wurde schon immer weiter, nur die Anzeige war an drei Stellen auf 10 gedeckelt: Stufenliste („10 Prüfungssimulationen bestehen · 11 / 10“), Ergebnisseite („Zähler: 11 von 10 Prüfungssimulationen bestanden“) und der Text im Prüfungszettel und in der Stufenanzeige (`pruefSchnittText`).

## Stand 490 (09.11.2026)

### Geändert
- Bestenliste: Hinweis für Menschen und KI: „Die Bestenliste ist für Menschen gedacht. Wenn du eine KI oder ein Programm benutzt, trage dich bitte nicht ein.“ – in der Liste und in der Karte „In die Bestenliste?“, auf der Webseite und in llms.txt.
- Bestenliste: Mindestzeit je Bogen von 40 auf 120 Sekunden angehoben (Trainer und Worker `afu-bestenliste`). Anlass: ein Eintrag mit 25 von 25 in 81 Sekunden, mit einem Testprogramm gegen den echten Trainer nachgestellt (wer über 40 Sekunden wartet, kam durch). Der Worker muss dieselbe Zahl haben, sonst lehnt er zu schnelle Einträge nicht ab.

## Stand 489 (09.11.2026)

### Geändert
- Prüfungssimulator wechselt die Fragen jetzt über alle Geräte: Der Merker „schon richtig beantwortet“ gehört zum Lernstand (`afu_sim_gesehen_<Benutzer>`) und gleicht sich zwischen Handy, PC, Web und App ab (Konto, Lernstand-Datei). Gemerkt wird, wenn eine Frage richtig beantwortet wurde, im Simulator und im Üben. Falsch beantwortete Fragen bleiben vorn. Beim Einspielen werden die Stände zusammengeführt (je Frage der größere Wert), der alte Merker des Geräts wird einmalig übernommen.

### Behoben
- Prüfungssimulation, Android: Beim Vorlesen blinkte unten kurz ein weißer Streifen, die Leisten „Hilfen anzeigen“ und Zurück/Weiter waren für etwa 0,4 Sekunden weg (Bildschirmvideo von Dietmar). Beide Leisten liegen jetzt auf einer eigenen Ebene (`will-change: transform`), damit das Neuzeichnen des Textes sie nicht mehr mitreißt. Nur auf dem Gerät prüfbar, im Browser lässt sich der Fehler nicht nachstellen.

## Stand 488 (08.11.2026)

- **Aufstockung N → A ist zurück.** Dietmar: „Auf vielfachen Wunsch wurde gefordert von der Community, dass es einen Direkteinstieg von der Klasse N auf die Klasse A gibt.“ Unter „Ziel wählen“ gibt es wieder die Karte „Aufstockung N → A“ (Fragendatei Fragen-N-Auf-A.json: 463 Technikfragen E + 716 Technikfragen A = 1179). Die Prüfung besteht aus zwei Teilen: Technik E (25 Fragen, 45 Minuten) und Technik A (25 Fragen, 60 Minuten); Vorschriften und Betrieb entfallen wie bei jeder Aufstockung. Der Direkteinstieg A bleibt draußen.
- Der Lehrgang zeigt für N → A beide Aufbaukurse hintereinander (16 Stationen N → E, dann 14 Stationen E → A, zusammen 30), die Folien nennen den Aufbaukurs N → E als passend, Majas Sprachpakete laden die Pakete E und A, die Fehlerliste führt Fragen aus E und A.
- Bestenliste: eigener Reiter „N→A“ (2 Bögen à 25 Fragen), im Trainer und auf der Webseite. **Der Bestenliste-Worker `afu-bestenliste` muss das Ziel `na` ebenfalls kennen (zwei Bögen), sonst meldet der Reiter einen Fehler.**
- Webseite: Seite „Aufstieg N → A“, „Klasse A“, KI-Fakten, llms.txt und Bestenliste sprechen jetzt vom eigenen Ziel „N → A“ statt von zwei Etappen; die zwei Etappen bleiben als Alternative genannt.

## Stand 487 (08.11.2026)

- Google Play: Der Produktionsantrag wurde am 08.11.2026 genehmigt, Dietmar hat 1167 (1.306.0, Stand 486) als erstes Produktions-Release eingereicht (Länder DE, AT, CH, LI, LU). Dietmar: „wir müssen das auch noch im Trainer und auf der Webseite eintragen, dass die App jetzt öffentlich und kostenlos genutzt werden kann.“
- Blatt „Mehr“ (PC-App und Handy-Browser): neuer Eintrag „Android-App – Kostenlos bei Google Play – für Handy und Tablet“, öffnet den Store-Eintrag (`play.google.com/store/apps/details?id=com.amateurfunktrainer.app`); das Play-Dreieck steht in den vier Google-Farben (Dietmar: „in der Original-Google-Farbe als Icon“). In der Android-App selbst wird der Eintrag nicht gezeigt. Dietmar: „Unter Einstellung möchte ich über einen Link einen Hinweis, dass es den Trainer für Android gibt.“
- Abschiedsfenster am PC („Trainer kostenlos herunterladen“): aus „Demnächst auch im Google Play Store“ wurde ein Link „Jetzt auch kostenlos im Google Play Store“.
- Webseite (eigene Lieferung `webseite-upload-2026-11-08b.zip`): Startseite mit drittem Knopf „Android-App · Google Play“ neben „Jetzt kostenlos üben“ und Hinweiskasten „Jetzt auch als Android-App bei Google Play“; Download-Seite mit Abschnitt Android berichtigt (statt „ab Mitte November, Testphase“) und Knopf „Bei Google Play laden“; KI-Fakten-Tabelle; geteilte Ergebnisseite mit zweitem Knopf „Android-App – kostenlos bei Google Play“ in gleicher Größe; Sitemap-Datum.
- Außerdem heute: acht neue Play-Store-Screenshots (1080 × 2140) aus dem Trainer Stand 486 (Startseite, Antwort, Hilfen, Erklärung, Prüfungsauswahl, laufende Prüfung, Vorlesen, Merkhilfe); Dietmar setzt sie im Store-Eintrag selbst ein.

## Stand 486 (08.11.2026)

- Dietmar (Bilder BE104/BE105, PC, Polar, Fragen-Stil Bunt): „richtig und falsch mit einem Glaseffekt dargestellt. Ich hätte das gerne in grün oder rot ohne dem Effekt. So in der Art wie auch beim Vorlesen.“ Bewertete Antworten waren in Polar/Bunt Glas (20 % Farbe, farbiger Rand, dazu der Farbverlauf nach dem Klick). Jetzt deckend in den DARC-Farben (grün #3bb583, rot #fe756c) mit dunkler Schrift und dunkel-durchscheinendem Buchstabenfeld – wie die gelbe Vorlese-Markierung. Haken und Kreuz bleiben, der Farbverlauf entfällt dort. Gilt für Text- und Bildantworten, Handy-App, PC-App und klassisch, Sachlich und Verspielt. Hell unverändert (dort war es schon deckend).

- Dietmar (Bilder NB201, NC301, NI101, PC, Verspielt): „die Lupe sieht zu groß aus. Das verdeckt das Bild.“ – „Die Größe von der Lupe ist gut und auch gut klickbar. Sie darf aber nicht auf, sondern neben dem Bild liegen.“ – „Wir müssen bei der Größe unterscheiden! Das Überlagern ist nur bei kleinen Bildern zu sehen.“ Bei kleinen Fragebildern (niedriger als etwa zweieinhalb Lupen oder schmaler als vier) steht die Lupe jetzt rechts neben dem Bild, senkrecht mittig; große Fragebilder (z. B. NF101) behalten die Lupe in der Ecke. Reicht rechts der Platz nicht, bleibt die Ecke. Die Lupen an den Bildantworten sind unverändert („Hier bitte nichts verändern“). Die Platzierung sitzt in einer gemeinsamen Funktion für PC, PC-App und Handy-App. Gemessen: NB201/NI101 ohne Überlappung in allen drei Ansichten, NF101 wie bisher.
- Dietmar: „Beim Vorlesen der Frage möchte ich … die Option mit Zeit vergrößern beim Vorlesen.“ Die Einstellung gab es seit Stand 429 („Bilder beim Vorlesen kurz vergrößern“, mit Sekundenzähler), aber die App-Fassung von vorleseFrage (Handy-App und PC-App) kannte das Fragebild nicht – vergrößert wurden dort nur Bildantworten, am klassischen PC auch die Frage. Jetzt wird das Fragebild nach dem Vorlesen der Frage in allen Ansichten groß gezeigt, die Dauer aus den Einstellungen gilt.

## Stand 485 (08.11.2026)

- Dietmar (Android-App, Sachlich, Prüfungssimulation): „da gab es einen dunklen Button mit dunkler Schrift, den habe ich nicht lesen können“. Gemeint ist „Prüfung starten“, solange noch kein Teil angekreuzt ist: In Polar war der ganze Knopf auf 60 % gedimmt (Schrift 4,9:1, im WebView dunkler), in Hell lag graue Schrift auf Sand (2,8:1). Jetzt bleibt der gesperrte Knopf voll sichtbar und nur gedämpft gefärbt: Polar helle Schrift auf dunklem Glas mit Rand (10,7:1), Hell dunkle Schrift auf hellem Grau (6,8:1). Mit gewähltem Teil unverändert. Gemessen in Handy-App, PC-App und klassisch, Sachlich und Verspielt. Alle anderen Knöpfe im Simulator-Ablauf (Auswahl, „Bist du bereit?“, laufende Prüfung, Zwischenbogen, Gesamtergebnis) nachgemessen: kein weiterer dunkel-auf-dunkel.
- Dietmar (Bild, Android-App, Sachlich Polar, Blatt „Neue Runde“): gewählter Prüfungsteil und gewählte Anzahl („Technik“, „50“) dunkelgrün auf dunkelgrau, nicht lesbar. Zwei Regeln bissen sich: Polar Sachlich gab dem gewählten Knopf den dunklen Grund #2C3648, die Handy-Sachlich-Regel die Schrift var(--s-auf-haupt), die in Polar dunkel ist (gedacht für den türkisen Grund). Jetzt helle Schrift auf dem dunklen Grund mit feinem Ring (10,3:1). PC-App und Hell waren richtig. Nachgemessen in Handy-App und PC-App, Sachlich und Verspielt, Hell und Polar, eckig und rund.
- Dietmar (Bild, PC, Polar, „Fragerunde abbrechen?“): „Zurück zur Hauptansicht. Müsste das Haus nicht weiss sein?“ Ja. Der Knopf ist am PC in Polar ein Glasknopf mit weißer Schrift, aber die Polar-Regel für den türkisen Knopf (`.btn-primary *` dunkel) färbte das Haus-Symbol dunkel. Symbole in den Glasknöpfen der Fenster jetzt weiß wie die Schrift (klassisch und PC-App, Verspielt und Sachlich). Am Handy bleibt der Knopf türkis mit dunkler Schrift und dunklem Symbol.

## Stand 484 (07.11.2026)

- Dietmar (Bilder BD317, VE308, Handy): „Bei verspielt wird ein rechteckiger Kasten angezeigt als Button.“ Der leere Kasten war der Formelblatt-Knopf: Eine Regel von Stand 467 (nur Symbol, kein Text) galt in jeder Runde statt nur im Simulator und zwang den beim Üben ausgeblendeten Knopf sichtbar – ohne Symbol, weil das nur im Simulator eine Größe hat. Betroffen war der Fragen-Stil Bunt, Hell wie Polar, Verspielt wie Sachlich. Jetzt gilt die Regel nur im Simulator; beim Üben bleiben Haken, Herz, Vorlesen, Zahnrad und Menü.
- Dietmar (Bild Formelsammlung, App, Polar): „oben rechts im Eck wieder zwei Buttons … Rund und Viereck“. Das Viereck war der schwebende Kopf des Formelfensters: Die Polar-Regel von Stand 450 (hellgrau mit Rand) schlug die Regel von 453 (durchsichtig). Jetzt nur noch das runde X.
- Dietmar (BE311, Handy): „Maja sagt komplett andere Zahlen.“ Antwort C stotterte die Zahlen (Spracherkennung, von Dietmar nachgehört). Dietmar hat Frage und alle vier Antworten neu aufgenommen; eingebaut als `N-fragen-k3.bin` und `N-antworten-k5.bin` mit Verzeichnissen k3/k5, Paketstand „07.11.2026 d“. Dazu in `_headers`: `sprache/pakete.json` wird nicht mehr 7 Tage zwischengespeichert (die Regel `/*.json` galt auch dort, deshalb sah der Trainer den neuen Paketstand nicht). Dietmar hat BE311 am Handy bestätigt.
- Android-App (`StartFunki.java`, eigener Bau): „Startbild in Sachlich das gleiche wie bei Verspielt.“ Im Stil Sachlich zeigte die App das App-Symbol als rohes Quadrat mit abgeschnittener Maja; jetzt in beiden Stilen Maja im Weltraum mit Ladebalken.

## Stand 483 (07.11.2026)

- **Maja liest jede Antwort mit ihrer eigenen Aufnahme.** Dietmar: „Maja liest falsch vor. Zu 2,7 kΩ sagt sie bei der Frage NC106 27 Kilo Ohm.“ Ursache im Trainer, nicht in der Aufnahme: Die Antwort-Aufnahme wurde über einen gekürzten Vergleichstext gesucht (nur Kleinbuchstaben und Ziffern, höchstens 60 Zeichen). „2,7 kΩ“ und „27 kΩ“ ergaben beide „27k“, Hochzahlen und Rechenzeichen fielen weg („42 ⋅ 10⁻³ A“ = „42 ⋅ 10³ A“), lange Antworten mit gleichem Anfang sahen gleich aus – genommen wurde die erste passende. Betroffen waren 141 Antworten in 94 Fragen (N, E und A; z. B. EA109: B, C und D klangen wie A). Jetzt sucht der Trainer über die Nummer der Antwort im Katalog, der Text ist nur noch Gegenprobe. Geprüft: alle 1750 Fragen, jede Antwort mit Text bekommt ihre eigene Aufnahme. Majas Aufnahmen selbst sind unverändert.

## Stand 482 (07.11.2026)

- **Funk-Effekt nach der Frage kommt wieder – in App und PC-App.** Dietmar: „Funk-Effekt nach der Frage … Wenn Maja am Desktop und in der App vorliest, kommt das nicht. Ist das defekt?“ – „Habe es unter ‚Verspielt‘ in der App und am Desktop getestet. Es kommt leider nichts.“ Ja, defekt: Die App und die PC-App lesen mit einer eigenen Fassung von `vorleseFrage()`, und der fehlte die Marke für den Roger-Beep – er kam dort nie, mit keiner Stimme. Jetzt kommt er nach der Frage (nicht nach den Antworten), nur im Stil Verspielt und nur, wenn eingeschaltet. In der klassischen PC-Ansicht gibt es den Stil Verspielt nicht; dort bleibt er aus.

## Stand 481 (07.11.2026)

Dietmar zum Vergleichsbild und zu den weiteren Vorschlägen: „1 - 5 bitte einbauen.“

- **Polar: gedämpfte Schrift besser lesbar (Prüfbericht Befund 3).** Nebentexte wie „bis sie sitzen“, „von 10“, der Kasten „Prüfungsreife“, die Reiter der Einstellungen, die Seitenleiste „Auswertung“ und die Zähler „(0/195)“ lagen bei 3,3–4,9:1. Die vier blassen Farbtöne in Polar sind heller (z. B. `#AEB8D3` → `#CFD8EE`), jetzt 4,7–6,5:1. Nach dem Bau nachgemessen und nachgebessert: rote Zähler „0 / 59“ in der Statistik (4,0 → 5,2:1) und Titel „Prüfungsreife“ (4,0 → 5,0:1). Hell unverändert.
- **Kachel „Wann ist deine Prüfung?“ (Befund 4).** Dunkleres Orange und dunklerer Chip „Termin eintragen“: 2,8–3,5:1 → 5,7–8,8:1, in Hell und Polar. Das Wort „TERMIN“ im Symbol lag auf einem weißen Schleier (3,5:1), jetzt 7,5:1. Nur im Stil Verspielt – Sachlich hat eine eigene helle Kachel mit dunkler Schrift und bleibt, wie sie war (eine erste Fassung hatte sie mitgefärbt, beim Nachmessen 1,2:1 – vor der Lieferung behoben).
- **Hell: Link „50 Ohm – …“ unter der Frage (Befund 6).** `#0077B6` statt Cyan: 2,55:1 → 4,87:1. Polar unverändert.
- **Polar: Eingabefelder am klassischen PC (Befund 8).** Platzhalter („z. B. DL1ABC“, „Suche: NC404 oder DX“) 2,0–2,7:1 → 5,1–6,2:1, Feldrand 1,5–2,2:1 → 3,5–5,3:1.
- **Handy-App: kleinere Lücke über dem Fußtext.** Dietmar (Bild vom Handy): Zwischen den Werkzeug-Kacheln und „Fragenkatalog der Bundesnetzagentur …“ war eine Lücke – „bitte ein paar Pixel weiter runter.“ In Version 2.433 rund 60 px, seit Stand 480 rund 30 px, jetzt rund 20 px. PC-Ansichten unverändert.
- **Einstellungen: Reiter „Energie“ heißt jetzt „Leistung“.** Dietmar: „Den Reiter Energie möchte ich umbenennen in Leistung.“ Inhalt unverändert (Energiesparmodus des Handys, Ruhiger Modus, Zwischenspeicher); gespeicherte Einstellungen bleiben.
- **Funkwellen auf der blauen Startkarte** (Dietmar: „Ich möchte das standardmäßig aus haben.“): stehen seit Stand 436 fest still, in jeder Einstellung. Auf dem Handy mit App-Version 2.433 laufen sie noch – das ändert sich mit dem nächsten App-Bau.
- **Auto-Weiter: Zeitlimit beim Vorlesen.** Dietmar: „Zeitlimit für Auto-Weiter am klassischen PC, falls eine Aufnahme hängen bleibt.“ Die Uhr wartet aufs Vorlesen höchstens 30 Sekunden und zählt dann weiter. In der App gilt wie bisher deren eigenes Netz.

## Stand 480 (07.11.2026)

Dietmar: „Ja, mach Stand 480 mit Befund 1 und 2 (Gruppenraum-Knöpfe im klassischen PC in Hell; autoWeiterSpricht() am klassischen PC). Nimm in denselben Stand das neue Maja-Paket N auf.“

- **Gruppenraum, klassischer PC, Hell: Knöpfe wieder lesbar (Prüfbericht Befund 1).** „Schließen“, „Raum erstellen“, „Jetzt starten“ und „Mitmachen“ standen weiß auf weiß (1,0:1). Ursache: Die Glasknöpfe von Arktis machen den Grund weiß, setzen aber keine Schrift; `.btn-reset` und `.btn-primary` behielten Weiß. Jetzt dunkle Schrift wie die anderen Glasknöpfe, „Schließen“ wieder grau mit weißer Schrift. Polar und die App unverändert.
- **Klassischer PC: Auto-Weiter wartet wieder, solange Maja oder Piper vorliest (Prüfbericht Befund 2).** Die Uhr blätterte nach der eingestellten Zeit um und schnitt die Stimme ab, obwohl die Einstellung „Solange vorgelesen wird, steht die Uhr“ verspricht. Ursache: Die Abfrage suchte `window.ttsQueueActive` und `window.currentTtsAudio` – beide gibt es nur als `let`-Variablen, nie auf `window`. Jetzt wie in der App: Die Uhr wartet auf die laufenden Aufnahmen und die Browser-Stimme. App und PC-App unverändert.
- **Majas Paket N mit Nachaufnahmen.** Neu aufgenommen: Fragen VC124, BE104, BE110, BE306, BE308, BE309, BE310, BE311; Antworten BB107-1/-4, BB110-1/-2/-4, BE104-1/-3/-4, NF111-1, VD721-1 bis -4, VE301-1/-3. Neue Dateinamen (k2), damit kein alter Zwischenspeicher greift. Weiter 21 Dateien in `sprache/`.

## Stand 479 (07.11.2026)

- **Hell, Fragen-Stil Navy, Petrol und Schlicht: der Vorlesen-Knopf ist hell wie die anderen.** Dietmar (Bild, klassische PC-Ansicht): „Der Button rechts oben ist in Arktis bei Sachlich noch immer dunkel. Das müssen wir ändern. Ich vermute, dass es in den Einstellungen bei Navy liegt.“ Die Korrektur aus Stand 477 galt nur beim Fragen-Stil Bunt. Jetzt gilt sie bei allen Fragen-Stilen und in allen Ansichten (Handy-App, PC-App, klassischer PC): hellgrau `#eef2f9`, Schrift `#0f2745`, wie Taschenrechner und Formelblatt. Polar (dunkel) bleibt unverändert.

## Stand 478 (07.11.2026)

- **Neu gebaut für das Web, damit der Vorlesen-Knopf sichtbar ist.** Dietmar (Bild, Desktop über den Link): „Bei Arktis (Heller Modus) unter Navy ist der Button schlecht erkennbar, da er die gleiche Farbe wie der Hintergrund nutzt. Wir müssen ihn farblich so anpassen, dass er zu den anderen dazu passt.“ Die Anpassung steht seit Stand 477 im Code (hellgrau wie Taschenrechner); im Web war noch der alte Stand. Dieser Stand enthält sie und bekommt eine neue Nummer, damit der Update-Vergleich greift. Gemessen in der klassischen PC-Ansicht: Knopf `#eef2f9`, Schrift `#0f2745`.

## Stand 477 (07.11.2026)

- **Vorlesen in Polar wie in Arktis.** Dietmar (Video): „Ich möchte Vorlesen wie in Arktis.“ In Polar hatte die vorgelesene Antwort einen Rahmen und das gesprochene Wort war unterstrichen. Jetzt: Antwort voll hellgelb mit dunkler Schrift, dunkelblauer Buchstabe, das gesprochene Wort nur orange. Kein Rahmen, keine Unterstreichung.

- **Hell mit Navy-Frage: der Vorlesen-Knopf hat wieder einen sichtbaren Kasten.** Dietmar (Bild): Der Knopf war navy auf der navyfarbenen Fragetafel, der Kasten war nicht zu sehen. Jetzt hell wie Taschenrechner und die anderen Knöpfe daneben, auch bei „Stop“.

## Stand 476 (07.11.2026)

- **Verlauf: Richtige und Falsche sind sichtbar.** Dietmar (Bild Verlauf, Rückmeldung einer Testerin: „Meine richtigen sind weg … die muss ich doch auch nacharbeiten“): Bei 25 von 25 war das Fenster leer. Der Trainer schreibt jetzt auch die richtig beantworteten Fragen mit (`r`). Im Fenster: aufklappbarer Abschnitt „Richtig (n)“ mit allen Antworten (grün, „Deine Antwort · richtig“), bei 0 Fehlern gleich offen, dazu der Knopf „Richtige noch einmal üben“. Ältere Runden haben die Richtigen nicht gespeichert; dort steht ein Hinweis.

## Stand 475 (06.11.2026)

- **Klassische PC-Ansicht: alle Schließen-Kreuze sind jetzt echte Kreise.** Dietmar (Bild Auswertung): „Rund (Kreis) ist was anderes. Das ist ein Ei oder Oval.“ Gemessen am PC: Statistik 35,8 × 44, Gruppenraum 30,6 × 33. Gleich breit wie hoch (36 Punkte), Rundung 50 %. In der App (Handy und PC-App) war das seit Stand 470/471 schon so.

## Stand 474 (06.11.2026)

- **Am PC: „Bist du bereit?“ schneidet nicht mehr unten ab.** Dietmar (Bild): „Es schneidet unten ab!“ und „Lernpfad juckt mich eh 0 die Bohne … passe das andere lieber in der Größe an.“ Der Lernpfad steht am PC nicht mehr auf der Startseite (am Handy bleibt er). „Bist du bereit?“ nimmt den frei gewordenen Platz: Zehner-Kasten, Punkte je Teil mit Balken und die Ansage darunter.

## Stand 473 (06.11.2026)

- **„Bist du bereit?“ rechnet jetzt wie die Prüfungsreife.** Dietmar (Bild der App neben der PC-Ansicht): „Das am PC ist besser als in der App.“ Die Karte zeigt oben „X von 10 Prüfungen bestanden“ mit Balken, je Teil „23 von 25 Punkten · Grenze 19“ (Balken mit Strich an der Bestehensgrenze, Wort sitzt / knapp / zu wenig) und darunter die Ansage („Du wärst durch.“ / „Heute würdest du an Betrieb scheitern.“). Fehlen in einem Teil noch Antworten, bleibt die alte Anzeige aus den letzten Prüfungen.

## Stand 472 (06.11.2026)

- **„Bist du bereit?“ nennt jetzt auch „X von 10 Prüfungen bestanden“.** Dietmar: „Bist du bereit sagt nicht, von wievielen Prüfungen ich von 10 schaffe.“ Die Zeile steht über dem Hinweissatz und rechnet wie die Prüfungsreife (2000 Durchgänge, Simulator-Ergebnisse zählen mit). Fehlen noch Antworten in einem Teil, steht dort, in welchem.
- **Prüfungsreife in der App wie am PC.** Dietmar: „Das am PC ist besser als in der App. Kannst das so einbauen?“ Je Teil eine Zeile (Name, Balken, „23 von 25“), statt untereinander; die lange Erklärung unter dem Zehner-Kasten entfällt in der App.

## Stand 471 (06.11.2026)
- App (Sachlich und Verspielt): Alle Schließen-Kreuze in den Fenstern sind jetzt gleich breit wie hoch (40 Punkte) und in der Form „rund“ ein echter Kreis. Vorher waren z. B. das X in der Statistik (33 × 40), in den Sprach-Einstellungen und im Gruppenraum (28 × 30) oval, andere nur ein schlichtes Kreuz ohne Form.

## Stand 470 (06.11.2026)
- App, Stil Sachlich: Die Zwischenzeilen „Fortschritt“, „Lehrgang“, „Werkzeuge“ und das Werkzeug-Gitter hatten einen Glas-Rahmen wie eine Karte; er ist weg.

## Stand 469 (06.11.2026)
- Formelblatt in der App: Der runde Schließen-Knopf verdeckte oben rechts den Weiter-Pfeil (sah aus wie ein zweites, eckiges X). Die Blätter-Leiste lässt jetzt rechts Platz, beide Knöpfe sind sichtbar und unterscheidbar.
- App-Startseite: Die breiten leeren Streifen über dem Katalog-Hinweis und unter „Version …“ (vor der unteren Leiste) sind schmaler, es wird weniger Platz verschenkt.
- App: Die Leiste oben ist im hellen Stil (auch Sachlich) voll deckend, der Hintergrund schimmert nicht mehr durch.
- Ergebnisseite: Der Knopf „Prüfungszettel" ist entfernt (der Zettel steht im Ergebnisbild); „Startseite" steht dafür neben „Nochmal Simulator".

## Stand 468 (06.11.2026)
- Prüfungsreife: Die echten Ergebnisse der Prüfungssimulationen (je Teil die letzten bis zu 10) rechnen jetzt mit. Wer jede Simulation besteht, bleibt nicht mehr bei „21 von 25 / 9 von 10 Prüfungen“ hängen, nur weil viele Fragen noch nie drankamen; wer oft durchfällt, wird entsprechend vorsichtiger eingestuft.
- App: Der Kasten „Antwort hervorheben" (Farbe, Rand, sanftes Aufleuchten, Vorschau zum Antippen) ist unter Einstellungen → Anpassen wieder da; er war seit der Aufräum-Runde für die App (Stand 418) ausgeblendet.

## Stand 467 (06.11.2026)
- Simulator am Handy: Der Formelblatt-Knopf ist jetzt wie der Rechner ein runder Knopf nur mit Symbol; der Text „Formelblatt" lief über den Knopf hinaus.
- An der Frage steht „Klasse N" nicht mehr; der Hinweis erscheint nur noch, wenn eine Frage aus einer höheren Klasse stammt.
- Einstellungen: Der Reiter „Bestenliste" sitzt jetzt direkt rechts neben „Vorlesen".

## Stand 466 (06.11.2026)
- "Ergebnis teilen": Der Link wird jetzt bei jedem Klick automatisch in die Zwischenablage kopiert (schon im Klick gestartet, damit Browser es erlauben; der kurze /e/-Link wird nachgeliefert). PC: Hinweis "Link kopiert" und fertig, nur noch Strg+V. Handy: grüner Hinweis "Link kopiert" und danach wie bisher das Teilen-Fenster.

## Stand 465 (06.11.2026)
- Formelblatt: Eine Griffleiste mit Punkten oberhalb des PDFs verschiebt das ganze Blatt mit gedrückter linker Maustaste (das PDF bleibt ein PDF). Das alte Symbol rechts oben ist entfernt; beim Ziehen reagiert das PDF nicht dazwischen.

## Stand 464 (06.11.2026)

- Vorgelesene und angefahrene Antwort im Dunkeln (Polar, Arktis …): Statt vollem, grellem Gelb mit orangeroter Wortmarke jetzt dunkles Bernstein mit goldenem Rand, heller Schrift und goldenem Buchstaben; das gesprochene Wort ist golden hinterlegt und unterstrichen. Das ganze Feld bleibt hervorgehoben, blendet aber nicht mehr.

## Stand 463 (06.11.2026)

- Online-Fassung aufgeräumt (Dietmar: „Ist da noch mehr so altes Zeug drin?“): In den Einstellungen sind die Reiter Update, Wartung, Kursauswertung und Lerncoach sowie die Kästen Profilbild und Chat im Reiter Allgemein ausgeblendet. Sie gehören zum Laptop-Server (GitHub-Update, Hilfsprogramme, Gruppenraum) und zeigten online nur Fehlermeldungen wie „Der Trainer läuft vielleicht nicht mehr (HTTP 404)“. Der Blätter-Stand nennt keine Datei auf dem Rechner mehr. Am Trainer-PC und in der PC-Fassung bleibt alles.

## Stand 462 (06.11.2026)

- Ergebnis teilen: Der Link zeigt bei Facebook, WhatsApp & Co. jetzt das fertige Ergebnisbild (Stempel, Antwortbogen, Datum, Zeit, Kreuze) und den Titel „Probeprüfung bestanden (22/25)“. Vorher stand das Ergebnis hinter dem „#“, das die Dienste nie sehen, und es kam nur „Geteiltes Ergebnis“ ohne Bild. Beim Teilen legt der Trainer das Bild (JPEG, 1200 × 630) über einen kleinen Cloudflare-Worker (`ergebnis-worker.js`, Speicher KV, 90 Tage) ab und teilt den kurzen Link `/e/<id>`. Klappt das nicht (offline, Worker nicht eingerichtet), bleibt der bisherige Link.
- Support-Seite (`support.html`) neu geschrieben: Sie behauptete noch, der Trainer laufe auf einem privaten Rechner, der nicht immer an sei, und beschrieb den alten Laptop-Server (Gruppenraum, Besucherliste, Zutrittsanfragen, „gerade nicht online“). Jetzt steht dort, dass er bei Cloudflare rund um die Uhr läuft; die Datenschutz-Kurzfassung verweist auf die Datenschutzerklärung der Webseite.

## Stand 461 (06.11.2026)

- Merkliste (dunkel, Polar): Die Herzen gemerkter Fragen sind wieder rot. Eine Polar-Regel für alle Knöpfe in Fenstern hatte das Rot überdeckt.

## Stand 460 (06.11.2026)

- Handy und Android-App: Die neue Anordnung der Bildantworten (Buchstabe oben links, schmale Zeichnung) gilt nur noch am PC (ab 900 Punkten Breite). Am Handy war die Zeichnung dadurch viel zu klein geworden (77 statt 157 Punkte breit); dort ist es wieder wie vorher, nur mit abgedunkeltem Bildfeld.

## Stand 459 (06.11.2026)

- Warmton der großen Bilder dezenter: neuer Standard 5000 K (wenig Farbe). 4500 K, 3800 K, 3000 K und Aus bleiben unter Nachteilsausgleich → Bilder vergrößern wählbar.
- Lupe am Bild in der Frage (z. B. NE207): jetzt auch in der App-Ansicht am PC, nicht nur in der klassischen Ansicht.

## Stand 458 (06.11.2026)

- Bildantworten (Entwurf C): Der Buchstabe sitzt als Marke oben links im Feld. Das Bild ist nur so breit wie die Zeichnung, die Zeichnungen fallen dadurch größer aus (auf dem Testschirm 131 statt 90 Punkte hoch), die Lupe ist kleiner. Die automatische Anpassung an die Fensterhöhe bleibt.

## Stand 457 (06.11.2026)

- Bildantworten: Weiß bleibt nur die Zeichnung selbst; der Rest des Bildfeldes ist abgedunkelt (hell: grau, dunkel: dunkelblau). Das Feld bleibt so groß wie bisher, Hover und Markierung beim Vorlesen gelten weiter für das ganze Feld.

## Stand 456 (06.11.2026)

- Frage mit Bild (z. B. NE207): Am Bild in der Frage sitzt jetzt die Lupe, wie bei den Antworten.
- Bilder, die beim Vorlesen automatisch groß erscheinen, folgen jetzt dem Nachteilsausgleich („Stärker vergrößern“).
- Blaulichtfilter für große Bilder: Das vergrößerte weiße Bild wird warm getönt wie Licht mit 3800 K. Einstellbar unter Nachteilsausgleich → Bilder vergrößern: Aus, 4500 K, 3800 K (Standard), 3000 K. Gilt für Mouseover, Lupe und den Vorlese-Zoom. Das sanfte Aufhellen beim Öffnen bleibt.

## Stand 455 (06.11.2026)

- Bilder vergrößern am PC: Der Nachteilsausgleich („Stärker vergrößern“) gilt jetzt auch beim Darüberfahren mit der Maus, nicht nur beim Klick auf die Lupe. Ohne Haken bleibt es bei der bisherigen kleinen Vergrößerung. Die Hinweistexte in den Einstellungen sind angepasst.

## Stand 454 (06.11.2026)

- Prüfungssimulator: mehr Abwechslung. Die 25 Fragen verteilen sich wie im echten Bogen anteilig auf die Kapitel (VA…VE, BA…BG, NA…NK), und der Trainer merkt sich, was schon dran war (nur auf diesem Gerät). Zuerst kommen Fragen, die noch nie oder am längsten nicht gestellt wurden; erst wenn alle einmal dran waren, beginnt die Runde von vorn. Im Startfenster steht, wie viele noch nie gestellt wurden.
- Vergrößerte Bilder (Lupe und Klick) werden in etwa einer Sekunde sanft von gedämpft zu normal hell.
- Formelblatt/Hilfsmittel: Fenster ist ein Blatt Papier ohne Kopfleiste und ohne Fußtext; Schließen (X), Verschieben und „Größer“ liegen auf dem Blatt, Blättern als kleine Leiste unten.

## Stand 452 (06.11.2026)

- Formelblatt und Bandplan: Der Hintergrund wird beim Öffnen kaum noch abgedunkelt, die Frage dahinter bleibt gut lesbar (dunkel und hell).

## Stand 451 (06.11.2026)

- Teilen-Bild: Querformat 1200 × 630 (Facebook-Linkbild 1,91 : 1) – links der Antwortbogen mit Stempel, rechts eine schmale Ergebnisleiste mit Gesamtpunkten und den Teilen. In der Vorschau füllt es die ganze Breite.
- Ergebnis nach der Prüfungssimulation: Reihenfolge Bild, Knöpfe, Fehler zum Nachlesen, Bestenliste. Pokal und die drei Kästen oben entfallen (steht im Bild). Eine Zeile unter dem Bild nennt „Bestanden / Nicht bestanden“. Im Gruppenraum bleibt alles wie vorher.
- „Nochmal Simulator“ und „Hauptmenü“: hell, rechteckig mit runden Ecken, zwei gleich breite Knöpfe über die ganze Breite wie „Eintragen / Nein, danke“.
- Fehler zum Nachlesen: bleiben aufklappbar, jetzt mit Pfeil.

## Stand 450 (06.11.2026)

- Hilfsmittel-Fenster (Formelsammlung, Bandplan und die anderen Blätter): Fenster breiter, das Blatt wird rund ein Viertel größer. Kopf und Fuß sind im dunklen Stil Lichtgrau statt Polar-Blau. Der Schließen-Knopf X ist ein runder Kreis.
- Prüfungssimulation: Der Zettel „Information nach der Prüfungssimulation“ springt nach dem Gesamtergebnis nicht mehr über das Bild. Gezählt wird weiter, der Zettel steht unter „Dein Prüfungszettel“ und auf der Ergebnisseite als Knopf, wo es ihn gibt.

## Stand 449 (06.11.2026)

- Bestenliste: Der Knopf „Bestenliste ansehen“ nach dem Eintragen füllt die ganze Breite, Zeichen und Text stehen nebeneinander.
- Prüfungssimulation: Der Kasten „BNetzA: ≥19 bestanden, 17-18 Grauzone, <17 nicht bestanden.“ unter dem Gesamtergebnis ist weg. Die Hinweise bei nur einem Teil oder bei knappen Teilen bleiben.

## Stand 448 (06.11.2026)

- Prüfungssimulation: Wer nach einem Teil aufhört (zum Beispiel nach Betrieb), kann beim nächsten Mal mit den übrigen Teilen weitermachen (Vorschriften, dann Technik). Das Fenster zeigt oben „Weiter mit …“ oder „Lieber ganz neu beginnen“. Das Gesamtergebnis zählt am Ende alle drei Teile. Gilt nur für Klasse N und Direkteinstieg Klasse E, nicht im Gruppenraum; gemerkt wird 30 Tage.

## Stand 447 (06.11.2026)

- Dunkel (Polar): Zeichnungen und Bildantworten sind wieder weiß mit schwarzer Zeichnung (kein Negativ mehr), auch beim Vergrößern und in der Android-App.

## Stand 446 (06.11.2026)

- Prüfungssimulation: Formelblatt und Taschenrechner sind immer da, auch am Handy, ohne dass die Frage dazu passt.
- Nach jedem Teil (Vorschriften, Betrieb, Technik) erscheint ein Prüfungsbogen im Polar-Stil: Zeichen des Teils, Stempel (Bestanden, Grauzone, Nicht bestanden), 25 Felder grün/rot, Zeit, Hinweis und Karte für den nächsten Teil.

## [1.305.0]

- **Kopfzeile in der Runde in einer Zeile (Stand 445):** Dietmar: „Die Aufteilung der Buttons oben ist nicht gut. … Version, Klasse und Ziel wählen muss raus.“ In einer Prüfungs-/Übungsrunde (klassische Ansicht, große Anzeige) rutschten Uhr und Knöpfe in eine zweite Zeile. Jetzt entfallen dort Version, Klassen-Anzeige und „Ziel wählen“; links steht nur der Name, rechts Uhr und Knöpfe – in einer Zeile (geprüft bei 1100 bis 1881 Pixel Breite).

- **Einstellungen → Vorlesen wieder in Ordnung (Stand 444):** Dietmar: „Das sieht schrecklich aus.“ Beim Einbau von „Antworten vorlesen“ (Stand 442/443) war durch einen Fehler von mir ein Stück der Seite verloren gegangen: Klang, „Probe hören“, „Stimmen hinzufügen“ und die Überschrift „Fragen und Antworten“ fehlten, und die Haken standen nebeneinander. Alles ist wieder da, die Haken stehen untereinander; „Antworten vorlesen“ steht im Kasten „Fragen und Antworten“. Stand 442 und 443 bitte nicht mehr benutzen.

- **Gewählte Antwort bleibt orange, vorgelesene Antwort kräftig gelb (Stand 443):** Dietmar (Video): „Dass es beim Anklicken einer Frage so dunkel wird, gefällt mir nicht. Ich möchte zusätzlich beim Vorlesen ein kräftiges Gelb.“ Im dunklen Polar wurde die gewählte Antwort unter der Maus dunkelblau mit schwarzer Schrift (kaum lesbar); jetzt bleibt sie orange. Die gerade vorgelesene Antwort leuchtet im Dunkeln kräftig gelb mit dunkler Schrift; das gesprochene Wort (Mitlesen) erscheint darauf in einem dunklen Ton der gewählten Farbe (bei Gelb dunkelbraun).

- **Mitlesen auch am PC, „Nur die Frage vorlesen“, Knopf im Prüfungssimulator (Stand 442):** Dietmar: „Bei Mitlesen passiert nichts, wenn ich die Farbe ändere.“ – Am PC wurde in Frage und Antworten gar kein Wort markiert (nur in der Erklärung); jetzt bekommt das gesprochene Wort auch dort die gewählte Farbe (An/Aus und Farbe unter Einstellungen → Vorlesen → Mitlesen). Neu am PC: eigener Haken „Antworten vorlesen“ (Dietmar: „Ich möchte, dass die Antworten ein- und ausschaltbar sind“): mit Haken Frage und alle Antworten, ohne Haken nur die Frage – unabhängig von „Antwort unter der Maus vorlesen“. „Prüfung starten“ im Prüfungssimulator war im dunklen Polar fast schwarz; jetzt grün-türkis wie „Start“.

- **Probe nach „Klang“ spricht Maja (Stand 441):** Dietmar: „Thorsten redet nur bei Klang.“ Beim Umstellen von Klang kam die Probe noch von Thorsten; jetzt wie bei der Geschwindigkeit: Liest Maja, spricht auch diese Probe Maja, sonst der Probesatz der gewählten Stimme. Hinweis: Der Klang (ruhig, normal, lebhaft) wirkt nur auf die Computerstimmen, nicht auf Majas Aufnahmen.

- **„Probe hören“ spricht Maja (Stand 440):** Dietmar: „Bei Probehören, liest Thorsten vor.“ – Gewünscht: Maja. Im Reiter Vorlesen spricht der Knopf jetzt mit Majas Stimme, wenn das Sprachpaket an ist (eine Frage aus dem Paket im eingestellten Tempo, wie bei der Probe nach dem Umstellen der Geschwindigkeit). Ohne Maja-Paket bleibt es beim Probesatz der gewählten Stimme.

- **Einstellungen-Fenster in einer Runde genauso groß wie über der Hauptansicht (Stand 439):** Dietmar (drei Bilder): „Wenn ich über die Prüfungssimulation zu Einstellungen gehe, ist das Fenster für Einstellungen in die Breite gezogen. Das gleiche auch bei Start Üben in einer anderen Größe.“ Ursache: In einer Runde rechnet die Anzeige-Automatik größer (Breite/1520, Höhe/820) als in der Hauptansicht, und das Fenster wuchs mit. Jetzt wird es beim Öffnen auf die Größe der Hauptansicht zurückgerechnet (am PC, bei „Automatisch“). Gemessen bei 1366×768, 1600×900 und 1920×1080: Breite und Höhe in Hauptansicht und Runde gleich.

- **Reiter „Bestenliste“ in den Einstellungen (Stand 437, Stand 438):** Dietmar (Bild der Einstellungen am PC): „Möchte hier auch einen Reiter“ und, nach dem ersten Stand mit Knopf: „Hätten wir das 2. Fenster nicht mit einbauen können?“ Neuer Reiter zwischen Lernstand und Vor der Prüfung; die Liste steht jetzt direkt darin (Ziele N, E, N → E, E → A, Monate, Plätze, Mein Eintrag mit Name ändern und Austragen), darunter der Datenschutz-Hinweis. Gilt am PC und in der App; das bekannte Fenster bleibt für die Ergebnisseite und „Mehr“. Im dunklen Stil ist das gewählte Ziel jetzt grün hervorgehoben (vorher kaum zu sehen). Der Hilfetext des Einstellungen-Knopfes nennt jetzt auch Energie, Lernstand und Bestenliste.

- **Ergebnisseite am PC neu, in zwei Spalten (Stand 436):** Dietmar: „Für den PC ist das nichts. Das müssen wir ändern!“ Gleiche Gestaltung wie in der App, am PC in zwei Spalten: links das Bild mit dem Zettel, das Ergebnis, die Chips und „Ergebnis teilen“ / „Fehler üben“; rechts die 25 Fragen (aufgeklappt, mit Fehlerliste) und die Knöpfe Prüfungszettel und Startseite. Folgt dem Stil: hell bei hell, dunkel bei Polar. In einem schmalen Fenster (unter 900 px) steht alles in einer Spalte.
- **Lernfortschritt in Polar wieder grün (Stand 436):** Dietmar: „Bei Polar am Desktop ist der Lernfortschritt schwarz geworden. Baue ihn auf Grün mit Farbverlauf um.“ Die Füllung des Balkens hatte dieselbe fast schwarze Farbe wie die Leiste dahinter; jetzt Grün mit Verlauf.

- **Fortschrittsbalken hell und dunkel gleich (Stand 436):** Dietmar: „Der Strich ist in der dunklen Version zu kurz“, dann: „5 Pixel bei hell und 5 Pixel bei dunkel, und die graue Linie darunter muss auch dabei sein.“ Der türkisfarbene Balken reicht in beiden Modi von Rand zu Rand, ist je 5 px dick und hat darunter dieselbe feine Linie (hell: grau, dunkel: ein helles Blaugrau).

- **Ergebnisseite: Bild mit dem Zettel schließt oben nahtlos an (Stand 436):** Dietmar: „Dann würde das oben nahtlos ausschauen und nicht so abgeschnitten.“ Der Spalt unter dem Kopfstreifen ist weg, das Bild reicht randlos bis an den Streifen, und die Seite beginnt in der Farbe der Bild-Unterkante. Unten ist der Kartenrand des Teilen-Bildes (Rundung, Schatten, zweite Umrandung) abgeschnitten, das Bild geht ohne Linie in die Seite über.

- **Ergebnisseite füllt das ganze Fenster (Stand 436):** Dietmar: „Ein ganzes Bild ohne Hintergrund, ohne Schatten, das das ganze Fenster abdeckt.“ Helle Seite randlos unter dem Kopfstreifen der App, auch bei dunkler App; ohne Rahmen, ohne Schatten, ohne dunklen Streifen darunter. Der Modus „eckig“ machte vorher auch Kästen und Knöpfe eckig; auf dieser Seite sind sie wieder rund. Vom Teilen-Bild wird nur die Karte gezeigt, ohne hellen Rand.

- **Ergebnisseite füllt die ganze Fläche (Stand 436):** Dietmar: „Nicht mit einem schwarzen Loch unten dran und einem dunkelblauen Rahmen.“ Die helle Seite reicht jetzt randlos bis an die Kanten und bis ganz nach unten, auch bei dunkler App; nur der Kopfstreifen der App bleibt (dunkel: blau, hell: weiß).

- **Animationen abschaltbar, auch Majas Bewegtbild:** Im Reiter Energie heißt der Schalter jetzt „Animationen aus (Ruhiger Modus)“ (Automatisch / Immer an / Immer aus). Bisher liefen Majas Bilder „steht“ und „winkt“ im ruhigen Modus trotzdem weiter, weil sie selbst animierte WebP sind (5 und 35 Bilder). Jetzt zeigt Maja dort echte Standbilder, sofort beim Umschalten. Mit „Immer an“ steht die ganze App still; das hilft auch bei der Fehlersuche (Flackern).
- **Weichzeichner und Schatten an den Puff-Wölkchen und der Schneeflocke entfernt (Stand 436).** Dietmar: „Entfernen.“ Die drei kleinen Wölkchen am Maskottchen haben keinen Weichzeichner mehr, die Schneeflocke an Maja keinen Schlagschatten. Ist Maja eingefroren, leuchtet die Flocke weiter, jetzt mit einem einfachen hellen Schein.
- **Schlagschatten am Stern bei „Deine Stufen“ entfernt (Stand 436).** Dietmar: „Entferne auch hier den Schlagschatten.“ Der Stern wackelt weiter, nur ohne Schatten, den das Handy bei jeder Bewegung neu berechnen musste.
- **Majas Schlagschatten entfernt (Stand 436).** Dietmar: „Entferne den Schlagschatten.“ Majas Bilder (das Winken hat 35 Einzelbilder) trugen einen weichen Schatten, den das Handy bei jedem Bild neu berechnen musste – der wahrscheinlichste Grund für das Blinken der Startseite. Maja sieht sonst unverändert aus.
- **Neue Ergebnisseite in der App – helle Seite, auch bei dunkler App (Stand 436).** Dietmar: „Dieses Fenster zum Schluss finde ich wahnsinnig schrecklich“ (zu viele Kästen, zu dunkel und kantig, das Bild mit dem Antwortbogen fehlt); nach mehreren Entwürfen: „Genau dieses helle Bild – in hell und in dunkel.“ Nach Lernrunde und 25er-Prüfung steht unter dem blauen Streifen „Ergebnis“ oben das Teilen-Bild (Siegel, Antwortbogen), darunter ein Satz („Geschafft – 25 von 25“) mit drei kleinen Chips (XP, Serie, Fehler), dann „Ergebnis teilen“ und „Fehler üben“. Stufe und „Deine 25 Fragen“ sind eingeklappt, die falschen Fragen stehen in „Deine 25 Fragen“ unter dem Raster. Unten stehen „Prüfungszettel“ und „Startseite“ als zwei hervorgehobene Knöpfe nebeneinander. Die Seite ist immer hell; der blaue Streifen oben bleibt auch im Dunkelmodus. Betrifft den Stil Verspielt in der App; Sachlich und der Browser behalten die bisherige Seite.
- **Startseite blinkt nicht mehr: die Funkwellen stehen still (Stand 436).** Dietmar, zwei Videos (Stand 433): „Nach dem normalen Lernen und der Startseite ist es genau das Gleiche, es blinkt.“ Alle 3 Sekunden wurde die große Karte und die Tagesziel-Karte für einen Augenblick weiß – auch ohne Simulation. Die wandernden Wellen in der Startkarte malen den Farbverlauf der ganzen Karte ständig neu; das war schon am 25.10. der Verdacht, damals nur gedrosselt. Jetzt bleibt das Ringmuster stehen. Maja und Funki bewegen sich weiter.
- **Prüfungssimulation: Hilfen-Menü klappt bei jeder neuen Frage zu (Stand 436).** Dietmar: „Wenn ich zur nächsten Frage weitergehe, soll es komplett wieder verschwunden sein – ich klappe es auf, wenn ich es brauche.“ In der Simulation steht „Hilfen anzeigen“ auf jeder neuen Frage wieder zugeklappt. Eine Antwort auf derselben Frage klappt nichts zu. In Lernrunden bleibt es, wie du es eingestellt hast.
- **Auswertung der Simulation schlank, Startseite flackert nicht mehr (Stand 436).** Dietmar (Video, Stand 433): „Nach der Prüfungssimulation blinkt mein Display … nach der Simulation werden alle Fragen noch angezeigt, das ist sehr viel Input. Besser nur die falschen, eingeklappt.“ Die „Detaillierte Auswertung“ listete alle 75 Fragen mit allen Antworten (rund 1000 Elemente) und blieb nach „Hauptmenü“ unsichtbar im Speicher. Jetzt: „Deine Fehler zum Nachlesen“ – je Bogen nur die falschen und offenen Fragen, alle eingeklappt; die Antworten entstehen erst beim Aufklappen. Beim Hauptmenü wird die Auswertung ganz geleert (Speicher der Seite danach rund 1000 Elemente kleiner).
- **Das Teilen-Bild steht gleich auf dem Ergebnis (Stand 436).** Dietmar: „Im Lernmodus kommt auch nicht dieses Bild, das wir heute erstellt haben.“ Das Bild (Siegel, Antwortbogen, Ergebnis je Teil) war nur im Teilen-Menü zu sehen. Jetzt zeigt das Ergebnis es als Vorschau direkt über „Ergebnis teilen“ – nach Lernrunde, Prüfung und Prüfungssimulation. Antippen teilt es.
- **Leerer blauer Bildschirm nach dem Prüfungssimulator abgefangen (Stand 436).** Dietmar: Nach Frage 25, Ergebnis und „Hauptmenü“ blieb nur ein blauer Bildschirm mit „Frage 25 von 25“, die App musste beendet werden. Im Test nicht nachstellbar (1 und 3 Bögen, „Weiter“ und „Abgeben“). Zwei Sicherungen: „Hauptmenü“ nach dem Simulator setzt die laufende Runde jetzt immer zurück, und ein Wächter bringt die App nach etwa zwei Sekunden selbst zur Startseite, falls je eine Runde ohne Frage und ohne Fenster dasteht.
- **Prüfungssimulator, Frage 25: „Weiter“ nicht mehr abgeschnitten (Stand 436).** Dietmar (Bild der Leiste unten): „Das sieht sehr komisch aus, und rechts daneben war zum Teil noch ein Button zu sehen.“ Waren alle 25 Fragen beantwortet, standen Zurücknehmen, Abgeben, Zurück, Weiter und Hauptmenü in einer Zeile – breiter als der Bildschirm. Jetzt ersetzt „Abgeben“ das „Weiter“ (auf der letzten Frage gibt es nichts zum Weitergehen), und die Zeile passt.
- **Ergebnis teilen auch im Prüfungssimulator (Stand 436).** Dietmar (Bild vom Ergebnis nach drei Bögen): „Dachte wir haben da was anderes?“ Das Teilen-Bild und die Ergebnis-Seite aus Stand 431 gab es nur bei Übungsrunden und der einfachen Prüfung. Jetzt steht der Knopf „Ergebnis teilen“ auch unter dem Ergebnis des Simulators mit den echten Bögen (Vorschriften, Betrieb, Technik – bei E auch Technik E; bei N→E und E→A ein Bogen): Bild mit Antwortbogen und Stempel, Text und Link zur Seite amateurfunk-trainer.com/ergebnis/ mit den Teilen und der Zeit.
- **Bestenliste (Stand 435).** Dietmar, mit einem Bild von 12db.de: „Die veröffentlichen öffentlich die Bestenliste, sowas könnten wir auch übernehmen.“ Neu unter Mehr → Bestenliste: eine öffentliche Monatsliste mit je einem Podium für N, E, N→E und E→A (20 Plätze, Monate zum Zurückblättern, eigener Platz hervorgehoben). Gewertet wird ein vollständiger Durchgang der Prüfungssimulation: Durchschnitt der richtigen Antworten je Bogen (von 25), Versuche, Gesamtzeit; je Monat zählt der beste Durchgang. Nach der Simulation fragt eine Karte „In die Bestenliste?“ mit Vorschau auf den Platz; Name frei wählbar oder „OM/YL“ mit Zahl. Nichts geht ohne Ja raus; Name ändern und Austragen (löscht alles) in der Bestenliste. Nicht gewertet: Gruppenraum, unvollständige Durchgänge, Durchgänge mit vorbelegten „bereits gelernten“ Fragen. Dazu ein neuer Cloudflare-Worker `afu-bestenliste` (Einrichtung siehe bl-paket), eine öffentliche Seite /bestenliste/ auf der Webseite und ein Abschnitt in der Datenschutzerklärung.
- **Kachel „Prüfung simulieren“ zeigt die echte Zahl (Stand 434).** Dietmar: „Hier müsste eigentlich dreimal 25 Fragen drin stehen.“ Die Kachel war fest auf „3×45′“ geschrieben. Jetzt steht dort die Zahl der Prüfungsbögen des gewählten Ziels mal 25 Fragen: N 3×25, Direkteinstieg E 4×25, N→E 1×25, E→A 1×25. Dasselbe in der Zeile „Prüfungssimulation“.
- Stil „Verspielt“: Nach dem Vorlesen der Frage (nicht der Antworten) kommt ein kurzer Quindar-Roger-Beep mit Funk-Rauschen. In den Einstellungen unter „Fragen und Antworten“ abschaltbar.
- Majas Stimme: neue Sprachaufnahmen (899 Sätze, Stimme „Carina“, mit Gefühl: lustig, müde, kichernd ...). Die Funk-Effekte liegen wie bisher darüber. Das Paket liegt in sounds/maja-grok; der Trainer nimmt es statt des alten Kerstin-Pakets. Quelle der Stimme: erzeugt mit Grok (xAI), Hinweis steht unter Info.
- Aussprache: Dezimalpunkt vor MHz/GHz wird zum Komma (14.0057 MHz = vierzehn Komma null null fünf sieben Megahertz), Milliohm, Mikroohm, Milli-/Nanohenry und Einzel-Einheiten (H, F, S, nA, pA ...) werden richtig gesprochen, jeder Text endet mit Punkt (sonst klang „ab“ wie „App“).
- Die Probe-Stimme beim Menü-Vorlesen sagt jetzt den Satz „So klingt die Stimme, die dich durch das Menü führt …“.
- **Majas erster Auftritt (Stand 307).** Dietmar: „Maja sollte bei der ersten Begrüßung sagen, dass man in den Einstellungen auch vieles verändern kann … und auch zum Forum verweisen.“ Nach der Installation kommt als Erstes Majas Begrüßung (Einstellungen: Farben, Schrift, Größe, Vorlesen, Töne, Funk-Klang, Tagesziel, Begleiter), mit Knopf „Einstellungen öffnen“. Mit „Weiter“ folgt die zweite Nachricht: es gibt ein Amateurfunk-Forum, darunter der Knopf „Zum Forum“. Wer die zweite Nachricht wegklickt, bekommt sie beim nächsten ruhigen Moment. Danach beginnt wie bisher der Rundgang. Nur bei Maja, einmal je Gerät. Dazu 23 neue Hinweise (Einstellungen und App), die Maja der Reihe nach als jeden dritten Tipp sagt. Aufnahmen maja_900 bis maja_929 in sounds/maja-grok; maja_925 bis maja_929 (Pause, zwei gespielt verärgerte Sprüche, Erinnerung ans Üben, Abschied) liegen im Paket, sind aber noch nicht eingebunden.
- **Majas Funk-Klang einstellbar (Stand 307).** Dietmar: „Das Rauschen ist in Ordnung, es muss aber ausschaltbar sein … stärker und schwächer … auch QRM und QRN.“ Unter Einstellungen → Sounds: Rauschen, Knistern (QRN) und Störsignale (QRM: leise Morsezeichen oder ein vorbeiziehender Pfeifton) je Aus, Leise, Mittel oder Stark; dazu „Probe hören“. Das Rauschen ist insgesamt deutlich leiser als im ersten Entwurf (Mittel ist die abgenommene Stärke). Gequetschter Klang und Roger-Piep bleiben einzeln abschaltbar.
- **Sachlich in den Farben von Bunt, weiße Flächen im Dunkeln behoben (Stand 307).** Dietmar: „Richtig schön ist eigentlich nur bunt. Wenn ich den Stil verändere, ist der Hintergrund schwarz“ und „Bei dunkel … wenn ich von bunt weggehe, sind die Flächen dann weiß.“ Ursache: Die dunklen Verspielt-Farben hingen nur am Stil der Frage „Bunt“; wer bei „Stil der Frage“ Petrol, Navy oder Schlicht wählte, bekam im Dunkeln weiße Kacheln (Stil der App, Eckig/Rund) mit unlesbarer Schrift und den schwarzen Hintergrund. Jetzt gelten die dunklen Farben und der Hintergrundverlauf für den Stil der App. Der Stil „Sachlich“ nimmt in der App Hintergrund, Verlauf und Farben von Bunt (hell und dunkel), behält aber seine Formen. Ohne eigene Wahl steht der Stil der Frage in der App jetzt auf Bunt; wer Petrol & Co. ausdrücklich gewählt hat, behält es.
- **Handy: Im WLAN nur auf Wunsch erreichbar (Stand 307).** Dietmar: „Wenn ich den Gruppenraum doch nicht gestartet habe, muss ich doch auch nicht über WLAN erreichbar sein“ – „Kann man das nicht in den Einstellungen abschalten?“ Bisher nahm der Server in der App Verbindungen aus dem ganzen WLAN an, und die Dauer-Meldung nannte die Adresse. Jetzt nimmt er von anderen Geräten nichts mehr an, solange unter Einstellungen → Anpassen „Im WLAN für andere erreichbar“ aus ist (Standard). Die App selbst läuft unverändert über 127.0.0.1. Die Wahl bleibt gespeichert. Die Meldung sagt nur noch „Läuft auf diesem Handy“. Im Gruppenraum steht ohne Freigabe der Hinweis, sie einzuschalten. Am PC ändert sich nichts. Geprüft mit einem Probe-Server (Standard abgewiesen, nach Einschalten erreichbar, andere Geräte dürfen den Schalter nicht umlegen); die Meldung und der Schalter in der echten App brauchen die neue App (Server.js, duo.js, TrainerService.java).
- Fertig aufgenommene Maja-Sätze werden nicht mehr umformatiert (zum Beispiel „Funki“ zu „Maja“), damit der Satz zur Aufnahme passt.

- **Sachlich sieht aus wie Verspielt – ohne Maja, ohne XP, etwas ruhiger (Stand 307).** Dietmar: „Im Prinzip soll es sachlich genauso aussehen wie verspielt, nur halt ohne Maja und nicht ganz so bunt“ und „Die Umstellung von Maja auf sachlich ist extrem hart … da ist ein riesengroßes Loch drin.“ Auf dem Handy hat Sachlich jetzt dieselbe Anordnung (Gruß, Klasse, große Startkarte, Tagesziel, zwei Kacheln nebeneinander, runde Leiste unten) und im Dunkeln das Polar-Glas von Verspielt. Statt Maja steht ein kleiner Sendemast in den Funkwellen der Startkarte; die XP-Anzeige entfällt, der Prüfungstermin sitzt als Feld unter der Klasse; die Kachel-Symbole sind einfarbig statt bunt, im Hellen sind Tagesziel und Kacheln weiß statt getönt. Auch die Vorschau in der Stilwahl zeigt das neue Sachlich. Am PC bleibt alles wie bisher.
- **Polar auch mit ruhigen Fragen-Stilen (Stand 307).** Der dunkle Farbverlauf mit Glas-Kacheln hing am Fragenstil „Bunt“; jetzt gilt er für Bunt, Petrol, Navy und Schlicht.
- **Erster Start der App: dunkel und ruhige Antworten (Stand 307).** Dietmar: „Beim Installieren von der App hätte ich gern erst einmal das Dunkle … vielleicht nicht das Bunte mit den Fragen.“ Wer noch nichts gewählt hat, startet im Dunkeln (Polar) und mit einer Antwortfarbe (Blau) statt bunten Antworten. Alles bleibt unter Einstellungen → Anpassen änderbar; wer schon gewählt hat, bleibt unberührt.
- **Weitere weiße Flächen im Dunkeln weg (Stand 307).** Einstellungen → Benutzer (Nummern, „aktiv“), Auswertung (weiße Balken, weißer Schließen-Knopf, dunkelblaue Überschriften auf dunklem Grund).
- **Maja: Hinweis auf den hellen Stil (Stand 307).** Neuer Hinweis „Mein Trainer kann auch hell …“; er erscheint erst, wenn die Aufnahme (maja_930) im Paket liegt, damit Maja überall gleich klingt.
- **Maja: Hinweise zu Einstellungen, Forum und Webseite (Stand 307).** Dietmar: „Wir könnten da schon ein bisschen auf den Einstellungen eingehen, das Forum, dass es die Webseite auch am PC zum Lernen gibt.“ Zehn neue Hinweise (Farbe und Stil, Sounds, Vorlesen, Benutzer, Lernstand mitnehmen, Forum, Webseite am PC) mit Knopf „Einstellungen öffnen“, „Zum Forum“ oder „Zur Webseite“. Jeder erscheint erst, wenn Majas Aufnahme im Paket liegt.
- **Majas neue Aufnahmen 930 bis 941 (Stand 307).** Die zwölf Aufnahmen (heller Stil, Einstellungen, Forum, Webseite am PC) sind im Paket, auf Lautstärke und Format der übrigen gebracht. Neu: Schaltet jemand das Rauschen ganz aus, sagt Maja gespielt traurig, wo er es wieder findet (nur bei Verspielt mit Maja).
- **Majas Zusatzsätze (Stand 308).** Dietmar: Pause nach etwa 30 Minuten Lernen, zwei gespielt verärgerte Sprüche, wenn dieselbe Frage mehrfach falsch ist (zweites und drittes Mal), Übungserinnerung am Abend (18 bis 23 Uhr, wenn heute noch nichts geübt wurde) und „Dreiundsiebzig“ beim Beenden (Android: erster Druck auf Zurück auf der Startseite). Nur bei Maja im Stil Verspielt, höchstens einmal je Tag bzw. alle vier Minuten. Web-Fassung: Maja spricht mit den neuen Aufnahmen; Liste und Sätze haben eine Versionsnummer im Link, damit der Zwischenspeicher nichts Altes liefert.
- **Majas Funk-Klang: Probe und Doppler (Stand 309).** Dietmar: „Bei Probehören kommt keine Maja. Den Dopplereffekt möchte ich auch ausschalten können.“ Die Hörprobe spricht jetzt in jedem Stil der App (auch Sachlich) mit Majas Aufnahme; in der klassischen PC-Ansicht, in der es Maja nicht gibt, steht ein Hinweis, wie man auf Verspielt umstellt. Neuer Schalter „Doppler-Effekt“ unter Einstellungen, Sounds, Nur für Maja.
- **Maja ohne Handystimme (Stand 310).** Dietmar: „Immer wieder kommt das Fallback, obwohl ich nichts in den Einstellungen verändert habe.“ Ursache: Sechs Tipps (Seek You, Q T H, Y L, Q R Z, Q R M/Q R N, Seek You D X) hatten noch keine Maja-Aufnahme und wurden mit der Handystimme gesprochen. In der Android-App spricht Maja jetzt nur noch ihre eigenen Aufnahmen; was fehlt, bleibt stumm (der Text steht in der Blase). Die Hörprobe nennt außerdem den Grund, wenn sie nicht abgespielt werden kann.
- **Thorsten zum Nachladen, Stimmenliste einklappbar, 30 neue Maja-Sätze (Stand 311).** Dietmar: „Wir bauen Thorsten mit ein zum nachträglichen Download“ und „Die Liste an Stimmen möchte ich zum Ausklappen haben.“ Unter Einstellungen → Sounds gibt es eine Karte „Thorsten (Piper)“: einmaliger Download (etwa 63 MB, am besten im WLAN), danach spricht die Stimme ohne Internet; Anhören, Auswählen und Entfernen gehören dazu, bei einem Fehler fällt der Trainer auf die Handystimme zurück. Die Karte passt zu Hell und Dunkel. Die Liste der Handystimmen ist eingeklappt („Stimmen ansehen und anhören“). Die Piper-Dateien liegen im Ordner piper-web. Maja: 30 neue Sätze (maja_948 bis 977) für Begrüßung nach Pause, Lob nach guter Runde, Trost nach schwacher Runde, Abschied, Mut vor der Prüfung und Spaß; jede Gruppe wechselt, ohne denselben Satz zweimal hintereinander. Geprüft im Emulator; Thorsten auf einem echten Handy noch nicht getestet.
- **Mitlesen am PC nur als Schriftfarbe (Stand 312).** Dietmar (Bild vom PC, „die LED?“ im gelben Kasten): „Soll nur die Schrift ohne dem Rahmen beim Vorlesen hervorgehoben werden … Die Schrift soll die eingestellte Farbe verwenden.“ Das gesprochene Wort bekommt am PC wie in der App nur eine andere Schriftfarbe, ohne Grund und Rahmen. Die klassische PC-Ansicht hat dafür jetzt unter Einstellungen → Nachteilsausgleich den Kasten „Mitlesen“ (An/Aus und sechs Farben, Vorgabe Gelb); er gilt für Frage, Antworten und Erklärung, in Hell und Dunkel mit passendem Ton, auf der dunklen Frage-Tafel (Stil Bunt) mit dem hellen.
- **Thorsten nur für Fragen und Antworten, Morse-Ausklang bei Maja, dunkle Auswahl (Stand 313).** Dietmar: „Thorsten darf nur bei den Fragen und Antworten auftauchen. Wenn Maja von der Seite reinkommt und winkt oder irgendwas spricht, spricht Maja, nicht Thorsten.“ Die Vorlese-Stimme Thorsten kommt jetzt nur noch beim Vorlesen von Frage und Antwort (auch „Das war die richtige Antwort“) zum Einsatz; Erklärungen, Knopf-Ansagen, Prüfer und Maja nehmen ihre eigene Stimme; geprüft mit geladenem Thorsten. Dunkler Modus: die gewählte Schaltfläche in den Einstellungen leuchtet immer (Füllung und Haken), auch im Polar-Look. Maja: Störsignale (QRM) bei „Stark“ sind lauter (Dietmar: „bei stark noch etwas stärker“); ein Teil der Morsezeichen ist jetzt echtes „CQ ISS“ (-.-. --.- .. ... ...). Nach dem Roger-Piep läuft ein Morse-Ausklang (CQ ISS oder ein kurzer Anruf) noch bis zu acht Sekunden weiter, setzt weich ein und klingt weich aus, und rutscht leise in den Hintergrund, sobald Maja oder eine Vorlese-Stimme wieder spricht. Das Funk-Rauschen bei Maja ist insgesamt etwa 40 Prozent leiser („im Allgemeinen viel weniger Rauschen“). Es wird außerdem langsam stärker und schwächer (Fading, zwei Wellen alle paar Sekunden), wie echter Funk: Dietmar: „Das nennt man Fading.“ Gesteuert über Einstellungen → Sounds → Störsignale (Aus/Leise/Mittel/Stark).
- **Eigener Schalter für Telegrafie und CQ-Rufe (Stand 314).** Dietmar: „Ich finde unter Einstellungen nichts, dass ich diese Telegrafie-Signale und CQ-Rufe ein- und abschalten kann.“ Unter Einstellungen → Sounds → „Nur für Maja“ gibt es jetzt das Häkchen „Telegrafie und CQ-Rufe (Morsezeichen, „CQ ISS“ – auch nach Majas Satz noch im Hintergrund)“. Aus heißt: keine Morsezeichen mehr, weder in Majas Satz noch als Ausklang danach; Rauschen, Knistern und der Pfeifton der Störsignale bleiben, wie sie bei ihren Reglern stehen. Standard: an. Gilt in der App, am PC im Stil Verspielt und über den Link.
- **Telegrafie und CQ-Rufe: Aus, Leise, Mittel, Stark – 3 bis 5 Sekunden (Stand 315).** Dietmar: „Telegrafierufe, CW, kann gern bis 3 bis 5 Sekunden lang gehen … ein- und abschalten können, also schwach, stark.“ Aus dem Haken wird eine Auswahl unter Einstellungen → Sounds → „Nur für Maja“ (Voreinstellung Mittel; wer den Haken vorher aus hatte, bleibt bei Aus). Der CW-Ausklang nach Majas Satz dauert jetzt 3 bis 5 Sekunden, ohne mitten im Buchstaben zu enden, und blendet weich ein und aus. Gilt nur im Stil Verspielt (dort wohnt Maja). In der Android-App identisch, kommt mit dem normalen Update – keine neue APK nötig.
- **Funk-Ausklang jetzt wirklich 4,5 bis 6,5 Sekunden (Stand 316).** Dietmar: „Es sind max 2 Sekunden. Es kann länger sein.“ Der Ruf ist etwas lauter, beginnt früher nach dem Roger-Piep und blendet nur noch kurz ein (0,5 s) und aus (bis 1,2 s), sodass er rund fünf Sekunden hörbar bleibt. Auswahl Aus/Leise/Mittel/Stark wie in 315.
- **Neumayer-Station im Funk-ABC (Stand 316).** Dietmar: „Die Neumayer Station möchte ich bei Erklär mir was mit drin haben.“ Neuer Begriff mit Text, selbst gezeichneter QSL-Karte (eigener Entwurf, keine Fotos der echten Karten) und Rufzeichen DP0GVN (Alfred-Wegener-Institut, Ekström-Schelfeis, etwa neun Überwinterer). Bewusst kurz gehalten, mit Hinweis zur Fangfrage BD107: Die Antwort „Klubstation“ klingt gut, nennt aber Gaststreitkräfte in Deutschland – richtig ist „Amateurfunkstelle der Klasse A, exterritorial“. Majas Aufnahmen maja_978–980 sind eingebunden.
- **Sachlich ist ruhig, Maja ganz raus (Stand 317/318).** Dietmar: „Unter Sachlich hat man seine Ruhe … nur die nötigsten Sounds aktiviert“ und „Ich glaube, es ist besser, wenn Maja komplett bei Sachlich raus ist.“ Im Stil Sachlich (App und klassisch am PC) gibt es Majas Funk-Klang-Karte nicht mehr, Funki/Maja spricht dort nie, und die Zusatztöne (Formelblatt-Zweiklang, Fehler-Magnet, Belohnung, Funk-Effekt nach der Frage) sind von Haus aus aus. Wer sie schon selbst gesetzt hat, behält seine Wahl; in den Einstellungen lässt sich alles einschalten. Verspielt bleibt wie bisher.
- **Roger-Piep nach der Frage nur noch in Verspielt und von Haus aus aus (Stand 319).** Dietmar: „Beim Vorlesen der Frage kommt bei Sachlich der Roger-Beep. Das hat bei Sachlich nichts verloren. Bei Verspielt kann das drin bleiben, muss aber einschaltbar sein. Von Haus aus ist es deaktiviert.“ Schuld war der gemerkte Stil, der am PC auch in der klassischen Ansicht auf „verspielt“ stehen blieb; jetzt zählt der Stil, der wirklich läuft. Der Haken „Funk-Effekt nach der Frage“ ist neu und steht für alle zunächst auf aus.
- **Auswahlfelder im Polar-Modus lesbar (Stand 319).** Dietmar: „Beim Aufklappen im Polar-Modus ist die Auswahl weiß mit weißer Schrift.“ Die aufgeklappte Liste hat im dunklen Stil und in Polar dunklen Grund und helle Schrift, die gewählte Zeile ist türkis.
- **Maja einfrieren (Stand 320).** Dietmar: „Maja sollte man bei Verspielt freezen können … nicht jeder mag das ständige Auftauchen in der Hauptansicht und in den Fragen.“ Ein kleiner Schneeflocken-Knopf an Maja in der Hauptansicht und ein Haken unter Einstellungen → Allgemein → „Funki, dein Helfer“. Eingefroren ist Maja ein stilles Standbild: keine Bewegung, kein Auftauchen von selbst, kein Sprechen. Noch einmal tippen taut sie auf.
- **Zwei Knöpfe oben bei Sounds (Stand 321).** Dietmar: „Bei Sounds muss oben ein Button rein: alle Sounds aus und nur die nötigsten Sounds. Sound aus setzt alles zurück auf aus.“ „Alle Sounds aus“ schaltet auf einmal alles ab: Klickton, Formelblatt-Zweiklang, Fehler-Magnet, Belohnung, Funk-Effekt nach der Frage, Funki- und Majas Stimme, ISS-Ton, Tipp-Töne und Majas Funk-Klang samt Rauschen, Knistern, Störsignalen und Telegrafie. „Nur die nötigsten“ lässt allein den Formelblatt-Zweiklang an. Danach lässt sich alles einzeln wieder einschalten.
- **Sounds-Knöpfe so breit wie der Rest (Stand 322).** Dietmar: „Vergrößere die Buttons, sodass sie genau so breit wie der Rest sind.“ „Alle Sounds aus“ und „Nur die nötigsten“ füllen jetzt zusammen die ganze Breite und sind etwas höher.
- **Rückmeldung bei den Sounds-Knöpfen lesbar (Stand 323).** Dietmar: „Fertig: Alle Sounds sind aus kann man fast nicht lesen.“ Die Meldung steht jetzt in einem hellen Kasten mit dunkler Schrift und ist in jedem Stil lesbar.
- **Sounds-Knöpfe zeigen, was gilt (Stand 324).** Dietmar: „In Verspielt ist es das Gleiche. Ich sehe auch nicht, was aktiviert ist.“ Der gerade geltende Knopf („Alle Sounds aus“ oder „Nur die nötigsten“) ist türkis gefüllt und hat einen Haken; ändert man danach etwas einzeln, erlischt die Markierung. Die Meldung „Fertig: …“ steht ohne Rahmen als einfacher Text unter den beiden Knöpfen, in der Schriftfarbe des jeweiligen Stils, und ist in Hell, Dunkel, Polar und Verspielt lesbar (Stand 325, Dietmar: „Ich möchte keinen extra Rahmen dazu“).
- **Maja bleibt bei „Alle Sounds aus“ hörbar, Probe geht immer (Stand 326).** Dietmar: „Maja ist jetzt stumm.“ und „Die Probe konnte gerade nicht abgespielt werden.“ Die beiden Sounds-Knöpfe hatten auch „Funki spricht“ auf Aus gestellt. Jetzt schalten sie nur Töne und Effekte um (Klickton, Formelblatt, Magnet, Belohnung, Funk-Effekt, ISS-Ton, Tipp-Töne, Majas Funk-Klang); Majas Stimme bleibt, wie sie ist. Außerdem spielt „Probe hören“ jetzt auch dann, wenn „Funki spricht“ auf Aus steht.
- **„Selbst ausgewählte Sounds“ statt „Nur die nötigsten“ (Stand 327).** Dietmar: „Nur die Nötigsten Buttons muss den Namen ändern in Selbst ausgewählte Sounds.“ „Alle Sounds aus“ merkt sich vorher, was eingeschaltet war; „Selbst ausgewählte Sounds“ stellt genau das wieder her. Ist noch nichts gemerkt, steht dort ein kurzer Hinweis. Der Knopf, der gerade gilt, ist türkis mit Haken.
- **Sprecher gehören unter Sounds (Stand 328/329).** Dietmar: „Sie spricht nicht.“ und „Funki und Maja sind Sprecher und das gehört unter Sounds.“ Maja schwieg, weil „Funki spricht“ auf Aus stand (gesetzt von einem älteren Stand der Sounds-Knöpfe). Die Einstellung sitzt jetzt unter Einstellungen → Sounds in der neuen Karte „Sprecher: Funki und Maja sprechen“ (Viel, Normal, Wenig, Aus, dazu „Hör mal“) und ist aus Allgemein verschwunden. Die Karte „Sprecher: Funki und Maja“ steht ganz oben unter den beiden Knöpfen (Stand 330, Dietmar: „Das gehört unter den Buttons zur Auswahl“) und erscheint nur im Stil Verspielt.
- **Begleiter unter Sounds (Stand 331).** Dietmar: „Der Begleiter gehört nach Sounds verschoben. 1. Sounds an/aus, ausgewählte Sounds. 2. Der Begleiter: Maja die Astronautin / Funki. 3. Sprecher: Funki und Maja spricht Viel, Normal, Wenig und Aus. 4. Der Rest wie gehabt.“ Die Karte „Begleiter“ ist von Anpassen nach Einstellungen → Sounds gewandert und steht genau in dieser Reihenfolge: die zwei Knöpfe, Begleiter, Sprecher, dann der Rest. Nur im Stil Verspielt.
- **Majas Stimme ohne Kratzen (Stand 332).** Dietmar, mit zwei Videos: „Maja kratzt immer etwas, es setzt immer wieder aus, das klingt abgehackt.“ Auch mit allen Funkeffekten aus blieb es. Ursache: Die Aufnahmen aus Grok haben 128 kbit/s, lagen in der App aber nur mit 40 kbit/s. Bei so wenig Datenrate fehlen im Klang ganze Stücke im Höhenbereich, das hört man als Kratzen und Abgehacktes (rund 5 von 100 wichtigen Klangstellen fehlten). Jetzt 80 kbit/s aus den Originalen: nur noch 1 von 1000. Lautstärke und Länge sind gleich geblieben (899 von 980 Aufnahmen, die Nummern 900 bis 980 gibt es nur noch als 40-kbit/s-Fassung und bleiben vorerst so). Die App holt die neuen Aufnahmen unter neuer Adresse (?q=80), damit nicht die alten aus dem Zwischenspeicher kommen. Paket wird etwa 22 MB größer.
- **Majas Stimme: größerer Abspiel-Puffer in der Android-App (Stand 333).** Dietmar: „In der Android-App patzt es ein klein wenig.“ Am Rechner ist Majas Sprache bei ausgeschalteten Effekten sauber (aufgezeichnet und ausgewertet), also liegt es am Handy. Der Standard-Puffer der Web-Audio-Ausgabe ist sehr klein und reißt bei kurzer Last ab. In der App nimmt Majas Stimme jetzt den größeren Puffer (latencyHint „playback“): Der Satz beginnt einen Hauch später, läuft dafür ohne Unterbrechung. Am Rechner und im Browser ändert sich nichts.
- **Thorsten: Fehlermeldung bleibt stehen (Stand 334).** Dietmar: „Das Laden hat nicht geklappt … das wird nur so kurz angezeigt, ich kann es nicht lesen.“ Die Karte wird in den Einstellungen oft neu gezeichnet und wischte die Meldung jedes Mal weg. Jetzt merkt sich die App die Meldung bis zum nächsten Versuch, schreibt sie größer und fett, lässt sie markieren und kopieren und zeigt bei einem Fehler auch den Fehlernamen mit an. So lässt sich der Grund (Internet, fehlende Programmdateien, WebView) ablesen.
- **Thorsten: die App prüft, ob ihre Programmdateien da sind (Stand 335).** Dietmar, mit Bild: „Das Laden hat nicht geklappt (Piper laeuft hier nicht).“ Das heißt: Der Hintergrund-Prozess für die Stimme startet nicht. Nach einem Fehler fragt die App jetzt nach, ob `piper-worker.js`, `piper_phonemize.wasm` und `.data` in der App liegen, und schreibt das Ergebnis unter die Meldung. Fehlen sie (404), ist die installierte App-Version zu alt: Das In-App-Update holt keine .wasm-Dateien, dafür braucht es die neue App aus dem Play Store (Versionscode 1114 oder neuer).
- **Maja spricht ohne Funkis Effekttöne (Stand 336).** Dietmar: „Bei Maya ist öfter so ein Tüdelüt, Piep, Tüdelüt, Tüdelüt, Piep drin. Das kann weg. Das ist noch von Funky.“ Die Klänge, die im Text mit `{bliep}`, `{rechnen}`, `|`, `^` oder `~` markiert sind, spielt jetzt nur noch Funki. Maja spricht den Satz ohne sie; Quindar-Ton davor und danach, Rauschen und Störsignale bleiben wie bisher. Im Test: gleicher Satz vorher 44 Töne, jetzt 33.
- **Thorsten (Piper) in der Android-App: der App-Server lieferte die Programmdateien nicht aus (Stand 337).** Dietmar mit Bild: „Programmdateien in der App: FEHLEN (404 / 404 / 404)“. Ursache: `Server.js` gibt nur Dateien aus einer Erlaubnisliste aus, und der Ordner `/piper-web/` stand nicht darauf. Die Dateien lagen in der App, der Server antwortete aber mit 404. Jetzt ist `/piper-web/` freigegeben (nur Programmdateien, `Server.js` und Nutzerdaten bleiben gesperrt, im Test geprüft). Die Meldung sagt bei 404 nicht mehr „App zu alt“. Betrifft die Android-Fassungen 1117 und 1118; es braucht eine neue App. **Dazu (Dietmar: „Ich mag es nicht, wenn ich auf andere angewiesen bin“):** Die Stimme Thorsten (medium) liegt jetzt auch bei uns auf GitHub (`docs/stimmen/…`, mit Lizenzhinweis, CC0/MIT). Der Download holt sie zuerst von dort und nimmt nur bei einem Fehler Hugging Face. Gespeichert wird wie bisher; andere Stimmen laufen unverändert über Hugging Face. `.gitignore` hat dafür eine Ausnahme.
- **Majas Alter korrigiert (Stand 338).** Dietmar: „Wir haben in der App einen Fehler gemacht. Maya ist erst 11 Jahre alt.“ In „Erklär mir was → Die Jüngsten“ stand 14 (Tipp, Kurztext, Erklärung, Quizantwort, gesprochener Text). Jetzt überall **11** (gesprochen: „elf“). Die vier gesprochenen Sätze mit „14“ (maja_339, 470, 799, 800) passen nicht mehr zum Text und werden von Maja deshalb nicht mehr gesprochen, bis neue Aufnahmen da sind. Die Angabe „Lizenz mit zehn“ ist unverändert und noch nicht geprüft.
- **Majas Alter auch im Bild (Stand 339).** Dietmar: „In der App muss das Bild unter dem Text auch auf 11 stehen und nicht auf 14.“ In „Erklär mir was → Die Jüngsten“ stand unter dem Text noch „Maja · 14“ in der Zeichnung; jetzt „Maja · 11“.
- **Beim Start kein doppeltes Fenster mehr (Stand 340).** Dietmar: „Mich ärgert es, dass beim Start erst mal 2 Fenster kommen. Trage ich meinen Namen und PIN ein, werde ich zusätzlich erneut nach meinem Namen gefragt.“ Im Willkommensfenster (nur beim ersten Besuch über einen geteilten Link) gibt es jetzt unten „Schon einen Lernstand mit Name und PIN? Hier anmelden“: das Namensfenster geht zu und die Anmeldung öffnet sich. Wer sich anmeldet oder einen Lernstand anlegt, bekommt das Namensfenster nicht mehr; wer schon angemeldet ist, sieht es gar nicht erst.
- **Namensfeld im Gruppenraum nicht mehr weiß (Stand 341).** Dietmar: „Im Gruppenraum ist das Feld weiß mit dem Namen. Das möchte ich auch gefärbt haben.“ Ursache: Chrome und Edge färben ein vorausgefülltes Feld (Autofill) hellblau und überschreiben dabei die Farbe des Trainers. Im dunklen Aussehen bleibt das Feld jetzt dunkel mit heller Schrift; außerdem ist für das Feld die Browser-Vorausfüllung aus, denn es ist ein Spitzname und kein Anmeldefeld.
- **Tunnel-Wache: grau statt Bernstein beim Warten (Stand 342).** Dietmar: Vorschläge für eine andere Farbe; gewählt: Grau („D“), der Kreis bleibt grün. Ein „Versuch 1 oder 2 von 3“ kurz nach dem Start ist normal und sah in Bernstein nach Warnung aus. Jetzt drei Stufen: Grün (alles gut), Grau mit grünem Kreis und „Noch keine Antwort von außen …“ (Versuch 1 oder 2), Bernstein nur bei einem echten Problem (ab dem dritten Fehlversuch). Geändert in duo.js und Index.html.
- **Gruppenraum-Fenster im Stil „Glas“ (Stand 343).** Dietmar: „Können wir die ganze Seite optisch aufwerten?“, fünf Vorschläge, gewählt Vorschlag 1; dazu Namensfeld wie Variante B und „Speichern und X sollen keine Ovale sein“. Die Kästen sind halbdurchsichtig mit weichen Rundungen und feinem Rand, die drei Sinnbilder heben sich beim Darüberfahren, die Knöpfe unten sind Pillen mit türkisem Verlauf. Das Namensfeld ist niedriger, Speichern und Leeren sind kleine Quadrate mit runden Ecken (nur Symbol). Aufbau und ids sind unverändert, die Klappkästen klappen wie bisher auf und zu. Formen gelten für alle Aussehen, die Farben für das dunkle.
- **Gruppenraum-Fenster auch im hellen Modus abgestimmt (Stand 344).** Dietmar: „Achte darauf, dass es auch im hellen Modus noch passt.“ Heller Modus: weißer Verlauf, weiche Schatten an den Kästen, Namens- und Konfigurationskasten mit zartem Blauverlauf, Sinnbilder mit Schatten und türkisem Rand beim Darüberfahren, Knöpfe mit blauem Verlauf, „Schließen“ in dunklerem Grau (vorher blass, zu wenig Kontrast). Geprüft in Hell, Dunkel, Papier und in Handybreite; die Klappkästen klappen überall.
- **Namensfeld: Abstand zur Linie, Hinweistext entfällt (Stand 345).** Dietmar: „Unter „Dein Name“ ist eine Linie. Das beißt sich optisch. Hier wünsche ich mir ein paar Pixel Abstand.“ und „Der Text darunter kann raus.“ Unter der Kopfzeile der Klappkästen im Gruppenraum jetzt etwas Luft; der Satz „Gilt für Benutzer 1 – erscheint im Verlauf …“ ist weg. Die Rückmeldung nach dem Speichern gibt der Knopf selbst: eineinhalb Sekunden ein Haken statt der Diskette.
- **Tunnel-Wache eingeklappt und kürzer (Stand 346).** Dietmar: „Tunnel-Wache läuft. Der Text darunter muss eingeklappt sein. Evtl können wir den Text etwas kürzen.“ Im Gruppenraum steht nur noch die Kopfzeile „Tunnel-Wache läuft.“ mit Pfeil; ein Klick zeigt die Einzelheiten (alle 4 Minuten bei Cloudflare, zuletzt durchgekommen, Im Raum, Versuch x von 3, Neuaufbau). Die Texte sind gekürzt, und ob offen oder zu, bleibt auch nach der Minuten-Aktualisierung und nach dem Neuladen erhalten. Geändert in duo.js.
- **Knopfreihe im Raum bündig, WLAN-Adresse in Gelb (Stand 348).** Dietmar: „Der Button Neue Runde überläuft. Das ist breiter als die oberen.“ Die vier Knöpfe unten standen in vier gleich breiten Spalten und passten nicht zu den zwei Spalten darüber; jetzt stehen „Jetzt starten“ und „Neue Runde“ genau unter der linken, „Auswertung“ und „Schließen“ genau unter der rechten Spalte, die Lücke dazwischen ist so breit wie zwischen den Spalten. Und: „Im gleichen WLAN: …“ als gelbes Schild mit Rand, damit es auffällt (dunkel: helle gelbe Schrift auf getöntem Grund; hell: dunkelbraune Schrift auf hellem Gelb).
- **Kürzerer Text beim Link-Prüfen (Stand 349).** Dietmar: „Hier langt der Text: Der Link wird geprüft – bitte warten.“ Statt „Link wird geprueft... (ca. 15-40 Sekunden, bitte noch nicht kopieren)“ steht jetzt „Link wird geprüft – bitte warten“ (duo.js).
- **Einladungslink in Gelb (Stand 350).** Dietmar: „Den Einladungslink möchte ich in der gleichen Farbe.“ Der Einladungs-Link hat jetzt dieselbe gelbe Hervorhebung wie die WLAN-Adresse (Schild mit Rand; dunkel: helles Gelb auf getöntem Grund, hell: dunkelbraun auf hellem Gelb). Eine Fehlermeldung beim Link bleibt rot.
- **Tunnel-Wache wie der Besucher-Kasten (Stand 351).** Dietmar: „Das Zeichen zum Aufklappen ist zu weit [am Rand]. Hier möchte ich ein paar Pixel mehr Abstand.“ und „Darunter [beim Besucher-Kasten] gefällt mir besser. So möchte ich das oben auch haben.“ Die Kopfzeile der Tunnel-Wache hat jetzt rechts denselben eckigen Pfeil-Knopf (24 × 24) mit demselben Abstand wie der Besucher-Kasten; ein Klick irgendwo auf die Kopfzeile klappt auf und zu (duo.js).
- **Auswertung im Stil Polar (Stand 352).** Dietmar: „Das muss noch in Polar angepasst werden.“ Im Stil Polar färbte die Graphit-Regel für die Kästen der Startseite auch die Prüfungsreife links in der Auswertung grau (#1b2027), mitten im blauen Fenster. In Fenstern bekommen .exam-info, #masteryDisplay und .history-col jetzt den Polar-Ton wie die Kästen rechts: halbdurchsichtiges Weiß, feiner heller Rand, runde Ecken (18). Nachgestellt und geprüft mit body.dark.graphit.
- **Benutzer: alle Namensfelder gleich lang (Stand 353).** Dietmar: „Bei Benutzer ist das Feld 1 mit meinem Namen länger als die anderen. Sieht nicht gut aus.“ Der Platz mit „aktiv“ hatte ein schmaleres Kästchen („aktiv“) als die anderen („wechseln“), darum blieb dem Namensfeld dort mehr Platz. „aktiv“ und „wechseln“ sind jetzt gleich breit (74 Pixel), alle zehn Namensfelder enden an derselben Stelle. Einstellungen → Benutzer.
- **Eigener Reiter „Beamer“ in den Einstellungen (Stand 354).** Dietmar: „Der Beamer Modus, Bild vergrössern und einen Beamer verwenden, möchte ich unter Einstellungen als eigenen Reiter dazu haben. Ich habe ihn gesucht und nicht gefunden.“ Der Reiter steht rechts neben Sounds und sammelt: den Beamer-Modus (Haken, Strg+B, Esc), das Vergrößern von Bildern (zog aus dem Nachteilsausgleich um) und eine kurze Anleitung „Beamer verwenden“ in fünf Schritten mit Sprung zur Anzeigegröße. Am Handy und in der App fehlt der Reiter, dort gibt es keinen Beamer.
- **Lektionen im Beamer-Modus (Stand 354).** Dietmar: „In dem Beamer Modus muss auch die Lektionen für die Klasse N vorhanden sein.“ Im Reiter Beamer steht jetzt „Lektionen am Beamer“: Auswahl der Lektionen des gewählten Prüfungsziels (Klasse N: 14, in der Reihenfolge der Folien von 50ohm.de, zuletzt bearbeitete vorgewählt) und der Knopf „Lektion am Beamer starten“. Ist der Beamer-Modus an und läuft noch keine Runde, hat der Balken unten einen Knopf „Lektion wählen“, der das Unterrichtsfenster über dem Beamer-Bild öffnet.
- **Maja spricht auch die neuen Sätze (Stand 355).** Dietmar: „Leider hat die Neumeierstation noch immer keinen Soundpfeil, das geht noch immer nicht.“ Auf dem Handy blieb die alte Liste der Aufnahmen (`paket.json`) im Zwischenspeicher hängen; die Neumayer-Station und die neuen Sätze (Kirian/Maja 11) standen darin nicht, also blieb Maja stumm. Die Liste trägt jetzt die Stand-Nummer im Namen und wird bei jeder neuen Fassung frisch geholt. Die Aufnahmen selbst heißen jetzt `?q=81`, damit auch neu aufgenommene Sätze unter alten Dateinamen nicht aus dem Zwischenspeicher kommen.
- **Einstellungen → Anpassen: „Stil der Frage“ und „Farbe“ nicht mehr doppelt (Stand 356).** Dietmar, mit langem Bildschirmfoto: „Stil in der Farbe gibt es übrigens zweimal.“ Beim Aufräumen der Reihenfolge wurde die leere Hülle um jeden Kasten gelöscht; beim nächsten Öffnen fand der Trainer den alten Kasten nicht mehr und setzte einen neuen dazu – bei jedem Öffnen und bei jedem Antippen eines Stils einer mehr. Jeder Kasten merkt sich jetzt seine Hülle und wird vor dem Neuzeichnen ersetzt. Dazu: Die **Antwortfarben** erscheinen nur noch im Stil „Bunt“ (nur dort gelten sie), und „Bunt“ heißt in der Farbwahl „Mehrfarbig“, damit es nicht doppelt Bunt und Petrol gibt.
- **Weniger Grafiklast in der App gegen das Flackern (Stand 357).** Maja: „Das Bild flackert wieder extrem.“ Dietmar, mit Video: besonders beim Hoch- und Runterschieben der Ergebnisseite blitzt ein weißes Rechteck auf, dann ist ein bis drei Bilder lang alles leer – die Grafik des Handys lässt Bildteile fallen, wie beim Blinken im Oktober (Stand 306). Die schwebende Leiste unten trug einen Weichzeichner (`backdrop-filter`) und eine eigene Ebene (`will-change`), obwohl sie ohnehin deckend gefärbt ist; wenn sie in der Runde oder auf der Ergebnisseite nach unten wegfuhr, blieb sie als Ebene mit Weichzeichner über dem scrollenden Inhalt liegen. Jetzt: kein Weichzeichner mehr (sieht man nicht), und eine weggefahrene Leiste wird ausgeblendet. Dazu fällt der Schatten-Filter um die Figur auf der Ergebnisseite weg. Dass Cache leeren half, spricht auch für einen verklemmten Grafik-Zwischenspeicher des Handys; dagegen hilft nur weniger Last.
- **Menüleiste unten bündig (Stand 358, geändert in 359).** Dietmar: „Ich möchte die Menüleiste unten bündig am Handy haben. Darunter soll es keinen freien Platz geben.“ und danach: „Die Menüleiste möchte ich auf keinen Fall oben rund haben, ich möchte sie so haben wie sie jetzt ist, nur etwas weiter runter, dass sie bündig unten drunter sitzt.“ Die Leiste schwebte 12 Pixel über dem unteren Rand; beim Runterscrollen schien dazwischen der Hintergrund durch. Jetzt sitzt sie ganz unten (Form, Breite mit 12 Pixel Rand rechts und links, Rahmen und Schatten wie vorher, keine runden Ecken). Weil der Weichzeichner seit Stand 357 fehlt, liegt die Seitenfarbe als zweite Schicht unter der Leistenfarbe – nichts scheint mehr durch. Der Platz darüber (Inhalt, Hinweise, Tipps) richtet sich nach der neuen Höhe von 70 Pixeln. Gilt für Sachlich und Verspielt in der App.
- **Maja löst sich in Luft auf, wenn man sie antippt (Stand 359, erweitert in 360).** Dietmar: „Wenn Maja irgendwo ins Bild kommt und das Reden anfängt und ich dann draufklicke, dass Maja sich in Luft auflöst. Manchmal nervt sie ein wenig.“ und: „Wenn ich Maja anklicke, weil sie mich gerade in einer schwierigen Situation nervt, muss sie verschwinden. Sie kann ja danach wieder auftauchen. Später.“ Ein Antippen genügt, egal ob sie gerade redet: Sie hört sofort auf, flackert durchsichtig (dieselbe Bewegung wie beim Unsichtbar-Kunststück), ein paar Funken, ein Zauberklang – weg. Kein Schalter in den Einstellungen. Nur im Rundgang führt Antippen weiter wie bisher. Dazu: Ein Antippen schickt auf dem Handy vorher ein „mouseover“; das startete bei der auftauchenden Maja die QTH-Erklärung und kam dem Auflösen in die Quere – die Schwebe-Tricks gelten jetzt nur für die große Maja auf der Startkarte.
- **Kein Weichzeichner mehr auf den Kacheln – gegen weißes Aufblitzen (Stand 361).** Dietmar mit Video: „Auf der Startseite blinkt es auch immer wieder mal, vor allem dann, wenn ich scrolle.“ und: „Nach der Prüfung ist erstmal so einen kurzen Moment eine reine weiße Fläche zu sehen.“ Im Video wird beim Scrollen für ein, zwei Bilder die ganze Fläche weiß. Ursache: im dunklen Aussehen trugen auf der Startseite gut zwanzig Kacheln (Heute-Karten, Level, Fortschritt, Werkzeuge) je einen Weichzeichner (backdrop-filter), ebenso die Info-Leiste in der Runde; die Grafik des Handys malt solche Ebenen beim Scrollen und beim Wechsel von der Runde zur Ergebnisseite zeitweise weiß. Sichtbar war der Weichzeichner nie, weil dahinter nur der glatte Farbverlauf liegt. In der App ist er jetzt auf Startseite, Info-Leiste und Ergebnisseite aus, die Kacheln behalten ihre Farbe.
- **Weichzeichner (backdrop-filter) überall ausgebaut (Stand 362).** Dietmar: „Wenn wir was haben, was nur wenig auffällt, aber immer wieder Probleme macht, dann bauen wir das aus.“ Nach der App (Stand 361) sind jetzt auch die letzten Stellen ohne: die Zeilen im Gruppenraum-Fenster, die Beschriftungen der Bildvergrößerung, die Erklärung im Kartenspiel und die Abdunklung hinter einem Fenster in duo.js. Abdunklung und Farben bleiben, nur die Unschärfe dahinter entfällt. Kurze Weichzeichner-Bewegungen (Maja taucht auf) sind etwas anderes und bleiben.
- **Neumayer-Station: Text ohne „Fangfrage“, Majas Stimme dazu neu (Stand 363).** Dietmar mit einem Facebook-Kommentar: Seit Mitte 2024 gibt es keine eigenen Rufzeichenreihen für Gaststreitkräfte mehr, die Antwort mit den Gaststreitkräften ist also kein echter Stolperstein. Die Formelsammlung (Seite 5, Abschnitt 1) sagt es selbst: „Die Rufzeichenreihe DP ist für Rufzeichen mit exterritorialem Standort vorgesehen. Für Angehörige der Gaststreitkräfte werden keine speziellen Rufzeichenreihen vorgesehen.“ Der Text (geschrieben und gesprochen) verweist jetzt auf diese Seite, erklärt „exterritorial“ (außerhalb von Deutschland, hier in der Antarktis) und nennt die Lösung: Amateurfunkstelle der Klasse A, exterritorial. Maja buchstabiert das Rufzeichen im internationalen Alphabet (Delta Papa Null Golf Victor November). Im zweiten Satz heißt es jetzt „Im Winter leben auf der Forschungsstation nur etwa neun Menschen“ (Majas Stimme dazu etwas verfroren). Zwei neue Aufnahmen: maja_987.mp3 und maja_988.mp3 (Grok, Stimme Carina); die Liste paket.json kennt sie.
- **Match: neue Startseite (Stand 364).** Dietmar: „Ich habe die Seite Match aufgemacht und wusste ehrlich gesagt nicht, wie ich das starten soll. Irgendwie ist das richtig blöd aufgebaut.“ Neuer Aufbau, von oben nach unten: ein Satz („Stimmt die Antwort? Tippe Richtig oder Falsch – oder wische kurz.“), das Feld „Einstellungen“ mit den drei Schaltern (immer offen, nicht einklappbar), in der Mitte „Gewählt: …“ und der grüne Knopf „Starten“ (dasselbe Grün wie die Schalter; am PC im PC-Blau), unten die Themen zum Auswählen. Ein Thema antippen wählt es nur aus (grün umrandet mit Haken), gestartet wird mit dem Knopf; das zuletzt gespielte Thema ist vorgewählt. Die großen Falsch/Richtig-Kästen und das Beispielbild oben sind entfallen. Gilt in der App, im Browser und am PC; hell, dunkel und die Aussehen Sachlich/Verspielt sind geprüft; am PC startet Enter die Runde.
- **Swipe-Tutorial: die Karte kippt vor (Stand 365).** Dietmar mit Video: „Als Swipe-Tutorial würde ich mir das wünschen, wo das Bild einmal nach links kippt und einmal nach rechts kippt und dann Falsch oder Richtig dazu steht.“ („So ist es auch bei Tinder.“) Statt der beiden Hände zeigt das Tutorial jetzt eine Karte, die sich wie beim echten Wischen nach links neigt (Stempel FALSCH, darunter „← Falsch“), zurückkommt, nach rechts neigt (Stempel RICHTIG, darunter „Richtig →“) und wieder von vorn beginnt. Die Zeilen „Links wischen = Falsch / Rechts wischen = Richtig“, der Schalter „Ich habe es verstanden“ und das X bleiben. Bei abgeschalteten Bewegungen (Barrierefreiheit) stehen Stempel und Wörter ruhig daneben.
- **Match am Desktop im Browser (Stand 366).** Dietmar: „Funktioniert das auch im Browser, also am Desktop?“ Ja – Startseite, Tutorial und Wischen mit der Maus laufen auch dort. Damit die Startseite am großen Bildschirm nicht über die ganze Breite gezogen wird, steht sie jetzt mittig und höchstens 560 Pixel breit (am Handy unverändert, im PC-Programm bleibt es bei der Fensterbreite).
- **Maja bewegt sich mehr, Mund sitzt richtig (Stand 367).** Dietmar: „Sie könnte sich eventuell mehr bewegen, also nicht nur hüpfen, sondern auch der Körper sich bewegen. Und der Mund liegt außerhalb vom Mund, wenn er spricht.“ Der ganze Körper schwebt, wiegt sich und atmet jetzt; Mund, Visier und Brust-LED bewegen sich dabei mit (vorher bewegte sich nur das Bild, der Mund blieb stehen). Beim Sprechen nickt Maja leicht. Der gezeichnete Mund wurde in den Bildern ausgemessen und deckt jetzt das Lächeln von „steht“, „hört“ und „winkt“ vollständig ab.
- **Start-Sequenz: Maja im Raketenanzug (Stand 368).** Dietmar: „Das können wir als Start Sequenz für die App verwenden.“ - „Hier oben ist nur Stille zu hören, außer im Funkgerät.“ - „Oben Maja, darunter der Schriftzug in der Farbe und darunter kann das Ladezeichen kommen.“ Einmal am Tag, beim ersten Start: Maja schwebt im All, packt die Griffe ihres Raketenrucksacks (MMU) und zündet die Düsen; darunter erscheint der Schriftzug „Amateurfunk-Trainer“ (Trainer in Cyan) und ein Ladebalken. Dauer rund sieben Sekunden, ein Tipp beendet sie. Ton: Stille, drei weiche Gas-Stöße wie von den Stickstoffdüsen, bei 3,4 Sekunden Funkknacken mit leisem Rauschen und „CQ CQ“ in Morsezeichen im Hintergrund, danach wieder Ruhe (keine Stimme, kein Roger-Beep). Nur im Stil Verspielt und nie bei „Bewegung reduzieren“. Neu unter Einstellungen -> Allgemein: „Start-Sequenz“ (Mit Ton, Nur Bild, Aus) und der Knopf „Start-Sequenz ansehen“. Bild und Ton liegen in sounds/start/ (Imagine-Video, freigestellt, 6 Sekunden); lädt etwas nicht rechtzeitig, bleibt alles wie bisher.
- **Maja bewegt sich in 18 weiteren Posen (Stand 369).** Dietmar: „am PC ist noch immer das alte zu sehen“ und „Die neue Maja wäre hier auch noch schön“. Antenne, Applaus, Buch/Zeigen, Daumen, Nachdenken, Freude, Funkgerät, Gähnen, High-Five, Morsen, QSL, Rakete, Salut, Schlafen, Station, Staunen, Zwinkern und Herz laufen jetzt als Animation (sounds/maja-anim/, zusammen rund 20 MB). Sie werden erst bei Bedarf nachgeladen: bis dahin steht das bisherige Standbild, danach wechselt Maja ohne Sprung auf die Bewegung (Größe und Lage der Figur sind eingerechnet; ohne Netz bleibt das Standbild). Die Posen Freude, Daumen, Applaus, Rakete, High-Five und Staunen rollen oder schütteln nicht mehr, weil sich Maja selbst bewegt. Auf der Webseite (QSL-Karte) laufen die drei Posen ebenfalls als Animation und laden nach. Dazu: Bei Verspielt am PC sitzt die Reiterleiste unten jetzt genau auf den Kanten der Kacheln darüber (vorher 9 px breiter, in Polar sichtbar).
- **Antwortfarben auch im Dunklen (Stand 392).** Dietmar: „Ich habe hier bunt und mehrfarbig ausgewählt. Und siehst du, mehrfarbig, ich nicht.“ – „Da wird es weder bunt, noch grün, noch gelb, noch blau.“ Der Polar-Look vom 21.10. machte im Dunklen alle Antworten zu gleichem Glas mit weißen Buchstaben; die Farbwahl unter Anpassen → Antwortfarben war im Dunklen wirkungslos, am PC wie in der App. Jetzt: Buchstaben in der gewählten Farbe (Mehrfarbig: blau, orange, grün, lila; sonst die eine Farbe), die Antwort selbst als leicht getöntes Glas in derselben Farbe. Richtig/falsch/gewählt wie gehabt.
- **Petrol, Navy, Schlicht im Dunklen ohne Schiefer (Stand 392).** Dietmar: „um den Fragen rum ist es immer noch schiefergrau. Muss das so sein?“ Die dunklen Fassungen dieser drei Stile stammten aus der Graphit-Zeit. Im Polar-Look sind Rahmen, Tafel und Antworten jetzt Glas wie bei Bunt; was den Stil ausmacht, bleibt (Petrols Strich links und Türkis-Buchstaben, Navys dunkle Tafel, Schlicht ohne Farben). Auch die Knöpfe unter der Frage sind bei jedem Stil Polar.
- **Die drei Kacheln unter der Frage folgen gemeinsam der Form (Stand 392).** Dietmar: „der Button Forum, der ist auch wieder eckig“ – „wenn ich auf eckig umschalte, dann ist das Feld Forum eckig, aber die zwei Buttons rechts und links, die bleiben rund.“ Die Polar-Regel für die Kacheln (Glas, runde Ecken) kannte den Forum-Knopf nicht, und die Kacheln ignorierten die Form. Jetzt: Lektion, Forum und 50 Ohm gleich – Eckig = leicht gerundet wie die Antworten, Rund = rund.
- **Form „Eckig | Rund“: die gewählte Kachel ist im Polar markiert (Stand 392).** Dietmar: „wenn ich was auswähle, dann möchte ich das auch markiert haben.“ Im Polar-Fenster bekamen beide Kacheln dasselbe Glas, der türkise Rand der gewählten ging unter. Jetzt wie bei „Stil am PC“: türkiser Rand, Ring und Haken vor dem Namen.
- **Maus-Farbe bei Petrol, Navy und Schlicht (Stand 392).** Dietmar: „wenn ich auf Petrol umschalte und mit der Maus über der Frage gehe und gelb eingestellt habe, wird die Schrift nur schwarz.“ Beim Glas-Umbau dieser drei Stile hatte ich die Antwort unter der Maus auf helles Glas gesetzt; die gewählte Maus-Farbe aus Anpassen kam nicht mehr durch. Jetzt wie bei Bunt: Fläche in der Maus-Farbe, Schrift dunkel – auch beim Vorlesen und beim Mitlesen.
- **Maus: Rand und sanftes Aufleuchten gelten überall gleich (Stand 392).** Dietmar (Video): „sanftes Aufblenden und außenrum sitzt ein dünner gelber Rand. Obwohl ich gar keinen Rand eingestellt habe. Und bei den drei unteren Buttons … kommt die Farbe sofort.“ Befund: „Kein Rand“ wirkte im dunklen Polar nur auf den laufenden Rand, die Randfarbe wurde trotzdem gelb; „Feld leuchtet sanft auf“ griff bei Bunt nicht, bei den drei anderen Stilen schon, und die Kacheln unter der Frage hatten einen eigenen, schnelleren Übergang. Jetzt folgen Antworten und Kacheln in allen vier Stilen denselben zwei Einstellungen aus Anpassen: Kein Rand = wirklich kein Rand; Haken „Feld leuchtet sanft auf“ = überall weich, ohne Haken = überall sofort.
- **Einstellungen aufgeräumt (Stand 393).** Dietmar: „schau nochmal alles durch … damit es endlich einmal sauber aufgeräumt ist.“ Zusätzlich zum Reiter Vorlesen: **Lernen** sammelt jetzt, was beim Üben passiert – Blätter-Stand, Antwort zurücknehmen, Automatisch weiter, Formelblatt-Hinweis, Belohnung, dazu in der App Tagesziel und Lern-Modus (vorher unter Anpassen und Nachteilsausgleich). Die Wahl des **Begleiters** (Funki oder Maja) ist kein Ton und steht jetzt unter Anpassen → Begleiter. Die App-Überschrift über den Leisten heißt „Leisten“. Der **Nachteilsausgleich** behält, was wirklich dazu gehört (Mehr Zeit in der Prüfung, am PC Tastatur und Knöpfe) und zeigt oben zwei Wegweiser. Am PC verschwindet unter Energie der Kasten „Energiesparmodus des Handys“. **Zurücksetzen gibt es nur noch einmal** (Reiter Lernstand, mit Neustart-Stempel): Das alte „Alles zurücksetzen“ unter Wartung war ein drittes Zurücksetzen ohne Stempel – dort steht jetzt ein Knopf „Zu Lernstand“.
- **Gesamtprüfung „auf Herz und Nieren“ (Stand 393).** Dietmar: „schau dir die ganze App nochmal an, ob nicht noch irgendwo Glasfilter oder irgendwas … was irgendwas bremst.“ Neue Prüfung: Jeder eingeschaltete Zustand (an, gewählt, aria-pressed …) wird kurz weggenommen und das Aussehen verglichen – sieht er gleich aus, deckt etwas ihn zu. Über 32 Kombinationen (PC 6 Farbstile × Stile der Frage, PC wie die App, App 8 Farbwelten × 4 Stile der Frage, Handy über Link) und alle Reiter, Startseite und Fragerunde. Die Prüfung findet in der alten Fassung die zwei bekannten Fehler (gelernt/gemerkt ohne Farbe) und dazu einen dritten: den Knopf „Leisten unten ein/aus“ in der App, der seinen Zustand ebenfalls unter dem Glas verlor – behoben. Alle übrigen Meldungen sind Zustände, die anders angezeigt werden (Haken, Farbe von Hand). Dazu die Kontrastmessung über 23 Farbwelten erneut; übrig sind Verläufe mit Bild und ein abgeschalteter Knopf. Die laufende Stationsnummer im Lehrgang bekam einen Schatten.
- **Neuer Reiter „Vorlesen“ rechts neben Sounds (Stand 393).** Dietmar: „Ich finde die Einstellung nicht, wo ich am Handy einstellen kann, dass er automatisch jede Frage vorliest“ – sie stand unter Nachteilsausgleich. Sein Vorschlag: „rechts neben Sound den Reiter Vorlesen … alles, was mit Vorlesen zu tun hat, Stimme und so weiter. Und Sounds ist alles, was mit diesen Pieptönen und Maja und Fanfare zu tun hat.“ Unter Vorlesen stehen jetzt: Vorlese-Stimme mit Sprachmodul und Thorsten (App), Stimme mit Geschwindigkeit und Klang, Fragen und Antworten („Jede Frage automatisch vorlesen“ …), Mitlesen, Schrift beim Vorlesen. „Töne beim Tippen“ (App) wandert von Anpassen zu Sounds, „Statistik senden“ vom Nachteilsausgleich zu Allgemein. Im Nachteilsausgleich führt ein Knopf „Zu Vorlesen“ hinüber. Die Kästen werden nur umgehängt – alle Einstellungen bleiben, wie sie sind.
- **App: „Gelernt“ und „Merken“ an der Frage zeigen wieder Farbe (Stand 393).** Dietmar vom Handy: „wenn ich einen als gelernt abhake oder markiert habe, hat der Button keine Farbe.“ Die runde Knopfleiste der App gab allen Knöpfen dasselbe Glas – auch den eingeschalteten. Jetzt: gelernt grün, gemerkt rot, Notiz orange, wie am PC; in jedem Stil, hell wie dunkel.
- **App: die eingestellte Acapela-Stimme wird benutzt (Stand 393, braucht neue AAB).** Dietmar: „Seltsam, es verwendet Acapela, aber nicht die Stimme, die ich ausgewählt habe.“ In seinen Android-Einstellungen steht „Deutsch (Deutschland, JULIA)“ – Acapela führt die Stimme als Variante der Sprache. Die App stellte das Modul fest auf de-DE ein und verlor damit die Variante; Acapela nahm seine erste deutsche Stimme. Jetzt (Stimme.java) der Reihe nach: Sprache aus den Einstellungen des Moduls mit Variante (bei Bedarf direkt aus der Android-Einstellung gelesen), dann die Standardstimme des Moduls, dann die Standardsprache, erst zuletzt de-DE.
- **App: Weg zurück zur Handy-Stimme, auch bei Acapela (Stand 393, 31.10.2026).** Dietmar: „Mein Acapela funktioniert wieder und ich habe das auch im Handy eingestellt, aber der Trainer verwendet das nicht.“ Auf seinem Bild: Sprachmodul Acapela gewählt, darunter Thorsten (Piper) aktiv – und keine Stimmenliste. Acapela nennt Android keine einzelnen Stimmen; die Liste blieb leer, und nur aus dieser Liste heraus ließ sich Thorsten abwählen. Thorsten las also weiter Fragen und Antworten. Jetzt steht unter Sounds immer die Zeile „Stimme des Handys“ (mit Anhören) neben Thorsten, und der Text sagt, wer gerade spricht. Ist das Modul bereit, nennt aber keine Stimmen, heißt es nicht mehr „nicht erreichbar“, sondern: es spricht mit der Stimme aus seiner eigenen App.
- **Merkliste macht dort weiter, wo du aufgehört hast (Stand 394).** Ein Tester: „Gut wäre auch, wenn man den Herzchendurchlauf beim nächsten Mal fortsetzen kann, hab nur die Hälfte geschafft und der Stand ist dann glaube ich weg.“ Stimmt: „Merkliste lernen“ fing immer vorne an, und eine normale Runde überschrieb den Merkposten, weil sich beide denselben Platz teilten. Jetzt hat die Merkliste einen eigenen Merkposten (je Benutzer und Prüfungsziel). Ist sie angefangen und nicht fertig, fragt „Merkliste lernen“: „Merkliste weiterlernen? Du warst bei Frage 12 von 30 deiner Merkliste …“ mit „Weiter bei Frage 12“ oder „Neu beginnen“. Inzwischen entfernte Herzen fallen heraus, neu gemerkte Fragen kommen hinten dazu. Ist die Merkliste durchgespielt, verschwindet der Merkposten. Die normale Runde und ihr „Weiterlernen?“ bleiben davon unberührt.
- **Maja liest die Prüfungsfragen vor – Sprachpakete zum Herunterladen (Stand 394).** Dietmar: „mit diesem MP3-File, das klingt bei Weitem besser als dieses Piper … Wobei ich bei dem Piper sogar sagen würde, das lassen wir noch drin. Wir bieten dann aber die anderen Sprachpakete dann zum Download an.“ und „Die Klasse N mit den Fragen und den Antworten. Bei den anderen Klassen nur die Fragen. Hier müssen wir ergänzen, dass die Antworten noch folgen.“ Unter Einstellungen → Vorlesen steht ganz oben „Majas Stimme – Sprachpakete“: Fragen Klasse N (38 MB), Antworten Klasse N (87 MB), Fragen Aufbau N auf E (31 MB), Fragen Aufbau E auf A (58 MB), jeweils mit Laden/Entfernen und Fortschrittsbalken; die Pakete für die eigene Klasse sind markiert; darunter „Antworten Aufbau N auf E und E auf A folgen“. Aufgenommen mit Grok (Stimme Carina), ohne Effekte, Abkürzungen buchstabiert, Formeln in Worten. Ein geladenes Paket bleibt auf dem Gerät (Browser-Zwischenspeicher); „Vorlesen“ und „Jede Frage automatisch vorlesen“ nehmen dann Majas Aufnahme, bei den Antworten erkannt am Text (der Trainer mischt die Reihenfolge), mit kurzer Pause zwischen den Antworten und der gelben Marke wie bisher. Fehlt eine Aufnahme, liest wie bisher Thorsten bzw. die Gerätestimme; der Haken „Maja liest vor, wenn das Paket geladen ist“ schaltet es ab. Die Pakete liegen im eigenen Cloudflare-Projekt „maja-sprache“ (sprache.amateurfunk-trainer.com), damit die Trainer-Uploads klein bleiben. Der Service-Worker räumt die Sprachpakete bei einem Update nicht mehr weg (sw.js).
- **Fehler je Prüfungsziel (Stand 433, 05.11.2026).** Dietmar (Video, Handy): „Fehler werden mitgenommen! Wenn ich in N Fehler mache, zeigt es Direkteinstieg die Fehler an und bei E auf A auch. Das muss getrennt werden!“ Und zur Klarstellung: „Bei Direkteinstieg Klasse E wird es nicht getrennt, da Betrieb und Vorschriften da noch dazu gehören.“ (Bundesnetzagentur: Klasse N = Betrieb, Technik, Vorschriften; Direkteinstieg E = dazu Technik E; E → A = Technik A.) Ursache: Es gab eine einzige Fehlerliste, die in jedem Ziel mitgezählt wurde; zudem füllte „Fehler üben“ die Runde mit beliebigen anderen Fragen auf, wenn im Ziel keine Fehler lagen. Jetzt zeigen Kachel, Zahl in der Leiste, „Fehler üben“ und die Knöpfe in der Auswertung nur Fehler, deren Frage zum gewählten Ziel gehört: Klasse N die Fragen VA bis NK, N → E die Fragen EA bis EK, Direkteinstieg E beides, E → A die Fragen AA bis AK. Fehler aus N tauchen also in E → A und N → E nicht auf; im Direkteinstieg E erscheinen sie, weil die N-Fragen dazugehören. Ein richtig beantworteter Fehler verschwindet überall dort, wo seine Frage vorkommt; „Fehlerliste löschen“ leert die Fehler des gewählten Ziels. Ohne eigene Fehler im Ziel kommt „Gerade keine Fehler zum Wiederholen“. Gespeichert wird weiter eine Gesamtliste (alte Fassungen, Sicherung, Abgleich und Server-Datei unverändert); die Fehler anderer Ziele bleiben beim Speichern unberührt stehen. Nichts wird gelöscht. (Das Feld „errziel“ in Server.js, das mit dem ersten Stand 433 hochgeladen wurde, wird nicht benutzt und ist harmlos.)
- **„Lernen aktiv für“ gilt jetzt für jedes Prüfungsziel einzeln (Stand 432, 05.11.2026).** Sabine (E → A, Handy): „Fehler üben 7“, danach „Keine Fehlerfragen gefunden“, und die 2-Minuten-Runde sagte „Für diese Auswahl gibt es gerade keine Fragen“. Ursache: Die Haken Vorschriften, Betrieb und Technik galten für alle Ziele zugleich; bei N → E und E → A gibt es aber nur Technik (Dietmar: „Nur bei der Klasse N oder Direkteinstieg auf E ist Betrieb und Vorschriften vorhanden“), und war Technik abgewählt, blieb der Stapel leer. Jetzt merkt sich jedes Ziel seine Auswahl selbst (neue Ziele beginnen mit allen Teilen), es werden nur Teile angezeigt, die es im Ziel gibt, und der letzte vorhandene Teil lässt sich nicht abwählen. Liegt nach einem Wechsel nichts Gewähltes im Ziel, werden alle Teile des Ziels angeschaltet und ein kurzer Hinweis erscheint („Technik war abgewählt – für dieses Ziel sind jetzt alle Teile an“). Beim ersten Start nach dem Update gilt die bisherige Auswahl für das gerade gewählte Ziel; der alte Speicherplatz bleibt unangetastet stehen. Fortschritt, Fehlerliste und XP werden nicht verändert; „Cache leeren“ behält die neuen Einträge.
- **Ergebnis teilen mit eigener Ergebnis-Seite und neuem Bild (Stand 431, 05.11.2026).** Dietmar (Bild von 50Ohm): „Können wir das in ähnlicher Form übernehmen und wie würdest du das gestalten?“ Das Teilen-Bild ist neu gezeichnet: heller Polar-Stil mit Konfetti, schräg liegendem Antwortbogen (Teile mit Haken, Datum, Zeit, „Rufzeichen: beantragt“ und Antwortraster mit grünen und roten Kreuzen), dem Siegel als Stempel, unten Schriftzug „Amateurfunk-Trainer“ in Dunkelblau und Türkis; darunter die Karte mit den Ergebnissen je Teil (Probeprüfung) oder dem Raster der Fragen (Übungsrunde) und der Link in Türkis. Der geteilte Link öffnet jetzt die neue Seite amateurfunk-trainer.com/ergebnis/ mit Tabelle je Teil, Konfetti und „Selbst üben“; das Ergebnis steckt hinter dem „#“ im Link (der Browser schickt es nie an einen Server, es wird nichts gespeichert), die Seite ist für Suchmaschinen gesperrt und trägt den Hinweis „Übungsergebnis, keine amtliche Prüfung“. Auch Übungsrunden, Nachprüfung und „Weiter üben“ lassen sich teilen (Stempel gelb bzw. blaugrau). Das Siegel: „PRÜFUNG“ und „BESTANDEN“ sitzen jetzt mit Abstand zum Rand. Dazu auf Dietmars Wunsch in Hell am PC: **Start-Knopf gefüllt in der Arktis-Farbe, genau wie Sichern und Einlesen** („Den Start Button in Arktis möchte ich genau in der Farbe haben“) und **der Schleier hinter der Knopfleiste unten (Abbrechen, Zurück, Weiter …) ist weg** – die Knöpfe stehen frei auf der Seitenfarbe.
- **Menü „Mehr“: nur noch ein X zum Schließen (Stand 430, 05.11.2026).** Dietmar (Bild): „Rechts oben im Eck ist das X in Rund und Viereckig.“ In der breiten PC-App-Ansicht lagen zwei Schließen-Knöpfe übereinander – der alte PC-Knopf und das X in der Kopfzeile. Der alte ist weg; das X der Kopfzeile folgt der Form (rund bei „Rund“, eckig bei „Eckig“).
- **Prüfungssimulator: „Weiter“ nach dem letzten Teil-Ende, Arktis Blau, Start-Knopf, Lupe, Bilder beim Vorlesen (Stand 429, 05.11.2026).** Dietmar (Video): „Prüfungssimulation mit 0 Fehler bestanden … das Fenster mit der Auswertung sitzt zu tief und bei ‚Weiter‘ geht es nicht weiter. Hier müsste es weiter mit Betrieb, Technik oder Vorschriften gehen.“ Ursache: Der Knopf „Weiter“ war beim Start an die alte Funktion gebunden; der Prüfungssimulator ersetzt sie (nach der 25. Frage Zwischenergebnis, „Weiter zu Betrieb“) – der Klick umging das und zeigte die Rundenauswertung mit der Knopfleiste darüber. Jetzt gehen Weiter, Zurück, Start und Fehler üben über den aktuellen Namen; nach der letzten Frage bleibt die Knopfleiste weg. Dazu: **Arktis Blau ist der Standard** (Blau, Grün, Türkis in dieser Reihenfolge); **Knopfleiste unten in Arktis ohne weißen Kasten** (Verlauf in der Seitenfarbe, farblich passende Knöpfe, füllt die Breite wie in Polar – der weiße Streifen lief rechts und links über); **Start-Knopf wie die anderen** (Glas-Pille, Farbe nur noch im Zeichen und in der Zahl); **Lupe an jeder Bildantwort auch in der klassischen PC-Ansicht** – dort wurde sie nie angelegt, deshalb öffnete sich auch die große Ansicht mit dem Faktor aus dem Nachteilsausgleich nicht (Dietmar: „Bei den Bildern fehlt wieder die Lupe. Und Nachteilsausgleich Bild vergrößern funktioniert nicht!“); **Bilder beim Vorlesen kurz vergrößern** (Einstellungen → Vorlesen, Haken und Dauer 3 bis 15 Sekunden, Standard an, 5 s): Nach „Antwort A“ (und nach der Frage, wenn sie ein Bild hat) erscheint das Bild groß mit „noch 4 s“ und Balken; das Vorlesen wartet, Tippen oder Esc beendet die Wartezeit, Stop schließt das Bild.
- **Nur noch zwei Stile: Arktis (hell, mit Polar-Effekten) und Polar (Stand 428, 05.11.2026).** Dietmar (Bild vom PC in Polar): „Wie würde das in Hell mit solchen Effekten aussehen?“ – nach Vorschau am PC und am Handy: „Hell-mit-Polar-Effekten wird Standard und Polar sind die einzigen Style die es gibt. Die Farbe kann in den Einstellungen verändert werden. Papier Warm, Grey Mode, Klar Kontrastreich, Luftig und Hell bitte komplett entfernen.“ – Farben: „Grün, Blau … Violett und Orange kann raus.“ Den Namen gab Dietmar: „Nenne es nicht Light Mode sondern Arktis. Das passt Namentlich besser zu Polar.“ Arktis hat einen Farbverlauf als Hintergrund, Kästen aus Glas (halb durchsichtig, heller Rand, weicher Schatten) und runde Knöpfe – am PC (klassische Ansicht) und in der App bei Sachlich, auch im Handy-Link. Die Farbe von Arktis wählst du unter Einstellungen: am PC Allgemein → Farbstil, in der App Anpassen → Farbe; zur Wahl stehen Türkis (Standard), Grün, Blau und Polar. Verspielt hell behält seine Formen und nimmt die gewählte Farbe an. Entfernt: Light Mode, Green, Blue, Orange, Grey, Luftig, Klar und Papier (samt ihren Stilregeln für Luftig, Klar und Papier). Wer einen davon eingestellt hatte, bekommt Arktis – aus Green wird Arktis Grün, aus Blue Arktis Blau, alle anderen Arktis Türkis. Der erste Start ist jetzt Arktis (vorher dunkel), Besucher über den Link sehen Arktis statt Blue Mode.
- **App hell: Türkis dunkler, Knöpfe besser lesbar (Stand 427, 05.11.2026).** Dietmar: „Wie würde es aussehen wenn wir das Türkis in dunkel türkis ändern“ – nach Vorschau mit drei Fassungen (heute, mittel, dunkel): „es dunkle sieht schon ganz gut aus das rechte“. In der hellen App-Ansicht (Verspielt und Sachlich, auch Handy-Link) ist das Türkis jetzt #097E7A statt #0FB7B2: Knöpfe „Üben“ (Videolehrgang, Lehrgänge), „Kopieren“ (Gruppenraum), Symbole, Balken und der Schriftzug „Trainer“. Weiße Schrift auf den Knöpfen lag bei 2,5:1, jetzt 4,9:1. Die dunkle Ansicht (Polar) und der PC bleiben unverändert. Dazu: die Schilder „Betrieb“ und „Technik“ auf der Startseite von Verspielt hell (3,4:1 und 4,3:1, jetzt 5,0:1) und das Grün, das an 41 Stellen fest im Code stand („92 %“ im Merkblatt, „Bestanden“, „Vorhanden“ …): #15803d → #147a3a, auf dem grauen Grund der Einstellungen jetzt 4,8:1 statt 4,4:1. (Im Prüfprotokoll 426 stand das Merkblatt schon als erledigt – das stimmte nicht, Stand 426 hatte nur die Farbvariable geändert.)
- **Prüfungssimulator: kein Auto-Weiter mehr, und nie zwei Fragen auf einmal (Stand 426, 04.11.2026).** Dietmar (App): „Er springt nach dem Antippen oft zwei Fragen weiter (überspringt eine) … manchmal auch, wenn ich gar nicht getippt habe.“ Drei Ursachen behoben: (1) Im Prüfungssimulator blättert der Trainer nur noch von selbst, wenn der neue Haken „Auch im Prüfungssimulator“ (Nachteilsausgleich → Automatisch weiter) gesetzt ist – Standard aus, wie am Prüfungstag. (2) In der App hielt ein Tipp, der mit dem Sekundentakt der Uhr zusammenfiel, die Uhr nicht an; sie blätterte eine Sekunde später noch einmal um. Die Uhr räumt sich jetzt selbst auf, die App übergeht das Anhalten per Flagge statt über einen zeitlichen Umweg. (3) „Weiter“ und „Zurück“ nehmen innerhalb von 300 ms nur einen Schritt an – doppelte Ereignisse (Uhr und Klick, zwei Tastenhörer für Pfeil rechts am PC bei Tastaturbedienung) blättern nie mehr zwei Fragen. Die Uhr wartet in der App wieder auf Majas und Pipers Aufnahmen.
- **Lesbarkeit: 23 Kontraststellen auf WCAG AA gehoben (Stand 426, 04.11.2026).** Prüfung mit axe in acht Ansichten (PC hell, Polar, App Verspielt dunkel, App Sachlich hell, App klein, Tablet, Handy-Link, PC-App). Hell: Grün und Orange als Schrift (Auswertung „23 von 25 sitzt“, „Es reicht – aber knapp“, Schild „Zu lernen“, „aktiv“, „Vorhanden“) von 3,5:1 bzw. 2,7:1 auf mindestens 4,6:1 (Grün auch auf dem grauen Grund der Einstellungen, „92 %“ im Merkblatt); Rot als Schrift („7 Fragen“ in „Wo es klemmt“, 4,2:1) auf 5,0:1; Titel „Prüfungssimulator“ im hellen Fenster (2,2:1); Abschnittstitel der App-Startseite (4,0:1); Notiz-Fußzeile; Platznummern unter Benutzer (2,4:1); „Schließen“ im Erklär-Fenster (4,4:1 → 5,4:1); App-Startseite: Tage bis zur Prüfung (2,3:1), Chips „15 Fragen am Tag“ und „dran“ (3,0:1), „Lernstand zurücksetzen“ (3,5:1), Hinweise in den Einstellungen (4,3:1) – alle jetzt ≥ 4,8:1. Dunkel (Polar): Prüfungsuhr „45:00“ am PC und in der App-Leiste (weiß auf Cyan, 2,6:1), „Lernstand zurücksetzen“ (3,3:1), Fragenzahl je Lektion im Unterricht (4,3:1), „Trainer kostenlos herunterladen“ im Gruppenraum (Mint auf Grün, 3,6:1). Bewusst nicht geändert: der türkise Markenton der App-Knöpfe („Üben“, weiß auf Türkis 2,5:1) und der Schriftzug „Trainer“ – das wäre eine Umgestaltung, keine Korrektur.
- **Geschwindigkeit: die Probe spricht Maja, wenn Maja vorliest (Stand 426, 04.11.2026).** Dietmar (App, Einstellungen → Vorlesen → Stimme): „Wenn ich hier die Geschwindigkeit ändere, dann spricht mein Android-Handy.“ Die Probe nach dem Umstellen kam immer von der Handy- bzw. Piper-Stimme, obwohl Maja die Fragen liest. Liest Maja (Sprachpaket an), spricht jetzt sie die Probe im neuen Tempo: die gerade offene Frage, sonst die erste Frage des Pakets. Ohne Maja wie bisher.
- **Prüfungssimulator: Vorlesen hört auf, sobald eine Antwort angetippt ist (Stand 426, 04.11.2026).** Dietmar (Video): „Beim Prüfungssimulator spricht Maja weiter, obwohl ich die Antwort schon geklickt habe.“ In der Prüfung wurde nach dem Antippen nur die Rückmeldung („richtig/falsch“) unterdrückt, das laufende Vorlesen der Antworten lief weiter. Jetzt hält das Vorlesen an (Majas Aufnahmen, Piper und Browser-Stimme), auch im verdeckten Unterricht.
- **App: Prüfungssimulator-Fenster unten nicht mehr „abgeschnitten“ (Stand 426, 04.11.2026).** Dietmar (Bild vom Handy): „Das Fenster ist noch unten sehr abgeschnitten.“ In der App ist das Fenster bildschirmhoch, der Inhalt aber kürzer; darunter schien der Fenster-Hintergrund als Band durch. Der Inhalt füllt jetzt die Höhe. PC unverändert.
- **Lernstand im Konto wurde leer – behoben (Stand 425, 04.11.2026).** Dietmar: „Offensichtlich hat irgendetwas meinen Lernstand gelöscht“ – „Erst seit dem mein PC läuft ist er da.“ Ursache, nachgestellt: Der Abgleich mit dem Konto lief 3,5 Sekunden nach dem Start, auch wenn der Trainer da noch auf seine Datei (/api/userdata) wartete – in der App beim Kaltstart, am PC bei beschäftigtem Server. Der Schnappschuss schrieb dabei den noch leeren Arbeitsspeicher über Lernfortschritt, Fehlerliste und Lernbedarf und lud diesen leeren Stand ins Konto; alle anderen Geräte holten ihn sich. Jetzt: Vor dem Laden des Lernstands wird nichts gespeichert und nichts abgeglichen (`afuLernstandGeladen`); der erste Abgleich wartet auf das Laden. Dazu wird „Aus Datei einlesen“ bis zum Neuladen vom Abgleich abgeschirmt und der Arbeitsspeicher sofort nachgezogen (sonst konnte ein Abgleich in den 1,2 s bis zum Neuladen die eingelesene Datei wieder überschreiben). Lernstand-Worker **Version 2**: ein Stand ohne eine einzige beantwortete Frage überschreibt keinen Stand mit 20 oder mehr – außer bewusstes Zurücksetzen (Neustart-Stempel) oder „erzwingen“; der Trainer vereint dann beide Stände. Das schützt auch Handys mit der alten App.
- **PC, Sachlich: Fragerunde so groß wie bei Verspielt (Stand 424).** Dietmar (zwei Bilder): „Sachlich muss die gleiche Ansicht haben. Die fällt gestimmt auf, das die Fragerunde bei Sachlich zu klein ist.“ Am PC ist Sachlich die klassische Ansicht; dort wurde die Größe der Runde aus der Höhe des Hauptmenüs gerechnet und beim Start nicht neu bestimmt. Jetzt rechnet die Runde wie die Runde der App-Ansicht (Verspielt) und wird beim Start und beim Ende neu eingepasst; das Suchfeld oben ist in der Runde ausgeblendet wie bei Verspielt, damit die Kopfzeile einzeilig bleibt. Gilt nur für „Anzeigegröße: Automatisch“.
- **PC: Prüfungstermine kompakt im Kasten „Prüfungstermin“ (Stand 423).** Dietmar (Bild): „hier wird viel Platz verschenkt“ – gewählt „Noch kompakter“. Ort, Hinweis und Quelle stehen in einer Zeile unter dem Datumsfeld, darunter „Frei:“ und „Ausgebucht“ mit den Terminen in einer Reihe; kein eigener Rahmen mehr. App und Handy-Link unverändert.
- **Prüfungstermin: auch ausgebuchte Termine zum Antippen (Stand 422, 04.11.2026).** Dietmar: „ich habe am 21.11. Das sollte wenn er ausgebucht ist, auch so angezeigt werden.“ Im Fenster „Prüfungstermin“ stehen unter den freien Terminen die ausgebuchten, grau mit „ausgebucht“. Wer schon angemeldet ist, tippt seinen Termin an; dann steht dort „dein Termin · ausgebucht“. Webseite: ausgebuchte Termine nicht mehr durchgestrichen, sondern lesbar mit „· ausgebucht“.
- **„Antwort zurücknehmen“ auch im Nachteilsausgleich (Stand 421).** Dietmar: „im Trainer Online übern Link finde ich unter Nachteilsausgleich nicht Antwort zurücknehmen“ – gewählt „Ja, zusätzlich dort“. Der Schalter steht jetzt im Nachteilsausgleich direkt unter dem Wegweiser und weiter unter Lernen; beide sind derselbe Schalter.
- **Prüfungstermine der Bundesnetzagentur zum Antippen (Stand 421, 04.11.2026).** Dietmar: „Im Menü sollte man auch die Bundesnetzargentur Ort auswählen können.“ – „Das muss von der Pdf automatisch übernommen werden mit der Quelle dazu“. Im Fenster „Prüfungstermin“ (App, Handy-Link) und am PC unter dem Datumsfeld: Prüfungsort der BNetzA wählen, die freien Termine erscheinen mit Uhrzeit (Vormittag, Mittag) und Einschränkung („nur Erstprüfung Klasse A und E“, „nur Morseprüfung“); antippen trägt den Termin ein. Darunter Stand und Quelle (PDF der Bundesnetzagentur). Die Daten liest der Dienst täglich aus dem PDF der BNetzA. Ohne Netz zeigt der Trainer den zuletzt geladenen Stand; Datum selbst eintragen geht wie bisher. Ort und Wahl gelten je Benutzer-Platz.
- **Vorlesen: „Antwort A“ bis „Antwort D“ abschaltbar (Stand 420).** Dietmar: „können wir das so machen dass der Buchstabe bei den Antworten z.b Antwort a Antwort b Antwort c Antwort d dass man das weglassen kann“. Neuer Haken unter Einstellungen → Vorlesen → Fragen und Antworten: „„Antwort A“ bis „Antwort D“ mit vorlesen“ (Standard an, wie bisher). Ohne Haken liest Maja und die eingebaute Stimme nur den Text der Antwort, in Stolpersteine „Richtig ist: …“. Bei Antworten, die nur ein Bild sind, bleibt der Buchstabe. App, Handy-Link und PC.
- **App, Stil Sachlich: Tagesziel-Ring passt wieder (Stand 419).** Dietmar (Bilder Sachlich und Verspielt, „173 von 25“): „bei sachlich passt das nicht ganz“. Der Ring war in Sachlich nur 66 Punkte groß und saß oben links im 86er Feld, die Zahl stand über dem Ring hinaus. Jetzt füllt er das Feld wie in Verspielt; ab vier Stellen wird die Zahl etwas kleiner.
- **App und Handy-Link: „Bilder vergrößern“ im Nachteilsausgleich (Stand 418).** Dietmar (Bild vom Nachteilsausgleich der App): „Vergrößern fehlt“ – gewählt „A und B“. Mit „Stärker vergrößern“ steht das Bild der Frage gleich größer da (je Stufe 45, 60, 78 oder 96 % der Breite; vorher bei Schaltzeichen nur etwa 25 Punkte breit), und die Lupe öffnet es gleich in der gewählten Stufe; mit einem Finger verschieben, mit zwei Fingern weiter vergrößern. Am PC unverändert.
- **App: Besucherzähler ausgebaut (Stand 418).** Dietmar: „Besucherzähler können wir ausbauen. Das verwirrt einen nur“ – gewählt: nur in der App (dort stand immer 0). Im Browser bleibt er.
- **iPhone und iPad: Maja liest wieder vor, auch nach der Pause (Stand 417).** Tester Michael (iPhone, Chrome, mit Video): „wenn er auf Stop / Pause klickt läuft es danach ohne Sprache einfach so weiter. Maja liest danach weder die Frage noch die Antwort durch.“ Ursache: Auf iPhone und iPad (auch Chrome ist dort Safari) darf eine Seite einen Ton nur abspielen, wenn ein Tipp ihn auslöst. Jede neue Aufnahme wurde außerhalb des Tipps abgelehnt, das Vorlesen war sofort vorbei, und der Durchlauf lief stumm weiter. Jetzt nimmt das Vorlesen dort immer denselben Tonspieler, der beim ersten Tipp freigegeben wird. Nachgestellt mit der iPhone-Regel: vorher 0 von 39 Tönen, jetzt spricht Maja vor und nach der Pause. Android und PC bleiben unverändert.
- **Majas Stimme ist einfach da – App, Handy-Link und PC (Stand 416).** Ein Tester: „Das ding rennt da nur so durch!! Von Frage zu Frage ohne Antwort und das in einem Tempo!“ Dietmar: „Ohne Stimmenpaket, kein Vorlesen!“ – „Der Benutzer darf davon nichts mitbekommen, das da Stimmen nachgeladen werden. Die sind einfach vorhanden, wenn man die Klasse ausgewählt hat.“ – „Sie laden spätestens nach, wenn man auf vorlesen klickt.“ – „Der Button Start, würde auch gehen.“ Die Stimmen der eigenen Klasse (Fragen und Antworten zusammen) laden still beim Start, beim Klassenwechsel und bei jeder gezeigten Frage; der Teil mit der gerade gezeigten Frage kommt zuerst. Fehlt er beim Vorlesen noch, wartet das Vorlesen ohne Meldung, bis er da ist, dann spricht Maja (im Test nach 4 bis 9 Sekunden auf einem frischen Gerät). Ohne Netz und ohne Stimme wird nicht vorgelesen. Auch „Entfernen“ hält die Stimmen der eigenen Klasse nicht mehr fern. Wer „Maja liest vor“ ausschaltet, hört wie bisher die eingebaute Stimme.
- **Stolpersteine und Auto rasen nicht mehr durch (Stand 416).** Ging das Vorlesen schief, war es nach Sekundenbruchteilen vorbei und der Durchlauf sprang alle zwei Sekunden weiter. Jetzt wartet er auf Majas Stimme; kommt keine, bleibt jede Frage so lange stehen, dass man sie lesen kann (6 bis 20 Sekunden). Die Frage „Majas Stimme laden / Ohne Maja losfahren“ vor Auto entfällt.
- **Einstellungen → Vorlesen: Karte „Majas Stimme“ ohne Pakete (Stand 416).** Gewählt: Vorschlag A. Keine Liste mit Paketen, MB, Laden und Entfernen mehr, nur „Maja liest vor“ und „Maja sagt nach deiner Antwort, ob sie stimmt“.
- **Zurücksetzen leert auch „Geraten oder gewusst?“ (Stand 416).** Dietmar (Bild der Auswertung): „müsste das nicht auch einen Reset haben?“ Die Antwortzeiten (schnelle Antworten, Trefferquote) blieben nach dem Zurücksetzen stehen. Jetzt sind sie mit weg.
- **App, Stil Sachlich: Startkarte in Polar-Blau, Wellen aus der Ecke (Stand 415).** Dietmar: „Schwarz sieht sehr Dominant aus. Der Polar Style würde besser dazu stimmen.“ – gewählt: „A Polar Blau“. Die Karte „Neue Runde“ hat jetzt den blauen Polar-Verlauf, das VFO-Bild liegt hell darin. Dietmar: „Verlege die Wellen vom FVO wieder weg und setze es oben rechts ins Eck, so das der Ursprung von den Wellen (Mittelpunk) nicht zu sehen ist und nur die Ausläufer ins Bild laufen“: Der Mittelpunkt der Funkwellen liegt jetzt außerhalb der Karte oben rechts, es laufen nur die Bögen ins Bild. Gilt auch im Handy-Link.
- **App und Handy-Link, Stil Sachlich: Prüfungstermin nur noch einmal (Stand 415).** Dietmar: „Wir haben zweimal Prüfungstermin eintragen … das obere unterhalb der Klasse muss raus.“ Der Knopf unter der Klasse ist weg (im Handy-Link auch die Pille „Termin eintragen“, Dietmar: „Ja, auch raus“). Die Karte „Prüfungstermin“ weiter unten bleibt und öffnet den Termin wie bisher. Verspielt und der PC sind unverändert.
- **App, Stil Sachlich: Funkgerät statt Antennenmast in der Startkarte (Stand 414).** Dietmar: „Bei sachlich haben wir so ein antennenmast drin der ist total schlecht gezeichnet“ – nach mehreren Vorschlägen sein eigenes Bild (Meta, Funkgeräte-Front in Cyan, ohne Schriftzug), gewählt: „Cyan mit VFO“. Die Karte „Neue Runde“ ist jetzt dunkel; rechts sieht man den großen VFO-Knopf, nach links läuft das Bild ins Dunkle aus, damit die Schrift lesbar bleibt. Der gezeichnete Mast ist weg. Die Funkwellen laufen wie bisher animiert, jetzt vom VFO-Knopf aus (Dietmar: „Die Wellen wie davor auch animiert in dem gleichen Style“ – „Vom VFO-Knopf aus“). Verspielt (Maja) und der PC sind unverändert.
- **App: Zurücksetzen hält jetzt beim ersten Mal (Stand 413).** Dietmar: „beim zurücksetzen bleiben die Runden“ – „beim 2 mal war es weg“. Ursache gefunden und nachgestellt: Gleich nach dem Löschen legte die App ihre interne Sicherung an – mit dem alten Lernstand aus dem Arbeitsspeicher und dem noch vollen Verlauf. Diese Sicherung trug schon den neuen Zurücksetzen-Stempel; 15 Sekunden nach dem Neuladen holte die App sie zurück (Verlauf, Fortschritt, angefangene Runde). Jetzt werden Arbeitsspeicher, Verlauf und die gemeinsamen Ablagen zuerst geleert, die Sicherung ist danach leer. Außerdem löscht das Zurücksetzen jetzt auch angefangene Runden (je Prüfungsziel und Merkliste); im Fenster steht das mit dabei.
- **PC: „Bilder vergrößern“ auch im Nachteilsausgleich (Stand 412).** Dietmar: „Eigentlich gehört das unter Nachteilausgleich rein oder doppelt bei Beamer und Nachteilausgleich.“ – gewählt: doppelt. Derselbe Kasten steht jetzt bei Nachteilsausgleich und bei Beamer; beide zeigen und ändern dieselbe Einstellung. Der Erklärsatz sagt jetzt, was die Einstellung seit Stand 407 macht: „Klickst du auf die Lupe an einem Bild, wird es groß angezeigt. Hier wird eingestellt, wie groß. Mit der Maus darüber wächst es immer nur ein wenig.“ In der App und am Handy-Link bleibt der Kasten weg (dort zeigt die Lupe das Bild ohnehin bildschirmbreit, mit Zwei-Finger-Zoom).
- **PC: Reiter Energie wieder gefüllt (Stand 411).** Dietmar (Bild vom leeren Reiter): „ist das Normal das bei dem Reiter Energie nichts drin ist am Desktop?“ – Nein: Seit Stand 393 steckte der ganze Reiter im Kasten, der nur am Handy erscheint. Jetzt fehlt am PC nur der Kasten „Energiesparmodus des Handys“; „Ruhiger Modus“ (Automatisch / Immer an / Immer aus) und „Zwischenspeicher“ (Cache leeren) sind wieder da. Am Handy unverändert.
- **PC: Suchfeld fest in der Kopfleiste, klassisch breiter (Stand 410).** Dietmar: „Beim aufpoppen der Suche wird das eine lange Leiste. Ich finde das so nicht so schön“ – „Baue die Suche oben rechts neben den Button Forum mit ein“ (mit gelb markierter Stelle) und „Bei Sachlich sieht es ähnlich aus. Hier können wir den Platz auch ausnutzen.“ In der App-Ansicht am PC steht das Suchfeld jetzt fest in der Kopfleiste links neben „Forum“ (bis 620 Punkte breit), statt als Leiste über die ganze Breite aufzuklappen; der Knopf „Suche“ setzt den Cursor hinein. In der klassischen Ansicht wächst das Suchfeld in die freie Fläche bis vor die Knöpfe rechts (bis 520 Punkte) und schrumpft bei schmalen Fenstern wie bisher. Handy und Handy-Link unverändert.
- **Maja: alle Frequenzen und Uhrzeiten neu, auch AE405/AE406 (Stand 409).** Die letzten 67 Antworten und die Fragen AE405/AE406 sind neu bei Grok aufgenommen. AE405/AE406 heißen jetzt nach Dietmars Vorschlag („Besser wäre 14,07243“) „14 Komma null sieben zwei vier drei Megahertz“; Dietmar hat sie angehört: „Ja, das kannst so lassen“. Damit sind alle 207 Aufnahmen ersetzt. Geladene Pakete A-Fragen und A-Antworten holen sich still den neuen Korrektur-Teil (zusammen etwa 5,5 MB).
- **Maja: „Das ist richtig.“ / „Das ist leider falsch.“ (Stand 408).** Dietmar: „Die 2 x 3 Sätze mit richtig und falsch sind mir zu lebhaft. Ich möchte eine einfache Version davon.“ Statt je drei lebhafter Sätze im Wechsel sagt Maja jetzt ruhig je einen Satz (neu aufgenommen, maja_1002 und maja_1003).
- **Maja spricht Frequenzen wie im Amateurfunk und Uhrzeiten richtig (Stand 408).** Dietmar: „im Amateurfunk spricht man Frequenzen auch anders aus, zum Beispiel 14,235. 14 Komma Zwei Drei Fünf“ und „Uhrzeit spricht Maja als Elf Dreißig aus. Das gefällt mir auch nicht.“ 138 Aufnahmen neu bei Grok: Nachkommastellen einzeln („145 Komma fünf fünf null Megahertz“), Uhrzeiten mit „Uhr“ („elf Uhr dreißig U T C“), Verhältnis „1 zu 14“. Die Sprachpakete bekommen dafür einen kleinen Korrektur-Teil; wer ein Paket schon hat, lädt nur diesen nach (zusammen etwa 9 MB statt 350 MB). Die eingebaute Stimme (Piper, Handy) folgt denselben Regeln: Nachkommastellen vor Hertz einzeln, „14 072,43 kHz“ (AE405/AE406) als „14 Komma null sieben zwei vier drei Megahertz“, Uhrzeiten „11 Uhr 30“ statt „11 zu 30“. Noch offen (Grok-Wochenlimit bis 8.11.): 55 Antworten der Klasse A und die Fragen AE405/AE406.
- **Majas Pakete für die eigene Klasse laden sich selbst (Stand 408).** Dietmar: „Nach dem Neustart sind meine Maja Stimmen immer weg. Lass uns das nach Klasse spezifisch aufbauen. Fehlen diese, werden sie automatisch ohne Hinweis im Hintergrund nachgeladen.“ Beim Start, nach einem Klassenwechsel und wenn das Netz zurückkommt, prüft der Trainer, ob die Pakete der eigenen Klasse vollständig im Speicher liegen, und lädt Fehlendes still nach. Neuere Fassungen geladener Pakete werden ebenso still nachgezogen. Ein Paket, das man selbst mit „Entfernen“ wegnimmt, bleibt weg, bis man es wieder lädt.
- **PC: Die Lupe bleibt immer, Draufzeigen vergrößert ein bisschen, Klick auf die Lupe zeigt das Bild groß (Stand 407).** Dietmar: „Die Lupe bleibt und die bleibt auch dauerhaft. Und wenn ich draufklicke, ist das Bild groß. Und wenn ich mit der Maus drüber fahre, ist es nur ein bisschen vergrößert.“ und (Video): „Unten links ist die Lupe dann beim Vergrößern in der Mitte … Das ist doch keine Einheit.“ Die Lupe verschwand beim Draufzeigen kurz und stand auf dem vergrößerten Bild jedes Mal woanders. Jetzt sitzt sie immer oben rechts im Bild, klein wie groß, und verschwindet nie. Draufzeigen vergrößert nur ein wenig (immer gleich); die Stufe aus dem Nachteilsausgleich („Stärker vergrößern“) bestimmt die Größe nach dem Klick auf die Lupe (aus 52 %, ein Drittel 69 %, die Hälfte 80 %, doppelt und mehr 83 % der Fensterbreite), nie größer als das Fenster. Ein Klick auf das Bild oder den Rand der Kachel wählt die Antwort – auch auf das vergrößerte Bild.
- **PC: Die Lupe bleibt beim Vergrößern sichtbar und funktioniert (Stand 406).** Dietmar (Video): „Die Lupe ist da, sonst hat die keine Funktion! … Mouseoverlay ist vergrössern und Klick auf die Lupe ist Nachteilsausgleich.“ Die große Ansicht beim Draufzeigen deckte den Lupen-Knopf zu; wer dann auf die Lupe klickte, traf die Kachel und wählte die Antwort. Jetzt steht die Lupe obendrauf, solange das Bild groß ist; die Maus auf der Lupe lässt die Ansicht offen, ein Klick öffnet die große Ansicht zum Vergrößern (wie bisher am Handy).
- **PC: Lupe im Bild oben rechts, größer (Stand 405).** Dietmar: „wir hatten die davor rechts oben im Bild und grösser.“ Die Lupe sitzt jetzt in der rechten oberen Ecke des Bildes selbst (nicht der Kachel über „A:“) und ist 48 statt 40 Punkte groß; sie wandert mit, wenn sich die Größe ändert.
- **PC: Lupe an Bild-Antworten (Stand 404).** Dietmar (AF601): „Die Lupe zum vergrössern fehlt.“ Am PC (App-Ansicht) hing an jeder Bild-Antwort zwar eine Lupe, aber ohne Gestaltung – ein winziger weißer Knopf unter dem Bild. Jetzt wie am Handy ein runder Knopf oben rechts in der Kachel (im Dunkeln dunkel); ein Klick zeigt das Bild groß.
- **PC: Farben beim Mitlesen sichtbar (Stand 404).** Dietmar: „Wo ist hier die Farbe?“ In Einstellungen → Vorlesen → Mitlesen waren die sechs Farbfelder am PC dunkle leere Kästchen und das Beispielwort „dieses“ weiß. Jetzt zeigen die Felder ihre Farbe (Gelb, Blau, Grün, Orange, Rot, Violett) und das Beispielwort steht in der gewählten Farbe.
- **Maja sagt „Antwort A“ auch bei Bild-Antworten (Stand 403).** Dietmar (Bild AF601): „bei Bilder spricht noch immer Thorsten von Piper.“ Antworten, die nur aus einem Bild bestehen, hatten keine Maja-Marke – dort sprach Thorsten „Antwort A“. Liest Maja vor, nimmt der Trainer jetzt auch dort ihre Aufnahme (maja_998–1001), beim Vorlesen, unter der Maus und in Stolpersteine („Richtig ist B“ bei Bild-Lösungen).
- **Majas Stimmen kommen mit dem Trainer (Stand 402).** Dietmar: „Das muss auf Trainer-ZIP oder Webseite-ZIP hochgeladen werden?“ – das eigene Projekt maja-sprache war zu umständlich. Die neuen Antwort-Pakete E und A (140 MB) liegen jetzt im Trainer selbst (Ordner `sprache/` in trainer-cloud.zip), die schon vorhandenen bleiben im Projekt maja-sprache. Der Trainer fragt alle Quellen und legt die Listen zusammen; jedes Paket kommt von der ersten Quelle, die es hat (für die App von trainer.amateurfunk-trainer.com). Schon geladene Pakete bleiben gültig. Fehlt ein Paket in der gemerkten Liste, holt der Trainer die Liste beim Klick auf „Laden“ neu (vorher half nur F5). Der Service Worker legt die Pakete nicht noch einmal ab.
- **Majas Sprachpakete komplett: Antworten Aufbau N auf E und E auf A (Stand 401).** Dietmar (01.11.): „Die Klasse N mit den Fragen und den Antworten. Bei den anderen Klassen nur die Fragen. Hier müssen wir ergänzen, dass die Antworten noch folgen.“ Jetzt sind alle Antworten aufgenommen (Grok, Stimme Carina): 1740 für Aufbau N auf E und 2704 für Aufbau E auf A. In Einstellungen → Vorlesen → „Majas Stimme – Sprachpakete“ stehen sechs Pakete (Fragen und Antworten je N, N auf E, E auf A); der Hinweis „Antworten … folgen“ ist weg. Für Klasse E und A gehören die Antwort-Pakete zu „für deine Klasse“ – auch beim Knopf „Auto“ in Stolpersteine. Die Antworten AB503-1 bis -4 sagen jetzt „Joule“ statt „J“.
- **Maja sagt richtig/falsch – drei Sätze im Wechsel, abschaltbar (Stand 401).** Dietmar: „das war richtig und er sollte sich auch richtig darüber freuen ... 2 oder 3 verschiedene Soundfile“ – „vielleicht auch eine Runde Sounds dann zum deaktivieren“ – „Denn da kommt noch die Google-Stimme.“ Liest Maja vor (ein Sprachpaket ist geladen), sagt sie nach der Antwort selbst „Richtig! Super gemacht!“, „Jawohl, das stimmt! Klasse!“ oder „Richtig! Du wirst ja immer besser!“ bzw. „Oh, leider falsch …“, „Das war leider nicht richtig. Nicht schlimm …“ oder „Hm, leider daneben …“ – der Reihe nach. Schalter in der Karte „Majas Stimme“; ausgeschaltet oder ohne Paket bleibt es beim bisherigen Satz.
- **Maja sagt „Antwort A“ bis „D“ (Stand 401).** Majas Antwort-Aufnahmen nennen keinen Buchstaben, weil der Trainer die Antworten mischt. Jetzt kommt davor Majas eigene Ansage „Antwort A“ … „Antwort D“ – beim Vorlesen der Frage, unter der Maus und in Stolpersteine.
- **Maja: Tipps zum Formelblatt je Prüfungsziel (Stand 401).** Drei neue Hinweise (maja_989–991): beim Ziel E auf A „… hilft sie dir bei fast der Hälfte der neuen Technikfragen“, bei N und E „… bei ungefähr jeder dritten neuen Technikfrage, in Klasse N bei etwa jeder fünften“, für alle „Schau dir die Formelsammlung schon beim Lernen an …“. Knopf „Formelsammlung mit Rechenwegen“ öffnet amateurfunk-trainer.com/formelsammlung/.
- **PC: Startseite bleibt nach dem Anmelden groß (Stand 400).** Dietmar: „Die Hauptansicht verkleinert sich nach dem anmelden“ und „Mit F5 ist das Bild erst gross und danach richtet es sich neu und wird klein.“ Ursache: Sobald Prüfungen im Lernstand stehen, kam rechts die Karte „Bist du bereit?“ dazu; die rechte Spalte wurde 300 Punkte höher und die Seite wurde auf etwa 80 % verkleinert. Am PC ist die Karte jetzt kompakt (die drei Teile nebeneinander, der Satz im Hinweis beim Draufzeigen) und steht immer da, auch vor dem Anmelden. Der Lernpfad zeigt daneben 2 statt 3 Stationen. Die Seite ist vorher und nachher gleich groß. Dietmar: „Das Bild wird wieder klein, sobald ich auf Dein Lernpfad klicke. Das darf nicht passieren!“ – „… oder es öffnet sich ein Fenster wie bei Deine Stufen.“ Am PC öffnet „Alle Stationen“ jetzt ein Fenster „Dein Lernpfad“ mit allen Stationen (rollbar, die aktuelle in der Mitte; Antippen startet die Station); die Startseite bleibt dabei gleich groß. Am Handy und in der App klappt die Liste wie bisher auf. Dietmar (Bild): „Bist du bereit, das sitzt höher … Besser wäre wenn die üblichen Abstände eingehalten und die Funktionen etwas gestreckt werden.“ Die rechte Spalte hat jetzt dieselben Abstände wie die Mitte (vorher 24 statt 12 px zwischen den Karten) und endet bündig mit „Wann ist deine Prüfung?“; der Lernpfad streckt sich dafür.
- **PC: keine Lücke mehr bei den Kacheln (Stand 400).** Dietmar: „Ich habe auch das Gefühl das hier Buttons fehlen.“ Seit Stolpersteine sind es 14 Kacheln; in der letzten Reihe standen zwei und ein Loch. Jetzt teilen sich Diplome und Lernstand die ganze Reihe.
- **Stolpersteine im Auto (Stand 400).** Dietmar: „Ideal wäre wenn man das im Auto über Stolpersteine es laufen lassen kann und man dabei zuhören kann … ein Button mit einem Auto. Hier ist das vor eingestellt. Frage und die richtige Antwort vorlesen und weiter blättern.“ Neuer Knopf „Auto“ in den Stolperstein-Einstellungen: Lösung sofort, Frage und Lösung vorlesen, weiter nach dem Vorlesen – nur für diesen Durchlauf, die eigenen Einstellungen bleiben. Am Ende geht es nach 4 s von vorn los, ohne Bedienung; das Display bleibt an. Fehlen Majas Sprachpakete, bietet der Knopf an, sie zu laden (etwa 125 MB für Klasse N) oder ohne Maja loszufahren. Ohne Stolpersteine nimmt Auto alle Fragen der Klasse.
- **Stolpersteine: Gelernt und Merken (Stand 400).** Dietmar: „Ich möchte die Möglichkeit zum Gelernt und Markieren haben.“ Bei jeder Frage stehen „Gelernt“ (Haken, wird nicht mehr abgefragt) und „Merken“ (Herz, Merkliste) – dieselben wie im Lernmodus, an und wieder aus.
- **Hörbuch-Kachel weg (Stand 400).** Dietmar: „Hörbuch wird eigentlich nicht mehr benötigt … Hörbuch ist damit dann Geschichte.“ Die Kachel „Hörbuch – MP3 erstellen“ oben am PC entfällt; Zuhören geht jetzt über Stolpersteine mit Auto. Dietmar: „Bei Sachlich kann Hörbuch durch Stolpersteine ersetzt werden.“ In der klassischen PC-Ansicht (Sachlich) steht an der Stelle des Hörbuch-Felds jetzt die Zeile „Stolpersteine“ mit Startknopf.
- **Stolpersteine am PC wie im Lernmodus (Stand 400).** Dietmar: „Die Position von den Stolpersteine gefällt mir nicht“ und „Ich würde mir wünschen, das das Fenster so aussieht wie bei Start im Lernmodus.“ Die Einstellungen öffnen am PC als Fenster in der Mitte statt als Blatt von unten. Der Durchlauf zeigt die Frage in der breiten Karte des Lernmodus (Fragenummer, Teil, Klasse, große Schrift, Antwortzeilen A–D in der gewählten Frage-Darstellung, die Lösung grün wie im Lernmodus). „Vorlesen …“ steht wieder mittig über den Knöpfen statt links unten. Die Antwortzeilen folgen dabei genau der Einstellung „Stil der Frage“ (Dietmar: „wenn ich bei Mehrfarbig und Orange auswähle, bleibt es Bunt“): Farbig mehrfarbig oder in einer Antwortfarbe (Blau, Grün, Petrol, Orange, Grau, Lila), Petrol, Navy und Schlicht – hell und in Polar. Auf dem Handy und in der App bleibt die Ansicht wie in Stand 399.
- **Stolpersteine – nur ansehen und anhören (Stand 399).** Dietmar: „dass alle Stolpersteine automatisch beantwortet durchlaufen ... Kurzzeitgedächtnis. Du fährst zur Bundesnetzagentur und hörst dir alle Fragen noch mal an.“ Neue Kachel neben Match (in Sachlich als Zeile). Eine Frage nach der anderen, die richtige Antwort sofort grün (oder nach 3 s aufgedeckt), auf Wunsch vorgelesen (auch mit Majas Stimme, mit Mitlesen), automatisch weiter; runder Pause-Knopf mit Ring, große runde Zurück/Vor, X oben rechts, Display bleibt an. Einstellungen (Blatt mit X): Meine Stolpersteine (Fehlerliste, Lernbedarf, Merkliste) oder „Alle Fragen meiner Klasse“ (Klasse N alle 571; Aufbau N → E nur die 463 Technikfragen E; Aufbau E → A nur die 716 Technikfragen A); Reihenfolge schwerste zuerst, gemischt oder Betrieb → Vorschriften → Technik; Lösung sofort oder erst nach 3 s; Vorlesen Frage + Lösung, nur Lösung oder aus; weiter nach 4/6/10 s oder nach dem Vorlesen; kurzer Merksatz. Am Ende „Alle … Fragen angesehen“ mit „Nochmal von vorn“.
- **Lernpfad für jede Klasse (Stand 399).** Dietmar: „prüf bitte nach ob in allen Klassen separat eine eigene Lernklasse ist. Es gibt eine für N ... für E und A müsste es auch eine geben.“ Bisher zeigte der Lernpfad immer die 14 Stationen der Klasse N, und Antippen schaltete auf Klasse N um. Jetzt nach Prüfungsziel aus den Kapiteln der 50ohm-Lehrgänge: Aufbau N → E 16 Stationen / 463 Fragen, Aufbau E → A 14 / 716, Direkteinstieg E 23 / 1034; Klasse N wie bisher. Jede Station startet ihre eigenen Fragen und bringt ihre QSL-Karte; die 14 Diplome der Klasse N bleiben im Album.
- **Schließen-X oben rechts in jedem Blatt von unten (Stand 398).** Dietmar: „Bei diesen ganzen Fenstern auch mit Lautstärke und Bildschirm vergrößern in Prozent ... da möchte ich auf jeden Fall oben rechts noch dieses x damit ich das auch noch schließen kann, ich tue mich da teilweise sehr schwer.“ Jede Auswahlliste (Anzeigegröße, Lautstärke, Stimme, Datum ...) und das Blatt „Mehr“ haben jetzt ein rundes X oben rechts; Auswahllisten ohne eigene Beschriftung tragen den Titel ihres Kastens, damit das X nicht auf der ersten Zeile liegt.
- **Lernstand zurücksetzen wirkt jetzt auch in der App (Stand 397).** Dietmar, mit Bildschirmvideo: „Ich habe noch immer ein Problem einen Lernstand auf Null zu setzen“ – „der Server ballert mir jedes Mal meinen Lernstand neu rein“. Ursache: In der App und im PC-Programm liegt der Lernstand zusätzlich in der Datei des eigenen Servers (/api/userdata). Die blieb beim Zurücksetzen voll; beim Neustart kamen daraus Fortschritt, Verlauf, Übungszeit und Messwerte zurück, aus den Messwerten rechneten sich die Punkte (368 XP) und die Stufe neu – mit „Neue Stufe!“-Feier – und alles wanderte wieder ins Konto. Jetzt wird die Datei vor dem Neuladen für diesen Platz geleert (je Feld ein ersetzendes Einzel-Update, weil Übungszeit und Messwerte beim Gesamt-Speichern nie kleiner werden). Kommt das Zurücksetzen von einem anderen Gerät über das Konto, leert die App ihre Datei beim nächsten Start ebenso. Und aus einer Datei, die älter ist als das Zurücksetzen, wird nichts mehr zurückgeholt.
- **Begleiter nur noch einmal in den Einstellungen (Stand 397).** Dietmar: „Es gibt doppelte Beiträge. Ich kann mehrmals Maja und Funki auswählen.“ Bei jedem Öffnen der Einstellungen kam ein Kasten dazu.
- **„Farbig“ statt „Bunt“ (Stand 397).** Dietmar: „Das Wort bunt möchte ich in farbig umbenennen.“ Stil der Frage „Farbig – Farbige Tafel, farbige Antworten“; Hinweis bei den Antwortfarben „Mehrfarbig: …“.
- **Polar-Fenster auch in der Android-App (Stand 397).** Dietmar, mit Bildern: „In der Android-App habe ich diesen Polar-Style nicht. Das ist immer noch teilweise so ein schiefer Mix.“ Prüfungssimulator, Gruppenraum, Auswertung und alle anderen Fenster hatten in der App noch die alten Graphit-Töne und einen goldenen „Prüfung starten“-Knopf; die Polar-Regeln galten nur am PC und im Handy-Browser. Jetzt sehen die Fenster in der App aus wie im Handy-Browser (blauer Verlauf, türkiser Knopf).
- **Untere Leiste einheitlich (Stand 397).** Dietmar: „Entweder ich habe überall dieses Blau oder ich habe es nicht.“ Prüfung, Gruppe und Fortschritt leuchten jetzt blau, solange sie offen sind (wie Lernen und Mehr); zurück auf der Startseite wieder Lernen. Kein heller Rahmen mehr um einen angetippten Knopf.
- **Mitlesen auch mit Majas Stimme (Stand 396).** Dietmar: „Das markieren, beim vorlesen geht nicht mehr. Offensichtlich ist das für Piper ausgelegt.“ Die Wörter von Frage und Antworten werden jetzt auch markiert, wenn Maja aus dem Sprachpaket vorliest (Takt aus Länge der Aufnahme und Wortgewichten); bei „Mitlesen aus“ wie bisher nichts.
- **PC: Einfrier-Flocke nicht mehr auf dem Namen (Stand 396).** Dietmar: „Freez sitzt etwas ungünstig.“ – „auf keinen Fall nach oben verschieben“. Die Flocke bleibt links unten an Maja neben „Guten Tag,“, ist aber so weit angehoben, dass sie den Namen bei keiner Fenstergröße berührt (gemessen 1100 bis 2560 Punkte breit: mindestens 11 Punkte Abstand). Link am Handy: dieselbe kleine Flocke wie in der Android-App.
- **Maja kommt nur noch per Klick (Stand 396).** Dietmar: „Mit Mouseoverlay muss weg. Nur bei anklicken, darf Maja kommen“. Das Darüberfahren mit der Maus startet keine Erklärung, keinen ISS-Überflug und keine Kunststücke mehr; ein Klick auf Maja ruft sie wie bisher.
- **Trainer bei Google aufgeräumt (Stand 396).** Google zeigte für trainer.amateurfunk-trainer.com noch „Der Trainer läuft auf einem privaten Rechner“ (Text der Gruppenraum-Fassung, in der Cloud bisher erst per Skript ersetzt) – jetzt steht in der Cloud-Fassung schon im HTML „Der Trainer läuft im Internet – rund um die Uhr, ohne Konto.“ Fußzeile: „Fragenkatalog der Bundesnetzagentur, 3. Auflage, gültig seit 24.06.2024“ statt „Stand: März 2024“ (wie auf der Webseite). robots.txt der Cloud-Fassung sperrt /api/ und /piper-web/ (Search Console: „gecrawlt – nicht indexiert“).
- **App: Maja liest die Frage jetzt wirklich vor (Stand 395).** Dietmar: „wir haben Maja installiert, das Sprachpaket ist drin, aber das wird nicht genommen, es liest stattdessen lieber dieses Google vor.“ Ursache: Die App hat eine eigene Fassung von „Frage vorlesen“ (mit Wort-Markierung und „Nur die Frage vorlesen“), und die kannte Majas Aufnahme nicht – im Browser war es richtig, in der App las immer die Handystimme die Frage. Jetzt nimmt auch die App Majas Aufnahme (bei Majas Aufnahme ohne wandernde Wort-Marke). Im Browser mit App-Ansicht und „Nur die Frage vorlesen“ geprüft.
- **Sprachpakete: „für deine Klasse“ stimmt jetzt bei allen Prüfungszielen (Stand 395).** Die Karte „Majas Stimme – Sprachpakete“ markiert die Pakete, die man für die gewählte Klasse braucht. Bei „Aufbau N auf E“ und „Aufbau E auf A“ stand bisher die Auswahl von Klasse N, weil die Liste die Kennungen ne und ea nicht kannte. Jetzt: N → Fragen N + Antworten N; E → Fragen N, Fragen E, Antworten N; Aufbau N auf E → Fragen E; Aufbau E auf A → Fragen A. Geprüft auf drei Wegen (PC, Link am Handy, App-Ansicht) mit allen vier Prüfungszielen.
- **Maja auch bei der allerersten Frage nach dem Start (Stand 395).** Gegenprüfung: Die Verzeichnisse der Sprachpakete wurden erst 2,5 Sekunden nach dem Start gelesen. Wer sofort vorlesen ließ (z. B. „Merkliste weiterlernen“ mit automatischem Vorlesen), hörte bei der ersten Frage noch die eingebaute Stimme. Jetzt wartet das Vorlesen in diesem Fall kurz, bis die Verzeichnisse da sind (unter einer Sekunde), in der App wie im Browser.
- **Maja-Pakete überleben jetzt jedes Update (Stand 395).** Dietmar: „Ich habe die Piper-Stimmen bestimmt 7 oder 8 Mal runtergeladen. Die war öfters mal weg.“ Beim Nachsehen gefunden: Bei jedem neuen Stand räumte der Trainer automatisch *alle* Speicher weg (und der Knopf „Cache leeren“ ebenso) – damit wären auch Majas Sprachpakete nach jedem Update weg gewesen, beim Wechsel auf 395 zum ersten Mal. Jetzt bleiben die Pakete stehen; aufgeräumt wird nur der Zwischenspeicher der Seite. Geprüft auf PC, Link am Handy und App-Ansicht: Pakete unter 394 geladen, Update auf 395, danach und nach „Cache leeren“ liest Maja weiter. (Thorsten/Piper liegt in einem anderen Speicher und war davon nicht betroffen.)
- **Prüfungssimulation: Antwort ändern wie in der echten Prüfung (Stand 395, fest eingebaut).** Ein Tester: „Wenn man sich vertippt hat, kann man die Antwort in der Prüfung nicht mehr korrigieren. In der echten Prüfung darf man schon korrigieren.“ Dietmar: „Wir bauen das fest in der Prüfungssimulation mit ein. Antwort zurücknehmen.“ In der Prüfung kann man jetzt bis zum Abgeben jede Antwort ändern: einfach die andere Antwort antippen (auch mit den Tasten 1–4), oder „Zurücknehmen“ – dann ist die Frage wieder offen. Das geht auch nach Vor- und Zurückblättern. Die Einstellung „Antwort zurücknehmen“ braucht es dafür nicht. Ein Teil endet nicht mehr von selbst, sobald die letzte Frage beantwortet ist: Dann erscheint der Knopf **„Abgeben“**; man kann noch einmal durchsehen und ändern. Ende wie bisher auch mit „Weiter“ auf der letzten Frage oder wenn die Zeit abläuft. Nach dem Abgeben ist nichts mehr änderbar. Für Punkte, Tageszähler und die Lernstatistik zählt je Frage nur die erste Antwort, nicht jedes Umentscheiden. Im Gruppenraum geht Umentscheiden ebenfalls; „Zurücknehmen“ (Frage wieder offen) gibt es dort nicht, weil der Raum-Server kein „offen“ kennt. Beim normalen Lernen bleibt alles wie bisher.
- **Auswertung der Prüfung mit Katalognummer (Stand 395).** Derselbe Tester: „Zum Nacharbeiten der Fehler finde ich noch nicht die Katalognummer der Aufgabe, z. B. AD228.“ In der „Detaillierten Auswertung“ steht jetzt vor jeder Frage die Nummer (z. B. „1. VA101“), wie schon im Verlauf.
- **PC, Startseite: keine Lücke mehr über der Reiterleiste (Stand 395).** Dietmar (Bild, gelb markiert): „Am Desktop ist unten seit dem letzten Release eine Lücke entstanden.“ Die Startseite wird am PC auf die Fensterhöhe gerechnet, aber höchstens auf 112 % vergrößert (sonst wird sie zu breit). Auf hohen Fenstern blieb darunter ein Streifen frei (bei 1716×947 Bildpunkten etwa 100). Jetzt wächst die Startseite in diesem Fall in der Höhe bis kurz vor die Reiter; die Kacheln in der Mitte und die Karten werden etwas höher. Die Seite wird dabei nie länger als das Fenster, und beim Ändern der Fenstergröße passt es sich an. Nachgezogen (Dietmar: „der Abstand kann gerne etwas kleiner sein“): Der unten freigehaltene Platz für die Reiterleiste entfällt, wenn die Seite ins Fenster passt – der Abstand zu den Reitern ist jetzt überall 12 Bildpunkte. Geprüft bei 1280×720, 1716×947, 1920×1080 und 2560×1300, hell und dunkel.
- **„Alles auf null“ in der App geht jetzt denselben Weg wie am PC (Stand 392).** Dietmar, vom Handy: „jetzt habe ich auch wieder 571 Fragen offen aber ich bin immer noch Hochfrequenztechniker obwohl ich die App neu gestartet habe und habe den Cache gelöscht.“ Das alte Zurücksetzen der App (Mehr → Lernstand zurücksetzen) nullte nur die Fächer dieses Handys, ohne Neustart-Stempel – der Abgleich mit dem Konto und die neue interne Kopie brachten Punkte und Stufe gleich wieder zurück. Jetzt ruft die App dasselbe Zurücksetzen wie der PC auf: Stempel, Konto, Notfall-Kopien, und die interne Kopie wird geleert. Die interne Kopie holt außerdem nie einen Stand zurück, der älter ist als das letzte Zurücksetzen. Getestet: voller Stand mit 15.000 XP → Zurücksetzen → Funk-Neuling, auch nach zwei weiteren Neustarts.
- **Polar bei jedem Stil der Frage (Stand 391).** Dietmar, mit Bild: „Bunt passt. Petrol, Navy usw. verändert das Polar.“ – „Viele Buttons kann man nicht lesen.“ Der Polar-Look der Seite (Hintergrund, Kopf, Knöpfe, Fenster, Fußzeile) galt nur im Stil der Frage „Bunt“; bei Petrol, Navy und Schlicht fiel die Seite ins alte flache Graphit zurück, und in Fenstern wie „Blättern“ standen Knöpfe mit dunkler Schrift auf dunklem Grund. Jetzt gilt Polar bei jedem Stil der Frage; der Stil ändert nur noch Tafel und Antworten. Dazu färbt das Polar-Fenster alle inline gestalteten Knöpfe (36/38/40 px), nicht nur die 38er.
- **Lernstand: nie mehr weniger (Stand 390).** Dietmar verlor beim Anmelden in der App seinen Stand (542 gelernt, 13.588 XP): Die Cloud hatte einen kleinen Stand, das leere Handy übernahm ihn still. Er: „wenn ich die App installiere und die PIN eingebe … Das muss genau exakt das Gleiche sein … Da darf nichts verschwinden.“ Zwei Lernstände werden jetzt nie mehr ersetzt, sondern **zusammengeführt**: je Frage gilt der Eintrag mit mehr Antworten (der neuere), bei Gleichstand bleibt „gelernt“ – außer die Cloud ist nachweislich neuer, dann kommt ein bewusstes „nicht gelernt“ vom anderen Gerät an. Fragen, die nur eine Seite kennt, bleiben immer. Punkte (XP), Serie, Übungszeit, bestandene Simulationen und Diagnose nehmen je den größeren Wert, Verlauf und Fehlerliste werden vereint. Gilt beim Anmelden, beim Abgleich im Hintergrund (die Frage „welcher soll gelten“ entfällt) und beim Einlesen einer Datei (der Dialog zeigt jetzt: jetzt / in der Datei / danach). Vor jedem Übernehmen legt der Trainer eine Notfall-Kopie an, die sich unter „Lernstand“ zurückholen lässt. Getestet mit Dietmars Fall: PC 542 + Cloud 16 → PC, Cloud und frisch angemeldete App haben danach alle 557 gelernt und 13.588 XP.
- **Lernstand zurücksetzen (Stand 390).** Dietmar: „einen Button zum Zurücksetzen von dem Lernstand. Und da muss auch der Hinweis kommen, dass das endgültig ist“ – „20 Tage vor der Prüfung … nochmal komplett von vorne anfangen“. Unter Einstellungen → Lernstand und im Fenster „Angemeldet“: Lernfortschritt, Punkte, Serie, Verlauf, Fehler, Lernbedarf, Merkliste sind danach weg – angemeldet auch im Konto und auf allen Geräten (ein Neustart-Stempel sorgt dafür, dass das Zusammenführen ihn nicht wieder auffüllt). Der Hinweis sagt „endgültig“ und bietet „Erst Sicherungsdatei anlegen“ an. Wer nicht angemeldet zurücksetzt und sich danach anmeldet, wird gefragt: Stand aus dem Konto holen oder auch dort zurücksetzen.
- **Name und PIN ändern (Stand 390).** Dietmar: „dass wir den Namen und die PIN ändern können“. Unter Einstellungen → Lernstand und im Fenster „Angemeldet“, jeweils mit der jetzigen PIN. Andere angemeldete Geräte laufen weiter und übernehmen den neuen Namen beim nächsten Abgleich. Braucht den neuen Lernstand-Worker (Wege pinaendern, umbenennen).
- **Neuer Reiter „Lernstand“ in den Einstellungen (Stand 390):** Sichern, Einlesen, Mitnehmen (Name/PIN), Zurücksetzen an einem Ort, mit den jetzigen Zahlen. Vorher stand das unter „Update“.
- **Android: tägliche Sicherung in EINE Datei (Stand 390, braucht neue AAB).** Dietmar: „dann muss er eine alte Datei überschreiben und nicht jedes Mal eine neue Datei anlegen“ und „Vielleicht kann man den Lernstand auch intern in der App ablegen“. Die App schreibt einmal am Tag Downloads/Amateurfunk-Trainer/Lernstand-Sicherung.json (immer dieselbe Datei, überschrieben) und beim Verlassen eine interne Kopie (files/lernstand), die die Android-Sicherung über Google mitnimmt (allowBackup nur für diesen Ordner). Startet die App leer, holt sie die interne Kopie von selbst zurück. Ein leerer Stand überschreibt nie eine Sicherung.
- **Zähler „offen“ erklärt (Stand 389).** Zwei Tester hielten den Zähler auf der Startseite für fehlerhaft („obwohl ich ein paar komplette Runden gedreht hab, hat er sich grade mal um 2 nach unten bewegt“). Er zählt alle Fragen, die noch nicht sitzen (3× richtig hintereinander). Jetzt steht in beiden Stilen „N Fragen offen“ und darunter „Offen heißt: noch nicht 3× richtig hintereinander und nicht als gelernt abgehakt. X sind schon auf gutem Weg.“ (Abhaken mit dem Haken „gelernt“ zählt sofort mit.) – X sind die Fragen, die schon richtig waren, aber noch nicht sitzen. Dietmar wählte diese Fassung („klärt besser auf“).
- **Fanfare abschaltbar (Stand 388).** Tester Bernd: „Wie kann ich eigentlich den Ton am Schluss einer Runde ausschalten? Der kommt immer, obwohl ich alle Sounds ausgeschaltet hab.“ Die Fanfare bei bestandener Runde oder Prüfung hatte keinen Schalter und lief auch bei „Alle Sounds aus“. Jetzt unter Einstellungen → Sounds: „Fanfare bei bestandener Runde“ (Standard an, im Stil Sachlich aus); „Alle Sounds aus“ schaltet sie mit ab, „Selbst ausgewählte Sounds“ holt sie zurück. Ohne Fanfare bleibt das Konfetti.
- **Alles zeigt auf amateurfunk-trainer.com (Stand 387).** Dietmar: „die GitHub-Seite muss auf den Trainer verweisen … GitHub ist nur die Ablage, der Amateurfunk-Trainer ist der Hauptaugenmerk, da muss alles hin.“ Die Verweise im Trainer auf die alte GitHub-Projektseite (Download für Besucher, installUrl) zeigen jetzt auf amateurfunk-trainer.com/download/. Die GitHub-Projektseite leitet auf amateurfunk-trainer.com weiter, das README verlinkt Webseite und Online-Trainer.
- **PIN erklärt, Lernstand auch in der App, Schneeflocke, Reiter Energie (Stand 386).** Dietmar: „mich schreiben jetzt öfters Benutzer an und die fragen mich nach der PIN … dass man die sich selber vergibt“. Im Lernstand-Fenster steht jetzt ein Kasten „Beides denkst du dir selbst aus – niemand schickt dir eine PIN“, das Feld heißt „PIN ausdenken“, der Name zeigt „z. B. Markus75 oder DL1ABC“, und der Hinweis erklärt: nicht 0000 oder 1234, gut merken, Peter oder Markus sind schnell vergeben. „Haben wir das mit der PIN auch in der Android-App?“ – bisher war Lernstand mitnehmen in der App und im heruntergeladenen Trainer aus; jetzt nehmen beide den Lernstand-Dienst in der Cloud (trainer.amateurfunk-trainer.com), sobald er antwortet – derselbe wie auf der Webseite, also App anfangen, am PC weiterlernen. Dazu in der App der Kasten „Den Trainer gibt es auch online“ mit Link. Schneeflocke am Einfrier-Knopf: am Handy klein (34 statt 56 Punkte) und neben Maja statt auf ihr, dreht sich nirgends mehr, kein Tipp-Rahmen („Wenn ich da drauf klicke, löst sich Maja in Luft auf“). Reiter Energie von ganz hinten direkt hinter Sounds („gehört an den Anfang“).
- **Weißer Streifen rechts in der App-Ansicht am PC behoben (Stand 385).** Dietmar: „Ganz rechts ist noch immer der weiße Scrollbalken, auf dem man nichts scrollen kann.“ Die Seite hält am PC seit 1.228 immer Platz für die Rollleiste frei (gegen das Rucken in der klassischen Ansicht). In der App-Ansicht scrollt aber nicht die Seite, sondern ihr Inhalt – der freigehaltene Platz blieb als leerer weißer Streifen stehen. In der App-Ansicht wird er nicht mehr freigehalten; dazu bekommt die Rollleiste der Seite selbst dieselben Farben wie alle anderen (hell und dunkel), auch in Browsern ohne scrollbar-color.
- **Scrollbalken auch im Hellen gefärbt (Stand 384).** Dietmar: „Hätte man den auch färben können?“ Am PC (klassisch und über den Link) ist der Scrollbalken im hellen Stil jetzt schmal, die Spur fast unsichtbar, der Griff in Dunkelblau wie die Knöpfe – im Fenster und am Seitenrand.
- **Scrollbalken am PC in der App-Ansicht dunkel (Stand 383).** Dietmar: „kann man den Scrollbalken auch noch färben?“ Die schmalen dunklen Scrollbalken der klassischen PC-Ansicht gelten jetzt auch in der App-Ansicht über den Link – im Einstellungsfenster, in allen Fenstern und am Seitenrand.
- **Am PC in der App-Ansicht: Aufklappmenü am Feld, alle Fenster in Polar (Stand 382).** Dietmar: „die Stelle, wo der Text kommt, ist von der App über den Link. Am Desktop kann man das definitiv besser lösen“ – am PC mit Maus öffnen Aufklapplisten jetzt als Menü direkt unter (oder über) dem Feld, mindestens so breit wie das Feld, mit Maus-Hervorhebung; Kalender und Uhrzeit ebenso. Am Handy und in der App bleibt das Blatt von unten. „In den Einstellungen 2 trifft man auf geschmacklos … es gibt noch mehr so schreckliche Fenster“ – die Polar-Regel für Fenster galt nur in der klassischen PC-Ansicht; jetzt auch in der App-Ansicht über den Link: Einstellungen, Auswertung, Gemeinsamer Modus, Übungszeit, Unterricht, Verlauf, Merkliste, Diplome, Lernstand, Anleitung, Hinweise und alle anderen tragen den blauen Verlauf wie das Mehr-Blatt. Match und Funk-Logbuch hatten eigene Graphit-Töne und sind ebenfalls umgestellt; der Knopf „Alle Sounds aus“ ist im Dunkeln kein helles Feld mehr. Jedes Fenster wurde einzeln geöffnet und geprüft.
- **Maja am PC: nur auf Ruf oder bei Ruhe, größer von der Seite, Schneeflocke in 3D (Stand 381).** Dietmar: „Maja nervt oft am Desktop. Sie soll in der Hauptansicht erst bei Mouseover oder beim Anklicken kommen … Sie darf gerne kommen, wenn man inaktiv ist.“ Am PC mit Maus taucht Maja auf der Startseite nur noch von selbst auf, wenn eine Minute lang weder Maus noch Tastatur bewegt wurde; solange man arbeitet, bleibt sie in ihrer Karte – Maus auf ihr löst die Kunststücke aus, ein Klick holt sie mit Tipp heraus. In einer Runde und am Handy bleibt alles wie bisher. „Maja ist, wenn sie von der Seite kommt, sehr klein am Desktop“: am PC jetzt 230 statt 104 Pixel breit, Sprechblase breiter. Der Einfrier-Knopf trägt eine Schneeflocke in 3D nach Dietmars Vorlage (Filz-Optik, Schatten, helle Kante) statt des Schriftzeichens; eingefroren bekommt sie einen zarten Lichtkranz.
- **Ruhiger Modus greift am PC nicht mehr von selbst, Majas Mund im ruhigen Modus (Stand 380).** Dietmar am PC: „Die Grafiken scheinen wieder die alten zu sein … Bei Maja wird der Mund nicht richtig dargestellt. Er spricht auch nicht mehr“ und „Standard ist es ausgeschaltet. Das ist doch doof.“ „Automatisch“ folgte auch am PC der Windows-Einstellung „Animationseffekte aus“ und legte Maja still. Jetzt gilt Automatisch nur am Handy (Sparmodus, „Bewegung reduzieren“); am PC heißt Automatisch „aus“, wer es ruhig will, wählt „Immer an“. Dazu behoben: im ruhigen Modus blieb beim Sprechen ein dunkler Strich über Majas Mund stehen – der Mund-Überzug bleibt jetzt ganz weg. Der Reiter Energie zeigt in einer Zeile, ob der ruhige Modus gerade wirkt und warum.
- **Reiter „Energie“ in den Einstellungen (Stand 379).** Dietmar: „mein Handy läuft meist auf Energiesparmodus … wenn es das Lacken anfängt“ und „Dann sollten wir das in einem extra Reiter aufnehmen“ – „Energie“. Android lässt keine App den Sparmodus abschalten; der Trainer erkennt ihn jetzt (die App meldet ihn) und schaltet im Sparmodus von selbst in den ruhigen Modus: keine Maja-Animationen, kein Funkeln, keine Übergänge. Dazu ein Hinweis beim ersten Start des Tages mit Knopf zu den Akku-Einstellungen, der ruhige Modus auch von Hand (Automatisch / Immer an / Immer aus) und der Knopf „Cache leeren“ an einer Stelle, die man findet.
- **Keine weißen Android-Fenster mehr in der App (Stand 379).** Dietmar, mit fünf Bildern: „Das sieht aus wie Windows in Android gepresst … und dazu im dunklen Mode so ein weißes Fenster. Schrecklich.“ Alle 36 Aufklapplisten öffnen in der App und am Handy ein Blatt von unten im Stil des Trainers (hell, dunkel, Polar), ebenso Datums- und Uhrzeitfelder (Kalender bzw. Stunden/Minuten). Die 72 Nachfragen und Hinweise der Seite (alert, confirm, prompt) zeigt die App als eigenes Blatt in den Farben der Seite (`MainActivity.java`, neue AAB). Am PC mit Maus bleiben die gewohnten Listen; die Dateiauswahl ist das Systemfenster des Handys und bleibt.
- **Neuer Stand räumt den Zwischenspeicher von selbst auf (Stand 378).** Dietmar: „Kann man das so einbauen, dass, wenn es ein Update gibt, automatisch der Cache gelöscht wird?“ Der Trainer merkt sich die zuletzt gelaufene Stand-Nummer; kommt eine neue, leert er einmal alle Zwischenspeicher, holt den Service Worker neu und lädt die Seite einmal neu, ohne Nachfrage und ohne den Lernstand anzufassen. In der Android-App dasselbe für den Speicher des Browserfensters, wenn die App-Version neu ist (`MainActivity.java`, braucht eine neue AAB). Der Knopf „Cache leeren“ bleibt für den Notfall.
- **Keine Meldung „Richtig!“ / „Leider falsch“ mehr unter den Antworten (Stand 377).** Dietmar, mit Bild: „Mich nervt es, dass unten drunter immer noch die Meldung kommt, das war richtig.“ Die Leiste über den Knöpfen (seit 21.10. im Stil Bunt der App) wiederholte nur, was Haken und Kreuz an den Antworten schon zeigen; sie ist ausgebaut. Die Ansage für Vorleseprogramme bleibt.
- **Ein Startbild statt zwei (Stand 376).** Dietmar: „Ich habe jetzt zwei Ladebildschirme nacheinander. Das ist total bescheuert, entweder oder.“ und „Ich möchte nur das Winke-Bild mit Maja.“ In der Android-App bleibt der Vorhang (Maja winkt, Schriftzug, Kreisel), die Raketen-Sequenz läuft dort nicht mehr und der Kasten „Start-Sequenz“ in den Einstellungen fehlt in der App; im Browser (Desktop und Handy über den Link) bleibt die Sequenz wie gehabt und baut ihren Sternenhimmel jetzt sofort auf. Keine neue AAB nötig.
- **Menüleisten in der App ohne Durchschein-Effekt (Stand 376).** Dietmar, mit Bild der unteren Leiste in Polar, durch die „333“ und „Auffrischen“ durchschienen: „Ich dachte, wir haben den Glaseffekt ausgebaut.“ Der Weichzeichner war weg (Stand 361/362), die Leisten oben und unten aber noch zu 90 % durchsichtig, dadurch schien der Inhalt jetzt scharf durch. Beide Leisten sind in Verspielt deckend (hell weiß, dunkel Nachtblau), ebenso die untere Leiste der Fragen-Ansicht am PC in Polar.
- **Maja: Morsetaste und QSL-Karte waren vertauscht (Stand 375).** Beim Erstellen der Greenscreen-Videos aufgefallen: Die Pose „morst“ zeigte Maja mit der QSL-Karte, „qsl“ Maja an der Morsetaste, seit dem ersten Satz der Bilder. Beim Morsen im Funk-ABC und beim Begriff QSL erschien deshalb jeweils das falsche Bild. Standbilder in Index.html und die Animationen in `sounds/maja-anim/` sind getauscht, die Aufrufe waren richtig.
- **Videolehrgang in Polar: Lektionstitel wieder lesbar (Stand 374).** Dietmar, Bild vom Handy: im Fenster „Videolehrgang von Michael, DL2YMR“ standen die Themen der Lektionen hell auf weißen Karten, kaum zu sehen. Das Fenster bekam in der Nacht-Regel einen dunklen Körper, die Karten aber behielten ihr Tages-Weiß und die Schrift die Nacht-Farbe. Jetzt sind die Karten dunkel wie das Fenster, Titel, Thema, „x/y gelernt“ und Zeitmarken hell darauf, der Fortschrittsbalken in hellem Grün.
- **Verlauf in Polar: Richtig und Falsch wieder sichtbar (Stand 373).** Dietmar, mit Bild: „in Polar sind die antworten im Verlauf nicht sichtbar.“ Die Glas-Regel für die Auswertungsspalte am PC (Stand 2.233) färbte alle Punkte des Verlaufs gleich durchsichtig; Grün, Rot, Gelernt, Angekreuzt und der blaue Ring der aktuellen Frage gingen darin unter. Jetzt bekommt nur der noch offene Punkt das Glas, die anderen behalten ihre Farben (gemessen wie im Dunkel-Stil: dunkle Ziffern auf Grün und Rot über 6:1).
- **Start-Sequenz: neues Video mit eigenem Ton, Gesicht ohne Lichtfleck (Stand 372).** Dietmar mit dem neuen Imagine-Video mit Ton: „zum Schluss gibt es eine blöde Spiegelung im Visier“ (gemeint: der helle gelbe Fleck im Gesicht, der zum Ende hin größer wird). Das Gesicht ist über alle Bilder auf den warmen Hautton des Startbilds zurückgerechnet, die Lichtreflexe im Glas bleiben. Der Ton stammt aus dem neuen Video: ein Klicken bei etwa 1,5 Sekunden und das leise Ffffffft ab der Zündung bei etwa 3,6 Sekunden, ohne Melodie, ohne Brummen, ohne CW. Vorherige Fassung (Stand 371) liegt als Sicherung bei Claude.

## [1.304.0] - 2026-10-23
Stand 306 · 25.10.2026

### Neu
- **Sprachmodul: „Standard des Handys“ und Rückfall auf Google (Stand 306).** Dietmar: „Nachdem ich die Stimme auf A Cappella umgestellt habe, seitdem ist der Klang von Thorsten weg“ – „Ich kann das leider nicht mehr zurückstellen.“ Unter Sounds → Vorlese-Stimme steht jetzt als erste Zeile „Standard des Handys (…)“ – genau das Modul aus den Android-Einstellungen, ohne dass die App eins vorgibt; damit kommt man zurück, wo man vorher war. Antwortet ein ausdrücklich gewähltes Modul (zum Beispiel Acapela mit abgeschaltetem Server) nicht, spricht die App nach rund 10 Sekunden mit Google weiter; die Wahl bleibt gemerkt. Braucht die neue App (Stimme.java).
- **Formelblatt: mit zwei Fingern zoomen, mit einem Finger verschieben (Stand 306).** Dietmars Frau, kleines Handy: „Auseinander sliden zum Vergrößern und Verschieben.“ Das Blatt lässt sich wie ein Bild ziehen: zwei Finger auseinander = größer (bis vierfach), zusammen = kleiner, ein Finger verschiebt, zweimal tippen zoomt hinein und wieder heraus. Während man zieht, wird das Bild nur gestreckt; beim Loslassen zeichnet die App das Blatt scharf nach. Gilt in der App und im Handy-Browser; „Größer/Kleiner“ bleibt. Reine Seitenänderung, keine neue App nötig.
- **Leiste unten in der Android-App (Stand 306).** Dietmar: „Das hier finde ich blöd“ (die helle Leiste mit Quadrat, Kreis und Dreieck blieb im dunklen Modus weiß) – „Die Leiste soll sich nach der Farbe dann anpassen“ – „In den Einstellungen sollte man diese Leiste auch ausblenden können.“ Die Seite liest ihren Hintergrund ab (bei Verlauf: das untere Ende) und meldet Farbe und Symbolhelligkeit an die App (`AndroidApp.leiste`); die Leiste folgt damit Hell, Dunkel und Stil. Unter Anpassen steht in der App „Leiste unten ausblenden“ (`AndroidApp.leisteAus`); ein Wisch vom unteren Rand holt sie kurz zurück. Braucht die neue App (MainActivity.java).
- **Hinweistext bei leerer Stimmenliste (Stand 306).** Dietmar: „Das liegt vermutlich daran, dass Acapella momentan nicht funktioniert. Der Server ist noch immer down.“ Meldet ein Sprachmodul keine Stimmen, steht jetzt, dass es vermutlich nicht erreichbar ist, und der Rat, ein anderes Modul (Google) zu wählen.
- **Sprachmodul wählbar: Google, Samsung, Acapela (Stand 306).** Dietmar: „Kann man die Vorlese-Stimmen auch noch auswählen? Google, Samsung und Acapella“. Im Reiter Sounds, Abschnitt „Nur in der App“ → „Vorlese-Stimme“ (Dietmar: „Baue das unter Sounds mit ein“; unter Vorlesen steht nur noch ein Verweis dorthin), steht oben „Sprachmodul“ mit allen auf dem Handy installierten Modulen; die Wahl bleibt gespeichert, die Stimmen darunter gehören zum gewählten Modul. Braucht die neue App (Stimme.java, MainActivity.java).
- **Einstellungen im Handy-Browser aufgeräumt wie in der App (Stand 306).** Dietmar: „in der Mobilen Version über Link ist auch das Desktop Zeug raus wie in der App?“ – „ja“. Beamer, Chat andocken, Mouseover-Vorschau, Maus- und Tastatur-Schalter und die Rechner-Wörter sind jetzt auch dort weg; Vollbild, Anzeigegröße, Klickton und Drucken bleiben, weil der Browser sie kann. Der Reiter „Sounds“ steht rechts neben „Anpassen“.
- **Majas Funk-Klang einzeln schaltbar (Stand 306).** Dietmar: „Rauschen und quetscht sollte man ausschalten können" – „Das muss bei Sounds mit rein. Etwas abgetrennt, von den anderen Einstellungen". Im Reiter Sounds, in einem eigenen Abschnitt „Nur für Maja": Gequetschter Funk-Klang, Rauschen und Knistern, Piepser (Quindar/Roger) – jedes einzeln an oder aus.
- **Maja: Rufzeichen im Buchstabieralphabet, „CQ" als „Seek You" (Stand 306).** Rufzeichen spricht Maja als „Delta Foxtrot Vier Tango Romeo"; „CQ" wird nur beim Sprechen zu „Seek You", in der Sprechblase bleibt es CQ. Keine Namen und keine Internetadressen mehr beim Sprechen („auf unserer Internetseite").
- **Maja als US-Astronautin (Stand 306).** Etwa jeder dritte Satz bekommt vorn oder hinten einen kurzen englischen Funkspruch („Roger.", „Over and out."); „All" heißt jetzt Weltraum oder Space; „Heute fehlt noch eine Frage bis zum Tagesziel" mit richtigem Verb.
- **Sprachpaket mit Dietmars eigener Stimme in Arbeit (Stand 306).** Die Sätze werden in einem externen Sprachprogramm eingesprochen, geschnitten und in `sounds/maja` abgelegt; bis dahin gilt die Kerstin-Stimme.
- **Lern-Modus: der Bildschirm bleibt an (Stand 306).** Dietmar: „In der Android Version blinkt das Display bei meiner Frau ihrem Samsung Handy. Bei mir übrigens auch." – Maja: „überall". Das Handy dunkelte nach seiner eigenen Zeit ab, beim Zuhören oder Nachdenken also mitten in der Frage. Unter Einstellungen → Allgemein steht jetzt „Lern-Modus: Bildschirm bleibt an", standardmäßig an; in der App hält `MainActivity` das Fenster wach (FLAG_KEEP_SCREEN_ON), im Browser am Handy die Wake-Lock-Schnittstelle. Am PC gibt es den Kasten nicht. (Dietmar: „Ich habe auf einer Webseite einen Button gesehen … die Seite wird dadurch am Leben gehalten. Wir nennen es Lern-Modus.")
- **Majas Sprachpaket (Stand 306).** Dietmar: „Die Stimmen von Kerstin (Maja) können wir doch auf GitHub hochladen" – „nur das was Maja sagt". Alle festen Sätze von Maja (Begrüßungen, Sprüche, Tipps, Lob, Rundgang, Stufen, Tagesziel-Zahlen, ISS) liegen fertig eingelesen mit Kerstin in `sounds/maja/` (955 Dateien, 16 MB, dazu `paket.json` Satz → Datei). Vor dem Sprechen schaut der Trainer dort nach; nur was fehlt (Name, „Hör mal", freie Zahlen), spricht die Stimme des Geräts. So klingt Maja in der App wie am PC – ohne Netz, ohne Sprachmodul. Beim Sprechen lässt Maja den Namen weg, in der Sprechblase steht er weiter (Dietmar: „In der Sprechblase mit Namen und beim Sprechen ohne"). „Kuckuck" ist raus (Dietmar: „Das spricht die nicht besonders gut aus"), jetzt „Huhu".
- **Lern-Modus-Schalter rechts neben dem Namen (Stand 306).** Dietmar, mit dem Bild eines „Kochmodus"-Schalters: „Das möchte ich rechts neben dem Namen." Auf der Startseite steht jetzt „Lern-Modus" mit Schalter und darunter „ⓘ Display bleibt an" – in Sachlich in der Zeile „Guten Tag, Dietmar", in Verspielt neben dem Namen. Schalter und Haken in den Einstellungen sind dasselbe.
- **Einstellungen mit Struktur in der App (Stand 306).** Dietmar: „In den Einstellungen möchte ich ebenfalls mehr Struktur. Da ist vieles Durcheinander. In der mobilen Version war es besser. Mir fehlt die Umstellung von den Farben in den Antworten." Die Ordnung des Handy-Browsers gilt jetzt auch in der echten App (sie war dort ausgenommen): unter Anpassen drei Gruppen – *Aussehen* (Stil der App, Farbe, Form, Stil der Frage mit Antwortfarben, Anzeigegröße), *Begleiter* (Begleiter, Funki, ISS), *Beim Üben* (Tagesziel, Lern-Modus, Töne beim Tippen, Leisten); unter Allgemein nur Profilbild, Chat, Nachschlagen. Damit sind Stil der Frage und die Antwortfarben wieder in der App.
- **Funk-ABC: der Wake-up-Call (Stand 306).** Dietmar, mit der NASA-Aufnahme STS-26: „Eine Erklärung von Maja: Wusstest du das die Bodenkontrolle jeden Tag die ISS weckt? – wake-up-call anhören". Neuer Begriff im Funk-ABC und als ISS-Spruch; der Knopf „Wake-up-Call anhören" führt zu den Originalen bei YouTube. Die Aufnahme selbst bleibt draußen (Robin Williams' Stimme gehört seinen Erben).
- **Einstellungen ohne PC-Kram in der App (Stand 306).** Dietmar: „In der Android App gibt es Funktionen die aus der Desktop Version sind. Zum Beispiel Mouseoverlay. Was können wir alles entfernen?" In der echten App ausgeblendet: Beamer-Modus, Chat rechts andocken, Vollbild am Handy, die Zweiteilung der Anzeigegröße (Normal/Vollbild F11), Antwort hervorheben (Mouseover), Knöpfe vorlesen (Maus), Tastatur, Bilder vergrößern (Maus), Am Beamer, der Reiter Lerncoach, der Klickton „am Rechner" und die Druckknöpfe. Dazu Wörter: „Rechner" → „Handy", „Strg+V" → „Einfügen" (`appEinstellungenAufraeumen`).
- **Stimmenwahl in der App (Stand 305).** Dietmar, nach dem Umstieg von Acapela auf Google: „irgendwie klingt das immer noch wie ein Mann" – „ich kann die Sprache nur auf Deutsch umstellen kein Mann keine Frau". Die App sagte dem Sprachmodul bisher nur „Deutsch" und nahm dessen Standardstimme. Jetzt zählt sie alle deutschen Stimmen des Handys auf; unter Einstellungen → Nachteilsausgleich stehen sie mit „Anhören" zur Wahl, die gewählte bleibt gespeichert und wird bei jedem Start wieder gesetzt (`Stimme.java`: stimmen/waehlen/probe, `MainActivity.java`, Index.html `appStimmenNachziehen`).
- **Die Ergebnisseite neu – rechteckige Kachel mit Siegel.** Dietmar, mit dem Bild eines anderen Trainers: „Wie würde es aussehen wenn wir beides miteinander verschmelzen?" und „Kann man das irgendwie oben in einer rechteckigen Kachel einbauen? Das runde Siegel wirkt da so freistehend eher doof." Oben steht jetzt eine blaue Kachel mit einem selbst gezeichneten runden Siegel (gezackter Rand, Bogentext, in der Mitte die Mütze von 50 Ohm): „Prüfung bestanden" bzw. „Runde bestanden", bei knappem Ergebnis „Nachprüfung möglich" (gelb), sonst „Weiter üben" (grau). Daneben „22 von 25 richtig", darunter Prozent und die nötige Punktzahl. Gilt für beide Stile und auch im Lernmodus; Maja tritt auf der Ergebnisseite nicht mehr auf (Dietmar: „Maja wird bei verspielt nicht benötigt"), Konfetti und Fanfare bleiben (Dietmar: „mit Konfetti und Fanfare, dann passt es").
- **„Ergebnis teilen" – mit Bild.** Dietmar: „Den Button Teilen habe ich noch nicht gesehen. Wäre eine gute Werbung für uns!" Der Knopf steht auf jeder Ergebnisseite direkt unter der Kachel. Geteilt wird ein fertiges Bild (Siegel, „Prüfung bestanden", Karte „Technik · Klasse N · 25 Fragen" mit Punktestand und dem nummerierten Raster grün/rot, Fußzeile Amateurfunk-Trainer · amateurfunk-trainer.com) zusammen mit Text und Link – über das Teilen-Fenster des Handys; am PC wird das Bild gespeichert und der Text in die Zwischenablage gelegt. Nach Dietmars Vorlage: „Geteilt würde mir in der Art besser gefallen."
- **Das Fragenraster lässt sich einklappen.** Dietmar: „Die Fragen, eingeklappt, könnte man das noch teilen?" Die nummerierten Felder stehen in einer Zeile „Deine 25 Fragen · 22 ✓ · 3 ✗", am Handy eingeklappt, am PC offen. „Fehler üben (n)" und „Prüfungszettel" bleiben unten (Dietmar: „Das gehört noch unten mit dazu").
- **Sachlich bekommt die große blaue Startkarte** – wie verspielt, nur ohne Maja, Ecken wie im sachlichen Stil, die Wellen laufen langsam. Dietmar: „Dieses Fenster ist schon ein ziemlicher Eyecatcher und man sieht sofort, wo es eigentlich richtig zur Sache geht."
- **Neue Store-Bilder** in Hell und Dunkel (je acht, mit der neuen Ergebnisseite), unter `_PlayStore\Screenshots-2026-10-23`.

### Geändert
- **Kacheln am PC heben sich beim Überfahren** (Stand 301) und die **Forum-Kachel ist bei „rund" wirklich rund** (Stand 302).
- **Titel der Ergebnisseite kürzer.** „Bestanden: 22 von 25 richtig" lief am Handy über vier Zeilen; der Status steht jetzt in der Zeile darunter.

### Behoben
- **Das Blinken in der App (Stand 306).** Dietmar, mit Video vom Xiaomi („Bei meiner Frau ihrem Samsung auch"): auf der Auswertung des Prüfungssimulators wurde der Bildschirm alle ein bis zwei Sekunden für einen Augenblick weiß. Dahinter lief die große Startkarte weiter – die Funkwellen zeichnen 60-mal je Sekunde einen neuen Farbverlauf über die ganze Karte, darüber liegen Flächen mit Weichzeichner. Das schafft die Grafik mancher Handys nicht und lässt Kacheln fallen: der weiße Blitz. Jetzt laufen die Wellen in Schritten (12 Bilder je Sekunde) und halten an, sobald die Startseite nicht zu sehen ist – in einer Runde, hinter einem Fenster, im Hintergrund (`html.start-ruht`).
- **Dunkler Modus im verspielten Stil der App.** In der echten Android-App fehlte dem Seitenkopf die Klasse für den Fragenstil, deshalb griffen die bunten Farben nicht – im Browser am Handy schon. Jetzt gilt in der App dasselbe wie dort: ohne eigene Wahl sind die Fragen bei verspielt bunt, bei sachlich petrol.
- **Ohne Netz trotzdem Fragen (Webseite).** Dietmar, mit Bild vom Handy („Keine Internetverbindung", „Klasse N · lädt…", „0 Fragen offen"): Der Trainer holt den Katalog mit einem Zeitstempel in der Adresse, und der Offline-Speicher der Webseite fand ihn deshalb nie wieder. `sw.js` legt die Dateien jetzt ohne Zeitstempel ab und sucht auch so; nach dem ersten Besuch mit Netz läuft der Trainer im Browser auch offline.
- **Kontraste:** gelbe Kachel bei „Nachprüfung möglich" dunkler, Chips und Felder im hellen Modus kräftiger, Beschriftungen der Kacheln im dunklen sachlichen Stil heller; die Zeile „Deine 25 Fragen" bricht nicht mehr um.

## [1.299.0] - 2026-10-06
Stand 232 · 20.10.2026

### Neu
- **Der Lernpfad – die vierzehn Lektionen als Weg mit Stationen.** Bisher standen die Lektionen als Liste da: vierzehn Zeilen, alle gleich wichtig, und keine Antwort auf die Frage, die man wirklich hat – *wo stehe ich, und was ist als Nächstes dran?* Unter „Lehrgang" liegt jetzt eine Karte mit dem ganzen Weg. Oben ein Streifen aus vierzehn Feldern: grün, was sitzt, türkis die Station, die dran ist, grau der Rest – ein Blick genügt. Darunter die Stationen selbst, verbunden wie Haltestellen auf einer Linie: geschaffte mit Haken und dem Zeichen ihrer **QSL-Karte**, die laufende mit Balken und der Marke „dran", die kommenden mit ihrer Fragenzahl. Angetippt startet eine offene Station gleich ihre Fragen, eine geschaffte öffnet das Album mit den Karten. Damit die Karte nicht zur langen Liste wird, stehen nur die Stationen um die aktuelle herum da; „Alle 14 Stationen" klappt den ganzen Weg auf. Der Satz darunter nennt immer den nächsten Schritt – „noch 28 Fragen, dann kommt die QSL-Karte". (Zweiter Teil von Etappe 3.)
- **„Bist du bereit?" – die Prüfungsreife je Teil.** Der Trainer sagte bisher nur, *wie viel* schon gelernt ist. Die eigentliche Frage ist aber: Würdest du heute bestehen – und zwar in jedem der drei Teile einzeln? Genau daran scheitert die Prüfung: Wer in Technik glänzt und in Betrieb patzt, fällt durch. Unter „Prüfung" steht jetzt eine Karte, die aus den **letzten zehn Prüfungen je Teil** rechnet: *bereit* (im Schnitt höchstens 5 Fehler von 25, dieselbe Hürde wie bei der echten Prüfung), *fast* (6 bis 8) oder *offen*. Dazu ein Satz, der den nächsten Schritt nennt. Gezählt wird jede 25er-Prüfung eines Teils und jeder Teil einer Simulation. Die Karte erscheint erst, wenn es etwas zu zeigen gibt. (Erster Teil von Etappe 3; aus drei Vorschlägen gewählt.) Die drei Zeichen sind selbst gezeichnet statt von der Stange – **Urkunde mit Paragraph**, **Morsetaste** und **Richtantenne**, alles aus Linien, damit sie bei jeder Größe scharf bleiben und die Farbe der Karte annehmen. (Dietmar: „Da gehört kein Laster rein." – „Betrieb Morse-Taste, klingt doch gut.") Die Morsetaste ist nach einer Vorlage von Dietmar gezeichnet – Grundplatte, Lagerbock mit Loch, durchlaufender Hebel, Kontakt und Pfosten, rechts der Griff – und sitzt etwas größer im Kasten, weil das Zeichen breit und flach ist.

### Geändert
- **„Dein Lernpfad" endet bündig.** Dietmar: „Er sitzt etwas, nur ein paar Pixel, höher." Die rechte Spalte hatte unten 4 px Polster, deshalb endete der Lernpfad knapp über Maja-Karte und Prüfungs-Karte. Jetzt enden alle drei Spalten auf derselben Kante (bei drei Fenstergrößen nachgemessen).
- **Untere Leiste am PC ein paar Millimeter tiefer.** Dietmar: „Die Leiste unten kann paar mm nach unten." Sie sitzt jetzt 3 statt 12 px über dem Fensterrand; die Seite bekommt dadurch etwas mehr Höhe.
- **Chat und Suche am PC als Buttons.** Dietmar: „Kann man aus den Icons auch Buttons machen? Hätte das gerne bei Chat und Suche." In der oberen Leiste sehen beide jetzt aus wie Forum und Abmelden: Rahmen, Symbol und Wort. Am Handy bleibt es bei den Symbolen.
- **XP-Anzeige ist antippbar.** Dietmar: „Wenn ich auf XP klicke, kommt nichts." Das war nur eine Anzeige. Jetzt öffnet ein Klick die Stufen-Übersicht (wie die Level-Karte), auch per Tastatur.
- **Forum-Chat zeigt immer Datum und Uhrzeit.** Dietmar: „Im Forum Chat möchte ich immer Datum und die Uhrzeit haben." Bisher stand bei Zeilen von heute nur die Uhrzeit. Jetzt steht überall z. B. „20.10. 11:44" (das Jahr nur bei älteren Jahrgängen); die Zeitspalte ist breit genug, damit die Namen bündig stehen. (Webseite, Forum-Seite)
- **Maja kommt nicht mehr sofort ins Bild.** Dietmar: „Sofort beim Start ist etwas lästig." Von selbst tritt sie erst auf, wenn man sie in der Karte antippt oder zwei Knöpfe gedrückt hat.
- **PC: Name groß unten in der Maja-Karte, XP bei der Klasse.** „Guten Morgen, Dietmar" steht jetzt größer über „… Fragen warten auf dich"; die XP-Anzeige sitzt links neben der Klassen-Wahl, neben der Version.
- **PC-Startseite füllt die Höhe wirklich aus und endet überall auf einer Linie.** Dietmar: „Bildgröße steht auf automatisch und es ist eine Lücke drin" und „Maja ist länger als die Seite rechts. Die Kacheln in der Mitte müssen wieder etwas größer werden." Die Seite rechnet jetzt am Ergebnis nach (in Bildschirm-Pixeln, also auch bei gezoomtem Browser): zu hoch wird sie kleiner, zu niedrig bis 112 % größer. Maja-Karte, Kacheln samt Prüfungs-Karte und rechte Spalte enden auf derselben Kante; die Kachelreihen teilen sich die freie Höhe, der Lernpfad verteilt seine Stationen.
- **Untere Reiter regeln sich selbst bündig.** Gemessen an den Kacheln, bis die erste links und die letzte rechts auf den Kanten der Hauptfläche sitzen.
- **Klassen-Wahl links neben der Version** (statt rechts bei XP und Forum).
- **Untere Leiste: wirklich bündig.** Bei Dietmars Bildschirm standen die Kacheln unten 65 px weiter außen als die Hauptfläche (die Rechnung ging von einem ungezoomten Fenster aus). Jetzt misst die Seite an den Kacheln selbst und regelt nach, bis die erste links und die letzte rechts genau auf den Kanten der Hauptfläche sitzen.
- **Untere Leiste am PC: breite Kacheln, bündig mit der Hauptfläche.** Dietmar: „Die Buttons liegen rechts und links außerhalb … sie sollen rechts und links mit dem Hauptfenster bündig werden" und „die Kachel zum Anklicken kann etwas breiter werden". Die fünf Reiter sind jetzt Kacheln (180 px); die erste sitzt links, die letzte rechts genau auf der Kante der Hauptfläche, auch wenn das Fenster kleiner wird.
- **PC-Ansicht „wie die App": alles passt auf einen Bildschirm.** Dietmar: „Mein Bildschirm hat 1891x943, größer darf es nicht werden. Auf der Größe muss alles rein. Wenn möglich dynamisch, damit es auch auf kleineren Monitoren wie Laptop passt." Die Startseite füllt jetzt genau die Fensterhöhe ohne Scrollen; ist das Fenster niedriger, rechnet sie sich automatisch kleiner (bis 55 %).
- **Knöpfe oben in der Leiste, Name groß bei Maja.** Forum, Klasse, XP, Server und Abmelden sitzen in der oberen Leiste; „Guten Morgen, Dietmar" steht groß in der Maja-Karte, die zweite Kopfzeile fällt weg.
- **Kacheln kompakt:** Symbol links, Text rechts daneben (halb so hoch), die Langtexte entfallen, „Lernstand" läuft über die ganze Breite. Die Prüfungs-Karte steht in der mittleren Spalte, die mittlere Spalte ist breiter.
- **PC-Ansicht „wie die App": rechte Spalte ohne Löcher und ohne Überschriften.** Zwischen Fortschritt und Lehrgang klaffte eine Lücke – dort stand der Verlaufskasten, der bei wenig Platz nur unsichtbar gemacht wurde, aber weiter Platz wegnahm; eine zweite Lücke entstand über der Prüftermin-Karte durch deren automatischen Rand. Beides ist weg, die Karten stehen jetzt bündig untereinander. Dazu sind am PC die Zeilen „Dein Level", „Dein Fortschritt" und „Lehrgang" raus: jede Karte trägt ihre Überschrift selbst. (Dietmar: „was sollen diese 2 Lücken?" – „diesen Text aus der Main entfernen.")
- **Forum-Knopf am PC rechts, links neben Abmelden.** In der Kopfzeile saß er zwischen Gruß und den Chips, also mitten im Nichts. Jetzt steht er in der rechten Gruppe, direkt links von Abmelden. In der App bleibt er, wo er ist. (Dietmar: „Der Button Forum sitzt mitten drin.")
- **Forum-Chat: ganze Zeilen statt 120 Zeichen.** Wer nicht angemeldet war, sah im Chat auf der Forum-Übersicht nur die ersten 120 Zeichen jeder Zeile – mitten im Wort abgeschnitten. Jetzt kommt die ganze Zeile (geschrieben werden dürfen 300). Das betrifft den Worker, nicht den Trainer. (Dietmar: „im chat ist der Text abgeschnitten")

- **Werbung in eigener Sache: das Forum.** Dietmar: „Derzeit denken viele, das ist nur eine LAN-App. Wir haben jetzt aber auch ein Forum und das soll auch diskutiert werden." Das Forum steht jetzt an drei Stellen: als **Knopf oben in der Kopfzeile**, und zwar mit dem Wort „Forum" – der Abmelde-Knopf daneben trägt nur noch sein Zeichen (Dietmar: „Wenn ich auf Abmelden klicke, fragt er sowieso nochmal nach […] Deswegen können wir da auch den Text weglassen."; fürs Vorlesen steht das Wort im aria-label), als eigene **Kachel** unter „Üben" („Forum – fragen und mitreden"), als erste Zeile im Blatt **Hilfe & Kurse**, und **Funki bzw. Maja erklären es im Rundgang als allerersten Halt**: „Zuerst das Beste: unser Forum! Hier bist du nicht allein – frag, was du nicht verstehst, und echte Funkamateure antworten dir." Auch der Schlusssatz des Rundgangs weist jetzt darauf hin. Ist das Forum gerade nicht erreichbar, verschwinden Knopf und Kachel von selbst und der Rundgang überspringt den Halt.
- **Kopfzeile aufgeräumt.** Der Gruß ist von 22 auf 20 Pixel heruntergegangen, damit er neben den 14-Pixel-Knöpfen nicht erschlägt (Dietmar: „Die Schrift ist jetzt viel größer als die Buttons daneben“). Außerdem: Dietmar: „Die Schrift ist jetzt viel größer als die Buttons daneben.“ Der Gruß stand mit 23 Pixeln neben 14-Pixel-Knöpfen; er ist jetzt 19 Pixel groß (auf schmalen Geräten 17,5) und steht mit den Knöpfen im Gleichgewicht. Außerdem: Dietmar mit einem Bild: „diese Buttons sind schon sehr verrutscht. Man könnte die von der Länge so anpassen, dass es rechts und links auch anständig bündig ist." Die beiden Chips („Klasse N · 571 Fragen" und die XP) stehen jetzt genau an den Außenkanten, bündig mit dem Gruß links und dem Knopf rechts.
- **„Hier hat es gehakt" klappt jetzt zu.** Dietmar: „Wenn ich jetzt viele Fehler habe, habe ich ein Problem, weil dann wird das viel zu lang. […] sollte man das irgendwie einklappen können oder eingeklappt sein beim Öffnen." Bis zu drei Fehler stehen weiterhin offen da – die will man sehen. Ab vier ist die Liste zugeklappt: Überschrift, die Zahl, und „ansehen". Ein Tipper öffnet sie. Nach einer Runde mit 16 Fehlern ist die Seite damit nur noch halb so lang. Die Fragentexte stehen jetzt außerdem höchstens zweizeilig.
- **Die Ergebnisseite sieht in der App jetzt aus wie die App.** Dietmar am Handy: „Dieser lila Rand gefällt mir in der App […] nicht. Es wirkt auch irgendwie alles sehr abgeschnitten und gar nicht wie ein Teil von der App." – „Es sieht aus wie ein Blatt, was man einem vorlegt." Stimmt: Es war ein lila Plakat mit einem weißen Blatt darin. In der App spricht jetzt alles dieselbe Sprache wie die Startseite: heller Grund, darauf Karten mit weichen Ecken und weichem Schatten. Der Begleiter sitzt in einer Karte wie „Bereit für eine Runde?", das Ergebnis in der Karte darunter. Am PC bleibt die Plakat-Ansicht, dort hat sie Platz.

### Behoben
- **Kein Scrollen und kein Größenwechsel mehr auf der PC-Startseite.** Dietmar (mit Video): „Minimal kann ich scrollen und dabei verändert es die Größe. Das gefällt mir gar nicht." Die Höhenrechnung hing von der Scrollposition ab, deshalb schrumpfte die Seite beim Scrollen. Jetzt ist sie unabhängig vom Scrollen, und solange alles passt, ist die Seite nicht scrollbar. Nur wenn selbst die kleinste Stufe nicht reicht, bleibt Scrollen möglich.
- „noch **-16** richtige Antworten bis Stufe 17": Die letzte Stufe hängt nicht an Punkten, sondern an zehn bestandenen Prüfungssimulationen. Wer die Punkte dafür längst hatte, bekam eine negative Zahl zu sehen. Jetzt steht dort: „Stufe 17 gibt es mit zehn bestandenen Prüfungssimulationen."
- Das Schild „Grenze 16" unter dem Balken lief aus dem Bild heraus, wenn die Grenze ganz rechts lag (zum Beispiel bei einer einzelnen Frage). Es hängt jetzt ab 80 % rechtsbündig.
- Der Stempel „RUNDE BESTANDEN" schnitt am Handy das Datum an.
- **Stil Sachlich:** Im Kopf standen Gruß, Termin, Forum und Abmelden in einer Zeile – am Handy war der Gruß zusammengequetscht und abgeschnitten („Guten Mor…"). Der Gruß bekommt dort jetzt die ganze erste Zeile, die Knöpfe rücken darunter.
- **Webseite:** Im Fußbereich klaffte am Handy eine große Lücke – die vier Spalten standen in einem starren Raster, und die kurze Spalte „Trainer" ließ darunter Leere. Die Blöcke fließen jetzt ineinander, ohne Loch.

Stand 219 · 20.10.2026

### Neu
- **Dein Begleiter auf der Ergebnisseite** (Stil Verspielt). Auf der Ergebnisseite stand bisher immer Maja – auch bei denen, die Funki als Begleiter gewählt hatten. Jetzt steht dort der Begleiter, den man sich ausgesucht hat, und er freut sich kurz: **Funki springt mit beiden Armen hoch, Maja macht ihre Rolle in der Schwerelosigkeit** – dieselbe Bewegung wie sonst im Trainer. Danach schwebt sie weiter wie bisher. Abschaltbar unter Einstellungen → „Belohnung“ → „Der Begleiter freut sich am Rundenende“; im Stil Sachlich und bei „weniger Bewegung“ bleibt alles ruhig. (Etappe 2 des neuen Stils, Fassung C aus drei Entwürfen.)

### Behoben
- Die Bestätigung „Das war die richtige Antwort“ markierte beim schnellen Weiterblättern die falsche Frage: Kam die nächste Frage innerhalb von 0,3 Sekunden, landete die gelbe Marke auf einer Antwort der neuen Frage. Die Marke hängt jetzt an der Frage, zu der der Satz gehört – gesprochen wird er weiterhin.
- „Fehler melden“ auf der Projektseite führte zu den GitHub-Issues – dafür braucht man ein GitHub-Konto, und das hat kaum jemand. Beide Stellen (Fußzeile und der Absatz „Was der Trainer nicht ist“) bieten jetzt **Forum, Facebook-Seite und E-Mail** an, ganz ohne Anmeldung bei GitHub.

Stand 218 · 20.10.2026

### Geändert
- **Technik-Teil komplett gegengeprüft.** Damit sind jetzt alle 1750 Erklärungen einmal unabhängig nachgeprüft (Vorschriften 198, Betrieb 167, Technik 1385). Die restlichen 752 Technik-Erklärungen ohne Rechnung wurden von acht unabhängigen Prüfungen durchgesehen; 18 Erklärungen sind berichtigt worden: AD418 (im A-Betrieb fließt im Ruhezustand der volle Arbeitspunktstrom, nicht die Hälfte), AF308 (der Vorzeichenwechsel am invertierenden Verstärker ist eine Phasendrehung um 180°), ED211 (ein Bandpass braucht nicht zwingend eine Spule – auch RC- und Quarzfilter sind Bandpässe), AF303 (beim Mischen bleiben beide Seitenbänder stehen, bis das Filter eines wegnimmt), AJ204 (keine Harmonische von 29,5 MHz fällt in 144–146 MHz; die Störung kommt anders zustande), AG223 (bei 3/4 λ hebt sich die Hauptkeule auf etwa 50° an, die zweite Keule bleibt flach), AB106 und AB107 (undotiertes Silizium ist ein Eigenhalbleiter, kein Isolator), AC516 (ein steifer Basisspannungsteiler stabilisiert nicht gegen Erwärmung, solange der Emitterwiderstand fehlt), AC512 (dem Bipolartransistor entspricht beim FET: Emitter ↔ Source – das Gate hat am Bipolartransistor keine Entsprechung), AG413 (der Speisepunkt der gestreckten Ganzwellenantenne liegt bei etwa 75 Ω), AJ216 (die Abschirmung der einzelnen Stufen ist die Entkopplung, nicht eine zusätzliche Maßnahme). Genauer formuliert: AB109, AF113, AE212, NH303, AG318 (gegen den Skineffekt helfen Rohre statt Volldraht) und AG427.

Stand 217 · 19.10.2026

### Geändert
- Erklärungen berichtigt: VD724 (EIRP genauer erklärt; „25 W kommt nicht vor“ war falsch – 25 W PEP gilt für Klasse A bei 50,4–52 MHz) und VD737 (1 W gibt es als ERP-Grenze auf Lang- und Mittelwelle). Außerdem VE506 (Anzeige bei der Bundesnetzagentur ab 10 W EIRP nach § 9 Abs. 1 BEMFV ergänzt) und AK204 (Verbrennungsgefahr sachlicher beschrieben, Spannung am Strahler genauer). Danke an die kritische Zweitprüfung.
- Weitere Erklärungen berichtigt: VC109 (Standortbescheinigung nach § 8/§ 9 BEMFV genauer), VD109 und VE305 (vorsichtiger formuliert) sowie VD727, VD729 und VD734 (10 W PEP gelten unter der Woche im oberen 160-m-Bereich 1890–2000 kHz für Klasse A und E – nicht „für Klasse N“; an Wochenenden dürfen dort A 750 W und E 100 W PEP). VD304: Rufzeichenzusatz im Ausbildungsfunk genauer – „/T“ bei Telegrafie und digitalen Betriebsarten, „/Trainee“ im Sprechfunk. VD107 (Unterlagen werden auf Anforderung vorgelegt, § 16 Abs. 5 AFuV) und VC119 (Recht auf eigene Störfestigkeit – Kehrseite ist die Hinnahmepflicht nach § 7 Abs. 2 AFuG) genauer. VD606 und VD609 (Remote-Betrieb) mit Fundstelle § 13a AFuV. VD106: „allgemein anerkannte Regeln der Technik“ ist nicht dasselbe wie „Stand der Technik“ – genauer erklärt. VE602: „Baurecht ist Sache der Länder“ war zu pauschal (das Baugesetzbuch ist Bundesrecht; die Bauordnungen sind Landesrecht). VE507 mit Fundstelle § 9 BEMFV. VE102 (§ 91 TKG), VC114 (§ 5 Abs. 4 AFuG) mit Fundstelle; VB105: „keine CEPT-Empfehlung für Klasse N“ war missverständlich – die CEPT-Novice-Regelung gibt es, Deutschland hat dafür die Klasse E gemeldet. VD114 (§ 15 AFuV: Rufzeichen und Name bleiben auch nach Widerspruch in der Liste) und VD602 (§ 13a Abs. 3 AFuV), VD111 (§ 16 Abs. 6 AFuV), VD110 (§ 16 Abs. 4 AFuV), VC120 (§ 7 Abs. 2 AFuG), VC116 (§ 5 Abs. 1 AFuG, Klubstation ergänzt) und VC110 (§ 5 Abs. 5 AFuG) mit Fundstelle; ebenso VB106 (ECC (05)06 Ziffer 2.2), VA304 (RR 25.5) und VA103 (RR 1.57). VE403: „dürfen kein CE-Zeichen tragen“ war zu streng – Selbstbau braucht keins. VC124: Bußgeldhöhen nach § 9 AFuG genau (10000 Euro nur für geschäftsmäßige TK-Dienste). VD117 (§ 2 Nr. 3 AFuV), VD205 (§ 11 Abs. 1 AFuV), VD601 (§ 13a AFuV) und VD408 (dauerhafte Verlegung anzeigen) genauer. VE103 mit Fundstelle § 228 Abs. 2 Nr. 17 TKG. VD105 (§ 16 Abs. 9 AFuV), VD104 (§ 16 Abs. 8 AFuV), VD119 (§ 2 Nr. 6 AFuV), VE510 (§ 9 Abs. 4 BEMFV), VD605 (§ 2 Nr. 6a AFuV) mit Fundstelle. VD728: Die Ausnahmen von den 750 W der Klasse A waren unvollständig aufgezählt (auch 6 m, oberes 160 m, 60 m, LW/MW). Fundstellen auch bei VD501, VD305, VC122, VC121, VC111, VE514, VE512, VE509, VE519, VD303. VD709: Leistungsgrenze der Klasse E ab 1850 kHz genauer. Betriebs-Teil komplett gegengeprüft (167 Erklärungen): BA106 („Alfa, nicht Amerika“) und BD303 (O-Landeskenner) präzisiert.
- Technik-Rechenwege (475 Rechenaufgaben) unabhängig nachgerechnet. Berichtigt: AG423 (die λ/2-Umwegleitung transformiert 1:1, die 60 Ω entstehen durch die Parallelschaltung der beiden 120-Ω-Hälften – wie in AG424), EI405 (Richtung der Kabeldämpfung), NC403, AG226 (doppelter Gewinn = doppelte Fläche), AG229, AG307 (95 Ω entstehen mit dem Manteldurchmesser), AJ224/AJ225 (Bereiche 1,7–35 MHz und 50–1000 MHz), AI609 (RG213 ≈ 8 dB/100 m), AE309, EA115, EB511, EF202 (Produkte 3. Ordnung), EJ210, EH102 (E-Schicht), EA108, NH306, AE208.
- Für Suchmaschinen: Der Trainer gibt jetzt seine eigene Adresse (trainer.amateurfunk-trainer.com) als Hauptadresse an. Bisher zeigte er auf die Webseite – noch aus der Zeit, als dort der Trainer lag.

Stand 216 · 19.10.2026

### Neu
- **Ergebnis teilen:** Nach einer bestandenen Prüfung steht auf der Ergebnisseite der Knopf „Ergebnis teilen“. Am Handy öffnet er die Auswahl (WhatsApp, Signal, Telegram …), am PC wird der Text kopiert – z. B. „Bestanden! 23 von 25 richtig (92 %) in der Amateurfunk-Prüfungssimulation Klasse N. Geübt mit dem kostenlosen Amateurfunk-Trainer: amateurfunk-trainer.com/klasse-n/“.

Stand 215 · 19.10.2026

### Behoben
- „Lernstand speichern“ (Datei): Die bestandenen Prüfungssimulationen („4 von 10“) und die letzten Prüfungen kamen nicht mit in die Datei – nach dem Einlesen auf einem anderen Gerät stand wieder „0 von 10“. Jetzt reisen sie mit, ebenso Merkliste, Notizen, Prüfungstermin und Blätter-Stand. Beim Einlesen wird zusammengeführt: Der Zähler wird nie kleiner, Listen werden vereint.

Stand 214 · 19.10.2026

### Behoben
- Android-App stürzte nach dem Update sofort beim Start ab. Ursache war eine Zeile in Server.js (Prüfung des Namens beim Lernstand mitnehmen), die das Node.js der Android-App nicht lesen kann. Sie ist jetzt so geschrieben, dass sie überall läuft.
- Handy: Bei Fragen mit sehr langen Wörtern (z. B. VD701 „Frequenznutzungsplanaufstellungsverordnung“) liefen die Antwortkästen über den Bildschirmrand. Lange Wörter werden jetzt umbrochen.

### Geändert
- „Dein Fortschritt“: Unter „… Fragen sitzen schon“ steht jetzt, wie viele Fragen schon richtig beantwortet sind, aber noch nicht sitzen. Eine Frage sitzt nach 3× richtig hintereinander – vorher sah es nach einer Lernrunde so aus, als wäre nichts passiert.

Stand 213 · 19.10.2026

### Behoben
- Handy, Wechsel von Sachlich auf Verspielt in den Einstellungen: Die Startseite blieb weiß, erst nach dem Neustart des Browsers war sie da. Der Stil der Frage wechselt jetzt beim Umschalten mit (Verspielt: Bunt, Sachlich: Petrol), solange keiner ausdrücklich gewählt ist.

Stand 212 · 19.10.2026

### Geändert
- **Neue Ergebnisseite** nach jeder Runde, jeder Prüfung und dem Prüfungssimulator – statt des kleinen Fensters oben: groß und mittig, mit dem Ergebnis („22 von 25 richtig“, Quote, nötige Richtige, beim Simulator Zeit und die drei Teile), einem Balken mit der Grenze, allen Fragen als grüne/rote Kästchen und der Liste der falsch beantworteten Fragen. Ein Klick auf eine Frage zeigt sie mit deiner und der richtigen Antwort und der Erklärung. Bei „bestanden“ ein Stempel („Prüfung bestanden“, „Runde bestanden“, bei Grauzone „Nachprüfung möglich“), Fanfare und Konfetti.
- Stil **Verspielt**: Maja gratuliert (oder macht Mut), dazu gesammelte XP, Serie und deine Stufe. Stil **Sachlich**: ohne Maja, ruhig mit Richtig/Fehler/Quote/Zeit.
- Passt aufs Handy (einspaltig, Maja klein oben) und in den dunklen Modus. Der Prüfungszettel springt nicht mehr von selbst auf, sondern kommt über den Knopf „Prüfungszettel“.

### Behoben
- Das alte Fenster zeigte nach jeder bestandenen Runde „Bestanden! (19/25)“, auch wenn die Runde nur eine Frage hatte.

Stand 211 · 19.10.2026

### Geändert
- Abschied für Besucher („Danke fürs Üben!“): Unter dem Download-Knopf steht jetzt „Für Windows, Linux, Mac und Android“ und der Hinweis „Demnächst auch im Google Play Store“.

Stand 210 · 19.10.2026

Stand 209 · 19.10.2026

### Geändert
- Große Erklärung: Ein Klick ins Fenster (nicht auf einen Knopf) oder daneben schließt sie und zeigt wieder die Antworten. Oben rechts steht dafür ein deutlicher roter Knopf **✕ Schließen**.

Stand 208 · 19.10.2026

### Geändert
- Die Karte „Letzte Prüfungen“ heißt jetzt **Dein Verlauf**.
- Der Knopf **Erklärung** öffnet die Erklärung jetzt sofort im großen Fenster. „Kleiner“ führt zum Kasten an der Stelle der Antworten, das ✕ schließt beides und zeigt wieder die Antworten.

Stand 207 · 19.10.2026

### Hinzugefügt
- Karte „Letzte Prüfungen“: Jede Zeile hat jetzt einen Mülleimer. Nach einer Rückfrage wird der Eintrag aus dem Verlauf gelöscht.

Stand 206 · 19.10.2026

### Hinzugefügt
- PC, Ansicht „Wie die App“, Stil Verspielt: In der Lücke unter „Dein Fortschritt“ steht jetzt die Karte **Letzte Prüfungen**: die letzten Runden mit Datum, Teil, Richtige, Prozent und bestanden/nicht bestanden. Ein Klick auf eine Zeile öffnet die Fehler dieser Runde, „Alle“ öffnet den Verlauf. Es stehen so viele Zeilen da, wie Platz ist (höchstens fünf).

### Geändert
- „Deine Stufen“: **Dein Prüfungszettel** ist jetzt ein deutlicher grüner Knopf und steht direkt neben „Du hast … XP – noch … bis zum …“.

Stand 205 · 19.10.2026

### Behoben
- PC-Fassung aus dem Arbeitsordner, Stil Verspielt: Die Startseite war nur halb so breit, rechts standen „Folien zum Lehrgang“ und ein ✕ frei im Bild. Ursache: zwölf CSS-Regeln für runde Ecken (`:is(` doppelt geöffnet, einmal geschlossen). Ab der ersten fehlerhaften Regel verwarf der Browser den Rest des Stilblocks, darunter das Blatt von unten und die Folien. In der Cloud-Fassung fiel es nicht auf, weil der Bau die Stile dort neu ordnet. Alle zwölf Regeln sind repariert.

Stand 204 · 19.10.2026

### Behoben
- PC, Ansicht „Wie die App“: Der Kasten „Dein Fortschritt“ hatte große Lücken, weil er sich über die ganze Spalte streckte. Er ist jetzt so hoch wie sein Inhalt; die Prüftermin-Karte sitzt unten bündig mit der Runde.
- Die Kacheln füllen jetzt vier volle Reihen: neu dazu kommen Diplome (QSL-Album) und Lernstand (sichern und einlesen).

Stand 203 · 19.10.2026

### Behoben
- PC, Ansicht „Wie die App“: Die Startseite war höher als der Bildschirm, seit Videos, Hilfe & Kurse und Rufzeichen bei den Kacheln stehen (vier Reihen, alle so hoch wie die längste Beschreibung). Die Beschreibungen sind jetzt höchstens zwei Zeilen lang, die Untertitel einzeilig, das Polster etwas kleiner.
- Der Hinweiston-Kasten unten links ist weg.
- Hinweiston: neue Fassung von `sounds/formelblatt.mp3`; die Datei trägt eine Versionsnummer im Aufruf, damit der Browser nicht die alte aus dem Zwischenspeicher spielt.

### Geändert
- PC, Ansicht „Wie die App“: Die Überschrift „Alles auf einen Klick“ über der Knopfreihe ist entfernt.

Stand 202 · 19.10.2026

### Behoben
- Hinweiston: Der Trainer versucht den Ton jetzt immer sofort. Hat man den Ton für die Seite im Browser erlaubt (Edge: Medien-Autoplay → Zulassen), kommt er auch ohne vorherigen Klick; nur bei echter Browser-Sperre wird er vorgemerkt (ohne Hinweis-Kasten unten links).

Stand 201 · 19.10.2026

### Geändert
- Der Hinweiston beim Formelblatt ist jetzt Dietmars eigene Datei `sounds/formelblatt.mp3`. Der selbst erzeugte Zweiklang bleibt als Ersatz, falls die Datei fehlt. Wie bisher spielt der Browser Ton erst nach einem Klick in die Seite; bis dahin wird der Ton vorgemerkt.

Stand 200 · 19.10.2026

### Behoben
- Formelton: Wird eine Frage von außen geöffnet, bevor in der Seite geklickt wurde, lässt der Browser keinen Ton zu (NotAllowedError); der Ton kam dann erst Sekunden später. Der Trainer merkt sich den Ton jetzt und spielt ihn beim nächsten Klick oder Tastendruck sofort, solange dieselbe Frage offen ist. Unten links steht dann kurz „Ton wartet: einmal in die Seite klicken“.

Stand 199 · 19.10.2026

### Geändert
- Fehlersuche beim Formelton: Unten links erscheint kurz, was der Trainer beim Ton macht (gespielt, übersprungen und warum). Kommt der Ton-Kontext nicht in Gang, spielt der Trainer den Zweiklang stattdessen als Audio-Datei.

Stand 198 · 19.10.2026

### Behoben
- Der Formelton kam nicht, wenn man dieselbe Frage noch einmal gezielt öffnete (zum Beispiel VD737 über die Suche oder das Admin-Feld); nur beim Weiterklicken zu einer neuen Frage war er zu hören. Jetzt klingt er bei jedem gezielten Öffnen und nach dem Verlassen der Runde wieder.

### Geändert
- Im Kasten „Formelblatt“ unter Einstellungen stehen jetzt die aktuellen Zahlen (Klasse N: 123 von 571 Fragen, Aufstieg auf A: 328 von 716).

Stand 197 · 19.10.2026

### Behoben
- Der Hinweiston beim Formelblatt war am PC oft nicht zu hören. Der Trainer legt jetzt beim ersten Klick oder Tastendruck einen Ton-Kontext an und weckt ihn vor jedem Ton auf; der Ton ist außerdem etwas lauter. Kommt dieselbe Frage später noch einmal, klingt er wieder.

Stand 196 · 18.10.2026

### Hinzugefügt
- Die Android-App zählt jetzt anonym mit (Trainer geöffnet, Runde, Prüfung, je Frage richtig/falsch), wie die Online-Fassung – ohne Namen und Kennung. In den Einstellungen gibt es den Schalter „Statistik senden“ (An/Aus); „Do Not Track“ wird beachtet.

### Geändert
- Am Handy steht „Abmelden“ (bzw. „Anmelden“) auf der Startseite jetzt rechts neben dem Namen, nicht mehr in einer eigenen Zeile darunter.

Stand 195 · 18.10.2026

### Behoben
- Eine Frage aus Technik E oder A (zum Beispiel EF201) zeigte „Klasse N“. Das Schild nennt jetzt die richtige Klasse (EF201 gehört zu „N → E“), und ein Sprung auf so eine Frage (Link aus dem Admin-Dashboard, Forum) stellt die Klasse automatisch um.

### Geändert
- Nach „Abmelden und Lernstand hier entfernen“ fragt der Trainer gleich nach Name und PIN.
- „Abmelden“ bietet jetzt zwei Wege: „Abmelden und Lernstand hier entfernen“ (vorher wird mit dem Konto abgeglichen; klappt das nicht, bleibt alles) und „Nur abmelden – Lernstand bleibt hier“. Nach dem Anmelden mit Name und PIN ist der Stand wieder da.

Stand 192 · 18.10.2026

### Geändert
- Forum-Kachel: das Zeichen steht links neben dem Text, wie bei den beiden anderen Kacheln.
- Die Forum-Kachel zwischen den zwei Lernkacheln ist schmaler, die Fragenummer darunter entfällt.
- „Im Forum diskutieren“ steht bei zwei Lernkacheln (Videolehrgang und 50 Ohm) als schmale Kachel dazwischen, mit kürzerem Text; sonst weiter in einer eigenen Zeile darunter.

Stand 189 · 18.10.2026

### Geändert
- „Abmelden“ fragt jetzt im Fenster des Trainers (mit Maskottchen) statt mit dem Browser-Kasten nach.

### Behoben
- Am PC steht oben in der Kopfzeile (neben „Info“) ein Knopf „Anmelden“, nach der Anmeldung „Abmelden“.
- Am PC ragte der Knopf „Abmelden“ rechts aus dem Feld heraus. Die Knopfreihe bricht jetzt um, alles bleibt sichtbar.
- Auf der Startseite (Sachlich und Verspielt) steht ein Knopf „Anmelden“, nach der Anmeldung „Abmelden“ – ohne Umweg über „Mehr“.
- Am PC (klassische Ansicht) steht in der Knopfreihe „Anmelden“, nach der Anmeldung „Angemeldet: Name“ mit einem eigenen Knopf „Abmelden“.
- In den Stilen „Sachlich“ und „Verspielt“ fehlte der Knopf zum Anmelden und Abmelden (Lernstand mitnehmen). Er steht jetzt unter „Mehr“: „Anmelden“, und nach der Anmeldung „Abmelden“ mit dem Namen darunter.

Stand 183 · 18.10.2026

### Hinzugefügt
- Forum (nur Online-Fassung): Unter jeder Frage der Knopf „Im Forum diskutieren“, sobald der Sysop das Forum eingeschaltet hat. Er öffnet das Forum mit der Fragenummer – dort stehen die Themen zu genau dieser Frage. Nicht in der Prüfung.
- Wer im Trainer unter „Lernstand mitnehmen“ angemeldet ist, ist im Forum automatisch angemeldet (sso.html, nur für amateurfunk-trainer.com).
- Anpassen → Stil der Frage: Farbwahl für die Antworten. „Bunt“ wie bisher (vier Farben) oder eine Farbe für alle vier: Blau, Grün, Petrol, Orange, Grau oder Lila – ruhiger fürs Auge. Gilt im Stil „Bunt“, hell und dunkel.

Stand 182 · 18.10.2026

### Hinzugefügt
- Für das Admin-Dashboard (nur Online-Fassung, ohne Namen oder Kennung, „Do Not Track“ wird beachtet): je beantworteter Frage nur „richtig“ oder „falsch“ als Summe (gesammelt in Paketen), Nutzungsdauer (nur sichtbare Zeit), Handy oder PC.
- Ankündigung aus dem Admin-Dashboard erscheint oben im Trainer; mit ✕ ausblendbar.
- Sprung zu einer einzelnen Frage: trainer.amateurfunk-trainer.com/?ueben=NA208.

Stand 181 · 18.10.2026

### Hinzugefügt
- Zähler für das Admin-Dashboard (nur Online-Fassung): Trainer geöffnet, Lernrunde, 2-Minuten-Runde, Prüfung gestartet, Ergebnis einer vollständigen Prüfung (bestanden/Nachprüfung/nicht bestanden) und das eingestellte Prüfungsziel – als Tagessumme an amateurfunk-trainer.com. Keine Fragen, Antworten, Namen oder Kennungen; „Do Not Track“ wird beachtet.

Stand 180 · 18.10.2026

### Hinzugefügt
- Rechenhelfer: Unter jedem Rechenschritt der Erklärung, der sich nachrechnen lässt, stehen die Tasten für den Rechner (z. B. „4,7 k × 2,2 n =“), dazu „vorführen“: Der Rechner öffnet sich und tippt die Rechnung Taste für Taste ein, die gedrückte Taste leuchtet auf. Tasten erscheinen nur, wenn der Rechner damit genau das Ergebnis des Schritts bekommt (498 Schritte in 298 Fragen). Hinweis, wie man die Vorsätze auf einem normalen Taschenrechner tippt (EXP).
- 2-Minuten-Runde: Knopf „2 Min“ (in der App „2-Minuten-Runde“): 5 schnelle Fragen aus dem gewählten Teil, ohne Gelerntes, mit Fehler-Magnet; am Ende „Geschafft in 1:32 Minuten – 4 von 5 richtig“.
- Frust-Bremse: Nach drei falschen Antworten in Folge (nur in Übungsrunden) ein aufmunternder Hinweis, und als nächste Frage eine aus demselben Teil, die man schon richtig hatte.

Stand 179 · 18.10.2026

### Geändert
- Prüfungsraum-Geräusche als Haken: Im Startfenster der Prüfung „Geräusche wie im Prüfungsraum (Examination Time)“ ankreuzen – beim Klick auf „Prüfung starten“ öffnet sich „Examination Classroom“ von myNoise in einem neuen Tab (dort einmal Play drücken). Der Haken bleibt gespeichert.

Stand 178 · 18.10.2026

### Hinzugefügt
- Geräusche wie im Prüfungsraum: Im Startfenster der Prüfung öffnet der Knopf „Geräusche wie im Prüfungsraum (neuer Tab)“ die Seite „Examination Classroom“ von myNoise in einem neuen Tab (in der App im Browser). Dort Play drücken, zurück zum Trainer – die Geräusche laufen im Hintergrund weiter. Die im Trainer erzeugten Geräusche aus Stand 177 sind wieder entfernt (Dietmar nach drei Hörproben: „Examination Time im 2. Tab gefällt mir besser“).

Stand 176 · 18.10.2026

### Hinzugefügt
- Fehler-Magnet: In Übungsrunden kommen Fragen, die du oft falsch hast (Lernbedarf, Fehlerliste, öfter falsch als richtig), öfter dran – bis zu 4 von 10 Fragen, der Rest bleibt zufällig. Beim Start meldet sich der Magnet unten rechts („Fehler-Magnet: 8 von 25 Fragen aus deinen Schwachstellen“). Haken „Fehler-Magnet“ neben „Gelerntes erneut prüfen“; Prüfungsrunden, Prüfungssimulator und „Alle Fragen“ bleiben rein zufällig. Am Lernstand wird nichts gespeichert oder geändert.
- Schutzschirm: Liegt ein Prüfungsteil nach dem Lernstand unter 19 von 25 Punkten, warnt ein Kasten auf der Hauptansicht („Achtung, Vorschriften: etwa 16 von 25 Punkten – nötig sind 19“) mit Knopf „… üben (20 Fragen)“. Erscheint erst, wenn je Teil genug beantwortet ist; lässt sich bis zum nächsten Start wegklicken. Keine gesperrten Fächer.

Stand 175 · 18.10.2026

### Behoben
- Antwort unter der Maus: Die gewählte Farbe (Einstellungen → Anpassen) erscheint jetzt in allen Fragenstilen – Bunt, Petrol, Navy und Schlicht, hell und dunkel. Bisher wirkte sie nur bei Schlicht.

Stand 174 · 18.10.2026

### Geändert
- Merkliste meldet sich wie „Gelernt“: grün beim Merken („VA104 gemerkt – Merkliste: 1“), rot beim Herausnehmen.

Stand 173 · 18.10.2026

### Geändert
- Kurze Hinweise nur noch unten rechts: Beim Abhaken als gelernt kam bisher eine Meldung in der Mitte und eine rechts – jetzt eine, mit der Fragennummer (z. B. „VA104 als gelernt abgehakt – wird nicht mehr abgefragt“). Auch Merken, Notiz, Fehlerwertung und Gruppenraum melden sich unten rechts. Mehrere Hinweise stapeln sich übereinander; wenn einer ausblendet, rutschen die anderen nach unten nach.

Stand 172 · 18.10.2026

### Behoben
- Einstellungen → Chat: „Chat rechts andocken“ steht wieder sauber in einer Reihe mit „Sprachnachrichten automatisch abspielen“ (Kästchen links, Text daneben, Beschreibung eingerückt).

Stand 171 · 18.10.2026

### Behoben
- Eckig/Rund am PC gilt jetzt auch in der Frage: Bei Eckig sind Frage-Tafel, Antworten und Buchstaben-Kästchen eckig (vorher immer rund), bei Rund werden auch die Knöpfe in der Frage-Tafel, die Schilder, die Kacheln Lektion/50 Ohm, die Merkhilfe, die Zahlenkästchen links und die Knopfleiste unten rund.

Stand 170 · 18.10.2026

### Hinzugefügt
- Eckig oder Rund jetzt auch in der klassischen Ansicht am PC: Einstellungen → Anpassen → Form. Es ändern sich nur die Ecken von Knöpfen, Feldern und Karten – Farben, Aufteilung und Größe bleiben gleich. Die Wahl gilt für dieses Gerät (App-Ansicht und klassische Ansicht gemeinsam), Voreinstellung am PC bleibt Eckig.

Stand 169 · 18.10.2026

### Geändert
- Lernstand mitnehmen: Nach „Jetzt abgleichen“, nach dem Anlegen und nach dem Anmelden schließt sich das Fenster von selbst – kein ✕ mehr nötig. Unten erscheint kurz eine Meldung, z. B. „Abgeglichen – dein Lernstand ist auf dem Trainer.“ Klappt etwas nicht, bleibt das Fenster mit dem Hinweis offen; stehen zwei Lernstände zur Wahl, bleibt die Frage stehen.

Stand 168 · 18.10.2026

### Geändert
- Die Versionsnummer steht jetzt auch in der klassischen (sachlichen) Ansicht – oben direkt neben „Amateurfunk-Trainer“, wie in Verspielt (z. B. „Version 2.168“). Ein Klick darauf öffnet Info & Hilfe.

Stand 167 · 18.10.2026

### Behoben
- Formelblatt auf iPhone, iPad und Android-Handy: Der Browser zeigte das PDF im Fenster nicht oder nur die erste Seite, „Größer“ öffnete es in einem eigenen Tab ohne Rückweg zum Trainer. Jetzt erscheint das Blatt auf Handy und Tablet (und in schmalen Fenstern) als Bild – gleich auf dem richtigen Blatt, blättern mit den Pfeilen, „Größer“ vergrößert im Fenster, das ✕ bleibt immer sichtbar. Am PC mit Maus bleibt das PDF mit Stift und Textmarker. Esc schließt das Formelblatt.

Stand 166 · 18.10.2026

### Hinzugefügt
- Sprung von der Webseite: Die neuen Themenseiten auf amateurfunk-trainer.com (alle 169 Abschnitte des Fragenkatalogs) haben einen Knopf „Diese Fragen im Trainer üben“. Er öffnet den Trainer und startet sofort eine Lernrunde mit genau den Fragen dieses Abschnitts – auch wenn er zu einer anderen Klasse gehört; die gewählte Klasse bleibt dabei, wie sie ist.

Stand 165 · 17.10.2026

### Hinzugefügt
- Lernstand einlesen übernimmt jetzt alles aus der Datei: auch Übungszeit, QSL-Karten, CB-Einstieg und die Antwort-Statistik, aus der die Punkte (XP) für das Level entstehen. Bisher kam nur der Lernfortschritt mit – man blieb beim „Funk-Neuling“ stehen. Beim Sichern gehen Punkte, Tageszähler und eine bestandene Simulation mit. Beim Start werden die Punkte nie kleiner angezeigt, als die Antwort-Statistik hergibt.
- Maja spricht zuverlässig: Ihre Sätze (in Teilen gesprochen) wurden gleichzeitig berechnet – das schafft die Sprachausgabe im Browser nicht, ein Teil brach ab und Maja blieb stumm. Jetzt wird nacheinander gerechnet, jede Stimme bleibt geladen (Vorlesen und Maja stören sich nicht mehr), und ein Fehlversuch wird einmal wiederholt. Spricht Maja, bevor man irgendwo getippt hat (der Browser erlaubt dann noch keinen Ton), holt sie es beim ersten Tippen nach.
- Lernstand mitnehmen (Name + PIN) jetzt auch in der Online-Version: Der Trainer sucht beim Start den neuen Lernstand-Dienst bei Cloudflare und zeigt die Funktion erst, wenn er antwortet. Von der alten Adresse (pages.dev) geht der Abgleich an trainer.amateurfunk-trainer.com – so lässt sich ein Lernstand auch auf die neue Adresse mitnehmen. Im Datenschutz-Hinweis steht jetzt auch die tägliche Sicherung (30 Tage).
- Schneller am Handy: Die Erklärungen (2,7 MB) laden nebenher, der Trainer wartet beim Start nicht mehr auf sie.
- Öffnet sich die Erklärung am PC, wird zuerst die Erklär-Tafel kürzer (sie scrollt in sich) und erst dann die Frage etwas kleiner – die Knopfleiste deckt nichts mehr zu.
- Am Handy erscheinen „Beamer-Modus“ und „Chat rechts andocken“ nicht mehr in den Einstellungen – beides gibt es nur am PC.
- App-Ansicht am PC: Die Kopfzeile mit „Amateurfunk-Trainer“ steht jetzt bündig über dem Inhalt (in Verspielt und Sachlich, bei jeder Fensterbreite). Das OFF-AIR-Schild auf der Startseite ist weg.
- Lange Fragen am PC passen jetzt ohne Scrollen ins Fenster: Ist eine Frage höher als der Platz über der Knopfleiste, wird nur diese Frage stufenweise etwas kleiner gestellt. Die Knopfleiste liegt nicht mehr über dem Verlauf und „Verlauf ausblenden“.
- Einstellungen aufgeräumt: Unter „Allgemein“ steht nur noch, was ab „Profilbild“ kommt; alles zum Aussehen liegt unter „Anpassen“. Sachlich/Verspielt gibt es nur noch einmal – am PC „Stil am PC“, am Handy „Stil der App“ (dort ganz oben). „Vollbild am Handy“ erscheint am PC nicht mehr.
- Am PC, Stil Verspielt: Eine Runde sieht jetzt genauso aus wie in Sachlich – gleicher Abstand oben, gleiche Anzeigegröße, gleiche Breite. Vorher schrumpfte die Automatik dort auf 60–90 %, weil eine alte Höhe der Seitenspalte mitgemessen wurde.

### Behoben
- Bildantworten (z. B. Schaltbilder) stehen in allen Fragen-Stilen wieder zwei mal zwei nebeneinander statt untereinander.
- Am PC, Stil „Bunt“: Frage-Tafel und Antwort-Kacheln etwas niedriger (weniger Innenabstand, Schrift eine Spur kleiner), damit auch lange Fragen ohne Scrollen ins Fenster passen. Petrol, Navy und Schlicht ebenso.
- Einstellungen aufgeräumt: Unter Allgemein stehen nur noch Profilbild, Chat, Beamer-Modus, Nachschlagen und Folgendes. Alles zum Aussehen ist unter Anpassen – ganz oben „Stil am PC“ (Sachlich / Verspielt), dann „Stil der Frage“, Anzeigegröße, Vollbild am Handy, Farbstil bzw. Stil der App, Form, Farbe und Begleiter.
- Am PC: Alle vier Fragen-Stile haben dieselbe Schriftgröße, und die Startseite der klassischen Ansicht ist so breit wie eine Runde – nichts springt mehr beim Wechsel.
- Einstellungen → Allgemein: neuer Kasten „Stil der Frage“ mit vier Stilen zur Wahl – Bunt (farbige Tafel, bunte Antworten), Petrol (Strich links, Petrol-Buchstaben), Navy (dunkle Tafel, weiße Antworten) und Schlicht (klassisch). Gilt am PC und am Handy, in beiden Ansichten.
- Am PC sind Runden jetzt in beiden Stilen gleich breit (etwas schmaler als bisher in der klassischen Ansicht), unabhängig von der Anzeigegröße.
- ON AIR / OFF AIR ist von der Startseite verschwunden.
- Am PC (Ansicht wie die App): Die Startseite ist wieder kompakter – höchstens 1720 Pixel breit und mittig, in Verspielt wie in Sachlich. Die Knopfreihe oben (Gruppenraum, Unterricht, Statistik, Verlauf, Drucken) nutzt die ganze Breite.
- Handy (Stil Sachlich): neue ruhige Frageansicht „Petrol“ – Frage auf weißer Karte mit petrolfarbenem Strich links, Buchstaben A–D in Petrol-Kästchen, Antworten hellgrau.
- Handy (Stil Verspielt): Die Frage steht jetzt wie am PC auf einer farbigen Tafel, die Antworten als bunte Kacheln mit farbigen Buchstaben A–D.
- Einstellungen: „Stil am PC“ (Sachlich / Verspielt) steht nur noch unter Allgemein, nicht mehr doppelt auch unter Anpassen.
- Cloudflare-Fassung: Der Trainer läuft jetzt auch ohne eigenen Rechner bei Cloudflare (amateurfunk-trainer-app.pages.dev) – mit Piper-Stimmen direkt im Browser. Im Trainer selbst dafür nur ein Schalter: „Lernstand mitnehmen“ bleibt dort aus, bis der Lernstand-Dienst in der Cloud läuft.

### Behoben
- Am PC im eckigen Stil lag unter der Knopfleiste einer laufenden Runde eine zweite Linie knapp über dem Kartenrand. Die Leiste hat unten keine eigene Linie mehr.
- Gruppenraum für Besucher der Online-Version: klarer Hinweis „Gemeinsames Lernen ist in der Online-Version ausgeschaltet – es funktioniert nur mit dem heruntergeladenen Trainer auf dem eigenen Rechner“; Server-Adresse und Einladungslink des Gastgebers werden Besuchern nicht mehr angezeigt.
- Lernstand mitnehmen: Nach dem Anmelden mit Name und PIN bekommt der Platz diesen Namen, wenn er noch keinen hat – er steht dann unter Einstellungen → Benutzer und in der Auswahl.
- Besucher über die Internet-Adresse sehen unter Einstellungen → Benutzer nur noch ihren eigenen Platz („Dein Name“) statt zehn Plätzen; mehrere Plätze für Ortsverband oder Volkshochschule gibt es im heruntergeladenen Trainer.
- Gruppenraum für Besucher über den Server: Statt des grauen, gesperrten Knopfes „Raum erstellen“ steht dort jetzt ein grüner Knopf „Trainer kostenlos herunterladen“ (zur Download-Seite auf amateurfunk-trainer.com) mit kurzer Info: Über den Server geht das nicht, der Gruppenraum ist für Kursleiter und Übende untereinander gedacht. Einem Raum beitreten geht weiterhin per Einladungslink.
- Willkommensfenster: Statt des Hakens „Ich nehme am Kurs teil“ gibt es jetzt einen grünen Knopf „Am Kurs teilnehmen“ – Name eintragen, Knopf drücken, dabei. Ohne Namen erinnert das Fenster daran.
- Willkommensfenster und Kursanmeldung: Der Satz „Der Kursleiter bestätigt dich einmal“ heißt jetzt „Du bist sofort dabei“ (die Aufnahme ist seit Stand 152 automatisch). Der Download-Hinweis zeigt auf amateurfunk-trainer.com/download und ist anklickbar.
- Kurs: Wer beitreten möchte, wird jetzt automatisch aufgenommen – kein Warten mehr auf den Kursleiter; im Chat steht „Der Trainer hat deinen Kurs automatisch bestätigt“. Gibt es im Kurs schon jemanden mit genau diesem Namen, kommt das neue Gerät zu ihm (z. B. Handy und PC derselben Person). Entfernen und Geräte abmelden geht weiter in der Kursübersicht.
- Server-Modus per Merkdatei: Liegt im Trainer-Ordner die Datei `_SERVER-MODUS.txt`, verhält sich der Trainer immer wie mit START-SERVER.bat – kein Feierabend, wenn kein Browser offen ist, Tür von Anfang an offen, nur 127.0.0.1 –, auch wenn er über START.bat oder das Desktop-Symbol gestartet wurde. Behebt, dass der Server-Laptop nach dem Schließen des Browsers offline ging.
- Am PC: „Ansicht am PC“ heißt jetzt „Stil am PC“ und zeigt wie in der App zwei Karten mit Bild – „Sachlich“ (die klassische Ansicht, schlicht) und „Verspielt“ (wie die App, mit Maja). Ein Klick auf das Bild schaltet um. Der Kasten steht jetzt ganz oben unter Einstellungen → Allgemein und weiterhin unter Anpassen.
- Vorschau „Sachlich“ (Stil der App und Startfenster): zeigt jetzt die neuen Pastellfarben – blaue Runde-Karte, grünes Tagesziel, farbige Symbole in der Liste.
- Lernstand mitnehmen: Klappt das Anlegen oder Anmelden nicht, sagt das Fenster jetzt genauer warum (z. B. „Der Server kennt ‚Lernstand mitnehmen‘ noch nicht – Trainer neu starten“, „zu groß“, „keine Verbindung“) statt nur „Das hat nicht geklappt“.
- Lernstand mitnehmen: aufklappbarer Hinweis „Datenschutz – was wird gespeichert?“ im Begrüßungs- und im Anmeldefenster (ohne Anmeldung nichts auf dem Server; mit Name und PIN: Name, Lernstand, PIN nur als Fingerabdruck; keine E-Mail, keine Weitergabe; Löschen jederzeit, automatisch nach 12 Monaten).
- Lernstand mitnehmen: Wer den Trainer über amateurfunk-trainer.com aufruft, wird jetzt gleich begrüßt und gefragt – „Name und PIN anlegen“, „Ich habe schon Name und PIN“ oder „Ohne Anmeldung lernen“ (gilt für diesen Besuch; mit „Nicht mehr fragen“ dauerhaft). Wer angemeldet ist, wird nicht mehr gefragt. Das Fenster ist jetzt farbig: Kopf in Türkis-Blau-Violett mit Maja, orangefarbener Hauptknopf, Hinweise „Handy · PC & Tablet · ohne E-Mail“.
- Lernstand mitnehmen (über amateurfunk-trainer.com): Wer möchte, legt Name (Spitzname oder Rufzeichen) und eine 4- bis 6-stellige PIN an. Der Lernstand des Platzes liegt dann zusätzlich auf dem Trainer und lässt sich auf jedem anderen Gerät mit Name und PIN abholen; danach gleicht er sich im Hintergrund ab. Ohne E-Mail, ohne Passwort, freiwillig – ohne Anmeldung bleibt alles wie bisher. Die PIN wird nur als Fingerabdruck gespeichert; nach 5 falschen PINs ist der Name eine Weile gesperrt. Unbenutzte Lernstände löscht der Trainer nach 12 Monaten, „Lernstand auf dem Trainer löschen“ geht jederzeit. Zu finden unter Lernstand (Kachel bzw. Knopf „Mitnehmen“) und in den Einstellungen unter Update.
- Am Rechner: „Sachlich“ unter Stil der App wechselt jetzt in die klassische Desktop-Ansicht (dort mit größerer Schrift) statt in die mobile Ansicht. „Wie die App“ am Rechner ist immer Verspielt. Am Handy bleibt Sachlich die ruhige App-Ansicht.
- Stil-Hinweis: Maja fragt jetzt „Passt es dir – oder ist es dir zu bunt?“ statt „Psst – ist dir das zu bunt?“ (Anzeige und Stimme).
- N → E und E → A: In den Auswahlfeldern für den Prüfungsteil (oben, Gruppenraum, Merkblatt, Neue Runde) stehen Vorschriften und Betrieb nicht mehr – dort gibt es nur Technik, und das Feld heißt entsprechend „Technik“.
- Erkennung der Ansicht: Am Rechner öffnet der Trainer die klassische Desktop-Ansicht (einmalig auch dort, wo früher im Startfenster die App-Ansicht gewählt wurde; das Startfenster fragt am Rechner nicht mehr), am Handy – Android und iPhone – die mobile Ansicht wie in der App. Umschalten am PC weiter unter Einstellungen → Anpassen → Ansicht am PC.
- Handy-Browser (z. B. über amateurfunk-trainer.com oder den Link des Gruppenraums): Der Trainer zeigt sich jetzt von selbst wie die installierte App – Startseite, Kacheln, Leiste unten. Wer ausdrücklich „Klassisch“ gewählt hat (Einstellungen → Anpassen), behält das.
- PC, Ansicht „wie die App“, Stil Sachlich: Die Startseite stand in einer einzigen Spalte über die ganze Bildschirmbreite. Jetzt drei Spalten wie bei Verspielt – Runde und Tagesziel | Üben | Fortschritt und Werkzeuge (bei mittelbreiten Fenstern zwei Spalten).
- App: Bei Fragen mit Merkhilfe stand neben dem Zahnrad ein zweiter Dreistrich-Knopf (der Merkhilfe-Knopf vom PC). In der App gibt es jetzt nur noch den einen für die Leisten; die Merkhilfe klappt man dort direkt an ihrer Leiste auf.
- App, Stil **Sachlich**: mehr Farbe (Entwurf 2 „Pastell-Karten“) – zarte Farbflächen für Runde, Tagesziel und Werkzeug-Kacheln, bunte Zeichen in der Übungsliste, blauer Start-Knopf; in den Einstellungen farbig hinterlegte Kästen und blau gefüllte Auswahl. Im Design Dunkel bleibt alles wie bisher.
- App: Die Knöpfe „ISS vorbeifliegen lassen“, „Maja winken lassen“, „OSCAR-Satellit fliegen lassen“ und „Hör mal“ sind gleich lang über die ganze Breite.
- Funk-ABC „Morsen“: neuer Knopf **„CQ DX rufen“** – Maja morst „CQ DX CQ DX CQ DX DK8NG PSE K“, mit richtigen Wortabständen; die Zeichen leuchten mit.
- „Dein Fortschritt“ bei N → E und E → A: Die Karte war in der Mitte leer. Jetzt steht der eine Prüfungsteil (Technik) mit Zähler und Balken über die ganze Breite da, darunter „In diesem Ziel wird nur Technik geprüft – alle Fragen gehören dazu.“
- Funk-ABC „Neujahr“: ergänzt – oft hört man sich erst nach Jahren mal wieder.
- Die QTH-Erklärung beginnt mit „Hallo, ich bin Maja!“ (bei Funki als Begleiter: „Hallo, ich bin Funki!“) – im Funk-ABC und beim ersten Darüberfahren mit der Maus.
- PC-Browser: Dreimal mit der Maus in ein freies Feld klicken beantwortet die Frage jetzt **sofort richtig** – ein gezeichneter Mauszeiger steht dabei auf der richtigen Antwort und „klickt“ (der echte Zeiger ist ausgeblendet, bis die Maus sich bewegt). Gilt nur für diese Frage. Am Handy zeigt der Dreifach-Tipp weiter still die Lösung.
- Merkhilfen am PC: Bei Fragen mit Merkhilfe (URI, PUI, Farbcode, Bandpläne, Frequenztabelle, Rufzeichen) steht rechts neben dem Zahnrad ein **Dreistrich-Knopf** – er klappt die Merkhilfe auf und zu und rollt sie ins Bild.
- Funk-ABC: Maja erklärt **OM** (Old Man, dazu der Very Old Man) – und auch beim Very Old Man bleibt die Frau immer eine YL.
- Funk-ABC: Maja erklärt **YL / XYL** (liebevoll Young Lady – schon viele Jahre verheiratet, mit Merksatz) und **Neujahr** (ungeschriebenes Gesetz: gute Wünsche bis Ende März). Die beiden Tipps dazu sind angepasst.
- Maja erklärt jetzt auch den **Ausbilder** (Funk-ABC „Trainee“): Er hat Klasse A oder E, unter seiner Aufsicht darfst du schon funken – mit seinem Rufzeichen und /T bzw. /Trainee (z. B. DL1PZ/Trainee). Dazu eine neue Quizfrage.
- PC-Browser: Der geheime Dreifach-Tipp der App geht jetzt auch mit der Maus – dreimal schnell in ein freies Feld klicken zeigt die Lösung (still, ohne Hinweis; bei der nächsten Frage wieder aus). Behoben dabei, auch in der App: Die so eingeschaltete Lösung ging bei der nächsten Frage nicht wieder aus.
- Maus über Maja – nach jedem Start in dieser Reihenfolge: zuerst erklärt Maja QTH (mit Ebelsbach und Gruß), beim nächsten Mal fliegt die ISS vorbei, dann der OSCAR-Satellit, dann schlägt Maja Purzelbäume – danach zeigt sie ihre Kunststücke im Wechsel.
- Der QTH-Tipp endet jetzt mit: „Ich wünsche euch viel Spaß beim Lernen und viel Erfolg bei der Prüfung!“ Maja spricht Tipps bis 220 Zeichen ganz aus.
- Maus über Maja: jedes Mal eine andere von neun Animationen (Winken, Salto, Zwinkern, Herzklopfen, Raketenstart mit Dampfwölkchen, Staunen, Schweben mit Gruß, Nachdenken, Trampolin) – nie zweimal dieselbe hintereinander, Maja zeigt dazu kurz das passende Bild.
- Zwei neue Tipps von Maja: **YL** (junge Dame, z. B. die Freundin) und **XYL** (Ehefrau) – und dass Funkamateure sich noch bis Ende März ein gutes neues Jahr wünschen, weil man sich nicht ständig hört. YL und XYL spricht sie buchstabiert.
- Fährt die Maus über Maja (oder Funki), freut sie sich: ein kleiner Hüpfer mit Hin-und-her-Wiegen, die Brust-LED blitzt auf, und steht sie gerade, winkt sie.
- Tippt man Maja nach dem Start zum ersten Mal an, kommt immer zuerst der QTH-Tipp mit Ebelsbach; danach geht es mit den übrigen Tipps weiter.
- Maja erklärt QTH jetzt mit Ebelsbach: „Mein QTH ist Ebelsbach in JN59IX, B37“ heißt: Ich funke aus Ebelsbach in Unterfranken. Den Locator sagt sie Zeichen für Zeichen (J N 5 9 I X), B37 als „Bravo 37“ – im Tipp, im Funk-ABC und im Quiz.
- PC-Browser: **Neues Fragenfenster.** Bei „Verspielt“ steht die Frage groß auf einer Tafel in der Farbe des Designs, die vier Antworten als bunte Kacheln untereinander (A blau, B orange, C grün, D lila). Bei „Sachlich“ wird nur die Schrift größer. Richtig/Falsch behalten ihre Farben.
- PC-Browser: Die Anzeige verkleinert sich beim Weiterklicken in einer Runde nicht mehr (Anzeigegröße „Automatisch“). Eine lange Frage rollt stattdessen; ein früher gemerkter kleinerer Wert wird beim Start vergessen.
- **Maja hat eine neue Stimme:** eine Mädchenstimme mit Funk-Klang und Quindar-Ton (Probe 4) – etwas höher und flotter, klar ohne Schwanken. Am PC spricht sie mit der Frauenstimme Kerstin, in der App mit der Stimme des Handys.
- Android-App: Maja spricht jetzt auch gleich nach dem Start. Die Stimme des Handys wird beim Öffnen still im Hintergrund geweckt, und tippt man Maja an, wartet sie bis zu 40 Sekunden auf die Stimme statt nach 16 Sekunden aufzugeben.
- Merkhilfen öffnen sich nach der Antwort nicht mehr von selbst. War eine offen, klappt sie zu, sobald die Frage beantwortet ist – aufklappen geht jederzeit von Hand.
- Ist Maja die Begleiterin, spricht sie auch von sich als Maja: Aus „Funki meldet sich zum Dienst!“ wird „Maja meldet sich zum Dienst!“ – in allen Sprechblasen, in den Werkzeug-Blättern und in der Stimme.
- Das Fenster „Nur noch 22 offene Fragen in diesem Teil …“ kommt nicht mehr – die Runde startet direkt mit den offenen Fragen, oben steht ja „Frage 1 von 22“.
- Android-App: Der Hinweis „Stimme wird vorbereitet …“ erscheint nicht mehr – die Stimme wird still im Hintergrund vorbereitet.
- **Weitere Merkhilfen aus der Formelsammlung, eingefärbt:** IARU-Bandplan 2 m (BC205, BC207, BC209–BC211, BC213–BC218) und 70 cm (BC206, BC208, BC212, BC219–BC222) mit farbigen Bereichen (CW/MGM, SSB, Baken, All mode, Digital, FM, Relais, Satellit) und hervorgehobenen Anruffrequenzen – ins Deutsche übersetzt; die Frequenztabelle der AFuV Anlage 1 mit Status und Leistung je Klasse (A orange, E blau, N grün, Bänder der Klasse N grün hinterlegt) bei VD706, VD709–VD737, VD743; der Rufzeichenplan mit farbiger Klasse bei BD101, BD102, BD104–BD108.
- **Farbcode als Merkhilfe:** Bei den Farbring-Fragen (NC102–NC110, EC113) steht unter den Antworten aufklappbar die Farbcode-Tabelle – jede Farbe als farbiges Feld, mit Wert, Multiplikator und Toleranz, dazu ein Beispiel-Widerstand (gelb, violett, braun, gold = 470 Ω ±5 %).
- **Merkhilfen auch für die Klassen E und A:** URI-Dreieck bei Vorwiderstand, Innenwiderstand und Strom im Spannungsteiler (EB513, EC515, EC521, EC522, AB205–AB208, AD106, AD107, AF425, AF426), PUI-Dreieck bei Leistung und Wirkungsgrad (AB213, AB214, AB502, AD319, AD320, AD430) und **beide Dreiecke** dort, wo die Leistung an einem Widerstand gesucht ist (EB509–EB512, EC516, AB301, AC523, AD108, AF427).
- **PUI-Dreieck für die Leistung:** Bei den Leistungsfragen NB601 bis NB606 steht dieselbe aufklappbare Merkhilfe als PUI-Dreieck – P = U · I, U = P / I, I = P / U.
- **URI-Dreieck als Merkhilfe:** Bei den Fragen zum Ohmschen Gesetz (NB501 bis NB505, AD106) steht unter den Antworten eine aufklappbare Merkhilfe „URI-Dreieck“ – R = U / I, I = U / R, U = R · I, das Gesuchte farbig markiert. Sie ist zugeklappt (sonst wäre sie schon die Lösung) und klappt nach der Antwort von selbst auf. Zum Abmalen auf den Schmierzettel. Nur beim Üben, nicht in Prüfung und Simulator.
- **Lernbedarf ohne gelernte Fragen:** Wer eine Frage als gelernt abhakt (von Hand oder nach drei richtigen Antworten), hat sie jetzt auch nicht mehr im Lernbedarf – vorher blieb sie dort, bis sie in der Lernbedarf-Runde dreimal am Stück richtig war. Die Zahl auf der Kachel sinkt entsprechend. Wird die Frage später wieder falsch beantwortet, kommt sie wie bisher zurück.
- Die Kachel „Prüfungstag“ heißt jetzt **„Prüfung simulieren“** – darunter „wie am echten Prüfungstag“.
- Prüfungssimulator: Überschrift und die Kacheln (3 Teile, 25 Fragen, 135 Min, 19/25, Grauzone) sind raus – das steht schon in „So läuft’s“. Das Fenster beginnt direkt mit „Womit möchtest du starten?“.
- Cockpit-Stil des Prüfungssimulators: Bei den hellen Designs (Hell, Grün, Blau, Orange, Grau) bleibt das Fenster jetzt **hell** im jeweiligen Farbton – dunkel wird es nur beim Design Dunkel.
- **Prüfungssimulator im Cockpit-Stil:** Das Auswahlfenster sieht jetzt aus wie ein Funkgerät-Display – leuchtende Zahlen, der gewählte Teil leuchtet, der Startknopf glüht. Die Farben richten sich nach dem eingestellten Design (Hell, Dunkel, Grün, Blau, Orange, Grau), die Ecken nach Rund oder Eckig.
- Prüfungssimulator: Unten fällt „Schließen“ weg (oben ist das X), dafür geht „Prüfung starten“ über die ganze Breite.
- Prüfungssimulator: Der Haken „Bereits gelernte Fragen nicht mehr fragen“ ist raus – in der Simulation wird jede Frage gestellt, sie zählt ja für die letzte Stufe. (Im Gruppenraum bleibt er.) Die Kachel „Grauzone“ geht auf dem Handy über die ganze Breite, kein Loch mehr daneben.
- Prüfungssimulator bestanden: jetzt mit **Fanfare und Konfetti** wie bei den anderen Runden, die Ansage kommt nach der Fanfare.
- Prüfungssimulator: Das **Konfetti** ist jetzt auch hier zu sehen – es flog bisher hinter dem Fenster. Die Ergebnis-Kacheln haben kein Loch mehr: Passen nur zwei nebeneinander, geht „Technik“ über die ganze Breite; auf breiten Bildschirmen stehen alle drei in einer Reihe.
- **Prüfungssimulator zählt jetzt mit:** Der Simulator mit Vorschriften, Betrieb und Technik nacheinander wurde beim Zähler „10 Prüfungssimulationen“ nicht mitgezählt. Jetzt gibt es nach jedem Teil den Zettel für diesen Teil und ganz am Ende den Gesamtzettel – mit allen Teilen, bei Bestehen mit Konfetti, angekreuzter Klasse und dem Zähler.
- **Letzte Stufe mit Zähler:** Die höchste Stufe (Amateurfunk-Klasse N, E oder A) gibt es jetzt für **10 bestandene Prüfungssimulationen** (Prüfungstag mit allen Teilen des Prüfungsziels). Ein Zähler „3 von 10 Prüfungssimulationen bestanden“ steht bei „Deine Stufen“, an der Level-Karte, auf dem Prüfungszettel und auf dem Zettel nach jeder bestandenen Simulation. Nicht bestandene Simulationen setzen ihn nicht zurück. (Ersetzt die Regel „Schnitt der letzten 10 Prüfungen“.)
- Der Zettel kommt jetzt auch bei **nicht bestanden** (ohne Konfetti): „Nicht bestanden – gebraucht werden 19 von 25“. Sind in der Simulation nur einzelne Teile geschafft, sind nur diese angekreuzt, dazu der Hinweis: In der echten Prüfung werden bestandene Teile bei der Wiederholung angerechnet – laut Bundesnetzagentur innerhalb von 24 Monaten (mit Datum), danach muss alles neu geprüft werden.
- **Der Zettel kommt mit dem Konfetti:** Wer bestanden hat – Prüfungssimulation, 25er-Prüfungsrunde eines Teils oder eine Übungsrunde ab 25 Fragen –, bekommt nach dem Konfetti den Zettel mit der Auswertung groß nach vorn geschwungen. Antippen daneben oder „Schließen“ macht ihn zu; bei Prüfungen bleibt er zusätzlich unter dem Ergebnis stehen.
- **Zettel nach jeder Prüfung:** Unter dem Ergebnis der Prüfungssimulation und der 25er-Prüfungsrunde eines Teils steht jetzt ein Zettel „Information nach der Prüfungssimulation“ – mit Name, Datum und den Kästchen Vorschriften, Betrieb, Technik. Angekreuzt wird, was bestanden ist (wie im Kurs: wer nur Technik schafft, hat nur Technik angekreuzt). Sind alle Teile bestanden, ist auch die Klasse angekreuzt – Herzlichen Glückwunsch!
- **Dein Prüfungszettel:** Unter „Deine Stufen“ (und nach dem Erreichen der letzten Stufe) gibt es einen Zettel im Stil „Information nach bestandener Prüfung“ – mit Name, Datum, den Kästchen N / E / A (angekreuzt, sobald die Klasse prüfungsreif geübt ist), dem Schnitt der letzten 10 Prüfungen und den nächsten Schritten: Prüfung anmelden, Bescheid und Zeugnis, Rufzeichen beantragen. Klar gekennzeichnet als Übungsstand, keine Prüfungsbescheinigung.
- Die Stufen enden jetzt mit der Prüfung: Die höchste Stufe heißt je nach Prüfungsziel **Amateurfunk-Klasse N**, **E** (Direkteinstieg E und Aufstockung N → E) oder **A** (Aufstockung E → A) und gibt es nicht für XP, sondern für die **Prüfungsreife**: 10 Prüfungen (Prüfungstag oder 25er-Prüfungsrunde eines Teils) mit im Schnitt **höchstens 5 Fehlern** je 25 Fragen. Der Stand („4 von 10 Prüfungen · 3 bestanden · Schnitt 4,2 Fehler“) steht an der Level-Karte und unter „Deine Stufen“; einmal erreicht, bleibt die Stufe. Sie gilt je Platz und Prüfungsziel – wer nach N auf E umstellt, arbeitet sich bis zur Klasse E wieder hoch. Davor zwei neue Stufen: **Hochfrequenz-Meister** (ab 9.200 XP) und **Hochfrequenz-Techniker** (ab 11.000 XP) – insgesamt 17 Stufen statt 15. Die „Funk-Legende“ entfällt.
- „Gelernte ausblenden“ hält sich jetzt auch bei der 25er-Runde eines Prüfungsteils: Sind dort nur noch z. B. 14 Fragen offen, kommen genau diese 14 (als Übungsrunde, ohne 19/25-Wertung) mit kurzem Hinweis – vorher wurde mit gelernten (hellgrünen) Fragen auf 25 aufgefüllt.
- Die Haken bei Vorschriften, Betrieb und Technik („Dein Fortschritt“) gelten jetzt überall: Auch „Lernbedarf“ und „Auffrischen“ nehmen nur noch Fragen aus den gewählten Teilen, die Zahlen auf den Kacheln zählen nur diese, und auf der Startseite steht „nur Technik“ statt „alle Teile“. Neue Runde, Fehler üben und Blättern hielten sich schon daran.
- Maja ist jetzt die Standard-Begleiterin im Stil Verspielt (wer Funki lieber mag: Einstellungen → Anpassen → Begleiter). Android-App: Maja ist das neue App-Symbol und winkt im Startbild beim Öffnen der App (kommt mit der nächsten App-Fassung).
- Maja spricht jetzt auch in den Werkzeug-Blättern (Verlauf, Videos, Hilfe & Kurse, Rufzeichen, Lernstand …): ihre Sprechblase am Rand wird mit ihrer Funkstimme vorgelesen, statt nur zu piepen. Tippt man sie an, sagt sie einen neuen Satz. Braucht die Stimme des Handys beim ersten Mal länger („Stimme wird vorbereitet …“), wartet der Trainer jetzt bis zu 16 Sekunden statt 6 – vorher gab Maja dann auf und blieb still.
- Blättern zeigt nur noch die Fragen, die du noch nicht abgehakt hast (die weißen) – nacheinander, ab dem Lesezeichen, danach die davor. Die gelernten (grünen) muss man nicht mehr überspringen, und sie tauchen im Verlauf nicht mehr auf. Unter „Andere Auswahl“ gibt es weiter den ganzen Katalog und die gelernten Fragen.
- Quiz „Wer ist Maja vom DOK B05?“: Die falsche Antwort „Eine Astronautin auf der ISS“ heißt jetzt „Eine Radiomoderatorin“ – die Astronautin im Trainer heißt ja inzwischen selbst Maja.
- PC, Ansicht „Wie die App“: Das Fenster „Mehr“ hat oben rechts ein X zum Schließen. Die Runde selbst (Fragen, Verlauf, Knöpfe unten) sieht am PC jetzt aus wie in der klassischen Ansicht; nach der Runde geht es zurück zur App-Startseite. Match ist für den PC umgebaut: X rechts oben, Texte für Maus statt Wischen, Pfeiltasten ← Falsch und → Richtig, Enter weiter, Esc schließt. Das Match-Fenster sieht am PC aus wie die übrigen Fenster (Kopfzeile mit Titel und X, weiße Fläche, Themen in drei Spalten). Die Knöpfe „Kopieren“ im Gruppenraum sind am PC kleine, ordentliche Knöpfe in der Zeile; der Info-Knopf unten in der Runde zeigt wieder die Quellenangabe.
- PC, Ansicht „Wie die App“: Das Gruppenraum-Fenster sieht wieder aus wie in der klassischen Ansicht (vorher war die Spalte mit dem Einladungs-Link zerquetscht). Internet-Link über Cloudflare und eigene Adresse lassen sich wieder erzeugen bzw. eintragen. Ebenso sind dort wieder da: die Reiter Update und Wartung in den Einstellungen und die Auswahl der Piper-Stimmen.
- Maja lebt: Beim Sprechen bewegt sich ihr Mund, ein Lichtschimmer gleitet ab und zu über das Visier, die blaue LED an der Brust blinkt, aus dem Kopfhörer steigen Funkwellen. Sie schwebt mit Dampfwölkchen aus dem Rucksack ins Bild, macht bei Erfolg (Tagesziel, neue Stufe, richtige Quizantwort, Rundenende) eine Rolle in der Schwerelosigkeit und schüttelt beim Staunen den Kopf.
- Ecken einheitlich: Form „rund“ macht alle Fenster rundum rund, „eckig“ alle eckig (vorher oben rund, unten eckig). Maja schaut in den Blättern (Verlauf, Videos, Hilfe …) groß seitlich aus dem Fenster heraus statt klein darüber. Match und „Neue Runde“ öffnen am PC als Fenster in der Mitte. Bei „ISS, Astronaut & Satellit“ heißt die erste Stufe jetzt „Viel“ statt „Oft“ – wie bei Funki.
- Gäste über den Link des Gruppenraums werden beim ersten Besuch gefragt, wie sie lernen möchten – Sachlich oder Verspielt, mit Haken an der Wahl und „So lernen“ (am PC zusätzlich Klassisch). Am Handy verhält sich die App-Ansicht dann wie die App (Fenster als ganze Seite, keine Verkleinerung); Server und Hörbuch sehen Gäste nicht.
- PC, Ansicht „Wie die App“, in der Runde: Die Frage steht wie in der klassischen Ansicht mittig in fester Breite statt über den ganzen Bildschirm gezogen. Die zwei breiten Leisten unten („Hilfen anzeigen“, „Verlauf ausblenden“) entfallen; den Verlauf blendet wieder der Reiter links neben der Frage ein und aus – vorher ließ er sich nach dem Ausblenden nicht mehr zurückholen. Die Hilfen stehen weiter oben in der Frage.
- Maja ist animiert: Beim Winken bewegt sich ihre Hand hin und her, und sie blinzelt; mit Kopfhörer blinzelt sie ab und zu. Am PC (Ansicht wie die App) öffnet „Mehr“ jetzt als Fenster in der Mitte (zweispaltig), der Gruppenchat sitzt unten am Rand, der Knopf zum Andocken entfällt dort. Vorlesen: „DOK B05“ wird als „Ortsverband Bravo Null Fünf“, „DOK C12“ als „Ortsverband Tschar-lie Eins Zwo“ gesprochen.
- PC, Ansicht „Wie die App“: Alles Anklickbare reagiert jetzt auf die Maus – Kacheln und Karten heben sich leicht an und bekommen einen farbigen Rand, Listenzeilen (z. B. Hilfe & Kurse, Mehr) rutschen ein Stück zur Seite und leuchten auf, Knöpfe oben und unten hellen sich auf. Am Handy ändert sich nichts. Fenster (Einstellungen, Gruppenraum, Klasse wählen, Unterricht, Statistik, Server) sind in der App-Ansicht am PC wieder mittige Fenster mit abgedunkeltem Hintergrund statt ganzer Seiten; die Blätter (Verlauf, Videos, Hilfe & Kurse, Rufzeichen, Lernstand) erscheinen als Fenster in der Mitte, „Mehr“ klappt oben rechts unter dem Knopf auf, und der Gruppenchat öffnet sich als Fenster unten rechts.
- PC: Beim ersten Start fragt der Trainer einmal, wie er aussehen soll – Klassisch, wie die App Sachlich oder wie die App Verspielt (mit kleinen Vorschaubildern). „Erst mal so lassen“ behält die klassische Ansicht; ändern lässt es sich jederzeit unter Einstellungen → Anpassen → Ansicht am PC.
- Stil-Wahl („Psst – ist dir das zu bunt?“ und Einstellungen → Stil der App): Die gewählte Karte trägt jetzt überall einen Haken, hell wie dunkel. Die Knöpfe in der Sprechblase von Funki und Maja nutzen die ganze Breite. Am PC sind die Handy-Vorschauen bei „Stil der App“ nicht mehr riesig.
- PC, Ansicht „Wie die App“: „Automatisch“ bei der Anzeigegröße passt sich jetzt dem Fenster an (bei Full HD mit Windows-Skalierung etwa 75 %) statt immer 100 %. Der Begleiter ist am PC deutlich größer. Maja winkt jetzt auch seitlich herein (mit Bild statt der alten kleinen Zeichnung, Blase „Maja“), und im Funk-ABC „Funker im All“ ist sie ebenfalls zu sehen; die Probe in den Einstellungen heißt „Maja winken lassen“.
- PC: Neue Ansicht „Wie die App“ – unter Einstellungen → Anpassen → „Ansicht am PC“ umschaltbar (zurück über denselben Schalter oder Mehr → Klassische Ansicht). Die Startseite füllt den ganzen Bildschirm: links die Runde mit dem Begleiter, in der Mitte Tagesziel und Übungskacheln, rechts Level, Fortschritt und Prüfungstermin. Darüber und darunter je eine Knopfreihe „Alles auf einen Klick“ mit Gruppenraum, Unterricht, Statistik, Verlauf, Drucken, Hörbuch, Videos, Diplome, Rufzeichen, Hilfe & Kurse, Sichern und Server. OFF AIR steht rechts bei Klasse und XP, die Version oben neben dem Namen, Beenden oben rechts. Farben wie in der App: Hell, Dunkel, Grün, Blau, Orange, Grau. Videos, Hilfe & Kurse und Rufzeichen stehen als Kacheln bei den Übungen (jede Kachel mit kurzer Beschreibung), der Server-Knopf neben OFF AIR, Diplome und Lernstand unter Mehr. Vorlesen mit Hervorheben läuft wie am PC gewohnt.
- Astronaut: zwei neue Hauptbilder von Dietmar (mit Kopfhörer und winkend). In Ruhe wechselt er nur noch zwischen diesen beiden und schwebt langsam – kein Hüpfen, Tanzen oder Rollen mehr. Die übrigen Posen kommen nur noch bei besonderen Momenten. Die Astronautin heißt jetzt Maja – so steht es in der Sprechblase, beim Vorstellen („Hier spricht Maja, deine Astronautin!“) und unter Einstellungen → Anpassen → Begleiter.
- Android-App: Funki richtet sich nach Tages- und Jahreszeit – morgens hat er die ISS beim Kaffeekochen beobachtet, nachmittags machen die Astronauten ein Nickerchen, abends zieht die ISS als heller Punkt vorbei; dazu Sprüche für Winter, Frühling, Sommer und Herbst. Unter Einstellungen → Anpassen → „Begleiter“ lässt sich Funki gegen einen Astronauten tauschen (Bilder von Dietmar mit Meta AI erstellt, mit deutscher Flagge am Arm): Er winkt zur Begrüßung, zeigt beim Tipp nach oben, hebt beim Tagesziel den Daumen und breitet beim Danke die Arme aus; in der Sprechblase heißt er „Astro“.
- Gruppenraum: Räume überstehen jetzt einen Neustart des Servers (bis drei Stunden) – Code und Link gelten weiter, alle Antworten bleiben, der Kursleiter ist nach dem Öffnen von selbst wieder in seinem Raum, und war der Server vorher ON AIR, ist er es danach wieder. Im Prüfungsraum meldet der Chat jetzt jeden abgegebenen Bogen einzeln („hat Betrieb abgegeben: 21/25 …“). Nach einem Update wartet der automatische Neustart, solange noch jemand im Raum mitten in der Runde ist.
- Android-App: Die Kachel „Auffrischen“ bleibt jetzt immer stehen („alles frisch“, wenn nichts fällig ist) – vorher sprangen die Kacheln.
- Android-App, Gruppenraum: Der Gastgeber hat oben neben dem Chat einen Knopf mit Tafel-Zeichen – er öffnet jederzeit, auch mitten in der Runde, die Übersicht: wer im Raum ist, richtig und falsch, wie weit, wer fertig ist. Die grüne Zahl zeigt, wie viele schon fertig sind.
- Android-App, Funki grüßt passend zur Tageszeit: morgens „Guten Morgen, ich wünsche dir einen guten Tag“, mittags „Mahlzeit! Was gab es Gutes bei dir zu essen?“ – mit dem Namen des Benutzers. Wer ihm die Antenne gerade biegt, bekommt jetzt wie beim Knie ölen ein „Das ist echter Ham Spirit!“.
- Android-App, Funk-ABC: „Die Jüngsten“ – Kirian, DOK C12 (9), gilt als Deutschlands jüngster Funkamateur, Maja, DOK B05 (14) als jüngste Funkamateurin (ihre Lizenz hat sie mit zehn bekommen). Funki schaut einmal mit dem Jungen herein und einmal mit dem Mädchen („Bist du der Nächste?“ / „Bist du die Nächste?“); in der Erklärung nennt er beide und fragt „Bist du der Nächste? Oder die Nächste?“, dazu die Knöpfe „Ich bin der Nächste!“ und „Ich bin die Nächste!“ mit Mutmacher („Weiter so, wir hören uns!“). Ohne Vereins- und Nachnamen. Dazu „Funker in Deutschland“: rund 61 000 Funkamateure mit gültiger Lizenz, über 50 000 Klasse A, gut 9 000 Klasse E, gut 1 000 Klasse N, über 33 000 im DARC (Zahlen gerundet; Quelle: Rufzeichen-Statistik, Stand 2026). Beide mit Bild und gesprochen; drei neue Quizfragen (Kirian, Maja, Anzahl der Funkamateure)
- Android-App, Astronaut: jetzt mit 21 Posen (alle von Dietmar mit Meta AI erstellt) – er salutiert morgens und gähnt nachts beim Gruß, morst beim Morsen, denkt beim Quiz nach und freut oder wundert sich über die Antwort, liest im Funk-ABC im Buch (bei ISS und OSCAR mit Kopfhörer, bei QSL mit Karte, bei der Richtantenne mit Antenne), fliegt beim Stufenaufstieg mit der Rakete, gibt nach der Runde High Five – und auf der Startseite wechselt er alle halbe Minute in eine ruhige Pose (Funkgerät, Kopfhörer, Antenne, Station, Buch, Zwinkern).
- Android-App: Spricht der Astronaut als Begleiter, klingt er immer wie über Funk – Quindar-Ton davor (250 ms, 2525 Hz), Roger-Beep danach (250 ms, 2475 Hz), kurzes Rauschen zum Schluss und ein leichter Doppler-Effekt, als zöge er gerade vorbei.
- Funk-ABC „Die Jüngsten“: statt des Wohnorts stehen jetzt die Ortsverbände – Kirian DOK C12, Maja DOK B05.
- Gruppenraum, Verbindung kurz weg: Bisher löschte der Server einen Teilnehmer samt aller Antworten, sobald die Verbindung abriss (Bildschirm aus, WLAN wackelt) – danach hieß es „läuft noch“ für immer, und nach einem Neuladen ging es von vorn los. Jetzt erkennt der Server ihn wieder (auch nach dem Neuladen, drei Stunden lang) und gibt ihm seine Antworten zurück; die Runde geht bei der ersten offenen Frage weiter.
- Gruppenraum am Handy im Browser: Oben links über der Frage steht jetzt „Frage 3 von 25“ – vorher fehlte der Zähler dort ganz.
- Gruppenraum: Wer später fertig wird als der Gastgeber, sieht sein Ergebnis (bestanden, Grauzone, nicht bestanden) jetzt sofort auf dem eigenen Gerät – auch wenn der Raum inzwischen beendet ist. „Raum beenden“ und „Neue Runde für alle“ fragen nach, solange noch jemand mitten in der Prüfung ist. Die Gesamt-Auswertung lässt sich durch Herunterziehen (oder „hier tippen“) aktualisieren und zeigt, von wann der Stand ist.
- Android-App, Vorlesen gleich nach dem Start: Meldet sich das bevorzugte Sprachmodul (z. B. Acapela) nicht, nimmt die App schon nach 10 Sekunden die Stimme von Google statt erst nach zwei langen Anläufen. Statt sofort des Fehlerfensters steht unten kurz „Stimme wird vorbereitet …“, und vorgelesen wird, sobald sie bereit ist.

## [1.298.0] - 2026-09-25

### Hinzugefügt
- Android-App: Dreimal schnell auf eine leere Stelle der Frage tippen zeigt die Lösung – wie die Taste F9 am PC, aber still: kein Hinweis unten, und bei der nächsten Frage ist es wieder aus (nochmal dreimal tippen blendet sie auch so aus). Im Prüfungssimulator und im Gruppenraum gesperrt. Antworten und Knöpfe lösen es nicht aus
- Android-App: Farben wie am PC – unter Einstellungen → Anpassen → „Farbe“ (oben; Hell/Dunkel ist dafür von Allgemein dorthin umgezogen) gibt es jetzt neben Hell und Dunkel auch Grün, Blau und Orange (wie die Stile in der Windows-Fassung), für Sachlich und Verspielt – der Fragenkasten in der Runde ist dann in der Farbe getönt, die Antworten bleiben weiß; auch die Leisten unten (Zurück/Weiter, Hilfen, Navigation) nehmen die Farbe an. Hell bleibt das bisherige Grau. „Wie Handy“ bleibt
- Android-App, Blättern gemischt: Im Blättern-Fenster gibt es den Schalter „Gemischt“ – dann kommen die Fragen quer durch alle Themen statt zehnmal hintereinander dasselbe. Die Mischung bleibt fest, damit das Lesezeichen trägt; gemischt und der Reihe nach haben je ein eigenes Lesezeichen, „Von vorn“ mischt neu. Auch „Nur Gelernte“, „Rest abarbeiten“ und „Noch nie geübt“ kommen dann gemischt. Am PC bleibt Blättern der Reihe nach
- Android-App, Verlauf: Eine Runde lange drücken wählt sie zum Löschen aus (kurzes Rütteln) – unten steht dann „1 löschen“, weitere lassen sich dazutippen; „Abbrechen“ lässt alles stehen. Der Weg über „Einträge löschen …“ bleibt
- Android-App, neue Kachel „Match“ unter „Üben“ (jetzt sechs statt fünf – kein Loch mehr im Raster; ist eine Kachel ausgeblendet, nimmt die letzte die ganze Breite): Wischen wie bei Tinder. Jede Karte zeigt oben die Frage (mit Bild, wenn es eins gibt) und unten EINE Antwort – nach rechts wischen heißt „die Antwort ist richtig“, nach links „falsch“ (oder die Knöpfe darunter). Statt vier Antworten gibt es nur zwei Möglichkeiten. Am Anfang erklärt ein Bild das Wischen, dann wählt man ein Thema: Alles gemischt, Prüfungsfragen (bei Klasse N alle 571), Q-Gruppen & Abkürzungen, Morsezeichen, Landeskenner (51, abgeglichen mit BD302 bis BD318), Stecker (mit den Katalogbildern) und Einheiten & Formeln. Bei N → E, E → A und N → A gibt es nur Technik: die Prüfungsfragen des Katalogs (dort nur Technik) und Einheiten & Formeln. Wer danebenliegt, sieht die richtige Antwort; 20 Karten je Runde, am Ende Ergebnis, Bestleistung je Thema und die verpassten Karten. Danebengegangene Prüfungsfragen kommen unter „Fehler üben“ und lassen sich gleich als normale Runde nachüben; der Lernfortschritt (gelernt) bleibt unberührt.
- Android-App, Stil Verspielt: Funk-Logbuch. Wer die ISS oder den OSCAR-Satelliten im Vorbeiflug über der Startseite antippt, hat ein QSO – mit kurzem „R“ in Morse und Eintrag ins Logbuch (Mehr → Funk-Logbuch): Datum, Uhrzeit in UTC, Rufzeichen (RS0ISS, NA1SS, DP0ISS bzw. AO-7), Frequenz, Betriebsart und Rapport, wie in einem echten Stationstagebuch. Auch der winkende Astronaut lässt sich anfunken (DP0ISS aus dem Columbus-Modul). Dazu zählt das Logbuch, wie oft ISS, Satellit und Astronaut vorbeigekommen sind. Die ersten Male erklärt ein kleiner Hinweis, dass man sie antippen kann. In einer Runde fliegen sie weiter durch, ohne etwas anzufassen.
- Stand-Nummer: Jede Lieferung zählt eine Nummer hoch, auch wenn die Versionsnummer gleich bleibt – angezeigt als 2.0NN. Die App hat damit eine eigene Versionsnummer: „Version 2.037 · 04.10.2026“ ganz unten auf der Startseite (antippen öffnet Info & Hilfe → Daten & Stand) und unter Mehr → Info & Hilfe. Am PC steht sie als „Stand 2.037“ im Info-Fenster, am Info-Knopf und in Einstellungen → Update (dort auch der Stand bei GitHub: gleich / neuerer Stand). Das Update-Fenster sagt „Version 2.038 vom … ist da — du hast gerade Version 2.037“. Im CHANGELOG steht die Nummer als Zeile „Stand N · Datum“ unter der obersten Version; von dort liest der Updater den Stand bei GitHub.
- Android-App: Unter Mehr gibt es „Nach Update suchen“ – sieht bei GitHub nach und sagt, ob eine neuere Fassung bereitliegt (dann das bekannte Update-Fenster), ob alles aktuell ist, oder woran es hängt (kein Netz, GitHub bremst). Bisher kam das Fenster nur beim Start und nur einmal je Sitzung; der Reiter Update ist in der App ausgeblendet.
- Gruppenraum am Handy im Browser: Wer über den Einladungslink mitmacht, hat jetzt dieselben Hilfen wie in der App – unter den Antworten die Leiste „Hilfen anzeigen“ (Rechner, Erklärung mit Vorlesen, Formelblatt, wo es eine Stelle gibt) und neben dem Zahnrad den Dreistrich-Knopf, der die Leiste ein- und ausschaltet; 50 Ohm, Lösungsweg und Video bleiben im Raum gesperrt (wie in der App). Ausserhalb eines Raums und am PC, Tablet und in der App ändert sich nichts
- Blättern: Liegt ein Lesezeichen mitten im Katalog, fragt der Trainer beim Öffnen zuerst „Beim letzten Stand weitermachen?“ – Ja, weitermachen (bei der gemerkten Frage), Nein, von vorn oder Andere Auswahl (ganzer Katalog, nur Gelernte, Rest abarbeiten, noch nie geübt); ohne Lesezeichen geht gleich die Auswahl auf
- Gruppenraum am Handy im Browser (Teilnehmer, die über den Einladungslink kommen): Der Chat hat jetzt einen runden Knopf unten rechts, der den Chat als ganze Seite öffnet – mit Zahl ungelesener Nachrichten am Knopf und der Zurück-Taste des Handys zum Schließen; der Chat liegt nie von selbst über der Frage. Vorher war er auf dem schmalen Bildschirm ganz ausgeblendet. Am Rechner und in der Android-App bleibt alles wie bisher
- Gruppenraum: Wer über den Link im Handy-Browser mitmacht und dessen Gastgeber keine Piper-Stimme hat (zum Beispiel die Android-App als Gastgeber), bekommt „Vorlesen“ jetzt von der Sprachausgabe des eigenen Geräts – Frage und Antworten, mit den ausgeschriebenen Abkürzungen („QRM“ → „Störungen“); der Server wird nur einmal gefragt, danach liest das Gerät direkt
- Android-App, Stil Verspielt: Funki spricht mehr – „Funki spricht“ hat jetzt vier Stufen (Viel, Normal, Wenig, Aus) und „Funki, dein Helfer“ ebenso. Normal ist gesprächiger als bisher: Funki sagt, was in der Blase steht (Hereinlugen, Tipps, Rundgang, Antworten beim Plaudern, Tagesziel im Gruß); Wenig entspricht genau dem bisherigen Verhalten, Aus ist ganz still. Je Stufe ändern sich auch die Pausen, wie oft er auftaucht, Kunststücke, „Hilf mir“-Bitten und das Lob für richtige Antworten am Stück (bei Viel schon ab drei). Alte Einstellungen „An“ und „Aus“ gelten weiter (An = Normal). Mehr freche Sprüche, auch mit Funk-Wortwitz
- Android-App, Funki erklärt das Funk-ABC: CQ, DX, QRM, QRN, QTH, QSL, QRP, Richtantenne, Amateurfunk-TV (ATV), SSTV, Morsen, ISS, deutsche Funker im All, die Funk-Satelliten OSCAR und OSCAR 7, die Jüngsten, Funker in Deutschland und Ham Spirit – je Begriff eine Blase mit kleinem, bewegtem Bild (Funkwellen, Antennenkeule, Fernsehbild, das sich Zeile für Zeile aufbaut, Raumstation, Astronaut …) und gesprochen. Zu erreichen über „Erklär mir was“ (Tipp, Hilfe-Menü, Antippen), als Wort des Tages im Tagesgruß (jeden zweiten Tag statt eines Tipps) und beim Hereinlugen („Weißt du, was QRM ist?“). Gelesene Begriffe bekommen einen Haken; wer alle kennt, ist Ehren-Funker. „Hör mal: CQ“ und „Und 73“ morsen zum Anhören, die Zeichen leuchten dabei der Reihe nach auf
- Android-App, Funk-ABC-Quiz: drei Antworten, eine stimmt – richtig gibt Lob mit Funk-Wortwitz („QSL – verstanden und bestätigt!“), falsch eine freche Ausrede („Das war wohl QRM in deinem Kopf!“) mit der richtigen Antwort und einer kurzen Erklärung; zehn richtige machen zum Funk-ABC-Meister. Auch bei drei Fehlern in einer Runde bekommt Funki (bei Viel und Normal) eine freche Ausrede dazu
- Android-App: Die ISS fliegt mit Ton durch den Bildschirm – schräg über die Startseite, groß in der Mitte und klein am Rand, dazu Rauschen, das beim Vorbeiflug nach unten rutscht, tiefes Brummen, Funk-Piepen und ein Bliep; der Klang wandert von Ohr zu Ohr. Nur im Stil Verspielt, nur auf der Startseite, nie in einer Runde, nie beim Vorlesen, nie bei „Animationen entfernen“. Einstellungen → Allgemein → „ISS & Astronaut“: Oft, Normal, Selten, Aus; der Ton einzeln; Knopf „ISS vorbeifliegen lassen“
- Android-App: Ein Astronaut winkt seitlich herein und macht Mut für die Prüfung („Weiter so – wir hören uns!“) – mit kleiner Blase und süßer Funk-Stimme (hoch wie bei Funki, dazu ein Quindar-Ton davor, der Roger-Beep danach und Funkrauschen mit leisem Knistern darunter; Funkis eigene Stimme bleibt unverändert). Er kommt nach manchen ISS-Überflügen, auf Wunsch über „Astronaut winkt“ beim Funk-ABC „ISS“ und „Funker im All“ und zur Probe in den Einstellungen („Astronaut winken lassen“)
- Android-App: Funki bittet um Hilfe für sein rostiges Knie – er taucht mit rostigem Quietschen auf, darunter der Knopf „Knie ölen“; danach bedankt er sich: „Das ist echter Ham Spirit!“ (gesprochen „Hämm“). Kommt öfter als die anderen Bitten
- Android-App: Der OSCAR-Satellit fliegt mit Ton durch den Bildschirm – in einem flachen Bogen über den oberen Teil der Startseite, dabei ruft er dreimal „CQ“ in Morsezeichen (−·−· −−·−). Die Lampe am Satelliten blinkt im Takt der Zeichen, der Ton rutscht beim Vorbeiflug nach unten (Doppler-Effekt) und wandert von Ohr zu Ohr. Etwa jeder dritte Überflug ist der Satellit statt der ISS; danach lugt Funki herein und sagt etwas dazu (bei „Funki spricht“ auf Wenig nicht). Gleiche Regeln und derselbe Regler wie die ISS: Einstellungen → Allgemein → „ISS, Astronaut & Satellit“ (Oft, Normal, Selten, Aus; Ton An/Aus), dazu der Probierknopf „OSCAR-Satellit fliegen lassen“. Nur im Stil Verspielt, nur auf der Startseite, nie in einer Runde, nie beim Vorlesen, nie bei „Animationen entfernen“
- Android-App, Funk-ABC: Zwei neue Themen mit Bild und Stimme – „OSCAR“ (Orbiting Satellite Carrying Amateur Radio; OSCAR 1 startete am 12.12.1961, 4,5 kg, Morse „HI HI“ im 2-m-Band, nach rund sieben Wochen verglüht; der Doppler-Effekt) und „OSCAR 7“ (1974, Bauteile von AMSAT-DL, 1981 Batterie defekt, 2002 wieder da, noch in Betrieb; OSCAR 10 und 13, 13 von AMSAT-Deutschland gebaut). Beide mit Knopf „Satellit fliegen lassen“. Vier neue Quizfragen (Bedeutung von OSCAR, was OSCAR 1 funkte, Besonderes an OSCAR 7, wie ein Satellit beim Vorbeiflug klingt). Die Erklärung „Die Jüngsten“ ist etwas kürzer, damit sie auch auf kleinen Handys auf den Schirm passt
- Android-App, Funk-ABC: Deutsche Funkamateure im All – Dr. Ulf Merbold (DB1KM, Spacelab 1983, später Mir), Thomas Reiter (DF4TR, Mir und ISS 2006) und Matthias Maurer (KI5KFH, ISS 2021/22); Rufzeichen nachgeprüft (DARC, Wikipedia). Merbold flog nicht zur ISS, steht darum unter „Funker im All“
- PC, Stil „Klar“: Prüfungsübersicht, Lernfortschritt und Verlauf (ebenso Fragenkasten und Knopfleiste in der Runde und die Fußzeile) sind jetzt so breit wie die Kopfleiste darüber – der Innenrand von 26 Punkten links und rechts entfällt. Das Fenster bleibt gleich groß; der Inhalt hat dadurch mehr Platz
- PC: Die Kopfleiste ist ein Stück kleiner – Titel 21 statt 24 Punkte, Knöpfe und Felder der Leiste 12,2 statt 12,8 Punkte Schrift bei 34 statt 40 Punkten Höhe –, damit sie nicht größer wirkt als der Inhalt darunter. Die Karte bleibt 1440 Punkte breit, das Fenster wird nicht größer, die Seite eher niedriger. Der Versuch davor (Inhalt per Zoom um 10 % größer, Karte auf 1720 Punkte verbreitert) ist zurückgenommen: er machte das Fenster zu groß und ließ den Verlauf aus dem Rahmen laufen
- PC: Alle Farbstile sind jetzt gleich hoch – die Startseite samt Fußzeile und die Fragenansicht brauchen in Hell, Grün, Blau, Orange, Grau, Luftig, Klar, Papier und Graphit denselben Platz. Bisher passte die Fußzeile bei „Klar“ schon bei 85 % Anzeigegröße ins Fenster, bei den anderen erst bei 80 %. Dafür sind Innenrand, Abstände zwischen Titelzeile, Knopfleiste, Inhalt und Fußzeile sowie die Seitenränder angeglichen; in den neuen Stilen haben Frage und Antworten dieselbe Schriftgröße und denselben Abstand wie in Hell
- PC, Stile „Luftig“, „Klar“, „Papier“, „Graphit“: Prüfungssimulator, Gruppenraum und Unterricht haben dieselbe Farbe wie Auffrischen, Blättern, Statistik und Drucken (vorher eigene Tönung); Start, Fehler und Lernbedarf bleiben
- PC: Der Stil „Graphit (dunkel)“ heißt jetzt nur „Graphit“
- PC, Stile „Luftig“, „Klar“, „Papier“: Die Zeilen unten auf der Startseite (Prüfungstermin, Rufzeichen prüfen, Lernen aktiv für, Videolehrgang, Hilfe & Unterlagen, Hörbuch) tragen jetzt die Farben des gewählten Stils statt des alten Hellblaus; in „Papier“ auch Beschriftungen, Knöpfe, Felder, Besucherzähler, die graue Fläche um Frage und Antworten, die Seitenleiste mit Zahlenpunkten und der Kopf des Prüfungssimulators
- PC, Stile „Luftig“ und „Klar“: Die Knopfleiste unten (Abbrechen, Zurück, Weiter …) endet jetzt mit Verlauf-Spalte und Fragenkasten und ragt rechts und links nicht mehr über
- PC: Der alte Dunkel-Modus entfällt, „Graphit (dunkel)“ ersetzt ihn; ein gespeicherter Dunkel-Modus wird beim Start zu Graphit. Die Android-App behält Hell und Dunkel
- PC, Graphit: Der Rundgang-Kasten in der Info ist lesbar (die Schrift war hell auf hellem Grund), das Rufzeichenfeld bei den Diplomen ist dunkel, und der Schleier hinter den Fenstern ist neutral statt bläulich
- PC, Stil „Klar“: Die Knopfleiste unten trägt denselben dunkelblauen Rand wie der Kasten und steht nicht mehr über dessen Rand hinaus
- PC: Vier neue Farbstile unter Einstellungen → Allgemein → Farbstil – „Luftig & hell“ (runde Karten, viel Luft, kräftiges Blau), „Klar & kontrastreich“ (dunkelblaue Kopfleiste, eckig, kräftige Linien), „Papier & warm“ (cremefarben, Serifen, Bernstein) und „Graphit (dunkel)“ (der Dunkel-Modus in neutralem Grau). Der bisherige Stil bleibt Vorgabe; der Umschalter in der Kopfzeile kennt die neuen Stile ebenfalls. In der Android-App gelten weiter Sachlich und Verspielt
- Android-App: Bei jeder neuen Frage steht die Seite ganz oben (Weiter, Zurück, Sprung im Verlauf) – vorher blieb der Rollstand der alten Frage liegen; beim Antworten auf derselben Frage bleibt die Stelle
- Android-App: Der Abschluss einer Runde („Runde beendet“, auch mit ausgelassenen Fragen) passt auf den Schirm – Knöpfe untereinander, Text bricht um, die Liste der Ausgelassenen bleibt in der Breite
- Android-App, Dunkel-Modus: Bei Bildantworten stehen die Buchstaben A–D in Blau statt Schwarz; die Zeichnungen sind weißer (Kontrast 2,6 statt 1,8 nach der Umkehr), Grund und Kante der Bilder bleiben wie gehabt
- Android-App: Blättern-Fenster ist rollbar – Kopf und Fuß stehen fest, die Kacheln in der Mitte rollen; die letzte Zeile war unter dem Rand verschwunden. Die Knöpfe im Fuß sind im Dunkel-Modus lesbar
- Android-App: Blättern-Fenster im Dunkel-Modus mit kräftigeren Farben – Titel, Zahl, Balken und Rand jeder Kachel in hellen Tönen statt der Tagesfarben
- Android-App: Mitlesen beim Vorlesen – das gerade gesprochene Wort bekommt in Frage und Antworten eine andere Schriftfarbe (nur die Farbe, kein Rahmen); Einstellungen → Vorlesen → „Mitlesen“ mit An/Aus und sechs Farben (Vorgabe: An, Gelb), gilt auch für die Erklärung
- Android-App: Knopf ☰ rechts neben dem Zahnrad der Frage blendet die beiden Leisten unten („Hilfen anzeigen“, „Verlauf einblenden“) ein und aus; dazu Einstellungen → Allgemein → „Leisten unter der Frage“ (An/Aus). Vorgabe: An. Die Wahl bleibt gespeichert
- Android-App: „Von selbst weiterblättern“ hält nur noch an, wenn ein Knopf oder eine Leiste angetippt wird – Rollen, Tippen auf Text und das Vorlesen stören den Zähler nicht mehr
- Android-App: Haken „Nur die Frage vorlesen“ (Einstellungen → Vorlesen → Fragen und Antworten) – Vorlese-Knopf und automatisches Vorlesen sprechen die Antworten nicht mit; ersetzt dort den Maus-Haken
- Android-App: Das Dock unten weicht auch beim langsamen Rollen (Weg seit dem letzten Richtungswechsel statt Sprung je Ereignis); empfindlich: 5 Punkte abwärts, zurück nach 14 Punkten aufwärts oder ganz oben
- Android-App: Beim Abhaken als gelernt nur noch die grüne Meldung, die blaue entfällt
- Android-App: Die Hilfen zur Frage (Formelblatt, Rechner, Erklärung, 50 Ohm, Lösungsweg, Video) stecken hinter einer Leiste „Hilfen anzeigen“; aufgeklappt stehen sie in zwei gleich breiten Spalten mit einheitlichem Rahmen. Beide Leisten („Hilfen anzeigen“, „Verlauf einblenden“) sitzen schmal in einem festen Dock direkt über Zurück/Weiter, verschwinden beim Herunterrollen und kommen beim Hochrollen oder ganz oben wieder
- Android-App: „Von selbst weiterblättern“ läuft auch, wenn vorgelesen wird – nach der Antwort zählt der Knopf sofort herunter; als Netz blättert die App nach Ablauf plus drei Sekunden selbst weiter. Jede Berührung danach hält es weiterhin an
- Android-App: Im Stil Sachlich kein Maus-Klick-Ton mehr (am PC bleibt er)
- Android-App: Auch die gerade vorgelesene Antwort trägt im Dunkel-Modus die Farbe aus Einstellungen → Anpassen (statt des festen Blaus); „Kein Rand" gilt auch dort
- Android-App: Im Dunkel-Modus trägt die angetippte Antwort (Simulator) die Farbe aus Einstellungen → Anpassen (z. B. Gelb, schwarze Schrift) statt des festen Türkis; „Kein Rand" gilt auch dort
- Android-App: Reiter „Anpassen" ohne „Maus"-Wortlaut („Antwort hervorheben", „Vorschau — Antwort antippen"); Antippen eines Vorschaufeldes zeigt die Farbe
- Server-Knopf in der Kopfzeile: Online-Zugang ein/aus (rot/grün), nach Start aus, beim Schließen eine Minute Vorwarnung für Besucher
- Ländersperre: Zugriff nur aus Deutschland, Österreich und der Schweiz, Zutritt anfragen mit Freigabe durch den Gastgeber
- Gruppenraum: Prüfungssimulator mit drei Bögen à 25 Fragen/45 Minuten, Auswertung je Bogen, Fehler in Fehlerliste und Lernbedarf
- Chat und Gruppenraum: Sprachnachrichten, Mikrofon mit automatischer Suche eines funktionierenden Eingangs und Fehlerhinweisen
- Chat auch ohne Gruppenraum für Besucher am geteilten Link, Ankunftsmeldung mit Namen
- Gruppenraum: Fehler mitnehmen – Fehler der Runde als lesbare Textdatei, Lernstand einlesen übernimmt sie (auch `.txt`)
- Geteilter Link: Willkommensfenster mit freiwilligem Rufzeichen/Namen, Abschiedsseite mit Download-Hinweis beim Beenden
- Besucherfenster: Tabelle mit Standort und Name, aktive Besucher, Zähler zurücksetzen, Signalton, Neustart ankündigen mit Countdown
- Vorschaukachel für geteilte Links (Facebook, WhatsApp), mit Raumcode als Einladung in den Gruppenraum
- Hauptansicht: Hilfe & Unterlagen mit DARC-Ausbildungspaten, Kursen vor Ort, Unterlagen und Folien, bei Klasse N Buch-Link
- 50ohm.de-Kacheln Kapitel und Lösungsweg in allen Klassen, Index wöchentlich aktualisiert
- Prüfungssimulator: Übung zur mündlichen Nachprüfung (Klasse N, Betrieb/Vorschriften) mit Vorlesen, Tastatur und Selbsturteil, im Gruppenraum prüft der Kursleiter
- Chat: Reaktionen mit Emojis wie bei WhatsApp (Daumen hoch/runter, lustig, traurig, grünes Herz, Kleeblatt, erstaunt, Lächeln) und Löschen eigener Nachrichten, der Gastgeber kann jede löschen
- Chat: dritter Haken, wenn bei mehreren Empfängern alle die Nachricht gelesen haben
- Unterricht im Gruppenraum: Wahl „Jeder im eigenen Tempo“ (Vorgabe) oder „Im Gleichschritt“ – im eigenen Tempo blättert jeder selbst, sieht sofort, ob es stimmt, der Kursleiter sieht „x von y fertig“ und kann die Lektion jederzeit beenden
- Chat: Bilder senden (Knopf neben dem Mikrofon, Einfügen mit Strg+V oder Hineinziehen), der Browser verkleinert sie vorher; Großansicht per Klick
- Chat: Prüfungsfrage teilen – Sprechblase an der Frage schickt Nummer, Text, Zeichnung und Antworten ohne Lösung in den Chat, mit „Im Trainer öffnen“
- Chat ohne Raum: Leiste „N auf dem Server“ zeigt, wer gerade da ist (Namen, Kursleiter, du)
- Rundgang für neue Teilnehmer: einmal unter der eigenen Begrüßung angeboten, nur im eigenen Browser sichtbar; Schritt für Schritt durch die wichtigsten Knöpfe; Text in rundgang.md anpassbar; jederzeit über Info oder „Rundgang“ im Chat
- Android-App: wird bei GitHub automatisch gebaut und hängt am Release neben Windows, Linux und macOS (`Amateurfunk-Trainer-<Version>-android.apk`, ab Android 8), dazu bei jedem Hochladen eine „Android-App (Vorabversion)“ zum Ausprobieren – zum Lernen am Handy und als Server im WLAN; Vorlesen mit der Stimme des Handys, am Handy nicht nutzbare Knöpfe ausgeblendet, Einstellungen und Info mit Reitern oben; Internet-Link für den Gruppenraum als Versuch (Server-Knopf erscheint, wenn die App ihn mitbringt); berichtigte Dateien von GitHub wie am PC, danach startet die App auf Knopfdruck selbst neu; im Dark Mode der App erscheinen die Zeichnungen kräftiger weiß; neuer Aufbau wie eine Android-App: oben eine schmale Leiste mit Suche, Benutzer und Gruppenchat, unten Lernen · Prüfung · Gruppe · Fortschritt · Mehr, Zurück/Weiter im Daumenbereich, die Prüfungsuhr oben, der Gruppenchat als ganze Seite, Form eckig oder rund (Einstellungen → Allgemein), die Zurück-Taste schließt zuerst offene Fenster; Fenster füllen in der App den ganzen Bildschirm (kleine Rückfragen bleiben Dialoge), die untere Leiste weicht beim Scrollen nach unten aus und kommt beim Hochscrollen zurück, lange Fragen rollen unter den festen Knöpfen Zurück/Weiter durch statt die Anzeige zu verkleinern, im Menü „Mehr“ heißt der Eintrag „Facebook“; ein Update meldet sich in der App wie bei jeder App: „Neues Update verfügbar“ mit „Installieren“ oder „Verwerfen“, danach startet die App von selbst neu
- Android-App: zwei Stile zur Wahl – „Sachlich“ (klar und ruhig, große Schrift) und „Verspielt“ (Punkte, Serie, ON AIR und Funki); beim ersten Start fragt die App „Bist du lieber sachlich – oder doch lieber verspielt?“ und zeigt beide als kleine Handy-Bildschirme mit dem eigenen Namen; umstellbar unter Einstellungen → Allgemein oder Mehr → Darstellung, dazu Hell, Dunkel oder Wie Handy und ein Tagesziel (5, 10, 20, 25 oder 50 Fragen); neuer Startbildschirm mit großer Karte „Runde starten“, Blatt „Neue Runde“ (Prüfungsteile, Anzahl, Gelerntes auslassen) statt Auswahllisten, Ring fürs Tagesziel, Serie der Übungstage und Punkte (10 je richtige, 2 je falsche Antwort) mit Stufe als S-Wert am Benutzerbild; Anzeigegröße und Nachteilsausgleich gelten in beiden Stilen
- Android-App, Stil Verspielt: Funki springt aus der Karte und hüpft über den Bildschirm – er stellt sich mit Salto und hüpfendem Namen vor, zeigt beim ersten Mal auf einem kurzen Rundgang mit Leuchtring die wichtigsten Knöpfe („Psst – hier!“), sagt einmal am Tag Hallo mit einem Tipp, tanzt beim geschafften Tagesziel und kommt jederzeit auf Antippen
- Android-App, Funki als Begleiter: fröhlich und frech taucht er immer wieder am Bildschirmrand auf, ohne zu stören – mit Sprüchen, Mutmachern („Du bist gut, mach weiter so – du schaffst das!“), Plaudern je nach Tageszeit (Mittagessen, wie war dein Tag, „So spät noch wach?! Du bist aber fleißig“, um 4 Uhr ab ins Bett), einem Wort zur letzten Runde („richtig gut – du verbesserst dich“) und Lob für fünf richtige am Stück; in Fenstern und bei einer kniffligen Frage fragt er „Alles in Ordnung? Brauchst du Hilfe?“ und erklärt oder bietet Vorlesen an; nie in der Prüfung, nie im Gruppenraum; abschaltbar unter Einstellungen → Allgemein → „Funki, dein Helfer“ (dann kommt er nur auf Antippen); „Animationen reduzieren“ des Handys wird beachtet
- Android-App, Funki spricht: kurz, mit eigener heller Roboterstimme wie aus dem Funkgerät (Stimme des Handys, höher und eine Spur flotter, leichter Roboterklang mit zweiter Stimme, vorher kurz Rauschen, am Ende ein Piep) und kleinen Roboter-Tönen statt Wörtern (Bliep-Blup, Piep piep, schnelles Rechnen, Rutsch beim „Uppps!“, Kichern, Schluckauf) – „Hallo! Ich bin Funki, dein Trainer. Soll ich dich mal durch die App führen?“, der Gruß am Tag mit dem eigenen Namen, „Brauchst du Hilfe?“, Lob, der Jubel beim Tagesziel und wenn man ihn antippt; sein Mund bewegt sich dabei; von selbst höchstens alle vier Minuten ein Satz; nie in der Prüfung, im Gruppenraum oder beim Vorlesen; eigener Schalter „Funki spricht“ mit „Hör mal“ unter Einstellungen → Allgemein
- Android-App, Stil Verspielt: mehr Leben – die Funkwellen in der großen Karte laufen langsam von Funki weg, der gelbe Zickzack ums Tagesziel zeichnet sich einmal, die Zahl zählt dabei hoch, er schwingt kurz nach und das Abzeichen darunter hopst (beim Öffnen, nach einer Runde, wenn sich die Zahl ändert); Knöpfe und Kacheln geben beim Drücken federnd nach und klingen leise („Töne beim Tippen“ unter Einstellungen → Allgemein, nie in der Prüfung und nie beim Vorlesen), die Karten der Startseite hüpfen kurz herein; „Animationen reduzieren“ des Handys wird beachtet
- Android-App, Funki ganz menschlich: mal lacht er, hat Schluckauf („Piep piep … hicks! Entschuldigung“), niest, erzählt einen Funkerwitz oder sagt „Uppps!“; ab und zu bittet er um Hilfe – Gelenk ölen, Akku laden, Antenne geradebiegen, Staub wegpusten, kitzeln –, mit eigenem Knopf, danach bedankt er sich (höchstens zweimal am Tag)
- Android-App, Funkis Kunststücke: er hüpft quer über den Bildschirm, schlägt Purzelbäume, macht sich unsichtbar und taucht woanders wieder auf, schaut vom Rand herein, winkt oder macht einen Salto – kurz und ohne Blase, auf der Startseite höchstens dreimal je Start. In einer Runde nur dort, wo unter Frage und Antworten Platz frei ist, und immer stumm; beim Vorlesen nur leise (hereinschauen, winken); je mehr Platz, desto öfter; wird es eng, ist er sofort weg; nie in der Prüfung
- Android-App, Stil Verspielt: „Psst – ist dir das zu bunt?“ – einmal zeigt Funki ein kleines Fenster mit beiden Stilen als Bildchen; Antippen stellt gleich um, „Zeig mir, wo man das umstellt“ führt zu Einstellungen → Allgemein, wo der Kasten aufleuchtet
- Android-App, Stil Verspielt: neuer unterer Teil der Startseite statt der Kästen – Karte „Dein Level“ mit 15 Stufen vom Funk-Neuling bis zur Funk-Legende (nach den XP, mit Balken; beim Aufstieg feiert Funki mit, Antippen zeigt alle Stufen), „Dein Fortschritt“ mit den drei Prüfungsteilen zum An- und Abwählen und „Gelernte ausblenden“, ein Countdown bis zur Prüfung mit Fragen pro Tag und sechs Kacheln: Verlauf, Videos, Hilfe & Kurse, Rufzeichen, Lernstand und So läuft’s. Jede Kachel öffnet ein Blatt von unten, auf dessen Rand Funki steht und etwas dazu sagt („Hier helfen dir echte Funker!“); beim ersten Mal erklärt er, wofür es da ist. Der Rundgang zeigt auf Wunsch auch das Level und alle Kacheln, wer ihn schon kennt, bekommt die Werkzeuge einmal angeboten. Im Stil Sachlich und am PC bleibt alles, wie es war
- Android-App, Startbild: im Stil Verspielt winkt Funki statt des Zeichens – er ploppt herein, wippt, blinzelt und winkt, bis der Trainer geladen ist; im Stil Sachlich bleibt das Zeichen (kommt mit der nächsten APK)
- Android-App, Hilfen an der Frage: unter den Antworten zwei Reihen Tasten – Formelblatt (nur bei Fragen mit Stelle im Blatt, pulst wie am PC), Rechner, Erklärung mit „Erklärung vorlesen“ daneben, darunter 50 Ohm, Lösungsweg (wo der DARC einen hat) und Video; in der Prüfung bleiben nur Formelblatt und Rechner; beide Stile
- Android-App, Formelblatt: die App zeichnet die Seite der Formelsammlung selbst als Bild (das Browserfenster der App kann kein PDF) – Blättern mit Pfeilen, „Größer“ vergrößert; andere PDFs öffnet die App im Browser des Handys statt sie still herunterzuladen (kommt mit der nächsten APK)
- Android-App, Stilwahl: „Bist du lieber sachlich – oder doch lieber verspielt?“ kommt bei jedem Start, bis unten „Nicht mehr anzeigen“ angehakt ist
- Android-App, Stil Sachlich: der untere Teil der Startseite wie eine App statt wie der PC – „Fortschritt“ mit Gesamtzahl, Balken je Prüfungsteil (antippen schaltet den Teil an oder aus) und „Gelernte ausblenden“, „Prüfung“ mit den Tagen bis zum Termin, „Werkzeuge“ als ruhige Kacheln (Verlauf, Videolehrgang, Hilfe & Unterlagen, Rufzeichen, Lernstand, So läuft die Prüfung), jede öffnet ein Blatt von unten – ohne Punkte, Level oder Funki; in den Blättern tragen alle Knöpfe dieselbe Farbe (kein bunter „Nachsehen“-Knopf, keine Verläufe bei Verlauf und Videos); der Prüfungstermin steht als Kästchen rechts neben dem Gruß
- Android-App, Bilder: die große Ansicht füllt die Breite und lässt sich mit zwei Fingern oder doppeltem Tippen vergrößern und verschieben; an jeder Bildantwort eine kleine Lupe für die große Ansicht (das Antippen des Bildes wählt weiter die Antwort)
- Android-App, Folien: statt auf die englische GitHub-Seite führt „Folien“ (Hilfe & Unterlagen) zu einer eigenen Ansicht – die drei Foliensätze des DARC, vor dem Laden der Hinweis mit Dateigröße („ca. 150 MB – am besten im WLAN“), Fortschrittsbalken mit Abbrechen, danach liegt die PDF in der App (auch ohne Internet), Ansehen als durchgehender Streifen zum Nach-unten-Scrollen (wie in einer gewöhnlichen PDF-Anzeige: mehrere Folien auf dem Bildschirm, „Folie 12 von 2983“, Pfeile, Antippen der Zahl zum Springen zu einer Folie, Vergrößern, merkt sich die Stelle; die Seiten werden im Hintergrund gezeichnet, nur die um das Sichtfeld herum – braucht die neue App, ohne sie geht es langsamer), Entfernen jederzeit; die Sätze heißen nach den Kursen von 50ohm.de (Klasse N, Klasse E, N → E), der zum eigenen Ziel passende ist markiert; mit Quellenangabe 50ohm.de-Autorenteam / DARC e. V., Lizenz CC BY 4.0 (kommt mit der nächsten APK, ältere Apps öffnen weiter den Link)
- Android-App, Blatt „Hilfe & Kurse“: die Unterzeile sagt jetzt „Hilfe beim DARC und bei 50 Ohm · Links öffnen im Browser“ (bei Klasse N mit „Bücher bei Amazon“) – nennt, wo die Hilfe liegt, ohne eine Zusammenarbeit zu behaupten.
- Android-App, Gruppenraum und „Besucher über den Link“: eigene Handy-Fassung statt des PC-Fensters – im Gruppenraum steht nichts mehr über den Rand (lange Server-Adresse wird mit „…“ gekürzt, Hinweise brechen sauber um, „Raum erstellen“ über die ganze Breite), neben Server-URL und Einladungs-Link ein Knopf „Kopieren“, der immer die ganze Adresse in die Zwischenablage legt; das Besucher-Fenster füllt den Bildschirm: oben Titel und Kreuz, darunter Zähler/Verlauf/Neustart gleich breit in einer Reihe, unten Server, Zeitschaltuhr und Sperre in einer Reihe, Aktualisieren und Schließen darunter. Am PC und im Browser unverändert.
- Android-App, Einstellungen: „Lernstand zurücksetzen“ setzt jetzt wirklich alles auf null – gelernte Fragen, Fehlerliste, Lernbedarf, Verlauf der Runden (nur des gewählten Benutzers), Auswertung der Antworten und Übungszeit, Tagesziel, Serie, Level und Punkte (vorher wurden nur die „gelernten“ Fragen zurückgesetzt, der Rest blieb stehen). Das Fenster sagt vorher, was gelöscht wird und was bleibt (Notizen, Merkliste, Prüfungstermin, Name, Einstellungen), und rät zur Sicherung unter „Lernstand sichern“. Gilt nur für den Lernstand der App auf dem Handy; der Lernstand am PC bleibt unberührt, das kleine Zurücksetzen am PC ist unverändert.
- Android-App, Fenster „Unterricht“: eigene Handy-Fassung statt des PC-Fensters – zuerst alle Lektionen untereinander auf dem ganzen Bildschirm, Antippen öffnet die Lektion mit ihren Abschnitten, darunter fest der Knopf „Lektion N starten“ (Zurück-Pfeil oben links und die Zurück-Taste führen zur Liste); Abschnitte brechen sauber um, die Reiter lassen sich seitwärts schieben. Am PC und im Browser unverändert.
- Android-App, Prüfungsteile je Ziel: bei N → E und E → A gibt es nur Technik – das Blatt „Neue Runde“ bietet dann nur diesen Teil an und die Fortschritt-Karte verzichtet auf die Zeilen Vorschriften und Betrieb (0/0); bei Klasse N und E bleiben alle drei
- Chat: Funki antwortet auch im Chat – „Funki, …“, „Hey Funki“ oder @Funki am Anfang einer Nachricht; dahinter steht der Lerncoach (KI) in Funkis Art: fröhlich, ermutigend, fachlich genau; nur wenn der Kursleiter den Lerncoach eingeschaltet hat
- Gruppenraum: „Neue Runde für alle“ fragt, was drankommt – Fragenrunde (Anzahl, Bereich), Prüfungssimulator oder eine Lektion mit Tempo (nach einer Lektion ist die nächste vorgewählt); die Meldung „ist fertig“ im Chat kommt jetzt auch für den Letzten und in jeder weiteren Runde
- Lerncoach (KI) im Chat: Nachricht mit „Hey KI“ oder @KI (nur „Hey KI, ich habe eine Frage“: er fragt zurück und nimmt die nächste Nachricht) oder „Lerncoach fragen“ an einer geteilten Frage, Erklärung als Text und auf Wunsch („Ja, bitte“) als Sprachnachricht, nur für den Fragenden (die anderen sehen „… hat den Lerncoach gefragt“), gestützt auf richtige Antwort und Erklärung aus dem Trainer; eigener API-Schlüssel je Kursleiter bei Anthropic oder OpenRouter (liegt im Benutzerprofil, nie im Trainer-Ordner; an OpenRouter ohne Vornamen; Auswahl der kostenlosen OpenRouter-Modelle; Antworten mit englischen Vorüberlegungen werden abgefangen und neu angefragt), Modellwahl, Tagesgrenze, Ordner `lerncoach` mit Anweisungen und Verlauf; schweigt in Prüfungen
- Sprachnachrichten wie bei WhatsApp: laufende Balken bei der Aufnahme, Pause, Welle in der Sprechblase mit Springen per Klick
- Sprachnachrichten: Abspielgeschwindigkeit 1×, 1,25× oder 1,5× per Klick auf die Pille in der Sprechblase; die Wahl gilt für alle Nachrichten und bleibt gespeichert
- Besucherfenster: Zeitschaltuhr – zu einer Uhrzeit Server aus, wahlweise danach PC herunterfahren (eine Minute Vorlauf, abbrechbar), Besucher 5 Minuten vorher gewarnt
- Verlauf anklickbar: Ein Klick auf einen Eintrag zeigt die Fehler der Runde mit eigener und richtiger Antwort, „Fehler erneut üben“, „Ausgelassene üben“ und „In Fehler und Lernbedarf übernehmen“ für inzwischen herausgefallene Fragen
- Einstellungen, neuer Reiter „Anpassen“: Antwort unter der Maus in Blau, Grün, Gelb, Orange oder Grau; Rand läuft einmal herum, steht sofort oder bleibt weg; das Feld leuchtet sanft auf (abschaltbar); mit Vorschau (im Dark Mode dunkel), Wahl pro Benutzer, auch im Dark Mode
- Nachteilsausgleich, Kasten Stimme: Geschwindigkeit 1×, 1,1×, 1,25×, 1,3× oder 1,5× (Tonlage bleibt) und Klang ruhig, normal oder lebhaft; nach jeder Änderung spricht der Trainer eine Probe
- Nachteilsausgleich: „Antwort unter der Maus vorlesen“ – der Vorlese-Knopf spricht nur die Frage, jede Antwort wird gesprochen, sobald Maus oder Tabulator auf ihr steht, beim Wechsel bricht die alte sofort ab; die gesprochene Antwort ist dabei in der gewählten Farbe markiert
- Chat: Sprachnachrichten von anderen laufen automatisch los, mehrere nacheinander, nie während Vorlesen oder Prüfung; abschaltbar unter Einstellungen → Allgemein → Chat
- Chat rechts andocken: als Spalte über die ganze Höhe, immer aufgeklappt, die Seite rückt nach links; Knopf im Chatkopf oder Einstellungen → Allgemein → Chat. Angedockt steht der Chat innerhalb der Karte als eigene Spalte wie der Verlauf – derselbe Rahmen außen herum, dieselbe Farbe und derselbe Rand wie die Verlauf-Spalte im jeweiligen Stil, 310 Punkte breit; während einer Runde endet die Knopfleiste vor dem Chat und schließt unten mit ihm ab. Fenster wie Einstellungen oder Besucher legen sich samt Abdunklung auch über den angedockten Chat. Die Eingabezeile ist großzügiger und ohne eigenen Strich darüber. Schwebend übernimmt der Chat den Farbton des gewählten Stils (Grau, Grün, Blau, Orange, Dunkel) statt weiß zu bleiben; bei Grau mit dunklerem Text für die Lesbarkeit
- Gruppenraum: Anrufen im Chat – unter dem Chatkopf stehen alle im Raum; der Kursleiter ruft einen Teilnehmer per Hörer an, nur die beiden hören sich. Beim Angerufenen erscheint „Annehmen / Ablehnen“, oben im Chat der grüne Streifen „Im Gespräch mit …“ mit Stummschalten und Auflegen. Die Stimmen gehen direkt von Browser zu Browser (WebRTC), nicht über den Trainer; beim Anrufen klingelt `sounds/klingelton.mp3` bei beiden (sonst kein Ton, kein Ersatzton). Das Profilbild des Anrufers kommt direkt mit dem Anruf. Datenschutzerklärung um die Anrufe ergänzt
- Profilbild unter Einstellungen → Allgemein, pro Benutzer: wird rund zugeschnitten und auf 128 × 128 Punkte verkleinert; im Gruppenraum in der Kontaktliste, im Gesprächsstreifen und beim Anrufen zu sehen. Ohne Bild steht der Anfangsbuchstabe in einem farbigen Kreis. Datenschutzerklärung ergänzt
- Chat: neue Nachrichten stehen unten direkt über dem Eingabefeld, ältere darüber – wie bei WhatsApp; wer unten ist, bleibt unten
- Unterricht: neuer Knopf in der Leiste mit den Lektionen des gewählten Prüfungsziels in der Reihenfolge der Folien von 50ohm.de (Lizenz CC BY 4.0, Namensnennung im Fenster) – Klasse N 14 Lektionen, Aufstockung N → E 16, Aufstockung E → A 14 (bei 50ohm noch überwiegend Entwurf, im Fenster gekennzeichnet), Direkteinstieg E 23; Katalogfragen ohne Folie hängen als „Weitere Prüfungsfragen“ am passenden Kapitel; Abschnitte mit Videolehrgang von DL2YMR an der passenden Stelle, Folien auf 50ohm.de, Start „ab hier“; merkt sich, wo der Kursleiter aufgehört hat, auf Wunsch gleich im Beamer-Modus mit Lektion und Abschnitt oben
- Kurs und Hausaufgaben: Im Fenster „Unterricht“ legt der Kursleiter einen Kurs an und lädt per WhatsApp (einzeln oder Gruppe), E-Mail oder kopiertem Text ein – ein Link für alle. Teilnehmer melden sich mit dem Vornamen an (Haken im Willkommensfenster oder Reiter „Kurs“), der Kursleiter nimmt sie im Chat oder im Reiter „Teilnehmer“ auf; danach erkennt der Trainer sie auf diesem Gerät, ohne Passwort. Hausaufgaben: Lektion oder einzelne Abschnitte mit Termin; Teilnehmer arbeiten sie unter „Meine Hausaufgaben“ ab, auch in Etappen, es zählt die erste Antwort. Reiter „Auswertung“: wer was mit welchem Ergebnis erledigt hat, Überfälliges rot, dazu die Fragen, an denen die Gruppe hängt – auf Knopfdruck am Beamer, alles auch als Tabelle (CSV für Excel/LibreOffice). Im Chat, jeweils nur für den Betroffenen: „Neue Hausaufgabe“ mit Start-Knopf, Erinnerung am Tag vor dem Termin und am Termin, beim Kursleiter „Maja hat Lektion 3 erledigt“. Datenschutzerklärung ergänzt
- Unterricht im Gruppenraum: Der Kursleiter startet die Lektion für alle, im Gleichschritt – alle sehen seine Frage, die Teilnehmer antworten am Gerät und sehen die Wertung erst beim Auflösen; am Beamer „x von y haben geantwortet“ und nach dem Auflösen an jeder Antwort, wie viele sie gewählt haben (ohne Namen); Leertaste oder Presenter: erst auflösen, dann weiter; am Ende Auswertung für alle. Wählbar über den Knopf „Unterricht“ oder im Gruppenraum-Fenster (Haken „Unterricht“ unter dem Prüfungssimulator, Lektion, Am Beamer, „Jetzt starten“)

### Geändert
- Android-App, vorbereitet für den Google Play Store: gebaut für Android 16 (läuft weiter ab Android 8), Zurück-Geste und Bildschirmränder nach den neuen Regeln. Die Play-Store-Fassung holt keine Programmdateien von GitHub – „Nach Update suchen“ öffnet dort den Play Store. Die APK von GitHub und der PC bleiben wie sie sind.
- Android-App: Neues App-Symbol – Funki, das kleine freche Funkgerät aus der App, statt der Antenne. Rund, eckig oder abgerundet, je nach Handy.
- Android-App, Tagesziel: zusätzlich 75 Fragen am Tag wählbar (5, 10, 20, 25, 50, 75)
- Android-App, Match: Auflösung nach jeder Karte – auch wenn man richtig lag, zeigt die Karte jetzt, was es bedeutet (z. B. „LSB – Unteres Seitenband (englisch: Lower Side Band)“), weiter mit „Weiter“ oder Antippen. Abschaltbar am Anfang mit dem Schalter „Auflösung nach jeder Karte“ (dann fliegt eine richtige Karte gleich weiter wie bisher). Bei falsch kommt die Auflösung immer
- Android-App, Stil Verspielt: „ON AIR“ oben rechts ist jetzt der Server-Schalter und sieht aus wie ein echtes Studio-Schild. Nach dem Start der App ist der Server aus: „OFF AIR“ in dunklem Blaugrau mit durchgestrichenem Mikrofon. Antippen schaltet den Server ein – dann leuchtet es rot „ON AIR“ (Besucher kommen über den geteilten Link herein). Nochmal antippen schließt ihn, mit Rückfrage und einer Minute Vorwarnung für alle, die gerade da sind. Die Zahl daneben (Tage am Stück) ist weg – die steht weiter beim Tagesziel
- Android-App, Match, Schalter „Erweitert“ (am Anfang über den Themen): Aus – Q-Gruppen und Landeskenner nur so, wie sie in den Prüfungsfragen vorkommen (13 Q-Gruppen, 40 Landeskenner). Ein – dazu die übrigen (31 Q-Gruppen, 52 Landeskenner), auf der Karte als „erweitert“ gekennzeichnet. Das eigene Thema „Landeskenner erweitert“ entfällt dafür
- Android-App, Match, Einheiten & Formeln: Die Antworten sagen jetzt, was gemeint ist – bei Dezibel „etwa doppelte Leistung (× 2)“ statt nur „2“, „zehnfache Leistung (× 10)“ usw.; bei den Vorsätzen mit Wort, z. B. „10⁻⁶ (ein Millionstel)“
- Android-App: Der Knopf „Generalprobe starten“ unter „So läuft’s“ heißt jetzt „Prüfung simulieren“, darunter klein: „Wie am Prüfungstag: echte Fragen, mit Uhr, am Ende bestanden oder nicht“. Die Kachel „Prüfungstag“ trägt ebenfalls „Prüfung simulieren“
- Android-App, Match, Landeskenner: Zu jedem Land steht die Fahne (z. B. Ukraine 🇺🇦), auch in der Lösung groß über dem Ländernamen; England und Schottland mit ihren eigenen Fahnen
- Android-App, Match, Q-Gruppen, Abkürzungen (die in Telegrafie gebräuchlichen wie PSE, K, AWDH, 73) und Landeskenner auch in Telegrafie: Unter dem großen Kürzel stehen die Morsezeichen (z. B. QRZ = −−·− ·−· −−··), sie werden bei jeder Karte vorgespielt und lassen sich mit „Erneut abspielen“ noch einmal hören
- Android-App, Match, Landeskenner: Das Thema „Landeskenner“ enthält nur noch die Kenner, die in den Prüfungsfragen vorkommen (40 – dazu neu N für die USA); die übrigen (G, OM, OH, SV, HA, S5, 9A, YO, TF, LY, YL, 9H) stehen zusammen mit allen anderen unter „Landeskenner erweitert“ (Zusatz, am Ende der Liste, nicht in „Alles gemischt“)
- Android-App, Match, Morsezeichen mit Ton: Jedes Zeichen wird beim Aufdecken der Karte vorgespielt (700 Hz, Tempo 15 WpM), der Knopf „Anhören“ spielt es noch einmal; nach einer falschen Antwort ist das richtige Zeichen zu hören
- Android-App, Match im Dark Mode: Die Zeichnungen (Stecker, Schaltbilder) erscheinen wie in der normalen Runde im Negativ – weiße Linien auf dunklem Grund statt weißer Kästen
- Android-App, Match: Kürzel stehen groß in Türkis auf der Karte – UA, QRZ, OM fast bildschirmbreit, längere wie CUAGN etwas kleiner; alles passt auch auf 360er-Handys
- Android-App, Match: Swipe-Tutorial – vor der ersten Karte einer Runde füllt eine kurze Erklärung den ganzen Bildschirm (mit ✕ oben rechts zum Schließen): zwei Hände mit Pfeilen, „Links wischen = Falsch“ (rot), „Rechts wischen = Richtig“ (grün). Darunter der Schalter „Ich habe es verstanden“ – einmal eingeschaltet, kommt die Erklärung nicht wieder. Ein Tipp daneben schließt sie nur für diesmal. Am Anfang (Themenwahl) lässt sie sich mit „Swipe-Tutorial vor der ersten Karte“ wieder einschalten
- Android-App, Match: Wischen geht jetzt kurz – ein Wisch von gut einem Fingerbreit (40 Punkte) oder ein schneller Schubs reicht, nicht mehr über den halben Bildschirm. Dazu darunter die Knöpfe „✗ Falsch“ und „✓ Richtig“. Das Bild am Anfang zeigt die Karte mit den zwei Knöpfen; die Kachel heißt weiter „Match“, darunter „richtig oder falsch?“. Dabei behoben: Die Knöpfe unter der Karte taten in Stand 38 nichts – ein Name im Skript verdeckte die Auswertung, nur Wischen ging.
- Android-App, Match: Neues Thema „Abkürzungen“ mit allen Betriebsabkürzungen aus Telegrafie und Sprechfunk (PSE, K, KN, BK, AR, SK, AWDH, YL, XYL, OM, 73, 88, TNX …) und allem, was in den Prüfungsfragen abgekürzt vorkommt: Rufzeichenzusätze (/p, /m, /mm, /am, /R), Betriebsarten (SSB, LSB, USB, FM, RTTY, SSTV, DMR …), Technik (PTT, VOX, RIT, VFO, SWR, PEP, ERP, EIRP …) sowie Regeln und Stellen (IARU, ITU, CEPT, AFuG, BEMFV, EMVU …), dazu weitere übliche Kürzel wie AS, KA, CL, BCNU, GL, OT, SKED, WKD, UFB, QST sowie AGC, ALC, BFO, CTCSS, MUF, LUF, TVI, ATV – 166 Kürzel. Mal wird gefragt „Was bedeutet …?“, mal „Welche Abkürzung steht für …?“; Kürzel mit gleichem Sinn (TNX, TKS, TU) kommen nie als „falsche“ Antwort. „Q-Gruppen“ ist jetzt ein eigenes Thema mit 31 Gruppen (neu nach dem Q-Schlüssel: QRB, QRH, QRI, QRU, QSA, QSD, QSK, QSU, QSX, QTC, QTR). Die Morsezeichen bleiben, stehen aber am Ende, gelten als Zusatz (eher ab Klasse E) und kommen bei Klasse N nicht mehr in „Alles gemischt“. Bei N → E, E → A und N → A gibt es jetzt auch Morsezeichen und die Abkürzungen aus Betriebsarten und Technik
- Android-App, Startseite: Ganz unten kommt die untere Leiste (Lernen, Prüfung, Gruppe, Fortschritt, Mehr) wieder, auch wenn sie beim Rollen nach unten verschwunden war – der Platz unter der Fußzeile, der für sie freigehalten ist, war sonst ein Fingerbreit Leere.
- Blättern: Im Verlauf ist jetzt nur grün, was als gelernt abgehakt ist. Eine richtig beantwortete, noch nicht abgehakte Frage zählt weiter 1 von 3 für „gelernt“, ihr Punkt bleibt aber neutral; falsch bleibt rot. In allen anderen Runden bleibt richtig dunkelgrün.
- Blättern: Die Kachel „Mit Erklärung“ ist entfallen – inzwischen hat jede Frage eine Erklärung, die Kachel stammte aus der Zeit, als sie nur zu einem Teil vorlagen
- Android-App: statt der Farbstile Grau, Grün, Blau und Orange heißt es in der App jetzt Hell, Dunkel oder Wie Handy; am PC bleibt alles, wie es ist
- Android-App: Bei Funki klickt es nicht mehr wie eine Maus – seine Knöpfe antworten mit einem kleinen Computer-Piep; beim Weggehen macht er sich manchmal mit ein paar Funken unsichtbar
- Android-App, Stil Verspielt: je Antippen nur noch ein Ton – das leise Plopp ersetzt den Maus-Klick; in der Prüfung und beim Vorlesen bleibt es still (der alte Maus-Klick kam dort noch durch und ist weg), „Töne beim Tippen: Aus“ ist ganz still
- Android-App, Runde: weniger Abstand zwischen Kopfleiste und Frage – die Frage rückt nach oben und lässt den Antworten mehr Platz (beide Stile)
- Android-App, Dunkel: Frage und Antworten in heller Schrift statt gedämpftem Blaugrau; richtig, falsch und gewählt behalten ihre Farben
- Android-App, Stimme: gleich nach dem Start wartet die App bis zu 12 Sekunden auf die Sprachausgabe des Handys, statt sofort den Hinweis zu zeigen; ein laufender Verbindungsaufbau wird nicht mehr nach fünf Sekunden abgebrochen, erst nach zwanzig; nach zwei vergeblichen Anläufen weicht sie auf das Modul von Google aus, falls installiert; der Hinweis sagt jetzt „Start keine Antwort“ statt „Start 0“ (kommt mit der nächsten APK)
- Android-App: raus aus der Testphase – sie trägt jetzt einen eigenen Schlüssel statt des Test-Schlüssels. Wer die Testversion hat, sichert einmal den Lernstand (Startseite: „Sichern“, im Stil Verspielt die Kachel „Lernstand“), deinstalliert sie, installiert die neue App und liest den Lernstand wieder ein; danach gehen Updates wie gewohnt darüber. Projektseite und README nennen Android neben Windows, Linux und macOS
- Zeichen der Webseite (Google, Browser-Tab): rund und ohne Schrift, damit es in der Trefferliste nicht mehr abgeschnitten wird; das Programmsymbol bleibt
- Titel und Beschreibung für Suchmaschinen (Startseite, Projektseite, Trainer): „Amateurfunkprüfung lernen – Klasse N, E und A, kostenlos“ und „Amateurfunkprüfung mit intelligentem Lernsystem: Fehler kommen wieder, bis sie sitzen. 1750 Prüfungsfragen mit Lösungsweg – kostenlos, ohne Anmeldung.“
- Chat: nur laufende Sitzung sichtbar, neue Besucher ohne alten Verlauf, Systemmeldungen mit Absender Server, Server-Log ohne Chat-Inhalte
- Fußleiste: Besucherzähler und Info-Knopf, 50ohm.de als Empfehlung statt Zusammenarbeit
- Erklärungen: Abgleich mit allen 277 DARC-Lösungswegen, 67 Erklärungen überarbeitet (31 Fehler, 36 Unschärfen)
- Projektseite, Ratgeber und Suchmaschinen-Beschreibung: eigener Lösungsweg zu allen 1750 Fragen vorn, DARC-Lösungswege dazu
- Vorschaubilder für geteilte Links und Projektseite: 1750 Erklärungen, alle vier Prüfungsziele vollständig
- Bilder in README und auf der Projektseite: Fußzeile mit Empfehlung statt Zusammenarbeit, Installationsbild zeigt das Windows-ZIP
- Repository: Arbeitsdateien mit Unterstrich am Anfang bleiben ausnahmslos draußen, auch PDF
- Batch-Dateien einheitlich mit Windows-Zeilenenden; STOP.bat beendet nur noch die Tunnel des Trainers, andere cloudflared-Prozesse bleiben
- Gruppenraum und Prüfungssimulator: keine Kacheln zu Videolehrgang und 50ohm.de
- Besucher über den Link: Blue Mode beim ersten Besuch, kein eigener Gruppenraum, Texte ohne Demo-Begriff
- Besucherzählung: nur Aufrufe mit Lebenszeichen, Scanner als angeklopft, Land/Stadt statt IP-Adresse, Suchmaschinen nicht gelistet
- Online-Zugang: feste Adresse wird bevorzugt, kein zusätzlicher Tunnel, Neustart-Hinweis ohne Adresswechsel
- Programmsymbol: neues Zeichen (Strahler mit Funkwelle), unter macOS hüpft es im Dock, bis der Trainer bereit ist
- Besucherfenster: Zähler, Verlauf und Neustart als kleinere Knöpfe oben in der Kopfzeile, Server, Zeitschaltuhr und Sperre unten links
- Texte: „Kursleiter“ statt „Gastgeber“
- Hinweisbalken für Besucher (Schließen, Neustart) und Server-Knopf im Countdown gelb statt braun
- Einstellungen: Knopf „Einstellungen übernehmen“ statt „Fertig“
- Chat ohne Gruppenraum: Sprachnachrichten jetzt auch für Besucher am geteilten Link
- Prüfungen: Fragen, die bei abgelaufener Zeit offen blieben, kommen wie falsche Antworten unter Fehler und Lernbedarf
- Lernstand: Die Sicherung am Trainer-PC darf größer werden (8 MB statt 256 KB), damit auch drei Benutzer samt Verlauf Platz haben
- Facebook-Seite des Trainers verlinkt: Symbol in der Kopfzeile, Fußzeile im Trainer, Projektseite und Ratgeber
- Supportseite: Fehler und Wünsche über die Facebook-Seite statt über GitHub, Hinweis zu Facebook im Datenschutz

### Behoben
- Android-App, Hilfen-Leiste: Der Knopf „Erklärung“ war nach dem Antippen in den Farben Grün, Blau und Orange weiß auf weiß (unsichtbar) – jetzt lila mit weißer Schrift wie in Hell und Dunkel
- Android-App: Die große Erklärung (Erklärung zur Zeichnung, vergrößert) füllt jetzt den ganzen Bildschirm und lässt sich bis zum Ende rollen – vorher lag sie nur über dem Fragenkasten und war unten abgeschnitten
- Android-App, Verlauf: Langes Drücken auf eine Runde wählt sie jetzt auch am echten Handy zum Löschen aus – Android brach die Geste bisher ab (Text-Auswahl), jetzt zählt auch Androids eigenes „lange gedrückt“; kein Markieren von Text mehr dabei
- Android-App, Match, Morsezeichen: Das CW-Signal wird jetzt bei jeder Karte sicher abgespielt – am Handy blieb es teils stumm, weil der Ton erst nach einem Tipp freigegeben wird (jetzt schon beim Tipp auf das Thema). Liegt das Swipe-Tutorial darüber, kommt der Ton, sobald es geschlossen ist. Der Knopf darunter heißt „Erneut abspielen“
- Android-App, Stil Verspielt: Während Match oder das Funk-Logbuch offen ist, kommt Funki nicht mehr auf die Startseite darunter – man hörte ihn sprechen, sah ihn aber nicht. Die ISS fliegt weiter durch
- Android-App: Die Zurück-Taste des Handys beendet jetzt den Rundgang („Willkommen im Amateurfunk-Trainer – Schritt 1 von 12“). Bisher ging sie an ihm vorbei.
- Android-App: Auf schmalen Handys (360 Punkte und weniger) stand oben „Amateurfunk-Tr…“ – die Schrift des Titels wird dort etwas kleiner, der Name steht wieder ganz da.
- Android-App, Stil Verspielt: ISS, OSCAR-Satellit und Astronaut kamen bisher nur auf der Startseite – wer stundenlang in Runden übte (allein oder in der Gruppenrunde), sah sie nie. Jetzt kommen sie auch mitten im Üben, aber nur in ruhigen Momenten: gerade nachdem eine Frage beantwortet wurde (nach gut 2 Sekunden), beim Blättern erst wenn eine Frage schon etwa 7 Sekunden steht. Nie in der Prüfung (Simulator), nie beim Vorlesen, nie über einem offenen Fenster, nie am Beamer, nie bei „Animationen entfernen“ und nicht bei ISS-Überflug „Aus“. Der Astronaut steht mitten im Üben weiter unten am Rand, damit die Frage lesbar bleibt, und ist beim Antippen von Weiter oder einer Antwort sofort weg. Die Höchstzahl je Start („Normal“: 3) gilt jetzt je Stunde, damit lange Übungsabende nicht nach dem dritten Mal still bleiben. Handy-Browser und PC unverändert.
- Blättern: „Ja, weitermachen“ startete nur ab dem Lesezeichen – die Runde hieß dann „Frage 1 von 382“, und alles davor, auch die schon abgehakten Fragen, fehlte im Verlauf (viele Punkte waren deshalb nicht grün). Jetzt läuft die Runde immer über den ganzen Katalog und beginnt beim Lesezeichen („Frage 190 von 571“); im Verlauf stehen alle 571 Punkte, die gelernten grün. Gilt auch für „Ganzer Katalog“ im Auswahlfenster. Die Runden „Nur Gelernte“, „Rest abarbeiten“ und „Noch nie geübt“ bleiben absichtlich bei ihrer Teilmenge.
- Android-App, Hell-Modus: Im Blättern-Fenster (Auswahl und „Beim letzten Stand weitermachen?“) waren die Knöpfe unten leer – weiße Schrift auf weißem Grund, weil die allgemeine Knopf-Regel die Hell-Farbe überstimmte. Die Schrift ist jetzt dunkel (Stand löschen rot); im Dunkel-Modus und am PC unverändert.
- Android-App, Lektion: Die Leiste „Lektion beenden / 0 von 1 fertig“ lag unten über Zurück, Weiter und den Hilfen und verdeckte sie – sie steht jetzt als schmale Zeile unter der Kopfzeile („Frage 1 von 44“), die Frage rückt um ihre Höhe nach unten; auf schmalen Handys weicht der Lektionsname, damit Zähler und Knopf nebeneinander passen. Im Handy-Browser bekommt die Seite unten so viel Platz, dass Weiter und Hauptmenü über der Leiste erreichbar bleiben
- Vorlesen: Der Haken „Antwort mit Sprachausgabe bestätigen“ (Einstellungen → Nachteilsausgleich → Fragen und Antworten) wurde zwar gespeichert, aber nie ausgewertet – „Das war die richtige Antwort“ und „Das war leider die falsche Antwort“ kamen immer. Jetzt schweigt der Trainer, wenn der Haken fehlt. Die Vorgabe bleibt An; auch ohne gespeicherten Eintrag steht der Haken nun auf An (vorher stand er auf Aus, obwohl gesprochen wurde). Im Prüfungssimulator wird die Antwort weiterhin nie angesagt
- Gruppenraum: Wer über den Einladungslink kam und seinen Namen im Willkommensfenster eintippte, hieß im Raum trotzdem „Benutzer 1“ – der Beitritt kommt eine halbe Sekunde nach dem Laden, der Name erst danach, und der Raum hat ihn nie erfahren. Neu: ein Name wird nachgemeldet (neues Ereignis „nameAendern“ im Server; Namen werden gekürzt und von Steuerzeichen und Spitzklammern befreit), Rangliste, Teilnehmerliste und Chat zeigen ihn sofort
- Gruppenraum: Die Gesamt-Auswertung war eine Momentaufnahme. Bleibt das Fenster offen, während andere noch spielen, erneuert es sich jetzt bei jeder Änderung im Raum von selbst (nur wenn sich wirklich etwas ändert, die Rollstelle bleibt, der Jubel läuft nicht doppelt) – wer noch „läuft“, wird beim Fertigwerden zu „Bestanden“ oder „Nicht bestanden“, ohne dass man das Fenster schließen und neu öffnen muss
- „Neue Runde?“ im Gruppenraum: Im Block „Unterricht“ ragten die Auswahllisten (Lektion, Tempo) rechts über den Rand des Kastens und des Fensters hinaus. Sie bleiben jetzt im Kasten und stehen auf schmalen Bildschirmen (bis 480 Punkte) untereinander in voller Breite; geprüft bei 320, 360 und 411 Punkten, hell und dunkel, in Sachlich und Verspielt und am Rechner
- Die kurze Meldung unten rechts („Du bist als … im Gruppenraum“ und ähnliche) blieb nach dem Ausblenden unsichtbar liegen und fing Fingertipps ab – zum Beispiel auf „Senden“ im Chat. Sie lässt Tipps jetzt durch
- Android-App, Blatt „Neue Runde“: Wer dort „10 Fragen“ (oder einen Teil) wählte und nicht innerhalb von anderthalb Sekunden startete, bekam die alte Einstellung – die Startseite holte sich im Takt die Werte von der Seite zurück; die Wahl im Blatt bleibt jetzt stehen, bis die Runde startet
- Android-App, N → E und E → A: „Betrieb“ oder „Vorschriften“ im Blatt „Neue Runde“ führte zu „Keine Fragen für diesen Filter gefunden“ – die beiden gibt es bei einer Aufstockung nicht und stehen nicht mehr zur Wahl
- Android-App, Dunkel: In den Einstellungen sah man nicht, was gewählt ist (Hell/Dunkel/Wie Handy, Tagesziel, Funki An/Aus, Stil, Form) – der gewählte Knopf leuchtet jetzt in der Stilfarbe und trägt einen Haken; der Hinweis „Es spricht die Stimme deines Handys“ war hell auf hell; die Modellwahl beim Lerncoach ragte über den Rand
- Android-App: Beim Vorlesen verschwindet Funki sofort, statt eine Frage zu verdecken, und kommt erst danach wieder; sein Lob für fünf richtige am Stück wartet, bis die Ansage fertig ist
- Android-App: Nach dem zweiten Öffnen las das Handy nicht mehr vor (erst ein Neustart des Handys half, zum Beispiel mit Acapela) – die App hält jetzt eine Verbindung zur Stimme, solange sie läuft, verbindet bei Bedarf neu und versucht es dann ein zweites Mal; unter dem Hinweis steht eine kleine Technik-Zeile (braucht die neue App-Version)
- Android-App: Las das Handy nicht vor, riet der Hinweis zu Piper – das gibt es nur am PC. Jetzt steht dort, was am Handy zu prüfen ist (Sprachausgabe-Modul, deutsche Stimme, Trainer neu öffnen)
- Android-App: Die Seite ließ sich mit dem Finger nicht scrollen (auch nicht im langen Bildschirmfoto), und in einer Runde saßen Zurück/Weiter halb unter dem Bildschirmrand
- Chat im Dark Mode: eigene Blasen und Chatkopf in tiefem Blau statt grellem Signalblau, Haken deutlich sichtbar (gelesen in hellem Türkis)
- Kopfzeile bleibt auch mit offenem Gruppenraum einzeilig: reicht der Platz nicht, verlieren Knöpfe schrittweise ihre Beschriftung (Zeichen, Sprechblase und Zahlen bleiben)
- Gruppenraum: Wer den Raum erstellt hat, wird beim Wiederkommen wieder Host – auch nach geschlossenem Tab; bisher blieb die Vertretung Host
- Updater: holt nie mehr einen älteren Stand als den aktuellen bei GitHub (nach einem Hochladen zwischen Prüfung und Klick wurden hier neuere Dateien mit älteren überschrieben); prüft nach dem Aktualisieren und nach Hochladen.bat sofort neu, statt die Lage vom Start weiter zu zeigen; Dateien ohne Merkposten, die hier jünger sind als der GitHub-Stand, bleiben unangetastet
- Hochladen.bat merkt sich auch die Dateien in Unterordnern (docs, fontawesome …), damit der Updater sie nicht zurückdreht
- Ruckeln beim Laden/F5, auf Support- und Datenschutzseite sowie in der Fortschrittsspalte beim Antworten
- Gruppenraum: nach Neuverbindung wieder Schreiben möglich, Raumchat nicht mehr überschrieben
- Besucher: Meldung beendet erscheint nicht mehr fälschlich
- DARC-Kacheln bei Klasse E und E→A ergänzt
- Info-Symbol wieder sichtbar
- Projektseite und Ratgeber zeigten noch das alte Programmsymbol
- Zahl der Rechenwege auf 391 berichtigt (README, Projektseite, Kopf von erklaerungen.json)
- README: fehlendes Bild der Handy-Ansicht ergänzt, Beschreibung des Namensfelds an die aktuelle Fassung angepasst
- Gruppenraum: Gäste bekommen bei fehlender Sprachausgabe keinen Weg in die Einstellungen des Gastgebers mehr gezeigt, Setup-Hinweis entfernt
- Vorschaukachel: Bild erscheint (Zwischenspeicher erlaubt, von Ländersperre ausgenommen, keine Weiterleitung auf sich selbst)
- Besucherliste: Umlaute in Ortsnamen, keine Doppelzählung durch den Service Worker
- Link zur Projektseite auf GitHub Pages korrigiert
- Dark und Green Mode: Fortschrittsspalte, Server-Knopf, Tunnel-Wache und Besucherfenster wieder kontrastreich
- Formelblatt-Knopf bei NB501–NB505 und NB601–NB606 ergänzt, Anteilsangabe im Hilfetext korrigiert
- Windows-Start: Hinweise bei Quelltext-Download, falsch abgelegtem Node und abgestürztem Server statt stillem Abbruch
- Prüfungssimulator: zwei Teile in der Grauzone gelten als nicht bestanden, Ansage nannte bei Technik N „undefined“
- Wer während des Countdowns zum Schließen dazukommt, sieht jetzt den Hinweisbalken
- Kopfzeile bleibt einzeilig, auch mit dem Facebook-Zeichen und der Besucherzahl am Server-Knopf
- Dark Mode: Die Detaillierte Auswertung nach der Prüfung zeigt die eigene und die richtige Antwort wieder rot und grün
- Beamer-Modus: Die Pfeiltaste nach rechts sprang zwei Fragen weiter (mit einem Presenter wurde jede zweite Frage übersprungen)
- Knopfleiste der Hauptansicht: Wird sie eng, bleiben die Knöpfe so hoch wie die Auswahlfelder links (vorher niedriger)

## [1.297.0] - 2026-09-15

### Hinzugefügt
- Erklärungen: gesamter Katalog erklärt (1750 Fragen), zuletzt 464 Fragen E → A mit 146 Rechenwegen
- Erklärung: Großansicht in Kartengröße, Knopf Lösung mit Antwortbuchstabe, Vorlesen ohne Aufklappen (Knopf, F8), Wortmarke
- Update-Fenster beim Start: Versionen, Änderungsliste aus `CHANGELOG.md`, Fortschritt; ersetzt stilles Nachholen, Blinkknopf und Ton
- Dark Mode wieder verfügbar: Zeichnungen im Negativ (`invert(1)`), alle Fenster angepasst, Signalfarben wie im hellen Stil
- Lernmodus: offene Fragen als Liste statt Nicht bestanden, Knopf Ausgelassene jetzt üben

### Geändert
- Oberfläche: Antwortfelder so hoch wie ihr Text, Knopfleiste fest am Fensterrand, Prüfungsteil in der Kopfzeile
- Bilder: Lupe erst nach 350 ms Stillstand, bleibt innerhalb der Karte, Höchststufe füllt die Karte
- Build: Sprachprobe `sprachprobe.js` in `Build-DIREKT.bat`, kein Setup-Bau mehr, ZIP-Inhalt namentlich geprüft

### Behoben
- Fragenkatalog: 784 Stellen in 363 Fragen ans amtliche PDF angeglichen; Indizes, Brüche und Wurzeln wie gedruckt
- Sprachausgabe: Formeln, Einheiten und Zahlengruppen vollständig vorgelesen; bei Auslastung Warteschlange statt Fehlerfenster
- Bedienung: Klick aufs Antwortbild wählt die Antwort, kein Überlauf bei fünf Bildern, Zurücknehmen bei nachträglichem Haken
- Start/Pakete: `START.sh` findet `node\node.exe` und fremden Server, Mac-App hüpft nicht im Dock, `erklaerungen.json` wieder drin

## [1.296.0] - 2026-09-14

### Hinzugefügt
- Windows-ZIP als einziger Download: Node, Piper mit Stimmen, Katalog und Erklärungen enthalten, Start per `START.bat`
- `node_holen.ps1` wieder da: lädt Node bei Bedarf als ZIP mit Prüfsummenvergleich
- GitHub-Pages-Seite unter `docs/` ohne externe Server, Schriften und Zählpixel
- Anleitungsvideo in README, `docs/` und Release-Seite verlinkt
- Pakete: `erklaerungen.json` in `installer.iss` und `pakete_bauen.sh` aufgenommen

### Geändert
- Setup (EXE) entfällt wegen Smart App Control (Fehler 4551); `installer.iss` bleibt als Vorlage im Repository
- Tunnelprogramm nicht mehr im Setup, wird beim ersten Tunnelstart nachgeladen
- `release_hochladen.js`: lädt das Windows-ZIP hoch, ignoriert EXE-Dateien

### Behoben
- Vorlesen: keine doppelten Stimmen mehr, Stop hält alle laufenden Stücke an
- Piper-Hinweise: keine Windows-Texte unter Linux, nicht mehr blockierend, Verweis auf Stimmen hinzufügen und Hilfsprogramme
- Installation: `ie4uinit.exe -ClearIconCache` entfernt, keine Warnung durch überwachten Ordnerzugriff mehr
- `Build-DIREKT.bat`: packt unter Zwischennamen mit Größenprobe, altes Archiv bleibt bei Fehlschlag erhalten

## [1.295.0] - 2026-09-13

### Hinzugefügt
- Erklärungen: Aufstieg N → E vollständig (463 von 463), damit auch Klasse E komplett; 1286 Erklärungen gesamt
- Begriffsblätter: 35 neue (u. a. Dezibel, Blindwiderstand, Mischer, SWR, EIRP, Ausbreitung), 9 erweitert, jetzt 76
- Rechenwege: 244 Fragen mit Rechenweg (vorher 149)

### Geändert
- `erklaerungen.json`: Kopffeld `umfang` aktualisiert, drei bereits erklärte Fragen an Begriffsblätter angehängt

### Behoben
- Erklärungen: 30 Stellen nach Gegenprüfung korrigiert (Grenzwerte EIRP/ERP, Drehkondensator, Faltdipol, Blindantworten)
- Sicherheit: HF-Erdleitung zusätzlich an Haupterdungsschiene, Erdverbindung nie entfernen; 8 Quellenangaben ergänzt
- Vorlesen: Ω, λ sowie Flächen- und Raummaße werden gesprochen (`sprechbar()`)
- Texte: 54 Stellen auf deutsche Anführungszeichen umgestellt
- `eintragen.py`: Abgleich toleriert geschützte Leerzeichen (U+00A0, U+202F, U+2009)

## [1.294.0] - 2026-09-13

### Geändert
- Vorlesen: `ttsInStuecke()` teilt Abschnitte an Satzenden in Stücke bis 700 Zeichen, Stücke einzeln im Cache
- Vorlesen: Hervorhebung bleibt über alle Stücke eines Abschnitts, Pause nur am Abschnittsende

### Behoben
- Vorlesen: Prinzip langer Erklärungen nicht mehr übersprungen (HTTP 413 über 1000 Zeichen, 421 Erklärungen betroffen)
- Fehlermeldung bei 413 nennt zu langen Abschnitt statt fehlender Stimme

## [1.293.0] - 2026-09-13

### Hinzugefügt
- Erklärungen: Klasse N vollständig (571 von 571), 147 neue in Betrieb und Technik; 948 Erklärungen gesamt
- Begriffsblätter: 20 neue (5 Betrieb, 15 Technik), jetzt 41; 18 neue Rechenwege

### Geändert
- Begriffsblätter: fünf Fragen an bestehende Blätter gehängt, betroffene Blätter um je eine Zeile ergänzt
- `erklaerungen.json`: Kopffeld `umfang` mit Stand je Prüfungsziel, `blaetter` beschreibt Feld `quelle`

### Behoben
- Erklärungen: Sachfehler nach Gegenprüfung korrigiert (13,8 V, 12-V-Gefahren, 50 Hz, ISM im 70-cm-Band, DMR/TETRA)
- Erklärungen: zu absolute Aussagen entschärft, 8 Quellenangaben für Zusatzwissen ergänzt

## [1.292.0] - 2026-09-13

### Hinzugefügt
- Übungszeit-Fenster: Anzeige je Benutzerplatz, sobald mehr als ein Platz Übungszeit hat

### Geändert
- Übungszeit und Diagnose: Server führt je Tag bzw. Frage zusammen, leerer Stand überschreibt die Sicherung nicht
- Übungszeit: Uhr löst höchstens alle fünf Minuten selbst ein Sichern in die Datei aus

### Behoben
- `Server.js`: `diagnose` und `uebungszeit` wurden beim Speichern verworfen (`FELD_TYP`, `merged`); Neustart nötig
- `loadPersistentFromServer()`: lädt Übungszeit und Diagnose aus der Datei zurück

## [1.291.0] - 2026-09-13

### Hinzugefügt
- Themen-Fenster: Fortschritt je Begriffsblatt, schwächstes oben, Knöpfe Blatt lesen und Üben, schwächste Themen üben
- Blatt-Fenster: Prinzip, Tabelle und Merksatz mit Vorlesen, Fragen üben und Quellenangabe
- Auswertung: Kasten mit den drei schwächsten Themen neben den Stolpersteinen
- Druck: Begriffsblätter ein Thema pro Seite mit Seitenzahl, wahlweise nur offene Themen, ohne Prüfungsfragen

### Geändert
- Themenstand zählt nur Fragen des gewählten Prüfungsziels

### Behoben
- Druck: jedes Blatt auf eigener Seite statt halbleerer Seiten, keine leere Seite am Ende

## [1.290.0] - 2026-09-13

### Hinzugefügt
- Erklärungen: Fach Vorschriften der Klasse N vollständig erklärt (204 von 204 Fragen), 89 neue Erklärungen
- Begriffsblätter: AFuG, Funken im Ausland (CEPT, HAREC), Personenschutz (EMVU, BEMFV), Remote-Betrieb, Störungen
- Begriffsblätter: Klubstation/Relais/Bake, Gerät und Anlage, Ausbildungsfunkbetrieb, Fernmeldegeheimnis, Beiträge und Gebühren
- Begriffsblatt Wer regelt was: FuAG, TTDSG und Frequenzzuteilung ergänzt, VE102, VE103 und VD703 zugeordnet
- Erklärungen: VD408 und VD703 mit eigenem Prinzip vor dem Blatt-Prinzip

### Geändert
- `erklaerungen.json`: 712 → 801 Erklärungen, 11 → 21 Begriffsblätter, Klasse N 424 von 571 Fragen erklärt

### Behoben
- Begriffsblätter: fehlendes Prinzip bei den sechs älteren Blättern nachgetragen (171 Fragen), alle 21 Blätter mit Prinzip

## [1.289.0] - 2026-09-13

### Hinzugefügt
- Stolpersteine: zusätzliche Zeile mit der eigenen falschen Antwort und dem passenden Warum-falsch-Satz
- Stolpersteine: falsche Antwort mit rotem ✗ markiert, Erklärung grau darunter, Kopf zählt Fragen mit Satz

### Geändert
- Lernstand: falsche Antwort zusätzlich als Text gespeichert (`e.fa`), unabhängig von der Antwortmischung
- Fortschrittsdateien: Feld `e.fa` rein zusätzlich, ältere Dateien laden unverändert
- `Index.html`: neue Funktionen `letzteFalscheAntwort`, `warumFalschSatz`, `warumFalschVorhanden`
- Merkblatt und Hörbuch: weiterhin nur die richtige Antwort

## [1.288.0] - 2026-09-13

### Hinzugefügt
- Erklärungen: Paket 4, Pflichten der AFuV im Betrieb (VD102 bis VD119), 17 Fragen an einem neuen Begriffsblatt
- Begriffsblatt AFuV: offene Sprache, Notzeichen, unerwünschte Aussendungen, Logbuch, Rufzeichenliste, Klubstation/Relais/Bake
- Begriffsblatt AFuV: Prinzip Maßstäbe statt Zahlen
- Klasse N: 335 von 571 Fragen erklärt, insgesamt 712 Erklärungen und 11 Begriffsblätter

### Geändert
- `erklaerungen.json`: 695 → 712 Erklärungen, 10 → 11 Begriffsblätter

## [1.287.0] - 2026-09-13

### Hinzugefügt
- Erklärungen: Paket 3, Rufzeichen-Arten und Zusätze, 26 Fragen am Begriffsblatt Deutsche Rufzeichen lesen
- Begriffsblatt Rufzeichen: Präfix/Ziffer/Suffix, DL/DO/DN, Klubstation, Sonderrufzeichen, Zusätze /m /mm /p /R /T, Gastkenner
- Erklärungen: Peilsender-Kennungen (BD109) mit eigenem Prinzip
- Erklärungen: Farbcode am Widerstand, 9 Fragen mit neuem Begriffsblatt und Rechenverfahren
- Klasse N: 318 von 571 Fragen erklärt, insgesamt 695 Erklärungen und 10 Begriffsblätter

### Geändert
- `erklaerungen.json`: 660 → 695 Erklärungen, 8 → 10 Begriffsblätter

## [1.286.0] - 2026-09-13

### Hinzugefügt
- Erklärungen: Paket 2, Bänder und Frequenzbereiche, 29 Fragen am Begriffsblatt Die Bänder in Deutschland
- Begriffsblatt Bänder: 14 Bänder von 160 m bis 13 cm, Bereichsnamen MF/HF/VHF/UHF, Bänder der Klasse N, primär/sekundär
- Erklärungen: VD706 (primär/sekundär) und VD738 (Bandbreite) mit eigenem Prinzip
- Klasse N: 283 von 571 Fragen erklärt, insgesamt 660 Erklärungen und 8 Begriffsblätter

### Geändert
- `erklaerungen.json`: 631 → 660 Erklärungen, 7 → 8 Begriffsblätter
- Begriffsblatt Bänder: Angaben außerhalb des Katalogs (40 m, 6 m, 2 m in anderen ITU-Regionen) im Feld `quelle` belegt

### Behoben
- Erklärungen Bänder: unbelegte Aussagen zu 7,1 MHz, 21,35 MHz, 438 MHz und 1850 kHz berichtigt
- Erklärungen VD706, VD738, VD741, VD742: falsche bzw. unbelegte Bandbreiten und Rangfolgen entfernt

## [1.285.0] - 2026-09-13

### Hinzugefügt
- Erklärtafel: neue erste Zeile Das Prinzip (Feld `prinzip`), wird zuerst vorgelesen
- Prinzip: im Eintrag oder aus dem Begriffsblatt, eigenes Prinzip im Eintrag hat Vorrang
- Erklärungen: Paket 1, 59 Fragen mit Bildantworten (6 Klasse N, 27 N → E, 26 E → A)
- Begriffsblatt Einen Stromkreis lesen: 9 Zeilen für sieben Schaltbildfragen

### Geändert
- `Index.html`: `erklaerInhalt()` und `erklaerVorlesen()` lösen `prinzip` auf
- `erklaerungen.json`: 572 → 631 Erklärungen, 6 → 7 Begriffsblätter, neues Kopffeld `prinzip_feld`
- Werkzeuge: `bildantworten.py` auch für Fragen ohne Fragenbild, neu `lupe.py` zur Detailvergrößerung
- Erklärungen AD204 und AJ208: Hinweis auf mehrdeutige bzw. unübliche Katalogantwort

### Behoben
- Vorlesen: Blatt-Titel ohne Schlusspunkt lief in die erste Zeile über

## [1.284.0] - 2026-09-13

### Hinzugefügt
- Begriffsblätter: gemeinsame Listen für Fragengruppen, Abschnitt `gruppen` in `erklaerungen.json`
- Begriffsblätter: Leistung (PEP, ERP, EIRP), Q-Gruppen, Wer regelt was, IARU-Bandplan 2 m/70 cm, Abkürzungen, Betriebsarten
- Erklärungen: 175 neue Fragen der Klasse N, jetzt 248 von 571 erklärt
- Fragen-Eintrag: Verweis per `gruppe`, eigene `liste` hat Vorrang vor dem Blatt

### Geändert
- `erklaerungen.json`: Abschnitt `gruppen`, Kopffeld `blaetter`, 397 → 572 Erklärungen
- `Index.html`: `erklaerInhalt()` und `erklaerVorlesen()` lösen Liste, Merksatz und Titel aus dem Blatt auf
- Erklärtafel: langer Inhalt scrollt innerhalb (`.et-buehne`)
- `eintragen.py`: prüft auch die Begriffsblätter

### Behoben
- Bandplan-Blatt: falscher Merksatz zum 70-cm-Band, Relais liegen dort über dem Satellitenbereich
- Vorlesen: Malpunkt in Blättern wurde als mal gesprochen, durch und bzw. Komma ersetzt

## [1.283.0] - 2026-09-13

### Geändert
- Vorlesen: Landeskenner und Rufzeichen werden buchstabiert (z. B. P-Y, C-E und V-E)
- Vorlesen: Bereiche wie DA-DR als D-A bis D-R gesprochen
- Vorlesen: Buchstabieren nur mit fester Landeskennerliste und nur in Fragen zu Kennern, Präfixen und Rufzeichen (25 Fragen)
- Erklärtafel: Buchstabieren auch in den Sätzen zu falschen Antworten

## [1.282.0] - 2026-09-13

### Hinzugefügt
- Erklärungen: Landeskenner der Klasse N (BD301 bis BD318) mit Eselsbrücken
- Erklärtafel: Tabelle Die Kenner (Kenner, Land, Eselsbrücke) und Zeile Zum Merken, beide vorlesbar

### Geändert
- Erklärtafel: Überschrift Erklärung bei Fragen ohne Zeichnung, Zusatz mit Rechenweg nur bei vorhandenem Rechenweg
- Kachel Mit Erklärung: Klasse N 73 statt 55 Fragen, Untertitel Fragen mit Erklärung
- Landeskenner: Zuordnungen gegen 12db.de und 50ohm.de geprüft

## [1.281.0] - 2026-09-12

### Hinzugefügt
- Erklärtafel: Vorlese-Knopf in der Kopfzeile, liest die Abschnitte in Anzeigereihenfolge
- Vorlesen: aktueller Abschnitt gelb hervorgehoben und automatisch in den Blick gerollt
- Vorlesen: Formeln sprechbar über `sprechbar()` (=, ², ·, √, ∥, Tiefzahlen, Zehnerpotenzen)
- Vorlesen: stoppt beim Schließen der Tafel und bei Weiter

### Geändert
- `playTTSQueue()`: optionaler dritter Parameter für den Knopfzustand
- `stopTTS()`: setzt beide Vorleseknöpfe zurück

### Behoben
- `sprechbar()`: Zehnerpotenzen vor einzelnen Hochzahlen erkannt

## [1.280.0] - 2026-09-12

### Hinzugefügt
- Erklärungen: alle 379 Fragen mit Zeichnung (226 E → A, 98 N → E, 55 Klasse N)
- Erklärungen: Im Bild, Der Kniff, 131 Rechenwege und 1083 Sätze zu falschen Antworten
- Erklärungen: 18 Fragen mit Bildantworten beschreiben die Antwortbilder nach Inhalt
- Erklärungen: Blindantworten ohne Rechenweg ausdrücklich gekennzeichnet
- Erklärungen Klasse N: Fachbegriffe und Abkürzungen jeweils mit erklärt

### Behoben
- Zeichnungen: elf als `.svg` benannte PNG-Dateien dokumentiert, Anzeige im Browser nicht betroffen

## [1.279.0] - 2026-09-12

### Geändert
- Erklärung und Notiz: Tafel an Stelle des Antwortkastens statt schwebendem Fenster, ohne Abdunklung
- Tafel: übernimmt die Höhe des Antwortkastens (`offsetHeight`), längerer Text scrollt innerhalb
- Tafel: Schließen per Kreuz, Escape oder erneutem Knopfdruck, Erklärung und Notiz schließen sich gegenseitig
- Notizfeld: beim Anzeigen der Frage immer geschlossen, vorhandene Notiz über Zettel in der Kopfzeile angezeigt
- Formelblatt und Glühbirne: pulsen abwechselnd, je Schlag 620 ms
- Nach falscher Antwort pulst nur die Glühbirne, nach richtiger nichts

### Behoben
- Pulsen: Takt am Ende von `renderQuestion()`, vorher pulste nur das Formelblatt

## [1.278.0] - 2026-09-12

### Hinzugefügt
- Fragenansicht: Fußzeile ausgeblendet, Knopf ⓘ blendet sie am Fensterrand ein (`position: fixed`), Escape blendet aus

### Geändert
- Zoom-Automatik: geht bei zu langen Fragen stufenweise herunter, Wert gilt dann für die ganze Seite
- Zoom-Automatik: zuerst Schriftstufe der Frage, dann Seitenzoom, höchstens drei Stufen
- Zoom-Automatik: Wert je Fenstergröße gemerkt, Zurücksetzen durch festen Wert und zurück auf Automatisch

### Behoben
- Fragenansicht: passt wieder ins Fenster, Schriftstufe misst die Seitenhöhe (`scrollHeight`) statt der Knopfleiste
- Schriftstufe: Nachprüfung nach dem Laden der Zeichnungen, nur verkleinernd

## [1.277.0] - 2026-09-12

### Hinzugefügt
- Erklärung: eigener Knopf mit Glühbirne neben dem Formelblatt, nur bei vorhandener Erklärung, pulst
- Erklärung: eigenes verschiebbares Fenster unten, schließt per Escape, Kreuz oder Klick daneben
- Erklärung: vor der Antwort Im Bild und Der Kniff, danach Rechenweg und Warum die anderen falsch sind
- Erklärung: in allen Modi (Lernmodus, Blättern, Merkliste, Suche, Gruppenraum), nicht im Prüfungssimulator

### Geändert
- Fenster-Mechanik: gemeinsame Funktion für Formelblatt und Erklärung
- Pulsen: Erklärungsknopf 900 ms nach dem Formelblatt und erneut nach falscher Antwort, ohne Ton
- Fragenansicht: kein Scrollen mehr durch den Erklärungskasten

### Behoben
- Erklärung: nach richtiger Antwort kaum auffindbar und erst nach dem Antworten verfügbar
- CHANGELOG: Datum von 1.276.0 auf 12.09.2026 korrigiert

## [1.276.0] - 2026-09-12

### Hinzugefügt
- Erklärungen zu Fragen mit Zeichnung: Im Bild, Der Kniff, Der Weg, Warum die anderen falsch sind
- Erklärungen: zwölf schwere Fragen E → A (AD212, AD321, AD803, AD806, AF107, AG115, AG217, AG422, AI306, AI601, AI610, AI611)
- Erklärungen: Zuordnung über Antworttext statt Position, gewählte falsche Antwort hervorgehoben
- Erklärkasten als `<details>`, nach falscher Antwort aufgeklappt, `erklaerungen.json` optional
- Blättern: Kachel Mit Erklärung für das gewählte Prüfungsziel

### Geändert
- Anzeige Automatisch: Zoomstufe wird schrittweise gesucht (`scrollHeight`), ohne Scrollbalken, unten mind. 14 px frei
- Anzeige Automatisch: Untergrenze 870 px in der Höhenrechnung entfernt

### Behoben
- Anzeige Automatisch: `anzeigeAnwenden()` lief beim Laden nicht, jetzt nach Seitenaufbau und nach Laden der Schriften
- Server: `erklaerungen.json` lieferte 404, jetzt in `PUBLIC_FILES`, `PAKET_DATEIEN` und `ABGLEICH_DATEN`

## [1.275.0] - 2026-09-11

### Hinzugefügt
- Pakete: `.deb` (Debian, Ubuntu, Mint, Raspberry Pi OS), `.rpm` (Fedora, openSUSE, RHEL), ZIP für macOS ab 11
- Pakete: vollständiger Inhalt ohne `npm install`, Abhängigkeit Node.js ab 18
- Pakete: Starter spiegelt das Programm in den Heimatordner, `data/`, `backup/` und Caches bleiben erhalten
- Mac-App unsigniert, Hinweis in `ZUERST-LESEN.txt`
- Build-Skript `pakete_bauen.sh` mit Positivliste

### Geändert
- `Release-Hochladen.bat`: veröffentlicht alle Pakete einer Fassung in einem Release, fremde Fassungen übersprungen
- `Release-Hochladen.bat`: Beschreibung berücksichtigt bereits vorhandene Anhänge
- `Release-Hochladen.bat`: Beschreibung unter der GitHub-Grenze von 125.000 Zeichen, ältere Fassungen als Verweis

### Behoben
- `Hochladen.bat`: Enter bei Rückfrage zählte als Nein, Änderungen blieben liegen, jetzt Enter = Ja
- `Hochladen.bat`: zeigt vor dem Push Commits und Dateien, danach verbliebene lokale Änderungen

## [1.274.0] - 2026-09-11

### Behoben
- Lupe: vergrößert nur die Zeichnung statt des Bildkastens samt weißem Rand (`naturalWidth`/`naturalHeight`)
- Lupe: korrektes Seitenverhältnis bei Antwortbildern und Fragebild

## [1.273.0] - 2026-09-11

### Behoben
- Lupe: SVG ohne `viewBox` skalierte nicht, `viewBox` wird im Speicher ergänzt und als `data:`-URL angezeigt
- Lupe: Ergebnis je Datei gemerkt, Bilder der aktuellen Frage vorgeladen, bei Lesefehler bisheriger Weg

## [1.272.0] - 2026-09-11

### Hinzugefügt
- Abschlussfenster Noch nie geübt: zweiter Knopf Lernbedarf neben Stolpersteinen, jeweils mit aktueller Anzahl
- Abschlussfenster: Hinweiszeile zum Unterschied Stolpersteine/Lernbedarf, leere Listen ausgeblendet

## [1.271.0] - 2026-09-11

### Hinzugefügt
- Belohnungsklang `sounds/level-up.wav`, wenn eine Frage dreimal in Folge richtig beantwortet wurde
- Abschlussfenster nach der Runde Noch nie geübt mit Klang und Knopf Weiter mit Stolpersteinen
- Einstellungen → Nachteilsausgleich → Belohnung: Ton und Fenster einzeln abschaltbar, Probeton beim Einschalten

## [1.270.0] - 2026-09-11

### Geändert
- Formelblatt-Ton: bei jeder Frage mit Formelblattbezug statt einmal je Sitzung
- Einstellungen → Formelblatt: eigener Haken für den Ton, abhängig vom Hinweis, Probeton beim Einschalten

## [1.269.0] - 2026-09-11

### Behoben
- Blättern: Kacheln Rest abarbeiten und Noch nie geübt fehlten bei frischem Prüfungsziel, stehen jetzt immer
- Blättern: Zusatz Derzeit ist das der ganze Katalog, wenn die Menge dem Katalog entspricht

## [1.268.0] - 2026-09-11

### Behoben
- Prüfungssimulator: beide Ankreuzfelder wieder gleich groß (17 × 17 px, `flex:0 0 17px`)

## [1.267.0] - 2026-09-11

### Geändert
- Blättern: Fenster öffnet immer, auch bei N → E und E → A ohne Lesezeichen
- Blättern: Kacheln Rest abarbeiten und Noch nie geübt nur, wenn sie vom ganzen Katalog abweichen

## [1.266.0] - 2026-09-11

### Geändert
- Schließen-Knöpfe: einheitlicher Hover-Effekt in allen Fenstern, Farben aus dem Mode (`--line`, `--ink`) statt Rot
- Schließen-Knöpfe: Form bleibt, gilt u. a. für Auswertung, Stolpersteine, Formelsammlung, Einstellungen und Simulator

## [1.265.0] - 2026-09-11

### Geändert
- Auswertung: feste Fensterhöhe in allen Prüfungszielen, kein Springen beim Zielwechsel
- Auswertung: Spaltenraster füllt die ganze Höhe des Inhaltsbereichs

## [1.264.0] - 2026-09-11

### Hinzugefügt
- Auswertung: Startkasten für neue Prüfungsziele mit Fortschritt und Knöpfen Blättern und Noch nie geübt, ab zehn Antworten aus

### Geändert
- Auswertung: kein Rollbalken, entbehrliche Zeilen werden nach dem Aufbau stufenweise ausgeblendet
- Auswertung: Knopf Alle ansehen immer über beiden Listen
- Auswertung: Balken mit Bestehensgrenze auch ohne 25 Antworten (N → E, E → A)
- Auswertung: Kästen Stolpersteine und Woran es liegt immer sichtbar, mit Platzhaltertext

## [1.263.0] - 2026-09-11

### Hinzugefügt
- Prüfungssimulator: Option Erschwerte Bedingungen, bevorzugt wacklige Fragen
- Erschwerte Bedingungen: Themenverteilung aus normaler Ziehung, innerhalb der Lernziele gewichtet nach `reifeChance()`
- Erschwerte Bedingungen: Aufschlag bei wiederholt gleicher falscher Antwort, etwa dreimal so viele Stolpersteine je Bogen
- Prüfungssimulator: Kopfzeile mit Zusatz erschwert, Anzahl wackliger Fragen je Teil, Einstellung wird gemerkt

## [1.262.0] - 2026-09-11

### Hinzugefügt
- Blättern: vierte Kachel Noch nie geübt, gezählt wie in der Prüfungsreife (ohne CB-Anrechnung)

### Behoben
- Auswertung: doppelter Abstand zwischen den Kästen links entfernt (`gap` 0,7 rem ohne `margin-top`)

## [1.261.0] - 2026-09-11

### Hinzugefügt
- Woran es liegt: Herz zum Merken und Knopf Üben je Zeile, gemeinsame Merkliste mit den Stolpersteinen

### Geändert
- Auswertung: Auffrischung von rechts nach links unter die Tempo-Probe verschoben

## [1.260.0] - 2026-09-11

### Hinzugefügt
- Auswertung: Geraten oder gewusst, Trefferquote schneller Antworten mit Binomialtest bewertet
- Tempo-Probe: Leseschwelle nach Fragenlänge, Fragen mit Formelblatt, Rechner oder Vorlesen ausgenommen
- Lernstand: Zeit und Ergebnis als Paar gespeichert (`amateurfunk_tempo_<Platz>`, letzte 600 Antworten)
- Geraten oder gewusst: Hinweis bei gehäuft gleicher Antwortposition
- Gruppenraum: Kursleiter-Auswertung mit Tabelle Wie geantwortet wurde je Teilnehmer, Namen nur per Schalter
- Server: überträgt Startzeiten für die Zeitmessung im Gruppenraum

### Geändert
- Woran es liegt: Vorschau eine Zeile je Art, Begründung nur im Fenster
- Fenster Alle Stolpersteine und Woran es liegt: gleiche Größe wie die Auswertung

### Behoben
- Woran es liegt: Knopf Alle ansehen fehlte, wenn nichts ausgelassen wurde

## [1.259.0] - 2026-09-11

### Hinzugefügt
- Übungszeit: Tagesansicht der letzten 14 Tage über der Wochenansicht
- Übungszeit: Wochentagsbuchstaben, Fuge vor jedem Montag, Wochenende abgesetzt
- Übungszeit: Tooltip mit Datum und Übungsdauer je Balken

## [1.258.0] - 2026-09-11

### Geändert
- Anleitung: gleiche Fenstergröße wie Einstellungen mit fester Höhe, Inhalt scrollt innen

## [1.257.0] - 2026-09-11

### Hinzugefügt
- Woran es liegt: Knopf Alle ansehen mit vollständiger Liste

### Geändert
- Auswertung rechts: Stolpersteine, Befunde und Auffrischung in eigenen Kästen mit einheitlicher Kopfzeile
- Befund-Block: zwei Zeilen je Art statt bis zu sechzehn

## [1.256.0] - 2026-09-11

### Geändert
- Fenster: einheitlich 62 % Abdunklung ohne Unschärfe, 25 Fenster angepasst
- Vorlesen-Einstellungen und Gruppenraum: Abdunklung von 85 % auf 62 % reduziert
- Formelsammlung und Taschenrechner: Hintergrundverhalten unverändert

## [1.255.0] - 2026-09-11

### Geändert
- Auswertung: Prüfungsreife und Trefferquoten in einer Zeile je Prüfungsteil zusammengeführt
- Auswertung: Lernstand je Teil mit gelernt, Trefferquote und noch nie geübt unter dem Balken
- Auswertung: gemeinsame Zählung mit getrennter Technik (`technik_n`, `technik_e`, `technik_a`)
- Prüfungsreife: Kasten auch ohne Vorhersage sichtbar, mit Hinweis auf fehlende Antworten
- Auswertung: Sonderregel zum Ausblenden der linken Spalte entfernt

## [1.254.0] - 2026-09-11

### Hinzugefügt
- Übungszeit: eigener Knopf mit Uhr in der Kopfzeile neben den Einstellungen, eigenes Fenster

### Geändert
- Auswertung: Trefferquoten-Tabelle in eigener Kachel links unter der Prüfungsreife
- Auswertung: linke Spalte nie mehr leer, Ausblenden entfällt
- Übungszeit: aus der Auswertung entfernt, ohne doppelte Überschrift, Hinweistext bei fehlenden Daten

## [1.253.0] - 2026-09-10

### Behoben
- Formelblatt: 43 weitere Fragen mit Formelblatt-Knopf, u. a. Bandgrenzen VD709 bis VD723
- Formelblatt: Blatt Seite für Seite zugeordnet (Rufzeichen, Zusätze, Peilsender, EIRP, Wellenlänge)
- Formelblatt: fünf Seitentitel präzisiert
- `formelhilfe.json`: 492 → 535 Zuordnungen, Knopf bei Klasse N 114, N → E 139, E → A 282 Fragen

## [1.252.0] - 2026-09-10

### Behoben
- Formelblatt: zwölf Fragen ohne Knopf zugeordnet (Seite 4 und 5, u. a. VD724, VD738 bis VD742)
- Formelblatt: sieben 70-cm-Fragen (BC206 bis BC222) zeigen auf den 70-cm-Bandplan (Seite 12) statt auf den 2-m-Plan
- Formelblatt: Bandplan-Stellen korrekt benannt (2 m Seite 11, 70 cm Seite 12)
- Formelblatt: acht Seitentitel an das PDF angeglichen
- `formelhilfe.json`: 480 → 492 Zuordnungen

## [1.251.0] - 2026-09-10

### Geändert
- Formelsammlung: Hintergrund nur noch leicht abgedunkelt (14 % statt 72 % mit Unschärfe), Frage bleibt lesbar
- Formelsammlung: Fenster am Kopf verschiebbar, öffnet beim nächsten Mal wieder zentriert
- Formelsammlung: Verschieben per `transform` unter Berücksichtigung des Anzeigefaktors, Kopf bleibt immer greifbar
- Formelsammlung: Klick daneben schließt weiterhin, Klick auf den Kopf nicht

## [1.250.0] - 2026-09-10

### Geändert
- Zeitauswertung: tatsächliche Vorlesedauer wird gemessen und von der Bearbeitungszeit einer Frage abgezogen
- Zeitauswertung: Vorlesen als Hilfsmittel vermerkt wie Formelblatt und Rechner, Marken vorgelesen/nachgeschlagen/mit Hilfsmittel
- Zeitauswertung: auffällige Fragen mit Vorlesen nicht mehr als langsam, sondern als gute Gewohnheit eingestuft
- Vorlesen: Vorgänge unter 1,5 s (z. B. ohne eingerichtete Stimme) gelten nicht als vorgelesen
- Übungszeit: unverändert, Vorlesezeit zählt dort weiter als Übung

## [1.249.0] - 2026-09-10

### Geändert
- Fragebild: steht im grauen Fragenkasten unter dem Fragetext statt darüber, gilt für alle Fragen mit Bild
- Lupe: Vergrößerungsfaktor von 2,2 auf 1,6, Fensteranteil von 76 auf 62 % gesenkt, Frage und Nachbarbilder bleiben sichtbar
- Lupe: kleine Fragebilder weiter über feste Zielgröße etwa dreifach vergrößert
- Große Anzeige (1920×1080, 120 %): Antwortbilder bewusst klein gehalten, um Rollbalken zu vermeiden

## [1.248.0] - 2026-09-10

### Behoben
- Fragebild: fehlte bei 18 Fragen mit zusätzlichen Antwortbildern (u. a. AB404–AB407, AC405, AC406, NE206–NE208, ED304)
- Fragebild: Suche schließt Antwortbilder aus, kein doppeltes Bild bei NB401, NB702, NB703, NC404, NI103, NI104
- Bildgröße: Berechnung wartet auch auf das Fragebild, Knopfleiste bleibt sichtbar
- Bildgröße: Fußzeile zählt bei der Überlaufprüfung mit; ist das Ziel unerreichbar, zählt nur die sichtbare Knopfleiste
- Fragebild: bei zusätzlichen Antwortbildern engere Höhengrenze, große Ansicht über die Lupe

## [1.247.0] - 2026-09-10

### Behoben
- Lupe: vergrößert Antwortbilder wieder ohne Nachteilsausgleich (Zielgröße lag unter der Ausgangsgröße)
- Lupe: Zielgröße wächst mit der Bildgröße mit (mindestens 2,2-fach)
- Lupe: getrennte Fensteranteile für Breite und Höhe, flache Schaltbilder nutzen die verfügbare Breite
- Lupe: Fragebilder unverändert (Faktor 2,55), ungewöhnlich große Fragebilder werden jetzt ebenfalls vergrößert

## [1.246.0] - 2026-09-10

### Behoben
- Fragenansicht: kein Strecken der Seite mehr beim Laden einer Frage in langen Runden (z. B. 716 Fragen)
- Fortschrittsspalte: Höhengrenze im Stilblatt, greift schon beim ersten Bildaufbau ohne JavaScript
- Fortschrittsspalte: Höhenmessung ohne Flex-Streckung, ein Schritt statt bis zu 75 Bildaufbauten
- Fortschrittsspalte: exakt so hoch wie die Frage, Knopfleiste in allen geprüften Fenstergrößen sichtbar

## [1.245.0] - 2026-09-10

### Hinzugefügt
- Bildfragen: Seitenverhältnisse geladener Bilder werden gespeichert (auch über Neustart), Höhe steht beim erneuten Anzeigen sofort
- Bildfragen: Bilder der nächsten Frage werden im Hintergrund vorgeladen

### Behoben
- Seitenaufbau: kein kurzes Strecken mehr durch geschätztes Seitenverhältnis, Größe erst nach dem Laden der Bilder
- Bildantworten: nutzen den freien Platz bis zur Kastenbreite, Rücknahme nur bis die Knopfleiste im Fenster steht
- Bildantworten: größer als zuvor, z. B. 1440×930 von 120 auf 153 px, 1920×1080 von 163 auf 188 px

## [1.244.0] - 2026-09-10

### Geändert
- Vorlesen: Bildantworten ohne das Wort Bild, nur noch Antwort A usw. (auch Beschriftung für Vorleseprogramme)
- Vorlesen: 2,6 s Pause nach jeder Bildantwort, Antwort bleibt dabei hervorgehoben

### Behoben
- Bildantworten: Größe wird nach dem Laden jedes Bildes neu berechnet, Knopfleiste ohne Rollen erreichbar
- Bildantworten: Regelung einheitlich nach der Knopfleiste, Untergrenze ist die Ausgangsgröße
- Auswertung: rechte Seite nutzt die volle Breite, wenn die Prüfungsreife links leer bleibt

## [1.243.1] - 2026-09-10

### Behoben
- Bildantworten: Größenbremse richtet sich nach Sichtbarkeit der Knopfleiste statt nach dem Zustand vorher
- Bildantworten: mehr Reserve (28 statt 14 px Abstand zur Leiste, 90 statt 94 % der errechneten Höhe)
- Bildantworten: bei unerreichbarem Ziel (z. B. Anzeige 120 %) Regelung nach Container-Lücke statt Minimalgröße

## [1.243.0] - 2026-09-10

### Geändert
- Bildantworten: skalieren mit dem freien Platz, z. B. NB703 von 81 auf 159 px Höhe, Kastenbreite 419 statt 156 px genutzt
- Bildantworten: Höhe aus Lücke bis Ende Fragencontainer berechnet, Grenzen 90 bis 300 px, Bremse gegen Überstand
- Bildantworten: klein deklarierte SVG-Dateien ohne viewBox werden auf die errechnete Größe gezogen, bleiben scharf

## [1.242.0] - 2026-09-10

### Hinzugefügt
- Formelblatt-Knopf: pulst dreimal bei Fragen mit Stelle im Formelblatt, einmal je Sitzung zusätzlich kurzer Zweiklang
- Formelblatt-Knopf: bei `prefers-reduced-motion` stehender Schein, kein erneutes Pulsen beim Neuzeichnen derselben Frage
- Einstellungen: Hinweis abschaltbar unter Vorlesen → Formelblatt (Standard an), Ton wird erzeugt statt als Datei geliefert
- `_Formelblatt-Analyse.md`: Auswertung über alle drei Kataloge, 470 von 1750 Fragen im Formelblatt lösbar

### Geändert
- Formelblatt-Analyse: Berechnung von Schaltungen gilt als lösbar, wenn die Formel im Blatt steht

## [1.241.0] - 2026-09-10

### Hinzugefügt
- Zeitauswertung: Öffnen von Formelblatt und Rechner wird je Frage vermerkt (`fb`, `tr`)

### Geändert
- Auswertung: richtig, aber langsam aufgeteilt, mit Nachschlagen grün als gute Gewohnheit, ohne Hilfsmittel neutral blau
- Auswertung: Zusammenfassung zählt alle Fragen mit genutztem Hilfsmittel
- Auswertung: Schlusszeile und Einleitung neu, längere Bearbeitungszeit nicht mehr als Risiko gewertet
- Formelhilfe: 114 der 571 Fragen der Klasse N mit Stelle im Formelblatt (zuvor fälschlich 534 angegeben)

## [1.240.0] - 2026-09-10

### Hinzugefügt
- Auswertung: Abschnitt Woran es liegt mit drei Befunden: festsitzender Irrtum, geraten, richtig aber langsam
- Auswertung: festsitzender Irrtum nennt Buchstaben und vollen Text der wiederholt gewählten Antwort
- Auswertung: langsam ab gut doppeltem eigenem Median; ohne Befund Meldung erst ab 15 gemessenen Fragen
- Fragenansicht: Vorsatz-Hinweis bei falscher Antwort mit gleicher Zahl und anderem Vorsatz (z. B. kV statt mV)

### Behoben
- Vorsatzerkennung: vergleicht den Zahlenwert statt der Ziffernfolge
- Auswertung: Antworttext nicht mehr nach 60 Zeichen abgeschnitten

## [1.239.1] - 2026-09-10

### Behoben
- Zeitkachel: übernimmt den Farbton der Kennzahl-Kästchen im jeweiligen Farbstil (`--zeit-grund`, `--zeit-rand`)
- Zeitkachel: Wochenzahl in `#0a6b7a`, Kontrast mindestens 4,67:1 in allen fünf Farbstilen
- Übungsverlauf: Woche ohne Übung wieder als grauer 2-px-Strich sichtbar

## [1.239.0] - 2026-09-10

### Hinzugefügt
- Auswertung: Gesamtübungszeit mit Zeitraum (Anzahl Tage) unter der Wochenzeit
- Auswertung: Kasten Deine Übungszeit mit Verlauf der letzten acht Wochen, Gesamtzeit, Übungstagen, Tagesschnitt, längstem Tag
- Übungsverlauf: laufende Woche als jetzt und läuft noch gekennzeichnet

### Geändert
- Zeitkachel: in der Seitenleiste untereinander statt zweispaltig
- Zeitkachel: Vorwoche als absolute Zeit statt Differenz
- Zeitkachel: noch nichts statt 0 s, solange in der Woche nicht geübt wurde

### Behoben
- Zeitkachel: Kontrast der Wochenzahl erhöht (`#0a7a8b`, 4,63:1), Verlaufssäulen dunkler (`#a3c8d0`)

## [1.238.0] - 2026-09-10

### Hinzugefügt
- Übungszeit: Erfassung je Tag, Anzeige der Wochenzeit mit heute und Vorwoche in der Auswertung
- Übungszeit: zählt nur bei laufender Runde, Fenster im Vordergrund und Klick oder Tastendruck innerhalb von 90 s
- Übungszeit: Tag nach lokaler Uhrzeit statt Weltzeit, Woche beginnt Montag
- Diagnose: je Frage die letzten zehn Versuche mit gewählter falscher Antwort und Bearbeitungszeit gespeichert
- Diagnose: Zeit einer Frage mit Unterbrechung wird verworfen
- Speicher: `amateurfunk_diagnose_<platz>`, `amateurfunk_uebungszeit_<platz>`, mit Reset, Benutzerwechsel und `/api/userdata`

## [1.237.0] - 2026-09-09

### Geändert
- Fragenansicht: Nummer links und Knöpfe rechts in eigener Kopfzeile, Fragetext darunter über die volle Breite
- Fragennummer: außerhalb des Fragetexts, weißes Feld mit Monoschrift auch außerhalb des DARC-Stils (dunkel: dunkelblau)

## [1.236.0] - 2026-09-09

### Geändert
- Fragenansicht: Fragetext umfließt die Knopfreihe (`float` statt Flex-Spalten), Textbreite z. B. 540 → 888 px
- Fragenansicht: unter 900 px Fensterbreite Knöpfe oben, Text darunter

## [1.235.0] - 2026-09-09

### Hinzugefügt
- Notizen: eigene Notiz je Frage über Notizzettel-Knopf neben Haken und Herz, farbig nur bei vorhandener Notiz
- Notizen: Eingabefeld unter den Antworten, Speichern 2 s nach der letzten Eingabe und beim Verlassen, leere Notizen gelöscht
- Notizen: Liste Alle Notizen mit Fragennummer, Fragetext und Sprung zur Frage
- Notizen: auf dem Blatt Vor der Prüfung unter der richtigen Antwort
- Notizen: je Benutzer in `amateurfunk_notizen_<Platz>`, bleibt beim Cache-Leeren erhalten, im Gruppenraum privat

### Behoben
- Notizen: Zuordnung über `data-qid` am Feld, keine Übertragung auf die nächste Frage beim Blättern

## [1.234.3] - 2026-09-09

### Geändert
- Programmsymbol: vollständige Tafel mit Schriftzug ab 48 statt ab 128 px, unter 48 px nur die Zahl 55

## [1.234.2] - 2026-09-09

### Behoben
- Programmsymbol: `icon.ico` aus `.gitignore` entfernt, Updates liefern das neue Symbol jetzt aus
- Paket: `icon.ico`, `favicon.ico` und `icon.png` in `PAKET_DATEIEN` aufgenommen

## [1.234.1] - 2026-09-09

### Hinzugefügt
- `Zeichen-Auffrischen.bat`: frischt Verknüpfungen per Doppelklick sofort auf, mit Ausgabe der Änderungen

### Behoben
- Update-Balken: Ansehen öffnet Einstellungen → Update statt der Anleitung (Aufruf einer nicht vorhandenen Funktion)
- Update-Balken: irreführender Rückfall im `catch` entfernt, Fehler erscheint in der Konsole
- Code: alle 192 Funktionsaufrufe aus `onclick`/`onchange` gegen vorhandene Definitionen geprüft
- Windows-Verknüpfungen: Symbol ausdrücklich auf `icon.ico` im Ordner der Verknüpfung gesetzt, `SHChangeNotify` zum Neuzeichnen
- Verknüpfungen: Auffrischen meldet alten und neuen Symbolpfad je Verknüpfung

## [1.234.0] - 2026-09-09

### Hinzugefügt
- Programmsymbol: automatisches Auffrischen der Verknüpfungen unter Windows, Linux und macOS (`verknuepfung_auffrischen.js`)
- Windows: `.lnk` neu gespeichert und `ie4uinit.exe -show`, Suche auf Desktop (auch OneDrive) und im Startmenü
- Linux: `.desktop` neu geschrieben, `update-desktop-database`, `gtk-update-icon-cache` und `gio set … trusted`
- `zeichen_bauen.py`: erzeugt `icon.icns` selbst, sieben Größen von 64 bis 1024
- Auffrischen nach Update, beim Start bei neuerem Symbol (`data/zeichen_stand.json`) und bei der Installation
- Auffrischen ändert nur vorhandene Verknüpfungen, legt nichts an und löscht nichts

### Behoben
- macOS: von `installieren.sh` angelegte `.app` erhält `icon.icns` und `CFBundleIconFile`, ältere Bündel werden nachgetragen

## [1.233.0] - 2026-09-09

### Hinzugefügt
- Benutzerplätze: Zurücksetzen-Knopf je Platz, löscht den Lernstand (Verlauf, Fehler, Lernbedarf, Merkliste, Diplome u. a.)
- Benutzerplätze: Name, Prüfungsziel und Einstellungen bleiben beim Zurücksetzen erhalten, ✕ entfernt weiterhin nur den Namen
- Benutzerplätze: Rückfrage im Trainer-Dialog mit Liste der betroffenen Daten, Knopf nur bei Plätzen mit Daten
- Benutzerplätze: `examHistory` des Platzes wird geleert, Anzeigen des aktiven Platzes sofort aktualisiert

## [1.232.0] - 2026-09-09

### Geändert
- Fragenansicht: Schriftgröße in drei Stufen bis 24 px, je Frage die größte passende Stufe
- Fragenansicht: Maßstab ist die Unterkante der Knopfleiste im Fenster, neue Entscheidung bei Änderung der Fenstergröße
- Fragenansicht: Stufenwahl in einem Durchgang ohne sichtbares Springen der Schrift

## [1.231.5] - 2026-09-09

### Behoben
- Haken und Herz: Erklärung beim Überfahren wieder da (`title` für die Anzeige, `data-tooltip` fürs Vorlesen)
- Haken und Herz: Text beim Überfahren wechselt mit dem Zustand
- Taschenrechner und Formelblatt: erstmals Erklärung beim Überfahren, damit alle sechs Knöpfe über der Frage beschriftet

## [1.231.4] - 2026-09-09

### Behoben
- Haken und Herz: Knöpfe wieder 36 px groß, nur Symbol ohne Wortbeschriftung
- Haken und Herz: Hinweiskasten benennt die Funktion (Herz = Merkliste, Haken = Gelernt), grau im Aus-Zustand bleibt

## [1.231.3] - 2026-09-09

### Behoben
- Merkliste: Merken meldet immer das Ergebnis, im Fehlerfall mit Grund
- Merkliste: Gegenprobe nach dem Speichern vergleicht die ganze Liste mit der Ablage
- Merkliste: stille `catch`-Blöcke in `saveFavorites()` und `toggleFavoriteCurrent()` ersetzt, Ausgabe in der Konsole (F12)

## [1.231.2] - 2026-09-09

### Geändert
- Hauptansicht: Knopf Merkliste wieder entfernt, Zugriff über das Herz in der Kopfzeile
- Merkliste: Hinweis auf gemerkte Fragen außerhalb des Prüfungsziels bleibt

## [1.231.1] - 2026-09-09

### Behoben
- Haken und Herz: im Aus-Zustand grau, Farbe nur im gesetzten Zustand
- Haken und Herz: Unterscheidung über die Beschriftung Gelernt und Merken/Gemerkt statt über den Farbton

## [1.231.0] - 2026-09-09

### Geändert
- Haken und Herz: Beschriftung Gelernt (grün) und Merken/Gemerkt (rot), unter 1200 px Fensterbreite nur Symbol
- Haken und Herz: Einblendung für zwei Sekunden nach jedem Klick mit Fragennummer und Stand der Merkliste
- Haken und Herz: Zustand über CSS-Klasse statt einzelner `style`-Zuweisungen

## [1.230.1] - 2026-09-09

### Behoben
- Haken und Herz: Farbe auch im Aus-Zustand (Haken grün, Herz rot), gesetzt = gefüllte Fläche
- Haken und Herz: Hinweiskasten des Trainers (`data-tooltip`) statt `title`, Haken verweist auf das Herz als Merkliste

## [1.230.0] - 2026-09-09

### Hinzugefügt
- Hauptansicht: Knopf Merkliste mit Anzahl zwischen Lernbedarf und Auffrischen

### Geändert
- Merkliste: Kopfzeile nennt die Anzahl gemerkter Fragen außerhalb des gewählten Prüfungsziels

## [1.229.3] - 2026-09-09

### Behoben
- Hauptansicht: im Vollbild keine leere Fläche links und kein überlanger Verlauf rechts mehr
- Karte: Mindesthöhe in Fensterhöhe nur noch während einer Runde (Klasse `runde-laeuft` über `updateVisibility()`)

## [1.229.2] - 2026-09-09

### Behoben
- Fragenansicht: kein Zucken der Seite beim Weiterblättern
- Layout: `scrollbar-gutter: stable` verhindert Rückkopplung durch ein- und ausblendende Rollleiste
- Verlaufsspalte: setzt eigenen Rollstand statt `scrollIntoView`, das Fenster rollt nicht mehr mit

## [1.229.1] - 2026-09-09

### Geändert
- Fragetext: 19,8 statt 20,8 px, Knopfleiste auch bei der längsten Frage (VD707) ohne Rollen erreichbar

### Behoben
- Antworttext: wächst mit (`.option-text` erbt die Schriftgröße statt fester 0,9 rem), 19,5 statt 14,4 px
- Bildantworten: `.option-grid .option-text` erbt ebenfalls die Schriftgröße

## [1.229.0] - 2026-09-09

### Geändert
- Fragenansicht: Fragetext 20,8 px, Antworttext 20,5 px (vorher 19,5 und 17,9 px)
- Längste Frage (VD707): Knopfleiste bleibt sichtbar, nur die Fußzeile liegt unter dem Rand

## [1.228.0] - 2026-09-09

### Geändert
- Antwortfelder: nutzen den freien Raum unter der Frage, Knopfleiste bleibt an derselben Stelle (z. B. 44 → 94 px)
- Layout: Flex-Kette `#questionContainer` → `.main-layout` → `.question-area` → `.options`, ohne `align-items: flex-start`
- Antwortfelder: wachsen einzeln, behalten ihre natürliche Grundhöhe, nichts wird abgeschnitten

## [1.227.0] - 2026-09-09

### Geändert
- Fragenansicht: Frage und Antworten rund 20 % größer (Fragetext 19,5 px, Antworten 17,9 px, Feldhöhe 44 px)
- Fragenansicht: Feldabstand 10 px, Fragennummer 14,7 px
- Schmale Fenster bis 1024 px: 17,3 und 16,0 px Schrift, 40 px Feldhöhe
- Stilblatt: Größenregeln hinter die Regeln des DARC-Stils verschoben, damit sie greifen

## [1.226.3] - 2026-09-09

### Geändert
- Wortmarke: kräftigeres Türkis `#0a9cb0` (3,3:1 bei großer Schrift)
- Wortmarke: in schmalen Fenstern dunklerer Ton für ausreichenden Kontrast, dunkle Fassung weiter `#35dff0`

## [1.226.2] - 2026-09-09

### Geändert
- Programmsymbol: 55 in Weiß statt Edelstahl-Verlauf, türkiser Schein bleibt
- Programmsymbol: S-Meter-Skala unter der Zahl
- Programmsymbol: Wellenausschläge begrenzt, obere Gruppe nach unten gerückt; nur Bilddateien und `zeichen_bauen.py`

## [1.226.1] - 2026-09-09

### Behoben
- Programmsymbol: dunkle Stufe im Edelstahl-Verlauf von 47 auf 62 % verschoben, kein scheinbarer Strich durch die 55
- Programmsymbol: nur Bilddateien (`icon-512.png`, `icon.ico`, `favicon.ico` u. a.) und `zeichen_bauen.py` geändert

## [1.226.0] - 2026-09-09

### Hinzugefügt
- `icon-512-maskierbar.png`: Symbol für den Android-Startbildschirm, randlos mit Zahl
- `zeichen_bauen.py`: Skript zum Erzeugen des Programmsymbols wird mitgeliefert

### Geändert
- Programmsymbol: neu gestaltet mit Wellenlinien, Türkis auf dunklem Grund und der 55 in der Mitte
- Programmsymbol: 55 in poliertem Edelstahl-Look
- Programmsymbol: drei Fassungen (ab 128 px vollständig, 48 bis 96 px Wellen und Zahl, bis 32 px nur Zahl)
- Wortmarke: Farbe des Programmsymbols (`--tuerkis`, `#0a7a8b`, dunkle Fassung `#35dff0`)
- Service Worker: Cache heißt `afu-trainer-v2`, alte Symbole werden verworfen
- `Server.js`: liefert neue Bilddatei aus, Neustart erforderlich

## [1.225.0] - 2026-09-09

### Geändert
- Lernkacheln: drei Kacheln in einer Reihe, unter 1150 px untereinander in voller Breite
- Lösungsweg-Kachel: Ω-Symbol statt Wurzelzeichen, Beschriftung 50Ω · Lösungsweg
- 50-Ohm-Kachel: Beschriftung 50Ω statt 50 Ohm
- Herkunftszeile: 50ohm.de (DARC) einmal mittig unter beiden DARC-Kacheln (Spalten 1fr 2fr)
- Lernkacheln: ohne Lösungsweg unverändert (zwei halbe oder eine volle Breite)

## [1.224.0] - 2026-09-09

### Geändert
- Fragenansicht: Knopfleiste bei jeder Frage auf gleicher Höhe, Karte mindestens fensterhoch
- Layout: Restplatz über `.card` → `.app-layout` → `.main-col` → `#questionContainer`, längerer Inhalt scrollt wie bisher

## [1.223.0] - 2026-09-09

### Geändert
- Lösungswege: Server lädt die 50ohm.de-Zuordnung im Hintergrund, wenn sie fehlt oder älter als 30 Tage ist
- Lösungswege: Abruf acht Sekunden nach dem Start, Fehler nur im Log, ohne Netz voll funktionsfähig
- Lösungswege: Browser prüft zwölf Sekunden nach dem Laden erneut, Knopf unter Wartung bleibt
- README: Angaben zum Internetzugriff um den automatischen Abruf ergänzt

### Behoben
- Server: Route `/api/50ohm-index-holen` aus dem Socket-Handler auf die oberste Ebene verschoben, kein Not found mehr

## [1.222.3] - 2026-09-09

### Behoben
- Lösungswege: Serverantwort erst als Text gelesen, keine irreführende JSON-Fehlermeldung mehr
- Lösungswege: bei 404 vom eigenen Server Hinweis auf kompletten Neustart des Trainers

## [1.222.2] - 2026-09-09

### Behoben
- Wartung und README: falsche Angabe entfernt, Lösungswege gebe es nur für Klasse A (z. B. NB505 vorhanden)
- Wartung: Hinweis, dass nicht jede Frage einen Lösungsweg hat, genaue Zahl nach dem Abruf

## [1.222.1] - 2026-09-09

### Geändert
- Wartung: zeigt die Anzahl der Lösungswege für das eingestellte Prüfungsziel, mit Hinweis wenn keine vorhanden

## [1.222.0] - 2026-09-09

### Hinzugefügt
- Lösungswege: Verweis auf den gerechneten Lösungsweg bei 50ohm.de (`50ohm.de/<Nummer>.html`) für Fragen, die einen haben
- Lösungswege: Zuordnung über `question_index.json` von 50ohm.de (Kapitel, Abschnitt, `has_solution`)
- Lehrgang: Verweis führt auf den genauen Abschnitt in der Ausgabe passend zum Prüfungsziel
- Wartung: Abruf der Zuordnung unter Einstellungen → Wartung → Lehrgang des DARC, nur auf Klick (ca. 200 KB)
- Lösungswege: nur gültige Fragennummern übernommen, Datei wird aus dem Gruppenraum mitgegeben
- Lösungswege: ohne Zuordnungsdatei Kapitelverweis wie bisher, keine Lösungswege

## [1.221.1] - 2026-09-09

### Behoben
- Stolpersteine: Fragetext in der Auswertung vollständig statt nach 88 Zeichen abgeschnitten

## [1.221.0] - 2026-09-09

### Hinzugefügt
- Stolpersteine: Markieren per Herz über die Merkliste, markierte Zeilen rosa hinterlegt
- Stolpersteine: Anzahl markierter Einträge und Knopf zum Üben genau dieser Fragen
- Stolpersteine: beim Umschalten wird nur die betroffene Zeile aktualisiert, kein Springen der Liste

### Behoben
- Stolpersteine: Herz immer gefüllt (`fas`), Zustand über Farbe grau oder rot statt umrandeter Variante

## [1.220.1] - 2026-09-09

### Geändert
- Auswertung: Fenster heißt nur noch Auswertung statt Auswertung & Sicherung
- Statistik-Knopf: Tooltip und Vorlesetext nennen den tatsächlichen Inhalt und den Ort der Sicherung

## [1.220.0] - 2026-09-09

### Hinzugefügt
- Statistik: Bestehensprognose als x von 10 Prüfungen, per Simulation (2000 Durchläufe, 25 Fragen je Teil ohne Zurücklegen)
- Prognose: bestanden nur, wenn jeder Prüfungsteil mindestens 19 Punkte erreicht
- Prognose-Balken: Farbe nach Wert von Rot über Gelb nach Grün (HSL), Beschriftung dunkler für bessere Lesbarkeit
- Prognose: bei fehlenden Antworten Hinweis auf den fehlenden Prüfungsteil statt Gesamtaussage
- Stolpersteine: Gesamtansicht mit vollem Fragetext, richtiger Antwort, Prüfungsteil und Zahl der Fehlversuche
- Stolpersteine: Üben je Frage und die 30 hartnäckigsten am Stück; wieder sichere Fragen grün markiert am Listenende

### Geändert
- Statistikfenster: Lernstand sichern entfernt, weiterhin in Hauptansicht und Einstellungen verfügbar
- Lernstand sichern: Bestätigung als Fenster, wenn kein Hinweisfeld vorhanden ist

## [1.219.0] - 2026-09-09

### Geändert
- Einstellungen: Fenster in allen Reitern gleich hoch (83 % der Fensterhöhe), kein Springen beim Reiterwechsel
- Einstellungen: Scrollen nur im rechten Blatt, Reiterspalte bleibt fest; Mindesthöhe von 380 px entfallen

## [1.218.0] - 2026-09-09

### Geändert
- Merkblatt umbenannt in Vor der Prüfung

### Behoben
- Vor der Prüfung: Bildfragen zeigen das Bild der richtigen Antwort (bis 88 × 56 mm, weiß hinterlegt)
- Vor der Prüfung: Fragebild und Antwortbild werden nicht doppelt gedruckt

## [1.217.0] - 2026-09-09

### Hinzugefügt
- Benutzer: bis zu zehn Lernende statt drei, Verwaltung unter Einstellungen → Benutzer
- Benutzerauswahl: Hauptansicht listet nur angelegte Plätze
- Benutzer: eigenes Prüfungsziel je Platz, Fragenkatalog wechselt beim Benutzerwechsel mit
- Benutzer: Löschen des Namens behält den Lernstand, erneuter Eintrag desselben Namens stellt ihn wieder her
- Merkblatt: Kopf Wo du stehst mit Trefferquote je Prüfungsteil, wackligen und nie geübten Fragen sowie schwächstem Teil
- Gruppenraum: Kursauswertung für später sichern (im Browser des Gastgebers), Übersicht unter Einstellungen → Kursauswertung
- Kursauswertung: Beamer-Ansicht mit schrittweisem Aufdecken von Mehrheitsantwort und Lösung, ohne Namen
- Beamer-Ansicht: Steuerung per Leertaste, Pfeiltasten und Esc, Schriftgröße passt sich der Fragelänge an

### Geändert
- Merkblatt: Titel Dein persönliches Merkblatt, verschoben nach Einstellungen → Merkblatt
- Benutzerliste zentral an einer Stelle im Code statt an 17 Stellen; Sichern und Zurücksetzen erfassen alle Plätze

## [1.216.0] - 2026-09-09

### Hinzugefügt
- Gruppenraum: Kursleiter-Auswertung mit falsch beantworteten Fragen und Fehlerquote je Prüfungsteil
- Kursleiter-Auswertung: gemeinsamer Irrtum (meistgewählte falsche Antwort) neben der richtigen Antwort
- Kursleiter-Auswertung: Vorschlag für den nächsten Abend (Fragen mit mindestens zwei Fehlern) und Ausdruck
- Kursleiter-Auswertung: Namen standardmäßig ausgeblendet und zuschaltbar; nur für Gastgeber, serverseitig geprüft
- Statistik: Merkblatt zum Ausdrucken mit Wackelkandidaten und nur der richtigen Antwort, Auswahl von Anzahl und Prüfungsteil
- Merkblatt: sicher gemeisterte Fragen ausgeschlossen, verbleibende Tage bis zum Prüfungstermin im Kopf

### Behoben
- Gruppenraum: automatische Vorbelegungen und F9/F10-Meldungen gekennzeichnet (`art`, Weißliste), nicht in Auswertung gezählt

## [1.215.0] - 2026-09-07

### Hinzugefügt
- Plattformen: Unterstützung für Windows, Linux und macOS
- `programme_holen.js`: lädt Piper und Tunnelprogramm passend zu System und Prozessor (Einstellungen → Wartung → Hilfsprogramme)
- Hilfsprogramme: Download nur von GitHub, Prüfung jeder Umleitung, Größenlimit, Zwischendatei, Entpacken mit System-`tar`
- `installieren.sh`: Ein-Befehl-Installation für Linux und macOS inkl. Node.js, git, Abhängigkeiten und Hilfsprogrammen
- Installation: Verknüpfung auf dem Desktop (Linux `.desktop` inkl. Anwendungsmenü, macOS `.app`)
- `installieren.sh`: erneuter Aufruf aktualisiert per `git pull`, `data/` bleibt unberührt
- `installieren.sh`: Schalter `AFU_ZIEL` für Zielordner und `AFU_OHNE_HILFSPROGRAMME` zum Auslassen der Downloads
- `programme_holen.js`: Aufruf per Konsole (`node programme_holen.js alles`)
- Dokumentation: `INSTALLATION.md` mit beiden Installationswegen und Fehlerhilfe

### Behoben
- Linux/macOS: verwaiste Tunnelprozesse (Quick Tunnel) werden beim Start beendet, eigene benannte Tunnel bleiben unberührt

## [1.214.0] - 2026-09-07

### Hinzugefügt
- `START.sh` und `STOP.sh` für Linux und macOS, im ZIP-Paket enthalten
- `STOP.sh`: beendet nur den Trainer aus dem eigenen Ordner

### Behoben
- Linux/macOS: Piper wird gefunden (Name ohne `.exe`, Unterordner, Systempfad, Python-Modul über `python3`)
- Piper: Fehlermeldung außerhalb von Windows mit passenden Hinweisen statt DLL/Visual C++
- Vorlesen: Hinweis unterscheidet fehlende Stimmen und fehlendes Programm (`/api/tts-voices`)

## [1.213.0] - 2026-09-07

### Hinzugefügt
- Antwort zurücknehmen per Knopf oder Strg+Z (Lernen, Prüfungssimulator, Gruppenraum)
- Zurücknehmen: stellt Fehlerliste, Lernbedarf, Lernfortschritt und Zähler aus Sicherung wieder her, nur für die offene Frage
- Nachteilsausgleich: gesprochene Erklärung (kurz und ausführlich) für alle 17 Bedienelemente

### Behoben
- Zurücknehmen: Knopf lässt sich ausblenden (eigene CSS-Klasse mit `!important`)

## [1.212.0] - 2026-09-07

### Geändert
- Reiter Nachteilsausgleich: Symbol durchgestrichenes Auge (Font Awesome `eye-low-vision`)

## [1.211.0] - 2026-09-07

### Hinzugefügt
- Nachteilsausgleich: automatisch weiterblättern nach 2 bis 12 Sekunden (Lernen, Prüfungssimulator, Gruppenraum)
- Automatisch weiter: wartet auf das Vorlesen, Countdown im Knopf, hält bei letzter Frage und bei jeder Bedienung an
- Nachteilsausgleich: stärkere Bildvergrößerung in vier Stufen, bis 92 % des Fensters

### Behoben
- Einstellungen: Reitersymbol steht neben dem Text statt darüber, Reiterspalte 210 px breit
- Einstellungen: Fenster breiter (1040 px) und flacher (83 % der Fensterhöhe)

## [1.210.0] - 2026-09-07

### Hinzugefügt
- Nachteilsausgleich: verlängerte Prüfungszeit zuschaltbar, Faktor +25 %, ein Drittel (45 → 60 min), +50 % oder doppelt
- Prüfungszeit: zentrale Berechnung (`pruefZeit()`) für Übersicht, Kacheln, Simulatoren und Ausdruck, Kennzeichnung mit +
- Verlängerte Prüfungszeit: Hinweis auf Amtsblatt-Verfügung 29/2024 der BNetzA, Einstellung gilt je Rechner

### Geändert
- Reiter Vorlesen umbenannt in Nachteilsausgleich, Tastaturbedienung aus Allgemein dorthin verschoben

## [1.209.0] - 2026-09-07

### Hinzugefügt
- Nachschlagen: Claude, DeepSeek und Meta KI als Ziele, sieben Ziele in zwei Gruppen im Auswahlfeld
- Nachschlagen: Claude mit direkter Frageübergabe (`claude.ai/new?q=`)
- Nachschlagen: DeepSeek und Meta KI über Zwischenablage mit Hinweis auf Strg+V, Kopieren vor dem Öffnen des Fensters
- Nachschlagen: Knopf zeigt Namen und Logo des gewählten Ziels

## [1.208.0] - 2026-09-07

### Geändert
- Klassenwahl: Prüfungsziel CB → N entfernt, verbleibend Klasse N, Klasse E, N → E und E → A
- Klassenwahl: gespeichertes CB-Ziel wird auf Klasse N umgestellt; Lernstand unverändert, 138 Fragen wieder im Stapel

## [1.207.0] - 2026-09-07

### Geändert
- Knopfleiste: bleibt einzeilig und rückt in drei Stufen zusammen (eng, sehr eng, ohne Symbole) statt umzubrechen
- Knopfleiste: Neuberechnung auch bei geänderter Beschriftung (MutationObserver), keine Messung bei ausgeblendeter Leiste
- Knopfleiste: seitliches Schieben nur noch als Rückfall bei sehr schmalem Fenster

## [1.206.0] - 2026-09-07

### Geändert
- Einstellungen: Anzeigegröße für normale Ansicht und Vollbild nebeneinander in gemeinsamem Raster
- Anzeigegröße: Auswahlfelder schmaler (160 px), am Handy einspaltig in richtiger Reihenfolge

## [1.205.0] - 2026-09-07

### Hinzugefügt
- Anzeigegröße: getrennte Werte für normale Ansicht und Vollbild
- Anzeigegröße: automatische Umschaltung bei Vollbild per Knopf und per F11 (F11-Erkennung nur am Rechner)
- Anzeigegröße: bisheriger fester Wert wird einmalig auch für das Vollbild übernommen

## [1.204.0] - 2026-09-07

### Behoben
- Knopfleiste: Gruppenraum-Knopf nicht mehr angeschnitten, Leiste bricht am Rechner bei Platzmangel um
- Knopfleiste: am Handy weiterhin seitlich wischbar

## [1.203.0] - 2026-09-07

### Hinzugefügt
- Handy: Vollbild beim ersten Antippen, einmal pro Seitenaufruf, nicht in installierter App
- Einstellungen: Vollbild am Handy abschaltbar, Einstellung je Gerät

## [1.202.0] - 2026-09-07

### Geändert
- Handy: Hinweisbalken zur App-Installation entfernt, Anleitung weiterhin im Info-Fenster

### Behoben
- Handy: Rand oben und unten in der Farbe des Karteninhalts (`var(--card-bg)`), Adressleiste zieht mit
- Handy: Karte ohne runde Ecken, Schatten und Rahmen

## [1.201.0] - 2026-09-07

### Geändert
- Handy (bis 640 px): Plakette mit Klasse und Fragenanzahl in der Kopfzeile ausgeblendet
- Handy: Kacheln Videolehrgang und 50 Ohm samt Quellenzeile ausgeblendet; Tablet und Rechner unverändert

## [1.200.0] - 2026-09-07

### Hinzugefügt
- Online-Zugang: Tunnel-Puls alle vier Minuten über die eigene öffentliche Adresse (`/api/tunnel-status`), hält NAT offen
- Online-Zugang: Tunnel-Wache prüft minütlich das Tunnelprogramm, Neuaufbau bei Absturz oder drei Pulsen ohne Antwort
- Tunnel-Wache: Wartezeit bei wiederholtem Neuaufbau (1, 2, 4, 8 bis höchstens 15 Minuten)
- Gruppenraum: neuer Einladungslink nach Neuaufbau an alle gemeldet, Hinweis an den Gastgeber
- Gruppenraum: Statuszeile mit letztem Puls, Teilnehmerzahl und Neuaufbauten
- Gruppenraum: Wake Lock hält den Bildschirm an, solange ein Raum offen ist

### Behoben
- Server: kein automatisches Beenden bei Teilnehmern im Gruppenraum; bei laufendem Tunnel erst nach vier Stunden Leerlauf

## [1.199.0] - 2026-09-07

### Geändert
- Anzeigegröße: Stufen in Fünferschritten von 60 bis 115 %, dazu 125 und 150 %
- Anzeigegröße: Automatik bis minimal 60 %

### Behoben
- Anzeigegröße: Automatik richtet sich nach der Hauptansicht als längster Ansicht
- Anzeigegröße: stabile Werte je Fenstergröße, Nachmessen nur nach unten
- Anzeigegröße: Vorab-Block rechnet wie die Hauptfunktion

## [1.198.0] - 2026-09-07

### Behoben
- Anzeigegröße: Automatik rundet ab statt auf, kein abgeschnittener Inhalt am unteren Rand
- Anzeigegröße: Kartenhöhe wird gemessen statt fest angenommen (870 px)

## [1.197.0] - 2026-09-07

### Geändert
- Grey Mode: Karte heller (`#f7f8f9`), Kontrast zur Seite 2,06:1

## [1.196.0] - 2026-09-07

### Hinzugefügt
- Browserleiste: Farbe folgt dem Farbstil über `theme-color` (Chrome auf Android, installierte App, Safari ab 15)

## [1.195.0] - 2026-09-07

### Geändert
- Grey Mode: Seitenhintergrund dunkler (`#aab0b6`), Karte hebt sich deutlicher ab (1,95:1)

## [1.194.0] - 2026-09-07

### Geändert
- Grey Mode: alle Flächen eine Stufe dunkler, Karte `#f1f2f4`, kräftigere Linien
- Grey Mode: Eingabefelder und Antwortkacheln bleiben weiß

## [1.193.0] - 2026-09-07

### Geändert
- Kopfzeile: Hauptansicht zeigt nur den Namen ohne Zeichen 55

## [1.192.0] - 2026-09-07

### Geändert
- Programmsymbol: 55 statt 73 in allen Symboldateien und in der Kopfzeile

## [1.191.0] - 2026-09-07

### Geändert
- Rückfrage Neue Runde im eigenen Dialogfenster statt Browser-`confirm()`
- Neue Hilfsfunktion `afuRueckfrage()`, auch für die Klassenwechsel-Rückfrage im Diplome-Fenster
- Gruppenraum: Knopf Google KI während eines laufenden Raums ausgeblendet

## [1.190.0] - 2026-09-06

### Geändert
- Gruppenraum: Neue Runde für alle direkt in der Gesamtauswertung, Raum, Code und Link bleiben gültig
- Gruppenraum: Ausgänge benannt als Raum beenden, Raum verlassen und Fenster schließen

### Behoben
- Gruppenraum: Auswertung der vorigen Runde wird beim Start einer neuen Runde geschlossen und zurückgesetzt

## [1.189.0] - 2026-09-06

### Geändert
- Kopfzeile: Name Amateurfunk-Trainer statt Prüfung, auch als Fenstertitel
- Neues Programmsymbol 73 in `icon.ico` (16 bis 256 px), `icon.png`, `favicon.ico`, `icon-192.png` und `icon-512.png`
- Kopfzeile: Symbol als eingebettete SVG

## [1.188.0] - 2026-09-06

### Geändert
- Rufzeichenabfrage: Feld `grund` nennt beide Versuche (https, http) mit Ergebnis

### Behoben
- Rufzeichensuche: Link zur BNetzA mit `http://` statt `https://`, kein Not found mehr
- Rufzeichenabfrage: Server meldet die antwortende Adresse, Rückfall öffnet genau diese

## [1.187.0] - 2026-09-06

### Behoben
- Rufzeichenabfrage: Server meldet sich mit Browser-Kennung
- Rufzeichenabfrage: Sitzungs-Cookie auch unter Node.js vor Version 20 ausgewertet
- Rufzeichenabfrage: Formularziel und Suchknopf (inkl. `__doPostBack`) werden aus der Seite gelesen

## [1.186.0] - 2026-09-06

### Hinzugefügt
- Rufzeichen prüfen: automatische Abfrage bei der BNetzA (`/api/rufzeichen`), Ergebnis vergeben oder noch frei
- Rufzeichenabfrage: keine Namen oder Adressen, eine Anfrage je Klick, Zwischenspeicher 10 Minuten, nur lokal (`localOnly`)
- Rufzeichenabfrage: Feldnamen aus der Seite gelesen; bei unklarer Antwort Rückfall auf Seite öffnen mit Zwischenablage

## [1.185.0] - 2026-09-06

### Hinzugefügt
- Rufzeichen prüfen: Eingabefeld unter dem Prüfungstermin, öffnet die Rufzeichensuche der BNetzA, Rufzeichen in Zwischenablage
- Rufzeichen prüfen: Platzhalter * erlaubt, Vorbelegung mit dem Rufzeichen der Diplome, Ersatzweg beim Kopieren

## [1.184.0] - 2026-09-06

### Geändert
- Diplome: Fächer zeigen auf der Zielgeraden die noch nötigen richtigen Antworten (noch 2× richtig)
- `.gitignore`: Entwurfsdateien mit Unterstrich (`_*.html`, `_*.md`, `_*.json`, `_*.txt`) ausgeschlossen

### Behoben
- Diplome: Klick auf ein Fach startet nur die fehlenden Fragen der Lektion, unabhängig von den Filterschaltern
- Diplome: Klick auf eine inzwischen vollständige Lektion zeigt die Karte statt einer Wiederholungsrunde

## [1.183.0] - 2026-09-06

### Geändert
- Gruppenraum: Rückkehr zur Hauptansicht beendet Raum und Chat (Gastgeber) bzw. verlässt den Raum (Gast), mit Rückfrage

## [1.182.0] - 2026-09-06

### Behoben
- Diplome: alle 14 Lektionen bei jedem Prüfungsziel, Zählung aus der Video-Map (Klasse N)
- Diplome: Klick auf leeres Fach schaltet nach Rückfrage auf Klasse N und lädt die offenen Fragen

## [1.181.0] - 2026-09-06

### Behoben
- Verlauf: Höhenmessung ohne Rückkopplung durch Flex-Streckung, Verlauf nicht mehr zu lang
- Verlauf: Beobachter der linken Spalte passt die Höhe beim Wachsen und Schrumpfen an (z. B. Zielwechsel)

## [1.180.0] - 2026-09-06

### Behoben
- Diplome: verdiente Karten werden unabhängig vom Prüfungsziel angezeigt, keine Anzeige 0 von 0 mehr
- Diplome: Hinweis, wenn das Prüfungsziel keine Lektionen hat

## [1.179.0] - 2026-09-06

### Geändert
- Beamer-Modus: Trennlinie grau statt fast schwarz

## [1.178.0] - 2026-09-06

### Geändert
- Sammelalbum umbenannt in Deine Diplome, Knopf Diplome mit Pokal-Symbol

## [1.177.0] - 2026-09-06

### Behoben
- Beamer-Modus: Trennlinie zwischen Frage und Antworten ergänzt

## [1.176.0] - 2026-09-06

### Behoben
- Vorlesen: Schalter Gelernte ausblenden mit Vorlesetext (`data-tooltip`)
- Vorlesen: LAN wird buchstabiert (Browserstimme und Piper, `tts-expand.js`)

## [1.175.0] - 2026-09-06

### Hinzugefügt
- Diplome: leere Fächer anklickbar, starten eine Runde mit den offenen Fragen der Lektion

### Behoben
- Diplome: Album übernimmt beim Öffnen und beim Start den Lernstand, fertige Lektionen erhalten ihre Karte

## [1.174.0] - 2026-09-06

### Hinzugefügt
- Sammelalbum: virtuelle QSL-Karte je abgeschlossener Lektion, mit Konfetti-Fenster
- QSL-Karten: sechs eigene SVG-Motive, eingebettet in `Index.html`, ohne DARC-Logo
- QSL-Karten: Rufzeichen (änderbar, mit Platzhalter), Lektion, Fragenzahl, Datum, Trefferquote und Klasse
- Sammelalbum im Lernfortschritt: verdiente Karten zuerst, offene nach Restfragen mit Schattenriss und Balken
- QSL-Karten: Export als PNG (1000 × 600)
- Sammelalbum: bereits fertige Lektionen beim ersten Start still nachgetragen

### Geändert
- Sicherung: Feld `qsl` mit Karten und Rufzeichen je Benutzer in `amateurfunk_data.json`

## [1.173.0] - 2026-09-06

### Hinzugefügt
- Taschenrechner nach Prüfungsvorgaben (Amtsblatt-Verfügung 29/2024), ohne Variablen und Formelspeicher
- Taschenrechner: Tasten für Vorsätze p, n, µ, m, k, M, G; Ergebnis in Vorsatz- und Normalschreibweise
- Taschenrechner: eigener Parser (Shunting-Yard) statt `eval()`
- Taschenrechner: Knopf in der Fragen-Kopfzeile, auch im Prüfungssimulator; verschiebbares Fenster mit gemerkter Position
- Taschenrechner: Tastaturbedienung für Ziffern, Rechenzeichen, Klammern und Vorsätze

## [1.172.0] - 2026-09-06

### Hinzugefügt
- Blättern: Feld Rest abarbeiten über volle Breite, nur nicht abgehakte Fragen in Katalogreihenfolge

### Behoben
- Blättern: Einstieg bei offenen Fragen immer sichtbar, solange Fragen offen sind

## [1.171.0] - 2026-09-06

### Hinzugefügt
- Blättern: Einstieg bei der ersten offenen Frage unter den Kacheln

### Geändert
- Blättern: Fenster neu mit zwei Kacheln (ganzer Katalog, nur Abgehaktes) mit Zahl und Balken
- Blättern: Neu beginnen und Stand löschen als Knöpfe in der Fußzeile

### Behoben
- Blättern: doppelter Hinweissatz beim ersten Öffnen entfernt

## [1.170.0] - 2026-09-06

### Geändert
- Statistik: Balken der Prüfungsreife länger, Namensspalte 108 px

## [1.169.0] - 2026-09-06

### Hinzugefügt
- Statistik: Balken der Prüfungsreife wachsen beim Öffnen animiert, zeilenweise versetzt

### Geändert
- Statistik: Balken der Prüfungsreife rund ein Drittel länger, Namens- und Zahlenspalte schmaler

## [1.168.0] - 2026-09-06

### Geändert
- Auswertung & Sicherung: rechte Spalte als hellgrauer Kasten, Unterkanten beider Spalten bündig

## [1.167.0] - 2026-09-06

### Geändert
- Auswertung & Sicherung: Kasten Prüfungsreife füllt die Spaltenhöhe, einspaltig mit natürlicher Höhe

## [1.166.0] - 2026-09-06

### Geändert
- Gruppenraum: drei Sinnbilder fest unter Bereits gelernte Fragen, nur die Knopfreihe am Spaltenfuß

## [1.165.0] - 2026-09-06

### Behoben
- Gruppenraum: Knopf Neue Runde mit gleicher Grundbreite, Beschriftung läuft nicht mehr über
- Gruppenraum: Knöpfe nicht schmaler als ihre Beschriftung, Umbruch statt Überlauf, engere Innenabstände
- Gruppenraum: rechte Spalte ohne Lücke beim Aufklappen von Dein Name
- Gruppenraum: leerer Kasten bei laufendem Raum ausgeblendet

## [1.164.0] - 2026-09-06

### Geändert
- Gruppenraum: Knopfreihen am Fuß ihrer Spalte auf gleicher Höhe, links- bzw. rechtsbündig
- Gruppenraum: feste Höchstbreite von 560 px entfallen, Knöpfe brechen bei schmaler Spalte um

## [1.163.0] - 2026-09-06

### Hinzugefügt
- Gruppenraum: drei Sinnbilder mit Erklärung (Online, Offline über LAN, alle Geräte), als Data-URI in `Index.html`
- Sinnbilder: Beschriftung als Tooltip und für die Vorlesefunktion

### Geändert
- Gruppenraum: Knöpfe Jetzt starten, Neue Runde und Schließen gleich breit und gleich hoch

## [1.162.0] - 2026-09-06

### Geändert
- Gemeinsamer Modus: Fenster 1040 px breit und zweispaltig
- Auswertung & Sicherung: Fenster 1020 px breit und zweispaltig
- Handy, Tablet und schmale Fenster (unter 760 px): einspaltige Darstellung

## [1.161.0] - 2026-09-06

### Behoben
- Gruppenraum: eigene Adresse auch mit `http://` möglich, Warnung statt Ablehnung

## [1.160.0] - 2026-09-06

### Hinzugefügt
- Gruppenraum: Knopf Eigene Adresse für eine feste Server-URL, Vorrang vor der automatischen Erkennung
- Eigene Adresse: `https://` wird ergänzt, abschließender Schrägstrich entfernt, Tunnelprüfung übersprungen
- Eigene Adresse: nur https angenommen (App auf dem Startbildschirm, Mikrofon); leer speichern setzt zurück
- Info ▸ Prüfung & Kurs: Anleitung zum Feld Server-URL

## [1.159.0] - 2026-09-06

### Geändert
- Prüfungsreife: aus der Hauptansicht ganz nach oben in Statistik (Auswertung & Sicherung) verschoben
- Prüfungsreife: Knöpfe Video und Üben schließen das Statistik-Fenster
- Info ▸ Lernen: neuer Ort der Prüfungsreife beschrieben

## [1.158.0] - 2026-09-06

### Hinzugefügt
- Hauptansicht: Kasten Prüfungsreife mit erwartetem Punktestand je Prüfungsteil (z. B. 16 von 25) und Bestehensgrenze im Balken
- Prüfungsreife: Klartext-Ansage nach dem schwächsten Prüfungsteil, Einstufung sitzt, knapp oder zu wenig
- Prüfungsreife: Tagespensum bei eingetragenem Prüfungstermin, gleiche Zählung wie am Terminfeld
- Prüfungsreife: Bereich Wo es klemmt mit den drei fehlerstärksten Lektionen, je ein Knopf zu Video und Übung
- Prüfungsreife: Vorhersage aus geglätteter Trefferwahrscheinlichkeit je Frage (gelernt, Lernbedarf, beantwortet, ungesehen)
- Prüfungsreife: erst ab 25 beantworteten Fragen je Teil, während einer Runde ausgeblendet, mobil untereinander
- Anleitung: Info ▸ Lernen beschreibt den Kasten

## [1.157.0] - 2026-09-06

### Hinzugefügt
- Anleitung: neuer Reiter Handy & Tablet (Trainer am Handy, Installation auf dem Startbildschirm)
- README: Abschnitt zur mobilen Ansicht mit Bildschirmfoto `bilder/10-mobile.png`

## [1.156.0] - 2026-09-06

### Geändert
- Gruppenraum am Handy: Knopf Zurück für Gäste ausgeblendet, es bleiben Weiter, Hauptmenü und Farbstil

## [1.155.0] - 2026-09-06

### Hinzugefügt
- PWA: Trainer als Progressive Web App mit `manifest.webmanifest`, Service Worker `sw.js` und Symbolen 192/512 px
- PWA: Start vom Startbildschirm als eigene App ohne Adressleiste (`display: standalone`)
- PWA: Installationshinweis am Handy je nach Browser (Chrome, iPhone, In-App-Browser von Messengern)
- Service Worker: Netz zuerst, Speicher als Rückfall; `/api/`, Gruppenraum und Sprachausgabe ausgenommen; nur über https/localhost
- Mobile: App-Anmutung ohne Tipp-Blitz, versehentliche Textmarkierung, Gummiband und Neuladen durch Ziehen
- Gruppenraum: Knopf Neue Runde für den Gastgeber, frischer Fragensatz für alle (`neueRunde`), Zähler zurückgesetzt

### Geändert
- Gruppenraum am Handy: kein Hauptmenü für Gäste, nur die gemeinsamen Fragen
- Gruppenraum: Mitmachen startet die Runde sofort, Hinweis bis zur Serverantwort
- Gruppenraum am Handy: Gruppenchat ausgeblendet

### Behoben
- Mobile: Seite nicht mehr seitlich verschiebbar (zu breite Zeile im Lernfortschritt), seitliches Scrollen unterbunden

## [1.154.0] - 2026-09-06

### Geändert
- Gruppenraum am Handy/Tablet: Gäste sehen nur Zurück, Weiter, Hauptmenü, Farbstil sowie Raum- und Fragenknöpfe
- Gruppenraum: Auswertungsspalte, Abbrechen, Google KI, Prüfungsziel, Suche, Info, Einstellungen, Beenden für Gäste ausgeblendet
- Gruppenraum: Gastgeber-Ansicht unverändert; Klasse `gast-im-raum`, Knöpfe nach Verlassen ohne Neuladen zurück
- Gruppenraum am Handy: Einladungsfenster für Gäste auf Namensfeld mit Knopf Mitmachen reduziert, ohne Namen gesperrt
- Gruppenraum: Name per erneutem Beitritt übertragen, Server-Platzhalter Benutzer 1 wird nicht vorgetragen

### Behoben
- Gruppenraum am Handy: Fenster ragte über den Bildschirmrand, Breite jetzt per `vw`

## [1.153.0] - 2026-09-06

### Geändert
- Layout: Breitenerkennung mit Klassen `schmal` (bis 1024 px) und `handy` (bis 640 px), auch beim Drehen
- Handy: Frage oben, Auswertung darunter und eingeklappt
- Touch: Antwortkacheln und Navigationsknöpfe mind. 44 bis 48 px, untere Knopfreihe zweispaltig mit Zurück/Weiter oben
- Touch: kein hängender Hover-Zustand bei `hover: none`
- Handy: Knopf Beenden ausgeblendet (nur lokal nutzbar), Platz unten für die Gruppenchat-Leiste

### Behoben
- Handy: Umschaltknopf des Verlaufs nicht mehr als großer blauer Block über der Frage
- Handy: automatische Anzeigegröße bis 1024 px Breite fest auf 100 % statt 80 %
- Handy: eingeklappte Auswertungsspalte hinterließ kein leeres Feld mehr
- Viewport: Pinch-Zoom wieder möglich (`maximum-scale=1.0` entfernt)

## [1.152.0] - 2026-09-05

### Geändert
- Videolehrgang: öffnet in eigenem Fenster auf YouTube statt im eingebetteten Player; Schalter `VIDEO_IM_FENSTER` für alte Variante
- Videolehrgang: Öffnen per simuliertem Linkklick (`openExternalTab`), kein Popup-Blocker
- Videokachel: Tooltip und Vorlesetext angepasst, Anleitung unter Info aktualisiert

### Behoben
- Sprachausgabe: Rufzeichen des Videolehrgangs wird buchstabiert, in `tts-expand.js` und `Index.html`

## [1.151.0] - 2026-09-05

### Hinzugefügt
- Nachschlagen: Ziel wählbar unter Einstellungen ▸ Allgemein (Google KI, Google, ChatGPT, Perplexity)
- Nachschlagen: Knopf zeigt Namen und Zeichen des gewählten Ziels
- Nachschlagen: KI-Ziele erhalten ausformulierte Erklärbitte statt Stichworten, bei Bildfragen mit Hinweis auf fehlende Bilder

### Geändert
- Nachschlagen: zählt im Gruppenraum und Prüfungssimulator unabhängig vom Ziel weiter als Fehler
- Anleitung: Info beschreibt den Knopf neu

## [1.150.0] - 2026-09-05

### Hinzugefügt
- Fußzeile: Tooltip mit Vorlesetext am Link 50ohm.de (Kurse, Trainings-App, Ausbildungspaten, Buch Klasse N)

## [1.149.0] - 2026-09-05

### Geändert
- Bildvergrößerung: Bild wächst an seiner Stelle statt in der Fenstermitte
- Bildvergrößerung: Antwortbilder wachsen von der randnächsten Ecke nach innen, Fragebild um die eigene Mitte
- Bildvergrößerung: getrennte Grenzen für Fenster (38 %) und Vollbild (52 %)
- Bildvergrößerung: korrekte Position bei Anzeigegröße ungleich 100 %
- Anleitung: Info beschreibt das neue Verhalten

## [1.148.0] - 2026-09-05

### Geändert
- Gruppenraum: Schließen beendet den Raum samt Gruppenchat
- Gruppenraum: nur der Gastgeber beendet für alle, Gäste melden sich nur selbst ab
- Gruppenraum: Gäste erhalten eine Meldung, wenn der Gastgeber den Raum beendet

### Behoben
- Gruppenchat: klappt beim Betreten des Raums auf, Schreiben ohne vorherige fremde Nachricht möglich
- Gruppenchat: bleibt nach manuellem Schließen zu, kein Fokussprung beim automatischen Aufklappen

## [1.147.0] - 2026-09-05

### Geändert
- Knöpfe: alle heben sich beim Überfahren nach 1 s, zeitgleich mit dem Vorlesen
- Vorlesen: Verzögerung beim Überfahren von 450 auf 1000 ms
- Knöpfe: Absenken ohne Verzögerung; Verlaufspunkte, Antwortfelder und deaktivierte Knöpfe ausgenommen

### Behoben
- Verlauf: Spalte bei Anzeigegröße ungleich 100 % zu kurz, jetzt über `offsetHeight` gemessen
- Layout: Schmal-Umschaltung nutzt `clientWidth` statt `innerWidth`, passend zum Media-Query
- Vorlesen: Knopf wird beim erneuten Überfahren wieder vorgelesen

## [1.146.0] - 2026-09-05

### Behoben
- Sprachausgabe: DARC wird buchstabiert (`D-A-R-C`) statt als Wort gelesen
- Sprachausgabe: Regel in `tts-expand.js` (Piper) und `Index.html` (Browser-Notstimme), vor den Großbuchstaben-Regeln

## [1.145.0] - 2026-09-05

### Hinzugefügt
- Sprachausgabe: Aussprache-Tabelle, zusammengesetzte Wörter getrennt übergeben (Merkliste als Merk Liste)
- Sprachausgabe: Einzelwort mit Punkt am Satzanfang erhält Komma

### Geändert
- Suchfeld: Vorlesetext Suchen nach Fragen oder Schlagwörtern
- Sprachausgabe: Aussprache als letzter Schritt vor der Ausgabe, Kommaregel vor der Tabelle

## [1.144.0] - 2026-09-05

### Behoben
- Sprachausgabe: Knöpfe senden kein nacktes Einzelwort mehr, sondern Wort plus Nachsatz aus dem Tooltip
- Sprachausgabe: Kürzung nur an Satzzeichen, nicht mitten im Satzteil
- Vorlesen: eigene Texte für Einstellungen und Suchfeld

## [1.143.0] - 2026-09-05

### Geändert
- Aktualisierungsband: Hinweistext und Knopf später in Weiß wie bei 50ohm.de, Knopf Jetzt neu laden weiß mit dunkler Schrift

## [1.142.0] - 2026-09-05

### Geändert
- Vollbild-Knopf: Vorlesetext Vollbild zum Vergrößern

### Behoben
- Sprachausgabe: Einzelwörter werden für alle Knöpfe ohne Punkt übergeben

## [1.141.0] - 2026-09-05

### Geändert
- Sprachausgabe: Blättern ohne vorangestelltes Zum, mit Komma statt Punkt
- Aktualisierungsband: 50-Ohm-Farbe `#00adef` statt Braun, dunkle Schrift (Kontrast 5,9:1)
- Aktualisierungsband: nur die Farbe übernommen, kein 50-Ohm-Logo

## [1.140.0] - 2026-09-05

### Geändert
- Sprachausgabe: Blättern nicht mehr am Satzanfang, mit vorangestelltem Zum; Knopfbeschriftung unverändert

## [1.139.0] - 2026-09-05

### Geändert
- Einstellungen: Kasten Weitere Stimmen samt Code für die Einzelauswahl entfernt
- Sprachausgabe: Blättern wieder in Originalschreibung, mit kurzem Folgesatz
- Sprechprobe: enthält das Wort Blättern

### Behoben
- Stimmen: klare Meldung, wenn der Trainer nicht mehr läuft, statt Fehler beim Laden der Stimmen

## [1.138.0] - 2026-09-05

### Geändert
- Meldung unten rechts: Grün bei gelernt, Rot bei entfernt, wie an den Antworten (`--darc-richtig`, `--darc-falsch`)
- Meldung unten rechts: gleiche Farben für CB-Wissen angerechnet und Zurück in den Lernstapel
- Meldung unten rechts: Warnfarbe bleibt für Fehlerwertung beim Nachschlagen und Lösung anzeigen

## [1.137.0] - 2026-09-05

### Hinzugefügt
- Einstellungen ▸ Allgemein: Anzeigegröße automatisch oder fest (90, 100, 110, 125, 150 %)
- Anzeigegröße: Automatik nach Fenstergröße (Basis 1520 × 870), gerundet auf 5 %
- Anzeigegröße: im Beamer-Modus fest 100 %
- Anzeigegröße: Skalierung per `zoom`, `vh`/`vw` über `--afu-zoom` korrigiert, gesetzt vor dem ersten Zeichnen

### Geändert
- Sprachausgabe: Blättern als Blettern übergeben, Knopfbeschriftung unverändert

## [1.136.0] - 2026-09-05

### Hinzugefügt
- Einstellungen ▸ Vorlesen: Wegräumen nicht mehr angebotener Stimmen aus dem Ordner
- Stimmen: Verschieben nach `_Aufgeraeumt_<Datum>\piper\` statt Löschen, keine Überschreibung

### Geändert
- Stimmen: `karlsson`, `pavoque`, `ramona`, `eva_k` und `thorsten_emotional` nicht mehr angeboten
- Stimmen: Auswahl nach Sprecher, übrig bleiben `thorsten` (drei Gütestufen) und `kerstin`

## [1.135.0] - 2026-09-05

### Behoben
- Stimmen hinzufügen: verständliche Meldung statt JSON-Fehler, wenn der laufende Server die Funktion noch nicht kennt
- Stimmen: Antworten zuerst als Text gelesen, 404 mit Hinweis auf Neustart, an allen drei Abrufstellen

## [1.134.0] - 2026-09-05

### Hinzugefügt
- Einstellungen ▸ Vorlesen: Knopf Stimmen hinzufügen lädt alle weiteren deutschen Stimmen ohne Rückfrage
- Stimmen hinzufügen: nacheinander, Fehler einzelner Stimmen blockieren nicht, Zusammenfassung am Ende
- Stimmen hinzufügen: Fortschrittsbalken mit Zähler der laufenden Stimme

### Geändert
- Stimmen: Haken heißt Einzeln auswählen
- Stimmen: `de_DE-mls-medium` nicht mehr angeboten
- Sprechprobe: neuer Text

### Behoben
- Stimmen: Fortschritt lief bei Fehlschlag über 100 %

## [1.133.0] - 2026-09-05

### Hinzugefügt
- Anleitung: neue Funktionen seit August beschrieben (Blättern, Formelblatt, Dazu lernen, Vollbild, Einstellungen, Stimmen)
- Anleitung: Versionsnummer statt Fingerabdruck unter Daten & Stand

### Geändert
- Kopfzeile: Vollbild-Knopf neben dem Zahnrad
- Anleitung: neu aufgebaut mit acht links anwählbaren Abschnitten, nüchterner Ton, ohne Emoji

### Behoben
- Standanzeige: beim Umbau entfernte Funktionen (`dateiStandAnzeigen`, `fehlerMelden` u. a.) wiederhergestellt

## [1.132.0] - 2026-09-05

### Hinzugefügt
- Einstellungen ▸ Vorlesen: weitere Piper-Stimmen nachladbar, Auslieferung weiterhin nur mit `thorsten`
- Stimmen: Liste mit Güteangabe vor dem Laden, Einzeldownload mit Fortschrittsbalken, sofort ohne Neustart nutzbar
- Stimmen: neues Modul `piper_stimmen.js`, Quelle `voices.json` des Piper-Projekts bei Hugging Face
- Stimmen: nur `.onnx`/`.onnx.json`, MD5-Prüfung, Zwischendatei `.teil`, nur huggingface.co und hf.co zugelassen
- Stimmen: Fortschritt per Abfrage statt lang offener Anfrage

## [1.131.0] - 2026-09-05

### Hinzugefügt
- Kopfzeile: Vollbild-Knopf (wie F11) mit Pfeilsymbol, auch vorgelesen
- Vollbild: Symbol folgt `fullscreenchange`, auch bei F11/Escape; Browser-Präfixe berücksichtigt
- Vollbild: Hinweis auf F11, wenn der Browser das Umschalten verbietet

## [1.130.0] - 2026-09-05

### Geändert
- Verlauf: gelernte Fragen als hellgrüne Punkte mit grünem Rand markiert
- Verlauf: Ergebnis der laufenden Runde hat Vorrang, Aktualisierung beim Abhaken sofort, nicht im Prüfungssimulator
- Fragennummer: grünes Nummernfeld aus 1.129.0 entfernt, knapper Abstand bleibt
- Punktetafel: gemeinsame Funktion `gelerntPunkt()`, `!important` gegen spezifischere Farbstile

## [1.129.0] - 2026-09-05

### Geändert
- Fragennummer: Abstand zum Fragentext von ca. 13 auf 6 px verkleinert
- Fragennummer: Nummernfeld grün bei gelernter Frage (außer Prüfungssimulator), sofort beim Abhaken

## [1.128.0] - 2026-09-05

### Hinzugefügt
- Einstellungen ▸ Update: drei Versionszeilen Hier, Bei GitHub und Setup dort
- Update: GitHub-Prüfung ohne großes Fenster, lokal neuere Dateien getrennt genannt
- Update-Fenster: Versionsvergleich (z. B. `1.127.0 → 1.129.0`) über den Knöpfen
- API: `GET /api/github/pruefen` liefert `versionHier`, `versionDort`, `versionSetup`; führendes `v` am Release-Tag ignoriert

### Geändert
- Update: Versionsnummer aus der obersten Überschrift von `CHANGELOG.md` statt Fingerabdruck, Fingerabdruck klein darunter
- API: `GET /api/version` liest die Version aus dem CHANGELOG, Rückfall auf `package.json`

## [1.127.0] - 2026-09-05

### Hinzugefügt
- Blättern: Stand je Benutzer und Prüfungsziel in `data\userdata\blaettern.json` (durchgesehen, abgehakt), löschbar
- Blättern: Runde Nur die gelernten ansehen im Blätter-Fenster und in den Einstellungen, Lesezeichen bleibt

### Geändert
- Formelblatt: Fenster im Seitenverhältnis des A4-Blatts, Höhe nach Bildschirm, mindestens 800 px breit
- Formelblatt: Miniaturleiste ausgeblendet (`navpanes=0`), Werkzeugleiste mit Zeichenwerkzeugen bleibt
- Einstellungen: Fenster mit fünf Reitern (Allgemein, Vorlesen, Lernen, Update, Wartung)
- Einstellungen: Vorlesen integriert, Zahnrad an der Frage öffnet diesen Reiter
- Einstellungen: Farbstil als fünf Farbfelder, Änderungen wirken sofort ohne Speichern-Knopf
- Info: Abgleich beim Entwickler entfernt, Aktualisierung nur über GitHub

## [1.126.0] - 2026-09-05

### Geändert
- Formelblatt: öffnet `Formelsammlung.pdf` direkt auf dem passenden Blatt statt Seitenbild mit Markierung
- Formelblatt: Anzeige von Blatt- und PDF-Seitennummer
- Formelblatt: Knopf Größer öffnet das Blatt im eigenen Browserfenster, eigene Blätterknöpfe und Abdunklung entfallen
- Installer: Ordner `formelsammlung\` mit 20 Seitenbildern (ca. 3,6 MB) entfernt

### Behoben
- Formelblatt: Rahmen wird bei jedem Blattwechsel neu aufgebaut, Wechsel per Sprungmarke sonst ohne Wirkung

## [1.125.0] - 2026-09-05

### Behoben
- Formelblatt: Knopf fehlte trotz Zuordnung, `formelhilfe.json` wird mit Zeitstempel ohne Browser-Cache geladen

## [1.124.0] - 2026-09-05

### Geändert
- Formelblatt: Seite ohne Markierung und Abdunklung, Schalter Nur die Stelle entfällt

### Behoben
- Formelblatt: Zuordnung von 60 auf 114 Fragen der Klasse N erweitert, mit eng gefassten Regeln
- `formelhilfe.json`: Seitenbeschriftungen korrigiert (Rufzeichenplan, Bandbreiten, IARU-Bandpläne 2 m und 70 cm)

## [1.123.0] - 2026-09-05

### Behoben
- Blättern: berücksichtigt den Filter Lernen aktiv für wie Start (`getFilteredQuestions()`)
- Blättern: Lesezeichen in abgewähltem Teil springt zur nächsten Frage im Pool statt an den Anfang
- Blättern: Zahl am Knopf aktualisiert sich beim Umschalten der Teile sofort

## [1.122.0] - 2026-09-04

### Geändert
- Fragennummer: eigenes weißes Feld mit Rahmen und Monoschrift
- Dazu lernen: Herkunftsangabe jeweils mittig unter der zugehörigen Kachel

### Behoben
- Antworten: nach dem Klick sofort grün oder rot statt kurz gelb durch die Vorlese-Markierung

## [1.121.0] - 2026-09-04

### Hinzugefügt
- Server-Protokoll `data\userdata\server.log` mit Uhrzeit, Wechsel bei 1 MB nach `server.log.alt`
- Protokoll: Dauer der Stille beim Ausscheiden eines Zuschauers sowie Beendigungscode und Laufzeit

### Behoben
- Server: beendete sich zu Unrecht, da Browser Zeitgeber in Hintergrund-Tabs drosseln; Frist von 45 s auf 5 min
- Lebenszeichen: Seite meldet sich zusätzlich bei `visibilitychange`, `focus` und `pageshow`
- Lebenszeichen: `pagehide` meldet nur bei endgültigem Verlassen ab (`event.persisted`), nicht bei bfcache

## [1.120.0] - 2026-09-04

### Hinzugefügt
- 50ohm.de: Zuordnung aller 571 Fragen der Klasse N zu Kapiteln des DARC-Lehrgangs, abgeleitet aus dem Videolehrgang
- `50ohm_map.json`: in Installer, Aktualisierungspaket und Abgleich aufgenommen
- Fußzeile: Herkunftshinweis mit Links zu 50ohm.de und DARC, Angaben zu Basis und Fragenzahl entfernt
- Fußzeile: Umbruch unter 900 px erlaubt, kein seitlicher Überlauf

### Geändert
- Omega-Zeichen: ohne DARC-Blau, in der Schriftfarbe der jeweiligen Zeile
- 50ohm.de: Links führen vorerst auf die Kapitelübersicht, nicht auf Unterseiten

## [1.119.0] - 2026-09-04

### Hinzugefügt
- Dazu lernen: zweiter Hinweis auf den DARC-Lehrgang 50ohm.de neben dem Videolehrgang
- `50ohm_map.json`: optionale Zuordnung Frage zu Kapitel, Seitenname und Adresse
- 50ohm.de: öffnet im Browser, ohne Verbindung Anzeige des Ziels statt Fehler
- Dazu lernen: beide Knöpfe mit Vorlesetext

### Geändert
- Dazu lernen: zwei gleich breite weiße Felder im Stil der Knopfleiste, unter 700 px untereinander
- Dazu lernen: Ω als Zeichen für 50 Ohm, kein DARC-Logo
- Dazu lernen: im Prüfungssimulator und Beamer-Modus ausgeblendet

## [1.118.0] - 2026-09-03

### Geändert
- Dark Mode abgeschaltet (Schaltbilder mit weißem Grund), Umschalter Light → Green → Blue → Orange → Grey
- Farbstil: gespeichertes Dunkel wird auf Hell umgeschrieben
- Dark-Mode-Regeln bleiben inaktiv im Stylesheet, reaktivierbar über die Liste `STILE`

## [1.117.0] - 2026-09-03

### Geändert
- Dark Mode: Farbfamilie DARC-Blau (`#00adef`) auf dunklem Marineblau statt Geräteschwarz und Türkis
- Dark Mode: vorgelesene Antwort leuchtet in DARC-Blau
- CSS: Variablen `--geraet-*` umbenannt in `--nacht-*`, `--tuerkis` in `--darc-blau`

### Behoben
- Dark Mode: Auswertungsspalte mit hellen Signalfarben lesbar (Kontrast mind. 4,5:1)
- Dark Mode: alle Schriftfarben gegen ihre Flächen auf Kontrast geprüft

## [1.116.0] - 2026-09-03

### Geändert
- Kopfzeile: auf Zahnrad, Info, Beenden und Farbumschalter reduziert, Umbruch erst unter 1000 px
- Zahnrad-Fenster: Cache leeren, Fehler melden und Alles zurücksetzen im neuen Abschnitt Wartung
- Kopfzeile: Knopf Raum nur bei laufendem Gruppenraum

## [1.115.0] - 2026-09-03

### Behoben
- Beamer-Modus: Hauptansicht nicht mehr leer, Umschaltung erst bei laufender Runde, vorher Hinweisbalken
- Beamer-Modus: Ausstiegsknopf deutlich sichtbar und nicht mehr in der normalen Ansicht
- Esc: schließt zuerst das offene Fenster, erst danach den Beamer-Modus
- Kopfzeile: Knopfreihe bleibt beim Umbruch rechtsbündig

## [1.114.0] - 2026-09-03

### Hinzugefügt
- Beamer-Modus: nur Frage und Antworten in großer Schrift, Leertaste, Pfeiltasten, Presenter; Strg+B schaltet, Esc beendet
- Beamer-Modus: Schriftgröße in `vw`, Fragenzähler unten links, Zustand wird nicht gespeichert
- Kopfzeile: Knopf Beenden fährt den Server mit Rückfrage sauber herunter, Route `/api/beenden` nur lokal
- Verbindung: Hinweisbalken nach zwei fehlgeschlagenen Abfragen, wenn der Server nicht erreichbar ist

### Behoben
- Dark Mode: dunkle Schrift auf dunklem Grund in den Fenstern, Variablen jetzt zentral umgestellt

## [1.113.0] - 2026-09-03

### Geändert
- Dark Mode: Gerätestil mit durchgehend dunklen Flächen, dünnen Kanten und Glanzlicht
- Dark Mode: Türkis `#17c3d6` als einziges Signal, Zähler in Monoschrift
- Dark Mode: vorgelesene Antwort türkis statt gelb, Signalfarben für richtig und falsch unverändert
- Dark Mode: Fragenblock über Variablen `--darc-*`, alle Fenster dunkel

### Behoben
- Dark Mode: Antwortbuchstaben A bis D, Fragenblock-Grau und Gruppenraum-Überschriften wieder lesbar

## [1.112.0] - 2026-09-03

### Geändert
- Knopfleiste: Rangfolge statt Farbkennzeichnung (gefüllt Start, weiß Werkzeug, blauer Rand Modus, roter Rand Reset)
- Knopfleiste: Farbe in den Zählern (Rot für Fehler, Violett für Lernbedarf)
- Start-Knopf: Tiefblau `#123a6b` über Variable `--start-farbe`
- Knopfleiste: Eckenradius von 30 auf 8 px, nur Kopf- und Filterleiste betroffen

## [1.111.0] - 2026-09-02

### Hinzugefügt
- Kopfzeile: Zahnrad-Fenster links neben Info für Einstellungen je Benutzer, mit Probe hören
- Vorlesen: Hinweistext eines Knopfs beim Überfahren oder per Tabulator, wahlweise kurz oder ausführlich
- Vorlesen: optionale Schriftvergrößerung der gerade gelesenen Antwort
- Vorlesen: Erklärungen für wichtige Knöpfe, Ziel wählen, Benutzerauswahl und Suchfeld; `data-nicht-vorlesen` stellt stumm

### Geändert
- Tooltip-Kästchen entfernt, `data-tooltip` dient als Vorlesequelle; Symbole werden für die Sprachausgabe umgeschrieben
- Vorlesen: vorgelesene Frage hat Vorrang vor Knopftexten
- Knopf Fehler: immer sichtbar, blass ohne offene Fehler, Hinweis statt blockierendem Fenster
- F9: Lösungstaste auch im Gruppenraum gesperrt, Prüfung starten nennt die Taste
- Blättern und Gruppenraum: Erklärungstexte präzisiert

### Behoben
- Vorlesen: keine verschluckten Silben, kein erneutes Vorlesen beim Klick (`:focus-visible`)
- Vorlesen: kein Verstummen nach fehlgeschlagener Ausgabe, keine überlappenden Stimmen beim Wischen
- Zielkarten mit fehlender Datei per `aria-disabled` erklärbar, vergrößerte Antwort bleibt in der Fragenkarte

## [1.110.0] - 2026-09-02

### Geändert
- Knopf Durchsehen heißt Blättern bzw. Weiterblättern, Tooltip nennt die Stelle
- Weiterblättern-Fenster: Knöpfe Neu beginnen und Weiterblättern
- Knopf Verwechslungsgefahr samt Logik entfernt

### Behoben
- Verlauf: Höhe beim Start und nach Rückkehr zum Hauptmenü gestaffelt nachgemessen (sofort, 250 ms, 900 ms)
- Verlauf: Messung bei ausgeblendeter linker Spalte wird übersprungen

## [1.109.0] - 2026-09-02

### Hinzugefügt
- Update: automatisches Übernehmen von Fragen, Bildern und Seite mit Meldung, abschaltbar per `AFU_AUTO_UPDATE=0`
- Update: Hinweisbalken bei anstehenden Programmdateien, die nie automatisch getauscht werden
- Update: Schreibprobe vor dem ersten Zugriff
- Info-Knopf: Versionsanzeige aus `package.json`

### Geändert
- Update: alles oder nichts je Stand, bei Programmdateien kein automatisches Teil-Update

### Behoben
- Installer: `{app}` in `[Dirs]` ergänzt, Programmordner für das Update beschreibbar
- Update: Startprüfung berücksichtigt Zustand `unbekannt` bei frischer Installation
- Update-Fenster: zeigt den tatsächlichen Fehlergrund mit Ordnerpfad

## [1.108.0] - 2026-09-02

### Hinzugefügt
- `LIZENZ-Optionen.md`: Erläuterung zu PolyForm Noncommercial, PolyForm Strict und GitHub-Nutzungsbedingungen

### Geändert
- GitHub-Abgleich: kompletter Dateibaum statt fester Liste, inkl. Unterordner (`svgs\`, `formelsammlung\`, `fontawesome\`)
- GitHub-Abgleich: Einteilung nach Dateiendung, `.js` im Zweifel Programmdatei mit Bestätigung
- GitHub-Abgleich: nur ungefährliche Endungen, nie `.bat`, `.vbs`, `.ps1`, `.exe`, `.cmd`, `.py`, `.sh`, `.iss`
- GitHub-Abgleich: `data\`, `backup\`, `Hoerbuch\`, `release\`, `tts_cache\` und `bilder\` gesperrt
- GitHub-Abgleich: Pfade mit `..`, führendem `/` oder Laufwerksbuchstaben abgewiesen, Prüfung erneut vor dem Schreiben

## [1.107.0] - 2026-09-02

### Hinzugefügt
- `Hochladen.bat`: entfernt ignorierte, aber noch versionierte Dateien auf Nachfrage aus dem Repository (`git rm --cached`)

### Geändert
- Repository: Build-Dateien (`installer.iss`, `Build-DIREKT.bat`, `version.js`, Symbole) nicht mehr öffentlich, `icon.png` bleibt
- README: offizielle Setups nur unter Releases

### Behoben
- Hochladen: per `.gitignore` ausgeschlossene, bereits versionierte Dateien blieben bei GitHub

## [1.106.0] - 2026-09-02

### Hinzugefügt
- Knopf Verwechslungsgefahr: ähnliche Fragen direkt hintereinander (Klasse N: 81 Fragen in 25 Gruppen)
- Verwechslungsgruppen: beim Laden je Prüfungsziel aus dem Katalog berechnet
- README: Abschnitt Einstieg CB → N mit den 138 angerechneten Fragen

### Geändert
- README: fünf aktuelle Prüfungsziele, Screenshot `02-pruefungsziel.png`, Simulator-Tabelle ohne Klasse A und N → A
- README: Durchsehen in der Funktionsliste ergänzt

### Behoben
- README: veralteter Verweis auf `09-simulator-klassen.png` entfernt

## [1.105.0] - 2026-09-02

### Hinzugefügt
- Knopf Durchsehen: alle Fragen in Katalogreihenfolge, auch gelernte, mit Lesezeichen
- Lesezeichen: je Benutzer und Prüfungsziel über die Frage-Kennung, Restzahl am Knopf
- Durchsehen: Auswahl Weiter bei oder Von vorn beim erneuten Start

### Geändert
- Vorlesen: Strich zwischen Zahlen mit Einheit als bis (3-30 MHz wird 3 bis 30 Megahertz), 104 Stellen

### Behoben
- Durchsehen: Rückkehr-Dialog für angefangene Runden überlagert das Fenster nicht mehr

## [1.104.0] - 2026-09-02

### Hinzugefügt
- Prüfungsziel Einstieg CB → N mit Badge CB-BONUS, 138 Fragen als CB-Wissen angerechnet (571 → 433)
- Lernfortschritt: Haken CB-Erfahrung anrechnen, je Benutzer auch in `data\userdata\` gespeichert
- Fenster Als CB bekannt mit allen 138 Fragen, einzeln in den Lernstapel zurückholbar
- `CB-Einstieg.md`: Begründung je angerechneter Frage

### Geändert
- Zielauswahl: fünf Karten (N Basis, E direkt, N → E, E → A, CB → N), Klasse A direkt und N → A entfernt
- CB-Wissen: zentral über `isMastered()`, Prüfungssimulator weiter mit allen 571 Fragen
- Zielauswahl: Zeilen beim Überfahren orange (`#f9a05a`)

### Behoben
- Lernfortschritt: CB-Liste verlängerte die Hauptansicht, Kasten jetzt 79 px hoch
- Zähler: angerechnete Fragen über `isMastered()` statt `masteryData` berücksichtigt
- Prüfungsziel: entfallene Ziele (`a`, `na`) fallen auf Klasse N zurück

## [1.103.0] - 2026-09-02

### Geändert
- Drucken: folgt dem gewählten Prüfungsziel mit 1 bis 5 Bögen statt fest 3
- Drucken: gleiche Quelle wie der Prüfungssimulator (`realisticTeile`, `realisticPool`)
- Deckblatt: nennt die Zielklasse, Technik A mit 60 statt 45 Minuten
- Drucken: fünf Papierfarben, Info-Text mit Klassen N, E, A und aktuellem Ziel

### Behoben
- Technikbogen: nur noch Fragen der Zielklasse statt aller Klassen
- Drucken: Bögen Technik E und A werden gedruckt, Aufstockungen ohne Vorschriften und Betrieb
- Fragenkennung: Technikfragen zeigen TN, TE oder TA statt N

## [1.102.0] - 2026-09-02

### Geändert
- Alles zurücksetzen: löscht auch den Prüfungsverlauf des aktuellen Benutzers, Fenstertext angepasst

### Behoben
- Reset: Verlauf in `examHistory`, `examHistory_<Benutzer>`, `amateurfunk_history_<Benutzer>` und `data\userdata\` geleert

## [1.101.0] - 2026-09-01

### Hinzugefügt
- Neuinstallation: Server meldet frischen Ordner über `/api/neuanfang`, Seite leert localStorage und sessionStorage
- Deinstallation: Rückfrage, ob `data\` mitentfernt wird (Vorgabe: Nein)

### Geändert
- Release-Beschreibung: Installation in vier Zeilen plus Änderungsliste (rund 900 statt 7451 Zeichen)
- `Release-Hochladen.bat`: alle Änderungen seit dem letzten Release, vorhandenes Release per `gh release edit` aufgefrischt

### Behoben
- `gh`-Aufruf: Argumente bei `shell:true` in Anführungszeichen, Titel und Pfade mit Leerzeichen bleiben intakt
- Gruppenraum: Gast erhält auf `/api/neuanfang` keine Antwort, sein Browser wird nicht geleert

## [1.99.0] - 2026-09-01

### Hinzugefügt
- `Start.js` als Ziel der Verknüpfungen

### Geändert
- Verknüpfungen: Ziel `node\node.exe` statt `wscript.exe`, Flag `runminimized`
- Setup-Schlussseite: Anleitung zum manuellen Anheften an die Taskleiste

### Behoben
- Verknüpfungen: Anheften an die Taskleiste möglich (Menüpunkt fehlte bei `wscript.exe` als Ziel)
- Installer: nicht funktionierende Option An Taskleiste anheften entfernt

## [1.98.0] - 2026-09-01

### Hinzugefügt
- Lebenszeichen der Seite alle 10 s (`/api/lebenszeichen`), Abmeldung per `sendBeacon`

### Geändert
- Server: beendet sich 45 s nach Schließen des letzten Fensters (nur `AFU_BROWSER=1`, 2 min Schonzeit, nie während Hörbuch-Berechnung)
- Portprüfung: wartet bis zu 10 s statt starrer 2 s

### Behoben
- Server lief nach Schließen des Browsers weiter, Port 3000 nach mehreren Starts belegt
- Meldung Port 3000 belegt: kein Verweis mehr auf STOP.bat, `taskkill`-Exitcode wird ausgewertet (Rechteproblem erkannt)

## [1.97.0] - 2026-09-01

### Hinzugefügt
- `version.js`: Versionsnummer aus dem CHANGELOG statt von Hand
- Ordner `release\` für fertige Setups, `Release-Hochladen.bat` zum Veröffentlichen

### Geändert
- Versionsnummer in EXE-Name, Dateieigenschaften, Apps & Features und package.json

### Behoben
- `Build-DIREKT.bat`: Abbruch mit Syntaxfehler im Dateinamen behoben (`for /f` jetzt über temporäre Datei)

## [1.94.0] - 2026-09-01

### Hinzugefügt
- Font Awesome 6.5.2 lokal im Ordner `fontawesome\` statt über CDN, kein Internetzwang
- README: acht neue Screenshots im Grey Mode

### Geändert
- Setup: 104 espeak-Stimmvarianten entfernt
- Hochladen: Schlussmeldung verweist nicht mehr auf entfernte Werkzeuge

### Behoben
- `Hochladen.bat`: node nicht gefunden, jetzt `process.execPath` statt bloßem `node`
- Hochladen: Löschungen vollständig und zuerst gelistet statt gekürzt
- `Hochladen.bat` und `GitHub-Verbinden.bat`: kein gegenseitiger Verweis mehr im Fehlerfall

## [1.88.0] - 2026-09-01

### Geändert
- Setup: fragt wieder nach dem Zielordner
- USB-Stick-Erstellung und Piper-Stimmen-Download samt aller Hinweise entfernt
- Setup verkleinert: arabische Vokalisierung und 111 fremdsprachige Wörterbücher (16,4 MB) entfernt

### Behoben
- 30 beim Ordnerwechsel liegengebliebene Dateien wiederhergestellt, per Dateigröße abgeglichen
- Neun MIT-Lizenzdateien aus `node_modules` vor versehentlichem Ausschluss bewahrt

## [1.85.0] - 2026-09-01

### Geändert
- Darstellung: Form Rund entfernt, nur noch Eckig
- Antwortfelder: Schrift, Farbe und Geometrie nach DARC-Vorbild, mit Haken und Kreuz
- Prüfungssimulator: keine Grün/Rot-Färbung, keine Ansage Richtig/Falsch
- Prüfungssimulator: angekreuzte Antwort orange, vorgelesene Antwort gelb

### Behoben
- Prüfungssimulator: Benutzerauswahl und Verlauf nach einem Durchgang wieder sichtbar (alle drei Ausstiegswege vollständig)
- Vorlese-Markierung: gelbe Hervorhebung wieder sichtbar (CSS-Spezifität)
- EXE: fehlendes Icon ergänzt

## [1.81.0] - 2026-09-01

### Hinzugefügt
- Grey Mode; Farbe und Form getrennt umschaltbar

### Geändert
- Setup: Zielordner-Abfrage, Symbol und Herausgeber-Angabe

### Behoben
- Setup: `data\*` (Lernstand) und `video_embed.json` nicht mehr mit ausgeliefert
- Setup: fehlendes `github_update.js` ergänzt (wird von `Server.js` beim Start geladen)
- START.bat: Doppelklick wirkungslos bei verwaistem Server auf Port 3000; beide Startdateien prüfen den Port vorher

## [1.77.0] - 2026-08-29

### Hinzugefügt
- Formelsammlung an der Frage: passende PDF-Seite angezeigt, Stelle markiert

## [1.76.0] - 2026-08-28

### Hinzugefügt
- `Update-Test.bat`: Probelauf der Update-Meldung ohne Download und Schreibzugriff
- README: Video zur Installation auf USB-Stick

### Geändert
- Updater: keine Auswahlabfrage mehr, Programmdateien ohne Rückfrage
- README: fester Platz auf dem Rechner, Lernstand zieht mit
- Desktop-Verknüpfung startet minimiert

### Behoben
- Start: nur noch ein Fenster statt zwei
- Sicherheitsmeldung zu blockiertem externem Zugriff entfernt, IP-Adressen gekürzt, Entfernen mit Option sperren

## [1.70.0] - 2026-08-28

### Hinzugefügt
- `GitHub-Verbinden.bat`: holt den Stand von GitHub in einen Ordner ohne `.git`
- `Zurueckholen.bat`: versehentlich gelöschte Dateien wiederherstellen

### Geändert
- README, Abschnitt Loslegen: kein Weg mehr über git clone und npm install
- Piper: Download direkt von der Quelle statt über ein Stimmen-Release

### Behoben
- `Hochladen.bat` hing nach Deinstallation von Node.js
- 19 Dateien fälschlich zum Löschen vorgemerkt (überschriebene `.gitignore`)

## [1.65.0] - 2026-08-27

### Hinzugefügt
- Betrieb ohne Installation: `Node-Holen.bat` lädt Node portabel, Prüfsumme gegen SHASUMS256.txt
- `USB-Stick-Erstellen.bat`: kompletter Trainer auf USB-Stick

### Geändert
- Repository bereinigt: von 800 Dateien und 22,6 MB auf das Nötige
- `sounds/fanfare.wav` (2,3 MB) und `bilder/youtube-vorlage.html` entfernt

## [1.63.0] - 2026-08-26

### Hinzugefügt
- Prüfungssimulator: alle sechs Prüfungsziele, Prüfungsumfang als zentrale Regel
- Repository: Vorschaubild und Anleitung

### Geändert
- Update-Prüfung beim Start: nur lokal, nur ohne laufende Runde, einmal je Stand, abschaltbar
- Direkteinstieg und Aufstockung konsequent getrennt
- Hauptseite: Prüfungsübersicht nutzt dieselbe Regel wie der Simulator

## [1.58.0] - 2026-08-26

### Hinzugefügt
- README: Screenshots von Hauptansicht, Zielwahl, Gruppenraum und Updater

### Geändert
- Lizenz: PolyForm Noncommercial 1.0.0 statt MIT (bereits Veröffentlichtes bleibt MIT)
- Repository: `Piper-Stimmen.zip` (419 MiB), alte Git-Historie und ausgediente Helfer entfernt

### Behoben
- `github_ausmisten.js`: Fehler behoben
- `BUG_REPORT.md` aus dem Repository entfernt

## [1.53.0] - 2026-08-26

### Hinzugefügt
- `DNS-Auffrischen.bat`: hilft bei negativem DNS-Cache nach Tunnelstart
- Download-Prüfung: HTML statt JSON und zu kleine Dateien werden erkannt

### Geändert
- START.bat: erst prüfen, dann fragen, dann starten; fremde Prozesse auf Port 3000 werden nie beendet
- Bezeichnung Gastgeber in Entwickler umbenannt (eine Stelle bewusst beibehalten)

### Behoben
- Startfenster schloss sich sofort wieder
- Meldung nannte nur den umständlichen Weg über den Tunnel des Entwicklers
- Portprüfung auf deutschen Systemen wirkungslos; im Zweifel wird jetzt gestartet

## [1.45.0] - 2026-08-26

### Hinzugefügt
- Angefangene Runde übersteht eine Pause und wird wiederhergestellt (nicht in Simulator und Gruppenraum)
- `Update-Pruefen.bat`: zeigt, warum ein Gast kein Update erhält
- `GitHub-Ausmisten.bat`: Entwicklerwerkzeuge aus dem Repository entfernen

### Geändert
- GitHub-Update: überschreibt keine lokal neueren Dateien mehr (dritter Zustand neuer hier)
- Update-Prüfung über Kennungen statt Download von 10 MB

### Behoben
- Prüfungsziel wählen: Zeilen reagierten nicht auf die Maus (Inline-Stile)
- Verlauf einblenden war kürzer als die Frage daneben
- Echte Vornamen aus `Index.html`, CHANGELOG und Raum-Dialog entfernt
- Update: eigene `.gitignore` wurde überschrieben

## [1.37.0] - 2026-08-25

### Hinzugefügt
- Formelsammlung und Fragenkatalog als PDF im Paket, auch über den Browser abrufbar
- Tastaturbedienung: 1–4 antworten, Enter weiter, Rücktaste zurück; Ansagen für Vorleseprogramme
- `Hochladen.bat` und `Stimmen_packen.bat` statt Anleitung

### Geändert
- Download heißt `Amateurfunk-Trainer.zip` statt `Klasse-N-Trainer.zip`
- Gruppenraum-Fenster: Download-Knopf entfernt

### Behoben
- Bildsuche: drei Varianten (`_q.svg`, `.svg`, `_q.png`) statt verschachtelter `onerror`
- `github_pruefen.js`: zwei Fehler behoben

## [1.32.0] - 2026-08-25

### Hinzugefügt
- Klassen E und A: alle fünf Prüfungswege, je eine eigene Fragendatei
- Knopf Fehler melden: vorbereitete Mail zur angezeigten Frage

### Geändert
- Sprachausgabe: nur noch Piper, Microsoft-Stimmen und stiller Rückfall darauf entfernt
- LaTeX in 219 Fragen nach Unicode umgesetzt statt KaTeX nachzurüsten
- Verlauf begrenzt, Seite wächst nicht mehr mit jeder Runde

### Behoben
- `fragen.json`: sechs Formel-Fragen repariert (NB302, NB303, NG104, NB501, NB502, NB503)
- 55 Zeilen toter Code entfernt

## [1.26.0] - 2026-08-23

### Hinzugefügt
- Hörbuch fürs Autoradio: Frage, drei Sekunden Stille, Antwort; MP3 je Lektion oder je Frage
- Hörbuch: Erzeugung im Server, happenweise kodiert, 44100 Hz

## [1.25.0] - 2026-08-22

### Hinzugefügt
- Gruppenraum: Fanfare und Konfetti beim Bestehen

### Geändert
- Verlauf: laufende Nummer entfernt (Datum, Teil, R, F, %, Ergebnis bleiben)
- Verlauf: Löschmodus mit zwei statt drei Knöpfen

### Behoben
- Gruppenraum: kein Geister-Eintrag mehr im Verlauf, jede Runde merkt sich ihren Eintrag
- Teilrunde: automatisch gewertete Fragen zählen mit
- Konfetti vor dem Fenster, fehlende Fanfare ohne Internet, Endlosschleife bei fehlender Bibliothek

## [1.20.0] - 2026-08-22

### Hinzugefügt
- Info-Fenster: Anzeige des Dateistands
- Abgleich mit dem Entwickler, getrennt nach Daten und Programmdateien
- Standwache: Banner bei veralteten Seiten
- Automatischer Abgleich beim Start, Sicherung nach `backup\`, abschaltbar mit `AFU_AUTO_ABGLEICH=0`

### Geändert
- Abgleich: `Server.js` wird nie automatisch ersetzt

### Behoben
- Gruppenraum: Ergebnis zeigt richtig, falsch und beantwortet statt nur Anzahl richtig

## [1.15.0] - 2026-08-21

### Hinzugefügt
- Prüfungstermin mit Tagespensum, je Benutzer gespeichert, Link zur BNetzA-Terminliste
- Lernen nach den 14 Lektionen des Videolehrgangs, mit Lektionsübersicht und Inhaltsverzeichnis
- Info-Knopf mit Kurzanleitung
- Verlauf: einzelne Einträge löschbar

### Geändert
- Hauptansicht aufgeräumt, Videolehrgang mit eigenem Feld und eigener Zählung
- Lektionsanzeige: offene und Gesamtzahl (z. B. 25 von 52)

### Behoben
- Kontrast: zwei Fehler an Info-Knopf und Lektionszeile

## [1.8.0] - 2026-08-20

### Hinzugefügt
- Option Gelerntes erneut prüfen: nur abgehakte Fragen, immer als Übung
- Gruppenraum und Prüfungssimulator: Option Bereits gelernte Fragen

### Behoben
- Verlauf: Gruppenraum-Runden und abgebrochene Runden werden erfasst
- Gelernte ausblenden: wirkt in allen fünf Fällen und wird wieder eingelesen
- Antworten aus früheren Runden nicht mehr mitgezählt

## [1.5.0] - 2026-08-19

### Hinzugefügt
- Fragenkatalog: Stichwortsuche

### Geändert
- Videos über YouTube; Benutzername gehört zum Benutzer-Slot

### Behoben
- YouTube-Fenster blieb leer (Fehler 153), Ursache Sicherheitsheader

## [1.4.0] - 2026-08-18

### Geändert
- Pastell Mode heißt Green Mode; Umschalt-Knopf zeigt den aktiven Modus
- Host: Fragenzahl und Bereich nachträglich änderbar, solange niemand geantwortet hat
- Chat: Textsmileys als Emoji dargestellt

### Behoben
- Chat im Dark Mode: Kontrast von 1,1:1 auf über 4,5:1
- Punkte-Leiste: Kontrastfehler in allen drei Themes
- Gruppenraum-Runden landen zuverlässig im persönlichen Verlauf
- Auswertungs-Popup erscheint nicht mehr, wenn ein anderer Teilnehmer fertig ist

## [1.3.0] - 2026-08-17

### Behoben
- Sicherheit K1: Projektordner inklusive Quellcode war über den Server abrufbar
- Sicherheit K2: Tunnel startete ohne Zustimmung
- Sicherheit K3: `/api/userdata` ungeschützt lesbar, überschreibbar und löschbar
- Sicherheit K4: `/api/start-tunnel` erlaubte Fremden, Prozesse auf dem PC zu starten und zu beenden
- Sicherheit K5: `/api/tts` für unbegrenzte Subprozesse missbrauchbar (DoS)
- Sicherheit K6: Punkte und Identität im Gruppenraum fälschbar
- K7: Server-Absturz bei fehlgeschlagenem Piper-Start
- Zufallsauswahl nicht mehr verzerrt, Raumcodes 6 statt 4 Zeichen, kein Passwort im Klartext in der URL
- Speicherwachstum, Dateikorruption bei gleichzeitigem Schreiben und TTS-Cache-Race behoben
- Einladungslink hing bei Tunnel startet noch; verwaiste Tunnel-Prozesse werden aufgeräumt

## Bekannte Einschränkungen

- Zuordnung Frage → Lektion ist thematisch: 279 von 571 Fragen hängen an der ersten Zeitmarke ihrer Lektion
- F9/F10 (Lösungen ein-/ausblenden) kollidieren mit den Aufnahme-Tastenkürzeln von Camtasia Studio, Alternative `Strg+Umschalt+L`
- Windows-ZIP ist groß, da Node, Piper und die Stimmen enthalten sind
