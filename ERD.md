## Neue und für dieses Modul relevante Entities
### BENUTZERKONTO (ehem. Account)
### KUNDE (ehem. Benutzer)
### SPIELERPROFIL
### INVENTAR (attributierte N:M Beziehung)
### ARTIKEL
### BESTELLUNG


### BENUTZERKONTO <- Account
### KUNDE <- Benutzer
* Adressenobjekt
### INVENTAR <- Item-Inventory
### ABO <- Neu
### ZAHLUNG <- Neu
### ARTIKEL (inkl. Merch) <- Shop-Items/Shop
### BESTELLUNG <- Neu

## Benutzerdefinierte Datentypen
### adresse (JSONB)
### artikel_typ (Enum)
### spielauswirkungen (JSONB)
* haltbarkeit
### bestellung_status
### bestellungsposition
* artikel_id
* menge


Hinweis: Alles andere bleibt gleich
Hinweis: Hosting über AWS Student