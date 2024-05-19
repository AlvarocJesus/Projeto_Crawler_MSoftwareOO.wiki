| | UCS05 - Extrator de Urls |
| ----- | ------- |
| Atores | Bibliotecário |
| Sumário | O Bibliotecário verifica se o livro que foi alugado por um Aluno está dentro do prazo ou se deve ser aplicado as multas.|
| Pré-Condições| O Aluno deve estar com um livro alugado.|
|Pós-Condições | O aluno será cobrado uma multa.|
|Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
|Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. O Bibliotecário solicita a lista de livros que foram alugados.
2. O Bibliotecário analiza os Alunos que ainda não devolveram o livro alugado.
3. O Bibliotecário associa uma multa ao Aluno.

## Fluxo alternativo:
2.1 Não existem Alunos com o aluguel atrasado.

## Fluxo exceção:
1.1 O sistema não exibe a lista.