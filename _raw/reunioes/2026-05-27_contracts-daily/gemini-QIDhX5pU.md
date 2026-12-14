# ð Observações  

 mai. 27, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA1MjdUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?usp=drive_web&tab=t.2h7cspf72k8t) 

  
  

### Resumo

Reunião de atualização sobre LAP, fluxos de aditivos, integração ClickSign e diretrizes de desenvolvimento assistido por IA.  
  
**Prioridades e Estrutura LAP**  
A equipe revisou as prioridades do LAP e definiu que fluxos de documentos externos permanecerão manuais no MVP. Aditivos utilizarão o LAP ID para vinculação de contratos.  
  
**Integração ClickSign e APIs**  
Decidiu-se pela integração do widget atual aos novos endpoints da API 3.0 para evitar bloqueios. Essa abordagem permite o avanço da estruturação enquanto o novo componente é desenvolvido.  
  
**Desenvolvimento Assistido por IA**  
Implementou-se a nova diretriz de desenvolvimento assistido por IA para otimizar a arquitetura e reduzir tarefas repetitivas. A equipe nomeou multiplicadores para disseminar os padrões de uso.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Ronaldo Dias\] Discutir Vínculos LAP: Investigar e discutir a necessidade de representar vínculos contratuais adicionais na LAP com o Aurélio, buscando uma solução escalável para casos como aditivos.
  - \[Guilherme Malinski\] Alinhar Componente Assets: Notificar Lucas sobre a construção do componente de assets para incluir o salvamento e a referência do boleto externo na estrutura da LAP.
  - \[Natan Rodrigues De Oliveira\] Implementar Cancelamento: Implementar o retorno do cancelamento na LAP quando o contrato expira para evitar falhas no fluxo de fallback.
  - \[Renata Dias Batista\] Ajustar ClickSign: Finalizar os ajustes de configuração no ClickSign para expor os valores corretamente em staging e subir para produção.
  - \[Natan Rodrigues De Oliveira\] Testar Assinaturas: Realizar testes no ambiente de staging com o código atualizado, focando na renotificação de assinatura e upload de documentos.
  - \[Guilherme Malinski\] Alinhar Estratégia API: Comunicar aos times de estruturação e reestruturação, incluindo Edu e Felipe, sobre a estratégia de utilizar a API 3.0 e a estrutura de contratos atual.
  - \[Ronaldo Dias\] Disponibilizar Gravação: Verificar a disponibilidade da gravação do evento Hands e cobrar a equipe para que esteja disponível até sexta feira.
  - \[The group\] Reassistir Hands: Reassistir à gravação do evento Hands sobre desenvolvimento assistido por IA para alinhar o time ao novo modelo de trabalho.

  
  

### Detalhes

  - **Atualização da equipe e prioridades do LAP**: Ronaldo Dias informou que o colaborador Renan está afastado após uma cirurgia no joelho, o que reduziu a capacidade da equipe em tarefas de orquestração e implantação ([00:00:00](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.j2qpc3u16sc7)). Ronaldo Dias também revisou a lista de prioridades para a evolução da plataforma LAP, confirmando que a discussão sobre o tópico de débitos de IK está avançando e será conduzida por Aurélio ([00:03:46](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.ov901a5ozt0f)).
  - **Estrutura de participantes e documentos**: Sobre a inclusão de garantidores na estrutura da LAP, Ronaldo Dias pontuou que a estrutura básica já existe e está marcada com a RLE correta, bastando a popular corretamente. Quanto ao ID do documento para boleto de IQ externo, Natan Rodrigues De Oliveira esclareceu que, para o MVP, o fluxo permanecerá manual, com o pessoal de formalização do BSP entrando em contato, portanto, o campo não precisa ser preenchido agora, embora o dado esteja no payload da proposta de discussão ([00:05:04](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.upy9ueg1w2yk)).
  - **Vínculo de contratos em aditivos**: Natan Rodrigues De Oliveira identificou a necessidade de um campo para indicar contratos relacionados a uma determinada LAP, especificamente para casos como aditivos, onde o cliente não possui débitos para quitar, mas o histórico precisa ser vinculado ([00:06:21](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.a8sajnpdny6w)). Foi discutido se seria um ID de contrato ou um identificador de operação (LAP ID), com Natan Rodrigues De Oliveira sugerindo o uso do LAP ID para facilitar a localização da operação original ([00:07:27](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.9z9c1tmfmcvp)). Ronaldo Dias ficou responsável por levar essa discussão sobre relacionamentos de contratos para a curadoria de Aurélio ([00:08:25](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.6oe1qws8znmb)).
  - **Fluxo de aditivos e esteira antiga**: Guilherme Malinski esclareceu que aditivos podem conter débitos, como multas ou licenciamentos vencidos, ainda que não haja quitação de contrato anterior. Sobre a migração da esteira antiga para o padrão de CCB mãe e filha, Guilherme Malinski reforçou que, até o fim do segundo trimestre, a equipe deve seguir o fluxo manual atual, sem impacto imediato, mas planeja alinhar como os dados de contratos serão enviados para o banco ([00:09:26](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.832i7cfwyvh2)).
  - **Armazenamento de boletos**: Henrique Luiz Sousa sugeriu que o componente que recebe o boleto deve salvá-lo em documentos e adicionar apenas a referência no LAP. Guilherme Malinski se comprometeu a alinhar essa construção com Lucas, responsável pelos ativos de usuário, prevendo a implementação para o próximo trimestre ([00:11:25](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.7xrxijcwpyeb)).
  - **Treinamento de desenvolvimento assistido por IA**: Ronaldo Dias reforçou a importância de assistir à gravação do "hands" sobre o novo modelo de desenvolvimento assistido por inteligência artificial, que entra em vigor no dia 1º. Natan Rodrigues De Oliveira e Renato se comprometeram a assistir ao conteúdo, que foi apresentado como uma mudança significativa de diretriz ([00:12:18](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.k4cm9cx7gyzc)).
  - **Correção de bug em contratos expirados**: Natan Rodrigues De Oliveira reportou a criação de um bug relacionado à ausência de retorno de cancelamento na LAP quando um contrato expira, impactando o fluxo da esteira de auto equity. Natan Rodrigues De Oliveira assumiu a responsabilidade pela implementação da correção no iframe, com a validação de Henrique Luiz Sousa ([00:13:14](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.yidaezgssrqf)).
  - **Configuração da ClickSign**: Renata Dias Batista identificou que os valores não estavam chegando na integração com a ClickSign e está revisando as configurações no "Cong" para finalizar a correção ([00:14:20](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.9tu9ppwua4xo)). Renata Dias Batista também iniciou um "spike" utilizando IA para planejar a evolução das telas do projeto ([00:15:13](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.8rbrq0fovsj1)).
  - **Testes e débitos técnicos**: Natan Rodrigues De Oliveira está com pendências de testes para a renotificação de assinaturas e upload de documentos assinados, aguardando a subida do código de Renata Dias Batista para testar na versão V3 ([00:15:13](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.8rbrq0fovsj1)). Além disso, Natan Rodrigues De Oliveira planeja abordar um débito técnico deixado pela equipe de cartões e decidiu priorizar a conclusão dos épicos atuais antes de lidar com o "spike" de Maon ([00:16:29](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.j38cke22wyv7)).
  - **Integração do fluxo Top e versões da API**: Henrique Luiz Sousa questionou se a migração do fluxo Top para a versão 1.9 da ClickSign, realizada por Felipe, causaria impactos nos perfis sendo expandidos pela equipe. Natan Rodrigues De Oliveira explicou que, como a estrutura lida tanto com endpoint quanto com LAP, não haverá impacto negativo, embora o manuseio dos IDs de templates dentro do "contracts" exija atenção ([00:17:33](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.bi3ntkxdkr7y)).
  - **Migração para API 3.0 e experiência de assinatura**: Guilherme Malinski e Natan Rodrigues De Oliveira discutiram a transição para a API 3.0 da ClickSign, que será aplicada a todos, independentemente da versão do componente utilizada. A principal mudança é que, embora o backend utilize a nova API, a experiência de assinatura na tela pode não estar pronta, exigindo que a equipe de produto decida entre usar o widget atual ou construir uma solução temporária, já que a nova estrutura impõe limitações sobre o uso de canais (e-mail ou SMS) ([00:19:50](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.k9ylxqjdn01o)).
  - **Estratégia de entrega para a equipe de estruturação**: Guilherme Malinski propôs alinhar com Amanda e Felipe prazos aceitáveis para a entrega das novas telas de assinatura, sugerindo que a equipe de estruturação utilize a estrutura de backend da versão 3.0 enquanto aguarda o desenvolvimento do componente de tela, evitando bloqueios ([00:23:02](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.pgsndzauuhiw)). Natan Rodrigues De Oliveira concordou que, em cenários de teste, é possível utilizar a estrutura nova mesmo sem a tela de assinatura finalizada ([00:25:35](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.ltinom7ip6gh)).
  - **Viabilidade de implementação da nova estrutura**: O grupo debateu se seria possível usar o widget atual ou uma solução temporária para a assinatura enquanto o novo componente não fica pronto ([00:26:24](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.8ntpr8ttb3aw)). Henrique Luiz Sousa e Natan Rodrigues De Oliveira concluíram que é possível integrar o widget existente para chamar os novos endpoints, permitindo que a equipe de estruturação avance sem precisar construir telas do zero, sendo que Guilherme Malinski se comprometeu a formalizar esse alinhamento com os responsáveis ([00:27:26](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.c1fsknazz1ct)).
  - **Assinatura automática de cartões**: Guilherme Malinski informou que está finalizando o refinamento da assinatura automática de cartões com Gabi e planeja trazer o card para o quadro de atividades nesta semana, dependendo da disponibilidade da equipe ([00:30:58](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.thu0q1gksc08)).
  - **Diretrizes de desenvolvimento assistido por IA**: Ronaldo Dias esclareceu que a adoção do desenvolvimento assistido por IA visa reduzir a escrita manual de código e aumentar o uso de soluções geradas por IA, focando mais em arquitetura e inovação do que em tarefas repetitivas ([00:32:01](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.k884c2iw7iy4)). Natan Rodrigues De Oliveira foi indicado como representante do time para atuar como multiplicador desse conhecimento, participando de grupos de debate sobre os padrões da Creditas a partir da sexta-feira ([00:34:56](https://docs.google.com/document/d/1mX3LjhmrLPEJMfk5xEtrix-7vNnEFu9ff6YQIDhX5pU/edit?ouid=108913238464406425154#heading=h.jf867u927ywr)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=RZPcAmUqDK3uXSQX1vgwDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 27 de mai. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Renata Dias Batista:** Olá, como vai a minha internet?  
**Natan Rodrigues De Oliveira:** H  
**Renata Dias Batista:** Eu fico aí a internet fala assim: "Não, quando você não decidir onde você vai, eu não vou trabalhar fica caindo toda hora assim, o tempo entend, ó, não trabalho mais agora".  
**Natan Rodrigues De Oliveira:** Aí é triste demais.  
**Guilherme Malinski:** E aí, galera, bom dia.  
**Renata Dias Batista:** Bom dia,  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Ronaldo Dias:** Bom  
**Renata Dias Batista:** Ne.  
**Guilherme Malinski:** Bom ou não?  
**Ronaldo Dias:** dia,  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Ronaldo Dias:** galerinha.  
**Natan Rodrigues De Oliveira:** Flix.  
**Ronaldo Dias:** Deixa eu aproveitar. Eu colei na dele para tirar uma dúvida. Na verdade,  
**Guilherme Malinski:** Fala aí,  
**Ronaldo Dias:** eh, a falta do Renan tô fazendo poucas vezes ali. O Renan tá operado, gente. Ele operou o joelho. Então, tô fazendo poucas vezes ali para ajudar o pessoal de orquestração e implantação. Ó, jogar futebol é perigoso, gente. Quem fica no sofá não corre esse risco aí, não. Jogar no jogar o FIFA é mais seguro. Fica a dica aí. No curto prazo, pelo menos. Longo prazo, eu não garanto ninguém.  
   
 

### 00:03:46

   
**Guilherme Malinski:** Ele perou o joelho.  
**Ronaldo Dias:** Perou o joelho,  
**Guilherme Malinski:** Eh,  
**Ronaldo Dias:** rompeu um put um lingamento X ali do joelho que eu não vou saber te falar o nome aqui agora. Ele tava andando tudo, mas eh se fizesse um movimento mais intenso, alguma coisa, ele sentia dor. Aí ele foi pra faca. Mas deu deu certo. Já tá se recuperando já. Mas tem o pós-operatório ali que é meio chatinho, né? Tem que ficar de muleto o tempo, pegar leve. Então, mas turma, dúvidas aqui eh sobre o que a gente precisa evoluir lá na LAP. Deixa eu até pegar a listinha aqui que me passaram, só para ter certeza que estamos priorizando certo lá o que precisa ser feito, tá? Eh,  
**Guilherme Malinski:** Так.  
**Ronaldo Dias:** pera aí que eu um minutinho só, gente. Achei. Ó, tem um ponto que é a questão do IK débitos, tá? Esse aqui o Aurélio falou que ele já vai puxar. Acho que a discussion evoluiu bem, então acho que esse era uma dependência importante ali. Acho que já vai ser feito, tá? Eh, tem um outro ponto que é participantes, incluindo garantidor.  
   
 

### 00:05:04

   
**Ronaldo Dias:** Eh, na esteira atual a gente ainda não tem garantidor, mas para esteira antiga é basicamente isso tá populado na na Lap. Então, a estrutura meio que já existe, né? Acho que é só tá marcado com a com a RLE certa ali. Acho que não tem nada de tirando da BU ali para ser implementado, né? Eh, operation type para discriminar diferentes perfis. Entendi que já tá feito esse campo. Eh, então, novamente, acho que é só popular certo ele, né? Acho que talvez a gente só precisa combinar como que ele tem que tá preenchido para diferenciar, mas entendo que tá lá. E aí, um que não ficou claro para mim e acho que talvez o principal ponto de dúvida aqui é o documento ID para boleto de Q externo. Aqui a gente espera isso representado na LAP, é, de alguma forma mais explícita, ou é um metadado dentro de documents. Como que seria isso aqui? Como que vocês imaginaram?  
**Guilherme Malinski:** quer falar aí primeiro eu falo.  
**Natan Rodrigues De Oliveira:** É, eu posso não. Então, eh, eu acho que ficou por de fora, né? A gente não vai mais esperar esse cara preenchido, porque pro MVP a gente vai continuar com fluxo manual, né?  
   
 

### 00:06:21

   
**Natan Rodrigues De Oliveira:** Então, a gente só vai enviar que existem débitos extras e o pessoal lá de formalização BSP vai entrar em contato com  
**Ronaldo Dias:** Так.  
**Natan Rodrigues De Oliveira:** AutoET. Então a gente não precisa para agora, mas esse document ele tá dentro do payload da proposta da discussion que o que o Aurélio comentou.  
**Ronaldo Dias:** Hum.  
**Natan Rodrigues De Oliveira:** Então em teoria quando a gente tiver preparado para trafegar os boletos externos,  
**Ronaldo Dias:** Boa  
**Natan Rodrigues De Oliveira:** a gente já vai ter o doc aí de lá preenchido, né?  
**Ronaldo Dias:** boa.  
**Natan Rodrigues De Oliveira:** Só para adicionar, ô Ronaldo, eu acho que também vai precisar, e eu tava pensando isso hoje com o Felipe lá de estruturação e reestruturação, talvez a gente vai precisar de um campo indicando os contratos relacionados à aquela a uma determinada lap, não para todos os casos, mas, por exemplo, aditivo, né? Eh, pro caso de top, por exemplo, a gente recebe os IQs internos. Então a gente sabe quais são os contratos relacionados devido aos IQs, né, que terão que ser pagos,  
**Ronaldo Dias:** Ага.  
**Natan Rodrigues De Oliveira:** terão que ser quitados, mas pro caso de aditivo, a gente não saberia porque não tem como quitar, né? Eh, então eu acho que só falta essa informação de quando a gente receber um aditivo também receber quais são os contratos relacionados à aquele aditivo.  
   
 

### 00:07:27

   
**Natan Rodrigues De Oliveira:** Geralmente você mãe, né, pensando nessa nova estrutura.  
**Ronaldo Dias:** Tá. E aí seria o um contract ID ou seria um uma C? Eu não sei se isso diferenciado aqui, tá? que eu já vi IDs e vi o IDs da vida e já vi CCBs sendo transitadas. Qual que era o o ideal aqui que eu entendo que é o que é o é o ID o identificador do contrato  
**Natan Rodrigues De Oliveira:** Eh, a gente não isso a  
**Ronaldo Dias:** original ali, né, inicial,  
**Natan Rodrigues De Oliveira:** gente não vai a gente não vai mais expor o número da CCB, vai ser uma coisa um pouco mais interna e de comunicação com o banquinho,  
**Ronaldo Dias:** tá?  
**Natan Rodrigues De Oliveira:** com a SCD. A gente vai começar a expor um plataforma ID de contratos, um CTC e o ID, mas também tem a LAAP, então o que chegar pra gente, a gente vai conseguir achar esse contrato, tá? Seja Lap,  
**Ronaldo Dias:** Tá,  
**Natan Rodrigues De Oliveira:** seja o  
**Ronaldo Dias:** então seria uma um vai acho que o mais fácil de todos é Lap,  
**Natan Rodrigues De Oliveira:** CTC.  
**Ronaldo Dias:** né? O Láp ID da operação original desse desse contrato que tá tendo aditivo. Seria mais ou menos isso,  
**Natan Rodrigues De Oliveira:** Boa. Exato.  
   
 

### 00:08:25

   
**Natan Rodrigues De Oliveira:** É,  
**Ronaldo Dias:** né?  
**Natan Rodrigues De Oliveira:** foi uma coisa que que eu só pensei hoje de manhã.  
**Ronaldo Dias:** Tá. Será que isso entra dentro de débitos ou eu não sei se necessariamente é um débito,  
**Natan Rodrigues De Oliveira:** Então é é é porque o Gui pode o Gui pode me  
**Ronaldo Dias:** né, nesse caso, né? Acho que talvez seria um vínculo, né?  
**Natan Rodrigues De Oliveira:** corrigir, mas eu acho que aditivo a gente não não teria débitos.  
**Ronaldo Dias:** É, eu vou puxar uma discussão então com o Aurélio que  
**Natan Rodrigues De Oliveira:** Что?  
**Ronaldo Dias:** tá fazendo bastante a curadoria ali de do que entra na LAP e aí leva esse ponto porque acho que é um ponto relevante não só para esse case, mas por exemplo top pode usar isso em vários outros momentos também quando a gente começar a falar na dentro da própria esteira, sabe? recuperar alguma informação do da operação anterior, alguma coisa do tipo, eu imagino que vai ser algo bem recorrente. Então, talvez faça sentido a gente ter uma lista de de outros vínculos que aquela lap pode ter, sabe? Uma relação, alguma coisa do tipo. Aí eu quero vou explorar isso com ele e ver o que ele sugere ali, a gente discute melhor.  
**Guilherme Malinski:** Boa.  
**Ronaldo Dias:** Belê?  
   
 

### 00:09:26

   
**Guilherme Malinski:** Só para responder o Natã ali, eh, top aditivo, ele pode ter débito também, tá? pode ter uma multa, um licenciamento, alguma coisa ali ainda para pagar, se tiver vencido, tá? A única coisa que a gente não faz no aditive é quitar o contrato anterior, né? Então a gente só abate o débito atual que ele tem vencido e faz o desembolso do que sobra para ele,  
**Ronaldo Dias:** Acho que o desafio é que pode não ter,  
**Guilherme Malinski:** tá?  
**Ronaldo Dias:** né, pô? Se não tiver ficar estranho a gente ter o só vínculo lá, né? Acho que é melhor,  
**Guilherme Malinski:** Isso é,  
**Ronaldo Dias:** acho que é melhor representar de outra forma.  
**Guilherme Malinski:** ele pode é, ele pode não ter também. É isso aí. Ele pode não ter também. Aí, ô Ronaldo, só uma dúvida, tá? Eh, até para ver se tá alinhado aqui, eh,  
**Ronaldo Dias:** О.  
**Guilherme Malinski:** dado que a gente tem até fim de Q2 para colocar a esteira antiga em CCB mãe, com CCB filha, em todos os perfis, pro IQ externo, nesse momento da esteira antiga, a galera segue manual, como é hoje.  
   
 

### 00:10:23

   
**Guilherme Malinski:** que é o que o Nata trouxe para esteira nova que a gente vai  
**Ronaldo Dias:** Так.  
**Guilherme Malinski:** coletar o boleto externo na jornada já do alto serviço, a gente poderia pensar em trafegar esse dado aqui de contrax lá pro banquinho, sei lá, pensar de alguma coisa assim, sabe? Eu não sei, hoje não existe nada automatizado. Hoje é aquelas planilhas lá que a gente veio conversando com a galera tal, por isso que na esteira antiga dá para seguir eh manual ainda como é hoje, não tem impacto, tá? Mas aí para pra nova, acho que depois eu vou chamando uns papos aí só pra gente ver como que a gente quer isso. Se a própria se o próprio orquestrador vai receber o boleto e enviar pro banquinho, a gente só recebe uma variável e passa para lá. Enfim, a gente tem que só ver como que vai  
**Ronaldo Dias:** É, eu acho que o componente que recebe o boleto,  
**Guilherme Malinski:** ser  
**Ronaldo Dias:** ele deveria salvar na nessa estrutura que tá ser desenvolvida ali de débitos, né, dentro da LAP.  
**Guilherme Malinski:** e passar direto pro  
**Ronaldo Dias:** Aí acho que já é aí na hora que a gente for chegar em controx,  
**Guilherme Malinski:** banquinho.  
**Ronaldo Dias:** a gente repassa a LAP, a informação tá lá, né?  
   
 

### 00:11:25

   
**Guilherme Malinski:** Tá bom.  
**Ronaldo Dias:** Aí fica com a gente aqui em Contrax levar esse dado que viria pela lap pro banquinho, né?  
**Henrique Luiz Sousa:** O componente que recebe o boleto,  
**Guilherme Malinski:** Tá.  
**Henrique Luiz Sousa:** ele já poderia já salvar o boleto em documents e ter e adicionar na LAFP só na LAAP,  
**Ronaldo Dias:** Só esse  
**Henrique Luiz Sousa:** só a referência do documento.  
**Guilherme Malinski:** Boa.  
**Ronaldo Dias:** vingê.  
**Guilherme Malinski:** Eu vou avisar o Lucas um pouco disso para ver como que ele tá construindo lá, que é de user assets esse componente. E aí eu vou alinhando com ele lá. Qualquer coisa eu incluo vocês para me ajudar a falar com ele também.  
**Ronaldo Dias:** É que esse em si ele não chegou a tocar ainda, tá? Porque é próximo quarto,  
**Guilherme Malinski:** Ele vai puxar em Q3.  
**Ronaldo Dias:** é, é próximo quarto,  
**Guilherme Malinski:** É,  
**Ronaldo Dias:** mas boa, turma. Então, eh, levanta essa.  
**Guilherme Malinski:** fechou  
**Ronaldo Dias:** Bom saber que o documento não precisamos, mas já levanto essa discussão com Aurélio. Vou mandando no canal aí depois a que tiver de de output. Belê?  
**Henrique Luiz Sousa:** Importantíssimo,  
**Guilherme Malinski:** mesa.  
**Ronaldo Dias:** Aí já tô por aqui.  
   
 

### 00:12:18

   
**Ronaldo Dias:** Todo mundo participou do hands aí, galera?  
**Guilherme Malinski:** Sim.  
**Ronaldo Dias:** Quem não participou é bom ver virar gravação depois.  
**Natan Rodrigues De Oliveira:** Hum.  
**Ronaldo Dias:** Importantíssimo.  
**Henrique Luiz Sousa:** importantíssimo rever a gravação.  
**Natan Rodrigues De Oliveira:** Boa. Eu vou rever. Eu não participei. A gente tava numa numa sala de guerra ali,  
**Ronaldo Dias:** Eh,  
**Natan Rodrigues De Oliveira:** eu e Renato.  
**Henrique Luiz Sousa:** Não.  
**Natan Rodrigues De Oliveira:** Vou compartilhar a tela aqui,  
**Ronaldo Dias:** bom, mas eh só reforçando ali, gente,  
**Natan Rodrigues De Oliveira:** gente.  
**Ronaldo Dias:** tá a importância. Eh, o pessoal apresentou o o direcional do nosso novo modelo de trabalho em desenvolvimento, né? Desenvolvimento assistido por IA. Então,  
**Natan Rodrigues De Oliveira:** M.  
**Ronaldo Dias:** eh, e já passa a valer a partir do dia primeiro. Então, assim que vocês puderem reassistir, eh, acho que é bem bacana aí para vocês não ficarem por fora, mas entendo a emergência aí também, tem coisa que não dá para fugir, tá? Tem, surgiu o BOP, é, para tudo e resolve, não tem o que fazer.  
**Natan Rodrigues De Oliveira:** Não, fechou. Importante sim.  
   
 

### 00:13:14

   
**Natan Rodrigues De Oliveira:** Importante sim. Nossa, eu eu tô eu tô me sentindo igual aquele dia que a gente não vai pra escola e justamente no dia que a gente não vai acontece um monte de coisa importante.  
**Ronaldo Dias:** Exato.  
**Natan Rodrigues De Oliveira:** Poxa, mas beleza, beleza. Fechou, a gente vai assistir sim. Beleza, gente. Aqui eu criei nem pequenas evoluções, eu criei um novo bug ali pra gente, porque quando o contrato expira,  
**Henrique Luiz Sousa:** Что?  
**Natan Rodrigues De Oliveira:** a gente não tá retornando na LAAP, o cancelamento, tá? Aí isso isso impactou auto equity ST. este atual, porque eles não conseguiram ir pro fluxo de fallback para gerar via banquinho, tá? Então isso aqui eu vou implementar. Eh, indo pro iframe, rei, quer comentar? É  
**Henrique Luiz Sousa:** Ô, ô, Natã, rapidinho, esse bug, ele tá relacionado com o que a gente tá fazendo agora ou ele seria algo que deveria entrar lá em em components?  
**Natan Rodrigues De Oliveira:** é relacionado com o que a gente tá fazendo agora,  
**Henrique Luiz Sousa:** Tá bom.  
**Natan Rodrigues De Oliveira:** seria essa essa nova esteira de contracts aqui.  
   
 

### 00:14:20

   
**Henrique Luiz Sousa:** Tá. Não, beleza.  
**Natan Rodrigues De Oliveira:** Por isso que eu queria aqui,  
**Henrique Luiz Sousa:** Ele tá.  
**Natan Rodrigues De Oliveira:** tá?  
**Henrique Luiz Sousa:** Tá bom.  
**Natan Rodrigues De Oliveira:** Boa re eh implementar frame e clique sign.  
**Renata Dias Batista:** Eh,  
**Henrique Luiz Sousa:** Valeu,  
**Renata Dias Batista:** esse aí a gente ficou de fazer os testes, né, ver em stagion e aí eu reparei que o não tava chegando pra gente os valores. Aí eu e Natã a gente deu uma olhada aqui. Eh, mandei aqui de novo, Natã não chegou. Então, as correções aqui do código, pelo jeito, deu certo, tá faltando a gente expor mesmo lá no Cong. Eh, e aí, então, eu vou dar uma olhadinha aqui certinho como é que faz isso para poder finalizar essa aí sem deixar redondinho pra gente poder subir já para pra prod.  
**Natan Rodrigues De Oliveira:** Boa.  
**Henrique Luiz Sousa:** Só falta isso agora para fechar a parte das APs.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** Ah, boa.  
**Renata Dias Batista:** E aí tem,  
**Natan Rodrigues De Oliveira:** A gente manda não.  
**Renata Dias Batista:** pode falar.  
**Henrique Luiz Sousa:** Лиза.  
**Natan Rodrigues De Oliveira:** Pode falar, por  
   
 

### 00:15:13

   
**Renata Dias Batista:** E aí tem só mais alguns detalhes que eu olhei com Nathan,  
**Natan Rodrigues De Oliveira:** favor.  
**Renata Dias Batista:** a questão de eh configuração lá da Click, que eu precisava saber como é que tava e tudo mais, mas eh da minha listinha aqui já foi. E aí o Natelo explicou ali como que tá. E aí só separar ali no código mesmo. Mas é é um ajuste bem pequeno  
**Natan Rodrigues De Oliveira:** Bom,  
**Renata Dias Batista:** mesmo.  
**Natan Rodrigues De Oliveira:** fechou.  
**Henrique Luiz Sousa:** Boas.  
**Natan Rodrigues De Oliveira:** Eh, telas aqui você começou esse spike, né? Tá  
**Renata Dias Batista:** Isso é, eu eu comecei a rodar ali um agente para poder dar uma olhadinha ali o que que vai precisar mesmo fazer,  
**Natan Rodrigues De Oliveira:** indoim.  
**Renata Dias Batista:** usar IA para poder me ajudar a a planejar melhor essa parte aí.  
**Natan Rodrigues De Oliveira:** Boa. Fechou. Aqui em outros segmentos, eh, ah, esse card foi até paraa produção já. Eh, eu tô com cardin pendente aqui para fazer os testes depois que o que o código da Renata subir, porque eu seria melhor eu testar já em cima da V3 ali, tá? Que é tanto a questão da da renotificação de assinatura, então quando o cliente fica aqui pra gente reclamando que ainda não recebeu, a gente vai expand point para renotificar, né, enviar o SMS ou o e-mail e também o upload dos documentos assinados,  
   
 

### 00:16:29

   
**Natan Rodrigues De Oliveira:** né? Então, quando a gente quando o cliente assina o documento, a gente já sobe eh lá na plataforma de documents e já começa a expor o doc ID viapoints get de assinatura que a gente tem, tá? Eh, eu criei esses CADS aqui também. A validação é muito por conta daquilo que eu comentei, né? Eu já subi os códigos em produção, só que eles ainda não foram testados, né? Eles estão prontos para serem testados. E aí eu criei esse card aqui justamente para lembrar que precisa testar. Quando o pessoal conseguir migrar, a gente vai acompanhando os testes com ele, com eles e evoluindo aqui caso tenha algum bug. Esse cara aqui é um débito técnico que o pessoal de cartões criou aqui pra gente, deixou de presente e impacta outros segmentos, tá? Então eu decidi criar dentro desse épico e vou codificar também, tá? É isso. Ah, isso aqui é spike do Maon, né? Pelo que o Gu comentou hoje, ontem é melhor a gente focar em terminar aqui os nossos épicos para depois lidar com a spike dele aqui, tá gente?  
   
 

### 00:17:33

   
**Natan Rodrigues De Oliveira:** De board. É isso. Algum  
**Henrique Luiz Sousa:** Eh, eu tenho,  
**Natan Rodrigues De Oliveira:** comentário?  
**Henrique Luiz Sousa:** eu tenho um ponto. O Felipe abriu lá no canal de Car Components uma trades estão migrando o fluxo de top, né, para para passar aqui por contracts. E aí, eh, a gente pode ter algum ele e ele tá analisando ali a seguir pela versão 1.9, né, da ClickSign. E aí eu fiquei na dúvida se a gente pode ter impacto com relação a aos perfis que a gente tá expandindo agora e a versão que ele vai utilizar depois paraa assinatura.  
**Natan Rodrigues De Oliveira:** tá? Eh, a gente não teria impacto, tá? Porque ô ô ô Henrique aqui pra gente a gente não lida muito, a gente não tem essa diferenciação entre nova esteira e esteira atual,  
**Henrique Luiz Sousa:** Угуm.  
**Natan Rodrigues De Oliveira:** esteira antiga, legada, porque a única coisa que impacta pra gente é se a gente recebe viend point ou lap. Só que como a gente construiu ali de uma forma que a gente consegue ver pelos dois, né? Se não chega via end point, a gente vai enriquecer pela pelas informações da Lap, então não impacta tanto.  
   
 

### 00:18:35

   
**Natan Rodrigues De Oliveira:** O único ponto é eh que a gente vai ter que lidar com os templates dentro do contracts ainda. Então a gente não vai receber todo aqueles templates, né, e os canais também de cada cliente.  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** A gente lidaria com os templates ids dentro do contracts. É só esse o maior impacto ali, tá?  
**Henrique Luiz Sousa:** Ah, beleza. Tá bom. Eu fiquei um pouquinho preocupado que você falou que ia esperar a a entrega da Renata agora para fazer os testes, né, com a com a V3.  
**Natan Rodrigues De Oliveira:** Ah, não.  
**Henrique Luiz Sousa:** me preocupou a com relação a 1.9, mas  
**Natan Rodrigues De Oliveira:** Esse é o único impacto mesmo,  
**Henrique Luiz Sousa:** beleza.  
**Natan Rodrigues De Oliveira:** a gente ficar com mais trabalho de regras de negócio dentro de casa com relação aos templates, tá? Por enquanto só isso.  
**Guilherme Malinski:** Eh, aí, eh,  
**Henrique Luiz Sousa:** Леза.  
**Guilherme Malinski:** até para tentar ver ali depois com o Felipe aí é mais eu. Eh, esse endpint 3.0, a gente consegue disponar o link paraa assinatura ou não? Tipo, a gente pega o link, eh, na verdade, eles pegam o link para assinar esse contrato e eles constróem uma telinha simples ali, se precisar, para eles não ficarem amarrados na nossa entrega de tela aqui, porque daí a ideia era que eles já migrassem para 3.0,  
   
 

### 00:19:50

   
**Guilherme Malinski:** né? O Felipe, ele tá comentando que talvez o prazo fique apertado ali para eles e de esperar a gente para usar essa versão, né?  
**Natan Rodrigues De Oliveira:** Não. Ô, ô, Gui, sim, tá, sim. Hoje a gente já faz isso na 1.9 lá para alto,  
**Guilherme Malinski:** Nice.  
**Natan Rodrigues De Oliveira:** né? E a gente também consegue replicar isso para V3. O ponto é que a V3 Click Signos nossos clientes. Então, por exemplo, mesmo que eles estejam usando o nosso componente ligado, os nossos end points atuais antigos, né, barra antigos, eles vão usar a V3 por debaixo dos planos, porque a gente vai ligar a flag lá, né, né, Renato? A gente já vai começar a trafegar as requests para click sign na V3. Então, todo mundo vai paraa V3, na verdade, tá? O único ponto é a questão da assinatura em tela, a experiência de assinatura em tela, que aí eles vão ter que construir eles mesmos em vez de usar o nosso widget.  
**Guilherme Malinski:** tá?  
**Natan Rodrigues De Oliveira:** Ficou  
**Guilherme Malinski:** Ficou. Eh, aí aí por mais que a gente esteja ligando essa flag para direcionar as requisições paraa PI3.0,  
   
 

### 00:20:45

   
**Natan Rodrigues De Oliveira:** claro?  
**Guilherme Malinski:** do zero. Isso daí já encaixa naquele papo de template ser o responsável, o produto, o produto ser responsável pelo template do contrato.  
**Natan Rodrigues De Oliveira:** Não foi. É. E é esse o ponto que o Henrique levantou, eh, o impacto do pessoal de estruturação e reestruturação não usarem a nossa nova experiência, é que é a gente que vai ter que lidar com os templates. E aí isso isso tem um impacto principal, que a gente que lida com os templates, mas também tem um impacto secundário, que é eh manter apenas um canal de comunicação. Ou eles escolhem 100% e-mail, ou eles escolhem 100% SMS.  
**Guilherme Malinski:** Mas por que que o template tem? Que que o template tem a ver com a tela?  
**Natan Rodrigues De Oliveira:** Eh, na verdade são é pelo por conta dos novos end points, tá? A gente a gente só consegue lidar com diferentes templates,  
**Guilherme Malinski:** PR  
**Natan Rodrigues De Oliveira:** diferentes canais de assinatura pelos novos end points. Só que para usar os novos end points, você precisa criar o contrato pelo novo end point. Só que se eles usarem o nosso componente atual de produção, eh, eles não vão ter acesso a esses novos end points.  
   
 

### 00:22:00

   
**Natan Rodrigues De Oliveira:** Eles vão criar o contrato do jeito como o consignado faz.  
**Guilherme Malinski:** Entendi.  
**Natan Rodrigues De Oliveira:** E aí só o só o widget que vai usar os novos end points de  
**Guilherme Malinski:** Eh,  
**Natan Rodrigues De Oliveira:** contracts,  
**Guilherme Malinski:** tá. Então, é, eh, só para entender, então,  
**Natan Rodrigues De Oliveira:** tá?  
**Guilherme Malinski:** as requisições de API, por mais que eles usem usem a nossa versão legada, elas vão ser trafegadas para 3.0. Só que a estrutura de template,  
**Natan Rodrigues De Oliveira:** Isso.  
**Guilherme Malinski:** enfim, todo o restante ali que a gente já tem pronto, ela vai acontecer como é hoje, até porque a gente não pode impactar consignado que também tá usando essa versão, tal. Por isso que você falou que não dá para mudar a versão do template, né? Se eles usarem essa versão legada.  
**Natan Rodrigues De Oliveira:** Isso aí.  
**Guilherme Malinski:** Entendi. Tá, tá bom.  
**Natan Rodrigues De Oliveira:** Isso aí.  
**Guilherme Malinski:** Eu vou perguntar para ele lá e vou falar com a Amanda também de produto para ver se eles têm uma se eles conseguem dar uma seguradinha, que daí a gente tenta dar um gás ali, tá?  
   
 

### 00:23:02

   
**Guilherme Malinski:** nessa nessas telas ali, eu vou ver com Amanda e com o Felipe um prazo que eles aceitam legal. A gente depois, acho que a gente tem len hoje à tarde, tem até à tarde ali eu já tento ver com eles, porque dependendo do prazo que eles passarem, a gente senta, ver se dá para atender e a gente tenta, porque o ideal era já nascer certo, cara.  
**Natan Rodrigues De Oliveira:** Sim,  
**Guilherme Malinski:** Porque acho que se não nascer certo,  
**Natan Rodrigues De Oliveira:** cara. Sim.  
**Guilherme Malinski:** a galera não vai voltar para ajustar depois, né?  
**Natan Rodrigues De Oliveira:** Não. Sim. E e é e é por isso que eu tô com a Renata ali fazendo perir, pra gente tentar entregar logo esse esse esse backend para liberar a Renata para fazer  
**Guilherme Malinski:** Tá,  
**Natan Rodrigues De Oliveira:** a spike. E aí quem vai responder pra gente se vai dar certo ou não é a Renata. Aí ela vai falar:  
**Guilherme Malinski:** tá  
**Natan Rodrigues De Oliveira:** "Em duas semanas eu consigo,  
**Guilherme Malinski:** bom.  
**Natan Rodrigues De Oliveira:** em três semanas eu consigo". E a gente passa essa estimativa pro pessoal de estruturação e  
**Guilherme Malinski:** Beleza. Enquanto isso, eu já vou vendo com eles lá se eles conseguem, sei lá.  
   
 

### 00:23:47

   
**Natan Rodrigues De Oliveira:** reestruturação.  
**Guilherme Malinski:** É o que eu tinha mandado lá, mas eu não entendi eh se eles conseguem reaproveitar todo o nosso back end para já ir puxando alguma coisa e aguardar as telas, porque daí, pô, uma vez que a tela tá pronto, depois é só usar, só chamar o componente ali que vai tá tudo pronto, né?  
**Natan Rodrigues De Oliveira:** Em em teoria sim,  
**Guilherme Malinski:** Não sei se eu falei para ele já tentar adiantar  
**Natan Rodrigues De Oliveira:** cara. Legal.  
**Guilherme Malinski:** o back end porque essa última tarefa que a gente tá puxando agora aí, tipo,  
**Natan Rodrigues De Oliveira:** Угуm.  
**Guilherme Malinski:** logo menos ela já tá já libera e já fica tudo pronto para utilizar em produção. Uma vez que a gente libera, eles já conseguem ir construindo do lado deles. Eu entendo que não é do dia pra noite também, né? Eles vão puxar esse backend todo aí, ajustar tudo, template também, como vai ficar do lado deles. E aí eles só aguardam a tela. Se precisar muito, eh, eles podem não utilizar a nossa tela de assinatura e ter um botão lá só para clicar e assinar e já usando a estrutura nova. Não sei se daria, não sei se entendeu, porque daí, tipo assim, ele chama tudo do do jeito que a gente pensou no redesenho.  
   
 

### 00:24:53

   
**Guilherme Malinski:** Ele gera o contrato, o template do contrato, ele acionou no nossos end points da do novo end point que a gente criou. Se a nossa tela não ficar pronta,  
**Natan Rodrigues De Oliveira:** Você  
**Guilherme Malinski:** ele só tenta fazer um uma busca aqui pelo link de assinatura e libera um botão lá na tela para assinar, sabe?  
**Natan Rodrigues De Oliveira:** tá falando só pro pros testes em stagione.  
**Guilherme Malinski:** É introdução ali, né? o pior dos casos ali, né?  
**Natan Rodrigues De Oliveira:** Entendi.  
**Guilherme Malinski:** Sei lá. Não,  
**Natan Rodrigues De Oliveira:** Entendi.  
**Guilherme Malinski:** mas tipo, eu tô falando zoando, não é só um botão assim,  
**Natan Rodrigues De Oliveira:** Não, não, não.  
**Guilherme Malinski:** mas tipo,  
**Natan Rodrigues De Oliveira:** Claro.  
**Guilherme Malinski:** sei lá, uma coisa como é hoje, sabe? Porque daí não teria impacto,  
**Natan Rodrigues De Oliveira:** Aham.  
**Guilherme Malinski:** ele usaria tudo como a gente espera no redesenho. Ele só não teria, só não estaria usando a tela de assinatura,  
**Natan Rodrigues De Oliveira:** É verdade,  
**Guilherme Malinski:** né?  
**Natan Rodrigues De Oliveira:** porque a a gente já tem a tela de revisão de contrato que chamam os novos end points e aí seria  
   
 

### 00:25:35

   
**Guilherme Malinski:** Já. Isso.  
**Natan Rodrigues De Oliveira:** só mesmo a questão da assinatura, cara, só. Aí em stag eles poderiam, sei lá, chamar via Postman só para trigar.  
**Guilherme Malinski:** Isso.  
**Natan Rodrigues De Oliveira:** Eh, e aí um pouco pro pro final do mês, quando a gente entregar essa esse épico aqui, né, essa experiência de assenela, aí eles só iriam, né, fazer o apende ali,  
**Guilherme Malinski:** Implementar isso,  
**Natan Rodrigues De Oliveira:** né?  
**Guilherme Malinski:** porque daí eles já estão dentro da estrutura, entendeu? Eles só não vão estar usando o benefício que a tela porque não tá pronta, mas a estrutura por trás ali eles já vão estar usando. Ô, tô louco. É isso mesmo, né?  
**Natan Rodrigues De Oliveira:** Não é,  
**Guilherme Malinski:** Eles podem utilizar tudo aí, eu  
**Natan Rodrigues De Oliveira:** eu não acho que você tá tão louco não. Assim, não dá para subir em produção,  
**Guilherme Malinski:** acho.  
**Natan Rodrigues De Oliveira:** né? Mas pelo menos usar em staging, ficar usando em staging e até, sei lá, a terceira semana, vocês não estão vendo minha tela aqui, né? Mas até a terceira semana de junho ali a gente entregar essa experiência.  
   
 

### 00:26:24

   
**Guilherme Malinski:** Por que que não dá em produção?  
**Natan Rodrigues De Oliveira:** Aí eles ficam uma semana ali para integrar,  
**Guilherme Malinski:** Tá aí,  
**Natan Rodrigues De Oliveira:** né?  
**Guilherme Malinski:** só para provocar. Por que que não dá em produção?  
**Natan Rodrigues De Oliveira:** Porque porque aí a gente não teria uma tela de assinatura. A gente não tem hoje uma tela de assinatura no widget.  
**Renata Dias Batista:** Aí eles iam ter que fazer a tela e depois a gente fazia a tela.  
**Natan Rodrigues De Oliveira:** É. Ou a gente pode migrar aquela tela do componente,  
**Guilherme Malinski:** Entendi.  
**Natan Rodrigues De Oliveira:** né, que só mostra click sign ali e tal.  
**Guilherme Malinski:** Aí é muito trampo,  
**Natan Rodrigues De Oliveira:** Pode ser um um jeito.  
**Guilherme Malinski:** acho, né? Sei lá. Mas é qualquer coisa é sei lá.  
**Natan Rodrigues De Oliveira:** Acho que não.  
**Guilherme Malinski:** Eu tô pensando aqui.  
**Natan Rodrigues De Oliveira:** Hã.  
**Guilherme Malinski:** Qualquer coisa eles criam uma tela temporária ali mesmo, sabe? Eu utilizo a nossa. Eu não sei, cara. Eu tô tentando sair muita alternativa.  
**Henrique Luiz Sousa:** Eh, você falou migrar na a tela pro edit, mas precisaria refatorar, ajustar alguma coisa ou eles pod uma vez que ela estivesse no edita, poderia ser usada,  
   
 

### 00:27:26

   
**Natan Rodrigues De Oliveira:** Não, acho que não precisa fazer muita coisa não, Henrique.  
**Henrique Luiz Sousa:** não  
**Natan Rodrigues De Oliveira:** Se se e caso a gente decida ir por esse caminho,  
**Henrique Luiz Sousa:** é?  
**Natan Rodrigues De Oliveira:** dá para fazer uma coisa bem fuleira mesmo, com todo respeito.  
**Henrique Luiz Sousa:** Aham.  
**Natan Rodrigues De Oliveira:** Aqui a gente basicamente traz o que tem no componente que tá condicionando ali. Se é alto,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** mostra SMS. Se é consignado, mostra e-mail. Sabe? Uma coisa bem fuleira  
**Henrique Luiz Sousa:** Uhum. Sei. Então eles poderiam usar onde tá também.  
**Natan Rodrigues De Oliveira:** mesmo.  
**Henrique Luiz Sousa:** É uma experiência fora da esteira nova, né? Eles estão mexendo lá em top. Eles poderiam usar onde tá e depois a gente só fazer a o ajuste ali de apontamento, né? É.  
**Natan Rodrigues De Oliveira:** Entendi. Então, só para ver se eu entendi, a proposta é eles usam o widget para usar os novos end points e aí a gente só traz a tela antiga pro edit.  
**Henrique Luiz Sousa:** Não, aí nem precisaria trazer a tela antiga pro edit, né?  
   
 

### 00:28:14

   
**Henrique Luiz Sousa:** Eh, essa era a minha dúvida, se onde ela tá agora, se se ela poderia ser usada, como ela já é hoje nas experiências, né?  
**Natan Rodrigues De Oliveira:** Ah, verdade. E então ele eles entram pelo IT para revisão e aí eles apontam pro componente.  
**Henrique Luiz Sousa:** Hum.  
**Natan Rodrigues De Oliveira:** Pode crer,  
**Henrique Luiz Sousa:** É,  
**Natan Rodrigues De Oliveira:** pode crer. Pode ser,  
**Henrique Luiz Sousa:** aí a gente não precisa fazer nada e viabiliza,  
**Natan Rodrigues De Oliveira:** pode ser. É verdade,  
**Henrique Luiz Sousa:** né?  
**Natan Rodrigues De Oliveira:** verdade. Bom ponto. Beleza.  
**Henrique Luiz Sousa:** Boa.  
**Natan Rodrigues De Oliveira:** Vocês fazem essa ponte então com com os times de lá.  
**Henrique Luiz Sousa:** Fazemos sim. Gui, você quer responder primeiro lá?  
**Natan Rodrigues De Oliveira:** Что?  
**Henrique Luiz Sousa:** Já já levando esses pontos e a gente puxa um um papo com o com o time deles lá, o Edu e o  
**Guilherme Malinski:** Sim,  
**Henrique Luiz Sousa:** Felipe.  
**Guilherme Malinski:** eu tô anotando aqui o que o que vocês falaram e aí eu vou responder ele lá, tá?  
**Henrique Luiz Sousa:** Boa.  
**Guilherme Malinski:** Mas tipo, só para resumir muito, tá?  
   
 

### 00:29:04

   
**Guilherme Malinski:** Só para ver se eu entendi de novo. Eh, então eles podem utilizar o nosso,  
**Henrique Luiz Sousa:** Beleza.  
**Guilherme Malinski:** o que já tá construído da API 3.0 aqui, já usando o que a gente espera que eles usem eles criando o template, enviando aqui para contract, certo? E da experiência de assinatura eles utilizariam o que a gente tem hoje, sem muito impacto para eles, certo? E aí o que eles ficariam pendente de ter é a experiência de assinatura em tela,  
**Natan Rodrigues De Oliveira:** component.  
**Guilherme Malinski:** porque a gente não terminou de construir as telas ainda. Só que a gente já, só que a gente não, né? Eles já estariam colhendo do benefícios e já tá na nossa estrutura atualizada aqui de conta, certo? De redesenho lá que a gente planejou do redesenho de contrax aqui. Certo? Tá bom.  
**Henrique Luiz Sousa:** p\*\*\*\*.  
**Guilherme Malinski:** Eu vou falar aqui para ele e aí a gente  
**Henrique Luiz Sousa:** É, e eles entrando na estrutura nova tem a chance da gente concluir o componente antes deles iniciarem a  
**Guilherme Malinski:** vai  
**Natan Rodrigues De Oliveira:** Boa.  
**Henrique Luiz Sousa:** integração, né, e já utilizar o componente novo,  
   
 

### 00:30:03

   
**Guilherme Malinski:** isso. Tá bom. E aí, só uma dúvida, eh,  
**Henrique Luiz Sousa:** né?  
**Guilherme Malinski:** para eles é transparente quando a gente migrar essa tela para widgets lá e eles utilizarem ou eles têm que fazer um ajustezinho lá?  
**Natan Rodrigues De Oliveira:** Não teria que fazer porque aí eles iriam apontar pro componente paraa última tela lá,  
**Guilherme Malinski:** Tá bom.  
**Natan Rodrigues De Oliveira:** né? da click sign. Aí eles iriam apontar pro pro  
**Guilherme Malinski:** Tá, tá bom. Beleza, beleza.  
**Natan Rodrigues De Oliveira:** Wit.  
**Guilherme Malinski:** Consigo escrever aqui.  
**Henrique Luiz Sousa:** É, acho que quando chegar o momento de virar isso,  
**Guilherme Malinski:** Beleza.  
**Henrique Luiz Sousa:** a gente vai precisar avaliar se eles vão conseguir priorizar do lado deles, se a gente pode, de repente pensar em winnerce ou alguma forma para garantir aí que que virou  
**Guilherme Malinski:** Beleza, show. Eu vou falar com ele aqui e aí logo na sequência eu já marco uma agenda aqui com Edu, Felipe e a Amanda também pra gente só alinhar lá certinho que o legal já é começando essa estrutura nova pra gente falar que a gente vai apoiar que também vai dar um gás aqui do nosso lado, tá?  
   
 

### 00:30:58

   
**Guilherme Malinski:** Mas é isso,  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** show de bola.  
**Henrique Luiz Sousa:** Beleza.  
**Guilherme Malinski:** Aí, galera, eu já eu tô só finalizando com a Gabi aqui um o refinamento aqui do daquela assinatura automática de cartão e aí eu já tento trazer ela pro board essa semana ou ali na enfim, essa semana acho que dá para trazer, mas daí a gente começa, a gente vê quando que dá para puxar ela hoje na plen, tá? Conforme o Natã vai ajudar na Renata aqui também e a gente vai vai se organizando.  
**Henrique Luiz Sousa:** Beleza.  
**Guilherme Malinski:** Show.  
**Henrique Luiz Sousa:** É, ô, ô, Ronaldo, você sabe mais ou menos que hora, se sai hoje a gravação do Alends ou ou se demora  
**Ronaldo Dias:** Hum.  
**Henrique Luiz Sousa:** ainda?  
**Ronaldo Dias:** Não,  
**Henrique Luiz Sousa:** Não,  
**Ronaldo Dias:** eu vou eu vou dar uma cutucada na galera para garantir que saia pelo menos até sexta,  
**Henrique Luiz Sousa:** tá  
**Ronaldo Dias:** né?  
**Henrique Luiz Sousa:** bom,  
**Ronaldo Dias:** Eu acho que o mundo ideal aí se é para virar na segunda que não pode assistir, eu acho que um  
**Henrique Luiz Sousa:** legal. Eu eu tirei um print daquele do modelo ali de da da trilha de dev.  
**Ronaldo Dias:** bom.  
   
 

### 00:32:01

   
**Henrique Luiz Sousa:** Eh, qualquer coisa, então eu vou eu dou uma passada rápida com o pessoal na na nossa planing à tarde e aí depois eles pegam o a versão completa com quando cair a gravação.  
**Ronaldo Dias:** É, mas galera, só para não gerar suspense ali, é assim, apresentaram um um guideline creditas, mas eh a gente pode seguir no curto prazo aqui um um desenvolvimento assistido por e a nosso, tá? O grande game change é que a gente deveria escrever menos código manual e muito mais código gerado por a, tá? Acho que esse é o ponto. A gente deveria estar eh num workflow muito parecido. Vocês conseguiram participar do papo lá com do Code with Me com o Renato, o Felipell? A gente deveria estar muito mais naquele modelo do que no modelo tradicionalzão, escrevendo código, tá? Aí, obviamente, o que o pessoal trouxe aqui é um conjunto de soluções aqui Creditas,  
**Henrique Luiz Sousa:** E  
**Ronaldo Dias:** um starter kit Creditas. eh, que facilita ali, que ajuda a trazer um uma padronização de desenvolvimento, mas que a gente não é obrigado a tá no dia um já utilizando, tá? Acho que o ponto é sear first, tá? Acho que essa é a mudança  
**Henrique Luiz Sousa:** É,  
**Ronaldo Dias:** principal.  
**Henrique Luiz Sousa:** mostrando a tela aqui rapidinho só do do print que eu tirei.  
   
 

### 00:33:30

   
**Henrique Luiz Sousa:** Acho que é aquela mudança, é algo que a gente já vem fazendo, né? Não é novidade para ninguém, mas é aquela mudança, né? a gente passar de de escrever código manualmente, gerar boiler plate ali, né, dentro do do nas atividades que a gente executa, eh, os detoloss ali, modelos e tudo mais, eh, passar e e passar a olhar um pouco mais ali para dirigir a IA, né? eh, a gente vai pilotando ela, preparando o contexto, passando ali as as tesques, as ações que a gente quer que ela execute e e começar a ter mais tempo para focar em arquitetura, né, em na evolução ali dos nossos deploy e garantir, né, a que a IA esteja eh alinhada ali com o que a gente quer fazer e automatize para por nós, né, e a gente ter tempo de para nos dedicar em inovação, né, em em trazer eh coisas novas, trazer eh melhorar o nosso entendimento de produto, de negócio e e aplicar isso com a IA, né? Então, eh, é muito relacionada a essa mudança no mindset ali que a gente tem de, de desenvolvimento.  
**Ronaldo Dias:** E galera, a gente vai ter, eu não sei como é que foi o termo que usaram, mas multiplicadores, evangelistas, eu não sei, é alguma coisa equivalente a isso aí.  
   
 

### 00:34:56

   
**Ronaldo Dias:** A ideia é pegar eh geralmente as camadas mais senoras de cada time ali, né? Então, STF, ZS, times que não tão com STF dividido ou com STF só, a gente também tá pensando em levar um representante. Acho que daqui a gente até conversou, não sei se já provavelmente vai brotar um invite aí para você, Natã.  
**Henrique Luiz Sousa:** É, eu já mandei lá na mandei o nome do  
**Ronaldo Dias:** Boa. Então,  
**Henrique Luiz Sousa:** Natã.  
**Ronaldo Dias:** provavelmente você vai ganhar um invite na sexta e a ideia é que a gente multiplique conhecimento, tá? Então vai ter alguns grupos ali onde vai debater mais esses assuntos, os padrões, e aí essas pessoas ficam responsáveis de ajudar a gente a multiplicar isso dentro dos squads, tá bom? Então não se preocupe, não é do dia paraa noite, a gente vai ter tempo para se adaptar. Eh, mas é uma mudança importante que a critas vem puxando e o mercado acho que já vem seguindo isso também, né? Acho que aqui é mais um formalizar esse direcional que a gente tava já perseguindo um pouco. Belê?  
**Henrique Luiz Sousa:** Boa.  
**Natan Rodrigues De Oliveira:** Boa. Fechou.  
**Ronaldo Dias:** Então,  
**Henrique Luiz Sousa:** Fechou.  
**Ronaldo Dias:** boa turma.  
**Henrique Luiz Sousa:** Então,  
**Ronaldo Dias:** Então, falou,  
**Henrique Luiz Sousa:** valeu,  
**Ronaldo Dias:** qualquer coisa me gritem aí,  
**Henrique Luiz Sousa:** gente.  
**Ronaldo Dias:** galera.  
**Guilherme Malinski:** Beleza,  
**Ronaldo Dias:** Bom moço.  
**Guilherme Malinski:** valeu,  
**Henrique Luiz Sousa:** Valeu.  
**Natan Rodrigues De Oliveira:** Vamos.  
**Guilherme Malinski:** galera.  
**Erika Miwa Takahama:** Alô,  
**Henrique Luiz Sousa:** Bom,  
**Natan Rodrigues De Oliveira:** M.  
**Erika Miwa Takahama:** pessoal.  
**Guilherme Malinski:** M.  
**Henrique Luiz Sousa:** tchau.  
**Renata Dias Batista:** Valeu, gente.  
   
 

### A transcrição foi encerrada após 00:36:12

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr