# PRD: suíte Testto, produtos instaláveis e portal

**Status:** aberta
**Data:** 2026-12-19
**Feature:** [airtestto #635](https://github.com/wmreis-labs/airtestto/issues/635)
**Produtos:** Hostto, Zé Salgados, ATO, Testto Pay e Emitto, mais o admin e um portal novo

## Problema

A Testto tem cinco produtos sobre o mesmo backend: Hostto, Zé Salgados, ATO, Testto Pay e Emitto. Cada um tem endereço, login e console próprios, e vários podem crescer sozinhos, vendidos para quem só quer aquele produto.

Ninguém sabe, olhando a plataforma, quais produtos uma empresa usa. A empresa guarda só um plano, e só o ATO lê esse plano. O Hostto mostra o botão de cobrança para qualquer empresa, e quem não tem o Testto Pay ligado descobre na hora do erro.

Cada integração entre produtos é montada à mão. O contrato do Hostto sai pelo WhatsApp do ATO depois que alguém cria uma chave no admin e cola num segredo, empresa por empresa. A agenda do imóvel chega ao agente do ATO por um conector cadastrado na tela do ATO. A cobrança da reserva depende de um token do provedor gravado por empresa. Cada produto novo multiplica esse trabalho.

Quem usa dois produtos tem dois usuários, duas senhas e dois endereços para lembrar, e nada mostra que os dois fazem parte da mesma suíte.

## Quem usa

- O dono ou gestor da empresa cliente: quer ver o que contratou, entrar num lugar só e ir de um produto ao outro.
- A pessoa que trabalha em dois produtos, como o financeiro da Miralis no Hostto e no Testto Pay.
- O cliente que só quer um produto, como uma empresa de fora que contrata só o ATO ou só o Emitto. Entra direto no endereço daquele produto e não precisa saber da suíte.
- O operador da WMReis: instala e suspende produtos por empresa e enxerga as integrações ligadas.
- Os produtos: precisam saber se a empresa tem o outro produto antes de oferecer uma integração com ele.

## Resultado esperado

Cada empresa tem uma lista dos produtos instalados, mantida no admin. Um produto não instalado não responde para aquela empresa. Uma integração entre dois produtos só aparece na tela quando a empresa tem os dois, e ligar ou desligar essa integração não exige segredo colado à mão.

Quem usa mais de um produto entra em `app.testto.com.br`, vê os produtos da empresa e abre qualquer um já logado. Dentro de cada produto, um seletor leva aos outros. Quem prefere continua entrando direto em `hostto.testto.com.br`, `ato.testto.com.br` e nos demais, com o login de cada um, como hoje.

## Escopo

1. Catálogo de produtos da suíte: Hostto, Zé Salgados, ATO, Testto Pay e Emitto, cada um com as capacidades de que depende.
2. Produtos instalados por empresa, com instalar e suspender no admin.
3. Produto não instalado recusado pela API para aquela empresa.
4. Integrações entre produtos declaradas como pontes, cada uma com os produtos que exige. As primeiras são as que já existem: cobrança da reserva (Hostto e Testto Pay), contrato pelo WhatsApp (Hostto e ATO), agenda do imóvel no atendimento (ATO e Hostto) e nota fiscal do pedido (Zé Salgados e Emitto).
5. Ativar uma ponte prepara o que ela precisa, como a chave de serviço e o segredo da empresa. Desinstalar um dos produtos desliga a ponte e revoga o que ela criou.
6. Cada produto mostra ou esconde a ação de uma ponte conforme ela esteja ativa na empresa.
7. Portal em `app.testto.com.br`, com os produtos instalados da empresa, e o mesmo portal em dev em `dev-app.testto.com.br`.
8. Conta Testto: um login para o portal, separado dos operadores da WMReis.
9. Entrada já logada: a partir do portal, cada produto abre com a sessão do próprio produto, sem pedir senha de novo.
10. Seletor de produtos no topo de cada produto, mostrando os instalados.
11. Entrada direta em cada domínio, com o login de cada produto, sem mudança.

## Fora do escopo

- Um endereço único com todos os produtos dentro, como no Odoo. Cada produto continua no próprio domínio e no próprio front.
- Microfrontends ou um front único que junte Hostto, Zé, ATO, Testto Pay e Emitto.
- Um pool único para todos os produtos. Cada produto continua com o próprio diretório de usuários.
- Herança de tela ou de cadastro entre produtos. A extensão entre produtos passa pelas pontes.
- Cadastro self-service, preços e cobrança de clientes de fora.
- Saída global: sair do portal não encerra uma sessão já aberta num produto.
- Apps mobile.

## Critério de aceite

- O admin mostra, para a Miralis, Hostto, ATO e Testto Pay instalados, e as três pontes entre eles ativas.
- Suspender o Testto Pay da Miralis faz a API de cobranças recusar a Miralis, e o botão de link de pagamento some da reserva no Hostto.
- Desinstalar o ATO da Miralis revoga a chave do envio do contrato, e o Hostto volta a oferecer o envio pelo `wa.me` sem erro.
- Instalar o ATO para uma empresa nova traz junto as capacidades de que ele depende, e nada dos outros produtos responde para ela.
- Uma pessoa com conta Testto entra em `app.testto.com.br`, vê só os produtos da empresa e abre o Hostto já logada, com os papéis e a empresa que tem no Hostto.
- A mesma pessoa entra direto em `hostto.testto.com.br` com a senha do Hostto, sem passar pelo portal.
- O token que um produto recebe pela conta Testto não é aceito pela API de outro produto.
- Um produto novo entra no catálogo sem mudança nos outros produtos.

## Métrica

- Integrações configuradas à mão, por empresa, depois da entrega. A meta é zero.
- Erros de "não ligado" ou de token ausente vistos pelo usuário numa integração.
- Pessoas que entram pelo portal, sobre as que usam mais de um produto.
- Tempo para colocar uma empresa nova num produto, do cadastro ao primeiro acesso.

## Perguntas em aberto

- Qual produto tentar vender fora primeiro. A suíte organiza o que existe, mas não decide o foco.
- A marca do portal: Testto, WMReis ou nome próprio. O endereço proposto é `app.testto.com.br`.
- Como a empresa paga pela suíte: por produto, por pacote ou por pessoa.
- O custo do login federado no Cognito por pessoa ativa, antes de ligar a entrada já logada em todos os produtos.
- Se o Zé Salgados, de uso próprio, aparece no catálogo para empresas de fora.

## Decisões e desenho

As escolhas que esta suíte obriga ficam em [Suíte Testto: produto instalável por empresa e portal com conta Testto](../adr/2026-12-19-suite-testto-produtos-e-portal.md). O registro de cada produto no deploy segue o [cadastro de sistemas](../adr/2026-12-16-cadastro-de-sistemas.md), e a chave que uma ponte cria é a [chave de serviço](../adr/2026-11-25-chave-de-servico.md). O desenho do serviço vai para o [airtestto-docs](https://wmreis-labs.github.io/airtestto-docs/mudancas/), a tela de instalação para o [admin-docs](https://wmreis-labs.github.io/admin-docs/), e o portal para um site próprio.
