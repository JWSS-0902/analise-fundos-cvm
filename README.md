# Análise de fundos com dados abertos da CVM

Estudo de **Fundos DI, Crédito Privado e Multimercados** brasileiros feito apenas com dados públicos da CVM e do Banco Central. O projeto monta o universo de fundos, calcula indicadores de risco e retorno, compara os fundos dentro de cada nicho e simula uma carteira otimizada com teste fora da amostra.

> Análise histórica com fins de estudo. Não é recomendação de investimento.

## Principais achados

- **A aplicação automática dos bancos rende cerca de 72% do CDI.** Os três piores fundos DI do universo são produtos "automáticos" de bancos de varejo (71,9% a 73,0% do CDI em 36 meses), entre eles o maior fundo DI do país, com R$ 186 bilhões. A mediana dos DI ficou em 98% do CDI, e os melhores chegaram a 101%.
- **20% dos fundos de crédito privado se comportam como caixa.** Em 32 dos 163 fundos classificados como crédito privado, a correlação mensal com um fundo DI passa de 0,9. Eles não diversificam a carteira.
- **"Crédito privado" esconde estratégias diferentes.** Os piores resultados em % do CDI (até −8%) são de fundos de inflação e debêntures incentivadas, que oscilam com os juros longos. Para eles, o CDI não é a régua certa.
- **Multimercados vão de 12% a 227% do CDI.** A dispersão vem de estratégias muito diferentes sob o mesmo rótulo: long biased, macro, S&P 500 e ouro.
- **A otimização protegeu, mas não bateu o CDI.** A carteira de 5 fundos otimizada nos 24 meses de treino rendeu **13,25% (94% do CDI)** nos 12 meses seguintes, contra **9,48% (67% do CDI)** da carteira de pesos iguais e **14,15%** do CDI. O Sharpe de 4,42 no treino era inflado pela cota suavizada do crédito privado.

## Metodologia

**Período:** últimos 36 meses fechados (dez/2023 a nov/2026 na versão publicada). O período se atualiza sozinho ao rodar o notebook.

**Funil do universo:**

| Etapa | Classes de fundos |
|---|---:|
| Cadastro da CVM | 37.171 |
| Em funcionamento, abertas, não exclusivas, tipo FIF | 10.988 |
| DI, Crédito Privado ou Multimercado (classificação ANBIMA) | 4.540 |
| Patrimônio acima de R$ 100 milhões | 1.816 |
| 100 cotistas ou mais (tira fundos "master") | 713 |
| 36 meses de histórico completo | **564** (139 DI, 163 CP, 262 MM) |

**Indicadores:** retorno acumulado, % do CDI, retorno e volatilidade anualizados (252 dias úteis) e índice de Sharpe. Em DI e crédito, a volatilidade quase nula torna o Sharpe pouco informativo, por isso o % do CDI é o indicador principal nesses nichos.

**Carteira (1 DI, 2 Crédito Privado e 2 Multimercados), escolhida só com os primeiros 24 meses:**
- DI: maior % do CDI.
- Crédito Privado: maior Sharpe, excluindo fundos com correlação mensal acima de 0,9 com o DI escolhido.
- Multimercado: maior Sharpe, com volatilidade mínima de 2% a.a.

**Otimização:** 10 mil combinações de pesos sorteadas, com limite de 5% a 40% por fundo, e escolha da carteira de maior Sharpe no treino.

**Teste fora da amostra:** os pesos ótimos são aplicados nos 12 meses seguintes, sem rebalanceamento, e comparados ao CDI e a uma carteira de pesos iguais.

## Fontes de dados

- [Cadastro de fundos, classes e subclasses (CVM)](https://dados.cvm.gov.br/dataset/fi-cad)
- [Informe diário de fundos (CVM)](https://dados.cvm.gov.br/dataset/fi-doc-inf_diario)
- [CDI, série 12 do SGS (Banco Central)](https://www3.bcb.gov.br/sgspub/)

## Como rodar

1. Python 3 com `pandas` e `numpy` (por exemplo, Anaconda).
2. Abra `analise_fundos_cvm.ipynb` no Jupyter ou no VS Code e rode todas as células.
3. Os dados são baixados direto da CVM e do Banco Central. Os CSVs gerados não ficam no repositório por causa do tamanho.

Observação: o site da CVM bloqueia downloads vindos do Google Colab. Rode o notebook localmente.

## Limitações

- 24 meses de treino cobrem um único ciclo de juros.
- A correlação mensal se apoia em poucos pontos (24 meses).
- Fundos que mudaram de CNPJ na adaptação à Resolução CVM 175 podem ter ficado de fora por histórico incompleto.
- Em fundos com subclasses, foi usada uma cota por dia.

## Ferramentas

Python (pandas, numpy) · Jupyter · dados abertos (CVM e Banco Central)

