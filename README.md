# Dashboard de Vendas — Hashtag Eletro (Power BI)

Dashboard interativo de vendas e devoluções de uma rede de varejo de eletrônicos, com dados de janeiro de 2020 a junho de 2022. Projeto realizado durante o curso **Power BI Impressionador**, da Hashtag Treinamentos, com dados fictícios fornecidos pelo curso.

## Problema de negócio
A diretoria precisa acompanhar o desempenho de vendas e entender onde a empresa perde faturamento com devoluções. O dashboard responde:
- Quanto a empresa fatura, lucra e vende, e como isso se compara ao ano anterior?
- Quais continentes, países, marcas e produtos concentram as vendas?
- Qual o peso das lojas físicas e do canal online?
- Quanto faturamento se perde com devoluções, e por quê?

## Páginas do dashboard

| Página | O que mostra |
|---|---|
| **Capa** | Entrada do dashboard, com botão de navegação |
| **Geral** | KPIs (faturamento, lucro, vendas e margem), faturamento atual vs. ano anterior por mês, vendas por tipo de loja, faturamento por produto e tabela por continente |
| **Análises** | Árvore de decomposição por marca, tipo de produto e produto; filtros por país, continente e período; textos automáticos com melhor produto e melhor loja |
| **Devoluções** | Faturamento perdido, quantidade e % de devoluções, evolução mensal, mapa por continente e taxa por marca |
| **Tooltips** | Dicas de ferramenta personalizadas para vendas e devoluções |

*(Inclua aqui os prints das 4 páginas, na pasta `prints/`.)*

## Principais números

| Indicador | Valor |
|---|---|
| Faturamento total | 15.226.080,56 |
| Lucro total | 9.842.627,60 |
| Margem de lucro | 64,64% |
| Total de vendas (unidades) | 84.174 |
| Devoluções | 1.828 (2,17% das vendas) |
| Faturamento perdido com devoluções | 433.032,87 (2,84%) |

## Insights
- **Concentração geográfica:** a América do Norte responde por cerca de 61% do faturamento. Só os Estados Unidos têm perto de 59%.
- **Mix de produtos:** notebooks (cerca de 49%) e celulares (cerca de 29%) somam aproximadamente 78% do faturamento.
- **Marca líder:** a Apple tem cerca de 29% do faturamento.
- **Canal:** as lojas físicas representam 83% das vendas e o online 17%.
- **Devoluções:** cerca de 88% têm como motivo "produto com defeito". Isso indica um problema de qualidade, e não só de atendimento.
- **Marca com maior taxa de devolução:** Vaio, com 8,33% (marca com volume pequeno, então a leitura exige cuidado).
- **Produto mais vendido:** Mouse sem fio MO251 (4.809 unidades, 9,48% das vendas).

## Bases de dados
Todas em Excel (pasta `dados/`):

| Arquivo | Conteúdo |
|---|---|
| Base Vendas 2020, 2021 e 2022 | Vendas por pedido, produto, loja e cliente |
| Base Devoluções | Devoluções, motivo e produto |
| Cadastro Produtos | Nome, marca, tipo, preço e custo |
| Cadastro Lojas e Cadastro Localidades | Tipo da loja, país e continente |
| Cadastro Clientes | Dados dos clientes |
| Imagens e Acessos Relatório | Apoio visual e controle de acessos |

## O que foi feito no Power BI
- **Power Query:** importação das bases, junção das três tabelas de vendas, ajuste de tipos e limpeza.
- **Modelagem:** relacionamento entre as tabelas de fatos (vendas e devoluções) e as de cadastro.
- **DAX:** medidas de faturamento, lucro, margem, comparativo com o ano anterior, devoluções e percentuais.
- **Visualização e navegação:** capa, bookmarks, botões de página, tooltips personalizados, árvore de decomposição, mapa, segmentação de dados e texto dinâmico.

## Observações
- Os dados são fictícios, do curso, e a base de 2022 vai só até 30/06/2022. Por isso, compare 2022 com 2021 como semestre contra ano completo.
- Alguns visuais exigem visuais personalizados do Power BI, que já estão salvos no arquivo `.pbix`.

## Como abrir
1. Baixe o arquivo `Hashtag Eletro - Dashboards.pbix`.
2. Abra no **Power BI Desktop** (gratuito, só para Windows).
3. Se pedir, atualize o caminho das bases na pasta `dados/`.

## Autor
Antonny Silva Cruz — [LinkedIn](https://linkedin.com/in/antonny-silva-cruz/) | [GitHub](https://github.com/AntonnySC7)
