---
date: 2026-12-25
description: เรียนรู้วิธีการลดขนาดไฟล์ EPS โดยการ crop ไฟล์ EPS ใน Java ด้วย Aspose.Page
  – คู่มือขั้นตอนที่แสดงวิธีการ crop eps, crop eps image และ trim eps file.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- how to crop eps
- Aspose.Page Java
- eps cropping java
lastmod: 2026-12-25
linktitle: Crop ไฟล์ EPS ใน Java
og_description: เรียนรู้วิธีการลดขนาดไฟล์ EPS โดยการ crop ไฟล์ EPS ใน Java ด้วย Aspose.Page
  – คู่มือสั้นพร้อม code และเคล็ดลับที่ช่วยคุณ trim graphics และ shrink file size
  อย่างมีประสิทธิภาพ.
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: วิธีการ crop ไฟล์ EPS ใน Java เพื่อลดขนาดไฟล์ EPS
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
title: วิธีการ crop ไฟล์ EPS ใน Java เพื่อลดขนาดไฟล์ EPS
url: /th/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีตัด EPS ไฟล์ใน Java เพื่อลดขนาดไฟล์ EPS

## บทนำ
หากคุณต้องการ **crop EPS** ไฟล์โดยอัตโนมัติในแอปพลิเคชัน Java และต้องการ **reduce EPS file size** คุณมาถูกที่แล้ว ในบทแนะนำนี้เราจะพาคุณผ่านกระบวนการตัดภาพ EPS ทั้งหมดโดยใช้ไลบรารี Aspose.Page for Java ที่ทรงพลัง เมื่อจบคู่มือคุณจะเข้าใจเหตุผลที่การตัด EPS มีความสำคัญ, ดูโค้ดที่ต้องใช้, และพร้อมที่จะผสานโซลูชันนี้เข้ากับโครงการของคุณ

## คำตอบอย่างรวดเร็ว
- **ไลบรารีใดที่จัดการการตัด EPS ใน Java?** Aspose.Page for Java.  
- **การทำการตัดพื้นฐานใช้เวลานานเท่าไหร่ในการดำเนินการ?** ประมาณ 5‑10 นาที.  
- **ฉันต้องการไลเซนส์สำหรับการพัฒนาหรือไม่?** การทดลองใช้ฟรีเพียงพอสำหรับการประเมิน; จำเป็นต้องมีไลเซนส์เชิงพาณิชย์สำหรับการใช้งานจริง.  
- **เวอร์ชัน Java ใดที่รองรับ?** Java 8 และใหม่กว่า.  
- **ฉันสามารถกำหนด bounding box ที่กำหนดเองได้หรือไม่?** ได้ – คุณระบุพิกัดที่ต้องการ.  

## EPS cropping คืออะไรและทำไมต้องใช้?
การทำ EPS cropping จะสร้าง bounding box ใหม่ที่กำหนดพื้นที่ที่มองเห็นได้ของไฟล์ EPS มันช่วยให้คุณตัดส่วนที่เป็นพื้นที่ว่างที่ไม่จำเป็นออก, แยกกราฟิกที่ต้องการ, และโดยผลให้ **reduce EPS file size** ในขณะที่คงเนื้อหาภาพไว้ครบถ้วน โดยการกำหนด bounding box ใหม่คุณจะหลีกเลี่ยงการฝังขอบว่างที่ทำให้ไฟล์บวมขึ้น ทำให้ไฟล์ PDF หรือรายงานต่อไปมีขนาดกะทัดรัดและเรนเดอร์เร็วขึ้น

## ทำไมต้องตัด EPS ไฟล์?
การตัด EPS ไฟล์ทำให้คุณ **shrink file size by up to 30 %**, กำจัดขอบส่วนเกิน, และทำให้กราฟิกเป็นมาตรฐานสำหรับกระบวนการประมวลผลเป็นชุด สิ่งนี้มีคุณค่าสูงเมื่อคุณต้องฝังหลายสิบไฟล์ EPS ลงใน PDF ไฟล์เดียว, หรือเมื่อคุณส่งกราฟิกไปยังอุปกรณ์ที่มีพลังงานต่ำที่แต่ละกิโลไบต์มีความสำคัญ การลดขนาดนี้ยังช่วยเร่งการถ่ายโอนข้อมูลผ่านเครือข่ายและปรับปรุงเวลาโหลดเอกสารโดยรวม

## ข้อกำหนดเบื้องต้น
ก่อนที่เราจะลงลึกในโค้ด, โปรดตรวจสอบว่าคุณมี:

