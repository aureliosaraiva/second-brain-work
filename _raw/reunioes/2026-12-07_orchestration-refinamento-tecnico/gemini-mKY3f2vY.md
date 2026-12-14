# **ð Observações**  

 dez. 7, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leonardo Willers Alves Pinto](mailto:leonardo.willers@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjEyMDdUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?usp=drive_web&tab=t.cszc0v3q4h8t) 

  
  

### **Resumo**

Reunião de alinhamento técnico tratou do consumo de tokens e prioridades de escopo e soluções de crédito  
  
**Consumo e Escopo B2B**  
O consumo de tokens no Harness atingiu 100% do limite rapidamente. O tema B2B foi solucionado de forma rápida pelo time externo.  
  
**Prioridades e Restrições Técnicas**  
A edição de placa foi secundarizada para focar em rendas e B2B. A equipe debateu limitações nas APIs para identificar contratos ativos.  
  
**Automação e Limites de Crédito**  
A análise de residência foi automatizada com uso de inteligência artificial. A regra de limites de crédito foi posicionada na seção de proposal.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Priorização do fluxo do garantidor** A equipe debateu o foco no fluxo do garantidor como próximo passo, mantendo a definição pendente de confirmação com a stakeholder Tati.

  

## **Alinhada**

  - **Postergação da funcionalidade de edição de placa** A equipe alinhou a postergação da entrega de edição de placa para priorizar frentes como B2B, renda e sniper.
  - **Grayzone de crédito na step de limiters** A equipe alinhou a implementação da regra de grayzone para tíquetes altos diretamente na step de limiters.
  - **Execução contínua da verificação de débitos** A equipe alinhou que a solução de curto prazo para a verificação de débitos será executá-la sempre para todos os casos.
  - **Posicionamento da regra de limites de crédito** Ficou estabelecido que a regra de limites de crédito residirá no componente de proposta.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Validar prioridade: Confirmar com Tati a prioridade da troca de placa de garantia em relação ao foco no garantidor.
  - \[O grupo\] Implementar trava: Implementar a trava para troca de garantia visando viabilizar o aumento do percentual de leads processados.
  - \[O grupo\] Tratar dados: Desenvolver tratamento para os 3 por cento de leads que não preenchem o endereço completo na esteira.
  - \[Renan Santos\] Revisar processo: Revisar o processo de descarte na Lap para garantir a entrega da funcionalidade de fall.
  - \[O grupo\] Executar spike: Realizar uma análise técnica inicial sobre a zona cinzenta de crédito para leads de ticket alto.
  - \[Mateus Alcova\] Implementar trava de segurança: Implementar trava de segurança no fluxo da Long Products para que, caso a análise automática aprove um cadastro com endereço incompleto, o sistema rejeite a operação e a direcione para a mesa de análise humana.
  - \[Vinicius Rodrigues\] Definir arquitetura de crédito: Realizar uma spike técnica para definir a arquitetura e a regra de decisão (grison) de crédito para casos de ticket alto, avaliando se a lógica deve residir no step de credit limiters ou no proposal plan.
  - \[Renan Santos\] Confirmar alçada comercial: Confirmar com o time comercial o valor exato do teto (alçada) que definirá quando uma análise deve ser direcionada para a mesa manual (grayzone).

  
  

### **Detalhes**

**Consumo Elevado de Tokens no Harness**: Leonardo e Vinicius discutem que o consumo de tokens no Harness aumentou expressivamente nas últimas semanas, atingindo 100% do limite em poucos dias ([00:04:14](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.i7ppdp8uice6)). Vinicius aponta a dificuldade de compilar dados numéricos detalhados para reportar ao time construtor do Harness devido à ausência presencial dos responsáveis ([00:05:09](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.26n1o9iztv2o)).

-----

**Resolução Externa do Escopo B2B**: Renan relata surpresa com o fato de o tema B2B ter sido solucionado diretamente pelo time externo de motores de forma rápida, após ser tratado anteriormente como uma demanda complexa ([00:13:16](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.f5f7py663t33)). A análise evidenciou que 97% dos parceiros enviavam o endereço completo, mas 100% desses dados ficavam retidos no B2B sem prosseguir na esteira, exigindo novo preenchimento manual ([00:14:06](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.fk6nwxh4b2ny)).

-----

