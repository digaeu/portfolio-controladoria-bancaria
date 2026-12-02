# Portfolio — Controladoria Bancária e FP&A

## Budget x Actual x Forecast — 2026

Projeto prático de análise financeira aplicado à Controladoria Bancária, com foco no acompanhamento de resultados, planejamento financeiro, orçamento e projeções.

O objetivo é simular o trabalho de uma área de Controladoria, analisando a evolução da carteira de crédito, receitas financeiras, despesas de captação e margem financeira de uma instituição financeira fictícia.

Os dados utilizados são sintéticos e foram construídos exclusivamente para fins de estudo e demonstração.

## Objetivos do projeto

- Construir um Budget para o exercício de 2026.
- Analisar a evolução da carteira de crédito por produto.
- Projetar receitas financeiras com base nos saldos médios e nas taxas praticadas.
- Projetar despesas financeiras considerando o custo das fontes de captação.
- Consolidar e analisar a margem financeira.
- Comparar resultados realizados e orçados.
- Desenvolver análises que apoiem a tomada de decisão gerencial.

## Escopo da análise

O estudo considera três produtos de crédito:

- Crédito Consignado
- Crédito Pessoal
- Financiamento de Veículos

E duas fontes de captação:

- CDB
- Poupança

O período histórico utilizado contempla janeiro de 2025 a outubro de 2026, com projeções orçamentárias para o exercício de 2026.

## Indicadores analisados

- Saldo médio da carteira de crédito
- Novas concessões e amortizações
- Receita financeira
- Despesa financeira de captação
- Custo médio de captação
- Taxa média de crédito
- Spread
- Margem financeira
- Variação entre realizado e orçamento

## Ferramentas utilizadas

- **Python:** tratamento, transformação e análise dos dados.
- **Pandas:** manipulação de bases e consolidação de informações.
- **Jupyter Notebook:** desenvolvimento e documentação das análises.
- **GitHub:** versionamento e apresentação do projeto.

## Estrutura do repositório

```text
portfolio-controladoria-bancaria/
│
├── README.md
├── projeto_controladoria_bancaria.md
│
├── notebooks/
│   └── budget_2026.ipynb
│
└── dados/
    ├── fato_credito.csv
    ├── fato_captacao.csv
    ├── fato_margem_mensal.csv
    └── fato_pdd.csv
```

## Principais análises e resultados

O projeto busca demonstrar como o crescimento da carteira de crédito, o comportamento das receitas e a evolução do custo de captação influenciam a margem financeira.

A análise também permite avaliar as diferenças entre o resultado realizado e o orçamento, identificando os principais fatores que explicam as variações.

## Observações sobre o modelo

Este é um estudo demonstrativo, desenvolvido com dados fictícios e premissas simplificadas.

A margem financeira apresentada considera a receita de crédito menos as despesas selecionadas de captação. Não representa o resultado líquido ou a rentabilidade total de uma instituição financeira, pois não contempla todos os componentes de uma DRE bancária.

---

**Desenvolvido como projeto de portfólio profissional, com aplicação prática de conceitos de Controladoria Bancária, Planejamento Financeiro e FP&A.**
