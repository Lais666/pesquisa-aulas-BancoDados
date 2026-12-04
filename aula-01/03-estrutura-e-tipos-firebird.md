# Estrutura e tipos de dados do Firebird 5

SENAI — Desenvolvimento de Sistemas. Consulta: 04/12/2026. Base: Firebird 5, SQL Dialect 3. Ponto é o separador decimal nos comandos SQL; exemplos são autorais.

## 1. Tabela, registro e campo

**Tabela** organiza dados com colunas definidas; **registro/linha** representa uma ocorrência; **campo/coluna** define um atributo e seu tipo. O valor de um campo é encontrado na interseção de linha e coluna. O esquema descreve a estrutura; as linhas são os dados armazenados. [F01 — Database — Wikipedia](https://en.wikipedia.org/wiki/Database); [F16 — Tabelas e restrições](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html)

| ID (INTEGER) | NOME (VARCHAR) | NASCIMENTO (DATE) | ATIVO (BOOLEAN) |
|---|---|---|---|
| 1 | Ana | 2007-08-15 | TRUE |
| 2 | Bruno | 2006-11-20 | FALSE |

Há uma tabela, dois registros e quatro colunas. ID é uma escolha de chave primária. A ordem visual não garante ordem das consultas: use ORDER BY.

## 2. Inteiros com sinal

| Tipo | Bits | Faixa inclusiva | Declaração e valor de exemplo |
|---|---:|---|---|
| SMALLINT | 16 | −32.768 a 32.767 | quantidade SMALLINT; 120 |
| INTEGER / INT | 32 | −2.147.483.648 a 2.147.483.647 | aluno_id INTEGER; 150000 |
| BIGINT | 64 | −9.223.372.036.854.775.808 a 9.223.372.036.854.775.807 | evento_id BIGINT; 5000000000 |
| INT128 | 128 | −2^127 a 2^127−1 | acumulado INT128; 100000000000000000000 |

INT128 vai de −170141183460469231731687303715884105728 a 170141183460469231731687303715884105727. Firebird não oferece inteiro UNSIGNED. [F03 — Tipos: visão geral](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes.html)

## 3. NUMERIC e DECIMAL: ponto fixo

Ambos aceitam precisão p de 1 a 38 e escala s de 0 a p; sem parâmetros, a precisão padrão é 9 e a escala é 0. Um passo na escala vale 10^−s. Exemplo: preco NUMERIC(12,2) recebe 149.90; imposto DECIMAL(9,4) recebe 0.1750. [F05 — Ponto fixo](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-fixedtypes.html)

A faixa nominal de p dígitos e escala s é ±(10^(p−s) − 10^−s). Porém, **não use essa fórmula como limite efetivamente imposto pelo Firebird**. A faixa real decorre do inteiro interno multiplicado por 10^−s:

| Precisão p | NUMERIC: base | DECIMAL: base | Faixa real da base, antes da escala |
|---|---|---|---|
| 1–4 | SMALLINT | INTEGER | Respectivamente −2^15 a 2^15−1; −2^31 a 2^31−1 |
| 5–9 | INTEGER | INTEGER | −2^31 a 2^31−1 |
| 10–18 | BIGINT | BIGINT | −2^63 a 2^63−1 |
| 19–38 | INT128 | INT128 | −2^127 a 2^127−1 |

Assim, NUMERIC(4,2) armazena de −327.68 a 327.67, e DECIMAL(4,2) de −21474836.48 a 21474836.47. Para impor −99.99 a 99.99, adicione CHECK. Exemplo: valor NUMERIC(4,2) CHECK (valor BETWEEN -99.99 AND 99.99). Precisões de 19 a 38 usam a mesma base INT128. [F05 — Ponto fixo](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-fixedtypes.html)

Para dinheiro com centavos, prefira um tipo de ponto fixo dimensionado e regras explícitas de arredondamento. CPF e CEP são identificadores: texto preserva zeros iniciais.

## 4. Ponto flutuante binário e decimal

As faixas abaixo indicam magnitudes positivas; há equivalentes negativos e zero. Precisão não é quantidade de casas depois da vírgula.

| Tipo | Tamanho / precisão | Faixa aproximada ou limite | Exemplo SQL |
|---|---|---|---|
| FLOAT / REAL | 32 bits; ~7 dígitos decimais | Normais: 1.175×10^−38 a 3.403×10^38 | CAST(23.75 AS FLOAT) |
| DOUBLE PRECISION | 64 bits; ~15–16 dígitos | Normais: 2.225×10^−308 a 1.798×10^308 | CAST(6.02214076E23 AS DOUBLE PRECISION) |
| FLOAT(n) | n é precisão binária, 1–53 | 1–24 usa FLOAT; 25–53 usa DOUBLE PRECISION | CAST(1.25 AS FLOAT(53)) |
| DECFLOAT(16) | 64 bits; 16 dígitos decimais | Menor positivo subnormal: 1E−398; maior finito: 9.999999999999999E384 | CAST('1.234567890123456E100' AS DECFLOAT(16)) |
| DECFLOAT(34), ou DECFLOAT | 128 bits; 34 dígitos decimais | Menor positivo subnormal: 1E−6176; maior finito: (10^34−1)×10^6111 | CAST('0.1' AS DECFLOAT(34)) |

FLOAT e DOUBLE também possuem subnormais, menores que o mínimo normal: cerca de 1.401×10^−45 e 4.941×10^−324, respectivamente. Não confunda mínimo positivo com mínimo negativo. DECFLOAT possui valores especiais, como NaN e infinito, cujo uso depende dos traps configurados. Operações continuam limitadas à precisão e podem arredondar; decimal flutuante não significa precisão infinita. [F04 — Ponto flutuante](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-floattypes.html)

## 5. Texto, binários e BLOB

| Tipo | Faixa de tamanho e comportamento | Exemplo de declaração / conteúdo |
|---|---|---|
| CHAR(n), CHARACTER(n) | Fixo; 1 a 32.767 bytes; completa com espaços; n padrão 1 | uf CHAR(2); 'SP' |
| VARCHAR(n), CHAR VARYING(n), CHARACTER VARYING(n) | Variável; 1 a 32.765 bytes de conteúdo; n obrigatório | nome VARCHAR(100) CHARACTER SET UTF8; 'João' |
| BINARY(n) | Sinônimo de CHAR(n) CHARACTER SET OCTETS; 1 a 32.767 bytes; completa com byte zero | assinatura BINARY(16); sequência de 16 bytes |
| VARBINARY(n), BINARY VARYING(n) | VARCHAR(n) CHARACTER SET OCTETS; 1 a 32.765 bytes | pacote VARBINARY(100); x'0102FF' |
| BLOB SUB_TYPE BINARY (0) | Grandes objetos binários; limite usual documentado 4 GB | foto BLOB SUB_TYPE BINARY; imagem enviada por parâmetro |
| BLOB SUB_TYPE TEXT (1) | Grandes textos; mesma ressalva de tamanho do BLOB | observacao BLOB SUB_TYPE TEXT CHARACTER SET UTF8; 'Texto de atendimento' |

Em CHAR/VARCHAR, n conta caracteres, mas o teto é em bytes. Com UTF8, que reserva até 4 bytes por caractere, o máximo declarado é 8.191 caracteres em ambos. Duas posições adicionais controlam o comprimento de VARCHAR. O limite conjunto do registro também pode impedir combinar várias colunas nos máximos. [F06 — Caracteres](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-chartypes.html); [F03 — Tipos: visão geral](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes.html)

BLOB pode ultrapassar 4 GB dependendo da página, mas há funções e interfaces que não acessam além disso. Portanto, 4 GB não deve ser tratado como garantia universal nem como teto físico absoluto. Segmentos têm limite de 65.535 bytes; esse limite não é o tamanho total do objeto. Use parâmetros/streams para imagens e arquivos. [F03 — Tipos: visão geral](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes.html); [F09 — Sintaxe dos tipos](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-syntax.html)

## 6. Datas, horas e fusos

| Tipo | Tamanho | Faixa | Exemplo de literal / expressão |
|---|---:|---|---|
| DATE | 4 bytes | 0001-01-01 a 9999-12-31 | DATE '2026-12-04' |
| TIME [WITHOUT TIME ZONE] | 4 bytes | 00:00:00 a 23:59:59.9999 | TIME '14:30:00.1234' |
| TIMESTAMP [WITHOUT TIME ZONE] | 8 bytes | Datas acima, com hora até 23:59:59.9999 | TIMESTAMP '2026-12-04 14:30:00' |
| TIME WITH TIME ZONE | 6 bytes | Mesma faixa de hora, com offset ou zona | TIME '14:30:00 -03:00' |
| TIMESTAMP WITH TIME ZONE | 10 bytes | Mesma faixa de datas/horas, com offset ou zona | TIMESTAMP '2026-12-04 14:30:00 America/Sao_Paulo' |

WITH TIME ZONE é modificador de TIME/TIMESTAMP, não um tipo isolado. Não existe DATE WITH TIME ZONE. A resolução é de 0,0001 segundo, ou 100 microssegundos; não representa necessariamente a precisão do relógio do sistema. TIME não representa duração de 30 horas. [F07 — Datas e horas](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-datetime.html)

Offsets aceitos vão de −14:00 a +14:00. Valores com fuso usam representação baseada em UTC e identificação de zona/offset; conversões precisam caber na faixa representável. Zonas nomeadas utilizam a base IANA via ICU. Guarde o instante com fuso quando necessário e defina como apresentá-lo ao usuário. TIME com zona não carrega uma data: não o use para substituir um agendamento completo. [F07 — Datas e horas](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-datetime.html)

## 7. BOOLEAN, NULL, arrays e domínios

BOOLEAN ocupa 1 byte e usa TRUE/FALSE. Quando a coluna aceita NULL, existe o estado lógico UNKNOWN, associado à ausência de valor. Exemplo: ativo BOOLEAN DEFAULT TRUE NOT NULL. NULL não é zero, texto vazio nem FALSE; procure ausências com IS NULL. [F03 — Tipos: visão geral](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes.html)

Para completar o catálogo, Firebird também aceita arrays de tipos escalares: notas NUMERIC(4,2)[1:4] guarda quatro elementos, sujeitos à faixa do tipo base. Os índices são inteiros; podem existir múltiplas dimensões, com limites explícitos. BLOB e ARRAY não podem ser os tipos de elemento. O suporte SQL é limitado; a própria documentação recomenda evitar arrays. Para matrículas/notas repetidas, prefira tabela relacionada. [F08 — Arrays](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-array.html)

Domínio é uma definição reutilizável de tipo e regras, não um novo formato físico: CREATE DOMAIN D_NOTA AS NUMERIC(4,2) CHECK (VALUE BETWEEN 0 AND 10). Sinônimos adicionais: DEC = DECIMAL; NCHAR/NATIONAL CHAR e formas variáveis usam o conjunto nacional configurado. LONG FLOAT é um sinônimo legado e depreciado de DOUBLE PRECISION; evite em código novo. [F09 — Sintaxe dos tipos](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-syntax.html); [F04 — Ponto flutuante](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-floattypes.html)

## 8. Exemplo integrado

~~~sql
CREATE TABLE aluno (
  id INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  nome VARCHAR(100) CHARACTER SET UTF8 NOT NULL,
  nascimento DATE,
  ativo BOOLEAN DEFAULT TRUE NOT NULL,
  credito NUMERIC(12,2) DEFAULT 0 NOT NULL,
  cadastro TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
  observacao BLOB SUB_TYPE TEXT CHARACTER SET UTF8,
  CONSTRAINT ck_aluno_credito CHECK (credito >= 0)
);
COMMIT;
INSERT INTO aluno (nome, nascimento, credito)
VALUES ('Ana', DATE '2007-08-15', 25.50);
COMMIT;
SELECT id, nome, credito, cadastro FROM aluno ORDER BY id;
~~~

Execute em um banco vazio para evitar conflito com tabela já existente. Confira no cliente se o driver representa corretamente INT128, DECFLOAT e tipos com fuso. O material foi conferido documentalmente; este roteiro não foi executado contra um servidor Firebird nesta pesquisa.
