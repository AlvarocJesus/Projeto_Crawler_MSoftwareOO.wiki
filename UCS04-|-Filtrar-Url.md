| | UCS04 - Filtrar Url |
| ----- | ------- |
| Atores | Robot Templates |
| Sumário | O filtro de URL recebe o conjunto de links do extrator de links e seleciona os links desejados e descarta os links indesejados.|
| Pré-Condições| Ter uma página salva para extrair.|
| Pós-Condições | Lista filtrada disponível para o URL .|
|Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
|Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:

1. O extrator realiza uma cópia da página e a analisa.
2. O extrator coleta todos os links válidos que encontrar.
3. O extrator os formata para facilitar operações futuras (Deixa todos os caracteres em minúsculo)
4. O filtro recebe o conjunto de Links do extrator e faz uma cópia da lista
5. O filtro aplica o filtro em cima dos links extraídos, selecionando apenas os links terminando em .png
6. Os links selecionados são salvos na nova lista e o resto é descartado.