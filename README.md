# Projeto Final — Big Data & Machine Learning com Apache Spark

## Sobre o projeto

Este projeto foi desenvolvido como trabalho final da disciplina de Big Data, com o objetivo de aplicar conceitos de processamento distribuído, análise exploratória de dados e Machine Learning utilizando tecnologias do ecossistema Apache.

O dataset escolhido foi o **Avazu CTR Prediction**, disponível no Kaggle, contendo dezenas de milhões de registros relacionados a anúncios digitais e interações de usuários.

O principal objetivo do projeto foi prever se um anúncio receberia clique (`click = 1`) ou não (`click = 0`), caracterizando um problema de classificação binária.

---

# Dataset utilizado

Dataset:

- Avazu CTR Prediction
- Fonte: Kaggle
- Link: https://www.kaggle.com/competitions/avazu-ctr-prediction

Características do dataset:

- Mais de 40 milhões de registros
- Dados altamente categóricos
- Forte desbalanceamento entre classes
- Cenário real de Big Data

---

# Tecnologias utilizadas

## Infraestrutura Big Data

- Docker
- Docker Compose
- Hadoop HDFS
- Hadoop YARN
- Apache Spark
- PySpark
- Jupyter Notebook

## Machine Learning

- Spark MLlib
- Logistic Regression
- Decision Tree Classifier
- Multilayer Perceptron (MLP)

---

# Estrutura do projeto

```bash
avazu-bigdata-project/
│
├── docker-compose.yml
├── data/
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_pre_processing_full.ipynb
│   └── 03_model_ml_full.ipynb
│
└── README.md
```

---

# Parte 1 — Ambiente Big Data

Foi criado um ambiente distribuído utilizando Docker Compose para simular um cluster Hadoop local.

O ambiente contém:

- NameNode
- DataNode
- ResourceManager
- NodeManager
- HistoryServer
- Jupyter PySpark Notebook

O dataset foi armazenado no HDFS para processamento distribuído utilizando Apache Spark.

---

# Parte 2 — Análise Exploratória e Pré-processamento

Nesta etapa foram realizadas:

- Leitura distribuída do dataset via HDFS
- Conversão dos dados para formato Parquet
- Análise exploratória de dados (EDA)
- Análise de desbalanceamento de classes
- Engenharia de atributos
- Criação do pipeline de pré-processamento com Spark ML

Principais técnicas utilizadas:

- StringIndexer
- OneHotEncoder
- VectorAssembler

Também foram gerados gráficos para auxiliar na interpretação dos dados e na apresentação final do projeto.

---

# Parte 3 — Modelagem Preditiva

Foram treinados três modelos de classificação binária:

- Logistic Regression
- Decision Tree
- Multilayer Perceptron (MLP)

As métricas utilizadas para avaliação foram:

- Accuracy
- Precision
- Recall
- F1-score
- AUC

---

# Resultados obtidos

| Modelo | AUC | Accuracy | F1-score |
|---|---|---|---|
| Logistic Regression | 0.7009 | 0.8318 | 0.7658 |
| Decision Tree | 0.4419 | 0.8322 | 0.7661 |
| Neural Network (MLP) | 0.6441 | 0.8298 | 0.7527 |

O modelo Logistic Regression apresentou o melhor desempenho geral, principalmente em AUC e F1-score.

---

# Principais desafios encontrados

Durante o desenvolvimento do projeto foram encontrados desafios comuns em ambientes Big Data, como:

- Alto custo computacional
- Consumo elevado de memória
- Processamento de dados esparsos
- Limitações de ambiente local com Docker

Para contornar essas limitações, algumas etapas de treinamento foram realizadas utilizando amostras representativas do dataset.

---

# Conclusão

O projeto permitiu aplicar na prática conceitos importantes de Big Data e Machine Learning utilizando Apache Spark e Hadoop.

Além da construção do ambiente distribuído, foi possível desenvolver um pipeline completo de processamento e modelagem preditiva em larga escala.

O trabalho também demonstrou desafios reais encontrados em ambientes distribuídos, tornando a experiência muito próxima de cenários utilizados na indústria.

---
