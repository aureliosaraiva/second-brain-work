# **ð Observações**  

 jul. 8, 2026

## **\[Contracts\] Planning**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Planning](https://calendar.google.com/calendar/event?eid=M2tjOTdwdGNjMTZ2c2ZuZW1namZuNDlrMXNfMjAyNjA3MTVUMTgwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?usp=drive_web&tab=t.edfpknu2smig) 

  
  

### **Resumo**

A equipe revisou o cronograma, priorizou entregas técnicas e definiu a nova direção arquitetural para contratos.  
  
**Avaliações e sistemas**  
Discussão sobre visibilidade de feedbacks resultou na decisão de moderar o tom dos comentários escritos. Problemas técnicos recorrentes de sincronização de sistemas foram relatados pela equipe.  
  
**Evoluções do roadmap**  
Funcionalidades de assinatura e ajustes de crédito foram finalizados. O foco arquitetural foi redirecionado para tornar a aplicação Contracts um emissor agnóstico e escalável.  
  
**Planejamento estratégico futuro**  
O foco de curto prazo inclui a integração de crédito consignado e a migração obrigatória da base de dados para Postgres.

  
  

### **Próximas etapas**

  - \[Guilherme Malinski\] Cobrar Equipe Jurídica: Verificar o status da validação do termo de assinatura automática junto ao departamento jurídico.
  - \[Maicon Barbosa Fiuza\] Subir Pull Request: Finalizar os testes do Pull Request e realizar o envio para o repositório de contratos.
  - \[Guilherme Malinski\] Solicitar Apoio Técnico: Solicitar apoio ao colaborador Renato no canal oficial para iniciar o mapeamento da nova esteira.
  - \[Guilherme Malinski\] Atualizar Quadro: Registrar o período de férias de Natan no quadro de atividades para visibilidade da equipe.
  - \[O grupo\] Gravar Reunião: Gravar a agenda de repasse de atividades do colaborador Natan.

  
  

