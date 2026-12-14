# **ð Observações**  

 ago. 19, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MTlUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?usp=drive_web&tab=t.whu80o28jyc8) 

  
  

### **Resumo**

Reunião abordou atualizações de sistemas e alinhamento de integrações entre Contracts, LAP e Banquinho para otimizar processos.  
  
**Status de sistemas e integrações**  
Atualizações em sistemas como Gord e Contracts foram revisadas, incluindo correções em fluxos de dados e lançamentos de funcionalidades com monitoramento de volumetria. O uso de endpoints de backend foi validado como prática padrão para validação de fluxos.  
  
**Estratégia de desacoplamento e arquitetura**  
Definiu-se a necessidade de iniciar um estudo para o desacoplamento de Contracts e Banquinho. Foi acordado o uso de LAP como fonte de dados padrão, integrando múltiplos documentos via envelope para assinaturas.  
  
**Correção de dados e auditoria**  
Foi identificado e endereçado um problema de falta de registros de contratos de consignado no Banquinho. O time implementou ajustes no backoffice para permitir a recuperação de dados históricos.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Preparar Documento Implementação: Elaborar o documento de sugestão para a implementação da tarefa e submetê-lo para análise da equipe.
  - \[Natan Rodrigues De Oliveira\] Corrigir Contracts e Aumentar Tráfego: Subir o fix para corrigir a sobrescrita de ID nos contratos e elevar a volumetria da release para 25 por cento após o almoço.
  - \[Guilherme Malinski\] Proposta Home: Finalizar o mapeamento da proposta para contratos de Home e agendar uma reunião de alto nível com o time para apresentação da solução.
  - \[Natan Rodrigues De Oliveira\] Estudar Desacoplamento: Realizar um estudo técnico para desenhar uma solução de desacoplamento entre contracts e o banquinho.
  - \[Renato Filippelli\] Fix Acesso Contratos: Finalizar a subida do fix no backoffice para permitir que qualquer usuário autorizado acesse os contratos da proposta.

  
  

### **Detalhes**

  - **Mapeamento no sistema Gord**: Maicon Barbosa Fiuza e Renato Filippelli discutiram a situação de um mapeamento no sistema "Gord", com Maicon confirmando que a tarefa já foi realizada e classificada como débito técnico ([00:00:09](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.ww48wl3iz72y)).
  - **Atualização de atividades de Maicon Barbosa Fiuza**: Maicon informou que seu código relacionado a "assets" está em revisão (code review), com a necessidade de aprovação de Marcelo e do time de EL ([00:03:16](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.5oq1xftl3k3w)). Além disso, o time aguarda a liberação de acessos de IP para Rafael, enquanto Maicon prepara um documento de implementação para a tarefa "Winner SCE", utilizando como referência um modelo anterior aprovado por Ivan ([00:04:47](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.584u8mftxr2f)).
  - **Correção em Contracts por Natan Rodrigues de Oliveira**: Natan identificou e está corrigindo um erro em "Contracts" onde o identificador de CTC estava sendo sobrescrito, causando perda de informações no funil de dados. Natan planeja realizar o ajuste, observando que o impacto para o produto consignado é baixo, e propõe o uso de um script para recuperar o rastreio dos contratos a partir dos logs ([00:05:52](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.voomwjw0wrwc)).
  - **Lançamento de funcionalidade e volumetria**: Natan informou que uma nova funcionalidade foi liberada com 10% de exposição e planeja aumentar para 25% após o almoço para monitorar o comportamento do sistema. Também foi comunicada a atualização ao time de benefícios ([00:06:59](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.b6c6of1txm9b)).
  - **Atualização de Renata Dias Batista e validação de fluxo**: Renata realizou ajustes em seu "Pull Request" após receber comentários de Mateus Alcova ([00:06:59](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.b6c6of1txm9b)). Sobre o lançamento da orquestração, Renata confirmou que a validação em ambiente de "staging" é importante para verificar o fluxo completo das chamadas, e segue ajustando a comunicação com o time ([00:08:09](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.x2bjokp90nqi)).
  - **Uso do LAP Step Editor**: Henrique Luiz Sousa questionou a equipe sobre o uso do editor de etapas do "LAP". Os participantes esclareceram que utilizam pontos de extremidade (endpoints) de "backend" para gerenciar e testar os fluxos, com Renato Filippelli reforçando o uso de requisições diretas (post) para validações sem depender da interface ([00:09:27](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.wse2g7bcbd4w)).
  - **Estudo sobre o desacoplamento de Contracts e Banquinho**: Henrique sugeriu iniciar um estudo para desacoplar a relação entre "Contracts" e "Banquinho", visando eliminar contextos indesejados, como a "CCB mãe", que estão vazando para o sistema de contratos ([00:11:54](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.12upnmbdcr0k)). Natan e Renato concordaram com a necessidade de revisar essas responsabilidades, especialmente considerando as discussões da versão 2 do produto ([00:13:26](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.ya4l4t8yopne)).
  - **Estratégia para geração de documentos em Home**: Guilherme Malinski levantou uma dúvida técnica sobre a responsabilidade de "Contracts" na emissão de documentos para o produto "Home", como a tabela de amortização e ficha de cliente ([00:14:23](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.3w03xyxbwqdq)). Natan explicou que, embora o conteúdo seja gerado pela unidade de negócio, "Contracts" pode processar esses documentos em um único envelope para assinatura, desde que sejam formatados como templates ou PDFs integrados ([00:15:51](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.md7tjiyn8d8x)) ([00:20:37](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.r3sepsj5zhwp)).
  - **Planejamento da integração de documentos**: Guilherme e o time discutiram a melhor forma de incluir múltiplos documentos no envelope de assinatura ([00:18:26](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.rc9xy9utugse)). Ficou alinhado que a integração via "LAP" é o padrão ideal, mas, visando entregas de curto prazo, a equipe cogita aceitar parâmetros via API caso os documentos ainda não estejam mapeados na "LAP", permitindo o avanço enquanto a estrutura de "Home" se adequa aos padrões da empresa ([00:21:32](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.834gk58ac901)) ([00:25:08](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.kab958u3rqb7)).
  - **Esclarecimentos sobre a arquitetura LAP**: Renato e Guilherme alinharam o entendimento sobre a "LAP", esclarecendo que o sistema funciona como uma carteira que agrega subrecursos como "person", "pricing" e "asset", servindo como a fonte de dados padrão para as operações ([00:23:22](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.5lltkqevsk8c)).
  - **Auditoria de contratos de consignado**: Renato relatou um problema apontado por Leandro (Zaka) sobre a falta de alguns contratos de consignado no "Banquinho". Renato está subindo um ajuste no "backoffice" para permitir a recuperação desses dados ([00:28:23](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.1chx7yd5ff2c)). Foi esclarecido que existe uma lacuna de registros desde o lançamento do produto devido a um ajuste não retroativo feito anteriormente, quando o sistema passou a enviar apenas um tipo de contrato para o destino ([00:29:19](https://docs.google.com/document/d/168CxiBBSgQa0_173nrFtKpdHzS80bb9FKNz5phQ01vE/edit?ouid=108913238464406425154#heading=h.8v90p277md8d)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=jXGXCZMR56J9SqolfzYMDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 19, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:09**

  

**Maicon Barbosa Fiuza:** M.

**Renato Filippelli:** Hallo

**Maicon Barbosa Fiuza:** Ho.

**Renato Filippelli:** Oh.

**Maicon Barbosa Fiuza:** Ah, Renato, tu vi que tu comentou aqui do mapear no Gord. Acho que eu mapei já, mano. Deixa eu dar uma olhada aqui.

**Renato Filippelli:** Não, beleza. Mas pra gente não perder o

**Maicon Barbosa Fiuza:** Ah, boa. Ah, então suave.

**Renato Filippelli:** trap.

**Maicon Barbosa Fiuza:** Eu deixei no pequenas evoluções,

**Renato Filippelli:** Boa. Ele aparece como R to alguma coisa ou tem que caçar lá dentro?

**Maicon Barbosa Fiuza:** tá no tio Du. Aí eu deixei como débito técnico. É nós.

**Natan Rodrigues De Oliveira:** E aí,

**Renato Filippelli:** B

**Natan Rodrigues De Oliveira:** gente?

**Renata Dias Batista:** Bom dia,

**Natan Rodrigues De Oliveira:** Bom dia,

**Renata Dias Batista:** Ja.

**Renato Filippelli:** Bom dia,

**Maicon Barbosa Fiuza:** Bom dia,

**Natan Rodrigues De Oliveira:** M.

**Maicon Barbosa Fiuza:** Ja.

**Henrique Luiz Sousa:** Buenos

**Natan Rodrigues De Oliveira:** Buenos

**Maicon Barbosa Fiuza:** Isso.

**Henrique Luiz Sousa:** días.

**Maicon Barbosa Fiuza:** Sì.

  
  

### **00:03:16**

  

**Renato Filippelli:** Yeah.

**Henrique Luiz Sousa:** Vamos. Começando dele, galera.

**Natan Rodrigues De Oliveira:** Bora. Eh, ontem eu compartilhei. Alguém quer compartilhar?

**Maicon Barbosa Fiuza:** Já fui eu ontem,

**Natan Rodrigues De Oliveira:** Vixe.

**Maicon Barbosa Fiuza:** hein?

**Natan Rodrigues De Oliveira:** Manda aí,

**Henrique Luiz Sousa:** Deixa comigo hoje.

**Natan Rodrigues De Oliveira:** Renato.

**Henrique Luiz Sousa:** É,

**Natan Rodrigues De Oliveira:** Ah,

**Henrique Luiz Sousa:** deixa

**Natan Rodrigues De Oliveira:** manda aí, Henrique. Olha, Renato se safou.

**Henrique Luiz Sousa:** comigo.

**Maicon Barbosa Fiuza:** Ah,

**Renato Filippelli:** Uma hora conta

**Maicon Barbosa Fiuza:** na hora.

**Renato Filippelli:** chega.

**Henrique Luiz Sousa:** Ai, ai. Bom, vamos lá. É, pode deixar até aberto aqui, né? Vamos começar então com o nosso amigo Maicon.

**Maicon Barbosa Fiuza:** Boa, boa, boa. O que tá em code review ali, o do asset, eu vi que o Zageto já aprovou. Eu vou pedir review lá de novo porque precisa de um review de el lá. Aí vou pedir pro Marcelo provar isso também.

  
  

### **00:04:47**

  

**Maicon Barbosa Fiuza:** Aí dá para subir. Já foi testado com flag, sem com flag ligada, desligada, tudo certo.

**Henrique Luiz Sousa:** Beleza.

**Maicon Barbosa Fiuza:** Aí o de cima eu mandei as questões que a gente pegou ontem pro Rafael. Aí ele falou que ainda não tinha conseguido o acesso lá para para ver a questão

**Henrique Luiz Sousa:** за

**Maicon Barbosa Fiuza:** dos IPs, né? Aí ele solicitou novamente, aí ele falou que vai, a gente vai conversando pela trade. Tirando isso, eu também tô preparando um documento parecido com o que eu fiz com a tesque de baixo do winner sce. Eu preparei um documento, aí depois eu mandei lá pro Ivan na época, né, no banquinho. Aí ele pediu pro time dar uma analisada, eles devolveram e a gente poôde tocar o a tesque, né? Aí eu vou deixar esse documento preparado ali da sugestão da implementação.

**Henrique Luiz Sousa:** Boa.

**Maicon Barbosa Fiuza:** E do meu lado é isto.

**Henrique Luiz Sousa:** Beleza, Natã.

**Natan Rodrigues De Oliveira:** Eu eh, bom, gente, as coisas subiram,

**Henrique Luiz Sousa:** Что?

  
  

### **00:05:52**

  

**Natan Rodrigues De Oliveira:** tá? Eu só tô com PR aberto por um último fix que eu identifiquei, identifiquei no contracts com a ajuda do Renato,

**Henrique Luiz Sousa:** Ja.

**Natan Rodrigues De Oliveira:** eh, a gente tava sobrescrevendo um CTC ID e aí, por exemplo,

**Guilherme Malinski:** Yeah.

**Natan Rodrigues De Oliveira:** lá pelos pelo pelo funil, né, aquele dashboard que eu montei, a gente tinha um registro dos CTCs. Eh, e aí na hora que o cliente assinava, aquele ID era sobrescrito, a gente perdia informação. Mas tem um outro log ali que a gente conseguia bater as informações certinho pelo número do contrato. Eh, eu vou subir já já esse fix. Aí isso vai parar de acontecer em produção, tá bom? Para os contratos que foram registrados ontem e hoje, que já passaram ali pela experiência, a gente pode fazer um script tesque só para ataxar o CTC que foi registrado pelos logs, pra gente não perder aí eh as informações, o registro, o rastreio. Mas isso não tem um impacto tão grande assim, porque consignado não usa o CTC para nada, ele só busca ali em tempo de memória mesmo para chamar a tela de assinatura. Então o impacto é é baixo, beleza?

  
  

### **00:06:59**

  

**Natan Rodrigues De Oliveira:** Alto não passa por esse fluxo.

**Henrique Luiz Sousa:** Eh,

**Natan Rodrigues De Oliveira:** É isso a minha parte.

**Henrique Luiz Sousa:** foi religado hoje.

**Natan Rodrigues De Oliveira:** Sim, eu liguei hoje às 10 da manhã, tá? Para 10%.

**Henrique Luiz Sousa:** tá em 10. Ah,

**Natan Rodrigues De Oliveira:** 10%. Aí assim, se não acontecer muita coisa, eu não tô vendo acontecer nada para além desse bug.

**Henrique Luiz Sousa:** beleza.

**Natan Rodrigues De Oliveira:** Eh, eu já penso hoje mesmo à tarde ali depois do almoço, aumentar para 25%, só pra gente aumentar a volumetria. Se tiver algum problema, a gente capta o quanto antes, tá? E e só mais um ponto, eu mandei ali no nosso canal Prodadtec eh a tradu isso com pessoal de

**Henrique Luiz Sousa:** Beleza.

**Natan Rodrigues De Oliveira:** benefício benefícios lá no canal público deles, tá? É isso.

**Henrique Luiz Sousa:** Maravilha, Renata.

**Renata Dias Batista:** Eh, o Mateus Alcova deixou mais um comentário lá no meu PR e aí eu corrigi, usei ele agora não, era só para tirar lá os comentários. Aí eu corrigi, tirei os centários e mandei para ele dar uma olhadinha.

  
  

### **00:08:09**

  

**Renata Dias Batista:** Eh, e aí é isso. Tô conversando ali com o Renato, mas tá tá dando uns ruídos ali na comunicação e a gente vai conversar direitinho. M.

**Henrique Luiz Sousa:** Beleza, beleza. É, com o release que que foi feito agora, que foi feito hoje do do lado de orquestração, já facilita alguma coisa do nosso lado ou a gente ainda depende da tela de edição de proposta para fechar as nossas validações?

**Renata Dias Batista:** Eu vi que tinha que validar lá em stage ainda, né? ou ou ligar em stage, alguma coisa assim, para ver se tá funcionando tudo junto, o conjunto todo.

**Henrique Luiz Sousa:** Uhum. Tá. Tá. Mas é isso. Isso permite então que a gente valide mais alguma coisa ou

**Renata Dias Batista:** Sim.

**Henrique Luiz Sousa:** não?

**Renata Dias Batista:** Aí ajuda a validar o fluxo todo para ver se os estão sendo chamados, se tá acontecendo a mesma o que deveria acontecer quando eles são chamados.

**Henrique Luiz Sousa:** Ah, beleza.

**Renato Filippelli:** Так.

**Henrique Luiz Sousa:** E outro ponto, ô re, o, deixa eu ver se eu acho aqui. Bom, depois eu te mando assim, que eu não achei, eu ia falar, eu tinha anotado e perdido.

  
  

### **00:09:27**

  

**Henrique Luiz Sousa:** É com relação a a um ao, a edição de LAAP e possibilidade de pulando etapas. Você você já tá usando ele, você sabe, não sei se você tem contexto

**Renata Dias Batista:** Ah,

**Henrique Luiz Sousa:** disso.

**Renata Dias Batista:** o teste que eu uso aqui é um end point que já faz isso, mas eh não sei do que está falando especificamente.

**Henrique Luiz Sousa:** Tá, tá bom. Eu vou achar depois aqui o o documento que eu te mando, mas tem uma telinha que você consegue ir marcando como completa as steps e depois abrir o hub direto na no status que você quer.

**Renata Dias Batista:** Ah, backofs, né?

**Henrique Luiz Sousa:** Isso.

**Renata Dias Batista:** Esse eu já tô usando já

**Henrique Luiz Sousa:** Ah, então beleza. Então beleza. Eh,

**Renata Dias Batista:** também.

**Henrique Luiz Sousa:** eu vi ele comentando ontem na daily lá de trust, aí eu quis perguntar aqui também se se você já tava usando. Mas então,

**Renata Dias Batista:** Tá sim.

**Henrique Luiz Sousa:** beleza. Boa, Renato.

**Renato Filippelli:** Boa, eu tô validando a parte do back end. Aí eu tô conversando com a regra de um comportamento que o widget tá mostrando ali. Eh, então a gente tá fazendo umas correções staging e a ideia eh quando eu tô fazendo as etapas na mão, né, eu tô pulando o que o orquestrador tá fazendo, mas a gente consegue testar o fluxo.

  
  

### **00:10:48**

  

**Renato Filippelli:** É isso que eu tô executando com a R agora.

**Henrique Luiz Sousa:** O Beleza. É o lápis,

**Renato Filippelli:** Eu

**Henrique Luiz Sousa:** o que eu tava comentando aqui agora, era o Lápis Step Editor. Então,

**Renato Filippelli:** uso post na step mesmo.

**Henrique Luiz Sousa:** beleza.

**Renato Filippelli:** Eu sou mais

**Henrique Luiz Sousa:** Uausa o post.

**Renato Filippelli:** raiz.

**Natan Rodrigues De Oliveira:** Eu também

**Renata Dias Batista:** É, aqui também uso

**Natan Rodrigues De Oliveira:** prefiro.

**Renata Dias Batista:** És

**Henrique Luiz Sousa:** Boa. Bom, beleza. Eh, alguém tem algum pst dele?

**Natan Rodrigues De Oliveira:** Eu só só antes de de voz dele em si, eu queria ver contigo, Henrique e Guilherme, se tem alguma coisa que eu posso ajudar. Eh, acho que Renata já tá nos finalmentes, o Maicon também, né, com a questão da alteração do endereço. A gente tem a spike aberta do Michael. E aí, assim, a questão do consignado, eu já tô, eu só tô acompanhando mesmo, assim, acho que não vai ter muito mais atuação. Tem alguma coisa que eu poderia fazer, ajudar o pessoal ou adiantar, alguma coisa que vocês estão planejando trazer pro time?

  
  

### **00:11:54**

  

**Guilherme Malinski:** Mano, eh, eu ainda tô finalizando o mapeamento de home lá. das etapas de home. Eu tenho só dúvida mesmo, sabe, de como que a gente Mas enfim, acho que isso daí é outra agenda que eu vou puxar, mas acho que não, cara.

**Natan Rodrigues De Oliveira:** Beleza. Então eu vou aproveitar essa sugestão do Renato para fazer perna e fechar os temas. Tranquilo? É isso, gente.

**Henrique Luiz Sousa:** Boa. É, depois a gente tem, a gente pode olhar ali pra questão do acoplamento, né, que a gente tem contracts com o banquinho. Eh, a gente pode começar a olhar também para isso, pensar num spike aí em uma proposta de solução para ir

**Renato Filippelli:** f\*\*\*.

**Henrique Luiz Sousa:** eliminando, né? Eu entendo que parte disso a gente já tá cobrindo no nessa migração, né, SCD, fintec, mas acho eh a hora que você ficar livre, Natã, acho que vale e iniciar esse estudo também e a gente começar a desenhar um um uma solução onde a gente desacople e até considere ali rever algum fluxo, alguma coisa que tá dentro do nosso contexto.

**Renato Filippelli:** A

**Henrique Luiz Sousa:** O contexto CCB mãe acabou vazando para contracts onde não deveria.

  
  

### **00:13:26**

  

**Henrique Luiz Sousa:** Como assim,

**Renato Filippelli:** gente entendeu que deveria ficar em

**Henrique Luiz Sousa:** ô Renato? Hum.

**Renato Filippelli:** Lowan?

**Natan Rodrigues De Oliveira:** А

**Henrique Luiz Sousa:** A CCB, a questão de CCB mãe.

**Natan Rodrigues De Oliveira:** Да.

**Renato Filippelli:** Uhum.

**Henrique Luiz Sousa:** Hum,

**Renato Filippelli:** Mas é mais, cara, mais pensar mais alto nível,

**Henrique Luiz Sousa:** entendi.

**Renato Filippelli:** sabe? E aí, não sei nem se é isso que você tá trazendo de de acoplamento, mas seria um dos entregáveis, talvez a gente rever mais alto nível ainda antes de chegar

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** num só comentando, não tem nada mapeado pra gente fazer,

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** só uma troca que eu tive com o Edu Costa em alguma das agendas que a gente participou,

**Henrique Luiz Sousa:** É, entendi.

**Renato Filippelli:** acho que foi CCB mãe ali,

**Natan Rodrigues De Oliveira:** Assim,

**Renato Filippelli:** não sei, não lembro agora. Mas só colocando a puguinha na orelha orelha de vocês também.

**Natan Rodrigues De Oliveira:** depois dessas não faz total sentido. Eh, principalmente depois dessas discussões que a gente tá tendo aí com V2, eh, tem muita coisa que a gente é responsável, mas eu acho que a gente não deveria ser responsável, né?

  
  

### **00:14:23**

  

**Natan Rodrigues De Oliveira:** Mas acho que faz sentido, sim. O Gui tá com a mão levantada.

**Guilherme Malinski:** Não, de boa. Eu tô com uma dúvida, mano. Eh, eu tinha até te perguntado na Slack ontem,

**Natan Rodrigues De Oliveira:** Perdão.

**Guilherme Malinski:** mas eu ainda tô com dúvida. Lá em home eles emitem vários vários documentos que eles vão fazer parte do envelope além do contrato, que é o que vai ser preenchido a minuta, lá as variáveis da minuta e o cliente vai assinar. Então, lá em home tem o contrato, lá eles têm a tabela de amortização que eles chamam E a ficha do cliente, a ficha nada mais é do que, sei lá, uma auditoria lá de tudo que aconteceu, as informações do cliente, enfim, tudo isso. A tabela de amortização é uma tabela com base no cálculo daquele cliente de crédito, tipo, resumindo muito. E esses três documentos, eles precisam ser assinados, os três. Eu tinha te perguntado até onde contracts eh não sei, não, não consigo falar essa dúvida, né? A gente só emitiria o envelope e o contrato e o resto dos documentos eles continuariam emitindo, a gente puxaria. Tipo, eu não consigo explicar isso que que eu quero perguntar, cara, mas você falou que a responsabilidade de todos os documentos do envelope é de contracts, né?

  
  

### **00:15:51**

  

**Guilherme Malinski:** você tinha comentado. Só que lá eles emitem uns documentos por muitas plataformas diferentes lá, uns documentos lá que precisa assinar também. Aí eu não sei o que que precisa ser de contrax, sei o que não precisa, sabe? Aí eu aí eu tô te perguntando porque consignado eu sei que tem dois ou três documentos lá que sempre participam do envelope,

**Natan Rodrigues De Oliveira:** Sim.

**Guilherme Malinski:** né? Hoje a gente que gera todos esses documentos de consignado

**Natan Rodrigues De Oliveira:** Aham.

**Guilherme Malinski:** também,

**Natan Rodrigues De Oliveira:** Assim, ó. Vamos lá. O conteúdo é gerado pela BU, né?

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** Aí a BU pode ou não colocar algumas variáveis pra gente preencher de acordo com o que a gente tem no banco de dados de contracts, né?

**Guilherme Malinski:** Tá a partir da minuta, certo?

**Natan Rodrigues De Oliveira:** Aí a parte Exato.

**Guilherme Malinski:** Que é o template de contrado,

**Natan Rodrigues De Oliveira:** Exato.

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** Eh, o que a gente chama aqui em casa de template, a partir do template com as variáveis ali a gente preenche.

**Guilherme Malinski:** Tá.

  
  

### **00:16:38**

  

**Natan Rodrigues De Oliveira:** Pode ter ou não, tá? Mas aí no caso do consignado, a gente coloca tudo no envelope o cliente que assina esse envelope completo. No caso de home eu acho que tem que ver se a gente pode aglomerar aqui em cont, porque você falou que eles usam diversas plataformas ali diferente. Cada documento é uma plataforma. A gente não pode fazer em uma plataforma só, passando por contracts.

**Guilherme Malinski:** Só que daí para cada documento teria que ter um template e daí a gente buscaria as variáveis para preencher cada template,

**Renato Filippelli:** Ja.

**Guilherme Malinski:** certo?

**Natan Rodrigues De Oliveira:** As as variáveis já estão aqui aqui dentro de contrax. A gente só iria preencher mesmo, só fazer o mat, né, do que tem no template. Aí pode ter ou não variável.

**Guilherme Malinski:** Como que funciona isso aí da da variável? Não entendi. Como assim? A gente já tem

**Natan Rodrigues De Oliveira:** Ó, por exemplo, eu vou mandar aqui um exemplo chulo no no Meet aqui.

**Guilherme Malinski:** aqui.

**Henrique Luiz Sousa:** Ah. Eh, enquanto você manda o exemplo aí, só para um um pouquinho da minha visão,

  
  

### **00:17:26**

  

**Natan Rodrigues De Oliveira:** Eh,

**Henrique Luiz Sousa:** eu acho que eh como se trata de home, né, essas informações podem não estar disponível, aí eles têm que repassar pra gente de alguma forma, né, ou via LAP, não sei se eles já usam LAP lá, né, ou alguma coisa via API, mas eh o o que o Natã mandou no chat aqui é, por exemplo, name, né? Aí, isso a gente tem que ou receber de alguma uma forma ou já tá na na lap para buscar.

**Natan Rodrigues De Oliveira:** Exato.

**Henrique Luiz Sousa:** O ideal é que seja na lap,

**Natan Rodrigues De Oliveira:** Esse é não,

**Henrique Luiz Sousa:** né? Fala aí,

**Natan Rodrigues De Oliveira:** exato. Esse é um ponto importante, tá, Gu?

**Henrique Luiz Sousa:** Natã.

**Natan Rodrigues De Oliveira:** É todas as todas as variáveis, elas precisam estar no nosso banco de dados. Aí hoje, por exemplo, por autoequit, nova esteira e até a esteira antiga também, né? Mais ou menos, a gente pega tudo na lap consignado, passa tudo por um por um end point ali que manda tudo,

**Henrique Luiz Sousa:** Eu

**Natan Rodrigues De Oliveira:** né? Mas isso é a esteira antiga.

  
  

### **00:18:26**

  

**Natan Rodrigues De Oliveira:** Quando eles se adaptarem, provavelmente vai ter uma adaptação disso também via LAP. Então, todas as informações que eles precisam, que esteja no template, que a gente preencha no template ao enviar ao cliente, eh, a gente precisa conhecer minimamente, tá? E aí a gente pode lidar com n arquivos dentro, n documentos dentro do envelope. Renato, manda aí.

**Renato Filippelli:** Não, acho que eu ia falar o que vocês comentaram. Desculpa, eu não esqueci de abaixar.

**Guilherme Malinski:** Tá,

**Natan Rodrigues De Oliveira:** Ah.

**Guilherme Malinski:** tá bom. Eu tô pensando em quebrar em primeiro a gente cuidar do contrato, que é o que já tem um template, já tem uma minuta lá, que já é uma uma bosta. falando bem sinceramente, cara, eles editam manualmente a minuta de home, cara, dependendo do caso.

**Renato Filippelli:** É,

**Guilherme Malinski:** É muito usado.

**Renato Filippelli:** esse é o desafio, Gui. Boa sorte para nós.

**Guilherme Malinski:** É muito usado. Então,

**Renato Filippelli:** Estamos juntos.

**Guilherme Malinski:** eu acho que dá pra gente dividir lá, cara. Uma dúvida, Natã, se eu consigo, por exemplo, se esses outros documentos eles são salvos, sei lá, em documents ou eles são referenciados na LAP de alguma forma com ID lá de documento, aqui encontra que se a gente consegue gerar um envelope com todos eles pro cliente assinar

  
  

### **00:19:39**

  

**Guilherme Malinski:** depois.

**Natan Rodrigues De Oliveira:** Cara, teria que ter uma adaptação porque o template fica aqui em

**Guilherme Malinski:** O template da minuta teria,

**Natan Rodrigues De Oliveira:** contato.

**Guilherme Malinski:** que é o do contrato, mas seriam outros documentos que precisariam estar naquele mesmo envelope.

**Natan Rodrigues De Oliveira:** Aí basta basta a BU a BU criar esses documentos como template e aí na hora da assinatura eles passariam quais templates devem ser usados para aquele caso específico, para aquela operação de crédito para aquele cliente,

**Renato Filippelli:** Deixa eu só traduzir que o Gui tá tentando trazer. Ele quer que a gente manda uma foto,

**Natan Rodrigues De Oliveira:** tá?

**Renato Filippelli:** eu tô mandando, tirando meu print minha cara e a gente manda para SGM para click Sign conseguir eu colocar uma

**Natan Rodrigues De Oliveira:** Eu

**Renato Filippelli:** assinatura em cima da minha foto, um documento que a BU vai mandar. Não, a gente não vai gerar lado de contract, sabe?

**Natan Rodrigues De Oliveira:** entendo que sim, gente.

**Renato Filippelli:** Hoje a gente não tem isso, mas seria possível,

**Natan Rodrigues De Oliveira:** Não é,

**Renato Filippelli:** né?

**Natan Rodrigues De Oliveira:** é, eu entendo, eu entendo que é possível, mas hoje a gente não tem isso não,

**Renato Filippelli:** Tipo, assinar um documento.

  
  

### **00:20:37**

  

**Natan Rodrigues De Oliveira:** tá?

**Renato Filippelli:** Na verdade, a gente gera o documento em qualquer plataforma, a gente recebe esse BAS 64, né? Só que de alguma forma a gente anexa no envelope para pro conseguir seguir e ter uma assinatura auditável ali, né? Acho que é mais

**Natan Rodrigues De Oliveira:** Perfeito. Só para Perfeito.

**Renato Filippelli:** isso.

**Natan Rodrigues De Oliveira:** Só para deixar um pouco até mais claro. Tudo bem? A gente usa os templates como HTML. L, mas é mais para facilitar a inserção dessas variáveis.

**Renato Filippelli:** Так.

**Natan Rodrigues De Oliveira:** Mas, por exemplo, eh, os documentos que não precisam de variáveis, um documento qualquer, a gente pode pegar o PDF.

**Guilherme Malinski:** Entendi.

**Natan Rodrigues De Oliveira:** Inclusive, os templates HTML, depois que a gente insere as variáveis, eles são transformados em PDF e cada PDF é enviado para ClickSign. E aí esse envio do PDF já indica qual que é o envelope e que aqueles documentos precisam ser assinados separadamente.

**Guilherme Malinski:** Não, legal.

**Natan Rodrigues De Oliveira:** Sim, a gente pode,

**Guilherme Malinski:** Esse formato que você falou, ele é até bom, que permite a evolução,

**Natan Rodrigues De Oliveira:** tá?

  
  

### **00:21:32**

  

**Guilherme Malinski:** uma vez que a gente vai tentar passar os outros documentos em uma futura versão por aqui também, né? Na qual a gente preende também a variável desses outros documentos, se fizer tudo em formato de template, que é o que você falou. Mas aí eu entendo que teria um esforço do lado de lá para montar o HTML e eles não têm esse esforço lá. Eu chamei a Olívia já para pedir uma uma visão de como que eles estão para lá, mas tá bom. Acho que já me ajuda aqui a montar essa primeira proposta e depois eu puxo uma agenda com a galera que eu vou mostrar lá a solução. Depois eu tento escorregar pro time. Até amanhã acho que eu consigo terminar já. Mas valeu.

**Renato Filippelli:** Ô Gui, acho que uma ajuda nesse ponto.

**Guilherme Malinski:** Entendi.

**Renato Filippelli:** Eh, no mínimo a gente precisaria ter esse documento em document e aí a gente receberia o ID.

**Guilherme Malinski:** É.

**Natan Rodrigues De Oliveira:** Exato.

**Renato Filippelli:** Aí,

**Guilherme Malinski:** Tá.

**Renato Filippelli:** aí seria o mais ideal de a gente categorizar certinho, né, do processo. Aí depois a gente entende como, mas estando em document, a gente consegue pegar, capturar o arquivo e montar um processo, uma regra de negócio para envelopar isso e mandar para

  
  

### **00:22:29**

  

**Guilherme Malinski:** Beleza,

**Renato Filippelli:** Click.

**Guilherme Malinski:** eu vou levantar a necessidade lá com o Stef de home para ver se tudo que tá anexado lá no MDO,

**Natan Rodrigues De Oliveira:** Опа.

**Guilherme Malinski:** eles estão indo para para document, mas eu acho que não. Você sabe dizer, Henrique, se a gente pega algum documento de home para document hoje,

**Henrique Luiz Sousa:** Acho que não tem uma vaga lembrança do Ronaldo falando que não tem nada de

**Guilherme Malinski:** tá?

**Renato Filippelli:** Что?

**Henrique Luiz Sousa:** home passando em document,

**Guilherme Malinski:** Tá

**Henrique Luiz Sousa:** pelo menos na versão,

**Guilherme Malinski:** bom.

**Henrique Luiz Sousa:** acho que é V1, V2 lá, na versão atual, não.

**Guilherme Malinski:** Tá bom. Outra dúvida só pra gente almoçar. Buscar na lapar em pricing é a mesma coisa que buscar na lap é outra coisa? É pior a gente buscar em pricing, por exemplo,

**Renato Filippelli:** A LAP tem a pricing já. Hoje a gente já faz isso.

**Guilherme Malinski:** então a lap é tipo, sei lá, deixa eu pensar só para ficar mais fácil paraas próximas,

**Renato Filippelli:** A LAP é uma carteira.

**Guilherme Malinski:** tá

**Renato Filippelli:** Aí tem três informações que tem tipo vários subrecursos ali.

  
  

### **00:23:22**

  

**Guilherme Malinski:** boa.

**Renato Filippelli:** A gente tem person, tem pricing, tem asset. Então ele link cada um com a sua responsabilidade, sabe?

**Guilherme Malinski:** Entendi.

**Renato Filippelli:** Foi mal,

**Guilherme Malinski:** E como que eu não,

**Renato Filippelli:** eu estou um pouco ansioso. Eu tô te

**Guilherme Malinski:** mas tá certo, tá certo. Isso aí que eu queria entender mesmo.

**Renato Filippelli:** cortando.

**Guilherme Malinski:** Agora ficou claro aí. Mas como que eu sei se tá usando lápis já hoje ou ele Ah,

**Renato Filippelli:** Ter que falar com eles.

**Guilherme Malinski:** entendi isso aqui.

**Renato Filippelli:** Mas eu acho, não sei, não sei dizer. Eu ia falar besteira. Mas é tipo uma premissa de de arquitetura mesmo, cara. Eh, e eu acho que cabe a gente pelo menos ent de fazer isso se não tiver, sabe? Não dá para nascer muito fora do de uma low application,

**Guilherme Malinski:** Entendi.

**Renato Filippelli:** por exemplo.

**Guilherme Malinski:** E aí?

**Renato Filippelli:** Aí essa estratégia que a gente acho que mais alto nível deveria se se focar, tá, Gui?

**Guilherme Malinski:** Uhum.

**Renato Filippelli:** Em questão de médio e longo prazo versus curto prazo.

  
  

### **00:24:18**

  

**Renato Filippelli:** O que que a gente consegue?

**Guilherme Malinski:** E aí eu só Beleza. Isso daí eu entendi. E tá, não entendi aqui. Acho que eu já consigo. É que implementar a LAP eu não sei como que funciona ainda, mas depois eu vejo isso daí para ver como que funcionaria. Se eles não tm a LAP, como que funciona? É do lado deles para eles implementarem. Todas as informações que eles salvarem, eles teriam que referenciar na Lap. É isso.

**Renato Filippelli:** teriam que persistir na lápis, mas o como,

**Guilherme Malinski:** Tá,

**Renato Filippelli:** cara, por enquanto eu não focaria, mas a necessidade de precisa precisa estar na lap e mapear quais campos,

**Guilherme Malinski:** tá, tá bom. Beleza. Então,

**Renato Filippelli:** sabe?

**Guilherme Malinski:** fechado, galera. Ajudou muito aqui, viu? Já consigo mapear uma primeira versão lá mais simples. Vai ser o top mesmo, eu acho. Depois eu trago para vocês aqui.

**Henrique Luiz Sousa:** Eh, só um ponto,

**Guilherme Malinski:** Vou marcar essa agenda.

  
  

### **00:25:08**

  

**Henrique Luiz Sousa:** pensando que home vai migrar paraa estrutura nova em Q4 e que a gente tá até avaliando um que a estrutura antiga comece a passar por contracts, eh, será que vale a pena a gente tentar eh é claro, o na estar na LAP é o ideal, mas será que vale a pena a gente tentar um caminho caso eles não usem a LAP e eles passarem via API para nós os parâmetros

**Guilherme Malinski:** É, eu acho que se for o top e dessa primeira primeira versão que eu

**Henrique Luiz Sousa:** necessários.

**Guilherme Malinski:** comentei aqui que é o contrato gerando em contracts a partir da minuta que já tem o template e os outros documentos participando do envelope. Eu entendo que é, vai ter que ver, mas vai ser o fluxo mais simples de ajuste possível pensando em orquestração em Q4 Lem, sabe? E já tem um case de sucesso para essa primeira V1, porque os outros documentos vai ser f\*\*\* fazer, cara. Vocês v de costa,

**Renato Filippelli:** É,

**Guilherme Malinski:** cara. É loucura mesmo, cara. É muito feio. Nossa senhora.

**Renato Filippelli:** mas acho que a provocação do Henrique é válida para curto prazo, né? Acho que é quebrar as se faz sentido a gente quebrar nesse nível para ter algum entregável nesse

  
  

### **00:26:20**

  

**Guilherme Malinski:** É,

**Renato Filippelli:** quarto, mas aí não é orquestração nenhuma,

**Henrique Luiz Sousa:** Exatamente.

**Renato Filippelli:** é só contrax. Mas eu não sei aonde a gente quer encaixar algum ganho aí.

**Guilherme Malinski:** é.

**Henrique Luiz Sousa:** É, é, é que pensando num trabalho semelhante ao que a gente fez em alto, né, que foi feito ali da esteira ouro, né, tava na tava lá na esteira legada ainda e foi feito a os ajustes aqui do nosso lado para permitir que eles começassem a passar por aqui, né? E eu entendo que a mudar a estrutura e passar por Lap envolve um processo muito mais delicado, né, do lado de home. E enquanto, só passar por aqui pode ser mais simples pra gente entregar algum valor e já ter alguma coisa passando pela nossa estrutura. Eh, qual que é o benefício disso?

**Renato Filippelli:** Так.

**Henrique Luiz Sousa:** A gente consegue antecipar as adaptações e ajustes do nosso lado, né? Em contrapartida, não vai estar no padrão da empresa. Porém, a hora que home passa a usar LAAP, esse ponto de entrada eh acaba sendo eliminado e eles passam pelo fluxo normal, né?

**Guilherme Malinski:** em alta.

**Henrique Luiz Sousa:** E a gente consegue entregar valor lá em em home também, automatizando mais,

  
  

### **00:27:33**

  

**Guilherme Malinski:** Em alto, se eu não me engano,

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** a gente até usava a Lap para algumas coisas, mas a gente não tinha informação na Lap de outras lá. A gente usava muitas outras coisas lá, se eu não me engano, e aí a gente passava de outra forma lá. Agora não sei como, né? Mas a gente fez assim mesmo, que nem o Henrique comentou. Mas o bom é que lá na Lap tinha bastante coisa já lá em alta, mas depois o resto a gente precisou passar de outra forma. Mas é, eu entendi aqui. Acho que é válido sim para essa primeira entrega ali, já que vai chegar a orquestração, talvez em Q4, se der tudo certo. Tá, tá no planejamento, né? Vai ter que em algum momento vai ter que vir. Mas top, mano. Beleza, galera. Me ajudou muito aqui, tá? Até amanhã ali eu já marco uma agenda do mais alto nível lá para apresentar, a gente discute junto.

**Renato Filippelli:** Eu

**Guilherme Malinski:** Depois a gente vê como que a gente desce pro time aqui para começar os mapeamentos, tá?

  
  

### **00:28:23**

  

**Guilherme Malinski:** Belê.

**Henrique Luiz Sousa:** Beleza,

**Guilherme Malinski:** Galera, valeu.

**Henrique Luiz Sousa:** valeu,

**Renato Filippelli:** tenho,

**Guilherme Malinski:** Então,

**Henrique Luiz Sousa:** gente. Bom

**Guilherme Malinski:** obrigado aí.

**Renato Filippelli:** eu só tenho um pós dele,

**Guilherme Malinski:** Vamos.

**Renato Filippelli:** pessoal.

**Guilherme Malinski:** Ah, você tem um falei.

**Henrique Luiz Sousa:** almoço.

**Renato Filippelli:** Tem. Eh, ontem o Zacarias, o, nossa, nem sei o nome dele, o Zaka, o Leandro,

**Henrique Luiz Sousa:** Zaca.

**Renato Filippelli:** ele me procurou porque tava rolando, tá rolando alguma editoria de contratos de consignado e eles não estavam achando alguns contratos lá no banquinho de consignado. Bom, eram cinco ou seis, eu acabei mandando na mão ali para eles, mas acho que um ponto importante é para trazer aqui, eu tô subindo fixo no backoffice para isso ser possível qualquer pessoa com acesso pegar os contratos, né, da proposta.

**Henrique Luiz Sousa:** Так.

**Renato Filippelli:** Acho que já tava pronto, mas a gente ainda acabou não usando e quebrou algum contrato, contrato de API, né, que eu falo. Eh, mas aí a gente consegue disponibilizar isso para qualquer pessoas com acesso a pegar os contratos.

  
  

### **00:29:19**

  

**Renato Filippelli:** Só que outro ponto, teve algum momento que a gente corrigiu o a inclusão de mais de um contrato assinado lá no Manquinho, né? Eu comentei com a Gabi isso, tá? Que não lembro quando foi, que acho que foi o começo de julho e que não foi retroativo. Então a gente tem esse gap de desde o lançamento do consignado, não estão todos os contratos assinados lá no banquinho. Então só para explicar todo mundo na mesma página, talvez isso aqui seria mais que atelió, né? Mas acho que devido à urgência lá, o pessoal acabou acabou me chamando e eu acabei ajudando.

**Guilherme Malinski:** Não, boa.

**Renato Filippelli:** Так.

**Guilherme Malinski:** É isso mesmo, ô Renato. A gente fez esse ajuste quando a gente precisou mexer para alto, porque só tava enviando a CCB filhote. lá pro pro verdade não lembro qual que era,

**Renato Filippelli:** CD mãe,

**Guilherme Malinski:** se era a filhote ou a mãe.

**Renato Filippelli:** cartão. Foi por conta disso, né? Eu lembro da Lu conversando alguma

**Guilherme Malinski:** Isso é isso aí. A gente só tava enviando um dos paraa BSP lá,

**Renato Filippelli:** coisa.

**Guilherme Malinski:** pro banquinho e aí a gente acabou precisando enviar todos e o ajuste serviu para consignado que já não enviava também. Foi isso aí meu, eu cheguei a olhar a trad ali ontem eu não vi, mas eu vi hoje cedo tava aí eu dei um eu dei um joint.

**Renato Filippelli:** Ah, você tava na tradu nem vi. Ah, eu falei lá as coisas, então. Não,

**Guilherme Malinski:** É, eu vi top fechado.

**Renato Filippelli:** beleza.

**Guilherme Malinski:** Muito bom, mano.

**Renato Filippelli:** Era isso.

**Guilherme Malinski:** Belê,

**Renato Filippelli:** Fechou.

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** galera. Valeu, então. Bom almoço aí. Tamos junto.

**Renato Filippelli:** Valeu,

**Henrique Luiz Sousa:** Valeu,

**Natan Rodrigues De Oliveira:** Valeu,

**Henrique Luiz Sousa:** gente.

**Natan Rodrigues De Oliveira:** gente.

**Maicon Barbosa Fiuza:** Valeu,

  
  

### **A transcrição foi encerrada após 00:30:48**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr