# Spec — Aula 08: Subconsultas, VIEWs e transações (TCL)

- Ementa: 2.12 Subconsultas · 2.13 Visões (VIEW) · 2.14 Controle de transações (TCL): COMMIT, ROLLBACK, SAVEPOINT, isolamento
- Capacidades: (11) consultas avançadas · (12) controle de transações
- Pesquisa: `pesquisa-aulas-BancoDados/aula-08/` (inclui 20 exercícios com gabarito)
- Slide: `slides-banco-dados/aula-08/index.html`
- Caso: BIBLIOTECA. ALUNO, EMPRESTIMO e LIVRO, com os mesmos dados de exemplo da aula 07

## Dados de exemplo do slide

- ALUNO: 1 Ana, 2 Beto, 3 Carla, 4 Duda.
- EMPRESTIMO.MATRICULA: 1, 1, 3, NULL.
- Resultados:
  - `IN`: Ana, Carla.
  - `NOT IN`: **0 linhas**, por causa do NULL.
  - `NOT EXISTS`: Beto, Duda.
  - Contagem correlacionada: Ana 2, Beto 0, Carla 1, Duda 0.
- CONTA (transações): Ana 500, Beto 200.

## Roteiro (21 slides)

| # | id | Ideia | Efeito / interação |
|---|---|---|---|
| 1 | capa | Consultas dentro de consultas | img capa |
| 2 | pergunta | “Quem pegou mais que a média?” precisa de 2 passos | **a subconsulta resolve primeiro e vira um valor (passos)** |
| 3 | onde | Onde a subconsulta pode ficar: WHERE, SELECT, FROM, HAVING; escalar × lista × tabela | cards + código |
| 4 | q1 | `=` com uma subconsulta que devolve várias linhas | quiz (erro *multiple rows in singleton select*) |
| 5 | inex | IN × NOT IN × EXISTS × NOT EXISTS | **toggle: resultado ao vivo; NOT IN com NULL devolve 0 linhas** |
| 6 | correl | Subconsulta correlacionada | **varredura linha a linha: a subconsulta roda para cada aluno** |
| 7 | q2 | NOT IN com NULL na lista | quiz |
| 8 | cte | Tabela derivada × CTE (WITH) e WITH RECURSIVE | código lado a lado |
| 9 | janela | VIEW = janela | img |
| 10 | view | CREATE VIEW, CREATE OR ALTER VIEW | **toggle tabela base × o que a view mostra** |
| 11 | check | View atualizável e WITH CHECK OPTION | **botão de INSERT aceito/recusado** |
| 12 | q3 | View guarda a consulta, não os dados | quiz |
| 13 | cofre | Transação = tudo ou nada | img |
| 14 | tcl | **Simulador**: UPDATE, SAVEPOINT, ROLLBACK TO, ROLLBACK, COMMIT | **saldos e log ao vivo** |
| 15 | q4 | Efeito do ROLLBACK TO SAVEPOINT | quiz |
| 16 | fotografia | MVCC: cada transação vê sua “foto” | img |
| 17 | isola | SNAPSHOT × READ COMMITTED | **linha do tempo de 2 sessões em passos, toggle do nível** |
| 18 | q5 | SNAPSHOT vê o COMMIT de outra sessão? | quiz |
| 19 | enigmas | 4 desafios | cards revelam |
| 20 | final | Placar | contador |
| 21 | fim | Próxima: procedures, functions e triggers | digitação |

## Prática (~4h)

1. Subconsultas: acima da média, NOT EXISTS, correlacionadas.
2. Criar as views `VW_EMPRESTIMOS_ABERTOS` e `VW_RANKING_LEITORES`.
3. Duas janelas do isql: testar COMMIT, ROLLBACK e SAVEPOINT e observar o isolamento.
4. Os 20 exercícios da pesquisa (com gabarito).
