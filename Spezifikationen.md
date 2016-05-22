
| Ressource | Methode | Semantik | content-type (req) | content-type (res) |                                                        
| ---------------------- | ------ | ----------------------------------------------------------------------------------- | ----------------- | ---------------- |
| /user                 | POST    | Neuen User erstellen               | -                 | application/json |
| /user/{id}          | GET    | User-Einstellungen erhalten          | -                 | application/json |
| /user/{id}            | PUT | User-Einstellungen ändern                                                     | -                 | - |
| /user/{id}/watched | DELETE   | Eintrag aus Watchlist löschen                                                         | application/json  | application/json |
|/user/{id}/watched | GET| Watchlist erhalten|-|application/jason|