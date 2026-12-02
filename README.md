# Solace Health Clinics – Machine Learning und AI für Klinikentscheidungen

Endprojekt im Modul **„Machine Learning and AI for Data Analysis“** der Weiterbildung *AI-Powered Data Analyst* (MSIT / Masterschool).
Bearbeitet: Core ML Checkpoint (CP3), Sprint-4-Checkpoint mit AI (CP4) und – als Ergänzung – Clustering.

**Autor:** Milomir Stevanovic · **Stand:** 26.11.2026 · **Sprache:** Deutsch

---

## Worum es geht

Solace Health Clinics will kürzere Wartezeiten und weniger verpasste Termine, ohne neue Systeme einzuführen. Das Projekt beantwortet diese Fragen mit drei Datensätzen, die die Klinik schon hat. Zuerst wird jedes Modell ehrlich gegen eine Baseline bewertet (CP3). Danach werden Ergebnisse mit AI erzeugt, unabhängig geprüft und in Entscheidungen für die Klinikleitung übersetzt (CP4).

## Ergebnisse in Kürze

Die Daten zeigen **vier Hebel, die Solace selbst steuert**:

| Hebel | Befund | Grenze |
|---|---|---|
| Personal an vollen Tagen | Bei gleicher Patientenzahl ist die Wartezeit je zusätzlicher Person etwa **1,3 Minuten kürzer** (Bereich 0,8–1,8). An einem Wochenendtag sind das rund **45 Patientenminuten**. | Personal wurde nach Auslastung geplant, nicht zufällig zugeteilt |
| Erinnerungsanrufe nach Risikoliste | **24 Anrufe je 100 Patienten** erreichen im Test **8 von 13** späteren Ausfällen. Die Standardeinstellung erreicht nur 2. | Nur 13 Ausfälle im Test; ob ein Anruf wirkt, zeigt erst ein Test |
| Überbuchung nach Terminart | Neupatienten fehlen zehnmal so oft wie Follow-ups (27 % gegenüber 3 %). In Blöcken mit 3–4 Neupatienten fällt in **62–72 %** mindestens einer aus. | In 28–38 % dieser Blöcke erscheinen trotzdem alle |
| Walk-in-Kapazität | In den Slots 3 und 4 kommen mit **60–69 %** Wahrscheinlichkeit 6 oder mehr Walk-ins. | 10 Tage, Slot-Index statt Uhrzeit |

Alle Befunde sind Zusammenhänge aus Beobachtungsdaten. Empfohlen werden deshalb **befristete, gemessene Tests statt fester Regeln**.

Weitere Ergebnisse:
- Ein Patientensegment trägt **36 der 54 Ausfälle**.
- Ein positiver Strep-Schnelltest bedeutet nur zu **25 %** eine echte Erkrankung.
- Der **Versicherungstyp** wurde aus dem Modell entfernt: Er verbessert die Vorhersage nicht und birgt ein Fairness-Risiko.

## Was ist wo?

| Datei / Ordner | Inhalt |
|---|---|
| `Projektdoku_Solace_ML_v02.pdf` | **Einstieg:** vollständige Projektdokumentation – Kernbotschaft, alle Aufgaben (Evidenz → Interpretation → Empfehlung), AI-Einsatz, Empfehlungen, Ablehnungsregister, Methodenhinweis |
| `praesentation/` | Präsentation (21 Folien, PDF)|
| `01_CP3_Theorie_v02.ipynb` | CP3 Fragen 1–3: Was ist ML, überwacht vs. unüberwacht, Klassifikation vs. Regression – je mit Solace-Beispiel und Plot |
| `02_CP3_Klassifikation_no_show_v02.ipynb` | CP3 Aufgabe 4: no_show vorhersagen – Baseline, 4 Modelle, wiederholte Kreuzvalidierung, Schwellenwert |
| `03_CP3_Regression_wait_time_v02.ipynb` | CP3 Aufgabe 5: wait_time vorhersagen – Baseline, Modelle, Kreuzvalidierung, Fehlerband |
| `04_CP4_Wahrscheinlichkeit_v02.ipynb` | CP4 Aufgabe 1: Binomial (Überbuchung), Bayes (Strep-Test), Poisson (Walk-ins), Gamma vs. Normal (Wartezeit) |
| `05_CP4_MLR_mit_AI_v02.ipynb` | CP4 Aufgabe 2: multiple Regression, Störfaktor Personal/Patienten, Diagnostik, AI-Prüfung |
| `06_CP4_Klassifikation_mit_AI_v02.ipynb` | CP4 Aufgabe 3: Anrufliste, Break-even ohne erfundene Kosten, Fairness-Audit, AI-Prüfung |
| `07_Clustering_v01.ipynb` | Patientensegmente mit K-Means und Ward, Stabilität, Vergleich als Anrufliste |
| `prompt_log_v06.md` | AI-Nachweis: 12 Prompts an Microsoft Copilot mit Ergebnis, Prüfung, Befund und Korrektur |
| `ai_antworten/` | Copilot-Antworten im Wortlaut |
| `ergebnisse/` | Zahlenübersicht je Notebook (JSON) – einzige Quelle für Zahlen in Doku und Präsentation |
| `data/` | Die drei Datensätze |

