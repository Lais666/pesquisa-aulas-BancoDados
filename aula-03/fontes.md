# Fontes — Aula 3 de Banco de Dados

**SENAI · Desenvolvimento de Sistemas · SGBD Firebird 5**  
**Pesquisa na web e consulta: 4 de dezembro de 2026.**

Material autoral em português, com síntese conceitual, exemplo fictício único de biblioteca, DDL didático, quiz e exercícios próprios. As regras específicas da biblioteca são premissas pedagógicas, não afirmações retiradas de um livro.

## 1. Como as fontes foram usadas

As definições centrais se apoiam no texto original de Codd e na documentação oficial do Firebird. Elmasri/Navathe, Heuser e Date integram a bibliografia de formação e o roteiro de aprofundamento; os catálogos e sumários consultados não equivalem à leitura integral dessas obras. DevMedia e Wikipedia foram consultadas como apoio secundário, conforme solicitado, sem substituir a documentação do SGBD.

Foram realizadas buscas combinadas e buscas específicas por autor, restrição e tabela de sistema. A documentação utilizada é a **Language Reference 5.0**, não um tutorial de outra versão.

## 2. Fontes históricas e bibliografia

### F01 — E. F. Codd, 1970

CODD, E. F. **A Relational Model of Data for Large Shared Data Banks**. Communications of the ACM, v. 13, n. 6, p. 377–387, 1970. DOI: 10.1145/362384.362685.

