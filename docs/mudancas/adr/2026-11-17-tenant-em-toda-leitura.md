# ADR: tenant em toda tabela e em toda busca

**Status:** aceita em 2026-11-17
**Design:** [Tenant nas tabelas do Hostto](https://wmreis-labs.github.io/airtestto-docs/mudancas/design/2026-11-17-tenant-nas-tabelas-do-hostto/)

## Contexto

Hostto é o sistema. A empresa dos dados atuais desse sistema é a Miralis. O cadastro de tenant já tem `miralis` ativo e o registro `hostto` com status `deleted`. Pessoas, contratos e lançamentos ainda guardam a string `hostto` no lugar da empresa.

O desenho de acesso ao DynamoDB de 13/10 já pede lista por chave com o tenant na partição. Duas exceções ficaram de fora: imóvel sem índice de tenant naquela fase, e contrato com tenant só quando a lista da tela fosse por tenant. Calendário, evento, arquivo e assistente seguem sem o campo. Várias listas varrem a tabela e filtram depois, ou ignoram o tenant.

O front do Hostto manda `x-tenant` com `REACT_APP_TENANT=hostto`. Contrato e a visão de contratos leem `custom:tenant` da sessão Cognito. Header e sessão precisam da mesma empresa.

## Decisão

1. Toda tabela que um request de produto lê ou grava carrega a empresa. O atributo continua `tenant` onde ele já existe. Onde a chave já se chama `tenantId`, o nome permanece. Os dois guardam o id da empresa, nunca o nome do sistema.
2. Toda leitura e toda escrita de produto usam essa empresa. Lista de tela é `Query` numa partição que contém o tenant. `Scan` fica em job de manutenção.
3. A empresa vem da sessão (`custom:tenant`). O header `x-tenant` tem de ser o mesmo valor. Os dois divergindo, a chamada é recusada.
4. O id da empresa dos dados atuais do Hostto é `miralis`. A troca do valor gravado `hostto` para `miralis` é um corte único, depois que as leituras já filtram por tenant, junto com `custom:tenant` no pool do Hostto e `REACT_APP_TENANT` no front. Pessoas `zesalgados` e `default` permanecem.
5. Item sem tenant não entra na lista da empresa. A carga atribui a empresa antes de a leitura apontar para o índice novo.

O [ADR de acesso ao DynamoDB](https://wmreis-labs.github.io/airtestto-docs/mudancas/adr/2026-10-13-acesso-dynamodb/) continua valendo para o kit, o cursor interno e a ordem de índice novo, carga e só então troca da leitura. As duas exceções de imóvel e contrato ficam encerradas por esta decisão.

## Consequências

`FinancialEntry` usa `tenantId` como chave da tabela. Trocar `hostto` por `miralis` recria o item e apaga o antigo, inclusive as chaves compostas `hostto#...`. Nas outras tabelas a troca é atualização de atributo, e o índice acompanha.

A lista de imóveis hoje varre a tabela. Apontá-la ao `TenantIndex` antes da carga some os imóveis que não têm tenant. A mesma espera vale para contrato, calendário, evento e arquivo.

## Alternativas

Tratar `hostto` como tenant da Miralis: rejeitado. Hostto é o sistema; a empresa é `miralis`.

Filtrar o tenant só na aplicação, depois do `Scan`: rejeitado pelo desenho de 12/10.

Trocar o valor gravado antes de a leitura filtrar por tenant: rejeitado. A lista de pessoas, que já consulta `TenantIndex`, deixaria de achar os 144 registros enquanto o front ainda enviasse `hostto`.
