# Projeto: Budget x Actual x Forecast — Controladoria Bancária 2026
## Portfólio profissional | Controladoria Bancária, FP&A e Análise de Dados

## 1. Contextualização e problema de negócio
**O cenário**

Uma instituição financeira precisa acompanhar continuamente seus resultados para entender se o desempenho do negócio está seguindo o que foi planejado no orçamento.
Neste estudo, vamos trabalhar com a margem financeira, um dos principais indicadores de desempenho de uma instituição bancária. Ela representa, de forma simplificada, a diferença entre as receitas geradas pelas operações financeiras e as despesas relacionadas à captação de recursos.
O desafio não é apenas identificar se a margem está acima ou abaixo do orçamento. Precisamos entender o que está provocando essa diferença.

Por exemplo: uma carteira de crédito pode crescer acima do esperado, mas isso necessariamente significa que o banco está ganhando mais dinheiro? Não necessariamente. A composição dessa carteira, as taxas cobradas nas operações e o custo dos recursos utilizados para financiar os empréstimos também influenciam o resultado.
É justamente essa visão que queremos construir ao longo do projeto.

**O problema de negócio**

A instituição precisa avaliar o desempenho da margem financeira em relação ao Budget 2026, identificando os principais desvios entre o resultado realizado e o que havia sido planejado.

Para isso, vamos analisar alguns fatores que influenciam diretamente o resultado:

	• Evolução e crescimento da carteira de crédito;
	• Participação de cada produto na carteira (mix);
	• Taxas médias praticadas nas operações de crédito;
	• Receitas financeiras geradas pelas operações;
	• Custo dos recursos captados para financiar a carteira;
	• Perdas associadas ao risco de crédito (PDD).

Além de entender o que aconteceu, precisamos olhar para frente.

Considerando os resultados realizados até outubro de 2026, vamos construir um Forecast para estimar o fechamento do ano e avaliar se a instituição conseguirá atingir as metas estabelecidas no orçamento.

**Objetivo da análise**

O objetivo é entender o que está por trás do desempenho financeiro da instituição, quantificar os principais desvios em relação ao orçamento e avaliar quais fatores estão contribuindo positiva ou negativamente para o resultado.

A partir dessa análise, vamos projetar o fechamento de 2026, identificar riscos e oportunidades e levantar possíveis ações que possam ajudar a melhorar o desempenho financeiro.

Mais do que comparar números, a proposta é transformar os dados em informações que apoiem a tomada de decisão.

## 2. Perguntas que queremos responder

Antes de começar a construir as bases e os cálculos, é importante definir quais perguntas de negócio a análise precisa responder.

Isso ajuda a evitar que o projeto se transforme apenas em uma sequência de gráficos e indicadores sem uma finalidade clara.

| Dimensão 			| Pergunta de negócio |
| ------------------| ---------------------------- |
| Margem financeira | Estamos entregando a margem planejada? |
| Volume 			| O crescimento da carteira está de acordo com o Budget?|
| Mix 				|	A composição da carteira está favorecendo ou prejudicando a margem? |
| Taxas de crédito 	|	As taxas médias praticadas estão aderentes ao planejado? |
| Captação 			| O custo de funding está pressionando o resultado? |
| PDD 				|	As perdas de crédito estão consumindo mais resultado do que o previsto? |
| Forecast			| Mantendo a tendência atual, conseguiremos atingir o Budget até dezembro?|

Essas perguntas serão utilizadas como direcionadores das análises e ajudarão a organizar a apresentação dos resultados.

## 3. Como o estudo será desenvolvido

A ideia é simular uma rotina de planejamento e acompanhamento financeiro de uma instituição bancária.

Vamos dividir o trabalho em três etapas principais:

**1. Budget — O que foi planejado?**

Primeiro, vamos construir o orçamento de 2026 utilizando os dados históricos como referência e aplicando premissas de crescimento e comportamento para cada produto. O objetivo é simular como a instituição poderia ter planejado a evolução da carteira, das receitas, das despesas de captação e da margem financeira para o exercício.

**2. Actual — O que aconteceu?**

Na segunda etapa, vamos simular os resultados realizados de janeiro a outubro de 2026. Com isso, será possível comparar o desempenho efetivo com o orçamento, identificar desvios e entender quais fatores explicam as diferenças.

**3. Forecast — Onde devemos chegar?**

Por último, vamos utilizar os resultados realizados até outubro para projetar novembro e dezembro. 

O Forecast permitirá estimar o fechamento do exercício e avaliar se o resultado esperado está alinhado às metas do Budget.

A maior parte dos cálculos e da construção das análises será feita em Python.

**4. Construção da massa de dados**

