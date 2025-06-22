## Neue und für dieses Modul relevante Entities
### BENUTZERKONTO (ehem. Account) (Nummernkreis: 100000-199999)
* benutzerkonto_id - Serial
* email - Varchar(256)
* passwort_hash - Varchar(128)
* erstellungsdatum - Datetime
### KUNDE (ehem. Benutzer) (Nummernkreis: 0-99999)
* kunde_id - Serial
* vorname - Varchar(64)
* nachname - Varchar(64)
* (titel) - Varchar(32)
* geburtsdatum - Date
* adresse - adresse
### SPIELERPROFIL (Nummernkreis: 200000-299999)
* spielerprofil_id - Serial
* anzeigename - Varchar(32)
* pokecoins - Integer
* (profilbild) - Image
* siege - Integer
* niederlagen - Integer
* (profilbeschreibung) - Varchar(256)
### INVENTAR (attributierte N:M Beziehung, ehem. Inventar) (Nummernkreis: 300000-399999)
* inventar_id - Serial
* positionen - artikelposition[]
### ARTIKEL (ehem. Shop-Items/Shop) (Nummernkreis: 400000-499999)
* artikel_id - Serial
* bezeichnung - Varchar(128)
* spielauswirkungen - spielauswirkungen
* beschreibung - Varchar(512)
* typ - artikel_typ
* preis - Float
* verfuegbar - Boolean
### BESTELLUNG (Nummernkreis: 500000-599999)
* bestellung_id - Serial
* bestelldatum - Datetime
* status - bestellung_status
* positionen - artikelposition[]
### ZAHLUNG (Nummernkreis: 600000-699999)
* zahlung_id - Serial
* zahlungsmethode - zahlungsmethode
* betrag - Float
* datum - Datetime
### RETOURE (Nummernkreis: 700000-799999)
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
* user
* gs_admin
* gs_developer

## Constraints
* Bestellung entweder Benutzerkonto_FK oder Spielerprofil_fk
* Checken ob Foreign Key Arrays auch tatsächlich valide FKs enthalten

***

Hinweis: Alles andere bleibt gleich <br>
Hinweis: Hosting über Supabase