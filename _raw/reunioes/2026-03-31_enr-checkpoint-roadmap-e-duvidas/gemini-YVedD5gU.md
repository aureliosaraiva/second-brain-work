# ð Observações  

 31 de mar. de 2026

## EnR-Checkpoint-Roadmap e dúvidas

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Fabio Zveibil](mailto:fabio.zveibil@creditas.com.br) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Jean Meira](mailto:jean.meira@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com) [~~Andre Zandona~~](mailto:andre.zandona@creditas.com) [~~Renato Gonçalves~~](mailto:renato.goncalves@creditas.com.br)

Anexos [EnR-Checkpoint-Roadmap e dúvidas](https://www.google.com/calendar/event?eid=MDY1cmoxY240YTE4ZWJhamI3NnByOTJuNG5fMjAyNjAzMzFUMTQwMDAwWiBhbWFuZGEuY2FzdGFuaGVpcmFAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.lohoal6u0m6d) 

  

### Resumo

O encontro debateu a criação de um agente de regulamentos e a necessidade urgente de unificar políticas de renegociação complexas, com foco na atualização da arquitetura do programa de reestruturação para ser mais flexível e agnóstica a canais.  
  
**Regras RENEG são Informais**  
A informalidade e inconsistência nas regras de renegociação (RENEG) demandam a unificação e estruturação de todas as políticas. Foi decidido empacotar todas as regras em um conjunto estruturado de pedidos de alteração ou aprovação de fundos.  
  
**Arquitetura de Reestruturação Apresentada**  
A arquitetura atualizada do programa de reestruturação foi revisada, com a intenção de ter um fluxo de pré-aprovação e política de crédito única. A arquitetura deve garantir que a elegibilidade do fundo seja duplamente checada via APIs e o sistema Crivo.  
  
**Flexibilidade e Agnosticismo de Canal**  
Foi confirmado que o projeto visa uma reestruturação ultra flexível, usando variáveis e não pacotes fixos de negociação para o cliente. A solução deve ser agnóstica entre os canais (aplicativo, WhatsApp, operação) para garantir que as regras e a experiência sejam idênticas em todos.

### Detalhes

  - **Apresentação de Agente Especialista em Regulamentos**: Fábio Zveibil e Luccas Speranzini discutiram a criação de um agente especialista em regulamentos dos fundos da Creditas, notando que, embora seja útil, o agente tem sido bastante literal nas suas respostas iniciais ([00:00:00](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.chvoup2z9pg6)). Luccas Speranzini confirmou que pegou apenas os regulamentos mais recentes para a sua criação ([00:03:38](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.dhi3t43yrzk3)).
  - **Desafio na Consolidação de Regras de Renegociação**: Foi discutido que as regras para renegociação (RENEG) são complexas e inconsistentes, envolvendo regras aplicadas pela operação (Jean Meira), pelo sistema, políticas antigas (escritas em 2020) e regulamento do fundo. Luccas Speranzini observou que há também "mitos" na história da empresa que complicam o entendimento das regras ([00:04:16](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.lc8x0n38nu1)).
  - **Necessidade de Unificação e Estruturação das Políticas de RENEG**: Fábio Zveibil e Luccas Speranzini concordaram que é necessário empacotar todas as regras, escritas ou não, em um conjunto estruturado de pedidos de alteração ou aprovação do fundo, pois a situação atual é de grande informalidade ([00:06:16](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.tsl28unxxxf)). Fábio Margulies se comprometeu a ajudar a resolver a questão das políticas e o relacionamento com o fundo ([00:05:13](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.877cpremvqj5)).
  - **Visão Ideal de Renegociação Flexível**: Fábio Margulies argumentou que a empresa não deveria ter tipos fixos de RENEG, mas sim focar nos problemas do cliente e nas variáveis que eles apresentam, como o valor que conseguem pagar e a necessidade de prorrogação ([00:07:11](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.fn4kmx3z8dlp)). A abordagem ideal seria trazer o valor a presente, ajustar as condições do cliente e criar um novo fluxo de parcelas, ao invés de usar opções rígidas e pré-codificadas ([00:08:11](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.wnalnnmjsvtn)).
  - **Atualizações sobre a Arquitetura do Programa de Reestruturação**: Amanda Martins Castanheira iniciou a apresentação de uma agenda recorrente para discutir o programa, revisando a arquitetura atualizada que foi apresentada ao Sérgio ([00:08:11](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.wnalnnmjsvtn)). Ela mencionou que o time de crédito levantou preocupações sobre as políticas de risco e crédito relacionadas ao prazo durante a \*planning\* ([00:09:27](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.qvuzhiqp6e6g)).
  - **Discussão sobre Pré-aprovação e Política de Crédito**: Eduardo Costa complementou a discussão sobre política de crédito, sugerindo que o fluxo de pré-aprovação para operações internas de reestruturação seja diário, o que aumentaria a assertividade em relação ao processo atual (que roda a cada 10 ou 15 dias) ([00:09:27](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.qvuzhiqp6e6g)). A intenção é que essa política seja única para reestruturação, considerando todos os cenários, como \*upsell\* ou extensão de contrato, e já trazendo as opções disponíveis para cada cliente ([00:10:41](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.pxcxk9ax3rxs)).
  - **Integração das Regras do Fundo na Arquitetura**: Luccas Speranzini perguntou como as regras do fundo seriam parametrizadas, e Amanda Martins Castanheira confirmou que a elegibilidade do fundo seria verificada via APIs internas e o sistema Crivo, para que haja uma dupla checagem do que cada fundo permite ([00:11:54](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.m4q7arec25az)). O objetivo é que, mesmo que o fundo não permita algo, a arquitetura permita buscar uma alternativa, como a recompra ou o refinanciamento, para não impedir o cliente de renegociar ([00:13:16](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.bp2fjdgew1ff)).
  - **Gargalo de Contratos Inadimplentes e Flexibilidade da Arquitetura**: Fábio Zveibil expressou preocupação sobre clientes inadimplentes, mencionando que investidores não aceitam contratos nessa situação, o que deve ser considerado ao buscar soluções criativas ([00:14:31](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.z0ukc87qpigu)). Eles concordaram que o mais importante é que a arquitetura não barre a flexibilidade, mas que o fluxo normal deve sempre checar se a ação é permitida ou não ([00:15:49](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.e7qx1h5wh5yi)).
  - **\*\*Flexibilidade da Proposta (\*Proposal\*) e Recursividade\*\***: Fábio Zveibil levantou a questão da recursividade da proposta, que precisa ser atualizada com novas informações, como dados de cliente ou cálculos internos, e questionou se a arquitetura suportaria essa flexibilidade ([00:16:48](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.amzzju2fo0u0)). Eduardo Costa explicou que, na primeira entrega, o componente de \*proposal\* funcionará de forma similar ao que existe hoje, dependendo de um maior número de dados, mas que a evolução futura permitiria a geração de propostas com menos dados e menor confiança ([00:18:10](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.ovm1tqxyai4y)).
  - **\*\*Componentes de \*Engine\* e \*Refluxo\* de Dados\*\***: Eduardo Costa esclareceu que o \*proposal\* não conhece o fluxo completo, mas sabe calcular uma proposta quando solicitado, e que os modelos de risco estão no \*decision engine\*. Em um cenário de refluxo de dados (por exemplo, mudança de renda), o orquestrador criaria uma tarefa para o \*proposal\* recalcular a oferta ([00:22:15](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.czwx58df1wyt)).
  - **Discussão sobre a Ordem dos Componentes: Contrato vs. Desembolso**: Houve uma discussão sobre a ordem dos componentes, particularmente o \*Contract\* e o \*Banking\*, onde Luccas Speranzini sugeriu que a emissão do contrato poderia ser antecipada, independentemente da política de desembolso ([00:25:57](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.p022lbtb2twz)). Eduardo Costa reconheceu que o desenho atual é baseado no fluxo existente e que o componente de contrato precisará evoluir para ter mais flexibilidade e suportar a emissão do contrato antes da formalização e desembolso ([00:28:21](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.ur53kdp5jcav)).
  - **\*\*Roteiro (\*Roadmap\*) e Casos de Uso (Q2, Q3, Q4)\*\***: Amanda Martins Castanheira apresentou o \*roadmap\*, que inclui para o Q2: mapeamento de regras e fluxo de arquitetura para o caso de \*top-up\* no Auto Equity, com refinanciamento e criação de CCB mãe, jornada de autosserviço no aplicativo e backoffice ([00:31:50](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.l7pls1aiaei5)). Para o Q3, a meta é implementar casos de reestruturação na nova jornada, e para o Q4, disponibilizar a central de negociação no aplicativo para clientes ([00:45:58](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.xmjbu9dj7hhl)).
  - **\*\*Cobertura de Casos Específicos (\*Returning\*, \*Cross-sell\*, \*Re-top\*)\*\***: Luccas Speranzini levantou três casos a serem considerados: clientes que quitaram (\*returning\*) e querem novo empréstimo, \*cross-sell\* de Auto Fin para Auto Equity, e \*re-top\* (múltiplos \*top-ups\*) ([00:33:07](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.ljaqon9i7kmi)). Amanda Martins Castanheira indicou que o caso de \*re-top\* está contemplado, mas que os outros dois não estão sendo tratados especificamente ([00:34:24](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.nc0ujkmf84qe)).
  - **\*\*Tratamento de Clientes Quitados (\*Repeating\*) e Uso do \*Behavior\*\*\***: Fábio Zveibil e Luccas Speranzini discutiram que os clientes quitados (chamados \*repeating\* com saldo zero) não deveriam ser tratados como clientes de primeiro empréstimo (\*first loan\*), mas sim como clientes com histórico ([00:35:24](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.eqgy2m2klahf)). Fábio Zveibil ressaltou a importância de que a nova arquitetura considere nativamente o \*behavior\* na decisão e recupere os dados internos, evitando a criação de fluxos específicos e desnecessários ([00:36:19](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.jmatx3mmamuu)) ([00:41:26](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.ieio8c1jk917)).
  - **Implicações da CCB Mãe na Desalienação do Bem**: Foi levantada a preocupação sobre o que acontece com a CCB mãe quando um contrato filhote é quitado, e se o bem seria desalienado automaticamente ([00:41:26](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.ieio8c1jk917)). Fábio Zveibil sugeriu que deveria haver uma jornada para o cliente escolher manter o veículo alienado (como um \*opt-in\* para benefícios futuros) ou solicitar a desalienação ([00:42:35](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.aupzsqmboduh)). Fábio Margulies concordou em levar o ponto para a Gabi e Nalu (da SCD) para revisão, já que a desalienação é hoje acionada automaticamente ([00:43:29](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.xr8unwzd6tv1)).
  - **\*\*Flexibilidade da Renegociação e Canais \*Omnichannel\*\*\***: Luccas Speranzini questionou se o sistema estaria sendo projetado para ter uma reestruturação ultra flexível, em vez de produtos fixos, e Amanda Martins Castanheira confirmou que a ideia é usar variáveis (como tempo de carência e valor da parcela) e não pacotes fixos ([00:45:58](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.xmjbu9dj7hhl)). Fábio Zveibil reforçou que as combinações de negociação deveriam ser disponibilizadas de forma agnóstica entre todos os canais (aplicativo, WhatsApp, operação) ([00:48:13](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.rcn9sp6y9mr9)).
  - **Implementação Incremental e Agnosticismo de Canais**: Eduardo Costa concordou que a implementação de canais deve ser incremental (começando pelo aplicativo como entrega principal) ([00:51:05](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.9yzyz4p6zzhv)). Fábio Zveibil enfatizou que a solução por trás deve ser agnóstica para garantir que a experiência e as regras sejam idênticas em todos os canais, evitando que funcionalidades só possam ser realizadas via operação manual ([00:53:35](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.ulkkw9ko1vw)) ([00:55:47](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.235pe4qfiqce)).
  - **Uniformidade das Regras de Negociação entre Auto Equity e Auto Fin**: Fábio Zveibil recomendou que os produtos de negociação e reestruturação sejam tratados de forma igual para Auto Equity e Auto Fin, já que a cobrança não diferencia os clientes após a originação ([00:55:47](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.235pe4qfiqce)). As preocupações com elegibilidade e LTV são específicas da originação e não do atendimento ou da renegociação ([00:57:01](https://docs.google.com/document/d/1PesovFqfwVxlFJ3c1GkH5mTYm2O-kXbQsE5YVedD5gU/edit?ouid=108913238464406425154#heading=h.siwy90q9p5w6)).

### Próximas etapas sugeridas

  - \[Fabio Margulies\] Analisar Relacionamento: Verificar a questão do relacionamento com o fundo.
  - \[Fabio Margulies\] Contatar Rafa Macedo: Falar com Rafa Macedo para verificar documentação e ativos existentes.
  - \[Fabio Margulies\] Mudar Desalienação SCD: Levar o ponto de desalienação de bens e CCB mãe para Gabi e Nalu na SCD. A SCD deve repensar o mecanismo de desalienação.
  - \[Amanda Martins Castanheira\] Verificar Behavior: Levar a questão do processamento de dados de behavior para o time. Confirmar se a consulta ocorre no Offers ou no motor de decisão.
  - \[Amanda Martins Castanheira\] Enviar Variáveis: Compartilhar a lista de variáveis consideradas para reestruturação.
  - \[Amanda Martins Castanheira\] Ajustar Materiais: Atualizar materiais para refletir que a negociação é a mesma para produtos Auto Equity e Auto Fin. Não deve haver diferenciação na implantação.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=j80Leoqtd5gYWtff4QnxDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 31 de mar. de 2026

## EnR-Checkpoint-Roadmap e dúvidas - Transcrição

### 00:00:00

   
**Amanda Martins Castanheira:** Oi.  
**Fabio Margulies:** E aí?  
**Amanda Martins Castanheira:** Eu sei que falamos hoje, mas acontecer. Eu vou acabar falando a mesma coisa, tá?  
**Fabio Margulies:** Não,  
**Amanda Martins Castanheira:** Aqui.  
**Fabio Margulies:** mas é bom porque vai ter outras pessoas falando aqui, então é bom pra gente  
**Amanda Martins Castanheira:** Sim,  
**Fabio Margulies:** alinhar.  
**Amanda Martins Castanheira:** tia.  
**Fabio Zveibil:** Ja.  
**Fabio Margulies:** Bom  
**Jean Meira:** Bom dia, pessoal.  
**Luccas Speranzini:** Bom dia,  
**Fabio Margulies:** dia.  
**Amanda Martins Castanheira:** Bom dia.  
**Fabio Margulies:** O que o que é feito em Reneg aqui impacta lá no final. Então saber mesmo.  
**Amanda Martins Castanheira:** Sim. Esperar um minuto.  
**Fabio Zveibil:** Ô, Fábio, o Lucas tá criando aqui um agente de eh especialista em regulamentos dos fundos de auto da Creditas, tá? Pois a gente, mas ele não é muito bom de responder ainda, né, Lucas? Ele é meio meio literal,  
**Luccas Speranzini:** Ele é bastante  
**Fabio Margulies:** Mas,  
**Fabio Zveibil:** né?  
**Fabio Margulies:** mas é,  
**Luccas Speranzini:** literal.  
**Fabio Margulies:** mas é que eu acho que ah, mas você, você conseguiu pegar todos os regulamentos para fazer isso?  
   
 

### 00:03:38

   
**Luccas Speranzini:** Peguei os últimos só. É o 10, 11, 12, acho.  
**Fabio Zveibil:** É só os que importam mesmo.  
**Fabio Margulies:** É, mas mas é que eu a gente precisa fazer, eu tava pensando nisso agora com com o Cloud de porque eu tô tentando ver de políticas, o pessoal tá me questionando de política. Falei: "Cara, eu não sei, eu não vou saber de cor, essas coisas". E aí, ah, aí o quem que tá fazendo? Era o Feiro, né? O Feir, mas isso aqui eu falei, cara, não sei, a gente vai ter que levantar. Falei: "Agora eu sei que isso é minha responsabilidade agora, mas não era." Aí agora eu vou atrás.  
**Fabio Zveibil:** É, então, mas esse foi um foi um rapidinho aqui só para tirar umas dúvidas,  
**Luccas Speranzini:** Mas  
**Fabio Zveibil:** mas acho que dá para fazer esse negócio bem estruturado. né?  
**Fabio Margulies:** Dá, dá para fazer, dá para  
**Fabio Zveibil:** Com o formativo novo.  
**Luccas Speranzini:** a gente teve uma reunião ontem sobre isso,  
**Fabio Margulies:** fazer.  
**Luccas Speranzini:** Fábio.  
**Fabio Zveibil:** Ah,  
   
 

### 00:04:16

   
**Luccas Speranzini:** Até bom a gente depois eh não.  
**Fabio Zveibil:** é.  
**Luccas Speranzini:** E sobre o sobre essas regras, né? Porque é, tá muito doido esse negócio das regras do do Reneg, porque tem o Jean tá aplicando as dele lá na operação. Ele resolveu as dele, ter as dele, ele tá aplicando as que ele quer. Aí tem as que o sistema Aí tem as que o sistema  
**Jean Meira:** Quero não, pelo amor de Deus.  
**Luccas Speranzini:** permite. E tem a política que acho que foi a GI lá em 2020, cacetado, escreveu num doc, né, a gente tem um doc lá de políticas de reestruturação e tem o regulamento do fundo. Então tem quatro elementos aqui e cada um diz uma coisa. Então a gente tá tentando juntar tudo.  
**Fabio Zveibil:** E e os mitos e os mitos de quem de quem sobrou por aqui  
**Luccas Speranzini:** E os mitos? E os mitos?  
**Fabio Margulies:** Ja.  
**Fabio Zveibil:** da história, né?  
**Jean Meira:** Esses, esses são os mais difíceis ainda, Flávio, que tem, você pega de lá, pega de cá e fala: "Não, mas esse aí não, esse aqui não pode não, mas esse aqui tá permitido".  
   
 

### 00:05:13

   
**Fabio Zveibil:** É igual o macaquinho que tomou choque, né? nunca tomou choque, mas não, mas sabe que não pode encostar lá porque toma choque.  
**Jean Meira:** Tipo isso, tipo isso.  
**Luccas Speranzini:** Não. E aí, para completar essa bagunça, o Sérgio fica pedindo pro time de marketing de marketing, de engajamento de bases, que eles precisam fazer produto para ir na plate de alto. Então, tem gente lá de marketing tentando saber quem são esses caras, quais são as políticas também tentando criar suas próprias políticas lá porque querem mandar CRM para essa galera porque tem que tem que aproveitar tudo o top. Tá uma bagunça  
**Fabio Margulies:** Mas a mas acho v deixa eu ver isso aqui.  
**Luccas Speranzini:** generalizada.  
**Fabio Margulies:** Vamos puxar isso para resolver, vai,  
**Luccas Speranzini:** Vamos.  
**Fabio Margulies:** porque eu vou vou vou ter vou ter que olhar porque agora esse relacionamento com fundo  
**Luccas Speranzini:** Tô, eu tô puxando.  
**Fabio Zveibil:** M.  
**Luccas Speranzini:** Sim,  
**Fabio Margulies:** comigo.  
**Luccas Speranzini:** mas eu tô eu tô puxando aqui, Fábio. Não sei se a gente pode juntar esforços aqui. Eu porque eu pedi justamente pro F e pro time aqui eu fazer esse mapeamento geral aqui das  
   
 

### 00:06:16

   
**Fabio Margulies:** Tá, eu vou falar com o Rafa Macedo também para ver o que que a gente tem.  
**Luccas Speranzini:** coisas.  
**Fabio Margulies:** Mas eu,  
**Amanda Martins Castanheira:** M.  
**Fabio Margulies:** pelo que eu entendi do que você falou aí,  
**Amanda Martins Castanheira:** Yeah.  
**Fabio Margulies:** eu acho que você pegou todos os documentos de fato que a gente tem.  
**Luccas Speranzini:** Uhum.  
**Fabio Margulies:** E quando quando eu cuidava disso lá no passado distante, a gente tinha um materialzinho naquele formato padrão do Acreditas, sabe, com as versões. Então isso isso isso eu tenho,  
**Luccas Speranzini:** Ah, boa.  
**Fabio Margulies:** mas eu não sei se mudou, mas depois a gente vê, tá  
**Fabio Zveibil:** É porque um dos um dos objetivos que eu tava falando com o Lucas aqui que a gente quer fazer é pegar essa esse conjunto  
**Fabio Margulies:** bom?  
**Fabio Zveibil:** de coisas escritas, não escritas, escritas em lugares oficiais, não oficiais e meio que empacotar um pedido que a gente vai fazer assim, no fim das contas, eu quero pedir essas cinco coisas pra gente eh alterar ou pedir aprovação do fundo, o que seja, porque hoje é muito, cara, caso a caso, aí nesse caso pode, aí pergunta pra Érica, fala assim: "Não, não tem problema, não é material, mas se vocês quiserem escalar, você me avisa".  
   
 

### 00:07:11

   
**Fabio Zveibil:** Tá muito no, tá muito na informalidade. A gente queria empacotar, falar assim: "Fábio, Érica, cinco pedidos, cara, vão implementar esses negócio aqui e a gente resolve nossa vida".  
**Luccas Speranzini:** Ja.  
**Fabio Zveibil:** Esse é o objetivo final, mas tem um mega trabalho para chegar lá,  
**Fabio Margulies:** Eh, e outra coisa que relaciona até com com papo aqui,  
**Fabio Zveibil:** tá?  
**Fabio Margulies:** que é, a gente não deveria ter política de tipos de RENEG. Me desculpa, ter tipos de Reneg é uma besteira grande. O que a gente tem que fazer assim, quais são os problemas que o cliente pode ter e ele vai lá e fala: "Quais quais os parâmetros?" Eu consigo pagar até R$ 100, mas eu preciso ficar 46 dias sem pagar e tenho que fazer não sei o quê. Putz, o que que eu consigo fazer dado essas variáveis que ele colocou no novo fluxo de parcela? É basicamente isso. Hoje não, hoje eu consigo ou mudar a data de vencimento ou estender o prazo, ou flexibilizar a parcela ou prorrogar a parcela. Cara, e o o cliente quando origina ele pode falar assim: "Pô, tá bom, nesses três primeiros meses eu só vou ter R$ 50 para te pagar, depois eu vou ter R$ 150".  
   
 

### 00:08:11

   
**Fabio Margulies:** Eh, e e que aí é o ponto é você traz a valor presente, joga as condições dele e tenta fazer um novo fluxo de parcela. Hoje a gente é hardcoder, a gente faz ou uma ou outra ou outra. Cara, não faz sentido.  
**Amanda Martins Castanheira:** É essa ideia. Eu vou aproveitar começar aqui, tá? Eh,  
**Luccas Speranzini:** Vai lá.  
**Amanda Martins Castanheira:** eu, na verdade, é uma agenda recorrente que existia antes, eh, até janeiro, dezembro, e aí eu voltei com ela com uma nova versão, com mais pessoas, talvez, mas é mais um checkpoint para conversar sobre o programa. Eu vou colocar aqui na tela alguns slides que a maioria já viu, mas só para reforçar o que a gente tem hoje e próximos passos, tá? Teve uma, a gente teve uma conversa até sexta-feira no GT de Auto e aí pode ser que é legal atualizar todo mundo. Então, o que nós temos é a versão de arquitetura. Essa nossa versão, a última que foi apresentada ali pro Sérgio no último em person. Eh, Edu, acho que não teve nenhuma atualização aqui, né? Acho que a gente tá com o mesmo fluxo.  
   
 

### 00:09:27

   
**Amanda Martins Castanheira:** Alguém tem algum ponto, dúvidas aqui? O nosso proposal offerendino. Ah, acho que tem um ponto importante.  
**Eduardo Costa:** Acho não.  
**Amanda Martins Castanheira:** Fala.  
**Eduardo Costa:** Pode falar.  
**Amanda Martins Castanheira:** Eh, a gente fez a Penin na quinta-feira e o time de crédito levantou a mão sobre aqui a parte de política de risco e crédito em questão de prazo. Acho que vale falar disso, dessa dependência. Nós temos uma conversa essa semana também com o time de crédito para entender o quanto que eles precisam de tempo e de esforço, mas parece que é um eh é um gargalo talvez em outros temas projetos também. Então acho que vale pontuar para vocês. Você fala aí,  
**Eduardo Costa:** Não, acho que é isso mesmo. Aí sobre a política de crédito, a ideia é que a gente tem um fluxo de pré-aprovação. E quando a gente fala pré-aprovação em operações internas de reestruturação, é basicamente são dados internos, né? Então eu imagino que a gente deveria evoluir para ter processos diários, inclusive, porque se eu não me engano, o que a gente tem hoje de pré-aprovação para TopAP, ele é bem espaçado, ele roda a cada 10, 15 dias, alguma coisa assim.  
   
 

### 00:10:41

   
**Eduardo Costa:** E eu acho que quanto mais curto é melhor pra gente ter uma assertividade, porque eh o pré-aprovado, ele é processado offline, né? Então, sei lá, todo dia de madrugada. Isso permite a gente pactar um cliente, seja por uma campanha, um banner no app. Eh, e mas assim, ainda pode acontecer de ele ser pré-aprovado, eu trazer ele exibir esse banner. Só que hoje, até mesmo em TopAP, né, a gente roda algumas regras de risco ali, algumas algumas consultas adicionais pagas. eh nesse nessa política de crédito. Então, eh é raro acontecer, mas pode acontecer de ele ser pré-aprovado e na hora de executar uma política de ser reprovado. E para diminuir essa chance, acho que a pré-aprovação ela tem que executar num período bem curto. Então, uma vez que aconteça meio que diário, acho que não teria esse problema. E mas a ideia é que essa política, né, que teria alguns critérios de risco e etc, seria uma política única, eh, nesse formato de reestruturação, né? E aí, claro que a ideia é que a operação possa mudar, pode ser uma operação só de upsel, pode ser uma operação de extensão de contrato.  
**Fabio Zveibil:** Ja.  
**Eduardo Costa:** Aí são todas aquelas opções que a gente tinha comentado, mas a ideia também é que a pré-aprovação também considere todos esses cenários, sabe?  
   
 

### 00:11:54

   
**Eduardo Costa:** Ela já traga, por exemplo, quais clientes podem fazer só opcel, quais clientes podem fazer opcela, estender contrato, etc. Então isso já permitiria a gente oferecer quais opções cada cliente teria disponível.  
**Amanda Martins Castanheira:** Beleza. E aí  
**Luccas Speranzini:** Ô, ô, Amanda, só pra gente conectar com a com a conversa de antes,  
**Amanda Martins Castanheira:** cheg  
**Luccas Speranzini:** aonde tá parametrizada a regra do fundo, por exemplo, em qual desses componentes?  
**Amanda Martins Castanheira:** aqui a parte de internos APIs e aí uma delas seria de elegibilidade de fundo. Aí o time de Crivo e de Juin consumiria também essas informações  
**Luccas Speranzini:** Então, mesmo que seja para produtos de reestruturação, a gente vai usar o crio para orquestrar regras de fundo.  
**Amanda Martins Castanheira:** para ler liberidade. Então tem aqui,  
**Luccas Speranzini:** Para ler elegibade sempre via crivo.  
**Amanda Martins Castanheira:** é, a ideia é essa.  
**Luccas Speranzini:** Ô, boa. E pode falar,  
**Jean Meira:** A, não é que eu ia perguntar, então,  
**Amanda Martins Castanheira:** T  
**Jean Meira:** até pegando o gancho do que a gente falou ontem, né? Então aqui eu conseguiria ter minimamente um double cheque, que seria o validador do que cada fundo permite.  
   
 

### 00:13:16

   
**Jean Meira:** Porque um dos pontos que a gente levantou ontem foi exatamente isso, né? Que no sistema eu não tenho nenhuma regra parametrizada que me barre o que o fundo A, o fundo B permite. Nesse caso, teria. É isso.  
**Amanda Martins Castanheira:** teria, mas a gente tem que ter uma solução de como ter pro cliente. Então, ao fundo, não permite fazer alguma coisa, a gente tem que ter a opção, então, provavelmente via e aí ser um mecanismo de ter a solução pro cliente e não impedi-lo de fazer, né? Então, o fundo não permitiu, a gente teria alguma forma de fazer no mexendo no contrato ou comprando  
**Fabio Zveibil:** M.  
**Amanda Martins Castanheira:** contrato, fazendo alguma algum mecanismo de permitir pro cliente.  
**Jean Meira:** Só para ver se eu entendi. Então, independente lá da que acho que foi isso inclusive que a gente tinha discutido lá na  
**Amanda Martins Castanheira:** Não, você me perguntou.  
**Jean Meira:** tradu claro para mim. Eh,  
**Amanda Martins Castanheira:** Sim.  
**Jean Meira:** então o que você tá querendo dizer é: "Beleza, tem uma regra do fundo aqui e aí o fundo vai falar: "Olha, isso que você tá me pedindo eu não posso seguir". Mas o que você tá falando é que a gente vai encontrar uma alternativa dentro dessa estrutura que  
   
 

### 00:14:31

   
**Jean Meira:** mesmo que o fundo não permita, a gente consiga fazer ter essa possibilidade para o cliente. Isso.  
**Amanda Martins Castanheira:** Isso dentro de casa a gente buscar uma solução, porque é uma das premissas que o Sérgio pedia. Eu não quero que tenha essa esse impeditivo de fundo. Vamos pensar em alguma solução, alguma opção, uma recompra, enfim, refinanciamento para dar pro cliente uma renegociação. Fala, Fáb  
**Fabio Zveibil:** Não, pode terminar esse assunto aí. Queria perguntar uma outra coisa.  
**Amanda Martins Castanheira:** Edu quer complementar.  
**Eduardo Costa:** Eu não sei se, por exemplo, um caso mais extremo seria se o fundo não permite e aí a gente não dá uma opção de eh ter uma mudança usando o mesmo fundo, a gente compraria o contrato e cederia para outro fundo, sabe? Não é algo que a gente quer fazer para todos os casos, mas deveria ter a flexibilidade, sabe? Se o fundo permite, tudo bem, eu só vou criando contratos novos. Se ele não permite, será que a gente deveria mudar de fundo? Não sei, eh, alguma coisa nesse sentido.  
**Fabio Zveibil:** Se o cliente tá indagente, a gente nunca vai poder. Aí a nossa briga com o Sérgio lá, beleza, vai acumular 5 bilhões de reais no tempos, porque não pode ceder com nenhum investidor topa um contrato em nadin plant.  
   
 

### 00:15:49

   
**Fabio Zveibil:** Então a gente tem que ver como que a gente faz essa. É, entendo a provocação, acho que a gente tem que se também se provocar para tentar resolver esse problema, mas cara, porque a gente tá tá na implente, entendeu? Não tem milagre, né? Eh, o mais importante para mim aqui que a gente eh tenha esse previsto na arquitetura e e a  
**Amanda Martins Castanheira:** M.  
**Fabio Zveibil:** arquitetura não barre. Se a arquitetura não barrar e depois o S fala assim: "Não, o Fábio,  
**Amanda Martins Castanheira:** M.  
**Fabio Zveibil:** você tem R$ 100 milhões de reais para fazer essas idei criativa aí com renegociação de clientes, eh, modalidades alternativas." Beleza? A gente vai, a gente vai brincar com isso, eh, contanto que a arquitetura não, não barre, mas não vai ser o fluxo normal. O fluxo normal, exatamente como foi a primeira pergunta do Lucas, a segundo dia, eu fi assim, cara, o o motor vai checar para mim se pode ou não pode? Vai, se a gente quiser criar um grupo de teste separado para ver alguma alternativa, ver se a gente consegue melhorar a som do cliente, mas não é o ritmo normal. normal.  
   
 

### 00:16:48

   
**Fabio Zveibil:** A cobrança tá falando ali com dezenas, centenas, milhares de clientes todo dia. E não é exceção, é é regra, né? O negócio tem que checar que que pode, que que não pode fazer com com cada um desses clientes. Mas eu queria falar de de outro assunto, tentando lembrar, não lembro em qual reunião que a gente falou sobre isso, não sei se foi numa das nossas weeks ou ou se foi lá no inerson, a questão da meio que da recursividade da proposta, né? Ela vai, ela sempre é atualizada com uma informação nova que a gente tenha. Pode ser uma informação de cliente ou pode ser alguma informação de birô, pode ser alguma informação de algum cálculo interno, mas a aquela lógica que não é tudo linear, né? Você agrupa tudo, aí você roda as coisas, depois você avança, né? Tem meio que uma circularidade aqui nisso. Vocês chegaram a pensar sobre isso? se essa arquitetura suporta ou se tem alguma outra coisa que a gente tem que fazer de novo. Eu não lembro em qual reunião, se alguém lembrar em qual reunião que isso aconteceu, mas como é que a gente eh garante que isso acontece, né, que não que a arquitetura não vai barrar essa essa flexibilidade de sempre atualizar a proposta conforme coisas novas vão chegando?  
   
 

### 00:18:10

   
**Eduardo Costa:** Eh, sobre isso, eu tinha, eu cheguei a conversar com o Lucas algo similar, que algo que sim pode limitar e a gente precisa evoluir, é que, por exemplo, quando a gente fala ali de um componente que faça uma proposta, a gente ainda tá considerando numa primeira entrega muito baseada em como é hoje, que tem uma dependência de políticas e normalmente essas políticas elas já fazem uma validação de risco e crédito maior. Então eu preciso de um número maior de dados, né? Então numa ideia futura de, por exemplo, eu quero gerar uma proposta com mínimo de dados possíveis, só com CPF, alguns atributos a mais, talvez o próprio componente de proposer poderia conseguir fazer uma uma proposta, só que como ele vai receber dados menores, ele vai ter que partir para um fluxo diferente, né? Ele talvez vai ter que calcular de uma forma diferente porque ele não tem todas as variáveis. Eh, isso não teria na primeira versão. A gente tá considerando um cenário que a gente tem hoje, né, de eh a gente vai capturar logo na entrada uma quantidade de dados, eh já vai ter rolado uma pré-aprovação que direciona o cliente, só que aí na hora de fato de calcular a a proposta aí junto fazendo as análises de risc e crédito, a gente vai ter uma dependência de um número maior de componentes de entrada, né, de de atributos.  
   
 

### 00:19:34

   
**Eduardo Costa:** Aí a gente teria que evoluir, né, e esse mesmo componente para ele ser flexível para talvez calcular outros tipos de proposta que o resultado não não tem a confiabilidade, mas também ele não depende de tantos atributos, né? Então, sei lá, se um dia a gente quiser ser modular a ponto de ofertar algo com poucos dados e baixa confiança e lá na frente da esteira aí eu capturar mais dados e aí de fato fazer uma proposta melhor, acho que a ideia de futuro seria essa, né? ter essa flexibilidade, mas do que a gente pensou inicialmente era ser um pouco parecido com o que a gente tem hoje. A gente já coleta um número maior de dados desde o começo.  
**Fabio Zveibil:** Mas isso é uma competência desse componente ou deveria ser uma competência dos componentes especialistas, né? Então, eh, o offer engine ali vai conseguir fazer, hoje ele funciona com todas as informações, né? ou decision engineer ele com funcion com todas as informações, mas ele também pode funcionar com menos informações e um score de confiabilidade, um score de completude daquela daquela decisão. Eh, a aonde aonde a gente vai ter que criar  
**Eduardo Costa:** É,  
**Fabio Zveibil:** isso?  
**Eduardo Costa:** eu imagino que é mais esse componente que gera uma proposta, porque, por exemplo, o componente ali que ele é uma engine de oferta, né, que é calculadora de preço, hoje ele é bem flexível, né?  
   
 

### 00:20:59

   
**Eduardo Costa:** Ele ele pode simplesmente aceitar dados de entrada. Alguém pode assumir uma taxa de juros, assumir um um sei lá, alguma combinação. Dado aquilo, ele vai lá, faz todas as os cálculos e combinações e e devolve. Eh, o mesmo vale para tipo quando que eu deveria acionar uma política de risco, né? Depende do nível de proposta que eu quero gerar. Então, e eu entendo que esse componente de proposta é onde ele poderia ser mais flexível para ofertar algo mais simples ou ou mais garantido, né? Um preço mais confiável pro cliente. Eh, então no futuro talvez ele vai ter vários fluxos, mas no começo a gente começaria mais parecido com o que a gente tem hoje, sabe? porque já de fato é o preço final, assim que a gente pode eh ofertar e garantir que a gente vai ter isso.  
**Fabio Zveibil:** Entendi. M.  
**Luccas Speranzini:** E o mesmo vale para refluxo, né, Edu? Mas no refluxo isso já tá contemplado para essa primeira versão, por exemplo. Eh, imagina que ele soltou uma proposal, aí depois ele foi lá e comprovou uma renda diferente. Essa informação, ela vai pro offering, pro proposal de volta e já tem uma atualização na proposal ou como que funcionaria esse fluxo?  
   
 

### 00:22:15

   
**Eduardo Costa:** É, ali em cima existe meio que uma alguns sistemas que eles vão fazer essa orquestração,  
**Luccas Speranzini:** Угу.  
**Eduardo Costa:** né? Então, basicamente ele define o que tem que ser feito. Ele cria uma tarefa e alguém tem que pegar essa tarefa e processar. O proposal ele ele não vai conhecer o fluxo, tá? Ele não tem as regras de como é o fluxo de alto, ROM, etc. Ele sabe calcular uma proposta dado que alguém pediu. Então, acho que nessa ideia, imagine que o orquestrador ele tá lá dizendo: "Faça isso, faça aquilo". Aí quando foi identificado essa questão de refluxo, ele vai criar uma tarefa falando: "A gente precisa recalcular a proposta porque as condições de de de renda mudaram,  
**Luccas Speranzini:** Uhum.  
**Fabio Zveibil:** Всё.  
**Eduardo Costa:** né? Isso vai chegar pro proposal, ele vai lá, calcula novamente, aí volta.  
**Luccas Speranzini:** Perfeito.  
**Eduardo Costa:** E então tem essa separação, né? Tem um componente maior que ele orquestra e decide o que tem que fazer, quais são as tarefas e outros componentes menores que eles têm um objetivo mais específico. Assim, eu só sei fazer isso, se alguém me pediu, eu vou lá e faço. Então,  
**Luccas Speranzini:** Mhm.  
**Eduardo Costa:** permitiria que a gente colocasse a proposta em qualquer lugar ali da esteira, né?  
   
 

### 00:23:26

   
**Luccas Speranzini:** Os as os modelos de risco tão no offer engine ou tão no decision engine?  
**Eduardo Costa:** É no decision engine é  
**Luccas Speranzini:** Por exemplo, o ASA tá dentro do  
**Eduardo Costa:** disco.  
**Luccas Speranzini:** decisione.  
**Eduardo Costa:** É a apesar de tá essa ordem de o offer tá em cima e o decision embaixo, normalmente é o contrário em termos de execução,  
**Luccas Speranzini:** Pro. Aham. Tá.  
**Eduardo Costa:** porque quando a gente executa as políticas a as saídas da política, além de aprovação não, são os critérios, as os limitadores. Então, qual que é o limitador que tem que considerar de LTV, etc? Qual que é o modelo de precificação lá de machine learning que vai ser usado? E aí isso é usado como entrada também para fazer o cálculo ali no no offer engine, né, que aí vai calcular preço, taxa e vai considerar essas essas parametrizações.  
**Luccas Speranzini:** Tá bom.  
**Amanda Martins Castanheira:** Elisa. Se tiverem dúvidas depois também podem nos mandar, a gente vai falando disso. É uma arquitetura complexa pra gente  
**Luccas Speranzini:** Ali rapidinho,  
**Amanda Martins Castanheira:** ter.  
**Luccas Speranzini:** Amanda, só uma uma última dúvida. Desculpa deixa. Eh, tem no final do do fluxo ali, tem o contract e aí depois tem de novo uma chamada, uma uma setinha pro decision e de novo uma setinha para crial API.  
   
 

### 00:24:44

   
**Luccas Speranzini:** Por que que aqui você não aplicou a mesma lógica? Tipo, p\*\*\*, contrato, se é contrato,  
**Amanda Martins Castanheira:** О.  
**Luccas Speranzini:** você tem um orquestrador que vai fazer esse fluxo e ele deveria chamar decision depois. Por que que você colocou isso no desenho? Curiosidade. Porque eh é não,  
**Eduardo Costa:** Táí.  
**Luccas Speranzini:** porque sei lá, eu eu pela explicação aí do que você falou, eu aplicaria a mesma a mesma coisa, né? é o é o orquestrador que tá chamando o fluxo, que tá definindo a regra, que necessariamente eu vou ter que passar por alguma regra de de risco ali da política de contrato depois, porque aqui a gente faz essa essa definição. Não.  
**Eduardo Costa:** É, hoje quando a gente olha paraa estira do consignado, é o que tá sendo construído aqui em alto também, a gente tem eh normalmente usado essa política de contrato, que é uma política que ela vai garantir que vários critérios já foram feitos. Então, sei lá, é um momento que a gente tudo que eu preciso fazer para gerar um contrato, eu já fiz. Eh, nesse desenho tá mais abstraído, mas imagine a ideia que tem uma atividade que o que o pediu, que é de fato para fazer a geração do contrato.  
   
 

### 00:25:57

   
**Eduardo Costa:** Antes de fato de gerar o contrato e ir lá no fornecedor e disponibilizar isso pro cliente, a ideia é que o mesmo componente de contrato ele tem autonomia de ele saber responder se eu tô pronto para gerar um contrato, né? Ele pode falar, por exemplo, você pediu para eu gerar o contrato,  
**Luccas Speranzini:** M.  
**Eduardo Costa:** mas os critérios que eu tenho mapeado aqui, que são requisitos, não foram cumpridos, né? E aí para ele fazer essa validação, a política seria uma uma dessa forma, sabe? Então, primeiro ele roda a política, vê se tá tudo OK para depois de fato gerar o contrato e apresentar a experiência. É, é, essa é a ideia que que que a gente queria representar nessa, nessa visão do desenho.  
**Luccas Speranzini:** É, tem tem uma questão,  
**Eduardo Costa:** Yeah.  
**Luccas Speranzini:** a gente tá discutindo bastante isso agora lá no no autoecot tradicional, talvez seja semântico, tá? Mas eh eu não sei se é contrato ou se é pré-desembolso,  
**Eduardo Costa:** Угуm.  
**Luccas Speranzini:** porque eu poderia emitir contrato independente da política. O que eu não posso é desembolsar a depender da política. Então, e não sei se não sei se isso é importante, tá? Mas é um negócio que a gente tá discutindo bastante de ter a capac, porque isso também gera algumas travas no processo igual a gente tá vendo lá, que a gente tá não tá com a capacidade, por exemplo, de cancelar um contrato.  
   
 

### 00:27:12

   
**Luccas Speranzini:** E também essa essa setinha do contract para banking tá meio que tipo instantâneo. Eh, ele emitiu contrato, se já tiver uma assinatura, ele já desembolsa automaticamente. E não necessariamente a gente quer que seja assim, que talvez a gente queira que exista um um pedaço pré-desembolso também, um processo prédembolso.  
**Fabio Margulies:** Mas você diz que vai validar se aquele contrato é legível para desembolso, porque você pode querer fazer contratos com políticas  
**Luccas Speranzini:** Eu posso querer emitir um contrato,  
**Fabio Margulies:** diferentes.  
**Luccas Speranzini:** mesmo que ele ainda não esteja elegível na política de contrato, na política de desembolso. Porque, por exemplo, eu quero antecipar o momento do contrato, Fábio, pensa na jornada do cliente.  
**Fabio Margulies:** Uhum.  
**Luccas Speranzini:** Eu quero fazer um contrato ali, por mais que ele não esteja com todas as as informações ainda suficientes, eu quero fazer o contrato no início da jornada, que é como fazem concorrentes, inclusive, né? Eles colocam o contrato antes da da vistoria, né, do carro.  
**Fabio Margulies:** Uhum.  
**Luccas Speranzini:** Eh, do jeito que tá construído hoje é impossível, porque eu preciso de todos os requisitos mínimos para rodar uma política de contrato para depois emitir um contrato, entendeu?  
   
 

### 00:28:21

   
**Fabio Margulies:** Entendi,  
**Luccas Speranzini:** Então é essa essa não flexibilidade que essa arquitetura tá tá tá gerando.  
**Fabio Margulies:** entendi. Eu entendi.  
**Fabio Zveibil:** Só quando era evento,  
**Fabio Margulies:** Eu eu tava pensando diferente.  
**Fabio Zveibil:** né? Ele só avança para evento,  
**Fabio Margulies:** Eu tava pensando,  
**Fabio Zveibil:** na verdade.  
**Fabio Margulies:** é, eu tava pensando em outra coisa, mas beleza. Entendi.  
**Eduardo Costa:** Não acho válida a provocação porque esse desenho ele tá muito baseado no fluxo que a gente tem hoje, mas por exemplo, se a gente quisesse pegar esse desenho e pensar na jornada de reestruturação mesmo para alto fim, aí a gente ia ter o problema lá que o contrato é gerado antes para depois fazer formalização,  
**Luccas Speranzini:** Sai,  
**Eduardo Costa:** né?  
**Luccas Speranzini:** sai.  
**Eduardo Costa:** Eh, hoje tem um componente que ele tá meio que englobando essas operações de contrato, desembolso. Eh, e sim, tem esse problema, porque na primeira versão que ele foi feito, ele foi feito seguindo essa ordem que eu sempre vou vou fazer o contrato e depois já vou chegar para para registrar em bank e fazer desembolso. Então, esse componente ele vai precisar evoluir para ter essa flexibilidade para conseguir suportar outras esteiras.  
   
 

### 00:29:17

   
**Eduardo Costa:** Eh, mas beleza, entendi. Esse desenho representa muito o que tem hoje, mas a gente deveria desmembrar, né? Talvez se no futuro a gente quiser testar contrato lá no começo pro Auto equity, não deveria ser um problema trazer ele mais paraa frente, por exemplo.  
**Fabio Zveibil:** que você falou antes da deveria dar para resolver isso com orquestração.  
**Eduardo Costa:** Isso.  
**Fabio Zveibil:** orquestração, eh, cria a tarefa de criar o contrato, emitir o contrato, não sei o que é, em qualquer momento, independente se tem os pré-requisitos ou não, ou só garantindo que tem os pré-requisitos mínimos, que é biometria, que é validação de documento de identidade, mas sem a obrigatoriedade de outros componentes, como tá desenhado aqui, né? Você deveria conseguir orquestrar isso, né?  
**Eduardo Costa:** Isso. Então, nessa visão mudaria, né? Não, não é contrato que já tem integração direto com bank, eles são meio que independentes. Então, alguém ali de cima que só pediria contrato ou só pediria quando bem que entrar em cena. Então, eh, faz sentido.  
**Amanda Martins Castanheira:** É, sendo modular, né? Acho que é esse o ponto também. Eu quero colocar o contrato antes do que pedir algum documento.  
   
 

### 00:30:30

   
**Eduardo Costa:** É, até porque a ideia é que essa arquitetura ela vai ser usada em todos os produtos,  
**Amanda Martins Castanheira:** Что?  
**Eduardo Costa:** né? Então a gente vai começar por alto, depois a gente vai trazer home, trazer consignado e outros. Então tem que ser flexível, senão não não vai funcionar bem.  
**Fabio Zveibil:** Depois a gente se arrepende.  
**Eduardo Costa:** É.  
**Luccas Speranzini:** É isso aí.  
**Eduardo Costa:** Yeah.  
**Luccas Speranzini:** Hoje a política de contrato de alto tem 56 regras. 56 regras. Não é brincadeira.  
**Eduardo Costa:** Caramba,  
**Luccas Speranzini:** Então vamos vamos pensar.  
**Eduardo Costa:** ela valida esteira inteira praticamente. É  
**Luccas Speranzini:** É.  
**Eduardo Costa:** isso.  
**Luccas Speranzini:** Pessoal gosta de revalidar algumas coisas do sete  
**Fabio Zveibil:** S  
**Eduardo Costa:** Vocês acham que tem, pensando no produto assim,  
**Luccas Speranzini:** vezes.  
**Eduardo Costa:** tem ideias de auto equity fazer algo parecido com o caso de autofim, que a gente antecipa contrato antes de fazer algo de formalização? Não.  
**Luccas Speranzini:** a gente já discutiu várias vezes isso, a gente só não tinha a capacidade modular de fazer,  
**Eduardo Costa:** Mhm.  
**Luccas Speranzini:** mas pode ser que seja, acho que principalmente para alguns tipos de cliente, né, que não faz sentido eu ficar lá estendendo muito, que eu já sei que vai gerar bastante refluxo, porque o contrato ele traz uma uma ação psicológica de tomada de decisão, né, tipo, p\*\*\*, chegou o contrato, agora eu vou decidir se eu quero ou não quero, né?  
   
 

### 00:31:50

   
**Luccas Speranzini:** Então você pode querer usar isso como um gatilho. Então sim,  
**Amanda Martins Castanheira:** até testar também, né? Fazer alguns testes de onde colocar na  
**Luccas Speranzini:** isso,  
**Amanda Martins Castanheira:** jornada.  
**Luccas Speranzini:** isso aí.  
**Amanda Martins Castanheira:** Beleza. Bom, vou passar então, mas bom ter essas conversas. Os de cases a gente já falou, então acho que eu vou direto no nosso worldmap. Mostrei esse na sexta-feira, então que é onde tá fez o mapeamento da regras de top e o fluxo de arquitetura, que foi que a gente estava falando que Q que Q2 evolução da arquitetura fundacional case topel auteity é o nosso primeiro cas o refinanciamento com criação de CCB mãe. A gente vai ter uma conversa essa semana ainda para definir regras, se vai funcionar para todos os casos, se a gente precisa de algum caso que seja ainda aditivo. Então tá aqui com uma asterisco, jornada de autoserviço com app e disponibilizar para operações via backfice, esse é nosso foco. Q2 Q3, casos de reestruturação na jornada nova. Pode perguntar.  
   
 

### 00:33:07

   
**Luccas Speranzini:** Deixa eu só perguntar aqui, Amanda, desculpa. Eh, tem três cases aqui que são parecidos com topup, mas não são topup que eu quero saber como é que vocês estão tratando. Um quitado, então é um cliente que já teve um contrato ativo com a gente recentemente e aí ele quitou, seja por liquida, é bom, liquidou antecipadamente e aí sei lá, três meses depois ele volta e quer mais dinheiro. Do ponto de vista de risco, ele é muito parecido com top. Eu acho que do ponto de vista de arquitetura, já tive essas discussões com o Edu lá atrás, tem diferenças, mas eu queria saber como é que vocês estão tratando esse caso. O de crossell de autofim, por exemplo, ele é muito parecido com o top, então ele é um autofim e aí depois a gente quer fazer um refim do fim. E e aí como é que a gente tá tratando esse caso? Esse para mim a arquitetura e o risco são muito parecidos, mas eu não sei se ele tá contemplado. E o último, e aí esse, só para confirmar que tá contemplado, a gente tem bastante caso de retop, então o cliente que tá vindo pela segunda vez fazer um terceiro contrato com a gente, né, um quarto contrato com a gente.  
   
 

### 00:34:24

   
**Luccas Speranzini:** Então ele já tem um topup, ele vai fazer um um mais um top. Então é esses três cases aqui, como é que vocês estão tratando eles?  
**Amanda Martins Castanheira:** Tá, o último case, acredito que entre aqui na parte de casa, frente, entende? esses próximos topup, não só o primeiro. O segundo e o primeiro eu acho que não estamos tratando de forma específica, tá? Porque o primeiro seria um returning, certo? Ele quitou e faz um novo.  
**Luccas Speranzini:** É, ele ele é um não tem nome para isso, né? Ele sei lá, ele porque ele não é um lead, ele é um ele é um contrato ativo fazendo novo. Ele tá começando pelo zero, não tem um fluxo de parcela para trazer a presente que tá, não tem nada disso. Temó, é um novo contrato mesmo. Eu digo que ele é parecido por causa do ponto de ser de risco. Eu vou usar o behavior dele recente. Então não vou, eu não deveria pelo menos analisar ele como um first loan. Eu deveria analisar ele como um first low mais behavior, sabe? Uma coisa meio  
   
 

### 00:35:24

   
**Fabio Zveibil:** A gente chama ele de repeating.  
**Luccas Speranzini:** que  
**Fabio Zveibil:** A gente chama ele de repeating internamente, só que ele repeating com saldo zero,  
**Amanda Martins Castanheira:** Tá,  
**Fabio Zveibil:** né? Ele é um top,  
**Luccas Speranzini:** é isso aí.  
**Fabio Zveibil:** ele é um topup com saldo atual  
**Luccas Speranzini:** Isso  
**Amanda Martins Castanheira:** tá. Então eu diria que não estamos,  
**Luccas Speranzini:** aí.  
**Amanda Martins Castanheira:** tá?  
**Fabio Zveibil:** zero.  
**Amanda Martins Castanheira:** tanto esse porque para nós vai cair como uma primeira primeira originação, não tem nada específico nesse caso. E o segundo também acredito que não está aqui.  
**Fabio Zveibil:** Então, mas aí vamos pensar esse negócio sem as amarras atuais, que a gente fez um monte de gambiarra ao longo dos anos para conseguir tratar. Por que que a gente fez as gambiarras? Primeiro porque a gente não queria tratar o cliente como um first lo first time que eu ia perguntar tudo do zero para ele, que ia tratar ele como se ele fosse um desconhecido. E segundo que a gente queria usar o behavior na decisão. Se essas duas, acho que só isso, né, Lucas? Imagino que não tem outras coisas.  
   
 

### 00:36:19

   
**Luccas Speranzini:** Sei  
**Fabio Zveibil:** Se essas duas coisas vão ser consideradas nativamente na nova arquitetura, tudo bem.  
**Luccas Speranzini:** tá lá, tá  
**Fabio Zveibil:** Então, se lá no decision engine ou no pricing engineando  
**Luccas Speranzini:** lá.  
**Fabio Zveibil:** behavior, eu não preciso de um fluxo específico para isso. Se na captura de informações eu já estou considerando informações internas que eu já tenho daquele cliente, não perguntando tudo do zero para ele, eu já estou tratando esse use case. Então essa é a dúvida.  
**Luccas Speranzini:** O o quitado sim,  
**Fabio Zveibil:** Esses dois cheques no quitado. É,  
**Luccas Speranzini:** o o crossel,  
**Fabio Zveibil:** tô falando do quitado.  
**Luccas Speranzini:** o crossel, tenho dúvidas.  
**Fabio Zveibil:** É, não é,  
**Luccas Speranzini:** O refim do fim aí estamos  
**Fabio Zveibil:** eu tava primeiro do quitado,  
**Amanda Martins Castanheira:** Угу.  
**Fabio Zveibil:** só paraa gente não criar,  
**Luccas Speranzini:** alinhado.  
**Fabio Zveibil:** só pra gente não criar também uma uma frente de trabalho desnecessária, caso essas duas condições já estejam sendo, né,  
**Luccas Speranzini:** Sim,  
**Fabio Zveibil:** atendidas. A do refim do fim, ele é um, ele deveria ser um top com IQ  
   
 

### 00:37:14

   
**Luccas Speranzini:** ele é um top.  
**Fabio Zveibil:** interno. Eh, que a única diferença, bom, além do fato da gente tratar o cliente como top, que eu já conheço ele, já tem as informações, birreiro, blá blá blá, é precificação diferenciada. Eu não quero precificar como auto equity, eu quero precificar como autofim. Isso deveria ser ser feito no priceing ending,  
**Luccas Speranzini:** também nativo.  
**Fabio Zveibil:** no offer range, não lembro como que a gente chama agora, eh via eh configuração, né, via, né, regra de de pricing lá. Se a gente acredita que na arquitetural a gente vai fazer isso também, check, né? Eh, aí a gente pode falar do mais complexo, que é o do o crossell. Aí o crossel não consigo fazer esse esse pensamento linear aqui tão tão  
**Luccas Speranzini:** Essa ideia da CCB mãe lá,  
**Fabio Zveibil:** fácil.  
**Luccas Speranzini:** isso vale para outro fim também,  
**Amanda Martins Castanheira:** Então não agora Eh,  
**Luccas Speranzini:** né?  
**Fabio Margulies:** Não, não, não, não. Para, parafim, entendo que não faz muito sentido. A gente já pensou em top para autofim lá atrás, né?  
   
 

### 00:38:19

   
**Fabio Margulies:** Mas o que aconteceria aqui é que ele teria que transformar o financiamento em um auto equity se ele quiser pegar esse dinheiro, né? E aí ele entraria na jornada de autoecity combine. Não sei, tô falando isso de lembranças de discussão do passado, mas faz sentido, né?  
**Fabio Zveibil:** É,  
**Luccas Speranzini:** Sì.  
**Fabio Zveibil:** vai ter que ser um pedido para Liquel. Beleza, pô. Tô esperando o contato ainda, tá,  
**Fabio Margulies:** Что?  
**Fabio Zveibil:** xará? Eu não ainda não vi. Eh, vou falar isso em todas as reuniões. Eh, em a gente tá fazendo o contrato para cartão, a gente já fez o pedido para falar assim: "Pô, já pensa esse negócio para autoexico, a uma coisa, tal, já estão pensando nisso, depois vai ter o pedido para autofim. Não sei se vai ter que resolver para autofim, ligou, vai ter que pensar. O que eu sei é que o BV que faz para caramba, não tem um contrato só, ele faz reção, ele quita e faz outro por qualquer motivo lá. Mas deixa liga pensar depois se dá ou não  
**Fabio Margulies:** Não, mas mas pro cartão de crédito.  
   
 

### 00:39:15

   
**Fabio Margulies:** Ah, é ver, é,  
**Fabio Zveibil:** dá.  
**Fabio Margulies:** não sei. Ah, dá, vai, dá. Tem como operacionalmente tem como a garantia tá lá, você vê quanto tem de limite,  
**Fabio Zveibil:** Não, o personalmento sim. Acho que é mais uma questão de contrato,  
**Fabio Margulies:** tá? É verdade.  
**Fabio Zveibil:** porque o contrato de financiamento ele é muito específico lá.  
**Fabio Margulies:** Dá,  
**Fabio Zveibil:** O, como é que chama lá? O contrato de eh caramba,  
**Fabio Margulies:** é.  
**Fabio Zveibil:** como é que é o termo lá que o povo usa de mercado? contrato de aquisição de um bem, blá blá blá,  
**Fabio Margulies:** Угуm.  
**Fabio Zveibil:** que é meio padrãozinho assim. Então já prevê lá dentro que depois dá para fazer com você beber mãe, você beber filha, não sei o quê, me parece que vai mais assustar do que do que ajudar. Mas de novo, a gente pensa isso depois com pipo com pipo com ligo quando resolver quando resolver o que importa mesmo. Que que é cartão e autoecut?  
**Amanda Martins Castanheira:** Então acho que em resumo não estamos nenhum dos três específicos, tá?  
   
 

### 00:40:13

   
**Amanda Martins Castanheira:** Porque é auto fim. Vou confundir aqui com  
**Fabio Zveibil:** Mas vamos garantir que as que tanto no case de refim do fim,  
**Amanda Martins Castanheira:** aut.  
**Fabio Zveibil:** né, de de autofim, quanto no de quitados, as duas condiçõezinhas lá tão atendidas, a condição de que eu consigo usar o behavior na precificação nativamente e a condição de que eu consigo e recuperar todos os dados daquele cliente, porque ele já é um cliente, né, em alto fim, ele é um cliente ativo. O que tá de autoex é um cliente recém inativo. Eh, inclusive a gente falava lá atrás, lembra, Fábio que a gente queria manter o cliente com R$ 1 de saldo eternamente para ser muito mais fácil de fazer. A gente chega lá um dia, né? Mas se eu conseguisse fazer isso ou se eu conseguisseer isso fazer isso até com um saldo zero, né? Eu podia dar opção pro cliente quando ele quitar assim, cara, quer deixar a sua a sua garantia aqui alienada para depois facilitar o seu acesso a limite, blá blá blá, seja com um cartão, a gente pode tentar fazer isso no futuro. Mas independente se eu consigo fazer isso ou não, um quitado é um é um cliente recém inativo.  
   
 

### 00:41:26

   
**Fabio Zveibil:** Eu devia tratar ele como um cliente ativo praticamente, né? as informações, o, né, o o conhecimento que eu tenho dele. Então, se a gente conseguir fazer essas coisas eh de forma nativa nos componentes, seria p\*\*\* genial. Seria um um atalho gigante aqui.  
**Luccas Speranzini:** É o no futuro quando imagina que ele já tem um contrato na CCB mãe, né? Nessa história da CCB mãe e CCB filhotes, quando ele quitar o contrato, ele quita a filhote e a mãe. M.  
**Fabio Margulies:** Eu acho que é um bom ponto, porque se se você não tiver nenhuma filhote e não tiver cartão, você poderia dizer alinear o bem. Aí eu acho que teria que entender, porque se a mãe se a mãe ficar lá, eu entendo que a gente não baixa, mantém o gravando inserido, né, cara?  
**Luccas Speranzini:** Ess porque aí você  
**Fabio Margulies:** Uma pergunta, não sei se a gente pensou nisso, tá?  
**Luccas Speranzini:** resolve esse ponto dos centavos,  
**Amanda Martins Castanheira:** Ne.  
**Luccas Speranzini:** né?  
**Fabio Margulies:** Sim, idealmente sim.  
**Luccas Speranzini:** Uhum.  
**Fabio Margulies:** A questão, a questão  
**Fabio Zveibil:** Mas a gente deveria pensar uma jornada de cliente para ele escolher,  
   
 

### 00:42:35

   
**Luccas Speranzini:** Isso,  
**Fabio Zveibil:** né?  
**Luccas Speranzini:** óbvio. Senão depois o cara vai lá querer ver o meu carro e tá tá alienado  
**Fabio Zveibil:** Isso. E mesmo que seja como Opt, ele quitou o contrato, fala assim: "Parabéns, você quitou o seu contrato, você quer é manter o seu veículo alienado com todos os benefícios,  
**Luccas Speranzini:** No.  
**Fabio Zveibil:** blá blá blá, de ter um limite instantâneo, dinheiro na conta, na blá blá, ou não, eu prefiro, né, quero vender o meu carro e prefiro,  
**Amanda Martins Castanheira:** M.  
**Fabio Zveibil:** né, baixar a alienação.  
**Fabio Margulies:** E é e é importante isso porque eu não sei Como que hoje quando a gente baixa todos os contratos daquele cliente, a gente tem um trigger que vai lá e e desaliena o bem, né? Então você tirou gravame. Eh, então a gente tem que repensar isso também, porque depois a gente tá com o contrato mãe ativo, nenhuma CCB ativa e tirou o o desalienou o bem. Eh, tem uma preocupação ali, tá?  
**Fabio Zveibil:** Так. tanto no trigger automático, quanto se eu tiro o trigger automático na visão do cliente, ele acha que é automático.  
   
 

### 00:43:29

   
**Fabio Margulies:** P.  
**Fabio Zveibil:** Então ele vai ter que e mesmo que a gente cria essa jornada, tá? Eh, ele tem que ele tem que pedir. Pode ser que a gente queira fazer assim, né? Que ele tenha que pedir e a gente lida com as com as consequências disso.  
**Fabio Margulies:** Ah,  
**Fabio Zveibil:** Mas tem que pensar nessa jornadinha de final,  
**Fabio Margulies:** mas é bom ponto.  
**Fabio Zveibil:** né?  
**Fabio Margulies:** Eu vou levar para Gabi para Nalu porque vai ter que pensar nisso lá na SCD.  
**Luccas Speranzini:** É,  
**Fabio Margulies:** Como que isso fica?  
**Fabio Zveibil:** Uhum.  
**Luccas Speranzini:** é, é. E a gente tem um pool, é que esse pool já foi, né? Mas a gente tem um pool grande de quitados. Acho que mais de 100.000 contratos já foram quitados aqui em Auto equity. Então se você colocar, sei lá, F dois anos paraa frente, aí você vai ter um bom p aí de novos quitados que poderiam ter uma CCB mãe lá, que a gente poderia fazer tratar eles como se fosse top up.  
**Fabio Zveibil:** Quando a gente começou a falar disso, era o P era de 20.000.  
   
 

### 00:44:23

   
**Luccas Speranzini:** Exato. Exatamente.  
**Fabio Zveibil:** Então, nessa perspectiva, perdemos essa oportunidade gigante. Так.  
**Amanda Martins Castanheira:** Aí eu vou levar pro time então pra gente dar uma olhada nessa questão do behava. Aí minha dúvida é se isso acontece no offers ou se acontece dentro do motor. Você sabe?  
**Eduardo Costa:** Acho que principalmente a partir do motor. O motor ele vai conseguir consultar vários dados internos, né? E aí é onde ele deve ser capaz de consultar clientes que quitaram contrato, clientes que têm contrato ativo em outro produto, de vários cenários e assim tomar as decisões e os eh a tanto as decisões de aprovação, o que deve ou não ser feito, quanto a definição dos parâmetros que vão ser usados no cálculo ali para na hora de calcular a oferta.  
**Luccas Speranzini:** É, acho que vai um pouco daquela daquela discussão que tá tendo também do do RDA, né? eh, né,  
**Eduardo Costa:** Угу.  
**Luccas Speranzini:** do é ali que em tese você tá trazendo todas essas essas informações tanto de meio que cadastrais, né, do cliente, né, se ele tem contrato ativo ou não tem contrato ativo, em qual produto, quanto essas informações do behavior, né, p\*\*\*, se ele, como foi o comportamento de pagamento dele no produto quando ele tava ativo ou no outro produto, tudo isso deveria est alimentando uma decisão de crédito e precificação no motor de decisão  
   
 

### 00:45:58

   
**Eduardo Costa:** Isso, isso aí.  
**Amanda Martins Castanheira:** Entendi. Tá bom. Aí a gente confirma com time de crédito. Beleza? Aí eu ia pro Q3, case de reestruturações.  
**Fabio Zveibil:** Что?  
**Amanda Martins Castanheira:** Aí a gente tem aquela ordem de use case, mas a ideia é que a gente tenha as entregas em geral de reestruturações e disponibilizar a central de negociação no aplicativo para clientes Q4.  
**Luccas Speranzini:** Não, só ia falar eh naquele ponto do Fábio Margulhes é super bom,  
**Amanda Martins Castanheira:** Eh,  
**Luccas Speranzini:** mas eu acho que ele não tá contemplado aqui, tá? Aquela ideia de que não existem produtos de reestruturação, na verdade é tudo ultra flexível e eu posso me adaptar à necessidade do cliente. Eu não acho que é como tá sendo pensado, né? Aqui eu acho que tem os cinco produtos de reestruturação. Aqui a gente vai conseguir colocar esses cinco produtos de reestruturação para cada um deles vai ter uma política e precificação e a gente vai conectar ali com o plano de parcelas, o o proposal para sair com a oferta. Não acho que vai ser ultra flexível.  
**Amanda Martins Castanheira:** A ide,  
   
 

### 00:47:11

   
**Luccas Speranzini:** Eu entendi que não, né, Amand?  
**Amanda Martins Castanheira:** a ideia é que sejam variáveis. Então, ao invés de hoje ser esses pacotes,  
**Luccas Speranzini:** Tá.  
**Amanda Martins Castanheira:** esses combos, a gente tem a variável. Então, é mudar o tempo de carência com o valor da parcela, é realmente mexer quebrado e não examente tão  
**Luccas Speranzini:** Boa.  
**Amanda Martins Castanheira:** fixo.  
**Luccas Speranzini:** Então, show.  
**Amanda Martins Castanheira:** Aí Q4 a gente iria pro consignado e 2027 home equity. A gente até conversou um pouco hoje com Marcures também sobre isso.  
**Luccas Speranzini:** Aí esse esse dataset de variáveis, isso já tá estabelecido, Amanda.  
**Amanda Martins Castanheira:** Quais são as variáveis? Eu tenho,  
**Luccas Speranzini:** Exato.  
**Amanda Martins Castanheira:** eu tenho essa visão de lista. Eu posso te  
**Luccas Speranzini:** É isso.  
**Amanda Martins Castanheira:** mandar.  
**Luccas Speranzini:** Acho que é legal ter uma boa discussão de negócio, né? Porque sei lá, quebrar em parcelas semanais que a gente fez um testezinho lá. Eu não sei se uma variável é essa que você tá  
   
 

### 00:48:13

   
**Amanda Martins Castanheira:** a gente tá considerando parcela,  
**Luccas Speranzini:** considerando.  
**Amanda Martins Castanheira:** valor, eh, data de vencimento, tem mais algumas. E aí a taxa é sempre como um output,  
**Luccas Speranzini:** Sim,  
**Amanda Martins Castanheira:** mas aí eu compartilho.  
**Luccas Speranzini:** sim.  
**Fabio Zveibil:** É,  
**Amanda Martins Castanheira:** Ja.  
**Fabio Zveibil:** tem um negócio também dessa essa dessa central de negociação. A gente tava falando também, não vou lembrar, caramba, mas tanta conversa que eu não lembro mais onde a gente fala as coisas. Eh, mas que a gente deveria ter os produtos de negociação ou as combinações de negociação pra gente chamar de produto para não ter as cinco opções só. Eh, disponibilizadas independente do canal. Então, o cliente pode se autosservirativo, ele pode se autosservir no WhatsApp, ele pode eh receber uma oferta pela operação num atendimento, ele pode eh receber uma oferta pelo agente do AI Factory e tá todo mundo com o mesmo produto por trás ou com as mesmas combinações por trás, oferecendo da melhor forma possível pro cliente. seja ele querendo um atendimento humano, seja ele querendo um atendimento agêntico ou ele eh querendo ver na telinha do aplicativo.  
   
 

### 00:49:35

   
**Fabio Zveibil:** Eh, então a dúvida é, esse negócio tá sendo construído assim ou vai ter fal assim: "Não, esse negócio só dá para fazer pela operação ou esse negócio só dá para fazer pelo aplicativo?  
**Amanda Martins Castanheira:** Sim, a ideia é que sejam todos os canais com a mesma informação. Eh, a gente até tava falando um pouco disso também sobre qual canal começar. Por exemplo, o WhatsApp ele tem algumas particularidades, principalmente na visão de dados, né, do mo corrido, de sei se era dados, mas de autorização de acesso. Por isso que a gente colocou principalmente aqui como primeiro canal, uma visão de alto serviço. O que a gente consegue fazer são algumas canais com misturado. Então, por exemplo, lá começa no WhatsApp, eu consigo autenticar e direciona para um LV. A gente pode também começar em algumas versões assim até ser tudo nativo. Acho que esse é o ponto. Os nativos são mais complexos do que começar em versões que é o autoerviço, mas inicia o WhatsApp e, por exemplo, a gente joga para um review, que o WhatsApp eu lembro que era o mais complexo.  
**Eduardo Costa:** É assim,  
**Amanda Martins Castanheira:** เลย  
**Eduardo Costa:** quando a gente tá falando das entregas, a gente não tá deixando claro essa questão de os canais de comunicação.  
   
 

### 00:51:05

   
**Eduardo Costa:** E talvez, não sei se vale a gente trazer isso para ficar mais claro, né? Porque quando a gente diz: "Ah, o cliente ele vai poder fazer upel, né, ali topup num arquitetura nova e autosserviço." Eh, ele poderia fazer isso pelo app, ele poderia fazer isso 100% pelo WhatsApp, ou ele poderia começar pelo WhatsApp e ser direcionado pro app, ou ele poderia fazer por telefone e aí vai ter, sei lá, vai ter um consultor que vai ter acesso ali a alguma ferramenta interna que vai dar o suporte. Então tem vários vários fluxos, né? E e desde o começo, sempre quando a gente falava sobre experiência, eh, nas visões ali que a gente apresenta também, a gente sempre focou bastante no app, né? Então, com certeza o app seria a a entrega principal. Eh, mas a questão do WhatsApp é bastante importante, né? Várias pessoas já trouxeram isso, mas eu acho que também dentro do WhatsApp a gente pode pensar em ter entregas incrementais no sentido de uma primeira entrega que ali ter algum agente conversacional que ele identifica, né, que na verdade o cliente ele quer fazer uma opção de reestruturação e ele só direcionar pro app. Aí depois ele identifica e apresenta quais opções ele quer fazer. Então ele já direciona com alguma coisa escolhida.  
   
 

### 00:52:28

   
**Eduardo Costa:** até um ponto que seria de fato a gente ter toda a originação em alto serviço no WhatsApp, que é algo que a gente não tem na Creditas, né? Se eu for fazer um primeiro contrato hoje, eu não consigo fazer isso no WhatsApp. Eu não consigo eh passar, eu consigo cadastrar um lead no WhatsApp só, né? Mas eu não consigo fazer todas as etapas, ficar trocando a minha proposta, eu quero mais, eu quero menos. Aí eu recebo um link para fazer a vistoria, eh, eu vou lá e faço, recebo um link para fazer biometria, vou lá e faço. Eu acho que a gente vai chegar nisso, mas talvez seja uma entrega posterior, né? Então, só que assim, independente do canal de entrada, a a regra, as regras e o registro do que tá em andamento vai tá no mesmo lugar, né? Então isso sim, a questão do seu mini channel de independente da onde ele venha, a informação tá no mesmo lugar, vai ser atendida. Agora não é porque a gente, por exemplo, tá dizendo: "Ah, vamos priorizar entregar a jornada de Opel Top, que quando for entregue a gente já vai ter todas as opções possíveis de canais. Talvez a gente vai ter alguns e outros vão ser feitos posteriormente. Aí talvez, não sei o que vocês acham, a gente pode deixar isso mais claro, sabe?  
   
 

### 00:53:35

   
**Eduardo Costa:** Quais canais vão estar disponíveis, em qual ordem? Qual que vai ser mais para frente?  
**Fabio Zveibil:** É, eu eu eu acho que faz todo sentido ser incremental, tá? Mas primeiro garantir que é igual a por trás. Para mim isso é isso é básico e parece que é óbvio, mas hoje não é assim. Hoje tem coisa que só dá para fazer via operação. Por qu? Sei lá, porque o TL do Jean tem o acesso master que ele consegue fazer uma coisa que em nenhum outro lugar a gente consegue fazer. Então, se ele já nasce agnóstico nesse sentido, beleza, a implementação, vou simplificar aqui pel o front, eh, ser incremental, tá beleza? Aí para mim é, se a gente já tá pensando no app, faz todo sentido. Então, pra operação tem que ser exatamente igual, né? Então, o que que o consultor vai ver ali no recupera, vai ser a mesma coisa que o cliente vai ver no aplicativo, no WhatsApp, eu acho que a gente vai conseguir abstrair essa complexidade quando a gente tiver o agente do time da do EI Factory conversando com o cliente e ele fazer esse meio de campo, porque hoje o problema é que a gente quer fazer no WhatsApp, que a gente quer construir a jornada nativa no WhatsApp.  
   
 

### 00:54:42

   
**Fabio Zveibil:** Mas quando um consultor tá falando com o cliente no WhatsApp, ele não tem a jornada nativa no WhatsApp, ele tá falando com o cliente. O agente pode ter ali o login dele, né? Agente Cai, eu tô recebendo ligação aqui do Caik, um maldito agente de voz, eh, que me liga 1000 vezes por dia, eu decidi atender. É o Caí que tenta me oferecer alguma coisa. Eh, Cai é legal porque tem ai no nome, né? Tem vários desses daí no hoje em dia. Eh, p\*\*\* saco, odeio esse Cik. Eh, mas o agente Caí que ele vai ter o login do recupera até a gente conseguir fazer as integrações que tá funciona tudo nativamente, ele vai ter o login no recupero, vai est falando com o cliente no WhatsApp, né? E aí eu matei a necessidade de uma jornada nativa no WhatsApp, porque o carinha, ah, ele vai no recupera, vai pegar informação, vai devolver pro cliente. Ah, agora não, não consigo pagar em 10 vezes, pode ser em 12, pode, já voltou, calculou e então para mim, o mais importante é isso, né? Que ele seja, que a solução por trás seja agnóstica e depois a gente consiga oferecer isso pro cliente em canais diferentes.  
   
 

### 00:55:47

   
**Fabio Zveibil:** E eu tô menos preocupado também com a, a gente falou bastante disso passado, né? omnicanalidade, o cliente começa num lugar, ele termina no outro, ele passa por outro, tal. Acho que a gente nascer com isso, a gente já nasce meio complexo, né? Mas eh a garantir que é a mesma coisa entre todos para mim é meio básico.  
**Amanda Martins Castanheira:** Estamos alinhados nesse ponto. E acho que é isso. Mais alguém dúvida? Pergunta.  
**Fabio Zveibil:** Quando a gente fala que a em negociação, acho que vale a pena até ajustar nos materiais, tá? Eh, negociação é alto, não tem a E a F. É igual. Eh, eu não acho. Hoje já é assim, o portfólio já é um só, né? Então não sei se deveria ter alguma diferenciação aqui na implantação em jornada de originação. Sim, a gente começa por autoec, depois a gente vê quando que a gente chega em autofim, mas tudo que é de negociação, seja os produtos de reestruturação, seja os produtos, bom top quando a gente conseguir fazer, deveria ser igual pros dois produtos, tá?  
   
 

### 00:57:01

   
**Fabio Zveibil:** Então é é um detalhezinho aqui nesse nesse segundo bloco do Q3. Eh,  
**Amanda Martins Castanheira:** Так.  
**Fabio Zveibil:** mas sempre vale checar, né? Será que tem alguma coisa que a gente tá construindo que só vai funcionar para autoer porque, sei lá, o cliente nasceu na jornada nova ou porque a gente implementou esse negócio com algum flag específico ou não. Não deveria, tá? Porque a cobrança não diferencia.  
**Amanda Martins Castanheira:** E não tem nada nenhum limitador, talvez.  
**Fabio Zveibil:** Não deveria ter de novo. Já depois de originado é tudo igual. é um cliente com um carro alinado e uma dívida. Tem uma tem diferenças nas características do LTV mais alto, o valor do veículo é diferente, tal, mas isso é política de originação. Na prática para atendimento, mesma coisa.  
**Amanda Martins Castanheira:** Tá bom.  
**Jean Meira:** tipo de abordagem não muda. Então é isso aí.  
**Fabio Zveibil:** Então, até a discussão se a gente deveria ou não, né? Mas independente disso, para sistema, não deveria mudar nada.  
**Jean Meira:** Korret.  
**Amanda Martins Castanheira:** Pros fundos também seria a mesma  
**Fabio Zveibil:** Pros fundos é tudo a mesma coisa.  
**Amanda Martins Castanheira:** coisa.  
**Fabio Zveibil:** A gente só tem preocupação lá na elegibilidade porque tem o LTV, o LTV do fundo ter o prazo, tal, mas depois de originado mesma coisa.  
   
 

### A transcrição foi encerrada após 00:58:47

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr