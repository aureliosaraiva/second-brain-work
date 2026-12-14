# ð Observações  

 abr. 28, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA0MjhUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?usp=drive_web&tab=t.yddh28x3tf35) 

  
  

### Resumo

O retorno às atividades e as tarefas pendentes de documentoscopia e comprovante de renda foram avaliados, com testes bem-sucedidos do fluxo CAF em *staging* e a configuração para o OCR.  
  
**Retomada de Atividades e Tarefas**  
Gustavo Akira Uekita retornou das férias, retomando o trabalho técnico, que inclui telas de documentoscopia e comprovante de renda/residência. A situação atual de trabalho é considerada melhor em comparação com períodos intensos de projetos anteriores.  
  
**Testes CAF e Integração OCR**  
Os testes de CAF em *staging* foram bem-sucedidos, confirmando que o fluxo e as validações funcionam corretamente com documentos fraudulentos e autênticos. Foi confirmado que o sistema de CAF apenas verifica a autenticidade, não o tipo de documento, exigindo o uso de OCR para essa verificação.  
  
**Estratégia de Custo OCR**  
A estratégia acordada é utilizar o OCR da CAF primeiro para verificar o tipo de documento (custo de R$0,80) e, em seguida, executar a validação antifraude (custo de R$1,90). Essa abordagem visa economizar no antifraude ao tratar o *refluxo* antes da validação.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Adicionar Mídias: Colocar prints de tela e vídeos da experiência na documentação. Puxar recursos do Figma para inclusão.
  - \[Gustavo Akira Uekita\] Consultar Richard: Perguntar ao Richard sobre como realizar a configuração do OCR no portal CAF.
  - \[Gustavo Akira Uekita\] Documentar Configuração: Criar documentação no Confluence sobre a configuração da CAF. Incluir prints de tela do processo de configuração.
  - \[Gustavo Akira Uekita\] Verificar OCR: Verificar com Bernardo sobre o esforço e tempo para implementar o endpoint de teste do OCR em staging.
  - \[Guilherme Malinski\] Notificar Fraude: Informar o time de fraude sobre os resultados dos testes técnicos de documentos em staging.
  - \[Henrique Luiz Sousa\] Abrir Spikes: Abrir e compartilhar os cards de Spike que estão pendentes no canal.

  
  

### Detalhes

  - **Retorno às Atividades e Visão Geral de Tarefas**: Gustavo Akira Uekita retornou das férias e expressou disposição para retomar as atividades, reconhecendo que há bastante trabalho técnico pela frente ([00:00:00](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.l8auouh5qg8k)). As tarefas pendentes incluem telas para documentoscopia e comprovante de renda/residência, além de finalizar a última parte da CAF para \*backend\* antes de passar para o \*front end\*. Comparando com o período do projeto Consignado, que envolvia trabalho em finais de semana, a situação atual é considerada bem melhor ([00:01:29](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.8qc77mk2xs5a)) ([00:04:07](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.ex9zctq7dsji)).
  - **Análise de Risco e Ambientes de Trabalho**: Os participantes relembraram épocas de trabalho intenso, como durante o projeto Consignado e eventos de \*war room\*, com Henrique Luiz Sousa mencionando ter ficado assustado ao se juntar à equipe durante esses períodos ([00:02:26](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.b80wytj9zcrl)). Luiz Morais e Henrique Luiz Sousa também compartilharam experiências de longas horas de trabalho em empregos anteriores, incluindo finais de semana, o que reforça a percepção atual de que a equipe está bem por não ter \*war room\* diário ou trabalho de fim de semana ([00:04:07](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.ex9zctq7dsji)).
  - **Atualizações sobre Testes e Integração CAF**: Gustavo Akira Uekita confirmou que os testes de CAF em \*staging\* foram bem-sucedidos, passando o fluxo e as validações corretamente com documentos autênticos e modificados (fraude). A CAF em \*staging\* comporta-se como em produção, verificando a autenticidade dos documentos, e foi verificado que eles checam apenas a autenticidade, não o tipo de documento (residência ou renda), exigindo a necessidade do OCR para essa verificação ([00:06:03](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.9rsh1m2ernzi)). Também foi revisado um \*Pull Request\* (PR) do time de \*Auth\* sobre uma nova variável na política de validação de dados pessoais ([00:07:42](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.f8cxgg1sxl2a)).
  - **Progresso em Documentação e Spike Obsidian**: Luiz Morais informou que enviou dois PRs relacionados à configuração de nuvem para a base de conhecimento Obsidian e a \*skill\* de ingestão de conhecimentos. Eles também atuaram em um \*Spike\* e refinaram uma apresentação para o \*hands-on\*, com um rascunho (draft) já finalizado. Guilherme Malinski completou a verificação da CAF na documentação e está testando o \*Cloud\* ([00:08:56](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.etsll7ppo5ee)).
  - **Discussão sobre Implementação e Teste do OCR da CAF**: Guilherme Malinski levantou a questão do \*endpoint\* de OCR da CAF, que eles haviam oferecido para testes em \*staging\*. O time de fraude rodará um \*back test\* para avaliar a performance do OCR na extração de diferentes formatos de imagem ([00:10:21](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.nc1730hyv6fl)). Guilherme Malinski perguntou a Gustavo Akira Uekita se implementar o \*endpoint\* de teste em \*staging\* seria um esforço significativo, dada a preocupação com o tempo de resposta ([00:11:31](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.uv5q3onj1c05)).
  - **Viabilidade Técnica da Chamada OCR**: Gustavo Akira Uekita explicou que o OCR seria uma chamada via \*template\*, assim como outras verificações da CAF, e não exigiria desenvolvimento, mas sim uma configuração no portal da CAF ([00:11:31](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.uv5q3onj1c05)). A única modificação técnica necessária seria no retorno esperado da CAF. Gustavo Akira Uekita se comprometeu a documentar o processo de configuração no Confluence com capturas de tela, após consultar o Richard ([00:12:39](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.94htlzgq6s3g)).
  - **Estratégia de Chamada OCR e Custos**: Guilherme Malinski expressou o desejo de rodar o OCR em \*staging\* para testar o tempo de resposta, pois \*back tests\* podem ser muito rápidos e não refletir o desempenho em produção ([00:12:39](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.94htlzgq6s3g)). O objetivo é chamar o OCR antes da validação do documento para verificar se o documento enviado corresponde ao tipo esperado (renda) ([00:13:41](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.vcpxe8x7bjkm)). Essa estratégia envolve duas chamadas distintas para a CAF (OCR e verificação antifraude), gerando dois custos diferentes: R$0,80 para o OCR e R$1,90 para o antifraude, visando economizar no antifraude ao tratar o \*refluxo\* primeiro ([00:14:41](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.ye42wbeuzl83)).
  - **Próximos Passos para Implementação e Planejamento**: Gustavo Akira Uekita considerou que o teste da nova configuração do OCR em \*staging\* é viável, se não for muito complexo. Eles concordaram em testar o OCR alterando as variáveis de ambiente, com Guilherme Malinski informando o time de fraude sobre os testes técnicos. Guilherme Malinski sugeriu adiar a discussão sobre tarefas e o refinamento de \*cards\* para a \*planning\* marcada ([00:16:36](https://docs.google.com/document/d/1MXrkfjpA-Om0IMyU3FANJ_UI5yJf3jKBQ3N91JSwZew/edit?ouid=108913238464406425154#heading=h.tvgl8kvmo36k)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=_-e793ar69QJ8GpUpemQDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 28 de abr. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Yeah.  
**Erika Miwa Takahama:** Bom dia.  
**Gustavo Akira Uekita:** Onde éca?  
**Erika Miwa Takahama:** Indo de volta.  
**Gustavo Akira Uekita:** Obrigado.  
**Erika Miwa Takahama:** Curtiu suas férias? Descansou.  
**Gustavo Akira Uekita:** Ah, discutei bastante isso aí.  
**Erika Miwa Takahama:** Que bom.  
**Gustavo Akira Uekita:** Vou táar com tudo aí.  
**Erika Miwa Takahama:** É isso. Que bom que descansou de volta ao caos.  
**Gustavo Akira Uekita:** Ah, só o básico.  
**Erika Miwa Takahama:** Mentira. Tá ótimo. Tá, tá fácil  
**Gustavo Akira Uekita:** Que isso?  
**Erika Miwa Takahama:** aqui.  
**Gustavo Akira Uekita:** Toda vez que alguém me fala isso não tá  
**Erika Miwa Takahama:** É,  
**Gustavo Akira Uekita:** fi.  
**Erika Miwa Takahama:** então eu acho que não tá fácil não, mas tudo bem. Só para não te assustar,  
**Gustavo Akira Uekita:** Ai tá certo.  
**Erika Miwa Takahama:** né? Na volta aqui.  
**Gustavo Akira Uekita:** Ah, eu já tô esperando já. Já aquela hora já tá assim, ó. Já tô vendo assim, ó,  
**Erika Miwa Takahama:** Você já voltou e já tá fazendo 1 coisas.  
   
 

### 00:01:29

   
**Gustavo Akira Uekita:** monte. Ah, já estamos fazendo teste, já estamos fazendo as coisas, já tô analisando outras coisas também, já tô pensando que tem bastante coisa para fazer tecnicamente,  
**Erika Miwa Takahama:** Eh,  
**Gustavo Akira Uekita:** né? Porque tem as telas da tanto da  
**Erika Miwa Takahama:** É.  
**Gustavo Akira Uekita:** documentoscopia quanto da de comprovante de renda, residência. Tem as coisas de terminar essa parte, última parte da CAF, né, para back end. Aí depois a gente vai pro front  
**Erika Miwa Takahama:** É.  
**Gustavo Akira Uekita:** já, já estivemos bem piores já sendo bem  
**Erika Miwa Takahama:** Ah, então tá tudo bem. Então,  
**Gustavo Akira Uekita:** sincero.  
**Erika Miwa Takahama:** ó, sentir confiança. Quer dizer que tá aguenta mais uns três projetos ao mesmo tempo.  
**Gustavo Akira Uekita:** Ah, não. É que é que quando teve a época do consignado  
**Erika Miwa Takahama:** Ah, esse daí foi tenebroso mesmo.  
**Gustavo Akira Uekita:** era e era final de semana  
**Erika Miwa Takahama:** Me falaram.  
**Gustavo Akira Uekita:** trabalhando.  
**Erika Miwa Takahama:** Meu Deus,  
**Gustavo Akira Uekita:** É, era, aí eu eu lembro que era tipo,  
   
 

### 00:02:26

   
**Erika Miwa Takahama:** queim  
**Gustavo Akira Uekita:** ah, pegou um sábado 12 horas trabalhando assim, ó,  
**Erika Miwa Takahama:** tristeza.  
**Gustavo Akira Uekita:** tentando entender porque que alguma coisa tava dando errado. Aqui a gente tá desenvolvendo, tá indo com os que  
**Erika Miwa Takahama:** Tá tudo bem, gente. Mas tá tudo errado.  
**Gustavo Akira Uekita:** is B  
**Erika Miwa Takahama:** Cadeira, vai dar tudo certo.  
**Henrique Luiz Sousa:** Bom dia.  
**Erika Miwa Takahama:** Bom dia.  
**Gustavo Akira Uekita:** H  
**Henrique Luiz Sousa:** Que que vai dar errado  
**Erika Miwa Takahama:** Nada, nada vai dar errado.  
**Henrique Luiz Sousa:** aí?  
**Erika Miwa Takahama:** Você acha? Tudo vai dar extremamente certo.  
**Luiz Morais:** Bom dia,  
**Gustavo Akira Uekita:** Bom dia,  
**Henrique Luiz Sousa:** Bom dia.  
**Luiz Morais:** pessoal.  
**Erika Miwa Takahama:** Bom dia.  
**Henrique Luiz Sousa:** De um jeito,  
**Gustavo Akira Uekita:** Luís.  
**Henrique Luiz Sousa:** de um jeito ou de outro dá certo, né?  
**Erika Miwa Takahama:** Exato.  
**Henrique Luiz Sousa:** Vai remendando, vamos ajustando aí. Mas uma hora chega  
**Erika Miwa Takahama:** Tem que tem que dar certo. É,  
**Henrique Luiz Sousa:** lá.  
**Gustavo Akira Uekita:** Muitos ajustes  
   
 

### 00:03:14

   
**Erika Miwa Takahama:** não tem comoir.  
**Gustavo Akira Uekita:** finos.  
**Erika Miwa Takahama:** É,  
**Henrique Luiz Sousa:** Pode ter Warros no futuro.  
**Gustavo Akira Uekita:** Ah,  
**Henrique Luiz Sousa:** Pode.  
**Gustavo Akira Uekita:** por warum tá tudo bem.  
**Erika Miwa Takahama:** sabe?  
**Gustavo Akira Uekita:** Já aconteceu bastante já. Eu lembro que o Henrique entrou na época de Warum,  
**Henrique Luiz Sousa:** Ai ai.  
**Erika Miwa Takahama:** Ah,  
**Gustavo Akira Uekita:** na verdade  
**Henrique Luiz Sousa:** Eh, eu cheguei,  
**Gustavo Akira Uekita:** que  
**Henrique Luiz Sousa:** eu fiquei assustado. Fi céu,  
**Erika Miwa Takahama:** ja.  
**Henrique Luiz Sousa:** onde que eu vim? Onde eu vim parar? Ai,  
**Gustavo Akira Uekita:** era época tem lembrado,  
**Henrique Luiz Sousa:** ai.  
**Gustavo Akira Uekita:** era maior como toda semana eu falo assim, caraca  
**Henrique Luiz Sousa:** É,  
**Erika Miwa Takahama:** Eh,  
**Henrique Luiz Sousa:** não, o pior que quando eu cheguei tava no final da entrega do consignado, né? E aí, tipo, eu não sabia de nada assim,  
**Gustavo Akira Uekita:** Да.  
**Henrique Luiz Sousa:** de repente eu chego primeiro dia, a galera, o Akira falando: "Ah, fiquei no ar room até tantas horas da noite, não sei o que lá".  
   
 

### 00:04:07

   
**Henrique Luiz Sousa:** Aí no fim da semana o Pedro já falou alinha com o time para ficarem para entrar no ar room no fim de semana também. Eu falei: "Caraca, sei lá, uma, duas semanas ele pedindo para eu alinhar isso." Eu falei: "Putz, como é que eu vou pedir pra galera fazer entrar no ar room assim, desse jeito?" Acabei de chegar.  
**Luiz Morais:** Acabei de chegar. Olha como eu sou  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** legal.  
**Henrique Luiz Sousa:** caramba.  
**Gustavo Akira Uekita:** Então, para mim a gente, por isso que eu falo, tá tudo bem, gente, não tem, se a gente não tá Tra todo dia.  
**Luiz Morais:** Ela  
**Gustavo Akira Uekita:** e não tá tendo trabalhar final de semana tá tudo ótimo.  
**Erika Miwa Takahama:** É isso.  
**Luiz Morais:** lá no governo, cara, eu já tive que fazer mais de quase dois meses seguidos de final de semana do do chado.  
**Henrique Luiz Sousa:** Eh, eu fiz no Pag Seguro também quando eu quando eu era dev lá tinha chegado uma normativa 100 que a gente tinha que fazer implementar lá no your know your customer, né?  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** Aí, cara, a gente tinha que integrar com birô, coletar informações de do do cliente, validar aquelas informações se ele era pessoa politicamente exposta, se ele era se ele tava na lista de terroristas lá, acho que é o FAC, né, o nome da lista.  
   
 

### 00:05:23

   
**Erika Miwa Takahama:** Meu  
**Henrique Luiz Sousa:** Eh, gente, foi uma loucura.  
**Erika Miwa Takahama:** Deus,  
**Henrique Luiz Sousa:** Foram meses assim trabalhando,  
**Gustavo Akira Uekita:** Mum.  
**Henrique Luiz Sousa:** sei lá, 10, 12 horas por dia,  
**Guilherme Malinski:** M.  
**Henrique Luiz Sousa:** sábado, domingo e correndo. Terrível.  
**Erika Miwa Takahama:** altas emoções.  
**Henrique Luiz Sousa:** Eh,  
**Erika Miwa Takahama:** Fácil não é  
**Gustavo Akira Uekita:** Por isso que tá tudo correndo bem, gente. A gente não tá trabalhando no final de semana.  
**Guilherme Malinski:** Tem  
**Erika Miwa Takahama:** isso.  
**Gustavo Akira Uekita:** Tá tudo bem.  
**Erika Miwa Takahama:** A K falou que quer mais três projetos para trabalhar.  
**Gustavo Akira Uekita:** Tá muito.  
**Henrique Luiz Sousa:** ó, quea voltou animado, hein?  
**Erika Miwa Takahama:** É, ó,  
**Gustavo Akira Uekita:** A gente tem três já, gente,  
**Erika Miwa Takahama:** coitado.  
**Gustavo Akira Uekita:** tecnicamente. Então,  
**Henrique Luiz Sousa:** Aí,  
**Gustavo Akira Uekita:** vamos lá.  
**Henrique Luiz Sousa:** Gui, manda manda bala pro pro Atira aí, ó.  
**Erika Miwa Takahama:** Anda mais.  
**Henrique Luiz Sousa:** Manda  
**Guilherme Malinski:** que mandar mais ainda, né? Mais coisa  
   
 

### 00:06:03

   
**Henrique Luiz Sousa:** mais.  
**Guilherme Malinski:** ainda.  
**Gustavo Akira Uekita:** O Thaago não vai conseguir participar hoje que ele tá com a internet muito instável e ele tá indo até acreditas trabalhar.  
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** is  
**Gustavo Akira Uekita:** É, se falta internet aqui em casa também eu vou para lá, tá gente?  
**Luiz Morais:** então hoje da esquerda pra direita, pula Eh, ele tá no test stage,  
**Gustavo Akira Uekita:** Hã,  
**Luiz Morais:** tá? Aquele erro da Únicar aqui,  
**Gustavo Akira Uekita:** eu fiz os testes em staging da CAF,  
**Luiz Morais:** ó.  
**Gustavo Akira Uekita:** tá pessoal? Tá passando sim, tá certo, tudo certinho. Eu fiz testes com o meu, os meus documentos reais por causa que o o comportamento da CAF em staging já é o mesmo comportamento da CAF em produção, então eles realmente não tx, etc. Então é tipo, eles verificam mesmo se o documento é real, se o tá tudo certinho. Tanto que se vocês quis, eu coloquei os dois os dois exemplos aí, tanto de fraude que eu modifiquei meu modifiquei o documento, quanto de documento autêntico, funcionou certinho, pegou que tava modificado mesmo. Eu modifiquei tanto valores quanto,  
   
 

### 00:07:42

   
**Luiz Morais:** ST não reporta não,  
**Gustavo Akira Uekita:** não, não, não reporta,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** mas eh tem que usar um documento que realmente esteja modificado e tem que e usar um documento que realmente seja autêntico. Eh, eu também verifiquei que realmente eles não checam nada se é tipo se é residência, se é comprovante de renda para eles tanto faz, eles só checa autenticidade. Então é aqui precisa do OCR para verificar essa parte.  
**Henrique Luiz Sousa:** É  
**Gustavo Akira Uekita:** H, mas tá tudo passando certinho. Nosso fluxo tá tudo certo. Já foi o que foi aprovado. É para era para ser aprovado mesmo. Que que foi rejeitado? ferro para ser rejeitado, tá tudo certinho. Aí eu também vi um PR do time de alto que eles fiz que eles abriram hoje  
**Henrique Luiz Sousa:** Кру.  
**Gustavo Akira Uekita:** lá em Trust em relação a uma nova variável na política de personal data validation, se eu não me engano, que o time de fraude colocou lá para eles utilizarem. Era mudança simples,  
**Guilherme Malinski:** Over  
**Gustavo Akira Uekita:** já tá provado.  
**Luiz Morais:** Boa.  
   
 

### 00:08:56

   
**Luiz Morais:** Ontem eh mandei para Don esses dois PRs que tinham aqui, tava em revisão da configuração do cloud para conhecer base do obsidian e a skill para ingestão de conhecimentos do obsídian. Eh, e atuei no Spike. Eh, só parei um pouco para dar uma refinada numa apresentação. Eu vou fazer no rentes, especialmente na parte que a gente podear compartilhar hoje. Mas já fiz o draft no spike. Agora tô fase de revisão para eh depois dela fazer as tes e 100  
**Guilherme Malinski:** Eu tenho só para falar do da documentação ali, eu terminei tá a verificação da CAF aí, daí eu botei o o Cloud para trabalhar. Aí eu tô testando ele ainda. Eu não sei se eu se eu achei muito bom ainda algumas coisas ali. Então eu tô criando umas skills aqui para ele ficar mais certinho, para ele conseguir abrir mais coisa, achar só o que precisa. Então depois quem puder dar uma olhadinha lá só para ver se ficou legal. Eu tentei seguir o mesmo modelo no que já tinha em biometria, tá? no de biometria geral lá na descrição lá de algum como que vai funcionar a esteira. Só não coloquei print de tela ainda em nenhum vídeo da experiência ali ainda, mas depois eu coloco ali, depois eu eu puxo do Figma e coloco, tá?  
   
 

### 00:10:21

   
**Guilherme Malinski:** Mas acho que o geralzão ele tá bem detalhado, conforme o que eu tinha criado ali também, pra gente dar uma olhada, tá? Para tá com algumas regrinhas também específicas da experiência e como que esse componente ele vai ser construído aqui também, tá? Então, todo em monofolar, flexível, parametrizável, pra gente poder trocar tudo o que a gente quiser aqui dentro dessa experiência também. E aí também eu detalhei aí que depois eu vou vai ser viva, né, sobre o OCR que ele ainda tá em discussão, ele não tá implementado nessa primeira versão, tá? Então eu detalhei esse ponto aí também. Aí, eh, uma dúvida, ó, aquila, você comentou do testing stage ali da CAP, eu lembro quando você antes de você sair de férias que que a CAP falou que se a gente quisesse eles já deixariam disponível end point de OCR em stage para testar, mesmo sem estar contratado no produto. Aí uma dúvida, tá?  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** Eu já aí até para contextualizar, eu falei com o time de fraude para eles rodarem um back test lá pra gente ver primeiro se o CR ele tem uma performance boa pra gente, se ele consegue extrair de imagem PDF, JPG, com qualidade boa, ruim, como que tem que ser, né?  
   
 

### 00:11:31

   
**Guilherme Malinski:** Como que tá sendo essa extração pra gente aí sim definir se vai contratar ou não, tá? Mas aí eu fico com um pouco de dúvida do tempo que pode demorar de eu coletar essa imagem e solicitar o OCR da certo, sabe? Tipo, ele pode ser muito grande ou curto, eu não sei o tempo. Aí a minha pergunta é pra gente implementar esse end point para testar em staging é muito esforço? Você tem uma noção de como que  
**Gustavo Akira Uekita:** Eh,  
**Guilherme Malinski:** é?  
**Gustavo Akira Uekita:** não é um point novo, tá? Eh, a questão da CAF é o quê? A CAF, só para você ter uma noção, ela ela funciona via templates, né? Então, a gente chama um template para ela executar.  
**Guilherme Malinski:** Tá.  
**Gustavo Akira Uekita:** Então, no mesmo uma chamada que a gente, por exemplo, faria para fazer a parte de docum de verificação de comprom de renda, residência, a gente faria também para fazer o R, ou seja, é só uma chamada. Então, não teria nenhuma questão de desenvolvimento, a gente teria uma questão de configuração lá no portal da CF. Aí, aí até posso perguntar pro pro Richard como faz essa questão da configuração, etc.  
   
 

### 00:12:39

   
**Gustavo Akira Uekita:** Mas não seria demorado nesse sentido pra gente testar, verificar como funciona e qual era o resultado. A única coisa que ia ter é que a gente ia ter que modificar o retorno, né? Modificar o retorno que a gente espera da CAF, mas também não é nada demorado.  
**Guilherme Malinski:** Tá, eu queria Pode falar,  
**Luiz Morais:** Quando R, rapidinho, quando o R te passar aqui,  
**Guilherme Malinski:** Luiz.  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** puder fazer uma documentaçãozinha dessa configuração.  
**Gustavo Akira Uekita:** Ah, não. Se eu vou fazer, eu vou, eu vou, quando ele colocar tudo lá, eu vou tirar print das telas, vou colocar como configura lá dentro do lá dentro do confluence pra gente ter mapeado isso  
**Luiz Morais:** О.  
**Gustavo Akira Uekita:** também.  
**Guilherme Malinski:** Eh, é porque eu acho que se desse para testar len stage ia ser muito bom, sabe? Tipo, de forma fácil,  
**Gustavo Akira Uekita:** Hum.  
**Guilherme Malinski:** porque eu não sei se o backtest ele pode ser eh falar manipulado, mas não é manipulado, né? Mas tipo assim, com certeza ele vai ter um menor tempo do que chamando aqui.  
**Luiz Morais:** dar um retorno hard code lá para  
**Guilherme Malinski:** É,  
   
 

### 00:13:41

   
**Gustavo Akira Uekita:** Eh  
**Guilherme Malinski:** então eu não sei, tá ligado?  
**Luiz Morais:** você.  
**Guilherme Malinski:** Pelo que eu vi, eles vão fazer direto na plataforma lá. Daí eu não sei como que é, né? Mas eu eu lembro quando eu a gente fez lá das API, não sei se conhecem as API lá que dá para consulta de débitos, é um outro fornecedor que consulta se os carros do cliente ele tem débitos, né? E e essa consulta no back test, ela foi muito rápida. muito tipo muito muito rápido. É 500 placas lá, muito rápido. E aí lá no em produção quando a gente ligou, né, ela já tava um pouquinho mais demorada do que o esperado, mas daí não tinha problema que era lá pro fim da esteira. Mas como aqui no fluxo de residência que a gente criou, a gente quer tentar rodar o OCR antes de finalizar a experiência toda para identificar se o que ele mandou realmente foi uma renda, que é aquele ponto que a gente comentou. Eu posso avisar que eu tô mandando uma renda, mas hoje a certa não me fala se aquilo é uma renda mesmo. E isso só tem dentro do produto do OCR. Essa validação, ele vem dentro do produto do OCR.  
   
 

### 00:14:41

   
**Guilherme Malinski:** Então depois que eu coleto, eu queria chamar o OCR antes de pedir a validação do documento lá pela certa.  
**Gustavo Akira Uekita:** Hum.  
**Guilherme Malinski:** Esse é o resumão,  
**Gustavo Akira Uekita:** Então,  
**Guilherme Malinski:** entendeu?  
**Gustavo Akira Uekita:** basicamente, você iria querer duas chamadas. Você queria uma chamada de OCR,  
**Guilherme Malinski:** Isso.  
**Gustavo Akira Uekita:** uma paraa gente fazer antes e uma chamada depois para fazer a verificação.  
**Luiz Morais:** tem custo das duas chamadas,  
**Guilherme Malinski:** Isso.  
**Gustavo Akira Uekita:** Eh, teria o custo das duas chamadas por causa que seriam duas transações diferentes,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** tá? Então, por exemplo,  
**Guilherme Malinski:** Sim.  
**Gustavo Akira Uekita:** seriam custos diferentes, porque um só iria fazer CR, outro iria rodar todas as outras validações de fraude.  
**Luiz Morais:** vai querer condicionar chamadas, por exemplo,  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** se não for o documento da lista aceita, nem rode a validação para não pagar a validação desnecessária.  
**Gustavo Akira Uekita:** pô, aí teria que ver como funciona lá dentro do template. É uma boa pergunta, mas eu sei que os custos seriam teriam teriam um custo, tipo assim, se a gente fizesse duas chamadas, seriam dois custos diferentes, né?  
   
 

### 00:15:41

   
**Gustavo Akira Uekita:** Eh, seria esses custos aí,  
**Guilherme Malinski:** É,  
**Gustavo Akira Uekita:** imagina.  
**Guilherme Malinski:** aí, ó, do OCRD a gente conseguiu um mini descontinho, tá? 80 centavos agora cada documento que a gente pede para eles extraírem. E o antipalude lá, ele é 1,90, tá? Então, na estratégia que a gente desenhou ali no Figma,  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** para já tentar eh tratar um refluxo antes que ele aconteça, né? Então, eu teria que chamar o CR primeiro, ver se tá certinho, se esse é um documento mesmo que eu pedi, se não é, se é outro. falo pro cliente enviar outro, caso não seja o que eu quis, antes de eu pedir uma validação. Então, já economiza um pouquinho no antifraudde também. Então, é uma depois depois se vocês quiserem também nessa documentação que eu fiz, tá lá o vídeo do dia que a gente fez o refinamento, tá? Então esse vídeo do refinamento também ele eu expliquei lá disso daí,  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** tá? De como foi construído pensando nisso.  
   
 

### 00:16:36

   
**Guilherme Malinski:** Mas acho que é isso, é só para perguntar.  
**Luiz Morais:** О.  
**Guilherme Malinski:** Eh, aí o se se der, mano, se der muito assim de você ver com o Bernardo lá se como que funciona essa chamada, se é muita coisa, porque daí eu já queria testar pelo menos um ou outro só para ter uma noção do tempo, pra gente já poder deixar isso bem definido ali, tá?  
**Gustavo Akira Uekita:** É, acho que acho que dá pra gente, por exemplo, a gente fazer Se não der, tipo assim, se não for muito difícil fazer uma configuração de uma nova transação, etc., eu acho que dá para fazer tranquilo, sim. A gente só muda as variáveis de ambiente. Aí depois você vê que a gente vai executar mesmo, aí a gente pode pensar numa estratégia para fazer o CR e depois a comprovante,  
**Guilherme Malinski:** Não, isso. Perfeito.  
**Gustavo Akira Uekita:** sem problemas.  
**Guilherme Malinski:** Beleza. Aí você vai me avisando aí que daí eu vou avisando o time de fraude lá também, porque da mesma forma que eles vão rodar um back test, a gente testa aqui um um ou dois documentos ali tecnicamente, só para ver como que vai ser, tá?  
**Gustavo Akira Uekita:** Beleza.  
**Guilherme Malinski:** Show, show de bola. Eh, eu ia falar um pouquinho do de algumas tarefas que já dá para puxar, mas a gente tem a planing, tá? Então a gente vai lá na plan lá que o a gente marcou e aí a gente pode refinar tudo que a gente tem e tudo que a gente pode puxar, entendeu? Então calma aí,  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** Akira,  
**Henrique Luiz Sousa:** Beleza.  
**Guilherme Malinski:** calma um pouquinho aí, já vai vir, hein? Espera um pouquinho. Tá  
**Henrique Luiz Sousa:** É, eu vou abrir os cards de Spike também que estão comigo aí.  
**Guilherme Malinski:** chegando.  
**Henrique Luiz Sousa:** Daqui a pouquinho eu mando lá no canal para vocês.  
**Guilherme Malinski:** Valeu, Henrique. Obrigado.  
**Henrique Luiz Sousa:** Boa.  
**Guilherme Malinski:** Fechou, galera. Bom dia e bom tempo.  
**Luiz Morais:** Leu, pessoal.  
**Henrique Luiz Sousa:** Valeu,  
**Gustavo Akira Uekita:** Pos  
**Henrique Luiz Sousa:** gente.  
**Erika Miwa Takahama:** Valeu, gente. Tchau.  
**Henrique Luiz Sousa:** Ciao. Ciao.  
   
 

### A transcrição foi encerrada após 00:18:24

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr