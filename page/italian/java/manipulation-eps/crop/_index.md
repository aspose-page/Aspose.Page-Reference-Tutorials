---
date: 2026-12-25
description: Scopri come ridurre le dimensioni del file EPS ritagliando i file EPS
  in Java con Aspose.Page – una guida passo‑passo che mostra come ritagliare EPS,
  ritagliare l'immagine EPS e rifinire il file EPS.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- how to crop eps
- Aspose.Page Java
- eps cropping java
lastmod: 2026-12-25
linktitle: Ritaglia file EPS in Java
og_description: Scopri come ridurre le dimensioni del file EPS ritagliando i file
  EPS in Java con Aspose.Page – una guida rapida con codice e consigli che ti aiuta
  a rifinire la grafica e a ridurre le dimensioni del file in modo efficiente.
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: Come ritagliare i file EPS in Java per ridurre le dimensioni del file EPS
schemas:
- author: Aspose
  dateModified: '2026-12-25'
  description: Learn how to reduce EPS file size by cropping EPS files in Java using
    Aspose.Page – a step‑by‑step guide that shows how to crop eps, crop eps image
    and trim eps file.
  headline: How to crop EPS files in Java to reduce EPS file size
  type: TechArticle
- description: Learn how to reduce EPS file size by cropping EPS files in Java using
    Aspose.Page – a step‑by‑step guide that shows how to crop eps, crop eps image
    and trim eps file.
  name: How to crop EPS files in Java to reduce EPS file size
  steps:
  - name: set document directory and input stream
    text: Here we point the code to the folder that holds our source EPS file and
      open a stream for reading it.
  - name: initialize PsDocument object
    text: The `PsDocument` class represents an EPS file in memory, allowing you to
      read and modify its properties. The object gives you access to the original
      bounding box and other metadata.
  - name: extract initial bounding box
    text: Extracting the original bounding box gives you the coordinates of the current
      visible area – handy for deciding how much you need to trim.
  - name: create output stream
    text: We open a stream where the cropped EPS will be written.
  - name: define new bounding box and crop
    text: The `cropEps` method trims the document to a new bounding box and writes
      the result to an output stream. Provide the four coordinates (lower‑left x,
      lower‑left y, upper‑right x, upper‑right y) that define the area you want to
      keep. The method performs the cropping and writes the result to `output_cr
  type: HowTo
- questions:
  - answer: Yes, Aspose.Page works with Java 8 and any later version.
    question: Is Aspose.Page compatible with Java 8?
  - answer: Absolutely. A commercial license is required for production deployments.
      You can obtain one [Aspose purchase page](https://purchase.aspose.com/buy).
    question: Can I use Aspose.Page for commercial projects?
  - answer: Visit the official [Aspose.Page forum](https://forum.aspose.com/c/page/39)
      for discussions, code samples, and troubleshooting tips.
    question: Where can I find additional resources and community support?
  - answer: Yes, you can download a free trial of Aspose.Page from the releases page
      [Aspose.Page releases page](https://releases.aspose.com/page/java/).
    question: Is there a free trial available for testing?
  - answer: A temporary license can be requested from the licensing portal [temporary
      license request page](https://purchase.aspose.com/temporary-license/).
    question: How do I obtain a temporary license for short‑term evaluation?
  type: FAQPage
second_title: Aspose.Page Java API
tags:
- reduce eps file size
- Aspose.Page
- Java EPS processing
- crop EPS
title: Come ritagliare i file EPS in Java per ridurre le dimensioni del file EPS
url: /it/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come ritagliare file EPS in Java per ridurre le dimensioni del file EPS

## Introduzione
Se hai bisogno di **crop EPS** file in modo programmatico in un'applicazione Java e desideri **reduce EPS file size**, sei nel posto giusto. In questo tutorial percorreremo l'intero processo di ritaglio di un'immagine EPS utilizzando la potente libreria Aspose.Page for Java. Alla fine della guida comprenderai perché il ritaglio EPS è importante, vedrai il codice esatto di cui hai bisogno e sarai pronto a integrare la soluzione nei tuoi progetti.

## Risposte rapide
- **Quale libreria gestisce il ritaglio EPS in Java?** Aspose.Page for Java.  
- **Quanto tempo richiede l'implementazione di un ritaglio di base?** Circa 5‑10 minuti.  
- **È necessaria una licenza per lo sviluppo?** Una versione di prova gratuita è sufficiente per la valutazione; è richiesta una licenza commerciale per la produzione.  
- **Quali versioni di Java sono supportate?** Java 8 e successive.  
- **Posso definire un bounding box personalizzato?** Sì – fornisci le coordinate di cui hai bisogno.

## Che cos'è il ritaglio EPS e perché usarlo?
Il ritaglio EPS crea un nuovo bounding box che definisce la regione visibile di un file EPS. Ti consente di eliminare spazi bianchi inutili, isolare la grafica necessaria e, di conseguenza, **reduce EPS file size** mantenendo intatto il contenuto visivo. Ridefinendo il bounding box eviti di includere margini vuoti che altrimenti gonferebbero il file, rendendo i PDF o i report successivi più compatti e veloci da renderizzare.

## Perché ritagliare i file EPS?
Ritagliare i file EPS ti permette di **ridurre le dimensioni del file fino al 30 %**, eliminare margini eccessivi e standardizzare le grafiche per pipeline di elaborazione batch. Questo è particolarmente utile quando devi incorporare decine di risorse EPS in un unico PDF, o quando fornisci grafiche a dispositivi a bassa potenza dove ogni kilobyte conta. La riduzione accelera anche il trasferimento di rete e migliora i tempi di caricamento complessivi del documento.

## Prerequisiti
Prima di immergerti nel codice, assicurati di avere:

- **Aspose.Page for Java** libreria installata – scaricala dalla pagina ufficiale [Aspose.Page for Java release page](https://releases.aspose.com/page/java/) o dalla pagina principale [Aspose.Page releases page](https://releases.aspose.com/).  
- **Java Development Kit (JDK)** 8 o successivo installato sulla tua macchina.  
- **Una cartella** per memorizzare il tuo EPS di input (`input.eps`) e il file ritagliato risultante (`output_crop.eps`).

## Importa pacchetti
Per prima cosa, importa le classi Java necessarie. Questo snippet rimane esattamente com'era nel tutorial originale:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## Come ritagliare un'immagine EPS in Java
Carica il tuo EPS di origine, definisci un nuovo bounding box e chiama l'API di ritaglio – l'intera operazione si completa in cinque passaggi concisi.

### Passo 1: impostare la directory del documento e lo stream di input
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
Qui puntiamo il codice alla cartella che contiene il nostro file EPS di origine e apriamo uno stream per leggerlo.

### Passo 2: inizializzare l'oggetto PsDocument
La classe `PsDocument` rappresenta un file EPS in memoria, consentendoti di leggere e modificare le sue proprietà.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
L'oggetto ti dà accesso al bounding box originale e ad altri metadati.

### Passo 3: estrarre il bounding box iniziale
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
Estrarre il bounding box originale ti fornisce le coordinate dell'area visibile corrente – utile per decidere quanto ritagliare.

### Passo 4: creare lo stream di output
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
Apriamo uno stream dove verrà scritto l'EPS ritagliato.

### Passo 5: definire il nuovo bounding box e ritagliare
Il metodo `cropEps` taglia il documento a un nuovo bounding box e scrive il risultato in uno stream di output.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
Fornisci le quattro coordinate (x inferiore‑sinistro, y inferiore‑sinistro, x superiore‑destro, y superiore‑destro) che definiscono l'area da conservare. Il metodo esegue il ritaglio e scrive il risultato in `output_crop.eps`.

## Problemi comuni e soluzioni
- **Coordinate errate:** EPS utilizza punti (1/72 pollice). Se il ritaglio appare sbagliato, ricontrolla la conversione delle unità.  
- **Errori di file non trovato:** Assicurati che `dataDir` termini con il separatore di percorso appropriato (`/` o `\`).  
- **Eccezioni di licenza:** Eseguire il codice senza una licenza valida può aggiungere una filigrana all'output. Applica la tua licenza temporanea o permanente prima dell'uso in produzione.

## Domande frequenti

**D: È Aspose.Page compatibile con Java 8?**  
R: Sì, Aspose.Page funziona con Java 8 e con qualsiasi versione successiva.

**D: Posso usare Aspose.Page per progetti commerciali?**  
R: Assolutamente. È necessaria una licenza commerciale per le distribuzioni in produzione. Puoi acquistarne una nella [pagina di acquisto Aspose](https://purchase.aspose.com/buy).

**D: Dove posso trovare risorse aggiuntive e supporto della community?**  
R: Visita il forum ufficiale [Aspose.Page forum](https://forum.aspose.com/c/page/39) per discussioni, esempi di codice e suggerimenti di risoluzione problemi.

**D: È disponibile una versione di prova gratuita per i test?**  
R: Sì, puoi scaricare una versione di prova gratuita di Aspose.Page dalla pagina dei rilasci [Aspose.Page releases page](https://releases.aspose.com/page/java/).

**D: Come posso ottenere una licenza temporanea per una valutazione a breve termine?**  
R: Una licenza temporanea può essere richiesta dal portale di licenze [temporary license request page](https://purchase.aspose.com/temporary-license/).

## Conclusione
Ora sai **come ritagliare EPS** file in Java usando Aspose.Page per **reduce EPS file size**. Definendo un bounding box personalizzato e invocando `cropEps`, puoi eliminare margini indesiderati o isolare parti specifiche di una grafica EPS con poche righe di codice. Integra questo snippet nei tuoi flussi di lavoro di elaborazione documenti per automatizzare la manipolazione EPS, **crop EPS image** assets e **trim EPS file** in modo efficiente.

---

**Ultimo aggiornamento:** 2026-12-25  
**Testato con:** Aspose.Page for Java 24.11  
**Autore:** Aspose

## Tutorial correlati

- [Come ridimensionare file EPS in Java con Aspose.Page](/page/java/manipulation-eps/resize/)
- [Convertire EPS in PNG con Aspose.Page Java (licenza a consumo)](/page/java/license-management/set-metered-license/)
- [Tutorial Aspose Page Java – Aggiungere metadati XMP ai file EPS](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}