**Leseempfehlung:** Präsentation → Projektdoku → Notebooks.

## Daten

| Datensatz | Umfang | Verwendet in |
|---|---|---|
| `solace_daily_ops.csv` | 90 Kliniktage: geplante Patienten, Personal, Wochenende, mittlere Wartezeit | 01, 03, 05 |
| `solace_patient_profiles.csv` | 400 Patienten, davon 54 Ausfälle (13,5 %) | 01, 02, 06, 07 |
| `solace_sprint1_patient_log.csv` | 630 Besuche an 10 Tagen | 04 |

Die Spalte `true_segment` dokumentiert die Gruppe, aus der ein Patient bei der Datenerzeugung stammt. Sie wurde **nie als Merkmal** verwendet, nur nachträglich als Prüfstein in Notebook 01 und 07.

## Vorgehen und Qualitätssicherung

- **Einheitliches Setup:** Seed 42, Testanteil 25 %. Regression 67/23 Tage, Klassifikation stratifiziert 300/100 Patienten.
- **Ehrliche Bewertung:** immer gegen eine Baseline. Modellwahl per wiederholter Kreuzvalidierung; der Schwellenwert kommt aus Vorhersagen außerhalb der jeweiligen Trainingsdaten (Out-of-Fold); das Testset wird nur einmal genutzt.
- **Unsicherheit wird mitgeliefert:** Konfidenzintervalle (Bootstrap, Wilson, statsmodels).
- **Jede Aussage im Text wird im Code geprüft** (`assert`). Die Kurswerte aus den Lektionen sind exakt reproduziert.
- **Zahlenabgleich:** Jede Zahl in Doku und Präsentation wurde mechanisch gegen die Notebook-Ausgaben abgeglichen.

## AI-Einsatz (Offenlegung)

- Für CP4 bekam Microsoft Copilot 12 Prompts, jeden in einem eigenen Chat ohne Projektkontext. Die Prompts wurden mit Unterstützung von Claude entworfen, von mir geprüft und in Microsoft Copilot ausgeführt.
- Jede Antwort wurde gegen eine eigene Referenzanalyse geprüft (5-Punkte-Protokoll aus Sprint 4).
- Ergebnis: 6 von 12 Antworten waren ohne wesentlichen Fehler. Die Zahlen stimmten meist; Fehler lagen in kausaler Sprache, erfundenen Textzahlen und ungeprüften Annahmen.
- Claude wurde außerdem für Code- und Textentwürfe genutzt. Modellwahl, Schwellenwerte, Auswahl der Befunde und Empfehlungen wurden von mir geprüft und verantwortet.

Details stehen in `prompt_log_v06.md` und im Methodenhinweis der Projektdoku.

## Reproduzieren

```bash
pip install -r requirements.txt
jupyter notebook          # Notebooks im Hauptordner öffnen und von oben nach unten ausführen
```

- Die Notebooks erwarten `data/`, `ergebnisse/` und `ai_antworten/` im selben Ordner.
- Jedes Notebook läuft für sich und schreibt seine Zahlenübersicht neu nach `ergebnisse/`.

Verwendete Versionen: Python 3.13, pandas 3.0.5, numpy 2.5.3, scikit-learn 1.9.1, statsmodels 0.15.0, scipy 1.18.1, matplotlib 3.11.2.

Daten-Fingerabdrücke (SHA-256, erste 12 Zeichen):
`solace_daily_ops.csv` ae73148737e9 · `solace_patient_profiles.csv` 137f8bbd9d10 · `solace_sprint1_patient_log.csv` 20d969081229

## Einschränkungen

- Beobachtungsdaten: Die Befunde zeigen Zusammenhänge, keine gemessenen Wirkungen.
- Die Testsets sind klein (23 Tage, 13 Ausfälle).
- Die Daten enthalten kein Datum; das Besuchsprotokoll umfasst nur 10 Tage.
- Kosten für Anrufe, leere Termine und Personal sind nicht in den Daten.
- Es sind Kursdaten: Die Ergebnisse gelten für diese Daten, nicht automatisch für andere Kliniken.

## Versionierung

Die Dateinamen tragen ihre Versionsnummer; im Repository liegt jeweils die finale Version.
