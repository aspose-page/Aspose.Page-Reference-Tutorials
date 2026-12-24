---
date: 2026-12-24
description: Aprenda a reduzir o tamanho de arquivos EPS recortando arquivos EPS em
  Java usando Aspose.Page – um guia passo a passo que mostra como crop eps, crop eps
  image e trim eps file.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- how to crop eps
- crop eps image
- how to trim eps
lastmod: 2026-12-24
linktitle: Recortar arquivo EPS em Java
og_description: Aprenda a reduzir o tamanho de arquivos EPS recortando arquivos EPS
  em Java usando Aspose.Page – um guia rápido com código e dicas que mostra como crop
  EPS, crop EPS image e trim EPS file.
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: Como reduzir o tamanho de arquivos EPS recortando arquivos EPS em Java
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
title: Como recortar arquivos EPS em Java para reduzir o tamanho do arquivo EPS
url: /pt/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como recortar arquivos EPS em Java para reduzir o tamanho do arquivo EPS

## Introdução
Se você precisa **recortar arquivos EPS** programaticamente em uma aplicação Java e deseja **reduzir o tamanho do arquivo EPS**, você está no lugar certo. Neste tutorial percorreremos todo o processo de recorte de uma imagem EPS usando a poderosa biblioteca Aspose.Page for Java. Ao final do guia, você entenderá por que o recorte de EPS é importante, verá o código exato que precisa e estará pronto para integrar a solução em seus próprios projetos.

## Respostas rápidas
- **Qual biblioteca lida com recorte de EPS em Java?** Aspose.Page for Java.  
- **Quanto tempo leva para implementar um recorte básico?** Aproximadamente 5‑10 minutos.  
- **Preciso de uma licença para desenvolvimento?** Um teste gratuito funciona para avaliação; uma licença comercial é necessária para produção.  
- **Quais versões do Java são suportadas?** Java 8 e posteriores.  
- **Posso definir qualquer caixa delimitadora personalizada?** Sim – você fornece as coordenadas necessárias.

## O que é recorte de EPS e por que usá-lo?
O recorte de EPS cria uma nova caixa delimitadora que define a região visível de um arquivo EPS. Ao remover espaços em branco indesejados, você reduz imediatamente a contagem de bytes do arquivo e torna o manuseio de layout subsequente mais previsível. A operação não altera os dados vetoriais originais; ela simplesmente limita o que é renderizado, razão pela qual é uma forma segura de **reduzir o tamanho do arquivo EPS** sem perder qualidade.

## Por que recortar arquivos EPS?
Recortar arquivos EPS permite **reduzir o tamanho do arquivo em até 30 %**, eliminar margens excessivas e padronizar gráficos para pipelines de processamento em lote. Também acelera a renderização em dispositivos de baixa potência, pois menos dados precisam ser analisados. Em cenários de geração de documentos em larga escala, essa redução pode se traduzir em vários gigabytes economizados em milhares de recursos.

## Pré-requisitos
Antes de mergulharmos no código, certifique‑se de que você tem:

- **Biblioteca Aspose.Page for Java** instalada – faça o download a partir da página oficial [Página de lançamento do Aspose.Page para Java](https://releases.aspose.com/page/java/).  
- **Java Development Kit (JDK)** 8 ou posterior instalado em sua máquina.  
- **Uma pasta** para armazenar seu EPS de entrada (`input.eps`) e o arquivo recortado resultante (`output_crop.eps`).

## Importar pacotes
Primeiro, importe as classes Java necessárias. Este trecho permanece exatamente o mesmo do tutorial original:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## Como recortar imagem EPS em Java
Carregue seu EPS de origem, defina uma nova caixa delimitadora e chame a API de recorte – toda a operação é concluída em cinco etapas concisas. Você pode executar o recorte com apenas algumas chamadas de método, e a biblioteca lida com todos os cálculos de coordenadas de baixo nível para você, portanto não é necessário manipular a sintaxe EPS manualmente.

### Etapa 1: definir diretório do documento e fluxo de entrada
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
Aqui apontamos o código para a pasta que contém nosso arquivo EPS de origem e abrimos um fluxo para lê‑lo.

### Etapa 2: inicializar objeto PsDocument
A classe `PsDocument` é o objeto de nível superior do Aspose.Page que representa um único arquivo EPS na memória. Após a instanciação, todas as operações de leitura e gravação fluem através deste objeto.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
O objeto fornece acesso à caixa delimitadora original e a outros metadados.

### Etapa 3: extrair caixa delimitadora inicial
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
Extrair a caixa delimitadora original fornece as coordenadas da área visível atual – útil para decidir quanto você precisa cortar.

### Etapa 4: criar fluxo de saída
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
Abrimos um fluxo onde o EPS recortado será escrito.

### Etapa 5: definir nova caixa delimitadora e recortar
O método `cropEps` recorta o documento para uma nova caixa delimitadora e grava o resultado em um fluxo de saída.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
Forneça as quatro coordenadas (x inferior‑esquerdo, y inferior‑esquerdo, x superior‑direito, y superior‑direito) que definem a área que você deseja manter. O método realiza o recorte e grava o resultado em `output_crop.eps`.

## Problemas comuns e soluções
- **Coordenadas incorretas:** EPS usa pontos (1/72 polegada). Se o recorte parecer errado, verifique a conversão de unidades.  
- **Erros de arquivo não encontrado:** Certifique-se de que `dataDir` termina com o separador de caminho apropriado (`/` ou `\`).  
- **Exceções de licença:** Executar o código sem uma licença válida pode adicionar uma marca d'água ao resultado. Aplique sua licença temporária ou permanente antes do uso em produção.  
- **Manipulação de arquivos grandes:** Aspose.Page pode processar arquivos EPS maiores que 200 MB sem carregar todo o documento na memória, o que ajuda a manter o uso de memória baixo durante trabalhos em lote.

## Perguntas frequentes

**P: O Aspose.Page é compatível com Java 8?**  
R: Sim, o Aspose.Page funciona com Java 8 e qualquer versão posterior.

**P: Posso usar o Aspose.Page em projetos comerciais?**  
R: Absolutamente. Uma licença comercial é necessária para implantações em produção. Você pode obter uma na [página de compra da Aspose](https://purchase.aspose.com/buy).

**P: Onde posso encontrar recursos adicionais e suporte da comunidade?**  
R: Visite o [fórum oficial do Aspose.Page](https://forum.aspose.com/c/page/39) para discussões, exemplos de código e dicas de solução de problemas.

**P: Existe um teste gratuito disponível para avaliação?**  
R: Sim, você pode baixar um teste gratuito do Aspose.Page na página de lançamentos [Página de lançamentos do Aspose.Page](https://releases.aspose.com/).

**P: Como obtenho uma licença temporária para avaliação de curto prazo?**  
R: Uma licença temporária pode ser solicitada no portal de licenciamento [página de solicitação de licença temporária](https://purchase.aspose.com/temporary-license/).

## Conclusão
Agora você sabe **como recortar arquivos EPS** em Java usando Aspose.Page para **reduzir o tamanho do arquivo EPS**. Definindo uma caixa delimitadora personalizada e invocando `cropEps`, você pode cortar margens indesejadas ou isolar partes específicas de um gráfico EPS com apenas algumas linhas de código. Integre este trecho em seus pipelines de processamento de documentos maiores para automatizar a manipulação de EPS, **recortar ativos de imagem EPS** e **aparar o conteúdo de arquivos EPS** de forma eficiente.

---

**Last Updated:** 2026-12-24  
**Tested With:** Aspose.Page for Java 24.11  
**Author:** Aspose

## Tutoriais relacionados

- [Como redimensionar arquivos EPS em Java com Aspose.Page](/page/java/manipulation-eps/resize/)
- [Converter EPS para PNG com Aspose.Page Java (Licença Medida)](/page/java/license-management/set-metered-license/)
- [Tutorial Aspose Page Java – Adicionar metadados XMP a arquivos EPS](/page/java/xmp-metadata-manipulation/add-metadata/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}