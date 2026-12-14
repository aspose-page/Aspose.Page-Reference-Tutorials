---
date: 2026-12-14
description: Erfahren Sie, wie Sie die Aspose.Page eps png-Konvertierung in Java nutzen,
  eine metered license konfigurieren und Java‑Code zum Schreiben von PNG‑Dateien effizient
  einsetzen.
images:
- /java/license-management/set-metered-license/og-image.png
keywords:
- aspose page eps png
- set aspose license java
- write png file java
lastmod: 2026-12-14
linktitle: Metered License in Java festlegen
og_description: Die Aspose.Page eps png-Konvertierung in Java ermöglicht das Rendern
  von EPS‑Dateien zu hochwertigen PNG‑Bildern mit einer metered license. Folgen Sie
  dieser Schritt‑für‑Schritt‑Anleitung, um die Lizenzierung zu konfigurieren, zu konvertieren
  und PNG‑Dateien effizient zu schreiben.
og_image_alt: Guide showing Aspose.Page Java converting EPS to PNG with metered license
og_title: So verwenden Sie die Aspose.Page eps png-Konvertierung in Java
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
title: So verwenden Sie die Aspose.Page eps png-Konvertierung in Java
url: /de/java/license-management/set-metered-license/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man die Aspose.Page eps png-Konvertierung in Java verwendet

## Einleitung
Wenn Sie in einer Java‑Anwendung **EPS als PNG speichern** müssen und dabei die Lizenzierung einfach halten wollen, sind Sie hier genau richtig. Dieses Tutorial führt Sie durch die Konfiguration einer **Metered‑Lizenz** für Aspose.Page, das Laden einer EPS‑Datei (Encapsulated PostScript) und die Konvertierung in ein PNG‑Bild. Am Ende verstehen Sie, wie man **EPS effizient zu PNG rendert** und wie man **PNG‑Datei in Java schreibt** – Code, der in der Produktion zuverlässig funktioniert.

## Schnelle Antworten
- **Was bedeutet „save EPS as PNG“?** Es konvertiert eine Vektor‑EPS‑Datei in ein Raster‑PNG‑Bild, wobei Transparenz und verlustfreie Kompression erhalten bleiben.  
- **Warum eine Metered‑Lizenz verwenden?** Sie zahlen nur für die Seiten, die Sie verarbeiten, was bei variablen Arbeitslasten ideal ist.  
- **Benötige ich eine Internetverbindung?** Nein, die Metered‑Schlüssel werden lokal in der JVM validiert.  
- **Welche Java‑Version wird benötigt?** Java 8 oder höher wird vollständig unterstützt.  
- **Wie lange dauert die Einrichtung?** Etwa 10 Minuten für eine Grundimplementierung.

## Was bedeutet „EPS als PNG speichern“?
Das Speichern von EPS als PNG konvertiert ein Vektor‑Encapsulated‑PostScript‑Dokument in ein Raster‑PNG‑Bild, wobei Transparenz erhalten bleibt und verlustfreie Kompression angeboten wird. Diese Transformation ist nützlich, wenn Sie web‑fertige Grafiken, Thumbnails oder druckbare Vorschaubilder benötigen, die in jedem Browser angezeigt werden können, ohne dass ein PostScript‑Interpreter erforderlich ist.

## Warum EPS mit Aspose.Page in PNG rendern?
Aspose.Page bietet eine reine Java‑API, die EPS‑Dateien mit hoher Treue rasterisiert, **mehr als 50** Ausgabeformate unterstützt und Metered‑Lizenzierung anbietet, sodass Sie nur für das bezahlen, was Sie konvertieren. Die Bibliothek kann **mehrseitige** Dokumente verarbeiten, ohne die gesamte Datei in den Speicher zu laden, und liefert schnelles, genaues Rendering auf jeder Plattform, die die JVM unterstützt.

## Voraussetzungen
Bevor Sie beginnen, stellen Sie sicher, dass Sie:

