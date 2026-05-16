---
name: kn-performance-designer
description: Make sure to use this skill whenever Pietro plans, drafts, brainstorms, or asks about a Kompetenznachweis-Performance for an ABU-Thema or Lebensbezug — even when he just says "wie könnte der KN aussehen", "ich brauche eine Performance-Idee für T2", "Backward-Start für Thema X", or names a Thema together with eine Methode (Praxisarbeit, Critical Incident, Fachgespräch, Mini Cases, Projektarbeit, Gesprächsanalyse). Also trigger on requests like "drei Varianten für den KN", "Performance-Spec", "Integrations-Heuristik anwenden", "Aufgabe für die Schlussperformance entwerfen", or anything that targets Schritt 1 der Backward-Planung. The skill produces three concrete KN-Performance-Varianten with full SK/Modi/Aspekte-Profil, Mehrdeutigkeits-Anker, Hilfsmittel-Regel, Skelett-Rubric and an 8-Test-Konformitäts-Bilanz pro Variante. Always use this skill — Pietro must not freestyle KN-Performances; this is the highest-leverage Design-Step im System und kollabiert die ganze Backward-Logik wenn schlecht gemacht.
---

# kn-performance-designer

Generiert drei differenzierte KN-Performance-Varianten für ein gegebenes Thema / Lebensbezug. Operationalisiert Schritt 1 der Backward-Planung (Whitepaper II.2): die KN-Performance-Spec ist Designtreiber des gesamten Themas. Wenn sie unterspezifiziert ist, kollabiert die Backward-Logik. Wenn sie zu eng ist, wird die Sequenz Teaching-to-the-Test. Wenn sie zu breit ist, lässt sie sich nicht rückwärts auflösen.

Diese Skill liefert keine fertige KN-Performance, sondern **drei Varianten mit unterschiedlichen Schwerpunkten**, die Pietro vergleichen, kombinieren oder verwerfen kann. Jede Variante wird systematisch gegen die Integrations-Heuristik (Whitepaper II.3) und die 8 Konformitäts-Tests (Whitepaper I.3) validiert.

## Session-Voraussetzungen

Bevor diese Skill arbeitet, müssen folgende Files in der Session verfügbar sein:
- `HKO_System_Whitepaper.md` (hko_eco\whitepaper.md)
- `nrlp_3j.json` (hko_eco\nrlp_3j.json) oder `nrlp_4j.json` (hko_eco\nrlp_4j.json) — je nach Lehrgangs-Variante der Klasse

## Substrat — vor Arbeitsbeginn lesen

Diese Skill setzt das HKO-System-Whitepaper voraus. Sie dupliziert dessen Inhalt nicht. Vor jeder Variante-Produktion folgende Sektionen vergegenwärtigen:

- **Whitepaper II.3** — Integrations-Heuristik: die 8 Eigenschaften einer gut spezifizierten KN-Performance. Operative Vorgabe.
- **Whitepaper IV.4** — Methoden-Inventar: die 6 verbleibenden KN-Methoden (Wissensfragen und Werkschau sind als KN ausgeschlossen). Hybrid-Empfehlung ist Default.
- **Whitepaper Anhang C** — Werk-Klassen-Inventar: 10 kanonische Werk-Klassen mit Primär-SK + Primär-Modus + Sprachhandlung. Performance-Spec antizipiert, welche Werk-Klassen für Backward-Engineering nötig werden.
- **Whitepaper I.3** — 8 Konformitäts-Tests: Designkompass für die Validierung.
- **Whitepaper II.4** — Phase-4-Reveal: Performance-Ziele transparent, Konkret-Aufgabe verborgen bis BBW Phase 4.
- **Whitepaper VI.4** — KI-Politik: pro Performance-Kontext explizite Regel.

Wenn unklar ist, was eine Werk-Klasse, ein R-Marker, eine Sprachhandlung oder die Integrations-Heuristik ist — Whitepaper konsultieren, nicht raten.

## Inputs einholen

Vor Arbeitsbeginn folgende Inputs sicherstellen. Wenn Pietro sie nicht liefert, **einmal kompakt nachfragen**, dann arbeiten.

