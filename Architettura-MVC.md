Vogliamo organizzare l'applicazione contatti con una architettura model-view-controller.
* il **modello** sarà una semplice lista di contatti che potrò leggere da DB (non ci preoccupiamo come)
* la **view** mostra i contatti con String, non ha alcun riferimento ne al model ne al controller
* il **controller** offre all'esterno la possibilità di aggiornare il modello e la view mediante l'aggiunat di contatti

Nel MVC, nella versione che vediamo, il modello non dipende da nessuno, no sa chi è la view e chi lo controlla. La view anch'essa non dipende da nessuno (in molti casi dipenderà dal controller). Il controller prende sia la view che il modello.

<img width="450" height="441" alt="image" src="https://github.com/user-attachments/assets/31c4646c-3436-46c0-be3b-17bd8b36748c" />

Le operazioni del **Model**, rappresentato dalla classe `Contatti`, premettono l'inizializzazione e l'aggiornamento dei contatti. Sono:
```
// metodo per recuperare i contatti inizialmente dal DB (
public static Contatti retriveStudentFromDatabase() { ..}	
// le operazioni che posso fare sul modello
// ad esempio aggiungere un contatto
public void addContatto(String n, String c) {... }
```
Le operazioni invece che posso fare sulla **View**, rappresentato dalla classe `ContattiView` è solo quella della visualizzazione di una lista di stringhe, ognuna rappresenta i contatti.
```
// stampa i contatti come lista di stringhe
public void printContatti(List<String> listaDeiContatti) { ...}
```
Il **Controller**, implementato dalla classe `ContattiController`, è quello che ha un riferimento sia al Model che alla View e ha un metodo:
```
// per aggiornare il modello
public void addContatto( ... ) { ...}
```
```
// quando il modello è aggiornato, aggiorna anche la view
private void updateView() { ...}
```
