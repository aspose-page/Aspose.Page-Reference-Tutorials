---
date: 2026-12-24
description: Aspose.Page का उपयोग करके Java में EPS फ़ाइलों को क्रॉप करके EPS फ़ाइल
  आकार को कम करना सीखें – एक चरण-दर-चरण गाइड जो दिखाता है कि EPS को कैसे क्रॉप करें,
  EPS इमेज को कैसे क्रॉप करें और EPS फ़ाइल को कैसे ट्रिम करें।
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- how to crop eps
- crop eps image
- how to trim eps
lastmod: 2026-12-24
linktitle: Java में EPS फ़ाइल को क्रॉप करें
og_description: Aspose.Page का उपयोग करके Java में EPS फ़ाइलों को क्रॉप करके EPS फ़ाइल
  आकार को कम करना सीखें – कोड और टिप्स के साथ एक त्वरित गाइड जो दिखाता है कि EPS को
  कैसे क्रॉप करें, EPS इमेज को कैसे क्रॉप करें और EPS फ़ाइल को कैसे ट्रिम करें।
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: Java में EPS फ़ाइलों को क्रॉप करके EPS फ़ाइल आकार को कम करने का तरीका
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
title: Java में EPS फ़ाइलों को क्रॉप करके EPS फ़ाइल आकार को कम करने का तरीका
url: /hi/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java में EPS फ़ाइलों को क्रॉप करके EPS फ़ाइल आकार कम कैसे करें

## परिचय
यदि आपको Java एप्लिकेशन में प्रोग्रामेटिक रूप से **crop EPS** फ़ाइलों को क्रॉप करना है और **reduce EPS file size** करना है, तो आप सही जगह पर आए हैं। इस ट्यूटोरियल में हम Aspose.Page for Java लाइब्रेरी का उपयोग करके EPS इमेज को क्रॉप करने की पूरी प्रक्रिया को समझेंगे। गाइड के अंत तक आप समझेंगे कि EPS को क्रॉप करना क्यों महत्वपूर्ण है, आवश्यक कोड देखेंगे, और इसे अपने प्रोजेक्ट्स में एकीकृत करने के लिए तैयार होंगे।

## त्वरित उत्तर
- **What library handles EPS cropping in Java?** Aspose.Page for Java.  
- **How long does a basic crop take to implement?** Approximately 5‑10 minutes.  
- **Do I need a license for development?** A free trial works for evaluation; a commercial license is required for production.  
- **Which Java versions are supported?** Java 8 and newer.  
- **Can I define any custom bounding box?** Yes – you provide the coordinates you need.

## EPS क्रॉपिंग क्या है और इसे क्यों उपयोग करें?
EPS क्रॉपिंग एक नया बाउंडिंग बॉक्स बनाता है जो EPS फ़ाइल के दृश्यमान क्षेत्र को परिभाषित करता है। अनावश्यक व्हाइटस्पेस को ट्रिम करके आप तुरंत फ़ाइल के बाइट काउंट को कम कर सकते हैं और डाउनस्ट्रीम लेआउट हैंडलिंग को अधिक पूर्वानुमानित बना सकते हैं। यह ऑपरेशन मूल वेक्टर डेटा को नहीं बदलता; यह केवल रेंडर किए जाने वाले हिस्से को सीमित करता है, इसलिए यह **reduce EPS file size** को गुणवत्ता खोए बिना करने का एक सुरक्षित तरीका है।

## EPS फ़ाइलों को क्यों क्रॉप करें?
EPS फ़ाइलों को क्रॉप करने से आप **shrink file size by up to 30 %** प्राप्त कर सकते हैं, अतिरिक्त मार्जिन हटाते हैं, और बैच प्रोसेसिंग पाइपलाइन के लिए ग्राफ़िक्स को मानकीकृत करते हैं। यह कम‑पावर डिवाइसों पर रेंडरिंग को भी तेज़ करता है क्योंकि कम डेटा को पार्स करना पड़ता है। बड़े पैमाने पर दस्तावेज़ जनरेशन परिदृश्यों में, यह कमी हजारों एसेट्स में कई गीगाबाइट्स की बचत में बदल सकती है।

