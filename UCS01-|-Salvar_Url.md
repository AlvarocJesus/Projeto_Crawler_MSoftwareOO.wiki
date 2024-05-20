| | UCS01-Salvar_Url |
| ----- | ------- |
| Atores | Usuário |
| Sumário | Pode salvar um "URL inicial", permitindo que o Crawler salve outros URLs de forma recursiva na fronteira de URL.|
| Pré-Condições| Uma página web válida é escolhida.|
|Pós-Condições | O link para o URL inicial é salvo e o crawler busca URLs similares para salvar.|
|Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
|Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. O usuário salva o URL inicial.
2. O crawler busca por novos URLs indexados dentro do URL inicial.
3. O crawler salva os URLs válidos encontrados.
4. O crawler busca dentro dos URLs indexados no site em que está por URLs válidos.

## Fluxo alternativo:
2.1 O URL inicial não possui URLs indexados.                        
2.2 O crawler para sua busca.

3.1 O crawler não encontra URLs válidos.        
3.2 O crawler para sua busca.

4.1 O crawler chega em uma página onde não possui mais URLs indexados.        
4.2 O crawler salva o URL da pagina onde se encontra e para sua busca.