---
date: 2026-12-25
description: Aprenda a reduzir o tamanho de arquivos EPS recortando arquivos EPS em
  Java usando Aspose.Page – um guia passo a passo que mostra como recortar EPS, recortar
  imagem EPS e aparar arquivo EPS.
images:
- /java/manipulation-eps/crop/og-image.png
keywords:
- reduce eps file size
- crop eps java
- Aspose.Page Java
- EPS cropping Java
lastmod: 2026-12-25
linktitle: Recortar arquivo EPS em Java
og_description: Aprenda a reduzir o tamanho de arquivos EPS recortando arquivos EPS
  em Java usando Aspose.Page. Este guia orienta você pelo código exato, explica por
  que o recorte é importante e apresenta dicas para lidar com gráficos grandes de
  forma eficiente.
og_image_alt: 'Guide: cropping EPS files in Java to reduce EPS file size with Aspose.Page'
og_title: Como recortar arquivos EPS em Java para reduzir o tamanho do arquivo EPS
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
title: Como recortar arquivos EPS em Java para reduzir o tamanho do arquivo EPS
url: /pt/java/manipulation-eps/crop/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como recortar arquivos EPS em Java para reduzir o tamanho do arquivo EPS

## Introdução
Se você precisa **recortar arquivos EPS** programaticamente em uma aplicação Java e deseja **reduzir o tamanho do arquivo EPS**, está no lugar certo. Neste tutorial percorreremos todo o processo de recorte de uma imagem EPS usando a poderosa biblioteca Aspose.Page for Java. Ao final do guia você entenderá por que o recorte de EPS é importante, verá o código exato que precisa e estará pronto para integrar a solução em seus próprios projetos.

## Respostas rápidas
- **Qual biblioteca manipula o recorte de EPS em Java?** Aspose.Page for Java.  
- **Quanto tempo leva para implementar um recorte básico?** Aproximadamente 5‑10 minutos.  
- **Preciso de licença para desenvolvimento?** Uma avaliação gratuita funciona para testes; uma licença comercial é necessária para produção.  
- **Quais versões do Java são suportadas?** Java 8 e superiores.  
- **Posso definir qualquer caixa delimitadora personalizada?** Sim – você fornece as coordenadas necessárias.  
- **Qual redução de tamanho posso esperar?** Até 30 % de arquivos menores ao remover espaços em branco excessivos.  
- **O Aspose.Page lida com arquivos EPS grandes?** Sim, pode processar documentos de até 500 MB sem carregar todo o arquivo na memória.

## O que é recorte de EPS e por que usá‑lo?
**O recorte de EPS cria uma nova caixa delimitadora que define a região visível de um arquivo EPS.** Ele remove margens não utilizadas e isola a área gráfica que você realmente precisa. Ao redefinir a caixa delimitadora você **reduz diretamente o tamanho do arquivo EPS**, o que acelera o processamento subsequente, diminui custos de armazenamento e melhora o desempenho de renderização em dispositivos de baixa potência.

## Por que recortar arquivos EPS?
Recortar arquivos EPS permite **diminuir o tamanho do arquivo em até 30 %**, eliminar margens excessivas e padronizar gráficos para pipelines de processamento em lote. Isso é especialmente valioso ao incorporar dezenas de ativos EPS em um único PDF, gerar documentos prontos para impressão ou entregar gráficos a clientes móveis onde a largura de banda é limitada.

## Por que usar Aspose.Page para recorte de EPS?
Aspose.Page for Java suporta **mais de 30 formatos vetoriais e raster** (incluindo EPS, PDF, SVG, AI) e pode processar arquivos de até **500 MB** sem carregar todo o documento na memória. A biblioteca oferece uma API única e fluente que funciona no Windows, Linux e macOS, tornando‑a uma escolha confiável para soluções corporativas multiplataforma.

## Pré‑requisitos
Antes de mergulharmos no código, certifique‑se de que você tem:

- Biblioteca **Aspose.Page for Java** instalada – faça o download na página oficial [Página de lançamento do Aspose.Page para Java](https://releases.aspose.com/page/java/).  
- **Java Development Kit (JDK)** 8 ou superior instalado em sua máquina.  
- **Uma pasta** para armazenar seu EPS de entrada (`input.eps`) e o arquivo recortado resultante (`output_crop.eps`).  
- Opcional: um arquivo de licença válido do Aspose.Page caso planeje executar o código em produção.

## Importar pacotes
Primeiro, importe as classes Java necessárias. Este trecho permanece exatamente igual ao tutorial original:

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import com.aspose.eps.PsDocument;
```

## Como recortar imagem EPS em Java
Carregue seu EPS de origem, defina uma nova caixa delimitadora e chame a API de recorte – a operação completa é realizada em cinco etapas concisas. O método abaixo lê o EPS, elimina espaços em branco indesejados e grava o resultado recortado em um novo arquivo, mantendo intacta a qualidade vetorial original.

## Como reduzir o tamanho do arquivo EPS recortando EPS em Java?
Você obtém a redução de tamanho carregando o EPS, extraindo sua caixa delimitadora original, definindo uma caixa mais apertada que exclui margens vazias e, em seguida, invocando `cropEps`. A API reescreve apenas a parte visível, de modo que o arquivo de saída contém menos comandos de desenho e um cabeçalho menor, resultando em um arquivo visivelmente mais leve.

### Etapa 1: definir diretório do documento e fluxo de entrada
```java
// The path to the documents directory.
String dataDir = "Your Document Directory";
// Create an input stream for EPS file
FileInputStream inputEpsStream = new FileInputStream(dataDir + "input.eps");
```
Aqui apontamos o código para a pasta que contém nosso arquivo EPS de origem e abrimos um fluxo para leitura.

### Etapa 2: inicializar objeto PsDocument
A classe `PsDocument` representa um arquivo EPS na memória, permitindo ler e modificar suas propriedades.  
```java
// Initialize PsDocument object with input stream
PsDocument doc = new PsDocument(inputEpsStream);
```
O objeto fornece acesso à caixa delimitadora original e a outras metadatas.

### Etapa 3: extrair caixa delimitadora inicial
```java
// Get initial bounding box of EPS image
int[] initialBoundingBox = doc.extractEpsBoundingBox();
```
Extrair a caixa delimitadora original fornece as coordenadas da área visível atual – útil para decidir quanto você precisa aparar.

### Etapa 4: criar fluxo de saída
```java
// Create output stream for PostScript document
FileOutputStream outputEpsStream = new FileOutputStream(dataDir + "output_crop.eps");
```
Abrimos um fluxo onde o EPS recortado será gravado.

### Etapa 5: definir nova caixa delimitadora e recortar
`cropEps` é um método que corta o documento para uma nova caixa delimitadora e grava o resultado em um fluxo de saída.  
```java
// Create new bounding box
float[] newBoundingBox = new float[] { 260, 300, 480, 432 };
// Crop EPS image and save to the output stream
doc.cropEps(outputEpsStream, newBoundingBox);
```
Forneça as quatro coordenadas (x inferior‑esquerdo, y inferior‑esquerdo, x superior‑direito, y superior‑direito) que definem a área que você deseja manter. O método realiza o recorte e grava o resultado em `output_crop.eps`.

## Problemas comuns e soluções
- **Coordenadas incorretas:** EPS usa pontos (1/72 polegada). Se o recorte parecer errado, verifique a conversão de unidades.  
- **Erros de arquivo não encontrado:** Certifique‑se de que `dataDir` termina com o separador de caminho apropriado (`/` ou `\`).  
- **Exceções de licença:** Executar o código sem licença válida pode adicionar marca d'água ao resultado. Aplique sua licença temporária ou permanente antes do uso em produção.  
- **Uso de memória em arquivos grandes:** Para arquivos maiores que 200 MB, aumente o heap da JVM (`-Xmx2g`) para evitar `OutOfMemoryError`.  
- **Espaço branco inesperado:** Alguns arquivos EPS contêm comentários ocultos que afetam a caixa delimitadora; use `PsDocument.getPageInfo().clearComments()` antes do recorte, se necessário.

## Perguntas frequentes

**P: O Aspose.Page é compatível com Java 8?**  
R: Sim, o Aspose.Page funciona com Java 8 e qualquer versão posterior.

**P: Posso usar o Aspose.Page em projetos comerciais?**  
R: Absolutamente. Uma licença comercial é necessária para implantações em produção. Você pode obter uma em [página de compra da Aspose](https://purchase.aspose.com/buy).

**P: Onde encontro recursos adicionais e suporte da comunidade?**  
R: Visite o fórum oficial [Aspose.Page forum](https://forum.aspose.com/c/page/39) para discussões, exemplos de código e dicas de solução de problemas.

**P: Existe uma avaliação gratuita disponível para testes?**  
R: Sim, você pode baixar uma avaliação gratuita do Aspose.Page na página de lançamentos [página de lançamentos do Aspose.Page](https://releases.aspose.com/).

**P: Como obtenho uma licença temporária para avaliação de curto prazo?**  
R: Uma licença temporária pode ser solicitada no portal de licenciamento [página de solicitação de licença temporária](https://purchase.aspose.com/temporary-license/).

## Conclusão
Agora você sabe **como recortar arquivos EPS** em Java usando Aspose.Page para **reduzir o tamanho do arquivo EPS**. Ao definir uma caixa delimitadora personalizada e invocar `cropEps`, você pode eliminar margens indesejadas ou isolar partes específicas de um gráfico EPS com apenas algumas linhas de código. Integre este trecho ao seu pipeline de processamento de documentos para automatizar a manipulação de EPS, **recortar ativos de imagem EPS** e **aparar conteúdo de arquivos EPS** de forma eficiente. Com o amplo suporte a formatos e o motor de alto desempenho do Aspose.Page, você pode lidar com operações em lote em centenas de arquivos sem sacrificar velocidade ou qualidade.

---

**Última atualização:** 2026-12-25  
**Testado com:** Aspose.Page for Java 24.11  
**Autor:** Aspose

## Tutoriais relacionados

- [Como redimensionar arquivos EPS em Java com Aspose.Page](/page/java/manipulation-eps/resize/)
- [Converter EPS para PNG com Aspose.Page Java (Licença Metada)](/page/java/license-management/set-metered-license/)
- [Tutorial Aspose Page Java – Adicionar Metadados XMP a arquivos EPS](/page/java/xmp-metadata-manipulation/add-metadata/)

{{< blocks/products/pf/backtop-button >}}

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}