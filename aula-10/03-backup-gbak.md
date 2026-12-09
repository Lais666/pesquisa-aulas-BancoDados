# Aula 10 — Backup, restauração e migração

**Alvo:** Firebird 5.0. Consulta em 09/12/2026. **[NÃO CONFIRMADO EM EXECUÇÃO]**: comandos conferidos documentalmente, sem backup/restore real nesta pesquisa. Cada caminho, alias e senha deve ser adaptado. Fontes: [índice](fontes.md).

## 1. O que está sendo protegido

gbak produz backup lógico; nbackup trabalha com páginas físicas. O objetivo do laboratório é demonstrar recuperação: um arquivo gerado, sozinho, não comprova que o serviço poderá voltar. Preserve também scripts, configuração, dependências externas e plano de contas/autenticação.

Os comandos abaixo são de terminal, não SQL. Não acrescente ponto e vírgula. `localhost:BIBLIOTECA` pressupõe um alias configurado em databases.conf no servidor. Crie os diretórios previamente; use nomes de backup novos. A senha SENHA_ADMIN é um marcador, não uma credencial real.

Fonte principal: [manual gbak](https://firebirdsql.org/file/documentation/html/en/firebirddocs/gbak/firebird-gbak.html).

**Operations Guide:** o [guia histórico InterBase 6](https://www.ibase.ru/files/interbase/ib6/OpGuide.pdf), capítulo 7, descreve backup transportável e migração por backup na versão de origem/restore na de destino. Ele está no [catálogo oficial](https://firebirdsql.org/en/reference-manuals/) como manual de InterBase 6, não Firebird 5. A sintaxe operacional abaixo foi conferida no manual atual do gbak; não foi importada do guia antigo.

## 2. Backup e restore para arquivo novo

```text
gbak -b -v localhost:BIBLIOTECA C:\backup\biblioteca_2026-12-09.fbk -user SYSDBA -pas SENHA_ADMIN
gbak -c -v C:\backup\biblioteca_2026-12-09.fbk localhost:C:\dados\biblioteca_teste.fdb -user SYSDBA -pas SENHA_ADMIN
```

| Opção | Significado |
|---|---|
| -b | -backup_database: gerar backup |
| -c | -create_database: restaurar criando banco inexistente |
| -r | -recreate_database: restaurar; substituir exige OVERWRITE |
| -user | Nome da conta; não abreviar para -u no gbak |
| -pas | Abreviação documentada de -password |
| -v | Relato de andamento; não é validação estrutural do banco |
| -role | Role usada para a operação |
| -fetch_password | Obter senha de arquivo protegido |
| -service | Executar via Services Manager, alterando o contexto dos arquivos |

Alternativa para proteger a senha na linha de comando:

```text
gbak -b localhost:BIBLIOTECA C:\backup\biblioteca_seguro.fbk -user SYSDBA -fetch_password C:\segredos\fb-password.txt
```

Proteja o arquivo por permissões do sistema operacional e não o inclua no repositório.

**Localização dos arquivos:** sem -service, o .fbk é aberto pelo processo gbak no computador onde ele roda; o .fdb indicado com host é acessado pelo servidor. Com Services Manager, os caminhos de backup/restore são interpretados no servidor. Não suponha que C: do cliente e C: do servidor sejam a mesma unidade.

## 3. -r não significa automaticamente sobrescrever

```text
gbak -r C:\backup\biblioteca_2026-12-09.fbk localhost:C:\dados\biblioteca_recriada.fdb -user SYSDBA -pas SENHA_ADMIN
```

Sem OVERWRITE, use destino inexistente. **Exemplo destrutivo, apenas para uma cópia descartável, depois de conferir o caminho e encerrar suas conexões:**

```text
gbak -r overwrite C:\backup\biblioteca_2026-12-09.fbk localhost:C:\dados\somente_copia_descartavel.fdb -user SYSDBA -pas SENHA_ADMIN
```

A forma longa é -recreate_database overwrite. O antigo -replace_database equivale ao modo com substituição e é depreciado. Não ensine -r como abreviação de replace. Durante o curso, prefira -c e outro nome.

## 4. Backup de streaming

O gbak reconhece os nomes especiais literais stdout e stdin. Exemplo para shell POSIX, com credenciais ISC_USER/ISC_PASSWORD configuradas previamente:

```sh
gbak -b localhost:BIBLIOTECA stdout | gbak -c stdin localhost:/srv/firebird/biblioteca_clone.fdb
```

No Windows, execute um pipeline binário equivalente em **cmd.exe**, com ambas as ferramentas no PATH e credenciais configuradas nesse processo:

```bat
gbak -b localhost:BIBLIOTECA stdout | gbak -c stdin localhost:C:\dados\biblioteca_clone.fdb
```

Não misture logs ao fluxo binário. Evite -v nesse exemplo; qualquer wrapper deve preservar stdout binário e separar diagnóstico. Não copie este pipeline para Windows PowerShell 5.1: a passagem por texto pode corromper dados binários. **[NÃO CONFIRMADO]** comportamento de todos os shells/versões do PowerShell; use arquivo intermediário se houver dúvida. Streaming economiza armazenamento intermediário, mas não deixa um .fbk retido para recuperação posterior.

## 5. nbackup: completo e incremental

Para banco local de arquivo único, executando no host do banco:

```text
nbackup -user SYSDBA -password SENHA_ADMIN -B 0 C:\dados\biblioteca.fdb C:\backup\bib_n0.nbk
nbackup -user SYSDBA -password SENHA_ADMIN -B 1 C:\dados\biblioteca.fdb C:\backup\bib_n1.nbk
nbackup -R C:\dados\biblioteca_nrestore.fdb C:\backup\bib_n0.nbk C:\backup\bib_n1.nbk
```

A restauração é para outro caminho inexistente e precisa da cadeia correta. Não intercambie .nbk e .fbk. Um incremental sem sua base e seus predecessores necessários não é recuperável. O executável nbackup é local; operações remotas equivalentes podem usar Services Manager. Não aplique esse roteiro a bancos multifile. Fonte: [manual nbackup, seções 3–5](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nbackup/firebird-nbackup.html).

Os modos -L/-N permitem coordenar uma cópia física com o banco em estado apropriado; -F é fixup de uma cópia restaurada, não o desbloqueio normal do original. Confundir -F com -N pode perder alterações do delta. Não faça cópia simples de .fdb em uso como se fosse backup consistente.

## 6. Migrar versão, plataforma ou ODS

Roteiro proposto:

1. Registrar versão do servidor, ODS, dialeto, charset, collations, plugins, UDRs e tamanho. Separar cópia de recuperação e ambiente de homologação.
2. Gerar backup lógico com o gbak adequado à origem, conectado ao servidor de origem.
3. Transferir o .fbk com verificação de integridade.
4. Restaurar com gbak/servidor da versão de destino, criando outro banco.
5. Validar estrutura e dados; executar consultas, procedures, triggers e testes de permissões.
6. Planejar a parada final, backup final e troca do alias; conservar o original para retorno controlado.

Firebird 5 cria ODS 13.1 e também pode abrir ODS 13.0 do Firebird 4, com limitações de funcionalidades. Backup/restore permite recriar no ODS do destino. Não existe promessa geral de downgrade: recursos/tipos novos podem impedir restauração em versão antiga. Fonte: [Release Notes 5.0](https://firebirdsql.org/file/documentation/release_notes/html/en/5_0/rlsnotes50.html).

Existe gfix -upgrade para a atualização menor documentada de ODS 13.0 para 13.1; não é um conversor universal de qualquer ODS. Para o projeto, use backup/restore e registre o ODS resultante. Fonte: [Quick Start 5](https://firebirdsql.org/file/documentation/html/en/firebirddocs/qsg5/firebird-5-quickstartguide.html).

O backup do banco BIBLIOTECA preserva seus metadados de autorização, mas **não substitui a migração das contas do banco de segurança**. Planeje isso separadamente, inclusive correspondência de nomes e plugins. Não basta renomear um .fdb antigo.

## 7. Validação com gfix e testes funcionais

Primeiro restaure em banco isolado e sem conexões de aplicação. Para diagnóstico estrutural sem mudanças:

```text
gfix -validate -full -no_update localhost:C:\dados\biblioteca_teste.fdb -user SYSDBA -password SENHA_ADMIN
```

-validate verifica estruturas; -full inclui registros; -no_update impede atualizações da validação. Sem esta última opção, a validação pode modificar estruturas. Não use -mend como manutenção preventiva: recuperação pode descartar dados. Fonte: [manual gfix, validação e recuperação](https://firebirdsql.org/file/documentation/html/en/firebirddocs/gfix/firebird-gfix.html).

No isql, depois da validação:

```sql
SELECT COUNT(*) AS LIVROS FROM LIVRO;
SELECT COUNT(*) AS ALUNOS FROM ALUNO;
SELECT COUNT(*) AS EMPRESTIMOS FROM EMPRESTIMO;
SELECT SUM(PRECO * ESTOQUE) AS VALOR_DISPONIVEL FROM LIVRO;
SHOW GRANTS;
```

Compare com um inventário do mesmo instante lógico do backup; contagens de produção coletadas depois podem divergir legitimamente. Verifique acentos, datas, valores monetários e amostras de relações. Gfix não valida regras de negócio nem comprova que o aplicativo consegue operar.

## 8. Evidência de recuperação

Proposta para entrega: registrar início/fim, comando sem segredo, versões, código de saída de cada processo, tamanho, hash, log, nome do banco restaurado e testes concluídos. Num pipeline, confira os dois processos: sucesso do último não prova sucesso do primeiro.

Defina RPO (quanto dado se aceita perder) e RTO (tempo de recuperação aceitável), retenção e cópia fora do host. Essa política é uma proposta de projeto, não uma configuração automática do Firebird.

