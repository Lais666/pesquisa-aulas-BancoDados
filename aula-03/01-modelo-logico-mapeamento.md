# Aula 3 — Do DER ao modelo lógico relacional

**SENAI · Desenvolvimento de Sistemas · Firebird 5**

Objetivo: transformar regras do negócio em tabelas, colunas e restrições que possam ser implementadas e verificadas. Sequência de leitura: [chaves](02-chaves-integridade.md), [dependências](03-anomalias-dependencias.md), [normalização](04-normalizacao-1fn-2fn-3fn.md) e [dicionário](05-dicionario-de-dados-firebird.md).

## 1. Três níveis de projeto

| Nível | Pergunta | Produto |
| --- | --- | --- |
| Conceitual | Quais fatos e relacionamentos existem? | DER com entidades, atributos, cardinalidades e participação |
| Lógico relacional | Como representar esses fatos por relações? | Tabelas, atributos, domínios, chaves e referências |
| Físico/implementação | Como criar e acessar no SGBD escolhido? | DDL Firebird, tipos concretos, índices e decisões de armazenamento |

Tabela, coluna e linha são aproximações didáticas de relação, atributo e tupla. Na teoria relacional, uma relação não contém tuplas duplicadas e não depende da ordem de linhas ou atributos; SQL exige restrições e consultas apropriadas para aproximar essas propriedades. O modelo de Codd separa a visão dos dados de sua organização interna. [Codd, 1970](https://research.ibm.com/publications/a-relational-model-of-data-for-large-shared-data-banks).

A transformação ER–relacional é abordada no capítulo 9 de Elmasri/Navathe, 7ª edição. Heuser organiza o projeto em modelagem conceitual e projeto lógico. Consulte o [sumário oficial de Elmasri/Navathe](https://www.pearson.de/media/muster/toc/toc_9781292097626.pdf) e a [referência bibliográfica de Heuser](https://books.google.com/books/about/Projeto_de_banco_de_dados_Volume_4_da_S.html?id=UKtB7_MnWQMC). As regras abaixo são uma síntese didática, com exemplos próprios.

## 2. Regras de mapeamento

| Elemento no DER | Transformação usual | Exemplo e cuidado |
| --- | --- | --- |
| Entidade forte | Uma tabela; identificador vira chave candidata | ALUNO com ID_ALUNO e MATRICULA única |
| Atributo simples | Coluna com domínio e nulabilidade definidos | NOME VARCHAR(100) NOT NULL |
| Atributo composto | Colunas para seus componentes relevantes | ENDERECO → LOGRADOURO, NUMERO, BAIRRO, CIDADE, CEP |
| Atributo multivalorado | Tabela própria com FK do proprietário | ALUNO_TELEFONE(ID_ALUNO, TELEFONE), PK do par |
| Atributo derivado | Preferir cálculo quando necessário | Idade calculada pela data de nascimento; evitar idade desatualizada |
| Relacionamento 1:N | FK na tabela do lado N | LIVRO.ID_EDITORA → EDITORA.ID_EDITORA |
| Relacionamento 1:1 | FK com UNIQUE em um dos lados | PERFIL.ID_ALUNO UNIQUE; NOT NULL se cada perfil precisa de aluno |
| Relacionamento N:N | Tabela associativa com duas FKs | LIVRO_AUTOR(ID_LIVRO, ID_AUTOR), PK composta |
| Entidade fraca | Chave do proprietário + identificador parcial | EXEMPLAR(ID_LIVRO, NUMERO_EXEMPLAR), se número só é único dentro do livro |

**Atributo composto não é chave composta.** Endereço possui partes sem necessariamente identificar ninguém. Uma chave composta identifica pela combinação de duas ou mais colunas. Não crie tabela para cada atributo simples: a separação precisa de significado ou de uma dependência que a justifique.

## 3. Cardinalidade máxima e participação mínima

### 1:N: a FK fica no lado N

Uma editora pode publicar vários livros; cada livro deste exercício possui exatamente uma editora:

- EDITORA: ID_EDITORA (PK), NOME.
- LIVRO: ID_LIVRO (PK), TITULO, ID_EDITORA (FK, NOT NULL).

O valor 10 de ID_EDITORA pode aparecer em vários livros. Colocar uma lista de livros em EDITORA inverteria a representação e dificultaria o controle. A FK impede referência a editora inexistente; NOT NULL impede livro sem editora. Nenhuma dessas restrições obriga uma editora a possuir pelo menos um livro.

### 1:1: FK sozinha permite 1:N

Exemplo auxiliar: cada perfil pertence a um aluno e cada aluno tem no máximo um perfil. Use PERFIL.ID_ALUNO com FOREIGN KEY, UNIQUE e NOT NULL, ou faça ID_ALUNO ser simultaneamente PK e FK de PERFIL.

Escolha o lado considerando participação obrigatória, ciclo de vida e acesso. Se ambos participam obrigatoriamente e têm o mesmo ciclo de vida, fundir as tabelas pode ser adequado. Se ambos são opcionais, uma tabela de relacionamento com duas FKs únicas também é possível. FK + UNIQUE não assegura que todo aluno tenha perfil; obrigatoriedade nos dois sentidos exige outra estratégia de implementação.

### N:N: a associação também pode ter atributos

Um livro pode ter vários autores e um autor pode escrever vários livros. LIVRO_AUTOR armazena pares, sem repetir títulos e nomes de autores. O par é único, mas ID_LIVRO e ID_AUTOR podem repetir separadamente. Um atributo como ORDEM_AUTORIA pertenceria à associação, caso fosse necessário.

Relacionamentos com histórico exigem atenção: ALUNO e LIVRO se relacionam por EMPRESTIMO. Como o mesmo aluno pode pegar o mesmo livro em datas diferentes, a PK de EMPRESTIMO será ID_EMPRESTIMO; o par (ID_ALUNO, ID_LIVRO) não é único ao longo do tempo.

## 4. Modelo lógico usado em todos os arquivos

| Tabela | Chave primária | Outras chaves e referências |
| --- | --- | --- |
| ALUNO | ID_ALUNO | MATRICULA candidata, única e obrigatória |
| EDITORA | ID_EDITORA | Nome não é identificador |
| LIVRO | ID_LIVRO | ISBN candidata neste recorte; ID_EDITORA → EDITORA |
| AUTOR | ID_AUTOR | Nome não é identificador |
| LIVRO_AUTOR | (ID_LIVRO, ID_AUTOR) | FKs → LIVRO e AUTOR |
| EMPRESTIMO | ID_EMPRESTIMO | ID_ALUNO → ALUNO; ID_LIVRO → LIVRO |

**Premissas didáticas:** um empréstimo registra um livro e um aluno; um livro representa uma edição catalográfica com uma editora e ISBN obrigatório, único e padronizado em 13 dígitos. Autoria é do livro, não do empréstimo. Nomes e títulos podem repetir. Os códigos numéricos são identificadores internos. Matrícula não é reutilizada neste recorte.

O sistema mantém o cadastro atual do aluno e o histórico de datas dos empréstimos. Não mantém versões antigas do nome do aluno. Se o requisito exigir a identificação exatamente como era no dia da operação, será necessário modelar essa informação histórica.

**Limite do exemplo:** uma biblioteca real geralmente precisa de EXEMPLAR para cada cópia física, além de reservas, renovação e regras de disponibilidade. As seis tabelas desta aula não representam o controle completo de circulação. Não conclua que o ISBN identifica um exemplar.

## 5. Roteiro de revisão do mapeamento

1. Escreva uma frase que define o significado de cada linha.
2. Liste todas as chaves candidatas e escolha a primária.
3. Confira cada 1:N e a FK no lado N.
4. Resolva cada N:N por associação com unicidade adequada.
5. Confronte nulabilidade com participação mínima.
6. Separe listas e decomponha atributos compostos quando necessário.
7. Analise dependências e anomalias antes de criar as tabelas.
8. Documente o resultado no dicionário.

Bibliografia e distinção entre fontes consultadas e referências de aprofundamento: [fontes.md](fontes.md).
