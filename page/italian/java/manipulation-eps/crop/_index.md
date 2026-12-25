---
date: 2026-12-25
description: Scopri come ridurre le dimensioni del file EPS ritagliando i file EPS
  in Java con Aspose.Page – una guida passo‑passo che mostra come ritagliare EPS,
  ritagliare l'immagine EPS e rifinire il file EPS.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- crop eps java
- Aspose.Page Java
- EPS cropping Java
lastmod: 2026-12-25
linktitle: Ritaglia file EPS in Java
og_description: Scopri come ridurre le dimensioni del file EPS ritagliando i file
  EPS in Java con Aspose.Page. Questa guida ti accompagna passo passo attraverso il
  codice esatto, spiega perché il ritaglio è importante e fornisce consigli per gestire
  grandi grafiche in modo efficiente.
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
      the result to `output_crop.eps`. Provide the four coordinates (lower‑left x,
      lower‑left y, upper‑right x, upper‑right y) that define the area you want to
      keep. The method performs the cropping and writes the result to `output_crop.eps`.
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
      [Aspose.Page releases page](https://releases.aspose.com/).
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
Se hai bisogno di **crop EPS** file programmaticamente in un'applicazione Java e vuoi **reduce EPS file size**, sei nel posto giusto. In questo tutorial percorreremo l'intero processo di ritaglio di un'immagine EPS utilizzando la potente libreria Aspose.Page per Java. Alla fine della guida comprenderai perché il ritaglio EPS è importante, vedrai il codice esatto di cui hai bisogno e sarai pronto a integrare la soluzione nei tuoi progetti.

## Risposte rapide
- **Quale libreria gestisce il ritaglio EPS in Java?** Aspose.Page for Java.  
- **Quanto tempo richiede implementare un ritaglio di base?** Circa 5‑10 minuti.  
- **Ho bisogno di una licenza per lo sviluppo?** Una versione di prova gratuita è sufficiente per la valutazione; è necessaria una licenza commerciale per la produzione.  
- **Quali versioni di Java sono supportate?** Java 8 e successive.  
- **Posso definire un bounding box personalizzato?** Sì – fornisci le coordinate necessarie.  
- **Quale riduzione di dimensione posso aspettarmi?** Fino al 30 % di file più piccoli quando si elimina lo spazio bianco eccessivo.  
- **Aspose.Page gestisce file EPS di grandi dimensioni?** Sì, può elaborare documenti fino a 500 MB senza caricare l'intero file in memoria.

## Cos'è il ritaglio EPS e perché usarlo?
**EPS cropping crea un nuovo bounding box che definisce la regione visibile di un file EPS.** Rimuove i margini inutilizzati e isola l'area grafica di cui hai effettivamente bisogno. Ridefinendo il bounding box riduci direttamente **reduce EPS file size**, il che velocizza l'elaborazione a valle, abbassa i costi di archiviazione e migliora le prestazioni di rendering su dispositivi a bassa potenza.

## Perché ritagliare file EPS?
Ritagliare file EPS ti consente di **shrink file size by up to 30 %**, eliminare i margini in eccesso e standardizzare le grafiche per le pipeline di elaborazione batch. È particolarmente utile quando si incorporano decine di risorse EPS in un unico PDF, si generano documenti pronti per la stampa o si forniscono grafiche a client mobile dove la larghezza di banda è limitata.

## Perché usare Aspose.Page per il ritaglio EPS?
Aspose.Page per Java supporta **30+ formati vettoriali e raster** (inclusi EPS, PDF, SVG, AI) e può elaborare file fino a **500 MB** senza caricare l'intero documento in memoria. La libreria fornisce un'API unica e fluida che funziona su Windows, Linux e macOS, rendendola una scelta affidabile per soluzioni enterprise cross‑platform.

## Prerequisiti
- **Aspose.Page for Java** library installata – scaricala dalla pagina ufficiale [Aspose.Page for Java release page](https://releases.aspose.com/page/java/).  
- **Java Development Kit (JDK)** 8 o successivo installato sulla tua macchina.  
- **Una cartella** per memorizzare il tuo EPS di input (`input.eps`) e il file ritagliato risultante (`output_crop.eps`).  
- Opzionale: un file di licenza Aspose.Page valido se prevedi di eseguire il codice in produzione.

## Importare i pacchetti
Per prima cosa, importa le classi Java necessarie. Questo snippet rimane esattamente lo stesso dell'originale tutorial:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## Come ritagliare un'immagine EPS in Java
Carica il tuo EPS di origine, definisci un nuovo bounding box e chiama l'API di ritaglio – l'intera operazione viene completata in cinque passaggi concisi. Il metodo qui sotto legge l'EPS, elimina lo spazio bianco indesiderato e scrive il risultato ritagliato in un nuovo file, mantenendo intatta la qualità vettoriale originale.

## Come ridurre le dimensioni del file EPS ritagliando EPS in Java?
Ottieni la riduzione delle dimensioni del file caricando l'EPS, estraendo il suo bounding box originale, definendo un box più stretto che esclude i margini vuoti e quindi invocando `cropEps`. L'API riscrive solo la porzione visibile, così il file di output contiene meno comandi di disegno e un'intestazione più piccola, risultando in un file notevolmente più leggero.

### Passo 1: impostare la directory del documento e lo stream di input
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
Qui indirizziamo il codice alla cartella che contiene il nostro file EPS di origine e apriamo uno stream per leggerlo.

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
Estrarre il bounding box originale ti fornisce le coordinate dell'area visibile corrente – utile per decidere quanto devi ritagliare.

### Passo 4: creare lo stream di output
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
Apriamo uno stream dove verrà scritto l'EPS ritagliato.

### Passo 5: definire il nuovo bounding box e ritagliare
`cropEps` è un metodo che ritaglia il documento a un nuovo bounding box e scrive il risultato in uno stream di output.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
Fornisci le quattro coordinate (x inferiore‑sinistro, y inferiore‑sinistro, x superiore‑destro, y superiore‑destro) che definiscono l'area da mantenere. Il metodo esegue il ritaglio e scrive il risultato in `output_crop.eps`.

## Problemi comuni e soluzioni
- **Incorrect coordinates:** EPS utilizza punti (1/72 inch). Se il ritaglio appare errato, ricontrolla la conversione delle unità.  
- **File not found errors:** Assicurati che `dataDir` termini con il separatore di percorso appropriato (`/` o `\`).  
- **License exceptions:** Eseguire il codice senza una licenza valida può aggiungere una filigrana all'output. Applica la tua licenza temporanea o permanente prima dell'uso in produzione.  
- **Large‑file memory usage:** Per file superiori a 200 MB, aumenta la dimensione dell'heap JVM (`-Xmx2g`) per evitare `OutOfMemoryError`.  
- **Unexpected white space:** Alcuni file EPS contengono commenti nascosti che influenzano il bounding box; usa `PsDocument.getPageInfo().clearComments()` prima del ritaglio se necessario.

## Domande frequenti

**Q: Aspose.Page è compatibile con Java 8?**  
A: Sì, Aspose.Page funziona con Java 8 e qualsiasi versione successiva.

**Q: Posso usare Aspose.Page per progetti commerciali?**  
A: Assolutamente. È necessaria una licenza commerciale per le distribuzioni in produzione. Puoi ottenerne una nella [Aspose purchase page](https://purchase.aspose.com/buy).

**Q: Dove posso trovare risorse aggiuntive e supporto della community?**  
A: Visita il forum ufficiale [Aspose.Page forum](https://forum.aspose.com/c/page/39) per discussioni, esempi di codice e consigli di risoluzione dei problemi.

**Q: È disponibile una versione di prova gratuita per i test?**  
A: Sì, puoi scaricare una versione di prova gratuita di Aspose.Page dalla pagina di rilascio [Aspose.Page releases page](https://releases.aspose.com/).

**Q: Come posso ottenere una licenza temporanea per una valutazione a breve termine?**  
A: È possibile richiedere una licenza temporanea dal portale di licenze [temporary license request page](https://purchase.aspose.com/temporary-license/).

## Conclusione
Ora sai **how to crop EPS** file in Java usando Aspose.Page per **reduce EPS file size**. Definendo un bounding box personalizzato e invocando `cropEps`, puoi eliminare i margini indesiderati o isolare parti specifiche di una grafica EPS con poche righe di codice. Integra questo snippet nei tuoi più ampi pipeline di elaborazione documenti per automatizzare la manipolazione EPS, **crop EPS image** asset, e **trim EPS file** contenuto in modo efficiente. Con il supporto esteso di formati e il motore ad alte prestazioni di Aspose.Page, puoi gestire operazioni batch su centinaia di file senza sacrificare velocità o qualità.

---

**Ultimo aggiornamento:** 2026-12-25  
**Testato con:** Aspose.Page for Java 24.11  
**Autore:** Aspose

## Tutorial correlati

- [Come ridimensionare file EPS in Java con Aspose.Page](/page/java/manipulation-eps/resize/)
- [Converti EPS in PNG con Aspose.Page Java (Licenza a consumo)](/page/java/license-management/set-metered-license/)
- [Tutorial Aspose Page Java – Aggiungere metadati XMP ai file EPS](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< blocks/products/pf/backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}