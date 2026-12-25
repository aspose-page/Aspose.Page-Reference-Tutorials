---
date: 2026-12-25
description: Dowiedz się, jak zmniejszyć rozmiar pliku EPS, przycinając pliki EPS
  w języku Java przy użyciu Aspose.Page – przewodnik krok po kroku, który pokazuje,
  jak przyciąć EPS, przyciąć obraz EPS i trim plik EPS.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- how to crop eps
- Aspose.Page Java
- eps cropping java
lastmod: 2026-12-25
linktitle: Przytnij plik EPS w Java
og_description: Dowiedz się, jak zmniejszyć rozmiar pliku EPS, przycinając pliki EPS
  w języku Java przy użyciu Aspose.Page – szybki przewodnik z kodem i wskazówkami,
  który pomaga trimować grafikę i skutecznie zmniejszyć rozmiar pliku.
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: Jak przyciąć pliki EPS w języku Java, aby zmniejszyć rozmiar pliku EPS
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
title: Jak przyciąć pliki EPS w języku Java, aby zmniejszyć rozmiar pliku EPS
url: /pl/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak przyciąć pliki EPS w Javie, aby zmniejszyć rozmiar pliku EPS

## Wprowadzenie
Jeśli potrzebujesz **przycinać EPS** programowo w aplikacji Java i chcesz **zmniejszyć rozmiar pliku EPS**, trafiłeś we właściwe miejsce. W tym samouczku przeprowadzimy Cię przez cały proces przycinania obrazu EPS przy użyciu potężnej biblioteki Aspose.Page for Java. Po zakończeniu przewodnika zrozumiesz, dlaczego przycinanie EPS ma znaczenie, zobaczysz dokładny kod, którego potrzebujesz, i będziesz gotowy zintegrować rozwiązanie ze swoimi projektami.

## Szybkie odpowiedzi
- **Jaką bibliotekę używać do przycinania EPS w Javie?** Aspose.Page for Java.  
- **Jak długo trwa implementacja podstawowego przycięcia?** Około 5‑10 minut.  
- **Czy potrzebna jest licencja do rozwoju?** Darmowa wersja próbna działa w ocenie; licencja komercyjna jest wymagana w produkcji.  
- **Jakie wersje Javy są obsługiwane?** Java 8 i nowsze.  
- **Czy mogę zdefiniować własny prostokąt ograniczający?** Tak – podajesz potrzebne współrzędne.

## Czym jest przycinanie EPS i dlaczego warto je stosować?
Przycinanie EPS tworzy nowy prostokąt ograniczający, który definiuje widoczny obszar pliku EPS. Pozwala usunąć niepotrzebną białą przestrzeń, wyodrębnić potrzebną grafikę i w konsekwencji **zmniejszyć rozmiar pliku EPS**, zachowując integralność treści wizualnej. Redefiniując prostokąt ograniczający, unikniesz wstawiania pustych marginesów, które w przeciwnym razie zwiększałyby rozmiar pliku, co sprawia, że późniejsze PDF‑y lub raporty są bardziej kompaktowe i szybciej się renderują.

## Dlaczego przycinać pliki EPS?
Przycinanie plików EPS pozwala **zmniejszyć rozmiar pliku nawet o 30 %**, wyeliminować nadmiarowe marginesy i ustandaryzować grafikę dla potoków przetwarzania wsadowego. Jest to szczególnie cenne, gdy trzeba osadzić dziesiątki zasobów EPS w jednym PDF‑ie lub dostarczać grafikę do urządzeń o niskiej mocy, gdzie każdy kilobajt ma znaczenie. Redukcja przyspiesza także transfer sieciowy i poprawia ogólne czasy ładowania dokumentów.

## Wymagania wstępne
Zanim przejdziesz do kodu, upewnij się, że masz:

- **Aspose.Page for Java** zainstalowaną – pobierz ją z oficjalnej strony [Aspose.Page for Java release page](https://releases.aspose.com/page/java/) lub z głównej [Aspose.Page releases page](https://releases.aspose.com/).  
- **Java Development Kit (JDK)** w wersji 8 lub nowszej zainstalowany na swoim komputerze.  
- **Folder**, w którym przechowasz swój plik wejściowy EPS (`input.eps`) oraz wynikowy przycięty plik (`output_crop.eps`).

## Importowanie pakietów
Najpierw zaimportuj niezbędne klasy Java. Ten fragment pozostaje dokładnie taki sam jak w oryginalnym samouczku:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## Jak przyciąć obraz EPS w Javie
Wczytaj swój źródłowy EPS, zdefiniuj nowy prostokąt ograniczający i wywołaj API przycinania – cała operacja zostaje wykonana w pięciu zwięzłych krokach.

### Krok 1: ustaw katalog dokumentu i strumień wejściowy
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
Tutaj wskazujemy kod na folder, w którym znajduje się nasz plik źródłowy EPS i otwieramy strumień do jego odczytu.

### Krok 2: zainicjalizuj obiekt PsDocument
Klasa `PsDocument` reprezentuje plik EPS w pamięci, umożliwiając odczyt i modyfikację jego właściwości.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
Obiekt daje dostęp do oryginalnego prostokąta ograniczającego oraz innych metadanych.

### Krok 3: wyodrębnij początkowy prostokąt ograniczający
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
Wyodrębnienie oryginalnego prostokąta ograniczającego dostarcza współrzędne bieżącego widocznego obszaru – przydatne przy decydowaniu, ile należy przyciąć.

### Krok 4: utwórz strumień wyjściowy
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
Otwieramy strumień, w którym zostanie zapisany przycięty EPS.

### Krok 5: zdefiniuj nowy prostokąt ograniczający i przytnij
Metoda `cropEps` przycina dokument do nowego prostokąta ograniczającego i zapisuje wynik do strumienia wyjściowego.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
Podaj cztery współrzędne (dolny‑lewy x, dolny‑lewy y, górny‑prawy x, górny‑prawy y), które definiują obszar, który chcesz zachować. Metoda wykonuje przycinanie i zapisuje wynik do `output_crop.eps`.

## Typowe problemy i rozwiązania
- **Nieprawidłowe współrzędne:** EPS używa punktów (1/72 cala). Jeśli przycięcie wygląda niepoprawnie, sprawdź konwersję jednostek.  
- **Błędy „plik nie znaleziony”:** Upewnij się, że `dataDir` kończy się odpowiednim separatorem ścieżki (`/` lub `\`).  
- **Wyjątki licencyjne:** Uruchomienie kodu bez ważnej licencji może dodać znak wodny do wyniku. Zastosuj tymczasową lub stałą licencję przed użyciem w produkcji.

## Najczęściej zadawane pytania

**P: Czy Aspose.Page jest kompatybilny z Java 8?**  
O: Tak, Aspose.Page działa z Java 8 i każdą nowszą wersją.

**P: Czy mogę używać Aspose.Page w projektach komercyjnych?**  
O: Oczywiście. Licencja komercyjna jest wymagana przy wdrożeniach produkcyjnych. Możesz ją uzyskać na [Aspose purchase page](https://purchase.aspose.com/buy).

**P: Gdzie mogę znaleźć dodatkowe zasoby i wsparcie społeczności?**  
O: Odwiedź oficjalne [Aspose.Page forum](https://forum.aspose.com/c/page/39), aby uzyskać dyskusje, przykłady kodu i wskazówki rozwiązywania problemów.

**P: Czy dostępna jest darmowa wersja próbna do testów?**  
O: Tak, możesz pobrać darmową wersję próbną Aspose.Page ze strony wydań [Aspose.Page releases page](https://releases.aspose.com/page/java/).

**P: Jak uzyskać tymczasową licencję do krótkoterminowej oceny?**  
O: Tymczasową licencję można zamówić w portalu licencyjnym [temporary license request page](https://purchase.aspose.com/temporary-license/).

## Podsumowanie
Teraz wiesz, **jak przycinać pliki EPS** w Javie przy użyciu Aspose.Page, aby **zmniejszyć rozmiar pliku EPS**. Definiując własny prostokąt ograniczający i wywołując `cropEps`, możesz usunąć niechciane marginesy lub wyodrębnić konkretne części grafiki EPS za pomocą kilku linii kodu. Zintegruj ten fragment z większymi potokami przetwarzania dokumentów, aby automatyzować manipulację EPS, **przycinać obrazy EPS** i **obcinać zawartość plików EPS** efektywnie.

---

**Ostatnia aktualizacja:** 2026-12-25  
**Testowano z:** Aspose.Page for Java 24.11  
**Autor:** Aspose

## Powiązane samouczki

- [Jak zmienić rozmiar plików EPS w Javie przy użyciu Aspose.Page](/page/java/manipulation-eps/resize/)
- [Konwertuj EPS do PNG przy użyciu Aspose.Page Java (licencja metrowana)](/page/java/license-management/set-metered-license/)
- [Samouczek Aspose Page Java – Dodaj metadane XMP do plików EPS](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}