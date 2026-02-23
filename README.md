# Haushaltsbuch Webapp

## 1. Beschreibung der Anwendung
Diese Anwendung ist ein modernes, lokales Haushaltsbuch im Browser. Nutzer können monatlich Einnahmen und Ausgaben in einer frei anpassbaren Struktur aus Kategorien und Unterkategorien erfassen, ohne durch lange Formulare navigieren zu müssen. Stattdessen wird direkt in einer tabellarischen Monatsansicht gearbeitet: Ein Klick auf eine Zelle öffnet einen kompakten Dialog zum Verwalten der Einträge.

Alle Daten werden lokal im Browser gespeichert (`localStorage`). Zusätzlich gibt es verlustfreien JSON-Gesamtimport/-export für das komplette Haushaltsbuch sowie einen XLSX-Gesamtexport für Auswertung und Weiterverarbeitung.

Neben der operativen Monatsansicht gibt es eine Jahresübersicht, die Trends und Veränderungen über den Jahresverlauf sichtbar macht, ohne den Fokus auf Dateneingabe zu legen.

## 2. Features (von Haupt-Features bis Quality-of-Life)
### Haupt-Features
- Monatsbasierte Haushaltsführung mit Einnahmen und Ausgaben.
- Struktur mit Bereichen (`Einkommen`, `Fixe Ausgaben`, `Variable Ausgaben`), Kategorien und Unterkategorien.
- Dynamische Anpassung der Struktur durch den Nutzer:
- Kategorien hinzufügen, umbenennen, löschen.
- Unterkategorien hinzufügen, umbenennen, löschen.
- Zellbasiertes Arbeiten statt Formular-Hölle:
- Klick auf Betragszelle öffnet Eintragsdialog.
- Mehrere Einträge pro Zelle möglich.
- Einträge pro Zelle anlegen, bearbeiten, löschen.
- Optionaler Kommentar pro Eintrag.
- Automatische Berechnungen in der Monatsansicht:
- Gesamte Einnahmen.
- Gesamte fixe Ausgaben.
- Gesamte variable Ausgaben.
- Gesamte Ausgaben.
- Prozentanteil fixe/variable Ausgaben.
- Monatlicher Überschuss.
- Jahresübersicht als eigener Modus:
- Umschaltbar zwischen Monatsansicht und Jahresübersicht.
- Monatswerte für Einnahmen, fixe/variable Ausgaben, Gesamtausgaben, Überschuss.
- Delta-Spalten (`Δ Ausgaben`, `Δ Überschuss`) zum Vormonat.
- Jahressumme und durchschnittlicher Überschuss pro Monat.
- Vormonat-Übernahme im Zell-Dialog:
- Einzelnen Vormonatsposten in den aktuellen Monat kopieren (inkl. Kommentar).
- Alle Vormonatsposten für die Zelle in einem Klick übernehmen.
- Lokale Persistenz im Browser (`localStorage`).
- Gesamtimport/-export des kompletten Haushaltsbuchs:
- JSON-Gesamtexport.
- JSON-Gesamtimport (überschreibt den kompletten lokalen Zustand).
- XLSX-Gesamtexport via SheetJS.

### Daten- und Export-Features
- JSON-Export enthält den vollständigen App-Zustand (`schema` + `months` + Einträge).
- JSON-Import normalisiert eingelesene Daten robust auf das interne Schema.
- XLSX-Export erzeugt mehrere Blätter:
- `Schema`: Struktur von Bereichen/Kategorien/Unterkategorien.
- `Einträge`: Rohdaten aller Einträge über alle Monate inkl. Kommentar und Zeitstempel.
- `Monatsübersicht`: Aggregierte Monatskennzahlen.
- Exportdateinamen sind auf Gesamtexport ausgelegt, z. B. `haushaltsbuch_gesamt_YYYY-MM-DD.json`.

### Quality-of-Life-Features
- Responsive UI (Desktop/Mobil) mit klarer, moderner Oberfläche.
- Farbige Kennzahlenkarten für zentrale Finanzindikatoren.
- Eintragszellen zeigen gleichzeitig Summe und Anzahl der Einträge.
- Bearbeitungsmodus-Hinweis im Zell-Dialog (klarer Zustand zwischen Neu/Bearbeiten).
- Einträge werden im Dialog nach letzter Änderung sortiert angezeigt.
- Lokalisierung für Deutschland:
- Währungsformat `EUR` (`de-DE`).
- Monats- und Datumsanzeige im deutschen Format.
- Sicherheitsabfragen vor Löschaktionen (Einträge/Kategorien/Unterkategorien).
- Escape-Taste schließt Modal und Struktur-Drawer.
- Klick auf Overlay schließt Modal/Drawer.
- Robuste Fallbacks bei inkonsistenten Importdaten (IDs/Titel/Datumsfelder werden ergänzt).

## 3. Technischer Aufbau (Frameworks und Technologien)
### Architektur
- Single-Page-App in einer Datei: `index.html`.
- Keine Build-Pipeline, kein Bundler, kein Backend.
- UI, Logik und Persistenz laufen vollständig clientseitig im Browser.

### Eingesetzte Technologien
- HTML5 für Struktur.
- CSS + Tailwind CSS (CDN) für Styling und Layout.
- Vanilla JavaScript (ES6+) für State-Management, Berechnungen und Interaktion.
- Lucide Icons (CDN) für Iconografie.
- SheetJS (`xlsx.full.min.js` via CDN) für XLSX-Export.
- Browser-`localStorage` als persistente lokale Datenspeicherung.

### Datenmodell
- Zentraler Zustand `state` mit Kernbereichen:
- `version`: Schema-Version.
- `schema.buckets[]`: Strukturdefinition (Bereiche, Kategorien, Unterkategorien).
- `months`: Monatsdaten als Map mit Key `YYYY-MM`.
- Monatsdaten enthalten `entriesBySubcategoryId`, also Eintragslisten je Unterkategorie.
- Ein Eintrag enthält u. a.:
- `id`
- `amount`
- `comment` (optional)
- `createdAt`
- `updatedAt`

### Render- und Event-Konzept
- Initialisierung über `wireEvents()` und `render()`.
- `render()` ist zentrale Render-Pipeline und entscheidet anhand von `ui.viewMode` zwischen Monats- und Jahresansicht.
- Delegierte Event-Handler für dynamische Inhalte:
- Tabellenzellen.
- Eintragsaktionen im Modal.
- Strukturverwaltung im Drawer.

### Persistenz und Datenfluss
- Laden: `loadState()` liest aus `localStorage`.
- Absicherung: `normalizeState()` + `normalizeBuckets()` + `normalizeMonths()` sorgen für konsistente Struktur.
- Speichern: `saveState()` schreibt den vollständigen Zustand zurück.
- Import: JSON wird geparst, normalisiert und vollständig als neuer Zustand übernommen.

### Berechnungen
- Monatliche Aggregation über:
- `computeTotals(monthKey)`
- `bucketTotal()`
- `categoryTotal()`
- `subcategoryTotal()`
- Jahresaggregation über `computeYearOverview(year)` inklusive Delta-Berechnung zum Vormonat.

## 4. Übergabe-Abschnitt für ein anderes LLM (Projektfortführung)
### Projektstatus (Stand jetzt)
- Das Projekt ist eine funktionsfähige SPA ohne Backend in `index.html`.
- Kernanforderungen aus dem Chat sind implementiert:
- Zellbasiertes Eintragen/Bearbeiten/Löschen statt großer Formulare.
- Optionaler Kommentar pro Eintrag.
- Dynamische Strukturpflege durch Nutzer.
- Monatsansicht als primäre Arbeitsansicht.
- Zusätzliche Jahresübersicht (umschaltbar, nicht als Ersatz der Monatsansicht).
- Vormonatsposten im Zell-Dialog einzeln oder gesammelt übernehmen.
- JSON-Gesamtimport/-export und XLSX-Gesamtexport.
- Import/Export soll keine Daten verlieren; JSON-Export enthält den kompletten State.

### Wichtige fachliche Anforderungen aus dem Chat
- Monatsansicht muss erhalten bleiben und darf nicht durch die Jahresansicht ersetzt werden.
- Jahresansicht dient Überblick/Trend, nicht primär Dateneingabe.
- Interaktion soll intuitiv und zellorientiert sein.
- Nutzer möchte keine Formular-Hölle.
- Struktur muss dynamisch anpassbar bleiben (Kategorien/Unterkategorien).
- Datenhaltung aktuell lokal im Browser (`localStorage`).
- Import aktuell nur JSON erforderlich.
- Export muss JSON und XLSX unterstützen.
- Import überschreibt den lokalen Zustand vollständig.
- Export/Import wurde explizit auf Gesamt-Haushaltsbuch (nicht monatsweise) umgestellt.

### Konkrete Implementierungsdetails, die leicht übersehen werden
- Button-Texte und Dateinamen sind bereits auf „Gesamt“-Logik angepasst.
- JSON-Import nutzt `normalizeState()` und ist tolerant gegenüber unvollständigen Daten.
- Löschungen von Kategorien/Unterkategorien purgen historische Monatsdaten für die betroffenen Unterkategorien.
- In der Jahresübersicht werden Monate ohne Daten visuell abgeschwächt dargestellt.
- Delta-Färbung in der Jahresansicht ist semantisch:
- Ausgaben-Delta <= 0 grün, > 0 rot.
- Überschuss-Delta >= 0 grün, < 0 rot.

### Bekannte technische Grenzen
- Aktuell alles in einer HTML-Datei; keine Modultrennung.
- Keine automatisierten Tests.
- Keine Backend-Synchronisation, keine Mehrgeräte-Synchronisierung.
- Kein XLSX-Import (nur JSON-Import ist implementiert).
- Keine Undo/Redo-Historie.

### Empfohlene nächste Schritte für Fortführung
- Code-Aufteilung in Module (`state`, `render`, `importExport`, `calculations`, `ui`).
- Automatisierte Tests für:
- Import/Export-Roundtrip.
- Monats-/Jahresberechnungen.
- Purge-Verhalten bei Struktur-Löschung.
- Optionaler XLSX-Import mit robustem Mapping auf internes Schema.
- Optional: Duplicate-Erkennung bei „Vormonat übernehmen“ (konfigurierbar).
- Optional: Filter/Suche in der Jahresansicht und Export nur gefilterter Views.

### Hinweise für sichere Weiterentwicklung
- Bei Änderungen am Datenmodell immer `normalizeState()` kompatibel halten.
- Import/Export als verlustfreie Operationen behandeln und Roundtrips testen.
- Bei UI-Erweiterungen den zellorientierten Workflow priorisieren.
- Monat/Jahr-Umschalter darf die Monatsansicht funktional nicht degradieren.
- Bestehende IDs (`bucket/category/subcategory/entry`) nicht stillschweigend semantisch ändern.
