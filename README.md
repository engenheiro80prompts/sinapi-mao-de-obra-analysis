# sinapi-mao-de-obra-analysis
Análise de custo de mão de obra na construção civil brasileira — SINAPI 2025 | Python · Pandas · Matplotlib · K-Means · Relatório PDF
# 📊 Análise de Custo de Mão de Obra — SINAPI 2025

> Análise exploratória e machine learning aplicados ao custo de mão de obra
> na construção civil brasileira, com dados reais do SINAPI (Caixa Econômica Federal).

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-green)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-1.3+-orange)
![SINAPI](https://img.shields.io/badge/Dados-SINAPI_Jan2025-red)

---

## 🎯 Objetivo

Identificar disparidades regionais no custo de mão de obra da construção civil
brasileira, quantificar o impacto financeiro real em obras e agrupar os estados
por perfil de custo usando Machine Learning.

---

## 🔍 Principais Resultados

| Indicador | Resultado |
|---|---|
| Estado mais caro | São Paulo — R$ 29,90/h |
| Estado mais barato | Maranhão — R$ 22,59/h |
| Diferença máxima | 32,4% |
| Impacto em obra de 1.000 m² | R$ 81.788 de diferença |
| Total de encargos sociais | 80,29% sobre salário-base |
| Clusters identificados (K-Means) | 4 grupos regionais |

---

## 📈 Visualizações

### Ranking de Custo por Estado
![Ranking](ranking_mao_de_obra.png)

### Impacto Financeiro — Obra de 1.000 m²
![Impacto](impacto_financeiro_obra.png)

### Análise Regional
![Regional](analise_regional.png)

### Clustering K-Means
![Clustering](clustering_estados.png)

### Encargos Sociais
![Encargos](encargos_pizza.png)

---

## 🛠️ Tecnologias Utilizadas

- **Python 3.10+**
- **Pandas** — manipulação e análise de dados
- **Matplotlib / Seaborn** — visualizações
- **Scikit-learn** — K-Means clustering
- **ReportLab** — geração de relatório PDF
- **OpenPyXL** — exportação Excel

---

## 📂 Estrutura do Projeto


sinapi-mao-de-obra-analysis/
├── relatorio_sinapi.ipynb
├── SINAPI_Mao_de_Obra_2025_Todos_Estados.xlsx
├── ranking_mao_de_obra.png
├── impacto_financeiro_obra.png
├── analise_regional.png
├── clustering_estados.png
└── encargos_pizza.png


---

### Regressão Linear — IDH e PIB vs Custo de MO
![Regressao](regressao_linear.png)

| Métrica | Valor |
|---|---|
| R² | 0.7784 |
| MAE | R$ 0,67/h |
| Insight | A cada 0.1 de IDH, custo sobe R$ 2,70/h |

## 🚀 Como Executar

```bash
git clone https://github.com/engenheiro80prompts/sinapi-mao-de-obra-analysis
pip install pandas openpyxl matplotlib seaborn scikit-learn reportlab
jupyter notebook relatorio_sinapi.ipynb
```

---

## 📊 Fonte dos Dados

**SINAPI** — Caixa Econômica Federal / IBGE | Janeiro/2025 | Tabela Não Desonerada

---

## 👤 Autor

**Alexandre Miranda**
Engenheiro Civil e Orçamentista | Transição para Data Science
Python · Pandas · Machine Learning aplicado à Construção Civil e Mercado Imobiliário
