# Dashboard Executivo de Vendas

Projeto de Business Intelligence desenvolvido em Power BI para analisar desempenho comercial, rentabilidade e comportamento de clientes em uma base de vendas dos Estados Unidos, entre 2015 e 2018.

**Autor:** Brendon Oliveira  
[Conecte-se comigo no LinkedIn](https://www.linkedin.com/in/brendon-washington/)
**Tecnologias:** Power BI Desktop · Power Query · DAX · Excel

## Objetivo

Transformar registros transacionais em indicadores gerenciais, identificar oportunidades comerciais e avaliar a relação entre faturamento, lucro, descontos e recorrência de clientes.

## Resultados gerais

| Indicador            |    Resultado |
| -------------------- | -----------: |
| Receita              | 2.297.200,86 |
| Lucro                |   286.397,02 |
| Margem               |       12,47% |
| Pedidos              |        5.009 |
| Unidades             |       37.873 |
| Ticket médio         |       458,61 |
| Clientes únicos      |          793 |
| Clientes recorrentes |          781 |
| Taxa de recompra     |       98,49% |

Valores monetários apresentados na unidade original da base; confirmar a moeda antes de publicar. O relatório atualmente exibe R$, o que não comprova conversão cambial.

## Páginas do dashboard

### 1. Visão Executiva

Receita, lucro, margem, unidades, pedidos e ticket médio; evolução mensal com comparação anual, ranking de estados e produtos e receita por categoria.

<!-- Inserir após salvar a captura: ![Visão Executiva](images/01_visao_executiva.png) -->

### 2. Produtos e Rentabilidade

Análise de lucro, margem, desconto médio, produtos distintos, produtos deficitários e prejuízo acumulado. Rankings de lucro e prejuízo, margem por subcategoria, dispersão desconto versus lucro e detalhamento por produto.

<!-- Inserir após salvar a captura: ![Produtos e Rentabilidade](images/02_produtos_rentabilidade.png) -->

### 3. Clientes e Geografia

Clientes únicos e recorrentes, recompra, receita, pedidos e lucro por cliente. Mapa de receita por estado, segmentos, frequência de compras, ranking de clientes e detalhamento estadual.

<!-- Inserir após salvar a captura: ![Clientes e Geografia](images/03_clientes_geografia.png) -->

## Principais insights

- California lidera a receita estadual, com 457,69 mil; New York apresenta margem de 23,82%.
- Texas registra prejuízo de 25,73 mil apesar da receita de 170,19 mil.
- Consumer representa 50,56% da receita total.
- 301 dos 1.862 produtos distintos apresentam lucro agregado negativo.
- 694 clientes realizaram quatro ou mais pedidos no período completo (87,52% da base de clientes).
- Em Technology, em 2018, clientes únicos cresceram 33,45% frente a 2017, mas receita por cliente caiu 10,05%.

## Recursos técnicos

18 cartões com comparação YoY, 10 páginas de tooltip, segmentações, formatação condicional, tabela calendário, dimensão desconectada de frequência e botão de limpeza de filtros.

## Como executar

1. Instale o Power BI Desktop.
2. Obtenha a base original conforme as orientações em [data](data/README.md).
3. Abra `dashboard/Dashboard_Executivo_Vendas.pbix`.
4. Em Transformar dados, ajuste a origem para o caminho local da base.
5. Aplique as alterações e atualize o relatório.
6. Confira os totais e os filtros conforme o roteiro de validação.

## Documentação

- [Documentação técnica](docs/documentacao_tecnica.md)
- [Dicionário de métricas](docs/dicionario_metricas.md)
- [Validação de resultados](docs/validacao_resultados.md)

## Limitações

Análise histórica, sem previsão ou inferência causal. Recorrência significa dois ou mais pedidos distintos dentro do contexto filtrado, não retenção por coorte. Clientes por estado não são aditivos. Comparações anuais exigem um único ano e base anterior válida. A fonte, licença e moeda devem ser confirmadas antes da publicação.
