# ð Observações  

 jun. 15, 2026

## \[OL/AAH\] Refinamento Técnico

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com)

Anexos [\[OL/AAH\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjA2MTVUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?usp=drive_web&tab=t.ubs0irjbsvmn) 

  
  

### Resumo

Reunião explorou a arquitetura de pendências e o fluxo operacional, culminando na unificação de categorias de recusa.  
  
**Estrutura de dados discutida**  
A equipe explorou uma estrutura para gerenciar motivos de pendência, permitindo distinções essenciais entre produtos financeiros variados.  
  
**Fluxos operacionais analisados**  
O debate focou em separar o refluxo do descarte e identificar quando resoluções exigem intervenção interna versus autonomia via autoatendimento.  
  
**Decisão sobre categorias unificadas**  
Foi decidido unificar motivos de pendência e recusa sob 1 categoria, visando simplificar a interface e a gestão de fluxos.

  
  

### Próximas etapas

  - \[Renan Santos\] Enviar link: Enviar o link do projeto para o Kiro.
  - \[Renan Santos\] Atualizar Jira: Atualizar as pendências no sistema Jira.
  - \[O grupo\] Investigar sistema MDO: Analisar as funcionalidades do sistema MDO com mais detalhes para embasar o desenvolvimento.
  - \[O grupo\] Verificar contexto de negócios: Validar com Érica se existe um contexto de negócios definido sobre recusas e descartes de propostas.
  - \[Renan Santos\] Discutir Regras: Discutir com a equipe de produto os detalhes sobre a regra de negocio para o descarte de propostas em casos de reprovacao.
  - \[Renan Santos\] Validar Cenarios: Validar os cenarios de tratamento interno e pendencias com as areas responsaveis para definir o fluxo operacional correto.
  - \[O grupo\] Definir Decisoes: Estabelecer o local e o responsavel pela tomada de decisao sobre o descarte de propostas como uma definicao de negocio.
  - \[Renan Santos\] Agendar reuniao: Agendar reunião com Tati e Erika para discutir a estruturação de pendências e recusas. O objetivo é validar a proposta de agrupar motivos e entender a necessidade de diferenciação na interface.
  - \[The group\] Realizar treinamento: Realizar o treinamento obrigatório corporativo. O prazo para conclusão é até a próxima semana.

  
  

### Detalhes

  - **Criação da estrutura de motivos de pendência**: Renan Santos explica a necessidade de estabelecer uma estrutura para listar motivos de pendência antes do desenvolvimento do backoffice, funcionando como uma dependência para outras funcionalidades. A estrutura visa permitir que o usuário do backoffice cadastre e gerencie esses motivos, com a possibilidade de edições futuras.
  - **Alinhamento de terminologia**: Renan Santos esclarece que o termo "tesque" utilizado na conversa refere-se, na verdade, a "atividade" ou "tarefa" no sistema de backend de análises, termo confirmado por Gustavo Bertolino ([00:01:09](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.36vp7d813mrc)).
  - **Diferenciação por produto**: Discute-se a necessidade de distinguir motivos de pendência por produto, como documentos de renda para home versus auto. Marcelo Rodrigues enfatiza que políticas de crédito variam conforme o produto, logo, a diferenciação na base é essencial ([00:01:52](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.e6v2f44ndbep)).
  - **Estrutura de dados base**: Renan Santos propõe uma estrutura de dados base que contenha o tipo de pendência, situação/contexto e ação necessária, baseando-se em um modelo de sugestão similar ao componente de tarefa já existente no Confluence ([00:03:36](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.b2k2w2e6ueqd)).
  - **Uso de categorias de pendência**: Renato Filippelli questiona os campos necessários para a API de cadastro. O grupo discute a utilidade de categorias hierarquizadas (como as hashtags usadas atualmente no sistema legado) em comparação com uma estrutura mais simplificada e direta para a nova experiência ([00:04:38](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.qsvc479ii1ri)).
  - **Regra de análise um para um**: Marcelo Rodrigues destaca a importância de manter a análise de backoffice como um processo "um para um" (ex: uma análise de residência critica apenas o comprovante de residência) para facilitar a futura automação por agentes de inteligência artificial ([00:06:15](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.qq6jgpowp655)).
  - **Textos para interface e clientes**: Renan Santos argumenta que a tabela de motivos de pendência deve conter versões internas (para backoffice) e externas (para o cliente final/WhatsApp), visando centralizar a informação e evitar traduções repetitivas no front-end ([00:08:11](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.ky30em69o4lh)).
  - **Dados necessários no front-end**: O grupo debate se o front-end precisa exibir a descrição completa do motivo ou apenas utilizar enumeradores (Enums) para filtrar tarefas. Conclui-se que o front-end precisa filtrar a lista de pendências específica da tarefa, sem necessariamente exibir todo o texto descritivo na interface de usuário ([00:10:14](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.1nkrvrbjuy9k)).
  - **Análise do sistema MDO**: O grupo analisa a interface antiga (MDO) para entender como o refluxo e as pendências são tratados atualmente, identificando que o sistema utiliza combos fixos e hashtags que são persistidos na linha do tempo ([00:14:39](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.cps4zn7q3pfq)) ([00:19:04](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.u59a018grluu)).
  - **Distinção entre Refluxo e Descarte**: Marcelo Rodrigues alerta que estão sendo tratadas duas funcionalidades distintas na mesma interface: "refluxo" (pendência) e "descarte" (reprovação). O grupo debate a necessidade de separar esses fluxos para evitar confusão operacional ([00:21:15](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.perzk9j1j0t4)) ([00:22:48](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.gyhgbruxfijc)).
  - **Automação do descarte de propostas**: Discute-se se a rejeição de uma tarefa deve automaticamente descartar a proposta. Renan Santos e Gustavo Bertolino ponderam que o descarte é uma regra de negócio que deve ser decidida pela Unidade de Negócio (BU) ou pelo orquestrador, e não necessariamente pela tela de tarefa ([00:22:01](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.8k0m813jej6m)) ([00:25:21](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.3tdcyux3nbrn)).
  - **Fluxos de resolução**: O grupo explora cenários onde a pendência é resolvida internamente pelo comercial ou por comitês, versus pendências que exigem ação do cliente via autoserviço ([00:26:13](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.2y7ypklc46r6)) ([00:54:28](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.gdn9pw1ypr1z)).
  - **Consolidação do cadastro**: Marcelo Rodrigues sugere que, idealmente, a aplicação deveria consultar um único cadastro (CRUD) para verificar se um motivo de pendência implica automaticamente em descarte, unificando a lógica de negócio ([00:35:56](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.sqlewvxh6ev0)).
  - **Mapeamento de Status**: Discussão técnica sobre os status da tarefa (\`created\`, \`pending\`, \`rejected\`, \`completed\`) e como a transição desses status impacta o orquestrador e o fluxo da proposta ([00:37:56](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.yj2w8vbubihm)) ([00:47:59](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.b6kbnbuwjvmh)).
  - **Geração de Tarefas Automática**: Gustavo Bertolino e Marcelo Rodrigues explicam que, ao criar um step de backoffice, o sistema cria automaticamente a tarefa de análise correspondente na LAP, utilizando o nome do step como categoria de referência ([00:40:07](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.bazmp990m9zx)) ([00:42:19](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.5v03n4aa2raa)).
  - **Necessidade de verificação de cenários**: O grupo concorda que é necessário validar os cenários específicos de "resolução interna" e fluxos de descarte com os responsáveis de negócio, visto que a automação desses casos ainda apresenta incertezas ([00:53:47](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.bocy0iradcp4)) ([00:55:13](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.wmcdwuib2e2c)).
  - **Tarefas de Backoffice e Fluxo de Trabalho**: Renan Santos apresenta um exemplo em que uma tarefa de backoffice gera outra para um time diferente, como a transição entre análises de crédito e formalização. Marcelo Rodrigues (Marcelinho) questiona essa abordagem, argumentando que a premissa original discutida com Aurélio era de um fluxo "um para um", mas que o cenário atual de "análise guarda-chuva" quebra essa expectativa ([00:56:18](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.szygl1c0tjfx)). O grupo discute a necessidade de tratar tais tarefas de forma isolada, reconhecendo que diferentes departamentos, como o time de formalização e o comercial, possuem funções distintas e restrições de treinamento que impedem a execução de todas as etapas pelo mesmo grupo ([00:57:04](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.z4k8pmku4pgd)).
  - **Interação com o Cliente e Formalização**: Marcelo Rodrigues (Marcelinho) esclarece que o time de formalização não possui treinamento para interagir diretamente com clientes, o que exige que o comercial assuma essa comunicação em casos específicos, criando uma nova tarefa de backoffice. O grupo debate se isso constitui uma operação assistida ou um fluxo de pendência, com Renato Filippelli questionando se essas situações seriam exceções que não deveriam migrar para a nova esteira, dado o custo operacional e a complexidade ([00:58:38](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.yvnq6i84d5g6)) ([01:01:09](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.9v97omu5kder)).
  - **Casos Atípicos e Resolução Interna**: Renan Santos aponta cenários em que a resolução exige intervenção interna, como dados incorretos da Monicar ou problemas específicos de placas, onde o usuário final não tem autonomia para corrigir a informação sozinho ([01:02:07](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.t6o7e1pu8ocu)). Vinicius Rodrigues sugere alinhar com o time de formalização para identificar quais cenários realmente impedem a autonomia do cliente e verificar se são apenas casos raros ou se existem situações desconhecidas que impactam o fluxo ([01:02:50](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.c0bxij7uom3b)). Renan Santos informa que Tati está consolidando uma tabela oficial com esses cenários e que futuras conversas são necessárias ([01:03:58](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.k6lceab4z31h)).
  - **Estrutura da Interface e Categorização de Pendências**: Renato Filippelli questiona a necessidade de definir regras de negócio para a estrutura da interface, destacando a necessidade de saber se haverá diferenciação entre "pendência" e "rejeição" no banco de dados para configurar a interface adequadamente ([01:05:14](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.km6d3pb1sku)). Renan Santos explica que a interface atual distingue os tipos de reprovação e pendência, exigindo informações específicas na tabela de controle para cada caso ([01:06:03](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.zbd5v1ddssjr)). Marcelo Rodrigues (Marcelinho) propõe unificar esses motivos sob uma categoria única de "pendência" para simplificar a experiência do usuário e a gestão dos motivos de recusa, independentemente do fluxo de descarte do lead ([01:06:47](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.j37b7iftj1wm)).
  - **Próximos Passos e Agenda**: Renan Santos encerra a discussão, pontuando a necessidade de uma definição por parte da equipe de Design e Negócios (Tati e Érica) sobre a proposta de agrupar as pendências e a estrutura de fluxo ([01:07:32](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.t8pc4sc6d5o5)). Ficou decidido que Renato Filippelli continuará avançando com o trabalho na interface conforme possível, enquanto Renan Santos agendará uma reunião focada com as partes interessadas necessárias para resolver essas dúvidas de negócio ([01:08:26](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.41uh57se4zm8)).
  - **Aviso sobre Treinamento Obrigatório**: Ao final da reunião, Renan Santos relembra os participantes sobre a necessidade de realizar um treinamento obrigatório, disponível durante a semana, reforçando que, embora o sistema exija interação página por página, é um requisito necessário para todos ([01:10:11](https://docs.google.com/document/d/1ZdJrn_f65tBi_FYrvTHM99KVS7HNZW03c0ZkKNCPrxk/edit?ouid=108913238464406425154#heading=h.96eixslm040a)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=VPw08c5r6lgJHwOTBx6rDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 15, 2026

## \[OL/AAH\] Refinamento Técnico - Transcrição

### 00:00:00

  

**Renan Santos:** at de uma conversa que a gente teve com Auréli sobre refluxos e daí a gente entendeu que o essa lista de motivos ela precisava acontecer antes, né? Porque ela é uma dependência prosups e para pro backoffice agora. Então a gente combinou de puxar aqui. Lembrando que apesar de eu colocar lista aqui, tá? Na verdade não é lista, tá? A gente fez uma estrutura para listar motivos de pendência. Seria basicamente isso, né? a gente vai criar estrutura, a gente não vai necessariamente cadastrar já uma lista completa, a gente só precisa ter onde cadastrar, que ainda não exige, tá? E é um pouco do que a gente conversou hoje, desculpa, então Aurélio deu uma sugestão de ter também o no backoffice, tá? Seria uma bloquinha mais lá do backoffice para permitir que o próprio usuário do backoffice se cadastre. Eh, não sei se editar também a gente tem que ver depois, né, se teria teria que ter opção de editar porque deixa que chega mais complexo, mas daí é papo para pro discover aqui. Mas o principal mesmo é a esse recurso na lo que eu consiga baixar a lista, baixar requisitar ali a lista de pendências filtrando por eh tesque, tipo de tesque, porque cada tesqueo de de tesque,

  
  

### 00:01:09

  

**Renato Filippelli:** O que que é tesque? Já começa as perguntas aqui.

**Renan Santos:** eu eu botei tesque aqui considerando a tarefa, tá? Porque o nome a gente tá usando, apesar de ser decisões assistidas, a gente tava considerando um tarefador, uma tarefa. Então, cada item de uma decisão assistida, acho que no portal tem até outro nome lá, não sei se vocês vão lembrar aí, o Gustavo talvez que tá mais

**Gustavo Bertolino:** Lá é atividade no front,

**Renan Santos:** presente no

**Gustavo Bertolino:** mas do ponto de vista de backend é o sobre recurso de análises da LP.

**Renan Santos:** FL, tá como? Eh, atividade. Então, seria isso, tá?

**Gustavo Bertolino:** Atividade.

**Renan Santos:** Seria a atividade, que é o que vai aparecer lá. Só deixa eu que eu acabei de lembrar que eu não coloquei o Kiro na agenda. Eu vou mandar o link para ele aqui.

**Gustavo Bertolino:** Eu eu eu pinguei ele, tá?

**Renan Santos:** Ah, boa.

**Gustavo Bertolino:** Mas pode incluir ele também.

**Renan Santos:** Valeu. Não, mas eu ia mandar o link para ele mesmo para mais rápido.

**Gustavo Bertolino:** É,

**Renan Santos:** Depois eu atualizo a J.

**Gustavo Bertolino:** eu mandei para ele já.

  
  

### 00:01:52

  

**Renan Santos:** Fechou?

**Gustavo Bertolino:** Tá.

**Renan Santos:** Eh, deixa eu voltar pra tela aqui. Então, seria aqui a gente colocou um exemplo, né? Então, sei lá, se fosse um uma pendência de eh documento eh que tem mais de 90 dias, mais de 3 meses, que geralmente a gente não aceita. Tem que ser nos últimos três meses, seria aqui um da do tipo de tarefa renda. E de novo aqui é só o exemplo, tá? para tudo, tanto pro nome das coisas aqui, quanto paraa informação. Coloquei só para ficar mais claro, não sei o nome que tá lá na no análises, né, que acho que é o de tarefas ali, como que a gente tá categorizando uma tarefa de renda, mas seria isso aqui o mesmo paralelo a isso, tá? Produto, a gente ficou um pouco na dúvida se deveria diferenciar para produto, por exemplo, eh documentos de renda de home e de auto podem ter motivos de pendências diferentes? A gente não tem certeza. Provavelmente podem. É, o Marcelinho trouxe ali.

**Marcelo Rodrigues (Marcelinho):** Com certeza, cara.

**Renan Santos:** É que o documento é de É,

**Marcelo Rodrigues (Marcelinho):** Você tem dúvida disso?

**Renan Santos:** então o documento é de renda, né?

  
  

### 00:02:48

  

**Renan Santos:** Mas vamos O que que eu imagino é que o documento Não,

**Marcelo Rodrigues (Marcelinho):** Política, cara,

**Renan Santos:** então mas não tem não, mas aqui não é política, né? Tá bom,

**Marcelo Rodrigues (Marcelinho):** política é diferente.

**Renan Santos:** pode ser isso.

**Marcelo Rodrigues (Marcelinho):** É, é,

**Renan Santos:** É, pode

**Marcelo Rodrigues (Marcelinho):** é uma parte de uma política.

**Renan Santos:** ser.

**Marcelo Rodrigues (Marcelinho):** Minha política permite com negociação do fundo que é 30 dias, outro 90. Cara, quase certeza que vai mudar. Acho que eu não assumiria. Desculpa cortar. Mas aqui

**Renan Santos:** Não, de boa, de boa. Então, seria aqui tipo produto, né, para ter certeza de qual que é o produto. Eh, e tem uma descrição, essa aqui eu eu coloquei como sugestão Pro and Solution aqui com base no que a gente tem no front, tá? Eh, mas na tabela e inclusive tá listada aqui, essa aqui, ó, é refluxos consolidados. Deixa eu mostrar ela para vocês verem. Ela também tenta, então ela vai ter aqui, ó, já tem o componente tarefa, tá? Que é o seria o tesque que eu dei o exemplo ali.

  
  

### 00:03:36

  

**Renan Santos:** A gente tem o tipo de pendência, que é o nome da pendência em si. Eh, tem até um campo a mais aqui que eu não considerei lá, que é o motivo, né? Válido, residência fora. Ah, e aí tá aqui, ó, situação contexto, que tem as duas duas coisas, situação contexto e ação necessária. É mais ou menos parecido com o que eu coloquei ali como, ã, problema solução, tá? Mas é de novo, a o que tá aqui no confluence que eu tava mostrando antes é mais uma sugestão que a gente tava pensando ali como deveria ser. Talvez tenha que ser mais parecido com o que tá nessa tabela aqui, tá? Eh, eu não sei porque que, por exemplo, responsável pela solução. Ah, já tem aqui o interno, vou até falar que tava tudo igual, né? Mas isso aqui faz diferença pra gente também, tá? Saber quem que resolve. Provavelmente mudaria pro orquestrador ali, sei lá, que a decisão que ele tomaria. Eh, etapa do fluxo talvez seja menos importante para essa categorização,

**Renato Filippelli:** Так.

**Renan Santos:** prioridade também, tá? Mas é mais nessa linha aqui, tipo uma estrutura base de dados que a gente consiga ter essas informações.

  
  

### 00:04:38

  

**Renato Filippelli:** Tá. A gente tem vários domínios, estamos falando de várias coisas aqui, né? Motivo de pendência, ele vai ser esse trechinho,

**Marcelo Rodrigues (Marcelinho):** Ja.

**Renato Filippelli:** motivo de dependência. Vamos pensar nessa caixinha da API de a gente cadastrar. Eu preciso ter o qu idealmente somente o texto interno e texto externo, certo? Ou tem mais coisas?

**Renan Santos:** Eh, motivo que eu não sei exatamente ente qual que é o uso hoje lá, tá? Eu acho que é só uma explicação porque eu provavelmente posso ter ah, por exemplo, aqui, ó, eu ten eles tem um tipo de pendência aqui, ó. Então, isso aqui seria o nome lá que a gente tava considerando da da pendência em si, só que aqui é um nome descritivo, a gente precisaria do nome enumerado. Eh, mas eles têm uma categorização que na prática eu não sei se é útil, tá? O quão ou o quanto é útil para eles lá. Eh, eles provavelmente fizeram paralelo do como é usado hoje, tá? Hoje eles não têm necessariamente,

**Marcelo Rodrigues (Marcelinho):** Isso

**Renan Santos:** acho que eles têm, né, Marcelinho, como selecionar o motivo.

  
  

### 00:05:35

  

**Renan Santos:** Eh,

**Marcelo Rodrigues (Marcelinho):** tem é porque

**Renan Santos:** mas a eu não sei porque que eles têm a questão da hashtag aqui. Essa hashtag normalmente é para eles colocarem na é para eles colocarem na mensagem

**Marcelo Rodrigues (Marcelinho):** é um combo, é um combo, é, é um combo fixo,

**Renan Santos:** lá.

**Marcelo Rodrigues (Marcelinho):** na verdade. Essa hashtag eh pré-cadastrado. É, na verdade, eu acho que até hard código, se eu não me

**Renan Santos:** Quando quando você diz combo,

**Marcelo Rodrigues (Marcelinho):** engano.

**Renan Santos:** eu tenho que pelo primeiro selecionar esse aqui e daí se eu selecionar pendente,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Renan Santos:** ele mostra uma lista de opções para documento pendente,

**Marcelo Rodrigues (Marcelinho):** isso. Hierarquizado.

**Renan Santos:** subcategoria.

**Marcelo Rodrigues (Marcelinho):** Isso aí, tipo, meio que área. Ah, área o quê? Comercial. Aí depois carrega uma subárea. Ah, comercial o quê? Documento de não sei o quê.

**Renan Santos:** É, considerando a experiência nova, a gente não precisa subir categoria, seria uma categoria só.

  
  

### 00:06:15

  

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** E aí o cadastro, eles identificam lá qual que é a melhor forma, se usa o documento inválido junto ou se faz um para cada um, tá? Aí eu não tenho certeza se é necessário ter algum tipo de categorização na base para tipo de pendência,

**Marcelo Rodrigues (Marcelinho):** é que acontece.

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** Eh, isso é um ponto importante, tá? Vale muito a gente discutir eh qual que é a visão ali que o AOR trouxe pra gente. Aqui é sempre um para um obrigatoriamente. Então, por exemplo, eu faço uma análise de residência,

**Renato Filippelli:** Так.

**Marcelo Rodrigues (Marcelinho):** comprovante de residência. Eu não posso criticar nada além do comprovante de residência. Ah, mas eu vê que tal coisa tá errada. Paciência, você vai criticar o de residência. Por quê? Porque depois a gente quer automatizar isso para um agente de A. Se a gente misturar mais de uma análise vai dar problema. Então, por esse ponto de vista, quando a gente tá fazendo uma análise de backoffice do tipo residência, a gente só critica residência.

  
  

### 00:07:05

  

**Marcelo Rodrigues (Marcelinho):** É diferente hoje lá. Hoje cabe para uma pessoa, ela analisa várias coisas, entendeu? Então, por isso que a gente toma cuidado com essa realmente com essa construção do que é hoje, porque hoje é genérico e aí você pode ter 1000 documentos diferentes. Então, acho que só esse cuidado aí, tá? E aí, só que aí assim ainda fica um receio, será que a gente consegue seguir com esse um para um mesmo? porque ele é mais estrutural, isso é meio perigoso. Eu não consigo criticar mais uma coisa nesse formato que a gente tá fazendo de estrutura,

**Gustavo Bertolino:** õ

**Marcelo Rodrigues (Marcelinho):** tipo mais de uma, o que eu quero dizer assim, tem uma atividade de residência atribuída, entendeu? A partir de uma análise de residência, não consigo atribuir outra coisa. É um para um. Residência reabre residência, tá? Acho que só esse cuidado pra gente ter aqui na na hora que for construir aí.

**Renan Santos:** Boa. E aí, só um ponto eh a mais que essa situação com texto ação necessária, ela é do ponto de vista da de um humano consultor ou poderia ser um agente, eh, que não necessariamente é um texto que eu deveria mostrar pro cliente final, pelo menos não exatamente dessa forma.

  
  

### 00:08:11

  

**Renan Santos:** Então, e a gente tava conversando sobre a questão de texto para cliente final, tá? o cliente final também vai receber por conta do autoserviço essa informação para ele resolver sozinho. Então eu precisaria de uma versão desse texto, a não ser que a gente crie uma versão de usuário visível com backofice, né? Poderia ser uma só. Eh, mas caso eu queira um texto para o backoffice, instruindo o backoffice e outro texto pro usuário para instruir o usuário, talvez eu tivesse que ter informações diferentes. Por que colocar isso numa tabela, tá? Para evitar a tradução dessa informação em vários locais. Então, vou ter uma lista de pendentes aqui lá no front web. Eu vou informar de uma forma, eu tenho um texto, título, um texto descrição, eh, para cada motivo de pendência, mas numa no WhatsApp, por exemplo, para uma IA responder pelo WhatsApp, a IA precisa dessa informação. Talvez a IA com esse texto aqui, ela consiga interpretar para uma mensagem pro usuário, tá? Eh, mas o web não, porque o web é um texto mais fixo. Eh, e eu a na minha visão seria legal ter tudo junto numa tabela para evitar que o front lá fique traduzindo para cada motivo de pendência essa informação, tá?

  
  

### 00:09:16

  

**Renan Santos:** Então, seria, talvez seriam mais textos aqui, que acho que é o que o Renato até falou de interno externo, né? talvez um texto interno, que seria esse aqui, esse combo aqui, e uma versão dessa externa que é pro texto que o cliente pode ler, por exemplo, que pode chegar pro cliente. Então, acho que o escopo dessa lista seria isso,

**Renato Filippelli:** Bom, e a gente tá,

**Renan Santos:** tá?

**Renato Filippelli:** a gente mudou o nome ali da componente tarefa, né? Não poderia ser uma coisa que a gente já trabalha com orquestrador, a mesma informação que tem

**Renan Santos:** Aqui, cara,

**Renato Filippelli:** lá.

**Renan Santos:** esse essa tabela aqui é visão de negócio, tá? Então não tem nada relacionado ao que a gente usa, não tem nada em inglês, não vai ter nada relacionado ao que a gente usa já atualmente nas bases. Eh, então acho que tem liberdade para criar da forma que fizer mais sentido pra gente, tá? Tanto a nomenclatura aqui, componente, tarefa, componente a gente já considera como faz sentido, tá? Eh, tesques faria mais sentido porque a gente tem que chamar um tarefador ou um nome, acho que até Gustavo mandou ali, como é como a gente chama lá num análise ou até o nome análise, né?

  
  

### 00:10:14

  

**Renan Santos:** análises typees, sei lá, análise de alguma coisa, tentar associar com o que a gente tem, tá?

**Renato Filippelli:** Так.

**Renan Santos:** Mas a informação que vai ser cadastrada, aí eu fico um pouco na dúvida se precisa ser, se eu preciso desse texto residência, por exemplo, em alguma interface de alguma forma, talvez não. Aí eu poderia considerar só o Enum cadastrado, porque pro código eu sei que vou precisar. Eu tenho que entender um pouquinho melhor aqui o o que que faz sentido, o que que é necessário de informação de fato português aqui, vamos dizer assim, um cliente com um usuário lê, eh, e o que que não é necessário, que a gente pode usar algum enumerador, né, algo do tipo.

**Marcelo Rodrigues (Marcelinho):** É, eu acho que nem é necessário mesmo. Acho que essa ideia do componente tarefa para você conseguir linkar lá na interface web paraa tarefa de residência do

**Renato Filippelli:** É, só vai aparecer as pendências referente a esse processo que já está cadastrado na na análises,

**Marcelo Rodrigues (Marcelinho):** step.

**Renato Filippelli:** né? A análises já foi criada com base em alguma pendência e algum

**Renan Santos:** Isso já tem essa sensação.

**Renato Filippelli:** componente.

**Marcelo Rodrigues (Marcelinho):** Isso, exatamente.

  
  

### 00:11:11

  

**Marcelo Rodrigues (Marcelinho):** É um para um step análise. É um para um. É isso mesmo. Então,

**Renato Filippelli:** Beleza?

**Marcelo Rodrigues (Marcelinho):** criou o step, eh, criou o step pending do tipo backofice, automaticamente a LAP já criou análises e ele se

**Renato Filippelli:** Boa. Mas aí a análises vai trazer uma lista,

**Marcelo Rodrigues (Marcelinho):** cadastra.

**Renato Filippelli:** um para N de motivos daquele tipo de backofice que vai ser residência ou alguma outra

**Renan Santos:** É isso. O o o backoffice, por exemplo, ele vai ter que usar essa informação aqui para filtrar pela tarefa.

**Renato Filippelli:** coisa.

**Renan Santos:** Então, a hora que você tiver na tarefa que é de residência, ele vai usar isso aqui para poder filtrar a lista específica de residência. Então, ele não precisa exibir o texto, ele só precisa poder fazer um filtro ali por residência aqui,

**Renato Filippelli:** Mhm.

**Renan Santos:** sei lá, para sei se vai ter algum nome a mais. Eh, e aí o restante aqui ele vai listar. Aí tem que entender o, por exemplo, no nosso caso, seria esse aqui, tá? o mais correto, ele estaria quatro motivos de pendência para residência, que são esses quatro aqui.

  
  

### 00:12:00

  

**Renan Santos:** Eu não preciso do do combo misturado ali. Eh, e a descrição tá um pouco na dúvida, porque na nossa interface, no nosso exemplo de interface atual, não tem uma parte para descrever o que que é esse, por exemplo, se eu escrever a residência pendente, ele não tem uma descrição do que que é residência pendente. Eh, é bem provável que o pessoal esse texto aqui mais interno, pessoal de formalização, provavelmente, eh, eles têm acesso a uma tabela lá que tem essa informação hoje já numa planilha. Eh, mas poderia ser incluído se, sei lá, Zar entender que faz sentido ter ou se for uma necessidade deles de poder ter mais claro o que que que tem que fazer, né? Mas realmente não não não faz muito sentido aqui o talvez para quem vai atuar, porque aqui eu tô marcando residência pendente com para quem vai atuar quando receber um residência pendente, considerando aqui que é atuação humana,

**Marcelo Rodrigues (Marcelinho):** Так.

**Renan Santos:** tá? Vamos dizer que é comercial, eles poderem saber qual que é o motivo da pendência com descritivo mais claro e o que que eles deveriam fazer, sabe? Que é mais para isso o texto, por isso que não tá na interface, talvez, né? E esse cliente via consultor ou interno,

  
  

### 00:12:57

  

**Renato Filippelli:** อ

**Renan Santos:** eh, aqui o cliente via consultor seria o que a gente consegue automatizar pro cliente, a maioria deles, não sei se todos aqui teria que ver, tá? Eh, e o interno é não depende do usuário.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Até tem um exemplo aqui, ó. Ah, esse aqui é um exemplo de descarte mesmo. Descarte por risco fora da política.

**Marcelo Rodrigues (Marcelinho):** Tá misturado, né?

**Renan Santos:** É, eles usaram uma lista eh agrupada.

**Marcelo Rodrigues (Marcelinho):** É, eu acho que aquela aquele motivo da discussão que tá dando treta é por causa disso. Aquilo lógico que ele tá discutindo dois em um. Eu acho que vale a gente fazer discussões separadas, porque o motivo de refluxo, eu acho que a gente não tem nenhum caso que não pode expor para um consultor, por exemplo. Agora, o de descarte, sim, que é aquele ponto que a gente falou fora da política, etc. aquele ponto que a gente tava falando que pode expor ou não. Então, acho que são dois cenários.

**Renan Santos:** É, eu tô um pouco em dúvida também se a pendência que é passível de refluxo, teria uma informação que eu não poderia abrir, né?

  
  

### 00:14:01

  

**Renan Santos:** Tipo,

**Marcelo Rodrigues (Marcelinho):** Hoje não

**Renan Santos:** é que hoje não, hoje não tem, né, cara,

**Marcelo Rodrigues (Marcelinho):** tem.

**Renan Santos:** hoje a pendência não tem nota, né? A nota é pública porque ela vai na linha do tempo. Eles eles penciam e escrevem na linha do tempo o que que eles entendem, pensando na mestira atual. Eh, mas o motivo o motivo quando eu recuso,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Renan Santos:** quando recuso não tem nota daí, né, Marcelo?

**Marcelo Rodrigues (Marcelinho):** Não, então quando recusa tem,

**Renan Santos:** por

**Marcelo Rodrigues (Marcelinho):** porque aí tem aquele motivo oculto, aquele que eu falei do código,

**Renan Santos:** descarta.

**Marcelo Rodrigues (Marcelinho):** aquele ali que eu tava falando do código era, na verdade relacionado mais à questão do descart.

**Renan Santos:** Isso,

**Marcelo Rodrigues (Marcelinho):** É o

**Renan Santos:** mas não é um texto, não é um texto aberto, né?

**Marcelo Rodrigues (Marcelinho):** descarte

**Renan Santos:** Não tem um campo aberto paraa pessoa descrever. Eu tenho uma descrição do motivo, tipo que tá aqui, ó. Se eu descartar por risco fora da política,

**Marcelo Rodrigues (Marcelinho):** isso não,

**Renan Santos:** eh, até até que não

  
  

### 00:14:39

  

**Marcelo Rodrigues (Marcelinho):** mas o combo o combo de pendência também não é o combo de pendência ele até tem

**Renan Santos:** tenha.

**Marcelo Rodrigues (Marcelinho):** uma nota adicional pra pessoa falar, mas a opção lá é fixa também do tipo de é por a

**Renan Santos:** Tá falando BDO.

**Marcelo Rodrigues (Marcelinho):** hashtag é um combo,

**Renan Santos:** BDO.

**Marcelo Rodrigues (Marcelinho):** não é que ele preenche a hashtag na mão da cabeça dele. É um combo que ele seleciona qual hashtag que ele quer. Aí ele tem o último. Depois que ele preencher os dois níveis de hashtag, aí sim abre uma descrição adicional para ele escrever o que ele quer ali. Mas só que o que vale mesmo ali são as hashtags que inclusive o pessoal tira métrica e aquilo ali é combo, é pré-cadastrado.

**Renan Santos:** Tá, mas não é texto aberto, então, né? Eles não têm um campo aberto para descrever,

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** que é o nosso problema lá de notas lá.

**Marcelo Rodrigues (Marcelinho):** então não. E tem o campo aberto, que é o que eu falei assim, seleciona um,

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** seleciona outro, ele tem mais um campo aberto embaixo, só que os dois já selecionam o que você quer.

  
  

### 00:15:26

  

**Renan Santos:** tem

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Ó,

**Gustavo Bertolino:** eu acho que é melhor a gente pegar o MDO e olhar isso com mais detalhe,

**Marcelo Rodrigues (Marcelinho):** quer tem uma

**Gustavo Bertolino:** né? senão a gente fica meio que perdido.

**Mateus Alcova:** Cara, isso que eu ia falar,

**Marcelo Rodrigues (Marcelinho):** melhor aí mesmo.

**Mateus Alcova:** vocês estão falando aí é de o de uma de um painel bem antigo,

**Marcelo Rodrigues (Marcelinho):** Aí mesmo.

**Gustavo Bertolino:** É.

**Marcelo Rodrigues (Marcelinho):** Ficha de ficha deles.

**Mateus Alcova:** né?

**Renan Santos:** tarefa aqui.

**Marcelo Rodrigues (Marcelinho):** Aí mesmo, ó. Vai em voltar para cadastro,

**Renan Santos:** Eu

**Marcelo Rodrigues (Marcelinho):** ó. Aliás,

**Renato Filippelli:** M.

**Marcelo Rodrigues (Marcelinho):** não, que ele tem que tá lá paraa frente.

**Gustavo Bertolino:** É, pega um lá em na tela de formalização ou na na busca,

**Marcelo Rodrigues (Marcelinho):** Análise.

**Gustavo Bertolino:** na

**Renan Santos:** não vou,

**Marcelo Rodrigues (Marcelinho):** É

**Renan Santos:** eu não vou ter acesso a de formalização com meu usuário.

**Gustavo Bertolino:** listagem.

**Renan Santos:** Se conseguir pegar um e mandar o link, eu compartilho aqui.

  
  

### 00:16:02

  

**Gustavo Bertolino:** Pegar aqui.

**Marcelo Rodrigues (Marcelinho):** isso.

**Gustavo Bertolino:** Pera aí.

**Renan Santos:** Eu tenho processamento que não dá porque é o coisa, é, eu só tenho de produção acesso à formalização. Que que eu posso? também conversal.

**Marcelo Rodrigues (Marcelinho):** A gente tem que tomar cuidado porque essas telas são tão antigas. E foi ajuste, vai e vem. Então não sinceramente faz sentido a operação tal.

**Renan Santos:** Mas dando um exemplo,

**Renato Filippelli:** Eh

**Renan Santos:** dando um exemplo aqui, ó, do descontinuar, que é o que você estava falando. Esse aqui é o descarte, né? Quando eu quero descartar a proposta,

**Marcelo Rodrigues (Marcelinho):** Isso

**Renan Santos:** eu tenho um primeiro filtro que eu quero aqui, ó, renda cliente não comprova. Deixa eu ver se tem algum que vai ter como.

**Marcelo Rodrigues (Marcelinho):** aí,

**Renan Santos:** Esse aqui não tem como, né? Ó, tipo, ele não tem uma segunda opção. Ele tá com a categorização aqui, ó. Sem interesse seria o tipo e o textinho aqui seria o motivo lá,

**Gustavo Bertolino:** O

**Renan Santos:** que é o que a gente viu na tabela antes ali.

  
  

### 00:16:54

  

**Renan Santos:** Então ele não tem uma uma categorização.

**Marcelo Rodrigues (Marcelinho):** isso,

**Renan Santos:** O que você tá comentando que tem é lá na pendência, né?

**Marcelo Rodrigues (Marcelinho):** isso. É, inclusive esse cara aí de de motivo, tem motivos que formalização enxerga, esse combo fica incompleto, entendeu?

**Renan Santos:** Já tem um filtro hoje,

**Marcelo Rodrigues (Marcelinho):** Ele é preenchido conforme a pessoa tem.

**Renan Santos:** então para entendi. Já tem um

**Marcelo Rodrigues (Marcelinho):** Tem alguns motivos que só a formalização pode escolher.

**Renan Santos:** filtro.

**Marcelo Rodrigues (Marcelinho):** Então ele ele aparece no combo só pro time de formalização.

**Renan Santos:** Oxe. Ah, é que eu tô com tô com link diferente aqui.

**Marcelo Rodrigues (Marcelinho):** Eita\!

**Renan Santos:** Deixa eu copiar. É que o meu usuário bugou, cara, há um bom tempo do MDO. Aí eu descobri que pelo backoffice, eu tô na eu tô na eu tô na URL do backoffice que que tem o proxy pro MDO. Nessa ele não buga,

**Gustavo Bertolino:** É, nessa,

**Renan Santos:** eu consigo usar.

**Gustavo Bertolino:** nessa você não vai conseguir acessar lá formalização.

**Renan Santos:** Ah, eu consigo também porque ele replica o MDO completo,

  
  

### 00:17:42

  

**Gustavo Bertolino:** Ja.

**Renan Santos:** mas o link que o Vini passou é da ficha direto. É esse aqui, né?

**Marcelo Rodrigues (Marcelinho):** Boa. É isso aí. Uhum. Ali, ó, embaixo. Voltar pra análise,

**Renan Santos:** Tá.

**Marcelo Rodrigues (Marcelinho):** ó. É o mesmo botão, ó. Aí, ó. Tá vendo, ó? O time, ó, o time é um combo. É bem confusa. Essa tela é ali embaixo

**Renan Santos:** É que nesse caso você tá falando especificamente de refluxo para crédito,

**Marcelo Rodrigues (Marcelinho):** mesmo.

**Renan Santos:** certo?

**Marcelo Rodrigues (Marcelinho):** É, na verdade, qualquer área,

**Renan Santos:** Ou todo Ah,

**Marcelo Rodrigues (Marcelinho):** qualquer refluxo que você fizer sempre nesse botão.

**Renan Santos:** boa. Eu achei que era era só pendência,

**Marcelo Rodrigues (Marcelinho):** Todo refluxo é nesse botão.

**Renan Santos:** tá? Tá. Então eu tenho o time aqui que é o primeiro

**Marcelo Rodrigues (Marcelinho):** Isso é a primeira hashtag é essa daí, ó.

  
  

### 00:18:16

  

**Renan Santos:** combo.

**Marcelo Rodrigues (Marcelinho):** Aliás, o primeiro é o time. Aí depois vem a hashtag. Tá vendo que você não cadastra, você não escreve, você só seleciona. E aí vem o tipo de pendência, ó.

**Renan Santos:** pegar

**Marcelo Rodrigues (Marcelinho):** Aí,

**Renan Santos:** um.

**Marcelo Rodrigues (Marcelinho):** ó. Tá vendo? Ainda o documento ainda tem, tá vendo? Aí o comentário, ó. Tá aí. Se você quiser, ainda tem um texto livre, mas a ideia é que aqueles classificadores são fixos,

**Renan Santos:** Entendi. Venda a hashtag.

**Mateus Alcova:** E a ideia é manter essa hashtag,

**Marcelo Rodrigues (Marcelinho):** então não sei, né?

**Renan Santos:** É, então a hash a hashtag,

**Mateus Alcova:** tipo

**Renan Santos:** cara, é um histórico aí de eles eles têm um esquema lá, cara, de bases que eles conseguem filtrar pela hashtag. É por isso que tem a hashtag, tá? Por isso que era um hashtag com o texto todo.

**Mateus Alcova:** Ah,

**Renan Santos:** É, cara, a gente, tipo,

  
  

### 00:19:04

  

**Mateus Alcova:** entendi.

**Renan Santos:** o sistema não evoluiu, eles deram jeito de contornar o para para resolver.

**Mateus Alcova:** Entendi.

**Renan Santos:** Acho que é por isso que tem a hashtag hoje, tá?

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** É, isso é persistido na linha do tempo.

**Renan Santos:** Eh,

**Marcelo Rodrigues (Marcelinho):** isso tudo aí que você tá preenchendo aí, na verdade quando você dá salvar,

**Mateus Alcova:** Eh,

**Marcelo Rodrigues (Marcelinho):** a única coisa que ele faz, ele vai lá na linha do tempo, que é um bloquinho de notas e pá, coloca o texto lá chapado. Então, pra galera ver essas hashtags,

**Renan Santos:** boa.

**Marcelo Rodrigues (Marcelinho):** é só fazer um like full text search na coluna

**Renan Santos:** Ele ele vai ele vai esse texto por uma mensagem da do tempo.

**Marcelo Rodrigues (Marcelinho):** comments.

**Renato Filippelli:** Eu

**Renan Santos:** É isso,

**Marcelo Rodrigues (Marcelinho):** Iso, exatamente.

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** É bem tosco.

**Mateus Alcova:** o Renato.

**Renato Filippelli:** queria fazer uma provocação. Obrigado. Tava quase pulando na cadeira aqui.

**Mateus Alcova:** Vai lá, mano. Eu ia falar um

  
  

### 00:19:44

  

**Renato Filippelli:** Pessoal de de UX,

**Marcelo Rodrigues (Marcelinho):** Sor

**Renato Filippelli:** eles fizeram mapeamento e trouxeram uma tela do que que era antes,

**Mateus Alcova:** negócio.

**Renato Filippelli:** né? Evoluindo que era antes paraa nova plataforma. Ou seja, eles fizeram pelo menos esse estudo de que o que tem antes a gente tá conseguindo mudar para uma nova arquitetura,

**Mateus Alcova:** Não sei,

**Renato Filippelli:** certo?

**Renan Santos:** Isso é o que eu não é assim mesmo,

**Mateus Alcova:** não

**Renan Santos:** cara. O o que eu tô querendo trazer aqui é por que aquela Por que que essa tabela aqui que a gente tem tanta

**Mateus Alcova:** sei.

**Renan Santos:** informação, tá? Essa tabela aqui, ó.

**Renato Filippelli:** Não,

**Renan Santos:** Então

**Renato Filippelli:** beleza. Mas talvez a gente tenha que ver a visão de da jornada que foi desenhada pro decisões assistidas e

**Renan Santos:** ela

**Renato Filippelli:** não a tela

**Renan Santos:** Sim. Perfeito. Era mais para dar o contexto para quem não conhecia aqui ainda as telas.

**Renato Filippelli:** anterior.

**Renan Santos:** E sinceramente eu mesmo já não sabia que tinha todas essas informações aqui. Antes da gente olhar paraa nova, tá?

  
  

### 00:20:31

  

**Renan Santos:** Eh, olhando agora aqui paraa nova que eu vou pegar o link que o Gustavo passou. Pode

**Renato Filippelli:** A minha provocação é só só mais assim, a gente não precisa se base,

**Renan Santos:** falar

**Renato Filippelli:** lógico que a gente precisa entender como trabalham hoje, mas isso não vai guiar a gente para nova arquitetura.

**Renan Santos:** isso. Então é

**Renato Filippelli:** A gente tá de fato pensando fora da caixinha.

**Marcelo Rodrigues (Marcelinho):** Sim,

**Renan Santos:** essa.

**Marcelo Rodrigues (Marcelinho):** mas o ponto de desculpa,

**Renato Filippelli:** Aí pelo menos a ideia é essa.

**Mateus Alcova:** Ja.

**Renato Filippelli:** Não, a ideia é a gente não se amarrar muito no como é hoje, né? Mas como a gente constrói uma solução visando todos os produtos, enfim.

**Renan Santos:** Isso aqui no túnel que a gente viu vai virar isso aqui, ó. Deixa eu pegar o preenchido

**Marcelo Rodrigues (Marcelinho):** É só que o que que eu tô com receio, tá?

**Renan Santos:** aqui.

**Marcelo Rodrigues (Marcelinho):** Que a gente tá usando duas funcionalidades distintas para uma só. A gente tá unificando. Eu entendi que tá rolando isso aqui. A gente tá falando de refluxo.

  
  

### 00:21:15

  

**Marcelo Rodrigues (Marcelinho):** Você viu lá que é uma tela.

**Renan Santos:** Ah, foi mal.

**Marcelo Rodrigues (Marcelinho):** O motivo de start,

**Renan Santos:** Deixa para baixo então pra gente e você me falar dessa aqui específica,

**Marcelo Rodrigues (Marcelinho):** de descarte é outra. Aí, então, aí aí eu tô em dúvida nisso assim, mas mas assim, não tava criticando esse ponto,

**Renan Santos:** então

**Marcelo Rodrigues (Marcelinho):** Renan, eu falo mais daquela questão lá que a gente viu na tela de como é hoje. São duas funcionalidades distintas que a gente tem hoje. A gente tem um combo lá em cima para falar recusa e tem outro combo aqui embaixo para falar eh pend. A gente tá querendo tratar isso num pacote só ou

**Renan Santos:** não, não é exatamente a mesma coisa.

**Marcelo Rodrigues (Marcelinho):** separado?

**Renan Santos:** Tá? Eh, o que a gente tem aqui, eu tô falando da tarefa ainda, tá? Então, esse fluxo de recuos a descarte por risco,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** eu tô concluindo a minha tarefa. Eu ainda não tô descartando a proposta. O o a

**Gustavo Bertolino:** É porque quem vai quem vai tomar a decisão de descarte vai ser a a BU e o orquestrador ali.

  
  

### 00:22:01

  

**Renan Santos:** a

**Gustavo Bertolino:** A tarefa do backoffice ele só vai persistir no subcurso

**Renan Santos:** não não não necessariamente. A gente ainda não chegou nesse ponto de descarte manual,

**Marcelo Rodrigues (Marcelinho):** Não,

**Gustavo Bertolino:** análise.

**Renan Santos:** porque hoje não tem descarte manual na esteira nova. todo descarte automático, mas não sei se deveria ser sempre orquestrador decidindo com base numa tarefa,

**Marcelo Rodrigues (Marcelinho):** o orquestrador ele não vai olhar assim, tipo, a única coisa que ele vai falar é é o estado.

**Renan Santos:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Ele vai receber o estado.

**Gustavo Bertolino:** Não é,

**Marcelo Rodrigues (Marcelinho):** Não tem a regra de

**Gustavo Bertolino:** é, deixa, deixa eu corrigir,

**Marcelo Rodrigues (Marcelinho):** negócio.

**Gustavo Bertolino:** não é o orquestrador que eu quis dizer, eu tô falando a BU, mas o orquestrador vão tomar essa decisão a partir da tarefa que foi concluída

**Marcelo Rodrigues (Marcelinho):** Pronto.

**Renan Santos:** Inclusive são três níveis ali,

**Gustavo Bertolino:** aí.

**Renan Santos:** tá? A gente tem, deixa eu usar aqui só para a gente tem a tarefa

**Marcelo Rodrigues (Marcelinho):** Então essa tua frase aí já começa a quebrar essa solução, porque hoje não tem participação de produto.

  
  

### 00:22:48

  

**Marcelo Rodrigues (Marcelinho):** Hoje é quem tá cuidando disso daí é a L application que é genérica. A gente deveria ter participação de produto aí dentro. Então ele escutar um evento ali de recusa para ele tomar decisão do que ele faz e dar o sinal lá pro para mexer no

**Renan Santos:** Cara, se negócio entender que uma recusa de uma tarefa seria o equivalente

**Marcelo Rodrigues (Marcelinho):** step.

**Renan Santos:** a, considerando estatu atual, formalização, identificar um risco lá Eh, isso valer como descarte da proposta, a gente poderia automatizar. Toda a tarefa que eu recusar, deveria gerar um descarte? Se sim, eu posso automatizar.

**Marcelo Rodrigues (Marcelinho):** Mas é que eu entendi que são dois são são duas opções que você tem, certo? Ou você aprova, na verdade, três opções, ou você aprova, ou você reprova, que significa descarte, ou você, que significa refluxo. Eu entendi que isso já tá resolvido nesse ponto. Então, você não tem uma tomada de decisão, a tomada de decisão já meio que tá aí na escolha do do que a BU acabou parametrizando.

**Renato Filippelli:** do motivo.

**Marcelo Rodrigues (Marcelinho):** Exatamente.

**Renan Santos:** Mas,

  
  

### 00:23:49

  

**Marcelo Rodrigues (Marcelinho):** um

**Renan Santos:** mas vou te dar um vou te dar um exemplo, tá?

**Marcelo Rodrigues (Marcelinho):** motivo.

**Renan Santos:** Tem no caso da vistoria, por exemplo, eu posso recusar uma vistoria porque, sei lá,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** a placa não é mesa, eu posso fazer uma recusa, não lembro bem o contexto. E essa recusa não necessariamente equivale a descartar proposta,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** porque eu posso entrar em contato com o cliente e falar para ele,

**Gustavo Bertolino:** Ja.

**Renan Santos:** ó, essa placa tua não posso usar. Se você tiver outra, você me passa outra e eu consigo seguir. Eles tm esse cenário hoje. Não que a gente tenha replicar esse cenário, tá? Mas só para dizer que não é absoluto.

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Renan Santos:** Nem nem sempre recusar uma tarefa significa descartar proposta.

**Marcelo Rodrigues (Marcelinho):** Então, mas aí é,

**Renan Santos:** Eh,

**Renato Filippelli:** É isso que eu ia

**Marcelo Rodrigues (Marcelinho):** você não recusou, né? Você pendou,

**Renato Filippelli:** falar.

**Marcelo Rodrigues (Marcelinho):** é a mesma

**Renan Santos:** não é uma não é uma pendência porque não tem eh eles não consideram uma pendência porque o usuário

  
  

### 00:24:27

  

**Marcelo Rodrigues (Marcelinho):** coisa.

**Renan Santos:** não é uma coisa que ele pode resolver, sabe? Mas eu concordo com você. Faz sentido. O, eu, eu falo isso porque a gente tem uma tela hoje para quando é recusado a vistoria, que o usuário vê como se fosse uma recusa da proposta, mas ele deixa aberto pro usuário. Eu não descarto a a lápida, mas eu deixo aberto pro usuário para ele entrar em contato, para ele tentar resolver. Não falo para ele porquê, mas entrar em contato. Então, é alguma coisa da placa que eles pegam, fraude, roubado, sei lá, cara, o que que é o esquema?

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Renan Santos:** Mas tem um esquema ali de de vistoria que eles fazem e hoje eles é que tá, por is que eu falo, hoje não existe recusa de uma tarefa. Hoje tudo é dependência, tudo é pendência mesmo, sabe? Eh, então a gente misturou os conceitos aqui na esteira nova. O o paraa formalização é sempre pendenciar. Quando é recusar, a recusa é da proposta. Eu não faço uma pendência para recusar,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** né?

  
  

### 00:25:21

  

**Renan Santos:** Então aqui a gente misturou.

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** Se a gente for considerar que esse recusar da tarefa é um descartado da proposta, cara, perfeito. Fica até mais fácil, porque não precisa nem orquestrador tomar a decisão. Uma vez que eu que eu registro ali o descarte, poderei direto pra láp descartar a láp e aí morre o a orquestração, porque não tem para que orquestrar mais. Até facilita pra gente, tá? Só que certeza mesmo. Aí sei lá, tem que ver se a Érica pegou algum contexto ali com forma com vários de negócios sobre isso, senão a gente teria que pegar se é se é esse o equivalente mesmo, sabe?

**Marcelo Rodrigues (Marcelinho):** Mas é que eu entendi

**Renan Santos:** Por isso que eu tava falando do dos níveis aqui, né? Porque eu tô falando de tarefa,

**Marcelo Rodrigues (Marcelinho):** que

**Renan Santos:** de step, que eu também posso estar recusando mais step, né? E aí o prestador vai ouvir isso. E eu tenho a questão da lap ser descartada. São coisas diferentes,

**Marcelo Rodrigues (Marcelinho):** isso são coisas diferentes.

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** É que eu acho que o ponto aí, ó, fluxo de recusa para mim ficou bem confuso mesmo, porque acho que a gente tá tratando duas coisas na mesma.

  
  

### 00:26:13

  

**Marcelo Rodrigues (Marcelinho):** Mas se for esse ponto que você falou de, ah, não, ó, possivelmente uma fraude eu preciso pedir, ainda é para uma pendência, só que aí é o jeito de resolver de uma outra forma. Eu não vou pedir pro cliente ir no alto serviço se resolver,

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** ele vai ter que entrar em contato.

**Renan Santos:** eu concordo.

**Marcelo Rodrigues (Marcelinho):** Então é aquilo que você falou de responsável pela resolução interno, por exemplo,

**Renan Santos:** Isso seria um

**Marcelo Rodrigues (Marcelinho):** esse interno seria o resolver com Então,

**Renan Santos:** interno.

**Marcelo Rodrigues (Marcelinho):** mas ainda assim é uma pendência. Eu acho que essa leitura que a gente precisa

**Renan Santos:** Boa. Perfeito.

**Marcelo Rodrigues (Marcelinho):** ressignificar.

**Renan Santos:** Eu acho que eu acho que sim também, cara, porque eh aqui a gente tá falando de um mapamento de refluxos, tá? Apesar de tá aqui fora da política descarte,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** eu acho que ele é mais um não é não é um descarte ainda,

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Renan Santos:** tá? O nome se você olhar aqui, ó, ação necessária, cliente prossegue nas demais etapas sem sinalização do motivo real.

  
  

### 00:26:59

  

**Renan Santos:** Óbvio, isso aqui a gente sabe que a gente faz isso pra pessoa não saber na hora ali que ele foi descartado, tem que continuar. Mas não necessariamente, pelo menos pelo que eu entendi aqui, isso aqui significa que eu vou descartar. Aqui eu tô falando do refluxo. Então, na minha na minha concepção aqui, eu tô entendendo que o formalização não descarta, nunca uma proposta, eles sempre geram refluxos eh sugerindo um descarte e outra pessoa toma a decisão, que é mais ou menos o que a gente tem, que seria comercial hoje, né? Seria ou crédito, sei lá, não sei exatamente quem que tomaria essa decisão de descartar, tá? Eh, acho que isso, acho que isso aqui é por isso que tá aqui, tá? Então é uma pendência mesmo. Eu concordo com você. Aí o que o que vai ficar estranho talvez é a interface aqui de descarte no tarefador, que é essa aqui, ó. Talvez essa essa interface de descarte, ela deveria refletir o descarte da proposta,

**Marcelo Rodrigues (Marcelinho):** Isto.

**Renan Santos:** não um descarte da da tarefa. Acho que isso que tem que ficar mais claro. Então, talvez eu não tô eu não tô concluindo a tarefa aqui, marcando uma reprovação.

  
  

### 00:27:58

  

**Renan Santos:** Eu tô descartando a proposta se eu seguir esse fluxo. Aí eu concordo que faz sentido e talvez a descrição não seja tão necessária, né, para esse caso

**Marcelo Rodrigues (Marcelinho):** É, é, é que assim, você reprovou essa atividade, tá?

**Renan Santos:** aqui.

**Marcelo Rodrigues (Marcelinho):** Realmente não significa que ele vai descartar o lead, mas provavelmente vai, porque na modelagem, por exemplo, de auto, eu não aceito. Se eu preciso de documento e foi reprovado o documento, eu não tenho como

**Renan Santos:** Mas eu então aí eu não concordo.

**Marcelo Rodrigues (Marcelinho):** seguir.

**Renan Santos:** Aí o que você falou antes, cara, é uma pendência. Se eu tenho, se eu tenho uma ação a tomar

**Marcelo Rodrigues (Marcelinho):** Não, não. Reprovar é diferente.

**Renan Santos:** ainda.

**Marcelo Rodrigues (Marcelinho):** Reprovar é assim, olha, o documento dele não foi aprovado e aí que que eu faço?

**Renan Santos:** Ah, mas aí

**Marcelo Rodrigues (Marcelinho):** Eu nem tenho como penciar. Eu reprovei mesmo. Falou: "Cara, isso aqui perigoso, cara". É fraude mesmo na

**Renan Santos:** é

  
  

### 00:28:39

  

**Gustavo Bertolino:** Então, mas aí a reprovação não significa que nesse caso ainda tenha um descarte,

**Marcelo Rodrigues (Marcelinho):** cara.

**Gustavo Bertolino:** porque ele pode ser reprovado para essa garantia. Ele pode mudar a garantia e falar: "Não, agora essa aqui foi aprovado". Então assim,

**Marcelo Rodrigues (Marcelinho):** Então seria uma pendência se ele pode seguir,

**Gustavo Bertolino:** não,

**Renan Santos:** isso.

**Gustavo Bertolino:** não, tipo,

**Renan Santos:** Eu concordo com a independência.

**Gustavo Bertolino:** recusei,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** eu reprovei a vistoria e aí a BU tem que decidir o que ela vai fazer.

**Marcelo Rodrigues (Marcelinho):** É.

**Gustavo Bertolino:** Ah, eu vou descartar. Ah, não. Eu vou pedir para eu vou pendar. É,

**Renan Santos:** é que conceitualmente toda todo penciar é uma recusa.

**Marcelo Rodrigues (Marcelinho):** Ficou confuso mesmo.

**Gustavo Bertolino:** caramba.

**Renan Santos:** É uma recusa.

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** Sempre sempre que eu tô penciando, eu tô recusando uma informação que o usuário me passou.

**Marcelo Rodrigues (Marcelinho):** Дайте

**Renan Santos:** É por isso que eu tô falando que não faz sentido ter pendência e recusa paraa tarefa, a não ser que a recusa seja recusar a proposta.

  
  

### 00:29:17

  

**Gustavo Bertolino:** Aham.

**Marcelo Rodrigues (Marcelinho):** дать.

**Renan Santos:** Então acho que esse aqui é o conceitual que eu digo, tipo, aqui a gente tá falando de de decisões estilo só da tarefa. Se eh não tem não vejo problema da gente descartar direto, mas hoje formalização descarta. Se formalização não descarta, o rejeite aqui não faz sentido. Ele deveria pendiciar. E aí, OK? Se a interface, eu tô falando que o rejeitar é uma pendência. Na prática, para nós, os dois são uma pendência. Os dois vão voltar para uma para tomar uma para alguém tomar essa decisão.

**Gustavo Bertolino:** Eh

**Renan Santos:** Talvez eu só tô deixando mais claro na interface pra pessoa que vai marcar aqui,

**Gustavo Bertolino:** Так.

**Renan Santos:** sabe? Eh, e aí, beleza, a interface, mas na prática não são duas coisas diferentes. Acho que esse é o ponto,

**Marcelo Rodrigues (Marcelinho):** Não é verdade? Eu acho que assim, tem que ser mais claro mesmo,

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** não é? é descartar o lead. É o que você falou, descartar o lead, porque eu encontrei uma pendência perigosa aqui que não

  
  

### 00:30:05

  

**Renan Santos:** Isso. Mas aí pensando em alto serviço a eh até pra parte de backfice,

**Marcelo Rodrigues (Marcelinho):** deveria.

**Renan Santos:** tá? Tem que ficar muito claro. O toda, toda a reprovação de uma tarefa significa um descarte de uma proposta. Acho que tem que entrar nesse detalhe com com produtor e para mim é regra de negócio. Desculpa, Renato.

**Renato Filippelli:** É, não, eu ia dizer assim, a gente tá olhando uma análise eh decisão assistida, a gente tá analisando uma tarefa específico. Eu acho que a gente não pode sair desse contexto de descartar lead, nada disso. É em cima exatamente desse dessa microetapa. Como você vai se comportar depois? Alguém vai ter que ter essa regra de negócio, mas não é essa tela.

**Gustavo Bertolino:** É, não, essa tela o o desdobramento, certo? A recusa é uma é um outro escopo já. É isso que você tá querendo

**Renato Filippelli:** Eh,

**Gustavo Bertolino:** dizer?

**Renato Filippelli:** aqui a gente tá falando de análise e no subcurso de análise.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renato Filippelli:** A gente tá ou a gente tá aceitando,

**Gustavo Bertolino:** Onde tá o Isso?

  
  

### 00:31:05

  

**Renato Filippelli:** tendenciando ou rejeitando.

**Gustavo Bertolino:** O descarte já é outro escopo, certo? Ou você tá incluindo o descarte aqui também?

**Renato Filippelli:** Não, para mim, descarto.

**Gustavo Bertolino:** Uhum. Uhum.

**Renato Filippelli:** É uma decisão de negócio que a gente vai ter que tomar em algum lugar,

**Gustavo Bertolino:** É.

**Renato Filippelli:** mas aqui a gente tá olhando operações

**Gustavo Bertolino:** É, embora tem essa nuance aí eu que o Marcelinho falou:

**Renato Filippelli:** assistidas.

**Gustavo Bertolino:** "Ah, todo recuso é um penciamento e tal". Eu concordo com o Renato. Eu acho que o escopo, o escopo aqui nosso é entender como que vai funcionar essa tela pro analista. Agora, a recusa parece ser um recusa, não, o descarte parece ser um desdobramento e aí a BU vai decidir o que fazer com isso. Mas entendo se vai ficar na BU ou se vai ficar na na low application. Acho que isso é um desdobramento do da tarefa de análise aqui em si que a gente tá estudando.

**Marcelo Rodrigues (Marcelinho):** Mas é que eu acho que aí complica as coisas, sabe? Por que que acontece, ó, sendo prático dentro de Autocit?

  
  

### 00:31:57

  

**Marcelo Rodrigues (Marcelinho):** Que que eles vão fazer? Imagina que quem vai puxar isso daí para analisar vistoria é o time de formalização. O time de formalização vai pegar essa tarefa, ele vai olhar: "Hum, posso pedir pro usuário?" E ó, não, pede outra garantia que essa aí tá zoada. É uma coisa agora, hum, isso aqui é fraude. Eu não vou jogar no colo do fraudador para ele falar: "Não, olha, tenta outro aí, vai até conseguir". Eu vou descartar o lead, entendeu? Motivo de fraude e o consultor nem vai saber disso. Então, por isso que esse reprovar, acho que é uma pegada forte de interrompa essa operação porque é cartão vermelho, cara. Eu acho que isso ainda

**Renan Santos:** Boa. Acho que eu pegando exemplo do Marcelinho,

**Renato Filippelli:** Não, mas mas ainda acho que não é esse componente,

**Marcelo Rodrigues (Marcelinho):** precisa.

**Renan Santos:** pode falar.

**Renato Filippelli:** ele só faz a gravação dessa informação. Quem toma a decisão tem que ser outra ou o orquestrador,

**Renan Santos:** É.

  
  

### 00:32:37

  

**Marcelo Rodrigues (Marcelinho):** Então,

**Renato Filippelli:** dependendo do status que receber, ou a BU intervia ali no meio,

**Marcelo Rodrigues (Marcelinho):** então,

**Renato Filippelli:** sabe?

**Marcelo Rodrigues (Marcelinho):** mas é uma regra de negócio que quem toma decisão de descartar o líd hoje na esteira é formalização. Não é uma outra área que vai verificar se é esse motivo. Esse motivo já pressuposto cadastrado lá. Que que eu imaginei do motivo? Já defini isso, sabe? Naquele motivo ali, se ele é um motivo que a pessoa seleciona e ele é um motivo descartável naquela cadastrinho ali, ele já vai recusar o

**Renato Filippelli:** Não,

**Renan Santos:** Mas eu tô

**Renato Filippelli:** beleza. Mas aí não é aqui que vai decidir isso.

**Marcelo Rodrigues (Marcelinho):** lead.

**Renato Filippelli:** É alguém dendo esse motivo, vendo se ele é crítico bastante para decidir se de fato ele vai ser descartado ou não,

**Marcelo Rodrigues (Marcelinho):** Então,

**Renato Filippelli:** entendeu?

**Marcelo Rodrigues (Marcelinho):** mas quem tá fazendo a análise que definir isso? O crio de aprova de descarte do lead é a pessoa que tá fazendo análise o time de

  
  

### 00:33:25

  

**Renato Filippelli:** Hoje é o time de formalização,

**Renan Santos:** Mas acho que vocês estão falando acho que vocês estão falando mais ou menos a mesma coisa,

**Marcelo Rodrigues (Marcelinho):** prização.

**Renato Filippelli:** mas amanhã pode ser um agente.

**Renan Santos:** tá? É só porque eh vocês estão um tá falando interface, é tudo da pessoa. Tipo, se eu se eu tô falando que formalização vai descartar a proposta hoje,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** ele vai na tarefa, ele vai recusar a tarefa, vai sa, acabou o escopo da tarefa, ele vai na proposta, ele vai descartar a proposta.

**Marcelo Rodrigues (Marcelinho):** Mhm.

**Renan Santos:** Uma coisa não automaticamente vai fazer a outra. Esse é um ponto que acho que é o que o Renato trouxe ali. Eh, olha, desculpa, Marcelinho, enfim, importa. Esse é um ponto, tá? No futuro pode ser que eu queira quê? formalização, só descarta e sei lá, só comercial pode descartar a proposta, regra de negócio W. Então, acabou o trabalho de formalização, o rejeitar vai gerar um refluxo para comercial e comercial faz a ação ali de descartar a opção. Mas e esse recurso aqui de tarefa, ele não descarta a proposta? Acho que esse é o ponto do

  
  

### 00:34:18

  

**Marcelo Rodrigues (Marcelinho):** Então, mas mas é que o ponto é assim,

**Renan Santos:** Renato.

**Marcelo Rodrigues (Marcelinho):** o orquestrador ele não olha motivo, ele olha o step.

**Renan Santos:** Não, eu nem tô falando,

**Marcelo Rodrigues (Marcelinho):** Você aprovou não esse documento,

**Renan Santos:** eu nem tô falando. Não tô falando, por isso que eu tô, não tô falando do argador. Não é automático.

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** Eu vou, eu vou concluir a tarefa. Que que vai acontecer? Vou concluir a tarefa. A tarefa automaticamente vai atualizar step só.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Aí aí aí a gente discute depois lá o que se o que que vai ser tendenciar,

**Marcelo Rodrigues (Marcelinho):** E com quê?

**Renan Santos:** rejeitar para step. Mas o ali o orquestrador, se a gente entender que tem que ser automático toda recusa aqui, tem que ser um descarte obrigatoriamente e não importa a pessoa que tomou essa decisão aqui é o suficiente, eu posso automatizar o orquestrador. Aí eu preciso de um step específico ali pro orquestrador saber que é um descarte, o orquestrador descarta. resolvido. Se eu entender que não pode ser automático, o orquestrador não toma uma próxima ação ou ele gera uma próxima ação que é o a questão do refluxo.

  
  

### 00:35:11

  

**Renan Santos:** Só que o refluxo refluxo ser interno não vai ser um de usuário, vai ser um dece de novo,

**Marcelo Rodrigues (Marcelinho):** É que eu pensei,

**Gustavo Bertolino:** Aí, por exemplo,

**Renan Santos:** sabe?

**Marcelo Rodrigues (Marcelinho):** negócio mais simples. Fala

**Gustavo Bertolino:** Não, só para não perder o gancho, Marcelinho, do tipo, se houve um motivo ali de recusa,

**Marcelo Rodrigues (Marcelinho):** aí.

**Gustavo Bertolino:** por exemplo, a própria BU poderia escutar essa atualização do subcurso análise e tomar uma decisão do tipo, ah, eu quero descartar. Não, para pra outra BU não é um descarte, é, sei lá, é notificar o o comercial, não sei, sabe? Mas tipo, parece que são coisas separadas, sabe?

**Marcelo Rodrigues (Marcelinho):** Mas então é que o ponto eh assim, resumir ali o o que que eu entendi daqui desses pontos.

**Gustavo Bertolino:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Não faz mais sentido a gente tá dentro desse cadastrinho que a gente tá falando ali como um todo, aquela planilha, a gente vai ter um crude daquela planilha, certo? Imagina que a gente tombou aquela planilha para um crude. Não é ali que já deve estar o cadastro também.

  
  

### 00:35:56

  

**Gustavo Bertolino:** Угу.

**Marcelo Rodrigues (Marcelinho):** E aí se realmente a gente só tem a opçãociar. A pessoa na tela só escolhe qual que é o motivo de pendência. A própria LAN Application vai consultar esse cadastro ali para falar que esse tipo de pendência se já descarta ou não.

**Gustavo Bertolino:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Ele reabre a tesque ou ele descarta. ele já teria o cadastro ali dentro, porque aí com isso você não precisa de decisão nenhuma externa, tá tudo consolidado ali. Então são e são dois momentos, né? Um momento é a pessoa fazendo o cadastro desse crude. Aí, ó, cadastrei um motivo novo e e é vivo. Se eu quero que esse motivo não descarte, eu vou lá, altero lá descartar false lá e pronto. É uma é um time de cadastro de política. E o outro time que é o analista fazendo análise ali, que pode ser a IAI inclusive. Então ela sempre, só que a LAP cruza com esse cadastro previamente feito e vê esse motivo descarta ou não e aí joga fora ou não. Mas tudo é um motivo de pendamento, porque realmente eu concordo, vai ficar super confuso esse negócio, ficar reprovar e e coisa ou é a prova ou penda,

  
  

### 00:37:03

  

**Renan Santos:** É. Eu,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** a minha sugestão seria tirar os dois itens, pendência e reprovar, e tudo ser ou pendência ou reprovar. Um dos dois só, porque tudo é não tem relação com a com a com a proposta, né? Eu não preciso das duas vias.

**Marcelo Rodrigues (Marcelinho):** Não é éciar ou aprovar,

**Renan Santos:** Se for um recurso de isso,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** penciar e aprovar, sai um dos dois ali.

**Marcelo Rodrigues (Marcelinho):** Assim.

**Renan Santos:** Eh, se for uma decisão de interface,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** sem problema. Só para ficar mais claro, eh, pro usuário, que é um um motivo mais crítico, vamos dizer assim, que talvez seja uma sugestão já para para reprovação. Aí, ok, dá para fazer se se design entende que essa é estrutura, só que daí na nossa tabela vai ter que ter diferenciação, porque vai ter que ter uma lista específica pro vermelho e uma lista específica pro pro Pens, imagino eu. Eh, e aí teria que ter uma categorização específica lá, precisamos marcar set de rejeição ou não. Eh, se a gente conseguir agrupar, não precisa dessa marcação.

  
  

### 00:37:56

  

**Renan Santos:** a lista completa pode ficar disponível só num num deles ali. O ponto, esse ponto acho que seria isso, tá? Tirar essa dúvida se isso é uma decisão de design só ou é uma decisão arquitetura. As as duas informações vão vão vão vai acontecer alguma coisa diferente, tá? Eu tava até tentando trazer pro Miro aqui, mas acho que não vai dar tempo de avançar muito antes da gente acabar, né? Que que eu tô dizendo? Tipo, se a gente for, se os dois forem a mesma coisa,

**Gustavo Bertolino:** Угуm.

**Renan Santos:** na prática, o que eu tô fazendo com a tarefa é ela virar pendum, então não, não muda. Eh, eu tenho a opção de fazer o automático aqui que daí seria seria diferente. Se eu tô se eu tô falando de alguma automatização, aí eu tenho o, deixa eu colocar aqui, tá? Deixa assim mesmo. Eu tenho esse aqui só proenciar. é um status paining. Enquanto pro recusa, talvez eu tenha que ter um status diferente. Tá dando um rejected aqui, que eu acho até que foi feita dessa forma, tá? Eu lembro de ter olhado os status de análises lá, existe um reject.

**Gustavo Bertolino:** Isso aí, Fernando.

  
  

### 00:39:01

  

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Renan Santos:** Então essa aqui é outra opção que a gente tem, que a princípio não faz muito sentido, a não ser que eu vá automatizar. Se eu quiser automatizar, por exemplo, para isso aqui já descartar a proposta, que eu tô falando de pode ser texto aqui mesmo, lápida aí já.

**Marcelo Rodrigues (Marcelinho):** Então, mas é o que eu fato é assim, o orquestrador ele vai olhar exatamente esse status que você vai subir. O que você subir aí no componente de análise,

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** ele vai replicar pro step.

**Renan Santos:** boa. Deixa eu deixa eu complementar aqui então que eu li uma etapa aqui. A gente tem tem o status primeiro, stack primeiro que vai ser status do porque ele copia o que tem

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Renan Santos:** ali. Aí eu vou ter ainda o orquestrador que vai reagir a

**Renato Filippelli:** Ja.

**Renan Santos:** esse rejected. É colocar aqui, ó. recebe perfect

**Marcelo Rodrigues (Marcelinho):** Isso aí. Então é isso. Uhum. É que o rejected ele vai sempre descartar, né? A gente não vai ter muita

  
  

### 00:40:07

  

**Gustavo Bertolino:** E uma dúvida,

**Marcelo Rodrigues (Marcelinho):** opção.

**Gustavo Bertolino:** o atualização da do sobrecurso análises para rejected

**Renan Santos:** É

**Gustavo Bertolino:** já atualiza o step? Isso já tem implementado na lap?

**Marcelo Rodrigues (Marcelinho):** Já tá em PR.

**Gustavo Bertolino:** Mas como que ele sabe qual é o step que precisa ser atualizado?

**Marcelo Rodrigues (Marcelinho):** Ele replica exatamente no step. Quando na hora que você cria o step, ele uma tarefa de backofice, se for uma tarefa, um step de backofice, ele automaticamente cria o análises e já vincula qual que é o nome do step que eu origino

**Gustavo Bertolino:** E como que ele sabe que é um uma tarefa de de vistoria,

**Marcelo Rodrigues (Marcelinho):** ele.

**Gustavo Bertolino:** por exemplo, para para criar essa essa tarefa de

**Marcelo Rodrigues (Marcelinho):** Então ele ele não sabe,

**Gustavo Bertolino:** backofs?

**Marcelo Rodrigues (Marcelinho):** né? É pelo nome do step, não é que ele cadastra uma de vistoria. Eu tenho uma atividade para fazer aqui, ó. O step tal me originou.

**Gustavo Bertolino:** Tá, mas ainda assim do tipo o step é veicle inspection backoffice. Quando ocorrer ali a criação desse dessa tarefa na LAP,

  
  

### 00:41:09

  

**Marcelo Rodrigues (Marcelinho):** Isso

**Gustavo Bertolino:** a LAP já vai se encarregar de criar uma de atualizar o

**Marcelo Rodrigues (Marcelinho):** ele cria uma análise, né? Escutou o lapend,

**Gustavo Bertolino:** step.

**Marcelo Rodrigues (Marcelinho):** cria um análises como created, certo? Aí você vai aprovar o rejeitado, enfim, vai dar uma sign, vai caminhar com aquele negocinho lá, vira pending, aí completa ou você a ideia inicial, né, a gente precisa discutir isso aí. A ideia inicial era approved, né, ou pendar, era três estados. Eh, aprovar, que que ele faz? Ele só replica esse esse status que você deu, ele só replica pro step approve rejected ou penciar. Essa era a ideia inicial, mas aí o ponto realmente fica meio confuso aqui porque pelo que a gente tá entendendo aqui, talvez seja sempre penciar e já tenha que tá previamente cadastrado isso daí,

**Gustavo Bertolino:** Não, mas por exemplo lá no criar do da tarefa,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** nesse passo inicial de criar a tarefa, vai, desculpa, de colocar o step de backoffice para penda, para esse step que foi criado. É isso.

  
  

### 00:42:19

  

**Marcelo Rodrigues (Marcelinho):** Não, assim não acontece ao contrário.

**Gustavo Bertolino:** Tô tentando entender como

**Marcelo Rodrigues (Marcelinho):** Primeiro o orquestrador cria o step backfing,

**Gustavo Bertolino:** isso aí vai criar a tarefa.

**Marcelo Rodrigues (Marcelinho):** certo?

**Gustavo Bertolino:** Certo?

**Marcelo Rodrigues (Marcelinho):** Cria análise. Isso aí,

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** cria a tarefa.

**Gustavo Bertolino:** Então já tem um depara para, por exemplo, um veículo,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Gustavo Bertolino:** uma um step de veículo, inspection, backofice pending, vai criar uma tarefa de vistoria lá no subcurso

**Marcelo Rodrigues (Marcelinho):** Ela

**Renato Filippelli:** Вот.

**Gustavo Bertolino:** análise.

**Marcelo Rodrigues (Marcelinho):** já tem um tipo lá. Ela não tem o tipo,

**Gustavo Bertolino:** Não, isso que eu tô, isso que eu tô,

**Marcelo Rodrigues (Marcelinho):** acho.

**Gustavo Bertolino:** esse esse que eu queria entender. Tipo, eu criei um step lá, vamos voltar, tipo, ó,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** o step de backoffice foi criado,

**Marcelo Rodrigues (Marcelinho):** Criou um

**Gustavo Bertolino:** pending.

**Marcelo Rodrigues (Marcelinho):** isso em análise.

  
  

### 00:42:55

  

**Gustavo Bertolino:** Aí você tá dizendo que uma tarefa já vai ser criada automaticamente em análises.

**Marcelo Rodrigues (Marcelinho):** Isso aí.

**Gustavo Bertolino:** Aí, tipo, esse tipo de tarefa já vai ser um tipo de tarefa e vistoria,

**Marcelo Rodrigues (Marcelinho):** Ela

**Gustavo Bertolino:** veículo, inspection, por exemplo, dado

**Marcelo Rodrigues (Marcelinho):** tem tipo,

**Renato Filippelli:** É,

**Marcelo Rodrigues (Marcelinho):** pelo que eu lembro, ela só tinha o nome do step,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** mas ela não tinha uma tipagem, né?

**Renato Filippelli:** é o mesmo nome do step.

**Marcelo Rodrigues (Marcelinho):** É o nome do step só que derivou dela. Existe um tipo, ó, isso é um tipo historial, o nome do step que derivou para ela.

**Renato Filippelli:** É redesence, sei lá, alguma coisa, sabe? ou exatamente o que tá no step do orquestrador.

**Marcelo Rodrigues (Marcelinho):** Isso. Isso aí é o nome do step, basicamente essa categoria dela. Aí você sabe, ah, esse nome de step aqui, essa categoria é de vistoria. Preciso fazer uma vistoria.

**Gustavo Bertolino:** é que o portal de operações ele vai olhar esses esse esses campos, né, do tipo para ele entender qual é o tipo de de de atividade para ser feita ali,

  
  

### 00:43:55

  

**Marcelo Rodrigues (Marcelinho):** Isso é o nome do

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** step.

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Então não tem, né? Não tem um algo fixo porque não deixa de ser essa tarefa mesmo. É uma análise automática, é uma análise do tipo backoffice, né? Então ele vai ter o nome lá ver análisis backofice, né?

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Alguma coisa assim, que já coincide com a nomenclatura nova do step que a gente criou.

**Renan Santos:** eh, coloquei aqui mais ou menos o que a gente estava imaginando, tá? de de opções lá. Então, na um, eh, eu tô um pouco na dúvida se eu deveria replicar isso aqui lá em cima, na verdade. Pera aí. É que lá eu tô lá eu tô falando do descarte, né?

**Renato Filippelli:** Tem esse status reflow mesmo.

**Renan Santos:** Ainda não.

**Marcelo Rodrigues (Marcelinho):** Então não,

**Renato Filippelli:** M.

**Renan Santos:** Deixei interação com a gente não não,

**Gustavo Bertolino:** Não

**Marcelo Rodrigues (Marcelinho):** não vai ter, vai ser

**Renan Santos:** mas é que aqui é aquele outro Marcelinho, tipo o meu a minha etapa de backoffice já tá pendando a tarefa.

  
  

### 00:45:01

  

**Renan Santos:** Quando a tarefa terminar com uma pendência hoje o status da tarefa é pending.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** A gente tem que ver uma questão como que resolver.

**Marcelo Rodrigues (Marcelinho):** ah, sim,

**Renan Santos:** Mas isso aqui é pro futuro,

**Marcelo Rodrigues (Marcelinho):** sim,

**Renan Santos:** tá? Por isso que eu deixei a interrogação aqui só e deixei não pentando ficar ficar diferente,

**Marcelo Rodrigues (Marcelinho):** entendido.

**Renato Filippelli:** é uma tarefa de usuário,

**Renan Santos:** mas a gente não decidiu não.

**Renato Filippelli:** né, basicamente.

**Marcelo Rodrigues (Marcelinho):** Eh, não é melhor penciar. Isso aí é penciar,

**Renan Santos:** Não é aqui eu tô falando da step

**Marcelo Rodrigues (Marcelinho):** não é tão falando?

**Renan Santos:** backfice,

**Marcelo Rodrigues (Marcelinho):** É, põe em pendenciar.

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** Acho que fica mais fácil de entender.

**Renan Santos:** que

**Marcelo Rodrigues (Marcelinho):** É pendar lá,

**Renan Santos:** disse.

**Marcelo Rodrigues (Marcelinho):** porque é o nome novo que a gente bota, a gente não sabe qual

**Renato Filippelli:** Mas perdão,

**Marcelo Rodrigues (Marcelinho):** é.

**Renato Filippelli:** por que a gente precisa alterar o status do step se ele já tem um análises que tem esse status?

  
  

### 00:45:44

  

**Renan Santos:** O step, ele é uma step da lápis é um um subcurso ali, eles são consequências diferentes.

**Renato Filippelli:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Quando eu for gerar uma vistoria, por exemplo, eu tenho lá uma etapa customer, step customer. Eu concluir a step customer, automaticamente vou criar uma step de backoffice. Eu tenho que ter uma análise manual para essa step. Essa step de backofice é o que o Marcelinho falou.

**Renato Filippelli:** Угуm.

**Renan Santos:** Hoje a Lápis já cria automaticamente uma tarefa sempre que tiver uma step de backoffice.

**Renato Filippelli:** Угуm.

**Renan Santos:** Eh, que que acontece? Então, eu vou criar uma step backfice com status pending e e automaticamente vou gerar uma tarefa.

**Renato Filippelli:** Угуm.

**Renan Santos:** A tarefa tem seus próprios status. quando ela for concluída, e aí eu não sei bem como que a gente mapeia lá, mas acho que tem os status de conclusão dela, eu copio esse status de conclusão pro status da step.

**Renato Filippelli:** Beleza.

**Renan Santos:** Então, então eu tenho uma step pending, que é a minha step backoffice. Ela já tá pending. Quando eu finalizar aqui a análise, ele vai mudar o status para pending, porque eu tô pendando.

  
  

### 00:46:39

  

**Renan Santos:** É o que a gente chama lá. Talvez até seja uma solução aqui, Marcelinho,

**Marcelo Rodrigues (Marcelinho):** Não, não.

**Renan Santos:** a gente usar o rejet.

**Marcelo Rodrigues (Marcelinho):** Pending é quando tá começando.

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** Pending é pendente de fazer a tarefa becs.

**Renan Santos:** eu eu tô na tarefa da análise

**Marcelo Rodrigues (Marcelinho):** Ah. Tá?

**Renan Santos:** aqui,

**Marcelo Rodrigues (Marcelinho):** Então a análise tá pendinga, tá certo? Ela nasce como created,

**Renan Santos:** não é?

**Marcelo Rodrigues (Marcelinho):** você dá assign e ela vira pending.

**Renan Santos:** É o pending dele é pendenciar aqui, tá? É diferente. Tem tem

**Gustavo Bertolino:** Não,

**Marcelo Rodrigues (Marcelinho):** Pendcia não, aí tá misturando as

**Gustavo Bertolino:** mas é tem que ser created para cair lá na no backoffice

**Renan Santos:** uma

**Marcelo Rodrigues (Marcelinho):** coisas.

**Gustavo Bertolino:** como uma tarefa aguardando análise, aguardando execução.

**Renan Santos:** boa.

**Marcelo Rodrigues (Marcelinho):** Ela não,

**Renan Santos:** Alguém tinha mandado os links aqui do dos steps,

**Marcelo Rodrigues (Marcelinho):** mas ela já tem.

**Renan Santos:** dos status lá ou tô? Não, não era outra coisa.

  
  

### 00:47:13

  

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** Deixa eu pegar aqui para vocês

**Marcelo Rodrigues (Marcelinho):** mas o análisis já tem, tá? O análise já tem. Ele vai created,

**Renan Santos:** verem.

**Marcelo Rodrigues (Marcelinho):** pending e completed rejected que a gente estava falando. É isso aí que a gente tá em dúvida de mudar. Então não pode misturar com pendenciário,

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** é outra coisa.

**Renan Santos:** Deixa eu só pegar a lista aqui para ficar mais claro, mas o que eu tinha visto é diferente disso aí, tá? Eh, só deixa eu achar onde que você achar o arquivo aqui. Eh, análises, né, que é o eu queria o Enum. Não tava dentro desse recurso de análises.

**Marcelo Rodrigues (Marcelinho):** análise.

**Renan Santos:** Deixa eu ir pelo pelos arquivos. É mais fácil.

**Marcelo Rodrigues (Marcelinho):** Deixa eu ver no

**Renan Santos:** Análises é nesse não,

**Marcelo Rodrigues (Marcelinho):** esquema.

**Renan Santos:** né? Fixes. Acho que esse também análise que tinha um enum aqui, ó. Enums. Eu tenho aqui análisis content resultó.

  
  

### 00:47:59

  

**Renan Santos:** Então isso aqui tá createdu created que é o que você falou lá, tá? Tá iniciado para alguém. O paus aqui eu não sei para que que eles usam,

**Marcelo Rodrigues (Marcelinho):** Isso não sei para que

**Renan Santos:** tá? Não sei se tem o status para quando tá alguém marcado para alguma pessoa. Acho que não. Eh, aí eu tenho aprovado. Pending rais on reject cancell. Tá? Pelo que eles me falaram, não lembro quem me falou, eh, posso estar errado, tá? O pending é quando perencia

**Marcelo Rodrigues (Marcelinho):** Não, não, não.

**Renan Santos:** pendarea,

**Marcelo Rodrigues (Marcelinho):** Ele nasce created. N created, certo? Aí que acontece,

**Renan Santos:** certo?

**Marcelo Rodrigues (Marcelinho):** alguém precisa fazer um assign nessa tarefa. Quando alguém vai lá e faz a sign,

**Renan Santos:** Beleza,

**Marcelo Rodrigues (Marcelinho):** aí ela vira pending, que é pendente a a execução.

**Renato Filippelli:** de executar a análise.

**Renan Santos:** tá bom?

**Marcelo Rodrigues (Marcelinho):** Isso,

**Renan Santos:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** pendente executar análise. Por isso que eu falei deciar como um outro ponto,

  
  

### 00:48:43

  

**Renan Santos:** Então o penciar esse aqui ou não tem

**Marcelo Rodrigues (Marcelinho):** né? Então não, porque que acontece?

**Renan Santos:** ainda,

**Marcelo Rodrigues (Marcelinho):** O Grezone é, eu não consegui, foi

**Gustavo Bertolino:** Não,

**Renan Santos:** mas não tem essa opção nas tarefas.

**Gustavo Bertolino:** eu acho,

**Marcelo Rodrigues (Marcelinho):** inconclusivo.

**Gustavo Bertolino:** eu acho que o pending é justamente quando o caracia, Marcelinho, pelo que o pessoal lá do backups CJ TOS me passou,

**Marcelo Rodrigues (Marcelinho):** Pencia,

**Gustavo Bertolino:** é porque assim,

**Marcelo Rodrigues (Marcelinho):** cara. Então mudou o fluxo aquela explicado.

**Gustavo Bertolino:** ó,

**Marcelo Rodrigues (Marcelinho):** Então

**Gustavo Bertolino:** porque assim o create de quando a tarefa é criada. Aí ele tem um outro,

**Marcelo Rodrigues (Marcelinho):** isso

**Gustavo Bertolino:** a Lap tem um outro ending point de assign que é quando o cara faz o assign da tarefa para ele. Nesse momento, e ah,

**Marcelo Rodrigues (Marcelinho):** isso

**Gustavo Bertolino:** nesse nesse ponto, quando ele tá created aí lá em backoffice ele vai olhar, ele vai ele vai marcar como o quê? Como aguardando análise. Não,

**Marcelo Rodrigues (Marcelinho):** pendre nasceu.

  
  

### 00:49:29

  

**Gustavo Bertolino:** created. Created é o que faz o

**Marcelo Rodrigues (Marcelinho):** Já tá atribuída, ela vira pending. Era isso que o AR tinha falado. A não ser que mudou o negócio.

**Gustavo Bertolino:** não,

**Marcelo Rodrigues (Marcelinho):** Então muda,

**Gustavo Bertolino:** porque o assign não muda esse status aí desse desse zenuns.

**Marcelo Rodrigues (Marcelinho):** cara. Ele precisava

**Gustavo Bertolino:** Aí quando você tendencia aí você aí você coloca como pending a tarefa.

**Marcelo Rodrigues (Marcelinho):** mudar.

**Gustavo Bertolino:** Eu fiz os testes aqui pelo pela tela que eu tô que eu tô mexendo dos botões lá.

**Marcelo Rodrigues (Marcelinho):** Então tem algum bug, cara? Porque o que o Aurélio tinha falado era isso, porque esse pending era quando ele mudava.

**Renan Santos:** Ó, só um ponto aqui. Eu achei um assign que de fato transition content

**Marcelo Rodrigues (Marcelinho):** Ol,

**Renan Santos:** result, ele vai mudar para paining aparentemente. Então seria o que o Marcelinho tá falando mesmo.

**Marcelo Rodrigues (Marcelinho):** isso

**Renan Santos:** Mas realmente o que me passaram foi exatamente o Gustavo falou,

**Marcelo Rodrigues (Marcelinho):** aí.

**Renan Santos:** tá? Por isso que eu tava achando estranho.

  
  

### 00:50:15

  

**Renan Santos:** Mas eu tô aqui. É, é isso aqui, cara. É o único serviço que faz alteração aqui, tá? Então teoricamente eu devo ter outros aqui. Aí, boa. Deixa eu dar uma olhada no arquivo. A gente tem aqui, então, primeiro que vai ter o assign, vai para pending, o approve vai para aprovado. Beleza? O rejected rejeitado, então mais óption by idemciar,

**Marcelo Rodrigues (Marcelinho):** Ele não tem o pendenciário, ele não foi criado ainda.

**Renan Santos:** eles não criaram. É, então aquele GRone tá ali só,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** mas não é usado para nada, provavelmente. Deixa eu confirmar

**Marcelo Rodrigues (Marcelinho):** Então o o aí aqui tá o greyzone.

**Renan Santos:** aqui.

**Marcelo Rodrigues (Marcelinho):** É uma boa questão. Não sei porque que tem grayzone ali, realmente, mas o que eu lembro que ia ter um escalation de atividade, eu não sei se tem a ver com isso, que é, por exemplo, se uma atividade for para uma AI, um agente de A fazer, ele em teoria, o que que a gente quer no futuro? Sempre um agente de A vai pegar isso aí, ele vai pegar para fazer essa tarefa.

  
  

### 00:51:07

  

**Marcelo Rodrigues (Marcelinho):** Ah, não consegui. Ele joga um algum sinal para cima, talvez seja esse green zone para cair paraa pessoa.

**Renan Santos:** Perfeito. Aí faz sentido.

**Marcelo Rodrigues (Marcelinho):** É um microescalation aí nessa própria

**Renan Santos:** É, nesse cenário faz sentido. Então, mais provável é que ainda não foi criado o status de pending,

**Marcelo Rodrigues (Marcelinho):** tesk.

**Renan Santos:** porque certo não foi necessário ainda, não fez sentido ainda. E aí a gente teria que ver isso. Então, deixa eu ajustar aqui a visão que eu tava

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** fazendo.

**Marcelo Rodrigues (Marcelinho):** esse pendenciar aí vai dar treta com esse pend mesmo que fica meio confuso o nome.

**Renan Santos:** É que a gente falou disso, né? Então aqui eu vou colocar pereniciar

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** parênteses.

**Marcelo Rodrigues (Marcelinho):** Mas aí tá estranho, então deve ter algum bug aí,

**Renan Santos:** Aqui

**Marcelo Rodrigues (Marcelinho):** gas.

**Gustavo Bertolino:** Deixa eu ver se eu tô se não tô vendo errado também. Tô tô fazendo um double check aqui.

**Renan Santos:** boa.

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** Então seguindo aqui,

  
  

### 00:51:51

  

**Marcelo Rodrigues (Marcelinho):** porque como a gente não tá usando,

**Renan Santos:** ó.

**Marcelo Rodrigues (Marcelinho):** pode ter bug mesmo. A gente não tá usando,

**Renan Santos:** É, não, faz sentido,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** não tem porquê. Então, a gente teria uma opção aqui em que sempre que eu tiver um uma rejeição ali, ele vai rejeitar a tarefa que automaticamente vai rejeitar step, que automaticamente vai rejeitar a proposta pelo eh recurso que a gente tem hoje.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Enquanto penciar, nesse cenário aqui de descarte, ele seria uma coisa diferente, seria um status diferente ali de de informação e por sua vez vai replicar esse status diferente do estatus do backoffice e o orquestrador pode ali tomar uma decisão. Talvez aqui eu dei uma proposta só também não é o o o mais correto aqui, mas por exemplo, se for externo aí é mais ou menos que a gente tá desenhando ali, que o Marcelinho tá com a spike externo aqui é pro cliente, né? Seria ajustar step do customer que tá relacionado ao backoffice. E aí eu tô um pouco na dúvida, Marcelinho, como é que você vai associar a step backofice com a step customer? Mas aí acho que é teu spike que responde depois, né?

  
  

### 00:52:47

  

**Marcelo Rodrigues (Marcelinho):** Isso é a própria modelagem,

**Renan Santos:** Se a lap vai ter pel que mando o mesmo nome,

**Marcelo Rodrigues (Marcelinho):** mas na verdade a própria modelagem já sabe, né?

**Renan Santos:** só muda o automatic e o custom.

**Marcelo Rodrigues (Marcelinho):** Não é nem pelo nome, né? Eh,

**Renan Santos:** Isso

**Marcelo Rodrigues (Marcelinho):** mas ele no desenho da modelagem você tá falando primeiro abre essa técnica depois fecha. Não tem problema você falar: "Ih, ficou lá, volta para trás". A mesma mesmo moldezinha.

**Renan Santos:** tá. Então a solução pro externo é mais óbvio aqui.

**Renato Filippelli:** Eu

**Renan Santos:** Seria pro usuário final resolver. Enquanto a solução interno, sinceramente, eu não sei porque eu não não consegui entender nenhum dos exemplos internos ainda, tá? Mas em teoria a gente teria que criar uma nova step de backofice que de novo em teoria seria pro time responsável. Se eu tô falando de formalização, seria comercial ou crédito, por

**Renato Filippelli:** me recordo. muito do Aurélio trazendo que esse ponto se precisa conversar com alguém internamente não tem sistema para fazer

**Renan Santos:** exemplo.

**Renato Filippelli:** isso. Eh, o analista que tem que correr atrás e efetivar a análise de análise dele conforme comitê.

  
  

### 00:53:47

  

**Renato Filippelli:** Eu não,

**Marcelo Rodrigues (Marcelinho):** Isso é verdade.

**Renan Santos:** Não,

**Renato Filippelli:** não

**Marcelo Rodrigues (Marcelinho):** Talvez o paused,

**Renan Santos:** mas é que aqui aqui é é que aqui é aqui já é o

**Marcelo Rodrigues (Marcelinho):** né? Será que é por isso?

**Renan Santos:** tratamento do refluxo,

**Marcelo Rodrigues (Marcelinho):** Pausing.

**Renan Santos:** né, cara? Não era tarefa, a tarefa foi concluída, eu tô pendando ela. O ponto é que a a resolver a pendência é um outra pessoa tem que tomar alguma

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** ação.

**Marcelo Rodrigues (Marcelinho):** é verdade.

**Renan Santos:** Então seria o equivalente.

**Marcelo Rodrigues (Marcelinho):** Não é nem dealização, é o comercial, né?

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** É uma becaoffice comercial.

**Renan Santos:** então pode ser do comercial,

**Marcelo Rodrigues (Marcelinho):** É a terceira tesca.

**Renan Santos:** não sei bem, deixa eu ver se tem mais internos aqui, ó. Um outro exemplo interno, descarte risco fora da política. É, ele não vai falar que, tipo, ele não tem um time responsável, né, pelo refluxo que é responsável. Intern BSP, por exemplo, ó, encaminhar para comitê BSP, aguardar aprovação recusa.

  
  

### 00:54:28

  

**Renan Santos:** Ó, esse aqui é o exemplo que você falou. Se eu tenho que aguardar aprovação recusa, a tarefa fica parada. antes de eu de eu concluir.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Só que não faz sentido eu marcar tipo uma pendência, né? Eu tenho que entender melhor com eles lá o que que é esse, quais são esses cenários de

**Marcelo Rodrigues (Marcelinho):** então aí eu não sei se é pausado. Você viu que tem o paused?

**Renan Santos:** interno.

**Marcelo Rodrigues (Marcelinho):** Talvez seja para essas situações. Ele não vai contar como, tá aqui, ó, pendente, tô esperando uma resposta externa. Pausa aqui. Não

**Renan Santos:** Pode ser. Ó, esse aqui é outro exemplo, ó, que tem um interno aqui, mas esse interno aqui é cliente. Na verdade, pegar o interno que é só interno aqui,

**Marcelo Rodrigues (Marcelinho):** sei.

**Renan Santos:** né? O mais certo mesmo é ver com eles, cara, porque que abuzir, ó, não é possível seguir pressão com esse veículo. Veículo com indicativo. Ah, o exemplo que eu dei lá, tipo, veículo com indicativo conagem.

  
  

### 00:55:13

  

**Renan Santos:** Não pode usar o veículo, mas eu então eu posso entrar em contato com o cliente, só que seria comercial nesse caso aqui, entendeu? digamos que eu não tenho uma automatização para esse refluxo aqui. Eh, o comercial teria que entrar em contato com o cliente ou uma IA teria que entrar em contato com o cliente.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** Então, eu concluo essa tarefa que é uma tarefa de análise da da garantia e eu e a minha a minha etapa que vai surgir depois disso é uma nova tarefa de backoffice, só que específica para, sei lá, solicitar nova garantia pro cliente, seria alguma coisa assim. Mas de novo, meio estranho, talvez não faça muito sentido. Depende muito do dos cenários aqui de de solução interna que a gente tenha, tá? Não é possível ser recuperação. Não fala muito bem aqui também. Acho que ah, o F de empatamento e F de residência antes fora da política.

**Renato Filippelli:** É ficou estranho porque para mim a análise é com base na

**Renan Santos:** Ah, esse é um bom exemplo, cara. Esse aqui é um bom exemplo, ó. Eu tô fazendo uma análise de,

**Renato Filippelli:** análise.

**Renan Santos:** sei lá, top, a tarefa aqui, eh, proposta aprovado, recusado, pirou, reanálise necessária.

  
  

### 00:56:18

  

**Renan Santos:** Tipo, ó, isso aqui gera uma tarefa para crédito, especificamente, pro time de crédito, as três aqui, ó.

**Renato Filippelli:** Eu não tô. Desculpa.

**Renan Santos:** Ah,

**Renato Filippelli:** Você tá mostrando o Miron.

**Renan Santos:** pô, eu tô, foi mal, eu tô há horas aqui na planilha achando que vocês estavam vendo comigo.

**Renato Filippelli:** Não, eu tava entendendo até agora.

**Renan Santos:** Boa, boa. Mas esse aqui, ó, esse aqui é um exemplo de que eu tenho proposta aspirada, ajuste de taxa de detrtividade, alteração para aditivo. São coisas que o time de crédito que faz. Esse seria um cenário em que eu concluo uma tarefa de backoffice e eu gero uma outra tarefa de backofice que vai cair com um time diferente, entendeu?

**Marcelo Rodrigues (Marcelinho):** Então, mas aí é porque a gente tem mais de uma coisa, né? É aquele ponto que a gente falou que ia ser um para um e não é um para um. A gente tá fazendo uma análise guarda-chuva, certo?

**Renan Santos:** Não entendi. Tu é doido.

**Marcelo Rodrigues (Marcelinho):** A gente tá fazendo uma análise guarda-chuva aí.

**Renan Santos:** Ah, não.

  
  

### 00:57:04

  

**Marcelo Rodrigues (Marcelinho):** A gente tá pegando um componente de top e validando tudo.

**Renan Santos:** Eu tô eu tô usando isso,

**Marcelo Rodrigues (Marcelinho):** Ó, tô vendo se validando se tá proposta o quê.

**Renan Santos:** mas tô usando de exemplo. É,

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** tô usando de exemplo.

**Marcelo Rodrigues (Marcelinho):** mas é aquilo que o Aurelio falou que não ia acontecer, que ia ser um para um. Lembra?

**Renan Santos:** Então, mas eu

**Marcelo Rodrigues (Marcelinho):** Eu tenho uma tarefa de análise de veículo.

**Renan Santos:** posso

**Marcelo Rodrigues (Marcelinho):** Eu vou analisar o veículo. Se eu tenho aí, não. Aí eu tô analisando o veículo, analisando uma p\*\*\*\* de coisa, ó. Tá vendo,

**Renan Santos:** É isso.

**Marcelo Rodrigues (Marcelinho):** ó?

**Renan Santos:** Mas você pega você pega só o exemplo aqui. Eu não não tô falando do do escopo todo.

**Marcelo Rodrigues (Marcelinho):** Ah, mas é que é de crédito isso. Por que que é

**Renan Santos:** Isso,

**Marcelo Rodrigues (Marcelinho):** isso?

**Renan Santos:** mas é uma tarefa possível e eu não sei se dá para unificar ela em uma tarefa só isolada e tal, mas seria uma tarefa que possivelmente pode cair para uma outra pessoa interna, um outro grupo aqui que não é externo, tá?

  
  

### 00:57:45

  

**Renan Santos:** É só para justificar que pode existir essa segunda possibilidade aqui de eu ter que criar uma tarefa de backofice nova, ser a minha meu output aqui da

**Marcelo Rodrigues (Marcelinho):** Eh, não, não, eu acho que aquele que você deu de outro de exemplo é melhor,

**Renan Santos:** análise.

**Marcelo Rodrigues (Marcelinho):** porque essa daí eu ainda tenho dúvida, tá? Essa daí eu acho que tá quebrando aquela premissa do Aurélio. A gente precisa mostrar para ele essa situação que eu acho que tá diferente.

**Renan Santos:** Boa. Mas eu não vou colocar o exemplo aqui,

**Marcelo Rodrigues (Marcelinho):** Agora,

**Renan Santos:** era só para ter

**Marcelo Rodrigues (Marcelinho):** eh, não é só para explicar, Renato, o que acontece em alto? A gente tem duas divisões. A gente tem dois dois times separados. Um que é formalização, ele não tem treinamento de pit, ele não pode falar com cliente e tem o comercial. Só o comercial tem treinamento de pit lá, tom de voz e tudo mais para falar com o cliente. Então, sempre que eu precisar falar com o cliente, na etapa de formalização, eu vou ter que fazer um refluxo, eu vou ter que jogar ele para trás pro comercial falar.

  
  

### 00:58:38

  

**Marcelo Rodrigues (Marcelinho):** Esse é o ponto. Não é o mesmo time. Então, o que que acontece? Tá lá na frente, formalização tá fazendo essa validação. Hum. né? Só que esse aqui é um motivo que eu não posso jogar pro cliente se resolver sozinho. Ao invés de eu abrir a tarefa do cliente, eu vou ter que abrir uma tarefa de backofice, de backoffice comercial, pro comercial ligar pro cliente e falar: "Olha, cara, tô com probleminha aqui parará". e falar o negócio.

**Renato Filippelli:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Realmente são duas tesques. O time de formalização não pode ir lá, a não ser que a gente faça por fora isso daí, que é que nem você falou do comitê, lembra, né? É uma analogamente parecido e o time de formalização tá indo resolver com com o

**Renato Filippelli:** Mas

**Marcelo Rodrigues (Marcelinho):** time lá do comercial. E aí aí aí eu entendo tua tua visão faz sentido, só que a gente não vai ter tracking da resolução do comercial, que é diferente do comitê. O comitê ele não tem uma tarefa que comitê e fala e só para aprovar ou não.

  
  

### 00:59:37

  

**Marcelo Rodrigues (Marcelinho):** É uma pendência de fato. O comitê lá realmente é só aprova ou reprova. É um escalation só de aprovação.

**Renato Filippelli:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Aqui não é uma atividade a mais mesmo. Workflow.

**Renato Filippelli:** E isso é uma operação assistida para mim da gente tá

**Marcelo Rodrigues (Marcelinho):** Boa

**Renato Filippelli:** misturando as coisas nesse nesse exemplo aí que foi

**Marcelo Rodrigues (Marcelinho):** pergunta.

**Renato Filippelli:** dado.

**Marcelo Rodrigues (Marcelinho):** Boa pergunta. Mas,

**Renato Filippelli:** Porque assim, a na visão que pelo menos que eu entendi de operação assistida é com base nos componentes ali que a gente coleta informações do

**Marcelo Rodrigues (Marcelinho):** mas

**Renato Filippelli:** usuário. Agora de crédito, que é uma finalzona, eu não vejo encaixando aqui não.

**Marcelo Rodrigues (Marcelinho):** então, mas crédito é assim, crédito não faz sentido aquele escalation que eu falei, realmente não, tipo, é um escalation nem da mesma tarefa aquele de comitê e tipo é o de backoffice que só paralisou para esperar a resposta do comitê. Beleza? Você não cria uma tesque, só que aqui é diferente.

  
  

### 01:00:29

  

**Marcelo Rodrigues (Marcelinho):** Aqui eu tô em formalização, só que cara, eu tô prestes a descartar esse lead, vou dar uma última chance pro usuário lá para ver que ele errou a mão. Só que eu tenho que pedir pro time de comercial, entendeu? É uma tarefa. Então o time de comercial vai puxar uma tarefa. Ele vai ter que ir lá ligar pro cliente e falar. E aí ele vai subir de novo esse documento. Subiu de novo o documento, ele vai passar de novo pro backoffice lá paraa

**Renato Filippelli:** Então, e essa de subir o documento para mim, eu não não vi nenhum momento a gente desenhar o fluxo,

**Marcelo Rodrigues (Marcelinho):** formalização.

**Renan Santos:** É que o subir documento seria o interno.

**Renato Filippelli:** sabe?

**Renan Santos:** Aqui, ó, eu tô abstraindo o restante do fluxo, mas se for eh, desculpa, externo. No cenário em que é o externo que vai pro customer, na prática, ele vai subir o documento e vai virar uma tarefa de novo da mesmo

**Vinicius Rodrigues:** ou

**Marcelo Rodrigues (Marcelinho):** É que parece que ela é uma tarefa assistida, né? Ainda é aquela tarefa.

**Renato Filippelli:** E

  
  

### 01:01:09

  

**Renan Santos:** tipo.

**Marcelo Rodrigues (Marcelinho):** Mas é a diferença é que ele não pode fazer sozinho pelo interface. Um consultor precisa ajudar ele fazer.

**Renato Filippelli:** para mim pendeniciar era tudo autogerido pelo usuário. Ele quer receber na hubo, ia entrar e fazer o upload de novo do dos documentos ou da vistoria.

**Renan Santos:** Isso. Esse é o externo. Usuário faz tudo pela

**Marcelo Rodrigues (Marcelinho):** Então é que nessa situação que o Renan falou, o que que acontece?

**Renan Santos:** RAM.

**Marcelo Rodrigues (Marcelinho):** Uma situação específica de cara, tá parecendo fraude, mas pode ser uma senhorinha que errou a mão aqui, não enxerga direito, sei lá, alguma coisa, tem uma dificuldade e colocou lá errado informação, entendeu?

**Renato Filippelli:** É, não sei, não sei se eu lembro que sempre quando a gente conversa de corner cases, a gente joga isso para para lado, né?

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renato Filippelli:** Não sei se a porcentagem disso é relevante e talvez a

**Marcelo Rodrigues (Marcelinho):** Quanto de energia?

**Renato Filippelli:** gente entenda que não faça sentido migrar para Nova Esteira. Eu já escutei bastante

**Renan Santos:** Mas, ó, tem um refluxo comum que é o do placa errada,

  
  

### 01:02:07

  

**Renato Filippelli:** isso.

**Renan Santos:** por exemplo, uma placa que não existe. É que que que pode acontecer nesse cenário? Eu fui lá e caras uma placa que sei lá é que não existe, é meio meio zoado, né? Vamos pegar uma placa que é aí eu posso ter um

**Renato Filippelli:** É placa diferente do da confirmação,

**Vinicius Rodrigues:** Так.

**Marcelo Rodrigues (Marcelinho):** Não,

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** isso é,

**Renan Santos:** refluxo para para essa questão que é o do molar lá que eles falam.

**Marcelo Rodrigues (Marcelinho):** mas tem esse ponto mesmo que o Vini falou.

**Renan Santos:** É, não,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** eu não, eu tô,

**Marcelo Rodrigues (Marcelinho):** tudo bem,

**Renan Santos:** então não é não é bem de placa incorreta,

**Marcelo Rodrigues (Marcelinho):** mas mas pode ter garantido,

**Renan Santos:** sabe? Mas tem um cenário que a gente tem que corrigir, tem que corrigir os dados porque o dado da Monicar tá incorreto,

**Marcelo Rodrigues (Marcelinho):** hein?

**Renan Santos:** uma coisa assim, sabe? que não é uma questão do usuário resolver, é uma questão nossa interna resolver.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** E esse é o cenário em que eu não que eu geraria uma tarefa adicional.

  
  

### 01:02:50

  

**Renan Santos:** É isso, o cenário em que eu tenho que resolver de forma interna.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Então tem aqui o exemplo da Monicar, troca de garantia, um exemplo, mas esse usuário poderia poderia passar para ele. Tem tem um exemplo aqui que é LTV Mas limitado aqui que é taxista ou motorista aplicativo.

**Vinicius Rodrigues:** Eu

**Renan Santos:** Aí tem que ajustar proposta e tal. Tem alguns cenários, tá? interno aqui. Mas enfim, eh, pode existir, tá? Eu não sei se tem muito óbvio aqui, mas eles podem existir e aí talvez o caminho seja gerar uma tarefa nova. Aí não é assistido porque não tem como usuário sozinho. M.

**Vinicius Rodrigues:** acho que vale a pena conversar com o time de formalização para entender esses cenários onde o cliente não conseguiria resolver por conta própria. É porque hoje na esteira antiga o cliente nunca resolve nada, né? Eh, sempre volta pro consultor comercial, o consultor comercial auxilia o cliente. Eh, mas dentro daquilo que a gente já mapeou que o cliente tem autonomia para resolver, eu acho que vale a pena alinhar com formalização aquilo que ele não vai conseguir e ver se é só um corn case ou se é ou se tem vários cenários que a gente só não conhece, sabe?

  
  

### 01:03:58

  

**Vinicius Rodrigues:** Eh, porque vários já foram sanados, né? Por exemplo, esse do ai do valor do veículo, eh, a discrepância lá do do da FIP com a Molicar já tá resolvida hoje, acontece muito pouco. Então, assim, tinha várias vários probleminhas que aconteciam em formalização que hoje já se resolvem automaticamente. Então, talvez seja só um cornicase mesmo, né?

**Renan Santos:** Boa. A Tati já tá nessa conversa, tá, para consolidar aquela tabela. Essa tabela seria a nossa tabela oficial ali, tá? A que eu tava mostrando. Eh, e vai e pode ter casos assim que a gente não vai abrir pro cliente resolver também, tá? Então, seria um um cenário, não sei se se vai ter ou não, tá? Mas seria uma possibilidade também. De qualquer forma, a gente tem que confirmar com eles ali para aí. Acho que Renato, essas dúvidas que forem de negócio, cara, enquanto você tiver vendo ali o fazendo o discovery, vale já bater na Tati ali pra gente puxar uma conversa com eles. Eu não sei se ela marcou, se ela tá fazendo assim, ali, mas ela disse que tava em contato, tá? A princípio eu não tenho nenhuma agenda aqui com formalização pra gente tirar essas

  
  

### 01:05:14

  

**Renato Filippelli:** Mas o que eu tô, o que eu tô vendo é o motivo de pendência.

**Renan Santos:** dúvidas.

**Renato Filippelli:** Entendo que não seja isso,

**Renan Santos:** Ainda é, ainda faz sentido. Ainda tá dentro o a questão do cadastro ali

**Renato Filippelli:** não é? É o cadastro.

**Renan Santos:** só tem ter tem,

**Renato Filippelli:** Não tem regra de negócio no que eu tô mexendo, né?

**Renan Santos:** né? Porque como eu falei,

**Renato Filippelli:** Não é só um crude.

**Renan Santos:** por exemplo, então, mas se eu for ter pendar e reprovar, você vai ter que ter uma informação na tabela lá para poder escolher o que que vem como pendência, como reprovação. Se as duas forem a mesma coisa, já não muda. Então a interface vai diferenciar algo que você tem ali. Texto também, né? Talvez tem texto lá que não precisa ter lá porque eu nunca vou mostrar o texto lugar nenhum. Então um pouco de de negócio tem para saber que informação você precisa cadastrar,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** eu acho que esse tipo de coisa tinha que ser pré-cadastrada. Tipo, a pessoa só deveria escolher um motivo.

  
  

### 01:06:03

  

**Marcelo Rodrigues (Marcelinho):** Analisa e responde o motivo só.

**Renan Santos:** Isso

**Marcelo Rodrigues (Marcelinho):** E não decidir nada, né? coloca lá e tendenciar botão único.

**Renan Santos:** sim.

**Marcelo Rodrigues (Marcelinho):** E aí, naquela mesma tela de cadastro, a

**Renato Filippelli:** É que a gente tá discutindo o reg de negócio, mas na verdade o spike era para estruturar a TI,

**Marcelo Rodrigues (Marcelinho):** gente

**Renan Santos:** É sim, mas é aqui, ó.

**Renato Filippelli:** né?

**Renan Santos:** Ah, o o do teu cenário ali seria isso aqui, ó. Se eu tenho aqui, por exemplo, reprovação, ó,

**Renato Filippelli:** Uhum.

**Marcelo Rodrigues (Marcelinho):** então, mas

**Renan Santos:** é a mesma tarefa, é a tarefa de vistoria, é a mesma BU. Aqui na reprovação,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** eu tenho três itens aqui, que é terceiro, familiar, reprovação. E no pendência,

**Renato Filippelli:** Hum.

**Renan Santos:** por exemplo, eu teria tenho diferentes, ó.

**Renato Filippelli:** É, então são um para cada tipo. É,

**Renan Santos:** Isso.

**Renato Filippelli:** tem que ter o tipo no

**Renan Santos:** Isso. Exato.

**Renato Filippelli:** dependência.

  
  

### 01:06:47

  

**Renan Santos:** Então você vai ter que ter lá um tipo pendência e um tipo rejeição e vai

**Marcelo Rodrigues (Marcelinho):** Então, mas eu pensei em unificar isso. Por que separar os dois?

**Renan Santos:** ter

**Marcelo Rodrigues (Marcelinho):** A pessoa não precisa saber se vai pendencial para ela. Não interessa se o fluxo líder vai ser descartado ou não. Tudo é pendenciar.

**Renan Santos:** boa. Aí é um ponto de negócio. Se a gente pretende fazer essa proposta de agrupar, tem que levar para Tati, falar Tati, e Tati e Érica ali, né, que é a designer que propôs aqui. É, se a gente for agrupar, isso muda. Aí eu não preciso mesmo, porque eu vou ter uma um modal só. Aí na minha tabela, que é a tabela de que tá fazendo lá, eu preciso ter uma diferenciação se é recusa ou não.

**Marcelo Rodrigues (Marcelinho):** É porque pensa só, mudou a política. Agora, esse motivo aqui, eu vou aceitar porque eu tô com mais apetite do fundo.

**Renan Santos:** Então,

**Marcelo Rodrigues (Marcelinho):** Você vai ter que trocar de um para outro, a pessoa fica perdida. Ué, mas não tem mais esse motivo.

  
  

### 01:07:32

  

**Marcelo Rodrigues (Marcelinho):** Ah, não, tá na outra tela, sai daí, vai para outra. Sabe? Tanto faz, cara. Motivo é motivo. Ó, eu analisei, o motivo é isso aqui, ó. Pá, tem pendência. Não posso aprovar porque tem essa

**Renato Filippelli:** Так.

**Marcelo Rodrigues (Marcelinho):** pendência.

**Renan Santos:** eu vou então propor pra gente, a gente já estendeu bastante, já conseguimos, acho que tá todo mundo, tá claro, para todo mundo dos programas que a gente tem, interfá e tudo mais, então o tempo não foi perdida, a gente conseguiu aproveitar aqui, mas eh a gente precisa aqui de uma visão de design barra negócio/pruto ali, alguém consiga responder essas dúvidas, eh motivação paraa separação dos dois, se dá para verificar, não dá para ficar, enfim, falta isso aqui pra gente conseguir tomar decisão melhor. Eh, e talvez, ã, é que aqui a lista, a lista em si, que é o que a gente tava falando, acho que a gente resolve aqui, tá? sobre o outro ponto lá de notas. Aí a gente segue assim porque daí precisa da Aurélio, porque Aurélio tem a visão dele lá.

  
  

### 01:08:26

  

**Renan Santos:** Acho que eh vai vai ser necessário. Acho que aqui a gente só precisa de negócio. Eu vou ver com a com a TAC. Tô pensando preciso ser SNC, cara. Será? Você acha que a gente consegue levantar essa proposta da CC? Acho que a dúvida que a gente tem aqui

**Renato Filippelli:** Acho que não.

**Renan Santos:** é

**Renato Filippelli:** A gente demorou 1 hora e meia para chegar mais ou menos num direcional.

**Renan Santos:** então talvez pegar uma C com a Érica no mínimo ali e a Tati para conseguir acho que mais a Érica agora, porque a Tati ainda não tem o contexto histórico aqui do das decisões, pelo menos não completa para ajudar a gente com isso, tá? Mas eu não queria estender mais. Eu até pensei em chamar ela agora aqui, mas eu não quero estender mais, cara. Já foi 1 hora e meia aqui, então vamos matar por enquanto. Eh, aí, Renato, não sei se vale a pena você já começar considerando a interface que a gente tem hoje ou se vale a pena você esperar a gente ter essa conversa com ela para entender. Eh, enfim, acho que dá para adiantar alguma coisa já, né,

**Renato Filippelli:** Dá,

  
  

### 01:09:21

  

**Renan Santos:** antes,

**Renato Filippelli:** dá,

**Renan Santos:** tá?

**Renato Filippelli:** dá para

**Renan Santos:** Eu vou tentar marcar para amanhã. Aí eu vou fazer um fórum um pouco mais reduzido,

**Renato Filippelli:** adiantar.

**Renan Santos:** tá, pessoal? para vocês não precisarem não precisar participar todo mundo. Acho que aqui é importante o Gustavo, mas Gustavo que tá tá olhando mais para essa interface e aí a gente consegue agenda mais fácil, tá? Depois o resultado a gente traz para vocês, vocês vão ver o que que foi decidido ali, tá? Mas só para facilitar a agenda, então vou tentar porque eu quero marcar para amanhã já pra gente perder muito tempo, tá? Então você não achem estranho se eu marcar a agenda e nãoarem todo mundo, mas por isso. Eh, e aí eu não sei, Gustavo, se tinha mais algumas dúvidas que você queria trazer, cara. Talvez vale a pena trazer nessa segunda agenda já com a Eric, tá? Pra gente não estender mais aqui. Acabamos, acabamos ficando muito no contexto geral, tudo

**Gustavo Bertolino:** É, já tirei algumas dúvidas com ela no assin lá no canal de user as,

**Renan Santos:** mais.

**Gustavo Bertolino:** mas como a gente migrou as coisas para cá,

**Renato Filippelli:** Ja.

  
  

### 01:10:11

  

**Gustavo Bertolino:** eu acho que vale a pena a gente eh avançar por aqui mesmo.

**Renan Santos:** Beleza. Eu já vou olhar aqui, cara. Se eu conseguir não hoje, enfim, vou ver aqui. Se a gente conseguir hoje, talvez a gente já adiante, mas acho que vai ser difícil eu conseguir agenda hoje com com ela, tá? Mas qualquer coisa eu já aviso vocês ali quando conseguir um horário melhor aqui, beleza? Eh, fechando aqui, tá? Eu, se alguém tiver um ponto para mim para trazer, eu só queria dar um aviso antes de eu sair paraa questão do treinamento, tá? Não sei se todo mundo viu lá. Tem bastante tempo ainda, parece que ele vai até a próxima semana, tá? Mas é treinamento obrigatório, então só lembrando vocês para aproveitarem quando tiverem um tempo mais tranquilo aí para fazer. Esse eu não fiz ainda, não sei quanto tempo leva, mas geralmente é de 10 a 30 minutos esses treinamentos. Olha, talvez, talvez a resposta lá do do final lá, porque na assim dá para fazer tudo com com com o Cláudio, né? O ponto é que você tem que clicar em página por página, enrolar um pouco, que senão um sisteminha lá consegue ver que você não viu, senão. Ó, tá gravado. Deixa eu até tirar aqui para não ficar misturando aí coisa de já não importa mais. Mas tem isso.

**Renato Filippelli:** He. Yeah.

  
  

### A transcrição foi encerrada após 01:11:27

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr