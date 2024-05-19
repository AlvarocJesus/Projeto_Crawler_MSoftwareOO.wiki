| | UCS07 - Unificar Url |
| ----- | ------- |
| Atores | Aluno |
| Sumário | Aluno paga uma multa devido a um atraso de devolução de livro.|
| Pré-Condições| Aluno possuir um livro alugado e não o ter devolvido dentro do prazo.|
|Pós-Condições | O livro é devolvido e a multa é paga.|
|Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
|Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. O Aluno apresenta o livro de aluguel atrasado ao Bibliotecário
2. O Bibliotecário confirma a devolução do livro atrasado e gera uma multa proporcional ao dias atrasados.
3. O Sistema disponibiliza um método de pagamento com a instituição bancária para o Aluno pagar a multa.
4. O Aluno paga a multa.

## Fluxo exceção:
1.1 O Aluno não devolve o livro.               
4.1 O Aluno não paga a multa.