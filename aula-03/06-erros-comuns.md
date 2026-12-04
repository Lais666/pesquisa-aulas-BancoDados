# Aula 3 — Erros comuns e como corrigi-los

Use este material para revisão do projeto e discussão em sala. Os exemplos seguem o [modelo da biblioteca](01-modelo-logico-mapeamento.md).

| Erro | Por que causa problema | Correção |
| --- | --- | --- |
| Criar tabelas diretamente a partir da tela | Telas agrupam informações de vários fatos | Definir entidades, relacionamentos, chaves e dependências |
| Colocar FK do 1:N no lado 1 | Uma coluna não representa vários filhos | Colocar ID_EDITORA em LIVRO, lado N |
| Usar lista separada por vírgula | Dificulta busca, validação e referência individual | Tabela de associação ou de atributo multivalorado |
| Criar AUTOR1, AUTOR2, AUTOR3 | Limita quantidade e repete estrutura | AUTOR + LIVRO_AUTOR |
| Confundir atributo composto e multivalorado | Endereço com partes é diferente de vários telefones | Decompor endereço em colunas; telefones em tabela própria |
| Declarar 1:1 apenas com FK | Sem unicidade, vários filhos podem apontar ao mesmo pai | FK + UNIQUE, com nulabilidade apropriada |
| Tratar nome como chave | Homônimos e mudanças quebram identificação | Identificador estável; nome como atributo |
| Adicionar ID e declarar “normalizado” | Um ID não elimina dependências entre os outros campos | Examinar todas as DFs e candidatas |
| Examinar só a PK na 2FN | Outra candidata composta pode ter dependências parciais | Analisar todas as candidatas |
| Dizer que PK simples garante 3FN | Dependências transitivas continuam possíveis | Separar fatos como aluno e editora |
| Duplicar NOME_EDITORA em cada livro | Atualizações podem gerar nomes divergentes | Manter nome em EDITORA e FK em LIVRO |
| Criar ID na associativa e esquecer o par | IDs diferentes passam a permitir o mesmo vínculo repetido | PK composta ou UNIQUE(ID_LIVRO, ID_AUTOR) |
| Usar o par aluno–livro como PK do histórico | Impede novo empréstimo do mesmo livro pelo mesmo aluno | ID_EMPRESTIMO; regra temporal modelada separadamente |
| Confundir livro com exemplar | ISBN não identifica a cópia física emprestada | Em sistema real, modelar EXEMPLAR |
| Inferir DF pela amostra | Dados atuais podem coincidir sem regra permanente | Confirmar regras válidas para todo estado permitido |
| Separar tudo em tabelas sem ligação | A reconstrução pode perder fatos ou criar combinações espúrias | Verificar junção sem perda e preservação de dependências |
| Apagar a FK depois de separar as tabelas | Perde-se o vínculo entre os fatos | Manter FKs adequadas |
| Repetir identificador como FK e chamar de desnormalização | A FK repetida é necessária para representar o relacionamento | Distinguir referência de duplicação de dados descritivos |
| Usar CASCADE em qualquer FK | Pode apagar histórico de operações | Definir política por relacionamento |
| Entender NO ACTION como “aceitar órfão” | A alteração falha se violar a referência | Distinguir ausência de propagação de ausência de validação |
| Usar SET NULL em FK NOT NULL | As duas regras são incompatíveis quando a ação for necessária | Permitir NULL ou escolher outra ação |
| Usar SET DEFAULT sem pai correspondente | O valor padrão também é validado pela FK | Definir padrão referencial válido |
| Usar CHECK como substituto de NOT NULL | UNKNOWN não é rejeitado pelo CHECK | Combinar presença obrigatória e predicado |
| Usar UNIQUE e presumir “obrigatório” | UNIQUE de uma coluna aceita múltiplos NULLs no Firebird | Acrescentar NOT NULL quando o campo for obrigatório |
| Usar DEFAULT para corrigir todo valor inválido | DEFAULT não valida e não substitui automaticamente NULL explícito | Aplicar NOT NULL, CHECK e validação apropriada |
| Guardar matrícula, CPF ou ISBN como número por aparência | Não são medidas; formato e zeros podem importar | Tipo textual e regras de padronização |
| Guardar data como VARCHAR | Comparação e ordenação ficam dependentes do formato | DATE ou TIMESTAMP segundo o significado |
| Usar FLOAT para dinheiro | Aproximação binária pode comprometer resultados exatos | NUMERIC/DECIMAL com precisão e escala adequadas |
| Desnormalizar por intuição | Pode aumentar custo de escrita e inconsistência sem ganho | Medir e definir sincronização |
| Criar índice igual ao de uma restrição | PK, UNIQUE e FK já têm índices de suporte no Firebird | Consultar catálogo/plano antes de criar outro |
| Dizer que COMMENT ON faz validação | Comentário não é restrição executável | Implementar regra e também documentá-la |
| Editar RDB$ diretamente | Pode danificar a consistência dos metadados | Usar CREATE/ALTER/DROP e COMMENT ON |
| Confundir tamanho em caracteres com bytes | UTF8 pode ocupar vários bytes por caractere | Registrar unidade no dicionário |
| Ligar RDB$FIELDS pelo nome visível da coluna | FIELD_NAME em RDB$FIELDS representa o domínio interno | Ligar RF.RDB$FIELD_SOURCE a F.RDB$FIELD_NAME |
| Contar empréstimos após JOIN com autores usando COUNT(*) | Um livro com dois autores multiplica as linhas | Contar na tabela de operações ou controlar a multiplicação |

## Perguntas para revisão em dupla

1. Qual fato uma linha representa?
2. Quais candidatas foram identificadas?
3. Cada atributo descreve a chave inteira, conforme as dependências do domínio?
4. Onde estão as dependências transitivas?
5. As FKs e a nulabilidade refletem o DER?
6. O que acontece com os filhos ao excluir o pai?
7. O dicionário e o DDL descrevem as mesmas regras?
8. Quais regras ainda dependem de aplicação ou transações?

As particularidades de UNIQUE, CHECK, índices e ações referenciais foram conferidas na [documentação oficial de tabelas do Firebird 5](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html). Metadados e comentários: [RDB$RELATION_FIELDS](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref-appx04-relfields.html), [COMMENT ON](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-comment.html). Teoria: [Codd, 1971](https://forum.thethirdmanifesto.com/wp-content/uploads/asgarosforum/987737/00-efc-further-normalization.pdf). Bibliografia: [fontes.md](fontes.md).
