# Dateien

## GeoJSON

Die GeoJSON Datei kann direkt in GitHub aktualisiert werden.

Dazu muss ein FORK des Repositoriums https://github.com/subugoe/typo3-tmpl_adw angelegt werden. Die Datei kann in dem Ordner https://github.com/subugoe/typo3-tmpl_adw/tree/master/Resources/Public/Images/GermaniaSacra/Bistumsgrenzen angepasst und dann per Pull Request an die SUB gesendet werden.

##Klöster-Böppel

Die Klöster-Böppel können direkt in GitHub aktualisiert werden.

Dazu muss ein FORK des Repositoriums https://github.com/subugoe/typo3-tmpl_adw angelegt werden. Die Datei kann in dem Ordner https://github.com/subugoe/typo3-tmpl_adw/tree/master/Resources/Public/Images/GermaniaSacra angepasst und dann per Pull Request an die SUB gesendet werden.

## Literatur

Die Literatur für die Klosterdatenbank wird über die Bib-Extension im AdW-Portal verwaltet. 

Genutzt wird die Onlinbibliographie, die im Seitenbaum beim Vorhaben liegt und die ID 588 hat. Die gesamten Einträge daraus sind für die Klosterdatenbank zu nutzen. Änderungen und Anlegen von neuen Datensätzen erfolgt über das AdW-Portal. Die Seite "Bibliographieinterface" (ID=654) ist für die Darstellung im BE notwendig und darf nicht verändert oder gelöscht werden.

### Anlegen von neuen Datensätzen
#### Einzelne Datensätze
Wenn nur einzelne Datensätze angelegt werden sollen, kann das über das FE erfolgen. Dabei ist eine Voraussetzung, dass man Redakteurin/Redakteur im BE eingeloggt ist und die Seite im FE mit https aufruft (<https://adw-goe.de/index.php?id=588>). 
#### Import von mehreren Datensätzen im BibTeX Format
> Bitte Beachten: Es gibt keine Dublettenerkennung. Wenn Datensätze importiert werden, die es bereits gibt, 
> wird ein weiterer Eintrag in die Bibliographie geschrieben.

Für einen Import muss man wie oben genannt vorgehen. Einloggen ins BE und FE mit https aufrufen. Unten auf der Seite befindet sich die Möglichkeit zum Import.

____
# Datenmodell

[Diagramm](diagram.png)
![](diagram.png)
____

# Inkrementeller Import

____
# SOLR

find Extension allgemein: https://github.com/subugoe/typo3-find#find

TYPO3 find Konfiguration für Germania Sacra: https://github.com/ssp/typo3-find-germania-sacra#typo3-find-configuration-for-germania-sacra

SOLR: http://adw-dev.tc.sub.uni-goettingen.de/solr/#/

____
# Suche
## Suchfunktionen

* bei Eingabe von mehreren Worten besteht eine UND Verknüpfung
* es besteht auch die Möglichkeit einer AND NOT und OR Verknüpfung
* in den Orten müssen die Suchbegriffe nicht ausgeschrieben sein (automatische Ergänzung) ?!??

## Trunkierung

* das Fragezeichen (?) für genau ein Zeichen
* das Sternchen (*) bzw. das Prozentzeichen (%) für beliebig viele (auch null) Zeichen

## erweiterte Suche

_____
# Karte

* Welches Kartenmaterial wird genutzt (FE und BE)? 
* Welche Lizenzen?

_____
# Linked Data
Allgemein:

Anpassen des Formats: Die Anpassungen können nur durch die SUB vorgenommen werden.

_____
# FE-Rechtemanagement