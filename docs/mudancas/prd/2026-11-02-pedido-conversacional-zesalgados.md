# PRD: pedido conversacional do Zé Salgados

**Status:** aceita
**Data:** 2026-11-02
**Atualizado:** 2026-11-02 (MVP: página web estilo WhatsApp + link fixo)
**Produto:** Zé Salgados

## Problema

Hoje o Pedido IA no PDV web pede que o operador escolha o cliente, cole o texto do WhatsApp e confirme variantes com percentual. O cliente final não conversa com o sistema. Itens duvidosos viram select manual. Pagamento, entrega, endereço e dia ficam fora da interpretação: o resultado só enche o carrinho.

A operação real chega por mensagem do cliente. Abrir o chat dentro do WhatsApp no MVP é pesado; o cliente também não envia telefone ao abrir um link genérico no navegador.

## Quem usa

O **cliente final**, numa **página pública do zesalgados** com cara de WhatsApp (persona “Andreza”). O link chega pelo WhatsApp, mas a conversa roda na web. O operador gera ou copia o **link fixo** da pessoa no PDV. O app nativo fica para depois.

## Resultado esperado

O cliente abre o link e conversa em linguagem natural, com a impressão de falar com a atendente. A identidade vem do **token do link** (pessoa já cadastrada). Link inválido ou revogado bloqueia. Nos itens com baixa confiança, o sistema oferece **repetir o último pedido**. No fim, resumo com valor, pagamento, entrega, endereço e dia; confirmação grava pedido **`CREATED`**.

## Escopo

1. Sessão conversacional multi-turno no backend (sales), reaproveitando interpret/snapshot.
2. **Link mágico fixo por pessoa** (token opaco, revogável; sem TTL diário).
3. Página pública no **zesalgados** (`/pedido/...` ou equivalente), sem login Cognito, UI estilo WhatsApp, persona Andreza.
4. Rate limit por IP e por token.
5. Priors de histórico + oferta “igual ao último pedido”.
6. Checkout conversacional e pedido `CREATED`.
7. No PDV autenticado: ver / copiar / regenerar (revogar+novo) o link da pessoa.
8. WhatsApp no MVP só como **canal de envio do link** (mensagem com a URL), não como transportador de cada turno.

## Fora do escopo

- Criar pessoa automaticamente quando não houver match.
- Chat multi-turno dentro do WhatsApp (Cloud API inbound/outbound por mensagem) neste MVP.
- Chat no app nativo neste MVP (fase 2).
- Substituir de imediato o modal Pedido IA (colar texto); pode coexistir.
- Extrair telefone automaticamente ao abrir um link genérico (impossível no browser).
- Canal de voz; PIX cobrado na conversa.
- Notificações utility do Hostto (feature aparte).

## Critério de aceite

Com link válido da pessoa cadastrada, o cliente conclui um pedido `CREATED` na página web. Token inválido/revogado não abre sessão. Rate limit impede abuso óbvio. Operador consegue copiar o link fixo no PDV. Baixa confiança oferece último pedido.

## Métrica

Menos pedidos montados à mão no PDV a partir de texto colado; tempo do primeiro texto na página até `CREATED`; taxa de links revogados por vazamento.

## Decisões e desenho

[ADR](../adr/2026-11-02-pedido-conversacional-zesalgados.md). Serviço: [airtestto-docs](https://wmreis-labs.github.io/airtestto-docs/mudancas/design/2026-11-02-pedido-conversacional-sales/). A página web e o app (fase 2) não têm desenho publicado.
