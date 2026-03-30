---
description: "Estilização CSS para produção de documentos Markdown"
author: "João Ferreira"
contact: "https://github.com/joaoferreirape"
date: "2026-03-28"
updated: "2026-03-28"
category: "Documentação"
status: "draft"
tags: [css, documentation, markdown]
license: "MIT"
version: "1.0"
---

<div id="cover" class="cover">
    <h1>Estilização CSS para produção de documentos Markdown</h1>
    <span>Prof. João Ferreira</span>
</div>

<div class="page-break"></div>

# 1. Título Principal

<!-- Inserção do estilo -->
<link rel="stylesheet" href="solarized_light.css">

<style>
    /* Configurações adicionais */
    /* O que for inserido aqui irá sobrescrever as configurações do tema */
</style>

Este modelo foi criado utilizando o tema Solarized Light, que é conhecido por sua paleta de cores suave e legível, ideal para leitura prolongada. Ele é especialmente útil para documentos técnicos, como manuais, guias de estudo e relatórios, onde a clareza e a organização são essenciais.

A palheta de cores utilizada foi obtida a partir do site [https://ethanschoonover.com/solarized](https://ethanschoonover.com/solarized).

Para editar o documento foi utilizado o Microsoft Visual Studio Code, um editor de código-fonte leve e poderoso, que oferece uma ampla gama de recursos para facilitar a escrita e a formatação de documentos Markdown. Ele suporta extensões que permitem a visualização em tempo real do documento, além de oferecer ferramentas de formatação e organização que ajudam a manter o conteúdo claro e bem estruturado.

As extensões utilizadas para a edição deste documento incluem:

- Markdown All in One: Fornece uma série de recursos para facilitar a escrita e a formatação de documentos Markdown, como atalhos de teclado, pré-visualização em tempo real e suporte para tabelas e listas.
- Markdown PDF: Permite exportar documentos Markdown para PDF, mantendo a formatação e o estilo definidos no tema Solarized Light, garantindo que o documento final seja visualmente consistente e profissional.

O sumário abaixo é gerado automaticamente a partir dos títulos presentes no documento. Ele é atualizado toda vez que o documento é salvo, garantindo que as seções estejam sempre organizadas e acessíveis.

## 1.1. Sumário

<!-- TOC -->
- [1. Título Principal](#1-título-principal)
  - [1.1. Sumário](#11-sumário)
  - [1.2. Objetivo](#12-objetivo)
  - [1.3. Conteúdo 1](#13-conteúdo-1)
    - [1.3.1. Exemplos para caixas de ênfase](#131-exemplos-para-caixas-de-ênfase)
    - [1.3.2. Exemplos para códigos](#132-exemplos-para-códigos)
      - [1.3.2.1. Código em Java](#1321-código-em-java)
      - [1.3.2.2. Código em Python](#1322-código-em-python)
  - [1.4. Conteúdo 2](#14-conteúdo-2)
    - [1.4.1. Exemplo de tabela](#141-exemplo-de-tabela)
    - [1.4.2. Exemplo de imagem](#142-exemplo-de-imagem)

<!-- TOC -->

## 1.2. Objetivo

O objetivo deste documento é fornecer um exemplo prático de como utilizar o tema Solarized Light para criar documentos Markdown bem estruturados e visualmente agradáveis. Ele serve como um guia para estudantes e profissionais que desejam aprimorar suas habilidades de formatação e organização de conteúdo em Markdown, utilizando um tema que valoriza a legibilidade e a estética. Além disso, o documento demonstra como incorporar diferentes elementos, como caixas de ênfase, códigos e tabelas, para enriquecer o conteúdo e torná-lo mais informativo e fácil de entender. O uso do Microsoft Visual Studio Code e suas extensões é destacado como uma ferramenta eficaz para a criação e edição de documentos Markdown, facilitando o processo de formatação e garantindo que o resultado final seja profissional e consistente com o tema escolhido.

## 1.3. Conteúdo 1

Em um documento Markdown, é possível utilizar uma variedade de elementos para organizar e destacar o conteúdo. A seguir, apresentamos exemplos de como utilizar caixas de ênfase e blocos de código para enriquecer o documento.

### 1.3.1. Exemplos para caixas de ênfase

<div class="note">
**Nota:** Informação importante para o aluno.
</div>

<div class="warning">
**Nota:** Informação importante para o aluno.
</div>

<div class="tip">
**Nota:** Informação importante para o aluno.
</div>

<blockquote cite="http://developer.mozilla.org">
  <p>Esta é uma citação tirada da Mozilla Developer Center.</p>
</blockquote>

### 1.3.2. Exemplos para códigos

A seguir, apresentamos exemplos de blocos de código em Java e Python, demonstrando como incorporar código-fonte em um documento Markdown utilizando o tema Solarized Light. Esses exemplos ilustram a formatação adequada para diferentes linguagens de programação, garantindo que o código seja legível e visualmente consistente com o estilo do documento.

#### 1.3.2.1. Código em Java

Exemplo de código Java que adiciona um cabeçalho YAML Front Matter a arquivos Markdown em um diretório, utilizando o tema Solarized Light para garantir uma apresentação visual agradável e consistente com o estilo do documento. O código percorre os arquivos Markdown, verifica se já possuem um cabeçalho e, caso contrário, insere um novo cabeçalho com informações como título, autor, data e status.

```java
import java.io.*;
import java.nio.file.*;
import java.time.LocalDate;
import java.util.stream.Stream;

public class MarkdownHeaderManager {

    private static final String AUTHOR = "João Ferreira";
    private static final String YEAR = String.valueOf(LocalDate.now().getYear());

    public static void main(String[] args) {
        // Define o diretório atual como alvo
        Path projectPath = Paths.get(".");

        try (Stream<Path> paths = Files.walk(projectPath)) {
            paths.filter(Files::isRegularFile)
                 .filter(p -> p.toString().endsWith(".md"))
                 .forEach(MarkdownHeaderManager::processFile);
        } catch (IOException e) {
            System.err.println("Erro ao listar arquivos: " + e.getMessage());
        }
    }

    private static void processFile(Path path) {
        try {
            String content = Files.readString(path);

            // Verifica se o arquivo já possui Front Matter (começa com ---)
            if (content.startsWith("---")) {
                System.out.println("Pulei: " + path.getFileName() + " (Já possui cabeçalho)");
                return;
            }

            String fileName = path.getFileName().toString().replace(".md", "");
            String header = String.format(
                "---\n" +
                "title: \"%s\"\n" +
                "author: \"%s\"\n" +
                "date: \"%s\"\n" +
                "status: \"draft\"\n" +
                "---\n\n",
                fileName, AUTHOR, YEAR
            );

            // Grava o novo conteúdo (Cabeçalho + Conteúdo Original)
            Files.writeString(path, header + content);
            System.out.println("Sucesso: Cabeçalho adicionado a " + path.getFileName());

        } catch (IOException e) {
            System.err.println("Erro ao processar " + path.getFileName() + ": " + e.getMessage());
        }
    }
}
```

#### 1.3.2.2. Código em Python

Exemplo de código Python que analisa arquivos de mídia em um diretório, utilizando o tema Solarized Light para garantir uma apresentação visual agradável e consistente com o estilo do documento. O código utiliza a biblioteca `ffprobe` para extrair metadados de arquivos de vídeo, como duração, resolução e codec, e gera um relatório em formato Markdown com os resultados obtidos.

```python
import os
import subprocess
import json
from datetime import datetime

class MediaAnalyzer:
    def __init__(self, directory):
        self.directory = directory
        self.report_data = []

    def get_video_info(self, file_path):
        """Extrai metadados do vídeo usando ffprobe."""
        cmd = [
            'ffprobe', '-v', 'quiet', '-print_format', 'json',
            '-show_format', '-show_streams', file_path
        ]
        try:
            result = subprocess.run(cmd, capture_output=True, text=True, check=True)
            return json.loads(result.stdout)
        except Exception as e:
            return None

    def generate_markdown_report(self, output_file="report.md"):
        """Gera um arquivo Markdown com os resultados obtidos."""
        now = datetime.now().strftime("%Y-%m-%d %H:%M")

        with open(output_file, "w", encoding="utf-8") as f:
            # Inserindo o YAML Front Matter que você costuma usar
            f.write("---\n")
            f.write(f"title: \"Relatório de Mídia Automatizado\"\n")
            f.write(f"author: \"João Ferreira\"\n")
            f.write(f"date: \"{datetime.now().year}\"\n")
            f.write(f"description: \"Análise de diretório executada em {now}\"\n")
            f.write("---\n\n")

            f.write(f"# Conteúdo do Diretório: `{self.directory}`\n\n")
            f.write("| Arquivo | Duração (s) | Resolução | Codec |\n")
            f.write("| :--- | :--- | :--- | :--- |\n")

            files = [f for f in os.listdir(self.directory) if f.endswith(('.mp4', '.mkv', '.avi'))]

            if not files:
                f.write("| Ninguém | encontrado | - | - |\n")

            for file in files:
                full_path = os.path.join(self.directory, file)
                info = self.get_video_info(full_path)

                if info:
                    duration = float(info['format'].get('duration', 0))
                    video_stream = next((s for s in info['streams'] if s['codec_type'] == 'video'), {})
                    width = video_stream.get('width', 'N/A')
                    height = video_stream.get('height', 'N/A')
                    codec = video_stream.get('codec_name', 'N/A')

                    f.write(f"| {file} | {duration:.2f} | {width}x{height} | {codec} |\n")

            print(f"✅ Relatório gerado com sucesso: {output_file}")

if __name__ == "__main__":
    # Exemplo de uso: aponta para o diretório atual
    path_to_scan = os.getcwd()
    analyzer = MediaAnalyzer(path_to_scan)
    analyzer.generate_markdown_report()
```

## 1.4. Conteúdo 2

Aqui apresentaremos exemplos de como utilizar tabelas e imagens para enriquecer o conteúdo de um documento Markdown, utilizando o tema Solarized Light para garantir uma apresentação visual agradável e consistente com o estilo do documento. As tabelas permitem organizar informações de forma clara e estruturada, enquanto as imagens podem ser usadas para ilustrar conceitos, fornecer exemplos visuais ou destacar pontos importantes, tornando o documento mais informativo e atraente para os leitores.

### 1.4.1. Exemplo de tabela

Exemplo de tabela simples com duas colunas, utilizando o tema Solarized Light para garantir uma apresentação visual agradável e consistente com o estilo do documento. Esta tabela pode ser usada para organizar informações de forma clara e estruturada, facilitando a leitura e a compreensão dos dados apresentados.

| coluna1 | coluna2 |
| ------- | ------- |
| celula  | celula  |
| celula  | celula  |
| celula  | celula  |

Segundo exemplo de tabela com três colunas, utilizando o tema Solarized Light para garantir uma apresentação visual agradável e consistente com o estilo do documento. Esta tabela pode ser usada para organizar informações de forma clara e estruturada, facilitando a leitura e a compreensão dos dados apresentados.

| coluna1 | coluna2 | coluna3 |
| ------- | ------- | ------- |
| celula  | celula  | celula  |
| celula  | celula  | celula  |
| celula  | celula  | celula  |
| celula  | celula  | celula  |
| celula  | celula  | celula  |

### 1.4.2. Exemplo de imagem

Exemplo de como incorporar uma imagem em um documento Markdown, utilizando o tema Solarized Light para garantir uma apresentação visual agradável e consistente com o estilo do documento. A imagem é acompanhada por uma legenda que descreve seu conteúdo, proporcionando contexto adicional para os leitores e enriquecendo a compreensão do material apresentado.

![Texto alternativo](https://labetno.ufpa.br/images/galeria_em_artigos/image03_grd.png)
*Legenda da imagem*

<!-- <div class="page-break"></div> -->

<div class="professor-footer">
Aqui terminamos.<br />
Prof. João Ferreira<br />
<a href="https://github.com/joaoferreirape" target="_blank">https://github.com/joaoferreirape</a>
</div>
