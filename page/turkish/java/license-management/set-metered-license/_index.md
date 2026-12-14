---
date: 2026-12-14
description: Java'da Aspose.Page eps png dönüşümünü nasıl kullanacağınızı, metered
  license'ı nasıl yapılandıracağınızı ve PNG dosyası Java kodunu verimli bir şekilde
  nasıl yazacağınızı öğrenin.
images:
- /java/license-management/set-metered-license/og-image.png
keywords:
- aspose page eps png
- set aspose license java
- write png file java
lastmod: 2026-12-14
linktitle: Java'da metered license ayarlayın
og_description: Aspose.Page eps png dönüşümü Java'da EPS dosyalarını yüksek kaliteli
  PNG görüntülerine metered license ile render etmenizi sağlar. Lisanslandırmayı yapılandırmak,
  dönüştürmek ve PNG dosyalarını verimli bir şekilde yazmak için bu adım adım kılavuzu
  izleyin.
og_image_alt: Guide showing Aspose.Page Java converting EPS to PNG with metered license
og_title: Java'da Aspose.Page eps png dönüşümünü nasıl kullanılır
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
title: Java'da Aspose.Page eps png dönüşümünü nasıl kullanılır
url: /tr/java/license-management/set-metered-license/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Page eps png dönüşümünü Java'da nasıl kullanılır

## Giriş
Java uygulamasında lisanslamayı basit tutarak **EPS'yi PNG olarak kaydetmeniz** gerekiyorsa, doğru yerdesiniz. Bu öğretici, Aspose.Page için **ölçülen lisans** yapılandırmanızı, bir EPS (Encapsulated PostScript) dosyasını yüklemenizi ve PNG görüntüsüne dönüştürmenizi adım adım gösterir. Sonunda **EPS'yi PNG'ye verimli bir şekilde render** etmeyi ve üretimde güvenilir çalışan **Java'da PNG dosyası yazma** kodunu nasıl yazacağınızı anlayacaksınız.

## Hızlı cevaplar
- **“save EPS as PNG” ne anlama geliyor?** Vektör EPS dosyasını şeffaflığı ve kayıpsız sıkıştırmayı koruyan bir raster PNG görüntüsüne dönüştürür.  
- **Neden ölçülen lisans kullanmalı?** İşlediğiniz sayfalar için sadece ödeme yaparsınız, bu da değişken iş yükleri için idealdir.  
- **İnternet bağlantısına ihtiyacım var mı?** Hayır, ölçülen anahtarlar JVM üzerinde yerel olarak doğrulanır.  
- **Hangi Java sürümü gerekiyor?** Java 8 veya üzeri tam olarak desteklenir.  
- **Kurulum ne kadar sürer?** Temel bir uygulama için yaklaşık 10 dakika.

## “save EPS to PNG” nedir?
EPS'yi PNG olarak kaydetmek, bir vektör Encapsulated PostScript belgesini şeffaflığı koruyan ve kayıpsız sıkıştırma sunan bir raster PNG görüntüsüne dönüştürür. Bu dönüşüm, web‑hazır grafiklere, küçük resimlere veya PostScript yorumlayıcı gerektirmeden herhangi bir tarayıcıda görüntülenebilen yazdırılabilir önizlemelere ihtiyacınız olduğunda faydalıdır.

## Neden Aspose.Page ile EPS'yi PNG'ye render edelim?
Aspose.Page, EPS dosyalarını yüksek doğrulukla rasterleştiren saf‑Java bir API sunar, **50+** çıktı formatını destekler ve yalnızca dönüştürdükleriniz için ödeme yapmanızı sağlayan ölçülen lisanslama sunar. Kütüphane, tüm dosyayı belleğe yüklemeden **çok‑yüz‑sayfalı** belgeleri işleyebilir ve JVM'yi destekleyen herhangi bir platformda hızlı, doğru render sağlar.

