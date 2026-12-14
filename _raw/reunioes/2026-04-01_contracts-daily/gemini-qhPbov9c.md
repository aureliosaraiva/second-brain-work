# ð Observações  

 1 de abr. de 2026

## \[Contracts\] Daily

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MDFUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.unx1ngh71ysf) 

  

### Resumo

Revisão do status de cartões e atualizações de histórias seguida por uma discussão sobre o fluxo de cancelamento de contrato e armazenamento de documentos assinados.  
  
**Status de Cartões e Code Review**  
Natan Rodrigues De Oliveira informou que uma solicitação de code review está pendente, com baixo impacto na produção, planejando solicitar a aprovação para a master. Maicon Barbosa Fiuza e Renata Dias Batista atualizaram sobre suas histórias, incluindo a implementação de webhooks e ajustes no SGM para cancelamento de contrato.  
  
**Custos e Fluxo de Cancelamento**  
A equipe confirmou que não há custo direto para cancelar um contrato antes da assinatura do cliente, apenas o impacto de aumento no armazenamento S3 de documentos PDF. A decisão foi que o único impacto de custo conhecido é o aumento no armazenamento no S3 de documentos PDF, caso o contrato tenha sido enviado ao cliente.  
  
**Armazenamento de Contratos Assinados**  
O fluxo de contratos assinados foi detalhado, ficando os documentos internamente, embora um endpoint tenha sido criado para a URL pré-assinada, permitindo ao cliente puxar o documento. Guilherme Malinski verificará se o anexo no MDO é enviado para documents, dada a prática de analistas de salvar o documento no S3 ou ficha MDO.

### Detalhes

  - **Status de Cartões Fechados e Code Review**: Natan Rodrigues De Oliveira perguntou se alguém tinha comentários sobre algum cartão fechado no dia anterior, mas Maicon Barbosa Fiuza afirmou que não tinha. Natan Rodrigues De Oliveira mencionou ter uma solicitação em code review e planeja pedir aprovação para movê-la para a master, observando que o impacto na produção é baixo ([00:00:00](https://docs.google.com/document/d/1htBdAi3EcsFBgPLF_VhKTHSX8uls9Hpy6N4qhPbov9c/edit?ouid=108913238464406425154#heading=h.ls3vt4gdzx98)).
  - **Atualizações de Histórias em Desenvolvimento**: Renata Dias Batista começou a implementar a história de escrever os webhooks, e eles estão atualmente investigando as alterações necessárias. Maicon Barbosa Fiuza está trabalhando na parte do SGM para complementar a opção de cancelamento de contrato e está quase finalizando os ajustes antes de subir para teste. Natan Rodrigues De Oliveira criou um spike para a migração de um componente para CJ Widgets e está pesquisando a documentação com Mateus para determinar a melhor abordagem ([00:04:07](https://docs.google.com/document/d/1htBdAi3EcsFBgPLF_VhKTHSX8uls9Hpy6N4qhPbov9c/edit?ouid=108913238464406425154#heading=h.rzef5vays7v8)).
  - **Dúvidas sobre Cancelamento de Contrato e Custos**: Guilherme Malinski levantou a questão sobre se há custos ou impactos para a aplicação ao cancelar e gerar novos contratos. Natan Rodrigues De Oliveira e Renata Dias Batista concordaram que não há custo direto para cancelar um contrato antes da assinatura do cliente ([00:05:20](https://docs.google.com/document/d/1htBdAi3EcsFBgPLF_VhKTHSX8uls9Hpy6N4qhPbov9c/edit?ouid=108913238464406425154#heading=h.wdzell6goaj1)). O único impacto de custo conhecido é o aumento no armazenamento no S3 de documentos PDF, caso o contrato tenha sido enviado ao cliente ([00:06:30](https://docs.google.com/document/d/1htBdAi3EcsFBgPLF_VhKTHSX8uls9Hpy6N4qhPbov9c/edit?ouid=108913238464406425154#heading=h.hzlvrdl3ivjd)).
  - **Fluxo de Contratos Assinados e Armazenamento**: A equipe discutiu o destino dos contratos assinados, com Natan Rodrigues De Oliveira esclarecendo que eles ficam internamente. Maicon Barbosa Fiuza criou um endpoint para adicionar a URL pré-assinada para o endpoint get assinaturas, permitindo que o cliente puxe o documento para o lado deles. Erika Miwa Takahama e Guilherme Malinski mencionaram que os analistas salvam o documento no S3 deles ou na ficha MDO, e Guilherme Malinski planeja verificar com Malvar se o anexo no MDO é enviado para documents ([00:07:38](https://docs.google.com/document/d/1htBdAi3EcsFBgPLF_VhKTHSX8uls9Hpy6N4qhPbov9c/edit?ouid=108913238464406425154#heading=h.s6kd9imdp1pp)).
  - **Pendências de Reunião Anterior**: Guilherme Malinski mencionou que tinha uma dúvida de uma reunião anterior sobre o alinhamento para o teste integrado, mas não conseguiu se lembrar do tópico. Erika Miwa Takahama sugeriu verificar as anotações da reunião de ontem, e Guilherme Malinski planeja analisar o e-mail de anotações e enviar a dúvida posteriormente ([00:07:38](https://docs.google.com/document/d/1htBdAi3EcsFBgPLF_VhKTHSX8uls9Hpy6N4qhPbov9c/edit?ouid=108913238464406425154#heading=h.s6kd9imdp1pp)).

### Próximas etapas sugeridas

  - \[Natan Rodrigues De Oliveira\] Solicitar Aprovação: Pedir aprovação do código de revisão.
  - \[Natan Rodrigues De Oliveira\] Integrar Master: Colocar o código aprovado na master.
  - \[Maicon Barbosa Fiuza\] Ajustar Contrato: Fazer ajustes no código de cancelamento.
  - \[Maicon Barbosa Fiuza\] Testar SG1: Subir ajustes para staging testar SG1.
  - \[Guilherme Malinski\] Verificar Documentos: Perguntar a Malvar sobre fluxo de documentos MDO.
  - \[Guilherme Malinski\] Revisar Notas: Verificar anotações reunião de ontem. Enviar o item pendente.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=G3vjRB4hWL7XLy04OcA8DxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 1 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, Natã?  
**Natan Rodrigues De Oliveira:** Alô.  
**Maicon Barbosa Fiuza:** Beleza?  
**Natan Rodrigues De Oliveira:** Tá bem. Alô.  
**Maicon Barbosa Fiuza:** Hô agora.  
**Natan Rodrigues De Oliveira:** Tá bem,  
**Maicon Barbosa Fiuza:** Tô bem, bicho.  
**Natan Rodrigues De Oliveira:** mano.  
**Renata Dias Batista:** Bom dia, pessoal.  
**Natan Rodrigues De Oliveira:** Bom dia,  
**Renata Dias Batista:** Так.  
**Erika Miwa Takahama:** Bom dia,  
**Maicon Barbosa Fiuza:** Dia  
**Natan Rodrigues De Oliveira:** Bom dia,  
**Renata Dias Batista:** Bom dia,  
**Natan Rodrigues De Oliveira:** M.  
**Maicon Barbosa Fiuza:** Ja.  
**Natan Rodrigues De Oliveira:** Ah. Gente, podemos começar?  
**Maicon Barbosa Fiuza:** Bora.  
**Natan Rodrigues De Oliveira:** Beleza, vou compartilhar aqui. M. Tá. Alguém quer comentar sobre algum card que foi fechado ontem?  
**Maicon Barbosa Fiuza:** Não, mano.  
**Natan Rodrigues De Oliveira:** Beleza. Em code review tenho essa minha aqui. Eu vou vou pedir pro pessoal ali dar um approve. Eu coloco ela para master, tá? Isso aqui não tem muito impacto em produção, não. Eh, ô rei, tem uma história com você.  
   
 

### 00:04:07

   
**Natan Rodrigues De Oliveira:** escrever os web hooks.  
**Renata Dias Batista:** Isso. Isso aí eu peguei ontem para poder começar a implementar. Então eu tô eh fazendo aqui um trabalho só aquele de para mesmo para ver o que que tinha um outro para ver ali o que que eu vou precisar alterar em cada um. Então, tô só investigando essa parte mesmo.  
**Natan Rodrigues De Oliveira:** Beleza. Eh, Maon, tem uma história contigo. complementar a opção de cancelamento do contrato.  
**Maicon Barbosa Fiuza:** Boa. Tô fazendo a parte do SGM agora. Aí o nosso amigão CIL já deu um helpzaço, então já tá quase pronto ali. Só vou colocar uns ajustes ali que ele acabou montando errado. Aí eu vou subir para sta para poder testar ali a parte do SG1.  
**Natan Rodrigues De Oliveira:** fechou. E tem um, eu criei um spike para fazer a migração do nosso componente pro CJ Widgets. Eh, eu tô conversando com o Mateus ali também, vendo as documentações para ver como que a gente vai fazer da melhor forma possível. E é isso, tá? Eu puxei esse cara hoje de manhã, beleza?  
   
 

### 00:05:20

   
**Maicon Barbosa Fiuza:** Beleza.  
**Natan Rodrigues De Oliveira:** Eh, algum Não, aqui não tem muita coisa não, né? É mais pendências mesmo, esperando o desenvolvimento. Fechou, gente. Então, do board, acho que é isso. Algum comentário, alguma pendência? Bloqueio  
**Renata Dias Batista:** Não, não.  
**Natan Rodrigues De Oliveira:** fechou.  
**Guilherme Malinski:** Mano, eu acho que eu tinha uma dúvida, só tô procurando aonde que eu anotei. Eu anotei. Pera aí.  
**Natan Rodrigues De Oliveira:** Tá em paz.  
**Guilherme Malinski:** Calma aí que eu tô tentando achar o que que era agora. Ah, tá. Não era isso aqui, era outra coisa. Mas isso aqui também serve. A gente tem custo para cancelar um contrato e gerar um novo? a gente tem algum custo para nossa aplicação, alguma pode dar algum problema sempre gerar, cancelar, gerar, cancelar, gerar um novo. Esse fluxo pode trazer algum impacto aqui paraa nossa esteira ou  
**Natan Rodrigues De Oliveira:** Hum. Não que eu saiba,  
**Guilherme Malinski:** não?  
**Natan Rodrigues De Oliveira:** a gente não custo de cancelar contrato.  
   
 

### 00:06:30

   
**Natan Rodrigues De Oliveira:** Ah, se a gente parar para pensar o contrato que a gente envia pro cliente, né? Caso esse contrato já tenha sido enviado pro cliente, eh, a gente a gente armazena o documento em PDF num S3, né? Então, aumenta só essa questão de armazenamento,  
**Guilherme Malinski:** Так.  
**Natan Rodrigues De Oliveira:** mas de custo direto eu não sei. Ô re, você saberia responder com relação ao  
**Renata Dias Batista:** Eh,  
**Natan Rodrigues De Oliveira:** click?  
**Renata Dias Batista:** pelo que eu vi, não tinha nada não. Eh, e aí é importante falar que esse cancelar é antes da pessoa assinar, né? É. Então,  
**Guilherme Malinski:** Isso  
**Renata Dias Batista:** pelo que eu vi lá, não vi nada de cobrança ou ou nada parecido, não.  
**Guilherme Malinski:** não tá pra nossa aplicação também não deve ter impacto, né? Tipo, não deve, sei lá,  
**Natan Rodrigues De Oliveira:** Não.  
**Renata Dias Batista:** É fora isso que o Natã falou.  
**Natan Rodrigues De Oliveira:** M.  
**Guilherme Malinski:** tá? E aí o outro, eh, tá, hoje todos os nossos contratos que o cliente assina, ele vai lá para documents, a gente manda para algum lugar hoje ou não?  
**Natan Rodrigues De Oliveira:** Não, só fica aqui dentro de casa.  
   
 

### 00:07:38

   
**Natan Rodrigues De Oliveira:** Na verdade, a gente até criou o Michael, né? Criou um um end point, não, ele adicionou a a URL pré-assinada pro endp get assinaturas, que aí auto, se eu não me engano, puxa esse documento pro lado deles, tá?  
**Guilherme Malinski:** Так.  
**Natan Rodrigues De Oliveira:** Mas a gente não envia para documa, manualmente, provavelmente.  
**Erika Miwa Takahama:** vocês sabem se o provavelmente os analistas devem salvar isso em algum lugar,  
**Natan Rodrigues De Oliveira:** Isso. Eu sei que eles colocam no S3 deles do lado de  
**Erika Miwa Takahama:** né?  
**Natan Rodrigues De Oliveira:** lá.  
**Guilherme Malinski:** É, eles salvam na ficha lá. Aí, Érica. Aí eu vou ver lá com o Malvar depois se quando eles anexam lá no MDO, se ele vai para documents lá de lá. Aí eu não sei.  
**Erika Miwa Takahama:** Tá. É porque eu tô me lembrando de Autofim,  
**Natan Rodrigues De Oliveira:** M.  
**Erika Miwa Takahama:** ele também quando chega em formalização eles pegam contrato e colocam no drive. Espero que o aqui não seja assim.  
**Guilherme Malinski:** Aqui é no MDO lá mesmo. Aí eu só não sei se do MDO ele vai lá para documents ou se fica só interno ali, né? Vou perguntar pro Malv também.  
**Natan Rodrigues De Oliveira:** Вот.  
**Guilherme Malinski:** Boa. Era outra coisa, tá? Não era nenhum desses dois, mas eu não lembro o que que é. A gente falou ontem lá numa reunião para alinhar um pouco como que a gente tava aqui em contrix, né? se a gente tava pronto pro teste integrado e tudo mais, mas eu não, o caso que eu não lembro o que que era não. p\*\*\*, tô quase lembrando, mano. O Ronaldo que comentou,  
**Erika Miwa Takahama:** Dá para perguntar na pro Geminai,  
**Guilherme Malinski:** mano.  
**Erika Miwa Takahama:** eu acho. Eles fizeram anotação, será naquela reunião de  
**Guilherme Malinski:** Até mesmo. Deixa eu dar uma olhada aqui.  
**Erika Miwa Takahama:** ontem?  
**Natan Rodrigues De Oliveira:** Ah,  
**Guilherme Malinski:** Daí qualquer coisa eu dou uma olhada aqui,  
**Natan Rodrigues De Oliveira:** legal.  
**Guilherme Malinski:** eu mando a lá. Deixa eu ver. Acho que fez, ó.  
**Erika Miwa Takahama:** É open. Eu recebi aqui o e-mail.  
   
 

### A transcrição foi encerrada após 00:09:58

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr