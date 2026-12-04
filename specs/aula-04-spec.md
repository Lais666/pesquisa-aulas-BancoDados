# Spec — Aula 04: DDL no Firebird

- Ementa: 2.2 SQL · 2.4 DDL — 2.4.1 CREATE DATABASE · 2.4.2 DROP DATABASE · 2.4.3 USE (no Firebird: CONNECT/alias) · 2.4.4 CREATE TABLE · 2.4.5 ALTER TABLE · 2.4.6 DROP TABLE · 2.4.7 CREATE INDEX · 2.4.8 DROP INDEX
- Capacidades: (9) utilizar DDL · (2) configurar o ambiente · (3) tipos de dados
- Pesquisa: `pesquisa-aulas-BancoDados/aula-04/` (inclui `08-script-biblioteca.sql`)
- Slide: `slides-banco-dados/aula-04/index.html`
- Caso: Biblioteca Escolar normalizada (aula 03) vira banco real

## Roteiro (24 slides)
| # | id | Ideia | Efeito / interação |
|---|---|---|---|
| 1 | capa | Construindo o banco | img capa (guindaste) |
| 2 | gancho | Da planta à obra | img + passo |
| 3 | familia | DDL, DML, DCL, TCL | grade4 com destaque DDL |
| 4 | criabanco | CREATE/CONNECT/DROP DATABASE, alias | código + dicas |
| 5 | q1 | USE → CONNECT | quiz |
| 6 | anatomia | Partes do CREATE TABLE | **código realça cada parte a cada passo** |
| 7 | montador | Monte o CREATE TABLE | **chips ligam IDENTITY/PK/NOT NULL/UNIQUE/CHECK/DEFAULT/FK** |
| 8 | constraints | 6 tipos de constraint | cards + img cadeado |
| 9 | guarda | Tente burlar o banco | **INSERTs inválidos → mensagens reais do Firebird** |
| 10 | q2 | CHECK | quiz |
| 11 | ondelete | NO ACTION × CASCADE × SET NULL | **tabelas reagem ao DELETE** |
| 12 | identity | IDENTITY e SEQUENCE | código |
| 13 | q3 | IDENTITY gera ID | quiz |
| 14 | alter | ADD / TYPE / TO / DROP / CONSTRAINT | **abas trocam o exemplo** |
| 15 | drop | DROP não tem Ctrl+Z | impacto + DDL transacional |
| 16 | q4 | Ordem de criação pai→filha | quiz |
| 17 | indice | Índice = sumário | img |
| 18 | corrida | Sem índice × com índice | **animação de busca sequencial × binária** |
| 19 | criaindice | CREATE/ALTER/DROP INDEX | código + quando usar |
| 20 | isql | Sessão no isql | **terminal passo a passo** |
| 21 | q5 | COMMIT | quiz |
| 22 | final | Placar + desafio | contador |
| 23 | fim | Próxima: DML | digitação |

## Prática (~4h)
1. Criar `biblioteca.fdb` + alias em databases.conf.
2. Rodar o script da biblioteca (7 tabelas) por partes no isql, conferindo com SHOW TABLE.
3. Provocar cada erro de constraint de propósito e ler a mensagem.
4. ALTER TABLE: adicionar telefone, renomear coluna, criar CHECK depois.
5. Desafio: script completo da academia (aula 02/03) rodando via `INPUT`.
