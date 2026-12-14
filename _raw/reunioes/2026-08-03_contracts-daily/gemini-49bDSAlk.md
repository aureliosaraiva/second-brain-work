# **ð Observações**  

 ago. 3, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MDNUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1cShIgXIjoEFIKePJkaDkuyK90sDrQHS3_VN49bDSAlk/edit?usp=drive_web&tab=t.qqjcn5nv13tg) 

  
  

### **Resumo**

Reunião discutiu preparativos de eventos e alinhamento de processos técnicos internos com atualizações sobre migrações de sistemas.  
  
**Preparativos e modelos operacionais**  
Discussão sobre a urgência das preparações para o evento em setembro e críticas sobre a percepção de injustiça no modelo de trabalho presencial versus remoto.  
  
**Correção técnica no ClickSign**  
Decidiu-se implementar um bloqueio para prevenir a duplicação de signatários na plataforma, mitigando falhas decorrentes de requisições mal processadas.  
  
**Status de projetos e migrações**  
A equipe confirmou a conclusão da migração de widgets para o final da semana e priorizou a criação de novos passos no orquestrador.

  
  

### **Próximas etapas**

  - \[Renata Dias Batista\] Corrigir ClickSign: Melhorar os registros e adicionar uma verificação para prevenir a duplicação de signatários na ClickSign, corrigindo também o fluxo para apagar envelopes caso a criação falhe.
  - \[Maicon Barbosa Fiuza\] Migrar SCD: Aplicar mais detalhes ao documento no Confluence seguindo o estilo de RFC e aguardar a análise do banco de dados pelo time responsável.
  - \[Renato Filippelli\] Confirmar orquestração: Entrar em contato com o responsável pela equipe de orquestração para confirmar o status da priorização dos novos passos na API.

  
  

### **Detalhes**

  - **Preocupação com o evento Imperson**: Henrique Luiz Sousa iniciou a discussão expressando preocupação com a chegada do evento Imperson em setembro, destacando a necessidade de finalizar as preparações para o mesmo. Natan Rodrigues De Oliveira comentou sobre a dificuldade do processo, discutindo brevemente a terminologia utilizada para descrever a natureza do evento ([00:00:07](https://docs.google.com/document/d/1cShIgXIjoEFIKePJkaDkuyK90sDrQHS3_VN49bDSAlk/edit?ouid=108913238464406425154#heading=h.449hjx8sus2x)).
  - **Discussão sobre o modelo de trabalho presencial e remoto**: Henrique Luiz Sousa levantou um ponto sobre o relato de situações em que desenvolvedores são obrigados a trabalhar presencialmente enquanto a liderança permanece em regime remoto. Henrique Luiz Sousa expressou estranheza com essa prática, sugerindo que ela pode gerar distanciamento e ser percebida como injusta, uma opinião que também foi abordada no contexto da equipe ([00:03:49](https://docs.google.com/document/d/1cShIgXIjoEFIKePJkaDkuyK90sDrQHS3_VN49bDSAlk/edit?ouid=108913238464406425154#heading=h.1kwu2k2fl7cp)).
  - **Correção de duplicação de signatário no ClickSign**: Natan Rodrigues De Oliveira pontuou um problema de duplicação de signatários na plataforma ClickSign. Renata Dias Batista explicou que não foram encontrados logs que justificassem o erro, mas que a equipe está implementando uma solução para buscar os requisitos e adicionar um bloqueio (guard) para prevenir a duplicidade, já que o fluxo atual falha ao não apagar o envelope quando o documento não é obtido ([00:04:40](https://docs.google.com/document/d/1cShIgXIjoEFIKePJkaDkuyK90sDrQHS3_VN49bDSAlk/edit?ouid=108913238464406425154#heading=h.vt14xsi5kmt2)). Henrique Luiz Sousa sugeriu que o problema pode ter ocorrido devido a uma falha na requisição seguida de uma tentativa de reenvio, o que Renata Dias Batista confirmou ser uma possibilidade que será tratada com a melhoria do fluxo e a inclusão do bloqueio ([00:06:20](https://docs.google.com/document/d/1cShIgXIjoEFIKePJkaDkuyK90sDrQHS3_VN49bDSAlk/edit?ouid=108913238464406425154#heading=h.af6xjxbwwwgr)).
  - **Priorização do Backoffice Click V3**: Natan Rodrigues De Oliveira informou que a tarefa de refatorar e remover códigos ligados ao Backoffice Click V3 não é uma prioridade no momento, portanto, a atividade foi ignorada ([00:06:20](https://docs.google.com/document/d/1cShIgXIjoEFIKePJkaDkuyK90sDrQHS3_VN49bDSAlk/edit?ouid=108913238464406425154#heading=h.af6xjxbwwwgr)).
  - **Status do Inner Source Auto Equity**: Renata Dias Batista comunicou que o projeto Inner Source Auto Equity estava anteriormente bloqueado por problemas em testes e por uma funcionalidade de alternância (feature flag). Com a correção realizada por Renato Filippelli na sexta-feira anterior, Renata Dias Batista informou que atualizou a ramificação (branch) e está reiniciando os testes ([00:07:18](https://docs.google.com/document/d/1cShIgXIjoEFIKePJkaDkuyK90sDrQHS3_VN49bDSAlk/edit?ouid=108913238464406425154#heading=h.yl30h26gngfn)).
  - **Testes no cartão de contrato**: Natan Rodrigues De Oliveira relatou que está realizando testes no cartão de contrato, gerando propostas sem maiores impedimentos, e que a expectativa para o cumprimento do cronograma se mantém ([00:07:18](https://docs.google.com/document/d/1cShIgXIjoEFIKePJkaDkuyK90sDrQHS3_VN49bDSAlk/edit?ouid=108913238464406425154#heading=h.yl30h26gngfn)).
  - **Migração de SCD para Creditas Fintech**: Maicon Barbosa Fiuza atualizou a equipe sobre a migração de SCD para Creditas Fintech, informando que a documentação foi iniciada no formato de Request for Comments (RFC), conforme sugestão de Henrique Luiz Sousa ([00:07:18](https://docs.google.com/document/d/1cShIgXIjoEFIKePJkaDkuyK90sDrQHS3_VN49bDSAlk/edit?ouid=108913238464406425154#heading=h.yl30h26gngfn)). Maicon Barbosa Fiuza aguarda o retorno da equipe de banco de dados, para quem um chamado foi aberto, a fim de obter incrementos adicionais ([00:08:24](https://docs.google.com/document/d/1cShIgXIjoEFIKePJkaDkuyK90sDrQHS3_VN49bDSAlk/edit?ouid=108913238464406425154#heading=h.ltut8764j5ii)).
  - **Expectativa para migração de widgets IGT**: Natan Rodrigues De Oliveira questionou a equipe sobre a expectativa para a finalização da migração para as novas telas de IGT, visto que a equipe de IR (Relações com Investidores) deseja saber se pode desenvolver sobre os novos componentes. O grupo confirmou que a expectativa de conclusão permanece para o final desta semana ([00:08:24](https://docs.google.com/document/d/1cShIgXIjoEFIKePJkaDkuyK90sDrQHS3_VN49bDSAlk/edit?ouid=108913238464406425154#heading=h.ltut8764j5ii)). Guilherme Malinski perguntou se a migração para a nova arquitetura de auto é transparente, ao que Renato Filippelli recomendou validar pelo menos um fluxo para garantir que as alterações não afetem outros processos ([00:09:36](https://docs.google.com/document/d/1cShIgXIjoEFIKePJkaDkuyK90sDrQHS3_VN49bDSAlk/edit?ouid=108913238464406425154#heading=h.9kkelymxnhvv)).
  - **Criação de passos no orquestrador**: Renato Filippelli indagou sobre a responsabilidade pela criação dos novos passos no orquestrador. Guilherme Malinski esclareceu que a equipe de orquestração ficará responsável por essa tarefa assim que terminarem suas atividades atuais, acrescentando que o assunto já foi priorizado e discutido com Marcelinho e Renan ([00:09:36](https://docs.google.com/document/d/1cShIgXIjoEFIKePJkaDkuyK90sDrQHS3_VN49bDSAlk/edit?ouid=108913238464406425154#heading=h.9kkelymxnhvv)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=tzg36w0wiPCGhI5_24pcDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 3, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:07**

  

**Renato Filippelli:** Hallo

**Maicon Barbosa Fiuza:** Hello.

**Renata Dias Batista:** Bom dia,

**Maicon Barbosa Fiuza:** Bom dia.

**Natan Rodrigues De Oliveira:** Bom dia.

**Renato Filippelli:** Ja.

**Natan Rodrigues De Oliveira:** Vocês estão me ouvindo?

**Maicon Barbosa Fiuza:** Uhum. M.

**Henrique Luiz Sousa:** Gente, E aí, gente? Bom

**Renato Filippelli:** Bom

**Henrique Luiz Sousa:** dia.

**Renata Dias Batista:** Bom dia,

**Maicon Barbosa Fiuza:** Bom dia,

**Renato Filippelli:** dia,

**Henrique Luiz Sousa:** Mais uma semana iniciando. Eu comecei o mês de agosto preocupado com imperson. Falei: "Meu Deus, semana que vem tem Imperson".

**Renato Filippelli:** mês,

**Henrique Luiz Sousa:** Só que graças a Deus,

**Renato Filippelli:** mês que vem, né?

**Henrique Luiz Sousa:** só em setembro bateu aquela preocupaçãozinha assim, falei: "Nossa, eu não fechei casa, não fechei nada ainda, caramba, que eu vou fazer?" Tem mais umas semaninhas aí.

**Natan Rodrigues De Oliveira:** Tá uma mão esse imperso aí, hein?

**Henrique Luiz Sousa:** Hum.

**Natan Rodrigues De Oliveira:** Antes era todo Tá uma mão esse imperso aí. Antes era todo mês,

**Renato Filippelli:** Mamão ou mamãe?

  
  

### **00:03:49**

  

**Natan Rodrigues De Oliveira:** agora vocês de três não tá com uma mão.

**Henrique Luiz Sousa:** Eh,

**Natan Rodrigues De Oliveira:** mão.

**Renato Filippelli:** Não, não, não sabia dessa,

**Henrique Luiz Sousa:** é,

**Renato Filippelli:** desse termo não. Eu escutei, tá uma mãe, tá

**Natan Rodrigues De Oliveira:** Passinho.

**Renato Filippelli:** tipo,

**Henrique Luiz Sousa:** eh, dizem a mesma,

**Renata Dias Batista:** Ne.

**Henrique Luiz Sousa:** mais ou menos a mesma coisa,

**Renata Dias Batista:** Ne.

**Henrique Luiz Sousa:** mas eu já vi uma mão também.

**Renato Filippelli:** boa. Isso

**Henrique Luiz Sousa:** Eh, eu acho que deveria mudar.

**Renato Filippelli:** aí.

**Henrique Luiz Sousa:** Eu vi em alguns lugares que os deves vão eh eh presencial e o e a liderança fica remota.

**Natan Rodrigues De Oliveira:** Nada a ver isso aí, cara.

**Renata Dias Batista:** E teve gente que achou isso bonito.

**Henrique Luiz Sousa:** Hã. Ah,

**Renata Dias Batista:** E teve gente que achou isso bonito.

**Henrique Luiz Sousa:** sempre tem alguém que acha, né?

**Renata Dias Batista:** So isso.

**Henrique Luiz Sousa:** Não, mas eu achei meio estranho, né? Porque o o dev é obrigado aí presencial, mas a gestão pode ficar remota aí. Estranho, né?

  
  

### **00:04:40**

  

**Henrique Luiz Sousa:** começa a um distanciamento assim, né? Acho que os líderes acabam indo para tá junto com a equipe, né? Eh, sei lá, acharia meio injusto, pô. Bora lá para dele, galera.

**Natan Rodrigues De Oliveira:** Bora.

**Renato Filippelli:** Ah, fazer o quê, né?

**Natan Rodrigues De Oliveira:** Eu eu mando aqui hoje.

**Renato Filippelli:** Eu tô

**Natan Rodrigues De Oliveira:** Pode ficar tranquilo aí,

**Renato Filippelli:** tranquilo.

**Natan Rodrigues De Oliveira:** Renato.

**Renato Filippelli:** Eu sou cara de pau mesmo. Ка.

**Natan Rodrigues De Oliveira:** Tão vendo minha tela?

**Maicon Barbosa Fiuza:** Tam. M. Yeah.

**Natan Rodrigues De Oliveira:** Tá. Bora lá. Eh, falando de pequenas evoluções, tem uma aqui com a Renata, evitar duplicação de signatário na

**Renata Dias Batista:** Eh,

**Natan Rodrigues De Oliveira:** ClickSign.

**Renata Dias Batista:** isso aí tá bem estranho. Eu não achei nada na nos logs, alguma coisa que justificasse isso aí ter acontecido. Eh, agora tô implementando ali só para buscar os requirements, pra gente poder ver ali o que que aconteceu e tudo mais. Eh, tem um guard que tava tem um lugar onde eh adiciona os signers e depois faz o adiciona os requirements, que talvez pode ter falhado ali também, mas eh vai ser só eh melhorar os logs e adicionar esse esse guardiê mesmo para poder ver, porque assim não justifica, sabe, ter ter acontecido.

  
  

### **00:06:20**

  

**Henrique Luiz Sousa:** Pode ter acontecido uma falha na a requisição ter sido feita, mas o por fim falhou na aplicação e aí a gente tentou fazer de novo a requisição e adicionou.

**Renata Dias Batista:** Sim, pode ser. E essa essa falta de de guard, ele justamente não apagaria eh esse fluxozinho lá da Click, que a maioria dos outros apagam. Então você tenta fazer criar um envelope novo, ele apaga. Se não conseguiu documento também. E aí, só esse que ficou sem, então melhorar esse fluxo ali também.

**Henrique Luiz Sousa:** Tá. É exatamente isso que você vai fazer no no guard que você comentou. Ah, legal. Boa.

**Natan Rodrigues De Oliveira:** Boa. Fechou. Indo pro próximo épico aqui. Eh, visualização. Não, isso aqui tá cancelado. Backoffice. Click V3. Ainda tem uma pendência aqui, né? Refaturar, remover. Código ligado. Acho que não é prioridade para agora. Pulando. Eh, tá.

  
  

### **00:07:18**

  

**Natan Rodrigues De Oliveira:** Esse aqui é o winner source em auto equity, né? Manda aí.

**Renata Dias Batista:** Isso. Isso aí tava travado lá nos testes, depois tava travado na na Fiture Flag. O Renato corrigiu pra gente lá na sexta. Eh, e aí eu tô subindo aqui de novo, né? Atualizei minha brand. Tô subindo de novo para começar mesmo os testes.

**Natan Rodrigues De Oliveira:** Beleza. Esse aqui é eh esse aqui é o contract. Beleza. Esse aqui eu tô fazendo teste em nesse card, na verdade, né? Enquanto esses aqui aguardam, eh, tô capturando alguns erros ali, tô subindo de novo agora, gerando proposta e sem bloqueios, tá? Sem maiores bloqueios. Acho que a expectativa ainda se mantém. Beleza. E migrar scd para creditas fintec. Manda aí, Mar.

**Maicon Barbosa Fiuza:** Boa, boa. Tinha aberto uma página desse cara no Conference. Bati um papo com o Henrique na sexta, ele deu uma indicação massa ali de deixar no estilo de RFC.

  
  

### **00:08:24**

  

**Maicon Barbosa Fiuza:** Aí eu já deixei, tô aplicando ali mais alguns detalhes ali nesse cara. Acho que dá pra gente conversar um pouco amanhã já na parte do refino de algumas partes ali, mas tem um chamado também que eu abri pro pessoal de database ali para dar uma analisada no nosso banco. Aí tô aguardando também para ter mais incrementos nessa parte de banco.

**Natan Rodrigues De Oliveira:** Beleza, gente, de board. É isso, tá? De bord. É isso. Ah, só aproveitando aqui a dele. Eh, eu tava eu tava abrindo aqui o slide do Gui, eh, porque me perguntaram qual que é a expectativa pra gente terminar a migração para as telas do IGT, né? O pessoal de Eir, eles estão desenvolvendo algumas coisas em cima do nosso componente. Aí eles querem avaliar se ele já desenvolve em cima do do novo it. Aí eu passei que a expectativa ainda se mantém pro final dessa semana. Eh, vocês acham que que a gente pode manter? Principalmente rei eu, né? No caso, vocês acham que a gente pode manter isso aqui?

  
  

### **00:09:36**

  

**Renata Dias Batista:** Acredito que sim.

**Natan Rodrigues De Oliveira:** Beleza, fechou.

**Guilherme Malinski:** Uma vez que migra a nova arquitetura de auto para olhar para esses novos widgets aqui, isso é transparente lá para reestruturação e reestruturação ou não?

**Renato Filippelli:** É o mesmo

**Guilherme Malinski:** Que eles usam que eles usam a mesma estrutura,

**Renato Filippelli:** aplicação.

**Guilherme Malinski:** né, de de orquestração lá para chamar as

**Renato Filippelli:** É,

**Guilherme Malinski:** coisas,

**Renato Filippelli:** acho que é interessante a gente validar pelo menos um fluxo, mas mexido em um afet outro.

**Guilherme Malinski:** tá?

**Renato Filippelli:** Sim.

**Guilherme Malinski:** Beleza, show de bola.

**Renato Filippelli:** Eu só tô na dúvida o que que a gente combinou do orquestrador.

**Guilherme Malinski:** a criação,

**Renato Filippelli:** Que que a gente é a gente vai fazer?

**Guilherme Malinski:** a criação dos novos steps lá na lap,

**Renato Filippelli:** Eu eu sei que dá para pesquisar isso, mas eu sou ansioso. Eu perguntei

**Guilherme Malinski:** o time de orquestração que vai fazer, tá,

**Renato Filippelli:** aqui.

**Guilherme Malinski:** a criação dos steps lá. Aí eu já combinei com o Renan lá e aí ele ficou de passar pro time assim que eles finalizarem as tarefas que eles estavam puxando. Eu acho que isso aí já até foi priorizado,

**Renato Filippelli:** Boa.

**Guilherme Malinski:** tá? Que a gente até falou com o Marcelinho depois.

**Renato Filippelli:** É, né? Tá beleza.

**Guilherme Malinski:** Belê,

**Renato Filippelli:** Priorizado é muito forte, mas eu vou dar um toque no

**Guilherme Malinski:** boa.

**Renato Filippelli:** som.

**Guilherme Malinski:** Fechou, galera.

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** Fechou,

**Natan Rodrigues De Oliveira:** Vamos,

**Henrique Luiz Sousa:** pessoal.

**Natan Rodrigues De Oliveira:** gente.

**Guilherme Malinski:** Valeu,

**Henrique Luiz Sousa:** Boa semana para todos.

**Guilherme Malinski:** galera.

**Natan Rodrigues De Oliveira:** V semana para vocês.

**Guilherme Malinski:** Semana aí.

**Henrique Luiz Sousa:** Yeah.

**Erika Miwa Takahama:** Valeu, pessoal.

**Renato Filippelli:** Valeu,

**Guilherme Malinski:** Vo.

**Renato Filippelli:** pessoal. Vamos.

  
  

### **A transcrição foi encerrada após 00:11:14**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr