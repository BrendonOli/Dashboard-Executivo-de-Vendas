# Validação de resultados

Resultados observados durante o desenvolvimento e nas capturas. O usuário confirmou a validação final; não foi realizada execução independente do PBIX.

## Totais gerais

| Métrica | Valor |
|---|---:|
| Receita | 2.297.200,86 |
| Lucro | 286.397,02 |
| Margem | 12,47% |
| Pedidos | 5.009 |
| Unidades | 37.873 |
| Ticket | 458,61 |
| Desconto médio | 15,62% |
| Produtos distintos | 1.862 |
| Produtos com prejuízo | 301 |
| Prejuízo acumulado (magnitude) | 76,72 mil |
| Clientes únicos | 793 |
| Recorrentes | 781 |
| Recompra | 98,49% |
| Pedidos por cliente | 6,32 |
| Lucro por cliente | 361,16 |

## Frequência de compras

| Faixa | Todos os anos | 2018 | 2018 + Technology |
|---|---:|---:|---:|
| 1 | 12 | 200 | 277 |
| 2 | 34 | 200 | 87 |
| 3 | 53 | 156 | 18 |
| 4+ | 694 | 137 | 5 |
| Total | 793 | 693 | 387 |
| Recorrentes | 781 | 493 | 110 |
| Recompra | 98,49% | 71,14% | 28,42% |

No período completo, pedidos por faixa: 12 + 68 + 159 + 4.770 = 5.009. Em 2018: 200 + 400 + 468 + 619 = 1.687.

## YoY: 2018 + Technology

| KPI | Atual | Variação |
|---|---:|---:|
| Clientes únicos | 387 | +33,45% |
| Recorrentes | 110 | +30,95% |
| Recompra | 28,42% | -0,54 p.p. |
| Receita por cliente | 0,70 mil | -10,05% |
| Pedidos por cliente | 1,36 | +1,33% |
| Lucro por cliente | 130,97 | -4,51% |

## YoY executivo (registros anteriores)

| KPI | 2016 | 2017 | 2018 |
|---|---:|---:|---:|
| Margem (p.p.) | +2,86 | +0,33 | -0,68 |
| Pedidos | +7,12% | +26,96% | +28,29% |
| Lucro | +24,37% | +32,74% | +14,24% |
| Ticket | -9,29% | +2,20% | -6,18% |

Receita YoY: registros anteriores divergem para 2018 (26,83% e 20,36%); confirmar no PBIX antes de publicar essa série. Todos e 2015 devem exibir ausência de comparativo anual.

## Testes de tooltip

- California: 577 clientes, 294 recorrentes, recompra 50,95%.
- Oregon: 51 clientes, 5 recorrentes, recompra 9,80%, margem -6,83%.
- Iowa: 17 clientes, 0 recorrentes, recompra 0%.
- Consumer: 409 clientes, 403 recorrentes, participação na receita 50,56%.
- Cliente Raymond Buch, 2018 + Technology: receita 14,12 mil, lucro 6,76 mil, margem 47,85%, participação 5,20%, dois pedidos, nove unidades, ticket 7,06 mil.
- Faixa de dois pedidos em 2018: 200 clientes e 400 pedidos; participação 28,86%.

## Roteiro de regressão

- [ ] Conferir totais sem filtros.
- [ ] Testar cada ano e ausência de comparativo em 2015 e Todos.
- [ ] Combinar filtros e conferir cartões, gráficos e tooltips.
- [ ] Conferir soma das faixas de frequência e recorrência.
- [ ] Testar lucro negativo, ausência de dados e denominador zero.
- [ ] Testar limpeza de filtros e seleções cruzadas nas três páginas.
- [ ] Confirmar moeda, fonte, licença e fórmulas finais.

Checklist para futuras atualizações; não representa testes pendentes já confirmados pelo usuário.
