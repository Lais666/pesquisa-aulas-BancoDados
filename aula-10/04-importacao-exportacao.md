# Aula 10 — Importação, exportação e migração de dados

**Alvo:** Firebird 5.0, Dialect 3, esquema da aula 09. Pesquisa em 09/12/2026. **[NÃO CONFIRMADO EM EXECUÇÃO]** exemplos e interfaces não foram executados nesta pesquisa. O procedimento de migração é uma proposta didática. [Fontes e limites](fontes.md).

## 1. Escolher o mecanismo

| Necessidade | Caminho adequado |
|---|---|
| Recuperar banco Firebird inteiro | gbak ou nbackup, conforme o formato |
| Trocar dados tabulares com outro sistema | CSV por ferramenta cliente ou aplicação |
| Reexecutar pequena carga controlada | Script INSERT pelo isql |
| Intercâmbio fixo com arquivo no servidor | EXTERNAL FILE, com layout conhecido |
| Migrar outro SGBD | DDL adaptado + transferência + reconciliação |

CSV não contém constraints, grants, procedures nem relacionamentos. Uma exportação de tabela não equivale a backup recuperável do banco.

## 2. EXTERNAL FILE: registro fixo, não CSV

Exemplo restrito a três campos CHAR ASCII, sem alinhamento de tipos binários ou caracteres multibyte:

```sql
CREATE TABLE A10_EXT_EDITORA
EXTERNAL FILE 'C:\fb-external\editoras_fixas.dat' (
  CODIGO CHAR(6) CHARACTER SET ASCII,
  NOME CHAR(40) CHARACTER SET ASCII,
  FIM_LINHA CHAR(2) CHARACTER SET ASCII
);
COMMIT;
INSERT INTO A10_EXT_EDITORA (CODIGO, NOME, FIM_LINHA)
VALUES ('000101', 'EDITORA LAB', ASCII_CHAR(13) || ASCII_CHAR(10));
COMMIT;
SELECT CODIGO, NOME FROM A10_EXT_EDITORA;
```

Cada registro do layout escolhido tem 48 bytes: 6 + 40 + 2. CRLF é um campo explícito; não é acrescentado magicamente. O arquivo fica no **servidor**, acessível à conta do serviço Firebird. A extensão .dat não define seu formato.

A configuração ExternalFileAccess é None por padrão. O administrador deve liberar somente um diretório dedicado, por exemplo:

```text
ExternalFileAccess = Restrict C:\fb-external
```

Não use Full por conveniência. **[DEPENDENTE DO AMBIENTE]** aplicação da configuração e permissões de arquivos precisam ser verificadas na instalação.

O formato externo é fixo e binário. Vírgulas, aspas e cabeçalho de um CSV não são interpretados como delimitadores. BLOB/ARRAY não se prestam a esse layout; não presuma suporte aos tipos sem conferir as restrições da referência. Escritas externas não têm o rollback transacional das tabelas internas: um INSERT seguido de ROLLBACK pode deixar o registro no arquivo. Não use esse mecanismo como staging transacional de dados críticos.

Para copiar os dados do exemplo a uma tabela normal, sem sobrepor IDs existentes:

```sql
INSERT INTO EDITORA (ID, NOME)
SELECT CAST(TRIM(CODIGO) AS INTEGER), TRIM(NOME)
FROM A10_EXT_EDITORA;
-- Confira duplicidades, contagem e conteúdo antes de COMMIT.
ROLLBACK;
```

Repetir a carga causará colisão de chave. Este exemplo não deduplica nem resolve cadastros preexistentes. Fonte: [CREATE TABLE, External Tables e External File Format](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html).

## 3. isql: saída textual e montagem de CSV

OUTPUT redireciona a saída; não é um comando SQL de exportação CSV. O isql 5 documentado não oferece SET CSV. Para inspeção simples:

```sql
SET LIST OFF;
SET HEADING ON;
OUTPUT 'C:\export\catalogo.txt';
SELECT ID, TITULO FROM LIVRO ORDER BY ID;
OUTPUT;
```

