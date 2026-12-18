# 🔍 Mineração de Conhecimento com Azure AI Search

Projeto prático desenvolvido como parte do desafio da **DIO (Digital Innovation One)** para aplicar técnicas de **ingestão de dados, indexação inteligente e pesquisa em documentos** utilizando o **Azure AI Search**.

---

## 🎯 Objetivos do Desafio
* Aplicar na prática os conceitos de **AI Search** em um ambiente de nuvem.
* Compreender o fluxo de **ingestão de conteúdo**, **criação de índices** e **exploração de dados** com o *Search Explorer*.
* Documentar o processo técnico de forma clara e estruturada no GitHub.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas
* **Microsoft Azure** (Azure AI Search / Azure AI Services)
* **Search Explorer** (interface de consultas no portal do Azure)
* **Git & GitHub** (versionamento e documentação em Markdown)

---

## 🧭 Etapas Realizadas no Laboratório

### 1. Ingestão de Conteúdo para IA
* Configuração da fonte de dados (ex.: contêiner no Azure Blob Storage ou documentos de exemplo do laboratório).
* Importação dos dados via assistente *Import data* no portal do Azure.
* Habilitação de recursos de enriquecimento cognitivo (*skillset*) para extrair informações relevantes (como palavras-chave, entidades ou texto de imagens/PDFs).

![Ingestão de dados no Azure AI Search](./images/01-ingestao-dados.jpeg)

### 2. Criação de Índices Inteligentes
* Definição do esquema do índice (*Index*), escolhendo os campos que seriam:
  * `Retrievable` (retornáveis nos resultados)
  * `Filterable` (filtráveis)
  * `Sortable` (ordenáveis)
  * `Facetable` (agrupáveis por facetas)
  * `Searchable` (pesquisáveis por texto completo)
* Configuração do indexador (*Indexer*) e execução da primeira varredura para popular o índice.

![Configuração e criação do índice](./images/02-criacao-indice.jpeg)

### 3. Exploração Prática com o Search Explorer
* Execução de consultas simples e avançadas utilizando a sintaxe do Azure AI Search.
* Testes com operadores de busca, filtros e seleção de campos retornados (`$select`, `$filter`, `$count`).

Exemplos de consultas testadas:
```text
# Busca simples por palavra-chave
search="inteligência artificial"

# Retornando apenas campos específicos
search=*&$select=title,content&$top=5

# Contando o total de documentos indexados
search=*&$count=true
