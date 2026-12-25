---
date: 2026-12-25
description: Pelajari cara mengurangi ukuran file EPS dengan memotong file EPS di
  Java menggunakan Aspose.Page – panduan langkah demi langkah yang menunjukkan cara
  memotong EPS, memotong gambar EPS, dan memangkas file EPS.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- crop eps java
- Aspose.Page Java
- EPS cropping Java
lastmod: 2026-12-25
linktitle: Potong File EPS di Java
og_description: Pelajari cara mengurangi ukuran file EPS dengan memotong file EPS
  di Java menggunakan Aspose.Page. Panduan ini memandu Anda melalui kode yang tepat,
  menjelaskan mengapa pemotongan penting, dan memberikan tips untuk menangani grafik
  besar secara efisien.
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: Cara memotong file EPS di Java untuk mengurangi ukuran file EPS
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
title: Cara memotong file EPS di Java untuk mengurangi ukuran file EPS
url: /id/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara memotong file EPS di Java untuk mengurangi ukuran file EPS

## Pendahuluan
Jika Anda perlu **memotong EPS** secara programatis dalam aplikasi Java dan ingin **mengurangi ukuran file EPS**, Anda berada di tempat yang tepat. Pada tutorial ini kami akan membahas seluruh proses memotong gambar EPS menggunakan pustaka Aspose.Page for Java yang kuat. Pada akhir panduan Anda akan memahami mengapa pemotongan EPS penting, melihat kode yang tepat, dan siap mengintegrasikan solusi ini ke dalam proyek Anda sendiri.

## Jawaban cepat
- **Pustaka apa yang menangani pemotongan EPS di Java?** Aspose.Page for Java.  
- **Berapa lama implementasi pemotongan dasar?** Sekitar 5‑10 menit.  
- **Apakah saya memerlukan lisensi untuk pengembangan?** Versi percobaan gratis cukup untuk evaluasi; lisensi komersial diperlukan untuk produksi.  
- **Versi Java mana yang didukung?** Java 8 dan yang lebih baru.  
- **Bisakah saya menentukan bounding box khusus?** Ya – Anda menyediakan koordinat yang dibutuhkan.  
- **Pengurangan ukuran berapa yang dapat saya harapkan?** Hingga 30 % file lebih kecil ketika Anda memangkas ruang putih yang berlebih.  
- **Apakah Aspose.Page menangani file EPS besar?** Ya, dapat memproses dokumen hingga 500 MB tanpa memuat seluruh file ke memori.

## Apa itu pemotongan EPS dan mengapa menggunakannya?
**Pemotongan EPS membuat bounding box baru yang mendefinisikan area terlihat dari file EPS.** Ini menghapus margin yang tidak terpakai dan mengisolasi area grafis yang sebenarnya Anda butuhkan. Dengan mendefinisikan ulang bounding box Anda secara langsung **mengurangi ukuran file EPS**, yang mempercepat proses selanjutnya, menurunkan biaya penyimpanan, dan meningkatkan kinerja rendering pada perangkat berdaya rendah.

## Mengapa memotong file EPS?
Memotong file EPS memungkinkan Anda **mengurangi ukuran file hingga 30 %**, menghilangkan margin berlebih, dan menstandarisasi grafik untuk alur kerja pemrosesan batch. Ini sangat berharga saat menyematkan puluhan aset EPS ke dalam satu PDF, menghasilkan dokumen siap cetak, atau mengirimkan grafik ke klien seluler di mana bandwidth terbatas.

## Mengapa menggunakan Aspose.Page untuk pemotongan EPS?
Aspose.Page for Java mendukung **lebih dari 30 format vektor dan raster** (termasuk EPS, PDF, SVG, AI) dan dapat memproses file hingga **500 MB** tanpa memuat seluruh dokumen ke memori. Pustaka ini menyediakan API tunggal yang fluently bekerja di Windows, Linux, dan macOS, menjadikannya pilihan andal untuk solusi perusahaan lintas‑platform.

## Prasyarat
Sebelum kita masuk ke kode, pastikan Anda memiliki:

- **Pustaka Aspose.Page for Java** terpasang – unduh dari halaman resmi [Halaman rilis Aspose.Page for Java](https://releases.aspose.com/page/java/).  
- **Java Development Kit (JDK)** 8 atau yang lebih baru terinstal di mesin Anda.  
- **Sebuah folder** untuk menyimpan EPS masukan (`input.eps`) dan file hasil pemotongan (`output_crop.eps`).  
- Opsional: file lisensi Aspose.Page yang valid jika Anda berencana menjalankan kode di lingkungan produksi.

## Mengimpor paket
Pertama, impor kelas Java yang diperlukan. Potongan kode ini tetap persis sama seperti pada tutorial asli:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## Cara memotong gambar EPS di Java
Muat EPS sumber Anda, definisikan bounding box baru, dan panggil API pemotongan – seluruh operasi selesai dalam lima langkah singkat. Metode di bawah ini membaca EPS, memangkas ruang putih yang tidak diinginkan, dan menulis hasil yang dipotong ke file baru, sambil mempertahankan kualitas vektor asli.

## Cara mengurangi ukuran file EPS dengan memotong EPS di Java?
Anda mengurangi ukuran file dengan memuat EPS, mengekstrak bounding box aslinya, mendefinisikan box yang lebih ketat yang mengecualikan margin kosong, lalu memanggil `cropEps`. API menulis ulang hanya bagian yang terlihat, sehingga file output berisi lebih sedikit perintah gambar dan header yang lebih kecil, menghasilkan file yang jauh lebih ringan.

### Langkah 1: atur direktori dokumen dan aliran masukan
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
Di sini kami menunjuk kode ke folder yang berisi file EPS sumber kami dan membuka aliran untuk membacanya.

### Langkah 2: inisialisasi objek PsDocument
Kelas `PsDocument` mewakili file EPS dalam memori, memungkinkan Anda membaca dan memodifikasi propertinya.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
Objek ini memberi Anda akses ke bounding box asli dan metadata lainnya.

### Langkah 3: ekstrak bounding box awal
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
Mengekstrak bounding box asli memberi Anda koordinat area terlihat saat ini – berguna untuk menentukan berapa banyak yang perlu dipangkas.

### Langkah 4: buat aliran keluaran
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
Kami membuka aliran tempat EPS yang dipotong akan ditulis.

### Langkah 5: definisikan bounding box baru dan potong
`cropEps` adalah metode yang memangkas dokumen ke bounding box baru dan menulis hasilnya ke aliran keluaran.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
Berikan empat koordinat (x kiri‑bawah, y kiri‑bawah, x kanan‑atas, y kanan‑atas) yang mendefinisikan area yang ingin Anda pertahankan. Metode ini melakukan pemotongan dan menulis hasilnya ke `output_crop.eps`.

## Masalah umum dan solusi
- **Koordinat tidak tepat:** EPS menggunakan poin (1/72 inci). Jika hasil pemotongan terlihat meleset, periksa kembali konversi satuan.  
- **Kesalahan file tidak ditemukan:** Pastikan `dataDir` diakhiri dengan pemisah jalur yang tepat (`/` atau `\`).  
- **Pengecualian lisensi:** Menjalankan kode tanpa lisensi yang valid dapat menambahkan watermark pada output. Terapkan lisensi sementara atau permanen sebelum penggunaan produksi.  
- **Penggunaan memori untuk file besar:** Untuk file lebih besar dari 200 MB, tingkatkan ukuran heap JVM (`-Xmx2g`) untuk menghindari `OutOfMemoryError`.  
- **Ruang putih tak terduga:** Beberapa file EPS berisi komentar tersembunyi yang memengaruhi bounding box; gunakan `PsDocument.getPageInfo().clearComments()` sebelum pemotongan bila diperlukan.

## Pertanyaan yang sering diajukan

**T: Apakah Aspose.Page kompatibel dengan Java 8?**  
J: Ya, Aspose.Page bekerja dengan Java 8 dan versi yang lebih baru.

**T: Bisakah saya menggunakan Aspose.Page untuk proyek komersial?**  
J: Tentu saja. Lisensi komersial diperlukan untuk penyebaran produksi. Anda dapat memperoleh lisensi di [halaman pembelian Aspose](https://purchase.aspose.com/buy).

**T: Di mana saya dapat menemukan sumber daya tambahan dan dukungan komunitas?**  
J: Kunjungi forum resmi [Aspose.Page](https://forum.aspose.com/c/page/39) untuk diskusi, contoh kode, dan tips pemecahan masalah.

**T: Apakah ada versi percobaan gratis untuk pengujian?**  
J: Ya, Anda dapat mengunduh percobaan gratis Aspose.Page dari halaman rilis [halaman rilis Aspose.Page](https://releases.aspose.com/).

**T: Bagaimana cara mendapatkan lisensi sementara untuk evaluasi jangka pendek?**  
J: Lisensi sementara dapat diminta melalui portal lisensi [halaman permintaan lisensi sementara](https://purchase.aspose.com/temporary-license/).

## Kesimpulan
Anda kini tahu **cara memotong EPS** di Java menggunakan Aspose.Page untuk **mengurangi ukuran file EPS**. Dengan mendefinisikan bounding box khusus dan memanggil `cropEps`, Anda dapat memangkas margin yang tidak diinginkan atau mengisolasi bagian tertentu dari grafik EPS hanya dengan beberapa baris kode. Integrasikan potongan kode ini ke dalam alur pemrosesan dokumen yang lebih besar untuk mengotomatisasi manipulasi EPS, **memotong aset gambar EPS**, dan **memangkas konten file EPS** secara efisien. Dengan dukungan format luas dan mesin berperforma tinggi dari Aspose.Page, Anda dapat menangani operasi batch pada ratusan file tanpa mengorbankan kecepatan atau kualitas.

---

**Terakhir diperbarui:** 2026-12-25  
**Diuji dengan:** Aspose.Page for Java 24.11  
**Penulis:** Aspose

## Tutorial terkait

- [Cara Mengubah Ukuran File EPS di Java dengan Aspose.Page](/page/java/manipulation-eps/resize/)
- [Mengonversi EPS ke PNG dengan Aspose.Page Java (Lisensi Metered)](/page/java/license-management/set-metered-license/)
- [Tutorial Aspose Page Java – Menambahkan Metadata XMP ke File EPS](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< blocks/products/pf/backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}