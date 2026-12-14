# **ð Observações**  

 dez. 1, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEyMDFUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?usp=drive_web&tab=t.ir0wj5dnfpqq) 

  
  

### **Resumo**

Revisão de entregas, discussões técnicas e alinhamento de prazos  
  
**Validação de Renda e Releases**  
Atualização sobre validação de renda e resolução de problemas de pacotes no backoffice.  
  
**Demandas Técnicas e Ferramentas**  
Debate sobre esgotamento de tokens da Antropic e priorização de testes automatizados.  
  
**Decisão Comercial e Prazos**  
Equipe decidiu agendar conversa com o time comercial para validar impacto operacional.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Reestruturação do fluxo de ofertas após alteração de renda** A reestruturação do fluxo para cancelar a escolha de oferta e exigir nova validação mediante alteração de renda foi debatida, ficando pendente de alinhamento com o time comercial.
  - **Mecanismo de retentativa para emissão de steps** A adoção de retentativas e o tratamento específico para erros de renda idêntica na emissão de steps exigem análise adicional de trade-offs e foram postergados.

  

## **Alinhada**

  - **Exigência de análise manual para leads sem número** Ficou estabelecido que leads que chegarem sem número de residência perderão a isenção automática e passarão por análise manual.
  - **Isolamento da tratativa de falhas em PR dedicado** O grupo alinhou que o tratamento de falhas de emissão de steps e resiliência será desenvolvido em uma frente e PR separados para não atrasar a entrega atual.

  
  

### **Próximas etapas**

  - \[Vinicius Rodrigues\] Corrigir Releases: Corrigir o mecanismo de envio de pacotes do backoffice para o JFrog para permitir a continuidade das releases.
  - \[Vinicius Rodrigues\] Enviar Proposta: Enviar a proposta de alteração do mecanismo de renda referenciada para o time de ENR realizar a avaliação.
  - \[Mariana Munari\] Abrir PR: Abrir o PR do BFF para realizar a execução dos testes em ambiente de staging.
  - \[Marcelo Rodrigues (Marcelinho)\] Compilar Solução: Compilar e validar a solução de preparação para destravar partes complexas junto ao restante da equipe.
  - \[O grupo\] Revisar PRs: Revisar os PRs do orquestrador e do backoffice para apoiar os colegas.
  - \[Ronaldo Dias\] Cobrar Suporte: Cobrar o suporte responsável sobre os problemas recorrentes com os tokens do Cloud.
  - \[Marcelo Rodrigues (Marcelinho)\] Propor Coaching: Propor um formato de coaching técnico prático para o time do Harness visando o compartilhamento de boas práticas.
  - \[Renan Santos\] Implementar Trava: Implementar uma trava na etapa de validação para leads que não contenham o número de residência preenchido.
  - \[Mateus Alcova\] Finalizar PR e Garantidor: Finalizar a pendência atual e realizar o merge. Retomar o trabalho no tema Garantidor.
  - \[Renan Santos\] Distribuir tarefas: Identificar qual membro da equipe estará livre primeiro para assumir o tema dos números. Delegar a atividade assim que houver disponibilidade.
  - \[Gustavo Bertolino\] Finalizar PR Orquestrador: Concluir as análises dos apontamentos do arquivo de testes e finalizar a solicitação de pull request do orquestrador.
  - \[Marcelo Rodrigues (Marcelinho)\] Agendar reunião: Agendar uma reunião de 30 minutos com o time comercial para apresentar e alinhar as mudanças no fluxo de renda.
  - \[O grupo\] Revisar Pull Request: Realizar a revisão do código enviado por Gustavo Bertolino referente à atualização de renda e steps.
  - \[Gustavo Bertolino\] Implementar resiliência: Desenvolver uma estratégia de tratamento de erros e retentativas para a emissão de steps e atualização de renda em uma nova frente de trabalho.

  
  

### **Detalhes**

**Atualização sobre a Validação de Renda**: Mateus Alcova relatou que finalizou o \*merge\* da validação de renda confirmada e do \*income skip validation\* na \*step\* de análise de renda, monitorando quatro clientes através do DataDOG. O participante indicou que trará as alterações para o comprovante de renda automático e iniciará testes antes de pegar a próxima tarefa ([00:00:39](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.x84t54z6v5jw)).

-----

**Problemas de Release no Cryptos Lab**: Vinicius Rodrigues comentou sobre a alteração no \*proposal\* para referenciar a renda na LAP no backoffice, mas relatou que o backoffice enfrenta problemas em que pacotes não são liberados para o JFrog devido a um \*bump\* automático no Cryptos Lab ([00:04:26](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.l1x40r3kmhqh)). Marcelo Rodrigues esclareceu que o artefato não é promovido para o repositório de dependências, exigindo correção para viabilizar as alterações estruturais centralizadas do \*build\* ([00:05:39](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.7cenetb2gm6q)).

-----

**End Point de Troca de Placa e Revisões de Código**: Mariana Munari finalizou o \*end point\* de gravação da troca de placa com aprovação de Vinicius Rodrigues, planejando abrir o PR do BFF para testes em \*stage\* com evidências. Houve debate sobre a necessidade de aprovação da liderança em PRs ([00:06:43](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.uhz44bvp3sev)), com Marcelo Rodrigues esclarecendo que a aprovação por duas pessoas do contexto é suficiente e que a liderança atua apenas para destravar emergências, enquanto Gustavo Bertolino mencionou que Aurélio atuou para flexibilizar as permissões e os grupos de revisores ([00:07:48](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.gc7lq8wahvvn)).

-----

**Avanços no Backoffice e Ajustes de Nomenclatura**: Marcelo Rodrigues informou que avançou com a preparação para destravar soluções, ajustando detalhes no \*grid\*, avaliando nomenclaturas entre \*analyses ID\* e \*decision analysis ID\*, além de apoiar o time de factory nas atualizações de \*escalation\* e esclarecer dúvidas do time de ENR ([00:09:23](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.blnm3d575khk)).

-----

**PRs do Orquestrador e Testes Automatizados**: Gustavo Bertolino informou que os PRs do orquestrador e backoffice estão em \*code review\*, utilizando o \*product dashboard\* para testar cenários. Marcelo Rodrigues sugeriu priorizar os relatórios de \*pressure test\* gerados localmente apontando para \*stage\*, destacando que o CI obriga a inclusão de \*pressure tests\* em alterações de \*workflow\* para evitar que o código fique desatualizado ([00:10:24](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.2z7ayvs6wygf)).

-----

**Automação de Code Reviews**: Marcelo Rodrigues e Gustavo Bertolino discutiram a criação de revisões de código mais automatizadas nos repositórios para incorporar diretrizes fixas e evitar a inserção indevida de regras de negócio, o que deve acelerar o processo de aprovação ([00:13:28](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.4hxbs83buv72)).

-----

**Esgotamento de Tokens da Antropic com o Harness**: Ronaldo Dias, Vinicius Rodrigues e Gustavo Bertolino discutiram o esgotamento rápido e abrupto dos tokens da Antropic no uso do Harness, um problema recorrente entre vários desenvolvedores. Ronaldo Dias assumiu o encargo de sondar o incidente com a equipe responsável, enquanto Gustavo Bertolino mencionou utilizar o GitHub Copilot como plano B ([00:14:19](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.wrr0zgrdmip8)) ([00:19:27](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.d00gkyp23osz)), e a equipe avaliou a necessidade de mecanismos de \*fallback\* para provedores mais econômicos ou ajustes nos planos da empresa ([00:16:46](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.fsawkcyfmkj9)) ([00:19:27](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.d00gkyp23osz)).

-----

**Propostas de Alinhamento Prático com o Time do Harness**: Marcelo Rodrigues propôs alterar o formato das reuniões com o time do Harness para um modelo mais prático e de \*coaching\* (\*pairing\* com tarefas reais) em vez de apresentações genéricas, visando destravar o uso das ferramentas ([00:19:27](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.d00gkyp23osz)). Renan Santos apontou que há uma agenda programada para o dia seguinte abordando melhorias ponta a ponta ([00:22:29](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.wgpl0r1nl7ku)), e Ronaldo Dias sugeriu levar a sugestão de formato guiado para o fórum ([00:23:11](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.93yagiy2zuzl)).

-----

**Priorização de Entregas e Transição para o Garantidor**: Tatiana Nogueira participou da reunião para alinhar prazos, indicando que o plano é concluir a edição de dados na semana, exceto pela identificação de placa que a operação executará manualmente enquanto a solução definitiva é construída ([00:23:55](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.8k8aika4h9bw)). Tatiana Nogueira, Renan Santos e Ronaldo Dias concordaram que, caso restem pendências na edição de dados, a equipe deve priorizar o garantidor para fechar as entregas do ano, visto que a conversão do perfil de ouro não isentos está equiparada à nova arquitetura ([00:24:35](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.1ofi3m9iykv7)).

-----

**Tratativa de Leads B2B e Ausência de Números de Residência**: Ronaldo Dias e Renan Santos destacaram um problema prioritário com \*leads\* oriundos de \*lead forms\* que chegam sem o número do endereço, bloqueando a continuidade no B2B ([00:26:23](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.sbr8ijv2nweu)). Renan Santos informou que \*leads\* menores chegam sem dados completos (como no caso de Vivo Empresas) ([00:27:37](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.h0dyqmlgwqiu)), e Vinicius Rodrigues propôs criar uma trava para que, na ausência do número, o \*lead\* não seja considerado isento, passando obrigatoriamente pela análise manual de residência. Tatiana Nogueira e Renan Santos concordaram em adotar essa trava manual por ser mais simples do que exigir ajustes imediatos dos parceiros ou modificar componentes complexos para o cliente final ([00:28:25](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.qc1jeu6sepr6)).

-----

**Realocação de Tarefas entre os Desenvolvedores**: Renan Santos organizou a distribuição de tarefas, orientando Mateus Alcova a finalizar o fluxo do Cryptos Lab para em seguida retomar o desenvolvimento do garantidor ([00:32:54](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.t9z6qu8rtx8c)) ([00:37:41](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.edhwuf8oitks)). Renan Santos e Gustavo Bertolino debateram o uso obrigatório do Harness para alterações simples de código, com Renan Santos optando por ignorar falhas do Harness em tarefas menores para evitar retrabalho ([00:35:27](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.3qy55uzemnem)), enquanto Marcelo Rodrigues ofereceu seus créditos excedentes de tokens para apoiar nas análises complexas ([00:38:37](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.kdc1nk1jmg2)).

-----

**Regras de Interrupção em Edições de Dados no Backoffice**: Gustavo Bertolino e Mateus Alcova esclareceram que, durante a edição de dados no backoffice que aciona uma nova coleta de renda, o orquestrador cancela imediatamente coletas manuais em andamento para iniciar a cadeia do zero, enquanto validações automáticas em execução são aguardadas antes de reiniciar a cadeia ([00:38:37](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.kdc1nk1jmg2)).

-----

**Alinhamento sobre Referenciamento de Renda na LAP e Escolha de Propostas**: Vinicius Rodrigues apresentou um \*gap\* técnico sobre o apontamento da LAP para a renda informada versus a renda confirmada, e como alterações comerciais poderiam gerar inconsistências ([00:41:12](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.pd9wc1nqcjak)). Gustavo Bertolino e Marcelo Rodrigues explicaram que a cadeia de validação roda sequencialmente, cancelando \*steps\* atuais de \*proposal choice\* e reabrindo novas etapas de escolha apenas após a confirmação da renda ([00:45:57](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.4mueujgyo9uv)) ([00:51:32](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.ra47c189thpw)). A equipe decidiu agendar uma conversa com o time comercial para validar o impacto operacional desse comportamento ([00:54:39](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.u3jtn13v49x3)) ([00:56:14](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.syu87msazvz3)).

-----

**Débitos Técnicos e Sinais de Atualização no Orquestrador**: Gustavo Bertolino apontou um risco técnico menor caso o sinal de atualização de renda falhe ao emitir o \*step\* de \*data collecting\* ([00:56:55](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.7wjupmk98emd)), ao que Vinicius Rodrigues ponderou que o QC atua como uma barreira final para varredura e reinicialização de cadeias com dados desatualizados caso o sinal demore a ser processado ([00:57:52](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.kq80gaygllqy)).

-----

**Validação de Residência e Comportamento do Backoffice**: Gustavo Bertolino relatou que implementou uma validação de residência antes de outras etapas e que, do lado do backoffice, não fará nenhuma implementação adicional para tratar o cenário, confiando no orquestrador para a alteração de dados. A discussão abordou o envio de sinais pelo BFF após salvamentos bem-sucedidos, com Vinicius Rodrigues ponderando sobre possíveis falhas na criação de etapas ([00:58:57](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.8qa4cwaokl6q)).

-----

**Falhas na Criação de Steps e o Problema de Escrita Dupla**: Vinicius Rodrigues e Gustavo Bertolino apontaram um problema de escrita dupla, onde a renda pode ser atualizada com sucesso, mas a criação da etapa falha, exibindo um erro na tela enquanto o dado já consta como modificado ([00:59:58](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.jxaxb6z7j71g)). Gustavo Bertolino destacou que tentar repetir a operação com a mesma renda gera um erro na Person indicando que o dado já está inserido. Marcelo Rodrigues (Marcelinho) sugeriu ignorar esse erro específico, enquanto Vinicius Rodrigues ponderou sobre o comportamento dos botões em tela ([01:00:28](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.yp7bhqrxzmoe)).

-----

**Resiliência do BFF e Mecanismos de Tentativa**: Marcelo Rodrigues (Marcelinho) sugeriu a utilização de mecanismos de repetição como Spring Retry ou promessas encapsuladas no BFF para contornar falhas de infraestrutura e distribuição de pods por round robin ([01:01:18](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.timuqj2qj4v9)). Vinicius Rodrigues e Gustavo Bertolino discutiram a comunicação entre o front-end, o BFF e a LAP, destacando que a alta disponibilidade da infraestrutura da AWS minimiza falhas, embora persistam riscos na chamada inicial ([01:02:09](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.f8rcuow5j03)).

-----

**Escopo do Pull Request Atual e Prazos**: Gustavo Bertolino propôs isolar o tratamento de falhas em um Pull Request separado para tratar residência, renda e dados pessoais de maneira unificada, mantendo o foco no escopo atual devido aos prazos apertados. Marcelo Rodrigues (Marcelinho) concordou com a premissa de assumir e comunicar eventuais desvios, observando que o setor comercial acionaria a equipe caso a esteira não evoluísse ([01:03:42](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.w16kleqkj8ci)).

-----

**Cenários de Risco na Atualização de Renda e Ausência de Triggers**: Gustavo Bertolino explicou que, ao forçar uma atualização de renda sem etapas prévias, a renda foi alterada sem disparar o fluxo subsequente, deixando o processo pendente sem gatilhos na interface. Vinicius Rodrigues e Gustavo Bertolino avaliaram que a alta disponibilidade reduz essa probabilidade, mas Gustavo Bertolino sugeriu contar com avisos do front-end quando tais erros ocorrerem para evitar inviabilizar novas atualizações ([01:04:34](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.w0hw27ygsyv0)).

-----

