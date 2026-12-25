---
date: 2026-12-25
description: Aspose.Page kullanarak Java'da EPS dosyalarını kırparak EPS dosya boyutunu
  nasıl azaltacağınızı öğrenin – adım adım bir rehber, eps kırpma, eps görüntüsü kırpma
  ve eps dosyasını temizleme yöntemlerini gösterir.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- how to crop eps
- Aspose.Page Java
- eps cropping java
lastmod: 2026-12-25
linktitle: Java'da EPS Dosyasını Kırp
og_description: Aspose.Page kullanarak Java'da EPS dosyalarını kırparak EPS dosya
  boyutunu nasıl azaltacağınızı öğrenin – kod ve ipuçları içeren hızlı bir rehber,
  grafiklerinizi temizlemenize ve dosya boyutunu verimli bir şekilde küçültmenize
  yardımcı olur.
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: Java'da EPS dosyalarını kırparak EPS dosya boyutunu azaltma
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
title: Java'da EPS dosyalarını kırparak EPS dosya boyutunu azaltma
url: /tr/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java'da EPS dosyalarını kırparak EPS dosya boyutunu azaltma

## Giriş
Java uygulamasında EPS dosyalarını programlı olarak **crop EPS** yapmak ve **reduce EPS file size** istiyorsanız, doğru yerdesiniz. Bu öğreticide, güçlü Aspose.Page for Java kütüphanesini kullanarak bir EPS görüntüsünü kırpma sürecinin tamamını adım adım göstereceğiz. Kılavuzun sonunda, EPS kırpmanın neden önemli olduğunu anlayacak, ihtiyacınız olan tam kodu görecek ve çözümü kendi projelerinize entegre etmeye hazır olacaksınız.

## Hızlı cevaplar
- **Java'da EPS kırpma işlemini hangi kütüphane yönetir?** Aspose.Page for Java.  
- **Temel bir kırpmanın uygulanması ne kadar sürer?** Approximately 5‑10 minutes.  
- **Geliştirme için lisansa ihtiyacım var mı?** A free trial works for evaluation; a commercial license is required for production.  
- **Hangi Java sürümleri destekleniyor?** Java 8 and newer.  
- **Herhangi bir özel sınırlama kutusu tanımlayabilir miyim?** Yes – you provide the coordinates you need.

## EPS kırpma nedir ve neden kullanılır?
EPS kırpma, EPS dosyasının görünen bölgesini tanımlayan yeni bir **bounding box** oluşturur. Gereksiz boşlukları temizlemenize, ihtiyacınız olan grafiği izole etmenize ve böylece **reduce EPS file size** sağlarken görsel içeriği bozulmadan tutmanıza olanak tanır. **Bounding box**'ı yeniden tanımlayarak, dosyayı şişirecek boş kenar boşluklarını eklemekten kaçınırsınız; bu da sonraki PDF'ler veya raporlar için daha kompakt ve daha hızlı render edilen dosyalar anlamına gelir.

## Neden EPS dosyalarını kırpmalıyız?
EPS dosyalarını kırpmak, **dosya boyutunu %30'a kadar azaltmanıza**, fazla kenar boşluklarını ortadan kaldırmanıza ve toplu işleme hatları için grafikleri standartlaştırmanıza yardımcı olur. Bu, tek bir PDF içinde onlarca EPS varlığını gömmeniz gerektiğinde veya her kilobaytın önemli olduğu düşük güçlü cihazlara grafik teslim ettiğinizde özellikle değerlidir. Azaltma aynı zamanda ağ aktarımını hızlandırır ve genel belge yükleme sürelerini iyileştirir.

