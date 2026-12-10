# ADR: caixa recebe o histórico do v7 e se mantém pela Pluggy

**Status:** aceita em 2026-12-10.
**Complementa:** [Fase 1 do caixa](2026-09-27-fase-1-caixa.md) e [Conta do bank no livro](2026-10-18-conta-bank-livro.md). Livros, tipos e a identidade da conta continuam vigentes.
**Substitui em parte:** [Admin e ingestão](2026-09-27-admin-e-ingestao.md). Open Finance deixa de estar fora, e o Drive e o Gmail deixam de ser portas do extrato. O admin continua sendo a interface.
**Design do serviço:** [Caixa pela Pluggy](https://wmreis-labs.github.io/airtestto-docs/mudancas/design/2026-12-10-caixa-pluggy-cashbook/)
**Design da tela:** [Caixa pela Pluggy no admin](https://wmreis-labs.github.io/admin-docs/mudancas/design/2026-12-10-caixa-pluggy-admin/)
**Feature:** [airtestto #543](https://github.com/wmreis-labs/airtestto/issues/543)

## Contexto

A fase 1 está no ar com upload de extrato, revisão e painel por tipo. O caixa pessoal continuou sendo mantido fora do sistema, num SQLite que já chegou à versão 7. Ele classifica com grupo, categoria e favorecido, marca duplicata, separa fatura aberta e parcela futura e guarda a evidência de cada classificação. O cashbook só guarda o tipo.

O Milton conectou os bancos pessoais no Meu Pluggy, a integração gratuita de uso pessoal da Pluggy (Open Finance). Ela entrega transações e saldos das contas e cartões, com CNPJ, CNAE, MCC e contraparte. O SQLite v7 já foi conferido contra a Pluggy: os valores batem e as datas só divergem no cartão.

O Meu Pluggy tem limites que pesam no desenho. Ele vale para uma pessoa, até cinco conexões e sem uso comercial. Ele atualiza os itens sozinho a cada 24 horas e não aceita atualização manual. Ele não lista os itens pela API. Conta de outro titular, como a da WMREIS, está em revisão de compliance na Pluggy.

## Decisão

1. **O histórico entra uma vez, a partir do SQLite v7.** A carga traz todos os lançamentos, inclusive as duplicatas (fora do painel), com o id da Pluggy ligado ao lançamento original. Traz também as regras que se aplicam e os lembretes ativos. Depois da carga, o cashbook é a fonte do caixa, e o SQLite vira cópia de conferência até os totais fecharem.
2. **O movimento ganha grupo, categoria, favorecido, evidência e parcela.** Ganha também os estados do cartão: agendado, fatura aberta, próximo ciclo e descarte, que não entram no resultado. A regra passa a gravar tipo, grupo e categoria. Nome de loja e de pessoa continua sendo dado da regra, nunca código do serviço.
3. **A Pluggy mantém o caixa pessoal em dia.** Um pacote novo, `pluggy`, no molde do `inter`, lê o Meu Pluggy a cada 6 horas e publica `TRANSACTIONS_CAPTURED` e `BALANCE_CAPTURED` nas filas que o `bank` e o `cashbook` já consomem, com o provedor `PLUGGY`. Só leitura. O botão da tela relê o que a Pluggy já tem; não pede atualização ao banco.
4. **O movimento da Pluggy tem como chave o id da Pluggy**, não a data nem a descrição, que mudam quando o lançamento do cartão efetiva. O que já veio por arquivo casa com o da Pluggy, e a cópia fica como duplicata.
5. **As conexões são só do Milton, no livro Milton.** O segredo da Pluggy fica no Secrets Manager. O identificador de cada conexão é informado à mão e guardado no banco de dados. Nenhum dos dois vai para o repositório nem para o log.
6. **A WMREIS continua pela API do Inter**, na conta corrente. O cartão Inter da WMREIS, que nenhuma das duas APIs traz, entra pelo upload da fatura. O upload continua como alternativa para o que a Pluggy não cobre. A integração Inter da WMREIS é da empresa WMREIS: tem segredo próprio, grava só no tenant `admin` e aparece só no admin. O Hostto não lista essa conta nem lê o extrato dela.
7. **Classificação em camadas:** regra gravada, depois o favorecido já classificado, depois a evidência da Pluggy, depois a heurística atual. O que fica abaixo da confiança mínima vai para a revisão com a evidência anexada. A meta é acertar tipo e grupo em 95% do v7 confirmado.
8. **Guarda só os campos usados**, mais uma evidência resumida. O payload cru da Pluggy não é gravado. CPF, CNPJ e número de conta saem mascarados na API.

## Consequências

A entrega se divide em duas fases. A fase A traz o histórico e as telas: movimento ampliado, carga do v7, extrato com filtros, painel por grupo e revisão com evidência. A fase B liga a Pluggy: coleta, chave pelo id, contas com saldo e conexão, e a classificação em camadas. A Pluggy devolve 12 meses, então não sobra buraco entre a carga e o início da coleta.

Alertas de consentimento, webhook da Pluggy e conciliação das contas a vencer com o débito real ficam para depois. O sino do admin é o único canal de alerta previsto. Abrir o caixa para outra pessoa ou empresa pela Pluggy exige o plano pago e a revisão dos termos.

A carga e a coleta em produção esperam o OK do Milton.

## Alternativas

**Sincronizar uma vez por dia em horário fixo:** rejeitado. O Meu Pluggy atualiza no horário dele, e uma leitura cedo demais perderia o dia. Ler a cada 6 horas custa pouco: a leitura só busca o que a Pluggy já tem e não pede atualização ao banco.

**Webhook já no MVP:** adiado. Exige endpoint público e validação de origem. A leitura periódica basta para o uso pessoal.

**Começar pela Pluggy e importar o histórico depois:** rejeitado. O v7 já tem as classificações e as duplicatas resolvidas. Começar por ele entrega as telas com dados reais e deixa a coleta casar com um histórico conhecido.

**Importar só os lançamentos únicos do v7:** rejeitado. No v7, o lançamento da Pluggy é a cópia de um lançamento de arquivo. Sem as duplicatas e o vínculo, o primeiro sync recriaria cerca de 1.800 lançamentos.

**WMREIS pela Pluggy:** rejeitado. O Meu Pluggy é de uma pessoa, e a conexão de outro titular está em revisão de compliance. A API do Inter já atende a conta corrente.

**Guardar o payload cru:** rejeitado. Aumenta o dado pessoal guardado sem uso previsto.
