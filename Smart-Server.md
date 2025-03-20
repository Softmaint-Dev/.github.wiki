
# SmartAgent Application

## Overview

**SmartAgent** è un'applicazione di gestione articoli, listini e ordini. Supporta l'autenticazione tramite JWT e interagisce con un database SQL Server per gestire i dati relativi a agenti, prodotti e ordini. Il sistema è configurabile e può essere adattato a diversi clienti tramite modifiche al database e alle configurazioni di rete.

## 1. Configurazione `application.properties`

### Parametri principali

- **spring.application.name**  
  Nome dell'applicazione. Sostituire `smartagent` con il nome dell'applicazione del cliente.

  ```properties
  spring.application.name=smartagent
  ```

- **spring.datasource.url**  
  Configurazione del datasource. Modificare in base alla VPN utilizzata.

  ```properties
  spring.datasource.url=jdbc:sqlserver://172.16.1.2\Arca16;databaseName=ADB_DOLCIBON;encrypt=false;
  ```

  - Il database in questo caso è `ADB_DOLCIBON`, e il nome del cliente (`dolcibon`) deve essere sostituito con quello del cliente prossimo.

  - Se necessario, commentare e usare il seguente per l'ambiente demo:

    ```properties
    # spring.datasource.url=jdbc:sqlserver://178.32.139.135:1433;encrypt=true;trustServerCertificate=true;databaseName=ADB_DEMO
    ```

- **spring.datasource.username** e **spring.datasource.password**  
  Credenziali per il database.

  ```properties
  spring.datasource.username=service
  spring.datasource.password=CkAVFMWSsdgxKPv6a2q3Qr
  ```

- **jwt.secret** e **jwt.expiration**  
  Parametri per la gestione del token JWT (es. 2592000000ms = 30 giorni).

  ```properties
  jwt.secret=YXNkZmdoamtscW1ucm9wdHF2d3h5eg==
  jwt.expiration=2592000000
  ```

- **FTP Server**  
  Parametri di configurazione per il server FTP dove vengono salvate le immagini.

  ```properties
  ftp.server=ws.promedya.it
  ftp.user=agent.ws
  ftp.pass=Nn66llyDoJJSi3T
  ftp.basePath=/img/dolcibon/
  ftp.baseLink=/agent/img/dolcibon/
  ```

## 2. Comandi SQL e Operazioni

### **AgenteTable**

Questi comandi vengono eseguiti al primo avvio dell'applicazione per modificare la tabella `Agente`.

```java
jdbcTemplate.execute("ALTER TABLE Agente ADD xSmartAgentPassword VARCHAR(255) NULL;");
jdbcTemplate.execute("ALTER TABLE Agente ADD xSmartAgentEnable BIT NULL;");
jdbcTemplate.execute("ALTER TABLE Agente ADD xSmartAgenteMagazzino VARCHAR(255) NULL;");
jdbcTemplate.execute("ALTER TABLE Agente ADD xSmartAgenteDocumenti VARCHAR(255) NULL;");
jdbcTemplate.execute("UPDATE Agente set xSmartAgentPassword = '', xSmartAgentEnable = '0'");
```

### **ImageTable**

Modifica della tabella `ARImg` per aggiungere la colonna `xURL`.

```java
jdbcTemplate.execute("ALTER TABLE ARImg ADD xURL VARCHAR(255) NULL;");
```

### **ScTable**

Aggiunge la colonna `xConto` alla tabella `SC`.

```java
jdbcTemplate.execute("ALTER TABLE SC ADD xConto NUMERIC(18, 0) NULL;");
```

### **Vista per ciascun Cliente**

Ogni tabella avrà una vista specifica prefissata con `x_smartagent_` per consentire un accesso tramite JPA.

### **ByteToImageScheduler**

Scheduler che recupera immagini binarie dal database, le salva su un server FTP e aggiorna l'URL nella colonna `xURL`.

## 3. Configurazioni

### **FtpConfig**

Configura il server FTP per il salvataggio delle immagini.

### **SchedulerConfig**

Configura i processi asincroni con multithreading per operazioni in background.

### **SecurityConfig**

Imposta le regole di sicurezza per proteggere le chiamate HTTP da accessi non autorizzati.

## 4. Servizi Utilizzati

### **ArcaService**

Interagisce con il database tramite JPA, restituendo informazioni attraverso viste SQL. Le viste sono necessarie per garantire l'accesso ai dati specifici per ciascun cliente.

### **AuthService**

Gestisce l'autenticazione dell'utente utilizzando una combinazione di descrizione agente e password (memorizzata come `xSmartAgentPassword`). Se l'agente è abilitato (`xSmartAgentEnable`), viene generato un token JWT per l'autenticazione.

## 5. Repository

I repository sono utilizzati per accedere ai dati dal database. Esempio di repository per la tabella `AR`:

