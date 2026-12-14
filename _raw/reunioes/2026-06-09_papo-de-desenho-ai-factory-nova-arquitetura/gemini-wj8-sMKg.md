# ð Observações  

 jun. 9, 2026

## Papo de Desenho AI Factory Nova Arquitetura

convidado [Guilherme Dekker](mailto:guilherme.dekker@creditas.com.br) [Henrique Hideki](mailto:henrique.hideki@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br)

Anexos [Papo de Desenho AI Factory Nova Arquitetura](https://calendar.google.com/calendar/event?eid=MDdjZ2ZldHIzczRuN29xNnBzZTRybXA1b2ogdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?usp=drive_web&tab=t.2kd185qghtfi) 

  
  

### Resumo

A estratégia para evolução da arquitetura de crédito e jornadas assistidas por agentes foi definida visando eficiência.  
  
**Evolução da Arquitetura**  
A arquitetura de crédito evolui de um modelo manual para uma operação agêntica focada em automação. A automação prioriza instâncias determinísticas, reservando agentes apenas para cenários de alta complexidade.  
  
**Estratégia de Suporte**  
Informações de débitos externos e Informações de Qualificação serão apresentadas apenas no resumo final da proposta para otimizar a conversão. Agentes de suporte foram definidos para instrução de documentos e resolução de falhas.  
  
**Orquestração e Integração**  
O orquestrador centralizará o status do cliente e seu histórico para adaptar o discurso de atendimento. A integração garante consistência na jornada, desde a coleta inicial até o pós-desembolso.

  
  

### Próximas etapas

  - \[O grupo\] Definir Experiencia Interface: Analisar a viabilidade de integrar o chat de atendimento na interface web movel ou direcionar o suporte para o WhatsApp. Avaliar o impacto da integracao na experiencia do usuario.
  - \[Tatiana Nogueira\] Validar Resumo Proposta: Confirmar se a apresentacao dos debitos veiculares deve ser exibida no resumo da proposta. Checar os requisitos de formalizacao para esta etapa.
  - \[O grupo\] Criar Consolidador Auditoria: Desenvolver ferramenta para consolidar decisoes e gerar relatorios de auditoria. Garantir que o sistema cumpra as exigencias regulatorias sobre a tomada de decisao dos agentes.
  - \[O grupo\] Padronizar Nomenclatura: Mudar os termos tecnicos de status de API para uma linguagem clara em portugues. Atualizar o codigo do agente para refletir essas novas definicoes.
  - \[Tatiana Nogueira\] Status na RAM: Adicionar status das etapas do cliente na plataforma RAM.
  - \[O grupo\] Alinhar com Backoffice: Discutir contexto de clientes recorrentes e inteligência de dados com a equipe de backoffice.
  - \[Tatiana Nogueira\] Onboarding de Documentos: Redigir comunicação de orientação sobre a atualização do DUT para o cliente após o recebimento do crédito.
  - \[O grupo\] Registrar Orquestrador: Documentar o funcionamento do orquestrador e seus componentes na plataforma.
  - \[O grupo\] Cronograma de Integração: Definir o planejamento e priorização de entrada de cada agente para o terceiro trimestre.
  - \[O grupo\] Reunião Técnica: Agendar sessão para definir como será realizada a integração técnica.

  
  

### Detalhes

  - **Contexto do Problema Técnico e Boas-vindas**: Tatiana Nogueira relatou falhas técnicas no mecanismo de caracterização da contabilidade, que impactaram o sistema Sierra, e deu as boas-vindas aos participantes presentes na sala e online ([00:00:01](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.ol8kvklhi4fh)).
  - **Visão de Futuro e Evolução da Operação**: Tatiana Nogueira apresentou a evolução da arquitetura de crédito, transicionando de um processo manual humano para uma "operação agêntica". O objetivo é promover o autosserviço ponta a ponta, com decisões assistidas por agentes para direcionar o cliente quando o autosserviço não for suficiente, reservando o atendimento humano apenas para casos extremos ([00:01:19](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.4kmqxcltmxp3)).
  - **Papel do Controlador de Voo**: Foi discutida a implementação temporária de um componente de "controlador de voo" para supervisionar os agentes. A função será garantir a confiabilidade da operação enquanto a organização migra de um modelo intensivo em pessoas para um modelo baseado em automação ([00:02:39](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.mu87mw55f6kr)).
  - **Escopo da Jornada do Cliente**: O grupo planejou iniciar o desenho da jornada pelo perfil "Ouro" (menor fricção) e expandir para outros perfis ao final do mês, incluindo etapas como comprovação de renda, residência, vistoria, documentoscopia e biometria na nova arquitetura ([00:05:15](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.ktcrgomkit57)).
  - **Agente de Vendas (Sales) e Hierarquia de Atendimento**: Foi definida a prioridade de atendimento: autosserviço (tela), seguido por agente, e por fim, consultor humano. Identificou-se uma oportunidade para um agente de vendas auxiliar na escolha da oferta e no convencimento do cliente ([00:08:43](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.z4vigkvre42c)).
  - **Contexto e Continuidade da Interação**: Discutiu-se a necessidade de os agentes manterem o contexto da jornada do cliente, mesmo que o usuário mude de etapa ou retorne a pontos anteriores, garantindo que o cliente não perca o histórico caso interrompa o processo ([00:11:27](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.mzoix65accwg)).
  - **Experiência do Usuário (UX) e Interface**: Os participantes debateram a complexidade de exibir um chat de agentes em telas pequenas (mobile/web) e a possibilidade de integrar a experiência no WhatsApp para garantir fluidez, visto que 80% dos usuários acessam via celular ([00:15:06](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.arv5z95kkbr2)).
  - **Quebra de Objeções e Recuperação**: O grupo identificou a necessidade de agentes para lidar com a "quebra de objeções", como recuperação de e-mail e ajustes de proposta, para evitar que o cliente abandone a jornada por dúvidas simples ([00:18:30](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.k2yw3whbeu96)).
  - **Tratamento de Débitos e Informações de Qualificação (IQ)**: Discutiu-se a estratégia para lidar com débitos veiculares e o IQ. Ficou decidido que informações sobre débitos externos e IQ serão apresentadas no resumo final da proposta, visando otimizar a conversão e não sobrecarregar o início da jornada ([00:21:17](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.3jzt72r8ptbq)).
  - **Gestão de Refluxo e Suporte**: O grupo definiu que a tratativa de problemas (refluxo), como a necessidade de pedir comprovantes adicionais, deve ser centralizada em agentes de suporte, diferenciando as funções de cada tipo de agente ([00:24:36](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.itw7hchfiws0)).
  - **Agentes de Suporte para Documentos**: Foi estabelecida a necessidade de agentes especializados para instruir o cliente na coleta de documentos (RG, renda, residência) e para resolver problemas específicos relacionados à qualidade ou autenticidade dos arquivos enviados ([00:26:35](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.x6kwkv3afma)).
  - **Padronização das Funções de Suporte**: Tatiana Nogueira definiu três funções principais para os agentes: coleta de dados, instrução ao usuário sobre como realizar a coleta, e resolução de problemas técnicos ou de fluxo, como novas tentativas de biometria ([00:29:01](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.ogqukpa2lud0)).
  - **Integração entre Automação e Agentes**: Ficou esclarecido que os agentes complementam, mas não substituem, a automação. O fluxo estabelecido é: componente automatizado analisa; se aprovado, segue; se "grey zone" (indeterminado), passa para o agente; se falhar, vai para humano ([00:32:23](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.ef404kmwwxls)).
  - **Determinismo da Automação**: Os participantes reforçaram que a automação é determinística e deve sempre ser a primeira instância de análise devido ao custo e eficiência, enquanto o agente atua em instâncias de incerteza ou complexidade ([00:36:00](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.onu9it3dkx4)).
  - **Jornada do Garantidor**: O grupo discutiu a necessidade de incluir o garantidor na jornada, replicando etapas como OTP, documentoscopia e biometria, decidindo manter o processo manual ou simplificado no momento devido ao baixo volume ([00:38:21](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.8vzr8wg3f067)).
  - **Normalização de Terminologia**: Identificou-se um problema com o uso de jargões técnicos de APIs (como "IK") expostos ao cliente. Foi decidido implementar proxies para traduzir esses termos para uma linguagem compreensível, como "financiamento" ou "crédito" ([00:40:51](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.s05y78lqjowf)).
  - **Consolidação e Decisão Final**: Foi abordada a criação de um consolidador que atua antes do resumo final, analisando todas as políticas de formalização e débitos para tomar uma decisão ponderada, visando reduzir o refluxo de processos ([00:43:10](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.z7czygympagc)).
  - **Hub de Acompanhamento (Status e Refluxo)**: O grupo definiu o papel do "Hub" como centralizador do status do cliente, local de instruções de refluxo e ponto de direcionamento caso o cliente precise corrigir etapas, mesmo após o abandono inicial ([00:45:44](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.f3xxqexet1m0)).
  - **Inteligência no Orquestrador para Retorno de Clientes**: Discutiu-se a necessidade de o agente e o orquestrador identificarem se um cliente é recorrente, utilizando o histórico para adaptar o discurso e evitar repetições desnecessárias ([00:48:13](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.cih8oglszqro)).
  - **Pós-Desembolso e Integrações**: Foi mencionado o processo pós-desembolso, incluindo a atualização de DUT e mensagens de pós-venda, ressaltando a importância de manter a integração com as equipes de formalização e plataforma para consistência da jornada ([00:50:39](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.dlx5d4n12c7z)).
  - **Planejamento Futuro e Encerramento**: Tatiana Nogueira sugeriu a organização do planejamento para entregas no terceiro trimestre e a necessidade de futuras discussões sobre como lidar com clientes recorrentes ("return leads") e dados imutáveis, encerrando a reunião ([00:53:40](https://docs.google.com/document/d/1qIR9C90zXsjR6uLu0zg1rj74HObQs6bnjXSwj8-sMKg/edit?ouid=108913238464406425154#heading=h.bgvfmwwqrouw)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=NCqyZFV20pK3rRax6F48DxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 9, 2026

## Papo de Desenho AI Factory Nova Arquitetura - Transcrição

### 00:00:01

  

**Tatiana Nogueira:** Eh, o mecanismo de caracterização da cont das 5 da tarde parou de funcionar. Ah, meu fé, pera aí. A gente não conseguia resgatar quem ter alguns para que tem que Ah, graças a Deus. Só que impactou, impactou a gente impactou a Sierra, porque bem na hora que a gente ligou a Sierra aconteceu isso. Verdade, foi já ia perguntar se foi acontecer que o o banco de aplicação já tava topando todo dia. Aí chegou se uma nova volume. Sério? É cada nova mensagem. É todo início de dia. Eh, você viu quem tá na sala? Acho que dá para aquela moça loira da ponta ali,

**Renan Santos:** Veja,

**Tatiana Nogueira:** ó.

**Renan Santos:** eu reconheci.

**Tatiana Nogueira:** A Isa, a nossa exdeve, lembra?

**Renan Santos:** Eh,

**Tatiana Nogueira:** Invadiu aqui a sala. A vantagem fez um teste. Renan tá aqui, ó. Cadê? Ah, você fechou a câmera? Ah, não. Tá cantinho. Bom, pessoal, vamos lá. O Renan tá ali online,

  
  

### 00:01:19

  

**Renan Santos:** G

**Tatiana Nogueira:** tá? E o gatinho, o gatinha dele. Eh, boa. Eh, por que que eu puxei essa agenda, pessoal? Acho que a gente não parou para ter um papo de desenho da experiência do cliente ali pensando em agentes. Então, essa é uma reunião bem de mão na massa aqui pra gente pensar juntos como que a gente espera essa jornada. tá pegando então. E e aí depois a gente vê quem que faz o quê,

**Renan Santos:** Так.

**Tatiana Nogueira:** enfim, né? Parte para essa para essa parte mais de planejamento. Mas eu não sei se todo mundo já viu esse slide e eu acho que é legal compartilhar que já foi até dividido com Sérgio e o Forcano eh da nossa visão de futuro, né? Então, quando a gente fala aqui no momento um, é o momento que a gente tá de processo totalmente humano ali, dependendo de alguém para eh fazer os processos ali pro para ter o desembolso pro cliente. A gente tem alto serviço, mas é muito baixo, né? Então, estamos considerando ali maioria eh eh com apoio do humano. Quando a gente vem pro momento dois, que é o momento agora de modernização da arquitetura, que é o que a gente tá desenvolvendo, a gente já tá evoluindo para eh focar em alto serviço, estimular al serviço, então tendo cliente seguindo ponta a ponta sozinho.

  
  

### 00:02:39

  

**Tatiana Nogueira:** Eh, mas a gente também tem um bloco de decisões assistidas que é o tarefador que a gente fala, que é tendo um time de formalização, ainda intervindo de forma humana ali para fazer uma vistoria, para fazer alguma tarefa manual. Eh, e aí a visão de futuro que a gente quer chegar ao momento três é uma operação agêntica. Então, a gente continua focando em alto serviço o cliente podendo seguir sozinho, mas no momento que ele não consegue seguir sozinho, a gente vai ter o apoio, vai ter decisões assistidas para definir para onde que eu eh jogo esse cliente.

**Renan Santos:** M.

**Tatiana Nogueira:** E a ideia é que primeiro ele caia para um agente e em último caso ele caia por um humano, tá? E aí aqui tem essa caixinha de controlador de voo, que é algo que vai ter temporariamente ali para controlar esses agentes e aprimorando eles para a gente confiar 100% neles na nossa experiência. Então, de forma bem macro, a gente tá num processo de evolução, de sair de um atendimento humano para uma operação agêntica. E aí aqui, eh, que é o zoom que eu quero dar com vocês, quando a gente fala dessa operação agêntica, tem a oportunidade tanto do atendimento ao cliente quanto da parte de automações ali com os agentes de backups. Então, eu pensei da gente rabiscar aqui o que que a gente pensa da jornada ponta a ponta, onde que entra o agente, tem algum agente que a gente não pensou, que vai pensar aqui agora, que seria legal ter.

  
  

### 00:04:02

  

**Tatiana Nogueira:** Então, é um pouquinho disso pra gente rabiscar. Só uma coisa, o controlador Jo você falou temporariamente na minha cabeça. É, então negócio muda, o negócio evolui, mas assim vai diminuindo, né, na minha visão, pelo menos vira vira mais ba e menos factory, como é hoje. A gente precisa de oito pessoas para tirar um produto do chão, né? Provavelmente no futuro você não precisa de oito pessoas para manter um produto é o onde vai est toda a implementação, né? Você não pode deixar de monitorar isso? Sim, vai ser algo que vai ser constante, né? Tá bom, obrigada pelo pela correção. Então beleza, vamos desenhar. Desenhar experiência ou arquitetura? Então eu tinha pensado experiência. Você acha melhor arquitetura? Vamos experiência. Acho que experiência. Acho que começa pela experiência, né? Exato. Tá bom. Bom, gente, sei nem por onde começar. estão me ajudando aí. Acho que eu posso tirar outro lado. Acho que a gente pode pensar na jornada do cliente, tipo, boa. Momento que ele já lev pode ser a partir de auto equity aqui, né?

  
  

### 00:05:15

  

**Tatiana Nogueira:** Auto equity. É, mas eu acho que é legal a gente pensar nas outras buus porque vai ter que atender. Mas vamos começar uma para para ficar mais fácil. Acho que depois fica fácil evoluir para outros. Legal. Beleza. Vamos lá. Onde começamos essa jornada, gente? Eh, a gente começa muito mais com seios, né? Vamos começar de crédito aprovado porque assim, a nova arquitetura a partir dessa etapa ali, do cliente vai receber, aliás, tá clara a experiência, a nota de experiência vai mostrar aqui. Mostrar, né? É, deixa eu mostrar. Tem as telinhas aqui. Talvez não seja a versão final, tá? Mas é só para vocês entenderem. aqui. E deixa eu compartilhar com o Renan também. Eu mostro aqui. Ele vai desenhando enquanto isso. Pode ser. Obs. Uhum. Deixa eu colocar aqui e aí a gente deixa essa tela. É, tem tem como vir. Eu acho que dá para virar a câmera. Bom, a primeira jornada que a gente implantou é pro perfil ouro, que é o perfil com menos fricção.

  
  

### 00:06:26

  

**Tatiana Nogueira:** Eh, e aí, como eu disse, a modernização da da arquitetura é depois do eh a partir de crédito aprovado ali. Então, o cliente teve o crédito aprovado, se quiser para te sentar aqui. o cliente teve o crédito aprovado, ele vai ver uma tela de oferta, eh, e aí ele vai poder brincar ali com a proposta para escolher qual que ele quer. Escolhendo, tem uma etapa nova de ATP. Então, por enquanto, o ATP tá aqui só com a com a validação do celular do cliente. Ele fazendo a validação, a gente começa um processo ali de formalização, né? Então, eh, ele faz uma documentoscopia, biometria, tudo isso é são componentes, tá? Eh, e aí ele pula para uma tela de dados adicionais. Hoje ela não tem todos esses campos, se não me engano, só só patrimônio, né? Eh, e aí depois a gente já pede os dados fixs, ele vê um resumo ali da proposta que ele escolheu e ele vai pra assinatura. Hoje a assinatura tá com jogando para Click Sign, mas o time de contracts já tá desenvolvendo para na própria experiência ele poder assinar ali e enfim. Então essa é a jornada que a gente construiu e aí o que que vai entrar?

  
  

### 00:07:37

  

**Tatiana Nogueira:** de jornada eh a partir do final desse mês. Ai não tá aqui o slide, tá oculto. A partir do Não, não é esse não. Ah, esse aqui. A partir do final do mês, aí a gente vai contemplar novos perfis, não só perfil ouro. Então os leitos que precisarem comprovar renda, residência e fazer vistoria também vão estar elegíveis à nova arquitetura. Então é igual aquele que eu mostrei para vocês. Então ah, só não colocou o ATP aqui. Deveria ter o ATP aqui, mas daí ele faz documentoscopia, biometria. E aí no meio disso, se ele precisar, for elegível a fazer uma dessas etapas, vai aparecer um componente para ele enviar o comprovante de renda, outro para enviar o comprovante de residência e o outro para tirar foto do carro para fazer auditoria. E o resto tudo igual, Pix, resumo, assinatura e fim da jornada, tá? Aí, Aurélio, só para você que chegou agora, a ideia é a gente desenhar a jornada do cliente, eh, pensando onde que os agentes vão entrar e de backofice, de sales. E aqui até possivelmente a gente avaliando, putz, seria legal ter um agente de sei lá o quê ou enfim, tá?

  
  

### 00:08:43

  

**Tatiana Nogueira:** Então, logo de cara a gente já acho que a gente já vê alguns na minha cabeça. Vamos começar pela oferta, então vai então falando pela eh oferta. Acho que nessa etapa, eh, nessa etapa eu já vejo grandes oportunidades ali pra gente ajudar o cliente a avançar. Então, eh, eu não tenho o número certo aqui, mas tem um 46% tem de, eh, não segue por convencimento. Então, eu vejo aqui já um agente apoiando o cliente nessa etapa de escolha da proposta, de eh incentivar ele de a escolher a oferta. Todo todo mundo sabe aquele conceito do primeiro tela, depois agente, depois consultou? Foi mais ou menos que a T mostrou ali, mas tá todo mundo com isso na cabeça. É, acho que isso vai pôr eh primeiro, na verdade a gente foi primeiro automação, foi primeiro, vamos pensar no futuro, vai. Futuro é agente, automação, né? Não é primeiro sempre o auterviço, né? Serviço verdadeiço na tela, né? Aí depois o autoserviço via agente e aí depois consultor. Isso falando no que é client facing assim, né? Não, não tô ocorrendo backofice aqui, né? É interessa cliente.

  
  

### 00:10:02

  

**Tatiana Nogueira:** É é sempre ao serviço ou agente depois. Isso. Isso aí. mais barato mais caro. Exatamente. Cer a gente conversa mais e compensa ficamos com essa visão. Boa. E aí então pensando na primeira etapa, oi pensando nessa primeira etapa de opa, aí eu vejo então esse agente de sals ali para dar convencimento. Não sei se é é convencimento. Se vocês acharem com a gente o formato não tá ideal que vocês vão ajudando a fazer o desenho melhor, tá? Acho que acho que tá ótimo. Talvez desenhar todas as telas primeiro. Quer ir por por tela? Eu por tela, mas tá bom, tá bom. Caso azul que for de seos e vermelho que for depósito, tá? Tá bom. Eh, então eu vejo isso. Eh, não sei se teria a necessidade de algum outro agente nessa parte de oferta. Eh, a calculadora vai ter algum agente específico? Porque é é que calcular as ofertas, né? É que tipo salos vai ter o para para essa jornada toda que a gente vai colocar vai ser um agente só. Como que acente consultó, né? E aí dependendo da etapa ele tem especializado, se ele quer falar sobre, se quer falar sobre oferta, né?

  
  

### 00:11:27

  

**Tatiana Nogueira:** Aí alego, né? Porque se eu tenho microagentes que não entendem o que o outro fez, eu tenho o problema do cliente voltar para uma outra parte da jornada e e voltar o nome do cliente é tipo a gente não não tem o contexto, né? Inclusive seria muito mais fácil se desse para fazer um agente por por partezinha de jornada, tipo, seria muito mais simples, né? Só que como a gente a como a venda ela é circular, o cliente ele pode mudar de ideia e falar, ele pode estar no na biometria e querer discutir a oferta de novo. Aí a gente precisa construir um agente que consiga lidar com Mas será que ele vai tipo na documentoscopia e ele quer falar da biometria? Pode acontecer. É hoje nosso arquitetura. Será que ele faria isso? Ele pode querer voltar. Não tiometria paraentoscopio, mas sei lá. Eu acho que a oferta ele sempre pode discutir, né? É, mas se ele tá lá, tipo, ele tem que enviar o documento de renda, ele ia perguntar alguma coisa de documentoscopia, mas acho que acho que é mais fácil ter um outro cenário, tá? Eh, ele tá, sei lá, no na residência, ele já passou por dentro, tá?

  
  

### 00:12:44

  

**Tatiana Nogueira:** E aí ele ele dá uns 5 minutos ele fala: "Não, mas eu tenho um aluguel que eu recebo, poderia melhorar aqui". E aí ele pede para enviar um um outro comprovante somado ao olerite dele para poder modificar a oferta e pegar um valor maior. Isso acontece. Se a gente pega experiência conversacional, ela nunca raramente acontece no mesmo dia, né? Todas essas etapas. Então, passou uma semana, a pessoa ainda não fez a esteira toda, né? Ela pode querer voltar em algum etapa período. Olha aí, como impressiona o cálculo de oferta que tem de validade? Vai ser 30 dias de validade hoje. Ah, acho que com s dias de de validade só tá sete agora. Ah, tá certo. Sete bom saber que tá bom saber. Ah, era só tem sete dias. Ah, achei que era 30. Uma escolha nossa por enquanto, tá? pra gente dar o follow mais rápido por isálise, né? Acho que acho que as etapas aqui que você tá falando que ele vai ser o mesmo agente para todas as etapas, né? É, mas mas talvez é legal o que você fez no sentido que qual que é a nossa nova arquitetura que a gente não sabe se é essa, tá?

  
  

### 00:14:03

  

**Tatiana Nogueira:** Tem um agente só que tem 14 skills e talvez a gente podia até colocar talvez as skills por é então da tava falando uma sequência calculadora, porque daí assim a gente tem a pretensão do cliente poder simular do que faz melhor, faz mais sentido para ele. Aí aqui acho que seria uma coisa relacionada à calculadora. Isso. Coloca proposta, que é como a gente chama esse de calculadora. A gente tem uma skill de proposta e tem uma outra skill de quebra de objeção. Não é esse trof? É que esse vai ser o genérico. Pensa que o agente de convencimento vai ser a a raia toda aí que você tá desenhando. Tomado. Aqui a gente tá falando desse desse agente, essa skill eh a própria interpassa com cliente com chatzinho ali voando a tela ou a gente tá falando de cada atualizado? Não, não definimos. Tô essa a forma que a gente gera o conteúdo. Agora se vai ser display no chatzinho no whats. Não, como é que o nome da segunda? Eh, quebra de objeção. Que eu fico pensando se eu tô na interface com cliente, aí você tá fazendo proposta aí da tela, né?

  
  

### 00:15:06

  

**Tatiana Nogueira:** Eh, e aí eu, tipo, a gente vai falar o quê? Olha, clica no botão para colar pra próxima etapa, não? Eh, ou você vai eh mudar a proposta, aí você vai repetir na tela pra cliente ver. Ah, hein? Então, eh, o fiquei pensando nessa nessa dinâmica aqui que parece que confusa a todos os níveis de interações com a interface junto quanto no WhatsApp mesma coisa, né? Sim. É, não depende se vai querer trazer o usuário do WhatsApp paraa experiência de ou já fazer toda a experiência dele no WhatsApp. É que tipo, voltando naquele auto serviço, agente humano, a gente entende que o agente tá mais ali, porque é difícil de em uma sentada ele fazer tudo isso, sabe? Então, por isso que você precisa desse segundo canal de WhatsApp, que é uma é uma retomada, é um Sim, mas eu imagino um agente na experiência também. Beleza. Aí é uma outra experiência que talvez a gente tenha que fazer ajustes assim. É, aí entra só confusão aí do que que a gente vai fazer com a interface quando falou, cara, tô com chat ali, né? O cara tá fazendo propósito, cara. Só que eu tô com uma tela ali com uma com valor que ali, eu tô com um chatzinho aberto.

  
  

### 00:16:12

  

**Tatiana Nogueira:** É, não, eu penso uma avança, mas ele não pode renderizar de volta, tá? Eu vejo com uma oportunidade, tipo, ah, atualizei aqui para você, imagina magicamente ali veio o mousezinho do consultor, imagina que negócio legal, tipo, fica um multiplayer do cliente do agente assim trabalhando junto tela. Não, eu vou sair dessa empresa não comp não, mas aí você faz assim um puff pro usuário. Eu assim na tela aqui tipo algum iconezinho do agente, entendeu? Daí se ele quiser, ele começa a conversar com a gente na tela, entendeu? E a gente vai ajudando ele. Não, isso sim. Mas, por exemplo, se ele muda a proposta, aí a dúvida do Aurélio é: "Eu tenho esse card aqui que tem uma proposta fixa, eu preciso atualizar tudo". É, né? Atualizar. É, olha que tecnicamente dá pra gente fazer. A gente atualiza a página. Atualiza a página. Eu eu tenho mais preocupações de interface, Rafaí, ó. Como que a gente coloca um celular com a tela pequena, um chat? mais os conteúdos que estão ali, porque aí sem tirar o peso do que o usuário também tem que seguir, tem que fazer.

  
  

### 00:17:19

  

**Tatiana Nogueira:** E você precisa disso também, né? Você precisa desse porque se o usuário não tá querendo continuar pela diferença, não, talvez não deveria só e que é o que fazer pelo WhatsApp. Ele falou assim, tem eu tô construindo a jornada ponta a ponta via WhatsApp. Se seente quiser subir assim, tá ótimo para mim também precisa. Então acho é Rafa, acho que isso é um ponto pra gente pensar depois, né? Como é que vai ser essa experiência que a telinha pequena, se a gente joga pro WhatsApp, enfim, acho que isso é um ponto essa experiência aí é é web ou é é web? É, é os dois, né? Ela é no celular, mas ela não é, né? Ela é web. Isso é que a gente tem que 80% dos nossos usuários vem é celular. Celular e ela tá disponível no também. Não, não é não, né? Vai é disponível web. Ela renderia uma coisa sem o topo rodapé. Tá? Eh, voltando então pra tela de oferta, então acho que aqui seria essa parte proposta quebra de objeção e geralmente errado, me ajuda a lembrar, mas acho que nessa etapa tem muita dúvida também do do processo. Não sei se a gente colocou alguma não do processo, mas dúvida de tipo isso como um todo.

  
  

### 00:18:30

  

**Tatiana Nogueira:** Tem dúvida do produto, tem o cliente que esqueceu o e-mail, tipo que o e-mail vem antes, né? Vem depois agora experiência nova, né? Mas mas então tipo já é uma coisa que pode botar aí na segunda tela. Ah, perdeu o e-mail, como é que a gente chama isso? Ah, recuperação de agora vai dar para recuperar a culta que a gente não a gente não recupera já tem a gente já para recuperação de culta. A gente não recupera, a gente fala: "Ah, segue aqui comigo, tal". Tipo, se você quiser, você pode entrar em contato lá com Acreditos no número ou pode seguir aqui comigo. E aí eu tento sempre seguir aqui comigo que ninguém quer ligar. É, não. Ah, isso aqui é legal porque, por exemplo, tá no backlog e e de repente será que não faz com a dia? Tá bom. Eu acho que não é isso, né? Backofice a não tem nada, né? Ainda tem oferta tem lembrar da coisa antiga. Nesse quebra de objeção tem umas subrficações, tipo que a gente nem faz ainda bem, tá? Mas tipo, às vezes o cliente não tem limite e uma das saídas é inserir mais renda.

  
  

### 00:19:43

  

**Tatiana Nogueira:** Não, a reguladora só ensina, tipo, a só faz coisa. Tem outra situação que, tipo, ah, poderia trocar o carro do cliente. Tem tem umas outras situações dentro de quebra de objeção que pode que pode ser mudar o jeito que a oferta tá tá setada proposta, né? Colocar em quadrinho de cliente. Só tô escrevendo aqui. Tá bom. Legal. Aí, R, se você lembrar de mais alguma coisa que você vê na experiência ali que a gente poderia tentar resolver, porque daí acho que um dos grandes pilares aqui é a gente evitar recurso e eh também impossibilitar tratar o recurso. acho que ainda não entra muito nessa questão de dessa parte de enquadramento de proposta. Acho que a própria experiência ver se consegue já dizer pro cliente também, né, gente, se ele não vai caber ou que não vai atender o pedido dele, já fazer as ofertas de adicionar mais ainda bar. É, e ele também não sabe ali que mexendo nas condições, né, pode eh alterar al eh melhorar as condições para ele. Então, acho que o a gente poderia apoiar nesse dúvida, tá gente? a proposta de nível de de avanço que a gente já táando os agentes, ele já consegue lidar com o perfil mais complexo, tipo de que tem top mais o for mesmo é mais o forno e a gente ainda não tá lidando com vistoria render residência, mas em duas semanas a expectativa é lidar com é aquele que atentar todos esses perfos.

  
  

### 00:21:17

  

**Tatiana Nogueira:** Eu lembrei de mais uma coisa enquanto a gente falava. Eh, que que era eh você falou de refluxo, tem um tem duas coisas que são importantes na oferta do cliente, uma IQ e a outra é multas. É, então acho que isso entra como um componente ela escrever aqui. Mas então é, essa é uma decisão bem legal pra gente ter aqui na sala, porque isso vai afetar a oferta do cliente. Sim. É, a gente quer lidar com isso aí ou a gente quer lidar no futuro e gerar o refluxo para ir? Sim. Aí, eh, se eu não me engano, o pessoal de sua papá de estruturação que tá colocos agora. Eh, mas eu não lembro qual é na resumo, né, que vai entrar, você lembra? É, vai entrar em oferta. Na é resumo ou oferta que vai valor tem que entrar em oferta. Já tem que entrar em oferta, tá? Então, acred, mas pode ser que ele só mostre o resultado no resumo, sabe? Mas ele já sabe na tela de oferta eles já calcularam já o Ah, sim, mas que eu acho que vai apresentar pro cliente no resumo. Quase certeza. Eu preciso olhar, tá?

  
  

### 00:22:17

  

**Tatiana Nogueira:** Mas eu acho que é aqui que vai entrar eh déficitos. Então, na primeira entrega aqui, que que vai acontecer? No resumo vai tá lá, tipo, uma linha de débitos X e falando, ó, a gente vai quitar eh esse valor, então o saldo a receber vai ser descontado. Isso a gente não vai dar a opção na primeira entrega do cliente poder quitar por fora. Isso vem em Q3. Mas as expectativas dele não pode ser quebrada, não faz mais sentido mostrar esses débitos já expectativa de que valor receber. Então, pelo que a gente fala com o tipo de formatização, eles costumam deixar pro final, porque daí, tipo, já convenceu o cliente, ele já fez tudo, sabe? Aí tem uma relação de custo também de algumas coisas que a gente nem sempre consulta tudo lá no começo. É verdade. Isso também a gente descobriu que consulta. Consulta tudo bem no crio. Tem consulado. A gente tá fazendo para o outro fim, conversando até com Eduardo porque ele quer usar para um ponto variado, mas em alto fim a gente escolheu mostrar só no final porque o logista não vai mudar de ideia para ele até vai aumentar a conversão, porque hoje ele tem que quitar manualmente, né?

  
  

### 00:23:27

  

**Tatiana Nogueira:** Tá hoje em outra época já sequita pelo cliente, então vem comer a caneta gente, mas tá acho que a gente tá falando de débito e que o vai resolver que interno. Isso aqui é débit débitos veiculares, mas a gente tem que externo, que aí sim um componente específico de boleto. Esse a gente ainda não vai ficar na experiência, mas eu imagino que vai ser uma tela meio documentoscopia da vida ali pra gente. Não, mas aí acho que aqui talvez seria na oferta, né? Mudar bastante. Aí é que na o poleto, ele tem que mandar pra gente mais perto do da assinatura. É que na oferta a gente tem aquela questão que às vezes o usuário ou ele fala que tem que, mas ele fala que tem o IQ, mas ele não fala o valor correto. Interno a gente nem fala, né? Por isso que a gente precisa que a gente consegue consultar service. Agora o externo ele tem que mandar o comprova o o boleto pra gente pagar. E tem outro que a gente tava falando do garantidor, que também vai a gente começou a discutir ontem. Eh, a gente definiu qual etapa que era, sai dá por aqui, né? A gente consegue saber o valor certo do certo pós. Ficou ficou em aberto, tá?

  
  

### 00:24:36

  

**Tatiana Nogueira:** Tinha um cenário pós Pix e um cenário pós OTP e aí abrir um paralelo. Vou colocar tudo aqui. Vai, aí a gente só definir, tá, pessoal? Mas vou colocar tudo aqui, débitos e Q e garantido. Dados e garantidos. É, é sobre sobre que e débitos. Então, a gente tá tomando a decisão de não mostrar pro cliente no momento da oferta como é que vai ficar a situação real dele. Isso. E aí aqui também então deveria ter um agente para tirar essas dúvidas, né? É, e essa é a natureza, tipo, a gente fala dessa palavra misteriosa que é refluxo, mas essa é a natureza do refluxo. É quando a gente não descobre o problema o quanto antes e não resolve o quanto antes. E o que e é por isso que a gente tem que ser circular, porque essa pode ser uma decisão. É, e vai ter que ter quebra de objeção aqui também. Exato. Tipo, na verdade, o que vai acontecer é que o cliente vai ficar tritado aí e alguns vão fechar e alguns não vão fechar. Eh, e às vezes tá tudo bem, às vezes compensa mais fazer isso do que falar tudo antes e perder o cliente quanto antes, sabe?

  
  

### 00:25:36

  

**Tatiana Nogueira:** Ah, e aqui entra num ponto importante que eu falei ontem na reunião de da de manhã lá, aquele exercício que a gente fez, que daí você quer de cadê o Decker aí? Eh, não, mas não deu problema não. Eh, lembra que a gente tava falando do de ter agentes apoiando o cliente na jornada para refluxo e tal, daí a gente fala: "Ah, isso é cops". A gente chegou à conclusão que não, que é sales, porque tudo que é contato com o cliente deveria ser, depende da função. Depende. É que tipo para lhe dar que o o boleto de IQ tá certo, isso isso é backoffice. Agora, tipo, deu um problema e falar com o cliente que deu problema em contornar essa e isso aí até pedir o boleto, né? Então lembrei disso. Então assim aqui na parte de garantidor vou ter que pedir coisas pro cliente. Seria um agente diferente? Alia um agente assist agente assistente. É uma skill diferente. Como é que a gente pode chamar disso? É uma skill diferente. Tipo, vai ter uma skill de qu lida com. É. Tá. Mas seria suporte Q, né?

  
  

### 00:26:35

  

**Tatiana Nogueira:** Sei lá. Isso é chamo de Q, mas pode ser suporte Q. É. Coloca só que coloca débitos também, né? E coloca um de garantidores. É, aí todos esses serião de suporte. Renan, tá dando para acompanhar aí? Ele tá na, eu acho que ele foi pra beha do Ah,

**Renan Santos:** Não tô aqui ainda.

**Tatiana Nogueira:** tio, eu falei, será que ele foi para beleza.

**Renan Santos:** Só vivo.

**Tatiana Nogueira:** Eh, tá bom. Acho que beleza. Vamos paraa documentoscopia. Qualquer coisa a gente volta. Eh, aí documentoscopia eu acho que de pode ter até suporte também, né? Todos esses vai ter suporte. O cliente a vai ter que pedir as coisas pro cliente ensinar ele a mandar. Então aí seria de documentos, eu acho. Daí poderia ser de RG, renda, residência ou você acha que seria separado? Não sei. E a gente tá seguindo separado agora, mas a gente até já falou que podem ter skills dentro de skills. Então tá, é para esse escopo, talvez vha a pena. poderia até funcionar um para tudo, mas acho que vão existir documentos que são mais complexos e que talvez vai demandar mais especialização.

  
  

### 00:27:58

  

**Tatiana Nogueira:** Mas é porque para PIT talvez não existe especialidade. Eu acho que é complexado é para analisar que é não tive cof. Será? Porque por exemplo explicar pro gente que em home que é uma capa de PTU, que que é uma matrícula, não precisa de uma certidão de sabe lá, não sei o quê. Uma vistoria pode ser mais complexa, por exemplo, ah, onde é que tá o chassi do teu Fusca 77? Sabe que eu vou tipo? Mas isso aí, tipo, beleza, é uma coisa que a gente vai ficar indo e voltando, acho que a gente não precisa se comprometer aqui. O ponto é que tem uma parte, todos esses tem uma parte em sales que é pedir, ensinar o cliente a pegar e lidar com problema quando ele acontece. E aí a a ideia é direcionar ele para ele anexar na experiência ou ele enviar ele? Ah, acho que se ele tinha WhatsApp. que ele quiser, né? Acho que assim, eh, aí vai, a gente tem que pensar como é que seria o agente na experiência, se é viável ou não, desse ponto que o Ronaldo trouxe, tipo, muita informação na tela e tal, porque se jogar pro WhatsApp aí vai ser mais fácil continuar no WhatsApp, né?

  
  

### 00:29:01

  

**Tatiana Nogueira:** Muito cliente foi pro WhatsApp porque a coitado, a gente tinha um cliente, ele tirou, ele pediu biometria, ele tirou uma foto, ele tirou um selfie dele, o cara tava, sei lá, no meio de uma obra, no meio do sol assim, sabe? Tipo, é tipo, essa é a realidade, assim, por isso que muita gente vai pro WhatsApp, porque é o canal da pessoa, da vida da pessoa, entendeu? p\*\*\*\*, de Pix, será que precisa dando um suporte também? Vai ter que pedir. É, todos v isso. Mas depois vem um status pending na nova arquitetura e vai ter que pedir até a pessoa que tem que ser um pix dela, né? É, não pode ser um pix de iss da história da mãe, né? Tá, vou deixar esse esse outro pessoal fal tô negativo. Se cair na minha conta vai o banco vai comer, vai vir isso deve ter um monte de gente. Acho que esse é que a gente pode falar por último que falou que tem mais vamos pensar na verdade, tá bom? Então todas as etapas são essas três falando coleta, né? Então são essas três funções, é coleta, é ensinar como é que tem que ser a coleta em alguns casos e lidar com o problema quando ele acontece.

  
  

### 00:30:04

  

**Tatiana Nogueira:** Mas você não tem sobrevídvidas porque, sei lá, às vezes o usuário manda o documento de residência no nome de não sei o quê. Aí ele pergunta: "Posso enviar não sei o quê". Isso, isso entra no segundo ponto de ensinar como é que é a coleta. Ou pode entrar no terceiro que é: "O cliente mandou coisa errada, aí arquitetura e office descobriram que é a coisa errada e tem que devolver para sales, tipo, essa é a coisa errada. Agora que vai ficar legal o desenho traceios de colocar suporte. Você falou três itens de suporte de pode repetir, por favor. Achei legal. Eh, são três funções. Coleta, essa que eu chamei de ensinar a coleta, que a gente pode achar um nome melhor, tipo instrução, talvez. E a terceira é lidar com problemas. Resolver problemas, lidar com problemas. Isso aí. O instrução é instrução para o usuário. Isso. E o resolver problema é resolver problema do usuário ou resolver problema é resolver um problema que aconteceu. Resol pode ser, sei lá, biometria tem um limite de tentativas que a pessoa pode fazer. Depois disso ela ele trava. Mas a gente tem a opção de gerar uma nova uma nova um novo pedido de biometria, por exemplo.

  
  

### 00:31:20

  

**Tatiana Nogueira:** Aí ele pode fazer de novo. Se o agente entender que é um fluxo válido, ele poderia gerar um novo link lá, sei lá, por exemplo, pro fazer a coleta da biometria. Enviar documento vencido, a qualidade da foto também não atende. Então ele é interno, né? Ele não tá, tipo, ele tá resolvendo o problema do, sei lá, o usuário já fez a ação, aí internamente ele volta com, mas aí ele tem que voltar com o cliente para corrigir. Uma tratativa com o cliente segunda chama. Vamos pegar um exemplo talvez documentoscopia para ver como é que seria esse fluxo. Só tá bom. Pois fala que vai ficar até legal para explorar um pouco do da análise, né? A gente tá com bastante de coleta também, mas é aí documento já entra. Certo, certo. Eh, já tem o nome a gente chama de verify CNH, mas vocês sabem como é que os nomes dos nossos agentes? Mas na prest número. É, a gente tem o agente dois, três. Qu Ah, você são muito chatos. Maria, como que é o nome da nossa gente desse aí? Ah, Severino. É tudo nome, ó.

  
  

### 00:32:23

  

**Tatiana Nogueira:** Só quero deixar claro aqui que qualquer coisa com no final, tipo, a gente vai bloquear que começou não is mas agora sim, eu vou espalhar essa fake news que foi tu que começou. O úo nome que eu queria foi mais. Depois disso ali eu me arrependi porque ninguém entendeu eh que a era o mensageiro grego. Renato. Se depois disso aí eu passei a ser o não, o Chadão. O Chadão assim, f\*\*\*-se, f\*\*\*-se nome. Nada de Dex, nada de ink, nada dewood, coisa do jeito. Ó, o único que eu acho fantástico é o Alf, porque o nome tá certo e quando você abre o RIDM tem o Alfimoso. Eu peguei idade aqui. Quem não assistiu era um programa com bem esquisito. Era isso aí eu não lembro, mas aí mas eu vou eu só queria assim o ponto aqui e beleza que a gente tem ajudou com muito melhor. Ah, a gente sempre tem a análise automática primeiro, tá? Então não é que eu não tô polando isso pro precoce, não posso polar isso pro, vamos fazer esse caminho, vamos pensar esse caminho todo. Tipo, então vamos lá. O cliente mandou no, vamos supor que ele não tá na tela ou tá na tela ou no WhatsApp.

  
  

### 00:33:51

  

**Tatiana Nogueira:** O cliente mandou isso aqui, mandou isso aqui ou via tela ou via salos. Sim, eu vou mandar pra nova arquitetura. Você vai mandar pra documentoscopia de craft. Isso que é a nova arquitetura. Mas então é é assim, ó. componente de de eh de análise documental de plataforma, tá, né? Então você vai mandar para lá e aí lá ele vai para trch ou para documents? Hã, eu vou mandar para trch ou para documents? Para trash. Atrica para document de Ah, tá bom. Então assim, você tá falando é que a o agente não substitui a automação, não. No de backoffice é que o de do front tá certo, mas no de backoffice primeiro passa pelos componentes que já se existe ou automáticos, tá bom? e depois vai para um agente. É, primeiro, nesse caso de documentoscopia do documento de identidade, primeiro a gente vai paraa Serasa ou paraa Certa, tá bom? Fornecedor vai analisar, ele pode dar uma aprovação. Se ele aprovou, não tem backfice, não é isso? Vai seguir. Se ele não aprovou, ele deu um GR zone. Se ele negou, ele negou, né?

  
  

### 00:34:53

  

**Tatiana Nogueira:** Se ele der um brazone que pode acontecer, aí sim entra o trabalho do agente. É, mas que assim, o agente nunca substitui a automação. Assim, a automação a gente sempre vai ter porque assim, eh, no longo prazo, independente do processo que a gente tem, né, a automação ela é determinífica e e ela sempre deveria existir, sabe? A, o, o custo da automação é sempre muito menor do que uma um agente. Sim. Qualquer em qualquer situação, o agente sempre precisa de ajuste o tempo inteiro de refinamento, saiu um modelo novo, saiu um texto novo, ou seja, eh, é um custo contínuo. A automação, nem sempre a automação é ela éística e ela funciona e ela busta com menos frequência do que o agente, tá? Então, só para a gente ver que assim, o agente não substitui automação, tá? Tá? Agora a gente vem para complementar a automação. Tá bom. Mas eu fiquei em dúvida do fluxo, tipo, no seg. Então, beleza, vamos fluxo completo. Vamos lá. A tela ou sales pegou o documento, eh, passamos para trust. Aí, trust replic documents.

  
  

### 00:36:00

  

**Tatiana Nogueira:** Isso é uma perninha. Aí, Trust vai mandar pra automação, vai mandar pros fortecedores externos, certo? Aí deu grone. Se for aprovado, vai devolver para sales que foi aprovado paraa arquitetura para sales. E se foi recusado? recusado, mas se for grisone, ele vai para backoffice. Isso. Que que backoffice faz aí? Backoffice, né? Vai pegar o o documento lá de docum, no caso doia, né? Vai pegar ali o documento, vai pegar o vai pegar o resultado de Serasa, né? vai pegar outras políticas que talvez executaram e falharam o processo e e ele vai tomar uma decisão por conta própria se ele deveria ou não aprovar documento. É o que acontece hoje. Então, se ele quiser fazer uma um novo ser para comentar, complementar data ou se ele quiser fazer uma análise de fraude ou outras coisas, é, eh, o agente ele vai ele vai trabalhar em cima dos dados que ele já foram comentados. Como uma segunda instância do da automação, sim. Só que a questão é que a a o agente ele ele não é determinístico, né? Então, eh eh ele pode inferir algumas coisas com base em percentar de padrões, coisas assim, que eu as automações elas são útimas precisas.

  
  

### 00:37:12

  

**Tatiana Nogueira:** É, mas aí a gente vai mandar pra gente, se a gente não conseguir resolver, aí ele manda pro humano, aí ele vai pro humano, aí o humano vai ter que abrir a semigência. E a gente fala que o automação não é uma determinística, mas até um certo ponto, porque talvez o fornecedor use as mesmas soluções. É isso que tá me suando estranho assim. A a proposta que isso a automação é não automação é crítica, né? Isso porque o fornecedor vai dar três resultados: aprovado, reprovado, GR. E a gente também com o o agente faz a mesma coisa. Aprovado, reprovado a GR zone. On. Eu acho que no momento a gente tá fazendo usando o fornecedor, mas a provocação do Ricardo é se a gente consegue ficar tão bom quando o fornecedor para não precisar ou só usar o fornecedor para calibragens barra balanceamento de cargas que aí acho que e resumo tem um overlap, mas é porque a gente ainda tá aprendendo como fazer e aí no futuro vai ser uma coisa só. Tá bom. Tá bom. Eh, aí, eh, biometria também tem não. Biometria tem que fazer biometri que acho que é no máximo repetir, né?

  
  

### 00:38:21

  

**Tatiana Nogueira:** Então aqui na se der problema em biometria, aí vai ter o assistente aqui, o agente, né, para ajudar ele. Mas hoje a gente usa mais biometria para recusar no final, tipo, eh, no pro decisor de depois que se analisa a CNH, renda, residência e vistoria. Aí biometria é um complemento extra pro pesquisor, mas não que precisa de um agente de biometria. E aí tem um ponto importante que a gente já tem eh batido alguns papos de pessoal de risco, do que que eu posso falar pro cliente, que não pode, que isso é importante a gente adinhar, tá? Biometria tem um problema de garantidor. Quando tem garantidor na jogada, acho que tem que fazer biometri dois, aí vocês vão lidar com isso lá no final. Biometria. Isso. Eh, até o ponto de pergunta também, né? Entoscopia, biometria, todos eles acho, não, todos não, né? Toposcopia e biometria, a gente tem que pegar do garantidor, talvez residência. Eh, o agente convencimento ele ele ele sabe já tirar alguma dúvida de quando tem garantidor, alguma coisa do tipo. A gente não tá lidando com esse tipo de eligente, tá?

  
  

### 00:39:29

  

**Tatiana Nogueira:** É, mas é que a gente tinha combinado que a gente ia mandar todos manual dacial, a gente não ia fazer o processo automatizado para enviar eh micopia as caixas do contrato, né? A gente ia colocar realmente uma pessoa para transferir transferir realmente pro comercial. Mas por enquanto ou nunca por enquanto, para pro rollout pro rollout completo da da estea, a gente não precisaria se preocupar com automatizar o garoto nesse momento, dado a volume aqui abaixo, né? É, dá 5 a 3%. Eh, quase 5%, né? Dos pagos, né? É, dos aprovados é tipo 30%. Os aprovados é, mas aí é dentro dos pagos da volum que a gente tem. Aí a gente vai delegar, começar nesse momento e colocar em coisas que a gente realmente tem mais clareza de automação. Perfeito. Que hoje tava um pouco confuso. Como é que a gente coloca uma uma jornada do cliente e aí é uma jornada do garantidor? Sabe? Será que eu tirei que mandar um um novo link da jornada pro Garantidor, né? eh para ele fazer OTP, porque assim, eu tenho que fazer o OTP desse cliente, pedir documentoscopia, pedirometria, eh, assinaturas de contrato, né, confirmar outros dados e valores, porque precisa saber o que que ele tá confirmando dado composta.

  
  

### 00:40:51

  

**Tatiana Nogueira:** Sim. Então parece que a gente tá duplicando a jornada inteira para garantidedor que não tá muito claro o off serviço desse processo. Talvez precisa um pouco mais de gente dar uma acelerada que tá acabando o tempo. Então é renda residência do historia tem, né? Tem nomes fixos não. Todo meu carrinho da residência e vitoria. Tá bom. Mas a gente tá seguindo o padrão da Auréliia, fazendo os nomes influenciar as documentações. Posso, eu sei que, tipo, é o padrão de engenharia, posso trazer uma uma coisa interessante? Acho que a Isa vai ter algum exemplo. Tem tem coisas de sistema, tipo, por exemplo, o IT é um nome, um jargão que todos usamos aqui, né? E aí e o mercado também e o mercado também. E aí a gente colocou isso na ou o cliente ele recebe retornos de API, tipo IK igual true e a porcaria do agente vaza isso pro cliente. Então então quando o nome não tá de um jeito bom do cliente entender, o agente transfere essa esse nome ruim para frente. E aí a gente mudou tudo que é IK no nosso agente agora é financiamento. Uhum. que é o nome que o cliente fala com todos esses retornos de API vindo com nomes em inglês, status bending, a gente tá tendo problemas do gente falar esses nomes.

  
  

### 00:42:09

  

**Tatiana Nogueira:** Eh, como vocês sentem para mudar tudo isso para português e numa linguagem? Ou a gente deveria ter as proxis aqui dentro? Você tem que ter a proxi, a proxy aqui dentro. Tá fazendo a prox? Tem uma página. A gente tá fazendo trox para isso, para ele não, a gente esse problema, para ele não passar o resultado final, porque a gente tanto tá pegando o depo quanto o resor dele e aí fazendo esses a gente consegue fazer isso? É, e até porque, né, a nomenclatura em português ela muda com o tempo, né? Hoje você chama de financiamento, né? Você falou, né? Aham. E daqui a se meses você descobre que financiamento não é uma boa palavra. Aí você quer mudar não. Aí você um monte de coisa no código e já não palavra é crédito, né? A melhor palavra. É assim, a gente já mudou a inúmera palavra, né? Crédito, não. Financiamento é o jargão de, tipo, quando o carro da pessoa tá alienado, tipo, tá financiado, né? É como se conhece. Mas tá bom, a gente faz um faz um dep.

  
  

### 00:43:10

  

**Tatiana Nogueira:** Eh, e aí acho que todos esses agentes a eh executar a tarefa mesmo ali de eh validar a renda, de validar residência e assim por diante. Pix precisa a gente faz uma validação da conta daquele centavo, não é? Que é o time de formalizão faz, né, hoje, mas isso eu acho que é uma automação, né? Você envia a Mas continua igual, tá bom? E e não eu não sei se tá representado aí, né? Por trás a gente deveria ter tipo um, a gente tá tendo um consolidador que é o criso final e gera esse relatório que é no resumo é para fins de auditoria explicar como que foi o a tomada de decisão dos agentes etc. Isso para regulamentação, ele funciona com a política de contrato gente, política de formalização ali. É porque é exatamente isso que eu queria comentar porque depois do Pix, antes do resumo, a gente tem meio que aquela checagem final para o trabalho de formalização, que é a política de contratos, formalização. Vocês estão ter a gente para isso. Ele entra bem ali no meio, consolida também os débitos, garante que vai nem aqui não, mas ele só consolida ou ele dá uma decisão. Ele dá uma decisão. Ah, legal.

  
  

### 00:44:28

  

**Tatiana Nogueira:** Faz uma ponderação de todos. Aí a principal provocação é: "Putz, a documento de residência mandou, tá com a confiança baixa e etc, mas todos outros critérios do cliente e da garantia são bons. Mesmo assim eu poderia tomar decisão de aprovar, por exemplo, para não precisar fazer um refluxo com ele. E aí tentar reduzir essa e assinatura tem alguma coisa? né? O cliente tem que fazer, não tem um envio de link de assentura, mas é automático, né? Isso. A gente tá cadência automática que vira, mas se pedir tem um trocar um é mandar umaaria para assistente, né? Não, acho que nem precisa de um né? Se você viu que não assinou, você poderia mandar o Mas é, eu acho que Mas daí acho que é régua de comunicação, não é? A gente e o contrato é que tá contrato. Ah, então tá. Acho que teria porque Mas hoje o contrato já é padrão e é tudo não precisa, né? Tem só em R tem especiais especiais. É, mas tem um de contrato? Não, acho que é automático, né? Mas o usuário tem dúvida sobre o contrato aí? É o assistente aqui de assinatura.

  
  

### 00:45:44

  

**Tatiana Nogueira:** Eu assinatura barra cont dois, né? Acho que é legal. Ó, Dani vai um aqui. Tá bastante. Tá bom. Acho que de jornada é isso. Mapeamos eh desculpa rápida. Eh, a jornada do cliente, originação, ela meio que acaba aqui. Uhum. Mas tem um pedacinho que vem depois, que eu não sei se o cliente tem dúvida, se tem algum enrosco. Desembolso, que é o desembolso, que é um momento crític pro cliente. Tende a ser rápido, mas eu não sei se tem dúvida, se tem pensando que não tem um ser humano aqui acompanhando ele tem hoje. Ele quer saber quanto tempo chega desençoa aqui. Acho que vou colocar na RAM, né? Não sei se ele aza e porque daí a huber o contexto para todo mundo, vai ser eh lá o cliente vai ter o status, né, das etapas que ele tem para fazer e o que que ele fez, não fez, mas também vai ser o lugar que ele vai saber se tem que resolver algum refluxo, então lá que vai direcionar ele de repente de volta para algum componente. Eh, e aí como que ele pode cair nisso?

  
  

### 00:46:54

  

**Tatiana Nogueira:** régla de comunicação. Então, ele abandonou a experiência, eh, ele vai receber uma régua de comunicação que joga ele para hubi ele vai saber, opa, tá faltando eu fazer a vistoria. E aí ele, o A vai clicar e ser direcionado paraa vistoria. Ou se ele fizer tudo no final, eh, se ele fizer tudo, cai na hub, não lembro o que que define, se ele terminar tudo e conta ponto, ele cai na hub também com tudo concluído ali. E aí, sei lá, daqui uma semana não, daqui um dia, dois dias deu algum problema na formalização aqui num agente, como supor, eh, na personalizar, ó, eh, esse comprovante de residente a gente não aceita, manda outro aí vai dar aqui na hubionado para refazer. pensando em agentes aqui, eu coloquei o agente de desembolso ali que ele pode ter a dúvida, mas eu não sei se teriam outros agentes pensando em backs agente estud de début, porque de acordo com cada estado tem alguns critérios que o débito precisa obrigatoriamente estar mesmo ele não sendo vencido, sabe? Sim vencidos do tipo. De que garantidor tem coisa? Ainda não será será que a gente tem algum de coffice para coisa? Eu não sei nem como a gente resolve hoje.

  
  

### 00:48:13

  

**Tatiana Nogueira:** Por exemplo, o F divergente a UEF da garantia é diferente da UF do veículo. Ah, tem essas regras. A gente tem antes do decisor, tem um que a gente chama de inteligência. Vocês tratam tratam como decisor, mas não tem alguma coisa que precisa ser feita e caso a decisão seja Sim. Aí, de acordo com o tipo de saída, você pode ter que precisar pro usuário ou então flexibilizar de Eu acho que tem que ter de quê o para eh paraação do boleto? Eu preciso dar um tá e garantidor eh a gente vai e também teria como garantidorizar entender aí as mesmas coisas, né? O que se de quando com os documentos se cobrar dele, o perfil, sim, coisa do tipo. Boa. Eh, e aí voltando porque a gente tava falando da hub, será que precisa ter algum agente ali na hub? Eu pensei em alguma coisa de refluxo, porque daí como é que faz essa parte de refluxo com agentes? Porque o orquestrador vai identificar ali que tem que refazer a etapa. Ah, mas a etapa que ele refizer vai chamar de novo os agentes dela. É. Como é que vai ser a parte de refuto que você jogo de como a gente vai dar visibilidade pro agente da etapa que cliente tem disponível, tudo que é o que tá no orquestrador.

  
  

### 00:49:39

  

**Tatiana Nogueira:** Eu imagino que vai ter tipo uma tarefa pend em aberto, sei lá, ah, vai ter o refluxo da biometria, por exemplo. Eh, a gente vai reabrir uma tarefa de biometria no orquestrador. Então, na experiência ele vai ver. Eu imagino que o agente vai ter que interpretar isso também. E aí a gente tem um agente de repente, não é? Porque do nosso lado a gente tem um agente orquestrador também, ele só vai chamar de novo os agentes específicos que precisa. Vai fazer essa leitura. Ele faz essa leitura, entende o que que mudou, etc. Isso. Acho que a mesma coisa e pega o contexto, sabe, histórico. Ah, esse cliente já tá vindo aqui pela quinta vez, aí tem trabalhar no outro. Os agentes ali de seos também acho que é importante eles terem essa inteligência no arpciador de entender que é um cliente que tá voltando já tem. Não, não, ainda não. Eh, talvez vai ambiente ali com o pessoal de backoffice que eles já estão criando isso, porque é interessante. E eu lembro do comercial falar isso que o cliente às vezes faz vem 500 vezes e a gente nem sabe quantas vezes o comercial não sabe nem quantas vezes ele veio.

  
  

### 00:50:39

  

**Tatiana Nogueira:** Não tem esse histórico, sabe, de conversar diferente com o cliente. Isso é legal. ponto da memória que a gente tá bom. Eh, eu só precisava colocar em algum lugar aqui. Tem aquela questão que depois que o que o usuário recebe dinheiro e recebe dinheiro, ele recebe aquela mensagem dizendo que ele precisa atualizar o Dut. Sim, sabe, sabe? Eh, é uma mensagem assim que vem, ele precisa atualizar a documentação do carro. É, não sei se isso seria. É, a gente sobe o gravam, depois sobe o gravame, tem que atualizar o D. Você vê aqui também, então não, acho que é de seos. É de se só escreve onarding aí, Tati. Boa, boa. Tem que falar umas coisas pro cliente. E agora você vai ser atendido pelo time de portfóli. Perfeito. Nossos canais são esses aqui. Eu que pega web e tudo mais porque tem web, né? É tipo lá, né? É crossel. Não, tu passa deixa lá já. É que hoje o que acontece hoje eles recebem essa mensagem responde depois oção dos débitos. É, não, porque é só para analisar quais débitos.

  
  

### 00:52:03

  

**Tatiana Nogueira:** Temm a gente aí a gente viu que não precisava. É só uma automação mesmo, mas é importante ela estar só eh tem o agente que analisa os débitos e os documentos, os boletes, caso eles também tenham um quitado por conta própria, mas tem o a automação que quita direto com Zapay pro time de formalização não precisar entrar. É, coloca só para não esquecer a É ou integração. Essa até foge um pouquinho do nosso controle, tá T? Porque esse esse tipo de formalização é de formalização de BSP, eh, não é o formalização da BU, tá? Isso. Orquestrador. A gente já tá fazendo para alto fim para replicar para a legal. Eu eles deixaram a gente mesmo sendo da manha deles, a gente fez p\*\*\*\*. Eu não sei que nome a gente põe mas tem o nosso orquestrador, tem o defes. Acho que isso é importante também deixar registrado né? É. Éizador componentes, né? plataforma, tá bom? Tá bom. Beleza. Acho que é isso, gente. E aí, eh, deixa eu ver que era oração.

  
  

### 00:53:40

  

**Tatiana Nogueira:** Falta um minuto. Eu vou tirar uma foto que eu posso mandar para vocês. E aí acho que é cada time aqui se organizar, fazer um planejamento de quando entra cada um, porque tem muita coisa e a gente pode ir priorizando ali. A ideia é que Q3 a gente já consiga ter alguns agentes entrando na nova experiência. É, eu acho que agora tem um outro papo que é técnico. Sim, vamos puxar eh pra gente ver como que a gente de fato faz essa integração. Vou tirar a folha. E aí talvez o lado que a gente precisa definir aqui é por qual a gente começa. Se a gente tentar abraçar tudo de uma vez, talvez a gente fique maluco e não tira daqui. T tirar da tela inteira. Ah, você vai tirar pro seu celular. Ah, pode ser o seu. Tira da por gentileza. É nada. Não tem nem espaço no negócio. Dá para pegar a coisa? Dá. Só tem um pouco de reflex. Ah, ficou muito. Pode deixar. Pode deixar. Consegui tirar aí. Quer tirar uma com aí também? Vai. Valeu.

  
  

### 00:54:53

  

**Tatiana Nogueira:** É isso, gente. Obrigada aí. Acho que foi legal. Papo são duas perguntas. Como vocês estão pensando em lidar com essa questão dos returnings e n leads? A fetura, ela ela ainda tá a citada por lead, né? Ou seja, você não sabe que o lead veio antes, vocês não estão entrando nesse problema. É, a gente tá talentando com um cliente que tá tendo o primeiro contato com Creditas, né? Mas o return a gente ainda vai discutir um pouco melhor. Mas provavelmente o que vai ser é se ele entrar ele vai ser um first flow como se fosse uma jornada piloto e se ele entrar num período que ele foi descartado faz pouco tempo e não foi por uma questão de risco, eh, ó lá por desengajamento, ele talvez não tá de onde ele parou, tá? Aí o orquestrador de vocês vão fazer esse entendimento. Exato. Aí vem que revive o lead, ele volta parou. Mas essa é a minha leitura, tá? Tem que combinar produto design que realmente a galera enxerga igual é com a situação. Um pré ali que vocês não estão lidando ainda. E eu acho que é uma boa não lidar porque o buraco é mais embaixo, tem que estudar e de fazer. Eh, com a situação de uma proposta muda o carro do cliente ou muda a renda do cliente, vocês conseguem lidar com isso? Ainda não, mas tá no plano é tá no plano porque entra como refluxo, né? Então a qualquer momento ele quis trocar qualquer coisa aqui, ele vai poder tá. é que hoje o carro é uma das entidades da application em que é imotável. Aí a gente vai ter que vai ter que suporte é isso.

  
  

### A transcrição foi encerrada após 00:56:50

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr