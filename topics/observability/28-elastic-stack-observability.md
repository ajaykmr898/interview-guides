# Elastic Stack (ELK) e observability

L'Elastic Stack unisce raccolta, trasformazione, indicizzazione e visualizzazione della telemetria. **ELK** indica storicamente Elasticsearch, Logstash e Kibana; oggi nello stack rientrano anche Beats ed Elastic Agent. Qui il focus è il percorso dei log; per indice, mapping e ricerca vedere [Elasticsearch](../search/27-elasticsearch.md), per i segnali e gli obiettivi generali dell'observability vedere [Architettura e DevOps](../engineering/15-architecture-devops.md#observability).

## Indice

- [Componenti e flusso dei dati](#componenti-e-flusso-dei-dati)
- [Raccolta e trasformazione dei log](#raccolta-e-trasformazione-dei-log)
- [Analisi e visualizzazione](#analisi-e-visualizzazione)
- [Affidabilità e diagnosi](#affidabilità-e-diagnosi)

## Componenti e flusso dei dati

### Elasticsearch, Logstash e Kibana

Un flusso tipico è **sorgente → Beat/Elastic Agent → Logstash facoltativo → Elasticsearch → Kibana**. Elasticsearch conserva e rende interrogabili gli eventi; Kibana li esplora e visualizza, ma non è lo storage. Logstash riceve, trasforma e inoltra eventi quando servono elaborazioni, sorgenti o destinazioni aggiuntive. Una pipeline di ingest Elasticsearch può intervenire subito prima dell'indicizzazione anche senza Logstash.

| Componente | Responsabilità | Quando serve |
| --- | --- | --- |
| Elasticsearch | Indicizzare log e metriche e rispondere alle ricerche. | È il livello dati dello stack; dettagli nel [capitolo dedicato](../search/27-elasticsearch.md). |
| Logstash | Pipeline server-side con input, filter e output. | Trasformazioni o instradamento che richiedono un livello separato. |
| Kibana | Discover, dashboard, alert e strumenti di gestione. | Analisi e condivisione dei dati già acquisiti. |

L'invio diretto dall'Agent o da un Beat a Elasticsearch riduce componenti e latenza quando bastano le integrazioni e le ingest pipeline disponibili. Logstash aggiunge flessibilità e buffering, ma anche capacità da dimensionare, configurazione e un altro punto di guasto. Una conferma di raccolta non prova da sola che l'evento sia indicizzato o visibile in dashboard.

### Beats, Elastic Agent e Fleet

I **Beats** sono shipper specializzati: Filebeat raccoglie log, Metricbeat metriche. **Elastic Agent** raccoglie più tipi di dati con un unico agente e usa integrazioni per definire sorgenti e asset. Entrambi possono inviare direttamente a Elasticsearch o passare da Logstash; scegliere in base a integrazioni, output e funzioni realmente supportati dalla versione in uso. Beats rimane una scelta valida per installazioni esistenti o requisiti non coperti dall'Agent.

| Modalità | Configurazione | Trade-off |
| --- | --- | --- |
| Agent gestito da Fleet | Policy e integrazioni distribuite centralmente tramite Kibana/Fleet. | Semplifica gestione e aggiornamenti di molti host, ma richiede il piano di controllo Fleet. |
| Agent standalone | Policy mantenuta localmente in YAML (YAML Ain't Markup Language). | Riduce la dipendenza dalla gestione centralizzata, ma rollout e aggiornamenti sono a carico dell'operatore. |
| Beats | Configurazione dei singoli shipper. | Adatto a raccolte mirate; più tipi di telemetria possono richiedere più shipper. |

Fleet gestisce configurazione e stato degli Agent gestiti; i dati seguono l'output configurato. La scelta Fleet/standalone non cambia il ruolo di Elasticsearch come destinazione finale della ricerca.

## Raccolta e trasformazione dei log

### Ingestione, parsing e campi coerenti

Un log strutturato, per esempio JSON (JavaScript Object Notation), separa timestamp, livello, servizio e messaggio; un log testuale richiede parsing e i record multilinea richiedono una regola di raccolta coerente prima di considerarli un unico evento. Conservare il testo grezzo quando utile alla diagnosi, senza indicizzare indiscriminatamente campi sensibili o ad alta cardinalità.

Normalizzare l'istante dell'evento in `@timestamp` con fuso orario esplicito: il tempo di ingestione può essere successivo e una data errata nasconde eventi dai filtri temporali di Kibana. ECS (Elastic Common Schema) offre nomi condivisi come `service.name`, `log.level` e `trace.id`, utili per correlare fonti diverse; non implica che ogni sorgente li produca già. Validare tipi e campi prima dell'indicizzazione, senza ripetere qui i [mapping Elasticsearch](../search/27-elasticsearch.md#mapping-field-type-e-analyzer).

Un parser deve rendere visibili i fallimenti: tag come `_jsonparsefailure` o `_dateparsefailure` vanno contati e investigati. Scartare silenziosamente le righe malformate falserebbe dashboard e alert.

### Pipeline Logstash e ingest pipeline

La pipeline Logstash collega **input → filter → output**: l'input riceve eventi, i filtri li modificano e l'output li invia. I filtri possono eseguire parsing, rinominare campi o arricchire dati; una configurazione può scegliere più output. L'ingest pipeline Elasticsearch applica invece processor ai documenti in arrivo prima di indicizzarli, sui nodi con ruolo `ingest`. I due livelli possono coesistere; evitare trasformazioni duplicate e misurare dove si concentra il carico.

Esempio locale di Logstash: incollare su `stdin` una riga JSON come `{"event_time":"2026-01-10T12:00:00Z","message":"timeout"}`. Il filtro espande il JSON sotto `parsed`, imposta `@timestamp` dalla data e `stdout` mostra l'evento risultante.

```ruby
input { stdin {} }
filter {
  json { source => "message" target => "parsed" }
  date { match => ["[parsed][event_time]", "ISO8601"] }
}
output { stdout { codec => rubydebug } }
```

L'esempio stampa localmente e non invia dati a Elasticsearch. In produzione l'output Elasticsearch richiede endpoint, autorizzazioni e TLS (Transport Layer Security) coerenti con il deployment; provare filtri e destinazione prima del rollout. Se il JSON non è valido, il filtro aggiunge `_jsonparsefailure` e non produce il documento atteso: gestire quel percorso esplicitamente.

| Scelta | Trasformazione | Limite principale |
| --- | --- | --- |
| Logstash | Prima dell'invio; plugin, condizionali e output multipli. | Servizio e risorse aggiuntivi da gestire. |
| Ingest pipeline Elasticsearch | Processor sul documento prima dell'indicizzazione. | Consuma risorse del cluster e non divide un documento in più documenti. |

## Analisi e visualizzazione

### Discover, data view e dashboard Kibana

Una **data view** identifica indici, data stream o alias consultabili e, per dati temporali, il campo usato dal filtro del tempo. In Discover *classico* si seleziona la data view, si restringe l'intervallo e si cercano gli eventi; KQL (Kibana Query Language) filtra i campi nell'interfaccia, non è la Query DSL (Domain Specific Language) di Elasticsearch. Discover offre anche la modalità ES|QL (Elasticsearch Query Language), che indica la sorgente nella query e non richiede una data view: non assumere che le due modalità abbiano identica sintassi.

**Discover** serve a esaminare singoli eventi e campi durante un'indagine. Una **dashboard** riunisce visualizzazioni, tabelle, metriche e filtri condivisibili per osservare tendenze: i pannelli mostrano dati compatibili con data view/query, permessi e intervallo temporale scelti. Una dashboard vuota può quindi indicare un filtro troppo stretto, un campo tempo errato o mancanza di dati; non prova automaticamente un guasto di raccolta.

### Stack Monitoring e alert

**Stack Monitoring** raccoglie metriche di salute e prestazioni di Elasticsearch, Logstash, Kibana e altri componenti configurati; i dati possono essere raccolti con Elastic Agent o Metricbeat e visualizzati in Kibana. Fleet mostra separatamente stato, policy, check-in e diagnostica degli Agent gestiti. Controllare anche eventi ricevuti/emessi dalle pipeline, code, errori, latenza di ingestione e spazio: uno stato «healthy» dell'Agent non certifica la completezza dei log dell'applicazione.

Gli **alert** segnalano condizioni misurabili, per esempio Agent offline, errori di pipeline o assenza prolungata di eventi attesi. Definire finestra, soglia e destinatari in base al volume normale per evitare falsi positivi; verificare che la raccolta dei dati di monitoraggio funzioni, altrimenti l'assenza del segnale può passare inosservata.

## Affidabilità e diagnosi

### Code, errori e backpressure

Quando l'output rallenta, la *backpressure* fa accumulare eventi e può propagarsi alla sorgente. Una **persistent queue** (PQ) Logstash salva su disco eventi in transito e attenua arresti o interruzioni temporanee dell'output; se si riempie, l'input rallenta o rifiuta nuovi eventi secondo il protocollo. Non replica il disco e non garantisce assenza di perdite per input senza acknowledgment. Dopo un riavvio può ritentare eventi già consegnati: progettare identificatori e deduplicazione quando i duplicati sono un problema.

Una **dead letter queue** (DLQ) raccoglie alcuni eventi non elaborabili, in particolare errori non ritentabili del singolo documento nell'output Elasticsearch e errori di valutazione delle condizioni. Non intercetta ogni guasto di rete o ogni errore di plugin; richiede una pipeline di analisi/replay e pulizia. PQ e DLQ sono disabilitate per impostazione predefinita e risolvono problemi diversi:

| Meccanismo | Protegge da | Non risolve |
| --- | --- | --- |
| PQ | Interruzioni e rallentamenti temporanei dopo che Logstash ha accettato l'evento. | Perdita prima dell'accettazione, guasto permanente del disco, duplicati. |
| DLQ | Alcuni eventi rifiutati come non ritentabili, da correggere e riprocessare. | Indisponibilità dell'intero output o garanzia generale di consegna. |

Configurare accessi minimi per chi invia e chi legge, cifrare il trasporto, rimuovere o mascherare dati sensibili prima dell'indicizzazione e definire una retention coerente con indagine e costi. Per i principi di gestione dei segreti vedere [Architettura e DevOps](../engineering/15-architecture-devops.md#container-e-deployment).

### Troubleshooting del flusso end-to-end

Per seguire un evento con `trace.id` noto, verificare nell'ordine:

1. **Sorgente:** il log è stato effettivamente emesso? Timestamp, formato e file/stream sono quelli previsti?
2. **Collector:** Agent/Beat è attivo, legge la sorgente e usa la policy/output corretti? In Fleet controllare stato e ultimi check-in, senza fermarsi al solo «healthy».
3. **Trasformazione:** Logstash riceve e invia eventi? Cercare tag di parsing, errori dei filtri, crescita della PQ e voci in DLQ; se usata, controllare anche l'ingest pipeline.
4. **Destinazione:** l'output ha ricevuto conferma per quel documento? Distinguere retry per indisponibilità da rifiuto per mapping o permessi; cercare l'evento nell'indice/data stream previsto.
5. **Kibana:** data view o sorgente ES|QL, permessi, `@timestamp` e intervallo di tempo includono l'evento? Rimuovere temporaneamente i filtri della dashboard e controllare in Discover.

Confrontare il numero di eventi emessi, raccolti e indicizzati su finestre uguali, oltre al ritardo tra timestamp dell'evento e ingestione. Così si distingue una perdita reale da backlog, parsing fallito o un evento presente ma nascosto dalla vista.
