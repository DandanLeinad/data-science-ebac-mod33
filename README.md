# Módulo 33 - Segmentação de Clientes com K-Means

Projeto final do Módulo 33 (EBAC) — segmentação de clientes do dataset `Mall_Customers.csv` usando K-Means clustering.

## Objetivo
Aplicar conceitos de modelagem avançada para identificar perfis de consumidores e propor estratégias de marketing direcionadas.

## Dataset
- **Fonte**: `Mall_Customers.csv` (200 clientes)
- **Atributos**: CustomerID, Gender, Age, Annual Income (k$), Spending Score (1-100)

## Metodologia
1. **Exploração de Dados** — estatísticas descritivas, histogramas, boxplots, scatter plots
2. **Pré-processamento** — remoção de CustomerID, seleção de features (Income + Score), StandardScaler, outliers mantidos (comportamentos reais)
3. **Definição de K** — Elbow Method + Silhouette Score (k=2 a 10) → **k=5 escolhido** (Silhouette = 0.5547)
4. **K-Means Final** — `random_state=42`, 5 clusters
5. **Avaliação** — Silhouette Score 0.5547 (estrutura sólida), visualização de clusters, heatmap, distribuição de gênero
6. **Interpretação & Negócio** — 5 personas com estratégias de marketing específicas

## Clusters Identificados

| Cluster | Persona | N | Renda Média | Score Médio | Idade Média |
|---------|---------|---|-------------|-------------|-------------|
| 0 | Clientes Padrão | 81 | 55.3k$ | 49.5 | 42.7 |
| 1 | Clientes Premium | 39 | 86.5k$ | 82.1 | 32.7 |
| 2 | Jovens Impulsivos | 22 | 25.7k$ | 79.4 | 25.3 |
| 3 | Cautelosos de Alta Renda | 35 | 88.2k$ | 17.1 | 41.1 |
| 4 | Clientes Econômicos | 23 | 26.3k$ | 20.9 | 45.2 |

## Resultado Principal
O eixo de diferenciação é **Renda × Gasto** (não idade/gênero). O cluster 3 (Cautelosos de Alta Renda) representa o maior potencial de crescimento de receita.

## Como executar
```bash
uv sync
uv run jupyter notebook "Profissao Cientista de Dados M33 A1 Pratique.ipynb"
```

## Dependências
- Python ≥ 3.13
- pandas, numpy, matplotlib, seaborn, scikit-learn
