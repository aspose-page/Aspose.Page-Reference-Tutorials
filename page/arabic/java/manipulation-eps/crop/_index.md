---
date: 2026-12-24
description: تعلم كيفية تقليل حجم ملف EPS عن طريق قص ملفات EPS في Java باستخدام Aspose.Page
  – دليل خطوة بخطوة يوضح كيفية قص EPS، قص صورة EPS وتقليم ملف EPS.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- how to crop eps
- crop eps image
- how to trim eps
lastmod: 2026-12-24
linktitle: قص ملف EPS في Java
og_description: تعلم كيفية تقليل حجم ملف EPS عن طريق قص ملفات EPS في Java باستخدام
  Aspose.Page – دليل سريع مع الشيفرة والنصائح يوضح كيفية قص EPS، قص صورة EPS وتقليم
  ملف EPS.
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: كيفية تقليل حجم ملف EPS عن طريق قص ملفات EPS في Java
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
title: كيفية قص ملفات EPS في Java لتقليل حجم ملف EPS
url: /ar/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية قص ملفات EPS في Java لتقليل حجم ملف EPS

## مقدمة
إذا كنت بحاجة إلى **قص ملفات EPS** برمجياً في تطبيق Java وتريد **تقليل حجم ملف EPS**، فقد وصلت إلى المكان الصحيح. في هذا الدرس سنستعرض العملية الكاملة لقص صورة EPS باستخدام مكتبة Aspose.Page for Java القوية. بحلول نهاية الدليل ستفهم لماذا يعتبر قص EPS مهماً، وسترى الشيفرة الدقيقة التي تحتاجها، وستكون جاهزاً لدمج الحل في مشاريعك الخاصة.

## إجابات سريعة
- **ما المكتبة التي تتعامل مع قص EPS في Java؟** Aspose.Page for Java.  
- **كم من الوقت يستغرق تنفيذ قص أساسي؟** تقريباً 5‑10 دقائق.  
- **هل أحتاج إلى ترخيص للتطوير؟** النسخة التجريبية المجانية تكفي للتقييم؛ الترخيص التجاري مطلوب للإنتاج.  
- **ما إصدارات Java المدعومة؟** Java 8 وما بعدها.  
- **هل يمكنني تعريف أي صندوق حدّ مخصص؟** نعم – أنت تزود بالإحداثيات التي تحتاجها.

## ما هو قص EPS ولماذا نستخدمه؟
إن قص EPS يُنشئ صندوق حدّ جديد يحدد المنطقة المرئية من ملف EPS. من خلال قص المساحات الفارغة غير المرغوبة، تقوم فوراً بتقليل عدد البايتات في الملف وتسهيل التعامل مع التخطيط اللاحق. العملية لا تُغيّر البيانات المتجهية الأصلية؛ إنها فقط تحدّ من ما يتم عرضه، وهذا هو السبب في أنها طريقة آمنة لتقليل حجم ملف EPS **reduce EPS file size** بدون فقدان الجودة.

## لماذا قص ملفات EPS؟
يسمح لك قص ملفات EPS **shrink file size by up to 30 %**، وإزالة الهوامش الزائدة، وتوحيد الرسومات لخطوط معالجة الدُفعات. كما أنه يسرّع عملية العرض على الأجهزة منخفضة الطاقة لأن كمية البيانات التي تحتاج إلى التحليل تكون أقل. في سيناريوهات إنشاء المستندات على نطاق واسع، يمكن لهذا التخفيض أن يترجم إلى عدة جيجابايت من المساحة المحفوظة عبر آلاف الأصول.

## المتطلبات المسبقة
قبل أن نغوص في الشيفرة، تأكد من أن لديك:

- **Aspose.Page for Java** مكتبة مثبتة – قم بتنزيلها من الصفحة الرسمية [Aspose.Page for Java release page](https://releases.aspose.com/page/java/).  
- **Java Development Kit (JDK)** 8 أو أحدث مثبت على جهازك.  
- **مجلد** لتخزين ملف EPS الإدخالي (`input.eps`) والملف المقصوص الناتج (`output_crop.eps`).

## استيراد الحزم
أولاً، استورد الفئات اللازمة في Java. يبقى هذا المقتطف كما هو تماماً كما في الدرس الأصلي:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## كيفية قص صورة EPS في Java
حمّل ملف EPS المصدر، عرّف صندوق حدّ جديد، واستدعِ واجهة برمجة تطبيقات القص – تُنجز العملية بالكامل في خمس خطوات مختصرة. يمكنك تنفيذ القص ببضع نداءات للطرق فقط، وتتعامل المكتبة مع جميع حسابات الإحداثيات منخفضة المستوى نيابةً عنك، لذا لا تحتاج إلى تعديل بنية EPS يدوياً.

### الخطوة 1: تعيين دليل المستند وتدفق الإدخال
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
هنا نشير الشيفرة إلى المجلد الذي يحتوي على ملف EPS المصدر ونفتح تدفقاً لقراءته.

### الخطوة 2: تهيئة كائن PsDocument
فئة `PsDocument` هي الكائن الأعلى مستوى في Aspose.Page الذي يمثل ملف EPS واحد في الذاكرة. بعد إنشاءه، تمر جميع عمليات القراءة والكتابة عبر هذا الكائن.

```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
يمنحك الكائن إمكانية الوصول إلى صندوق الحد الأصلي وغيرها من البيانات الوصفية.

### الخطوة 3: استخراج صندوق الحد الأولي
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
استخراج صندوق الحد الأصلي يزودك بإحداثيات المنطقة المرئية الحالية – وهو مفيد لتحديد مقدار ما تحتاج إلى قصه.

### الخطوة 4: إنشاء تدفق الإخراج
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
نفتح تدفقاً حيث سيتم كتابة ملف EPS المقصوص.

### الخطوة 5: تعريف صندوق حدّ جديد والقص
طريقة `cropEps` تقص المستند إلى صندوق حدّ جديد وتكتب النتيجة إلى تدفق الإخراج.

```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
قدّم الإحداثيات الأربعة (x السفلي‑اليسار، y السفلي‑اليسار، x العلوي‑يمين، y العلوي‑يمين) التي تحدد المنطقة التي تريد الاحتفاظ بها. تقوم الطريقة بتنفيذ القص وتكتب النتيجة إلى `output_crop.eps`.

## المشكلات الشائعة والحلول
- **إحداثيات غير صحيحة:** يستخدم EPS النقاط (1/72 بوصة). إذا كان القص غير دقيق، تحقق مرة أخرى من تحويل الوحدات.  
- **أخطاء عدم العثور على الملف:** تأكد من أن `dataDir` ينتهي بفاصل المسار المناسب (`/` أو `\`).  
- **استثناءات الترخيص:** تشغيل الشيفرة بدون ترخيص صالح قد يضيف علامة مائية إلى الناتج. طبّق الترخيص المؤقت أو الدائم قبل الاستخدام في الإنتاج.  
- **معالجة الملفات الكبيرة:** يمكن لـ Aspose.Page معالجة ملفات EPS أكبر من 200 ميغابايت دون تحميل المستند بالكامل في الذاكرة، مما يساعد على الحفاظ على استهلاك الذاكرة منخفضاً أثناء وظائف الدُفعات.

## الأسئلة المتكررة

**س: هل Aspose.Page متوافق مع Java 8؟**  
ج: نعم، Aspose.Page يعمل مع Java 8 وأي إصدار لاحق.

**س: هل يمكنني استخدام Aspose.Page للمشاريع التجارية؟**  
ج: بالتأكيد. يلزم الحصول على ترخيص تجاري للنشر في بيئات الإنتاج. يمكنك الحصول على واحد من [Aspose purchase page](https://purchase.aspose.com/buy).

**س: أين يمكنني العثور على موارد إضافية ودعم المجتمع؟**  
ج: زر المنتدى الرسمي لـ [Aspose.Page forum](https://forum.aspose.com/c/page/39) للمناقشات، عينات الشيفرة، ونصائح حل المشكلات.

**س: هل هناك نسخة تجريبية مجانية متاحة للاختبار؟**  
ج: نعم، يمكنك تنزيل نسخة تجريبية مجانية من Aspose.Page من صفحة الإصدارات [Aspose.Page releases page](https://releases.aspose.com/).

**س: كيف أحصل على ترخيص مؤقت لتقييم قصير الأمد؟**  
ج: يمكن طلب ترخيص مؤقت من بوابة الترخيص [temporary license request page](https://purchase.aspose.com/temporary-license/).

## الخلاصة
أنت الآن تعرف **كيفية قص EPS** في Java باستخدام Aspose.Page لت **تقليل حجم ملف EPS**. من خلال تعريف صندوق حدّ مخصص واستدعاء `cropEps`، يمكنك قص الهوامش غير المرغوبة أو عزل أجزاء محددة من رسم EPS ببضع أسطر من الشيفرة فقط. دمج هذا المقتطف في خطوط معالجة المستندات الأكبر لت automatisation معالجة EPS، **قص صورة EPS**، و **قص ملف EPS** بفعالية.

---

**آخر تحديث:** 2026-12-24  
**تم الاختبار مع:** Aspose.Page for Java 24.11  
**المؤلف:** Aspose

## دروس ذات صلة

- [كيفية تغيير حجم ملفات EPS في Java باستخدام Aspose.Page](/page/java/manipulation-eps/resize/)
- [تحويل EPS إلى PNG باستخدام Aspose.Page Java (ترخيص مقنن)](/page/java/license-management/set-metered-license/)
- [دورة Aspose Page Java – إضافة بيانات XMP الوصفية إلى ملفات EPS](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}