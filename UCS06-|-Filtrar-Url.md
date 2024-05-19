| | UCS06 - Filtrar Url |
| ----- | ------- |
| Atores | Aluno |
| Sumário | Renova o aluguel expandindo seu prazo de expiração.|
| Pré-Condições| Já ter um livro alugado faltando um dia para sua devolução.|
| Pós-Condições | Seu prazo de devolução é postergada.|
|Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
|Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. Um dia antes de sua expiração, o Aluno notifica ao Bibliotecário que ele quer renovar o aluguel.               
2. O Bibliotecário marca no sistema que o aluguel do livro foi renovado.                 
3. O sistema notifica que a renovação ocorreu com sucesso.               

## Fluxo alternativo:
1.1.1 O Aluno quer renovar porém o aluguel já expirou.             
1.1.2 O Bibliotecário renova o aluguel mediante a multa proporcional aos dias atrasados                           

## Fluxo de exceção:
3.1 O sistema não consegue renovar o livro               