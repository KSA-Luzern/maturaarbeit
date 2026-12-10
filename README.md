# Maturaarbeit – Schüler-Repository

Diese Vorlage ist der Ausgangspunkt für das persönliche Repository einer Maturaarbeit an der Kantonsschule Alpenquai Luzern. 

## Schnellstart

1. Klonen Sie Ihr persönliches Repository welches für Sie erstellt wird.
2. Lesen Sie das README aufmerksam durch und passen Sie die Angaben in `Bericht/metadata.tex` an.
3. Bearbeiten Sie danach die Dateien im Ordner `Bericht/`.
4. Kompilieren Sie `Bericht/MA-bericht.tex` mit XeLaTeX. Für das Quellenverzeichnis und das Glossar werden zusätzlich Biber beziehungsweise die Glossar-Werkzeuge benötigt.
5. Passen Sie anschliessend `Praesentation/MA-praesentation.tex` an. Die Präsentation übernimmt Ihre persönlichen Angaben ebenfalls aus `Bericht/metadata.tex`.

## Die fünf wichtigsten Fragen

### 1. Was muss ich bearbeiten?

Zuerst bearbeiten Sie:

- `Bericht/metadata.tex`: Titel, Name, Klasse, Betreuung, Leitfrage und weitere persönliche Angaben;
- `Bericht/00-Abstract.tex`: Zusammenfassung der Arbeit;
- `Bericht/01-Einleitung-Vorwort.tex` bis `Bericht/06-Reflexion-Ausblick.tex`: die Kapitel Ihrer Arbeit;
- `Bericht/Quellen.bib`: Ihre verwendeten Quellen;
- `Bericht/Glossar.tex`: Fachbegriffe und Abkürzungen, falls Sie ein Glossar brauchen;
- `Praesentation/MA-praesentation.tex`: Inhalt Ihrer Präsentation;
- `KI-DEKLARATION.md`: Ihren Einsatz von KI.

`Bericht/MA-bericht.tex`, `Bericht/KSA-bericht.sty` und `Praesentation/KSA-praesentation.sty` sind die technischen Vorlagen. Änderen Sie diese nur, wenn Sie wissen, weshalb eine Änderung nötig ist.

### 2. Was ist nur Demonstration?

Die Kapiteldateien enthalten kurze Platzhalter und Kommentare, die zeigen, wo eigener Inhalt hingehört. `Bericht/tips.tex` ist eine optionale Hilfs- und Demonstrationsseite. Sie wird zunächst mit `\\include{tips}` eingebunden und kann später auskommentiert werden.

Die Dateien in `Bericht/Bilder/` und `Praesentation/Bilder/` sind Vorlagen- und Logobilder. Verwenden Sie diese nur, wenn sie benötigt sind.

### 3. Was darf gelöscht werden?

Sie dürfen löschen oder auskommentieren:

- Kapiteldateien, die für Ihr Thema nicht sinnvoll sind – entfernen Sie dann auch den entsprechenden `\\include`-Befehl in `Bericht/MA-bericht.tex`;
- nicht benötigte Bilder;
- `Bericht/tips.tex` oder den Eintrag `\\include{tips}`, sobald Sie die Hinweise nicht mehr brauchen;
- den Ordner `Code/`, wenn Ihre Arbeit keinen eigenen Code enthält;
- den Inhalt von `Experimente/`, wenn Sie dort keine Daten oder Versuche dokumentieren.

Nicht löschen sollten Sie `Bericht/MA-bericht.tex`, `Bericht/metadata.tex`, die benötigte Stil-Datei, `Quellen.bib` und `Glossar.tex`. Die beim Kompilieren entstehenden Dateien wie `.aux`, `.log`, `.bcf` oder `.pdf` sind keine Quelldateien und werden von Git ignoriert.

### 4. Was gehört zum Bericht?

In den Bericht gehören die wissenschaftliche Arbeit und ihre Bestandteile:

```text
Bericht/
├── MA-bericht.tex                 # Hauptdatei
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

In `Praesentation/MA-praesentation.tex` gehört die Präsentation deiner eigenen Arbeit. Dazu gehören typischerweise:

- Thema und Leitfrage;
- Vorgehen und wichtigste Grundlagen;
- zentrale Ergebnisse;
- Schlussfolgerung und Ausblick;
- persönliche Reflexion.

Die Präsentation nutzt dieselbe `Bericht/metadata.tex` wie der Bericht. Wenn Sie Titel, Name, Klasse, Betreuung oder Datum dort ändern, stehen die Angaben beim nächsten Kompilieren auch in der Präsentation zur Verfügung. Präsentationsbilder werden unter `Praesentation/Bilder/` abgelegt.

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

Kompilieren Sie den Bericht aus dem Ordner `Bericht/`, damit die relativen Bild- und Include-Pfade stimmen:

```bash
cd Bericht
xelatex MA-bericht.tex
biber MA
makeglossaries MA
xelatex MA-bericht.tex
xelatex MA-bericht.tex
```

Je nach Installation können die Befehle über `latexmk` oder die entsprechenden Funktionen der verwendeten LaTeX-Umgebung ausgeführt werden. Für eine vollständige Kompilierung werden XeLaTeX, Biber und `makeglossaries` benötigt.

Die Präsentation wird aus ihrem eigenen Ordner kompiliert:

```bash
cd Praesentation
xelatex MA-praesentation.tex
```

## Quellen, Glossar und Bilder

Quellen werden in `Bericht/Quellen.bib` im BibLaTeX-Format erfasst und im Text zitiert. Einträge in `Bericht/Glossar.tex` werden mit `\\gls{schluessel}` im Text verwendet. Dateinamen von Bildern sollten keine Umlaute oder Leerzeichen enthalten.

## KI-Deklaration

Jede Verwendung von KI bei Text, Code, Übersetzungen, Ideen, Auswertungen oder Überarbeitungen wird in `KI-DEKLARATION.md` nachvollziehbar festgehalten. Die KI-Deklaration gehört zum einzureichenden Projekt.

## Lizenz und Kontakt

Die Lizenz dieses Templates steht in `LICENSE`. Fragen zur Vorlage und zur aktuellen Kontaktadresse werden zentral im Master-Repository der Kantonsschule gepflegt.
