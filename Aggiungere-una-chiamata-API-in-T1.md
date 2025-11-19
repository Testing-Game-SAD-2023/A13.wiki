# Invio di una chiamata API in T1
T1 sfrutta `RestTemplate` per l'invio delle chiamate API verso gli altri microservizi. L'invio non si basa su una chiamata
diretta al metodo `exchange()`, ma tramite il package `api`:
```
com.groom.manvsclass
└── api
    ├── ApiGatewayClient.java
    └── RestExchangeTemplateHelper.java
```

## `RestExchangeTemplateHelper`
La classe `RestExchangeTemplateHelper`, tramite il metodo `exchange()`, funge da classe wrapper per `RestTemplate` per gestire automaticamente aspetti comuni
a tutte le chiamate, quali:
* L'aggiunta del token JWT per nell'header della richiesta HTTP da inviare per autenticarla;
* La costruzione dei parametri delle query, se previsti nell'url;
* Logging e gestione degli errori.

Il metodo `exchange()` accetta in input:
* L'url dell'endpoint di destinazione, a cui devono essere già sostituiti i placeholder, se presenti;
* I parametri della query, se previsti;
* Il metodo HTTP;
* Gli header aggiuntivi;
* Il corpo della richiesta;
* Il tipo di risposta atteso.
 
```java
public <T> ResponseEntity<T> exchange(
    String url,
    Map<String, String> queryParams,
    HttpMethod method,
    HttpHeaders headers,
    Object requestBody,
    Class<T> responseType
)
```

## `ApiGatewayClient`
La classe `ApiGatewayClient` centralizza tutte le chiamate API in uscita da T1, sfruttando `RestExchangeTemplateHelper` 
per implementarle.
La nuova chiamata deve essere aggiunta come metodo pubblico di `ApiGatewayClient` e richiamare il metodo `exchange()` di
`RestExchangeTemplateHelper` per essere eseguita. Potrà poi essere utilizzata dove necessario richiamando `ApiGatewayClient`.

L'implementazione è molto simile a quella che avverrebbe richiamando direttamente `RestTemplate`.