- [Registro do artigo na IBM Research](https://research.ibm.com/publications/a-relational-model-of-data-for-large-shared-data-banks).
- [DOI do artigo na ACM](https://doi.org/10.1145/362384.362685).
- [Fac-símile do artigo hospedado pela Universidade de Helsinque](https://www.cs.helsinki.fi/u/ahslaaks/tikape/codd.pdf).

**Natureza:** fonte primária; registro institucional e cópia do artigo.  
**Aplicação:** origem do modelo relacional, independência em relação à organização interna e forma normal inicial. Usado nos arquivos 01 e 04.

### F02 — E. F. Codd, 1971

CODD, E. F. **Further Normalization of the Data Base Relational Model**. IBM Research Report RJ909, 31 ago. 1971.

- [Registro bibliográfico ACM SIGMOD/DBLP](https://www.sigmod.org/publications/dblp/db/labs/ibm/RJ909.html).
- [Texto original digitalizado, 34 páginas, no fórum The Third Manifesto](https://forum.thethirdmanifesto.com/wp-content/uploads/asgarosforum/987737/00-efc-further-normalization.pdf).

**Natureza:** texto primário, embora a cópia esteja em hospedagem de terceiros. O registro SIGMOD confirma título, autoria e ano.  
**Aplicação:** dependências funcionais; anomalias; dependência total; 2FN considerando todas as candidatas, seção 2.5; transitividade e 3FN, seção 3. Usado nos arquivos 02, 03, 04, 06 e 07.

**Nota histórica:** o relatório é de 1971; referências à versão publicada em coletânea em 1972 não significam que o relatório tenha sido escrito naquele ano.

### F03 — Elmasri e Navathe

ELMASRI, Ramez; NAVATHE, Shamkant B. **Fundamentals of Database Systems**. 7. ed. Pearson, © 2016. Há versões globais, impressas e digitais com datas/ISBNs distintos.

- [Catálogo oficial Pearson e sumário](https://www.pearson.com/en-us/subject-catalog/p/Elmasri-Fundamentals-of-Database-Systems-Instant-Access-7th-Edition/P200000003546).
- [Sumário oficial da 7ª edição global em PDF](https://www.pearson.de/media/muster/toc/toc_9781292097626.pdf).
- [Slides de autoria Elmasri/Navathe, capítulo 10 da 5ª edição, hospedados pela Purdue University](https://www.cs.purdue.edu/homes/bb/cs448_Spring2014/lecture-files/pdf/ch10-Functional%20Dependencies%20and%20Normalization%20for%20Relational%20Databases.pdf).

**Natureza:** catálogo/sumário oficial da obra; material didático dos autores em hospedagem universitária, aberto e consultado.  
**Roteiro de leitura na 7ª edição:** capítulo 5, modelo e restrições; capítulo 9, mapeamento ER/EER; capítulo 14, DFs e normalização; capítulo 15, algoritmos e outras dependências.  
**Limite:** não se afirma consulta integral ao livro. A numeração do capítulo 10 dos slides da 5ª edição não deve ser transportada para a 7ª. Os slides foram consultados para conferir a relação entre semântica, anomalias, DFs e junção sem perda; catálogo e sumário orientam a leitura dos arquivos 01, 03 e 04.

### F04 — Carlos Alberto Heuser

HEUSER, Carlos Alberto. **Projeto de banco de dados**. 6. ed. Porto Alegre: Bookman, 2009. Série Livros Didáticos Informática UFRGS, v. 4.

- [Registro bibliográfico Google Books](https://books.google.com/books/about/Projeto_de_banco_de_dados_Volume_4_da_S.html?id=UKtB7_MnWQMC).
- [Material “Transformações entre modelos”, transparências de Heuser, hospedado no IFRN](https://docente.ifrn.edu.br/josecunha/disciplinas/ambiente-de-programacao-e-banco-de-dados/pdfs/transformacoes-entre-modelos).
- [Plano de ensino do próprio autor na UFRGS](https://www.inf.ufrgs.br/~heuser/inf01006/progrnovo.pdf).

**Natureza:** referência de livro; transparências e plano do autor localizados pela busca.  
**Aplicação:** referência brasileira para projeto conceitual, lógico e transformação entre modelos.  
**Limite:** o buscador expôs trechos das transparências e do plano; a abertura direta desses PDFs falhou nesta consulta. Não se atribuem citações literais ou páginas específicas do livro a uma leitura que não ocorreu. O registro Google Books apresentou descrição promocional incoerente com o título; essa descrição foi descartada. Os exemplos da aula são próprios.

### F05 — C. J. Date

DATE, C. J. **An Introduction to Database Systems**. 8. ed. Pearson/Addison-Wesley, © 2004; lançamento do ISBN consultado em 22 jul. 2003.

- [Catálogo e sumário oficiais Pearson, ISBN 9780321197849](https://www.pearson.com/en-nz/subject-catalog/p/introduction-to-database-systems-an/P200000003393/9780321197849).

**Natureza:** catálogo e sumário oficiais.  
**Roteiro:** capítulo 9, integridade; capítulo 11, dependências funcionais; capítulo 12, 1FN, 2FN, 3FN e BCNF; capítulo 13, formas superiores.  
**Limite:** utilizado para identificação bibliográfica e roteiro, sem alegar acesso integral ao livro. Citado nos arquivos 02, 03 e 04.

## 3. Firebird 5 — documentação oficial

| Código | Fonte e link direto | Conteúdo utilizado |
| --- | --- | --- |
| F06 | [Language Reference 5.0 — documento integral](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html) | Referência geral e conferência de versão |
| F07 | [5.4 TABLE / CREATE TABLE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html) | Sintaxe, identity, DEFAULT, PK, FK, UNIQUE, NOT NULL, CHECK e ações referenciais |
| F08 | [Capítulo 3 — Data Types and Subtypes](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes.html) | Tipos e tamanhos usados no dicionário |
| F09 | [5.18 Comments / COMMENT ON](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-comment.html) | Comentários de tabelas e colunas em RDB$DESCRIPTION |
| F10 | [D.30 RDB$RELATIONS](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref-appx04-relations.html) | Tabelas, views, nomes, flag de sistema e descrições |
| F11 | [D.32 RDB$RELATION_FIELDS](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref-appx04-relfields.html) | Campos, posição, nulabilidade, padrão, identity e origem do domínio |
| F12 | [D.11 RDB$FIELDS](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref-appx04-fields.html) | Tipo, subtipo, precisão, escala, tamanho e atributos de domínio |
| F13 | [D.31 RDB$RELATION_CONSTRAINTS](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref-appx04-relconstr.html) | Restrições e índices associados |
| F14 | [D.29 RDB$REF_CONSTRAINTS](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref-appx04-refconstr.html) | Chave de destino e regras de atualização/exclusão |

**Pontos técnicos conferidos:** PK pode ser composta; FK pode apontar para PK ou UNIQUE; UNIQUE de uma coluna permite vários NULLs; CHECK rejeita FALSE, sem impor presença; NO ACTION é o padrão das ações de FK; CASCADE, SET NULL e SET DEFAULT continuam sujeitos à integridade; identity não é, por si só, uma declaração de chave.

Os exemplos SQL foram elaborados para o esquema didático e confrontados com a documentação. Não foi realizada execução em uma instância Firebird 5; a validação em laboratório permanece indicada no arquivo 05.

## 4. Fontes secundárias solicitadas

### F15 — DevMedia

[Normalização e desnormalização de dados](https://www.devmedia.com.br/normalizacao-e-desnormalizacao-de-dados/24345).

Consulta complementar sobre objetivos da normalização e troca entre redundância e custo de consulta. A aula acrescenta a necessidade de medição e sincronização; não assume que reduzir junções sempre melhora desempenho. Não é referência normativa para particularidades do Firebird.

### F16 — Wikipedia

- [Database normalization](https://en.wikipedia.org/wiki/Database_normalization).
- [First normal form](https://en.wikipedia.org/wiki/First_normal_form).
- [Boyce–Codd normal form](https://en.wikipedia.org/wiki/Boyce%E2%80%93Codd_normal_form).
- [Modelo entidade relacionamento](https://pt.wikipedia.org/wiki/Modelo_entidade_relacionamento).

Consultas de apoio e navegação histórica/bibliográfica. As definições e os comandos SQL foram ancorados nas fontes primárias e oficiais indicadas acima. A síntese principal não depende de uma definição isolada dessas páginas.

## 5. Mapa dos arquivos

| Arquivo | Conteúdo | Fontes principais |
| --- | --- | --- |
| [01-modelo-logico-mapeamento.md](01-modelo-logico-mapeamento.md) | Níveis de projeto e mapeamento do DER | F01, F03, F04 |
| [02-chaves-integridade.md](02-chaves-integridade.md) | Chaves, restrições e ações de FK | F02, F05, F06, F07 |
| [03-anomalias-dependencias.md](03-anomalias-dependencias.md) | Anomalias e dependências | F02, F03, F05 |
| [04-normalizacao-1fn-2fn-3fn.md](04-normalizacao-1fn-2fn-3fn.md) | Biblioteca até 3FN, BCNF e desnormalização | F01, F02, F03, F05, F15, F16 |
| [05-dicionario-de-dados-firebird.md](05-dicionario-de-dados-firebird.md) | Dicionário, DDL e catálogo | F07–F14 |
| [06-erros-comuns.md](06-erros-comuns.md) | Diagnóstico e correções | F02, F07, F09, F11 |
| [07-quiz-e-exercicios.md](07-quiz-e-exercicios.md) | 15 questões e 3 exercícios com gabaritos | Exemplos autorais apoiados em F02 e F07 |

## 6. Delimitação pedagógica

A biblioteca é um recorte para estudar modelo lógico, dependências e metadados. Não é um sistema completo de gestão de acervo. A expansão para exemplares, reservas, múltiplos itens por operação, renovação e disponibilidade exige requisitos próprios. Não se confunde conformidade com 3FN com cobertura total do negócio.

Não foram reproduzidos capítulos de livros nem exercícios de terceiros. As tabelas, regras do recorte, enunciados, alternativas, gabaritos e SQL são construções didáticas para esta aula.
