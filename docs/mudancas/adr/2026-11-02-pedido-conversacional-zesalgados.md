# ADR: pedido conversacional do Zé Salgados

**Status:** aceita em 2026-11-02 (revisada no mesmo dia para link web fixo).
**PRD:** [Pedido conversacional](../prd/2026-11-02-pedido-conversacional-zesalgados.md).

## Contexto

O interpret de carrinho já resolve texto em variantes, mas exige `customerId` no PDV e termina em draft. Queremos o cliente conversando até `CREATED`. Abrir cada turno no WhatsApp Cloud API no MVP é caro. Link aberto no browser **não** revela o telefone do WhatsApp. TTL diário no link atrapalha a operação (não vamos regenerar link todo dia).

## Decisão

1. Interlocutor do MVP: **cliente final** na **página pública do zesalgados** com UI estilo WhatsApp e persona **Andreza**. PDV não conduz o chat; só administra o link.
2. Identidade: **token opaco fixo por pessoa** (magic link). Sem match de pessoa no token → não avança. Não cria cadastro neste corte. Telefone não vai na URL em claro.
3. Token **sem TTL diário**; é o link estável do cliente. Deve ser **revogável** (e substituível) no PDV. Segurança: opacidade + revogação + **rate limit** (IP + token).
4. Baixa confiança: oferece **repetir o último pedido**.
5. Confirmação do resumo cria pedido **`CREATED`** (checkout conversacional no MVP).
6. WhatsApp no MVP: **só entrega o link**. App nativo e chat multi-turno no WA ficam **fora do MVP** (fase 2 / depois).

Dono do contrato de sessão e pedido: **sales** (airtestto). Front da página pública e do link no PDV: **zesalgados**.

## Consequências

Design de serviço cobre sessão + emissão/validação do token. Design da página web cobre o chat Andreza. Modal Pedido IA (colar texto) pode coexistir. Vazamento do link fixo equivale a impersonar o cliente até a revogação — rate limit e revogação são obrigatórios no aceite.

## Alternativas

Chat nativo no WhatsApp no MVP: rejeitado por custo/complexidade agora. TTL curto obrigatório: rejeitado (operação quer link fixo). Telefone na query string: rejeitado (vazamento e SEO). App como superfície do MVP: adiado.
