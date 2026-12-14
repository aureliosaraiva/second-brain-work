# **ð Observações**  

 jul. 22, 2026

## **Check point Modernização** 

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [Check point Modernização ](https://calendar.google.com/calendar/event?eid=MHJraTk2b2poNTEyY21zdXZpdWZ0N2lxaTRfMjAyNjA3MjJUMTIzMDAwWiBnYWJyaWVsYS5tYXJxdWVzMUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1gSjbCsCEbHyfzICFtr8IfbF_nO8Huk5O6Y2QHh21lM8/edit?usp=drive_web&tab=t.62uzt5l6f0uy) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1XzsDTOVJf0QFR3NEkIEtlD4TyD7joZjWrXnl3SQRWhQ/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Reunião abordou incidentes técnicos e estratégias operacionais para fluxos de leads e formalização de Top-up.  
  
**Incidente em leads**  
Queda no processamento de leads exigiu abertura de novo Boletim de Ocorrência de Produção. Equipes técnicas monitoram a persistência do problema para restaurar o fluxo completo.  
  
**Estratégia Top-up formalizada**  
Definida análise manual de 100% dos leads de Top-up pela equipe de formalização. Implementação gradual via feature flag garante estabilidade durante a transição da arquitetura.  
  
**Riscos e arquitetura**  
Incidentes no gravame demandam criação de checklist de regras para validação. Unificação de squads visa acelerar entregas da arquitetura e otimizar processos de formalização.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Analisar Politica: Analisar as opções de política de contrato e decidir sobre a automação ou formalização manual para o Topup.
  - \[Tatiana Nogueira, Ronaldo Dias\] Ajustar Workflow: Ajustar o workflow de Topup na ferramenta de decisões assistidas.
  - \[Edu Costa\] Definir Solucao Gravame: Realizar checkpoint com a equipe sobre a solução da rotina de baixa de gravame e CCB mãe.
  - \[Gabriela Marques\] Alinhar Esteira Cartao: Alinhar com Mazuk a reabertura da esteira de cartão de crédito para um grupo controlado de 50 clientes.
  - \[Tatiana Nogueira\] Instruir Time Formalizacao: Repassar para o time de formalização as instruções sobre a interpretação das variações de nomenclatura de restrições retornadas pelo sistema.
  - \[Ronaldo Dias, Eduardo Maçan\] Monitorar BOP: Acompanhar a investigação do novo BOP de Acquisition para resolver a interrupção no fluxo de leads.

  
  

### **Detalhes**

  - **Incidente no fluxo de leads de Acquisition**: Ronaldo Dias e Gabriela Marques discutiram uma queda significativa no recebimento de leads, onde eram esperados cerca de 1500 leads, mas apenas 200 foram processados pelo formulário de leads. Um reinício (restart) no sistema de Acquisition realizado ontem resolveu o problema temporariamente, porém o fluxo foi interrompido novamente, resultando na abertura de um novo Boletim de Ocorrência de Produção (BOP) para investigação técnica, com a equipe acompanhando a situação.
  - **Estratégia de formalização para Top-up**: Tatiana Nogueira informou que a política de contratos estava gerando cenários de "Greyzone" para Top-up, levando ao descarte automático de leads. A estratégia acordada é que 100% dos leads de Top-up passem pela análise manual da equipe de formalização no portal de operações, enquanto o time de motores ajusta a política para possibilitar decisões automáticas, com previsão de implementação para a primeira semana de agosto ([00:02:56](https://docs.google.com/document/d/1gSjbCsCEbHyfzICFtr8IfbF_nO8Huk5O6Y2QHh21lM8/edit?ouid=108913238464406425154#heading=h.m1257uox80lh)).
  - **Rollout de Top-up via Feature Flag**: Para garantir a estabilidade do processo de Top-up, será utilizada uma feature flag para liberar o fluxo de forma gradual, começando com um percentual baixo de leads. O volume de leads de Top-up é baixo em comparação com outros perfis, representando aproximadamente 2% do total, mas o objetivo é garantir que todo novo Top-up com CCB mãe nasça na nova arquitetura ([00:07:57](https://docs.google.com/document/d/1gSjbCsCEbHyfzICFtr8IfbF_nO8Huk5O6Y2QHh21lM8/edit?ouid=108913238464406425154#heading=h.ycpu2kgm3enx)).
  - **Integração de fluxos de trabalho**: Tatiana Nogueira e Ronaldo Dias alinharam a criação de uma tarefa no sistema de "Decisões Assistidas" para a política de contratos. Foi concluído que o fluxo de trabalho pode ser compartilhado entre Top-up e empréstimos (loan), sendo necessário apenas um ajuste no workflow específico para cada produto ([00:08:54](https://docs.google.com/document/d/1gSjbCsCEbHyfzICFtr8IfbF_nO8Huk5O6Y2QHh21lM8/edit?ouid=108913238464406425154#heading=h.3jxy00i6llo3)).
  - **Risco de liberação indevida de gravame (CCB Mãe)**: Gabriela Marques relatou um incidente onde o sistema de empréstimos (Loan) baixou o gravame de um cliente com CCB mãe e cartão de crédito bloqueado, sem verificar a existência de faturas pendentes. Edu Costa está liderando a busca por uma solução, que envolve a criação de um checklist de regras para o sistema. Ficou combinado que será tentado um teste com 50 clientes com CCB mãe, dependendo da aprovação de Mazuk e do alinhamento com o time de formalização, para validar o fluxo antes do comitê de cartões da próxima quarta-feira ([00:09:52](https://docs.google.com/document/d/1gSjbCsCEbHyfzICFtr8IfbF_nO8Huk5O6Y2QHh21lM8/edit?ouid=108913238464406425154#heading=h.e6od8lnd92p7)).
  - **Prioridades de lançamento de cartões**: A prioridade atual da equipe é o lançamento do cartão de Home Equity, considerando que o cartão de Auto Equity já foi lançado. O volume de adesão é uma meta a ser perseguida, e o plano de teste com 50 pessoas visa permitir o início imediato dessa estrutura, conforme discutido ([00:16:00](https://docs.google.com/document/d/1gSjbCsCEbHyfzICFtr8IfbF_nO8Huk5O6Y2QHh21lM8/edit?ouid=108913238464406425154#heading=h.1n5qasz0whpk)).
  - **Ajustes na política de Greyzone e Formalização**: A estrutura para o time de formalização atuar em casos de Greyzone na política de contratos já foi concluída e está disponível em ambiente de testes. Ronaldo Dias esclareceu que a equipe de formalização poderá aprovar casos onde a política gera Greyzone indevidamente. Haverá um esforço para normalizar as variações de texto dos fornecedores, tratando todas as variações como "sem restrição" quando aplicável, enquanto casos com restrições reais continuarão bloqueados ([00:16:59](https://docs.google.com/document/d/1gSjbCsCEbHyfzICFtr8IfbF_nO8Huk5O6Y2QHh21lM8/edit?ouid=108913238464406425154#heading=h.1u5bk2f6eevl)).
  - **Renda e tratamento de erros na política**: O tratamento para renda instável será finalizado e habilitado, dependendo apenas do OK final de Fernando. Adicionalmente, o time de motores implementará melhorias no tratamento de erros da política de formalização, introduzindo retentativas automáticas para reduzir a taxa de falhas, que atualmente gira em torno de 15% ([00:21:22](https://docs.google.com/document/d/1gSjbCsCEbHyfzICFtr8IfbF_nO8Huk5O6Y2QHh21lM8/edit?ouid=108913238464406425154#heading=h.25zqq66f2wzx)).
  - **Alinhamento das Squads**: Para otimizar a comunicação, Ronaldo Dias unificou as reuniões diárias (dailies) das squads de Orchestration e CJUS nesta semana. A decisão visa acelerar a entrega da modernização da arquitetura, tratando as squads como um time unificado apenas para este projeto, com a necessidade de definir se a unificação dos relatórios de status será mantida de forma permanente ([00:22:17](https://docs.google.com/document/d/1gSjbCsCEbHyfzICFtr8IfbF_nO8Huk5O6Y2QHh21lM8/edit?ouid=108913238464406425154#heading=h.r0jnop28yky3)).
  - **Carterização da Formalização**: O foco atual da carterização está na formalização, com um teste integrado agendado para sexta-feira. Tatiana Nogueira e Aurelio Saraiva expressaram preocupação com a gestão de volume, pois o aumento para 30% dos leads na nova arquitetura pode tornar o controle manual por planilhas inviável, exigindo uma solução mais escalável no quarto trimestre (Q4) ([00:25:30](https://docs.google.com/document/d/1gSjbCsCEbHyfzICFtr8IfbF_nO8Huk5O6Y2QHh21lM8/edit?ouid=108913238464406425154#heading=h.d3bgzjafybv3)).
  - **Acompanhamento do BOP de leads**: Em relação ao problema técnico persistente, Ronaldo Dias informou que o volume de leads permanece em zero e continuará pressionando a resolução do BOP, com Eduardo Maçan se juntando ao canal de acompanhamento para garantir visibilidade ([00:28:45](https://docs.google.com/document/d/1gSjbCsCEbHyfzICFtr8IfbF_nO8Huk5O6Y2QHh21lM8/edit?ouid=108913238464406425154#heading=h.ako44sj3u7sx)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ESFR7GylxrnCD1EeyJN7DxISOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 22, 2026

## **Check point Modernização  - Transcrição**

### **00:00:02**

  

**Ronaldo Dias:** tá com cara de brava

**Gabriela Marques:** tá

**Tatiana Nogueira:** Tá brava. Vai lá filha.

**Ronaldo Dias:** mesmo.

**Gabriela Marques:** brava.

**Tatiana Nogueira:** Sua mãe vai trabalhar.

**Ronaldo Dias:** Bom dia,

**Tatiana Nogueira:** Bom dizia.

**Ronaldo Dias:** gente.

**Eduardo Maçan:** Quanto a gente não começa, Ronaldo. Ontem, no final das contas,

**Gabriela Marques:** Eu

**Eduardo Maçan:** um restart lá em Acquisition resolveu o problema.

**Tatiana Nogueira:** Você

**Ronaldo Dias:** Aí relativo, tá? Ontem, aparentemente resolveu.

**Tatiana Nogueira:** nem se Gabi sabe.

**Ronaldo Dias:** No.

**Tatiana Nogueira:** Você viu que teve o primeiro BOP de modernização da arquitetura? Yeah.

**Gabriela Marques:** fiquei sabendo ontem que o Ronaldo comentou na reunião que a Yeah. tava acho que de alguma reunião,

**Ronaldo Dias:** É,

**Gabriela Marques:** acho que você comentou,

**Ronaldo Dias:** foi, é, foi na dele de CJUS,

**Gabriela Marques:** foi,

**Ronaldo Dias:** mas na verdade o BOP não foi só nosso,

**Gabriela Marques:** né?

**Ronaldo Dias:** tá? Foi de todo mundo que usa aquition.

**Gabriela Marques:** Hum. Ah.

**Ronaldo Dias:** Eu não sei porque só a gente levantou a bola,

**Tatiana Nogueira:** arquitetura atual também.

  
  

### **00:00:51**

  

**Ronaldo Dias:** porque eh alto era para ter entrado, sei lá, 1500 leades de pelo Lead Form entrou 200. Home baixou também vertiginosamente, ninguém levantou a mão. Eh,

**Eduardo Maçan:** Estamos de olho.

**Ronaldo Dias:** exato. Então, eh, ontem o pessoal restartou, aparentemente voltamos a ter fluxo de lead e eles iam reprocessar o passado. É, aparentemente ontem à noite o Felipe Core levantou a bola que também tá parou de entrar ali de novo e aí o pessoal tá no, abriu um BOP novo e tá investigando e de fato a gente tá desde aquele horário sem LID aqui também. Então, talvez tenha voltado o problema, porque acho que talvez só o restart contornou curto prazo, mas não resolveu. Ou pode ter alguma outra causa, mas tá mais uma camada de aquisition. Aparentemente

**Gabriela Marques:** Mas é só alto ou tá impactando todos os produtos?

**Eduardo Maçan:** Não, também pelo que o

**Ronaldo Dias:** ontem à tarde foi home.

**Eduardo Maçan:** Ronaldo

**Ronaldo Dias:** Hoje eu não sei dizer. Hoje eu não olhei para ver como é que tá.

**Gabriela Marques:** Tudo.

**Ronaldo Dias:** Pera aí, deixa eu dar um check em home rápido.

**Eduardo Maçan:** vai lá. É porque se tiver algum problema emision eles direcionam todo mundo,

  
  

### **00:02:02**

  

**Ronaldo Dias:** Deve ser tudo.

**Eduardo Maçan:** né?

**Ronaldo Dias:** É.

**Gabriela Marques:** Sim. Então, por isso, por isso que eu perguntei. p\*\*\*, que bosta,

**Eduardo Maçan:** pegar uma água,

**Gabriela Marques:** hein?

**Eduardo Maçan:** mas tô ouvindo vocês aqui.

**Gabriela Marques:** Tá. Quem que tá responsável lá por acquisition?

**Tatiana Nogueira:** É o

**Ronaldo Dias:** É o Léo produtos.

**Tatiana Nogueira:** Léo.

**Ronaldo Dias:** É o Léo El é o

**Gabriela Marques:** Eu acho que tá com a Carol também.

**Ronaldo Dias:** Shinon.

**Gabriela Marques:** A Carol tá de férias.

**Tatiana Nogueira:** É, acho que tá com a

**Gabriela Marques:** Tá bom. Bom, Ronaldo,

**Tatiana Nogueira:** Carol.

**Gabriela Marques:** você precisar de alguma ajuda com alguém lá, você me avisa,

**Ronaldo Dias:** Ah, não,

**Tatiana Nogueira:** É que o Ronaldo tá com Deus.

**Ronaldo Dias:** mas geralmente o BOP,

**Gabriela Marques:** tá?

**Tatiana Nogueira:** vai resolver.

**Ronaldo Dias:** o BOP a gente, o Reginaldo de Acquisition tá, tá acompanhando lá também. Então,

**Gabriela Marques:** Pronto.

**Ronaldo Dias:** eh, quando é BOP, a galera se engaja,

**Gabriela Marques:** Tá bom.

**Ronaldo Dias:** tá?

**Gabriela Marques:** Fechado. Vamos lá. que temos de

**Tatiana Nogueira:** Então,

**Gabriela Marques:** novidade?

**Tatiana Nogueira:** acho que vale a pena a gente falar do geralzão aí do programa.

  
  

### **00:02:56**

  

**Tatiana Nogueira:** Não tem nenhum material para mostrar, mas a gente bateu um papo porque tem muita coisa dependendo da outra, né? Então eu tava até um papo agora com o Rodrigo, eh, aí dando visibilidade ali de top, né? Então, de top, a gente, talvez o Rodrigo até deveria estar nesse papo, né? Não sei. Eh, mas a gente eh pegou ali a questão que a política de contrato ela vai dar Greyzone para Topap e aí dando Greyzone, no cenário atual, ele descarta. Aí eu falei: "Tá bom, eh, não vou descartar o lead top, então o que que eu tenho que fazer?" ou a política toma a decisão automática ali para poder aprovar, ou ou rejeitar o cliente. E aí isso é um ponto que tá em aprovação com Rômulo hoje de manhã, tá? Eh, ou segundo ponto é o time de formalização analisar 100% dos leitad stop. E aí assim, eh, paraa gente ter essa opção de automatizar, tem a questão do do rômulo da OK e o pessoal de motores fazer o ajuste na política para ela tomar decisão. E aí o time de motores só consegue puxar na primeira semana de agosto porque eles estão priorizando outras coisas aqui para first low, eh, e até outras áreas ali, né?

  
  

### **00:04:12**

  

**Tatiana Nogueira:** Tem coisa de cartão, enfim. Eh, então o que que a gente alinhou? E aí eu tô fechando isso hoje, vou ver se à tarde a gente consegue fechar. 100% dos leaders de top vão passar por uma decisão de um analista de formalização, que é o que acontece hoje. Depois a gente vai evoluir, se tiver o OK do Rômulo, para ter decisão automática da política e já direcionar isso e direcionar o time de motores para eh ajustar a política para ela tomar decisão automática. Essa parte pro time de motores, só para concluir, essa parte pro time de motores para eles eh tomar a decisão automática, independente do Rômulo dar OK ou não, eu falei: "Meu, vamos fazer, porque em último caso a gente manda pro time de formalização a decisão do da política e ele só dá um double check." E aí até uma forma da gente convencer o rômulo que dá para automatizar. M.

**Gabriela Marques:** Aí, aí, Tati, da sua frase, você disse: "Hoje já é assim". Então hoje todo mundo que pede um top já passa obrigatoriamente 100% das pessoas pela mesa de formalização.

**Tatiana Nogueira:** Sì. M.

**Gabriela Marques:** Então eu não vejo problema nenhum da gente começar dessa forma.

  
  

### **00:05:25**

  

**Gabriela Marques:** nós não estaremos dando mais trabalho para eles. Já é o que eles fazem hoje. A gente só precisa garantir que o trabalho que é feito hoje, que provavelmente deve ser feito, aí vou chutar no MDO ou em algum outro sistema, eles consigam fazer talvez dentro do portal de operações. A gente segue dessa forma e como uma evolução, eu tô 100% de acordo com você. Aí a gente vê um jeito de isso,

**Tatiana Nogueira:** Isso é

**Gabriela Marques:** tá numa política da gente automatizar alguma etapa, mas acho que tranquilo.

**Tatiana Nogueira:** é aí isso.

**Gabriela Marques:** No.

**Tatiana Nogueira:** Até vou querer dar visibilidade no GT, porque assim, não sei o quanto eh tá no radar do Lucas, do Svebel de que Topap vai entrar manual também, não vai ter eh automação,

**Eduardo Maçan:** É,

**Tatiana Nogueira:** né?

**Eduardo Maçan:** mas não é alguma coisa que é uma limitação técnica ou do nosso projeto, né?

**Tatiana Nogueira:** Não é limitação técnica,

**Eduardo Maçan:** Eh,

**Tatiana Nogueira:** é decisão do Romo.

**Eduardo Maçan:** aí eu acho que a gente tem sim que seguir nessa nesse modo trator. A gente não tem uma uma bandeira automática. Vamos fazer manual. Talvez algum atrito que a gente tem aí seja que, sei lá, eu não conheço a interface do MDO assim de cabeça, não lembro, mas muito provavelmente eles Yes. tem alguma facilidade de atuação lá que eles não vão ter.

  
  

### **00:06:41**

  

**Eduardo Maçan:** Talvez eles vão ter que ir em mais telas no portal de operações. E isso é é by design, né? A gente tá segmentando os domínios ali dentro.

**Tatiana Nogueira:** E

**Eduardo Maçan:** Então, talvez a gente tenha que só negociar isso porque vão ter o mesmo tanto de trabalho, Gabi, mas o trabalho talvez não seja tão streamline de quanto é agora.

**Gabriela Marques:** Sim, sim. E talvez até adicionando maçã, talvez eles tenham que lidar com os dois sistemas por algum período, com que eles já conhecem hoje e com o portal de operações. Então é importante a gente alinhar muito bem ali com a Raquel, com o time dela de formalização e alinhar que talvez haja de repente alguma perda de produtividade, porque justamente eles vão sair de um ambiente super conhecido, que já tem anos que eles trabalham e vão migrar para alguma coisa que seja nova. Eu acho que vale pontuar essas coisas e alinhar muito bem com a Raquel e e puxar muito o time da Raquel para entender o que que eles precisam para dar continuidade ao trabalho que é feito hoje lá dentro deve ser dentro do MDO.

**Tatiana Nogueira:** É,

**Eduardo Maçan:** É um comentário rápido.

**Tatiana Nogueira:** mas

**Eduardo Maçan:** Eh, eh, e eles vão começar pequenos também,

**Tatiana Nogueira:** desculpa,

**Eduardo Maçan:** né? a gente não vai, não vai ser tudo que vai passar pela Então também tem essa atenitante.

  
  

### **00:07:57**

  

**Tatiana Nogueira:** é, os casos de tapap, a gente tá colocando uma fiture flag, que daí a gente pode filtrar tanto por percentual quanto por CPF, pra gente garantir que tá dando certo. Então, a ideia é a gente filtrar por eh por ticket, por ticket, não, por percentual mesmo, porque daí a gente coloca percentual baixo e, enfim, estando tudo OK, a gente vai aumentando. Eh, mas aí vai ter que aumentar rápido, né? Porque tem aquele compromisso de todo o topup poder ter que com CCB mãe poder nascer já na nova arquitetura.

**Ronaldo Dias:** Mas O de top é baixo,

**Tatiana Nogueira:** Eh,

**Ronaldo Dias:** desculpa.

**Tatiana Nogueira:** sim.

**Ronaldo Dias:** É florfila aqui,

**Tatiana Nogueira:** M.

**Ronaldo Dias:** tá gente? A gente tá falando de 2% dos leads, eles convertem bem. Então acho que esse é um ponto. Pode ser que comparativamente com first lone, eles vão chegar mais no final da esteira ali paraa formalização, mas no volume no topo é é muito pequeno recomparado aos outros perfis.

**Tatiana Nogueira:** Por e aí a gente, eu já tô com esses alinhamentos com o time de formalização, tá? E foi aí que a gente pegou, na verdade foi uma falha nossa, tá? Não ter identificado isso.

  
  

### **00:08:54**

  

**Tatiana Nogueira:** E aí a gente a gente vai correr agora de criar essa estrutura no portal de operações. O que eu vou alinhar hoje à tarde é o time de orquestration já tá criando uma tarefa ali no decisões assistidas. de de GRON de política de contrato. Então eu vou avaliar hoje à tarde com o Ronaldo se dá pra gente reaproveitar ali alguma coisa, tá? Então a ideia,

**Ronaldo Dias:** Eu acredito que dá para ser a mesma tarefa, Tati.

**Tatiana Nogueira:** eu também acho,

**Ronaldo Dias:** É só tem uma,

**Tatiana Nogueira:** só sinalizar que é top, né?

**Ronaldo Dias:** eu acho que só precisaria do ajuste de workflow, porque o workflow de top é diferente do de lô,

**Tatiana Nogueira:** Isso eu também acho.

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** Boa.

**Ronaldo Dias:** Mas a tarefa para mim é a mesma,

**Tatiana Nogueira:** À tarde a gente fala. É boa.

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** Eu tô com a expectativa de ser algo simples e a gente conseguir fechar. E aí, por que que eu falei desse caso? Porque daí, eh, Gabi,

**Aurelio Saraiva:** M.

**Tatiana Nogueira:** tem aquela questão Então não faz sentido eu subir essa iniciativa de top com CCB mãe, se não subir CCB mãe. Então eu queria usar essa agenda pra gente tentar se organizar em relação a CCB mãe, cartões, Sopap, quando que a gente se organiza para subir cada uma dessas coisas e expansão de perfis,

  
  

### **00:09:52**

  

**Gabriela Marques:** Você você tava ontem,

**Tatiana Nogueira:** né?

**Gabriela Marques:** Tati, no Ah,

**Tatiana Nogueira:** Só que eu saí quando deu o horário e acho que vocês continuaram.

**Gabriela Marques:** é verdade. Não, era porque era para ser uma reunião de 30 minutos e foi 1 hora30. A gente terminou era 6 e pouco da tarde subestimamos o a complexidade do assunto. Bom, o que o que que o que que tá rolando, né? Até para colocar todo mundo aqui na mesma página. A gente teve um caso de um cliente que tava na estrutura de CCB mãe, tinha um cartão de crédito, mas ele não tinha ativado o cartão ainda, o cartão tava bloqueado. E essa pessoa foi, eu acho que com 15 dias depois que tinha tomado o auto equity, quitou antecadamente o auto equity. Que que aconteceu? Lowan tem uma rotina de baixa de gravame junto com BSP. Lowan vasculha os contratos que estão ativos da pessoa. Se a pessoa não tiver mais contrato ativo, Lowand dispara um comando lá para BSP e BSP faz a baixa do gravame da B3.

**Aurelio Saraiva:** Че?

**Gabriela Marques:** Esse caso, o que que aconteceu? Como ele quitou antecipadamente a CCB e aí eu entendo que é um core case, tá?

  
  

### **00:11:04**

  

**Gabriela Marques:** que ele pegou acho que uma CCB de sei lá, 12, 18 meses e quitou em 15 dias. Isso é difícil acontecer, mas aconteceu. Eh, como ele quitou a CCB antecipadamente, BSP foi lá e baixou o Gravame. Só que BSP baixou o Gravame sem checar se o cartão estava desbloqueado e com fatura pendentes e sem checar se aquele cliente tava numa estrutura de CCB mãe. Então a gente correu um risco de ter tido um gravame baixado e eventualmente a pessoa ter uma fatura ainda em aberto. Se ela não pagasse a fatura, a gente ia não ia ter como emitir uma CCB ou ia emitir uma CCB clean, porque o o o alienação já tinha sido baixada. Então isso acendeu uma luzinha amarela que essa rotina que existe hoje em Loana, ela precisa mudar. E aí tá rolando uma discussão grande de domínio, quem vai fazer o quê? Acho que é isso que talvez que tá que tá pegando mais, porque hoje a única variável é tem CCB ativa ou não. E isso vai mudar. A gente tem que acrescentar CCB mãe e cartão de crédito. Então é como se tivesse que percorrer um checklist. Tem CCB filhote ativa? Não tem cartão de crédito ativo, não tem CCB mãe?

  
  

### **00:12:22**

  

**Gabriela Marques:** Tem. Opa, então não pode baixar o Gravando. Então é um checklist que vai ter que ser implementado. Só que Lowan não conhece cartão, cartão não conhece Lowan, Contracts conhece CCB mãe, mas não conhece CCB filha e nem cartão. Então, uma discussão de aonde essas regras vão ficar pra gente conseguir passar por esse checklist e desalienar garantias eh corretas, né? não da forma como é hoje. E enquanto a gente não tiver essa definição, é muito arriscado a gente aumentar e sem sem controle, né, essa estrutura de CCB mãe, porque pode ser que a gente tenha um monte de cliente com CCB mãe quitando o CCB filha e a gente baixando de forma errada o Gravame. Então, o que que ficou combinado ontem? O Edu Costa tá liderando o tema, tá? Amanhã no final do dia a gente tem um checkpoint. Acho que maçã não tá. Aurélio Aurélio não vai conseguir porque eu acho que é 6 horas da tarde. Não sei se o Ronaldo tá.

**Aurelio Saraiva:** Uhum.

**Gabriela Marques:** Se vocês quiserem eu coloco vocês, tá?

**Eduardo Maçan:** Ok.

**Aurelio Saraiva:** Não,

**Gabriela Marques:** Eh.

**Aurelio Saraiva:** quiser me colocar só para eu receber o a transcrição.

  
  

### **00:13:30**

  

**Gabriela Marques:** Ah, é verdade. Perfeito. Te coloco.

**Aurelio Saraiva:** M.

**Gabriela Marques:** Eh, então o Edu Costa até amanhã ele vai tentar retornar pra gente com uma solução. E a ideia é que a gente tenha dois caminhos. uma solução de curtíssimo prazo e uma solução de médio longo prazo, porque a criação desse, vou chamar aqui, desse orquestrador ou desse componente ou e que seja que vai passar por essa elegibilidade, ela é um pouco complexa, isso não fica pronto rápido, então eles vão ter que pensar em alguma coisa intermediária para depois a gente evoluir para isso. Aí a ideia é amanhã o Edu tentar passar pra gente um pouquinho da solução que eles estão desenhando. E em paralelo, eu vou sentar hoje à tarde com o Mazuk e vou ver se ele topa. a gente abrir a esteira na a de cartão de crédito só na esteira atual, talvez na nova, podemos conversar pra gente ter 50 pessoas com CCB mãe. E aí essas 50 pessoas eu vou ter que, se o Mazuk tiver de acordo, eu tenho que sentar com o Rômulo e com o time de formalização para poder alinhar risco disso. Porque qual que é o risco que a gente tem? A gente, se essa pessoa baixar todas as CCBs filhotes, a gente vai desaliar a garantia dela.

  
  

### **00:14:50**

  

**Gabriela Marques:** Aí pode ser que a gente tenha fatura em aberto. Eu não sei se aquele cliente vai pagar ou não a fatura e eu não vou conseguir emitir uma CCB porque eu não tenho mais carro alienado. Então eu vou fazer esse alinhamento com o Mazuk. Se ele topar a gente reabre isso amanhã. Vai ter que controlar na unha 50. Deu 50 a gente fecha. Mas pelo menos pra gente ter uma massinha ali de, acho que hoje a gente tem 13 pessoas, 14 pessoas, pelo menos para ter um pouco de massa para testar esse fluxo da CCB, esse fluxo de faturas, as comunicações, como que a galera tá usando o cartão. Então eu vou fazer isso com o Mazuk hoje. Aí eu aviso vocês. Mas é isso, Tati. Foi isso que ficou combinado.

**Tatiana Nogueira:** Tá, tá.

**Gabriela Marques:** E daí o comitê de cartão de crédito é quarta da semana que vem.

**Tatiana Nogueira:** Tá

**Gabriela Marques:** Aí a gente quer no comitê de quarta já levar um plano.

**Tatiana Nogueira:** bom.

**Gabriela Marques:** Por mais que seja um tema que não é de cartão, é complexa. Ele foi puxado por por cartão e ele vai impactar o rollout do cartão. Então na quarta a gente quer passar uma mensagem mais robusta ali no comitê.

  
  

### **00:16:00**

  

**Tatiana Nogueira:** Boa. E aí tem que fechar isso rápido porque tem o prazo com a master, né?

**Gabriela Marques:** É, mas eu ten que a Master tá pouco preocupada em volume,

**Tatiana Nogueira:** É.

**Gabriela Marques:** tá?

**Tatiana Nogueira:** Ah,

**Gabriela Marques:** A gente lançou o cartão de auto equity, show de bola.

**Tatiana Nogueira:** el já tá.

**Gabriela Marques:** Agora a nossa preocupação é lançar o cartão de home equity.

**Tatiana Nogueira:** Uhum.

**Gabriela Marques:** O volume não não é tão relevante agora,

**Tatiana Nogueira:** Tá.

**Gabriela Marques:** né? Mas nós temos as nossas metas de volume. Aí sim,

**Tatiana Nogueira:** Sim.

**Gabriela Marques:** aí a gente precisa correr atrás.

**Tatiana Nogueira:** Tá bom. Eh, beleza. Então, eh, mas assim, se você fosse dar uma data, você acha que quando que a gente tem expectativa de subir se CD mãe?

**Gabriela Marques:** Se a gente conseguir aprovar 50, a gente já pode ligar isso amanhã ou sexta-feira.

**Tatiana Nogueira:** Ah, tá bom, tá bom.

**Gabriela Marques:** E aí a gente pode combinar de fazer isso na esteira nova e na esteira atual. E a gente vai monitorando a quantidade de pessoas que estão entrando. Deu 50, a gente para. Agora solução eh que os meninos vão propor aí só amanhã, Tati, pra gente saber,

  
  

### **00:16:59**

  

**Tatiana Nogueira:** Uhum.

**Gabriela Marques:** porque eu não faço ideia de complexidade.

**Tatiana Nogueira:** Tá. Eh, só para eu casar com a urgência da gente ter aqui a top com CCB mãe e aí continua então paraa gente fechar essa semana e aditivo de cartão também, né, para cartão na nova arquitetura, que já é a próxima prioridade da squad, que a gente já tá terminando de fechar o escopo para puxar pro time, terminar de desenvolver ali, refinar de novo e terminar de desenvolver. Tá bom? fechada, a gente vai se falando. Eh, aí a gente então agora tá bem focado ali,

**Gabriela Marques:** M.

**Tatiana Nogueira:** continua focado em trazer novos perfis, mas também eh bastante focado nas conversões. Então, o time tá desenvolvendo eh ali a tarefa pro time de formalização atuar em Greyzone da política de contrato.

**Ronaldo Dias:** concluiu ontem à noite,

**Tatiana Nogueira:** O já subiu, né?

**Ronaldo Dias:** Tati.

**Tatiana Nogueira:** Aí eu vi o Vini mandou, né? Eu fiz até uma pergunta,

**Ronaldo Dias:** Eh,

**Tatiana Nogueira:** o que concluiu a estrutura para qualquer um dos tipos de motivos, né? porque eu vi que a gente tava priorizando algum dos dos motivos

**Ronaldo Dias:** não,

**Tatiana Nogueira:** lá.

  
  

### **00:17:59**

  

**Ronaldo Dias:** não é qualquer GR que der na política vai habilitar a tarefa agora.

**Tatiana Nogueira:** Tá bom? Eh, mas aí já tem toda a estrutura ali pro time de formalização para ele eh constar crio olhar.

**Ronaldo Dias:** Isso eu já tenho. Isso já tem.

**Tatiana Nogueira:** Então, tipo, já dá para começar a rodar hoje,

**Ronaldo Dias:** Já não terminamos ontem à noite em stage,

**Tatiana Nogueira:** não tá faltando nada. Tá bom.

**Ronaldo Dias:** tá? Tá tudo em stage.

**Tatiana Nogueira:** Ah,

**Ronaldo Dias:** Aí tem até um negó,

**Tatiana Nogueira:** não.

**Ronaldo Dias:** um flagzinho pra gente habilitar em pr,

**Tatiana Nogueira:** Pra gente testar, tá bom?

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** Então vamos só testar hoje e aí estando OK a gente já sobe, porque daí a gente vai atuar nos principais ofensores ali de Grzon da política de contrato.

**Aurelio Saraiva:** Yeah.

**Tatiana Nogueira:** que são as restrições. Eh, só que de restrições ali tem o time de risco atuando também no o time de risco

**Ronaldo Dias:** SK

**Tatiana Nogueira:** não, o time de polí de motores, né, para ajustar a política ali,

**Ronaldo Dias:** M.

**Tatiana Nogueira:** porque hoje ele tá dando greyzone em cenários que não deveriam dar. Eh, mas ainda assim vai ter o time de formalização, que daí é uns 11%, tem mais uns 13% de UEF divergente que a gente também vai passar a atuar, né?

  
  

### **00:19:05**

  

**Ronaldo Dias:** Esse é o que a gente vai ver na sequência agora, tá? Então, a gente concluiu a tarefa. uma evolução dela é poder lidar nessa tarefa com com f

**Tatiana Nogueira:** Então, essa era a minha dúvida. Então,

**Ronaldo Dias:** divergente

**Tatiana Nogueira:** a tarefa hoje tá tá habilitada para lidar com qual? Com alerta, bassenha e restrições.

**Ronaldo Dias:** que depende somente de formalização,

**Tatiana Nogueira:** Ah,

**Ronaldo Dias:** aqueles pontos que a gente isso,

**Tatiana Nogueira:** então o alerta basse a restrições não depende só de formalização,

**Ronaldo Dias:** alerta bass e restrições.

**Tatiana Nogueira:** né?

**Ronaldo Dias:** Depende porque os casos que a política da GRE zone indevidamente formalização pode aprovar,

**Tatiana Nogueira:** Ah, tá bom.

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** Boa. Tá bom.

**Ronaldo Dias:** Até a política ser corrigida.

**Tatiana Nogueira:** Tá bom. Isso eu tenho que repassar pro time de formalização,

**Ronaldo Dias:** Eh,

**Tatiana Nogueira:** então, porque eu acho que eles não sabem. Então, vou repassar para eles essa questão da

**Ronaldo Dias:** isso eh, é que eles olham,

**Tatiana Nogueira:** nomenclatura.

**Ronaldo Dias:** é que a dificuldade de estar na política, no retorno do do fornecedor, ele volta despadronizado. Então,

**Tatiana Nogueira:** Uhum.

  
  

### **00:19:56**

  

**Ronaldo Dias:** às vezes vem eh sem pendências ou sem restrições, às vezes vai vir sem S R, que é sem restrições. E aí a política tem que tratar todas essas variações como sem restrição, caso contrário, ela entende que tem restrições. Para um ser humano, é mais fácil de você ler variações de texto e interpretar, né? Então caindo para eles,

**Tatiana Nogueira:** Так.

**Ronaldo Dias:** eles eles vão olhar o resultado do crivo, né? PDF do crio e vão identificar que eh não tem não teria restrição e seria possível seguir, tá? Paraa parte desses casos. tem parte que de fato tem restrição. Aí esse caso ele eles não vão conseguir lidar ainda porque depende do comercial, tá? Aí é o que a gente vai evoluir agora na sequência.

**Tatiana Nogueira:** Tá beleza. Acho que é isso. Acho que é isso,

**Ronaldo Dias:** E

**Tatiana Nogueira:** né? Renda mínima a gente já direcionou para também pro pro Gui, ele tá fazendo,

**Ronaldo Dias:** isso eu vou dar um FP agora a pouco, daqui a pouco.

**Tatiana Nogueira:** né?

**Ronaldo Dias:** Acho que Google 10 e deixa eu ver a hora eh da Lady de Trust 10:30, tá? Eh, mas eles já tavam tratando já a gravação da renda confirmada e tavam tirando algumas dúvidas sobre eh onde calcular e como calcular a renda mínima.

  
  

### **00:21:22**

  

**Ronaldo Dias:** Eu acho que eles chegaram já em algum numa uma conclusão ali ontem também, tá? Eu vou só garantir isso hoje.

**Tatiana Nogueira:** Tá aí renda instável a gente vai finalizar hoje, né? O pessoal de motores já vai habilitar.

**Ronaldo Dias:** E eu acredito que já concluiu.

**Tatiana Nogueira:** Ja.

**Ronaldo Dias:** que acho que já tava terminando ontem com Kido.

**Tatiana Nogueira:** Tá, só tem que esperar o Fernando então dar o OK,

**Ronaldo Dias:** Eu acho que até ter terminado.

**Tatiana Nogueira:** que deve ser hoje também. Então, Ren estável sobe essa semana.

**Ronaldo Dias:** É,

**Tatiana Nogueira:** E qual mais? Grzone. Deixa eu pegar minha colinha aqui.

**Ronaldo Dias:** a gente identificou a uma questão de tratamento de erros que eles também vão fazer. Então,

**Tatiana Nogueira:** Isso.

**Ronaldo Dias:** hoje a gente tá tendo uns 15% de erro na política de formalização e uma

**Tatiana Nogueira:** Radar.

**Ronaldo Dias:** parte deles talvez poderia ser consertada com retentativa. Então,

**Tatiana Nogueira:** Boa.

**Ronaldo Dias:** eles vão adicionar isso lá. A gente deve ter uma melhoria disso também.

**Tatiana Nogueira:** A edição de endereço já foi também.

**Ronaldo Dias:** Tá refinada.

**Tatiana Nogueira:** Ah,

**Ronaldo Dias:** Essa não concluiu ainda

**Tatiana Nogueira:** tá bom. Beleza.

  
  

### **00:22:17**

  

**Ronaldo Dias:** não.

**Tatiana Nogueira:** E a hub de refluxos, né, que o pessoal tá fazendo também.

**Ronaldo Dias:** Um pouco de spoiler eu tinha dado ontem na da CJUS e eu coloquei a Gabi também na daily de orquestration porque tava

**Tatiana Nogueira:** Hum.

**Ronaldo Dias:** rolando duas dailies. Aí eu falei: "Pô, gente, nessa semana acho que não faz tanto sentido a gente fazer uma daily orchestration e uma daily". Então, já coloquei todo mundo na eh pelo menos essa semana e a gente vê como

**Tatiana Nogueira:** essa semana, pelo menos, né? É, até esse ponto. Acho que tem 5 minutos ainda. Como é que vai ficar isso?

**Ronaldo Dias:** avança.

**Tatiana Nogueira:** A gente só tá juntando para essa iniciativa ou a gente vai juntar de fato? A gente decidiu isso.

**Ronaldo Dias:** Não sei se batemos o martelo final, tá? juntar as squads de forma

**Gabriela Marques:** Tá.

**Tatiana Nogueira:** é que a princípio a gente falou para eles que para essa iniciativa de Greyzone e portal de operações para

**Ronaldo Dias:** definitiva.

**Tatiana Nogueira:** comercial, a gente tá juntando as squads, né? Mas a entrega vai tipo já foi feita agora, né? Aí eu não sei se não tem mais,

**Ronaldo Dias:** Mas tem mais coisa para fazer.

  
  

### **00:23:18**

  

**Ronaldo Dias:** A gente vai fazer

**Tatiana Nogueira:** não tem algumas coisas. A principal foi feita,

**Ronaldo Dias:** mais.

**Tatiana Nogueira:** né? Mas a gente não sabe se repassa ali para pro time que vai juntar mesmo, né? Se CJ to com orquestration ou tá?

**Gabriela Marques:** Eu acho que não,

**Aurelio Saraiva:** Eu é,

**Gabriela Marques:** Tati.

**Tatiana Nogueira:** É só para iniciativa mesmo.

**Aurelio Saraiva:** eu acho que eles deveriam estar eh juntos, tá? até o final da entrega de modernização, tá?

**Gabriela Marques:** Isso.

**Aurelio Saraiva:** Ou assim, o objetivo deles não é a iniciativa de decidão assistir, não. O objetivo deles é é eh acelerar a modernização. Depois que a gente entregar a modernização, aí a gente vê se a gente vai explicar, se a gente se vai continuar, não sei, né? Mas eu colocaria como isso como como objetivo, tá?

**Gabriela Marques:** tipo assim, um projeto, né? Eles têm um projeto para fazer, que é esse de modernização de arquitetura e aí nós vamos trabalhar juntos, mas não que seja um time que vai se unificar para sempre, sabe? vai ser a mesma galera trabalhando. Eu acho que tem esse objetivo de acelerar a modernização. Enquanto a gente precisa acelerar a modernização, nós vamos trabalhar juntos e aí depois a gente vê o que que faz.

  
  

### **00:24:31**

  

**Tatiana Nogueira:** Tá bom. Mas ah,

**Aurelio Saraiva:** Eh E não pode falar.

**Tatiana Nogueira:** qual é aí?

**Ronaldo Dias:** Ja.

**Tatiana Nogueira:** Não,

**Gabriela Marques:** Não

**Tatiana Nogueira:** você vai falar nível de BPM continua Tô reportando separado porque da

**Aurelio Saraiva:** тка

**Gabriela Marques:** posso

**Tatiana Nogueira:** assim é a única coisa que vai ficar pode é que é a única assim é aquilo que eu te falei e os já tava reportando junto

**Gabriela Marques:** pensar.

**Tatiana Nogueira:** com o orquestration porque entendi que tinha unificado, né? Eh, e aí se CJ Tools for na mesma linha, eh, eu preciso entender se eu posso unificar também o report, porque daí a única coisa que ficaria de fora seria trust contracts, entendeu? Do programa, digamos, né?

**Gabriela Marques:** A gente fala amanhã. M.

**Tatiana Nogueira:** Tá bom.

**Aurelio Saraiva:** Eh, não sei se a gente falou, mas é como ficou a carteiraização? Oi,

**Ronaldo Dias:** Opa, deu uma travada aqui,

**Aurelio Saraiva:** travou?

**Tatiana Nogueira:** Deu uma travada.

**Ronaldo Dias:** mas eu ouvi.

**Tatiana Nogueira:** Travou. Mas eu é, eu também

**Ronaldo Dias:** Você tá ouvindo a gente

**Aurelio Saraiva:** Acho que eu

**Ronaldo Dias:** ainda,

**Aurelio Saraiva:** travo.

  
  

### **00:25:30**

  

**Tatiana Nogueira:** aou.

**Eduardo Maçan:** Acho. É, não voltou não. Ah, voltou.

**Ronaldo Dias:** voltou,

**Aurelio Saraiva:** Oi,

**Eduardo Maçan:** começou a mexer

**Ronaldo Dias:** voltou.

**Aurelio Saraiva:** voltei.

**Ronaldo Dias:** voltou a mexer essa pergunta da caracterização, né?

**Aurelio Saraiva:** É, eu ia perguntar como é que tinha a carização de comercial, né, e tudo mais,

**Ronaldo Dias:** Eh,

**Aurelio Saraiva:** né, como é que tá andamento desse aí,

**Tatiana Nogueira:** Comercial não tá,

**Aurelio Saraiva:** porque esse também é um ponto crítico.

**Tatiana Nogueira:** tá a carterização de formalização,

**Aurelio Saraiva:** Ah, tá.

**Tatiana Nogueira:** acho não errou.

**Aurelio Saraiva:** Eles estão focando nas nas assistidas ainda,

**Ronaldo Dias:** isso a gente mudou o foco do time. Na verdade, o time já tinha concluído que tinha desenvolvível eh em CJ ali para

**Aurelio Saraiva:** né?

**Ronaldo Dias:** carterização de formalização sem dependência da web, né? a web que tá trabalhando agora já na na carterização de formalização, a gente vai marcou uma reunião com eles na sexta para fazer um teste integrado e aí pode ser que tenha

**Aurelio Saraiva:** Mhm.

**Ronaldo Dias:** alguma mudança depois disso, eh, para garantir que as pontas se conectaram de forma adequada ali, tá?

  
  

### **00:26:31**

  

**Ronaldo Dias:** Eh, mas isso só paraa formalização e a gente meio que mudou o foco ali em CJ2 para acelerar essas outras frentes da de beofice, tá? junto comestration. Então, eh, pode ser que ainda tenha alguma coisa para ajustar depois, mas dependendo eu deixaria para ver na sequência que a gente terminar o mais crítico aqui do do escopo que a gente tem previsto ali para melhorar a conversão da esteira,

**Aurelio Saraiva:** Ah, tá bom, né?

**Ronaldo Dias:** tá?

**Aurelio Saraiva:** Ah, só para

**Eduardo Maçan:** É, e aí a gente tem que ter ainda aquela conversa de como é que a gente redimensiona essas esses esforços aí para

**Aurelio Saraiva:** saber

**Eduardo Maçan:** ter vazão, né? M. Yeah.

**Tatiana Nogueira:** É uma coisa que eu posso alinhar assim, a gente tendo 30% dos leads na nova arquitetura, que é o nosso foco, o time de formalização, de comercial, crédito, eles vêm a necessidade de já existir uma carterização, senão é uma coisa que a gente pode priorizar para Q4. E aí convive do jeito que a gente se estruturou, que é puxando o lead, né?

**Aurelio Saraiva:** É,

**Tatiana Nogueira:** E com é

**Aurelio Saraiva:** é que eu acho que a volometria começa a aumentar, tá ta?

  
  

### **00:27:44**

  

**Aurelio Saraiva:** Então que é difícil de gerenciar por pro planilha,

**Tatiana Nogueira:** 30%. 30% na verdade são mais,

**Aurelio Saraiva:** né?

**Tatiana Nogueira:** né? 30% assinados lá no topo de funil vai ser bem mais, né?

**Aurelio Saraiva:** É, então acho que só tem que olhar só a volometria, tá? Pode ser que a volometria seja alta pra gente gerenciar na mão.

**Tatiana Nogueira:** Uhum.

**Eduardo Maçan:** É, e uma preocupação, nada a ver aqui com o Papa,

**Tatiana Nogueira:** Co?

**Eduardo Maçan:** mas Ronaldo lá em seguros também, tá? tava conversando com o Jonatas lá, eu não sei se a parte tá 100% bem mapeada, não. Parentes.

**Ronaldo Dias:** Vou trocar uma figurinha boa,

**Eduardo Maçan:** Vou voltar aqui

**Ronaldo Dias:** mas vou trocar uma figurinha com ele ali, então, para pegar bem esse ponto também. Então assim,

**Eduardo Maçan:** para

**Ronaldo Dias:** o que a gente meio que mudou curtíssimo prazo, mas é acho que a ideia é dar sequência e a gente vai ter que pensar também plus 30% de qualquer forma em alguma forma de organizar o trabalho do comercial. a gente tá olhando ele de forma mais cirúrgica aqui para lidar com o gray zone de de formalização, mas a gente vai ter que pensar em caminhos também para incentivar o cliente a seguir, né?

  
  

### **00:28:45**

  

**Ronaldo Dias:** Acho que isso vai fazer parte dos nossos para chegar nos 30%, né? E acho que uma outra parte talvez vai ser esse carterização, crédito, formalização. Formalização já tá mais na cara do gol. Crédito é mais simples, pelo que o time já levantou até do que formalização e aproveita um pouco da estrutura. O que pode ser complexo é o de comercial, tá? Uma distribuição de comercial pode ser mais complexa, tem mais regras envolvidas,

**Aurelio Saraiva:** Ah, eu preciso ir

**Ronaldo Dias:** mas eu tenho que ir para outra também,

**Aurelio Saraiva:** também.

**Ronaldo Dias:** gente. Então é só só o update do BOP lá,

**Tatiana Nogueira:** Fechado.

**Ronaldo Dias:** gente. A gente tá zero leads hoje, tá? Então eu vou dar uma cutucada de novo lá no BOP.

**Tatiana Nogueira:** Meu Deus.

**Ronaldo Dias:** que tá impactando a gente, tá? E como não é aqui na no nosso lado,

**Tatiana Nogueira:** Tá bom.

**Ronaldo Dias:** eu vou tentar forçar pro time do nosso lado não entrar. Ontem eu deixei os staffs alocados olhando para isso,

**Aurelio Saraiva:** M.

**Ronaldo Dias:** porque a gente achava que podia ser algo do nosso lado aqui. E o Renan, eu participou, mas não era nada aqui. A gente só foi impactado.

**Eduardo Maçan:** Tá,

**Ronaldo Dias:** Então,

**Eduardo Maçan:** mas vamos seguir acompanhando ali. Eh, eu vou,

**Ronaldo Dias:** boa,

**Eduardo Maçan:** acho que eu não tô marcado no Bob. Vou vou entrar lá e vou entrar no canal também para ficar.

**Ronaldo Dias:** tá? Mandaram na mesma trad inicial, mas abriram um BOP novo, tá? Aí tem uma mensagem nova lá do BOP.

**Eduardo Maçan:** Beleza.

**Ronaldo Dias:** Belê?

**Tatiana Nogueira:** Valeu,

**Ronaldo Dias:** Então, valeu,

**Tatiana Nogueira:** gente.

**Ronaldo Dias:** gente.

  
  

### **A transcrição foi encerrada após 00:30:14**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr