### 2. Progetto JOOQ

Per realizzare il secondo livello usiamo JOOQ - in alternativa potremmo usare JPA, Hybernate ....

E' basato su JOOQ (https://www.jooq.org/) che crea a partire da un DB le classi java per la persistenza. Questo ci permetterà di accedere al DB **senza scrivere codice SQL**. (JOOQ può essere usato anche in altro modo, con SQL)

Accederemo (in lettura e scrittura) ai dati del db come oggetti Java. Questo ci permette di evitare l'uso diretto di SQL rendendo la nostra applicazione più mantenibile, leggibile, e sicura.

### 1. creazione di un progetto java e trasformazione in maven
come prima

### 2. aggiungiamo la dipendenza a JOOQ nel pom.xml

```xml
<dependency>
	<groupId>org.jooq</groupId>
	<artifactId>jooq</artifactId>
	<version>3.18.7</version>
</dependency>
<!-- These may not be required, unless you use the GenerationTool
manually for code generation -->
<dependency>
	<groupId>org.jooq</groupId>
	<artifactId>jooq-meta</artifactId>
	<version>3.18.7</version>
</dependency>
<dependency>
	<groupId>org.jooq</groupId>
	<artifactId>jooq-codegen</artifactId>
	<version>3.18.7</version>
</dependency>
```
Aggiungiamo anche la dipendenza (con maven o con eclipse) al progetto 1 di db (non è necessario ma così possiamo accedere alle costanti delle classi là).

> se usi maven, puoi aggiungere la dipendenza nel pom (un po' più complesso)

> se usi le dipendenze di progetti eclipse puoi fare così: tasto destro -> Build path -> Configure Build Path
> poi vai sul tab Project e aggiungi il progetto 1 sotto le dipendenze del classpath


### 4. scriviamo il codice per generare le classi 

Adesso generiamo automaticamente il codice Java per accedere al db. Per fare questo scriviamo del codice java (in alternativa si può fare con maven).

Il codice è nella classe `GenerateCode` che usa la classe `GenerationTool` di JOOQ.

```java
Configuration configuration = new Configuration()
		.withJdbc(new Jdbc().withDriver("org.sqlite.JDBC")
		.withUrl(CreateDB.DB_URL))
		.withGenerator(new Generator()
		.withDatabase(new Database().withName("org.jooq.meta.sqlite.SQLiteDatabase").withIncludes(".*")
		.withExcludes(""))
		.withTarget(new Target().withPackageName("contatti.jooq.generated")
		.withDirectory("src-generated/")));
GenerationTool.generate(configuration);
```
Alcune note: 
* dobbiamo dire dove trova il file con il DB. Si può usare ad esempio `CreateDB.DB_URL` che avevamo definito
* dobbiamo dire dove viene generato il codice. Si può dire ad esempio in `src-generated`. 
E' importante poi aggiungere questo folder tra i folder che contengono codice (con build path-> add as source folder)


### 5. scriviamo del codice di esempio di accesso al DB

A questo punto se voglio inserire degli indirizzi, posso usare le istruzioni di JOOQ. Ad esempio

```java
Connection conn = DriverManager.getConnection(CreateDB.DB_URL);
DSLContext create = DSL.using(conn, SQLDialect.SQLITE);
IndirizziRecord giovanni = new IndirizziRecord("giovanni", "0355667700");
int result = create.insertInto(Indirizzi.INDIRIZZI).set(giovanni).execute();
System.out.println(result);
```
