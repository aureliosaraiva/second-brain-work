# **ð Observações**  

 out. 2, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEwMDJUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?usp=drive_web&tab=t.fesscshprwhl) 

  
  

### **Resumo**

Revisão de fluxos com validação de IQ e ajustes na formalização via orquestrador.  
  
**Inclusão de validação IQ**  
Proposta de replicar validação de IQ na formalização com checagem automática.  
  
**Workflow e tratamento de erros**  
Criação de workflow dedicado no orquestrador com classes de execução.  
  
**Documentação e processos BSP**  
Definição de barreiras no backoffice e documentação centralizada no Confluence.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Validação da especificidade das tarefas comerciais de IQ** A decisão sobre a criação de uma tarefa de workflow específica para coleta de boleto de IQ ou manutenção do modelo genérico foi deferida para confirmação com o Renan.
  - **Tratamento unificado de pendências e IQ pelo comercial** A proposta de unificar a atuação do comercial para evitar ligações duplicadas em cenários de pendência de backoffice e IQ foi mantida pendente de validação com o negócio.

  

## **Alinhada**

  - **Remoção da verificação da flag de fallback antiga** A equipe alinhou a remoção da verificação da flag antiga de fallback, passando a olhar exclusivamente para o campo de alienação.
  - **Tratamento automático de campos de alienação nulos via DLQ** Ficou estabelecido que o processamento de campos de alienação nulos ou vazios ocorrerá de forma automática via DLQ, travando o avanço do lead.
  - **Limpeza posterior do workflow base após o rollout** A equipe alinhou que a limpeza do workflow base para remoção de blocos legados de IQ será realizada apenas após a conclusão do rollout.
  - **Centralização da documentação no Confluence** Ficou alinhado que a documentação atualizada do processo e o fluxograma serão centralizados no Confluence/card após o encerramento da tarefa.

  
  

### **Próximas etapas**

  - \[Gustavo Bertolino\] Remover flag antiga: Remover a verificação da flag de marcação antiga no código e passar a utilizar exclusivamente o campo de alienação para o fluxo de Q.
  - \[Gustavo Bertolino\] Implementar fluxo Q: Implementar os novos passos de fluxo de Q no orquestrador antes da revisão de proposta utilizando um novo Change ID.
  - \[Gustavo Bertolino\] Remover Change ID antigo: Remover o Change ID antigo relacionado à adição do fluxo de contato comercial e liberação para simplificar a estrutura do fluxo.
  - \[Gustavo Bertolino\] Implementar workflow pós-assinatura: Implementar o workflow de passos no pós-assinatura para gerenciar a coleta de boleto de Q e a integração entre as tarefas de liberação e comercial.
  - \[Gustavo Bertolino\] Alinhar com Renan: Consultar Renan sobre a definição exata das tentativas de contato comercial e a criação de uma tarefa específica de coleta de boleto de Q.
  - \[Gustavo Bertolino\] Verificar pontos: Verificar os pontos discutidos sobre o fluxo de trabalho com o Renan.
  - \[Gustavo Bertolino\] Atualizar documentação: Atualizar a documentação do processo no Confluence e centralizar as informações no card da tarefa.

  
  

