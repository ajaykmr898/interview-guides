# Piano editoriale — Observability

Requisiti del capitolo di questa directory. Seguire le regole comuni in [AGENTS.md](../../AGENTS.md). Tutte le voci **Da coprire** sono obbligatorie; P0/P1/P2 determinano la profondità, non l'esclusione.

## Ambito e confini

- Trattare ELK come nome storico di Elasticsearch, Logstash e Kibana; distinguere i componenti dell'Elastic Stack attuale, inclusi Beats ed Elastic Agent. Verificare ruoli e configurazioni nella [documentazione ufficiale Elastic Stack](https://www.elastic.co/docs/products/elastic-stack).
- Concentrarsi sulla raccolta, trasformazione, visualizzazione e diagnosi della telemetria. Per documenti, mapping, Query DSL, shard e prestazioni della ricerca rinviare a [Elasticsearch](../search/27-elasticsearch.md); per i principi generali di observability a [Architettura e DevOps](../engineering/15-architecture-devops.md#observability).
- Evitare inventari di plugin, procedure di installazione, cataloghi di dashboard e duplicazioni delle API Elasticsearch. Distinguere le funzioni native del prodotto dai componenti facoltativi del flusso.

## `28-elastic-stack-observability.md` — Elastic Stack (ELK) e observability

**Da coprire (P0/P1/P2 obbligatori):**
- **P0 — Componenti e flusso:** ruoli di Elasticsearch, Logstash e Kibana; percorso dei log dalla sorgente all'indice e alla visualizzazione. Spiegare quando Logstash è necessario e quando l'invio diretto a Elasticsearch è sufficiente; non ripetere i fondamenti di ricerca.
- **P0 — Raccolta:** Beats (per esempio Filebeat e Metricbeat) vs Elastic Agent; Fleet-managed vs standalone, policy e integrazioni nel solo ruolo essenziale. Spiegare modalità di invio, usi e limiti, senza definire Beats come rimosso o Elastic Agent come obbligatorio.
- **P0 — Pipeline:** input, filter e output Logstash; parsing, arricchimento, normalizzazione di timestamp e campi, gestione dei record malformati. Distinguere pipeline Logstash da ingest pipeline Elasticsearch, indicando dove avviene la trasformazione e il trade-off operativo.
- **P1 — Esplorazione e dashboard:** data view, Discover, filtri temporali e ricerca in Kibana, visualizzazioni e dashboard; differenza fra esplorazione ad hoc e vista condivisa. Citare Kibana Query Language solo come linguaggio di filtro dell'interfaccia, senza duplicare Query DSL.
- **P1 — Monitoraggio:** Stack Monitoring per salute e prestazioni dei componenti, stato degli agenti e delle pipeline, volumi, latenza/errori e alert; chiarire che monitorare lo stack non garantisce da solo la completezza dei log applicativi.
- **P1 — Troubleshooting:** seguire un evento da sorgente a dashboard; controllare raccolta, filtri, output, errori di mapping, permessi, timestamp/data view e ritardi. Distinguere perdita, ritardo e assenza dovuta a filtri o intervallo temporale.
- **P2 — Resilienza e limiti:** backpressure, persistent queue e dead letter queue di Logstash con ambito e limiti; retry, duplicati e replay in breve. Richiamare accessi minimi, protezione dei dati sensibili e retention come scelte operative, senza ripetere sicurezza generica.

**Confronti/snippet per il completamento:** Beats vs Elastic Agent, Agent gestito da Fleet vs standalone, invio diretto vs Logstash, pipeline Logstash vs ingest pipeline Elasticsearch, Discover vs dashboard, persistent queue vs dead letter queue. Esempi brevi di pipeline Logstash e di controllo di un evento lungo il flusso; verificare la sintassi sulla versione documentata prima di scrivere snippet.
