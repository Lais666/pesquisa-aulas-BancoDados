# Aula 10 — Projeto integrador BIBLIOTECA

**Proposta didática autoral**, Firebird 5.0, Dialect 3. Integra as aulas anteriores. Não é uma especificação de produção nem um sistema entregue pronto. Sintaxe de referência e limitações da pesquisa: [fontes.md](fontes.md).

## 1. Problema e critério de conclusão

Construir um banco que cadastre acervo e alunos, registre empréstimos/devoluções, produza relatórios e permita recuperar os dados em outro banco. O projeto só está concluído quando outra pessoa consegue reconstruir o ambiente a partir dos entregáveis, operar com usuário comum e restaurar o backup.

Adote o esquema da preparação da [aula 09](../aula-09/07-exercicios-com-gabarito.md): EDITORA, LIVRO, ALUNO e EMPRESTIMO. Se preferir o esquema mais antigo da aula 05, entregue um mapa de renomeação e adapte todos os scripts; não misture ID com ID_LIVRO.

## 2. Modelar antes de programar

Registrar pelo menos estas regras:

- Cada livro pode ter uma editora; cada empréstimo pertence a um aluno e livro.
- ESTOQUE representa saldo disponível, não total histórico de exemplares.
- Data prevista não antecede o empréstimo; devolução não antecede o empréstimo.
- Uma devolução só repõe estoque uma vez.
- Empréstimos sem saldo devem falhar inclusive sob concorrência.
- Preço não pode ser negativo; decidir se desconhecido é NULL ou proibido.
- Aluno do negócio não equivale necessariamente a usuário autenticado no Firebird.

Entregar MER, cardinalidades e dicionário de dados. Como extensão, modelar AUTOR e LIVRO_AUTOR para relação N:N. Para controle físico real de cada cópia, acrescentar EXEMPLAR: um único saldo em LIVRO não identifica qual exemplar foi emprestado.

## 3. Normalizar e justificar

Apresente uma tabela inicial problemática e mostre a passagem por 1FN, 2FN e 3FN:

1. Remover listas de autores dentro de um único campo.
2. Separar entidades e relações N:N; analisar dependências em chaves compostas.
3. Retirar NOME_EDITORA de LIVRO e armazená-lo em EDITORA, evitando dependência transitiva.
4. Explicar a diferença entre dado derivável e saldo mantido por regra transacional.

Não basta afirmar “está na 3FN”: mostre chaves candidatas e dependências funcionais. A modelagem é decisão autoral; o [DDL de tabelas](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html) determina como expressá-la no Firebird.

## 4. Sequência de implementação e entregas

| Etapa | Entrega verificável |
|---|---|
| Modelo | MER, modelo relacional e regras |
| DDL | Script de banco, tabelas, PK/FK, UNIQUE e CHECK |
| Carga | Dados fictícios com pais antes dos filhos |
| Consultas | Dez consultas documentadas com pergunta e resultado esperado |
| Views | Duas views com finalidade e acesso restrito |
| PSQL | Procedure de empréstimo, procedure de devolução e rotina de relatório |
| Triggers | Validação/auditoria sem duplicar baixa de estoque |
| Segurança | Matriz, scripts de grants e testes com usuários comuns |
| Recuperação | Backup, restore em outro caminho e validação |
| Demonstração | Roteiro reproduzível e registro de limitações |

Organização sugerida: scripts numerados de criação, carga, views, rotinas, triggers, segurança e verificações; documento operacional com comandos de backup. Nunca incluir senha real. Os scripts de criação devem informar se exigem banco vazio ou se podem ser reaplicados.

## 5. Carga e consultas

Carga mínima proposta: 3 editoras, 5 alunos, 10 livros, 8 empréstimos, ao menos uma editora sem livro, um livro sem editora e empréstimos abertos/devolvidos. Incluir acentos, valores zero e situações de rejeição. Separar carga válida de testes que devem falhar.

Perguntas para as dez consultas:

1. Quais livros estão disponíveis?
2. Quantos livros há por editora, incluindo editoras vazias?
3. Quais empréstimos estão abertos?
4. Quais estão atrasados em uma data de referência fixa?
5. Quantos empréstimos cada aluno fez, inclusive os que não fizeram nenhum?
6. Quais alunos têm mais de um empréstimo aberto?
7. Quais livros nunca foram emprestados?
8. Quais são os três livros mais emprestados, com critério de desempate?
9. Qual é o valor disponível de estoque por editora?
10. Quais devoluções ocorreram fora do prazo?

Use uma data explícita nos testes para não envelhecer o gabarito. Ordene resultados quando a comparação depender de ordem.

## 6. Views e módulos de negócio

Proponha V_CATALOGO, com dados públicos do acervo, e V_EMPRESTIMOS_ABERTOS, para atendimento. Para cada uma, descreva as colunas e quem recebe SELECT.

Na procedure de empréstimo:

- Receber aluno, livro, prazo e novo identificador conforme a estratégia de chave.
- Validar parâmetros e existência de vínculos.
- Fazer baixa condicionada de estoque, verificando se a operação afetou a linha.
- Inserir o empréstimo na mesma transação.
- Deixar COMMIT/ROLLBACK com o chamador.

Na devolução, condicionar a alteração a DT_DEVOLUCAO IS NULL e repor o saldo somente se a linha foi efetivamente alterada. Evitar a dupla execução. Não implementar o mesmo efeito simultaneamente em procedure e trigger.

Na auditoria, registrar valores anterior/novo e usuário. Explicar que auditoria na mesma transação desaparece com rollback; sequence pode deixar lacunas. Documentar SQL SECURITY e grants aos módulos. Fontes de construção: [procedures](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-procedure.html), [triggers](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-trigger.html) e [SQL Security](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-sql-security.html).

## 7. Matriz de permissões proposta

| Perfil | Permitido | Teste que deve falhar |
|---|---|---|
| Consulta | SELECT na view de catálogo | UPDATE direto de LIVRO |
| Atendimento | SELECT em views operacionais e EXECUTE nas rotinas | DELETE arbitrário de histórico |
| Manutenção de acervo | Atualizar colunas autorizadas | Alterar usuários ou DROP TABLE |
| Operador de backup | Backup com role dedicada, validada na instalação | DML de aplicação fora do perfil |
| Administrador | Provisionamento e manutenção | Não é conta de execução cotidiana |

Não atribuir PUBLIC a dados pessoais ou delegação ampla. Entregar teste de negação para cada perfil, executado em conexão comum, sem SYSDBA. Avaliar caminhos alternativos por grants diretos, default roles e herança. Fonte: [GRANT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-granting.html).

## 8. Plano de verificação

| Caso | Evidência esperada |
|---|---|
| Empréstimo válido | Uma linha e uma unidade a menos |
| Sem saldo | Erro e nenhuma alteração parcial |
| Duas sessões no último exemplar | Apenas uma consegue efetivar a baixa |
| Devolução repetida | Saldo não sobe novamente |
| Data inválida | Rejeição por regra documentada |
| Rollback | Empréstimo e auditoria internos desfeitos |
| Usuário consulta | View funciona; alteração é negada |
| Importação com acento | Texto idêntico após ida e volta |
| Restore | Contagens, regras e acesso funcionam no banco restaurado |

**[A EXECUTAR PELO GRUPO]** Esta tabela é um plano, não uma declaração de testes já aprovados. Registrar resultados efetivos, versão e mensagens de erro.

## 9. Backup e apresentação

Produzir .fbk com gbak -b e restaurar com -c em nome diferente. Executar gfix -validate -full -no_update no banco restaurado isolado; depois conferir dados, rotinas e grants. Definir como as contas serão provisionadas no servidor de destino. Roteiro detalhado: [03-backup-gbak.md](03-backup-gbak.md).

Demonstração proposta, 15 minutos: modelo (2), fluxo de empréstimo/devolução (4), consultas (3), permissões (2), recuperação (3), limitações (1).

## 10. Rubrica sugerida: 100 pontos

| Critério | Pontos |
|---|---:|
| Modelagem, dependências e normalização justificadas | 20 |
| DDL, constraints e carga reproduzível | 15 |
| Consultas e views corretas | 15 |
| Procedures/triggers e consistência transacional | 20 |
| Privilégios mínimos e testes negativos | 10 |
| Backup restaurado e validado | 15 |
| Documentação e demonstração reproduzível | 5 |

Uma falha deve ser descrita, com evidência e plano de correção; não marcar como “confirmado” um comando que não foi executado.

