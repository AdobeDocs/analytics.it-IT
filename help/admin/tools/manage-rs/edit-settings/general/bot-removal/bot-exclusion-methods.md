---
title: Confronto dei diversi metodi di esclusione dei bot
description: Consente di confrontare diversi metodi per escludere i bot.
exl-id: c54ba98a-b396-479e-bfe8-dc6211b26f61
role: Admin
feature: Bot Removal
TQID: 'https://experienceleague.adobe.com/lbb7D0NNvtqw-65JRgT-K7I1k0lBw2ekfcoOTAmbQi0'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: ff9b434a-2221-4df7-81d1-5bcbf5f80bce
    internal-label: Admin Tools
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3212b6e570278c2c9143306303cf9e949bc2fd52
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 39%
---
# Confronto dei diversi metodi di esclusione dei bot

La tabella seguente mostra i diversi metodi di esclusione dei bot e il modo in cui si confrontano tra loro.

| Metodo | Regole bot | Escludi per indirizzo IP | Attributi cliente | Segmentazione | Punteggio di terze parti + Segmentazione | Punteggio bot Edge Network + Segmentazione | Elimina le chiamate server per i bot in fase di esecuzione | Regola VISTA del database personalizzato |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Descrizione del metodo di esclusione dei dati** | Escludi in base all’agente utente, all’indirizzo IP o all’intervallo di indirizzi IP | Indirizzo IP | Un flag negli attributi del cliente che identifica ECID come bot | Criteri in un segmento di Analytics che identifica i bot noti in base al comportamento dei bot | Una terza parte, come [Perimeter X](https://www.perimeterx.com) o [Akamai Bot Manager](https://www.akamai.com/it/products/bot-manager) assegna a ogni pagina un punteggio sulla probabilità che si tratti di un bot. Il punteggio viene inviato in Analytics e i segmenti possono essere utilizzati per filtrare i dati in base al punteggio. | Il rilevamento di bot tramite Datastream aggiunge un punteggio bot a ogni evento inviato tramite Edge Network. Una regola di elaborazione copia il punteggio in un’eVar e i segmenti possono essere utilizzati per filtrare i dati in base al punteggio. Consulta [Utilizzare il punteggio bot di Edge Network](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-removal.md#edge-bot-score). | La logica lato client impedisce l’esecuzione della chiamata al server Analytics per i bot. | Una regola VISTA sposterà il traffico dai bot che soddisfano determinati criteri a una suite di rapporti separata. |
| **I nomi dei bot sono disponibili per il reporting?** | Sì | No | No | No | No | Sì, se mappi anche il nome del bot su un eVar | No | Sì |
| **Impossibile vedere quali pagine vengono visitate dai bot?** | Sì | No | No | No | Sì | Sì | No | Sì |
| **Riduce i costi delle chiamate al server per i bot?** | Sì | Sì | Sì | Sì | Sì | Sì | No | Sì |
| **Dati dei bot disponibili nei feed di dati?** | No | No | Sì | No | Sì | Sì | No | Sì |
| **È possibile creare rapporti sul traffico da bot come se si trattasse di chiamate server effettive?** | No | No | Sì | Sì | Sì | Sì | No | No |
| **È possibile rimuovere retroattivamente i dati da un set di dati?** | No | No | Sì, una volta implementati gli ID dichiarati | Sì | Sì, una volta implementati i punteggi | Sì, una volta mappato il punteggio su un eVar | No | No |
| **I criteri sono soggetti ai limiti Uniques?** | No | No | No | Sì | No | No | No | No |
| **È soggetto a costi aggiuntivi?** | No | No | È possibile, a seconda dello SKU di Analytics | No | Sì | No | No | Sì - costo per implementare e mantenere una regola VISTA |
