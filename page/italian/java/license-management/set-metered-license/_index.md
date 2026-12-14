---
date: 2026-12-14
description: Scopri come utilizzare la conversione eps png di Aspose.Page in Java,
  configurare una licenza a consumo e scrivere codice Java per file PNG in modo efficiente.
images:
- /java/license-management/set-metered-license/og-image.png
keywords:
- aspose page eps png
- set aspose license java
- write png file java
lastmod: 2026-12-14
linktitle: Imposta licenza a consumo in Java
og_description: La conversione eps png di Aspose.Page in Java consente di renderizzare
  file EPS in immagini PNG ad alta qualità con una licenza a consumo. Segui questa
  guida passo‑passo per configurare la licenza, convertire e scrivere file PNG in
  modo efficiente.
og_image_alt: Guide showing Aspose.Page Java converting EPS to PNG with metered license
og_title: Come utilizzare la conversione eps png di Aspose.Page in Java
schemas:
- author: Aspose
  dateModified: '2026-12-14'
  description: Learn how to use Aspose.Page eps png conversion in Java, configure
    a metered license, and write PNG file Java code efficiently.
  headline: How to use Aspose.Page eps png conversion in Java
  type: TechArticle
- description: Learn how to use Aspose.Page eps png conversion in Java, configure
    a metered license, and write PNG file Java code efficiently.
  name: How to use Aspose.Page eps png conversion in Java
  steps:
  - name: initialize document and image format
    text: First, set the metered keys and define the output format (PNG). This establishes
      the foundation for the conversion. The `MeteredLicense` class stores your public
      and private keys, while `ImageSaveOptions` tells Aspose.Page to produce PNG
      output.
  - name: initialize PostScript input stream
    text: Open the EPS file you want to convert. The stream feeds the document into
      Aspose.Page. The `FileInputStream` reads the EPS file from disk, allowing the
      `Document` constructor to parse the PostScript data. `Document` represents the
      loaded EPS/PostScript file and provides rendering capabilities.
  - name: check document license
    text: Always verify that the metered license was applied correctly before processing.
      The `isLicensed()` method returns `true` only when the supplied keys are valid,
      preventing accidental usage of an unlicensed library.
  - name: initialize options and image device
    text: Create the options object that controls conversion settings and the device
      that will receive the rendered image. `ImageDevice` captures the rasterized
      output in memory, while `ImageSaveOptions` lets you tweak DPI, compression level,
      and color depth.
  - name: save EPS file as image
    text: This is the core **save EPS as PNG** call. The document is rendered into
      the image device using the options we configured. The `document.save(device,
      options)` method performs the rasterization in a single step.
  - name: get and save image bytes
    text: Extract the PNG bytes from the device and write them to a file on disk.
      This step demonstrates how to **write PNG file Java** safely. `Files.write(Paths.get("output.png"),
      device.getImagesBytes()[0])` persists the image without additional libraries.
  type: HowTo
- questions:
  - answer: Log into your Aspose account, navigate to the **Metered License** section,
      and copy the generated public and private keys.
    question: How do I obtain metered public and private keys?
  - answer: Aspose.Page offers a free trial with full functionality; production use
      requires a paid license. Download the trial [Aspose trial download page](https://releases.aspose.com/).
    question: Is the Aspose.Page library free?
  - answer: Yes, a commercial license permits deployment in production environments.
      Purchase a license [Aspose purchase page](https://purchase.aspose.com/buy).
    question: Can I use Aspose.Page for commercial projects?
  - answer: The full API reference is available [Aspose.Page Java API reference](https://reference.aspose.com/page/java/).
    question: Where can I find additional documentation?
  - answer: Temporary licenses are provided through the Aspose portal [Aspose temporary
      license page](https://purchase.aspose.com/temporary-license/).
    question: How can I get a temporary license for evaluation?
  type: FAQPage
second_title: Aspose.Page Java API
tags:
- aspose.page
- java image conversion
- metered licensing
title: Come utilizzare la conversione eps png di Aspose.Page in Java
url: /it/java/license-management/set-metered-license/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come utilizzare la conversione eps png di Aspose.Page in Java

## Introduzione
Se hai bisogno di **salvare EPS come PNG** in un'applicazione Java mantenendo la licenza semplice, sei nel posto giusto. Questo tutorial ti guida nella configurazione di una **licenza a consumo** per Aspose.Page, nel caricamento di un file EPS (Encapsulated PostScript) e nella sua conversione in un'immagine PNG. Alla fine comprenderai come **renderizzare EPS in PNG in modo efficiente** e come **scrivere file PNG in Java** che funzioni in modo affidabile in produzione.

## Risposte rapide
- **Cosa significa “salvare EPS come PNG”?** Converte un file EPS vettoriale in un'immagine PNG raster, preservando la trasparenza e la compressione senza perdita.  
- **Perché usare una licenza a consumo?** Paghi solo per le pagine che elabori, ideale per carichi di lavoro variabili.  
- **Ho bisogno di una connessione internet?** No, le chiavi a consumo vengono validate localmente sulla JVM.  
- **Quale versione di Java è richiesta?** Java 8 o superiore è pienamente supportata.  
- **Quanto tempo richiede l'installazione?** Circa 10 minuti per un'implementazione di base.

## Cos'è “salvare EPS in PNG”?
Salvare EPS come PNG converte un documento Encapsulated PostScript vettoriale in un'immagine PNG raster, preservando la trasparenza e offrendo compressione senza perdita. Questa trasformazione è utile quando ti servono grafiche pronte per il web, miniature o anteprime stampabili che possono essere visualizzate in qualsiasi browser senza richiedere un interprete PostScript.

## Perché renderizzare EPS in PNG con Aspose.Page?
Aspose.Page fornisce un'API pure‑Java che rasterizza i file EPS con alta fedeltà, supporta **50+** formati di output e offre licenze a consumo così paghi solo per ciò che converti. La libreria può elaborare documenti **con centinaia di pagine** senza caricare l'intero file in memoria, garantendo rendering veloce e preciso su qualsiasi piattaforma che supporti la JVM.

## Prerequisiti
Prima di iniziare, assicurati di avere:

- Esperienza di base nello sviluppo Java.  
- La libreria Aspose.Page scaricata dalla [Aspose.Page Java download page](https://releases.aspose.com/page/java/).  
- Una coppia di chiavi pubbliche e private a consumo dal tuo account Aspose.  

## Importa pacchetti
Le istruzioni `import` portano le classi necessarie nello scope. Mantieni questo blocco esattamente come mostrato affinché il codice compili senza modifiche.

Le classi `java.io` gestiscono gli stream di file, mentre le classi Aspose.Page gestiscono licenze, caricamento del documento e rendering dell'immagine.

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import com.aspose.eps.ImageFormat;
import com.aspose.eps.PsDocument;
import com.aspose.eps.device.ImageSaveOptions;
```

## Come salvare EPS come PNG usando Aspose.Page Java?
Carica il tuo file EPS, applica una licenza a consumo, configura `ImageSaveOptions` per PNG, renderizza il documento su un `ImageDevice` e infine scrivi l'array di byte risultante su disco. Questa sequenza completa il flusso **salvare EPS come PNG** in poche righe di codice Java.

### Risposta diretta
Carica il tuo file EPS, imposta la licenza a consumo tramite `MeteredLicense.setMeteredKey(publicKey, privateKey)`, configura `ImageSaveOptions` con `SaveFormat.Png`, renderizza con `document.save(device, options)`, quindi scrivi il primo elemento di `device.getImagesBytes()` in un file `.png` usando `Files.write`. L'intero processo richiede meno di un secondo per tipici file EPS di una pagina.

### Passo 1: inizializzare documento e formato immagine
Prima, imposta le chiavi a consumo e definisci il formato di output (PNG). Questo stabilisce la base per la conversione.

**Definition anchor:** La classe `MeteredLicense` memorizza le tue chiavi pubbliche e private per la licenza a consumo.  
**Definition anchor:** `ImageSaveOptions` indica ad Aspose.Page quale formato raster produrre e ti consente di affinare DPI, compressione e profondità di colore.

```java
// set metered public and private keys
com.aspose.page.Metered metered = new com.aspose.page.Metered();
// Access the setMeteredKey property and pass public and private keys as parameters
metered.setMeteredKey(
    "<type public key here>",
    "<type private key here>");
// The path to the documents directory.
String dataDir = "Your Document Directory";
ImageFormat imageFormat = ImageFormat.PNG;
```

### Passo 2: inizializzare lo stream di input PostScript
Apri il file EPS che desideri convertire. Lo stream alimenta il documento in Aspose.Page.

**Definition anchor:** `FileInputStream` legge il file EPS dal disco, consentendo al costruttore `Document` di analizzare i dati PostScript. `Document` rappresenta il file EPS/PostScript caricato e fornisce capacità di rendering.

```java
// Initialize PostScript input stream
FileInputStream psStream = new FileInputStream(dataDir + "input.ps");
PsDocument document = new PsDocument(psStream);
```

### Passo 3: verificare la licenza del documento
Verifica sempre che la licenza a consumo sia stata applicata correttamente prima dell'elaborazione.

**Definition anchor:** `isLicensed()` restituisce `true` solo quando le chiavi fornite sono valide, evitando l'uso accidentale di una libreria non licenziata.

```java
// Check if the document is licensed
if (document.isLicensed())
    System.out.println("Metered License is set successfully.");
else
    System.out.println("Metered License is not set.");
```

### Passo 4: inizializzare opzioni e dispositivo immagine
Crea l'oggetto opzioni che controlla le impostazioni di conversione e il dispositivo che riceverà l'immagine renderizzata.

**Definition anchor:** `ImageDevice` cattura l'output rasterizzato in memoria, mentre `ImageSaveOptions` ti permette di regolare DPI, livello di compressione e profondità di colore.

```java
// Initialize options object with default parameters.
ImageSaveOptions options = new ImageSaveOptions();
// Initialize ImageDevice object with default parameters.
com.aspose.eps.device.ImageDevice device = new com.aspose.eps.device.ImageDevice();
```

### Passo 5: salvare il file EPS come immagine
Questo è il cuore della chiamata **salvare EPS come PNG**. Il documento viene renderizzato nel dispositivo immagine usando le opzioni configurate.

**Definition anchor:** `document.save(device, options)` esegue la rasterizzazione in un unico passo, convertendo ogni pagina dell'EPS in un array di byte PNG.

```java
// Save EPS file as image
try {
    document.save(device, options);
} finally {
    psStream.close();
}
```

### Passo 6: ottenere e salvare i byte dell'immagine
Estrai i byte PNG dal dispositivo e scrivili su disco. Questo passaggio dimostra come **scrivere file PNG in Java** in modo sicuro.

**Definition anchor:** `Files.write(Paths.get("output.png"), device.getImagesBytes()[0])` persiste l'immagine senza librerie aggiuntive.

```java
// Get images bytes. One bytes array for one page. In our case, we have one page.
byte[][] imagesBytes = device.getImagesBytes();
// Save image bytes to file
FileOutputStream fs = new FileOutputStream(dataDir + "eps_out." + imageFormat.toString().toLowerCase());
try {
    fs.write(imagesBytes[0], 0, imagesBytes[0].length);
} catch (IOException ex) {
    System.out.println(ex.getMessage());
} finally {
    fs.close();
}
```

## Problemi comuni e soluzioni
| Problema | Perché accade | Soluzione |
|----------|----------------|-----------|
| **Licenza non riconosciuta** | Le chiavi sono errate o `setMeteredKey` viene chiamato dopo l'elaborazione del documento. | Ricontrolla le stringhe delle chiavi pubbliche/private e assicurati che `setMeteredKey` venga eseguito prima di qualsiasi chiamata Aspose.Page. |
| **Il file di output è vuoto** | `device.getImagesBytes()` ha restituito `null` perché il file EPS non è stato analizzato. | Verifica che il file EPS sia valido e che `ImageSaveOptions` specifichi una dimensione della canvas diversa da zero. |
| **OutOfMemoryError su EPS grandi** | Il rendering di file vettoriali di grandi dimensioni consuma molta memoria heap. | Elabora le pagine una alla volta o aumenta l'heap JVM (`-Xmx2g`). |

## Domande frequenti

**Q: Come ottengo le chiavi pubbliche e private a consumo?**  
A: Accedi al tuo account Aspose, vai alla sezione **Metered License** e copia le chiavi pubbliche e private generate.

**Q: La libreria Aspose.Page è gratuita?**  
A: Aspose.Page offre una prova gratuita con funzionalità complete; l'uso in produzione richiede una licenza a pagamento. Scarica la prova dalla [Aspose trial download page](https://releases.aspose.com/).

**Q: Posso usare Aspose.Page per progetti commerciali?**  
A: Sì, una licenza commerciale consente il deployment in ambienti di produzione. Acquista una licenza dalla [Aspose purchase page](https://purchase.aspose.com/buy).

**Q: Dove posso trovare documentazione aggiuntiva?**  
A: Il riferimento completo dell'API è disponibile nella [Aspose.Page Java API reference](https://reference.aspose.com/page/java/).

**Q: Come posso ottenere una licenza temporanea per la valutazione?**  
A: Le licenze temporanee sono fornite tramite il portale Aspose nella [Aspose temporary license page](https://purchase.aspose.com/temporary-license/).

**Q: Cosa fare se devo convertire file EPS multi‑pagina?**  
A: Itera su ogni pagina usando `device.getImagesBytes()` e scrivi ogni array di byte in un file PNG separato.

**Q: Posso modificare la qualità PNG o la profondità di colore?**  
A: Sì, configura `ImageSaveOptions` (ad es., `options.setCompressionLevel(9)`) prima di chiamare `document.save(...)`.

---

**Ultimo aggiornamento:** 2026-12-14  
**Testato con:** Aspose.Page 24.12 per Java (latest)  
**Autore:** Aspose

## Tutorial correlati

- [Come impostare la licenza per Aspose.Page Java API – Gestione licenza](/page/java/license-management/)
- [Converti PS in PNG con Aspose.Page Java API](/page/java/postscript-conversion/to-image/)
- [Ridimensiona EPS usando Aspose.Page – Manipolazione EPS Java](/page/java/manipulation-eps/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}