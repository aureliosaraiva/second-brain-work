# **ð Observações**  

 ago. 24, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA4MjRUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?usp=drive_web&tab=t.wqdv932fvrog) 

  
  

### **Resumo**

Reunião abordou transições operacionais, melhorias técnicas em observabilidade, arquitetura de dados e ajustes nos fluxos comerciais.  
  
**Transição e ajustes técnicos**  
A transição de responsabilidades técnicas foi realizada com sucesso. Melhorias de observabilidade e automação em CI/CD foram implementadas para otimizar o diagnóstico de falhas.  
  
**Arquitetura e persistência**  
Decidiu-se incluir o campo de taxa na tela de revisão, garantindo a exibição correta dos valores. A persistência de dados de preços aguarda confirmação da política de retenção.  
  
**Processos comerciais**  
Discutiu-se a necessidade de alinhamento sobre fluxos de cancelamento e a baixa conversão de leads. O foco será validar o processo comercial para mitigar retrabalho.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Alinhamento sobre fluxo pós-assinatura e distratos** A equipe decidiu manter o fluxo pós-assinatura atual e realizar uma reunião com as áreas de Comercial e Formalização para avaliar os riscos e o processo necessário para distratos.

  

## **Alinhada**

  - **Modo de operação do bot definido** A equipe definiu que o bot de troubleshooting deve operar apenas em modo diagnóstico, comentando análises sem executar ações automáticas, para prevenir erros operacionais.
  - **Inclusão da taxa Detran na LAP** A equipe decidiu adicionar o campo da taxa do Detran à estrutura da LAP (Loan Application Proposal) para centralizar as informações necessárias, reduzindo a dependência externa do serviço de Pricing.
  - **Priorização da entrega das pendências** A equipe priorizou a finalização das pendências atuais e revisão de PRs antes de iniciar a validação do fluxo fim-a-fim, visando desbloquear as entregas imediatas.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=47AMpZCh8PYuPBH792FlDxIWOBABMgUIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=47AMpZCh8PYuPBH792FlDxIWOBABMgUIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Gustavo Bertolino\] Atualizar investigação: Adicionar informações da investigação de OTP ao card e repassar a responsabilidade para Mariana.
  - \[Gustavo Bertolino\] Criar alertas: Desenvolver alertas de monitoramento para aumentar a cobertura sobre os pontos identificados na semana.
  - \[Gustavo Bertolino\] Atualizar LAP: Incluir o campo de taxa Detran na aplicação para garantir a persistência dos dados.
  - \[Renan Santos\] Migrar tarefas: Mover as atividades em andamento do Sniper para o novo épico criado.
  - \[Renan Santos\] Configurar board: Finalizar a configuração do board para facilitar o acompanhamento das tarefas do Sniper.
  - \[Renan Santos\] Incluir Mariana: Adicionar Mariana ao grupo de orquestração do Sniper.
  - \[Mariana Munari\] Finalizar skeleton: Concluir a implementação da tela de skeleton e realizar a integração necessária.
  - \[Marcelo Rodrigues (Marcelinho)\] Revisar refluxo: Analisar o relatório do teste de refluxo automático e submeter o código para review.
  - \[Renato Filippelli\] Discutir persistência: Abrir uma discussão para debater a estratégia de persistência de dados no serviço de Pricing.
  - \[Vinicius Rodrigues\] Validar orquestração: Realizar testes de validação ponto a ponto no fluxo do orquestrador com os novos passos de contrato.
  - \[Tatiana Nogueira\] Reunir Equipe Comercial: Marcar uma reunião com a equipe comercial para alinhar o processo de fluxo após a assinatura de crédito e verificar possíveis problemas com distratos.
  - \[Tatiana Nogueira\] Refinar Histórias: Incluir a história dos débitos veiculares no planejamento e fornecer o link para o time e para a CJ Tools.
  - \[Tatiana Nogueira\] Mapear Pendências: Mapear os pontos pendentes mencionados na sexta-feira para encaixá-los no cronograma de entregas.
  - \[Tatiana Nogueira\] Alinhar Consultor: Conversar com Ana para verificar a disponibilidade e a dedicação do consultor nas atividades da esteira atual.

  
  

### **Detalhes**

  - **Investigação de OTP e Transferência de Conhecimento**: GUSTAVO BERTOLINO e MARIANA MUNARI alinharam a transição da investigação de OTP. GUSTAVO está finalizando suas atividades e passou a documentação técnica e as tarefas do escopo para MARIANA, que assumirá a continuidade da análise ([00:00:06](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.yjwpuh3rqake)).
  - **Organização do Sniper**: RENAN SANTOS criou um novo épico (\#810) para organizar as tarefas de sustentação do Sniper. Ele também está configurando um quadro para facilitar o acompanhamento das atividades e criou um arroba de equipe para centralizar as comunicações relacionadas ao Sniper ([00:01:37](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.hy85m8a0hmow)).
  - **Atualização de UI**: MARIANA MUNARI está finalizando a tela de layout, que utiliza um componente de skeleton para carregamento de dados do back-end. A tarefa está em revisão e a integração com o endpoint, que está sendo desenvolvido por MATEUS ALCOVA, será o próximo passo ([00:02:45](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.qpkyr95516m)).
  - **Monitoramento e Ferramenta de Troubleshooting**: MARCELO RODRIGUES (MARCELINHO) implementou um robô para realizar análises preliminares de alertas e auxiliar no troubleshooting. O robô está em fase de aprendizado e não deve executar ações automáticas, pois ainda apresenta falhas de precisão e verbosidade ([00:03:51](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.k1ves080oe20)).
  - **Observabilidade e Logs**: MARCELO RODRIGUES (MARCELINHO) identificou que a observabilidade atual é insuficiente, com falta de logs detalhados sobre erros. Ele enviou um pull request (PR) ajustando o log no AutoT L para expor o tipo de erro, o que permitirá uma melhor atuação do robô de análise ([00:05:32](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.3o89k8hmovk1)) ([00:09:05](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.jiquysd5d0r7)).
  - **Melhorias em CI/CD**: MARCELO RODRIGUES (MARCELINHO) implementou melhorias no CI relacionadas aos testes de pressão, incluindo o cancelamento automático de retentativas para evitar gasto desnecessário de processamento e a implementação de timeout para interromper processos problemáticos ([00:05:32](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.3o89k8hmovk1)).
  - **Análise de DLQ (Dead Letter Queue)**: RENAN SANTOS questionou o alto volume de mensagens em DLQ. GUSTAVO BERTOLINO e RENATO FILIPPELLI esclareceram que, apesar de o final de semana ter sido estável, houve um volume significativo de erros durante a semana devido a time outs. MARCELO RODRIGUES (MARCELINHO) adicionou logs para expor o tipo de erro, permitindo que o robô de análise identifique melhor as causas ([00:07:19](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.prdhzpa2oeba)).
  - **Automação de Reprocessamento**: O time discutiu a possibilidade de automatizar o reprocessamento de políticas, evitando o envio para quarentena. GUSTAVO e MARCELO concordaram em explorar a implementação de lógicas (como condicionais no código) para reencaminhar mensagens automaticamente, em vez de depender de intervenção manual ou tickets ([00:10:02](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.yikez1c3bxb2)).
  - **Endpoints de Dados e Pricing**: MATEUS ALCOVA criou um endpoint específico para os dados de "drawer" (valores e taxas) para evitar dependência direta do serviço de Pricing na tela principal, mitigando impactos em caso de indisponibilidade ([00:11:33](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.6pocg779nz5d)).
  - **Persistência de Dados de Preço**: Houve uma discussão arquitetural sobre onde armazenar dados de taxas do Detran. MATEUS ALCOVA, RENAN SANTOS e GUSTAVO BERTOLINO debateram se os dados devem ser replicados na LAP (Low Application Proposal) ou se o sistema deve sempre buscar no Pricing. A equipe decidiu que precisa confirmar com o time de Pricing se a retenção dos dados é eterna ou limitada, o que ditará se será necessária a persistência na LAP para fins de auditoria ([00:13:49](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.lkivic40bg5u)).
  - **Ajustes na LAP para Taxas do Detran**: A equipe definiu que, independentemente da decisão sobre persistência de longo prazo, a LAP passará a incluir o campo de taxa do Detran para compor o valor final na tela de revisão, garantindo a visualização correta para o cliente ([00:18:41](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.o6opy8dkqs8c)) ([00:21:48](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.tivbz8shxs5r)).
  - **Validação de Fluxo e Testes**: VINICIUS RODRIGUES e MATEUS ALCOVA planejaram a validação ponto a ponto do novo fluxo de orquestração. Eles utilizarão dados mockados na tela para destravar os testes e garantir que o fluxo funcione antes da implementação final em produção ([00:23:51](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.peofsv4bjkdg)).
  - **Gestão de Débitos**: RENAN SANTOS apresentou a pauta de refinamento, que incluirá cadastro, edição e exclusão de débitos. Foi discutido que, caso o valor do débito seja superior ao valor solicitado, o sistema deve aplicar uma trava de segurança, marcando o passo como aprovado, mas com cautela para evitar erros, já que a política automatizará esse processo no futuro ([00:30:16](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.ur3s8thzzz5e)).
  - **Formalização e Distratos**: RONALDO DIAS e TATIANA NOGUEIRA expressaram preocupação sobre o fluxo pós-assinatura de contrato e o processo de distrato (cancelamento). O time precisa alinhar com o time comercial os custos e os procedimentos manuais necessários para cancelar contratos já assinados quando o cliente desiste ou se identifica uma incompatibilidade, como consórcio ([00:32:59](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.dfohac947mau)).
  - **Processo Comercial**: A equipe discutiu se seria viável solicitar o boleto antes da assinatura do contrato para evitar retrabalho, mas reconheceu o risco de expiração do boleto. TATIANA NOGUEIRA agendará uma reunião com o time comercial para validar o processo ponto a ponto e verificar a viabilidade de alterações no fluxo ([00:44:19](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.coovbkz9ulfc)) ([00:47:52](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.fiikuu5ceg15)).
  - **Conversão de Leads e Abandonos**: RONALDO DIAS pontuou que a conversão de leads está em 2%, abaixo da projeção de 4%. RENAN SANTOS sugeriu que a equipe de atendimento precisa estar mais dedicada, pois o volume de leads abandonados é alto (acima de 100), e a equipe atual não consegue cobrir todo o horário necessário (08h às 20h) ([00:50:26](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.up5kh4ow03ee)) ([00:53:24](https://docs.google.com/document/d/1j6FAstwuphajnJQejG6BMSWLGmSOpbmVJ9bPNI2HZBw/edit?ouid=108913238464406425154#heading=h.iwwzh3p7lgzv)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=47AMpZCh8PYuPBH792FlDxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 24, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:06**

  

**Renato Filippelli:** Ja.

**Gustavo Bertolino:** Bom, vou começar por mim aqui. Eh, essa da investigação ali do OTP, vou passar paraa Mari. eh consegui juntar mais coisas aqui a por meio do do Cloud, mas nada conclusivo ainda. Eu vou adicionar lá no card e aí já passo pra Mari ali. A gente fez um passagem de conhecimento na sexta e ah passei a doc ali do do que tem de sniper, das tarefas do escopo e aí a Mari já tá familiarizada ali.

**Marcelo Rodrigues (Marcelinho):** Так.

**Gustavo Bertolino:** Então é, ã, acho que ela tem com tem uma última tarefa ali em code review. Aí eu vou dar o contexto para ela aqui, para ela pegar essa tarefa. E aí os alertas eu vou criar também para deixar eh disponíveis ali e ahã e a gente já ter esse essa cobertura um pouquinho melhor ali de algum de alguns pontos que eu peguei na semana de sniper.

**Ronaldo Dias:** Só falando de OTP, o OTP foi mal no final de semana, hein, galera. Não sei se tem alguma coisa, mas foi baixo. Acho que vale vale dar continuar investigando mesmo.

**Renan Santos:** Boa. Eh, só indo pro assunto do sniper ainda, tá? Essa semana vai ser a Mari, então Gustavo finaliza a semana dele, a Mari inicia.

  
  

### **00:01:37**

  

**Renan Santos:** Eu criei um épico, tá? Pra gente organizar tesques que o sniper tá puxando, tesques de sustentação, que a gente tá chamando ali, tá? Aí, Gustavo, dá para migrar essas tesques ali tuas que estão em andamento, as que foram concluídas, não precisa, o que tá em andamento, dá para migrar já para esse époco novo. Eh, depois eu vou eu vou criar um board também que eu já tô fazendo aqui, só tem que configurar ele, né, para ficar mais fácil para quem está como sniper olhar as testes que estão ali, fica mais fácil de de acompanhar. Mas pelo é já é um é um caminho. Deixa eu só mandar o link dele aqui para claro, mas é o 810 aqui, tá?

**Gustavo Bertolino:** O arroba de de sniper você não criou ainda,

**Renan Santos:** E a gente já criei também.

**Gustavo Bertolino:** né?

**Renan Santos:** Ele é, deixa eu pegar aqui, por é orchestration slide, esse @ aqui, eu vou incluir agora a Mari nele.

**Gustavo Bertolino:** Boa.

**Renan Santos:** E aí quando tiver alguma coisa direcionada pro sniper, vocês podem usar esse arroba daí, tá? Porque sniper ali, fica mais fácil da gente até para outras pessoas, outros times quando forem ver marcarem a pessoa certa, né?

  
  

### **00:02:45**

  

**Renan Santos:** Pra gente não ficar marcando sempre para roubando

**Gustavo Bertolino:** Mhm.

**Renan Santos:** individual.

**Gustavo Bertolino:** Boa. Bom, passar pra aqui, depois volto pro pro Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Так.

**Mariana Munari:** Bom dia,

**Gustavo Bertolino:** Bom

**Mariana Munari:** tá em review, já tá subindo para prodar a tela do a parte do

**Gustavo Bertolino:** dia.

**Mariana Munari:** layout mesmo. É um skeleton para quando carregar os dados do back end carrega, né? No caso,

**Renan Santos:** M.

**Mariana Munari:** eu já vou finalizar ela. E essa que tá em desenvolvimento, ela é o pai das subtestes que eu tava puxando, né, de layout. E aí eu acho que só vai faltar fazer a integração com o back end, né, com com o point que Mateus tá criando,

**Renato Filippelli:** M.

**Mariana Munari:** que aí eu acho que essa parte eu não vou conseguir pegar. E aí eu tô olhando as documentações do sniper lá também,

**Gustavo Bertolino:** Boa.

**Mariana Munari:** já tá tudo configurado e aí vou seguir com isso agora. É iso.

**Gustavo Bertolino:** Boa. Vai lá,

**Marcelo Rodrigues (Marcelinho):** Eh, bom, percebi que tinha bastante coisa ali pegando fogo ali de alertas, né?

  
  

### **00:03:51**

  

**Gustavo Bertolino:** Marcelinho.

**Marcelo Rodrigues (Marcelinho):** a gente ainda tá com algumas instabilidades assim ainda e é não é de alerta, não é instabilidade de alerta, é da do próprio ambiente mesmo que a gente precisa acertar, que até então a gente não tava monitorando muito bem, agora a gente evoluiu e tá pegando esses detalhezinhos aí para ajustar, tá? Eh, aí a gente conversou na sexta lá, né? Tava conversando com o Renan ali numa trad. Eh, eu montei um botezinho aqui para ajudar a gente com esses troubl shooting. Então, ele já faz uma pré-análise, né? Então, quando a minha máquina tiver ligada, ele escuta lá e já posta ali, tá? A gente tá tá ali no início, depois a gente vai aprendendo, ver se fizer sentido, a gente pode até ver e migrar para isso daí, pro negócio na no na nuvem mesmo aí, sei lá.

**Gustavo Bertolino:** É, e começar a filtrar também, né, Marcelinho, por exemplo,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Gustavo Bertolino:** coisas que são em disponibilidade temporária. daria para já tentar reprocessar um fazer um redrive, né?

  
  

### **00:04:53**

  

**Gustavo Bertolino:** Pensar em coisas assim

**Marcelo Rodrigues (Marcelinho):** isso é isso é ver algumas coisas,

**Gustavo Bertolino:** também.

**Marcelo Rodrigues (Marcelinho):** mas só que acho que assim, como tem muita coisa pra gente tocar, vamos ser bem criterioso nisso, né? Qual o passo? Então, por isso que eu esse, esse robozinho ele não faz nada,

**Gustavo Bertolino:** Sim.

**Marcelo Rodrigues (Marcelinho):** inclusive, ele só comenta ali. Olha, eu o que eu pré-analisei foi isso, então porque é muito inicial, né?

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Melhor a gente não fazer nenhuma ação com ele.

**Gustavo Bertolino:** Sim. E até porque ele errou em algumas lá, né? Ele falou que não precisava fazer nada e eu tive que fazer o redrive

**Marcelo Rodrigues (Marcelinho):** Isso é, na verdade,

**Gustavo Bertolino:** lá.

**Marcelo Rodrigues (Marcelinho):** ele foi meio esquisito ao que ele falou ali. Se você olhar ali no detalhe, ele fala para não faça nada, mas logo depois ele fala:

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** "Olha, analise e faz o rey drive". Caramba, não faz nada, eu analisa e faz drive.

  
  

### **00:05:32**

  

**Marcelo Rodrigues (Marcelinho):** Então ficou meio, tem alguns detalhes tá no prompt

**Gustavo Bertolino:** Ah, é,

**Marcelo Rodrigues (Marcelinho):** mesmo.

**Gustavo Bertolino:** tá muito verboso e ele tem que ser mais preciso, né? Tipo, e coerente,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Mas o um dos problemas que eu peguei é porque a gente não tem log suficiente. Nossa observabilidade tá ruim. Tem logs lá falando:"Olha, deu erro, tá? E aí, qual o ID da LAAP? O que que foi o erro?", entendeu? Então, eu já mandei um PR também até ajustando isso em AutoT L. Eu acho que essas também são iniciativas que a gente tem que ter como sniper, tá?

**Gustavo Bertolino:** Boa.

**Marcelo Rodrigues (Marcelinho):** Eh, bom, esses daí são os que estão ali por fora ali.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** E aí tiveram dois itens aí, que são esses daí de do CI, que é um hardening ali que surgiu, né, de dois pontos. Como eu tava com os tokens, eles vencem tipo semanais, né, e eu tava com ele sobrando e já pedi para ele adiantar essas duas tescas, tá?

  
  

### **00:06:18**

  

**Marcelo Rodrigues (Marcelinho):** que seria de melhoria do CI relacionado ao pressure test, que é para cancelar se você tiver retentativa, né? Ah, mandei, disparei uma nova versão, ele cancela anterior para não ficar gastando processamento à toa, né? Então ele já faz isso automático. E a outra é do de colocar um time out, porque se der algum problema lá, putz, é bom parar a e não ficar processando na tua também, tá? Na verdade, desculpa, esses dois são lá de cima. A de baixo que é diferente é rodar o teste do C pressure, porque o o pressure tem tem uma a ele tem um teste unitário dele do do próprio eh gerador de relatório e tudo mais. E isso daí não tava do CI, tá? Então isso daí também implementa. Aí eu tô tocando agora, tá? Mas a minha prioridade que eu tô olhando mesmo é aquela questão do refluxo automático que eu já fiz o teste aqui, tá rodando, já tá dando apontando a falha, né, naquela pegada TDD, né, a gente nem implementou ainda. Ele tá mostrando que tá falhando esse cenário porque não foi implementado.

  
  

### **00:07:19**

  

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** Eu só vou dar uma olhada mais no detalhe no relatório se tá redondinho e já coloco para review, tá?

**Gustavo Bertolino:** de olhar mudanças da LAP e o orquestrador reagir, né? É isso que você tá falando,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Gustavo Bertolino:** né?

**Renan Santos:** Eu

**Marcelo Rodrigues (Marcelinho):** esse mesmo que a gente não implementou nada ainda no workflow,

**Gustavo Bertolino:** Tá.

**Marcelo Rodrigues (Marcelinho):** não mexi de propósito mesmo, a gente não vai implementar agora.

**Gustavo Bertolino:** Uhum.

**Renan Santos:** tirando uma dúvida só rapidão, não sei se é rápido, se se foi demorar muito, não posso, tá? Eh, essa mensagem cai para DLQ, a gente tá com bastante erro disso, é algo que dá para evitar. Por que que a gente, tipo, tem muito disso acontecendo? Eu entendo que quando cai essa manual, né? Eh, tem alguma configuração, alguma figura que a gente pode fazer para eh evitar que isso

**Gustavo Bertolino:** Eh,

**Renan Santos:** aconteça?

**Gustavo Bertolino:** teve alguns, teve muita DLQ ali, acho que de alguma política de isenção, não sei se é de renda. Eh, o Renato pode dar mais contexto que ele fez vários redrives ali também, mas eu acho que é questão de e foram muitos por conta de time out.

  
  

### **00:08:19**

  

**Gustavo Bertolino:** Então, talvez pegar esses essas mensagens, ver que realmente deu time out, a ver a quantidade e aí tentar conversar com 10 para ajustar o timeout deles lá.

**Renan Santos:** Tá, não era só, era rápido mesmo, só para entender ali o que foi bastante mesmo, né, nessa, nesse final de semana.

**Gustavo Bertolino:** Sim,

**Renato Filippelli:** Esse final de semana não.

**Renan Santos:** Beleza.

**Renato Filippelli:** Acho que durante a semana sim.

**Gustavo Bertolino:** mas durante a semana sim,

**Renato Filippelli:** Ah,

**Gustavo Bertolino:** né?

**Renato Filippelli:** tá,

**Marcelo Rodrigues (Marcelinho):** durante a semana.

**Gustavo Bertolino:** Mas no final de semana você teve,

**Renato Filippelli:** entendi.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** você fez vários drives ali de uma ou duas mensagens,

**Renan Santos:** É que eu eu é eu vi no sábado algumas mensagens aqui,

**Gustavo Bertolino:** Renato.

**Renan Santos:** tipo ontem e sábado.

**Gustavo Bertolino:** Sim.

**Renato Filippelli:** Ah, não, foram duas só.

**Renan Santos:** Kin

**Renato Filippelli:** Mas durante a semana realmente aconte tá acontecendo direto, mas final de semana foi tranquilo. M.

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** Eh

**Marcelo Rodrigues (Marcelinho):** uma melhoria que eu mandei foi essa justamente, tá?

**Mateus Alcova:** Ja.

  
  

### **00:09:05**

  

**Marcelo Rodrigues (Marcelinho):** Que tava com log meio ruim relacionado a

**Renan Santos:** Então, ah, tá.

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** É porque eu tô falando pelo log, tipo, pô, a gente teve três, 4 5 6 C no domingo.

**Marcelo Rodrigues (Marcelinho):** Uhum. Isso.

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** Mas aí que acontecia, o o robozinho lá, ele não conseguia falar exatamente por que aconteceu isso. A gente ficava no escuro, entendeu? Aí esse adicionei lá um log e mandei uma uma mandei na sexta-feira mesmo para expor o error type no log. Então o robô agora ele vai saber qual foi o erro da DLQ.

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** Agora ele vai conseguir dar uma resposta melhor ali.

**Gustavo Bertolino:** Via log não entra inspecionando a mensagem, né?

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** É isso. Vai, vai dar um adianto pro para Iá mesmo.

**Marcelo Rodrigues (Marcelinho):** Totalmente.

**Gustavo Bertolino:** M.

**Renato Filippelli:** A Tati tinha comentado quando a gente puxou esse esquema aí de DLQ, né, de fazer o redrive aqui, o pessoal de Atelió fez alguma automação.

  
  

### **00:10:02**

  

**Renato Filippelli:** Não sei, eu não cheguei a explorar isso.

**Gustavo Bertolino:** Eu

**Renato Filippelli:** Eu não sei se você chegou a conversar com com alguém sobre isso, Marcelinho, mas talvez já tenha alguma coisa, não sei se é cloud ou alguma aplicação que faça isso.

**Marcelo Rodrigues (Marcelinho):** Não.

**Gustavo Bertolino:** acho que é para reprocessamento de políticas, Marcelinho, que o pessoal a partir de alguns tickets lá, por exemplo, que eles recebem,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** tem uma automação já para fazer o reproçamento,

**Marcelo Rodrigues (Marcelinho):** sim.

**Gustavo Bertolino:** por exemplo, da política mesa, quando o pessoal lá da equipe de crédito tu precisa fazer análise manual, né? Acho que esse é um exemplo.

**Ronaldo Dias:** Mas dá para fazer com base alerta também, né?

**Gustavo Bertolino:** Vai. Exato. Dá para expandir isso em em outras frentes, né? Por exemplo, olhando

**Marcelo Rodrigues (Marcelinho):** É, então, mas aí aí é que tá.

**Gustavo Bertolino:** alertas.

**Ronaldo Dias:** Eh,

**Marcelo Rodrigues (Marcelinho):** Eu acho que é vale a gente depois parar e entender melhor, porque qual que é a diferença da gente já não mandar reprocessar esse negócio, sabe? Tipo, para que porque a rotina lá no quando vem a resposta do 10, a gente tá colocando em quarentena, né?

  
  

### **00:10:58**

  

**Marcelo Rodrigues (Marcelinho):** Uma dele que em quarentena. Por que disso daí?

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Então, já que a gente vai reprocessar, então a gente bota lá para mandar reprocessar direto,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Gustavo Bertolino:** dependendo do erro, né? Aí a gente, por isso que tem a o goleiro ali da da quarentena,

**Marcelo Rodrigues (Marcelinho):** Isso. Exato. Isso,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** exato. Por exemplo, se for eh coisa, você pode botar um if ali naquele código mesmo.

**Gustavo Bertolino:** Sim, sim.

**Marcelo Rodrigues (Marcelinho):** Aí ele bota na fila em vez de botar na quarentena.

**Gustavo Bertolino:** É.

**Marcelo Rodrigues (Marcelinho):** Acho que dá pra gente explorar mais esse lado aí,

**Ronaldo Dias:** B

**Marcelo Rodrigues (Marcelinho):** porque é assim, é complicado, porque lá no catelhor é outro mundo, lá a gente realmente tem mais outras limitações. Aqui não é mais simples a infra, a gente consegue fazer essas outras coisas,

**Gustavo Bertolino:** Uhum. É,

  
  

### **00:11:33**

  

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** o que eu sei de lá é que eles fizeram alguma automação a nível de ticket do giro. A partir desse ticket eles rodam algum reprocessamento, tá?

**Marcelo Rodrigues (Marcelinho):** Isso. Então, mas aí precisa de ticket de alguém, entendeu? Esse é o problema.

**Gustavo Bertolino:** É isso.

**Marcelo Rodrigues (Marcelinho):** Alguém precisa abrir lá.

**Gustavo Bertolino:** É.

**Marcelo Rodrigues (Marcelinho):** Não faz sentido isso. Na estera nova a gente não deveria ter. O sistema tinha que agir sozinho. Se der.

**Renan Santos:** M.

**Mateus Alcova:** Boom, pessoal,

**Gustavo Bertolino:** Boa.

**Mateus Alcova:** eh do meu lado,

**Gustavo Bertolino:** Vai lá,

**Mateus Alcova:** então, eh,

**Gustavo Bertolino:** Mat.

**Mateus Alcova:** eu passei para C review o end point da tela, né, de revisão. Eh, ficou um PR grande, eu dividi em dois PRs aqui. Eh, e aí teve alguns pontos que eu trouxe também sobre eh mascarar alguns dados sensíveis ali. Aí tem uma discussão rolando sobre isso por hora, mas eu tô seguindo eh essa parte eh sobre o sobre aquela questão do da taxa do Detran, que a gente descobriu na sexta que é só Price que retorna esse dado e esse dado só é mostrado na no drawer.

  
  

### **00:12:39**

  

**Mateus Alcova:** Eu optei por criar um end point apenas pros dados do drawer, eh, que é o, eh, veja os valores e a CIT, né, todas as todas as taxas ali pro pro cliente, né? Então, essa de baixo da direita é CT, CIT. Boa. Eh, e aí, basicamente, por que que eu fui nessa linha de raciocínio, tá? Mas para não depender de Price na tela principal, então se Price cair alguma vez ou algo do tipo, a gente não tem algum erro ali na tela principal, porque a gente juntou tudo, né? Eh, só iria falhar a parte do entendores, né? Eh,

**Gustavo Bertolino:** É,

**Mateus Alcova:** seria mais por isso mesmo.

**Gustavo Bertolino:** e só para explicar também, pode concluir,

**Mateus Alcova:** Não pode falar,

**Gustavo Bertolino:** Mat. É, e a gente tá indo em Price porque esse dado em si,

**Mateus Alcova:** Gozmo.

**Gustavo Bertolino:** pelo que a gente viu, não tá armazenado na LAP, tá? Então, a gente tá buscando os dados de pricing para obter esse esse valor de de Detran aqui. Aí vocês, se vocês enxergarem algum cenário, a gente pode pode estressar também, tá?

  
  

### **00:13:49**

  

**Gustavo Bertolino:** Algum outro cenário para obter esses dados.

**Renato Filippelli:** Hoje a gente tem a low application coms.

**Gustavo Bertolino:** É, mas lá não tem. A gente poderia armazenar,

**Renato Filippelli:** Não.

**Gustavo Bertolino:** uma alternativa seria armazenar esses dados de Detran também nessa nesse recurso, né?

**Renato Filippelli:** É, eu entendo que deveria estar ali sim, cara.

**Gustavo Bertolino:** para quem certo.

**Renato Filippelli:** Para mim não

**Renan Santos:** uma dúvida aí,

**Gustavo Bertolino:** É, aí tem que ver se faz sentido não guardar esse dado lá,

**Renato Filippelli:** faz.

**Gustavo Bertolino:** porque se,

**Renan Santos:** por, desculpa, só uma dúvida arquitetural de Lap ali,

**Gustavo Bertolino:** tipo,

**Renan Santos:** por que que para e asset a gente não guarda dados básicos só o ID e para price a gente cola os dados ali, porque historicamente a gente já colava, porque se eu quero dado de asset,

**Gustavo Bertolino:** talvez. É,

**Renan Santos:** eu vou na lap e pego o asset e bato em asset. Para pur eu bato em person.

**Gustavo Bertolino:** é,

**Renan Santos:** Por que que para price eu não bato em price igual os outros

**Mateus Alcova:** Tive essa dúvida também,

**Renan Santos:** assim?

**Mateus Alcova:** né?

  
  

### **00:14:42**

  

**Gustavo Bertolino:** porque eu acho que é por uma razão histórica mesmo de alguns dados serem passados abertos ainda paraa esteira antiga, por exemplo. Agora,

**Renato Filippelli:** Cara, é um bom ponto

**Gustavo Bertolino:** tipo,

**Renato Filippelli:** Provocação.

**Gustavo Bertolino:** a gente poderia pegar a foto da simulação a partir do price mesmo, não? Yeah. Eu não precisaria se embasar para esses dados aqui, Mateus. A gente poderia também buscar pelos pelos pelo price ID, né?

**Ronaldo Dias:** Eu acho que tem um

**Gustavo Bertolino:** Porque a essa simulação ela já foi registrada, já foi

**Ronaldo Dias:** ponto,

**Mateus Alcova:** Ja.

**Ronaldo Dias:** tá, galera? Eh,

**Gustavo Bertolino:** gravada.

**Ronaldo Dias:** posso estar com uma lembrança equivocada, mas eu acho que os dados de pricing não tem persistência eterna.

**Gustavo Bertolino:** Hum.

**Ronaldo Dias:** Eu já ouvi uma coisa desse tipo,

**Mateus Alcova:** Caraca.

**Gustavo Bertolino:** Eu acho que eu acho que isso mudou,

**Ronaldo Dias:** não é?

**Gustavo Bertolino:** viu?

**Marcelo Rodrigues (Marcelinho):** É, eu acho que tem,

**Gustavo Bertolino:** É,

**Ronaldo Dias:** Mudou.

**Marcelo Rodrigues (Marcelinho):** viu, Ronaldo,

**Renan Santos:** Ele veio com o próprio.

**Marcelo Rodrigues (Marcelinho):** porque lá na história antiga a gente usa isso,

  
  

### **00:15:27**

  

**Gustavo Bertolino:** eu acho que o pricing ID é justamente para isso, para para que para qualquer BU ele consiga ter uma foto daquela simulação que a BU

**Marcelo Rodrigues (Marcelinho):** tá?

**Ronaldo Dias:** Então, mas eu lembro de algumas discussões deles terem se dado por um

**Gustavo Bertolino:** fez.

**Ronaldo Dias:** tempo. Eu confirmaria com Price.

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** mas o nosso caso é uma semana.

**Gustavo Bertolino:** é uma semana.

**Ronaldo Dias:** Eu confirmaria confirmaria com Price.

**Gustavo Bertolino:** Não, acho que eles não vão deletar o dado em uma semana,

**Marcelo Rodrigues (Marcelinho):** É.

**Ronaldo Dias:** Ah,

**Gustavo Bertolino:** entendeu?

**Ronaldo Dias:** não, não, agora, né, gente? Mas sei lá,

**Renan Santos:** Não, mas é histórico.

**Ronaldo Dias:** imagina que daqui a pouco volta um top, que a gente vai querer um return, a gente vai querer aproveitar informação. Aí eu não sei se essa essa retenção deles ou até para uma auditoria futura.

**Marcelo Rodrigues (Marcelinho):** Mas mesmo top a gente tem que chamar de novo porque a data vai mudar, a taxa é nova,

**Ronaldo Dias:** É, aqui eu dei um exemplo, mas,

**Renan Santos:** Mas é para saber o que foi usado,

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** por exemplo, uma auditoria,

  
  

### **00:16:13**

  

**Renan Santos:** né?

**Ronaldo Dias:** alguém quer saber as condições que que tava três anos atrás,

**Renan Santos:** Acontei que aquele cliente teve.

**Ronaldo Dias:** vai ter isso.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** Isso.

**Marcelo Rodrigues (Marcelinho):** mas tem na lap, né?

**Ronaldo Dias:** Aí a gente tem que garantir replicando.

**Marcelo Rodrigues (Marcelinho):** Não tem lá lá para

**Renan Santos:** Isso. Mas esse é o ponto que é o é

**Marcelo Rodrigues (Marcelinho):** escrito.

**Ronaldo Dias:** E se não replicar? Que a proposta era não replicar.

**Renan Santos:** replicado.

**Ronaldo Dias:** Se para não replicar pr tem que ter uma falta

**Marcelo Rodrigues (Marcelinho):** Ah, entendi. Ponto. É,

**Ronaldo Dias:** eterna.

**Marcelo Rodrigues (Marcelinho):** é o certo era ter lá, né?

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** Porque eles são donos da informação realmente.

**Ronaldo Dias:** É.

**Renan Santos:** É,

**Gustavo Bertolino:** É,

**Renan Santos:** eu confirmaria isso primeiro. Então, só o que o Renato falou ali, tá? Eh, eu não sei nem se precisa de débito, cara. mais uma dúvida com eles lá mesmo para para confirmar essa questão de se pricing persiste isso

**Gustavo Bertolino:** Eu

**Renan Santos:** eternamente.

  
  

### **00:16:46**

  

**Renan Santos:** Se não persiste eternamente, aí a gente decide aqui o que que é melhor para lá para ele tá ter os dados. Era mais uma provocação mesmo, tá? A gente veio ping, enfim, mas para agora eu deixaria como tá até a gente decidir, tá? Porque se a gente vai ter dados na Lap, então a gente outros dados que a gente precisa já para LAP,

**Mateus Alcova:** Так,

**Renan Santos:** sabe?

**Renato Filippelli:** É, eu ia dar essa estratégia. Não faz sentido por algumas informações a gente bater em pren que a gente não bate hoje, sabe?

**Mateus Alcova:** só por conta do do campo ali do Detran mesmo, sabe, pessoal?

**Renan Santos:** É só isso que falta

**Vinicius Rodrigues:** Ó, na na discussion é o que é o que é o que trouxeram mesmo,

**Renan Santos:** agora.

**Vinicius Rodrigues:** tá? porque não não ficava armazenado lá eh represado em pricing, mas isso foi em 2024, tá? Então,

**Renato Filippelli:** Ah.

**Vinicius Rodrigues:** talvez hoje isso Pricingon já armazene essas simulações por mais tempo. No.

**Renan Santos:** É que eu me lembre foi 2025, tá? e passou a ter price enging. Não pode ser isso

  
  

### **00:17:49**

  

**Gustavo Bertolino:** É,

**Renan Santos:** mesmo.

**Gustavo Bertolino:** inclusive a aquele fluxo que a gente construiu de BSP contracts pro legado usar e o IBSP ter a capacidade de bater, comprar e Yeah. de buscar a foto da simulação. Foi um dos primeiros fluxos que usou para ID, porque BSP vai lá e busca o a simulação pelo prende, ele não busca os dados ali.

**Renato Filippelli:** consignado. Eu já usava.

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Então é,

**Gustavo Bertolino:** então isso é

**Marcelo Rodrigues (Marcelinho):** e a integração com BSP Cont que passa, não é?

**Gustavo Bertolino:** exato.

**Marcelo Rodrigues (Marcelinho):** É esse esse fo que você falou,

**Gustavo Bertolino:** A gente passa para sendir para

**Marcelo Rodrigues (Marcelinho):** né? Então, então assim, deveria ser algo de auditoria mesmo,

**Gustavo Bertolino:** eles.

**Marcelo Rodrigues (Marcelinho):** mais persistido ali.

**Renan Santos:** Boa. Mas mas é vale vale confirmar, acho que pode ser slack mesmo, algum canal lá do time de Pricing, só para bater essa dúvida aí e sabendo se persiste eternamente aí a decisão é mais nossa, tá? se a gente armazena aqui ou se a gente segue sempre pelo

**Gustavo Bertolino:** Mhm.

  
  

### **00:18:41**

  

**Renato Filippelli:** Eh É, acho que vale avaliar mais alto nível os impactos.

**Renan Santos:** price,

**Renato Filippelli:** Eu vou deixar anotado pra gente abrir uma discussão disso para revisitar esse tema. Pode

**Renan Santos:** pode ser, mas daí por hora acho que resolve trazendo o campo para trazendo o campo de taxa lá,

**Gustavo Bertolino:** É,

**Renato Filippelli:** ser.

**Gustavo Bertolino:** e o resto pega da lap mesmo,

**Renan Santos:** para

**Gustavo Bertolino:** certo?

**Renan Santos:** lá

**Gustavo Bertolino:** Aí depois a gente evoluindo, a gente volta para esse para para uma possível correção,

**Mateus Alcova:** Ah.

**Renan Santos:** não,

**Gustavo Bertolino:** certo?

**Renan Santos:** eu traria o campo que falta pra lap também pegaria tudo da

**Renato Filippelli:** Ja.

**Gustavo Bertolino:** Ah,

**Renan Santos:** lápida.

**Gustavo Bertolino:** entendi. Então vai ter que meter um ajuste no backend ali.

**Renan Santos:** Isso

**Mateus Alcova:** Quem faria esse papel é o low application proposal.

**Renan Santos:** é o para esse campo propôel é que tem dois cenários, né? A gente tem o proposal pleno lá,

**Mateus Alcova:** Ага.

**Renan Santos:** quem faz a primeira marcação num outro campo que é o max. Aí nesse eu imagino que não precisa tá mexer.

  
  

### **00:19:30**

  

**Renan Santos:** E a gente tem um segundo cenário que é a tela de oferta. Eu hoje sempre passo por proposal, por pelo proposal lá, pelo no

**Gustavo Bertolino:** É porque na simulação vai gerar esse dado com Detran e depois na no na persistência da condição ali do conditions,

**Renan Santos:** application.

**Gustavo Bertolino:** aí vai persistir e precisa mapear esse campo junto ali na persistência.

**Mateus Alcova:** Beleza.

**Renato Filippelli:** Posso só fazer uma provocação?

**Mateus Alcova:** Bom,

**Renato Filippelli:** Detr pricing. Tá fazendo sentido esse essa

**Mateus Alcova:** boa,

**Marcelo Rodrigues (Marcelinho):** Sim,

**Mateus Alcova:** boa.

**Gustavo Bertolino:** É,

**Renan Santos:** É a taxa que vem dele lá.

**Renato Filippelli:** amarração,

**Marcelo Rodrigues (Marcelinho):** eu acho que sim,

**Vinicius Rodrigues:** Ah.

**Mateus Alcova:** Eu até ch de lá.

**Gustavo Bertolino:** é o porf,

**Marcelo Rodrigues (Marcelinho):** porque é o é o preço por o F, entendeu?

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Não é o único.

**Gustavo Bertolino:** Isso impacta no preço da da proposta,

**Marcelo Rodrigues (Marcelinho):** É do Detran.

**Renato Filippelli:** tá?

**Gustavo Bertolino:** né?

**Renato Filippelli:** É uma taxa de algum Bom, é um uma condição de algum eh tô pensando mais em contextos assim,

  
  

### **00:20:10**

  

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** Uhum.

**Renato Filippelli:** se a gente não tá aind não teria

**Gustavo Bertolino:** O balde de context, né?

**Renan Santos:** A não tem hoje. É preço, né?

**Gustavo Bertolino:** Renato.

**Marcelo Rodrigues (Marcelinho):** Então, mas é que é isso que é complicado,

**Renan Santos:** Não é

**Renato Filippelli:** isso.

**Marcelo Rodrigues (Marcelinho):** é mais preço do que propriamente asset, né?

**Renan Santos:** isso é oferta, né? Não tem, ele não tem relação com o veículo,

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** ele tem relação com o estado onde o veículo tá, né? Então é, é indireto ali, mas não não precisaria estar em no preço da taxa do vet,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** até porque ela muda, né? não é registrado. Eles tm uma tabela, acho que interna deles lá com todas as taxas por estado.

**Renato Filippelli:** По

**Mateus Alcova:** Oi. E depois vocês poderiam fazer uma aula pra gente, porque a TC nossa é muito alta. Caraca. Ah.

**Renan Santos:** O que que é

**Marcelo Rodrigues (Marcelinho):** É para,

**Mateus Alcova:** a taxa de de cadastro.

**Renan Santos:** ATC?

  
  

### **00:21:01**

  

**Marcelo Rodrigues (Marcelinho):** é para ganhar dinheiro.

**Renato Filippelli:** Por causa do crivo.

**Marcelo Rodrigues (Marcelinho):** É, não, mas é sério,

**Mateus Alcova:** Entendi,

**Marcelo Rodrigues (Marcelinho):** é para não é assim, é uma taxa que a gente pode cobrar e é para acreditas, né?

**Ronaldo Dias:** É porque ela,

**Mateus Alcova:** entendi.

**Ronaldo Dias:** não sei se vocês entendem bem o nosso modelo, mas ela ajuda a gente a cobrir os custos da operação e ter lucro mais cedo,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** Ah.

**Ronaldo Dias:** porque senão a gente levaria vários meses para ter o retorno do investimento. Por exemplo, em alto, quanto mais se origina, mais você traz receita de curto prazo. Home demora um bocado para trazer dinheiro, mesmo cobrando TC.

**Mateus Alcova:** Entendi.

**Ronaldo Dias:** O contrato é muito longo,

**Mateus Alcova:** Não.

**Ronaldo Dias:** né?

**Mateus Alcova:** Aham.

**Ronaldo Dias:** Você leva do anos para rentabilizar um contrato que você emitiu hoje.

**Mateus Alcova:** Boa. Faz sentido o

**Ronaldo Dias:** Então teste ajuda.

**Marcelo Rodrigues (Marcelinho):** E se a pessoa antecipa aí também lasca, né?

**Ronaldo Dias:** É, essa pessoa antecipa,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Ronaldo Dias:** se tomou preju, então a TC ajuda minimizar um pouco esse efeito.

  
  

### **00:21:48**

  

**Mateus Alcova:** motivo.

**Ronaldo Dias:** Trás receita de curto prazo.

**Tatiana Nogueira:** que ao invés da gente colocar os custos que a gente tem ali de pessoas, tudo que a gente tem de custo na operação, colocar nos juros, né, a gente coloca numa tarifa e todo mundo faz isso.

**Mateus Alcova:** Perfeito.

**Tatiana Nogueira:** Yeah.

**Mateus Alcova:** Uhum.

**Gustavo Bertolino:** É uma taxa de serviço mesmo, né? igual o iPhone 99,

**Mateus Alcova:** É normal. É, tinha lá no consegu nada também,

**Gustavo Bertolino:** né?

**Mateus Alcova:** mas eu queria entender tipo porque era tão alto para cá, mas ficou claro, faz sentido.

**Gustavo Bertolino:** É risco acaba encarecendo as coisas, né? É. Aí voltando,

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** então a LAP vai ir dentro dessa parte de conditions também vai passar a ter o a taxa do Detran. Beleza?

**Renan Santos:** Boa. É só esse campo que falta,

**Mateus Alcova:** isso,

**Gustavo Bertolino:** É só é só esse mat.

**Renan Santos:** tá?

**Mateus Alcova:** isso, isso mesmo.

**Gustavo Bertolino:** De resto, você tá pegando tudo aqui de condition,

**Mateus Alcova:** É isso. Consegui pegar tudo aí.

  
  

### **00:22:49**

  

**Gustavo Bertolino:** tá bom? Beleza, estamos alinhados. Então,

**Renan Santos:** Beleza.

**Mateus Alcova:** Beleza.

**Gustavo Bertolino:** aí eu corro atrás essa parte de ter colocar o novo campo ali no na lápid, tá? E acho que só falta o Renato aqui. Tem alguma coisa aí, Renato?

**Renato Filippelli:** É, já criei essa aí com texto lap condition price apareceu.

**Gustavo Bertolino:** E tem o tem o Vini também,

**Renato Filippelli:** Beleza.

**Gustavo Bertolino:** desculpa.

**Renato Filippelli:** É isso aí, o Vini me pula. Você pulou ele. Isso aí. Gostei. Obrigado.

**Vinicius Rodrigues:** M.

**Renato Filippelli:** Boa. Eh, a gente tem uma traderta em Tech DevOps sobre logs. Eh, minha ideia é tentar evoluir ela essa semana pra gente não precisar fazer algumas alterações em questão de das notificações que a gente usa ali no datg, né? Propostas em andamento, enfim. Se não resolver, a gente precisa partir para um plano um pouco mais agressivo,

**Renan Santos:** Криш.

**Renato Filippelli:** mas aí eu vou comunicando vocês. Tô em contato com Zanon direto ali.

  
  

### **00:23:51**

  

**Renato Filippelli:** Vamos ver se a gente consegue resolver da forma que está, sem precisar precisar eh a gente buscar de outros caminhos as informações

**Gustavo Bertolino:** Yeah.

**Renato Filippelli:** ali da de step da Lap paraa notificação, para pros alertas que a gente tem.

**Gustavo Bertolino:** Uhum. Boa. Vai lá,

**Vinicius Rodrigues:** Boa. Eh, então sobre aquele aquela mudança no processo de Q,

**Gustavo Bertolino:** Vin.

**Vinicius Rodrigues:** eu já tô finalizando. Então, tô com um code review, um PR ali no Auto Lonas. Na sequência já tem um PR pronto para ser aberto ali no orquestrador e com isso a gente fecha a mudança no processo, tá? Daí esse PR que envolve o orquestrador, eh, eu queria primeiro validar, é porque a gente a gente não chegou fazer isso ainda, né? Quer validar o fluxo ponto a ponto ali agora com as novas steps de de contracts. Então, eu queria primeiro validar isso, que foi uma coisa que a gente combinou de validar depois que que a tela já tiver próxima de ficar pronta para

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** então eh fazer essa essa nova implementação que já é dentro desse fluxo, né? porque aí diminui a chance de de confundir ali e de e de misturar muita coisa.

  
  

### **00:25:13**

  

**Gustavo Bertolino:** Então isso aqui tudo depende daquela daqueles outros steps,

**Vinicius Rodrigues:** Então, depende.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** A gente tem que ligar esse aí primeiro para então ligar essa ligar o processo de Q. Aí eu então minha sugestão é que eu posso fazer a validação do fluxo, tá? Porque querendo ou não, a tela, como a tela hoje é mais simples, ela vai existir só para pro usuário clicar em continuar, eu posso validar a parte da orquestração, entender se entender se tá se tá funcionando em todos os cenários possíveis ali, talvez até rodar o o dame ali para validar com mais força esse ponto, porque daí quando a tela tiver pronta, a gente já tá também já mais encaminhado para ligar, tá? Só precisa aí, só precisaria validar a parte do frontend.

**Renan Santos:** Uma

**Renato Filippelli:** M.

**Vinicius Rodrigues:** Se tudo bem para vocês, acho que dá para seguir

**Gustavo Bertolino:** Boa.

**Vinicius Rodrigues:** assim.

**Gustavo Bertolino:** Dos change ids de proposal ali de dos novos steps de contracts também tem um PR ali em draft já. Tá vendo?

**Vinicius Rodrigues:** Seria Ah,

**Gustavo Bertolino:** Aí se quiser colocar em aí daria para colocar em stage pra gente habilitar só em stag,

**Vinicius Rodrigues:** tá. Ah, não. Perfeito.

  
  

### **00:26:16**

  

**Gustavo Bertolino:** entendeu?

**Renan Santos:** uma dúvida aí. sobre esse teste de edição,

**Vinicius Rodrigues:** Exato.

**Renan Santos:** tá?

**Gustavo Bertolino:** Boa.

**Renan Santos:** A Mari comentou que tinha terminado a tela, mas faltava um ponto ali que o mar tinha puxado, né, que ela tá desnap essa semana. Eh, com a tela que que já foi feito, dá para testar já, fazer o teste que vocês queriam fazer lá, ligar stage e testar a tela para edição.

**Mateus Alcova:** Não, ainda não, Renan.

**Gustavo Bertolino:** M.

**Mateus Alcova:** Eh,

**Renan Santos:** É, éização.

**Mateus Alcova:** só se só se a tela mocar alguma o dado,

**Vinicius Rodrigues:** Vis.

**Renan Santos:** Oh.

**Mateus Alcova:** né? Eh, visto que eu tô entregando o edp agora, tá em review. Eh, dá para fazer a tela dado mocado e ela clicou no botão ali no confirmar, né? Ela chama o callback para executar o controle de fluxo, né, no front. Aí ela finaliza o step e dá para testar isso só para destravar

**Vinicius Rodrigues:** É, acho que isso já ajudaria,

**Mateus Alcova:** mesmo.

**Vinicius Rodrigues:** né?

**Renan Santos:** Tá.

**Vinicius Rodrigues:** Porque o que o que o que é exibido em tela pouco importa para esse teste, né?

  
  

### **00:27:15**

  

**Vinicius Rodrigues:** O teste,

**Mateus Alcova:** Exatamente.

**Vinicius Rodrigues:** ele quer controlar o fluxo ali.

**Gustavo Bertolino:** O step,

**Renan Santos:** E,

**Mateus Alcova:** Aham.

**Renan Santos:** e, e uma dúvida, a para finalizar a tela,

**Vinicius Rodrigues:** ST.

**Gustavo Bertolino:** né?

**Renan Santos:** a tese, as testes que faltam já estão em andamento ou a gente tá tocando outra coisa? É que eu vi que você falou que aquela do taxa eletrân, né, que é para compor o valor da tela lá, né? É isso que

**Mateus Alcova:** Isso é isso. A gente

**Renan Santos:** falta,

**Gustavo Bertolino:** E tem o step de tem o step de completed ali que no confirmar tem que acionar esse completed do

**Mateus Alcova:** tá

**Gustavo Bertolino:** step ali de proposal.

**Renan Santos:** tá? Que é o que o Marcelinho falou, se eu inverter, só confirmar e deixar mocado,

**Mateus Alcova:** é isso.

**Renan Santos:** já dá para testar. Ah, eu faria então, cara, para facilitar aí, porque eu eu não sei se compensa fazer um teste antes de ir para, tá? Isso que é o bom. Se vale testar agora,

**Mateus Alcova:** Eh

**Renan Santos:** só para garantir que tá funcionando.

**Vinicius Rodrigues:** antes de ir para prod.

  
  

### **00:27:56**

  

**Renan Santos:** Aí é porque você vai ligar stage e você não pode subir para prodquinar a tela. Você não pode ligar o fluxo de produção,

**Vinicius Rodrigues:** Ah, tá. Você você quer que a gente já faça o teste em stagem?

**Renan Santos:** né?

**Vinicius Rodrigues:** É ponta a ponta, né? sem sem ficar falçando step na mão.

**Renan Santos:** É isso, porque talvez espera só faria antes se for te ajudar lá,

**Vinicius Rodrigues:** É,

**Renan Santos:** V com a outra com outro esquema lá, né, para você tem que modificar workflow também,

**Vinicius Rodrigues:** não, mas eu concordo.

**Renan Santos:** né?

**Vinicius Rodrigues:** Eh, e a essa essa PR que que eu que eu tô que tá parada aqui, que eu ainda não abri, eh, ela já tá ali no meu contexto da IA. É só pedir para abrir, é só para abrir pedir para abrir o PR. O PR já tá já, já estaria pronto ali para review aí. Então, pensando nisso, eu acho que vale mais a gente apoiar, seria interessante eu apoiar o Mat e o Gu ali para ver se a gente dá a vazão nessa

**Renan Santos:** Acho que sim. É, fecha,

**Vinicius Rodrigues:** entrega.

**Renan Santos:** fechar essa essa entrega primeiro porque ela tá ela vai acabar bloqueando a outra ali.

  
  

### **00:28:52**

  

**Renan Santos:** Então vamos fechar ela primeiro para destravar parte de revisão e depois a gente retoma isso aqui. Acho que vale a pena

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** assim.

**Gustavo Bertolino:** Acho que de daily passamos por tudo.

**Renan Santos:** Fechou. Eh, não ficou nenhum p dele de técnico aqui, né? Vocês queriam tirar alguma dúvida ainda, né? Acho que a do Ronaldo é mais comigo e com a Tát, né?

**Ronaldo Dias:** Isso. E com a Érica, talvez que é mais nível discovery,

**Renan Santos:** Bom,

**Ronaldo Dias:** né?

**Renan Santos:** então acho que paraa maioria aí fechamos,

**Vinicius Rodrigues:** Temos temos refim hoje.

**Renan Santos:** quem quiser ficar à vontade. Mas tem a agenda de refim. A gente a princípio não tem ainda nenhum assunto para pronto para para fazer confinamento, tá? A próxima, próximo it que a gente traria aqui seria a edição, edição não, cadastro, edição lá, né, de débitos, que é a que deve modificar pouca coisa, mas a gente passaria por isso ali, tá? O que a gente tem lá de EQ, seria uma evolução daquela entrega de Q para poder cadastrar debito manualmente, editar debito e deletar. Então esse seria a próximo, o próximo item pra gente trazer, tá?

  
  

### **00:30:16**

  

**Renan Santos:** Daqui a pouco a Tati vai mandar ali a o resumo da semana. Acho que a gente, não sei se a gente citou esse item lá, mas seria o próximo. Aí tem o garantidor mais pra frente, garantidor no backups ainda, tá? Mas esse vem para pra sequência. Então, para essa semana acho que é fechar esses dois itens, eh, a parte de revisão de propostas em edição, mais a parte do IQ. E finalizando, que que a gente iniciaria na sequência dessa semana ainda? seria a edição de proposta em Sida, então que é a evolução ali V2, a gente faria a edição de proposta na tela de

**Gustavo Bertolino:** Ô Renan,

**Renan Santos:** revisão.

**Gustavo Bertolino:** uma dúvida sobre aquela questão de o valor de débito ser maior do que o valor solicit citado aí isso poder ser negativo. Como que ficou resolvido

**Renan Santos:** Fica pra gente. Eu criei uma tesque lá e tá no tá tá no mesmo,

**Gustavo Bertolino:** isso?

**Renan Santos:** cara. Não tá no mesmo. Ele tá num épico lá de de débitos, eh, que depois a gente puxa, tá? Não é,

**Gustavo Bertolino:** Hum.

**Renan Santos:** não é nada crítico para agora, não precisa trazer para agora, mas o Edu concordou ali de fazer uma travinha onde a gente,

  
  

### **00:31:17**

  

**Gustavo Bertolino:** Tá.

**Renan Santos:** onde a gente marca como aprovado. Então hoje a política traz traz Grayzone. Se ela trouxer GR zone for só débito, automaticamente a gente marca como aprovado a a STEP. Então vem grezone a política, step fica aprovado. Seria nessa marcação para aprovado que a gente verificaria essa questão do valor,

**Gustavo Bertolino:** M.

**Renan Santos:** tá? Eh, a longo prazo a própria política vai fazer, então ela mesmo traria alguma alguma outra coisa ali para confirmar, tá? A gente poderia refazer, mas hoje é necessário fazer o nosso porque é a gente que tá marcando como aprovado. Se o se o débito tiver incorreto, a gente marcaria erroneamente. Mas de novo, não é não é tão crítico para fazer agora, tá? Porque quando tiver débito de fato vai cair em DSP.

**Gustavo Bertolino:** M.

**Renan Santos:** alguém vai acabar verificando, né? Então não não é um risco que a gente tente talvez pagar automático alguém que tem mais débito do que o valor disponível ali também, mas tá no

**Mateus Alcova:** Beleza.

**Renan Santos:** backlog.

**Mateus Alcova:** E aí, eh, como que fica a tela daí, Renan? Eh, informa então os débitos ou não?

  
  

### **00:32:15**

  

**Gustavo Bertolino:** Beleza.

**Renan Santos:** A a tela já pode informar hoje com base com base na estrutura da lata.

**Mateus Alcova:** Faz a faz a subtração, tá? Faz a subtração.

**Renan Santos:** Isso é a tela.

**Mateus Alcova:** Beleza,

**Renan Santos:** É o que eu falei, a tela não tem problema. Ela subtraia errado, tá? Ela ficaria negativo se vier errado para o ideal.

**Gustavo Bertolino:** Mhm.

**Mateus Alcova:** tá?

**Renan Santos:** Aí o ideal é a gente não levar, não chegar a ter a tela.

**Mateus Alcova:** Tá bom? Eh, e tem uma modal também que descreve os débitos, tá? Eh,

**Renan Santos:** Esse também já dá para

**Mateus Alcova:** é, tem ali a a descrição bonitinha assim,

**Renan Santos:** fazer

**Mateus Alcova:** eh, bem clara pro cliente. A gente tem isso também, né,

**Renan Santos:** isso.

**Mateus Alcova:** do débito,

**Renan Santos:** É, tem dá para usar como base até o que o Vini fez lá já do IQ.

**Mateus Alcova:** tá?

**Renan Santos:** Ele tem um exemplo. lá do dos campos lá,

**Mateus Alcova:** Fechou.

**Renan Santos:** tá? Mas é é basicamente o que a gente tem na aba de débitos do backoffice a gente coloca pro cliente assim que é

  
  

### **00:32:59**

  

**Mateus Alcova:** Beleza.

**Renan Santos:** o nome do débito e o valor separadinho a gente tem esse

**Mateus Alcova:** Uhum.

**Renan Santos:** listado fechou a segunda.

**Mateus Alcova:** Fechado. Valeu,

**Gustavo Bertolino:** Beleza,

**Mateus Alcova:** galera.

**Gustavo Bertolino:** valeu. M.

**Mateus Alcova:** Alô.

**Marcelo Rodrigues (Marcelinho):** pessoal,

**Ronaldo Dias:** Valeu.

**Renan Santos:** América

**Ronaldo Dias:** Bom, mas acho só o que que eu ia até comentar ali na trad,

**Renan Santos:** foi.

**Ronaldo Dias:** né? Estou com rece naquela reunião que a gente discutiu só tinha pessoal de formalização, certo? Que a gente mudou ali o fluxo pro pós assinatura de crédito.

**Renan Santos:** formalização de crédito e

**Tatiana Nogueira:** Ah, tá bom.

**Ronaldo Dias:** Isso é do IQ T,

**Tatiana Nogueira:** É,

**Ronaldo Dias:** desculpa.

**Tatiana Nogueira:** é o do quê?

**Renan Santos:** acho que tinha alguém lá de comercial também. Não sei se chegaram a pautar alguma coisa,

**Tatiana Nogueira:** Hum.

**Renan Santos:** mas discuti.

**Ronaldo Dias:** Boa. Então, ôrica, só para doo contexto aqui, é para evoluir daquela discussão que tava na tradu mais fácil a gente talvez se alinhar CNC do que a SNC.

**Tatiana Nogueira:** Ah, tá bom.

  
  

### **00:34:05**

  

**Tatiana Nogueira:** que eu achei esquisito lá do negócio do

**Ronaldo Dias:** Isso. Eh, não, tranquilo.

**Tatiana Nogueira:** distrato.

**Ronaldo Dias:** Eu eu ia confirmar porque assim, parece os times de risco têm uma uma vontade de às vezes pecar pelo excesso em alguns tratamentos. Então eu não sei se talvez não é um caso de tratamento excessivo, por isso que eu perguntei se talvez tinha alguém de comercial lá na discussão.

**Tatiana Nogueira:** Eu acho que não,

**Ronaldo Dias:** Eu acho,

**Tatiana Nogueira:** não pelo menos.

**Ronaldo Dias:** talvez a gente pegou só ótica de formalização e não pegou uma ótica de comercial.

**Erika Miwa Takahama:** Eu acho que foi mesmo. Eh, dá paraa gente marcar um sim com comercial.

**Tatiana Nogueira:** É, mas por quê? Qual que é o seu receio?

**Ronaldo Dias:** É porque pela frase ali que vocês pelo que entendido que vocês escreveram, que o que o Alice comentou hoje eles pegam em boa parte dos casos o boleto antes.

**Erika Miwa Takahama:** É, no momento de emissão, emitiu o contrato, eles pedem e aí pode é antes da assinatura.

**Ronaldo Dias:** É antes da assinatura, né?

**Tatiana Nogueira:** Ja.

**Erika Miwa Takahama:** E aí eu acho que eles fazziam isso mais para aproveitar o time mesmo e aí já falar dos valores, essas questões.

**Renan Santos:** Mas eu entendi que é junto com a assinatura.

  
  

### **00:35:16**

  

**Renan Santos:** Quando eu mando o link,

**Erika Miwa Takahama:** É.

**Renan Santos:** mando o link do contrato paraa assinatura, já aviso, ó, preciso que você assine, me mande boleto. É quase o que a gente tá fazendo aqui. Só que como a gente não tem esse processo do comercial, falar com o cliente, é via tarefa que a gente faz, né? É na sequência cliente assina, cai pro comercial automático. Então é mais ou menos parecido, tá?

**Ronaldo Dias:** О.

**Renan Santos:** Assim, não tem nenhuma. Que que a gente entendeu na formalização que eu provoquei várias vezes para para confirmar, né? Eles não teriam uma trava que é necessário estar assinado o contrato para eu pedir boleto, nada do tipo, porque eles não pagam antes, não acontece nada. O único receio que eles trouxeram é prazo para pagar o boleto. E não seria um problema,

**Tatiana Nogueira:** Так.

**Renan Santos:** tá? poderia ser um Eh, poderia ser só passar para comercial como refluxo daí, né? É o que eles querem é evitar esse fluxo chegar em BSP e o boleto tá já tá vencido. Aí tem que pedir pro cliente de novo.

**Tatiana Nogueira:** É

**Renan Santos:** Aí a VCP que vai ver que tá vencido, vai fazer,

  
  

### **00:36:10**

  

**Tatiana Nogueira:** isso.

**Renan Santos:** vai passar para cá, mas não muda contrato se o cliente for seguir, porque a gente já não muda o contrato depois mesmo. O cliente assou o contrato, paga o e não muda.

**Tatiana Nogueira:** É, mas essa fala do Alice é esquisita falando que tem distrato,

**Renan Santos:** É isso.

**Tatiana Nogueira:** né?

**Ronaldo Dias:** Ah, mas tem porque pode ter desistência,

**Renan Santos:** Mas é que ele colocou lá o o Mas não só isso,

**Ronaldo Dias:** né? O cliente pode não querer

**Erika Miwa Takahama:** aqui

**Renan Santos:** porque eu entendi que ele pode mandar um IQ é tipo comercial,

**Ronaldo Dias:** seguir

**Renan Santos:** alguma coisa que ele colocou lá, tipo que é de outra coisa assim que a gente não faz.

**Erika Miwa Takahama:** é consórcio ou renegociação.

**Ronaldo Dias:** que esse que a gente não faz,

**Renan Santos:** Aí tem que aí eu distrato porque a gente cancela.

**Erika Miwa Takahama:** É,

**Ronaldo Dias:** tá?

**Renan Santos:** A gente não segue com o cliente porque não dá. Ele tem que trocar garantia,

**Erika Miwa Takahama:** exato.

**Renan Santos:** alguma coisa assim.

**Erika Miwa Takahama:** É isso.

**Ronaldo Dias:** Aí esse distrato, alguém sabe o quanto isso é problemático? Acho que foi até a pergunta da Érica ali.

  
  

### **00:36:52**

  

**Ronaldo Dias:** Eu não sei se é só uma métrica que a gente

**Renan Santos:** O distrato é ruim porque acho,

**Tatiana Nogueira:** M.

**Ronaldo Dias:** bagunça,

**Renan Santos:** se eu não me engano, tem que mandar pro cliente de novo alguma coisa. Eu não sei o que que aquele cliente faz ali, mas eu não lembro agora, mas é um é é ruim, é chato de fazer. Esse que é o ponto lá deles. Não sei se envolve custo,

**Ronaldo Dias:** tá?

**Renan Santos:** alguma coisa, talvez não, mas é o custo perdido, né? Você chegou até o final do processo,

**Ronaldo Dias:** É.

**Renan Santos:** gastou tudo aquilo ali com o lead para para perder o din perder o dinheiro só, né? Sen não vai converter o link,

**Erika Miwa Takahama:** Eh, mas eu fico também em dúvida em como que vai acontecer esse distrato.

**Renan Santos:** né?

**Erika Miwa Takahama:** Ele vai, por exemplo, né, ter a tarefa lá do IQ, percebeu que é o consórcio, alguma coisa assim, e aí ele descartou, né, reprovou, descartou aquela proposta. A gente vai fazer esse descarte automático ou a gente teria que passar por formalização que nem é feito

**Renan Santos:** Vai certo. Eu acho que é automático.

**Erika Miwa Takahama:** hoje?

  
  

### **00:37:40**

  

**Renan Santos:** Vai variar se é se é algo que não dá para para não dá para resolver, tipo, a gente identifica. É que não, é, tô pensando aqui, já vai est em formalização, entendeu? Porque a formalização que vai descobrir que é ou comercial comercial, formalização, vão descobrir ali que é um já é manual hoje.

**Erika Miwa Takahama:** Exat

**Renan Santos:** Aí eles vão matar manualmente,

**Erika Miwa Takahama:** Так.

**Renan Santos:** né? Já sem opção de refluxo. É que a opção de refluxo teria trocar garantia que a gente não tem ainda, mas eu acho ruim, eu acho ruim deixar pro final por conta disso. Aí tem que ver volume, qual que é o volume de pessoas que a gente pega ali que tem que fazer abstrato porque o boleto de a gente descobre que é um IQ que a gente não pode resolver, sabe?

**Ronaldo Dias:** É, mas é um é um tradeoff também. Se a gente fosse descobrir, a gente descobrir um pouco antes, seria formalização ali na etapa de an da política de contrato,

**Renan Santos:** Isso.

**Ronaldo Dias:** análise de formalização. Não sei qual que é o custo da Click Sign, mas acho que seria esse o máximo que a gente economizaria de não gerar um contrato,

**Renan Santos:** Exato.

**Ronaldo Dias:** né?

**Renan Santos:** Isso ainda teria ação manual só o contrato mesmo de diferente a distrato.

  
  

### **00:38:37**

  

**Renan Santos:** Daí não sei se distrato,

**Ronaldo Dias:** É.

**Renan Santos:** por fo, pelo fato já tá assinado, tem algum custo também para fazer.

**Ronaldo Dias:** Eu,

**Erika Miwa Takahama:** É,

**Renan Santos:** Eu

**Erika Miwa Takahama:** eu não sei também,

**Ronaldo Dias:** nosso contrato não é registrado nem nada antes disso.

**Erika Miwa Takahama:** Yes.

**Ronaldo Dias:** Eu acho que não tem, mas acho que esse é o ponto que vale a gente confirmar.

**Renan Santos:** puxaria no trade.

**Tatiana Nogueira:** Так.

**Renan Santos:** Yeah. Ana Brum, o Dalton e a Aline, acho que é a Lilian que estava na reunião.

**Ronaldo Dias:** Eh,

**Renan Santos:** Eh, eu não sei se é o Dalton, é que putz, eles fizeram uma divisão estranha lá agora que eu nunca sei se é o Dalton ou Cor, tá?

**Erika Miwa Takahama:** também não serve.

**Renan Santos:** Cor é quando envolve político,

**Tatiana Nogueira:** Ja.

**Renan Santos:** alguma coisa assim lá.

**Erika Miwa Takahama:** Tem o Rodrigo também,

**Renan Santos:** Corri,

**Erika Miwa Takahama:** não sei.

**Renan Santos:** Rodrigo, ele é formalização.

**Erika Miwa Takahama:** Aham.

**Renan Santos:** É.

**Erika Miwa Takahama:** Ele às vezes também tá envolvido

**Renan Santos:** Ah, esse eu não que eu

**Erika Miwa Takahama:** agora.

**Ronaldo Dias:** é porque na prática home é mais separado os papéis de do que seria a formalização.

  
  

### **00:39:21**

  

**Renan Santos:** falei.

**Ronaldo Dias:** Porque são muitas especialidades diferentes mesmo, né? É que em alto a gente agrupa tudo num pacote só, todas as áreas de

**Renan Santos:** Mas como é só, é, como é sua dúvida, eu acho que o Dalton ou Coros dois conseguem ajudar com essa questão ali,

**Ronaldo Dias:** risco.

**Renan Santos:** tá? de de extrato, que eles devem conhecer como

**Erika Miwa Takahama:** Tá, mas a a a pergunta em si que vocês querem saber se vai ter algum tipo de custo,

**Renan Santos:** funciona.

**Erika Miwa Takahama:** né? Tipo problema de custo,

**Ronaldo Dias:** é algo que a gente tenha que implementar para viabilizar isso,

**Erika Miwa Takahama:** tá?

**Ronaldo Dias:** porque eu não sei se eu só se eu só sei lá, descartar a lápis,

**Erika Miwa Takahama:** Угу.

**Ronaldo Dias:** se eles rejeitarem a tarefa elá vai descartar lápis. Será que tem alguma coisa mais que precisa fazer para esse distrato

**Renan Santos:** Cara, acho que tem.

**Ronaldo Dias:** acontecer?

**Renan Santos:** Eh, é que eu falei, você assinou o contrato, você recebeu a confirmação de que teu contrato tá assinado.

**Tatiana Nogueira:** também,

**Renan Santos:** Aí eu cancelo,

**Erika Miwa Takahama:** Ah.

**Renan Santos:** mas tá assinado é o contrato.

  
  

### **00:40:13**

  

**Renan Santos:** Como é que fica esse contrato? Tem que ter tipo um cancelamento do contrato, né? Acho que isso que é outro exrato.

**Tatiana Nogueira:** mas não cancelar a proposta como um todo,

**Ronaldo Dias:** É,

**Renan Santos:** Não, também ele vai cancelar a proposta também,

**Tatiana Nogueira:** né?

**Ronaldo Dias:** também é

**Renan Santos:** só que o contrato que é o o burocrático ali,

**Ronaldo Dias:** tudo.

**Renan Santos:** né? É

**Tatiana Nogueira:** Não, tô querendo dizer assim,

**Renan Santos:** formalizado.

**Tatiana Nogueira:** o cliente não tem que começar tudo do zero, é só tipo ajustar o contrato.

**Ronaldo Dias:** Não,

**Renan Santos:** Não,

**Ronaldo Dias:** não. Nesse caso caiu

**Renan Santos:** ele começaria do zero porque a o veículo dele a gente não pode.

**Tatiana Nogueira:** Então, mas ruim,

**Ronaldo Dias:** tudo.

**Tatiana Nogueira:** né?

**Renan Santos:** Ah, não, não começaria do zero porque tem opção dele, ele quitar o IQ, mas é aquilo que a gente falou, tipo, se a pessoa tá pedindo dinheiro,

**Ronaldo Dias:** tá pedindo

**Renan Santos:** às vezes ela não tem dinheiro para quitar,

**Tatiana Nogueira:** Não, mas eu acho que eu dis,

**Renan Santos:** né?

**Erika Miwa Takahama:** Mas tem um um dos motivos é que tem um motivo de descarte que é o renegociação,

**Tatiana Nogueira:** desculpa, não fala

  
  

### **00:40:48**

  

**Erika Miwa Takahama:** que eu acho que é justamente nesse caso.

**Ronaldo Dias:** dinheiro.

**Erika Miwa Takahama:** E quer alguma coisa diferente ali.

**Tatiana Nogueira:** eh o distrato,

**Erika Miwa Takahama:** Так.

**Tatiana Nogueira:** eu acho que é alguma coisa simples. Então, vamos supor, o cliente tem lá aprovado 30.000, aí chegou lá que ele eh o valor máximo aprovado dele, vou mudar, vai, o valor máximo aprovado dele é 50.000 e ele falou:"Não, eu quero 30". Aí quando chegou na parte lá final, a gente viu que tem q. Vai falar:"Ó, você tem 10.000 aqui de de Q, então eh o seu contrato não vai ser mais 50, vai ser 40, tá? Porque eu tô consumindo mais 10.000 para quitar isso." E aí o cliente fala:"OK, ou o cliente fala:"Não, não, não, não quero 40.000 não, entendeu?" E aí vem o distrato. Acho que se ele fala:"Não, beleza, só segue." Hum.

**Ronaldo Dias:** Eh, é que esse é esse é um dos motivos, Tati. O outro motivo que eu acho que é o que não é o mais difícil de ter volta é o os IQs que a gente não cobre,

  
  

### **00:41:39**

  

**Renan Santos:** Com sorte, né?

**Ronaldo Dias:** que é o do exemplo do consórcio.

**Tatiana Nogueira:** Uhum.

**Ronaldo Dias:** Se o carro tá financiado com consórcio,

**Tatiana Nogueira:** Ah, tá bom.

**Ronaldo Dias:** a gente não quita.

**Tatiana Nogueira:** Daí você vai cancelar.

**Ronaldo Dias:** Ah, esse a gente vai cancelar de fato. Você não tem

**Tatiana Nogueira:** Uhum.

**Renan Santos:** E aí tem que automatizar esse extrato ou viabilizar talvez alguma coisa para fazer manualmente,

**Ronaldo Dias:** contorno.

**Renan Santos:** se for necessário fazer manualmente. se um pou

**Tatiana Nogueira:** Eh, Mas daí para mim ser um mecanismo assim, ah, se ele cancela a proposta e já emiti um contrato, aí cancela também, aí faz o extrato

**Renan Santos:** Isso.

**Tatiana Nogueira:** também.

**Renan Santos:** Só que o fazer o distrato, é o ponto. Que que que que é o fazer o extrato? Tem que mandar e-mail cliente, tem que bater no quint,

**Tatiana Nogueira:** Uhum.

**Renan Santos:** não sei.

**Tatiana Nogueira:** É,

**Ronaldo Dias:** É, acho que isso que a gente tem que ter,

**Tatiana Nogueira:** também.

**Ronaldo Dias:** se eles têm, eu acho que eles já têm algum processo manual que eles fazem isso, porque teve um caso de de contrato assinado que a gente cancelou na etapa de

**Tatiana Nogueira:** Uhum.

  
  

### **00:42:27**

  

**Ronaldo Dias:** BSP, que foi aquele caso que o cliente entrou duas

**Tatiana Nogueira:** Ah, do Margulhos.

**Ronaldo Dias:** vezes,

**Tatiana Nogueira:** A gente fez isso também no teste de Tafat.

**Ronaldo Dias:** então tem como eles fazerem hoje. Hoje é só garantir que tá coberto, que a gente não tá deixando uma ponta solta. Esse refluxo de querer trocar proposta na etapa do

**Tatiana Nogueira:** eles

**Ronaldo Dias:** contrato, eu acho que é uma sequência aqui, tá? Eh, que é o até o ponto que eu que eu coloquei pro Marcelinho vendo do PR test. que é como a gente lida com o refluxo.

**Tatiana Nogueira:** pós assinatura,

**Ronaldo Dias:** É, não é nem colocar pós assinatura. O pós assinatura que eu joguei um extra para ele agora pós emissão,

**Tatiana Nogueira:** pós faz.

**Ronaldo Dias:** né? Assinado, assinado.

**Tatiana Nogueira:** Uhum.

**Ronaldo Dias:** Eu pensei que não voltaria mais atrás porque para boa parte dos casos vai ser automático, né?

**Tatiana Nogueira:** Uhum.

**Ronaldo Dias:** Mas dá pra gente ver se se é possível ter alguma coisa já cubre nesse cenário

**Tatiana Nogueira:** É possível.

**Ronaldo Dias:** também.

**Tatiana Nogueira:** Tá bom. Então, próximos passos a gente chama alguém do comercial de crédito, só para ver esse processo.

**Ronaldo Dias:** Masal cré formalizar.

  
  

### **00:43:29**

  

**Ronaldo Dias:** Acho que é formalização,

**Tatiana Nogueira:** Ah, não,

**Ronaldo Dias:** só para entender.

**Tatiana Nogueira:** que formalização a gente já tinha chamado, mas põe na mesma sala, né?

**Ronaldo Dias:** É isso. Bota no mesmo sala

**Tatiana Nogueira:** Só para Tá. Eh,

**Ronaldo Dias:** e

**Tatiana Nogueira:** beleza. E aí é meio que para ver o fluxo ponto a ponto ali passando por todo mundo em relação à mudança ali de que pós-assinatura, né?

**Ronaldo Dias:** é porque de início não vai dar para fazer, tá? Se o cliente falar, não quero, eu não quero receber líquido 40.000, eu quero receber os 50 que eu pedi, eles vão ter que derrubar o contrato,

**Tatiana Nogueira:** Tá

**Ronaldo Dias:** tá?

**Renan Santos:** Então, acho que não muda o contrato,

**Tatiana Nogueira:** bom.

**Ronaldo Dias:** Não, vão ter que derrubar a operação,

**Renan Santos:** cara.

**Ronaldo Dias:** né? Não vai ter como editar.

**Renan Santos:** É que o Ah, tá certo. Desculpa. Tem que refazer o contrato sim, que é o valor que ele pediu,

**Ronaldo Dias:** que fazer tudo.

**Renan Santos:** que vai no contrato, tá certo?

**Ronaldo Dias:** É,

**Renan Santos:** Se for trocar a informação ali,

**Ronaldo Dias:** então,

**Renan Santos:** é que daí a gente vai ter,

  
  

### **00:44:19**

  

**Ronaldo Dias:** ou ele segue com o que ele assinou e fica com o

**Renan Santos:** a gente vai ter a gente vai ter a tela de revisão,

**Ronaldo Dias:** troco.

**Renan Santos:** né? Permitindo já editar. Isso deve reduzir um pouco,

**Ronaldo Dias:** Ah,

**Renan Santos:** mas na é

**Ronaldo Dias:** mas ele não vai ter o valor do IK lá ainda,

**Erika Miwa Takahama:** เอ

**Ronaldo Dias:** né?

**Renan Santos:** não valor de que não. valor que ele

**Ronaldo Dias:** Valor de K não tem. O que acho que é importante deixar bem claro para ele que ele vai receber a diferença entre a dívida

**Renan Santos:** que

**Ronaldo Dias:** dele e o valor que ele solicitou para ele considerar bem isso na na análise, né?

**Tatiana Nogueira:** Tá, eu vou ver que horas que eu consigo chamar. Deixa eu ver aqui.

**Renan Santos:** tô pensando aqui se a gente não consegue fazer algo um pouquinho diferente do nosso lado.

**Tatiana Nogueira:** M.

**Renan Santos:** né? Porque eu posso eu posso gerar o contrato e gerar é que gerar o contrato precisava formar o cliente antes. Eu posso gerar uma tarefa de comercial antes do contrato. Não precisa a formalização tem que ficar depois do contrato, pelo que eu entendi, porque eles querem que seja tipo já assinado o contrato e que valendo. Mas eu posso pedir o IQ antes da assinatura de É, é f\*\*\* que causa meus problemas que eles estão falando lá.

  
  

### **00:45:27**

  

**Renan Santos:** Eu posso falar, o cliente pode me mandar o boleto e, sei lá, esperar três dias para assinar e já vencer o boleto. Aí não não resolver. Eu tô pensando que seria vantajoso pedir antes, né? Porque daí a revisão de contrato já teria certo o dado que a pessoa precisa, eh, pelo menos a parte comercial, né? E aí o cliente assinaria. Eh, o comercial pedindo pro cliente, ele já pode avisar, ó, cara, eu preciso que você assine antes do vencimento do boleto, x dias antes, tal, alguma coisa assim, sabe? Preciso que se assine agora, sei lá, vou gerar o contrato agora, você assina agora. É que não dá para também comercial saber, é difícil, porque ele pode, ele pode pedir o IQ, voltar para formalização e formalização barrar, sabe? Por isso que eu tô com

**Ronaldo Dias:** É, é. Eu acho que pra gente chegar a esse cenário não tem muito como fugir do pós assinatura.

**Renan Santos:** receio.

**Ronaldo Dias:** Agora eu só não sei se isso gera dor de da gente ficar tendo um trâmite maior de ficar remitindo o contrato pro cliente que quiser trocar alguma

**Tatiana Nogueira:** É, tá difícil de achar.

**Ronaldo Dias:** condição.

**Tatiana Nogueira:** horário hoje acho que eu vou mandar uma

  
  

### **00:46:42**

  

**Ronaldo Dias:** Se o distrato for algo tão simples como, ah, bati na PID de contracts lá, que tem cancelamento de contrato e cancelei o contrato, perfeito. Aí não muda muito fazer um refluxo com assinar contrato assinado ou não assinado nesse caso. Mas se tiver mais trâmites aí, pode ser que fica difícil. Acho que é esse trato que a gente tem que entender, na verdade,

**Renan Santos:** É, vamos começar.

**Ronaldo Dias:** para ver se é um problema ou não pós assinatura.

**Renan Santos:** Vamos começar esse depois mesmo. Test começar,

**Ronaldo Dias:** É.

**Renan Santos:** mas mas assim, precisa falar do extrato, porque se for algo que a gente tem que fazer, tem que incluir já nocopo ali também. Eh, e depois eu tô pensando, porque a gente ainda tá considerando, tratando como tarefa, né? Tá aqui em algum momento não vai ser uma tarefa do comercial, vai ser o comercial atendendo o cliente. Eu tô tô entendendo que obrigatoriamente que quando tiver IQ para pelo menos para fechar o lead, eu preciso do comercial. E aí só esse esquema de tarefa. A gente pode fazer igual o Alex falou, né? Tipo, eu posso associar quando chegar na na etapa de formalização, se o cliente fori al serverviço, em formalização, eu identifico que tem IQ e esse Q a gente usa para marcar para alguém do comercial, já cai para alguém atender.

  
  

### **00:47:52**

  

**Renan Santos:** Eh, tô falando comercial, pode ser IA, talvez, tá? Tô pensando aqui que talvez IA conseguiria pedir esse documento, mas enfim. M. comercial, seja humano, seja, já associa na orde. E aí o a questão da assinatura poderia ficar pro próprio comercial avisar o cliente, né? Tipo, tá disponível a assinatura para você lá no site, tá lá o link, você vai receber por e-mail, mas como você tem que, você tem que assinar e me mandar um boleto. Se você não me mandar um boleto, a gente não consegue comoo operação, sabe? E aí fica pro cliente tipo avisar, tipo, ó, assinei o boleto, tá aqui, alguma coisa assim, que é o que eles têm hoje. Só que isso a gente precisaria ter a carterização lá, né? Tipo, o cliente, ó, atendimento, o atendimento comercial mesmo, porque pelas tarefas não tem, né? Porque eles têm que ficar com tarefas e o problema da tarefa é que pode falar com um, depois falar com o outro.

**Tatiana Nogueira:** M.

**Renan Santos:** Então, não tem muito o que fazer. Acho que vamos manter essa sequência, como eles sugeriram agora, com tarefas e depois a gente revisa, né, se liberação mesmo deveria ficar depois, pegar antes, fica só a formalização para discutir

  
  

### **00:49:07**

  

**Tatiana Nogueira:** Tô escrevendo aqui já para mandar assim e aí não rolar eu tento achar um horário. com o pessoal. Beleza? Eh, cancelei a agenda do garantidor porque, né, já tomamos o tempo todo aqui. E aí, Érica tá falando com o Renan, acho que a gente pode fazer esse papo um pouco mais pro final da semana para você conseguir focar nos outros ali, eh, e entregar, né? E aí, o que eu tinha combinado com o Renan,

**Erika Miwa Takahama:** Mhm.

**Tatiana Nogueira:** deixa eu até pegar aqui, eh, para Squad de Orquestration, eh, tem aquela questão do dos débitos veiculares, né, Renan? Acho que era isso. Eu preciso até pegar a história porque eu não tinha colocada no na planning, tá? Então, vou incluir ali como refinamento.

**Renan Santos:** É cadastro e edição lá de

**Tatiana Nogueira:** Deixa eu colocar que daí inclui os outros estados também,

**Renan Santos:** dados.

**Tatiana Nogueira:** né? data e você puder me mandar o link depois. Então a gente fechar isso para repassar pro time e para CJ Tools, que daí eu acho que até mais prioritário que esse a gente fechar o uma visão do checklist que a gente quer colocar lá no portal de operações, porque da ideia era a gente já tendo pronto já refinar com eles.

  
  

### **00:50:26**

  

**Erika Miwa Takahama:** Eh, na daily de hoje, eu queria aproveitar o tempo para falar com vocês sobre essa essa entrega. Eh, tinha uma proposta lá tanto para dentro e a dentro do visualizador de LAEP e para carterização que eu queria tirar algumas dúvidas também.

**Tatiana Nogueira:** Tá, eu tô criando o épico aqui porque acho que não tem eh é, vou criar o é, eu tentei pelo gira, não deu certo. Eu vou criar na mão aqui para não travar.

**Ronaldo Dias:** Porque esse, galera, a gente precisava de alguma solução. M. as possible, porque a gente tá ficando bem longe do que a gente vendeu de projeção. Eh, na Monfle Review, a gente colocou uma conversão de 4%, a gente tá fazendo em dois.

**Renan Santos:** Esse desse jeito você diz ele, né, do

**Ronaldo Dias:** É porque não,

**Tatiana Nogueira:** Ah, mas calma. Entrou agora,

**Renan Santos:** Tá.

**Tatiana Nogueira:** né?

**Ronaldo Dias:** mas eu acho que o quê?

**Tatiana Nogueira:** Entrou sexta.

**Ronaldo Dias:** O contato de abandono foi na quinta,

**Tatiana Nogueira:** É a quinta final do dia,

**Ronaldo Dias:** né? É,

**Tatiana Nogueira:** né? Sei lá,

**Ronaldo Dias:** não sei.

**Renan Santos:** É,

**Ronaldo Dias:** Eu não tô com muito confiante,

**Tatiana Nogueira:** metade

  
  

### **00:51:25**

  

**Renan Santos:** mas percentualmente percentualmente a gente não teve um ganho muito grande paraa parte da assinatura ali,

**Ronaldo Dias:** não.

**Renan Santos:** né?

**Tatiana Nogueira:** não é da assinatura não.

**Renan Santos:** A gente começou, é, porque a gente começou com a assinatura primeiro que foi

**Ronaldo Dias:** É.

**Tatiana Nogueira:** Ah, bem lembrado.

**Renan Santos:** manual.

**Tatiana Nogueira:** Ó, lembra a conversa que a gente teve na sexta? Eu tenho que mapear esses pontos pra gente também encaixar, né?

**Renan Santos:** Que ponto

**Ronaldo Dias:** Qual ponto?

**Tatiana Nogueira:** Eu preciso relembrar,

**Ronaldo Dias:** Eu também perdi agora.

**Tatiana Nogueira:** tá?

**Renan Santos:** você?

**Tatiana Nogueira:** Mas eu lembro que eles falaram algumas coisinhas que eles não conseguiram aprovar em formalização porque não tinha tal feature no portal de operações.

**Ronaldo Dias:** Ah, não, isso eu até troquei uma figurinha depois com o Renan.

**Tatiana Nogueira:** Uhum. É, mas a gente tem que encaixar aqui.

**Ronaldo Dias:** Eh,

**Tatiana Nogueira:** Eu não coloquei. Vou até

**Ronaldo Dias:** acho que uma a gente avançou um pouco mais a discussão ali,

**Tatiana Nogueira:** levantar.

**Ronaldo Dias:** o Renan reacendeu uma uma discussão da da UEF, né? E a outra a gente depende da evolução aqui do do IK débitos,

**Tatiana Nogueira:** Eu

  
  

### **00:52:16**

  

**Ronaldo Dias:** né? Porque tem a ver com isso. E a terceira lá que era de documento de residência, eu acho que não é uma principal dor agora. É mais a política de formalização mesmo. A política não, né? a

**Tatiana Nogueira:** vou levantar aqui de mando para vocês para ver se a gente encaixa ou não, tá?

**Renan Santos:** Tá,

**Ronaldo Dias:** tarefa.

**Renan Santos:** eu cheguei a criar uma spike para esse ponto dos débitos ali.

**Tatiana Nogueira:** Так.

**Renan Santos:** Desculpa do da F não de F no A6.

**Ronaldo Dias:** E depois, Tati, eh,

**Tatiana Nogueira:** Ah,

**Ronaldo Dias:** acho que vamos deixar rodar um pouco mais, mas era legal a gente entender como que tá o combinado com o consultor ali, porque por uma frase que ele mandou,

**Tatiana Nogueira:** é meio ruim.

**Ronaldo Dias:** parece que ele tá dividido com com a esteira antiga. Será que ele tá atacando tipo a gente meio side quest?

**Tatiana Nogueira:** É,

**Renan Santos:** Ele tá,

**Tatiana Nogueira:** vou falar com a Ana.

**Renan Santos:** ele tá jindo.

**Ronaldo Dias:** É, então não que seja um problema,

**Tatiana Nogueira:** A, vou mandar para Ana já.

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** É

**Ronaldo Dias:** Mas só a gente jogando um volume maior.

**Renan Santos:** Não, não. Agora,

  
  

### **00:53:24**

  

**Tatiana Nogueira:** sim.

**Renan Santos:** agora é um problema.

**Ronaldo Dias:** É,

**Renan Santos:** Agora ele deveria ter sido indicado.

**Ronaldo Dias:** então.

**Renan Santos:** É porque quando ele começou, a gente ligou a tarefa do comercial só para restrições. Passou a semana inteira,

**Ronaldo Dias:** Ah, era muito pouco,

**Renan Santos:** não surgiu uma tarefa para ele, não tinha nada. Não dava para deixar ele dedicado mesmo,

**Ronaldo Dias:** né?

**Renan Santos:** porque agora é o momento assim de conversas de abandono ali, porque igual o cara falou lá que eles conseguem atender 30, 50, sei lá quantos leaders por dia. Eh, o Wallace lá tinha falado, né?

**Ronaldo Dias:** Aham.

**Renan Santos:** Então, e a gente tem mais de 100 ali de eh pegar pegar história

**Ronaldo Dias:** Se for contar desde do topo lá, né, na escura da proposta,

**Renan Santos:** né? É de abandono para tentar entrar em contato.

**Ronaldo Dias:** né?

**Renan Santos:** Então, precisaria ficar dedicado e talvez até colocar mais gente, que é o que ela sugeriu.

**Tatiana Nogueira:** Mandei mensagem para ela

**Renan Santos:** Eu acho que ela tem colocar mais pessoas porque o a gente tem atendimento das 8 às 8 e ninguém fica das 8 às 8,

**Tatiana Nogueira:** já.

**Renan Santos:** né? Imagino que eles façam tipo um de manhã, tenta horário, outro à tarde,

  
  

### **00:54:17**

  

**Tatiana Nogueira:** Eu

**Renan Santos:** né? Não sei como funciona.

**Ronaldo Dias:** É,

**Tatiana Nogueira:** já mandei mensagem para ela

**Ronaldo Dias:** acho desafio de colocar mais gente é porque a a organização ali fica complicada, né?

**Tatiana Nogueira:** aqui.

**Renan Santos:** Ah, mas duas pessoas.

**Ronaldo Dias:** Porque a solução do Slack ele já teve que ir pro cheits,

**Renan Santos:** Ah, não. Ah, tá.

**Ronaldo Dias:** né?

**Renan Santos:** A dos le dá,

**Ronaldo Dias:** É,

**Renan Santos:** tem que ser no fit.

**Ronaldo Dias:** então

**Renan Santos:** É copiar. Deve copiar a mensagem, tacar ali numa IA e atualiza o meu cheats aí com e talvez a

**Tatiana Nogueira:** Vamos lá

**Ronaldo Dias:** bora para dele.

**Renan Santos:** gente podia fazer também, né, pensando aqui, mas enfim.

**Ronaldo Dias:** É, a gente já poderia gerar planilha para eles.

**Tatiana Nogueira:** para

**Ronaldo Dias:** É uma possibilidade que eu t gerar um Mas tem,

**Renan Santos:** Mas acho que é melhor que eles melhor que eles tenham lá, né,

**Ronaldo Dias:** é,

**Renan Santos:** para se

**Ronaldo Dias:** tem um problema de pelo menos o cloud limitação do que eu conheço,

**Renan Santos:** organizar.

**Ronaldo Dias:** tá? Ele não consegue atualizar uma planilha.

**Renan Santos:** Hum.

**Ronaldo Dias:** Ele ele cria uma nova.

**Tatiana Nogueira:** eu já tive esse problema.

**Ronaldo Dias:** Ele cria uma

  
  

### **00:55:08**

  

**Erika Miwa Takahama:** O meu ele atualiza.

**Ronaldo Dias:** nova.

**Renan Santos:** Ah,

**Erika Miwa Takahama:** Eu peço para ele atualizar um documento meu com checklit de coisa que eu tenho que fazer. Ele atualiza no mesmo no Google

**Ronaldo Dias:** Mas é local ou no Google?

**Tatiana Nogueira:** no Google. É,

**Erika Miwa Takahama:** Drive.

**Tatiana Nogueira:** tem coisa que eu consegui já e tem coisa que eu não consigo.

**Ronaldo Dias:** É,

**Tatiana Nogueira:** Eu não sei qual que é o critério

**Ronaldo Dias:** eu não sei, eu não sei. Para mim ele fala que ele não consegue.

**Erika Miwa Takahama:** Nossa.

**Ronaldo Dias:** Ele sempre fala:"Vou criar um novo e subir no drive para você".

**Tatiana Nogueira:** dele.

**Renan Santos:** critério deve ser tá muito difícil editar falar fazer

**Erika Miwa Takahama:** Nossa.

**Ronaldo Dias:** Fiquei com preguiça.

**Renan Santos:** Ah, não vai dar muito

**Ronaldo Dias:** Ou a Érica tá pedindo com mais educação ali,

**Renan Santos:** trabalho.

**Ronaldo Dias:** tá falando por favor pro CL

**Erika Miwa Takahama:** Por favor,

**Ronaldo Dias:** iso.

**Tatiana Nogueira:** Pedir nada.

**Renan Santos:** Implorando para você.

**Ronaldo Dias:** Mas beleza,

**Tatiana Nogueira:** Pronto.

**Ronaldo Dias:** gente, bora pro próximo.

**Tatiana Nogueira:** Bora.

**Erika Miwa Takahama:** bora.

**Renan Santos:** Да.

**Erika Miwa Takahama:** Valeu,

  
  

### **A transcrição foi encerrada após 00:55:57**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr