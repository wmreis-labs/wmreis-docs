# ADR: o agente do ATO chama ferramentas pelo protocolo do modelo e não faz conta de data

**Status:** aceita em 2026-12-02
**Complementa:** [O agente do ATO pergunta até entender e aprende com a equipe](2026-11-30-agente-que-aprende.md)
**Design do serviço:** [Agente que aprende](https://wmreis-labs.github.io/ato-docs/mudancas/design/2026-11-30-agente-que-aprende/)

## Contexto

O turno do agente manda tudo ao modelo numa única mensagem de texto (regras, instruções da empresa, histórico) e espera de volta um JSON escrito pelo próprio modelo com a resposta e as ferramentas. A chamada não define temperatura. Nos retestes em produção da Miralis (2026-12-01 e 2026-12-02):

- o agente pediu a agenda de "salão principal", nome fora da lista de recursos;
- o mesmo prompt consultou a agenda 4 de 5 vezes numa rodada e 0 de 2 em outra;
- nenhum modelo Nova acertou "próximo sábado" numa quarta-feira: Nova Micro e Nova Lite usaram sexta 04/12, Nova 2 Lite usou domingo 06/12 e Nova Pro usou quarta 09/12;
- o JSON às vezes veio dentro de bloco markdown.

Um protótipo com a chamada de ferramenta da própria API (Converse `toolConfig`), no Nova 2 Lite e com o mesmo caso, consultou Miralis Eventos com "próximo sábado" em 5 de 5 rodadas, e as 5 respostas citaram sábado, 05/12.

## Decisão

1. **Protocolo da API.** O turno usa a Converse do Bedrock com `system` para as regras da plataforma e o contexto da empresa, `messages` para a conversa como diálogo (cliente como `user`, respostas enviadas como `assistant`) e `toolConfig` para as ferramentas. O turno não interpreta JSON escrito em texto.
2. **Resposta também é ferramenta.** A resposta ao cliente sai por uma ferramenta `responder` (texto, campos do pedido, campo perguntado e, se permitido, passagem para uma pessoa). O modelo é obrigado a chamar uma ferramenta a cada passo.
3. **Ciclo padrão.** Modelo → ferramenta → resultado → modelo, com limite de passos, até a chamada de `responder`.
4. **Recurso em lista fechada.** O esquema da consulta à agenda só aceita nomes da lista de recursos do conector. Apelidos aprovados continuam resolvidos no código.
5. **Data no código.** A consulta recebe a data como o cliente falou ("próximo sábado", "dia 12", "12/12", "dezembro" ou AAAA-MM-DD). O código converte no fuso de Brasília e devolve no resultado o dia da semana e a data consultada. O modelo não faz conta de calendário.
6. **Temperatura por etapa.** Baixa no passo que decide a ferramenta e moderada no passo que escreve a resposta depois do resultado. Os valores ficam no código até a escolha de perfil de modelo pela tela.

## Consequências

Trocar de modelo passa a ser trocar o identificador, porque Nova e Claude seguem o mesmo protocolo na Converse. O nome de ferramenta no protocolo não aceita ponto: `agenda.consultar` aparece ao modelo como `agenda_consultar`, e o restante do ATO (política, versão do agente, registro de execução) continua com o nome atual. O turno pode fazer mais de uma chamada ao modelo quando consulta a agenda, como já fazia.

O Nova Lite (o mais barato) não acompanhou o protocolo no protótipo: perguntou o nome do espaço em 5 de 5 rodadas. A escolha de modelo por custo e acerto fica para a história de perfis de modelo, medida em conversas reais.

## Alternativas

Manter o JSON em texto e pôr no prompt os próximos dias já calculados: rejeitado. Resolve a data, mas o recurso continua livre e o formato continua frágil.

Só trocar para um modelo maior: rejeitado como solução única. O Nova Pro também errou a data, e o custo sobe sem resolver o recurso fora da lista.

Treinar um modelo próprio (fine-tuning): rejeitado, pelos mesmos motivos do ADR de 2026-11-30.
