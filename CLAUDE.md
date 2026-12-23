# Körper-Labor

Offline-Android-App: Selbstmessungen mit Kamera und Beschleunigungssensor
plus drei Kopf-Tests, Export für Daniels Health-OS-Chat. Reine Web-App in
einer Datei, die per [apk-builder](../apk-builder) zur APK wird. Tests,
Verfahren, Genauigkeit und Exportformat stehen in [README.md](README.md),
Versionen in [CHANGELOG.md](CHANGELOG.md).

## Build & Test

Kein Bundler, kein Build-Step. Testserver `koerper-labor` aus der
Workspace-`.claude/launch.json` (Port 8160), dann
`http://localhost:8160/web/`. `?debug=1` führt den Selbsttest aus (Konsole
und Zeile auf der Startseite, auch per `klTests()`). Er muss komplett `OK`
zeigen; er prüft die Signalverarbeitung mit künstlichen Signalen.

Im Browser gibt es weder Bewegungssensor noch Kamera. Den Ablauf trotzdem
durchspielen: in der Konsole `Cam.open` durch eine Attrappe ersetzen, die
`onFrame(t, r, g, b)` mit einem künstlichen Pulssignal füttert (der Test
rechnet mit dem übergebenen `t`, 60 s lassen sich also sofort einspielen),
per `setInterval` `DeviceMotionEvent`s mit `accelerationIncludingGravity`
auslösen, `later` auf kurze Wartezeiten kappen und per Intervall `t-go`,
`pad` und `t-next` bedienen.

APK bauen, **immer über den eigenen Wrapper**:

```powershell
cd "D:\claude code projects\koerper-labor"
.\build.ps1 -VersionName "1.1" -VersionCode 2 -Release   # signiert -> dist\koerperlabor-<v>.apk
```

Der Wrapper patcht mehr als bei den anderen Apps: CAMERA-Berechtigung im
Manifest, Anzeigename mit Umlaut in `strings.xml`, Brücke `KlAndroid`, und
einen `WebChromeClient` für `getUserMedia` (das Template hat keinen).

### Gerätetest am Pixel (seit 2026-12-23)

Immer mit `..\apk-builder\tools\pixel.mjs`, keine eigenen adb- oder uiautomator-Skripte.

1. Logik am PC prüfen (Selbsttest, Browser).
2. Testversion bauen (`.\build.ps1` ohne `-Release`) und aus `..\apk-builder` testen:
   `node tools\pixel.mjs test out\KoerperLabor-debug-<Stempel>.apk ..\koerper-labor\tools\geraetetest.mjs --shots <Ordner>`.
   Nur prüfen, was der PC nicht kann. Sie liegt mit eigenen, leeren Daten neben der echten App und wird danach gelöscht.
3. Echte App: `node tools\pixel.mjs update <release.apk>` (Update, Start, Absturz-Log).

Auch Kurz- und Nachtests laufen so: neue Prüfpunkte als Schritte in `geraetetest.mjs`, nicht als einzelne
adb-Taps mit Screenshots. In der echten App nur prüfen, was deren Daten oder Signatur braucht. Wer einen
Test beauftragt (Koordinator), schreibt das in den Auftrag.

Fehlt `tools/geraetetest.mjs`, beim ersten Gerätetest anlegen (Muster: `..\zirkus\tools\geraetetest.mjs`)
und vorher mit `pixel.mjs pc` ohne Handy proben. Vor jedem Lauf Daniel fragen, App und Umfang nennen;
ein Ja gilt für genau diesen Lauf. Cloud-Sitzungen erreichen das Handy nicht: Ablauf schreiben, Lauf offen melden.
HealthLog-Übergabe, Sicherung und Datenumzug nur an der Release-App prüfen. Details: `..\apk-builder\CLAUDE.md`.

## Konventionen

- Alles in `web/index.html`, kein Framework, kein Netzwerk, kein WebGL.
- Signalverarbeitung (`analyzePPG`, `analyzeJump`, `analyzeBreath`,
  `analyzeSteady`) bleibt frei von DOM und Sensoren und bekommt für jede
  Änderung einen Fall in `klTests()` mit künstlichem Signal.
- Sensorzugriff nur über `Cam.open()` und `motionRecorder()`.
- Jeder Test meldet über `ok(result)` oder `fail(text)`; Timer immer über
  `later()` und Aufräumen über `cleanup()`, damit ein Abbruch (Zurück-Geste)
  Kamera und Blitz sicher ausschaltet.
- Tests, bei denen man das Display nicht sieht (Atmung, Sprung, Balance),
  melden Start und Ende per Ton und Vibration.
- Die App bewertet nichts und gibt keine Empfehlungen. Angezeigt wird nur
  der eigene Schnitt (Median der letzten bis zu 14 früheren Tage, ab 3).
- Kein `confirm()`/`alert()` im Code verwenden.
- Exportfelder `lab_*` nur zusammen mit dem Skill `health-os-debrief` ändern
  (Arbeitskopie in `..\health-os-skills\`).

## Aktueller Stand

v1.0 (code 1, 2026-11-14): acht Tests, Morgen-Check, Einzeltests, Verlauf,
Gerätecheck, Backup, Export. Selbsttest 29/29; der ganze Morgen-Check lief
im Browser mit simulierten Sensoren durch. Signierte APK
`dist/koerperlabor-1.0.apk`.

**Erster Gerätetest (Pixel, 2026-11-14):** Fragen 1–3 unten sind
beantwortet: `devicemotion` liefert 60 Werte pro Sekunde, `getUserMedia`
funktioniert unter `file://` (240×320), der Blitz geht an. Im Dunkeln (ohne
Finger) kamen nur 15 Bilder pro Sekunde; die Rate bei aufgelegtem Finger ist
nicht gemessen. Pulstest: App 62 /min gegen Oura 65 /min. Sprung, Zittern,
Balance, Atmung, Signalqualität und HRV sind am Gerät noch offen.

Ursprüngliche Fragenliste (Einstellungen → Gerätecheck zeigt die ersten drei):

1. Liefert `devicemotion` im WebView unter `file://` Daten?
2. Funktioniert `getUserMedia` unter `file://` (Berechtigungsdialog kommt)?
3. Lässt sich der Blitz per `applyConstraints({advanced:[{torch:true}]})`
   einschalten? Ohne Blitz braucht die Pulsmessung eine helle Lampe.
4. Erkennt die Finger-Erkennung (Rot deutlich über Grün und Blau) den Finger,
   und übersteuert der Rotkanal?
5. Plausibilität: Puls gegen Oura oder Zählen, Sprunghöhe gegen Gefühl.

Liefert `file://` keine Kamera oder keinen Sensor, wäre der nächste Schritt,
die Seiten über `shouldInterceptRequest` unter einer https-Adresse
auszuliefern (sicherer Kontext), nicht die Tests umzubauen.

Bewusst noch nicht gebaut: Resonanzfrequenz-Suche mit Atemführung
(ursprüngliche Idee 2). Sie setzt voraus, dass die HRV-Messung am Gerät
brauchbar ist.

v1.1 (code 2, 2026-11-16): Wach-Check auf Daniels Wunsch (`TESTS.wach`,
`pvtStats`, `LAPSE_MS` = 500, `WACH_SEC` als `let`, damit er sich im Browser
abkürzen lässt). Zwei neue Messgrößen, im Skill ergänzt. Abweichung von der
üblichen 3-Minuten-Form des PVT: Aussetzer-Schwelle 500 ms statt 355 ms,
weil ein Touchscreen selbst Verzögerung mitbringt. Selbsttest 34/34, im
Browser mit verkürzter Dauer durchgespielt. APK `dist/koerperlabor-1.1.apk`.

v1.2 (code 3, 2026-11-16): Tempo-Wächter (`tempoAngle`, `tempoPhases`,
`analyzeTempo`), Trittfrequenz (`analyzeCadence`) und Resonanz-Atmung
(`rsaSwing`, `resonanzBest`; `analyzePPG` liefert dafür jetzt auch `t`,
`ibi`, `okIbi`). Alle drei sind `solo: true`: eigener Block auf der
Startseite, nicht im Morgen-Check (`CHECK_ORDER`), und ihre `METRICS` haben
kein `json`, also **kein neues `lab_*`-Feld und keine Skill-Änderung**.
`TEMPO_SEC` und `RES_SEC` sind `let` zum Abkürzen im Browser. In einer
Cloud-Sitzung gebaut, deshalb **noch keine APK**: am Laptop
`.\build.ps1 -Release` (Standardwerte 1.2 / 3). Selbsttest 51/51; alle drei
im Browser mit simulierten Sensoren durchgespielt (Kamera-Attrappe, die je
Stufe ein Pulssignal mit anderer Atemschwankung liefert).

Die Resonanz-Suche war bisher bewusst zurückgestellt, bis die HRV am Gerät
brauchbar ist. Gebaut ist sie jetzt trotzdem, auf Daniels Wunsch; sie misst
die grobe Pulsschwankung im Atemtakt, nicht RMSSD. Am Gerät offen: ob die
Kamera das fünfmal 75 s sauber liefert, wie warm der Blitz am Finger wird,
ob das Handy am Arm für den Tempo-Wächter fest genug sitzt und ob die Töne
beim Training hörbar sind, und die Trittfrequenz gegen Mitzählen.

