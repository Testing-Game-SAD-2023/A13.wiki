# Estendere una REST API esistente
Vediamo ora come estendere una REST API esistente, per aggiungere ad esempio una nuova operazione. Per l'integrazione è consigliato
partire dal Persistence layer e risalire fino al Presentation layer.

Il tipico ciclo di lavoro è il seguente:
* Definizione della funzionalità da introdurre;
* Aggiunta, se necessario, di un'entità che modelli il dato interessato;
* Aggiunta di una nuova Repository o estensione di quella esistente che manipola il dato;
* Aggiunta di un nuovo Service, se mancante, o estensione di quello esistente, se opera già sul dato;
* Creazione o aggiornamento degli eventuali DTO necessari per modellare richieste e risposte;
* Creazione di un nuovo Controller per gestire richieste relative a quel dato, o estensione di quello esistente con i gli endpoint necessari;
* Aggiornamento delle eccezioni, se la nuova funzionalità introduce errori.

Come esempio, vogliamo aggiungere a una generica REST API un'operazione che restituisce gli amministratore registrati in un database MySQL. Per semplicità, tutte le classi necessarie saranno definite ex-novo.

## Definizione della nuova Entity
Partiamo aggiungendo una nuova classe Entity `Admin` che definisca un amministratore, accompagnata da tutte le annotazioni necessarie ad abilitarne la persistenza.
Dovremo quindi configurare il nome della tabella e il nome del database di destinazione, indicare a Spring di trattare la classe come Entity e definire i vincoli sulle 
colonne.

L'amministratore sarà identificato da un id autogenerato da Spring, ma volgiamo comunque che la mail associata sia unica. Definiamo Getter, Setter e Costruttori in quanto
cono necessari per la serializzazione e deserializzazione automatica con Jackson.

```java
@Table(name = "Admins", schema = "studentsrepo")    // la tabella si chiamerà Admins e sarà salvata nel database studentsrepo
@Entity                                             // la classe è da trattare come entità
@Getter                                             // annotazione lombok che aggiunge tutti i metodi getter
@Setter                                             // annotazione lombok che aggiunge tutti i metodi setter        
public class Admin {

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;

    @Column(unique = true, nullable = false)        // Il valore di email deve esse unico nella colonna e non può essere vuoto
    private String email;
    private String name;
    private String surname;
    private String password;

    public Admin(String name, String surname, String email, String password) {
        this.email = email;
        this.name = name;
        this.surname = surname;
        this.password = password;
    }

    public Admin() {

    }
}
```

## Definizione della nuova Repository
Aggiungiamo una nuova interfaccia Repository `AdminRepository` per poter interrogare la tabella Admins:
```java
public interface AdminRepository extends JpaRepository<Admin, Long> {
    
}
```

L'interfaccia è vuota perchè per questo esempio sono sufficienti i metodi forniti da `JpaRepository`.

## Definizione della classe Service
Ora che il persistence layer è completato, passiamo a implementare la logica di business necessaria per la nuova funzionalità con la classe `AdminService`:
```java
@Service // annotiamo la classe come Service           
public class AdminService {

    private final AdminRepository adminRepository;

    public AdminService(AdminRepository adminRepository) {
        this.adminRepository = adminRepository;
    }

    public List<AdminSummaryDTO> getAllAdmins() {
        List<Admin> admins = adminRepository.findAll();

        List<AdminDTO> adminSDTOs = new ArrayList<>();
        for (Admin admin : admins) {
            adminDTOs.add(new AdminDTO(admin.getName(), admin.getSurname(), admin.getEmail()));
        }

        return adminDTOs;
    }
}
```

La classe necessita della Repository appena creata per operare, che viene passata tramite costruttore. Si occuperà poi Spring di chiamare il costruttore
e passargli l'istanza di `AdminRepository`. Il metodo `getAllAdmins()` richiama il metodo `findAll()` (fornito da JpaRepository) per estrarre tutti gli 
amministratori salvati nel database e li restituisce sotto forma di DTO.

La classe DTO `AdminDTO` ci permette di filtrare le proprietà della classe `Admin` e restituire solo i dati che interessano al servizio chiamante. In questo caso, non 
vogliamo esporre all'esterno, per motivi di sicurezza, l'id e la password associati ai vari amministratori
```java
@AllArgsConstructor         // annotazione lombok che aggiunge il costruttore con tutti gli argomenti
@NoArgsConstructor          // annotazione lombok che aggiunge il costruttore vuoto
@Getter
@Setter
public class AdminDTO {
    private String email;
    private String name;
    private String surname;
}
```

## Definizione della classe Controller
Aggiungiamo ora una nuova classe Controller `AdminController`, che andrà ad esporre tutte le operazioni che la REST API permette sugli amministratori:
```java
@RestController
@RequestMapping("/admins")      // tutti i path saranno preceduti dal prefisso "/admins"
public class AdminController {

    private final AdminService adminService;

    public AdminController(AdminService adminService) {
        this.adminService = adminService;
    }
    
    @GetMapping("")            
    public ResponseEntity<List<AdminDTO>> getAllAdmins() {
        List<AdminDTO> adminDTOs = adminService.getAllAdmins();
        return ResponseEntity.ok(adminDTOs);
    }
}
```

Il Controller si occuperà solo di ricevere le richieste, inoltrarle al relativo Service e restituire le risposte. La nuova operazione sarà esposta sull'url `/admins` e associata al metodo HTTP GET.

## Gestione delle eccezioni
Vogliamo ora estendere il Service creato per lanciare un'eccezione nel metodo `getAllAdmins()` nel caso in cui non la Repository restituisca una lista vuota. Partiamo definendo l'eccezione custon `AdminsNotFoundException`:
```java
public class AdminsNotFoundException extends RuntimeException {
    public AdminsNotFoundException(String message) {
        super(message);
    }
}
```

Estendiamo `AdminService`:
```java
@Service        
public class AdminService {

    private final AdminRepository adminRepository;

    public AdminService(AdminRepository adminRepository) {
        this.adminRepository = adminRepository;
    }

    public List<AdminSummaryDTO> getAllAdmins() {
        List<Admin> admins = adminRepository.findAll();
        
        if (admins.isEmpty())
            throw new AdminsNotFoundException("Nessun admin trovato");

        List<AdminDTO> adminSDTOs = new ArrayList<>();
        for (Admin admin : admins) {
            adminDTOs.add(new AdminDTO(admin.getName(), admin.getSurname(), admin.getEmail()));
        }

        return adminDTOs;
    }
}
```

Definiamo ora la classe `GlobalExceptionHandler`, annotata con `@ControllerAdvice`, che catturerà e gestirà l'eccezione, restituendo una risposta HTTP apposita:

```java
@ControllerAdvice
public class GlobalExceptionHandler {

    private final MessageSource messageSource;

    public GlobalExceptionHandler(MessageSource messageSource) {
        this.messageSource = messageSource;
    }

    @ExceptionHandler(AdminsNotFoundException.class)
    public ResponseEntity<ApiErrorBackend> gameNotFound(AdminsNotFoundException e, Locale locale) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(
                new ApiErrorBackend(messageSource.getMessage("errors.game.notFound", null, locale)));
    }
}
```

Tramite `@ExceptionHandler(AdminsNotFoundException.class)`, Spring eseguirà il metodo `gameNotFound()` per gestire l'eccezione. La classe utilizza i Resource Bundle di Spring 
per occuparsi della traduzione del messaggio da restituire. La classe `ApiErrorBackend` definisce semplicemente un template comune di risposta in caso di errori.

## Organizzazione del Package
La struttura finale del package sarà la seguente:
```
base.package
├── controller
│   ├── advices
│   │   └── GlobalExceptionHandler.java
│   └── AdminController.java
├── model
│   ├── Admin.java
│   ├── dto
│   │   └── AdminDTO.java
│   └── repositories
│       └── AdminRepository.java
└── service
    ├── AdminService.java
    └── exceptions
        └── AdminsNotFoundException.java
```