```java
public interface ARRepository extends JpaRepository<AR, Long> {
    AR findByCdAR(String cdAR);
}
```

## 6. Sicurezza

### **JwtAuthenticationFilter**

Un filtro di autenticazione JWT verifica la presenza di un token nell'header della richiesta. Se il token è valido, l'utente è autorizzato a proseguire. In caso contrario, la richiesta riceve un errore 401 (Unauthorized).

## 7. Controller di Esempio

### **ListinoController**

Un controller che gestisce richieste per articoli e copertine, restituendo dati in formato paginato.

```java
@RestController
@RequestMapping("api/listino")
public class ListinoController {
    @Autowired
    private ArcaService service;

    @GetMapping("/copertine")
    public ResponseEntity<Map<String, Object>> copertine(
            @RequestParam int page,
            @RequestParam int size,
            @RequestParam String timeUpd) { 
        var response = service.getPaginatedData(Table.x_smartagent_Copertina.name(), page, size, "TimeUpd", "1=1", timeUpd);
        return ResponseEntity.ok().body(response);
    }

    @GetMapping("/articoli")
    public ResponseEntity<Map<String, Object>> dotes(
            @RequestParam int page,
            @RequestParam int size,
            @RequestParam String timeUpd,
            @RequestParam String cdLs) throws ParseException {
        String query = "TimeUpd >= '" + timeUpd + "'";
        if(!cdLs.equals("null")){
            var response = service.getPaginatedData(Table.x_smartagent_LSArticolo.name(), page, size, "TimeUpd", "Cd_LS = '"+cdLs+"'", timeUpd);
            return ResponseEntity.ok().body(response);
        }
        var response = service.getPaginatedData(Table.x_smartagent_LSArticolo.name(), page, size, "TimeUpd", "1=1", timeUpd);
        return ResponseEntity.ok().body(response);
    }
}
```

### **CreateDocumentController**

Un controller che gestisce la creazione di documenti e l'inserimento nel database.

```java
@RestController
@RequestMapping("/api/send")
public class CreateDocumentController {
    @Autowired
    SaveDotesRepository saveDotesRepository;

    @Autowired
    SaveDorigRepository saveDorigRepository;

    @Autowired
    ARRepository arRepository;

    @Autowired
    CFRepository cfRepository;

    @PostMapping
    public ResponseEntity<Object> getPaginatedData(@RequestBody LinkedHashMap body) {
        // Logica per salvare il documento e i dettagli
        return ResponseEntity.ok().body(body);
    }
}
```

## 8. Esempio di Vista SQL

Una vista che recupera informazioni su prodotti, prezzi, descrizioni e giacenza, specifica per cliente.

```sql
ALTER VIEW x_smartagent_lsarticolo AS
SELECT 
    IIF(
        TRY_CONVERT(NUMERIC(18, 6), ar.Larghezza) IS NULL OR TRY_CONVERT(NUMERIC(18, 6), ar.Larghezza) = 0,
        0, 
        IIF(LSScARCFGruppo.Prezzo IS NOT NULL, LSScARCFGruppo.Prezzo, lsa.Prezzo) / TRY_CONVERT(NUMERIC(18, 6), ar.Larghezza)
    ) AS prezzoSingolo,
    img.xURL, 
    ali.Aliquota, 
    ar.Descrizione AS ARDescrizione, 
    ar.Cd_Aliquota_V, 
    ar.Attributi, 
    ar.Cd_ARMisura, 
    marca.Cd_ARMarca, 
    marca.Descrizione as descrizioneMarca,
	arm.UMFatt,
    ls.Cd_LS, 
    ls.Descrizione, 
    ls.Sconto AS ScontoListino, 
    lsa.Id_LSArticolo, 
    lsa.Ud_LSArticolo, 
    lsa.Id_LSRevisione, 
    lsa.Cd_AR, 
    IIF(LSScARCFGruppo.Prezzo IS NOT NULL, LSScARCFGruppo.Prezzo, lsa.Prezzo) AS Prezzo, 
    IIF(LSScARCFGruppo.Prezzo IS NOT NULL, 1, 0) AS Promo, 
    lsa.Sconto, 
    lsa.Provvigione, 
    lsa.AScaglioni, 
    lsa.UserIns, 
    lsa.UserUpd, 
    lsa.TimeIns, 
    lsa.TimeUpd, 
    lsa.Ts, 
    COALESCE(giac.TotaleGiacenza, 0) AS TotaleGiacenza, 
    COALESCE(giac.TotaleDisponibile, 0) AS TotaleDisponibile, 
    COALESCE(giac.TotaleOrdinato, 0) AS TotaleOrdinato, 
    COALESCE(giac.TotaleImpegnato, 0) AS TotaleImpegnato,
    COALESCE(
        (SELECT STUFF( ... )) AS AttributiDescrizione
FROM dbo.LSArticolo AS lsa
...
```