**Priorização da Edição de Placa e Gestão de DLQ**: A edição de placa foi temporariamente secundarizada para direcionar o foco para rendas, B2B e mitigação de alertas e leads perdidos em DLQ ([00:15:08](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.z6c3drdx62z2)). A equipe discute a complexidade de gerenciar trocas de placa para veículos associados a operações ativas ou Top-up (\`top\`) nas esteiras antiga e nova ([00:16:08](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.1o08thh1wog4)).

-----

**Avaliação de Travas para Garantidores e Troca de Garantia**: A demanda por troca de garantia na esteira nova é considerada baixa pela equipe em comparação à antiga, mas aponta-se a necessidade de implementar travas de segurança por meio de consultas de placa e CPF (mapeando V0 e V1 no LAP e Service) para evitar conflitos com operações ativas ([00:18:50](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.4romno12i9uy)) ([00:21:48](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.7as83bd7w09y)). Renan alinha com a Tati priorizar a jornada do garantidor e suspender temporariamente a edição de placa ([00:26:17](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.4uzed3jsmols)).

-----

**Nomenclaturas de Reestruturação e Tipos de Repetição**: Renan esclarece as nomenclaturas da esteira antiga para repetição (tratada como reestruturação na esteira nova), especificando que as subcategorias englobam Upsell, Cross-sell, Top-up e Volta Comigo (referente a contratos quitados equivalentes ao Top-up) ([00:24:48](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.qslyaw1op2st)). Gustavo e Renan alinham os termos para evitar divergências com o time do NL ([00:25:27](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.jriie1obtryx)).

-----

**Alinhamento do Cronograma e Backlog de Prioridades**: Renan apresenta a planilha de prioridades, posicionando o B2B e o Fall (reestruturação da LAP para tratamento de motivos de descarte) como topo da lista (top 1 e top 1.2), seguidos pela renda comercial, jornada do garantidor e greyzone de crédito para tickets altos ([00:27:00](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.80etnyiugtw9)).

-----

**Desafios nas Consultas de Repetição e Ativos por CPF**: A equipe debate as limitações técnicas para identificar contratos ativos de repetição por placa ou CPF na API de Loans e Service, destacando a ausência de rotas diretas que cruzem ativos com os CPFs de solicitantes e garantidores ([00:30:23](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.r8hswb1h0qwx)).

-----

**Pendências de Crédito para Motoristas de Aplicativo**: Discute-se o fluxo aplicável a motoristas de aplicativo (com renda instável ou presumida isenta) que declaram a profissão tardiamente nos dados adicionais, exigindo pendências direcionadas para que a equipe de crédito realize o ajuste dos limites de LTV ([00:33:53](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.hom0dp3kf02o)).

-----

**Automação da Análise de Residência no Backoffice**: Renan e Mateus detalham a automação da análise de comprovante de residência pelo backoffice, onde o sistema realiza um escalonamento com IA em vez de enviar diretamente ao Service Grid, possibilitando a complementação automática de endereços incompletos ([00:37:31](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.36tfxzuox52l)). Mateus propõe adicionar uma trava de segurança no \`non products\` para rejeitar e reenviar à mesa caso o endereço permaneça incompleto após a validação da IA ([00:39:32](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.etf3rjcy107z)).

-----

**Micro-orquestração de Tarefas de Backoffice**: Renan detalha o funcionamento das micro-orquestrações na aplicação de backoffice, onde entidades de análise são criadas, a IA é acionada e o status de aprovação ou reprovação é aplicado com base no retorno do agente automatizado ([00:42:11](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.gj9741ndb5lo)).

-----

**Abordagem Arquitetural para Greyzone de Crédito de Ticket Alto**: A equipe avalia opções para implementar o greyzone de crédito em propostas de ticket alto utilizando o valor máximo retornado pelo Pricing ([00:45:19](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.gpgwosij13j9)) ([00:47:22](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.89bs1yjjp6nr)). A utilização da etapa de \`credit limiters\` (\`crediters\`) é avaliada para simular propostas máximas e direcionar para o greyzone ou para a mesa caso o teto seja ultrapassado ([00:48:23](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.su7rwxi4frs6)) ([00:53:53](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.p24m57s9xqm7)).

-----

**Limitações da API de Pricing e Consenso Técnico**: Vinicius aponta que a API de Pricing retorna exclusivamente ofertas válidas que respeitam todos os limitadores, impossibilitando filtrar quais limitadores específicos (como LTV ou CR) foram violados em propostas inválidas ([00:50:13](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.49rp1bcnmri4)) ([00:52:11](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.oqwrs079x6y0)). A equipe conclui que a implementação da regra de verificação de teto máximo na etapa de \`credit limiters\` é viável para direcionar casos específicos ao fluxo de mesa ou greyzone ([00:53:53](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.p24m57s9xqm7)) ([00:58:03](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.mff55t7mzm3d)).

-----

**Dependência de Dados e Execução de Débitos**: Vinicius Rodrigues, Renan Santos, e Gustavo Bertolino discutiram a dependência sequencial entre a coleta de dívidas e a análise de comprometimento de renda e valor máximo liberado. Vinicius Rodrigues explicou que os débitos coletados na etapa de bastitos influenciam o comprometimento de renda, afetando diretamente o limite liberado. Renan Santos questionou a ordem e a necessidade de inverter os processos, ao que Vinicius Rodrigues esclareceu que o passo de débitos bassem é necessário especificamente quando a análise cai para a mesa GRON, visto que a política não expõe diretamente os dados necessários para essa verificação manual ([00:59:04](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.bpmanz654jxb)).

-----

**Solução de Curto Prazo para a Execução de Débitos**: Renan Santos propôs como solução de curto prazo executar o processo de débitos sempre para todos os casos, utilizando o sistema Alexandria como parte da spike em andamento. Vinicius Rodrigues concordou com a abordagem de abranger todo o público, e os participantes encerraram a discussão principal devido ao término do horário da sala, orientando o envio de dúvidas adicionais pelo canal assin ([01:00:14](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.16wg0b46i4jk)).

-----

**Posicionamento da Regra de Limites de Crédito**: Mateus Alcova consultou Vinicius Rodrigues logo após o encerramento principal para confirmar se a regra do step de credit limits ficaria em Long Products. Vinicius Rodrigues esclareceu que a regra deve ficar em proposal, confirmando que tudo o que envolve preço e elementos limitadores da proposta pertence a essa seção. Mateus Alcova validou o posicionamento, concluindo a verificação técnica com Vinicius Rodrigues, Gustavo Bertolino, Renan Santos e Mateus Alcova ([01:00:14](https://docs.google.com/document/d/1HwFGhvRO2TfeV958KC5qBn6H-CFgV_0eOXimKY3f2vY/edit?ouid=108913238464406425154#heading=h.16wg0b46i4jk)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=hHH-hGpBdWmKeZRK4PL1DxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 7, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:00:15**

  

**Erika Miwa Takahama:** Boa tarde,

**Vinicius Rodrigues:** E É, boa tarde.

**Leonardo Willers Alves Pinto:** E aí, gente?

**Erika Miwa Takahama:** E aí, boa tarde. Tudo bom?

**Leonardo Willers Alves Pinto:** Boa tarde.

**Vinicius Rodrigues:** Boa tarde.

**Leonardo Willers Alves Pinto:** Bom, ô, você, ô, Vini, até se a sua a câmera do seu seu Dell é melhor que a do meu Mac. Eu não sei porquê.

**Vinicius Rodrigues:** A sua tá embaçada. Tá bem embaçada,

**Leonardo Willers Alves Pinto:** É, então eu não sei,

**Vinicius Rodrigues:** né?

**Leonardo Willers Alves Pinto:** tipo, parece que a última pessoa que teve esse computador colocou alguma coisa na câmera. E, man, eu já tentei limpar com tudo que você possa imaginar, aqueles spray de lente de óculos que eu tenho aqui. Vixe, nada.

**Vinicius Rodrigues:** É, geralmente quem dá dá para saber quem tem Mac só pela qualidade da câmera, né? Dá para ver tudo.

**Leonardo Willers Alves Pinto:** A minha foi oi.

**Vinicius Rodrigues:** Tem que comprar uma webcam à parte, então.

**Leonardo Willers Alves Pinto:** Não vai ficar, vai ficar esse craquelado mesmo. Vocês vão me ver em quadradinho.

  
  

### **00:02:22**

  

**Erika Miwa Takahama:** Mas você trocou recentemente o computador, não tem como se trocar,

**Leonardo Willers Alves Pinto:** Ah,

**Erika Miwa Takahama:** pedir para

**Leonardo Willers Alves Pinto:** não, já faz um ano. um ano e 4 meses.

**Erika Miwa Takahama:** pede para tocar o seu computador.

**Leonardo Willers Alves Pinto:** Meu Deus, mas só de pensar em configurar esse computador tudo de novo.

**Erika Miwa Takahama:** É verdade, tem isso. Tem que sobreviver com a câmera pielada.

**Leonardo Willers Alves Pinto:** É, Alvin, deu certo lá. Parece que parece que já rodou já a

**Vinicius Rodrigues:** Oi.

**Leonardo Willers Alves Pinto:** tesquec já.

**Vinicius Rodrigues:** Ah, legal. É bem de boa.

**Leonardo Willers Alves Pinto:** Acho que o pior vai ser para testar mesmo.

**Vinicius Rodrigues:** Nada. É, é bem entrar naquele link lá do que eu te passei, cara, não tem erro não. Ah, aí tem só detalhe de manipular step na mão, né? Porque você tem que eh levar para análise.

**Leonardo Willers Alves Pinto:** mandar pra mesa.

**Vinicius Rodrigues:** Isso.

**Leonardo Willers Alves Pinto:** Que bom que meu Cláudio vai resetar hoje que já tá em 100% já.

  
  

### **00:04:14**

  

**Leonardo Willers Alves Pinto:** Só tem os agora de tarde. Só acabou. Acabou. Você

**Vinicius Rodrigues:** Tem que abrir chamada para pedir a versão, fazer um Não tenho.

**Leonardo Willers Alves Pinto:** tem?

**Vinicius Rodrigues:** Algumas pessoas do time tem o Marcelinho, por exemplo, abriu e conseguiu.

**Leonardo Willers Alves Pinto:** Então não é aquele negó depois se quiser a gente troca uma ideia, mas eu não sei o que que eu uso harness para mim. O harness torra meus toos.

**Vinicius Rodrigues:** Ah, mas é, a gente tava tendo essa discussão mesmo, cara, de que o Harnes tá tá patinando em algum lugar e e tá levando os token junto, sabe?

**Leonardo Willers Alves Pinto:** É, eu comecei a perceber deuns, sei lá, deuns 20 dias para cá agora que antes eu não chegava a bater

**Vinicius Rodrigues:** Bom, ponto.

**Leonardo Willers Alves Pinto:** o 100% na semana, chegava nuns 80,

**Vinicius Rodrigues:** Uhum.

**Leonardo Willers Alves Pinto:** uns 70. Agora eu tô batendo, tipo, dá três, qu dias, dependendo do que eu peguei, eu já acabo com meus topos.

**Vinicius Rodrigues:** Pode crer.

  
  

### **00:05:09**

  

**Vinicius Rodrigues:** É, a gente tá discutindo isso, cara. Tá bem, tá bem zoado, talvez. Acho que acho que a gente o o chato é é que para levar isso para pro time lá da que construiu o Harness, né? Tipo, pô, tem que levar números, detalhes. Aí acho que eu não consegui fazer esse compilado ainda de informações.

**Leonardo Willers Alves Pinto:** É, é o porquê, né, que tá, a gente não consegue

**Vinicius Rodrigues:** É, é. A galera sumiu.

**Leonardo Willers Alves Pinto:** O pessoal tá no presal do presencial é difícil, né?

**Erika Miwa Takahama:** Marcelinho e Renan acabaram de entrar numa sala. Fala,

**Vinicius Rodrigues:** Ah,

**Erika Miwa Takahama:** talvez eles vão entrar agora.

**Vinicius Rodrigues:** sei. Sala 23,

**Erika Miwa Takahama:** Tá lá 24, mas eu acho que 23 tava com gente.

**Vinicius Rodrigues:** 24.

**Erika Miwa Takahama:** Não sei,

**Vinicius Rodrigues:** Ah,

**Erika Miwa Takahama:** não sei.

**Vinicius Rodrigues:** imperson e suas

**Erika Miwa Takahama:** Eh, a dança das salas.

**Vinicius Rodrigues:** Sim. Você é de São Paulo, Érica?

**Erika Miwa Takahama:** Eu sou.

**Vinicius Rodrigues:** Ah, legal.

**Erika Miwa Takahama:** Não sei se isso é bom ou ruim, né?

  
  

### **00:06:26**

  

**Leonardo Willers Alves Pinto:** M. Infelizmente,

**Erika Miwa Takahama:** Mas é,

**Leonardo Willers Alves Pinto:** né?

**Vinicius Rodrigues:** Para ir pro impresso é uma coisa boa, né?

**Erika Miwa Takahama:** não sei, viu? Porque uma hora e pouco de de transporte para chegar até aqui.

**Vinicius Rodrigues:** Ah, é só que é todo dia,

**Erika Miwa Takahama:** Então é,

**Vinicius Rodrigues:** né? Né?

**Erika Miwa Takahama:** então aqui a nossa aqui o objetivo

**Renan Santos:** aqui já

**Vinicius Rodrigues:** Eu gastava 1 hora meia saindo de Minas para São Paulo.

**Renan Santos:** fechando a nota

**Leonardo Willers Alves Pinto:** Tá vendo?

**Vinicius Rodrigues:** É, 6:30 eu 6 horas pegava o Não, mentira, falei 2 horas.

**Erika Miwa Takahama:** a

**Vinicius Rodrigues:** 6 horas o avião decolava.

**Renan Santos:** Minecraft.

**Vinicius Rodrigues:** Eh, 8 horas eu já tava de frente ao prédio da da Creditas.

**Erika Miwa Takahama:** negociar e aí você fica aqui do lado, né? Provavelmente quando fica hospedado aqui perto,

**Vinicius Rodrigues:** Isso. Exato.

**Erika Miwa Takahama:** aí é tipo, sei lá, 15 minutos até o prédio. Eu 1 hora meia, 1 hora e pouco, todos os dias.

  
  

### **00:07:08**

  

**Vinicius Rodrigues:** É isso é chato.

**Renan Santos:** Ja.

**Leonardo Willers Alves Pinto:** É, quando eu vou para acredito também 1 hora, 1 hora e meia. É que depende. São Paulo é tão chover um pouquinho mais para São Paulo inteiro. Aí já não é mais 1 hora e meia, é um pouquinho mais.

**Erika Miwa Takahama:** É esse.

**Vinicius Rodrigues:** Uhum.

**Erika Miwa Takahama:** Mas pelo menos abriu aquela linha nova,

**Renan Santos:** A gente tava na 23.

**Erika Miwa Takahama:** a ouro e aí ela tem me ajudado,

**Renan Santos:** Olha, é a gente para cá para maçã.

**Erika Miwa Takahama:** diminuir meu tempo assim.

**Renan Santos:** Ah, tá. Eu vi maçã. Eu olhei,

**Leonardo Willers Alves Pinto:** É o monotrilha,

**Renan Santos:** eu falei passando aqui Eu

**Leonardo Willers Alves Pinto:** né?

**Erika Miwa Takahama:** É exato. Tá, tá novinho agora. Ué,

**Vinicius Rodrigues:** Ah,

**Erika Miwa Takahama:** Renan, acabou de passar aqui atrás. que era ele entrando na sala. Ah,

**Leonardo Willers Alves Pinto:** É,

**Erika Miwa Takahama:** o computador dele tá lá.

  
  

### **00:07:44**

  

**Leonardo Willers Alves Pinto:** ele tá computador dele tá lá.

**Renan Santos:** acho que eu não tenho microfone É, eu com com esse esquema de merged ali eu já nem nem tento mais, cara. Uma sala tem que botar um cabo a mais, na outra fica piscando. Que que tá vendo? Será que minha outra rede aqui? Não tá certo. Aqui é só regada. Café Monster.

**Vinicius Rodrigues:** Segunda-feira, gente. Que é isso?

**Renan Santos:** Cara, eu tava na outra reunião ali, tava sem internet, né? Tava num sofazinho, meu Deus. Falei pro Marcelinho que eu sofazinha tava me abraçando de um jeito, cara, que se eu tivesse um anamã sozinho, tivesse terminado a reunião, cara, facilmente eu cairia ali e já era. Perigoso a próxima da reunião que ia me acordar, né? Soma uma série de fatores aqui, tá gente? Ó, é segunda-feira, eu acordei mais cedo, tem um deslocamento para cá, um cansaço adicional. O almoço a gente caprichou naquele almoço. Deus, eu caprichei no almoço.

**Vinicius Rodrigues:** Ja.

**Renan Santos:** Bom aí agora só na base do café do monstro para parar a tarde toda aqui.

  
  

### **00:09:21**

  

**Renan Santos:** Comi no lugar, eu esqueci o nome do lugar que eu comi, o Marcelinho e o Renan foram, vocês foram depois, né? Eu, a gente foi em outro lugar. É, eu comi num lembrado do lugar por quilo aqui no no

**Erika Miwa Takahama:** Caramba, vocês amassaram árabe na segunda-feira? Assim, quem foi?

**Renan Santos:** é nunca tinha.

**Erika Miwa Takahama:** Marcelin

**Renan Santos:** Estão julgando meu monster aqui, ó. Ab lá comida infinita.

**Leonardo Willers Alves Pinto:** Roz

**Renan Santos:** Galera até que não tem tanto. Não, não tem mais food truck. É mesmo arrancar. A comida típica do Piau não tem aquil nem conheço que que é comida típica de lá, Marcelaião com piqui. É comida com pequat de lá, mas o pessoal com o arroz Maria Isabel fala é arroz com carne. Ficava até meio Vocês estão conseguindo me ouvir aí pelo amor per

**Vinicius Rodrigues:** Tá, tá ótimo.

**Renan Santos:** tá confundindo onde é que o PO aí fica é porque para mim o Pequi é muito característico de Goiás daquela região ali, né? Eh, que eu fui em Caldas Novas, tipo, era muito forte as coisas relacionadas com Piqui.

  
  

### **00:10:37**

  

**Renan Santos:** Para quem nunca comeu Piqui, Piqui é uma comida com cheiro, um perfume muito forte.

**Vinicius Rodrigues:** S

**Renan Santos:** É, eu vou lhe falar um cheiro para ver quase um perfume que ele tem. Ou você gosta ou você não gosta e você tem que ser apidoso para comer, porque mordeu com vontade demais ali.

**Vinicius Rodrigues:** É aqui aqui

**Renan Santos:** Você vai voltar com cheio de espinho para casa.

**Vinicius Rodrigues:** Moscaros tem a festa do piqui, cara. Piqui que é é bem forte,

**Renan Santos:** Caraca,

**Vinicius Rodrigues:** mas eu eu odeio biqui, cara. Só o cheiro já.

**Renan Santos:** também não

**Vinicius Rodrigues:** Nossa, já não. Prefiro ficar sem comer. Fora o espin também,

**Renan Santos:** Eh

**Vinicius Rodrigues:** que é bem perigoso, né?

**Mateus Alcova:** Nossa, cara, eu lembro de uma eh excursão na escola aí no antes do ensino médio assim e aí a gente foi num restaurante mineiro assim. Eh, e aí tinha isso também. E aí a professora não explicou muito bem. Aí teve alguns alunos que pegaram isso, começaram a passar mal, cara.

  
  

### **00:11:30**

  

**Mateus Alcova:** Foi, foi doido.

**Vinicius Rodrigues:** Cara, e só para ter noção, spin de piqui o corpo não absorve aí se se por acaso furar, você começa a ter inflamação. Aí você tem que ir no tirar,

**Mateus Alcova:** Nossa, desespero.

**Vinicius Rodrigues:** sabe? É bem chato assim.

**Renan Santos:** Negócio é comer uma laranja,

**Vinicius Rodrigues:** Aí eu quem gosta gosta

**Renan Santos:** uma maçã, para querer sofrer para comer fruta, cara. Ah, não.

**Vinicius Rodrigues:** muito porque o tem o cheiro é muito bom, sabe? Para quem gosta, né? Para mim não, mas perfuma, a comida. Yeah.

**Renan Santos:** Não merge de

**Ronaldo Dias:** É áudio aqui porque tá com Ah, tava delay. Deixa eu ver. Não é microf duplicando o áudio com eco.

**Renan Santos:** eh né? Tô com eco.

**Ronaldo Dias:** Vou tentar mutar minha guia aqui, mas tá merjado com o meu, não era para tá

**Renan Santos:** Ver. Será que tá? O meu tá no mudo agora. Parou. Ah, então acho que você meu agora então. Mas o meu não tá nem funcionando.

  
  

### **00:12:23**

  

**Renan Santos:** O microfone interno aqui. Ele não tá reconhecendo. Não sei por. Ah, eu eu habilitei o meu microfone.

**Ronaldo Dias:** Pode ser que o meu microfone não tava mutado.

**Renan Santos:** Não tava

**Ronaldo Dias:** Deu não tava habilitado, ele não tava se entendendo aqui. Boa. Mas boa,

**Vinicius Rodrigues:** Bom,

**Ronaldo Dias:** galera. Bora lá. Bora.

**Renan Santos:** dele.

**Ronaldo Dias:** Eu não perspe nada específico

**Renan Santos:** Não sei.

**Ronaldo Dias:** aqui, né?

**Renan Santos:** Acho que eu dei uma travada aqui.

**Vinicius Rodrigues:** então tem eh a gente tem a para finalizar edição de

**Renan Santos:** Tá jouito

**Vinicius Rodrigues:** placa, a gente tem que refinar com como d um delay.

**Ronaldo Dias:** aumenta o seu pera aí é que a gente descobriu aqui que o

**Renan Santos:** na verdade é quando a gente tá ouvindo o áudio e tava ouvindo em dois tava ruim. Desculpa pode chei

**Vinicius Rodrigues:** Foi agora testando,

**Ronaldo Dias:** E agora

**Vinicius Rodrigues:** testando. Eu tô, eu tô conseguindo me ouvir,

**Renan Santos:** alto

**Vinicius Rodrigues:** então. Alguém tá E aí, agora foi boa.

  
  

### **00:13:16**

  

**Renan Santos:** agora resolveu esse verde não tá chorando, cara. Não era para fazer isso.

**Vinicius Rodrigues:** Eh,

**Renan Santos:** Valeu. Foi mal.

**Vinicius Rodrigues:** vamos falar de edição de placa ou tem algum outro assunto? Porque a gente ainda não refinou como que a gente vai orquestrar essa mudança, né? O que que precisa ser ser aberto, ordem. Acho que é interessante a gente passar por isso.

**Renan Santos:** É, a gente acabou segurando edição de placa ali na última semana para focar no de

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** renda e na questão lá de B2B, só que B2B eles acabaram resolvendo por lá,

**Vinicius Rodrigues:** Olha só.

**Renan Santos:** o que me me incomoda de certa forma porque o pessoal parecia ser um negócio muito grande e eles resolveram de um dia pro outro e devia ser um negócio muito simples. Os cara tava só postergando e foi tranquilo de fazer. E a gente refinou, escreveu história,

**Mateus Alcova:** É,

**Renan Santos:** fez tudo aqui e eles solucionaram lá.

**Mateus Alcova:** falou com motores.

**Renan Santos:** Resol.

**Mateus Alcova:** Falou com motores ali.

  
  

### **00:14:06**

  

**Mateus Alcova:** Tem uma TR aguardando. Agora a gente sabe é onde o endereço é obrigatório. este, mas

**Renan Santos:** Exato. Mas será que eles tinham falado antes que 97% dos parceiros enviavam o o endereço completo? Isso aí. Acho que foi bom para eles também, que a gente, querendo ou não, futucou a coisa aqui, descobriu que apesar deles terem esse número de 97% dos parceiros enviarem, 97% dos parceiros que estavam enviando, 100% deles estavam ficando com esse dados parado em P2B. Esse dado não seguia paraa frente na esteira, todo mundo tinha que preencher de novo. Então, mesmo na esteira antiga, né? Então meio que foi corrigido,

**Vinicius Rodrigues:** M.

**Renan Santos:** mas tem esses 3% que eles declararam que já não enviavam

**Vinicius Rodrigues:** Угу.

**Renan Santos:** antes, eles não preenchem realmente. Nesse caso, a gente não precisaria de um tratamento ainda. precisa, talvez perde perde peso porque é um volume menor, mas acho que ele ainda é necessário. Certo. Certo. É, como a gente já começou, já avaliou, fez tudo, acho que vale entregar, né?

  
  

### **00:15:08**

  

**Renan Santos:** Realmente o peso é menor, mas vale a entrega daí. E tem ainda tem problema no review lá, as tela de review, eles não colocaram o número lá também, então tem alguns leads que vem por ali que é importante que é é um volume grande ali porque muito returning passa por lá, né? Pelo que a gente pegou. Então, ainda vale a entrega, perde peso, mas vale. Então, a gente periodizou essas duas coisas e acabou deixando de lado a questão da placa por causa da dos alertas lá, cara. A gente tava com muito alerta, tava ficando perdido alguns leades em DLQ a gente acabava voltando lá para atuar. Eh, então a gente fez o combinado lá, avisei a Mari, né, que a Mari tava tocando mais de perto ali essa questão da da placa. Aí falei para ela focar na questão do sniper agora e a placa a gente puxaria depois. Eh, placa é possível que a gente priorize até eh priorize até o garantidor antes de finalizar a parte da placa. Só que a placa eu lembro que a gente tinha feito combinado que a gente falei com você, né, Ronaldo, a gente tinha falado de primeiro entregar sem a questão do top, o top mantém manual.

  
  

### **00:16:08**

  

**Renan Santos:** Então isso acho que dá para seguir, que daí só depende da gente. Não validamos com coisa, não validei com operação disso daí, né? Eles iam falar: "Ah, o qu era mais por causa daquele prazo inicial que a gente tava ali antes, sabe? Não sei se daí um ainda mais pensando que a gente vai aumentar o percentual, né? Talvez essa entrega ficar depois aumento o percentual. Acho que já muda um pouquinho contexto. Talvez já seja obrigatório na entrega. Pode ser, mas eu não sei o volume. É, tem que ver o volume de troca de placa. Eh, eu tenho eu tenho volume de leads que caíram no refluxo de troca troca de placa na esteira antiga, eh, que não necessariamente vai se reproduzir na nova. Uhum. Tá. E aí que o difícil seria saber desses quantos trombaram com uma placa de top. Acho que esse é o principal problema que a gente tem, né? Tem outros casos ali que a gente queria ver de trava, mas também, mas top acho que é o mais problemático.

  
  

### **00:17:02**

  

**Renan Santos:** Eh, me parece um fluxo um pouco de exceção, não acho que deve ser tão comum. Eh, que eu acho que é só uma volumetria dele solta já contaria porque a pessoa vai ter que verificar.

**Vinicius Rodrigues:** Угу.

**Renan Santos:** Então, tipo, vai gastar tempo comercial verificando, ela pega o percentual todo. Se o percentual todo já for algum meio representativo, era bom que a gente fazer, né? Eh, pensando aqui em efeito, se eu troco a placa do leíd para top, ele adiciona alguma tag de que é top na no existidas ou no visualizador de propostas? Não, porque a informação que tem lá é do operation type que tá na lap, né? Isso assim, se é top jogar o for não tem como a gente bom tem que trocar para um outro que não seja top up de novo. É que é na esteira antiga eles manipulavam, né, para poder criar um lead na mão, lead top, copiavam todos os dados na mão. Vamosão lá para resolver essas coisas. É automático.

**Vinicius Rodrigues:** automático.

**Renan Santos:** Automatic. Ah, tá.

  
  

### **00:18:02**

  

**Renan Santos:** É a esteira antiga era automático. Copiava os dados e fazia. Ah, mas só que agora assim o que aconteceu? Como a gente tem dois times NR e o nosso for separado, eles criaram o fluxo apartado,

**Vinicius Rodrigues:** อ

**Renan Santos:** então não se conversa. Por isso que a gente não tem comunicação para os fluxos. Workflow não dá para aproveitar o mesmo tem que começar do zero lead. Mas a gente poderia poderia criar automático lead. Poderia não a gente necessariamente midn, né? Mas daria para começ copiar os dados automaticamente, né? Se ele for identificado como topap, ele tem uma ficha anterior, dá para trazer esse lídead. O problema é legibilidade também pode ser que a gente não tenha. É, é que assim, é que é incompatível, né? Tipo, a LAP nasceu ali e aí como é que você faz ela cair lá no outro? Até daria, você encerra e cria um novo tinha que é um fluxo, tem que ser pensado, filme tinha pensado antes.

**Vinicius Rodrigues:** Sim.

  
  

### **00:18:50**

  

**Renan Santos:** No nosso caso seria só viabilizar. É, a princípio imaginei inviabilizar mesmo, travar. Ah, você não pode seguir porque ou essa top ou aquele top o do garantidor do garantidor, sabe? A placa já esse veículo já tá envolvido em alguma operação. Outra operação. Pode ser até que ele já tá em alguma outra operação que tá ativa também. É qualquer opera seu top. Imagina que eu tenho um lead criado no meu nome e aí minha esposa foi lá criou um outro lead e tá querendo trocar para aquele mesmo para aquele mesmo veículo. Eh, e aí eu sou um garantidor, por exemplo, era essa. Não precisa nem ser um top, só de estar ativo já deveria ser um problema. Exato. É, é mais amplo, não era nem a classificação do top mesmo. Isso aí é obrigativo. Tanto que o nome assim era tipo impedimento de coisa. E a gente tava numa linha de não faz de de entregar sem olhar para essas travas no primeiro momento, né? Isso.

  
  

### **00:19:51**

  

**Renan Santos:** Só que decía pro time comercial. O olhar alguém, alguém teria que olhar, né? Isso. Isso. Mas isso mirando aquilo que a gente combinado, né? Que era um habilitador pra gente aumentar o percentual, né? Tá. Que aí a gente tinha mais poder e conhecimento, que aí qual é a quantidade de coisas que iam alterar com esse percentual baixo? Como a gente vai dobrar seguro? Não precisa só validar, né? É, então eu tô com reci, acho que a gente vai precisar, a gente vai precisar implementar essa trava, tá? A trava vai ter que existir. E para mim não, não vejo, talvez, sempre dá para ter um caminho que é melhor, né? Mas o melhor não necessariamente é o melhor no ponto pr de custo esforço. Eh, eu trabalho a tudo essas coisas, tipo, dá pra gente segmentar em entrega e aí a gente vê se é um risco muito grande ou é um problema, porque hoje a gente não tem nem demanda tão clara de edição de garantia na esteira nova.

  
  

### **00:20:46**

  

**Renan Santos:** Essa é minha preocupação. Na antiga tem bastante, mas na nova ninguém manifestou a vontade ainda de querer trocar uma garantia.

**Vinicius Rodrigues:** M.

**Renan Santos:** A gente tá fazendo pelo paralelo com com a com a esteira antiga. Talvez eu colocaria no ar e já implementando a trava na sequência. Verdade. Uma boa assim, né? E aí acho que o caso do top e putz, vai ter que criar outro lead. Exato. Acho que é o caminho mais simples do que ter que gerenciar toda uma troca de workflow e tudo mais. Mas entre terroca incompleta, sem verificar o topap e não ter troca, a gente pode só não ter troca agora e continuar alfabeto se for troca de garantia. A gente não dá esse esforço a mais pro comercial, a gente tem que ficar verificando o top. Eu nem sei se eles conseguem eles verificar top ou não é não é porque é por placa, né? Ele é placa. Como é que eles fazia antig tem uma busca por placa? na lap, no visualizador de LAP, acho que dá para buscar por placa ou não?

  
  

### **00:21:48**

  

**Renan Santos:** Mas o problema não é buscar na LP, tem que buscar em service. Isso, tem que ver outros contratos de outar o CPF no service. É que eu não lembro se todo mundo tem acesso lá. Eu acho que o consultor tem acesso, né? Você lembra, B?

**Vinicius Rodrigues:** Pois é,

**Renan Santos:** Acho que o consultor não tinha,

**Vinicius Rodrigues:** cara.

**Renan Santos:** porque na esra antiga às vezes ele tem que ver lá se tem um contrativo ou não, alguma coisa assim. É,

**Vinicius Rodrigues:** Sim.

**Renan Santos:** porque até que até que as áreas de risco tem comercial, não tenho certeza. Acho que não tinha o talvez eles faziam, eles pesquisavam em CAS de home, né, o CPF da pessoa e verificava se tinha algum nível anterior que já tinha fechado. A preta é que a gente tem a ser antiga e a nova e a nova ali.

**Vinicius Rodrigues:** Mhm.

**Renan Santos:** A gente pode tanto tá tirando na nova quanto na antiga. É. E a porção da porção V1 que a gente usa na nova é a V0 na antiga.

  
  

### **00:22:36**

  

**Renan Santos:** Então é isso aplicando essa busca porque tem que olhar V0 V1 person e olhar lap ativa de um de ambos, entendeu? Por isso que também tinha mudança até em longe, que ia facilitar a gente mudar, ó, dado esse asset aqui, então a gente bate lá V0 e V1, levanta todos os assets com essa placa e desses daqui a gente faz um loop para cada um deles a gente b bateria em duas pelo menos uma vez. Fiz com novo que eu juntei, senão ia ser muito inviável de Eu acho que mesmo mesmo manual é difícil de considerar. Eu acho que dá para deixar desligado e deixa para fobé a gente repriar.

**Vinicius Rodrigues:** Aí, garantidão entrar na frente, então.

**Renan Santos:** É, confirmar com a Tati ali, mas a gente tava com essa discussão semana passada de que que deveria trazer mais ganho, né?

**Vinicius Rodrigues:** Hum.

**Renan Santos:** Porque a edição de dados ela tava segurando muito lead pra gente no geral, né? Tinha muito descarte por conta disso. Uma um desses fatores era troca de garantia que acontece mesmo. Eh, mas sendo um volume um pouco menor do que as outras edições, acho que dá para conviver, né?

  
  

### **00:23:40**

  

**Renan Santos:** não vai impedir a gente de avançar aqui, não. Eu ia propor frágil, ia propor um caminho frágil aqui. É, eu ia falar só para contextualizar o que eu estava pensando ainda voltando no do garantidor ali, troca da troca da garantia.

**Mateus Alcova:** M.

**Renan Santos:** Eh, se a gente buscasse na laps que t aquela aquele aquela placa eh que estão com status don, ou seja, elas concluíram e aí as ativas também é que na verdade a busca tem que ser nas duas. Eu não posso ter nem lá que ativa com a placa e nem as que são dan, mas estejam lá na ativa. Não, não importa se tá ativo, inativo, se tá ativo ou inativo já é um top, né? Isso. Então tem que ser bloqueado. Se ele tiver ativo, se a minha placa tiver ativa lá em é o top. É o culo do gato. Se tiver inativo, não é um top. Não é top. Eu poderia talvez até seguir aqui porque é um volta comigo. Exato. É que é que em home tem o top pago.

  
  

### **00:24:48**

  

**Renan Santos:** Isso. Quitos eleitos aqui é o kit.

**Vinicius Rodrigues:** É a mesma coisa. É.

**Renan Santos:** Kit entra com for. Entra com for. É na no home entra como top. E ia gerar um outro.

**Gustavo Bertolino:** Nossa\!

**Renan Santos:** A gente tem outro problema ainda. Nossa, eu tô usar o nome. Tem um outro problema ainda disso que é porque ele ele é um repetição que a gente tá derivando para ser antiga. Nesse caso, é muito bom, né? Voltar por m.

**Vinicius Rodrigues:** A primeira vez que eu ouvi falei: "Uai, tem um programa do Rodrigo Fara aqui, não acreditas? É muito zoado.

**Gustavo Bertolino:** Mas esa aí, volta comigo. Não é um repetition, não é sinônimo.

**Renan Santos:** Ele é um repetition,

**Vinicius Rodrigues:** É um repertío.

**Gustavo Bertolino:** Não é sinônimo de repetition.

**Renan Santos:** não é sinônimo, ele é um tipo de repetição.

**Gustavo Bertolino:** Ah,

**Renan Santos:** Então depende.

**Gustavo Bertolino:** ele é um tipo um para

**Mateus Alcova:** Rapaz,

**Renan Santos:** A gente tá falando nomenclatura da esteira antiga ou da nova?

  
  

### **00:25:27**

  

**Mateus Alcova:** Tem

**Renan Santos:** Da antiga. Da antiga. Ah, da antiga.

**Gustavo Bertolino:** mim era só uma diferença de nomenclatura, mas eles eram equivalentes.

**Renan Santos:** Não, repetition é o grupo todo. Dentro de repetition tem Upcel e crossell. Dentro de Upscell tem top. Volta comigo. E segunda garantia. Segunda garantia. Então,

**Vinicius Rodrigues:** Tá fiado.

**Renan Santos:** mas isso tudo naquelatura antiga,

**Vinicius Rodrigues:** Não.

**Renan Santos:** você falar repetition na esteira nova, o NL vai pirar, vai entender outra coisa, tá? Então toma cuidado. A esteira nova é reestruturação, mais nada, nem top mais a a gente fala top bastante ainda, né? É, não, Topap é uma é uma categoria de reestruturação. No fim, mudaram o nome de repetição para reestruturação e topapi. Ih,

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** Mas qual que seria a diferença do volta comigo para um top?

**Renan Santos:** você volta comigo. É uma um quitado. Ele já quitou. É. Tem contrato ativo. É ser o teu papo quitado.

  
  

### **00:26:17**

  

**Gustavo Bertolino:** É, esse é o quitado, então. Certo.

**Renan Santos:** Isso. Volta comigo. É o quitado a mesma coisa.

**Gustavo Bertolino:** Ah, ah,

**Renan Santos:** Isso é que eles deram lideranç

**Gustavo Bertolino:** tá. Isso tá quitado e volta comigo. São são equivalentes, tá? É isso,

**Renan Santos:** isso.

**Gustavo Bertolino:** tá?

**Renan Santos:** Papitado. Boa. Eu mandei uma mensagem pra Tati aqui só pra gente revisar essa questão da prioridade, tá? Mas foi o que a gente discutiu ali. A gente provavelmente vai focar no garantidor. Eh, mas acho que o garantidor ele tá num esquema um pouco diferente. O que a gente tava fazendo de edição é o que vai liberar a gente para aumentar o volume. Agora o garantidor é um perfil novo que não tá, acho que não tem, né, nada que bloqueie, né, a gente de aumentar o volume por causa do garantidor. Não tem. Eh, a gente já conseguiria fazer esse aumento. E acho que esse era o único blocker.

**Vinicius Rodrigues:** Угуm.

  
  

### **00:27:00**

  

**Renan Santos:** Eh, tem que ver com a Tati ali se ela ainda acha que garantia troca de placa precisa, tá? Pelo que a gente conversou semana passada, eu entendi que não. Aí a gente focaria aqui em garantidor. É que eu tava esperando que ia demorar mais a questão por causa do número do B2B lá e tal, que foi um pouquinho mais rápido, mas a gente consegue paralisar. Outra coisa importante é o fall. Daí o falleno, Renato vai puxar a parte ali pra gente que deve ser uma reestruturação da Lap paraa Lap poder ter o motivo do descarte. Enfim, ele vai revisar todo esse processo pra gente tentar entregar ainda essa semana, tá? Ah, talvez até legal, ó. Eh, ah, é a planilha. Boa. Aí vocês tem uma visão um pouco melhor do que é outra planilha, tá? Não é aquela dedão, lá. Ah, desculou. Não tem nada aqui, tá gente? Aqui foi um exercício. Então, que que a gente colocou aqui? Tá, no meio que listou temas que a gente teria que trabalhar, né?

  
  

### **00:28:09**

  

**Renan Santos:** e a começou a discutir uma sugestão de prioridade deles. Então tinha o lead de B2B, tava em duen, a gente colocou aqui como top um, eh, junto com fallente, é um top 1.2, né? Eh, tem um outro tema que tá em backlog aqui, que a gente vai precisar ver mais algum momento aqui, que é o zone de crédito pros vídeos de ticket alto. É aquela discussão que a gente tava lá, Mini, mas a gente já conversou entre nós, né? Acho que a gente definiu, né, Marcelinho, essa questão do ticket lá ou ficou de ver aí, né? Como fazer? Não, a gente precisava ainda acertar porque a gente não conversou comigo, tá? É, a gente só concordou que daria para fazer ali. Não, não concordou. A gente tava nessa dúvida. É assim, basicamente tem fazer great zone na coisa que a gente falou, né? No proposal play. É, foi feito acho prática mesmo. É, é que é que seria legal a discussão porque assim tem três itens, né, que a gente falou um encaixado.

  
  

### **00:29:17**

  

**Renan Santos:** Então, se a gente tivesse algo mais pensado poderia de repente simplificar. É, dá para pegar uma spike talvez disso aí. Então vamos fechar aqui só o o Ronaldo passar por todos aqui pelo menos até o item três ali, o prioridade três que é o edição de placa. A gente pode falar desse tema aí do horizon de crédito só para ficar mais claro para todo mundo aproveitar o horário aqui do Boa. Então na sequência desse a gente tem o edição de renda pelo comercial rodando, né? Eh, e o jornal da Garnetidor, que até sexta-feira quando a gente montou isso aqui, tava em onde ainda, né? a gente viria na sequência e do edição de placa. Isso, nesse caso, Eh,

**Gustavo Bertolino:** M.

**Renan Santos:** aí tem outros pontos aqui que é grayzon de crédito repetição, que acho que é aquele, tem aquela trava que a gente colocou na esteira antiga para não entrar ali de repetição. Isso seria acho que lidar com isso, né? Falta faltam tags, né? A gente tem que eh criar tipo as tags que a gente tinha na esteira antiga para mandar pra política de crédito.

  
  

### **00:30:23**

  

**Renan Santos:** É esse que seria nossa parte dessa entrega, né? Então, mas aqui eu ia eu debateria um pouco mais com a galera porque me deu a entender que eles já tinham como lidar sem isso. Era melhor se tivesse. Eles só desviam, ele só desviam a conversa, cara. Ter como tem, mas mas não tem, cara, por causa da do, por exemplo, como é que eu sei o contrato ativo que tá em service? CPF bate lá em service, né? Mas eles batem, eles têm o, eles têm o drive para chegar lá. Mas sabendo asset, entendeu? Pra gente já é complicado, imagina para eles, tá? para você ver se repetição. Você disso. É, é porque assim é é tudo indireto. Você não tem uma consulta falando assim: "Ô, me dá todos os contratos que tend esse asset". Inclusive uma proposta era essa. Dado esse asset ID me dá quais são os ativos. Só que mesmo assim ainda não resolve. O fundo queria o quê? A placa.

  
  

### **00:31:12**

  

**Renan Santos:** Isso. Por placa. Porque o asset ele o V0 na esteira antiga não tinha garantia. Pode ter vários. Exato. Mas o trabalho era esse cara. Tipo, o que que eu preciso fazer para viabilizar? precisa ir lá na PI de low e criar end points novos que com CPF mais placa, ele me dá um dado específico que eu preciso aqui e e era era o que precisava fazer. Aí beleza, talvez eles não tenham lá braço no time lá, só que eles não dão retorno, entendeu? É que assim, em Luanas não conhece Foca, entendeu? Não é assim simples. É, é que você consegue buscar em Lansas por CPF. Isso. E imagina que aí você fil, aí você recebe, você pega todos os CPFs estão naquela operação e você busca em LAN para pegar o as operações que tem, porque você não eu não consigo, por exemplo, eu tenho um financiamento com acreditas com meu carro, eu não consigo transferir meu carro para você quando tá com essa dívida rolando.

  
  

### **00:32:01**

  

**Renan Santos:** Mas o problema é o garantidor. Você não pode pegar por CPF, você tem que pegar o CPF do dono do veículo. Você pesquisar com CPF do dono do veículo. Ah, boa. Tem tempo placa, aí daria certo porque aí você ia pegar, na verdade não, por e se ele for garantidor de outra operação, não apareceu o CPF dele, o contrato não vai est no CPF dele, vai tá no CPF da esposa, por exemplo, outra operação, entendeu? A placa é a mesma, mas a o CPF para quem tomou empréstimo é a esposa dele, não é ele não, mas em eu não sei como é que fica em eu acho que em luas tem as duas persons, a do solicitante e a do garantidor. Você teria que buscar pelas duas. Então é que hoje acho que não tem ump lá que fala assim: "Ah, me dá todo, dá uma torção envolvida". É o CPF do principal, né? Tom Maduro. É, não sei. É, eu talvez eu tenha o paralelo de home.

  
  

### **00:32:49**

  

**Renan Santos:** Home vai para service principal, que é a pessoa de maior renda na operação. Não importa se ela é garantidora ou não, é a maior renda. eh maior composição de renda no pagamento. empréstimo e aí a gente busca por esse CPF. É, então mas é um CPF só, ele pode ser qualquer outro participante, né? Se ele for garantidor, por exemplo, tá nessa lista, como é que busca? que se um desses participantes aí que é outro CPF tem uma casa que quer colocar aqui agora o que a gente sofre mais é que assim duas não tem essa evolução e é um sistema de Então a gente tem toda essa massa aí por que a gente tava puxando pro nosso lado essa complexidade. Belê? Mas só pra gente não estender muito aqui, gente. Então beleza, temos ponto. Eh,

**Gustavo Bertolino:** M.

**Renan Santos:** depois teríamos aqui pendência de crédito para comercial. Então é a tarefa de análise de crédito, aquela de Greyzone, ela tem um uma pendência que joga pro contato comercial ou abre uma tarefa de comercial pro comercial poder pegar algum esclarecimento com o cliente e devolver para crédito.

  
  

### **00:33:53**

  

**Renan Santos:** Eh, tem o Greyzone do No Your Customer, que deveria jogar com uma tarefa de crédito específica para lidar com isso. eh tendência de formalização para crédito, que aí é quando, principalmente quando é motorista de aplicativo, eles podem pegar essa informação só lá em formalização e aí em motorista de aplicativo tem limites diferentes, por exemplo, e aí tem um fluxo que eles possam devolver para crédito para crédito reajustar os limites. A gente pode resolver isso aí invertendo. Agora pensando aqui, é que daí mexe com várias coisas, mas se eu pedir dados adicionais antes, quando cair para crédito, já tem informação. A informação que formalização pega é um campo que aparece com dados adicionais. Isso. Se eu rodar o dados adicionais antes de rodar análise de renda, a pessoa já vai ter preenchido esse detalhamento da profissão. É que ele pode ter sido isento. Ah, é, tem esse problema isento pelo rendidas. Mas o isento formalização não tem como saber. É pessoa po, ele pode ser insento e ter e ter marcado lá que ele é motorista de app.

  
  

### **00:34:58**

  

**Renan Santos:** Não tem onde marcar. Se ele for renda instável. Sim. Não sei. Aparece lá no dados adicionais, aparece isso. Isso. Esse campo dados adicionais. É. Ah, entendi o que dizer. Adicionais não entendi. Tá certo. Não. Tá certo. Ele tem. Entendi. Agora sou motorista de aplicativo. Entrei no site da Creditas Auto fui isento pela renda presumida. Renda instável também isento. Aí avancei ten inteira. Cheguei na na tela de dados adicionais, eu preenchi lá meu patrimônio e escrevi uma observação. Ah, faço motorista de aplicativo, faço Uber, tarará 99, terer e é isso. Eh, eu vou dar sequência. Eu não passei por crédito em nenhum momento. Quando eu chego em formalização, formalização vai olhar e vai falar assim: "Opa, o Ronaldo tá pedindo ali eh 80% do valor do carro com LTV, só que ele é motorista de Apple". Tá, tá escrito ali no no dados adicionais dele, na descrição de atividade. Aí o que eles deveriam fazer é pendencia para crédito.

  
  

### **00:35:54**

  

**Renan Santos:** Ó, essa pessoa aqui precisa ter a oferta dele. É de mencionada porque ele é um motorista de app. É uma detecção tardia de que ele é um motorista de app. Pô, é, é, mas é um exemplo, né? Pode ser que tenha outros casos ali que eles é de alguma forma a gente teria que forçar ele em algum momento a ir para crédito. Eu acho que é priorçar ele ir para crédito pedindo comprovação de renda, tá? Melhora esse fluxo mais tardio nesses casos. É, eu acho que ainda tem o risco dele passar automático, né? Não sei se passa renda instável automático, mas ele pode não cair com mano. Pode não cair, pode não cair. Não resolveria 100%. 100%. Tá, mas é o que tem. A gente não tem esse letor, né, para escolher Uber lá para cima. E eu acho que já é um problema da históri.

**Gustavo Bertolino:** O

**Renan Santos:** Esteira antiga sempre passa mano lá. O perfil ouro é o não estável, né?

  
  

### **00:36:39**

  

**Renan Santos:** Então acho que eles não chegaram a a fazer isso. Ah, pode ser. O rino estável não cai como perfil ouro. Faz sentido. Acho. Não sei. Não vi mais evolução, mas até onde eu me lembro, só o perfil ouro que é passar automático. Eles não evoluíram lá. Mas hoje a política aprova muito pouco. Talvez ela esteja até olhando pra renda estável já nessa pode ser. É, sim, sim. Tá, ela aprova muito pouco. Beleza. Mas isso aí é um pouquinho mais é assim, ainda é um blocker, né? Se chegar lá, não passou por crédito, é Uber, formalização, não vai aprovar esse LD perde por falta de feature, né? Falta de poder levar para crédito. Então ainda é é importante. Teve acho que um desde que eu acompanho isso aqui teve uns dois casos, tá? É pouco, mas acontece. Eh, Trust tem aquela questão do documento de vínculo e o a o documento de residência nome de terceiros.

  
  

### **00:37:31**

  

**Renan Santos:** Eh, aí a gente jogou pro final aqui, tá? Mas deles deles tá do, né? Esse documento de vínculo. Não sei se eles já estão em execução. Ah, tá. Eu não tenho certeza. Que eu lembro de ter falado, fechar o scopo lá, né? Eh, na parte de sals ali tem uma mudança que agora é a cadência de comunicação, a régua transacional. A ideia é levar, tirar de CRM e levar para para factory. Então eles teriam que ajustar isso. E na parte de backofice tem análise de residência, de documento de residência. Eles já estão rodando mais em shadow ali. Na verdade tem até uma outra linha aqui que é a de vistoria. A gente já até o perro dele de residência salário dele seguranças.

**Mateus Alcova:** Marcelinho,

**Renan Santos:** Perdão.

**Mateus Alcova:** eh, sobre esse ponto de residência, eh, ele é um ponto que talvez afete nosso épico aqui de eh deixar persistir o cliente que tenha tá com endereço incompleto, né? Você sabe o a análise, o o que que ela faz exatamente?

  
  

### **00:38:40**

  

**Mateus Alcova:** Tipo, eh, ela valida também se todo o endereço do cliente tá completo ou não?

**Renan Santos:** Na verdade é assim, é, se derivar pra mesa, ao invés de mandar pra pr mesa, aquela análise de backf, ela faz um escalation, então ela não manda lá pro ser grid para mandar para caracterizado. Yeah. primeiro faz uma análise de nudez lá, chama lá como se uma pessoa fosse fazer essa análise.

**Mateus Alcova:** Entendi.

**Renan Santos:** Então ela vaiar o que a mesa faria, na verdade meio transparente. É que a edição de dados é diferente, né? Não é faz parte da análise. A edição de dados faz parte da tarefa de backoffice ali, mas não é análise. A análise é o comprovante residência. Se o telereço tiver incompleto, a gente completa com o endereço no backofice. O quando a gente falou disso a primeira vez lá com o time da eles falaram que ela tem essa feature de poder completar o endereço. Isso, porque ela ela tem o, né? Isso. Ela consegue extrair o endereço ali.

  
  

### **00:39:32**

  

**Renan Santos:** Só tem que ver se eles vão aplicar, se tá no escopo deles aplicar a a a o ajuste ali do endereço, né? Completar. Sim.

**Mateus Alcova:** É,

**Renan Santos:** Tem tem que tá na desculpa.

**Mateus Alcova:** esse é esse é o meu maior receio por agora, tá? Eh, eu acho que eu vou colocar uma trava ali em Long Products, que é se essas análises automáticas retornar que foi aprovada, né? Eh, e o endereço dele tá incompleto, que eu vi ali pela person e tal, eh, eu não deixo seguir, sabe? Eu dou um reject de novo e manda pra mesa de novo, sabe? Tipo, ter uma trava de segurança assim, porque senão, se a gente confiar cegamente, talvez siga, né? Ele passe porque vai ser sem completar o endereço.

**Renan Santos:** É que nesse nesse caso já é uma tarefa de backoffice,

**Mateus Alcova:** Ah.

**Renan Santos:** cara. Já não é long products ainda. Ou ainda passa por longs? A tarefa de backofice passa por producto. É, non product na verdade ele só vai olhar assim tipo a que muda, né?

  
  

### **00:40:30**

  

**Renan Santos:** Hoje a gente bota lá signo, grid pega, né? Depois a própria LAP no application pingou lá, ele cria o análisis com a saída em dupla e já vai para saind. Agora products entra no meio. Então application ao invés de passar nulo, ela passa products como saí products pega esse cara, analisa se é o step que ele tá cuidando. Nesse caso aí a residência cuidando, ele vai lá e faz o tratamento para A, ele vai acionar 10, 10 a IA. Daí do retorno a vai falar que tá aprovado, por exemplo. Isso. Ela vai falar que tá aprovado. Aí beleza, ele vai responder como aprovado e vai completar o backf. Aí nessa nessa ponta a gente poderia verificar o endereço. Isso.

**Mateus Alcova:** É,

**Renan Santos:** Exato. Pode pode ser também nessa ponta.

**Mateus Alcova:** essa é a trava que eu queria colocar.

**Renan Santos:** Isso. Mas nessa trava ali dentro onde eles colocaram o código lá. Sim. Parte do código deles tem que ter isso e não deixar passar e depois fazer fluxo.

  
  

### **00:41:21**

  

**Renan Santos:** Eu acho ruim deixar passar e fazer. a gente deveria dar erro e deixar em DLT lá falando, olha, tá com problema aqui. Ah, não, não precisa, não precisa ser erro, porque pode ser assim, se a IA for implementar uma atualização do endereço, eu concordo que tem que ser erro. Se eles não forem implementar, GR, aí tem que cair para um ano para completar o endereço. É ruim, mas o ideal era que eles fizessem lá, né, pudessem editar também.

**Mateus Alcova:** Boa. É, é boa, Renan. É grison que eu iria fazer mesmo.

**Renan Santos:** Ah, entendi. Mas aí é é que ele ia falar assim, tá provado jogar grisão, né?

**Mateus Alcova:** É,

**Renan Santos:** Isso tá pronto na área.

**Mateus Alcova:** ia ser estranho.

**Renan Santos:** É isso. É, aí eles vão reclamar a quantidade dela ap melhor, mas eles reclamam ócando que é é não tá com certeza, isso aí é melhor.

**Gustavo Bertolino:** Mas, mas então seria um workflow novo, né, pelo pela cara do fluxo que vocês estão falando,

**Renan Santos:** Não é tudo na beccia,

  
  

### **00:42:11**

  

**Gustavo Bertolino:** né?

**Renan Santos:** é o que já tem mesmo o o isso tarefa de becs que acontece é assim,

**Mateus Alcova:** É o que já tem daí G.

**Renan Santos:** é é uma microorchestração realmente acontece na tarefa de becs. Então recapula lembra que a L application ela cria entidade de análises? Quando você cria um tipo backofice, a application isso daí ela cria umaidade análise, certo? Hoje a gente ele nuno lá dentro, aí o C B isso aí, já cria lá para caracterizar. O que que o pessoal de tá fazendo? Justamente isso, não é mais lungo, ele vai primeiro LS. Então ele não, o ser bridge ele não vai receber esse cara o algo que cria. L vai fazer um if lá dentro e falar: "Pera aí tá já a pronta já para isso? Não, não tá. Ele vai lá e remove essa". Aí tem um limit, continua sair no Brid. Ah, não tá, tá no meu tratamento. Ele vai lá e faz essa análise. Ele chama o 10, entendeu?

  
  

### **00:43:03**

  

**Renan Santos:** Já tem esse fluxo pronto lá que eles estão criando. Ele chama o 10. Aí vê o resultado, 10. Beleza? Vou lá e se ele aprovou eu aprovo a entidade de análise. Se ele reprovou reprovo a entidade de análise. Ah, mandou ver zone. Aí eu mando remover o a sainha, ele volta para sair do grid. Entendeu? Tudo do já existe essa orquestraçãozinha, tá? É o que o time já faz em dois peres até colocar uma feature pra gente que é o histórico de sair que não tinha um Jason lá.

**Vinicius Rodrigues:** О.

**Renan Santos:** Só tem que sair assim, as microorchestrações fazem sentido, tá? O mesmo step ali, mas acho que agora pelo menos tá resolvido.

**Gustavo Bertolino:** Всё.

**Renan Santos:** Agora a fez uma vez esse esse trabalho aí, aí qualquer outra vai só entrar ali e botar no lixo quais steps estão eleitos, né? E é meio que o mesmo esquema para todas as tarefas que vão ter ali, que eles vão ter atuação, né? Todas de BOP. Eles estão vendo agora tem essa de residência, né?

  
  

### **00:44:15**

  

**Renan Santos:** Eles estão vendo vistoria, já tá mais na cara do gol, depois tem renda e eles já têm alguma coisa no radar de poder ver a análise de formalização, uma tarefa mais complexa. Então é que vai ter para todos os cenários ali de backups e uma uma tentativa de resolução via agente.

**Vinicius Rodrigues:** Calma.

**Renan Santos:** carregador.

**Vinicius Rodrigues:** Daí, Renan, então pensando em tarefa para enquanto a gente discute se pega ou não o garantidor, o que a gente tem de tarefa para para agora seria o de crédito ali, né? Você ainda vê outra alternativa.

**Renan Santos:** Não. GR de crédito. O primeiro, cara, antes do garantidor mesmo. Aí, mas acho que é mais fechar o escopo ali e a gente paralelizar aqui,

**Vinicius Rodrigues:** Boa.

**Renan Santos:** né? Então você pode puxar essa questão do grzone de crédito assim que a gente fechar o escopo. Eh, e aí quem se liberar primeiro o garantidor.

**Vinicius Rodrigues:** Aham. É.

**Renan Santos:** Mostrando aqui que a gente deve fechar B2B e renda comercial,

**Vinicius Rodrigues:** Aham.

**Renan Santos:** tá?

**Vinicius Rodrigues:** Boa.

  
  

### **00:45:19**

  

**Renan Santos:** Então,

**Vinicius Rodrigues:** É, eu tô pensando mais na Eh,

**Renan Santos:** problema de

**Vinicius Rodrigues:** tô pensando tipo porque acho que o o Gus tá tá finalizando edição de renda, o MAT tá com B2B e eu meio que tô livre, sabe? Daí eu tô pensando em tarefas entre hoje e amanhã, se a gente já teria alguma coisa para para tocar.

**Renan Santos:** tá nesse caso é grison de crédito ali de ticket al é mais fechar aquele escopo aí

**Vinicius Rodrigues:** Вот.

**Renan Santos:** sobrou pouco tempo aqui, tá? Mas a gente tinha falado na última ali de pegar duas opções, né? O proposo pleno fazer refluxo, então chegar até o propos plan e depois dele jogar para análise de crédito manual ou aquela step anterior lá rodar tanto para análise automática quanto para não automática e ela eh gerar o zone, né? No caso da automática ali. Seria essas duas opções, né? Mais ver na arquitetura o que que faz mais sentido, o que que que pega melhor.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Então teria essa spike a princípio, tá?

  
  

### **00:46:12**

  

**Vinicius Rodrigues:** Sim.

**Renan Santos:** para definir e assim que definir já puxar o desenvolvimento.

**Vinicius Rodrigues:** E e que e que que como que a gente vai avalizar avaliar esse ticket alto?

**Renan Santos:** É o por enquanto a gente vai chumbar a regra aqui, né? A conversa que a gente fez fez disso Vini não tava, né? Eu tô na cabeça que ele pegou lá discutiu. É, então é acho que faz chamas ali, né, Ronaldo? Todos os itens, né? Boa. Eu vou pegar a tela rapidinho, só deixa eu lembrar ah do mapeamento lá, que é o que a gente usou. Mapeamento. Então, a princípio seria chumbado, né, o código, mas o ideal seria isso sair comput da política de crédito, né? É. Então, boa. Qual que é o problema que a gente tem hoje? A gente roda aqui a análise de crédito. Quando ela é aprovada, a gente roda direto proposal plano. Então, esse é o nosso estatus hoje de análise de crédito. É esse ele ele pula essas etapas aqui, tá?

  
  

### **00:47:22**

  

**Renan Santos:** Quando a análise credit análises da Ray Zone, a gente roda essas três steps.

**Gustavo Bertolino:** Всё.

**Renan Santos:** A gente roda duas steps automáticas, uma para pegar dados do Bassen, os débitos, a outra para pegar um uma questão de limitadores aqui de crédito, tá? E aí é de backoffice em si. Essa crativos plena, ela bate em pricing, então ela consegue retornar o ticket,

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** ela tem o ticket total, ó. análise de crédito, como ela não bate em pricing, ela não sabe o ticket final, o disponível, valor máximo disponível, né? Que é o que a gente chama de ticket aqui. Então, por isso que ela não consegue expor pra gente já de cara, tipo, ó, tem que ser GR porque o ticket é X. Como ela não sabe o ticket, ela ela pode deduzir, tá? Mas ela não sabe o final. Depois de aplicar os alimentadores, a gente não tem essa opção. Qual que foram as duas opções que a gente eh conversou, tá? Quem quem tem essa informação é pricing. Preciso bater em pricing com todos os limitadores, todos os dados para poder pegar ali o valor máximo disponível lá para esse cliente.

  
  

### **00:48:23**

  

**Renan Santos:** Com base nesse valor máximo, se ele for maior do que 50.000, por exemplo, Mark X, eh, eu derivo isso para uma análise manual, que é esse backofe. Então, uma das opções é esperar rodar o proposal plano. Então, seria credit análisis, proposal plano. Depois do plano a gente pega que o valor é maior do que o valor limite e joga para um credit analis,

**Gustavo Bertolino:** Угу.

**Renan Santos:** que na prática é jogar os três aqui, né? Para fazer um credit análise eu preciso do Benf, limiters e backofs. Limiters, talvez não, né? Mas enfim, a gente discute lá, mas é para análise de backofs. A outra opção era esse Limiters, considerando que ele já bate em pricing também e ele também poderia pegar esse ticket máximo ali dessa desse retorno de pricing, ele passaria a rodar tanto pro automático como para manual. Então no manual eu vou no manual não faz diferença porque ele já vai ter caído, né? Então se ele já caiu pro manual já vai ter análise, beleza? não faz diferença o ticket, mas pro automático seria credit análisis, limiters.

  
  

### **00:49:18**

  

**Renan Santos:** Se o limiters pegar um ticket maior, ele joga para um backoffice. Se ele não pegar, ele só passa pro planto. O único problema aqui é que eles são fazem praticamente a mesma coisa. O Marcelinho até me explicou lá, eu esqueci agora a diferença, uma diferença pequena entre eles ali, né? Mas os dois fazem quase a mesma coisa. É, o climater análise ele é mais roxo. Então é assim, qual que é o problema que a gente tinha? A ideia era tentar reaproveitar o proposal plan para jogar lá. O problema é que time de crédito pode extrapolar alguns limitadores, tipo LTV e o outro esqueci. Então na prática, o único que dropa essa é a reoperação, né? Fí explicar melhor aqui.

**Vinicius Rodrigues:** Não. Não,

**Renan Santos:** Calma.

**Vinicius Rodrigues:** eu eu ia falar, Marcelin, que tem tem um ponto importante, né? Lembra que a ideia era era a eh ol abrir ali e ver quais limitadores foram ofendidos. Se foi só foi só se foi CR, aí a gente descartaria.

  
  

### **00:50:13**

  

**Vinicius Rodrigues:** Mas se foi LTV e qualquer outro, a gente ainda mandaria pra mesa, porque a mesa ainda pode regular esses limitadores. Só que tem um detalhe,

**Renan Santos:** Isso.

**Vinicius Rodrigues:** né? A gente se lembra, a gente conversou com o Marcelo lá de pricing para falar sobre isso e acontece que eh quando a gente bate lá na em pricing para pegar os os valores máximos, eles sempre retornam propostas válidas que que que respeitam todos os limitadores. lemb detalhe. Então eu nunca consigo pegar uma oferta que é teoricamente inválida, abrir e ver que limitadores foram ofendidos para decidir se manda, se se rejeita ou não. Então hoje tudo tudo tá certo. Tudo, todas as as ofertas que a gente captura tem a respeito dos limitadores. Então a gente não consegue fazer essa essa derivação olhando para CR/ 100 versus LTV, por exemplo.

**Renan Santos:** O crédito hoje tá em útil.

**Vinicius Rodrigues:** Então na verdade ele não tá inútil, né? O que ele faz hoje é garantir de que, pô, se você não tem nenhuma proposta válida, a mesa nem recebe.

  
  

### **00:51:16**

  

**Vinicius Rodrigues:** A gente já descarta ele antes disso,

**Renan Santos:** É tipo proposeno,

**Vinicius Rodrigues:** porque pode acontecer.

**Renan Santos:** mas na prática um propos plena,

**Vinicius Rodrigues:** Oi. Na prática,

**Renan Santos:** ele tá atuando

**Vinicius Rodrigues:** isso ficou na prática um proposop. A diferença é que ele não escreve na lap, né? Ele só filtra.

**Renan Santos:** que é o que a gente precisa para essa verificação, né? Eu não preciso escrever na láp,

**Vinicius Rodrigues:** Exato.

**Renan Santos:** né?

**Vinicius Rodrigues:** Exato.

**Renan Santos:** Sim.

**Vinicius Rodrigues:** Daí, daí eh acho que faz,

**Gustavo Bertolino:** อ

**Vinicius Rodrigues:** talvez faça sentido ter essas regras nesse cratimers e a gente usa ele sempre que for filtrar, sempre que for sempre que vou filtrar para decidir se manda pra mesa ou não, né? Eh, o detalhe é que se usar a gente hoje usa credit limiters na no fluxo que é de GRON, né?

**Renan Santos:** Yes.

**Vinicius Rodrigues:** Se a gente também ter essa step para pro fluxo e de aprovação, a step ela não sabe da onde ela de qual foi da onde ela veio. Então ela tem que funcionar pros dois cenários, aprovar ou rejeitar.

  
  

### **00:52:11**

  

**Renan Santos:** Então,

**Vinicius Rodrigues:** Então a gente só tem que garantir isso.

**Renan Santos:** mas acho que ela funcionaria, né? Porque, ó, hoje o que ela faz, hoje tem um entendimento errado, né? Ela tenta uma fazer uma simulação, se não tem nenhuma proposta, ela dá um rejected,

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** certo? Sim.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Eh, o que tá é um bug, mas é funciona hoje. É, mas é o que a gente queria. Ele trouxe o efeito que a gente precisava. Mais ou menos. É um guardio de que não uma proposta válida para aquele caso.

**Vinicius Rodrigues:** É.

**Renan Santos:** É mais ou menos porque o que que a gente tinha combinado com crédito? Crédito falou: "Não, ó, se for LTV, eu posso fazer uma exceção, entendeu? Hoje a gente tá descartando, tá desse bugzinho, né?

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Mas beleza.

**Vinicius Rodrigues:** É, não é, é, não é, não é bem um bug, porque é porque a pricing é porque a gente não consegue, eh, ter esse retorno de pring, é porque como é valor máximo e é o eh é o valor máximo porque que que respeita os limitador,

  
  

### **00:53:02**

  

**Renan Santos:** Isso.

**Vinicius Rodrigues:** né? Não tem como ele me retornar alguma coisa que respeita um limitador ou outro. Não tem, a gente não tem essa, Price não tem essa lógica hoje, né? Por isso que ficou ficou inviável fazer essa regra que, que eles queriam, que crédito queria, né?

**Renan Santos:** Mas aí assim,

**Vinicius Rodrigues:** Mas

**Renan Santos:** eles têm um eles têm um buraco ali que eles não conseguem flexibilizar algumas coisas.

**Vinicius Rodrigues:** isso

**Renan Santos:** Então é que a gente vai ter que por e tudo mais, mas acho que v dá pra gente separar, temos essa característica, né?

**Vinicius Rodrigues:** vai lá.

**Renan Santos:** Então hoje essa tarefa ela roda eh quando o motor da Greyzone,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** se o motor for aprovado e a gente colocar essa tarefa para rodar, essa regra ela sempre vai dar válida, porque se o motor aprovou, muito provavelmente a gente tem oferta. A maior parte dos casos a gente tem. Sim. É porque ela vai tá gravada pro overhide, ele a calculadora vai seguir overde, vai ter oferta. Vai ter oferta.

  
  

### **00:53:53**

  

**Renan Santos:** Então aí, perfeito. Só que a gente tá querendo colocar uma regra adicional, que é a proposta O valor máximo da proposta

**Gustavo Bertolino:** M.

**Renan Santos:** eh, vamos dizer, maior do que 150.000, por exemplo. Nesse caso, ele não vai dar reject, ele vai ter que dar um grayzone. Então, bem que a gente vai ter um conjunto de regrinhas. Isso deveria estar numa política? Deveria. A gente consegue fazer com motores do timing que a gente quer? Provavelmente não. Então, acho que teria uma regra do eu tento rodar uma uma simulação max. Se não voltou nada, rejected. Se voltou e o valor é maior que X, rais on. Se for menor, approve it. E aí ele segue proposal plan. Acho que seria mais ou menos esse fluxo nesse caso, né?

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Sim.

**Vinicius Rodrigues:** Faz sentido aí.

**Renan Santos:** Isso.

**Vinicius Rodrigues:** E aparentemente funciona, né? a gente, mas aí a gente também tava falando de, por exemplo, filtrar nessa step leads com que o IQ é maior do que o valor máximo liberado.

  
  

### **00:54:52**

  

**Vinicius Rodrigues:** Eh, pra mesa isso faz sentido. Eu não quero receber leades na mesa que o IQ é maior do que o liberado. PR para quem foi aprovado na política de crédito, isso também vai fazer sentido.

**Renan Santos:** deveria fazer, cara, porque se a mesa vai descartar, porque o ele tem o Q maior, a gente deveria descartar sempre, não só na mesa. Agora, se a mesa não quer que caia pra mesa, mas que passe no fluxo automático por causa de Q, por exemplo, que acho que não é o caso, não faz sentido. Daí seria, então se se a mesa descarta, a política deveria descartar a política. Só que aí entra meu ponto, tá? Por que que a política não descarta? A política tem os dados. A política sabe o IQ.

**Vinicius Rodrigues:** Não,

**Renan Santos:** Talvez a gente não passe.

**Vinicius Rodrigues:** mas mas política não sabe o valor máximo liberado.

**Renan Santos:** Ah, tá, tá, tá.

**Vinicius Rodrigues:** Tudo tudo tudo que envolver precificação política não tem hoje.

**Renan Santos:** Esse é o problema.

**Vinicius Rodrigues:** Por isso que a gente tá fazendo a regra eh internamente.

  
  

### **00:55:39**

  

**Renan Santos:** Bo é, eu proporia fazer nos dois casos, tá? Tanto paraa mesa quanto para E aí aquela discussão que eu falei lá vindo que eu perguntaria para comercial, veria com eles os casos, mas assim, dá para fazer a regra agora,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** depois ajusta. Vamos fazer agora com descarte,

**Vinicius Rodrigues:** Isso

**Renan Santos:** depois ajusta se eles acharem que dá para recuperar. E eu acho que essas regras ficarem centralizadas nesse step, me parece que é um caminho mais simples pra gente levar isso paraa política depois. Isso.

**Vinicius Rodrigues:** também.

**Renan Santos:** Na verdade, o que que é a prove questão da política? Ela pode ser o p de crédito e só rodar de forma burra aqui pro nosso lado. Ah, regra você disse. É porque eu posso colocar um tipo de chumbado lá em na análise de crédito falando assim: "Qual o limite máximo de tanto?" Ó, X 1000. Pode. Pronto. Esse x000 eu uso o cálculo aqui.

**Gustavo Bertolino:** M.

**Renan Santos:** Eu falo if o valor que saiu da política é maior que x000.

  
  

### **00:56:26**

  

**Renan Santos:** É. Então não precisa de uma política só para isso, né? É. Talvez el talvez esse, acho que eu concordo com você, mas talvez eles queiram colocar mais coisas para guardar essa informação até decisão do lado deles.

**Vinicius Rodrigues:** M.

**Renan Santos:** Geralmente eles têm essa preferência.

**Gustavo Bertolino:** É, até porque eles têm comitê para provar essa esse valor de de proposta,

**Renan Santos:** Não, comitê vai no zone.

**Gustavo Bertolino:** né?

**Renan Santos:** É, é, é na mesa. Eu acho que é mais uma questão do controle da decisão final. Eu acho que eles vão ter uma preferência de que a decisão final fique pro lado deles. Então, muito provavelmente eles vão preferir criar uma polícia. a gente manda tudo como parâmetro para essa política e aí ela aprova

**Vinicius Rodrigues:** Hum. É,

**Renan Santos:** Grayzone,

**Vinicius Rodrigues:** é. Tá sem

**Renan Santos:** mas eu consideraria o que o Marcelinho trouxe como primeira ideia,

**Gustavo Bertolino:** Eh Ja.

**Renan Santos:** só que daí a gente passa gerar dependência de motor de novo, criar um campo novo na política, vai ter p\*\*\* sem dependência só com a gente, só com a gente.

  
  

### **00:57:21**

  

**Renan Santos:** Aqui tá boa perfeito. Então seria isso

**Vinicius Rodrigues:** vocês t o valor esse esse teto já é só uma alçada? É só um, só tem um limite por enquanto.

**Renan Santos:** 100000. Ele tem várias alçadas,

**Gustavo Bertolino:** 150.000.

**Renan Santos:** tá? Não, ele tem várias alçadas,

**Gustavo Bertolino:** Ah.

**Renan Santos:** mas a gente vai fazer só uma para cair paraa mesa. Por enquanto não vai especificar. Vai ser o mínimo. Não lembro qual que é o valor do mínimo ali, tá? 100 deve deve tá em 100. É que varia conforme um tem tem uma variação que eu lembro que tinha lá e no pior dos casos a gente bota no valor mínimo. É, coloca mais restritiva. É, eu acho que era 80.000 first llow e 100.000 Top ou ao contrário, alguma coisa assim. Mas tinha uma diferença ali, tá?

**Vinicius Rodrigues:** Ah,

**Renan Santos:** Mas a gente pega esse valor com eles não.

**Vinicius Rodrigues:** bo a gente já faria já, tá? Já,

**Renan Santos:** Mas não,

**Vinicius Rodrigues:** já, já faria considerando top também, né?

  
  

### **00:58:03**

  

**Vinicius Rodrigues:** Ou deixar top para deixa eles fazerem.

**Renan Santos:** porque o Deixa eles fazerem lá, porque o top não tem esse fluxo aqui, né? Top vai pro outro workflow, vai pro É, não. Então é o workflow de top já não tem isso aqui, né? PR Limiters análise já é diferente,

**Vinicius Rodrigues:** Tem, tem,

**Renan Santos:** né?

**Vinicius Rodrigues:** tem.

**Renan Santos:** Foi feito pr

**Vinicius Rodrigues:** Ele já tem o fluxo que que de mesa de crédito que é bassen e credit limits.

**Renan Santos:** então, mas o credit limit, o credimers eles já incorporaram, né?

**Vinicius Rodrigues:** Acho que já incorporou. Eles incorporaram B 100. É que na mesma época que a gente fez tudo de mesa, eles fizeram também, né? Porque mesa na verdade nasceu nasceu para para top.

**Renan Santos:** Ah, ele

**Gustavo Bertolino:** para eles, né? Ja.

**Vinicius Rodrigues:** É boa. Eu acho que essa ideia é factível, tá? Acho que acho que eu eu fiz um esboço aqui e aparentemente faz sentido concentrar concentrar na nessa step de limiters aí. E aí a gente faz essa regrinha que o Ronaldo citou, né, de se der grayone num fluxo de aprovado automaticamente em crédito, se der grone nessa step de limiters a gente eh deriva pra mesa.

  
  

### **00:59:04**

  

**Vinicius Rodrigues:** E derivar pra mesa significa tudo,

**Renan Santos:** M.

**Vinicius Rodrigues:** né? 100 e putz aí é é

**Renan Santos:** Essa que é a dúvida. Dá para inverter fácil aqui, né? Tipo, bassen não tem eh crat dependência do bassinçal.

**Gustavo Bertolino:** Tem é sequencial.

**Vinicius Rodrigues:** tem dependência eh tem dependência porque a as dívidas que eu que eu coleto nessa etapa de bastitos influencia no comprometente no comprometimento de renda que influencia no valor máximo liberado, né?

**Renan Santos:** Entendi. É, da gente volta para outro problema aqui, né?

**Vinicius Rodrigues:** Ja.

**Renan Santos:** Mas eu não entendi. Não pode ser um depois do outro não.

**Gustavo Bertolino:** É, eu também.

**Renan Santos:** Porque o para saber o limite eu preciso saber os débitos bassem. E por que que você não roda os débitos bassem primeiro? Porque ele só ele só preciso dele quando é análise automática. Quando a análise cai para GRON, quando a roda automática, não precisaria desse step aqui, porque a política tem os os dados lá do B. Curiosamente ela não expõe pra gente, por isso que a gente precisa dessa step a mais para buscar daí quando cai para pra mesa, tá?

  
  

### **01:00:14**

  

**Renan Santos:** Qual o problema da gente?

**Vinicius Rodrigues:** Na verdade,

**Renan Santos:** Sempre não tem problema de rodar sempre.

**Vinicius Rodrigues:** oi,

**Renan Santos:** Isso. Acho que a solução curto prazo mais simples é roda sempre.

**Vinicius Rodrigues:** Vou dar para todo mundo.

**Renan Santos:** É que é, qual que é o problema de rodar para todo mundo ali? V, eu lembro que a gente usa o Alexandria lá. A gente vai ter que sair da sala aqui, já deu horário,

**Vinicius Rodrigues:** Ah, vai lá.

**Renan Santos:** mas daí, enfim, acho que faz parte da spike ali, tá? Daí seria isso aí o a verificação, né?

**Vinicius Rodrigues:** Bele,

**Renan Santos:** Tá boa,

**Vinicius Rodrigues:** fechou. Vou puxar.

**Renan Santos:** pessoal. Aí,

**Vinicius Rodrigues:** Valeu.

**Renan Santos:** qualquer outra dúvida vocês eh manda no assin ali, tá? Mas essa essa é a visão que a gente tem de refinamento.

**Vinicius Rodrigues:** Bele, valeu.

**Mateus Alcova:** Beleza.

**Renan Santos:** Tem que expulsar mesmo, cara. Demorou até.

**Mateus Alcova:** Ô,

**Renan Santos:** Deveria ter expulsado antes.

**Mateus Alcova:** ô, Vini,

**Renan Santos:** Já já até mais.

**Mateus Alcova:** rapidão.

**Renan Santos:** Falou, galera.

**Vinicius Rodrigues:** Fala aí,

**Renan Santos:** Não, mas garrafinha.

**Vinicius Rodrigues:** Mat.

**Mateus Alcova:** Eh, esse essa regra que vai ficar no step ali de credit limits ali,

**Vinicius Rodrigues:** Ela é

**Mateus Alcova:** ela é no Long Products que ficaria, é isso?

**Vinicius Rodrigues:** proposal.

**Mateus Alcova:** Proposal. Ah, tá.

**Vinicius Rodrigues:** É porque tudo que isso,

**Mateus Alcova:** Tudo que é limitador proposta ali proposal.

**Vinicius Rodrigues:** tudo que envolve price,

**Mateus Alcova:** Faz sentido.

**Vinicius Rodrigues:** né? Exato.

**Mateus Alcova:** Aham. Beleza, valeu.

**Vinicius Rodrigues:** Boa. Fechou.

**Mateus Alcova:** É isso galera,

**Gustavo Bertolino:** Bom,

**Mateus Alcova:** valeu mais

**Gustavo Bertolino:** valeu, pessoal.

**Vinicius Rodrigues:** Valeu, gente. Tem mais. M.

  
  

### **A transcrição foi encerrada após 01:01:48**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr