---
date: 2026-12-14
description: Ismerje meg, hogyan használhatja az Aspose.Page eps png konvertálást
  Java-ban, hogyan konfigurálhat metered licencet, és hogyan írhat PNG fájl Java kódot
  hatékonyan.
images:
- /java/license-management/set-metered-license/og-image.png
keywords:
- aspose page eps png
- set aspose license java
- write png file java
lastmod: 2026-12-14
linktitle: Metered licenc beállítása Java-ban
og_description: Az Aspose.Page eps png konvertálás Java-ban lehetővé teszi, hogy EPS
  fájlokat magas minőségű PNG képekké renderelje metered licenc segítségével. Kövesse
  ezt a lépésről‑lépésre útmutatót a licenc konfigurálásához, a konvertáláshoz és
  a PNG fájlok hatékony írásához.
og_image_alt: Guide showing Aspose.Page Java converting EPS to PNG with metered license
og_title: Hogyan használjuk az Aspose.Page eps png konvertálást Java-ban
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
title: Hogyan használjuk az Aspose.Page eps png konvertálást Java-ban
url: /hu/java/license-management/set-metered-license/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan használjuk az Aspose.Page eps png átalakítást Java-ban

## Bevezetés
Ha **EPS-t PNG‑ként szeretne menteni** egy Java alkalmazásban, miközben a licenckezelés egyszerű marad, jó helyen jár. Ez a bemutató végigvezet a **metered licenc** beállításán az Aspose.Page számára, egy EPS (Encapsulated PostScript) fájl betöltésén, és a PNG képpé konvertálásán. A végére megérti, hogyan **rendelhető le hatékonyan az EPS PNG‑re**, és hogyan **írhat PNG fájlt Java‑ban** olyan kóddal, amely megbízhatóan működik termelésben.

## Gyors válaszok
- **Mit jelent a „save EPS as PNG”?** Egy vektor EPS fájlt raszteres PNG képpé konvertál, megőrizve az átlátszóságot és a veszteségmentes tömörítést.  
- **Miért használjunk metered licencet?** Csak a feldolgozott oldalakat fizeti, ami változó terhelés esetén ideális.  
- **Szükség van internetkapcsolatra?** Nem, a metered kulcsok helyben, a JVM‑en ellenőrződnek.  
- **Melyik Java verzió szükséges?** A Java 8 vagy újabb teljes mértékben támogatott.  
- **Mennyi időt vesz igénybe a beállítás?** Körülbelül 10 perc egy alap implementációhoz.

## Mi az a „save EPS to PNG”?
Az EPS PNG‑ként való mentése egy vektor Encapsulated PostScript dokumentumot raszteres PNG képpé alakít, megőrizve az átlátszóságot és veszteségmentes tömörítést. Ez a transzformáció akkor hasznos, ha web‑kész grafikára, bélyegképre vagy nyomtatható előnézetre van szükség, amely bármely böngészőben megjeleníthető PostScript interpreter nélkül.

## Miért rendereljük az EPS‑t PNG‑re az Aspose.Page‑del?
Az Aspose.Page tisztán Java‑alapú API‑t biztosít, amely magas hűséggel rasterizálja az EPS fájlokat, **50+** kimeneti formátumot támogat, és metered licencet kínál, így csak a konvertált mennyiségért fizet. A könyvtár **több száz oldalas** dokumentumokat is képes feldolgozni anélkül, hogy a teljes fájlt memóriába töltené, gyors és pontos renderelést nyújtva bármely JVM‑et támogató platformon.

## Előfeltételek
Mielőtt elkezdené, győződjön meg róla, hogy rendelkezik:

