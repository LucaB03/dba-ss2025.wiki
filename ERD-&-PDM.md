## Neue und für dieses Modul relevante Entities
### BENUTZERKONTO (ehem. Account)
* benutzerkonto_id - Serial
* email - Varchar(256)
* passwort_hash - Varchar(128)
* erstellungsdatum - Datetime
### KUNDE (ehem. Benutzer)
* kunde_id - Serial
* vorname - Varchar(64)
* nachname - Varchar(64)
* (titel) - Varchar(32)
* geburtsdatum - Date
* adresse - adresse
### SPIELERPROFIL
* spielerprofil_id - Serial
* anzeigename - Varchar(32)
* pokecoins - Integer
* (profilbild) - Image
* siege - Integer
* niederlagen - Integer
* (profilbeschreibung) - Varchar(256)
### INVENTAR (attributierte N:M Beziehung, ehem. Inventar)
* inventar_id - Serial
* positionen - artikelposition[]
### ARTIKEL (ehem. Shop-Items/Shop)
* artikel_id - Serial
* bezeichnung - Varchar(128)
* spielauswirkungen - spielauswirkungen
* beschreibung - Varchar(512)
* typ - artikel_typ
* preis - Float
* verfuegbar - Boolean
### BESTELLUNG
* bestellung_id - Serial
* bestelldatum - Datetime
* status - bestellung_status
* positionen - artikelposition[]
### ZAHLUNG
* zahlung_id - Serial
* zahlungsmethode - zahlungsmethode
* betrag - Float
* datum - Datetime
### RETOURE
* retoure_id - Serial
* retouredatum - Datetime
* grund - Varchar(128)
* positionen - bestellungspositionen[]
* erstattungsbetrag - Float

## Benutzerdefinierte Datentypen
### adresse (JSONB)
* strasse - String
* hausnummer - Short Integer
* plz - String
* stadt - String
* land - String
* adresszusatz - String
### artikel_typ (Enum)
* digital
* spielgegenstand
* merchandise
* abonnement
### spielauswirkungen (JSONB)
* statusaenderungen
* haltbarkeit
### bestellung_status (Enum)
* offen
* verpackt
* versandt
* abgeschlossen
### artikelposition (JSONB)
* artikel_id
* menge
### zahlungsmethode (Enum)
* PayPal
* Klarna
* Sofortueberweisung
* Kreditkarte
### benutzer_rolle (Enum)
* standard
* gs_admin
* gs_developer

## Constraints
* Bestellung entweder Benutzerkonto_FK oder Spielerprofil_fk
* Checken ob Foreign Key Arrays auch tatsächlich valide FKs enthalten

***

Hinweis: Alles andere bleibt gleich <br>
Hinweis: Hosting über Supabase