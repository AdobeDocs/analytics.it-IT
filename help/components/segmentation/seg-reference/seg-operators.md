---
description: Scopri come utilizzare gli operatori nel generatore di segmenti per confrontare e vincolare i valori.
title: Operatori
feature: Segmentation
exl-id: 1ec1ff05-03a9-4151-8fcb-a72ebbce87dd
TQID: 'https://experienceleague.adobe.com/5FYLEO96F94w5Zbu8fVvqQ3qPpsJpES-EFdDShY0jMY'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
subfeature_v2:
  - id: f836f655-eebe-4b76-82bc-697955ec1ce3
    internal-label: Calculated Metrics
  - id: c47a19a5-f47b-4e53-afe0-e230da195ebe
    internal-label: Segmentation
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 8dce245353a4eb225fcfab4e10bbb48ff68d77af
workflow-type: tm+mt
source-wordcount: '1230'
ht-degree: 34%
---
# Operatori di confronto per i segmenti

Il Generatore di segmenti consente di confrontare e vincolare i valori utilizzando gli operatori selezionati. Sono disponibili tre categorie di operatori: [Standard](#standard-operators), [Data Warehouse](#data-warehouse-operators) e [Conteggio valori univoci](#distinct-count-operators).

A seconda dell’operatore selezionato:

* È possibile immettere un valore.
* È possibile immettere parte di un valore e selezionare da un menu a discesa (se disponibile).
* Seleziona immediatamente un valore dal menu a discesa (se disponibile).

Quando digiti un valore per un operatore che convalida i valori disponibili, come **[!UICONTROL equals]**, e il valore non corrisponde ai valori disponibili per il componente, viene visualizzata l&#39;icona ![AlertRed](/help/assets/icons/AlertRed.svg). È possibile selezionare un valore dal menu a discesa oppure premere **[!UICONTROL _Invio_]** per immettere il valore.

![Segmento uguale a](assets/segment-operator-equals.png)

## Caratteri jolly

L&#39;unico carattere jolly supportato per gli operatori che supportano i caratteri jolly è l&#39;asterisco: `*`. Se devi cercare il carattere &#42; specifico, puoi eseguirne l&#39;escape con una barra rovesciata, ad esempio `\*`.

Ad esempio, hai un nome di pagina denominato *My cool product*.

* La regola del segmento **[!UICONTROL Page name]** **[!UICONTROL matches]** `* product` corrisponderà al nome della pagina indicato sopra.
* Tuttavia, la regola **[!UICONTROL Page name]** **[!UICONTROL matches]** `My \* product` corrisponde solo al nome pagina *My* Product*.

## Spazi nei valori dei segmenti {#spaces}

{{release-limited-testing-section}}

I segmenti trattano gli spazi come parte del valore inserito. Sono inclusi gli spazi all&#39;inizio, al centro o alla fine di un valore.

* **Spazi all&#39;inizio o alla fine di un valore**: uno spazio all&#39;inizio o alla fine di un valore cambia ciò che il valore corrisponde. Si supponga, ad esempio, che la dimensione ID app includa i valori `MyApp 1.4.2` e `MyApp 2.21.0` e che si desideri escludere tutte le versioni 1:
  * **[!UICONTROL App ID]** **[!UICONTROL does not contain]** ` 1.` (uno spazio seguito da `1.`) esclude `MyApp 1.4.2` ma mantiene `MyApp 2.21.0`.
  * **[!UICONTROL App ID]** **[!UICONTROL does not contain]** `1.` (senza spazio) esclude entrambi i valori, perché `2.21.0` contiene anche `1.`.
* **Spazi tra le parole**: l&#39;operatore **[!UICONTROL contains]** valuta l&#39;intero valore, compresi gli spazi tra le parole. Ad esempio, **[!UICONTROL Page Name]** **[!UICONTROL contains]** `post office` corrisponde a *Ore ufficio postale*, ma non *Pubblica un commento* o *Percorsi ufficio*. Per trovare elementi che contengono una o più parole, utilizzare **[!UICONTROL contains any of]**.
* **Valori che contengono solo spazi**: un valore composto solo da spazi viene valutato come qualsiasi altro valore. Ad esempio, **[!UICONTROL Page Name]** **[!UICONTROL contains]** uno spazio singolo corrisponde a qualsiasi nome di pagina che contiene uno spazio.

## Operatori standard

| Operatore | L’evento di dimensione, segmento o metrica selezionato... |
|--- |--- |
| **[!UICONTROL equals]** | Restituisce elementi che corrispondono esattamente a un valore numerico o stringa. Nota: se si utilizzano caratteri jolly, utilizzare l&#39;operatore **[!UICONTROL matches]**. |
| **[!UICONTROL does not equal]** | Restituisce tutti gli elementi che non contengono la corrispondenza esatta del valore inserito.  Nota: se si utilizzano caratteri jolly, utilizzare l&#39;operatore **[!UICONTROL does not match]**. |
| **[!UICONTROL equals any of]** | Restituisce elementi che corrispondono esattamente a qualsiasi valore nel campo di input (fino a 500 elementi). Ad esempio, l&#39;immissione di `Search Results, Homepage` per la dimensione **[!UICONTROL Page Name]** con questo operatore corrisponderebbe a *Risultati ricerca* e *Home page* e verrebbe conteggiata come 2 elementi. Il campo di input per questo operatore è delimitato da virgole. |
| **[!UICONTROL does not equal any of]** | Identifica gli elementi che corrispondono esattamente a qualsiasi valore nel campo di input (fino a 500 elementi) e restituisce solo gli elementi senza questi valori. Ad esempio, l&#39;immissione di `Search Results, Homepage` con questo operatore per la dimensione **[!UICONTROL Page Name]** identificherebbe *Risultati ricerca* e *Home page* e quindi **escluderli** dagli elementi restituiti. In questo esempio vengono conteggiati 2 elementi. Il campo di input per questo operatore è delimitato da virgole. |
| **[!UICONTROL contains]** | Restituisce elementi paragonabili alle sottostringhe dei valori inseriti. Ad esempio, se la regola è **[!UICONTROL Page Name]** **[!UICONTROL contains]** `Search`, questa regola corrisponderà a qualsiasi pagina contenente la sottostringa `Search`, inclusi *Risultati ricerca*, *Ricerca* e *Ricerca in corso*. La clausola &quot;contains&quot; non distingue tra maiuscole e minuscole in Adobe Analytics, ma in Customer Journey Analytics distingue tra maiuscole e minuscole. |
| **[!UICONTROL does not contain]** | Restituisce l&#39;inverso della regola **[!UICONTROL contains]**. Nello specifico, tutti gli elementi che corrispondono al valore inserito verranno esclusi dai valori inseriti. Ad esempio, se la regola è **[!UICONTROL Page Name]** **[!UICONTROL does not contain]** `Search`, non corrisponderà ad alcuna pagina contenente la sottostringa `Search`, inclusi *Risultati ricerca*, *Ricerca* e *Ricerca in corso*. Questi valori verranno esclusi dai risultati. |
| **[!UICONTROL contains all of]** | Restituisce gli elementi confrontati con le sottostringhe, compresi più valori uniti tra loro. Ad esempio, l&#39;immissione di `Search Results` con questo operatore per la dimensione **[!UICONTROL Page Name]** corrisponde a *Risultati ricerca* e *Risultati ricerca*, ma non a *Ricerca* o *Risultati* singolarmente. La regola corrisponderebbe a *Ricerca* E *Risultati* trovati insieme. Il campo di input per questo operatore è delimitato da spazi (100 parole). |
| **[!UICONTROL does not contain all of]** | Identifica gli elementi confrontati con le sottostringhe, compresi più valori uniti tra loro, e restituisce solo gli elementi senza questi valori. Ad esempio, l&#39;immissione di `Search Results` con questo operatore per la dimensione **[!UICONTROL Page Name]** identificherebbe *Risultati ricerca* e *Risultati ricerca* (ma non *Ricerca* o *Risultati* singolarmente) e quindi escluderebbe questi elementi. Il campo di input per questo operatore è delimitato da spazi (100 parole). |
| **[!UICONTROL contains any of]** | Restituisce gli elementi confrontati con le sottostringhe, compresi più valori uniti o identificati in modo indipendente. Ad esempio, l&#39;immissione di `Search Results` con questo operatore corrisponde a *Risultati ricerca*, *Risultati ricerca*, *Ricerca* e *Risultati*. Corrisponderebbe a *Ricerca* O *Risultati* trovati insieme o in modo indipendente. Il campo di input per questo operatore è delimitato da spazi (100 parole). |
| **[!UICONTROL does not contain any of]** | Identifica gli elementi in base alle sottostringhe e restituisce valori che non contengono tali sottostringhe. Può avere più valori uniti o valori identificati in modo indipendente. Ad esempio, l&#39;immissione di `Search Results` per la dimensione **[!UICONTROL Page Name]** corrisponderebbe a *Risultati ricerca* s, *Risultati ricerca*, *Ricerca* e *Risultati* in cui *Ricerca* o *Risultato* vengono trovati insieme o in modo indipendente. Gli elementi che contengono tali sottostringhe vengono poi esclusi. Il campo di input per questo operatore è delimitato da spazi (100 parole). |
| **[!UICONTROL starts with]** | Restituisce elementi che iniziano con il valore stringa inserito. |
| **[!UICONTROL does not start with]** | Restituisce tutti gli elementi che non iniziano con il valore stringa inserito. Si tratta dell&#39;inverso dell&#39;operatore **[!UICONTROL starts with]**. |
| **[!UICONTROL ends with]** | Restituisce elementi che terminano con il valore stringa immesso. |
| **[!UICONTROL does not end with]** | Restituisce tutti gli elementi che non terminano con il valore stringa inserito. Si tratta dell&#39;inverso dell&#39;operatore **[!UICONTROL ends with]**. |
| **[!UICONTROL matches]** | Restituisce elementi che contengono una corrispondenza esatta in base a un dato valore numerico o stringa. La clausola **[!UICONTROL matches]** distingue tra maiuscole e minuscole in Adobe Analytics e in Customer Journey Analytics. **Nota**: utilizza questo operatore quando utilizzi le funzionalità [jolly](#wildcards) (globbing). Esempi di globbing:<ul><li>`a*e` corrisponde a `ae`, `abcde`, `adobe` e `a whole sentence`</li><li>`adob*` corrisponde a `adobe`, `adobe analytics` e `adobo recipe`</li><li>`*dobe` corrisponde a `dobe`, `adobe` e `cute little dobe`</li></ul> |
| **[!UICONTROL does not match]** | Restituisce tutti gli elementi che non contengono la corrispondenza esatta del valore inserito. Nota: utilizza questo operatore quando utilizzi le funzionalità [caratteri jolly](#wildcards) (globbing). |
| **[!UICONTROL exists]** | Restituisce il numero di elementi esistenti. Ad esempio, se si valuta la dimensione **[!UICONTROL Pages Not Found]** utilizzando l&#39;operatore **[!UICONTROL exist]**, viene restituito il numero di pagine di errore esistenti. |
| **[!UICONTROL does not exist]** | Restituisce tutti gli elementi che non esistono. Ad esempio, se si valuta la dimensione **[!UICONTROL Pages Not Found]** utilizzando l&#39;operatore **[!UICONTROL does not exist]**, viene restituito il numero di pagine in cui la pagina di errore non esisteva. |

## Operatori Data Warehouse

| Operatore | L’evento di dimensione, segmento o metrica selezionato... |
| --- | --- |
| **[!UICONTROL is less than]** | Restituisce elementi il cui conteggio numerico è inferiore al valore inserito. |
| **[!UICONTROL is less than or equal to]** | Restituisce elementi il cui conteggio numerico è minore o uguale al valore inserito. |
| **[!UICONTROL is greater than]** | Restituisce elementi il cui conteggio numerico è maggiore del valore inserito. |
| **[!UICONTROL is greater than or equal to]** | Restituisce elementi il cui conteggio numerico è maggiore di o uguale al valore inserito. |

## Operatori di conteggio distinti

Puoi creare segmenti in base a un numero specifico di elementi all’interno di una dimensione. Esempi: *Visitatori che hanno visualizzato più di 5 prodotti distinti* o *Visite in cui sono state visualizzate più di 5 pagine distinte*.

| Operatore | L’evento di dimensione, segmento o metrica selezionato... |
| --- | --- |
| **[!UICONTROL equals]** | Restituisce elementi dimensionali il cui conteggio univoco è uguale al valore inserito. |
| **[!UICONTROL does not equal]** | Restituisce elementi dimensionali il cui conteggio univoco non è uguale al valore inserito. |
| **[!UICONTROL is greater than]** | Restituisce elementi dimensionali il cui conteggio univoco è maggiore del valore inserito. |
| **[!UICONTROL is less than]** | Restituisce elementi dimensionali il cui conteggio univoco è inferiore al valore inserito. |
| **[!UICONTROL is greater than or equal to]** | Restituisce elementi dimensionali il cui conteggio univoco è maggiore o uguale al valore inserito. |
| **[!UICONTROL is less than or equal to]** | Restituisce elementi dimensionali il cui conteggio univoco è minore o uguale al valore inserito. |


>[!BEGINSHADEBOX]

Per un video demo, vedi ![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [Conteggi dimensioni distinti](https://experienceleague.adobe.com/en/docs/analytics-learn/tutorials/components/segmentation/segmentation-on-distinct-dimension-counts){target="_blank"}.

>[!ENDSHADEBOX]
