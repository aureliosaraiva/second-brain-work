# ð Observações  

 jun. 1, 2026

## Solução IA Backoffice

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rodolfo Ferreira De Lima](mailto:rodolfo.lima@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [Larissa Castioni](mailto:larissa.castioni@creditas.com) [Maria Moreira](mailto:maria.moreira@creditas.com.br)

Anexos [Solução IA Backoffice](https://calendar.google.com/calendar/event?eid=MnNrbmNsdG43b25zbDJzcm9yNWVyZ3Zua2cgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1KRVEZ3Bcqelg8_zvH6rL6rxrMTLG7ql0_olD_4UDChk/edit?usp=drive_web&tab=t.2nttc2drgtlp) 

  
  

### Resumo

Reunião de alinhamento estratégico sobre automação de backoffice e priorização de funcionalidade sobre arquitetura robusta.  
  
**Visão e Arquitetura técnica**  
O objetivo é automatizar formalizações de Autofim via agentes especialistas para reduzir tempos. Adotou-se o uso de N8N para rápida entrega e experimentação.  
  
**Sinergia e Governança**  
Projetos de modernização complementam componentes centrais sem duplicidade de funções. Decidiu-se centralizar a coleta de dados via RDA, isolando o Crio para decisões.  
  
**Estratégia de Implementação**  
Priorizou-se a validação de modelos e fluxos agnósticos visando escalabilidade futura. Agentes seguem em monitoramento para comparar acurácia contra análise humana sênior.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Maria Moreira\] Envolver Edu: Discutir a padronização do uso do R D A para coleta de dados visando reduzir dependências indevidas do Crivo.
  - \[Rodolfo Ferreira De Lima\] Alinhar Arquitetura: Discutir formas de mitigar a dependência do fornecedor N 8 N e promover o reaproveitamento das soluções entre as equipes.

  
  

### Detalhes

  - **Objetivos e Contexto da Reunião**: Aurelio Saraiva solicitou uma visão geral das atividades da factory de backoffice para compreender a automação na Creditas e conectar as iniciativas às estruturas de modernização e áreas de backoffice. Rodolfo Ferreira De Lima explicou que a missão do time é automatizar tarefas de backoffice para reduzir o tempo médio de formalização de leads no fluxo de Autofim, que atualmente leva cerca de dois dias, superando o tempo de processamento dos concorrentes que operam no mesmo dia ou em poucas horas.
  - **Arquitetura Técnica do Fluxo de Automação**: Rodolfo Ferreira De Lima detalhou o fluxo técnico, que captura o lead no CRM Bridge antes do envio para o Zoho, utilizando SQS para desacoplamento e um serviço de backoffice próprio. O sistema gerencia o estado do lead em tabelas de controle e utiliza dados de plataforma, incluindo APIs de Autofim e serviços de biometria como Trust, como insumos para os agentes especialistas, com a proposta de utilizar o Temporal para a orquestração determinística desses fluxos ([00:01:54](https://docs.google.com/document/d/1KRVEZ3Bcqelg8_zvH6rL6rxrMTLG7ql0_olD_4UDChk/edit?ouid=108913238464406425154#heading=h.vg25o62h8mcn)).
  - **Atuação dos Agentes Especialistas**: Os agentes especialistas foram desenhados para realizar as mesmas tarefas que o analista de formalização, abrangendo a validação de CNH, comprovante de residência, políticas do Crio, análise de dados de vistoria via Autovist e consulta de débitos veiculares via ZA API. Rodolfo Ferreira De Lima esclareceu que cada agente utiliza protocolos de contexto para consultar os serviços de documentos e dados da plataforma, visando eliminar a carga manual de análise ([00:04:58](https://docs.google.com/document/d/1KRVEZ3Bcqelg8_zvH6rL6rxrMTLG7ql0_olD_4UDChk/edit?ouid=108913238464406425154#heading=h.ia6j1hrb01h2)).
  - **Sinergia com Componentes Principais e Evitação de Duplicidade**: Maria Moreira levantou a preocupação sobre possíveis sobreposições com os "core components", especialmente na análise de documentos e uso de reconhecimento óptico de caracteres. Aurelio Saraiva esclareceu que não há duplicidade, pois os projetos se complementam: a modernização foca em formalização para consultores humanos, sendo necessário manter o "human-in-the-loop" caso os agentes não consigam concluir a tarefa, mantendo a flexibilidade operacional ([00:07:02](https://docs.google.com/document/d/1KRVEZ3Bcqelg8_zvH6rL6rxrMTLG7ql0_olD_4UDChk/edit?ouid=108913238464406425154#heading=h.baz96iorub61)).
  - **Foco em Funcionalidade versus Arquitetura**: Aurelio Saraiva aconselhou que a equipe não deve priorizar excessivamente a robustez da arquitetura neste estágio, mas sim focar no funcionamento, na validação de modelos, prompts e workflows. O objetivo é criar agentes que sejam agnósticos à solução ou produto (Autofim ou Auto Equity), permitindo que sejam replicados e escalados futuramente sem a necessidade de grandes retrabalhos na infraestrutura base ([00:10:21](https://docs.google.com/document/d/1KRVEZ3Bcqelg8_zvH6rL6rxrMTLG7ql0_olD_4UDChk/edit?ouid=108913238464406425154#heading=h.ikruu807725)) ([00:14:35](https://docs.google.com/document/d/1KRVEZ3Bcqelg8_zvH6rL6rxrMTLG7ql0_olD_4UDChk/edit?ouid=108913238464406425154#heading=h.67f6ru5a4ciu)).
  - **Contratos de Saída e Prazos do Projeto**: Rodolfo Ferreira De Lima apresentou um contrato de saída padronizado para cada agente, contendo identificação, nível de confiança, risco, razões da decisão e metadados. Rodolfo destacou que, apesar de buscar uma solução ideal, os prazos agressivos para impactar a formalização justificam a estratégia atual de entrega rápida, mantendo o foco na replicabilidade entre unidades de negócio ([00:12:25](https://docs.google.com/document/d/1KRVEZ3Bcqelg8_zvH6rL6rxrMTLG7ql0_olD_4UDChk/edit?ouid=108913238464406425154#heading=h.k7yet2nr3ohj)).
  - **Papel do Crio e Estratégia de Coleta de Dados**: Maria Moreira e Aurelio Saraiva discutiram a cultura de utilizar o Crio como coletor de dados, o que dificulta o rastreamento de falhas. Aurelio Saraiva reforçou que o Crio deve ser utilizado exclusivamente para tomada de decisão, enquanto a coleta de dados deve ser centralizada via RDA, conforme alinhado com Edu, visando separar claramente as camadas de coleta e decisão ([00:17:06](https://docs.google.com/document/d/1KRVEZ3Bcqelg8_zvH6rL6rxrMTLG7ql0_olD_4UDChk/edit?ouid=108913238464406425154#heading=h.jli7ql8djhps)).
  - **Monitoramento e Métricas de Acurácia**: Rodolfo Ferreira De Lima informou que os agentes 4 e 5 estão em "shadow mode" na produção, utilizando Langflow para expor APIs e persistindo resultados em uma base histórica. O time conta com um profissional responsável por analytics que colabora com a mesa de formalização para examinar a acurácia dos agentes em comparação ao julgamento de um analista sênior, garantindo que o agente decisor final tenha critérios claros para aprovar, negar ou transbordar o lead ([00:19:04](https://docs.google.com/document/d/1KRVEZ3Bcqelg8_zvH6rL6rxrMTLG7ql0_olD_4UDChk/edit?ouid=108913238464406425154#heading=h.1y2eh4u44bcs)).
  - **Orquestração via Low-Code e Futura Migração**: Rodolfo Ferreira De Lima mencionou o uso atual de N8N (low-code) para orquestração, reconhecendo limitações em fluxos longos e retentativas. Embora pretenda migrar para uma camada própria com Temporal para garantir controle determinístico, a equipe continuará com N8N para manter a velocidade de entrega. Aurelio Saraiva concordou com a continuidade do uso das ferramentas atuais, enfatizando a necessidade de evitar o "vendor lock-in" e planejar uma transição futura para uma solução proprietária ou de código aberto, se necessário ([00:22:11](https://docs.google.com/document/d/1KRVEZ3Bcqelg8_zvH6rL6rxrMTLG7ql0_olD_4UDChk/edit?ouid=108913238464406425154#heading=h.baswmc53muk3)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Y19iYuOwmTYL6NtVTZHhDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 1 de jun. de 2026

## Solução IA Backoffice - Transcrição

### 00:00:00

   
**Rodolfo Ferreira De Lima:** Para você entender ali, eh, o quejou,  
**Aurelio Saraiva:** Isso, isso, isso. A ideia, a ideia é pegar um overview,  
**Rodolfo Ferreira De Lima:** tá?  
**Aurelio Saraiva:** tá, um pouco aí do da solução, o que que vocês estão trabalhando, né? Eh,  
**Rodolfo Ferreira De Lima:** Uhum.  
**Aurelio Saraiva:** eh, e um pouco um pouco de contexto em si, tá? Eh, a gente vai ter a conversa ali,  
**Rodolfo Ferreira De Lima:** Tá bom.  
**Aurelio Saraiva:** né? Maria, Maria tá sabendo na semana que vem, né? Mas eu tô antecipando algumas conversas aqui,  
**Rodolfo Ferreira De Lima:** Uhum.  
**Aurelio Saraiva:** principalmente como é que a gente vai conectar isso com as estruturas depois de modernização, né, e os outros componentes de plataforma e até mesmo, né, como eu tô tendo uma tô tendo uma conversa ali com o SEO,  
**Rodolfo Ferreira De Lima:** Ja.  
**Aurelio Saraiva:** com a parte CX, né, backofice, eu tô vendo coisas que talvez um pouco mais no detalhe que talvez a gente não vai conseguir ver no na semana que vem, né? Eh, eu já consigo ver overlaps e duplicidade também, né?  
   
 

### 00:00:49

   
**Aurelio Saraiva:** Aí eu queria só overview,  
**Rodolfo Ferreira De Lima:** Tá bom.  
**Aurelio Saraiva:** tá? Não tem nada específico. Queria que vocês pudessem mostrar o que vocês têm,  
**Rodolfo Ferreira De Lima:** Perfeito.  
**Aurelio Saraiva:** né?  
**Rodolfo Ferreira De Lima:** Bom, só para te dar o contexto da do nosso time, o que que ele resolve, né? Bom, então o time, essa factory de backoffice, ela visa automatizar tarefas de backoffice da Creditas hoje a nível geral. Eh, a primeira tarefa, a primeira missão que a gente tem olhando pro fluxo de altofim. Então, um contexto é que hoje em Altofim a gente tem uma média ali de aí me corri se eu tiver falando errado, Maria, mas uma média ali de dois dias ali pro Lite passar pelo processo de formalização e isso ali contra os concorrentes do mercado ali que geralmente é no mesmo dia, em algumas horas, a gente acaba ficando para trás justamente por isso. Então, hoje o analista ele faz muitas funções de, por exemplo, eh analisar documentos, bater documentos com dados da ficha, olhar ali output de políticas do crigo, analisar com base alguns critérios, olhar a vistoria e etc. Então, a ideia é que a gente tire toda essa carga do analista e orquestre a gente dear especialistas para ter esses outputs.  
   
 

### 00:01:54

   
**Rodolfo Ferreira De Lima:** Aqui eu fiz um desenho bem bem um rascunho assim para tentar eh mostrar melhor aqui para você. Eu vou compartilhar a tela aqui para explicar o fluxo no nível mais técnico, tá? Porque que a gente tem ainda? Claro que a gente tá eh isso pode táar mudando, a gente tá sempre rapidinho que eu perdi a tela aqui. A gente tá sempre eh reexaminando a solução. Mas vocês estão vendo a minha tela, né? Aqui o desenho do calidedral.  
**Aurelio Saraiva:** É sim.  
**Maria Moreira:** Sim.  
**Rodolfo Ferreira De Lima:** Tá bom?  
**Aurelio Saraiva:** O CRM breeder é o mesmo que a gente usou para conectar com azorm.  
**Rodolfo Ferreira De Lima:** Isso, isso,  
**Aurelio Saraiva:** Ah, tá.  
**Rodolfo Ferreira De Lima:** isso aí. Então beleza, tem esse serviço,  
**Aurelio Saraiva:** Legal.  
**Rodolfo Ferreira De Lima:** né, do CRM Bridge, é exatamente isso que você falou, que hoje ele manda para Zorro, que ele carteriza. Basicamente, acho que você deve estar ciente, né, mas eles escutam os eventos dos steps da LAP, ou seja, eu consigo saber quando uma LAP chegou no step ali de underwriting, que seria formalização, como etapa específica.  
   
 

### 00:02:51

   
**Rodolfo Ferreira De Lima:** Então, a ideia é hoje a gente quer capturar esse lead um momento antes de mandar para Zorro. a gente continua mandando pra Zorro, eh, mas a gente quer ainda que a nossa automação rode para justamente gerar insumos e a gente possa ir evoluindo ali o nosso, nossos agentes. Então, vamos colocar no que chegou um lead lá em CRM Bridge em formalização, a gente vai ter um SQS que desacopla ali no caso eh que o nosso fluxo vai  
**Aurelio Saraiva:** Угу.  
**Rodolfo Ferreira De Lima:** escutar isso daqui tudo. A gente ainda tá em processo de desenvolvimento barra refinamento. A gente tá mais avançado no processo aqui de baixa, tá? Mas aí eu já mostro para você. Eh, e aí, beleza? Quando a gente chega aqui na nossa camada de backoffice, do nosso serviço, nossa infraestrutura, eu pensei que a gente vai ter algumas tabelas aqui para lidar com o nosso fluxo. Eh, uma tabela principal de estado. Então, a gente vai ter o lead ali onde a gente vai saber o estado dele na nossa automação, se ele iniciou, se ele já foi inicializado, se ele vai ser eh tá processando, cancelado, enfim, é mais um controle de estado na nossa automação.  
   
 

### 00:03:56

   
**Rodolfo Ferreira De Lima:** E a partir chega na nossa automação, qual é a ideia? A gente vai obter dados do lead ali em plataforma. É plataforma eu não digo só a LAP, eu digo as API de autofim,  
**Aurelio Saraiva:** Угуm.  
**Rodolfo Ferreira De Lima:** eu digo, por exemplo, trust para pegar dados de biometria e etc. Por que que a gente precisa desse ponto aqui? Tudo que a gente vai pegar vai ser os inputs que vão ser utilizados nos agentes especialistas embaixo. Então, a gente vai precisar pegar esses dados de plataforma de uma forma geral e aí a gente vai orquestrar aqui a chamada desses agentes. Eu cheguei a conversar contigo em relação ao temporal, porque ele justamente eh resolve aqui um ponto bem específico, que é a orquestração desses agentes baseado ali numa ordem determinística e que a gente pode controlar o workflows, deixar o workflow, por exemplo, a gente vai ter alguns casos um pouco mais paraa frente que a gente não tá olhando agora, que vai ser um workflow que a gente vai pendenciar um lead para colocar um rastreador. E aí isso pode levar alguns dias. a gente vai ter que deixar aquele workflow dormindo para depois receber uma resposta, enfim.  
   
 

### 00:04:58

   
**Aurelio Saraiva:** Mhm.  
**Rodolfo Ferreira De Lima:** Então eu considerei usar o temporal pelas minhas pesquisas porque ele resolve justamente um problema aqui que a gente tem, esse problema principal que a gente tem dessa orquestração, desse fluxo, tá? Mas aí entrando um pouco no detalhe aqui do que que são os agentes especialistas que a gente pensou hoje, a gente vai ter agentes para cada tarefa que o analista de formalização faz hoje. Então a gente tem o agente da CNH, que vai basicamente olhar ali o eh os dados da CNH e comparar com os da ficha baseada nos critérios do prompt ali que as meninas conhecem melhor que eu. E aí é legal de expor também, explicar também que cada agente aqui ele vai ter MCPs que estão ali expostos naquela camada, na nossa camada também, que consultam, por exemplo, esse de CNH e o de comprovante de endereço. Eles vão consultar ali o serviço de documents de plataforma. Eh, então, basicamente, esse de CNH, ele vai olhar ali os dados da CNH, fazer um cross checking, etc. O de endereço, a mesma coisa. Ele vai olhar o comprovante de endereço com base nos critérios que o analista de formalização tem hoje e vai julgar. OK.  
   
 

### 00:06:04

   
**Rodolfo Ferreira De Lima:** O do crio, ele vai olhar o output de políticas do crio também e vai olhar baseado ali nos critérios do analista se tá OK ou não. Inspection, a gente vai olhar os dados da vistoria de Autovist. Hoje o partner que a gente usa para Autofim é Autovish. Eh, a gente tá no processo agora de no serviço de inspection persistir as fotos que eles mandam paraa gente. Anteriormente eles não dispunham essas fotos, agora eles dispõem. Então, a gente vai ter ali um MCP para consultar a inspeção e a inspeção vai trazer pra gente as fotos. E a gente vai ter também um agente que vai consultar os débitos do veículo. E para isso a gente vai usar também a ZA APEI, que é um parceiro nosso que vai retornar ali os dados dos débitos desse veículo. Pode, eu não tô vendo a tela, mas pode  
**Maria Moreira:** Eu, deixa eu falar aqui. Aí, Aurélio,  
**Rodolfo Ferreira De Lima:** falar.  
**Maria Moreira:** eu fui eu que provoquei muito Mazuqu fazer essa reunião de alinhamentos e sinergias,  
**Aurelio Saraiva:** Угуm.  
**Maria Moreira:** porque tem muita coisa que eu sei que tem correlação com core components.  
   
 

### 00:07:02

   
**Maria Moreira:** Eu até venho conversando com o Ronaldo e o Lucas sobre isso. Então, um dos exemplos é o do comprov análise do comprovante de residência.  
**Aurelio Saraiva:** Aha.  
**Maria Moreira:** I que estava ali no backlog de vocês e a gente já tá fazendo uma solução que uma vez que tem a imagem ou o arquivo PDF consegue fazer o OCAR, consegue verificar se tem fraude, enfim, persiste os dados, a ideia é conquistar em memórias e coisas do tipo. Eh, ao mesmo tempo que a mesma coisa CNH da inspeção também. Então, o que que eu conversei com o Ronaldo pra gente evitar overlap nesse primeiro momento,  
**Aurelio Saraiva:** M.  
**Maria Moreira:** enquanto ainda não estamos com os roadmaps casados, eh, eles disseram que vocês estão olhando muito pro fronte, né? Então, pra experiência de uma vez que eu coloquei embutido, embedado ali no fluxo, a aovis, por exemplo, aí a análise quem tá fazendo é o agente, pra gente poderia se reaproveitar, né? Olhando muito para uma visão estratégica acreditas. E aí, indo um pouquinho mais além, talvez no futuro, eh, como a curácia dos agentes, elas tá sendo boas e a gente vai fazer memórias, ah, e a gente tá estudando a parte de fazer o dataset, principalmente por questão de fralde,  
   
 

### 00:08:10

   
**Aurelio Saraiva:** Угуm.  
**Maria Moreira:** talvez possa até no futuro não precisar de alguns fornecedores, dependendo do custo e desempenho, como a gente vai evoluindo. Então, por exemplo, da inspeção de vistoria. Hoje eu só uso o fornecedor para ter as fotos, mas toda a análise tá aqui por trás. Tipo, será que no futuro eu precisaria ter as fotos feitas pelo fornecedor? Já deveria conseguir embutar essa solução aqui dentro de casa? Enfim, acho que são a gente parece ter muita sinergia com com a components e essa modernização de arquitetura.  
**Aurelio Saraiva:** Tá legal. Eh, realmente assim, tem bastante sinergia ali, tá? Mas uma coisa é que eh eu não vejo que tem assim, eu eu não diria um overlap, tá? Para mim, eu acho que cada um nunca tá seguindo, porque ali na frente de monetização, o foco está em eh em criar as tarefas de formalização focada para pessoas, consultor, sabe por quê? Eh, independente se a gente vai ter agente, a gente sempre vai ter eh fall para humano, sabe? Eu sempre vou ter que ter, então eu vou ter que construir de qualquer forma eh essa essa essas validações, sabe? Seja, seja delegando primeiro pro agente, se ele resolve.  
   
 

### 00:09:22

   
**Aurelio Saraiva:** Se ele não conseguir resolver, eu mando pro humano. Ou em caso do agente cair ou deligar pro humano, sei lá, tem várias situações diferentes aí. Então, no final, eh, eu não vejo que vai ser construída alguma coisa.  
**Rodolfo Ferreira De Lima:** Угуm.  
**Aurelio Saraiva:** Eh, estamos construindo duas coisas diferente, tá?  
**Maria Moreira:** Ah, elas estão se complementando.  
**Aurelio Saraiva:** O que eu vejo,  
**Maria Moreira:** Isso.  
**Aurelio Saraiva:** né,  
**Maria Moreira:** Elas estão se complementando. Era o que eu tava conversando com o Ronaldo, porque os nomes são exatamente iguais. Ele,  
**Aurelio Saraiva:** isso?  
**Maria Moreira:** ah, fiquei sabendo se estão fazendo documentoscopia de de comprovante de residência. Aí é o mesmo nome de que tava lá no componente de documentoscopia de comprovante de residência. Não, mas acho que as finalidades são diferentes aqui.  
**Aurelio Saraiva:** E aí, eh, e aí um ponto que, que esse, esse sim é um ponto que a gente precisa analisar, é que, eh,  
**Rodolfo Ferreira De Lima:** О.  
**Aurelio Saraiva:** a solução que a gente tem lá envolvendo modernização, onde que vai habitar as tarefas, né, de formalização, isso muda completamente,  
**Rodolfo Ferreira De Lima:** Угуm.  
   
 

### 00:10:21

   
**Aurelio Saraiva:** onde coletar os dados e tudo mais, né? Então, eh, é o onde vocês vão coletar e armazenar essas informações hoje muta completamente, tá? Eu diria que muda de da água pro vinho quase, né? Eh, claro, além do fato de ser longation V1, né? Porque aqui em alto fim tá usando V0 ainda, né? Eh, uma dependência com talvez com exemp, né? Eh, que a gente deveria ser, olha,  
**Rodolfo Ferreira De Lima:** Sim,  
**Aurelio Saraiva:** como é que eu faço vistoria de documento CNH, né? independente do produto, eu quero só fazer, é uma tarefa muito específica e a gente não tá nem chamando tarefa isso aí,  
**Rodolfo Ferreira De Lima:** sim.  
**Aurelio Saraiva:** Maria, de tarefa de formalização. A gente tá chamando é eh eh é uma tarefa de de Grazone que uma política do criveria tomar sem decisão, né? Eh, e dado que uma a política não conseguiu tomar a decisão, eu tenho uma uma derivação para um backoffice. E aí esse backoffice eu não tô nem fazendo distinção se é um humano ou se é um agente.  
   
 

### 00:11:19

   
**Aurelio Saraiva:** Eu tô eu tenho que derivar uma grade zone de uma política para uma, para uma tarefa de backoffice. E aí eu tenho escalation, né? Eu posso primeiro colocar um agente de A para tentar resolver. Se o agente de A não resolver, eu deleg para humano ou coisas assim, né? Então tem uma tem uma mudança grande aqui, tá? Onde que eu acho que eh que a gente tem sinergia de reaproveitamento? O eu acho que assim o miolo, né, o o agente em si, o agente especializado em em CNH, em validar o CNH e dar o output. Então assim, esse miolo ele é agnóstico, deveria ser agnóstico a à solução, né?  
**Rodolfo Ferreira De Lima:** Perfeito.  
**Aurelio Saraiva:** Eu deveria eh não ter dependência de onde que eu tô consumindo. Eu deveria ter um input e uma saída,  
**Rodolfo Ferreira De Lima:** Угуm.  
**Aurelio Saraiva:** né? Então esse pedacinho é que deveria ter ter bastante foco, né? E aí inclusive, né, até aproveitando, eu diria que eu não daria tanto foco em arquitetura, né? Eh, tipo, em soluções, criar aplicações, como escalar, daria foco fazer esses agentes eh funcionar, porque, eh, depois a gente vai ter que pegar ele e replicar para outra estrutura.  
   
 

### 00:12:25

   
**Aurelio Saraiva:** Então, se eu construir toda uma arquitetura ao redor, eh, provavelmente ela ela sim ela vai deixar de de ser usada, né? Ou seja, tô colocando esforço, talvez onde não precise, né, nesse momento.  
**Rodolfo Ferreira De Lima:** Não, perfeito. Sim. Eh, é porque só para te dar o contexto, Aurélio, a gente tem ali um prazo bem agressivo em relação a o tempo que a gente tem para tentar já ter uma eh para tentar já ter um impacto ali real ali sobre o sobre o processo de formalização hoje. Então, alguma das coisas aqui eu entendo que realmente deveriam ser agentes produtizáveis em relação a eu vou receber o input de um documento aqui, por exemplo, CNH, independente da BU, do projeto, eu tenho que olhar a nível ali produto, enfim, e dizer ali os dados, enfim, determinados ali. É, visando isso, a gente até dispôs, a gente até colocou aqui, no caso, eu coloquei um exemplo de um contrato que a gente definiu de saída, tá um pouco pequeno aqui, eh, um contrato que a gente definiu de saída para cada agente, de ser uma estrutura fixa, por exemplo, um header fixo ali com eh o ID do agente, o o nível de confiança, risco, a o reason que ele tomou, algumas flags e é uma parte mutável ali de metadados ali,  
   
 

### 00:13:35

   
**Aurelio Saraiva:** Угуm.  
**Rodolfo Ferreira De Lima:** metadata que vai ser informações genéricas ali. eh específicas, na verdade para cada agente ali da determinado contexto. Então assim, eu entendo que aqui realmente nesse miolo aqui deveria ser algo mais  
**Aurelio Saraiva:** Угу.  
**Rodolfo Ferreira De Lima:** produtizável possível ali para ser reaproveitado, né, em várias outras. os BU. Eh, mas eu acho que você entende também que dado o prazo ali que quando mais o prazo é curto assim, às vezes a gente tente tenta buscar algo não tão eh às vezes pode ser mais ideal, né, assim, nesse caso, mas eu concordo com você que a gente tinha que olhar tudo isso aqui são algo eh são coisas que você poderia aproveitar tanto em autofim quanto em autoe equity, porque são coisas que acontecem nos dois lados, né? A análise de vistoria, acets, enfim.  
**Aurelio Saraiva:** Uhum. Não, tranquilo. É, é assim, não, não, assim, não tô falando para mudar nada não, tá? Segue o jogo de vocês aí, tá?  
**Rodolfo Ferreira De Lima:** Show,  
**Aurelio Saraiva:** Porque assim, no momento,  
   
 

### 00:14:35

   
**Rodolfo Ferreira De Lima:** show  
**Aurelio Saraiva:** no momento agora aqui vocês estão validando a ideia, estão validando ainda, eh, estão validando o modelo, interação do agente, confiabilidade,  
**Rodolfo Ferreira De Lima:** is  
**Aurelio Saraiva:** ou seja, eh, assim, eh, o que vai ser valioso para depois a gente criar uma solução escalável aí é o qual qual que é o pronto que você usaram, qual que é o workflow, qual que é as métricas de validação, sabe? Isso que vai ser importante aí, né?  
**Rodolfo Ferreira De Lima:** perf.  
**Aurelio Saraiva:** E aí eu que eu comentei inclusive assim, eh, não se atém tanto a a criar uma solução tão robusta.  
**Rodolfo Ferreira De Lima:** Угу.  
**Aurelio Saraiva:** Esse que é o ponto, justamente porque assim, eh, a hora que a gente for criar e querer escalar isso aqui, né, para paraa solução, a gente vai ter que refazer. Então, é, eh, eu, gente, segue para fazer funcionar, né, e validar os modelos e tudo mais, né? Uma coisa é eu colocar ali,  
**Rodolfo Ferreira De Lima:** Угу.  
**Aurelio Saraiva:** eh, eh, na validação, outra coisa eu escalar isso para 100% da do fluxo, né?  
   
 

### 00:15:27

   
**Aurelio Saraiva:** Então,  
**Rodolfo Ferreira De Lima:** Não,  
**Aurelio Saraiva:** até lá tem muito,  
**Rodolfo Ferreira De Lima:** per  
**Aurelio Saraiva:** muito chão,  
**Maria Moreira:** É,  
**Aurelio Saraiva:** né? Então, esse é o ponto, tá? Segue eu, segue o jogo. tá bem  
**Maria Moreira:** tirando o agente do crio,  
**Rodolfo Ferreira De Lima:** no.  
**Aurelio Saraiva:** aliada.  
**Maria Moreira:** eh, todos os outros são exatamente iguais e as mesmas políticas de autoegos. Qual que vai ser a diferença desafio pra gente de arquitetura? as tuas MCPs vão ser diferentes porque os dados da Creditas você sabe como que funciona os plugins  
**Rodolfo Ferreira De Lima:** Угу.  
**Maria Moreira:** ali. Então muda, tipo, eu vou ter que buscar agora de outras fontes, não necessariamente são os mesmos. Aí eu acho que um ponto pra gente falar depois, no futuro, é o que que deveríamos nos quando o crio ele funciona somente como um data collector mesmo e não como uma política. enfim, eu não tomei uma decisão sobre aquela política versus o quanto que eu deveria às vezes usar a própria solução do fornecedor diretamente. E também tem um outro ponto que essas essas falhas técnicas que se tem de latência,  
**Aurelio Saraiva:** Угуm.  
   
 

### 00:16:18

   
**Maria Moreira:** que a gente já percebeu que acontece algumas vezes, né? Mas aí isso vai dando robustez pra gente ir pensando em como fazer uma solução. Mas em modelos de agentes todos eles são replicáveis para autoec. Agora as to vão ter que ser diferentes. vocês vão porque é como recebem  
**Aurelio Saraiva:** Uhum. Isso. Isso.  
**Maria Moreira:** os Isso.  
**Aurelio Saraiva:** Só que aí aí que tá eh as turas vão ser diferentes na solução final,  
**Rodolfo Ferreira De Lima:** Ele vai entrar, né?  
**Aurelio Saraiva:** né?  
**Rodolfo Ferreira De Lima:** Uhum.  
**Aurelio Saraiva:** Sabe na solução final. Porque hoje, né, eh o local que eu vou vou fazer eh análise de um documento de endereço e onde eu vou  
**Rodolfo Ferreira De Lima:** Sim.  
**Aurelio Saraiva:** coletar o endereço para fazer análise, né, é exatamente igual para consignado, exatamente igual para autoect e para homect, ou seja, né, não vai ser vai ser eh eu vou construir uma solução única para todos os produtos, né? é que agora aqui,  
**Rodolfo Ferreira De Lima:** Sim.  
**Aurelio Saraiva:** né, a gente tá solução porque tá no alto fim, né, tem uma solução diferente ali,  
**Rodolfo Ferreira De Lima:** Угуm.  
   
 

### 00:17:06

   
**Aurelio Saraiva:** mas na medida que a gente aproxima altofim também da solução, a gente também vai tombando as soluções aqui para paramizar. E aí sobre o crio, você data collector, tá? Eh, crio a gente deveria estar utilizando só para decisões, né? eu deveria estar usando, olhando apenas o único resultado ali, que eh se foi aprovado e rejeitado corona. Eu não deveria estar usando as outras as outras informações ali, né? Eh, se eu precisar fazer coleta de dados, eu deveria estar usando o RDA, tá? Eh, lá que a gente deveria estar usando. E aí, nesse ponto, eu trocaria uma ideia com o Edu. O Edu tá bem eh tá bem à frente desse ponto aí de fazer com que a gente use o RDA como ponto central de coleta de dados e não o crivo, tá? O cri a gente quer só para tomar decisão mesmo,  
**Maria Moreira:** Perfeito. Mas eu acho que culturalmente,  
**Aurelio Saraiva:** tá?  
**Maria Moreira:** Aurélio, assim tudo é coloca na política do cri, ah, não precisa se conectar com as API, por exemplo, né? Mas não vai ter nenhuma tomada de decisão, é só repassar.  
**Aurelio Saraiva:** Mhm.  
   
 

### 00:18:10

   
**Maria Moreira:** É tanto que a gente nem sabe se tipo se falhou as AP ou se falhou o crio na hora de buscar o  
**Aurelio Saraiva:** Você foi, ou se foi a nossa aplicação,  
**Maria Moreira:** dado ou se foi na nossa aplicação e você coloca uma camada intermediária,  
**Aurelio Saraiva:** né? Tem tanta camada.  
**Maria Moreira:** daí não, porque tem que ser o crime, é, o time de motores, não porque tem que ser o time de fraude e tal. Então acho que tem uma cultura, né, Creditas, que o crio é um data collector e não o RDA, mas eu acho isso ótimo assim, acho que talvez depois a gente meio que começar a padronizar como o que que tem que ser em cada coisa, porque me parece que não tá bem claro.  
**Aurelio Saraiva:** Uhum.  
**Maria Moreira:** Eu até conversei com a Miriam sobre isso, mas eu acho ótimo a gente envolver o Edu sobre esses tipos de tópicos também.  
**Aurelio Saraiva:** Isso. O Edu, o Edu tá bem à frente desse ponto, tá? E aí é, a gente já conversou bastante, conversou bastante com o time de motores e assim, muita gente com o time de motores concorda que não deveria também, tá? E assim, a ali na nova esteira de autoecity, a gente não usa o cavo para coleta de dados, tá?  
   
 

### 00:19:04

   
**Aurelio Saraiva:** A gente usa somente para tomada de decisão mesmo, né? Mas é, mas é cenas pro próximos capítulos aí. Não sei se se o Rodolfo tem mais alguma coisa paraentar aí.  
**Rodolfo Ferreira De Lima:** Não, eu só ia só colocar mais eh só mais um último ponto só para explicar em relação ao que você colocou de métricas. Hoje a gente já tem esse eh pelo menos até o do crio aqui e a a gente tá subindo essa semana o quatro e o cinco em produção nesse esquema de shadow mode, né? A gente tem ali ele eh pegando no CRM breed um passo antes e a gente executando. E aqui é interessante falar que toda a execução ela passa por uma camada nossa. Então os agentes são eh projetos lá no Lengflow, né? ele expõe ali pra gente uma IPI que a gente vai consultar e aí a gente vai passar para essa camada, a gente persiste os resultados em uma base de dados nossa também histórica de execução para que justamente a  
**Aurelio Saraiva:** Угуm.  
**Rodolfo Ferreira De Lima:** gente tem no nosso time ali uma pessoa responsável por analytics junto ali com uma pessoa responsável pela mesa de formalização para olhar a curácia, né, examinar justamente a curácia de cada agente, né, em relação ao que a analista sênor ali diria, se é um transbordo, se é uma aprovação e etc.  
   
 

### 00:20:13

   
**Rodolfo Ferreira De Lima:** Mas enfim, no final todos esses gentes, eles dão esse output estruturado que eu expliquei para você e a gente vai passar esse output para um agente decisor que baseado ali nos critérios também, né, expostos ali para analista de formalização e das análises dos agentes especialistas, ele vai dizer se foi negado, aprovado ou enfim transbordou, certo?  
**Aurelio Saraiva:** É que aqui tem o consultor,  
**Rodolfo Ferreira De Lima:** Então,  
**Aurelio Saraiva:** o consultor de alto fim, ele analisa todos esses itens de único, né? Ele pega de ponta a ponta,  
**Rodolfo Ferreira De Lima:** sim,  
**Aurelio Saraiva:** né?  
**Rodolfo Ferreira De Lima:** ele pega de ponta a ponta,  
**Maria Moreira:** Eh,  
**Rodolfo Ferreira De Lima:** ele olha o localizado.  
**Maria Moreira:** É.  
**Rodolfo Ferreira De Lima:** Para você ter noção, ele tem ali a inspeção, né? Não sei se você sabe isso aí. Ele vê onde foi tirada a foto. Ele vê ali no mapa, ele abre o mapa, o Google Maps, olha a geolocalização para ver se bate a foto com lá e tal. Então é um processo bem manual.  
**Aurelio Saraiva:** Mhm.  
**Rodolfo Ferreira De Lima:** a gente já conseguiu eh resolver boa parte desses desses problemas, né?  
   
 

### 00:21:04

   
**Rodolfo Ferreira De Lima:** a gente tá agora nessa parte da inspeção ali, eh, falando com um parceiro alguns pontos só, mas é isso, assim, eu acho que o desafio desse projeto específico é que nem você falou mesmo, os agentes e a gente justamente dispor ali dos MCPs que eles vão precisar para tomar as decisões. Eh, e a parte de arquitetura, eu concordo com você que tem que ser algo ali para fazer funcionar, mas ao mesmo tempo não dá para ser tão simples a ponto de a gente não ter controle nenhum sobre refluos,  
**Aurelio Saraiva:** M.  
**Rodolfo Ferreira De Lima:** coisas desse tipo. Então, eh, eu pensei justamente em duas tabelas principais, que vai ser uma para persistir o estado geral do lead na nossa automação e outra para ser histórica, pra gente ter esse controle analítico ali da execução dos agentes.  
**Aurelio Saraiva:** Tá show,  
**Rodolfo Ferreira De Lima:** Mas isso  
**Aurelio Saraiva:** legal.  
**Rodolfo Ferreira De Lima:** mesmo.  
**Aurelio Saraiva:** Ah, perfeito. Ah, bom, não tem mais nada por enquanto assim de de dúvida assim, assim, era mais para pegar um overview geral mesmo, né?  
**Rodolfo Ferreira De Lima:** Uhum.  
**Aurelio Saraiva:** Eh, acho que a partir da próxima semana a gente começa a ter mais algumas coisas para trocar uma ideia que eu já vejo, por exemplo, é que conversei champiar e criou uma aplicação própria lá para fazer orquestrar os agentes, né?  
   
 

### 00:22:11

   
**Aurelio Saraiva:** Aí aqui a gente tá usando o a gente tá querendo via eh via low code, né? Muita gente workflow,  
**Rodolfo Ferreira De Lima:** É, então, Aurélio,  
**Aurelio Saraiva:** né?  
**Rodolfo Ferreira De Lima:** tem esse ponto, né? Hoje a gente tá utilizando o N8N ali. Eh, mas ele tem a a questão que eu te perguntei do temporal, é porque em paralelo,  
**Aurelio Saraiva:** Угу.  
**Rodolfo Ferreira De Lima:** né, sem afetar o prazo ali, até conversei com a Maria, o low code ali ele tem vários problemas eh em relação a como a gente vai lidar com workflow longo, em relação a retentativas. Por exemplo, se um agente específico falha naquele fluxo, como a gente vai redisparar ali, né? No caso, como a gente vai vai disparar o fluxo todo, cada agente, você até tem um nível de controle de retentativas e coisas desse tipo, mas eu entendo,  
**Aurelio Saraiva:** Угу.  
**Rodolfo Ferreira De Lima:** pessoalmente falando, que a gente deveria ter uma camada nossa, que eu até eh defini ali como orquestrator, né, que vai utilizar ali temporal junto com essa tabela de estados para orquestrar a chamada dos agentes de uma forma determinística.  
   
 

### 00:23:08

   
**Rodolfo Ferreira De Lima:** Então eu penso dessa forma que a gente tem que ter essa camada a mais. Claro que isso leva mais tempo. Então assim, hoje a gente tá utilizando o low code ali justamente pra gente já ter outputs de produção. A gente já tem essas políticas rodando, políticas não, já tem esses agentes rodando em produção e persistindo os resultados para as meninas irem interando ali sobre os promptes. Mas eu concordo que da forma como tá,  
**Aurelio Saraiva:** Uhum.  
**Rodolfo Ferreira De Lima:** não é o  
**Aurelio Saraiva:** Não, não,  
**Rodolfo Ferreira De Lima:** ideal.  
**Aurelio Saraiva:** legal. Eh, assim, segue o barco aí com com 8N, né?  
**Rodolfo Ferreira De Lima:** Uhum.  
**Aurelio Saraiva:** Eh, aí depois a gente só tem que tentar depois a gente conversa, mas é como é que a gente aproxima as soluções,  
**Rodolfo Ferreira De Lima:** Aham.  
**Aurelio Saraiva:** né, de reproveitamento, inclusive, né? Eh,  
**Rodolfo Ferreira De Lima:** Uhum.  
**Aurelio Saraiva:** e aí a gente vê como que a gente tira a dependência do do R8N, né? Eh, eu acho que eu acho complicado a gente ter uma dependência de um fornecedor que eu não sei se ele vai  
   
 

### 00:23:55

   
**Rodolfo Ferreira De Lima:** Sim,  
**Aurelio Saraiva:** durar até próximo ano.  
**Rodolfo Ferreira De Lima:** eu  
**Aurelio Saraiva:** Assim, do jeito que o mercado funciona aí é muito rápido,  
**Rodolfo Ferreira De Lima:** concordo.  
**Aurelio Saraiva:** surge um outro fornecedor e e a gente fala assim, vamos trocar porque a o fornecedor atual vai lá e muda a precificação, dobra e a gente tem que correr, refazer tudo, né?  
**Rodolfo Ferreira De Lima:** E tá lado lá.  
**Aurelio Saraiva:** É bem comum.  
**Rodolfo Ferreira De Lima:** É.  
**Aurelio Saraiva:** Acaba tendo eh vendo loquin,  
**Rodolfo Ferreira De Lima:** O Aham.  
**Aurelio Saraiva:** né? Bem forte.  
**Rodolfo Ferreira De Lima:** E assim, se a gente fosse ali para uma solução, olhando, né, pro temporal, eu sei que vocês colocaram, contrataram o temporal cloud ali, mas ele tem também, ele é open source também, né? A gente poderia colocar ele como self provider em último caso,  
**Aurelio Saraiva:** Eh, sim.  
**Rodolfo Ferreira De Lima:** né?  
**Aurelio Saraiva:** Em último caso a gente poderia colocar como verão perce a gente teria acesso.  
**Rodolfo Ferreira De Lima:** Beleza? Que é isso,  
**Aurelio Saraiva:** Fechou,  
**Rodolfo Ferreira De Lima:** né?  
**Aurelio Saraiva:** gente.  
**Rodolfo Ferreira De Lima:** Fechou.  
**Aurelio Saraiva:** Valeu aí.  
**Maria Moreira:** Obrigada, pessoal.  
**Rodolfo Ferreira De Lima:** Aurélio, obrigadão,  
**Aurelio Saraiva:** Valeu.  
**Maria Moreira:** M.  
**Rodolfo Ferreira De Lima:** viu?  
**Larissa Castioni:** Valeu, gente.  
**Rodolfo Ferreira De Lima:** Até mais.  
   
 

### A transcrição foi encerrada após 00:24:57

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr