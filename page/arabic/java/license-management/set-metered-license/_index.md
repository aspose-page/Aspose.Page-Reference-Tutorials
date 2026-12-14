---
date: 2026-12-14
description: تعلم كيفية استخدام Aspose.Page eps png conversion في Java، وتكوين ترخيص
  Metered License، وكتابة كود Java لإنشاء ملفات PNG بكفاءة.
images:
- /java/license-management/set-metered-license/og-image.png
keywords:
- aspose page eps png
- set aspose license java
- write png file java
lastmod: 2026-12-14
linktitle: تعيين ترخيص Metered License في Java
og_description: يتيح لك Aspose.Page eps png conversion في Java تحويل ملفات EPS إلى
  صور PNG عالية الجودة باستخدام ترخيص Metered License. اتبع هذا الدليل خطوة بخطوة
  لتكوين الترخيص، والتحويل، وكتابة ملفات PNG بكفاءة.
og_image_alt: Guide showing Aspose.Page Java converting EPS to PNG with metered license
og_title: كيفية استخدام Aspose.Page eps png conversion في Java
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
title: كيفية استخدام Aspose.Page eps png conversion في Java
url: /ar/java/license-management/set-metered-license/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية استخدام تحويل Aspose.Page من eps إلى png في Java

## مقدمة
إذا كنت بحاجة إلى **save EPS as PNG** في تطبيق Java مع الحفاظ على تبسيط الترخيص، فأنت في المكان الصحيح. يشرح هذا الدرس كيفية تكوين **metered license** لـ Aspose.Page، تحميل ملف EPS (Encapsulated PostScript)، وتحويله إلى صورة PNG. في النهاية ستفهم كيفية **render EPS to PNG efficiently** وكيفية كتابة كود **write PNG file Java** يعمل بثقة في بيئة الإنتاج.

## إجابات سريعة
- **ما معنى “save EPS as PNG”؟** يقوم بتحويل ملف EPS المتجه إلى صورة PNG نقطية، مع الحفاظ على الشفافية والضغط غير الفاقد.  
- **لماذا استخدام ترخيص مدفوع حسب الاستخدام؟** تدفع فقط مقابل الصفحات التي تعالجها، وهو مثالي لأحمال العمل المتغيرة.  
- **هل أحتاج إلى اتصال بالإنترنت؟** لا، يتم التحقق من مفاتيح الترخيص محليًا على JVM.  
- **ما نسخة Java المطلوبة؟** Java 8 أو أعلى مدعومة بالكامل.  
- **كم يستغرق الإعداد؟** تقريبًا 10 دقائق لتطبيق أساسي.

## ما هو “save EPS to PNG”؟
تحويل EPS إلى PNG يحول مستند Encapsulated PostScript المتجه إلى صورة PNG نقطية، مع الحفاظ على الشفافية وتوفير ضغط غير فاقد. هذا التحويل مفيد عندما تحتاج إلى رسومات جاهزة للويب، صور مصغرة، أو معاينات قابلة للطباعة يمكن عرضها في أي متصفح دون الحاجة إلى مفسر PostScript.

## لماذا تحويل EPS إلى PNG باستخدام Aspose.Page؟
توفر Aspose.Page واجهة برمجة تطبيقات pure‑Java تقوم بتحويل ملفات EPS إلى نقطية بدقة عالية، وتدعم **50+** صيغة إخراج، وتقدم ترخيصًا مدفوعًا حسب الاستخدام بحيث تدفع فقط مقابل ما تحوله. يمكن للمكتبة معالجة مستندات **multi‑hundred‑page** دون تحميل الملف بالكامل إلى الذاكرة، مما يضمن عرضًا سريعًا ودقيقًا على أي منصة تدعم JVM.

## المتطلبات المسبقة
قبل البدء، تأكد من أن لديك:

- خبرة أساسية في تطوير Java.  
- مكتبة Aspose.Page التي تم تنزيلها من [Aspose.Page Java download page](https://releases.aspose.com/page/java/).  
- زوج من المفاتيح العامة والخاصة للترخيص المدفوع من حساب Aspose الخاص بك.  

## استيراد الحزم
جمل `import` تجلب الفئات المطلوبة إلى النطاق. احتفظ بهذا القسم كما هو تمامًا حتى يتم تجميع الكود دون تغييرات.

فئات `java.io` تتعامل مع تدفقات الملفات، بينما فئات Aspose.Page تدير الترخيص، تحميل المستند، وعرض الصورة.

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import com.aspose.eps.ImageFormat;
import com.aspose.eps.PsDocument;
import com.aspose.eps.device.ImageSaveOptions;
```

## كيفية حفظ EPS كـ PNG باستخدام Aspose.Page Java؟
حمّل ملف EPS الخاص بك، طبق ترخيصًا مدفوعًا عبر `MeteredLicense.setMeteredKey(publicKey, privateKey)`, اضبط `ImageSaveOptions` لـ PNG، اعرض المستند إلى `ImageDevice`، وأخيرًا اكتب مصفوفة البايت الناتجة إلى القرص. هذه السلسلة تكمل سير عمل **save EPS as PNG** في بضع أسطر من كود Java.

### إجابة مباشرة
حمّل ملف EPS، عيّن الترخيص المدفوع عبر `MeteredLicense.setMeteredKey(publicKey, privateKey)`, اضبط `ImageSaveOptions` باستخدام `SaveFormat.Png`, اعرض باستخدام `document.save(device, options)`, ثم اكتب العنصر الأول من `device.getImagesBytes()` إلى ملف `.png` باستخدام `Files.write`. العملية كلها تستغرق أقل من ثانية للملفات EPS ذات الصفحة الواحدة النموذجية.

### الخطوة 1: تهيئة المستند وتنسيق الصورة
أولاً، عيّن المفاتيح المدفوعة وحدد تنسيق الإخراج (PNG). هذا يضع الأساس للتحويل.

**Definition anchor:** فئة `MeteredLicense` تخزن المفاتيح العامة والخاصة للترخيص المدفوع.  
**Definition anchor:** `ImageSaveOptions` تخبر Aspose.Page أي تنسيق نقطي ينتج وتسمح لك بضبط DPI، الضغط، وعمق اللون.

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

### الخطوة 2: تهيئة تدفق إدخال PostScript
افتح ملف EPS الذي تريد تحويله. يزود التدفق المستند إلى Aspose.Page.

**Definition anchor:** `FileInputStream` يقرأ ملف EPS من القرص، مما يتيح لمُنشئ `Document` تحليل بيانات PostScript. `Document` يمثل ملف EPS/PostScript المُحمَّل ويوفر إمكانيات العرض.

```java
// Initialize PostScript input stream
FileInputStream psStream = new FileInputStream(dataDir + "input.ps");
PsDocument document = new PsDocument(psStream);
```

### الخطوة 3: التحقق من ترخيص المستند
تحقق دائمًا من أن الترخيص المدفوع تم تطبيقه بشكل صحيح قبل المعالجة.

**Definition anchor:** `isLicensed()` تُعيد `true` فقط عندما تكون المفاتيح المقدمة صالحة، مما يمنع الاستخدام غير المرخص للمكتبة.

```java
// Check if the document is licensed
if (document.isLicensed())
    System.out.println("Metered License is set successfully.");
else
    System.out.println("Metered License is not set.");
```

### الخطوة 4: تهيئة الخيارات وجهاز الصورة
أنشئ كائن الخيارات الذي يتحكم في إعدادات التحويل والجهاز الذي سيستقبل الصورة المعروضة.

**Definition anchor:** `ImageDevice` يلتقط الناتج النقطي في الذاكرة، بينما `ImageSaveOptions` تسمح لك بضبط DPI، مستوى الضغط، وعمق اللون.

```java
// Initialize options object with default parameters.
ImageSaveOptions options = new ImageSaveOptions();
// Initialize ImageDevice object with default parameters.
com.aspose.eps.device.ImageDevice device = new com.aspose.eps.device.ImageDevice();
```

### الخطوة 5: حفظ ملف EPS كصورة
هذا هو نداء **save EPS as PNG** الأساسي. يتم عرض المستند إلى جهاز الصورة باستخدام الخيارات التي ضبطناها.

**Definition anchor:** `document.save(device, options)` تقوم بالتحويل النقطي في خطوة واحدة، وتحويل كل صفحة من EPS إلى مصفوفة بايت PNG.

```java
// Save EPS file as image
try {
    document.save(device, options);
} finally {
    psStream.close();
}
```

### الخطوة 6: الحصول على بايتات الصورة وحفظها
استخرج بايتات PNG من الجهاز واكتبها إلى ملف على القرص. يوضح هذا الخطوة كيفية **write PNG file Java** بأمان.

**Definition anchor:** `Files.write(Paths.get("output.png"), device.getImagesBytes()[0])` يحفظ الصورة دون الحاجة إلى مكتبات إضافية.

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

## المشكلات الشائعة والحلول
| المشكلة | السبب | الحل |
|---------|-------|------|
| **الترخيص غير معترف به** | المفاتيح غير صحيحة أو تم استدعاء `setMeteredKey` بعد معالجة المستند. | تحقق مرة أخرى من سلاسل المفاتيح العامة/الخاصة وتأكد من تشغيل `setMeteredKey` قبل أي استدعاءات Aspose.Page. |
| **ملف الإخراج فارغ** | `device.getImagesBytes()` أرجعت `null` لأن ملف EPS لم يتم تحليله. | تحقق من صحة ملف EPS وأن `ImageSaveOptions` يحدد حجم لوحة غير صفر. |
| **OutOfMemoryError على EPS كبير** | تحويل ملفات المتجه الكبيرة يستهلك الكثير من ذاكرة الـ heap. | معالجة الصفحات واحدةً تلو الأخرى أو زيادة حجم heap للـ JVM (`-Xmx2g`). |

## الأسئلة المتكررة

**س: كيف أحصل على المفاتيح العامة والخاصة للترخيص المدفوع؟**  
سجّل الدخول إلى حساب Aspose الخاص بك، انتقل إلى قسم **Metered License**، وانسخ المفاتيح العامة والخاصة التي تم إنشاؤها.

**س: هل مكتبة Aspose.Page مجانية؟**  
توفر Aspose.Page نسخة تجريبية مجانية مع جميع الوظائف؛ الاستخدام في الإنتاج يتطلب ترخيصًا مدفوعًا. حمّل النسخة التجريبية من [Aspose trial download page](https://releases.aspose.com/).

**س: هل يمكنني استخدام Aspose.Page في المشاريع التجارية؟**  
نعم، الترخيص التجاري يسمح بالنشر في بيئات الإنتاج. اشترِ ترخيصًا من [Aspose purchase page](https://purchase.aspose.com/buy).

**س: أين يمكنني العثور على وثائق إضافية؟**  
المرجع الكامل للـ API متاح على [Aspose.Page Java API reference](https://reference.aspose.com/page/java/).

**س: كيف يمكنني الحصول على ترخيص مؤقت للتقييم؟**  
توفر تراخيص مؤقتة عبر بوابة Aspose [Aspose temporary license page](https://purchase.aspose.com/temporary-license/).

**س: ماذا لو احتجت إلى تحويل ملفات EPS متعددة الصفحات؟**  
قم بالتكرار عبر كل صفحة باستخدام `device.getImagesBytes()` واكتب كل مصفوفة بايت إلى ملف PNG منفصل.

**س: هل يمكنني تغيير جودة PNG أو عمق اللون؟**  
نعم، قم بتكوين `ImageSaveOptions` (مثلاً، `options.setCompressionLevel(9)`) قبل استدعاء `document.save(...)`.

**آخر تحديث:** 2026-12-14  
**تم الاختبار مع:** Aspose.Page 24.12 for Java (latest)  
**المؤلف:** Aspose

## دروس ذات صلة

- [كيفية تعيين الترخيص لواجهة Aspose.Page Java API – إدارة الترخيص](/page/java/license-management/)
- [تحويل PS إلى PNG باستخدام Aspose.Page Java API](/page/java/postscript-conversion/to-image/)
- [تغيير حجم EPS باستخدام Aspose.Page – تعديل EPS في Java](/page/java/manipulation-eps/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}