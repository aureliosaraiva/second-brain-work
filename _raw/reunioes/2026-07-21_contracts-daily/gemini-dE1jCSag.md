# **ð Observações**  

 jul. 21, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MjFUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1GZYgrbjVnf0Rg5azzrkzGPxBJYypaKvCBfDdE1jCSag/edit?usp=drive_web&tab=t.15bqjt9paiun) 

  
  

### **Resumo**

Reunião de alinhamento técnico abrangendo atualizações de código e integrações de serviços em sistemas internos.  
  
**Atualizações técnicas e Kafka**  
Revisões de código foram concluídas para melhorias específicas. Evolução na versão 2 do evento Kafka permite agora novos status e está pronta para submissão.  
  
**Integrações e orquestração**  
Migração da configuração da ferramenta de assinaturas para versão 3 ocorreu com sucesso. Desenvolvimento de 4 endpoints para o orquestrador está pronto para revisão.  
  
**Segurança e validação**  
Atualização na biblioteca de segurança pode impactar testes e ambientes antigos. Verificação confirmou ausência de atividades pendentes na plataforma de mensagens.

  
  

### **Próximas etapas**

  - \[Natan Rodrigues De Oliveira\] Enviar PR Kafka: Realizar o envio da solicitacao de mudanca do Kafka V2 para a equipe.
  - \[Renato Filippelli\] Comunicar sobre JWT: Compartilhar a mensagem do Zanon com o restante da equipe para esclarecer as atualizacoes da biblioteca de JSON Web Token.

  
  

### **Detalhes**

  - **Alinhamento e início da reunião**: Os participantes discutiram a necessidade de aguardar o encerramento de outra reunião simultânea para iniciar o encontro, decidindo prosseguir com a pauta enquanto esperavam a entrada de outros colegas ([00:00:43](https://docs.google.com/document/d/1GZYgrbjVnf0Rg5azzrkzGPxBJYypaKvCBfDdE1jCSag/edit?ouid=108913238464406425154#heading=h.f95sjk34k9e9)).
  - **Code review - Pequenas evoluções**: Renata Dias Batista iniciou a atualização sobre pequenas evoluções mencionando um processo de revisão de código envolvendo Maicon Barbosa Fiuza. Maicon Barbosa Fiuza confirmou ter enviado o código solicitado após realizar os ajustes necessários ([00:05:47](https://docs.google.com/document/d/1GZYgrbjVnf0Rg5azzrkzGPxBJYypaKvCBfDdE1jCSag/edit?ouid=108913238464406425154#heading=h.k49njbi4guc)).
  - **Evolução do Kafka**: Natan Rodrigues De Oliveira reportou o progresso em um card referente à evolução do Kafka. Eles explicaram que estão criando uma versão V2 do evento para permitir a publicação de status que não estavam previstos na versão original, e que o código já está pronto para a abertura de um \*pull request\* ([00:05:47](https://docs.google.com/document/d/1GZYgrbjVnf0Rg5azzrkzGPxBJYypaKvCBfDdE1jCSag/edit?ouid=108913238464406425154#heading=h.k49njbi4guc)).
  - **Status das flags de contratos e assinaturas**: O grupo discutiu o status de duas \*flags\* relacionadas a contratos e assinaturas automáticas, ambas em espera ([00:05:47](https://docs.google.com/document/d/1GZYgrbjVnf0Rg5azzrkzGPxBJYypaKvCBfDdE1jCSag/edit?ouid=108913238464406425154#heading=h.k49njbi4guc)). Maicon Barbosa Fiuza esclareceu que a \*flag\* superior refere-se a uma funcionalidade do backoffice despriorizada há mais de um mês, enquanto a inferior aguarda a assinatura de Júlia para ser liberada ([00:06:49](https://docs.google.com/document/d/1GZYgrbjVnf0Rg5azzrkzGPxBJYypaKvCBfDdE1jCSag/edit?ouid=108913238464406425154#heading=h.xeaitm9df6gl)).
  - **Atualização da integração ClickSign**: Renato Filippelli informou que realizaram a migração da configuração da ClickSign para a versão V3. Eles detalharam que, embora o processo ainda tenha origem na API 1.9 da ClickSign, o \*webhook\* já está funcionando de forma transparente para ambos os fluxos ([00:06:49](https://docs.google.com/document/d/1GZYgrbjVnf0Rg5azzrkzGPxBJYypaKvCBfDdE1jCSag/edit?ouid=108913238464406425154#heading=h.xeaitm9df6gl)).
  - **Desenvolvimento do orquestrador**: Renata Dias Batista atualizou sobre o trabalho no orquestrador da API, informando que está prestes a abrir um \*pull request\* contendo os quatro \*endpoints\* necessários. O grupo planeja realizar uma nova revisão de refinamento à tarde para alinhar a melhor estratégia de implementação ([00:07:58](https://docs.google.com/document/d/1GZYgrbjVnf0Rg5azzrkzGPxBJYypaKvCBfDdE1jCSag/edit?ouid=108913238464406425154#heading=h.q6sjj4kzki6f)).
  - **Atualização da biblioteca Acredita JWT**: Renato Filippelli sinalizou uma atualização de segurança na biblioteca Acredita JWT que impacta testes em ambiente de \*staging\* e em esteiras antigas. Eles alertaram que, caso ocorram comportamentos estranhos ou bloqueios de rotas, a causa pode estar relacionada a essa atualização, e prometeram compartilhar mais informações fornecidas por Zanon ([00:07:58](https://docs.google.com/document/d/1GZYgrbjVnf0Rg5azzrkzGPxBJYypaKvCBfDdE1jCSag/edit?ouid=108913238464406425154#heading=h.q6sjj4kzki6f)).
  - **Validação do sistema Hermes Iris**: Henrique Luiz Sousa solicitou uma validação com a equipe sobre a existência de alguma campanha ou processo passando pela plataforma Hermes Iris. Após a consulta, Maicon Barbosa Fiuza indicou que não há atividades pendentes nesse contexto ([00:07:58](https://docs.google.com/document/d/1GZYgrbjVnf0Rg5azzrkzGPxBJYypaKvCBfDdE1jCSag/edit?ouid=108913238464406425154#heading=h.q6sjj4kzki6f)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=7eSJY9hiY2sUTSquVdJxDxISOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 21, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:43**

  

**Renata Dias Batista:** Olá, bom dia.

**Natan Rodrigues De Oliveira:** Bom dia.

**Renata Dias Batista:** Tudo joia. Ja.

**Guilherme Malinski:** Yeah. Galera, beleza? Eu tô em outra aqui. Vocês precisam de mim para alguma coisa aqui nessa dele, tirar alguma dúvida, algum voz dele aí ou tá de boa?

**Natan Rodrigues De Oliveira:** Acho que não, Gui, tá de boa.

**Guilherme Malinski:** Tá. Qualquer coisa vocês mandam no slack,

**Renata Dias Batista:** É,

**Guilherme Malinski:** então. Tá beleza.

**Natan Rodrigues De Oliveira:** Fechou.

**Guilherme Malinski:** Valeu. Falou. M.

**Renata Dias Batista:** beleza.

**Natan Rodrigues De Oliveira:** Acho que não vai rolar aqui também, né?

**Renata Dias Batista:** É, acho que não, porque o povo tá saindo da outra,

**Natan Rodrigues De Oliveira:** Eh,

**Renata Dias Batista:** né?

**Natan Rodrigues De Oliveira:** eu tô lá também vendo, mas acho que ainda ainda vai se estender um pouquinho. Beleza, a gente pode fazer pelo A5 ali.

**Renata Dias Batista:** É, beleza. Deixa colocar então.

**Natan Rodrigues De Oliveira:** Valeu. Falou. Ah, pera aí, o Henrique entrou agora.

  
  

### **00:03:40**

  

**Henrique Luiz Sousa:** E aí,

**Natan Rodrigues De Oliveira:** E aí,

**Henrique Luiz Sousa:** gente?

**Natan Rodrigues De Oliveira:** Henrique?

**Henrique Luiz Sousa:** Vocês já tavam encerrando aí?

**Natan Rodrigues De Oliveira:** É, a gente tava vendo se ia rolar porque eh ainda tá rolando, né, aquela outra meet e aí o pessoal não entrou,

**Henrique Luiz Sousa:** Aham.

**Natan Rodrigues De Oliveira:** mas a gente pode fazer aqui rapidinho.

**Henrique Luiz Sousa:** Ah, beleza.

**Natan Rodrigues De Oliveira:** Eu só dar um toque no Mike para ver se ele entra. Achei ele tava lá também.

**Henrique Luiz Sousa:** Uhum. lá eles abriram para perguntas lá, né?

**Natan Rodrigues De Oliveira:** É, pode colar na daily rapidão.

**Henrique Luiz Sousa:** Оче

**Natan Rodrigues De Oliveira:** M. Michael ali.

**Renato Filippelli:** Hello,

**Natan Rodrigues De Oliveira:** E aí, Renato?

**Henrique Luiz Sousa:** Beleza, Renato.

**Renato Filippelli:** Bope. Querem BOP?

**Henrique Luiz Sousa:** Poping,

**Natan Rodrigues De Oliveira:** Pô, quero não,

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** viu?

**Henrique Luiz Sousa:** Pelo amor de Deus,

**Renata Dias Batista:** เอ

**Renato Filippelli:** Não,

**Natan Rodrigues De Oliveira:** Tô de boa. Tô de

  
  

### **00:04:49**

  

**Henrique Luiz Sousa:** cara.

**Renato Filippelli:** então tá bom.

**Natan Rodrigues De Oliveira:** boa.

**Henrique Luiz Sousa:** que tá tendo

**Natan Rodrigues De Oliveira:** Legal.

**Henrique Luiz Sousa:** algum

**Renato Filippelli:** na arquitetura, alguma coisa da historia antiga direcionando pra nova não tá rolando.

**Natan Rodrigues De Oliveira:** É

**Henrique Luiz Sousa:** zem.

**Maicon Barbosa Fiuza:** E aí, gente? Foi mal,

**Natan Rodrigues De Oliveira:** triste.

**Maicon Barbosa Fiuza:** tava na outra lá. esqueci que já tinha dado 11:30, né?

**Renato Filippelli:** que outra tá traindo a gente.

**Henrique Luiz Sousa:** louco.

**Maicon Barbosa Fiuza:** Descobrindo ao vivo.

**Renata Dias Batista:** Deixa eu compartilhar aqui.

**Natan Rodrigues De Oliveira:** Ah, perdão. Vai lá, vai lá.

**Renata Dias Batista:** Ah,

**Natan Rodrigues De Oliveira:** Pera aí.

**Renata Dias Batista:** você já tinha compartilhado?

**Natan Rodrigues De Oliveira:** Não, por favor, por favor.

**Maicon Barbosa Fiuza:** tá brigando a compartilhar é um novo

**Renata Dias Batista:** Não é isso,

**Natan Rodrigues De Oliveira:** Não é raro, né? É raro isso daí.

**Renata Dias Batista:** isso aqui é culpa,

**Maicon Barbosa Fiuza:** tempo.

**Renata Dias Batista:** gente, porque vontade né não.

  
  

### **00:05:47**

  

**Renata Dias Batista:** Eh, bom dia, Érica.

**Natan Rodrigues De Oliveira:** Ol aí.

**Renata Dias Batista:** Então, vamos começar aqui com as pequenas evoluções. Tem um code review com Michael.

**Maicon Barbosa Fiuza:** Boa, boa. Mandei esse cara agora, agora, agora mesmo. Dei o enter aqui, ajustei ali algumas coisinhas. que tava reclamando no pé aí.

**Renata Dias Batista:** Eh, beleza. Tem uma aqui também com o Natã devolução do

**Natan Rodrigues De Oliveira:** Tá,

**Renata Dias Batista:** Cafca.

**Natan Rodrigues De Oliveira:** esse aí é um é um cardzinho que eu puxei hoje pela manhã, só pra gente fazer uma alteração no evento e poder eh publicar outros outros status que não estavam previstos na V1, tá? Então tô criando uma V2 pra gente não ter mais problema com isso, mas já já tá codificado, já já eu mando o PR para vocês.

**Renata Dias Batista:** Beleza. Hum. Que em outros segmentos não tem.

**Natan Rodrigues De Oliveira:** Yes.

**Renata Dias Batista:** Eh, a questão de contratos também tá com flag aqui. Eh, assinatura automática também tá com flag, né? As duas vão continuar esperando.

**Maicon Barbosa Fiuza:** Isso,

  
  

### **00:06:49**

  

**Henrique Luiz Sousa:** Essas flags aí são do

**Maicon Barbosa Fiuza:** isso.

**Henrique Luiz Sousa:** quê?

**Maicon Barbosa Fiuza:** Essa daí, a de cima,

**Renata Dias Batista:** Eh

**Maicon Barbosa Fiuza:** né? Foi porque foi desporizado essa parte do backoffice. Então, tá fegado, acho que faz mais de um mês esse cara aí.

**Henrique Luiz Sousa:** Eh,

**Maicon Barbosa Fiuza:** E a de baixo é esperando a assinatura lá da Júlia,

**Henrique Luiz Sousa:** boa.

**Maicon Barbosa Fiuza:** que só falta isso para liberar.

**Renata Dias Batista:** do Click tem um aqui e para e uma valigação com o Renaldo. Quer virar

**Renato Filippelli:** Bom, essa aí eu virei às 9 da manhã,

**Renata Dias Batista:** Webook?

**Renato Filippelli:** tô acompanhando os logs aqui. Então, na prática aqui que a gente fez, né, na no console da Click Sign, a gente tá apontando para V3. Ainda estamos originando na V1, né, na PI 1.9 da CXIN, mas o web ele já tá transparente para ambos os processos.

**Natan Rodrigues De Oliveira:** Legal.

**Renata Dias Batista:** Beleza. Ã, o meu aqui do orquestrador da Lap e tem uma indu que eu já vou abrir o o PR agora, que é a do do kit.

  
  

### **00:07:58**

  

**Renata Dias Batista:** Então, coloquei lá os os quatro eh end points que a gente vai precisar usar. E hoje à tarde a gente vai dar uma mais uma repassada ali no refinamento, porque tem algumas opções pra gente poder seguir, só pra gente alinhar ali qual que vai ser a melhor para para pro. E é isso, de bot. algum recado, alguma coisa específica?

**Natan Rodrigues De Oliveira:** Não é

**Renato Filippelli:** Tá tendo.

**Natan Rodrigues De Oliveira:** is não pode

**Renato Filippelli:** Eu tenho. Desculpa falei em cima de alguém.

**Natan Rodrigues De Oliveira:** ir.

**Renato Filippelli:** Tá tendo um assunto que é o Acredita JWT. Eh, não sei se vocês acompanharam, mas por questões de segurança, tá sendo atualizado essa library e, possivelmente já tá Inst. E a ideia é a gente implementar isso em produção, acho que no mês que vem, não sei a data exata, eu tô sem contexto muito a fundo disso, mas tá impactando alguns testes em stagem, não do nosso lado, mas na na esteira atual, na esteira antiga, tem alguns erros de aplicação por conta disso. Só sinalizando que se tiver alguma coisa eh um comportamento estranho, algum bloqueio de rota, pode ser isso, tá? Mas eu vou pegar a mensagem do Zanon, eu marco vocês também para para ficar mais claro.

**Natan Rodrigues De Oliveira:** Вот.

**Henrique Luiz Sousa:** Oha. Eu

**Renato Filippelli:** É isso da minha parte.

**Renata Dias Batista:** Então terminar Č.

**Henrique Luiz Sousa:** tenho uma só uma dúvida rápida. Eh, eu fui marcado em uma tradção Hermes Iris. Eh, e aí dentro do nosso contexto, só queria validar com vocês se a gente tem algo de campanha, alguma coisa assim passando pelo Hermes que a gente precisa olhar.

**Maicon Barbosa Fiuza:** Acho que não.

**Henrique Luiz Sousa:** Boa. Beleza, então. Problema menos. Boa. Fechou então, galera.

**Natan Rodrigues De Oliveira:** Fechou,

**Renata Dias Batista:** fechado.

**Henrique Luiz Sousa:** Valeu.

**Renata Dias Batista:** Então vocês estão bem,

**Henrique Luiz Sousa:** Bom almoço para todos.

**Renato Filippelli:** V

**Natan Rodrigues De Oliveira:** gente. M.

**Renata Dias Batista:** tá mesmo?

**Maicon Barbosa Fiuza:** Valeu,

**Henrique Luiz Sousa:** Ча.

**Renata Dias Batista:** Yeah.

**Erika Miwa Takahama:** Valeu,

**Maicon Barbosa Fiuza:** gente. Что?

**Erika Miwa Takahama:** pessoal.

  
  

### **A transcrição foi encerrada após 00:10:35**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr