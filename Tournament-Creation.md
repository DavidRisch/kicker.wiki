# Use Case
[[images/uc_turnier.png]]

# Activity Diagram
[[images/ak_turnier.png]]

# Template (German)
* **Use Case:** Turnier erstellen
* **Ziel:** Erstellen eines Turniers und Wechsel zur Turnieransicht
* **Kategorie:** Primär
* **Vorbedingung:** Nutzer hat ein Konto und ist angemeldet
* **Nachbedingung Erfolg:** Turnieransicht wird geöffnet und die angegebenen Teilnehmer werden benachrichtigt
* **Nachbedingung Fehlschlag:** Turnier wird nicht erstellt, es wird eine erneute Eingabe der Daten gefordert
* **Akteure:** Nutzer
* **Auslösendes Ereignis:** Nutzer klickt auf Link "Turnier erstellen" in der Seitenleiste oder auf der Startseite
* **Beschreibung:**
1. Eingabe eines Namens für das Turnier
2. Auswahl des Spielmodus
3. Auswahl des Turniermodus
4. Auswahl der Mitspieler
5. Absenden der Eingaben führt zur Erstellung des Turniers
* **Erweiterungen:** /
* **Alternativen:** Die Ausführungsschritte 2.-4. können in beliebiger Reihenfolge ausgeführt werden