v1.3 (code 4, 2026-11-30): SDNN (`analyzePPG` liefert `sdnn`, Metrik ohne
`json`, also nicht im Health-OS-Export) und Signal-Ampel (`qualityLight`,
`qualityDot`, Grenzen `GOOD_QUALITY` 0,8 / `MIN_QUALITY` 0,6) live und im
Ergebnis. Selbsttest 54/54; Ampel im Browser angesehen. Am Gerät offen.

Health-OS-Tagesbericht (2026-12-02): `android-src/HealthOsBridge.java` (Kopie aus
`../health-logger`, dort das Original) liefert den heutigen Export beim
Speichern still an HealthLog (`healthOsToday()` am Ende der Web-App). Format
des Exports nicht aendern, ohne den Debrief-Skill mitzuziehen. Am Geraet
ungetestet.

v1.6 (code 7, 2026-12-05): Fix in `rsaSwing` (ganze Atemzüge zählen statt `n < 3*per`, wie in Breathe Well), Test „knappes Fenster mit krummer Periode“. Neu gebaut mit Backup-Retry-Template. Selbsttest 55/55.

v1.7 (code 8, 2026-12-05): Puls per Gesicht (`TESTS.gesicht`, `FaceCam`, `faceRois`, `skinMean`, `posPulse`, `spectralHR`, `analyzeFace`; `FACE_SEC`/`FACE_SKIP` sind `let` zum Abkürzen; Güte = (snr+4)/8 dB, Schwellen `FACE_SNR0/1` nach dem Gerätetest nachjustieren). Native `faceDetect` → `window.klFace` (Kopie aus sehkraft-trainer). METRIC ohne json = kein Exportfeld, keine Skill-Änderung. Analyse braucht nur 8 s und 60 Bilder (Frontkamera bei wenig Licht ~15 fps). Selbsttest 62/62; im Browser mit nachgebauter Kamera (Canvas-Stream, 72/min) durchgespielt. **Am Gerät offen:** echte Haut/Licht, ob die Güte-Schwelle passt, Vergleich mit Finger-Puls.

v1.8 (code 9, 2026-12-07): **Design 2026**, Akzent Rosé `--acc: #FF8FA3`, `--on-acc`; gemeinsame Grundlage aus Breathe Well 2.9: CSS-Block „Design 2026“ am Ende von <style>, überschreibt nur Tokens und Bausteine (Nachtblau mit Lichtschein, Karten ohne Rahmen mit Schatten, Pillen-Knöpfe, Modal mit Blur). Im Browser geprüft. Mess-Ansicht, Reaktions-Fläche und Atem-Ball angepasst.

Geraetetest 1.7 (2026-12-05): Puls per Gesicht laeuft am Pixel („sollte passen“).

v1.9 (code 10, 2026-12-11): **Hörtest** als Solo-Test `hoer` (Details im CHANGELOG). Metriken `hoer.mid`, `hoer.hoch`, `hoer.grenze` ohne json. Selbsttest 65/65, im Browser mit Attrappe; am Gerät offen (Kopfhörer, Stereo-Trennung, sehr leise Pegel).
v1.10 (code 11, 2026-12-12): Hörtest bis 16 kHz; `hoer.grenze` geht als `lab_hoer_khz` in den Export (Körper-Alter in HealthLog 2.6). Selbsttest 67/67.
v1.11 (code 12, 2026-12-13): Morgenwert geschützt (erste Messung je Test = Tageswert, spätere in `d.spaeter`, tauschbar: `keepResult`/`useLater`), Oura-Vergleich im Verlauf über `HealthOS.history` (`ouraFromHistory`, `ouraCompare`; Attrappe `window.KL_FAKE_OURA`; Felder `ruhepuls`, `hrv`, `atemfrequenz` aus HealthLogs `row`), Messqualität `qc` je Ergebnis über `RUN.qc` (`sampleQc`, `camQc`, `qcSummary` im Gerätecheck). Export unverändert. Selbsttest 82/82, im Browser mit Kamera-, Sensor- und Oura-Attrappe durchgespielt. In der Cloud gebaut, **noch keine APK** (`dist/` hat 1.5). Am Gerät offen: ob `history()` wirklich Oura-Werte liefert.
v1.12 (code 13, 2026-12-22): Fehlerdurchsicht (Details im CHANGELOG). Kamerabilder laufen nur noch über `frameLoop`/`frameClock` (nie `mediaTime` und `performance.now()` direkt mischen); laufende Messungen melden sich mit `onHidden(...)` an; Import über `cleanDays`/`replaceAll` mit Rückweg `undoImport`. Export unverändert. Selbsttest 88/88, im Browser mit simulierter Kamera und Sensoren durchgespielt. In der Cloud gebaut, **noch keine APK**. Am Gerät offen: Abbruch im Hintergrund, Kamera-Berechtigungsdialog.
