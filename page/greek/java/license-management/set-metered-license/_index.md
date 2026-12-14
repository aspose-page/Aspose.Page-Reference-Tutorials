---
date: 2026-12-14
description: Μάθετε πώς να χρησιμοποιήσετε τη μετατροπή Aspose.Page eps png σε Java,
  να ρυθμίσετε μια metered license και να γράψετε κώδικα Java για αρχεία PNG αποδοτικά.
images:
- /java/license-management/set-metered-license/og-image.png
keywords:
- aspose page eps png
- set aspose license java
- write png file java
lastmod: 2026-12-14
linktitle: Ορισμός metered license σε Java
og_description: Η μετατροπή Aspose.Page eps png σε Java σας επιτρέπει να αποδίδετε
  αρχεία EPS σε εικόνες PNG υψηλής ποιότητας με μια metered license. Ακολουθήστε αυτόν
  τον οδηγό βήμα‑βήμα για να ρυθμίσετε την άδεια, να μετατρέψετε και να γράψετε αρχεία
  PNG αποδοτικά.
og_image_alt: Guide showing Aspose.Page Java converting EPS to PNG with metered license
og_title: Πώς να χρησιμοποιήσετε τη μετατροπή Aspose.Page eps png σε Java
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
title: Πώς να χρησιμοποιήσετε τη μετατροπή Aspose.Page eps png σε Java
url: /el/java/license-management/set-metered-license/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να χρησιμοποιήσετε τη μετατροπή Aspose.Page eps σε png σε Java

## Εισαγωγή
Αν χρειάζεστε **αποθήκευση EPS ως PNG** σε μια εφαρμογή Java ενώ διατηρείτε την άδεια απλή, βρίσκεστε στο σωστό μέρος. Αυτό το tutorial σας καθοδηγεί στη διαμόρφωση μιας **μετρημένης άδειας** για το Aspose.Page, τη φόρτωση ενός αρχείου EPS (Encapsulated PostScript) και τη μετατροπή του σε εικόνα PNG. Στο τέλος θα κατανοήσετε πώς να **αποδώσετε EPS σε PNG αποδοτικά** και πώς να **γράψετε κώδικα Java για αρχείο PNG** που λειτουργεί αξιόπιστα σε παραγωγή.

## Γρήγορες απαντήσεις
- **Τι σημαίνει “αποθήκευση EPS ως PNG”;** Μετατρέπει ένα διανυσματικό αρχείο EPS σε μια ραστική εικόνα PNG, διατηρώντας τη διαφάνεια και τη μη απώλεια συμπίεσης.  
- **Γιατί να χρησιμοποιήσω μετρημένη άδεια;** Πληρώνετε μόνο για τις σελίδες που επεξεργάζεστε, κάτι ιδανικό για μεταβλητά φορτία εργασίας.  
- **Χρειάζομαι σύνδεση στο διαδίκτυο;** Όχι, τα μετρημένα κλειδιά επικυρώνονται τοπικά στη JVM.  
- **Ποια έκδοση της Java απαιτείται;** Η Java 8 ή νεότερη υποστηρίζεται πλήρως.  
- **Πόσο διαρκεί η εγκατάσταση;** Περίπου 10 λεπτά για μια βασική υλοποίηση.

## Τι είναι η “αποθήκευση EPS σε PNG”;
Η αποθήκευση EPS ως PNG μετατρέπει ένα διανυσματικό έγγραφο Encapsulated PostScript σε μια ραστική εικόνα PNG, διατηρώντας τη διαφάνεια και προσφέροντας μη απώλεια συμπίεσης. Αυτή η μετατροπή είναι χρήσιμη όταν χρειάζεστε γραφικά έτοιμα για το web, μικρογραφίες ή προεπισκοπήσεις εκτυπώσιμες που μπορούν να εμφανιστούν σε οποιονδήποτε περιηγητή χωρίς να απαιτείται ερμηνευτής PostScript.

## Γιατί να αποδίδουμε EPS σε PNG με Aspose.Page;
Το Aspose.Page παρέχει ένα καθαρό API Java που ραστοποιεί αρχεία EPS με υψηλή πιστότητα, υποστηρίζει **πάνω από 50** μορφές εξόδου και προσφέρει μετρημένη άδεια ώστε να πληρώνετε μόνο για ό,τι μετατρέπετε. Η βιβλιοθήκη μπορεί να επεξεργαστεί **έγγραφα με εκατοντάδες σελίδες** χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη, παρέχοντας γρήγορη, ακριβή απόδοση σε οποιαδήποτε πλατφόρμα που υποστηρίζει τη JVM.

## Προαπαιτούμενα
Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

- Βασική εμπειρία ανάπτυξης Java.  
- Τη βιβλιοθήκη Aspose.Page που έχετε κατεβάσει από τη [σελίδα λήψης Aspose.Page Java](https://releases.aspose.com/page/java/).  
- Ένα ζεύγος μετρημένων δημόσιων και ιδιωτικών κλειδιών από τον λογαριασμό σας στο Aspose.  

## Εισαγωγή πακέτων
Οι δηλώσεις `import` φέρνουν τις απαιτούμενες κλάσεις στο πεδίο εφαρμογής. Διατηρήστε αυτό το μπλοκ ακριβώς όπως φαίνεται ώστε ο κώδικας να μεταγλωττιστεί χωρίς αλλαγές.

Οι κλάσεις `java.io` διαχειρίζονται τα ρεύματα αρχείων, ενώ οι κλάσεις Aspose.Page διαχειρίζονται την άδεια, τη φόρτωση εγγράφου και την απόδοση εικόνας.

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import com.aspose.eps.ImageFormat;
import com.aspose.eps.PsDocument;
import com.aspose.eps.device.ImageSaveOptions;
```

## Πώς να αποθηκεύσετε EPS ως PNG χρησιμοποιώντας Aspose.Page Java;
Φορτώστε το αρχείο EPS, εφαρμόστε μια μετρημένη άδεια, διαμορφώστε `ImageSaveOptions` για PNG, αποδώστε το έγγραφο σε ένα `ImageDevice` και, τέλος, γράψτε τον παραγόμενο πίνακα byte στο δίσκο. Αυτή η ακολουθία ολοκληρώνει τη **αποθήκευση EPS ως PNG** σε λίγες μόνο γραμμές κώδικα Java.

### Άμεση απάντηση
Φορτώστε το αρχείο EPS, ορίστε τη μετρημένη άδεια μέσω `MeteredLicense.setMeteredKey(publicKey, privateKey)`, διαμορφώστε `ImageSaveOptions` με `SaveFormat.Png`, αποδώστε με `document.save(device, options)`, στη συνέχεια γράψτε το πρώτο στοιχείο του `device.getImagesBytes()` σε αρχείο `.png` χρησιμοποιώντας `Files.write`. Η ολόκληρη διαδικασία εκτελείται κάτω από ένα δευτερόλεπτο για τυπικά αρχεία EPS μίας σελίδας.

### Βήμα 1: αρχικοποίηση εγγράφου και μορφής εικόνας
Πρώτα, ορίστε τα μετρημένα κλειδιά και καθορίστε τη μορφή εξόδου (PNG). Αυτό δημιουργεί τη βάση για τη μετατροπή.

**Άγκυρα ορισμού:** Η κλάση `MeteredLicense` αποθηκεύει τα δημόσια και ιδιωτικά κλειδιά σας για τη μετρημένη άδεια.  
**Άγκυρα ορισμού:** Το `ImageSaveOptions` λέει στο Aspose.Page ποια ραστική μορφή να παραγάγει και σας επιτρέπει να ρυθμίσετε DPI, συμπίεση και βάθος χρώματος.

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

### Βήμα 2: αρχικοποίηση ροής εισόδου PostScript
Ανοίξτε το αρχείο EPS που θέλετε να μετατρέψετε. Η ροή τροφοδοτεί το έγγραφο στο Aspose.Page.

**Άγκυρα ορισμού:** Το `FileInputStream` διαβάζει το αρχείο EPS από το δίσκο, επιτρέποντας στον κατασκευαστή `Document` να αναλύσει τα δεδομένα PostScript. Το `Document` αντιπροσωπεύει το φορτωμένο αρχείο EPS/PostScript και παρέχει δυνατότητες απόδοσης.

```java
// Initialize PostScript input stream
FileInputStream psStream = new FileInputStream(dataDir + "input.ps");
PsDocument document = new PsDocument(psStream);
```

### Βήμα 3: έλεγχος άδειας εγγράφου
Πάντα επαληθεύετε ότι η μετρημένη άδεια εφαρμόστηκε σωστά πριν από την επεξεργασία.

**Άγκυρα ορισμού:** Η μέθοδος `isLicensed()` επιστρέφει `true` μόνο όταν τα παρεχόμενα κλειδιά είναι έγκυρα, αποτρέποντας τυχαία χρήση μη αδειοδοτημένης βιβλιοθήκης.

```java
// Check if the document is licensed
if (document.isLicensed())
    System.out.println("Metered License is set successfully.");
else
    System.out.println("Metered License is not set.");
```

### Βήμα 4: αρχικοποίηση επιλογών και συσκευής εικόνας
Δημιουργήστε το αντικείμενο επιλογών που ελέγχει τις ρυθμίσεις μετατροπής και τη συσκευή που θα λάβει την αποδοθείσα εικόνα.

**Άγκυρα ορισμού:** Το `ImageDevice` συλλαμβάνει την ραστοποιημένη έξοδο στη μνήμη, ενώ το `ImageSaveOptions` σας επιτρέπει να ρυθμίσετε DPI, επίπεδο συμπίεσης και βάθος χρώματος.

```java
// Initialize options object with default parameters.
ImageSaveOptions options = new ImageSaveOptions();
// Initialize ImageDevice object with default parameters.
com.aspose.eps.device.ImageDevice device = new com.aspose.eps.device.ImageDevice();
```

### Βήμα 5: αποθήκευση αρχείου EPS ως εικόνα
Αυτή είναι η βασική κλήση **αποθήκευσης EPS ως PNG**. Το έγγραφο αποδίδεται στη συσκευή εικόνας χρησιμοποιώντας τις ρυθμίσεις που διαμορφώσαμε.

**Άγκυρα ορισμού:** Η μέθοδος `document.save(device, options)` εκτελεί τη ραστοποίηση σε ένα βήμα, μετατρέποντας κάθε σελίδα του EPS σε πίνακα byte PNG.

```java
// Save EPS file as image
try {
    document.save(device, options);
} finally {
    psStream.close();
}
```

### Βήμα 6: λήψη και αποθήκευση byte εικόνας
Αποκτήστε τα byte PNG από τη συσκευή και γράψτε τα σε αρχείο στο δίσκο. Αυτό το βήμα δείχνει πώς να **γράψετε αρχείο PNG σε Java** με ασφάλεια.

**Άγκυρα ορισμού:** Η εντολή `Files.write(Paths.get("output.png"), device.getImagesBytes()[0])` αποθηκεύει την εικόνα χωρίς πρόσθετες βιβλιοθήκες.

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

## Συνηθισμένα προβλήματα και λύσεις
| Πρόβλημα | Γιατί συμβαίνει | Διόρθωση |
|----------|------------------|----------|
| **Η άδεια δεν αναγνωρίζεται** | Τα κλειδιά είναι λανθασμένα ή η `setMeteredKey` καλείται μετά την επεξεργασία του εγγράφου. | Ελέγξτε ξανά τις συμβολοσειρές δημόσιου/ιδιωτικού κλειδιού και βεβαιωθείτε ότι η `setMeteredKey` εκτελείται πριν από οποιεσδήποτε κλήσεις Aspose.Page. |
| **Το αρχείο εξόδου είναι κενό** | Η `device.getImagesBytes()` επέστρεψε `null` επειδή το αρχείο EPS δεν μπόρεσε να αναλυθεί. | Επαληθεύστε ότι το αρχείο EPS είναι έγκυρο και ότι το `ImageSaveOptions` ορίζει μη μηδενικό μέγεθος καμβά. |
| **OutOfMemoryError σε μεγάλα EPS** | Η απόδοση μεγάλων διανυσματικών αρχείων καταναλώνει πολύ μνήμη heap. | Επεξεργαστείτε τις σελίδες μία‑μια ή αυξήστε τη μνήμη heap της JVM (`-Xmx2g`). |

## Συχνές ερωτήσεις

**Ε: Πώς να αποκτήσω δημόσια και ιδιωτικά κλειδιά μετρημένης άδειας;**  
Α: Συνδεθείτε στον λογαριασμό σας στο Aspose, μεταβείτε στην ενότητα **Metered License** και αντιγράψτε τα παραγόμενα δημόσια και ιδιωτικά κλειδιά.

**Ε: Η βιβλιοθήκη Aspose.Page είναι δωρεάν;**  
Α: Το Aspose.Page προσφέρει δωρεάν δοκιμή με πλήρη λειτουργικότητα· η παραγωγική χρήση απαιτεί πληρωμένη άδεια. Κατεβάστε τη δοκιμή από τη [σελίδα δοκιμής Aspose](https://releases.aspose.com/).

**Ε: Μπορώ να χρησιμοποιήσω το Aspose.Page σε εμπορικά έργα;**  
Α: Ναι, μια εμπορική άδεια επιτρέπει την ανάπτυξη σε περιβάλλον παραγωγής. Αγοράστε άδεια από τη [σελίδα αγοράς Aspose](https://purchase.aspose.com/buy).

**Ε: Πού μπορώ να βρω πρόσθετη τεκμηρίωση;**  
Α: Η πλήρης αναφορά API είναι διαθέσιμη στη [αναφορά API Aspose.Page Java](https://reference.aspose.com/page/java/).

**Ε: Πώς μπορώ να λάβω προσωρινή άδεια για αξιολόγηση;**  
Α: Οι προσωρινές άδειες παρέχονται μέσω της πύλης Aspose στη [σελίδα προσωρινής άδειας Aspose](https://purchase.aspose.com/temporary-license/).

**Ε: Τι κάνω αν χρειαστεί να μετατρέψω αρχεία EPS πολλαπλών σελίδων;**  
Α: Επανάληψη μέσω κάθε σελίδας χρησιμοποιώντας `device.getImagesBytes()` και αποθήκευση κάθε πίνακα byte σε ξεχωριστό αρχείο PNG.

**Ε: Μπορώ να αλλάξω την ποιότητα ή το βάθος χρώματος του PNG;**  
Α: Ναι, διαμορφώστε το `ImageSaveOptions` (π.χ., `options.setCompressionLevel(9)`) πριν καλέσετε `document.save(...)`.

---

**Τελευταία ενημέρωση:** 2026-12-14  
**Δοκιμάστηκε με:** Aspose.Page 24.12 για Java (τελευταία έκδοση)  
**Συγγραφέας:** Aspose

## Σχετικά tutorials

- [Πώς να ορίσετε άδεια για το Aspose.Page Java API – Διαχείριση Άδειας](/page/java/license-management/)
- [Μετατροπή PS σε PNG με Aspose.Page Java API](/page/java/postscript-conversion/to-image/)
- [Αλλαγή μεγέθους EPS χρησιμοποιώντας Aspose.Page – Java EPS Manipulation](/page/java/manipulation-eps/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}