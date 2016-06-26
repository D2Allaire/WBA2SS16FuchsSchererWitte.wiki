![](https://abload.de/img/tiw-titlezoocd.png)
###### _TODAY I'M WATCHING - YOUR DAILY NETFLIX SUGGESTION_


----------

*Today I’m Watching* (TIW) ist eine Webanwendung, welche beim Aufruf einen zufälligen auf Netflix verfügbaren Film vorschlägt. Hierbei kann nach Netflix-Region gefiltert werden. Benutzer können sich ebenso registrieren und Filme als gesehen markieren, um so keine wiederholten Empfehlungen zu bekommen.

### Grundfunktionen

Bei erstmaligem Aufruf der Anwendung wählt TIW einen zufälligen Film-Eintrag aus der Datenbank aus und präsentiert ihm dem Nutzer. Als Standardregion gilt hierbei aufgrund der mit Abstand größten Userbase die USA. 

Nutzer können allerdings auch ohne sich zu registrieren selber eine Region festlegen, womit dann nur noch Film vorgeschlagen werden die in dieser Region auf Netflix verfügbar sind. 

Nutzer können sich registrieren um eine persönliche _Watchlist_ zu erhalten. Hier werden alle Filme gespeichert welche der Nutzer bereits gesehen hat. Diese Filme können, müssen allerdings nicht bereits in der Datenbank vorhanden sein. Die Identifikation der Filme erfolgt hierbei über die einzigartige IMDB-ID des Filmes. 

Bei allen zukünftigen Vorschlägen von TIW wird dann die Watchlist des Nutzers mit der Liste von verfügbaren Filmen in der ausgewählten Region abgeglichen, und keine Einträge ausgewählt die in der Watchlist vorhanden sind. Somit können für den Nutzer uninteressante bzw. wiederholte Empfehlungen vermieden werden.

Die Datenbank selber wird täglich automatisch über ein Skript gefüllt, welches eine Anfrage an die inoffizielle Netflix API _UNOGS_ stellt. Dort werden für alle unterstützen Regionen die neuesten Filme abgefragt. Wenn ein Film noch nicht in der Datenbank vorhanden, wird er zusätzlich noch mit der OMDB-API (inoffizielle IMDB API) abgeglichen um erweiterte Informationen zu erhalten. Anschließend wird er in die Datenbank eingetragen. Bei dem ganzen Prozess wird darauf geachtet dass nur Filme mit einer Bewertung von mindestens 7.0 auf IMDB ausgewählt werden, um einen gewissen Qualitätsstandard in den Empfehlungen der Anwendung zu gewähren. 

### Erweiterte Funktionen

Neben den Grundfunktionen welche wir erfolgreich umsetzen konnten, gibt es auch noch einige erweiterte Funktionalitäten welche wir in Zukunft noch implementieren werden:

 - **Dienstnutzer**: Registrierte Benutzer können ihre IMDB-Rating-List ([Beispiel](http://www.imdb.com/user/ur24441005/ratings?start=1&view=detail&sort=ratings_date:desc&defaults=1&my_ratings=restrict&defaults=1&my_ratings=restrict&scb=0.011286347022157805)) als CSV Datei hochladen, welche dann geparsed und in die Watchlist eingetragen wird. Somit können Benutzer direkt von Anfang an mitteilen welche Filme sie bereits gesehen haben, und auch Empfehlungen von Filmen vermeiden die eventuell erst zukünftig in den Netflix Katalog aufgenommen werden. 
 - **Dienstgeber**: Zusätzliche Filteroptionen wie Genre.
 - **Dienstnutzer**: Bessere (sichere) User Authentication über SSL und JWT für Sessions.

### Vorschau
![](https://abload.de/img/tiwmgpgs.png)
