# ADR: o agente do ATO pergunta até entender e aprende com a equipe

**Status:** aceita em 2026-11-30
**Design do serviço:** [Agente que aprende](https://wmreis-labs.github.io/ato-docs/mudancas/design/2026-11-30-agente-que-aprende/)
**Design da tela:** [Conhecimento e aprendizados](https://wmreis-labs.github.io/ato-docs/mudancas/design/2026-11-30-conhecimento-e-aprendizados/)

## Contexto

O agente do ATO (a Marcia Lira, na Miralis) só conhece o texto das instruções. Para responder "tem data livre no salão no sábado?" ele precisa do nome exato do imóvel no Hostto e da data no formato da agenda, e não sabe nenhum dos dois. Cada turno começa do zero: o que o cliente já respondeu não fica registrado, e o agente repete a mesma pergunta. Tudo o que a equipe responde no dia a dia se perde, e cada ajuste vira uma edição manual das instruções.

## Decisão

1. **Conversa com estado.** Cada conversa guarda o pedido em campos (espaço, data, tipo de evento, convidados, horário). O agente pergunta só o que falta e não repete o que já foi respondido. Uma trava troca de estratégia (opções ou passagem para uma pessoa) quando a resposta se repete ou o mesmo campo já foi perguntado duas vezes.
2. **Contexto do turno.** Todo turno recebe a data de hoje no fuso de Brasília, o formato de cada ferramenta permitida e a lista de recursos do conector (os imóveis da empresa no Hostto).
3. **Resultado útil da ferramenta.** A consulta devolve o que encontrou, as opções quando o nome é ambíguo, o campo que faltou ou que a integração não respondeu. A busca do recurso tolera apelidos e partes do nome.
4. **Memória da empresa no ATO.** O conhecimento do agente é um conjunto de itens da empresa (fato, apelido, estilo) guardados no ATO. Nenhum outro serviço lê nem grava essa memória.
5. **Aprendizado a partir das conversas.** Ao encerrar uma conversa, o ATO propõe aprendizados: correção que a equipe fez na sugestão, resposta da equipe a algo que o agente não sabia, apelido recorrente. O aprendizado não guarda dado pessoal do cliente, só fato do negócio.
6. **Aprovação humana por padrão.** Aprendizado proposto só entra no turno depois de aprovado pela equipe. A empresa pode marcar tipos de baixo risco (como apelido) para aprovação automática. Item tem validade e pode ser desligado.
7. **O jeito da equipe.** Respostas enviadas pela equipe viram exemplos de estilo, com a mesma aprovação. O ATO mede quantas sugestões a equipe envia sem editar.

## Consequências

O agente deixa de depender de edição das instruções para cada caso. A equipe passa a ter uma tarefa nova: revisar os aprendizados propostos na tela Conhecimento. A tela Conhecimento sai do mock e passa a usar a API do ATO. O turno do agente fica maior (contexto, estado e memória) e chama a lista de recursos do conector uma vez por turno.

## Alternativas

Ajustar as instruções do agente a cada caso: rejeitado. Depende de alguém editar e publicar a cada conversa nova, e a correção não vem da equipe que atende.

Aprender sem aprovação: rejeitado no começo. Um preço ou uma regra aprendidos errado seriam repetidos para clientes. A aprovação automática fica só para os tipos que a empresa marcar.

Treinar um modelo próprio (fine-tuning): rejeitado. Caro, lento para mudar e sem como desligar um aprendizado específico.

Busca por embeddings: adiada. Com dezenas de itens por empresa, a escolha por palavras da mensagem basta; embeddings entram quando o volume pedir.
