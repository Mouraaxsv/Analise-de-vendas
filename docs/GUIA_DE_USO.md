# VendaLab na prática

## 1. Comece pelo Guia de uso

Na barra lateral, abra **Guia de uso**. A primeira tabela mostra como registrar um pedido com vários produtos. Clique em **Baixar modelo para preencher**. Abra o CSV em uma planilha. Se os dados aparecerem em uma coluna no Excel, use **Dados → De Texto/CSV**, escolha UTF-8 e selecione ponto e vírgula como delimitador. Para preservar identificadores como 0001, importe a coluna Pedido como texto.

Cada linha registra um produto dentro de uma venda. Repita o pedido e a data nas linhas do mesmo carrinho. Informe a quantidade vendida e o preço de uma unidade. No exemplo, duas unidades de hambúrguer a R$ 20,00 somam R$ 40,00. Salve o arquivo como CSV UTF-8.

## 2. Carregue a base e confira os números

Abra **Visão geral**, selecione **Importar CSV** em **Fonte de dados** e envie o modelo. Escolha **Todo o período** e deixe **Produtos** vazio. Com o modelo original, o painel deve exibir:

| Faturamento | Pedidos | Ticket médio | Unidades vendidas |
| --- | --- | --- | --- |
| R$ 94,00 | 2 | R$ 47,00 | 7 |

O primeiro pedido soma R$ 64,00 e o segundo soma R$ 30,00. As quatro linhas representam dois pedidos, por isso o ticket é R$ 94,00 ÷ 2. Você também pode reproduzir esse exercício selecionando **Pedidos originais**. Se a importação falhar, confira o campo e a linha indicados, corrija o CSV e envie novamente. Consulte as [regras de preenchimento](DADOS.md).

## 3. Explore a Visão geral

Selecione **Demonstração** para ver três meses de vendas fictícias. A troca de base limpa a seleção de produtos e volta aos últimos 30 dias disponíveis. Escolha **Personalizado** para editar as duas datas. Os atalhos usam a última venda da base como referência.

Em **Evolução das vendas**, escolha um indicador e alterne entre dia, semana e mês. Passe o ponteiro sobre o gráfico para consultar os valores. Compare os oito líderes em **Produtos em destaque** e use **O ritmo da semana** para comparar a receita média de cada dia da semana. Dias sem registros entram como zero. As variações nos cartões exigem cobertura dos dois períodos e uma base anterior diferente de zero para o indicador.

## 4. Investigue um produto

Em **Produtos**, consulte a curva ABC para identificar os produtos que concentram a receita. O gráfico de composição mostra até sete produtos individualmente e agrupa os demais. Em **Desempenho por produto**, clique em uma coluna para ordenar por faturamento ou unidades. Consulte o preço médio ponderado e a participação de cada produto.

Para testar o efeito do filtro, volte a **Pedidos originais** e selecione **Cachorro-quente**. Os dois pedidos contêm esse produto. As quatro unidades somam R$ 48,00 e o ticket parcial passa a R$ 24,00. Limpe o filtro antes do próximo passo.

## 5. Localize uma venda no histórico

Em **Histórico de vendas**, digite **hambúrguer** em **Buscar produto ou pedido**. Na base original, a tabela passa de quatro linhas para uma. O total dessa linha é R$ 40,00. Os cartões continuam mostrando R$ 94,00 porque a busca atua só na tabela. Apague a busca para rever os demais itens.

## 6. Escolha o arquivo que responde à sua pergunta

| Quero… | Onde clicar | O que recebo |
| --- | --- | --- |
| Preencher minhas vendas | Guia de uso → Baixar modelo para preencher | Cinco colunas editáveis com exemplos |
| Analisar os itens do período | Exportar vendas, no topo de uma tela de análise | Uma linha por item dos filtros globais, com preço unitário e total |
| Levar somente os itens encontrados | Histórico de vendas → Baixar tabela exibida | As linhas da busca atual, dentro dos filtros globais |
| Comparar produtos | Produtos → Exportar análise de produtos | Uma linha por produto, com unidades, pedidos, faturamento, preço médio, participação, percentual acumulado e classe ABC |

O modelo, as vendas e o histórico podem ser usados em **Importar CSV**. O ranking reúne resultados por produto. Para repetir a análise depois, guarde a base e anote os filtros usados. Os uploads ficam na memória da sessão. Para interpretar os resultados, consulte a [metodologia dos indicadores](METODOLOGIA.md).
