# peviitor.ro
## UX/UI
* sectiunea de motor de cautare - Apache SOLR
* Environments: 
-  _Production_
  [http://23.97.216.44/solr/#/](http://23.97.216.44/solr/#/)
-  _Beta_
  [http://zimbor.go.ro/solr/#/](http://zimbor.go.ro/solr/#/)

* validarea scraper-ului se face prima data pe Beta
* datele(locurile de munca) ajung pe Production doar dupa validarea testerului
- v01 este scris in HTML5, CSS3, JavaScript vanilla 
- v02 (versiunea curenta) este dezvoltat in ReactJS, Redux, HTML5, SCSS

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
- ne trebuie un proces prin care validam legatura dintre user si companie

## admin.peviitor.ro
- prin pagina de administrator, se poate implementa procesul de validare legatura intre user si companie 
- se poate suspenda un user (disable)
- un user disabled are cheia api-key invalida(nu mai poate face update si clean)
- se poate face enable edit pentru field-ul de Numele Companiei
- un user disabled, la logare pe dev.peviitor.ro va primi un mesaj "Cont suspendat"

## Scraper
- exista un template in JMeter
- scraper-ul contine urmatorul framework: 
  1. Clean
  2. incarca pagina de cariere al companiei 
    2.1 extrage titlul locului de munca, link-ul, localitatea si tara

  3. crearea listei cu locurile de munca 
  4. scrie in baza de date lista cu locurile de munca 
 - scraper-ul poate fi scris si in alt limbaj de programare 

## Versiuni
- v01 este arhivat: [https://v01.peviitor.ro/](https://v01.peviitor.ro/)
- v02 este in productie [https://peviitor.ro/](https://peviitor.ro/)
 