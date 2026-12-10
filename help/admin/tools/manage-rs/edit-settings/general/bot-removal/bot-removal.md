---
title: Rimozione dei bot in Adobe Analytics
description: Come rimuovere i bot in Adobe Analytics
feature: Bot Removal
role: Admin
exl-id: 6d4b1925-4496-4017-85f8-82bda9e92ff3
TQID: 'https://experienceleague.adobe.com/oAChv7R7BAOTvI4mKpkHsYLyaxhXSxXDWq4R8ma1n-M'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: b0a1f9d5-5795-42a3-a6d0-bd0e2748fd06
    internal-label: Components
  - id: ef60b66e-5984-4336-ba72-6d978b1b6f87
    internal-label: Report suites
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 49d506c48f136a15587f0576edf7bd4032034722
workflow-type: tm+mt
source-wordcount: '1058'
ht-degree: 35%
---
# Rimozione dei bot in Adobe Analytics

Adobe Analytics fornisce diverse opzioni per rimuovere il traffico da bot dai rapporti:

## Usa regole bot

I metodi di filtro dei bot standard e personalizzati sono supportati in **[!UICONTROL Analytics]** > **[!UICONTROL Admin]** > **[!UICONTROL Report Suites]** > **[!UICONTROL Edit Settings]** > **[!UICONTROL General]** > **[!UICONTROL Bot Rules]**:

| Tipo di regola | Descrizione |
|--- |--- |
| Regole bot standard IAB | Se si seleziona **[!UICONTROL Enable IAB Bot Filtering Rules]**, per rimuovere il traffico da bot viene utilizzata la lista internazionale Spiders e Bots di [IAB](https://www.iab.com/) (International Advertising Bureau). La maggior parte dei clienti seleziona come minimo questa opzione. |
| Regole bot personalizzate | Puoi definire e aggiungere regole bot personalizzate in base agli agenti utente, agli indirizzi IP o agli intervalli IP. |

Per ulteriori dettagli, consulta [Comprendere e configurare le regole bot](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md).

## Utilizzare il punteggio bot di Edge Network {#edge-bot-score}

Se invii dati ad Adobe Analytics tramite Adobe Experience Platform Edge Network, puoi anche utilizzare il [rilevamento bot dello stream di dati](https://experienceleague.adobe.com/it/docs/experience-platform/datastreams/bot-detection). Il rilevamento di bot Datastream aggiunge un punteggio bot da `0` a `1` a ogni evento, dove `0` significa che l&#39;evento non è considerato traffico da bot. A seconda della configurazione dello stream di dati, il punteggio può includere valori decimali che riflettono quanto Edge Network sia sicuro che un evento provenga da un bot.

I dati di Analytics inviati tramite Edge Network passano attraverso entrambi i sistemi: il rilevamento bot per lo stream di dati aggiunge il punteggio bot, quindi Analytics applica le [regole bot](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md) della suite di rapporti. Le regole bot di Analytics non utilizzano il punteggio bot, pertanto il punteggio non rimuove dati dal reporting da solo. Poiché le regole bot di Analytics rimuovono già gli hit corrispondenti, il punteggio bot è più utile per il traffico che tali regole non rilevano, ad esempio per gli eventi contrassegnati dal rilevamento basato su segnale o dalle regole di rilevamento bot dello stream di dati. Per utilizzare il punteggio bot nei rapporti:

1. Creare una [regola di elaborazione](/help/admin/tools/manage-rs/edit-settings/general/processing-rules/pr-overview.md) che copia la variabile di dati di contesto `a.x.botdetection.score` in un eVar. Il punteggio arriva come questa variabile di dati di contesto perché `botDetection.score` non è uno dei [campi XDM mappati automaticamente da Analytics](/help/implement/aep-edge/xdm-var-mapping.md).
1. Nelle [impostazioni](/help/admin/tools/manage-rs/edit-settings/conversion-var-admin/conversion-var-admin.md) dell&#39;eVar, impostare **[!UICONTROL Expire After]** su **[!UICONTROL Hit]** in modo che ogni punteggio si applichi solo all&#39;evento da cui proviene.
1. [Crea un segmento](/help/components/segmentation/segmentation-workflow/seg-build.md) che esclude i valori di punteggio bot che consideri traffico da bot. Applica il segmento ai tuoi progetti Analysis Workspace oppure utilizzalo in una [suite di rapporti virtuale](/help/components/vrs/vrs-about.md) per rimuovere tale traffico da tutti i rapporti.

>[!TIP]
>
>I valori di eVar sono testo, pertanto i segmenti non possono confrontare numericamente i punteggi dei bot. Utilizzare gli operatori di testo, ad esempio **[!UICONTROL equals]** `1` o **[!UICONTROL starts with]** `0.9`.

Per creare un report anche sul nome del bot o della regola corrispondente, mappare `a.x.botdetection.name` a un secondo eVar.

## Utilizzare una combinazione di strumenti Adobe

Inoltre, dal momento che i bot si stanno evolvendo rapidamente, Adobe offre diverse altre potenti funzionalità che, se combinate correttamente e regolarmente, possono aiutare a dare impulso alla rimozione di questi nemici della qualità dei dati. Tali funzioni sono: servizio ID visitatore, segmentazione, Data Warehouse, attributi cliente e suite di rapporti virtuali. Ecco una panoramica su come utilizzare questi strumenti.

### Passaggio 1: passa l’ECID dei visitatori in un nuovo ID dichiarato {#step-1-pass-your-visitors-experience-cloud-id-into-a-new-declared-id}

Per iniziare, crea un nuovo ID dichiarato nel [servizio core Persone](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=it). Passa l&#39;ECID del visitatore in questo nuovo ID dichiarato, operazione che può essere eseguita in modo rapido e semplice con [tag in Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=it). Per l’ID dichiarato utilizzeremo il nome “ECID”.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-cust-attr-setup.png)

Ecco come questo ID può essere acquisito tramite l’elemento dati. Assicurati di compilare correttamente l’ID organizzazione IMS nell’elemento dati.

`return Visitor.getInstance("REPLACE_WITH_YOUR_ECORG_ID@AdobeOrg").getExperienceCloudVisitorID();`

Una volta configurato l&#39;elemento dati, segui [queste istruzioni](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=it) per passare gli ID dichiarati nello strumento ECID utilizzando i tag in Adobe Experience Platform.

### Passaggio 2: utilizza la segmentazione per identificare i bot

Ora che l’ECID del visitatore è passato in un ID dichiarato, puoi utilizzare la [segmentazione in Analysis Workspace](/help/analyze/analysis-workspace/components/segments/t-freeform-project-segment.md) per identificare i visitatori che si comportano come bot. I bot sono spesso definiti dal loro comportamento: visite a accesso singolo, agenti utente insoliti, informazioni sconosciute su dispositivi/browser, assenza di referrer, nuovi visitatori, pagine di destinazione insolite e così via. Utilizza la potenza dei drill-down e della segmentazione di Workspace per identificare i bot che hanno evitato il filtro IAB e le regole bot della suite di rapporti. Ad esempio, questa è la schermata di un segmento che puoi utilizzare:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg1.png)

### Passaggio 3: esporta tutti gli [!DNL ECIDs] dal segmento tramite Data Warehouse {#step-3-export-all-experience-cloud-ids-from-the-segment-via-data-warehouse}

Ora che hai identificato i bot che utilizzano i segmenti, il passaggio successivo è utilizzare Data Warehouse per estrarre tutti gli ECID associati a questo segmento. Questa schermata mostra come impostare la richiesta di [Data Warehouse](/help/export/data-warehouse/data-warehouse.md):

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-dwh-3.png)

Ricorda di utilizzare [!UICONTROL Experience Cloud Visitor ID] come dimensione e di applicare il segmento &quot;Bots&quot;.

### Passaggio 4: passa questo elenco ad Adobe come attributo del cliente

Quando arriva il rapporto Data Warehouse, hai un elenco di ECID che devono essere filtrati dai dati storici. Copia e incolla questi ECID in un file .csv vuoto con solo due colonne, ECID e flag bot.

* **ECID**: assicurati che questa intestazione di colonna corrisponda al nome assegnato al nuovo ID dichiarato sopra.
* **Flag bot**: aggiungi &quot;Flag bot&quot; come dimensione dello schema dell&#39;attributo del cliente.

Usa questo file .CSV come file di importazione dell&#39;attributo cliente, quindi abbona le suite di rapporti all&#39;attributo cliente come descritto in questo [post di blog](https://blog.adobe.com/en/publish/2016/10/20/link-digital-behavior-customers).

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-csv-4.png)

### Passaggio 5: creare un segmento che sfrutta il nuovo attributo cliente

Una volta elaborato e integrato il set di dati in Analysis Workspace, crea un altro segmento che sfrutta la nuova dimensione dell’attributo del cliente “Bot Flag” e un contenitore [!UICONTROL Exclude]:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg2.png)

### Passaggio 6: utilizza questo segmento come filtro della suite di rapporti virtuale

Infine, crea una [Suite di rapporti virtuale](/help/components/vrs/vrs-about.md) che utilizza questo segmento per filtrare i bot identificati:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-vrs.png)

Questa suite di rapporti virtuale appena segmentata darà luogo a un set di dati più pulito, con i bot identificati rimossi.

### Passaggio 7: ripeti regolarmente i passaggi 2, 3 e 4

Imposta almeno un promemoria mensile per identificare e filtrare i nuovi bot, probabilmente prima di un’analisi pianificata regolarmente.

>[!MORELIKETHIS]
>
>* [Blocco Bot Migliore (Parte 1): Nozioni Di Base](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-1-the-basics/ba-p/715839?profile.language=it)
>* [Migliore blocco dei bot (parte 2): identificazione dei bot e utilizzo di CIDR](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-2-identifying-bots-and-leveraging-cidr/ba-p/722132?profile.language=it)
>* [Blocco Bot Migliore (Parte 3): Hit Governor](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-3-the-hit-governor/ba-p/727051?profile.language=it)

