# Changelog

## 1.12 (code 13) – 2026-12-22

Durchsicht des ganzen Codes; jeder Fehler vorher im Browser nachgestellt.

- **Fix Kamera-Zeit:** Bei einer Bildpause über 150 ms sprang die Messzeit um Sekunden (zwei Uhren gemischt), Puls, Gesicht und Resonanz-Atmung konnten dadurch zu früh enden oder falsch rechnen. Jetzt eine Uhr für alles (`frameClock`, `frameLoop`).
- **Fix Zahlen merken:** Ein Doppeltipp auf die letzte Ziffer machte aus einer richtigen Antwort einen Fehler und startete zwei Runden zugleich.
- **Fix Hörtest:** Nach einem schnellen Tipp lief die alte Stufe weiter, der nächste Ton wurde doppelt so schnell lauter. Der Ton verstummt jetzt auch sofort beim Tippen.
- **Backup einspielen:** Der bisherige Stand wird vorher beiseitegelegt und lässt sich in den Einstellungen zurückholen (`undoImport`). Unlesbare Einträge fallen weg (`cleanDays`); ein unbekannter Test im Backup legte bisher die Startseite lahm.
- **App im Hintergrund:** Eine laufende Messung bricht mit Hinweis ab (`onHidden`), Kamera und Blitz gehen aus. Die Resonanz-Atmung behält fertige Stufen.
- **Ergebnisse sofort gesichert:** Im Morgen-Check nach jedem „Weiter“, nicht erst am Ende.
- **Reaktion und Wach-Check:** Tipps unter 100 ms zählen als zu früh (geraten), nicht als Reaktion.
- **Eigener Schnitt** zählt die letzten 14 Tage mit Messung des jeweiligen Tests. Bisher bekamen seltene Tests wie der Hörtest nie einen Schnitt.
- **Tagesbericht an HealthLog** nur noch, wenn der Tag Exportwerte hat (bisher ging bei reinen Einzeltests ein leerer Bericht hinaus).
- Kleineres: „Mehr“ heißt jetzt „Einstellungen“. Die Zurück-Geste schließt offene Fenster. Nach verweigerter Kamera kommt ein klarer Hinweis statt einer zweiten Abfrage. Leere Testauswahl wird erklärt. Kein „NaN“ bei sehr unruhigem Puls.
- Exportformat unverändert, keine Skill-Änderung nötig. Selbsttest 88/88.

## 1.11 (code 12) – 2026-12-13

- **Morgenwert geschützt:** Die erste Messung eines Tests am Tag bleibt der Tageswert (Export, eigener Schnitt, Verlauf, `lab_zeit`). Spätere Messungen desselben Tests überschreiben ihn nicht mehr, sondern stehen unter „Heute“ als „Spätere Messungen“ und lassen sich dort per „Als Tageswert“ tauschen (`keepResult`, `useLater`, Feld `spaeter` im Tag). Das Ergebnis sagt dazu, wenn heute schon gemessen wurde.
- **Oura-Vergleich:** Über HealthLog (`HealthOS.history`, ab HealthLog 1.7) kommen Oura-Nachtwerte dazu: niedrigster Puls, HRV-Schnitt und Atemfrequenz im Schlaf. Der Verlauf zeigt sie gestrichelt neben Puls, RMSSD und Atmung, mit mittlerem Abstand und ab 7 Tagen dem Gleichlauf (Korrelation). Unter „Heute“ steht der Oura-Wert der Nacht. Gerätecheck zeigt, ob die Verbindung steht. Browser-Attrappe `window.KL_FAKE_OURA`.
- **Messqualität:** Jede Messung mit Kamera oder Bewegungssensor speichert Bild- bzw. Sensorrate, Lücken in der Aufnahme, Blitz und Auflösung (`qc`, `sampleQc`, `camQc`). Steht im Ergebnis, unter „Heute“ und als Übersicht der letzten 14 Tage im Gerätecheck (`qcSummary`). Nicht im Export.
- Exportformat unverändert, keine Skill-Änderung nötig.
- Versionsanzeige in den Einstellungen stand noch auf 1.8. README nachgezogen (Gesicht, Hörtest, `lab_hoer_khz`, Datenmodell).
- Selbsttest 82/82.

## 1.10 (code 11) – 2026-12-12

- **Hörtest bis 16 kHz:** siebte Tonhöhe 16 kHz (trennt die 30er von den 40ern deutlich besser als 14 kHz). „Hörschwelle 8–14 kHz“ rechnet weiter nur bis 14 kHz, damit der Verlauf vergleichbar bleibt.
- **Höchster gehörter Ton im Export** (`lab_hoer_khz`, Textzeile „Höchster gehörter Ton: x kHz“) – für das Körper-Alter in HealthLog 2.6. Die beiden Hörschwellen bleiben draußen (unkalibriert).
- Selbsttest 67/67.

## 1.9 (code 10) – 2026-12-11

- **Hörtest** (unter „Training und Atmung“, etwa 3 min, Kopfhörer): pro Ohr 1, 2, 4, 8, 12 und 14 kHz, jeweils als Piep-Pulse von −70 dBFS in 5-dB-Schritten lauter bis zum Tippen, dann ein Kontroll-Anstieg ab 15 dB darunter (`hoerPick`). Höchstens −10 dBFS. Ergebnis: Hörschwelle 1–4 kHz, Hörschwelle 8–14 kHz, höchster gehörter Ton, Kurve je Ohr, Hinweis bei Seitenunterschied ab 10 dB, zu frühe Tipper gezählt. Werte relativ und unkalibriert (gleiche Lautstärke und Kopfhörer nötig), **nicht im Health-OS-Export**. Browser-Attrappe `window.KL_FAKE_HEAR = (ohr, hz) => dB`, `HOER_MS` abkürzbar. Selbsttest 65/65.

