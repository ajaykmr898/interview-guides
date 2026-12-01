# Sicurezza applicativa e delle API

La sicurezza applicativa protegge codice, dati e operazioni esposte agli utenti; nelle API i controlli devono valere per ogni richiesta e risorsa. I principi generali sono in [Fondamenti di cybersecurity](39-cybersecurity-fundamentals.md); le implementazioni dei framework restano nelle rispettive guide.

## Indice

- [Rischi applicativi e OWASP](#rischi-applicativi-e-owasp)
- [Vulnerabilità e mitigazioni](#vulnerabilità-e-mitigazioni)
- [Identità, sessioni e token](#identità-sessioni-e-token)
- [Controlli e sviluppo sicuro](#controlli-e-sviluppo-sicuro)

## Rischi applicativi e OWASP

### OWASP Top 10:2025 — categorie e limiti

**OWASP (Open Worldwide Application Security Project) Top 10:2025** è un documento di awareness sui rischi delle applicazioni web, non una checklist che dimostri la sicurezza di un prodotto. Le categorie sono aggregate: una stessa vulnerabilità può intersecare più controlli. La versione pubblicata verificata il 1 dicembre 2026 è [Top 10:2025](https://top10.owasp.org/2025/).

| Categoria | Rischio rappresentativo | Controllo da verificare |
| --- | --- | --- |
| **A01 Broken Access Control** | Lettura o modifica di oggetti altrui per policy assente o aggirabile. | Autorizzazione server-side su azione, oggetto e proprietà; deny by default. |
| **A02 Security Misconfiguration** | Debug, default o risorse esposte ampliano la superficie di attacco. | Configurazioni minime revisionate e controllate negli ambienti di rilascio. |
| **A03 Software Supply Chain Failures** | Dipendenze o pipeline compromesse portano codice vulnerabile o malevolo in produzione. | Inventario, aggiornamenti verificati, provenienza e controlli sulla build. |
| **A04 Cryptographic Failures** | Dati sensibili esposti per cifratura assente, chiavi o password gestite male. | Protezione adeguata dei dati e gestione delle chiavi; vedi [crittografia](39-cybersecurity-fundamentals.md#crittografia-e-fiducia). |
| **A05 Injection** | Input trattato come sintassi SQL, HTML/script o altri comandi. | Query parametrizzate e output encoding secondo il contesto. |
| **A06 Insecure Design** | Il flusso di business non prevede limiti o controlli necessari. | Threat modeling, requisiti di sicurezza e test dei casi di abuso. |
| **A07 Authentication Failures** | Identità o sessioni possono essere assunte indebitamente. | Password protette, sessioni robuste, rate limiting e verifiche appropriate. |
| **A08 Software or Data Integrity Failures** | Codice, aggiornamenti o dati non attendibili sono eseguiti o accettati senza verifica. | Verificare integrità/provenienza; evitare deserializzazione non fidata. |
| **A09 Security Logging & Alerting Failures** | Eventi di sicurezza non sono rilevati o investigabili in tempo. | Log utili, alert e risposta provata, senza registrare segreti. |
| **A10 Mishandling of Exceptional Conditions** | Errori e stati anomali causano leak, fail-open o comportamento imprevedibile. | Gestione esplicita dei fallimenti, limiti e risposta sicura. |

Nel 2025 **SSRF non è una categoria A10 autonoma** come nella lista 2021: OWASP la mappa in A01. La posizione in classifica non misura automaticamente il rischio della propria applicazione; valutare esposizione, impatto e controlli nel contesto.

### Rischi specifici delle API e autorizzazione sugli oggetti

Le API espongono identificativi e proprietà che il client può modificare. **BOLA (Broken Object Level Authorization)** è l'accesso a un oggetto senza verificare che il soggetto possa usarlo; **IDOR (Insecure Direct Object Reference)** descrive il riferimento diretto manipolabile che può rendere visibile tale difetto. Un ID difficile da indovinare riduce tentativi casuali, ma non sostituisce l'autorizzazione. Separare inoltre i permessi sulla **funzione** (`DELETE` o endpoint amministrativo) da quelli sull'**oggetto** e sulle sue proprietà (`owner_id`, stato, prezzo).

L'[OWASP API Security Top 10:2023](https://api-security.owasp.org/editions/2023/en/0x11-t10/) mette in evidenza BOLA, broken function/property authorization, consumo illimitato di risorse e SSRF. È una lista specifica per API, distinta dalla Top 10 web 2025; non occorre copiarla tutta qui. Per metodi e status del contratto HTTP vedi [API REST](../api/16-restful-apis.md#contratto-http-delle-risorse).

## Vulnerabilità e mitigazioni

### XSS e CSRF

| Vulnerabilità | Come nasce | Impatto pratico | Mitigazione principale e limite |
| --- | --- | --- | --- |
| **XSS (Cross-Site Scripting)** | Dati non fidati sono inseriti in HTML, JavaScript o DOM come codice. | Script nel contesto dell'utente può leggere/modificare dati accessibili e compiere azioni. | Output encoding per il contesto e API DOM sicure; l'encoding HTML da solo non rende sicura una stringa in JavaScript o in un URL. |
| **CSRF (Cross-Site Request Forgery)** | Un sito esterno induce il browser a inviare una richiesta autenticata automaticamente da cookie. | Azioni non volute con i privilegi della vittima. | Token anti-CSRF associato alla sessione e controllo dell'origine quando appropriato; `SameSite` aiuta ma non basta in ogni scenario. |
| **SQL injection** | Input diventa sintassi di una query SQL costruita dinamicamente. | Lettura, modifica o cancellazione di dati; possibile escalation secondo i privilegi DB. | Valori parametrizzati e privilegi minimi; i parametri non sostituiscono autorizzazione né validano identificatori SQL. |
| **SSRF (Server-Side Request Forgery)** | Il server effettua richieste verso una destinazione controllata dal client. | Accesso a servizi interni, metadata o dati non esposti al client. | Allowlist di destinazioni e controllo egress; DNS e redirect possono cambiare la destinazione effettiva. |
| **Broken access control** | Manca una verifica server-side per azione, oggetto o proprietà. | Accesso o modifica di dati altrui e funzioni privilegiate. | Policy per risorsa e funzione su ogni richiesta; il solo login o filtro nella UI non è sufficiente. |

Per **XSS**, il confine critico è il passaggio da dato a contenuto interpretato dal browser. Rendering di testo, attributi, URL e codice JavaScript richiedono regole diverse; evitare sink pericolosi e usare l'escaping del template nel contesto documentato. Un esempio Python valido **solo per testo nel corpo HTML**:

```python
from html import escape

def render_title(title: str) -> str:
    return f"<span>{escape(title, quote=True)}</span>"
```

Per parametri URL usare un encoder URL sul **valore**, non sull'intero URL; per dati destinati a JavaScript preferire passaggi come dati tramite API sicure, senza interpolarli in uno script inline. Una **CSP (Content Security Policy)** ben configurata riduce alcuni effetti di XSS, ma non ripara un sink vulnerabile. Vedi la [guida OWASP XSS](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html).

Per **CSRF**, la difesa dipende da come il browser invia le credenziali: una sessione su cookie è inviata automaticamente alle richieste ammesse dal browser; un bearer token aggiunto esplicitamente in `Authorization` non segue lo stesso meccanismo, pur esponendosi ad altri rischi se accessibile a script. `SameSite` non blocca tutte le richieste same-site da sottodomini e XSS può aggirare molte protezioni CSRF. Validare il token sul server e non usare `GET` per mutazioni. Vedi la [guida OWASP CSRF](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html).

### SQL injection e SSRF

Una query parametrizzata separa la **struttura SQL** dai **valori** non fidati. Esempio con una connessione `sqlite3` già aperta: `title` è passato come dato, non concatenato alla query.

```python
def find_by_title(db, title: str):
    return db.execute(
        "SELECT id, title FROM todos WHERE title = ?",
        (title,),
    ).fetchall()
```

`fetchall()` restituisce le righe trovate, eventualmente una lista vuota; un errore SQL solleva un'eccezione. I placeholder non possono rappresentare nomi di tabella, colonne o parole chiave: per tali scelte usare una allowlist di identificatori definiti dall'applicazione. La query parametrizzata previene questa forma di injection, non la lettura di record non autorizzati. Vedi la [guida OWASP SQL injection](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html).

**SSRF** attraversa il confine client → server → rete: un parametro apparentemente innocuo, come l'URL di un'anteprima, può far raggiungere dal server endpoint interni o servizi cloud. Preferire host, schema e porta scelti dall'applicazione o una allowlist stretta; controllare la destinazione risolta e limitare l'egress. Se sono ammessi redirect, validare ogni nuova destinazione e impedire che DNS rebinding aggiri la policy. Bloccare solo stringhe come `localhost` è insufficiente; la policy di rete riduce l'impatto ma non sostituisce la validazione della destinazione. Vedi la [guida OWASP SSRF](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html).

### Broken access control e controlli server-side

**Autenticazione** identifica il soggetto; **autorizzazione** decide se quel soggetto può eseguire un'azione su una risorsa. Per `PATCH /todos/{id}`, il server deve derivare `user_id` dalla sessione/token verificato e applicare ownership alla query, senza fidarsi di un `owner_id` inviato dal client. Esempio minimale con `sqlite3`:

```python
def complete_todo(db, todo_id: str, user_id: str) -> bool:
    cur = db.execute(
        "UPDATE todos SET completed = 1 WHERE id = ? AND owner_id = ?",
        (todo_id, user_id),
    )
    db.commit()
    return cur.rowcount == 1
```

`False` significa Todo assente **o** non autorizzato: la risposta esterna può essere `404` se la policy evita di rivelare l'esistenza dell'oggetto. L'esempio non mostra validazione dell'input e gestione transazionale completa; il controllo di accesso vale anche per lettura, creazione, cancellazione e campi modificabili. Eseguire i controlli in codice server-side affidabile, con **deny by default** e test per utenti/ruoli diversi; l'interfaccia nascosta non è una barriera.

## Identità, sessioni e token

### Autenticazione, sessioni e cookie

Una **sessione browser** usa un identificatore opaco che il server associa allo stato autenticato. Il cookie va protetto con `Secure` (solo HTTPS), `HttpOnly` (non leggibile da JavaScript) e `SameSite` scelto secondo i flussi cross-site richiesti; nessun attributo da solo elimina XSS o CSRF. Rigenerare l'ID dopo login/cambio di privilegi, imporre scadenza idle e assoluta secondo il rischio e invalidare la sessione **sul server** al logout: cancellare solo il cookie non revoca una copia sottratta. Per i dettagli vedi la [guida OWASP alle sessioni](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html).

Proteggere le password con una KDF dedicata e salt, mai con hash veloci generici: il meccanismo è nel capitolo [Fondamenti](39-cybersecurity-fundamentals.md#encoding-vs-hashing-vs-cifratura). Limitare tentativi di login e richieste costose con soglie contestuali e monitoraggio, evitando che il rate limiting blocchi indiscriminatamente utenti legittimi. Non mettere session ID, access token o segreti in URL o log: URL possono finire in cronologia, referrer e sistemi di osservabilità.

Un **bearer token** autorizza chiunque lo possieda finché valido: usarlo su TLS, limitarne scope e durata e proteggerne memorizzazione. Il logout di una sessione server-side può essere immediato; revocare un token stateless già emesso richiede un meccanismo aggiuntivo o attenderne la scadenza.

### OAuth 2.0 vs OpenID Connect vs JWT

| Concetto | Scopo | Cosa produce/usa | Errore comune |
| --- | --- | --- | --- |
| **OAuth 2.0** | Delega/autorizzazione di accesso a risorse fra resource owner, client, authorization server e resource server. | Access token con scope/audience e durata; il formato non deve essere JWT. | Trattarlo da solo come protocollo di login. |
| **OpenID Connect (OIDC)** | Identità/autenticazione interoperabile sopra OAuth 2.0. | **ID token** e claims per il client, oltre agli access token per risorse. | Presentare l'ID token come autorizzazione all'API. |
| **JWT (JSON Web Token)** | Formato di token JSON con claims, firmabile e/o cifrabile. | Token con claim come `iss`, `aud`, `exp`; può essere usato in più protocolli. | Credere che ogni JWT sia cifrato, revocabile da sé o equivalga a OAuth. |

In OAuth il client ottiene un access token dall'authorization server e lo presenta al resource server, che deve verificarne validità, audience, scope e policy sulla risorsa. Per client pubblici, **Authorization Code con PKCE (Proof Key for Code Exchange)** protegge il codice; la [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) richiede PKCE per tali client, sconsiglia l'implicit grant e vieta il resource owner password credentials grant. Gli access token restano distinti dagli ID token OIDC; un refresh token, quando emesso, serve a ottenere nuovi access token e richiede custodia/rotazione o revoca secondo il deployment.

Un JWT **firmato** permette di rilevare modifiche, ma il payload è leggibile; un JWT **cifrato** protegge il contenuto. Prima di fidarsi di un JWT validare firma e algoritmo consentito, chiave associata all'issuer, `iss`, `aud`, scadenza e tipo/uso del token; non accettare un ID token al posto di un access token. La revoca immediata di un token distribuito può richiedere stato server-side o introspezione; scadenza breve riduce il periodo di esposizione ma non elimina il replay. Vedi [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725) e la [specifica OIDC](https://openid.net/specs/openid-connect-core-1_0.html).

## Controlli e sviluppo sicuro

### Input validation, output encoding e API sicure

Validare **sul server** forma e regole di business: per `POST /todos`, `title` deve essere stringa non vuota dopo `trim`; per `PATCH`, almeno un campo ammesso e `completed` booleano. Una validazione client migliora l'esperienza, ma l'input può arrivare direttamente all'API. Preferire una allowlist di campi modificabili per evitare mass assignment di proprietà come `owner_id`; applicare l'autorizzazione per oggetto **e proprietà** prima di aggiornare.

L'**output encoding** dipende dalla destinazione: testo HTML, attributo, parametro URL e stringa JavaScript hanno parser diversi. Non confonderlo con input validation; entrambi servono in punti differenti. Per errori e status (`400` input non valido, `401` non autenticato, `403` vietato, `404` assente o non divulgabile, `5xx` guasto) vedi [contratto HTTP](../api/16-restful-apis.md#rappresentazioni-errori-e-collezioni). Restituire dettagli utili al client senza stack trace, query o segreti; registrare il contesto diagnostico in log protetti.

**CORS (Cross-Origin Resource Sharing)** indica al browser quali origini possono leggere risposte cross-origin; non è autenticazione né autorizzazione e non limita client non-browser. Con credenziali, consentire solo origini esplicite necessarie (schema, host, porta), non `*`; verificare separatamente sessione, CSRF e policy dell'API. I limiti di richiesta/consumo proteggono risorse costose, ma vanno tarati per operazione e identità, non trattati come difesa universale.

### Secure coding, dipendenze ed error handling

- **Review e test mirati:** includere casi negativi per ownership, ruoli, campi modificabili, input e fallimenti dei servizi esterni; testare il confine server-side e il contratto tra client e API. Un test di login riuscito non prova l'autorizzazione sugli oggetti.
- **Dipendenze e supply chain:** tenere inventario e lockfile, preferire fonti attendibili, aggiornare in modo verificato e controllare vulnerabilità/provenienza di pacchetti e artefatti. Lo scanner non rileva tutti i difetti e un lockfile non garantisce da solo una build affidabile; il rischio include tool e pipeline, non soltanto librerie runtime.
- **Configurazione:** disattivare debug e credenziali di default in produzione, limitare privilegi, esporre solo endpoint necessari e verificare differenze fra ambienti. La sola configurazione di un WAF non corregge codice vulnerabile.
- **Errori e osservabilità:** gestire timeout, eccezioni e input anomali con comportamento esplicito e fail-closed quando una decisione di sicurezza non può essere presa; loggare eventi di autenticazione/autorizzazione e alertare su segnali rilevanti senza includere password, token o dati sensibili. Non trasformare ogni errore in un generico successo né esporre dettagli interni nella risposta.

**Limiti:** una CSP riduce parte degli effetti XSS ma non sostituisce l'output encoding; `SameSite` è un livello aggiuntivo contro CSRF; per SSRF redirect e DNS richiedono controlli ripetuti. Token rubati possono essere riutilizzati fino a scadenza/revoca e aggiornamenti di dipendenze possono introdurre regressioni: verificare i controlli nel contesto del threat model, senza affidarsi a un solo meccanismo.
