# Robo-Rocky – TD-H3: Entwicklungsplan und Funktionsinventar

Stand 29.12.2026 · Phase 0: Bestandsaufnahme (nur Dokumentation)

## Ziel und Abgrenzung

- Zielgerät: **TIDRADIO TD-H3 ohne Plus**, VHF/UHF mit jeweils nur einem aktiven VFO. Die Wahl des Bandes bleibt möglich.
- Basis: [limehawk/td-h3-fw](https://github.com/limehawk/td-h3-fw), Fork `glucosedaten/TD-H3-Mod`, Ausgangscommit `971b02315950527429eb41d1c354e4b8b076e5db`.
- Entwicklung ausschließlich auf `development`. `main` bleibt unverändert. Kein automatischer Merge, keine Tags oder Releases, kein Build/Run/Flash in diesem Dokumentationspaket.
- Upstream-Lizenz MIT; Apache-2.0-Anteile und weitere Hinweise unter [LICENSE](../LICENSE), [LICENSE-APACHE](../LICENSE-APACHE), [NOTICE](../NOTICE), [FONTS](FONTS.md) erhalten. Keine ungeklärten Fremd-Firmwareteile übernehmen.
- Eigenes schlankes Design, Stabilität vor Funktionsumfang. Zuerst ein reiner RX-Kandidat; eine eventuelle spätere TX-Variante bleibt an die freigegebenen Dienste und die unveränderten Sicherheits- und Kalibrierungsvoraussetzungen gebunden.
- Decoder nur für offene, eigene oder ausdrücklich autorisierte Testsignale; keine Entschlüsselung geschützter Kommunikation. Keine Auto-Sende-Funktion.

## Gesicherter Hardware- und Speicherstand

| Ressource | Dokumentierter Stand |
|---|---|
| MCU | TA3782F, 8051-kompatibel, nominal 48 MHz laut Upstream-Recherche; exakte Chipvariante nicht vollständig identifiziert |
| Anwendungsflash | 63.488 Byte (62 KiB); Bootbereich separat, niemals verändern |
| RAM | Build-Limit 256 Byte internes RAM und 1.280 Byte XDATA; 4 KiB XRAM sind eine mögliche Familienangabe, nicht für jedes Gerät nachgewiesen |
| Display | 1,44 Zoll, 128 × 128, ST7735S-kompatibles Farb-LCD per Write-only-SPI |
| Funkchip | BK4819; vorhandene RSSI-, CTCSS/DCS- und DTMF-Signalisierungsfunktionen |
| EEPROM | AT24C64, 8 KiB; bestehende Kanal-, Kalibrierungs- und Konfigurationsstruktur erhalten |

Quelle: [HARDWARE](HARDWARE.md), [Makefile](../fw/Makefile), [DEVELOPING](DEVELOPING.md). Upstream-README nennt ca. 57 KB Firmware; das Budgetbeispiel in DEVELOPING nennt 60.815 / 63.488 Byte Flash (TX-Build), 59.909 Byte RX-Build, 1.015 / 1.280 Byte XDATA und 2.048 Byte Mindestreserve im Flash. Das Beispiel ist **kein von uns gemessener aktueller Build**. Tatsächliche Baseline und Einsparungen später identisch messen. Bootbereich, RAM-Limit, Reserven und EEPROM-Grenzen nicht erweitern, um Features hineinzuzwingen.

## R-01 – Hardware- und Recovery-Grundlage (offen)

- [x] Fork und unveränderte Main-Basis geprüft.
- [x] Entwicklungsbranch angelegt.
- [ ] Eigene Stock-Firmware für exakt diese Hardwarevariante, Kanal-/Einstellungsbackup und gerätespezifische Kalibrierung separat sichern; Wiederherstellungsweg vor erstem Geräteversuch klären.
- [ ] Offiziellen Ausgangsbuild lokal reproduzieren (SDCC 4.5, RX und normal), Emulator- und Budgetbericht dokumentieren.
- [ ] Bild-/Geräteversuch ausdrücklich abstimmen; keine automatische Übertragung auf Hardware.
- [ ] Eigene Distribution später prüfen: Upstream-Flasher mit eingebetteter Firmware und Release-Autoupdate nicht blind für den Fork übernehmen; Signaturprüfung und Vertrauensmodell erhalten, kein Umgehen von Schutzwarnungen. Keine Upstream-Schlüssel übernehmen.

## R-02 – Hauptlayout (gewünscht, noch nicht implementiert)

Single-VFO (nicht fest auf ein einziges Funkband beschränkt). Oben eine übersichtliche analoge S-Meter-Skala mit sichtbarer Nadel, S1–S9/+dB; darunter große leuchtend blaue Frequenz mit Punkt als Trennzeichen. Dunkler Hintergrund, gut lesbare helle Beschriftung, unten Betriebsart, RX/TX-Status bzw. TX-Sperre, Akkustand, gegebenenfalls genuine erkannte Standardtoninformation. Keine überladenen Anzeigen. Layout-Skizze für 128 × 128 zunächst ohne Hardware erstellen.

Der LCD-Controller hält das Bild selbst. Volles RGB565-Bild wäre 32.768 Byte, daher keine Vollbildpuffer. Skala aus einfachen Linien, feste Integer-Zeigerkoordinaten, nur begrenzten Messbereich neu zeichnen (altes Zeigerbild sauber entfernen und Skala wiederherstellen). Das bestehende `fw/lcd.c` bietet Rechteck-/Text-/Fensteroperationen. `draw_meter` und `draw_slot` existieren als C und optimierte ASM-Implementierungen; C-/ASM-Verknüpfung in `fw/Makefile` und Regressionstests beachten. Nur bestätigte RSSI-Werte anzeigen, keine erfundenen dBm/S-Werte; bestehende Kalibrierung und S-Meter-Berechnung als Ausgangspunkt. RX-Zeiger nie als HF-Sendeleistungsmesser ausgeben. Langsame, gut sichtbare Zeigerbewegung ohne Flackern ist ein Testziel, keine bestätigte Gerätefunktion.

## R-03 – Funktionsinventar und Platzgewinn

Status: "behalten" = Empfehlung/Plan; "entfernen" = vom Nutzer gewünschtes Ziel, noch nicht umgesetzt; "vereinfachen" = bestätigtes reduziertes Funktionsziel; "prüfen" = offen und nicht zur Entfernung freigegeben.

| Funktion | Ziel | Hinweis |
|---|---|---|
| Single-VFO, Bandwechsel VHF/UHF | behalten | Frequenz- und Kanalmodus auf einer aktiven Ansicht |
| Slot B / Dual Watch / zweite Anzeige / zweite PTT-Route | entfernen | UI, Periodik und Seitentaste prüfen; kein blindes Löschen gespeicherter Slot-B-Daten oder Kanalstruktur |
| NOAA Weather / WX Alert / 1050-Hz-Wetterwarnung / US-Wetterpresets | entfernen | Deutschland-Profil; Menü, Hotkey, Hintergrund-Polling, FM-Rückkehr, Tests und Datenfelder gemeinsam prüfen |
| US-spezifische GMRS/MURS/FRS-Presets und US-AUTO-Shift | entfernen | durch ein möglichst breit nutzbares All-Open-**Empfangsprofil** im nachgewiesenen Hardwarebereich ersetzen; keine Sendegrenzen oder Kalibrierungsprüfungen entfernen |
| Zusätzliche Themes | entfernen | Upstream-Standard als einzige Basis behalten und später dunkelblau umgestalten |
| Ziffern-/Schriftvarianten | vereinfachen | genau zwei gewünschte Ziffernstile: 7-Segment und Dot Art. Andere Frequenzstile nach Prüfung entfernen; notwendige Menütexte gut lesbar halten |
| VOX / VOX DELAY | entfernen | vom Nutzer am 29.12. ausdrücklich nicht benötigt; Menü, Zustandslogik, Timer, Hotkeys und Regressionstests prüfen, manuelle PTT und TX-Sperren unverändert lassen |
| Automatisches CALL ID (Morse-Aussendung) und DTMF-Sendepresets | entfernen | Nutzer bevorzugt Dekodieren und DTMF-Empfang; Standard-Empfangsfunktionen erhalten; manuelle DTMF-Sendefunktion ebenfalls als nicht benötigt prüfen |
| Prioritätskanal und BELL | entfernen | ausdrücklich bestätigt; keine periodische Prioritätsabfrage, keine lokale Rufbenachrichtigung. Normale Empfangs- und aktive Scan-Funktionen bewahren |
| Mehrere Scan-Gruppen / Gruppenverknüpfung | entfernen | eine gemeinsame Scanliste für alle Kanäle; alle gespeicherten Kanäle erhalten; keine ungeprüfte EEPROM-Migration |
| Last Heard | entfernen | Verlauf der letzten acht empfangenen Stationen nicht benötigt |
| Taschenlampe: SOS/Stroboskop | entfernen | einfache Lampe behalten |
| AUTO OFF | entfernen | automatisches Abschalten des Funkgeräts nicht benötigt; Display-Timeout, Dimmung und Batteriesparen erhalten |
| UKW-Rundfunk, Spektrum, Frequenzfinder | behalten | nützliche Empfangsfunktionen; Messaufwand getrennt bewerten |
| CTCSS, DCS N/I, DTMF RX; Tonfinder | behalten | Standard-Signalisierung; vorhandene Funktionen nicht neu erfinden |
| Kanalverwaltung, Ein-Gruppen-Scan, Frequenzscan | behalten | stabile Suche als Kernfunktion. Mehr als 199 Speicherkanäle sind ein Wunsch; EEPROM-Größe und Format/CHIRP/Rückwärtskompatibilität separat prüfen. Flash-Einsparungen erhöhen EEPROM-Kapazität nicht automatisch. |
| FM/AM/USB-RX, Squelch, ATT, Bandbreite, Steps | behalten | vorhandenen Empfängerpfad erhalten; AM/USB-Kompatibilität auf Zielgerät prüfen |
| Helligkeit, Akkustand, Energiesparen, Tastensperre | behalten | Bedienbarkeit und Stabilität |
| PC LINK / CHIRP / Backup / Restore, Bluetooth-Programmierung | behalten | Datenkompatibilität, Kalibrierung und Rückweg haben Vorrang |
| USB REMOTE | behalten | ausdrücklich gewünscht; hilfreich für automatisierte UI-Prüfung; vorhandene Sperre für Remote-PTT nicht aufheben |
| TX-Grenzen, Kalibrierung, TX-Sperren, Timeout und Busy Lock | behalten | Sicherheitsfunktionen nicht zur Platzoptimierung opfern; RX-only zuerst |
| TX-Profilumschaltung | prüfen | Nutzer korrigiert: OFF meint normales Sendefrequenzprofil, nicht vollständige TX-Sperre; ON sollte ein erweitertes Profil wählen. Keine Umsetzung freigegeben: nur nachgewiesen geeignete und berechtigte Sendebereiche mit Kalibrierung/Schutzgrenzen vorsehen. RX-only-Testbuild bleibt ohne Sendefunktion; kein pauschaler Allband-TX-Unlock. |

Quelleninventar: [komplette Menüreferenz](manual/Menu.md), [Upstream-Funktionen](../README.md), `fw/main.c`, `fw/radio.c`, `fw/scan.c`, `fw/fm.c`, `fw/bk4819.c`. Keine Einsparzahlen ohne Build. Priorität nach tatsächlicher Flash-/XDATA-/Stack-Bilanz und Tests, nicht nur nach Anzahl gestrichener Menüpunkte.

## R-04 – Empfangsdecoder (später)

- [x] Vorhandene Standardfunktionen dokumentiert: CTCSS, DCS normal/invertiert und DTMF-Anzeige.
- [ ] Hardware- und Ressourcenprüfung für weitere offene Signalisierungsprotokolle (z. B. MDC1200, 5-Ton-Ruf, CW, APRS). Noch nicht implementiert und kein Versprechen, dass diese ohne Hardwareänderung möglich sind.
- [ ] Rohsignal-Zugang nach Schaltplan prüfen: vorhandener analoger Lautsprecherpfad ist kein Nachweis digitaler Audioerfassung durch den MCU. Keine Streaming-/DSP-Änderung ohne getrennte Qualifikation.
- [ ] Keine Übernahme komplexer ATS-Mini-Decoder (FT8, JS8, SSTV etc.) in dieses kleine System ohne tragfähigen Ressourcen- und Hardwarebeleg.
- [ ] Standardton- und UI-Regressionsprüfungen, unbekannte/ungültige Signale nicht als gültige Ergebnisse anzeigen.

## R-05 – Geplante Arbeitspakete (Reihenfolge)

1. Baseline sichern und messen; unveränderten Emulator-Ausgangsstand nachweisen.
2. NOAA-Kette entfernen und tatsächliche Differenz messen; übrige Scan-/FM-Funktionen und Einstellungen regressionsprüfen.
3. Single-VFO vereinfachen, vorhandene Kanal-/EEPROM- und Kalibrierkompatibilität bewahren, messen.
4. Kleines analoges UI rendern und im Emulator testen; Zeiger, Frequenz, Lesbarkeit und Speicherbilanz.
5. Weitere Streichkandidaten gemeinsam wählen, erst danach neue Decoder-Ressourcen bewerten.
6. RX-only-Testkandidat und Rückweg prüfen; erster Flash nur nach ausdrücklicher gemeinsamer Abstimmung.

Jedes Paket: Repository/Branch/Blob-SHA vor Änderungen prüfen, fokussierter Commit, Markdown-Status und reale Testresultate, kein Main-Overwrite ohne ausdrückliche Anweisung. Alle Reserven erhalten. Kein Gerätetest als bestanden bezeichnen, solange nur Host/Emulator geprüft ist.

## Nachvollziehbarkeit der Bestandsaufnahme

Die folgenden Dateien wurden am Ausgangscommit vollständig gelesen und gegen die Git-Tree-Blob-SHA und Bytezahl abgeglichen. Quelle/Stand sind nachvollziehbar, die Angaben sind keine neue Hardwarevalidierung.

| Datei | Blob-SHA |
|---|---|
| `README.md` | `4ab5fbb6821d52f9e30f1500cca05198d9de3c2c` |
| `docs/HARDWARE.md` | `58f42fe0358e71aea8b8fb7e6ee259a4ef63a30d` |
| `docs/DEVELOPING.md` | `0d832e4ccf1b6a131cf1bb79e70d97f2996368c3` |
| `docs/manual/Menu.md` | `a1f8367c3a218ada0bbdf79a69d6daf6802faf1c` |
| `fw/Makefile` | `2a8a423c8956be21e06ce54e4e4c21d8e3e660ff` |
| `fw/main.c` | `f03401cb5eb7d1cba965f83f75b8226129aca336` |
| `fw/lcd.c` | `3f7ec31f426b8f6bb32e7318013cb014b5e2bd20` |
| `fw/asm/draw_meter.asm` | `e32c3e4f2975904bd4c30143adb55d1a09a08d97` |
| `fw/asm/draw_slot.asm` | `553fee444b43b3b852c74a635ed12f75a2c4d85f` |
| `fw/radio.c` | `bcfa26e5cb8165466d9032fa4e29466aedc4be7d` |
| `fw/scan.c` | `3636420a0a8df31882856d2432de7a23216c0d72` |
| `fw/bk4819.c` | `d456e004e7de19118587327043cb7835655554e4` |
| `tools/budget.py` | `b21ac43288b598983b1717cae02cb64ab964ba60` |
| `.github/workflows/release.yml` | `6242a2da5b08c44057c35a34b5911feb65c4254e` |

## Arbeitsprotokoll

- [x] 29.12.2026: Missverständnis zum Schalter korrigiert: gewünschte Profilumschaltung statt globaler TX-Enable; als offen dokumentiert, keine Implementierung. TX-Schutz unverändert.

- [x] 29.12.2026: Globalen TX-ENABLE-Schalter mit Standard OFF als Plan aufgenommen. ON ist keine Umgehung der vorhandenen Schutzgrenzen. Keine Firmwareänderung.

- [x] 29.12.2026: PRIORITY und BELL als zusätzliche Streichfunktionen bestätigt; All-Open-Empfang bleibt vom abgesicherten TX-Profil getrennt. Nur Dokumentation.

- [x] 29.12.2026: 54 Menüpunkte gemeinsam gesichtet. Nutzerentscheidungen zu Themes, zwei Ziffernstilen, breitem Empfangsprofil, CALL ID/DTMF-Senden, einheitlicher Scanliste, Last Heard, Taschenlampe, AUTO OFF, Bluetooth und USB REMOTE eingetragen. PRIORITY und BELL noch offen. Mehr Kanalspeicher als eigener Prüfpunkt notiert. Keine Codeänderung.

- [x] 29.12.2026: VOX und VOX DELAY auf Wunsch in die Streichliste aufgenommen; noch keine Codeänderung.

- [x] 29.12.2026: Basis-Fork, Branch und vorhandene Menü-, Hardware-, Build- und Grafikdokumentation überprüft; Dev angelegt, erste Roadmap erstellt.
- [x] Dokumentationspaket enthält ausschließlich diese neue Markdown-Datei. Keine Firmware-, Workflow-, Kalibrierungs- oder Speicherlayoutänderung.
- [ ] Baseline-Build und Nutzen-/Platzvergleich offen. Das iRadio-/Galaxy-OS-Projekt ist davon unabhängig.
