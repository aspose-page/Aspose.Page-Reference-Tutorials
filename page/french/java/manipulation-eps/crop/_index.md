---
date: 2026-12-25
description: Apprenez comment réduire la taille des fichiers EPS en les recadrant
  en Java avec Aspose.Page – un guide étape par étape qui montre comment recadrer
  un EPS, recadrer une image EPS et couper un fichier EPS.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- crop eps java
- Aspose.Page Java
- EPS cropping Java
lastmod: 2026-12-25
linktitle: Recadrer un fichier EPS en Java
og_description: Apprenez comment réduire la taille des fichiers EPS en les recadrant
  en Java avec Aspose.Page. Ce guide vous présente le code exact, explique pourquoi
  le recadrage est important et donne des conseils pour gérer efficacement les graphiques
  volumineux.
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: Comment recadrer des fichiers EPS en Java pour réduire la taille des fichiers
  EPS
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
title: Comment recadrer des fichiers EPS en Java pour réduire la taille des fichiers
  EPS
url: /fr/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment recadrer les fichiers EPS en Java pour réduire la taille des fichiers EPS

## Introduction
Si vous devez **recadrer des fichiers EPS** de manière programmatique dans une application Java et que vous souhaitez **réduire la taille des fichiers EPS**, vous êtes au bon endroit. Dans ce tutoriel, nous parcourrons l’ensemble du processus de recadrage d’une image EPS à l’aide de la puissante bibliothèque Aspose.Page for Java. À la fin du guide, vous comprendrez pourquoi le recadrage EPS est important, verrez le code exact dont vous avez besoin et serez prêt à intégrer la solution dans vos propres projets.

## Réponses rapides
- **Quelle bibliothèque gère le recadrage EPS en Java ?** Aspose.Page for Java.  
- **Combien de temps faut‑il pour implémenter un recadrage de base ?** Environ 5‑10 minutes.  
- **Ai‑je besoin d’une licence pour le développement ?** Un essai gratuit suffit pour l’évaluation ; une licence commerciale est requise pour la production.  
- **Quelles versions de Java sont prises en charge ?** Java 8 et versions ultérieures.  
- **Puis‑je définir une boîte englobante personnalisée ?** Oui – vous fournissez les coordonnées dont vous avez besoin.  
- **Quelle réduction de taille puis‑je attendre ?** Jusqu’à 30 % de fichiers plus petits lorsque vous supprimez les espaces blancs excessifs.  
- **Aspose.Page gère‑t‑il les gros fichiers EPS ?** Oui, il peut traiter des documents jusqu’à 500 Mo sans charger le fichier complet en mémoire.

## Qu’est‑ce que le recadrage EPS et pourquoi l’utiliser ?
**Le recadrage EPS crée une nouvelle boîte englobante qui définit la région visible d’un fichier EPS.** Il supprime les marges inutilisées et isole la zone graphique dont vous avez réellement besoin. En redéfinissant la boîte englobante, vous **réduisez directement la taille du fichier EPS**, ce qui accélère le traitement en aval, diminue les coûts de stockage et améliore les performances de rendu sur les appareils à faible puissance.

## Pourquoi recadrer les fichiers EPS ?
Recadrer les fichiers EPS vous permet de **réduire la taille du fichier jusqu’à 30 %**, d’éliminer les marges superflues et de standardiser les graphiques pour les pipelines de traitement par lots. C’est particulièrement utile lors de l’intégration de dizaines d’actifs EPS dans un seul PDF, de la génération de documents prêts à l’impression ou de la diffusion de graphiques vers des clients mobiles où la bande passante est limitée.

## Pourquoi utiliser Aspose.Page pour le recadrage EPS ?
Aspose.Page for Java prend en charge **plus de 30 formats vectoriels et raster** (dont EPS, PDF, SVG, AI) et peut traiter des fichiers jusqu’à **500 Mo** sans charger le document complet en mémoire. La bibliothèque fournit une API fluide unique qui fonctionne sous Windows, Linux et macOS, ce qui en fait un choix fiable pour les solutions d’entreprise multiplateformes.

## Prérequis
Avant de plonger dans le code, assurez‑vous d’avoir :

- Bibliothèque **Aspose.Page for Java** installée – téléchargez‑la depuis la page officielle [page de publication Aspose.Page pour Java](https://releases.aspose.com/page/java/).  
- **Java Development Kit (JDK)** 8 ou ultérieur installé sur votre machine.  
- **Un dossier** pour stocker votre EPS d’entrée (`input.eps`) et le fichier recadré résultant (`output_crop.eps`).  
- Facultatif : un fichier de licence Aspose.Page valide si vous prévoyez d’exécuter le code en production.

## Importer les packages
Tout d’abord, importez les classes Java nécessaires. Cet extrait reste exactement tel qu’il apparaît dans le tutoriel original :

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## Comment recadrer une image EPS en Java
Chargez votre EPS source, définissez une nouvelle boîte englobante et appelez l’API de recadrage – l’opération complète se déroule en cinq étapes concises. La méthode ci‑dessous lit l’EPS, supprime les espaces blancs indésirables et écrit le résultat recadré dans un nouveau fichier, tout en conservant la qualité vectorielle d’origine.

## Comment réduire la taille d’un fichier EPS en le recadrant en Java ?
Vous obtenez une réduction de taille en chargeant l’EPS, en extrayant sa boîte englobante d’origine, en définissant une boîte plus serrée qui exclut les marges vides, puis en invoquant `cropEps`. L’API réécrit uniquement la partie visible, de sorte que le fichier de sortie contient moins de commandes de dessin et un en‑tête plus petit, ce qui donne un fichier nettement plus léger.

### Étape 1 : définir le répertoire du document et le flux d’entrée
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
Ici nous indiquons le code vers le dossier contenant notre fichier EPS source et ouvrons un flux pour le lire.

### Étape 2 : initialiser l’objet PsDocument
La classe `PsDocument` représente un fichier EPS en mémoire, vous permettant de lire et de modifier ses propriétés.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
L’objet vous donne accès à la boîte englobante d’origine et à d’autres métadonnées.

### Étape 3 : extraire la boîte englobante initiale
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
L’extraction de la boîte englobante d’origine vous fournit les coordonnées de la zone visible actuelle – pratique pour décider de la quantité à découper.

### Étape 4 : créer le flux de sortie
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
Nous ouvrons un flux où l’EPS recadré sera écrit.

### Étape 5 : définir la nouvelle boîte englobante et recadrer
`cropEps` est une méthode qui découpe le document selon une nouvelle boîte englobante et écrit le résultat dans un flux de sortie.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
Fournissez les quatre coordonnées (x inférieur‑gauche, y inférieur‑gauche, x supérieur‑droit, y supérieur‑droit) qui définissent la zone à conserver. La méthode effectue le recadrage et écrit le résultat dans `output_crop.eps`.

## Problèmes courants et solutions
- **Coordonnées incorrectes :** EPS utilise des points (1/72 pouce). Si le recadrage semble erroné, revérifiez la conversion d’unité.  
- **Erreurs de fichier introuvable :** Assurez‑vous que `dataDir` se termine par le séparateur de chemin approprié (`/` ou `\`).  
- **Exceptions de licence :** Exécuter le code sans licence valide peut ajouter un filigrane à la sortie. Appliquez votre licence temporaire ou permanente avant l’utilisation en production.  
- **Utilisation mémoire pour les gros fichiers :** Pour les fichiers supérieurs à 200 Mo, augmentez la taille du tas JVM (`-Xmx2g`) afin d’éviter `OutOfMemoryError`.  
- **Espaces blancs inattendus :** Certains fichiers EPS contiennent des commentaires cachés qui affectent la boîte englobante ; utilisez `PsDocument.getPageInfo().clearComments()` avant le recadrage si nécessaire.

## Questions fréquemment posées

**Q : Aspose.Page est‑il compatible avec Java 8 ?**  
R : Oui, Aspose.Page fonctionne avec Java 8 et toutes les versions ultérieures.

**Q : Puis‑je utiliser Aspose.Page pour des projets commerciaux ?**  
R : Absolument. Une licence commerciale est requise pour les déploiements en production. Vous pouvez en obtenir une sur la [page d’achat Aspose](https://purchase.aspose.com/buy).

**Q : Où trouver des ressources supplémentaires et le support communautaire ?**  
R : Visitez le forum officiel [Aspose.Page forum](https://forum.aspose.com/c/page/39) pour des discussions, des exemples de code et des conseils de dépannage.

**Q : Existe‑t‑il un essai gratuit disponible pour les tests ?**  
R : Oui, vous pouvez télécharger un essai gratuit d’Aspose.Page depuis la page des versions [page de publication Aspose.Page](https://releases.aspose.com/).

**Q : Comment obtenir une licence temporaire pour une évaluation à court terme ?**  
R : Une licence temporaire peut être demandée via le portail de licences [page de demande de licence temporaire](https://purchase.aspose.com/temporary-license/).

## Conclusion
Vous savez maintenant **comment recadrer des fichiers EPS** en Java à l’aide d’Aspose.Page pour **réduire la taille des fichiers EPS**. En définissant une boîte englobante personnalisée et en invoquant `cropEps`, vous pouvez éliminer les marges indésirables ou isoler des parties spécifiques d’un graphique EPS en quelques lignes de code. Intégrez cet extrait dans vos pipelines de traitement de documents plus larges pour automatiser la manipulation d’EPS, **recadrer les actifs d’image EPS** et **rogner le contenu des fichiers EPS** efficacement. Grâce au large support de formats et au moteur haute performance d’Aspose.Page, vous pouvez gérer des opérations par lots sur des centaines de fichiers sans sacrifier vitesse ni qualité.

---

**Dernière mise à jour :** 2026-12-25  
**Testé avec :** Aspose.Page for Java 24.11  
**Auteur :** Aspose

## Tutoriels associés

- [Comment redimensionner les fichiers EPS en Java avec Aspose.Page](/page/java/manipulation-eps/resize/)
- [Convertir EPS en PNG avec Aspose.Page Java (licence à compte‑mesure)](/page/java/license-management/set-metered-license/)
- [Tutoriel Aspose Page Java – Ajouter des métadonnées XMP aux fichiers EPS](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< blocks/products/pf/backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}