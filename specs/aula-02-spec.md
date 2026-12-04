# Spec — Aula 02: Modelagem conceitual — MER e DER

- Ementa: 2.1 Modelagem · 2.1.2 Modelo Entidade-Relacionamento (MER) · 2.1.3 Diagrama Entidade-Relacionamento (DER)
- Capacidades: (4) elaborar diagramas de modelagem · (5) utilizar relacionamentos entre as tabelas
- Pesquisa: `pesquisa-aulas-BancoDados/aula-02/`
- Slide: `slides-banco-dados/aula-02/index.html`
- Caso do curso: **Biblioteca Escolar** (ALUNO, EMPRESTIMO, LIVRO, AUTOR, EDITORA)

## Roteiro (21 slides)
| # | id | Ideia | Efeito / interação |
|---|---|---|---|
| 1 | capa | Desenhando o banco | img capa (planta → diagrama) |
| 2 | gancho | Casa sem planta? | img planta + resposta em passo |
| 3 | niveis | Conceitual → lógico → físico | fluxo em 3 passos |
| 4 | merder | MER × DER | comparação |
| 5 | q1 | Quiz: o DER é conceitual | quiz |
| 6 | entidade | Retângulo, instância, forte/fraca | SVG desenhado + cards |
| 7 | atributos | Simples, chave, composto, multivalorado, derivado | **DER em Chen montado passo a passo** |
| 8 | q2 | Quiz: multivalorado | quiz |
| 9 | relac | Losango = verbo | SVG ALUNO–realiza–EMPRESTIMO |
| 10 | card | 1:1, 1:N, N:N | **seletor interativo**, linhas animadas |
| 11 | q3 | Quiz: LIVRO–AUTOR N:N | quiz |
| 12 | nn | Todo N:N vira tabela | impacto + entidade associativa |
| 13 | notacoes | Chen × pé de galinha | 2 painéis + legenda de 4 símbolos |
| 14 | q4 | Quiz: pé de galinha = muitos | quiz |
| 15 | cacador | Do texto ao DER | **marcar entidades/atributos/relacionamentos** no texto |
| 16 | der | DER completo da biblioteca | montagem em 5 passos |
| 17 | ferram | brModelo, draw.io, dbdiagram.io | cards |
| 18 | q5 | Quiz: verbos → relacionamentos | quiz |
| 19 | final | Placar + desafio (academia) | contador |
| 20 | fim | Próxima: normalização | digitação |

## Prática (~4h)
1. Em duplas: extrair entidades/atributos/relacionamentos de 2 textos de requisitos (biblioteca e lanchonete).
2. Desenhar no papel → passar para o brModelo.
3. Desafio: DER de uma academia (aluno, plano, instrutor, treino) com cardinalidades.
4. Socioemocional: apresentar o DER para outra dupla e receber 1 sugestão.
