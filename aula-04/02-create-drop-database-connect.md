# Criar, conectar e excluir um banco

## CREATE DATABASE no isql

Crie previamente a pasta C:\Dados no computador servidor e conceda à conta do serviço Firebird acesso a ela. A senha abaixo é um marcador: substitua pela senha configurada. Inicie o isql do Firebird 5 sem banco conectado e execute:

~~~sql
SET SQL DIALECT 3;
SET NAMES UTF8;
CREATE DATABASE 'localhost:C:\Dados\biblioteca.fdb'
    USER 'SYSDBA' PASSWORD 'SUA_SENHA'
    PAGE_SIZE 8192
    DEFAULT CHARACTER SET UTF8 COLLATION UNICODE;
COMMIT;
~~~

O comando cria o arquivo e já conecta ao banco. O caminho depois de localhost: pertence ao servidor, mesmo quando o cliente está em outro computador. Não é uma pasta na máquina de quem abriu o isql. Sem o prefixo do servidor, uma conexão local pode usar outro provedor, inclusive embedded.

| Opção | Interpretação |
|---|---|
| USER / PASSWORD | Credenciais de usuário existente; não criam uma conta |
| PAGE_SIZE | Bytes por página: 4096, 8192, 16384 ou 32768; padrão 8192 |
| DEFAULT CHARACTER SET UTF8 | Padrão para novas colunas textuais sem charset explícito |
| COLLATION UNICODE | Ordenação/comparação padrão do charset padrão neste banco |
| SET NAMES UTF8 | Charset da conexão, distinto do charset das colunas |

UNICODE diferencia caixa e acentos; UNICODE_CI_AI é uma alternativa que ignora ambos. Escolher uma collation afeta comparações e unicidade; não é só aparência. Não declarar COLLATION isoladamente fora da opção DEFAULT CHARACTER SET no CREATE DATABASE. Alterar collation padrão depois não converte as colunas já criadas. Para mudar page size de banco existente, use backup/restore com a ferramenta apropriada.

Modelo reduzido para o isql (colchetes indicam opcionalidade):

~~~text
CREATE DATABASE 'servidor:caminho-ou-alias'
  [USER 'usuario' PASSWORD 'senha']
  [PAGE_SIZE tamanho]
  [DEFAULT CHARACTER SET charset [COLLATION collation]];
~~~

[Referência 5.0, DATABASE](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-ddl-db-create); [Quick Start Guide 5, seção 6](https://firebirdsql.org/file/documentation/html/en/firebirddocs/qsg5/firebird-5-quickstartguide.html).

## Equivalente operacional ao USE

Firebird não tem USE nome_banco. No isql, abra uma conexão com CONNECT. Confirme ou desfaça a transação anterior antes de trocar de banco.

~~~sql
CONNECT 'localhost:C:\Dados\biblioteca.fdb'
    USER 'SYSDBA' PASSWORD 'SUA_SENHA';
SHOW DATABASE;
~~~

CONNECT é um comando do cliente isql; aplicações abrem outra conexão pela API/driver. Banco Firebird não é selecionado como um schema dentro de uma conexão única.

## Alias no databases.conf

No databases.conf da instalação do servidor, adicione com um editor:

~~~text
biblioteca = C:\Dados\biblioteca.fdb
~~~

Conecte pelo alias:

~~~sql
CONNECT 'localhost:biblioteca' USER 'SYSDBA' PASSWORD 'SUA_SENHA';
~~~

O alias esconde o caminho físico da string de conexão, não substitui autenticação e não concede permissão. Também é possível criar um banco por um alias previamente configurado, se o arquivo ainda não existir e o usuário tiver autorização para criação. O servidor resolve o alias; INPUT, ao contrário, lê arquivo no cliente. [Manual isql, conexão e aliases](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html); [Quick Start 5](https://firebirdsql.org/file/documentation/html/en/firebirddocs/qsg5/firebird-5-quickstartguide.html).

## DROP DATABASE

~~~sql
-- SOMENTE em banco descartável, após conferir SHOW DATABASE:
-- DROP DATABASE;
~~~

No isql, DROP DATABASE; exclui o banco da conexão atual, incluindo os dados e arquivos do banco. Não recebe nome de tabela nem nome de banco. Exige privilégios e acesso exclusivo apropriados; outras conexões podem impedir a operação. Não há ROLLBACK que recupere o arquivo apagado. Preserve backup antes de uma exclusão real. [Referência 5.0, DROP DATABASE](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-ddl-db-drop).
