# Caso concreto di studio: T4
Dopo aver visto la struttura generale di un microservizio Spring, analizzeremo un esempio pratico di implementazione di una REST API in Spring Boot, utilizzando come caso di studio il microservizio T4, 
responsabile della persistenza delle partite giocate nel sistema.

T4 è strutturato come segue:
```
com.t4.gamerepo
├── controller
│   └── advices
├── filter
├── mapper
├── model
│   ├── dto
│   └── repositories
├── service
│   └── exceptions
└── GamerepoApplication.java
```

dove:
1. **`controller`**: contiene il Controller REST che espone gli endpoint del modulo. **`advices`** include il gestore globale delle eccezioni, utilizzato per tradurre le eccezioni del livello service in risposte HTTP appropriate.
2. **`mapper`**: include le classi mapper responsabili della trasformazione tra DTO ed entità del dominio.
3. **`model`**: contiene il modello di dominio principale del modulo. Il sottopackage **`dto`** contiene tutti i Data Transfer Object utilizzati per l’interazione con il client, mentre **`repositories`** include le Repository Spring Data JPA utilizzare per accedere e persistere le entità nel database.
4. **`service`**: contiene la logica di business. Ogni Service incapsula un’area specifica di funzionalità, come la gestione di partite, round o turni dei giocatori. Il sottopackage **`exceptions`** definisce tutte le eccezioni personalizzate lanciate dal livello service per segnalare errori specifici del dominio (ad esempio, stato di gioco non valido, round mancante, ecc.).
5. **`filter`**: contiene i filtri applicati alle richieste HTTP in entrata. Non è importate ai fini di questa guida.

Il microservizio si basa su un'architettura a layer:
```html
[ Client ]
⇕
[ Controller ] → [ Exception Handler ]
⇕
[ Service ] → [ Mapper to/from DTO ] // dove necessari
⇕
[ Repository ↔ Entity ]
⇕
[ Database ]

```

## Avvio del microservizio
Il punto di avvio di un'applicazione Spring Boot è generalmente definito in una classe `Application`, posizionata nella root del progetto, annotata con 
`@SpringBootApplication` e un metodo main. Questa classe viene generata automaticamente creando un progetto Spring Boot.

```java
@SpringBootApplication
public class GamerepoApplication {

    public static void main(String[] args) {
        SpringApplication.run(GamerepoApplication.class, args);
    }

}
```

## Presentation Layer 
T4 definisce una sola classe Controller, `GameController`, che espone tutte le operazioni della REST API, e di una classe per la gestione delle eccezioni, 
`GameExceptionHandler`, situata nel sottopackage `advice`.

```java
@CrossOrigin
@RestController
@RequestMapping("/games")
public class GameController {

    private final GameService gameService;

    public GameController(GameService gameService) {
        this.gameService = gameService;
    }
    
    @GetMapping("/player/{playerId}")
    public ResponseEntity<List<GameDTO>> getAllPlayerGames(
            @PathVariable("playerId") Long playerId) {
        List<GameDTO> games = gameService.getAllPlayerGames(playerId);
        return ResponseEntity.ok(games);
    }

    /*
     * Gli altri metodi non sono stati riportati per motivi di spazio      
     */
    
    @PostMapping("")
    public ResponseEntity<GameDTO> createGame(@Validated @RequestBody CreateGameDTO createGameDTO) {
        GameDTO createdGame = gameService.createGame(createGameDTO);
        return ResponseEntity.status(HttpStatus.CREATED).body(createdGame);
    }

    /*
     * Gli altri metodi non sono stati riportati per motivi di spazio
     */
    
    @PutMapping("/{gameId}/rounds/last/turns/{turnNumber}")
    public ResponseEntity<TurnDTO> closeTurn(
            @PathVariable("gameId") Long gameId,
            @PathVariable("turnNumber") int turnNumber,
            @Validated @RequestBody CloseTurnDTO closeTurnDTO) {

        TurnDTO closedTurn = gameService.endTurn(gameId, turnNumber, closeTurnDTO);
        return ResponseEntity.ok(closedTurn);
    }
    
}

```

