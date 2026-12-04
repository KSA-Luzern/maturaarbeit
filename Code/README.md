# Code – Maturaarbeit

## 1. Projektbeschreibung

Dieser Ordner enthält den im Rahmen der Maturaarbeit selbst entwickelten Programmcode.

Der Code dient der Durchführung von Berechnungen, Analysen, Simulationen und/oder Visualisierungen, die für die Untersuchung und Beantwortung der Forschungsfrage benötigt werden.

Dieses README enthält alle Informationen, die zur vollständigen Reproduzierbarkeit der Ergebnisse nötig sind (siehe insbesondere Abschnitt 8).

**Thema der Maturaarbeit:**
[Thema eintragen]

**Forschungsfrage:**
[Forschungsfrage eintragen]

**Autor/in:**
[Name eintragen]

**Stand:**
[Datum eintragen]


---

## 2. Verzeichnisstruktur

```text
Code/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── src/
│   └── main.py
│
├── data/
│   ├── input/
│   └── output/
│
└── tests/
```


### Beschreibung der Verzeichnisse

| Verzeichnis / Datei | Zweck |
|---|---|
| `src/` | Eigener Python-Programmcode |
| `data/input/` | Eingabedaten und Ausgangsmaterial |
| `data/output/` | Erzeugte Ergebnisse und Ausgabedaten |
| `tests/` | Tests zur Überprüfung des Programmcodes |
| `requirements.txt` | Benötigte Python-Pakete (mit festen Versionen) |
| `.gitignore` | Dateien und Ordner, die Git ignorieren soll |
| `README.md` | Projektdokumentation |

Die Unterordner src/, data/ und tests/ sind nur für Arbeiten mit eigenem Programmcode gedacht. Entferne sie, wenn du sie nicht brauchst.

---

## 3. Voraussetzungen

Für die Ausführung des Programms werden folgende Komponenten benötigt:

- Python **[Version eintragen, z. B. 3.12.4]**
- pip (Python-Paketverwaltung)
- Die in `requirements.txt` aufgeführten Python-Pakete in den dort festgelegten Versionen

---

## 4. Installation und Einrichtung

### 4.1 Repository bzw. Projektordner öffnen

Das Terminal im Verzeichnis `Code` öffnen.

### 4.2 Virtuelle Umgebung erstellen

```powershell
python -m venv .venv
```

### 4.3 Virtuelle Umgebung aktivieren

Unter Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 4.4 Benötigte Pakete installieren

```powershell
python -m pip install -r requirements.txt
```

### 4.5 Installation überprüfen

```powershell
python --version
python -m pip list
```

Die Ausgabe muss mit den Angaben in Abschnitt 8.1 und 8.2 übereinstimmen.

---

## 5. Programm ausführen

Das Hauptprogramm wird über folgenden Befehl gestartet:

```powershell
python src/main.py
```

Programmparameter und Einstellungen sind in Abschnitt 8.4 dokumentiert.
Die einzelnen Ausführungsschritte und die zugehörigen Ergebnisse stehen in Abschnitt 8.6.

---

## 6. Python-Abhängigkeiten

Alle externen Python-Pakete werden in der Datei `requirements.txt` dokumentiert, **jeweils mit exakter Versionsnummer**.

Beispiel:

```text
numpy==1.26.4
pandas==2.2.2
matplotlib==3.9.0
```

Den aktuellen Stand der installierten Pakete erzeugt man mit:

```powershell
python -m pip freeze > requirements.txt
```

Neue Abhängigkeiten sind nach ihrer Installation in diese Datei aufzunehmen.

---

## 7. Daten und Ergebnisse

Die für das Programm benötigten Eingabedaten werden unter `data/input/` abgelegt.

Erzeugte Ergebnisse, beispielsweise Tabellen, Grafiken oder berechnete Datensätze, werden unter `data/output/` gespeichert.

Die Herkunft externer Datenquellen wird in Abschnitt 8.3 dokumentiert und in der Maturaarbeit entsprechend referenziert.

---

## 8. Reproduzierbarkeit

Dieser Abschnitt enthält alle Angaben, die nötig sind, um die Ergebnisse der Maturaarbeit nachzuvollziehen und exakt zu reproduzieren. Passen Sie diesen Abschnitt an, indem Sie nicht relevante Abschnitte entfernen - oder erweiternde Informationen hinzufügen.

### 8.1 Entwicklungs- und Ausführungsumgebung

| Angabe | Wert |
|---|---|
| Betriebssystem (inkl. Version) | [z. B. Windows 11 23H2] |
| Python-Version | [z. B. 3.12.4] |
| pip-Version | [z. B. 24.0] |
| Prozessor / Arbeitsspeicher | [z. B. Intel i7, 16 GB RAM] |
| GPU (falls verwendet) | [z. B. keine] |
| Entwicklungsumgebung (IDE) | [z. B. VS Code 1.90] |

### 8.2 Verwendete Pakete und Versionen

Die exakten Versionen stehen in `requirements.txt`. Hier die wichtigsten Pakete mit ihrem Verwendungszweck:

| Paket | Version | Verwendung |
|---|---|---|
| [z. B. numpy] | [z. B. 1.26.4] | [z. B. numerische Berechnungen] |
| [z. B. pandas] | [z. B. 2.2.2] | [z. B. Datenaufbereitung] |
| [z. B. matplotlib] | [z. B. 3.9.0] | [z. B. Diagramme] |

### 8.3 Eingabedaten

Für jede Eingabedatei in `data/input/` werden Herkunft und Version festgehalten.
Die Prüfsumme dient dazu, zu kontrollieren, dass die Datei unverändert ist.

| Datei | Quelle (Name, URL) | Version / Abrufdatum | Lizenz | SHA-256-Prüfsumme |
|---|---|---|---|---|
| [Datei] | [Quelle] | [Datum] | [Lizenz] | [Hash] |

Prüfsumme unter Windows PowerShell berechnen:

```powershell
Get-FileHash data\input\<dateiname> -Algorithm SHA256
```

Eigene Messdaten oder selbst erhobene Daten:
[Beschreibung der Erhebung (Methode, Zeitraum, Geräte, Einheiten) eintragen]

Vorverarbeitung der Daten (z. B. Bereinigung, Filterung, Umrechnung):
[Beschreibung eintragen]

### 8.4 Parameter und Einstellungen

Alle Parameter, die das Ergebnis beeinflussen, werden hier festgehalten.

| Parameter | Wert | Bedeutung | Ort im Code |
|---|---|---|---|
| [z. B. `N_STEPS`] | [z. B. 10000] | [z. B. Anzahl Simulationsschritte] | [z. B. `src/main.py`, Zeile 12] |
| [z. B. `DT`] | [z. B. 0.01] | [z. B. Zeitschritt in s] | [z. B. `src/main.py`, Zeile 13] |

### 8.5 Zufallszahlen

Falls das Programm Zufallszahlen verwendet:

| Angabe | Wert |
|---|---|
| Seed | [z. B. 42] |
| Zufallsgenerator | [z. B. `numpy.random.default_rng(42)`] |
| Anzahl Wiederholungen / Durchläufe | [z. B. 100] |

Ohne festen Seed sind die Ergebnisse nicht exakt reproduzierbar. Wird kein Zufall verwendet, ist hier „entfällt" einzutragen.

### 8.6 Ausführungsschritte und Zuordnung zur Maturaarbeit

Schritt für Schritt, wie die Ergebnisse erzeugt werden, und wo sie in der Arbeit vorkommen:

1. Umgebung einrichten (Abschnitt 4).
2. Eingabedaten in `data/input/` ablegen und Prüfsummen kontrollieren (Abschnitt 8.3).
3. Programm starten: `python src/main.py`
4. Ergebnisse in `data/output/` kontrollieren.

| Ausgabedatei | Erzeugt durch | Verwendet in der Maturaarbeit |
|---|---|---|
| [z. B. `data/output/abb_1.png`] | [z. B. `src/main.py`] | [z. B. Abbildung 1, Kapitel 4.2] |
| [z. B. `data/output/ergebnisse.csv`] | [z. B. `src/main.py`] | [z. B. Tabelle 2, Kapitel 5] |

### 8.7 Erwartete Ergebnisse und Laufzeit

| Angabe | Wert |
|---|---|
| Geschätzte Laufzeit | [z. B. ca. 3 Minuten] |
| Kennzahl zur Kontrolle | [z. B. Mittelwert = 4.27 ± 0.01] |
| Erwartete Ausgabedateien | [Anzahl und Namen] |

Mit diesen Kontrollwerten kann überprüft werden, ob die Reproduktion erfolgreich war.

### 8.8 Tests

Die Tests im Ordner `tests/` überprüfen die Korrektheit zentraler Funktionen.

```powershell
python -m pytest tests/
```

Erwartetes Ergebnis: [z. B. alle Tests bestanden]

### 8.9 Bekannte Einschränkungen

[z. B. Ergebnisse können je nach Betriebssystem oder Paketversion in den letzten Nachkommastellen abweichen.]

---

## 9. Hinweise

- Der Programmcode soll nachvollziehbar kommentiert sein.
- Änderungen am Code sollen möglichst dokumentiert werden (z. B. über Git-Commits mit aussagekräftigen Nachrichten).
- Temporäre Dateien und automatisch erzeugte Cache-Dateien (z. B. `__pycache__/`) gehören nicht in die endgültige Abgabe.
- Die virtuelle Umgebung `.venv/` wird nicht mit abgegeben. Sie kann anhand der `requirements.txt` neu erstellt werden.