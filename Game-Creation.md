# Use Case
[[images/uc_spiel.png]]

# Activity Diagram
[[images/aktiv_spiel.png]]

# Template (German)
* **Use Case:** Spiel erstellen
* **Ziel:** Spiel erstellt
* **Kategorie:** Primär
* **Vorbedingung:** Nutzer ist angemeldet und befindet sich in einer Gruppe und alle
Mitglieder bei diesem Spiel haben einen Account und befinden sich in der selben
Gruppe
* **Nachbedingung Erfolg:** Spiel wurde erstellt
* **Nachbedingung Fehlschlag:** Spiel konnte nicht erstellt werden
* **Akteure:** Nutzer
* **Auslösendes Ereignis:** Nutzer betätigt den ”neues Spiel erstellen"-Button
* **Beschreibung:** 
1. Spieler 1 von Team A aus dem Menü auswählen
2. Anzahl Tore von Team A eintragen
3. Spieler 1 von Team B aus dem Menü auswählen
4. Anzahl Tore von Team B eintragen
5. Spiel in der Datenbank hinzufügen
* **Erweiterungen:** 1a. Spieler 2 von Team A aus dem Menü auswählen
3a. Spieler 2 von Team B aus dem Menü auswählen
* **Alternativen:** /