### **Detalhes**

  - **Inclusão da validação de IQ na formalização**: A pessoa participante Gustavo Bertolino apresentou a proposta de replicar a etapa de validação de IQ logo após a análise de formalização, com checagem automática ou por analista de backoffice do campo de alienação. Caso haja IQ, uma tarefa comercial é aberta para contato com o cliente e cadastro do débito, permitindo que o subrecurso de débitos exiba o valor de IQ na LAP antes da revisão de proposta ([00:00:02](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.pzorcary06zg)).
  - **Direcionamento para formalização e assinatura**: A pessoa participante Vinicius Rodrigues lembrou que, conforme a política de segregação, o fluxo deve derivar para a formalização no backoffice, o que foi acolhido por Gustavo Bertolino para inclusão no desenho ([00:01:28](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.hmdf861q1kqr)). Após a aprovação, o lead segue diretamente para o fluxo de assinatura sem retornar à revisão ([00:02:37](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.atsm9lyijgjp)).
  - **Validação de IQ e liberação pós-assinatura**: Após a etapa de assinatura, ocorre novamente a validação de IQ com checagem do campo de alienação, abrindo uma tarefa de liberação para validação de boleto pelo time correspondente ([00:02:37](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.atsm9lyijgjp)). Em caso de divergências, gera-se um pendenciamento que direciona o lead novamente ao time comercial para atualização do boleto, criando um loop até a aprovação e posterior desembolso ([00:03:48](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.95wtoijpt0v)).
  - **Remoção de verificação legada de flag**: A pessoa participante Gustavo Bertolino propôs remover a verificação legada baseada em uma flag específica, passando a olhar exclusivamente o campo de alienação para evitar colocar leads no fluxo incorreto, o que contou com a concordância de Vinicius Rodrigues ([00:05:34](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.eo4kt8p3u0zh)).
  - **Criação de workflow específico e tratamento de erros**: Gustavo Bertolino detalhou a criação de um workflow dedicado no orquestrador para este novo bloco antes da revisão de proposta, utilizando uma nova chave de identificação e mantendo o fluxo atual inalterado para evitar erros não determinísticos em replays ([00:07:01](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.jio5izstzrmw)) ([00:12:14](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.4vwh2cefkn3e)). Em caso de campos de alienação nulos ou vazios, o processamento ficará travado em DLQ com novas tentativas automáticas via código ([00:08:27](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.ynuv0qpi67d4)).
  - **Uso de classes de execução e limpeza futura**: Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) discutiram a adoção da nova estrutura de execução por composição (\`contract runner\`) em vez de herança do workflow base, concordando em realizar a limpeza do workflow base apenas após o rollout ([00:13:20](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.6u3n75gjer4h)).
  - **Detalhamento do fluxo pós-assinatura e testes**: Gustavo Bertolino apresentou a segunda tarefa principal focada no pós-assinatura com inversão de etapas (primeiro liberação, depois comercial), controlada pela mesma chave de identificação, com testes em ambiente de homologação (stage) e restrição para produção ([00:17:04](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.yioxbx3mxxh7)).
  - **Tentativas de contato comercial e alinhamento com Renan**: Gustavo Bertolino levantou dúvidas sobre quantas tentativas de contato o comercial deve realizar e se a tarefa deve ser concluída apenas após a obtenção do boleto. Marcelo Rodrigues (Marcelinho) argumentou que a equipe consultiva deve avançar apenas com o boleto em mãos, enquanto Vinicius Rodrigues pontuou o desejo inicial de manter o contato ativo para evitar perda de vínculo, ficando acordado que Gustavo Bertolino validará o ponto com Renan ([00:20:09](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.ud564gea2uwc)).
  - **Identificação de leads com IQ para a equipe comercial**: Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) discutiram a necessidade de tornar clara a indicação de que um lead possui IQ na tarefa comercial para aumentar a assertividade na abordagem ([00:21:55](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.rdcztkaqj0t7)). Marcelo Rodrigues (Marcelinho) sugeriu criar uma tarefa de fluxo de trabalho dedicada à coleta de boleto de IQ em vez de usar tarefas genéricas de consultoria ([00:22:49](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.mo9imiy5iftt)) ([00:32:02](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.39koqpv3wcpp)).
  - **Processo de carterização e atribuição de leads**: Gustavo Bertolino, Mateus Alcova e Marcelo Rodrigues (Marcelinho) debateram o funcionamento do processo de carterização conectado ao CRM Bridge e ao Zoho CRM, mencionando correções recentes de bugs realizados pelo time de CJ Tools relacionados a tarefas canceladas ([00:24:31](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.b2w8ii7zydw3)).
  - **Definição de tarefas dedicadas versus genéricas**: Marcelo Rodrigues (Marcelinho) defendeu que a coleta de boleto de IQ é uma atividade estrutural de fluxo e não uma consultoria de apoio, sugerindo um step e título dedicados ([00:32:02](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.39koqpv3wcpp)). Vinicius Rodrigues ponderou sobre avaliações anteriores contrárias ao aumento de tarefas para consultores, resultando no acordo de que Gustavo Bertolino validará a abordagem com Renan ([00:31:07](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.3y20jqo8irnq)).
  - **Análise do loop de formalização e atendimento comercial**: Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino analisaram cenários em que o backoffice de formalização pendencia após o contato comercial inicial, levantando o problema de a equipe comercial precisar desligar e ligar novamente para o cliente devido ao IQ ([00:42:53](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.fp7w4ddr2tyz)).
  - **Otimização de touchpoints comerciais e risco operacional**: Marcelo Rodrigues (Marcelinho) alertou sobre o risco comercial e o atrito de realizar múltiplos contatos fragmentados com o cliente, o que pode resultar em desistência e perda do lead para a concorrência ([00:53:35](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.xcuuxu2sho4n)). Ficou alinhado que a premissa de condensar as pendências em um único atendimento será revisada para evitar ligações repetidas e ineficiências operacionais ([00:54:23](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.5uxyhbt3gbzx)) ([00:57:42](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.48aqooj8kf3d)).
  - **Validação de Processos e Liberação no Backoffice**: O problema debatido envolve a ausência de um analista em algumas etapas do processo e o risco de falhas avançarem na esteira até chegarem à liberação. Vinicius Rodrigues, Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino discutem o fluxo que passa pelo release de backoffice, seguro, validação de boleto e formalização BSP. Marcelo Rodrigues (Marcelinho) aponta que erros não pegos inicialmente caem na responsabilidade do consultor na liberação na BSP ([00:58:34](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.qp8ei7ukh4h9)). Gustavo Bertolino destaca que o time de release de backoffice atua como um "goleiro" porque todos os casos passam por esse grupo, havendo também a permanência do passo de validação de IQ. Marcelo Rodrigues (Marcelinho) pondera se a validação de IQ pelo backoffice é necessária ou opcional, visto que análises posteriores ocorrem, mas Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) concordam que realizá-la reduz a probabilidade de problemas futuros na esteira ([01:00:31](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.chm9uz9i8q2)). O consenso é manter as barreiras de validação no backoffice e formalização BSP para garantir a checagem dos dados antes do desembolso ([01:00:00](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.yhjpjxa961u8)).
  - **Centralização e Documentação de Processos no Confluence**: O problema abordado é a necessidade de consulta futura sobre os diagramas e processos desenhados. Mateus Alcova solicita a Gustavo Bertolino a disponibilização dos diagramas em formato de documentação no Confluence assim que a tarefa for fechada para consulta futura. Gustavo Bertolino concorda com o pedido e se compromete a atualizar a documentação, centralizando todas as informações diretamente no card da tarefa de spike. O consenso estabelecido é que Gustavo Bertolino realizará a atualização e centralização da documentação no card para acesso da equipe ([01:01:15](https://docs.google.com/document/d/1bQoYowB83OykNscsw4dHfAPxWRN_S63HKb060obMMsg/edit?ouid=108913238464406425154#heading=h.nz8f3ak77g2r)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=eQChGs3epMN9pQOlFftSDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 2, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:02**

  

**Gustavo Bertolino:** Então, quando ocorre a a execução da política de contratos ali na etapa de formalização, a gente vai passar a ter um um step eh de validação de Q. Então, eh é o mesmo step que existe hoje no de validação de Q após assinatura. Então, a gente vai eh replicar ele para esse para essa etapa aqui. Ã, e aí a gente vai com o intuito de antecipar a validação de Q. Então, uma vez que houver esse esse step aqui nessa etapa, logo após de análise de formalização, vai ter a checagem lá daquele campo de alienação. Nesse momento, ele já vai estar preenchido com a com a a premissa de que ele foi validado. Então, tanto automaticamente pelo motor ou por um analista de de backoffice, ele vai chegar nesse momento aqui ah já com esse valor eh de IQ validado. E aí, se ele tiver IQ, ah, vai ser aberta uma tarefa de de comercial para eh entrar em contato com o cliente, fazer o alinhamento ali, dar ciência para ele de que ele tem o IK e já tentar fazer já já tentar fazer a coleta e o cadastro desse débito ali na própria tarefa.

  
  

### **00:01:28**

  

**Gustavo Bertolino:** Isso vai fazer o quê? com que o subrecurso de débitos tenha ali já disponível o valor de Q eh dentro da LAP, tá? E aí, uma vez que essa tarefa for aprovada, ela vai o o lead vai prosseguir paraa revisão de proposta e na revisão já vai já vai ter ali a a contabilização do débito de quê? para mostrar ali o saldo líquido pro cliente. Ã, e aí se ele edita, vai seguir o mesmo fluxo que a gente tem hoje hoje de edição. Então, volta lá paraa formalização. Ah, só que aí nesse novo voltar, se for aprovado, ele vai cair direto para contrato assinatura. Ah, pode falar.

**Vinicius Rodrigues:** Eh, eh, desculpa, talvez, talvez você já ia até falar nesse quando vai paraa formalização, é que é a política, né?

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** Aí tem que pô,

**Gustavo Bertolino:** Política de contratos.

**Vinicius Rodrigues:** aí tem que lembrar que se penciar na política de segrone, a gente tem que derivar para pra formalização no backoffice, né?

**Gustavo Bertolino:** Isso aí.

**Vinicius Rodrigues:** Acho que dá acho que daria para deixar mais claro aí no no desenho.

  
  

### **00:02:37**

  

**Gustavo Bertolino:** Tá. Vou vou incluir aqui. Mas ele cairia direto pra assinatura de qualquer maneira.

**Vinicius Rodrigues:** Desculpa. Como assim?

**Gustavo Bertolino:** Eh, eu entendi que não vai cair paraa revisão de novo, ele vai cair direto pro fluxo de assinatura.

**Vinicius Rodrigues:** Ah, não, perfeito. Isso mesmo. Se se for aprovada, né? Não, perf. Isso mesmo.

**Gustavo Bertolino:** Isso. Eh, beleza. O, uma vez que o que o cliente conseguiu sair desse loop aqui, ele vai para contrato, ã, vai paraa etapa de de assinatura e concluída essa etapa, ele vai de novo cair no step de validação de Q, onde de novo a gente vai seguir a mesma validação. vai bater lá na no end point para ver o valor ali do do campo de alienação. E tendo ali a a checagem de de que tem q, ele vai cair aqui no ele vai abrir uma tarefa de liberação para que o time de liberação faça a validação desse boleto. E aí tem o fluxo aqui de caso tem algum problema, alguma divergência com boleto, ele vai gerar uma um pendenciamento, ou seja, uma rejeição com motivo interno ali.

  
  

### **00:03:48**

  

**Gustavo Bertolino:** E isso vai abrir uma tarefa do do comercial novamente. Comercial vai lá entrar em contato com o cliente de novo e aí uma vez que ele conseguiu obter esse boleto atualizado, etc., ele volta a tarefa pro eh analista de formalização, de liberação, desculpa. Ah, então tem esse loop aqui, tá? Tá um pouquinho eh tá um pouquinho truncado aqui, mas é basicamente eh se liberação, se liberação pendencia, cai pro comercial, o comercial vai lá, pega esse boleto atualizado, aprova, gera uma liberação de novo. E aí se o a se liberação penciar, fica nesse loop, né? Volta pro comercial, comercial aprova, volta paraa liberação de novo. Liberação aprovou, vai para desembolso. Qualquer descarte em uma dessas tarefas continua do mesmo jeito que existe hoje, que que tá hoje, tá? Gera um descarte do lead aqui também lá naquela primeira, naquele primeiro loop de validação de que se houver o descarte também gera o eh se se houver a recusa, né, gera o descarte do lead. até aqui tudo bem quanto ao fluxo, pessoal. Então, eh, eu vou aqui direto para para as duas tarefas, né, que é basicamente, eh, implementar eh os steps ali do do lado do orquestrador, eh, usando um change aí de novo e separando do fluxo que que existe hoje, tá?

  
  

### **00:05:34**

  

**Gustavo Bertolino:** A gente não vai alterar nada do fluxo que existe hoje. A gente vai simplesmente implementar esses novos steps ali num numa lógica eh dedicada a elas, a a ela, né, a essa a esse novo fluxo. Deixa eu ver aqui. É um uma primeira um um primeiro item que eu tinha eh pensado aqui é remover aquele aquela verificação de dessa dessa marcação aqui, ó, porque acho que ainda tá tem esse fallback lá, né, Vini, de olhar essa flag aqui e não olhar o campo L. E aí eu tava pensando em já aproveitar e fazer essa remoção lá, dado que a gente vai passar a olhar só esse campo de alienação.

**Vinicius Rodrigues:** Sim. Nossa, que engraçado. Eu tinha, eu acabei de abrir essa tesc. Eh, então,

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** então tu vai puxar, né? Já, já deu, já deu o tempo, né? Só fica,

**Gustavo Bertolino:** é porque eu acredito que já deu tempo e não precisaria mais a gente ficar olhando isso aqui.

**Vinicius Rodrigues:** tá?

**Gustavo Bertolino:** Isso aqui seria até perigoso, né? Porque se a gente passar algum lead ali e olhar só essa flag, talvez a gente tá colocando, a gente pode colocar o lead no fluxo errado,

  
  

### **00:07:01**

  

**Vinicius Rodrigues:** Não,

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** perfeito. Pode remover sim.

**Gustavo Bertolino:** Bom, então isso aqui já eu vou eh colocar numa tarefa do gira já. E aí a essa primeira tarefa aqui, né, que eu falei que é a a uma das duas que eu tinha mencionado ali, que são as principais, essa é justamente de colocar o fluxo ali de steps naquele primeiro bloco lá antes de revisão de proposta, né? Então é criar um team a dia específico para esse para essa nova lógica. Então eu sugeri aqui com esse nome, tá? deixar bem claro assim a a para designar bem qual é o fluxo que a gente tá lhe dando. Ã, bom, ele colocou aqui constante e tal, mas o nome seria esse. Ele falou, mencionou também questão de versão ali do do change ed, mas acredito que siga no mesmo padrão do que os outros estão implementados ali. Ah, beleza. Então, a partir de formalization análisis aprovado ou de uma tarefa de backoffice concluída e aprovada, ele vai cair para pro pra validação de Q. Ah, aprovado, segue paraa revisão, rejeitado abre a tarefa do comercial.

  
  

### **00:08:27**

  

**Gustavo Bertolino:** Então essa essa tarefa vai implementar isso. E no caso de erro, eh eu pensei nichar da mesma forma lá, que aí a gente teria um processamento ali meio que travado, ele ficaria em DLQ e a gente não avançaria esse lead enquanto não for resolvido esse campo, porque assim, esse campo ele precisa estar marcado com tru ou false, né? O nulo aqui não não a gente parte da premissa que o nulo aqui não seria um caso para pro lead avançar.

**Mateus Alcova:** Nesse ponto não faz sentido um retry a ter o retry,

**Gustavo Bertolino:** É, já aí teria o retry, tá? É,

**Mateus Alcova:** mas o retry seria manual por nós ou automaticamente via código?

**Gustavo Bertolino:** a princípio automaticamente via código pelo pelo processo de DLQ,

**Mateus Alcova:** Perfeito.

**Gustavo Bertolino:** tá?

**Mateus Alcova:** Legal. Beleza.

**Gustavo Bertolino:** H, beleza. Aí, no caso, o fluxo de de comercial, ele só tem acho que o beneciar aqui eu, eu preciso até tirar porque nem tem essa possibilidade aqui. O comercial só aprova ou rejeita, tá? Então ele aprovando, o fluxo segue paraa revisão de proposta, porque isso envolve o quê?

  
  

### **00:09:52**

  

**Gustavo Bertolino:** Envolve justamente ele ter inserido lá o boleto e eh preenchido as informações ali de quê? Na tarefa. E aí a revisão segue o mesmo o mesmo fluxo que já existe hoje, tá? Então aqui o que tá em verde é o que a gente vai implementar de novo. Tá em vermelho é são cenários ali problemáticos, né, de descarte ou descarte do lead problemáticos, mas já previstos, tá? Ou de descarte ou de cair na DLQ caso o o campo de alienação venha nulo ou vazio. E aí pros demais em branco aqui, o fluxo é o fluxo já implementado, tá? Então essa tarefa ela vai prover esse conjunto aqui de steps lá no orquestrador, tá? E a gente tem aquele change de por stage, né? Então daria pra gente testar em stage, mas deixar desabilitado para prod, né, Marcelinho? Então acho que já daria para subir essa estrutura sem depender de nada, né?

**Marcelo Rodrigues (Marcelinho):** Isso. Uhum. Stage em only.

**Gustavo Bertolino:** Eu vou detalhar isso também. Então isso aqui seria uma uma primeira tarefa lá, tá, pessoal?

  
  

### **00:10:59**

  

**Gustavo Bertolino:** Alguma dúvida quanto a esse detalhamento aqui, a esse escopo?

**Mateus Alcova:** Ah.

**Vinicius Rodrigues:** Ô Gu, uma pergunta. Eh, a a gente nós temos um change ID para que a gente adicionou para fazer o o a

**Gustavo Bertolino:** Угу.

**Vinicius Rodrigues:** adição do fluxo eh de contato comercial e liberação. Será que já dá para entrar no seu escopo já remover esse tem JID? até para até para já facilitar a a inclusão desse dessa alteração de fluxo, porque a gente incluiu já tem mais de 7 dias, né? Então, garantidamente esse ID já é já é passivo de remoção. Aí se caber no teu escopo, tu remove porque facilita vai facilitar ali a inclusão desse dessa modificação. Então você pode assumir que o fluxo hoje que que considera eh contato comercial e liberação já é o já faz parte do fluxo original e ele não precisa estar condicionado.

**Gustavo Bertolino:** Isso é É,

**Vinicius Rodrigues:** Adot, entendeu? Por isso que já vale remover.

**Gustavo Bertolino:** é, eu é justamente o que eu mapei aqui, tá? Ó, tipo, hoje o fluxo ali de Q valida de validação e Q que que abre comercial, liberação, ele vai ser mantido ali e a gente pode inclusive remover o change id.

  
  

### **00:12:14**

  

**Vinicius Rodrigues:** Ah, não. Perfeito. Então, desculpe.

**Gustavo Bertolino:** Mas só para deixar claro que a gente não vai mexer nele assim, tipo, eh, até para pra pro mate e pra Mari, eh, porque a gente tá meio que fazendo o mesmo fluxo, só que invertendo os steps, né? A gente não pode pegar esses steps atuais lá e só invertê-los e achar que isso vai funcionar. Não é assim.

**Vinicius Rodrigues:** Hum. Hum. Perfeito.

**Gustavo Bertolino:** A gente tem que criar um workflow novo e é aquele que tá aquele que tá rodando atualmente, a gente deixa ele quietinho ali, tá? Mesmo que a gente precise criar eh blocos novos de steps, a gente precisa seguir dessa maneira, tá, pessoal? Porque é justamente por conta daquele processo de replay dos steps que rodam atualmente. Então, se eu alterar qualquer coisa ali,

**Vinicius Rodrigues:** Outra

**Gustavo Bertolino:** quando aquele fluxo vir rodar rodar de novo via replay, ele vai olhar aquele step alterado e falar: "Não, pera aí, mas tá alterado aqui em relação a ao workflow inicial que eu tenho, então ele pode dar um erro não determinístico lá", tá, pessoal?

  
  

### **00:13:20**

  

**Gustavo Bertolino:** Então, só para deixar claro esse detalhe.

**Vinicius Rodrigues:** outra pergunta, eh, hoje a gente tem, olha só, primeiro a gente, eh, adicionou aquele eh base base auto base auto actor. que falou,

**Gustavo Bertolino:** FL

**Vinicius Rodrigues:** lembra que ele ele ele passou a conter o fluxo comum entre auto entre force low e reestruturação. Aí tudo tudo que envolve pós-assinatura tá lá.

**Gustavo Bertolino:** Ага.

**Vinicius Rodrigues:** Só que agora a gente já adicionou um um outro fluxo que é o o contract chain running, que ele tá replicando o a mesma coisa que tá nesse nessa nesse workflow base. Eh, agora que a gente vai fazer essa alteração, como como isso não envolve reestruturação, será que daria para fazer só no contract running para não ter que para não ter que mexer no base?

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** E eu eu não sei se você chegou a olhar esse ponto.

**Gustavo Bertolino:** não cheguei olhar nesse detalhe, tá v usar já esse esse essa nova classe contract runner ou alguma outra classe similar para justamente a gente usar composição e não herança. dentro dessa estrutura do do orquestrador, porque o Marcelinho implementou esse contract runner justamente pra gente começar a desacoplar desse o código, né, desse base workflow, tá?

  
  

### **00:14:39**

  

**Vinicius Rodrigues:** Mhm.

**Marcelo Rodrigues (Marcelinho):** Então o basfow já morreu,

**Gustavo Bertolino:** Eu acho que não.

**Marcelo Rodrigues (Marcelinho):** né? Tipo, morreu assim para for,

**Vinicius Rodrigues:** Não é não.

**Gustavo Bertolino:** Não.

**Marcelo Rodrigues (Marcelinho):** para nosso fortilone morreu, né?

**Vinicius Rodrigues:** Ah, morreu.

**Marcelo Rodrigues (Marcelinho):** Aí solou pap usando.

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** Ah, morreu.

**Vinicius Rodrigues:** Morreu.

**Marcelo Rodrigues (Marcelinho):** Aí soltou o pap que tá usando.

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** É reestruturação,

**Gustavo Bertolino:** entendi.

**Vinicius Rodrigues:** porque ele depende do coordenator, né? O coordenator ainda não é usado pro por reestruturação, né? É isso.

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Так.

**Gustavo Bertolino:** eu entendo que a gente o o que for pegar aqui, ele que vai ser, provavelmente vai ser vai ser eu, é, já poderia usar ali o essa estrutura, tá, do contract runner ali ou até um runner específico para esse fluxo aqui. E aí ele vai compor a mesma, ele vai entrar ali e ser injetado no mesmo workflow de de auto de first law,

**Marcelo Rodrigues (Marcelinho):** Mas eu acho que o flux hoje já tá,

**Gustavo Bertolino:** igual o contract runner já usa já

  
  

### **00:15:20**

  

**Marcelo Rodrigues (Marcelinho):** não tá usando.

**Vinicius Rodrigues:** Tá, tá. Não, já já usa. Não, já usa.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** tá. Uhum.

**Gustavo Bertolino:** usa isso.

**Vinicius Rodrigues:** acho que o ponto de atenção aqui é que a gente não precisa mais se preocupar com o base, talvez, né?

**Marcelo Rodrigues (Marcelinho):** Ah, isso,

**Vinicius Rodrigues:** Vai no run aí se se sobrar tempo,

**Marcelo Rodrigues (Marcelinho):** exato.

**Gustavo Bertolino:** S.

**Vinicius Rodrigues:** dá para dar uma limpadinha nesse base para ele ir morrendo aos poucos, né? Porque como reestruturação não tem nada de Q, talvez a gente pode arrancar todo esse bloco que envolve Q dessa orquestração que é usada por reestruturação,

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** É, só precisa, é, na verdade sempre vai ter IQ, né?

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Só que IQ interna.

**Vinicius Rodrigues:** é. Não, mas é porque é porque esse bloco ele é exclusivo de Q externo, né?

**Marcelo Rodrigues (Marcelinho):** É, né? Uhum.

**Vinicius Rodrigues:** Ele é eh essa essa essa step que é o step de skip, ele é exclusivo de de Q externo e ele ele é sempre líder de reestruturação sempre.

  
  

### **00:16:04**

  

**Vinicius Rodrigues:** Então, por isso que ele nunca cai nesse bloco que envolve comercial e liberação.

**Gustavo Bertolino:** É, ele não utilizaria, né? Ele passaria pelo ele poderia até passar pelo step de skip, mas ele já sairia fora, né?

**Vinicius Rodrigues:** Perfeito. Perfeito.

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** eu posso também, tipo, separar uma tarefa ali de limpeza para isso, mas eu entendo que a gente poderia fazer isso no pós rollout, sabe?

**Marcelo Rodrigues (Marcelinho):** É, depois do rolout melhor. Uhum.

**Gustavo Bertolino:** Aí a outra tarefa principal é justamente o o fluxo ali pós assinatura, tá, pessoal? Então, usaria o mesmo change de ID para controlar os dois. Porque assim, eles precisam entrar juntos, né, casados, porque pensam um workflow, aquele essa estrutura aqui antes de revisão entrar e e não ter essa aqui, daria um seria um problema ali pro fluxo, né? Então,

**Marcelo Rodrigues (Marcelinho):** mesmo que eu entendi,

**Gustavo Bertolino:** as duas estruturas é as duas estruturas precisam entrar juntas,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** então elas vão ser essa aqui vai ser controlada pelo mesmo change ID.

  
  

### **00:17:04**

  

**Gustavo Bertolino:** H ah, ele fala de versão aqui. Acho que é mais questão do do change mesmo. Ah, default version, que é a versão atual, segue o fluxo atual, né, que é abre dá comercial e vai pra liberação. Aí pro fluxo novo, uma vez que ele entendeu aqui que tem que tem o campo de IQ ali, ele faz a verificação, se tiver aprovado, se se não tiver IQ, né, vai direto para eh desembolso. Ã, se tiver IQ, ele vai abrir a tarefa deliberação. Eh, campo de alienação nula ou vazio, entra na mesma no mesmo processo de DLQ, tá? A gente fica ali parado sem avançar até a gente resolver esse campo. Eh, e aí a tarefa de liberação se aprovada é porque o lead, o boleto do lead tá tudo OK. Ah, Penciamento faz o loop para comercial de novo e rejeitado é porque tem um descarte ali e aí o ocorre o descarte da da proposta, tá? Ah, deixa eu ver aqui. É aqui pro comercial também. Mesma coisa. Se ele tiver, se o comercial gerar um descarte também, uma reprovação, vai gerar o descarte da lap, tá?

  
  

### **00:18:38**

  

**Gustavo Bertolino:** E aqui eu coloquei mais em formato visual para ficar claro para quem eh para quem olhar essa tarefa, tá? Então esse seria o a segunda principal tarefa, tá? implementar o workflow, o conjunto de steps no pós-assinatura pra gente ter ali a inversão de de taref de de tarefas, tá? Abre primeiro liberação e depois comercial. E aí pode ter o mesmo loop que a gente já vem tratando ali entre comercial, liberação e aí se aprovado vai para desembolso. Qualquer uma, qualquer qualquer reprovação em uma delas gera o descarte. quanto escopo dessa outra tarefa. Tudo bem, pessoal? Aí eu coloquei aqui também testes, né, do workflow, como que funcionaria isso, monitoramentos, que a gente pode também ter uma tarefa ali para centralizar isso, testes de ponta a ponta em stage. Então pode também ter uma tarefa eh separada ali. E aí rollout, mas pra gente também ter um uma clareza assim, uma ordem, né? saber o que que precisa eh ser feito ali de eh de alinhamentos dos combinados para fazer o rollout, tá?

  
  

### **00:20:09**

  

**Gustavo Bertolino:** Eh, aí eu tenho algumas dúvidas, né? Eh, quantas tentativas de contato o cliente, o o comercial vai fazer? Eu não sei como que isso vai ficar, tá, pessoal? Porque lá no primeiro refinamento, eh, eu não lembro como que o Renan tinha colocado isso. Eh, se ele disse que o comercial, eu não lembro se ele tinha falado pro comercial aguardar e só concluir a tarefa depois de ter obtido de fato esse esse boleto e etc. Então, eu vou verificar com isso, com ele isso, tá?

**Marcelo Rodrigues (Marcelinho):** É com comercial. É ele que se vira lá,

**Vinicius Rodrigues:** Oj.

**Marcelo Rodrigues (Marcelinho):** ele só avança com boleto, senão deixa lá.

**Gustavo Bertolino:** É, eu eu a princípio coloquei dessa forma, tá? falou, ó, ele só conclui essa tarefa se ele conseguir de fato alguma devolutiva ali do boleto com o cliente.

**Marcelo Rodrigues (Marcelinho):** Isso aí. Inclusive ele, o Renan tava até falando de parar de descartar por inatividade. Deixa a Lop vencer. Faz sentido.

**Gustavo Bertolino:** Porque era justamente aquele ponto, né, do pessoal tinha falado, não, estica mais essas tarefas aí e conclui ela só lá depois fal não pessoal tem que ser uma coisa sequencial, sabe?

  
  

### **00:21:15**

  

**Gustavo Bertolino:** Tipo, ele não vai dar sequência no fluxo enquanto ele não resolver essa esse essa questão

**Marcelo Rodrigues (Marcelinho):** É, não é porque não adianta,

**Gustavo Bertolino:** do

**Marcelo Rodrigues (Marcelinho):** né? Depois o quê? Depois assena contrato, então, tipo,

**Gustavo Bertolino:** Ja.

**Marcelo Rodrigues (Marcelinho):** se assinar errado o valor de novo, a gente não resolveu nada. Realmente acho que não faz sentido.

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Vamos pelo caminho mais simples.

**Vinicius Rodrigues:** é que é é que o que eles estavam querendo garantir é que esse o consultor entrar em contato, aí ia pedir o boleto, mas ele não queria perder o contato com esse cliente porque mais tarde se precisasse do bole de novo já tava em contato com ele, sabe? Aí por isso que eles queriam esticar até lá na ponta. Eh,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** pô,

**Gustavo Bertolino:** o que eu não vejo que não faz muito sentido,

**Vinicius Rodrigues:** mas sim,

**Gustavo Bertolino:** né? Porque a gente pode abrir mais tarefas, né?

**Vinicius Rodrigues:** sim.

**Gustavo Bertolino:** Aí um segundo ponto é aquele ponto que você colocou,

  
  

### **00:21:55**

  

**Vinicius Rodrigues:** É.

**Gustavo Bertolino:** Marcelinho, se tem se se é possível a gente já colocar alguma marcação na tarefa do comercial para ele saber, para ele tá ciente ou ter mais clareza de que é um um lead com IQ, né, para ele já ser mais assertivo na tratativa, nessa abordagem com o cliente, né?

**Marcelo Rodrigues (Marcelinho):** É, então porque hoje o atendimento comercial é só em um ponto, né? Aí a galera recebe lá no BX, vai tá lá atendimento comercial. Ah, já sei o que fazer. Só isso. Agora ele vai abrir lá, ele vai ter que analisar o leíd para entender que raio, por que que chegou para ele.

**Gustavo Bertolino:** É, e atualmente a gente tem uma tarefa de comercial muito genérica, né? A gente não tem nenhuma marcação a não ser o notas, né? Mas assim, nesse momento que chegar para ele,

**Marcelo Rodrigues (Marcelinho):** Então,

**Gustavo Bertolino:** o notas não vai estar preenchido ali com essa questão do IQ, né?

**Marcelo Rodrigues (Marcelinho):** então o que que eu acho, tá? O os steps eles já falam qual que é a situação do cliente.

  
  

### **00:22:49**

  

**Marcelo Rodrigues (Marcelinho):** Eu não sei se de repente assim olhando visão futuro, tá? Não que a gente faça isso alguma coisa agora disso, mas o ideal seria o quê? Eu passar pro uma tela ali pro consultor falando assim: "Olha, o que que o cliente precisa fazer para pagar? Que que tá pendente de tarefa?" Então a gente listar só as tarefas pendentes, só os steps pendentes numa linguagem que ele entenda, ó, precisa fazer isso, isso e isso, ó. Então, a IQ precisa enviar boleto de Q, enviar não sei o quê, não sei o quê. Eu acho que tem, só que o duro é isso, né? Que a nossa tarefa que a gente colocou ali, a gente não tem uma tarefa de IQ, né? Exatamente aberta, né?

**Gustavo Bertolino:** É, não tem. É a tarefa do comercial, né?

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** Para ele aparece tarefa do comercial.

**Marcelo Rodrigues (Marcelinho):** não ficou genérica.

**Gustavo Bertolino:** Não é uma tarefa específica de quê, sabe?

**Marcelo Rodrigues (Marcelinho):** Eu acho que essa questão do comercial, ela acaba desto pouquinho, entendeu?

  
  

### **00:23:37**

  

**Marcelo Rodrigues (Marcelinho):** Nesse passo aí, eu acho que o comercial ele atua por uma missão específica, que é a questão do quê? Inclusive, não vejo nem problema de ter comercial ter duas tarefas ao mesmo tempo, porque sempre vai ser a mesma pessoa, né? Na hora que comercial pega o lead, é sempre o mesmo, né?

**Gustavo Bertolino:** eh acho que É,

**Marcelo Rodrigues (Marcelinho):** sempre mesmo.

**Gustavo Bertolino:** não sei se é mesmo, se é sempre a mesma pessoa. Ele, se ele tiver duas tarefas para o mesmo livro.

**Marcelo Rodrigues (Marcelinho):** Se ele pegar, peguei um lead, esse lead vai ser sempre ser tratado com esse com o cara do comercial, essa pessoa do comercial, tipo comercial, tem duas pessoas do comercial atendendo o mesmo leídam

**Gustavo Bertolino:** Aham. Ah,

**Vinicius Rodrigues:** Quem e onde controla quem controla isso?

**Gustavo Bertolino:** sim.

**Marcelo Rodrigues (Marcelinho):** tudo pro plan lá.

**Vinicius Rodrigues:** Ah, tá.

**Gustavo Bertolino:** Ah.

**Vinicius Rodrigues:** Porque o backoffice a LAP por conta sozinhos não fazem isso, né?

**Marcelo Rodrigues (Marcelinho):** Não é porque ele não foi feito para isso. A gente tá na gambiarra ainda,

  
  

### **00:24:31**

  

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** por isso que eles estão suportando com planilha.

**Vinicius Rodrigues:** tá na gambiarra. Ah, legal.

**Marcelo Rodrigues (Marcelinho):** A gente deveria resolver isso na tuilho lá com a com a empurrada, não sei, né? Tipo como é que vai ser o molde

**Vinicius Rodrigues:** Acho que vocês estão implementando já, né, pessoal de CJ a a carteira, né?

**Marcelo Rodrigues (Marcelinho):** isso.

**Gustavo Bertolino:** Já implementaram,

**Vinicius Rodrigues:** Tem tem que Yeah.

**Gustavo Bertolino:** viu?

**Marcelo Rodrigues (Marcelinho):** A carteira é,

**Gustavo Bertolino:** O processo de caracterização já tá no ar.

**Marcelo Rodrigues (Marcelinho):** então é que eu não tenho visão disso,

**Gustavo Bertolino:** Inclusive,

**Marcelo Rodrigues (Marcelinho):** né? lá como é que tá.

**Gustavo Bertolino:** inclusive o pessoal de formalização já já utiliza esse processo, tá? Não só comercial, eles tipo tem um botãozinho ali que eles puxam e aí cai o o próximo lead da fila, vamos dizer assim, para eles atuarem.

**Marcelo Rodrigues (Marcelinho):** Eita, na decisão assistida também.

**Gustavo Bertolino:** Eu não sei, não sei por qual tela eles pegam, mas assim, eh, eles já têm esse processo, tá, de, inclusive, se eles ficarem com uma tarefa ali, eles não conseguem pegar outra, tipo, eles só fazem por essa puxada da carterização.

  
  

### **00:25:24**

  

**Mateus Alcova:** Ô Gu, é na tela de oportunidades em aberto que eu tinha feito lá em

**Gustavo Bertolino:** Ah,

**Mateus Alcova:** Autofim,

**Gustavo Bertolino:** então, mas não é só para alto fim que você aplica, né?

**Mateus Alcova:** não é? É que começou com Autofim. Aí o o microsserviço que cuida disso é o CRM Bridge, que ele ele faz essa ponte aí,

**Marcelo Rodrigues (Marcelinho):** Ah, tá ali embaixo. Acho que você não tem acesso,

**Mateus Alcova:** tá?

**Marcelo Rodrigues (Marcelinho):** ó.

**Mateus Alcova:** Ah, você não tem acesso não é oportunidades em aberto.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** não, não tá aí não.

**Mateus Alcova:** Olha aí, deixa eu ver.

**Marcelo Rodrigues (Marcelinho):** É que eu olhei operação infân a que era ele.

**Gustavo Bertolino:** É que não tem oportunidadezinho aberto não,

**Mateus Alcova:** Eh, eh,

**Gustavo Bertolino:** mas eu sei que tem um processo da Zorro ali por trás dos panos também, né, nesse processo de carterização

**Mateus Alcova:** isso. O CRM Bridge ele conecta com Azorro CRM ali. E aí lá que que tem essa forma de eh de

  
  

### **00:26:12**

  

**Gustavo Bertolino:** de puxar o o as tarefas,

**Mateus Alcova:** puxar isso de puxar e vincular também,

**Gustavo Bertolino:** né?

**Mateus Alcova:** tá?

**Gustavo Bertolino:** É, a atribuição já ocorre ali também, né, Mate? Você sabe dizer?

**Mateus Alcova:** Isso sim, já ocorre também.

**Gustavo Bertolino:** Hã,

**Vinicius Rodrigues:** О.

**Gustavo Bertolino:** de maneira que quando o pessoal puxa de lá, eu acredito que esse botão aqui já nem apareça para atribuir, né? Porque aí já vai tá atribuído pra pessoa. Então, já tem esse processo lá de carterização, tanto para formalização como para para comercial. Inclusive tava gerando um bug esse processo. Aí eu tive que reacionar o pessoal lá de CJ Tools porque tava gerando, tava possibilitando o time de formalização, por exemplo, fazer puxadas de tarefas que já estavam já estavam encerradas, sabe? Já estavam canceladas. M. Então, tava gerando todo um uma bagunça para eles lá, né? Eles estavam atuando em tarefas que não precisavam mais porque já tinha sido

**Marcelo Rodrigues (Marcelinho):** M.

**Gustavo Bertolino:** recusado assim o lead, né? já tinha sido descartado e foi por esse processo.

  
  

### **00:27:13**

  

**Gustavo Bertolino:** Mas e voltando, ô Marcelinho, eu tava pensando em na tarefa do comercial, dado que nesse momento que ele passou já por por pela etapa de formalização, tanto automático como manual, então nesse momento aqui que foi que vai que que foi gerada a tarefa do comercial antes do do revisão, eh, o campo de elienação já estaria eh já estaria gravado e validado. Então a gente e o backoffice tem acesso a esse campo agora, então daria para trazer alguma marcação aqui para dizer que esse lead tem que sabe aproveitando desse campo nessa tarefa aqui,

**Marcelo Rodrigues (Marcelinho):** Sim, só que só que aí assim,

**Gustavo Bertolino:** sabe?

**Marcelo Rodrigues (Marcelinho):** eu não sei se vai ficar claro ainda pro comercial o por caiu para ele, né? Foi porque o cliente tava pedindo, ele tava falando com a IAI e não voltou.

**Gustavo Bertolino:** Não.

**Marcelo Rodrigues (Marcelinho):** Por que que caiu para mim?

**Gustavo Bertolino:** Então aí nessa tarefa a gente deixaria uma mensagem, alguma coisa bem clara além do campo, né? Então,

**Marcelo Rodrigues (Marcelinho):** uma mensagem.

**Gustavo Bertolino:** do tipo,

**Marcelo Rodrigues (Marcelinho):** Como assim?

  
  

### **00:28:16**

  

**Gustavo Bertolino:** é, tipo, eu vou ter o campo já de alienação, eu traria o campo para cá e colocaria uma mensagem bem clara, dizendo: "Ó, esse lead tem Q, então precisa resolver a questão do IQ com o cliente, precisa pegar o boleto com de Q com o cliente".

**Marcelo Rodrigues (Marcelinho):** Mas no notas, por exemplo,

**Gustavo Bertolino:** Não, aqui dentro pode assim, no notas talvez não fique tão destacado, mas em algum painel aqui, entendeu? Algum card.

**Marcelo Rodrigues (Marcelinho):** né? É que eu acho que assim, a gente só tá precisa validar lá eh se tem essa essa dor realmente, né? ver com o comercial lá como é que funciona. Acho que é mais uma decisão de produto, na verdade.

**Gustavo Bertolino:** É que meu medo é ele não pegar o boleto nesse momento, entendeu? E ele precisa,

**Marcelo Rodrigues (Marcelinho):** Vamos pegar o boleto. Como assim?

**Gustavo Bertolino:** ele precisa pegar o boleto e alinhar com o cliente,

**Marcelo Rodrigues (Marcelinho):** Ah, sim,

**Gustavo Bertolino:** entendeu?

**Marcelo Rodrigues (Marcelinho):** sim.

**Gustavo Bertolino:** Porque ele vai paraa revisão se ele aprovar.

  
  

### **00:29:07**

  

**Marcelo Rodrigues (Marcelinho):** Isso. Então, por isso que na nessa etapa aí precisar entender se vai ficar claro pro do jeito que tá, se a gente fazer nada, certo? Entendi que a solução a gente não vai fazer nada, vai deixar a tela como tá.

**Gustavo Bertolino:** Aham.

**Marcelo Rodrigues (Marcelinho):** Isso aí dá para entender ou o comercial não vai entender?

**Gustavo Bertolino:** Justo. Boa.

**Marcelo Rodrigues (Marcelinho):** Acho que a pergunta que a gente tem que fazer ali para pros times,

**Gustavo Bertolino:** B. Eu posso posso puxar isso então,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** pessoal? Acho que bo eh bom ponto, Marcelinho. Então eu puxo esse essa questão, tá?

**Marcelo Rodrigues (Marcelinho):** Porque aí de repente talvez o mais barato seja colocando notas, né?

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Tipo,

**Gustavo Bertolino:** Sim,

**Marcelo Rodrigues (Marcelinho):** se for nessa linha aí,

**Gustavo Bertolino:** sim.

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** É, o que o que eu tô tentando trazer que, tipo,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Gustavo Bertolino:** dado que o backfice nesse momento ele já tem a capacidade de de olhar o essa marcação de alienação, daria pra gente deixar em alguma algum lugar separadinho assim, tipo bem destacado pro para No. erro, sabe?

  
  

### **00:29:59**

  

**Gustavo Bertolino:** Mas talvez no notas já resolva. Se eles falarem: "Não, pessoal, coloca no notas ali e baseado nessa marcação de alienação que a gente já consegue resolver". E aí, de novo, aqui nesse momento já seria a marcação de alienação que foi validada, tá pessoal? Não é a não é o o que o cliente simplesmente informou, não, tá?

**Marcelo Rodrigues (Marcelinho):** sabe que tem,

**Gustavo Bertolino:** Então isso aqui já seria uma uma marcação assertiva mesmo.

**Marcelo Rodrigues (Marcelinho):** né? Então, a outra opção era criar uma tesque exclusiva para isso, né? Para essa tarefa de quê?

**Gustavo Bertolino:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** Porque aí o nome ali em cima, tá vendo? Atividade de contato comercial, o nome seria coleta de boleto de quê? Aí ficaria mais claro o que que é essa tarefa,

**Gustavo Bertolino:** ponto.

**Marcelo Rodrigues (Marcelinho):** entendeu? que talvez possa ter, talvez até o mais simples, né, de fazer.

**Gustavo Bertolino:** É porque aqui a gente tem a flexibilidade, né, de criar um step específico e criar uma tarefa com nome correspondente, né, não teria problema, né, pro, vamos dizer assim, proador é mais um step e sendo de backoffice, ele vai criar uma tarefa ali dentro do análisis, né?

  
  

### **00:31:07**

  

**Marcelo Rodrigues (Marcelinho):** Isso. Só que a gente tem que só ir lá no análise lá no frontend e fazer só para fazer o deparo aí,

**Gustavo Bertolino:** É isso.

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** Tem o deparo do fronte.

**Marcelo Rodrigues (Marcelinho):** Para um nome bonito.

**Gustavo Bertolino:** Verdade.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** É bom ponto. Vocês acham que é o melhor caminho, pessoal? Acho que eu vou, eu eu entendo que sim. fazer uma tarefa específica de que comercial, backoffice, por exemplo.

**Vinicius Rodrigues:** a gente tinha dado essa proposta na primeira implementação e aí alguém falou que não queria aumentar ainda mais o número de tarefas eh relacionadas ao consultor comercial. Mas eu acho uma boa ideia mesmo, porque caso eh da forma que tá o consultor comercial quando carteriza para pegar uma tarefa primeiro tem que entender o contexto do leite para depois saber como atuar. Eh, mas vale só um double. Será que será que vale um double check ali com o Renan? Só para levantar essa ideia.

**Marcelo Rodrigues (Marcelinho):** importante.

**Gustavo Bertolino:** Vou vou vou fazer esse essa checagem, tá?

  
  

### **00:32:02**

  

**Gustavo Bertolino:** Também aí já resolva esses dois pontos.

**Marcelo Rodrigues (Marcelinho):** É assim, eu acho estranha essa questão aí que ainda não tá resolvida, né? Eu acho que isso aí é diferente, tá? Esse fato aí de coletar é uma tarefa do workflow, não é uma tarefa de consultoria, é uma atividade que precisa ser feita. Ela pode ser hoje é o consultor que vai fazer porque a gente não tem tela para isso, mas no futuro vai ser substituído por uma tela, entendeu? Então por isso que eu acho que faz sentido ter um step aí.

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** É um step, eu vou ter que mandar a coleta de q aí do boleto de Q, seja por consultor ou seja outra coisa, entendeu? Então é uma tarefa workflow,

**Gustavo Bertolino:** Ah, entendi.

**Marcelo Rodrigues (Marcelinho):** é diferente daquela coisa de consultoria que eu tô ajudando o cliente a fazer a tarefa dele.

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Eu não tô ajudando o cliente a fazer a tarefa dele, eu estou viabilizando o cliente a fazer, porque ele não tem opção de fazer sozinho.

  
  

### **00:32:54**

  

**Marcelo Rodrigues (Marcelinho):** É um pouco diferente, né? Meu canal é Um consultor

**Gustavo Bertolino:** É que mais tá. é que mais tarde você falou que vai ter um uma tela para fazer isso, mas uma tela para o cliente ou para o para algum especialista colocar isso?

**Marcelo Rodrigues (Marcelinho):** não, eu tô chutando assim, tipo, ah, assim, no futuro a gente pode dar essa opção, de alguma forma a gente tem que coletar esse boleto dele, certo?

**Gustavo Bertolino:** Sim.

**Marcelo Rodrigues (Marcelinho):** É uma atividade de workflow, então vamos supor lá no futuro é o CJ web que vai resolver, não sei, talvez eu lá na tela lá vai ter lá passa aí teu boleto, você cola lá o boleto, ele valida e fala: "Beleza, já peguei e não precisa do consultor". Entendeu? É diferente de uma tarefa de acompanhamento,

**Gustavo Bertolino:** E aí deixando o step Aham.

**Marcelo Rodrigues (Marcelinho):** sabe? que tipo já tem a tela lá e o consultor tá ajudando a fazer a tela porque ele não tá sabendo fazer isso.

**Gustavo Bertolino:** É, não é uma consultoria, é uma ação mesmo, né?

  
  

### **00:33:40**

  

**Gustavo Bertolino:** Tipo, ele tá coletando boleto,

**Marcelo Rodrigues (Marcelinho):** Nossa

**Gustavo Bertolino:** né? E aí talvez deixar esse step mais condizente com isso, no futuro tem uma a semântica fica mais fique mais adequada, não a gente não fica descasado, né? um step ali de sales,

**Marcelo Rodrigues (Marcelinho):** isso.

**Gustavo Bertolino:** alguma coisa, sendo que na verdade é um step de coleta de Q, né?

**Marcelo Rodrigues (Marcelinho):** Então, mas assim, não, assim, eu acho que tem que ser direcionado mesmo, tá? Então, por exemplo, hoje é sales, é o nome lá,

**Gustavo Bertolino:** Угу.

**Marcelo Rodrigues (Marcelinho):** só que sales direcionado, que lá que eh sendo atendido por sales. No futuro, se mudar pra tela, vai renomear o step do mesmo jeito. Só que esse renomear é só um renomear porque mudou o estilo de tarefa. Antes era o consultor que atendia, agora é o sistema, entendeu? Mas ali fica na mesma etapa, já tá tudo ali certo, não tem diferença. Eu entendo que é uma etapa do fluxo. A coleta de Q hoje é necessário no fluxo.

  
  

### **00:34:33**

  

**Marcelo Rodrigues (Marcelinho):** Eu acho que é diferente só para ter essa diferenciação, sabe? Que eu entendo a preocupação de não multiplicar o as tarefas de consultoria, porque justamente consultoria, né, só quer separar a mente assim, por que que a gente não criou tarefa de consultor? Porque o consultor ajuda a tarefa de cliente ser completa, mas hoje a gente não tem uma tarefa de cliente para ele fazer essa ação. É por isso que precisa dela.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Acho que essa justificativa.

**Vinicius Rodrigues:** B

**Gustavo Bertolino:** E e aí se a gente for seguir nessa linha de colocar alguma um no na própria no próprio título, no próprio step, algo específico de quê, mas ainda relacionado a à comercial, aqui a gente também mudaria essa outra aqui, né, para deixar claro também que é referente,

**Marcelo Rodrigues (Marcelinho):** Essa daí é do quê? Essa é depois, não é?

**Gustavo Bertolino:** é, é depois, mas assim, ele também tá fazendo uma coleta de que atualizado, né? Então eu acredito que seria acionar acionar o mesmo o mesmo tipo de tarefa que aqui faz sentido?

  
  

### **00:35:34**

  

**Marcelo Rodrigues (Marcelinho):** Mas aquele ali é quando tem divergência, né? Não é que é aquela outra parede.

**Gustavo Bertolino:** É, mas ele vai coletar o boleto de novo com o cliente, né?

**Marcelo Rodrigues (Marcelinho):** Ele vai reabrir a mesma tesque.

**Gustavo Bertolino:** ele reabriria essa mesma tese que a gente tá propondo de mudar o título.

**Marcelo Rodrigues (Marcelinho):** Ah, sim, sim. Não é, mas é a mesma tesque, né, que a gente falou. Sales contacto é que ficou tudo o mesmo nome,

**Gustavo Bertolino:** Sì.

**Marcelo Rodrigues (Marcelinho):** né? Yeah.

**Gustavo Bertolino:** Yeah. a gente tá propondo de mudar o título para algo mais direcionado para IQ, certo?

**Marcelo Rodrigues (Marcelinho):** Isso, isso. Para que? Ah, essa aí boa. Uhum.

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** Isso aí.

**Gustavo Bertolino:** Isso aqui é antes da de abrir a revisão. Aí dentro lá depois depois de lá depois de assinatura vai ter também a possibilidade de uma tarefa do comercial. Eu entendo que a gente deveria usar essa mesma tarefa que a gente tá ajustando o título.

  
  

### **00:36:20**

  

**Marcelo Rodrigues (Marcelinho):** É, a gente vai ser capaz de saber porque que atualizou. Se é só por causa de quê?

**Gustavo Bertolino:** Ah, não entendi, Marcelinho. Tipo,

**Marcelo Rodrigues (Marcelinho):** Porque aí eu entendo que essa na de baixo aí ele deu um rejected no external. Beleza.

**Gustavo Bertolino:** liberação,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** liberação pendenciou e caiu pro comercial.

**Marcelo Rodrigues (Marcelinho):** isso.

**Gustavo Bertolino:** E o comercial vai lá de novo com o cliente.

**Marcelo Rodrigues (Marcelinho):** Ó lá, rejecta de internal. Tá vendo? Só que você não sabe o motivo da rejeição. Ele é internal, mas você não sabe por internal é o consultor.

**Gustavo Bertolino:** Mas aí tenho notas, né? Tenho notas para esclarecer.

**Marcelo Rodrigues (Marcelinho):** Então,

**Gustavo Bertolino:** Não,

**Marcelo Rodrigues (Marcelinho):** mas o orquestrador vai olhar o notas para saber o que que ele abre,

**Gustavo Bertolino:** não,

**Marcelo Rodrigues (Marcelinho):** se ele abre a genérica ou essa.

**Gustavo Bertolino:** não. Mas por que que tem orquestrador tô falando do backoffice, Marcelinho? O backoffice vai abrir de vai abrir vai abrir de novo uma tarefa de comercial.

  
  

### **00:37:03**

  

**Gustavo Bertolino:** deveria abrir a mesma tarefa que a gente tá falando lá de eh que tem o título com IK, entendeu?

**Marcelo Rodrigues (Marcelinho):** Mas essa daí não é análise de backofice? Eu não entendia essa.

**Gustavo Bertolino:** Ó, vamos lá. Aqui é liberação pós assinatura. Liberação pegou o boleto, avaliou e falou: "Não, tipo, tem que voltar lá porque o boleto tá vencido".

**Marcelo Rodrigues (Marcelinho):** Ah, entendi. Uhum.

**Gustavo Bertolino:** Aí essa tarefa do comercial, ela é ela vai ser aberta pro comercial ir lá e pegar o boleto atualizado o cliente.

**Marcelo Rodrigues (Marcelinho):** Ah, sim. Uhum. Isso.

**Gustavo Bertolino:** Aí deveria ser o a mesma tarefa que a gente tá discutindo aqui.

**Marcelo Rodrigues (Marcelinho):** Isso é a mesma. É. Isso é que hoje lá a gente já tá com outro nome, é isso, né? A gente já tá com nome genérico para essa tarefa hoje.

**Gustavo Bertolino:** Hoje sim, hoje é liberação e salos com e salos contact backoffice. Hoje tem a liberação. Liberação pendencia, vai pro comercial, que é usando essa mesma tarefa aqui, ó.

  
  

### **00:38:04**

  

**Marcelo Rodrigues (Marcelinho):** Entendi. É, se a gente decidir por esse caminho, sim. Aí o ideal seria renomear esse daí para lhe tratar o mesmo, né?

**Gustavo Bertolino:** Sim, já entrar com um nome adequado, né?

**Marcelo Rodrigues (Marcelinho):** É, se a gente sabe direcionadamente que é esse problema exclusivo, seria legal fazer o o nomeado adequado. Agora, não é um motivo genérico. Por exemplo, a análise de formalização retorno ao greyzone. Aí eu não tenho como saber o que que é o motivo, né?

**Gustavo Bertolino:** É que aqui não é formalização, né? É liberação, né? Então ele tá necessariamente lidando com boleta,

**Marcelo Rodrigues (Marcelinho):** Isso. Uhum.

**Gustavo Bertolino:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Isso não, mas eu falo na situação de tipo contato comercial porque teve alguma pendência lá que mandou GRON, entendeu? Aquele lá não tem como você saber o motivo, o orquestador não vai saber por qual tarefa que eu vou reabrir e tal, entendeu? Ele vai ter que reabrir o genérico de sales lá para ajudar.

**Gustavo Bertolino:** Não é?

  
  

### **00:38:57**

  

**Gustavo Bertolino:** Então, aí Entendo que aqui

**Marcelo Rodrigues (Marcelinho):** que aí vai ter uma nota lá. Quando ele vai mandar grezone, ele vai ter uma nota, certo?

**Gustavo Bertolino:** se houver algum outro motivo que não boleto paraa liberação abrir,

**Marcelo Rodrigues (Marcelinho):** Aliás, o reject ali, ó.

**Gustavo Bertolino:** aí faz mais sentido deixar mais genérico mesmo. Agora, se o motivo for sempre backofice, aí dá para deixar mais específico.

**Marcelo Rodrigues (Marcelinho):** É isso aí. É tipo, se o motivo é é só IQ, eu acho que vale dedicado. Se for mais, pode ser IQ, pode ser outra coisa, você deixa no genérico, porque aí você vai ter que analisar algum alguma fonte para saber o que que é a pendência.

**Gustavo Bertolino:** Beleza, eu posso verificar isso com o Renan também. E aqui é a mesma coisa, tá? Eh, é que aqui aqui não, aqui vai abrir em decorrência do do step de Q. Então aqui necessariamente seria uma tarefa mais específica mesmo de

**Marcelo Rodrigues (Marcelinho):** Isso de quê? Uhum.

**Gustavo Bertolino:** Q.

**Marcelo Rodrigues (Marcelinho):** Esse aí é só aquela formalization análisis ali.

  
  

### **00:39:59**

  

**Gustavo Bertolino:** Beleza, pessoal?

**Marcelo Rodrigues (Marcelinho):** Se ela tiver alguma treta ali dentro, por exemplo, que alguém pega ali, tem que ser o genérico, porque senão

**Gustavo Bertolino:** É aqui ela vai passar sempre abrir o IQ, a tarefa de IQ.

**Marcelo Rodrigues (Marcelinho):** não é o que eu falo aquela de baixo ali,

**Gustavo Bertolino:** tarefa não, um step.

**Marcelo Rodrigues (Marcelinho):** ó, formalization. É aquela mais para pro final ali.

**Gustavo Bertolino:** É, essa aqui ela vai continuar, ela nem vai passar mais pelo por esse loop aqui, né? porque ela já vai seguir direto para contrato.

**Marcelo Rodrigues (Marcelinho):** Isso. Isso. Mas, por exemplo, se essa formula existe analisar, ela manda um rejected ali para uma pendência e é internal. Ah, resolver internal, aí tem que abrir a genérica.

**Gustavo Bertolino:** Então, mas aqui vai abrir formalização, vai abrir eh análise de formalização manual, né? Não vai abrir.

**Marcelo Rodrigues (Marcelinho):** Isso aí é manual da rejected, entendeu? Com um penciamento interno. Se essa daí cai grezone, aí vai lá manualmente a formalização. Hum, tem alguma coisa, tem que voltar aqui, ó.

  
  

### **00:41:01**

  

**Marcelo Rodrigues (Marcelinho):** Preciso comercial. Quando você reabrir o comercial,

**Gustavo Bertolino:** Vai abrir comercial também.

**Marcelo Rodrigues (Marcelinho):** tem que abrir a genérica, entendeu?

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Então esse é o ponto que eu quis dizer de diferenciação. Não é que a gente vai matar essa tesque, não vai, porque ainda vai precisar dessa genérica nessas nesses tratamentos genéricos aí que tem.

**Gustavo Bertolino:** Verdade. Verdade. Você tem razão. Aqui dentro desse loop de formalização, formalização backoffice que pode voltar pro comercial aí que tem aqui tem que ser genérico mesmo, que é o que já tem implementado hoje,

**Marcelo Rodrigues (Marcelinho):** Isso aí,

**Gustavo Bertolino:** tá? Aí mais isso é mais um argumento para deixar isso aqui mais específico, ó.

**Marcelo Rodrigues (Marcelinho):** tá?

**Gustavo Bertolino:** Concordo? Beleza, pessoal. Então, vou eu vou checar esses pontos lá com o Renan, tá?

**Vinicius Rodrigues:** Eh, eh, desculpa, só um, só para mim você ter certeza que eu entendi. Eh, a gente quer, eu não entendi, eu não entendi que que é genérico nesse contexto aqui informalização.

  
  

### **00:41:57**

  

**Gustavo Bertolino:** Esse Louco. Esse loop de formalização, ele pode gerar a tarefa de backoffice formalização, certo?

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** Ele pode também gerar uma tarefa de de comercial caso o backof se pendie,

**Vinicius Rodrigues:** Não.

**Gustavo Bertolino:** não?

**Marcelo Rodrigues (Marcelinho):** Se ele mandar rejected,

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** né,

**Vinicius Rodrigues:** se ele mandar,

**Marcelo Rodrigues (Marcelinho):** internal com motivo interno.

**Vinicius Rodrigues:** então é porque o eh o da forma que tá hoje, eh, nesse nesse contexto pós-revisão, a gente não a gente não tem caminho para derivar para comercial.

**Gustavo Bertolino:** Ah, verdade.

**Vinicius Rodrigues:** Eh, a derivação para comercial é acontece na,

**Gustavo Bertolino:** É, é só na primeira vez, né?

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** na primeira vez.

**Marcelo Rodrigues (Marcelinho):** na primeira é boa.

**Gustavo Bertolino:** Verdade, verdade.

**Marcelo Rodrigues (Marcelinho):** Isso. Independente na na primeira vez você fez lá, ela vai cair pro genérico e não por quê?

**Gustavo Bertolino:** Sim,

**Vinicius Rodrigues:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** Entendeu?

**Gustavo Bertolino:** sim.

**Vinicius Rodrigues:** É isso aí.

**Marcelo Rodrigues (Marcelinho):** Porque assim, tem outras coisas, né, no IQ aí,

**Vinicius Rodrigues:** Aham.

  
  

### **00:42:53**

  

**Marcelo Rodrigues (Marcelinho):** inclusive,

**Gustavo Bertolino:** Mas a não nesse momento não,

**Marcelo Rodrigues (Marcelinho):** será que ele já resolve também e já passaria direto?

**Gustavo Bertolino:** porque ele não não abriu ainda o step de validação que

**Marcelo Rodrigues (Marcelinho):** Eu acho que só isso que vai ficar estranho, né? que ele vai tá falando no telefone com o cliente lá.

**Gustavo Bertolino:** não, mas são dois momentos separados,

**Marcelo Rodrigues (Marcelinho):** Aí ele desliga para ligar de novo.

**Gustavo Bertolino:** né? Ele tá falando com o cliente eh logo depois do de ter rodado a política de contrato a primeira vez, caiu lá para backoffice. Backoffice penciou, caiu pro comercial.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** Aí comercial resolveu lá o o que precisava resolver com o cliente. Aí backofice, a formalização backofice se aprovou, cai aqui pro paraa validação de quent

**Marcelo Rodrigues (Marcelinho):** Isso que aí abre de novo pro comercial, entendeu? Aí o comercial desliga o telefone e liga de novo.

**Vinicius Rodrigues:** Putz, é verdade, cara.

**Gustavo Bertolino:** é aí não sei muito. Tipo, eu entendo que vai ter que ter a atuação do comercial de novo, ele ligando de novo.

  
  

### **00:43:52**

  

**Gustavo Bertolino:** Qual que qual o problema? Tipo, desligar de novo.

**Marcelo Rodrigues (Marcelinho):** É estranho, né? Imagina. Pera aí, deixa eu falar um negócio para você. Ela tá ah, não, tá tudo certo. A gente entra em contato, como terminar aí um minuto depois. Ô, então, cara,

**Gustavo Bertolino:** Não,

**Marcelo Rodrigues (Marcelinho):** pedi o IK para você.

**Gustavo Bertolino:** aí o comercial também deve alinhado, tipo, ó, pessoal, ó, a primeira ligação dele, ó, ô, ô, cliente, eh, eu posso ligar de de novo para você,

**Marcelo Rodrigues (Marcelinho):** Não. Então, mas o,

**Gustavo Bertolino:** porque pode ter um IP aí.

**Marcelo Rodrigues (Marcelinho):** mas é o ponto que eu tava falando, ele já não sabe que tem que porque ele já rodou a política da análise lá. Tudo bem que pendenciou lá,

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** ele jogou Greyzone,

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** caiu pra mesa e ele pendou, certo? Caiu pra backofice e ele penciou, formalização, tendenciou. Mas nisso já tem a marcação de que lá,

  
  

### **00:44:29**

  

**Vinicius Rodrigues:** Isso

**Marcelo Rodrigues (Marcelinho):** porque eu entendi que a política de contrato já rodou,

**Gustavo Bertolino:** Não, a gente não tem,

**Marcelo Rodrigues (Marcelinho):** não foi?

**Gustavo Bertolino:** a gente não tem a marcação porque ele não, ele não,

**Vinicius Rodrigues:** não, a gente já tem porque a marca é.

**Gustavo Bertolino:** não, a gente já tem, já tem,

**Vinicius Rodrigues:** Aham.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** mas não não chegou no step que vai verificar essa marcação ainda. Ja.

**Vinicius Rodrigues:** Mas aqui, ó, olha a sacada. Eh, para resolver isso é só a gente, é porque hoje a gente só manda para comercial se tiver se tiver como é que é? A gente manda hoje a gente manda para comercial. M. Ah,

**Marcelo Rodrigues (Marcelinho):** Se não tiver o documento de quê?

**Vinicius Rodrigues:** não, a gente manda para comercial se o time de formalização pendenciar, não é isso que acontece hoje?

**Marcelo Rodrigues (Marcelinho):** Isso, isso.

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** Então, eh, a gente pode fazer um pouco diferente. Eh, não vai ser só necessariamente se formalização penciar, mas se também a gente identificar que tem Q.

  
  

### **00:45:18**

  

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** essas du esses dois motivos, esses são os dois motivos que leva a gente a derivar pro consultor comercial.

**Marcelo Rodrigues (Marcelinho):** Verdade. Porque aí fica o bulo, entendeu? Aí ele, só que assim, tem que passar para análise lá. Se ele aprovou, tem que abre também pro coiso que nem lá. Só que a gente vai ter que fazer alguma coisa. De repente, talvez o mais fácil seja, deixa o genérico mesmo que nem você propôs e só coloca o motivo, sei lá, a gente cadastra uma nota lá falando, só cadastra uma nota falando, olha, eh, e que identificado, sabe? que na hora que ele olhar vai ser a mesma coisa,

**Gustavo Bertolino:** Ah, então, então não vejo o motivo,

**Marcelo Rodrigues (Marcelinho):** apesar do

**Gustavo Bertolino:** então não vejo o motivo de abrir aqui isso aqui após a o step de validação e Q, se a gente quer antecipar ainda

**Marcelo Rodrigues (Marcelinho):** Então é é que assim, que que você vai olhar external que ó, você fez análise de backofice, certo?

  
  

### **00:46:16**

  

**Marcelo Rodrigues (Marcelinho):** Acho que vai ter que mudar um pouquinho ali o o fluxo. Você fez análise de backoffice hoje, eh, pendenciou. Se pendenciou, ao invés de você já mandar o contato comercial, que ele faz hoje, ah, já manda pro comercial, não, pera aí. Roda também análise de quê? Para eu já você estressar tudo o skip validation. E aí ele, bom, se bem que ele já vai fazer a marcação, né? Não precisa do skip.

**Gustavo Bertolino:** Mais

**Marcelo Rodrigues (Marcelinho):** É, é verdade. Esse aí é só se for aprovado.

**Vinicius Rodrigues:** Isso. Всё.

**Marcelo Rodrigues (Marcelinho):** Só se for aprovado você roda o o ik skip para ver se ele vai para lá. Então pendenciou, já vai tá a marcação lá. O já vai resolver, já vai est a marcação de Q e o comercial já vai ter que fazer a parada. Não, aprovei direto, sem pendenciar pro comercial. Aí sim ele vai olhar se tem o IQ. Se tem o IQ, eu vou também pendenciar pro comercial.

  
  

### **00:47:13**

  

**Marcelo Rodrigues (Marcelinho):** Então, realmente pode ser o mesmo fluxo com a tesque genérica. A única coisa que eu acho que vai ser mais fácil é a gente colocar assim no notas, porque é como formalização faria, né? Formalização não coloca no notas e pendencia como interno e aí fica no notas falando porque que penciou. Então o comercial já tá olhando no notas. Quando ele abre, ele tá olhando notas para saber o que rolou. Se a gente automaticamente gravar aqui, olha, foi por causa do IQ. Então, o IQ a validation automatic, por exemplo, quando você manda lá, ele manda ele gravar também uma nota lá na lap. Ele faz a validação e ele grava uma nota na lap, por exemplo. Aí ele com essa nota na lap,

**Gustavo Bertolino:** Aí,

**Marcelo Rodrigues (Marcelinho):** quando cair pro comercial,

**Gustavo Bertolino:** aí comercial vai fazer No.

**Marcelo Rodrigues (Marcelinho):** ele vai abrir, vai ver. Yeah.

**Gustavo Bertolino:** Já vai pegar o boleto nesse momento.

**Marcelo Rodrigues (Marcelinho):** Isso, ele vai fazer igual ele faria comenciamento.

  
  

### **00:48:05**

  

**Marcelo Rodrigues (Marcelinho):** É como se formalização tivesse pendenciado, entendeu?

**Gustavo Bertolino:** Não entendi. Formalização pencier vai pro comercial. comercial diante do fato de que tem que ele já pega o boleto do cliente nessa mesma nessa

**Marcelo Rodrigues (Marcelinho):** Deveria, deveria ser tudo junto. Ele deveria resolver tudo já, né? Assim, são os dois dois pontos, né? Pendenciou ou não penciou. seciou e caiu para lá, ele tem que resolver tudo do cliente. Não faz sentido ele fazer metade só e deixa para depois. Não faz sentido. Agora não tendenciou, ele passou direto,

**Gustavo Bertolino:** O sea,

**Marcelo Rodrigues (Marcelinho):** nem passou pelo comercial, nem por fornalização, veio tudo automático. Quando ele bater aqui, ele vai ter que pendenciar porque tem que então ele vai ter que obrigar o comercial atuar também, entendeu? Então pro comercial ele não sabe se foi porque pendenciou no backoffice ou se foi por causa do penciamento automático de qu, entendeu? vai cair uma tarefa para ele ali e aí ele olha na nota lá e vai falando: "Olha, tem que resolver que aí ele vai lá e resolve que aí inclusive eu não sei se essa marcação deveria estar direto na na análise de formalização, né,

  
  

### **00:49:05**

  

**Gustavo Bertolino:** aqui.

**Marcelo Rodrigues (Marcelinho):** que é onde sai o indicativo de Q, né?

**Gustavo Bertolino:** Não, mas hoje já tem eh o o analista, ele consegue atuar justamente nessa marcação

**Marcelo Rodrigues (Marcelinho):** Ele já ele já aparece a marcação lá na que isso que eu não lembro,

**Gustavo Bertolino:** na aba da tarefa dele,

**Marcelo Rodrigues (Marcelinho):** né? A então é,

**Gustavo Bertolino:** na aba de garantia.

**Marcelo Rodrigues (Marcelinho):** então se já aparece lá é um item de checklist do comercial só então, né?

**Vinicius Rodrigues:** Mhm.

**Marcelo Rodrigues (Marcelinho):** Viu se tem quils não sei o quê.

**Gustavo Bertolino:** Mas eu queria entender aqui nesse fluxo. Então, para esses casos, a gente, dado que ele já conseguiu pegar o IQ e já conseguiu gerar tarefa pro comercial, pro comercial pegar o boleto, antes de de chegar nessa etapa aqui, a gente daria um skip para isso, para esse para esse cenário?

**Marcelo Rodrigues (Marcelinho):** Se ele já foi pendenciado, sim, né?

**Gustavo Bertolino:** Como que eu vou fazer esse skip? Como que eu vou fazer o que? Quem que tem que fazer esse esse skip?

  
  

### **00:50:03**

  

**Marcelo Rodrigues (Marcelinho):** Não. Então o orquestrador nem chama o skip. O o orquestrador só chama skip. Se não passou pelo comercial,

**Vinicius Rodrigues:** Santo.

**Marcelo Rodrigues (Marcelinho):** acho que esse é o ponto, né? Acho que vale alinhar a solução, tá? Vale revisar com o pessoal lá, mas não vai fazer sentido ele liga, desliga o telefone e liga de novo. Não vai fazer sentido. Acho que tem que resolver uma atacada só. Então, se teveciamento, ele já resolve na parada do pendenciamento, que ele foi ver outras coisas, ele já também resolve que agora não, não foi, foi direto, só precisa eh essa questão do IQ. Aí ele vai, ele vai como se fosse pendenciar, né? Não vai pendenciar, ele vai abrir a tesque direto aí para para atuar.

**Gustavo Bertolino:** é que se tivesse loop, né, de backoffice comercial com o IQ já cairia direto paraa revisão, né, porque já pegou o boleto, certo?

**Marcelo Rodrigues (Marcelinho):** Isso a gente assume que se se teve um contato com com cois Depois eu já tenho um boleto com comercial.

  
  

### **00:51:01**

  

**Marcelo Rodrigues (Marcelinho):** Se já teve um contato com comercial, eu assumo que tem um boleto. Eu acho que é isso que a gente precisa entender lá. Faz sentido isso? que a gente evita liga e desliga com o telefone com o usuário que não faz sentido. M.

**Gustavo Bertolino:** Eh,

**Vinicius Rodrigues:** Só que aí tem um problem eh um detalhe eh mas

**Gustavo Bertolino:** eu não sei se eu não sei se eu acho que muda muito a solução,

**Vinicius Rodrigues:** é é é porque olha eh tem um detalhe aqui,

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** né, que é que é o seguinte, hoje o guard raios paraa atuação do do comercial é o time de formalização. Então ele cai pro comercial, comercial faz o que tem que fazer, volta pra formalização e formalização entende se se tá OK ou se deve pendenciar novamente pro comercial. O que o que aconteceria nesse cenário é formalização, ele sabe o que tem que então eles iam eles iam precisar agora também verificar se esse se o consultor comercial já tratou o boleto com o cliente.

  
  

### **00:51:54**

  

**Vinicius Rodrigues:** Pô, tá tratado. Então então garantidamente o a como a gente eh se confia no na analista, garantidamente eu sabia que tinha um IQ e eu sei que o que o que o que o consultor comercial tratou isso com o cliente. Aí, eh, a gente poderia derivar pra tela de revisão, mas é complicado.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Eu eu eu

**Gustavo Bertolino:** mas como que é como que o como que o orquestrador vai saber tipo dessa informação de que pela tarefa eles ele conseguiu resolver o IQ já.

**Vinicius Rodrigues:** não o o alcançador não precisa saber,

**Gustavo Bertolino:** Sim.

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** Não.

**Vinicius Rodrigues:** O alcançador precisa saber se teve contato comercial.

**Gustavo Bertolino:** Tá. Mas tendo tendo tendo contato comercial,

**Marcelo Rodrigues (Marcelinho):** Exatamente.

**Vinicius Rodrigues:** E eu aí

**Gustavo Bertolino:** é garantido que ele tratou o IQ.

**Vinicius Rodrigues:** aí que tá, né? Esse é o ponto.

**Marcelo Rodrigues (Marcelinho):** O processo.

**Vinicius Rodrigues:** A gente a gente tá confiando eh na no análise de formalização, no analista de formalização que tá com o guard reios desse fluxo.

**Gustavo Bertolino:** Então acho que isso é frágil.

  
  

### **00:52:52**

  

**Marcelo Rodrigues (Marcelinho):** Mas mas é a mesma coisa.

**Gustavo Bertolino:** Por que não step de

**Marcelo Rodrigues (Marcelinho):** Mas quem garante que ele pegou mesmo e que com aquela tarefa ali que tá solta? É a mesma coisa.

**Vinicius Rodrigues:** Eh, não tem garantia.

**Marcelo Rodrigues (Marcelinho):** Uma tarefa solta do comercial. Ele fez ou não? Ele completou lá, mas quem disse que ele fez? A mesma coisa. O compit step também não garante que o consultor fez.

**Gustavo Bertolino:** aqui a gente já sabe que tem que passou pela pelo step de validação IQ, né? Então, nesse momento, a gente sabe que ele tem que fazer essa esse tipo de procedimento, né?

**Marcelo Rodrigues (Marcelinho):** Então, mas quem garante que ele fez também?

**Gustavo Bertolino:** Não garantim, mas pelo menos a gente tem um rastreio melhor. Agora lá antes a gente não tem a essa essa esse rastreio

**Marcelo Rodrigues (Marcelinho):** Não depende.

**Gustavo Bertolino:** tão tão bom, tão tão adequado.

**Marcelo Rodrigues (Marcelinho):** É que eu acho que assim,

**Gustavo Bertolino:** Ah.

**Marcelo Rodrigues (Marcelinho):** a questão não é nem questão de rastreio, eu acho que assim, é definição do processo, entendeu?

  
  

### **00:53:35**

  

**Marcelo Rodrigues (Marcelinho):** Qual que é a dor que a gente levantou aqui? A dor é pro comercial não faz o menor sentido eu tá falando com o cliente, eu desligar e tentar em contato com ele de novo. Isso vai gerar um atrito com o cliente e até para ele do comercial. Isso é ruim, certo? concorda esse ponto desligo e ligo de novo. Não é ruim.

**Gustavo Bertolino:** Ah, não necessariamente,

**Marcelo Rodrigues (Marcelinho):** Eu posso nem encontrar o cliente depois.

**Gustavo Bertolino:** mas tudo bem. assumindo a premissa de que é ruim, eh, Ele vai ter que ligar duas vezes e aí, tipo, isso vai honerar a operação.

**Marcelo Rodrigues (Marcelinho):** Isso por que que ele não resolve tudo?

**Gustavo Bertolino:** Beleza?

**Marcelo Rodrigues (Marcelinho):** O que eu lembro do consultor é que eles sempre falam: "É isso: "Já quero resolver tudo pro cliente para ele já fechar". Porque assim, qual que é a proposta da parte de negociação? Cara, só é garantido quando o cliente fecha. Então, vamos resolver parada toda o quanto antes para ele não ir lá e cair na lábia do concorrente.

  
  

### **00:54:23**

  

**Marcelo Rodrigues (Marcelinho):** Cara, isso é pit de consultoria. consultor vai que fazer tudo já para finalizar, empurrar e fechar o lead bonitinho, entendeu? Então tudo que ele já puder fazer, ele vai resolver, ele já quer resolver, quer antecipar. Então é por isso que a gente fala desse fluxo. Eu acho que vale só a gente voltar lá e revisar esse ponto, porque acho que o pessoal não percebeu esse detalhe que a gente vai ter que desligar, ligar de novo. E isso é ruim, cara. Perda de leíd ali é é uma curva de rio, cara. E se você não consegue falar com o cliente depois na segunda tentativa, já era, você perdeu o cliente. Tipo, ah, ele entrou no metrô lá porque ele tá indo trabalhar, que ele tem pouco tempo. Já era, cara. Aí ele só vai conseguir ver no dia seguinte. Se ele ver, aí ele abre o anúncio do concorrente, já foi embora, entendeu? É mais por esse, é mais por assim, pensando do ponto de vista comercial da coisa.

  
  

### **00:55:12**

  

**Marcelo Rodrigues (Marcelinho):** A gente tem que fechar o mais rápido possível para ele fechar com a gente.

**Gustavo Bertolino:** Mas então o fluxo que existe hoje, ele seria o fluxo que existe de formalização, formalização backoffice e comercial, ele deveria, na verdade ser isso aqui, ó. Se eu tenho análise de formalização que abre pro backup se o backup se pencia, deveria cair para uma validação de Q e ele condicionar a abertura do

**Marcelo Rodrigues (Marcelinho):** Não,

**Gustavo Bertolino:** do da tarefa do comercial pro comercial já não.

**Marcelo Rodrigues (Marcelinho):** não, porque ele já abriu. Ele já não abriu. Se ele pendar, ele já não abriu.

**Gustavo Bertolino:** Aí a gente tira tira esse fluxo de abrir antes do do step de validação de

**Marcelo Rodrigues (Marcelinho):** Mas, mas não precisa do step de validação.

**Gustavo Bertolino:** quê?

**Marcelo Rodrigues (Marcelinho):** O ponto é o seguinte, eu já sei que ele tem Q, certo? Então, eu já sei que ele tem QQ, eu tenho que coletar o coiso. A gente já sabe isso no processo, certo? Se tem Q, obrigatoriamente tem que coletar o boleto, certo?

  
  

### **00:56:01**

  

**Marcelo Rodrigues (Marcelinho):** Não tem escapatório, vou ter que coletar o boleto. Aí o que acontece? Chegou ali e eu já pendiei, eu tive uma comercial, o comercial vai olhar que que eu preciso fazer, eu preciso fazer A, B, C, D, eu já resolvo tudo. E boleto, ô, me passa aí o boleto também e tal, ele já resolveu, entendeu? Não precisa abrir uma outra para ver se skip. Aí você nem roda o skip,

**Gustavo Bertolino:** Então,

**Marcelo Rodrigues (Marcelinho):** porque a gente já assume que a tarefa comercial já atendeu.

**Gustavo Bertolino:** então não, então Então não faz sentido ter isso aqui, ó.

**Marcelo Rodrigues (Marcelinho):** Então faz sentido ter isso se não passou pelo comercial, porque lembra que pode aprovar direto e ir embora lá pra frente. Se aprovou e não passou pelo comercial, putz, eu preciso ligar lá para ele para pedir, entendeu? Então esse IF e Q estaria só num caso que passou batido sem atendimento comercial.

**Gustavo Bertolino:** É uma redundância, é um guard rails, né?

**Marcelo Rodrigues (Marcelinho):** É um guardi exatamente pro pro fluxo automático.

  
  

### **00:56:47**

  

**Marcelo Rodrigues (Marcelinho):** Opa, ele abre. Então ele fica só localizado naquele ponto ali. Acho que é um ótimo ponto. Não tinha percebido esse ponto do V.

**Vinicius Rodrigues:** M. É, Gustavo,

**Marcelo Rodrigues (Marcelinho):** É complexo,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** né? Toda vez que olha,

**Gustavo Bertolino:** quando a gente acha que tem a solução,

**Marcelo Rodrigues (Marcelinho):** tá, tá tudo tamanho,

**Gustavo Bertolino:** a gente a gente sai com mais problema,

**Marcelo Rodrigues (Marcelinho):** tá certinho.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** olha só, a a solução de ter dois contatos comerciais, ela é mais fácil de implementar,

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** porque pro organizador isso é muito simples, é bonitinha, uma caixinha depois a outra. Só que na prática acho que a gente tem que focar muito no que é real, né? Tipo, a gente quer minimizar o número de vezes de de interrupções que o consultor faz com o cliente. Então, se ali ele já consegue tratar todos esses problemas de uma única vez, eh, seria já seria o ideal, né? o tradeof que qualquerador vai ter que, pô, aprender lidar com esse com essa situação mais complexa.

  
  

### **00:57:42**

  

**Marcelo Rodrigues (Marcelinho):** É, o que também não é complexo no ponto de vista de código, né? Mas o o fato é assim, o que a gente tem que validar de premissa. Então, olha, dá pra gente condensar tudo naquela tarefa de de consultoria quando já tem o pendenciamento, ele já consegue resolver tudo, todas as pendências pontuadas e mais a questão do IQ. E faz sentido ter isso ou não? Tudo bem, a gente liga e desliga o telefone. Acho que é isso para validar lá e aí a gente escolhe se vai por esse ou pro outro,

**Vinicius Rodrigues:** Ah, ah, eh,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** aí só tem um detalhe, um um ponto de atenção aqui, né? Eh, o contrato comercial que que aconteceu por causa de um penciamento de um analista, vai ter o analista mais tarde para poder validar que ele seu boleto. Pro outro caso que é o que é o que é o que é o fall, né, que é quando ele foi aprovado em tudo, mas a gente identificou que tem que não tem analista na jogada, é só o consultor trabalhando, anexando o boleto e mandando pra frente.

  
  

### **00:58:34**

  

**Vinicius Rodrigues:** Então vai ter que diferenciar e na hora de falar isso pro pessoal, né, que nem sempre vai ter analista por trás a a fazendo essa análise.

**Marcelo Rodrigues (Marcelinho):** Is É,

**Vinicius Rodrigues:** só no só no caso em que ele foi acionado, né,

**Marcelo Rodrigues (Marcelinho):** mas aí não tem tanto,

**Vinicius Rodrigues:** para resolver outras pendências.

**Marcelo Rodrigues (Marcelinho):** mas aí não tem tanto problema porque ele vai avançar se ele não subir esse negócio do Quando ele chegar lá na frente vai tomar toco. Aí vai cair na cabeça do consultor, porque você não fez o trabalho ali do coiso, entendeu?

**Vinicius Rodrigues:** Vai cair em outra analista, só que agora lá mais na frente liberação, né?

**Marcelo Rodrigues (Marcelinho):** Isso lá em liberação lá na BSP.

**Vinicius Rodrigues:** O que muda é isso.

**Marcelo Rodrigues (Marcelinho):** Aí ferrou.

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** A gente vai ter que marretar aqui e tal.

**Vinicius Rodrigues:** antes, antes mesmo. É o o time de liber, o time de liberação é de formalização antes de

**Marcelo Rodrigues (Marcelinho):** Isso é,

**Vinicius Rodrigues:** para

**Marcelo Rodrigues (Marcelinho):** mas já é o assin, já é o contrato, pagamento de contrato, né?

  
  

### **00:59:16**

  

**Marcelo Rodrigues (Marcelinho):** Aquele insuance.

**Gustavo Bertolino:** É, aqui já vai ter rolado a assinatura, né?

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** Aí vai bater lá na o vai abrir a tarefa de liberação.

**Marcelo Rodrigues (Marcelinho):** ele já mandou insurance.

**Gustavo Bertolino:** Liberação vai ver. Poxa, mas cadê esse tal do boleto aqui, né?

**Vinicius Rodrigues:** aí a liberação ainda em alto, não a liberação BSP.

**Gustavo Bertolino:** Isso, isso.

**Vinicius Rodrigues:** a liberação,

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** o liber o o mais tarde que tem a gente manda para eh vai paraa BSP depois do Inchuens, que é depois que trata que depois que trata liberação do nosso lado,

**Gustavo Bertolino:** Isso. Quando vai para desembolso,

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** antes do in tem outro.

**Gustavo Bertolino:** aí vai para pro time lá de de BSP.

**Marcelo Rodrigues (Marcelinho):** Então, mas tem esse esse passo,

**Vinicius Rodrigues:** Oi,

**Marcelo Rodrigues (Marcelinho):** né? Eu não lembrava.

**Vinicius Rodrigues:** tem todos esses passos.

**Gustavo Bertolino:** Que que que passo, Marcelinho? Fácil de pessoal lá de Lance e em Show se verificar a questão

**Marcelo Rodrigues (Marcelinho):** antes do enance.

  
  

### **01:00:00**

  

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** do

**Marcelo Rodrigues (Marcelinho):** o release backofice, é verdade. Sim,

**Vinicius Rodrigues:** Isso ainda é do nosso lado.

**Marcelo Rodrigues (Marcelinho):** né? Reles backof.

**Vinicius Rodrigues:** Mas depois tem outro pessoal de formalização que é formalização BSP,

**Marcelo Rodrigues (Marcelinho):** Sim,

**Vinicius Rodrigues:** né? Que é eles vão pegar, vão pegar esse boleto para pagar,

**Gustavo Bertolino:** Isso que vai isso

**Marcelo Rodrigues (Marcelinho):** mas esse é lá dentro do inance.

**Vinicius Rodrigues:** né? Isso. Depois de enchuas.

**Marcelo Rodrigues (Marcelinho):** Esse é dentro do inance. Isso,

**Vinicius Rodrigues:** Isso é perfeito.

**Gustavo Bertolino:** é é nesse processo aqui de desembolso, tá?

**Marcelo Rodrigues (Marcelinho):** isso,

**Gustavo Bertolino:** Tá tudo tá tudo nesse nesse mesmo guarda-chuva.

**Marcelo Rodrigues (Marcelinho):** isso. Ah, mas de boa. O formalization release e backofice ainda pode pegar, então vai ter uma análisa, uma análise ali, né? Ele pode rejeitar inclusive,

**Gustavo Bertolino:** Não,

**Vinicius Rodrigues:** Vai pegar.

**Gustavo Bertolino:** ele ele vai pegar,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** né? Porque ele vai ver que não tem boleto,

  
  

### **01:00:31**

  

**Marcelo Rodrigues (Marcelinho):** É isso.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** Exato. Então tem uma validação no final,

**Vinicius Rodrigues:** todos os todos os casos passam por eles,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** né? Não tem

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** Todos os casos tem o tem eles como goleiro ali.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** Por quê?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** Porque inclusive o step vai tá aqui também. Ele vai permanecer aqui o step de validação de Q. Então o fluxo vai parar e vai verificar.

**Marcelo Rodrigues (Marcelinho):** Isso é seria seria um

**Gustavo Bertolino:** Ah, tem Q. Então, abre a tarefa ali de liberação. Então,

**Marcelo Rodrigues (Marcelinho):** benefício ali a mais, né? Ele validar também, mas não é necessário também é opcional, né?

**Gustavo Bertolino:** de validar o quê?

**Marcelo Rodrigues (Marcelinho):** ele validar o beofice validar isso, porque depois lá mais para frente ele vai acabar validando os dois, seja automático ou seja pendado. Então no pendenciado quando tem aquela voltinha que backofice depois reanalisa o lead, ele não precisa necessariamente olhar o IQ também.

  
  

### **01:01:15**

  

**Marcelo Rodrigues (Marcelinho):** Isso aí é uma decisão deles, né? Se vocês quiserem garantir para não ter problema depois, vocês garantem. Aí já reduz um pouco a questão de probabilidade de avançar na esteira, né? Mas vai ter outra conversa lá agora lá. Bora para outro daqui a pouquinho. M.

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** Beleza, pessoal.

**Vinicius Rodrigues:** M.

**Gustavo Bertolino:** Valeu.

**Mateus Alcova:** Ô Gu,

**Gustavo Bertolino:** E vou atrás dos pontos aí que ficaram pendentes.

**Mateus Alcova:** ô, ô, Gu, eh, sobre esses mermides que você criou aí, cara, bem legal. Você conseguiria colocar num confluício quando fechar a tarefa em si daí como doc daí pra gente?

**Gustavo Bertolino:** Coloco coloco lá na tarefa que eu criei, cara, de spike, mas tem o link ali também no canal que eu mandei.

**Mateus Alcova:** Não, eu digo mais pro futuro mesmo, paraa consulta de como que ficou. eh todo esse processo, sabe?

**Gustavo Bertolino:** Ah, sim. Eu vou eu vou atualizar a documentação lá e deixar tudo centralizado no card, tá? Ô, ô, Mat,

**Mateus Alcova:** Ah, fechou.

**Gustavo Bertolino:** beleza, fechou. Bom, muito obrigado, pessoal. Valeu aí mesmo pela pelos pontos.

**Vinicius Rodrigues:** Valeu, até daqui a pouquinho.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Vinicius Rodrigues:** Ciao.

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Vinicius Rodrigues:** Ciao.

  
  

### **A transcrição foi encerrada após 01:02:27**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr