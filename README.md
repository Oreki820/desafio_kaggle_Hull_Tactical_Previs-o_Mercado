
# 🟦 **Hull Tactical Market Prediction (Kaggle Competition)**

# 📈 Hull Tactical Market Prediction — Quantitative Finance Project  
### 🧠 Modelagem Avançada em Séries Temporais • LightGBM • Ensemble • Z-Score • Tanh Strategy  
**Autor Do Notebook:** Lucas Gabriel Ferreira Gomes
**Notebook Oficial no Kaggle:**  
🔗 https://www.kaggle.com/code/lucasgabrieloreki/notebookdesafiohull  

---

## 📌 Sobre o Desafio

Este projeto foi desenvolvido para a competição **Hull Tactical Market Prediction** no Kaggle.  
O objetivo é estimar a **alocação ótima** de exposição ao mercado (entre **0.0 e 2.0**) utilizando um conjunto de dados contendo:

- Indicadores macroeconômicos  
- Sinais quantitativos  
- Retornos forward  
- Taxa livre de risco  
- Retornos excedentes de mercado  

O modelo final deve gerar um arquivo **submission.parquet**, contendo:

| row_id | allocation |
|--------|------------|
|   0    | 1.0008     |
|   1    | 1.0011     |

---

## 🧠 Abordagem da Solução

Este projeto implementa um pipeline completo e profissional inspirado em técnicas reais de **quant trading**:

### ✔ 1. **Pré-processamento sem vazamento temporal**
- Forward-fill financeiro  
- Rolling median  
- Expanding robust scaling (median + MAD)  
- Purged Walk-Forward CV  

### ✔ 2. **Seleção de Features Financeiras**
- Information Coefficient (Spearman IC)  
- Seleção das **Top-K features mais relevantes**  
- Eliminação de colunas constantes ou com 100% NaN  

### ✔ 3. **Modelos Treinados**
#### 🔹 Ridge Regression Baseline  
Com calibração da função sigmoide.

#### 🔹 LightGBM Regressor (modelo principal)
- Early stopping  
- Hiperparâmetros otimizados com **Optuna**  
- Treinamento sem vazamento usando **Purged Walk-Forward**

#### 🔹 Ensemble (LightGBM + Ridge)
Combinação ponderada:

```

score = w * score_lgbm + (1 - w) * score_ridge

````

Melhor peso encontrado: **w = 0.25**

---

## 📊 Estratégia Final de Alocação — Ensemble + Z-Score + Tanh

Este é o coração da solução.

### ✔ Rolling Z-Score (252 dias)
Normaliza o sinal suavemente e reduz ruído de séries temporais.

### ✔ Função de alocação baseada em tanh
```python
allocation = 1.0 + scale * tanh(k * z_signal)
````

Vantagens:

* Suavidade
* Estabilidade
* Menos overfitting
* Melhor controle de risco

### 🔍 Melhor Combinação Encontrada

* **k = 1.0**
* **scale = 1.0**
* **Sharpe proxy: 0.6391** (melhor resultado OOF)

---

## 📈 Métricas Principais (OOF – Out-of-Fold)

| Métrica                    | Valor       |
| -------------------------- | ----------- |
| Sharpe Proxy da Competição | **0.6391**  |
| Sharpe Simples             | **0.6391**  |
| Retorno Anualizado         | **9.97%**   |
| Volatilidade               | **15.61%**  |
| Hit Rate                   | **53.53%**  |
| Máximo Drawdown            | **−47.95%** |

---

## 🚀 Reprodução do Resultado

### 1. Baixe os dados do Kaggle:

```
/kaggle/input/hull-tactical-market-prediction
```

### 2. Instale dependências:

```bash
pip install lightgbm optuna pandas numpy scipy scikit-learn
```

### 3. Execute o notebook:

O código completo está aqui:
🔗 **Notebook Oficial:**
[https://www.kaggle.com/code/lucasgabrieloreki/notebookdesafiohull](https://www.kaggle.com/code/lucasgabrieloreki/notebookdesafiohull)

---

## 📝 Submissão no Kaggle

O arquivo final gerado automaticamente:

```
submission.parquet
```

Formato:

| row_id | allocation |
| ------ | ---------- |
| 0      | 1.0007     |
| 1      | 1.0008     |

---

## 🧾 Licença

Este projeto é open-source para fins educacionais e de portfólio.

---

## ⭐ Gostou do Projeto?

Se usar como referência, deixe uma estrela ⭐ no GitHub
e me adicione no Kaggle como colega de competição 😊

---
