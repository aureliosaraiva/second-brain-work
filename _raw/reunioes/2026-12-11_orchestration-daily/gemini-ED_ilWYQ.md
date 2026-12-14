# **✍️ Notas rápidas**  

***avalie a nova guia "Notas rápidas"*** *respondendo a uma* [*pesquisa curta*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=b06z6_o7UVddoklHkZVBDxIWOAIIigIgABgFCA&entryPoint=footerQuickNotes&isGoogler=False&lang=pt-BR)*.*

  

## **\[Orchestration\] Daily**

  

dez. 11, 2026

[Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leonardo Willers Alves Pinto](mailto:leonardo.willers@creditas.com)

  

Revisão de pull requests e alinhamento de fluxos de crédito com planejamento de migração gradual de sistemas legados

  

## **Atualizações na Esteira de Crédito e Orquestrador**

  - Vinicius atualizou os PRs para que o proposal reaja à nova step de análise de crédito.
  - Vinicius implementou verificação no handler para distinguir leads legados da nova esteira de crédito.
  - Gustavo sugeriu um período de convivência faseada para a transição da equipe de operações.
  - Renato projetou a desativação definitiva da esteira antiga entre fevereiro e março.

  

## **Validação de Funcionalidades e Testes**

  - Leonardo entregou o PR após realizar testes e alinhamento de backoffice com Gustavo.
  - Gustavo validou o PR de Leonardo, englobando o redirecionamento de leads e revalidação de renda.
  - Renato explicou que o fallback inteligente descarta dados na nova esteira e os reabilita na antiga.

  

## **Tratamento de Erros e Revisão de PRs**

  - Marcelo identificou o bug L1604 que descarta aplicações incorretamente em vez de retornar ao fluxo comercial.
  - Mariana e Gustavo analisarão a correção do bug L1604 no orquestrador em alinhamento posterior.
  - Gustavo solicitou a revisão do PR de Lon Proposal com a aprovação obrigatória do time de NR.

  

## **Próximas etapas**

  - \[Vinicius Rodrigues\] Analisar PR 265: Verificar se o PR 265 do CJ web tem relação com a implementação de bloqueio.
  - \[Mariana Munari\] Enviar tarefas: Compartilhar o link das tarefas de desenvolvimento finalizadas.
  - \[Marcelo Rodrigues\] Revisar PR 1099: Realizar a revisão do PR 1099 pendente.
  - \[Gustavo Bertolino\] Criar onboarding: Estruturar o documento de onboarding utilizando os insumos recebidos.
  - \[Leonardo Willers Alves Pinto\] Fornecer insumos: Enviar informações e lacunas identificadas para o documento de onboarding.
  - \[Gustavo Bertolino\] Habilitar workflow: Ativar o fluxo de trabalho no orquestrador.
  - \[Gustavo Bertolino\] Habilitar edição: Configurar a edição no backoffice para permitir a emissão de sinais ao orquestrador.
  - \[Gustavo Bertolino, Leonardo Willers Alves Pinto\] Parear funcionalidades: Realizar pareamento para explicar o funcionamento dos identificadores de alteração.
  - \[Mariana Munari, Gustavo Bertolino\] Corrigir bug: Investigar e solucionar o erro L1604 que causa o descarte indevido de propostas.
  - \[The group\] Revisar PR: Analisar o PR de Lon Proposal para permitir a subida das alterações.

  
  
  
  

**Quer ver mais?** [Ver as anotações completas  
](about:blank)Dica: você pode acessar as anotações completas na barra lateral esquerda sempre que quiser.

  
  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações****  
***](https://support.google.com/meet/answer/14754931)

# **ð Notas completas***  
*

 dez. 11, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leonardo Willers Alves Pinto](mailto:leonardo.willers@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEyMTFUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?usp=drive_web&tab=t.6vnpcta47dnh) 

  
  

### **Resumo**

Revisão de pull requests e alinhamento de fluxos de crédito com planejamento de migração gradual de sistemas legados  
  
**Pull Requests e Workflows**  
Pull request relacionado a bloqueios foi fechado após testes sem impactos. Unificação de workflows avançou com ajustes pendentes em testes instáveis.  
  
**Migração de Crédito e Staging**  
Envio de pull requests para consolidar a nova etapa de análise de crédito com faseamento para legados. Testes em staging validaram o backoffice e ferramentas de override.  
  
**Fallback e Desativação**  
Fallback inteligente operará até o primeiro trimestre para permitir desativação da esteira antiga. Revisões finais foram solicitadas para conclusão dos deploys.

  
  

### **Decisões**

## **Alinhada**

  - **Faseamento da convivência da análise de crédito** A equipe definiu implementar o faseamento da convivência para a análise de crédito, aplicando primeiro na estrutura interna e depois na externa.

  
  

### **Próximas etapas**

  - \[Vinicius Rodrigues\] Analisar PR 265: Verificar se o PR 265 do CJ web tem relação com a implementação de bloqueio.
  - \[Mariana Munari\] Enviar tarefas: Compartilhar o link das tarefas de desenvolvimento finalizadas.
  - \[Marcelo Rodrigues\] Revisar PR 1099: Realizar a revisão do PR 1099 pendente.
  - \[Gustavo Bertolino\] Criar onboarding: Estruturar o documento de onboarding utilizando os insumos recebidos.
  - \[Leonardo Willers Alves Pinto\] Fornecer insumos: Enviar informações e lacunas identificadas para o documento de onboarding.
  - \[Gustavo Bertolino\] Habilitar workflow: Ativar o fluxo de trabalho no orquestrador.
  - \[Gustavo Bertolino\] Habilitar edição: Configurar a edição no backoffice para permitir a emissão de sinais ao orquestrador.
  - \[Gustavo Bertolino, Leonardo Willers Alves Pinto\] Parear funcionalidades: Realizar pareamento para explicar o funcionamento dos identificadores de alteração.
  - \[Mariana Munari, Gustavo Bertolino\] Corrigir bug: Investigar e solucionar o erro L1604 que causa o descarte indevido de propostas.
  - \[The group\] Revisar PR: Analisar o PR de Lon Proposal para permitir a subida das alterações.

  
  

### **Detalhes**

**Verificação de Pull Request Aberto no CJ web**: Gustavo Bertolino questionou Vinicius Rodrigues sobre a relação de um PR aberto (número 265) no CJ web com a implementação de bloqueios ([00:04:33](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.qr95cgwsqpg2)). Vinicius Rodrigues verificou o item e esclareceu que tratava-se de uma precaução de cache na Hubs, garantindo a limpeza de dados locais para evitar que etapas de proposal choice viessem pendentes sem marcação em análises de crédito. Vinicius Rodrigues mencionou a possibilidade de fechamento do PR, pois a tarefa associada havia sido cancelada por se tratar de um caso específico de dados ao vivo ([00:06:33](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.adgqv96tp8fj)).

-----

**Fechamento de Pull Request e Alinhamento de Tarefas**: Vinicius Rodrigues confirmou o fechamento definitivo do PR após testes de estresse realizados por Gustavo Bertolino e Leonardo Willers Alves Pinto na Hubs, os quais comprovaram a ausência de impactos. Mariana Munari iniciou a apresentação de suas atualizações, informando o posicionamento de novas tarefas e a finalização de demandas após tirar dúvidas com Renato Filippelli ([00:07:46](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.nw7aknfd5quj)). Mariana Munari também mencionou investigações abertas sobre bots e diferenciadores para validação de backend ([00:08:53](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.o4eaj2j1lv9t)).

-----

**Unificação de Workflows e Testes Instáveis**: Marcelo Rodrigues (Marcelinho) relatou o sucesso na mesclagem da documentação de unificação de workflows, apontando que restrições de escrita de etapas encontravam-se retidas devido a um teste instável com falha de memória na stack ([00:08:53](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.o4eaj2j1lv9t)). Marcelo Rodrigues (Marcelinho) solicitou a Renato Filippelli a revisão do PR número 1099 para solucionar o entrave nos testes. Renato Filippelli relatou o andamento do fallback inteligente no Flagmit, mencionando descartes na nova esteira, reabilitação na antiga e dúvidas operacionais levantadas pelo time de Ronaldo ([00:10:13](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.j0xjtotyobce)).

-----

**Migração para a Nova Etapa de Análise de Crédito**: Vinicius Rodrigues informou o envio de PRs para que a proposal reaja à nova etapa de análise de crédito de forma consolidada, onde a etapa executa todas as validações. Após essas etapas, o orquestrador deixará de emitir o credit analysis tradicional para emitir o credit analysis automatic, embora Gustavo Bertolino e Vinicius Rodrigues tenham pontuado a necessidade de verificar a manutenção do código antigo para atender o time de top que ainda utiliza o modelo legado ([00:11:21](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.p2g4unmol18w)). Gustavo Bertolino propôs um faseamento da convivência, aplicando primeiro a convivência interna antes da migração do time externo. Vinicius Rodrigues destacou que o manipulador padrão verifica no histórico se o lead pertence ao legado, garantindo que o resultado da política não reaja de ambas as formas simultaneamente ([00:12:39](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.knxzdyngp7zw)).

-----

**Validação de Backoffice e Ferramental em Staging**: Leonardo Willers Alves Pinto relatou alinhamento técnico com Gustavo Bertolino sobre backoffice e testes, com a entrega de um PR validado e testes bem-sucedidos em ambiente de staging ([00:13:30](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.w83szy5244s1)). Gustavo Bertolino detalhou a revisão de fluxos do orquestrador, ferramentas de override e scripts de Cloud para criação de lápis em staging, estruturando um documento de onboarding baseado nos apontamentos e lacunas trazidos por Leonardo Willers Alves Pinto. Gustavo Bertolino validou a funcionalidade de forçar leads para a mesa e revalidou cadeias de renda e precificação, planejando focar na habilitação do workflow no orquestrador e edição no backoffice ([00:14:22](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.jt1dqwiiymy)).

-----

**Investigação de Bug de Refluxo de Condições**: Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues discutiram o bug número 1604, em que a rejeição interna no backoffice de refluxo de condições estava descartando a lap sem motivo, em vez de retornar o fluxo para o comercial ([00:19:07](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.meluwyae56lv)). Marcelo Rodrigues (Marcelinho) apontou que o comportamento incorreto decorria de falha na leitura do motivo interno pelo orquestrador, enquanto Vinicius Rodrigues ponderou sobre a necessidade de validar se a operação estava selecionando corretamente os motivos ([00:20:57](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.uca6oli1nzjj)). Gustavo Bertolino e Mariana Munari planejaram analisar o problema após a reunião de sniper para abrir um card de correção com testes automatizados ([00:23:27](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.ulexk3ktih0u)).

-----

**Tratamento de Motivos de Rejeição no Fallback Inteligente**: Gustavo Bertolino questionou Renato Filippelli sobre o mapeamento do motivo de rejeição genérico "outros" na operação assistida e sua integração ao fallback inteligente. Renato Filippelli esclareceu que, embora o mecanismo de fallback consiga religar eventos estruturais presentes no payload de atualização da aplicação, o motivo genérico "outros" não foi parametrizado para religação na esteira antiga por falta de semântica de negócio clara ([00:24:32](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.x4lhlvkzsezn)). Renato Filippelli acrescentou que, caso o cenário ocorra futuramente, a inclusão será reavaliada conforme a necessidade ([00:28:15](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.mnpoprbx2hz3)).

-----

**Cronograma de Desativação da Esteira Antiga**: Renato Filippelli estimou a operação do fallback inteligente até os meses de fevereiro e março, período previsto para a desativação definitiva da esteira antiga, ressalvando que o cumprimento do prazo dependerá do andamento do projeto. Vinicius Rodrigues destacou que o monitoramento permite ranquear os principais motivos que cainham na esteira antiga para implementar os gaps remanescentes na nova esteira de forma gradual. Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues comentaram sobre a complexidade e a quantidade de sistemas legados integrados, mencionando um levantamento de eventos solicitado por Felipe do time de Dayon para otimizar a experiência do cliente ([00:28:15](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.mnpoprbx2hz3)).

-----

**Alinhamento de Revisões Finais e Encerramento**: Gustavo Bertolino solicitou revisões para o PR de long proposal e combinou de realizar pareamento com Leonardo Willers Alves Pinto para explicar o funcionamento dos change IDs e habilitação de flags no backoffice. Vinicius Rodrigues lembrou da necessidade de marcar o time de NR para aprovação dos PRs de proposal antes do deploy. A equipe encerrou a reunião com agradecimentos mútuos e confirmação de andamento dos deploys de sexta-feira ([00:30:27](https://docs.google.com/document/d/1a6DqxfadjqpunTSZ2uPLbR80jR3ub3jxZQIED_ilWYQ/edit?ouid=108913238464406425154#heading=h.x2fwzv5r9tl3)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=b06z6_o7UVddoklHkZVBDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 11, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:02:09**

  

**Renato Filippelli:** Hello. Alô. Não te escuto. Mas você me escuta. Você tá mutado na real.

**Leonardo Willers Alves Pinto:** Oi.

**Renato Filippelli:** Ah, agora sim.

**Leonardo Willers Alves Pinto:** Ah, boa. Acontece às vezes o meu o mit fica brigando com o meu fone. É tipo, meu fone tá mutado, ele muta no mit. Aí eu não consigo desmutar.

**Renato Filippelli:** Loucura. É que nem Iá,

**Leonardo Willers Alves Pinto:** Ele tem aquele botão.

**Renato Filippelli:** conversando com I.

**Leonardo Willers Alves Pinto:** É, ele tem aquele botão aqui do lado do fone para mutar.

**Marcelo Rodrigues (Marcelinho):** É no bull que é o bom tá

**Leonardo Willers Alves Pinto:** Não é no Mac.

**Marcelo Rodrigues (Marcelinho):** pior. Eu queria até um negócio lá, uma um hook aqui que ele falei cloud, resolve ele quando não conecta, quando ele dá falha, ele reconecta sozinho. Eu tinha que ir lá desconecta, conecta. Tem uma uma ordem assíncrona lá que quando inverte ele não funciona.

**Leonardo Willers Alves Pinto:** Caramba\!

  
  

### **00:03:34**

  

**Marcelo Rodrigues (Marcelinho):** Específico de alguns fones aí.

**Leonardo Willers Alves Pinto:** É, esse fone meu num bunto não funcionava que ele tem aqueles hubzinhos, sabe? para você ligar no computador que ele é por Wi-Fi, né? Ele não é por Bluetooth. Aí não sei porque ele não funcionava.

**Marcelo Rodrigues (Marcelinho):** É, então às vezes é meio bugado. mais fácil fazer com cloud do que

**Leonardo Willers Alves Pinto:** É uma pessoa que eu trabalhava que ele tinha uma impressora 3D antiga. Aí ele refez o software da impressora com o cloud. Isso aí, meu. Como pode, né?

**Marcelo Rodrigues (Marcelinho):** é bravo, né, cara? Nossa, ajuda demais isso aí, cara. Quando eu cheguei lá no escritório, tava dando problema na rede corp. Aí eu falei pro pessoal do RD Desk lá, o cara do Helpdk, ele ah cara, tem que isso aqui, né? Tem uma página do P. Falei: "Cláudio, resolve aí". Aí ele começou a ler lá, tal, ele falou: "Não, o problema é outro".

  
  

### **00:04:33**

  

**Marcelo Rodrigues (Marcelinho):** Na verdade é um pouco diferente tá aí, ó. Aí ele foi lá, corrigiu o driver lá e pronto. F que remover lá uma pasta, não sei o que lá que tinha uns driver para ele. Meu, se fosse a galera ficar o dia inteiro quebrando cabeça para descobrir porque era um problema novo até.

**Leonardo Willers Alves Pinto:** É, não, para ele. Ele tá, ele tá conseguindo fazer umas coisas de hardware, de configuração que é bizarro, que

**Vinicius Rodrigues:** Opa\! E aí, pessoal? Bom dia.

**Leonardo Willers Alves Pinto:** E

**Gustavo Bertolino:** Bom dia, pessoal.

**Vinicius Rodrigues:** Bom dia,

**Renato Filippelli:** Bom dia,

**Gustavo Bertolino:** Ô Vin, deixa eu te perguntar uma coisa. Tem um PR seu lado do CJ web aberto. Você sabe se tem relação com o que a gente vai implementar lá de bloqueio?

**Vinicius Rodrigues:** Eita\! Vou dar uma olhada aqui. Não sabia que, pô, será que eu movi a tesque para dona e esqueci de

**Gustavo Bertolino:** Tem uma tarefa que parece que você cancelou, mas o PR ficou, esse PR aqui 265 ficou aberto.

  
  

### **00:06:33**

  

**Vinicius Rodrigues:** no custom? Ah, no web, né?

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** Caramba, ficou para trás. Vou dar uma olhadinha. Ele, mas esse aqui ele ele é só um pessimismo mesmo do da hubos eh em cash ali, sabe?

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** ele eh se basear no porque a hube armazena as steps ali

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** localmente. E aí só para garantir de que a gente vai limpar para não ter o risco do de step de proposal choice vir como pending sem a marcação e sem os detalhes ali de que não deve ser reaberta, sabe? Porque em caso de análise de crédito,

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** mas isso aí, cara, é, talvez eu até feche esse PR, tá?

**Gustavo Bertolino:** é porque assim a tarefa dele tá cancelada,

**Vinicius Rodrigues:** É,

**Gustavo Bertolino:** então talvez seja uma um corner case bem específico relacionado a a pegar o dado vivo, né? Acho que é esse o ponto que você tá trazendo ali no PR,

**Vinicius Rodrigues:** sim, exato.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Exatamente. Cara, não é, não é e não é reagindo Renato aqui.

  
  

### **00:07:46**

  

**Vinicius Rodrigues:** Não é nem armazenamento local storage mesmo. É o, é o snapshot porque o custom Isso.

**Marcelo Rodrigues (Marcelinho):** É o state na memória, não é?

**Vinicius Rodrigues:** Exato. Então assim, tem que tem que ser acho que em casa muito rara daria ruim ali. Por isso que eu cancelei a tesque.

**Gustavo Bertolino:** Uhum.

**Vinicius Rodrigues:** Mas o

**Gustavo Bertolino:** É porque até porque a gente fez os testes ontem pela hubi com o Léo e a gente conseguiu estressar o

**Vinicius Rodrigues:** boa.

**Gustavo Bertolino:** cenário ali, sabe?

**Vinicius Rodrigues:** Exato.

**Gustavo Bertolino:** Tipo,

**Vinicius Rodrigues:** É, já até fechei aqui,

**Gustavo Bertolino:** não teve impacto não.

**Vinicius Rodrigues:** pô. Mas valeu por lembrar aí, G, senão ia ficar aí para sempre.

**Gustavo Bertolino:** Boa.

**Mariana Munari:** Eu vou começar aqui, tá?

**Gustavo Bertolino:** Boa, Mar.

**Mariana Munari:** Hum. Bom dia, primeiramente.

**Gustavo Bertolino:** Bom dia,

**Mariana Munari:** Eh,

**Gustavo Bertolino:** Ja.

**Mariana Munari:** começando aqui por mim, eu coloquei mais algumas tarefas em, mas eu ainda não mandei o link para vocês. Vou começar agora pela manhã. Tem algumas em desenvolvimento também que eu já finalizei, tava conversando com o Renato ontem, tirando algumas dúvidas e aí eu pretendo mandar tudo hoje para vocês

  
  

### **00:08:53**

  

**Gustavo Bertolino:** О.

**Mariana Munari:** também. Aí eu deixei algumas abertas aqui também, que é a parte de inv. assim e aquela do bote que eu tava conversando com você, Marcelinho, a questão de a diferenciação lá. E aí eu deixei mais como investigação mesmo para trazer sugestões, né, de propostas, mas aí eu não sei se depois tem alguém para dar uma validada na nas análises que eu fiz, como é backend ali, né? Não sei se eu posso estar entendendo alguma coisa errada também. Hum. Mas é da minha parte é isto. Tô avançando aqui e hoje a gente passa pros meninos aos componentes também a os alertas.

**Marcelo Rodrigues (Marcelinho):** Bom, eh, já deu certo lá mergiar aquela documentação, né, que a gente combinou da parte lá de unificar os workflows. E agora esse outro ali do para restringir a escrita de steps lá, eu tô só apoiando um pouco lá porque tá acho que um teste flake lá, dando falha de memória no para rodar o os testes aí. Tá segurando meu os meus PRS aqui na stac.

  
  

### **00:10:13**

  

**Marcelo Rodrigues (Marcelinho):** Mandei reexecutar aqui. Tô vendo o que que rola aqui.

**Renato Filippelli:** L application.

**Marcelo Rodrigues (Marcelinho):** Se ele no é no application.

**Renato Filippelli:** Tô com PR desde ontem pedindo review para resolver isso,

**Marcelo Rodrigues (Marcelinho):** Ah, boa.

**Renato Filippelli:** poder dar uma olhada por é 1099.

**Marcelo Rodrigues (Marcelinho):** 1099. Boa. Ah, achei aqui. Valeu. Vou revisar então. E é isso. Acho que finalizando esse aí já dá para mandar aí. Eu vou consolidar só as coisas que a gente conversou aqui das da das estratégias aí. Mas é isso.

**Mariana Munari:** Relax

**Renato Filippelli:** Ó, eu não sei porque não aparece meus giros aí, tá? Mas a parte do fall, eh, fallback inteligente. Então, tem alguns motivos ali no Flegmit que a gente que é lá que descarta na nova esteira e a gente tá reabilitando na na esteira antiga. Por hora tá tudo bem. Acho que o Ronaldo tá interagindo com algumas dúvidas ali. Acho que ficou mais evidente agora os descartes, né?

  
  

### **00:11:21**

  

**Renato Filippelli:** Então, tão surgindo dúvidas de motivo de rejeição, alguns pontos referente a isso, mas por hora tá tranquilo. Se alguém enxergar alguma coisa estranha também pode levantar a mão, por gentileza.

**Gustavo Bertolino:** É, eu tenho uma dúvida sobre os motivos lá, mas a gente pode falar no pós dele, ó. Não.

**Renato Filippelli:** Daí ele até às 10:30. Sim. Yeah.

**Mariana Munari:** Oi,

**Vinicius Rodrigues:** Boa.

**Mariana Munari:** Yeah.

**Vinicius Rodrigues:** Eh, então já mandei os PRs ali pro pro proposal eh passar a reagir a nova step de análise de crédito,

**Leonardo Willers Alves Pinto:** M.

**Vinicius Rodrigues:** né? Então, Então, já daquela forma macro que a gente combinou, a Step faz tudo. Então, tô testando e aí depois, após essas duas tesques, aí já é ato do do orquestrador em que a gente vai eh parar de usar, parar de emitir o cred análise, né, para passar a emitir o cred análise automátic. E aí a gente vai fazendo isso até até parar de até até no fim lembrar de excluir o código antigo do proposal, tá? Eh, só tem que ver como é que vai ser ali com pessoal de top, porque eles ainda vão usar, eles eles usam esse crédit análises hoje, então talvez a gente vai ter que manter por conta deles.

  
  

### **00:12:39**

  

**Vinicius Rodrigues:** Então, tem esse detalhe aí que na hora de fazer a limpeza

**Marcelo Rodrigues (Marcelinho):** É, acho que vão precisar migrar o deles, né, também, né?

**Vinicius Rodrigues:** também na sequência teria que migrar, né? Mas aí acho que seria mais com eles para entender se eles também vão seguir o mesmo com as mesmas regras ali dentro da step, né?

**Gustavo Bertolino:** É, a gente,

**Vinicius Rodrigues:** Você tem alçada.

**Gustavo Bertolino:** eu acho que a gente pode fazer uma conviv, uma, um faseamento da convivência, né? Primeiro a gente faz a convivência nossa,

**Vinicius Rodrigues:** Isso,

**Gustavo Bertolino:** depois eles fazem da parte deles.

**Vinicius Rodrigues:** isso vai ser assim por um por um tempo. E aí só um detalhe que é muito importante é a gente a gente decide no orquestrador entre um step e outra, mas quando o resultado chega a gente não pode deixar que as duas steps eh reajam a esse resultado da análise de crédito. Então o que eu fiz foi eh no handler padrão que a gente tem hoje, ele verifica no histórico se se aquela step critórico do lead ali.

  
  

### **00:13:30**

  

**Vinicius Rodrigues:** Se faz é porque ele ainda tá no legado, mas caso contrário ele já vai ele já reage da nova forma, né, que é através da nova step. Então tem esse detalhezinho aí que a gente tem que se atentar, tá?

**Marcelo Rodrigues (Marcelinho):** Mas o nome já não vem com o nome novo.

**Vinicius Rodrigues:** Então então mas tem um detalhe, né? Eh, a gente reage ao resultado da análise de crédito. Ele não, ele não tem nome de step, é o resultado da política.

**Marcelo Rodrigues (Marcelinho):** Ah, verdade. Para completar,

**Vinicius Rodrigues:** Aí,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** isso para completar.

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Vinicius Rodrigues:** É, exatamente isso,

**Marcelo Rodrigues (Marcelinho):** E tem que deir qual completa. Bom, isso aí

**Vinicius Rodrigues:** pô. Mas é isso.

**Mariana Munari:** När Ok.

**Leonardo Willers Alves Pinto:** Boa, gente. Da minha parte, ontem eu me juntei com o Gus. O Gus me deu uma p\*\*\* aula de backoffice e e dos testes. Aí a gente conseguiu fazer alguns testes, deu para deu, funcionou tudo certinho.

  
  

### **00:14:22**

  

**Leonardo Willers Alves Pinto:** E é isso aí. Eu entreguei já a PR. Se você quiser complementar alguma coisa, Gasp.

**Gustavo Bertolino:** Não, boa. A gente fez um overview ali de backoffice também do orquestrador ali, né, do como funciona os fluxos e também do ferramental que a gente precisa para fazer teste testes em stage, né, tanto do irmooc ali do override como também dos scripts de cloud pra gente poder criar facilmente ali o o as lápis em staging para nova esteira. Então, eu tô só com as coisas que reunindo as coisas para fazer um um documento de onboard igual você sugeriu, tal. Ô, Léo, aí você vai me dando insumos também pra gente ter isso mais fácil, porque aí você tá com menos viés, né? Então você trazendo os trazendo as lacunas ali para mim no no no privado, eu já deixo estruturadinho esse esse doc de onboarding também. Mas o ponto,

**Leonardo Willers Alves Pinto:** Fechou.

**Gustavo Bertolino:** mas o ponto principal foi validar a feiture ali, a, o PR ali do Léo e também validei toda a parte lá de forçar o lead paraa mesa, quando ele já teve uma derivação anterior, mesmo que ele tenha aprovação automática ali.

  
  

### **00:15:40**

  

**Gustavo Bertolino:** Eh, isso na análise de crédito. E aí também eh aprovei para revalidar as cadeias lá de de renda e reprficação a partir da da alteração de dados ali de dados profissionais. Então tá evidenciado ali no nesse pern de long proposal e também coloquei no canal lá um um checklist ali do dos próximos passos também. Aí basicamente é agora habilitar, né, o workflow lá em no orquestrador e logo em seguida habilitar a edição ali no backofice para que ele passe a emitir os sinais ali pro pro orquestrador. Então hoje eu vou focar nisso para já deixar deixar entregue, porque semana que vem já vou entrar como sniper. Aí eu já bom, acho que já terminamos aqui de de ideia, né? Ah, não,

**Mariana Munari:** Sim.

**Gustavo Bertolino:** tem tem o Mateus, né? Mas ele não tá, né?

**Mariana Munari:** M.

**Vinicius Rodrigues:** O o do mat te impacta aí no na entrega de hoje ou gas entre hoje e segunda de renda ou não?

**Gustavo Bertolino:** Não, essas coisas que ele tá fazendo agora aí não é de endereço.

**Vinicius Rodrigues:** Ah ah não, de endereço,

  
  

### **00:16:53**

  

**Gustavo Bertolino:** É endereço incompleto,

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** Tem nada a ver.

**Vinicius Rodrigues:** pode crer.

**Gustavo Bertolino:** Eh, bom, já se não tiver mais nada, eu já puxo o póst dele aqui. Boa. Aí, Léo, pensando aqui se você pode pegar alguma coisa. É, é mais tipo o fluxo aqui de edição de dados é mais habilitar os os os o change idersou ontem e também a flag ali do backs. Então a gente eu vou vou abrir os perrs aqui já. A gente pode parear nisso também até para te explicar como funciona ali. A gente fazer um dip do que eu te expliquei ontem lá do do funcionamento desse change ids,

**Vinicius Rodrigues:** Esto

**Gustavo Bertolino:** tá?

**Leonardo Willers Alves Pinto:** Beleza. Eu acho que se eu ver o funcionamento vai ser mais fácil para entender.

**Gustavo Bertolino:** É, com o PR ali em aberto dá para ver na prática, então fica fica mais interessante. A gente pareia nessa tarefa. Então, beleza.

**Leonardo Willers Alves Pinto:** Beleza.

**Gustavo Bertolino:** Eh,

  
  

### **00:17:52**

  

**Leonardo Willers Alves Pinto:** Ша.

**Gustavo Bertolino:** tem alguma coisa que dê dê para paralelizar aí, Vini? Porque do contrário eu continuo com com o Léo aqui fazendo Certo.

**Vinicius Rodrigues:** Pô, não tem, cara. Eh, porque as alçadas já os PR estão abertos, tá?

**Gustavo Bertolino:** Uhum.

**Vinicius Rodrigues:** E agora é só testar mesmo. Aí se ele quiser também talvez depois parear nos testes, né? Mas alçada é mais simples, né? A calçada basicamente se o valor ultrapassar um teto, cai na mesa, caso contrário segue no automático. É um fluxo mais isolado. Só deu um pouquinho de trabalho por conta porque porque a gente patinou um pouco ali para entender o melhor caminho. Mas é, a regra é simples.

**Gustavo Bertolino:** Beleza.

**Marcelo Rodrigues (Marcelinho):** É, tem um bug lá que eh que já tinha aparecido, na Renato já tinha identificado lá do uma rejeição quando tem um refluxo de interno lá de condições que fica descartando a lap, né? Aí, Mari, assim, eu não tenho muito detalhe, eu fiz só um refinamento mínimo ali, peguei alguns dados, mas ainda não tá decidido assim o que deve ser feito na qual que deve ser a correção.

  
  

### **00:19:07**

  

**Marcelo Rodrigues (Marcelinho):** Eu não entrei muito detalhe qual que é o fluxo correto, né? Eh,

**Gustavo Bertolino:** Então não é não é não é o motivo cadastrado.

**Marcelo Rodrigues (Marcelinho):** mas aí qualquer coisa

**Gustavo Bertolino:** Então, então precisa de um PR dentro de long,

**Marcelo Rodrigues (Marcelinho):** tem é dentro do orquestrador,

**Gustavo Bertolino:** dentro do orquestrador.

**Marcelo Rodrigues (Marcelinho):** tem um algum bug lá que ele tá rejeitando.

**Gustavo Bertolino:** Ja.

**Marcelo Rodrigues (Marcelinho):** Tem o motivo tá interno, mas ele acaba rejeitando mesmo com motivo interno. Precisava dar uma olhada o que que é isso daí. Não consegui entrar no detalhe ali.

**Vinicius Rodrigues:** Qual, qual a atividade?

**Marcelo Rodrigues (Marcelinho):** Só refin um pouquinho. Eh, deixa eu pegar aqui. Eu mandei para para nó aqui é o o o L1604.

**Vinicius Rodrigues:** Ah, ah,

**Marcelo Rodrigues (Marcelinho):** Deixa eu mandar aqui.

**Vinicius Rodrigues:** não, desculpa. É, o refluxo tá acontecendo em qual atividade do backoffice?

**Marcelo Rodrigues (Marcelinho):** Eh, condições, refluxo de condições.

**Vinicius Rodrigues:** Mas aí é é atividade de crédito, atividade de comercial, formalização. Acho que eu não peguei esse aqui.

  
  

### **00:19:58**

  

**Marcelo Rodrigues (Marcelinho):** Eu acho que aquela, deixa eu abrir aqui que não viro mais. Eu acho que é lá no final quando formalização acho que edita, não é? Deixa eu ver aqui. É o formalization análisis é aberto por mudança de resolvido como grezone e a rejeição interna no análise backof do refluxo abre sem os contact pend e aap não fica descarded. Esse era o comportamento esperado.

**Vinicius Rodrigues:** Ah, esperado. Perfeito. Esse mesmo.

**Marcelo Rodrigues (Marcelinho):** É, na verdade já tá até levantado aqui mesmo, né? que acho que já tava escrito lá,

**Vinicius Rodrigues:** E aí,

**Marcelo Rodrigues (Marcelinho):** mas aí não tá funcionando.

**Vinicius Rodrigues:** em vez de voltar pro comercial, tá descartando o lead.

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** Isso. Exato. Comportamento,

**Gustavo Bertolino:** Mas então é,

**Vinicius Rodrigues:** Mas ele hã

**Marcelo Rodrigues (Marcelinho):** tó a rejeição interna de carta lápis em le

**Gustavo Bertolino:** então é

**Marcelo Rodrigues (Marcelinho):** motivo.

**Gustavo Bertolino:** Ah, então no orquestrador tem teria que ler o motivo, né?

**Marcelo Rodrigues (Marcelinho):** Isso aqui leotivo.

  
  

### **00:20:57**

  

**Gustavo Bertolino:** Fal,

**Marcelo Rodrigues (Marcelinho):** Ele tá só descartando.

**Gustavo Bertolino:** faltou isso.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** não,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Vinicius Rodrigues:** mas Yeah. Não é, é, não é que faltou, é, existe esse fluxo hoje do de formalização, voltar pro comercial. É estranho porque agora tá começando, tá, tá descartando, né?

**Marcelo Rodrigues (Marcelinho):** Isso acho que tinha, né? Funcionava isso daí,

**Vinicius Rodrigues:** Não tem,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** tem o loop,

**Marcelo Rodrigues (Marcelinho):** Pergunta.

**Vinicius Rodrigues:** né? Formalização comercial.

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** E aí esse loop já funciona desde há muito tempo.

**Marcelo Rodrigues (Marcelinho):** Isso é são alguns casos que apareceram, né?

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** Por é por isso que eu tô achando que é o motivo cadastrado lá,

**Marcelo Rodrigues (Marcelinho):** Apareceu outro sente aí para dois.

**Gustavo Bertolino:** não necessariamente a lógica do orquestrador, porque se ele escolheu,

**Marcelo Rodrigues (Marcelinho):** Mas

**Gustavo Bertolino:** se ele escolheu um outro motivo, por exemplo, formalização foi lá, rejeitou com pendenciamento, na verdade, né? Com para pendenciar, certo?

**Marcelo Rodrigues (Marcelinho):** isso, mas tá rejeição interna.

  
  

### **00:21:40**

  

**Marcelo Rodrigues (Marcelinho):** A rejeição interna tá descartando.

**Gustavo Bertolino:** Ah, então,

**Marcelo Rodrigues (Marcelinho):** Então acho que é dentro do orquestrador.

**Gustavo Bertolino:** ah, tá aí, ô Renato, você falou que seu PR resolve isso já.

**Marcelo Rodrigues (Marcelinho):** Não, não. Ele que identificou

**Gustavo Bertolino:** Ah, ele só identificou o problema.

**Marcelo Rodrigues (Marcelinho):** isso.

**Gustavo Bertolino:** Não tenha PR aberto ainda.

**Renato Filippelli:** Não tenho nem ideia do que é, mas é isso aí.

**Gustavo Bertolino:** Não, é um problema que você é um problema que você identificou,

**Marcelo Rodrigues (Marcelinho):** Tem alguma coisa errada que não tá certo.

**Gustavo Bertolino:** mas não tem PR aberto. Era só era só essa dúvida.

**Renato Filippelli:** Eu é muito forte o Claudinho.

**Gustavo Bertolino:** Ah, tá boa.

**Renato Filippelli:** Então é sem contexto, sem contexto do sem contexto.

**Gustavo Bertolino:** Pronto.

**Marcelo Rodrigues (Marcelinho):** Não, eu também nem consegui,

**Gustavo Bertolino:** Mas de qualquer forma,

**Marcelo Rodrigues (Marcelinho):** cara. CL vi

**Gustavo Bertolino:** você deu o trigger lá para ele para ele identificar. Eh, a gente vai deixar para pro sniper a princípio, como que vai ficar a divisão disso, porque eu posso ajudar a dar contexto, sim, porque ali no orquestrador eu acho que é questão de ver como que tá esse motivo interno lá, né, essa lógica.

  
  

### **00:22:40**

  

**Marcelo Rodrigues (Marcelinho):** É, não sei como que tá aí, Mari, se você consegue eh tocar e tirar dúvida com Gans. É legal porque aí você pega contexto também com função do adestrador, né? Eu também se

**Gustavo Bertolino:** Mas estranho, cara, ele tipo, por que que antes ele não tava rejeitando? Ele passou a rejeitar agora.

**Vinicius Rodrigues:** Acho que acho que o primeiro de tudo,

**Renato Filippelli:** Na verdade não passou,

**Marcelo Rodrigues (Marcelinho):** é pode ser mudo.

**Renato Filippelli:** né?

**Vinicius Rodrigues:** eh,

**Renato Filippelli:** Acho que o dedo duro tá sendo motivo de descarte. Tava acontecendo já.

**Vinicius Rodrigues:** hum,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** primeiro de tudo é avaliar se eles realmente tão tão eh o pessoal de operação tá fazendo a escolha certa ali do motivo, né?

**Marcelo Rodrigues (Marcelinho):** Isso. confirmar porque pelo que o AUD levantou é que a rejeição interna de backofice descarta lápis sem limotivo.

**Vinicius Rodrigues:** Pô, zoado, né?

**Marcelo Rodrigues (Marcelinho):** Ele ele afirmou isso. Então, putz,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** parece ser algo de código mesmo.

**Vinicius Rodrigues:** Boa.

  
  

### **00:23:27**

  

**Marcelo Rodrigues (Marcelinho):** Mas eu não consegui parar para é muita coisa que tá rolando. Então,

**Vinicius Rodrigues:** Não, mas houve muitas mudanças no no orquestrador,

**Marcelo Rodrigues (Marcelinho):** muito

**Vinicius Rodrigues:** né? Então acho que é muito frágil a gente falar que deveria funcionar.

**Marcelo Rodrigues (Marcelinho):** Sim. É uma coisa acho que validar esse bom esse fluxo a gente já sabe que é isso, né? Então acho que pedir pro Cloud e vou dar ali o pressure test. Ó, tem um pr test para cobrir esse cenário. Aí ele vai falhar e aí sobe a correção. E aí é bom que já. Porque aí se ele passar no teste quer dizer, ele tá certo.

**Vinicius Rodrigues:** Mhm.

**Mariana Munari:** Posso puxar na parte da tarde depois da reunião de sniper? Acho que vai ter mais

**Gustavo Bertolino:** É, é como a gente já vai fazer a passagem ali, Mari, eu já pego o contexto e a gente vai trocando ideia ali de qual que vai ser a de qual é o problema e já abrir um card para fazer o fix.

  
  

### **00:24:32**

  

**Mariana Munari:** aí os alertas que estão chegando lá no canal ainda é tudo de reestruturação. Eu já marquei eles no nas notificações anteriores, só que ainda segue lá, né?

**Marcelo Rodrigues (Marcelinho):** É, eu acho que vale colocar no aler analyzer aqui, né, para ele ver, né,

**Mariana Munari:** Uhum.

**Marcelo Rodrigues (Marcelinho):** ver se eu consigo jogar aqui para para ele atualizar.

**Gustavo Bertolino:** Eh, sobre o o fall inteligente, Renato, eu queria só tirar uma dúvida sobre aquele motivo outros que ficou mapeado lá na no desenho de solução como algo que poderia gerar poderia gerar um cenário problemático, né, do tipo esse cenário, esse esse motivo outros ele não tem um uma causa ali, né, um motivo, né, ele é genérico, né, então ele ficou fora do fallente por enquanto.

**Renato Filippelli:** Na prática, se tiver mapeado como fallback, ele entra. Ele pode entrar sim, mas a gente não tá considerando para religar no na esteira antiga. Ele pode ser parametrizado como religar no antigo. Sim, respondi.

**Gustavo Bertolino:** Mas aí, tipo, o título dele é outros, o code então vai ser outro. também, certo?

  
  

### **00:26:20**

  

**Renato Filippelli:** É assim, na prática, o FBEC inteligente consegue religar o que tiver. né? Ele vê de fato a estrutura do do evento ali de low application updated. É, pensa um pouco fora do contexto. O que tiver no texto ali, ele consegue religar, entendeu?

**Gustavo Bertolino:** Mas aí o que tá ativo para fazer fallagmith, né?

**Renato Filippelli:** Exato.

**Gustavo Bertolino:** Hum.

**Renato Filippelli:** Exatamente.

**Gustavo Bertolino:** Aí a minha pergunta é esse outros não tá lá dentro do da lista de motivos ainda? Ele tá fora ou não? Já entrou?

**Renato Filippelli:** e outros. Não, tá dentro da Lista de motivos. Que qual lista de motivos?

**Gustavo Bertolino:** que fica da

**Renato Filippelli:** Do motivo de rejeição do lado do operação assistida ou do fall.

**Gustavo Bertolino:** operação assistida. Porque assim da decisão assistida? Porque se eu escolho outros lá, entendi que ele vai e se é a rejeição, ele vai rejeitar com esse motivo outros e aí vai chegar lá pro fallback inteligente,

**Renato Filippelli:** Uhum.

**Gustavo Bertolino:** ele vai receber esse motivo, esse code de outros.

  
  

### **00:27:23**

  

**Renato Filippelli:** Uhum.

**Gustavo Bertolino:** E aí cabe ao a lista lá do PL Smith acatar ou não esse motivo

**Renato Filippelli:** Perfeito.

**Gustavo Bertolino:** aí, tipo,

**Renato Filippelli:** Hoje não

**Gustavo Bertolino:** ele já ele já entrou agora nesse primeiro rollout ou ele a gente decidiu não colocar ainda?

**Renato Filippelli:** tá para religar na antiga.

**Vinicius Rodrigues:** Ja.

**Renato Filippelli:** Se alguém falar para para que esse motivo é de religar, ele pode entrar.

**Gustavo Bertolino:** É só, eu só tô perguntando porque no seu desenho de soluções você colocou isso como um cenário meio que problemático, né? Esse esse motivo outros,

**Renato Filippelli:** é problemático no sentido que não faz sentido na real.

**Gustavo Bertolino:** isso, exato. Não tem uma semântica clara para ele, entendeu? Por que que eu vou tomar uma decisão de fazer um um fall não tem claro ali o que ele o que ele quer dizer, sabe?

**Renato Filippelli:** Perfeito. Mas eh a visão que eu tô olhando é mais sistêmica, não foi uma preocupação ali de negócio.

**Gustavo Bertolino:** Aham. Não, de negócio, né? Tipo,

**Renato Filippelli:** Exato.

**Gustavo Bertolino:** entendi, entendi.

  
  

### **00:28:15**

  

**Renato Filippelli:** Mas por enquanto não teve esse cenário, tá? Aí falando um pouco do contexto de negócio, a gente não colocou como religar esse cenário não.

**Gustavo Bertolino:** Boa. Entendi.

**Renato Filippelli:** Quando tiver, aí a gente se preocupa um pouco mais se faz sentido ou não.

**Gustavo Bertolino:** Попробост

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renato Filippelli:** E acho que não sei se bom, eu entrei nesse tema acho que semana passada, né? Não sei se tava rolando ou não. A ideia, o fall é funcionar até fevereiro, março. Depois não vai ter, ou seja, não vai ter mais esteira antiga. Essa é a proposta. se de fato a gente vai conseguir ou não é outros 500.

**Vinicius Rodrigues:** É legal. O bom que dá para ver, ranquear ali os principais motivos que estão caindo na esteira antiga, a gente reage implementando o o gap que falta nessa nova esteira, né? E aí com pouco a pouco vai a gente vai desligando a estantinha.

**Marcelo Rodrigues (Marcelinho):** Cara, e é sistema para caramba que tem esteira antiga, velho. N lembrar dessas coisas,

  
  

### **00:29:18**

  

**Vinicius Rodrigues:** Ô Cara,

**Marcelo Rodrigues (Marcelinho):** porque o Felipe, né, lá do do time de Dayan, ele acho que é principal lá do time de Dayon, né? Ele pediu um levantamento, falou: "Ah, me dá uma uma olhada aqui até vou compartilhar com vocês aí que a do que ficou interessante a a experiência do cliente, sabe, na tela e quais eventos ele emite. E nisso tem vários eventos da esteira antiga ali, né? Aí eu até marquei lá, pedi pro Cláudio ajustar, tal e para marcar os que são da esteira antiga. Então a porrada de evento vai morrer. Vários sistemas que eu nem lembrava de se engagement, cara. É muito, muito sistema que tem lá. Esse é bom para para pegar. Ali, acho que até assim dá para dar uma ideia mais ou menos ali também pro Léo, como é que funciona ali essa massaroca aí, esteira antiga e nova. Eu compartilhei.

**Gustavo Bertolino:** Você estou,

**Vinicius Rodrigues:** Cestou

**Leonardo Willers Alves Pinto:** Что?

**Renato Filippelli:** Sexou deploy de sexta.

  
  

### **00:30:27**

  

**Gustavo Bertolino:** se puderem dar um Opa, eu pretendo fazer. Se puderem fazer o review lá do meu per de Lon Proposo, pessoal, agradeço aí,

**Marcelo Rodrigues (Marcelinho):** О.

**Gustavo Bertolino:** ô Léo. Aí a gente pareia lá no nos change adis, beleza?

**Vinicius Rodrigues:** Já marca o time de NR lá, tá G? Se caso tu não marcou eles, o review do lado deles demora um pouco, então se você quer subir ainda hoje é interessante marcar.

**Gustavo Bertolino:** É, pelo menos habilitar. Ah, eu queria habilitar tudo já.

**Vinicius Rodrigues:** Ah, pois é. Eu tô, eu tô fazendo troca de PR aqui, cara. Esses dias tinham, eles marcaram a gente um tanto de PR, eu também tinha alguns PRs para eles revisarem. Aí eu falei: "Pô, eh, revisa o meu que eu reviso o seu". E aí deu bom. Então,

**Gustavo Bertolino:** Mas é você você tá falando para puxar eles pro review para gente dividir aqui os as revisões,

**Vinicius Rodrigues:** não é porque é porque propôs você só sobe se eles aprovarem,

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** Ah, é proposo, verdade, cara. Tô nossa, tô tô viajando aqui. Entendi. Você tá falando do PR, do proposo? Entendi.

**Vinicius Rodrigues:** Isso é

**Gustavo Bertolino:** Sim, eles são os donos, né?

**Vinicius Rodrigues:** exato.

**Gustavo Bertolino:** Boa. Bem lembrado. Vou puxar esse aqui também.

**Renato Filippelli:** Fechou, pessoal.

**Vinicius Rodrigues:** Fechou.

**Renato Filippelli:** Valeu,

**Gustavo Bertolino:** Valeu,

**Vinicius Rodrigues:** Valeu.

**Gustavo Bertolino:** pessoal.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Vinicius Rodrigues:** Até mais.

**Marcelo Rodrigues (Marcelinho):** pessoal. Come?

**Vinicius Rodrigues:** M.

**Leonardo Willers Alves Pinto:** Valeu, gente. Չ

  
  

### **A transcrição foi encerrada após 00:31:51**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr