 Automatische Desambiguierung regulärer Polysemie in MÜ-Systemen und LLMs

Dieses Forschungsprojekt untersucht die Fähigkeit von Systemen der Künstlichen Intelligenz (KI) und der Maschinellen Übersetzung (MÜ), Fälle von **regulärer Polysemie** in politisch-ökonomischen Kontexten korrekt zu desambiguieren. Die Studie führt einen kontrastiven Vergleich zwischen **Deutsch, Spanisch und Schwedisch** auf Basis des **Europarl-Parallelkorpus** durch.

##  Zielsetzung des Projekts
- Vergleich der Präzision spezialisierter MÜ-Systeme (DeepL, Google Translate, Reverso Context) mit Large Language Models (LLMs wie ChatGPT und Qwen).
- Identifikation systematischer Fehlermuster bei der Übersetzung polysemer Begriffe.
- Analyse des Einflusses von Kontext, Weltwissen und ideologischer Prägung auf die semantische Auflösung.

##  Inhalt des Repositoriums

Das Projekt umfasst die folgenden zentralen Dateien:

### 1. Analyse der Texte und Übersetzungen (`Texte_Uebersetzungen_1-3.docs`)
Diese drei Dokumente bilden die empirische Grundlage der Studie. Jeder Text stammt aus dem Europarl-Korpus und deckt ein spezifisches Themenfeld ab, um eine hohe lexikalische Varianz zu gewährleisten:
* **Text 1:** Friedensprozess im Nahen Osten (Diplomatischer Kontext; 2.171 Tokens).
* **Text 2:** Situation der Freiheit in Europa (Fokus auf Migration und Ideografen; 2.063 Tokens).
* **Text 3:** Portugal und seine Ex-Kolonien (Historisch-politischer Kontext; 2.341 Tokens).

**Jedes Dokument enthält:**
- Den spanischen Originaltext.
- Die **offizielle menschliche Übersetzung (Goldstandard)** aus Europarl.
- Die generierten Übersetzungen von: **DeepL, Google Translate, Reverso Context, ChatGPT und Qwen**.

### 2. Datenannotation und IAA-Berechnung (`Annotation_IAA.xlsx`)
Diese Excel-Datei dokumentiert den Prozess der statistischen Validierung der Polysemie-Identifikation.
- **Methodik:** Zwei Spanischlehrerinnen annotierten unabhängig voneinander Wörter als polysem (1) oder nicht-polysem (0).

### 3. Belege und Referenzen (Anhang 2)
Dieses Dokument enthält alle in der Arbeit genannten Belege. Die Belege sind fortlaufend nummeriert und geordnet, um eine transparente Überprüfung und Nachvollziehbarkeit der empirischen Daten zu gewährleisten.

##  Evaluationsmethodik
Zur Bewertung der maschinellen Übersetzungen wurde eine dreistufige Skala angewandt:
* **Kategorie A:** Identisch oder semantisch äquivalent zur menschlichen Referenz.
* **Kategorie B:** Abweichung von der Referenz, jedoch Konsistenz zwischen mehreren automatischen Systemen.
* **Kategorie C:** Fehlübersetzung oder Desambiguierungsfehler (qualitativ tiefenanalysiert).

##  Theoretischer Rahmen
Das Projekt integriert Ansätze aus verschiedenen Disziplinen:
- **Semantik:** Cruse (2004) und Renau (2025).
- **Sprachtypologie:** Talmy (2016) (*verb-framed* vs. *satellite-framed*).
- **Politische Linguistik:** Koselleck (1993), Mannheim (1963) und McGee (1980).
- **Technologie:** Vaswani et al. (2017) zur *Transformer*-Architektur.

---
**Forschungsprojekt - TFG (Bachelorarbeit)**

