# Plano — UC Banco de Dados (75 h) em 10 aulas · SGBD Firebird

> Spec mestre. Cada aula ≈ 7h30 (teoria com slides + quizzes + prática no Firebird).
> Ferramentas: **Firebird 5.0** (servidor), **FlameRobin** / **DBeaver** (cliente gráfico), **isql** (linha de comando).
> Base de exemplo única para o curso inteiro: **Biblioteca Escolar** (LIVRO, AUTOR, ALUNO, EMPRESTIMO…) — evolui aula a aula.

## Mapa de cobertura

| Aula | Tema | Conhecimentos (ementa) | Capacidades técnicas |
|---|---|---|---|
| 01 | O que é um SGBD + instalando o Firebird | 1.1, 1.2 (relacional/não relacional), 1.3, 1.4 (tabela, registro, campo, tipos), 1.5 | 1, 2, 3 |
| 02 | Modelagem conceitual: MER e DER | 2.1, 2.1.2, 2.1.3 (entidade, atributo, relacionamento, cardinalidade) | 4, 5 |
| 03 | Modelo lógico, normalização e dicionário de dados | 2.1.1, 2.1.4 (1FN, 2FN, 3FN), chaves PK/FK | 6, 7 |
| 04 | DDL no Firebird | 2.2, 2.4.1–2.4.8 (CREATE/DROP DATABASE, CONNECT/USE, CREATE/ALTER/DROP TABLE, CREATE/DROP INDEX), constraints, GENERATOR/IDENTITY | 9 |
| 05 | DML e operadores | 2.6.1–2.6.4 (INSERT, UPDATE, DELETE, SELECT), 2.7 (aritméticos, relacionais, lógicos, auxiliares: LIKE, BETWEEN, IN, IS NULL) | 10 |
| 06 | Funções nativas e agrupamento | 2.8 (data/hora, matemáticas, string, agregação), 2.9 GROUP BY/HAVING, 2.10 UNION | 11 |
| 07 | Associação de tabelas (JOINs) | 2.11 (WHERE, CROSS, INNER, OUTER, LEFT, RIGHT) | 10, 11 |
| 08 | Subconsultas, VIEW e transações | 2.12 (IN/NOT IN, ALL/ANY, EXISTS), 2.14 VIEW, 2.13 TCL (COMMIT, ROLLBACK, SAVEPOINT) | 10, 12 |
| 09 | Programação no banco (PSQL) | 2.15 STORED PROCEDURE, functions, triggers, eventos (POST_EVENT) | 12 |
| 10 | Segurança, migração e projeto final | 2.3 DCL (GRANT/REVOKE, usuários, roles), 2.5 import/export (gbak, CSV, EXTERNAL TABLE), apresentação do projeto | 8, 13 |

## Capacidades socioemocionais (transversais)
- **Autogestão**: checklists de entrega por aula; projeto em etapas.
- **Pensamento analítico**: desafios de modelagem e "debug de consultas".
- **Inteligência emocional**: trabalho em duplas, feedback entre pares.
- **Autonomia**: missão extra ao fim de cada aula (pesquisa/prática sozinho).

## Formato padrão de cada aula (spec de slide)
1. Capa animada + gancho (pergunta/impacto).
2. "Onde isso aparece no mundo real" (cena/imagem).
3. Blocos de conteúdo — **cada bloco termina com um QUIZ interativo** (clique → feedback ✓/✗ + explicação).
4. Demo no Firebird (código com realce).
5. Desafio prático + missão autônoma.
6. Quiz final (placar) + encerramento.

## Estrutura de pastas
- `specs/` — este plano + spec detalhada por aula.
- `pesquisa-aulas-BancoDados/aula-NN/` — pesquisas e materiais (vira repositório público).
- `slides-banco-dados/aula-NN/` — slides (repositório público + GitHub Pages). Motor em `slides-banco-dados/deck/`.

## Status
| Aula | Spec | Pesquisa | Slide | Publicado |
|---|---|---|---|---|
| 01 | ✅ | ✅ | ✅ | ✅ https://lais666.github.io/slides-banco-dados/aula-01/ |
| 02 | ✅ | ✅ | ✅ | ✅ https://lais666.github.io/slides-banco-dados/aula-02/ |
| 03 | ✅ | ✅ | ✅ | ✅ https://lais666.github.io/slides-banco-dados/aula-03/ |
| 04 | ✅ | ✅ | ✅ | ✅ https://lais666.github.io/slides-banco-dados/aula-04/ |
| 05 | ✅ | ✅ | ✅ | ✅ https://lais666.github.io/slides-banco-dados/aula-05/ |
| 06 | ✅ | ✅ | ✅ | ✅ https://lais666.github.io/slides-banco-dados/aula-06/ |
| 07 | ✅ | ✅ | ✅ | ✅ https://lais666.github.io/slides-banco-dados/aula-07/ |
| 08 | ✅ | ✅ | ✅ | ✅ https://lais666.github.io/slides-banco-dados/aula-08/ |
| 09 | ✅ | ✅ | ✅ | ✅ https://lais666.github.io/slides-banco-dados/aula-09/ |
| 10 | ✅ | ✅ | ✅ | ✅ https://lais666.github.io/slides-banco-dados/aula-10/ |
