# ð Observações  

 jun. 22, 2026

## core-component- tech alignment

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [~~Renan Santos~~](mailto:renan.santos2@creditas.com)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=Nmo2azA1YzFsZDBlM2xhYTQydWhqZWdodDBfMjAyNjA2MjJUMTIwMDAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?usp=drive_web&tab=t.ax9nlst1zn82) 

  
  

### Resumo

Reunião discutiu o cancelamento de contratos no orquestrador e estruturação de fluxos entre Auto Fin e Equity.  
  
**Cancelamento de contratos definidos**  
O grupo convergiu no entendimento de que o cancelamento de contratos é um requisito específico apenas para o modelo Auto Fin. Decidiu-se utilizar sinais para notificar o orquestrador sobre o processamento de cancelamentos através da API de contratos.  
  
**Alinhamento arquitetural e fluxo**  
Definiu-se que alterações nas condições da proposta exigem reprocessamento completo de políticas de crédito e limites no orquestrador. A equipe focou em manter payloads de eventos simplificados para evitar dependência de dados voláteis.  
  
**Segurança e padronização técnica**  
Recomendou-se centralizar a lógica de validação de propriedade e controles de autorização para garantir consistência em todos os serviços. O grupo optou por abstrair rotas e validações para prevenir falhas de implementação humana.

  
  

### Próximas etapas

  - \[Renato Filippelli\] Confirmar campos de evento: Validar qual o ID de análise e quais campos sao disponibilizados via evento.
  - \[Marcelo Rodrigues\] Registrar solução identificador: Documentar a forma de armazenamento e associacao do identificador para futuras buscas.
  - \[Mateus Alcova\] Abstrair Validação Rotas: Criar um método centralizado para gerenciar a validação de rotas automaticamente. Evitar a configuração manual em cada nova rota para prevenir esquecimentos.
  - \[Aurelio Saraiva\] Implementar Socket IO: Subir a nova aplicação de sockets para gerenciar notificações frontend. Discutir a implementação na próxima reunião de segunda-feira.

  
  

