---
date: 2026-12-24
description: เรียนรู้วิธีลดขนาดไฟล์ EPS โดยการตัดไฟล์ EPS ใน Java ด้วย Aspose.Page
  – คู่มือแบบขั้นตอนที่แสดงวิธีการตัด EPS, ตัดภาพ EPS และตัดไฟล์ EPS
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- how to crop eps
- crop eps image
- how to trim eps
lastmod: 2026-12-24
linktitle: ตัดไฟล์ EPS ใน Java
og_description: เรียนรู้วิธีลดขนาดไฟล์ EPS โดยการตัดไฟล์ EPS ใน Java ด้วย Aspose.Page
  – คู่มือเร็วพร้อมโค้ดและเคล็ดลับที่แสดงวิธีการตัด EPS, ตัดภาพ EPS และตัดไฟล์ EPS
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: วิธีลดขนาดไฟล์ EPS โดยการตัดไฟล์ EPS ใน Java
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
title: วิธีตัดไฟล์ EPS ใน Java เพื่อลดขนาดไฟล์ EPS
url: /th/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีตัดไฟล์ EPS ใน Java เพื่อลดขนาดไฟล์ EPS

## บทนำ
หากคุณต้องการ **crop EPS** ไฟล์โดยโปรแกรมในแอปพลิเคชัน Java และต้องการ **reduce EPS file size** คุณมาถูกที่แล้ว ในบทแนะนำนี้เราจะอธิบายขั้นตอนทั้งหมดของการตัดภาพ EPS ด้วยไลบรารี Aspose.Page for Java ที่ทรงพลัง เมื่อจบคู่มือคุณจะเข้าใจว่าการตัด EPS มีความสำคัญอย่างไร ดูโค้ดที่ต้องใช้ได้อย่างชัดเจน และพร้อมที่จะผสานโซลูชันนี้เข้ากับโครงการของคุณ

## คำตอบสั้น
- **What library handles EPS cropping in Java?** Aspose.Page for Java.  
- **How long does a basic crop take to implement?** Approximately 5‑10 minutes.  
- **Do I need a license for development?** A free trial works for evaluation; a commercial license is required for production.  
- **Which Java versions are supported?** Java 8 and newer.  
- **Can I define any custom bounding box?** Yes – you provide the coordinates you need.

## EPS cropping คืออะไรและทำไมต้องใช้?
การตัด EPS สร้าง bounding box ใหม่ที่กำหนดบริเวณที่มองเห็นของไฟล์ EPS โดยการตัดส่วนที่เป็นช่องว่างที่ไม่ต้องการ คุณจะลดจำนวนไบต์ของไฟล์ทันทีและทำให้การจัดการเลย์เอาต์ต่อไปทำนายได้ง่ายขึ้น การดำเนินการนี้ไม่ทำให้ข้อมูลเวกเตอร์เดิมเปลี่ยนแปลง; มันเพียงแค่จำกัดสิ่งที่แสดงผล ซึ่งเป็นเหตุผลที่เป็นวิธีที่ปลอดภัยในการ **reduce EPS file size** โดยไม่สูญเสียคุณภาพ.

## ทำไมต้องตัดไฟล์ EPS?
การตัดไฟล์ EPS ทำให้คุณ **shrink file size by up to 30 %**, กำจัดขอบที่เหลือเกิน และทำให้กราฟิกเป็นมาตรฐานสำหรับกระบวนการประมวลผลแบบชุด นอกจากนี้ยังทำให้การเรนเดอร์บนอุปกรณ์ที่ใช้พลังงานต่ำเร็วขึ้นเนื่องจากต้องประมวลผลข้อมูลน้อยลง ในสถานการณ์การสร้างเอกสารขนาดใหญ่ การลดนี้อาจแปลเป็นการประหยัดหลายกิกะไบต์ในสินทรัพย์หลายพันรายการ.

## ข้อกำหนดเบื้องต้น
- **Aspose.Page for Java** library installed – download it from the official page [Aspose.Page for Java release page](https://releases.aspose.com/page/java/).  
- **Java Development Kit (JDK)** 8 or later installed on your machine.  
- **โฟลเดอร์** เพื่อเก็บไฟล์ EPS อินพุต (`input.eps`) และไฟล์ที่ถูกตัด (`output_crop.eps`).

## นำเข้าแพ็กเกจ
ขั้นแรก ให้นำเข้าคลาส Java ที่จำเป็น ส่วนโค้ดตัวอย่างนี้จะคงเหมือนเดิมตามบทแนะนำต้นฉบับ:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## วิธีตัดภาพ EPS ใน Java
โหลด EPS ต้นฉบับของคุณ กำหนด bounding box ใหม่ และเรียก API การตัด – การดำเนินการทั้งหมดเสร็จในห้าขั้นตอนสั้นๆ คุณสามารถทำการตัดได้ด้วยการเรียกเมธอดไม่กี่ครั้ง และไลบรารีจะจัดการการคำนวณพิกัดระดับต่ำทั้งหมดให้คุณ ดังนั้นคุณไม่จำเป็นต้องแก้ไขไวยากรณ์ EPS ด้วยตนเอง.

### ขั้นตอนที่ 1: ตั้งค่าไดเรกทอรีเอกสารและสตรีมอินพุต
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
ที่นี่เรากำหนดโค้ดให้ชี้ไปยังโฟลเดอร์ที่เก็บไฟล์ EPS ต้นฉบับและเปิดสตรีมเพื่ออ่านไฟล์นั้น.

### ขั้นตอนที่ 2: เริ่มต้นอ็อบเจ็กต์ PsDocument
คลาส `PsDocument` เป็นอ็อบเจ็กต์ระดับบนของ Aspose.Page ที่แทนไฟล์ EPS หนึ่งไฟล์ในหน่วยความจำ หลังจากสร้างอ็อบเจ็กต์แล้ว การอ่านและเขียนทั้งหมดจะดำเนินผ่านอ็อบเจ็กต์นี้.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
อ็อบเจ็กต์นี้ให้คุณเข้าถึง bounding box ดั้งเดิมและเมตาดาต้าอื่นๆ.

### ขั้นตอนที่ 3: ดึง bounding box เริ่มต้น
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
การดึง bounding box ดั้งเดิมจะให้พิกัดของพื้นที่ที่มองเห็นในปัจจุบัน – มีประโยชน์สำหรับการตัดสินใจว่าต้องตัดส่วนใดออกเท่าไหร่.

### ขั้นตอนที่ 4: สร้างสตรีมเอาต์พุต
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
เราจะเปิดสตรีมที่ EPS ที่ถูกตัดจะถูกเขียนลงไป.

### ขั้นตอนที่ 5: กำหนด bounding box ใหม่และตัด
เมธอด `cropEps` จะตัดเอกสารให้เข้ากับ bounding box ใหม่และเขียนผลลัพธ์ลงสตรีมเอาต์พุต.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
ระบุพิกัดสี่ค่า (x ซ้ายล่าง, y ซ้ายล่าง, x ขวาบน, y ขวาบน) ที่กำหนดพื้นที่ที่คุณต้องการเก็บ เมธอดจะทำการตัดและเขียนผลลัพธ์ไปยัง `output_crop.eps`.

## ปัญหาทั่วไปและวิธีแก้
- **Incorrect coordinates:** EPS ใช้หน่วย points (1/72 inch). หากการตัดดูผิดพลาด ให้ตรวจสอบการแปลงหน่วยอีกครั้ง.  
- **File not found errors:** ตรวจสอบให้แน่ใจว่า `dataDir` ลงท้ายด้วยตัวคั่นเส้นทางที่เหมาะสม (`/` หรือ `\`).  
- **License exceptions:** การรันโค้ดโดยไม่มีไลเซนส์ที่ถูกต้องอาจทำให้มีลายน้ำบนผลลัพธ์ ใช้ไลเซนส์ชั่วคราวหรือถาวรก่อนใช้งานในผลิตภัณฑ์.  
- **Large‑file handling:** Aspose.Page สามารถประมวลผลไฟล์ EPS ขนาดใหญ่กว่า 200 MB โดยไม่ต้องโหลดเอกสารทั้งหมดเข้าสู่หน่วยความจำ ซึ่งช่วยลดการใช้หน่วยความจำในงานแบตช์.

## คำถามที่พบบ่อย

**Q: Aspose.Page รองรับ Java 8 หรือไม่?**  
A: ใช่, Aspose.Page ทำงานกับ Java 8 และเวอร์ชันที่ใหม่กว่าใดๆ  

**Q: ฉันสามารถใช้ Aspose.Page สำหรับโครงการเชิงพาณิชย์ได้หรือไม่?**  
A: แน่นอน. จำเป็นต้องมีไลเซนส์เชิงพาณิชย์สำหรับการใช้งานในผลิตภัณฑ์ คุณสามารถซื้อได้จาก [Aspose purchase page](https://purchase.aspose.com/buy).

**Q: ฉันจะหาแหล่งข้อมูลเพิ่มเติมและการสนับสนุนจากชุมชนได้จากที่ไหน?**  
A: เยี่ยมชม [Aspose.Page forum](https://forum.aspose.com/c/page/39) อย่างเป็นทางการเพื่อดูการสนทนา ตัวอย่างโค้ด และเคล็ดลับการแก้ปัญหา.

**Q: มีการทดลองใช้ฟรีสำหรับการทดสอบหรือไม่?**  
A: มี, คุณสามารถดาวน์โหลดการทดลองใช้ฟรีของ Aspose.Page จากหน้า releases [Aspose.Page releases page](https://releases.aspose.com/).

**Q: ฉันจะขอรับไลเซนส์ชั่วคราวสำหรับการประเมินระยะสั้นได้อย่างไร?**  
A: สามารถขอไลเซนส์ชั่วคราวจากพอร์ทัลการให้ไลเซนส์ [temporary license request page](https://purchase.aspose.com/temporary-license/).

## สรุป
ตอนนี้คุณรู้แล้วว่า **how to crop EPS** ไฟล์ใน Java ด้วย Aspose.Page เพื่อ **reduce EPS file size**. โดยการกำหนด bounding box ที่กำหนดเองและเรียก `cropEps` คุณสามารถตัดขอบที่ไม่ต้องการหรือแยกส่วนเฉพาะของกราฟิก EPS ด้วยเพียงไม่กี่บรรทัดของโค้ด ผสานส่วนโค้ดนี้เข้ากับกระบวนการประมวลผลเอกสารที่ใหญ่ขึ้นของคุณเพื่อทำให้การจัดการ EPS เป็นอัตโนมัติ, **crop EPS image** assets, และ **trim EPS file** อย่างมีประสิทธิภาพ.

---

**อัปเดตล่าสุด:** 2026-12-24  
**ทดสอบด้วย:** Aspose.Page for Java 24.11  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [วิธีปรับขนาดไฟล์ EPS ใน Java ด้วย Aspose.Page](/page/java/manipulation-eps/resize/)
- [แปลง EPS เป็น PNG ด้วย Aspose.Page Java (Metered License)](/page/java/license-management/set-metered-license/)
- [บทแนะนำ Aspose Page Java – เพิ่มเมตาดาต้า XMP ให้ไฟล์ EPS](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}