## पूर्वापेक्षाएँ
कोड में जाने से पहले, सुनिश्चित करें कि आपके पास है:

- **Aspose.Page for Java** लाइब्रेरी स्थापित है – इसे आधिकारिक पेज से डाउनलोड करें [Aspose.Page for Java release page](https://releases.aspose.com/page/java/).  
- **Java Development Kit (JDK)** 8 या बाद का संस्करण आपके मशीन पर स्थापित है।  
- **एक फ़ोल्डर** जहाँ आप अपनी इनपुट EPS (`input.eps`) और परिणामी क्रॉप्ड फ़ाइल (`output_crop.eps`) संग्रहीत करेंगे।

## पैकेज आयात करें
पहले, आवश्यक Java क्लासेज़ को आयात करें। यह स्निपेट मूल ट्यूटोरियल की तरह बिल्कुल वही रहेगा:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## Java में EPS इमेज को कैसे क्रॉप करें
अपने स्रोत EPS को लोड करें, एक नया बाउंडिंग बॉक्स परिभाषित करें, और क्रॉपिंग API को कॉल करें – पूरी प्रक्रिया पाँच संक्षिप्त चरणों में पूरी होती है। आप केवल कुछ मेथड कॉल्स से क्रॉप कर सकते हैं, और लाइब्रेरी आपके लिए सभी लो‑लेवल कोऑर्डिनेट गणनाएँ संभालती है, इसलिए आपको EPS सिंटैक्स को मैन्युअली बदलने की आवश्यकता नहीं है।

### चरण 1: दस्तावेज़ डायरेक्टरी और इनपुट स्ट्रीम सेट करें
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
यहाँ हम कोड को उस फ़ोल्डर की ओर इंगित करते हैं जहाँ हमारा स्रोत EPS फ़ाइल स्थित है और इसे पढ़ने के लिए एक स्ट्रीम खोलते हैं।

### चरण 2: PsDocument ऑब्जेक्ट को इनिशियलाइज़ करें
`PsDocument` क्लास Aspose.Page का टॉप‑लेवल ऑब्जेक्ट है जो मेमोरी में एकल EPS फ़ाइल का प्रतिनिधित्व करता है। इंस्टैंसिएशन के बाद, सभी रीड और राइट ऑपरेशन्स इस ऑब्जेक्ट के माध्यम से होते हैं।  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
यह ऑब्जेक्ट आपको मूल बाउंडिंग बॉक्स और अन्य मेटाडेटा तक पहुँच प्रदान करता है।

### चरण 3: प्रारंभिक बाउंडिंग बॉक्स निकालें
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
मूल बाउंडिंग बॉक्स को निकालने से आपको वर्तमान दृश्यमान क्षेत्र के निर्देशांक मिलते हैं – यह तय करने में उपयोगी है कि आपको कितना ट्रिम करना है।

### चरण 4: आउटपुट स्ट्रीम बनाएं
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
हम एक स्ट्रीम खोलते हैं जहाँ क्रॉप्ड EPS लिखा जाएगा।

### चरण 5: नया बाउंडिंग बॉक्स परिभाषित करें और क्रॉप करें
`cropEps` मेथड दस्तावेज़ को नए बाउंडिंग बॉक्स तक ट्रिम करता है और परिणाम को आउटपुट स्ट्रीम में लिखता है।  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
वह चार निर्देशांक (निचला‑बायाँ x, निचला‑बायाँ y, ऊपरी‑दायाँ x, ऊपरी‑दायाँ y) प्रदान करें जो आप जिस क्षेत्र को रखना चाहते हैं उसे परिभाषित करते हैं। यह मेथड क्रॉपिंग करता है और परिणाम को `output_crop.eps` में लिखता है।

## सामान्य समस्याएँ और समाधान
- **Incorrect coordinates:** EPS पॉइंट्स (1/72 इंच) का उपयोग करता है। यदि क्रॉप गलत दिख रहा है, तो यूनिट रूपांतरण को दोबारा जांचें।  
- **File not found errors:** सुनिश्चित करें कि `dataDir` उचित पाथ सेपरेटर (`/` या `\`) के साथ समाप्त हो।  
- **License exceptions:** वैध लाइसेंस के बिना कोड चलाने पर आउटपुट में वॉटरमार्क जोड़ सकता है। उत्पादन उपयोग से पहले अपना अस्थायी या स्थायी लाइसेंस लागू करें।  
- **Large‑file handling:** Aspose.Page 200 MB से बड़ी EPS फ़ाइलों को पूरी दस्तावेज़ को मेमोरी में लोड किए बिना प्रोसेस कर सकता है, जिससे बैच जॉब्स के दौरान मेमोरी उपयोग कम रहता है।

## अक्सर पूछे जाने वाले प्रश्न

**Q: क्या Aspose.Page Java 8 के साथ संगत है?**  
A: हाँ, Aspose.Page Java 8 और उसके बाद के सभी संस्करणों के साथ काम करता है।

**Q: क्या मैं Aspose.Page को व्यावसायिक प्रोजेक्ट्स के लिए उपयोग कर सकता हूँ?**  
A: बिल्कुल। उत्पादन डिप्लॉयमेंट के लिए एक व्यावसायिक लाइसेंस आवश्यक है। आप इसे यहाँ से प्राप्त कर सकते हैं [Aspose purchase page](https://purchase.aspose.com/buy).

**Q: अतिरिक्त संसाधन और समुदाय समर्थन कहाँ मिल सकते हैं?**  
A: चर्चा, कोड नमूने, और ट्रबलशूटिंग टिप्स के लिए आधिकारिक [Aspose.Page forum](https://forum.aspose.com/c/page/39) पर जाएँ।

**Q: क्या परीक्षण के लिए कोई मुफ्त ट्रायल उपलब्ध है?**  
A: हाँ, आप रिलीज़ पेज से Aspose.Page का मुफ्त ट्रायल डाउनलोड कर सकते हैं [Aspose.Page releases page](https://releases.aspose.com/).

**Q: अल्पकालिक मूल्यांकन के लिए अस्थायी लाइसेंस कैसे प्राप्त करूँ?**  
A: आप लाइसेंसिंग पोर्टल से एक अस्थायी लाइसेंस का अनुरोध कर सकते हैं [temporary license request page](https://purchase.aspose.com/temporary-license/).

## निष्कर्ष
अब आप जानते हैं कि Aspose.Page का उपयोग करके Java में **how to crop EPS** फ़ाइलों को **reduce EPS file size** कैसे किया जाता है। एक कस्टम बाउंडिंग बॉक्स परिभाषित करके और `cropEps` को कॉल करके, आप कुछ ही कोड लाइनों से अनावश्यक मार्जिन को ट्रिम कर सकते हैं या EPS ग्राफ़िक के विशिष्ट भागों को अलग कर सकते हैं। इस स्निपेट को अपने बड़े दस्तावेज़‑प्रोसेसिंग पाइपलाइन में एकीकृत करें ताकि EPS मैनिपुलेशन को स्वचालित किया जा सके, **crop EPS image** एसेट्स, और **trim EPS file** सामग्री को प्रभावी रूप से प्रबंधित किया जा सके।

---

**अंतिम अपडेट:** 2026-12-24  
**परीक्षित संस्करण:** Aspose.Page for Java 24.11  
**लेखक:** Aspose

## संबंधित ट्यूटोरियल

- [Java में Aspose.Page के साथ EPS फ़ाइलों को री-साइज़ कैसे करें](/page/java/manipulation-eps/resize/)
- [Aspose.Page Java (Metered License) के साथ EPS को PNG में कनवर्ट करें](/page/java/license-management/set-metered-license/)
- [Aspose Page Java ट्यूटोरियल – EPS फ़ाइलों में XMP मेटाडेटा जोड़ें](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}