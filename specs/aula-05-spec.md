# Spec — Aula 05: DML e operadores

- Ementa: 2.6 DML — 2.6.1 INSERT · 2.6.2 UPDATE · 2.6.3 DELETE · 2.6.4 SELECT · 2.7 Operadores — aritméticos, relacionais, lógicos, auxiliares
- Capacidades: (10) utilizar linguagem de manipulação de dados (DML)
- Pesquisa: `pesquisa-aulas-BancoDados/aula-05/` (inclui `07-dados-exemplo-biblioteca.sql` e 20 consultas com gabarito)
- Slide: `slides-banco-dados/aula-05/index.html`
- Caso: biblioteca criada na aula 04, agora populada

## Roteiro (24 slides)
| # | id | Ideia | Efeito / interação |
|---|---|---|---|
| 1 | capa | Mexendo nos dados | img capa |
| 2 | crud | CRUD ↔ INSERT/SELECT/UPDATE/DELETE | grade4 |
| 3 | insert | INSERT, RETURNING, INSERT…SELECT, aspas | código + dicas |
| 4 | play | CRUD ao vivo | **botões alteram a tabela; UPDATE sem WHERE; ROLLBACK** |
| 5 | q1 | Aspas simples | quiz |
| 6 | perigo | Esqueceu o WHERE | img + impacto |
| 7 | select | SELECT, AS, DISTINCT, ORDER BY, FIRST/SKIP | código + cards |
| 8 | q2 | FIRST 5 SKIP 10 | quiz |
| 9 | where | WHERE = funil | img |
| 10 | peneira | Operadores como peneiras | img impacto |
| 11 | ops | 4 famílias de operadores, precedência | grade4 |
| 12 | divisao | 7 / 2 = 3 (divisão inteira) | impacto em passos |
| 13 | lab | **Laboratório de WHERE** | **coluna/operador/valor + AND/OR + ORDER BY filtram a tabela ao vivo (com lógica de NULL)** |
| 14 | q3 | LIKE 'O %' | quiz |
| 15 | aux | BETWEEN, IN, LIKE, CONTAINING, STARTING WITH, IS NULL | cards |
| 16 | null | NULL e lógica de três valores | **tabela-verdade clicável** |
| 17 | q4 | = NULL devolve 0 linhas | quiz |
| 18 | enigmas | 6 consultas para a turma resolver | **cards revelam a resposta** |
| 19 | q5 | Precedência AND/OR × IN | quiz |
| 20 | final | Placar + desafio | contador |
| 21 | fim | Próxima: funções e GROUP BY | digitação |

## Prática (~4h)
1. Rodar o script de dados de exemplo.
2. CRUD guiado com `SET AUTODDL`/transação: INSERT → SELECT → UPDATE → ROLLBACK → COMMIT.
3. Lista de 20 consultas com operadores (gabarito na pesquisa).
4. Desafio em duplas: cada um cria 3 enigmas para o outro.
