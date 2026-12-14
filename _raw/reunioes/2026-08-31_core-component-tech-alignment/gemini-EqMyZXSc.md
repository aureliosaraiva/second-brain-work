# **ð Observações**  

 ago. 31, 2026

## **core-component- tech alignment**

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Renan Santos](mailto:renan.santos2@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com) [~~Mateus Alcova~~](mailto:mateus.alcova@creditas.com)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=OWNnNWl0ZWIxNG83ZXBsNHRwbnFlamRjdTZfMjAyNjA4MzFUMTIxNTAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?usp=drive_web&tab=t.8rg2accoxmtb) 

  
  

### **Resumo**

Reunião de alinhamento técnico sobre integração de IA e otimização da esteira de conversão de leads.  
  
**Integração IA e logística**  
Implementação da inteligência artificial segue em andamento com foco na consistência entre canais. Reuniões semanais foram transferidas para as terças-feiras.  
  
**Otimização de processos críticos**  
Equipe prioriza correções no Pix e na autenticação para reduzir atrito na jornada. Decidiu-se focar em melhorias arquiteturais para automação de leads.  
  
**Gestão de testes operacionais**  
Desenvolvimento segue concentrado em refluxo de troca e edição de propostas. A equipe priorizará estas entregas antes das férias planejadas.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Estratégia para tratamento de timeouts** O processo de tratamento de erros de timeout e falhas na DLQ necessita de uma definição estratégica que defina o critério para reprocessamento automático ou descarte de leads.

  

## **Alinhada**

  - **Priorização de tarefas relacionadas ao Pix** A equipe Sniper priorizará a resolução de problemas relacionados ao Pix para estabilizar a conversão, adiando o foco em tarefas de OTP para um momento subsequente.

  
  

### **Próximas etapas**

  - \[Marcelo Rodrigues (Marcelinho)\] Compartilhar código: Compartilhar as atualizações de código realizadas com os outros times da empresa.
  - \[Marcelo Rodrigues (Marcelinho)\] Implementar refluxo: Implementar o sinal de refluxo para troca de garantia dentro do orquestrador.
  - \[Marcelo Rodrigues (Marcelinho)\] Implementar proposta: Implementar a funcionalidade de edição de proposta no sistema do orquestrador.
  - \[Renan Santos\] Conversar com Tati: Discutir com a Tati o direcionamento estratégico e as prioridades para a esteira.
  - \[Renato Filippelli\] Ajustar agenda: Definir um novo horário para a reunião semanal visando evitar conflitos de agenda.

  
  

