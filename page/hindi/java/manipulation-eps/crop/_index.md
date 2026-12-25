---
date: 2026-12-25
description: Aspose.Page का उपयोग करके Java में EPS फ़ाइलों को crop करके EPS फ़ाइल
  आकार कम करना सीखें – एक step‑by‑step गाइड जो दिखाता है कि कैसे EPS को crop करें,
  EPS इमेज को crop करें और EPS फ़ाइल को trim करें।
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- crop eps java
- Aspose.Page Java
- EPS cropping Java
lastmod: 2026-12-25
linktitle: Java में EPS फ़ाइल को crop करें
og_description: Aspose.Page का उपयोग करके Java में EPS फ़ाइलों को crop करके EPS फ़ाइल
  आकार कम करना सीखें। यह गाइड आपको सटीक code के माध्यम से ले जाता है, बताता है कि
  crop क्यों महत्वपूर्ण है, और बड़े graphics को कुशलता से संभालने के टिप्स दिखाता
  है।
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: Java में EPS फ़ाइलों को crop करके EPS फ़ाइल आकार कम करने का तरीका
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
title: Java में EPS फ़ाइलों को crop करके EPS फ़ाइल आकार कम करने का तरीका
url: /hi/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java में EPS फ़ाइलों को क्रॉप करके EPS फ़ाइल आकार कम कैसे करें

## परिचय
यदि आपको Java एप्लिकेशन में प्रोग्रामेटिक रूप से **EPS फ़ाइलों को क्रॉप** करने की आवश्यकता है और **EPS फ़ाइल आकार कम** करना चाहते हैं, तो आप सही जगह पर आए हैं। इस ट्यूटोरियल में हम Aspose.Page for Java लाइब्रेरी का उपयोग करके EPS इमेज को क्रॉप करने की पूरी प्रक्रिया को समझेंगे। गाइड के अंत तक आप समझेंगे कि EPS को क्रॉप करना क्यों महत्वपूर्ण है, आवश्यक कोड देखेंगे, और इसे अपने प्रोजेक्ट्स में इंटीग्रेट करने के लिए तैयार होंगे।

## त्वरित उत्तर
- **Java में EPS क्रॉपिंग को संभालने वाली लाइब्रेरी कौन सी है?** Aspose.Page for Java.  
- **एक बुनियादी क्रॉप को लागू करने में कितना समय लगता है?** लगभग 5‑10 मिनट।  
- **क्या विकास के लिए मुझे लाइसेंस की आवश्यकता है?** मूल्यांकन के लिए एक फ्री ट्रायल काम करता है; उत्पादन के लिए एक व्यावसायिक लाइसेंस आवश्यक है।  
- **कौन से Java संस्करण समर्थित हैं?** Java 8 और उसके बाद के संस्करण।  
- **क्या मैं कोई कस्टम बाउंडिंग बॉक्स परिभाषित कर सकता हूँ?** हाँ – आप आवश्यक निर्देशांक प्रदान करते हैं।  
- **मैं किस आकार में कमी की उम्मीद कर सकता हूँ?** अत्यधिक व्हाइटस्पेस को ट्रिम करने पर फ़ाइलें 30 % तक छोटी हो सकती हैं।  
- **क्या Aspose.Page बड़े EPS फ़ाइलों को संभालता है?** हाँ, यह पूरी फ़ाइल को मेमोरी में लोड किए बिना 500 MB तक के दस्तावेज़ प्रोसेस कर सकता है।

## EPS क्रॉपिंग क्या है और इसे क्यों उपयोग करें?
**EPS क्रॉपिंग एक नया बाउंडिंग बॉक्स बनाता है जो EPS फ़ाइल के दृश्यमान क्षेत्र को परिभाषित करता है।** यह अप्रयुक्त मार्जिन को हटाता है और ग्राफ़िक क्षेत्र को अलग करता है जिसकी आपको वास्तव में आवश्यकता है। बाउंडिंग बॉक्स को पुनः परिभाषित करके आप सीधे **EPS फ़ाइल आकार कम** करते हैं, जिससे डाउनस्ट्रीम प्रोसेसिंग तेज़ होती है, स्टोरेज लागत घटती है, और लो‑पावर डिवाइसों पर रेंडरिंग प्रदर्शन बेहतर होता है।

## EPS फ़ाइलों को क्यों क्रॉप करें?
क्रॉपिंग से आप **फ़ाइल आकार को 30 % तक घटा** सकते हैं, अतिरिक्त मार्जिन हटाते हैं, और बैच प्रोसेसिंग पाइपलाइन के लिए ग्राफ़िक्स को मानकीकृत करते हैं। यह विशेष रूप से तब मूल्यवान होता है जब आप कई EPS एसेट्स को एक ही PDF में एम्बेड करते हैं, प्रिंट‑रेडी दस्तावेज़ बनाते हैं, या मोबाइल क्लाइंट्स को ग्राफ़िक्स प्रदान करते हैं जहाँ बैंडविड्थ सीमित होती है।