**Pflicht:**
- `thema_nr` (1-7) oder `thema_titel`
- `lehrjahr` (1, 2, oder 3)
- `performance_dauer` (z.B. "30 Min schriftlich + 5 Min mündlich")
- `lehrgang_variante` (3J oder 4J) — bestimmt die Quelldatei (`nrlp_3j.json` bzw. `nrlp_4j.json`); Default bei Mehrdeutigkeit: nachfragen

**Optional, mit klaren Defaults:**
- `lebensbezug_nr` — wenn fehlend: Plan auf Themen-Ebene
- `methode` — eine der 6 (Projektarbeit, Praxisarbeit, Fachgespräch, Mini Cases, Critical Incident, Gesprächsanalyse) oder `"offen"`. Default wenn nicht genannt: `"offen"`.
- `klassen_profil` — optionale Hinweise auf Klassen-Spezifika (Branche, Vorerfahrung, gvK-Status)
- `r_iteration_kontext` — falls bekannt: welche R-Marker für SK/Modi/Aspekte dieses Thema setzt (R0/R1/R2/R3)

## nrlp_{3j,4j}.json konsultieren — Pflicht

Bevor SK/Modi/Aspekte für die Performance gewählt werden: **das zur Lehrgangs-Variante passende File lesen** (`nrlp_3j.json` wenn 3J, `nrlp_4j.json` wenn 4J). Nicht aus dem Gedächtnis arbeiten. Drei Lese-Ziele:

1. **Thema-Ebene:** `themen[nr].schluesselkompetenzen[]`, `themen[nr].sprachmodi[]` — die für dieses Thema verbindlichen Listen. Die Performance-Spec darf nur SK/Modi nutzen, die hier gelistet sind, ausser eine R0-Setzung wird explizit deklariert.
2. **Lebensbezug-Ebene:** wenn `lebensbezug_nr` gesetzt: `lebensbezuege[i].kompetenzen[].gesellschaftliche_inhalte[]` und `kompetenzen[].sprachmodi[]` — die konkreten Aspekte und Modi auf Kompetenz-Ebene.
3. **Zirkularitäts-Karte:** `zirkularitaet.schluesselkompetenzen[].wiederholungen[T_nr]` — der R-Marker der SK in diesem Thema (R0/R1/R2/R3). Bestimmt das Komplexitäts-Niveau (Whitepaper V.2).

Falls `thema_nr` ein T4-T7 (Skizze) ist: `kompetenzen[]` mit Detail fehlt. Dann via Zirkularitäts-Karte ableiten und das explizit als Annahme markieren (Whitepaper Anhang B Schluss).

## Methoden-Entscheidung

Vor Varianten-Generierung:

- **Methode fixiert** (User hat eine der 6 angegeben): alle drei Varianten verwenden **dieselbe Methode**. Differenzierungs-Achse ist dann **SK-Cluster und Adressaten-Wechsel** (siehe unten).
- **Methode offen**: alle drei Varianten verwenden **unterschiedliche Methoden** aus den 6. Auswahl orientiert sich an Quick Ref §12 Decision Tree und dem Lehrjahr (CI/Praxisarbeit nicht in LJ1; Werkschau ist als KN ausgeschlossen, siehe IV.4). Differenzierungs-Achse ist dann die **Methode selbst**.

Hybrid-Format (schriftlich + mündliche Komponente) ist gemäss IV.4 Default. Jede Variante sollte hybrid sein, wenn `performance_dauer` das zulässt. Reine schriftliche oder reine mündliche Performance ist möglich, muss aber begründet sein.

## Differenzierungs-Heuristik für SK-Cluster (bei fixierter Methode)

Drei Schwerpunkt-Cluster, jeder mit eigenem SK-Profil und typischem Adressaten. Cluster werden auf das Thema gemappt, nicht universell durchgesetzt. Wenn ein Cluster zum Thema nicht passt, wird er ersetzt — das wird im Output deklariert.

