<h1 align="center">🚶‍♂️ Análise e Previsão de Turnover de Funcionários</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/XGBoost-006699?style=for-the-badge&logo=xgboost&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
</p>

---

## 🎯 Objetivo

Desenvolver um modelo de **aprendizado de máquina** para prever a rotatividade de funcionários (*turnover*), com o intuito de:
- Identificar os perfis de colaboradores com maior probabilidade de saída.
- Gerar insights para apoiar decisões estratégicas de **retenção de talentos**.
- Classificar funcionários em categorias de risco para a implementação de **ações preventivas**.

---

## 🛠️ Ferramentas e Tecnologias

- 📌 **Google Colab**
- 📦 **Python**
- 📚 Bibliotecas:
  - `Pandas`
  - `Scikit-learn`
  - `XGBoost`
  - `TensorFlow`

---

## ⚙️ Processamento de Dados

- **Limpeza e Normalização:** Exclusão de colunas com valores constantes (`EmployeeCount`, `StandardHours`), tratamento de valores nulos com a mediana (`NumCompaniesWorked`, `TotalWorkingYears`) e ajuste de *outliers* com a técnica de Winsorizing.
- **Engenharia de Variáveis:**
  - Criação de novas *features* para capturar relações complexas, como `AvgYearsPerCompany` (tempo médio por empresa) e `PromoRatio` (frequência de promoções).
  - Categorização (binning) de variáveis contínuas como `Age`, `MonthlyIncome` e `TrainingTimesLastYear` em faixas para análise de padrões.
- **Preparação para Modelagem:**
  - Transformação de variáveis categóricas em numéricas com `LabelEncoder`.
  - Divisão dos dados em treino (80%) e teste (20%), com estratificação para manter a proporção da variável alvo.
  - Aplicação da técnica **SMOTE** na base de treino para corrigir o desbalanceamento de classes.

---

## 📊 Principais Descobertas (Análise Exploratória)

- **Viagens a Trabalho:** Funcionários que viajam frequentemente têm uma taxa de turnover de **24,9%**, contra apenas **8,0%** dos que não viajam.
- **Estado Civil:** Colaboradores solteiros apresentam a maior taxa de saída (**25,5%**), o dobro da taxa de casados (**12,4%**).
- **Faixa Etária:** O grupo mais jovem (17-30 anos) possui a maior rotatividade (**25,9%**), enquanto os mais velhos (50-70 anos) têm a menor (**10,6%**).
- **Departamento e Formação:** A área de **Recursos Humanos** se destaca negativamente, com as maiores taxas de turnover tanto no departamento (**30,1%**) quanto no campo de formação (**40,7%**).
- **Treinamento:** O investimento em desenvolvimento parece ser um fator de retenção, já que colaboradores com alto volume de treinamentos apresentam a menor taxa de saída (**12,0%**).

---

## 🤖 Resultados dos Modelos de Machine Learning

Foram treinados e avaliados três modelos de classificação para prever o *turnover*.
- **Regressão Logística:** Serviu como *baseline*, mas apresentou desempenho limitado, com 69% de acurácia e baixa precisão (26%) para prever a saída de funcionários.
- **Random Forest:** Obteve excelente performance, com **99,4% de acurácia** e alta capacidade de identificar corretamente os casos de rotatividade (98,6% de precisão).
- **XGBoost:** Apresentou o melhor resultado, com **99,7% de acurácia e 100% de precisão** para a classe minoritária, sendo o modelo mais eficaz para a tarefa.

As variáveis mais importantes para os modelos de melhor desempenho (Random Forest e XGBoost) foram relacionadas ao **tempo de casa**, **relacionamento com o gestor**, **frequência de viagens** e **departamento**.

---

## 🔗 Links

- [Previsão de Rotatividade: Transformando Dados em Decisões Estratégicas](https://www.linkedin.com/pulse/previs%25C3%25A3o-de-rotatividade-transformando-dados-em-andr%25C3%25A9-felipe-p-lima-bapof%3FtrackingId=8p0r2x%252B0RjWWp5pQh3Fj1A%253D%253D/?trackingId=8p0r2x%2B0RjWWp5pQh3Fj1A%3D%3D)
