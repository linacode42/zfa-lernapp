# ZFA Lern-App 🦷

Lern-App für die ZFA-Ausbildung. Sechs Teile:

- `index.html`: Lernthemen **Lernfeld 1** (Ausbildung, Gesundheitswesen, Sozialversicherung, Beruf), **Lernfeld 2** (Zahnaufbau, Gebiss & Zahnschema, Mundhöhle & Speichel, Anamnese), **Wirtschaft** und **Abrechnung (GOZ & BEMA, 1. und 2. Ausbildungsjahr)** mit Klassenarbeits-Modus
- `patienten.html`: Quiz **Patienten betreuen** (LF 2 Patienten empfangen inkl. Mundhöhle/Rachen und Zähne, LF 3 Praxishygiene, LF 3 Infektionslehre & Hygienemanagement, Abrechnungsgrundlagen BEMA/GOZ), 73 Fragen
- `kariestherapie.html`: Quiz **Karies- & Füllungstherapie** (LF 4 Kariestherapie inkl. Zahnentwicklung und Untersuchungsmethoden, LF 5 Anatomie Schädel/Kiefergelenk/Muskeln, Endodontie und Nervensystem, inkl. BEMA/GOZ), 103 Fragen
- `anaesthesie.html`: Quiz **Anästhesie** (LF 5 Schmerzausschaltung für die Klausur am 19.01.2027: Grundlagen & Wirkstoffe, Injektionstechniken OK/UK, Instrumente/Assistenz/Abrechnung, Risikopatienten & Zwischenfälle, Nervensystem & Schmerz, Nerven im Kopf: Trigeminus & Co.), 90 Fragen
- `abrechnung.html`: Quiz **Abrechnung** (Klassenarbeit Endo nach BEMA, Grundlagen, Füllungen/Röntgen/Endo, Chirurgie & Prophylaxe, Zahnersatz & Festzuschüsse, Mehr Nummern & typische Fehler), 102 Fragen, dazu 10 Endo-Fälle zum Selbst-Abrechnen (`CASES`)
- `pruefung.html`: **Prüfung üben**: Operatoren-Training („Nennen“, „Erläutern“, „Begründen“ …) und Prüfungsfälle im Stil der schriftlichen Prüfungen der Zahnärztekammer Niedersachsen, dazu Abrechnungsfälle (BEMA, GOZ/GOÄ, Festzuschüsse) mit Abrechnungstabelle wie im ZKN-Muster

Beide Quiz-Apps haben eine Abhakliste **Themen aus der Schule** (`PLAN`, gespeichert in `zfaLF_plan`), Kompaktwissen, „5 am Tag“, „Fehler üben“ und einen eigenen Fortschritt.

## Was drin ist

| Bereich | Was man dort macht |
|---|---|
| 📖 Lernen | 9 Themen mit Erklärungen, Eselsbrücken und Prüfungsfallen |
| 🃏 Karten | Karteikarten zum Umdrehen, „Gewusst“ / „Nochmal“ |
| ❓ Quiz | Fragen pro Thema oder Prüfungsmodus (15 gemischte Fragen) |
| ⚖️ Fälle | Fallbeispiele zur Geschäftsfähigkeit |
| 🧮 Rechnen | Rechentrainer Gehaltsabrechnung (Brutto → Netto → Auszahlung) |

**Themen:** Gehaltsabrechnung, Arbeitsvertrag, Privates vs. öffentliches Recht, Rechtsquellen, Rechtssubjekte & Rechtsobjekte, Besitz & Eigentum, Rechtsfähigkeit, Geschäftsfähigkeit, Vertragsfreiheit & Grenzen

## Benutzen

Einfach `index.html` im Browser öffnen. Kein Server, keine Installation, funktioniert auch offline.
Der Lernfortschritt wird im Browser auf dem jeweiligen Gerät gespeichert.

### Als Webseite fürs Handy (GitHub Pages)

Die App wird automatisch veröffentlicht (Datei `.github/workflows/pages.yml`), sobald sich etwas auf `main` ändert.
Einstellung dafür: **Settings → Pages → Source: GitHub Actions**.

Adresse: https://linacode42.github.io/zfa-lernapp/

## Wichtig

Die Prozentsätze im Rechentrainer sind **Beispielwerte**. In der Prüfung immer die Sätze aus der Aufgabe bzw. den Schulunterlagen nehmen.

## Inhalte ändern oder ergänzen

**Prüfung üben** (`pruefung.html`): Die Aufgaben sind selbst geschrieben, keine Originalaufgaben der Kammer. Als Vorbild für Aufbau und Wortlaut dienten das öffentliche Aufgabenmuster der Zahnärztekammer Niedersachsen und eine dort veröffentlichte WiSo-Prüfung (2019): durchgehende Praxissituation, Operatoren mit Anzahl („Nennen Sie 3 …“), Antwortoptionen 1 bis 5 mit einer oder zwei richtigen (A:1 / A:2), Zuordnungen, Rechenaufgaben, Abkürzungsfragen. Daten stehen in `OPS`, `SIGNAL`, `OPQ` (Operatoren) und `FAELLE` (Aufgabentypen `ein`, `zwei`, `zuord`, `reihe`, `rech`, `offen`, `abr` = Abrechnungstabelle mit erlaubten Schreibweisen). Sobald Lina ihre korrigierten Arbeiten zurückhat, können Formulierungen ihrer Lehrkräfte dort einfließen.

Die Fachkunde-Fragen stehen in `patienten.html` bzw. `kariestherapie.html` in `DATA` (pro Lernfeld `kompakt` und `fragen`: Frage, richtige Antwort, falsche Antworten, Erklärung).

Die Wirtschafts-Inhalte stehen in `index.html` im `<script>`-Teil:

- `TOPICS`: Themen mit Lerntext (`learn`), Karteikarten (`cards`) und Quizfragen (`quiz`)
- `CASES`: Fälle zur Geschäftsfähigkeit
- `RATES`: Prozentsätze für den Rechentrainer

Am einfachsten: In Claude Code beschreiben, was dazukommen soll (z. B. „Füge ein Thema Kaufvertrag hinzu“).
