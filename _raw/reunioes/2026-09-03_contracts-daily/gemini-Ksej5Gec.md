# **ð Observações**  

 set. 3, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA5MDNUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?usp=drive_web&tab=t.ssrg35pbdbwy) 

  
  

### **Resumo**

Reunião de alinhamento técnico sobre fluxos de assinatura, testes de usabilidade e implementações de monitoramento de sistema.  
  
**Fluxo de assinatura e testes**  
Foi decidido implementar um teste A B no produto de empréstimo consignado. O foco é remover o link de assinatura via e-mail para avaliar o engajamento na interface.  
  
**Status técnico e validações**  
O desenvolvimento do Auto Equity foi finalizado. As equipes alinharam a configuração de listas de controle de acesso para eventos e a validação do sistema de notificação.  
  
**Ferramenta de monitoramento RUM**  
A implementação do monitoramento de jornada do usuário prosseguirá apesar das limitações técnicas com elementos visuais específicos. O componente será parametrizado para garantir agnostissismo tecnológico.

  
  

### **Decisões**

## **Alinhada**

  - **Teste A/B para envio de token** A equipe realizará um teste A/B onde clientes que utilizam a assinatura em tela receberão apenas o token e não o e-mail de assinatura, para testar o engajamento com a interface.
  - **Uso do RUM com limitações técnicas** A equipe decidiu implementar o RUM (Real User Monitoring) para monitoramento, aceitando que ele não renderizará o conteúdo do iframe da ClickSign, mas será útil para capturar os demais passos da jornada.
  - **Componente agnóstico ao método de assinatura** O componente de assinatura será desenvolvido para ser agnóstico, suportando tanto fluxos que utilizam a assinatura em tela quanto fluxos que dependem apenas do envio do link por e-mail.

  
  

### **Próximas etapas**

  - \[Henrique Luiz Sousa\] Alinhar experiência: Alinhar estrategicamente a abordagem de experiência do usuário sobre tokens e e-mails dentro da empresa.
  - \[Natan Rodrigues De Oliveira\] Implementar RAM: Implementar o monitoramento de usuários reais no sistema para auxiliar na análise de jornada e erros.
  - \[Maicon Barbosa Fiuza\] Subir Contracts: Subir a atualização do componente de contratos para o ambiente de produção.
  - \[Renata Dias Batista\] Testar notificações: Coordenar o teste da nova funcionalidade de notificação para validar o comportamento esperado além dos ambientes de desenvolvimento.
  - \[Natan Rodrigues De Oliveira, Renata Dias Batista\] Executar teste AB: Configurar e executar o teste AB no componente de assinatura para avaliar a eficácia do envio de tokens comparado ao link de assinatura por e-mail.
  - \[O grupo\] Reunir com ClickSign: Agendar reunião com a ClickSign para explorar melhorias e resolver limitações do processo de assinatura.

  
  

### **Detalhes**

  - **Conversa Informal e Planejamento de Feriado**: Os participantes, Natan Rodrigues De Oliveira, Maicon Barbosa Fiuza, Renata Dias Batista e Erika Miwa Takahama, iniciaram a reunião com um breve momento de descontração, discutindo planos para o feriado, que incluem viagens para vinícolas em São Roque, orquestras, descanso e momentos de lazer ([00:02:36](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?ouid=108913238464406425154#heading=h.at3cphdkmc24)). A conversa também abordou aspectos pessoais e hábitos de lazer, antes da transição para a pauta profissional e os desafios enfrentados no trabalho, como a priorização de tarefas em meio a um alto volume de demandas ([00:00:23](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?ouid=108913238464406425154#heading=h.q549ctrpim81)) ([00:06:33](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?ouid=108913238464406425154#heading=h.ajr49aqrqu0c)).
  - **Priorização de Demandas e Discussão sobre o Fluxo de Assinatura**: Natan Rodrigues De Oliveira informou que está consolidando propostas de soluções para apresentar na terça-feira, priorizando o projeto SGM e a questão do uso de templates. O grupo discutiu o progresso em relação à substituição do token por uma experiência onde o usuário insere dados pessoais, com Henrique Luiz Sousa confirmando que a responsabilidade de avaliar a viabilidade desse caminho na Creditas está sob sua gestão, incluindo o alinhamento com a Clicksign para priorizar o envio do token sem a necessidade de clique em reenvio ([00:07:10](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?ouid=108913238464406425154#heading=h.g706aa5zbqtn)).
  - **Proposta de Teste A/B para Assinatura de Empréstimo Consignado**: Natan Rodrigues De Oliveira propôs um teste A/B específico para o produto de empréstimo consignado, visando entender se os clientes preferem ou se sentem confusos com o fluxo de e-mail da Clicksign. A proposta consiste em manter o recebimento de e-mail normal para um grupo e, para o outro grupo, remover o envio do link de assinatura por e-mail, forçando o uso da assinatura diretamente na tela do componente, com a intenção de verificar se o cliente se engaja com a interface ([00:09:31](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?ouid=108913238464406425154#heading=h.sdx4ju5bsv8m)).
  - **Status do Desenvolvimento de Auto Equity e Integração de Eventos**: Maicon Barbosa Fiuza atualizou o status do épico "auto equity", indicando que a evolução na verificação da esteira antiga para permitir reestruturações está concluída e em estágio de "done" ([00:13:49](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?ouid=108913238464406425154#heading=h.p5ki88gqoowh)). Renato Filippelli destacou a necessidade de garantir que, ao subir novos consumidores de eventos Kafka, as ACLs (Listas de Controle de Acesso) estejam configuradas corretamente e os eventos estejam mesclados, para evitar falhas técnicas e logs excessivos ([00:14:42](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?ouid=108913238464406425154#heading=h.87gdga3wkz2k)).
  - **Validação do Sistema de Notificação e Testes**: Renata Dias Batista confirmou que está revisando as solicitações de mudança (BRs) para validar o sistema de notificação que suportará o teste A/B, envolvendo ajustes nos projetos SGM, Contracts e Toolkit ([00:16:56](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?ouid=108913238464406425154#heading=h.50a6yf3ht239)). O grupo concordou que Renata Dias Batista e Natan Rodrigues De Oliveira devem realizar o pareamento para testar essas alterações no ambiente de "stage" após o almoço, visando a liberação das funcionalidades o mais breve possível ([00:15:53](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?ouid=108913238464406425154#heading=h.at2y6rvy0wtp)).
  - **Implementação e Limitações da Ferramenta de Monitoramento (RUM)**: A equipe debateu a implementação da ferramenta de monitoramento Real User Monitoring (RUM) para rastrear a jornada do usuário ([00:11:43](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?ouid=108913238464406425154#heading=h.qts6kubwvxpy)) ([00:24:33](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?ouid=108913238464406425154#heading=h.mw50ubk33fss)). Foi identificado que, embora o RUM ajude a identificar onde o cliente para, a ferramenta possui limitações técnicas, como a incapacidade de renderizar iframes, vídeos, áudios e elementos em canvas, que aparecem como telas brancas ou vazias. Apesar dessas limitações, o grupo decidiu seguir com a implementação parametrizada da ferramenta, mantendo a necessidade de que o componente seja agnóstico e capaz de lidar tanto com casos de assinatura em tela quanto com casos que não utilizam essa interface ([00:12:44](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?ouid=108913238464406425154#heading=h.lhhzx4lbnlqi)) ([00:23:23](https://docs.google.com/document/d/1E6cTXA4T0id-wXtO7ZJLuVo3iVRQKzn3By1Ksej5Gec/edit?ouid=108913238464406425154#heading=h.t7r9vltjfaw2)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=R0ko8LyaJlpZrU2nOh_WDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 3, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:23**

  

**Natan Rodrigues De Oliveira:** Alô.

**Maicon Barbosa Fiuza:** Alô. E aí, meu mano? Belezinha.

**Natan Rodrigues De Oliveira:** Bom,

**Maicon Barbosa Fiuza:** Bom demais.

**Natan Rodrigues De Oliveira:** e tudo certinho.

**Maicon Barbosa Fiuza:** Certinho.

**Natan Rodrigues De Oliveira:** Ai, eh, como é que tá teu épico aí, mano? Tua correria triste, braba.

**Maicon Barbosa Fiuza:** Tá meio mais triste ali porque meio chatinho para subir as coisas no banquinho ali. Ah, meu Deus, que depressão.

**Natan Rodrigues De Oliveira:** Hum,

**Maicon Barbosa Fiuza:** Ah, eu acho que é a quarta vez já que eu falei,

**Natan Rodrigues De Oliveira:** hum.

**Maicon Barbosa Fiuza:** gente, nesse perre aí.

**Natan Rodrigues De Oliveira:** Lá precisa, o lead precisa provar,

**Maicon Barbosa Fiuza:** É,

**Natan Rodrigues De Oliveira:** né?

**Maicon Barbosa Fiuza:** caraca,

**Natan Rodrigues De Oliveira:** É chato isso aí,

**Maicon Barbosa Fiuza:** meio como Uhum. Mas tá, mas tá indo.

**Natan Rodrigues De Oliveira:** mano.

**Maicon Barbosa Fiuza:** Aí o do outro também que tá meio difícil ali, o do chamado, Nossa Senhora. Aí eu falei, beleza?

  
  

### **00:01:29**

  

**Maicon Barbosa Fiuza:** É que é meio chato também, né? Tu ficar

**Natan Rodrigues De Oliveira:** Sim, eu tô, eu acho, eu acho, eu acho, é complicado essas coisas aí.

**Maicon Barbosa Fiuza:** cara

**Natan Rodrigues De Oliveira:** Aí você, tipo, você quer ser atendido, mas você também entende que a outra pessoa é uma pessoa trabalhadora, né? Tem um monte de

**Maicon Barbosa Fiuza:** tem um monte de coisa. Aham.

**Natan Rodrigues De Oliveira:** gente.

**Maicon Barbosa Fiuza:** Eu tenho que ter um monte de coisa muito mais prioritária do que a minha ali. Quer tirar dúvidas,

**Natan Rodrigues De Oliveira:** É, pode crer, pode crer.

**Maicon Barbosa Fiuza:** mas tá

**Natan Rodrigues De Oliveira:** Tipo, tá pegando fogo em produção,

**Maicon Barbosa Fiuza:** indo

**Natan Rodrigues De Oliveira:** eles têm que fazer alguma coisa ali correndo e tem lá o Maicon pedindo aí minha

**Maicon Barbosa Fiuza:** sim,

**Natan Rodrigues De Oliveira:** dúvida.

**Maicon Barbosa Fiuza:** sim.

**Natan Rodrigues De Oliveira:** É triste.

**Renata Dias Batista:** M.

**Maicon Barbosa Fiuza:** E aí? Ho.

**Natan Rodrigues De Oliveira:** Alô.

**Maicon Barbosa Fiuza:** Hello.

**Natan Rodrigues De Oliveira:** Vocês vão fazer o que nesse feriado?

  
  

### **00:02:36**

  

**Natan Rodrigues De Oliveira:** Vão conseguir aproveitar ou só vão descansar mesmo?

**Maicon Barbosa Fiuza:** Ah, eu vou dar uma viajadinha, inclusive eu vou paraas terras de Gui,

**Natan Rodrigues De Oliveira:** Olha,

**Maicon Barbosa Fiuza:** eu vou para São Rock.

**Natan Rodrigues De Oliveira:** mentira.

**Maicon Barbosa Fiuza:** Aham. Tem uma amiga, vai fazer aniversário no sábado.

**Natan Rodrigues De Oliveira:** Isso

**Maicon Barbosa Fiuza:** Aí ela combinou uma vinícula lá. Aí eu vou dar um pulinho lá.

**Natan Rodrigues De Oliveira:** legal.

**Maicon Barbosa Fiuza:** tem

**Natan Rodrigues De Oliveira:** Eu esse final de semana,

**Maicon Barbosa Fiuza:** planos.

**Natan Rodrigues De Oliveira:** é, feriado também eu vou, cara. Por enquanto só uma orcestra ali que eu vou no sábado. Aí na segunda eu acho que eu só vou assistir um anime mesmo e ficar de boa. Mas eu não tinha planejado nada para para esse

**Maicon Barbosa Fiuza:** Eu

**Natan Rodrigues De Oliveira:** feriado.

**Renata Dias Batista:** Ainda bem que o Natã falou que vai ver anime, porque eu tô assim, esse povo tá muito muito velho.

**Natan Rodrigues De Oliveira:** Muito belezira,

**Renata Dias Batista:** Não é velho não é muito adulto,

  
  

### **00:03:31**

  

**Natan Rodrigues De Oliveira:** né?

**Renata Dias Batista:** né? Ó, vinícula orquestra.

**Natan Rodrigues De Oliveira:** Vou numa vinícula em São Roque. Caramba.

**Renata Dias Batista:** Vinícula orquestra. Que coisa. Vou ficar em casa,

**Natan Rodrigues De Oliveira:** Não, mas tem

**Renata Dias Batista:** gente.

**Erika Miwa Takahama:** Você vai que dia?

**Renata Dias Batista:** Jogar uma bolinha pro meu cachorro.

**Natan Rodrigues De Oliveira:** outro.

**Erika Miwa Takahama:** Que dia você vai,

**Renata Dias Batista:** Segunda.

**Erika Miwa Takahama:** Maicon,

**Renata Dias Batista:** Ah,

**Erika Miwa Takahama:** pro pra venícula?

**Renata Dias Batista:** tá.

**Maicon Barbosa Fiuza:** vou sabadão.

**Erika Miwa Takahama:** Olha, eu vou no feriado da S

**Maicon Barbosa Fiuza:** Ah,

**Natan Rodrigues De Oliveira:** Sério?

**Maicon Barbosa Fiuza:** segunda.

**Natan Rodrigues De Oliveira:** Caraca,

**Erika Miwa Takahama:** Rock.

**Natan Rodrigues De Oliveira:** legal.

**Maicon Barbosa Fiuza:** Vai no domingo,

**Natan Rodrigues De Oliveira:** O que que tem lá em São Roque,

**Maicon Barbosa Fiuza:** Natã.

**Natan Rodrigues De Oliveira:** mano? Desculpa a pergunta aí. Além de de Gui, né?

**Erika Miwa Takahama:** Tem a estrada do vinho que eu acho um absurdo que o Gui mal foi, assim, fica do lado da casa dele.

  
  

### **00:04:10**

  

**Erika Miwa Takahama:** Eu não

**Natan Rodrigues De Oliveira:** Ah,

**Maicon Barbosa Fiuza:** Isso f\*\*\*.

**Natan Rodrigues De Oliveira:** que isso, velho?

**Erika Miwa Takahama:** entendo.

**Natan Rodrigues De Oliveira:** Esa,

**Maicon Barbosa Fiuza:** É muito do da pessoa que mora no local,

**Natan Rodrigues De Oliveira:** pelo amor de

**Maicon Barbosa Fiuza:** né? Ela nunca vai nos locais turísticos.

**Natan Rodrigues De Oliveira:** Deus.

**Maicon Barbosa Fiuza:** Nunca fui no municipal aqui em São Paulo.

**Erika Miwa Takahama:** Pois é.

**Maicon Barbosa Fiuza:** Eu morei 25 anos na cidade,

**Erika Miwa Takahama:** Como assim?

**Maicon Barbosa Fiuza:** mas nunca fui no triato

**Natan Rodrigues De Oliveira:** Não foi aonde? Perdão. Ó,

**Maicon Barbosa Fiuza:** municipal.

**Natan Rodrigues De Oliveira:** eu que nunca morei já fui, por exemplo, balela.

**Erika Miwa Takahama:** Pior que do teatro eh o tem um brunch no eh na lateral do do lugar, né, que é muito bom. M.

**Maicon Barbosa Fiuza:** Ouvi falar que é muito bom.

**Natan Rodrigues De Oliveira:** Aí, Maicon, tu que é o brantezeiro do time.

**Maicon Barbosa Fiuza:** Sobranteiro, bicho.

**Natan Rodrigues De Oliveira:** Aproveita e vai lá,

  
  

### **00:04:47**

  

**Maicon Barbosa Fiuza:** Tu vai passando fome já.

**Natan Rodrigues De Oliveira:** pô.

**Maicon Barbosa Fiuza:** Aí já café, almoço, ele cai muito bem.

**Renata Dias Batista:** Tem um lugar aqui em BH que a gente vai é café colonial, então você recebe de tudo. Mas vou vou vou puxar uma sardinha aqui que é comida mineira, sabe? Não é essas coisas aí que com São Paulo, meninas. E aí eu vou lá só em data especial, né? Porque aí a gente tava olhando umas casas lá e tal, a gente proibiu uma casa lá perto. Eu falei assim, ó, essa aqui dá para ir a pé. Voltar não dá não, porque você volta daquele jeito, sabe? Mas é muito bom.

**Natan Rodrigues De Oliveira:** Pisado.

**Renata Dias Batista:** Tem, eu tenho uma lista aqui de de lugares para ir, mas prefiro não ficar frequentando esse tipo de lugar. Não dá não.

**Natan Rodrigues De Oliveira:** Cara, eu eu sou uma pessoa que curte.

**Erika Miwa Takahama:** já sabe que é bom, né? Yeah.

**Natan Rodrigues De Oliveira:** É verdade. Eu eu eu sou uma pessoa que curte café colonial, sabia? Eu gosto.

  
  

### **00:05:36**

  

**Natan Rodrigues De Oliveira:** Eu gosto. Come muito. Vê umas vaquinhas lá.

**Renata Dias Batista:** Aqui não tem vaquinha,

**Erika Miwa Takahama:** Eu sei que tem um aqui, eh, fica num SESC,

**Natan Rodrigues De Oliveira:** Não.

**Erika Miwa Takahama:** ai meu Deus, como que chama mesmo? Que que serve café colonial também? Nossa, deixa para pescutar. Falo que é muito bom. S.

**Natan Rodrigues De Oliveira:** aqui de Jundiaí. Tem umas vaquinhas,

**Erika Miwa Takahama:** interlargos.

**Natan Rodrigues De Oliveira:** tem um uns galos para você ver uns

**Renata Dias Batista:** Delícia. Gostosinho.

**Natan Rodrigues De Oliveira:** cavalos.

**Henrique Luiz Sousa:** E aí, pessoal?

**Maicon Barbosa Fiuza:** E aí,

**Henrique Luiz Sousa:** Bo e

**Maicon Barbosa Fiuza:** Henrique?

**Natan Rodrigues De Oliveira:** E aí, Henrique?

**Henrique Luiz Sousa:** aí com fome?

**Renata Dias Batista:** Bom dia, gente.

**Henrique Luiz Sousa:** Pelo amor de Deus.

**Natan Rodrigues De Oliveira:** Eita\! Vamos logo então.

**Erika Miwa Takahama:** Já tá na hora,

**Natan Rodrigues De Oliveira:** Pera aí.

**Erika Miwa Takahama:** né?

  
  

### **00:06:33**

  

**Erika Miwa Takahama:** M.

**Natan Rodrigues De Oliveira:** Já já tá na hora.

**Henrique Luiz Sousa:** Pois é.

**Natan Rodrigues De Oliveira:** Vou vou compartilhar aqui.

**Maicon Barbosa Fiuza:** Vai, beleza. Calma aí. Eu

**Henrique Luiz Sousa:** Não, gente, não tô apressando nada não,

**Natan Rodrigues De Oliveira:** Olha, falei antes,

**Maicon Barbosa Fiuza:** puxo.

**Henrique Luiz Sousa:** tá? Só para só para comentar só,

**Natan Rodrigues De Oliveira:** mano.

**Henrique Luiz Sousa:** viu?

**Natan Rodrigues De Oliveira:** Não, mas eu também. Eu também. Agora que tu comentou, eu lembrei que eu tô com fome.

**Maicon Barbosa Fiuza:** A gente tava falando de comida ainda aí,

**Henrique Luiz Sousa:** É,

**Natan Rodrigues De Oliveira:** É.

**Maicon Barbosa Fiuza:** p\*\*\*\*.

**Natan Rodrigues De Oliveira:** Nossa.

**Henrique Luiz Sousa:** é,

**Renata Dias Batista:** falar que bom que não participou ali do comecinho que senão a fome dobrar.

**Natan Rodrigues De Oliveira:** Ó, ia ser uma tortura para

**Henrique Luiz Sousa:** meu Deus. Pior que eu eu tenho ficado de jejum de manhã,

**Natan Rodrigues De Oliveira:** ele.

**Henrique Luiz Sousa:** né? E aí as dietas doida que eu faço, aí eu vou vou ficando de jejum.

  
  

### **00:07:10**

  

**Henrique Luiz Sousa:** E os últimos dias tá tá difícil. Hora que dá 11 horas assim, o estômago já começa.

**Natan Rodrigues De Oliveira:** Boa. Vamos lá,

**Henrique Luiz Sousa:** Aj.

**Natan Rodrigues De Oliveira:** gente. Eh, eu ah, esses caras eu puxei, puxei ontem, eu acho, eh, para gerar ali algumas propostas, algumas soluções. Aí eu tô pensando em levar na terça-feira, tá? Eu acho que para hoje eu teria que rever algumas coisas e eu não eu não teria um zo para levar, tá? Eu tô dando prioridade para esse daqui que é o do SGM, que é o que a gente mais teria teria pontos ali, mas essa questão do template também já conversa um pouquinho, né? Aí eu decidi puxar também. Então, terça-feira talvez a gente converse sobre, tá? Eu levo ali algumas algumas discussões pra gente. Eh, beleza. Nesse caso da assinatura, eu queria entender com vocês, eu queria primeiro uma pergunta, né? Como é que tá a questão do das áreas interessadas responderem à gente sobre tirar o token e colocar aquela experiência onde o usuário digita informações pessoais ali, que é click e pro eles

  
  

### **00:08:23**

  

**Henrique Luiz Sousa:** Esse esse ponto tá comigo.

**Natan Rodrigues De Oliveira:** aprovaram.

**Henrique Luiz Sousa:** Eu tenho que puxar uma tradinhar primeiro se é um caminho, né, pra gente tomar aqui na na Creditas. E aí,

**Natan Rodrigues De Oliveira:** Tá,

**Henrique Luiz Sousa:** estendo um caminho, a gente puxa o alinhamento depois com quem utiliza se se faz

**Natan Rodrigues De Oliveira:** tá.

**Henrique Luiz Sousa:** sentido.

**Natan Rodrigues De Oliveira:** Alguém levantou a

**Erika Miwa Takahama:** Era eu, mas eu ia falar justamente o que o Henrique falou no final de,

**Natan Rodrigues De Oliveira:** mão.

**Erika Miwa Takahama:** acho que talvez seja interessante a gente puxar consignado também, né, para lidar com eles. Tak.

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** Uhum. E aí, só para concluir nesse tema, eh acho que a gente precisa focar um pouquinho mais em fechar aquela solução.

**Natan Rodrigues De Oliveira:** Eh

**Henrique Luiz Sousa:** E aí a a solução de eh enviar o token mesmo pro cliente, não ter que clicar em reenviar, né? E aí e e a gente tem uma trad lá com o pessoal da Clicksign. Inclusive eu acabei de pedir priorização para pra Iana e para mais alguém que tá na na trad.

**Natan Rodrigues De Oliveira:** beleza.

  
  

### **00:09:31**

  

**Natan Rodrigues De Oliveira:** É. Ô, gente, aí eu só queria puxar então um ponto para eu poder andar e conseguir fechar esse époco aqui do consignado, que é assim, essa essa parte do token, eh, a gente a gente tá com a premissa de que o problema é é necessariamente o token, né? A gente sabe que para que para autoecut isso é realmente um problema que não tá chegando lá, mas para consignado a gente tem uma outra visão, né? O token chega, só que os clientes estão assinando pelo e-mail. Eu queria entender com vocês se tudo bem a gente fazer um teste AB, só que dessa vez um pouquinho diferente. Os clientes que entrarem pela visão do componente, eles recebem, continuam recebendo um e-mail normal, mas os clientes que entrarem pela assinatura em tela, a gente não enviar o e-mail pra assinatura, a gente só enviar o token, porque aí a gente consegue também olhar para uma outra hipótese, testar uma outra hipótese, que é a confusão do cliente com relação ao e-mail da ClickSign. se ele tá clicando no e-mail de link de assinatura ou se ele realmente tá preferindo ir pela pelo e-mail e não pela tela.

  
  

### **00:10:38**

  

**Natan Rodrigues De Oliveira:** Vocês acham que é um teste válido?

**Henrique Luiz Sousa:** Acho que sim. Eh, não só um teste válido, mas eu acho que é a solução, né, para pra gente resolver isso rápido agora, né?

**Natan Rodrigues De Oliveira:** Tudo bem? Sobre a questão do RAM, eh, eu tava até analisando ali com o cloud. O cloud inclusive tá prontinho para codificar, só que aí eu eu fiquei pensando nessas alternativas e aí eu acho que o RAM ele daria informações pra gente para aonde o cliente mais ou menos está parando, né? Porque como a gente em teoria não tem erro, né? A gente não tá vendo erro ali no datadog, então acho que a gente não teria tanta preocupação com relação à renderização, erros, por aí vai. Só que pelos eventos e pelos logs também a gente já sabe onde o cliente tá parando. Então eu acho que eu queria ir mais por esse lado assim de eh não enviar o link de assinatura pelo e-mail para ver se o cliente realmente se engaja com a tela. Se ele só recebe e-mail de token, ele volta ali para interagir com a tela. Vocês acham que faz sentido? Os dois, RAM e o que eu comentei.

  
  

### **00:11:43**

  

**Natan Rodrigues De Oliveira:** Pode ser também, pode ser.

**Henrique Luiz Sousa:** Eu acho que faz sentido.

**Natan Rodrigues De Oliveira:** Pode ser. Só

**Renato Filippelli:** Acho que o run vai ajudar a gente a entender outros cenários caso aconteça alguma coisa

**Natan Rodrigues De Oliveira:** que

**Renato Filippelli:** ainda, mas sei lá, acho que vai dar mais subsídios pra gente eh avaliar pontos que a gente não tá vendo agora, sabe?

**Natan Rodrigues De Oliveira:** não. Tranquilo. Beleza.

**Henrique Luiz Sousa:** Boa.

**Natan Rodrigues De Oliveira:** Eu posso ir para manda aí que você ia falar,

**Henrique Luiz Sousa:** Não, só falei boa.

**Natan Rodrigues De Oliveira:** tá? Eu posso ir por essa solução? Eh, eu só preciso eu só preciso ver ali,

**Henrique Luiz Sousa:** Concordo.

**Natan Rodrigues De Oliveira:** garantir que o mesmo cliente que tem a decisão do segment lá no front, ele vai manter essa mesma decisão lá no back, porque a gente não envia, né? A gente não envia nenhuma informação falando que aquele cliente vai passar pela tela de assinatura. Então, talvez eu tenha que só mudar o segment pro nosso projeto de BSP

**Erika Miwa Takahama:** Eu

**Natan Rodrigues De Oliveira:** e fazer o lead for e apontar pro projeto de BSP.

  
  

### **00:12:44**

  

**Natan Rodrigues De Oliveira:** ou ao contrário, né? Mas eu acho melhor o Life apontar pro projeto PSP, porque ele já não apontava para nenhum projeto. Aí a gente mantém o contra que tá apontando pro projeto de BSP. Erica, tu ia comentar

**Erika Miwa Takahama:** ia tirar uma dúvida, na verdade. chegou a ver se no RAM a o iframe do Clicks vai aparecer, porque eu lembrei agora que a Serasa tinha esse problema. As eh os outros funcionavam, mas o da Serasa nas gravações ficava um negócio preto assim. Eu não lembro se a gente resolveu isso ou não, se era um problema nosso ou se era da Casa. Eh, mas tinha esse problema e não sei se aconteceria aqui também.

**Natan Rodrigues De Oliveira:** Não sei te responder.

**Erika Miwa Takahama:** É, também não tem nem como a gente saber, né? Porque é uma configuração provavelmente do fornecedor, né? Não sei, mas enfim, eu acho que vale o teste, mas pode ser que tenha essa possibilidade das gravações sair no negócio preto só e não mostrar o que que ele tá usando.

**Natan Rodrigues De Oliveira:** Não,

**Erika Miwa Takahama:** Não.

**Natan Rodrigues De Oliveira:** tranquilo.

  
  

### **00:13:49**

  

**Natan Rodrigues De Oliveira:** Beleza. Beleza. Não, fechou. Eu vou eu vou bolar essa solução aí. Eu vou dar mais prioridade para ela, tá? Esse é porque já tá muito tempo ligado, tal. É bom a gente resolver isso logo. Fechou, gente. Então, da minha parte é isso. Michael, manda aí, mano.

**Maicon Barbosa Fiuza:** Boa,

**Natan Rodrigues De Oliveira:** M.

**Maicon Barbosa Fiuza:** boa. Tem aqui delem pequenas evoluções, tá valido, mas na verdade ele já tá em done. Deve passar, por favor. Ele é aquele ponto que a gente comentou ontem lá que precisava de um ajuste na verificação ali da esteira antiga,

**Henrique Luiz Sousa:** Ja.

**Maicon Barbosa Fiuza:** né, para a gente travar ali nos steps, né? Então eu comecei a fazer ali o que o Renato tinha indicado, que era verificar se na lap tinha o contract. ID, né? E se quando for auto equity contract. ID, a gente não trava, né?

  
  

### **00:14:42**

  

**Maicon Barbosa Fiuza:** a gente libera ali para poder funcionar os casos ali de reestruturação. Aí ali no épico abaixo tem um que tá red to deploy. Eu vou subir ali o de Contracts. Eu testei ele separado ali também para ver se teria algum impacto. Não tem flag desligada. E o do banquinho eu pedi de novo lá agora de manhã pro pessoal dar uma revisada. Teve um, mas lá tem uma regra diferente de approves lá. Acho que precisam de dois pares e um de L lá, se eu não me engano. Diga,

**Renato Filippelli:** Ah,

**Maicon Barbosa Fiuza:** Renato.

**Renato Filippelli:** só trazendo quando a gente sobe algum evento liner consumer de evento CAFCA, a gente deve garantir que está as events estão mergeadas e as ACLs estão configuradas. Que que é a CL? É você dar permissão à aplicação para fazer o que ela tá querendo, ler ou escrever no se improd.

**Maicon Barbosa Fiuza:** Boa.

**Renato Filippelli:** Então só garantir isso porque quebra muito fácil e quando quebra estoura log.

**Maicon Barbosa Fiuza:** Uhum.

**Renato Filippelli:** É bem caótico quando acontece isso.

  
  

### **00:15:53**

  

**Maicon Barbosa Fiuza:** É, esse daí que tá R to the Pro, ele tá reaproveitando um evento antigo, então isso já tá tá de boa já ali, ele já tinha acesso, já era um uma ponte ali que existia, mas decidi que tá em stage validation, foi até o que tu deixou nos comentários lá. Aí eu já ajustei os comentários, mas se realmente eu vou precisar fazer esses processos todo aí de criar o tópico, a céda e tal.

**Renato Filippelli:** О.

**Maicon Barbosa Fiuza:** Aí do meu lado é isso,

**Natan Rodrigues De Oliveira:** Beleza,

**Maicon Barbosa Fiuza:** gente. Ч.

**Natan Rodrigues De Oliveira:** fechou. Agora vamos para Renata. E aí, R?

**Renata Dias Batista:** Eh, esse de baixo já tá, eu tô abrindo aqui os BRs,

**Natan Rodrigues De Oliveira:** Manda

**Renata Dias Batista:** a gente já consegue validar eh daqui a pouquinho depois do almoço no stage e ver se a gente consegue já liberar hoje ou, né, quanto antes essa parte. Eh, e aí à tarde alguém podia testar ali comigo para poder ter certeza que tá indo e tudo mais para sair ali um pouco do meu teste viciado ali. Não cai perto. Eh, perfeito.

  
  

### **00:16:56**

  

**Renata Dias Batista:** Al,

**Henrique Luiz Sousa:** Ô re de baixo é que é é o da notificação que ele

**Renata Dias Batista:** isso para

**Henrique Luiz Sousa:** para de mandar o o link de assinatura e vai mandar para mandar o token.

**Renata Dias Batista:** poder isso aí. Eh, precisa mexer aqui no SGM,

**Henrique Luiz Sousa:** Isso.

**Renata Dias Batista:** no Contracts e no no to kit para poder liberar essa possibilidade. Aí depois a gente mexe em autoecit para fazer essas chamadas

**Henrique Luiz Sousa:** Boa, boa. É, sugiro você já, você e o Natan já parear, que o Natan precisa disso também para, para testar lá em consignado, né?

**Renata Dias Batista:** e aí já sobe abri o teste, né? Abre e tudo mais.

**Henrique Luiz Sousa:** Boa. É, o Michael deu a sugestão de usar a cal lá da das duas para isso, mas aí como vocês preferirem. Eh, não sei se tem algum tema para refinar também, mas pode ser essa agenda.

**Natan Rodrigues De Oliveira:** Concordo. Pode ser.

**Renata Dias Batista:** Uhum.

**Henrique Luiz Sousa:** О.

**Renata Dias Batista:** Beleza.

**Natan Rodrigues De Oliveira:** Beleza, legal. Agora vamos é isso.

  
  

### **00:17:59**

  

**Natan Rodrigues De Oliveira:** Mais algum

**Renata Dias Batista:** Isso. Eh, a de cima ali,

**Natan Rodrigues De Oliveira:** ponto?

**Renata Dias Batista:** né, com relação ao topo e tudo mais, o povo começou a responder ali agora da Click Sign. Então, tá aguardando ali.

**Natan Rodrigues De Oliveira:** Tá fechou.

**Henrique Luiz Sousa:** É, inclusive o Paulo sugeriu da gente marcar uma agenda para explorar ali o caminho. Eh, eu entendo que se esse teste funcionar, não sei se tem mais tem mais algum ponto para ver, né? Enfim, eh, vale avaliar se se tem mais algum ponto que eles podem contribuir com a gente e a gente já puxou uma agenda, qualquer coisa. M.

**Natan Rodrigues De Oliveira:** Tranquilo. Ô Renato, você tem algum ponto para trazer?

**Renato Filippelli:** Nop.

**Natan Rodrigues De Oliveira:** Beleza, gente. Bardo, temos póstile.

**Renato Filippelli:** Sim,

**Natan Rodrigues De Oliveira:** Manda aí.

**Renato Filippelli:** ao vivo e a cores. Um run de widget assinatura em tela de autoepit. Acho que é isso que você tinha comentado, Erica.

**Erika Miwa Takahama:** É exato. Mas esse é o assinatura em tela.

  
  

### **00:19:12**

  

**Natan Rodrigues De Oliveira:** Ah,

**Erika Miwa Takahama:** Então,

**Renato Filippelli:** Eh, é

**Erika Miwa Takahama:** é,

**Renato Filippelli:** então

**Erika Miwa Takahama:** então a clicai não deixa a gente visualizar o wifi frame. É a mesma coisa que colou. Acho que com

**Renato Filippelli:** o o ponto é que não aparece nenhuma tela. Nossa,

**Erika Miwa Takahama:** cero.

**Renato Filippelli:** na verdade. Eh, que que eu quero dizer?

**Natan Rodrigues De Oliveira:** Nem aquela primeira não.

**Renato Filippelli:** É,

**Natan Rodrigues De Oliveira:** A a e não,

**Renato Filippelli:** é isso que eu não é,

**Natan Rodrigues De Oliveira:** mas e esse esse load aí não é nosso não.

**Renato Filippelli:** mas tem uma mensagem antes, né?

**Erika Miwa Takahama:** É a de revisão.

**Natan Rodrigues De Oliveira:** Tem tem aquela telinha.

**Erika Miwa Takahama:** Mas esse daí já tá com a revisão nova.

**Renato Filippelli:** Mas tem ainda mesmo assim tem.

**Natan Rodrigues De Oliveira:** Não, mas tem uma telinha.

**Renato Filippelli:** Hã,

**Natan Rodrigues De Oliveira:** Tem uma telinha mesmo.

**Erika Miwa Takahama:** Ah, a de orientação, né? É verdade.

**Natan Rodrigues De Oliveira:** Isso.

**Renato Filippelli:** esse é um caso.

  
  

### **00:20:08**

  

**Renato Filippelli:** Vamos ver outro aqui que que o Cláudio trouxe pra

**Natan Rodrigues De Oliveira:** Ah, legal.

**Renato Filippelli:** gente.

**Natan Rodrigues De Oliveira:** Вот

**Renato Filippelli:** Talvez a gente precise fazer alguma um ajuste, será? Eu não não sei o que que se tem alguma permissão, alguma coisa no run. A gente precisa dizer que dá para mostrar mais coisa ou não, sabe? Fato eu não conheço revisão da proposta, né? Então, se tá na revisão da proposta, que é a nova tela que saiu de contracts e veio paraa jornada, ele vai entrar no widget.

**Natan Rodrigues De Oliveira:** Aham. Ficou bonita essa tela aí,

**Henrique Luiz Sousa:** aquele aquele caso que

**Natan Rodrigues De Oliveira:** hein?

**Renato Filippelli:** Confesso que eu gostei mais agora do que eu

**Henrique Luiz Sousa:** ficou aquele caso

**Renato Filippelli:** testando. Desculpem,

**Henrique Luiz Sousa:** que a tela ficou cinza,

**Renato Filippelli:** Henrique.

**Henrique Luiz Sousa:** ele concluiu a assinatura. Ah, boa.

**Renato Filippelli:** Concluiu.

**Maicon Barbosa Fiuza:** Crente realmente

**Natan Rodrigues De Oliveira:** Mas ele concluiu pelo Você sabe se ele concluiu

**Renato Filippelli:** Oi.

**Maicon Barbosa Fiuza:** tá

  
  

### **00:21:23**

  

**Renato Filippelli:** Pelo que entendi, sim,

**Natan Rodrigues De Oliveira:** pelo?

**Renato Filippelli:** porque foi até a hub depois e apareceu o dinheiro vai cair em conta, sabe?

**Natan Rodrigues De Oliveira:** Ah, tá

**Renato Filippelli:** Olha, tem até débitos aqui,

**Natan Rodrigues De Oliveira:** legal.

**Maicon Barbosa Fiuza:** massa.

**Erika Miwa Takahama:** Eita, tá quebrado,

**Renato Filippelli:** cara.

**Erika Miwa Takahama:** hein?

**Natan Rodrigues De Oliveira:** Volta, volta.

**Erika Miwa Takahama:** Já tira um print aí. Ah, tá puxando coisa errada ali.

**Renato Filippelli:** Olha,

**Maicon Barbosa Fiuza:** realmente revisou a proposta, néicho.

**Erika Miwa Takahama:** Pois é.

**Natan Rodrigues De Oliveira:** diferente de mim.

**Renato Filippelli:** um P weekend,

**Natan Rodrigues De Oliveira:** Eu não viu nada.

**Renato Filippelli:** uma perua. Brincadeira, gente. É que eu gosto de carro velho.

**Natan Rodrigues De Oliveira:** A gente sabe,

**Renato Filippelli:** Esse é um carro velho.

**Natan Rodrigues De Oliveira:** a gente sabe. Aí, ó.

**Renato Filippelli:** Ah, esse mostrou.

**Renata Dias Batista:** Agora é, agora foi estranho. Um aí, outro.

**Henrique Luiz Sousa:** Yeah.

**Maicon Barbosa Fiuza:** Só falta aparecer o ID agora também.

  
  

### **00:22:13**

  

**Henrique Luiz Sousa:** Você

**Natan Rodrigues De Oliveira:** Será? Bora, meu filho.

**Renato Filippelli:** É,

**Maicon Barbosa Fiuza:** Ele l tudo mesmo.

**Renato Filippelli:** vai acelera aí, cara.

**Natan Rodrigues De Oliveira:** Bora.

**Renato Filippelli:** Demora.

**Henrique Luiz Sousa:** gosta de carro velho, Renato? É você que tem uma areia?

**Renato Filippelli:** Sou pão é

**Natan Rodrigues De Oliveira:** Fit maré sapão,

**Henrique Luiz Sousa:** Ah.

**Natan Rodrigues De Oliveira:** né?

**Renato Filippelli:** um golf.

**Natan Rodrigues De Oliveira:** Ah, é verdade, pô.

**Henrique Luiz Sousa:** E que que você pode dizer sobre as reclamações da galera do Mareia? É, é real ou não?

**Renato Filippelli:** verídico.

**Henrique Luiz Sousa:** É verídico?

**Renato Filippelli:** É, acho que não,

**Erika Miwa Takahama:** Não mostra.

**Renato Filippelli:** de fato não não mostra.

**Henrique Luiz Sousa:** Não vai mostrar no frame, né?

**Renata Dias Batista:** Então, talvez teria essa questão para olhar com o povo lá da Clexine e a questão da gente conseguir mandar o lembrete depois, né, que a gente ficou o lembrete não, né, o É, ou tentar mandar o lembrete antes, porque a gente só consegue mandar então no outro dia.

  
  

### **00:23:23**

  

**Renata Dias Batista:** ou a questão do é de como que fica essa parte, né? Se a gente que a ideia era fazer os dois, né? Era enviar o o link de assinatura no mesmo dia, né? Caso a pessoa não assinasse, alguma coisa assim, né?

**Natan Rodrigues De Oliveira:** Nosso ID todo ele capta só não o airframe.

**Renato Filippelli:** É, dá pra gente, eu acho válido ainda ter o run, tá? A gente só não tá vendo o documento, né, de fato, mas as telas antes e depois a gente tá conseguindo capturar. Então a só não tá vendo o contrato do cliente. Acho que não seria um problema, na verdade, que até é dado sensível, né, pra gente não sei lá, só não dá para ver a experiência do do cara na jornada da Click Sign. E eu acho que falando de ferramenta, é isso mesmo. Não pode adentrar tanto. Acho que é um bloqueio.

**Henrique Luiz Sousa:** É,

**Erika Miwa Takahama:** É, mas eu ainda acho válido assim,

**Henrique Luiz Sousa:** eu pedi pro Cláudio.

**Erika Miwa Takahama:** perdão. Ne.

**Henrique Luiz Sousa:** Eu pedi pro Cláudio fazer uma análise rápida da documentação do da do Data Dog era

  
  

### **00:24:33**

  

**Renato Filippelli:** Hum.

**Henrique Luiz Sousa:** e aí ele retornou que tem limitações. Iframe, vídeo, áudio e canvas não renderizam no replay, aparecem como brancos ou vazios.

**Natan Rodrigues De Oliveira:** Então,

**Henrique Luiz Sousa:** Então,

**Natan Rodrigues De Oliveira:** mas aí aí, mas assim, eh, vocês acham válido mesmo? Porque consignado, tem um volume muito alto e a gente sabe quais os clientes que estão chegando lá na eh nessa última tela, por exemplo.

**Renato Filippelli:** Cara, eu acho válido deixar parametrizado. Se a gente quiser ligar, eu uso desligar, sabe? Mas eu acho que se a gente precisar ligar,

**Natan Rodrigues De Oliveira:** Sim.

**Renato Filippelli:** a gente tem que conseguir

**Natan Rodrigues De Oliveira:** Não, beleza,

**Renato Filippelli:** ligar.

**Natan Rodrigues De Oliveira:** beleza. É, eu eu vi essa questão também, Henrique, com Mateus Alcova de criar só dentro do nosso widget,

**Henrique Luiz Sousa:** Угуm.

**Natan Rodrigues De Oliveira:** mas ele falou que seria um baita de um trabalho, a gente teria que criar a service lá no datad, fazer várias configurações. E aí meio que quebra também essa essa proposta de que o WI vai ser orquestrado e usado com as ferramentas do próprio Leadform Color, sabe?

  
  

### **00:25:46**

  

**Henrique Luiz Sousa:** Uhum. Mas aí no no work around ele disse que deveria instrumentar dentro do

**Natan Rodrigues De Oliveira:** Mas

**Henrique Luiz Sousa:** iframe aí talvez tenha que ser dentro do do lado do da click sign, né?

**Natan Rodrigues De Oliveira:** é, também acho,

**Henrique Luiz Sousa:** É

**Natan Rodrigues De Oliveira:** também acho. Beleza, fechou. Eu vou eu vou implementar então o RAM aqui e aí eu sento com a Renata ali pra gente ver como é que eu posso

**Henrique Luiz Sousa:** boa.

**Natan Rodrigues De Oliveira:** aproveitar da solução dela para implementar essa parte de benefícios, tá? Porque pro pro meu caso específico não são todos os clientes. Eu tenho que escolher ali qual cliente vai pro e-mail e ou sem e-mail.

**Henrique Luiz Sousa:** Essa, eu acho que essa essa esse caminho precisa tá na do nosso no nosso componente,

**Natan Rodrigues De Oliveira:** Beleza?

**Henrique Luiz Sousa:** né, do nosso lado, porque a gente pode ter casos também que não tem assinatura em tela,

**Natan Rodrigues De Oliveira:** Estamos assim.

**Henrique Luiz Sousa:** né, e a gente tem que estar preparado para lidar

**Natan Rodrigues De Oliveira:** Eh, você diz de auto equity

**Henrique Luiz Sousa:** no componente mesmo,

**Natan Rodrigues De Oliveira:** ou

**Henrique Luiz Sousa:** né?

**Renato Filippelli:** Qual que foi a questão?

  
  

### **00:26:53**

  

**Natan Rodrigues De Oliveira:** não, eu não entendi.

**Henrique Luiz Sousa:** É, não,

**Renato Filippelli:** Desculpa.

**Henrique Luiz Sousa:** eu disse que o nosso componente precisa lidar com casos onde não tem assinatura em tela também, né? Por mais que a gente adicionou isso agora na na experiência de autoecut, a gente pode ter algum outro case que precisa de de assinatura e não usa essa essa parte de de assinatura em tela. E aí a gente tem que saber lidar com o envio do link ali também.

**Natan Rodrigues De Oliveira:** Ah, auto equity, né? Entendi.

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** Faz

**Renato Filippelli:** Acho que qualquer produto, né? na verdade,

**Henrique Luiz Sousa:** É qual é agnóstico,

**Natan Rodrigues De Oliveira:** sentido.

**Henrique Luiz Sousa:** né? Quem quem utilizar o nosso componente

**Renato Filippelli:** como

**Renata Dias Batista:** É, o teste AB, então, ficaria com a gente, né? Com componente, por exemplo,

**Natan Rodrigues De Oliveira:** Beleza.

**Renata Dias Batista:** seria isso?

**Henrique Luiz Sousa:** se for possível. Sim.

**Renata Dias Batista:** Tá, entendi. Beleza.

**Renato Filippelli:** fechou.

**Natan Rodrigues De Oliveira:** Fechou.

**Henrique Luiz Sousa:** Fechou.

**Natan Rodrigues De Oliveira:** Valeu, gente.

**Renato Filippelli:** Vamos.

**Renata Dias Batista:** Valeu. Até mais.

**Erika Miwa Takahama:** Valeu, pessoal.

**Renata Dias Batista:** M.

**Maicon Barbosa Fiuza:** Valeu,

  
  

### **A transcrição foi encerrada após 00:27:57**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr