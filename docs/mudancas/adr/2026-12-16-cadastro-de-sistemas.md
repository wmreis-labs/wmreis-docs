# ADR: o sistema se registra no deploy e o admin só organiza

**Status:** aceita em 2026-12-16
**Feature:** [airtestto #364](https://github.com/wmreis-labs/airtestto/issues/364)
**Design do serviço:** [Cadastro de sistemas](https://wmreis-labs.github.io/airtestto-docs/mudancas/design/2026-12-16-cadastro-de-sistemas/)
**Design da tela:** [Sistemas](https://wmreis-labs.github.io/admin-docs/mudancas/design/2026-12-16-sistemas/)

## Contexto

O admin dá acesso às pessoas de cada sistema da WMReis: Hostto, ATO, Zé Salgados, Testto Pay e os operadores do próprio admin. A lista desses sistemas está escrita no código do `platform-admin`. Cada sistema novo pede três mudanças à mão: a entrada na lista, a variável com o pool na Lambda e a permissão do IAM naquele pool. O Testto Pay ficou fora da tela de Identidade até alguém fazer essas mudanças.

Um sistema é infraestrutura: pool do Cognito, grupos, remetente de e-mail e endereço do console. Cadastrar na tela algo que a infraestrutura não tem faria o sistema aparecer e falhar em toda ação.

## Decisão

1. **O registro nasce no deploy.** A stack de autenticação de cada sistema grava o próprio registro num parâmetro do SSM, em `/wmreis/systems/<appId>`, por uma peça compartilhada do CDK. O registro traz pool, grupos aprováveis, grupos sem empresa obrigatória, atributos, marca do e-mail, remetente e endereço do console. Criar o pool já cadastra o sistema. Remover a stack remove o registro.
2. **O pool registrado recebe a tag `wmreis:system`.** A mesma peça marca o pool com o `appId`.
3. **O `platform-admin` lê o registro, e não uma lista no código.** A permissão da Lambda no Cognito vale para os pools da conta que têm a tag `wmreis:system`. Pool sem a tag continua fora. Sistema novo entra sem mudar nem publicar o `platform-admin`.
4. **A tela só organiza.** Nome exibido, descrição, ordem e oculto ficam numa tabela do `platform-admin`, gravada pela tela Sistemas. O deploy não escreve nessa tabela e a tela não escreve no SSM. Ninguém digita o ID de um pool na tela.
5. **A tela de Identidade usa a mesma lista.** Sistema oculto sai da escolha de Identidade, mas continua registrado.

## Consequências

Pool, grupos, remetente e console mudam pelo código da stack de autenticação, com PR e deploy. A tela mostra esses dados e confere cada parte, mas não os altera.

O endereço do console é de cada ambiente e vai no e-mail de convite. Por isso ele vem do deploy, e não da tela.

A tag passa a ser a fronteira de segurança do `platform-admin` no Cognito. Pôr a tag num pool é dar ao admin acesso às pessoas daquele pool.

O registro vale por conta: dev e produção têm cada um o seu, como já têm cada um os seus pools.

## Alternativas

Lista no código, como hoje: rejeitada. É o que deixou o Testto Pay de fora.

Cadastro livre na tela, com o ID do pool digitado: rejeitado. Aceita sistema sem infraestrutura e pede permissão em qualquer pool.

Registro inteiro numa tabela, gravada pelo deploy com um recurso customizado do CDK: rejeitado. Juntaria no mesmo item o que o deploy e a tela gravam, e um deploy poderia apagar o que a tela organizou.

Permissão pool a pool, com cada ARN listado no `platform-admin`: rejeitada. Cada sistema novo voltaria a exigir mudança e deploy do `platform-admin`.
