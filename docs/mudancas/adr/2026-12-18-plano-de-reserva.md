# ADR: plano de reserva pelo saldo informado e pelos aportes do extrato

**Status:** aceita em 2026-12-18
**Feature:** [airtestto #34](https://github.com/wmreis-labs/airtestto/issues/34)
**PRD:** [Caixa pessoal e profissional](../prd/2026-09-27-caixa-pessoal-profissional.md), item 7
**Design do serviço:** [Plano de reserva](https://wmreis-labs.github.io/airtestto-docs/mudancas/design/2026-12-18-reserva-cashbook/)
**Design da tela:** [Reserva no painel](https://wmreis-labs.github.io/admin-docs/mudancas/design/2026-12-18-reserva-admin/)

## Contexto

O painel do caixa responde se o mês deu resultado, mas não diz quanto desse resultado pode ir para investimento. O PRD pede meta de reserva, reserva atual, quanto falta, aportes e a sobra investível, sem corretora e sem sugestão de ativo.

O `cashbook` não sabe quanto há guardado. As contas vêm da Pluggy como corrente e cartão, sem posição de investimento. O que ele tem são os movimentos do tipo `investimento`: saída da conta para aplicação (valor negativo) e resgate de volta para a conta (valor positivo). Boa parte deles são resgates automáticos de caixinha.

## Decisão

1. **A reserva parte de um saldo informado.** A pessoa informa o saldo da reserva e a data desse saldo. A partir daí, a reserva soma os aportes e tira os resgates do tipo `investimento` confirmados no extrato. Rendimento não entra: ele aparece quando a pessoa informa um saldo novo.
2. **A meta é medida em meses de despesa.** Meta = N meses × a despesa real média dos 12 meses anteriores ao mês escolhido. N é informado junto com o saldo. A despesa real segue a regra do painel.
3. **Só o livro Milton tem reserva.** WMREIS, TESTTO e MIRALIS ficam fora até alguém pedir. O plano é gravado por livro, para outro livro entrar sem migração.
4. **A sobra é do mês.** Sobra para investir = resultado real do mês menos o que faltava para a meta no começo do mês, nunca negativa. Primeiro se completa a reserva; o que passa disso é sobra.
5. **O número sai do `cashbook`.** A rota `/cashbook/reserva` devolve meta, reserva, falta, aportes, resgates e sobra. A tela mostra e não recalcula.

## Consequências

A reserva fica certa enquanto todo aporte e resgate da reserva passar pelo extrato como `investimento`. Um aporte classificado com outro tipo, ou dinheiro guardado fora das contas coletadas, deixa a reserva menor que a real até um saldo novo ser informado.

Todo movimento `investimento` do livro conta como reserva. Investimento de longo prazo pago pela mesma conta entra na reserva até haver um jeito de separar os dois.

A meta acompanha o custo de vida sozinha, mas muda de um mês para outro. O mês com despesa fora do normal pesa na média por 12 meses.

## Alternativas

Ler as posições de investimento pela Pluggy: rejeitada por agora. Traria o rendimento, mas é uma coleta nova e depende de cada banco expor investimento pelo Open Finance.

Reserva como soma dos aportes desde o começo do histórico: rejeitada. Ignora o que já existia antes do histórico e o rendimento.

Meta em valor fixo: rejeitada. Fica velha quando o custo de vida muda.

Sobra acumulada no ano: rejeitada. A pergunta do painel é do mês.