Isso gera um relatório com formatação. Apenas mudar a extensão para .csv não converte o formato.

Para estudar serialização, salve o script abaixo em UTF-8 e rode em sessão limpa de isql, sem planos, estatísticas ou eco:

```sql
SET ECHO OFF;
SET LIST OFF;
SET HEADING OFF;
SET COUNT OFF;
SET PLAN OFF;
SET STATS OFF;
SET WIDTH LINHA 1000;
OUTPUT 'C:\export\catalogo_csv_bruto.txt';
SELECT TRIM(CAST(ID AS VARCHAR(12))) || ';"' ||
       REPLACE(REPLACE(REPLACE(TITULO, '"', '""'),
                       ASCII_CHAR(13), ' '),
                       ASCII_CHAR(10), ' ') || '"' AS LINHA
FROM LIVRO
ORDER BY ID;
OUTPUT;
```

O delimitador escolhido é ponto e vírgula. Aspas internas são duplicadas; CR e LF do título são substituídos por espaços. Isso **altera o conteúdo** e só deve ser usado se essa transformação for aceita. TITULO é NOT NULL no esquema de referência. Para colunas anuláveis, defina como distinguir NULL de string vazia.

**A saída ainda precisa de pós-processamento:** isql pode acrescentar linhas vazias e preenchimento à direita. Remova apenas linhas vazias de apresentação e espaços após o último campo fechado; adicione o cabeçalho `ID;TITULO`; use parser CSV para verificar que cada registro tem duas colunas. Não faça split ingênuo por ponto e vírgula. SET WIDTH insuficiente pode truncar; para este esquema, 1000 cobre a expressão do título de até 160 caracteres com aspas duplicadas. Isso é um exercício de relatório, não um exportador geral sem perdas.

Para intercâmbio real, prefira o exportador CSV de uma ferramenta cliente ou biblioteca que trate encoding, aspas, delimitadores, NULL e quebras de linha. Fonte dos comandos: [manual isql, OUTPUT e SET](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html).

## 4. Importar com isql

INPUT executa SQL, não lê CSV:

```sql
SET BAIL ON;
SET AUTODDL OFF;
INPUT 'C:\carga\editoras.sql';
-- Faça as verificações, então COMMIT; ou ROLLBACK;
```

Conteúdo de editoras.sql, sem COMMIT automático:

```sql
INSERT INTO EDITORA (ID, NOME) VALUES (101, 'Editora D''Agua');
INSERT INTO EDITORA (ID, NOME) VALUES (102, 'Edições Integração');
```

No terminal, configure charset antes da conexão:

```text
isql -ch UTF8 -user SYSDBA -password SENHA_ADMIN localhost:BIBLIOTECA
```

Scripts de ferramenta externa precisam escapar apóstrofos, preservar NULL e representar datas/números corretamente. Para grandes volumes, use inserções parametrizadas e lotes; não concatene entradas não confiáveis em SQL. Confirme explicitamente a transação: EXIT no isql confirma trabalho pendente; QUIT o desfaz. Fonte: [manual isql](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html).

## 5. Ferramentas: o que foi confirmado

| Ferramenta | Recurso confirmado | Limite relevante |
|---|---|---|
| FlameRobin | Exportar grid para CSV e gerar INSERT/UPDATE | Não foi confirmado aqui um importador CSV nativo geral; pode executar SQL gerado |
| IBExpert | Assistente Import Data, mapeamento e prévia; exportação de dados | O manual exclui certas funções da Personal Edition |
| DBeaver | Importar CSV, exportar resultados e transferir entre bancos | Conferir driver, edição e opções do assistente instalado |

Fontes primárias: [manual FlameRobin](https://github.com/mariuz/flamerobin/wiki/Flamerobin-Manual), [IBExpert Import Data](https://www.ibexpert.net/ibe/index.php?n=Doc.ImportData), [IBExpert exportação](https://www.ibexpert.net/ibe/uploads/Doc/all.html), [DBeaver importação](https://dbeaver.com/docs/dbeaver/Data-import/), [exportação](https://dbeaver.com/docs/dbeaver/Data-export/) e [migração](https://dbeaver.com/docs/dbeaver/Data-migration/). **[NÃO CONFIRMADO]** nomes exatos dos menus e disponibilidade na versão instalada na sala.

Roteiro sugerido no DBeaver: criar staging, selecionar importação CSV, informar UTF-8, delimitador, aspas e cabeçalho, mapear campos, revisar prévia, desabilitar limpeza automática do destino, carregar amostra e reconciliar antes da carga integral. Não confunda exportar todas as linhas com exportar apenas as linhas já carregadas no grid.

## 6. Migrar dados de outro SGBD

Proposta de trabalho para BIBLIOTECA:

1. Inventariar tipos e regras na origem; obter exportação consistente ou interromper escritas durante o recorte.
2. Criar o modelo Firebird revisado: PK/FK, tamanhos, índices, nulabilidade e regras.
3. Carregar staging com colunas textuais para preservar a entrada e registrar rejeições.
4. Converter e validar; carregar EDITORA/ALUNO antes de LIVRO e EMPRESTIMO.
5. Preservar o mapa de IDs; se gerar novas chaves, traduzir todas as FKs.
6. Reescrever views, procedures e triggers. Uma cópia de linhas não traduz código SQL de outro dialeto.
7. Ajustar o próximo valor de geradores/identity usados pelo projeto, se IDs foram importados manualmente, segundo a sintaxe da versão.
8. Comparar contagens, somas, nulos, duplicados e órfãos; registrar divergências.
9. Executar testes de permissões e negócio; produzir backup e restauração de homologação.

Exemplos de decisões a documentar:

| Origem | Decisão no destino |
|---|---|
| AUTO_INCREMENT/SERIAL | IDENTITY ou sequence, conforme o modelo |
| Inteiro unsigned | Tipo/faixa e CHECK compatíveis |
| TINYINT usado como flag | BOOLEAN após validar 0/1/NULL |
| Dinheiro em ponto flutuante | NUMERIC/DECIMAL e regra de arredondamento |
| Texto sem encoding conhecido | Identificar encoding antes de converter |
| Timestamp com fuso | Preservar instante e semântica de fuso explicitamente |

Essas são decisões de projeto; não há correspondência universal de tipos entre todos os SGBDs. Fonte do fluxo de transferência: [DBeaver Data migration](https://dbeaver.com/docs/dbeaver/Data-migration/).

## 7. UTF8, datas e reconciliação

O arquivo, o charset da conexão e os campos precisam ser compatíveis. UTF8 não é o mesmo que UNICODE_FSS; UTF8 pode usar até quatro bytes por caractere. Mudar o default do banco não converte magicamente colunas antigas. Teste nomes com ç/ã/é e texto fora de ASCII. Fonte: [tipos de caracteres 5.0](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-chartypes.html).

Prefira parâmetros tipados. Em scripts SQL, use literais sem ambiguidade:

```sql
SELECT DATE '2026-12-09' AS DIA,
       TIMESTAMP '2026-12-09 14:30:00' AS MOMENTO
FROM RDB$DATABASE;
```

Declare o significado de 09/12/2026 na origem e normalize antes de carregar. DATE no Dialect 3 não contém hora; TIMESTAMP sem fuso não preserva sozinho a informação de zona. Fonte: [tipos de data/hora](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-datetime.html).

```sql
SELECT COUNT(*) AS TOTAL, SUM(PRECO) AS SOMA_PRECOS FROM LIVRO;
SELECT ID, COUNT(*) FROM EDITORA GROUP BY ID HAVING COUNT(*) > 1;
SELECT E.ID FROM EMPRESTIMO E
LEFT JOIN LIVRO L ON L.ID = E.LIVRO_ID
WHERE L.ID IS NULL;
```

No destino com PK e FK válidas, as duas últimas consultas não devem retornar linhas. Use consultas equivalentes em staging para localizar problemas antes de ativar a carga final. Guarde também quantidade rejeitada e motivo: contagem igual, isoladamente, não comprova igualdade de dados.