## EPS क्रॉपिंग के लिए Aspose.Page का उपयोग क्यों करें?
Aspose.Page for Java **30+ वेक्टर और रास्टर फ़ॉर्मैट** (जैसे EPS, PDF, SVG, AI) को सपोर्ट करता है और **500 MB** तक की फ़ाइलों को पूरी दस्तावेज़ को मेमोरी में लोड किए बिना प्रोसेस कर सकता है। लाइब्रेरी एक ही, फ़्लुएंट API प्रदान करती है जो Windows, Linux, और macOS पर काम करती है, जिससे यह क्रॉस‑प्लेटफ़ॉर्म एंटरप्राइज़ समाधान के लिए भरोसेमंद विकल्प बनती है।

## पूर्वापेक्षाएँ
शुरू करने से पहले सुनिश्चित करें कि आपके पास निम्नलिखित हों:

- **Aspose.Page for Java** लाइब्रेरी स्थापित हो – इसे आधिकारिक पेज से डाउनलोड करें [Aspose.Page for Java release page](https://releases.aspose.com/page/java/)।  
- **Java Development Kit (JDK)** 8 या बाद का आपके मशीन पर स्थापित हो।  
- **एक फ़ोल्डर** जहाँ आप अपने इनपुट EPS (`input.eps`) और परिणामी क्रॉप्ड फ़ाइल (`output_crop.eps`) को स्टोर करेंगे।  
- वैकल्पिक: यदि आप कोड को प्रोडक्शन में चलाने की योजना बना रहे हैं तो एक वैध Aspose.Page लाइसेंस फ़ाइल।

## पैकेज आयात करें
सबसे पहले, आवश्यक Java क्लासेस को इम्पोर्ट करें। यह स्निपेट मूल ट्यूटोरियल के समान ही रहेगा:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## Java में EPS इमेज को कैसे क्रॉप करें
अपने स्रोत EPS को लोड करें, नया बाउंडिंग बॉक्स परिभाषित करें, और क्रॉपिंग API को कॉल करें – पूरी प्रक्रिया पाँच संक्षिप्त चरणों में पूरी होती है। नीचे दिया गया मेथड EPS को पढ़ता है, अनावश्यक व्हाइटस्पेस को ट्रिम करता है, और क्रॉप्ड परिणाम को नई फ़ाइल में लिखता है, जबकि मूल वेक्टर क्वालिटी को बरकरार रखता है।

## Java में EPS को क्रॉप करके EPS फ़ाइल आकार कैसे कम करें?
फ़ाइल‑साइज़ कमी आप EPS को लोड करके, उसके मूल बाउंडिंग बॉक्स को निकालकर, एक टाइटर बॉक्स परिभाषित करके (जो खाली मार्जिन को बाहर रखता है), और फिर `cropEps` को इनवोक करके प्राप्त करते हैं। API केवल दृश्यमान भाग को फिर से लिखता है, इसलिए आउटपुट फ़ाइल में कम ड्रॉइंग कमांड और छोटा हेडर होता है, जिससे फ़ाइल हल्की बनती है।

### चरण 1: दस्तावेज़ डायरेक्टरी और इनपुट स्ट्रीम सेट करें
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
यहाँ हम कोड को उस फ़ोल्डर की ओर इंगित करते हैं जहाँ हमारा स्रोत EPS फ़ाइल स्थित है और उसे पढ़ने के लिए एक स्ट्रीम खोलते हैं।

### चरण 2: PsDocument ऑब्जेक्ट को इनिशियलाइज़ करें
`PsDocument` क्लास मेमोरी में EPS फ़ाइल का प्रतिनिधित्व करती है, जिससे आप उसकी प्रॉपर्टीज़ को पढ़ और संशोधित कर सकते हैं।  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
यह ऑब्जेक्ट आपको मूल बाउंडिंग बॉक्स और अन्य मेटाडेटा तक पहुँच देता है।

### चरण 3: प्रारंभिक बाउंडिंग बॉक्स निकालें
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
मूल बाउंडिंग बॉक्स निकालने से आपको वर्तमान दृश्यमान क्षेत्र के निर्देशांक मिलते हैं – यह तय करने में मदद करता है कि आपको कितना ट्रिम करना है।

### चरण 4: आउटपुट स्ट्रीम बनाएं
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
हम एक स्ट्रीम खोलते हैं जहाँ क्रॉप्ड EPS लिखा जाएगा।

### चरण 5: नया बाउंडिंग बॉक्स परिभाषित करें और क्रॉप करें
`cropEps` एक मेथड है जो दस्तावेज़ को नए बाउंडिंग बॉक्स तक ट्रिम करता है और परिणाम को आउटपुट स्ट्रीम में लिखता है।  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
वह चार निर्देशांक (निचला‑बायाँ x, निचला‑बायाँ y, ऊपरी‑दायाँ x, ऊपरी‑दायाँ y) प्रदान करें जो वह क्षेत्र परिभाषित करते हैं जिसे आप रखना चाहते हैं। मेथड क्रॉपिंग करता है और परिणाम `output_crop.eps` में लिखता है।

## सामान्य समस्याएँ और समाधान
- **गलत निर्देशांक:** EPS पॉइंट्स (1/72 इंच) का उपयोग करता है। यदि क्रॉप गलत दिखे, तो यूनिट कन्वर्ज़न को दोबारा जांचें।  
- **फ़ाइल नहीं मिली त्रुटियाँ:** सुनिश्चित करें कि `dataDir` उचित पाथ सेपरेटर (`/` या `\`) के साथ समाप्त हो।  
- **लाइसेंस अपवाद:** वैध लाइसेंस के बिना कोड चलाने पर आउटपुट में वॉटरमार्क जुड़ सकता है। उत्पादन उपयोग से पहले अपना टेम्पररी या स्थायी लाइसेंस लागू करें।  
- **बड़ी फ़ाइल मेमोरी उपयोग:** 200 MB से बड़ी फ़ाइलों के लिए JVM हीप साइज (`-Xmx2g`) बढ़ाएँ ताकि `OutOfMemoryError` से बचा जा सके।  
- **अनपेक्षित व्हाइटस्पेस:** कुछ EPS फ़ाइलों में छिपी टिप्पणियाँ होती हैं जो बाउंडिंग बॉक्स को प्रभावित करती हैं; आवश्यक होने पर क्रॉप करने से पहले `PsDocument.getPageInfo().clearComments()` का उपयोग करें।

## अक्सर पूछे जाने वाले प्रश्न

**Q: क्या Aspose.Page Java 8 के साथ संगत है?**  
A: हाँ, Aspose.Page Java 8 और बाद के सभी संस्करणों के साथ काम करता है।

**Q: क्या मैं Aspose.Page का उपयोग व्यावसायिक प्रोजेक्ट्स के लिए कर सकता हूँ?**  
A: बिल्कुल। उत्पादन में तैनाती के लिए एक व्यावसायिक लाइसेंस आवश्यक है। आप इसे यहाँ से प्राप्त कर सकते हैं [Aspose purchase page](https://purchase.aspose.com/buy)।

**Q: अतिरिक्त संसाधन और समुदाय समर्थन कहाँ मिल सकता है?**  
A: आधिकारिक [Aspose.Page forum](https://forum.aspose.com/c/page/39) पर चर्चा, कोड सैंपल और ट्रबलशूटिंग टिप्स देखें।

**Q: परीक्षण के लिए कोई फ्री ट्रायल उपलब्ध है?**  
A: हाँ, आप रिलीज़ पेज से Aspose.Page का फ्री ट्रायल डाउनलोड कर सकते हैं [Aspose.Page releases page](https://releases.aspose.com/)।

**Q: शॉर्ट‑टर्म इवैल्यूएशन के लिए टेम्पररी लाइसेंस कैसे प्राप्त करें?**  
A: टेम्पररी लाइसेंस लाइसेंसिंग पोर्टल से अनुरोध किया जा सकता है [temporary license request page](https://purchase.aspose.com/temporary-license/)।

## निष्कर्ष
अब आप **Java में Aspose.Page का उपयोग करके EPS फ़ाइलों को क्रॉप** करके **EPS फ़ाइल आकार कम** करना जानते हैं। एक कस्टम बाउंडिंग बॉक्स परिभाषित करके और `cropEps` को इनवोक करके आप अनावश्यक मार्जिन को ट्रिम या EPS ग्राफ़िक के विशिष्ट हिस्से को अलग कर सकते हैं, वह भी कुछ ही कोड लाइनों में। इस स्निपेट को अपने बड़े दस्तावेज़‑प्रोसेसिंग पाइपलाइन में इंटीग्रेट करें ताकि EPS मैनिपुलेशन को ऑटोमेट किया जा सके, **EPS इमेज** एसेट्स को क्रॉप किया जा सके, और **EPS फ़ाइल** सामग्री को प्रभावी रूप से ट्रिम किया जा सके। Aspose.Page के व्यापक फ़ॉर्मेट सपोर्ट और हाई‑परफ़ॉर्मेंस इंजन के साथ, आप सैकड़ों फ़ाइलों पर बैच ऑपरेशन बिना गति या क्वालिटी खोए संभाल सकते हैं।

---

**Last Updated:** 2026-12-25  
**Tested With:** Aspose.Page for Java 24.11  
**Author:** Aspose

## संबंधित ट्यूटोरियल

- [Java में Aspose.Page के साथ EPS फ़ाइलों को री‑साइज़ कैसे करें](/page/java/manipulation-eps/resize/)
- [Aspose.Page Java (Metered License) के साथ EPS को PNG में कनवर्ट करें](/page/java/license-management/set-metered-license/)
- [Aspose Page Java ट्यूटोरियल – EPS फ़ाइलों में XMP मेटाडेटा जोड़ें](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< blocks/products/pf/backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}