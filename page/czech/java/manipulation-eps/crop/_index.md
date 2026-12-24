---
date: 2026-12-24
description: Naučte se, jak snížit velikost souboru EPS ořezáním souborů EPS v Javě
  pomocí Aspose.Page – podrobný návod, který ukazuje, jak oříznout EPS, oříznout obrázek
  EPS a oříznout soubor EPS.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- how to crop eps
- crop eps image
- how to trim eps
lastmod: 2026-12-24
linktitle: Oříznout soubor EPS v Javě
og_description: Naučte se, jak snížit velikost souboru EPS ořezáním souborů EPS v
  Javě pomocí Aspose.Page – rychlý návod s kódem a tipy, který ukazuje, jak oříznout
  EPS, oříznout obrázek EPS a oříznout soubor EPS.
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: Jak snížit velikost souboru EPS ořezáním souborů EPS v Javě
schemas:
- author: Aspose
  dateModified: '2026-12-24'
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
title: Jak oříznout soubory EPS v Javě pro snížení velikosti souboru EPS
url: /cs/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak oříznout soubory EPS v Javě a snížit velikost souboru EPS

## Úvod
Pokud potřebujete **ořezávat EPS** soubory programově v aplikaci Java a chcete **snížit velikost souboru EPS**, jste na správném místě. V tomto tutoriálu projdeme celý proces ořezávání obrázku EPS pomocí výkonné knihovny Aspose.Page pro Java. Na konci průvodce pochopíte, proč je ořezávání EPS důležité, uvidíte přesný kód, který potřebujete, a budete připraveni integrovat řešení do vlastních projektů.

## Rychlé odpovědi
- **Jaká knihovna provádí ořezávání EPS v Javě?** Aspose.Page for Java.  
- **Jak dlouho trvá implementace základního ořezu?** Přibližně 5‑10 minut.  
- **Potřebuji licenci pro vývoj?** Bezplatná zkušební verze stačí pro hodnocení; pro produkci je vyžadována komerční licence.  
- **Které verze Javy jsou podporovány?** Java 8 a novější.  
- **Mohu definovat libovolný vlastní ohraničující rámeček?** Ano – zadáte souřadnice, které potřebujete.

## Co je ořezávání EPS a proč ho používat?
Ořezávání EPS vytváří nový ohraničující rámeček, který určuje viditelnou oblast souboru EPS. Odstraněním nežádoucího bílého prostoru okamžitě snížíte počet bajtů souboru a usnadníte následné zpracování rozvržení. Operace nemění původní vektorová data; pouze omezuje, co se vykresluje, což je bezpečný způsob, jak **snížit velikost souboru EPS** bez ztráty kvality.

## Proč ořezávat soubory EPS?
Ořezávání souborů EPS vám umožní **zmenšit velikost souboru až o 30 %**, odstranit nadbytečné okraje a standardizovat grafiku pro dávkové zpracování. Také to urychluje vykreslování na zařízeních s nízkým výkonem, protože se musí parsovat méně dat. V rozsáhlých scénářích generování dokumentů může tato úspora představovat několik gigabajtů u tisíců aktiv.

## Předpoklady
Než se pustíme do kódu, ujistěte se, že máte:

