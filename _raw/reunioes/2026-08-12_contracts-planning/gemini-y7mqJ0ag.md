# **ð Observações**  

 ago. 12, 2026

## **\[Contracts\] Planning**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Planning](https://calendar.google.com/calendar/event?eid=M2tjOTdwdGNjMTZ2c2ZuZW1namZuNDlrMXNfMjAyNjA4MTJUMTgwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?usp=drive_web&tab=t.xdokawo3zvfr) 

  
  

### **Resumo**

Debates sobre ciclos de crédito e arquitetura de sistemas definiram fluxos operacionais e validações de contratos.  
  
**Gestão do Ciclo CCB**  
O sistema encerrará o ciclo da Cédula de Crédito Bancário quando o contrato expirar sem assinatura ou for quitado. Ajustes na arquitetura visam garantir a consistência jurídica dos dados.  
  
**Testes e Infraestrutura Técnica**  
Testes móveis confirmaram sucesso na interface após superação de problemas de emulação. A migração do endereço do gravame está avançando, apesar de desafios na aprovação técnica.  
  
**Governança de Contratos**  
Problemas com o preenchimento incorreto de variáveis exigem monitoramento contínuo para a integridade dos dados. A responsabilidade por alterações em modelos de contrato pertence exclusivamente à área de negócio.

  
  

### **Próximas etapas**

  - \[Guilherme Malinski\] Alinhar CCB mãe: Verificar regras de negócio para encerramento de CCB mãe com o time de cartões e alinhar cenários de vencimento e renovação.
  - \[Guilherme Malinski\] Agendar discussões CCB: Agendar reuniões com os times responsáveis (produtos e técnicos) para discutir o ciclo de vida da CCB mãe e os processos de desalienação.
  - \[Guilherme Malinski\] Priorizar aprovações PR: Auxiliar na priorização da aprovação das solicitações de pull request (PRs) junto ao time de banquinho para evitar bloqueios na entrega do endereço de gravame.
  - \[The group\] Estudar DocuSign: Realizar um estudo sobre a DocuSign como alternativa para assinatura de contratos, avaliando funcionalidades e viabilidade técnica.
  - \[Renato Filippelli\] Bloquear cadastro templates: Implementar o bloqueio na API de cadastro de templates para garantir que apenas pessoas autorizadas realizem alterações, evitando inconsistências nas variáveis contratuais.
  - \[Guilherme Malinski\] Comunicar Tati: Repassar orientações e documentação de contrax para Tati. Informar que ela pode solicitar suporte caso necessário.
  - \[Guilherme Malinski\] Agendar acompanhamento: Marcar reunião sobre ciclo de vida para estabelecer processo de acompanhamento com a equipe.
  - \[Guilherme Malinski\] Abrir card: Criar card para o time de components reportando o problema nos campos de validação.
  - \[Henrique Luiz Sousa\] Priorizar validações: Verificar a priorização do problema dos campos de validação pela equipe responsável.
  - \[Henrique Luiz Sousa\] Enviar link: Encaminhar para Guilherme o link para a abertura do card de chamados via slack.

  
  

### **Detalhes**

  - **Testes em Dispositivos Móveis**: Natan Rodrigues De Oliveira reportou sucesso ao rodar a experiência de benefícios pelo seu celular, superando problemas de emulação que impediam cliques na interface ([00:02:55](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.tq526zzdbu0i)). Discutiu-se que o acesso ao ambiente de \*stage\* é público e não requer VPN, o que facilita os testes, embora tenha havido incerteza sobre a eficácia do emulador, que, segundo Renata Dias Batista, apresenta falhas ao bloquear cliques em determinados dispositivos ([00:05:44](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.y9yr8wi67cus)).
  - **Ciclo de Vida da CCB Mãe**: Guilherme Malinski levantou a necessidade de mapear o ciclo de vida da Cédula de Crédito Bancário (CCB) Mãe, abrangendo cenários como "inspirado", "cancelado sem assinatura" e o direito de arrependimento após o pagamento ([00:06:42](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.ym80jb87yatl)). Ficou estabelecido que o sistema deve encerrar o ciclo quando o contrato expirar sem assinatura ou após a quitação, sendo necessário investigar como tratar contratos de longo prazo (ex: 60 meses) caso haja faturas pendentes ([00:07:52](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.4iphpmbmabtr)). A estratégia definida é reagir ao evento de colaterais, que sinaliza a baixa do gravame, para então realizar a baixa da CCB ([00:08:57](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.c5o8odgxqzor)).
  - **Estrutura de Alinhamento entre Times**: Renato Filippelli sugeriu a criação de uma \*squad\* temporária com representantes de cada área para evitar gargalos e garantir alinhamento, visto que o tema envolve times como Gravame e Collection ([00:09:56](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.hpptootqfafe)). Guilherme Malinski informou que propôs à Gabi uma reunião diária ou semanal com o time do "banquinho" para acompanhar a evolução do produto e garantir o contexto técnico necessário ([00:10:56](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.smnd8tvgx90t)). Henrique Luiz Sousa reforçou que é vital a participação de pelo menos um ou dois representantes técnicos nessas discussões para assegurar a consistência do produto ([00:12:06](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.mhaihtbqwjng)).
  - **Arquitetura e Reação a Eventos**: Houve uma discussão técnica sobre se o sistema deve reagir a eventos externos ou disponibilizar uma \*Application Programming Interface\* (API) para processamento. Henrique Luiz Sousa questionou a necessidade de garantir a ordem correta de operações conforme exigências jurídicas, sugerindo que a arquitetura atual de reação a eventos pode precisar de ajustes para garantir escalabilidade e consistência, evitando que a CCB fique em estado inconsistente ([00:13:20](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.tic1o5joiqze)).
  - **Propriedade e Contexto da CCB Mãe**: O grupo debateu a responsabilidade pela criação e manutenção da CCB Mãe. Renato Filippelli e Henrique Luiz Sousa enfatizaram que, embora as regras de negócio possam vir de outras áreas, a equipe deve ter contexto pleno sobre a construção da ferramenta, pois a implementação reside no repositório deles ([00:15:44](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.dz9q6r8r6z0r)). Guilherme Malinski, que assumiu a demanda recentemente, expressou que a falta de contexto inicial dificultou o manejo, mas comprometeu-se a liderar a organização das agendas para garantir que o time tome posse do conhecimento necessário ([00:17:32](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.rhsuqdoapyae)) ([00:21:27](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.w0vhpewrdja2)).
  - **Adequação da Nova Arquitetura de Auto Equity**: Guilherme Malinski relatou que a adequação da nova arquitetura de \*auto equity\* em \*Contracts\* está em fase de finalização, com entrega prevista até o final da semana. Renata Dias Batista e Natan Rodrigues De Oliveira confirmaram que, para o caso de consignado, os passos pendentes serão entregues no prazo, enquanto Renato Filippelli esclareceu que a parte de \*auto equity\* está dependente de refinamentos de produto e não será entregue em produção nesta semana ([00:22:11](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.4lgkv1r0qzo2)).
  - **Migração de Endereço de Gravame**: Maicon Barbosa Fiuza atualizou o progresso da migração do endereço do gravame para a \*fintech\*, com previsão de conclusão para esta semana. O principal impedimento atual é a dificuldade em obter aprovações de \*pull requests\* junto ao time do "banquinho", devido à ausência de aprovadores designados, ponto que Guilherme Malinski se prontificou a ajudar a priorizar ([00:24:12](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.ctth8ut1l5t8)).
  - **Mapeamento de Fluxos Clixi 1.9 e Home**: Guilherme Malinski informou que o mapeamento de fluxos que utilizam a versão 1.9 do \*Clixi\*, sob responsabilidade de Renato Filippelli, teve seu prazo estendido para duas semanas devido à carga de reuniões. Em relação ao fluxo de \*home\*, o mapeamento inicial com Jéssica e Susana indicou a necessidade de uma revisão técnica com Ronaldo para entender a complexidade da esteira atual e avaliar se será necessária a integração de um novo fornecedor de assinatura, dado o uso de múltiplas aplicações como \*DocX\* e \*WebMerge\* ([00:26:20](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.gq7faxajbgwr)).
  - **Alternativa para Assinatura de Contratos**: Henrique Luiz Sousa propôs um estudo para incluir um segundo fornecedor de assinatura, como o \*DocuSign\*, para redundância caso o \*ClickSign\* fique indisponível, seguindo o modelo já adotado na biometria com \*Único\* e \*Sera\* ([00:29:53](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.q7fqhfko020i)). O time concordou em realizar um estudo técnico para avaliar se o novo fornecedor suporta os requisitos de \*templates\* e gestão de assinaturas necessários ([00:31:14](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.4k0ikckv1yza)).
  - **Validação de Variáveis e Prevenção de Erros**: Guilherme Malinski destacou o problema de contratos emitidos sem o preenchimento correto de variáveis, que gerou incidentes passados em consignado ([00:32:22](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.eftt5oil9brk)). Natan Rodrigues De Oliveira sugeriu a criação de mecanismos de monitoramento ou \*diff\* entre variáveis cadastradas pela \*Business Unit\* (BU) e as esperadas pelo \*template\* ([00:33:30](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.t4lxx89uaxv)). Ficou decidido que Henrique Luiz Sousa e Renato Filippelli implementarão um bloqueio para cadastros incorretos, protegendo a operação enquanto o time técnico assume a garantia da integridade desses dados ([00:36:18](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.n9hl09b6u0dd)).
  - **Responsabilidade por Ajustes em Template**: Foi esclarecido que a exclusão ou alteração de campos em \*templates\* de contrato é responsabilidade da \*Business Unit\* (BU) e não da equipe de engenharia ([00:38:33](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.bcs1ltzf05gm)). Natan Rodrigues De Oliveira reforçou que, embora a equipe cuide do objeto e do envio ao fornecedor, a responsabilidade pelo conteúdo jurídico e pelo preenchimento das variáveis pertence à área de negócio ([00:39:26](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.jwmqwtb0jjrs)). Guilherme Malinski alinhará este procedimento com a Tati para garantir que as alterações sejam feitas corretamente pelo lado do negócio, sem sobrecarregar a engenharia ([00:40:23](https://docs.google.com/document/d/1JI1sBCsBfwulVPrRjaKkeQvsx-gglI1Bqihy7mqJ0ag/edit?ouid=108913238464406425154#heading=h.tti3qfcpragp)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=cqc0HWIKn99o7p19Mu7gDxIQOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 12, 2026

## **\[Contracts\] Planning - Transcrição**

### **00:02:55**

  

**Natan Rodrigues De Oliveira:** Alô, alô.

**Renato Filippelli:** Ei, M.

**Natan Rodrigues De Oliveira:** Bom,

**Renato Filippelli:** Beleza,

**Natan Rodrigues De Oliveira:** certinho.

**Renato Filippelli:** você

**Natan Rodrigues De Oliveira:** Pessoal do orquestrador já começou a fazer os nossos eventos lá.

**Renato Filippelli:** tá refinando agora. Acho que vai ficar mais ou menos final de semana.

**Natan Rodrigues De Oliveira:** Entendi. Achou.

**Renata Dias Batista:** E pessoal,

**Renato Filippelli:** Hallo

**Maicon Barbosa Fiuza:** Yeah.

**Natan Rodrigues De Oliveira:** E aí,

**Renato Filippelli:** M.

**Natan Rodrigues De Oliveira:** futura? Ai, meu Deus.

**Henrique Luiz Sousa:** Tarde

**Maicon Barbosa Fiuza:** Так.

**Natan Rodrigues De Oliveira:** Tá.

**Henrique Luiz Sousa:** Só

**Natan Rodrigues De Oliveira:** Renata, eu eu consegui rodar pelo meu pelo meu próprio celular a a experiência de benefícios. Lembra que tava dando pau no meu navegador, que não conseguia clicar quando eu fazia emulação?

**Renata Dias Batista:** Uhum. Sim.

**Natan Rodrigues De Oliveira:** Aí eu consegui rodar pelo meu próprio celular.

**Renata Dias Batista:** OK.

**Natan Rodrigues De Oliveira:** Eu realmente não sabia que dava para acessar pelo celular a o RL de stagion, por

**Renata Dias Batista:** Uhum.

  
  

### **00:05:44**

  

**Natan Rodrigues De Oliveira:** exemplo.

**Renata Dias Batista:** Diferente. É. Pois vou ver aqui. Mas eh o meu continua dando para clicar

**Natan Rodrigues De Oliveira:** É, né?

**Renata Dias Batista:** normal.

**Natan Rodrigues De Oliveira:** Deve ser algum bug no meu emulador aqui.

**Renata Dias Batista:** Pode ser. Yeah. Yeah.

**Renato Filippelli:** É bom ou ruim testar no celular? Não entendi. No começo achei que era bom, mas agora tô achando que é

**Natan Rodrigues De Oliveira:** Ah,

**Renato Filippelli:** ruim.

**Natan Rodrigues De Oliveira:** então eu testei no celular porque pelo emulador tava dando pau, só que eu fiquei surpreso porque a gente, eu consegui acessar a nosso URL de stage pelo meu celular, tipo, sem precisar de VPN nem nada, sabe?

**Renato Filippelli:** ela é pública. É o mesmo endereço de Prod, só que Stage.

**Natan Rodrigues De Oliveira:** É, então não sabia não.

**Renato Filippelli:** Sim.

**Natan Rodrigues De Oliveira:** Mas que bom, né? Dá para testar.

**Henrique Luiz Sousa:** Так.

**Renata Dias Batista:** É porque quando a gente tá testando o mobile e especifica algum um device, aí ele trava e não deixa a gente clicar na tela, sabe?

  
  

### **00:06:42**

  

**Renata Dias Batista:** não funciona o emulador direito. Aí como eu só redo para poder simular os tamanhos,

**Natan Rodrigues De Oliveira:** Eu

**Renata Dias Batista:** o meu funciona clicando. E aí como o Natã já tinha mostrado para ele que ele poderia ficar preguiçoso ali, ele me dis não também não. E aí não conseguiu, né? Aí foi pelo celular. Amen.

**Natan Rodrigues De Oliveira:** fui pelo celular.

**Guilherme Malinski:** E aí, galera, bele?

**Natan Rodrigues De Oliveira:** Bom,

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Bom,

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** bora lá, então. Só deixa eu responder uma coisa aqui.

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** Bom, eu mandei lá na trad pro pessoal sobre a sobre aquela query que o pessoal roda no Rash, tá? que aí a gente não tem muita visibilidade dela e aí eu tô esperando alguém dar uma resposta sobre ela ali, tá? Já alertei também sobre o os eventos que o time vai precisar emitir lá de coláteros pra gente poder encerrar a CCB mãe aqui do nosso lado. E aí fica pendente pra gente fazer o ciclo de vida da CCB mãe aqui do nosso lado, tá?

  
  

### **00:07:52**

  

**Guilherme Malinski:** Para aqueles cenários que a gente precisa mapear do pós-pagamento, que daí é o dos 7 dias lá, que é o que ficou faltando, pelo que eu vi, tá? Beleza? Aí eu fico com dúvida só do se tem algum outro cenário que eu preciso mapear aqui, tá? Eu tenho os dois cenários que são antes da assinatura do cliente, que eu já comentei que é o inspirado e o cancelado sem assinatura. Vai ter esse cenário que é quando o cliente recebe o pagamento e ele solicita o direito de arrependimento lá.

**Natan Rodrigues De Oliveira:** Yeah.

**Guilherme Malinski:** E aí a gente vai precisar encerrar essa CCB mãe caso ele esteja nesse nesse bolo aí. Também tem algum outro cenário, Nat? Não sei se sabe de mais algum.

**Henrique Luiz Sousa:** Eh, inspiração por tempo. Será que a gente precisa tratar ou fazer alguma coisa?

**Guilherme Malinski:** Ah, esse eu comentei, é quando inspira a partir e é a inspiração sem o cliente ter assinado o contrato,

**Henrique Luiz Sousa:** Ah.

**Guilherme Malinski:** tá? Que daí é definido é definido que quando esse contrato inspirar ali sem assinatura do cliente, a gente vai encerrar o ciclo da de vida dessa CCB mãe, além da de cancelar filhote ali também paraa assinatura.

  
  

### **00:08:57**

  

**Henrique Luiz Sousa:** Tá. Mas e no cenário onde Eu fiz a fiz o o empréstimo, eu quitei o empréstimo e aí a minha CCB tem, sei lá, 60 meses, é 5 anos. Depois de 5 anos, como que eu trato a CCB?

**Guilherme Malinski:** Ah, boa. É, tem mais esse aí também. Boa. Esse aí eu vou ver lá com a Gabi,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** que a Gabi já tinha falado até que ia puxar com o time de cartões lá uma alguma regra para poder definir. A gente já tenta fazer junto.

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Tem mais essa mesmo, tá? Deixa eu anotar aqui só para não esquecer.

**Henrique Luiz Sousa:** Ne.

**Renato Filippelli:** A gente pode cancelar CCCB CCB mães por conta própria. Não depende de Gravame e outras avaliações, contrato em LAN. A gente é só é reagido, né, ou

**Guilherme Malinski:** Eh, depois que o cliente já assinou,

**Renato Filippelli:** não?

**Guilherme Malinski:** a gente vai poder encerrar o ciclo de vida da CCB mãe quando vier o evento emitido lá de coláteros, que tá podendo fazer a baixa do gravami também.

  
  

### **00:09:56**

  

**Guilherme Malinski:** Então ele já vai ter essa regra de negócio do ciclo de vida lá dentro de coláteros.

**Renato Filippelli:** Tá. Aí no caso de CCB mãe 5

**Guilherme Malinski:** É, esse daí eu não mapei, tá?

**Renato Filippelli:** anos,

**Guilherme Malinski:** Esse a gente tem que ver qual que vai ser a regra de negócio lá que o time tá esperando para quando chegar na data de vencimento, a garantia ainda tá alinada, acreditas? E vai vencer.

**Renato Filippelli:** e no cenário que gravando

**Guilherme Malinski:** Bom, pensando num cenário assim, né, que pelo que eu lembro a Gabi comentou, vai ter um cenário que é assim, ele a CCB mãe dele vence em 60 meses, só que ele tá com parcela ou com cartão em uso. É um cenário que pode acontecer. E aí ela comentou que a gente faria uma renovação dessa CCB mãe ali, porque a gente não ia poder encerrar, porque ele tá com uma fatura pendente para pagamento. Vai ter toda essa estrutura rodando ali ainda.

**Renato Filippelli:** Posso dar uma sugestão que eu tô sentindo aqui?

**Guilherme Malinski:** Pode.

**Renato Filippelli:** Acho que esse tema específico a gente precisaria juntar uma pessoa de cada time,

**Guilherme Malinski:** É, então,

  
  

### **00:10:56**

  

**Renato Filippelli:** cara.

**Guilherme Malinski:** mas é o que eu ia fazer que o Leandro não tá hoje. O Zaka, ele, o Zaka que tá assumindo toda essa, esse desenho ali junto com o Edu Costa, que assim foi muito bagunçado, tá?

**Renato Filippelli:** Não, mas eh não, tudo bem, mas assim, a trazer para cá esse contexto que depende de alinhamento com outros times, acho que vale a pena a gente montar uma squad temporária, a os principais de cada time ali e e a e esse essa squad com eles a parte rodar esses processos, porque se a gente pegar uma parte aqui que depende do time de lá, que vai depender de outro time, a gente vai ficar nisso aqui, não vai sair do lugar, cara. Uma sugestão que eu dou aqui, não sei se faz sentido para vocês.

**Guilherme Malinski:** А Eu dei uma sugestão pra Gabi ontem na agenda que eu fiz lá com o time de do banquinho pra gente tentar puxar uma daily, tá? ou uma semanal pra gente poder tocar, porque além desses ajustes que eles estão fazendo paraa evolução desse produto, a gente precisa acompanhar também o que que eles estão fazendo para se a gente for precisar assumir alguma What? ajuste alguma manutenção futura depois a gente já começar a ter esse contexto, tá? Eu já dei a sugestão para ela lá pra gente puxar, tá?

  
  

### **00:12:06**

  

**Guilherme Malinski:** Ela ficou de puxar já essa agenda pra gente acompanhar. Além da gente precisar acompanhar o rollout da CCB mãe, tá? Então ela serviria para isso também, para se ter algum problema, a gente tá todo mundo junto e já já resolve junto o

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** problema.

**Henrique Luiz Sousa:** acho que esse a gente tá num momento ainda de entender a solução, mapear todos os cenários possíveis, caso de borda e tudo mais, né? Eh, é importante a gente ter ter agendas junto com eles ali para participar dessas discussões. E aí não precisa ser o time todo, mas pode ser pelo menos um ou dois representantes do time, né? E entender se entender como que ficam os escopos, né? Dependendo do da forma como ficar. Tipo, eh, para mim faz bastante sentido a gente cuidar da do ciclo de vida da nossa CCB. E na na no caso da inspiração por por tempo, a gente tem que garantir que ela não vai ficar inconsistente, tá? A responsabilidade de manter consistente a CCB é nossa. A gente não pode deixar outro produto, outra aplicação falar pra gente que a nossa CCB inspirou, né? Então, nesse cenário de tempo, pelo menos, a gente tem que eh tem que ter algum mecanismo aí para garantir.

  
  

### **00:13:20**

  

**Henrique Luiz Sousa:** Já as as outros pontos, eu entendo que a gente vai reagir a eventos externos, né? Então, uma vez que teve uma solicitação eh de para desalienar, a gente reage a isso e e altera do nosso lado também. Porém, eu vi uma mensagem da Raquel lá naquela tradicionou a gente, que ela fala que primeiro precisa cancelar a CCB para depois fazer a a desalienação lá, né, do do carro. Então, tem que ver com legal se se deve ser esse esse o procedimento. Aí ela é de legal mesmo, né? Mas sendo esse o o procedimento, talvez a gente não funcione, a gente reagir a um evento externo, né? Aí sim a gente disponibilizar uma API para fazer esse tratamento, mas eh entendo que a gente participar, pelo menos alguém de de TEC participar das próximas agendas de discussão é é importante. Minha língua se enrolou

**Guilherme Malinski:** Não é, até pode ser o evento parando para pensar,

**Henrique Luiz Sousa:** aqui.

**Guilherme Malinski:** porque daí se o pessoal emite um evento que tá pronto para fazer a baixa do gravame, a gente escuta, encerra o ciclo de vida e eles vão lá e baixam o Gravame, tá certo? Também pelo que eu vi, o fluxo de lig tem que ser primeiro dar a baixa na CCB mãe e depois fazer a baixa do Gravam, tá?

  
  

### **00:14:45**

  

**Guilherme Malinski:** Até por estratégia contratual.

**Henrique Luiz Sousa:** Então, mas aí aí a gente reage a um evento, depois eles vão precisar ficar aguardando um evento nosso para para concluir de lá. Aí acho que vale a gente discutir um pouquinho essa arquitetura depois. M.

**Guilherme Malinski:** Ô, Natan, quando a gente eh cancela um contrato hoje, a gente emite algum evento para para service? A gente já chegou a fazer alguma coisa em service antes da assinatura ou não?

**Natan Rodrigues De Oliveira:** Não, service não existe antes da

**Guilherme Malinski:** Tá.

**Renato Filippelli:** É, a gente tem os eventos de contrato,

**Henrique Luiz Sousa:** Ne.

**Natan Rodrigues De Oliveira:** assinatura.

**Renato Filippelli:** né, no dentro da plataforma.

**Henrique Luiz Sousa:** M.

**Renato Filippelli:** Só precisa ver se CCB mãe tá contemplado nessa estrutura de contracts que eu entendo que

**Guilherme Malinski:** Tá.

**Renato Filippelli:** seria ali na tá aquele evento state updated lá a gente notificaria e quem que

**Natan Rodrigues De Oliveira:** Угуm.

**Renato Filippelli:** precisa ler a gente precisa informar. Ó, para você saber se o contrato foi encerrado é esse evento, esse status. Mas eu ainda acho que não sei,

**Guilherme Malinski:** Угу.

**Renato Filippelli:** acho que eu não tô enxergando todo ainda.

  
  

### **00:15:44**

  

**Renato Filippelli:** Tem tanto processo, sistemas que a gente precisa se preocupar e a gente só tá pensando em Contracts. Por isso que acho que se tiver um de umer de cada de cada processo, a gente chegaria num consenso mais rápido, sabe? Porque aqui a gente tá falando de Contracts. A gente tem que entender o pessoal de de LAN, tem que ter o pessoal do Gravami eh Collection. São várias frentes aí. Por isso que a minha sugestão, Gui, é justamente de pegar um de cada desses aí, pelo menos parttime, não sei, numa agenda que o Henrique comentou e a gente se conversar e definir em conjunto a estratégia, sabe? Porque a gente sozinho não vai definir nada sozinho. Não deveria, porque a gente tá falando de vários processos, de vários

**Guilherme Malinski:** É, é, eu entendo que o ciclo de vida, sim,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** tá? O ciclo de vida da CCB mãe,

**Renato Filippelli:** sistemas,

**Guilherme Malinski:** acho que sim. Agora a evolução lá que é a da iniciativa que é baixar gravame e matar o ciclo de vida da CCB mãe quando o cliente que tá tudo aí, sim. Aí eu entendo que é essa

**Renato Filippelli:** cara.

  
  

### **00:16:48**

  

**Renato Filippelli:** A CCB mãe não,

**Guilherme Malinski:** agenda.

**Renato Filippelli:** a gente não criou CCB mãe.

**Henrique Luiz Sousa:** Cara,

**Renato Filippelli:** A gente não consegue

**Henrique Luiz Sousa:** essa CBM é nossa. a gente eh tá dentro do nosso contexto,

**Renato Filippelli:** fazer

**Henrique Luiz Sousa:** apesar do inercurarse eh é de Contracts, cara. Não não não vai não sei se a gente consegue repassar para lá. O que a gente pode conseguir é uma passagem de conhecimento, mas eu Oi.

**Renato Filippelli:** passar para onde? Desculpa, eu eu entendo o que é nossa,

**Guilherme Malinski:** O time de cartões.

**Renato Filippelli:** mas é não eles que tem que passar pra gente.

**Henrique Luiz Sousa:** É.

**Renato Filippelli:** A gente tem que construir essa estrutura junto. É isso que eu tô falando. É nossa mesmo.

**Henrique Luiz Sousa:** Ah, boa, boa.

**Renato Filippelli:** Só que a gente não criou,

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** a gente não sabe como funciona, a gente não sabe como é escalável, a gente não sabe nada. A gente não pode criar alguma coisa de CCB mãe sem estar alinhados com ele, que quem criaram, entendeu? É isso

  
  

### **00:17:32**

  

**Henrique Luiz Sousa:** Concordo. Não, o alinhamento é é concordo totalmente até porque eles são os principais stakeholders disso

**Renato Filippelli:** aí.

**Henrique Luiz Sousa:** e desenvolvedores ainda, né? Então, concordo com você.

**Guilherme Malinski:** Eu peguei essa bomba na

**Renato Filippelli:** Tá uma bola muito, cara. Tá, tá estranho.

**Guilherme Malinski:** segunda, cara. Não sabia de nada. Por isso que eu também tô tô confuso de para lidar no tema, tá? Porque literal jogaram em mim, falaram: "Ó, Gui, a gente precisa ver esse fluxo aqui." Eu não sabia de nada. Mandei um joinha assim, falar, Gui, beleza? Mandei um joia aí a Gabi, eu Gui não entendi seu joia. Falei: "Ué, mas eu também não entendi o que que eu tenho que fazer, porque é muita coisa, entendeu? O pessoal só jogou no meu colo. Eu também não tava acompanhando nada de CCB mãe. Pediram monitoramento lá, falei: "Gente, mas a gente não pode ligar CCB mãe assim, nem sei o que tá rolando e que que eu tenho a ver se não foi eu que mexi, né? Aí que eu abri uma discussão lá para isso,

  
  

### **00:18:19**

  

**Guilherme Malinski:** né? Para para entender o que tava rolando lá. Enfim,

**Henrique Luiz Sousa:** Так.

**Guilherme Malinski:** é muito inercers que tá rolando e tá tá bem complexo assim para acompanhar, mas eu entendi, tá?

**Renato Filippelli:** Mas Gui,

**Guilherme Malinski:** Eu vou puxar essa.

**Renato Filippelli:** aqui a gente também não vai conseguir dar resposta para você. Acho que precisaar os L de cada m e PM de cada.

**Guilherme Malinski:** Mas isso então, mas isso que eu trago aqui é uma uma ajuda, entendeu? Então,

**Renato Filippelli:** Não, mas tem

**Guilherme Malinski:** mas é justamente no direcional que vocês estão fazendo,

**Henrique Luiz Sousa:** Não, calma aí, ô Renato, calma aí.

**Renato Filippelli:** que

**Henrique Luiz Sousa:** A gente consegue ir ajudando a refinar tecnicamente,

**Guilherme Malinski:** cara.

**Henrique Luiz Sousa:** né? O o GU tem o contexto de produto, mas só a gente tem a visão técnica, então tem essa questão também que a gente consegue.

**Renato Filippelli:** eu não tenho de cont de de CCB ban.

**Henrique Luiz Sousa:** Tá, entendi. Mas tá,

**Renato Filippelli:** Eu não

**Henrique Luiz Sousa:** entendi. Mas ah, a gente acompanhou parte das definições, a gente olhou,

  
  

### **00:18:55**

  

**Renato Filippelli:** tenho.

**Henrique Luiz Sousa:** a gente revisou o PR também, entendeu? Se se a gente só deu a prove nas PRs que foram, a gente fez errado. A gente tem que ter um contexto do que a gente tá deixando entrar na nosso COD base. Aí se passou dessa forma, a gente precisa rever o nosso processo. Eu concordo que eles eles conduziram, eles são os os owners das regras de negócio, mas a gente tem que acompanhar. Não é porque fez no nosso repositório que a gente vai tampar os olhos e deixar passar.

**Renato Filippelli:** E alguém consegue responder, Henrique, se a gente sabe que de fato foi feito ali, pelo menos avalhando o PR e tal,

**Natan Rodrigues De Oliveira:** Gente, vocês podem repetir a pergunta central, por favor? O que que vocês querem saber?

**Renato Filippelli:** se a gente minimamente ente acompanhou as entregas de CCB mãe e a gente tá com contexto suficiente de pegar essa demanda e assumir de ponto a

**Natan Rodrigues De Oliveira:** Então, dentro ponto a ponto acho difícil. Dentro de contract,

**Renato Filippelli:** ponto.

**Natan Rodrigues De Oliveira:** sim. Mas, por exemplo, o que acontece com CCB mãe em coláteros? O que que o que que acontece pós finops?

  
  

### **00:20:12**

  

**Natan Rodrigues De Oliveira:** Aí realmente tá uma caixa preta para mim, tá?

**Renato Filippelli:** Mas aí já responde o Henrique que pelo menos dentro de

**Henrique Luiz Sousa:** Tá. Não, eu não falei da gente assumir de ponta a ponta,

**Renato Filippelli:** controle

**Henrique Luiz Sousa:** mas a gente precisa ajudar na tanto com relação às às partes técnicas, mapear os casos de borda, mapear as coisas e e ajudar o Gui também a puxar as definições do que tá rolando, entendeu? É isso que eu tô dizendo. Mas, mas gente, tá, vamos fazer o seguinte, vamos puxar uma próxima agenda aí, Gui, puxa para nós. eh, a, aliás, nos envolve na continuação do do dos assuntos que você tá tá puxando já lá com a Gabi, com o pessoal e vamos tentar encontrar a melhor solução ali, a melhor forma pra gente deixar redondinho do nosso Yeah. lado e também mapear o que todo mundo precisa, né? Eh, quem vai fazer é o é o de menos agora que a gente precisa eh estruturar uma boa solução para pra gente ter uma uma para o nosso lado ficar escalável e para todo mundo também.

**Guilherme Malinski:** Então beleza, vou puxar aí para matar. Tipo, aí Renato, o Natã me ajudou muito porque ele que trouxe o problema do ciclo de vida da CCB mãe, que não tinha nem para inspirado, nem para cancelado antes de assinatura e nem depois.

  
  

### **00:21:27**

  

**Guilherme Malinski:** Aí que eu levei lá pra galera na segunda do problema que tava, entendeu? Então tem as coisas que tá aqui dentro, a gente consegue se virar. Isso que foge para gravame, BSP, colar, eu também não sei de nada. Então por isso que eu eu jogo aqui para ver se a gente consegue me dar um me dar uma luz do que que eu tenho que correr atrás e já ajudou. Tem que juntar a galera que criou, que vai criar as aplicações ali que a gente vai precisar ouvir evento para ir definir um escopo, sabe? Mas acho que ajudou bastante aqui para mim, entendeu? Eu também não sei como que eu tô lidando com o tema, por isso que eu tô jogando aqui, vocês estão me ajudando já, entendeu? O Natan tem bastante contexto ali do que tava acontecendo, que ele acompanhou até teste da galera quando ligava e desligava. E esses problemas de ciclo de vida ali é nosso mesmo. Mas boa, eu vou puxar aqui, tá? Eu já tinha falado com a Gabi que eu ia retornar com ela para poder puxar uma agenda.

**Renato Filippelli:** Só não concordo com o final.

**Guilherme Malinski:** Beleza.

  
  

### **00:22:11**

  

**Renato Filippelli:** O ciclo de vida é nosso.

**Guilherme Malinski:** É a da CCB é querendo ou não tá na nossa aplicação.

**Renato Filippelli:** Se você ser mãe, não, esse não quer dizer nada, mas tudo bem.

**Guilherme Malinski:** Tá bom.

**Renato Filippelli:** Acho que os próximos passos estão meemcamos.

**Guilherme Malinski:** Boa. Então, galera, só para alinhar aqui da plan rapidinho, eh, a gente tá finalizando esse daqui de adequar a nova arquitetura de de autoequity aqui em Contrax. Eu tô considerando aqui que até o fim dessa, um pouco antes do fim dessa semana, a gente finaliza tudo aqui, né? Vocês têm algum ponto diferente desse? Se se é a Renata ou se é o Quem que tá puxando esse

**Natan Rodrigues De Oliveira:** Так.

**Renata Dias Batista:** Acho que já vai dar para entregar todos os steps, né? Que que tava faltando

**Guilherme Malinski:** lá de

**Natan Rodrigues De Oliveira:** Pro meu caso de consignado, sim, tá?

**Renata Dias Batista:** isso.

**Natan Rodrigues De Oliveira:** Até o final de semana a gente consegue sim.

**Guilherme Malinski:** tá? E o de autocity também, né? Tem algum blocker lá quando criação de step lá de auto equity, alguma

**Renata Dias Batista:** Pessoal, como que tá lá, Renato?

  
  

### **00:23:16**

  

**Renata Dias Batista:** Tá faltando alguma coisa ainda?

**Guilherme Malinski:** coisa.

**Renato Filippelli:** Não tem os

**Renata Dias Batista:** É,

**Renato Filippelli:** steps

**Renata Dias Batista:** fora os steps na lap, mas definição tudo já

**Renato Filippelli:** já,

**Guilherme Malinski:** Tá,

**Renato Filippelli:** mas sinceramente acho que a gente não consegue entregar essa semana não.

**Guilherme Malinski:** tá.

**Renato Filippelli:** produção. Não,

**Guilherme Malinski:** Não foi priorizado para lá ainda esse.

**Renato Filippelli:** não, eles estão refinando.

**Guilherme Malinski:** Ah,

**Renato Filippelli:** Teve um refinamento uma hora atrás que vai entrar junto com edição de proposta.

**Guilherme Malinski:** tá beleza.

**Renato Filippelli:** Tem algumas coisas ali,

**Guilherme Malinski:** Ah,

**Renato Filippelli:** mas eu ão meio que casou contra a demanda,

**Guilherme Malinski:** beleza.

**Renato Filippelli:** sabe?

**Guilherme Malinski:** Uhum.

**Renata Dias Batista:** Mas aí fica só o do lado deles mesmo. Nossa, já já tá completo.

**Renato Filippelli:** A gente conseguiu validar em stage.

**Guilherme Malinski:** Fechou. Yeah.

**Renata Dias Batista:** Sim.

**Renato Filippelli:** No.

**Guilherme Malinski:** Boa. Beleza. Aí aqui com Nathan, com o Nathan não, com com Maicon tem onde migrar esse d para acreditas fintech que ele tava puxando complemento da Spike lá que ele tava.

  
  

### **00:24:12**

  

**Guilherme Malinski:** Como que tá aí?

**Maicon Barbosa Fiuza:** Cara, dá para dá para terminar essa semana porque eu duas tô gravando, já tô com um aberto ali já pro pessoal do banquinho.

**Guilherme Malinski:** Ne.

**Maicon Barbosa Fiuza:** Aí eu vou vou voltar nesse cara ali e mapear pelo menos a parte ali que a gente ficou de fazer essa troca ali, né, da comunicação que a gente tem com o banquinho hoje em dia, né? Aí dá para montar essa parte. Eu acho que pelo menos os próximos passos ficam prontos ali do que a gente pode fazer para começar essa migração,

**Guilherme Malinski:** Boa. Então esse do endereço do Gravame aqui já tá finalizando. Então, até essa semana você

**Maicon Barbosa Fiuza:** cara. Sim,

**Guilherme Malinski:** termina.

**Maicon Barbosa Fiuza:** mas no banquinho ali tá meio ruim ali a aprovação de PR. Eu conversei com o pessoal lá, tem um negócio de gemmud muito específico, precisa uma aprovação de um EL e eu acho que de outro card que eu esqueci de Stef, só que eles estão sem nenhum dos dois lá. Aí o Zagueiro tá dando uma olhada lá como que eles estão fazendo, mas é mais nesse ponto de atrasar para subir as coisas lá, mas eu acho que até sexto e esse daí eu consigo matar.

  
  

### **00:25:16**

  

**Maicon Barbosa Fiuza:** Mas do jeito que tá ali, passando um pouquinho para semana que vem, eu acho mais

**Guilherme Malinski:** Tá, eu vou procurar ver lá se se alguém consegue ajudar na priorização desse carinha aqui.

**Maicon Barbosa Fiuza:** seguro.

**Guilherme Malinski:** para não travar essa entrega nossa aqui, tá? Eu sei que o IVA saiu ali, mas eu vou ver quem que consegue apoiar a gente para provar os PRs ali,

**Maicon Barbosa Fiuza:** Beleza, mano.

**Guilherme Malinski:** tá?Í

**Maicon Barbosa Fiuza:** Valeu,

**Guilherme Malinski:** aqui para não esquecer. Beleza, aí eu já tô considerando aqui que até o fim dessa semana eu termino aqui essa definição de ciclo de vida aqui, tá? como que vai ficar, como que a gente vai estruturar e construir esse essa regra de negócio aqui pra gente já conseguir puxar ali a partir da semana que vem ou até o fim dessa semana, tá? Porque querendo ou não, ela vai travar um pouco ali caso dê algum problema com algum caso e precisar encerrar esse ciclo de vida ali, tá? Então a gente precisa preciso conseguir correr para mapear esses casos ali, tá? Aí outro cara aqui que é aquela continuação da do rollout da Clixi em V3 ali que é o mapeamento de outros fluxos que devem estar usando a 1.9 que é o que o Renato tá tocando.

  
  

### **00:26:20**

  

**Guilherme Malinski:** Aí ele já comentou hoje que hoje tem bastante reunião ali, talvez ele não consiga terminar até o até o fim do dia ali a definição, mas eu deixei ela aqui considerando duas semanas e meia que caso a gente consiga mapear os fluxos e realmente tiver desenvolvimento para fazer. Qualquer coisa eu só encurto ela de acordo com o que faltar para fazer, beleza?

**Renato Filippelli:** É, essa na verdade tá bloqueada, tá? Eu tô puxando ali o adequar na com a Renato

**Guilherme Malinski:** Tá. Ah, tá. Beleza. Tá boa.

**Renato Filippelli:** control.

**Guilherme Malinski:** Vou esticar lá mais para frente aqui. Boa. Beleza. Aí tem o de homing. Aqui eu consegui chamar a Susana lá para falar com a a Susana o nome da moça. Sempre falo Susana. Qual o nome dela?

**Renato Filippelli:** Elisa.

**Guilherme Malinski:** Não. Eh, aqui, ó. Jéssica. É Jéssica e Susana. É isso mesmo. Consegui falar com elas lá para conseguir mapear os fluxos, mas eu precisei de outra agenda para terminar de mapear tudo que vai mudar lá do fluxo de home pra gente poder pensar ou se vai usar click ou se a gente vai precisar talvez fazer uma integração de um novo fornecedor de assinatura, porque lá eles precisam fazer aquela assinatura com certificado digital.

  
  

### **00:27:45**

  

**Guilherme Malinski:** Além de que lá eles respondem a um monte de outras aplicações lá que eu tô muito confuso, eu vou precisar chamar o Ronaldo também para fazer uma revisão de novo da esteira comigo lá. Quer falar aí,

**Henrique Luiz Sousa:** É uma dúvida aí.

**Guilherme Malinski:** Henrique?

**Henrique Luiz Sousa:** Se for adicionar um segundo fornecedor de assinatura, qual seria?

**Guilherme Malinski:** Eh, como que era o nome? Eu anotei aqui também. Deixa eu ver aqui. Cadê?

**Erika Miwa Takahama:** Doc? Será?

**Renato Filippelli:** Eu ouvi um nome estranho.

**Guilherme Malinski:** Eh,

**Renato Filippelli:** Não é esse Z.

**Guilherme Malinski:** é um nome estranho. Agora eu não sei aqui.

**Renato Filippelli:** A Z, sei lá, Z. M.

**Guilherme Malinski:** É que lá eles usam várias coisas, ó. Eles usam um minutador, que é um contrato rascunho. Aí eles vão usar uma aplicação que chama Contratitas. Depois eles vão chamar o minutador de novo para montar um contrato final.

**Renato Filippelli:** Isso aí é como é hoje, hein? Nova arquitetura não vai ser nada disso.

**Guilherme Malinski:** É, então isso.

  
  

### **00:28:50**

  

**Guilherme Malinski:** Então é isso. E aí tem bastante coisa. E aí tem

**Henrique Luiz Sousa:** Boa ideia para renomear aqui o BSP Contracts,

**Guilherme Malinski:** bí eles

**Henrique Luiz Sousa:** hein? Contra

**Renata Dias Batista:** Оп. M.

**Henrique Luiz Sousa:** Titas.

**Guilherme Malinski:** usam o doc X, depois web merge e um bancariza. E e por fim o bancarizador lá que é a Ox, né, que vai fazer o desembolso. Então tem toda essa estrutura louca deles lá.

**Henrique Luiz Sousa:** Uhum. Tá.

**Guilherme Malinski:** Mas eu vou chamar o Ronaldo de novo ali, porque eu vou precisar entender como que eles estão usando as coisas ali. Quando o Lid, quando o Lid tá pronto para gerar um contrato, como que funciona, entendeu? E aí eu já consigo trazer para cá na semana que vem também.

**Henrique Luiz Sousa:** Boa. Tem um outro tema que a gente precisa analisar que eu tava tava conversando com o Maicon e ele trouxe a provocação pra gente pensar aqui em contrix também. Eh, em Trust a gente adicionou um segundo fornecedor de biometria, né? Então, quando a gente tem disponibilidade do Sera, a gente consegue direcionar o fluxo para Único e vice-versa.

  
  

### **00:29:53**

  

**Henrique Luiz Sousa:** E essa provocação dele foi da gente pensar em uma alternativa também pro Click, né, que hoje se a gente tiver uma disponibilidade na Clicks, ninguém assina contrato. E e aí ele eh tem um o a docusin, né, que já é homologada aqui na Creditas, pode ser esse segundo fornecedor, mas acho que vale a gente puxar um estudo depois em cima em cima desse fornecedor e a gente pensar em uma estrutura, em algo que torneente esse fluxo de assinatura de contrato. Só vai ser importante a gente fazer um estudo se ela tem todas as funcionalidades que a gente tem hoje na ClickSign e se a gente consegue desenhar alguma solução com esse segundo fornecedor.

**Guilherme Malinski:** tá mutado. Então, no momento que a gente chamasse a ClickSign para tentar fazer uma solicitação paraa geração de contrato, se ela não tivesse disponível, a gente apontaria para para doc lá. Seria esse o Tá,

**Henrique Luiz Sousa:** É, poderia ser esse o

**Guilherme Malinski:** tá bom.

**Henrique Luiz Sousa:** caminho.

**Guilherme Malinski:** Beleza.

**Renato Filippelli:** Como que funciona ali, Henrique? Trust ele é eh percentual de rollout mesmo ou é arbitrário?

**Henrique Luiz Sousa:** Hum.

**Renato Filippelli:** Tipo, o fluxo

**Henrique Luiz Sousa:** Eh, a gente tem o rollout percentual, tá?

  
  

### **00:31:14**

  

**Henrique Luiz Sousa:** Aí a gente em geral fica 50 com o fornecedor.

**Renato Filippelli:** vai

**Henrique Luiz Sousa:** E além disso a gente tem um orquestrador também. Então, eh, esse orquestrador ele é responsável por coletar estatísticas ali das requisições anteriores, né? Então, eh, dependendo do percentual de erros que tem um fornecedor, ele abre o circuito, digamos assim, e direciona tudo pro outro. E ele vai acompanhando a performance até até que dê o tempo estipulado, a janela ali e volte a direcionar para pro fornecedor que tinha saído, né?

**Renato Filippelli:** Boa. O bom que é easy trust ali, né?

**Henrique Luiz Sousa:** Então,

**Renato Filippelli:** Tanto em biometria como documentoscopia também tá nessa pegada, não tá?

**Guilherme Malinski:** Так.

**Henrique Luiz Sousa:** é documentoscopia a gente tá tá fechando a implementação agora, né? O o de biometria já tá tá em

**Renato Filippelli:** Boa.

**Henrique Luiz Sousa:** prod.

**Guilherme Malinski:** Boa. Beleza. Tá. Esse daqui dá pra gente ver um o dia certinho pra gente puxar esse estudo e vem a entrada lá também para gerar esse contrato, se é o mesmo formato de template lá que a gente precisa mandar e a gestão de assinatura também, né?

  
  

### **00:32:22**

  

**Guilherme Malinski:** como que a gente faria essas coisinhas tudo ali. Beleza, top. Aqui eu mapei um ponto que o Ronaldo tinha falado lá, mas aqui eu não sei, tá, como que a gente consegue evoluir isso aqui. Eu nem peguei para olhar que ele comentou sobre a gente teve alertas ali das variáveis que um template espera receber para não acontecer um problema que aconteceu lá com Consignado que tava esperando

**Henrique Luiz Sousa:** C

**Guilherme Malinski:** uma uma parte lá do contrato que era sobre a garantia daquele cliente de consignado, que seria o FGTS dele que tava em garantia caso ele não pagasse esse contrato, né? Então, aqui seria mais da gente ter do nosso lado aqui alguma forma ou da gente alertar que tava pendente ali alguma variável de ser preenchida ou algum monitoramento do nosso lado para que para futuras evoluções ali de contrato variável que precisa estar no contrato não tá chegando, a gente pegue o problema mais rápido ali, né? Porque que nem o Ronaldo tinha comentado com a gente, foram 13.000 1000 contratos lá que passou em consignado. Isso aí acabou gerando um probleminha ali pra gente tentar pensar em como que vai reenviar os contratos pros clientes ou colocar a própria assinatura nesse novo modelo, né?

  
  

### **00:33:30**

  

**Guilherme Malinski:** Então aqui eu não sei, tá? Que a gente precisa depois já usar aquela nossa agenda de discovery lá pra gente poder ver como que a gente pode evoluir a aplicação para ser mais para pra gente ter esses alertas aqui desses erros que podem acontecer, tá? Fala aí,

**Natan Rodrigues De Oliveira:** Gui, eh, enfim. Então,

**Guilherme Malinski:** Natan.

**Natan Rodrigues De Oliveira:** mas esse esse trampo não deveria ser de KLO

**Guilherme Malinski:** Aí você me ajuda, Henrique.

**Natan Rodrigues De Oliveira:** ou

**Guilherme Malinski:** Eu não sei,

**Henrique Luiz Sousa:** Desculpa,

**Guilherme Malinski:** não sei como é coisa nova.

**Henrique Luiz Sousa:** eu tava olhando outra trad,

**Natan Rodrigues De Oliveira:** não?

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** Não sei.

**Henrique Luiz Sousa:** Eu tava olhando outra trad, gente. Desculpa. Qual que é o

**Guilherme Malinski:** é que eu trouxe

**Renato Filippelli:** Deixa eu só fazer uma piada.

**Henrique Luiz Sousa:** ponto?

**Renato Filippelli:** Eu fico feliz que não fui eu que trouxe esse tema.

**Guilherme Malinski:** esse, mas

**Natan Rodrigues De Oliveira:** É, é sobre sobre aquele ponto que o Ronaldo trouxe pra gente, né, da gente poder ter um pouco mais de visibilidade sobre a diferença do das variáveis

  
  

### **00:34:12**

  

**Guilherme Malinski:** Eh

**Natan Rodrigues De Oliveira:** cadastradas por uma BU e das variáveis contidas no template pra gente fazer o DIF e

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** e possivelmente recusar caso esteja diferente,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** né?

**Henrique Luiz Sousa:** Tá, entendi.

**Renato Filippelli:** Se isso eu ficaria em catal

**Henrique Luiz Sousa:** E se for, você vai para lá, fica aqui, né? Pô, gente, só uma pergunta difícil,

**Natan Rodrigues De Oliveira:** Ja.

**Henrique Luiz Sousa:** pelo amor de Deus, hein?

**Guilherme Malinski:** Cara, eu eu vejo muito diferente. Eu não sei se a gente tem braço para puxar, a gente é ruim puxar para cá as coisas para

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** fazer.

**Renato Filippelli:** Mas é onde você tá vendo o braço nesse seu planejamento aí?

**Guilherme Malinski:** Não, porque não, porque da Não,

**Renato Filippelli:** Ah.

**Guilherme Malinski:** daqui eu vejo sim, pô. A galera tá entregando muito rápido as coisas. Se a gente consegue puxar e desafogar um pouco o catelar que já tá cheio de problema para resolver essa, principalmente essas coisas que a gente já tem o contexto. Entendo que daria para puxar, mas não sei.

  
  

### **00:35:10**

  

**Natan Rodrigues De Oliveira:** A minha opinião vai um pouco a minha opinião vai um pouquinho mais além, assim, eu prefiro que eh em um em um em um momento um pouco mais futuro a gente volte a juntar build, tá? Mas tudo bem, isso aí a gente joga para depois. Mas assim, Gui, eu eu entendo que, por exemplo, esse ponto, caso a gente não tenha caso a gente não tenha capacity, eh, eu entendo que é um ponto que poderia ser puxado por eles, porque eles já têm contexto sobre e é meramente uma melhoria de sistema, porque eh funciona tal, se eles tivessem feito certo, iria funcionar, não teria aquele problema que teve com os 13.000 contratos e é uma evolução pequena. Então acho que também não teria tanto ganho assim se a gente puxasse aqui dentro de casa. Não é uma coisa nova,

**Henrique Luiz Sousa:** Eh Так.

**Natan Rodrigues De Oliveira:** né?

**Henrique Luiz Sousa:** Eh, é que aí cai cai muito na forma como a gente interpreta, né? Isso é uma evolução de sistema ou é uma sustentação, né? Eh, se for evolução é é nosso, se for sustentação é deles. Mas aí o que que eu tenho balanceado assim, né?

  
  

### **00:36:18**

  

**Henrique Luiz Sousa:** Eu, como eu tô nos dois times, eu eu acabo tendo a visão onde que a gente vai conseguir atacar esse esse problema de mais rápido, né, antes. E catelhó, eles estão bem abarrotados, então eh isso vai para lá, isso pode ficar por um tempo no backlog, pode. Ah, então tá tudo bem, a gente vai para manda para lá, deixa no backlog, eles atacam quando quando eles puderem, né? Ah, putz, seria importante para não acontecer de novo, tal. Seria importante a gente eh fazer aqui, fazer isso antes do que eles podem. Então, a gente traz para cá. Então, acaba que é um um balanceamento assim, sabe? A gente tem que ir sentindo. Nesse caso, eh, só a gente só pode ter problema de novo quando alguém for cadastrar um template novo, for fazer uma alteração, né? Então, talvez dê para esperar no no backlog e a gente pode mandar para lá. Mas é é muito a gente balancear também essa essa questão.

**Renato Filippelli:** que a gente pode fazer é bloquear para só a gente conseguir fazer cadastro. A, mas gera um gargalo também, né?

  
  

### **00:37:29**

  

**Renato Filippelli:** Mas aí a gente segura a operação para de fato a gente fazer ponto a ponto. Esse de fazer só um grupo específico de pessoas é tranquilo de bloquear a PI

**Henrique Luiz Sousa:** Mhm.

**Renato Filippelli:** ali.

**Henrique Luiz Sousa:** Pode ser um caminho também, mas aí vai virar um chamado para fazer, né?

**Renato Filippelli:** É um chamado pra gente fazer o cadastro,

**Henrique Luiz Sousa:** É,

**Renato Filippelli:** né?

**Henrique Luiz Sousa:** é.

**Renato Filippelli:** É

**Henrique Luiz Sousa:** Alguém alguém vai ter que ser interrompido na atividade que tá fazendo para ir lá e cadastrar e garantir que tá tudo

**Renato Filippelli:** isso.

**Henrique Luiz Sousa:** certo. Mas pode ser um caminho, acho que para proteger aí e evitar futuros incidentes,

**Renato Filippelli:** É, eu eu acho que o risco de negócio foi bem maior,

**Henrique Luiz Sousa:** né?

**Renato Filippelli:** né? Assim, ele dá esse alarme,

**Henrique Luiz Sousa:** É, é,

**Renato Filippelli:** né?

**Henrique Luiz Sousa:** é. Acho que é uma boa, cara.

**Renato Filippelli:** Vou pedir pro Cláudio aqui fazer. Aí, avisou vocês.

**Henrique Luiz Sousa:** Boa. Vai fazer o o bloqueio, né?

**Guilherme Malinski:** Boa. Eh, acho que fechou aqui, tá, galera, por enquanto.

  
  

### **00:38:33**

  

**Guilherme Malinski:** E eu tenho uma dúvida.

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** Ajuste em contrato, é a gente que tá fazendo ou é o produto que vai ajustar o detalhe de contrato? A Gabi Macedo veio me procurar paraa inclusão, não, para exclusão de um campo que tá tendo lá no template de contrato. É a gente que cuida disso do nosso Não,

**Natan Rodrigues De Oliveira:** Não.

**Guilherme Malinski:** é a própria BU daí.

**Henrique Luiz Sousa:** É isso que a gente quer bloquear agora,

**Guilherme Malinski:** Yeah.

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** Ah, boa.

**Natan Rodrigues De Oliveira:** Então,

**Guilherme Malinski:** É mesmo.

**Natan Rodrigues De Oliveira:** mas deixar com a gente,

**Guilherme Malinski:** Tá,

**Natan Rodrigues De Oliveira:** eu acho que fica eh fica uma responsa muito grande pra gente, sabe? E dar com template que já foi aprovado por legal,

**Guilherme Malinski:** tá.

**Natan Rodrigues De Oliveira:** por marketing e tudo mais. Tudo bem que é só enviar, mas aí se for só enviar eles também podem, né?

**Guilherme Malinski:** Tá. não precisa fazer a exclusão de um campo. Aí a tático me marcou falando que era comigo que eu precisava fazer aqui,

**Henrique Luiz Sousa:** Ja.

  
  

### **00:39:26**

  

**Guilherme Malinski:** mas eu entendo que é só quando a gente conseguir migrar ali. Eu não sei como que tá essa adequação de arquitetura de nova steering contracts ali, já tá prevendo o contrato do lado deles também. Precisaria então finalizar, né,

**Natan Rodrigues De Oliveira:** Já

**Guilherme Malinski:** pra gente poder passar o ajuste para eles, né, a implementação em produção, né, por enquanto é a gente que tá cuidando do template deles, né?

**Natan Rodrigues De Oliveira:** não. Então, eh, sim. Eh, a gente cuida do template e o que eles têm é o template ID e aí eles passam pra gente o ID pra gente poder identificar o template. Mas assim, é o a gente cuida do objeto, a gente cuida de todo o processo de preenchimento e envio para Click Sign, mas a responsabilidade do conteúdo não pode ser nossa, porque é um conteúdo que passa por liga, passa por várias áreas aqui e a BU tem que bater no peito e assumir,

**Guilherme Malinski:** Certo.

**Natan Rodrigues De Oliveira:** tá ligado?

**Guilherme Malinski:** Ah, entendi. Tá bom. Beleza? Então eles vão fazer a exclusão lá,

**Natan Rodrigues De Oliveira:** Eu

**Guilherme Malinski:** provavelmente do lado deles, desse desse desse campo que eles estão mandando para gerar o contrato.

  
  

### **00:40:23**

  

**Guilherme Malinski:** E a gente não precisa cuidar disso aqui. A gente só vai emitir o contrato e beleza.

**Natan Rodrigues De Oliveira:** eu entendo que sim, Gu já Já,

**Guilherme Malinski:** Mas mas já tá funcionando isso para a continuar. Ah, tá. Então beleza.

**Natan Rodrigues De Oliveira:** já.

**Guilherme Malinski:** Eu só vou fazer o repasse pra Tati lá e aí qualquer coisa eu peço para ela me chamar, tá? Até para poder explicar para eles lá qualquer coisa, se eles estiver com dificuldade, tá? Tem a doc lá que a gente criou para para mandar para mim do de contrax de tá que daí eu já mando junto,

**Natan Rodrigues De Oliveira:** Vou pegar aqui. M.

**Guilherme Malinski:** daí ela já encaminha pra galera lá. Boa, mano. Eu acho que é isso, só isso tudo. Eu vou tentar correr agora à tarde para falar com a galera, tentar marcar uma agenda aqui desse ciclo de vida aí para ver como que a gente cria um acompanhamento e eles consigam passar sempre o que eles estão fazendo pra gente, pra gente ficar sabendo também como que a gente vai fazer do nosso lado. Belê?

**Henrique Luiz Sousa:** Boa. Ô, Gui, eh, abre, por favor, um card para components, já falando para já repassando o aquele problema da dos campos lá da validação. E vou tentar ver quando que a gente consegue priorizar do lado de lá também para para fazer

**Guilherme Malinski:** Beleza,

**Henrique Luiz Sousa:** isso.

**Guilherme Malinski:** fechou. Você me manda o link de onde abre a chamada lá também, por favor.

**Henrique Luiz Sousa:** Opa, para já te mando no slack daqui a

**Guilherme Malinski:** Boa. Beleza,

**Henrique Luiz Sousa:** pouco.

**Guilherme Malinski:** fechou, galera. Belê,

**Henrique Luiz Sousa:** Beleza,

**Guilherme Malinski:** valeu. Então, galera, estamos junto aí. Boa semana aí. Falou.

**Natan Rodrigues De Oliveira:** Valeu,

**Henrique Luiz Sousa:** valeu.

**Erika Miwa Takahama:** Valeu,

**Natan Rodrigues De Oliveira:** gente.

**Erika Miwa Takahama:** pessoal.

**Natan Rodrigues De Oliveira:** Ho.

**Erika Miwa Takahama:** Ciao.

**Renata Dias Batista:** Amen.

**Erika Miwa Takahama:** Ciao.

**Renata Dias Batista:** M.

**Henrique Luiz Sousa:** Tchau. Tch.

  
  

### **A transcrição foi encerrada após 00:42:06**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr