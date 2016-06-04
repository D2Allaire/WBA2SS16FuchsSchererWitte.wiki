
| Ressource | Methode | Semantik | content-type (req) | content-type (res) |                                                        
| ---------------------- | ------ | ----------------------------------------------------------------------------------- | ----------------- | ---------------- |
| /movies | GET | Zufälligen Film erhalten | - | application/json |
| /user | POST | Neuen User erstellen | application/json | application/json |
| /user/:id | GET | User-Einstellungen erhalten | - | application/json |
| /user/:id | PUT | User-Einstellungen ändern | application/json | application/json |
| /user/:id/watched | DELETE   | Eintrag aus Watchlist löschen | -  | application/json |
|/user/:id/watched | GET| Watchlist erhalten| - |application/jason|
|/user/:id/watched| POST | Neuer Eintrag in Watchlist | application/json | application/jason |