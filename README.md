
​📊 <b>Dashboard de Fluxo de Caixa: 
Análise e Metodologia

Este dashboard foi construído a partir de uma base de dados fictícios.

Nos arquivos há um vídeo demonstrativo.





​⚙️ Tratamento e Modelagem dos Dados (DAX):


1 ° Criei uma tabela calendário.

2° Para indicador de Saldo criei uma nova medida somando a coluna "Valor"

    Saldo = SUM(FluxodeCaixa[Valor])

3° Para indicador de Entradas, usei a fórmula Calculate, filtrando por tipo de movimentação:

    Entradas = CALCULATE(SUM(FluxodeCaixa[Valor]),FluxodeCaixa[Movimentação]="Entradas")

4 ° Para indicador de Saídas, usei a fórmula Calculate, filtrando por tipo de movimentação:

    Saidas = -CALCULATE(SUM(FluxodeCaixa[Valor]),FluxodeCaixa[Movimentação]="Saídas")

5 °  Para o indicador de Saldo Inicial usei a fórmula:

    Saldo Inicial = LOOKUPVALUE(
        FluxodeCaixa[Acumulado],
    FluxodeCaixa[Núm. Movimentação],
    MIN(FluxodeCaixa[Núm. Movimentação]))

6 °Para o indicador de Saldo Final usei a fórmula:

    Saldo Final = LOOKUPVALUE
       (FluxodeCaixa[Acumulado],
    FluxodeCaixa[Núm. Movimentação],
    MAX(FluxodeCaixa[Núm. Movimentação]))




    

​🎨 Visualização:

​O dashboard é composto por visuais que facilitam a leitura rápida dos dados:

 Cartões: Exibem os principais indicadores (Saldo, Entradas, Saídas, Saldo Inicial/Final).

 ​Gráficos:

​💡Análise da distribuição das Saídas por Tipo de Despesa.

💡​Tendência da Margem de Lucro.

​💡Evolução do Saldo mensalmente.
​Tabela Tooltip: Detalhe das 11 maiores despesas (em aba separada).

💡​Painel de Filtro: Para interatividade e segmentação dos dados.
