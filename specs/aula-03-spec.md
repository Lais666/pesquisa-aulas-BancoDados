# Spec — Aula 03: Modelo lógico, normalização e dicionário de dados

- Ementa: 2.1.1 Dicionário de dados · 2.1.4 Formas normais · (chaves PK/FK, mapeamento DER → tabelas)
- Capacidades: (6) normalizar a estrutura do banco · (7) documentar por meio de dicionário de dados · (5) relacionamentos entre tabelas
- Pesquisa: `pesquisa-aulas-BancoDados/aula-03/`
- Slide: `slides-banco-dados/aula-03/index.html`
- Caso: Biblioteca Escolar (continua da aula 02)

## Roteiro (22 slides)
| # | id | Ideia | Efeito / interação |
|---|---|---|---|
| 1 | capa | Arrumando a bagunça | img capa |
| 2 | planilha | Planilha de empréstimos | **botão “Caçar problemas”** destaca repetição e multivalor |
| 3 | mapear | Regras DER → tabelas | cards em passos |
| 4 | transforma | Entidade vira tabela | retângulo → tabela |
| 5 | q1 | FK no lado N | quiz |
| 6 | chaves | PK, FK, candidata, composta | cards + img |
| 7 | pkfk | Integridade referencial | **clique na FK destaca a PK**; botões DELETE/INSERT simulam erro do Firebird |
| 8 | q2 | Chave candidata / UNIQUE | quiz |
| 9 | anomalias | Inserção, atualização, exclusão | cards |
| 10 | impacto | Cada dado em um só lugar | impacto (Codd) |
| 11 | df | Dependência funcional, parcial, transitiva | lista em passos |
| 12 | escada | **0FN → 1FN → 2FN → 3FN** | **botões transformam as tabelas ao vivo** |
| 13 | q3 | Telefones quebram a 1FN | quiz |
| 14 | q4 | Transitiva editora → cidade | quiz |
| 15 | desnorm | Quando desnormalizar | comparação |
| 16 | dicio | O que é dicionário de dados | img full |
| 17 | dicex | Dicionário da tabela EMPRESTIMO | tabela |
| 18 | meta | COMMENT ON + RDB$RELATION_FIELDS | código |
| 19 | q5 | Anomalia de exclusão | quiz |
| 20 | final | Placar + desafio | contador |
| 21 | fim | Próxima: CREATE TABLE | digitação |

## Prática (~4h)
1. Converter o DER da biblioteca em modelo lógico (papel → brModelo lógico).
2. Normalizar 2 planilhas reais (lanchonete e oficina) até a 3FN, em duplas.
3. Montar o dicionário de dados das 6 tabelas da biblioteca com tipos do Firebird 5.
4. Desafio: lógico + 3FN + dicionário da academia (aula 02).
