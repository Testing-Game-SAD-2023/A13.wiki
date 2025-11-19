T5 sfrutta `RestTemplate` per l'invio delle chiamate API verso gli altri microservizi. Come per T1, l'invio non si basa su una chiamata
diretta al metodo `exchange()`, ma tramite un layer intermedio più complesso rispetto a quello di T1. Questa complessità è dovuta al fatto
che T5 effettua molte più chiamate API rispetto a T1.
I package che costituisce questo layer è `interfaces`:

```
com.g2
└── interfaces
    ├── BaseService.java
    ├── ServiceActionDefinition.java
    ├── ServiceConfig.java
    ├── ServiceInterface.java
    ├── ServiceManager.java
    ├── T1Service.java
    ├── T4Service.java
    ├── T7Service.java
    ├── T8Service.java
    └── T23Service
```

Qui ci limiteremo a fornire un semplice esempio di aggiunta di una nuova chiamata API e di come richiamarla all'interno del codice.
Maggiori dettagli sul package e la sua implementazione possono essere trovati qui: https://github.com/Testing-Game-SAD-2023/A13/wiki/Package-Interface .

## 1. Registrazione di una nuova chiamata API
Dato l'elevato numero di chiamate API in uscita da T5, queste sono state raccolte in classi `TxService` differenti, una per microservizio
contattabile:
* `T1Service` raccoglie tutte le chiamate verso T1;
* `T23Service` raccoglie tutte le chiamate verso T23;
* `T4Service` raccoglie tutte le chiamate verso T4;
* `T7Service` raccoglie tutte le chiamate verso T7;
* `T8Service` raccoglie tutte le chiamate verso T8;

Determinata la classe corretta, l'aggiunta della chiamata si divide in due fasi:
1. La nuova chiamata deve essere implementata come metodo privato della classe `TxService`. Ad esempio, la chiamata a T4 per creare una nuova partita
   deve essere implementata come segue:
    ```java
    private long CreateGame(GameMode gameMode, long playerId) {
            // Definisco l'url di destinazione
            final String endpoint = "/games";
    
            // Definisco il corpo della richiesta
            JSONObject obj = new JSONObject();
            JSONArray playersArray = new JSONArray();
            playersArray.put(String.valueOf(playerId));
            obj.put("gameMode", gameMode);
            obj.put("players", playersArray);
    
            // Richiamo `RestTemplate.exchange` tramite la classe intermedia
            String respose = callRestPost(endpoint, obj, null, null, String.class);
           
            // Parso la risposta e restituisco il dato che interessa a T5
            JSONObject jsonObject = new JSONObject(respose);
            return jsonObject.getInt("id");
        }
    ```

   T5 utilizza la classe `BaseService` come classe wrapper per `RestTemplate`. Questa classe wrapper offre più metodi per effettuare chiamate GET,
   POST, PUT e DELETE, in base alla forma della richiesta.
2. La nuova chiamata deve essere registrata come nuova azione nel costruttore di `TxService`:
   ```java
    registerAction("CreateGame", new ServiceActionDefinition(
                params -> CreateGame((GameMode) params[0], (long) params[1]),
                GameMode.class, Long.class));
   ```
   La registrazione associa una stringa unica all'interno di `TxService` al nuovo metodo che implementa la chiamata, facendo si che 
   possa essere poi richiamato all'esterno del package. I parametri del metodo verranno passati tramite un array di `Object`,
   e devono essere scomposti e castati. Infine, è necessario passare esplicitamente a `ServiceActionDefinition` il
   tipo dei parametri presi in input dal metodo, necessario per effettuare i controlli prima del casting.
   Nel caso di `CreateGame`, questo prende in input due parametri, il primo di tipo `GameMode` e il secondo di tipo `Long`. L'array
   passato sarà popolato da due valori da castare ai rispettivi tipi.

## 2. Richiamo della nuova chiamta API
La nuova chiamata API aggiunta può essere richiamata nel codice tramite la classe `ServiceManager`, nello specifico tramite il 
suo metodo `handleRequest()`. Per richiamare `CreateGame`, il codice richiesto è il seguente:
```java
serviceManager.handleRequest("T4", "CreateGame", Long.class, this.gameMode, this.playerID);
```

Il metodo richiede in input rispettivamente:
* Una stringa rappresentante il microservizio di destinazione della chiamata (`"T1"`, `"T23"`, ...);
* La stringa unica nella classe `TxService` con cui è stata registrala la chiamata API;
* Il tipo di ritorno atteso dalla chiamata, che corrisponde al tipo di ritorno del metodo che la implementa;
* I parametri, ordinati in sequenza, richiesti in input dal metodo.

Tutte le chiamate API effetuate da T5 devono essere eseguite tramite la classe `ServiceManager`.
