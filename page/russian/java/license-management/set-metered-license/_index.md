---
date: 2026-12-14
description: Узнайте, как использовать конвертацию eps в png в Aspose.Page на Java,
  настроить Metered License и эффективно записывать PNG‑файлы с помощью Java‑кода.
images:
- /java/license-management/set-metered-license/og-image.png
keywords:
- aspose page eps png
- set aspose license java
- write png file java
lastmod: 2026-12-14
linktitle: Настройка Metered License в Java
og_description: Конвертация eps в png в Aspose.Page на Java позволяет рендерить EPS‑файлы
  в высококачественные PNG‑изображения с использованием Metered License. Следуйте
  этому пошаговому руководству, чтобы настроить лицензирование, выполнить конвертацию
  и эффективно записывать PNG‑файлы.
og_image_alt: Guide showing Aspose.Page Java converting EPS to PNG with metered license
og_title: Как использовать конвертацию eps в png в Aspose.Page на Java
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
title: Как использовать конвертацию eps в png в Aspose.Page на Java
url: /ru/java/license-management/set-metered-license/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как использовать конвертацию eps в png с Aspose.Page в Java

## Введение
Если вам нужно **сохранить EPS в PNG** в Java‑приложении, при этом упростив управление лицензией, вы попали по адресу. В этом руководстве показано, как настроить **метерную лицензию** для Aspose.Page, загрузить файл EPS (Encapsulated PostScript) и преобразовать его в изображение PNG. К концу вы поймёте, как **эффективно рендерить EPS в PNG** и как **записать PNG‑файл Java** кодом, надёжным в продакшене.

## Быстрые ответы
- **Что означает «сохранить EPS в PNG»?** Это преобразует векторный файл EPS в растровое изображение PNG, сохраняя прозрачность и без потерь.  
- **Зачем использовать метерную лицензию?** Вы платите только за обработанные страницы, что идеально для переменных нагрузок.  
- **Нужен ли интернет?** Нет, метерные ключи проверяются локально в JVM.  
- **Какая версия Java требуется?** Полностью поддерживается Java 8 и выше.  
- **Сколько времени занимает настройка?** Около 10 минут для базовой реализации.

## Что означает «сохранить EPS в PNG»?
Сохранение EPS в PNG преобразует векторный документ Encapsulated PostScript в растровое изображение PNG, сохраняет прозрачность и обеспечивает сжатие без потерь. Такое преобразование полезно, когда нужны графики для веба, миниатюры или предварительные просмотры, которые можно отобразить в любом браузере без PostScript‑интерпретатора.

## Почему рендерить EPS в PNG с помощью Aspose.Page?
Aspose.Page предоставляет чисто Java‑API, которое растеризует EPS‑файлы с высокой точностью, поддерживает **более 50** форматов вывода и предлагает метерную лицензию, так что вы платите только за то, что конвертируете. Библиотека может обрабатывать **многостраничные** документы без загрузки всего файла в память, обеспечивая быструю и точную отрисовку на любой платформе с JVM.

## Требования
Перед началом убедитесь, что у вас есть:

- Базовый опыт разработки на Java.  
- Библиотека Aspose.Page, скачанная со [страницы загрузки Aspose.Page Java](https://releases.aspose.com/page/java/).  
- Пара метерных публичного и приватного ключей из вашего аккаунта Aspose.  

## Импорт пакетов
Операторы `import` подключают необходимые классы. Оставьте этот блок точно таким же, чтобы код компилировался без изменений.

Классы `java.io` работают с файловыми потоками, а классы Aspose.Page управляют лицензированием, загрузкой документа и рендерингом изображения.

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import com.aspose.eps.ImageFormat;
import com.aspose.eps.PsDocument;
import com.aspose.eps.device.ImageSaveOptions;
```

## Как сохранить EPS в PNG с помощью Aspose.Page Java?
Загрузите ваш EPS‑файл, примените метерную лицензию, настройте `ImageSaveOptions` для PNG, отрендерьте документ в `ImageDevice` и, наконец, запишите полученный массив байтов на диск. Эта последовательность завершает процесс **сохранения EPS в PNG** всего в несколько строк кода Java.

### Прямой ответ
Загрузите EPS‑файл, задайте метерную лицензию через `MeteredLicense.setMeteredKey(publicKey, privateKey)`, настройте `ImageSaveOptions` с `SaveFormat.Png`, выполните рендеринг через `document.save(device, options)`, затем запишите первый элемент `device.getImagesBytes()` в файл `.png` с помощью `Files.write`. Весь процесс занимает менее секунды для типичного одностраничного EPS‑файла.

### Шаг 1: инициализация документа и формата изображения
Сначала задайте метерные ключи и определите формат вывода (PNG). Это создаёт основу для конвертации.

**Определение:** Класс `MeteredLicense` хранит ваши публичный и приватный ключи для метерного лицензирования.  
**Определение:** `ImageSaveOptions` указывает Aspose.Page, какой растровый формат генерировать, и позволяет тонко настроить DPI, сжатие и глубину цвета.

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

### Шаг 2: инициализация входного потока PostScript
Откройте EPS‑файл, который хотите конвертировать. Поток передаёт данные документа в Aspose.Page.

**Определение:** `FileInputStream` читает EPS‑файл с диска, позволяя конструктору `Document` разобрать данные PostScript. `Document` представляет загруженный EPS/PostScript‑файл и предоставляет возможности рендеринга.

```java
// Initialize PostScript input stream
FileInputStream psStream = new FileInputStream(dataDir + "input.ps");
PsDocument document = new PsDocument(psStream);
```

### Шаг 3: проверка лицензии документа
Всегда проверяйте, что метерная лицензия применена корректно перед обработкой.

**Определение:** `isLicensed()` возвращает `true` только при валидных ключах, предотвращая случайное использование нелицензированной библиотеки.

```java
// Check if the document is licensed
if (document.isLicensed())
    System.out.println("Metered License is set successfully.");
else
    System.out.println("Metered License is not set.");
```

### Шаг 4: инициализация параметров и устройства изображения
Создайте объект параметров, управляющий настройками конвертации, и устройство, которое получит отрендеренное изображение.

**Определение:** `ImageDevice` сохраняет растровый вывод в памяти, а `ImageSaveOptions` позволяет настроить DPI, уровень сжатия и глубину цвета.

```java
// Initialize options object with default parameters.
ImageSaveOptions options = new ImageSaveOptions();
// Initialize ImageDevice object with default parameters.
com.aspose.eps.device.ImageDevice device = new com.aspose.eps.device.ImageDevice();
```

### Шаг 5: сохранение EPS‑файла как изображения
Это основной вызов **сохранения EPS в PNG**. Документ рендерится в устройство изображения с использованием настроек, которые мы задали.

**Определение:** `document.save(device, options)` выполняет растеризацию за один шаг, преобразуя каждую страницу EPS в массив байтов PNG.

```java
// Save EPS file as image
try {
    document.save(device, options);
} finally {
    psStream.close();
}
```

### Шаг 6: получение и сохранение байтов изображения
Извлеките PNG‑байты из устройства и запишите их в файл на диске. Этот шаг демонстрирует, как **записать PNG‑файл Java** безопасно.

**Определение:** `Files.write(Paths.get("output.png"), device.getImagesBytes()[0])` сохраняет изображение без дополнительных библиотек.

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

## Распространённые проблемы и решения
| Проблема | Почему происходит | Решение |
|----------|-------------------|---------|
| **Лицензия не распознана** | Ключи неверны или `setMeteredKey` вызывается после обработки документа. | Проверьте строки публичного/приватного ключа и убедитесь, что `setMeteredKey` вызывается до любых вызовов Aspose.Page. |
| **Файл вывода пустой** | `device.getImagesBytes()` вернул `null`, потому что EPS‑файл не удалось разобрать. | Убедитесь, что EPS‑файл корректен и `ImageSaveOptions` задаёт ненулевой размер холста. |
| **OutOfMemoryError при большом EPS** | Рендеринг крупных векторных файлов потребляет много памяти кучи. | Обрабатывайте страницы по одной или увеличьте размер кучи JVM (`-Xmx2g`). |

## Часто задаваемые вопросы

**Q: How do I obtain metered public and private keys?**  
A: Войдите в ваш аккаунт Aspose, перейдите в раздел **Metered License** и скопируйте сгенерированные публичный и приватный ключи.

**Q: Is the Aspose.Page library free?**  
A: Aspose.Page предлагает бесплатную пробную версию с полной функциональностью; для продакшн‑использования требуется платная лицензия. Скачайте пробную версию со [страницы загрузки Aspose trial download page](https://releases.aspose.com/).

**Q: Can I use Aspose.Page for commercial projects?**  
A: Да, коммерческая лицензия допускает развертывание в продакшн‑окружениях. Приобретите лицензию на [Aspose purchase page](https://purchase.aspose.com/buy).

**Q: Where can I find additional documentation?**  
A: Полная ссылка на API доступна в [Aspose.Page Java API reference](https://reference.aspose.com/page/java/).

**Q: How can I get a temporary license for evaluation?**  
A: Временные лицензии выдаются через портал Aspose на [Aspose temporary license page](https://purchase.aspose.com/temporary-license/).

**Q: What if I need to convert multi‑page EPS files?**  
A: Пройдитесь по каждой странице с помощью `device.getImagesBytes()` и запишите каждый массив байтов в отдельный PNG‑файл.

**Q: Can I change the PNG quality or color depth?**  
A: Да, настройте `ImageSaveOptions` (например, `options.setCompressionLevel(9)`) перед вызовом `document.save(...)`.

---

**Последнее обновление:** 2026-12-14  
**Тестировано с:** Aspose.Page 24.12 for Java (latest)  
**Автор:** Aspose

## Связанные руководства

- [How to Set License for Aspose.Page Java API – License Management](/page/java/license-management/)
- [Convert PS to PNG with Aspose.Page Java API](/page/java/postscript-conversion/to-image/)
- [Resize EPS using Aspose.Page – Java EPS Manipulation](/page/java/manipulation-eps/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}