---
id: D-0014
data: 2026-10-14
status: vigente
modulo: Dados / Infra
itens: ["[[I-0020 Descartar backup de planning_items apos validar o 3ITR26]]"]
---

## Contexto
Limpeza de 5.814 itens duplicados no projeto "3ITR26" ([[E-2026-10-14 Limpeza de duplicados do Antecipacao no 3ITR26]]). O Supabase não tem backup diário nem PITR (lição de [[D-0013 Incidente de perda de dados (Planejamento) e abandono da lixeira de projetos]]), então qualquer `delete` em produção precisa de rede de segurança própria.

## Alternativas consideradas
- **Só arquivo local** (`_backup_local/`, como no backup de 2026-07-17).
- **Tabela de cópia no schema `public`** (`create table ... as select`).
- **Tabela de cópia num schema próprio `backup`**, não exposto pela API.
- **Entregar o SQL para o Eduardo rodar no SQL Editor** em vez de executar.

## Escolha e porquê
**Cópia dupla — arquivo local + tabela no schema `backup` — e remoção numa transação com travas de contagem.**
- O arquivo local sobrevive a qualquer coisa no banco; a tabela no banco permite desfazer com um `insert ... select` sem reimportar nada.
- Copiar a **tabela inteira** (12.000 linhas), não só o projeto afetado: é barato e cobre erro de critério.
- O schema `backup` fica fora dos schemas expostos pelo PostgREST e recebe `revoke` para `anon`/`authenticated`: a cópia não é legível pela chave pública (o repo é público).
- Protocolo: **levantar (readonly) → copiar → apagar por `id` em transação → só `commit` se todas as contagens esperadas baterem → verificar em conexão nova.**

## Rotas descartadas e porquê
- **Tabela no `public`:** tabela nova sem RLS no `public` fica legível pela API com a anon key — vazaria dados internos.
- **Só arquivo local:** restaurar exigiria reimportar via script; a cópia no banco torna o desfazer trivial.
- **SQL para o Eduardo rodar:** o acesso via `.env` (`DATABASE_URL` + `psycopg2`) já é o caminho estabelecido e permitiu as travas de contagem automáticas.

## Consequências
- Existe agora o schema **`backup`** no banco de produção, com `backup.planning_items_20261014`. Convenção para próximas cópias: `backup.<tabela>_<AAAAMMDD>`.
- A tabela de cópia deve ser apagada depois que o resultado for validado ([[I-0020 Descartar backup de planning_items apos validar o 3ITR26]]) — o schema pode ficar para usos futuros.
- Reforça a regra de [[D-0013 Incidente de perda de dados (Planejamento) e abandono da lixeira de projetos]]: operação destrutiva em produção só com cópia prévia e transação com verificação.
