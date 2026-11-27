# Estudos de Big Data com Python

Projetos práticos do curso **Implementação em Big Data (Senai)** e de estudos de Python para dados: leitura e tratamento de bases, agregações, processamento distribuído e integração com nuvem.

| Projeto | O que faz | Ferramentas |
|---|---|---|
| [01 · Análise de vendas](01-analise-de-vendas) | Lê uma base de notas fiscais em Excel, filtra por ano, calcula receita, encontra o produto de maior receita, as 5 maiores vendas e a média mensal | Pandas |
| [02 · Transações financeiras](02-transacoes-financeiras) | Agrega transações por mês, lista as maiores e gera um gráfico do total mensal | Pandas, Matplotlib |
| [03 · Supermercado com PySpark](03-supermercado-pyspark) | Cria um banco SQLite, lê a tabela com Spark via JDBC, aplica filtros e agregações por tipo de produto e visualiza o resultado | PySpark, SQLite, Matplotlib |
| [04 · Acidentes nas rodovias com Polars](04-acidentes-rodovias-polars) ([versão evoluída](https://github.com/maribarbalho/acidentes-rodovias-federais): Polars + PySpark/Databricks, 2017–2025, mapa interativo) | Lê e unifica três planilhas anuais (cerca de 1,5 milhão de registros) e analisa acidentes por ano, município, causa, dia da semana e tipo de veículo | Polars, Pandas, Matplotlib |
| [05 · BigQuery com Pandas](05-bigquery-com-pandas) | Lê uma tabela do Google BigQuery, cria indicadores (situação, presença) e grava o resultado de volta no BigQuery | BigQuery, pandas-gbq |

## Observações

- Os notebooks foram executados no Google Colab. As bases são de exercícios dos cursos e não estão incluídas no repositório.
- No projeto 05, as credenciais de acesso ao Google Cloud foram removidas. Para rodar, use a sua própria conta de serviço.
