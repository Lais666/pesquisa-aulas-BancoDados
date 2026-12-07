# Spec — Aula 09: PSQL — procedures, functions, triggers e eventos

- Ementa: programação no servidor — stored procedures, funções, triggers e eventos
- Capacidades: (13) desenvolver rotinas armazenadas e gatilhos
- Pesquisa: `pesquisa-aulas-BancoDados/aula-09/` (20 exercícios com gabarito)
- Slide: `slides-banco-dados/aula-09/index.html`
- Caso: BIBLIOTECA; LIVRO.ESTOQUE, EMPRESTIMO, tabela de auditoria LOG_EMPRESTIMO

## Roteiro (22 slides)

| # | id | Ideia | Efeito / interação |
|---|---|---|---|
| 1 | capa | O banco que trabalha sozinho | img capa |
| 2 | porque | Por que pôr lógica no banco | cards |
| 3 | setterm | SET TERM no isql | **o `;` de dentro “corta” o bloco; o `^` resolve (passos)** |
| 4 | q1 | Para que serve o SET TERM | quiz |
| 5 | receita | Procedure é uma receita | img |
| 6 | proc | Procedure executável, EXECUTE PROCEDURE, RETURNS | código + cards |
| 7 | selec | Procedure selecionável | **FOR SELECT…DO SUSPEND: cada SUSPEND solta uma linha (botão ▶)** |
| 8 | q2 | O papel do SUSPEND | quiz |
| 9 | psql | Variáveis, IF e WHILE: cálculo de multa | **régua de dias: as linhas executadas acendem e o valor sai ao vivo** |
| 10 | func | CREATE FUNCTION usada no SELECT | código + resultado |
| 11 | q3 | Function × procedure | quiz |
| 12 | alarme | Trigger é um alarme | img |
| 13 | trig | **Laboratório de trigger** | **INSERT/devolver/DELETE: os triggers disparam, mostram OLD/NEW, estoque e log ao vivo; estoque 0 gera EXCEPTION** |
| 14 | ordem | BEFORE × AFTER, POSITION, NEW editável | pipeline em passos |
| 15 | q4 | Corrigir o valor gravado no BEFORE | quiz |
| 16 | excecao | CREATE EXCEPTION e WHEN … DO | código + erro |
| 17 | sino | Eventos | img |
| 18 | evento | POST_EVENT só chega depois do COMMIT | **linha do tempo: clientes recebem o aviso no COMMIT; ROLLBACK cancela** |
| 19 | q5 | Quando o evento chega | quiz |
| 20 | enigmas | 4 desafios | cards revelam |
| 21 | final | Placar | contador |
| 22 | fim | Próxima: segurança (GRANT) e migração | digitação |

## Prática (~4h)

1. A procedure `SP_EMPRESTAR` valida o estoque e registra o empréstimo.
2. A procedure selecionável `SP_ATRASADOS`.
3. A função `FN_MULTA(dias)`.
4. Triggers de estoque e de auditoria.
5. Um evento `NOVO_EMPRESTIMO`.
6. Os 20 exercícios da pesquisa.
