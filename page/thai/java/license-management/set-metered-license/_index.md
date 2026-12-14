---
date: 2026-12-14
description: เรียนรู้วิธีใช้ Aspose.Page eps png conversion ใน Java, กำหนดค่า metered
  license, และเขียนโค้ด Java เพื่อสร้างไฟล์ PNG อย่างมีประสิทธิภาพ
images:
- /java/license-management/set-metered-license/og-image.png
keywords:
- aspose page eps png
- set aspose license java
- write png file java
lastmod: 2026-12-14
linktitle: ตั้งค่า Metered License ใน Java
og_description: Aspose.Page eps png conversion ใน Java ช่วยให้คุณเรนเดอร์ไฟล์ EPS
  เป็นภาพ PNG คุณภาพสูงด้วย metered license. ปฏิบัติตามคู่มือขั้นตอนต่อขั้นตอนนี้เพื่อกำหนดค่า
  licensing, แปลง, และเขียนไฟล์ PNG อย่างมีประสิทธิภาพ
og_image_alt: Guide showing Aspose.Page Java converting EPS to PNG with metered license
og_title: วิธีใช้ Aspose.Page eps png conversion ใน Java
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
title: วิธีใช้ Aspose.Page eps png conversion ใน Java
url: /th/java/license-management/set-metered-license/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีใช้การแปลง Aspose.Page eps png ใน Java

## บทนำ
หากคุณต้องการ **บันทึก EPS เป็น PNG** ในแอปพลิเคชัน Java พร้อมการจัดการลิขสิทธิ์ที่ง่าย คุณมาถูกที่แล้ว บทแนะนำนี้จะพาคุณผ่านการกำหนด **เมตริกลิขสิทธิ์** สำหรับ Aspose.Page การโหลดไฟล์ EPS (Encapsulated PostScript) และการแปลงเป็นภาพ PNG เมื่อเสร็จสิ้นคุณจะเข้าใจวิธี **เรนเดอร์ EPS เป็น PNG อย่างมีประสิทธิภาพ** และวิธี **เขียนโค้ด Java เพื่อบันทึกไฟล์ PNG** ที่ทำงานได้อย่างเชื่อถือในสภาพแวดล้อมการผลิต

## คำตอบสั้น
- **“บันทึก EPS เป็น PNG” หมายความว่าอย่างไร?** มันแปลงไฟล์ EPS แบบเวกเตอร์เป็นภาพ PNG แบบแรสเตอร์ พร้อมรักษาความโปร่งใสและการบีบอัดแบบไม่มีการสูญเสีย  
- **ทำไมต้องใช้เมตริกลิขสิทธิ์?** คุณจ่ายเฉพาะหน้าที่ประมวลผล ซึ่งเหมาะกับงานที่มีปริมาณเปลี่ยนแปลง  
- **ต้องการการเชื่อมต่ออินเทอร์เน็ตหรือไม่?** ไม่จำเป็น คีย์เมตริกจะตรวจสอบภายใน JVM  
- **ต้องใช้ Java เวอร์ชันใด?** รองรับ Java 8 หรือสูงกว่าอย่างเต็มที่  
- **การตั้งค่าต้องใช้เวลานานเท่าไหร่?** ประมาณ 10 นาทีสำหรับการนำไปใช้พื้นฐาน

## “บันทึก EPS เป็น PNG” คืออะไร?
การบันทึก EPS เป็น PNG คือการแปลงเอกสาร Encapsulated PostScript แบบเวกเตอร์เป็นภาพ PNG แบบแรสเตอร์ พร้อมรักษาความโปร่งใสและการบีบอัดแบบไม่มีการสูญเสีย การแปลงนี้มีประโยชน์เมื่อคุณต้องการกราฟิกพร้อมใช้งานบนเว็บ รูปย่อ หรือพรีวิวที่สามารถแสดงในเบราว์เซอร์ใดก็ได้โดยไม่ต้องใช้ตัวแปล PostScript

## ทำไมต้องเรนเดอร์ EPS เป็น PNG ด้วย Aspose.Page?
Aspose.Page มี API แบบ pure‑Java ที่ทำการเรนเดอร์ไฟล์ EPS ด้วยความแม่นยำสูง รองรับ **กว่า 50** รูปแบบผลลัพธ์ และมีลิขสิทธิ์แบบเมตริกที่คุณจ่ายเฉพาะที่แปลงได้ ไลบรารีสามารถประมวลผลเอกสาร **หลายร้อยหน้า** ได้โดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ ทำให้การเรนเดอร์เร็วและแม่นยำบนแพลตฟอร์มใด ๆ ที่รองรับ JVM

## ข้อกำหนดเบื้องต้น
ก่อนเริ่มทำงาน ให้ตรวจสอบว่าคุณมี:

- ประสบการณ์พื้นฐานในการพัฒนา Java  
- ไลบรารี Aspose.Page ที่ดาวน์โหลดจาก [Aspose.Page Java download page](https://releases.aspose.com/page/java/)  
- คู่คีย์เมตริกสาธารณะและส่วนตัวจากบัญชี Aspose ของคุณ  

## นำเข้าแพ็กเกจ
คำสั่ง `import` จะนำคลาสที่จำเป็นเข้าสู่สโคป โปรดเก็บบล็อกนี้ไว้ตามที่แสดงเพื่อให้โค้ดคอมไพล์โดยไม่มีการเปลี่ยนแปลง

คลาสจาก `java.io` จัดการสตรีมไฟล์ ส่วนคลาสจาก Aspose.Page จัดการลิขสิทธิ์ การโหลดเอกสาร และการเรนเดอร์ภาพ

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import com.aspose.eps.ImageFormat;
import com.aspose.eps.PsDocument;
import com.aspose.eps.device.ImageSaveOptions;
```

## วิธีบันทึก EPS เป็น PNG ด้วย Aspose.Page Java?
โหลดไฟล์ EPS ของคุณ ตั้งค่าลิขสิทธิ์เมตริกผ่าน `MeteredLicense.setMeteredKey(publicKey, privateKey)` กำหนด `ImageSaveOptions` สำหรับ PNG เรนเดอร์เอกสารไปยัง `ImageDevice` และสุดท้ายเขียนอาร์เรย์ไบต์ที่ได้ลงดิสก์ ลำดับขั้นตอนนี้ทำให้เวิร์กโฟลว์ **บันทึก EPS เป็น PNG** เสร็จสมบูรณ์ในเพียงไม่กี่บรรทัดของโค้ด Java

### คำตอบโดยตรง
โหลดไฟล์ EPS ของคุณ ตั้งค่าลิขสิทธิ์เมตริกด้วย `MeteredLicense.setMeteredKey(publicKey, privateKey)` กำหนด `ImageSaveOptions` ด้วย `SaveFormat.Png` เรนเดอร์ด้วย `document.save(device, options)` แล้วเขียนอีลเมนต์แรกของ `device.getImagesBytes()` ไปยังไฟล์ `.png` ด้วย `Files.write` ทั้งกระบวนการใช้เวลาน้อยกว่าวินาทีสำหรับไฟล์ EPS หนึ่งหน้าทั่วไป

### ขั้นตอนที่ 1: เริ่มต้นเอกสารและรูปแบบภาพ
แรกเริ่มตั้งค่าคีย์เมตริกและกำหนดรูปแบบผลลัพธ์ (PNG) เพื่อสร้างพื้นฐานสำหรับการแปลง

**คำนิยาม:** คลาส `MeteredLicense` เก็บคีย์สาธารณะและส่วนตัวของคุณสำหรับลิขสิทธิ์เมตริก  
**คำนิยาม:** `ImageSaveOptions` บอก Aspose.Page ว่าจะสร้างรูปแบบแรสเตอร์ใดและให้คุณปรับ DPI การบีบอัด และความลึกของสีได้ตามต้องการ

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

### ขั้นตอนที่ 2: เริ่มต้นสตรีมอินพุต PostScript
เปิดไฟล์ EPS ที่ต้องการแปลง สตรีมนี้จะส่งข้อมูลให้เอกสารใน Aspose.Page

**คำนิยาม:** `FileInputStream` อ่านไฟล์ EPS จากดิสก์ ทำให้คอนสตรัคเตอร์ `Document` สามารถพาร์สข้อมูล PostScript ได้ `Document` แทนไฟล์ EPS/PostScript ที่โหลดแล้วและให้ความสามารถในการเรนเดอร์

```java
// Initialize PostScript input stream
FileInputStream psStream = new FileInputStream(dataDir + "input.ps");
PsDocument document = new PsDocument(psStream);
```

### ขั้นตอนที่ 3: ตรวจสอบลิขสิทธิ์เอกสาร
ตรวจสอบเสมอว่าลิขสิทธิ์เมตริกถูกนำไปใช้อย่างถูกต้องก่อนทำการประมวลผล

**คำนิยาม:** `isLicensed()` คืนค่า `true` ก็ต่อเมื่อคีย์ที่ให้มาถูกต้อง ป้องกันการใช้ไลบรารีที่ไม่มีลิขสิทธิ์โดยบังเอิญ

```java
// Check if the document is licensed
if (document.isLicensed())
    System.out.println("Metered License is set successfully.");
else
    System.out.println("Metered License is not set.");
```

### ขั้นตอนที่ 4: เริ่มต้นตัวเลือกและอุปกรณ์ภาพ
สร้างอ็อบเจ็กต์ตัวเลือกที่ควบคุมการตั้งค่าการแปลงและอุปกรณ์ที่จะรับภาพที่เรนเดอร์

**คำนิยาม:** `ImageDevice` เก็บผลลัพธ์ที่แรสเตอร์ไว้ในหน่วยความจำ ส่วน `ImageSaveOptions` ให้คุณปรับ DPI ระดับการบีบอัด และความลึกของสีได้

```java
// Initialize options object with default parameters.
ImageSaveOptions options = new ImageSaveOptions();
// Initialize ImageDevice object with default parameters.
com.aspose.eps.device.ImageDevice device = new com.aspose.eps.device.ImageDevice();
```

### ขั้นตอนที่ 5: บันทึกไฟล์ EPS เป็นภาพ
นี่คือการเรียก **บันทึก EPS เป็น PNG** หลัก เอกสารถูกเรนเดอร์เข้าสู่อุปกรณ์ภาพโดยใช้ตัวเลือกที่กำหนดไว้

**คำนิยาม:** `document.save(device, options)` ทำการแรสเตอร์ในขั้นตอนเดียว แปลงแต่ละหน้าของ EPS เป็นอาร์เรย์ไบต์ PNG

```java
// Save EPS file as image
try {
    document.save(device, options);
} finally {
    psStream.close();
}
```

### ขั้นตอนที่ 6: ดึงและบันทึกไบต์ภาพ
ดึงไบต์ PNG จากอุปกรณ์และเขียนลงไฟล์บนดิสก์ ขั้นตอนนี้แสดงวิธี **เขียนไฟล์ PNG ด้วย Java** อย่างปลอดภัย

**คำนิยาม:** `Files.write(Paths.get("output.png"), device.getImagesBytes()[0])` บันทึกภาพโดยไม่ต้องใช้ไลบรารีเพิ่มเติม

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

## ปัญหาทั่วไปและวิธีแก้
| ปัญหา | สาเหตุ | วิธีแก้ |
|-------|--------|--------|
| **License not recognized** | คีย์ไม่ถูกต้องหรือ `setMeteredKey` ถูกเรียกหลังจากการประมวลผลเอกสาร | ตรวจสอบสตริงคีย์สาธารณะ/ส่วนตัวและให้แน่ใจว่า `setMeteredKey` ทำงานก่อนการเรียก Aspose.Page ใด ๆ |
| **Output file is empty** | `device.getImagesBytes()` คืนค่า `null` เนื่องจากไฟล์ EPS ไม่สามารถพาร์สได้ | ตรวจสอบว่าไฟล์ EPS ถูกต้องและ `ImageSaveOptions` กำหนดขนาดแคนวาสที่ไม่เป็นศูนย์ |
| **OutOfMemoryError on large EPS** | การเรนเดอร์ไฟล์เวกเตอร์ขนาดใหญ่ใช้หน่วยความจำ heap มาก | ประมวลผลหน้าเป็นหน้า หรือเพิ่ม heap ของ JVM (`-Xmx2g`) |

## คำถามที่พบบ่อย

**ถาม: จะหาคีย์สาธารณะและส่วนตัวสำหรับเมตริกได้อย่างไร?**  
ตอบ: เข้าสู่ระบบบัญชี Aspose ของคุณ ไปที่ส่วน **Metered License** แล้วคัดลอกคีย์สาธารณะและส่วนตัวที่สร้างขึ้น

**ถาม: ไลบรารี Aspose.Page ฟรีหรือไม่?**  
ตอบ: Aspose.Page มีรุ่นทดลองฟรีที่ให้ฟังก์ชันเต็ม; การใช้งานในผลิตภัณฑ์ต้องมีลิขสิทธิ์แบบชำระเงิน ดาวน์โหลดรุ่นทดลองได้ที่ [Aspose trial download page](https://releases.aspose.com/)

**ถาม: สามารถใช้ Aspose.Page ในโครงการเชิงพาณิชย์ได้หรือไม่?**  
ตอบ: ได้ ลิขสิทธิ์เชิงพาณิชย์อนุญาตให้นำไปใช้ในสภาพแวดล้อมการผลิต ซื้อได้ที่ [Aspose purchase page](https://purchase.aspose.com/buy)

**ถาม: จะหาเอกสารเพิ่มเติมได้จากที่ไหน?**  
ตอบ: อ้างอิง API เต็มรูปแบบมีให้ที่ [Aspose.Page Java API reference](https://reference.aspose.com/page/java/)

**ถาม: จะขอรับลิขสิทธิ์ชั่วคราวเพื่อประเมินผลได้อย่างไร?**  
ตอบ: ลิขสิทธิ์ชั่วคราวจัดให้ผ่านพอร์ทัล Aspose ที่ [Aspose temporary license page](https://purchase.aspose.com/temporary-license/)

**ถาม: หากต้องแปลงไฟล์ EPS หลายหน้า จะทำอย่างไร?**  
ตอบ: วนลูปผ่านแต่ละหน้าโดยใช้ `device.getImagesBytes()` แล้วบันทึกอาร์เรย์ไบต์แต่ละอันเป็นไฟล์ PNG แยกกัน

**ถาม: สามารถเปลี่ยนคุณภาพหรือความลึกของสี PNG ได้หรือไม่?**  
ตอบ: ได้ ปรับ `ImageSaveOptions` (เช่น `options.setCompressionLevel(9)`) ก่อนเรียก `document.save(...)`

---

**อัปเดตล่าสุด:** 2026-12-14  
**ทดสอบด้วย:** Aspose.Page 24.12 for Java (latest)  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [วิธีตั้งค่าลิขสิทธิ์สำหรับ Aspose.Page Java API – การจัดการลิขสิทธิ์](/page/java/license-management/)
- [แปลง PS เป็น PNG ด้วย Aspose.Page Java API](/page/java/postscript-conversion/to-image/)
- [ปรับขนาด EPS ด้วย Aspose.Page – การจัดการ EPS ใน Java](/page/java/manipulation-eps/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}