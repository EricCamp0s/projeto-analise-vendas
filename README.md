# Análise de Vendas com Python e Power BI

![Dashboard](outputs/graficos/dashboard_final.png)

## Objetivo do Projeto

Este projeto tem como objetivo realizar uma **análise completa de dados de vendas** de uma rede de supermercados, desde a extração, limpeza e tratamento até a criação de um dashboard interativo no Power BI.

O foco é gerar insights sobre:
- Comportamento de compra por filial e cidade
- Categorias de produtos mais vendidas
- Perfil de clientes (Membros vs Normais)
- Distribuição de vendas por gênero
- Ticket médio e volume de vendas

## Tecnologias Utilizadas

| Ferramenta | Finalidade |
|------------|------------|
| **Python** | Limpeza, tratamento e análise exploratória |
| **Pandas** | Manipulação e análise de dados |
| **NumPy** | Operações matemáticas |
| **Matplotlib / Seaborn** | Criação de gráficos |
| **Jupyter Notebook** | Ambiente de desenvolvimento interativo |
| **Power BI** | Criação de dashboard interativo |
| **Git / GitHub** | Versionamento e portfólio |

## Estrutura do Repositório
projeto1-analise-vendas/
│
├── data/
│ └── sales.csv # Dataset original
│
├── notebooks/
│ └── 01_analise_exploratoria.ipynb # Análise completa
│
├── outputs/
│ ├── graficos/
│ │ ├── vendas_por_filial.png
│ │ ├── vendas_por_cidade.png
│ │ ├── top_categorias_faturamento.png
│ │ ├── distribuicao_precos.png
│ │ ├── clientes_membros_vs_normais.png
│ │ └── genero_tipo_cliente.png
│ └── dados_tratados.csv # Dataset limpo
│
├── dashboard/
│ └── dashboard_vendas.pbix # Arquivo Power BI
│
├── .gitignore
├── requirements.txt
└── README.md


## Principais Insights

### 1. Desempenho por Filial e Cidade

| Filial | Cidade | Total de Vendas (R$) |
|--------|--------|---------------------|
| A | Nova York / Chicago | [maior volume] |
| B | Los Angeles | [segundo volume] |

### 2. Top 5 Categorias por Faturamento

| Categoria | Faturamento (R$) |
|-----------|------------------|
| Category 1 | R$ XX.XXX |
| Category 2 | R$ XX.XXX |
| Category 3 | R$ XX.XXX |
| Category 4 | R$ XX.XXX |
| Category 5 | R$ XX.XXX |

### 3. Perfil do Cliente

- **Clientes Membros** representam [X]% das vendas
- **Ticket médio** de membros é [X]% maior que clientes normais
- **Gênero predominante:** [Masculino/Feminino]

## 📊 Visualizações

### Dashboard Power BI

![Dashboard](outputs/graficos/dashboard_final.png)

### Gráficos em Python

| Gráfico | Descrição |
|---------|-----------|
| ![Vendas por Filial](outputs/graficos/vendas_por_filial.png) | Total de vendas por filial |
| ![Vendas por Cidade](outputs/graficos/vendas_por_cidade.png) | Total de vendas por cidade |
| ![Top Categorias](outputs/graficos/top_categorias_faturamento.png) | Top 10 categorias por faturamento |
| ![Distribuição de Preços](outputs/graficos/distribuicao_precos.png) | Distribuição de preços por categoria |
| ![Membros vs Normais](outputs/graficos/clientes_membros_vs_normais.png) | Comparação entre tipos de cliente |
| ![Gênero x Tipo](outputs/graficos/genero_tipo_cliente.png) | Distribuição de clientes |

## 🔍 Como Reproduzir o Projeto

### 1. Clone o repositório

```bash
git clone https://github.com/[SEU-USUARIO]/projeto1-analise-vendas.git
cd projeto1-analise-vendas