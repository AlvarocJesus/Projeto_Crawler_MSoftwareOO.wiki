| | UCS02-Obter dados da Url |
| ----- | ------- |
| Atores | Internet |
| Sumário | Baixa os dados/arquivos da página na URL.|
| Pré-Condições| O Resolvedor tem uma URL válida para analisar.|
|Pós-Condições | Os dados são baixados com sucesso.|
|Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
|Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. O resolvedor de DNS recebe uma URL.
2. O resolvedor determina e associa o nome do domínio ao endereço de IP.
3. Acessa a URL pelo seu endereço IP.
4. Baixa seus dados/arquivos.

## Fluxo alternativo:
4.1 Não existe dados/arquivos para baixar.

## Fluxo de exceção:
2.1 O domínio não possui um endereço de IP acessível.
