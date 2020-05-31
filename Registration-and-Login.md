# Use Case
[[images/uc_registrierung_anmeldung.png]]
# Aktivitätsdiagramm
[[images/aktiv_reg_anm.png]]
# Template
## Registrieren
* **Use Case:** Registrieren
* **Ziel:** Registriert
* **Kategorie:** Primär
* **Vorbedingung:** Nutzer hat bisher kein Konto
* **Nachbedingung Erfolg:** Konto angelegt
* **Nachbedingung Fehlschlag:** Konto nicht anlegbar
* **Akteure:** Nutzer
* **Auslösendes Ereignis:** Nutzer beendet Registrierungsprozess
* **Beschreibung:** 1. Eingegebenen Namen auf erlaubte Eingabewerte überprüfen
                    2. Überprüfung, ob eingegebener Name bisher unbekannt ist
		    3. E-Mail-Adresse auf erlaubte Eingabewerte überprüfen
                    4. Überprüfung, ob eingegebene E-Mail-Adresse bisher unbekannt ist
		    5. Eingegebenes Passwort auf erlaubte Eingabewerte überprüfen
		    6. Telefonnummer auf reine Verwendung von Zahlen überprüfen
		    7. Überprüfen, ob Datenschutzbedingungen akzeptiert wurden
		    8. Eintragen der angegebenen Werte in die Datenbank
* **Erweiterungen:** /
* **Alternativen:** /