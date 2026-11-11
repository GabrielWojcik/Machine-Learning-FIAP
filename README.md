# Tech Challenge – Fase 1: Diagnóstico de Câncer de Mama com Machine Learning

Projeto da Pós-Tech FIAP. O objetivo é construir a base de um sistema de suporte ao diagnóstico que classifica tumores de mama como **malignos (M)** ou **benignos (B)** a partir de dados tabulares de exames, usando algoritmos de Machine Learning.

> O modelo é uma ferramenta de **apoio** à decisão. A palavra final sobre o diagnóstico é sempre do médico.

## Dataset

- **Breast Cancer Wisconsin (Diagnostic)**: [Kaggle](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data/data)
- Arquivo: [`data/data.csv`](data/data.csv)
- 569 amostras e 30 variáveis numéricas (médias, erro padrão e piores valores de características dos núcleos celulares).
- Alvo: coluna `diagnosis` (`M` = maligno, `B` = benigno).
- Observação: o CSV tem uma coluna vazia `Unnamed: 32` (vírgula sobrando no fim de cada linha) e a coluna `id`. As duas devem ser removidas no pré-processamento.

## Tecnologias e bibliotecas

| Biblioteca | Para que é usada no projeto |
|---|---|
| **Python 3.13** | Linguagem do projeto. |
| **pandas** | Carregar o CSV, explorar os dados (`head`, `info`, `describe`), checar valores ausentes e calcular a matriz de correlação (`df.corr()`). |
| **numpy** | Operações numéricas de apoio (usado internamente por pandas e scikit-learn). |
| **scikit-learn** | Pipeline de pré-processamento (`Pipeline`, `ColumnTransformer`, `StandardScaler`, `SimpleImputer`), separação treino/validação/teste (`train_test_split`, validação cruzada), modelos de classificação (Regressão Logística, Árvore de Decisão, KNN, Random Forest), métricas (`accuracy`, `recall`, `F1-score`, matriz de confusão) e feature importance (`feature_importances_`, `permutation_importance`). |
| **matplotlib** | Base de todos os gráficos: distribuições, matriz de confusão e importância das variáveis. |
| **seaborn** | Gráficos estatísticos com menos código, sobre o matplotlib: heatmap de correlação, histogramas e boxplots por diagnóstico. |
| **shap** | Interpretação do modelo com valores SHAP: contribuição de cada variável no modelo como um todo (`summary_plot`) e na previsão de cada paciente (`waterfall`). |
| **jupyter / ipykernel** | Notebooks para demonstrar a análise e os resultados. |

### Feature importance × SHAP

- **Feature importance** mostra quais variáveis mais pesam nas decisões do modelo de forma geral, mas não indica a direção do efeito.
- **SHAP** mostra quanto e em que direção cada variável empurrou uma previsão específica para "maligno" ou "benigno". Isso permite explicar o resultado de um paciente individual ao médico.

## Como executar

### Pré-requisitos

- Python **3.13** (versões muito recentes, como a 3.15, ainda não têm pacotes prontos para todas as bibliotecas e a instalação falha).

### Instalação (Windows)

```powershell
# 1. Criar o ambiente virtual com Python 3.13
py -3.13 -m venv .venv

# 2. Ativar o ambiente
.venv\Scripts\Activate.ps1

# 3. Instalar as dependências
pip install -r requirements.txt
```

No Linux/macOS, use `python3.13 -m venv .venv` e `source .venv/bin/activate`.

### Rodar os notebooks

```bash
jupyter lab
```

No VS Code, basta abrir o notebook e selecionar o kernel do `.venv`.

## Estrutura do projeto

```
.
├── data/
│   └── data.csv          # Dataset Breast Cancer Wisconsin
├── requirements.txt      # Dependências com versões fixas
└── README.md
```

## Etapas do desafio (obrigatórias)

- [ ] Exploração de dados (estatísticas descritivas e distribuições)
- [ ] Pré-processamento (limpeza, pipeline, análise de correlação)
- [ ] Modelagem com duas ou mais técnicas de classificação
- [ ] Separação treino / validação / teste
- [ ] Avaliação com accuracy, recall e F1-score, com discussão da métrica
- [ ] Interpretação com feature importance e SHAP
- [ ] Discussão crítica do uso prático do modelo
- [ ] Dockerfile
- [ ] Relatório técnico e vídeo de demonstração