- **Aspose.Page for Java** knihovnu nainstalovanou – stáhněte ji z oficiální stránky [Aspose.Page for Java release page](https://releases.aspose.com/page/java/).  
- **Java Development Kit (JDK)** 8 nebo novější nainstalovaný na vašem počítači.  
- **Složku** pro uložení vstupního EPS (`input.eps`) a výsledného oříznutého souboru (`output_crop.eps`).

## Import balíčků
Nejprve importujte potřebné třídy Javy. Tento úryvek zůstává přesně stejný jako v originálním tutoriálu:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## Jak oříznout obrázek EPS v Javě
Načtěte svůj zdrojový EPS, definujte nový ohraničující rámeček a zavolejte API pro ořezávání – celá operace je dokončena v pěti stručných krocích. Ořez můžete provést pouhými několika voláními metod a knihovna za vás provede všechny nízkoúrovňové výpočty souřadnic, takže nemusíte ručně manipulovat se syntaxí EPS.

### Krok 1: nastavit adresář dokumentu a vstupní stream
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
Zde ukazujeme kód na složku, která obsahuje náš zdrojový EPS soubor, a otevíráme stream pro jeho čtení.

### Krok 2: inicializovat objekt PsDocument
Třída `PsDocument` je vrcholový objekt Aspose.Page, který představuje jeden EPS soubor v paměti. Po vytvoření instance všechny operace čtení a zápisu probíhají přes tento objekt.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
Objekt vám poskytuje přístup k původnímu ohraničujícímu rámečku a dalším metadatům.

### Krok 3: extrahovat počáteční ohraničující rámeček
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
Extrahování původního ohraničujícího rámečku vám dává souřadnice aktuální viditelné oblasti – užitečné pro rozhodnutí, kolik je potřeba oříznout.

### Krok 4: vytvořit výstupní stream
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
Otevřeme stream, do kterého bude oříznutý EPS zapsán.

### Krok 5: definovat nový ohraničující rámeček a oříznout
Metoda `cropEps` ořízne dokument na nový ohraničující rámeček a zapíše výsledek do výstupního streamu.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
Zadejte čtyři souřadnice (dolní‑levé x, dolní‑levé y, pravé‑horní x, pravé‑horní y), které definují oblast, kterou chcete zachovat. Metoda provede ořez a zapíše výsledek do `output_crop.eps`.

## Časté problémy a řešení
- **Nesprávné souřadnice:** EPS používá body (1/72 palce). Pokud ořez vypadá nesprávně, zkontrolujte převod jednotek.  
- **Chyby „soubor nenalezen“:** Ujistěte se, že `dataDir` končí správným oddělovačem cesty (`/` nebo `\`).  
- **Výjimky licence:** Spuštění kódu bez platné licence může do výstupu přidat vodoznak. Aplikujte dočasnou nebo trvalou licenci před nasazením do produkce.  
- **Zpracování velkých souborů:** Aspose.Page dokáže zpracovat EPS soubory větší než 200 MB bez načítání celého dokumentu do paměti, což pomáhá udržet nízkou spotřebu paměti během dávkových úloh.

## Často kladené otázky

**Q: Je Aspose.Page kompatibilní s Java 8?**  
A: Ano, Aspose.Page funguje s Java 8 a jakoukoliv novější verzí.

**Q: Mohu používat Aspose.Page pro komerční projekty?**  
A: Rozhodně. Pro nasazení do produkce je vyžadována komerční licence. Licenci můžete získat na [Aspose purchase page](https://purchase.aspose.com/buy).

**Q: Kde najdu další zdroje a podporu komunity?**  
A: Navštivte oficiální [Aspose.Page forum](https://forum.aspose.com/c/page/39) pro diskuse, ukázky kódu a tipy na řešení problémů.

**Q: Je k dispozici bezplatná zkušební verze pro testování?**  
A: Ano, můžete si stáhnout bezplatnou zkušební verzi Aspose.Page ze stránky vydání [Aspose.Page releases page](https://releases.aspose.com/).

**Q: Jak získám dočasnou licenci pro krátkodobé hodnocení?**  
A: Dočasnou licenci lze požádat na portálu licencí [temporary license request page](https://purchase.aspose.com/temporary-license/).

## Závěr
Nyní víte, **jak ořezávat EPS** soubory v Javě pomocí Aspose.Page k **snížení velikosti souboru EPS**. Definováním vlastního ohraničujícího rámečku a voláním `cropEps` můžete odstranit nežádoucí okraje nebo izolovat konkrétní části EPS grafiky pomocí několika řádků kódu. Začleňte tento úryvek do svých větších pipeline pro zpracování dokumentů a automatizujte manipulaci s EPS, **ořezávejte EPS obrázky** a **zkracujte obsah EPS** efektivně.

---

**Poslední aktualizace:** 2026-12-24  
**Testováno s:** Aspose.Page for Java 24.11  
**Autor:** Aspose

## Související tutoriály

- [Jak změnit velikost souborů EPS v Javě s Aspose.Page](/page/java/manipulation-eps/resize/)
- [Převést EPS na PNG s Aspose.Page Java (Měřená licence)](/page/java/license-management/set-metered-license/)
- [Aspose Page Java tutoriál – Přidat XMP metadata do souborů EPS](/page/java/xmp-metadata-manipulation/add-metadata/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}