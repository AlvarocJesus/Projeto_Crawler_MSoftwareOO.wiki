| | UCS07 - Unificar Url |
| ----- | ------- |
| Atores | URL set |
| Sumário | São verificados a existência de itens duplicados na lista.|
| Pré-Condições| Receber uma lista filtrada do módulo Filtrar URL e possuir um banco de dados.|
|Pós-Condições | Uma nova lista sem duplicatas é encaminhada a fronteira de URL.|
|Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
|Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. O unificador de URL recebe a lista filtrada.
2. O unificador de URL executa cada link dentro da lista e salva no banco cada página que foi aberta.
3. Caso uma página for aberta mais de uma vez, indicando uma repetição, esta instância é descartada.
4. Ao finalizar a lista e descartar todas as duplicatas, a nova lista é enviada para a fronteira de URL.
