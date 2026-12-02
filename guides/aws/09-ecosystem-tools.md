# Ecosistema, strumenti e convenzioni AWS

L'ecosistema di Amazon Web Services (AWS) comprende interfacce per operare sui servizi e strumenti per descrivere e distribuire infrastruttura. La scelta dipende da ripetibilità, review, competenze del team e responsabilità sullo stato delle risorse; questa è una guida di revisione, non un catalogo di prodotti. **Fonti e disponibilità ricontrollate il 2026-12-02.**

## Indice

- [Accesso e automazione](#accesso-e-automazione)
- [Infrastructure as Code AWS](#infrastructure-as-code-aws)
- [Tooling e convenzioni](#tooling-e-convenzioni)

## Accesso e automazione

### AWS Management Console, CLI e SDK: casi d'uso

La [AWS Management Console](https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/what-is.html) è l'interfaccia web per ispezionare risorse, eventi e configurazioni ed eseguire interventi puntuali. È utile per diagnosi e apprendimento, ma una modifica manuale può produrre *drift* rispetto alla configurazione versionata; la stessa autorizzazione AWS si applica anche fuori dalla Console.

La [AWS Command Line Interface (CLI) v2](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html) invoca le Application Programming Interface (API) AWS da terminale. È adatta a interrogazioni e automazioni brevi: un comando restituisce dati o un errore, ma la riuscita della chiamata non prova da sola che un deployment asincrono sia stabile. Gli [AWS Software Development Kits (SDK)](https://docs.aws.amazon.com/sdkref/latest/guide/overview.html) integrano le API nel codice applicativo: espongono client, modelli di input/output, credenziali, retry e gestione degli errori propri di ogni linguaggio. Usarli per accesso a DynamoDB o S3 nel runtime, non come sostituto della definizione versionata dell'infrastruttura.

| Strumento ufficiale | Uso tipico | Limite da ricordare |
| --- | --- | --- |
| Console | Ispezione, operazioni eccezionali, eventi di stack. | Click manuali difficili da revisionare e ripetere. |
| CLI | Script, verifica puntuale dell'identità o dello stato. | Lo script deve gestire errori, paginazione e attesa della stabilizzazione dove pertinenti. |
| SDK | Chiamate AWS dall'applicazione con tipi e convenzioni del linguaggio. | Versioni e comportamento di client, eccezioni e retry vanno verificati per lo specifico SDK. |

### Profili, credenziali temporanee e ruoli

Un **profilo** è una configurazione nominata che può selezionare Region e sorgente delle credenziali, anche per un account specifico; non è un ruolo AWS. Per sviluppo locale, preferire [AWS IAM Identity Center](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html) e sessioni temporanee rispetto ad access key statiche. Questo esempio AWS CLI v2 è interattivo nella prima riga; l'ultima chiamata in sola lettura restituisce `UserId`, `Account` e `Arn`, utili per controllare l'identità effettiva prima di un deploy:

```bash
aws configure sso --profile dev
aws sso login --profile dev
aws sts get-caller-identity --profile dev
```

In un workload, assegnare un ruolo IAM al servizio (per esempio task role ECS o execution role Lambda) e lasciare che la *credential provider chain* dell'SDK ottenga credenziali temporanee; non incorporare chiavi nel codice o nell'image. In continuous integration/continuous delivery (CI/CD), usare federazione o un ruolo assunto con privilegi minimi e separare il ruolo di deploy da quello dell'applicazione. Controllare account e Region a ogni ambiente: un profilo non garantisce da solo isolamento, né sostituisce la review della policy. Per policy, trust e identità vedi [IAM AWS](02-iam-security.md#identità-e-autorizzazione) e [riferimento credenziali SDK](https://docs.aws.amazon.com/sdkref/latest/guide/access.html).

## Infrastructure as Code AWS

Infrastructure as Code (IaC) è la definizione versionata delle risorse, sottoposta a verifica e applicata in modo ripetibile. Qui interessa il funzionamento degli strumenti AWS; per state, drift e workflow generico vedi [Terraform](../../topics/devops/34-terraform.md).

### CloudFormation: template, stack e change set

[AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) legge un template dichiarativo YAML o JSON e gestisce le risorse come **stack**. Parametri e output espongono input e risultati; gli eventi dello stack mostrano avanzamento o errore. Un template minimo illustra una risorsa gestita, non una configurazione S3 completa:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  TodoAssets:
    Type: AWS::S3::Bucket
```

Un **change set** confronta template e parametri proposti con lo stack prima dell'esecuzione; mostra aggiunte, modifiche, eliminazioni e possibili sostituzioni. Crearlo non applica i cambiamenti: occorre revisionarlo ed eseguirlo. Non garantisce che l'aggiornamento riesca; controllare eventi, dipendenze, policy e quota. CloudFormation può tentare il rollback di un update fallito, ma il rollback dello stack non è un backup dei dati né annulla effetti esterni. [Change set](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html), [eventi e rollback](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/view-stack-events.html).

### CDK: definizione in codice e sintesi CloudFormation

L'[AWS Cloud Development Kit (CDK) v2](https://docs.aws.amazon.com/cdk/v2/guide/home.html) consente di definire **construct** e stack in un linguaggio di programmazione. `cdk synth` esegue l'app CDK e produce template CloudFormation e asset; `cdk diff` confronta il risultato con uno stack distribuito; `cdk deploy` sintetizza e distribuisce tramite CloudFormation. L'ambiente di destinazione può richiedere `cdk bootstrap` per predisporre risorse e ruoli usati dagli asset: trattarlo come un'operazione con permessi e review propri. [Deploy CDK](https://docs.aws.amazon.com/cdk/v2/guide/deploy.html), [diff CDK](https://docs.aws.amazon.com/cdk/v2/guide/ref-cli-cmd-diff.html).

Il codice CDK offre astrazioni e riuso, ma può nascondere le risorse generate: revisionare **anche** il template sintetizzato e le modifiche a privilegi o sostituzioni. Il deployment resta governato da CloudFormation; CDK non è un orchestratore separato con uno state indipendente.

### CloudFormation/CDK vs Terraform

| Scelta | Modello e review | Quando conviene / costo operativo |
| --- | --- | --- |
| CloudFormation | Template AWS, stack, change set ed eventi. | Risorse AWS descritte direttamente; meno codice applicativo, ma template complessi possono diventare verbosi. |
| CDK | Codice → template CloudFormation; `synth` e `diff` prima del deploy. | Riuso e linguaggi familiari; serve controllare output sintetizzato, dipendenze e bootstrap. |
| [Terraform](../../topics/devops/34-terraform.md#workflow-e-state) | Provider AWS e di altri sistemi, `plan`/`apply` e state Terraform da custodire. | Utile per più provider e moduli condivisi; richiede gestione del backend, locking e versioni del provider. |

CloudFormation conserva la gestione delle risorse nello stack AWS; Terraform usa uno **state** esplicito, il cui backend, accesso e locking sono responsabilità del team. Entrambi possono gestire risorse AWS simili, ma **uno stesso oggetto dovrebbe avere un solo proprietario IaC**: due stack/state concorrenti producono drift o aggiornamenti distruttivi. Scegliere in base a servizi da gestire, competenze del team, governance dello state e qualità della review; un `plan` o change set è una previsione, non una garanzia sull'esito runtime. Per l'esempio Terraform applicato alla TodoList vedi [deployment AWS](08-todolist-end-to-end.md#delivery-operazioni-e-alternative). [State Terraform](https://developer.hashicorp.com/terraform/language/state).

## Tooling e convenzioni

### AWS SAM, Toolkit e test locale

L'[AWS Serverless Application Model (SAM)](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) semplifica nel template le risorse serverless; il *transform* produce risorse CloudFormation. La SAM CLI offre `sam validate` (`--lint` usa anche `cfn-lint`), `sam build`, `sam local invoke`/`start-api` e `sam deploy`. È pratica per Lambda e API Gateway, meno per l'API ECS/Fargate della [TodoList](08-todolist-end-to-end.md#scenario-a-angular-e-nodejsexpress). Il test locale simula il percorso supportato, ma non certifica IAM, integrazioni, latenza o quote reali in AWS. [Comandi SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-corecommands.html), [lint SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html), [test locale](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-local-testing.html).

L'[AWS Toolkit for Visual Studio Code](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/welcome.html) è un'estensione ufficiale per esplorare risorse e sviluppare o fare debug di applicazioni AWS dall'IDE (Integrated Development Environment). L'accesso remoto usa comunque un'identità autorizzata; l'IDE non sostituisce pipeline, test o policy. Per CDK, i test di assertion sul template sintetizzato verificano proprietà rilevanti; `aws cloudformation validate-template` o `sam validate` rilevano problemi di template ma non dimostrano che una release funzionerà. Aggiungere integrazione e smoke test nell'account di destinazione quando il rischio lo richiede. [Test CDK](https://docs.aws.amazon.com/cdk/v2/guide/testing.html), [validate-template](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/validate-template.html).

### Diff, review, rollback e ambienti

Per un cambio infrastrutturale: versionare template/codice e dipendenze; validare sintassi e policy; generare `cdk synth`/`cdk diff`, change set CloudFormation o `terraform plan`; revisionare sostituzioni, eliminazioni, permessi, costi e impatto sui dati; applicare con un ruolo di deploy limitato; osservare eventi, allarmi e test applicativi. I comandi di preview **non** eseguono il deploy, mentre `cdk deploy`, l'esecuzione del change set e `terraform apply` lo modificano. I dettagli dei comandi Terraform sono nel [capitolo dedicato](../../topics/devops/34-terraform.md#init-fmt-validate-plan-apply-e-destroy).

Separare dev, staging e produzione con account/ruoli, Region, parametri, stack e pipeline espliciti; verificare il target prima di applicare. Per rollback conservare artefatti/versioni precedenti, provare le procedure e pianificare migrazioni dati compatibili: tornare al template precedente non ripristina dati cancellati. Un intervento manuale urgente va ricondotto alla sorgente IaC per evitare drift. Per un flusso applicativo concreto vedi [delivery TodoList](08-todolist-end-to-end.md#cicd-digest-immutabili-verifiche-e-invalidazioni-cloudfront).

### Opzioni ufficiali vs community: manutenzione e limiti

Console, CLI, SDK, CloudFormation, CDK, SAM e Toolkit sono opzioni **AWS ufficiali**, ma hanno release, supporto e prerequisiti diversi. Per tool community verificare documentazione del maintainer, attività recente, compatibilità con versioni SDK/API, licenza, modello di sicurezza e limiti del piano scelto prima di adottarli; non equiparare compatibilità dichiarata a parità completa con AWS.

Un esempio è [LocalStack](https://docs.localstack.cloud/aws/getting-started/), emulatore **di terze parti** per sviluppo e test locali. Può velocizzare verifiche su servizi supportati, ma comportamento, feature e licensing variano: controllare la [copertura dei servizi](https://docs.localstack.cloud/aws/services/) e confermare in un account AWS reale policy IAM, networking, failure mode e deployment. SAM local resta l'opzione AWS mirata ai workload serverless; nessun emulatore sostituisce il test finale sul servizio gestito.
