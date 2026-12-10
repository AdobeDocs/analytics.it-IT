---
description: Le regole bot consentono di rimuovere dalla suite di rapporti il traffico generato da spider e bot noti. La rimozione del traffico da bot può fornire una misurazione più precisa dell’attività degli utenti sul sito web.
title: Comprendere e configurare le regole bot
feature: Bot Removal
role: Admin
exl-id: 1c0009f6-2746-4ef1-8dcb-e2693617e91e
TQID: 'https://experienceleague.adobe.com/ppKgywVKg1ikX433Qoz2yYYBFuwjrQfow0kSE-tfQwA'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: ff9b434a-2221-4df7-81d1-5bcbf5f80bce
    internal-label: Admin Tools
subfeature_v2:
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3212b6e570278c2c9143306303cf9e949bc2fd52
workflow-type: tm+mt
source-wordcount: '1686'
ht-degree: 64%
---
# Comprendere e configurare le regole bot

Le regole bot consentono di rimuovere il traffico dalla suite di rapporti generato da spider e bot noti. La rimozione del traffico da bot può fornire una misurazione più precisa dell’attività degli utenti sul sito web.

Una volta definite le regole bot, tutto il traffico in entrata viene confrontato con le regole definite. Il traffico che corrisponde a una qualsiasi di queste regole non viene inserito nella suite di rapporti e non è incluso nelle metriche di traffico.

La rimozione del traffico da bot riduce in genere il volume di traffico e le metriche di conversione. Molti clienti ritengono che la rimozione del traffico da bot determini tassi di conversione più elevati e aumenti in altre metriche di usabilità.

I dati sul traffico generato dai bot vengono memorizzati in un archivio separato e visualizzati nei rapporti Bots e Bot Pages.

>[!NOTE]
>
>Adobe Experience Platform Edge Network fornisce un [servizio di rilevamento bot](https://experienceleague.adobe.com/it/docs/experience-platform/datastreams/bot-detection) separato che aggiunge un punteggio bot ai dati inviati tramite Edge Network. I dati di Analytics inviati tramite Edge Network passano attraverso entrambi i sistemi, ma le regole bot di Analytics non utilizzano il punteggio bot. Entrambi i sistemi possono utilizzare l’elenco di bot IAB, ma i loro risultati possono differire perché il rilevamento bot per lo stream di dati supporta anche le proprie regole e il rilevamento basato su segnali. Per utilizzare il punteggio bot nei rapporti di Analytics, vedi [Utilizzare il punteggio bot di Edge Network](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-removal.md#edge-bot-score).

## Aggiornare o caricare le regole bot

>[!IMPORTANT]
>
>Prima di rimuovere il traffico da bot, comunica con le parti interessate per assicurarti di poter apportare le modifiche necessarie agli indicatori di prestazioni chiave risultanti da questo cambiamento. Se possibile, consigliamo prima di tutto di rimuovere il traffico da bot da una piccola suite di rapporti in modo da stimarne il potenziale impatto.


>[!BEGINSHADEBOX]

Consulta ![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [Configurare le regole bot](https://experienceleague.adobe.com/en/docs/analytics-learn/tutorials/administration/manage-report-suites/configure-bot-rules-in-analytics){target="_blank"} per un video dimostrativo.

>[!ENDSHADEBOX]


Per aggiornare o caricare le regole bot:

1. Passa a **[!UICONTROL Analytics]** > **[!UICONTROL Admin]** > **[!UICONTROL Report Suites]**.

1. Select la suite di rapporti in cui desideri aggiornare le regole bot, quindi seleziona **[!UICONTROL Edit Settings]** > **[!UICONTROL General]** > **[!UICONTROL Bot Rules]**.

1. Utilizza una delle seguenti opzioni per aggiornare o caricare le regole bot per la suite di rapporti:

   * Select [!UICONTROL **Abilita le regole di filtro bot IAB**] per rimuovere i bot dall&#39;elenco internazionale Spiders e Bots di IAB (International Advertising Bureau) per rimuovere il traffico da bot.

     È consigliabile selezionare almeno questa opzione.

     Per ulteriori informazioni, consulta la sezione seguente, [Regole IAB standard](#standard-iab-bot-rules).

   * Select [!UICONTROL **Aggiungi regola**] per definire e aggiungere regole bot personalizzate basate su agenti utente, indirizzi IP o intervalli IP.

     Per ulteriori informazioni, consulta la sezione seguente, [Regole bot personalizzate](#custom-bot-rules).

   * Accanto all&#39;area [!UICONTROL **File Select CSV Bot da importare**], selezionare [!UICONTROL **Scegli file**], quindi selezionare il file CSV che definisce le regole bot.

     Per ulteriori informazioni, consulta la sezione seguente, [Caricare regole bot](#upload-bot-rules).

1. Seleziona [!UICONTROL **Salva**].

## Regole bot standard IAB

Le regole IAB standard possono essere attivate selezionando la casella di controllo [!UICONTROL Enable IAB Bot Filtering Rules]. Questa selezione rimuoverà i bot inseriti nell’elenco internazionale Spiders e Bots di IAB (International Advertising Bureau) per eliminare il traffico generato da bot. Adobe aggiorna questo elenco da IAB su base mensile.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-iab-checkbox.png)

Adobe non è in grado di fornire ai clienti l’elenco dettagliato dei bot IAB; tuttavia puoi utilizzare il rapporto Bots per ottenere un elenco dei bot che hanno effettuato l’accesso al tuo sito. Per segnalare un bot da inserire nell’elenco IAB, visita [IAB](https://www.iab.com).

Per informazioni su come abilitare le regole bot IAB standard in una suite di rapporti, vedi [Aggiornare o caricare le regole bot](#update-or-upload-bot-rules).

## Regole bot personalizzate

>[!NOTE]
>
>L’interfaccia utente consente di definire manualmente 500 regole. Al raggiungimento di tale limite, le regole devono essere gestite in gruppo usando le opzioni Importa file ed Esporta regole bot.

Le regole bot personalizzate consentono di filtrare il traffico in base alle condizioni definite. Per iniziare il processo di abilitazione delle regole bot personalizzate in una suite di rapporti, vedi [Aggiornare o caricare le regole bot](#update-or-upload-bot-rules).

Le regole bot personalizzate vengono definite utilizzando i seguenti tipi di condizioni:

* Agente utente
* Indirizzo IP
* Intervallo IP

È possibile definire più condizioni per una singola regola. Più condizioni vengono applicate utilizzando “or”. Ad esempio, se fornisci un valore per Agente utente e Indirizzo IP, il traffico viene considerato traffico da bot se viene soddisfatta una delle due condizioni.

### Agente utente

Una condizione Agente utente controlla il valore dell’agente utente per verificaree se **[!UICONTROL starts with]** o **[!UICONTROL contains]** la stringa specificata. Se se è selezionato **[!UICONTROL contains]**, la sottostringa viene rilevata se si trova in un punto qualsiasi dell’agente utente.

Eventuali valori possono essere inclusi nell’elenco **[!UICONTROL does not contain]** per rilevare gli agenti utenti che non contengono tali valori. È possibile specificare più valori includendo un valore per riga. Se l’agente utente soddisfa i criteri specificati nella stringa di corrispondenza, ma contiene anche una stringa dell’elenco “does not contain”, non viene considerata una corrispondenza.

Il campo **[!UICONTROL contains]** è limitato a 100 caratteri. L’elenco “does not contain” è limitato a 255 caratteri meno un carattere separatore per ogni nuova riga. Il numero di caratteri separatori è uguale al numero di stringhe - 1. Se si specificano 4 *stringhe does not contain*, sono necessari 3 caratteri separatori. Tutte le corrispondenze delle stringhe non fanno distinzione tra maiuscole e minuscole.

### Indirizzo IP (comprese le corrispondenze con caratteri jolly)

Trova uno o più indirizzi IP nello stesso blocco utilizzando caratteri jolly (&#42;). Specifica i valori numerici dell’indirizzo IP da trovare. Sostituire &#42; per i valori che si desidera associare utilizzando un carattere jolly. Il seguente elenco contiene esempi di stringa di corrispondenza dell’indirizzo IP:

```
10.10.10.1
10.10.10.*
```

### Intervallo indirizzi IP

Specifica gli intervalli iniziale e finale degli indirizzi IP da rilevare. Sostituire &#42; per i valori che si desidera associare utilizzando un carattere jolly.

### Definire una regola bot personalizzata

1. Passa a **[!UICONTROL Analytics]** > **[!UICONTROL Admin]**, seleziona una o più suite di rapporti e fai clic su **[!UICONTROL General]** > **[!UICONTROL Bot Rules]**.
1. Fai clic su **[!UICONTROL Add Rule]** e definisci una o più condizioni di corrispondenza.
1. Fai clic su **[!UICONTROL Save]**. La modifica dovrebbe avere effetto entro 30 minuti.

## Caricare regole bot

Per importare in blocco le regole bot, puoi caricare un file CSV che le definisce.

1. Per iniziare il processo di caricamento delle regole bot in una suite di rapporti, vedi [Aggiornare o caricare le regole bot](#update-or-upload-bot-rules).

1. Crea un file CSV con le seguenti colonne, nella riga 1 del foglio di calcolo e nell’ordine indicato:

   | Colonna 1, riga 1 | Colonna 2, riga 1 | Colonna 3, riga 1 | Colonna 4, riga 1 | Colonna 5, riga 1 | Colonna 6, riga 1 |
   |--- |--- |---|---|---|---|
   | Nome bot | Inizio IP | Fine IP | Regola<br>(contiene o inizia con)</br> | Agente utente - Includi | Esclusione agente utente<br>(limite di 255 caratteri)</br> |

   Puoi definire tre tipi di regole bot:

   * L’agente utente contiene o inizia con
   * Corrispondenza indirizzo IP singolo o con caratteri jolly
   * Corrispondenza intervallo IP

   Ogni riga del file di importazione può contenere solo una delle seguenti definizioni di bot:

   >[!NOTE]
   >
   >   Per rilvare un bot utilizzando una combinazione di regole unite con un operatore OR (ad esempio, agente utente o indirizzo IP), specifica nel campo del nome del bot un nome identico per tutte le regole che desideri combinare. Le corrispondenze AND non sono supportate.


   * **L’agente utente contiene o inizia con**: specifica una singola stringa dell’agente utente da rilevare nella colonna degli agenti da includere. Per specificare il tipo di corrispondenza da eseguire, inserisci *contains* o *starts with* nel campo Regola di corrispondenza agente. Un valore facoltativo può essere incluso nella colonna Esclusione agente che definisce una o più stringhe delimitate da barre verticali (`|`) che l’agente non contiene. La corrispondenza delle stringhe non fa distinzione tra maiuscole e minuscole. Le colonne Inizio IP e Fine IP devono essere vuote.

   * **Corrispondenza indirizzo IP singolo o con caratteri jolly**: per far corrispondere un singolo indirizzo IP ( `10.10.10.1`) o indirizzo IP con caratteri jolly (`10.10.*.*`), inserisci lo stesso valore nelle colonne Inizio IP e Fine IP. Regola di corrispondenza, Inclusione agente ed Esclusione agente devono essere vuoti.

   * **Corrispondenza intervallo IP**: definisci un intervallo di indirizzi IP utilizzando le colonne Inizio IP e Fine IP. I caratteri jolly possono essere utilizzati per rilevare intervalli IP, ad esempio `10.10.10.*` a `10.10.20.*`. Regola di corrispondenza, Inclusione agente ed Esclusione agente devono essere vuoti.

1. Nella pagina Regole bot di Report Suite Manager, accanto al file Bot CSV di [!UICONTROL **Select da importare**], seleziona [!UICONTROL **Scegli file**], quindi seleziona il file CSV che definisce le regole bot da importare.

1. (Facoltativo) Select la casella di controllo **[!UICONTROL Overwrite existing rules]** per eliminare tutte le regole esistenti e sostituirle con le regole definite nel file di caricamento.

1. [!UICONTROL **Importa file**] di Select.

1. Nell&#39;area [!UICONTROL **Set di regole**], controlla le regole importate.

1. Seleziona [!UICONTROL **Salva**].

## Esporta regole bot

Per esportare tutte le regole definite nell’interfaccia utente in formato CSV:

1. Passa a **[!UICONTROL Analytics]** > **[!UICONTROL Admin]** > **[!UICONTROL Report Suites]**.

1. Select la suite di rapporti che contiene le regole bot da esportare, quindi seleziona **[!UICONTROL Edit Settings]** > **[!UICONTROL General]** > **[!UICONTROL Bot Rules]**.

1. Select **[!UICONTROL Export Bot Rules]**, quindi salvare il file CSV nel file system.

## Impatto delle regole bot sulla raccolta dei dati {#section_F01A3130E7A04A9993371CF26F6586F2}

Le regole bot vengono applicate a tutti i dati di analisi. I dati rimossi dalle regole bot sono visibili solo nei rapporti su bot e pagine bot.

Le regole VISTA vengono applicate dopo le regole bot. Vedi [Ordine di elaborazione](/help/technotes/processing-order.md) nella guida utente delle note tecniche.

**Elaborazione di visite con numero elevato di hit:** se in una visita si verificano più di 100 hit, il reporting determina se la durata della visita in secondi è inferiore o uguale al numero di hit nella visita. In questa situazione, a causa dei costi di elaborazione di visite lunghe e intense, il reporting inizia da capo con una nuova visita. Le visite con molti hit sono solitamente causate da attacchi di bot e non sono considerate come normale attività di navigazione dei visitatori.

>[!NOTE]
>
>Gli hit contrassegnati come *`bots`* sono fatturati come [chiamate al server.](/help/admin/tools/server-call-usage/overage-overview.md)

## Impatto dell’offuscamento dell’IP sul filtro dei bot {#section_92E60B95BE8940D983F28C79E0CD6B12}

L’elenco dei bot IAB si basa esclusivamente sull’agente utente, pertanto i filtri basati su tale elenco non sono influenzati dalle impostazioni di offuscamento dell’IP. Per il filtro bot non IAB (regole personalizzate), l’IP può far parte dei criteri di filtro. Se si filtrano i bot utilizzando l’IP, il filtro bot viene applicato dopo che l’ultimo ottetto è stato rimosso se tale impostazione è abilitata, ma prima delle altre opzioni di offuscamento dell’IP, ad esempio se si elimina l’intero IP o lo si sostituisce con un ID univoco.

Se l’offuscamento dell’IP è abilitato, l’esclusione di tale IP si verifica prima che l’indirizzo IP sia offuscato, pertanto i clienti non devono apportare alcuna modifica quando abilitano l’offuscamento dell’IP.

Se l’ultimo ottetto viene rimosso, questa operazione viene eseguita prima del filtro dell’IP. Di conseguenza, l’ultimo ottetto viene sostituito da 0 e le regole di esclusione IP devono essere aggiornate in modo che corrispondano agli indirizzi IP con uno zero alla fine. La corrispondenza &#42; deve corrispondere a 0.
