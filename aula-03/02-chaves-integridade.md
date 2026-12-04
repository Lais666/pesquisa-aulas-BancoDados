# Aula 3 — Chaves e integridade no Firebird 5

## 1. Identificar não é apenas numerar

| Conceito | Explicação simples | Exemplo |
| --- | --- | --- |
| Superchave | Conjunto que identifica uma linha, mesmo contendo atributos dispensáveis | (ID_ALUNO, NOME) identifica, mas NOME é dispensável |
| Chave candidata | Superchave mínima: remover qualquer componente faz perder a identificação garantida | ID_ALUNO e MATRICULA, sob as regras da aula |
| Chave primária — PK | Candidata escolhida como identificador principal | ALUNO.ID_ALUNO |
| Chave alternativa | Candidata não escolhida como PK | ALUNO.MATRICULA, protegida por UNIQUE e NOT NULL |
| Chave estrangeira — FK | Coluna(s) que referencia(m) chave primária ou única de outra tabela, ou da própria tabela | EMPRESTIMO.ID_ALUNO |
| Chave composta | Chave com mais de uma coluna | PK de LIVRO_AUTOR: (ID_LIVRO, ID_AUTOR) |
| Chave natural | Identificador com significado no negócio | MATRICULA; ISBN de edição no recorte |
| Chave substituta — surrogate | Identificador criado para o banco, sem significado de negócio | ID_ALUNO gerado por identity |

“Mínima” significa sem atributo dispensável, não “com o menor número de caracteres”. Uma candidata pode ter duas colunas mesmo que outra tenha uma. Nome de pessoa não é uma boa candidata: homônimos existem. Uma FK não precisa ser única, e uma coluna pode ser simultaneamente PK e FK.

A teoria de dependências e normalização considera **todas as chaves candidatas**, não somente a PK. A definição de 2FN do relatório original já inclui esse cuidado. [Codd, 1971, seção 2.5](https://forum.thethirdmanifesto.com/wp-content/uploads/asgarosforum/987737/00-efc-further-normalization.pdf).

## 2. Natural ou substituta?

Use uma natural como PK quando ela for estável, pequena, obrigatória e de unicidade bem definida. Prefira substituta quando o identificador de negócio puder mudar, for muito extenso, sensível ou depender de integração externa.

A substituta simplifica referências, mas **não substitui a unicidade do negócio**. Criar ID_ALUNO e esquecer UNIQUE(MATRICULA) permite dois cadastros com a mesma matrícula. Identity gera valores; PRIMARY KEY garante a identificação. Não prometa numeração sem lacunas.

## 3. Restrições: o que cada uma protege

| Restrição | Garantia | Aplicação |
| --- | --- | --- |
| PRIMARY KEY | Identificação única e não nula; uma PK por tabela, possivelmente composta | PK(ID_LIVRO, ID_AUTOR) |
| UNIQUE | Unicidade dos valores segundo as regras SQL de NULL | Matrícula única |
| NOT NULL | Presença obrigatória de valor | Nome e data de empréstimo |
| FOREIGN KEY | Referência válida à chave de destino | Aluno do empréstimo existe |
| CHECK | Predicado sobre os valores aceitos | Previsão não anterior ao empréstimo |
| DEFAULT | Valor usado quando omitido ou solicitado com DEFAULT; não é validação | DT_EMPRESTIMO DEFAULT CURRENT_DATE |

No Firebird 5, UNIQUE de uma coluna permite vários NULLs. Para representar uma candidata obrigatória, combine UNIQUE com NOT NULL. Em UNIQUE composta, NULL segue regras específicas: não suponha que toda combinação contendo NULL pode repetir. CHECK aceita resultado TRUE ou UNKNOWN e rejeita FALSE; por isso, CHECK(ANO_PUBLICACAO >= 1450) não substitui NOT NULL. PK, UNIQUE e FK recebem índices de suporte automaticamente. [Firebird 5, CREATE TABLE, restrições](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html#fblangref50-ddl-tbl-constraints).

## 4. Integridade referencial

Se EMPRESTIMO.ID_ALUNO = 7, deve existir o aluno 7. Uma FK anulável pode representar ausência de vínculo; as FKs de EMPRESTIMO da aula são obrigatórias. Em chaves compostas, referencie o conjunto completo, respeitando correspondência e ordem das colunas. Use tipos compatíveis; neste projeto as FKs têm exatamente o tipo das respectivas PKs.

A referência pode apontar para UNIQUE, não apenas para PK. Prefira um destino obrigatório e estável para evitar ambiguidades de negócio.

### Ações ON DELETE e ON UPDATE

São ações na tabela dependente disparadas por exclusão do pai ou alteração de sua chave referenciada. Alterar apenas o nome do pai não dispara ON UPDATE da FK.

| Ação | Ao excluir o pai | Ao alterar a chave do pai | Condição de uso |
| --- | --- | --- | --- |
| NO ACTION | Não remove nem altera dependentes; operação falha se houver referência inválida | Bloqueia alteração incompatível | Padrão; adequada para preservar histórico |
| CASCADE | Exclui dependentes atingidos | Propaga o novo identificador | Usar quando o ciclo de vida justificar |
| SET NULL | Esvazia a FK | Esvazia a FK | Colunas devem aceitar NULL |
| SET DEFAULT | Coloca o padrão da FK | Coloca o padrão da FK | Padrão deve produzir referência válida ou NULL permitido |

SET DEFAULT usa o padrão existente quando a restrição foi definida. As ações continuam sujeitas às demais restrições. NO ACTION não autoriza órfãos; CASCADE não é uma “limpeza segura” para qualquer relacionamento. [Firebird 5, ações de FK](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-ddl-tbl-constraints-fkactions).

**Política da biblioteca:** NO ACTION para exclusões e alterações de chaves em todas as FKs do DDL. Um aluno ou livro com empréstimos permanece referenciado. A retirada de uma associação LIVRO_AUTOR é feita explicitamente. Identificadores internos não devem mudar rotineiramente. Outra política pode usar CASCADE apenas na associação de autoria, após análise do negócio.

## 5. Fragmentos SQL e efeitos esperados

Execute o esquema completo do [dicionário](05-dicionario-de-dados-firebird.md) antes destes exemplos independentes.

```sql
-- Duas FKs não bastam: a PK composta impede repetir o mesmo par.
INSERT INTO LIVRO_AUTOR (ID_LIVRO, ID_AUTOR) VALUES (10, 1);
-- Só funciona se livro 10 e autor 1 existirem.

-- Erro de FK se o aluno 999999 não existir.
INSERT INTO EMPRESTIMO
  (ID_ALUNO, ID_LIVRO, DT_EMPRESTIMO, DT_PREVISTA)
VALUES (999999, 10, DATE '2026-11-01', DATE '2026-11-08');

-- Erro de CHECK: previsão anterior ao empréstimo.
INSERT INTO EMPRESTIMO
  (ID_ALUNO, ID_LIVRO, DT_EMPRESTIMO, DT_PREVISTA)
VALUES (1, 10, DATE '2026-11-10', DATE '2026-11-08');
```

As duas inserções de erro pressupõem os demais cadastros existentes. Para isolar o CHECK no último comando, aluno 1 e livro 10 precisam existir.

Exemplo alternativo de sintaxe, **não executar como alteração do esquema da aula**:

```sql
FOREIGN KEY (ID_EDITORA) REFERENCES EDITORA (ID_EDITORA)
  ON UPDATE CASCADE ON DELETE SET NULL
```

Esse exemplo exigiria LIVRO.ID_EDITORA anulável. A política escolhida para a aula exige editora e usa NO ACTION.

## 6. Limite da FK

Uma FK garante existência; não garante que o aluno esteja apto a emprestar nem que um exemplar esteja disponível. Regras envolvendo várias linhas ou concorrência exigem modelagem e controle transacional próprios. Normalização, restrições e transações resolvem problemas complementares.

Aprofundamento em integridade e dependências: [Date, 8ª edição, catálogo oficial](https://www.pearson.com/en-nz/subject-catalog/p/introduction-to-database-systems-an/P200000003393/9780321197849). Lista comentada: [fontes.md](fontes.md).
