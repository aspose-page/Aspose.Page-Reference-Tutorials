---
date: 2026-12-25
description: เรียนรู้วิธีลดขนาดไฟล์ EPS โดยการครอบไฟล์ EPS ใน Java ด้วย Aspose.Page
  – คู่มือขั้นตอนที่แสดงวิธีการครอบ eps, ครอบภาพ eps และตัดไฟล์ eps
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- crop eps java
- Aspose.Page Java
- EPS cropping Java
lastmod: 2026-12-25
linktitle: ครอบไฟล์ EPS ใน Java
og_description: เรียนรู้วิธีลดขนาดไฟล์ EPS โดยการครอบไฟล์ EPS ใน Java ด้วย Aspose.Page
  คู่มือนี้จะพาคุณผ่านโค้ดที่แม่นยำ อธิบายเหตุผลที่การครอบสำคัญ และแสดงเคล็ดลับในการจัดการกราฟิกขนาดใหญ่อย่างมีประสิทธิภาพ
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: วิธีการครอบไฟล์ EPS ใน Java เพื่อลดขนาดไฟล์ EPS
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
title: วิธีการครอบไฟล์ EPS ใน Java เพื่อลดขนาดไฟล์ EPS
url: /th/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีตัดไฟล์ EPS ใน Java เพื่อลดขนาดไฟล์ EPS

## บทนำ
หากคุณต้องการ **crop EPS** ไฟล์โดยโปรแกรมในแอปพลิเคชัน Java และต้องการ **reduce EPS file size** คุณมาถูกที่แล้ว ในบทแนะนำนี้เราจะพาคุณผ่านกระบวนการทั้งหมดของการตัดภาพ EPS ด้วยไลบรารี Aspose.Page for Java ที่ทรงพลัง เมื่อจบคู่มือคุณจะเข้าใจว่าการตัด EPS มีความสำคัญอย่างไร ดูโค้ดที่ต้องใช้ได้อย่างชัดเจน และพร้อมที่จะผสานโซลูชันนี้เข้ากับโครงการของคุณ

## คำตอบสั้น
- **ไลบรารีใดจัดการการตัด EPS ใน Java?** Aspose.Page for Java.  
- **ใช้เวลานานเท่าไหร่ในการทำการตัดพื้นฐาน?** Approximately 5‑10 minutes.  
- **ฉันต้องการไลเซนส์สำหรับการพัฒนาหรือไม่?** A free trial works for evaluation; a commercial license is required for production.  
- **เวอร์ชัน Java ใดที่รองรับ?** Java 8 and newer.  
- **ฉันสามารถกำหนด bounding box แบบกำหนดเองได้หรือไม่?** Yes – you provide the coordinates you need.  
- **ฉันคาดว่าจะลดขนาดได้เท่าใด?** Up to 30 % smaller files when you trim excessive whitespace.  
- **Aspose.Page รองรับไฟล์ EPS ขนาดใหญ่หรือไม่?** Yes, it can process documents up to 500 MB without loading the whole file into memory.

## EPS cropping คืออะไรและทำไมต้องใช้?
**EPS cropping creates a new bounding box that defines the visible region of an EPS file.** มันลบขอบเขตที่ไม่ได้ใช้และแยกพื้นที่กราฟิกที่คุณต้องการจริงๆ โดยการกำหนด bounding box ใหม่คุณจะ **reduce EPS file size** โดยตรง ซึ่งช่วยเร่งการประมวลผลต่อเนื่อง ลดค่าใช้จ่ายการจัดเก็บ และปรับปรุงประสิทธิภาพการเรนเดอร์บนอุปกรณ์ที่มีพลังงานต่ำ

## ทำไมต้องตัดไฟล์ EPS?
การตัดไฟล์ EPS ช่วยให้คุณ **shrink file size by up to 30 %**, กำจัดขอบเขตส่วนเกิน และทำให้กราฟิกเป็นมาตรฐานสำหรับกระบวนการประมวลผลแบบชุด มันมีคุณค่าเป็นพิเศษเมื่อฝังหลายสิบไฟล์ EPS ลงใน PDF เดียว, สร้างเอกสารพร้อมพิมพ์, หรือส่งกราฟิกให้กับลูกค้าโมบายที่แบนด์วิธจำกัด

## ทำไมต้องใช้ Aspose.Page สำหรับการตัด EPS?
Aspose.Page for Java รองรับ **30+ vector and raster formats** (รวมถึง EPS, PDF, SVG, AI) และสามารถประมวลผลไฟล์ได้ถึง **500 MB** โดยไม่ต้องโหลดเอกสารทั้งหมดเข้าสู่หน่วยความจำ ไลบรารีนี้ให้ API เดียวที่เป็น fluent ซึ่งทำงานบน Windows, Linux, และ macOS ทำให้เป็นตัวเลือกที่น่าเชื่อถือสำหรับโซลูชันองค์กรแบบข้ามแพลตฟอร์ม

