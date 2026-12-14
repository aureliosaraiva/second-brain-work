# **ð Observações**  

 out. 21, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEwMjFUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?usp=drive_web&tab=t.1byyocipab5e) 

  
  

### **Resumo**

Atualizações de pré-filtro e endpoints na LAAP com estratégia para evitar débitos duplicados e análise de conversão.  
  
**Atualizações e Correções na LAAP**  
Atualização de pré-filtro e endpoints na LAAP para testes de biometria. Investigação de falha de skip de validação de renda.  
  
**Implementações e Ajustes Técnicos**  
Implementação de shadow mode para o Factor com foco inicial em solução simples. Ajustes no subcurso e integração com Price.  
  
**Análise de Conversão e Leads**  
Aumento expressivo no volume de leads aprovados com IQ externo gerou queda na conversão de escolha de proposta.

  
  

### **Decisões**

## **Alinhada**

  - **Adotar estratégia de não gravar débitos na LAP** A equipe definiu seguir a estratégia de não gravar débitos no lado da LAP nesta primeira fase para evitar duplicidades devido a um mecanismo atual frágil.

  
  

### **Próximas etapas**

  - \[The group\] Testar Funcionalidades: Testar o funcionamento da parte do cliente nas interações de biometria e documentoscopia nos endpoints do Autoecut e Luan Products e enviar um parecer.
  - \[Mariana Munari\] Validar Widgets: Validar se os tipos de produto e operação estão chegando corretamente em todos os widgets para garantir a continuidade do processo.
  - \[Vinicius Rodrigues\] Confirmar Prazo Price: Confirmar com o time de Price se eles serão os responsáveis pelo desenvolvimento da estratégia de leitura do novo subrecurso e garantir que o prazo esteja alinhado.
  - \[Gustavo Bertolino\] Alinhar Tagueamento IA: Realizar o alinhamento com a IA sobre o tagueamento de documentos para evitar fluxos com dados faltantes e garantir a correta chamada de validação em Trust.
  - \[Ronaldo Dias\] Investigar Conversão Q: Realizar um levantamento da conversão de leads para o público de Q externo e comparar com a esteira antiga para identificar possíveis problemas.
  - \[Renan Santos\] Alinhar Formalização: Organizar uma reunião rápida de 15 minutos com o time de formalização para alinhar o uso da planilha e sanar dúvidas operacionais.
  - \[The group\] Concluir Cursos: Concluir os cursos pendentes obrigatórios imediatamente.

  
  

### **Detalhes**

**Atualizações de Pré-filtro e Endpoints na LAAP**: Renato Filippelli relatou a subida do pré-filtro na LAAP e a atualização dos cards, puxando os endpoints do Auto Actions para Luan Products, com o ambiente de stage já habilitado para testes de biometria e documentoscopia. Mateus Alcova mencionou brevemente alterações no recurso de tag.

-----

**Problemas no Canal de Rollout e Emissão de Contratos**: Mariana Munari destacou a atuação em problemas do Sniper direcionados pelos canais de formalização e comercial, incluindo dois casos recentes de contratos não emitidos. Gustavo Bertolino sugeriu verificar com o time de BSP Lance e o Long La Manager (Mário) o status de um caso travado na etapa de desembolso aguardando pagamento ([00:01:25](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.lqlax934323d)).

-----

**Investigação do Erro de Skip de Validação de Renda na LAAP**: Ronaldo Dias, Mariana Munari e Renan Santos discutiram falhas de skip de validação de renda travadas na LAAP, identificando que o problema afeta exclusivamente os widgets de top e decorre de uma mudança recente implementada pelo time externo correspondente (NRD) ([00:01:25](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.lqlax934323d)). Ronaldo Dias e Renan Santos orientaram que o ownership do problema é do time externo, sugerindo marcar a equipe deles nas fichas para conduzir a investigação, enquanto Ronaldo Dias mencionou que a LAAP travada nessa etapa pode envolver uma mudança em risco ([00:02:30](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.66bcoph87p9p)).

-----

**Ajustes no Subcurso e Integração com o Time de Price**: Vinicius Rodrigues explicou que a equipe está atuando no proposal para escrever os limitadores do novo subcurso para grayon e remover uma flag de envio de dados de evento ([00:04:23](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.i306olu3jivv)). Ronaldo Dias questionou sobre discussões do time de Price na Trado, e Vinicius Rodrigues confirmou que a estratégia está resolvida para leitura do novo subrecurso e acordos de nomenclatura, embora Ronaldo Dias tenha sugerido alinhar os prazos diretamente com a equipe de desenvolvimento de Price ([00:05:24](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.qg1cboc5ysx4)).

-----

**Estratégia para Evitar Gravação de Débitos Duplicados na LAAP**: Gustavo Bertolino informou que colocou em code review a alteração para evitar a gravação de débitos quando já existirem em um refluxo na LAAP ([00:06:28](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.4e3yt4jjda6o)). Gustavo Bertolino explicou a estratégia alinhada com Edu: nesta primeira fase, evita-se a gravação para prevenir duplicidades devido a um mecanismo atual frágil, planejando para uma segunda fase mecanismos mais robustos e centralizados em um step de débito ([00:07:29](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.s17zpo8ji8sn)).

-----

**Validações de Botões e Widgets**: Gustavo Bertolino mencionou que iniciará a validação do botão WhatsApp e de outros itens pendentes relacionados aos widgets ([00:07:29](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.s17zpo8ji8sn)).

-----

**Implementação do Shadow Mode para o Factor**: Marcelo Rodrigues (Marcelinho) relatou que auxiliou o time do Factor a refinar o escopo, focando inicialmente em um shadow mode com uma solução simples dentro do Auto Actions. Marcelo Rodrigues (Marcelinho) colocou duas tasks em staging para testes, deixando a segunda parte do Decisioning Service e regras de escalation para uma análise posterior ([00:08:44](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.n9c7rq2xm90z)).

-----

**Tratamento de Quebras de Políticas de Trust**: Marcelo Rodrigues (Marcelinho) afirmou que conversou com Gustavo Bertolino sobre a quebra de políticas de Trust, com Gustavo Bertolino puxando inner sources e a documentação já atualizada. A abordagem envolve a separação de steps e a criação de um orquestrador a ser executado pela equipe externa ([00:09:50](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.y1z0135yvs9s)).

-----

**Correção de Filtros de Busca de Documentos no Auto Actions**: Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) discutiram problemas nos filtros de busca de documentos (comprovante de renda e identidade) dentro do Auto Actions que causam falhas e travamentos nas etapas de validação ([00:10:41](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.7p7tfd4je2p1)). Marcelo Rodrigues (Marcelinho) contextualizou que a falta de uso de intenção de documentoscopia na carga de arquivos exige o uso de tags de arquivos para agrupar o pacote correto da última análise, gerando dados faltantes que oneram a chamada em Trust ([00:12:30](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.m07a1cegwdxl)) ([00:15:12](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.1nvp2wb2s55t)). Renan Santos orientou Gustavo Bertolino a concluir as tarefas atuais de chat antes de priorizar a correção dos filtros em resolvers, além de sugerir alinhamento com a inteligência artificial (fluxo de Costa) e o backoffice devido a múltiplos pontos de entrada de documentos sem intenção ([00:13:25](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.3l5mewnvfmf9)).

-----

**Análise de Queda de Conversão e Aumento de Volume de Leads com IQ Externo**: Ronaldo Dias apresentou um alerta sobre um aumento expressivo no volume de leads aprovados em crédito e donos de veículos (passando de uma média de 100 a 140 para 193 na sexta-feira e 247 ontem) após a liberação do público de IQ externo na esteira, com discrepância no fechamento de pastas (exemplo: 102 leads e 27 pastas fechadas na quinta-feira passada; 23 pastas fechadas ontem) ([00:16:17](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.kqk4lpr6efqi)). Ronaldo Dias apontou queda na conversão de escolha de proposta (caindo de mais de 30% para 29%, 22%, 16% no fim de semana e 23-24% ontem), enquanto Renan Santos sugeriu investigar se a mudança recente na tela de oferta para usuários de IQ (para equiparar à experiência antiga) está impactando, propondo testes A/B ou análise de logs via Datadog e base de acquisition ([00:19:00](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.l3j1axjvtqz3)) ([00:22:25](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.e1er7n3oddau)).

-----

**Divergências de UF de Licenciamento e Filas de Formalização**: Ronaldo Dias e Renan Santos discutiram negativas na formalização causadas por divergência de UF de licenciamento, esclarecendo que o sistema atual possui campo de UF e recálculo automático de oferta ao salvar a alteração no asset ([00:25:31](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.om9e47ia7cwt)). Renan Santos sugeriu realizar reuniões diárias de 15 minutos com o time de formalização e comercial para alinhar o uso da planilha e eventuais gargalos de treinamento ou clareza de layout, visto que a fila de pendências chegou a atingir 11 e 14 itens e o time comercial sugeriu concentrar campos editáveis em uma única aba ([00:28:10](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.cp0gf9aztk6p)).

-----

**Lembrete de Conclusão de Cursos Obrigatórios**: Renan Santos lembrou a todos sobre o prazo final encerrado ontem para a conclusão dos cursos obrigatórios disponíveis na plataforma ([00:30:58](https://docs.google.com/document/d/1UbGZ917Lboy7rBDgUC6lGytdJ4XY0aw0UOVhMhG9InQ/edit?ouid=108913238464406425154#heading=h.xkvr0cnt45gb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=xh9V4_sZu2nYvjTxfe8NDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 21, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:01**

  

**Mateus Alcova:** envolve a alteração da lá da do recurso de tag também, né? Eh, e tudo mais. Tá bom? E é isso.

**Renato Filippelli:** Bom, subimos o pré-filtro na Lap hoje de manhã. Tô acompanhando sem mudanças do como era o o recurso nova Auto Actos. E eu tô atualizando os cards agora. Eu tô puxando os end points que estão no Autoecut pro Luan Products e stage já tá habilitado. Então peço quem puder testar eh manda um parecer se tá rolando a parte do do cliente ali. As interações de biometria, documentoscopia. Eu fiz uns testes ontem para você fazer um ajuste e agora aparentemente tá OK. E é isso.

**Mariana Munari:** Da minha parte, eu tô seguindo com os problemas do sniper, principalmente os problemas que estão chegando no canal de rollout, pessoal de formalização e comercial. Aí eu tô focando agora mais cedo em dois problemas novos que surgiram, que é da parte de contrato também que não tá sendo emitida.

**Gustavo Bertolino:** É,

**Mariana Munari:** Yeah.

**Gustavo Bertolino:** acho que isso aí é mais envolver o pessoal lá de de BSP Lance, tá?

  
  

### **00:01:25**

  

**Gustavo Bertolino:** o long la manager ô Mário, para ver o que que tá acontecendo ali. Pelo que eu vi, tá aguardando o pagamento, tá num status ali de aguardando o pagamento dentro da etapa de desembolso, tá? Acho que é bom chamar o pessoal para entender porque que tá travado. E essa encode review eh precisa de alguma validação ali para dar

**Mariana Munari:** Sim, sim.

**Gustavo Bertolino:** continuidade?

**Mariana Munari:** Se você conseguir validar se tá chegando certinho os o tipo de

**Gustavo Bertolino:** operations,

**Mariana Munari:** produto e opera e operation.

**Gustavo Bertolino:** né?

**Mariana Munari:** Eu fiz o teste.

**Gustavo Bertolino:** Em todos em todos os em todos os widgets precisa verificar isso,

**Mariana Munari:** Sim, seria bom.

**Gustavo Bertolino:** tá?

**Ronaldo Dias:** E Mari, essa que tá em development da lápis travadas do Income skip income skip validation, elas são as de top ou você eh você tá vendo ou deveria ser NR?

**Mariana Munari:** Sim. Eu tô

**Ronaldo Dias:** Não, a gente aqui, né?

**Mariana Munari:** vendo, eu até mandei pro Fernando para ter certeza se tinha um problema do lado deles, mas aí o Lucas tá mandando mensagem para mim também sobre isso.

  
  

### **00:02:30**

  

**Ronaldo Dias:** Mas acho que aqui só desculpo, tá? Na minha leitura. Eh, são só os vídeos de top que estão com esse problema. Aparentemente eu não vi nenhum caso de first low com esse cenário. Acho que a gente pode dar consultoria, mas ohip do problema deveria ser deles, tá?

**Mariana Munari:** Так.

**Renan Santos:** Ч.

**Gustavo Bertolino:** Até porque eles habilitaram esse skip de validação de de validação de de renda, né?

**Ronaldo Dias:** É, então foi mudança dele.

**Gustavo Bertolino:** Угу.

**Ronaldo Dias:** Só tá afetando top, então desculpo deles, tá?

**Mariana Munari:** M.

**Ronaldo Dias:** Eu tinha que a Tati até comentou que estavam vendo, eu tinha entendido que eram eles que estavam vendo. Eu vi aqui no Bard eh, qualquer coisa se precisar de apoio para bater o martelo no ownership do problema ali, deixa que eu dou um toque na galera lá, mas qualquer coisa passa a bucha pra frente, tá? Podemos ajudar sim, mas não é o eles deveriam olhar para isso.

**Renan Santos:** Bom,

**Mariana Munari:** Beleza.

**Renan Santos:** complementando, Tá, sempre que trouxerem no canal lá, ele sempre manda o link da ficha.

  
  

### **00:03:28**

  

**Renan Santos:** Na na no link da ficha dá para ver o top lá, tem o tipo de produto. Sempre que for top já marca alguém do time deles lá. Eles tem um ard de NRD, alguma coisa assim, já marca alguém no time deles para ajudar a nova investigação. Ship é deles mesmo para investigar um problema comum lá, tá? De de tá no bridge de top, eles têm que observar. Óbvio que eventualmente pode ser algo nosso, pode ser algo da lata, pode ser algo que a gente subiu, tem intersecções ali, tá? Mas na maior parte dos casos é alguma restrição específica do do produto deles, assim. M.

**Ronaldo Dias:** E e esses eu acho que eles esse da LAAP travado ali no step de income validation, eh eles eu entendi que NR já até descobriu o que tá rolando. Tá rolando uma mudança, vai ser necessario, uma mudança em risk, alguma coisa do tipo.

**Gustavo Bertolino:** Us

**Ronaldo Dias:** É porque tem alguma relação de não tá passando lápis, alguma coisa do tipo em algum processo ali.

**Mariana Munari:** M.

  
  

### **00:04:23**

  

**Ronaldo Dias:** Não, não. A Tati falou meio por cima, não sei tantos detalhes, mas eles já estão olhando porque tá uma galera travada aí. Acho que a grande maioria dos leap parou aí,

**Mariana Munari:** Sim. É beleza. É que eu tava tentando trazer uma análise para poder repassar também para ter certeza que não era aqui, né? Que não tinha nada aqui. Foi.

**Ronaldo Dias:** mas pode ficar tranquilo,

**Gustavo Bertolino:** É,

**Ronaldo Dias:** esse filho não é nosso não.

**Gustavo Bertolino:** é até legal envolvê-los porque eles já eles já dão o atalho, né, Mari?até do ponto vista de análise, porque esse fluxo eles eles habilitaram recentemente, né?

**Mariana Munari:** Uhum. Beleza. E aí minha parte é isso. Или

**Vinicius Rodrigues:** Boa. Eh, essa tese que já eh, a gente já tá atuando ali no proposo, né, pra gente passar a escrever os limitadores do novo subcurso. Então, basicamente a gente vai escrever no subcurso para e grayon. E a outra, essa tá flegada, na verdade, eu já posso tirar a flag.

  
  

### **00:05:24**

  

**Vinicius Rodrigues:** É, acontece que essa aí é para enviar os dados desse novo subcurso no evento. Aí eu fleguei enquanto a gente estava ainda debatendo de como deveria ser a estrutura e e decidindo a nomenclatura, mas agora posso seguir nela também.

**Ronaldo Dias:** V, deixa eu só aproveitar para morrer de certeza aqui. Eu vi uns OK da galera de Price lá na trado. Tem discussões lá ainda rolando. Eu não consegui acompanhar no detalhe ontem.

**Vinicius Rodrigues:** Não tá resolvida.

**Ronaldo Dias:** Что?

**Vinicius Rodrigues:** Então a gente vai seguir aquela estratégia definida na sexta, né? Eles vão ler da desse novo subrecurso e aí por isso que eles estavam inclusive acordando algumas nomencaturas para facilitar essa leitura do lado deles, né? Então eles queriam ter certeza de quais campos da LP iriam sobrescrever os limitadores que vêm na política de crédito.

**Ronaldo Dias:** E eles vão fazer o desenvolvimento, não vai ser,

**Vinicius Rodrigues:** Eu acho que acredito que sejam eles. Eles não comentaram nada com a gente, tá?

**Ronaldo Dias:** tá? Qualquer coisa eu comento lá para de certeza garantir que estão comprado com o nosso prazo também,

  
  

### **00:06:28**

  

**Vinicius Rodrigues:** É, vai. É, vou morrer, de certeza.

**Ronaldo Dias:** né?

**Renan Santos:** Mas eh,

**Ronaldo Dias:** Ка,

**Renan Santos:** mas pergunta lá, Vini mesmo, só para confirmar, porque o o Ronaldo quando sugeriuce, o pessoal estava aberto aers, tá? Só que aí era a liderança, não era os deves ali. Pode ser que eles tenham mudado de ideia nesse meio tempo, tá? Mas se eles não forem fazer,

**Vinicius Rodrigues:** Boa boa.

**Renan Santos:** tem que ser a gente. É bom mapear.

**Ronaldo Dias:** eles estão discutindo nomenclatura,

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** eu acho que eles talvez vão querer fazer, mas é importante a gente casar o prazo que só para garantir que não vai ter casamento das coisas.

**Renan Santos:** Perfeito.

**Ronaldo Dias:** A gente falou do prazo,

**Vinicius Rodrigues:** บ

**Ronaldo Dias:** tudo com eles, mas é bom morrer de certeza.

**Mariana Munari:** Gustavo.

**Gustavo Bertolino:** boa. Eh, aquela mexida com alteração para a gente não gravar adeptos quando já existirem ali num possível refluxo. Eu já eh coloquei ali em code review e também eh deixei ali explicado pro Edu, né?

  
  

### **00:07:29**

  

**Gustavo Bertolino:** o esse cenário que a gente eh pegou e o que nós alinhamos ali com a operação ontem, né, de não fazer essa gravação quando existirem débitos do lado da LAP, tá? Aí ele explicou ali uma questão de como ass eh funciona, né, do ponto de vista de fonte de dados ali. Eh, e aí eu até expliquei para ele a estratégia que a gente tem, né, nesse primeiro momento a gente não vai gravar para evitar possíveis duplicidades ali, porque a gente tem um um mecanismo frágil ali atualmente. E aí numa fase dois, a gente pensaria em eh mecanismos melhores, mais robustos para essa para essa verificação. E possivelmente também a gente cogitou de deixar isso centralizado num step de débito. Aí eu expliquei isso para ele e aí vamos seguir nessa estratégia, então, tá? Então tem essa tarefa,

**Mariana Munari:** Что?

**Gustavo Bertolino:** tem o a validação ali do botão WhatsApp que eu peguei agora para fazer a validação e os outros que eu vou que eu já tô cozinhando aqui para implementar também do lado do dos widgets. Isso.

  
  

### **00:08:44**

  

**Marcelo Rodrigues (Marcelinho):** Eh, bom dia, pessoal. Eh, a parte de factor ali, acabei vendo ali pro pessoal, né, para dar uma ajuda ali, né, do para para refinar ali o que que precisa ser feito. Então eles vão focar a princíp. ípio só na parte lá de um shadow mod, né? Aí como era, a gente fez fiz uma conversa ontem lá com o pessoal e aí ficou muito simples a solução dentro do autoectono e aí acabei puxando aqui duas tesques lá para lá da deles ali. Tá codificado já aqui. Tô colocando em staging para eles ajudarem a testar lá. E então no fim era era só spike, mas no fim já tá sendo feita pelo menos a parte ali do do esse shadow mode, tá? A segunda parte a gente vai poder ver com calma lá porque a ideia é de entrar só depois com Decision in service, tá? Essa é a ideia. Aí a gente vai ter que olhar com calma a parte do escalation que a gente não conversou ainda como é que vai funcionar setting ali com usando decisioning service inclusive, mas é isso que fica ainda faltando.

  
  

### **00:09:50**

  

**Marcelo Rodrigues (Marcelinho):** E do outro assunto lá do da parte de Trust, da quebra de políticas de Trust, já vi lá com Gustavo, né, para ele fazer, ele tá puxando já uns inner sources lá, então aquele ponto lá tá funcionando, Renan. Eu atualizei a doc lá certinho e eu falei para ele qualquer dúvida me chama aqui, mas eles já estão fazendo lá, tá? Acho que não era a gente aqui.

**Gustavo Bertolino:** Isso aí da separação dos steps lá de fazerem um fluxo separado.

**Marcelo Rodrigues (Marcelinho):** Exato. Uhum.

**Renan Santos:** E eles vão fazer orquestrador também, né?

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Beleza.

**Marcelo Rodrigues (Marcelinho):** Essa ideia aí vão vão avançando conforme vai eles vão pegando lá. Então já tem já fizeram lá da application. Aí daí eles ir elem pegando também até do próprio orquestrador. Eu não vejo algum problema porque é simples. Ali tem ali o e a gente pode orientar também fazer review ali mais de perto porque senão é mais uma coisa que a gente parar,

  
  

### **00:10:41**

  

**Gustavo Bertolino:** E aqueles e aqueles problemas de de

**Marcelo Rodrigues (Marcelinho):** né, para fazer.

**Gustavo Bertolino:** buscar o documento, aqueles filtros de resolvers autoecitance, a gente vai atacar isso também,

**Marcelo Rodrigues (Marcelinho):** Não, nesse assunto. Esse daí eu não sei como que ficou.

**Gustavo Bertolino:** não é? Não,

**Marcelo Rodrigues (Marcelinho):** Tá em sniper,

**Gustavo Bertolino:** tudo bem.

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** Pô, é outro, é outro ponto, é outro tema já, tipo, porque a gente mapeou isso eh ali do lado de alta lonas e isso

**Marcelo Rodrigues (Marcelinho):** Eu

**Gustavo Bertolino:** faz com que as steps fiquem travadas em error.

**Marcelo Rodrigues (Marcelinho):** entendi que é um item de tesque mesmo pro sniper. Foi criado já ou no gira.

**Renan Santos:** Vai ter intersecção aí, Marcelinho, porque esse problema acontece na na step que a gente vai deixar de usar ali o fluxo novo, que é a step de validation identity, né? A identity validation hoje ali é ali que tá rolando o problema. Eh, eu só não entendi a causa ainda, porque eu vi que a gente teve vários casos, a gente atendeu alguns separados, um a gente pegou uma causa X,

  
  

### **00:11:37**

  

**Gustavo Bertolino:** Porque Porque os filtros aplicados dentro de autoactilons estão

**Renan Santos:** outro não tem certeza.

**Gustavo Bertolino:** eh estão estão com problema. E aí a gente não consegue buscar os documentos por conta desses filtros, desses parâmetros que a gente que a gente passa atualmente,

**Marcelo Rodrigues (Marcelinho):** Ey\!

**Gustavo Bertolino:** tanto no documento do comprovante de renda como no documento de identidade. São, são parâmetros diferentes que tá ocasionando o mesmo tipo de um um o mesmo tipo de problema. Ele não consegue fazer o a busca ali e obter os documentos por conta desses filtros e aí ele não consegue nem chamar a validação automática.

**Renan Santos:** Ah, boa. Então não é, não vai ter relação mesmo, é separado, porque aí a gente tá falando antes do validation ainda,

**Marcelo Rodrigues (Marcelinho):** Uhum. Exato.

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** Ele vai mudar de ordem algumas coisas. A chamada acho que vai antecipar, mas continua com o mesmo problema. O como a gente não vai mexer mesmo, mas é um bom ponto. A gente precisa priorizar isso daí.

  
  

### **00:12:30**

  

**Marcelo Rodrigues (Marcelinho):** Eu não lembro se tem carro gira já.

**Gustavo Bertolino:** É o,

**Marcelo Rodrigues (Marcelinho):** Você lembra ali?

**Gustavo Bertolino:** eu acho que tem o card de que tá em onde, que é o meu card ali, inclusive que a gente a gente investigou,

**Marcelo Rodrigues (Marcelinho):** Acho que vale um direcionado, né? Ele é específico.

**Gustavo Bertolino:** mas a gente não não chegou num num desfecho, entendeu? Tipo, pelo que eu entendi, o Luiz respondeu lá que seria uma uma mexida do lado de AutoCilon mesmo nesses resolvers, nesses filtros de de busca de documentos.

**Marcelo Rodrigues (Marcelinho):** Isso que só para dar um contexto geral, né? Eh, a gente não tá fazendo, quando a gente chama, a gente não tá usando aquele conceito do da do, como é que chama lá? É o aquela intenção, né? A intenção de documentoscopia, né? Então, a gente não cria uma intenção de documentoscopia na hora que a gente tá fazendo upload das coisas. Aí o problema é que como é que a gente agrupa quais quando tem mais de um arquivo?

  
  

### **00:13:25**

  

**Marcelo Rodrigues (Marcelinho):** Como é que a gente agrupa falando que são esses arquivos aquientes à última análise? Porque pode ter refluxo, pode ter vários cenários. E aí eu não posso pegar os arquivos de refluxo e tal, preciso pegar só aquele último grupinho que fechou o pacote para mandar pra frente. É por isso que tem esse tratamento aí de tags ali dentro de de file, tá? E isso precisa ser revisto lá, que a gente fez lá para IA,

**Gustavo Bertolino:** Exato. Exatamente.

**Marcelo Rodrigues (Marcelinho):** só que tem esse problema lá que a gente não viu que tem um cenário ali que fica diferente.

**Gustavo Bertolino:** Porque é um problema que tá ali, permanece, pode acontecer a qualquer momento, eu acho.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renan Santos:** Boa.

**Gustavo Bertolino:** Aí eu não sei se é não sei a priorização disso,

**Renan Santos:** Eu eu é,

**Gustavo Bertolino:** tá, gente? A gente mapeou.

**Renan Santos:** eu não jogaria não jogaria pro sniper, Gustavo. Acho que como você já tá com contexto, mata essas aí que estão em andamento, que a gente conversou ontem da do do chat ali, e depois pode puxar essa pr resolução.

  
  

### **00:14:14**

  

**Renan Santos:** M.

**Gustavo Bertolino:** Boa. É, o Luiz já deu o caminho das pedras ali. Entendo que daria para seguir da forma como ele falou ali, de eh ajustar esses esses filtros ali no nos resolvers. Resolvers.

**Renan Santos:** Boa.

**Gustavo Bertolino:** É, são os o os métodos que fazem a busca ali do documento para então enviar paraa validação automática, tá? Só para não ficar uma sopinha de letras aqui.

**Renan Santos:** Beleza.

**Marcelo Rodrigues (Marcelinho):** Boa.

**Renan Santos:** Aí sugestão cedo agora porque você ainda vai puxar as outras tescas antes de puxar essa, mas já para deixar registrado alinhar com IA,né? que é um que é o uso da IAprincipalmente que iniciou esse fluxo aí e se jeituno ali por causa do Costa, tá? Aquela tela de tarefas que o comercial tem, ela faz algo parecido. o comercial consegue subir o documento do cliente eh sem intenção e a gente faz esse

**Gustavo Bertolino:** M.

**Renan Santos:** processo de eh registrar, vamos dizer assim, né, no para para trust lá via backofice também. Então você tem duas entradas ali, tem o backoffice e tem a IA.

  
  

### **00:15:12**

  

**Renan Santos:** Provavelmente,

**Gustavo Bertolino:** Ah.

**Renan Santos:** provavelmente o backofice não faz o processo que é a fase de anotar documento, as tags lá, se isso é feito pela IA,se isso já é feito em algum processo interno, daí tem que confirmar, talvez, talvez fácil, mas se a IAtagueia para depois eh finalizar a etapa aí da sequência, provavelmente o Becof não tá tagueando. Então vai ter sereamento com esses dois duas pontos de entrada, vamos dizer assim, né?

**Gustavo Bertolino:** Isso é esse é o problema. Eles estão fazendo el essas duas portas de entrada estão gerando eh tão

**Marcelo Rodrigues (Marcelinho):** Угу.

**Gustavo Bertolino:** gerando fluxos que tão com dados ali faltantes, sabe? E está honerando ali o a chamada em de validação em trust.

**Renan Santos:** Boa. Eu tava considerando que isso era pos dele já, né? já tinha passado para todo mundo. Certo. Uma boa.

**Gustavo Bertolino:** Digamos que sim.

**Ronaldo Dias:** Tem um pós dele importante. Galera, vocês vão discutir algum outro ponto ou posso roubar vez aqui?

**Marcelo Rodrigues (Marcelinho):** Pode falar.

**Ronaldo Dias:** Eh, turma, estamos We have a problem.

  
  

### **00:16:17**

  

**Marcelo Rodrigues (Marcelinho):** Vixe, o cachorro entrou na igreja ou gato subir no telhado.

**Ronaldo Dias:** O cachorro entrou na igreja, o gato subiu no telhado.

**Gustavo Bertolino:** É o é o balde de caranguejo.

**Ronaldo Dias:** Não sei como que essa eu não conhecia.

**Gustavo Bertolino:** Ninguém quer pegar.

**Marcelo Rodrigues (Marcelinho):** B

**Ronaldo Dias:** A do cachorro entrou no entrou na igreja, eu também não conhecia não. Só conhecia o gato subind no telhado. Mas que que acontece, galera? Deixa eu dividir aqui com vocês uma análise, tá? Eh, desde sexta-feira, eu acredito que sexta-feira a gente habilitou ou quinta-feira, mais pro fim do dia, a gente habilitou IQ externo, o público de Q externo para entrar na esteira, tá? Eh, aí talvez vocês tenham até mais contexto que eu se foi essa data mesmo, tá? Eu tô partindo do pressuposto porque foi quando eu observei o crescimento de volume ali, tá? Eh, a gente passou ter um boom de volume. Então, a gente saiu ali de uma média de 100, 140 leads aprovados em crédito e donos do veículo. Tá aqui eu tô filtrando e first low, tô tirando top aqui da lista, que top tá com esses BO de eh travado lá no no step de validação de renda, tá?

  
  

### **00:17:33**

  

**Ronaldo Dias:** Então aqui é só first flow. A gente na sexta-feira teve um boom, já começou um aumento, um incremento, a gente saiu de, sei lá, 140, 102 para 193 e ontem a gente bateu 247. Esse não é necessariamente o problema. O problema é que esse volume não chegou, não fechou pasta proporcionalmente. Então, eh, É, vocês terem uma escala de grandeza. Na quinta-feira passada entraram 102 leads, 27 fecharam pasta. Ontem 23 fecharam pasta. Pode ter uma maturação dessa safra ainda. Algum caso, alguns casos podem avançar ainda, não é fechado, mas parece que tá bem longe. A gente geralmente costuma ter os clientes avançando no mesmo dia pra etapa seguinte, tá? Posso depois até atualizar para ver se nesse período da manhã se o número mudou alguma coisa, tá? Mas segunda-feira já dava um indicativo parecido também, já foi um número próximo e ainda assim um pouco menor aqui. Eh, ontem gerou esse sinal de alerta porque foi o nosso maior volume de leads e pouco volume formalização. Olhando mais o detalhe, parece ser algo em escolha de proposta, porque a gente mudou de patamar de conversão de quem viu, quem tava na elegível o step de proposta para quem efetivamente escolheu.

  
  

### **00:19:00**

  

**Ronaldo Dias:** Até quinta-feira esse número era no geral superior a 30%, que era muito bom até um pouco acima do baseline deste antiga. E ele vem caindo. É 29, depois já foi para 22, 16, final de semana mais baixo, mas foi bem mais baixo aqui. E 23, 24% eh no dia de ontem. E aí ligou um sinal de alerta se a gente pode estar com algum problema ou com algum comportamento diferente. Fala aí, Renan.

**Renan Santos:** Eu acho que é,

**Ronaldo Dias:** Ou se mix.

**Renan Santos:** eu acho que vale investigar se tem algum problema. A gente modificou a tela de oferta recente em mente para usuário de Q especificamente ali, né? Eh, só que a gente mudou para ficar uma experiência parecida comest antigo. Então, não, nada muito diferente do que já acontecia com esses liv. Eh, eu acho válido investigar o problema, mas eu faria algum tipo de comparação, se a gente conseguir com a conversão dessa tela para esse superfíci de Qantigo.

**Ronaldo Dias:** Pode ser um mix.

**Renan Santos:** Eh, exato,

**Ronaldo Dias:** É.

  
  

### **00:20:04**

  

**Renan Santos:** porque é difícil porque lá você, bom, hoje a gente também tenta, mas lá você tem muito eh muito mais formas de você seguir com esse lead do que só pela tela, né? Então, não sei se olhar só a conversão de tela vai ser ideal, mas pegando quem acessa a tela, quem chega a acessar, que aqui eu acho que você pegou pelos pendings, né?

**Ronaldo Dias:** É, eu peguei aqui.

**Renan Santos:** Não necessariamente por quem viu,

**Ronaldo Dias:** É, é step, né? Steping step completed.

**Renan Santos:** boa. Porque esse usuário que tem Q, ele não é tão bem informado antes de chegar na tela de oferta sobre o desconto, sobre o valor descontado do IQ. E aqui a gente tá falando agora de aqui é basicamente o lead, seria basicamente o lead que informou IQ, né? Porque que não informou IQ entraria no mesmo bolo dos outros ali,

**Ronaldo Dias:** É, passa,

**Renan Santos:** que Exato.

**Ronaldo Dias:** passa direto junto com os outros.

**Renan Santos:** A gente não muda nada. Eh, pode ser que por ser o primeiro contato que esse tem com o desconto que a gente mostra na oferta seja o que tá causando, tá?

  
  

### **00:20:56**

  

**Renan Santos:** Isso é uma experiência que a antiga já faz. Eh,

**Ronaldo Dias:** Так.

**Renan Santos:** talvez um AB que a gente possa fazer eh tirar o eh tirar essa informação da tr de oferta. Esse da só vai descobrir o IQ porque a gente tava com essa dúvida se a gente coloca o IQ muito cedo ou mais pro final. Talvez se deixar mais pro final a gente converta mais do que deixar cedo ou de

**Ronaldo Dias:** É.

**Renan Santos:** nada.

**Ronaldo Dias:** ou só estamos empurrando o lead paraa frente. Acho que esse é um outro ponto.

**Renan Santos:** É isso. Mas é uma possibilidade, tá? causa causa com o momento em que a gente ligou ali pro pra entrada de leader aqui,

**Ronaldo Dias:** Eh, o o ponto que eu até perguntei ali, a gente tá pegando o dado de aquis, certo? Para exibir. Nesse caso,

**Renan Santos:** dado de acquisition.

**Ronaldo Dias:** a este antiga uso de acquisition, usa aquele proxy do bassen,

**Renan Santos:** Ela usa o de acquisition também.

**Ronaldo Dias:** tá bem?

**Renan Santos:** É, pode ser que eles tenham mudado ao longo do ano,

  
  

### **00:21:42**

  

**Ronaldo Dias:** Então a gente é,

**Renan Santos:** tá? Acho pouco provável, mas eles provavelmente usam o acquisition.

**Ronaldo Dias:** eu acho que menos provável porque acho que deve ficar só em catalor,

**Renan Santos:** Desculpa, na verdade lá no acquisition, porque lá a gente faz uma cópia pro core, então fica no core informação, mas não não passa por um tratamento,

**Ronaldo Dias:** mas é o é o mesmo que é o mesmo que mudado,

**Renan Santos:** é o mesmo dado.

**Ronaldo Dias:** tá? É só para garantir que a gente tá exibindo a mesma informação também, que aí vira uma comparação mais justa. Eh, vou tentar pegar isso. Eu tava perguntando se tinha anal porque facilitava o valor de analisar, né? Eu consegui até isolar quantos desses aqui são de e que quantos não são. Pode ser até que a gente tá com uma concentração maior de que

**Gustavo Bertolino:** É porque assim no no seu no seu recorte aí você tá incluindo todos, né? Não só IT, certo?

**Ronaldo Dias:** exato. É todo mundo.

**Gustavo Bertolino:** Você não consegue ter um,

  
  

### **00:22:25**

  

**Ronaldo Dias:** Eu não, eu não consegui diferenciar.

**Gustavo Bertolino:** você não tem, você não tem, você não consegue fazer um recorte pegando o que, o que motores seleciona, filtra ali. E você vê desses leads que tem IQ, em qual etapa eles eles pararam ali.

**Ronaldo Dias:** É que eu acho que o motor vai rodar só lá na frente, né? A checagem do IK de verdade

**Gustavo Bertolino:** Não, eu falo de habilitar leads com IK. Eles habilitaram essa eles habilitaram essa regra na entrada, né?

**Ronaldo Dias:** lá na PQ.

**Gustavo Bertolino:** Isso.

**Ronaldo Dias:** Ah, não, é que não tem uma marcação específica, ele só vem como elegível.

**Gustavo Bertolino:** M.

**Ronaldo Dias:** Vem só como elegível. Então eu teria que, sei lá, talvez consultar lá em Acquisition, ver que existe o IQ. para tentar segmentar esse público aqui. Foi o que eu pensei.

**Renan Santos:** Pode ser que tenha algum log, não sei. A gente implementou a tela agora pegando dado de acquisition para mudar a tela. Se nesse processo nosso ter algum log que específico só pro ID de Q ou algum log que informe o valor de Q que ele informou lá, a gente conseguiria tentar cruzar pelo datadog.

  
  

### **00:23:22**

  

**Renan Santos:** Acho que até a dúvida que é que é a arcatura Celina. Eh, só que não sei se tenta log, assim, log funciona bem para isso. Se for aí a buscando, tá? Pra gente ficar procurando na mão lá com base em log é mais complexo também,

**Gustavo Bertolino:** Ah.

**Ronaldo Dias:** Eh

**Renan Santos:** então é um pouco mais difícil. Eh, e aí pode ser que também tenha log de acquisition, só que da difícil de relacionar. Visto não tem como, mas daí tem que ter tipo um log que tem o ID do lead ID da LAP e eu cruzar esse LD ID com algum log de aquisition que tenha informado os dados de novo. Aí ela talvez consiga se os lisindo, aí ela talvez consiga,

**Ronaldo Dias:** eu não sei se vai Yeah. que existe um logando para todo lead e o payload inteiro que ela ris que ele recebeu ali. Eu acho menos provável ter um log desse tipo de coisa. É mais fácil pegar pela base lá do atorque a a réplica da base de acquisition.

  
  

### **00:24:12**

  

**Ronaldo Dias:** Sei lá que uso por CPF, tento fazer alguma coisa do tipo. Ah, tem uma aquisição ID mais fácil. daria para tentar pegar algo do tipo, porque essa é uma das possibil, tá? Eh, porque a gente até teve um volume maior de escolha de proposta, né? Só que tem menos gente chegando até o final de qualquer forma, tá? Eh, se a gente for ver em volume de assinados, a gente teve, por isso que eu queria pegar o quanto tá entrando de mix, porque a gente tá filtrando aqueles 18% de que tem o flag, mas eu não sei se tá vindo, sei lá, 90% IQ, 10% no IQ, sabe? Eh, porque a gente fechou sete ontem, beleza? Tem dias que a gente fecha sete também, cinco, tudo mais, mas assinados. Mas pelo volume mesmo, até pelo volume que escolheu proposta, era pra gente ter fechado mais em teoria, né? E aí eu tô vendo uma aprovação mais baixa lá em formalização, mas aí eu acho que é outro problema.

**Renan Santos:** É, tem tende a tende a afetar.

  
  

### **00:25:31**

  

**Renan Santos:** É isso, é outro problema, mas pode ser de Q mesmo, né? Tem uma conversão mais baixa,

**Ronaldo Dias:** Eh,

**Renan Santos:** talvez por algum outro tipo de problema.

**Ronaldo Dias:** outros problemas, não sei. Pode ser, pode ser. Mas pelo que eu peguei aqui, tem até alguns casos que para mim só eram um pouco estranhos. Eh, o F divergente, tá resolvido isso aqui em teoria, né? Que que a gente ainda nega?

**Renan Santos:** Não temos campo para preenchimento do endereço de licenciamento.

**Gustavo Bertolino:** É, a gente tem só o campo para atualizar o F, não para atualizar o endereço, né?

**Renan Santos:** Não, mas não existe endereço licenciamento.

**Ronaldo Dias:** endereço só o F,

**Renan Santos:** É o F de licenciamento.

**Gustavo Bertolino:** Ah, então

**Renan Santos:** É só o F mesmo. Mas tem tem esse campo,

**Ronaldo Dias:** mas é,

**Renan Santos:** tá?

**Ronaldo Dias:** então aí teve duas negativas por conta disso. Eh, um pendenciado aqui. Beleza. Ó, aqui eles já pendenciaram o F divergente.

**Renan Santos:** é que tem uma divergente,

**Gustavo Bertolino:** É

  
  

### **00:26:35**

  

**Renan Santos:** aliás,

**Ronaldo Dias:** Esse aqui jogou comercial.

**Renan Santos:** tem a UEF divergente do fornecedor, que essa a gente resolve aqui. É erro nosso,

**Gustavo Bertolino:** Boa noite,

**Renan Santos:** tem que ter recálculo de oferta e tal. O único problema é se não puder recapular a ofert. A gente faz isso de forma automática, mas tem a opção para selecionar o F.

**Ronaldo Dias:** E aí vem uma dúvida, será que não daria? Porque a gente liberou edição pro comercial agora via CJ TS. Se a gente prendenciasse,

**Renan Santos:** São do quê?

**Ronaldo Dias:** poderia, não poderia ir pro comercial, o comercial recalcula da da oferta,

**Renan Santos:** Mas que edição que a gente liberou pro comercial no Ah,

**Ronaldo Dias:** escolha da oferta.

**Renan Santos:** sim, recalcula. Se selecionar a oferta, recalcula. Mas o recálculo de automático é só trocar o F,

**Ronaldo Dias:** Tá ver.

**Renan Santos:** ele recalcula automático. Pode acontecer dá um erro. Se for esse o caso, beleza, a gente teria que investigar porque que deu erro no recálculo, mas a gente fez o esquema que você troca o F, clica em salvar, ali é o F, né?

  
  

### **00:27:27**

  

**Renan Santos:** Ele vai salvar em asset e já recalcular a oferta. Talvez eles não tenham entendido que funciona dessa forma.

**Ronaldo Dias:** Eh Ja.

**Renan Santos:** Aí é o por isso que eles estão rejeitando e não deveria. Isso considerando que é o F de fornecedor, tá? eh, divergente no fornecedor. Se for o F do que o cliente do que o cliente tem que trocar de fato, tá incorreto e o cliente tem que decidir, aí você tem a questão de voltar pro comercial, pro comercial entrar em contato com o cliente para ver se ele quer seguir com ela incorreta, porque se ele for fazer a transferência aí praticamente não dá para fazer, porque a gente tava com sete dias de prazo,

**Ronaldo Dias:** Não dá tempo,

**Renan Santos:** é,

**Ronaldo Dias:** né?

**Renan Santos:** é algo que não deve dar tempo. Eh, aí teria que confirmar,

**Ronaldo Dias:** Mas aí eu cairia no comercial, né?

**Renan Santos:** tá isso.

**Ronaldo Dias:** Deveria o processo certo deveria cair nesse caso. Deveria cair no comercial não informalização.

**Renan Santos:** Mas esse pendenci,

**Ronaldo Dias:** Se eu processo

  
  

### **00:28:10**

  

**Renan Santos:** esse pendenciado ali de baixo, ele é o processo certo. É restão Fendenciado, vai pro pro comercial preencher o endereço mesmo, que daí é diferente,

**Ronaldo Dias:** que é isso?

**Renan Santos:** tem que trocar a UF mesmo. Aí é o cliente informar, eu acho qual que é o F, ou o cliente falar que vai transferir, uma coisa assim. E para um desses cenários, o comercial conseguiria preencher endereço, tá?

**Ronaldo Dias:** É, então eu acho que vale a gente dar uma reforçada de novo lá, Renan, para ver, porque eh talvez tem coisa que a gente adicionou que agora dá para contornar e acho que a gente talvez desenha esse processo desse caso do recálculo, se for o caso, ou já tá funcionando. E essa da UF, cara, os caras estão negando ainda, a galera tá negando ainda. Então esse é um outro motivo. A gente aprovou pouco ontem, ficou muito item na fila e e quando eles foram dando vazão no que tava na fila, eh, acho que eu cheguei até a conversar com alguém ontem, foi com o Renato, foi com o Renato, eu acho.

  
  

### **00:29:09**

  

**Ronaldo Dias:** A gente tá comitando, chegou a ter 11 itens na fila em dado momento. A gente viu a fila até aumentando durante o dia.

**Renan Santos:** Ah, foi comigo.

**Ronaldo Dias:** Foi com você?

**Renan Santos:** Так.

**Ronaldo Dias:** 14, né? Então isso, a gente viu a fila aumentando até eh depois, tipo, essa fila não converteu, tipo, ela negou e tá negando bastante, se a gente for ver hoje, deixa eu só garantir que eu tô atualizado aqui.

**Renan Santos:** Boa.

**Ronaldo Dias:** É, eles ajeitaram seis já.

**Renan Santos:** Eu acho que dá para fazer eh nessa altura nome, acho que dá para fazer uma daily com eles ali uns 15 minutinhos, só para falar da planilha, porque quando a gente vai fazer aquela semanal, tem tanto assunto que a gente esquece de passar, cara, por essa questão. Não esquece, né? Não dá tempo mesmo que a gente tá falando de outras coisas.

**Ronaldo Dias:** Eh

**Renan Santos:** Eh, acho que a gente foca muito em melhoria e pouco nos problemas que a gente tem agora.

**Ronaldo Dias:** Так.

**Renan Santos:** M.

**Ronaldo Dias:** os que aconteceram ali, não erro operacional pode ser, mas acho que pode ser problema de treinamento mesmo da galera que não tá acostumada.

  
  

### **00:30:04**

  

**Ronaldo Dias:** A gente até questionou a Tati, a Tati perguntou para eles se são as mesmas pessoas, se são pessoas diferentes, já era pra galera tá treinada dessas paradas.

**Renan Santos:** Acho que nem só para ver se é isso, né? Mas para ver se tem alguma oportunidade nossa, sabe?

**Ronaldo Dias:** É.

**Renan Santos:** com alguma feature que a gente não esqueceu e ou não tá funcionando como completamente como deveria ou se é só realmente a galera não sabe como tá funcionando, tá? Talvez a tal que a gente falou,

**Ronaldo Dias:** Sim.

**Renan Santos:** cara, a gente foi mexendo no layout, fazendo uns recordes ali que a gente não concordou e a gente aceitou o débito de o layout eh talvez não é não tá o mais claro possível, mas talvez seja o momento de voltar, tá? Um exemplo, pessoal de pessoal de formalização mesmo, ele sugeriu deixar todos os campos numa tela só. A gente tava indo num caminho tipo, ah, uma aba de garantia, você tem algumas coisas, na aba tal tem umas coisas. Eles falaram: "Pô, é melhor colocar para nós colocar tudo num aba só, tudo que for editável de campo, sabe? Que daí já muda um pouquinho a pegada que a gente estava fazendo." Então,

  
  

### **00:30:58**

  

**Renan Santos:** talvez vale fazer um estudo desse para simplificar.

**Ronaldo Dias:** Uhum.

**Renan Santos:** Ele falou assim, a aquele aquele caso que passou um ikinido,

**Ronaldo Dias:** Ela esqueceu de abrir a

**Renan Santos:** que a pessoa não marcou, é porque ela esqueceu mesmo. Ela sabia que é era a própria Thaís.

**Ronaldo Dias:** aba.

**Renan Santos:** Ela sabia e ela esqueci.

**Ronaldo Dias:** Sim. Não, belê. Vou tentar cruzar essa parte. Voltando só para os problemas, né? Então, esses dois pontos. Vou voltar a cruzar essa parte do do dos dados eh, pro topo do funil e aí pedir pro Zé para ele conseguir como é que isso se comporta na esteira antiga, porque eu não sei como constar. E mas mais para garantir que e o Raul tá rodando uma análise com o Cloud nas gravações para ver se também identifica alguma coisa. Ele já viu uma queda de conversão lá também, então tá batendo tipo de não é um problema de não estar vendo a tela. O page viw está rolando, né? De page viiew para quem segue tá menor também, então pode ser que a gente descubra já algo ali, tá? Beleza? Qualquer coisa, grito vocês aí se descobrirá algum indicativo de mais algum algum algum problema, alguma coisa do tipo.

**Renan Santos:** Boa. Fechou.

**Ronaldo Dias:** Belê. E preciso fugir pra próxima. Ja.

**Renan Santos:** É, vou todo mundo imagino que terminou os cursos lá, tá? Mas só relembrando, era até ontem o prazo e o último curso ali.

**Renato Filippelli:** M.

**Renan Santos:** Então, só reforçando. Se não tiverem feito ainda, tá tá disponível lá, tá? Porque eu não fiz se tô fazendo nada. Valeu,

**Gustavo Bertolino:** Valeu, pessoal. Bom trabalho,

**Mateus Alcova:** Valeu, galera.

  
  

### **A transcrição foi encerrada após 00:32:41**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr