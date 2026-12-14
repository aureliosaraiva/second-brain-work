# **ð Observações**  

 ago. 10, 2026

## **core-component- tech alignment**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=OWNnNWl0ZWIxNG83ZXBsNHRwbnFlamRjdTZfMjAyNjA4MTBUMTIxNTAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?usp=drive_web&tab=t.691tybow9l5k) 

  
  

### **Resumo**

claude://cowork/shared-artifact?uuid=019fed56-aeb3-7342-a5a1-1fa0b5b02ad5

  

Reunião de alinhamento sobre a simplificação do fluxo de orquestração e a migração para o novo widget.  
  
**Simplificação do Fluxo Orquestração**  
O grupo definiu a unificação das etapas de onboarding e geração para reduzir a complexidade. A prioridade estabelecida foca na confirmação da proposta antes da integração total.  
  
**Migração para Novo Widget**  
A transição do legado para o widget de contratos gerenciará internamente os estados de cada etapa. A diferenciação entre leads antigos e novos ocorrerá via etapa de consumidor.  
  
**Monitoramento e Custos Internos**  
Discussões sobre ferramentas de análise indicaram custos elevados com soluções externas. A engenharia avaliará internamente o uso de Redshift para rastreamento de dados e abandono de jornada.

  
  

### **Próximas etapas**

  - \[Renato Filippelli, Mateus Alcova, Marcelo Rodrigues (Marcelinho)\] Revisar Fluxo no Figma: Verificar a integridade do processo de revisão e assinatura no Figma para garantir que não haja erros de fluxo ou lacunas na experiência do usuário.
  - \[Aurelio Saraiva\] Questionar Estrutura de Processos: Questionar outros membros da equipe sobre a estrutura dos processos e a viabilidade da unificação dos passos de orquestração conforme discutido.
  - \[Renato Filippelli\] Alinhar Desenvolvimento: Comunicar a equipe de design e desenvolvimento do BSP Contracts sobre a necessidade de adiar a implementação da tela de resumo para evitar redundância de código e complexidade desnecessária.
  - \[Renato Filippelli\] Criar condicional CJ: Criar condicional no CJ web para direcionar steps legados para o MFE ou para o automatic.
  - \[Renato Filippelli\] Analisar impacto unificação: Analisar se a decisão de unificar as propostas traz algum impacto negativo.
  - \[Marcelo Rodrigues (Marcelinho)\] Discutir integração Segment: Conversar com Ronaldo sobre os problemas de custo e integração do Segment e Mixpanel.
  - \[Renato Filippelli\] Compartilhar informações: Compartilhar a imagem ou informações discutidas sobre os steps com a equipe.

  
  

### **Detalhes**

  - **Visão Geral do Fluxo de Orquestração**: Renato Filippelli apresenta a estrutura visual do fluxo de orquestração, composta por 'onboarding', 'generation', 'signature' e 'confirmation'. O grupo concorda em avaliar a unificação de etapas, visando remover a complexidade de gerenciamento de fluxo de 'contracts' ([00:02:19](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.cvm8sjxrakal)).
  - **Unificação de Onboarding e Geração**: Aurelio Saraiva questiona a separação entre 'onboard' e 'generation', sugerindo que deveriam ser uma etapa única de criação de contrato, uma vez que a integração com SGM deveria ser transparente ao consumidor ([00:04:04](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.fuayk5c8hf8o)). Marcelo Rodrigues (Marcelinho) esclarece que a separação atual existe devido à divisão de responsabilidades entre 'contract onboarding' e a geração por parte da BSP, mas o grupo concorda com a possibilidade de unificar essas etapas ([00:05:34](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.tygkk6qmcu4z)).
  - **Inserção da Tela de Revisão e Edição**: O grupo discute a necessidade de uma etapa de 'review' e 'editar proposta' antes da geração do contrato ([00:06:39](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.7nylg9i2aley)). Aurelio Saraiva e Marcelo Rodrigues (Marcelinho) pontuam que essa tela de confirmação final deve ocorrer antes da criação do contrato para permitir que o usuário valide as informações ([00:07:23](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.uwwuzccqcpef)).
  - **Fluxo de Assinatura e Validação**: Marcelo Rodrigues (Marcelinho) explica que a assinatura é realizada pelo cliente via iframe ou outros canais. A validação dessa assinatura deve ocorrer via backend para garantir a confirmação, sendo necessária para o avanço do processo ([00:09:18](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.eipmz8jzr6et)). O consenso é que o sistema deve focar na confirmação ('confirmation') como prioridade, pois ela valida que a assinatura foi processada ([00:10:09](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.2hvdsj8g07pw)) ([00:12:45](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.se9r2jguktx)).
  - **Processos de Desembolso e Débitos Veiculares**: Renato Filippelli e Marcelo Rodrigues (Marcelinho) discutem etapas atômicas como desembolso e débitos veiculares, que compõem o processo de assinatura ([00:13:42](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.jumldjod7x6w)). Aurelio Saraiva sugere que, embora esses processos sejam obrigatórios, não devem aumentar a complexidade da arquitetura atual, mantendo processos menores e atômicos ([00:15:31](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.my2cg3y7sfdl)).
  - **Sincronização de Empréstimos**: Marcelo Rodrigues (Marcelinho) aborda a necessidade de um sinal síncrono do 'onboarding' para completar a etapa de empréstimo ('loan') ([00:17:19](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.jpykgukbt8cb)). O 'orquestrador' deve aguardar a confirmação das APIs de 'contracts' para emitir o status de 'completed' ([00:18:27](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.y7wnzojjo0o1)).
  - **Análise de Experiência e UI (Figma)**: Mateus Alcova, Renato Filippelli e Marcelo Rodrigues (Marcelinho) analisam o Figma para verificar a consistência da jornada web, incluindo a 'proposta com débitos' e a 'tela de confirmação' ([00:19:42](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.8j1xy9tfdljq)) ([00:21:34](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.1rqxw5m3fpbk)). Identificam que a jornada está em fase de adaptação para o novo design system ([00:20:34](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.ee6ablyokamh)).
  - **Migração para o Widget de Contracts**: Renato Filippelli reforça a intenção de migrar da estrutura MFE (legado) para o novo widget de 'contracts' ([00:22:22](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.r7g6x1m9cyj)) ([00:27:41](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.65mn59fzqnat)). O novo componente gerenciará internamente os estados de cada etapa, eliminando a necessidade de lógica de fluxo fora do componente ([00:26:46](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.g7pl30xhz7yv)) ([00:28:41](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.cotsuj7podw1)).
  - **Estratégia de Rollout e Diferenciação de Leads**: Renato Filippelli explica que a identificação entre fluxos legados e novos ocorrerá via etapa ('step') de 'customer'. Leads antigos continuarão utilizando o MFE, enquanto novos leads serão direcionados ao novo widget, sendo uma transição temporária até a completa refatoração ([00:29:41](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.tm1kd95ah67x)) ([00:31:44](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.5bp9toyj5qh8)).
  - **Confirmação de Proposta e Separação de Contextos**: O grupo concorda em focar na entrega da confirmação de proposta antes da integração total com os novos steps de 'contracts' ([00:35:22](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.lbepe6pelbrf)). Renato Filippelli esclarece que a prioridade é a confirmação de dados da proposta e não a edição em si nesta fase inicial, permitindo um lançamento faseado ([00:36:23](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.ghf1dbex0x1g)).
  - **Gerenciamento de Steps e Ferramentas de Analytics**: Marcelo Rodrigues (Marcelinho) levanta preocupações sobre o acompanhamento de usuários que abandonam a jornada (taxa de drop) ([00:40:30](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.ayp1vm7z915)). Aurelio Saraiva argumenta que o orquestrador deve servir ao processo, mas o rastreamento comportamental de abandono de tela deveria ser tratado por ferramentas de análise e não diretamente pelo orquestrador ([00:39:36](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.dgd8x7aime3d)) ([00:41:15](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.nnns252hmpt9)).
  - **Custos e Infraestrutura de Monitoramento**: A discussão encerra com frustração sobre os custos das ferramentas de monitoramento atuais, como o Mixpanel. Marcelo Rodrigues (Marcelinho) e Aurelio Saraiva sugerem que, se as ferramentas externas forem excessivamente caras ou limitadas, a engenharia deve considerar soluções internas, como o uso de Redshift, para analisar esses dados de forma mais eficiente ([00:43:07](https://docs.google.com/document/d/1jABJZJJzqOR9MLNeQLtAnTl852cuNRZ9ld0mv5Tyo4E/edit?ouid=108913238464406425154#heading=h.p2thgn3uhhhf)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=IOUAu7JacDhu0Nbk5LC9DxIOOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 10, 2026

## **core-component- tech alignment - Transcrição**

### **00:01:01**

  

**Mateus Alcova:** E aí, Nat? Bom dia, mano.

**Renato Filippelli:** Beleza.

**Mateus Alcova:** Beleza.

**Aurelio Saraiva:** E aí, pessoal?

**Mateus Alcova:** E a bom dia.

**Aurelio Saraiva:** Bom

**Renato Filippelli:** Hello.

**Aurelio Saraiva:** dia.

**Mateus Alcova:** Marcelinho, bom dia.

**Aurelio Saraiva:** Talvez eu desapareça por minutos aqui,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Aurelio Saraiva:** tá? Eu tenho que gerenciar o bebê.

**Mateus Alcova:** Beleza. Da hora.

**Renato Filippelli:** p\*\*\*\*, deixa eu ver o Renan. Acho que não vai entrar, né? Eu queria trazer um ponto, mas é mais focado ali no no orquestrador em contracts, mas eu queria ver de vocês. Vocês têm alguma coisa mais urgente que tá pegando por aí? Aí a pergunta que eu faço é pro Mat ou talvez o Aurélio ou o Marcelinho.

**Aurelio Saraiva:** Não, não tem nada urgente não.

**Mateus Alcova:** É, aqui do meu lado também acho que não.

**Marcelo Rodrigues (Marcelinho):** É assim de urgente, não. Eu queria ver só um detalhe depois que eu tava falando com com o Ronaldo de uma ideia ali da se faz sentido a gente colocar nos steps.

  
  

### **00:02:19**

  

**Marcelo Rodrigues (Marcelinho):** Vamos nesse aqui

**Renato Filippelli:** Boa. a gente tá tocando inersc, na verdade, o pessoal de contracts tá tocando inersce pra gente se adequar aos steps do

**Marcelo Rodrigues (Marcelinho):** primeiro.

**Renato Filippelli:** orquestrador e também a nova estrutura de contracts pra gente tirar eh a responsabilidade de contracts de gerenciar o fluxo, né? E eu só queria dar uma repassada para ver se a gente tá falando a mesma, estamos eh usando o conceito certo ali do orquestrador e as steps de

**Aurelio Saraiva:** F

**Renato Filippelli:** contracts, tá? Então, na prática, o que que a gente tem aí? Eu vou fazer um depar aqui, Marcelinho. Você puder me ajudar, eu vou colocar num esquema mais visual, tá? A gente vai ter control boarding automatic generation signature confirmation

**Mateus Alcova:** Caraca, vai ter bastante, hein? Caraca.

**Renato Filippelli:** Sim.

**Marcelo Rodrigues (Marcelinho):** É, vamos bocar de coisa.

**Renato Filippelli:** Beleza. Então são esses.

**Marcelo Rodrigues (Marcelinho):** Isso é a visão futura, né?

**Renato Filippelli:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renato Filippelli:** Aí desses que que a gente tem basicamente então o orquestrador, né,

  
  

### **00:04:04**

  

**Aurelio Saraiva:** Так.

**Renato Filippelli:** que vai emitir esses eventos e eles são encadeados dessa forma. Então vamos pensar primeiro umbarding ter que rodar para depois rodar o generation, né?

**Aurelio Saraiva:** Qual que é a diferença do onboard pro

**Renato Filippelli:** onboard gera o platform ID lá em contract

**Marcelo Rodrigues (Marcelinho):** É que tem um, é porque as coisas são assíncronas lá dentro do de contracts. Esse daí só gera o plataforma ID e não faz o processamento. Aí a gente manda gerar o contrato depois.

**Aurelio Saraiva:** Certo.

**Marcelo Rodrigues (Marcelinho):** Mas é é um bom ponto porque assim é como funciona hoje, né? Acho que vale a gente entender se isso faz sentido lá. Era mais por necessidade, eu acho que de de como funciona cont do que exatamente do nosso lado.

**Aurelio Saraiva:** É, então é porque para mim poderia ser uma etapa só, né? E aí autoex long que deveria gerenciar champi seja assim, esperar o resultado e completar o processo, né? Porque senão aí a gente tá vazando eh uma uma complexidade de conta que para dentro do orquestrador. E é assim, e não existe uma etapa eh de on board e generator, sabe?

  
  

### **00:05:34**

  

**Aurelio Saraiva:** Existe uma etapa criar

**Marcelo Rodrigues (Marcelinho):** Isso É, é porque hoje a gente, eu tava lembrando,

**Aurelio Saraiva:** contrato.

**Marcelo Rodrigues (Marcelinho):** a gente fez assim hoje porque tem duas responsabilidades, o contract on boarding é nosso e o cont generation hoje é de BSP. Então por isso que a gente quebrou em dois.

**Aurelio Saraiva:** Uhum. Não, não alerta é pra gente unificar isso aí,

**Marcelo Rodrigues (Marcelinho):** Acho que a gente pode juntar mesmo isso.

**Aurelio Saraiva:** tá? Porque só deveria ter uma etapa chamado, cara, criar contrato, né?

**Renato Filippelli:** É, acho que eu lembro aqui, é, de fato, são dois duas ações dentro do contexto lá de contract e assinatura, né? O generation, contract generation, eh, se eu não me engano, é a criação do contrato em si, então eles chamam SGM no final das contas. Então, a primeira é integração com BSP contract e segunda integração com o SGM. É falando mais técnico, né?

**Aurelio Saraiva:** É, mas aí que tá,

**Renato Filippelli:** Так.

**Aurelio Saraiva:** mas a integração com SGM deveria ser transparente para quem tá consumindo, né?

  
  

### **00:06:39**

  

**Marcelo Rodrigues (Marcelinho):** Isso eu acho que eu acho que assim, a não ser que a gente tenha alguma diferença na tela, sabe? Porque a gente tem que lembrar também daquela questão da experiência hoje que a gente é isso que é complicado, né? tem um misto de coisas, como eu acho que tudo esse desenho aí realmente dá para ser unificado, porque a gente vai trazer inclusive a tela de em uma nova step, né? A tela de review.

**Mateus Alcova:** Review, editar proposta, você fala, Marcelinho, e não review, né?

**Marcelo Rodrigues (Marcelinho):** Isso,

**Mateus Alcova:** Editar proposta,

**Marcelo Rodrigues (Marcelinho):** review e editar proposta,

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** né? Ah, não,

**Mateus Alcova:** Review fica com eles lá.

**Marcelo Rodrigues (Marcelinho):** review acho que é dentro da geração,

**Mateus Alcova:** É, fica com o widget lá

**Marcelo Rodrigues (Marcelinho):** então não,

**Mateus Alcova:** ainda.

**Marcelo Rodrigues (Marcelinho):** mas aí a gente tem um problema, a gente vai ter que rever. É a mesma tela.

**Mateus Alcova:** Ah,

**Aurelio Saraiva:** É essa essa etapa dentro do ilover.

**Mateus Alcova:** tá.

**Aurelio Saraiva:** Ela não vi

  
  

### **00:07:23**

  

**Marcelo Rodrigues (Marcelinho):** Isso,

**Mateus Alcova:** O review, né? A confirmação você fala, legal,

**Marcelo Rodrigues (Marcelinho):** isso é porque vai ficar uma tela só única nossa,

**Mateus Alcova:** cara.

**Aurelio Saraiva:** isso.

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** né? Aí você tem a opção de editar.

**Aurelio Saraiva:** Inclusive aquela tela ali,

**Marcelo Rodrigues (Marcelinho):** É

**Renato Filippelli:** Ja.

**Aurelio Saraiva:** ela pode estar sendo construída assim antes de gerar contrato, né? Tipo uma confirmação final antes de gerar o contrato final.

**Marcelo Rodrigues (Marcelinho):** isso. Bom ponto. Era o que a gente tava inclusive falando aqui, deveria ser antes desse onboarding aí, né? que na verdade a gente vai unificar vai ser só contentation.

**Aurelio Saraiva:** Tá. Acho que a genteou o Renato do

**Renato Filippelli:** É, acho que são dois assuntos, gente.

**Aurelio Saraiva:** foco.

**Renato Filippelli:** Eh, de fato, a gente precisa ver a parte de revisão que vai sair do contexto de BSP, mas aqui é a etapa de a gente se adequar ao fluxo de BSP, como é hoje, tá?

  
  

### **00:08:07**

  

**Aurelio Saraiva:** Tranquilo.

**Renato Filippelli:** Então,

**Aurelio Saraiva:** Eu vou questionar os outros ainda, tá? Mas aí pode seguir, tá?

**Renato Filippelli:** tá bom.

**Aurelio Saraiva:** Lembrar de anotar aí.

**Renato Filippelli:** Então, aqui a gente tá entendendo que possivelmente a gente pode unificar e o autoactencia, né?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** Unificar no na camada de orquestrador etapa maco. Beleza? Então beleza, a gente fez originação ali em BSP, gerou os plataformas di, aí entra o componente de de BSP do Idit, né, que aqui o cliente vai dar o a solicitação de assinatura. Então, eh, pensando nesse cenário que aí agora entra, acho que os dois de fato Co? Eh, ele vai solicitar assinatura aqui com base em

**Marcelo Rodrigues (Marcelinho):** Isso. Então é que é complicado que são duas tarefas.

**Renato Filippelli:** quê?

**Marcelo Rodrigues (Marcelinho):** Uma coisa a tarefa de do front end a gente coletar.

**Renato Filippelli:** Então, mas isso aqui que é na

**Marcelo Rodrigues (Marcelinho):** Esse aí é do usuário.

**Renato Filippelli:** prática?

**Marcelo Rodrigues (Marcelinho):** É a assinatura coletada pro usuário.

  
  

### **00:09:18**

  

**Renato Filippelli:** Ah, tá bom.

**Marcelo Rodrigues (Marcelinho):** Eu gerei o contrato.

**Renato Filippelli:** Não, beleza.

**Marcelo Rodrigues (Marcelinho):** O o cliente assina. Isso aí o cliente assina.

**Renato Filippelli:** É o iframe aí.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Aurelio Saraiva:** independente assim,

**Marcelo Rodrigues (Marcelinho):** isso,

**Aurelio Saraiva:** tipo, essa é uma etapa do cliente, eh, é uma etapa que o cliente precisa confirmar, sabe? Pode ser, pode ser eh pode ser sair do site da experiência da da

**Marcelo Rodrigues (Marcelinho):** isso.

**Aurelio Saraiva:** Creditas, pode ser via chatbot, sei lá, pode ser via papel, não

**Marcelo Rodrigues (Marcelinho):** Exatamente.

**Aurelio Saraiva:** importa.

**Marcelo Rodrigues (Marcelinho):** É assinatura, né? É, o objetivo é assinatura.

**Renato Filippelli:** Boa.

**Marcelo Rodrigues (Marcelinho):** Só que aí que que acontece hoje? Aí é um ponto que vazou ali até pro nosso orquestrador, né? A gente não pode dar sequência se a gente não tiver uma confirmação back end.

**Aurelio Saraiva:** Угуm.

**Marcelo Rodrigues (Marcelinho):** A gente não confirma no back end. Então tem um sinal de validação lá do back endook da Click falando: "Olha, realmente ele assinou".

  
  

### **00:10:09**

  

**Marcelo Rodrigues (Marcelinho):** Uma coisa é o cliente assinou, outra coisa é o Sim, vi que está assinado. É meio que uma validação que assinatura foi feita.

**Aurelio Saraiva:** OK. Tá. Então é por isso que tem esse a signatura do cof,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** Então, esses dois são em paralelos,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** né?

**Marcelo Rodrigues (Marcelinho):** Então não,

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** primeiro você tem que gerar, depois assinar. Ah, sim, sim. Desculpa. É, vai ser em paralelo. Eu acho que a gente nem precisa olhar. A proposta lá inicial eh, que foi colocada era: "Ah, vamos olhar contract signature e confirmation". Não precisa, pode olhar só o confirmation. Talvez a gente olhar só o contract signat your customer. Se passou 10 minutos e não veio a confirmação automática, eu abri um bug só. Mas do ponto de vista de processo eu já posso avançar se eu tiver o confirmation automatic.

  
  

### **00:10:59**

  

**Marcelo Rodrigues (Marcelinho):** Precisa ficar e e os dois, entendeu?

**Aurelio Saraiva:** Угу.

**Renato Filippelli:** Mas Aí, como que fica o gerenciamento da, é que a gente tá confundindo, né? O gerenciamento dos fluxos no fronte. Eu acho que essa etapa é muito muito focado sobre isso,

**Marcelo Rodrigues (Marcelinho):** Ele fica em cima desse. Isso. Essa etapa existe para isso,

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** né? Para mostrar o Idget. E aí, tanto no conversacional também, de repente ele tá no WhatsApp, olha,

**Renato Filippelli:** Eu

**Marcelo Rodrigues (Marcelinho):** tá aqui teu contrato, assina aí. Ele inicia essa conversa.

**Renato Filippelli:** acho que a gente em algum momento a gente vai precisar aí, não sei se é isso que você tava conversando com o Ronaldo, mas o que eu tenho em mente, eh, step com statutus

**Aurelio Saraiva:** M.

**Renato Filippelli:** skiped,

**Marcelo Rodrigues (Marcelinho):** Skip.

**Renato Filippelli:** mas eu vou deixar isso aqui para um para um próximo debate pra gente conversar.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renato Filippelli:** Acho que é um pouco lincado que acho que é um pouco lincado o que você ia trazer com do Ronaldo.

  
  

### **00:11:55**

  

**Renato Filippelli:** Não sei, não tenho certeza. Mas desculpa

**Marcelo Rodrigues (Marcelinho):** É, o do Ronaldo era até outro, era pend,

**Renato Filippelli:** eu,

**Marcelo Rodrigues (Marcelinho):** mas aí era uma dúvida, a gente ver depois aí.

**Renato Filippelli:** tá? Já, vou deixar notado aqui.

**Marcelo Rodrigues (Marcelinho):** É pendem, não, tipo, tipo um duem assim da vida. Mas enfim, a gente vê que era um propósito que você fez

**Renato Filippelli:** Boa. Tá. Eh,

**Marcelo Rodrigues (Marcelinho):** antes.

**Renato Filippelli:** aí você tá comitando, Marcelinho. Se recebesse automatic, ele força, ele pula a etapa do de cima. Ele é o principal. Ele pode matar dois steps. Seria isso?

**Marcelo Rodrigues (Marcelinho):** Não é que assim, mecanicamente o que que vai acontecer? O de baixo, a confirmação só vai vir depois que o cliente assinar. Isso mecanicamente falando, aquele que sai não vai mandar o web pra gente confirmando que assinou se o cliente não assinou.

**Renato Filippelli:** Mas o cliente pode ter assinado por outro canal.

  
  

### **00:12:45**

  

**Marcelo Rodrigues (Marcelinho):** Isso pode ter assinado por outro canal, mas mesmo assim qualquer canal que seja assinatura, ele deveria completar isso aí.

**Renato Filippelli:** Tem que confirmar.

**Marcelo Rodrigues (Marcelinho):** Mas enfim, assim, a gente pode usar só a caráter de tem algo errado, tipo, o cliente já assinou e a confirmação não veio. A Click comeu bola, por exemplo. Eu acho que a gente pode olhar só para esse sentido. Olha, ficou 10 minutos aqui, a Click mandou pra gente e o cliente já assinou. Opa, levanta a mão porque tem um bug. Mas do ponto de vista do processo, o que interessa pra gente é a confirmação, né? Eu só precisaria olhar a confirmação. Se tá confirmado, eu já sei que o de cima tá lá. Não preciso aumentar a complexidade,

**Renato Filippelli:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** Ó o a estagiária aí.

**Aurelio Saraiva:** Observando para ver se tá tudo certo.

**Marcelo Rodrigues (Marcelinho):** aqui.

**Mateus Alcova:** Ah, que legal.

**Renato Filippelli:** Então, na verdade, esse, se chegar esse na eh

  
  

### **00:13:42**

  

**Aurelio Saraiva:** อ

**Renato Filippelli:** prioridade em questão de processo, né? Ou seja, não depende do que ele é mais forte, ele é mais prioritário,

**Marcelo Rodrigues (Marcelinho):** Exato. Já confirmado avança.

**Renato Filippelli:** tá? Aí na sequência, esse aqui pode ser junto, a gente vai dar uma olhada. Esses são duas etapas que se esse chegar, em teoria pode passar e aí o orquestrador vai gerar outra de fato, né? Deixa eu colocar uns pontos aqui. Esse aqui tá fazendo sentido não ficar assim. E aí vem o terceiro que é o processo do automático. Então tem assinatura, a gente vai fazer esse chance e tem tem algumas coisas dentro dele, se eu não me engano é desembolso, débitos.

**Marcelo Rodrigues (Marcelinho):** e que, né? Acho que acho que tá junto, acho, né? Sei se é junto que mais e

**Renato Filippelli:** K.

**Marcelo Rodrigues (Marcelinho):** que e débitos veiculares, né?

**Renato Filippelli:** Ah.

**Marcelo Rodrigues (Marcelinho):** E ah, boa. Esse é mesmo é o dbitro desembolso. E aí já tem até gravando né?

  
  

### **00:15:31**

  

**Renato Filippelli:** Bravando. Eu acho que é em

**Marcelo Rodrigues (Marcelinho):** É que aí é Luan o gravam. Acho que é antes, não

**Renato Filippelli:** longo.

**Aurelio Saraiva:** Não é eh porque assim para o gravando é obrigatório para fazer o

**Marcelo Rodrigues (Marcelinho):** vai?

**Aurelio Saraiva:** desembolso. Quer dizer, eh, em alguns casos não, mas eh no geral é o gravando

**Renato Filippelli:** Então, numa atacada só, a gente tem tudo isso,

**Marcelo Rodrigues (Marcelinho):** Sim,

**Aurelio Saraiva:** primeiro.

**Renato Filippelli:** mas em

**Marcelo Rodrigues (Marcelinho):** porque ele é ele é indivisível,

**Renato Filippelli:** teoria

**Marcelo Rodrigues (Marcelinho):** né? A partir de hora que eu falo não pode pagar o cliente, ele vai ter que fazer esses todas essas coisas

**Renato Filippelli:** aí uma dúvida mais pro Aurélio.

**Marcelo Rodrigues (Marcelinho):** aí.

**Renato Filippelli:** Isso a gente você entende que a gente deveria quebrar Aurélio questão de contracts

**Aurelio Saraiva:** contrax que deveria quebrar, tá? A gente deveria ter processo mais eh eh menores,

**Renato Filippelli:** para cada um, né?

**Aurelio Saraiva:** sabe?

  
  

### **00:16:19**

  

**Aurelio Saraiva:** Menores e e atômicos, né?

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** A gente deveria poder conseguir orquestrar isso aí também, tá? Mas assim, eu não colocaria isso nessa etapa, nesse momento aí, tá? Eu, beleza, ó, simplificaria, tá?

**Marcelo Rodrigues (Marcelinho):** É verdade, né? Pode ter algum produto aí na mudo.

**Aurelio Saraiva:** É assim, por eh assim, no geral, um veículo sem débito, o a primeira coisa que tá acontecer é o gravâ depois o desembolso, tá? Mas aí que a gente olha alguns casos, por exemplo, t\*\*, eh, o pessoal já sai do desembolso antes de completar o gravâmet, ou seja, eu tô mudando. Ou seja, teoricamente dentro do dentro do código de cont ali ou do banquinho, eu tenho uma eu tenho um if, uma regra de negócio que é de acordo com o fluxo do cliente, então deveria est sendo orquestrado também, né?

**Marcelo Rodrigues (Marcelinho):** pela BU,

**Aurelio Saraiva:** Mas é,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** mas eu não aumentaria a complexidade agora, não, tá?

**Renato Filippelli:** Beleza?

  
  

### **00:17:19**

  

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Renato Filippelli:** E depois tem um step de low

**Marcelo Rodrigues (Marcelinho):** Esse aí é só eles fazer um post lá

**Renato Filippelli:** burging.

**Marcelo Rodrigues (Marcelinho):** no no em LAN, né?

**Renato Filippelli:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Eh, só que isso daí é importante pra gente aqui. A gente precisa desse sinal para também completar a láp.

**Renato Filippelli:** Esse aqui é C ou AC? Não sei.

**Aurelio Saraiva:** Síncro.

**Marcelo Rodrigues (Marcelinho):** É o, é que depende do ponto de vista que a gente tá falando, né? A gente vai mandar. mandar esse step. É bom, os steps são sempre assínos, né? Você manda esse step pending aí. Aí quem que vai reagir? É autoacte lance que vai pedir algum end point lá de para para contracts para fazer o

**Renato Filippelli:** Isso.

**Marcelo Rodrigues (Marcelinho):** desembolso, para fazer um boarding.

**Renato Filippelli:** Uhum.

**Marcelo Rodrigues (Marcelinho):** É isso aí. Então ele aí ele faz sincronamente. É verdade, né?

  
  

### **00:18:27**

  

**Marcelo Rodrigues (Marcelinho):** Terminou, deu OK, ele completa.

**Renato Filippelli:** É

**Marcelo Rodrigues (Marcelinho):** E aí, e aí já, já faz o que faz hoje o orquestrador hoje já o onboarding automat chega no final do

**Renato Filippelli:** no

**Marcelo Rodrigues (Marcelinho):** workflow, ele completa o a lap.

**Renato Filippelli:** preciso entender se o BSP contract devolve ou assim com essa informação. Se for assim que a gente já tem eventos, mas de qualquer forma auto act que vai emitir o completed

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renato Filippelli:** ali.

**Marcelo Rodrigues (Marcelinho):** A gente precisa ter a visão c dessa coisa. A gente não pode mandar o Lonboarding complet enquanto ele não fizer lá.

**Renato Filippelli:** Boa, cara. Beleza.

**Marcelo Rodrigues (Marcelinho):** Vocês

**Renato Filippelli:** Aí um ponto importante que acho que quando a gente tá falando de Tem mais algum ponto aqui, pessoal, desse

**Marcelo Rodrigues (Marcelinho):** querem revisar a experiência como é que fica no front para ver se não teve nenhum furo?

**Renato Filippelli:** acho que é bom,

**Mateus Alcova:** Acho válida, hein?

**Renato Filippelli:** né?

**Mateus Alcova:** Acho que é bom. Eh, deixa eu ver se eu acho o Figma aqui disso. Você tem aí, Renato?

  
  

### **00:19:42**

  

**Mateus Alcova:** Tá, vamos ver se eu acho.

**Renato Filippelli:** Não,

**Mateus Alcova:** É um Figma atual, né, do da mudança

**Marcelo Rodrigues (Marcelinho):** Ixe, deixa eu ver que tem aqui.

**Mateus Alcova:** de

**Renato Filippelli:** acho que é a Érica que tá gerenciando. Não sei se te ajuda essa

**Marcelo Rodrigues (Marcelinho):** Ah, é da Erica, então acho que eu não tenho.

**Renato Filippelli:** informação.

**Marcelo Rodrigues (Marcelinho):** Mas eu acho que dá para navegar pelo Figma aqui.

**Mateus Alcova:** hum.

**Marcelo Rodrigues (Marcelinho):** Dá para ver. Deixa eu ver. E tá tudo em alto. Jornada web de auto.

**Renato Filippelli:** quiserem me mandar, eu abro aqui.

**Marcelo Rodrigues (Marcelinho):** É novo Autoeit. Será?

**Mateus Alcova:** Acho que sim.

**Marcelo Rodrigues (Marcelinho):** Deixa eu ver se vou mandar aqui,

**Mateus Alcova:** Eh, provavelmente,

**Marcelo Rodrigues (Marcelinho):** ó.

**Mateus Alcova:** tá?

**Marcelo Rodrigues (Marcelinho):** Deixa eu ver se é ele mesmo. Novo Aut, mas tá no nome do Raul.

**Renato Filippelli:** Так.

**Mateus Alcova:** Eh, mystone, handoff e de cada.

  
  

### **00:20:34**

  

**Mateus Alcova:** Será que não é resumo da proposta? Acho que é, acho que é isso, né?

**Renato Filippelli:** Não

**Mateus Alcova:** Não, não deveria, né?

**Renato Filippelli:** deveria

**Mateus Alcova:** Tá.

**Renato Filippelli:** jornada da produção.

**Mateus Alcova:** Eu

**Renato Filippelli:** de ventos.

**Marcelo Rodrigues (Marcelinho):** Mas eu acho que é esse mesmo, não é? Cont o primeiro mail não, primeiro milone, será?

**Renato Filippelli:** Qual que vocês estão?

**Marcelo Rodrigues (Marcelinho):** Deixa eu ver eu

**Renato Filippelli:** Onde vocês estão? Eu consigo seguir vocês, né?

**Mateus Alcova:** fui,

**Marcelo Rodrigues (Marcelinho):** tava fal vai falar

**Mateus Alcova:** falei, eu não, eu eu fui, eu fui em Ah,

**Marcelo Rodrigues (Marcelinho):** para

**Mateus Alcova:** deixa eu ver. Resumo da proposta mesmo que tá um wipe, mas não é resumo da proposta featur,

**Renato Filippelli:** Pronto.

**Marcelo Rodrigues (Marcelinho):** Ah, exploração.

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** Tem uma exploração e tem o IP. Ah, tá. Tem o IP. Opa, cadê? Resumo da proposta adaptação para limão pai.

  
  

### **00:21:34**

  

**Marcelo Rodrigues (Marcelinho):** Será ou não vai ser

**Mateus Alcova:** Não, ele tá fazendo adaptação,

**Marcelo Rodrigues (Marcelinho):** antes.

**Mateus Alcova:** tipo, foi feito no design system antigo, né? Ele tá passando por novo.

**Marcelo Rodrigues (Marcelinho):** É esse aqui?

**Mateus Alcova:** Acho que só isso mesmo.

**Marcelo Rodrigues (Marcelinho):** Será?

**Renato Filippelli:** Deixa eu ver se eu acho alguma coisa no canal. Pera aí rapidinho. Sigma.

**Marcelo Rodrigues (Marcelinho):** É, ó.

**Mateus Alcova:** Beleza.

**Marcelo Rodrigues (Marcelinho):** Eu acho que é esse mesmo.

**Renato Filippelli:** Opa.

**Marcelo Rodrigues (Marcelinho):** Forstilon com débitos, não é?

**Renato Filippelli:** Estruturação. Restruturação. Gma. Assinatura em tela. de contrato.

**Mateus Alcova:** É, eu lembro que a gente começou a falar sobre o contrato quando veio a tela de resumo da da proposta, né?

**Marcelo Rodrigues (Marcelinho):** Isso. Eu acho que é isso mesmo que você tava aberto ali. Aí forilon com débitos. Ah, é que aqui com débitos, né? Deixa eu ver.

  
  

### **00:22:22**

  

**Marcelo Rodrigues (Marcelinho):** Sem débitos. Sem débitos ele mostra direto aqui. Ah, mas é igual, ó. editar as condições, já tá tudo certinho. Eu acho que é esse mesmo do

**Renato Filippelli:** É, na verdade o BSP Contual tá nesse esquema aqui,

**Aurelio Saraiva:** Ja.

**Renato Filippelli:** ó, que eu tô mostrando.

**Marcelo Rodrigues (Marcelinho):** Ah, boa.

**Renato Filippelli:** O já o onboarding ali,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renato Filippelli:** né, de de contrato, se tem algum processo em execução do lado no widget de contrato mesmo. Depois a gente chamar essas duas etapas.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renato Filippelli:** Então aqui ele já aqui,

**Marcelo Rodrigues (Marcelinho):** Só que ele, só que

**Renato Filippelli:** né, ele teria um step de que o CJ web vai direcionar pro edit de

**Marcelo Rodrigues (Marcelinho):** ele

**Renato Filippelli:** contrato. Tem alguns processos aqui dentro que ele gerencia, né? E hoje ele tá na tela de resumo.

**Marcelo Rodrigues (Marcelinho):** isso.

**Renato Filippelli:** Hoje ele tem essa possibilidade.

**Marcelo Rodrigues (Marcelinho):** E só que é building, né? Quando a gente fala assim, signature contract signature, aí mostra essa tela.

  
  

### **00:23:20**

  

**Marcelo Rodrigues (Marcelinho):** quando tá tipo assinatura do contrato que ele mostra essa tela de revisão. Aí aquele ponto que a gente tava conversando na trad, pera aí, vamos separar as coisas para não misturar, porque tipo, uma coisa é a tela, né, que nem você falou, eh, e outra coisa é a gente quebrar os steps, né? Uma é a tela de confirmação e outra é quebrar os stacks. O problema é que eu acho que os steps nesse formato aí só funciona se a gente tiver a quebra, né, a quebra da tela lá,

**Aurelio Saraiva:** อ

**Marcelo Rodrigues (Marcelinho):** a criação da tela de edição. Não somente ele precisa editar, mas pelo menos antecipar, mesmo que não tem edição ainda. a externalizar o essa tela aí pra gente, né,

**Renato Filippelli:** É assim,

**Marcelo Rodrigues (Marcelinho):** a gente mover prog.

**Renato Filippelli:** na prática essa aqui vai morrer, certo? Assim, pensando curto prazo, com duas iniciativas rodando em paralelo,

**Marcelo Rodrigues (Marcelinho):** Sim,

**Renato Filippelli:** a ideia é a gente não ter mais resumo em contracts.

**Marcelo Rodrigues (Marcelinho):** exato.

**Renato Filippelli:** Eu acho que a gente vai ter que caminhar para uma solução já pensando nesse caminho, porque as duas iniciativas estão aí.

  
  

### **00:24:28**

  

**Renato Filippelli:** Se a gente fazer uma, é como o Marcelinhoho tava trazendo, a gente tem que pensar de de fato ponto a ponto. E eu entendo, se a gente não tem a tela de resumo aqui, pensando que a tela de resumo viria antes de contracts, né? Vai ter um novo step lá proposal confirmation Tabajara. Só vai chegar em contract quando de fato já tem certeza do da proposta. O cliente de fato confirmou, né? Então aqui não mudaria.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renato Filippelli:** E os steps que a gente tem aqui,

**Marcelo Rodrigues (Marcelinho):** É, tá faltando um, né,

**Renato Filippelli:** qual é?

**Marcelo Rodrigues (Marcelinho):** que é o da confirmação, né?

**Renato Filippelli:** Então, como eu comentei,

**Marcelo Rodrigues (Marcelinho):** Ah, boa.

**Renato Filippelli:** tentar antes de chegar no de contrat

**Marcelo Rodrigues (Marcelinho):** Exatamente. É isso que aí, então, aí esse é o ponto que talvez dê para ser opcional naquela tal proposta. Se a gente simplesmente mandar, por exemplo, eu não tenho alteração hoje de proposta, daria pra gente manter desse jeito que tá realmente e aí a gente não cria esse propature do jeito que tá mostrando o preview lá agora.

  
  

### **00:25:49**

  

**Marcelo Rodrigues (Marcelinho):** Então acho que a primeira entrega é esse dá esse fluxo aí sem o confirmation tabajara

**Renato Filippelli:** Eu

**Marcelo Rodrigues (Marcelinho):** lá e a tela atual de confirmação dentro do signature, já que não tem editar proposta, né? Acho que funciona como é

**Renato Filippelli:** não sei se a gente consegue com esses steps gerenciar

**Marcelo Rodrigues (Marcelinho):** hoje.

**Renato Filippelli:** o essa etapa aqui, ó, entre essa E a assinatura de

**Marcelo Rodrigues (Marcelinho):** Então, mas hoje a gente não precisa,

**Renato Filippelli:** fato?

**Marcelo Rodrigues (Marcelinho):** né? Ou a gente já quer colocar também edição,

**Renato Filippelli:** Não, aqui não pensando em

**Marcelo Rodrigues (Marcelinho):** porque se a gente não tiver edição,

**Renato Filippelli:** edição.

**Marcelo Rodrigues (Marcelinho):** não tem problema essa tela acontecer nesse momento, certo?

**Renato Filippelli:** Não, mas como que a gente gerencia esse step?

**Marcelo Rodrigues (Marcelinho):** É com assim, a gente o ponto é a gente não puxa pro nosso idgit, a gente deixa em BSP

**Renato Filippelli:** Tá? é um status dentro do processo de contrato mesmo,

**Marcelo Rodrigues (Marcelinho):** ainda.

**Renato Filippelli:** né? Não, não fica a cargo do

**Marcelo Rodrigues (Marcelinho):** Isso a gente não toca nesse primeiro momento,

  
  

### **00:26:46**

  

**Renato Filippelli:** orquestrador.

**Marcelo Rodrigues (Marcelinho):** que aí acho que é aquele a proposta que você trouxe de da gente fazer. Eu não tinha visto essa esse encaixe aí, mas realmente acho que dá encaixe. Se a gente não tem edição de proposta, a gente não precisa externalizar pro IDt agora.

**Renato Filippelli:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** que é como funciona hoje,

**Renato Filippelli:** Boa. Então, na prática,

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** eh, contra signature customer, esse é o evento que o CJ web vai ter e vai direcionar pro pro componente de assinatura, né?

**Marcelo Rodrigues (Marcelinho):** Isso igualzinho a hoje, gente.

**Renato Filippelli:** Então,

**Marcelo Rodrigues (Marcelinho):** Não vai mexer nada.

**Renato Filippelli:** a gente chama o, na verdade, chama o widget de contracts, essa diferença, tá, Marcelinhoho?

**Marcelo Rodrigues (Marcelinho):** Isso é verdade.

**Renato Filippelli:** Hoje a gente tá cheio no MFE lá.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renato Filippelli:** Então esse step mate a gente vai direcionar pro componente de de contrato.

**Mateus Alcova:** Isso.

**Renato Filippelli:** Aí lá dentro ele se vira para entender qual os step,

**Mateus Alcova:** Beleza.

**Renato Filippelli:** qual os status do é na prática isso aqui vai rodar a primeira

  
  

### **00:27:41**

  

**Mateus Alcova:** O que ele deve mostrar, né?

**Renato Filippelli:** vez, mas chamando de novo não vai rodar, vai aparecer essa informação e se ele tiver solicitado assinatura já vai direcionar ali pro pro iframe que traz a experiência de assinatura dentro do componente que nada mais.

**Marcelo Rodrigues (Marcelinho):** Mas hoje a gente já tá chamando, não tá? O MFE

**Renato Filippelli:** Então isso não é o MFE, esse é o widget.

**Marcelo Rodrigues (Marcelinho):** lá.

**Renato Filippelli:** Esse já é indo pro pra estrutura de widget de contract. O MFE não tem essa parte de

**Marcelo Rodrigues (Marcelinho):** Ah, entendi a proposta.

**Mateus Alcova:** A gente tá requisando legado ainda,

**Renato Filippelli:** frame.

**Mateus Alcova:** Marcelinho,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** tipo componente legado.

**Marcelo Rodrigues (Marcelinho):** entendi. A gente internaliza a página então de review dentro do IDGT por enquanto.

**Renato Filippelli:** Sim.

**Marcelo Rodrigues (Marcelinho):** É porque aí a gente precisa entender.

**Renato Filippelli:** Isso aqui é isso aqui é do widget.

**Marcelo Rodrigues (Marcelinho):** Será que vale a pena? Mas será que vale a pena a gente não não fazer já separado de repente? Ou ou faz junto?

  
  

### **00:28:41**

  

**Marcelo Rodrigues (Marcelinho):** Porque se parar para pensar, é porque não vai ter edição agora também, né? Mas é que depois eu acho que pode complicar,

**Renato Filippelli:** Então aí chegando aquele step de edição de proposta,

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** essa aqui morre. Não faz sentido ter mais essa aqui revisão só

**Marcelo Rodrigues (Marcelinho):** Então,

**Renato Filippelli:** solicitação.

**Marcelo Rodrigues (Marcelinho):** mas como é que ela vai saber se tem esse step ou não, entendeu?

**Renato Filippelli:** Aí é o próprio componente de contracts que internamente vai

**Marcelo Rodrigues (Marcelinho):** Mas ele não vai ter, ele tem a visão do step atual só,

**Renato Filippelli:** ter o componente de contracts tem a visão de

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** contracts, qual step o contrato tá, se ele já foi solicitado assinatura, se não é dentro do componente de contract, sabe? ele que gerencia o microestado

**Marcelo Rodrigues (Marcelinho):** Não, mas eu penso lá no na depois da ativação,

**Renato Filippelli:** dele.

**Marcelo Rodrigues (Marcelinho):** porque imagina eh ali naquela visão do step, quer ver? Ó, ó, imagina assim, a gente tá Vamos fazer o rollout agora. para segunda etapa, colocando confirmation tabajara.

  
  

### **00:29:41**

  

**Marcelo Rodrigues (Marcelinho):** Já tô com widget funcionando. A gente vai avançando contra on board em automat,

**Renato Filippelli:** Beleza.

**Marcelo Rodrigues (Marcelinho):** aliás, proposal confirmation, eu tenho um lead novo e um lead antigo rodando na esteira. O lead antigo ele vai ver o, ele não viu proposal confirmation. Eu preciso mostrar dentro de contract silentry.

**Renato Filippelli:** o LD antigo. Ele tem que ir pro MFE. Tô ligado. Fora do ID.

**Mateus Alcova:** Hum.

**Renato Filippelli:** O Lid de novo. Tem que ir pro ID

**Mateus Alcova:** Hum.

**Renato Filippelli:** contracts.

**Mateus Alcova:** Mas como a gente define novo e antigo daí a nível de organização no lado do frontend? Legal isso aí,

**Renato Filippelli:** É o que a gente tinha falado. Acho que sexta, né?

**Mateus Alcova:** Renato.

**Renato Filippelli:** Marcelinho ou quinta, aí eu não lembro, semana passada,

**Marcelo Rodrigues (Marcelinho):** Isso é

**Renato Filippelli:** ó, o con uma step de customer mat hoje que a gente consegue diferenciar

**Marcelo Rodrigues (Marcelinho):** hoje o teu nome

**Renato Filippelli:** é contraction onboarding.

**Marcelo Rodrigues (Marcelinho):** M.

  
  

### **00:30:47**

  

**Mateus Alcova:** Isso, só isso, né?

**Renato Filippelli:** Isso CJ web já tá preparado para isso.

**Mateus Alcova:** Verdade.

**Renato Filippelli:** Na prática,

**Mateus Alcova:** Uhum.

**Renato Filippelli:** a gente consegue direcionar pro MFE legado se o step for esse.

**Mateus Alcova:** Sim.

**Renato Filippelli:** Quando for o novo, o step que vai identificar, que a gente chama contracts, é o automatic.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** Então ele tem uma diferença de fato,

**Mateus Alcova:** Entendi. Tem uma diferença.

**Renato Filippelli:** sabe?

**Mateus Alcova:** Eh, mas acho que eu vou ter que parametrizar porque imagina assim, ao carregar no front end, né, no componente ali da página, eh, é explícito ali, tipo, que eu já vou, eu vou precisar invocar algum idget, né? Eu tenho que formar algum novo parâmetro,

**Marcelo Rodrigues (Marcelinho):** F.

**Mateus Alcova:** é, algum novo parâmetro para um ou outro, né? Eh, mas eu acho que vai vir conforme o step mesmo. Eh, eu faço uma um mapeamento conforme esse step novo. Se bem que precisa ser customer,

**Marcelo Rodrigues (Marcelinho):** Ele não vai ter ainda,

**Mateus Alcova:** né? É, não vai ter ainda.

  
  

### **00:31:44**

  

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** É.

**Renato Filippelli:** É assim, não vai ter,

**Marcelo Rodrigues (Marcelinho):** O o Não,

**Renato Filippelli:** mas pode ter. E quando tiver vai ter que direcionar para nós.

**Marcelo Rodrigues (Marcelinho):** então é que a gente mata só o prefet. Eu acho que a gente vai ficar um tempo sem o prefet, porque realmente em cima da hora só você vai saber, você não vai conseguir falar qual que é o próximo, né? Porque na verdade hoje já não tem, né? Prefet tem, porque ele não vai liberar o step hoje. Hoje já não libera o step. Enquanto você não terminou lá, ele não vai te liberar para fazer

**Mateus Alcova:** É, eu não tenho um customer,

**Marcelo Rodrigues (Marcelinho):** contraction.

**Mateus Alcova:** né? Então não vai liberar mesmo. Tá certo. É isso.

**Marcelo Rodrigues (Marcelinho):** Hoje já não tem prefet, já não funciona o prefet, né?

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** a gente não tem prejuízo. Mas, mas o ponto que eu quis dizer ali, Renato, é com relação a segunda parte que, tipo, eu acho que a gente tem que nascer para ir pro Widget, a gente já tem que nascer com confirmation Tabajara, porque senão a gente vai perder essa boquinha aí da do nome diferente do step para saber se tá no antigo ou no

  
  

### **00:32:45**

  

**Marcelo Rodrigues (Marcelinho):** novo. Porque por causa do da confirmação, se a gente coloca no idget como tá hoje lá,

**Mateus Alcova:** Ah.

**Marcelo Rodrigues (Marcelinho):** vai fazer parte do idget lá mostrar a tela de proposta, a tela de de confirmação. No.

**Renato Filippelli:** Eu acho que não precisa, Marcelinho, porque vamos pensar assim, eh, sem o Tabajara,

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Renato Filippelli:** vai pegar, né? Eu sempre falo, agora a gente tá oficializando esse nome, mas enfim, sem o proposal confirmation. Eh, e ele chamando o novo step, então a gente de fato tá direcionando pro o edit de contracts e quem gerencia se mostra ou não resumo é o próprio edit de contract. Você tem que ter uma feature flag do lado deles em

**Marcelo Rodrigues (Marcelinho):** Então, mas baseado em que

**Renato Filippelli:** feature flag.

**Marcelo Rodrigues (Marcelinho):** exatamente?

**Renato Filippelli:** Então a gente assume que tem que mostrar. Aí vamos dizer assim, vai vir o proposal confirmation. Quando vir o proposal confirmation,

**Marcelo Rodrigues (Marcelinho):** Mas o problema é que tem descompasso com orquestrador, entendeu?

**Renato Filippelli:** tem descompasso com orquestrador.

  
  

### **00:34:01**

  

**Marcelo Rodrigues (Marcelinho):** Aí pode correr o risco dele nem ver a confirmação e já sai direto para assinar ou o contrário. Ele vê duas telas de confirmação.

**Renato Filippelli:** Tá. Entendi. Porque senão a gente tem future flag e não consegue casar com step que tá rodando, né? É isso que você tá

**Marcelo Rodrigues (Marcelinho):** Exato. Porque é tudo assíncrono, né? Tom cuidado com isso.

**Renato Filippelli:** dizendo.

**Marcelo Rodrigues (Marcelinho):** O front é assíncrono com o step no no orquestrador, né? Aí eu acho que ficaria mais simples a gente já mandar esse formalization análisis também aí já dois em um mesmo. Acho que vai simplificar a coisa.

**Renato Filippelli:** Tá. Então, pelo que eh, só recapitulando o que o Marcelinho falando, a gente tem duas iniciativas em andamento. uma que era adequar o BSP contracts no fluxo que a gente já deveria ter feito, mas veio a iniciativa de confirmação de proposta que aí trazendo um pouco mais de contexto para Aurélio, o pessoal de design já criou a experiência Aurélio de ter isso fora de contracts, aonde o usuário vai conseguir editar eh e até a IA, se eu não me engano, conseguir seguir por esse caminho, né?

  
  

### **00:35:22**

  

**Renato Filippelli:** a gente tem um step de conformação de proposta mesmo. É, só que a gente,

**Aurelio Saraiva:** Ага.

**Renato Filippelli:** esses dois contextos, eles precisam est bem casados, então a gente precisa, tecnicamente, o ideal seria a gente ter essa edição de proposta primeiro fora de BCP Contracts, primeiro entregar ela para depois ligar a eh a nova novos steps de contracts, porque a gente já nasce dentro do idot de contracts sem essa tela de resumo.

**Aurelio Saraiva:** Uhum. É, para mim faz sentido, realmente. É, tem que separar aí.

**Renato Filippelli:** A gente tem um papo hoje. Acho que no refinamento o Renan marcou justamente isso pra gente falar,

**Aurelio Saraiva:** Tá

**Mateus Alcova:** Mas seria bom avisar o pessoal lá também para não codar a tela ou ter a complexidade,

**Renato Filippelli:** tá?

**Aurelio Saraiva:** bom.

**Mateus Alcova:** né, Renato? Também na visão de BSP, eu falo pessoal lá, né,

**Renato Filippelli:** Já tá,

**Mateus Alcova:** de contract,

**Renato Filippelli:** já tem a tela de resumo lá,

**Marcelo Rodrigues (Marcelinho):** Amen.

**Mateus Alcova:** né? Infelizmente não teve o que fazer,

  
  

### **00:36:23**

  

**Renato Filippelli:** já tá pronto.

**Mateus Alcova:** né? Já tá pronto,

**Renato Filippelli:** Acho que até faz um tempo,

**Mateus Alcova:** né? É que eles migraram,

**Renato Filippelli:** sabe?

**Mateus Alcova:** né? para pedir, só migraram

**Renato Filippelli:** Mas então eu acho que é isso, Marcelinho. De fato, a gente vai precisar focar no eh processo de conformação, né? Mas a de novo,

**Marcelo Rodrigues (Marcelinho):** M.

**Renato Filippelli:** acho que é bom a gente ter claro e se faz sentido. Eu só queria revisar com vocês a conformação da proposta, certo? A gente não tá confirmando aí falando de domínios, né? Não tá confirmando contrato aqui, é proposta, edição de proposta, confirmação de de dados da proposta, certo?

**Marcelo Rodrigues (Marcelinho):** Isso. Ah, inclusive não precisa entregar a edição em

**Renato Filippelli:** Não precisa entregar a redição em si.

**Marcelo Rodrigues (Marcelinho):** si.

**Mateus Alcova:** Ja.

**Renato Filippelli:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** A gente pode fazer faseada.

**Renato Filippelli:** Pode ser só por enquanto numa fase e aí depois ele se gerencia ali dentro,

  
  

### **00:37:14**

  

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renato Filippelli:** né?

**Aurelio Saraiva:** principal agora para isso.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Aurelio Saraiva:** né?

**Renato Filippelli:** Oi.

**Aurelio Saraiva:** Principal é separado,

**Renato Filippelli:** Isso.

**Aurelio Saraiva:** né?

**Renato Filippelli:** E aí a gente tendo conformação de proposta, né, que é esse Tabajara, aí a gente consegue ligar o fluxo com com novo it de contracts e novas APIs. E quem que vai gerenciar se a se a proposta em si tá nesse deve ir pro novo ou pro antigo é o step. Então aí no CJ web a gente precisa criar essa condição. Se for um step que a gente sabe que é legado, direciona pro legado que é o MFE, senão ele direciona pro automátic e depois a gente refatora para remover esse código. É, vai ser eh temporário. Beleza. Muito bom. Aí agora eu vou, eu preciso entender um pouco mais se essa decisão que a gente tem de unificar isso, acho que procur ser indiferente, tá? Mas eu vou ver se tem algum impacto aqui,

**Marcelo Rodrigues (Marcelinho):** Isso é bom revisar

**Renato Filippelli:** porque na prática, porque na prática é assim, autoexilon que vai chamar as APIs, né?

  
  

### **00:38:22**

  

**Marcelo Rodrigues (Marcelinho):** ela.

**Renato Filippelli:** Então ele pode chamar primeiro um boarding no mesmo macro step e depois chamar o templator lá, que é acho que algumas informações que tem que passar do template e tal. Eu acho que é

**Marcelo Rodrigues (Marcelinho):** É, eu acho que hoje só separou por causa daquela questão que criava os steps,

**Renato Filippelli:** tranquilo.

**Marcelo Rodrigues (Marcelinho):** né? Aí para não misturar, a gente criou dois, um de onboarding só para conseguir fazer. Não, ó, o boarding é nosso, tá aqui do nosso lado. Agora eu passo a bola para ele. E aí por isso que ficou como tava com a bola dividida, ficaram dois, mas talvez dê para não ficar mesmo.

**Renato Filippelli:** Fechou. Usei quase todo o tempo. aqui não sobrou a questão dos steps, mas a gente pode deixar isso uma semana muito tempo, não

**Marcelo Rodrigues (Marcelinho):** É, eu acho que assim,

**Renato Filippelli:** é?

**Marcelo Rodrigues (Marcelinho):** o do ponto que comentar Duen, eu queria entender melhor só, qual a tua visão sobre o eh o contexto ali do do step, ele é exclusivamente pra gente controlar o orquestrador ou ele é o centro de informação do processo

  
  

### **00:39:36**

  

**Aurelio Saraiva:** Eh, eu que ampos, tá?

**Marcelo Rodrigues (Marcelinho):** ambos,

**Aurelio Saraiva:** Assim, é, é assim,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** os steps no fim do dia, tá? Eles são a a timeline completa de tudo que aconteceu naquele naquele processo, tá? Eh,

**Marcelo Rodrigues (Marcelinho):** Show.

**Aurelio Saraiva:** só que ao mesmo tempo a gente usa o orquestrador para gerenciar

**Marcelo Rodrigues (Marcelinho):** Perfeito. É, eu tava com essa mesma visão porque o que que eu pensei?

**Aurelio Saraiva:** ele.

**Marcelo Rodrigues (Marcelinho):** Tem coisas que a gente não precisa no orquestrador, mas é interessante do ponto de vista até de entendimento do

**Aurelio Saraiva:** Isso, não, isso. Eh, acho que a gente tem que priorizar o processo, né?

**Marcelo Rodrigues (Marcelinho):** processo.

**Aurelio Saraiva:** E aí e também criar as ferramentas necessárias para orquestrador, tá? Eh, assim, no final do dia, tá? Acho que a gente poderia substituir o orquestrador por qualquer outra coisa que tivesse gerenciando as steps, sabe? Eu poderia ter um script ali assim numa Chrome que tá pegando as step e dizendo qual que é a próxima etapa tranquilamente.

  
  

### **00:40:30**

  

**Aurelio Saraiva:** Assim,

**Marcelo Rodrigues (Marcelinho):** Mhm.

**Aurelio Saraiva:** eh, poderia ter qualquer coisa. Eu não preciso do orquestrador

**Marcelo Rodrigues (Marcelinho):** Sim, mas é, mas é que o ponto é é por que que eu imaginei, a gente tem uma,

**Aurelio Saraiva:** aqui.

**Marcelo Rodrigues (Marcelinho):** por exemplo, hoje a gente tem uma dor lá que é tá beleza, o step entrou como pending, mas a gente não sabe se o cliente chegou a iniciar e depois dropou. Essa é a grande questão de negócio que a gente tem. Então, por isso que a proposta do que a gente tava falando, né? Algo similar a

**Aurelio Saraiva:** De quê?

**Marcelo Rodrigues (Marcelinho):** Doing.

**Aurelio Saraiva:** De se ele entrou, se ele entrou na tela e dropou.

**Marcelo Rodrigues (Marcelinho):** Isso, ele chegou a entrar na tela, tipo, o componente iniciou o carregamento ali, ele certo, demonstrou interesse. Opa, estou fazendo a tarefa.

**Aurelio Saraiva:** Tá,

**Marcelo Rodrigues (Marcelinho):** Ah, no meio do caminho, sei lá, durante a navegação, eu desisti. Não gostei. Puf,

  
  

### **00:41:15**

  

**Aurelio Saraiva:** tá? Eh,

**Marcelo Rodrigues (Marcelinho):** drop.

**Aurelio Saraiva:** isso, isso a gente pode tá misturando alguma, alguns conceitos aqui, tá? porque isso funciona para tela, mas não funciona para WhatsApp, para chat agente. Então, eh eh me parece eh uma análise comportamental da interface, né? Eh e não do do processo. Claro, eh no final do dia que a gente acaba precisando das duas, né? Mas mesmo conceito de vai ficar parado se tiver no WhatsApp. Vai fazer o quê?

**Marcelo Rodrigues (Marcelinho):** Ne.

**Aurelio Saraiva:** Sabe?

**Marcelo Rodrigues (Marcelinho):** Aí não não vai ter a visão,

**Aurelio Saraiva:** Porque vou mostrar,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** eu vou mostrar informação igual como mostro no no processo ali da aí o cliente pode abandonar, né? No momento, por exemplo, eu no momento que eu coloco eh a proposta pro cliente visualizar, Ele tá visualizando, mas ele não seguiu.

**Renato Filippelli:** Eu

**Aurelio Saraiva:** E tipo, visualizar é é do

**Marcelo Rodrigues (Marcelinho):** É,

**Aurelio Saraiva:** já

**Marcelo Rodrigues (Marcelinho):** no caso da proposta, né, que a proposta é uma confirmação, né?

  
  

### **00:42:21**

  

**Marcelo Rodrigues (Marcelinho):** Sim, não, né? Você vai saber só quando ele confirmar, né?

**Aurelio Saraiva:** confirmar.

**Renato Filippelli:** acho que o que a gente precisa é ter eh métricas desses pontos, né? O que o Marcelinho tá trazendo é que talvez a gente quer usar step para fazer tudo e não deveria ser esse contexto. Talvez ter eventos para para identificar isso que a gente tá prevendo. Ou acessou tela ou WhatsApp mandou notificação,

**Aurelio Saraiva:** É que isso que deveria tá sendo gerenciado pelo segment,

**Renato Filippelli:** enfim.

**Marcelo Rodrigues (Marcelinho):** É isso.

**Aurelio Saraiva:** né?

**Marcelo Rodrigues (Marcelinho):** É verdade. É porque qual que é a treta também lá? Isso é verdade. Acho que é uma disfunção disso aí, cara. Parece que eles não estão querendo adotar tanto lá porque tem custo, algo assim. Aí eu fiquei confuso, cara. Não entendi. Cara,

**Aurelio Saraiva:** Car,

**Marcelo Rodrigues (Marcelinho):** qual solução que deita para ver pra gente então se é caro,

**Aurelio Saraiva:** então se é caro, se vira vocês

  
  

### **00:43:07**

  

**Marcelo Rodrigues (Marcelinho):** cara? É, então vamos vamos fazer assim, então. Vamos alocar engenharia para cuidar que já tá data não tá resolvendo.

**Aurelio Saraiva:** aí.

**Marcelo Rodrigues (Marcelinho):** Então aloca um time de engenharia e faz um CAF escutar essa parada e a gente resolve dentro de casa. Não é possível. Todo o fornecedor é caro desse jeito. Para você fazer uma análise assim,

**Aurelio Saraiva:** Mhm.

**Marcelo Rodrigues (Marcelinho):** você bota um red shift lá e eu duvido que vai ser caro. Volume que você tem um red shift, sei lá. Será que a gente precisa de toda a parafernalha que essas ferramentas estão provendo pra gente? E aí por isso que ficou caro, a gente não precisa.

**Aurelio Saraiva:** Não, gente, não faz sentido. A gente tá brigando por custo por uma ferramenta dessa aí,

**Marcelo Rodrigues (Marcelinho):** Pois é.

**Aurelio Saraiva:** senão eh vamos cortar essas ferramentas, então. Então,

**Marcelo Rodrigues (Marcelinho):** É,

**Aurelio Saraiva:** aí voltar assim,

**Marcelo Rodrigues (Marcelinho):** então,

  
  

### **00:43:43**

  

**Aurelio Saraiva:** tá virando tá ficando inútil.

**Marcelo Rodrigues (Marcelinho):** é, então refém das coisas, né, cara? Mas tem razão. Acho que isso é mais limitação da visão, né, de bi ali.

**Mateus Alcova:** Você fala até do Mixp, ô Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Pelo que eu entendi, sim, porque fluxo aqui passa inteiro, né?

**Mateus Alcova:** É sim.

**Marcelo Rodrigues (Marcelinho):** Você vai track, segment lá que vai cair no mixpion, né?

**Mateus Alcova:** Isso.

**Marcelo Rodrigues (Marcelinho):** negócio assim,

**Mateus Alcova:** E é o que tá caro o Mixper. É isso. Só para entender por questão de preço.

**Marcelo Rodrigues (Marcelinho):** não sei,

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** não sei se eu segmente lá comentei,

**Mateus Alcova:** tá.

**Marcelo Rodrigues (Marcelinho):** eu tava conversando com o Ronaldo, ele tinha me falado meio desse aspecto, porque eu tinha pensado a princípio, pô, não dá para fluir pro mixpen falou,

**Mateus Alcova:** Вот.

**Marcelo Rodrigues (Marcelinho):** putz, é que a ferramenta ela tá hora da gentear pro plugar muita coisa, alguma coisa assim, mas eu eu acho que vale estressar esse ponto com ele. Eu vou conversar com ele depois.

**Mateus Alcova:** M.

**Renato Filippelli:** Fechou, gente. Eu vou compartilhar isso aqui com vocês. Eu vou colar imagem. Não sei. Acho que imagem funciona. Que que vocês acham?

**Marcelo Rodrigues (Marcelinho):** Pode ser.

**Renato Filippelli:** Tá bom.

**Marcelo Rodrigues (Marcelinho):** E depois dá para você colocar no coiso e falar gera um texto para mim.

**Mateus Alcova:** É verdade.

**Marcelo Rodrigues (Marcelinho):** Cláudile agora você é relig.

**Aurelio Saraiva:** essa reunião aqui junta.

**Marcelo Rodrigues (Marcelinho):** É.

**Mateus Alcova:** Verdade. Pega o notes,

**Renato Filippelli:** Boa.

**Mateus Alcova:** né, do Bora.

**Renato Filippelli:** Fechou. Vamos para ele. Falou.

**Mateus Alcova:** Valeu, galera.

**Marcelo Rodrigues (Marcelinho):** O pessoal Ja.

**Mateus Alcova:** Bom dia aí. M.

  
  

### **A transcrição foi encerrada após 00:45:20**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr