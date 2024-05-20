| | UCS04 - Armazena HTML Extrair |
| ----- | ------- |
| Atores | Doc FPs |
| Sumário | Verifica se o conteúdo do URL baixado foi de um URL que já havia sido armazenado, eliminando a duplicata em caso positivo.|
| Pré-Condições| Foram-se obtidos dados de algum URL.|
|Pós-Condições | Os dados serão eliminados ou armazenados dependendo dos mesmos estarem duplicados ou não.|
|Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
|Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. Os dados são salvos em cache e analisados para averiguar se o conteúdo do URL já foi armazenado.
2. Caso não seja duplicado, ele será salvo no armazenamento persistente.

## Fluxo Alternativo:
2.1 São encontrados dados duplicados.               
2.2 Os dados são deletados.