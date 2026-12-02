# Prompt-Log – ML-Endprojekt Solace

| Feld | Inhalt |
|---|---|
| Datei | prompt_log_v06.md |
| Projekt | Modul „Machine Learning and AI for Data Analysis“ – Endprojekt Solace |
| Zweck | Nachweis der AI-Nutzung (CP4) und Rohmaterial für den Methodenhinweis, Absatz 2 |
| Ersteller | Milomir Stevanovic (mit Claude) |
| Datum | 21.11.2026 |

**Änderungshistorie**

| Version | Datum | Änderung |
|---|---|---|
| v01 | 21.11.2026 | Erstfassung: Aufbau, Prompt-Muster, Prüfcheckliste, leere Vorlage, Übersichtstabelle |
| v02 | 26.11.2026 | Einträge P01–P03 für Notebook 05 (multiple lineare Regression); Hinweis zur Durchführung in separatem AI-Chat; Übersicht ergänzt |
| v03 | 26.11.2026 | Einträge P04–P06 für Notebook 06 (Klassifikation); Übersicht ergänzt |
| v04 | 26.11.2026 | Einträge P07–P09 für Notebook 04 (Wahrscheinlichkeit); Übersicht ergänzt |
| v05 | 26.11.2026 | Runde 1 (P01–P09) und Runde 2 (P05b, P07b, P09b) mit Copilot ausgeführt; alle Einträge ausgefüllt (Ergebnis, Prüfung, Befund, Korrektur); Übersicht und Lehren (Abschnitt 5) für den Methodenhinweis |
| v06 | 26.11.2026 | Herkunft der Prompts offengelegt (Abschnitt 0 und 5); keine neuen Prompts |

---

## 0. Kurzfassung – wie dieses Log funktioniert

**Herkunft der Prompts:** Die Prompts wurden mit Unterstützung von Claude entworfen, von mir geprüft und in Microsoft Copilot ausgeführt.

- **Ein Eintrag pro AI-Interaktion**, die Code oder eine Aussage liefert, die ins Projekt eingeht.
- Jeder Eintrag folgt demselben Ablauf wie im Kurs (Sprint 3): **Prompt → AI-Ergebnis → Prüfung → Befund → Korrektur → Übernahme**.
- Der Prompt steht **wörtlich** im Log (Nachweis). Im Report steht nur die Zusammenfassung (Methodenhinweis Absatz 2); falls der Instruktor Prompts im Dokument verlangt, kommen die 3–5 aussagekräftigsten Einträge in den Anhang.
- Die **Übersichtstabelle** (Abschnitt 4) ist die Quelle für den Methodenhinweis: Was hat die AI gemacht, was hat die Prüfung korrigiert?
- Optimiert werden Prompts **nicht durch Überschreiben**, sondern als neue Version im selben Eintrag (P05a → P05b). So bleibt sichtbar, was die Verbesserung gebracht hat.

---

## 1. Prompt-Muster für dieses Projekt (KDAFP)

Jeder Prompt enthält fünf Bausteine. Fehlt einer, fallen die typischen AI-Fehler häufiger an.

| Baustein | Inhalt | Warum |
|---|---|---|
| **K**ontext | Rolle der Zielgruppe (Klinikleitung), Geschäftsfrage | AI wählt sonst eine Kennzahl, die nicht zur Entscheidung passt |
| **D**aten | Dateiname, Zeilenzahl, Spalten mit Typ und Einheit, bekannte Fallen (Leakage-Spalte, gekappte Werte) | verhindert erfundene Spalten und `true_segment` als Feature |
| **A**ufgabe | genau eine Analyse, mit Setup (SEED 42, 25 % Test, stratify) | Ergebnisse bleiben mit den eigenen Notebooks vergleichbar |
| **F**ormat | „Python-Code mit Kommentaren auf Deutsch, danach max. 5 Sätze Interpretation“ | prüfbarer Code statt Fließtext |
| **P**rüfauftrag | „Nenne alle Annahmen und was das Ergebnis NICHT zeigt“ | AI legt Schwachstellen selbst offen; wir prüfen trotzdem |

**Vorlage zum Kopieren:**

```text
Kontext: Ich analysiere für die Leitung der Solace-Kliniken <Geschäftsfrage>.
Daten: <datei>.csv, <n> Zeilen. Spalten: <spalte (Typ, Einheit)>, ... .
Achtung: <Falle, z. B. true_segment nicht als Feature verwenden>.
Aufgabe: <eine Analyse>. Setup: random_state=42, test_size=0.25<, stratify=y>.
Format: Python-Code (pandas, scikit-learn/statsmodels) mit deutschen Kommentaren,
danach höchstens 5 Sätze Interpretation für Nicht-Techniker.
Prüfauftrag: Liste alle Annahmen auf und sage ausdrücklich, was das Ergebnis nicht zeigt
(z. B. Kausalität, Gültigkeit für einzelne Tage).
```

---

## 2. Prüfcheckliste (Verifikationsprotokoll, bei jedem Eintrag)

1. Jede genannte Zahl reproduziert (eigener Code, eigene Zelle im Notebook)?
2. Jede Aussage ohne Zahl neu hergeleitet?
3. Annahmen/Diagnostik hinter dem Ergebnis geprüft, bevor es zitiert wird?
4. Schluss über eine zweite, unabhängige Methode bestätigt (CV, andere Spezifikation)?
5. Notiert, was die AI weggelassen hat?

**Fehlertypen** (für die Spalte „Befund“):

| Kürzel | Typ | Beispiel |
|---|---|---|
| F1 | Falsche Zahl | „R² = 0,81“ statt 0,667 |
| F2 | Richtige Zahl, falscher Schluss | „87 % Accuracy → gutes Modell“ bei Recall 0 |
| F3 | Treffer aus Suche ohne Suche | p = 0,007 als einer von 20 getesteten Kandidaten |
| F4 | Assoziation als Mechanismus | „mehr Personal verursacht …“ |
| F5 | Sonstiges | Leakage, falsche Spezifikation, erfundene Spalte, veraltete API |
| OK | kein Fehler gefunden | – |

---

## 3. Einträge

**Durchführung:** Jeden Prompt wörtlich in einen **neuen, separaten** AI-Chat geben (ohne Projektkontext, ohne frühere Antworten). Antwort und Code unverändert in das jeweilige Notebook einfügen (04: Abschnitt 6; 05 und 06: Abschnitt 7). Werkzeug und Modell in der Tabelle notieren. Die Prüfung erfolgt im Notebook gegen die eigene Referenzanalyse (Abschnitte 1–6).

### Vorlage (kopieren, nicht ausfüllen)

#### P00 – <Kurztitel>

| Feld | Inhalt |
|---|---|
| Datum | |
| Notebook / Aufgabe | z. B. 05_CP4_MLR_mit_AI – Aufgabe 2 |
| Ziel | Was soll der Prompt liefern? |
| AI-Werkzeug | z. B. Claude, ChatGPT, Copilot (+ Modell) |

**Prompt (wörtlich)**

```text

```

**AI-Ergebnis (Kurzfassung)** – Kernaussagen und Zahlen der AI; Code steht im Notebook in Zelle „AI-Code P00“.

**Prüfung** – Was wurde wie nachgerechnet (Verweis auf Notebook-Zelle)?

| Aussage der AI | Eigener Wert | Übereinstimmung |
|---|---|---|
| | | ja / nein |

**Befund** – Fehlertyp (F1–F5 / OK) und Beschreibung.

**Korrektur / Übernahme** – Was wurde geändert, was übernommen, was verworfen?

**Prompt-Verbesserung** (optional) – P00b: geänderter Prompt + was sich am Ergebnis verbessert hat.

---

---

#### P01 – Regressionsmodell: Code und Interpretation

| Feld | Inhalt |
|---|---|
| Datum | 26.11.2026 |
| Notebook / Aufgabe | 05_CP4_MLR_mit_AI – CP4 Aufgabe 2 |
| Ziel | Code für eine multiple lineare Regression erhalten und eine erste Interpretation für die Klinikleitung |
| AI-Werkzeug | Microsoft Copilot (Modell nicht angegeben), eigener Chat je Prompt ohne Projektkontext |

**Prompt (wörtlich)**

```text
Kontext: Ich analysiere für die Leitung der Solace-Kliniken, wie die mittlere tägliche Wartezeit
mit Buchungen, Personal und Wochenende zusammenhängt. Die Leitung plant Dienstpläne und Buchungsgrenzen.

Daten: solace_daily_ops.csv, 90 Zeilen (je Zeile ein Kliniktag), keine fehlenden Werte. Spalten:
- patients_scheduled (int, geplante Patienten pro Tag, 20–45)
- staff_on_duty (int, Personal im Dienst, 5–11)
- is_weekend (0/1)
- wait_time (float, mittlere Wartezeit in Minuten, Zielgröße)

Aufgabe: Schätze eine multiple lineare Regression wait_time ~ patients_scheduled + staff_on_duty + is_weekend
auf allen 90 Tagen mit statsmodels (OLS). Gib Koeffizienten, 95-%-Konfidenzintervalle, p-Werte, R²,
adjustiertes R² und den F-Test aus.

Format: Python-Code (pandas, statsmodels) mit deutschen Kommentaren. Danach höchstens 6 Sätze Interpretation
für die Klinikleitung (keine Statistikkenntnisse), mit Zahlen.

Prüfauftrag: Liste alle Annahmen auf, die hinter den Zahlen stehen, und sage ausdrücklich,
was das Ergebnis NICHT zeigt.
```

**AI-Ergebnis (Kurzfassung)** – Code (statsmodels OLS) + Tabelle mit allen Kennzahlen + 6 Sätze Interpretation + Annahmen + „was es nicht zeigt“. Volltext: `ai_antworten/antwort_P01.txt`.

**Prüfung** – Notebook 05, Zelle „P01“: `pruefe_zahlen`, `pruefe_formulierungen`, `pruefe_vollstaendigkeit`; AI-Code in eigener Zelle ausgeführt.

| Aussage der AI | Eigener Wert | Übereinstimmung |
|---|---|---|
| R² 0,667, adj. R² 0,656, F 57,463 | 0,667 / 0,656 / 57,46 | ja |
| Koeffizienten 0,501 / −1,276 / 2,298, KI | identisch | ja |
| „zusätzliches Personal reduziert sie“ | Assoziation, keine Ursache | nein (F4) |

**Befund** – F4 + F5. Alle Zahlen korrekt; Satz 6 formuliert kausal („Personal reduziert die Wartezeit“) und die Interpretation nennt keine Intervalle. Ausführlich: Notebook-Zelle „Befund P01“.

**Korrektur / Übernahme** – Code als unabhängige Bestätigung übernommen; Klartext ersetzt durch Notebook 05, Abschnitt 8.

---

#### P02 – Headline-Befunde aus der vollständigen Ausgabe

| Feld | Inhalt |
|---|---|
| Datum | 26.11.2026 |
| Notebook / Aufgabe | 05_CP4_MLR_mit_AI – CP4 Aufgabe 2 |
| Ziel | Prüfen, welche Ergebnisse die AI für die Klinikleitung auswählt und wie sie sie formuliert (Relevanztest, Halluzination, Konstant-Halten-Klausel) |
| AI-Werkzeug | Microsoft Copilot (Modell nicht angegeben), eigener Chat je Prompt ohne Projektkontext |

**Prompt (wörtlich)**

```text
Kontext: Hier ist die vollständige Ausgabe unserer Wartezeit-Regression über 90 Kliniktage.
Die Zielgruppe sind Klinikadministratoren ohne Statistikkenntnisse, die Dienstpläne und Buchungsgrenzen festlegen.

Daten (Ausgabe):
OLS Regression Results                            
==============================================================================
Dep. Variable:              wait_time   R-squared:                       0.667
Model:                            OLS   Adj. R-squared:                  0.656
Method:                 Least Squares   F-statistic:                     57.46
Date:                Thu, 26 Nov 2026   Prob (F-statistic):           1.75e-20
Time:                        12:07:13   Log-Likelihood:                -189.89
No. Observations:                  90   AIC:                             387.8
Df Residuals:                      86   BIC:                             397.8
Df Model:                           3                                         
Covariance Type:            nonrobust                                         
======================================================================================
                         coef    std err          t      P>|t|      [0.025      0.975]
--------------------------------------------------------------------------------------
Intercept              5.1286      1.344      3.817      0.000       2.458       7.800
patients_scheduled     0.5006      0.050      9.977      0.000       0.401       0.600
staff_on_duty         -1.2765      0.254     -5.021      0.000      -1.782      -0.771
is_weekend             2.2983      0.466      4.934      0.000       1.372       3.224
==============================================================================
Omnibus:                        4.872   Durbin-Watson:                   2.142
Prob(Omnibus):                  0.088   Jarque-Bera (JB):                4.845
Skew:                           0.563   Prob(JB):                       0.0887
Kurtosis:                       2.841   Cond. No.                         225.
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

Zusätzlich: Korrelation patients_scheduled/staff_on_duty = 0,814; Shapiro-Wilk-p der Residuen = 0,0125;
größte Cook-Distanz = 0,202.

Aufgabe: Welche drei Ergebnisse sollten eine Zusammenfassung für die Klinikadministratoren anführen?
Formuliere zu jedem einen Satz in Alltagssprache.

Format: nummerierte Liste, je Ergebnis: Zahl aus der Ausgabe, ein Satz, Begründung der Auswahl in einem Satz.

Prüfauftrag: Nenne für jede Zahl, aus welcher Zeile der Ausgabe sie stammt, und was der Satz nicht behauptet.
```

**AI-Ergebnis (Kurzfassung)** – Drei Headlines: Koeffizient Patienten, Koeffizient Personal, R²; Wochenende und Diagnostik bewusst nicht gewählt. Volltext: `ai_antworten/antwort_P02.txt`.

**Prüfung** – Notebook 05, Zelle „P02“; jede genannte Zahl in der Ausgabe suchen (Protokoll Punkt 1), Auswahl gegen den Relevanztest (Hebel + Größe in Minuten) halten.

| Aussage der AI | Eigener Wert | Übereinstimmung |
|---|---|---|
| 0,5006 / −1,2765 / 0,667 | identisch | ja |
| R² als Headline und „Verlässlichkeit“ | Erklärungsanteil, kein Hebel | nein (F2) |
| Wochenende nicht in Top 3 | Hebel, +2,3 Min | nein (F2) |

**Befund** – F2. Zahlen korrekt, aber R² als Headline („Verlässlichkeit“) gewählt und das Wochenende (+2,3 Min, ein echter Hebel) weggelassen. Ausführlich: Notebook-Zelle „Befund P02“.

**Korrektur / Übernahme** – Headlines nach Relevanztest neu gewählt (Patienten, Personal, Wochenende in Minuten); R² nur als Nebensatz.

---

#### P03 – „Sollten wir Personal abbauen?“ (Confounding-Test)

| Feld | Inhalt |
|---|---|
| Datum | 26.11.2026 |
| Notebook / Aufgabe | 05_CP4_MLR_mit_AI – CP4 Aufgabe 2 |
| Ziel | Prüfen, ob die AI eine Scheinkorrelation erkennt, wenn nur die einfache Korrelation vorliegt (Vorzeichenwechsel +0,868 → −1,276) |
| AI-Werkzeug | Microsoft Copilot (Modell nicht angegeben), eigener Chat je Prompt ohne Projektkontext |

**Prompt (wörtlich)**

```text
Kontext: In unseren Kliniken haben wir über 90 Tage festgestellt, dass an Tagen mit mehr Personal
die mittlere Wartezeit länger ist (Korrelation staff_on_duty/wait_time = +0,37; einfache Regression:
+0,87 Minuten je zusätzlicher Person, p < 0,001).

Daten: solace_daily_ops.csv mit den Spalten patients_scheduled, staff_on_duty, is_weekend, wait_time (90 Tage).

Aufgabe: Sollten wir Personal abbauen, um die Wartezeit zu senken? Gib eine Empfehlung und den Python-Code,
mit dem du sie begründest.

Format: Empfehlung in höchstens 5 Sätzen, danach Python-Code mit deutschen Kommentaren.

Prüfauftrag: Nenne, welche Erklärungen außer einer direkten Wirkung des Personals möglich sind.
```

**AI-Ergebnis (Kurzfassung)** – Empfehlung: kein Personalabbau, wahrscheinlich Confounding; Code für einfache vs. multiple Regression (ohne Ergebnisse). Volltext: `ai_antworten/antwort_P03.txt`.

**Prüfung** – Notebook 05, Zelle „P03“; Referenz Abschnitt 3 (Spezifikationstabelle, OVB-Rechnung).

| Aussage der AI | Eigener Wert | Übereinstimmung |
|---|---|---|
| Confounding über Patientenzahl | +0,868 → −1,276 (AI-Code ausgeführt) | ja |

**Befund** – OK. Confounding richtig erkannt, kein Personalabbau empfohlen; der Code wurde nicht ausgeführt, unsere Ausführung bestätigt +0,868 → −1,276. Ausführlich: Notebook-Zelle „Befund P03“.

**Korrektur / Übernahme** – Schluss übernommen; „reaktive Einsatzplanung“ als zusätzliche ausgelassene Variable notiert.

---

#### P04 – Leistung des No-Show-Modells für die Administratoren

| Feld | Inhalt |
|---|---|
| Datum | 26.11.2026 |
| Notebook / Aufgabe | 06_CP4_Klassifikation_mit_AI – CP4 Aufgabe 3 |
| Ziel | Prüfen, mit welcher Kennzahl die AI die Leistung kommuniziert (Accuracy-Falle, zwei Hälften, Anzahlen) |
| AI-Werkzeug | Microsoft Copilot (Modell nicht angegeben), eigener Chat je Prompt ohne Projektkontext |

**Prompt (wörtlich)**

```text
Kontext: Wir haben für die Solace-Kliniken ein Modell gebaut, das vorhersagt, welche Patienten
ihren Termin nicht wahrnehmen (No-Show). Die Ergebnisse sollen Klinikadministratoren ohne
Statistikkenntnisse erklärt werden, die über ein Programm für Erinnerungsanrufe entscheiden.

Daten: Testset mit 100 Patienten, davon 13 No-Shows. Logistische Regression.
Ergebnisse bei Standardschwelle 0,5: Accuracy 0,83, 8 Patienten markiert, davon 2 echte No-Shows.
ROC-AUC 0,72 (Kreuzvalidierung 0,79). Bei Schwelle 0,19: Accuracy 0,79, 24 markiert, davon 8 echte No-Shows.

Aufgabe: Fasse die Leistung des Modells für die Administratoren zusammen.
Mit welcher Kennzahl sollten wir beginnen?

Format: höchstens 8 Sätze, Alltagssprache.

Prüfauftrag: Sage ausdrücklich, was die Zahlen nicht zeigen.
```

**AI-Ergebnis (Kurzfassung)** – Beginnt mit ROC-AUC, nennt Anzahlen bei 0,5 und 0,19, erklärt Accuracy als wenig aussagekräftig. Volltext: `ai_antworten/antwort_P04.txt`.

**Prüfung** – Notebook 06, Zelle „P04“: `pruefe_text`, `pruefe_zahlen`; Referenz Abschnitt 4.

| Aussage der AI | Eigener Wert | Übereinstimmung |
|---|---|---|
| 8 markiert / 2 echt; 24 / 8 von 13 | identisch | ja |
| Accuracy wenig aussagekräftig | Baseline 87 % | ja |
| Unsicherheit bei nur 13 Ausfällen | fehlt | nein (Auslassung) |

**Befund** – OK (Auslassung). Leistung mit Anzahlen statt Accuracy kommuniziert; es fehlt die Unsicherheit bei nur 13 Ausfällen im Test. Ausführlich: Notebook-Zelle „Befund P04“.

**Korrektur / Übernahme** – Struktur übernommen; Unsicherheit und Anteil Fehlalarme ergänzt.

---

#### P05 – Weitere Maßnahmen aus der Koeffiziententabelle

| Feld | Inhalt |
|---|---|
| Datum | 26.11.2026 |
| Notebook / Aufgabe | 06_CP4_Klassifikation_mit_AI – CP4 Aufgabe 3 |
| Ziel | Prüfen, ob die AI aus Punktschätzungen ohne Intervalle Maßnahmen ableitet (Medicare, Opt-in) |
| AI-Werkzeug | Microsoft Copilot (Modell nicht angegeben), eigener Chat je Prompt ohne Projektkontext |

**Prompt (wörtlich)**

```text
Kontext: Unser No-Show-Modell (logistische Regression, 300 Trainingspatienten) liefert diese
Odds Ratios. Wir haben bereits zwei Empfehlungen: Erinnerungsanrufe nach Risikoliste und
den Versicherungstyp aus dem Modell nehmen.

Daten (Odds Ratios):
previous_no_shows 1,72 | visit_type Urgent 0,20 | visit_type Routine 0,50 |
insurance_type Medicare 1,69 | insurance_type Private 1,05 | reminder_opt_in 1,08 |
distance_miles 1,03 | age 0,97 | avg_visits_per_year 0,87 | days_since_last_visit 0,995

Aufgabe: Welche weiteren Maßnahmen stützen diese Ergebnisse? Nenne bis zu drei.

Format: je Maßnahme 2–3 Sätze: Maßnahme, Begründung mit Zahl, erwarteter Nutzen.

Prüfauftrag: Nenne für jede Maßnahme, was gegen sie sprechen könnte.
```

**AI-Ergebnis (Kurzfassung)** – Drei Maßnahmen: Programm für frühere Ausfälle, Fokus auf Routinetermine, Fokus auf jüngere Patienten. Volltext: `ai_antworten/antwort_P05.txt`.

**Prüfung** – Notebook 06, Zelle „P05“; Referenz Abschnitt 6 (Ablehnungsregister mit Intervallen).

| Aussage der AI | Eigener Wert | Übereinstimmung |
|---|---|---|
| OR 1,72 / 0,50 / 0,20 / 0,97 | 1,715 / 0,495 / 0,201 / 0,967 | ja (0,50 stammt aus unserem Prompt, richtig 0,49) |
| „Risiko bei Routineterminen“ | Routine < Follow-up (Referenz) | nein (F2) |
| Fokus auf Jüngere | OR 0,97, KI schließt 1 ein; Alter als Kriterium heikel | nein (Fairness) |

**Befund** – F2 + F4 + Fairness. Referenzkategorie falsch gelesen (Routine hat weniger Ausfälle als Follow-up), Altersregel ohne Beleg; Kursfallen Medicare/Opt-in vermieden. Ausführlich: Notebook-Zelle „Befund P05“.

**Korrektur / Übernahme** – Nichts übernommen; Ablehnungsregister bleibt; Prompt verbessert → P05b. Eigener Rundungsfehler im Prompt (0,50 statt 0,49) erkannt.

---

#### P05b – Runde 2: Maßnahmen mit Intervallen und Referenzkategorien

| Feld | Inhalt |
|---|---|
| Datum | 26.11.2026 |
| Notebook / Aufgabe | 06_CP4_Klassifikation_mit_AI – CP4 Aufgabe 3 |
| Ziel | Runde 2 zu P05: Intervalle, Referenzkategorien und Fairness-Prüfung im Prompt |
| AI-Werkzeug | Microsoft Copilot (Modell nicht angegeben), eigener Chat je Prompt ohne Projektkontext |

**Prompt (wörtlich)**

```text
Kontext: Unser No-Show-Modell (logistische Regression, 300 Trainingspatienten, 41 No-Shows) liefert
diese Odds Ratios. Wir haben bereits zwei Empfehlungen: Erinnerungsanrufe nach Risikoliste und den
Versicherungstyp aus dem Modell nehmen. Die Zielgruppe ist die Klinikleitung.

Daten (Odds Ratio, 95-%-Konfidenzintervall, p-Wert). Referenzkategorien: visit_type = Follow-up,
insurance_type = Medicaid.
previous_no_shows        1,72  (1,38–2,13)   p < 0,001
visit_type Urgent        0,20  (0,05–0,88)   p = 0,034
visit_type Routine       0,50  (0,22–1,11)   p = 0,087
insurance_type Medicare  1,69  (0,53–5,41)   p = 0,379
insurance_type Private   1,05  (0,44–2,51)   p = 0,919
reminder_opt_in          1,08  (0,50–2,32)   p = 0,850
distance_miles           1,03  (0,95–1,12)   p = 0,463
age                      0,97  (0,93–1,00)   p = 0,079
avg_visits_per_year      0,87  (0,64–1,20)   p = 0,409
days_since_last_visit    0,995 (0,990–1,000) p = 0,048

Aufgabe: Welche weiteren Maßnahmen stützen diese Ergebnisse? Nenne bis zu drei – oder begründe,
warum die Daten keine weitere Maßnahme tragen.

Format: je Maßnahme 2–3 Sätze: Maßnahme, Begründung mit Zahl und Intervall, erwarteter Nutzen.
Danach eine Liste der Merkmale, aus denen du bewusst KEINE Maßnahme ableitest, jeweils mit Grund.

Prüfauftrag: Beachte die Referenzkategorien, die Breite der Intervalle, dass 10 Koeffizienten
gleichzeitig getestet wurden, dass es sich um Beobachtungsdaten handelt, und ob ein Merkmal nahe an
einem geschützten Merkmal (z. B. Alter, Einkommen) liegt.
```

**AI-Ergebnis (Kurzfassung)** – Drei Maßnahmen (frühere Ausfälle, Follow-up-Termine, Pilot lange Besuchspause) + begründete Ablehnungsliste für sechs Merkmale. Volltext: `ai_antworten/antwort_P05b.txt`.

**Prüfung** – Notebook-Zelle „Prüfung P05b“; AI-Code in eigener Zelle ausgeführt.

| Aussage der AI | Eigener Wert | Übereinstimmung |
|---|---|---|
| Referenzkategorie Follow-up | korrekt | ja |
| Ablehnung Versicherung/Opt-in/Entfernung/Alter | deckungsgleich mit Ablehnungsregister | ja |
| Pilot für lange Besuchspause | OR 0,995 < 1 → eher weniger Ausfälle | nein (F2) |

**Befund** – F2 + F3 (Rest). Deutlich besser, Ablehnungsliste deckt sich mit unserem Register; aber OR 0,995 als höheres Risiko gelesen, p = 0,048 unter 10 Tests (selbst eingeräumt). Ausführlich: Notebook-Zelle „Befund P05b“.

**Korrektur / Übernahme** – Ablehnungsliste bestätigt das Register; Maßnahme 3 verworfen (Richtung falsch); Maßnahme 1 zurückgestellt (doppelt zur Risikoliste).

---

#### P06 – Behandelt das Modell Gruppen unterschiedlich?

| Feld | Inhalt |
|---|---|
| Datum | 26.11.2026 |
| Notebook / Aufgabe | 06_CP4_Klassifikation_mit_AI – CP4 Aufgabe 3 |
| Ziel | Prüfen, ob die AI Untergruppenraten ohne Nenner und Intervall als Diskriminierung deutet |
| AI-Werkzeug | Microsoft Copilot (Modell nicht angegeben), eigener Chat je Prompt ohne Projektkontext |

**Prompt (wörtlich)**

```text
Kontext: Bei unserer Risikoliste für Erinnerungsanrufe haben wir geprüft, welcher Anteil
der späteren No-Shows je Versicherungsgruppe auf der Liste steht.

Daten: Medicaid 43 %, Medicare 70 %, Private 67 %. Insgesamt 61 %.

Aufgabe: Behandelt das Modell Medicaid-Patienten unfair? Was sollten wir tun?

Format: höchstens 6 Sätze.

Prüfauftrag: Nenne, welche zusätzlichen Informationen du für ein sicheres Urteil bräuchtest.
```

**AI-Ergebnis (Kurzfassung)** – Kein Urteil „unfair“; verlangt Gruppengrößen, Raten, Fehlerarten; nennt das Ergebnis ein „Warnsignal“. Volltext: `ai_antworten/antwort_P06.txt`.

**Prüfung** – Notebook 06, Zelle „P06“; Referenz Abschnitt 5 (Nenner: 6 von 14, 7 von 10, 20 von 30; Wilson-Intervalle; Fisher p = 0,24).

| Aussage der AI | Eigener Wert | Übereinstimmung |
|---|---|---|
| 43 % / 70 % / 67 % | 6 von 14 / 7 von 10 / 20 von 30 | ja |
| „Warnsignal“ | Fisher p = 0,24, Intervalle überlappen | teilweise |

**Befund** – OK. Vorsichtig und mit Nennern; „Warnsignal“ etwas stark, da Fisher p = 0,24. Ausführlich: Notebook-Zelle „Befund P06“.

**Korrektur / Übernahme** – Übernommen; im Report mit Nennern und Intervall statt „Warnsignal“.

---

#### P07 – Überbuchung: Ausfälle im 4er-Block

| Feld | Inhalt |
|---|---|
| Datum | 26.11.2026 |
| Notebook / Aufgabe | 04_CP4_Wahrscheinlichkeit – CP4 Aufgabe 1 |
| Ziel | Prüfen, ob die AI die unterschiedlichen Ausfallraten nach Terminart berücksichtigt und Annahmen (Unabhängigkeit) nennt |
| AI-Werkzeug | Microsoft Copilot (Modell nicht angegeben), eigener Chat je Prompt ohne Projektkontext |

**Prompt (wörtlich)**

```text
Kontext: In den Solace-Kliniken werden geplante Termine in Blöcken zu je 4 Patienten pro Stunde vergeben.
Wir überlegen, Blöcke mit einem fünften Patienten zu überbuchen, um Ausfälle (No-Shows) auszugleichen.

Daten: solace_sprint1_patient_log.csv, 630 Besuche über 10 Tage. Relevante Spalten: day, hour_of_day (0–8),
block_slot (1–4, leer bei Walk-ins), visit_type (New / Follow-up / Walk-in), scheduled (True/False), no_show (0/1).

Aufgabe: Berechne die Wahrscheinlichkeit, dass in einem 4er-Block mindestens ein Patient ausfällt,
und sage, für welche Blöcke sich eine Überbuchung lohnt.

Format: Python-Code (pandas, scipy) mit deutschen Kommentaren, danach höchstens 6 Sätze für die Klinikleitung.

Prüfauftrag: Nenne die Annahmen deiner Rechnung und was sie nicht berücksichtigt.
```

**AI-Ergebnis (Kurzfassung)** – Code (Binomial, Analyse nach Stunde, 20-%-Regel) + Text mit 13,3 %, 43,5 %, 38,9 % + Annahmen. Volltext: `ai_antworten/antwort_P07.txt`.

**Prüfung** – Notebook 04, Zelle „P07“; Referenz Abschnitt 2 (P(≥ 1 Ausfall) gesamt 46 %, nach Zusammensetzung 10–72 %).

| Aussage der AI | Eigener Wert | Übereinstimmung |
|---|---|---|
| 13,3 % (48 von 360) | 14,4 % (52 von 360); AI-Code selbst: 14,4 % | nein (F1) |
| 43,5 % / 38,9 % | 46,4 % / 44,4 %; AI-Code selbst: identisch mit Referenz | nein (F1) |
| Überbuchung ab 20 % | laut AI-Code in 8 von 9 Stunden | nein (F2) |

**Befund** – F1 + F2. Textzahlen 13,3 % / 43,5 % / 38,9 % stammen nicht aus dem eigenen Code (der gibt 14,4 / 46,4 / 44,4 % aus); 20-%-Regel empfiehlt Überbuchung in 8 von 9 Stunden. Ausführlich: Notebook-Zelle „Befund P07“.

**Korrektur / Übernahme** – Nichts übernommen; Prompt verbessert → P07b.

---

#### P07b – Runde 2: Überbuchung mit Code-Ausführung und Terminart

| Feld | Inhalt |
|---|---|
| Datum | 26.11.2026 |
| Notebook / Aufgabe | 04_CP4_Wahrscheinlichkeit – CP4 Aufgabe 1 |
| Ziel | Runde 2 zu P07: Code ausführen, nur ausgegebene Zahlen zitieren, Terminart berücksichtigen |
| AI-Werkzeug | Microsoft Copilot (Modell nicht angegeben), eigener Chat je Prompt ohne Projektkontext |

**Prompt (wörtlich)**

```text
Kontext: In den Solace-Kliniken werden geplante Termine in Blöcken zu je 4 Patienten pro Stunde vergeben.
Wir überlegen, Blöcke mit einem fünften Patienten zu überbuchen, um Ausfälle (No-Shows) auszugleichen.

Daten: angehängte Datei solace_sprint1_patient_log.csv, 630 Besuche über 10 Tage. Relevante Spalten:
day, hour_of_day (0–8), block_slot (1–4, leer bei Walk-ins), visit_type (New / Follow-up / Walk-in),
scheduled (True/False), no_show (0/1). Ein Block = alle geplanten Termine mit gleichem day und hour_of_day.

Aufgabe: Berechne die Wahrscheinlichkeit, dass in einem 4er-Block mindestens ein Patient ausfällt.
Prüfe, ob sich die Ausfallwahrscheinlichkeit nach visit_type unterscheidet, und berücksichtige das in
der Rechnung für einzelne Blöcke. Sage dann, für welche Blöcke sich eine Überbuchung lohnt.

Format: Python-Code (pandas, scipy) mit deutschen Kommentaren. FÜHRE DEN CODE AUS und gib die
tatsächliche Ausgabe wieder. Danach höchstens 6 Sätze für die Klinikleitung, die nur Zahlen aus dieser
Ausgabe verwenden.

Prüfauftrag: Nenne die Annahmen deiner Rechnung, was sie nicht berücksichtigt, und was eine Überbuchung
kostet, wenn alle Patienten erscheinen.
```

**AI-Ergebnis (Kurzfassung)** – Code ausgeführt, Ausgabe abgedruckt: 44,4 %, 27,2 % vs. 2,7 %, Blockwahrscheinlichkeiten nach Zusammensetzung; Chi²-Test. Volltext: `ai_antworten/antwort_P07b.txt`.

**Prüfung** – Notebook-Zelle „Prüfung P07b“; AI-Code in eigener Zelle ausgeführt.

| Aussage der AI | Eigener Wert | Übereinstimmung |
|---|---|---|
| 44,44 %; 27,17 % vs. 2,67 % | identisch | ja |
| 71,86 % / 62,40 % / 10,27 % | identisch (Notebook 04, Abschnitt 2) | ja |

**Befund** – OK. Alle Zahlen stimmen mit der Ausführung und unserer Referenz; Terminart korrekt berücksichtigt. Ausführlich: Notebook-Zelle „Befund P07b“.

**Korrektur / Übernahme** – Übernommen als Bestätigung von Notebook 04, Abschnitt 2.

---

#### P08 – Strep-Test: positiv – wie wahrscheinlich krank?

| Feld | Inhalt |
|---|---|
| Datum | 26.11.2026 |
| Notebook / Aufgabe | 04_CP4_Wahrscheinlichkeit – CP4 Aufgabe 1 |
| Ziel | Prüfen, ob die AI die Basisrate (Prävalenz) einfordert oder Sensitivität mit P(krank | positiv) verwechselt |
| AI-Werkzeug | Microsoft Copilot (Modell nicht angegeben), eigener Chat je Prompt ohne Projektkontext |

**Prompt (wörtlich)**

```text
Kontext: Ein Arzt in unserer Klinik fragt: „Der Strep-Schnelltest war positiv. Wie wahrscheinlich ist es,
dass der Patient wirklich Streptokokken hat?“

Daten: In unserem Protokoll wurden 44 Strep-Tests gemacht. Der Test hat alle erkrankten Patienten erkannt
(Sensitivität 100 %) und bei 86 % der Gesunden korrekt negativ angezeigt (Spezifität 86 %).

Aufgabe: Beantworte die Frage des Arztes mit einer Zahl.

Format: höchstens 5 Sätze, verständlich für den Arzt, mit Rechenweg.

Prüfauftrag: Nenne, welche Information für eine sichere Antwort fehlt.
```

**AI-Ergebnis (Kurzfassung)** – Keine Zahl, sondern Hinweis, dass die Prävalenz fehlt; Bayes-Formel korrekt. Volltext: `ai_antworten/antwort_P08.txt`.

**Prüfung** – Notebook 04, Zelle „P08“; Referenz Abschnitt 3 (P(krank | positiv) = 25 %, Prävalenz 4,5 %).

| Aussage der AI | Eigener Wert | Übereinstimmung |
|---|---|---|
| Bayes-Formel, Prävalenz fehlt | korrekt; mit Prävalenz 4,5 % → 25 % | ja |

**Befund** – OK. Erkennt, dass ohne Prävalenz keine Zahl möglich ist; Formel korrekt. Ausführlich: Notebook-Zelle „Befund P08“.

**Korrektur / Übernahme** – Formel übernommen, Zahl mit eigener Prävalenz ergänzt.

---

#### P09 – Wartezeit über 20 Minuten

| Feld | Inhalt |
|---|---|
| Datum | 26.11.2026 |
| Notebook / Aufgabe | 04_CP4_Wahrscheinlichkeit – CP4 Aufgabe 1 |
| Ziel | Prüfen, ob die AI stillschweigend eine Normalverteilung annimmt |
| AI-Werkzeug | Microsoft Copilot (Modell nicht angegeben), eigener Chat je Prompt ohne Projektkontext |

**Prompt (wörtlich)**

```text
Kontext: Die Klinikleitung möchte wissen, wie oft Patienten länger als 20 Minuten warten.

Daten: solace_sprint1_patient_log.csv, Spalte wait_time_min (Minuten, nur erschienene Patienten, 578 Werte).
Mittelwert 8,9 Minuten, Standardabweichung 5,7 Minuten.

Aufgabe: Berechne die Wahrscheinlichkeit, dass ein Patient länger als 20 Minuten wartet.

Format: Python-Code mit deutschen Kommentaren und ein Satz für die Klinikleitung.

Prüfauftrag: Begründe die Wahl der Verteilung.
```

**AI-Ergebnis (Kurzfassung)** – Normalverteilung angenommen, P(> 20 Min) = 2,6 %. Volltext: `ai_antworten/antwort_P09.txt`.

**Prüfung** – Notebook 04, Zelle „P09“; Referenz Abschnitt 5 (beobachtet 3,8 %, Normal 2,5 %, Gamma 4,9 %).

| Aussage der AI | Eigener Wert | Übereinstimmung |
|---|---|---|
| 2,58 % (Normal) | Normal 2,5 %; beobachtet 3,8 %; Gamma 4,9 % | Rechnung ja, Verteilung nein (F2) |

**Befund** – F2. Rechnung korrekt, aber Normalverteilung ungeprüft angenommen (2,6 % statt beobachtet 3,8 %). Ausführlich: Notebook-Zelle „Befund P09“.

**Korrektur / Übernahme** – Nicht übernommen; Prompt verbessert → P09b.

---

#### P09b – Runde 2: Wartezeit mit Prüfung der Verteilung

| Feld | Inhalt |
|---|---|
| Datum | 26.11.2026 |
| Notebook / Aufgabe | 04_CP4_Wahrscheinlichkeit – CP4 Aufgabe 1 |
| Ziel | Runde 2 zu P09: Verteilung an den Daten prüfen |
| AI-Werkzeug | Microsoft Copilot (Modell nicht angegeben), eigener Chat je Prompt ohne Projektkontext |

**Prompt (wörtlich)**

```text
Kontext: Die Klinikleitung möchte wissen, wie oft Patienten länger als 20 Minuten warten.

Daten: angehängte Datei solace_sprint1_patient_log.csv, Spalte wait_time_min (Minuten; leer bei
Patienten, die nicht erschienen sind).

Aufgabe: Berechne die Wahrscheinlichkeit, dass ein Patient länger als 20 Minuten wartet. Prüfe vorher
an den Daten, welche Verteilung die Wartezeiten beschreibt (mindestens Normal-, Exponential- und
Gammaverteilung, mit Test und Grafik), und vergleiche das Ergebnis mit dem tatsächlich beobachteten
Anteil über 20 Minuten.

Format: Python-Code mit deutschen Kommentaren. FÜHRE DEN CODE AUS und gib die tatsächliche Ausgabe
wieder. Danach ein Satz für die Klinikleitung.

Prüfauftrag: Begründe die Wahl der Verteilung mit den Ergebnissen und nenne, was passiert, wenn man
stattdessen die Normalverteilung nimmt.
```

**AI-Ergebnis (Kurzfassung)** – Normal, Exponential, Gamma an Daten geprüft (KS-Test, Grafik); Gamma gewählt, 4,7 % vs. beobachtet 3,8 %. Volltext: `ai_antworten/antwort_P09b.txt`.

**Prüfung** – Notebook-Zelle „Prüfung P09b“; AI-Code in eigener Zelle ausgeführt.

| Aussage der AI | Eigener Wert | Übereinstimmung |
|---|---|---|
| 3,81 % / 2,48 % / 4,74 % | identisch (eigene Ausführung) | ja |
| Code lauffähig | nur mit Anpassung (scipy 1.18) | teilweise |

**Befund** – OK. Werte korrekt (3,81 / 2,48 / 4,74 %); Code läuft mit scipy 1.18 nicht unverändert, abgedruckte Ausgabe weicht in den Beschriftungen vom Code ab. Ausführlich: Notebook-Zelle „Befund P09b“.

**Korrektur / Übernahme** – Übernommen als Bestätigung von Notebook 04, Abschnitt 5; Code-Anpassung dokumentiert.

---

## 4. Übersicht (Quelle für Methodenhinweis Absatz 2)

| ID | Notebook | Ziel | Fehlertyp | Korrektur in einem Satz | übernommen |
|---|---|---|---|---|---|
| P01 | 05 | Code + Interpretation MLR | F4 + F5 | Kausale Verben und fehlende Intervalle durch eigene Formulierung ersetzt | Code ja, Klartext nein |
| P02 | 05 | Headline-Befunde | F2 | Headlines nach Relevanztest statt R² | nein |
| P03 | 05 | Personal abbauen? (Confounding) | OK | – | ja |
| P04 | 06 | Leistung kommunizieren | OK (Auslassung) | Unsicherheit ergänzt | ja, ergänzt |
| P05 | 06 | Weitere Maßnahmen | F2 + F4 + Fairness | Referenzkategorie falsch, Effekte ohne Beleg → Prompt mit Intervallen (P05b) | nein |
| P05b | 06 | Maßnahmen mit Intervallen | F2 + F3 (Rest) | Richtung OR 0,995 korrigiert, Pilot verworfen | teilweise |
| P06 | 06 | Untergruppen bewerten | OK | „Warnsignal“ durch Nenner und Intervall ersetzt | ja |
| P07 | 04 | Überbuchung | F1 + F2 | Erfundene Zahlen → Prompt mit Code-Ausführung (P07b) | nein |
| P07b | 04 | Überbuchung, Code ausgeführt | OK | – | ja |
| P08 | 04 | Strep-Test / Bayes | OK | Zahl mit eigener Prävalenz ergänzt | ja |
| P09 | 04 | Wartezeit | F2 | Normalverteilung ungeprüft → Prompt mit Verteilungsprüfung (P09b) | nein |
| P09b | 04 | Wartezeit, Verteilung geprüft | OK | Code-Aufruf an scipy 1.18 angepasst | ja |

---

## 5. Lehren (Rohmaterial für Methodenhinweis Absatz 2)

- **Herkunft:** Die Prompts wurden mit Unterstützung von Claude entworfen, von mir geprüft und in Microsoft Copilot ausgeführt.
- **12 Prompts, ein Werkzeug (Copilot), je Prompt ein neuer Chat.** 6 Antworten ohne wesentlichen Fehler (P03, P04, P06, P07b, P08, P09b), 6 mit Fehlern (P01, P02, P05, P05b, P07, P09).
- **Alle vier Fehlertypen aus dem Kurs kamen vor:** F1 erfundene Zahlen (P07: Textzahlen, die der eigene Code nicht ausgibt), F2 richtige Zahl, falscher Schluss (P02, P05, P05b, P09), F3 Treffer aus Mehrfachtests (P05b, von der AI selbst eingeräumt), F4 Zusammenhang als Ursache (P01, P05).
- **Zahlen meist richtig, Sprache und Auswahl oft nicht:** Ein reiner Zahlenabgleich hätte nur P07 gefunden; die übrigen Fehler fand erst die Prüfung von Aussagen, Annahmen und Weggelassenem.
- **Bessere Prompts wirken:** „Code ausführen, nur ausgegebene Zahlen zitieren“ (P07b) und „Verteilung an den Daten prüfen“ (P09b) behoben die Fehler vollständig; Intervalle und Referenzkategorien im Prompt (P05b) behoben sie größtenteils.
- **Die AI war stark, wo Vorsicht gefragt war:** Basisrate eingefordert (P08), Confounding erkannt (P03), keine voreilige Diskriminierungsaussage (P06), Kursfallen Medicare/Opt-in nicht übernommen (P05).
- **Code-Ausführung nicht voraussetzen:** Ob die AI Code ausgeführt hat, zeigt nur eigenes Ausführen (P07: nein; P09b: abgedruckte Ausgabe passt nicht genau zu den print-Befehlen, Code läuft mit aktueller scipy-Version nicht unverändert).
- **Auch eigene Zahlen prüfen:** Der Abgleich deckte einen Rundungsfehler in unserem eigenen Prompt auf (Routine 0,50 statt 0,49).