## ข้อกำหนดเบื้องต้น
ก่อนที่เราจะลงลึกไปในโค้ด โปรดตรวจสอบว่าคุณมี:

- ไลบรารี **Aspose.Page for Java** ติดตั้งแล้ว – ดาวน์โหลดจากหน้าอย่างเป็นทางการ [Aspose.Page for Java release page](https://releases.aspose.com/page/java/).  
- **Java Development Kit (JDK)** เวอร์ชัน 8 หรือใหม่กว่า ติดตั้งบนเครื่องของคุณ  
- **โฟลเดอร์** เพื่อเก็บไฟล์ EPS เข้าของคุณ (`input.eps`) และไฟล์ที่ถูกตัดผลลัพธ์ (`output_crop.eps`)  
- ตัวเลือก: ไฟล์ลิขสิทธิ์ Aspose.Page ที่ถูกต้อง หากคุณวางแผนรันโค้ดในสภาพการผลิต

## นำเข้าแพ็กเกจ
ขั้นแรก ให้นำเข้าคลาส Java ที่จำเป็น ส่วนโค้ดนี้จะคงเหมือนเดิมตามบทแนะนำต้นฉบับ:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## วิธีตัดภาพ EPS ใน Java
โหลด EPS ต้นฉบับของคุณ กำหนด bounding box ใหม่ และเรียก API การตัด – การดำเนินการทั้งหมดเสร็จในห้าขั้นตอนสั้น ๆ วิธีการด้านล่างจะอ่าน EPS, ตัดขอบว่างที่ไม่ต้องการ, และเขียนผลลัพธ์ที่ถูกตัดลงไฟล์ใหม่ โดยยังคงคุณภาพเวกเตอร์เดิมไว้

## วิธีลดขนาดไฟล์ EPS ด้วยการตัด EPS ใน Java?
คุณจะลดขนาดไฟล์โดยการโหลด EPS, ดึง bounding box ดั้งเดิม, กำหนดกล่องที่แคบลงซึ่งตัดขอบว่างออก, แล้วเรียก `cropEps`. API จะเขียนทับเฉพาะส่วนที่มองเห็นได้เท่านั้น ทำให้ไฟล์ผลลัพธ์มีคำสั่งวาดน้อยลงและส่วนหัวที่เล็กลง ส่งผลให้ไฟล์เบากว่าที่เห็นได้ชัดเจน

### ขั้นตอนที่ 1: ตั้งค่าไดเรกทอรีเอกสารและสตรีมอินพุต
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
ที่นี่เรากำหนดโค้ดให้ชี้ไปยังโฟลเดอร์ที่เก็บไฟล์ EPS ต้นฉบับของเราและเปิดสตรีมเพื่ออ่านไฟล์

### ขั้นตอนที่ 2: เริ่มต้นอ็อบเจ็กต์ PsDocument
`PsDocument` class แสดงไฟล์ EPS ในหน่วยความจำ ทำให้คุณสามารถอ่านและแก้ไขคุณสมบัติต่าง ๆ ของมันได้.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
อ็อบเจ็กต์นี้ให้คุณเข้าถึง bounding box ดั้งเดิมและเมตาดาต้าอื่น ๆ

### ขั้นตอนที่ 3: ดึง bounding box เริ่มต้น
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
การดึง bounding box ดั้งเดิมจะให้พิกัดของพื้นที่ที่มองเห็นในปัจจุบัน – เป็นประโยชน์ในการตัดสินใจว่าต้องตัดเท่าไหร่

### ขั้นตอนที่ 4: สร้างสตรีมเอาต์พุต
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
เราจะเปิดสตรีมที่ไฟล์ EPS ที่ถูกตัดจะถูกเขียนลงไป

### ขั้นตอนที่ 5: กำหนด bounding box ใหม่และตัด
`cropEps` เป็นเมธอดที่ตัดเอกสารให้เข้ากับ bounding box ใหม่และเขียนผลลัพธ์ไปยังสตรีมเอาต์พุต.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
ระบุพิกัดสี่ค่า (x ซ้ายล่าง, y ซ้ายล่าง, x ขวาบน, y ขวาบน) ที่กำหนดพื้นที่ที่คุณต้องการเก็บ เมธอดจะทำการตัดและเขียนผลลัพธ์ไปยัง `output_crop.eps`.

## ปัญหาทั่วไปและวิธีแก้
- **พิกัดไม่ถูกต้อง:** EPS ใช้หน่วยจุด (1/72 inch). หากการตัดดูแปลก ให้ตรวจสอบการแปลงหน่วยอีกครั้ง.  
- **ข้อผิดพลาดไฟล์ไม่พบ:** ตรวจสอบว่า `dataDir` ลงท้ายด้วยตัวคั่นพาธที่เหมาะสม (`/` หรือ `\`).  
- **ข้อยกเว้นลิขสิทธิ์:** การรันโค้ดโดยไม่มีลิขสิทธิ์ที่ถูกต้องอาจเพิ่มลายน้ำในผลลัพธ์ ใช้ลิขสิทธิ์ชั่วคราวหรือถาวรก่อนใช้งานในผลิตภัณฑ์.  
- **การใช้หน่วยความจำไฟล์ขนาดใหญ่:** สำหรับไฟล์ที่ใหญ่กว่า 200 MB ให้เพิ่มขนาด heap ของ JVM (`-Xmx2g`) เพื่อหลีกเลี่ยง `OutOfMemoryError`.  
- **ช่องว่างที่ไม่คาดคิด:** บางไฟล์ EPS มีคอมเมนต์ซ่อนที่ส่งผลต่อ bounding box; ใช้ `PsDocument.getPageInfo().clearComments()` ก่อนทำการตัดหากจำเป็น.

## คำถามที่พบบ่อย

**Q: Aspose.Page รองรับ Java 8 หรือไม่?**  
A: ใช่, Aspose.Page ทำงานกับ Java 8 และเวอร์ชันที่ใหม่กว่า

**Q: ฉันสามารถใช้ Aspose.Page สำหรับโครงการเชิงพาณิชย์ได้หรือไม่?**  
A: แน่นอน. จำเป็นต้องมีลิขสิทธิ์เชิงพาณิชย์สำหรับการใช้งานในผลิตภัณฑ์ คุณสามารถซื้อได้จาก [Aspose purchase page](https://purchase.aspose.com/buy).

**Q: ฉันจะหาแหล่งข้อมูลเพิ่มเติมและการสนับสนุนจากชุมชนได้จากที่ไหน?**  
A: เยี่ยมชม [Aspose.Page forum](https://forum.aspose.com/c/page/39) อย่างเป็นทางการสำหรับการสนทนา ตัวอย่างโค้ด และเคล็ดลับการแก้ปัญหา

**Q: มีรุ่นทดลองฟรีสำหรับการทดสอบหรือไม่?**  
A: มี, คุณสามารถดาวน์โหลดรุ่นทดลองฟรีของ Aspose.Page จากหน้า releases [Aspose.Page releases page](https://releases.aspose.com/).

**Q: ฉันจะขอรับลิขสิทธิ์ชั่วคราวสำหรับการประเมินระยะสั้นได้อย่างไร?**  
A: สามารถขอรับลิขสิทธิ์ชั่วคราวได้จากพอร์ทัลลิขสิทธิ์ [temporary license request page](https://purchase.aspose.com/temporary-license/).

## สรุป
ตอนนี้คุณรู้แล้วว่า **how to crop EPS** ไฟล์ใน Java ด้วย Aspose.Page เพื่อ **reduce EPS file size**. โดยการกำหนด bounding box แบบกำหนดเองและเรียก `cropEps` คุณสามารถตัดขอบที่ไม่ต้องการหรือแยกส่วนเฉพาะของกราฟิก EPS ได้ด้วยไม่กี่บรรทัดของโค้ด ผสานสคริปต์นี้เข้ากับกระบวนการประมวลผลเอกสารที่ใหญ่ขึ้นเพื่ออัตโนมัติการจัดการ EPS, **crop EPS image** assets, และ **trim EPS file** อย่างมีประสิทธิภาพ ด้วยการสนับสนุนรูปแบบที่กว้างขวางและเอนจินประสิทธิภาพสูงของ Aspose.Page คุณสามารถจัดการการทำงานเป็นชุดบนหลายร้อยไฟล์โดยไม่เสียความเร็วหรือคุณภาพ

---

**อัปเดตล่าสุด:** 2026-12-25  
**ทดสอบด้วย:** Aspose.Page for Java 24.11  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [วิธีปรับขนาดไฟล์ EPS ใน Java ด้วย Aspose.Page](/page/java/manipulation-eps/resize/)
- [แปลง EPS เป็น PNG ด้วย Aspose.Page Java (Metered License)](/page/java/license-management/set-metered-license/)
- [Aspose Page Java Tutorial – เพิ่ม XMP Metadata ให้ไฟล์ EPS](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< blocks/products/pf/backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}