## Önkoşullar
- **Aspose.Page for Java** kütüphanesi yüklü – resmi sayfadan [Aspose.Page for Java release page](https://releases.aspose.com/page/java/) veya ana [Aspose.Page releases page](https://releases.aspose.com/) indirilebilir.  
- **Java Development Kit (JDK)** 8 veya daha yeni bir sürüm makinenize kurulu.  
- **Bir klasör**, giriş EPS dosyanızı (`input.eps`) ve ortaya çıkan kırpılmış dosyayı (`output_crop.eps`) saklamak için.

## Paketleri içe aktar
First, import the necessary Java classes. This snippet stays exactly the same as in the original tutorial:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## Java'da EPS görüntüsünü nasıl kırparız
Load your source EPS, define a new bounding box, and call the cropping API – the whole operation is completed in five concise steps.

### Adım 1: belge dizinini ve giriş akışını ayarla
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
Here we point the code to the folder that holds our source EPS file and open a stream for reading it.

### Adım 2: PsDocument nesnesini başlat
The `PsDocument` class represents an EPS file in memory, allowing you to read and modify its properties.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
The object gives you access to the original bounding box and other metadata.

### Adım 3: ilk sınırlama kutusunu çıkar
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
Extracting the original bounding box gives you the coordinates of the current visible area – handy for deciding how much you need to trim.

### Adım 4: çıktı akışı oluştur
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
We open a stream where the cropped EPS will be written.

### Adım 5: yeni sınırlama kutusunu tanımla ve kırp
The `cropEps` method trims the document to a new bounding box and writes the result to an output stream.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
Provide the four coordinates (lower‑left x, lower‑left y, upper‑right x, upper‑right y) that define the area you want to keep. The method performs the cropping and writes the result to `output_crop.eps`.

## Yaygın sorunlar ve çözümler
- **Yanlış koordinatlar:** EPS, nokta birimini (1/72 inç) kullanır. Kırpma hatalı görünüyorsa, birim dönüşümünü iki kez kontrol edin.  
- **Dosya bulunamadı hataları:** `dataDir`'in uygun yol ayırıcı (`/` veya `\`) ile bittiğinden emin olun.  
- **Lisans istisnaları:** Geçerli bir lisans olmadan kodu çalıştırmak çıktıya bir filigran ekleyebilir. Üretim kullanımından önce geçici veya kalıcı lisansınızı uygulayın.

## Sıkça Sorulan Sorular

**Q: Aspose.Page Java 8 ile uyumlu mu?**  
A: Yes, Aspose.Page works with Java 8 and any later version.

**Q: Aspose.Page'i ticari projelerde kullanabilir miyim?**  
A: Absolutely. A commercial license is required for production deployments. You can obtain one [Aspose purchase page](https://purchase.aspose.com/buy).

**Q: Ek kaynakları ve topluluk desteğini nerede bulabilirim?**  
A: Visit the official [Aspose.Page forum](https://forum.aspose.com/c/page/39) for discussions, code samples, and troubleshooting tips.

**Q: Test için ücretsiz deneme sürümü var mı?**  
A: Yes, you can download a free trial of Aspose.Page from the releases page [Aspose.Page releases page](https://releases.aspose.com/page/java/).

**Q: Kısa vadeli değerlendirme için geçici lisans nasıl alınır?**  
A: A temporary license can be requested from the licensing portal [temporary license request page](https://purchase.aspose.com/temporary-license/).

## Sonuç
You now know **how to crop EPS** files in Java using Aspose.Page to **reduce EPS file size**. By defining a custom bounding box and invoking `cropEps`, you can trim unwanted margins or isolate specific parts of an EPS graphic with just a few lines of code. Integrate this snippet into your larger document‑processing pipelines to automate EPS manipulation, **crop EPS image** assets, and **trim EPS file** content efficiently.

---

**Son Güncelleme:** 2026-12-25  
**Test Edilen:** Aspose.Page for Java 24.11  
**Yazar:** Aspose

## İlgili öğreticiler

- [Java'da Aspose.Page ile EPS Dosyalarını Yeniden Boyutlandırma](/page/java/manipulation-eps/resize/)
- [Aspose.Page Java ile EPS'yi PNG'ye Dönüştürme (Ölçülü Lisans)](/page/java/license-management/set-metered-license/)
- [Aspose Page Java Öğreticisi – EPS Dosyalarına XMP Meta Verisi Ekleme](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}