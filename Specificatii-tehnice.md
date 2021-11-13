# peviitor.ro
* sectiunea de motor de cautare - Apache SOLR
* Environments: 
-  _Production_
  [http://23.97.216.44/solr/#/](http://23.97.216.44/solr/#/)
-  _Beta_
  [http://zimbor.go.ro/solr/#/](http://zimbor.go.ro/solr/#/)

* validarea scraper-ului se face prima data pe Beta
* datele(locurile de munca) ajung pe Production doar dupa validarea testerului
 ## API 
- este dezvoltat in php
- suntem la versiunea 2
- pentru a insera date in motorul de cautare este nevoie de un api-key
- un api-key se obtine prin inregistrarea pe dev.peviitor.ro
- endpoint-ul clean sterge toate locurile de munca pentru o anumita companie 
- endpoint-ul update insereaza locuri de munca legate de o companie 

## dev.peviitor.ro
- autentificarea sa face cu contul de github sau gitlab
- odata autentificat, se poate genera o cheie api-key 
- daca consideri ca acest api-key este hackuit, poti sa intrii si sa generezi alta cheie
- aceasta cheie api-key se foloseste in scrapere scrise in JMeter pentru endpoint-urile clean si update
 
