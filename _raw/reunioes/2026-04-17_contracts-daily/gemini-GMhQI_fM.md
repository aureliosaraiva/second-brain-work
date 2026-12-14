# ð Observações  

 abr. 17, 2026

## \[Contracts\] Daily

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MTdUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1xvljCJK-q2ieZ0zvlxkw4a_IQ7Qnwt6-PXTGMhQI_fM/edit?usp=drive_web&tab=t.ec084mmuyv65) 

  
  

### Resumo

O relatório de status e a pressão da diretoria focaram na correção de problemas técnicos e na validação das mudanças de código, com a decisão de subir as alterações hoje.  
  
**Status da Sala de Teste**  
A sala de teste continua com problemas internos que imobilizaram algumas pessoas e exigiram atenção imediata. Existe pressão da diretoria para que a subida das alterações de código ocorra hoje.  
  
**Ajuste de Cancelamento Duplo**  
Um Pull Request foi aberto para resolver o problema de cancelamento duplo de contrato, que agora utiliza uma condicional para evitar a falha. Ajustes no back-end e front-end foram validados no ambiente stage.  
  
**Finalização e Liberação de Código**  
O código finalizado foi corrigido após testes e está em processo de PR, com a equipe planejando liberar a entrega ainda hoje. O planejamento para começar a trabalhar nos widgets é no final da próxima semana.

  
  

### Próximas etapas

  - \[Maicon Barbosa Fiuza\] Acompanhar Agenda: Monitorar a reunião da tarde para identificar novas pendências.
  - \[Renata Dias Batista\] Liberar PR: Finalizar a organização e liberar o Pull Request hoje.
  - \[Natan Rodrigues De Oliveira\] Preparar Widgets: Fazer ajustes, migrar e adaptar o componente de widgets. Finalizar testes e liberar para Renata até terça ou quarta.

  
  

### Detalhes

  - **Status do Teste e Pressão da Diretoria**: Natan Rodrigues De Oliveira relatou que a sala de teste ainda apresenta problemas, o que imobilizou algumas pessoas e exigiu atenção devido a alterações internas. Há uma pressão para que a subida ocorra hoje, conforme expectativa da diretoria ([00:00:00](https://docs.google.com/document/d/1xvljCJK-q2ieZ0zvlxkw4a_IQ7Qnwt6-PXTGMhQI_fM/edit?ouid=108913238464406425154#heading=h.5b7zwxfaj7tu)).
  - **Ajuste de Cancelamento de Contrato (PR)**: Natan Rodrigues De Oliveira abriu um \*Pull Request\* (PR) para resolver o problema de cancelamento duplo de contrato, que estava lançando uma sessão e impedindo o envio para o LAP. Eles precisaram fazer esse procedimento manualmente e o ajuste implementado agora é uma condicional para evitar o cancelamento duplo ([00:01:18](https://docs.google.com/document/d/1xvljCJK-q2ieZ0zvlxkw4a_IQ7Qnwt6-PXTGMhQI_fM/edit?ouid=108913238464406425154#heading=h.ug1duisxehwi)).
  - **\*\*Validação de Mudanças no \*Front-end\* e \*Back-end\*\*\***: Natan Rodrigues De Oliveira informou que rodou um teste consignado no ambiente \*stage\* para as mudanças do \*front-end\*, e tudo está correto, permitindo a subida sem grandes preocupações. Maicon Barbosa Fiuza também confirmou que subiram alguns ajustes no \*back-end\* com Natan e que já estão em \*stage\* e PR, com mais uma agenda à tarde para acompanhar o desenvolvimento ([00:02:32](https://docs.google.com/document/d/1xvljCJK-q2ieZ0zvlxkw4a_IQ7Qnwt6-PXTGMhQI_fM/edit?ouid=108913238464406425154#heading=h.amsejr1kt71d)).
  - **Finalização e Liberação de Código pela Renata Dias Batista**: Renata Dias Batista comunicou que finalizou o código na véspera, corrigiu falhas encontradas após a execução dos testes e estava no processo de abrir o PR. Eles pretendem liberar a entrega hoje ([00:02:32](https://docs.google.com/document/d/1xvljCJK-q2ieZ0zvlxkw4a_IQ7Qnwt6-PXTGMhQI_fM/edit?ouid=108913238464406425154#heading=h.amsejr1kt71d)).
  - **\*\*Planejamento de Ajustes no \*Widgets\*\*\***: Natan Rodrigues De Oliveira perguntou a Renata Dias Batista sobre o início dos trabalhos nos \*widgets\*, que deve ocorrer talvez no final da próxima semana. Natan Rodrigues De Oliveira planeja deixar o ambiente preparado para eles até terça ou quarta-feira, após ajustar as solicitações da Érica, passar pelo PR e migrar o código, o que envolve testes e adaptação ([00:02:32](https://docs.google.com/document/d/1xvljCJK-q2ieZ0zvlxkw4a_IQ7Qnwt6-PXTGMhQI_fM/edit?ouid=108913238464406425154#heading=h.amsejr1kt71d)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=kkhyQGF6gwAFhZZlwTVJDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 17 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Renata Dias Batista:** Bom dia.  
**Maicon Barbosa Fiuza:** Bom dia,  
**Natan Rodrigues De Oliveira:** Bond.  
**Maicon Barbosa Fiuza:** gente.  
**Renata Dias Batista:** Eu tô com a energia do Michael, do Natã também.  
**Maicon Barbosa Fiuza:** Já deu, né, gente?  
**Natan Rodrigues De Oliveira:** Nossa, tô bem bem cansado,  
**Maicon Barbosa Fiuza:** Semaninha.  
**Natan Rodrigues De Oliveira:** cara. Não, e assim, eu eu falei eu falei pra gente para se a gente continuasse ali ia ficar aquele marasmo, cara.  
**Renata Dias Batista:** Ah, um teste.  
**Natan Rodrigues De Oliveira:** É, naquela sala de teste lá eh algumas coisas ainda não deram certo e aí imobilizou um monte de gente. A gente precisou dar uma atenção porque teve algumas alterações do nosso lado, né? E aí, como toda a diretoria tá esperando que suba hoje, tem que subir hoje, aí tá naquela pegada, você sabe,  
**Renata Dias Batista:** Aham.  
**Natan Rodrigues De Oliveira:** aquela pegada saudável,  
**Renata Dias Batista:** Nossa,  
**Natan Rodrigues De Oliveira:** né,  
**Maicon Barbosa Fiuza:** M.  
**Renata Dias Batista:** sim.  
**Natan Rodrigues De Oliveira:** de trabalho.  
**Renata Dias Batista:** Imagina o povo del tá doido mesmo.  
**Natan Rodrigues De Oliveira:** Tá, eu não sei se não sei se o vai colar, né?  
   
 

### 00:01:18

   
**Maicon Barbosa Fiuza:** Uhum. O Renato também tava lá, né? Aí ele teve que dar uma saída.  
**Natan Rodrigues De Oliveira:** Uhum. Acho que ele só volta depois das duas, duas e pouco, mas foi bom a gente ter saído pelo menos para respirar um pouco. Eh, vocês querem, vocês querem fazer aqui só nós mesmo? Sim, só para adiantar.  
**Maicon Barbosa Fiuza:** Vai  
**Natan Rodrigues De Oliveira:** Bom, a minha parte eh, eu tô eu tô com PR aberto ali, né, se vocês puderem ver, eh, é só para, pra gente não fazer o cancelamento duplo do contrato, porque senão ele lança sessão e a gente não manda paraa LAP. Eh, quando ontem a gente precisou fazer isso, né, manual, e aí eu não consegui, eu fiz o cancelamento, só que eu não consegui mandar paraa Lap, deu erro por conta desse double double cancelamento aí. E aí eu tive que mandar para lap. E aí para evitar isso eu só tirei ali, coloquei um condicional para evitar. Beleza? De resto, eu tô na sala ali mobilizado para ir fazendo os ajustes necessários. Eu entendo que com os nossos últimos ajustes não teria mais tanta coisa para fazer, só mesmo validar.  
   
 

### 00:02:32

   
**Natan Rodrigues De Oliveira:** Para as mudanças do fronte, eu rodei um consignado em stage e tá tudo certo também, né? Então a gente consegue subir o fronte sem muitas preocupações.  
**Maicon Barbosa Fiuza:** Boa. Posso falar aqui também? Então, ontem também tava no teste ali ontem e hoje a gente subiu algumas coisas ali junto com o Nathan na no backou alguns ajustes do nosso lado, mas já tão stage em PR inclusive. Aí à tarde acho que tem mais uma agenda lá aí acompanhar para ver se surge mais alguma coisa.  
**Renata Dias Batista:** Beleza. Eh, eu finalizei ontem e o código e aí fui rodar os testes de novo, quebraram algumas coisinhas, eu corrigi e aí eu tô aqui abrindo o pé, tentando dar uma organizada aqui, mas eh já libero essa aí  
**Maicon Barbosa Fiuza:** Оa.  
**Renata Dias Batista:** hoje.  
**Natan Rodrigues De Oliveira:** Ô,  
**Maicon Barbosa Fiuza:** M.  
**Natan Rodrigues De Oliveira:** ô, rei, só para perguntar, você, você começa a mexer no widgets já semana que vem,  
**Renata Dias Batista:** Hum, não sei. Acho que no final, talvez.  
**Natan Rodrigues De Oliveira:** no final de tá, eu vou deixar preparado. Tem algumas coisinhas só para ajustar ali. É, mas aí eu tento deixar preparado pr você poder mexer já pela main ali e ter tudo atualizado,  
**Renata Dias Batista:** Угу.  
**Natan Rodrigues De Oliveira:** tá? Eu acho que até terça-feira eu já consigo subir, porque tem tanto ajuste que a Érica pediu, isso já foi feito, só que precisa passar pelo PR e aí precisa do Mateus, só que também por conta dos testes de autoecut teve alguns ajustezinhos e aí eu vou migrar pro ID, adaptar, fazer teste e tudo mais. Então até terça, quarta eu acho que eu consigo. Aí eu libero para você, tá?  
**Renata Dias Batista:** Uhum. Tranquilo.  
**Natan Rodrigues De Oliveira:** Beleza,  
**Renata Dias Batista:** Beleza.  
**Natan Rodrigues De Oliveira:** valeu gente. Acho que é isso, então.  
**Maicon Barbosa Fiuza:** Valeu, gente.  
**Natan Rodrigues De Oliveira:** Bom final de semana para vocês.  
**Renata Dias Batista:** Que mais também.  
**Natan Rodrigues De Oliveira:** Até mais.  
**Maicon Barbosa Fiuza:** Valeu,  
**Natan Rodrigues De Oliveira:** Ча.  
**Renata Dias Batista:** M.  
   
 

### A transcrição foi encerrada após 00:04:23

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr