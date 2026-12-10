[windows]: https://tug.org/texlive/windows.html
[osx]: https://tug.org/mactex/
[texshop]: https://pages.uoregon.edu/koch/texshop/texshop.html
[projekt]: https://sluz.sharepoint.com/:u:/r/sites/KSA-Maturaarbeit-LATEX/Unterlagen%20und%20Dokumentation/MA-Vorlage.zip?d=wb41dcabf71004f81831d33cef6c61b3f&csf=1&web=1&e=fG2d7h
[vorlage]: https://gitlab.com/c.v.a/maturaarbeit-KSA/tree/master/MA-Vorlage
[beispiel]: https://gitlab.com/c.v.a/maturaarbeit-KSA/tree/master/BeispielMA
[jabref]: https://www.fosshub.com/JabRef.html
[rz]: mailto:roel.zuidema@sluz.ch
[wiki]: https://gitlab.com/c.v.a/maturaarbeit-KSA/wikis/home
[tobiaspaul]:https://www.tobiaspaul.net/dokuwiki/doku.php?id=software:latex:tipps_tricks
[bibdesk]:https://bibdesk.sourceforge.io/
[jset]: https://gitlab.com/c.v.a/maturaarbeit-KSA/tree/master/jabRefSettings.xml
[biber]: https://tex.stackexchange.com/questions/154751/biblatex-with-biber-configuring-my-editor-to-avoid-undefined-citations%7C

## maturaarbeit-KSA

LaTeX Vorlage für die Maturaarbeit an der Kantonsschule Alpenquai Luzern, CH  
2019-Juli 2023 Christoph von Arx, ab Juli 2023 Roel Zuidema [roel.zuidema@sluz.ch][rz]  

Häufig gestellte Fragen: [FAQ (Wiki)][wiki]

#### 1.  Download einer LaTeX Umgebung (TeX Live ist empfehlenswert) und eines Programms für die Quellen (JabRef).
TeX Live:
* [Windows][windows], Editor: TeX Works, schon inbegriffen. Es gibt aber viele andere Editoren
* [OS X][osx], Editor: [TeXShop][texshop], muss separat runtergeladen werden
* Linux `sudo apt-get install texlive texlive-lang-german texlive-latex-extra`  
(siehe auch [Tips und Tricks][tobiaspaul])

> Wichtig:
> * der Editor muss auf UTF-8 codierung eingestellt werden. 
> * der Editor soll auf [biber][biber] konfiguriert werden.

Datenbank für das Erfassen der Quellen:
* [JabRef][jabref] (alle Plattformen)  
* [BibDesk][bibdesk] (OS X)  

> Wichtig: JabRef muss auf UTF-8 codierung eingestellt werden. (Menu Optionen/Einstellungen/Allgemein Standard-Zeichenkodierung)



#### 2.  Download der MA-Arbeit
 * [Ganzes Projekt][projekt] (als zip-Datei)
 

#### 3.  Mit Schreiben beginnen
 * Lesen Sie zuerst das [README.md](README.md). Es beschreibt den aktuellen Aufbau des Projekts (Schülervorlage), die zu bearbeitenden Dateien und den Schnellstart; die folgende Anleitung ergänzt diese Informationen für die Arbeit mit LaTeX.
 * Setzen Sie diese Datei mit **XeLaTeX**, und probieren Sie aus, wie vom PDF zum Quelltext hin und her gewechselt wird.
 * Passen Sie zuerst `Bericht/metadata.tex` an und bearbeiten Sie danach die Kapiteldateien unter `Bericht/` sowie die weiteren im [README.md](README.md) beschriebenen Quelldateien.
 * Die Maturaarbeit via Inhaltsverzeichnis aufbauen:
    * Erste Ebene: Kapiteltitel bearbeiten (`\section{}`)  
    * Zweite Ebene: Unterkapitel einfügen (`\subsection{}`)
    * Dritte Ebene: Unterunterkapitel einfügen (`\subsubsection{}`) und mit Text füllen.
 
 > Tip: Am Anfang häufig setzen. Wenn der Satz nicht durchläuft, versuchen Sie den Fehler zu finden und zu korrigieren.