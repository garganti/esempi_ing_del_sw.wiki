### 3.A progetto con interfaccia a riga di comando a terminale

La prima soluzione è quella in cui usiamo come livello di presentazione un semplice terminale a caratteri (commmand line interface).
Creiamo a questo punto come al solito un progetto Java maven, ad esempio `contatti_cli`.

Questo progetto dipenderà da:

* SQLITE (da mettere nel pom al solito per i driver)
* JOOQ (solo il primo jar - non dobbiamo generare nulla stavolta)
* il progetto contatti_jooq (da mettere in maven (meglio) o come dipendenza di eclipse).

Possiamo a questo punto procedere con la scrittura di un main che faccia la mia interfaccia a caratteri.
In questo progetto possiamo usare gli oggetti Java per indirizzo. Non usiamo MAI istruzioni SQL.

### 3.B progetto con interfaccia web (webapp) basato su vaadin
E' basato su vaadin (https://vaadin.com/) che permette di scrivere una web app interamente in java.
Lo scheletro d'esempio è stato creato usando questo tool:
https://start.vaadin.com/app

1. scarichiamo un progetto d'esempio da https://start.vaadin.com/app?continue
2. facciamo un progetto puro java e per ora usiamo le Servlet
2. lo salviamo le lo aprimo con eclipse come progetto maven
3. lo eseguiamo con run maven `jetty:run`
4. lo modifichiamo per visualizzare in una grid il contenuto del DB