- **Aspose.Page for Java** library installed – download it from the official page [Aspose.Page for Java release page](https://releases.aspose.com/page/java/) or from the main [Aspose.Page releases page](https://releases.aspose.com/).  
- **Java Development Kit (JDK)** 8 หรือใหม่กว่า ติดตั้งบนเครื่องของคุณ.  
- **โฟลเดอร์** เพื่อเก็บไฟล์ EPS อินพุตของคุณ (`input.eps`) และไฟล์ที่ถูกตัดผลลัพธ์ (`output_crop.eps`).  

## นำเข้าแพ็กเกจ
แรกเริ่ม, นำเข้าคลาส Java ที่จำเป็น ส่วนโค้ดนี้คงเหมือนเดิมกับบทแนะนำต้นฉบับ:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## วิธีตัดภาพ EPS ใน Java
โหลด EPS ต้นฉบับของคุณ, กำหนด bounding box ใหม่, และเรียกใช้ API การตัด – การดำเนินการทั้งหมดเสร็จสิ้นในห้าขั้นตอนสั้นๆ

### ขั้นตอนที่ 1: ตั้งค่าไดเรกทอรีเอกสารและสตรีมอินพุต
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
ที่นี่เราให้โค้ดชี้ไปยังโฟลเดอร์ที่เก็บไฟล์ EPS ต้นฉบับของเราและเปิดสตรีมเพื่ออ่านไฟล์นั้น.

### ขั้นตอนที่ 2: เริ่มต้นอ็อบเจ็กต์ PsDocument
คลาส `PsDocument` แทนไฟล์ EPS ในหน่วยความจำ, ทำให้คุณสามารถอ่านและแก้ไขคุณสมบัติต่างๆ ของมันได้.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
อ็อบเจ็กต์นี้ให้คุณเข้าถึง bounding box ดั้งเดิมและเมตาดาต้าอื่นๆ.

### ขั้นตอนที่ 3: ดึงกล่องขอบเขตเริ่มต้น
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
การดึง bounding box ดั้งเดิมจะให้พิกัดของพื้นที่ที่มองเห็นในปัจจุบัน – มีประโยชน์สำหรับการตัดสินใจว่าต้องตัดเท่าไหร่.

### ขั้นตอนที่ 4: สร้างสตรีมเอาต์พุต
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
เราเปิดสตรีมที่ EPS ที่ถูกตัดจะถูกเขียนลงไป.

### ขั้นตอนที่ 5: กำหนดกล่องขอบเขตใหม่และตัด
เมธอด `cropEps` ตัดเอกสารให้เข้ากับ bounding box ใหม่และเขียนผลลัพธ์ไปยังสตรีมเอาต์พุต.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
ระบุพิกัดสี่ค่า (lower‑left x, lower‑left y, upper‑right x, upper‑right y) ที่กำหนดพื้นที่ที่คุณต้องการเก็บ เมธอดจะทำการตัดและเขียนผลลัพธ์ไปยัง `output_crop.eps`.

## ปัญหาทั่วไปและวิธีแก้
- **Incorrect coordinates:** EPS ใช้หน่วย points (1/72 inch). หากการตัดดูผิดพลาด, ตรวจสอบการแปลงหน่วยอีกครั้ง.  
- **File not found errors:** ตรวจสอบให้แน่ใจว่า `dataDir` ลงท้ายด้วยตัวคั่นพาธที่เหมาะสม (`/` หรือ `\`).  
- **License exceptions:** การรันโค้ดโดยไม่มีไลเซนส์ที่ถูกต้องอาจทำให้มีลายน้ำในผลลัพธ์. ใช้ไลเซนส์ชั่วคราวหรือถาวรก่อนการใช้งานจริง.

## คำถามที่พบบ่อย

**Q: Aspose.Page รองรับ Java 8 หรือไม่?**  
A: ใช่, Aspose.Page ทำงานกับ Java 8 และเวอร์ชันที่ใหม่กว่าใดๆ  

**Q: ฉันสามารถใช้ Aspose.Page สำหรับโครงการเชิงพาณิชย์ได้หรือไม่?**  
A: แน่นอน. จำเป็นต้องมีไลเซนส์เชิงพาณิชย์สำหรับการใช้งานจริง. คุณสามารถรับได้จาก [Aspose purchase page](https://purchase.aspose.com/buy).  

**Q: ฉันจะหาแหล่งข้อมูลเพิ่มเติมและการสนับสนุนจากชุมชนได้ที่ไหน?**  
A: เยี่ยมชม [Aspose.Page forum](https://forum.aspose.com/c/page/39) อย่างเป็นทางการเพื่อการสนทนา, ตัวอย่างโค้ด, และเคล็ดลับการแก้ปัญหา.  

**Q: มีการทดลองใช้ฟรีสำหรับการทดสอบหรือไม่?**  
A: มี, คุณสามารถดาวน์โหลดการทดลองใช้ฟรีของ Aspose.Page จากหน้า releases [Aspose.Page releases page](https://releases.aspose.com/page/java/).  

**Q: ฉันจะขอไลเซนส์ชั่วคราวสำหรับการประเมินระยะสั้นได้อย่างไร?**  
A: สามารถขอไลเซนส์ชั่วคราวได้จากพอร์ทัลการให้ไลเซนส์ [temporary license request page](https://purchase.aspose.com/temporary-license/).  

## สรุป
ตอนนี้คุณรู้แล้วว่า **how to crop EPS** ไฟล์ใน Java ด้วย Aspose.Page เพื่อ **reduce EPS file size**. ด้วยการกำหนด bounding box ที่กำหนดเองและเรียก `cropEps`, คุณสามารถตัดขอบที่ไม่ต้องการหรือแยกส่วนเฉพาะของกราฟิก EPS ได้ด้วยไม่กี่บรรทัดของโค้ด. ผสานส่วนโค้ดนี้เข้ากับกระบวนการประมวลผลเอกสารที่ใหญ่ขึ้นเพื่อทำให้การจัดการ EPS เป็นอัตโนมัติ, **crop EPS image** assets, และ **trim EPS file** อย่างมีประสิทธิภาพ.

---

**อัปเดตล่าสุด:** 2026-12-25  
**ทดสอบด้วย:** Aspose.Page for Java 24.11  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [วิธีปรับขนาดไฟล์ EPS ใน Java ด้วย Aspose.Page](/page/java/manipulation-eps/resize/)
- [แปลง EPS เป็น PNG ด้วย Aspose.Page Java (Metered License)](/page/java/license-management/set-metered-license/)
- [บทแนะนำ Aspose Page Java – เพิ่ม XMP Metadata ให้ไฟล์ EPS](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}