Como o objetivo é desenvolver um estudo de portfólio sem utilizar informações internas de instituições financeiras, vamos trabalhar com dados sintéticos.

Os dados serão construídos para representar uma operação bancária fictícia, mantendo uma lógica próxima da realidade de uma instituição financeira.

A base terá informações mensais de três produtos de crédito:

	• Crédito Consignado;
	• Crédito Pessoal;
	• Financiamento de Veículos.
E duas fontes de captação:

	• CDB;
	• Poupança.
A construção dos dados considerará o comportamento histórico, a sazonalidade e algumas oscilações mensais, evitando que as projeções apresentem um crescimento linear e artificial.

Também vamos considerar os principais componentes que movimentam a carteira, como concessões, amortizações e baixas.

### Como os principais indicadores serão calculados?

|Indicador				|	Lógica utilizada |
|---|---|
|Carteira de crédito 	|		Saldo inicial + concessões − amortizações − baixas |
|Carteira média 		|	Média entre saldo inicial e saldo final|
|Receita financeira  	|	Carteira média × taxa de juros do período|
|Despesa de captação 	|	Captação média × custo do período|
|Margem financeira		|	Receita financeira − despesa de captação|
|PDD					|	Carteira média × taxa de PDD projetada|

A ideia é manter uma relação entre os indicadores. Por exemplo, se a carteira cresce, esperamos que a receita financeira também seja influenciada por esse movimento. Porém, o impacto final dependerá das taxas praticadas e do custo de captação.

Um cuidado importante: as taxas anuais serão convertidas para taxas mensais efetivas antes de serem aplicadas aos saldos médios. Assim, evitamos misturar taxas anuais com valores mensais.

## 5. Construção das premissas orçamentárias
Uma das partes mais importantes do Budget é definir as premissas que serão utilizadas nas projeções.

Não basta simplesmente aplicar um percentual de crescimento sobre o saldo do ano anterior. Precisamos ter uma justificativa para esse crescimento.

Por isso, além de utilizar o histórico de 2025, vamos considerar fatores econômicos e comerciais que podem influenciar o comportamento dos produtos em 2026.

**Carteira de crédito**

O crescimento da carteira pode ser influenciado por fatores como:
	
	• Atividade econômica e nível de emprego;
	• Renda e capacidade de pagamento das famílias;
	• Demanda por crédito;
	• Condições de concessão e apetite ao risco;
	• Estratégia comercial de cada produto.

**Taxas de crédito**

As taxas praticadas nas operações podem variar de acordo com:

	• Taxa Selic e condições do mercado;
	• Custo de captação;
	• Perfil de risco dos clientes;
	• Concorrência entre instituições;
	• Spread definido para cada modalidade.

**Captação**

O custo de captação também merece atenção, pois representa o custo dos recursos utilizados para financiar as operações de crédito.

Entre os fatores que influenciam esse indicador estão:

	• Comportamento da Selic;
	• Concorrência na oferta de produtos de investimento;
	• Necessidade de recursos para financiar a carteira;
	• Composição entre diferentes fontes de captação.

## 6. Cenário econômico utilizado como referência

Para construir as premissas, precisamos considerar o ambiente econômico em que o orçamento está inserido.

Em um cenário de juros elevados, por exemplo, o crédito tende a ficar mais caro, o que pode limitar a demanda por algumas modalidades e aumentar a pressão sobre a capacidade de pagamento dos clientes.

Ao mesmo tempo, o banco pode continuar enfrentando custos elevados para captar recursos, o que afeta diretamente a margem financeira.

Também é importante observar o comprometimento da renda das famílias e o nível de endividamento, pois esses fatores podem influenciar tanto a demanda por crédito quanto a inadimplência.

Para este estudo, vamos trabalhar com um cenário conservador, considerando como referência as seguintes condições econômicas:

	• Selic em 13,75% ao ano;
	• Crescimento do crédito às famílias de 9,9% em 12 meses;
	• Comprometimento da renda das famílias próximo de 30%.

Esses indicadores serão utilizados como referências para contextualizar as premissas do orçamento, e não como previsões exatas do comportamento de cada produto.

A partir desse cenário, faz sentido trabalhar com um crescimento moderado da carteira, estabilidade relativa das taxas médias de crédito e um custo de captação ainda relevante para o resultado.

*Observação metodológica*: como estamos simulando um Budget de 2026, os indicadores econômicos utilizados devem representar as informações e expectativas disponíveis no momento em que esse orçamento teria sido elaborado, e não dados conhecidos posteriormente. 

## 7. Matriz de premissas do Budget 2026

Com base no cenário econômico e no comportamento histórico dos produtos, vamos adotar as seguintes premissas iniciais:

| Variável                                  | Premissa                     |
| ----------------------------------------- | ---------------------------- |
| Crescimento da carteira — Consignado      | 10,0%                        |
| Crescimento da carteira — Crédito Pessoal | 5,0%                         |
| Crescimento da carteira — Veículos       	| 8,0%                         |
| Taxas médias de crédito                   | Estabilidade relativa        |
| Custo de captação — CDB                   | Redução gradual de 0,25 p.p. |
| Custo de captação — Poupança              | Estável                      |
| Concessões, amortizações e baixas         | Comportamento histórico de 2025 |

**Por que essas premissas?**

A ideia é trabalhar com diferentes perspectivas para cada modalidade, em vez de aplicar um crescimento único para toda a carteira.

**Crédito Consignado — 10%**

Vamos considerar um crescimento relativamente forte, apoiado pela previsibilidade de pagamento e pela demanda por essa modalidade. Ainda assim, o percentual ficará abaixo de um cenário de expansão mais agressivo.

**Crédito Pessoal — 5%**

Aqui, a premissa será mais conservadora. O custo elevado do crédito e a maior sensibilidade à renda e à inadimplência podem limitar o crescimento dessa carteira.

**Financiamento de Veículos — 8%**

Vamos considerar um crescimento moderado, levando em conta a demanda por financiamento, as condições de crédito e a confiança do consumidor.

**Taxas médias de crédito**

A princípio, vamos trabalhar com estabilidade relativa das taxas médias, mantendo como referência o comportamento observado em 2025.
A ideia é não pressupor uma redução expressiva dos juros cobrados nas operações em um cenário de Selic ainda elevada.

**Custo de captação — CDB**

Vamos considerar uma redução gradual de 0,25 ponto percentual ao longo do período orçado, refletindo uma possível melhora nas condições de captação.

**Custo de captação — Poupança**

Para a poupança, vamos manter a premissa de estabilidade, considerando que seu comportamento segue uma dinâmica diferente da remuneração dos CDBs.

**Concessões, amortizações e baixas**

Esses componentes serão projetados utilizando o comportamento histórico de 2025, com oscilações mensais e sazonalidade.
Dessa forma, conseguimos construir uma evolução da carteira mais próxima da dinâmica de uma operação real, em que o crescimento não depende apenas de uma taxa percentual aplicada sobre o saldo anterior.

## 8. Construção do Budget da carteira de crédito

Com as premissas definidas, começamos a montar o orçamento da carteira de crédito para 2026.

O primeiro passo foi utilizar o saldo de fechamento de dezembro de 2025 como ponto de partida para janeiro de 2026.

Definimos diferentes metas de crescimento para cada produto:

| Produto | Crescimento projetado |
|---|---:|
| Crédito Consignado | 10% |
| Crédito Pessoal | 5% |
| Financiamento de Veículos | 8% |

Mas projetar a carteira não significa simplesmente aplicar esses percentuais sobre o saldo inicial.

Uma carteira de crédito possui movimentações ao longo do mês. Novas concessões aumentam o saldo, enquanto amortizações e baixas reduzem a carteira.

Por isso, utilizamos o comportamento histórico de 2025 para estimar essas movimentações e calcular o volume de novas concessões necessário para atingir as metas estabelecidas.

A movimentação da carteira segue uma lógica simples:

**Saldo final = Saldo inicial + Novas concessões − Amortizações − Baixas**

Também calculamos o saldo médio mensal, que será utilizado como base para projetar a receita financeira.

Um ponto importante é que a meta de crescimento foi aplicada sobre o saldo de fechamento de dezembro de 2025. Portanto, o crescimento da carteira média de 2026 em relação à média de 2025 pode apresentar um percentual diferente.

## 9. Projeção da receita financeira

Com a carteira projetada, o próximo passo foi estimar quanto cada produto poderia gerar de receita financeira durante 2026.

Para isso, utilizamos as taxas médias observadas em 2025 como referência, mantendo a premissa de estabilidade das taxas de crédito no cenário base.

A taxa mensal foi calculada a partir da taxa anual efetiva, respeitando a equivalência entre os períodos.

A receita mensal foi calculada considerando o saldo médio de cada produto e sua respectiva taxa mensal.

**Receita financeira = Carteira média × Taxa mensal**

Ao consolidar os 12 meses, chegamos à seguinte projeção:

| Produto | Carteira média Budget 2026 | Receita projetada |
|---|---:|---:|
| Crédito Consignado | R$ 1.193.425,13 | R$ 244.989,11 |
| Crédito Pessoal | R$ 906.587,38 | R$ 321.525,37 |
| Financiamento de Veículos | R$ 1.388.812,22 | R$ 299.707,07 |
| **Total** | **R$ 3.488.824,73** | **R$ 866.221,56** |

A projeção mostra que o Crédito Pessoal continua sendo uma fonte importante de receita, mesmo apresentando uma participação menor na carteira. Isso acontece porque sua taxa média de crédito é superior à dos demais produtos.

Vale lembrar que receita financeira não é sinônimo de rentabilidade. Ainda precisamos considerar o custo de captação e as perdas associadas ao risco de crédito.

## 10. Projeção da despesa financeira de captação

Depois de projetar a receita, precisamos olhar para o outro lado da operação: quanto custa captar os recursos utilizados para financiar a carteira.

Para simplificar o estudo, trabalhamos com duas fontes de captação:

- CDB;
- Poupança.

Com base na composição observada em 2025, definimos uma distribuição de 65% para CDB e 35% para Poupança.

Como a carteira de crédito cresce ao longo de 2026, a necessidade de recursos também acompanha essa evolução.

Assim, projetamos o saldo médio de captação de cada mês utilizando a mesma proporção entre as duas fontes.

Em relação ao custo, adotamos as seguintes premissas:

| Fonte | Custo anual inicial | Premissa para 2026 |
|---|---:|---|
| CDB | 10,88% | Redução gradual até 10,63% |
| Poupança | 6,44% | Mantido estável |

A redução do custo do CDB foi distribuída linearmente ao longo dos 12 meses. Para a Poupança, mantivemos a taxa constante.

As taxas anuais foram convertidas em taxas mensais efetivas antes de serem aplicadas aos saldos médios.

Com isso, calculamos a despesa financeira mensal de cada fonte e consolidamos o custo total de captação para 2026.

O resultado projetado foi:

| Indicador | Budget 2026 |
|---|---:|
| Despesa financeira CDB e Poupança | R$ 309.011,15 |

Um ponto interessante observado na projeção é que a despesa financeira aumenta ao longo do ano, mesmo com a redução gradual do custo do CDB.

Isso acontece porque o volume de recursos captados também cresce. Ou seja, uma redução na taxa de captação não significa necessariamente uma redução na despesa total.

## 11. Consolidação da margem financeira

Com a receita financeira e a despesa de captação projetadas, conseguimos finalmente consolidar a margem financeira do Budget 2026.

Para este estudo, estamos considerando uma margem simplificada:

**Margem financeira = Receita financeira − Despesa financeira de captação**

O resultado anual ficou assim:

| Indicador | Realizado 2025 | Budget 2026 |
|---|---:|---:|
| Receita financeira | R$ 770.412,17 | R$ 866.221,56 |
| Despesa financeira | R$ 288.973,77 | R$ 309.011,15 |
| **Margem financeira** | **R$ 481.438,40** | **R$ 557.210,41** |

Na comparação com 2025, o orçamento apresenta os seguintes crescimentos:

- Receita financeira: +12,44%;
- Despesa financeira: +6,93%;
- Margem financeira: +15,74%.

O principal destaque é que a margem financeira cresce em ritmo superior ao da receita e da despesa.

Isso acontece porque, neste cenário, a expansão da carteira aumenta a receita financeira, enquanto a redução gradual do custo do CDB ajuda a limitar o crescimento da despesa de captação.

Outro indicador que vale acompanhar é a relação entre margem e receita financeira. No modelo, esse indicador passa de aproximadamente 62,49% em 2025 para 64,33% no Budget 2026.

Em outras palavras, uma parcela maior da receita financeira permanece depois de descontado o custo de captação.

## 12. O que podemos concluir até aqui?

A primeira versão do Budget 2026 aponta para uma evolução positiva da margem financeira.

Mas é importante não tirar conclusões antes de considerar todos os componentes do resultado bancário.

Até aqui, analisamos a receita das operações de crédito e o custo das fontes de captação. Ainda precisamos avaliar o impacto da PDD, que representa as perdas esperadas associadas ao risco de crédito.

Também será importante observar a composição da carteira. Um produto pode gerar mais receita, mas apresentar um nível de risco maior e consumir mais resultado por meio da PDD.

**Limitação do modelo:** os dados utilizados são sintéticos e representam uma instituição financeira fictícia. A margem calculada é simplificada e não contempla todos os componentes de uma DRE bancária, como outras receitas e despesas, custos operacionais, impostos e custo de capital.

O objetivo desta primeira etapa foi construir uma base orçamentária coerente, conectando carteira, receita, captação e margem financeira. A partir dela, podemos avançar para uma análise mais completa de risco e rentabilidade.
