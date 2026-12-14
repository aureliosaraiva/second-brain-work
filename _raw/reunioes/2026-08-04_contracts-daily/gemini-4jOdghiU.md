# **ð Observações**  

 ago. 4, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MDRUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1aYePhjCc6nAoRqj4ETGj5LVd4GCgoNfmX6e4jOdghiU/edit?usp=drive_web&tab=t.n6s59hxcykrk) 

  
  

### **Resumo**

Reunião abordou atualizações técnicas e bloqueios regulatórios na plataforma com foco na implementação necessária de campos.  
  
**Atualizações V3 e Transição**  
Script para ajuste de CCB mãe permitiu testes. Removido código do Webhook para V3 com necessidade de definir estratégia de rollout.  
  
**Instabilidade de Ambiente**  
Validação de endpoints está paralisada devido à instabilidade no ambiente de stage. RFC enviada para revisão da equipe.  
  
**Bloqueio de Compliance**  
Exigência de compliance sobre endereços bloqueia a esteira de autoequity. Decidido realizar um spike para dimensionar esforços de implementação dos campos necessários.

  
  

### **Próximas etapas**

  - \[A equipe\] Analisar RFC: Ler a RFC criada por Maicon e adicionar comentarios pertinentes sobre o conteudo.
  - \[Renato Filippelli\] Criar atividade rollout: Criar atividade no quadro referente ao processo de rollout para a versao 3.
  - \[A equipe\] Discutir rollout V3: Discutir a melhor forma de realizar a migracao dos clientes para a versao 3.
  - \[Guilherme Malinski\] Consultar Ivan: Entrar em contato com Ivan para verificar a disponibilidade de apoio tecnico para a nova esteira de autoequity.
  - \[Guilherme Malinski\] Criar tarefa quadro: Documentar e detalhar a tarefa do spike no quadro para o estudo de novos campos de endereco.
  - \[Maicon Barbosa Fiuza\] Realizar estudo spike: Realizar estudo tecnico spike para viabilizar a inclusao de novos campos de endereco na plataforma.

  
  

### **Detalhes**

  - **Pequenas Evoluções e Transição para V3**: Maicon Barbosa Fiuza relatou que um script foi executado para ajustar a flag da Cédula de Crédito Bancário (CCB) mãe, permitindo que Felipe Zonato prosseguisse com os testes de reestruturação. Renato Filippelli mencionou a remoção de código no Webhook para a versão 3 e levantou a necessidade de definir a melhor estratégia de rollout para clientes que fazem a transição direta para a V3, propondo a criação de uma atividade para discutir esse processo ([00:04:09](https://docs.google.com/document/d/1aYePhjCc6nAoRqj4ETGj5LVd4GCgoNfmX6e4jOdghiU/edit?ouid=108913238464406425154#heading=h.u9oqj8idyjcm)).
  - **Validação de Ambientes e Endpoints**: Renata Dias Batista indicou que a validação de endpoints está travada devido à instabilidade no ambiente de stage, que não funciona desde o dia anterior. Maicon Barbosa Fiuza mencionou comentários sobre o trabalho de Mateus Alcova no CJ web, que se encontra em fase de validação, e também compartilhou uma Request for Comments (RFC) criada para revisão da equipe ([00:05:26](https://docs.google.com/document/d/1aYePhjCc6nAoRqj4ETGj5LVd4GCgoNfmX6e4jOdghiU/edit?ouid=108913238464406425154#heading=h.8ovlcc1mov97)).
  - **Bloqueio de Compliance e Necessidade de Novos Campos**: Guilherme Malinski comunicou que, conforme análise da equipe de compliance, é indispensável a manutenção dos dois endereços — residencial e do Gravam — na plataforma de BSP, não sendo possível realizar a substituição. Essa exigência inviabiliza a entrega da nova esteira de autoequity, configurando um bloqueio. Devido à baixa probabilidade de a equipe do banco conseguir priorizar a criação desses novos campos, Guilherme Malinski questionou se a equipe presente poderia assumir essa implementação ([00:06:55](https://docs.google.com/document/d/1aYePhjCc6nAoRqj4ETGj5LVd4GCgoNfmX6e4jOdghiU/edit?ouid=108913238464406425154#heading=h.esl5bzc4rdmb)).
  - **Decisão sobre Spike e Processo de Implementação**: Henrique Luiz Sousa e Guilherme Malinski concordaram em realizar um spike para dimensionar o esforço necessário para as alterações, visto que os campos precisam aparecer na plataforma BSP, no backoffice e para persons, em conformidade com as exigências do Banco Central ([00:08:01](https://docs.google.com/document/d/1aYePhjCc6nAoRqj4ETGj5LVd4GCgoNfmX6e4jOdghiU/edit?ouid=108913238464406425154#heading=h.8d15e6mzseio)). Guilherme Malinski informou que contatará Ivan para verificar a possibilidade de apoio e, na sequência, criará a tarefa no board para que Maicon Barbosa Fiuza conduza o estudo detalhado da implementação ([00:08:51](https://docs.google.com/document/d/1aYePhjCc6nAoRqj4ETGj5LVd4GCgoNfmX6e4jOdghiU/edit?ouid=108913238464406425154#heading=h.hexhwxhfijb2)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=GbCabcTr4stF09vhQtF5DxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 4, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:11**

  

**Renata Dias Batista:** Olá, bom dia, Michel.

**Maicon Barbosa Fiuza:** E aí, Renato? Bom

**Renata Dias Batista:** Tak.

**Maicon Barbosa Fiuza:** dia,

**Guilherme Malinski:** E aí, galera? Bom dia.

**Maicon Barbosa Fiuza:** E aí, mano.

**Renata Dias Batista:** Beleza. Bom dia,

**Guilherme Malinski:** Belê.

**Renato Filippelli:** Hello.

**Maicon Barbosa Fiuza:** Hello.

**Guilherme Malinski:** E aí, Renato?

**Maicon Barbosa Fiuza:** M.

**Guilherme Malinski:** Beleza?

**Renato Filippelli:** Beleza.

**Renata Dias Batista:** Bom dia. Tomou mel,

**Renato Filippelli:** Nossa,

**Renata Dias Batista:** Renato.

**Renato Filippelli:** tomei uns três chadas aí de ontem de noite.

**Renata Dias Batista:** Tomara que melhor logo.

**Renato Filippelli:** Ah, tô legal já.

**Maicon Barbosa Fiuza:** อ

**Henrique Luiz Sousa:** E aí, gente, bom dia.

**Guilherme Malinski:** E aí,

**Maicon Barbosa Fiuza:** E aí,

**Guilherme Malinski:** Nick?

**Henrique Luiz Sousa:** Ja.

**Maicon Barbosa Fiuza:** gente?

**Renata Dias Batista:** Bom dia, Ne.

**Guilherme Malinski:** Beleza.

**Maicon Barbosa Fiuza:** Eu acho que é a gente só, né?

**Guilherme Malinski:** Bora lá então.

  
  

### **00:04:09**

  

**Maicon Barbosa Fiuza:** Deixa eu lançar aqui pra gente. Boa. Começando pequenas evoluções. Esse cara aqui já subiu ontem. O Felipe Zonato tá fazendo um teste ali na parte de reestruturação. Aí a flag ali da CCB mãe, se eu não engano, tá desligada. Só que ele precisava que tivesse ligado ali para seguir com o teste dele. Aí eu fiz um script tesquec ali só para ajustar a CCB que ele precisava que tivesse anexada uma CCB mãe, né? Ele já tinha passado ali qual era o número. Aí já liberou os testes do lado dele de pequenos evoluções. Alguém quer comentar mais alguma coisa? Um b3 tem du aqui com

**Renato Filippelli:** Ah, eu puxei essa de de remover o código na W3. TR, desculpa,

**Maicon Barbosa Fiuza:** Renato.

**Renato Filippelli:** DV1 no Web Hook. E eu perguntei ali no canal, acho que a gente vai ter mais algumas tesques desse assunto. Tem clientes hoje que não passam por BCP Contra, que se chamam Click Sign direto, né?

  
  

### **00:05:26**

  

**Maicon Barbosa Fiuza:** Mhm.

**Renato Filippelli:** Aí precisa entender qual que é a melhor forma de fazer esse rollout aí para tudo para V3. Eu vou criar essa atividade, a gente vai discutir. S.

**Maicon Barbosa Fiuza:** Boa. Um a re tem a parte do

**Renato Filippelli:** Так.

**Maicon Barbosa Fiuza:** innerce.

**Renata Dias Batista:** Eh, esse aí eu consegui validar a primeira delas.

**Henrique Luiz Sousa:** Ja.

**Renata Dias Batista:** Eh, tô tentando validar a segunda, mas o ambiente de stage não tá funcionando desde ontem. Eh, coloquei aqui no grupo Ah, acho que o o Gustavo respondeu ali para conversar com ele, mas eh tá meio travado e aí eu já puxei a próxima, eh, para poder eh ir adiantando aqui o que der para poder deixar só os end points aí para nós, né, trocar ali o inverter a ordem.

**Maicon Barbosa Fiuza:** Лиза. Acho que o Data comentou no canal que eu acho que não sei se é, eu acho que essa daqui tá em Validation que ele já subiu, textou em stagion ali do Mateus Alcova para ajustar alguma coisa ali no acho que é no CJ web. E esse cara aqui eu vou mandar para vocês ali no canal.

  
  

### **00:06:55**

  

**Maicon Barbosa Fiuza:** Eu montei ali a RFC. Aí vocês puderem dar uma lida ali,

**Henrique Luiz Sousa:** Так.

**Maicon Barbosa Fiuza:** já deixar alguns comentários, tá? Vai ser massa. Aí eu tô disponível pegar outra coisa também. Tiver alguma tarefa aí mais quente, eu já posso ir dando uma

**Guilherme Malinski:** Boa.

**Maicon Barbosa Fiuza:** olhada.

**Guilherme Malinski:** Eh, eu tenho um póst dele que acho que deve ajudar nisso. Eh, eu mandei ali no canal, o time de compliance conseguiu analisar lá sobre o endereço residencial dentro da plataforma de BSP e eles precisam dos dois mesmo lá, tá? a gente não poderia substituir o endereço residencial do cliente pelo endereço do Gravam lá, que é o que vai subir para vincular, né? Eh, só que esses novos campos, eu eu tenho quase 100% de certeza que o time de Bank lá não vai conseguir priorizar do lado deles para eles criarem os novos campos, né, para receber o endereço lá dentro do da plataforma do banquinho. E isso daí vai ser um blocker para entrega lá de UF divergente da nova esteira de autoequity, né? Então aí até marquei ali, Henrique, você acha que a gente consegue assumir esse inercer do nosso lado?

  
  

### **00:08:01**

  

**Guilherme Malinski:** Eu não sei, não faço nem ideia do do esforço que é para colocar novos campos lá dentro do banquinho. Provavelmente eles devem eles,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** né, eu falaria ali com o Ivan para ver se eles conseguem alguém para nos apoiar,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** principalmente para a ajudar a fazer o estudo ali, né, do que que a gente vai precisar criar, como que a gente vai construir e depois ali na aprovação, validação do que a gente desenvolveu, né?

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Você acha que faz sentido?

**Henrique Luiz Sousa:** Vamos puxar o spike, ô Gui, aí a gente consegue ter uma dimensão aí do

**Guilherme Malinski:** Boa, porque vai travar essa entrega de alto se se isso não acontecer,

**Henrique Luiz Sousa:** tamanho.

**Guilherme Malinski:** né? Daí ou a gente ou o time de orquestração faria iners, só que a orquestração já tá com bastante coisa lá do lado deles, né? Eu acredito que eles também não conseguiriam.

**Henrique Luiz Sousa:** Uhum. Eu acho que daria para trazer para cá, né? A gente só a gente tem noção de do tamanho do das alterações e alguém apoiando de lá,

**Maicon Barbosa Fiuza:** Hum.

  
  

### **00:08:51**

  

**Henrique Luiz Sousa:** mas acho que acho que daria sim.

**Maicon Barbosa Fiuza:** Eh, até uma dúvida. Esses campos eles teriam que aparecer lá na plataforma BSP,

**Henrique Luiz Sousa:** Ah.

**Maicon Barbosa Fiuza:** tipo assim, ou é a gente mandar ela pro

**Guilherme Malinski:** Sim, teria que mandar lá porque eles falaram que só salvar esse endereço em ambiente fintec.

**Maicon Barbosa Fiuza:** É.

**Guilherme Malinski:** Então mdo lá que o MDO que eu digo backoffice, né? O backofice teria os dois endereços e persons também teria os dois endereços, né? Person, na verdade, o endereço do da residência e o endereço do carro. E aí o time de compliance falou que só nesses ambientes não serve ali para salvar os endereços, né? Tem que tá dentro da plataforma de BSP, que ela é regulamentada lá pelo Banco Central e tem que tá tudo bonitinho lá, né? Então teria que aparecer no front lá também os os dois endereços, tá? Mas é, eu vou falar com o Ivan aqui primeiro, então vou dar uma chamada nele aqui no slack, vou ver se alguém consegue apoiar aqui nesse, vou explicar o contexto ali para ele de como que vai funcionar e aí eu já passo para você então, ó, Mike, você que liberou ali da outra para você fazer esse essa spike, tá? Já vou chamar ele agora para liberar o quanto antes ali e aí eu já te passo alguém que vai poder apoiar você ali no estudo e eu crio a tarefa ali no board, tá? Detalhando certinho o que que vai precisar fazer,

**Maicon Barbosa Fiuza:** B

**Guilherme Malinski:** tá boa? Eu vou avisar ali no na

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** trad isso também. Beleza, boa. Acho que é isso, galera.

**Henrique Luiz Sousa:** Fechamos.

**Guilherme Malinski:** Show. Valeu, galera.

**Henrique Luiz Sousa:** Boa. Valeu, gente. Bom dia para todos.

**Guilherme Malinski:** Valeu.

**Renata Dias Batista:** Mais

**Henrique Luiz Sousa:** Bom trabalho.

  
  

### **A transcrição foi encerrada após 00:10:49**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr