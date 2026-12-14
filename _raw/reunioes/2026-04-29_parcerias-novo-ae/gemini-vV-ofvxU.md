# ð Observações  

 abr. 29, 2026

## Parcerias \<\> Novo AE

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [~~Cleonice Dos Santos Cavalcante~~](mailto:cleonice.cavalcante@creditas.com) [~~Luccas Speranzini~~](mailto:luccas.speranzini@creditas.com)

Anexos [Parcerias \<\> Novo AE](https://calendar.google.com/calendar/event?eid=M2Foc292NXZ0b29uaHBjbjZiZTJ0NjhxZTYgdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?usp=drive_web&tab=t.vmn9ah14aqcy) 

  
  

### Resumo

O encontro definiu estratégias paralelas para integrar parceiros e migrar sistemas para a nova esteira tecnológica.  
  
**Integração imediata de parceiros**  
A equipe decidiu iniciar testes conectando afiliados via links tageados à nova esteira para validar fluxos. Essa abordagem permite aprendizados rápidos enquanto a equipe refina a jornada de integração.  
  
**Desafios técnicos e migração**  
Foi estabelecida a prioridade de remover dependências do núcleo (core) e estruturar a migração dos sistemas B2B. A decisão central foi adotar uma estratégia de duas frentes para conciliar a operação atual com a evolução futura.  
  
**Estratégia para grandes parceiros**  
O foco será acompanhar de perto o desenvolvimento da experiência embarcada para minimizar retrabalho futuro. A meta é garantir que grandes parceiros como PicPay e Serasa sejam compatíveis com a nova arquitetura.

  
  

### Próximas etapas

  - \[Leonardo Cruz, Carolina Gancev\] Estudar Estratégias: Estudar solução de curto prazo para teste rápido de parceiros (link tagado). Definir estratégia e prazo para refatoração (migração B2B para fora do core).
  - \[Carolina Gancev\] Negociar PicPay: Liderar negociação com time PicPay sobre timing de implementação embedada. Garantir compatibilidade ou negociar espera.
  - \[Leonardo Cruz\] Agendar Reunião: Agendar reunião de acompanhamento na próxima semana. Incluir Tatiana, Renan, Ronaldo, Aurelio e time técnico.
  - \[Carolina Gancev\] Preparar GT: Ajudar Tatiana a estruturar pontos de discussão. Montar slide resumo do tema para o GT.

  
  

### Detalhes

  - **Discussão de Leads de Parcerias e Estratégia de Nova Esteira:**:  A discussão se concentrou nos leads de parcerias que ficaram de fora de uma implementação anterior, com Tatiana Nogueira mencionando que a equipe precisava investigar melhor as particularidades dessas parcerias. Após conversarem com Lucas e Isvel, a decisão foi adotada de incluir os leads de parcerias para testar e observar os resultados. A equipe está desenvolvendo um fluxo de \*fallback\* (retorno) para a esteira atual para lidar com leads que não se qualificam no novo processo. Atualmente, leads que resultam em \*gray zone\* (zona cinzenta), não têm perfil ouro, ou têm qualquer refluxo na nova esteira estão sendo descartados. Em duas semanas, o processo mudará para que esses leads sejam devolvidos ao topo da esteira atual, iniciando o processo do zero. Essa medida aliviou a preocupação em integrar leads de parceiros, pois eles não seriam perdidos, sendo reintegrados à esteira atual. O objetivo é entender como a esteira de parcerias está funcionando hoje, se são necessárias adaptações na jornada e como conectar os leads de parcerias à nova esteira ([00:01:07](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.twg6sd6oass3)).
  - **Dimensionamento do Esforço e Necessidade de Alinhamento Técnico:**:  Leonardo Cruz expressou que não consegue dimensionar as alterações necessárias para a integração neste momento e precisaria de alguém técnico para auxiliar. Ele mencionou que a equipe está finalizando uma iniciativa de parcerias na próxima semana e tem capacidade para atuar, mas precisa conversar com o time para entender a necessidade exata para a implementação da nova esteira. Aurelio Saraiva sugeriu um \*follow-up\* com a equipe e forneceu um panorama, destacando que as esteiras antiga e nova não se comunicam fundamentalmente ([00:02:17](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.tels6yzesjge)).
  - **Pontos de Atenção na Integração entre Esteiras Antiga e Nova:**:  Aurelio Saraiva levantou vários pontos críticos de bifurcação e atenção. A estrutura de B2B e parcerias atualmente conecta todas as chamadas dos parceiros ao \*core\* (núcleo), ao MDO, e a outros sistemas; isso representa uma grande bifurcação em comparação com a conexão à nova esteira ([00:02:17](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.tels6yzesjge)). Além disso, a coleta de status notificada aos parceiros hoje vem do \*core\* e é intermediada pela equipe, o que exigirá que o cálculo dessas informações passe a ser feito a partir de outra fonte. Aurelio Saraiva também alertou que Parcerias estava testando a integração da experiência de contratação dentro do aplicativo do parceiro, o que também impacta a migração. Como a esteira integrada com o parceiro é diferente da esteira nova que está sendo criada, essa integração precisaria ser refeita ou adaptada ([00:03:51](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.5r9h7tegqd5t)).
  - **Visão de Migração e Dependências do Core:**:  Tatiana Nogueira confirmou que o plano é migrar completamente para a nova esteira até o final do ano, com a ideia de que a maioria dos leads, incluindo todos os leads de parceiros, estejam na nova esteira. Um pequeno percentual de leads pode não ser migrado se não fizer sentido. O ponto crucial levantado por Aurelio Saraiva é que o \*core\* (núcleo) será desativado, e a dependência dos parceiros no \*core\* é um problema ([00:04:52](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.83th2o4kwrf)).
  - **Estratégia de Bifurcação em Duas Frentes para Parcerias:**:  Carolina Gancev sugeriu que o trabalho deve ser bifurcado em duas frentes ([00:04:52](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.83th2o4kwrf)). A primeira frente é atender à necessidade imediata de conectar parcerias. A sugestão é selecionar um único parceiro e um caso de uso específico para plugá-lo na nova esteira rapidamente, testar e aprender. Isso é necessário porque nem todos os parceiros se conectam da mesma forma (alguns via API, outros via portal, outros com jornada embarcada como PicPay). A segunda frente é a migração dos sistemas de B2B para fora do \*core\*, que não estava no radar da equipe para os próximos trimestres. A equipe deve trabalhar nas duas frentes em paralelo: uma para o curto prazo (testar o caso de uso) e a outra para começar a pensar no terceiro trimestre (Q3) para realizar \*spikes\* e \*discovers\* para remover as dependências do \*core\* ([00:05:51](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.hl6c9kny10xd)) ([00:10:18](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.9ik47av29vhw)).
  - **Diferenciação na Complexidade de Integração por Tipo de Parceiro:**:  Renan Santos e Aurelio Saraiva notaram que a complexidade da integração varia com o tipo de parceiro. Parceiros que não chegam via API, mas sim via Lead Form (LFM) através de links tageados (afiliados de home, por exemplo), têm uma dependência mais fraca do \*core\*. Esses parceiros seriam mais fáceis de integrar na esteira nova, seguindo o formato de um cliente online padrão, pois a dependência é semelhante à de qualquer lead que entra na Creditas. Aurelio Saraiva confirmou que parceiros que utilizam API são mais complexos de integrar, mas a volumetria precisa ser verificada ([00:06:57](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.3hkp44eamqa2)). Carolina Gancev suspeita que a volumetria de leads via API é maior do que a de afiliados de home. Renan Santos adicionou que parceiros que utilizam Lead Form próprio, aprovam e enviam para a PQ também poderiam entrar na esteira nova ([00:08:01](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.jzzjw1nvg29y)).
  - **Regras Específicas de Parceiros e Impacto na Nova Esteira:**:  Renan Santos destacou que alguns parceiros têm definições e regras específicas ao longo da esteira, especialmente no atendimento comercial. Por exemplo, há um parceiro que não recebe notificações por e-mail ou WhatsApp para seus clientes, pois ele mesmo faz essa comunicação. Renan Santos sugeriu que, se houver um mapeamento dessas regras adicionais ponto a ponto para parceiros específicos, seria importante incluí-lo, pois a nova esteira não terá esse atendimento comercial ou essas regras ([00:09:04](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.b5fdf6lyct4w)).
  - **Foco no Volume e na Estratégia de Longo Prazo:**:  Ronaldo Dias enfatizou a importância de considerar o volume de leads ao mapear o público. Embora a primeira entrega possa focar no que é mais simples, a estratégia de evolução deve mirar no que representa 80% do volume (regra 80/20) ([00:09:04](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.b5fdf6lyct4w)). Ele mencionou que leads de parceiros representam uma porcentagem significativa (41% da originação, conforme Lucas Satiro) e que a meta até o final do ano é ter a maior parte dos clientes de home na esteira nova, atingindo 90% dos contratos. O risco de se limitar a perfis muito simples é não atingir o resultado de volume total ([00:10:18](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.9ik47av29vhw)). Lucas Satiro confirmou que Serasa e PicPay são os parceiros mais importantes em termos de volume de leads ([00:11:30](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.3pyfa3275hko)).
  - **Implicações da Integração de Parceiros Mais Relevantes (PicPay e Serasa):**:  Tatiana Nogueira observou que Serasa e PicPay utilizam API. A estratégia inicial é começar testando com o link tageado (o menos impactante) e, se funcionar, trazer Serasa ou PicPay no curto/médio prazo. Carolina Gancev sugeriu que o PicPay é o parceiro para o qual se está discutindo a jornada embarcada (\*embedada\*) ([00:11:30](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.3pyfa3275hko)). A experiência embarcada com o PicPay visa evitar a fricção do cliente ter que sair do aplicativo para fazer login na Creditas no momento do transbordo pós-oferta. A ideia é que o cliente complete a jornada (envio de documentos, biometria) dentro do aplicativo do PicPay. Essa solução ainda está em \*discovery\* e \*spike\*, investigando como embarcar componentes como a biometria, mas é vista como a principal aposta para aumentar a conversão no PicPay ([00:12:31](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.48eib2r5h39y)).
  - **Desafios de Autenticação e Experiência Embarcada:**:  Aurelio Saraiva levantou um ponto crítico sobre a autenticação na experiência embarcada do PicPay, já que a nova esteira tem uma forte camada de autenticação. É necessário definir como o parceiro irá obter essa autenticação sem passar pelo processo padrão da Creditas. Renan Santos e Leonardo Cruz esclareceram que a autenticação na experiência atual está sendo tratada no contexto do sistema de \*exist\* ([00:13:37](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.j94m3ailiybq)). Se for o primeiro lead, o token é gerado sem login; se for um lead de retorno, o login é necessário ([00:14:29](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.z3rpodb1a0c7)).
  - **Risco de Retrabalho na Experiência Embarcada do PicPay:**:  Leonardo Cruz manifestou preocupação de que o desenvolvimento da experiência embarcada no PicPay, se for concluído agora e não for compatível com a nova esteira, resultará em retrabalho para o parceiro até o final do ano, quando 95% dos leads deverão estar na nova esteira. Renan Santos, no entanto, argumentou que a experiência embarcada funcionaria na nova esteira, pois a autenticação é feita antes de cair na rota da Creditas ([00:14:29](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.z3rpodb1a0c7)). A fricção que restaria seria o ATP (Autenticação de Segundo Fator), que é obrigatória na nova esteira, mas mais fluida do que o login atual ([00:15:31](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.dmsv0cak7fy2)).
  - **Minimizando Retrabalho e Mudanças na API de Integração:**:  Carolina Gancev questionou se o desenvolvimento do parceiro resultará em retrabalho ou se é melhor esperar por mais clareza ([00:15:31](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.dmsv0cak7fy2)). Aurelio Saraiva confirmou que haverá algum grau de retrabalho, mas sugeriu que a equipe acompanhe o desenvolvimento de perto para garantir que o que o parceiro está fazendo possa ser migrado para a nova esteira de forma transparente, minimizando mudanças do lado deles. Renan Santos e Ronaldo Dias concordaram que, como o parceiro bate na API de B2B, que por sua vez bate no sistema de \*acquisition\*, a maior parte da mudança seria interna na B2B, sem exigir grandes alterações no parceiro ([00:16:28](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.lx1zi2xfd9d)). As mudanças visuais na jornada (como a renderização por \*iframe\* ou \*redirect\* de URL) podem ser feitas de forma transparente para o parceiro, e isso é preferível porque a nova esteira terá um hub de documentos aprimorado ([00:17:25](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.8pw0yf3i40l)).
  - **Questões Técnicas da Experiência Embarcada (Header/Footer):**:  Aurelio Saraiva perguntou sobre a remoção de \*header\* e \*footer\* na experiência embarcada do PicPay, o que é necessário para que a página pareça estar dentro do aplicativo deles ([00:17:25](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.8pw0yf3i40l)). Leonardo Cruz confirmou que eles seriam removidos, e Aurelio Saraiva observou que isso precisa ser parametrizado para ser removido, um detalhe que o time técnico precisa ter em mente ([00:18:25](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.l080fqu4dr83)).
  - : 1.  \*\*Curto Prazo (Próximas três semanas):\*\* Entender o que pode ser conectado rapidamente no novo \*autoequity\* para testar e aprender rápido. A expectativa é que seja o link tageado (afiliados), embora Leonardo Cruz deva se aprofundar com o time técnico para confirmar\\\~=CITATION:18=\\\~. A ideia é conectar apenas uma parcela dos links tageados para entender o funcionamento e aumentar gradualmente.  
    2\.  \*\*Médio Prazo (Migração/Refatoração):\*\* Trabalho paralelo com Carolina Gancev e Leonardo Cruz para entender a refatoração e como migrar todos os sistemas de B2B para fora do \*core\* para o novo \*autoequity\*, e definir o prazo para isso.  
    3\.  \*\*Negociação com PicPay:\*\* Carolina Gancev assume a responsabilidade de negociar com o PicPay para entender os \*timings\* e movimentos. O objetivo é acompanhar de perto o desenvolvimento do PicPay para garantir a compatibilidade com a futura migração, ou, se eles não forem implementar imediatamente, negociar para que esperem e implementem diretamente no novo \*autoequity\*. Carolina Gancev voltará à equipe de parcerias para entender o status da negociação\\\~=CITATION:19=\\\~.
  - **Próximos Passos e Cronograma para Discovery:**:  Tatiana Nogueira e Leonardo Cruz ficaram responsáveis por coordenar os estudos e os próximos \*follow-ups\* técnicos. Tatiana Nogueira incentivou Leonardo Cruz a agendar uma reunião na próxima semana com ela, Renan, Ronaldo, Aurelio Saraiva e alguém técnico do time dele para levantar os pontos e tirar dúvidas. Aurelio Saraiva enfatizou a necessidade de avançar significativamente com o \*discovery\* e refinamento no segundo trimestre (Q2) para garantir que, se algo precisar ser priorizado no terceiro trimestre (Q3), Q3 seja de execução e não de mais \*discover\* ou mapeamento, a fim de atingir a meta do final do ano. Carolina Gancev concordou e ofereceu ajuda a Tatiana Nogueira para levar um resumo da discussão na reunião de GT no dia seguinte ([00:20:29](https://docs.google.com/document/d/1gD5JXhhW6pWw6DlElV8huQzSfoQMpPyEQpMvV-ofvxU/edit?ouid=108913238464406425154#heading=h.hpd1kprhcpui)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Vu6n0B4TRiWZL17_6WRLDxIXOAIIigIgABgFCA&detailid=detailed&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 29 de abr. de 2026

## Parcerias \<\> Novo AE - Transcrição

### 00:00:00

   
**Tatiana Nogueira:** E, ai obrigada para quem colocou para transcrever, eh, o que ficou de fora e a gente queria discutir aqui leades de parcerias. Então, aí o Aurélio,  
**Leonardo Cruz:** Так.  
**Tatiana Nogueira:** né, começou a dar uma investigada do porqueria colocar agora. E aí a gente ainda precisaria investigar melhor, né, quais são as particularidades e e questões ali com parcerias que não que a gente teria que fazer com mais calma. Só que quando a gente foi levar isso pro Lucas e pro Isvel, eles falaram: "Mas por que que a gente não coloca e vê no que dá?" Em outras palavras, foi meio que assim. E a gente falou: "Então tá bom, então vamos colocar e a gente vê". E aí por disso a gente começar a desenvolver agora um fluxo de fallback para esteira atual. Então assim, o que a gente tá subindo hoje em produção para leads reais, a gente fez alguns testes em produção já, mas não com leads reais, foram todos leads nossos assim, né? Eh, se ele tiver,  
**Leonardo Cruz:** Mhm.  
**Tatiana Nogueira:** se ele der gray zone, se ele não for perfil ouro ou se ele tiver qualquer refluxo nessa nova esteira, a gente tá descartando ele. Daqui duas semanas a gente vai passar ao invés de descartar,  
   
 

### 00:01:07

   
**Leonardo Cruz:** Mm.  
**Tatiana Nogueira:** devolver ele paraa esteira atual, só que daí ele começa do zero ali, tá? Eh, então a gente ficou despreocupado em plugar lead de parceiros, dado que eu não vou perder esse lead, eu vou jogar ele de volta pro pro topo da esteira. eh, atual. Então, por isso que a gente falou, tá bom, vamos colocar então o lead de parceiros aqui na na nova esteira para agora. E aí a gente queria entender um pouquinho com você melhor assim o que que a gente precisa fazer.  
**Leonardo Cruz:** Так.  
**Tatiana Nogueira:** Então, como que está funcionando a esteira hoje de parcerias ali, eh, pra gente ver se tem que fazer alguma adaptação na jornada e também a gente alinhar aqui como seria essa conexão aí do de líderes de parceria com a Nova Esteira. Aí, Carol, acho que você falou que tava ouvindo. Você tem bastante contexto também. Tem mais algum ponto que eu não falei que você queira falar?  
**Carolina Gancev:** Não, acho que é isso mesmo. Eh, Tati, obrigada. Aqui é mais a ideia da gente ver como conectar as duas pontas. Por isso que a gente te chamou aqui, Léo, paraa gente entender se tem esforço do nosso lado e e qual é o tamanho do esforço, quanto daria para priorizar, enfim, acho que é melhor melhor aqui a te ouvir.  
   
 

### 00:02:17

   
**Carolina Gancev:** Yeah.  
**Leonardo Cruz:** Tá, eu tô eu tô pensando aqui porque eu acho que eu não sei a resposta nesse momento, porque talvez tivesse alguém técnico, eu posso ver se alguém consegue, porque eu não consigo nem dimensionar nesse momento a a alteração. Essa é é a minha dor. Não consigo saber exatamente onde a gente teria que atuar, mas a gente tá fazendo agora uma iniciativa de parcerias que a gente termina na próxima semana. Eh, espaço para atuar a gente tem. Eu preciso mesmo realmente conversar com o time para tentar entender qual que seria o nosso a nossa necessidade nessa implementação da nova esteira.  
**Aurelio Saraiva:** Eh, eh, a gente pode fazer um outro papo com o time, né? Mas dando um panorama assim, eh, basicamente a a esteira atual, né, nova, né, e a esteira antiga, né, ela elas não basicamente não se não se conversam, tá? Eh, e dentro da estrutura de B2B e parcerias ali, né? Eh, todas as chamadas de que os parceiros fazem com as nossas aplicações, elas se conectam basicamente ao core, né? Ao core, ao MDO e tudo mais, né? Então, eh, nesse ponto eu já vejo aí eh uma bifcação eh grande, né, de se conectar à esteira antiga versus se conectar à esteira nova, tá?  
   
 

### 00:03:51

   
**Aurelio Saraiva:** E aí tem outro ponto também aí que eu vejo que é eh coleta de status que vocês notificam ali para os parceiros ver hoje vem isso vem do core, né? E vocês meio que comportam isso. Então vocês vão ter que começar a calcular isso de outro de outro local também, tá?  
**Leonardo Cruz:** Hum.  
**Aurelio Saraiva:** Tô jogando só informação aqui, tá?  
**Leonardo Cruz:** Tá  
**Aurelio Saraiva:** Eu não eh só para você ter uma ideia, tá?  
**Leonardo Cruz:** bom.  
**Aurelio Saraiva:** E outro ponto também que eu vejo de ponto de atenção é é fiquei sabendo que parceria estava fazendo um teste de  
**Leonardo Cruz:** Uhum.  
**Aurelio Saraiva:** integrar a experiência de contratação dentro do aplicativo do parceiro,  
**Leonardo Cruz:** Sim.  
**Aurelio Saraiva:** tá? Esse é outro ponto que impacta também,  
**Leonardo Cruz:** M.  
**Aurelio Saraiva:** ou seja, porque são eh esteiras diferente, ou seja, a esteira que foi integrada com o parceiro não é a mesma esteira que tá sendo criada aqui. Então isso teria que ser refeito, reimplementado, talvez no parceiro ou algumas adaptações para fazer funcionar, tá? Eh, deixa eu ver se eu lembrei de mais alguma coisa. Eh,  
**Leonardo Cruz:** Mas olha,  
   
 

### 00:04:52

   
**Aurelio Saraiva:** esse que eu lembrei de cabeça agora,  
**Leonardo Cruz:** ele tá car acho que reagia a isso.  
**Aurelio Saraiva:** tá?  
**Carolina Gancev:** Оa.  
**Leonardo Cruz:** Cara, você acho que reagia a isso, ó. Eh, então a gente não vai mais ter a esteira antiga, as duas existindo ao mesmo tempo. Então, a gente vai desligar e ela vai parar de funcionar, a gente vai migrar paraa  
**Tatiana Nogueira:** Isso.  
**Leonardo Cruz:** nova.  
**Tatiana Nogueira:** O plano é até o final do ano a gente ter essa migração. Aí acho que vai ter algum percentual de leitos que não vão ficar na nova esteira por alguma questão que a gente vai entender que não faz sentido migrar, mas a ideia é que todos os líderes e parceiros, né,  
**Leonardo Cruz:** M.  
**Tatiana Nogueira:** por exemplo, estejam na nova esteira. E aí tem esse ponto que o Aurélio falou que é super importante, a gente não vai ter mais o core, né? Eh, então se tem essa dependência aí do core aí já é o primeiro ponto.  
**Carolina Gancev:** Eh, eu acho que aqui a gente tem que trabalhar em duas frentes, tá? Tem que bifurcar um pouco. A primeira é atender uma necessidade inicial de entender como conectar a parceria já assim.  
   
 

### 00:05:51

   
**Carolina Gancev:** E aqui a minha sugestão seria a gente selecionar um parceiro em um caso, porque se a gente for olhar para toda a parceria, a gente vai ter essas diferenças. Tem gente que conecta direto na PI, tem gente que tá lá no portal, tem gente com o PicPay que a gente tá embedando a jornada lá dentro. Então, nessa primeira bifurcação, eu aí é um trabalho de lição de casos, talvez eu e o Léo aqui, de entender qual seria o melhor caso de uso pra gente já pougar agora para testar rápido, prender rápido um percentual e a gente entender como funciona. Tem uma outra bifurcação que é a migração dos sistemas de B2B para fora do core. E aqui é um outro trabalho que confesso que estava fora do nosso radar. A gente nem tava pensando nisso pros próximos quarters, tá? Então acho que aqui são duas frentes e a gente tem que trabalhar nas duas em paralelo, uma para agora, curto prazo e a outra pra gente já pensar em talvez Q3, começar a pôr a mão nisso, fazer spikes ou fazer discovers para entender como fazer essa migração para tirar as dependências do core e ajustar tudo que tá lá, tá? Então acho que seria importante a gente pensar nesses dois caminhos. Yeah.  
   
 

### 00:06:57

   
**Renan Santos:** Você vai comentar sobre isso primeiro?  
**Aurelio Saraiva:** Eh, eu comentar bem fofocação também ali. Eh, a gente tem uma outra também que são parceiros que não chega a VIP, né, que são parceiros que chegam diretamente no LFM através de link tagados, coisas assim, né? Então, esses daí eles já poderiam ser impactados diretamente se a gente decidir eh direcionar esses clientes, né? Eh, então assim, a gente tem aqui a gente recebe integração, depende dependência do corpo, mas quem vem via lead form, né, esse não tem uma dependência tão forte, é a mesma dependência que a gente já tem como qualquer lead que entra na Credita, tá? A gente só teria que entender as particularidades desses desses  
**Tatiana Nogueira:** Não, só uma dúvida, desculpa, só faço só para tirar uma dúvida.  
**Aurelio Saraiva:** clientes.  
**Tatiana Nogueira:** Eh, então que você tá falando, Auréliia, tipo, se for um parceiro que é API, aí é mais complexo pra gente colocar, é mais fácil pegar esse link, tá? Tá bom. M.  
**Aurelio Saraiva:** Isso eu não sei a volometria, tá? A gente teria que ver com a volumetria, né? E se tem alguma particularidade específica para esses lís, tá?  
   
 

### 00:08:01

   
**Ronaldo Dias:** Acho que só forando fila, T, acho que esse perfil que tá guiado é o afiliados de homem. Acho que o conceito deve ser igual. Ele entra com a marcação, basicamente uma captação que a gente paga uma comissão, mas a jornada dele é toda online com a gente, né? Deve seguir o mesmo formato de um cliente online padrão, eu imagino.  
**Carolina Gancev:** Tá. E eu chuto que é maior,  
**Ronaldo Dias:** Então esse aí na verdade teria mudança nenhuma entre online,  
**Renan Santos:** Вот.  
**Carolina Gancev:** é o mais fácil. É,  
**Ronaldo Dias:** né? seria is seria também transparente.  
**Carolina Gancev:** é o teu chuto que a volumetria para a PI é maior, tá? do que dessas daí de afiliados em alto.  
**Renan Santos:** Bom, eu ia comentar bem nessa linha daí,  
**Aurelio Saraiva:** Mhm.  
**Leonardo Cruz:** Não, isso  
**Renan Santos:** eh, Léo, acho que essa visão de quais parceiros tem uma experiência própria full, quais são afiliados, né, e envio a gente paraa experiência ou se tem algum cenário em que ah a partir da PQ só lead passa pra nossa experiência, sabe? Ele tem um uniforme próprio, aprova lá, mas manda para PQ e da PQ. Esse também poderia entrar hoje eh nessa já nessa esteira nova, tá?  
   
 

### 00:09:04

   
**Renan Santos:** VPI é mais complexo, experiência interna normalmente é VPI, né? Então não funcionaria. Em outro ponto só, eu sei que tem na aí eu não sei se é o Léo que vai saber ou a Carol também, eu sei que alguns parceiros têm algumas definições já na ao longo da esteira, tá? Algumas regrinhas ao longo da esteira no atendimento comercial. A gente tem um lá que não recebe, a gente não manda notificação pro e-mail, pro WhatsApp, pro cliente dele, porque ele faz essa comunicação. Acho que é um só que tem isso, né? Mas pode ser que tenha outras peculiaridades para alguns parceiros específicos. Esse seria legal a gente tirar também, se a gente tiver um mapeamento, sabe, de parceiros que t alguma alguma regra adicional do ponto a ponto da serra ali também, seria bom incluir, porque a gente não vai ter esse atendimento comercial, não vai ter essas regras aí no na nova esteira.  
**Ronaldo Dias:** É o que eu ia só trazer aqui também de input, gente, eh na hora da gente mapear o us público, tudo, eh, levar em consideração volume, porque talvez não paraa primeira entrega necessariamente, a gente pode começar com o que for mais simples, tá? Mas no numa estratégia de evolução aí pra gente poder ampliar, eh, talvez a gente tenha um conjunto de funcionalidades, features ali que funcione como 8020, tá?  
   
 

### 00:10:18

   
**Ronaldo Dias:** Eh, lembrando que o nosso objetivo no fim do ano é ter a maior parte dos clientes de alto na esteira nova. Então, eu não sei quanto representa hoje os leaders de parceiros, mas imagino que deve ser significativo e talvez estão concentrados em alguns parceiros específicos, né? Eu acho que até numa conversa que eu participei, eu vi eu vi o SV falar de forma muito pessoal do BigPay, por exemplo. Imagino que deve ser bastante representativo pra gente. Então, às vezes a gente tem alguém aquele parceiro com conjunto X de características que a gente atendendo a gente consegue contemplar, sei lá, 80% do que são as nossas parcerias. Então, só tem isso em mente porque no final do ano eh que facea porque a gente no fim do ano tem que estar em 90% dos contratos passando pela nova esteira. Então, se a gente se limitar só no perfil que talvez é muito simples e talvez não ter esse olhar no no que for mais amplo, a gente pode acabar se limitando no resultado,  
**Tatiana Nogueira:** que é que é o que a Carol falou,  
**Ronaldo Dias:** tá?  
**Tatiana Nogueira:** né, pra gente olhar para as duas vertentes, um mais a curto prazo e outro a média longa.  
**Ronaldo Dias:** Exato.  
**Aurelio Saraiva:** Eh, já nem lembro o que eu ia falar. Pode passar aí, Lucas.  
   
 

### 00:11:30

   
**Lucas Satiro:** Não, eu acho que é só para para reforçando aqui o que o Ronaldo falou, tá? Então, parcerias hoje ele é por volta de 41% da nossa originação. E aí, como ele tava falando, tem esses parceiros que são mais importantes aqui. O principal e aí como lá eu disse aqui no chat, seria o Picpay e o Serasa que são os que mandam mais leads. Tem outros aqui também que não são tão fortes em originação, mas mandam muito leitad e aí seria easy cred. Tem ali vários parceiros que acabam fazendo isso.  
**Tatiana Nogueira:** E Serasa e Picpay são API. Que m\*\*\*\*.  
**Carolina Gancev:** PP é essa que a gente tá vendo de fazer a jornada embedada?  
**Tatiana Nogueira:** Tá, mas por um lado a gente começa testando com o link tagado, que é o que menos impacta a originação. Beleza? E dando certo, a gente já pensa ali no curto barra médio prazo trazer ou Serasa ou PicPay, né?  
**Lucas Satiro:** M.  
**Carolina Gancev:** Eu acho que vai ter que serasa.  
**Renan Santos:** Mas essa experiência,  
**Lucas Satiro:** M.  
**Renan Santos:** o o Pquipe é a API,  
**Carolina Gancev:** Tati  
**Renan Santos:** mas se ele vai ter uma experiência embedada na prática, em que em que momento que ele embeda a experiência nossa?  
   
 

### 00:12:31

   
**Renan Santos:** não é uniforme, então, né? Ele ele trata de  
**Carolina Gancev:** é depois ele qualifica o lead. Aí no momento que a pessoa tem a oferta feita para ela, eh hoje a gente faz um transbordo paraa nossa experiência. E em muitos casos tem uma fricção que a pessoa tem que fazer o login e aí aquele rolê do login que todo mundo já  
**Renan Santos:** Certo.  
**Carolina Gancev:** conhece. Então a ideia de solução aqui para esse problema foi vamos embedar a nossa jornada dentro do PPay pra pessoa não sair do app. Então ela faria hub de documentos, biometria, tudo lá dentro. Eh, isso ainda tá em discovery, tá? Acho que a última aí o Léo pode dar um status melhor, mas a gente tava tentando entender, por exemplo, como embedar a nossa biometria que já é embedada dentro de um de uma outra experiência. A gente seria o do ED e isso era uma coisa que a gente tava investigando. Dentre outras coisinhas mais técnicas que a gente tá, isso tá em spike, a gente ainda não começou o desenvolvimento,  
**Renan Santos:** Вот.  
**Carolina Gancev:** tá? Mas é uma das coisas que é a principal aposta para PICP, porque a gente já tem alguns cheiros de que isso eh vai aumentar completamente a nossa conversão neles.  
   
 

### 00:13:37

   
**Carolina Gancev:** A gente tem um hoje a gente tá em 23 milhões PPay mais ou menos. A nossa meta é chegar em 30 milhões, que é uma meta mais agressiva. No.  
**Aurelio Saraiva:** Tá? É,  
**Renan Santos:** Eh,  
**Aurelio Saraiva:** esse é o ponto que você olhar a parte de autenticação, tá, Carol? autenticação é bem crítica aí, porque hoje a nova experiência ela tem uma uma camada muito forte de autenticação na frente. E como é que o parceiro vai ter essa autenticação se ele não passar pela autenticação nossa, né? Então a gente precisa ver como é que a gente faz esse depara,  
**Renan Santos:** Boa. Eh,  
**Aurelio Saraiva:** tá?  
**Renan Santos:** eu eu achei que tava vendamento porque eu já vi alguns códigos disso, tá? Eu achei que já tava sendo desenvolvido, mas deve ser teste. Então, mas eles vão vão fazer o esquema que o LFM faz na hora ali de fazer o primeiro token,  
**Leonardo Cruz:** É  
**Renan Santos:** sabe? Primeira autenticação já dentro do,  
**Leonardo Cruz:** isso.  
**Renan Santos:** né?  
**Leonardo Cruz:** A gente o o login a essa parte do da autorização ainda tava no contexto aqui de exist.  
   
 

### 00:14:29

   
**Leonardo Cruz:** E daí era essa ideia, se fosse o primeiro lead da pessoa na Creditas, eh, ele não precisava fazer o login, a gente girava o token. Se ele fosse return, ele fazia login e daí depois do login, a gente plugava em autoe equity. e tá em desenvolvimento. A gente tá conversando até com o Gui, e com mais alguma outra pessoa sobre essa questão dos componentes embedados, porque nas conversas iniciais assim, a gente entendido que era mais questão de especificação do parceiro, de autorização do que desenvolvimento. Mas tô pensando aqui, porque se a gente quer até o fim do ano ter 95% de de leades entrando no na esteira nova, não migrar o PIC, deixar o PicPay desenvolver essa esse ed é uma experiência ruim que ele vai desenvolver agora e até o fim do ano ele vai ter que parar de usar.  
**Renan Santos:** Mas não mudaria,  
**Leonardo Cruz:** Eu acho que a gente tem  
**Renan Santos:** não mudaria, Léo, desculpa. Eh, não teria não teria problema, não, tá?  
**Leonardo Cruz:** perdão.  
**Renan Santos:** Hoje não dá para jogar para esteira nova porque vocês estão pegando pós oferta. Eh, e a oferta a gente bifurca antes, a gente bifurca depois da PQ, tá? Então hoje não daria para colocar PicPay na nova,  
   
 

### 00:15:31

   
**Leonardo Cruz:** Tá.  
**Renan Santos:** mas essa experiência do bed, ela também funcionaria na nova, tá? Porque o o a autenticação que vocês estão fazendo é antes, né? É antes de de cair pra gente,  
**Leonardo Cruz:** Ah.  
**Renan Santos:** já viria autenticado quando quando redirecionar pra rota da nova. Funcion funcionaria normal. O único ponto é que ele vai ter a ficção, não é o login, tá? Mas vai ter ficção do ATP. Isso a gente tem na nova como obrigatório, mas é bem mais bem mais fluida do que a do login atual.  
**Leonardo Cruz:** Так.  
**Carolina Gancev:** Ô, Renan, é que a dúvida aqui é mais uma fricção com o parceiro, porque a gente vai ter que vai ter que desenvolvimento, vai ter desenvolvimento do lado deles. Aí acho que o ponto que o Léo tá trazendo é a gente uma vez andando do nosso lado, a gente pode liberar pro parceiro desenvolver e não vai ter retrabalho do lado deles ou é melhor a gente esperar para ter mais clareza para eles desenvolverem lá?  
**Leonardo Cruz:** Sì.  
**Carolina Gancev:** No.  
**Renan Santos:** Vai ter retrabalho por causa da integração com a PI, né? A Murélio pode confirmar.  
**Aurelio Saraiva:** É, eu acho que é vai num certo grau vai ter retrabalho, tá?  
   
 

### 00:16:28

   
**Aurelio Saraiva:** Eh, o que dá para fazer é a gente acompanhar de perto para garantir que o que eles estão fazendo, né, já seja dentro de um de um formato que poderia ser migrado, ou seja, a gente muda para esteira nova, né, de forma transparente, que eles não precisam fazer muitas mudanças do lado deles, né? Então, nesse ponto, talvez que a gente precisa alinhar mais e garantir que que o que eles estão fazendo é compatível com a com a antiga e com a  
**Carolina Gancev:** Так. M.  
**Aurelio Saraiva:** nova.  
**Renan Santos:** E depende também do quanto que a gente eh faz o intermédio ali, tá, para as APIs lá de B2B, porque em teoria vai ter mudança de qualquer forma, tá? Hoje ele cria um lead na esteira atual, ele vai ter que passar a criar um lead na nova. Só que eu imagino que hoje não é o parceiro que faz isso, né? Ele tem uma uma PI nossa lá que é de de do Bitb.  
**Ronaldo Dias:** Ele bate na B2BI e a B2BI bate em acquisition. Acquisition emit e a gente escuta  
**Renan Santos:** Isso. Então, a mudança é, desculpa,  
**Ronaldo Dias:** aqui.  
**Renan Santos:** a mudança provavelmente vai ser da Bitb, não precisa o parceiro mudar, tá?  
   
 

### 00:17:25

   
**Renan Santos:** Óbvio que talvez tenha alguma outra mudança que ele tem que trocar ali, mas não teria  
**Ronaldo Dias:** É, e da jornada eu acho que vai ser tipo um iframe renderizando uma rota nossa, né? Eh, aí temos muitas escolhas aqui. Dá para fazer até transparente pro parceiro, se a gente quisesse essa etapa, eh, dando um redirect na nossa na nossa jornada ou fazendo ele mudar o RL mesmo para URL da jornada nova, né, nesse ponto da mais visual da experiência, tá em edada ali.  
**Carolina Gancev:** É, e é até melhor porque a gente tá na nova, tem a vai ter a nova hub, né, que tá muito melhor em termos de usabilidade e acompanhamento do status do pedido. Então,  
**Aurelio Saraiva:** Mas ô Carol,  
**Carolina Gancev:** para seria bom.  
**Aurelio Saraiva:** mas uma dúvida na experiência embedada do do PP Pay,  
**Carolina Gancev:** Oi,  
**Aurelio Saraiva:** né, a gente vai remover header e  
**Carolina Gancev:** cara. Não sei detalhe. Você sabe,  
**Aurelio Saraiva:** footer  
**Carolina Gancev:** Léo? Eu eu acho que acho que não. A gente vai remover.  
**Leonardo Cruz:** Remove, remove.  
**Carolina Gancev:** Ah,  
**Leonardo Cruz:** Tipo,  
**Carolina Gancev:** vai remover.  
**Leonardo Cruz:** ele ele não vê a página da Credita,  
   
 

### 00:18:25

   
**Ronaldo Dias:** duplicar.  
**Leonardo Cruz:** ele vê como se fosse o aplicativo do Picpay.  
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** é como se false o web viv da É como seria o web vivw nosso aplicativo,  
**Carolina Gancev:** Ele vê como se fosse o Tá,  
**Leonardo Cruz:** Isso,  
**Aurelio Saraiva:** né?  
**Leonardo Cruz:** isso,  
**Aurelio Saraiva:** Basicamente,  
**Leonardo Cruz:** isso mesmo.  
**Aurelio Saraiva:** eh, só pra gente pensar nesse ponto aí,  
**Carolina Gancev:** entendi.  
**Aurelio Saraiva:** porque a gente tem que parametrizar isso para conseguir eh remover, né? Não é tão complexo, mas o pessoal precisa ter esse em mente.  
**Carolina Gancev:** Tá. Então, acho que só pra gente aproveitar aqui os minutos finais e fechar. Então, a gente acho que tem três frentes, tinha falado duas, agora são três. A primeira é entender curto prazo o que que a gente já pode conectar no novo autoequity nas próximas, sei lá, três semanas para já aprender rápido e testar.  
**Tatiana Nogueira:** que link tá guiado,  
**Carolina Gancev:** Mete prazo,  
**Tatiana Nogueira:** certo?  
**Carolina Gancev:** que é, provavelmente o link tá guiado, mas eu esperaria o Léo se aprofundar com o time técnico para ver se é isso mesmo, tá? Pode ser que a gente chegue numa conclusão diferente, mas vamos solução de curto prazo para testar rápido e aprender rápido.  
   
 

### 00:19:12

   
**Carolina Gancev:** E aí aqui a ideia não é conectar 100% dos links tagados, é pegar uma parcela disso pra gente também entender como é que vai funcionar na esteira,  
**Aurelio Saraiva:** Ja.  
**Carolina Gancev:** né, e aumentando aos poucos. Segundo médio prazo, aí é um trabalho mais meio e do Léo junto com vocês no paralelo para entender o a refaturação, né, como a gente migra tudo para fora do core pro novo autoepit, tá? E é em que prazo a gente vai fazer isso também. E o terceiro que eu acho que tá mais comigo nesse primeiro momento, que é a negociação do PicPay, pra gente conversar com o parceiro, para entender timings aqui, tempos e movimentos, para ver o se faz sentido. Se eles forem, eles não vão implementar para já, mas assim, se forem implementar agora, a gente acompanhar de perto para garantir que a migração lá na frente vai ser mais similar. Se eles não forem implementar agora, talvez o pedido aqui para negociar e esperar pra gente ir direto novo Autox. está comigo, porque aí eu vou voltar lá com J no time de parcerias, entender com quente tá essa negociação com Pay, como que tá rodando e ver em que pack a gente pode eh trazer essa negociação, tá? Então, a gente tem esses três xudus, acho que os dois primeiros, eu e o Léo aqui, voltar para casa e estudar e o terceiro comigo e uma vez que eu tenho a definição, a gente decide como seguir, tá?  
   
 

### 00:20:29

   
**Tatiana Nogueira:** Tá.  
**Carolina Gancev:** E aí contar com a ajuda de vocês aí para dar suporte para pro Léo entender todos os os parâmetros.  
**Tatiana Nogueira:** Tá. E aí, Léo, quando você quiser, eh, se quiser puxar uma reunião, eh, comigo, com o Renan, com o Ronaldo, Aurélio, com alguém técnico do seu time, pode puxar já, tá? Na semana que vem, enfim, que essa semana é mais curta, né? E aí até você levantar os pontos, mas acho que talvez tenham dúvidas ali do lado de vocês também. Daí a gente pode se reunir de novo. Gente,  
**Leonardo Cruz:** Pode deixar.  
**Tatiana Nogueira:** acho que é a primeira reunião que eu saio sem coisa para para mim.  
**Aurelio Saraiva:** Tá,  
**Tatiana Nogueira:** Coisa boa.  
**Aurelio Saraiva:** tá. Eh, eu acho que é só só um ponto, eu acho que é legal a gente avançar bastante com o descovery disso aí, sabe? Refinamento e tudo mais. Agora em Q2, sabe? Eh, para assim, se a gente tiver que priorizar alguma coisa em Q3, né? Se a gente não conseguir andar com alguma coisa, né, que Q3 seja execução, né? Não seja pra gente ficar fazendo descover e mapeamento do dos pontos ainda, porque senão a gente não chega no final,  
**Carolina Gancev:** Sim, concordo. Uhum. A gente vai entender aqui o tamanho do esforço e aí ver como prioriza aí,  
**Aurelio Saraiva:** né?  
**Carolina Gancev:** Tati, amanhã no GT, se você quiser levar alguns boletes sobre isso, eu te ajudo. Aí a gente,  
**Tatiana Nogueira:** Tá bom.  
**Carolina Gancev:** se quiser montar,  
**Tatiana Nogueira:** Acho que é bom.  
**Carolina Gancev:** a gente fala juntas,  
**Tatiana Nogueira:** Põe um slide resumo lá.  
**Carolina Gancev:** tá bom?  
**Tatiana Nogueira:** Fechado, gente.  
**Carolina Gancev:** Valeu, gente. Obrigada.  
**Tatiana Nogueira:** Obrigada.  
**Leonardo Cruz:** Obrigado, gente.  
**Tatiana Nogueira:** Valeu,  
**Leonardo Cruz:** Вот.  
**Aurelio Saraiva:** Valeu,  
**Ronaldo Dias:** Valeu,  
**Aurelio Saraiva:** hein?  
**Ronaldo Dias:** pessoal. Yeah.  
   
 

### A transcrição foi encerrada após 00:21:57

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr