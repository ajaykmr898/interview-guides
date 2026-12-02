# IAM e sicurezza AWS

Amazon Web Services (AWS) Identity and Access Management (IAM) controlla **chi può chiamare quali API (Application Programming Interface) AWS su quali risorse e in quali condizioni**. La sicurezza del workload combina identità, policy, protezione dei dati e rilevazione; il [modello di responsabilità condivisa](01-architecture-well-architected.md#modello-aws-e-confini) cambia in base al servizio.

## Indice

- [Identità e autorizzazione](#identità-e-autorizzazione)
- [Protezione di dati e applicazioni](#protezione-di-dati-e-applicazioni)
- [Audit e governance](#audit-e-governance)

## Identità e autorizzazione

### Root user, IAM Identity Center e federazione

Il **root user** è l'identità associata all'account AWS e dispone di accesso privilegiato, necessario solo per alcune operazioni dell'account. Proteggerne le credenziali con *multi-factor authentication* (MFA), evitare access key del root e non usarlo per l'amministrazione quotidiana. Per più account, AWS offre anche gestione centralizzata dell'accesso root: la scelta non elimina il bisogno di procedure di emergenza e controllo degli accessi.

**IAM Identity Center** gestisce l'accesso della forza lavoro agli account e alle applicazioni tramite utenti nella propria directory o un *identity provider* (IdP) esterno. Con la **federazione**, l'utente si autentica presso l'IdP e ottiene accesso AWS tramite una sessione di ruolo temporanea; un *permission set* di Identity Center determina i permessi negli account assegnati. Preferire questo modello per le persone a utenti IAM con access key persistenti. La [guida AWS alle identità](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_identity-management.html) distingue utenti, ruoli e credenziali; la [guida al root](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html) documenta le protezioni raccomandate.

### Utenti, gruppi, ruoli e credenziali temporanee

| Identità | Uso e comportamento | Limite principale |
| --- | --- | --- |
| **IAM user** | Identità nell'account; può avere password o access key di lunga durata. | Gestione, rotazione e possibile esposizione delle credenziali persistenti. |
| **IAM group** | Raccoglie utenti IAM per assegnare policy comuni. | Non è un principal che un workload possa assumere. |
| **IAM role** | Identità assumibile da un servizio, workload o principal autorizzato; fornisce credenziali temporanee. | La *trust policy* decide chi può assumerlo; le permissions policy decidono cosa può fare. |

AWS Security Token Service (**STS**) emette sessioni temporanee per ruoli e accessi federati. Un task Amazon Elastic Container Service (ECS), per esempio, assume un **task role** per leggere una tabella; il ruolo di esecuzione usato per avviare il task ha uno scopo distinto. Non inserire access key nell'image o nel repository: concedere solo le azioni necessarie alla risorsa giusta e verificare come l'applicazione aggiorna le credenziali temporanee. L'autorizzazione IAM governa le chiamate ai servizi AWS (*control plane* e data plane dei servizi); l'API Todo deve **anche** autenticare il chiamante e autorizzare l'accesso ai suoi Todo. Vedi [autorizzazione per oggetto](../../topics/security/40-application-api-security.md#rischi-specifici-delle-api-e-autorizzazione-sugli-oggetti).

### Policy identity-based e resource-based, explicit deny e least privilege

Una policy **identity-based** è collegata a utente, gruppo o ruolo e specifica azioni, risorse e condizioni. Una policy **resource-based** è collegata a una risorsa, per esempio un bucket Amazon Simple Storage Service (S3), e indica anche i principal autorizzati. Nello stesso account un `Allow` applicabile in una delle due può bastare, ma esistono regole specifiche per tipo di principal e servizio; per l'accesso cross-account in genere servono autorizzazioni da entrambi i lati. La [logica ufficiale IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) è il riferimento per i casi particolari.

Per impostazione predefinita l'accesso è negato implicitamente; un **`Deny` esplicito** applicabile prevale su ogni `Allow`. *Permissions boundary*, session policy e service control policy (SCP) possono limitare ulteriormente i permessi effettivi: non sono permessi aggiuntivi. Anche la trust policy di un ruolo e la key policy di AWS Key Management Service (KMS) richiedono controlli propri. Per il **least privilege**, limitare azione e risorsa, aggiungere condizioni verificabili quando utili e rivedere i permessi dopo l'uso reale.

Esempio illustrativo di policy identity-based per una lettura puntuale sulla tabella Todo; l'account ID è fittizio:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "dynamodb:GetItem",
    "Resource": "arn:aws:dynamodb:eu-west-1:123456789012:table/Todos"
  }]
}
```

La policy non concede `Query`, scrittura o accesso ad altre tabelle. Per una lista che usa `Query` serve un permesso distinto; per accesso a oggetti di utenti diversi serve inoltre autorizzazione applicativa, perché IAM non deduce il proprietario di un Todo.

## Protezione di dati e applicazioni

### KMS, cifratura e key policy

**AWS KMS (Key Management Service)** gestisce chiavi usate da molti servizi AWS per operazioni crittografiche e cifratura integrata. La cifratura a riposo protegge i dati archiviati, ma non autorizza automaticamente chi può leggerli tramite il servizio, né sostituisce TLS in transito. Distinguere chiavi gestite da AWS e chiavi gestite dal cliente: queste ultime consentono maggior controllo su policy e ciclo di vita, con più responsabilità operativa e costi da valutare.

La **key policy** è la policy primaria della chiave KMS. Una policy IAM che consente `kms:Decrypt` non basta se la key policy non permette al principal l'operazione o non abilita la delega tramite IAM; anche i *grant* e i deny applicabili possono influire. Limitare uso e amministrazione della chiave a ruoli diversi, verificare gli accessi dei servizi integrati e pianificare rotazione o revoca senza interrompere i consumer. [Key policy AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html).

### Secrets Manager vs Systems Manager Parameter Store

| Scelta | Quando usarla | Limite da verificare |
| --- | --- | --- |
| **AWS Secrets Manager** | Credenziali e token che richiedono controllo accessi, versioni e rotazione automatica configurabile. | La rotazione non è universale né automatica all'atto del salvataggio; va configurata, supportata dal sistema di destinazione e provata. |
| **AWS Systems Manager Parameter Store** | Configurazione gerarchica e valori `SecureString` cifrati tramite KMS, anche segreti semplici gestiti manualmente. | Non offre rotazione automatica dei segreti archiviati direttamente; capacità e costi dipendono dal tier e dall'uso. |

In entrambi i casi limitare chi può leggere il valore, evitare segreti in log e image, e definire come i processi recuperano una versione aggiornata dopo una rotazione. Scegliere Secrets Manager se la rotazione gestita è un requisito; Parameter Store può anche **riferire** un segreto conservato in Secrets Manager, ma questo non aggiunge rotazione ai suoi `SecureString` ordinari. [Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html); [integrazione con Parameter Store](https://docs.aws.amazon.com/secretsmanager/latest/userguide/integrating_parameterstore.html).

### AWS WAF e Shield: protezione edge e limiti

**AWS WAF (Web Application Firewall)** valuta richieste HTTP(S) dirette a risorse supportate, come CloudFront e Application Load Balancer (ALB), con regole gestite o personalizzate: per esempio rate limit e filtri su pattern. Riduce traffico indesiderato, ma richiede tuning per evitare falsi positivi e non corregge [vulnerabilità applicative](../../topics/security/40-application-api-security.md) o autorizzazione errata nel codice. [Risorse e comportamento WAF](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html).

**AWS Shield** protegge dalle minacce *distributed denial of service* (DDoS). Shield Standard offre protezione automatica di base; Shield Advanced aggiunge capacità e protezioni su risorse configurate tramite sottoscrizione. Non trattare WAF e Shield come equivalenti: WAF applica regole alle richieste web, Shield si concentra sulla resilienza DDoS, anche a livello rete e trasporto. Nessuno dei due garantisce che una API sia sicura o sempre disponibile. [Confronto ufficiale Shield](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-overview.html).

## Audit e governance

### CloudTrail, Config, GuardDuty e Security Hub

| Servizio | Domanda a cui risponde | Confine |
| --- | --- | --- |
| **AWS CloudTrail** | Chi ha chiamato un'API AWS e quando? | La *Event history* mostra i management event recenti; per conservazione continuativa e data event servono trail o event data store configurati. Non è un access log HTTP della TodoList. |
| **AWS Config** | Qual era la configurazione delle risorse registrate e quali regole risultano conformi? | Occorre abilitare registrazione e regole pertinenti; rileva stato e cambiamenti, non impedisce da solo una modifica errata. |
| **Amazon GuardDuty** | Quale attività sospetta è stata rilevata nei segnali AWS analizzati? | I finding richiedono triage; la copertura dipende dalle protezioni abilitate e non sostituisce la risposta agli incidenti. |
| **AWS Security Hub CSPM** (*Cloud Security Posture Management*) | Quali finding e controlli di sicurezza aggregati richiedono priorità? | Aggrega e valuta; non corregge automaticamente ogni finding né equivale a prova di conformità completa. |

Per un `AccessDenied` a DynamoDB, controllare principal, azione, risorsa, policy e gli eventi CloudTrail pertinenti; per un bucket esposto, usare Config per la configurazione e GuardDuty/Security Hub per eventuali finding. Collegare i segnali a un responsabile e a una risposta, senza confondere audit delle API AWS con [log e metriche applicative](07-observability-reliability-cost.md). Fonti: [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/how-cloudtrail-works.html), [Config](https://docs.aws.amazon.com/config/latest/developerguide/config-concepts.html), [GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html), [Security Hub CSPM](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html).

### AWS Organizations, service control policies e accesso cross-account

**AWS Organizations** riunisce account e unità organizzative per applicare guardrail e separare ambienti. Una **SCP** limita i permessi massimi dei principal negli account membri, incluso il root di quegli account, ma **non concede** permessi; non si applica al management account né ai *service-linked role*. Un deny troppo ampio può fermare il deployment o la risposta agli incidenti: provarlo in un account dedicato prima di estenderlo. [Regole SCP](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html).

Per **accesso cross-account**, preferire un ruolo nell'account di destinazione con trust policy limitata al principal sorgente; il chiamante deve avere permesso di assumere il ruolo e la sessione deve avere i permessi necessari sulla risorsa. Una resource policy può essere alternativa per servizi che la supportano, con regole di valutazione proprie. **IAM Access Analyzer** aiuta a individuare accessi esterni o inutilizzati e a validare policy, ma i finding vanno esaminati nel contesto d'uso. Per separazione degli ambienti e responsabilità vedere [architettura AWS](01-architecture-well-architected.md#backup-disaster-recovery-multi-account-e-multi-region). [Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html).
