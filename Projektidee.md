# Today I’m Watching
_YOUR DAILY NETFLIX SUGGESTION_

Today I’m Watching (TIW) ist eine Webapplikation, welche jeden Tag einen anderen, auf Netflix verfügbaren Film vorschlägt. Hierbei kann nach Netflix-Region gefiltert werden.
Benutzer können sich ebenso registrieren und Filme als gesehen markieren, um so keine wiederholten Empfehlungen zu bekommen. 

**Grundfunktionen**
* Täglich eine neue Empfehlung auf der Seite darstellen. Hierfür wird der neueste Eintrag in der Datenbank genommen. Um 00:00 wird der Eintrag als benutzt markiert und zukünftig nicht mehr ausgewählt. 
* Die Datenbankeinträge werden täglich über die UNOGS-API (Limit: 100/Tag) abgefragt, und mit der OMDB-API abgeglichen um nur die Filme zu erhalten, die >7.0 als IMDB-Bewertung haben. Anschließend werden die Informationen in die Datenbank eingetragen.
* Beim Aufruf der Seite wird eine Anfrage an das Backend gestellt, welche ein Array mit 5 Filmen zurückgibt. Der erste Eintrag wird als Standard angezeigt, mit Klick auf SUGGEST NEW werden die restlichen Einträge durchlaufen.  


**Erweiterte Funktionen**
* Benutzer können über ein Dropdown eine Region auswählen, wodurch eine neue Anfrage an das Backend gestellt wird (AJAX), und nur Filme zurückgegeben werden, welche in dieser Netflix-Region verfügbar sind.
* Benutzer können sich registrieren und Filme als WATCHED markieren, wodurch sie diese zukünftigt nicht mehr vorgeschlagen bekommen.
* Registrierte Benutzer können ihre IMDB-Rating-List als CSV Datei hochladen, welche dann geparsed wird und die Einträge in die Watchlist der Benutzer eingefügt werden.  


**REST API**  

Je nach Komplexitätsgrad:  
`GET /					# (5) Filme abfragen`   
`GET /user/{id}/watched		# Watchlist erhalten`  
`POST/PUT /user/{id}/watched	# Neuer Eintrag in Watchlist`  
`DELETE /user/{id}/watched		# Einträg aus Watchlist löschen`  
`POST /user				# Neuen User erstellen`  
`GET /user/{id} (Settings)		# User-Einstellungen erhalten`  
`PUT /user/{id} (Settings)		# User-Einstellungen ändern`  
