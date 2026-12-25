---
date: 2026-12-25
description: تعلم كيفية تقليل حجم ملف EPS عن طريق قص ملفات EPS في Java باستخدام Aspose.Page
  – دليل خطوة بخطوة يوضح كيفية قص EPS، قص صورة EPS وتقليم ملف EPS.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- crop eps java
- Aspose.Page Java
- EPS cropping Java
lastmod: 2026-12-25
linktitle: قص ملف EPS في Java
og_description: تعلم كيفية تقليل حجم ملف EPS عن طريق قص ملفات EPS في Java باستخدام
  Aspose.Page. يشرح هذا الدليل الكود بالتفصيل، ويوضح لماذا يعتبر القص مهمًا، ويقدم
  نصائح للتعامل مع الرسومات الكبيرة بكفاءة.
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
title: كيفية قص ملفات EPS في Java لتقليل حجم ملف EPS
url: /ar/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية قص ملفات EPS في Java لتقليل حجم ملف EPS

## المقدمة
إذا كنت بحاجة إلى **قص ملفات EPS** برمجياً في تطبيق Java وتريد **تقليل حجم ملف EPS**، فأنت في المكان الصحيح. في هذا الدليل سنستعرض العملية الكاملة لقص صورة EPS باستخدام مكتبة Aspose.Page for Java القوية. بحلول نهاية الدليل ستفهم لماذا يعد قص EPS مهماً، وسترى الشيفرة الدقيقة التي تحتاجها، وستكون جاهزاً لدمج الحل في مشاريعك الخاصة.

## إجابات سريعة
- **ما المكتبة التي تتعامل مع قص EPS في Java؟** Aspose.Page for Java.  
- **كم من الوقت يستغرق تنفيذ قص أساسي؟** تقريباً 5‑10 دقائق.  
- **هل أحتاج إلى ترخيص للتطوير؟** النسخة التجريبية المجانية تكفي للتقييم؛ الترخيص التجاري مطلوب للإنتاج.  
- **ما إصدارات Java المدعومة؟** Java 8 وما بعدها.  
- **هل يمكنني تعريف أي صندوق حدود مخصص؟** نعم – تقوم بتوفير الإحداثيات التي تحتاجها.  
- **ما حجم التخفيض الذي يمكن توقعه؟** حتى 30 % ملفات أصغر عندما تقوم بإزالة المساحات الفارغة الزائدة.  
- **هل تدعم Aspose.Page ملفات EPS الكبيرة؟** نعم، يمكنها معالجة مستندات تصل إلى 500 MB دون تحميل الملف بالكامل إلى الذاكرة.

## ما هو قص EPS ولماذا نستخدمه؟
**يقوم قص EPS بإنشاء صندوق حدود جديد يحدد المنطقة المرئية من ملف EPS.** يزيل الهوامش غير المستخدمة ويعزل المنطقة الرسومية التي تحتاجها فعلياً. من خلال إعادة تعريف صندوق الحدود، تقوم مباشرةً **بتقليل حجم ملف EPS**، مما يسرّع المعالجة اللاحقة، يقلل تكاليف التخزين، ويحسن أداء العرض على الأجهزة منخفضة الطاقة.

## لماذا قص ملفات EPS؟
يتيح لك قص ملفات EPS **تقليل حجم الملف حتى 30 %**، وإزالة الهوامش الزائدة، وتوحيد الرسومات لخطوط المعالجة الدفعية. هذا مفيد خصوصاً عند دمج عشرات ملفات EPS في ملف PDF واحد، أو إنشاء مستندات جاهزة للطباعة، أو تقديم رسومات للعملاء على الهواتف المحمولة حيث النطاق الترددي محدود.

## لماذا نستخدم Aspose.Page لقص EPS؟
تدعم Aspose.Page for Java **أكثر من 30 صيغة متجهة ورستر** (بما في ذلك EPS، PDF، SVG، AI) ويمكنها معالجة ملفات تصل إلى **500 MB** دون تحميل المستند بالكامل إلى الذاكرة. توفر المكتبة واجهة API واحدة وسلسة تعمل على Windows وLinux وmacOS، مما يجعلها خياراً موثوقاً لحلول المؤسسات متعددة المنصات.

## المتطلبات المسبقة
قبل الغوص في الشيفرة، تأكد من وجود ما يلي:

- مكتبة **Aspose.Page for Java** مثبتة – حمّلها من الصفحة الرسمية [Aspose.Page for Java release page](https://releases.aspose.com/page/java/).  
- **Java Development Kit (JDK)** الإصدار 8 أو أحدث مثبت على جهازك.  
- **مجلد** لتخزين ملف EPS المدخل (`input.eps`) والملف الناتج بعد القص (`output_crop.eps`).  
- اختياريًا: ملف ترخيص Aspose.Page صالح إذا كنت تخطط لتشغيل الشيفرة في بيئة إنتاج.

## استيراد الحزم
أولاً، استورد الفئات اللازمة من Java. يبقى هذا المقتطف كما هو في الدليل الأصلي:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## كيفية قص صورة EPS في Java
حمّل ملف EPS المصدر، عرّف صندوق حدود جديد، واستدعِ API القص – العملية تُنجز في خمس خطوات مختصرة. الطريقة أدناه تقرأ EPS، تقص المساحات الفارغة غير المرغوبة، وتكتب النتيجة المقصوصة إلى ملف جديد، مع الحفاظ على جودة المتجه الأصلية.

## كيفية تقليل حجم ملف EPS عن طريق قص EPS في Java؟
تحقق تخفيض حجم الملف بتحميل EPS، استخراج صندوق الحدود الأصلي، تعريف صندوق أقصر يستبعد الهوامش الفارغة، ثم استدعاء `cropEps`. تقوم الـ API بإعادة كتابة الجزء المرئي فقط، لذا يحتوي الملف الناتج على أوامر رسم أقل ورأس أصغر، ما ينتج ملفاً أخف وزنًا بشكل ملحوظ.

### الخطوة 1: تعيين دليل المستند وتدفق الإدخال
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
هنا نشير الشيفرة إلى المجلد الذي يحتوي على ملف EPS المصدر ونفتح تدفقًا للقراءة.

### الخطوة 2: تهيئة كائن PsDocument
فئة `PsDocument` تمثل ملف EPS في الذاكرة، مما يتيح لك قراءة وتعديل خصائصه.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
يمنحك الكائن إمكانية الوصول إلى صندوق الحدود الأصلي وبيانات تعريفية أخرى.

### الخطوة 3: استخراج صندوق الحدود الأولي
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
استخراج صندوق الحدود الأصلي يزودك بإحداثيات المنطقة المرئية الحالية – مفيد لتحديد مقدار القص المطلوب.

### الخطوة 4: إنشاء تدفق الإخراج
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
نفتح تدفقًا حيث سيُكتب ملف EPS المقصوص.

### الخطوة 5: تعريف صندوق حدود جديد والقص
`cropEps` هي طريقة تقص المستند إلى صندوق حدود جديد وتكتب النتيجة إلى تدفق الإخراج.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
قدّم الإحداثيات الأربعة (x السفلية اليسرى، y السفلية اليسرى، x العليا اليمنى، y العليا اليمنى) التي تحدد المنطقة التي تريد الاحتفاظ بها. تقوم الطريقة بتنفيذ القص وتكتب النتيجة إلى `output_crop.eps`.

## المشكلات الشائعة والحلول
- **إحداثيات غير صحيحة:** يستخدم EPS النقاط (1/72 بوصة). إذا كان القص غير دقيق، تحقق من تحويل الوحدات.  
- **أخطاء ملف غير موجود:** تأكد أن `dataDir` ينتهي بفاصل المسار المناسب (`/` أو `\`).  
- **استثناءات الترخيص:** تشغيل الشيفرة بدون ترخيص صالح قد يضيف علامة مائية إلى الناتج. طبّق الترخيص المؤقت أو الدائم قبل الاستخدام في الإنتاج.  
- **استخدام الذاكرة للملفات الكبيرة:** للملفات التي تتجاوز 200 MB، زد حجم كومة JVM (`-Xmx2g`) لتجنب `OutOfMemoryError`.  
- **مساحات بيضاء غير متوقعة:** بعض ملفات EPS تحتوي على تعليقات مخفية تؤثر على صندوق الحدود؛ استخدم `PsDocument.getPageInfo().clearComments()` قبل القص إذا لزم الأمر.

## الأسئلة المتكررة

**س: هل Aspose.Page متوافق مع Java 8؟**  
ج: نعم، يعمل Aspose.Page مع Java 8 وأي إصدار أحدث.

**س: هل يمكنني استخدام Aspose.Page في مشاريع تجارية؟**  
ج: بالتأكيد. يتطلب الترخيص التجاري للنشر في بيئات الإنتاج. يمكنك الحصول عليه من [صفحة شراء Aspose](https://purchase.aspose.com/buy).

**س: أين يمكنني العثور على موارد إضافية ودعم المجتمع؟**  
ج: زر منتدى [Aspose.Page الرسمي](https://forum.aspose.com/c/page/39) للمناقشات، عينات الشيفرة، ونصائح حل المشكلات.

**س: هل هناك نسخة تجريبية مجانية للاختبار؟**  
ج: نعم، يمكنك تحميل نسخة تجريبية مجانية من Aspose.Page من صفحة الإصدارات [Aspose.Page releases page](https://releases.aspose.com/).

**س: كيف أحصل على ترخيص مؤقت للتقييم قصير الأمد؟**  
ج: يمكن طلب ترخيص مؤقت عبر بوابة الترخيص [temporary license request page](https://purchase.aspose.com/temporary-license/).

## الخلاصة
أنت الآن تعرف **كيفية قص ملفات EPS** في Java باستخدام Aspose.Page **لتقليل حجم ملف EPS**. عبر تعريف صندوق حدود مخصص واستدعاء `cropEps`، يمكنك قص الهوامش غير المرغوبة أو عزل أجزاء محددة من رسم EPS ببضع أسطر من الشيفرة. دمج هذا المقتطف في خطوط معالجة المستندات الخاصة بك يتيح أتمتة تعديل EPS، **قص صور EPS**، و**تقليل محتوى ملف EPS** بفعالية. بفضل دعم Aspose.Page الواسع للعديد من الصيغ ومحركه عالي الأداء، يمكنك معالجة مئات الملفات دفعةً دون التضحية بالسرعة أو الجودة.

---

**آخر تحديث:** 2026-12-25  
**تم الاختبار مع:** Aspose.Page for Java 24.11  
**المؤلف:** Aspose

## الدروس ذات الصلة

- [How to Resize EPS Files in Java with Aspose.Page](/page/java/manipulation-eps/resize/)
- [Convert EPS to PNG with Aspose.Page Java (Metered License)](/page/java/license-management/set-metered-license/)
- [Aspose Page Java Tutorial – Add XMP Metadata to EPS Files](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< blocks/products/pf/backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}