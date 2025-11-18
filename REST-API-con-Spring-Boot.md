Un microservizio Spring che espone una REST API è generalmente strutturato secondo un'architettura a livelli, dove i principali
sono:
* **Presentation layer**, generalmente rappresentato da un Controller, che funge da punto di accesso all'API ricevendo le richieste e restituendo le risposte;
* **Service layer**, generalmente costituito da una o più classi Service, che implementa la logica di business dell'API e viene richiamato dal controller per soddisfare la richiesta;
* **Persistence layer**, generalmente costituito da classi che modellano i dati e da classi che accedono ai dati, che gestisce la manipolazione dei dati necessari per implementare la logica di business.

## Breve presentazione di Spring Boot
Spring Boot è un framework Java progettato per semplificare lo sviluppo di applicazioni Spring, riducendo al minimo la configurazione necessaria e 
ottenendo applicazione che possono essere immediatamente eseguite. 
Grazie al paradigma “convention over configuration”, permette di creare servizi backend robusti con poche classi e annotazioni, 
integrando automaticamente componenti fondamentali come server embedded, gestione della configurazione e dependency injection.

Uno degli utilizzi più comuni di Spring Boot è la realizzazione di REST API. Nel nostro caso, aggiungere nuove operazioni a una REST API significa 
definire nuovi endpoint o ampliare quelli esistenti, modellando correttamente dati, richieste e risposte.

Come si vedrà anche nelle pagine successive di questa guida, molte funzionalità sono già implementate da Spring e devono solo essere abilitate e 
configurate tramite annotazioni.

## Presentation Layer
Il Presentation layer è solitamente rappresentato da uno o più classi Controller. I Controller si occupano di:
* Associare metodi HTTP e URL alle funzionalità offerte dal microservizio;
* Ricevere i dati dalla richiesta HTTP (body, parametri URL, query string) e convertirli a entità di dominio;
* Chiamare il Service appropriato inoltrandogli i dati ricevuti nella richiesta;
* Preparare la risposta HTTP per restituire il risultato ricevuto dal Service chiamato, impostando anche il codice HTTP appropriato.

Vediamo un esempio dell'operazione `GET /games/player/{playerId}` della REST API implementata da T4, che dato l'id di un giocatore/studente, ne restituisce
tutte le partite giocate:
```java
@GetMapping("/games/player/{playerId}")
public ResponseEntity<List<GameDTO>> getAllPlayerGames(
        @PathVariable("playerId") Long playerId) {
    List<GameDTO> games = gameService.getAllPlayerGames(playerId);
    return ResponseEntity.ok(games);
}
```

Il metodo `getAllPlayerGames` viene eseguito quanto T4 riceve una richiesta HTTP di tipo GET sull'url `/games/player/{playerId}`.
Il metodo si aspetta di ricevere nell'url l'id del giocatore, nello specifico al posto del parametro `{playerId}` e lo assocerà alla 
variabile `Long playerId` che potrà essere usata all'interno del codice. Questa associazione viene specificata tramite l'annotazione
`@PathVariable("playerId")`. La conversione del valore da `String` a `Long` viene effettuata automaticamente da Spring.

Estratto l'id del giocatore dalla richiesta, il controller chiama il metodo `gameService.getAllPlayerGames()` della classe Service `GameService`.
Questo metodo implementa la logica di business che si occupa di recuperare le partite del giocatore. La lista di partite giocate è restituita come una lista di 
`GameDTO`.

Il metodo del controller restituisce un oggetto `ResponseEntity`. Questa classe modella una risposta HTTP e ne semplifica la costruzione. La maggior parte dei metodi dei vari controller dell'applicazione 
restituiscono una `ResponseEntity` della seguente forma:
```java
return ResponseEntity.status(codice_http).body(risposta);
```
`status` contiene il codice HTTP associato alla risposta, mentre `build` il suo contenuto. In caso di necessità, è possibile estenderne la forma per restituire anche un header personalizzato.

Le classi Controller devono essere il più minimali possibile, limitandosi a ricevere la richiesta, chiamare il relativo Service che la soddisfa e restituire una risposta.

### Jackson
Jackson è la libreria usata da Spring per la serializzazione e deserializzazione JSON. Spring Boot configura automaticamente 
un ObjectMapper e usa i suoi HttpMessageConverter per:
* Convertire il corpo JSON delle richieste in oggetti Java (solitamente modellati tramite DTO);
* Convertire automaticamente gli oggetti Java restituiti dai controller in JSON.

La conversione può essere personalizzata tramite annotazioni.

## Service Layer
Il Service layer è rappresentato generalmente da uno o più classi Service che implementano la logica di business della REST API. In poche parole, i Service contengono
il codice necessario per restituire una risposta alla richiesta ricevuta dal controller, tra cui:
* Validazione avanzata dei parametri ricevuti nella richiesta;
* Coordinazione delle Repository per l'accesso ai dati;
* Costruzione dei dati da restituire nella risposta.

Riprendendo l'esempio di prima, vediamo l'implementazione del metodo `gameService.getAllPlayerGames()`:
```java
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
```

Il metodo richiama il metodo `gameRepository.findByPlayerId()` dell'interfaccia Repository `GameRepository`, che è la classe che implementa
le query sql per le partite giocate. Le partite giocate, restituite come una lista di entità di dominio `Game`, vengono convertite nei relativi 
DTO prima di essere restituite al controller. Per facilitare la conversione da entità di dominio a DTO, può essere implementata una classe
Mapper che si occupa di eseguirla.

### Entità di dominio e design pattern Data Transfer Object (DTO)
Spring adotta, e consiglia di adottare, molti dei design pattern previsti per il linguaggio Java. Tra questi vi è la definizione e l'uso di
classi DTO per la comunicazione dei dati tra, ad esempio, microservizi differenti o tra client e server. In molti casi non è opportuno esporre 
al client tutte le proprietà dell’entità, ad esempio per motivi di sicurezza o perché alcuni campi non sono rilevanti..

Prendiamo ad esempio il caso di T23, che offre la possibilità di richiedere la lista di giocatori registrati nell'applicazione. L'entità `Player` 
comprende anche la proprietà `password`, che mantiene la password hashata usata dal giocatore per accedere al suo account. Non vogliamo però che questo dato sensibile sia 
esposto all'esterno e di conseguenza non possiamo restituire l'oggetto `Player` così com'è. Possiamo però definire una classe `PlayerDTO`, che contiene tutti i campi
di `Player` meno la `password`, e restituire quella al controller.

Oltre al caso descritto in questo esempio, che mostra l'uso del DTO per modellare la risposta di una REST API, il DTO può anche essere usato per modellare il corpo della
richiesta che la REST API si aspetta.

Il DTO può essere gestito sia nel presentation layer sia nel service layer, non esistono linee guida precise su dove posizionarlo. Nel nostro caso, abbiamo scelto di gestirlo
nelle classi Service per tenere i Controller il più minimali possibili.

## Persistence Layer
Il Persistence layer è rappresentato dalle classi Model, che modellano le entità del dominio del microservizio, e dalle classi Repository, che implementano la logica di 
comunicazione con il database. Questo è l'unico layer che può comunicare direttamente con il database. 

Tramite Spring Data JPA nella maggior parte dei casi non è necessario scrivere alcuna query per interrogare il database:
è sufficiente definire un'interfaccia che estende `JpaRepository` e scegliere dei nomi significativi (nella forma prevista) per i metodi necessari mancanti in `JpaRepository`.
Le query più complesse sono comunque da definire manualmente.

JPA (implementato da Hibernate in Spring Boot) si occupa di:
* Mappare le classi Java su tabelle del database;
* Fornire repository CRUD;
* Eseguire query (JPQL, SQL, specification);
* Gestire persistenza, transazioni e relazioni.

Vediamo ora l'implementazione del metodo `findByPlayerId()` dell'interfaccia `GameRepository`:
```java
@Query(value = "SELECT * " +
        "FROM games AS g JOIN players AS p ON g.id = p.game_id " +
        "WHERE :playerId = p.player_id", nativeQuery = true)
List<Game> findByPlayerId(@Param("playerId") Long playerId);
```

In questo caso la query è stata definita manualmente tramite l'annotazione `@Query`, specificando che il linguaggio usato è quello natio sql (`nativeQuery = true`).
Maggiori dettagli su JPA sono riportati qui: https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html .

## Generazione e gestione delle eccezioni
Supponiamo di star interrogando T4 per restituirci una specifica partita dato il suo id. Se la partita non esiste, T4 deve restituire
un'apposita risposta che indichi la sua assenza, affiancata da uno specifico codice HTTP che indichi il fallimento della richiesta.
L'idea è di lanciare un'eccezione custom (modellata per descrivere l'errore) nel Service layer, catturarla e restituire la risposta apposita.
Piuttosto che gestire ogni eccezione nella classe Controller, Spring consiglia di creare una classe che intercetti e ne centralizzi la gestione, annotandola con 
`@ControllerAdvice`.
La classe conterrà poi un metodo per ogni eccezione da gestire, come il seguente:
```java
@ExceptionHandler(GameNotFoundException.class)
public ResponseEntity<ApiErrorBackend> gameNotFound(GameNotFoundException e, Locale locale) {
    return ResponseEntity.status(HttpStatus.NOT_FOUND).body(
            new ApiErrorBackend(messageSource.getMessage("errors.game.notFound", null, locale)));
}
```

Il metodo mostrato catture le eccezioni di tipo `GameNotFoundException` (specificato tramite l'annotazione `@ExceptionHandler()` con valore `GameNotFoundException.class`)
e restituisce una risposta HTTP, modellata come per il Controller con la classe `ResponseEntity`, con codice `404` e un messaggio apposito.