### **Detalhes**

  - **Status da Integração da IA**: Marcelo Rodrigues (Marcelinho) informou que o código da IA já foi mesclado e a equipe da Factory está finalizando a implementação. O fluxo permitirá que os clientes enviem documentos de identidade via WhatsApp após um atendimento inicial ([00:05:07](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.v51rexp3yfms)). Houve uma discussão sobre a necessidade de garantir a consistência da experiência entre o WhatsApp e a web para evitar interrupções no canal de atendimento ([00:06:18](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.n9wii0o1el72)).
  - **Logística e Agendamento**: Renan Santos e Renato Filippelli conversaram sobre a dificuldade de manter reuniões nas manhãs de segunda-feira devido a conflitos de agenda, sugerindo a transferência desses encontros para as terças-feiras ([00:07:20](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.gruto8pwtxbx)).
  - **Prioridades de Desenvolvimento e Testes**: Renan Santos relatou que a revisão de dados está em fase de desenvolvimento e testes ([00:08:09](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.gfb8oc778e15)). Embora a funcionalidade em staging esteja operante para o fluxo principal, testes para "Topapha" ainda estão pendentes e serão avaliados pelo time de NR. As prioridades de desenvolvimento incluem o cadastro e edição de débitos, a formalização pós-assinatura (IQ externo) e a edição de propostas ([00:09:16](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.4beo2f27abzz)).
  - **Análise de Conversão e Problemas na Esteira**: A equipe discutiu que, apesar da falta de dados quantitativos sobre a edição de propostas, os problemas relacionados a débitos e ao IQ impactam a conversão no final da esteira ([00:11:16](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.hkq5y3ird23z)). Foram identificados erros recorrentes, como falhas no Pix, problemas no OTP e no refluxo de vistoria, que estão sendo priorizados para mitigar o abandono de leads ([00:10:15](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.1su1e9l3abny)) ([00:12:23](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.ijqiwl2g77le)).
  - **Gestão do Projeto Sniper e Alertas**: Renan Santos informou que o projeto Sniper está focando inicialmente em resolver as tarefas relacionadas ao Pix devido ao alto volume de ocorrências ([00:13:16](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.1ea4ycj599y2)). O grupo concordou que a dependência do Slack para notificações é problemática por não distinguir níveis de criticidade, forçando a equipe a realizar análises manuais em todos os alertas recebidos ([00:21:21](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.e148pf2lprbs)).
  - **Melhorias no Fluxo de OTP**: Foram debatidas melhorias na autenticação, como a possibilidade de pular a confirmação de e-mail para usuários verificados e a reativação da edição de e-mail ([00:15:07](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.gnsil7tf8o1q)). Renato Filippelli sugeriu permitir que os clientes selecionem o método de verificação de preferência (telefone ou e-mail) em vez de exigir ambos ([00:17:51](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.4p63b8c2tjq5)). Além disso, a IA passará a pular o OTP, embora a equipe antecipe futuras mudanças nos requisitos de sistema que exigirão autenticação via tokens de usuário ([00:15:57](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.a5za9ol4srok)).
  - **Processo de Assinatura e Autenticação**: A equipe avalia reduzir a fricção durante a assinatura de contratos, considerando a remoção do token da ClickSign em favor da assinatura em tela, desde que o usuário já esteja autenticado no ID ([00:18:23](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.yj7d2silr4p0)).
  - **Gestão de Timeouts e SQS/DLQ**: Discutiu-se a ineficiência de tratar timeouts de plataformas através de alertas na Dead Letter Queue (DLQ). Marcelo Rodrigues (Marcelinho) argumentou que a equipe precisa tomar uma decisão de negócio sobre o tempo limite para desistir de um lead ou realizar novas tentativas automáticas, em vez de sobrecarregar o Sniper com alertas contínuos sobre problemas de timeout ([00:22:06](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.bv5fc4vvhwh1)) ([00:23:45](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.eai33yc93jht)).
  - **Estratégia de Leads e Negócio**: Renan Santos explicou que, devido ao baixo volume atual de leads, a equipe tem focado em salvar cada oportunidade, contrastando com estratégias de cenários de alto volume ([00:27:53](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.trjjijp7fjux)). Foi consensuado que, além de tentar salvar leads, a equipe deve focar em melhorias arquiteturais que permitam decisões automatizadas de rejeição ou processamento ([00:26:22](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.qj7tr593pyl2)) ([00:28:43](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.qrtcrjveh2ei)).
  - **Pressure Test e Prazos**: Marcelo Rodrigues (Marcelinho) confirmou que continuará trabalhando na implementação da lógica de refluxo para troca de garantia e na funcionalidade de edição de proposta para o pressure test ([00:29:30](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.nqu67cv206de)). A equipe planeja focar nessas entregas antes do período de férias de Renato Filippelli ([00:30:11](https://docs.google.com/document/d/1J_Llq4bIHYIbZdc4Ck2i9t9kg0UagW9CT3VEqMyZXSc/edit?ouid=108913238464406425154#heading=h.h42m6yz39umd)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=0gmEbHypEfceXe6RvM77DxIOOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 31, 2026

## **core-component- tech alignment - Transcrição**

### **00:01:12**

  

**Marcelo Rodrigues (Marcelinho):** Bom dia.

**Renato Filippelli:** Ei,

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Renato Filippelli:** beleza?

**Marcelo Rodrigues (Marcelinho):** Beleza. Bot tá preguiçoso. Não sei porque ele não mandou aqui mensagem.

**Renato Filippelli:** Ah, é, fechei o Cláudio, nem abri ele. Final de semana eu deixo, tô deixando ligado por conta do SQS lá, mas só deu no sábado, acho.

**Marcelo Rodrigues (Marcelinho):** Então, acabei não incorporando lá o que você tinha mandado, cara. Como nossa, foi tanta subi código lá. Eu vou compartilhar depois outros times. Eu vi aqui que na verdade ele respondeu, mas é que ele o os pontos ele não respondeu. Foi por causa de pull down do alerta que reabriu. อ

**Renato Filippelli:** Acho que é só nós hoje. Угуm.

**Marcelo Rodrigues (Marcelinho):** Ninguém vai entrar. Somos só nós. Eh

**Renato Filippelli:** Como que tá ficando o esquema da IA lá, Marcelinho? Você acha que consegue dar um um overview?

  
  

### **00:05:07**

  

**Marcelo Rodrigues (Marcelinho):** Então, eh, a partir daí já já mandei lá pra frente, já tá o código já tá mergeado, tá preparado o Identity, só que o time de a Factory ainda ia construir,

**Renato Filippelli:** Mm.

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** eles não tinham construído ainda do lado deles. Então, eles estão tocando isso daí. Eu não sei se essa semana ou a outra que eles vão concluir.

**Renato Filippelli:** Mas como que ficou o fluxo, a sequência?

**Marcelo Rodrigues (Marcelinho):** Eh, vai, é a mesma coisa do atendimento, né, o do quando o cliente cai ali,

**Renato Filippelli:** Угуm.

**Marcelo Rodrigues (Marcelinho):** ele ele tem um atendimento, né, do WhatsApp e aí ele consegue eh subir agora documento lá. Então, falar:"Me manda aí o documento de identidade" e tal. Aí ele, a pessoa manda o documento de identidade. Própriar já faz a completa a tarefa lá para ele. Que

**Renato Filippelli:** Esse esse cenário ele vai usar quando o cliente tá na ainda não

**Marcelo Rodrigues (Marcelinho):** mais?

**Renato Filippelli:** finalizou a etapa de documentoscopia ou pode ser um refluxo também?

**Marcelo Rodrigues (Marcelinho):** Eu acho que funciona pros dois, né?

  
  

### **00:06:18**

  

**Marcelo Rodrigues (Marcelinho):** Eu não sei a trigger deles mesmo, como que tá? Eh, a gente acabou conversando mais sobre a solução lá, como é que ia fazer, porque tava mais complicadinha e não não foquei tanto na como que acessa a trigger deles, né? Como a gente não fez o teste ainda, eu também não vi como que era o fluxo completo, como que dispara esse atendimento aí, né? Porque realmente tem essa dúvida eh do canal, como é que a gente sabe que o canal tá sendo comunicado? Senão sempre ele vai receber mensagem do WhatsApp, né? E aí você tira da web, ele tá indo pela web e de repente recebe uma mensagem no WhatsApp do nada vai ficar ruim, né? De alguma forma acho que a gente tem que entender por onde que ele tá evoluindo para não outro canal não cortar ele da experiência, né?

**Renan Santos:** Bom dia, gizado.

**Marcelo Rodrigues (Marcelinho):** Bom dia,

**Renan Santos:** Que cortar o raciocínio ficar até às

**Marcelo Rodrigues (Marcelinho):** Ja.

**Renan Santos:** 9:30.

**Renato Filippelli:** Boa. Quer trazer algum ponto? Segunda é triste,

**Renan Santos:** Eu não lembro de nada, cara. Acabei de vir aqui.

  
  

### **00:07:20**

  

**Renan Santos:** Eu eu vim só eu vim só. É isso que é f\*\*\*, cara. Eu vi só para ouvir mesmo,

**Renato Filippelli:** né?

**Renan Santos:** porque eu eu sei que de manhã eu recebi três notificaçar de coisa que eu coloquei. Me lembre das 9 de de segunda-feira.

**Renato Filippelli:** Eu

**Renan Santos:** Aí eu apago da minha memória, cara. E eu não li ainda o que que são essas três coisas porque

**Renato Filippelli:** vou, eu vou mudar esse horário,

**Renan Santos:** eu Vamos tentar na terça,

**Renato Filippelli:** realmente até para mim fica complicado.

**Renan Santos:** cara. uma terça mesa que aí já é

**Renato Filippelli:** É, era mais por conta do Aurelio,

**Renan Santos:** um

**Renato Filippelli:** ele tinha essa agenda que acho que é eh o comitê da diretoria que ele não

**Renan Santos:** Mas Ah,

**Renato Filippelli:** participa,

**Renan Santos:** boa.

**Renato Filippelli:** mas vamos fazer nós.

**Renan Santos:** A terceira tem isso ou na

**Renato Filippelli:** É, não,

**Renan Santos:** segunda?

**Renato Filippelli:** esse horário ali ele sugeriu esse horário, mas eu vou tentar ver um melhor pra

**Renan Santos:** p\*\*\*\*, que que fica dando férias para cara?

**Renato Filippelli:** gente.

**Renan Santos:** Tá louco. Eu olhei semana passada, falei:"Ah, vai de novo." Pegou três dias,

  
  

### **00:08:09**

  

**Renan Santos:** né? Igual da última vez. Não, cara, pegou a semana inteira agora aqui. Volta só semana que

**Renato Filippelli:** Vou tirar todas as férias pendentes.

**Renan Santos:** vem.

**Renato Filippelli:** Aí só volta ano que vem.

**Renan Santos:** É, mas eu ia falar na segunda, ele quase não entra aqui também, né?

**Renato Filippelli:** Faz tempo, né?

**Renan Santos:** Só nas primeiras lá que ele entrou. Tentar terça ou quarta ali. Aliás, para mim esse horário, qualquer outro dia que não seja segunda, eu não tenho agenda. a maioria das vezes o pessoal costuma colocar agendas ao longo da semana assim, mas fixa não tem nenhuma, para ficar mais tranquilo.

**Renato Filippelli:** Mhm.

**Renan Santos:** Na segunda é o único que eu tenho uma agenda de conflito, tá? Que que eu tenho para trazer para vocês aí? A gente tá conversando sobre prioridade ainda. Então, o que que a gente tem para fazer agora? eh finalizar ali a e isso tem que sair, já tá em desen movimento, né, que é o revisão de dados, que é o pessoal vai testar hoje. Eu não consegui acompanhar muito de perto, cara. O Gustavo tá lidando ali e assim, Gustavo é daquele jeito mesmo, ele manda bastante mensagem, mas ele consegue, faz os testes, ele ele ele resolve ali, cara.

  
  

### **00:09:16**

  

**Renan Santos:** Eh, talvez demore um pouquinho mais, mas enfim, acho que o Vini tá ajudando ele e o e o Mateus também. Então, a princípio, eles já testaram em staging para first low funcionou, para Topapha, podem ter alguns problemas ainda que a gente não validou muitos cenários, mas Topap não tá em produção, primeiro ponto. Eh, e o segundo que daí a gente pode deixar pro time de NR lá testar depois, tá? Com cenários mais específicos, porque é meio chato, a gente não consegue criar ali topo para testar, para ficar pedindo pro Felipe também. Ele não passou um esquema lá de, pelo menos até onde eu conversei com eles ali, de como fazer esse criar esse lead, né? Porque é um esquema de campanha e tal. Então, dificulta um pouco, cara. A gente tá considerando subir mesmo, mesmo que seja só first row funcionando. E aí, Tap, eles vão testar depois. Eh, esse vai vai agora, tá? Aí, ao longo da semana a gente tem edição de débitos, cadastro edição de débitos,

**Marcelo Rodrigues (Marcelinho):** Per

**Renan Santos:** que é uma mudança ali, tá? Eh, opções, né? Não que a gente vai puxar todas.

  
  

### **00:10:15**

  

**Renan Santos:** cadastro edição de débitos, tem o IQ externo, aquela mudança que o pessoal sugeriu de formalização lá, a gente fazer isso pós assinatura, eh, enfim, por motivos lá que o pessoal discutiu. E o terceiro é o qual que eu falei, ah, o terceiro é a edição de fato de proposta que faz parte desse tema da revisão,

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Renan Santos:** que é um complemento dela. Então são esses três temas principais que a gente tem agora, só que a a gente conversou, né, Marcelinho até semana passada sobre muita, muito probleminha que a gente tá na esteira ainda, cara. Muito errinho, muita, eh, sei lá, uma falha de conversão em determinada etapa que a gente não sabe bem porquê, não sabe se é um erro. Então, Pix tá com um problema ali, que é o que a gente tá atacando agora. A gente sabe que o ATP tem alguns problemas e a gente peg descobriu agora que vistoria para para também tem problema lá para pro cenário de refluxo. Refluxo de vistoria não funciona. A pessoa cai na tela lá quando é refluxo, ela não vê uma vistoria nova ou enfim, tem um problema ali. Não vou entrar no muito detalhe, tá?

  
  

### **00:11:16**

  

**Renan Santos:** Mas não funciona. A gente poderia até desligar ali a parte de refluxo, mas tem poucos poucos usuários ali que chegam a gerar refluxo. Então tem essas quatro coisas, né? Esses probleminhas, cadastro de débitos, IQ externo ali pós e o edição de dados, tá? Que que a gente tem de número? Débito a gente sabe que é bastante caso que a gente dropa no final da esteira por causa de débito. Só só não assim é um volume grande, a gente só não sabe se o dado é isolado, tipo, só não foi porque tinha débito, por exemplo, ele pode ter débito e outras coisas e vai inflando o número, mas é o que o volume maior que a gente tem é de débitos. E o IKE é um, não é o segundo lugar lá, mas entre os temas que a gente tem o IQ. Então, talvez priorizar débito seja melhor pro final da esteira. Talvez priorizar o IQ também seja bom pro final da esteira. Edição de dados, edição de proposta, a gente não tem dado quantitativo. Então, a gente não sabe quantos lees chegam lá e desistem de assinar o contrato porque querem editar a proposta. A gente tem poucos dados qualitativos, que é quando alguém do comercial ligou pro cliente, o cliente falou:"Putz, eu queria editar o dado e não dá".

  
  

### **00:12:23**

  

**Renan Santos:** Ou a pessoa falou com a IA que ela queria editar os dados e não dá. É isso que a gente sabe que tem casos por causa disso. A gente não sabe volume. Então, olhando para volume, eu já tenho débitos e Q, depois vem edição de dados porque eu não tenho volume quantitativo. Pode ser que seja puxa mais, pode ser que não. Então são três temas que ajudariam, vamos dizer assim, a gente a converter mais, tá? E os bugs é bug em geral, né? Tipo, pessoa não avança do Pix, não é não é tão final da esteira esses bugs, né? a gente não tem nenhuma, a gente tem um problema de conversão ali no final, eh, que aí é o qualitativo que a gente tem, tem quem quer darado, quem tem tem quem não conseguiu achar o contrato. Então, o pessoal de contratez alteração lá já, né, para colocar nome dos contratos lá, porque o pessoal aparecia três IDs só pra pessoa, a pessoa se perdia porque o cartão era primeiro, umas coisas assim. Então, já fizeram essa correção lá do lado deles, deve ajudar com isso. Eh, enfim, esses é os números que a gente tem, tá, que a gente discutiu semana passada.

  
  

### **00:13:16**

  

**Renan Santos:** a gente não bateu o martelo de conseguir. Então na daily ali, agora eu vou falar com a Tati, né? Ver se ela tem alguma algum direcionamento. E na daily a gente provavelmente traz ali o que que a gente priorizaria, tá? E acho que é isso. O essa semana o o sniper vini a gente já fez a troca da semana passada ali, tem bastante desk, cara. A gente tá com bastante backlog de sniper a gente foi gerando, né, de conversas, de lag e tal, de coisas que a gente trouxe.

**Marcelo Rodrigues (Marcelinho):** O bote, o bote colocou muito também.

**Renan Santos:** Bote também tem o bote do Raul agora que tá pegando lá também baseado experiência, né? Ele pega no datog,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** acho que as coisas mais de fronte ali também tá trazendo.

**Marcelo Rodrigues (Marcelinho):** bom.

**Renan Santos:** Eh, então a gente tá levantando problema, a gente tá levantando vários. O f\*\*\* é que não é problema tão bem direcionado, a maioria deles, né? Eh, para análise, então demora um pouquinho, você tem que analisar, tem que investigar. Aí o que que a gente decidiu? Por isso que eu falei dos blocos ali, tá?

  
  

### **00:14:05**

  

**Renan Santos:** A gente decidiu pegar tudo que tem relação com Pix primeiro e puxar todos e tentar fechar um copo de Pix ali e resolver a parte do Pix, resolver aquilo, a melhorar a conversão, tá? Eh, não vai resolver 100%, mas a gente vai atacando e depois eh voltar para OTP. O A OTP é uma OTP é uma parada que fica muito de cara porque não deveria ter nada de de drop, cara. Eh, não não era para ter erro, não é para a pessoa chegar ali e ter problemas, porque ela é simples, eh, simplesmente recebendo e-mail e tal. Então, a gente tá tendo problemas de OTP em que a gente tem algumas hipóteses, mas a gente não validou nenhuma delas. Tem algumas possíveis melhorias ali e a gente não conseguiu atacar nenhuma delas também, porque aí a gente tem uns outros temas ali mais importantes. Então, a ideia é o sniper focar num bloco de Pix, tarefas de Pix que a gente já priorizou lá e se eventualmente surgir mais uma, fechou todas as as tesques que tem relação com Pix. a gente vai pra tesecem relação com problema de ATP.

**Renato Filippelli:** M.

**Renan Santos:** já pegou, que já tenham sido mapeadas, mas eventuais melhorias e daí é uma alguma análise para trazer, tá? Que que eu tô chamando aqui de melhoria?

  
  

### **00:15:07**

  

**Renan Santos:** A gente não pedir confirmação de e-mail para quem logou já por e-mail, para quem já tem o o e-mail trusted lá,

**Renato Filippelli:** Verify,

**Renan Santos:** é verify,

**Renato Filippelli:** verify.

**Renan Santos:** é verifier, eu sempre falo errado, né? para quem já tem e-mail verif poderia poderia pular eh permitir acho que é edição, eu tava na dúvida se ainda tem edição de e-mail lá ou não, não lembro agora, mas se não tiver talvez voltar a permitir a edição, porque era um problema lá atrás e agora talvez não seja mais. Eh, e telefônica. A gente não voltou mais a pedir, só que o telefone eu não nem sugeriria agora, cara, porque o telefone vai criar mais um atrito e a gente já tá com problema com e-mail ali. Então, vamos esperar tentar resolver essa questão de e-mail para depois pegar o telefone, porque se a gente colocar agora obrigatoriedade, telefone e de novo, o telefone para mim é mais importante. Para mim eu nem pedia de e-mail,

**Marcelo Rodrigues (Marcelinho):** Eh

**Renan Santos:** nem pedia do telefone. Só que isso olhando pra esteira nossa aqui até o contrato,

**Marcelo Rodrigues (Marcelinho):** Ja.

**Renan Santos:** talvez para depois o e-mail seja importante para comunicações e tal.

  
  

### **00:15:57**

  

**Renan Santos:** Não tenho certeza. Então, por isso que talvez os dois pesem ali, sabe? O E tem mais um cenário de que ser a relação da IA lá, tá? Que a IA também vai pular o ATP agora. Então, ela vai só marcar o ATP como eh approved ali sem pedir pro cliente fazer eh por porque não tem definição ainda de como fazer pelo WhatsApp mesmo, tá? Só que isso vai funcionar até um certo ponto lá que o Aurélio comentou que eu esqueci agora, quando a gente não vai mais poder, cara, alguma coisa da Person V2 lá, eu não lembro agora que daí ia ser obrigatório, mas não sei se é person ou alguma outra outro negócio lá de de risco lá que vai mudar ali, enfim, tem que pegar o o cenário completamente. Então tem um prazo assim, em algum momento pode ser que simplesmente alguém ligue uma chavinha lá e pare de funcionar, porque eles têm que obrigatoriamente pedir esses dados, tá? Ah, acho que lembrei. Tem que ser, a gente consegue salvar hoje sem com token de sistema e daí só

**Renato Filippelli:** Zo

**Renan Santos:** vai poder fazer com toque de usuário,

**Renato Filippelli:** Bora.

**Renan Santos:** uma coisa assim.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** É boa.

  
  

### **00:17:01**

  

**Renan Santos:** Aí é isso. Essa aqui é uma dança. Então eu vou ter que autenticar o usuário de alguma forma no WhatsApp para Iá poder usar o toque do usuário para fazer.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Então é é treta ali. Eu não sei se é o melhor caminho, eles ainda vão discutir, mas o ponto é esse. A gente pode não usar agora, só que em algum momento é usa

**Marcelo Rodrigues (Marcelinho):** Mas o o Z não tava falando isso porque isso daí é tudo junto, né?

**Renan Santos:** não.

**Marcelo Rodrigues (Marcelinho):** E eles já estavam estudando uma forma global de fazer isso, né?

**Renan Santos:** Isso depende disso aí, de como vai ser o global.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** Só que se esse esquema, se sair o esquema lá de você ter que usar o o global e a e a ia não implementou ainda, ela vai ter que parar para implementar. Acho que é mais isso aí.

**Marcelo Rodrigues (Marcelinho):** А

**Renan Santos:** Listença dependência,

**Renato Filippelli:** Bom, eh, você tem uma agenda agora?

**Renan Santos:** tá?

**Renato Filippelli:** Eu só queria puxar o tema OTP. Talvez vale a gente pensar um pouco melhor nop e possibilitar o cliente selecionar o qual verify ele ele tem, sabe?

  
  

### **00:17:51**

  

**Renan Santos:** Você escolheu um só.

**Renato Filippelli:** É, pode. Ele tem os dois. Ah, qual que você quer? Clica na caixinha de telefone ou e-mail. Ah, beleza. Confirmo. Não precisa ser os dois obrigatório, mas ele pode escolher dependendo do que ele tem, sabe?

**Renan Santos:** Não é uma ideia,

**Marcelo Rodrigues (Marcelinho):** é que ele sempre precisa assinar, né?

**Renan Santos:** cara.

**Marcelo Rodrigues (Marcelinho):** Por exemplo, a treta do telefone é que ele precisa assinar por SMS,

**Renato Filippelli:** Então,

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** no contrato em tela não vai ter mais

**Renan Santos:** Isso não vai ter,

**Marcelo Rodrigues (Marcelinho):** Tem também, né?

**Renato Filippelli:** isso.

**Marcelo Rodrigues (Marcelinho):** O token da Click Sign,

**Renan Santos:** vai ter, vai ter,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** porque é o token, cara. Não é o,

**Marcelo Rodrigues (Marcelinho):** É o token da Click Sign.

**Renan Santos:** não é o receber o contrato.

**Marcelo Rodrigues (Marcelinho):** É.

**Renato Filippelli:** A gente tá querendo tirar o token.

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** Não,

  
  

### **00:18:23**

  

**Renan Santos:** aí sim.

**Marcelo Rodrigues (Marcelinho):** mas é da Click Sign. Não tem como tirar o token aquele que sign para fazer

**Renato Filippelli:** Tem ele escrever o nome dele na

**Renan Santos:** Aí é aí eu tô

**Marcelo Rodrigues (Marcelinho):** auto?

**Renato Filippelli:** tela.

**Renan Santos:** considerando o Marcelinho aqui. O Renato é de cont lá.

**Marcelo Rodrigues (Marcelinho):** Vixe,

**Renan Santos:** Se eles querem,

**Marcelo Rodrigues (Marcelinho):** entendi.

**Renan Santos:** se eles querem resolver lá, melhor

**Renato Filippelli:** A Érica tá conversando com o Vitinho,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renato Filippelli:** com o pessoal ali, tá mais,

**Marcelo Rodrigues (Marcelinho):** entendi.

**Renato Filippelli:** a gente tá avaliando porque em teoria ele não,

**Renan Santos:** não.

**Renato Filippelli:** ele tá autenticado, né? Acho que o ponto é esse. Eh, ele tá na no ID, já tá autenticado, ele vai assinar em tela. Então, ele passou por uma verificação de de login na acreditas, né? Então,

**Renan Santos:** Mas assinar na aquela assinatura na mão mesmo ou assinatura igual do

**Renato Filippelli:** a provocação é não,

**Renan Santos:** docir um arquivo se eu quiser, alguma coisa assim?

  
  

### **00:19:02**

  

**Renato Filippelli:** aquele que você desenha um rostinho mesmo e passa, sabe?

**Renan Santos:** Boa. Bom, vale o test, cara. Eu eu

**Renato Filippelli:** Tem uns 18 tipos de autenticação ali que a gente tá,

**Renan Santos:** particularmente

**Renato Filippelli:** o pessoal tá tá avaliando para diminuir a fricção justamente por conta disso.

**Renan Santos:** acho péssimo isso aí. Mas assim, cara, assinatura hoje em dia, eu acho muito estranho ser válido ainda, cara. Assinatura literalmente assim, às vezes eu assino negócio f assim, cara, é só uma formalidade mesmo, porque realidade mesmo e tal. E no celular é pior, cara. O que eu já assinei no celular de ficar um troço que eu falo assim, cara, não dá para fazer melhor que isso, cara. Não tem problema, é só vai ser assim o nosso também não tem problema, só passa dentro. Mas enfim, entendi o ponto aí.

**Marcelo Rodrigues (Marcelinho):** Да.

**Renan Santos:** E o Docsign acho que nunca, eu nunca assinei Docsign não tem a opção de nunca peguei uma empresa que fez token Docsign,

**Marcelo Rodrigues (Marcelinho):** Eu

**Renan Santos:** eu tenho que pegar um código, foi sempre assinatura. você abre, só que daí esse em tela.

  
  

### **00:19:54**

  

**Renan Santos:** É que eu não sei no celular como é que é, cara, porque eu fiz um esquema de upload de assinatura dele, ter minha conta lá pelo CPF, ele já consegue puxar de outras assinaturas do VIS.

**Marcelo Rodrigues (Marcelinho):** já fiz esse tela. É um campinho

**Renan Santos:** É só que tem um novo agora que você não escreve. Isso que eu ponto.

**Marcelo Rodrigues (Marcelinho):** dele.

**Renan Santos:** Ele só escreve teu nome em letra cursiva.

**Marcelo Rodrigues (Marcelinho):** Ah, sim. Ah,

**Renan Santos:** Isso que eu

**Marcelo Rodrigues (Marcelinho):** mas eu uso de curso, não é aqui que a gente faz um negócio assim de curso.

**Renan Santos:** falo.

**Renato Filippelli:** É, acho que click sign às vezes chega pra gente assinar e ele você já fez uma vez,

**Marcelo Rodrigues (Marcelinho):** É.

**Renato Filippelli:** ele já remata, né?

**Renan Santos:** O nosso é documentos que a gente assina. Não sei por que que é é alguma coisa assim,

**Renato Filippelli:** Certeza.

**Renan Santos:** cara. Mas eu acho que a gente não assina coisa pela tech interno.

**Renato Filippelli:** Faz tempo que eu não assino,

**Renan Santos:** Enfim.

**Renato Filippelli:** né? Mas enfim.

  
  

### **00:20:33**

  

**Renan Santos:** Faz tempo que não tem nada para ensinar mesmo.

**Renato Filippelli:** É.

**Marcelo Rodrigues (Marcelinho):** Eh

**Renan Santos:** Boa. Mas é isso aí. E eu vou conversar agora com a Tati, ver o que que ela tem ali de definição.

**Marcelo Rodrigues (Marcelinho):** Eu

**Renan Santos:** Talvez ela me traga mais dúvida do que uma proposta pronta ali. E na dele a gente eh se alinha

**Renato Filippelli:** É, eu acho que o o sniper poderia de fato me pelo que eu entendi,

**Renan Santos:** lá.

**Renato Filippelli:** eu acho que o ideal ele focar nesses nessas convergências ruim dessas etapas aí,

**Renan Santos:** Isso é essa ideia.

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** ainda tô Ah.

**Renato Filippelli:** Pre Não,

**Marcelo Rodrigues (Marcelinho):** О,

**Renato Filippelli:** se precisar de mão, a gente vê que que ajuda. Mas acho que o Vini consegue.

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** купи

**Renan Santos:** o Marcelinho tá apoiando bastante com a questão de alertas ali,

**Renato Filippelli:** É.

**Renan Santos:** né? Então é um caminho, tá? Que eu acho que o que o que vai pegar muito pro sniper agora é isso, cara. A quantidade de alerta que a gente vem, se ele parar para, a gente tá com volume grande, se ele parar para analisar um por um, ele não vai conseguir focar nas correções, sabe?

  
  

### **00:21:21**

  

**Renan Santos:** que é o que rolou com a Mari, tipo o Gustavo também, acho que na semana dele lá, ele falou que codou pouco, assim, ficou pouca tesque porque era muito alerta para ficar analisando. Agora a gente tá melhor porque já tem uma análise automática, já uma pré-análise, né, do que dá para esperar um pouquinho. Então é que esse alerta é f\*\*\*, cara. Não dá para esperar, né? Você não sabe se o alerta é crítico ou não é. Aquela que a gente conversou, né? Que são os problemas de usar o slack como notificação. Ele não tem um nível ali que vocês que ele vai te notificar diferente se for um P1, P2, P3. ele vai sempre notificar o alerta. Aí você tem que pegar pela nomenclatura para saber se ele é crítico ou não é crítico ou enfim, pelo conhecimento ali. Acho que essa que é a dificuldade. Daí isso isso faz com que o sniper ou enfim o time tem que ficar sempre atento a qualquer alerta que aparece, sabe? Isso fica desviando o

**Marcelo Rodrigues (Marcelinho):** É, mas é que tem outra coisa pior, por exemplo, ah, alerta de SQS, cara, a gente não deveria depender só alerta de caiu no DLQ,

  
  

### **00:22:06**

  

**Renan Santos:** foco.

**Marcelo Rodrigues (Marcelinho):** por exemplo, porque DLQ a Ines já é morta, né, cara? Tipo, aconteceu muita coisa ali no meio, mas e aí essa DLQ aí,

**Renato Filippelli:** Teve time out, né?

**Marcelo Rodrigues (Marcelinho):** o que que impediu?

**Renato Filippelli:** Já deveria ter alertado o timeout das plataformas,

**Marcelo Rodrigues (Marcelinho):** É, por exemplo, o timeout de plataforma,

**Renan Santos:** É antes da DQ.

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** a gente tá atendo muito caso desse. Time out plataforma, como que a gente resolve ficar acionando o sniper, cara? A gente só tá gastando um tempo de sniper. A gente precisaria tomar uma decisão sobre isso. Ou a gente bota lá e reprocessa um longo período, tipo, ah, depois de uma hora tenta de novo automático.

**Renato Filippelli:** Ah.

**Marcelo Rodrigues (Marcelinho):** Precisa tomar uma decisão um pouco mais direcionada desses casos aí.

**Renan Santos:** É, a gente até tem tentado, cara, fazer isso, tipo, fala com motores para conversar com o fornecedor, que normalmente o fornecedor ruim ali, que é o carbing lá, né,

**Marcelo Rodrigues (Marcelinho):** Mas parece que tá degradando.

  
  

### **00:22:57**

  

**Renan Santos:** é o pior que a gente tem.

**Marcelo Rodrigues (Marcelinho):** O pessoal já aumentou o timeout, aí resolveu por último tempo, agora

**Renan Santos:** Então,

**Renato Filippelli:** É que é sazional,

**Renan Santos:** cara,

**Marcelo Rodrigues (Marcelinho):** piorou.

**Renato Filippelli:** né? Sei

**Renan Santos:** mas não, né, cara? O Ronaldo falou que como é que funciona carb dele lá,

**Renato Filippelli:** lá.

**Renan Santos:** eles têm atuação humana de validação em alguns casos. Então, por contrato eles podem levar até uma hora que ele falou, não, não tem,

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Renan Santos:** não tem hora fixo. Eh, quando eles recebem muita requisição lá, eles ficam travados mesmo e demora, não consegue atender. Aí eles, eles não tm um tempo fixo assim, tipo, tipo, de quanto tempo eu vou te responder? É um tempo variável de resposta em alguns cenários. Então, pode ser que eu bata daqui uma hora. Isso que eu falei com ele que é uma bosta de contrato, né? Eu eu não tenho como marcar um horário. Se eu bater daqui uma hora, pode ser que eles ainda não voltaram a conseguir atuar depois de uma hora, porque o volume deles tá muito grande, porque eles têm ação humana lá ainda.

  
  

### **00:23:45**

  

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Imagino que a ação humana seja tipo confirmação e tal,

**Marcelo Rodrigues (Marcelinho):** Mas, mas eu acho que não é nenhum problema pra gente, porque o que a gente precisa definir do nosso lado é tá mediante ao negócio,

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** do ponto de vista de negócio, quanto tempo a gente desiste. E aí o que que a gente faz, entendeu? Falta essa definição do nosso lado,

**Renan Santos:** Cara, eu por mim era instantâneo,

**Marcelo Rodrigues (Marcelinho):** ó. Uma hora,

**Renan Santos:** cara.

**Marcelo Rodrigues (Marcelinho):** eh, tipo, passou, caiu na DLQ, que que eu faço? Eu espero uma hora e jogo de novo pra fila principal. Eu acho que não tinha que ficar alertando toda hora o sniper.

**Renan Santos:** É boa.

**Marcelo Rodrigues (Marcelinho):** O sniper não tem atuação porque ele nem ele vai saber o que

**Renan Santos:** Mas mas para mim,

**Marcelo Rodrigues (Marcelinho):** fazer.

**Renan Santos:** cara, isenção é que é f\*\*\*. Assim,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** eu sou mais eh mais então

**Marcelo Rodrigues (Marcelinho):** então a isenção é o que a gente tá fazendo antes, né?

  
  

### **00:24:23**

  

**Marcelo Rodrigues (Marcelinho):** Obrigo, né? Só que aí tem aquela

**Renan Santos:** você e análise de isenção.

**Marcelo Rodrigues (Marcelinho):** treta.

**Renan Santos:** Para mim, cara, 5 minutos, 10 minuto, não é isento. Você não conseguir ter uma resposta,

**Marcelo Rodrigues (Marcelinho):** É

**Renan Santos:** não é isento. Vai vai ter que sobreir o documento,

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** sabe? Talvez seja uma experiência pior, mas p\*\*\*\*, ficar uma hora esperando sem saber o que vai seguir, talvez seja ruim.

**Marcelo Rodrigues (Marcelinho):** Hã.

**Renan Santos:** O ponto que o pessoal trouxe é se a gente conseguir fazer um esquema muito mais elaborado, né? Eu tô tentando isenção, aí o usuário seguiu até o final da esteira, mandou pix lá e só falta isenção. Se eu conseguir ter essa inteligência aí, beleza,

**Marcelo Rodrigues (Marcelinho):** consegue.

**Renan Santos:** eu espero até o usuário chegar até o final.

**Marcelo Rodrigues (Marcelinho):** É só

**Renan Santos:** Então, espera até o usuário chegar no final.

**Marcelo Rodrigues (Marcelinho):** desenhar.

**Renan Santos:** Se ele chegar no final, ah, acabou todos os customer dele ali, só falta agora essa isenção.

  
  

### **00:25:04**

  

**Renan Santos:** É a única step ativa. Aí desliga ela,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** ignora, faz o cliente subir o documento. Não faz ficar esperando,

**Marcelo Rodrigues (Marcelinho):** p\*\*\*\*, esse é um exemplo, cara. Mas não precisa assim fica,

**Renan Santos:** sabe?

**Marcelo Rodrigues (Marcelinho):** porque eu sinto que às vezes a gente fica meio com recear, ficar complexo. Não, cara, vamos desenhar a solução e a gente vê depois o que que, qual que é a solução ideal aqui de negócio é essa. A gente vê se dá ou não, porque senão a gente já mata a ideia no início e a gente fica perdido depois,

**Renato Filippelli:** Ja.

**Renan Santos:** Угу.

**Marcelo Rodrigues (Marcelinho):** porque aí fica toda hora, é pior ainda, fica alertando toda hora o sniper. Se a gente já tivesse colocado isso no desenho do workflow, o sistema ia se virar sozinho.

**Renato Filippelli:** É, mas é evolução. Acho que faz falta do do sniper entender isso, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Mas o problema é que tá direto,

**Renato Filippelli:** Ter essa.

**Marcelo Rodrigues (Marcelinho):** entendeu? por exemplo,

  
  

### **00:25:43**

  

**Renato Filippelli:** Não,

**Marcelo Rodrigues (Marcelinho):** essa semana

**Renato Filippelli:** tudo bem. Acho que vale parar para pensar e evoluir o fluxo.

**Marcelo Rodrigues (Marcelinho):** toda,

**Renato Filippelli:** Ah, isso aqui tá recorrente. Vamos entender o qu,

**Marcelo Rodrigues (Marcelinho):** que

**Renato Filippelli:** o que que tá acontecendo, o que que a gente consegue melhorar.

**Marcelo Rodrigues (Marcelinho):** isso?

**Renato Filippelli:** Acho que a gente deveria ter esse olhar também de evoluir o que a gente tem.

**Renan Santos:** E é,

**Renato Filippelli:** É porque vai ser sempre assim,

**Marcelo Rodrigues (Marcelinho):** Isso. Exato.

**Renato Filippelli:** sempre vai vir coisa nova.

**Renan Santos:** e a arquitetura é nossa, tá? a gente pode propor tranquilamente assim,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** tipo soluções que paraa arquitetura fazem mais sentido.

**Marcelo Rodrigues (Marcelinho):** É isso é melhor,

**Renato Filippelli:** Mas eu concordo que tem de isenções,

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** talvez a gente não precisaria e o redrive faz umas três vezes ou o processo tenta rodar sei lá quantas. A gente decide aqui e só notifica, ó, a gente vai tentar isso aqui, vai ter essa janela que vai demorar.

  
  

### **00:26:22**

  

**Renato Filippelli:** Se não chegar uma resposta, que que a gente faz? A gente tem fallback hoje, mas em algum momento a gente não vai ter mais. Então, o que que que é isso, né? vai para um

**Renan Santos:** Decida FBC ou decide rejeição. Tem até o cenário de consultor, cara. Só que consor não não, analista, né?

**Renato Filippelli:** consultor.

**Renan Santos:** Formalização da pessoa fazer a análise da isenção para fazer se a pessoa é isenta ou não. Só que pensando em é que não faz sentido. A gente vai implementar isso ainda, tá?

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Essa análise que seria manual vai ser implementado em algum,

**Marcelo Rodrigues (Marcelinho):** então, mas mas aí eu acho que faz sentido nesse ponto que você falou,

**Renan Santos:** acho que essa semana Так.

**Marcelo Rodrigues (Marcelinho):** o cliente se mostrou, demonstrou interesse, ele fez tudo, aí faz sentido. Yeah. Agora o cara que já abandonou o carrinho ali no início, cara, que se lasque.

**Renan Santos:** Ah, entendi. Levar levar pro

**Marcelo Rodrigues (Marcelinho):** Que nem lá o caso que eu peguei aqui, o cara não fez nada.

  
  

### **00:27:06**

  

**Marcelo Rodrigues (Marcelinho):** Eu peguei, fui lá, descartei o lead, entendeu?

**Renan Santos:** mano.

**Marcelo Rodrigues (Marcelinho):** Para que vai ficar pitando lá em DLQ? Eu tentei dar uma reprocessada em DLQ, falhou de novo o time out, eu falei:"Ah, cara, descartei o lead, pronto, abraço". Ele não evoluiu na esteira, então acho que é um bom indicador esse aí que você falou,

**Renan Santos:** Mas quanto tempo você esperou para ele evoluir também? Tem um tempo,

**Marcelo Rodrigues (Marcelinho):** cara.

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** Ele tava o dia inteiro lá tentando. Ele ficou, acho que era um alerta que deu, acho que logo depois do almoço e ficou lá pipocando DLQ e retry e realerta, realerta, realerta. Aí mandei retry de novo lá era perto das 6 horas, nada, não funcionou. Aí meu, deu umas 7 horas, falei:"Ah, tchau, descarte, se quiser

**Renan Santos:** A gente a gente tá com viés estranho por causa por ter um volume muito baixo de lead, cara. que eu falo, qualquer lead faz a diferença.

  
  

### **00:27:53**

  

**Renan Santos:** Um lead a mais o contrato faz a diferença.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** Um lead que a gente perde aqui, a gente tava brincando lá, né, que se eu perder cinco lead no Pix e eu converti oito. C lead é mais da metade do que eu tenho ali. Então não posso perder cinco lead no Pix hoje porque o nosso volume é muito baixo, cara. Só que, cara, a gente perde a o percentual de perda nosso é é muito maior. A gente converte lá na est antiga 6%, quer dizer que 94% dos líderes não vão avançar, não vão, vão desistir alguma hora, vão parar em algum momento, vão chegar até o final, não vão querer. A maior parte, cara, é muito pouco que a gente consegue converter no eh e não é não depende só do cliente, né? Às vezes o cliente tá engajado, chega em formalização e ele não pode porque, sei lá, tem alguma restrição e não dá para seguir. Então, a gente fica muito preso nisso, né? A gente quer salvar cada lead, mas p\*\*\*\*

**Marcelo Rodrigues (Marcelinho):** Eh,

**Renan Santos:** porque a gente tem pouco hoje. Se fosse o volume alto, cara, a gente já tava deixa quieto.

**Marcelo Rodrigues (Marcelinho):** Exato.

  
  

### **00:28:43**

  

**Renan Santos:** Porque, cara, a a área de negócio atua assim,

**Marcelo Rodrigues (Marcelinho):** Por isso que aí é a batalha.

**Renan Santos:** né, com com eles têm isso, essa visão de tipo queimar ali quando a gente tem um mês que o volume de muito grande.

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** Não, vamos queimar lá na PQ já que eles fazem, né? Vamos aumentar o regra lá de score,

**Marcelo Rodrigues (Marcelinho):** Hum.

**Renan Santos:** né? Vamos aumentar um pouco score para já baixar o volume aqui na PQ. Tipo, eh, é que a gente tá com pouco assim,

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** por isso que a gente tá muito apegado com querer salvar cada um.

**Marcelo Rodrigues (Marcelinho):** Então, mas a gente tá com pouco em termos. Esse é o ponto. Se a gente fizesse isso daí lá, a gente poderia, por exemplo, vamos ser mais criterioso na PQ na hora de mandar pro novo, coloca mais regras lá.

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** A gente consegue aumentar nossa fit

**Renan Santos:** mas eu é, eu não acho ruim, cara,

**Marcelo Rodrigues (Marcelinho):** flag.

**Renan Santos:** porque a gente deixava de olhar para melhorias de uma etapa, tipo, ah, a PQ tá descartando muito, mas como ela já descarta muito, às vezes tá descartando por erro e você nem sabe,

  
  

### **00:29:30**

  

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** você perde a visão assim, né, tipo de olhar ponta a ponta ou enfim,

**Marcelo Rodrigues (Marcelinho):** também então

**Renan Santos:** eu falei mais que eu gostaria aqui, vou Pô, vou pular pra próxima com a tática aqui para aproveitar esses 15

**Marcelo Rodrigues (Marcelinho):** só rapidinho. Pressure test.

**Renan Santos:** minutos,

**Marcelo Rodrigues (Marcelinho):** Eh, eu vou ter que fazer mais coisa do pressure test lá. Eh,

**Renan Santos:** cara.

**Marcelo Rodrigues (Marcelinho):** implementar.

**Renan Santos:** Isso aí é com o Renato, né? Porque a gente já,

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** eu já falei, eu já falei para você semana passada, pro Renato saber,

**Marcelo Rodrigues (Marcelinho):** Так.

**Renan Santos:** né? O, a gente tava pensando, não, que talvez falar com o Mateus para tirar o o Marcelinho do PR teste para ele dar um apoio aqui, né? S.

**Renato Filippelli:** Yeah.

**Renan Santos:** que uma reunião na sexta-feira, a gente falou:"Não, Marcelinho tá dedicado aqui pro time da IA." Eu falei:"Pô, mas tá dedicado no PR test, dedicado na Iá, não dá para se dedicar tudo também, né? Tem escolicação,

  
  

### **00:30:11**

  

**Renan Santos:** mas enfim. Aí ele deu lá o que que dá para segurar. Não dá, cara. Eh, talvez ele proponha mais uma semana de guerra aí pra gente parar todo mundo e e focar em melhorias, tá? E se for, vai ser nessa, tá? Porque semana que vem o o Renato tá de férias e fica duas semanas,

**Marcelo Rodrigues (Marcelinho):** Então, mas aí o que já combinou, eu vou ter que de fato implementar aquele sinal de refluxo que eu falei lá de troca de garantia.

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** Eu vou ter que implementar isso no orquestrador, cara. Eu vou inventar um fluxo que a gente não tem e nem vai usar em produção,

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** mas vai tá parametrizado lá no Nork Flow.

**Renan Santos:** tem que ser

**Marcelo Rodrigues (Marcelinho):** E o segundo depois é edição da proposta. Então é até aqui que tá combinado de eu evoluir o PR

**Renan Santos:** boa. Fechou.

**Marcelo Rodrigues (Marcelinho):** test.

**Renan Santos:** Vou lá então.

**Marcelo Rodrigues (Marcelinho):** Fechou. Valeu, pessoal.

**Renato Filippelli:** Так. Valeu, Marcelinho.

  
  

### **A transcrição foi encerrada após 00:31:12**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr