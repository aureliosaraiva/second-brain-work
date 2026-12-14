# ð Observações  

 jun. 5, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA2MDVUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1txO7BKHbhZcCpMTBRQIopDmZRCgyB-uS8qUTNopJWmg/edit?usp=drive_web&tab=t.v1z6ga9i4mfk) 

  
  

### Resumo

Reunião de alinhamento técnico focada na resolução de Pull Requests e otimização de estratégias de teste  
  
**Finalização de Pull Request**  
Decidiu-se separar correções anteriores de novas atualizações no Pull Request para garantir eficiência nos testes. O foco permanece na estabilização do ambiente de produção.  
  
**Status operacional e técnico**  
Fluxo de trabalho atual segue sem bloqueios significativos. Investigação técnica sobre o relacionamento de 1 para N está em progresso com suporte em nuvem.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Renata Dias Batista\] Planejar Tarefas: Conversar com o Natan durante a tarde para alinhar o planejamento da próxima atividade.
  - \[Renata Dias Batista\] Subir Testes: Subir as correções do código de forma isolada para validar o funcionamento.
  - \[Natan Rodrigues De Oliveira\] Analisar Indicadores: Investigar a situação dos indicadores externos mencionados.
  - \[Natan Rodrigues De Oliveira\] Ajustar Variáveis: Executar os ajustes nas variáveis conforme solicitado pela equipe.

  
  

### Detalhes

  - **Finalização de Pull Request e Liberação para Produção**: Renata Dias Batista planeja finalizar o Pull Request pela manhã, resolvendo os problemas causados pelo Copilot que foram identificados anteriormente, para que a liberação para o ambiente de produção ocorra de forma consolidada ([00:00:00](https://docs.google.com/document/d/1txO7BKHbhZcCpMTBRQIopDmZRCgyB-uS8qUTNopJWmg/edit?ouid=108913238464406425154#heading=h.t9kavyms2heh)).
  - **Planejamento da Próxima Tarefa**: Renata Dias Batista e Natan Rodrigues De Oliveira agendaram uma conversa para o período da tarde, com o objetivo de discutir o planejamento da próxima atividade ([00:00:00](https://docs.google.com/document/d/1txO7BKHbhZcCpMTBRQIopDmZRCgyB-uS8qUTNopJWmg/edit?ouid=108913238464406425154#heading=h.t9kavyms2heh)).
  - **Verificação de Notificações via SMS e Contracts**: Natan Rodrigues De Oliveira indagou Renata Dias Batista sobre o sucesso na recepção de notificações via SMS e no sistema Contracts referentes a um contrato processado anteriormente ([00:00:00](https://docs.google.com/document/d/1txO7BKHbhZcCpMTBRQIopDmZRCgyB-uS8qUTNopJWmg/edit?ouid=108913238464406425154#heading=h.t9kavyms2heh)).
  - **Estratégia de Testes para Código**: Renata Dias Batista optou por separar as correções de problemas identificados anteriormente das novas correções do Pull Request, enviando-as de forma distinta para permitir uma testagem mais eficiente ([00:04:08](https://docs.google.com/document/d/1txO7BKHbhZcCpMTBRQIopDmZRCgyB-uS8qUTNopJWmg/edit?ouid=108913238464406425154#heading=h.jvrcn3otnitu)).
  - **Status do Trabalho de Natan Rodrigues De Oliveira**: Natan Rodrigues De Oliveira informou que não há bloqueios no fluxo de trabalho atual, estando em andamento o Pull Request de eventos, a resolução de questões de IQs externos e os ajustes de variáveis solicitados pela equipe ([00:04:08](https://docs.google.com/document/d/1txO7BKHbhZcCpMTBRQIopDmZRCgyB-uS8qUTNopJWmg/edit?ouid=108913238464406425154#heading=h.jvrcn3otnitu)).
  - **Investigação de Relacionamento Um para N**: Natan Rodrigues De Oliveira está investigando a Spike referente ao relacionamento de um para N, contando com o suporte do cloud para o andamento dessa tarefa ([00:04:08](https://docs.google.com/document/d/1txO7BKHbhZcCpMTBRQIopDmZRCgyB-uS8qUTNopJWmg/edit?ouid=108913238464406425154#heading=h.jvrcn3otnitu)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=3Df9F-tTWer3iGp3wclvDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 5 de jun. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Renata Dias Batista:** Natã,  
**Natan Rodrigues De Oliveira:** E aí, Renato, bom dia. Tudo certo,  
**Renata Dias Batista:** tudo certo você?  
**Natan Rodrigues De Oliveira:** tranquilo. Ah, deixa eu ver. Ô, ô, re, acho que eu não sei se alguém vai vir hoje aqui na reunião. Eh, tu tu tem alguma coisa que que queira, alguma dúvida, alguma coisa, alguma ajuda que você queira?  
**Renata Dias Batista:** Eh, então eu vou agora de manhã finalizar o PR. Como assim finalizar o PR? tá com alguns problemas lá do copilot que ele tá apresentando. Teve aquele erro que a gente viu, né, na antes de ontem que eu corrigi e aí eu vou subir tudo certinho e para liberar essa aí para pra Prod. De uma vez é ótimo, né? Mas para liberar tudo junto.  
**Natan Rodrigues De Oliveira:** Não entendi. Vai.  
**Renata Dias Batista:** E a e à tarde eu te chamo pra gente conversar  
**Natan Rodrigues De Oliveira:** Ah, mandaí.  
**Renata Dias Batista:** sobre o planejamento da próxima tarefa.  
**Natan Rodrigues De Oliveira:** Ah, tá certo, fechou. Não, mas assim, e eh você já passou algum contrato e deu certo receber a a notificação ali pelo pelo SMS e também chegou no Contracts?  
   
 

### 00:04:08

   
**Renata Dias Batista:** ele não subiu eh porque eu tava tentando fazer esses esses essas correções e aí eu já separei aqui e a correção de do outro dia e essas outras correções do PR. E aí eu vou subir separado para poder testar.  
**Natan Rodrigues De Oliveira:** Ah, beleza. Fechou. Beleza. Aqui do meu lado,  
**Renata Dias Batista:** Угуm.  
**Natan Rodrigues De Oliveira:** aqui do meu lado eu sigo também implementando as coisas. Por enquanto eu não tô eh com nenhuma dúvida, nenhum nenhuma nenhum bloque, né? Eh, deixa eu ver aqui rapidinho, só para te passar. Eu tô com PR aberto, aí subindo ele de o PR de eventos, eu também já vou ver ali a questão dos IQs externos. E aí só faltaria o ajuste nas variáveis que o pessoal também pediu. E aquela spike que a gente conversou sobre o relacionamento de um para n, eh, eu tô investigando aqui com o cloud, tá?  
**Renata Dias Batista:** Uhum.  
**Natan Rodrigues De Oliveira:** E aí, por enquanto, sem sem bloqueios.  
**Renata Dias Batista:** Beleza. Então é isso.  
**Natan Rodrigues De Oliveira:** Fechou?  
**Renata Dias Batista:** Até mais. Então,  
**Natan Rodrigues De Oliveira:** Até bom, moço. Falou. Yeah.  
   
 

### A transcrição foi encerrada após 00:05:22

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr