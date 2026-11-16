---
id: I-0019
status: aberto
prioridade: P2
frente: Projeto tabela / import
origem: "chat 2026-10-14"
---

# I-0019 — Proteção contra importar planilha no projeto errado

Em 2026-10-14 a "Lista de pedidos" inteira do projeto "Planejamento | Antecipação 30.06" (5.814 itens) foi carregada por engano no projeto novo "3ITR26" — e refeita no projeto certo 8 minutos depois. A carga (`store.upsertPlanningItems`) grava direto, sem nenhuma checagem, e o erro só foi limpo à mão ([[E-2026-10-14 Limpeza de duplicados do Antecipacao no 3ITR26]]).

Ideias de trava (a decidir com o Eduardo):
- **Resumo antes de gravar:** "X novas · Y alteradas" + as referências encontradas na planilha, com confirmação explícita.
- **Alerta de chave de outro projeto:** se boa parte das chaves (`#`+Referência+Grupo+Empresa) já existe em **outro** projeto, avisar "essa planilha parece ser do projeto Z".
- **Desfazer a última carga:** remover os itens criados naquele lote (`created_at` do lote).

Encaixa com [[I-0018 Reimport com modal de divergencias]] — o modal com tabs já mostraria o volume de "Novas linhas" antes de aplicar.
