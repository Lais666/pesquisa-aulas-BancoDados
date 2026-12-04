# Spec — Aula 01: O que é um SGBD + instalando o Firebird

- Ementa: 1.1 Definição · 1.2 Tipos (relacional/não relacional) · 1.3 Características · 1.4 Estrutura (tabela, registro, campo, tipos de dados) · 1.5 Instalação e configuração
- Capacidades: (1) identificar características de BD relacional e não relacional · (2) configurar ambiente · (3) utilizar tipos de dados
- Pesquisa: `pesquisa-aulas-BancoDados/aula-01/`
- Slide: `slides-banco-dados/aula-01/index.html` (motor em `slides-banco-dados/deck/`)

## Roteiro (21 slides)
| # | id | Ideia | Efeito / interação |
|---|---|---|---|
| 1 | capa | O que é um SGBD? | img capa (fênix + cilindro), scramble, terminal |
| 2 | gancho | Quantos bancos você usou hoje? | chips pop em passos |
| 3 | mundo | Tudo vive em um banco | img full + véu claro |
| 4 | caos | Por que não planilha? | lista em passos sobre img |
| 5 | definicao | Dado → Banco → SGBD | fluxo em 3 passos |
| 6 | q1 | Quiz: Firebird é um SGBD | quiz clicável + confete |
| 7 | tipos | Relacional × NoSQL | comparação esquerda/direita |
| 8 | nosql | 4 famílias NoSQL | faixa img + cards em passos |
| 9 | q2 | Quiz: grafo | quiz |
| 10 | acid | ACID + demais características | cards em passos |
| 11 | pix | E se a luz cair no PIX? | impacto + cena em passos (rollback) |
| 12 | q3 | Quiz: isolamento/MVCC | quiz |
| 13 | estrutura | Tabela/Registro/Campo | **tabela interativa** (botões destacam) |
| 14 | tiposfb | Tipos de dados Firebird 5 | grade4 pop + dica |
| 15 | q4 | Quiz: NUMERIC p/ preço | quiz |
| 16 | historia | InterBase → Firebird 5 | linha do tempo |
| 17 | instala | Passos de instalação | lista em passos + img |
| 18 | codigo | CREATE DATABASE / TABLE no isql | código + dicas |
| 19 | q5 | Quiz: porta 3050 | quiz |
| 20 | final | Placar + desafio | contador do placar |
| 21 | fim | Próxima aula | digitação |

## Prática (laboratório, ~4h)
1. Instalar Firebird 5 (SuperServer, serviço), definir senha SYSDBA.
2. Conectar no isql, criar `escola.fdb`, tabela ALUNO; `SHOW TABLES`, `SHOW TABLE ALUNO`.
3. Instalar FlameRobin ou DBeaver e registrar o banco.
4. Desafio: `biblioteca.fdb` + tabela LIVRO com 5 campos e tipos justificados.
