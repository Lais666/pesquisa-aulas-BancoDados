# Erros e pegadinhas — Firebird 5, dialeto 3

As correções resumem as fontes indicadas. Exemplos são autorais. Mensagens literais de erro podem variar conforme cliente; não são apresentadas como mensagens capturadas.

| Erro ou suposição | Correção | Fonte |
|---|---|---|
| INSERT ... VALUES (...), (...) | No Firebird 5, use vários INSERTs ou INSERT ... SELECT | [INSERT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-insert.html) |
| Omitir lista sem conferir a tabela | Explicite as colunas e a correspondência dos valores | [INSERT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-insert.html) |
| Fornecer NULL esperando DEFAULT | NULL explícito e DEFAULT têm intenções diferentes | [INSERT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-insert.html) |
| Reexecutar a carga com as mesmas PKs | O arquivo 07 foi projetado para uma carga única | [PRIMARY KEY](https://www.firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html); decisão didática |
| UPDATE ou DELETE sem filtro | Sem WHERE/ROWS, todas as linhas são alvo | [UPDATE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-update.html); [DELETE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-delete.html) |
| ROLLBACK desfaz COMMIT anterior | Só mudanças ainda não confirmadas são reversíveis | [Transações](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html) |
| SET AUTODDL OFF significa desligar autocommit de DML | AUTODDL controla DDL | [isql](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html) |
| EXIT sai sem salvar | No isql, EXIT confirma; QUIT desfaz pendências | [isql](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html) |
| RETURNING sempre devolve uma única linha | Firebird 5 mudou vários comandos DSQL; PSQL tem limites próprios | [INSERT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-insert.html); [§9.3](https://ib-aid.com/download/docs/2024/detailednewfeaturesoffirebird5.html) |
| RETURNING confirma a transação | Retorno de dados e confirmação são etapas diferentes | [COMMIT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html) |
| MATCHING é sempre uma chave única | UPDATE OR INSERT pode atualizar vários correspondentes | [UPDATE OR INSERT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-update-or-insert.html) |
| MATCHING trata NULL como = | MATCHING admite NULL com NULL | [MATCHING](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-update-or-insert.html) |
| MERGE pode atualizar arbitrariamente o mesmo alvo por várias origens | Essa ambiguidade pode provocar erro | [MERGE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-merge.html) |
| Aspas duplas para texto | No dialeto 3, use apóstrofos; duplas delimitam identificadores | [Dialetos](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-structure.html) |
| Apóstrofo interno com barra invertida | Em literal comum, duplique o apóstrofo: 'O''Reilly' | [Literais](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html) |
| 7/2 resulta em 3,5 por ser salvo em coluna decimal | Converta um operando antes da divisão inteira | [Divisão](https://www.firebirdsql.org/manual/qsg2-databases.html) |
| CAST(7/2 ...) recupera a fração | A perda já ocorreu; converta antes de dividir | [Divisão](https://www.firebirdsql.org/manual/qsg2-databases.html); dedução |
| Usar + para concatenar | Use || | [Operadores](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html) |
| a OR b AND c equivale a (a OR b) AND c | AND precede OR | [Precedência](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html) |
| BETWEEN exclui extremos | Os extremos são inclusivos | [BETWEEN](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html) |
| BETWEEN 80 AND 50 reorganiza o intervalo | Não há inversão automática | [BETWEEN](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html) |
| LIKE é sempre sensível a caixa | Depende da collation; no esquema padrão os exemplos diferenciam caixa | [LIKE](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html) |
| % e _ são sempre literais | Em LIKE são curingas; use ESCAPE para literal | [LIKE](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html) |
| CONTAINING 'SQL%' significa prefixo SQL | CONTAINING busca substring literal; % não é curinga nele | [CONTAINING](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html) |
| STARTING WITH usa os curingas de LIKE | É busca de prefixo literal | [STARTING WITH](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html) |
| SIMILAR TO faz busca parcial automática | Seu padrão deve abranger a string inteira | [SIMILAR TO](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html) |
| EMAIL = NULL encontra ausentes | Use EMAIL IS NULL | [IS NULL](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html) |
| NULL é igual a '' ou 0 | São estados/valores diferentes | [Null Guide](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html) |
| NOT UNKNOWN é TRUE | Continua UNKNOWN | [Lógica](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html) |
| NOT ATIVO inclui ATIVO NULL | Use ATIVO IS NOT TRUE se quiser FALSE e UNKNOWN | [BOOLEAN](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-booleantypes.html) |
| NOT IN (1, NULL) seleciona todos os diferentes de 1 | A presença de NULL pode produzir UNKNOWN | [IN](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html) |
| Dois NULL são iguais com = | = produz UNKNOWN; IS NOT DISTINCT FROM permite equivalência com NULL | [DISTINCT FROM](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html) |
| COALESCE substitui string vazia | Somente NULL dispara a escolha do próximo argumento | [COALESCE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-conditional.html) |
| DISTINCT ordena o resultado | Especifique ORDER BY | [SELECT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html) |
| DISTINCT afeta só a primeira coluna | Considera a combinação projetada | [DISTINCT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html) |
| Página estável sem ordem ou sem desempate | Especifique ORDER BY e uma chave para empates | [ORDER BY](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html); recomendação deduzida |
| ROWS 3 TO 5 significa cinco linhas depois de pular três | Posições 3, 4 e 5, inclusivas | [ROWS](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html) |
| Misturar FIRST/SKIP com ROWS ou OFFSET/FETCH no mesmo nível | Escolha um mecanismo | [Paginação](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html) |

## Divergências que exigem leitura crítica
1. **IBExpert:** a tabela Comparison Operators consultada descreve IS NULL e IS NOT NULL como pertencimento a lista. É uma descrição inadequada para esses predicados; a referência oficial explica teste de ausência/presença. Fontes: [tabela](https://www.ibexpert.net/ibe/index.php?n=Doc.ComparisonOperators); [IS NULL](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html).
2. **Blog de 2014:** o contraste de caixa entre LIKE e CONTAINING é útil para os exemplos, mas não abrange todas as collations. A regra usada aqui é a da referência 5.0. Fontes: [artigo](https://firebird21.wordpress.com/2014/01/05/eligiendo-entre-like-y-containing-en-los-select/); [LIKE](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html).
3. **NULL na ordenação:** a frase genérica “NULLS FIRST é o padrão” da referência 5.0 não explicita a inversão com DESC descrita por outras fontes oficiais. [NÃO CONFIRMADO] Padrão implícito em DESC testado localmente no Firebird 5. Use posição explícita. Fontes: [ORDER BY](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html); [notas oficiais](https://www.firebirdsql.org/file/documentation/release_notes/html/install210.html); [Sorts](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html).
4. **Documentação antiga de RETURNING:** não generalize restrições de versões antigas para DSQL 5.0. Preserve a distinção entre INSERT VALUES, INSERT SELECT e PSQL. Fontes: [INSERT 5.0](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-insert.html); [novidades 5.0](https://ib-aid.com/download/docs/2024/detailednewfeaturesoffirebird5.html).

## O que não foi confirmado
- [NÃO CONFIRMADO] Execução dos exemplos, da carga e dos 20 gabaritos em uma instalação Firebird 5 neste ambiente.
- [NÃO CONFIRMADO] Compatibilidade com um esquema de biblioteca de aulas anteriores: esse esquema não foi fornecido nem encontrado nesta pasta.
- [NÃO CONFIRMADO] Páginas ou trechos internos dos livros comerciais citados: os catálogos foram consultados; não se atribuem regras técnicas a páginas não lidas.
- [NÃO CONFIRMADO] Comportamento de um driver ou versão de IBExpert específicos na instalação do aluno.

Esses limites não transformam a documentação oficial em resultado de teste. As respostas esperadas do arquivo 08 são deduções transparentes sobre o arquivo 07.
