# Fontes — Aula 2: Modelagem conceitual, MER e DER

**Data da pesquisa na Web:** 4 de dezembro de 2026.  
**Público:** SENAI — Desenvolvimento de Sistemas. SGBD de referência: Firebird.

## 1. Critério de uso e limites

Esta pesquisa combina artigo fundador, bibliografia de referência, materiais universitários, artigos acadêmicos e documentação oficial de ferramentas. As explicações foram redigidas como síntese didática; o caso da Biblioteca Escolar, os exemplos específicos, o quiz e os exercícios são autorais.

Foram consultadas páginas públicas, resultados indexados e materiais acessíveis pela Web. Não se declara leitura integral dos livros comerciais de Elmasri/Navathe ou Heuser: a pesquisa verificou apresentação e sumário oficiais e utilizou material didático de Elmasri/Navathe disponibilizado em universidade. Edições diferentes organizam capítulos e símbolos de maneiras diferentes; não foram inventadas páginas de livros não consultadas.

DevMedia e Wikipedia foram consultadas como fontes complementares solicitadas. As definições técnicas se apoiam prioritariamente nas fontes primárias e acadêmicas. Não foi adotada a formulação da DevMedia que aproxima a origem do MER da teoria de Codd: o modelo ER de Chen e o modelo relacional são propostas distintas, embora relacionadas no projeto de bancos.

Símbolos apresentados como “Chen” incluem convenções de suas extensões didáticas, não apenas o repertório original de 1976. Crow's Foot/IE também possui variantes. Os pares min–máx junto à entidade que participa foram distinguidos explicitamente dos marcadores nas extremidades de Crow's Foot.

## 2. Referências fundamentais

### F01 — Chen, 1976 — artigo fundador

CHEN, Peter Pin-Shan. **The entity-relationship model—toward a unified view of data**. ACM Transactions on Database Systems, v. 1, n. 1, p. 9–36, março de 1976. DOI: 10.1145/320434.320440.

- [Registro e acesso na ACM](https://doi.org/10.1145/320434.320440).
- [Versão de trabalho de 1976 preservada pelo MIT](https://dspace.mit.edu/entities/publication/5f4dcb94-111c-4368-8374-cec8842dee1d).
- [Página de publicações do autor](https://csc.lsu.edu/~chen/papers.html).

**Uso:** origem e objetivo semântico do modelo ER e distinção em relação à implementação. O item do MIT é um relatório de trabalho, não uma edição bibliográfica idêntica ao artigo da revista.

### F02 — Elmasri e Navathe — livro de referência

ELMASRI, Ramez; NAVATHE, Shamkant B. **Fundamentals of Database Systems**. 7th ed. Pearson, 2016.

- [Apresentação e sumário oficiais da Pearson](https://www.pearson.com/en-us/subject-catalog/p/fundamentals-of-database-systems/P200000003546).
- [Sumário da edição global, hospedado pela Pearson](https://www.pearson.de/media/muster/toc/toc_9781292097626.pdf).

**Uso:** organização de ER, EER e mapeamento relacional; referência para aprofundamento. A página comercial também apresenta atualizações posteriores e outros ISBNs. Na 7ª edição, os capítulos 3 e 4 tratam de ER e EER; o capítulo 9 trata de mapeamento. Não se presume que a numeração seja igual na 6ª edição.

### F03 — Material didático de Elmasri e Navathe — ER

ELMASRI, Ramez; NAVATHE, Shamkant. **Data Modeling Using the Entity-Relationship (ER) Model**. Material didático da 6ª edição, copyright 2011, Pearson.

- [PDF disponibilizado pela Cleveland State University](https://cis.csuohio.edu/~sschung/cis430/Elmasri_6e_Ch07.pdf).

**Uso:** entidade, atributos, relacionamentos, chaves, entidade fraca e etapas de projeto. São slides, não o texto integral do livro. Foram consultados via extração textual da Web; algumas figuras não aparecem integralmente nessa extração.

### F04 — Heuser — livro de referência brasileiro

HEUSER, Carlos Alberto. **Projeto de Banco de Dados**. 7ª edição.

- [Apresentação oficial da obra e informações sobre a edição](https://projbd.heuser.pro.br/).

**Uso:** separação entre modelagem conceitual e projeto lógico; abordagem ER e transformação para esquema relacional; construção e validação de modelos. A referência da 7ª edição é identificada pelo site do autor. Não se atribuem a ela ano, editora ou páginas não verificados. Para uma referência bibliográfica completa em trabalho formal, copiar os dados da ficha catalográfica do exemplar efetivamente utilizado.

## 3. Artigos acadêmicos e material universitário

### F05 — Validade estrutural do DER

DULLEA, James; SONG, Il-Yeol; LAMPROU, Ioanna. **An analysis of structural validity in entity-relationship modeling**. Data & Knowledge Engineering, v. 47, p. 167–205, 2003. DOI: 10.1016/S0169-023X(03)00049-1.

- [DOI](https://doi.org/10.1016/S0169-023X(03)00049-1).
- [Texto disponibilizado em domínio acadêmico da Drexel](https://cci.drexel.edu/faculty/song/publications/p_DKE_03_Validity.pdf).

**Uso:** importância de analisar mínimos, máximos e grau conjuntamente, inclusive em recursivos e ternários. A publicação é de 2003; 2002 é o ano de aceitação informado no artigo.

### F06 — Requisitos, processos e dados

BRANDT, Mariana Baptista; VIDOTTI, Silvana Aparecida Borsetti Gregório. **Arquitetura da informação para processos de negócio e modelagem de banco de dados: aproximações possíveis**. Em Questão, v. 30, 2024. DOI: 10.1590/1808-5245.30.131304.

- [Artigo no SciELO](https://www.scielo.br/j/emquestao/a/CBWr6FsLyLbfQPVn4mv3yxd/?lang=pt).
- [DOI](https://doi.org/10.1590/1808-5245.30.131304).

**Uso:** contextualizar a correspondência entre informações de negócio, processos e atributos; apoiar a importância de entender o domínio antes de implementar.

### F07 — MER estendido e herança

UNIVERSITY OF CAPE TOWN. **Chapter 7. Enhanced Entity-Relationship Modelling**. Notas de ensino.

- [Capítulo público](https://www.cs.uct.ac.za/mit_notes/database/htmls/chp07.html).

**Uso:** especialização/generalização, herança e restrições de cobertura e exclusividade. Material universitário de apoio; não substitui a bibliografia principal.

## 4. Fontes complementares solicitadas

### F08 — DevMedia

DEVMEDIA. **Conceitos de MER e DER — SQL Server 2008 — Parte 1**.

- [Artigo](https://www.devmedia.com.br/conceitos-de-mer-e-der-sql-server-2008-parte-1/18383).

**Uso:** linguagem introdutória em português e comparação de explicações sobre MER/DER. O produto citado no título não restringe os conceitos àquele SGBD. Texto complementar, com ressalva histórica indicada no início deste arquivo.

### F09 — Wikipedia

WIKIPEDIA. **Modelo entidade relacionamento**; **Entity–relationship model**.

- [Verbete em português](https://pt.wikipedia.org/wiki/Modelo_entidade_relacionamento).
- [Verbete em inglês](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model).

**Uso:** consulta complementar de terminologia, histórico e variantes gráficas. Os verbetes são colaborativos e mutáveis; afirmações centrais foram confrontadas com fontes acadêmicas.

## 5. Documentação oficial das ferramentas

### F10 — brModelo Web

- [Página do projeto](https://www.brmodeloweb.com/).
- [Documentação oficial](https://docs.brmodeloweb.com/).

**Uso:** modelagem conceitual/lógica, operações do canvas e conversão de projeto. A documentação identifica o projeto como aberto e mantido por voluntários, e alerta que conteúdos podem mudar. As instruções do material se referem à versão Web; não são uma transcrição de menus do desktop.

### F11 — draw.io / diagrams.net

- [Página oficial do editor](https://www.drawio.com/).
- [Aplicação Web](https://app.diagrams.net/).
- [Crow's foot notation for ER diagrams — resultado oficial indexado](https://www2.drawio.com/blog/crows-foot-notation).
- [Entity Relationship Diagrams (ERDs) with draw.io — tutorial do fornecedor](https://drawio-app.com/blog/entity-relationship-diagrams-with-draw-io/).
- [Aplicativo desktop e uso offline](https://www.drawio.com/docs/security/desktop-secure-diagrams/).

**Uso:** gratuidade do editor, biblioteca Entity Relation, conectores e opções de trabalho. A página de Crow's Foot foi encontrada pela busca com trechos indexados, mas sua abertura direta retornou erro na ferramenta; o tutorial alternativo do fornecedor foi aberto. Integrações comerciais, como as de plataformas corporativas, não devem ser confundidas com o editor Web gratuito.

### F12 — dbdiagram.io

- [Introdução e distinção entre recursos gratuitos e pagos](https://docs.dbdiagram.io/).
- [Nota oficial: relações opcionais e obrigatórias no plano gratuito](https://docs.dbdiagram.io/release-notes/2025-03-zero-to-many-relationship-relationship-color/).

**Uso:** DBML, geração de diagramas por texto e opcionalidade de referências. Não se afirma suporte de exportação direta para Firebird. Limites numéricos do plano gratuito não foram fixados no material, pois podem mudar.

### F13 — DBeaver

- [DBeaver Community — edição gratuita](https://dbeaver.io/).
- [ER Diagrams — documentação do projeto](https://github.com/dbeaver/dbeaver/wiki/ER-Diagrams).
- [Diagramas personalizados](https://dbeaver.com/docs/dbeaver/Custom-Diagrams/).

**Uso:** visualização e exploração de esquemas e referências; distinção entre Community e PRO. Não se promete edição avançada ou todos os formatos de exportação na versão gratuita. O acesso ao servidor Firebird exige configuração compatível de servidor, driver e credenciais no laboratório.

## 6. Firebird: referência para a etapa posterior

### F14 — Firebird 5.0 Language Reference

FIREBIRD PROJECT. **Firebird 5.0 Language Reference**.

- [Referência oficial HTML](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html).
- [Referência oficial PDF](https://www.firebirdsql.org/file/documentation/pdf/en/refdocs/fblangref50/firebird-50-language-reference.pdf).

**Uso:** ponte entre regras conceituais e restrições relacionais, incluindo PRIMARY KEY, FOREIGN KEY e NOT NULL. A aula não pressupõe que o laboratório esteja na versão 5.0: adaptar a implementação à versão instalada. Não foi executado SQL nem testada conexão a um servidor.

## 7. Mapa de cobertura

| Arquivo | Conteúdo | Fontes principais |
|---|---|---|
| 01-niveis-e-mer.md | Níveis; MER e DER; importância de modelar; Firebird | F01–F04, F06, F14 |
| 02-entidades-atributos.md | Forte/fraca/associativa; atributos; identificadores; especialização | F02–F04, F07, F09 |
| 03-relacionamentos-cardinalidade.md | Grau, papéis, máximos, participação e tempo | F02–F05 |
| 04-notacoes-chen-pe-de-galinha.md | Símbolos, variantes e comparação de leituras | F01–F03, F09, F11 |
| 05-exemplo-biblioteca-e-passo-a-passo.md | Estudo autoral; DER; validação; ponte lógica; EXEMPLAR | Método apoiado em F02–F04 e F14 |
| 06-ferramentas-e-erros-comuns.md | Ferramentas; roteiros; revisão de erros | F05, F08, F10–F13 |
| 07-quiz-e-exercicios.md | 15 questões e três exercícios autorais com gabarito | Síntese dos materiais anteriores |

## 8. Convenções editoriais

Entidades aparecem no singular e em maiúsculas. Os nomes de atributos em tabelas explicativas usam acentos para legibilidade; nos esquemas relacionais de transição, usam identificadores sem acentos. Os códigos e nomes dos exemplos são fictícios. Os diagramas Mermaid são blocos textuais renderizáveis em leitores compatíveis; tabelas e descrições permitem compreender as mesmas regras sem esse recurso.