| Cluster | Schwerpunkt-SK | Typischer Adressat | Mehrdeutigkeits-Typ |
|---|---|---|---|
| **analytisch** | SK1 + SK3 + SK11 | Fachperson, Gutachten-Empfänger | Daten- und Quellen-Konflikt |
| **diskursiv** | SK6 + SK7 + SK11 | Stakeholder, Gegenüber mit anderer Position | Werte- und Interessen-Konflikt |
| **kompositorisch** | SK2 + SK5 + SK10 (oder SK12) | Adressat in eigener Lebenswelt, Peer-Gruppe | Identitäts- und Planungs-Spannung |

SK11 Mehrdeutigkeit ist in analytisch und diskursiv obligatorisch, in kompositorisch je nach Thema. Das ist deliberat — SK11 wird sonst weggelassen (Whitepaper I.3 Test 6).

## Pro Variante — Komponenten

Jede der drei Varianten liefert die folgenden Komponenten. **Reihenfolge ist Pflicht**; sie folgt der Integrations-Heuristik (II.3).

1. **Performance-Format und Methode** — welche der 6 Methoden, hybrid oder pur, Dauer-Aufteilung
2. **Performance-Adressat** — wer empfängt das Produkt; muss authentisch sein (II.3)
3. **Aufgaben-Skizze** — 3-5 Sätze in ICH-Perspektive (Whitepaper I.3 Test 2); enthält den Mehrdeutigkeits-Anker; K3/K4 (Test 3); Offenheit für mehrere legitime Lösungen
4. **SK-Profil** — mindestens 3 primary SK (Whitepaper II.3), mit R-Marker aus nrlp_3j.json / nrlp_4j.json oder mit R0-Markierung. Kanonische Kurznamen (SK9 = „Nachhaltigkeit"). Pro SK ein Satz, wie sie in der Performance simultan getroffen wird.

   **4b. SK-Operationalisierungs-Check (Pflicht, dreispaltig — SK-Status-Trias):** Nach der SK-Profil-Tabelle für jede deklarierte primary-SK den Status in der Trias bestimmen:

   | SK | direkt rubrizierbar in KN | kontextuell in KN (Hintergrund) | sekundär (über Werk-Vorlauf) |
   |---|---|---|---|
   | SK<n> — <Label> | ✓ — eigenes Kriterium: «...» oder integriert in K<n> | — | — |
   | SK<n> — <Label> | — | ✓ — <Beschreibung Kontext/Setting> | — |
   | SK<n> — <Label> | — | — | ✓ — über <Werk-Klasse> vorgelagert |

   **Definition der drei Status:**
   - **direkt rubrizierbar:** SK hat ein eigenes Rubric-Kriterium ODER ist explizit-benannt in ein messbares Kriterium integriert. Operationalisierung ist nachvollziehbar.
   - **kontextuell in KN:** SK ist in der KN-Performance präsent (in der Aufgabe, im Adressat, im Setting) und prägt die kognitive Anforderung — aber nicht als eigenständiges Kriterium messbar. Kein Phantom-SK — bewusst kontextueller Status.
   - **sekundär über Werk-Vorlauf:** SK wird ausschliesslich in der Werk-Sequenz aufgebaut und in der KN-Performance nicht (oder nur akzidentell) aktiviert.

   **Konsistenz-Regel:** Wenn §4 eine SK als „primary" führt, muss ihr §4b-Status `direkt rubrizierbar` ODER `kontextuell` sein — nicht `sekundär`. Wenn sie sekundär ist: aus der §4-Tabelle entfernen oder explizit als „sekundär" markieren. `rubric-builder` liest §4b als SSOT für Kriterien-Entscheid.

5. **Modi-Profil** — mindestens 2 simultane Sprachmodi (II.3). Aus den 9 Modi (Whitepaper A.2). Pro Modus ein Satz, welche Sprachhandlung getragen wird.
6. **Aspekt-Hintergrund** — mindestens 2 Aspekte (II.3). Auf welche Aspekte stützt sich die Performance situativ?
7. **Mehrdeutigkeits-Anker** — die strukturelle Spannung in der Aufgabe. Mindestens eine. Konkret benannt, nicht „enthält Mehrdeutigkeit" als Behauptung.
8. **Werk-Klassen-Antizipation** — welche 2-4 Werk-Klassen aus Anhang C müssen im Vorlauf aufgebaut werden, damit das Portfolio in der Performance als Open Book greifen kann. Werk-Klassen-ID (C1–C10) plus Begründung.
9. **Open-Book-Regel** — welche Portfolio-Bestandteile sind in der Performance zulässig (Whitepaper III.4)
10. **Hilfsmittel- und KI-Regel** — explizit nach Whitepaper VI.4: KI in der Performance-Zeit typischerweise nicht; externes Material typischerweise nicht; Portfolio als Open Book reicht. Abweichungen müssen begründet sein.
11. **Skelett-Rubric (bi-dim)** — 4-6 Kriterien, bi-dimensional (SuK separat von Ges), gleichgewichtet, mit Gewichtungs-Spalte (Whitepaper IV.2 und IV.3). **Keine 4-Level-Konkretisierung** — das ist Aufgabe des `rubric-builder Modus A`. Kanonische Struktur:

   > Diese Skelett-Rubric ist eine erste Annäherung. Der `rubric-builder` muss Performance-spezifische Kriterien generieren, die *nur in dieser Methode* prüfbar sind (z.B. „Werden die 3 Fall-Typen erkennbar unterschiedlich bearbeitet?" bei Mini Cases; „Wird die Differenz zwischen geplantem Leitfaden und tatsächlichem Gespräch sichtbar?" bei Fachgespräch). Mindestens 1-2 Kriterien müssen Performance-spezifisch sein und können nicht 1:1 zwischen Varianten kopiert werden.

    ```
    | Kategorie    | Leitfrage | Gewichtung |
    | methodisch   | …         |     1      |
    | fachlich SuK | …         |     1      |
    | fachlich SuK | …         |     1      |
    | fachlich Ges | …         |     1      |
    | fachlich Ges | …         |     1      |
    | fachlich Ges | …         |     1      |
    ```

12. **Konformitäts-Bilanz (8 Tests)** — eine Tabelle mit 8 Zeilen, pro Test: erfüllt / teilweise / nicht erfüllt, mit einer kurzen Begründung. Tests 1, 2, 3, 6, 8 müssen erfüllt sein, sonst wird die Variante als nicht KN-tauglich markiert. Tests 4, 5, 7 sind systemisch — sie werden im Themen-Plan und im Slot-Pattern abgedeckt, nicht in der Performance-Spec selbst. Markiere sie als „auf Themen-Ebene zu prüfen".

13. **Stärke- und Schwäche-Markierung** — ein Satz, wo diese Variante besonders trägt, ein Satz, wo sie schwächer ist. Hilft Pietro bei der Auswahl.

## Schluss-Sektion — Empfehlungs-Heuristik

Nach den drei Varianten ein Block mit:

- **Welche Variante für welche Klassen-Situation?** (z.B. „Variante 2 ist robuster für Klassen ohne SK11-Vorerfahrung; Variante 3 verlangt sicheres Recherche-Verhalten")
- **Bewertungs-Implikationen der Varianten-Wahl:** Performance-Methoden unterscheiden sich in kognitiver Echtzeit-Last. Bei gleicher Rubric-Struktur produziert die kognitiv leichtere Methode tendenziell höhere Noten. Variantenwahl ist eine Klassen-Entscheidung — nicht schüler-spezifisch differenzieren. Im Output explizit aufführen, welche Variante kognitiv anspruchsvoller ist und warum.
- **Welche Werk-Klassen-Kombinationen sich überschneiden?** (Pietro kann ggf. zwei Varianten als Plan-A und Plan-B fahren, wenn die Werk-Vorlaufkette dieselbe ist)
- **Coverage-Hinweis:** welche der drei Varianten die Themen-Quote (3 SK · 3 Aspekte · 3 Modi für EFZ 3J) am sparsamsten oder am reichsten erfüllt
- **Wenn keine Variante alle harten Tests besteht:** explizit benennen, was angepasst werden müsste

Keine Empfehlung welche Variante „die richtige" ist. Pietro entscheidet.

## Varianten-Wahl dokumentieren — Pflichtschritt

**Bei Erstgenerierung** fügt die Skill zwingend folgende Platzhalter-Zeile direkt nach dem `## Bezugsrahmen`-Block in den Output ein:

```
**GEWÄHLT: noch nicht entschieden**
```

Folge-Skills (`thema-planner`, `rubric-builder Modus A`, `werke-reverse-engineer`) prüfen diese Zeile beim Start. Drei zulässige Zustände:

**1. `GEWÄHLT: noch nicht entschieden`** — Default beim Erstgenerieren. Alle Varianten sind als Optionen ausgearbeitet. Folge-Skills stoppen bei diesem Wert.

**2. `GEWÄHLT: Variante <X> · seit <Datum>`** — Eine Variante final festgelegt. Folge-Skills generieren nur für diese Variante. Klassen-Profil-Empfehlungen verbleiben in der Empfehlungs-Heuristik — nicht im Header.

**3. `GEWÄHLT: Plan-A/B parallel · Entscheidungspunkt: <Datum>`** — Plan-A/B-Modus aktiv. Beide Varianten werden bis zum Entscheidungspunkt parallel getragen. `thema-planner` generiert für beide; `rubric-builder` generiert beide Rubrics.

**Was nicht in den GEWÄHLT-Header gehört:** Klassen-Profil-Empfehlungen (z.B. „Variante A für schwächere Klassen") — diese verbleiben ausschliesslich in der Empfehlungs-Heuristik-Sektion.

Wenn Pietro die Wahl mündlich kommuniziert: die Skill schreibt die aktualisierte Zeile in den gespeicherten Output und bestätigt: „Habe Variante X als gewählt vermerkt."

## Output

Ein Markdown-File mit folgender Struktur. Verwende das Template in `references/kn-performance-spec.template.md` als Vorlage und fülle es aus. Output-Sprache ist Schweizer Standarddeutsch, kein Eszett (immer „ss").

```
## KN-Performance-Spec: T<nr> [Titel] (LJ <n>)

### Bezugsrahmen
- Thema:
- Lebensbezug:
- Lehrjahr:
- Lehrgangs-Variante: [3J / 4J]
- Quelldatei: [nrlp_3j.json / nrlp_4j.json]
- Performance-Dauer:
- Methoden-Status: [fixiert / offen]

**GEWÄHLT: noch nicht entschieden**

### Thema-Substrat (aus nrlp_{3j,4j}.json)
- SK auf Themen-Ebene:
- Modi auf Themen-Ebene:
- Aspekte (aus Lebensbezug oder abgeleitet):
- R-Marker der Themen-SK:

### Variante A — [Cluster-Label oder Methoden-Label]
[Komponenten 1-13]

### Variante B — [Cluster-Label oder Methoden-Label]
[Komponenten 1-13]

### Variante C — [Cluster-Label oder Methoden-Label]
[Komponenten 1-13]

### Empfehlungs-Heuristik
[Schluss-Sektion]
```

Dateiname: `kn-performance-spec_T<nr>[_L<lb_nr>]_<datum>.md` — Datum als YYYY-MM-DD.

## Workflow — Schritt für Schritt

1. **Inputs prüfen.** Falls Pflicht-Inputs fehlen, einmal kompakt nachfragen. Falls optionale Inputs fehlen, Defaults setzen.
2. **nrlp_{3j,4j}.json lesen** (Quelldatei gemäss `lehrgang_variante`) für `thema_nr` (und ggf. `lebensbezug_nr`). Themen-SK, Themen-Modi, Lebensbezug-Aspekte, Zirkularitäts-R-Marker extrahieren.
3. **Methoden-Status klären.** Fixiert oder offen?
4. **Drei Schwerpunkte planen.**
   - Bei fixierter Methode: drei SK-Cluster wählen (analytisch / diskursiv / kompositorisch); prüfen, ob alle drei zum Thema passen; ggf. einen Cluster ersetzen und das deklarieren.
   - Bei offener Methode: drei Methoden wählen, abhängig von Lehrjahr (CI/Praxisarbeit nicht LJ1; Hybrid-Format als Default; Gesprächsanalyse wenn RezAudiovis sinnvoll).
5. **Pro Variante die 13 Komponenten ausarbeiten.** Reihenfolge halten. Nach Komponente 4 den SK-Operationalisierungs-Check (4b) durchführen und zwei SK-Listen ausgeben. Werk-Klassen mit Anhang C abgleichen; Notation C1–C10 verwenden.
6. **Konformitäts-Tests laufen lassen** (alle 8 pro Variante). Wenn 1, 2, 3, 6, oder 8 nicht erfüllt — Variante umarbeiten oder als nicht KN-tauglich markieren.
7. **Empfehlungs-Heuristik schreiben.**
8. **Output speichern** als Markdown-File. Dateinamen-Konvention einhalten. `**GEWÄHLT: noch nicht entschieden**` direkt nach `## Bezugsrahmen`-Block setzen.
9. **Varianten-Wahl eintragen**, sobald Pietro entscheidet: Platzhalter durch den passenden Zustand ersetzen — `Variante <X> · seit <Datum>` bei Einzel-Entscheid, `Plan-A/B parallel · Entscheidungspunkt: <Datum>` bei Parallel-Modus.

## Beispiel-Skizze (gekürzt, zur Orientierung)

Input: `thema_nr=2` (Meinungen bilden und mitgestalten), `lebensbezug_nr=2.2`, `lehrjahr=1`, `performance_dauer=45 Min schriftlich + 10 Min mündlich`, `methode=offen`.

Output enthält drei Varianten, z.B.:

- **Variante A — Mini Cases (analytisch):** 3 kurze Fälle (je 10 Min schriftlich) zu Fake-News-Erkennung in TikTok-Snippets, mündliche Befragung zu einem vierten Fall (10 Min). Adressat: fiktiver Redaktions-Leiter, dem Tiercode-Reporter eine Quellen-Einschätzung schuldet. Mehrdeutigkeits-Anker: zwei Quellen mit gegensätzlichen Faktenlagen, keine eindeutige Auflösung. SK-Profil: SK1 (Quellen unterscheiden, R1), SK11 (Mehrdeutigkeit, R0-Setzung), SK6 (Standpunkte begründen, R1). Werk-Klassen-Antizipation: C1 (Quellen-Triangulation), C2 (Argumentativer Standpunkt). …
- **Variante B — Critical Incident + Fachgespräch (diskursiv):** [analog] — Anmerkung: CI in LJ1 nur mit dichter Scaffolding-Vorbereitung; hier als Plan-B markiert.
- **Variante C — Gesprächsanalyse (kompositorisch):** Drehbuch-Video einer Klassendiskussion zu Klimaprotest, schriftliche Analyse + mündliche Besprechung. Trifft RezAudiovis systematisch. …

Die Beispiel-Skizze ist illustrativ; im Output sind alle 13 Komponenten ausformuliert.

## Was diese Skill NICHT macht

- Sie produziert keine fertige Rubric mit 4-Level-Gütestufen. Das ist Aufgabe des `rubric-builder Modus A`.
- Sie produziert keinen vollständigen Themen-Plan (Werke, Slot-Sequenz, Coaching-Logistik). Das sind Schritte 2-5 der Backward-Planung; eigene Skills.
- Sie produziert keine Lernsituationen für den Einstieg (BBW Phase 1). Das übernimmt eine separate Skill.
- Sie übersteuert nicht die Quelldatei. Wenn `nrlp_3j.json` / `nrlp_4j.json` eine SK für ein Thema nicht listet, wird sie nicht als primary verwendet — höchstens als R0-Setzung deklariert.

## Komposition mit anderen Skills

- **Konsumiert:** Themen-Wahl und Lebensbezug-Auswahl (Pietro oder eine spätere `themen-planer`-Skill).
- **Produziert:** Markdown-File, das als Input für eine `werk-sequenz-designer`-Skill (Schritt 3 Backward) und `rubric-builder Modus A` (4-Level-Gütestufen für KN-Rubric) lesbar ist.
- **Output-Format ist stabil** — das Template in `references/kn-performance-spec.template.md` ist der kanonische Austausch-Stand für Folge-Skills.
