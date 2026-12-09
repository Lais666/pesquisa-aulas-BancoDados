# Spec — Aula 10: Segurança (DCL), migração e projeto final

- Ementa: 2.3 DCL (usuários, GRANT/REVOKE, roles) · 2.5 importação e exportação (gbak, CSV, EXTERNAL TABLE) · projeto final
- Capacidades: (8) segurança de acesso · (13) migração de dados
- Pesquisa: `pesquisa-aulas-BancoDados/aula-10/` (com 20 exercícios e gabarito)
- Slide: `slides-banco-dados/aula-10/index.html`
- Caso: BIBLIOTECA, com os usuários ANA_BIB (bibliotecária), APP_ALUNO (aplicativo) e RELATORIO (BI)

## Roteiro (21 slides)

| # | id | Ideia | Efeito / interação |
|---|---|---|---|
| 1 | capa | Proteger, mudar e entregar | img |
| 2 | tres | As 3 partes da aula | cards |
| 3 | usuarios | CREATE USER e SYSDBA; login × privilégio | código + cards |
| 4 | grant | **Matriz de permissões** | **clicar nas células gera GRANT/REVOKE; testar mostra OK ou “no permission”** |
| 5 | q1 | Usuário sem GRANT | quiz |
| 6 | chaves | Roles = chaveiro | img |
| 7 | roles | CREATE ROLE, GRANT role TO user, -role / DEFAULT | diagrama em passos |
| 8 | detalhes | Colunas, EXECUTE, WITH GRANT OPTION, PUBLIC | cards |
| 9 | q2 | REVOKE na role atinge todos os membros | quiz |
| 10 | mudanca | Migração | img |
| 11 | gbak | Backup e restore | **fluxo .fdb → .fbk → .fdb em passos** |
| 12 | q3 | Copiar o .fdb com o servidor ligado | quiz |
| 13 | csv | **Importando um CSV** | **toggle “cru × tratado”: data, decimal e acento viram INSERTs válidos** |
| 14 | q4 | Data '25/12/2026' | quiz |
| 15 | projeto | Projeto final | img |
| 16 | roteiro | 8 etapas ligadas às aulas 1–9 | linha do tempo em passos |
| 17 | checklist | Rubrica de entrega | **checklist clicável com barra de progresso** |
| 18 | q5 | O primeiro passo antes de migrar | quiz |
| 19 | enigmas | 4 desafios | cards revelam |
| 20 | final | Placar | contador |
| 21 | fim | Fim do curso | digitação |

## Prática (~4h)

1. Criar os usuários e a role `BIBLIOTECARIO`; testar o acesso com e sem a role.
2. Fazer o backup e o restore com gbak.
3. Importar um CSV de livros.
4. Trabalhar no projeto final, que é apresentado em grupo.
