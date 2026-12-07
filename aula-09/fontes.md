# Aula 09 — Fontes, verificação e limites

Pesquisa na web em **07/12/2026**, para **Firebird 5.0 / SQL Dialect 3**. A referência integral consultada se identifica como **versão 1.3, 10 June 2026**; isso é a edição do manual, não a versão de manutenção do servidor.

## Leitura e navegação

1. [PSQL básico](01-psql-basico.md)
2. [Procedures](02-procedures.md)
3. [Functions](03-functions.md)
4. [Triggers](04-triggers.md)
5. [Eventos](05-eventos.md)
6. [Erros e pegadinhas](06-erros-e-pegadinhas.md)
7. [20 exercícios com gabarito e preparação BIBLIOTECA](07-exercicios-com-gabarito.md)

## Método

A pesquisa priorizou **fontes primárias do projeto Firebird**: referência da versão 5, manual oficial do isql, notas de versão 3 e guia oficial de UDR. Foram lidas gramáticas, restrições e notas de comportamento; materiais de versões anteriores não substituem a gramática da versão 5. As notas 3 foram usadas para confirmar a introdução das funções PSQL.

As tabelas abaixo identificam os documentos e as seções que sustentam cada assunto. Os exemplos SQL, decisões sobre estoque, carga de dados e gabaritos são **autorais**, construídos a partir dessas regras. Não foram copiados os exemplos de negócios da documentação.

## Referência principal

**F0 — Firebird 5.0 Language Reference**, edição HTML integral.

- URL: https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html
- PDF oficial: https://www.firebirdsql.org/file/documentation/pdf/en/refdocs/fblangref50/firebird-50-language-reference.pdf
- Uso: versão/escopo e consulta cruzada dos capítulos 5, 6, 7, 8, 12 e 13.

As páginas segmentadas abaixo pertencem à mesma referência oficial. Links com fragmento identificam seções; se o navegador não posicionar corretamente, procure pelo título no documento.

## Fontes por assunto

| ID | Documento/seção | Confirmação utilizada |
|---|---|---|
| F1 | PSQL, §7.1 e estrutura do módulo | AS/declarations/BEGIN/END, transação chamadora, SET TERM |
| F2 | Firebird's isql Interactive SQL Utility, Terminator Character e SET TERM | Terminador do cliente versus terminadores PSQL |
| F3 | Writing the Body Code, §§7.7.1/3/7/8/9/14/16/22/23 | Atribuição, variáveis, blocos, IF, WHILE, SUSPEND, FOR SELECT, POST_EVENT, RETURN |
| F4 | EXECUTE BLOCK, §6.8 | Bloco anônimo, entradas = ?, saídas por SUSPEND, limitação do isql para binding |
| F5 | PROCEDURE, §5.8 | CREATE/CREATE OR ALTER, parâmetros, RETURNS |
| F6 | EXECUTE PROCEDURE, §6.7 | Chamada, saída única, RETURNING_VALUES em PSQL |
| F7 | FUNCTION, §5.9 | CREATE FUNCTION, tipo de retorno, DETERMINISTIC e invariante |
| F8 | EXTERNAL FUNCTION, §5.10 | UDF legada, depreciação e distinção de UDR |
| F9 | Trapping and Handling Errors, §7.8; POST_EVENT, §7.7.22 | EXCEPTION, USING, WHEN, relançamento, ressalva de rollback; envio de evento no commit |
| F10 | TRIGGER, §5.7 | DML, banco e DDL, POSITION, fases, ativação, privilégios, DDL_TRIGGER |
| F11 | NEW, §12.13 | Nova versão, escrita em BEFORE e somente leitura em AFTER |
| F12 | OLD, §12.15 | Versão anterior e somente leitura |
| F13 | INSERTING/UPDATING/DELETING; predicados de comparação | Identificação da operação e IS DISTINCT FROM |
| F14 | Firebird 3.0 Release Notes, PSQL Stored Functions | Introdução das funções escalares PSQL no Firebird 3 |
| F15 | Writing Firebird UDRs in Pascal, Introdução e anúncios de UDR | External Engine, funções/procedures/triggers externas, integração por engine |
| F16 | Mathematical Functions e Date and Time Functions | ROUND, DATEDIFF e tipos/argumentos |
| F17 | UPDATE, §6.3; variável ROW_COUNT | UPDATE condicionado, alias, RETURNING ... INTO singleton em PSQL |
| F18 | Transaction Control, capítulo 13 | Commit/rollback externos, isolamento e visibilidade |

### URLs F1–F6

- **F1:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-psql.html
- **F2:** https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html
- **F3:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-psql-coding.html
- **F4:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-execblock.html
- **F5:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-procedure.html
- **F6:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-execproc.html

### URLs F7–F13

- **F7:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-function.html
- **F8:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-extfunc.html
- **F9 — erros:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-psql-handleexceptions.html
- **F9 — eventos:** https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-psql-postevent
- **F10:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-trigger.html
- **F11:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-contextvars-new.html
- **F12:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-contextvars-old.html
- **F13 — variáveis:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-contextvars-updating.html e https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-contextvars-deleting.html
- **F13 — comparação com NULL:** https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-commons-isdistinct

### URLs F14–F18

- **F14:** https://firebirdsql.org/file/documentation/release_notes/html/en/3_0/rlsnotes30.html — seção “PSQL Stored Functions”.
- **F15:** https://firebirdsql.org/file/documentation/html/en/firebirddocs/udr-pascal/udr-pascal.html — Denis Simonov e Martin Köditz, versão 1.0.0, 22/09/2023.
- **F16 — matemática:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-math.html
- **F16 — datas:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-datetime.html
- **F17 — UPDATE:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-update.html
- **F17 — ROW_COUNT:** https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html — procurar “ROW_COUNT”.
- **F18:** https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html

## Pontos verificados com atenção

| Ponto | Conclusão documental |
|---|---|
| SET TERM | Comando do isql; a troca não altera os ; internos |
| DECLARE VARIABLE | Na seção de declarações; tipo de coluna não herda constraints |
| IF/WHILE/FOR SELECT | Parênteses na condição IF/WHILE; INTO antes de DO |
| RETURNS de procedure | Saídas nomeadas entre parênteses |
| Executável/selecionável | RETURNS sozinho não basta; SUSPEND é o discriminador PSQL |
| SELECT da procedure | SELECT * FROM nome(argumentos); não SELECT nome(...) para conjunto |
| Function | RETURNS tipo e RETURN expressão; não SUSPEND |
| DETERMINISTIC | Promessa do autor; não cache global garantido |
| OLD/NEW | OLD somente leitura; NEW somente leitura em AFTER |
| POSITION | Menor número antes; empate sem ordem definida |
| ON TRANSACTION COMMIT | Pode cancelar o commit; em duas fases dispara no prepare |
| WHEN ... DO | No fim do bloco; limitação documentada para erro não DML/EXECUTE PROCEDURE |
| POST_EVENT | Nome até 127 bytes; notificação após commit |
| UDF/UDR | APIs/declaradores distintos; biblioteca precisa existir |

## O que não foi confirmado por execução

**NÃO CONFIRMADO no Firebird 5 deste ambiente:** compilação/execução integral dos exemplos, transações concorrentes, callbacks de eventos, instalação de UDR e testes de conexão/commit/DDL. Foi encontrado um isql da instalação Firebird 4.0; isso não comprova disponibilidade nem comportamento de um servidor 5.

Os resultados esperados dos exercícios foram calculados a partir da carga didática. Não são saída capturada do motor. O material não afirma que uma ferramenta gráfica arbitrária aceita SET TERM nem que um driver não especificado tenha uma API particular de eventos.

**Suposições explicitadas:** tipos das colunas, matrícula textual, IDs explícitos e significado de ESTOQUE foram escolhidos para a aula. A lista de colunas da solicitação foi respeitada. A preparação não é migração da aula 04.

**Revisão local:** conferir presença dos oito arquivos, cercamentos de código, links relativos, numeração dos 20 gabaritos e consistência dos resultados esperados. Esse exame estrutural não substitui o laboratório no servidor.

## Roteiro para confirmação no laboratório

1. Criar banco novo Firebird 5/Dialect 3/UTF8 e confirmar a versão real do servidor.
2. Executar a preparação e os gabaritos em ordem, preservando os COMMIT de DDL.
3. Registrar SQLSTATE/GDSCODE e a saída dos testes positivos e negativos separadamente.
4. Testar rollback de preço/estoque/auditoria e falha de INSERT após a baixa de estoque.
5. Abrir duas conexões para a última unidade de estoque.
6. Registrar listener antes do produtor e verificar commit/rollback e reconexão.
7. Testar triggers de banco/DDL isoladamente, depois desativá-las.

As escolhas de projeto são sugestões didáticas; as sintaxes e restrições indicadas como confirmadas são sustentadas pelos documentos oficiais acima.

