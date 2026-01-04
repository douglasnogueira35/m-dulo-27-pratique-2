# 📘 Projeto: Reconhecimento de Atividades Humanas (UCI HAR)

Este projeto utiliza o dataset **Human Activity Recognition Using Smartphones** da UCI Machine Learning Repository para explorar técnicas de **redução de dimensionalidade (PCA)** e **classificação com Árvores de Decisão**.

---

## 🚀 Objetivos
- Carregar e preparar os dados do UCI HAR (561 variáveis originais).
- Aplicar **Árvore de Decisão** com todas as variáveis.
- Aplicar **PCA (Principal Component Analysis)** com e sem padronização.
- Comparar desempenho em termos de **acurácia** e **tempo de processamento**.
- Avaliar quantos componentes são necessários para explicar 90% da variância.

---

## 📂 Estrutura dos Experimentos

### 1. Árvore de decisão com todas as variáveis
- Modelo: `DecisionTreeClassifier(ccp_alpha=0.001)`
- Avaliação: acurácia em treino e teste + tempo de processamento.

### 2. PCA sem padronização
- PCA aplicado diretamente sobre os dados originais.
- Variância explicada dominada por variáveis de maior escala.
- 34 componentes necessários para explicar 90% da variância.

### 3. PCA com padronização
- Padronização com `StandardScaler` antes do PCA.
- Variância distribuída de forma mais equilibrada.
- 63 componentes necessários para explicar 90% da variância.

### 4. Árvores de decisão com PCA
- Testes com diferentes números de componentes: [1, 2, 5, 10, 50].
- Comparação entre versões com e sem padronização.

---

## 📊 Resultados Obtidos

### Teste com 10 componentes PCA
| Configuração         | Acurácia Treino | Acurácia Teste | Tempo (s) |
|----------------------|-----------------|----------------|-----------|
| Sem padronização     | 0.893           | 0.824          | 0.66      |
| Com padronização     | 0.859           | 0.767          | 0.66      |

### Componentes necessários para 90% da variância
- **Sem padronização:** 34 componentes  
- **Com padronização:** 63 componentes  

---

## ✅ Conclusões
- **Padronização é essencial** para PCA, pois evita que variáveis com maior escala dominem a análise.  
- **Sem padronização** pode gerar acurácia maior com poucos componentes, mas é enviesado.  
- **Com padronização** garante análise mais justa e robusta, embora exija mais componentes para atingir o mesmo nível de variância explicada.  
- O melhor equilíbrio entre desempenho e custo computacional ocorre entre **10 e 50 componentes**.  

---

## ⚙️ Tecnologias
- Python 3  
- Pandas  
- Scikit-learn  
- Matplotlib / Seaborn  

---

## 📌 Fonte dos dados
Dataset disponível em:  
[Human Activity Recognition Using Smartphones - UCI Repository](https://archive.ics.uci.edu/ml/datasets/Human+Activity+Recognition+Using+Smartphones)
