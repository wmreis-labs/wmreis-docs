# ADR: suíte Testto, produto instalável por empresa e portal com conta Testto

**Status:** aberta
**Data:** 2026-12-19
**Feature:** [airtestto #635](https://github.com/wmreis-labs/airtestto/issues/635)
**PRD:** [Suíte Testto, produtos instaláveis e portal](../prd/2026-12-19-suite-testto.md)

## Contexto

Hostto, Zé Salgados, ATO, Testto Pay e Emitto rodam sobre o `airtestto`, que já tem um pacote por capacidade: pessoas, imóveis, contratos, PDV, pagamentos, fiscal, atendimento. Cada produto tem domínio, User Pool do Cognito, console e repositório próprios. A decisão de um pool por sistema continua valendo.

Três coisas faltam para administrar o crescimento:

- A empresa (`Tenant`) guarda só `planId` e `status`. Só o ATO lê o plano. Nada diz quais produtos a empresa usa.
- Os papéis por rota estão escritos à mão em `role-rules.ts`, separados por marca.
- As integrações entre produtos são montadas uma a uma. O envio do contrato pelo ATO lê a chave `sk_` de cada empresa num segredo editado fora de tela. A cobrança da reserva invoca o Testto Pay e depende do token do provedor gravado por empresa. A agenda do imóvel chega ao ATO por um conector cadastrado na tela do ATO.

O Odoo resolve um problema parecido com módulos que têm manifesto e dependências, instalação por cliente, módulos ponte que entram quando dois apps estão juntos e um único cliente web. A primeira parte serve aqui. O cliente web único apagaria a individualidade dos produtos.

## Decisão

### 1. O produto é a unidade de instalação

Os produtos da suíte são Hostto, Zé Salgados, ATO, Testto Pay e Emitto. A empresa instala produtos. Capacidades compartilhadas, como pessoas e arquivos, entram como dependência do produto e não são instaladas sozinhas.

Cada produto mantém domínio, pool, console e repositório. Instalar não muda o endereço nem o login do produto.

### 2. A empresa guarda os produtos instalados

`Tenant` ganha a lista de produtos instalados, com a situação de cada um (ativo ou suspenso). O admin instala e suspende. O catálogo de produtos segue o [cadastro de sistemas](2026-12-16-cadastro-de-sistemas.md): o produto se registra no deploy, e o admin só organiza.

### 3. Cada pacote declara o que é

Cada pacote de negócio do `airtestto` exporta um manifesto com id, dependências, prefixos de rota e papéis. Os papéis por rota passam a ser gerados dos manifestos, e não escritos à mão. Pacotes de infraestrutura (`shared`, `auth`, `tenant`, `audit`) não têm manifesto.

### 4. O authorizer recusa produto não instalado

A rota de um produto que a empresa não instalou, ou que está suspenso, recebe 403. A checagem entra primeiro em modo sombra, que só registra, e passa a recusar depois de conferida em dev e em produção. O resultado entra no cache do authorizer junto com a empresa.

### 5. Integração entre produtos é uma ponte declarada

Uma ponte tem id, os produtos que exige e o que precisa para funcionar. Ela fica ativa quando a empresa tem todos os produtos exigidos, e inativa quando falta um deles.

Ativar a ponte prepara o que ela precisa, como a chave de serviço com o escopo certo e o segredo da empresa. Desligar revoga a chave e apaga o segredo que a ponte criou. Ninguém cola chave em segredo à mão.

O produto consulta as pontes ativas da empresa e só mostra a ação quando a ponte está ativa. Sem a ponte, o produto segue completo. As primeiras pontes são as integrações que já existem: cobrança da reserva, contrato pelo WhatsApp, agenda do imóvel no atendimento e nota fiscal do pedido.

### 6. O portal é um front novo em `app.testto.com.br`

O portal mostra os produtos instalados da empresa e abre cada um no próprio domínio. Fica em `app.testto.com.br` e, em dev, em `dev-app.testto.com.br`, subdomínios do `testto.com.br` que já existe. Mora num repositório próprio, com a base do `ato-console`: Vite, MUI e Amplify Auth v6.

Cada produto ganha no topo um seletor que leva aos outros produtos instalados da empresa.

### 7. A conta Testto entra nos produtos por federação

A conta Testto é um User Pool novo, só para as pessoas das empresas clientes. Ela não usa o pool dos operadores da WMReis.

O pool de cada produto passa a aceitar a conta Testto como provedor OIDC, ao lado do login próprio. Quem chega pelo portal é mandado ao login do pool do produto, que manda à conta Testto. Com a sessão do portal aberta, a volta é imediata e a pessoa entra no produto sem digitar senha.

O token que o produto recebe é do pool do produto, com os grupos e a empresa que a pessoa tem naquele produto. A API de cada produto continua aceitando só o token do próprio pool. Grupo e empresa continuam definidos no produto, não na conta Testto.

A pessoa que já existe num produto é ligada à conta Testto de forma explícita, pelo admin ao dar o acesso, e não por coincidência de e-mail na primeira entrada.

### 8. A entrada direta continua

`hostto.testto.com.br`, `zesalgados.testto.com.br`, `ato.testto.com.br`, `pay.testto.com.br` e o console do Emitto continuam aceitando o login de cada produto, sem passar pelo portal. O login direto do [ADR de autenticação dos fronts](2026-11-18-autenticacao-dos-fronts.md) segue valendo, e a federação acrescenta um caminho por redirecionamento.

## Consequências

Os pools de ATO, Zé Salgados, Testto Pay e plataforma já têm domínio de login hospedado. O pool do Hostto não tem e passa a ter. Os clientes de app de cada pool, hoje só com o provedor do próprio Cognito, passam a aceitar também a conta Testto. Os fronts, que hoje entram só por usuário e senha, ganham a entrada por redirecionamento quando a pessoa vem do portal.

O Emitto entra no catálogo quando o console dele ganhar o pool próprio.

O `planId` do ATO passa a ser um plano do catálogo da suíte. Os limites do plano do ATO continuam lidos pelo ATO.

O Caixa grava hoje no tenant `admin`. Ele fica fora da suíte até gravar no tenant da empresa.

Sair do portal encerra a conta Testto. Uma sessão já aberta num produto vale até a pessoa sair dele ou o token expirar.

A checagem de produto instalado dá ao admin o poder de cortar um produto inteiro de uma empresa. Suspender tem efeito imediato, depois do cache do authorizer.

## Alternativas

Endereço único com todos os produtos dentro de um front, como no Odoo: rejeitado. Junta marcas e consoles que podem crescer sozinhos e exige migrar Hostto, Zé Salgados e admin, ainda em CRA, para um front só.

Microfrontends: rejeitados. Resolvem deploy independente entre vários times e trazem versões de React e MUI divergentes, autenticação repetida no navegador e depuração difícil.

Pool único para todos os produtos: rejeitado. Desfaz o isolamento de cadastro, e-mail, fila de aprovação e grupos que levou o ATO a sair do pool do Hostto.

Portal só com links, sem entrada já logada: rejeitado pelo Milton em 2026-12-19. Mantém duas senhas para quem usa dois produtos.

Passar o token do portal para o produto por parâmetro ou cookie compartilhado: rejeitado. Põe token na URL ou faz um produto confiar em token de outro pool.

Instalar capacidades miúdas, como pessoas ou arquivos: rejeitado. A empresa contrata produtos, e capacidade sem produto não tem tela.

Herança de cadastro e de tela entre produtos, como o `_inherit` do Odoo: rejeitada. A extensão passa pelas pontes e pelos eventos que já existem.