### **Detalhes**

  - **Abertura e Contexto da Reunião**: Natan Rodrigues De Oliveira, Maicon Barbosa Fiuza e Renata Dias Batista iniciam a reunião discutindo o reagendamento tardio da sessão e o cronograma sobrecarregado de Natan Rodrigues De Oliveira. Natan Rodrigues De Oliveira expressa limitações de disponibilidade de tempo devido a múltiplas reuniões agendadas para o período da tarde ([00:01:27](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.qveav86sl90j)).
  - **Ciclo de Avaliação de Desempenho**: A equipe discute o atual ciclo de avaliações de desempenho. Natan Rodrigues De Oliveira menciona que está no processo de redigir sua autoavaliação, enquanto Guilherme Malinski esclarece sua participação no comitê de revisão, observando que, por não ser "staff", participa apenas de avaliações com seu próprio gestor ([00:04:38](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.4su1tn9afdut)). Há uma discussão sobre a visibilidade dos feedbacks, onde Guilherme Malinski confirma que os comentários inseridos no sistema são acessíveis tanto para o gestor direto quanto para o gestor do seu gestor, o que leva Natan Rodrigues De Oliveira a decidir moderar o tom de seus comentários escritos ([00:06:20](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.zdufj1o82z0k)).
  - **Problemas Técnicos e Acesso a Sistemas**: Durante o compartilhamento de tela, a equipe aborda frustrações técnicas relacionadas a acesso e visibilidade de sistemas. Renata Dias Batista relata uma situação envolvendo "Clud", onde uma funcionalidade específica não aparecia em sua tela apesar de informações de que o deploy já havia sido realizado, exemplificando um problema recorrente de sincronização ou permissões de acesso ([00:07:03](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.nb76ppwsgff)).
  - **Atualizações do Roadmap (CCB e Assinatura)**: Guilherme Malinski revisa itens concluídos do roadmap, observando que o ajuste da Cédula de Crédito Bancário (CCB) no "banquinho" está finalizado. Adicionalmente, a tela de assinaturas e a mensagem de sucesso, iniciativa liderada por Renata Dias Batista, foram totalmente implementadas, permitindo que a tarefa seja movida para "concluída" ([00:09:16](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.gy15dou67ma0)).
  - **Testes de Integração e Ajustes de Débitos**: Sobre os testes de integração, Natan Rodrigues De Oliveira e Guilherme Malinski concordam em encerrar a tarefa, visto que o trabalho está próximo do fim. Quanto ao ajuste de visualização de débitos veiculares separadamente para informar o "banquinho", Natan Rodrigues De Oliveira esclarece que a capacidade de receber os dados detalhados já existe, mas a transmissão detalhada para o "banquinho" não está automatizada. Guilherme Malinski decide cancelar a tarefa específica, pois Edu Costa está auxiliando Tati na discussão e o escopo pode sofrer alterações ([00:10:05](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.rbqg413wvi01)).
  - **Assinatura Automática e Rollout**: Maicon Barbosa Fiuza fornece uma atualização sobre a assinatura automática de contratos, explicando que a equipe aguarda a validação do departamento Jurídico, pois o documento ainda não foi assinado por Júlia. Maicon Barbosa Fiuza espera concluir os testes e realizar o deploy da atualização até sexta-feira. Paralelamente, o rollout da API 1.9 para 3.0, com participação de Renata Dias Batista, permanece em andamento, com a equipe planejando habilitá-lo em produção durante a tarde para monitorar eventuais impactos ([00:11:39](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.mglbtoopjh6m)).
  - **Projeto de Adequação da "Nova Esteira Auto Equity"**: Guilherme Malinski introduz o épico para adequar a "Auto Equity Nova Esteira" em Contracts, explicando que a estrutura atual está obsoleta e impede que os times de produto gerenciem modelos de contrato ou utilizem a funcionalidade de assinatura na tela. O objetivo é tornar Contracts agnóstico aos produtos, permitindo melhor orquestração. Isso requer uma "Spike" para mapear os ajustes necessários, e Guilherme Malinski pretende coordenar com Renato para apoiar o time nesse processo ([00:13:37](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.metke45gbh9)).
  - **Projeto de Integração de Consignado**: A equipe discute a futura integração de crédito consignado em Contracts. Guilherme Malinski destaca que esta é uma iniciativa significativa com expectativa de aumentar a originação em 3 milhões por mês, representando aproximadamente 133.000 por dia. Facilitar a assinatura na tela é o benefício principal para evitar falhas no envio de SMS ou e-mail e aproveitar o comportamento de compra por impulso do consumidor. A equipe planeja iniciar uma fase de descoberta para este projeto ([00:17:52](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.cc8hjl80tg0q)).
  - **Roadmap Futuro: Migração SCD e Contratos no App**: Em relação à migração da Sociedade de Crédito Direto (SCD) para a "Creditas Fintec", Guilherme Malinski identifica este como um projeto de grande escala que requer mapeamento detalhado e está agendado para o futuro. Outra prioridade é a funcionalidade de visualização de contratos assinados dentro do aplicativo, que atualmente gera um alto volume de chamados para o time de CX. O time de app cuidará do front-end, enquanto o squad atual fornecerá os endpoints necessários ([00:20:21](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.61twaha4zwmg)).
  - **Melhorias de Experiência (Garantidor e Backoffice)**: A equipe discute a melhoria da experiência para o garantidor, pois os fluxos atuais falham em comunicar claramente o status ao solicitante, gerando mensagens de "sucesso" prematuras. Adicionalmente, o desenvolvimento do "backoffice" está com prioridade baixa, aguardando esclarecimentos sobre se o time utilizará os endpoints existentes de Contracts para histórico e geração, ou se será necessária uma abordagem diferente ([00:22:21](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.jnz0lv67jzpv)).
  - **Migração de Banco de Dados**: Guilherme Malinski menciona o estudo sobre a migração da base de dados de Mongo para Postgres. Natan Rodrigues De Oliveira esclarece que esta é uma diretriz de toda a empresa estabelecida durante o Planejamento de PI do segundo trimestre, servindo como uma diretiva de engenharia e não apenas como uma iniciativa orientada ao negócio. Guilherme Malinski reconhece este fato como a justificativa principal para a tarefa ([00:24:28](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.seowj3c8m26r)) ([00:28:41](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.yu32ujynpua)).
  - **Arquitetura Futura e Desacoplamento de Contracts**: Ao discutir o futuro da aplicação Contracts, Guilherme Malinski enfatiza que o time deve focar em atuar apenas como emissor de contratos e gestor de assinaturas, transferindo funções não relacionadas, como a solicitação de pagamento e o onboarding de servicing, para outras aplicações. Esta mudança arquitetônica é essencial para a escalabilidade futura ([00:25:33](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.616fnrxex4p)).
  - **Priorização e Planejamento**: Guilherme Malinski resume o foco de curto prazo: concluir a "Assinatura Automática", a adequação da "Auto Equity Nova Esteira" (começando com uma "Spike") e, subsequentemente, a integração de crédito consignado. Guilherme Malinski também se compromete a incluir tempo para as "Spikes" no quadro de tarefas para garantir que a carga de trabalho do time seja visível e representada corretamente ([00:26:37](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.af41ace1nug)).
  - **Férias e Encerramento**: Natan Rodrigues De Oliveira informa a equipe que suas férias começam em breve e que estarão disponíveis apenas durante a W2, retornando na W3. Guilherme Malinski atualiza o planejamento de acordo e a reunião é encerrada com planos de levar as discussões pendentes para a próxima agenda agendada ([00:29:41](https://docs.google.com/document/d/13jzQItbNR9Mrv6CzP2HPyZLbOnIuj7JD1sV-Fiu5U0c/edit?ouid=108913238464406425154#heading=h.8gca2piir3e5)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=xz9ObnNRc1qdS8S-5xTyDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 8, 2026

## **\[Contracts\] Planning - Transcrição**

### **00:01:27**

  

**Natan Rodrigues De Oliveira:** Alô,

**Maicon Barbosa Fiuza:** Alô.

**Natan Rodrigues De Oliveira:** alô.

**Maicon Barbosa Fiuza:** Alô, mano.

**Natan Rodrigues De Oliveira:** Oxe.

**Maicon Barbosa Fiuza:** Deixa eu ouvindo.

**Natan Rodrigues De Oliveira:** E pera aí,

**Maicon Barbosa Fiuza:** Tá, tá saindo no fone não aí agora tá.

**Natan Rodrigues De Oliveira:** tô aqui, tô aqui. Agora tá no fundo.

**Maicon Barbosa Fiuza:** Nossa, muda

**Natan Rodrigues De Oliveira:** Então, eh, não tava no fone e você tava falando,

**Maicon Barbosa Fiuza:** muito.

**Natan Rodrigues De Oliveira:** só que meu fone tava cobindo minhas orelhas, aí eu não tava te ouvindo. Olha só.

**Renata Dias Batista:** Oi.

**Natan Rodrigues De Oliveira:** Oi, oi. E aí, gente? Será que o povo não vem?

**Maicon Barbosa Fiuza:** Hum.

**Natan Rodrigues De Oliveira:** Não,

**Maicon Barbosa Fiuza:** Ó, alguém que marcou essa daqui? Quem foi?

**Natan Rodrigues De Oliveira:** o Henrique tá como organizer, mas eu acho que ele que reagendou, inclusive tá transcrevendo. Fica aqui o meu repúgio por esse horário, tá, Guilherme? Meu querido PM, nunca mais.

  
  

### **00:03:35**

  

**Natan Rodrigues De Oliveira:** Foi em caso de extrema necessidade.

**Renata Dias Batista:** Acabei de engolir a última garfada sub correndo. Aí o cacaroto resolveu que ele não sou suficiente. Falei com ele, vamos subir. Ele ficou na escada reclamando que queria comer mais. Esse horário realmente não é um horário M.

**Natan Rodrigues De Oliveira:** Ah, gente, Eu eu vou eu acho que eu mandei o contexto ali no nosso canal de dev. Eu eu só não vou conseguir terminar porque agora eu vou ter muita reunião essa tarde. Reunião com Henrique, reunião com com vocês. Vou ter uma outra reunião também, não sei do quê, para fazer repasse, sabe?

**Maicon Barbosa Fiuza:** Tranquilo, meu mano. Agora tô vendo

**Natan Rodrigues De Oliveira:** E assim também, com todo respeito,

**Maicon Barbosa Fiuza:** aqui

**Natan Rodrigues De Oliveira:** dá 5 horas da tarde eu já não tô tô mais para lá do que para cá.

**Maicon Barbosa Fiuza:** a pedar, meu bom.

**Natan Rodrigues De Oliveira:** Valeu.

**Renata Dias Batista:** Ainda mais hoje que é sexta-feira.

**Natan Rodrigues De Oliveira:** É, para mim é sexta-feira.

**Renata Dias Batista:** Aí fica o mesmo, né?

  
  

### **00:04:38**

  

**Renata Dias Batista:** para lá que para cá.

**Maicon Barbosa Fiuza:** Rapaz, tu já deixou aqui a a receitinha do bolo já tem até mais ou menos o lugar já tá tá de

**Natan Rodrigues De Oliveira:** Verdade.

**Maicon Barbosa Fiuza:** boa.

**Natan Rodrigues De Oliveira:** Eu tô correndo para finalizar o o negócio lá do ciclo de avaliação também,

**Maicon Barbosa Fiuza:** Good.

**Natan Rodrigues De Oliveira:** porque tem eh tem que ser tudo bonitinho, né? Escrever as coisas, tal, apontar dois pontos de que eu fui bem, dois pontos de oportunidade de melhoria.

**Maicon Barbosa Fiuza:** f\*\*\*. Quando tu voltar já já acabou o preenchimento, né? Então realmente é na correria.

**Natan Rodrigues De Oliveira:** É.

**Maicon Barbosa Fiuza:** Caraca.

**Natan Rodrigues De Oliveira:** É.

**Guilherme Malinski:** E aí, galera?

**Maicon Barbosa Fiuza:** E aí,

**Natan Rodrigues De Oliveira:** E aí, ô Gui,

**Maicon Barbosa Fiuza:** Gu?

**Guilherme Malinski:** Belê?

**Natan Rodrigues De Oliveira:** você você participa desse ciclo de avaliação lá?

**Renata Dias Batista:** Yeah.

**Natan Rodrigues De Oliveira:** Você vê nossa carinha,

**Guilherme Malinski:** Participo também.

**Natan Rodrigues De Oliveira:** começa a falar mal da gente.

**Guilherme Malinski:** Oi.

  
  

### **00:05:33**

  

**Natan Rodrigues De Oliveira:** Você eh você participa daqueles comitês que eh que vê nossa carinha e começa a falar da

**Guilherme Malinski:** Ah, não,

**Natan Rodrigues De Oliveira:** gente?

**Guilherme Malinski:** esse não. Esse não. Esse é só liderança. Só eu não. Se eu fosse staff,

**Natan Rodrigues De Oliveira:** Não,

**Guilherme Malinski:** aí eu participaria disso daí. Mas não, o meu é só sobre mim mesmo com o meu chefe, sabe? Eu não sei se vocês fazem isso, mas o meu é só entre eu e o meu chefe.

**Natan Rodrigues De Oliveira:** sim.

**Guilherme Malinski:** Mas eu não participo não. Então não dá para falar mal de ninguém, tá todo mundo salve, hein?

**Natan Rodrigues De Oliveira:** Ja.

**Guilherme Malinski:** brader.

**Maicon Barbosa Fiuza:** F.

**Natan Rodrigues De Oliveira:** Que bom, que

**Guilherme Malinski:** Mas o eh, eu, eu nem sei como que funciona essa dinâmica aí,

**Natan Rodrigues De Oliveira:** bom.

**Guilherme Malinski:** mas eu sei que pelo que a galera comenta, é os principais stakeholders nosso aqui, né? Então, o Ronaldo, o Aurélio, eh, sei lá quem mais aí, mas tipo, entram todo mundo junto e vai dando os feedbacks, né, da

  
  

### **00:06:20**

  

**Natan Rodrigues De Oliveira:** Não entendi não.

**Guilherme Malinski:** gente.

**Natan Rodrigues De Oliveira:** Eu só eu só queria eu só queria ver se aquilo que a gente escreve é tipo exibido para todo mundo assim. Ó, gente, esse essa pessoa escreveu dessa forma aqui. Aí todo mundo começa a falar: "Não, mas pera aí também. Tá falando que nossa, fez tal coisa, fez tal coisa. Pera aí também.

**Guilherme Malinski:** É, eu acho que é que é, tá?

**Natan Rodrigues De Oliveira:** Eita\! Tá beleza.

**Guilherme Malinski:** Eu acho,

**Natan Rodrigues De Oliveira:** Então vou maneirar aqui no tom.

**Maicon Barbosa Fiuza:** Toma cuidado.

**Natan Rodrigues De Oliveira:** É.

**Guilherme Malinski:** é porque o meu mesmo quando você escreve, não é nem só o meu chefe que vê, né? Tipo, o chefe do meu chefe, se quiser ver, consegue visualizar toda essa estrutura,

**Natan Rodrigues De Oliveira:** Ah, tô

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** ligado.

**Guilherme Malinski:** É que eu não sei sobre o essa avaliação aí, mas eu acho que sim, tá? O RH com certeza V, mas o eu acho que P sim

**Natan Rodrigues De Oliveira:** Aham.

**Guilherme Malinski:** também.

  
  

### **00:07:03**

  

**Natan Rodrigues De Oliveira:** O ruim para você é que é que teu chefe é já é gente de nível diretoria, né?

**Guilherme Malinski:** É, é a diretora mesmo, é super distante, né? Então eu tenho que tem que vender meu peixe muito mais ainda,

**Natan Rodrigues De Oliveira:** Pode crer,

**Guilherme Malinski:** né? Porque senão quase que não dá

**Natan Rodrigues De Oliveira:** pode crer. Pode

**Guilherme Malinski:** visibilidade.

**Natan Rodrigues De Oliveira:** crer.

**Guilherme Malinski:** Boa. Só tô esperando meu mano Cloud alterar um bagulho aqui que eu pedi porque tá travando tudo meu PC aqui. Pera aí.

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** Aí eu já compartilho e já apresento a tela aqui.

**Natan Rodrigues De Oliveira:** Você usa Windows ou Linux,

**Guilherme Malinski:** Eu uso Windows aqui.

**Natan Rodrigues De Oliveira:** Gui.

**Renata Dias Batista:** Enquanto isso, eu tô querendo aqui compartilhar com o Michael e o Nathan, com o guia que a gente prova, que eu falei com o Cláud outro dia. Clud, não tem isso aqui na tela. Você acred que ele falou comigo que tinha?

**Guilherme Malinski:** Na minha máquina tem, né? Você até comentou assim, né?

  
  

### **00:08:02**

  

**Renata Dias Batista:** Oi. Achei um absurdo eu não estar enxergando coisa.

**Natan Rodrigues De Oliveira:** Mentira.

**Renata Dias Batista:** Ele fala: "Não, já carreguei na sua máquina tá funcionando, mas na minha tá". E aí eu falei: "Não, não é possível que eu ia escutar isso de mear uma hora dessa da tarde, já era tipo 6 horas, acabando o dia, foi fechar com chave de ouro." Absurdo

**Natan Rodrigues De Oliveira:** Não acredito,

**Renata Dias Batista:** isso.

**Maicon Barbosa Fiuza:** Realmente elas estão a passo de substituir a gente,

**Natan Rodrigues De Oliveira:** mano.

**Maicon Barbosa Fiuza:** né? Retando até a nossa desculpa,

**Renata Dias Batista:** É, desculpa,

**Natan Rodrigues De Oliveira:** É,

**Renata Dias Batista:** já foi.

**Natan Rodrigues De Oliveira:** pode crer.

**Maicon Barbosa Fiuza:** pô.

**Renata Dias Batista:** Falta mais nada, eu acho.

**Guilherme Malinski:** Vou conseguir pegar aqui. Vou compartilhar a tela. Boa ligar minha câmera aqui que agora parou de travar. Boa, galera. Então, eh, só vou mostrar aqui o o roadmap como que a gente tá e aí até pedi um update rápido aqui só para eu ir me me auxiliando aqui, tá?

  
  

### **00:09:16**

  

**Guilherme Malinski:** CCB no banquinho é o ajuste que Nat puxou, já tá enviando lá todas as CCBs. Uma vez que a gente liga CCB mãe, a gente envia tudo lá pro banquinho. Isso aqui foi concluído, beleza? Certo? Aí a gente tem a tela de assinatura e sucesso, que é o que a Renata puxou. Isso daqui já terminamos também ali. Perfeito. Não tem mais nenhum ajuste,

**Renata Dias Batista:** Isso.

**Guilherme Malinski:** né? Inclusive,

**Renata Dias Batista:** M.

**Guilherme Malinski:** eu vou passar, eu tenho aqui, ó, deixa eu compartilhar a tela toda. Começar se eu mexer aqui. Aí, eh, então esse aqui da, eh, esse aqui da tela e assinatura, ele é esse épico aqui. Eu vou passar ele para dona, então, tá? Para não ficar segurando muito mais aqui, que é o de layout,

**Renata Dias Batista:** Okej.

**Guilherme Malinski:** era a última tarefa que você tava tocando, tá? Dá pra don aqui. Natã fechou lá, mas eu não sei porque que aqui não fecha, mas tudo bem. Beleza?

  
  

### **00:10:05**

  

**Guilherme Malinski:** Aí a gente tem aqui ainda um outro épico que é o do contrax outros segmentos aqui. Anatã, eu vi que tem essa daqui dos testes integrados. Você acha que vai perdurar mais do que hoje aqui essa tesque sua com que a galera

**Natan Rodrigues De Oliveira:** Ô,

**Guilherme Malinski:** tá fazendo

**Natan Rodrigues De Oliveira:** Gui, era mais pra gente refletir algum algum trabalho que a gente tivesse,

**Guilherme Malinski:** lá?

**Natan Rodrigues De Oliveira:** sabe? Mas acho que dá para fechar,

**Guilherme Malinski:** Tá,

**Natan Rodrigues De Oliveira:** tá?

**Guilherme Malinski:** tá,

**Natan Rodrigues De Oliveira:** Acho que dá para fechar para não ficar segurando aí também,

**Guilherme Malinski:** tá.

**Natan Rodrigues De Oliveira:** né?

**Guilherme Malinski:** É, é que eu não vejo o problema de segurar se tiver realmente coisa pra gente fazer, que eles estão testando ainda, né? Acho que não foi não foi finalizada essa migração, né? Acho que eu vou deixar ela aqui e aí no seu repasse a gente pode passar essa mesma tes para alguém continuar acompanhando, sabe? os testes lá e subindo as alterações.

**Natan Rodrigues De Oliveira:** Tudo bem?

**Guilherme Malinski:** Essa daqui, ó,

**Natan Rodrigues De Oliveira:** Fechou?

  
  

### **00:10:49**

  

**Guilherme Malinski:** do ajuste de ler débitos veiculares separadamente e enviá-los ao banquinho. Só uma dúvida, hoje a gente já busca o total de débitos que estão na LP e a gente já avisa lá o banquinho que vai ter débito e vai gerar aquele popup vermelho, né? Isso acontece, certo? Tá?

**Natan Rodrigues De Oliveira:** acontece,

**Guilherme Malinski:** O que a gente não faz é detalhadamente receber esses déficitos e informá-los para algum campo lá no banquinho, que é justamente essa atividade, né?

**Natan Rodrigues De Oliveira:** não. A gente já a gente já consegue receber detalhadamente. A gente só não passa pro banquinho detalhadamente.

**Guilherme Malinski:** Tá, tá bom, perfeito.

**Natan Rodrigues De Oliveira:** É mais fácil

**Guilherme Malinski:** Essa da, tá,

**Natan Rodrigues De Oliveira:** ainda.

**Guilherme Malinski:** essa daqui eu tô pensando em cancelar ela aqui porque a Tati, o agora que o Edu Costa voltou de férias, eles, ele tá ajudando ela nessa discussão e aí acredito que não vai ser pra gente fazer.

**Natan Rodrigues De Oliveira:** Hum.

**Guilherme Malinski:** Então, se por algum motivo surgir, aí eu crio uma nova tarefa aqui no board, tá? Eu vou cancelar ela aqui e aí eu deixo ela de histórico dentro desse mesmo app.

  
  

### **00:11:39**

  

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** Eu já passo ele para não para don não, mas vai ter que deixar ele aqui por conta da outra tesque de acompanhamento. Mas pelo menos só fica ela aqui agora pra gente fechar.

**Natan Rodrigues De Oliveira:** Tá.

**Guilherme Malinski:** Beleza? Aí aqui no roadmap a gente tem a assinatura automática do contrato. Ô Maon, eu avisei lá o time de Legal, deixa eu só ver aqui o status para eles poderem validar aquele documento lá, tá? Porque eles falaram que antes de assinar, acho que até por isso que a Júlia não assinou, eles precisariam fazer uma validação lá desse termo aí. Não sei se eles já chegaram a assinar alguma coisa aí. Ainda não, né?

**Maicon Barbosa Fiuza:** Cara, não, porque eu olhei aqui,

**Guilherme Malinski:** Tá,

**Maicon Barbosa Fiuza:** não tinha não tava assinado ainda não.

**Guilherme Malinski:** tá. Deixa eu só dar uma cobrada aqui. Boa, perguntei aqui. E aí, o que que tem além de pendente da além da assinatura do termo? Só.

**Maicon Barbosa Fiuza:** Só falta subir ali também o um perzinho no contrats ali que eu não tinha subido.

  
  

### **00:12:46**

  

**Maicon Barbosa Fiuza:** Vou terminar de testar ele hoje. Aí minha ideia é subir ele entre hoje e a sexta ali.

**Guilherme Malinski:** Tá

**Maicon Barbosa Fiuza:** Aí estaria tudo meado. Só seria ligar a flag ali quando assinar.

**Guilherme Malinski:** perfeito,

**Maicon Barbosa Fiuza:** a relacionar o termo.

**Guilherme Malinski:** mano. Beleza. O do rollout da P 1.9 para 3.0 é justamente o que o Renato comentou ali na dele, né? A gente já testou todo o fluxo de staging ali e aí a gente quer ir ligando em produção ali na parte da tarde para ir acompanhando esse fluxo aqui para ver se vai ter algum impacto na hora que a gente migrar e isso ser de forma transparente ali pros outros produtos, né, sem impacto nenhum nas esteiras deles. E aí a gente vai acompanhar, então ele segue aqui em andamento ainda até que a gente garanta que tá tudo certo. Beleza? Uma vez que tem duas tarefas já entregues aqui, o Natan vai sair de férias aí, tudo bem? Ele só continuar no que ele tá olhando ali por enquanto. A gente tem algumas tarefas que a gente já pode puxar aqui, tá?

  
  

### **00:13:37**

  

**Guilherme Malinski:** Uma delas é esse adequar autonova esteira em contracts, tá? Aí eu criei um épico aqui detalhando um pouco mais que só para resumir, né? Hoje Contrax, ele tá usando uma estrutura antiga para entrar aqui em Contrax, que era aquela primeira versão que a gente tinha, na qual o produto ele não tem o domínio do template de contrato. A gente em controx fica, né, não é a não é com toda a regra de negócio, mas a gente tem regra de negócio do produto aqui dentro de casa, uma vez que tá usando essa estrutura. E eles também não conseguem se beneficiar de tá utilizando o wid de assinatura em tela, uma vez que essa estrutura tá sendo usada de forma antiga, tá? Então, pensando naquela tarefa que o Natan puxou de redesenho de contracts para que tenha uma estrutura cada vez mais agnóstica de produtos aqui em contratos, para que fique fácil outros produtos entrarem, a gente orquestrar isso só como se a gente fosse realmente um emissor de contrato e gestor de assinatura e o resto não fica com a gente. Autoeco Nova Esteira também precisa entrar nesse bolo e ficar dessa forma aqui também, tá? Então esse épico aqui eu detalhei um pouquinho aqui mais ou menos aqui do que que a gente tá tá prevendo aqui para poder fazer, tá?

  
  

### **00:14:55**

  

**Guilherme Malinski:** Essa alteração aqui para lá. Aí aqui eu só não sei muito bem como que a a gente começa a passar os direcionais aqui, né, pro para quem for puxar essa tarefa aqui, mas ela vai ser totalmente inersc lá dentro de orquestração. E aí o Renato é que tem bastante contexto lá para tá apoiando a gente aqui, tá? E como que a gente vai se dividir, se a gente vai entrar numa agenda em paralelo lá com eles. E aí eu não sei se ele vai entrar hoje, mas eu queria até ver com ele lá se a gente ia conseguir fazer de alguma forma isso, tá? Esse métricas aqui eu vou tirar que a gente não vai trabalhar com essa métrica aqui agora. Mas é isso, tá? Hoje a gente vai ter que fazer essa migração lá pra autoecity nova esteira. E da mesma forma, uma vez que a gente finaliza essa, eu já vou começar a fazer um discovery dessa aqui de adequal consignado em Contrax. É a mesma coisa, tá? Contrax usa uma versão totalmente antiga lá para passar por Contrax, que no fim do dia a gente gerencia muita coisa desse processo também e separar as caixinhas, sabe? consignado cuidar da estrutura de negócio, a gente só fazer a emissão do contrato e trafegar isso lá pro banquinho também sem nenhum impacto, tá bom?

  
  

### **00:16:00**

  

**Guilherme Malinski:** Mas a primeira é essa daqui. Aí ela contempla primeiro a spike pra gente ver o que que vai precisar realizar aqui dentro, tá? A gente não sabe todos os ajustes que vão ser mapeados, então desse épico precisa sair uma spike aqui pra gente poder identificar o que que vai precisar ajustar. E aí, essa spike tem que ser com o Renato lá, eu entendo, para mapear essas tarefas com a gente aqui pra gente poder puxar. E eu acho que é isso, tá? No no geral, bem geralzão aqui. Aqui tem bastante detalhe aqui, tá? Eu vou pegar os principais stakeholders lá também de de orquestração para detalhar aqui para alguma dúvida, alguma coisa do tipo, a gente já saber quem procurar, tá? Mas essa daqui vai ser uma bem importante ali para que cada vez mais a gente tenha um fluxo, todo mundo passando pelo mesmo fluxo e um fluxo atualizado, que é o que a gente vai dar manutenção aqui, tá? Vocês têm alguma dúvida, alguma coisa aí, R? Esse daqui eu só vou ver lá com o Renato que é como você que liberou de tarefa, como que a gente vai puxar esse tema aqui, tá? Eu tinha falado com o Henrique mais cedo e aí ele falou pra gente passar essa tarefa aqui e a gente ir conversando junto, tá?

  
  

### **00:16:59**

  

**Guilherme Malinski:** Para ver como que a gente consegue pedir um inercurarse lá, a galera apoiar, ver se vai precisar configurar alguma coisa de ambiente ou não,

**Renata Dias Batista:** Угу.

**Guilherme Malinski:** para eles irem apoiando a gente, destravando, tá? Mas primeira coisa é o spike mesmo. Aqui eu vou só avisar o Renato que a gente já quer puxar essa tarefa. ver se tem algum impeditivo do lado dele para já ir liberando ela para você aqui, tá? Mas o primeiro dela é o spike mesmo, tá bom?

**Renata Dias Batista:** Beleza.

**Guilherme Malinski:** Boa? Aí a gente tem outros temas aqui que ainda vão chegar, mas tem o adequa consignado que é o que eu comentei. Vai ter de esse de consignado aqui antes de eu passar pro próximo. O Aurélio já deu um toque que ele parece que ele é bem grande, né? Pra gente poder fazer esses ajustes lá, porque tem muita coisa que acontece nesse fluxo pra gente não quebrar nada. Então, quando a gente for puxar ele aqui, eu só tô vendo lá com a Malu se quem que vai poder apoiar a gente nisso pra gente poder fazer o spike a descoberta primeiro antes de passar essa tarefa.

  
  

### **00:17:52**

  

**Guilherme Malinski:** Mas aí até semana que vem ali eu já consigo finalizar isso e já deixo no jeito também. Mas aqui eu entendo que vai ter um uma descoberta. tá bem grande pra gente fazer lá em consignado. O Renato consegue apoiar também porque o Renato veio de lá, né? Pelo que eu tenho de contexto, ele tem bastante conhecimento. E aqui antes da gente fazer é mapear o spike, ver o esforço. A gente vai ver juntos daí após mapear das tarefas que a gente vai ter que executar, o tempo que ia levar para fazer essa migração e se ela ia fazer sentido mesmo, tá? Aqui pensando em assinatura em tela para consignado, a gente tem um ganho, eu já até levantei esse número, é bem legal assim o ganho. Eh, 3 milhões a mais de originação no mês que a gente teria por tá facilitando a assinatura do cliente na tela. Isso consignado representa aproximadamente 133.000 de originação ali por dia, né? Porque os contratos de consignado eles vêm grande volume diariamente e aí o acumulado disso é muito muita coisa, né? No mês ali. Então a Malu me ajudou a levantar esse número de esteira e de funinho lá e ela traz que realmente é um grande benefício para eles terem assinatura na tela do cliente, porque hoje existem alguns problemas do e-mail, do SMS do cliente, não tá recebendo às vezes o contrato para assinar.

  
  

### **00:19:05**

  

**Guilherme Malinski:** Isso gera um retrabalho lá para o time de N1 pegar às vezes esse esse e-mail. Não sei muito bem como que funciona, mas ela falou que existe esse problema. pro cliente não assinar, né? E também tem muito aquela da compra por impulso, né? Ela falou que isso daí é uma coisa que lá eles eles tentam facilitar o máximo a esteira pro cliente contratar já e nem ver que aconteceu isso, né? Então o meu Nobank mesmo, outro dia eu tava navegando aqui, eu quase comprei um produto de render dinheiro lá na minha na meu bagulho aqui do do Nubank, eu nem vi, cara, de tão fácil que é a esteira, sabe? Então é a mesma mesma ideia para conseguir nada. Uma vez que tá tudo fácil na frente do cara, ele inconscientemente vai clicar e já vai assinar, tá? Então aqui o ganho é muito, muito bom para consignado. Aqui eu entendo que o esforço dos dois, tá, das duas adequações que a gente vai fazer, que eu puxei o que eu pedi o inercurarse até para dar mais visibilidade pro nosso time, tá? Eu entendo que o inercurers ele é mais não é tão não é para ser puxado toda hora, mas como eles não conseguiriam priorizar do lado deles, eu acho que é uma boa oportunidade pra gente dar essa visão, sabe, do nosso time também, da gente ter entregável bom para cá, porque no geral o contract aqui ele vai ter a principal o principal ganho das atividades vai ser quando a gente fizer alguma coisa para outro time, né?

  
  

### **00:20:21**

  

**Guilherme Malinski:** Então esses daqui eles vão possibilitar essa assinatura em tela que já traz um baita de um ganho aqui. Beleza? Aí depois a gente tem o Migrade SCD para Acredita Fintec. Esse daqui é outro gigantesco lá. Eu pedi um pro Aurélio um pouco mais de detalhe. Ele falou que aqui tem bastante coisa pra gente primeiro mapear certinho do que que seria isso. Então eu botei ele lá pra frente até para ter o time todo completo aqui pra gente se dividir nesses spikes aqui. A gente ter várias tarefas também pra gente puxar junto, a gente tem o mesmo contexto aqui para acabar não esquecendo de nada, tá? Outro que vai vir é o contrato assinado no app. Hoje, a momento que o cliente assina o nosso contrato ou de autoe equity consignado, home passa. passa por aqui, mas quando passar, a ideia é que todos esses contratos assinados fiquem lá no app. O cliente baixa o aplicativo para poder acompanhar a gestão do crédito e também o seu contrato assinado lá disponível para ele visualizar. Hoje isso não existe e existe um grande volume de chamados abertos lá com o time de CX, que é de comunicação com o cliente para pedir esses contratos assinados.

  
  

### **00:21:20**

  

**Guilherme Malinski:** Então o cliente às vezes perde e fala: "p\*\*\*, quero o meu contrato que eu assinei lá de autoe". Ele abre um chamado, a gente abre internamente um chamado pro time de N1 pegar esse contrato assinado e depois mandar lá pro cliente. Lá em Altofim é muito recorrente. Então, se a gente já tem lá o portal dentro uma aba lá no app disponível para esse contrato assinado, isso aqui é perfeito. Aqui é o time de app que vai puxar essa atividade de fronte lá no app. a gente só vai apoiar e disponibilizar os end points que eles precisam para que eles consigam eh liberar a visualização desses contratos lá dentro do app, tá? Eu entendo que já tem esse end point para consultar os contratos assinados a partir de um parâmetro de busca, pode ser um número de contrato, pode ser alguma outra coisa, mas a implementação lá, eu não sei se o quando a gente pensa em migrar esse CD para Creditas Fintec, isso muda, tá? Aonde eu vou buscar a base de dados, eu não faço ideia, tá? Então, por isso que eu deixei ele aqui ainda como uma pequena dependência para essa entrega sair do nosso lado, essa dependência, tá?

  
  

### **00:22:21**

  

**Guilherme Malinski:** O outro é da experiência de assinatura pro garantidor. Hoje quando o o solicitante do crédito vai assinar uma proposta e tem um garantidor, ele assina e esse garantidor também precisa assinar esse contrato aqui com a gente. Só que pro solicitante ele não sabe como que tá o status às vezes do da situação do garantidor. Então ele acaba assinando. E aí a gente mostraria a próxima tela que aquela de sucesso. seu dinheiro vai cair nas próximas horas, o que é uma mentira pro garantidor. A gente só vai fazer a solicitação de desembolso, uma vez que os dois assinam. Então aqui eu tava pensando com a Érica, a gente desenhou um pouco essa experiência do garantidor para que pro solicitante pelo menos fique visível que se o garantidor ainda não assinou, precisa lá dar uma cobradinha pro garantidor assinar para aí sim a gente conseguir fazer uma solicitação de desembolso, tá? Então aqui é mais ajuste de experiência ali do fronte, tá bom? E aí é isso que a gente tá pensando ali. Isso aqui eu deixei bem pra frente porque quem tem que puxar a discussão principal de como que quer é a TAT lá de orquestração e o que mexe no produto de alta para ver como que eles vão se dividir com isso aqui, tá?

  
  

### **00:23:28**

  

**Guilherme Malinski:** E aí a gente poder ter o approve deles também para essa experiência, tá bom? O backofice, que é uma coisa que a Renata perguntou, ele ficou lá pra frente. Opa. Ele ficou lá para frente porque esse backoffice nosso, ele não seria feito dentro do backoffice mesmo em si. Ele é feito num visualizador de lap lá que eles estão chamando, que é só para visualizar algumas condições de contrato e ainda não foi priorizado. Então, é uma coisa que eu vou discutir com a TAT para ver quando que ela precisa e se ela vai se ela vai usar todos os nossos end points de contra isso aqui que é a geração, o cancelamento do contrato, a visualização do histórico de todos os contratos para aquela LP. Agora que a gente fez aquele ajuste também de vários contratos pra mesma lap, né? Antes era só um por láp, alguma coisa do tipo. Agora a gente consegue ter isso lá também, só para ver se é isso mesmo que ela vai que ela vai aprovar pra gente fazer ou se vai ser uma coisa diferente, tá? Então eu deixei ele bem paraa frente que ele tá em discussão aqui ainda. Beleza? Esse daqui eu tô puxando um discovery da base analítica.

  
  

### **00:24:28**

  

**Guilherme Malinski:** Acho que de todo contrax, não é nem só de CCB mãe, mas aonde deveria ficar, né? Essa estrutura aqui eu tô puxando lá com a moça de produto de eh não é database, esqueci o nome da do da área dela lá, mas é data products, eu acho. Acho que essa é a área dela. Eh, tô fazendo esse discovery junto com ela, inclusive desse daqui do Migrade Mongo para Peggers, pra gente ver de puxar em Q4. Então, já tô tentando organizar algumas discussões pra gente ficar preparado para lá em Q4 eles derem o approve na nossa PI Plan, que é uma reunião que vocês participaram no, acho que no primeiro quarter lá que junta todo mundo, vê se eles vão fazer ou não com a gente, que é justamente sobre esse ponto. Então, já tô meio que mapeando algumas coisas, vai cair alguma tarefa de Spike aqui pra gente, eu entendo em algum momento pra gente mapear o que vai precisar fazer, mas antes eu tô mais na discussão ali de negócio ali, de como que a gente faria, se tem algum ganho. Tô buscando essas oportunidades ali primeiro para ter mais força essa iniciativa aqui no Burd, tá? Outro que eu tô olhando, eu tenho que eu só vou fazer uma separação aqui depois que é do que que eu tô fazendo discovery, né?

  
  

### **00:25:33**

  

**Guilherme Malinski:** Mas isso aqui não necessariamente já vai puxar. É de home lá em de contracts em home, né? Então a gente entendeu com Aurélio que a nossa hoje contract ele tá muito acoplado com funções que a gente não deveria cuidar, deveria ser uma aplicação totalmente separado. Uma delas é solicitar o pagamento. Isso não deveria ser a nossa aplicação de contrax. deveria ser uma outra. Isso ainda tá em discussão, sabe? Então, a visão de futuro de contrax depende muito de do que que a o time técnico lá, o Aurélio o Ronaldo, eles estão mapeando pra gente fazer. Mas já é decidido que a gente não deveria cuidar disso, muito menos do onboarding servicing, que hoje é a gente que cuida também tem que ficar responsável por fazer essa ponte. Isso deveria ser uma outra aplicação ou do banquinho alguma coisa para fazer, tá? Mas no fim é a nossa principal desse squad é migrar todos os produtos que geram um contrato de que precisam gerar um contrato ali, passar aqui por contracts e apenas e fazer a gestão de assinatura desses contratos. É apenas isso que a gente faz. E aí, óbvio que até chegar lá tem muita coisa técnica que a gente precisa ajustar aqui dentro do time, tá?

  
  

### **00:26:37**

  

**Guilherme Malinski:** Então eu tô contando muito com a ajuda do Aurélio ali para me dar essa visão ali e quando ele vai me passando, eu vou trazendo para vocês, tá? Eu tô pensando também em puxar uma agenda que é um discovery contínuo para sempre tocar nesses temas de contem sabendo diariamente ali o que que a gente tá conversando, tá? Só teve um papo até agora, então podem ficar tranquilos também para vocês não perderam muita coisa ainda, tá bom? Mas eu acho que é isso, tá galera? Acho que vamos focar nesses dois aqui primeiro. O assinatura automática, que é o que o Michael já tá tocando, já deu uma cobrada aqui no pessoal e esse daqui de adequar autoecut nova esteira aqui em cont. Logo em sequência a gente já olha pro de consignado aqui também, beleza? Deixando o migrar o SCD para acredit depois, visto que ele não tem um ganho já de primeiro primeira mão mapeado, né? O de consignado já tem bastante ganho ali pra gente, tá? E aí aqui eu vou, uma coisa que eu não tava fazendo é eu vou considerar o tempo da spike aqui dentro também do board pra galera ter visão que a gente tá é um trabalho querendo ou não, a gente mapear tudo que vai precisar fazer as histórias aqui também para pra galera não achar que a gente só ah com uma semana sem nada no board, não tava tocando nada, até para dar uma uma melhor visibilidade do que que a gente tá tratando.

  
  

### **00:27:49**

  

**Guilherme Malinski:** Beleza? E se eu passar lá paraa Tati também, que ela tá fazendo um reporte do nosso roadmap, eu tô querendo cuidar melhor disso, porque às vezes ela fala que a gente ficou uma semana lá vazio no BG, mas não era que tava vazio, né? A gente tava numa spike, tava finalizando algumas coisas. Beleza, caras? Eu acho que é tudo isso, só tudo isso aqui. E aí eu vou chamar o Renato, tá, para falar dessa daqui. Eu já vou mandar ali no nosso canal mesmo de contrax e pedir um apoio dele lá para ver se a gente consegue começar já essa história aqui, beleza?

**Renata Dias Batista:** Uhum.

**Guilherme Malinski:** Boa, galera. Só tudo isso. Então,

**Natan Rodrigues De Oliveira:** OK. Eh,

**Guilherme Malinski:** fala aí,

**Natan Rodrigues De Oliveira:** duas coisas aí. Eh, sobre aquele card que você comentou, pera aí, perdão. Aquele card que você comentou do estudo da migração do mongo para pôst, você comentou que tava tentando achar alguma justificativa de negócio. E aí quando você falou isso, eu também tentei achar aqui, né?

  
  

### **00:28:41**

  

**Natan Rodrigues De Oliveira:** Mas confesso que eu eu entendo que é muito um ganho muito mais paraa engenharia, tá? Porque a depender, quer dizer, independente do banco, eu acho que para negócios fica um pouco mais transparente se a gente tá salvando em mongol postures. Mas vale lembrar que lá na PI Planning de Q2,

**Guilherme Malinski:** Sim.

**Natan Rodrigues De Oliveira:** né, que a gente participou todo mundo junto, eh, o pessoal de data falou que é uma é uma regra da empresa, então assim, todo mundo tem que fazer essa migração eventualmente. Eles não querem que a gente use mongo aqui sem postgers. Então, acho que é uma justificativa muito mais alinhada à engenharia do que exatamente a negócio, tá? Só para te ajudar aí, tá? Porque realmente seria muito muito difícil, do meu ponto de vista, justificar sobre uma perspectiva de negócio essa migração de banco.

**Guilherme Malinski:** Não, perfeito, mano. Anotei aqui.

**Natan Rodrigues De Oliveira:** E aí,

**Guilherme Malinski:** Pode falar.

**Natan Rodrigues De Oliveira:** e aí um segundo ponto eh as minhas férias começa eh basicamente amanhã, mas eu só vou ficar W2, tá? Eu já volto em W3.

  
  

### **00:29:41**

  

**Natan Rodrigues De Oliveira:** Eu não sei se tu tava com essa visão aí.

**Guilherme Malinski:** Tá boa. Ah, tá bom.

**Natan Rodrigues De Oliveira:** para você se organizar melhor aí.

**Guilherme Malinski:** Dia 20, W3 já. Nossa, tá voando do tempo, mano. Hoje dia 8, mano. Dia 20 aqui,

**Natan Rodrigues De Oliveira:** É,

**Guilherme Malinski:** mano. W3. É isso aí. Não,

**Natan Rodrigues De Oliveira:** mano.

**Guilherme Malinski:** beleza. Dá para eu trazer mais uma tarefa para cá. até lá. Eu já agilizo essa daqui da do garantidor pra gente ter três tarefas aí junto.

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** paralelizar.

**Natan Rodrigues De Oliveira:** Só para tu ficar aí,

**Guilherme Malinski:** Beleza,

**Natan Rodrigues De Oliveira:** beleza? Para tu ficar com com isso em

**Guilherme Malinski:** não tro eu vou colocar aqui também, mano. Eu eu antes eu fazer isso aqui no na outra squad lá,

**Natan Rodrigues De Oliveira:** mente.

**Guilherme Malinski:** p\*\*\*\*, não consigo copiar o bagulho, mano. Esse aqui, ó, não tá tendo em perce, mas tá tendo as férias do meu mano Natã.

  
  

### **00:30:17**

  

**Guilherme Malinski:** Então, vou pôr aqui.

**Natan Rodrigues De Oliveira:** Fechou.

**Guilherme Malinski:** Daí já deixa visível aqui, tá? Você sair de férias, ficar só a W2. Boa. Maravilha. Aqui não tem person também, só em setembro. Ô glória. p\*\*\* que pariu. Bele galera, é isso. Fechou. Eu vou mandar ali no canal então desse daqui da tarefa que eu acabei de abrir aqui da Decout no Nova Esteira. E aí eu vou pedindo um apoio ali do do Renato para pra gente começar esses papos aqui. Beleza? É isso. Vai fazer seu repasse aí, né? Quer aproveitar a agenda ou quer ir para outra lá? Acho que ir pra outra, né, para ficar salvo naquela agenda do histórico.

**Natan Rodrigues De Oliveira:** É, pode ser. É verdade.

**Guilherme Malinski:** Beleza,

**Natan Rodrigues De Oliveira:** Verdade.

**Guilherme Malinski:** vamos lá para outra. Então, eu vou entrar daqui a pouco,

**Natan Rodrigues De Oliveira:** Valeu.

**Guilherme Malinski:** tá? Tem outra agenda bem agora.

**Natan Rodrigues De Oliveira:** Em paz.

**Guilherme Malinski:** Beleza,

**Natan Rodrigues De Oliveira:** Valeu. Falou.

**Guilherme Malinski:** valeu.

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** Já vou lá. Grava para mim, tá? Por favor, alguém, se puder, aquela agenda do Natã.

**Maicon Barbosa Fiuza:** A gente põe lá. Uhum.

**Guilherme Malinski:** Obrigado.

  
  

### **A transcrição foi encerrada após 00:31:27**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr