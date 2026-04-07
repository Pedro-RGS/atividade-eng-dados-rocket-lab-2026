# Rocket Lab 2026 - Atividade Engenharia de Dados 🚀

Este repositório contém a solução completa para o pipeline de dados da plataforma Olist, utilizando a arquitetura Medallion (Bronze, Silver e Gold) no ecossistema Databricks.

## Estrutura do Repositório 📂
- `/data`: Contém os arquivos brutos em formato .csv que servem como fonte para o processo de ingestão (Olist Dataset).

- `/notebooks`: Scripts de processamento divididos por camadas:

    - `Atividade_land_to_bronze`: Criação dos schemas, volumes e ingestão dos dados brutos para tabelas Delta.

    - `Atividade_bronze_to_silver`: Limpeza, tipagem e otimização física (Delta Optimize com ZORDER).

    - `Atividade_silver_to_gold`: Agregações de negócio e criação de KPIs analíticos.

- `/jobs-prints`: Evidências da orquestração e dependências configuradas no Databricks Workflows.
- `/pipelines`: Arquivos de configuração técnica do projeto

## Orquestração ⚙️
- A ordem de execução foi definida via dependências de tarefas (Bronze → Silver → Gold).

- Foi configurado um trigger para execução diária às 13:00.