## Önkoşullar
- Temel Java geliştirme deneyimi.  
- Aspose.Page kütüphanesi, [Aspose.Page Java indirme sayfasından](https://releases.aspose.com/page/java/) indirildi.  
- Aspose hesabınızdan alınan bir çift ölçülen public ve private anahtar.

## Paketleri içe aktar
`import` ifadeleri gerekli sınıfları kapsam içine getirir. Kodun değişiklik olmadan derlenmesi için bu bloğu tam olarak gösterildiği gibi tutun.

`java.io` sınıfları dosya akışlarını yönetirken, Aspose.Page sınıfları lisanslamayı, belge yüklemeyi ve görüntü render etmeyi yönetir.

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import com.aspose.eps.ImageFormat;
import com.aspose.eps.PsDocument;
import com.aspose.eps.device.ImageSaveOptions;
```

## Aspose.Page Java kullanarak EPS'yi PNG olarak nasıl kaydedilir?
EPS dosyanızı yükleyin, ölçülen bir lisans uygulayın, PNG için `ImageSaveOptions` yapılandırın, belgeyi bir `ImageDevice`'a render edin ve sonunda oluşan bayt dizisini diske yazın. Bu sıralama, **save EPS as PNG** iş akışını sadece birkaç satır Java kodu ile tamamlar.

### Doğrudan cevap
EPS dosyanızı yükleyin, ölçülen lisansı `MeteredLicense.setMeteredKey(publicKey, privateKey)` ile ayarlayın, `ImageSaveOptions`'ı `SaveFormat.Png` ile yapılandırın, `document.save(device, options)` ile render edin, ardından `device.getImagesBytes()`'ın ilk elemanını `Files.write` kullanarak bir `.png` dosyasına yazın. Tipik 1‑sayfalık EPS dosyaları için tüm süreç bir saniyeden kısa sürer.

### Adım 1: belgeyi ve görüntü formatını başlat
İlk olarak, ölçülen anahtarları ayarlayın ve çıktı formatını (PNG) tanımlayın. Bu, dönüşüm için temeli oluşturur.

**Definition anchor:** `MeteredLicense` sınıfı, ölçülen lisanslama için public ve private anahtarlarınızı saklar.  
**Definition anchor:** `ImageSaveOptions`, Aspose.Page'e hangi raster formatını üreteceğini söyler ve DPI, sıkıştırma ve renk derinliğini ince ayar yapmanıza olanak tanır.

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

### Adım 2: PostScript giriş akışını başlat
Dönüştürmek istediğiniz EPS dosyasını açın. Akış, belgeyi Aspose.Page'e besler.

**Definition anchor:** `FileInputStream`, EPS dosyasını diskten okur ve `Document` yapıcısının PostScript verisini ayrıştırmasını sağlar. `Document`, yüklenen EPS/PostScript dosyasını temsil eder ve render yetenekleri sunar.

```java
// Initialize PostScript input stream
FileInputStream psStream = new FileInputStream(dataDir + "input.ps");
PsDocument document = new PsDocument(psStream);
```

### Adım 3: belge lisansını kontrol et
İşleme başlamadan önce ölçülen lisansın doğru şekilde uygulandığını her zaman doğrulayın.

**Definition anchor:** `isLicensed()` yalnızca sağlanan anahtarlar geçerli olduğunda `true` döndürür, lisanssız bir kütüphanenin yanlışlıkla kullanılmasını önler.

```java
// Check if the document is licensed
if (document.isLicensed())
    System.out.println("Metered License is set successfully.");
else
    System.out.println("Metered License is not set.");
```

### Adım 4: seçenekleri ve görüntü cihazını başlat
Dönüşüm ayarlarını kontrol eden seçenek nesnesini ve render edilen görüntüyü alacak cihazı oluşturun.

**Definition anchor:** `ImageDevice`, rasterleştirilmiş çıktıyı bellekte yakalar, `ImageSaveOptions` ise DPI, sıkıştırma seviyesi ve renk derinliğini ayarlamanıza izin verir.

```java
// Initialize options object with default parameters.
ImageSaveOptions options = new ImageSaveOptions();
// Initialize ImageDevice object with default parameters.
com.aspose.eps.device.ImageDevice device = new com.aspose.eps.device.ImageDevice();
```

### Adım 5: EPS dosyasını görüntü olarak kaydet
Bu, temel **save EPS as PNG** çağrısıdır. Belge, yapılandırdığımız seçenekleri kullanarak görüntü cihazına render edilir.

**Definition anchor:** `document.save(device, options)`, rasterleştirmeyi tek bir adımda gerçekleştirir ve EPS'nin her sayfasını bir PNG bayt dizisine dönüştürür.

```java
// Save EPS file as image
try {
    document.save(device, options);
} finally {
    psStream.close();
}
```

### Adım 6: görüntü baytlarını al ve kaydet
Cihazdan PNG baytlarını çıkarın ve diske bir dosya olarak yazın. Bu adım, **write PNG file Java**'yi güvenli bir şekilde nasıl yapacağınızı gösterir.

**Definition anchor:** `Files.write(Paths.get("output.png"), device.getImagesBytes()[0])` görüntüyü ek kütüphaneler olmadan kalıcı hale getirir.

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

## Yaygın sorunlar ve çözümler
| Sorun | Neden olur | Çözüm |
|-------|------------|-------|
| **Lisans tanınmıyor** | Anahtarlar yanlış veya `setMeteredKey` belge işleme sonrasında çağrılıyor. | Public/private anahtar dizelerini iki kez kontrol edin ve `setMeteredKey`'in herhangi bir Aspose.Page çağrısından önce çalıştığından emin olun. |
| **Çıktı dosyası boş** | `device.getImagesBytes()` EPS dosyası ayrıştırılamadığı için `null` döndürdü. | EPS dosyasının geçerli olduğunu ve `ImageSaveOptions`'ın sıfır olmayan bir canvas boyutu belirttiğini doğrulayın. |
| **Büyük EPS'de OutOfMemoryError** | Büyük vektör dosyalarını render etmek çok fazla yığın belleği tüketir. | Sayfaları tek tek işleyin veya JVM yığın belleğini artırın (`-Xmx2g`). |

## Sıkça sorulan sorular

**S: Ölçülen public ve private anahtarları nasıl elde ederim?**  
C: Aspose hesabınıza giriş yapın, **Metered License** bölümüne gidin ve oluşturulan public ve private anahtarları kopyalayın.

**S: Aspose.Page kütüphanesi ücretsiz mi?**  
C: Aspose.Page, tam işlevselliğe sahip ücretsiz bir deneme sunar; üretim kullanımı ücretli lisans gerektirir. Deneme sürümünü [Aspose deneme indirme sayfasından](https://releases.aspose.com/) indirin.

**S: Aspose.Page'i ticari projelerde kullanabilir miyim?**  
C: Evet, ticari bir lisans üretim ortamlarında dağıtıma izin verir. Bir lisans satın alın [Aspose satın alma sayfasından](https://purchase.aspose.com/buy).

**S: Ek belgeyi nerede bulabilirim?**  
C: Tam API referansı [Aspose.Page Java API referansında](https://reference.aspose.com/page/java/) mevcuttur.

**S: Değerlendirme için geçici bir lisans nasıl alabilirim?**  
C: Geçici lisanslar Aspose portalı üzerinden sağlanır [Aspose geçici lisans sayfası](https://purchase.aspose.com/temporary-license/).

**S: Çok sayfalı EPS dosyalarını dönüştürmem gerekirse?**  
C: `device.getImagesBytes()` kullanarak her sayfayı döngüye alın ve her bayt dizisini ayrı bir PNG dosyasına yazın.

**S: PNG kalitesini veya renk derinliğini değiştirebilir miyim?**  
C: Evet, `document.save(...)` çağırmadan önce `ImageSaveOptions`'ı (ör. `options.setCompressionLevel(9)`) yapılandırın.

---

**Son Güncelleme:** 2026-12-14  
**Test Edilen:** Aspose.Page 24.12 for Java (latest)  
**Yazar:** Aspose

## İlgili öğreticiler

- [Aspose.Page Java API için Lisans Ayarlama – Lisans Yönetimi](/page/java/license-management/)
- [Aspose.Page Java API ile PS'yi PNG'ye Dönüştürme](/page/java/postscript-conversion/to-image/)
- [Aspose.Page ile EPS Yeniden Boyutlandırma – Java EPS Manipülasyonu](/page/java/manipulation-eps/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}