### Detalhes

  - **Cancelamento de Contratos no Orquestrador**: Renato Filippelli trouxe à discussão a necessidade de gerenciar o cancelamento de contratos dentro do orquestrador e os impactos desse fluxo nos "steps". Aurelio Saraiva ponderou se o cancelamento é um requisito indispensável, já que, em processos automatizados (como em Auto Equity), o desembolso e o gravame ocorrem imediatamente após a assinatura, o que inviabiliza uma janela de oportunidade para o cancelamento.
  - **Distinção entre Fluxos de Auto Equity e Auto Fin**: Aurelio Saraiva esclareceu que, no Auto Fin, a assinatura do contrato acontece precocemente, antes da comprovação de renda e biometria, visando aumentar o comprometimento do cliente. Essa característica do fluxo de Auto Fin cria a necessidade real de cancelar e reemitir contratos caso haja mudanças na proposta, uma realidade diferente daquela observada em Auto Equity ([00:02:30](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.lkgswyy5c0m7)).
  - **Necessidade de Cancelamento em Auto Fin**: O grupo convergiu no entendimento de que o cancelamento de contratos é um requisito específico para o modelo Auto Fin, enquanto para Auto Equity essa funcionalidade não é vista como uma prioridade imediata ou um problema a ser resolvido no momento ([00:06:03](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.h7j85q2sauvc)).
  - **Gerenciamento no Backoffice de Contratos**: Renato Filippelli observou que a equipe de contratos está desenhando o backoffice com foco em cancelamento. Contudo, pontuou-se que, nos fluxos automáticos de pagamento (BSP), não existe funcionalidade de cancelamento após o desembolso ([00:07:59](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.h0zjqn1lbky5)).
  - **Mecanismo de Trigger de Cancelamento**: Sobre como realizar o cancelamento via orquestrador, Marcelo Rodrigues (Marcelinho) sugeriu o uso de sinais (signals), similar ao processo de descarte de LAP. Nesse modelo, o sistema de contratos enviaria uma notificação ao orquestrador para processar o cancelamento, tratando a restrição como uma regra de negócio da BSP Contracts ([00:10:04](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.deesv5k1wc12)).
  - **Configurações Genéricas versus Específicas de Produto**: Aurelio Saraiva e Marcelo Rodrigues (Marcelinho) debateram a estrutura da LAP e do orquestrador, buscando equilibrar configurações genéricas, aplicáveis a múltiplos produtos, com configurações localizadas, evitando assim a necessidade de customizações excessivas e mantendo a flexibilidade necessária para diferentes fluxos ([00:12:53](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.rn355lhqg9sq)).
  - **Reestruturação de Auto Fin no Novo Modelo**: Aurelio Saraiva enfatizou que desenvolver um produto de Auto Fin dentro do novo modelo é preferível à tentativa de migrar a estrutura antiga, visto que não há demanda de reestruturação de dívidas (refinanciamento) nesse fluxo ([00:15:51](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.fn1b3pupt4mq)).
  - **Integração com API de Contratos**: Renato Filippelli confirmou que a API de BSP Contracts está em processo de adequação para suportar a antecipação da assinatura de contratos, facilitando o alinhamento com a nova esteira de Auto Equity ([00:17:46](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.wuu269itjrkv)).
  - **Estrutura de Análise e Grupos**: O grupo discutiu a estrutura de "análise" e "análise de itens" para garantir compatibilidade com o formato de Auto Fin. A proposta consiste em granularizar os dados em "análise de itens" dentro dos grupos para permitir maior flexibilidade e alinhar com as validações de tela existentes ([00:18:40](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.hs9e9hme8vf9)).
  - **Representação de Dados no Evento de Step**: Aurelio Saraiva sugeriu que o orquestrador não deveria replicar toda a informação no evento, mas apenas o identificador da análise e o motivo do cancelamento, mantendo o payload simplificado ([00:24:17](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.b5n7i4auspgr)).
  - **Consultas do Orquestrador vs. Dados Voláteis**: Marcelo Rodrigues (Marcelinho) expressou preocupação quanto à volatilidade dos eventos de "step", sugerindo que o orquestrador poderia realizar chamadas (gets) para buscar informações atualizadas da análise, preservando a independência do orquestrador em relação aos eventos ([00:26:55](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.yyzbrfoxanw0)).
  - **Monitoramento de Alterações de Dados**: Aurelio Saraiva e Marcelo Rodrigues (Marcelinho) apontaram a complexidade de gerenciar alterações de dados em sistemas externos, como Persa, e como o orquestrador deve reagir para reabrir passos (steps) sensíveis sem conhecimento profundo das alterações internas ([00:31:04](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.vleznmw2wzux)).
  - **Fluxo de Upselling e Limites**: O grupo abordou o cenário de alteração de condições da proposta pelo cliente (ex: aumento de valor). Foi definido que tal ação exige um reprocessamento completo de políticas de crédito e limites, tratando a situação como um sinal especial para o orquestrador ([00:34:01](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.5192lvabxwze)).
  - **Validação e Ownership na LAP**: Mateus Alcova apresentou a implementação de validação de propriedade (ownership) na LAP através de um interceptador no Creditas Lab. Aurelio Saraiva recomendou a centralização dessa lógica para garantir consistência e evitar que cada widget implemente sua própria validação ([00:37:30](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.2ljhvpkd7sdx)).
  - **Arquitetura de Segurança e Autorização**: Houve uma discussão sobre aplicar controles de autorização e autenticação de forma macro (via Spring ou bibliotecas de segurança), em vez de aplicar a lógica manualmente em cada serviço, buscando padronizar o acesso a dados sensíveis, incluindo casos de garantidores ([00:42:29](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.56pzvobut8ys)).
  - **Abstração de Rotas e Validação**: Aurelio Saraiva orientou Mateus Alcova a abstrair a criação de rotas e mecanismos de validação para evitar falhas humanas na implementação, recomendando a criação de métodos automatizados que garantam a inclusão de proteções em todas as rotas ([00:46:14](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.6ieyyp7ohcad)).
  - **Uso de Sockets para Notificações**: Mateus Alcova e o grupo discutiram a criação de intenções e o uso de sockets para comunicação em tempo real com o frontend, visando substituir soluções mais robustas (como ABLE) que seriam desproporcionais para a necessidade simples de notificar o frontend sobre estados de fluxo ([00:49:23](https://docs.google.com/document/d/1mdohSnhjHMGhHj9RX0hMt9E8vaSDeW92bOZdC8xDd40/edit?ouid=108913238464406425154#heading=h.vnt8c94yrcdb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=PzpMDsAxr5gTx0EFaLJeDxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 22, 2026

## core-component- tech alignment - Transcrição

### 00:00:03

  

**Renato Filippelli:** Boa. Vamos começando, gente.

**Mateus Alcova:** Bora Ja.

**Renato Filippelli:** Cara, eu queria trazer um ponto que a gente tá conversando ali cross produtos, né? Na verdade é mais em contracts. O pessoal tá aí a necessidade de de cancelar eh step, né? cancelar step não, cancela contrato. Eh, eu não sei como isso se aplicaria no orquestrador. Eu queria trocar uma ideia sobre Aurélio, não sei se você tem alguma visão, mas isso afeta diretamente o fluxo da do orquestrador, né, dos steps. Eh, ele cancelando o contrato, eu entendo que a gente vai ter que notificar o orquestrador de alguma forma, né? E hoje ele só escuta o as ações do via step. Nesse cenário, aonde seria, um exemplo, cancelado um um contrato gerado, eh a gente poderia rodar um refluxo de do cliente selecionar a proposta novamente, né? Escolheu a proposta dele novamente. Mas não tá claro para mim como que seria eh essa jornada, sabe? tanto via backoffice ou quanto via autoatendimento do cliente. É, não sei se você tem alguma visão disso.

  
  

### 00:01:23

  

**Aurelio Saraiva:** Eh, cara, também não tá claro ainda, tá? Eu sei que a gente ainda a gente tem o processo de cancelar contrato na esteira atual, tá? Eh,

**Renato Filippelli:** Ja.

**Aurelio Saraiva:** seria algo que talvez a gente precisaria ter, mas não é uma certeza que a gente precisaria ter, tá? Então assim, por isso que a gente nem tem falado assim, cara, a gente vamos desenvolver o cancelamento de contrato, sabe? Eh, porque se a gente tá falando que a gente tem um processo automatizado, né, a partir do momento da assinatura do contrato, eu vou para orquestrador, o orquestrador já vai fazer o gravame, já vai fazer o desembolso, ou seja, eu não posso cancelar o contrato, eu já fiz o desembolso, né? Eu já fiz o Gravame, né? Qual que é, qual que é a janela a janela de oportunidade que o alguém de formalização teria para cancelar um contrato? Não sei, sabe?

**Renato Filippelli:** Mhm.

**Aurelio Saraiva:** Só tem um processo automatizado. Claro, eh, eu posso cair numa GR zone depois da da assinatura do contrato, né? Mas seria só os casos de governo na do contrato, né?

  
  

### 00:02:30

  

**Aurelio Saraiva:** Então, eh, eu me questiono um pouco ainda em que momento a gente tem esse cancelamento do contrato aí, tá? Eh, mas não é algo que assim, isso na esteira de autoec, tá? P, mas eh quando a gente olha para

**Renato Filippelli:** M.

**Aurelio Saraiva:** autofim, tá? Autofim, a gente tem cancelamento de contrato. Aí sim, tá? Por quê?

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** Eh, uma das primeiras coisas que o cliente faz é assinar o contrato antes mesmo de comprovar renda, antes mesmo de fazer biometria, antes mesmo documentos copia. Eu pego todos os dados, já gero um contrato e o cliente assina. Depois que assina, eu faço o processo ali de eh comprovação de renda, coleta de documento, outras coisas assim que eu posso, dependendo dos valores que eu tô inserindo ou dependendo das análises, eh, eu posso ter que refazer um contrato, eu posso ter que recancelar um contrato e requerar ele novamente por causa que, eh, mudou a renda do cliente ou o cliente mudou a proposta dele no depois da assador do contrato, porque ele descobriu o seguinte, ah, ele colocou a renda de 5.000 e de repente na hora de comprovar ele colocou 10 e a gente ofereceu para olha uma renda de 10.000 você consegue pegar 30% a mais.

  
  

### 00:03:46

  

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** Você quer? Ele pode pegar aí sim. Aí eu tenho o processo de cancelar aquele contrato, tá? Eh, e reemitir um novo contrato em si, tá? Eh, só que aí é isso tá dentro de um processo automatizado e não um processo de backoffice, né? Mas é quase seria quase b também, cara. Da da mesma fou mesmo, né? Quase. Mas assim, mas tem cenário, isso isso ainda tem, tá? Então isso é uma limitação hoje se a gente quiser trazer alta fim.

**Renato Filippelli:** Mas qual que é a questão de negócio? Porque a gente antecipa a assinatura do contrato em alto fim?

**Aurelio Saraiva:** eh comprometimento do cliente, tá? Eh, o contrato não é meramente figurativo, tá? Ele eh enquanto assim, o cliente assinou, não significa que ele tá devendo para acredit que ele tem que fazer elenção, mas o fato dele assinar contrato faz com que ele pare de procurar oportunidade em outras em

**Renato Filippelli:** M.

**Aurelio Saraiva:** outros bancos, né? No caso eu tô falando de de financiamento de veículo, né?

  
  

### 00:05:04

  

**Aurelio Saraiva:** Eh,

**Renato Filippelli:** M.

**Aurelio Saraiva:** e passa a focar em fechar o contrato com acredit e não em ficar procurando Santandé e Taú e tudo mais. Por quê? porque ele já assinou o contrato. Então, eh gera um efeito psicológico aí de eh de comprometimento, mas esse contrato ele só é realmente eh efetivado,

**Renato Filippelli:** efetivado,

**Aurelio Saraiva:** cara,

**Renato Filippelli:** né?

**Aurelio Saraiva:** quando é feito gravando e bolso, tá? Então, por isso que tem esse fluxo aí, tá? Ele já tentaram esse fluxo em em alto refino passado,

**Renato Filippelli:** Вот.

**Aurelio Saraiva:** tá? na esteira na esteira atual,

**Marcelo Rodrigues (Marcelinho):** M.

**Aurelio Saraiva:** mas a esteira atual era um pouco mais complexo esse processo, mas muito provavelmente deve voltar esse tipo de testes aí, uma vez que a gente tem um workflow mais flexível, né, a galera deve voltar a fazer a assinatura do contrato antes.

**Renato Filippelli:** Boa. É. fica mais fácil, né? Auto act no caso, né? Na nova esteira.

  
  

### 00:06:03

  

**Aurelio Saraiva:** Sim.

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** E, Marcelinho,

**Marcelo Rodrigues (Marcelinho):** E aí, bom dia, pessoal.

**Aurelio Saraiva:** tudo bom?

**Mateus Alcova:** Bom dia, Marcelin.

**Aurelio Saraiva:** Eu tava só para dar contexto, né? Tava explicando aqui, cara, que a gente tá falando de contrato, né? Cancelamento de contrato, né? E aí o Renato tava com dúvida como é que isso vai funcionar num orquestrador e e eu tava explicando que eh eu não vejo que se que a gente precisa de cancelamento de contrato. Hoje na esteira atual de auto refim, né, de autoet, né, eu tenho cancelamento contrato porque eu tenho um processo automatizado e dá tempo de eu cancelar. Agora, se eu tenho um processo automatizado, em que momento que eu vou cancelar o contrato? sendo que uma vez que eu assinei o contrato, eu já vou pro gravam, já vou pro desembolso e eu não tenho uma janela de oportunidade para cancelar o contrato,

**Renato Filippelli:** Oi.

**Aurelio Saraiva:** tá? Isso em autoec, tá? Mas aí eu tava explicando que, ok, em autoec a gente não precisa se preocupar agora, né?

  
  

### 00:06:54

  

**Aurelio Saraiva:** Não parece um problema, mas eh quando a gente olha para alto fim, isso é um problema para fim. Por quê? Porque eu preciso assinar o contrato antes de coletar biometria, rodar comprovante de renda, rodar um monte de coisa que eu posso precisar eh interar, fazer vários cancelamentos de contratos e assinatura novamente à medida que eu vou descobrindo mais informações de o cliente, tá? Então algo que a gente não sabe como resolver ainda, né? Então a gente parou aqui,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Aurelio Saraiva:** tá? Dentro desses exemplos aqui,

**Marcelo Rodrigues (Marcelinho):** É,

**Aurelio Saraiva:** tá?

**Marcelo Rodrigues (Marcelinho):** é em auto equity, uma coisa que eu vejo também, às vezes algumas consultas que eles só fazem lá mais para frente, eu acho, e aí dá problema.

**Renato Filippelli:** Bom,

**Marcelo Rodrigues (Marcelinho):** Se bem que é para cancelar mesmo, acho que hoje nem tem, né, quando eh aquele fluxo mais automático, realmente.

**Renato Filippelli:** É, por que que eu trouxe isso?

**Marcelo Rodrigues (Marcelinho):** M.

**Renato Filippelli:** O pessoal de contract, eles estão desenhando o backoffice de contract, sabem ali, né? Então, a gente tem a LAP geral e tem a aba contratos.

  
  

### 00:07:59

  

**Renato Filippelli:** Eles focam muito em cancelar contrato. Eu, esse us case para mim ainda tá bem nebuloso, sabe? qual que é a necessidade de cancelar um contrato. Então, é por isso que eu tô trazendo esse ponto aqui pra gente. Eh, mas eu acho que a ação de cancelar um contrato quando for possível não é a ação principal, né? Na verdade, o cliente ele quer cancelar, ele não quer cancelar o contrato, ele quer alterar uma condição da proposta que isso é uma ação de cancelar um contrato já assinado, né? É um pouco diferente essa.

**Marcelo Rodrigues (Marcelinho):** É, ou às vezes no pagamento da dívida, tipo de algum problema no pagamento, conseguir fazer o pagamento, tal, aí falou: "Putz, e aí no vou paraa frente, como é que faz?" Eu não lembro exatamente o cas, eu acho que vale a gente entender com formalização ali, mas tem uns cenários bem raros assim, não é o comum não. Mas hoje, por exemplo, os fluxos que entram paraa BSP não tem cancelamento, né? Ou aquele fluxo automático, porque a esteira antiga tá naquele fluxo automático, né? BSP que é como é que chama?

  
  

### 00:09:08

  

**Marcelo Rodrigues (Marcelinho):** Pagamento automático, esqueci o nome lá do A de contra.

**Aurelio Saraiva:** За

**Marcelo Rodrigues (Marcelinho):** É, não, o de contract, aquele fluxo de eh BSP contracts, né? Aquele fluxo é automático, realmente você não tem cancelamento lá até onde eu sei.

**Renato Filippelli:** é a nova API deles, eles vão eles vão disponibilizar para as BU fazerem a o gerenciamento disso. tem uma um recurso para cancelar um contrato, sabe?

**Marcelo Rodrigues (Marcelinho):** Hum.

**Renato Filippelli:** Mas antes de desembolso,

**Marcelo Rodrigues (Marcelinho):** Isso. Desembolso. É. Uhum.

**Renato Filippelli:** mas o cliente

**Marcelo Rodrigues (Marcelinho):** É.

**Aurelio Saraiva:** Então,

**Marcelo Rodrigues (Marcelinho):** Então é é nesse

**Aurelio Saraiva:** só que aí eh, só que aí Eu tenho um processo automatizado, sabe? E aí é beleza,

**Marcelo Rodrigues (Marcelinho):** processo.

**Aurelio Saraiva:** só tô pagando dívida, dá dá tempo de eu de eu fazer o processo ainda, mas eh se eu já paguei alguma dívida, eu já não cancela mais esse contrato, né?

**Marcelo Rodrigues (Marcelinho):** Mhm.

**Aurelio Saraiva:** Então tem algumas regrinhas aí eh complexa no processo de cancelamento, mas assim, eh claro, eh tem cenário complexo, né?

  
  

### 00:10:04

  

**Aurelio Saraiva:** Mas o o fato de cancelar um contrato a gente deveria e de alguma forma prever dentro do do workflow, né? Né? Eh, assim, aí que tá,

**Marcelo Rodrigues (Marcelinho):** Sì.

**Aurelio Saraiva:** precisa para agora, não precisa para agora. Tal talvez a gente possa deixar para depois, mas eh em algum momento tem que fazer, né? Ou ter que pensar pelo menos,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Aurelio Saraiva:** né?

**Marcelo Rodrigues (Marcelinho):** É que eu acho que o cancelamento de contrato me parece uma coisa mais de BSP. Aí não sei o que que vocês acham disso. Imagino que o disparo teria que ser primeiro um pedido para eles e se eles confirmarem entrar como sinal no workflow. Ou a gente pode ter alguma regra no workflow para falar não, aqui eu também não quero cancelar para dar essa flexibilidade para bu.

**Renato Filippelli:** Ah, do que você disse ali, pelo menos no backof de contract seria meio que chamar aí direto de contracts cancelando. Se deu tudo certo, é notificado o back end ali e é emitido o evento de step de, sei lá,

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** ejected.

  
  

### 00:11:07

  

**Renato Filippelli:** Aí o workflow e seria sensibilizado com isso,

**Marcelo Rodrigues (Marcelinho):** Isso, isso.

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** Porque me parece mais uma regra de lá de DSP do que nossa. Exatamente. Do fluxo do de alto. Claro, a única regra que a gente tem que validar é eu gerei um contrato no Gancela Raul que eu não gerei, né? Mas tendo essa validação mínima que a gente tá num step que tem um contrato gerado, eu acho que é tudo regra da DSP, né? Eles que vão falar: "Ó, não pode porque já paguei ou não a dívida".

**Aurelio Saraiva:** Mas como é que a gente faria isso dentro do dentro do do workflow, né? a gente criaria uma step lá, tipo cancelar contrato,

**Marcelo Rodrigues (Marcelinho):** Não,

**Aurelio Saraiva:** só que

**Marcelo Rodrigues (Marcelinho):** acho que pode entrar com signal, né? Que nem a gente faz hoje de discard.

**Aurelio Saraiva:** a

**Marcelo Rodrigues (Marcelinho):** Já tem um signal de discard hoje. A LAP foi descartada,

**Renato Filippelli:** Eu

**Marcelo Rodrigues (Marcelinho):** a gente entra com signal e fala: "Opa, então beleza, vou lá e descarto a eu descarto o meu

  
  

### 00:12:01

  

**Aurelio Saraiva:** tá,

**Marcelo Rodrigues (Marcelinho):** workflow.

**Aurelio Saraiva:** mas será que aí a a LAP escutaria os eventos de contract e ela faz o envia o sinal pro orquestrador?

**Renato Filippelli:** acho que seria o Auto L. Escutou o evento de BSP Conts? E aí sensibilizaria

**Aurelio Saraiva:** Então, mas será que será que é esse?

**Renato Filippelli:** Ja.

**Aurelio Saraiva:** Porque a regra de cancelar contrato é independente de produto, né?

**Marcelo Rodrigues (Marcelinho):** É, então

**Aurelio Saraiva:** Teoricamente a LAP conhece o contrato gerado, porque ela tem o o ID do contrato gerado, né? Então, eh, e o o cancelamento contrato diz respeito à LAP,

**Marcelo Rodrigues (Marcelinho):** Então só tem a restão.

**Aurelio Saraiva:** não necessariamente só a aut, né?

**Marcelo Rodrigues (Marcelinho):** Isso é verdade. Só que tem que, eu acho que a gente tem que fazer uma marcaçãozinha porque home passa pelo por BSP, né?

**Aurelio Saraiva:** Não,

**Renato Filippelli:** Ainda

**Aurelio Saraiva:** mas aí mas Rom vai passar, tá?

**Marcelo Rodrigues (Marcelinho):** Ah, ele vai passar ele.

**Aurelio Saraiva:** Vai vai vai ter que passar, tá?

**Marcelo Rodrigues (Marcelinho):** Ah.

  
  

### 00:12:53

  

**Aurelio Saraiva:** O BSP a gente vai trazer para Fintec e ele vai ter que funcionar de forma diferente lá dentro do de BSP,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Aurelio Saraiva:** tá?

**Marcelo Rodrigues (Marcelinho):** entendi. É, me parece fazer sentido aí. Que que você acha aí? Mateus por dentro da laps, né? Já que a gente já tem o conhecimento do contrato, aquela aquele negócio da gente tirar a anemia da Lap, né?

**Aurelio Saraiva:** É, a Lápis já tá deixando de ser anêmica, né? Vai ter bastante coisa

**Marcelo Rodrigues (Marcelinho):** Já tem análise. É, já tem um bocar de coisa.

**Aurelio Saraiva:** já.

**Renato Filippelli:** É, minha dúvida é se bom, eh, mas produto, né, que a gente vai fixar, quem que vai funcionar dessa forma, é só a gente tomar esse cuidado aí. Mas eh não customizar,

**Marcelo Rodrigues (Marcelinho):** conseguir, né?

**Renato Filippelli:** mas hoje a gente tem o Autoe Lance, que é da jornada de autoecut, mas na médio longo prazo a gente não quer ter o act, a gente quer ter um backend para todas as ah os produtos, né?

  
  

### 00:13:49

  

**Renato Filippelli:** Isso poderia tá junto nesse escopo de contrato também, no meu entendimento, sabe?

**Marcelo Rodrigues (Marcelinho):** M.

**Renato Filippelli:** Mas bom, eh, era mais essa dúvida que eu tinha, mas acho que, eh, tá fazendo sentido a nível macro, né?

**Aurelio Saraiva:** Sim, mas eu entendi esse ponto do auto act, tá, Renato? Assim, aí é uma decisão de de vocês, tá? Vocês podem botar no auto acton, né? Começar ali e depois quando a gente for fazer home,

**Renato Filippelli:** Eh,

**Aurelio Saraiva:** a gente pensa em migrar, tá? Mas eh mas é um bom ponto, tá? Porque eh talvez a gente chega à conclusão que autoec long não precisa ser tão específico para autoecet, né? que tudo que eu tenho lá dentro tá funcionando para qualquer produto,

**Marcelo Rodrigues (Marcelinho):** É, então a gente tá caminhando com alguns,

**Aurelio Saraiva:** né?

**Marcelo Rodrigues (Marcelinho):** pelo menos paraa maioria dos sistemas aqui de ter algo genérico e algumas coisas pontuais de produto, né? Algumas configurações localizadas de produto que nem o orquestrador tá assim, a LAP não, a LAP já acho que não chega tá assim

  
  

### 00:14:48

  

**Aurelio Saraiva:** Não, a Lap não tem. A LAP tem restrição pro produto para alguma algumas regras de negócio,

**Marcelo Rodrigues (Marcelinho):** mais Uhum.

**Aurelio Saraiva:** porque a gente não migrou, né?

**Marcelo Rodrigues (Marcelinho):** Mas o orquestrador Fontand tem. E essa abordagem eu me parece aí que tá que são os pró e contras para tudo,

**Aurelio Saraiva:** So

**Marcelo Rodrigues (Marcelinho):** né? Eh, na hora que a pessoa for fazer, ela tem que conhecer um pouquinho de cada, né? Como é que mexe lá no front end, mas aí a gente com o time aqui tá para ajudar nisso, né? Nesse setup inicial aí, porque depois também que tem o formato pronto, vi deslancha, né?

**Renato Filippelli:** Boa. Não, beleza, deu uma clarificada, mas é como não é de uma dor de agora, mas é bom a gente ir pensando ali, principalmente contra as necessidades que o pessoal tá tá trazendo. Aí eu vou vou linkando essas ideias e qualquer coisa eu aviso vocês de novo.

**Aurelio Saraiva:** Tá. E é, esse é um ponto interessante, porque eu tava conversando com o Edu, cara, na semana passada, cara, e, tipo, a gente tinha que ajustar fim, né, em algum momento.

  
  

### 00:15:51

  

**Aurelio Saraiva:** E aí, porque ele tá usando V0 ainda da Lap, né, tá usando um monte de coisa, né? Aí eu tava comentando com assim, cara, eh, se a gente fizer nosso trabalho bem feito aqui em Autocas, é mais fácil eu criar um produto de autofim novo, sabe? Porque teoricamente eh o fluxo é os mesmos, é mais fácil de fim novo do que tentar migrar autofim para pro novo modelo, sabe? E aí assim, o que que impede hoje a parte de cont? Se for analisar, cara, se for analisar, é só isso que ele impede a gente, tá? Porque o restante é é eles teriam que fazer secularização lá de eventos,

**Mateus Alcova:** Так.

**Aurelio Saraiva:** né? Algumas coisas só para notificar os parceiros, né? Coisa que Bitb também estaria fazendo também. Mas eu descontinuaria todo, né,

**Marcelo Rodrigues (Marcelinho):** Existe o focus de restructuring em alto fim?

**Aurelio Saraiva:** de reestruturação. Não é sempre é sempre first

**Marcelo Rodrigues (Marcelinho):** É nenhum, né? É mais fácil ainda.

**Aurelio Saraiva:** long

  
  

### 00:16:52

  

**Marcelo Rodrigues (Marcelinho):** A gente não tem nenhum problema do vínculo ali de base antiga, base nova,

**Mateus Alcova:** Lead form também é extenso,

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Aurélio, ou não?

**Aurelio Saraiva:** passo pelo,

**Mateus Alcova:** A esteira.

**Aurelio Saraiva:** não passa pelo deforme.

**Mateus Alcova:** Ah, tudo tudo via como se

**Aurelio Saraiva:** Vai direto, vai direto pra Person, direto pra Person. Eh,

**Mateus Alcova:** fosse,

**Aurelio Saraiva:** talvez eles até cri alguma coisa em acquisition, mas VIPI só para fazer o registro de como a gente faz lá com consignado,

**Mateus Alcova:** caraca,

**Aurelio Saraiva:** sabe?

**Mateus Alcova:** não tenho. Entendi. Tudo com parceiros mesmo, né? Ah.

**Aurelio Saraiva:** Porque lá na ponta lá e eu tenho um logista, né, que tem os carros para vender e a pessoa vai lá e quer comprar um carro e aí e o logista oferece lá, ó, tenho 10 bancos aqui com essas condições, né? E aí deles é

**Mateus Alcova:** Pô, legal.

**Aurelio Saraiva:** creditas?

**Renato Filippelli:** Cara, na prática, BSP Contra já tá meio que preparado para pra gente antecipar a assinatura de contrato, né?

  
  

### 00:17:46

  

**Renato Filippelli:** Eh, o pessoal vai até fazer inerscing aqui para ajudar a gente a na na esteira nova esteira de autoecit se adequar o widget e as novas APIs ali de contracts. Então tá meio que caminhando para isso,

**Aurelio Saraiva:** É, então, teoricamente a gente consegue, a gente consegue fazer, sabe? O que limita limita a gente hoje é a parte de contract,

**Renato Filippelli:** Orélio.

**Aurelio Saraiva:** né, que tem que ver cancelamento de contrato, né, e recriar. E talvez deve ter mais algumas particularidades pequenas, tá? Que deve ter aí, mas eh não deveria ser muito difícil não de identificar,

**Marcelo Rodrigues (Marcelinho):** E ele já segue na pegada de step.

**Aurelio Saraiva:** tá?

**Marcelo Rodrigues (Marcelinho):** Acho que fica mais fácil. Eles que criaram, né? Sim,

**Aurelio Saraiva:** Sim. E em análises também eles usam também,

**Marcelo Rodrigues (Marcelinho):** consela

**Aurelio Saraiva:** não é? Tipo, se a gente faz isso, a gente a gente mata todo o ecossistema de alto fim praticamente.

**Marcelo Rodrigues (Marcelinho):** de bef,

**Mateus Alcova:** Ah.

**Marcelo Rodrigues (Marcelinho):** né, que a gente vai ter que mexer,

  
  

### 00:18:40

  

**Aurelio Saraiva:** E e então,

**Marcelo Rodrigues (Marcelinho):** vai ter que recriar deles, né?

**Aurelio Saraiva:** mas aí que tá, eles precisam, porque a verdade é a mesma coisa, eles não precisam.

**Marcelo Rodrigues (Marcelinho):** Então, bom

**Aurelio Saraiva:** Que que eles eles estão requerendo lá por causa do por causa da decisão eh que eles não têm um

**Marcelo Rodrigues (Marcelinho):** ponto.

**Aurelio Saraiva:** processo de decisão assistida. Agora, se eu tenho o processo de decisão assistir automatizado aqui, eles vão usar o mesmo.

**Mateus Alcova:** Olha

**Marcelo Rodrigues (Marcelinho):** Então, aí aí tem a ver com aquele ponto que a gente tava comentando eh com o Renato, não sei se conseguir ver, ô Arélio. Eh, tipo da gente mudar.

**Renato Filippelli:** Ia tentar trazer para cá, Marcelinho,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renato Filippelli:** pra gente ver,

**Marcelo Rodrigues (Marcelinho):** boa.

**Renato Filippelli:** mas pode, pode falar.

**Marcelo Rodrigues (Marcelinho):** Não, porque a gente tava conversando sobre isso, né? A gente puxou lá o pessoal de Altofim, né? Eh, e aí a gente perguntou sobre isso, né? Como é que funciona o lado deles?

  
  

### 00:19:24

  

**Marcelo Rodrigues (Marcelinho):** E a gente percebeu que, na verdade, o que eles usam como grup e se a gente pulasse, usasse só o de dentro, que aquele aquele lá de dentro deixasse um grupo, isso aí fica igualzinho.

**Aurelio Saraiva:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Análises análise de item. Então, em vez da gente pular e de e preencher no group, a gente coloca um grupo, pode ser o mesmo nome de step e o analis de itens a gente coloca lá. Aí vai ficar totalmente compatível com funciona a tela deles. Só a questão do grupo ali, não sei como é que fica, porque eles têm validação na tela, né? Então eles poderiam customizar esse jeito de criar os grupos aí, eh, usar analis de itens, né?

**Aurelio Saraiva:** Não, mas a a não sei, eu eu vi eu vi até a mensagem lá que você tinha mandado, né? Assim, eu eu manteria aquele grupo e aquele análise a item do jeito que tá ali, tá gente? Porque assim, por mais que a gente não use, tá, ele, claro, tem a parte dos IDs ali, que eu acho que é importante, né, do dos motivos em alguns pontos, tá?

  
  

### 00:20:27

  

**Aurelio Saraiva:** Mas aquela estrutura ela tá ela tá bem flexível pra gente aceitar qualquer coisa, tá? Porque pensa que aqueles grupos,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Aurelio Saraiva:** tá? Pensa é o seguinte, tá? Eh, imagina que eu tenho uma ficha do cliente, tá? Que acontece muito também em alto fim, talvez, eh, que era um negócio que acontecia, não sei esforço, por isso que existe esse ponto aí, tá? que era, imagina ter flet, aí eu tenho dados pessoais, tá? Dados pessoais é um grupo e aí dentro dele cada campo é um análise item, tá? Aí eu tenho outro grupo, dados de contato. Cada informação, e-mail, telefone, é uma análise IT, tem endereço, é é um grupo. Eu tenho cada campo análise aí, o que que eles faziam lá no se force, né, que eles devem fazer alguma coisa muito similar aqui. Nome, tá OK? Sobrenome, tá OK? E-mail tá OK, contato, tá OK? Eles vão fazendo tipo double check do e aí eles vão marcando, esse item não tá OK, esse tá OK, esse não tá OK, esse não tá OK.

  
  

### 00:21:24

  

**Aurelio Saraiva:** Eles vão fazer um double check de cada um desse desse estrutura aqui, tá? Então, eh eh essa estrutura, de certa forma ela tá flexível pra gente aceitar bastante coisa, sabe?

**Marcelo Rodrigues (Marcelinho):** Угу.

**Aurelio Saraiva:** A gente precisa utilizar ela, cara, a gente não precisa, ela tá flexível, né? Então, por isso que eu eh eu manteria ela do jeito que tá ali, né? Eu só colocaria pra gente ter os motivos claros ali que a gente não tem, porque hoje tá uma trinca de texto, né? Eles colocam o que eles querem lá, né?

**Marcelo Rodrigues (Marcelinho):** Não, então, mas a ideia não era nem tirar, a ideia era manter do jeito que tá a mesma estrutura sem a gente mexer. Mas ao invés da gente preencher o group,

**Aurelio Saraiva:** Пока.

**Marcelo Rodrigues (Marcelinho):** a gente tava falando, ah, vamos colocar o a pendênciazinha no group e não vamos usar o outro, a gente colocaria no grupo o step mesmo e a gente usa o analis de item para manter a mesma leitura que Autofim tem, que o analis de item representa o item micro lá dentro, né? é que hoje a gente tá assim, a gente tá pensando mais pra gente ter um formato para na sequência se a gente precisar, porque hoje realmente é um para um, né?

  
  

### 00:22:31

  

**Marcelo Rodrigues (Marcelinho):** Aquela análise que a gente tem hoje é um para um de step, né? Mas imagina que eu tenho lá análise guarda-chuva de contrato,

**Aurelio Saraiva:** Sì.

**Marcelo Rodrigues (Marcelinho):** que aí vai ter um monte lá dentro. Uma análise de contrato podeciar X steps. Aí que a gente usaria o analyzer de itens e aí sairia de um para um.

**Renato Filippelli:** É a estrutura assim do autofim,

**Aurelio Saraiva:** Tá.

**Renato Filippelli:** eles usam o análisis. Aí o análise do grupo é o que você comentou, renda, documento.

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** E aí o item desse desse grupo é tipo eh inelegível. É o que você comentou. O que o que a gente tá propondo é que a nossa análise ele não é um guarda-chuvão, pelo menos agora ele é renda. Aí o grupo que que vai ser renda. Aí no análise de item que a gente vai vai ter a rejeição ou aprovação, sabe? que aí fica no mesmo modelo que eles usam hoje. E se a gente precisar, como o Marcelinho comentou, ter o guarda-chuva, eh, do mesmo modelo que eles usam hoje.

  
  

### 00:23:26

  

**Renato Filippelli:** O grupo seria renda, aí vai ter documento e aí o item é referente a esse grupo,

**Aurelio Saraiva:** Tá, entendi. Então,

**Renato Filippelli:** né?

**Aurelio Saraiva:** na hora que eu vou salvar perseguir o resultado, eu vou persistir o grupo lá como um bloco renda e o item, né, renda, sei lá, ou sei lá, alguma coisa do gênero. E o resultado lá dentro, né? Ah, para mim tá OK isso aí,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** Isso.

**Aurelio Saraiva:** porque a gente mantém a mesma estrutura.

**Marcelo Rodrigues (Marcelinho):** Exato. É só pra gente descer o nível, né, para analis invés de group, né, que a gente tava propondo

**Renato Filippelli:** Boa. Aí, por que que a gente tá discutindo isso? Porque oador precisa ser sensibilizado.

**Marcelo Rodrigues (Marcelinho):** antes.

**Renato Filippelli:** Então,

**Aurelio Saraiva:** А

**Renato Filippelli:** a gente precisa expor essa informação no step, no evento do steps created. Então a gente vai trazer esse análise análise de item para eh na verdade aí eu não lembro o que que ficou, né? Vai ser é o análise de item para dentro do evento ali como objeto, como lista, né?

  
  

### 00:24:17

  

**Renato Filippelli:** pro steps e o orquestrador conseguir interpretar cada

**Marcelo Rodrigues (Marcelinho):** Aí no evento de step, só que aí a gente aí fiquei até com dúvida nisso.

**Renato Filippelli:** cenário.

**Marcelo Rodrigues (Marcelinho):** Será que vai ser útil de alguma forma a gente ter essa informação lá com o grupo ou sem? Porque a princípio a gente tá pensando num grupo sem o grupo direto analisão.

**Aurelio Saraiva:** Eh, então,

**Renato Filippelli:** Ah.

**Aurelio Saraiva:** mas será que será que a gente não consegue eh A gente não tem um campo lá flexível em step para isso.

**Marcelo Rodrigues (Marcelinho):** Deixa eu ver.

**Aurelio Saraiva:** Se eu não me engano o AutoCT usa para é um campo de string, ele dá para botar qualquer coisa, né? Ele poderia mandar um tipo um Jon B de seralizado ali,

**Mateus Alcova:** Não,

**Aurelio Saraiva:** que autofim faz isso aí.

**Mateus Alcova:** não é um reference sece, alguma coisa assim.

**Aurelio Saraiva:** Se esse o pessoal aí para ser um objeto,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Aurelio Saraiva:** tá?

**Mateus Alcova:** Hum.

**Aurelio Saraiva:** Não necessariamente é uma ID, tá?

**Mateus Alcova:** Normalmente a gente passa muito a dia ali,

  
  

### 00:25:17

  

**Aurelio Saraiva:** fazer é um campo

**Mateus Alcova:** então será que quebra algum contrato? digo assim,

**Aurelio Saraiva:** de string,

**Mateus Alcova:** nosso.

**Aurelio Saraiva:** tá? Não deveria ser,

**Mateus Alcova:** Ah,

**Aurelio Saraiva:** não deveria quebrar,

**Mateus Alcova:** entendi.

**Aurelio Saraiva:** tá?

**Mateus Alcova:** Tá,

**Aurelio Saraiva:** Eh, autoecet e passa autoecket,

**Mateus Alcova:** entendi.

**Aurelio Saraiva:** não, auto refim, tá? Auto refim banda bastante isso aí como objeto, tá?

**Renato Filippelli:** Ah, ele já manda como informação objeto.

**Aurelio Saraiva:** Sim,

**Mateus Alcova:** Ah, legal.

**Marcelo Rodrigues (Marcelinho):** Ah, boa.

**Renato Filippelli:** Só

**Aurelio Saraiva:** ele já ele já mandou ob,

**Marcelo Rodrigues (Marcelinho):** Eu acho que você comentado uma vez.

**Aurelio Saraiva:** tá? Então assim, mas assim, eu tô sugerindo esse ponto, tá? Pense aí se faz sentido a gente usar isso aí,

**Renato Filippelli:** nos

**Aurelio Saraiva:** né? Porque aí eu coloco só o ID da análise e o ID do e um campo com a razão já do cancelamento, né?

  
  

### 00:25:57

  

**Aurelio Saraiva:** Eh, e simplifica ou a gente cria um campo só para ter isso aí, mas eu eu colocaria somente o que é necessário, tá, Renato? Eu não replicaria tudo que todas as informações ali, tá? Talvez criar um análise e às vezes às vezes um negócio muito mais simples, cara. só o ID da análise e o e o a razão do e a razão que deveria tipo eh que o orquestrador deveria lidar,

**Renato Filippelli:** Eh, até pensando nesse ponto,

**Aurelio Saraiva:** sabe?

**Renato Filippelli:** eu tinha conversado com o Marcelinho de o orquestrador fazer o get da análise e aí sim tomar as ações, né?

**Aurelio Saraiva:** Eu

**Renato Filippelli:** Em vez de a gente colocar o essas informações no evento só pelo ID que hoje já vai ser trafegado, o orquestrador vai fazer um get em análises e e pegar essas informações. O que que você enxerga disso,

**Aurelio Saraiva:** não sei.

**Marcelo Rodrigues (Marcelinho):** Mas aí a

**Aurelio Saraiva:** Eu pergunelinho. Como é que tá no orquestrador? Se faz sentido.

**Marcelo Rodrigues (Marcelinho):** gente

**Renato Filippelli:** Marcelinho? No, no,

**Aurelio Saraiva:** De boa pergunta.

  
  

### 00:26:55

  

**Renato Filippelli:** ele fala que na verdade a gente entende ali, o Marcelinho trouxe esse ponto e que vai trazer mais complexidade pro orquestrador, né?

**Marcelo Rodrigues (Marcelinho):** é assim o o por que que eu falei daquilo, né? Pensando, mas se a gente passar, por exemplo, o ID, eu acho que não teria problema. Acho que pelo menos o ID a gente precisa passar no evento,

**Aurelio Saraiva:** É o ID, o ID já tá em referência sof

**Marcelo Rodrigues (Marcelinho):** porque imagina isso,

**Aurelio Saraiva:** já.

**Marcelo Rodrigues (Marcelinho):** mas no porque imagina que o evento ele é ele é volátil, né? Step. Quando eu pego aquele evento no step, ele é volátil. Eu não tenho nenhuma informação. Se eu vou dar um get lá, pode ser que ele já fechou a análise, mudou a análise e aí eu não vou saber, não vou ter a visão lá e aí vai dar

**Aurelio Saraiva:** Não,

**Marcelo Rodrigues (Marcelinho):** problema.

**Aurelio Saraiva:** mas a você porque assim, quando a step é criada, tá? a step de backof ser criada, ela ela não leva ID de análise. Você não não consegue saber isso aí porque quem criou foi orquestrador, né?

  
  

### 00:27:55

  

**Aurelio Saraiva:** Internamente eu vou criar. Quando a análise for concluída, eh, aí sim vai ser criada uma step com ID, ou seja, uma vez que ela foi concluída, ela não é imutável.

**Marcelo Rodrigues (Marcelinho):** Isso. Mas ela ela bota o ID lá, né?

**Renato Filippelli:** O ed da análise.

**Marcelo Rodrigues (Marcelinho):** Esse é o ponto.

**Aurelio Saraiva:** Bota o ID.

**Marcelo Rodrigues (Marcelinho):** Valida análise vai para step.

**Aurelio Saraiva:** Isso. Mas mas o resultado já tá já tá definido já.

**Marcelo Rodrigues (Marcelinho):** Ah, sim. Mas é que o ponto era esse, o se o ID da fluir para step, eu acho que funciona. E o meu problema é se não fluir para step, porque aí eu não tenho como pegar, ó, minha step aconteceu, só que o análisis é vivo,

**Aurelio Saraiva:** Isso é, então, mas o o a step a step de do backoffice concluída,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** ela é gerada somente a partir automaticamente a partir da conclusão de uma análise.

**Marcelo Rodrigues (Marcelinho):** Sim.

**Aurelio Saraiva:** Então é automático. Quando eu dou um approve, dou um reject, ele cria automaticamente, tá?

  
  

### 00:28:45

  

**Aurelio Saraiva:** E aí se eu cancelo a LAP, né, as análises também estão canceladas automaticamente.

**Marcelo Rodrigues (Marcelinho):** É assim, daria para buscar. Qual que é o problema que a gente ia ia ter? A gente ia perder aquela flexibilidade que a gente tem do orquestrador ser totalmente independente, né? de tipo,

**Aurelio Saraiva:** Então,

**Marcelo Rodrigues (Marcelinho):** ele

**Aurelio Saraiva:** mas é, mas eu eu não vejo isso como problema,

**Marcelo Rodrigues (Marcelinho):** não

**Aurelio Saraiva:** tá, Marcelinho? Porque assim, uma eh acho que o orquestrador ele a dependência dele é a LAP,

**Marcelo Rodrigues (Marcelinho):** é

**Aurelio Saraiva:** tá? O que o que eu vejo com problema é se o orquestrador tivesse que consultar outras IPIs,

**Marcelo Rodrigues (Marcelinho):** lope.

**Aurelio Saraiva:** tá? Fora do ecossistema de de long, tá? Ah, vamos vamos consultar o uma decisão lá do de uma política para tomar uma decisão para e isso para mim parece um problema. Por quê? Porque aí eu fujo do eu fjo do universo de da Lap, né?

  
  

### 00:29:36

  

**Marcelo Rodrigues (Marcelinho):** É, a gente já não tá mocando a lápida. A gente tá usando a lápida até naquele teste, né?

**Aurelio Saraiva:** É, já tem pi já inclusive dentro,

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Renato Filippelli:** Cara,

**Aurelio Saraiva:** tá?

**Renato Filippelli:** eu vejo essa forma mais médio longo prazo evolutiva, assim, né? Mais fácil de se convergir. Eh, acho que tem um uma carga um pouco no início, né, pra gente criar estrutura, as filas ali para consultar, né, bater na Mas e aí a gente não se amarra com o trato e fica flexível,

**Marcelo Rodrigues (Marcelinho):** Não.

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** Então tem dois jeitos. Você não precisa nem de fila, você pode usar activity.

**Renato Filippelli:** Então,

**Marcelo Rodrigues (Marcelinho):** usar activity e ele pega ali porque vai ser dentro do louco, ele vai precisar essa informação. Então a gente usa direto

**Aurelio Saraiva:** Nossa, vocês estão me estressando, hein?

**Marcelo Rodrigues (Marcelinho):** activity.

**Aurelio Saraiva:** Nossa, meu relógio tá aqui falando aqui. Estresse, teu estresse tá

**Mateus Alcova:** Ih, ih,

**Aurelio Saraiva:** alto,

  
  

### 00:30:22

  

**Mateus Alcova:** rapaz,

**Renato Filippelli:** eh,

**Mateus Alcova:** é muito bom.

**Aurelio Saraiva:** caramba, acontece.

**Mateus Alcova:** Loucura essa

**Aurelio Saraiva:** er

**Renato Filippelli:** então tá. Tá bom, gente.

**Mateus Alcova:** bom. Não, calma aí. dois pontos aqui. Eles tem mais estresse para mim

**Renato Filippelli:** Obrigado.

**Aurelio Saraiva:** beleza. Desculpa aí,

**Marcelo Rodrigues (Marcelinho):** Acho que funciona.

**Mateus Alcova:** aí.

**Marcelo Rodrigues (Marcelinho):** Então, é, acho que funciona colocar só o ID. Eu tava mesmo nesse nessa dualidade na minha cabeça,

**Aurelio Saraiva:** gente.

**Marcelo Rodrigues (Marcelinho):** putz, o complicado é que você bote bota evento lá, não é escalável. Depois eu quero colocar informação, enfim. Ideal é ele buscar o que ele quer, né? A gente coloca só identificador ali.

**Aurelio Saraiva:** É, é assim, é, e eu não acho que se tiver com a coisa na láp,

**Marcelo Rodrigues (Marcelinho):** Aí eu vou redesenhamente.

**Aurelio Saraiva:** eu acho que não, não é um problema também.

  
  

### 00:31:04

  

**Marcelo Rodrigues (Marcelinho):** Uhum. Boa. É, vou só ver essa questão. Como é que a gente armazena esse identificador e aí associar para fazer essa busca lá? Vou registrar aqui o a

**Renato Filippelli:** Bom,

**Marcelo Rodrigues (Marcelinho):** solução.

**Renato Filippelli:** eu vou eu vou confirmar qual que é o ID de análise e qual campo você tá vindo de fato via evento,

**Mateus Alcova:** Вот.

**Renato Filippelli:** porque tem alguns campos que não estão no created do do Árvoro ali. É só vou confirmar isso, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Valeu. É porque aí fica

**Aurelio Saraiva:** Tá, mas eh até trazendo esse ponto consulta LAP, tá?

**Marcelo Rodrigues (Marcelinho):** redondo.

**Aurelio Saraiva:** E um outro ponto que a gente precisa ver ainda, cara, como é que a gente vai gereniciar no orquestrador é quando a renda da pessoa foi alterada em persa, sabe? Eh, tipo, o que que a LAP conhece da renda da pessoa?

**Marcelo Rodrigues (Marcelinho):** Sim.

**Aurelio Saraiva:** Ela vai saber que mudou a versão da pessoa, sabe?

**Marcelo Rodrigues (Marcelinho):** Como é diferenci

**Aurelio Saraiva:** Mas ela, mas ela não sabe o que que mudou dentro da lap.

  
  

### 00:32:01

  

**Aurelio Saraiva:** ela teria que gerar um DIF para descobrir o que que mudou, tá? Então,

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Aurelio Saraiva:** eh, a gente precisa ver, cara, em algum momento como que o orquestrador vai lidar para reabrir algumas steps, né, eh, caso a renda do cliente mude, porque alguma step é sensível, por exemplo, análise de crédito ou uma proposta do cliente, né?

**Marcelo Rodrigues (Marcelinho):** Угу.

**Aurelio Saraiva:** Tá? Então, só para ter isso na radar também aí que tem esse ponto para pensar também.

**Marcelo Rodrigues (Marcelinho):** Boa. É, é, na minha tesca eu coloquei separado em dois tópicos mesmo. Esse penciamento simples, que a gente já resolve essa parada aqui, né, que a gente tá vendo agora, que tem que fazer. E esse segundo mesmo. Boa. Eu vou, é que eu coloquei como troca de informação já validada como asset, mas na verdade acho que aqui é um pouco além, né? Eh, tipo, como identificar que é o que é o a aquela propriedade, né,

**Aurelio Saraiva:** Sim. É, aí aí talvez entra talvez na mesma situação do do contract, tá?

  
  

### 00:32:53

  

**Marcelo Rodrigues (Marcelinho):** aqui.

**Aurelio Saraiva:** Aí talvez a a acaba sendo assim é uma reação a um sistema externo, né, que eu preciso notificar a láp de alguma forma ou emitir um sinal pro orquestrador, né, de que algo mudou, tá? Então fica aí só para pensar, tá? Mas eu acho que talvez seja o mesmo cenário, tá?

**Marcelo Rodrigues (Marcelinho):** É, eu acho que vai ter coisa na lap e acho que vai ser um pouquinho maior de cadastro, porque tem que ser flexível pro produto, né? Cada produto vai ter sua particularidade ali do que que é um refluxo, né? Não é uma coisa automática,

**Renato Filippelli:** Divertido.

**Marcelo Rodrigues (Marcelinho):** né? Ou vocês vem de outra forma.

**Renato Filippelli:** Acho que renda. Beleza, mas pode ter mais algumas coisas em Person que pode impactar alguma um, algum trigger dessa mesma

**Aurelio Saraiva:** É,

**Renato Filippelli:** forma.

**Aurelio Saraiva:** eu não, eu não acho que seja flexível tanto assim pro produto, tá, Marcelinho? Eu acho que a gente tem steps, né, algumas etapas específicas ali que elas são sensíveis a dados, né? Claro.

  
  

### 00:34:01

  

**Aurelio Saraiva:** Eh, no, teoricamente as step de documento é a mesma para todo mundo. Step de análise de crédito é a mesma para todo mundo, né? É, pode,

**Marcelo Rodrigues (Marcelinho):** Mas é que eu acho que varia um pouco da política às vezes Na política X depende da informação

**Aurelio Saraiva:** pode ser.

**Marcelo Rodrigues (Marcelinho):** Y também. Então essa informação Y também precisa est num payload,

**Aurelio Saraiva:** Uhum.

**Marcelo Rodrigues (Marcelinho):** né? E mas eu entendo que pode ser até um misto disso, né? Um básico para todo mundo, porque vai ser um sinal, não quer dizer que vai fazer alguma coisa, é um sinal que vai entrar lá no orquestrador. Aí o orquestrador da dependem, a pessoa reagir ou não, ela ainda tem um controle sobre isso, né?

**Aurelio Saraiva:** Да.

**Renato Filippelli:** E e qual que é a origem dessa alteração?

**Marcelo Rodrigues (Marcelinho):** Mas boa

**Renato Filippelli:** Pode ser n, pode ser consultor, pode ser autoserviço.

**Marcelo Rodrigues (Marcelinho):** melhor person lápi

**Renato Filippelli:** É, não é em person, né? Tipo, não, mas assim, eh, ele, o cliente,

  
  

### 00:34:47

  

**Marcelo Rodrigues (Marcelinho):** é

**Renato Filippelli:** a informação vai originar, vai ser alterada em pers camadas.

**Marcelo Rodrigues (Marcelinho):** pode

**Renato Filippelli:** O que a gente precisa é talvez conseguir ler essa de perses n

**Marcelo Rodrigues (Marcelinho):** ser

**Renato Filippelli:** momentos aí,

**Marcelo Rodrigues (Marcelinho):** não. Só per pode ser o asset que a placa.

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** Ah, troquei lá a placa. Opa, pode ser o trio, né? Person l asset ou

**Renato Filippelli:** Вот.

**Marcelo Rodrigues (Marcelinho):** application? É, não sei l application acho que não, porque person

**Aurelio Saraiva:** É, L application tá emitindo os eventos já e o poderia já ser usado, né?

**Marcelo Rodrigues (Marcelinho):** é porque aplication é mais dela,

**Aurelio Saraiva:** Porque porque o o evento tem as informações do que que mudou,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** né? Eh, o que o que eu não consigo saber é o que rolou em

**Marcelo Rodrigues (Marcelinho):** É que pode ser,

**Aurelio Saraiva:** Persa.

**Marcelo Rodrigues (Marcelinho):** por exemplo, se eu alterei a condição, mas não sei se a condição poderia gerar alguma coisa, porque ela já tá pré-aprovada, né?

  
  

### 00:35:44

  

**Aurelio Saraiva:** poderia mudar a condição, mas a condição muda o muda o pred.

**Marcelo Rodrigues (Marcelinho):** É

**Renato Filippelli:** Isso é um bom ponto. Hoje a gente não possibilita o cliente alterar a proposta por

**Marcelo Rodrigues (Marcelinho):** exato.

**Renato Filippelli:** puramente falta de fluxo, porque eh a gente não precisaria rodar, isso é uma verdade pergunta, a gente não precisaria rodar políticas se o cliente alterou o prazo ou a quantidade de o valor solicitado, né?

**Marcelo Rodrigues (Marcelinho):** Auto não, já já tá passa, já passou em crédito, já tá aprovado com limite X,

**Renato Filippelli:** Isso.

**Marcelo Rodrigues (Marcelinho):** tudo redondo. Aí nenhuma das outras coisas vai avaliar isso aí. Só só assim, ah, eu queria mais ainda. Essa aqui é a treta, né? Eu queria mais ainda. Se eu queria mais ainda, opa, então manda um elerite aí para ver se você tem dinheiro para aumentar teu limite aí. Como que a gente lida isso na esteira? Você acho que é um desafio aí que é um negócio meio estranho,

**Aurelio Saraiva:** É, mas aí é comprovação de renda,

  
  

### 00:36:41

  

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** né? Eu vou abrir a enteração de renda. Ele manda

**Marcelo Rodrigues (Marcelinho):** Isso. Mas como é que até ficou assim,

**Aurelio Saraiva:** novamente.

**Marcelo Rodrigues (Marcelinho):** ficou na dúvida a tela, como é que a gente vai fazer? E vai ter um botão, enfim, mas é mais assim pra gente conversar sobre a tela agora.

**Aurelio Saraiva:** Não

**Marcelo Rodrigues (Marcelinho):** Mas realmente do ponto de vista de orquestração é simples. Ele emitiu esse evento aí de olha eu quero pegar mais e mas aí seria um evento especial aí,

**Aurelio Saraiva:** sei.

**Marcelo Rodrigues (Marcelinho):** né? Eu fazer um upscello. Isso aí ele tem que reprocessar tudo, limite e tudo. É. É.

**Renato Filippelli:** Tudo bom? Várias puguinhas na na orelha agora pra gente, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** A gente começa a entrar, né? Agora para valer,

**Renato Filippelli:** A gente não,

**Marcelo Rodrigues (Marcelinho):** né? Na a gente fez o caminho feliz, agora

  
  

### 00:37:30

  

**Mateus Alcova:** É, agora

**Marcelo Rodrigues (Marcelinho):** começa.

**Renato Filippelli:** a ideia era a gente resolver com a Orega, mas é isso,

**Mateus Alcova:** começa.

**Renato Filippelli:** faz parte.

**Marcelo Rodrigues (Marcelinho):** Cuidado. Estress aí, ó. Começar a apitar os relógios

**Aurelio Saraiva:** É, então não,

**Renato Filippelli:** Agora o meu relógio tá, tá brincando,

**Marcelo Rodrigues (Marcelinho):** aí.

**Renato Filippelli:** tá pedando.

**Aurelio Saraiva:** o meu tá tá OK agora.

**Renato Filippelli:** Liberou

**Aurelio Saraiva:** Liberou este.

**Renato Filippelli:** estresse.

**Aurelio Saraiva:** Já liberou atenção

**Mateus Alcova:** Muito bom,

**Aurelio Saraiva:** aí.

**Mateus Alcova:** galera.

**Renato Filippelli:** Beleza. Acho que a gente conversou bastante.

**Mateus Alcova:** Eh,

**Renato Filippelli:** Quer falar alguma coisa, Mat?

**Mateus Alcova:** sim, eu queria trazer dois pontos bem rápidos.

**Renato Filippelli:** Desculpa.

**Mateus Alcova:** Vou compartilhar a tela aqui até sobre aquela questão do ownership da Lap lá até o Beno que você tinha ficado em dúvida, né? Eh, aquela questão do frontend

**Aurelio Saraiva:** Tá mudou.

**Renato Filippelli:** ou desconectou alguma coisa.

  
  

### 00:38:11

  

**Mateus Alcova:** Ah, tá.

**Renato Filippelli:** Boa, voltou.

**Mateus Alcova:** Eu eu eu tô mudo. Alô.

**Renato Filippelli:** Não, já estamos chovendo.

**Mateus Alcova:** Ah, então beleza. Eh, então eu queria falar sobre a a questão da Lap,

**Aurelio Saraiva:** Ah,

**Mateus Alcova:** né? o ohiph da lap da pessoa, né? Se aquela lapada pelo fronte é é realmente do usuário. E aí, Aurélio, eh eu criei um o FFY que é legal, né? Ele tem esse pré-hender aqui que, pô, ele vai bater aqui antes de chegar, né, no render da do end point,

**Aurelio Saraiva:** Угуm.

**Mateus Alcova:** ele vai bater ali, vai lá na na Creditas Lab e vê retornar, né, a a o rei de lápis do do cliente, né? Só que aí, cara, eu fiz isso aqui no customer journey web. Aí eu tenho que replicar isso pro widg também, né? pros handpods internos dos dos widigats também. E eu falei, eu pensei comigo ontem mesmo,

**Aurelio Saraiva:** Угуm.

**Mateus Alcova:** tipo, tava refletindo sobre isso aí e talvez, cara, seria uma boa a gente colocar lá no Creditas Lab, o que que você acha?

  
  

### 00:39:19

  

**Mateus Alcova:** Direto em cada método aqui uma validação antes, sabe? Eh, aí ficaria que só que aí que tem, beleza, tem esse ponto de trazer para cá, mas também tem um ponto de tipo, eh, se tá tudo bem, porque isso aqui é um pulling, né? Imagina, eh, isso aqui tem, eh, ocorre esse end point, às vezes ele participa de um pulling, né? Tá tudo bem a gente também ficar requisitando toda hora, tipo, é do cliente, eh, se sim, faz outra request, sabe?

**Aurelio Saraiva:** Cara, pode requisitar quantas vezes for necessário, tá?

**Mateus Alcova:** É,

**Aurelio Saraiva:** Eu acho que se se virar um problema,

**Mateus Alcova:** tá,

**Aurelio Saraiva:** a gente coloca um cash nesse nesse point,

**Mateus Alcova:** tá, faz sentido.

**Aurelio Saraiva:** né? Isso.

**Mateus Alcova:** Eh,

**Aurelio Saraiva:** Acho que se virar problema, a gente tem alternativa que a gente deveria lidar na lap,

**Mateus Alcova:** tá bom. Eh,

**Aurelio Saraiva:** tá?

**Mateus Alcova:** beleza. É mais para porque eu falei, poxa, então eu vou ter que pegar minha alteração, vou ter que colocar no Widgates também.

  
  

### 00:40:16

  

**Mateus Alcova:** Então, talvez faça sentido lá no Creditas Lab mesmo a gente já ter algo centralizado lá e retorna o contrato lá, sabe? Algum código de erro e aqui o BFF retorna um 404. Aí o código de erro eu só sei para logar aqui assim,

**Aurelio Saraiva:** O

**Mateus Alcova:** sabe? Pra gente ter um uma um map disso no data do,

**Aurelio Saraiva:** sea,

**Mateus Alcova:** né? É, fala aí,

**Renato Filippelli:** Esse ponto eu vejo sem uma coisa muito mais Que que isso?

**Aurelio Saraiva:** Угу.

**Mateus Alcova:** Renato.

**Renato Filippelli:** Na minha visão aí vou pedir uma ajuda pro Aurélio. Talvez algum outro componente de autenticação, autorização não deveria pegar esse esse requisito. Aurélio sei lá, a nível de a gente tá colocando,

**Mateus Alcova:** M.

**Renato Filippelli:** injetando nas aplicações, né? Mas dado a um toque de usuário, eh, não teria como a gente fazer uma forma mais geral de ele não ter acesso à autorização em plataforma disso, que não se refere a ele.

**Aurelio Saraiva:** Eh, sim, desde que todos os serviços tivesse controle sobre isso aí, tipo, para eu poderia colocar uma restrição na própria L application, tá?

  
  

### 00:41:30

  

**Aurelio Saraiva:** de que o acesso a ela é somente via token do consultor, ou seja, eu tenho que propagar lá o security conter, assim como eu faço com persa, tá? Eh, e aí eu consigo determinar eh pelo próprio token que chega na na low application se eu poderia ou não ter essa informação aí, tá?

**Renato Filippelli:** Mas isso não seria no authentication library, na Spring, por exemplo, ou eh Microservice Toolit, sabe? Não, de fato na low application. um exemplo que eu tô dando, não projeto, mas

**Aurelio Saraiva:** Mas é, mas é, mas aí entra o ponto que eu assim onde a gente tá prestando essa validação agora é no JavaScript,

**Renato Filippelli:** alguma

**Aurelio Saraiva:** né? Aí eu já não tem aí no caso JavaScript é não usa o o a biblioteca do Cotlin, né? E aí o que que a gente tem?

**Mateus Alcova:** Sim.

**Aurelio Saraiva:** Querido tá lá.

**Mateus Alcova:** É que é que é onde fica as nossas carries aqui, Renato. Opa. Opa. Coloquei o coiso sem querer.

**Marcelo Rodrigues (Marcelinho):** อ

**Aurelio Saraiva:** É.

**Renato Filippelli:** ter um componente mais macro ainda falando de saindo do do Scopo

  
  

### 00:42:29

  

**Mateus Alcova:** Eh

**Renato Filippelli:** Scotlin e saindo via Pong, alguma coisa assim, um plugin.

**Aurelio Saraiva:** Então aí é que tá para via plugin.

**Renato Filippelli:** M.

**Aurelio Saraiva:** Aí o que a gente tem o Crit JWT, ele teoricamente faz esse processo, tá? Eh, mas aí eu tenho que colocar essa restrição na L application, tá? Eh, garantindo a propagação de todo o processo ali, tá? Eh, o problema maior é que assim, OK, long consigo garantir, tá? Mas a gente faz algumas chamadas ali nos wid eem outros componentes que é eu chamo asset, eu chamo trust, eu chamo document,

**Mateus Alcova:** Sim,

**Marcelo Rodrigues (Marcelinho):** Да.

**Aurelio Saraiva:** né?

**Mateus Alcova:** direto nele.

**Aurelio Saraiva:** Eh, e aí acontece, a gente teria que fazer com que todos esses serviços tenha a mesma camada de de autoindicação via CRTAWT, né? Eles têm que fazer essa restrição. Então, eh, é um refecto bem grande aí em várias aplicações. Eu acho que o modelo ideal a gente deveria caminhar talvez para esse cenário, mas eu acho que tem que pensar em como coordenar essa execução,

  
  

### 00:43:35

  

**Marcelo Rodrigues (Marcelinho):** Sim.

**Aurelio Saraiva:** tá? Mas a gente tem camada para isso, tá? Porque a gente implementou isso em PSA, tá? Pessoa tem esse contrato, tá? E é e o mesmo tipo de controle a gente conseguiria aplicar também na nos outros

**Marcelo Rodrigues (Marcelinho):** Então, e eu acho que tem muita particularidade do sistema, porque imagina person,

**Aurelio Saraiva:** componentes.

**Marcelo Rodrigues (Marcelinho):** a lap, na verdade, ela é uma mistura de lap com person para saber qual exatamente você pode ver, porque você vai ter o principal, você vai ter o garantidor, quem pode ver o quê? Eu eu não posso simplesmente para todo

**Aurelio Saraiva:** É, não, mas mas aí nesse caso aí é eu o token que chega tem o ID do usuário,

**Marcelo Rodrigues (Marcelinho):** mundo.

**Aurelio Saraiva:** né? O ID do usuário eu sei qual que é a person, tá? Pela pela person,

**Marcelo Rodrigues (Marcelinho):** Então,

**Aurelio Saraiva:** eu vejo se essa person tá presente dentro de algum participante da da L application. Ou seja, se tá presente,

**Marcelo Rodrigues (Marcelinho):** mas mas aí como é que eu pego o do o

  
  

### 00:44:29

  

**Aurelio Saraiva:** eu eu autorizo a o acesso.

**Marcelo Rodrigues (Marcelinho):** do garantidor? O to ele não é o garantidor, ele não teria acesso na hora de acessar o garantidor,

**Aurelio Saraiva:** É que aí é o garantidão e um um corn case,

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Aurelio Saraiva:** um corn case complexo. A gente não pensou nele ainda, né?

**Marcelo Rodrigues (Marcelinho):** Por isso que eu falo que é mais sistema.

**Aurelio Saraiva:** Vai sim, vai ser

**Marcelo Rodrigues (Marcelinho):** Eu acho que o sistema que tem que autorizar,

**Aurelio Saraiva:** sim.

**Marcelo Rodrigues (Marcelinho):** senão começa essas coisas aí muito doidas aí em cross, né, de plataforma.

**Mateus Alcova:** Entendi. Não. Beleza. Então eu mantenho aqui no por hora, mantenho no Critas Lab. Então acho que é o melhor caminho sim de ter algo centralizado aqui. Outros serviços pode utilizar esses recursos também, né, Aurélio? Bem melhor do que ter centralizado no BFF.

**Marcelo Rodrigues (Marcelinho):** Mas, mas é uma boa provocação, viu, esse negócio aí da cultura. Acho que faz todo sentido, mas aí eh isso aí não faz mais sentido tá na LAP, Mat, tipo a gente fazer essa validação na lap,

  
  

### 00:45:24

  

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** sei lá, nem que a gente passe algum específ

**Mateus Alcova:** é que outros produtos que nem o Arélio falou, eh, requisita direto o outro, a outra pra plataforma tipo asset da vida, sabe? Eh, tem idgat que talvez faça requisição direto para lá,

**Aurelio Saraiva:** por exemplo,

**Mateus Alcova:** né?

**Aurelio Saraiva:** trest, né? Trest ele não chama lá em nenhum momento quando eu vou chamar o front

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Aurelio Saraiva:** end.

**Marcelo Rodrigues (Marcelinho):** entendi.

**Mateus Alcova:** entendeu?

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** Aí tem

**Marcelo Rodrigues (Marcelinho):** então tem que fazer o get.

**Aurelio Saraiva:** Eh, quem tinha que tá fazendo controle de autenticação era trest,

**Mateus Alcova:** as

**Aurelio Saraiva:** mas aí a gente tem que fazer ter que eu vou ter que em todos os serviços fazer esse controle.

**Mateus Alcova:** tá aqui, ó, os contratos, né? tipo as cares, o os esquemas aqui de cada plataforma,

**Aurelio Saraiva:** Ja.

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** Mas eu entendi que você ia fazer no get by current, então a ideia é fazer em todos.

  
  

### 00:46:14

  

**Mateus Alcova:** A ideia é fazer um recurso aqui internamente no Critas Lab, eh, dentro do plataforma Graphical, eh que eu consiga invocar, é uma, uma função, uma factory aqui, talvez que eu consiga invocar nos métodos que eu quero colocar a validação, né? Aí tem um create step, tem um get step, né? Eh, isso aqui da low application, né?

**Aurelio Saraiva:** M.

**Mateus Alcova:** Mas eh aí eu vou indo em cada em cada recurso que os widgets utilizam e vou adicionando, sabe?

**Marcelo Rodrigues (Marcelinho):** Uh.

**Aurelio Saraiva:** Ah, não, pera aí. Entendi. Você vai colocar

**Mateus Alcova:** Tipo um mé, vou chamar um método antes aqui, sabe? Tipo,

**Aurelio Saraiva:** não,

**Mateus Alcova:** ah,

**Aurelio Saraiva:** mas aí não, pera aí. Mas você quer fazer isso?

**Mateus Alcova:** de

**Aurelio Saraiva:** Pera aí. Eh, você quer colocar a restrição dentro do dos itens do platforma

**Mateus Alcova:** tá

**Aurelio Saraiva:** grafical,

**Mateus Alcova:** eh isso, tipo isso. Exato.

**Aurelio Saraiva:** tá? Eh, é,

  
  

### 00:47:10

  

**Mateus Alcova:** Ah,

**Aurelio Saraiva:** eu acho que aí a gente pode gerar problema, tá?

**Mateus Alcova:** hum.

**Aurelio Saraiva:** Porque é usado pelo backoffice.

**Mateus Alcova:** Tá.

**Aurelio Saraiva:** O backoffice não tem esse controle,

**Marcelo Rodrigues (Marcelinho):** É verdade, ele nem ia funcionar.

**Mateus Alcova:** Ah, tá. Ah, tá. Eh,

**Aurelio Saraiva:** tá?

**Mateus Alcova:** eu esqueci de um ponto muito importante. Eh, eu passaria um parâmetro get. Eh, eu passaria um parâmetro para tipo se eu quero validar ou não. Se eu quiser validar e aí ele entra a regra,

**Aurelio Saraiva:** Uhum.

**Mateus Alcova:** entendeu?

**Aurelio Saraiva:** É, então,

**Mateus Alcova:** Mas mesmo assim talvez arriscado,

**Aurelio Saraiva:** mas aí é é a galera vai esquecer,

**Mateus Alcova:** né?

**Aurelio Saraiva:** cara. E eu acho que talvez seja,

**Mateus Alcova:** É.

**Aurelio Saraiva:** tá, ô Mateus, vai ficar duplicada,

**Mateus Alcova:** Tá.

**Aurelio Saraiva:** mas talvez seja melhor a gente duplicar a mesma implementação nos dois, tá?

**Mateus Alcova:** Ah, não.

  
  

### 00:47:50

  

**Mateus Alcova:** Beleza. Acho que é fechou então.

**Aurelio Saraiva:** É. E aí, cara, eh,

**Mateus Alcova:** Aham.

**Aurelio Saraiva:** deixa no share para ser usado pela por tudo, né?

**Mateus Alcova:** Uhum.

**Aurelio Saraiva:** Né?

**Mateus Alcova:** Com

**Aurelio Saraiva:** E aí, só um outro detalhe,

**Mateus Alcova:** certeza.

**Aurelio Saraiva:** cara, eh, se você puder abrir ali onde você tava querendo as rotas lá do da jornada.

**Mateus Alcova:** Certo.

**Aurelio Saraiva:** Isso,

**Mateus Alcova:** Aqui.

**Aurelio Saraiva:** cara, eu vi que assim, tá criando várias rotas aí, tá?

**Mateus Alcova:** Sim. É,

**Aurelio Saraiva:** Eh,

**Mateus Alcova:** realmente se perdeu um pouco aqui.

**Aurelio Saraiva:** isso não, não, o problema não é não, não, acho que não é isso aí,

**Mateus Alcova:** M.

**Aurelio Saraiva:** tá? O problema é que eh esse pré header eh hander aí que você tá colocando de validation aí, tá? Ele tá muito manual, tá? Que que eu acho que tem que fazer? Você tem que pegar esse bloco inteiro do routs aí, tá?

  
  

### 00:48:29

  

**Aurelio Saraiva:** Criar um método, tá? Que cria tudo automaticamente, que eu vou, eu passo só, por exemplo, o PEF, passo outras informações, mas tudo que eu quero como default, ele tá inserido automaticamente, tá? Por quê? Porque alguém vai colocar uma nova rota aí amanhã e a pessoa vai esquecer de fazer o pr

**Mateus Alcova:** Hum.

**Aurelio Saraiva:** header,

**Mateus Alcova:** Ah, entendi. Perfeito.

**Aurelio Saraiva:** sabe? Então assim,

**Mateus Alcova:** Tá bom.

**Aurelio Saraiva:** se eu se eu conseguir abstrair isso aí, sabe que nem lá no no eh no

**Mateus Alcova:** no backofice, né,

**Aurelio Saraiva:** backofice tem um define,

**Mateus Alcova:** que você fez define h lá

**Aurelio Saraiva:** tem um define house lá, tem por ali eu tenho a camada de validação, dentro dele coloquei uma camada de validação de permissionamento que tá tá sendo abstraído, né? Então eh se eu quiser colocar qualquer coisa a mais ali, eu coloco em todas as rotas sem que eu tenho que alterar em todos os locais, tá? Então aqui talvez faça sentido a gente ter um mecanismo muito parecido com isso, tá? Onde eu não dei essa opção,

  
  

### 00:49:23

  

**Mateus Alcova:** Tá bom.

**Aurelio Saraiva:** tá? De de a pessoa

**Mateus Alcova:** Ficou legal.

**Aurelio Saraiva:** esquecer.

**Mateus Alcova:** Beleza, fechado. E aí, eh, o segundo ponto que eu ia trazer e sobre até falei com o Marcelinho, mas eu acho que não é possível, mas eh vejo que vocês acham aí também, né? Só compartilhando mesmo, tá, pessoal? O cada vez mais a gente vai integrar widgets que precisam criar intenção, né? Então são o compromote de renda de e o residência. Pelo fato de precisar criar intenção, a gente vai cada vez mais teres do nosso lado ali na experiência que a gente vai disparar um post para criar a intenção retornar e carregar o widget, tá? Eh, Renato, você lembra que no contador de fluxo lá de benefício, cara, você conseguiu trazer os IDs já antes, né? antes eh, no workflow já com ID, eh, o o ID do contrato bem antes, né? Eh, mas lá não tinha questão de custo, eu acho, né? Ou ou já tinha já, eu não tô tô tentando lembrar.

**Renato Filippelli:** É,

**Mateus Alcova:** É,

**Renato Filippelli:** na verdade a gente usava o campo da step,

  
  

### 00:50:36

  

**Mateus Alcova:** mas é

**Renato Filippelli:** o referência key, code sece, sei lá, como o o ID da plataforma que a gente tá

**Mateus Alcova:** isso,

**Renato Filippelli:** chamando.

**Mateus Alcova:** isso.

**Renato Filippelli:** A gente tá fazendo um pouco diferente aqui,

**Mateus Alcova:** Eh,

**Renato Filippelli:** tá, Mate?

**Mateus Alcova:** não, eu entendo. É bem diferente. Eh, e mas só só avisando desse ponto também, tá? Talvez a gente na experiência a gente tenha que est sempre aliando algum load, alguma coisa assim, porque eh, por exemplo, às vezes vai, a gente quer colocar um skeleton ali em tela, mas aí o widget também colocou um skeleton. Aí ele vai ter uma diferença de skeleton, sabe? Se a gente conseguisse ir nessa mesma linha que você tinha eh conseguiu fazer lá eh em benefícios, seria bem legal, né? Eu já teria o ID ali no step, eu já pr já carregaria o componente, né?

**Renato Filippelli:** É, aqui aqui seria um step intermediário,

**Mateus Alcova:** Mas

**Renato Filippelli:** tá pessoal? Por exemplo, hoje a gente tem o step pending e o a ação dele completa ou rejeitada, né? No em benefícios a gente tem o pending e a gente tem o processing.

  
  

### 00:51:42

  

**Renato Filippelli:** Que que é o processing? É justamente o backend já gerou a intenção ali na trust, enfim, nas plataformas. Esse processo quer dizer que ele fez a intenção com o o ID da de trust e aí ele tem o ID daquela plataforma. pro fica mais fácil porque ele já sabe que ele só precisa carregar o o o componente de trusth, por exemplo. longo prazo. Aí eu não sei se se a gente controlar isso por step faça sentido, porque a gente tem a questão ali do que a gente não fala faz tempo, a a Blai, a não sei como que é o

**Aurelio Saraiva:** O push notification não é o push notification,

**Renato Filippelli:** nome.

**Aurelio Saraiva:** né? Mas é o socket,

**Renato Filippelli:** Isso.

**Aurelio Saraiva:** né?

**Renato Filippelli:** Eh, aí não sei se vale a pena a

**Mateus Alcova:** S

**Renato Filippelli:** gente entendo

**Aurelio Saraiva:** O socket resolveria todos os problemas pra gente não ter que criar isso aí, tá?

**Renato Filippelli:** que sim.

**Aurelio Saraiva:** Beleza, vamos puxar isso na próxima segunda, então.

**Renato Filippelli:** Вот.

**Aurelio Saraiva:** Tá, é assim, não é assim, já já tava tava no radar para resolver isso aí, tá?

  
  

### 00:53:09

  

**Aurelio Saraiva:** Mas é eh tá faltando tempo para para resolver,

**Mateus Alcova:** Perfecto.

**Aurelio Saraiva:** tá? Mas eh a princípio eh deveria ser simples, tá? A gente a ideia é subir uma aplicação nova chamado Socket IO, tá? Então se vocês quiserem dar uma olhada aí, mas é uma um projeto peress, tá? Ele vai,

**Mateus Alcova:** Top.

**Aurelio Saraiva:** ele faz a mesma coisa com o Able, tá? Só que eh a gente não paga e pelo que a gente precisa só notificar coisa assim frontend, é o suficiente que a gente precisa, né? El não precisa de todo trafegar a mensagem criptografada por frontend.

**Marcelo Rodrigues (Marcelinho):** Nossa, caramba, tem

**Aurelio Saraiva:** Sim, é que a gente que a gente contratou o ABL para fazer eh processo de comunicação,

**Marcelo Rodrigues (Marcelinho):** isso.

**Aurelio Saraiva:** né? Então, tinha uma melhor de comunicação, tinha toda a troca de mensagem de WhatsApp, então tudo era eh mensagem de socket que ia e voltava,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Aurelio Saraiva:** né, em real time, né, e-mail,

**Marcelo Rodrigues (Marcelinho):** entendi.

  
  

### 00:54:04

  

**Aurelio Saraiva:** SMS e e as mensagens de WhatsApp, né? Então, as mensagens era tudo trafegada, criptografada, né?

**Marcelo Rodrigues (Marcelinho):** End que nem o WhatsApp, né? O server nem sabe o que que é isso

**Aurelio Saraiva:** Sim.

**Marcelo Rodrigues (Marcelinho):** aí.

**Aurelio Saraiva:** Então,

**Renato Filippelli:** Tá

**Aurelio Saraiva:** só que é só que é um serviço complexo demais.

**Renato Filippelli:** bom.

**Aurelio Saraiva:** Não, não complexo mais, mas ele é robusto demais para um negócio tão simples que a gente quer. Por isso que eu não quis botar o AB, sabe? Porque, cara, a gente tá usando uma bazuca para só mandar um sinal pro

**Marcelo Rodrigues (Marcelinho):** É,

**Aurelio Saraiva:** fon.

**Marcelo Rodrigues (Marcelinho):** e o fato que já é criptografado, TPS já criptografa, é que ele criptografa perante o servidor, né? Tipo, nem o servidor sabe, né,

**Aurelio Saraiva:** Sim,

**Marcelo Rodrigues (Marcelinho):** o que tá trafegando, né? diferente do

**Renato Filippelli:** Boa.

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Mateus Alcova:** Fechou,

**Aurelio Saraiva:** puxa na próxima.

**Renato Filippelli:** Então a gente Valeu.

**Mateus Alcova:** galera.

**Aurelio Saraiva:** Falou,

**Mateus Alcova:** Top.

**Aurelio Saraiva:** gente.

**Mateus Alcova:** Valeu. Valeu,

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Mateus Alcova:** pessoal. Boa semana aí. Ok.

  
  

### A transcrição foi encerrada após 00:54:52

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr