**Willkommen im "Schiffe Versenken" Wiki**

> * _dokumentiert von Fritz Seltmann_

# Gruppenmitglieder

* Paul Noack (Gruppenleiter)
* Leon Albert
* Fritz Seltmann

# Sprache

* Python 3.10.8 in Visual Studio Code


<h1>Zeitplan</h1>

**Montag 24.10.2022:**

* Planung des Projekts,
* Rahmenbedingungen (Sprache, Feldgröße, Schiffanzahl, Schiffarten, etc.) festlegen
* Aufgaben verteilen
* Klasse Spielfeld und Klasse Schiff anlegen


**Dienstag 25.10.2022:**

* Schiffe mit Längenangabe und Postion durch Nutzereingabe hinzufügen
* Einzelschuss auf eine angegebene Position
* Automatische Schüsse auf zufällige Positionen
* Check ob an bestimmter Stelle schon ein Schiff platziert wurde
* Check ob Schiffe über das Spielfeld hinausragen
* Spielende wenn alle Schiffe zerstört wurden
* Erweiterung der Dokumentation 


**Mittwoch 26.10.2022:**

* Optimierungen (Texte, Statistiken, Verschönerungen)
* Bug fixes
* automatisches Hinzufügen der Schiffe auf das Spielfeld
* hinzufügen einer Anleitung
* Erweiterung der Dokumentation 
* Spielvorschau
* Spieleinstellungen
* Eingabe von Kleinbuchstaben möglich
* Sandbox Modus
* Erstellung eines Menüs
* Ferstigstellung des Einzelspielermodus


**Donnerstag 27.10.2022:**

* Wiederholung einer Abfrage bei falscher Eingabe (kein Absturz mehr)
* 
* 
* Erweiterung der Dokumentation 


**Freitag 28.10.2022:**

* 
* 
* 
* Erweiterung der Dokumentation 

# Endergebnis
* 


# Designentscheidungen
* Für das Spielfeld wurde die typische Größe von 10x10 gewählt.
* Für das Wasser wurde "🟦" als Symbol gewählt. In Summe auf dem Spielfeld soll dies den Eindruck von Wasser / Meer erzeugen.
* Es gibt 3 verschiedene Arten von Schiffen: 1er, 2er, 3er und 4er Schiffe.
* Für die Schiffe wurde "🚢" als Symbol gewöhlt. Das trägt zu einer verbesserten Veranschaulichung bei.
* Ein beschossenes Feld wird ohne Symbol als "&nbsp;" ausgegeben. Das dient zur Übersichtlichkeit, welche Felder bereits beschossen wurden und welche nicht.
* Ein getroffenes Schiff wird mit "❌" gekennzeichnet. Damit wird deutlich wo genau Treffer erzielt worden sind.