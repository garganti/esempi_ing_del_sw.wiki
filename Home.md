# Esempi di architetture per l'applicazione contatti 

Prova di applicazione per il corso di ing. del software per studiare l'architettura a 3 livelli con una piccola app per la gestione di contatti. 

### Requisiti (breve)

Ogni contatto è un nome e un `NOME` (come testo) e un `NUMTELEFONO` sempre come testo.
Si vuole visualizzare i contatti e inserirne uno nuovo.

### Specifica dei requisiti
TODO casi d'uso etc.

# Architetture

## Architettura a tre livelli

Si vuole implementare il tutto con una architettura a tre livelli.

1. Il primo livello è quello dei Database layer ed è il progetto contatti_db_sqlite

2. Il secondo livello business e persistenza è il progetto  contatti_jooq

3. il terzo livello è quello di presentazione 
    * con una interfaccia CLI (testuale) molto semplice
    * con vaadin ed è il progetto contatti_webapp_vaadin

Puoi scaricare tutto il codice già completo facendo il clone di questo progetto. 
Altrimenti costruisci i diversi progetti tu seguendo questa guida passo a passo.

```
====================
|   layer web/GUI  |
====================
        |
        V
====================
|   layer logico   |
====================
        |
        V
====================
|  layer database  |
====================
```


#### passo dopo passo

[1. come creare il progetto db](primolivello_db.md)

[2. creiamo il livello business/persistenza degli oggetti](secondolivello.md)

[3. creiamo il livello di presentazione](presentationlayer.md)

## esempio di invocazione implicita

il progetto contatti_invimplicita

## esempio di MVC

il progetto contattiMVC
