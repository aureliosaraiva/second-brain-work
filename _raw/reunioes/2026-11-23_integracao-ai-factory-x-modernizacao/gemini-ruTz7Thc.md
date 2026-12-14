# **ð Observações**  

 nov. 23, 2026

## **Integração AI Factory x Modernização**

convidado [Henrique Hideki](mailto:henrique.hideki@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Beatriz Sanches Da Silva](mailto:beatriz.sanches@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Isabella Sakis](mailto:isabella.sakis@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Victor Hugo Moreira De Souza](mailto:victor.souza@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Mateus Malvar](mailto:mateus.malvar@creditas.com) [Yara Sampaio](mailto:yara.braga@creditas.com) [Larissa Castioni](mailto:larissa.castioni@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [Rodolfo Ferreira De Lima](mailto:rodolfo.lima@creditas.com) [Willian De Oliveira Goncalves](mailto:willian.goncalves@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [Integração AI Factory x Modernização](https://calendar.google.com/calendar/event?eid=MWV2MGE3c2N0ZHBkZGoxanVyMW04bHFqYWpfMjAyNjExMjNUMTcwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?usp=drive_web&tab=t.rdq9gckr3gpj) 

  
  

### **Resumo**

Processamento de decisões automáticas avançou com prazos definidos e integrações ajustadas  
  
**Decisões automáticas e prazos**  
O processamento de decisões automáticas para serviços de Long Products definiu requisitos para aprovação de leads em etapas. O lançamento do agente de endereço ocorre em dezembro.  
  
**Modelo de escalation**  
Pontos em aberto sobre tarefas de backoffice exigiram alinhamentos técnicos. A solução adotada segue o modelo de escalation com ajustes necessários no CRM Bridge.  
  
**Validação e consultas**  
A equipe esclareceu dúvidas sobre a execução manual de políticas de CPF. A integração com birôs valida dados cadastrais sem acionar a política completa.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Desenho detalhado do fluxo de escalation** O alinhamento detalhado sobre o fluxo de escalation e a integração com o CRM Bridge foi adiado para uma nova rodada de discussão técnica.
  - **Alocação de regras de negócio** A definição da alocação das regras de negócio do agente na arquitetura foi postergada para um novo refinamento a ser aprofundado no dia seguinte.

  

## **Alinhada**

  - **Consulta direta à PH3A sem política** A equipe adotou a consulta direta à PH3A para validação do CEP HOT sem a necessidade de executar a política completa.

  
  

### **Próximas etapas**

  - \[Rodolfo Ferreira De Lima\] Recuperar discussões: Resgatar as threads da discussão com Aurélio sobre o processo de escalonamento para permitir a análise técnica detalhada.
  - \[O grupo\] Realizar refinamento técnico: Discutir e definir os detalhes técnicos dos cenários de decisão automática e a integração com o CRM Bridge para viabilizar o rollout de produção.
  - \[Renan Santos\] Revisar decisões: Analisar os pontos pendentes documentados para validar os desenhos técnicos e as decisões tomadas anteriormente no projeto.
  - \[Maria Moreira\] Implementar Verificação: Implementar a camada adicional de verificação de vínculos no fluxo de auto equity chamando o serviço de Trush.
  - \[O grupo\] Redesenhar Artefato: Redesenhar o artefato de backups durante o processo de refinamento.

  
  

### **Detalhes**

**Processamento de Decisões Automáticas e Prazos de Produção**: Rodolfo Ferreira De Lima retomou o debate sobre o processamento de decisões automáticas para os serviços de Long Products, visando definir os requisitos para que o agente de endereço aprove um lead em etapas faseadas. Maria Moreira informou que o primeiro agente, focado em comprovante de residência, tem lançamento em produção programado para a primeira semana de dezembro, enquanto o agente de vistoria será implantado nas duas semanas seguintes ([00:02:16](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.5vklfuso8vj)). Ronaldo Dias e Marcelo Rodrigues (Marcelinho) avaliaram que uma abordagem de Innersource é factível para o time cognitivo, embora exista restrição de capacidade no momento atual ([00:03:31](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.6vni3mlsghoq)). Mateus Malvar destacou que o esforço será dividido entre a aprovação e o roteamento, servindo de modelo para entregas futuras ([00:04:30](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.o7clrpqu84f6)).

-----

**Revisão de Artefatos e Modelo de Escalation**: Renan Santos apontou a existência de diversos pontos em aberto em artefatos anteriores discutidos com Aurélio sobre o uso de escalation e tarefas de backoffice ([00:05:40](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.p7k7vz6nt538)). Ronaldo Dias ponderou sobre a necessidade de envolver o time de CJ2 para lidar com os impactos na distribuição de tarefas e no transbordo para usuários ([00:07:23](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.7xpjp12s1q67)). Marcelo Rodrigues (Marcelinho) confirmou que a solução adotada segue o modelo de escalation, exigindo ajustes para que o CRM Bridge não atenda os casos direcionados à IA antes da decisão de transbordo ([00:08:28](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.rlj16kep24zm)). Rodolfo Ferreira De Lima e Renan Santos debateram a retomada do desenho técnico original para alinhar as expectativas de implementação ([00:09:22](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.b9r0q1afj3qa)).

-----

**Tratamento de Pendências e Integração com Backoffice**: Rodolfo Ferreira De Lima questionou se as pendências retornariam automaticamente pelo fluxo do CRM Bridge. Marcelo Rodrigues (Marcelinho) esclareceu que, diferentemente dos processos puramente automáticos, o backoffice (BCO) já possui a entidade de análise estruturada, permitindo que a pendência retorne pelo mesmo evento monitorado pelo CRM Bridge ([00:11:52](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.f8q17k3ryygo)). Marcelo Rodrigues (Marcelinho) explicou que a aplicação de backoffice cria uma entidade de análise após a reação da LAP, exigindo adaptações para que o CRM Bridge apenas execute a atribuição de consultores quando necessário ([00:12:38](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.8uu1ea5pirzx)). Renan Santos e Rodolfo Ferreira De Lima confirmaram o alinhamento com a versão atual da esteira ([00:14:15](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.5iuu7ahxhs8)).

-----

**Eventos de Retorno e Lógica de Atribuição de Tarefas**: Renan Santos e Marcelo Rodrigues (Marcelinho) detalharam que a Sona IA aciona etapas de backoffice e escuta os eventos de retorno para processar status, motivos e dados brutos, tais como complementos de endereço e confirmação de renda ([00:15:48](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.ds9banj6nwky)). David Alves Pereira pontuou que a chamada via IA 10 precisa ser ajustada para ocorrer no momento correto da escuta de eventos da LAP, em vez de após a decisão ([00:17:50](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.v7h4adcl9xux)). Marcelo Rodrigues (Marcelinho) complementou que aguardar a criação da entidade de análise pela LAP evita atrasos e garante a atribuição correta do identificador de análise ([00:18:35](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.6f7g15qpq1b1)). Renan Santos explicou o mecanismo de atualização onde o CRM Bridge processa atribuições nulas para encaminhar ao Zorro, enquanto as tratadas pela IA utilizam um identificador específico ([00:19:29](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.4ttk5xnnsdfc)).

-----

**Segmentação de Entidades de Análise e Regras na LAP**: Rodolfo Ferreira De Lima questionou se o evento de análise criada é genérico ou segmentado por etapa, ao que Marcelo Rodrigues (Marcelinho) confirmou a existência de uma entidade específica para cada estágio, como endereço e vistoria ([00:21:58](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.vv7zjspxi5ty)). Marcelo Rodrigues (Marcelinho) ponderou sobre o risco de inserir regras de negócio diretamente na LAP, sugerindo que a responsabilidade seja mantida no Auto Equity Los para preservar a natureza genérica da plataforma ([00:22:51](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.aclz3obim3o4)) ([00:24:42](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.enieqmg5f9rf)). Maria Moreira propôs atribuir inicialmente um e-mail genérico de agente de fábrica e limpar a atribuição apenas em caso de transbordo para o CRM Bridge ([00:25:34](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.nxq2squyllrq)). Marcelo Rodrigues (Marcelinho) avaliou positivamente a solução de Maria Moreira, e Mateus Malvar agendou um refinamento para o dia seguinte para detalhar os cenários ([00:26:34](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.qk154nk67sal)).

-----

**Consulta a Birôs e Políticas na Validação de Residência**: Yara Sampaio levantou uma dúvida sobre a execução manual de políticas de verificação de CPF em rotas da nova esteira de Auto Equity, questionando se a política roda automaticamente nos bastidores ([00:27:26](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.ebdpiav2snae)). Maria Moreira e Renan Santos esclareceram que a política de decisão do Auto Fin executa apenas na etapa final de formalização, exigindo verificações manuais por analistas no Crivo durante a análise de comprovante de residência ([00:28:45](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.xmvnvtwiw2sz)). Renan Santos argumentou que a etapa atual foca estritamente na validade documental e no endereço, enquanto consultas adicionais ocorrem posteriormente ([00:30:12](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.yid41ximpves)). Maria Moreira informou que a equipe já possui integração direta com a PH3A para validar vínculos e verificar dados cadastrais sem acionar a política completa ([00:31:01](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.jhplpq8n6vle)) ([00:32:37](https://docs.google.com/document/d/1vX9UNZky4Q5QoFcSfJhPk71FwDJm9YQ3sL_ruTz7Thc/edit?ouid=108913238464406425154#heading=h.lvbm1upysikg)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Kl5POf1418CgDRwXJQpmDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 23, 2026

## **Integração AI Factory x Modernização - Transcrição**

### **00:00:00**

  

**Ronaldo Dias:** aqui antes de todo mundo chegar.

**Rodolfo Ferreira De Lima:** Tranquilo. Bom, eh, eu acho que essa agenda aqui a gente queria recuperar um papo ali que a gente já teve com Renan, o Marcelinho, eh, eu, Malvá, ali junto com vocês. A gente fez algumas agendas, né, sobre a gente hoje tem ali rodando dentro de do serviço de

**Willian De Oliveira Goncalves:** О.

**Rodolfo Ferreira De Lima:** vocês ali de long products, duas chamadas sendo feitas ali para uma tá sendo feita através de

**Renan Santos:** Угу.

**Rodolfo Ferreira De Lima:** decisioning, que passa ali pro pelo nosso fluxo, que é o agente de eh de vistoria, e a outra tá sendo feita ali uma chamada direta pra nossa camada, né, pro nosso serviço a análises engineic, foi inclusive o Marcelinho que que fez ali pra gente e aí tá com PR aberto também para centralizar ali as duas para desprovado, mas enfim. Agora a gente tá em uma etapa eh do nosso time que a gente quer começar a olhar o processamento das decisões automáticas. Então, por exemplo, eh, fazendo faseado, né, a gente quer pensar, por exemplo, o que que seria necessário agora para que a gente consiga implementar,

  
  

### **00:01:11**

  

**Renan Santos:** Ja.

**Rodolfo Ferreira De Lima:** dado o nosso agente de endereço, por exemplo, para que ele aprove um lead naquela etapa. Então, eh, bom, em Altofim, a gente teve um esforço que era, por exemplo, a gente tinha que atualizar a ficha do cliente baseado ali, do lead baseado no que foi retornado ali do do ACR, do da análise do comprovante. Eh, a gente vai ter que também talvez colocar alguma informação no parecer em relação a porque foi aprovado, negado, etc. Daí, eh, eu posso estar esquecendo de alguma coisa e Malvar, Marcelinho, se vocês lembrarem, me complementem, mas a gente tava nessa etapa, né, que a gente não foi a fundo ainda no discovery de como seria o processamento dessa decisão, né, se eh faria ali através de escalation, Marcelinho tem mais detalhes, enfim, como seria ali o processamento de fato. Aí a gente queria recuperar esse tema, sabe?

**Marcelo Rodrigues (Marcelinho):** É, pelo pelo que eu lembro, a gente tinha conversado do de seguir pelo escalation mesmo, né? Aí não sei se vai lembrar a mão, né?

  
  

### **00:02:16**

  

**Marcelo Rodrigues (Marcelinho):** Eh, eh, e aí assim, a gente teria que mudar como funciona hoje, né? Porque hoje não existe o escalation pronto, né? Ah, boa, valeu. Já vou. A gente não tem o escalation pronto hoje. E aí também mudou um pouquinho a ideia do do escalation que a gente faria, né? Então tem teria essa participação de L Products aí na nesse processo, né?

**Rodolfo Ferreira De Lima:** É, a gente tá ciente de que vai ter um trabalho do lado de vocês. Eh, a gente na época conversou sobre isso, né, e etc. Aí eu acho que é entender exatamente qual seria para também entender ali, eu sei que vocês estão num contexto que eh tão vendo outras questões com urgência e talvez não consigam pegar nesse mesmo momento. Então entender a possibilidade se a gente conseguiria atuar ali em conjunto com vocês comous coisa desse tipo, sabe?

**Maria Moreira:** quer responder ou só para adicionar o comentário, a gente quer virar paraa produção o primeiro agente que é o de comprovante residência na primeira semana de dezembro.

  
  

### **00:03:31**

  

**Maria Moreira:** Eh, e aí o de vistoria duas semanas seguintes. Então isso quando eu digo para produção, porque como hoje estão em shadow, a gente quer mesmo já entregar valor, né, fazer com que tome a decisão e etc. Aí essa parte do do checklist do rollout de produção, a gente sabe que ela é complexa, que vai demandar, porque é uma coisa é colocar ali no shadow, a gente tá com os resultados, responsividade, etc.

**Rodolfo Ferreira De Lima:** Так.

**Maria Moreira:** Aí agora é tá, mas como que eu vou concluir a tarefa? Como que eu vou chamar de fato a gente? Como que eu vou colocar as notas, fazer entregar valor paraa operação? E daí a gente sabe que vocês eh têm com o escopo limitado também. É, só quer ver essa possibilidade de poder fazer iners e junto aqui com você e o malv

**Ronaldo Dias:** Eu

**Maria Moreira:** sendo as pessoas que vão orientando, sabe?

**Ronaldo Dias:** acho que Winner se sua opinião da galera, é factível. Acho que para agora, se fosse pra gente priorizar, seria mais difícil, que o cobertor tá curto aqui, mas acho que no inersce tudo é possível.

  
  

### **00:04:30**

  

**Marcelo Rodrigues (Marcelinho):** Sim. É, tem a carga, né? O Inersor sempre joga uma carga no time cognitivo ali da gente parar,

**Ronaldo Dias:** Eh, não

**Marcelo Rodrigues (Marcelinho):** entender. Mas, tá, sem dúvida. Eu acho que s é muito mais é muito melhor do que tá ali, né? desenvolver ali ol mesmo.

**Mateus Malvar:** Boa. Eh, só sendo um pouco prático assim, eh, a gente começou, né, acho que a gente fez a força tarefa para colocar em shadow, agora é meio que a força tarefa para entender como que a gente coloca eh efetivamente. E aí ainda assim a gente vai quebrar em duas partes, né? uma parte ali para aprovar, né, e depois fazeramento, né, de aprovar ali, reprovar eciar. E aí, como até um norte assim que a gente gostaria eh qual o passo a passo que a gente faz, né, para conseguir entregar faseado e conseguir validar, até porque, igual a Maria falou, vai ser custoso e também vai servir de fórmula para as demais. Eh, e se a gente já puxa um outro papo pra gente refinar e até pensando aí pelo que o Ronaldo falou que tá corrido, né?

  
  

### **00:05:40**

  

**Mateus Malvar:** Se a gente faz assim, que como que a gente consegue se organizar? Lá.

**Renan Santos:** Esse artefato é o último mesmo, cara.

**Mateus Malvar:** É, então foi o último que eu consegui pegar ali na conversa com o Marcelinho.

**Renan Santos:** A gente não tinha, mas a gente tinha desenhado alguma coisa,

**Mateus Malvar:** M.

**Renan Santos:** né, em alguma, porque p\*\*\*\*, tem só de dúvida aqui, ó, pontos em aberto para decisão. Tem 19 pontos lá, cara. Eu não lembro nada disso aqui. É muito gremo, cara. Tem muita coisa ali. Eu lembro que tinha chegado algumas coisas mais fechadas, só que aqui ele tá dando toda a história, daí tá mais difícil de lembrar. Mas eu lembro que a gente chegou a fazer um desenho mais ou menos de como ficaria. Eh, porque foi uma com Aurélio, cara. que acho que é o não sei se ele participou, se ele fez a SNC, que ele que bateu nessa questão do escalation serve e via e a tarefa de backofice,

**Marcelo Rodrigues (Marcelinho):** ABS

**Renan Santos:** né? Eu acho que a gente saiu com algum desenho melhor lá, tá?

  
  

### **00:06:34**

  

**Renan Santos:** Na época lá, só que a gente acabou seguindo só com a primeira implementação ou eu posso estar confundindo para outra coisa, tá? perguntando e daí se for se for isso aqui mesmo tem que dar uma revisada aqui no que quais foram as decisões tomadas mesmo e o que que é esse monte de dúvida que ele levantou aqui porque tem umas coisas aqui que é uma das dúvidas é ratificar D1 a D15 da sessão 9. Tipo, cara, faz sentido assim porque eh, então tem bastante bastante informação, tá, pra gente revisar. Se não, eu concordo com o que você falou aí, tá? No final você falou da gente marcar um refinamento e se não tiver o desenho, a gente desenhar, tá? ficar mais claro o que que é o fluxo que a gente espera ter aí e ter essa alteração,

**Ronaldo Dias:** Eh,

**Renan Santos:** esse ner que a gente precisa ali, né, que vocês precisam, né, fazendo. M.

**Ronaldo Dias:** aqui só pensando se vamos ter o skill completo, né? Se a ideia até me cor tiver pegado errado ali.

  
  

### **00:07:23**

  

**Ronaldo Dias:** A ideia é que o o agente complete a tarefa de decisão assistida. Nesse caso, né, ele não vai rodar como um step automático. Talvez a gente precise envolver o time de CJ2, porque tem um efeito na distribuição da tarefa. Eh, e aí, sei lá, tem n formas da gente lidar com isso. Dá pra gente não distribuir ou dá para distribuir para um usuário do agente e depois transbordar para um outro usuário na fila. Mas talvez tenha alguma coisa da distribuição que a gente precisa ter um olhar e aí o time de orquestration tem menos domínio, quem domina é CJ2. Então, só pra gente pensar no público, que talvez seria bacana a gente ter nessa nesse refinamento mais técnico ali.

**Marcelo Rodrigues (Marcelinho):** É, pelo que eu vi assim por cima dessa d, eh, eu acho que eh parece que tá atualizado sim, viu, Renan? Essas dúvidas aqui elas são mais micro, né? Como que a gente implementa de fato? Eu acho que aquela conversa ela foi um pouco mais macro. a gente olhou por cima qual seria a solução.

  
  

### **00:08:28**

  

**Marcelo Rodrigues (Marcelinho):** Acho que isso já tem a definição. Agora aqui é no detalhe como que a gente faz. E de fato é o que acontece. O Ronaldo falou, a gente tem a parte CJ Tools, porque até no próprio desenho aqui já mostrou como é hoje, que a gente tem um acionamento CRM Bridge e esse aí é a ponta de atendimento, que é o que dá o assign, né? Ele puxa a tarefa para ele. Então a gente vai precisar fazer um delay aqui. Não manda para CRM breed quando forem esses casos. E aí quando a IA perceber que não, eu quero fazer um escalation, aí sim ela manda pro CRM Bridge, ela atende antes de chegar, né? Tem que fazer essa adaptação aqui.

**Renan Santos:** É isso. Era aquele desenho que o Rodolfo apresentou na primeira conversa lá que a gente falou, né, de ficar no CRM Bridge, tinha até o fluxo lá breed a Iá assumiria ali antes de ir pro para Zorro, né? E se a Iá precisasse escalar, escalaria para Zorro e ainda Zorro cairia para alguém.

  
  

### **00:09:22**

  

**Renan Santos:** Então se se é o a definição que a gente chegou no fim, faz sentido, tá? É, de fato aqui tá bem detalhado, parece que já tá até coisa de código, né?

**Marcelo Rodrigues (Marcelinho):** Eh,

**Renan Santos:** Que que a gente já teria que colocar ali?

**Rodolfo Ferreira De Lima:** Eh, assim, essa ideia que eu apresentei no começo é justamente igual como a gente fez no a gente fez em Autofim, né? Eh, ele inclusive usa o mesmo serviço que Autoequity usa para carterizar, que é o CRM Bridge ali de CJOS, né? Eh, aí vai me desculpar que eu não vou lembrar de cabeça aqui assim, mas é porque a gente deu várias voltas, né? Porque a gente falou, coloquei essa opção, depois a gente discutiu sobre participar do processo automático, né? ali do do step de decisão automática. Mas se o pelo que vocês estão colocando, então o Aurélio eh colocou pra gente fazer dessa forma, certo? Então, meio que seguindo esse mesmo modelo.

**Marcelo Rodrigues (Marcelinho):** É, eu não lembro no detalhe mesmo.

  
  

### **00:10:14**

  

**Marcelo Rodrigues (Marcelinho):** Foi muito,

**Rodolfo Ferreira De Lima:** Ah,

**Marcelo Rodrigues (Marcelinho):** faz bastante tempo.

**Rodolfo Ferreira De Lima:** eu tenho que dar uma olhada.

**Marcelo Rodrigues (Marcelinho):** A gente tem puxado aquela conversa que a gente teve,

**Rodolfo Ferreira De Lima:** Pior que nem faz tanto tempo.

**Marcelo Rodrigues (Marcelinho):** pelo que eu lembro,

**Rodolfo Ferreira De Lima:** Acho que faz um mês, eu acho.

**Marcelo Rodrigues (Marcelinho):** é,

**Rodolfo Ferreira De Lima:** Mas para mim já é muito tempo isso daqui.

**Marcelo Rodrigues (Marcelinho):** é porque muito assunto, né? Vem,

**Rodolfo Ferreira De Lima:** É sim.

**Marcelo Rodrigues (Marcelinho):** mas pelo que eu lembro era isso mesmo,

**Rodolfo Ferreira De Lima:** Угуm.

**Marcelo Rodrigues (Marcelinho):** escalation. Eh, é que a gente tinha ido por outro caminho, acho que para simplificar o quick win. Só eu acho que isso bagunçou um pouco a nossa ideia, né? Mas eu acho que esse daqui já era o desejo final mesmo, né? A gente falou: "Ah, não, pega o sinal do automátic". Lembra? O primeiro sinal acho que meio do automátic,

  
  

### **00:10:42**

  

**Renan Santos:** Sì.

**Marcelo Rodrigues (Marcelinho):** que é uma análise automática que roda antes disso tudo,

**Rodolfo Ferreira De Lima:** Угуm.

**Marcelo Rodrigues (Marcelinho):** que é mais simples de pegar. E aí você pega aquele sinal, dispara e ah, e tudo bem. Agora aí, inclusive no segundo a gente já fez já mais próximo do que é pegar o sinal do backoffice, né? não do automátic, então que deriva pro BCO, você pega ali e processa. Mas eu imagino que seja esse caminho de escalator mesmo que ele tinha trazido, porque isso ele trouxe lá no início, se olhar o plano lá dele era isso mesmo. a gente ia ter a tarefa do que IA e de atendimento ali é por installation depoxy.

**Rodolfo Ferreira De Lima:** Tá, eu vou fazer o seguinte, eu vou recuperar esse esse essas trades ali que o Aurélio discutiu na época que a gente discutiu sobre. Eh, eu acho que a gente vai ter que ter uma segunda rodada, né, para dar uma olhada ali no detalhe ali de como seria. Mas a ideia é assim, se a gente for por esse ponto de escalation, só para entender, eh seria mais ou menos aquela proposta de não carterizar o lead pelo CRM Brid, lidar com ele na nossa automação, tomar uma decisão automática ali, processar, né, como backoffice se faz hoje e aí voltar.

  
  

### **00:11:52**

  

**Rodolfo Ferreira De Lima:** Só que aí tem um ponto, né, que eu não lembro se a gente citou na época, é que a pendência ela não volta direto, né? Ela teria que voltar pelo fluxo de vocês a pendência ali quando a gente tá falando, porque senão ela não se não passaria pelo fluxo do CRMBID de novo. Ou eu tô errado? Porque pelo que eu me recordo, vocês falaram que pendência não era processada automaticamente.

**Marcelo Rodrigues (Marcelinho):** Eh, então, na verdade, era no na era naquela outra discussão que a gente teve do processo automático.

**Rodolfo Ferreira De Lima:** Aham.

**Marcelo Rodrigues (Marcelinho):** Os processos automáticos não têm eh essa questão de aprovação ali, não tem essa entidade de análise. Agora, o DBEOF já tem,

**Rodolfo Ferreira De Lima:** Aham.

**Marcelo Rodrigues (Marcelinho):** então não teria problema.

**Rodolfo Ferreira De Lima:** Ah, tá. Então a pendência ficaria coberta. Nesse caso, ela voltaria pelo mesmo evento lá que ser RMB de escuta,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Rodolfo Ferreira De Lima:** né?

**Marcelo Rodrigues (Marcelinho):** isso.

  
  

### **00:12:38**

  

**Marcelo Rodrigues (Marcelinho):** Só um ponto de atenção é que assim,

**Rodolfo Ferreira De Lima:** Угуm.

**Marcelo Rodrigues (Marcelinho):** eh, como que funciona ali, né? Relembrando ali um pouquinho, até constando um pouco no técnico, a gente tem aquele sinal step de backoffice, né? Com step de backoffice, a gente não reage diretamente ao step de backoffice. A gente espera a própria L application reagir a esse step e ela criar uma entidade de análises. Então a gente reage à criação da análise. Olha, tem uma análise para ser feita. E aqui a nesse momento a gente tem que ter alguma readecuação aí porque pelo que eu lembro direto que quando você cria análise hoje o CRM Brid já reageem nessa criação. É isso que a gente precisa tirar. Então não manda para CRM Brid. CRM Brid vai fazer só o Mat, né? Ele vai ver, opa, tem um atendimento aqui, preciso mandar pro consultor. Ele vai lá e clica em, ele faz um assign pro consultor.

  
  

### **00:13:24**

  

**Marcelo Rodrigues (Marcelinho):** É só isso que ele faz. Mas todo controle deciamento, tudo, ele tá nessa entidade de análise que foi criada pelo step. Então essa entidade de análise que ela fica na no application, quando você fala para ela, ó, rejeitado com um motivo tal, aí, na verdade, eh, a macro nós já chama de rejected. O step, o step é rejected, mas eh oenciamento eu falo assim, não, olha, é um é um motivo tal. Quando eu falo aquele motivo, ele aponta uma reabertura em vez de uma rejeição do lead, né? Descarte do lead. E aí essa análise aí ele volta lá no step marca.

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** Aí o pesquestador consegue ler isso e tomar a decisão certa. E aí ou ele rejeita o líder ou ele pencia o que precisa ser feito.

**Mateus Malvar:** Vai lá, Renan.

**Renan Santos:** É o pô, a tradou para caramba, cara.

**Rodolfo Ferreira De Lima:** É,

**Renan Santos:** Eu lembrei,

**Rodolfo Ferreira De Lima:** eu tava lendo agora também.

**Renan Santos:** lembrei mais pela trad ali que tá tá mais resumido.

  
  

### **00:14:15**

  

**Renan Santos:** A gente tinha combinado essa ordem aqui, eu tinha esquecido totalmente da questão do 10, cara, eh, que o Edu tinha comentado lá, né? Só para matar dúvida, a gente tinha falado do V0 que a gente fez, né? que é aquele aciona assim o 10.

**Rodolfo Ferreira De Lima:** Uhum.

**Renan Santos:** Esse do 10 não foi feito, né?

**Rodolfo Ferreira De Lima:** Não foi feito.

**Renan Santos:** Foi feito também.

**Rodolfo Ferreira De Lima:** Já tem uma chamada que que já tá via 10 lá da de um agente de vistoria e o outro de endereço tá com PR aberto ali. Eu mandei no grupo lá pra galera dar uma olhada,

**Renan Santos:** Boa.

**Rodolfo Ferreira De Lima:** mas já foi feito isso.

**Renan Santos:** Então, em tese, a gente estaria nesse V2 aqui que é a tenda a tarefa.

**Rodolfo Ferreira De Lima:** V2. Exato.

**Renan Santos:** Boa, porque daí é um pouco até do que o Marcelinho tava comentando, né, do análisis create daqui do do que a gente tem na LAP ali. Eh, e cara, tá aqui o que a gente tinha combinado, tá?

  
  

### **00:14:58**

  

**Renan Santos:** Eu imagino que ainda vha.

**Rodolfo Ferreira De Lima:** Só que, ah, desculpa,

**Renan Santos:** Pode falar. Não, não pode.

**Rodolfo Ferreira De Lima:** é só uma dúvida,

**Renan Santos:** Não pode falar

**Rodolfo Ferreira De Lima:** eh, só que um tá um pouco diferente do que a gente conversou agora, no sentido de que o a o, no caso que tá o equity Lowas, né, mas hoje seria equivalente aquele Low on products,

**Renan Santos:** bom. Pr.

**Rodolfo Ferreira De Lima:** né,

**Marcelo Rodrigues (Marcelinho):** Всё.

**Renan Santos:** Uhum.

**Rodolfo Ferreira De Lima:** ele que escutaria o evento da Lapia através dele. E aí, pelo que eu entendi, o CRMBIT passaria a escutar um novo evento para carterizar e não ali naquele no final ali, né? Porque eu não sei se ele escuta esse análisis update de hoje, mas pelo que eu entendi, ele não essa lógica não ficaria lá no CRM Bridge, sabe? Para ele não não carterizar. Ela aconteceria um um step novo de análise, né? Pelo que eu entendi,

**Marcelo Rodrigues (Marcelinho):** É, não não exatamente um step novo, mas é um evento novo, né?

  
  

### **00:15:48**

  

**Rodolfo Ferreira De Lima:** um evento novo.

**Marcelo Rodrigues (Marcelinho):** Talvez. É isso.

**Rodolfo Ferreira De Lima:** Aham.

**Marcelo Rodrigues (Marcelinho):** Acho que a gente não combinou realmente, mas eu acho que é uma responsabilidade alta é lance fazer esse sinal aí, mandar esse sinal para CRM Bridge de alguma forma. Aí ou o evento ou ele realmente acionando. Aí acho que vale entrar no detalhe depois. Técnico.

**Renan Santos:** É, pensando em step, Marcelinho, isso aqui é step tipo backoffs lá, né?

**Marcelo Rodrigues (Marcelinho):** Isso é o ICA. Abriu a step backofice,

**Renan Santos:** Então,

**Marcelo Rodrigues (Marcelinho):** eu não, eu não cumpri a missão ainda que é fazer análise. Então seja ela via IAP ou via pessoa, é uma mesma tarefa que é a análise de bef.

**Renan Santos:** tá aí o o Luan Products vai verificar o assignálise, eu não lembro por disso aqui, tá? Mas tinha um esquema lá para ele decidir se vai atuar ou não. Eh, a Sona DS é o que já estaria fazendo. Escuta o tempo de retorno.

  
  

### **00:16:41**

  

**Renan Santos:** Aí aqui esse a Sona IA via 10, escuta evento de retorno. Esse IA10 é a análise que a IA vai fazer daquela daquela tarefa. O retorno é o que vai trazer ele o que que a IA trouxe de status, motivo e dados brutos line do que a IA tem. Quem traduziria isso em dados que façam sentido? Ah, tá. Tem a questão deorização de dados,

**Rodolfo Ferreira De Lima:** Угу.

**Renan Santos:** né? em alguns casos lá que a gente tem de completar endereço e renda confirmada. Eh, aí tratar tratar a análise aqui seria o análises, né, a tarefa lá, conforme o que a IA trouxe de status. E aqui que seria o ponto. Isso aqui a gente já tá fazendo hoje, a Sony AV 10. O que falta é daqui para baixo, escutar o evento de retorno, atualizar os dados, tratar o status e concluir. E acho que tem uns ah transbordo tá aqui, ó. O se o status der erro ou se o se o o status, né, for alguma marcação de de transbordo, a gente ao invés de de concluir a tarefa, né, entraria nesse análises updates aqui, se eu não me engano, que era para você remibir de saber que ele precisa carterizado, né?

  
  

### **00:17:50**

  

**David Alves Pereira:** Eh, você falou aí, Renan, que até aquela parte de acionar via 10 já tava pronta, né? Mas pela conversa que a gente tinha feito, ela vai mudar de local, né? Porque ela vai ser chamada a partir do do momento que escutar o evento da Lap lá, né, com com a Sign nu lá e tal. Aí a partir daí que vai chamar, né? A gente tinha deixado na V0 para chamar após a decisão ali porque era o local mais rápido assim para começar a ter insumo, né? Mas aí depois vai ter que tirar de lá e passar para onde tá consumindo o evento.

**Renan Santos:** Entendi. Então a gente já aciona, mas aciona no momento errado. Ainda tem que passar a acionar esse escuta o evento aqui,

**David Alves Pereira:** Isso.

**Renan Santos:** Marcelinho. A gente colocou o evento da LAP, analisate e tal, mas se eu tô falando da step de backoffice aqui, não seria eu ouvir o evento de step,

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** ao invés do evento de análisis created.

  
  

### **00:18:35**

  

**Marcelo Rodrigues (Marcelinho):** então é porque que acontece, o step ele emite a quando você vai lá e faz um cadastro, ele beleza, ele tem um step created, só que a própria low application escuta esse evento dela mesmo e ela vai lá e cria essa entidade de análise.

**Renan Santos:** Entendi. Pode ser que não exista análise ainda aqui.

**Marcelo Rodrigues (Marcelinho):** Isso. Exato.

**Renan Santos:** Вот

**Marcelo Rodrigues (Marcelinho):** O correto seria isso daqui pra gente não ter problema nenhum de ter algum delayzinho, sei lá, e não existir análise ainda. E além do que a entidade de análise ela vai ter mais dados, ela vai ter já o ID da análise atribuído nela que você consegue referenciar direto para ela. E quando você dá a resposta você teria que achar qual que é o ID da análise, sabe? ia ser mais complexo, então já não seria certo só um ponto, mas depois eu falo. Pode, pode falar aí, pessoal.

**Mateus Malvar:** Boa. Eh, tava só vendo assim os pontos que estão em aberto, né, que a gente tava precisando ver o que que a gente vai fazer em,

  
  

### **00:19:29**

  

**Rodolfo Ferreira De Lima:** M.

**Mateus Malvar:** no caso agora já não é autoquit lows, mas para não atrapalhar o CRM bridge. Aí, se eu não me engano, a gente conversou isso com Aurélio e aí eu não sei se a definição foi essa de passar a escutar o evento. Acho que a gente não ia ter muitas alterações no CRM Grid.

**Renan Santos:** O que você diz isso aqui desse item de baixo aqui,

**Mateus Malvar:** Isso.

**Renan Santos:** tá? Isso aqui eu lembro que é o esquema, eu só não lembro isso aqui, tá? Quando que viria nulo, mas a ideia é que quando a I decidir transbordar, a gente tem que a primeira primeira coisa, a Zorro hoje, Zorro não, C Bridge hoje pega todo todas as análise create e joga para Zorro. A gente não quer que vá para Zorro porque a IA vai atender. Então aí que entra o ponto da IA. Quando a IA transbordar eu tenho que jogar para Zoom. Aí hoje eu só tenho um evento de análise creator, o único evento que eu tenho. A gente usaria o análise update justamente para fazer essa troca de assign.

  
  

### **00:20:23**

  

**Renan Santos:** Então vai vir com assigna, sei lá qual que é o assign que a gente decidiu porque acho que não tá detalhado aqui, tá? Mas acho que era sistema o nome que a gente usou lá, né? Mas enfim, vai vir com um um assign de a, então a IA sabe que ela tem que atender porque esse é o assign dela. Quando a IA decidir transbordar, ela vai marcar nulo nesse assign. E aí, e o CRM Bridge passa a pegar só quando é nulo. Então, se o assign for nulo, ele vai jogar para Zoom. Se não for nulo, ele ignora. Essa aqui é a ideia, tá? Aí,

**Mateus Malvar:** Boa,

**Renan Santos:** por isso que precisa do evento de updat.

**Mateus Malvar:** boa. É, eu lembro que ele falou sobre isso, mas é porque talvez não faça sentido a ele sempre ficar ouvindo as atualizações, só colocar um parâmetro para filtrar ou não ou qualquer coisa recriar. A gente pode revalidar isso. Ele tinha trazido um ponto bem importante sobre isso, porque, pô, atualização é o tempo inteiro, né?

  
  

### **00:21:09**

  

**Mateus Malvar:** e talvez não faça sentido ficar ouvindo o tempo inteiro. E aí é um ponto importante a gente revalidar isso, esse update, eh, pô, vai ter muita atualização ali.

**Renan Santos:** Cara,

**Mateus Malvar:** Eh,

**Renan Santos:** eu eu desculpa mas acho que a gente falou disso, de fazer um evento mais específico e no fim a gente preferiu deixar um evento mais genérico.

**Mateus Malvar:** deixar o updade,

**Renan Santos:** Não sei se é,

**Mateus Malvar:** pode ser, tá? Beleza,

**Renan Santos:** não sei se era eu entendo o problema ali de dos do CBR fica ouvindo várias vezes,

**Mateus Malvar:** pode ser.

**Renan Santos:** mas eu lembro disso, tá? Aí tem que pegar a transcrição para ver se quem que tá lembrando certo. Mas eu sei que teve essa conversa.

**Mateus Malvar:** Boa, boa. Eh, o que eu ia sugerir é só a gente puxar um papo para ver o que que tá em aberto pra gente já conseguir fazer esse refinamento, porque acho que a gente já tinha discutido e deixado tudo já engatilhado, né? Então agora olhar no micro, né, igual no artefato ali para pra gente conseguir evoluir isso.

  
  

### **00:21:58**

  

**Rodolfo Ferreira De Lima:** Eu só tenho uma dúvida, eh, não sei se vocês se recordam sobre esse esse evento análisis crated, porque assim o as etapas ali em autoecity, eu entendo que elas são segmentadas, né? Então, endereço, vistoria, eh formalização, renda, enfim. Eh, essas análises crítics, é uma análise genérica de quando ele transporta por de quando ele cria a análise lá pro consultor ou ela é específica, por exemplo, é uma análise created do da etapa de endereço, sabe? Porque assim, minha preocupação é como a gente vai orquestrar chamadas para cada um deles se for algo genérico assim ou a gente teria que executar todos, sabe?

**Marcelo Rodrigues (Marcelinho):** é específico.

**Rodolfo Ferreira De Lima:** Evento genérico começ tributo. Ah,

**Marcelo Rodrigues (Marcelinho):** Você você tem uma entidade para cada estanto que inclusive vai disparar umas

**Rodolfo Ferreira De Lima:** tá bom. Entendi.

**Marcelo Rodrigues (Marcelinho):** três vezes, né? Se se as três não forem isentas,

**Rodolfo Ferreira De Lima:** Uhum.

**Marcelo Rodrigues (Marcelinho):** ele acaba disparando três vezes.

**Rodolfo Ferreira De Lima:** Entendi.

  
  

### **00:22:51**

  

**Rodolfo Ferreira De Lima:** Legal.

**Marcelo Rodrigues (Marcelinho):** Isso é só o ponto que eu ia falar é que eu acho que vale a gente conversar melhor disso aqui. Acho que falta um refinamentozinho, tá? que na minha cabeça não encaixou muito bem esse ponto ali, porque beleza, ah, verificar a sa análise se for no atua. Onde que tá isso?

**David Alves Pereira:** M.

**Marcelo Rodrigues (Marcelinho):** Hoje a lcation tá com essa essa regra, sabe? E aí, como é que ela vai saber quando preenche ou não para emitir no lon? Eu acho que aqui a gente precisa editar porque não seria L application ideal. Eu acho que autoectil los precisava puxar um pouquinho responsabilidade para ele porque é uma regra de produto, né? Não sei, precisar entender melhor.

**David Alves Pereira:** Pelo que a gente tinha conversado na LAN application lá, quando ele cria o step, ele vai criar a análise, aí tem o assign lá e a gente ia colocar o sistema, né? Então, por exemplo, pro pra análise do step de eh de endereço lá, de de endereço, não, né?

  
  

### **00:23:46**

  

**David Alves Pereira:** é de endereço mesmo. E aí a gente vai colocar o assign lá sistema. E é por isso que os que estão nulos a gente não vai atuar, porque a gente vai mexer em um específico que primeiro vai ser o de endereço e aí quando vi a gente vai ler esse step criado, eh, esse evento, né, desse dessa análise criada. E aí vai ter lá o assign do sistema e aí a partir daí a gente vai chamar IA e etc. Então assim, é só porque aí a LAN Application tinha que tá em cima do auto equity L, porque teoricamente a primeira etapa é aquela que tá dado do application, que é assinar lá, né, com quando cria o step com o ID lá da do sistema. M.

**Renan Santos:** A tua preocupação, Marcelinho, é a regra de negócio ficar na lap.

**Marcelo Rodrigues (Marcelinho):** Isso é um problema Porque assim, é que assim o o grande ponto é que eh hoje pelo que eu lembro ela cria nula nu, né? Então a saini sem a saini.

  
  

### **00:24:42**

  

**Marcelo Rodrigues (Marcelinho):** Eu acho que a LAP tá assim, se eu não me engano, hoje. Então se se chegou um step para quando ela criou um step que é do tipo backofice, a própria L application cria com a signula. Eu acho que é assim que tá hoje, se não me engano. E aí isso já é um problema, porque o CRM Brid já vai responder imediatamente a isso que tá nulo.

**Renan Santos:** Угу.

**Marcelo Rodrigues (Marcelinho):** Aí a gente colocar uma regra nela para ver, dependendo do step, eu eh não colocar nulo e eu jogar para lá, vai ser um problema, porque isso aqui é cross produto. A L application, ela não fica contrativa diferente para cada produto. Ela tem um comporto, né? A gente tem a funcionalidade lá de capabilites, mas imagina aquela funcionalidade de capabilites lá dentro como se fosse uma feure flag de novas features que a gente tá

**Renan Santos:** Ok.

**Marcelo Rodrigues (Marcelinho):** ativando. A ideia é a gente sempre que deixar tudo ligado, né?

**Maria Moreira:** O Marcelinho, eu sei que eu vou falar besteira, tá?

  
  

### **00:25:34**

  

**Maria Moreira:** Mas a gente não pode só tipo eh colocar o assini para um assin do agente da factory, tipo o e-mail genérico. E quando ele terminar, se for transbordo, aí modificar esse porque você meio que limpa, ele já estaria lá em CJ to, né, na parte do CRM Bridge. Aí eu já atribuo e depois eu tiro. Se eu os que eu não concluí, porque os que eu concluí de aprovado, reprovado ou pendente, não vou precisar fazer essa limpeza nessa mudança de usuário.

**Marcelo Rodrigues (Marcelinho):** Faz sentido. Eu acho que é uma boa solução. É aqui. O único ponto a gente vai ter que lembrar que os que a gente não tá com IA, a gente vai precisar tirar imediatamente. Então, e aí vai faltar pecinha. Então, autoilonas talvez vai responder por isso, porque a gente tem, a gente tá falando só hoje, por exemplo, vamos pegar um só, né? Mas e os outros steps de backups que hoje já estão funcionando

**Maria Moreira:** Ah, é porque lá em CRM não é por step a fila.

  
  

### **00:26:34**

  

**Maria Moreira:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** em CRM? Ele é por step, mas o problema é que eh ele só responde quando é nulo, né? Então se hoje,

**Maria Moreira:** Hum.

**Marcelo Rodrigues (Marcelinho):** pelo que eu lembro, a Ltation cria como nulo. Então ele sempre já manda o estímulo lá para CM Bridge para todos os decises.

**Maria Moreira:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Se a gente trocar, a gente trocou o comportamento para todo mundo. Então todo mundo vai primeiro uma etapa intermediári, porque eu acho que faz sentido, tá? Só a gente lembrar desse agência. E aí o sistema autoectectil vai pegar isso aí. Imagino que o ideal seria atribui para autoectilons, por exemplo. E aí autoance pega esse esse sinal, ele fala: "Pera aí, esse aqui é uma step que eu tenho que mandar para Ia?" É, eu mando para IA. Se não for, eu mesmo retiro.

**Maria Moreira:** Bora.

**Marcelo Rodrigues (Marcelinho):** Mas acho que só essa regrinha adicional no Autilan, porque aí a regra de negócio vem para autoní ela tem segmentação por produto e aí acho que fica mais tranquilo.

  
  

### **00:27:26**

  

**Marcelo Rodrigues (Marcelinho):** E a plataforma, a LAP, ela fica um pouco mais plataforma mesmo, de forma mais genérica, né?

**Maria Moreira:** Boa. No.

**Mateus Malvar:** Bom, criei um papo amanhã pra gente aprofundar em cada um dos cenários e tentar chegar numa solução e aí a gente consegue definir e sair do outro lado já.

**Marcelo Rodrigues (Marcelinho):** M.

**Yara Sampaio:** Eh, eu queria tirar uma dúvida rapidinho, mas era sobre outro assunto. Ainda quer falar um pouquinho sobre isso? Eu não sei se é o Marcelinho, Renan ou ou o R consegue me ajudar, mas eh conversando com o pessoal de formalização, eles comentaram comigo que eles só conseguem executar a política para verificar se um CP é rót ou não de forma manual na nova experiência, na nova esteira de autoequity. Eh, eu queria saber se a política roda por debaixo dos panos e a gente consegue acessar ou se realmente ela não é executada pros clientes da nova esteira. Só porque a gente tava precisando da informação desse birô se é COT ou não.

**Renan Santos:** Qual política?

**Maria Moreira:** Não, aí só para acho que até responder a Iara, a política de decisão alto fim, ela só roda quando chega na tarefa de formalização, né, ali no um pouco mais avançado.

  
  

### **00:28:45**

  

**Maria Moreira:** Ela não roda tipo quando o crédito é aprovado.

**Yara Sampaio:** Não roda quando a gente vai atuar, né?

**Maria Moreira:** Não pode ter rodado ou pode não,

**Ronaldo Dias:** Eh, Eh,

**Maria Moreira:** porque hoje o fluxo ele depende de como o comportamento do usuário vai. Eu acho que a pergunta, Iara, é, o que a gente quer saber é se tem alguma forma, se vocês sabem como checa se o CP é rotó, porque a gente sabe que esse dado vem no crivo, mas eu não sei se, por exemplo, se eles puxam de trush ou puxa de algum fornecedor direto, se vocês sabem quem é esse fornecedor,

**Renan Santos:** é fornecedor.

**Maria Moreira:** porque a gente só quer esse Да.

**Renan Santos:** É, é fornecedor, não lembro qual exatamente e pode ser que tenha mais junta, tá? Eh, bem provável que tem mais de um e a gente confie mais em um, em outro, enfim. Eh, mas hoje, se eu não me engano, é só na eh, por isso eu perguntei qual política, né? Esteira nova, a gente tem uma política que é a política de contrato, que a gente chama, que é de formalização.

  
  

### **00:29:35**

  

**Renan Santos:** Nessa ela ela absorve umas coisas da política no customer. É no Customer, que se eu não me engano tem o hot lá, não lembro qual das duas tem regra, tá? Mas essas duas só rodam no final mesmo. É final, final que a gente fala antes de ir para formalização etapa final.

**Yara Sampaio:** É tanto que eles falaram que roda manual quando quer ver.

**Maria Moreira:** É, é essa.

**Renan Santos:** Isso,

**Ronaldo Dias:** eles rodam manual quando eles estão analisando o comprovante de residência.

**Yara Sampaio:** Exato.

**Maria Moreira:** Isso.

**Renan Santos:** isso.

**Ronaldo Dias:** Eh,

**Renan Santos:** Só que ele só do manual.

**Ronaldo Dias:** porque de fato nessa Tapa em grande parte das vezes não rodou.

**Renan Santos:** Uma, mas é uma outra política, né, Ronaldo? É uma outra política que eles rodam,

**Ronaldo Dias:** Oi.

**Renan Santos:** né? Não é a política de formalização que eles rodam, de contrato que eles rodam na mão,

**Ronaldo Dias:** Não, não. Eles eles rodam exato.

**Renan Santos:** é uma outra que eles têm lá.

**Ronaldo Dias:** Mais específica, eu acredito. Tá.

  
  

### **00:30:12**

  

**Renan Santos:** Idealmente não era para precisar rodar nada manualmente. Eh, porque o que que a gente trouxe para eles, né? O a etapa de análise de comprovante de residência é só para analisar o comprovante de residência. Eh, se ele o saber se é rot ou não rot. Eu sei que ajuda na análise, né?

**Yara Sampaio:** Угуm.

**Renan Santos:** Mas a gente trouxe muito isso de que era uma análise do documento. Seó, se o documento é válido, não é válido. Qualquer outra informação vai ser pega depois na análise de formalização. Não precisa rodar agora para saber se é rote, porque vou saber depois. O que eu quero saber agora é se o comprovante é válido, se se aquele endereço é da pessoa, né?

**Maria Moreira:** Mas eles rodam a política de validação cadastral do crian, que é essa daqui também que eu Eles podem rodar toda a de formalização. Aí vai de analista para analista. Eles vão lá no plataforma do cri e roda.

**Renan Santos:** Eles têm acesso isso.

**Maria Moreira:** Só que a gente não quer rodar a política toda que não faz sentido só para fazer um crochet com informação.

  
  

### **00:31:01**

  

**Maria Moreira:** A gente só quer um dado. Mas eu tô vendo aqui a área que pega da PH3A e a gente já tem integração com a PH3A.

**Yara Sampaio:** Perfeito.

**Renan Santos:** E esse cross check que a gente fica na dúvida se deveria existir nessa etapa ou não, sabe? Eu preciso realmente ver se é hot ou não hot para comprovar o se o endereço é válido ou não, se o comprovante de endereço é válido, né? Esse que é o ponto, sabe?

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Eles têm muito isso por causa do costume,

**Marcelo Rodrigues (Marcelinho):** é que a gente é porque a gente roda sempre uma

**Renan Santos:** né, do histórico lá também.

**Marcelo Rodrigues (Marcelinho):** política primeiro nor customer, eu pelo que eu entendo, o Nor Customer que vai rodar esse tipo de análise, não é? Ela roda antes de formalização e ela rejeita o lead se tiver algum problema.

**Yara Sampaio:** Pois é, eu eu pensei Sei que poderia ter outra que que tinha rodado anteriormente tinha essa informação. Por isso que eu perguntei.

**Renan Santos:** Não, eles pediram isso.

  
  

### **00:31:43**

  

**Marcelo Rodrigues (Marcelinho):** No.

**Renan Santos:** Era uma ideia a gente criar, a gente não, né, o time de risco lá é conversar com formalização, criar uma política intermediária, especificamente para análise de residência, por exemplo, que ou eles rodariam manualmente, ou a gente criaria uma STEC para rodar uma política anterior só para ter os dados. Mas isso nunca foi feito.

**Yara Sampaio:** Mas como a gente já tá integrado,

**Maria Moreira:** E eu acho que não precisa,

**Yara Sampaio:** não precisa. Exato. Não precisa mais.

**Maria Moreira:** é porque o fluxo tá tendendo a ir pro meio agêntico,

**Yara Sampaio:** Já vai dar certo.

**Maria Moreira:** então não precisa rodar uma política com um monte de coisa para o analista. Se vai transbordar tipo uns 10% ali para eles, se tudo der certo, esperamos. Eh, e aí eles para esses 10% dá para pensar em outras alternativas e a gente vai gerar uma notazinha com todos os dados que eles precisam para validar.

**Renan Santos:** Mas vocês vão ter acesso então a algum birô que já tem essa informação?

**Maria Moreira:** A gente já tá com conexão com a PH3A para fazer a validação dos nomes dos parentes, né?

  
  

### **00:32:37**

  

**Maria Moreira:** Então a gente para olhar o comprovante de terceiros, ou seja, o Renan entrou como eh eh como lead, mas mandou o comprovante de outra pessoa. Aí a gente roda na PH3A para saber se a outra pessoa tem vínculo contigo. E aí isso aceita porque faz parte do processo de formalização. Aí a gente já pode pegar esse dado da PE3A e ver se o se esse CP também é um CEP H.

**Renan Santos:** Aí vocês pegam o PH3A sem política direto.

**Maria Moreira:** É sem a política. Tá pegando trush. Isso.

**Renan Santos:** Tá.

**Maria Moreira:** Não sei se a gente pode falar essas informações.

**Renan Santos:** É. É. Então eu nem nem vou questionar, só perguntei por dúvida, né? Aí é com vocês. Aí é com vocês. É 10. Eu tô tô olhando para orquestration aqui.

**Maria Moreira:** Ó o Aurélio ouvindo a gente. A brincadeira.

**Renan Santos:** Não, mas então é, eu falei, ah, se vocês acharem que é necessário, beleza, faz sentido. A gente também não tem essa questão do vínculo, não sei se foi feito aí, eu tava de férias, se foi feito alguma coisa do tipo lá pra residência, mas acho que ainda não, tá?

  
  

### **00:33:44**

  

**Renan Santos:** Que a gente ia abrir para comprovante de residência também ter a opção de comprovar vínculo, eh, pra pessoa mandar o documento. Então, para esse cenário faz sentido, talvez tem essa consulta a mais, né, para poder confirmar. Угу.

**Maria Moreira:** Mas é isso mesmo, tá? A gente absorveu que o time de Trush até ia fazer, daí a gente falou para eles que o a gente já tava com porque em autofim a gente já faz isso. Aí em auto equity era só colocar essa camada adicional. Só que em autofim quando como roda tudo junto é tudo em paralelo, não tem tipo minis, já tem todos os dados já foram executados, aí fica mais fácil. Aí aqui a gente conversou com com o Edu e aí ele sugeriu da gente chamar Trush Trush e rodar só os vínculos.

**Renan Santos:** Boa. Aí lá você já consegue no mesmo fornecedor pegar os outros dados que você precisa ali.

**Maria Moreira:** Ah, é, agora a gente vai ter que fazer isso.

**Renan Santos:** Beleza?

**Maria Moreira:** Давай.

**Renan Santos:** Então acho que acho que acabamos falando mais do do do da parte aqui de backups, né?

  
  

### **00:34:42**

  

**Renan Santos:** Mas bom, lembrei, tá? E, pô, faz um mês mesmo que a gente conversou com aquela mensagem, fui eu que escrevi, eu não lembrava absolutamente nada, cara. Eu nem sabia que eu tinha escrito aquilo, tal. Nossa, tdo por fora. Eh, mas acho que o artefato ali tá muito detalhado, cara. Se vocês forem fazer um refim lá, é legal talvez redesenhar,

**Rodolfo Ferreira De Lima:** É tipo,

**Renan Santos:** tá?

**Rodolfo Ferreira De Lima:** parabéns, parabéns para mim do passado, né? Fiz o artefato muito detalhado ali no, eu não sei se foi você que fez esse,

**Renan Santos:** Não,

**Rodolfo Ferreira De Lima:** né?

**Renan Santos:** esse não é meu. O a mensagem é dleack lá, mas nem sei se eu que escrevi, cara. Tô achando que eu só fui o quem levou a mensagem pra frente ali. Pode ser por isso. Enfim, eh, bom que o Marcelinho lembra de tudo aí, que importante ter galera com memora boa.

**Maria Moreira:** Boa. Obrigada, pessoal.

**Rodolfo Ferreira De Lima:** Obrigado,

**Renan Santos:** Valeu,

**Rodolfo Ferreira De Lima:** pessoal.

**Renan Santos:** galera.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Rodolfo Ferreira De Lima:** Valeu,

**Marcelo Rodrigues (Marcelinho):** pessoal. Oh.

**Victor Hugo Moreira De Souza:** Valeu, gente.

  
  

### **A transcrição foi encerrada após 00:35:38**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr