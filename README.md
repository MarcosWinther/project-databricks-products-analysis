# 📊 Project Databricks Products Analysis

[![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)](https://www.databricks.com/)
[![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![PySpark](https://img.shields.io/badge/PySpark-3776AB?style=flat-square&logo=python&logoColor=white)](https://spark.apache.org/docs/latest/api/python/index.html)
[![Delta Lake](https://img.shields.io/badge/Delta_Lake-00B5E2?style=flat-square)](https://delta.io/)
[![Unity Catalog](https://img.shields.io/badge/Unity_Catalog-42556B?style=flat-square)](https://www.databricks.com/product/unity-catalog)
[![Licença: MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-green?style=flat-square)](LICENSE)

Bem-vindo ao repositório **Project Databricks Products Analysis**, um projeto de pipeline de dados com arquitetura **medallion (Bronze ➡️ Silver ➡️ Gold)** utilizando a plataforma **Databricks** com **PySpark** e **Unity Catalog**! 🚀

<br>


## 🎯 Objetivo

O objetivo deste projeto é demonstrar, de forma prática, como realizar:

- 🥉 **Ingestão de dados** de um `.csv` a partir de um **Unity Catalog Volume**
- 🥈 **Limpeza e padronização** dos dados com PySpark (snake_case, trim, filtros de qualidade, deduplicação)
- 🥇 **Agregações analíticas** prontas para consumo por BI na camada Gold
- 🛡️ **Execução idempotente**: tabelas criadas com `IF NOT EXISTS` e carga via `MERGE` por chave — re-execuções não duplicam dados

<br>


## 🧰 Ferramentas e Tecnologias

Este projeto utiliza as seguintes tecnologias e ferramentas:

| Ferramenta | Finalidade |
|-----------|------------|
| 💠 Databricks + Unity Catalog | Ambiente em nuvem com governança de dados (catálogos, schemas, volumes e tabelas Delta) |
| 🐍 Python 3 | Linguagem principal |
| 🔥 PySpark | Biblioteca para processamento distribuído |
| 📑 Apache Spark DataFrames | Estrutura de dados para análise eficiente |
| 🗄️ Delta Lake + SQL (`MERGE`, `IF NOT EXISTS`) | Persistência idempotente das tabelas |
| 📊 Matplotlib | Visualizações dos dados agregados |

<br>


## 🏗️ Arquitetura Medallion

O pipeline roda no catálogo `product_analytics` do Unity Catalog, com o dataset original armazenado no volume:

`/Volumes/product_analytics/monitoring/product_data_volume/products.csv`

| Camada | Tabela | Conteúdo |
|--------|--------|----------|
| 🥉 Bronze | `product_analytics.bronze.products` | Dados como chegam, com esquema explícito e metadados de auditoria (`_ingestion_date`, `_source_file`) |
| 🥈 Silver | `product_analytics.silver.products` | Padronização (snake_case, trim), regras de qualidade, deduplicação por `product_id` e coluna derivada `faixa_preco` |
| 🥇 Gold | `product_analytics.gold.products_by_category` e `product_analytics.gold.products_by_price_range` | Agregações prontas para BI |

<br>


## 📁 Estrutura do Projeto

O projeto é composto por **três notebooks**, executados em ordem:

### 🥉 1. `01_bronze_ingestion`
📥 **Ingestão de Dados de Produtos**

- Leitura do `products.csv` a partir do UC Volume com esquema explícito
- Metadados de auditoria: data de ingestão e arquivo de origem
- Criação de schema/tabela com `IF NOT EXISTS` e `MERGE` por `ProductID` (sem duplicação)

> ✅ Dados preservados exatamente como chegam, com contrato de tipos estável.

<br>


### 🥈 2. `02_silver_cleaning`
🧼 **Limpeza e Padronização de Dados**

- Padronização de nomes para snake_case, trim de strings e tipos explícitos
- Regras de qualidade: id válido, nome e categoria preenchidos, preço não-negativo
- Deduplicação pela chave de negócio `product_id`
- Coluna derivada `faixa_preco` (até 50, 50 a 500, 500 a 1500, acima de 1500 USD)

> 🛠️ Este notebook prepara os dados para serem utilizados em análises posteriores, BI ou Machine Learning.

<br>


### 🥇 3. `03_gold_analytics`
📊 **Analytics e Agregações**

- KPIs gerais do catálogo (total de produtos, categorias, preço médio/mínimo/máximo)
- Agregação por categoria (`gold.products_by_category`)
- Agregação por faixa de preço (`gold.products_by_price_range`)
- Visualizações: top categorias e preço médio por categoria

> 📈 Tabelas de consumo prontas para dashboards e relatórios.

<br>


## 📦 Dataset

O dataset `products.csv` é a base **AdventureWorks** disponibilizada pela Microsoft Learn:

📄 **Fonte original:** https://raw.githubusercontent.com/MicrosoftLearning/mslearn-databricks/main/data/products.csv

- **295 produtos** | **37 categorias** | colunas: `ProductID`, `ProductName`, `Category`, `ListPrice`
- A pasta `data/raw/` guarda apenas uma **cópia de referência para organização no GitHub** — no Databricks, o pipeline lê o arquivo do **Unity Catalog Volume** indicado na seção 🏗️ Arquitetura

<br>


## 🧠 O que você aprende aqui?

- Arquitetura **medallion** (Bronze ➡️ Silver ➡️ Gold) na prática
- **Unity Catalog**: catálogos, schemas, volumes e tabelas Delta gerenciadas
- Manipulação e tratamento de dados com **PySpark**
- Escrita idempotente com SQL (`MERGE`, `IF NOT EXISTS`)
- Boas práticas em projetos de dados

<br>


## 🚀 Como usar

1. No Databricks, confirme o catálogo `product_analytics` e o volume `monitoring.product_data_volume`
2. Faça o upload do `products.csv` para o volume (ou baixe da fonte original na seção 📦 Dataset)
3. Clone este repositório ou importe os notebooks para o workspace
4. Execute os notebooks em ordem: `01_bronze_ingestion` ➡️ `02_silver_cleaning` ➡️ `03_gold_analytics`

> ✅ Os notebooks são **idempotentes**: podem ser re-executados para testes sem duplicar dados.

<br>


## 📊 Resultados

Resultados obtidos com a execução completa do pipeline (camada Gold):

### 📈 KPIs gerais do catálogo

| Indicador | Valor |
|-----------|-------|
| Total de produtos | **295** |
| Categorias distintas | **37** |
| Preço médio (USD) | **744.60** |
| Preço mínimo (USD) | **2.29** |
| Preço máximo (USD) | **3,578.27** |

### 🏆 Top 10 categorias com mais produtos

| Categoria | Produtos | Preço Médio (USD) | Mín (USD) | Máx (USD) |
|-----------|----------|-------------------|-----------|-----------|
| Road Bikes | 43 | 1,597.45 | 539.99 | 3,578.27 |
| Road Frames | 33 | 780.04 | 337.22 | 1,431.50 |
| Mountain Bikes | 32 | 1,683.36 | 539.99 | 3,399.99 |
| Mountain Frames | 28 | 678.25 | 249.79 | 1,364.50 |
| Touring Bikes | 22 | 1,425.25 | 742.35 | 2,384.07 |
| Touring Frames | 18 | 631.42 | 333.42 | 1,003.91 |
| Wheels | 14 | 220.93 | 60.75 | 357.06 |
| Tires and Tubes | 11 | 19.48 | 2.29 | 35.00 |
| Saddles | 9 | 39.63 | 27.12 | 52.64 |
| Handlebars | 8 | 73.89 | 44.54 | 120.27 |

### 💰 Distribuição por faixa de preço

| Faixa de Preço | Produtos | Preço Médio (USD) |
|----------------|----------|-------------------|
| Até 50 | 53 | 27.17 |
| 50 a 500 | 106 | 198.17 |
| 500 a 1500 | 97 | 958.25 |
| Acima de 1500 | 39 | 2,673.32 |

### 🔎 Principais insights

- A categoria com mais produtos é **Road Bikes (43)**, seguida de Road Frames (33) e Mountain Bikes (32)
- Maiores preços médios: **Mountain Bikes (1,683.36)**, Road Bikes (1,597.45) e Touring Bikes (1,425.25) — a base é dominada por bicicletas e quadros
- Acessórios (caps, cleaners, bottles and cages, tires and tubes) concentram os menores preços
- A maioria dos produtos (106) está na faixa de 50 a 500 USD, mas os 39 itens acima de 1.500 USD puxam a média para cima

### ✅ Validação de qualidade

- **Bronze e Silver com 295 registros e 295 `product_id` distintos** — nenhuma duplicata
- Somatório das agregações Gold (37 categorias + 4 faixas de preço) fecha exatamente em **295**
- **Zero valores nulos** nas colunas de negócio em todas as camadas

<br>

<br>


## 👨‍💻 Autor

<p>
    <img 
      align=left 
      margin=10 
      width=80 
      src="https://avatars.githubusercontent.com/u/44624583?v=4"
    />
    <p>&nbsp&nbsp&nbspMarcos Winther<br>
    &nbsp&nbsp&nbsp
    <a href="https://github.com/MarcosWinther">
    GitHub</a>&nbsp;|&nbsp;
    <a href="https://www.linkedin.com/in/marcoswinthersilva/">LinkedIn</a>
    </p>
</p>
<br/><br/>

---

⌨️ com 💜 por [Marcos Winther](https://github.com/MarcosWinther)

<br>

## ⭐ Se você gostou, deixe uma estrela neste repositório!

Ajuda muito! 🌟

<br>

> “**Dados são o novo petróleo, mas precisam ser refinados para gerar valor.**” 🛢️➡️💡