---
id: I-0020
status: aberto
prioridade: P3
frente: Dados / Infra
origem: "chat 2026-10-14"
---

# I-0020 — Descartar backup de planning_items após validar o 3ITR26

A limpeza de [[E-2026-10-14 Limpeza de duplicados do Antecipacao no 3ITR26]] deixou uma cópia integral de `planning_items` (12.000 linhas) em `backup.planning_items_20261014` e em `_backup_local/2026-10-14_3ITR26_dedup/`.

Quando o Eduardo/área confirmarem que o 3ITR26 (78 itens) e o Antecipação (5.814) estão corretos:
```sql
drop table backup.planning_items_20261014;
```
O schema `backup` pode ficar (convenção em [[D-0014 Copia de seguranca antes de operacao destrutiva em producao]]). A pasta local pode ser mantida ou apagada — está fora do git.
