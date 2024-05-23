| | UCS04 - Filtrar Url |
| ----- | ------- |
| Atores | Robot Templates |
| Sumário | O filtro de URL recebe o conjunto de links do extrator de links e seleciona os links desejados e descarta os links indesejados.|
| Pré-Condições| receber a lista de links coletados pelo extrator de URL.|
| Pós-Condições | Lista filtrada disponível para o URL .|
|Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
|Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. O filtro recebe o conjunto de Links do extrator e faz uma cópia da lista
2. O filtro aplica o filtro em cima dos links extraídos, selecionando apenas os links terminando em .png
3. Os links selecionados são salvos na nova lista e o resto é descartado