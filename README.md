# 🏗️ Pipeline de Dados de Clientes: Arquitetura Medalhão

Este repositório contém o código-fonte de um projeto de Engenharia de Dados focado na construção de um pipeline ETL completo utilizando a **Arquitetura Medalhão** (Bronze, Silver e Gold). 

O pipeline realiza a ingestão de dados brutos armazenados no **Amazon S3**, processa e padroniza essas informações em um ambiente de Lakehouse (Microsoft Fabric / Synapse PySpark) e, por fim, modela os dados para consumo analítico e de Business Intelligence (BI).

## 🎯 Objetivo do Projeto
Desenvolver um fluxo de processamento de dados escalável e resiliente para gerenciar informações de clientes e contas. O projeto demonstra habilidades na construção de Data Lakes modernos, manipulação de grandes volumes de dados com processamento distribuído e aplicação de boas práticas de governança de dados.

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Python
* **Processamento:** Apache Spark (PySpark)
* **Ambiente de Dados:** Microsoft Fabric (Synapse PySpark) / OneLake
* **Armazenamento de Origem:** Amazon S3
* **Formato de Dados:** Parquet e Delta Lake

## 🏛️ Arquitetura Medalhão

O projeto foi dividido em três camadas lógicas principais, refletidas nos notebooks deste repositório:

### 🥉 Camada Bronze (Raw Data)
Os dados são extraídos em seu formato bruto diretamente do Amazon S3 (arquivos `.parquet`). Nesta fase, o objetivo é garantir a ingestão fiel da origem sem aplicar regras de negócio, mantendo o histórico inalterado.

### 🥈 Camada Silver (Cleansed & Conformed Data)
* **Notebook correspondente:** `notebook_clientesparquet.ipynb` e `criar_tabela_clientes.ipynb`
* **Processo:** Os dados da camada Bronze são lidos, e aplicam-se transformações de padronização (como renomear colunas, ajustar tipos de dados e tratamento de nulos). Os dados refinados são salvos como tabelas **Delta** (`dbo.clientesparquet`, `dbo.contas`) para garantir transações ACID e performance otimizada.

### 🥇 Camada Gold (Curated & Business-ready Data)
* **Notebook correspondente:** `transformações_clientes_gold.ipynb`
* **Processo:** Os dados da camada Silver sofrem transformações avançadas, cruzamentos (joins) e agregações focadas nas regras de negócio da empresa. O resultado é uma tabela de clientes enriquecida, pronta para ser consumida por dashboards no Power BI, relatórios gerenciais ou modelos de Machine Learning.

## 📁 Estrutura do Repositório

| Arquivo | Descrição |
|---------|-----------|
| [`notebook_clientesparquet.ipynb`](./notebook_clientesparquet.ipynb) | Script de ingestão dos dados do Amazon S3, padronização de schema e gravação na camada Silver em formato Delta. |
| [`criar_tabela_clientes.ipynb`](./criar_tabela_clientes.ipynb) | Leitura das tabelas intermediárias (Silver) e preparação do cruzamento entre Clientes e Contas. |
| [`transformações_clientes_gold.ipynb`](./transformações_clientes_gold.ipynb) | Aplicação das regras de negócio finais e persistência dos dados refinados na camada Gold do OneLake. |

## 🚀 Como Executar
1. Clone este repositório:
   ```bash
   git clone [https://github.com/SEU_USUARIO/pipeline-clientes-medalhao.git](https://github.com/SEU_USUARIO/pipeline-clientes-medalhao.git)
