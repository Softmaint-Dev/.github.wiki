Documentazione del progetto SmartAgent
Il progetto SmartAgent è un'applicazione Java Spring che gestisce diverse operazioni legate alla gestione di dati, principalmente focalizzandosi su un'integrazione con il database e su interazioni con una rete FTP per la gestione delle immagini. La configurazione, la gestione delle repository, la sicurezza e il multithreading sono alcuni dei concetti centrali del progetto.

Configurazione dell'Application Properties
L'applicazione utilizza un file application.properties che contiene configurazioni essenziali per l'applicativo, come la connessione al database, la sicurezza JWT, la gestione delle risorse statiche e altre impostazioni specifiche per il cliente.

Parametri principali
Nome dell'applicazione:

properties
Copia
Modifica
spring.application.name=smartagent
Questo parametro definisce il nome dell'applicazione. smartagent deve essere sostituito con il nome dell'applicazione specifico per il cliente (ad esempio, per il cliente "Dolcibon" si utilizza il nome "dolcibon").
Connessione al database: La connessione al database SQL Server dipende dalla VPN che si intende utilizzare, quindi:

properties
Copia
Modifica
spring.datasource.url=jdbc:sqlserver://172.16.1.2\\Arca16;databaseName=ADB_DOLCIBON;encrypt=false;
spring.datasource.username=service
spring.datasource.password=CkAVFMWSsdgxKPv6a2q3Qr
ADB_DOLCIBON deve essere sostituito con il nome del database del cliente.
Nota: La connessione può essere modificata per la VPN desiderata.
Autenticazione JWT:

properties
Copia
Modifica
jwt.secret=YXNkZmdoamtscW1ucm9wdHF2d3h5eg==
jwt.expiration=2592000000
Questi parametri sono utilizzati per la gestione della sicurezza tramite JWT (JSON Web Tokens). Il segreto (jwt.secret) e il tempo di scadenza (jwt.expiration) devono essere configurati in base alla sicurezza richiesta.
FTP per gestione immagini:

properties
Copia
Modifica
ftp.server=ws.promedya.it
ftp.user=agent.ws
ftp.pass=Nn66llyDoJJSi3T
ftp.basePath=/img/dolcibon/
ftp.baseLink=/agent/img/dolcibon/
Queste configurazioni sono necessarie per interagire con un server FTP che gestisce le immagini. La cartella dolcibon deve essere sostituita con il nome della cartella del cliente.
Commands per Database e Viste
L'applicazione esegue una serie di comandi di inizializzazione per modificare le tabelle esistenti e creare delle viste:

AgenteTable: Aggiunge colonne alla tabella Agente e inizializza alcuni valori di default:

java
Copia
Modifica
jdbcTemplate.execute("ALTER TABLE Agente ADD xSmartAgentPassword VARCHAR(255) NULL;");
jdbcTemplate.execute("ALTER TABLE Agente ADD xSmartAgentEnable BIT NULL;");
jdbcTemplate.execute("ALTER TABLE Agente ADD xSmartAgenteMagazzino VARCHAR(255) NULL;");
jdbcTemplate.execute("ALTER TABLE Agente ADD xSmartAgenteDocumenti VARCHAR(255) NULL;");
jdbcTemplate.execute("UPDATE Agente set xSmartAgentPassword = '', xSmartAgentEnable = '0'");
ImageTable: Aggiunge una colonna xURL alla tabella ARImg per memorizzare il link all'immagine:

java
Copia
Modifica
jdbcTemplate.execute("ALTER TABLE ARImg ADD xURL VARCHAR(255) NULL;");
ScTable: Aggiunge una colonna xConto alla tabella SC:

java
Copia
Modifica
jdbcTemplate.execute("ALTER TABLE SC ADD xConto NUMERIC(18, 0) NULL;");
ViewCreator: Crea viste basate sulle tabelle con il prefisso x_smartagent_:

sql
Copia
Modifica
CREATE VIEW x_smartagent_[tableName] AS ...;
Componenti principali del sistema
Configurazioni
FtpConfig: Configurazione per la gestione delle immagini tramite FTP.
SchedulerConfig: Configurazione per l'esecuzione di processi multithreading.
SecurityConfig: Configurazione per la protezione delle chiamate HTTP tramite l'uso di JWT, garantendo che solo gli utenti autorizzati possano accedere alle risorse.
Servizi
ArcaService: Gestisce le chiamate JPA per recuperare i dati necessari, esclusivamente tramite le viste create dai comandi di inizializzazione.
AuthService: Gestisce l'autenticazione degli utenti, confrontando le credenziali con quelle nel database (in particolare xSmartAgentPassword e xSmartAgentEnable) per generare un JWT.
Autenticazione
L'autenticazione è basata sulle credenziali dell'agente. Quando un agente invia il suo ID e password tramite la richiesta HTTP, l'applicazione verifica se l'account è abilitato (xSmartAgentEnable). Se la verifica è positiva, viene restituito un JWT al frontend.

Repository
I repository sono utilizzati per l'inserimento dei dati, in particolare tramite le chiamate HTTP. Esempio:

ARRepository: Recupera il CGConto per gli articoli.
SaveDotesRepository: Gestisce l'inserimento di ordini nel database.
Filtraggio Autorizzato
Il filtro JwtAuthenticationFilter è utilizzato per proteggere tutte le risorse. Esso controlla che il token JWT passato nell'header della richiesta HTTP sia valido. Se il token non è valido o assente, l'applicazione risponde con un errore 401 Unauthorized.

Scheduler
ByteToImageScheduler: Ogni tot intervallo di tempo, questo scheduler estrae immagini binarie dal database e le salva su un server FTP, associando l'URL dell'immagine alla colonna xURL del database.
Esempio di Controller
Un esempio di controller che recupera e visualizza i dati:

java
Copia
Modifica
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
    public ResponseEntity<Map<String, Object>> articoli(
            @RequestParam int page,
            @RequestParam int size,
            @RequestParam String timeUpd,
            @RequestParam String cdLs) {

        String query = "TimeUpd >= '" + timeUpd + "'";
        if (!cdLs.equals("null")) {
            var response = service.getPaginatedData(Table.x_smartagent_LSArticolo.name(), page, size, "TimeUpd", "Cd_LS = '" + cdLs + "'", timeUpd);
            return ResponseEntity.ok().body(response);
        }
        var response = service.getPaginatedData(Table.x_smartagent_LSArticolo.name(), page, size, "TimeUpd", "1=1", timeUpd);
        return ResponseEntity.ok().body(response);
    }
}
Conclusioni
L'applicazione SmartAgent è progettata per la gestione dinamica dei dati, l'autenticazione degli utenti tramite JWT e la gestione di immagini tramite FTP. I dati vengono prelevati da viste create su misura per il cliente, mentre i servizi e i repository si occupano di elaborare le informazioni. La configurazione e le personalizzazioni per ogni cliente sono facili da applicare modificando le impostazioni nel file application.properties.