- Grundlegende Java‑Entwicklungserfahrung.  
- Die Aspose.Page‑Bibliothek von der [Aspose.Page Java‑Download‑Seite](https://releases.aspose.com/page/java/) heruntergeladen.  
- Ein Paar Metered‑öffentlicher und privater Schlüssel aus Ihrem Aspose‑Konto.

## Pakete importieren
Die `import`‑Anweisungen bringen die erforderlichen Klassen in den Gültigkeitsbereich. Behalten Sie diesen Block exakt wie gezeigt bei, damit der Code ohne Änderungen kompiliert.

Die `java.io`‑Klassen behandeln Dateistreams, während die Aspose.Page‑Klassen Lizenzierung, Dokumenten‑Laden und Bild‑Rendering verwalten.

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import com.aspose.eps.ImageFormat;
import com.aspose.eps.PsDocument;
import com.aspose.eps.device.ImageSaveOptions;
```

## Wie man EPS mit Aspose.Page Java als PNG speichert?
Laden Sie Ihre EPS‑Datei, wenden Sie eine Metered‑Lizenz an, konfigurieren Sie `ImageSaveOptions` für PNG, rendern Sie das Dokument zu einem `ImageDevice` und schreiben Sie schließlich das resultierende Byte‑Array auf die Festplatte. Diese Reihenfolge vervollständigt den **save EPS as PNG**‑Workflow in nur wenigen Zeilen Java‑Code.

### Direkte Antwort
Laden Sie Ihre EPS‑Datei, setzen Sie die Metered‑Lizenz über `MeteredLicense.setMeteredKey(publicKey, privateKey)`, konfigurieren Sie `ImageSaveOptions` mit `SaveFormat.Png`, rendern Sie mit `document.save(device, options)` und schreiben Sie dann das erste Element von `device.getImagesBytes()` in eine `.png`‑Datei mittels `Files.write`. Der gesamte Vorgang dauert bei typischen 1‑Seiten‑EPS‑Dateien weniger als eine Sekunde.

### Schritt 1: Dokument und Bildformat initialisieren
Zuerst setzen Sie die Metered‑Schlüssel und definieren das Ausgabeformat (PNG). Dies bildet die Grundlage für die Konvertierung.

**Definition anchor:** Die Klasse `MeteredLicense` speichert Ihre öffentlichen und privaten Schlüssel für die Metered‑Lizenzierung.  
**Definition anchor:** `ImageSaveOptions` gibt Aspose.Page an, welches Rasterformat erzeugt werden soll, und ermöglicht das Feintuning von DPI, Kompression und Farbtiefe.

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

### Schritt 2: PostScript-Eingabestream initialisieren
Öffnen Sie die EPS‑Datei, die Sie konvertieren möchten. Der Stream liefert das Dokument an Aspose.Page.

**Definition anchor:** `FileInputStream` liest die EPS‑Datei von der Festplatte und ermöglicht dem `Document`‑Konstruktor, die PostScript‑Daten zu parsen. `Document` repräsentiert die geladene EPS/PostScript‑Datei und bietet Rendering‑Funktionen.

```java
// Initialize PostScript input stream
FileInputStream psStream = new FileInputStream(dataDir + "input.ps");
PsDocument document = new PsDocument(psStream);
```

### Schritt 3: Dokumentlizenz prüfen
Stellen Sie stets sicher, dass die Metered‑Lizenz vor der Verarbeitung korrekt angewendet wurde.

**Definition anchor:** `isLicensed()` gibt `true` zurück, nur wenn die bereitgestellten Schlüssel gültig sind, wodurch eine versehentliche Nutzung einer nicht lizenzierten Bibliothek verhindert wird.

```java
// Check if the document is licensed
if (document.isLicensed())
    System.out.println("Metered License is set successfully.");
else
    System.out.println("Metered License is not set.");
```

### Schritt 4: Optionen und Bildgerät initialisieren
Erstellen Sie das Optionsobjekt, das die Konvertierungseinstellungen steuert, und das Gerät, das das gerenderte Bild empfängt.

**Definition anchor:** `ImageDevice` erfasst die rasterisierte Ausgabe im Speicher, während `ImageSaveOptions` Ihnen ermöglicht, DPI, Kompressionsgrad und Farbtiefe anzupassen.

```java
// Initialize options object with default parameters.
ImageSaveOptions options = new ImageSaveOptions();
// Initialize ImageDevice object with default parameters.
com.aspose.eps.device.ImageDevice device = new com.aspose.eps.device.ImageDevice();
```

### Schritt 5: EPS-Datei als Bild speichern
Dies ist der zentrale **save EPS as PNG**‑Aufruf. Das Dokument wird mit den konfigurierten Optionen in das Bildgerät gerendert.

**Definition anchor:** `document.save(device, options)` führt die Rasterisierung in einem einzigen Schritt aus und konvertiert jede Seite des EPS in ein PNG‑Byte‑Array.

```java
// Save EPS file as image
try {
    document.save(device, options);
} finally {
    psStream.close();
}
```

### Schritt 6: Bildbytes abrufen und speichern
Extrahieren Sie die PNG‑Bytes aus dem Gerät und schreiben Sie sie auf die Festplatte. Dieser Schritt zeigt, wie man **PNG‑Datei in Java** sicher **schreibt**.

**Definition anchor:** `Files.write(Paths.get("output.png"), device.getImagesBytes()[0])` speichert das Bild ohne zusätzliche Bibliotheken.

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

## Häufige Probleme und Lösungen
| Problem | Warum es passiert | Lösung |
|-------|----------------|-----|
| **Lizenz nicht erkannt** | Schlüssel sind falsch oder `setMeteredKey` wird nach der Dokumentverarbeitung aufgerufen. | Überprüfen Sie die öffentlichen/privaten Schlüsselzeichenfolgen und stellen Sie sicher, dass `setMeteredKey` vor allen Aspose.Page‑Aufrufen ausgeführt wird. |
| **Ausgabedatei ist leer** | `device.getImagesBytes()` gab `null` zurück, weil die EPS‑Datei nicht geparst werden konnte. | Stellen Sie sicher, dass die EPS‑Datei gültig ist und dass `ImageSaveOptions` eine nicht‑null Canvas‑Größe angibt. |
| **OutOfMemoryError bei großen EPS** | Das Rendern großer Vektordateien verbraucht viel Heap‑Speicher. | Verarbeiten Sie Seiten einzeln oder erhöhen Sie den JVM‑Heap (`-Xmx2g`). |

## Häufig gestellte Fragen

**Q: Wie erhalte ich Metered‑öffentliche und private Schlüssel?**  
A: Melden Sie sich in Ihrem Aspose‑Konto an, navigieren Sie zum Abschnitt **Metered License** und kopieren Sie die generierten öffentlichen und privaten Schlüssel.

**Q: Ist die Aspose.Page‑Bibliothek kostenlos?**  
A: Aspose.Page bietet eine kostenlose Testversion mit voller Funktionalität; die Nutzung in der Produktion erfordert eine kostenpflichtige Lizenz. Laden Sie die Testversion von der [Aspose‑Test‑Download‑Seite](https://releases.aspose.com/) herunter.

**Q: Kann ich Aspose.Page für kommerzielle Projekte verwenden?**  
A: Ja, eine kommerzielle Lizenz erlaubt den Einsatz in Produktionsumgebungen. Kaufen Sie eine Lizenz auf der [Aspose‑Kaufseite](https://purchase.aspose.com/buy).

**Q: Wo finde ich zusätzliche Dokumentation?**  
A: Die vollständige API‑Referenz ist verfügbar unter [Aspose.Page Java API‑Referenz](https://reference.aspose.com/page/java/).

**Q: Wie erhalte ich eine temporäre Lizenz für die Evaluierung?**  
A: Temporäre Lizenzen werden über das Aspose‑Portal bereitgestellt: [Aspose‑temporäre‑Lizenz‑Seite](https://purchase.aspose.com/temporary-license/).

**Q: Was ist, wenn ich mehrseitige EPS‑Dateien konvertieren muss?**  
A: Durchlaufen Sie jede Seite mit `device.getImagesBytes()` und schreiben Sie jedes Byte‑Array in eine separate PNG‑Datei.

**Q: Kann ich die PNG‑Qualität oder Farbtiefe ändern?**  
A: Ja, konfigurieren Sie `ImageSaveOptions` (z. B. `options.setCompressionLevel(9)`) bevor Sie `document.save(...)` aufrufen.

**Zuletzt aktualisiert:** 2026-12-14  
**Getestet mit:** Aspose.Page 24.12 für Java (neueste)  
**Autor:** Aspose

## Verwandte Tutorials

- [Wie man die Lizenz für Aspose.Page Java API setzt – Lizenzverwaltung](/page/java/license-management/)
- [PS zu PNG konvertieren mit Aspose.Page Java API](/page/java/postscript-conversion/to-image/)
- [EPS skalieren mit Aspose.Page – Java EPS‑Manipulation](/page/java/manipulation-eps/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}