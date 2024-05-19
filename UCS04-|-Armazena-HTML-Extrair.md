| | UCS04 - Armazena HTML Extrair |
| ----- | ------- |
| Atores | Aluno/Bibliotecário |
| Sumário | O aluno devolve o livro e o bibliotecário confirma a devolução.|
| Pré-Condições| O livro a ser devolvido está com o aluno.|
|Pós-Condições | O bibliotecário tira a associação do livro ao aluno.|
|Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
|Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. O Aluno entrega o livro a ser devolvido ao bibliotecário.
2. O Bibliotecário verifica o estado do livro e se a devolução está dentro do prazo.
3. O Bibliotecário aceita o livro.
4. O Bibliotecário marca no sistema que o livro foi devolvido
5. O sistema fala que o livro foi devolvido com sucesso

## Fluxo alternativo:
2.1 O Bibliotecário vê que o livro foi devolvido fora do prazo, e cobra multas ao Aluno             
2.2 O livro não pertence a biblioteca, sendo recusado sua devolução                  
3.1 O Bibliotecário não aceita o livro pois ele está em péssimo estado.                          

## Fluxo de exceção:
4.1 O Bibliotecário esquece de marcar o livro como devolvido.                                     