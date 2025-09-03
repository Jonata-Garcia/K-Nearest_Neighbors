# 🤖 K-Nearest Neighbors (KNN) com Python e Scikit-learn

Este projeto apresenta diferentes aplicações do algoritmo **KNN** em Python, utilizando a biblioteca **Scikit-learn**. O notebook demonstra como aplicar o modelo em três contextos distintos: exemplos didáticos com variáveis categóricas, classificação de câncer de mama e regressão de preços de imóveis.

---

## 📌 Conteúdo

### 1. Exemplo Didático com Clima e Temperatura
- Criação de um dataset fictício com clima, temperatura e a variável alvo "brincar".  
- Codificação de variáveis categóricas com `LabelEncoder`.  
- Treinamento de um **KNN Classifier** para prever se a criança brinca ou não, com base nas condições.  

### 2. Classificação de Câncer de Mama
- Uso do dataset `load_breast_cancer` do Scikit-learn.  
- Seleção de atributos (`mean area` e `mean compactness`).  
- Divisão em treino e teste com `train_test_split`.  
- Treinamento de um **KNN Classifier**.  
- Visualização dos resultados com gráficos (`seaborn` e `matplotlib`).  
- Avaliação de desempenho com **matriz de confusão**.  

### 3. Regressão de Preços de Imóveis (USA Housing)
- Leitura da base `USA_Housing.csv`.  
- Pré-processamento dos dados (remoção da coluna `Address`).  
- Treinamento de um **KNN Regressor**.  
- Avaliação do modelo com:  
  - `score()` (precisão)  
  - **MAE** (Erro Absoluto Médio)  
  - **RMSE** (Raiz do Erro Quadrático Médio).  

---

## 🚀 Tecnologias utilizadas
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  

---

## 🎯 Objetivo
Demonstrar, de forma prática e didática, o uso do algoritmo **KNN** em diferentes problemas de **classificação** e **regressão**, explorando desde exemplos simples até aplicações em datasets reais.

---
✍️ Autor: *Seu Nome Aqui*