## 1.8 (code 9) – 2026-12-07

- **Design 2026** mit Akzent Rosé (gemeinsame Grundlage aus Breathe Well 2.9): Nachtblau mit Lichtschein, Karten ohne Rahmen, Pillen-Knöpfe, Modal mit Unschärfe. Mess-Ansicht, Reaktions-Fläche und Atem-Ball angepasst.

## 1.7 (code 8) – 2026-12-05

- **Puls per Gesicht** (Einzeltest, 40 s): Die Frontkamera misst den Puls aus feinen Farbschwankungen der Haut an Stirn und Wangen (rPPG, POS-Verfahren nach Wang et al. 2017, Puls aus dem Spektrum, Güte aus dem Signal-Rausch-Abstand). Bild mit Oval und Messflächen; das Gesicht findet die eingebaute Android-Gesichtserkennung (wie in Sehkraft). Nur Puls, keine HRV. Zum Vergleich steht die Finger-Messung vom selben Tag dabei. Nicht im Morgen-Check (lässt sich dort zuschalten) und **nicht im Health-OS-Export**.

## 1.6 (code 7) – 2026-12-05

- **Fix Resonanz-Atmung:** `rsaSwing` verwarf knappe Messfenster, wenn die Atemperiode keine ganze Zahl an Proben ergab (z. B. 5,5 pro Minute). Geprüft wird jetzt auf ganze Atemzüge, wie schon in Breathe Well. Neuer Test dafür.
- Neu gebaut mit dem apk-builder-Template vom 2026-12-05: Die gemeinsame Sicherung versucht es nach einem Fehlschlag schon nach 1 h wieder statt nach 20 h. Dazu `HealthOsBridge.history()` (HealthLog-Verlauf, ab HealthLog 1.7).
- Versionsanzeige in den Einstellungen stand noch auf 1.2.

## 1.4 (code 5) – 2026-12-02

- **Health-OS-Tagesbericht:** Körper-Labor legt den heutigen Export beim Speichern still in HealthLogs Briefkasten (`android-src/HealthOsBridge.java`, Kopie aus `../health-logger`, `window.HealthOS.send`), 1,5 s verzögert, auch einmal beim Start. Ohne HealthLog passiert nichts. Der Wrapper bindet die Klasse ein und macht HealthLog per `<queries>` sichtbar. Inhalt: `labText` des heutigen Tages.

## 1.5 (code 6) – 2026-12-03

- Neu gebaut mit dem apk-builder-Template vom 2026-12-03: **gemeinsame Sicherung über HealthLog** (ab HealthLog 1.5). Die App schickt einmal am Tag beim Öffnen still ihren Datenstand an HealthLog und kann von dort wiederhergestellt werden (`AppBackup.java`). Am App-Code nichts geändert.

## 1.3 (code 4) – 2026-11-30

Ideen aus dem Vergleich mit der freien App Lens HRV.

- Puls & HRV misst zusätzlich **SDNN** (Streuung der Schlagabstände). Steht
  in App und Verlauf, geht aber nicht in den Health-OS-Export (Format
  unverändert).
- **Signal-Ampel**: Während der Messung und im Ergebnis ein Punkt in Grün
  (ab 80 %), Gelb (ab 60 %, HRV wird gewertet) oder Rot (darunter, HRV wird
  verworfen).
- Selbsttest 54/54.

## 1.2 (code 3) – 2026-11-16

Drei Einzeltests unter "Training und Atmung". Sie gehören nicht zum
Morgen-Check und gehen nicht in den Health-OS-Export.

- Tempo-Wächter: Handy am Arm oder Bein, misst über die Neigung die Dauer
  von Heben und Ablassen je Wiederholung; Ton nach jedem Ablassen (hoch =
  langsam genug, tief = zu schnell). Ziel 2 bis 6 Sekunden.
- Trittfrequenz: Schritte pro Minute aus 30 Sekunden Laufen oder Gehen.
- Resonanz-Atmung: fünf Atemtempi (6,5 bis 4,5 pro Minute) mit Atemführung
  und Pulsmessung per Kamera; zeigt, bei welchem Tempo der Puls am
  stärksten mit dem Atem schwingt.

## 1.1 (code 2) – 2026-11-16

- Wach-Check: drei Minuten Daueraufmerksamkeit (Reaktion auf seltene
  Reize), Ergebnis Median und Aussetzer, im Export als `lab_wach_ms` und
  `lab_wach_aussetzer`. Als Einzeltest und wählbar für den Morgen-Check.

## 1.0 (code 1) – 2026-11-14

Erste Version.

- Acht Tests: Puls & HRV (Kamera), Reaktion, Tapping, Zahlen merken,
  Zittern, Balance, Sprung, Atmung.
- Morgen-Check mit wählbaren Tests, Einzeltests, Vergleich mit dem eigenen
  Schnitt, Verlauf mit Kurven.
- Gerätecheck für Bewegungssensor, Kamera und Blitz.
- Export als Text mit JSON-Block für den Health-OS-Chat, Backup.
- Android: Kamera-Berechtigung, Brücke `KlAndroid`.
