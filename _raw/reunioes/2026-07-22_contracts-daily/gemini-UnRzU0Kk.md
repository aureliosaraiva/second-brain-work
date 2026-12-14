# **ð Observações**  

 jul. 22, 2026

## **\[Contracts\] Daily**

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MjJUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1infGn3ynqVBumjMk5Wc3uCTzQgGyo4nqeXBUnRzU0Kk/edit?usp=drive_web&tab=t.wrxftx7nhcdz) 

  
  

### **Resumo**

Reuniões e desempenho financeiro debatidos com definição de plataforma para registro de notas e alinhamento técnico.  
  
**Reuniões e metas financeiras**  
Preferência pelo horário das 10 horas para encontros foi estabelecida. O Programa de Participação nos Lucros e Resultados alcançou a meta de 100 por cento no primeiro trimestre.  
  
**Definição de plataforma interna**  
A equipe decidiu formalizar as notas de reuniões diretamente na plataforma Gemini. Problemas no fluxo de trabalho do Contrad foram identificados devido a divergências entre nomes de branches.  
  
**Implementação e revisão arquitetural**  
Pull Request enviado para produção foi finalizado. Documentação de arquitetura está sendo regenerada para liberar o desenvolvimento de 4 subtarefas.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Investigar Workflow: Investigar a configuracao da branch master no workflow e consultar a equipe de infraestrutura sobre a alteracao da branch main para master.
  - \[Renata Dias Batista\] Gerar Documentacao: Gerar a documentacao dos subcards do ticket 227 e liberar para execucao.
  - \[Renata Dias Batista, Natan Rodrigues De Oliveira\] Analisar Desenvolvimento: Analisar as estrategias para dividir ou paralelizar o desenvolvimento dos cards.

  
  

### **Detalhes**

  - **Feedback sobre o Town Hall**: Maicon Barbosa Fiuza e Natan Rodrigues De Oliveira discutiram suas participações no Town Hall, observando que, embora não costumem comparecer, veem valor nos insights compartilhados ([00:00:19](https://docs.google.com/document/d/1infGn3ynqVBumjMk5Wc3uCTzQgGyo4nqeXBUnRzU0Kk/edit?ouid=108913238464406425154#heading=h.jyibmj2xfai6)). Eles expressaram que o horário ideal para o encontro seria às 10:00 da manhã, pois horários como 8:30 ou 9:00 não se encaixam bem na rotina, enquanto as 10:00 é um momento em que todos já estão instalados e trabalhando ([00:01:55](https://docs.google.com/document/d/1infGn3ynqVBumjMk5Wc3uCTzQgGyo4nqeXBUnRzU0Kk/edit?ouid=108913238464406425154#heading=h.29or0nte55vb)). Foi mencionado que as reuniões são gravadas e que existe um resumo gerado por inteligência artificial disponível para consulta posterior ([00:02:43](https://docs.google.com/document/d/1infGn3ynqVBumjMk5Wc3uCTzQgGyo4nqeXBUnRzU0Kk/edit?ouid=108913238464406425154#heading=h.qlfumuj9savt)).
  - **Discussão sobre o PLR**: Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza comentaram sobre o Programa de Participação nos Lucros e Resultados (PLR). Natan Rodrigues De Oliveira observou que, no primeiro trimestre, a equipe estava na faixa de 100% da meta e ressaltou a necessidade de verificar os números referentes ao segundo trimestre ([00:02:43](https://docs.google.com/document/d/1infGn3ynqVBumjMk5Wc3uCTzQgGyo4nqeXBUnRzU0Kk/edit?ouid=108913238464406425154#heading=h.qlfumuj9savt)).
  - **Plataforma para Notas da Reunião**: A equipe decidiu formalizar as notas desta reunião diretamente na plataforma Gemini, em vez de utilizar o Slack, para garantir que as informações fiquem salvas e disponíveis para consulta futura ([00:04:20](https://docs.google.com/document/d/1infGn3ynqVBumjMk5Wc3uCTzQgGyo4nqeXBUnRzU0Kk/edit?ouid=108913238464406425154#heading=h.f0pa40nfh879)).
  - **Configuração de Workflow do Contrad**: Maicon Barbosa Fiuza relatou problemas com o workflow do "Contrad", que falhou após a implementação. Após investigação com Cláudio, identificaram que o workflow aponta para a branch "master", enquanto o repositório utiliza a branch "main". Maicon Barbosa Fiuza está avaliando se é possível configurar essa definição ou se será necessário ajustar a nomenclatura da branch, observando que o projeto SGM já adota o padrão "master" ([00:05:34](https://docs.google.com/document/d/1infGn3ynqVBumjMk5Wc3uCTzQgGyo4nqeXBUnRzU0Kk/edit?ouid=108913238464406425154#heading=h.hxo2l0evlwpq)).
  - **Status de Implementação em Produção**: Natan Rodrigues De Oliveira confirmou que um Pull Request (PR) específico já foi enviado para o ambiente de produção, e Maicon Barbosa Fiuza concordou que o item pode ser finalizado e fechado ([00:06:32](https://docs.google.com/document/d/1infGn3ynqVBumjMk5Wc3uCTzQgGyo4nqeXBUnRzU0Kk/edit?ouid=108913238464406425154#heading=h.2x6od9s1tdey)).
  - **Revisão de Código e Documentação de Arquitetura**: Renata Dias Batista atualizou o grupo informando que o card do "TIP" está em fase de revisão de código, aguardando aprovação de um revisor. Além disso, Renata Dias Batista está regenerando a documentação para o card 227 e seus quatro sub-cards relativos ao desenho da arquitetura, visando liberar as tarefas para desenvolvimento. O grupo planeja coordenar com Natan Rodrigues De Oliveira formas de dividir ou paralelizar o trabalho de desenvolvimento para atender às expectativas de Guin ([00:07:48](https://docs.google.com/document/d/1infGn3ynqVBumjMk5Wc3uCTzQgGyo4nqeXBUnRzU0Kk/edit?ouid=108913238464406425154#heading=h.t0u828onas6y)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=_4DonkxwCRPh1GveB-HZDxISOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 22, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:19**

  

**Maicon Barbosa Fiuza:** E aí, Natã? Tranquilito.

**Natan Rodrigues De Oliveira:** Alô. E aí, Michel? Bom demais.

**Maicon Barbosa Fiuza:** B

**Natan Rodrigues De Oliveira:** Ah, é, eu não fui no último tund. Tem que dar uma lida depois.

**Maicon Barbosa Fiuza:** Hum. Aquela de onde foi madeirinha, né? Aquela lá de observar habilidade lá.

**Natan Rodrigues De Oliveira:** Oi, pode crer. Eu curti, eu curti alguns insightes ali pra gente. Interessante. Ô, cara, você você acostuma ir no town?

**Maicon Barbosa Fiuza:** É gravada a cal, né? Mas não muito, meu amigo. Eu vejo meus

**Natan Rodrigues De Oliveira:** Não, de boa. Aqui, aqui é um ambiente seguro,

**Maicon Barbosa Fiuza:** resultado

**Natan Rodrigues De Oliveira:** tá? Eu também não, eu também não acostumei. Não é para mim também

**Maicon Barbosa Fiuza:** da tá meio ruim assim.

**Natan Rodrigues De Oliveira:** é.

**Renata Dias Batista:** Bom dia,

**Maicon Barbosa Fiuza:** Bom

  
  

### **00:01:55**

  

**Renata Dias Batista:** Ne.

**Natan Rodrigues De Oliveira:** Bom dia.

**Maicon Barbosa Fiuza:** dia.

**Natan Rodrigues De Oliveira:** Para mim também é seria massa se fosse um pouquinho um pouquinho mais tarde

**Maicon Barbosa Fiuza:** Uhum. Nem assim,

**Natan Rodrigues De Oliveira:** assim.

**Maicon Barbosa Fiuza:** tipo 8:30 até já. Ah, eu tava acordado ali,

**Natan Rodrigues De Oliveira:** Ah,

**Maicon Barbosa Fiuza:** tava acordado não tava forte,

**Natan Rodrigues De Oliveira:** sei assim,

**Maicon Barbosa Fiuza:** tava com olho aberto, mas 9 hor 9

**Natan Rodrigues De Oliveira:** não sei se 8:30 8:30 resolveria para mim.

**Maicon Barbosa Fiuza:** horas,

**Natan Rodrigues De Oliveira:** O que o que o que seria safe assim, pô, eu sempre vou em todos os town seria colocar igual o nosso nosso alends às 10 horinha é o suit spot.

**Maicon Barbosa Fiuza:** p\*\*\*\*. Já tomei meu café, já tô sentadinho aqui,

**Natan Rodrigues De Oliveira:** Todo mundo já tá acordado.

**Maicon Barbosa Fiuza:** tudo arrumado, pá, não tem erro.

**Natan Rodrigues De Oliveira:** Já tô trabalhando há uns 30 minutos pelo menos.

**Maicon Barbosa Fiuza:** Tá,

**Natan Rodrigues De Oliveira:** Então,

  
  

### **00:02:43**

  

**Maicon Barbosa Fiuza:** tá safe. Cé já esquentou também, né?

**Natan Rodrigues De Oliveira:** é, mas eles fazem um resumo com Iá, né, do TW. Vou dar uma lida depois.

**Maicon Barbosa Fiuza:** f\*\*\*.

**Natan Rodrigues De Oliveira:** Mano, todo trimestre é recorde, velho. Como

**Maicon Barbosa Fiuza:** Aí, ó.

**Natan Rodrigues De Oliveira:** assim?

**Maicon Barbosa Fiuza:** Eu não lembro se eu tinha mudado. Acho que mudou, né? Quer dizer, eu lembro que teve uma uma cal com sindicato para definir algumas coisas, né,

**Natan Rodrigues De Oliveira:** Mhm.

**Maicon Barbosa Fiuza:** que é definir a mudança lá da PLR e tal, mas eu não lembro como que foi como ficou. Mas batendo as coisas, né, eu acho que talvez rolem ano que vem.

**Natan Rodrigues De Oliveira:** Ah, então pelo pelo primeiro trimestre eu vi que a gente tava na faixa do 100%. Aí tem que ver esse segundo esse segundo trimestre aí. Mas a gente tava na faixa de 100%. Uhum. Será que o pessoal não vem?

  
  

### **00:04:20**

  

**Natan Rodrigues De Oliveira:** Vocês querem fazer a C pelo

**Maicon Barbosa Fiuza:** Eu acho que vale mais,

**Natan Rodrigues De Oliveira:** Slack?

**Maicon Barbosa Fiuza:** né? Porque senão vai ficar só entre a gente, né? Ai, pessoal pega também.

**Renata Dias Batista:** Acho que vale a pena fazer aqui.

**Natan Rodrigues De Oliveira:** Beleza,

**Maicon Barbosa Fiuza:** OK.

**Renata Dias Batista:** Depois o povo dá uma uma olhadinha porque aí eu a gente tem umas coisinhas ali para discutir assim. Discutir não, né? Só para definir.

**Natan Rodrigues De Oliveira:** pode ser,

**Renata Dias Batista:** E aí eu acho que melhor hoje ser

**Natan Rodrigues De Oliveira:** pode ser.

**Maicon Barbosa Fiuza:** Ah, boa.

**Renata Dias Batista:** assim.

**Maicon Barbosa Fiuza:** É que ficar salvo também, né?

**Natan Rodrigues De Oliveira:** Beleza,

**Maicon Barbosa Fiuza:** No Gemini, nos notas. Ah,

**Renata Dias Batista:** É.

**Maicon Barbosa Fiuza:** então pode ser que eu deixa eu mandar

**Natan Rodrigues De Oliveira:** manda aí.

**Maicon Barbosa Fiuza:** aqui.

**Erika Miwa Takahama:** Bom dia, gente.

**Natan Rodrigues De Oliveira:** E aí, Eric? Bom dia.

  
  

### **00:05:34**

  

**Maicon Barbosa Fiuza:** Tô compartilhando já, né?

**Natan Rodrigues De Oliveira:** Tá.

**Maicon Barbosa Fiuza:** Deixa eu só fechar tudo aqui.

**Natan Rodrigues De Oliveira:** Tô vendo.

**Maicon Barbosa Fiuza:** Podia ter um botãozinho de fechar tudo. Começar aqui. Pequenas evoluções. Esse do workfhrow ontem eu subi o do contrad, só que ele tinha quebrado. Aí dei uma investigada com o nosso amigo Cláudio. Claudinho. Aí ele pegou um ponto aqui que eu vou Vou tirar uma dúvida depois que contrats a branch main dele lá tá como brint tá como main, né? Só que esse workflow lá do Creditas dev, ele aponta sempre pra brinch master. Aí na D para olhar ele nunca tava achando a brinch, né? Eu não sei se é algo que é configurado do lado de lá. Eu vou perguntar na Atlétic que o Aurel tinha aberto sobre isso ou se a gente teria que, sei lá, trocar a nossa brand para ser chamada main master, quer dizer, ao invés da main, mas o do SGM já tá já segue esse padrão de ser a master principal,

  
  

### **00:06:32**

  

**Renata Dias Batista:** No.

**Maicon Barbosa Fiuza:** né? Aí lá eu vou rodar para ver se se passa stagionaremente não quebrou nada, mas tem que mergar para rodar a pipe nova.

**Natan Rodrigues De Oliveira:** Sabe sebe Se se o quê,

**Maicon Barbosa Fiuza:** Eu

**Natan Rodrigues De Oliveira:** menino? Se tem como a gente sobrescrever pelo eh dentro de casa

**Maicon Barbosa Fiuza:** vou dar uma olhada, mas pelo Cloudinha me retorno no terminal,

**Natan Rodrigues De Oliveira:** mesmo.

**Maicon Barbosa Fiuza:** ele falou que não tinha nada configurável do nosso alo, não, que desse para alterar a branch ali, configurar qual branchia.

**Natan Rodrigues De Oliveira:** Não tá.

**Maicon Barbosa Fiuza:** Buenas, tem esse daqui contigo, meu bo. Esse é a que subiu já, né?

**Natan Rodrigues De Oliveira:** É, pode fechar,

**Maicon Barbosa Fiuza:** O fechar boa.

**Natan Rodrigues De Oliveira:** pode fechar.

**Maicon Barbosa Fiuza:** Aí tu criou em PR também, esse cara.

**Natan Rodrigues De Oliveira:** Sim,

**Maicon Barbosa Fiuza:** Ah,

**Natan Rodrigues De Oliveira:** subiu para

**Maicon Barbosa Fiuza:** top.

**Natan Rodrigues De Oliveira:** Prod.

**Maicon Barbosa Fiuza:** Que tá esse daqui. Tô esperando assinatura ainda para liberar.

  
  

### **00:07:48**

  

**Maicon Barbosa Fiuza:** Eu vi que o Renato subiu um carita desse hoje, mas eu acho que ele tá invalido. Tem tem uns quar

**Renata Dias Batista:** Esse do do TIP, ele tá para Code Review. E aí um uma pessoa diferente deu, comentou lá, eu revisei, aí tô esperando ela aprovar de novo para poder liberar para subir esse aí. Eh, aí agora de manhã e Natã, a gente deu uma olhada na questão dos cards,

**Maicon Barbosa Fiuza:** Так.

**Renata Dias Batista:** do desenho lá da arquitetura que a gente ficou de desmembrar depois. Eh, e eu tô gerando de novo agora os os o barplin lá do dos cards que eu já tinha gerado, que era do 2 eh 227. Então ele tem aos quatro subcards. E aí eu tô gerando aqui de novo a documentação para poder liberar ele pra gente poder começar a fazer. Ah, esse já pode ficar em du, né?

**Maicon Barbosa Fiuza:** Ah, deixa eu botar aqui. Boa,

**Renata Dias Batista:** Isso.

**Maicon Barbosa Fiuza:** boa,

**Renata Dias Batista:** E aí a gente vai, eu vou mandar aqui pro Natã,

**Maicon Barbosa Fiuza:** mano.

**Renata Dias Batista:** a gente vai dar uma olhada e ver também como é que faz, né, Natã, para poder dividir ou paralelizar de alguma forma que a o desenvolvimento do jeito que

**Maicon Barbosa Fiuza:** Bora.

**Renata Dias Batista:** o que o Guin tá esperando.

**Maicon Barbosa Fiuza:** Vou botar teu nome aqui que foi pro meu, não sei porquê.

**Renata Dias Batista:** Pode

**Natan Rodrigues De Oliveira:** Ah, quando quando você arrasta vai pro teu,

**Maicon Barbosa Fiuza:** Eu tô ficando meio livre.

**Natan Rodrigues De Oliveira:** né?

**Maicon Barbosa Fiuza:** Eu acho que logo logo eu posso pegar já alguma coisa aqui também.

**Renata Dias Batista:** ficar.

**Maicon Barbosa Fiuza:** Eu só vou ajustar esse negócio da pipe aqui. Precisar de uma mão aqui também estou disponível.

**Renata Dias Batista:** Acho que é isso então, né?

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** Beleza.

**Renata Dias Batista:** Beleza, então até mais, galera. Tá bom, moço.

**Natan Rodrigues De Oliveira:** Valeu, gente.

**Erika Miwa Takahama:** Valeu, pessoal. Tchau, tchau.

**Maicon Barbosa Fiuza:** Valeu, gente.

  
  

### **A transcrição foi encerrada após 00:09:56**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr