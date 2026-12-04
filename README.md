# Maturaarbeit – Schüler-Repository

Diese Vorlage ist der Ausgangspunkt für das persönliche Repository einer Maturaarbeit an der Kantonsschule Alpenquai Luzern. Erstellt von Dario Gagulic.

LaTeX Vorlage wurde erstellt und verwaltet von 2019 bis Juli 2023 von Christoph von Arx, ab Juli 2023 von Roel Zuidema.


## Schnellstart

1. Kopiere dieses Repository in dein eigenes Projekt.
2. Öffne zuerst diese README und passe die Angaben in `Bericht/metadata.tex` an.
3. Bearbeite danach die Dateien im Ordner `Bericht/`.
4. Kompiliere `Bericht/MA.tex` mit XeLaTeX. Für das Quellenverzeichnis und das Glossar werden zusätzlich Biber beziehungsweise die Glossar-Werkzeuge benötigt.
5. Passe anschliessend `Praesentation/MAPraesentation.tex` an. Die Präsentation übernimmt ihre persönlichen Angaben ebenfalls aus `Bericht/metadata.tex`.

## Die fünf wichtigsten Fragen

### 1. Was muss ich bearbeiten?

Zuerst bearbeitest du:

- `Bericht/metadata.tex`: Titel, Name, Klasse, Betreuung, Leitfrage und weitere persönliche Angaben;
- `Bericht/00-Abstract.tex`: Zusammenfassung der Arbeit;
- `Bericht/01-Einleitung-Vorwort.tex` bis `Bericht/06-Reflexion-Ausblick.tex`: die Kapitel deiner Arbeit;
- `Bericht/Quellen.bib`: deine verwendeten Quellen;
- `Bericht/Glossar.tex`: Fachbegriffe und Abkürzungen, falls du ein Glossar brauchst;
- `Praesentation/MAPraesentation.tex`: Inhalt deiner Präsentation;
- `KI-DEKLARATION.md`: deinen Einsatz von KI.

`Bericht/MA.tex`, `Bericht/KSA-report.sty` und `Praesentation/KSA-beamer.sty` sind die technischen Vorlagen. Ändere sie nur, wenn du weisst, weshalb eine Änderung nötig ist.

### 2. Was ist nur Demonstration?

Die Kapiteldateien enthalten kurze Platzhalter und Kommentare, die zeigen, wo eigener Inhalt hingehört. `Bericht/tips.tex` ist eine optionale Hilfs- und Demonstrationsseite. Sie wird zunächst mit `\\include{tips}` eingebunden und kann später auskommentiert werden.

Die Dateien in `Bericht/Bilder/` und `Praesentation/Bilder/` sind Vorlagen- und Logobilder. Verwende sie nur, wenn du sie brauchst.

### 3. Was darf gelöscht werden?

Du darfst löschen oder auskommentieren:

- Kapiteldateien, die für dein Thema nicht sinnvoll sind – entferne dann auch den entsprechenden `\\include`-Befehl in `Bericht/MA.tex`;
- nicht benötigte Bilder;
- `Bericht/tips.tex` oder den Eintrag `\\include{tips}`, sobald du die Hinweise nicht mehr brauchst;
- den Ordner `Code/`, wenn deine Arbeit keinen eigenen Code enthält;
- den Inhalt von `Experimente/`, wenn du dort keine Daten oder Versuche dokumentierst.

Nicht löschen solltest du `Bericht/MA.tex`, `Bericht/metadata.tex`, die benötigte Stil-Datei, `Quellen.bib` und `Glossar.tex`. Die beim Kompilieren entstehenden Dateien wie `.aux`, `.log`, `.bcf` oder `.pdf` sind keine Quelldateien und werden von Git ignoriert.

### 4. Was gehört zum Bericht?

In den Bericht gehören die wissenschaftliche Arbeit und ihre Bestandteile:

```text
Bericht/
├── MA.tex                         # Hauptdatei
├── metadata.tex                   # persönliche Angaben
├── 00-Abstract.tex                # Zusammenfassung
├── 01-Einleitung-Vorwort.tex
├── 02-Theorie-Grundlagen.tex
├── 03-Methoden-Vorgehen.tex
├── 04-Ergebnisse.tex
├── 05-Diskussion.tex
├── 06-Reflexion-Ausblick.tex
├── Redlichkeit.tex
├── Anhang.tex
├── Glossar.tex
├── Quellen.bib
└── Bilder/
```

Die Kapitelstruktur ist fachneutral und nur ein anpassbarer Ausgangspunkt. Je nach Thema können Kapitel umbenannt, zusammengelegt, ergänzt oder weggelassen werden:

1. Vorwort und Einleitung
2. Theorie und Grundlagen
3. Methoden und Vorgehen
4. Ergebnisse
5. Diskussion
6. Reflexion und Ausblick

### 5. Was gehört zur Präsentation?

In `Praesentation/MAPraesentation.tex` gehört die Präsentation deiner eigenen Arbeit. Dazu gehören typischerweise:

- Thema und Leitfrage;
- Vorgehen und wichtigste Grundlagen;
- zentrale Ergebnisse;
- Schlussfolgerung und Ausblick;
- persönliche Reflexion.

Die Präsentation nutzt dieselbe `Bericht/metadata.tex` wie der Bericht. Wenn du Titel, Name, Klasse, Betreuung oder Datum dort änderst, stehen die Angaben beim nächsten Kompilieren auch in der Präsentation zur Verfügung. Präsentationsbilder werden unter `Praesentation/Bilder/` abgelegt.

## Projektstruktur

```text
.
├── README.md
├── KI-DEKLARATION.md
├── .gitignore
├── LICENSE
├── Bericht/
├── Praesentation/
├── Code/
│   └── requirements.txt
└── Experimente/
```

`Code/` ist für eigenen Programmcode vorgesehen. Falls Python verwendet wird, werden die benötigten Pakete in `Code/requirements.txt` eingetragen. `Experimente/` ist für Messdaten, Versuchsreihen, Rohdaten, Auswertungen und Zwischenresultate gedacht. Sensible oder sehr grosse Rohdaten gehören nicht ungeprüft in ein öffentliches Repository.

## Kompilieren

Kompiliere den Bericht aus dem Ordner `Bericht/`, damit die relativen Bild- und Include-Pfade stimmen:

```bash
cd Bericht
xelatex MA.tex
biber MA
makeglossaries MA
xelatex MA.tex
xelatex MA.tex
```

Je nach Installation können die Befehle über `latexmk` oder die entsprechenden Funktionen der verwendeten LaTeX-Umgebung ausgeführt werden. Für eine vollständige Kompilierung werden XeLaTeX, Biber und `makeglossaries` benötigt.

Die Präsentation wird aus ihrem eigenen Ordner kompiliert:

```bash
cd Praesentation
xelatex MAPraesentation.tex
```

## Quellen, Glossar und Bilder

Quellen werden in `Bericht/Quellen.bib` im BibLaTeX-Format erfasst und im Text zitiert. Einträge in `Bericht/Glossar.tex` werden mit `\\gls{schluessel}` im Text verwendet. Dateinamen von Bildern sollten keine Umlaute oder Leerzeichen enthalten.

## KI-Deklaration

Jede Verwendung von KI bei Text, Code, Übersetzungen, Ideen, Auswertungen oder Überarbeitungen wird in `KI-DEKLARATION.md` nachvollziehbar festgehalten. Die KI-Deklaration gehört zum einzureichenden Projekt.

## Lizenz und Kontakt

Die Lizenz dieses Templates steht in `LICENSE`. Fragen zur Vorlage und zur aktuellen Kontaktadresse werden zentral im Master-Repository der Kantonsschule gepflegt.
