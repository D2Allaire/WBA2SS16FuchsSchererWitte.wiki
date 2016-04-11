**1. Erklären Sie die fünf wesentlichen Elemente des frühen Web, die immer noch die Kernelemente des modernen Web sind!**  
- URL (Uniform Resource Locator) zum identifizieren einer Resource/Quelle.  
- HTTP (Hypertext Transfer Protocol): Protokoll zum Datentransfer (ursprünglich Hypertext) im Internet. 
- HTML (Hypertext Markup Language) zum veröffentlichen von Dokumenten.  
- Webserver, der Anfragen empfängt und darauf reagiert.   
- Einen Browser, als plattformunabhängige Umgebung. 

**2. Beschreiben Sie Vor- und Nachteile von Browser-basierten Anwendungen im Vergleich zu installierten Anwedungen!**  
 
Vorteile:  
- Von jedem internetfähigem Gerät abrufbar.  
- Von Platform unabhängig  
- Wartbarkeit  

Nachteile:  
- Internetverbindung benötigt  
- Mögliche Inkompatibilität mit verschiedenen Geräten  



**3. Was versteht man unter dem Begriff Request for Comments (RFC)?**  

Request for Comments ist eine Publikation, welche Informationen zu Protokollen, Konzepten und Standards des WWW enthalten.   

**4. Was versteht man unter dem Client/Server Paradigma der Interaktion? Wie ist es vom peer-to-peer Paradigma abzugrenzen?**  
 
Peer-to-Peer: Kein Server nötig. Clients übernehmen sowohl die Requests als auch die Responses (z.B. Torrents). 
Bei Client/Server: Client schickt Request an Server, der dann eine Response zurückschickt.  

**5. Beschreiben Sie Aufbau und Rolle des Uniform Ressource Locator!** 

```
http://www.funwebdev.com/index.php?page=17#article    
|             |             |        |      |
1             2             3        4      5     
       
1. Protokoll   
2. Domain  
3. Path  
4. Query String  
5. Fragment  
``` 
**6. Was versteht man unter dem Begriff Resource?**  
 
Eine Quelle von Informationen.   

**7. Was versteht man unter URL, URN, URI?**  
- **U**niform **R**essource **L**ocator (einheitlicher Ressourcenanzeiger) 
- **U**niform **R**essource **N**ame (einheitlicher Ressourcenname)
- **U**niform **R**essource **I**dentifier (einheitlicher Bezeichner für Ressourcen)

**8. Was ist die Rolle und sind die Vorteile des Domain Name System?**  
Auflösung von Hostname in IP-Adresse. 

Die Vorteile dieses Systems liegen auf der Hand. Namen lassen sich besser merken als Zahlen und eine IP-Adresse kann genauso problemlos gewechselt werden. Da der Domain-Name der IP-Adresse hierachisch übergeordnet ist, können einer Domain auch mehrere IP-Adressen zugewiesen werden.  


Das DNS hat eine Baum-Struktur (ROOT->TLD-Server->SLD-Server), und ermöglicht somit eine einfache, unabhängige Organisation der verschiedenen Instanzen. Durch Caching und Slave-Server / Weiterleitung können DNS-Informationen schnell abgerufen werden, und liegen auch bei Ausfall der entsprechenden Name-Server noch auf Secondary Name Servern oder Cache-Servern vor. 


Ein weiterer Vorteil ist, dass IP-Adressen – etwa von Web-Servern – relativ risikolos geändert werden können. Da Internetteilnehmer nur den (unveränderten) DNS-Namen ansprechen, bleiben ihnen Änderungen der untergeordneten IP-Ebene weitestgehend verborgen. Da einem Namen auch mehrere IP-Adressen zugeordnet werden können, kann sogar eine einfache Lastverteilung per DNS (Load Balancing) realisiert werden.


**9. Beschreiben Sie die wesentlichen Schritte des domain name address resolution process!** 

                                   .                 root-level        
                                 / | \
                               de com org            top-level domain
                               /  
                           microsoft                 second-level domain
                            /    \
                         www     dev

1. Der Browser schaut in der Host-Datei des Computers nach, ob die Zuordnung bereits gespeichert wurde. Wenn nicht, sendet er eine DNS Anfrage.
2. Der NS der die Anfrage bearbeitet schaut nach ob die Zuordnung im Cache liegt, wenn nicht leitet er die Anfrage weiter. 3. Es wird eine Anfrage mit der TLD an den ROOT-Server geschickt, welcher alle TLD-Server kennt.
4. Es wird eine Anfrage mit der SLD an den TLD-Server geschickt, welcher alle NS der zu der TLD gehörigen SLDs kennt.
5. Es wird eine Anfrage an den Name Server der SLD geschickt, welcher mit der entsprechenden IP antwortet. Diese wird dann gecached und die Antwort an den Browser weitergeleitet.
6. Die Internetseite wird angezeigt. 


**10. Wie viele request Operationen werden zum Anzeigen einer einzelnen Web Seite ausgeführt?**  
**11. Erklären Sie den Unterschied zwischen statischen und dynamischen Webseiten!**  

Statische Websiten bestehen aus einem Dokument, dessen Inhalt sich nicht ändert, sondern fest ist. Dynamische Webseiten haben dynamischen Inhalt, der beispielsweise aus einer Datenbank eingespeist wird. So können z.B. für jeden Benutzer unterschiedliche, an ihn angepasste Informationen angezeigt werden. 
 
**12. Erklären sie die Begriffe Anwendungslogik und Präsentationslogik!**  

Die Anwendungslogik (Model) betrifft die Logik bzw. Informationsgehalt der Ressourcen. Die Präsentationslogik (View) betrifft lediglich die Darstellung der Information. Der Controller dient als eine Art Schnittstelle: er empfängt eine Anfrage, beschafft sich die nötigen Informationen des Models, und leitet auf den entsprechenden View weiter. 

Es gibt Design Patterns (MV* wie z.B. MVC oder MVVM), die diese beiden Begriffe für "sauberes" Programmieren aufgreifen. Somit sind beide Teile des Systems voneinander getrennt, und können eventuell unabhängig von einander gewartet oder wiederverwendet werden. 

**13. Erklären Sie das Konzept der HTTP Status Codes!**  

Der Status Code gibt Auskunft über die Übertragung zwischen Client und Server und befindet sich im HTTP Header.  
  
|    Code          |    Bedeutung                 |     
|    -------------   |:----------:               |    
|    200           |   Ok                        |    
|   404           |  not found                |    
|   503           |  Internal server error     |      
 
**14. Was versteht man unter einem Servlet?**   

Als **Servlets** bezeichnet man Java-Klassen, deren Instanzen innerhalb eines Webservers Anfragen von Clients entgegennehmen und beantworten. Der Inhalt der Antworten kann dabei dynamisch, also im Moment der Anfrage, erstellt werden und muss nicht bereits statisch (etwa in Form einer HTML-Seite) für den Webserver verfügbar sein. Servlets stellen eine Weiterentwicklung der ursprünglich im Web-Bereich verwendeten Schnittstelle CGI oder anderen Konzepten dar. Java-Webanwendungen nutzen hauptsächlich Servlets, während die klassische Erzeugung dynamischer Web-Inhalte über CGI zum Beispiel mittels PHP, Ruby on Rails, Active Server Pages oder Perl erfolgt.
