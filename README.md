# Fluxo de caixa de um pet shop de bairro

Planilha de controle financeiro com painel interativo em Excel, feita a partir de dois arquivos bagunçados: a exportação do sistema de caixa e a planilha de despesas que o dono preenche à mão. Os dados são fictícios e foram gerados para este portfólio. Nenhuma loja real foi usada.

![Prévia do painel](painel_preview.jpg)

## A pergunta

O dono de um pet shop sabe quanto vende, mas não sabe quanto sobra no fim do mês nem o que mudou de um ano para o outro. Ele queria saber se a loja está crescendo, de onde vem o lucro e onde está perdendo dinheiro.

## Arquivos

- `painel_fluxo_caixa_petshop.xlsx`: painel com 5 tabelas dinâmicas e 5 segmentações (ano, mês, grupo, categoria e forma de pagamento). Os cartões de entradas, saídas, lucro e margem mudam com os filtros. Tem também gráficos de tendência e uma aba que confere os totais. Testado no Excel na Web.
- `Relatorio - Fluxo de caixa jan2025 a nov2026.md`: o que cresceu, o que caiu e desde quando.
- `dados_brutos/`: os dois arquivos antes da limpeza, para comparar com a aba Base do painel.

## Como usar

1. [Baixe o painel](https://github.com/peypey00-lab/fluxo-caixa-petshop/raw/main/painel_fluxo_caixa_petshop.xlsx) e abra no Excel 2010 ou mais novo, ou no Excel da web, que é gratuito.
2. Na aba Painel, clique nos botões de ano, mês, grupo, categoria ou forma de pagamento. Os de forma de pagamento filtram só as tabelas de vendas.
3. Para limpar um filtro, clique no funil no canto dele.

Para conferir, marque 2026 em Ano: o painel mostra R$ 742.914 de entradas e R$ 690.628 de saídas. As cinco linhas da aba Conferencia mostram "OK".

## Limpeza

| Problema nos dados brutos | Quantidade | O que foi feito |
|---|---|---|
| Vendas exportadas duas vezes | 55 | removidas pelo código da venda |
| Vendas canceladas | 168 | removidas |
| Vendas sem valor | 69 | removidas e listadas para conferir com o caixa |
| Forma de pagamento escrita de vários jeitos (PIX, pix, Caderneta) | 1.624 | padronizada em 5 formas |
| Categoria escrita de vários jeitos (RACAO, Banho/Tosa) | 1.910 | padronizada em 4 categorias |
| Linhas de "TOTAL PARCIAL" no meio das despesas | 2 | removidas, senão o total contaria em dobro |
| Despesas lançadas duas vezes | 18 | removidas (mesma data, descrição e valor) |
| Datas como texto (05/01/2025, 5-1-25) | 250 | convertidas para data |
| Valores como texto (R$ 1.234,50) | 181 | convertidos para número |

Cada despesa recebe um grupo e uma categoria por palavra-chave na descrição: "Enel" e "conta de luz" viram Energia e água. Quando aparece uma descrição sem regra, a limpeza para e avisa, em vez de jogar a linha em "Outros".

## Resultado

De janeiro a novembro de 2026 as vendas cresceram 16% sobre o mesmo período de 2025, e o lucro subiu 35%. O banho e tosa mudou de patamar em março de 2026 e explica quase todo o ganho. A ração perdeu margem em junho e julho de 2026, porque o custo subiu antes do preço. Os detalhes estão no relatório.

## Ferramentas

Python (csv e openpyxl) na limpeza. Excel no painel: tabelas dinâmicas, segmentações, SOMASES e gráficos. Feito com apoio de IA (Claude) no código e na revisão.
