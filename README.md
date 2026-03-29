# Pipeline ETL em Batch - NYC Yellow Taxi


#### 🚕 Projeto de Engenharia de Dados com pipeline ETL em lote para dados de corridas de táxi de NYC, persistência em Parquet e dashboard interativo com Streamlit.

---

## Links Importantes

| LinkedIn | [Larissa Cardozo ](https://www.linkedin.com/in/larissa-souza-c/) |

---

## Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [Arquitetura do Pipeline](#arquitetura-do-pipeline)
- [Dashboard](#dashboard)
- [Stack Tecnológica](#stack-tecnológica)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Pré-requisitos](#pré-requisitos)
- [Como Executar](#como-executar)
  
---

## Sobre o Projeto

Este repositório mostra um fluxo ETL completo em batch usando dados reais de Yellow Taxi de NYC.

O pipeline cobre as etapas de:

1. Extração dos dados CSV
2. Validação e tratamento de qualidade de dados
3. Transformação e criação de métricas
4. Agregações para análise
5. Persistência em formato Parquet
6. Visualização no Streamlit


---

## Arquitetura do Pipeline

![Arquitetura ETL em Batch](Assets/Arquitetura.png)

---

## Dashboard

### Visão Geral

![Dashboard - Visão Geral](Assets/v1.png)

### Análise por Fornecedor

![Dashboard - Fornecedor](Assets/v2.png)

### Análise por Pagamento

![Dashboard - Pagamento](Assets/v3.png)

### Análise por Dia da Semana

![Dashboard - Dia da Semana](Assets/v4.png)

---

## Stack Tecnológica

| Camada | Tecnologia | Versão | Por que usamos |
|--------|------------|--------|----------------|
| Core | Python | 3.14+ | Linguagem principal para construir o ETL e o dashboard. |
| Core | Streamlit | 1.44+ | Cria o dashboard interativo rapidamente, sem precisar de front-end. |
| Biblioteca Python | pandas | 2.2+ | Faz limpeza, transformação, agregações e análise tabular dos dados. |
| Biblioteca Python | pyarrow | 19.0+ | Leitura e escrita de Parquet com boa performance em formato colunar. |
| Biblioteca Python | ipykernel | 7.2+ | Conecta o ambiente Python ao Jupyter Notebook. |
| Ferramenta | Jupyter Notebook | - | Desenvolvimento e validação passo a passo do pipeline ETL. |

---

## Estrutura do Projeto

```text
├── data/
│   ├── yellow_tripdata_2016-03.csv
│   └── output/
│       └── yellow_taxi_2016-03.parquet
├── notebooks/
│   └── main.ipynb
├── dashboard.py



```

---

## Pré-requisitos

- Python 3.14 ou superior

---

## Como Executar

### Opção A: executar pipeline no notebook

```bash
uv run jupyter notebook
```

Depois abra `notebooks/main.ipynb` e execute as células para gerar o parquet em `data/output/yellow_taxi_2016-03.parquet`.

### Opção B: executar dashboard Streamlit

```bash
uv run streamlit run dashboard.py
```

O dashboard será aberto no navegador local.

---


<div align="center">



</div>