**Abordagens Síncronas versus Assíncronas e Emissão de Eventos**: Vinicius Rodrigues recordou que o modelo adotado replica o de outras funcionalidades, enquanto Marcelo Rodrigues (Marcelinho) defendeu uma edição mais rápida com emissão direta da etapa para o orquestrador ([01:06:19](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.jv0z2o5t3hc7)). Mateus Alcova argumentou que a emissão de eventos para criar a etapa deve ocorrer independentemente de duplicidades de valores para evitar que o fluxo fique travado em um estado indefinido ([01:07:13](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.j05d63kb2pcn)). Gustavo Bertolino, Vinicius Rodrigues e Mateus Alcova alinharam a necessidade de realizar uma nova tentativa apenas para a emissão do evento no backoffice e monitorar rastreamentos no DataDog, decidindo por manter a alteração isolada fora do Pull Request atual ([01:08:16](https://docs.google.com/document/d/1YYjgEVWT9pqjnjoednh4Jc0hg4uoVI-EchGfdSpZVfM/edit?ouid=108913238464406425154#heading=h.izhwzkssofvt)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=np6cytMbfhZ5VNA2TgjXDxIWOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 1, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:39**

  

**Ronaldo Dias:** Bom dia.

**Vinicius Rodrigues:** Bom dia. Tudo certo?

**Ronaldo Dias:** Não.

**Mateus Alcova:** Bom dia, pessoal.

**Ronaldo Dias:** Bom dia,

**Marcelo Rodrigues (Marcelinho):** Bom dia, Ja.

**Ronaldo Dias:** Bom dia,

**Mateus Alcova:** B

**Vinicius Rodrigues:** Bom dia, Yeah.

**Gustavo Bertolino:** Bom dia, pessoal.

**Marcelo Rodrigues (Marcelinho):** Не.

**Ronaldo Dias:** Oh. Bom dia,

**Mateus Alcova:** O Diego.

**Vinicius Rodrigues:** A que o Renan ainda não apareceu, mas dá para começar, né?

**Gustavo Bertolino:** Boa.

**Ronaldo Dias:** Bora mandar bala.

**Vinicius Rodrigues:** Belê. Boa. Hernand Tesque, Raul, são as mesas de ontem. Vai lá, Mat.

**Mateus Alcova:** Boa. É, acabei de fazer o merge e da renda confirmada ali, a atualização dela é por parte da step, né, de análise de renda ali, eh, o income skip validation, né? Eh, já tem quatro clientes que passaram por esse step e já tiveram suas rendas confirmadas, né, em caso de aprovação. Tô acompanhando aqui no DataDOG, tá? E aí todas as nossas mudanças eu vou eu tô trazendo agora pro pra parte de da renda eh do step de do comprovante de renda, né, automático.

  
  

### **00:04:26**

  

**Mateus Alcova:** Eh, então eu tô trazendo tudo que a gente fez nessa tese que eu acabei de emergear para cá e já vou testar já, tá? Já tô, o Harness tá trazendo tudo aqui e depois eu já vou iniciar os testes e também já passar por aí eu fico livre para pegar uma uma próxima tesquec para ajudar aí, tá bom?

**Vinicius Rodrigues:** Boa. Eh, eu tô trabalhando ali para alterar o proposo para passar ali a renda referenciada na Lap também no backoffice para porque quando ele confirmar a renda a gente também tem que referenciar. Daí ontem o backoffice tá com um problema que não tá fazendo as releases dos packages lá pro J Frog. E aí ontem até mandei uma mensagem pro Mat perguntando para ver se ele consegue dar um apoio ali, porque é mais node. Eu queria ver se ele tem mais contexto, porque aparentemente foi devido a um bump, um bumpizeram lá, aquele bump automático lá que fica rodando no Cryptos Lab, que acabou quebrando esse esse mecanismo de fazer a release. Então tem a release no no repositório, mas não tem efetivamente pro pro JFOG, então não tem release, né?

  
  

### **00:05:39**

  

**Vinicius Rodrigues:** Eh, daí isso lá,

**Gustavo Bertolino:** Ele não promove o artefato lá pro pro repositório de de dependências,

**Vinicius Rodrigues:** isso. Exato.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Exato. Eh,

**Mateus Alcova:** M.

**Vinicius Rodrigues:** então precisamos corrigir isso para poder dar continuidade aqui no backoffice. E aqui do lado do proposal ficou maior do que eu imaginava, porque eu imag eu acreditava que não for nem no tempo que eh o build para pring já era centralizada, mas na verdade não é. Então, tive que fazer, tive que fazer antes de poder fazer a essa essa esse mecanismo de de olhar pra renda, vê se tem renda referenciada na LAP e se não tiver pegar depress para não ter que fazer em vários lugares. Primeiro eu centralizei tudo num lugar só para fazer o build tudo num lugar só para daí então eh eu poder alterar o build para pegar a renda certa. Eh, então ficou um ficou um stack maiorzinho ali, mas já tô validando. Na sequência mando pro time de ENR aí, tá? Para avaliarem. E no pós dele, eu quero tratar uma coisa também sobre esse negócio de renda referenciada na lápid, tá?

  
  

### **00:06:43**

  

**Vinicius Rodrigues:** Acabei de lembrar de um gap aqui que acho que pode dificultar um pouco nossa vida, mas eu falo no póst dele.

**Mateus Alcova:** Não, beleza. Vai ser até bom paraa minha tarefa aqui, então.

**Mariana Munari:** Bom dia. Eu finalizei a parte do end point da gravação da troca de placa e o Vini já provou, só que eu acho que precisa de mais um pode review, mas eu acho que é da liderança, no caso. E aí eu vou abrir o PR do BFF para fazer os testes em stage, porque eu já fiz os que eu tava fazendo até então era local e aí tá funcionando. Só que aí eu vou fazer só para dar essa confirmação e aí eu já mando para vocês quando tiver tudo corrupto com as evidências certinho.

**Marcelo Rodrigues (Marcelinho):** Eu

**Mariana Munari:** Isto.

**Ronaldo Dias:** Agora o review do leadership, eu vi alguma discussão sobre isso em algum lugar. Eu juro que foi muitos assuntos eu não tenho certeza se era realmente para ter ou se foi só porque caiu um defold alguma coisa. Vocês têm contexto disso, galera?

  
  

### **00:07:48**

  

**Marcelo Rodrigues (Marcelinho):** acho que na verdade não precisa da liderança, tá? Aquela ideia é muito confusa. Eu nunca sei quem que precisa aprovar. Eu acho que precisa de dois,

**Mateus Alcova:** É estranho, né?

**Marcelo Rodrigues (Marcelinho):** duas pessoas aprovando.

**Ronaldo Dias:** Tá.

**Marcelo Rodrigues (Marcelinho):** A liderança é o ou tipo se der alguma emergência,

**Vinicius Rodrigues:** Oh.

**Marcelo Rodrigues (Marcelinho):** alguém da liderança destrava, entendeu?

**Ronaldo Dias:** Aham.

**Marcelo Rodrigues (Marcelinho):** Mesmo que não seja do time,

**Ronaldo Dias:** Tá.

**Marcelo Rodrigues (Marcelinho):** eu acho que é para esse é o intuito.

**Ronaldo Dias:** Então, então acho que vale a gente tentar dois reviews,

**Mateus Alcova:** Ah,

**Ronaldo Dias:** então, só para ver se não for.

**Vinicius Rodrigues:** Угу.

**Gustavo Bertolino:** Mas é,

**Mateus Alcova:** e tem e tem um ponto importante.

**Ronaldo Dias:** Pode falar.

**Gustavo Bertolino:** acho acho que o pessoal tava,

**Mateus Alcova:** Já fale go.

**Gustavo Bertolino:** o A o Aurelio tava fazendo um pente fino para justamente remover aprovações desnecessárias de algum oscos e aí também deixar essa esse facilitador, né, de deixar apenas dois dois revisores, não precisa ser uma pessoa x sendo ali do contexto já é suficiente, né?

  
  

### **00:08:35**

  

**Mateus Alcova:** É, eu acho que ele já atualizou os grupos. É, os grupos, né? Você fala também,

**Gustavo Bertolino:** Isso é,

**Mateus Alcova:** tanto os grupos quanto acho que já tá atualizado,

**Gustavo Bertolino:** acho que ele é ele ele flexibilizou.

**Mateus Alcova:** mas tem uma ah é, mas acho que tem uma questão também, é, de pessoas novas no rapo que não têm permissão de escrita. Tem esse ponto também que ele é meio invisível para uma tem repos que você tá lá o você faz parte do code o honor do grupo, você fez tudo certinho, mas não consegue porque você não tá que não tem permissão de escrita no repositório, aí fica essa interface zoada também,

**Gustavo Bertolino:** É, aí a pessoa tem,

**Mateus Alcova:** sabe?

**Gustavo Bertolino:** é, aí a pessoa poderia pedir lá para aumentar a permissão dele, permissão dele, né?

**Mateus Alcova:** Né? Yeah.

**Gustavo Bertolino:** Talvez seja isso.

**Ronaldo Dias:** Não, boa. É mais para ver porque eu lembrava de alguma discussão desse tipo. Eu falei: "Putz, eu me perdi nos contextos aqui de 1 e uma trades, mas eu lembro de surgir uma conversa desse desse desse tema".

  
  

### **00:09:23**

  

**Ronaldo Dias:** Não, mas bele, galera.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** Bom, eu consegui que avançar com a com essa parte da do da preparação, né, do para destravar. Já tenho a solução aqui quase completo. Tô só acertando uns detalhes ali no grill ali que me perguntou uma renca depois. É, tô só acertando os detalhes. Vou só ver o nome. Eu fiquei em dúvida se a gente coloca análises ID ou decision análise ID, mas eu vou compilar aqui também para bater a solução com vocês, por não tô esquecendo de nada. Eh, ele acabou fazendo já o kit, mas os outros dois eu vou segurar que são mais complexos e aí a gente só revisar antes de fazer, cara. E aí tem apoiei lá algumas coisas também dos times lá que estão evoluindo lá o o time de factory, tá? De eles estão atualizando coisas aí eh para fazer aquele escalation que a gente tinha combinado, tá? E tem o aí, acho que é isso aí. Só tirei umas dúvidas do time de NR, mas é outra coisa.

  
  

### **00:10:24**

  

**Vinicius Rodrigues:** Beleza.

**Gustavo Bertolino:** Boa. Eh, estão em code review esses dois PRs do orquestrador e lá do backoffice. Eí o orquestrador conseguir testar eh os cenários ali pelo pelo product d. Isso me me adiantou bastante, me facilitou bastante ali para testar os cenários, né? Porque tem várias ramificações ali, né? E aí, se puderem dar uma olhada lá no no nos PRs, eu agradeço. Aí tem uma questão lá do do PR do backoffice que o Mate levantou um apontamento ali, a gente pode falar no pós dele. Aí eu queria explicar já dando uma uma resposta ali, tá, Mate? E é isso.

**Marcelo Rodrigues (Marcelinho):** Inclusive, Gaz, eu não sei se ajuda o relatório do pressure test, que a gente só tá ali. Aí já tá atualizando, mas se a gente gerar o relatório local,

**Vinicius Rodrigues:** Так.

**Marcelo Rodrigues (Marcelinho):** por exemplo, apontando para stage, ele te fala exatamente quais steps ele fez e o que que o sistema respondeu. Então você consegue pegar o cenário lá,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** expandir e aí tem detalhes técnicos.

  
  

### **00:11:38**

  

**Marcelo Rodrigues (Marcelinho):** Você abre os detalhes técnicos, você vê certinho exatamente o que ele fez. Então, muitos dos testes já estão no pressure teste contemplado que a propria já colocou para você, entendeu?

**Gustavo Bertolino:** Certo.

**Marcelo Rodrigues (Marcelinho):** Então, acho que no orquestrador a gente pode mudar um pouquinho nosso padrão de teste aqui para olhar um pouco mais o pressure test, porque ele é de caixa preta, ele não olha o código, ele só vai lá e seta o o step e escuta, step seta e escuta. Software,

**Gustavo Bertolino:** Mas eu precisaria primeiro adequar os meus eh eu precisaria adequar alguma coisa do pressure test para contemplar os meus cenários.

**Marcelo Rodrigues (Marcelinho):** na verdade ele já tá fazendo isso, né? Todo perna que sobe, ele já é obrigado a colocar.

**Gustavo Bertolino:** Ah, ele entendi. Ele já meio que adapta ali para rodar os meus cenários também via pressure test, vi eh smoke test ali,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Exato. Porque tem um harness, eh, a gente subiu um harness que é assim, olha, ele bloqueia o PR se você não fizer um teste ou se não aplicar.

  
  

### **00:12:30**

  

**Vinicius Rodrigues:** Ok.

**Gustavo Bertolino:** Hum,

**Marcelo Rodrigues (Marcelinho):** Se você mexer no implá do workflow e não subir um pressure test, ele trava o CI. Aí ou você coloca uma label falando,

**Gustavo Bertolino:** entendi.

**Marcelo Rodrigues (Marcelinho):** ó, não aplicável, entendeu? Então tem essa escrita lá dentro. Então ela vai tentar fazer lá, ah, tomou o toco e aí ela vai ficar tentar, ah, ó, se não fiz realmente fizer sentido, você pode colocar se esse label. Então, só em cenários de exceção ela coloca esse label que aí ele dá um bypass,

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** né, no hardness.

**Gustavo Bertolino:** entendi.

**Marcelo Rodrigues (Marcelinho):** Então tudo já sobe automaticamente no pressure test, porque era um umaador que a gente tinha do pressure test ficar desatualizado, né? Acho que assim, a gente é que a gente ficou muito apertado com essas coisas, mas eu vou retomo esses pontos assim da gente estruturar melhor no time, sabe? Outro assunto que surgiu é de review automático, sabe? se a gente consegue automatizar mais os reviews, então incrementar alguns pontos de eh de negócio, sabe, na nos repositórios para ele já o review já sai meio que automático.

  
  

### **00:13:28**

  

**Marcelo Rodrigues (Marcelinho):** Olha, isso aqui não pode fazer, isso você pode. Então, sei lá, tipo um checklist, né, de review para ver se não tá extrapolando eh responsabilidade, esse tipo de coisa,

**Gustavo Bertolino:** É, algumas diretrizes são pétrias,

**Marcelo Rodrigues (Marcelinho):** a gente já ajuda isso.

**Gustavo Bertolino:** né, tipo, elas não mudam, né, e outras coisas são mais específicas da feature, a gente poderia ir modelando isso para ter um code review mais automatizado mesmo.

**Marcelo Rodrigues (Marcelinho):** Exato. né? Tipo, ah, não, não colocar regra de negócio no e definir o que que não é regra de negócio também,

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** o que é no PR,

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** no orquestrador, esse tipo de coisa. Acho que acelera bastante porque o pessoal tá sofrendo lá,

**Gustavo Bertolino:** vai.

**Marcelo Rodrigues (Marcelinho):** a gente tá demorando muito para fazer com é muita

**Gustavo Bertolino:** Sim,

**Marcelo Rodrigues (Marcelinho):** coisa.

**Vinicius Rodrigues:** Так.

**Gustavo Bertolino:** mas do pressure test acho que minha feature também já adaptou ali, rodou os pressure test, inclusive tem apontamentos lá, tá?

**Marcelo Rodrigues (Marcelinho):** Ah, apontou.

  
  

### **00:14:19**

  

**Marcelo Rodrigues (Marcelinho):** Boa. Uhum.

**Gustavo Bertolino:** Eh,

**Vinicius Rodrigues:** Boa. Eh, a gente tem alguns post deles técnicos, né? Meio Gus, mas alguém tem alguma coisa mais? Ronaldo e que geralmente saindo

**Ronaldo Dias:** Acho que só para só para reforçar aqui. G, eu vi só trad lá com o pessoal de do dos dos tokens ali do Cloud. Se te travar ou demorar nem muito para dar um retorno ali, você me dá um toque, eu dou uma cutucada na galera. Belê?

**Gustavo Bertolino:** beleza.

**Vinicius Rodrigues:** que que rolou para ver se eu tô com caso parecido de token também,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** hein?

**Gustavo Bertolino:** eh,

**Vinicius Rodrigues:** Qual que é?

**Gustavo Bertolino:** acho que tá,

**Ronaldo Dias:** Não virou o seu plano também.

**Gustavo Bertolino:** tá acontecendo com várias pessoas. O Luiz, por exemplo, me pingou e aí ele sugeriu justamente esse, esse caminho, né? Chama lá o pessoal para eles abrirem o chamado para aumentar seu limite lá. E eu tô usando o copilot aqui como plano B, meio que configurado para ele usar o harness, né?

  
  

### **00:15:07**

  

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** Então eu tô meio que usando um fall aqui,

**Ronaldo Dias:** adaptando o uso. Eu

**Gustavo Bertolino:** mas eu tô vendo que tá tem vários devs que estão com a mesma com o mesmo problema.

**Vinicius Rodrigues:** De token.

**Gustavo Bertolino:** Tá acabando rapidamente.

**Vinicius Rodrigues:** Acabando, cara. O meu, o meu acabou ontem assim de forma muito estranha.

**Gustavo Bertolino:** Abrupta. Sim.

**Vinicius Rodrigues:** Eh, acabou dentro de 1 hora30, da hora que eu comecei a trabalhar, acabou. Aí eu tava na dúvida se era, é, se era o Ranes que tava consumindo muito ou se realmente eh é

**Gustavo Bertolino:** Houve uma diminuição lá,

**Marcelo Rodrigues (Marcelinho):** No usage,

**Vinicius Rodrigues:** o na é

**Gustavo Bertolino:** né?

**Ronaldo Dias:** acho que tem

**Marcelo Rodrigues (Marcelinho):** ele deu insight no usage,

**Vinicius Rodrigues:** Oi.

**Marcelo Rodrigues (Marcelinho):** se dá um barra usage, ele deu insite.

**Vinicius Rodrigues:** Sim, sim. Eh, então, cara, lá a maior parte vai ser o Hans, porque hoje o Hannes faz tudo, né? Eh, mas gastou muito tempo, por exemplo, naquele Clarifier que é que é depois do do spec, cara, patinou muito assim a ponto de eu de gastar meus tokens de 1 hora e meia.

  
  

### **00:15:59**

  

**Marcelo Rodrigues (Marcelinho):** Nossa\!

**Vinicius Rodrigues:** Aí acabou. Falei ontem mandar mensagem lá no canal, tipo, tô indo almoçar porque tinha acabado. Aí eu vou ter depois do almoço, aí acabou depois de 2 horas.

**Gustavo Bertolino:** Ô louco.

**Marcelo Rodrigues (Marcelinho):** Louco.

**Vinicius Rodrigues:** Aí cara, fiquei, aí eu tive que parar de trabalhar, aproveitei, fui fazer feira, falei, falei assim, vou fazer feira, quando a gente voltar eu termino de trabalhar aí. para rodar, para dar mais 5 horas, eu consegui retomar o trabalho.

**Mateus Alcova:** V, eh, você atualizou o Heiners para última versão.

**Vinicius Rodrigues:** Tô na última versão,

**Mateus Alcova:** Última versão.

**Vinicius Rodrigues:** cara.

**Mateus Alcova:** Legal.

**Gustavo Bertolino:** É, eu eu também. Tá.

**Mateus Alcova:** Tá string. M.

**Ronaldo Dias:** Eh, eu acho que tem uma cara aí de ou é um pro incidente na na Tropic que tá gastando mais do que deveria, mas hoje talvez mais provável era é o Harness tá com alguma diferença ali que tá se perdendo nas coisas.

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Ah, bem lembrado.

**Gustavo Bertolino:** eu acho que a nível de Ah,

  
  

### **00:16:46**

  

**Marcelo Rodrigues (Marcelinho):** O Antropic ia apertar mesmo, né?

**Gustavo Bertolino:** é,

**Ronaldo Dias:** Sério?

**Marcelo Rodrigues (Marcelinho):** É,

**Ronaldo Dias:** Tô por fora aí.

**Marcelo Rodrigues (Marcelinho):** ia apertar.

**Gustavo Bertolino:** é,

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Gustavo Bertolino:** eu acho que a nível de org,

**Marcelo Rodrigues (Marcelinho):** Lembrei essa notícia.

**Mateus Alcova:** M.

**Gustavo Bertolino:** eu acho que acredito, tem que já meio que ter um um um plano de ter um mecanismo ali de fallback, sabe? Ah, acabou o os tokens da Antropic aqui do cloud, vira para algum outro outro provider, sabe?

**Ronaldo Dias:** Eh,

**Gustavo Bertolino:** Porque senão a gente fica meio que refém deles,

**Mateus Alcova:** Ja.

**Ronaldo Dias:** Ne.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Sim. Aí nesse caso, se realmente houve uma diminuição dos tokens aí, cara, eu deixaria de usar o harness, porque eu aderei ao Harness há não muito tempo, tá? justamente porque nas nas primeiras tentativas que eu fiz de tentar usar, gastava muito token e eu achava que demorava mais pro mesmo resultado.

**Gustavo Bertolino:** Mhm.

**Vinicius Rodrigues:** Eh, e aí eu posso fazer alguns testes aqui de de começar a desabilitar e habilitar e ver se se eu consigo se eu ainda alcanço o mesmo resultado, porque sinceramente é se acabou o token,

  
  

### **00:17:43**

  

**Marcelo Rodrigues (Marcelinho):** F.

**Mateus Alcova:** modelo.

**Vinicius Rodrigues:** acabou tudo, né?

**Mateus Alcova:** modelo também tá vindo, tipo, você refina no Opos e executa no sonet,

**Vinicius Rodrigues:** Sim,

**Mateus Alcova:** sabe?

**Vinicius Rodrigues:** sim, sim,

**Mateus Alcova:** Tentar direcionar dessa forma.

**Vinicius Rodrigues:** também. Угуm.

**Mateus Alcova:** Eu não sei se é porque eu tô em outra org também, eu ainda não mudei, né, para org, mas aqui tá os 5 dias reseta daqui em se 6 horas, tô em 50%. E tô usando muito assim, tipo, as tarefas refinando muito, muito, muita conversação,

**Ronaldo Dias:** Essa tá na última versão do

**Mateus Alcova:** sabe?

**Ronaldo Dias:** Hardness.

**Mateus Alcova:** Também tô na última versão,

**Ronaldo Dias:** Estranho, cara.

**Mateus Alcova:** mas eu não sei se em org agora eles colocaram mais crédito nessa org, sabe?

**Renan Santos:** Eu não sei,

**Mateus Alcova:** Ren o Ronaldo acho que não sei.

**Ronaldo Dias:** Pode ser,

**Mateus Alcova:** Pode possa ser isso.

**Ronaldo Dias:** pode ser.

**Renan Santos:** mas a gente tá fazendo tudo com Harnes agora, fica até pesquisa, refinamento, gerar testes, tudo tá ali, né?

**Mateus Alcova:** Tudo é tudo ali.

**Marcelo Rodrigues (Marcelinho):** É obrigatório.

  
  

### **00:18:35**

  

**Mateus Alcova:** sempre usando a skill deles.

**Gustavo Bertolino:** É o é o padrão, né? Inclusive eles deram essa diretriz meio que impondo a gente a utilizar

**Ronaldo Dias:** Tá meio que é quase como sei lá,

**Gustavo Bertolino:** mesmo.

**Vinicius Rodrigues:** eh do

**Ronaldo Dias:** Creditas. É o guideline é usar.

**Gustavo Bertolino:** Padrão é padrão,

**Ronaldo Dias:** É.

**Gustavo Bertolino:** padrão de de trabalho no ciclo de desenvolvimento do do software.

**Vinicius Rodrigues:** ah do Discovery é o babysit,

**Mateus Alcova:** Да.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Isso é Discover,

**Vinicius Rodrigues:** Não tem.

**Marcelo Rodrigues (Marcelinho):** eles não tem ferramenta para isso. É brincente comum, né, do superpers, né, aliás, super o brainstorm, né, uso aí depois é o tono do hardness,

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** É, mas turma, vou vou dar uma sondada em relação a esse essa questão dos tokens aí e vejo se é um movimento mais geral, creditas, porque dependendo pode ser que, sei lá, a galera do tá cuidando do Harners ali em AI Factory tenha que dar uma solução pra gente. Talvez seja até, sei lá, se a antrop restringiu mais as coisas, é aumentar o plano do povo.

  
  

### **00:19:27**

  

**Ronaldo Dias:** Tentou todo mundo ganhar uns subir o plano. Tem um custo maior, mas é o que a gente vai ter que pôr na ponta aí. Ou uma outra solução de de desenvolvimento que mas tem que ser algo da empresa, né? Sei lá, eu posso usar, putz, um open code da vida ali com um modelo chinês mais barato, plano B, em paralelo com Cloud. Mas isso tem que ser algo que a gente receba como direcional da empresa,

**Gustavo Bertolino:** Ja.

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** É, e o Harness fazendo esse baby sitting aí gigante, eu acho que compensa mais lá, não compensa usar com Cloud, compensa usar esses mais baratinhos mesmo, que aí bota lá, ele sai na sai na ponta.

**Ronaldo Dias:** É.

**Marcelo Rodrigues (Marcelinho):** Eu acho que ele foi feito mais para esses baratos do que pro Cláudio. O Cláudio não funciona bem com isso daí. Inclusive eu tava pensando em aproveitar um inerson para trocar uma ideia com o pessoal lá,

**Gustavo Bertolino:** Oké,

**Marcelo Rodrigues (Marcelinho):** sabe? Para eles fazerem uma ação mais tipo coaching mesmo.

  
  

### **00:20:19**

  

**Marcelo Rodrigues (Marcelinho):** Eu sinto falta disso. El só ficou mandando pesquisa solta, falou: "Galera, e vocês colassem aqui com a gente, ó, ó, a gente tá fazendo desse jeito e aí como é que você recomenda coisa diferente?

**Mateus Alcova:** Nossa\! Legal,

**Ronaldo Dias:** Legal,

**Mateus Alcova:** Marcel,

**Ronaldo Dias:** né?

**Mateus Alcova:** legal mesmo, cara. Gostei da ideia,

**Renan Santos:** agenda hoje também se quiser aproveitar,

**Marcelo Rodrigues (Marcelinho):** Se você

**Renan Santos:** Marcelinho, não sei se eles vem com uma pauta muito fechadinha de horário, mas se sobrar um tempo no final, dá para trocar uma ideia sobre isso.

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** é, então é que eu pensei em algumas zon, sabe? Ó, eu tô tô com essa demanda aqui que eu preciso fazer e aí que que você ó,

**Gustavo Bertolino:** ter

**Marcelo Rodrigues (Marcelinho):** eu tô fazendo desse jeito. É assim que eu faço? Ó, o que que você acha? Tal, sabe? Eu acho pelo menos um assim só para pegar de exemplo mesmo, porque

**Renan Santos:** Tinha o CL with me lá, né, cara?

  
  

### **00:21:01**

  

**Renan Santos:** Fazer um desse me que alguém deles ali junto explicando,

**Marcelo Rodrigues (Marcelinho):** eh

**Renan Santos:** tipo, se tá certo, não tá?

**Marcelo Rodrigues (Marcelinho):** é que a col fica só com mais apresentação, né? Pegado apresentação. Tem um monte de gente com pegado apresentação,

**Renan Santos:** Não, isso,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** mas muda o formato.

**Marcelo Rodrigues (Marcelinho):** É,

**Ronaldo Dias:** Eh

**Marcelo Rodrigues (Marcelinho):** não dá para

**Renan Santos:** Ao invés de ser o Marcelinho falando com o Marcelinho usa o Marcelinho com uma tesque e o time falando: "Ó, Marcelinho ideal era fazer assim para gastar menos isso aqui, uso aqui deveria ser o modelo tal, tipo, que é o mais ou menos que você tá tava propondo ali, né? Seria interessante que daí, tipo, é fer, todo mundo assistiu secundando ali, mas pelo menos é um exemplo mais prático. Mas será que o time do Harnes, né?

**Gustavo Bertolino:** Ah, eu acho que sim.

**Marcelo Rodrigues (Marcelinho):** é obrigado a usar.

**Ronaldo Dias:** Deveria usar,

**Gustavo Bertolino:** fortente.

**Ronaldo Dias:** né?

**Gustavo Bertolino:** Eles cestam,

**Ronaldo Dias:** Casa do Ferreira peita de pau.

  
  

### **00:21:46**

  

**Gustavo Bertolino:** inclusive para

**Renan Santos:** Não, testar. Beleza, mas eles desenvolvem usando Harness. Eles melhoram o Harnet us Não faz sentido, né? É que o Harnet é mais para desenvolvimento PR. É que o deles tem PR, é um repositório também lá,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** né?

**Vinicius Rodrigues:** Sim,

**Renan Santos:** O projeto deles.

**Marcelo Rodrigues (Marcelinho):** sim.

**Renan Santos:** Então,

**Vinicius Rodrigues:** sim.

**Renan Santos:** talvez eles tenham. É que é que eu falei nisso, falei: "Pô, é que os caras nem usam tanto assim, não sabe explicar, né?

**Ronaldo Dias:** Mas aí é complicado. M.

**Marcelo Rodrigues (Marcelinho):** Mas as poucas vezes que eu conversei com a galera lá que tava no presencial, assim, eu tava fazendo outras coisas, tal, aí o pessoal colou lá, tava conversando, ele viu um detalhe que eu tava fazendo, ô, por que que você não usa tal coisa? Eu falei: "É, não sei o que que é isso aí". Ah, sim, ó, instala, não sei o que, instala não sei o quê, pá, instalei, cara, outro mundo. Tipo, eles destravam os negócios assim, eles são outro nível, sabe?

  
  

### **00:22:29**

  

**Marcelo Rodrigues (Marcelinho):** Eu acho que falta mais permear isso porque a gente não tem tempo de ficar assistindo um monte de vídeo e explicando por mil coisas, sabe? Eu acho que se a gente tivesse uma coisa mais prática, eh, porque senão a gente não entrega, né?

**Renan Santos:** Mas essa agenda de hoje não era para ser isso eles explicando de forma mais prática,

**Marcelo Rodrigues (Marcelinho):** Eu não vi essa

**Renan Santos:** porque eles falou que vai ser uma, eles falou que vai ser uma agenda para falar e as melhorias. Não sei se toda semana é a mesma coisa, tá? Mas nessa semana ele falou que mandou mensagem lá com sobre melhorias ponta a ponta do card, tipo, talvez hoje ele faça algo parecido, os comandos na prática.

**Marcelo Rodrigues (Marcelinho):** agente Harley da quarta.

**Renan Santos:** que tá na agenda dele aqui. É. Ah, falei hoje,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** É, é amanhã.

**Ronaldo Dias:** Aí eu falei,

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** é,

**Mateus Alcova:** não,

**Ronaldo Dias:** eu falei hoje.

**Mateus Alcova:** tranquilo.

**Ronaldo Dias:** Se é hoje, eu não tô na agenda.

  
  

### **00:23:11**

  

**Mateus Alcova:** Eu também.

**Marcelo Rodrigues (Marcelinho):** é.

**Renan Santos:** nossa,

**Mateus Alcova:** Eu falei, ué,

**Renan Santos:** eu tô perdidaço,

**Mateus Alcova:** cadê essa agenda aqui para mim?

**Renan Santos:** mas é é de amanhã.

**Mateus Alcova:** Não,

**Ronaldo Dias:** Amanhã,

**Mateus Alcova:** tranquilo.

**Ronaldo Dias:** né?

**Renan Santos:** É que eu vi a mensagem dele ontem,

**Ronaldo Dias:** Amanhã.

**Renan Santos:** me associei que já era tipo,

**Mateus Alcova:** É.

**Renan Santos:** ó, eu esqueço, sabe?

**Ronaldo Dias:** Ó, mas acho que dá pra gente levar a sugestão aí no fórum com eles. Ainda que não for nesse modelo, a gente trazer um pouco. Ah, a gente talvez gostaria de algo aí mais guiado. Será que não rola um uma aproximação, boas práticas,

**Renan Santos:** Так.

**Ronaldo Dias:** um formato diferente?

**Marcelo Rodrigues (Marcelinho):** Ah, perdão.

**Ronaldo Dias:** Dá pra gente tentar explorar com a galera ali.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** Boa.

**Ronaldo Dias:** Mas boa,

**Marcelo Rodrigues (Marcelinho):** Mas bom ponto,

**Ronaldo Dias:** gente.

**Marcelo Rodrigues (Marcelinho):** eu não tinha visto.

**Ronaldo Dias:** Vamos,

**Marcelo Rodrigues (Marcelinho):** tá falando mesmo.

**Ronaldo Dias:** vamos pro pós dele. Não sei se precisam talvez de mim, Tati e Renan aqui, porque pelo menos eu acho que eu e a Tati temos um na sequência,

  
  

### **00:23:55**

  

**Vinicius Rodrigues:** Boa.

**Tatiana Nogueira:** que eu nem sei se eu vou conseguir ir,

**Gustavo Bertolino:** Beleza.

**Vinicius Rodrigues:** Acho que agora.

**Gustavo Bertolino:** No.

**Tatiana Nogueira:** mas tudo bem.

**Ronaldo Dias:** tá? Yeah.

**Gustavo Bertolino:** É mais técnico aqui o o post.

**Ronaldo Dias:** Tá,

**Vinicius Rodrigues:** B

**Ronaldo Dias:** fechou.

**Renan Santos:** É, se precisarem que eu vá lá, eu pulo. Mas eu vou chegar aqui uns minutinhos aí Да.

**Tatiana Nogueira:** Deixa eu só tirar uma dúvida. Eh, a parte de edição de dados, a gente acha que vai fechar tudo essa semana ou vai ficar coisa paraa semana que vem? Não conseguir acompanhar isso,

**Gustavo Bertolino:** Não, o plano é fechar essa semana, tá?

**Marcelo Rodrigues (Marcelinho):** Então,

**Tatiana Nogueira:** tá bom?

**Marcelo Rodrigues (Marcelinho):** tem só uma questão, Tati, que é a do que aí eu não sei se a gente consegue fechar essa semana, que é a questão da identificação lá da placa. A gente tá correndo aqui para fechar isso.

**Tatiana Nogueira:** Tá bom.

**Marcelo Rodrigues (Marcelinho):** Então a gente deixou por último só a tipo sabe analisar se é top ou não e tal.

  
  

### **00:24:35**

  

**Marcelo Rodrigues (Marcelinho):** Então,

**Tatiana Nogueira:** Uhum.

**Marcelo Rodrigues (Marcelinho):** por enquanto a gente pensou da operação fazer na mão,

**Tatiana Nogueira:** Tá bom.

**Marcelo Rodrigues (Marcelinho):** a gente ligar com a operação na mão e enquanto a gente constrói.

**Tatiana Nogueira:** Uhum. Tá. Eu tava perguntando isso porque semana que vem acho que é legal a gente voltar pro garantidor pra gente conseguir fechar o ano com essa entrega também, entendeu? Então, daí eu eh tô preocupada de deixar ela mais paraa frente e aí de repente se ficar alguma coisa de edição de dados aí não sei se Renan, Ronaldo concordam, eu não, eu deixaria para depois do garantidor, sabe? Porque quando a gente olha a conversão do eh do perfil Ouro não isentos, já tá meio que igual à nova arquitetura. Então assim, eh, daria para fazer o rollout do jeito que tá, o IK externo que tá pior. E aí a gente tem que ver, né, R se as movimentações que a gente fez semana passada vão mexer ponteiro ou se é aquela sua hipótese lá do atendimento do consultor tá eh impactando o da IA.

  
  

### **00:25:30**

  

**Ronaldo Dias:** Ага.

**Tatiana Nogueira:** E e aí eu acho que eu pularia pro garantidor, entendeu?

**Vinicius Rodrigues:** A ideia seria também esteira,

**Renan Santos:** Ja.

**Vinicius Rodrigues:** apesar de ser funcional, funcionar para todos os casos, mas tá Talvez não tão bem quanto a gente imaginava, né? Mas é possível. Por exemplo,

**Tatiana Nogueira:** É,

**Vinicius Rodrigues:** esse da placa do Marcelin, é possível ter troca de garantia, só não tem a validação automática, mas tem troca de garantia,

**Tatiana Nogueira:** isso é,

**Vinicius Rodrigues:** funciona e é garantidor.

**Marcelo Rodrigues (Marcelinho):** Isso é o construtor só precisa fazer essa ponte,

**Tatiana Nogueira:** tá,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** né? Ele tem que olhar assim não parado.

**Tatiana Nogueira:** é, então acho que assim,

**Ronaldo Dias:** eh

**Tatiana Nogueira:** é focar nessa semana que a gente consegue entregar de edição de dados, se conseguir tudo melhor ainda, né? Mas se ficar algum resquício aí, Ronaldo Renan, não sei se vocês concordam, daí a gente para, pega garantidor e e depois retomaria o que faltar de edição.

**Renan Santos:** Boa. Vamos conversar depois, eh, para ver o que que até onde a gente foi do garantidor, se a gente avançou, se a gente nem começou para ver o que que falta ali, né?

  
  

### **00:26:23**

  

**Renan Santos:** Eh,

**Tatiana Nogueira:** Tá.

**Renan Santos:** porque eu acho que dá para paralisar, Tati.

**Tatiana Nogueira:** Ah, tá bom.

**Renan Santos:** Não sei se dá para todo mundo pularia pro garantidor.

**Tatiana Nogueira:** É que tem o negócio da segmentação lá também,

**Renan Santos:** É,

**Tatiana Nogueira:** né?

**Renan Santos:** tem essa inventação também.

**Ronaldo Dias:** Eh, na verdade tem um outro ponto que a gente vai precisar ver que eu acho que é mais prioritário que a segmentação,

**Vinicius Rodrigues:** Вот. Вот.

**Ronaldo Dias:** tá? Que é justamente esse caso dos leads sem todos os dados. A gente não vai conseguir passar B2B e não vai passar pelo que eu vi aliades que estão vindo desse lead form

**Marcelo Rodrigues (Marcelinho):** Bit de BB.

**Tatiana Nogueira:** Ah, verdade.

**Ronaldo Dias:** review. Em home a gente desliga o lead form review.

**Tatiana Nogueira:** Mas a gente não é em exation.

**Marcelo Rodrigues (Marcelinho):** É só que eu não sei se vai ser fácil,

**Ronaldo Dias:** Então,

**Marcelo Rodrigues (Marcelinho):** né? Fala para eles, ó, passa a mandar agora que você não mandava.

**Ronaldo Dias:** lead for review,

  
  

### **00:26:58**

  

**Tatiana Nogueira:** É, é isso aí. Yeah.

**Ronaldo Dias:** eu acho que a mais fácil. Agora B2B não vai ser. B2B não vai acontecer.

**Marcelo Rodrigues (Marcelinho):** É, Bulo. M.

**Renan Santos:** Mas a gente Pode.

**Ronaldo Dias:** B2B é mais fácil a gente adaptar a jornada para preencher isso durante a jornada do que pedir pro parceiro enviar,

**Renan Santos:** Uhum.

**Ronaldo Dias:** porque o parceiro não vai responder no mesmo tempo que a gente quer aqui.

**Renan Santos:** Isso. A taxa até me mandou uma mensagem aqui que não sei quem mandou para você. Tá acho que falou 97%.

**Tatiana Nogueira:** É, é uma moça lá de negócio lá.

**Ronaldo Dias:** É.

**Tatiana Nogueira:** Ela esqueci o nome de Laí,

**Renan Santos:** Tá bem otimista nos 97% ali, porque todos que a gente pegou não vem, não vieram. Só que eles consideram muito mais os maiores,

**Tatiana Nogueira:** tá?

**Renan Santos:** né? Finan zero ali que tá ali no exemplo.

**Tatiana Nogueira:** Sim,

**Renan Santos:** Eu nem sabia que existiais Finanzo, o Pic Pay, eh, os outros lá, provavelmente tem. A gente pegou,

  
  

### **00:27:37**

  

**Tatiana Nogueira:** grin,

**Renan Santos:** a gente é,

**Tatiana Nogueira:** né?

**Renan Santos:** a gente pegou os menores, né? Acho que liberou ali para tirou os maiores ali. Veio, por exemplo, vivo empresas, veio aqueles que só tem CF, alguma coisa, dá nem para saber o nome da empresa. Então, teria que eles analisarem lá, tipo, passar esses litros para, eu mandei na trades lá, tá? Se quiser marcar, tá o link ali na nossa trade. Se quiser marcar essa guria para ela dar uma reforçada com eles lá. que ela consegue analisar daí pelas pelas bem que tá as lápis lá, mas enfim, passa os dados que eles precisarem aí para analisar. Eh, do nosso lado a gente poderia comprimentar daí, tá? Só para acho que foi até um dos pontos que eu coloquei ali,

**Vinicius Rodrigues:** Mhm.

**Renan Santos:** que são três opções que a gente tem.

**Vinicius Rodrigues:** Mas uma forma de resolver isso é o único impacto é no QC, né? A falta do número de residência que é lá no final. Então esse lead que chega, ele como não tem o número, bem provavelmente ele não vai ser isento de residência,

  
  

### **00:28:25**

  

**Marcelo Rodrigues (Marcelinho):** Ja.

**Vinicius Rodrigues:** então ele vai cair.

**Renan Santos:** Acontece, cara.

**Vinicius Rodrigues:** Aí eu ia comentar, dá pra gente colocar eh do nosso lado uma trava que se não tiver número ele não é isento. Então, todos esses leads passariam na mão de um analista na análise de residência e lá ele complementaria o endereço com o número.

**Tatiana Nogueira:** Sim, eu acho uma boa. Até a gente falou com o pessoal lá de negócio, né, que é sala e tal, que a gente falou: "Ó, vocês t que avisar o parceiro que tem que preencher porque não é pior para eles. A jornada dos clientes dele vai ficar pior porque ele vai ter que comprovar a residência. A escolha é sua, né?

**Ronaldo Dias:** Ne.

**Tatiana Nogueira:** Tipo isso eu colocaria essa trava mesmo.

**Vinicius Rodrigues:** О.

**Renan Santos:** Tá, dá para criar uma tesque assim já, tá? Acho que a solução é s é simples. Dá para verificar isso ali na na hora da step, né? que a gente já tem os dados da person lá tudo e acho que resolve melhor do que pedir o a informação pro cliente.

  
  

### **00:29:23**

  

**Renan Santos:** Porque pedir para informação pro cliente,

**Gustavo Bertolino:** M.

**Renan Santos:** vou ter que escolher qual componente vou colocar, tem que fazer outras coisas ali, tem que atrasar a a execução do do da validação do flex residência para depois o cliente colocar e a gente pede dados adicionais ou residência só lá depois de biometria, vai demorar, tipo, gera mais mais problemas pra gente. Acho que forçar o manual é uma opção melhor, tá?

**Ronaldo Dias:** B, acho que entra algo desse dessa linha também pra gente ver, tá? Então,

**Renan Santos:** Tá, esse dá para fazer antes do garantidor, tá? nesse formato de tese, se funciona, se enfim, acho que a gente concordou aqui. funciona. Dá para fazer antes que ele é mais simples, tá?

**Ronaldo Dias:** Eh,

**Renan Santos:** Pode puxar antes mesmo.

**Ronaldo Dias:** só que a estava falando do lead form review,

**Vinicius Rodrigues:** É dois pontos.

**Ronaldo Dias:** eu posso ter pegado a trad meio pela metade ali, não vi no detalhe. No lead form review não é só a questão do número, né? Falta mais informação, correto?

  
  

### **00:30:13**

  

**Renan Santos:** É só do número.

**Ronaldo Dias:** É número também.

**Renan Santos:** Eles pediram pra gente verificar se faltam outros dados. A gente falou assim, cara, a gente vai focar em outras coisas, vocês podem verificar por conta própria se falta outros dados ali, porque não eh eu falei, a gente passou lá o que é o que é obrigatório do tem que ser obrigatório do review. que vem do lad os que vem do Lform tem que vir do review também, só que eles acho que não atualizaram ainda, tá? Eu não cheguei acompanhar lá o a testa que eles criaram, mas a I ela pega solo ali logo em 7 dias, ela pegou casos de review também, pelo que eu vi.

**Vinicius Rodrigues:** Eu eu comparei o que veio daquisition para algumas lápis que o

**Ronaldo Dias:** Eh

**Mateus Alcova:** Eh,

**Vinicius Rodrigues:** Ronaldo passou versus eh lápis que veio do nosso form e a única informação que que faltava era o número. O resto tava tava clear.

**Ronaldo Dias:** É, é que aquelas que eu passei eram todas de B2B,

**Vinicius Rodrigues:** Ah,

**Ronaldo Dias:** elas não é nenhuma do LM Review.

  
  

### **00:31:02**

  

**Vinicius Rodrigues:** não necessariamente de review, né?

**Ronaldo Dias:** Eh,

**Vinicius Rodrigues:** Boa.

**Ronaldo Dias:** mas se pega o log que é no participant found lá, uma coisa assim,

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** no principal participant found e aí tinha 46 casos ontem. Aí lá nesse bolo tem o form review.

**Renan Santos:** É isso.

**Vinicius Rodrigues:** Ah,

**Renan Santos:** É isso. O não é 46 lees BB lá, é são 46 leads que vieram seu número. Todos eles vieram seu número e a ao Então,

**Ronaldo Dias:** Ah, então perfeito.

**Renan Santos:** eu acho que era, é, não cheguei a ver se era ou review ou B2B, não vi outros casos, tá? Mas é o problema mesmo. O problema é que se vem sem número, a gente bloqueia.

**Mateus Alcova:** Eh, galera, o que que seria esse lead form review?

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** Ele é um leitad form já tem uma ficha em há pouco tempo recente, eh, ele não preenche o lad, ele vai para uma área de login, né, que é o dashboard lá que a gente tem, pós login. Aí para ele seguir do dashboard, para ele seguir para alto, por exemplo, ele passa para um outro lad para atualizar alguns dados.

  
  

### **00:32:02**

  

**Renan Santos:** Aí o, pelo jeito, o endereço talvez seja um desses dados. Sei, não lembro lá o que que tem,

**Mateus Alcova:** Ah,

**Renan Santos:** mas ele pode trocar placa,

**Mateus Alcova:** entendi.

**Renan Santos:** por exemplo, ali, modificar um pouco ali,

**Mateus Alcova:** Caraca.

**Renan Santos:** porque ele vai criar um lead novo. Na estra antiga, a gente depois de 30 dias ele não revive mais o mesmo lead, ele sempre cria um novo. Aí o review é uma forma de aproveitar os dados. Ao invés dele alterar todos os dados de forme de novo, a gente deixa ele alterar só dados que faz mais sentido, que é mais comum ele quer alterar, né?

**Mateus Alcova:** Ah, entendi. Valeu, Renan. Então, parte sempre da dashboard para dashboard pro produto que ele escolher e atualização ali em

**Renan Santos:** É isso.

**Mateus Alcova:** tela mesmo.

**Renan Santos:** Normalmente o pessoal vem por litform, que é raramente um usuário faz login, né? Mas o litform joga pro login, login joga pro dashboard, dashboard quando o cliente quer vir para alto, antes de vir para alto, ele coloca esse litform de não é um volume tão grande assim, mas acontece bastante.

  
  

### **00:32:54**

  

**Mateus Alcova:** Valeu, cara.

**Vinicius Rodrigues:** Да.

**Renan Santos:** É,

**Vinicius Rodrigues:** Americana.

**Renan Santos:** eu falei que ia ficar pro pó Mas a gente já passou por um aqui e seguiu. Eu queria só ver a questão, eu acabei atrasando aqui, eh, individualmente, tá? Como é que vocês acham? Que que vocês acham que vai terminar primeiro assim? Porque eu entendo que a gente tá bem dividido e não tem muito que uma outra pessoa que tá com tema incremente no próximo, né? Por isso que eu falei da da gente dividir essa semana já os temas. Eh, então quem se liberar primeiro e a gente entender que, pô, não faz sentido se duplicar o trabalho ali, a gente já começa a puxar, retomar, né? Essa é a questão do garantidor, tá? Aí

**Mateus Alcova:** Boa. Eh, eu tô com uma última tesca aqui, eh, que é a parte da step de, eh, do comprovante de renda automático ali. É mais trazer as atualizações que eu já fiz o merge, né, do da Income Skip Validation, tá, Renan? Já tô acompanhando os casos em produção aqui, já tá atualizando.

  
  

### **00:33:54**

  

**Mateus Alcova:** E aí, fazendo uma PR disso aqui na agora assim, por agora eu já vou ficar livre, sabe?

**Vinicius Rodrigues:** Ô Mati, daí não valeria a pena você tentar focar no lab? Porque se gritos lab a gente não entrega renda, né?

**Mateus Alcova:** Concordo. É, eu deixei lá como sugestão, mas pô, beleza, podemos fechar isso sim, com certeza. Beleza. Tá. Então tem essa o Critas La para resolver e é rápido.

**Vinicius Rodrigues:** Mas mas acho que vai ser rápido e na sequência tu já é acho que lá vai ser tranquilo.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Mateus Alcova:** É exato.

**Renan Santos:** Boa.

**Vinicius Rodrigues:** É sim.

**Mateus Alcova:** Na sequência também desbloqueio.

**Renan Santos:** Beleza. Acho que então, Matin, finaliza isso e já começa a retomar um pouco garantidor, lembrar ali o que que ficou comente, onde a gente parou. que você é você que tinha começado ele lá, né?

**Mateus Alcova:** Sim.

**Renan Santos:** Então isso já acho que até facilita.

**Mateus Alcova:** Exato. É.

**Renan Santos:** Aí a gente vai o segundo que se liberar, acho que pega esse tema ali que a gente falou do do dos números, tá?

  
  

### **00:34:44**

  

**Renan Santos:** Ou vocês entenderem que é fácil porque vocês estão com problema de token.

**Mateus Alcova:** Kom.

**Vinicius Rodrigues:** Ja.

**Renan Santos:** Eh,

**Marcelo Rodrigues (Marcelinho):** Eu tenho bastante

**Renan Santos:** eu ainda tenho porque eu uso menos que vocês. Provavelmente eu tô impactado pelo menos.

**Marcelo Rodrigues (Marcelinho):** também.

**Renan Santos:** Me passa o que que o que que vocês acham que seria uma proposta ali que eu jogo paraa Ia e faz para ela criar. Qualquer coisa eu passo para para vocês aí o a história depois que ela criou.

**Gustavo Bertolino:** Так.

**Renan Santos:** Só para vocês darem uma olhada. Acho que isso é o melhor caminho e eu vou aqui, cara. Tem problema? Tô agora. E tô tô conseguindo, deixei meio organizado aqui. Eu consigo rodar o Harness a parte ignorando. E eu e assim, eu fiz uma skill que ignora quando o Harness dá uma baqueada, tá?

**Mateus Alcova:** M.

**Renan Santos:** Não, porque eu, enfim, não acho que acho que eu não sou cobrado de usar o hard 100%, então tem temos essa vantagem, mas enfim, tô usando ele, só que se ele trava em alguma coisa,

  
  

### **00:35:27**

  

**Marcelo Rodrigues (Marcelinho):** É sim. Sei que não sabe.

**Renan Santos:** é aí eu eu não sou eu não queria,

**Mateus Alcova:** H

**Renan Santos:** cara. Eu resisti muito a ficar subindo tesque porque a você é sempre punido por ser muito proativo, né? Então, eh, daqui a pouco a galera vai cobrar, falou: "Ó, por que que você parou de subtesque lá?" Semana passada subiu bastante, agora parou. talvez chega essa mensagem, enfim, me manda ali. Cara, não, não é, não é essa parte que faço. É, eu faço bloqueio de trava mesmo. Tipo, para mim, eu fui rodar, ela descobre e falhou porque que ele não conseguiu criar um arquivo de descob, que eu acho estranhíssimo, tem que ficar criando arquivo para ele guardar a memória dele, mas enfim, ele não conseguiu criar o arquivo. É, p\*\*\*\*,

**Marcelo Rodrigues (Marcelinho):** Não, mas acho que é problema local.

**Renan Santos:** eu não fui isso.

**Marcelo Rodrigues (Marcelinho):** Sabe o que aconteceu comigo algumas vezes? Eu eu peço pro Cláudio mesmo, falei: "Cláudio, resolva os problemas aí, remova tudo que não for do frame".

  
  

### **00:36:17**

  

**Marcelo Rodrigues (Marcelinho):** Ele foi lá e ele tiou um monte de coisa que não era do frame, era coisa antiga. Aí ele tirou as travas e voltou a funcionar.

**Renan Santos:** É, mas eu peguei um projeto que o projeto não tinha uma pasta específica que se não tiver o hard não funciona. Tá, eu não vou botar pasta no projeto, ficarendo documentação. Falei: "Cara, ignora. Vamos, era para trocar uma link, cara. Era do autorization. Se eu fosse no KitHub no Autorization e trocasse em 10 minutos eu resolvia.

**Marcelo Rodrigues (Marcelinho):** Той

**Renan Santos:** Só que, pô, eu queria testar o trê o sistema do da skill lá, sabe? Eh, e aí que eu falei, são tes menos menos importantes. Eu, mas eu falei isso com Aurélio lá no no presencial na último no último que eu fui, eu falei para ele, falei: "p\*\*\*\*, para eu para eu trocar uma linha de código, eu tenho que rodar, gastar um monte de token ali com o IA, tipo, para poder marcar que a IA fez. Ele não, se for simples, você pode lá e fazer na mão." Só que eu falei,

  
  

### **00:37:03**

  

**Renan Santos:** pô, eu falei para ele, mas isso não é você,

**Marcelo Rodrigues (Marcelinho):** alinhado mesmo.

**Renan Santos:** Orel. Eu falei para ele,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** isso não é você, Orel. É, é todo mundo, é você? aqui você entendo aqui. Beleza.

**Mateus Alcova:** Não,

**Renan Santos:** Mas é todo mundo,

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** mas se o herner está instalado na sua máquina,

**Renan Santos:** cara. Porque tem

**Mateus Alcova:** o SH vai executar e vai barrar, falar: "Opa, PR não pode ser criada fora do Harness".

**Marcelo Rodrigues (Marcelinho):** é, é verdade.

**Mateus Alcova:** É isso aí.

**Marcelo Rodrigues (Marcelinho):** P

**Mateus Alcova:** Você tem que desinstalar o Harness e fazer a PR, entendeu? Brincadeira.

**Renan Santos:** não duvido que a gente chegue lá, mas eh para coisas mais simples,

**Mateus Alcova:** M.

**Renan Santos:** eu acho que ele é uma um bazuca para matar a formiga, sabe? É, eu preciso trocar uma linha, não faz sentido fazer pelo hard. Ah, mas você tem o as os separadinhos, né, para escolher só o que eu quero.

  
  

### **00:37:41**

  

**Renan Santos:** Ele é assim, cara, para eu poder usar o hard, eu tenho que fazer um cover, porque a tes tem que ter o detalhamento, então já vou gastar ali, tipo, eh, é muito exagerado assim para algumas coisas, mas porque, por isso que eu falo, pro que vocês fazem, cara, faz sentido. a maioria das tes que planejar, pegar um contexto amplo, implementar ali, faz bastante sentido o esqueminha lá de discover, porque tem o clío, enfim, eh, para algumas alterações boas pontuais talvez não faça sentido, mas em algum momento a gente chega no no hard slide, por exemplo, um hard slide aqui que é para umas sei lá, operações de menos de trains, linhas de código. Pô, tomei muito tempo para vocês aí. Eh, eu vou pular pra próxima ali. Qualquer coisa se precisarem então aqui. Mas acho que ficamos assim então mat finalizando. Segue pra PR pra pron garantidor.

**Mateus Alcova:** Vou pro backofice ali, para análise. Pode deixar.

**Renan Santos:** Vai pro Garantidor e amanhã daí a gente vê quem que tá mais próximo de se liberar também para puxar essa alteração com número aí.

  
  

### **00:38:37**

  

**Renan Santos:** Ou se eu não conseguir fazer hoje, tá? Se eu conseguir colocar aqui alguma coisa no radar para fazer hoje,

**Mateus Alcova:** Okay.

**Renan Santos:** eu faço

**Marcelo Rodrigues (Marcelinho):** Mas se precisarem de apoio também, meus tokens são praticamente infinitos lá que eu tinha aquela outra conta lá.

**Renan Santos:** Opa, vou precisar então porque não

**Gustavo Bertolino:** É, talvez eu te chame,

**Marcelo Rodrigues (Marcelinho):** É brava.

**Gustavo Bertolino:** então pra gente vou dar umas rodadas aqui.

**Marcelo Rodrigues (Marcelinho):** Cinco vezes mais.

**Gustavo Bertolino:** aqui, ó.

**Renan Santos:** preciso fazer umas análises pesada aí

**Marcelo Rodrigues (Marcelinho):** É, a gente faz um p Cara, vol aqui mesmo Okay.

**Renan Santos:** Boa.

**Gustavo Bertolino:** Boa.

**Renan Santos:** Valeu,

**Gustavo Bertolino:** Eh,

**Renan Santos:** galera.

**Gustavo Bertolino:** eu tenho o póst dele lá sobre o apontamento ali do Mateus.

**Mateus Alcova:** Ah, é verdade. Что?

**Gustavo Bertolino:** Eh, então, Mateus, você falou que na edição, eh, deveria segurar ali a edição quando tiver rodando ali a análise de renda, né, ou uma coleta de renda, mas só que a edição que eu vou pregar ali no backoffice, ela vai justamente eh iniciar uma nova cadeia, né, de de de validação e coleta de comprovante de renda.

  
  

### **00:39:31**

  

**Gustavo Bertolino:** Então, se tiver rodando mapalmente, eh, a coleta, ela vai ela, o workador, ela vai, ele vai cancelar essa coleta atual e vai startar a cadeia do zero.

**Marcelo Rodrigues (Marcelinho):** Ja.

**Gustavo Bertolino:** E se tiver uma validação automática rodando, ele vai esperar, vai aguardar essa validação rodar e aí vai iniciar uma cadeia de novo. Então assim, eh, não precisa ter uma trava ali para dizer que se a se a edição estiver ocorrendo no momento que que eu, que estiver ocorrendo uma validação, coleta de renda, eh não deveria ocorrer essa edição. Na verdade, é ao contrário. Se se ocorrer uma edição nesse momento de coleta ou validação de renda rodando, essa edição precisa mandar um sinal de novo pro orquestrador para ele gerar uma nova cadeia, entendeu?

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Então,

**Mateus Alcova:** Tá legal,

**Marcelo Rodrigues (Marcelinho):** mais ou menos,

**Mateus Alcova:** c\*\*\*\*\*\*.

**Marcelo Rodrigues (Marcelinho):** mais ou menos. G. Tem que tomar cuidado com isso. Lembra que a gente falou do skip? Se ele tiver no collecting, ele tem que encerrar, cancelar o collecting e reabrir.

  
  

### **00:40:27**

  

**Gustavo Bertolino:** Isso. E reabrir o skip,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Gustavo Bertolino:** reabrir dois,

**Marcelo Rodrigues (Marcelinho):** reabri skip.

**Gustavo Bertolino:** reabrir a cadeia a partir do skip,

**Marcelo Rodrigues (Marcelinho):** Aia toda.

**Gustavo Bertolino:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** Dá para pôr parte.

**Marcelo Rodrigues (Marcelinho):** Mas é imediato. Você não pode esperar o cliente fazer um piloto de alguma coisa para seguir.

**Gustavo Bertolino:** Isso é no na coleta.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** Esse esse esse corte, essa interrupção é imediata. É só nos automáticos que eu espero rodar.

**Marcelo Rodrigues (Marcelinho):** boa.

**Gustavo Bertolino:** Ah, beleza. Eu tenho um sinal novo, então ele inicia do zero,

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Gustavo Bertolino:** entendeu?

**Mateus Alcova:** Ah, maravilha.

**Marcelo Rodrigues (Marcelinho):** Boa. Pô,

**Mateus Alcova:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** isso é minha.

**Gustavo Bertolino:** Então,

**Mateus Alcova:** Bom,

**Gustavo Bertolino:** tipo,

**Mateus Alcova:** respondido.

**Gustavo Bertolino:** eu respondi respondi o comentário lá também para ficar registrado o Mateus.

**Marcelo Rodrigues (Marcelinho):** Hum.

**Mateus Alcova:** Aham. Beleza, cara.

**Gustavo Bertolino:** Aí,

**Mateus Alcova:** Fechou.

**Gustavo Bertolino:** quanto ao PR lá do orquestrador, se puderem dar uma olhada, eu só tô fazendo ali o eh os as análises daqueles apontamentos do arquivo de pressure test, tá?

  
  

### **00:41:12**

  

**Gustavo Bertolino:** Mas assim, os os demais eh pontos ali, a parte mais crítica do workflow, não tem nenhum apontamento ali do do Kbot, pelo que eu vi, e tem as validações que eu vi que eu fiz via DOM dos cenários. Então, eh, se puderem dar uma olhada no PRD orquestrador também, para mim é importante. Eh, vai subir apenas, eh, stage on, então não tem nada subindo em prod. É mais para já adiantar essa parte do código ali pra cadeia nova de vinda, tá?

**Vinicius Rodrigues:** Beleza. Eu também tenho um pós eh para falar sobre um gap que eu que eu me toquei aqui sobre a LAP referenciar a renda, que que a gente combinou.

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Vinicius Rodrigues:** No. de que quando a LAP nascer, ela já nasce referencia, já nasce com uma com um ponteiro para renda informada, que é aquela renda que a gente acabou de criar na person. Eh, que que a gente esperava na sequência? Vai ter a vai ter a confirmação de renda. Aí ele troca o ponteiro para para apontar pra renda confirmada.

  
  

### **00:42:20**

  

**Vinicius Rodrigues:** E aí no proposal fica fácil, porque no proposal basta eu olhar, eh, eu pegar a renda que a LAP tá referenciando sempre. Beleza? Não precisa fazer um ou outro, é a LAP que já tá referenciando pra renda que deve ser usada. E aí tem um fallback que é porque que tem como vai, como já tem lápis em em voa ali, ainda precisa fazer como é hoje, que é pegar a primeira renda que encontra lá. Eh, o problema é um um lead, a uma lapenda informada e essa renda informada pode mudar antes de da confirmação. Então, eh, que que eu tava que que eu tinha planejado que eu só vou precisar fazer o syc de renda só na só na confirmada. Toda vez que confirmar, eu tenho que autorar ponteiro. Porém, vai, porém tem um intervalo de tempo ali que eu também preciso fazer a mesma coisa paraa informada, porque senão eu fico eh a lápid vai apontar paraa renda defasada, né, antes da antes da confirmação. Então, qual que é o cenário? Você cria a LAP, você altera a renda informada e só depois confirma.

  
  

### **00:43:30**

  

**Vinicius Rodrigues:** Eu a gente não tava planejando esse esse ponto do meio aqui, que é eh ter uma renda informada antes da confirmada. E qual que é o problema maior? A gente vai ter que ter um mecanismo para lá para saber se deve sobrescrever aquele valor, que é eu só devo sobrescrever esse valor da Lap se for eh se a renda que a LAAP aponta hoje é uma renda informada. Mas se for uma uma renda confirmada, não posso sobrescrever com uma renda informada.

**Marcelo Rodrigues (Marcelinho):** Não,

**Vinicius Rodrigues:** Então vamos. Ficou,

**Marcelo Rodrigues (Marcelinho):** mas não,

**Vinicius Rodrigues:** ficou confuso, né?

**Marcelo Rodrigues (Marcelinho):** mas acho que não precisar de tudo isso,

**Vinicius Rodrigues:** Mas

**Marcelo Rodrigues (Marcelinho):** Vini, porque a r formada que interessa pra gente é só aumento que cria lápis, certo? Depois é só a gente pegar confirmada.

**Vinicius Rodrigues:** beleza, mas e as simulações? E e se e se alterar a renda do do cliente antes antes da confirmação?

**Gustavo Bertolino:** vai trigar de novo o fluxo de de validação de renda,

**Marcelo Rodrigues (Marcelinho):** Então,

**Gustavo Bertolino:** né?

  
  

### **00:44:21**

  

**Marcelo Rodrigues (Marcelinho):** então enquanto não validar, eu tô com a oferta antiga que eu mostrei pro cliente. Ele não vê nenhuma mudança na oferta.

**Vinicius Rodrigues:** Tá.

**Marcelo Rodrigues (Marcelinho):** Se ele continuar consultando, ele continua lendo a coisa velha, antiga, que eu vou rodar a análise.

**Vinicius Rodrigues:** Me

**Marcelo Rodrigues (Marcelinho):** É como se assim, eu só mudo realmente se eu confirmar que não falou, só depois de confirmar que eu vou para uma nova ou se algum problema no meio do caminho.

**Vinicius Rodrigues:** não, então eu tava eh meu problema que eu tava imaginando era não, mas beleza. A a antes de toda oferta que a gente mostra pro cliente antes de confirmar é uma oferta não garantida. A gente não vai garantir essa oferta até o fim da proposta. até o fim,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Vinicius Rodrigues:** porque ainda não cri uma renda.

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Vinicius Rodrigues:** Então o Pior que pode acontecer é ele vai ver a tela de oferta com a renda, a renda, a renda inicial.

**Gustavo Bertolino:** Mhm.

**Vinicius Rodrigues:** Nesse meu tempo, o comercial alterou a renda antes, antes, antes da confirmação, tá?

  
  

### **00:45:09**

  

**Vinicius Rodrigues:** Antes da, antes da de formalização, analisar, vamos pior pensar o pior cenário que é uma análise manual. Eh, comercial alterou a renda. Ah, não vai ter mudança na tela de oferta porque a gente ainda tá apontando paraa renda informada antiga e

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** vai ficar e vai ficar assim, independente do número de atualizações, até que uma renda confirmada seja até que até que uma renda seja confirmada. Então, tudo bem para vocês assim ter esse

**Marcelo Rodrigues (Marcelinho):** É, é que assim, a única coisa ruim é que eles não vão ter na tela quanto que ficaria com essa renda confirmada, né? Me confirma a renda aqui. Então, acho que vale só a gente voltar com eles para combinar isso,

**Vinicius Rodrigues:** mas o É.

**Marcelo Rodrigues (Marcelinho):** eh,

**Vinicius Rodrigues:** Aham.

**Marcelo Rodrigues (Marcelinho):** porque, tipo, ele não confirmou, né? A última renda confirmada dele é aquela.

**Vinicius Rodrigues:** Eh, então,

**Marcelo Rodrigues (Marcelinho):** Se você quer aumentar a renda,

**Vinicius Rodrigues:** bom ponto.

**Marcelo Rodrigues (Marcelinho):** eu vou ter que passar a análise de crédito lá de novo para ver.

  
  

### **00:45:57**

  

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** Pera aí, realmente é. Ah, não, realmente é. Se ele falar, não, não aceito. Se eu ainda não aceito, você volta pra coisa antiga, entendeu?

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Tô nem ter

**Gustavo Bertolino:** mas por exemplo, você trazendo seu cenário eh aqui mais pro detalhe, V, você falou: "Ó, o cliente chegou ali na etapa de escolha da proposta, certo? Então,

**Vinicius Rodrigues:** Beleza,

**Gustavo Bertolino:** ele tá ali na tela,

**Vinicius Rodrigues:** beleza.

**Gustavo Bertolino:** ele tá com a renda informada apenas. Aí, nesse meio,

**Vinicius Rodrigues:** Tá certo.

**Gustavo Bertolino:** nesse meio tempo em paralelo, eh, o, eh,

**Vinicius Rodrigues:** O comercial alterou a renda.

**Gustavo Bertolino:** o comercial vai lá e altera essa renda informada. No que ele altera essa renda informada,

**Vinicius Rodrigues:** Aham.

**Gustavo Bertolino:** vai disparar toda a cadeia lá de validação de renda. E uma das uma das etapas,

**Vinicius Rodrigues:** Beleza.

**Gustavo Bertolino:** inclusive, é cancelar o o proposal choice atual. Depois que essa cadeia rodar ali e chegar nessa etapa de proposal play e proposal choice, então o que tiver rodando atual, atualmente vai ser cancelado e aí vai gerar um step novo ali de proposal choice com

  
  

### **00:46:54**

  

**Vinicius Rodrigues:** Mas aí, mas a oferta continua a mesma, porque ela ainda, ela ainda, a Lápis só conhece a Rena Informada até então.

**Marcelo Rodrigues (Marcelinho):** É o só pode depois de confirmando.

**Vinicius Rodrigues:** Pens isso não. Proposal choice a gente apresenta com a renda informada inicialmente em em paralelo,

**Marcelo Rodrigues (Marcelinho):** Isso. Formada inicialmente.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Tela de oferta.

**Marcelo Rodrigues (Marcelinho):** Mas se alterar a renda,

**Vinicius Rodrigues:** Isso. Exato.

**Marcelo Rodrigues (Marcelinho):** se alterar a renda primeiro você valida para depois você mandar o propósito choice de novo.

**Vinicius Rodrigues:** Valida.

**Marcelo Rodrigues (Marcelinho):** É, primeiro você valida renda rodit validation lá para

**Gustavo Bertolino:** Isso vai validar a renda e depois vai abrir os os steps de de proposta ali de de

**Marcelo Rodrigues (Marcelinho):** depois.

**Vinicius Rodrigues:** Boa. Ah,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** boa.

**Gustavo Bertolino:** proposal plan e proposal choice.

**Vinicius Rodrigues:** Isso. Aham.

**Gustavo Bertolino:** Então é sequencial, tá?

**Marcelo Rodrigues (Marcelinho):** Sol

**Vinicius Rodrigues:** Não, boa.

**Gustavo Bertolino:** Vem naquela ideia de ser uma cadeia única com a sequência mesmo eh eh nessa

  
  

### **00:47:35**

  

**Mateus Alcova:** Ja.

**Gustavo Bertolino:** ordem, sabe?

**Vinicius Rodrigues:** Ah, legal. Então, então isso isso vai resolver o nosso gap, porque hoje originalmente a eh a gente a gente eh em paralelo, né, a gente abre a tela de oferta e em paralelo a gente tá fazendo as as análises aqui, skip.

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** eh anális automático,

**Gustavo Bertolino:** Sim.

**Vinicius Rodrigues:** mas então ele ele já viu a tela de oferta, mas quando entendi que quando eu uma edição, isso vai mudar. A gente só vai só vai apresentar a tela de oferta depois que tiver depois que depois que tiver a renda confirmada,

**Gustavo Bertolino:** Sim,

**Vinicius Rodrigues:** porque perceba que a gente a gente vai levar a tela de oferta lá para lá pro final,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Gustavo Bertolino:** deixa

**Vinicius Rodrigues:** pensando no pior cenário, né, que é análise manual de renda.

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** A gente levou a tela de oferta lá para depois da confirmação.

**Marcelo Rodrigues (Marcelinho):** mas a gente não pode ofertar uma coisa que não tá garantida, né? Senão ele vai tirar o print lá e vai falar:

  
  

### **00:48:22**

  

**Vinicius Rodrigues:** Então a gente faz isso.

**Marcelo Rodrigues (Marcelinho):** "Olha,

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** tá zoado isso aqui".

**Vinicius Rodrigues:** mas a gente faz isso hoje no início.

**Marcelo Rodrigues (Marcelinho):** Então, mas no início com a renda informada,

**Vinicius Rodrigues:** Hoje a correndo informado.

**Marcelo Rodrigues (Marcelinho):** ele informa no leforme é tanto.

**Gustavo Bertolino:** Isso é agora é com a cadeia de refluxo ali,

**Marcelo Rodrigues (Marcelinho):** Ah, então para esse tanto, beleza. Isso aqui.

**Gustavo Bertolino:** isso muda, porque assim, aí a validação de renda vai rodar primeiro. primeiro e depois vai ter a janela ali de tempo.

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** Preciso até mudar essa janela para um tempo maior, que é o que eu tinha conversado com o Marcelinho, 5 minutos ali.

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** E aí uma vez que isso que esse tempo aqui passou, ele rodou a análise de renda toda. Então assim, toda essa cadeia aqui vai rodar primeiro. Aí depois, passar esse tempo, aí ele vai abrir diretamente proposal plane, proposal choice ou vai abrir primeiro a reanálise de crédito se se a situação do profissional mudar, né?

  
  

### **00:49:08**

  

**Vinicius Rodrigues:** Ah, não. Boa. Tranquilo.

**Gustavo Bertolino:** Mas se não ele vai reabrir diretamente pro pal choice,

**Vinicius Rodrigues:** Ah, não. Boa,

**Gustavo Bertolino:** tá?

**Vinicius Rodrigues:** boa. Legal.

**Mateus Alcova:** Pera aí,

**Vinicius Rodrigues:** Isso,

**Mateus Alcova:** pera aí.

**Vinicius Rodrigues:** isso. Não,

**Mateus Alcova:** Foi mal.

**Vinicius Rodrigues:** vai lá,

**Mateus Alcova:** Eh,

**Vinicius Rodrigues:** vai lá, vai lá.

**Mateus Alcova:** eh, a income skip validations, eh, não reabriria daí reabria.

**Gustavo Bertolino:** Não reabriria

**Mateus Alcova:** Ah, tá validação ali, né? Desculpa, entendi.

**Vinicius Rodrigues:** Boa,

**Mateus Alcova:** Tá.

**Vinicius Rodrigues:** gente.

**Mateus Alcova:** Isenção, né?

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** Is

**Mateus Alcova:** Validação da da renda. Isção. Isção.

**Gustavo Bertolino:** isso. Ô Mateus aqui tá eh incluído tudo, tá? desde o step de skip, que reabre ali a análise de isenção de renda até os os steps subsequentes ali de de variação validação de renda.

**Marcelo Rodrigues (Marcelinho):** Então, Vini, eu acho que a nuance da coisa é o quê? No caminho feliz ideal, a ideia, o ideal mesmo seria sempre a gente validar a renda e mostrar a proposta pronta.

  
  

### **00:49:57**

  

**Marcelo Rodrigues (Marcelinho):** Só que aí a gente quer evitar atrito, né? Pô,

**Vinicius Rodrigues:** Sim,

**Marcelo Rodrigues (Marcelinho):** não vou pedir documento para ele e tal.

**Vinicius Rodrigues:** sim.

**Marcelo Rodrigues (Marcelinho):** Então a gente mostra logo a oferta e põe. Só que aí eu entendo que, ah, alterou, eu quero complementar uma renda. Tá, então me mostra, me prova aí a renda que você tem.

**Vinicius Rodrigues:** Boa. Perfeito.

**Marcelo Rodrigues (Marcelinho):** Ele vai provar. Aí, nesse ponto, eu acho que só para que que a gente vai mostrar um negócio, tipo, a renda dele é aquela,

**Vinicius Rodrigues:** Sim,

**Marcelo Rodrigues (Marcelinho):** ele não vai mudar,

**Vinicius Rodrigues:** sim.

**Marcelo Rodrigues (Marcelinho):** né,

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** por causa do

**Vinicius Rodrigues:** acho que acho que meu ponto não é nem que não é nem que eu quero mostrar eh atualizado. É se tudo bem.

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** eh, mostrar desatualizado, mas pelo jeito não vai nem mostrar, né?

**Marcelo Rodrigues (Marcelinho):** Isso mostrou antigo,

**Vinicius Rodrigues:** Porque quando editar já vai eh já vai.

**Marcelo Rodrigues (Marcelinho):** né?

  
  

### **00:50:34**

  

**Vinicius Rodrigues:** Mas aí vem, deixa eu fazer uma pergunta. Como a gente tá levando a tela de oferta lá pro final, eh eh eh isso significa que a LAAP vai ficar por um tempo sem uma escolha de oferta, correto? Porque pode ser que pode ser que a a a tela de a step de oferta foi cancelada, porque houve houve uma edição de comercial e aí aí a tela de oferta só vai ser reibida novamente. Depois que ele comprovar, nesse meio tempo tem gente trabalhando aqui em outras vertentes,

**Marcelo Rodrigues (Marcelinho):** Isso. Угуm.

**Vinicius Rodrigues:** né? Tem identidade, residência, tem um comercial vendo a tela como um todo. Hoje eles já estão acostumados a ver a tela com a com uma oferta selecionada. Eh, já tem já tem uma noção do que quando o cliente quer. Eh, tem vai a gente tem será que a gente tem será que tem algum efeito colateral de potencialmente agora a gente a gente tem um leite que vai passar um um bom tempo na esteira. sem uma sem uma sem essa escolha prévia da oferta.

  
  

### **00:51:32**

  

**Gustavo Bertolino:** É, eu acho aqui.

**Marcelo Rodrigues (Marcelinho):** as decisões tinham que ser individuais,

**Vinicius Rodrigues:** Entendi.

**Marcelo Rodrigues (Marcelinho):** tipo, sabe, o pessoal precisa, eu entendo esse aut tua preocupação,

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** mas eu acho que assim, a galera precisa parar de atuar como na esteira antiga, galera. Esquece, a esteira nova é diferente. Agora você valida aquilo.

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** Se a proposta é validar aquele pedacinho, você vai olhar isso, não vai olhar a operação como um todo,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** a gente começar a tirar.

**Gustavo Bertolino:** é, eu entendo que tem que forçar esse cancelado mesmo.

**Vinicius Rodrigues:** Ah.

**Gustavo Bertolino:** a a tela ali de oferta vai ficar com eh sem

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** mostrar nenhuma oferta ali porque tá em status canceled. E aí quando tiver de novo uma reabertura do do proposal plan, proposal choice, aí essa tela vai reabrir tanto pro pro comercial como pro cliente, né?

**Vinicius Rodrigues:** Ah, boa. Feito.

**Gustavo Bertolino:** Eu acho que tem que forçar pro sistema conseguir andar de maneira automática, eh, de maneira viável, né?

  
  

### **00:52:23**

  

**Mateus Alcova:** E eu acho que os steps eh de proposal choice ali pro comercial, só que vai ficar pend ali talvez, né, Nego? Eh, lá na na no que o o comercial atua.

**Gustavo Bertolino:** Vai ficar,

**Vinicius Rodrigues:** Cancelada,

**Gustavo Bertolino:** vai ficar cancelado.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Não cancelado.

**Mateus Alcova:** Cancelado.

**Gustavo Bertolino:** Não vai pende.

**Mateus Alcova:** É, desculpa, é cancelado,

**Gustavo Bertolino:** É.

**Mateus Alcova:** né? Eh, mas eu acho que em outras regiões do backoffice ali, na Lap eles olham muito pra proposta que está na Lap, né? Então, aquilo lá, isso você não vai remover, né, Go? Ou vai?

**Vinicius Rodrigues:** Qual proposta? É, não vai ter proposta, né? O cliente não vai escolher proposta. Antes, antes de ter, antes dele escolher, ele entrou em contato com o comercial. O comercial alterou a renda, cancelou a a tarefa de escolha de oferta,

**Mateus Alcova:** Ah, tá. Não vai ter proposta ainda. Desculpa.

**Vinicius Rodrigues:** não vai ter proposta escolhida,

**Mateus Alcova:** Entendi.

**Vinicius Rodrigues:** vai ter valor máximo liberado,

**Mateus Alcova:** Escolhida.

  
  

### **00:53:04**

  

**Mateus Alcova:** Entendi.

**Vinicius Rodrigues:** mas não vai ter proposta escolhida.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** Perfeito. Entendi. Agora, eh, achava que o o seu contexto era o seu exemplo era usuário que avançou. Aí depois ele teve uma edição ali,

**Vinicius Rodrigues:** Boa.

**Mateus Alcova:** né?

**Vinicius Rodrigues:** Não,

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** esse é o cara que já no início ali já não gostou da oferta, já entrou em contato com o consultor e aí já houve uma alteração.

**Mateus Alcova:** Perfeito, pedir.

**Vinicius Rodrigues:** Aí aí eh um ponto importante, tá? É ver como que as telas do backoffice se eh se comportam sem a com a ausência da da oferta, tá? A gente tinha alguns problemas, por exemplo, de quando não calculava muito bem o valor máximo liberado, a tela quebrava. do nada, porque tipo, tava preparado para receber informação, ele não sabia agir sem a informação. Então, tenta passar pelo backofice todo sem a oferta para ver se não vai quebrar para um outro contexto que nem tem nada a ver com com garantia, com com oferta, com com renda, né?

  
  

### **00:53:55**

  

**Gustavo Bertolino:** Boa.

**Marcelo Rodrigues (Marcelinho):** Mas a oferta vai ter,

**Gustavo Bertolino:** É Bem importante esse ponto.

**Marcelo Rodrigues (Marcelinho):** né? Só o step vai tá cancel.

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Vinicius Rodrigues:** não. Não, o cara não selecionou a oferta, cancelou antes. Cancelou a Step antes dele selecionar.

**Marcelo Rodrigues (Marcelinho):** antes dele selecionar. Entendi.

**Vinicius Rodrigues:** É o pior,

**Marcelo Rodrigues (Marcelinho):** O problema vai ser.

**Vinicius Rodrigues:** a gente tá falando do pior caso aqui possível, né, que é o cara que entrou em contato logo no início, viu a tela de oferta, não gostou do que viu,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Vinicius Rodrigues:** já entrou em contato.

**Marcelo Rodrigues (Marcelinho):** Mas aí a gente não vai rodar nem customer ainda. A gente vai travar, né?

**Gustavo Bertolino:** A gente trava.

**Vinicius Rodrigues:** Que noj

**Gustavo Bertolino:** É a cadeia, porque a cadeia tá em andamento ali, né?

**Marcelo Rodrigues (Marcelinho):** Eu acho que o problema era depois, não era? no customer ali pra frente que dava quando ele não selecionava.

**Vinicius Rodrigues:** custom.

**Marcelo Rodrigues (Marcelinho):** É, se ele não selecionar a oferta assim, tipo, que eu lembro que tinha alguma tela mesmo que quebrava se não selecionava oferta,

  
  

### **00:54:39**

  

**Vinicius Rodrigues:** Ah, boa. É,

**Marcelo Rodrigues (Marcelinho):** mas eu acho que era lá pra frente, não era no sei se era proposal choice, o que que é no parece pro review, mas vale testar.

**Vinicius Rodrigues:** boa. É,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Vinicius Rodrigues:** várias para passar.

**Marcelo Rodrigues (Marcelinho):** que que vocês acham da gente fazer uma conversa com o time do comercial para repassar a solução,

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** falar vai ficar desse jeito que aí se eles apontam alguma coisa,

**Gustavo Bertolino:** Ah, sim.

**Vinicius Rodrigues:** acho importante.

**Gustavo Bertolino:** É.

**Vinicius Rodrigues:** É.

**Gustavo Bertolino:** Nossa, vou

**Marcelo Rodrigues (Marcelinho):** quebra a gente de novo, porque a saiu lá o item na retro.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** Vamos tentar encaixar.

**Mateus Alcova:** É uma boa mesmo.

**Marcelo Rodrigues (Marcelinho):** Vamos ver se dá para hoje conversar.

**Gustavo Bertolino:** eh eu vou fazer um checklist assim,

**Mateus Alcova:** F.

**Gustavo Bertolino:** um plano de rollout certinho, igual fiz para outros para outras entregas ali num passado recente, para deixar isso bem esmiuçado, sabe? Que assim,

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** ó, a o a ramificação de cenários,

  
  

### **00:55:21**

  

**Mateus Alcova:** Ть.

**Gustavo Bertolino:** cara, é é bem alta assim,

**Marcelo Rodrigues (Marcelinho):** Так.

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** Uhum. Boa. Outra preocupação, a gente tá falando aqui do do comportamento no canal web, né? Eh,

**Marcelo Rodrigues (Marcelinho):** Importante

**Vinicius Rodrigues:** como fica a Iá nesse nesse nesse cenário aí, nesse cenário de que a gente levou tela de oferta lá pro final depois da comprovação? Tem impacto?

**Marcelo Rodrigues (Marcelinho):** vai ter porque todo momento ele tá consultando, perguntando para Iá e ela tá falando a proposta antiga, né? Não sei se tá claro para ele porque,

**Vinicius Rodrigues:** Boa,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** ó, tem algo pendente

**Vinicius Rodrigues:** boa. Aí, nesse caso, de fato, ele vai ver a proposta antiga, porque a LAAP tá referenciando ainda pra renda inicialmente informada, né?

**Marcelo Rodrigues (Marcelinho):** isso. É, tua proposta é essa aqui a princípio, mas ela não vai falar assim: "Olha, estamos avaliando a possibilidade de aumento". Seria interessante se ela falasse isso,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** né? se ela identifica que, sei lá,

  
  

### **00:56:14**

  

**Vinicius Rodrigues:** Mas aí aí tem um ponto um ponto importante,

**Marcelo Rodrigues (Marcelinho):** de alguma forma o step tá cancelando.

**Vinicius Rodrigues:** né? Se ele já, se ele já tá com se, se o comercial alterou a renda, significa que ele já tava em contato comercial. Ainda tem chance desse lead ainda conversar com a Iá, mesmo depois de já ter o primeiro contato com comercial,

**Marcelo Rodrigues (Marcelinho):** É, acho que ele não,

**Vinicius Rodrigues:** nãoé? Uma vez transbordado, é, é sempre com comercial, né? Carteriza ali.

**Marcelo Rodrigues (Marcelinho):** eu acho que sim. É, nessa conversa vale envolver o Víor aqui.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** Vou ver se eles têm um horário. Acho que será que uma meia hora resolve isso aí?

**Gustavo Bertolino:** Perfekt.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** Meio polêmico.

**Vinicius Rodrigues:** Não, aquela meia hora que vira uma, né?

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** É saudável,

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** pô. Tranquilo.

**Vinicius Rodrigues:** Super boa. Gente, então, meu gap tá resolvido aí. Eh,

**Mateus Alcova:** Boa,

**Vinicius Rodrigues:** eu tava,

  
  

### **00:56:55**

  

**Mateus Alcova:** Vin.

**Vinicius Rodrigues:** pô, cara,

**Mateus Alcova:** Legal.

**Vinicius Rodrigues:** quando eu lembrei disso, eu falei: "p\*\*\* m\*\*\*\*, hein? Okay.

**Mateus Alcova:** Ja.

**Marcelo Rodrigues (Marcelinho):** Mas de volta planejamento.

**Mateus Alcova:** Eh,

**Vinicius Rodrigues:** Que saca.

**Gustavo Bertolino:** Ó, tem um tem um outro ponto que é um possível furo ali também que eu acredito ser acredito que vai ficar como técnico ali no backofice, que é o seguinte, quando ele Quando é atualizado a renda,

**Vinicius Rodrigues:** Mum.

**Gustavo Bertolino:** é emitir é feito e o o passo seguinte é justamente emitir ali o step de sinal, né? step de data collect collecting como sinal de alteração,

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** mas pode ocorrer de de esse fluxo alterar a renda, mas o step falhar.

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** Então assim, nos outros fluxos lá de residência e dados pessoais, eu entendi que esse risco foi meio que comprado, porque assim, a gente tem essa esse fluxo transacional, mas a gente não tem uma a gente não tem esses esses essa sequência numa transação única.

**Vinicius Rodrigues:** Mas é.

**Gustavo Bertolino:** Então assim,

**Vinicius Rodrigues:** Aham.

**Gustavo Bertolino:** é difícil de acontecer, tá?

  
  

### **00:57:52**

  

**Gustavo Bertolino:** Mas é um é um cenário possível.

**Vinicius Rodrigues:** Sim. Mas

**Gustavo Bertolino:** Acho que a gente pelo menos colocar isso como um débito técnico para tentar depois resolvê-lo de alguma forma.

**Vinicius Rodrigues:** bo ô G, mas é esse ponto é interessante. Eh, o sinal hoje hoje é é só só se, por exemplo, tem várias camadas de erro aqui, né? Por exemplo, o front pode não ter enviado o sinal adequadamente ou o sinal foi enviado, mas foi enfilerado, né, no no work, nunca foi tratado ou demorou a ser tratado. Para esse para esse último caso que é demorou ser tratado, a gente ainda tem um tem um guard que é você olhar se tem dado sujo antes do que o IC. Eh, contemplou isso, não sei também que o IC é um grande God raios, onde antes dela avançar ele avalia se tem dado sujo e se se tiver tem

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** que tem que restatar a cadeia,

**Gustavo Bertolino:** Tem que restartar a cadeia.

**Vinicius Rodrigues:** que é justamente para pegar esses casos de furo que que demorou chegar ao sinal. a gente leva tudo, leva tudo pro QC para garantir que dali, pelo menos a partir daquele daquele ponto em dealou, mas chegou antes daquele ponto, ainda vai ser tratado.

  
  

### **00:58:57**

  

**Vinicius Rodrigues:** Dali paraa frente aí não tem jeito,

**Mateus Alcova:** M.

**Vinicius Rodrigues:** né? É o pior cenário de todos

**Gustavo Bertolino:** É, pelo que eu vi no meu PR ali, tem uma tem um uma validação antes do que o igual você fez ali para pr pra

**Vinicius Rodrigues:** de residência, né?

**Gustavo Bertolino:** residência,

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** tá?

**Vinicius Rodrigues:** legal.

**Gustavo Bertolino:** V.

**Vinicius Rodrigues:** Então, vai funcionar bem.

**Gustavo Bertolino:** Então, do lado do backoffice, eu não vou eu não vou fazer nenhuma nenhuma nenhuma implementação para para tratar esse cenário, tá? Vou deixar como tá e aí a gente pegaria esse essa alteração de dado ali eh pelo orquestrador por essa por essa por esse mecanismo aí.

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** Mas ainda tem o furo de o front não conseguir enviar esse esse esse step, tá?

**Vinicius Rodrigues:** O front ele ele só envia o sinal depois que a que o save foi bem sucedido, né?

**Marcelo Rodrigues (Marcelinho):** Então,

**Gustavo Bertolino:** Isso é BFF,

**Marcelo Rodrigues (Marcelinho):** mas quem tem queir é o é o BFF, né? Não, o front.

**Gustavo Bertolino:** enfim.

  
  

### **00:59:58**

  

**Vinicius Rodrigues:** Não.

**Marcelo Rodrigues (Marcelinho):** Ah, tá.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** eh.

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Vinicius Rodrigues:** Fal, é,

**Gustavo Bertolino:** A gente fala front mais

**Marcelo Rodrigues (Marcelinho):** Ah, boa. É o front.

**Vinicius Rodrigues:** eh,

**Marcelo Rodrigues (Marcelinho):** É. Uhum.

**Vinicius Rodrigues:** mas realmente pode ter uma uma falha na hora de de criar o step, né?

**Gustavo Bertolino:** isso.

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** Mas aí vai dar erro no end point na tela,

**Mateus Alcova:** eu acho que é ele é assim que da Igor,

**Marcelo Rodrigues (Marcelinho):** né? Não salvou.

**Mateus Alcova:** o envio é assim que,

**Marcelo Rodrigues (Marcelinho):** É.

**Mateus Alcova:** né? Ele precisa de uma resposta de volta, então você conseguiria colocar alguma coisa.

**Vinicius Rodrigues:** Mas é porque aí a renda já foi alterada, né? Assim, ele vai receber um feedback na tela dizendo que houve alguma falha, mas a renda já tá atualizada. Esse é o problema de a gente ter um dual art aqui,

**Mateus Alcova:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** né?

  
  

### **01:00:28**

  

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** É porque a criação do step pode falhar. É isso que eu tô dizendo, entende?

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** é,

**Gustavo Bertolino:** Por mais que o fluxo subsequente no backend seja sincro.

**Marcelo Rodrigues (Marcelinho):** mas ele vai tentar dar um uma mensagem de erro na tela.

**Mateus Alcova:** entendi.

**Marcelo Rodrigues (Marcelinho):** Eu acho que a gente não deve fechar, ele deve tentar de novo,

**Gustavo Bertolino:** Aí,

**Marcelo Rodrigues (Marcelinho):** sabe?

**Gustavo Bertolino:** nesse ponto também é um um ponto interessante. Quando ele tenta de novo com a mesma renda, eu tomo um erro de person falando, ó, essa renda já tá inserida aí no entendeu?

**Marcelo Rodrigues (Marcelinho):** Ixe,

**Gustavo Bertolino:** Esse é o outro.

**Vinicius Rodrigues:** deveria deveria levar deveria dar erro ou deveria só

**Marcelo Rodrigues (Marcelinho):** então é,

**Gustavo Bertolino:** É,

**Mateus Alcova:** É o 200 e não é qual é o status?

**Vinicius Rodrigues:** Pô,

**Marcelo Rodrigues (Marcelinho):** é, eu acho que deveria ignorar esse erro só.

**Gustavo Bertolino:** é, eu podia fazer algo no backofice, é verdade.

**Vinicius Rodrigues:** cara, se bem que o backoffice geralmente se você eh eh deixa o mesmo campo, se você não altera a informação, geralmente os botões ficam até desabilitados, né, para salvar, porque você não alterou nada em tela, o botão fica lá off por enquanto.

  
  

### **01:01:18**

  

**Marcelo Rodrigues (Marcelinho):** Se você saiu, ir voltar, mas se você tá na tela ainda,

**Mateus Alcova:** Depende, Vini. É, nesse contexto de edição, cara, os dados vão sempre estar em tela e com o botão disponível.

**Marcelo Rodrigues (Marcelinho):** mas cara, tem altíssima disponibilidade a Long application.

**Gustavo Bertolino:** Eh,

**Marcelo Rodrigues (Marcelinho):** Qual é a chance de nãoir step?

**Gustavo Bertolino:** não Como eu disse,

**Vinicius Rodrigues:** Não é pequena.

**Gustavo Bertolino:** é bem é bem difícil de acontecer, mas é possível.

**Marcelo Rodrigues (Marcelinho):** Bota retry, sabe aquele spring retry, cara? Na segunda ele vai conseguir caixar um um pod. Ele usa round robin para distribuir, ele cai em outro pod e vai embora. Acho que tem que tocar, sabe aquele @retry? É que no BFF é node, né?

**Mateus Alcova:** Ok.

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** No coiso tem um retroy automático.

**Gustavo Bertolino:** a gente tá falando aqui do BFF, hein.

**Mateus Alcova:** É, o BFF é tret mesmo e no cat você você tent ou não

**Marcelo Rodrigues (Marcelinho):** Para enquete, entende isso?

**Mateus Alcova:** sei, você pode fazer um talvez um promal ali e encapsular todas as requests.

  
  

### **01:02:09**

  

**Mateus Alcova:** Eh, e aí você dá um a nesse promal, sabe? Eh, e aí se algum retornar erro ali, você faz alguma coisa, você sabe qual que deu erro nessa cadeia de arre de requests e aí você consegue eh de alguma forma tratar, sabe?

**Marcelo Rodrigues (Marcelinho):** Mas aí o problema é

**Mateus Alcova:** M.

**Gustavo Bertolino:** É, na verdade eu queria, na verdade eu queria algo no caminho que foi falado anteriormente do tipo, pega esse erro de, ah, a renda não pode ser alterada porque é a mesma renda. Pegar esse erro e fazer o BFF entender como algo é que ele não pode ignorar, porque aí se ele bater com a mesma renda vai vai dar o erro de novo lá em Person.

**Marcelo Rodrigues (Marcelinho):** É, eu eu acho que o ideal mesmo é retry ali e pronto, a gente não se esquenta muito. Bota uma tentativa nova no cat e vamos embora. Então, mas o BFF ele vai morrer no meio do caminho?

**Vinicius Rodrigues:** Pode ser que sim, né? Porque eu FR. Quando chama BFF, BFF chama lap.

  
  

### **01:03:01**

  

**Mateus Alcova:** Isso.

**Gustavo Bertolino:** Ja.

**Mateus Alcova:** Iso.

**Vinicius Rodrigues:** Do do BFF para LAP, a Láp segura bem as pontas. Então aí tem um pode ter retry lá lá no na Lap, OK? Mas tem ainda tem a chamada do front BFF e o BFF pode não ter uma uma resiliência, não tem uma disponibilidade tão boa,

**Marcelo Rodrigues (Marcelinho):** Não, mas mas a chamada é única.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** O front com BFF é uma chamada única.

**Mateus Alcova:** Isso é uma chamada.

**Marcelo Rodrigues (Marcelinho):** Aí o resto tá resolvido no BFF para dentro. Ele já tá dentro da infra da AWS.

**Vinicius Rodrigues:** Ah, entendi.

**Marcelo Rodrigues (Marcelinho):** É o BFF para lá.

**Vinicius Rodrigues:** Boa. Entendi. Entendi. É uma uma Tá boa. O front só conhece um um recurso que faz as duas coisas.

**Gustavo Bertolino:** É ruim.

**Mateus Alcova:** É,

**Vinicius Rodrigues:** Legal.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** Legal.

**Mateus Alcova:** tem alta disponibilidade também, aparentemente,

**Vinicius Rodrigues:** Boa.

**Mateus Alcova:** tá?

**Vinicius Rodrigues:** Ja.

**Marcelo Rodrigues (Marcelinho):** Isso é lá por dentro da WF, cara.

  
  

### **01:03:42**

  

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Raramente tem um monte de sistema descoberto.

**Gustavo Bertolino:** de qualquer forma, eu não queria tratar isso no meu PR, eu queria separar num PR a parte pra gente tratar isso de maneira única, se for tratar, entendeu?

**Mateus Alcova:** Acho legal também,

**Gustavo Bertolino:** Paraa residência, paraa renda e para dados pessoais.

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** É, a gente assume isso e aí a gente comunicou.

**Mateus Alcova:** Hoje

**Gustavo Bertolino:** separar um pouco as coisas, até porque a gente tá com prazo apertado e a gente tem a pelo menos o a garantia de alta disponibilidade ali do lado do BFF, do do backend, né?

**Vinicius Rodrigues:** Ah, não.

**Gustavo Bertolino:** Então isso já meio que eh facilita um pouco as

**Vinicius Rodrigues:** Sim,

**Gustavo Bertolino:** coisas.

**Marcelo Rodrigues (Marcelinho):** máximo que acontecer.

**Vinicius Rodrigues:** esse tipo de problema a gente a gente realmente só como só f assim é difícil parar para ver esse eh esmuçar, né?

**Gustavo Bertolino:** É.

**Vinicius Rodrigues:** Que falta de fato falta falta capacity para isso. Mas desculpa aí, Marcelente, cortei.

**Marcelo Rodrigues (Marcelinho):** Não, não é o máximo vai acontecer é o comercial perceber que esse negócio aí não tá evoluindo na esteira e ele vai acionar a gente.

  
  

### **01:04:34**

  

**Vinicius Rodrigues:** Sim.

**Mateus Alcova:** É tipo assim,

**Gustavo Bertolino:** É,

**Mateus Alcova:** ele

**Gustavo Bertolino:** e como que eu testei, como que eu testei esse como que eu pesquei, como que eu peguei esse cenário? Eu não tinha colocado os steps lá ainda, então eu forcei o atualização,

**Marcelo Rodrigues (Marcelinho):** 20.

**Gustavo Bertolino:** ele atualizou a renda, mas não gerou o step, né? Aí a a o o BF o front tomou o erro ali e aí quando eu tentei atualizar de novo, aí ele deu esse outro erro de rendar. A renda já tá a essa renda que você tá tentando atualizar, ela já existe, né? Então foram dois tipos de erros,

**Mateus Alcova:** Entendi.

**Gustavo Bertolino:** sabe?

**Mateus Alcova:** Aham.

**Gustavo Bertolino:** Mas assim, eh ele ele ele tá baseado nesse nesse cenário que eu forcei bastante, né? Então,

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** a alta disponibilidade por si só, ela já reduziria bastante essa possibilidade,

**Vinicius Rodrigues:** Sim,

**Gustavo Bertolino:** tá?

**Mateus Alcova:** dúvida,

**Vinicius Rodrigues:** né?

**Mateus Alcova:** Gustavo. Então, nesse pegando nesse cenário aí, a renda foi alterada, né? Eh, e aí tem a análise vai rodar ali.

  
  

### **01:05:27**

  

**Gustavo Bertolino:** Isso não vai rodar

**Mateus Alcova:** Então, assim, tem algo penda, né?

**Gustavo Bertolino:** porque no step não foi emitido, entendeu?

**Mateus Alcova:** Ah, não foi emitido.

**Gustavo Bertolino:** Esse é o problema e esse é um problema também, né,

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** desse cenário.

**Mateus Alcova:** entendi. E aí, eh, então não trigou nada no no workflow para deixar pending

**Gustavo Bertolino:** Não, não trigou nada.

**Mateus Alcova:** pro até pra interface ali, né? Tipo, não tem Nada.

**Gustavo Bertolino:** É, é, é um risco que a gente tem. a a a renda foi alterada, mas não trigou a a reanálise, o refluxo ali de renda,

**Vinicius Rodrigues:** Uhum. Bom,

**Gustavo Bertolino:** mas assim,

**Vinicius Rodrigues:** e o problema

**Gustavo Bertolino:** Acho que a gente pode pegar com o pessoal ali nos informando quando der esse tipo de erro ali,

**Vinicius Rodrigues:** Eh,

**Gustavo Bertolino:** né? Porque um front vai realmente eh eh tomar esse erro ali e vai e vai inviabilizar inclusive a vai atualizar a renda, mas depois ele não consegue atualizar de novo. Se se ele tomar cedo,

**Vinicius Rodrigues:** é de boa.

  
  

### **01:06:19**

  

**Vinicius Rodrigues:** E e só e só lembrando que não é particular de de renda, né? Eh,

**Gustavo Bertolino:** não é?

**Vinicius Rodrigues:** d da outra bem foi feita da mesma forma.

**Gustavo Bertolino:** Exato. Isso.

**Vinicius Rodrigues:** Acho que por isso que a ideia era para ser diferente,

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** né? Eh, mas aí o Marcelinho encontrou alguns gaps que que ele não curtiu muito, que era a gente atualiza, então então o BFF só faz uma requisição para atualizar e a gente mandaria o sinal a partir do evento de personal updated, de lapd.

**Gustavo Bertolino:** Ah.

**Vinicius Rodrigues:** A entende que vira tudo assíncrono e aí diminui a chances de de um sistema tá fora e e comprometer toda a a reexecução.

**Mateus Alcova:** Acabei ali, né? Ah\! M.

**Vinicius Rodrigues:** E aí, mas aí Marcelinho disz que queria uma coisa mais rápida, tipo,

**Gustavo Bertolino:** Entendi.

**Vinicius Rodrigues:** ele queria quer que ele queria editar aqui e esse step já ser emitida pro orcestrador já atuar.

**Gustavo Bertolino:** Fica ciente.

**Vinicius Rodrigues:** É, tem uns tradeofs aí, né?

**Gustavo Bertolino:** É, no estando isso no no backend, realmente o o a gente teria uma resiliência maior,

  
  

### **01:07:13**

  

**Vinicius Rodrigues:** É,

**Mateus Alcova:** É,

**Gustavo Bertolino:** né?

**Mateus Alcova:** é go. Eu acho que assim,

**Vinicius Rodrigues:** pois é.

**Mateus Alcova:** cara, eh, a emissão do de evento ali para criar o step, eu acho que ela, mesmo se ele tá colocando o mesmo valor, eu acho que ela tem que ser sempre, né? Tipo assim, não pode parar num erro que deu em person, sabe? senão a gente vai ficar no limbo mesmo. Não tem como saber, né, que não deu erro na emissão do step e não conseguiu seguir. A gente não vai conseguir saber. Então, tipo, o retroy é emitir mesmo na minha visão, sabe?

**Gustavo Bertolino:** é tentar uma retentativa paraa emissão do do STP.

**Mateus Alcova:** Do isso do step. Deu erro em person para gravar a renda. Você pode até fazer uma validação, né? Ah, é o mesmo valor que tá lá, então nem preciso atualizar personal, nem preciso entrar no na no script para atualizar a a renda em person, né? E aí, mas a emissão do step é sempre, porque daí o seu crestrador ele controla, né, tudo que você trouxe aí, né, que ele já controla.

  
  

### **01:08:16**

  

**Gustavo Bertolino:** Uite

**Vinicius Rodrigues:** Mas é é que esse, por exemplo, nesse retro que você comentou de de garantir de que a gente conseguiu chamar a LAAP para emitir o sinal. Eh, ele vai acontecer do do ponto de vista do backoffice. Ele fez uma chamada síncrona e aí ele tá esperando, né? Porque enquanto a gente tá retentando o a o backofice ainda não recebeu um feedback que que aquela requisição terminou, né?

**Mateus Alcova:** Isso

**Vinicius Rodrigues:** Aí boa, mas funciona, né? Tudo bem, 5 segundinhos a mais só para garantir de que um sinal foi enviado. Você faleu na primeira vez, né? Assim, não vejo problema.

**Mateus Alcova:** Sim, eu também. Tranquilo. É backofice e tem que aguardar mesmo o processo.

**Vinicius Rodrigues:** É backof, tem. É exato.

**Mateus Alcova:** É.

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** Mas que que vocês estão sugerindo? Right. de fazer uma retentativa só paraa emissão do evento, quando tiver esse erro de mesmo valor de renda,

**Mateus Alcova:** Isso, Gu,

**Gustavo Bertolino:** né?

**Mateus Alcova:** não deixar isso travar a emissão porque vai ficar no LMW, não vai saber.

  
  

### **01:09:11**

  

**Mateus Alcova:** Eh, tipo assim, não tem nem tem como nem criar um monitor, eu acho, né? para isso é porque

**Vinicius Rodrigues:** Acho que tem, hein? Dá para dá para monitorar as falhas na chamada para criação de step, né? pelo pelo pelo Mas não tem como ver quem

**Mateus Alcova:** putz, mas aí é um end point muito usado, Vini cross, né? Tem Ah, é,

**Vinicius Rodrigues:** foi o o serviço eh da upstream que chamou ali o back no

**Mateus Alcova:** é o o producte,

**Vinicius Rodrigues:** caso do backoffice não acho que é é é o problema é o

**Mateus Alcova:** alguma coisa assim, né?

**Vinicius Rodrigues:** chamador, né? A gente quer ver a relação do backoffice pro para pro end point de criação de step. Será que tem como metrificar? Tem será que tem como olhar só nesse contexto de quem chamou o end point?

**Mateus Alcova:** Não, eu acho que sim, cara.

**Vinicius Rodrigues:** que sim,

**Mateus Alcova:** Acho que sim.

**Vinicius Rodrigues:** é um trace, né?

**Mateus Alcova:** É um dat do Aham.

**Vinicius Rodrigues:** Você tem, você sabe quem chamou e quem recebeu.

  
  

### **01:09:59**

  

**Mateus Alcova:** Aham.

**Vinicius Rodrigues:** É, mas eu acho que de fato é melhor a gente esperar pelo pelos erros, né? E do que tentar cobrir tudo agora.

**Gustavo Bertolino:** É, eu acho, eu acho melhor porque assim,

**Vinicius Rodrigues:** É.

**Mateus Alcova:** É.

**Gustavo Bertolino:** eu receber esse erro de, ah, a renda já, a renda que tá sendo eh, a renda para se para atualizar é a mesma que já tá gravando. ADA. Eh, e aí a partir disso ignorar esse erro e e emitir de novo um step, me parece me parece que tem um um risco aí, porque aí eu vou est emitindo de novo um step que vai reexecutar a cadeia de uma renda que já foi que já foi que que é que pode

**Mateus Alcova:** confirm. É, pode ter sido confirmada,

**Gustavo Bertolino:** assim pode ter sido confirmado,

**Mateus Alcova:** né?

**Gustavo Bertolino:** entendeu?

**Mateus Alcova:** Sim. Go. Eh, é, tem que ter que analisar os tridops ali mesmo.

**Gustavo Bertolino:** É, eu eu ainda acho que é melhor se a gente for, se eu for atacar isso, atacar isso numa frente separada, não nesse PR que eu tô que eu abri, sabe?

**Mateus Alcova:** Não, perfeito. Senão vai ficar bem grande ali também.

**Gustavo Bertolino:** É,

**Mateus Alcova:** Concordo.

**Gustavo Bertolino:** senão não não anda o o stack que eu tô que eu tenho aberto ali,

**Mateus Alcova:** Uhum.

**Gustavo Bertolino:** que já tá validado, né?

**Mateus Alcova:** Beleza.

**Gustavo Bertolino:** Beleza. Bom, acho que de pós era isso aí. Se puderem fazer o o code review lá, pessoal,

**Vinicius Rodrigues:** Beleza,

**Gustavo Bertolino:** vai me ajudar.

**Mateus Alcova:** Fechou.

**Vinicius Rodrigues:** valeu, gente.

**Gustavo Bertolino:** Valeu, pessoal.

**Mateus Alcova:** Valeu,

**Vinicius Rodrigues:** Que mais?

**Mateus Alcova:** pessoal. Abraço aí.

**Gustavo Bertolino:** Nice.

**Mateus Alcova:** Até mais. Alo.

  
  

### **A transcrição foi encerrada após 01:11:32**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr