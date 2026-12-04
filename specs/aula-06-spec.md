# Spec — Aula 06: Funções nativas e agrupamento

- Ementa: 2.8 Funções nativas — data/hora, matemáticas, string, agregação · 2.9 GROUP BY / HAVING · 2.10 UNION
- Capacidades: (11) utilizar funções nativas e agrupamento em consultas
- Pesquisa: `pesquisa-aulas-BancoDados/aula-06/` (inclui 20 consultas com gabarito)
- Slide: `slides-banco-dados/aula-06/index.html`
- Caso: banco BIBLIOTECA das aulas 04–05 (LIVRO, EMPRESTIMO)

## Roteiro (22 slides)
| # | id | Ideia | Efeito / interação |
|---|---|---|---|
| 1 | capa | Resumindo dados | img capa |
| 2 | caixa | Funções = caixa de ferramentas (4 famílias) | img + grade4 |
| 3 | texto | UPPER, TRIM, SUBSTRING, CHAR_LENGTH, REPLACE, `||` | **máquina de texto: escolhe função, vê entrada → saída** |
| 4 | q1 | `'Ana' || NULL` = NULL | quiz |
| 5 | datas | CURRENT_DATE, EXTRACT, DATEADD, DATEDIFF | código + cards |
| 6 | atraso | Dias de atraso do empréstimo | **calendário: arrasta devolução, DATEDIFF e multa ao vivo** |
| 7 | mat | ROUND, TRUNC, MOD, ABS, CEILING, FLOOR | **régua: valor → resultado de cada função** |
| 8 | q2 | ROUND(2.5) × TRUNC | quiz |
| 9 | null | COALESCE, NULLIF, IIF, CASE | código |
| 10 | agreg | COUNT/SUM/AVG/MIN/MAX | **coluna de números: cada função anima o cálculo; NULL ignorado** |
| 11 | q3 | COUNT(*) × COUNT(col) | quiz |
| 12 | caixas | GROUP BY = separar em caixas | img |
| 13 | grupo | GROUP BY ao vivo | **linhas voam para caixas por EDITORA/ANO; função agregada por caixa** |
| 14 | having | WHERE filtra linhas, HAVING filtra grupos | **pipeline FROM→WHERE→GROUP BY→HAVING→SELECT→ORDER BY** |
| 15 | erro | Coluna fora do GROUP BY | código + erro |
| 16 | q4 | WHERE COUNT(*) > 2 é inválido | quiz |
| 17 | uniao | UNION junta resultados | img |
| 18 | union | UNION × UNION ALL | **duas listas se juntam; toggle remove duplicados** |
| 19 | q5 | Regras do UNION | quiz |
| 20 | desafio | 4 enigmas | cards revelam |
| 21 | final | Placar | contador |
| 22 | fim | Próxima: JOINs | digitação |

## Prática (~4h)
1. Relatório de empréstimos: dias de atraso e multa com DATEDIFF + IIF.
2. Totais por editora/ano com GROUP BY + HAVING.
3. Lista única de contatos (alunos UNION autores).
4. 20 consultas da pesquisa (gabarito).
