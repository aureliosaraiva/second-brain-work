# **ð Observações**  

 ago. 3, 2026

## **core-component- tech alignment**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=OWNnNWl0ZWIxNG83ZXBsNHRwbnFlamRjdTZfMjAyNjA4MDNUMTIxNTAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?usp=drive_web&tab=t.ouyyob1oj9ss) 

  
  

### **Resumo**

Reunião focada em documentação de fluxos, resolução de gargalos técnicos e priorização estratégica da inteligência artificial conversacional.  
  
**Fluxos e gargalos técnicos**  
A equipe documentará o processo de leads no Confluence e resolverá conflitos de ambiente no stage. Erros recorrentes no frontend, como a tela branca pós Pix, precisam de investigação imediata.  
  
**Refatoração e licenciamento**  
Decidiu-se modularizar o orquestrador para uma estrutura baseada em classes visando maior manutenção. Adicionalmente, foi aprovada a solicitação de upgrade para a licença Premium do Cloud.  
  
**Estratégia de IA**  
O foco principal será a inteligência artificial conversacional, com nova estratégia para fluxo de ofertas sem confirmação antecipada. Adotou-se o modelo de desenvolvedor Sniper para priorizar débitos técnicos.

  
  

### **Próximas etapas**

  - \[Mateus Alcova\] Documentar criacao de leads: Documentar o processo de criacao de leads no Confluence com base na estrutura end to end. Atualizar as etapas do front e backoffice para garantir que a documentacao cubra as necessidades de outras areas como o IA Factor.
  - \[Mateus Alcova\] Criar popup de autenticacao: Criar uma interface popup para solicitacao de usuario e senha no ambiente de preview. Habilitar o acesso seguro contornando a limitacao do fluxo de redirecionamento atual.
  - \[Marcelo Rodrigues (Marcelinho)\] Refatorar orquestrador: Refatorar o orquestrador para utilizar classes modulares ao inves da estrutura procedural atual. Centralizar o gerenciamento de versoes e workflows de contrato para suportar multiplos times de forma consistente.
  - \[O grupo\] Organizar priorizacao sniper: Definir criterios de priorizacao para o backlog do time de suporte ou sniper durante a daily. Estruturar a organizacao das demandas de bugs e debitos tecnicos para facilitar a atuacao de quem estiver escalado.
  - \[O grupo\] Priorizar tarefas: Realizar o levantamento e organizacao das pendencias da equipe para garantir o foco nos objetivos definidos.
  - \[Marcelinho\] Definir responsabilidades: Discutir na proxima reuniao quem deve implementar as correcoes dos problemas mapeados.

  
  

### **Detalhes**

  - **Documentação do processo de criação de leads**: Mateus Alcova destacou a necessidade de documentar a criação de leads ponta a ponta, especialmente para a equipe de reestruturação, que precisa realizar atividades específicas de renda e residência no backoffice. Essa documentação será atualizada no Confluence para auxiliar áreas como o IA Factor, garantindo que o processo seja compreensível para outros times que precisem validar fluxos de trabalho ([00:03:05](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.omvjtqrao4sl)).
  - **Gargalos nos ambientes de Stage e Preview**: Foi discutida a concorrência no ambiente de stage, onde diferentes equipes, como a de reestruturação e outros desenvolvedores, têm testado funcionalidades simultaneamente, gerando conflitos ([00:05:33](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.ctu74f9x3wfk)). Para viabilizar testes no frontend e no BFF em preview, a equipe avaliou a necessidade de autorizar domínios no Kong, embora a autenticação do usuário permaneça um desafio técnico, pois os redirecionamentos do login tradicional não funcionam nesses ambientes ([00:06:31](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.rtth56hk6dag)).
  - **Erros conhecidos no Frontend**: Mateus Alcova relatou dois problemas recorrentes no frontend: uma tela branca que ocorre após o processamento de dados via Pix, observada em 29 de julho, e um erro de "too many connections" no ATP, registrado em julho, que sugere um possível loop infinito que precisa ser investigado e corrigido ([00:13:02](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.9iyc0mple9iy)).
  - **Problemas no fluxo de contratos da Hub**: Houve um impasse com a equipe de reestruturação, que criou um fluxo próprio na Hub contornando o componente padrão de assinatura de contratos, o que impediu o usuário de acessar o componente necessário para a assinatura ([00:14:16](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.lus7qt87ncov)) ([00:18:10](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.b4aktd957mwq)). A equipe determinou que é necessário redirecionar os designers envolvidos para utilizarem o fluxo de contrato padrão, garantindo a consistência da experiência do usuário ([00:17:02](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.3m23z6922hq)) ([00:20:39](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.nfedyypmm9e0)).
  - **Refatoração do orquestrador**: Marcelo Rodrigues (Marcelinho) e Renato Filippelli discutiram a necessidade de modularizar o orquestrador, movendo-o de uma estrutura procedural para uma baseada em classes, como uma classe \`BSP Contracts\` ([00:21:26](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.bsizyk8ga0n0)). Essa mudança visa garantir que diferentes produtos utilizem o mesmo fluxo de forma transparente e facilitar a manutenção, corrigindo inclusive bugs recentes onde o sistema rejeitava comprovantes de residência sem descartar o lead corretamente ([00:22:39](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.wfjzumvzh7fh)).
  - **Upgrade de licenciamento do Cloud**: Renato Filippelli informou que, devido ao alto uso de tokens, é necessário solicitar uma atualização para uma licença Premium do Cloud para a conta, com um custo elevado de 600 reais em comparação aos 100 reais atuais, sendo necessária a aprovação da gerência ([00:24:35](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.xdbm678iwqdh)).
  - **Gerenciamento de versões de ativos (Assets)**: A equipe discutiu o tratamento de diferentes versões de ativos (V0 e V1) e como lidar com débitos dentro da aplicação ([00:25:37](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.96y93altjnhi)). O time, com o apoio de Eduardo, está trabalhando na implementação dessa lógica, que envolve filtrar débitos antes de enviar para a aplicação, garantindo que o impacto no fluxo de reestruturação seja gerenciado sem depender de mudanças constantes no núcleo do sistema ([00:26:57](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.fgl32wtz8pw5)).
  - **Retorno da função de Sniper**: Renan Santos propôs retomar a estratégia de ter um desenvolvedor dedicado como "Sniper" por períodos rotativos. O objetivo é que essa pessoa foque exclusivamente na resolução de débitos técnicos, correções de bugs e demandas operacionais mapeadas no backlog, evitando que outros membros da equipe tenham seu trabalho de desenvolvimento constantemente interrompido por demandas ad-hoc ([00:30:09](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.k933h0tdtufv)).
  - **Priorização da IA Conversacional**: Foi definido que o foco principal dos stakeholders será a IA conversacional para negociações comerciais, em vez de implementar mudanças diretas no backoffice. A IA já apresenta taxas de aceitação comparáveis às de consultores humanos ([00:32:02](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.nf3oe5b0b6d9)). A equipe técnica, incluindo Marcelo Rodrigues (Marcelinho) e Renan Santos, fornecerá suporte técnico ao time da IA em relação à orquestração, equilibrando essas demandas com as entregas próprias do time ([00:33:08](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.2mngr7r2umr)) ([00:36:08](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.pv0c3ek6hhz6)).
  - **Fluxo de propostas e ofertas na IA**: Discutiu-se uma nova estratégia para o fluxo de ofertas na IA, onde o sistema exibe a proposta ao usuário, mas não confirma a etapa (complete) no orquestrador até o final do processo. Isso permite que o cliente troque a oferta caso mude de ideia sem a necessidade de reabrir etapas complexas ([00:41:25](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.26nm8pvbpjpj)). A equipe ressaltou que esse fluxo exige cuidado na orquestração para garantir que, caso uma oferta seja reeditada, quaisquer validações obrigatórias de política de crédito ou contratos sejam reexecutadas corretamente ([00:43:00](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.8obynjdx2f2x)) ([00:44:45](https://docs.google.com/document/d/1fxR79F8_yf4h5LfoJM-PA1Vsg_xQFzlQFeGQt1qnSrk/edit?ouid=108913238464406425154#heading=h.icd2tudxrn2h)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=otIZYOAd1MYGN0ln3H-9DxIOOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 3, 2026

## **core-component- tech alignment - Transcrição**

### **00:00:00**

  

**Renato Filippelli:** M.

**Mateus Alcova:** Fala, Renato. Bom dia, mano.

**Renato Filippelli:** Beleza,

**Mateus Alcova:** Beleza.

**Renato Filippelli:** tudo bem?

**Mateus Alcova:** Você

**Renato Filippelli:** Marcelinho não confirmou. Esse horário é muito cedo de segunda, né, mano? Fico triste.

**Mateus Alcova:** faz parte.

**Renato Filippelli:** Não sei se o horário já voltou de férias. Aparentemente, quer dizer, aparentemente não sei, mas deveria.

**Mateus Alcova:** Ah, ele tá off aqui no Ah,

**Renato Filippelli:** É, acho que ele não.

**Mateus Alcova:** tava de férias. Legal,

**Renato Filippelli:** Semana

**Mateus Alcova:** cara. Boa,

**Renato Filippelli:** passada.

**Mateus Alcova:** boa. Acho que talvez é mais a gente, então.

**Renato Filippelli:** Ah, sim. Você tem algum algum ponto para trazer?

**Mateus Alcova:** Ah,

**Renato Filippelli:** Note?

**Mateus Alcova:** talvez só alguns comentários mesmo.

**Renato Filippelli:** Uhum.

**Mateus Alcova:** Uh.

**Renato Filippelli:** Yeah.

**Mateus Alcova:** né? Eu acho que eu eu preciso realmente documentar a criação dos leads lá,

**Renato Filippelli:** Угуm.

  
  

### **00:03:05**

  

**Mateus Alcova:** tá, Renato? Eh, com end to end. O cada vez mais o pessoal de reestruturação tá precisando criar um lead de de porchelona, né, para eles conseguir igual em benefícios, né, o topup, o nosso eh refinanciamento, né?

**Renato Filippelli:** Угу.

**Mateus Alcova:** E e aí eu expliquei pro pessoal que tem uma forma bem fácil, né, com editand e tal. Aí expliquei todo o processo.

**Renato Filippelli:** Угу.

**Mateus Alcova:** Agora no editando, chega pós etapa de pics, você precisa ir lá no backoffice e pegar as duas tarefas de renda e residência que foram geradas, atribuir para você e aprovar e tal. Eh, ó, o Marcelinho aí,

**Marcelo Rodrigues (Marcelinho):** Bom dia,

**Mateus Alcova:** bom dia.

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Mateus Alcova:** Beleza, cara.

**Marcelo Rodrigues (Marcelinho):** Beleza aí. Desculpa, acabei até esqueçando aqui.

**Mateus Alcova:** Beleza. Ah, tranquilo, cara. Louco. E tava falando pro pro Renato sobre lado do frontend aqui, a documentação de criar um lead mesmo, atualizar ela com base no end to end ali, sabe?

  
  

### **00:04:07**

  

**Mateus Alcova:** E hoje o trend já tá com com os os componentes novos, né, de renda e residência e tal, mas agora você precisa ir lá no backoffice e aprovar, né, as essas atividades. E aí o que eu achei engraçado foi que o que o Rid comentou que isso vai ser bom pro IA Factor assim, sabe? Então o negócio escalou um pouquinho assim no na trad. É por isso que eu pretendo fazer essa doc mais explicativa aí.

**Renato Filippelli:** Boa. É, acho que a gente criou lá no no Confluence e gente acabou não atualizando,

**Mateus Alcova:** Яй.

**Renato Filippelli:** né? Aí acho que é quando foi acho que a Renata de Contrax que ela pegou iners inner

**Mateus Alcova:** Да.

**Renato Filippelli:** c ali, aí eu meio que passei para ela no chat,

**Mateus Alcova:** Угу.

**Renato Filippelli:** mas aí eu senti falta de a gente voltar a atualizar de fato esse documento. Acho que vai ser bom cara a gente atualizar assim porque como você falou tem o IA Factor, pode ter outra outra área que vai precisar validar.

**Mateus Alcova:** Uhum.

**Renato Filippelli:** Aí não depende muito da gente não.

**Renan Santos:** Sì.

**Mateus Alcova:** Boa. E aí, uma outra coisa que eu notei assim que já tá começando a precisar do ambiente de de preview do CJ Web, sabe?

  
  

### **00:05:33**

  

**Mateus Alcova:** com o pessoal de reestruturação e tal, acho que já começou a gargalhar stage um pouquinho, pô. Atrapalhou uns né, atrapalhou, né, mas gerou concorrência de testar coisas em stage, sabe? Eh, na semana passada.

**Renato Filippelli:** Então, Por exemplo, tinha duas features rodando stagem. É

**Mateus Alcova:** Isso, isso. Pessoal de reestruturação, por exemplo,

**Renato Filippelli:** isso.

**Mateus Alcova:** queria testar aquela questão de emissão de eventos e tal.

**Renan Santos:** Sim.

**Mateus Alcova:** Ah. A a Mari queria testar a fitor dela também e eu também queria testar a minha, sabe? Então,

**Renato Filippelli:** Uhum.

**Mateus Alcova:** acavalou essas coisas

**Renato Filippelli:** O end to end. Desculpa,

**Mateus Alcova:** aí.

**Renato Filippelli:** o preview na parte do front, a gente consegue acessar um link do do preview mesmo ou tem aquela questão do cong?

**Mateus Alcova:** Eh, a gente teria que autorizar o Kong. Eu fiquei pensando sobre isso aí, eh, depois de saber que era necessário, bem necessário, né? Ah, acho que o o Conk é mais tranquilo, né?

  
  

### **00:06:31**

  

**Mateus Alcova:** Vai gerar uma URL, um domínio com base no Cloud Flare, né? O workers, então de preview, super OK. Eh, e aí a gente autoriza esse domínio lá no Conk, né? Acho que o maior problema é como que a gente acho que eu vou ter que fazer alguma coisa, uma um uma popup assim pro pro usuário colocar usuário e senha, sabe? Porque Alf não vai conseguir fazer o caminho de eh de redirecionar, né? Hoje o nosso fluxo depende muito do leador, né? Eh, redirecionar para cá, né?

**Marcelo Rodrigues (Marcelinho):** Mas ainda é porque eu tem o back end junto,

**Renato Filippelli:** Uhum.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Isso.

**Marcelo Rodrigues (Marcelinho):** Então esse negócio do back endí estruturou bem, viu?

**Renato Filippelli:** Mas calma, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Que cara,

**Renato Filippelli:** A gente tá falando do front.

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** mas é que o front não precisa de cong. Front é só Cláudia Flar e pronto.

**Mateus Alcova:** É, não, o BFF, eu digo, tá? A Marcelin é o BFF.

**Renato Filippelli:** Tá

  
  

### **00:07:25**

  

**Marcelo Rodrigues (Marcelinho):** Isso. BFF daqui é de BFF.

**Mateus Alcova:** Entendi. Isso é exato. E autorizando lá,

**Renato Filippelli:** bom.

**Mateus Alcova:** acho que daria.

**Marcelo Rodrigues (Marcelinho):** Isto.

**Mateus Alcova:** É mais a questão de no preview, cara. No imagina assim, você fez uma PR, aí já sobe para preview direto. Aí acessa esse link aqui, você vai ter que colocar o usuário senha para você testar a esteira,

**Renato Filippelli:** Uhum. Usar sen

**Mateus Alcova:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Mas é que acho que o problema vai além, né?

**Renato Filippelli:** do

**Marcelo Rodrigues (Marcelinho):** Acho que o problema vai além. Como é que o front sabe qual que é o backend dele, o FF dele?

**Renato Filippelli:** é no que o ma tá falando é o backend normal, não tem preview do back end, ele tá falando preview do

**Mateus Alcova:** O BFF, isso,

**Renato Filippelli:** BFF.

**Mateus Alcova:** o BFF tem preview e ele sabe bater no backend, correto, Marcelinho? De stage mesmo,

**Marcelo Rodrigues (Marcelinho):** Ele sabe já, ele sabe apontar para Ah,

  
  

### **00:08:08**

  

**Mateus Alcova:** sabe? É, ele vai bater em stage, não tem o que fazer.

**Marcelo Rodrigues (Marcelinho):** tá

**Renato Filippelli:** É,

**Mateus Alcova:** Vai.

**Renato Filippelli:** mas acho que o o que o Marcelinho tá trazendo é que também tem o preview do back endo,

**Marcelo Rodrigues (Marcelinho):** isso.

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** Se alguém alterou o

**Mateus Alcova:** entendi.

**Renato Filippelli:** como que a gente vai como a gente vai

**Mateus Alcova:** Ah,

**Renan Santos:** Mas uma são mas são são coisas diferentes,

**Marcelo Rodrigues (Marcelinho):** BFF.

**Mateus Alcova:** legal isso.

**Renan Santos:** cara. O preview do front do back,

**Renato Filippelli:** brincar?

**Renan Santos:** tá?

**Mateus Alcova:** É,

**Renan Santos:** São entregas diferentes ali.

**Mateus Alcova:** eu nunca precisei. É,

**Renan Santos:** Ele tem que usar,

**Mateus Alcova:** eu nunca precisei.

**Renan Santos:** ele usa sempre a base de stage,

**Marcelo Rodrigues (Marcelinho):** Mas é monorrepo,

**Renan Santos:** tipo,

**Mateus Alcova:** É,

**Renato Filippelli:** Não necessariamente.

**Marcelo Rodrigues (Marcelinho):** cara.

**Renato Filippelli:** Algum momento a gente pode ter o mesmo conflito,

**Marcelo Rodrigues (Marcelinho):** É monor,

**Renato Filippelli:** né?

  
  

### **00:08:34**

  

**Mateus Alcova:** exatamente.

**Marcelo Rodrigues (Marcelinho):** é monor,

**Mateus Alcova:** Testar fatter,

**Renan Santos:** mas como assim?

**Mateus Alcova:** testar fitter e tal.

**Renan Santos:** Mas como assim um conflito?

**Marcelo Rodrigues (Marcelinho):** pô.

**Renan Santos:** Não entendi por que teria conflito com o

**Renato Filippelli:** Então, por exemplo, se eu tô testando o back end,

**Renan Santos:** Beck.

**Renato Filippelli:** Marcelinho também e você, são três pessoas no mesmo cenário que o que o Mat trouxe, que a gente precisa todo o end to end apontar para para um lugar.

**Mateus Alcova:** Ja.

**Renato Filippelli:** É, é, é o mesmo cenário, só que em outro componente.

**Marcelo Rodrigues (Marcelinho):** Так.

**Renato Filippelli:** Acho que isso, isso se aplica em todos os componentes nossos,

**Marcelo Rodrigues (Marcelinho):** É que eu acho que assim,

**Renato Filippelli:** sabe?

**Marcelo Rodrigues (Marcelinho):** a gente fez muito bem o preview pro end, mas eu acho que para back end estruturou muito bem ainda, ou pelo menos a gente não conhece. Eu acho que a gente precisa trocar ideia lá.

**Renan Santos:** é que

**Marcelo Rodrigues (Marcelinho):** Por isso que eu tava indo naquela linha, sabe,

**Renan Santos:** você

**Marcelo Rodrigues (Marcelinho):** de jogar stag, porque o backend eu senti que a gente não conversou direito sobre isso.

  
  

### **00:09:16**

  

**Renan Santos:** é que a gente tá falando de teste em ambiente de homologação a partir do PR. Se vocês estão falando de olhar para back end junto, sabe? Tipo, vou subir um back end preview e quero rodar um front, um teste no front que considere aquele preview que eu tenho no backend. É um, é um,

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** a gente escoge um pouco o descopo do PR,

**Marcelo Rodrigues (Marcelinho):** mas então mais ou menos

**Renan Santos:** né, do da entrega por projeto

**Marcelo Rodrigues (Marcelinho):** porque acontece, lembra aquela branch stage que a gente tinha?

**Renan Santos:** ali.

**Marcelo Rodrigues (Marcelinho):** O objetivo dela era testar sem você impactar. Você põe o merge lá e vai. Agora, como a gente faz? É Trunk Based. Pô, realmente o Trunk Based você não tem um problema de desatualização, só que você gera outro problema que é justamente esse, o mata mata. Você tem uma versão pura,

**Renan Santos:** Mas é que meu o meu o meu ponto é que se você tá subindo um código na API,

**Marcelo Rodrigues (Marcelinho):** você tá testando

**Renan Santos:** você testa a API, você não testa o front para validar um código da PI, entendeu?

  
  

### **00:10:07**

  

**Renan Santos:** Você vocês estão comentando de fazer um teste wend no front, né, para testar uma feature eh review do back end. Tipo, isso para mim tá um pouquinho fora um pouco do que a gente costuma fazer, né? Aí se for esse o caso, talvez o meu test não tenha que tá associado com front, tem que ser um testend a parte que eu possa definir ali o back end dele, alguma coisa separada, sabe? Aí não é aquele testezinho que vai rodar lá na vou abrir o gitub do do projeto ali do front e rodar lá tipo que ali eu tô falando muito do teste pro front. Is isso que eu digo que é misturando ambiente sabe normalmente a gente não mistura, por isso que eu não costuma ter esse problema com o problema que o Mat trouxe, OK,

**Marcelo Rodrigues (Marcelinho):** Да.

**Renan Santos:** que é o do login, isso normal a gente tem que fazer. A gente fazia bastante quando tinha preview no front no L request lá também você tem que copiar o copiar o token, né? Faz login, copia o token, cola o token no preview. Você não tem login no preview, aí beleza, você não tem muito para onde fugir e dá para fazer um esquema ali, mas faz parte. Só que agora testar previews diferentes é mais complicado, porque daí você tem que ter, você tem que mudar o apontamento na no tem que gerar um preview de front preview do back, sabe?

  
  

### **00:11:12**

  

**Renan Santos:** Para você poder rodar um teste,

**Renato Filippelli:** Eu

**Renan Santos:** tipo, mais complexo, pelo menos online, né? O local acho que é mais tranquilo de fazer, tá? Mas eu ten que ver necessidade, cara. Faz sentido eu rodar um test in front end para testar uma feature branch do back end?

**Renato Filippelli:** acho que não. Acho que a gente deveria voltar a PRs mínimas com Future Flag, talvez.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Acho que dep.

**Marcelo Rodrigues (Marcelinho):** então,

**Renan Santos:** É, depende do que que a gente quer testar impacto se for uma mudança muito grande e tal.

**Marcelo Rodrigues (Marcelinho):** então é sim,

**Renan Santos:** Mas é o que eu falo, cara,

**Marcelo Rodrigues (Marcelinho):** mas pode ser que É,

**Renan Santos:** a PI tem que ser, né? Ela não deveria depender de um teste num outro sistema para confirmar se ela tá

**Marcelo Rodrigues (Marcelinho):** devia ser deveria ter break

**Renan Santos:** funcionando. Isso é essa era a briga que eu tinha ont lá antes,

**Marcelo Rodrigues (Marcelinho):** de API, né?

**Renan Santos:** cara, da galera ficar testando stage e esse Eu falo, cara, você tá, você não precisa subir o código todo para stage, rodar o criar um lead para testar o backend assim, porque se a tua PI recebe os parâmetros e cos que ela tem, tá testado, você testa batendo na PI,

  
  

### **00:12:07**

  

**Renato Filippelli:** Угуm.

**Renan Santos:** né? O front vai fazer isso. É o que talvez a gente não tenha mapeado são cenários, porque tem cenários que eu não sei que ele como que ele usa essa PI, pode dar um problema. É um problema de nosso de documentação,

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** enfim. Ou gerado.

**Renato Filippelli:** Че?

**Renan Santos:** Existe range para também, né? Ou não faz sentido. Acho que não, né? Para pay muito mais front, né?

**Marcelo Rodrigues (Marcelinho):** Não, na verdade ele aciona front, mas ele aciona junto, ele testa junto, né?

**Renan Santos:** Isso. Ele faz o teste

**Marcelo Rodrigues (Marcelinho):** Ele entra pelo

**Renan Santos:** com

**Marcelo Rodrigues (Marcelinho):** front,

**Mateus Alcova:** E aí, é mais isso mesmo, galera. Acho que

**Renan Santos:** É.

**Marcelo Rodrigues (Marcelinho):** mas tem opção também de soli,

**Mateus Alcova:** eh

**Marcelo Rodrigues (Marcelinho):** mas é que aí acho que é meio complicado, né? Não vai cobrir tudo também.

**Mateus Alcova:** boa. Ã, e aí nos nossos erros conhecidos aqui no lado do frontend, que são dois, né?

  
  

### **00:13:02**

  

**Mateus Alcova:** A tela branca após Pix ali no processando dados, né? Só correu dia 29, parou, não correu até agora, tô vendo aqui. E o novo é coru três meses no mês de julho, que é o to many connections ali no ATP. Tipo, isso aparentemente é um bug também que a gente precisa corrigir lá. Eh, alguma coisa faz gerar um loop infinito ali. Até eu joguei o Cloud aqui para ver e não esqueci de mandar ele criar tarefas, tá? Eh, mas só ocorreu dia 30 também no tô vendo aqui no dat dog. E é isso. Um lado de frontend, pessoal.

**Renato Filippelli:** Boa do lado. Eh, bom, eu vi um o pessoal de estruturação mandou uma mensagem hoje, né, agora a pouco no canal, na verdade,

**Mateus Alcova:** Esto

**Renato Filippelli:** falando ali do hub na reestruturação. Eu não sei se a gente chegou a validar, eles chegaram a validar stagem. Não sei se você virou uma mensagem ali no

**Marcelo Rodrigues (Marcelinho):** Então eu eu olhei por cima aqui agora e ele tá com contract boarding

**Renato Filippelli:** component.

**Marcelo Rodrigues (Marcelinho):** completed, contract generation

  
  

### **00:14:16**

  

**Renato Filippelli:** É, não, mas se você lê a mensagem,

**Marcelo Rodrigues (Marcelinho):** completed.

**Renato Filippelli:** ele não conseguiu a partir da hub chegar no contrato para solicitar assinatura. A hub não tá entendendo que ele precisa direcionar pro componente de assinatura,

**Mateus Alcova:** Ja.

**Renato Filippelli:** sabe?

**Marcelo Rodrigues (Marcelinho):** Ah, enquanto ele tava contract. Ah, mas é porque aqui contriou,

**Renato Filippelli:** É, ele precisa clicar no botão.

**Marcelo Rodrigues (Marcelinho):** ó.

**Renato Filippelli:** a experiência do que os steps de contracts que eles estão gerenciando.

**Mateus Alcova:** Então, eh, isso é, tá, tem um ponto importante de trazer que são os inersces ali nessa parte. Eh, o, a,

**Renan Santos:** M.

**Mateus Alcova:** a Valéria, ela ela mesmo abriu o PR hubo dela, sabe? E aí, eh, com base no operation da LAP, né, que é de restruction, ela criou um catálogo ali de steps. Você viu, eles tem até o step ali de processamento da solicitação, que é diferente do nosso, né?

**Marcelo Rodrigues (Marcelinho):** Ixe,

**Mateus Alcova:** E é,

**Marcelo Rodrigues (Marcelinho):** tem um step a mais.

**Mateus Alcova:** então ela trouxe um que, tipo assim, no caso deles,

  
  

### **00:15:16**

  

**Marcelo Rodrigues (Marcelinho):** Hum.

**Mateus Alcova:** Marcelinho, eh, só eh, deixa eu pegar no histórico aqui. Eh,

**Marcelo Rodrigues (Marcelinho):** Put, isso aí é um problemaço,

**Mateus Alcova:** deixa eu ver aqui.

**Marcelo Rodrigues (Marcelinho):** cara, porque a gente não tem nem rastreado isso aqui na nossa planilha, cara.

**Mateus Alcova:** Formalization análisis backoffice. A gente tem, né, o formalization análisis backoffice.

**Marcelo Rodrigues (Marcelinho):** Ah, sim. Formulo, sim. Análise B.

**Mateus Alcova:** Eh, eles chamaram isso de processamento da solicitação. Aí eu ia mandar mensagem até pro para você, né, sobre isso aí dos inercers. Eu mandei, eu falei para ela tipo um um conflito só de cuidado porque a gente tem um o nosso design que é o Raul, ele tá trabalhando muito na hubí novo layout que talvez ele nem saiba que exista, né? Tipo assim, uma uma paginação de steps que talvez nem exista, né? Eh, e aí a Valéria, ela criou o catálogo para reestruturação, isso não afetou a gente. Tranquilo. Só que ela mudou esse o step de contrato.

  
  

### **00:16:15**

  

**Mateus Alcova:** Sim, também. Deixa eu ver com base na PR aqui. Acho que ela a gente tinha um funcionamento e eles foram para outro lado, né? Talvez foi por isso que não deu

**Renan Santos:** Eu não achei a trad,

**Mateus Alcova:** certo.

**Renan Santos:** eu não sei se é a mesma que o Renato tinha comentado no começo ali da, eu vi que tem uma trad da Valéria que vocês estavam alinhando, mas não tinha nada relacionado a layout ali, né, que era uma de a identa não trouxe para

**Mateus Alcova:** Não. Eh, foi,

**Renan Santos:** trad.

**Mateus Alcova:** foi direto no meu pessoal aqui. Aí eu eu até trouxe para ela trazer no canal também sobre isso

**Renan Santos:** Ah,

**Mateus Alcova:** aí.

**Renan Santos:** boa. Acho que a gente tinha até falado disso aí, cara, sempre no canal,

**Mateus Alcova:** É.

**Renan Santos:** cara. direciona o PfC antes de mandar,

**Mateus Alcova:** Sim,

**Renan Santos:** se mandar o textão para você,

**Renato Filippelli:** M.

**Renan Santos:** fala: "Cara, copia isso lá no canal e me marca". Mas eu respondo você,

**Mateus Alcova:** sim.

**Renan Santos:** mas respondo lá, sabe,

  
  

### **00:17:02**

  

**Mateus Alcova:** Uhum.

**Renan Santos:** para poder ficar centralizado.

**Mateus Alcova:** Exatamente.

**Renan Santos:** Eh, cara, não sei nem se eles, tem, eles devem ter designer lá,

**Mateus Alcova:** Ч.

**Renan Santos:** não é o Raul nem a Érica, com certeza não sei quem que é o designer ali de NR, se tem, tá? Não tenho certeza também. Ah, mas eu concordo, cara, que tem que é um pouco difícil acompanhar assim, sabe, o que eles estão implementando ali. Ã, em relação a layout, acho que é direcionar pro designer, a gente já não tem um um padrão muito bem definido, mesmo com os mesmos com dois designers aqui trabalhando juntos. Eh,

**Mateus Alcova:** Sì.

**Renan Santos:** a gente tem telas que funcionam de forma totalmente diferente uma da outra, mas eh acho que vale vale avaliar, tá? Eu não consegui entender muito bem o contexto. Aí eu, se ela mandar numa trades puxar a discussão assim que eu posso contribuir um pouco lá, tá?

**Mateus Alcova:** Uhum. É, mas o que ficou claro é tipo, tá contract mesmo, Renato. Mas eu lembro que a gente fez toda uma uma condicional para isso, é absurda, né, dos steps de contrato.

**Renato Filippelli:** É, eu tô vendo o que o Felipe mandou ali.

  
  

### **00:18:10**

  

**Renato Filippelli:** O que que ele mandou aqui na hub pro usuário ir pro para assinar pro componente de

**Marcelo Rodrigues (Marcelinho):** para assinar, né? Mas, mas realmente não tem contrax aqui,

**Renato Filippelli:** assinatura.

**Marcelo Rodrigues (Marcelinho):** ó. Precisou olhar onde que tá o

**Renato Filippelli:** O cliente precisa clicar no botão do componente de contratos. É uma experiência de BSP contra isso.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** sim,

**Mateus Alcova:** então por isso que na PR ela ela precisa voltar a um step anterior,

**Marcelo Rodrigues (Marcelinho):** verdade.

**Mateus Alcova:** né? né, que tava antes, eu acho. Então, para ela conseguir clicar, né? Porque qual o step anterior de contract aí, Marcelinho? É o

**Marcelo Rodrigues (Marcelinho):** O onboarding, qual que é? Deixa eu ver aqui, ó.

**Mateus Alcova:** você você tá com a lista de steps,

**Marcelo Rodrigues (Marcelinho):** Ó,

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** ã, formalization análisis é o último, né? Backofice que entra, cred que tem também contraction boarding.

  
  

### **00:19:01**

  

**Renato Filippelli:** Ja. Você

**Marcelo Rodrigues (Marcelinho):** A partir daqui já era.

**Renato Filippelli:** rodou,

**Marcelo Rodrigues (Marcelinho):** A partir daqui é tudo BSP, ó.

**Mateus Alcova:** Esse tá com ele tá completed.

**Marcelo Rodrigues (Marcelinho):** Cacerisco contraording.

**Renato Filippelli:** tá? Esse e o de

**Marcelo Rodrigues (Marcelinho):** Sim, isso ó, tá assim,

**Renato Filippelli:** baixo.

**Marcelo Rodrigues (Marcelinho):** ó. Contrabarding,

**Renan Santos:** O o Felipe Zonato mandou uma mensagem agora lá.

**Marcelo Rodrigues (Marcelinho):** ó.

**Renan Santos:** É disso. Aquela última que ele mandou no Ah,

**Renato Filippelli:** Isso é isso. É isso que eu tô, esse tema que eu tô trazendo aqui.

**Marcelo Rodrigues (Marcelinho):** Ó,

**Renan Santos:** bom.

**Marcelo Rodrigues (Marcelinho):** onboarding e generation. Então, faltou o contract signature, que aí é bem o ponto que o Renato falou. Eu acho que tem aquele processo mesmo do front lá, né, do da experiência do da BSP,

**Mateus Alcova:** Eh,

**Marcelo Rodrigues (Marcelinho):** né,

**Mateus Alcova:** ela aí,

**Marcelo Rodrigues (Marcelinho):** que tem que clicar lá.

**Mateus Alcova:** ó.

  
  

### **00:19:37**

  

**Mateus Alcova:** Tá vendo? Sus, tipo, é uma regra que a gente mesmo notou e alterou, trouxe, eh, digo, a gente foi lá na hub e trou eh, como posso falar, são três steps de contrato,

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Mateus Alcova:** né? A gente colocou os primeiros pro usuário conseguir clicar e abrir o contrato. E aí na PR ali foi um detalhe que eu talvez eu eu no review acabei passando e ela ela alterou para contrar sinator, entendeu? E realmente não vai ter sinat porque precisa clicar aqui nem o Renato falou, tem que entrar no componente, né, para gerar.

**Renan Santos:** É o signature, ele na verdade tem que ser mapeado também.

**Mateus Alcova:** Eh,

**Renan Santos:** Eh, é que eu não entendi ali, tipo, a gente tem a hubís falaram do status novo, né, que é um processamento de solicitação, tá escrito ali que eles trocaram o texto,

**Mateus Alcova:** isso é para formalization,

**Renan Santos:** tipo, era para ser Ah,

**Mateus Alcova:** analis backoffice. O o step, né?

**Renan Santos:** eles fizeram step para formalization, que a gente entendia que não precisava,

**Mateus Alcova:** É,

**Renan Santos:** mas eles mudaram os as a hubos dois produtos.

  
  

### **00:20:39**

  

**Mateus Alcova:** não, somente para eles.

**Renan Santos:** p\*\*\*\*, que droga, hein?

**Mateus Alcova:** É,

**Renan Santos:** Entendi.

**Mateus Alcova:** somente para isso. Eles com base no restructing,

**Renan Santos:** Agora

**Mateus Alcova:** eles eh trouxeram o catálogo de steps eh essenciais para eles ali, né,

**Renan Santos:** boa.

**Mateus Alcova:** que são não são só isso.

**Renan Santos:** Aí no deles não tá funcionando porque eles usaram esse contracinatur. Yeah.

**Mateus Alcova:** Yeah. Exatamente. Eles alteraram pro contracto satory e não pro É,

**Renan Santos:** Vamos modificar o nome aqui.

**Mateus Alcova:** e não usaram o que a gente usa, né? A gente usa o correto, né?

**Renan Santos:** O que é o anterior lá, o

**Mateus Alcova:** Isso.

**Renan Santos:** generation

**Mateus Alcova:** Deixa eu só ver qual que é aqui o nosso deixar certo que tá no

**Renan Santos:** é contract,

**Mateus Alcova:** código.

**Renato Filippelli:** M.

**Renan Santos:** cara. Aliás, é uma regra. O do contrato é uma regra, né?

**Mateus Alcova:** É, é uma regra.

**Renan Santos:** Ele não é ele não é um.

**Mateus Alcova:** Sim.

**Renan Santos:** É, acho que dá para direcionar eles lá

  
  

### **00:21:26**

  

**Mateus Alcova:** Угуm.

**Renan Santos:** Да.

**Renato Filippelli:** É, alguns pontos eh nasceram separados, tá tudo virando separado e em algum momento a gente precisa juntar isso aí.

**Marcelo Rodrigues (Marcelinho):** Sim.

**Renato Filippelli:** Falando de orquestrador Steps Web. Eu até documentei isso como débito técnico na planiga do Marcelinho ali.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renato Filippelli:** Já dei esse nome, tá, Marcelinho, desculpa.

**Marcelo Rodrigues (Marcelinho):** então eh esse ponto no orquestrador, eu imaginei a gente criar uma classe só para lidar com steps de de contracts. Então, um um genérico BSP contracts, bota lá a classe BSP Contracts e fala: "É com você, ó, dá o start aí." E aí todo mundo reaproveita esse mesmo workflow.

**Renato Filippelli:** para não ter chance de ficar diferente, tá?

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renato Filippelli:** Eu não sei o quão disso é é vantajoso, porque o pessoal tá fazendo inercato colocar no orquestrador já os steps, né?

**Marcelo Rodrigues (Marcelinho):** Isso o orquestrador, mas dentro do orquestrador mesmo, uma classe lá dentro isso é

**Renato Filippelli:** independente se usa a nova estrutura deles ou não. É isso que você tá dizendo?

**Marcelo Rodrigues (Marcelinho):** porque imagina na verdade tanto para contracts quanto para ah aliás reestruturação, restructuring quanto o nosso time, os dois vão usar o mesmo igualzinho, eles precisam abstrair essa parada.

  
  

### **00:22:39**

  

**Renato Filippelli:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Então, se a gente usar a mesma classe, os dois, no momento que a gente migrar, inclusive, a gente migra para eles,

**Renato Filippelli:** Não, boa.

**Marcelo Rodrigues (Marcelinho):** fica transparente para eles. E aí não precisa lidar com versionamento,

**Renato Filippelli:** Entendi.

**Marcelo Rodrigues (Marcelinho):** porque aí imagina, cada um vai ter uma chave de versionamento lá dentro, cara. A gente bota tudo lá centralizado, a chave de versionamento que tiver na classe vai ser a que vai usar nos dois, vai sair tudo automático. Eu vou até anotar esse ponto aqui, porque eu já tava pensando em fazer esse negócio, já tá doendo, tá? O fato é que a gente não evoluiu o orquestrador para ser para modalizar, sabe? A gente fez no procedural, a gente não quebrou em classes,

**Renato Filippelli:** Mhm.

**Marcelo Rodrigues (Marcelinho):** agora tá doendo, a gente precisa quebrar em classes. Até porque a gente achou até um bug lá, cara, que eu tô perguntando pro Vini aqui se ele tava tocando mesmo para a gente precisa corrigir um bug lá que ele simplesmente tá deixando passar, cara. rejeita lá, ele manda paraa frente, tipo, rejeita comprovante de residência, eu acho.

  
  

### **00:23:41**

  

**Marcelo Rodrigues (Marcelinho):** Ele fala: "Beleza, rejeitou por comprovante de residência, ele não descarta o leíd, ele não consegue". Cara,

**Renato Filippelli:** Hum.

**Marcelo Rodrigues (Marcelinho):** foi alguma mudança aí recente que a gente fez aí que puf, quebrou.

**Renato Filippelli:** Ele é provavelmente para nova política de contrato.

**Marcelo Rodrigues (Marcelinho):** É, provavelmente ele vai mais pra frente lá na política contrato, ele revisa e segura, né? não é tão CRP. crítico, mas enfim, gastou dinheiro à toa,

**Renato Filippelli:** Tem boa.

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** Então, essa semana a gente precisa tentar ter tempo para focar nisso, né? É

**Marcelo Rodrigues (Marcelinho):** Uhum. Isso. Eu vou até colocar aqui.

**Renato Filippelli:** isso.

**Marcelo Rodrigues (Marcelinho):** Eu pedi lá o aumento lá do da conta lá do Cloud. Eu acho que eu consigo dar vazão nesse assunto. Aí eu vou colocar aqui anotar.

**Renato Filippelli:** Boa. Mas só trazendo pro MAT, eh, tem um premium City Mat, que é um uma licença premium do cloud, que eu tava com dificuldades que eu tava esgotando meus tokens em menos de 5

  
  

### **00:24:35**

  

**Mateus Alcova:** M.

**Renato Filippelli:** horas ali, né? E aí o Evandro, ele ajudou a analisar,

**Mateus Alcova:** Aham.

**Renato Filippelli:** ele falou: "Cara, tem pouca coisa que você consegue otimizar, mas o maior ofensor é de fato que você tá usando bastante.

**Mateus Alcova:** Sim. Você tá analisando,

**Renato Filippelli:** Pede,

**Mateus Alcova:** tipo assim, sempre mandando analisar algum problema em produção com MCT e tudo mais, né?

**Renato Filippelli:** é, é mais o uso". E aí tem um esquema que, mas aí muda, né? De R$ 100 para 600 conto, mas aí precisa de aprovação do maçã e a gente consegue pedir,

**Mateus Alcova:** Pô, que legal,

**Renato Filippelli:** não?

**Mateus Alcova:** cara. Bom saber isso, hein?

**Renato Filippelli:** Então, se for uma dor,

**Mateus Alcova:** Legal.

**Renato Filippelli:** já vai anotando os pontos aí para se precisar, você já pede

**Mateus Alcova:** Uhum.

**Renato Filippelli:** também.

**Mateus Alcova:** Beleza.

**Renato Filippelli:** É isso. E tem uma questão do que o Vini trouxe na sexta, que é o acet V0 V1. Eu tô achando que a gente precisa juntar o Edu de novo.

  
  

### **00:25:37**

  

**Renato Filippelli:** Vamos ver se o Aurélio ele volta hoje pra gente trocar uma ideia. Mas eu pedi pro Vini puxar esse tema ali que foi na sexta, tá? Que ele mandou. Que que acontece? Eh, na reestruturação eles estão usando Vzer porque eles não mexem em assets. E como a gente tá passando na no autoecut a nova, não só a nova estrutura de endereço, né? Mas a gente usa V1 em autectil. Então a gente tem algumas possibilidades. Tratar por produto versões de assets. Eh, uma sugestão que eu dei para ele no pessoal, não coloquei no canal ali, eh, o microerve se identificar isso. Então, abstrai da camada do back end. Acho que isso facilita o para outros produtos depois também, se existir, não tenho certeza, mas são funções dentro do microservice que ele bate em asset, identifica,

**Marcelo Rodrigues (Marcelinho):** Ка.

**Renato Filippelli:** tem um pouco de regra de não de negócio, né, mas de versões de mas esse é um problema que a gente vai precisar ver antes do pessoal liberar para pra produção, porque gerou DLQ do nosso lado, né? Acho que é isso.

  
  

### **00:26:57**

  

**Renato Filippelli:** Tem algum ponto,

**Renan Santos:** M.

**Renato Filippelli:** Renan, que você queira trazer de de bastidores?

**Renan Santos:** Acho que não, cara. A gente tá testando débitos, acho que não envolve muito mudança na nossa arquitetura. Aqui tem mudança em asset para isso, né? Mas é o Edu que tá puxando, tá?

**Renato Filippelli:** Угуm.

**Renan Santos:** Mas é legal a gente saber porque asset teoricamente é nosso, tá? A gente tá num numa num modelo em que o Edu é quem responde por asset, mas o time responsável por asset é a gente aqui, tá? Eh, ainda acho importante consultar ele ali. E a vantagem para nós é que eles aplicam lá o que eles precisam aplicar, porque ele isso é uma entrega de reestruturação, sem precisar passar por nós eh a implementação, né? Assim que a gente tenha que parar o que a gente tá fazendo aqui para trocar. Mas é bom acompanhar, tá? Eh, basicamente a gente vai buscar eh débitos do de um fornecedor e vai cadastrar em asset a lista de débitos. dessa lista de débitos de asset, a gente vai eh filtrar o que o que é necessário para operação. Então,

**Renato Filippelli:** Eu

  
  

### **00:28:01**

  

**Renan Santos:** tem ali um estado específico que o débito não importa, tem alum algumas regras lá, tá? Essas regras vão ficar aplicadas, acho que próprio, acho que ACIT mesmo vai aplicar essa regra e vai eh será que é no

**Renato Filippelli:** acho que ficou no back

**Renan Santos:** L? Ah,

**Renato Filippelli:** endos.

**Renan Santos:** boa. Mas é, eu sei que tem esquema lá que vai para assist e depois vai pra low application, um resumo ali do que já com filtro, né? Então isso tá sendo implementado em asset,

**Renato Filippelli:** Uhum.

**Renan Santos:** vai afetar a low application. Eh, não depende nada da gente aqui. A princípio tem uma telinha que ficou pra gente fazer, que seria a parte do backoffice para listar débitos, mas não tá na lista de prioridade aqui. Só se das outras prioridades não der para fazer a gente puxar. Ah, que eu lembro é isso de asset, reestruturação. A maior parte tem relação com isso. Tem uma mudança ali que a gente tá testando na política de contrato, tá? Que é para caso ela retorne zone em débitos, eh, a step ser aprovada. Então a política retornaria Grez Zone, mas a step seria provada especificamente para para top ali, para operation type restructure nesse caso.

  
  

### **00:29:06**

  

**Renan Santos:** Mas a gente tá testando para já fazer a mesma regra para french, tá? Ao invés de deixar específico paraa reestruturação. Então, ao invés de gerar uma teste de backoffice, ao invés de eh dar um grayzone ali na na na step, se o único motivo for débitos, eh eles vão avançar como aprovado. Então vai direto paraa BSPTA. Aí aquele teste lá, Renato, você falou para fazer stage, a gente tá se batendo para fazer o teste de stage. Eh, problema de flags, enfim, e problema de tempo, né, cara? Daí tá eu e O Edu fazendo assim que eu faço uma coisa aqui, daí ele testa lá, aí eles corrige e a gente fica com uns três dias e já um vai e volta para criar LD e testar. Mas é, são as coisas de reestruturação que eu sei. Tem um ponto, cara, eu até criei mais parque hoje de um outro ponto que a que a Rafa trouxe, tá? Eh, ela tá sendo bem pontual assim, tipo, ela vai lá, faz um teste, pega um problema e traz no canal ali o problema, tá? Eh, só que o que que acontece? O Mat às vezes tem que parar o que tá fazendo para responder, para investigar.

  
  

### **00:30:09**

  

**Renan Santos:** Eh, e aí o Ronaldo até sugeriu deixar alguém dedicado, tá? E esse deixar alguém dedicado, cara, já me volta o Então,

**Renato Filippelli:** Aleluia.

**Renan Santos:** mas já me volta o sniper, tá? Que a gente tinha alta lá. E aí,

**Renato Filippelli:** Isso.

**Renan Santos:** então, só que aí a gente tem que falar de sniper, não tem que falar de deixar alguém dedicado por uma semana,

**Mateus Alcova:** Era

**Renan Santos:** né? Então não adianta parar uma semana, dedicar alguém e na semana seguinte voltar, não ter problema.

**Renato Filippelli:** É, tem que ter o processo ali do do sniper mesmo.

**Renan Santos:** E aí a gente volta com toda a estrutura de rodízio, não sei como é que vocês faziam lá no time de benefícios, mas a gente tinha rodizava por todos oss.

**Mateus Alcova:** rodío também. Era, era rodí.

**Renan Santos:** Eh,

**Mateus Alcova:** É.

**Renan Santos:** então tem que voltar a falar disso aí que eu a gente a gente parou uma época lá no no parou com Rodí uma época em alta, né? Ficou com muito poucas pessoas e quando a gente isso, esse é um problema, tá? Quando a gente tem poucas pessoas, você acaba atuando.

  
  

### **00:31:00**

  

**Renan Santos:** Eh, chegou chegou momentos, cara, que uma pessoa atuou por duas semanas dentro do mesmo mês, sabe? Como sniper assim. Só que lá era muito atender ticket, era diferente um pouco daqui, tá? Então aqui não é tão problemático, porque aqui é basicamente alguém que vai parar, olhar a adap técnico, olhar a bug, olhar problemas que a gente tem mapeado ali no nosso board e fazer correção. A gente não vai fazer atendimento de ticket, eh, a princípio, né? Só que a gente tem que conversar um pouquinho sobre como organizar, tá? A gente não tem um épico específico para isso. A gente não tem um board que você consiga, sei lá, o Mate é o sniper hoje. Ele não sabe onde que ele vai procurar uma tese. Vai ter que ficar caçando no no slack lá coisas que a gente conversou, pesquisando o que é bug, que não é, como é que vai priorizar, sabe? Então tem que começar a pensar em priorização de backlog para sniper. Eh, enfim, acho que é mais para terem em mente isso. E aí na daily a gente, até fiquei de falar disso na daily ali com o time pra gente ver quem tá mais tranquilo para começar começar essa semana a ficar focado nisso.

  
  

### **00:32:02**

  

**Renan Santos:** Só que a gente tem que cuidar com essa questão de foco, tá? A gente fala do focar com o sniper, mas sempre que tem alguém de vem que que rolou na sexta-feira lá, tá? O pessoal tá falando que a a gente tava com uma ideia de trazer o comercial pro backoffice, uma ideia de comercial is, como é o NMDO, né? Comercial vai atuar a decitar tudo e tudo mais. E na na sexta-feira lá, a gente falou sobre isso com área de negócio e, enfim, stakeholders em geral, eles preferem que te foque na IA conversacional, que é o que o time do Decker tá puxando ali, tá? Eh, por quê? que a IA porque ela já tá a IA na antiga,

**Renato Filippelli:** Ja.

**Renan Santos:** eles implementaram ao longo desses últimos dois quartos aí eles já experimentaram na estante de chegue já tem uma taxa de não é bem conversão, tá, o termo lá, mas uma taxa de aceitação assim, sabe? Tipo, da Ia conversando com um cliente já tão boa quanto do comercial.

**Renato Filippelli:** Eles conseguiram provar,

**Renan Santos:** Aí isso,

**Renato Filippelli:** comparar já isso.

**Renan Santos:** eles já tão equiparáveis a uma pessoa do comercial atuando cliente e eles conseguiram fazer com quase ponta a ponta lá, eles só não fazem fechamento de contrato,

  
  

### **00:33:08**

  

**Mateus Alcova:** Caraca.

**Renan Santos:** tal, mas aí a eh negocia aí a eh faz a questão de simulação de ofertas e tal. Documento não tenho certeza agora se ela faz upload, mas acho que sim. Eles mandam link de biometria, aceita upload de documento. Então, o padrão que o time comercial faz WhatsApp é que tá conseguindo fazer. E aí a gente vai revisar, então, ao invés de simplesmente colocar no backoffice, a gente vai priorizar e nessas conversas sempre surge, pô, vamos deixar alguém dedicado do nosso time lá para agilizar. Dedicado assim, tipo, não que vá atuar com eles, tá? Mas alguém assim disponível sempre que alguém de tiver uma dúvida, alguma coisa. Hoje é o Marcelinho que tá fazendo ali com o time do Decker. Eles levantam muita dúvida assim, né?

**Marcelo Rodrigues (Marcelinho):** Aí um pouquinho.

**Renan Santos:** É, né? Mas por enquanto é pouco, né? E e tem uma outra frente lá de A no backofice,

**Marcelo Rodrigues (Marcelinho):** Hum.

**Renan Santos:** que é um outro time que também sugeriram, ah, fica alguém dedicado. Cara, mas se a gente ficar dedicado respondendo coisas para vários times, a gente não se dedica paraas nossas entregas, né?

  
  

### **00:34:10**

  

**Marcelo Rodrigues (Marcelinho):** Que já tá

**Renan Santos:** Então tem que ter esse é tem essa questão de Snap.

**Marcelo Rodrigues (Marcelinho):** difícil.

**Renan Santos:** Então a gente não tem eh não sei como que era o tamanho do time de vocês lá em benefícios, tá? em alto, a gente chegou a ter, sei lá, 12 pessoas nos nos duas squads que a gente tinha lá. Então, uma um processo de sniper era OK, cara. A gente dividia entre squads, eh, a gente tinha às vezes uma semana numa squad, uma semana era outra, conseguia planejar um pouco melhor, né? Aqui se a gente uma pessoa dedicada, a gente tá com seis deves, vou considerar cinco, tá? Porque o Renato é dividido entre contra Tiquilo, a gente tem cinco de ali, vamos dizer assim, dedicados ao time. Você tira um dev por semana para focar em em já fica com quatro. Se, tipo, se ficar desviando Marcelinho ali para várias outras frentes, já fica com três dev, sabe? Você já tem três devs por semana disponíveis para tocar alguma ficher nova e tal. Então, acho que é mais esse o cuidado assim. Mas enfim, vamos começar agora. Quatro a cinco pessoas eram os snipers. Mas isso era todo time ou tinha gente que não era sniper?

  
  

### **00:35:05**

  

**Renato Filippelli:** todo eh todo time menos os líderes, né?

**Marcelo Rodrigues (Marcelinho):** Ah, igual, né?

**Renato Filippelli:** O time

**Renan Santos:** era igual o nosso.

**Renato Filippelli:** mesmo.

**Renan Santos:** O nosso acho que no começo júniors lá não não fazia, mas com tempo,

**Renato Filippelli:** Não,

**Renan Santos:** com tempo precisou fazer.

**Renato Filippelli:** mas era todo mundo,

**Marcelo Rodrigues (Marcelinho):** tem

**Renato Filippelli:** de fato.

**Renan Santos:** É até para todo mundo isso. Eh, aí então a gente vai ter que vamos ter que se organizar. Eu ainda não preparei nada ordem nem nada,

**Renato Filippelli:** Não.

**Renan Santos:** então a gente tem que caçar umas tesques ali para fazer a priorização disso. O que é bug? Acho que o Marcelin levantou um bug lá semana passada que acho que é importante puxar. tem essa essas investigações que a Rafa traz ali eventualmente. Eh, e essa pessoa ficaria mais atenta a isso, tá? Talvez alertas, que acho que era um ponto de que a gente trazia lá como uma uma responsabilidade a mais do sniper também, tá? no no antigo time ali. Acho que é isso no geral, tá? Foco maior na IA, então na parte comercial, isso vai envolver um, acho que mais até o time de CJ Tools ali, tá?

  
  

### **00:36:08**

  

**Renan Santos:** Que é um escorpio que cairia para eles, mas a gente vai acompanhar a Tati voltando. A Tati F de féri só essa semana, né? Semana que vem ela já volta. A Tati, por mais que ela não vai ser a PM, pelo menos até então não falaram nada, PM oficial ali do CJ, ela vai acompanhar para esses temas aí de implementação para comercial. Eh, e aí o André lá, que é o L também, a gente tem esse se apoia nele ali para para tocar esses termos, né? Aí eu não, enfim, as dúvidas deles lá é muito mais de orquestra de de como a orquestração funciona, né, Marcelinho? Então, acho que você vai seguir você ali, tipo, dando um apoio.

**Marcelo Rodrigues (Marcelinho):** Sì.

**Renan Santos:** Eu tô lá também, eu tento eh segurar, mas conforme eles vão chegando nos outros times, cara, aí é melhor ligar para eles lá, tá? Ah, dúvida de Trush, cara, igual o Ronaldo fez, marca alguém Frush. Acho que o Luiz tá lá no canal já para para tirar as dúvidas de Trush. Quando eles chegaram com dúvida de contrato, volta Renato ou alguém do time lá do de contract. O Renato pode indicar alguém ali para responder sobre essas dúvidas.

  
  

### **00:37:05**

  

**Renan Santos:** Daí a gente se dividir um pouco. Orquestração, qualquer dúvida de orquestração é nossa. Eh, e aí vai. Eles vão dar muita ênfase agora para essação lá no time deles, tá? E o time deles, diferente do nosso, é um time focado. É um time que só tem uma demanda, todos os deves focados na mesma demanda. Então eles vão ser bem mais rápidos, vão vão perguntar bastante coisa, vão começar a implementar um monte de coisa aí. Implementar um monte de coisa não, desculpa, talvez tenha alterações para fazer do nosso lado que eles precisem para para poder gerenciar alguma coisa aqui. E é muito provável que a gente priorize essas coisas, tá? Eh, mas acho que não tem grandes implementações assim, tipo, eles conseguem se virar no começo pelo menos com que tem lá, tá? o que eu vou sugerir ali pro Decker. E aí, putz, Marcelinho, agora que eu lembrei, cara, eles marcaram a reunião uma hora, cara.

**Marcelo Rodrigues (Marcelinho):** Ah, eu vi aqui.

**Renan Santos:** Aí eu incluí você porque aí eu falei pro outro dia, falei: "Ah, cara, uma hora eu praticamente não consigo".

  
  

### **00:37:53**

  

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** Eu falei, tem o Ronaldo na agenda, mas acho que ele também não consegue esse horário normalmente. E aí eu falei, deitei o Marcelinho que tava, já tava acompanhando ali, tá? Se se para você não ficar ruim, beleza, pode seguir no horário ali, mas se ficar ruim para você também da eu falo para ela trocar, cara, para ela procurar um outro horário ou dividir a agenda lá, tá?

**Marcelo Rodrigues (Marcelinho):** Não, tá bom. Eu acho que dá sim.

**Renan Santos:** Boa,

**Marcelo Rodrigues (Marcelinho):** Pode deixar

**Renan Santos:** porque eu praticamente não não é uma hora não consigo, cara.

**Marcelo Rodrigues (Marcelinho):** aqui.

**Renan Santos:** 1:30 se fosse talvez consiga pegar a segunda metade, tá? Uma hora para mim é o horário que eu saibo, então não tem como mesmo.

**Marcelo Rodrigues (Marcelinho):** Uhum. É, fica meio acho que apertado para mim,

**Renan Santos:** Eh,

**Marcelo Rodrigues (Marcelinho):** mas eu me giro aqui. cois eu reduzo um pouquinho o almoço,

**Renan Santos:** isso eu vou eu,

**Marcelo Rodrigues (Marcelinho):** depois eu compenso.

**Renan Santos:** pois é, eu vou tentar fazer cas só de ouvinte ali, mas eu não consigo participar ativamente nesse horário.

  
  

### **00:38:38**

  

**Renan Santos:** Eu vou entrar só para ouvir mesmo. Eh,

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** então eles estão dando ênfase, tá? Vão ser duas reuniões dessa por dia, bastante s com o time de IA para começar atendimento comercial, tá? Então a gente vai começar a ter atendimento comercial com IA negociação, eles vão ver lá e eu ia comentar, tá? Uma coisa que eu quero falar com o Decker é para eles a i deles é ponta a ponta,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Renan Santos:** né? atende tudo assim, só com um escopo muito grande, cara. Eles estão querendo se conhecer a orquestração inteira agora, tipo, para pensar a implementação. Eh, talvez tentar fazear de alguma forma, sabe? Ver se eles conseguem fazear, tipo, começar com negociação, começar com oferta e aos poucos direcionar o cliente para para invés da IA resolver 100% dos problemas ali, direcionar o cliente para resolver em tela, sabe? tipo documentoscopia, biometria, só link de biometria que a gente ainda não tem teoricamente na na no no formato novo ali, eh, tentar fazer de uma forma um pouco diferente, mas aí a gente vai vai acompanhando. A princípio não tem mudanças mapeadas pra gente fazer aqui estruturais, mas acho que vai ter pros componentes, tá?

  
  

### **00:39:41**

  

**Renan Santos:** ATP, uma dúvida lá, eh, oferta para eles se conectarem com propos. Pode ser que eu tenha que fazer alguma modificação, enfim, mas isso que vai cair pra gente aí para essa semana eu vou vou mostrar ali no que que seriam nossas prioridades para essa semana.

**Marcelo Rodrigues (Marcelinho):** Aí já Tem até um ajuste que eles mapearam que vai ter que ser feito no no envio de documentos, por exemplo. Alex de lance precisa mudar um detalhezinho lá dentro.

**Renan Santos:** E aí se se chegar a conversar, quem que implementa se eles vão fazendo se a gente

**Marcelo Rodrigues (Marcelinho):** Não falamos,

**Renan Santos:** faria?

**Marcelo Rodrigues (Marcelinho):** ficou meio solto lá, bem pensado. Eu imaginei na minha cabeça que quem tá puxando, quem tá com problema que resolva, né? Mas eu acho que é bom reforçar mesmo. Bem lembrado.

**Renan Santos:** O é o o bom,

**Marcelo Rodrigues (Marcelinho):** Mas eu posso levar isso na reunião hoje. Vou até anotar

**Renan Santos:** o bom ali que o time deles,

**Marcelo Rodrigues (Marcelinho):** aqui.

**Renan Santos:** os dois que eu conheço que estão interagindo com a gente, é o RDEC e a e a Isa.

  
  

### **00:40:34**

  

**Marcelo Rodrigues (Marcelinho):** Sim.

**Renan Santos:** O o Rdeec acho que tranquilo, ele pega pega o contexto rápido ali e tal.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** E a Isa já tem bastante contexto de alto, cara. Talvez ela não conheça os sistemas ali, tal. as dúvidas vão gerar mais nisso, mas ela conhece o fluxo de alto, já fizeram para alto na esteira antiga, então o fluxo em si eles conhecem as etapas, o que vai pegar para eles mais essa divisão de steps, não era tão fechadinha na estela antiga como é aqui. A questão de refazer coisas, ah, escolher uma oferta, tá lá na frente, quero escolher uma oferta de novo,

**Marcelo Rodrigues (Marcelinho):** Isso

**Renan Santos:** voltar. Como que a gente lida com essa questão de steps ali, né? que a gente conclui steps para poder

**Marcelo Rodrigues (Marcelinho):** não, eles já até resolveram isso também, porque assim,

**Renan Santos:** seguir.

**Marcelo Rodrigues (Marcelinho):** eu tenho ainda, eu tenho one one mais espaçado com a IS ainda pessoal da Squad também para eu saber o que tá rolando em volta até e já alinhei isso também. Então eles já tão resolvendo.

**Renan Santos:** Aham.

**Marcelo Rodrigues (Marcelinho):** Eles inverteram a proposta, eles não vão colocar no início, eles vão colocar lá no final, porque eles já sabem que a proposta se não altera.

  
  

### **00:41:25**

  

**Marcelo Rodrigues (Marcelinho):** Uma vez que você confirma, então eles até mostram a proposta no início, eles podem mostrar, só que a confirmação mesmo vai ser lá no final, porque eles já viram na métrica da esteira antiga que tem muita troca, né? Quando chega no no final lá, ele fala: "Ah, eu queria outra oferta, eles querem trocar". Então eles só mostram no início, mas eles só completam o step no final. Então, uma jogada e funciona bem com o orquestrador, porque o orquestrador abre paralelo para ele tanto

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** faz.

**Renan Santos:** é teste que eles vão fazer lá de o quanto isso vai funcionar, né? que normalmente a gente mostra oferta pro cliente para convencer ele a seguir ali, né? Porque o resto é tudo, todas as outras coisas que o cliente tem que fazer são, como é que chama? São, esqueci o termo ali, cara, mas são barreiras assim pro cliente chegar que pode causar drop,

**Marcelo Rodrigues (Marcelinho):** são barreiras, né? Não. Então, mas eles mostram,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** a ideia é que eles mostram, só que eles não pedem uma confirmação, entendeu?

  
  

### **00:42:15**

  

**Marcelo Rodrigues (Marcelinho):** Assim, tipo, tecnicamente a gente não confirma, a gente não dá complete no step. Esse é o pulo do gato.

**Renan Santos:** Ah, boa. Então,

**Marcelo Rodrigues (Marcelinho):** Você pode até mostrar a oferta,

**Renan Santos:** que eu falei isso,

**Marcelo Rodrigues (Marcelinho):** mas você só confirma no final.

**Renan Santos:** eu tinha eu tinha falado para eles para que eles não precisam concluir step na

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** escolha da proposta, não tá totalmente ligado.

**Marcelo Rodrigues (Marcelinho):** isso,

**Renan Santos:** Eles podem concluir step só no

**Marcelo Rodrigues (Marcelinho):** isso, isso,

**Renan Santos:** final.

**Marcelo Rodrigues (Marcelinho):** isso. Aham. Então, achei uma sacada interessante mesmo que aí funciona mesmo.

**Renato Filippelli:** Porque tem tem várias etapas em aberto.

**Renan Santos:** É muita é que

**Renato Filippelli:** É isso. Ele consegue fazer tudo de uma vez. Eu eu prestei atenção só no finalzinho de concluir a a etapa no na seleção da

**Renan Santos:** o é que o problema,

**Renato Filippelli:** proposta.

**Renan Santos:** se eles forem seguir a experiência web que a gente tem, eles teriam que o cliente escolheu a proposta eh e a gente seguira para o TP.

  
  

### **00:43:00**

  

**Renan Santos:** Vamos pular o TP seria para documentoscopia. Eles marcariam a stat como completed. Só que se o cliente na mensagem falar: "Pô, eu queria trocar agora, ver lá se 18 vezes não fica melhor que 60". Na nossa aplicação não dá para fazer no web. O cliente não consegue voltar porque a gente força ele a seguir. A gente e aí entra na questão, se eu se eu for refazer, eu tenho que reabrir a step, ten que botar lá pendo, cliente seleciona de novo, marca o compl de novo. Faz sentido? Orquestrador entenderia step?

**Marcelo Rodrigues (Marcelinho):** Deveria ter. Eh, não,

**Renato Filippelli:** É, eu acho que a gente precisa quanto antes já deixar isso no gatilho, porque vai vir a experiência web para trocar a proposta também.

**Marcelo Rodrigues (Marcelinho):** não.

**Renan Santos:** Isso é é um dos temas, um dos próximos temas aí. E só que o da web ele é mais eh hard ali, sabe? Tipo,

**Renato Filippelli:** Então,

**Renan Santos:** eu vou ter uma tela em que é o resumo e a pessoa vai clicar. Eu tenho ação mais fácil assim, eu tenho um clique que vai, eu posso reabrir uma oferta, eh, ou não, cara, ou eu posso concluir nessa tela, porque essa tela passaria a ser uma step nova, é uma é revisão de revisão de proposta lá que eles estão chamando, revisão de dados.

  
  

### **00:43:58**

  

**Renan Santos:** Sei lá. Eh, e aí eu poderia ter uma step a mais que eu posso concluir aqui. Nessa step eu permito digitar oferta e não tem limitação para isso porque o proposo não tá preso ali,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** né? Ou eu reabro. Se a experiência fortar para a tela de oferta,

**Renato Filippelli:** Eu

**Renan Santos:** eu posso reabrir para mostrar exatamente a mesma tela de oferta, que não é o que design quer, tá? Eu tô só dando um exemplo, mas mais provável é que a pessoa edite a oferta ali na própria telinha nova. Eh, só que para IA é um pouco diferente. Ele pode em qualquer momento falar que ele não quer.

**Marcelo Rodrigues (Marcelinho):** Ja.

**Renan Santos:** Aí o sistema da IA teria que entender, voltar step para pending para daí remarcar completed mais

**Renato Filippelli:** não sei se precisa ser Na real eu acho que poderia ser um compled porque ele é aí o

**Renan Santos:** vezes.

**Renato Filippelli:** orquestrador tem que ter alguma inteligência de fazer alguma coisa com esse dado, um complit de que que ele precisa entender, se precisa analisar alguma política, por exemplo, não sei.

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** Isso. Então, mas o ponto é esse.

  
  

### **00:44:45**

  

**Renan Santos:** mas é que por isso,

**Marcelo Rodrigues (Marcelinho):** Se você reabrir, será que algum produto não vai querer recalcular alguma coisa? Então, por isso que o ideal é sempre ter um step isolado,

**Renan Santos:** por isso que tem que é tem que ou reabrir ou como a gente falou

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** ou fechar só mais pro fim. Yeah. Mas a Step tem que ter a conclusão,

**Marcelo Rodrigues (Marcelinho):** Eh

**Renan Santos:** eh, e sempre que refazer a oferta tem que ter esse gatilho de novo. Porque a gente tá falando hoje da oferta, hoje a oferta não tem nenhuma nada amarrado com ela, né? Nenhuma, nenhuma dependente que vaiar uma ação diferente. Mas eu já falei com eles, falei: "Cara, a política de contrato, ela tem que rodar depois que editar oferta, eh, ou alguma coisa de formalização. Eu não posso editar oferta, sei lá, rodou política de contrato, digite oferta e depois seguir, não dá.

**Renato Filippelli:** Uhum.

**Renan Santos:** Eu tenho que ter uma uma questão de formalização por causa de limitação de valor.

**Renato Filippelli:** Uhum.

**Renan Santos:** Se a pessoa selecionar 20.000 no primeiro e 100.000 no segundo,

  
  

### **00:45:31**

  

**Renato Filippelli:** Uhum.

**Renan Santos:** eu tenho que rodar alguma coisa de novo.

**Renato Filippelli:** De renda também, talvez,

**Renan Santos:** É, pode ser que tem alguma coisa assim.

**Renato Filippelli:** né?

**Renan Santos:** Se isso quem hoje a gente controla por step, então eu preciso que a step seja reconcluída e preciso que o orquestrador escute de novo essa conclusão e tome, sei lá, qual for ação que ele tem que tomar para isso, né? Então é são algumas coisinhas que a gente não tinha, a gente vai ter no nosso também, tá? Mas para um pouquinho diferente por causa da dinâmica de não ser tão restritivo a o que o cliente pode solicitar, sabe?

**Renato Filippelli:** Boa.

**Renan Santos:** Mas vai acontecer para nós também, cara, refazer eh refazer oferta, tá? E um dos temas, inclusive. Boa, eu vou dar uns 5 minutinhos só. Já chego ali na dele. Acho que dá tempo de voltar antes de começar.

**Renato Filippelli:** Valeu,

**Marcelo Rodrigues (Marcelinho):** Fechou.

**Renato Filippelli:** até já.

**Mateus Alcova:** Valeu,

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Mateus Alcova:** galera.

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Renan Santos:** M.

**Renato Filippelli:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Até mais.

**Mateus Alcova:** Falou.

**Marcelo Rodrigues (Marcelinho):** M.

  
  

### **A transcrição foi encerrada após 00:46:35**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr