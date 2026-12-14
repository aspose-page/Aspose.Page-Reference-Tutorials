---
date: 2026-12-14
description: Pelajari cara menggunakan konversi Aspose.Page EPS ke PNG di Java, mengonfigurasi
  lisensi metered, dan menulis file PNG dengan kode Java secara efisien.
images:
- /java/license-management/set-metered-license/og-image.png
keywords:
- aspose page eps png
- set aspose license java
- write png file java
lastmod: 2026-12-14
linktitle: Atur Lisensi Metered di Java
og_description: Konversi Aspose.Page EPS ke PNG di Java memungkinkan Anda merender
  file EPS menjadi gambar PNG berkualitas tinggi dengan lisensi metered. Ikuti panduan
  langkah demi langkah ini untuk mengonfigurasi lisensi, melakukan konversi, dan menulis
  file PNG secara efisien.
og_image_alt: Guide showing Aspose.Page Java converting EPS to PNG with metered license
og_title: Cara menggunakan konversi Aspose.Page EPS ke PNG di Java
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
title: Cara menggunakan konversi Aspose.Page EPS ke PNG di Java
url: /id/java/license-management/set-metered-license/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menggunakan konversi Aspose.Page eps png di Java

## Pendahuluan
Jika Anda perlu **menyimpan EPS sebagai PNG** dalam aplikasi Java sambil menjaga lisensi tetap sederhana, Anda berada di tempat yang tepat. Tutorial ini memandu Anda melalui konfigurasi **lisensi metered** untuk Aspose.Page, memuat file EPS (Encapsulated PostScript), dan mengonversinya menjadi gambar PNG. Pada akhir tutorial Anda akan memahami cara **merender EPS ke PNG secara efisien** dan cara menulis kode **write PNG file Java** yang berfungsi andal di produksi.

## Jawaban Cepat
- **Apa arti “save EPS as PNG”?** Ini mengonversi file EPS vektor menjadi gambar PNG raster, mempertahankan transparansi dan kompresi lossless.  
- **Mengapa menggunakan lisensi metered?** Anda hanya membayar untuk halaman yang diproses, yang ideal untuk beban kerja yang berubah-ubah.  
- **Apakah saya memerlukan koneksi internet?** Tidak, kunci metered divalidasi secara lokal pada JVM.  
- **Versi Java apa yang diperlukan?** Java 8 atau yang lebih tinggi didukung sepenuhnya.  
- **Berapa lama proses penyiapan?** Sekitar 10 menit untuk implementasi dasar.

## Apa itu “save EPS to PNG”?
Menyimpan EPS sebagai PNG mengonversi dokumen Encapsulated PostScript vektor menjadi gambar PNG raster, mempertahankan transparansi dan menawarkan kompresi lossless. Transformasi ini berguna ketika Anda membutuhkan grafik siap web, thumbnail, atau pratinjau cetak yang dapat ditampilkan di browser apa pun tanpa memerlukan interpreter PostScript.

## Mengapa merender EPS ke PNG dengan Aspose.Page?
Aspose.Page menyediakan API pure‑Java yang merasterkan file EPS dengan fidelitas tinggi, mendukung **50+** format output, dan menawarkan lisensi metered sehingga Anda hanya membayar apa yang Anda konversi. Perpustakaan ini dapat memproses dokumen **multi‑ratus‑halaman** tanpa memuat seluruh file ke memori, memberikan rendering cepat dan akurat pada platform apa pun yang mendukung JVM.

## Prasyarat
Sebelum Anda memulai, pastikan Anda memiliki:

- Pengalaman dasar pengembangan Java.  
- Perpustakaan Aspose.Page yang diunduh dari [Halaman unduhan Aspose.Page Java](https://releases.aspose.com/page/java/).  
- Sepasang kunci publik dan privat metered dari akun Aspose Anda.  

## Impor paket
Pernyataan `import` membawa kelas yang diperlukan ke dalam ruang lingkup. Pertahankan blok ini persis seperti yang ditampilkan agar kode dapat dikompilasi tanpa perubahan.

Kelas `java.io` menangani aliran file, sementara kelas Aspose.Page mengelola lisensi, pemuatan dokumen, dan rendering gambar.

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import com.aspose.eps.ImageFormat;
import com.aspose.eps.PsDocument;
import com.aspose.eps.device.ImageSaveOptions;
```

## Cara menyimpan EPS sebagai PNG menggunakan Aspose.Page Java?
Muat file EPS Anda, terapkan lisensi metered, konfigurasikan `ImageSaveOptions` untuk PNG, render dokumen ke `ImageDevice`, dan akhirnya tulis array byte yang dihasilkan ke disk. Urutan ini menyelesaikan alur kerja **save EPS as PNG** dalam beberapa baris kode Java.

### Jawaban langsung
Muat file EPS Anda, tetapkan lisensi metered melalui `MeteredLicense.setMeteredKey(publicKey, privateKey)`, konfigurasikan `ImageSaveOptions` dengan `SaveFormat.Png`, render dengan `document.save(device, options)`, lalu tulis elemen pertama dari `device.getImagesBytes()` ke file `.png` menggunakan `Files.write`. Seluruh proses berjalan dalam kurang dari satu detik untuk file EPS 1‑halaman tipikal.

### Langkah 1: inisialisasi dokumen dan format gambar
Pertama, tetapkan kunci metered dan definisikan format output (PNG). Ini membangun fondasi untuk konversi.

**Definition anchor:** Kelas `MeteredLicense` menyimpan kunci publik dan privat Anda untuk lisensi metered.  
**Definition anchor:** `ImageSaveOptions` memberi tahu Aspose.Page format raster apa yang akan dihasilkan dan memungkinkan Anda menyesuaikan DPI, kompresi, dan kedalaman warna.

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

### Langkah 2: inisialisasi aliran input PostScript
Buka file EPS yang ingin Anda konversi. Aliran ini memasok dokumen ke Aspose.Page.

**Definition anchor:** `FileInputStream` membaca file EPS dari disk, memungkinkan konstruktor `Document` untuk mengurai data PostScript. `Document` mewakili file EPS/PostScript yang dimuat dan menyediakan kemampuan rendering.

```java
// Initialize PostScript input stream
FileInputStream psStream = new FileInputStream(dataDir + "input.ps");
PsDocument document = new PsDocument(psStream);
```

### Langkah 3: periksa lisensi dokumen
Selalu verifikasi bahwa lisensi metered telah diterapkan dengan benar sebelum memproses.

**Definition anchor:** `isLicensed()` mengembalikan `true` hanya ketika kunci yang diberikan valid, mencegah penggunaan tidak sengaja perpustakaan yang tidak berlisensi.

```java
// Check if the document is licensed
if (document.isLicensed())
    System.out.println("Metered License is set successfully.");
else
    System.out.println("Metered License is not set.");
```

### Langkah 4: inisialisasi opsi dan perangkat gambar
Buat objek opsi yang mengontrol pengaturan konversi dan perangkat yang akan menerima gambar yang dirender.

**Definition anchor:** `ImageDevice` menangkap output raster dalam memori, sementara `ImageSaveOptions` memungkinkan Anda menyesuaikan DPI, tingkat kompresi, dan kedalaman warna.

```java
// Initialize options object with default parameters.
ImageSaveOptions options = new ImageSaveOptions();
// Initialize ImageDevice object with default parameters.
com.aspose.eps.device.ImageDevice device = new com.aspose.eps.device.ImageDevice();
```

### Langkah 5: simpan file EPS sebagai gambar
Ini adalah panggilan inti **save EPS as PNG**. Dokumen dirender ke perangkat gambar menggunakan opsi yang kami konfigurasikan.

**Definition anchor:** `document.save(device, options)` melakukan rasterisasi dalam satu langkah, mengonversi setiap halaman EPS menjadi array byte PNG.

```java
// Save EPS file as image
try {
    document.save(device, options);
} finally {
    psStream.close();
}
```

### Langkah 6: dapatkan dan simpan byte gambar
Ekstrak byte PNG dari perangkat dan tulis ke file di disk. Langkah ini menunjukkan cara **write PNG file Java** dengan aman.

**Definition anchor:** `Files.write(Paths.get("output.png"), device.getImagesBytes()[0])` menyimpan gambar tanpa perpustakaan tambahan.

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

## Masalah umum dan solusi
| Issue | Why it happens | Fix |
|-------|----------------|-----|
| **Lisensi tidak dikenali** | Kunci tidak tepat atau `setMeteredKey` dipanggil setelah pemrosesan dokumen. | Periksa kembali string kunci publik/privat dan pastikan `setMeteredKey` dijalankan sebelum panggilan Aspose.Page apa pun. |
| **File output kosong** | `device.getImagesBytes()` mengembalikan `null` karena file EPS tidak dapat diparse. | Verifikasi bahwa file EPS valid dan bahwa `ImageSaveOptions` menentukan ukuran kanvas yang tidak nol. |
| **OutOfMemoryError pada EPS besar** | Merender file vektor besar mengonsumsi banyak memori heap. | Proses halaman satu per satu atau tingkatkan heap JVM (`-Xmx2g`). |

## Pertanyaan yang sering diajukan

**Q: Bagaimana cara mendapatkan kunci publik dan privat metered?**  
A: Masuk ke akun Aspose Anda, navigasikan ke bagian **Metered License**, dan salin kunci publik serta privat yang dihasilkan.

**Q: Apakah perpustakaan Aspose.Page gratis?**  
A: Aspose.Page menawarkan percobaan gratis dengan fungsionalitas penuh; penggunaan produksi memerlukan lisensi berbayar. Unduh percobaan di [Halaman unduhan percobaan Aspose](https://releases.aspose.com/).

**Q: Bisakah saya menggunakan Aspose.Page untuk proyek komersial?**  
A: Ya, lisensi komersial memungkinkan penyebaran di lingkungan produksi. Beli lisensi di [Halaman pembelian Aspose](https://purchase.aspose.com/buy).

**Q: Di mana saya dapat menemukan dokumentasi tambahan?**  
A: Referensi API lengkap tersedia di [Referensi API Aspose.Page Java](https://reference.aspose.com/page/java/).

**Q: Bagaimana cara mendapatkan lisensi sementara untuk evaluasi?**  
A: Lisensi sementara disediakan melalui portal Aspose di [Halaman lisensi sementara Aspose](https://purchase.aspose.com/temporary-license/).

**Q: Bagaimana jika saya perlu mengonversi file EPS multi‑halaman?**  
A: Lakukan loop melalui setiap halaman menggunakan `device.getImagesBytes()` dan tulis setiap array byte ke file PNG terpisah.

**Q: Bisakah saya mengubah kualitas PNG atau kedalaman warna?**  
A: Ya, konfigurasikan `ImageSaveOptions` (misalnya, `options.setCompressionLevel(9)`) sebelum memanggil `document.save(...)`.

---

**Terakhir Diperbarui:** 2026-12-14  
**Diuji dengan:** Aspose.Page 24.12 for Java (latest)  
**Penulis:** Aspose

## Tutorial terkait

- [Cara Mengatur Lisensi untuk Aspose.Page Java API – Manajemen Lisensi](/page/java/license-management/)
- [Konversi PS ke PNG dengan Aspose.Page Java API](/page/java/postscript-conversion/to-image/)
- [Ubah Ukuran EPS menggunakan Aspose.Page – Manipulasi EPS Java](/page/java/manipulation-eps/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}