Analizziamo le annotazioni della classe:
* L'annotazione `@CrossOrigin` permette al controller di accettare richieste cross-origin. Una richiesta cross-origin è una richiesta, ad esempio, effettuata da
  una pagina web verso un dominio differente da quello del server che serve quella pagina;
* L'annotazione `@RestController` dice a Spring di configurare la classe come un controller per una REST API;
* L'annotazione `@RequestMapping("/games")` informa spring di anteporre a tutti gli url a cui sono associati i metodi il prefisso `/games`. Quindi, l'url effettivo
  a cui è associato il metodo `getAllPlayerGames()` è `/games/player/{playerId}`;
* L’annotazione `@PathVariable` permette di leggere i valori specificati direttamente dal percorso (path) dell’URL e mapparli nei parametri del metodo del controller.
* L'annotazione `@RequestBody` indica a Spring che il contenuto del corpo della richiesta HTTP (HTTP request body) deve essere letto e convertito automaticamente in un oggetto Java.
* L'annotazione `@Validated`, che generalmente precede `@RequestBody`, indica a Spring di attivare la validazione del corpo della richiesta rispetto alle annotazioni
 riportate nella classe che lo modella (come `@NotNull`, `@NotBlanck`, ...). 
* L'annotazione `@GetMapping` associa il metodo ad una richiesta HTTP GET, `@PostMapping` ad una richiesta POST, `PutMapping` ad una richiesta PUT e `@DeleteMapping` ad una richiesta DELETE.

Anche se `GameController` definisce un costruttore, questo non viene mai utilizzato nel codice per istanziarlo. Spring adotta il
meccanismo chiamato Dependency Injection (DI), attraverso il quale le dipendenze di una classe (ovvero gli oggetti di cui essa ha bisogno per funzionare) 
non vengono create dalla classe stessa, ma fornite (“iniettate”) dal framework. Sarà quindi Spring a occuparsi di istanziare tutti gli oggetti necessari all'avvio 
del microservizio.
Nello specifico, Spring crea autonomamente gli oggetti (detti bean) annotati con `@Component`, `@Service`, `@Repository` e `@RestController`, li conserva 
in un contenitore apposito e quando una classe ha bisogno di uno di questi bean, Spring lo rileva e lo inietta automaticamente.


La classe `GlobalExceptionHandler` cattura e centralizzata delle eccezioni lanciate dal Service layer:
```java
@ControllerAdvice
public class GlobalExceptionHandler {

    private final MessageSource messageSource;

    public GlobalExceptionHandler(MessageSource messageSource) {
        this.messageSource = messageSource;
    }

    @ExceptionHandler(GameNotFoundException.class)
    public ResponseEntity<ApiErrorBackend> gameNotFound(GameNotFoundException e, Locale locale) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(
                new ApiErrorBackend(messageSource.getMessage("errors.game.notFound", null, locale)));
    }

    @ExceptionHandler(PlayerNotInGameException.class)
    public ResponseEntity<ApiErrorBackend> playerNotInGame(PlayerNotInGameException e, Locale locale) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(
                new ApiErrorBackend(messageSource.getMessage("errors.players.notFoundInGame", null, locale)));
    }

    /*
     * Gli altri metodi non sono stati riportati per motivi di spazio
     */
}
```

La classe è annotata, come indicato nella guida precedente, con `@ControllerAdvice`, per indicare a Spring di catturare qui le eccezioni riportate. Ogni metodo gestisce poi una specifica eccezione 
tramite `@ExceptionHandler()`.

## Service Layer
Il Service layer di T4 definisce tre classi Service: `GameService`, `RoundService` e `TurnService`, che espongono rispettivamente la logica associata alle partire, 
ai round di una partita e ai turni di un round. 

In molti esempi online i diversi Service di un’applicazione vengono presentati come componenti indipendenti, ciascuno dedicato alla gestione di una singola entità del dominio.
Nel nostro caso, invece, `TurnService` dipende da `RoundService`, che a sua volta dipende da `GameService,` riflettendo la gerarchia logica del dominio del microservizio: 
un turno non può esistere senza un round e un round non può esistere senza una partita.
Il Controller, che lavora sul concetto di “partita”, utilizza quindi GameService come punto di ingresso, e attraverso di esso accede ai servizi inferiori della gerarchia.

Vediamo ora il `GameService`:
```java
/**
 * Service che gestisce le operazioni di CREATE, READ, UPDATE sulle partite.
 * <p>
 * Richiama {@link RoundService} per la gestione dei round.
 * </p>
 */
@AllArgsConstructor
@Service
public class GameService {

    private final GameRepository gameRepository;
    private final RoundService roundService;
    private final MapperFacade mapperFacade;

    private final Logger logger = LoggerFactory.getLogger(GameService.class);

    /**
     * Utility privata che recupera una partita dal database tramite il suo ID.
     *
     * @param gameId l'ID del gioco
     * @return il DTO dell'entità {@link Game} estratta
     * @throws GameNotFoundException se la partita non esiste
     */
    private Game findGame(Long gameId) {
        return gameRepository.findById(gameId)
                .orElseThrow(() -> new GameNotFoundException("Game not found"));
    }

    /**
     * Recupera una partita dal database tramite il suo ID.
     *
     * @param gameId l'ID del gioco
     * @return il DTO dell'entità {@link Game} estratta
     * @throws GameNotFoundException se la partita non esiste
     */
    public GameDTO getGameById(Long gameId) {
        Game game = findGame(gameId);
        return mapperFacade.toDTO(game);
    }

    /**
     * Recupera tutte le partite a cui ha partecipato un giocatore.
     *
     * @param playerId l'ID del giocatore
     * @return la lista di DTO delle partite estratte
     */
    public List<GameDTO> getAllPlayerGames(Long playerId) {
        List<Game> games = gameRepository.findByPlayerId(playerId);
        return games.stream().map(mapperFacade::toDTO).toList();
    }

    /*
     * Gli altri metodi non sono stati riportati per motivi di spazio
     */

    /**
     * Crea una nuova partita con i giocatori indicati per la modalità {@link GameMode} specificata.
     *
     * @param dto il dto contenente la richiesta di creazione della partita
     * @return il DTO della partita inizializzata
     * @throws DuplicatedPlayersInGameException se ci sono giocatori duplicati nella lista
     */
    @Transactional
    public GameDTO createGame(CreateGameDTO dto) {
        GameMode gameMode = dto.getGameMode();
        List<Long> players = dto.getPlayers();
        Set<Long> playersSet = new HashSet<>(players);

        // Non è previsto che un giocatore possa giocare contro se stesso
        if (playersSet.size() != players.size())
            throw new DuplicatedPlayersInGameException("Duplicated players in game");

        Game newGame = new Game(gameMode, players);
        newGame.setStatus(GameStatus.CREATED);

        return mapperFacade.toDTO(gameRepository.save(newGame));
    }

    /**
     * Apre un nuovo round in una partita esistente. Il numero del round è automaticamente impostato al successivo del
     * precedente.
     *
     * @param gameId l'ID della partita
     * @param dto    il dto contente la richiesta di creazione del nuovo turno
     * @return il DTO del round avviato
     * @throws GameAlreadyClosedException   se la partita è già conclusa
     * @throws FoundRoundNotClosedException se l'ultimo round registrato (precedente a questo) non è ancora stato chiuso
     */
    @Transactional
    public RoundDTO startRound(long gameId, CreateRoundDTO dto) {
        String classUT = dto.getClassUT();
        String type = dto.getType();
        OpponentDifficulty difficulty = dto.getDifficulty();
        int roundNumber = dto.getRoundNumber();

        Game game = findGame(gameId);

        if (game.getClosedAt() != null)
            throw new GameAlreadyClosedException("Game already closed");

        List<Round> rounds = game.getRounds();
        if (!rounds.isEmpty() && game.getLastRound().getClosedAt() == null)
            throw new FoundRoundNotClosedException("The last round has not been closed, can't create a new round");

        Round newRound = roundService.createRound(roundNumber, classUT, type, difficulty);
        game.addRound(newRound);
        game.setStatus(GameStatus.STARTED);
        gameRepository.save(game);

        logger.info("Created Round {} for game {}", newRound.getRoundNumber(), gameId);
        return mapperFacade.toDTO(newRound);
    }

    /*
     * Gli altri metodi non sono stati riportati per motivi di spazio
     */
}
```

Partiamo con le annotazioni:
* L'annotazione `@Service` dice a Spring di trattare la classe come un Service e soprattutto di istanziarla automaticamente e iniettarla dove necessario;
* L'annotazione `@AllArgsConstructor`, della libreria Lombok, permette di generare automaticamente, in fase di compilazione, il costruttore della classe con tutte
  le dipendenze necessarie, in questo caso `RoundService`, `GameRepository` e `MapperFacade`;
* L'annotazione `@Transactional` dice a Spring di eseguire tutte le operazioni del metodo annotato in maniera atomica. Nello specifico:
  1. Apre una transazione prima di entrare nel metodo;
  2. Esegue tutto il codice del metodo;
  3. Se tutto va bene, esegue il commit, salvando tutte le modifiche nel database;
  4. Se avviene un'eccezione unchecked (tipo `RuntimeException`), esegue il rollback e annulla tutte le modifiche.
  Questa annotazione ci consente di evitare inconsistenze nel database dovute al fallimento di un metodo.

Il metodo `startRound` usa l'annotazione `@Transactional` per evitare inconsistenze tra una partita e i suoi round. Infatti, la chiamata a `roundService.createRound()` porta alla
creazione e salvataggio del round nel database, che viene solo successivamente nell'esecuzione associato alla partita.

In caso di errori, come detto, il Service lancia eccezioni custom che li rappresentano. `GameAlreadyClosedException` viene lanciato, ad esempio, quando si cerca di aprire un round in una partita già conclusa.
L'eccezione sarà poi cattura e gestita da `GlobalExceptionHandler`.

### Entità di dominio, DTO e Mapper 
T4 implementa il design pattern DTO tramite una serie di classi DTO che modellano richieste e risposte HTTP. Per facilitare la conversione da DTO a entità di dominio e viceversa, nel microservizio sono state implementate
una serie di classi mapper richiamabili per la conversione. 
Per ridurre la quantità di codice da scrivere, T4 importa la dipendenza Maven `MapStruct` che, similmente a quanto avviene per le Repository, genera il codice del Mapper durante la compilazione.

Il mapper usato per `Game` è il seguente:
```java
import com.t4.gamerepo.model.Game;
import com.t4.gamerepo.model.dto.response.GameDTO;
import org.mapstruct.Mapper;

@Mapper(componentModel = "spring", uses = {RoundMapper.class, TurnMapper.class, PlayerResultMapper.class})
public interface GameMapper {

    GameDTO gameToGameDTO(Game game);
}
```

L'annotazione `@Mapper` avvisa Spring di richiamare `MapStruct` per la generazione del codice. `componentModel = "spring"` informa di trattare la mappa come un bean, e quindi
inizializzarla e iniettarla automaticamente. `GameDTO`, come visibile sotto, è composto da altri DTO per restituire i `Round` e i `PlayerResult` (i risultati dei giocatori nella partita).
```java
public record GameDTO(
        Long id,
        List<Long> players,
        GameStatus status,
        GameMode gameMode,
        Map<Long, PlayerResultDTO> playerResults,
        List<RoundDTO> rounds,
        Timestamp startedAt,
        Timestamp closedAt
) {
}
```

Affinché la conversione abbia successo, è necessario definire dei Mapper appositi e indicare a `MapStruct` di usarli per generare con successo quello `GameMapper`. Questo viene
fatto aggiungendo `uses = {...}`, dove indichiamo a `MapStruct` di richiamare i Mapper `RoundMapper`, `TurnMapper` (necessario a `RoundMapper`) e `PlayerResultMapper` per effettuare il mapping dei DTO interni alla classe. 

## Persistence Layer
Il Persistence layer si compone di tutte le classi Entity che modellano le entità e le relative Repository nel sottopackage `repository`.
Generalmente una classe Entity corrisponde ad una tabella del database che, tramite specifiche annotazioni, permettono di configurare facilmente.
Ogni istanza di una Entity rappresenta una entry del database.

Vediamo la classe `Game`, che modella una partita:
```java
/**
 * Entità che rappresenta una partita.
 * <p>
 * Traccia i giocatori partecipanti, lo stato del gioco, la modalità di gioco associata, i round giocati e il risultato
 * finale ottenuto da ciascun giocatore.
 * </p>
 */
@Entity
@Table(name = "games")
@Getter
@Setter
@NoArgsConstructor
@ToString
public class Game {

    /**
     * Identificativo univoco della partita
     */
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;

    /**
     * Lista degli ID dei giocatori partecipanti
     */
    @ElementCollection
    @CollectionTable(name = "players", joinColumns = @JoinColumn(name = "game_id"))
    @Column(name = "player_id")
    private List<Long> players;

    /**
     * Stato corrente della partita
     */
    @Enumerated(EnumType.STRING)
    private GameStatus status;

    /**
     * Modalità di gioco scelta
     */
    @Enumerated(EnumType.STRING)
    private GameMode gameMode;

    /**
     * Mappa dei risultati dei giocatori.
     * La chiave è l'ID del giocatore, il valore è il risultato {@link PlayerResult}.
     */
    @ElementCollection
    @CollectionTable(name = "game_player_results", joinColumns = @JoinColumn(name = "game_id"))
    @MapKeyColumn(name = "player_id")
    private Map<Long, PlayerResult> playerResults = new HashMap<>();

    /**
     * Lista dei round della partita.
     * Cascade = ALL indica che le operazioni sul Game si propagano ai round.
     */
    // Con cascade = CascadeType.ALL delego la gestione nel db dei Round a Game, ovvero se salvo/aggiorno/elimino il
    // genitore lo stesso avviene anche per i figli
    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "game_id")
    @OrderBy("roundNumber ASC")
    private List<Round> rounds = new ArrayList<>();

    /**
     * Timestamp di apertura della partita
     */
    @Temporal(TemporalType.TIMESTAMP)
    @CreationTimestamp
    private Timestamp startedAt;

    /**
     * Timestamp di chiusura della partita
     */
    @Temporal(TemporalType.TIMESTAMP)
    private Timestamp closedAt;

    public Game(GameMode gameMode, List<Long> players) {
        this.gameMode = gameMode;
        this.players = players;
    }

    /**
     * Aggiunge un nuovo round alla partita.
     *
     * @param newRound il nuovo round da aggiungere
     */
    public void addRound(Round newRound) {
        rounds.add(newRound);
    }

    /**
     * Restituisce l'ultimo round della partita.
     * <p>
     * Annotato con {@link JsonIgnore} per evitare problemi di serializzazione con Jackson
     * quando i round non sono ancora registrati.
     * </p>
     *
     * @return l'ultimo round o {@code null} se non esistono round
     */
    @JsonIgnore
    public Round getLastRound() {
        if (rounds == null || rounds.isEmpty()) {
            return null;
        }
        return rounds.get(rounds.size() - 1);
    }

}
```

La classe utilizza le seguenti annotazioni:
* L’annotazione `@Entity` indica a JPA che la classe rappresenta un’entità persistente e deve essere mappata su una tabella del database;
* L’annotazione `@Table(name = "games")` specifica il nome della tabella associata all’entità, in questo caso `games`;
* Le annotazioni Lombok `@Getter`, `@Setter`, `@NoArgsConstructor` e `@ToString`, di `Lombok`, generano automaticamente metodi getter, setter, il costruttore senza argomenti e il metodo `toString()`;
* L’annotazione `@Id` identifica il campo che rappresenta la chiave primaria dell’entità;
* L’annotazione `@GeneratedValue(strategy = GenerationType.AUTO)` delega a JPA la scelta della strategia da usare per generare automaticamente il valore della chiave primaria;
* L’annotazione `@ElementCollection` indica che il campo rappresenta una collezione di valori primitivi o tipi embeddable memorizzati in una tabella separata e non in un’entità autonoma;
* L’annotazione `@CollectionTable(name = "...", joinColumns = ...)` definisce il nome della tabella di appoggio per una `@ElementCollection` e specifica la colonna di join verso la tabella principale (`games`);
* L’annotazione `@Column(name = "player_id")` specifica il nome della colonna che conterrà i valori della collezione degli ID dei giocatori;
* L’annotazione `@MapKeyColumn(name = "player_id")` definisce la colonna che rappresenta la chiave della mappa `playerResults`, utile quando si salvano mappe tramite `@ElementCollection`;
* L’annotazione `@Enumerated(EnumType.STRING)` istruisce JPA a salvare gli enum come stringhe testuali invece che come valori numerici, migliorando leggibilità e stabilità del database;
* L’annotazione `@OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)` definisce la relazione uno-a-molti tra `Game` e `Round`, propagando tutte le operazioni (salvataggio, aggiornamento, eliminazione) ai Round e rimuovendo dal database i Round non più referenziati;
* L’annotazione `@JoinColumn(name = "game_id")` specifica la colonna di foreign key nella tabella dei Round, indicando che la relazione è gestita dal lato `Game`;
* L’annotazione `@OrderBy("roundNumber ASC")` ordina automaticamente la lista dei Round in base al campo `roundNumber`;
* L’annotazione `@Temporal(TemporalType.TIMESTAMP)` indica il tipo di dato temporale da usare nel database, salvando data e ora nei campi `startedAt` e `closedAt`;
* L’annotazione `@CreationTimestamp` (fornita da Hibernate) valorizza automaticamente `startedAt` con la data e ora di creazione della partita;
* L’annotazione `@JsonIgnore` impedisce a Jackson di serializzare il metodo `getLastRound()` per evitare problemi di serializzazione o informazioni incomplete esposte nella risposta JSON.

**Attenzione:** alcune annotazioni legate alla persistenza potrebbero cambiare in base al tipo di database scelto. Quelle mostrate qui sono quelle usate per PostgreSQL

La Repository associata è `GameRepository`:
```java
public interface GameRepository extends JpaRepository<Game, Long> {

    @Query(value = "SELECT * " +
            "FROM games AS g JOIN players AS p ON g.id = p.game_id " +
            "WHERE :playerId = p.player_id", nativeQuery = true)
    List<Game> findByPlayerId(@Param("playerId") Long playerId);
}
```

La Repository definisce "esplicitamente" solo la query `findByPlayerId`, che restituisce tutte le partite associate al giocatore indicato. Tutte le altre query utilizzate, 
come `save()`, vengono autogenerate da Spring al momento della compilazione.
L'annotazione `@Param("playerId")` indica che il valore di `Long playerId` deve essere sostituito nella query a `:playerId`.