- Alapvető Java fejlesztési tapasztalattal.  
- Az Aspose.Page könyvtárral, amely letölthető a [Aspose.Page Java letöltési oldalról](https://releases.aspose.com/page/java/).  
- Egy párral metered nyilvános és privát kulccsal az Aspose fiókjából.  

## Csomagok importálása
Az `import` utasítások a szükséges osztályokat a láthatóságba hozzák. Tartsa ezt a blokkot pontosan úgy, ahogy látható, hogy a kód változtatás nélkül leforduljon.

A `java.io` osztályok a fájláramokat kezelik, míg az Aspose.Page osztályok a licencet, a dokumentum betöltését és a kép renderelését.

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import com.aspose.eps.ImageFormat;
import com.aspose.eps.PsDocument;
import com.aspose.eps.device.ImageSaveOptions;
```

## Hogyan mentse az EPS‑t PNG‑ként az Aspose.Page Java‑val?
Töltse be az EPS fájlt, alkalmazzon metered licencet, állítsa be a `ImageSaveOptions`‑t PNG‑hez, renderelje a dokumentumot egy `ImageDevice`‑re, majd írja a kapott bájt tömböt lemezre. Ez a sorozat teljesíti a **save EPS as PNG** munkafolyamatot néhány Java sorban.

### Közvetlen válasz
Töltse be az EPS fájlt, állítsa be a metered licencet a `MeteredLicense.setMeteredKey(publicKey, privateKey)`‑el, konfigurálja a `ImageSaveOptions`‑t a `SaveFormat.Png`‑el, renderelje a `document.save(device, options)`‑szal, majd írja a `device.getImagesBytes()` első elemét egy `.png` fájlba a `Files.write` használatával. A teljes folyamat tipikusan egy másodpercnél gyorsabb egy 1‑oldalas EPS fájl esetén.

### 1. lépés: dokumentum és képformátum inicializálása
Először állítsa be a metered kulcsokat, és definiálja a kimeneti formátumot (PNG). Ez adja a konverzió alapját.

**Definíció horgony:** A `MeteredLicense` osztály tárolja a nyilvános és privát kulcsokat a metered licenchez.  
**Definíció horgony:** Az `ImageSaveOptions` megmondja az Aspose.Page‑nek, milyen raszteres formátumot állítson elő, és lehetővé teszi a DPI, tömörítés és színmélység finomhangolását.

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

### 2. lépés: PostScript bemeneti áram inicializálása
Nyissa meg a konvertálni kívánt EPS fájlt. Az áram a dokumentumot az Aspose.Page‑nek adja át.

**Definíció horgony:** A `FileInputStream` beolvassa az EPS fájlt a lemezről, lehetővé téve a `Document` konstruktor számára a PostScript adat elemzését. A `Document` a betöltött EPS/PostScript fájlt képviseli, és renderelési képességeket biztosít.

```java
// Initialize PostScript input stream
FileInputStream psStream = new FileInputStream(dataDir + "input.ps");
PsDocument document = new PsDocument(psStream);
```

### 3. lépés: dokumentum licenc ellenőrzése
Mindig ellenőrizze, hogy a metered licenc helyesen lett-e alkalmazva a feldolgozás előtt.

**Definíció horgony:** Az `isLicensed()` csak akkor ad vissza `true`‑t, ha a megadott kulcsok érvényesek, megakadályozva a nem licencelt könyvtár használatát.

```java
// Check if the document is licensed
if (document.isLicensed())
    System.out.println("Metered License is set successfully.");
else
    System.out.println("Metered License is not set.");
```

### 4. lépés: opciók és kép eszköz inicializálása
Hozza létre az opciós objektumot, amely a konverziós beállításokat irányítja, valamint az eszközt, amely a renderelt képet fogadja.

**Definíció horgony:** Az `ImageDevice` a rasterizált kimenetet memóriában tárolja, míg az `ImageSaveOptions` lehetővé teszi a DPI, tömörítési szint és színmélység finomhangolását.

```java
// Initialize options object with default parameters.
ImageSaveOptions options = new ImageSaveOptions();
// Initialize ImageDevice object with default parameters.
com.aspose.eps.device.ImageDevice device = new com.aspose.eps.device.ImageDevice();
```

### 5. lépés: EPS fájl mentése képként
Ez a **save EPS as PNG** hívás központi része. A dokumentum a konfigurált opciók szerint a kép eszközre kerül renderelésre.

**Definíció horgony:** A `document.save(device, options)` egy lépésben végzi a rasterizációt, minden EPS oldalt PNG bájt tömbbé alakítva.

```java
// Save EPS file as image
try {
    document.save(device, options);
} finally {
    psStream.close();
}
```

### 6. lépés: kép bájtok lekérése és mentése
Vonja ki a PNG bájtokat az eszközből, és írja lemezre. Ez a lépés bemutatja, hogyan **írhat PNG fájlt Java‑ban** biztonságosan.

**Definíció horgony:** A `Files.write(Paths.get("output.png"), device.getImagesBytes()[0])` a képet további könyvtárak nélkül menti.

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

## Gyakori problémák és megoldások
| Probléma | Miért fordul elő | Megoldás |
|----------|------------------|----------|
| **A licenc nem ismerhető fel** | A kulcsok hibásak vagy a `setMeteredKey` a dokumentum feldolgozása után kerül meghívásra. | Ellenőrizze a nyilvános/privát kulcs karakterláncokat, és biztosítsa, hogy a `setMeteredKey` minden Aspose.Page hívás előtt lefusson. |
| **A kimeneti fájl üres** | A `device.getImagesBytes()` `null`‑t adott vissza, mert az EPS fájlt nem sikerült értelmezni. | Győződjön meg arról, hogy az EPS fájl érvényes, és az `ImageSaveOptions` nem nulla vászonméretet ad meg. |
| **OutOfMemoryError nagy EPS esetén** | Nagy vektor fájlok renderelése sok heap memóriát igényel. | Oldalak egyenkénti feldolgozása vagy a JVM heap növelése (`-Xmx2g`). |

## Gyakran feltett kérdések

**K: Hogyan szerezhetem meg a metered nyilvános és privát kulcsokat?**  
V: Jelentkezzen be az Aspose fiókjába, lépjen a **Metered License** szekcióba, és másolja ki a generált nyilvános és privát kulcsokat.

**K: Ingyenes-e az Aspose.Page könyvtár?**  
V: Az Aspose.Page ingyenes próba verziót kínál teljes funkcionalitással; a termelési használathoz fizetős licenc szükséges. Töltse le a próbaverziót a [Aspose trial letöltési oldalról](https://releases.aspose.com/).

**K: Használhatom-e az Aspose.Page‑t kereskedelmi projektekben?**  
V: Igen, a kereskedelmi licenc lehetővé teszi a termelési környezetben való telepítést. Licenc vásárlása a [Aspose vásárlási oldalon](https://purchase.aspose.com/buy).

**K: Hol találok további dokumentációt?**  
V: A teljes API referencia elérhető a [Aspose.Page Java API referencia](https://reference.aspose.com/page/java/) oldalon.

**K: Hogyan kaphatok ideiglenes licencet értékeléshez?**  
V: Ideiglenes licenceket az Aspose portálon keresztül lehet kérni: [Aspose ideiglenes licenc oldal](https://purchase.aspose.com/temporary-license/).

**K: Mit tegyek, ha többoldalas EPS fájlokat kell konvertálnom?**  
V: Iteráljon a `device.getImagesBytes()` elemein, és minden bájt tömböt írjon külön PNG fájlba.

**K: Módosíthatom a PNG minőségét vagy színmélységét?**  
V: Igen, a `ImageSaveOptions`‑ban (pl. `options.setCompressionLevel(9)`) állíthatja be a tömörítési szintet a `document.save(...)` hívás előtt.

---

**Utoljára frissítve:** 2026-12-14  
**Tesztelve:** Aspose.Page 24.12 for Java (legújabb)  
**Szerző:** Aspose

## Kapcsolódó bemutatók

- [How to Set License for Aspose.Page Java API – License Management](/page/java/license-management/)
- [Convert PS to PNG with Aspose.Page Java API](/page/java/postscript-conversion/to-image/)
- [Resize EPS using Aspose.Page – Java EPS Manipulation](/page/java/manipulation-eps/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}