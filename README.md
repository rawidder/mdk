# MDK-Stellungnahme Augenheilkunde

Web-App zum Zusammenstellen von Stellungnahmen an den Medizinischen Dienst (MDK) oder an private Krankenversicherer. Sie begründet, warum eine Augenoperation stationär erfolgte und warum der Aufenthalt gegebenenfalls länger dauerte.

Die App ist eine einzige Datei (`index.html`) und läuft komplett im Browser. Patientendaten werden weder gespeichert noch versendet.

## Benutzung

### Einen Brief erstellen

1. **Briefart** wählen: Erststellungnahme oder Widerspruch.
2. **Kostenträger** wählen: GKV (Schluss mit § 8 Abs. 3 AOP-Vertrag) oder PKV (Schluss mit § 192 VVG).
3. **Falldaten** eintragen: Patient oder Patientin, Alter, Auge, OP-Datum, Eingriff aus dem Klappmenü (optional mit Phakoemulsifikation), Anästhesie, Datum des Kassenschreibens.
4. **Begründungen** anhaken. Zu jedem Baustein erscheinen nur die Felder, die er braucht, und ein Hinweis zur Dokumentation in der Akte.
5. **Prüfen:** Gelb markierte Stellen fehlen noch.
6. **Korrigieren:** Mit „Von Hand bearbeiten“ lässt sich der fertige Text direkt ändern.
7. **Übernehmen:** „Text kopieren“ und in den Briefkopf einfügen.

### Mehrere Fälle als Word-Datei

1. Fall ausfüllen und unter „Sammelmappe“ eine Kennung eintragen (Fallnummer oder Aktenzeichen der Kasse, keine Namen).
2. „Zur Mappe, nächster Fall“ klicken. Die Eingabe ist danach für die nächste Akte leer.
3. Zum Schluss „Word-Datei herunterladen“. Die Datei enthält eine Übersicht; jeder Brief beginnt auf einer neuen Seite. Offene Felder sind gelb markiert.
4. Die Datei an das Sekretariat schicken.

Alternativ übernimmt „Alle Briefe kopieren“ alle Briefe in die Zwischenablage, zum Einfügen in ein leeres Word-Dokument.

Die Sammelmappe bleibt nur bis zum Schließen der Seite erhalten. Zusätzliche Eingriffe und Unterzeichner, die über „Weitere hinzufügen …“ angelegt werden, merkt sich der jeweilige Browser.

## Bausteine

| Gruppe | Inhalt |
| --- | --- |
| A1–A13 | Warum stationär operiert wurde: häusliche Versorgung, ASA 3, funktionelle Einäugigkeit, keine Brille unter Verband, Hochrisiko-Eingriff, Antikoagulation, Anaphylaxie, Schiel-OP, Lidtumor, DCR, Kommunikation, Zuweisung, Ablehnung durch niedergelassenen Operateur |
| B1–B7 | Warum der Aufenthalt länger dauerte: Vorderkammerblutung, Hypotonie, Druckanstieg, Tamponade, Entzündung, Tensio-Profil, Erosio |
| C1–C3 | Für Widersprüche: Antwort auf Standardschreiben, Richtigstellung, Nachweis der Überwachung |

Die passende Literatur wird automatisch angehängt.

## Hinweise

- Jeder Baustein trägt nur, wenn die genannten Befunde in der Akte dokumentiert sind. Stellungnahmen vor dem Versand ärztlich prüfen.
- Die Paragrafenbezüge (§ 8 AOP-Vertrag, § 192 VVG) einmal jährlich gegen den aktuellen AOP-Vertrag prüfen.
- Für den Word-Export lädt die App die Bibliothek JSZip von cdnjs.cloudflare.com.
