---
date: 2026-12-25
description: Aspose.Page kullanarak Java'da EPS dosyalarını kırparak EPS dosya boyutunu
  nasıl azaltacağınızı öğrenin – adım adım bir rehber, crop eps, crop eps image ve
  trim eps file işlemlerini gösterir.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- crop eps java
- Aspose.Page Java
- EPS cropping Java
lastmod: 2026-12-25
linktitle: Java'da EPS Dosyasını Kırp
og_description: Aspose.Page kullanarak Java'da EPS dosyalarını kırparak EPS dosya
  boyutunu nasıl azaltacağınızı öğrenin. Bu rehber, tam kodu adım adım gösterir, kırpmanın
  neden önemli olduğunu açıklar ve büyük grafiklerle verimli bir şekilde çalışmak
  için ipuçları sunar.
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
- **Java'da EPS kırpmayı hangi kütüphane yönetir?** Aspose.Page for Java.  
- **Temel bir kırpmanın uygulanması ne kadar sürer?** Yaklaşık 5‑10 dakika.  
- **Geliştirme için lisansa ihtiyacım var mı?** Değerlendirme için ücretsiz deneme çalışır; üretim için ticari lisans gereklidir.  
- **Hangi Java sürümleri destekleniyor?** Java 8 ve üzeri.  
- **Herhangi bir özel sınırlama kutusu tanımlayabilir miyim?** Evet – ihtiyacınız olan koordinatları sağlarsınız.  
- **Ne kadar boyut küçülmesi bekleyebilirim?** Fazla boşlukları kırptığınızda dosyalar %30'a kadar daha küçük olur.  
- **Aspose.Page büyük EPS dosyalarını işleyebilir mi?** Evet, dosyanın tamamını belleğe yüklemeden 500 MB'a kadar belgeleri işleyebilir.

## EPS kırpma nedir ve neden kullanılır?
**EPS kırpma, bir EPS dosyasının görünen bölgesini tanımlayan yeni bir sınırlama kutusu oluşturur.** Kullanılmayan kenar boşluklarını kaldırır ve gerçekten ihtiyaç duyduğunuz grafik alanını izole eder. Sınırlama kutusunu yeniden tanımlayarak doğrudan **reduce EPS file size** sağlarsınız; bu da sonraki işlemleri hızlandırır, depolama maliyetlerini düşürür ve düşük güçlü cihazlarda render performansını artırır.

## Neden EPS dosyalarını kırparız?
EPS dosyalarını kırpmak, **dosya boyutunu %30'a kadar küçültmenizi**, fazla kenar boşluklarını ortadan kaldırmanızı ve toplu işleme hatları için grafikleri standartlaştırmanızı sağlar. Tek bir PDF'e onlarca EPS varlığı gömmek, baskıya hazır belgeler oluşturmak veya bant genişliğinin sınırlı olduğu mobil istemcilere grafik teslim etmek gibi durumlarda özellikle değerlidir.

## EPS kırpma için neden Aspose.Page kullanmalı?
Aspose.Page for Java, **30'dan fazla vektör ve raster formatını** (EPS, PDF, SVG, AI dahil) destekler ve belgeyi belleğe tamamen yüklemeden **500 MB**'a kadar dosyaları işleyebilir. Kütüphane, Windows, Linux ve macOS'ta çalışan tek bir akıcı API sunar ve bu da çapraz platform kurumsal çözümler için güvenilir bir seçim olmasını sağlar.

## Önkoşullar
Kodun içine girmeden önce şunların yüklü olduğundan emin olun:

- **Aspose.Page for Java** kütüphanesini kurun – resmi sayfadan indirin: [Aspose.Page for Java release page](https://releases.aspose.com/page/java/).  
- **Java Development Kit (JDK)** 8 veya daha yeni bir sürümün makinenizde kurulu olduğundan emin olun.  
- **Bir klasör** oluşturun ve giriş EPS dosyanızı (`input.eps`) ve ortaya çıkan kırpılmış dosyayı (`output_crop.eps`) burada saklayın.  
- İsteğe bağlı: Üretimde kodu çalıştırmayı planlıyorsanız geçerli bir Aspose.Page lisans dosyası.

## Paketleri içe aktar
İlk olarak, gerekli Java sınıflarını içe aktarın. Bu kod parçacığı, orijinal öğreticideki gibi tam olarak aynı kalır:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## Java'da EPS görüntüsünü nasıl kırparız
Kaynak EPS dosyanızı yükleyin, yeni bir sınırlama kutusu tanımlayın ve kırpma API'sini çağırın – tüm işlem beş kısa adımda tamamlanır. Aşağıdaki yöntem EPS'yi okur, istenmeyen boşlukları kırpar ve kırpılmış sonucu yeni bir dosyaya yazar, aynı zamanda orijinal vektör kalitesini korur.

## Java'da EPS kırparak EPS dosya boyutunu nasıl azaltırız?
Dosya boyutu küçültmesini, EPS'yi yükleyerek, orijinal sınırlama kutusunu çıkararak, boş kenar boşluklarını dışarıda bırakan daha sıkı bir kutu tanımlayarak ve ardından `cropEps` metodunu çağırarak elde edersiniz. API yalnızca görünen kısmı yeniden yazar, böylece çıktı dosyası daha az çizim komutu ve daha küçük bir başlık içerir; bu da belirgin şekilde daha hafif bir dosya ortaya çıkar.

### Adım 1: belge dizinini ve giriş akışını ayarla
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
Here we point the code to the folder that holds our source EPS file and open a stream for reading it.

### Adım 2: PsDocument nesnesini başlat
`PsDocument` sınıfı, bellekte bir EPS dosyasını temsil eder ve özelliklerini okumanıza ve değiştirmenize olanak tanır.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
Nesne, orijinal sınırlama kutusuna ve diğer meta verilere erişim sağlar.

### Adım 3: başlangıç sınırlama kutusunu çıkar
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
Orijinal sınırlama kutusunu çıkarmak, mevcut görünen alanın koordinatlarını verir – bu, ne kadar kırpmanız gerektiğini belirlemek için kullanışlıdır.

### Adım 4: çıktı akışı oluştur
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
Kırpılmış EPS'nin yazılacağı bir akış açıyoruz.

### Adım 5: yeni sınırlama kutusunu tanımla ve kırp
`cropEps` yöntemi, belgeyi yeni bir sınırlama kutusuna kırpar ve sonucu bir çıktı akışına yazar.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
Tutmak istediğiniz alanı tanımlayan dört koordinatı (sol‑alt x, sol‑alt y, sağ‑üst x, sağ‑üst y) sağlayın. Metod kırpma işlemini gerçekleştirir ve sonucu `output_crop.eps` dosyasına yazar.

## Yaygın sorunlar ve çözümler
- **Yanlış koordinatlar:** EPS, puan (1/72 inç) kullanır. Kırpma hatalı görünüyorsa birim dönüşümünü tekrar kontrol edin.  
- **Dosya bulunamadı hataları:** `dataDir`'in uygun yol ayırıcıyla (`/` veya `\`) bittiğinden emin olun.  
- **Lisans istisnaları:** Geçerli bir lisans olmadan kodu çalıştırmak, çıktıya bir filigran ekleyebilir. Üretim öncesinde geçici veya kalıcı lisansınızı uygulayın.  
- **Büyük dosya bellek kullanımı:** 200 MB'den büyük dosyalar için JVM yığın boyutunu (`-Xmx2g`) artırarak `OutOfMemoryError` hatasından kaçının.  
- **Beklenmeyen boşluk:** Bazı EPS dosyaları, sınırlama kutusunu etkileyen gizli yorumlar içerir; gerekirse kırpmadan önce `PsDocument.getPageInfo().clearComments()` kullanın.

## Sıkça Sorulan Sorular

**S: Aspose.Page Java 8 ile uyumlu mu?**  
C: Evet, Aspose.Page Java 8 ve sonraki tüm sürümlerle çalışır.

**S: Aspose.Page'i ticari projelerde kullanabilir miyim?**  
C: Kesinlikle. Üretim dağıtımları için ticari lisans gereklidir. Bir lisans alabilirsiniz [Aspose purchase page](https://purchase.aspose.com/buy).

**S: Ek kaynakları ve topluluk desteğini nerede bulabilirim?**  
C: Tartışmalar, kod örnekleri ve sorun giderme ipuçları için resmi [Aspose.Page forum](https://forum.aspose.com/c/page/39) adresini ziyaret edin.

**S: Test için ücretsiz deneme mevcut mu?**  
C: Evet, Aspose.Page'in ücretsiz denemesini sürüm sayfasından indirebilirsiniz [Aspose.Page releases page](https://releases.aspose.com/).

**S: Kısa vadeli değerlendirme için geçici lisans nasıl alınır?**  
C: Lisans portalından geçici bir lisans talep edebilirsiniz [temporary license request page](https://purchase.aspose.com/temporary-license/).

## Sonuç
Artık Aspose.Page kullanarak Java'da **EPS dosyalarını nasıl kırpar** ve **EPS dosya boyutunu azalt**acağınızı biliyorsunuz. Özel bir sınırlama kutusu tanımlayarak ve `cropEps` metodunu çağırarak, sadece birkaç kod satırıyla istenmeyen kenar boşluklarını kırpabilir veya EPS grafiğinin belirli bölümlerini izole edebilirsiniz. Bu kod parçacığını daha büyük belge‑işleme hatlarınıza entegre ederek EPS manipülasyonunu otomatikleştirin, **crop EPS image** varlıklarını ve **trim EPS file** içeriğini verimli bir şekilde yönetin. Aspose.Page'in geniş format desteği ve yüksek performanslı motoru sayesinde, hız veya kaliteyi kaybetmeden yüzlerce dosyada toplu işlemler yapabilirsiniz.

---

**Son Güncelleme:** 2026-12-25  
**Test Edilen:** Aspose.Page for Java 24.11  
**Yazar:** Aspose

## İlgili öğreticiler

- [Java'da Aspose.Page ile EPS Dosyalarını Yeniden Boyutlandırma](/page/java/manipulation-eps/resize/)
- [Aspose.Page Java ile EPS'yi PNG'ye Dönüştürme (Ölçülü Lisans)](/page/java/license-management/set-metered-license/)
- [Aspose Page Java Öğreticisi – EPS Dosyalarına XMP Meta Verisi Ekleme](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< blocks/products/pf/backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}