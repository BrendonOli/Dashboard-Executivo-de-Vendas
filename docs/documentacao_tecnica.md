# Documentação técnica

## Escopo e arquitetura

Base transacional → Power Query → modelo semântico → medidas DAX → páginas analíticas e tooltips.

| Objeto | Função |
|---|---|
| Orders | Tabela transacional de itens de pedidos |
| Dim_Calendario | Dimensão temporal relacionada à data do pedido |
| Dim_Frequencia_Compras | Faixas desconectadas: 1, 2, 3 e 4+ pedidos |
| Medidas | Organização dos cálculos DAX |

O modelo observado utiliza uma tabela transacional e dimensões auxiliares; não é apresentado como um esquema estrela completo. O relacionamento esperado é calendário (1) para Orders (*), ativo, pela data do pedido. Confirmar cardinalidade e direção no PBIX.

## Campos de origem

Orders: Order ID, Order Date, Customer ID, Customer Name, Product ID, Product Name, Category, Sub-Category, Segment, Country, Region, State, City, Postal Code, Sales, Profit, Quantity, Discount, Row ID, Ship Date e Ship Mode.

Granularidade: linha de item. Contar pedidos e clientes por identificadores distintos, não por linhas. Validar tipos de dados, chaves vazias, duplicidade de Row ID, datas e valores antes de atualizar. Estas são verificações recomendadas, não resultados de auditoria da base.

## Páginas e interações

| Página | Filtros | Visuais |
|---|---|---|
| Visão Executiva | Ano, categoria, segmento, estado | Evolução mensal, categoria, top estados, top produtos |
| Produtos e Rentabilidade | Ano, categoria, segmento, subcategoria | Top lucro, top prejuízo, margem por subcategoria, dispersão, tabela |
| Clientes e Geografia | Ano, categoria, segmento, estado | Mapa EUA, segmentos, frequência, top clientes, tabela estadual |

## Tooltips (10)

| Tooltip | Conteúdo / finalidade |
|---|---|
| Categoria | Desempenho comercial da categoria |
| Estados | Desempenho comercial estadual |
| Produtos | Desempenho comercial do produto |
| Evolução Mensal | Receita atual/anterior, YoY, lucro e pedidos do mês |
| Rentabilidade | Receita, lucro, margem, desconto, unidades, pedidos, classificação |
| Rentabilidade por Subcategoria | Receita, lucro, margem, desconto, produtos distintos/deficitários, prejuízo, classificação |
| Geografia | Receita, lucro, margem, pedidos, clientes únicos/recorrentes, recompra, receita por cliente |
| Segmento | Receita, lucro, margem, participação, clientes únicos/recorrentes, recompra, ticket |
| Frequência de Compras | Clientes na faixa, participação, receita, lucro, margem, pedidos, receita por cliente, ticket |
| Cliente | Receita, lucro, margem, participação, pedidos, unidades, ticket, desconto |

Os tooltips devem preservar os filtros de origem. A dimensão de frequência não filtra Orders por relacionamento: as medidas devem aplicar explicitamente o conjunto de clientes da faixa.

## Design e navegação

Fundo azul-marinho, contornos turquesa, gráficos azuis; linha anterior laranja tracejada. Verde/vermelho sinalizam melhora/piora nos indicadores direcionais; cinza para ausência de comparação ou estabilidade. Desconto usa azul para aumento e amarelo para redução, sem juízo automático de desempenho. Lucro e margem negativos em vermelho. Confirmar cores finais no PBIX.

Botão Limpar Filtros: indicador (bookmark) com Dados e Todos os visuais, capturado sem seleções. Testar também seleções cruzadas nos gráficos. No Desktop, usar Ctrl+clique para acionar botões em modo de edição.

## Manutenção

Atualizar origem no Power Query, conferir esquema, atualizar dados, verificar cobertura do calendário e executar os testes de validação. Manter a dimensão de frequência desconectada. Revisar ordenação cronológica e ordenação das faixas pela coluna Ordem. Salvar versão do PBIX e atualizar capturas e documentação quando houver alterações.

## Rastreabilidade

Documento elaborado com base no desenvolvimento acompanhado e capturas; não houve inspeção do PBIX final, das etapas M nem da fonte original. Fonte, licença, moeda, fórmulas exatas e configurações finais precisam de confirmação para auditoria integral.
