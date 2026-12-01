# Dicionário de métricas e medidas DAX

**Status:** fórmulas de referência reconstruídas a partir do desenvolvimento; não constituem exportação do PBIX. Validar nomes, expressões e formatos antes de substituir qualquer medida. Todas as medidas respeitam o contexto de filtros salvo remoção explícita. Valores monetários usam a unidade original da base.

## 1. Medidas principais

### Receita Total

Soma das vendas. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Receita Total = SUM(Orders[Sales])
```

### Lucro Total

Lucro agregado informado na base. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Lucro Total = SUM(Orders[Profit])
```

### Margem de Lucro

Lucro sobre receita. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Margem de Lucro = DIVIDE([Lucro Total], [Receita Total])
```

### Quantidades Vendidas

Unidades vendidas. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Quantidades Vendidas = SUM(Orders[Quantity])
```

### Quantidade de Pedidos

Pedidos distintos. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Quantidade de Pedidos = DISTINCTCOUNT(Orders[Order ID])
```

### Ticket Médio

Receita por pedido. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Ticket Médio = DIVIDE([Receita Total], [Quantidade de Pedidos])
```

### Desconto Médio

Média simples por linha, não ponderada. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Desconto Médio = AVERAGE(Orders[Discount])
```

### Produtos Distintos

Produtos distintos. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Produtos Distintos = DISTINCTCOUNT(Orders[Product ID])
```

### Produtos com Prejuízo

Produtos com lucro agregado negativo. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Produtos com Prejuízo = COALESCE(COUNTROWS(FILTER(VALUES(Orders[Product ID]), CALCULATE([Lucro Total]) < 0)), 0)
```

### Prejuízo Acumulado

Magnitude positiva das perdas dos produtos deficitários. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Prejuízo Acumulado = -SUMX(FILTER(VALUES(Orders[Product ID]), CALCULATE([Lucro Total]) < 0), CALCULATE([Lucro Total]))
```

### Clientes Únicos

Clientes distintos. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Clientes Únicos = DISTINCTCOUNT(Orders[Customer ID])
```

### Clientes Recorrentes

Clientes com dois ou mais pedidos no contexto. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Clientes Recorrentes = COALESCE(COUNTROWS(FILTER(VALUES(Orders[Customer ID]), CALCULATE([Quantidade de Pedidos]) >= 2)), 0)
```

### Taxa de Recompra

Proporção de clientes recorrentes. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Taxa de Recompra = DIVIDE([Clientes Recorrentes], [Clientes Únicos])
```

### Receita por Cliente

Receita média por cliente. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Receita por Cliente = DIVIDE([Receita Total], [Clientes Únicos])
```

### Pedidos por Cliente

Pedidos médios por cliente. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Pedidos por Cliente = DIVIDE([Quantidade de Pedidos], [Clientes Únicos])
```

### Lucro por Cliente

Lucro médio por cliente. Origem: Orders, diretamente ou pelas medidas dependentes.

```dax
Lucro por Cliente = DIVIDE([Lucro Total], [Clientes Únicos])
```

## 2. Comparações anuais (YoY)

Aplicar o padrão a cada KPI. As 18 posições de cartão correspondem a 16 métricas principais distintas, pois lucro e margem aparecem em duas páginas.

```dax
Receita Ano Anterior =
IF(HASONEVALUE(Dim_Calendario[Ano]),
    CALCULATE([Receita Total], DATEADD(Dim_Calendario[Date], -1, YEAR)))

Receita YoY % =
VAR Atual = [Receita Total]
VAR Anterior = [Receita Ano Anterior]
RETURN IF(HASONEVALUE(Dim_Calendario[Ano]) && NOT ISBLANK(Atual) && NOT ISBLANK(Anterior), DIVIDE(Atual - Anterior, Anterior))
```

Para margem, desconto e recompra, usar diferença em pontos percentuais (p.p.), não crescimento relativo. Exemplo:

```dax
Taxa de Recompra YoY PP =
VAR Atual = [Taxa de Recompra]
VAR Anterior = [Taxa de Recompra Ano Anterior]
RETURN IF(HASONEVALUE(Dim_Calendario[Ano]) && NOT ISBLANK(Atual) && NOT ISBLANK(Anterior), (Atual - Anterior) * 100)
```

Medidas auxiliares de texto e cor: apresentar seta, magnitude e ano anterior; sem comparativo quando não houver base válida. Verde #22C55E para melhora, vermelho #EF4444 para piora, cinza #9CA3AF para estabilidade/ausência. Para prejuízo e quantidade de produtos deficitários, inverter a interpretação. Para desconto, azul #60A5FA no aumento e amarelo #FBBF24 na redução. Para métricas sem direção econômica inequívoca, verificar a convenção adotada no PBIX. Quando a base anterior é negativa, a variação percentual convencional pode ser contraintuitiva; revisar a interpretação.

## 3. Frequência de compras

Dim_Frequencia_Compras: Faixa, Minimo, Maximo e Ordem. Medida de referência para a contagem:

```dax
Clientes por Frequencia =
VAR Minimo = SELECTEDVALUE(Dim_Frequencia_Compras[Minimo])
VAR Maximo = SELECTEDVALUE(Dim_Frequencia_Compras[Maximo])
VAR ClientesPedidos = ADDCOLUMNS(VALUES(Orders[Customer ID]), "@TotalPedidos", CALCULATE(DISTINCTCOUNT(Orders[Order ID])))
RETURN IF(HASONEVALUE(Dim_Frequencia_Compras[Faixa]), COALESCE(COUNTROWS(FILTER(ClientesPedidos, [@TotalPedidos] >= Minimo && [@TotalPedidos] <= Maximo)), 0), [Clientes Únicos])
```

O máximo da faixa 4+ deve cobrir todos os pedidos possíveis. A classificação é recalculada sob os filtros atuais. Para Receita por Frequencia, Lucro por Frequencia e Pedidos por Frequencia, usar o mesmo conjunto filtrado de clientes e calcular a medida base com CALCULATE e KEEPFILTERS sobre os IDs da faixa. Margem por Frequencia = lucro da faixa / receita da faixa; ticket = receita / pedidos da faixa; receita por cliente = receita / clientes da faixa; participação = clientes da faixa / clientes únicos do contexto. Não usar medidas gerais sem aplicar a faixa.

## 4. Participações e tooltips

Padrão de referência para participação de cliente:

```dax
Participacao Receita Cliente % =
DIVIDE([Receita Total], CALCULATE([Receita Total], REMOVEFILTERS(Orders[Customer Name])))
```

Preservar ano, categoria, segmento e estado. Para categoria, estado, produto e segmento, remover o filtro da coluna correspondente. Se a intenção for respeitar seleção externa da própria coluna, avaliar ALLSELECTED e testar no visual de origem. Usar Customer ID para distinguir homônimos; o ranking observado usa Customer Name, cuja unicidade precisa ser verificada.

Títulos dinâmicos dos tooltips: SELECTEDVALUE da categoria, estado, produto, subcategoria, segmento, faixa ou cliente, com texto alternativo quando não houver valor único. Classificações de rentabilidade: sinal do lucro agregado; conferir rótulos e regras exatas. Cores de lucro e margem: sinal do valor. Receita mensal atual/anterior: contexto do mês no calendário e deslocamento de um ano; YoY mensal segue a comparação relativa.

## 5. Ressalvas

Clientes únicos por estado não são somáveis; a mesma pessoa pode comprar em estados diferentes. Recorrência não é retenção por coorte. Desconto médio é por linha. Prejuízo acumulado não equivale ao lucro líquido negativo global. Rankings e participações dependem do contexto. Confirmar moeda e tratamento de chaves vazias.

## 6. Inventário a completar com exportação do modelo

Exportar nomes, expressões, formatos e pastas de todas as medidas (por exemplo, via consulta DAX `EVALUATE INFO.VIEW.MEASURES()` se suportada). Conferir auxiliares de ano anterior, YoY texto/cor, títulos, classificações, participações, frequência e medidas mensais. Este documento não certifica cobertura individual de todas as medidas existentes sem essa exportação.
