# **ð Observações**  

 set. 4, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA5MDRUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19TFP3dUspYHgVJcmn5p-bHy_MhM63KnD1wab9vaH8b4/edit?usp=drive_web&tab=t.6od77u8pfylh) 

  
  

### **Resumo**

Discussão sobre problemas de performance técnica, ajustes em fluxos de orquestração e bloqueios em projetos pendentes.  
  
**Infraestrutura e Orquestração**  
Travamentos em sistemas Ubuntu motivaram migração para hardware com chip M4 ou uso de alternativas ao Docker Desktop. Ajustes na esteira de orquestração permitiram a validação de contratos de reestruturação.  
  
**Projetos e Fluxos Técnicos**  
O processo de Low Onboarding confirmou a implementação de condicionais. O projeto de consignado permanece bloqueado por problemas na obtenção de dados bancários de clientes.  
  
**Refinamentos de Produto**  
Investigam-se falhas em cartões e soluções para o retorno de páginas após assinaturas. O fluxo de envio de links foi otimizado com a remoção da primeira mensagem.

  
  

### **Decisões**

## **Alinhada**

  - **Priorização da resolução do problema do link** A equipe priorizará a resolução da questão do link em detrimento da tratativa do token neste momento.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Subir Ajuste: Subir o ajuste da esteira de orquestração na terça-feira de manhã.
  - \[Maicon Barbosa Fiuza, Natan Rodrigues De Oliveira\] Discutir Eventos: Discutir o reaproveitamento do código de eventos após o almoço.
  - \[Natan Rodrigues De Oliveira\] Finalizar Consignado: Finalizar testes do consignado e subir as alterações na terça-feira.
  - \[Renata Dias Batista\] Resolver Interface: Investigar e resolver problemas de interface e fechamento da página de assinatura.

  
  

### **Detalhes**

  - **Problemas de desempenho nos computadores**: Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza relataram travamentos significativos em suas máquinas com sistema operacional Ubuntu ao utilizar ferramentas como VPN, Post, Metabase e ambientes de teste ([00:00:06](https://docs.google.com/document/d/19TFP3dUspYHgVJcmn5p-bHy_MhM63KnD1wab9vaH8b4/edit?ouid=108913238464406425154#heading=h.wpv02ux3o69s)). Natan Rodrigues De Oliveira mencionou que a execução de testes unitários do front-end do CJ Widget causa congelamento total do sistema, exigindo reinicialização manual ([00:00:54](https://docs.google.com/document/d/19TFP3dUspYHgVJcmn5p-bHy_MhM63KnD1wab9vaH8b4/edit?ouid=108913238464406425154#heading=h.k8nkjffr97ik)). Henrique Luiz Sousa sugeriu a possibilidade de solicitar computadores Mac para entrar na fila de substituição, destacando que modelos com chip M4 apresentam melhor performance ([00:01:40](https://docs.google.com/document/d/19TFP3dUspYHgVJcmn5p-bHy_MhM63KnD1wab9vaH8b4/edit?ouid=108913238464406425154#heading=h.87gqplpcy2fr)). Para usuários de chips M1, Henrique Luiz Sousa recomendou o uso do Colima em vez do Docker Desktop para mitigar problemas de performance, conforme sugerido por Aurélio ([00:02:34](https://docs.google.com/document/d/19TFP3dUspYHgVJcmn5p-bHy_MhM63KnD1wab9vaH8b4/edit?ouid=108913238464406425154#heading=h.nsx3gelkf37z)).
  - **Atualização sobre o estado de saúde do colaborador Gui**: Natan Rodrigues De Oliveira questionou sobre a situação de Gui. Henrique Luiz Sousa informou que Gui recebeu alta hospitalar antes de ontem e está de atestado médico até hoje ([00:02:34](https://docs.google.com/document/d/19TFP3dUspYHgVJcmn5p-bHy_MhM63KnD1wab9vaH8b4/edit?ouid=108913238464406425154#heading=h.nsx3gelkf37z)). A previsão é que Gui retorne às atividades na próxima segunda-feira, caso continue bem. Gui apresentou um abscesso na garganta, condição que chegou a oferecer risco de obstrução das vias aéreas, sendo uma situação de gravidade ([00:03:51](https://docs.google.com/document/d/19TFP3dUspYHgVJcmn5p-bHy_MhM63KnD1wab9vaH8b4/edit?ouid=108913238464406425154#heading=h.hngs0ofpq2t5)).
  - **Ajustes na esteira de orquestração**: Maicon Barbosa Fiuza realizou um ajuste na esteira para contemplar contratos de reestruturação que estavam sendo bloqueados por não estarem na nova estrutura. A solução consistiu em validar a versão da Lap (contrato ID) sem restrições de versão, permitindo que esses casos sigam o fluxo normalmente. A atualização já foi implementada em produção e apresenta sucesso. Maicon Barbosa Fiuza planeja realizar o deploy de uma revisão pendente na próxima terça-feira pela manhã, evitando o período de feriado ([00:04:53](https://docs.google.com/document/d/19TFP3dUspYHgVJcmn5p-bHy_MhM63KnD1wab9vaH8b4/edit?ouid=108913238464406425154#heading=h.l0uqau4ng5z1)).
  - **Implementação de eventos e alinhamento de tarefas**: Maicon Barbosa Fiuza e Natan Rodrigues De Oliveira confirmaram a implementação das condicionais para o processo de Low Onboarding em ambos os fluxos. Os colaboradores agendaram uma conversa para o período pós-almoço para discutir a possibilidade de reaproveitamento de código de eventos legados ([00:07:14](https://docs.google.com/document/d/19TFP3dUspYHgVJcmn5p-bHy_MhM63KnD1wab9vaH8b4/edit?ouid=108913238464406425154#heading=h.hbojvpg3om2h)).
  - **Status do projeto de consignado**: Natan Rodrigues De Oliveira informou que possui dois spikes em andamento, com previsão de apresentação para terça-feira. O trabalho no crédito consignado encontra-se bloqueado, pois Natan Rodrigues De Oliveira não está conseguindo obter dados bancários dos clientes para gerar contratos, possivelmente devido a ajustes na política de Pix em staging. Devido a esse impedimento, Natan Rodrigues De Oliveira não realizará deploys hoje e planeja retomar as atividades na terça-feira para habilitar o RAM e a flag de testes AB, que evita o envio de e-mails para usuários que passam pelo widget ([00:08:02](https://docs.google.com/document/d/19TFP3dUspYHgVJcmn5p-bHy_MhM63KnD1wab9vaH8b4/edit?ouid=108913238464406425154#heading=h.86c47q3skjhq)).
  - **Investigação de falhas no cartão e fechamento de página**: Renata Dias Batista está investigando erros em um cartão identificados por Erika Miwa Takahama. Além disso, Renata Dias Batista está analisando soluções para o problema em que a página não retorna para o hub após a assinatura se o usuário não clicar no botão "entender". As alternativas em estudo incluem a escuta de eventos ou a implementação de fechamento automático após um período de tempo determinado ([00:10:02](https://docs.google.com/document/d/19TFP3dUspYHgVJcmn5p-bHy_MhM63KnD1wab9vaH8b4/edit?ouid=108913238464406425154#heading=h.92m889cjxz6j)).
  - **Atualização no fluxo de envio de links**: Renata Dias Batista confirmou a remoção da primeira mensagem no fluxo de envio de links, alteração validada por Natan Rodrigues De Oliveira. O time agendou uma reunião para a próxima quarta-feira com o objetivo de discutir opções para clientes que não retornam para finalizar a assinatura após um intervalo de 30 minutos a uma hora. Erika Miwa Takahama participará para auxiliar na avaliação das melhores alternativas ([00:11:06](https://docs.google.com/document/d/19TFP3dUspYHgVJcmn5p-bHy_MhM63KnD1wab9vaH8b4/edit?ouid=108913238464406425154#heading=h.4hfrxguak6sx)).
  - **Pendências sobre CCB mãe e tokens**: Natan Rodrigues De Oliveira consultou sobre o status da habilitação da CCB mãe, mas Henrique Luiz Sousa confirmou que não houve atualizações, pois a equipe ainda aguarda a validação do outro lado. Sobre a questão dos tokens, Henrique Luiz Sousa abriu uma thread, mas indicou que a resolução não será imediata. Por essa razão, a equipe decidiu priorizar a resolução da questão do link ([00:12:21](https://docs.google.com/document/d/19TFP3dUspYHgVJcmn5p-bHy_MhM63KnD1wab9vaH8b4/edit?ouid=108913238464406425154#heading=h.69w0w7g4bcyg)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=O4A4-Lf3sCYpU03xWMYQDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 4, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:06**

  

**Maicon Barbosa Fiuza:** Hello,

**Natan Rodrigues De Oliveira:** Alô.

**Maicon Barbosa Fiuza:** alô.

**Natan Rodrigues De Oliveira:** Ô, tudo tudo travando aqui no meu PC, mano. Caramba.

**Maicon Barbosa Fiuza:** Eu percebi com uma síndrome da sexta-feira já querendo descansar.

**Natan Rodrigues De Oliveira:** Ô, queria eu que fosse só terça, mano. Essa semana foi triste, velho.

**Maicon Barbosa Fiuza:** f\*\*\*, né? Ah, tá bom.

**Natan Rodrigues De Oliveira:** Seu PC,

**Maicon Barbosa Fiuza:** Hum.

**Natan Rodrigues De Oliveira:** você usa ali o bunto. É,

**Maicon Barbosa Fiuza:** uso.

**Natan Rodrigues De Oliveira:** né,

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** cara? Você tem notado algum travamento nesses dias aí?

**Maicon Barbosa Fiuza:** Mano, o meu, eu vou ser sincero, ele trava desde sempre assim, se por se eu ligo a VPN aí,

**Natan Rodrigues De Oliveira:** Incrível.

**Maicon Barbosa Fiuza:** sei lá, tô com o post aberto, aí eu vou abrir o metabase.

**Natan Rodrigues De Oliveira:** Tá ligado.

**Maicon Barbosa Fiuza:** A máquina vai com Deus, assim, é a trava legal.

**Natan Rodrigues De Oliveira:** Então, eu percebi que tá travando mais essa semana.

  
  

### **00:00:54**

  

**Natan Rodrigues De Oliveira:** Não sei sei lá, tão instalando alguma coisa. Pô, foi foi triste.

**Henrique Luiz Sousa:** E aí,

**Natan Rodrigues De Oliveira:** Aí,

**Henrique Luiz Sousa:** gente?

**Maicon Barbosa Fiuza:** E aí,

**Natan Rodrigues De Oliveira:** Henrique.

**Maicon Barbosa Fiuza:** Henrique?

**Natan Rodrigues De Oliveira:** Bom, aí eu eu tenho notado, eu tenho notado nisso aí, Maicon, por exemplo, eu abro um Pman, abro algumas coisas assim para, sei lá, para ver alguma coisa, investigar, fazer um teste e aí começa a travar, cara. E principalmente quando o cloud tá rodando ali,

**Maicon Barbosa Fiuza:** É.

**Natan Rodrigues De Oliveira:** né?

**Maicon Barbosa Fiuza:** Uhum. Segundo plano,

**Natan Rodrigues De Oliveira:** Nossa,

**Maicon Barbosa Fiuza:** quando eu rodo teste unitário meu aqui, teste integrado, né? Aí, nossa. Trava tudo.

**Natan Rodrigues De Oliveira:** cara, eu eu já desisti de rodar teste unitário. Eu já desisti de rodar teste unitário do front lá do CJ Widget.

**Maicon Barbosa Fiuza:** Ah,

**Natan Rodrigues De Oliveira:** Mano, quando eu rodo pela primeira vez, eu tenho que desligar o computador na mão assim, na mão, porque não dá.

  
  

### **00:01:40**

  

**Natan Rodrigues De Oliveira:** Ele realmente tava assim,

**Henrique Luiz Sousa:** Triste, hein?

**Natan Rodrigues De Oliveira:** ele frisa um

**Henrique Luiz Sousa:** Vocês estão com MC? Que que que vocês estão? Que máquina que vocês estão bu?

**Natan Rodrigues De Oliveira:** bunto.

**Maicon Barbosa Fiuza:** bom.

**Henrique Luiz Sousa:** Hum, não sei se vocês preferem o Bunto, mas se vocês quiserem trocar por MEC, pode abrir a requisição e para entrar na fila, viu?

**Natan Rodrigues De Oliveira:** Olha, eu eu confesso que eu prefiro bto, mas se se ficar ruim mesmo,

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** aí eu aí eu falo contigo, Henrique, pra gente ver de mudar.

**Henrique Luiz Sousa:** Boa.

**Maicon Barbosa Fiuza:** Já me apeguei a esse daqui já. A

**Henrique Luiz Sousa:** É, ah, em geral o Mac performa melhor assim pro pro trabalho, principalmente vocês conseguir, se vocês receberem um M4, aí é só alegria.

**Natan Rodrigues De Oliveira:** Não, com certeza. Então, eu tô com medo de receber um M1, cara.

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** M1 já tava dando um uns probleminhas aí com Docker e tal.

**Henrique Luiz Sousa:** Uhum. É.

  
  

### **00:02:34**

  

**Natan Rodrigues De Oliveira:** Aí eu não sei se seria uma troca que valeria a pena, entendeu? Aí tô com medo diz

**Henrique Luiz Sousa:** É o eh o M1 você pode usar o ao invés de você usar o Docker Desktop, você usa o Colima, que é uma versão Open Sece que resolve os problemas de de Docker. O o Aurélio recomendou que todo mundo usasse essa essa ferramenta. Aí resolve um pouco dos problemas, dá para trabalhar tranquilo.

**Natan Rodrigues De Oliveira:** Ele é mais leve.

**Henrique Luiz Sousa:** É,

**Natan Rodrigues De Oliveira:** Legal.

**Henrique Luiz Sousa:** gerenci melhor.

**Renata Dias Batista:** Bom dia, pessoal.

**Natan Rodrigues De Oliveira:** Bom dia.

**Maicon Barbosa Fiuza:** Ja.

**Erika Miwa Takahama:** Bom dia,

**Natan Rodrigues De Oliveira:** Ô gente, vocês têm alguma novidade do Gui?

**Henrique Luiz Sousa:** Eu eu eh calma aí, deixa eu voltar minha câmera aqui. Tava olhando a janela aqui. Cachorro latino, achei que tinha alguma entrega. Eh, eu tenho, tá? Ele saiu do hospital antes de ontem, tá? Então ele não está mais internado e aí ele tá com atestado até até hoje. Então provavelmente ele volta na segunda-feira se ele tiver tudo bem.

  
  

### **00:03:51**

  

**Henrique Luiz Sousa:** Mas pelo que ele comentou, ele já já tá bem melhor, tá?

**Natan Rodrigues De Oliveira:** Que bom.

**Henrique Luiz Sousa:** Não não tá mais com nenhum problema. Ele teve acho que uma abesso na garganta, né, pelo que ele falou.

**Natan Rodrigues De Oliveira:** Confesso que eu não sei o que que é isso, mas eu não vou pesquisar não. Só vou desejar melhor.

**Renata Dias Batista:** É melhor não,

**Natan Rodrigues De Oliveira:** É, tá bom.

**Renata Dias Batista:** mas incomodar bastante, né? Tá bom.

**Natan Rodrigues De Oliveira:** Deve ser triste.

**Henrique Luiz Sousa:** É, é, pelo que ele falou assim, corria risco até de fechar a garganta e tentava ficar entubado. Então, não foi bobeirinha,

**Natan Rodrigues De Oliveira:** Caramba,

**Henrique Luiz Sousa:** não foi algo bem cé.

**Natan Rodrigues De Oliveira:** viado.

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** Que bom que a gente já tá bem.

**Maicon Barbosa Fiuza:** Acho que eu vou

**Natan Rodrigues De Oliveira:** Que bom. Maicon, você tinha prometido ontem, né? Lembra que a gente teve aquela confusão,

**Maicon Barbosa Fiuza:** Aham.

**Natan Rodrigues De Oliveira:** aquele Ja.

**Maicon Barbosa Fiuza:** Prometo agora.

  
  

### **00:04:53**

  

**Henrique Luiz Sousa:** Eh Yeah.

**Maicon Barbosa Fiuza:** Deixa eu lançar aqui. Deixa eu jogar a gente aqui pro ladinho. Deixa eu começar comigo aqui, tá? Tem um de pequenas evoluções. A gente tinha subido este outro aqui, foi na foi na quinta mesmo, que era um ajuste ali para esteira que a gente tá sendo orquestrado, né? Só que os contratos de reestruturação ali eles não conseguiriam passar, né? Eles não estão na na estera nova ainda. Aí quando eles subissem eles não iam conseguir passar, chamar os nossos end points ali, né? Eles iam ficar travado na esteira. Aí a gente fez esse ajuste aqui inicialmente para verificar pela versão da LA, pela versão da Lap não para LAP, mas o contr ID da Lap, né? Aí, como tivesse esses casos, a gente deixaria ia travado ou se não tiver a gente deixa seguir normal, né, que é o caso ali de reestruturação. Só que tinha um ponto nesse cara que a gente sempre verifica lap. Então a gente busca a LAP que foi criada aqui inicialmente.

  
  

### **00:06:12**

  

**Maicon Barbosa Fiuza:** E quando a gente gera o nosso CTC, né, nosso plataforma ID, é um pouco depois desse processo. Então a gente sempre tá buscando uma versão da Lápid atualizada. Então todos os contratos ali acabavam passando direto, não tavam sendo orquestrados. Aí eu fiz esse ajuste ontem pra gente começar a buscar nesses pontos de orquestração a lap sem a versão. Então a gente sempre pega a lapado. Este cara aqui já tá em prój. Tô acompanhando aqui. Eu vi que já rolou um um caso aqui de sucesso. Deixa eu ir pro outro aqui. Boa. Este daqui eu conversei hoje de manhã com a Ingrid. de mais um review ali que só faltou o de L, que é o dela. Aí ela falou que vai ver esse PR hoje. Eu vou deixar, acho que segunda é feriado, né? Eu vou deixar para subir esse cara aqui terça de manhã, só para garantir ali, não causar nenhum problema, por mais ter ali, né?

  
  

### **00:07:14**

  

**Maicon Barbosa Fiuza:** Tem esse outro aqui de dos eventos. Eu vi que o Natan deixou um comentário lá, Natã, bora trocar um 5 minutinhos de ideia após da mano, porque eu fiquei com alguns pontos ali sobre a gente reaproveitar o antigo, tá ligado? Diga, mano.

**Natan Rodrigues De Oliveira:** Meu ponto é é sobre é sobre o anterior ali, tá? Se você quiser concluir esse aí.

**Maicon Barbosa Fiuza:** Opa, boa. Tá, pode ser, pode ser, pode falar.

**Natan Rodrigues De Oliveira:** Beleza.

**Maicon Barbosa Fiuza:** Só já aumentar isso aqui.

**Natan Rodrigues De Oliveira:** Não, só só uma pergunta.

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** Eh, a gente a gente também a gente também colocou o condicional pro low on boarding,

**Maicon Barbosa Fiuza:** Também. Uhum.

**Natan Rodrigues De Oliveira:** pros dois,

**Maicon Barbosa Fiuza:** Tá nos dois.

**Natan Rodrigues De Oliveira:** né? Beleza, fechou.

**Maicon Barbosa Fiuza:** Boa.

**Natan Rodrigues De Oliveira:** Ah, sobre o que você comentou aí da gente falar, pode ser depois do almoço.

**Maicon Barbosa Fiuza:** Pode ser.

**Natan Rodrigues De Oliveira:** Vou sair para cortar o cabelo.

  
  

### **00:08:02**

  

**Maicon Barbosa Fiuza:** Pode ser. Tá de boa, né? Deixa eu puxar a tua aqui agora. Já tem os dois em duing, que são os spikes.

**Natan Rodrigues De Oliveira:** Tá, o dos spikes eu apresento para vocês. Acho que na terça-feira talvez eu consiga, tá? Eu tô dando prioridade pro ponto de consignado ali. E aí indo pro consignado, eu tô com esse com esse card em duin. Eh, cara, eu já tô com as coisas aqui pronto para abrir PR. Eu preciso testar antes, tá? Tá sendo bem dificultoso testar hoje consignado em stagion. Tô falando com meia dúzia de pessoal, parece que eles estavam fazendo algum ajuste que impacta ali a política de Pix. E aí eu não tô conseguindo pegar os dados bancários da pessoa para gerar o contrato. Então eu tô travado assim, não consigo testar. E aí por conta do horário, acho que hoje eu não subo nada não, tá? Talvez eu suba só na terça-feira mesmo. Aí a gente habilita tanto o RAM, né?

  
  

### **00:09:06**

  

**Natan Rodrigues De Oliveira:** O PR do RAM tá aberto ali já, só preciso eh testar. E também o PR da da flag, né? Para considerar flag AB, eh, pra gente não mandar e-mail para quem passar pelo widget, tá? Então, acho que eu só subo na terça-feira. Aí talvez a gente consiga habilitar na terça mesmo para testar.

**Maicon Barbosa Fiuza:** Boa, mano. Ah, esse daqui já tinha ido, né? Que era o do set lá.

**Natan Rodrigues De Oliveira:** Já.

**Maicon Barbosa Fiuza:** Boa. Agora

**Renata Dias Batista:** Primeiro, Natã, eu acho que eu tenho uma quell aqui que coloca na mão os dados lá de de cartão. Eu eu acho que ela funcionava. Depois eu vou dar uma olhadinha aqui de passar, porque esses testes é quebrava comigo também, sabe? Tava bem difícil de fazer.

**Natan Rodrigues De Oliveira:** Ah,

**Renata Dias Batista:** E aí,

**Natan Rodrigues De Oliveira:** mas é que é que consignado a gente não olha pela lap,

**Renata Dias Batista:** hum, ah, não tem.

**Natan Rodrigues De Oliveira:** é direto pelo sistema deles mesmo.

**Renata Dias Batista:** Eh, sim.

  
  

### **00:10:02**

  

**Renata Dias Batista:** Então, não vai ajudar não, porque quando travava na lápida para colocar. Mas então é isso. Eh, com relação a Scard, eu abri ele ontem, na verdade foi hoje, mas eu já tava mexendo ele ontem. Eh, a Érica, na hora que o Renato tava mostrando a tela ontem, ela percebeu algumas coisinhas ali que parece que tava fora do lugar e tal. Tô investigando, tá quebrando mesmo. E tem a questão do fechamento da página que o Renata tinha falado lá no num dos canais, eh, que se a pessoa não clicar ali no entender, ela não volta paraa hub e fica meio que presa ali, né, se ela tiver já feito a assinatura. E aí eu tenho ali algumas opções pra gente poder resolver esse problema. Eh, poderia ser a gente passar a ouvir o evento ou fechar depois de X minutos. Então eu tô ali fazendo ainda uma análise de qual que seria a melhor alternativa ali pra gente resolver esse problema.

**Maicon Barbosa Fiuza:** Boa, mano. Esse daqui tá flegado, né? Que é o do sign lá,

**Renata Dias Batista:** Isso.

**Maicon Barbosa Fiuza:** né? Так.

  
  

### **00:11:06**

  

**Renata Dias Batista:** O outro que a gente tava implementando, que era tirar a primeira mensagem ali do link, né, da o envio do link, eh, a gente tirou ontem e o Natã a gente testou ali, validou e já entreguei ali. E foi um uma das opções que a Iana deu pra gente, só que a gente, né, igual a gente já eu já tinha colocado lá, já era uma opção. É, ainda ficou a parte do de como que a gente vai fazer se esse cliente não voltar, não assinar, né, depois se lá de meia hora, uma hora. E aí e eles marcaram uma reunião pra quarta pra gente poder ver que que eles têm. Eles falaram que tem algumas opções. Então vamos ver o que que é. Eh, coloquei a Érica, que eu acho que ela vai saber falar ali, principalmente, eh, né, essas opções, que que é mais válido ou não pro cliente ali.

**Maicon Barbosa Fiuza:** Boa, de Hoje acho que é isto.

**Natan Rodrigues De Oliveira:** Eu

**Maicon Barbosa Fiuza:** Tem algum recado po dele?

**Natan Rodrigues De Oliveira:** tenho duas perguntas. Eh, acho que o Henrique consegue me ajudar. Henrique, eu lembrei agora, cara, do papo que a gente teve ontem sobre a questão de habilitar a CCB mãe, mas eu não vi nenhum retorno ali da Tati, nem da Gabi.

  
  

### **00:12:21**

  

**Natan Rodrigues De Oliveira:** Você teve, você viu alguma coisa que eu não vi?

**Henrique Luiz Sousa:** Não, também não tive nenhuma atualização.

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** Eh, eles iam validar algo do lado deles antes, né?

**Natan Rodrigues De Oliveira:** Uhum. Duas coisas, né? Mas tudo bem.

**Henrique Luiz Sousa:** É,

**Natan Rodrigues De Oliveira:** Então, não fui eu que fiquei perdido, não. Aí, uma outra pergunta,

**Henrique Luiz Sousa:** boa.

**Natan Rodrigues De Oliveira:** ô Henrique, é sobre a questão ali do do token, a gente já teve algum retorno?

**Henrique Luiz Sousa:** Ah, eu abri a trad. Eh, eles tiveram alguns questionamentos. Eu acho que não vai ser algo que vai ser resolvido rápido,

**Natan Rodrigues De Oliveira:** Tá beleza.

**Henrique Luiz Sousa:** tá? Eh, melhor a gente apostar em em resolver essa questão do link

**Natan Rodrigues De Oliveira:** Questão do link, né?

**Henrique Luiz Sousa:** agora, né?

**Natan Rodrigues De Oliveira:** Tá tranquilo.

**Henrique Luiz Sousa:** Boa. Beleza, fechamos.

**Natan Rodrigues De Oliveira:** Fechamos. Ol,

**Henrique Luiz Sousa:** Boa. Valeu, gente. Bom,

**Renata Dias Batista:** Valeu,

**Natan Rodrigues De Oliveira:** pessoal.

**Renata Dias Batista:** gente. Até mais.

**Henrique Luiz Sousa:** bom trabalho para todos.

**Erika Miwa Takahama:** Valeu, pessoal.

**Henrique Luiz Sousa:** É mais

**Renata Dias Batista:** Yeah.

  
  

### **A transcrição foi encerrada após 00:13:24**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr