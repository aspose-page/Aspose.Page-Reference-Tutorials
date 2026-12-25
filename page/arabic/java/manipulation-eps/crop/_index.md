---
date: 2026-12-25
description: تعلم كيفية تقليل حجم ملف EPS عن طريق قص ملفات EPS في Java باستخدام Aspose.Page
  – دليل خطوة بخطوة يوضح كيفية قص EPS، قص صورة EPS وتقليم ملف EPS.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- how to crop eps
- Aspose.Page Java
- eps cropping java
lastmod: 2026-12-25
linktitle: قص ملف EPS في Java
og_description: تعلم كيفية تقليل حجم ملف EPS عن طريق قص ملفات EPS في Java باستخدام
  Aspose.Page – دليل سريع مع الشيفرة والنصائح يساعدك على تقليم الرسومات وتقليل حجم
  الملف بفعالية.
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: كيفية قص ملفات EPS في Java لتقليل حجم ملف EPS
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
title: كيفية قص ملفات EPS في Java لتقليل حجم ملف EPS
url: /ar/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية قص ملفات EPS في Java لتقليل حجم ملف EPS

## مقدمة
إذا كنت بحاجة إلى **قص ملفات EPS** برمجياً في تطبيق Java وتريد **تقليل حجم ملف EPS**، فأنت في المكان الصحيح. في هذا الدرس سنستعرض العملية الكاملة لقص صورة EPS باستخدام مكتبة Aspose.Page for Java القوية. بحلول نهاية الدليل ستفهم لماذا يعتبر قص EPS مهمًا، وسترى الشيفرة الدقيقة التي تحتاجها، وستكون جاهزًا لدمج الحل في مشاريعك الخاصة.

## إجابات سريعة
- **ما المكتبة التي تتعامل مع قص EPS في Java؟** Aspose.Page for Java.  
- **كم من الوقت يستغرق تنفيذ قص أساسي؟** تقريبًا 5‑10 دقائق.  
- **هل أحتاج إلى ترخيص للتطوير؟** نسخة تجريبية مجانية تكفي للتقييم؛ يلزم ترخيص تجاري للإنتاج.  
- **ما إصدارات Java المدعومة؟** Java 8 وما بعدها.  
- **هل يمكنني تحديد أي صندوق حدود مخصص؟** نعم – تقوم بتوفير الإحداثيات التي تحتاجها.

## ما هو قص EPS ولماذا نستخدمه؟
إن قص EPS ينشئ صندوق حدود جديد يحدد المنطقة المرئية لملف EPS. يتيح لك إزالة الفراغ غير الضروري، وعزل الرسمة التي تحتاجها، وبالتالي **تقليل حجم ملف EPS** مع الحفاظ على المحتوى البصري كما هو. بإعادة تعريف صندوق الحدود تتجنب تضمين هوامش فارغة قد تزيد حجم الملف، مما يجعل ملفات PDF أو التقارير اللاحقة أكثر تكثيفًا وأسرع في العرض.

## لماذا نقوم بقص ملفات EPS؟
يتيح لك قص ملفات EPS **تقليل حجم الملف بنسبة تصل إلى 30 %**، وإزالة الهوامش الزائدة، وتوحيد الرسومات لخطوط معالجة الدفعات. هذا يكون مفيدًا بشكل خاص عندما تحتاج إلى تضمين العشرات من ملفات EPS في ملف PDF واحد، أو عندما تقوم بتسليم الرسومات إلى أجهزة منخفضة الطاقة حيث كل كيلوبايت مهم. كما أن هذا التخفيض يسرّع نقل البيانات عبر الشبكة ويحسن أوقات تحميل المستندات بشكل عام.

## المتطلبات المسبقة
قبل الغوص في الشيفرة، تأكد من أن لديك:

- **مكتبة Aspose.Page for Java** مثبتة – قم بتحميلها من الصفحة الرسمية [Aspose.Page for Java release page](https://releases.aspose.com/page/java/) أو من الصفحة الرئيسية [Aspose.Page releases page](https://releases.aspose.com/).  
- **مجموعة تطوير Java (JDK)** الإصدار 8 أو أحدث مثبتة على جهازك.  
- **مجلد** لتخزين ملف EPS المدخل (`input.eps`) والملف المقصوص الناتج (`output_crop.eps`).

## استيراد الحزم
أولاً، استورد الفئات اللازمة في Java. يبقى هذا المقتطف كما هو تمامًا كما في الدرس الأصلي:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## كيفية قص صورة EPS في Java
حمّل ملف EPS المصدر، حدد صندوق حدود جديد، واستدعِ واجهة برمجة التطبيقات للقص – تُنجز العملية بالكامل في خمس خطوات مختصرة.

### الخطوة 1: تعيين دليل المستند وتدفق الإدخال
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
هنا نشير الشيفرة إلى المجلد الذي يحتوي على ملف EPS المصدر ونفتح تدفقًا لقراءته.

### الخطوة 2: تهيئة كائن PsDocument
تمثل فئة `PsDocument` ملف EPS في الذاكرة، مما يتيح لك قراءة خصائصه وتعديلها.
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
يمنحك الكائن إمكانية الوصول إلى صندوق الحدود الأصلي وبيانات التعريف الأخرى.

### الخطوة 3: استخراج صندوق الحدود الأولي
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
استخراج صندوق الحدود الأصلي يمنحك إحداثيات المنطقة المرئية الحالية – وهو مفيد لتحديد مقدار ما تحتاج إلى قصه.

### الخطوة 4: إنشاء تدفق الإخراج
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
نفتح تدفقًا حيث سيتم كتابة ملف EPS المقصوص.

### الخطوة 5: تحديد صندوق حدود جديد والقص
تقوم طريقة `cropEps` بقص المستند إلى صندوق حدود جديد وتكتب النتيجة إلى تدفق الإخراج.
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
قدّم الإحداثيات الأربعة (x أسفل‑يسار، y أسفل‑يسار، x أعلى‑يمين، y أعلى‑يمين) التي تحدد المنطقة التي تريد الاحتفاظ بها. تقوم الطريقة بتنفيذ القص وتكتب النتيجة إلى `output_crop.eps`.

## المشكلات الشائعة والحلول
- **إحداثيات غير صحيحة:** يستخدم EPS النقاط (1/72 بوصة). إذا كان القص غير دقيق، تحقق مرة أخرى من تحويل الوحدات.  
- **أخطاء ملف غير موجود:** تأكد من أن `dataDir` ينتهي بفاصل المسار المناسب (`/` أو `\`).  
- **استثناءات الترخيص:** تشغيل الشيفرة بدون ترخيص صالح قد يضيف علامة مائية إلى الناتج. قم بتطبيق الترخيص المؤقت أو الدائم قبل الاستخدام في الإنتاج.

## الأسئلة المتكررة

**س: هل Aspose.Page متوافق مع Java 8؟**  
ج: نعم، Aspose.Page يعمل مع Java 8 وأي إصدار لاحق.

**س: هل يمكنني استخدام Aspose.Page في المشاريع التجارية؟**  
ج: بالتأكيد. يلزم الحصول على ترخيص تجاري للنشر في بيئات الإنتاج. يمكنك الحصول عليه من [صفحة شراء Aspose](https://purchase.aspose.com/buy).

**س: أين يمكنني العثور على موارد إضافية ودعم المجتمع؟**  
ج: زر منتدى [Aspose.Page الرسمي](https://forum.aspose.com/c/page/39) للمناقشات، عينات الشيفرة، ونصائح حل المشكلات.

**س: هل هناك نسخة تجريبية مجانية متاحة للاختبار؟**  
ج: نعم، يمكنك تحميل نسخة تجريبية مجانية من Aspose.Page من صفحة الإصدارات [Aspose.Page releases page](https://releases.aspose.com/page/java/).

**س: كيف أحصل على ترخيص مؤقت للتقييم قصير المدى؟**  
ج: يمكن طلب ترخيص مؤقت من بوابة الترخيص [temporary license request page](https://purchase.aspose.com/temporary-license/).

## الخاتمة
أنت الآن تعرف **كيفية قص ملفات EPS** في Java باستخدام Aspose.Page لت **تقليل حجم ملف EPS**. من خلال تعريف صندوق حدود مخصص واستدعاء `cropEps`، يمكنك قص الهوامش غير المرغوب فيها أو عزل أجزاء محددة من رسمة EPS ببضع أسطر من الشيفرة فقط. دمج هذا المقتطف في خطوط معالجة المستندات الأكبر لت automatisation معالجة EPS، **قص صور EPS**، و **تقليم محتوى ملف EPS** بفعالية.

---

**Last Updated:** 2026-12-25  
**Tested With:** Aspose.Page for Java 24.11  
**Author:** Aspose

## دروس ذات صلة

- [كيفية تغيير حجم ملفات EPS في Java باستخدام Aspose.Page](/page/java/manipulation-eps/resize/)
- [تحويل EPS إلى PNG باستخدام Aspose.Page Java (ترخيص مقنن)](/page/java/license-management/set-metered-license/)
- [دروس Aspose Page Java – إضافة بيانات XMP الوصفية إلى ملفات EPS](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}