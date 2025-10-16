## 1. livello dati - progetto DB

Il livello dati, in alcuni casi chiamato *tier database*, tier accesso ai dati o back-end, 
è il punto in cui vengono archiviate e gestite su un DB le informazioni elaborate dall'applicazione. 
Questo può essere un sistema di gestione del database relazionale come PostgreSQL, MySQL, MariaDB, Oracle, DB2, Informix o Microsoft SQL Server 
o in un server del database  NoSQL come Cassandra, CouchDB o MongoDB. 

Nel nostro caso vogliamo usare **SQLite** (https://www.sqlite.org) che è un db relazionale basato su SQL che però non richiede l'installazione di un servizio. 
Tutte i dati del db (e la struttura stessa del DB) sono in un unico file (con estensione ```.db3```). SQLite non è un processo standalone utilizzabile di per sé, ma può essere incorporato all'interno di un altro programma.

## Come creare il progetto DB e fare delle operazioni sul DB

1. creiamo un progetto java normale
2. trasformiamolo in maven
3. aggiungiamo le dipendenze nel pom
4. scriviamo il codice per creare il DB
5. proviamo a fare alcune query
6. se vogliamo possiamo vedere il DB con https://sqlitebrowser.org/

Vediamo i singoli passi.

### 1. creazione di un progetto java 
Al solito, new java project
> attenzione, in questi progetti non usiamo la modularità di Java 9, quindi
> non creare il file `module-info.java` (oppure cancellalo)

### 2. trasformazione in maven
tasto destro sul progetto --> Configure --> Convert to maven project
Il passo 1 e 2 possono essere uniti se si crea direttamente un progetto maven.

### 3. aggiunta delle dipendenze nel pom
Nel pom.xml dobbiamo aggiungere le dipendenze (la versione corretta potrebbe cambiare):
```xml
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.50.3.0</version>
</dependency>
```
### 4. Creazione del DB
Il DB sarà in un file, chiamiamolo ```indirizzi.db3``` e decidiamo di metterlo in una directory del mio file system. 
Ad esempio in ```db``` come sottodirectory di codice. Dobbiamo creare la directory perchè il programma crea il file del db ma non la directory.

Posso creare il db anche con DB Browser for SQLite  https://sqlitebrowser.org/ 

Possiamo decidere poi di mettere anche questo file su github così chiunque potrà quando fa il clone avere già un db con alcuni dati, oppure decidere di ignorarlo.

Per rifermi al file db dovrò usare l'url così composta: ```jdbc:sqlite:<PERCORSO DEL FILE>```. 
Non volendo inserire percorsi assoluti, userò solo percorsi relativi. Così chiunque aprirà il progetto potrà eseguirlo senza dove modificare nulla.
Il percorso relativo parte dalla base del progetto eclipse. Ad esempio se dico ```d1\d3\temp.txt```, quando eseguo il programma, java andraà cercare nel folder ```d1``` nella root del progetto, poi nel sottofolder ```d2``` e lì dentro il file temp.txt-

> Se usi dei percorsi come ```jdbc:sqlite:C:\Users\Angelo\Desktop\Progetto\indirizzi.db3```
> chiunque aprirà il progetto avrà dei problemi perchè poi il progetto non esiste


Possiamo quindi scrivere un **main** in cui proviamo a vedere se crea il DB:
```java
public static String DB_REL_FILE = "db/indirizzi.db3";
public static String DB_URL = "jdbc:sqlite:" + DB_REL_FILE;
...
try {			
 Connection conn = DriverManager.getConnection(DB_URL);
 if (conn != null) {
   DatabaseMetaData meta = conn.getMetaData();
   System.out.println("The driver name is " + meta.getDriverName());
   System.out.println("A new database has been created.");
 }
 // controllo che il file esista a questo punto
 System.out.println("il file esiste? " + new File(DB_REL_FILE).exists());
} catch (SQLException e) {
  System.out.println(e.getMessage());
}
```
Dove la classe ```DriverManager``` va importata dalla libreria SQLite.
Se esegui il codice sopra, il programma crea il file se non esiste già.

### 5. proviamo a fare alcune query
Possiamo a questo punto fare delle query SQL sul db. Queste query sono scritte direttamente usando **SQL**.

#### A. creazione di una tabella con degli indirizzi
Per creare la tabella con solo due campi `NOME` e `NUMTELEFONO` usiamo una istruzione SQL direttamente sul DB.
```java
try {
	Connection conn = DriverManager.getConnection(CreateDB.DB_URL);
	if (conn != null) {
		Statement stmt = conn.createStatement();
		String sql = "CREATE TABLE INDIRIZZI (" + 
						" NOME        TEXT," + 
						" NUMTELEFONO TEXT )";
		stmt.executeUpdate(sql);
		stmt.close();
		conn.close();
		System.out.println("Table created successfully");
	}
} catch (SQLException e) {
	System.out.println(e.getMessage());
} finally {
	System.out.println("finito");
}
```
Nota che se la tabella esiste già avrò un messaggio di errore ma non succederà niente d'altro.
#### B. inserimento di alcuni indirizzi

Per inserire dei dati, fare una istruzione `INSERT`

```java
Statement stmt = conn.createStatement();
String sql = "INSERT INTO INDIRIZZI VALUES (" + " \"ANGELO\"," + " \"035897867\" )";
stmt.executeUpdate(sql);
stmt.close();
conn.close();
System.out.println("Utente inserito con successo");
```

#### C. controllo degli indirizzi inseriti

Per vedere gli indirizzi inseriti posso fare una istruzione `SELECT`

```Java
Statement stmt = conn.createStatement();
String sql = "SELECT * FROM INDIRIZZI";
System.out.println("risultati:");
ResultSet resultSet = stmt.executeQuery(sql);
// stampa i risultati
while (resultSet.next()) {
    for (int i = 1; i <= 2; i++) {
        System.out.print(resultSet.getString(i)+ " ");
    }
    System.out.println();
}
stmt.close();
conn.close();
System.out.println("query eseguita con successo");
```
## SVANTAGGI AD USARE SQL DIRETTO

Usare SQL direttamente ha tantissimi svantaggi - di astrazione ma anche di sicurezza. 

