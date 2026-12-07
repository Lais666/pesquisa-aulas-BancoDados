# Spec — Aula 07: Associação de tabelas (JOINs)

- Ementa: 2.11 Associação de tabelas — junção no WHERE, CROSS JOIN, INNER JOIN, OUTER JOIN (LEFT, RIGHT, FULL)
- Capacidades: (10) DML · (11) consultas com várias tabelas
- Pesquisa: `pesquisa-aulas-BancoDados/aula-07/` (inclui 20 consultas com gabarito)
- Slide: `slides-banco-dados/aula-07/index.html`
- Caso: BIBLIOTECA — ALUNO, EMPRESTIMO, LIVRO, EDITORA

## Dados de exemplo do slide
ALUNO: 1 Ana, 2 Beto, 3 Carla, 4 Duda · EMPRESTIMO: 101 (mat 1), 102 (mat 1), 103 (mat 3), 104 (mat NULL, balcão)
INNER 3 · LEFT 5 · RIGHT 4 · FULL 6 · CROSS 16

## Roteiro (21 slides)
| # | id | Ideia | Efeito / interação |
|---|---|---|---|
| 1 | capa | Juntando tabelas | img capa |
| 2 | espalhado | Normalizou → dados em várias tabelas | tabelas com chave destacada |
| 3 | cross | Produto cartesiano 4×4 | **grade de 16 pares se monta; destaca os 3 que fazem sentido** |
| 4 | q1 | Tamanho do CROSS | quiz |
| 5 | ponte | INNER = pares | img |
| 6 | inner | Anatomia do INNER JOIN, sintaxe antiga × nova | código em passos |
| 7 | lab | **Laboratório de JOIN** | **botões INNER/LEFT/RIGHT/FULL/CROSS: linhas ligam as tabelas, resultado com NULL ao vivo** |
| 8 | q2 | Linhas do INNER | quiz |
| 9 | solitarios | OUTER guarda quem ficou sem par | img |
| 10 | outer | LEFT / RIGHT / FULL | código + cards |
| 11 | onwhere | Filtro no ON × no WHERE | **toggle mostra o LEFT virando INNER** |
| 12 | q3 | LEFT … WHERE E.ID IS NULL | quiz |
| 13 | multi | 3+ tabelas em cadeia | **diagrama encadeado em passos + código** |
| 14 | contagem | COUNT(*) × COUNT(E.ID) com LEFT JOIN | **toggle mostra 1 × 0** |
| 15 | q4 | COUNT(*) no LEFT | quiz |
| 16 | espelho | Self join | img + código |
| 17 | atalhos | Alias, USING, NATURAL, ambiguidade | cards + erro |
| 18 | q5 | Coluna ambígua | quiz |
| 19 | enigmas | 4 desafios | cards revelam |
| 20 | final | Placar | contador |
| 21 | fim | Próxima: subconsultas, views e transações | digitação |

## Prática (~4h)
1. Relatórios: empréstimos com nome do aluno e título (INNER).
2. Alunos sem empréstimo e livros nunca emprestados (LEFT + IS NULL).
3. Ranking de leitores incluindo zero (LEFT + GROUP BY).
4. 20 consultas da pesquisa (gabarito).
