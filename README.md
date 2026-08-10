# NEWCHAT · cerimônia de autorização classe D (ADR-0032)

Página **estática** da cerimônia WebAuthn do NEWCHAT. Não guarda estado, não tem
backend, não recebe o conteúdo da decisão (o binding viaja no fragmento da URL,
que o navegador não envia ao servidor).

> ⚠️ **Origem provisória.** ADR-0032 exige que a hospedagem definitiva viva numa
> conta independente da conta GitHub da identidade base. Esta origem
> (`iratusnet.github.io`) usa a MESMA conta e portanto **não satisfaz a
> independência operacional definitiva** — serve para a prova física inicial no
> iPhone. A migração para origem independente re-registra as credenciais sob o
> novo RP ID.

Nada neste repositório é segredo.
