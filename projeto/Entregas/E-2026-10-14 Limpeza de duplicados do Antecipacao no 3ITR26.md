---
data: 2026-10-14
modulo: Projeto tabela / dados (planning_items)
fase: —
itens: []
---

Operação de **dados em produção**, sem código de produto. O projeto novo **"3ITR26"** (criado em 2026-10-13) recebeu por engano, numa carga de 2026-10-14 às 11:09, a lista inteira do projeto **"Planejamento | Antecipação 30.06"**. Pedido do Eduardo: levantar as duplicidades, fazer cópia dos dados e deixar no 3ITR26 só os itens dele.

## Acesso ao banco
O MCP do Supabase desta máquina aponta para **outro projeto Supabase (vazio)**, não para o banco do app. O acesso foi pelo `.env` local (`DATABASE_URL`, gitignored) via `psycopg2`, como já registrado em [[E-2026-07-16 Modelo tabela (datagrid vanilla), dashboard, densidade e slug]]. Leituras feitas em conexão `readonly`.

## Levantamento
| 3ITR26 antes | Itens | Diagnóstico |
|---|---|---|
| Carregados em 13/10 (5 lotes) | 78 | **Legítimos** — referências "3ITR" (62) e "3ITR26" (16); nenhum casa com o Antecipação. Último `updated_at` antes da carga errada → não foram tocados por ela. |
| Carregados em 14/10 às 11:09 (lote único) | 5.814 | **Duplicados** — 100% casam pela chave (`#`+Referência+Grupo+Empresa) com o Antecipação, que tem exatamente 5.814 itens, nas mesmas 4 referências. |

- Dos 5.814: **5.614 idênticos**; **200** diferiam só no horário de `data_solicitacao` (arredondamento da importação; 32 mudavam o dia por fuso); **1** com `observacoes` nula vs vazia.
- Às 11:17 (8 min depois) **5.517 itens do Antecipação foram atualizados** — tudo indica que a carga foi refeita no projeto certo. Antecipação ficou íntegro e em dia.
- Nenhuma FK nem trigger aponta para `planning_items` → remoção sem efeito em cascata.
- **Causa:** a carga não tem trava contra planilha no projeto errado → [[I-0019 Protecao contra importar planilha no projeto errado]].

## Cópia de segurança (antes de apagar) — ver [[D-0014 Copia de seguranca antes de operacao destrutiva em producao]]
Tabela `planning_items` **inteira** (12.000 linhas, todos os projetos):
- **Local:** `_backup_local/2026-10-14_3ITR26_dedup/` (gitignored) — `planning_items_todos.json/.csv`, `projects.json/.csv`, `_manifest.json` (linhas + sha256) e `levantamento_duplicados_3ITR26.csv` (id apagado ↔ id correspondente no Antecipação).
- **No banco:** `backup.planning_items_20261014` (12.000 linhas), no schema novo `backup` — fora do schema exposto pela API, com `revoke` para `anon`/`authenticated`.

## Remoção
Script único em transação: apagou por `id` só os itens do 3ITR26 que casam pela chave com o Antecipação (todos do lote de 11:09) e **só fez commit** se: 5.814 apagados, 78 restantes, restantes apenas com referência "3ITR"/"3ITR26", Antecipação com 5.814 e zero duplicados remanescentes. Todas as condições bateram.

## Verificação (conexão nova, após o commit)
| Projeto | Itens agora | No backup |
|---|---|---|
| 3ITR26 | 78 | 5.892 |
| Planejamento \| Antecipação 30.06 | 5.814 | 5.814 |
| 2ITR26 | 294 | 294 |

Não verificado no browser (quem estiver com o 3ITR26 aberto precisa recarregar). `git status` limpo — backup fora do versionamento.

## Como desfazer
```sql
insert into public.planning_items overriding system value
select * from backup.planning_items_20261014
where project_id = (select id from public.projects where name = '3ITR26')
  and id not in (select id from public.planning_items);
```
Descartar o backup após validação: [[I-0020 Descartar backup de planning_items apos validar o 3ITR26]].
