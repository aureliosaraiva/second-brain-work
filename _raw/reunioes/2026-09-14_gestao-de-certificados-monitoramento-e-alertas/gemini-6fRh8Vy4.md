# **ð Observações**  

 set. 14, 2026

## **Gestão de certificados - Monitoramento e alertas**

convidado [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Wagner Santos](mailto:wagner.santos@creditas.com.br) [Leandro Rasia](mailto:leandro.rasia@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Vinicius Rodrigues](mailto:vinicius.rodrigues@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) [Charley Oliveira](mailto:charley.oliveira@creditas.com) [Carlos Gabriel Sluzala](mailto:carlos.sluzala@creditas.com) [Washington Da Silva Florentino](mailto:washington.florentino@creditas.com) [Joseph Lopes](mailto:joseph.lopes@creditas.com) [Hudson Douglas Pereira](mailto:hudson.pereira@creditas.com) [~~Matheus Albarello~~](mailto:matheus.albarello@creditas.com) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com.br) [~~Leandro Zacarias~~](mailto:leandro.zacarias@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [Gestão de certificados - Monitoramento e alertas](https://calendar.google.com/calendar/event?eid=NWRlcGI5bWFxYXBoZHQ2a2NwcjUwMmhvMHEgcm9kcmlnby5jYXJ2YWxobzFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?usp=drive_web&tab=t.1g68whis4zqg) 

  
  

### **Resumo**

Monitoramento de certificados via Datadog e automação no Jira  
  
**Monitoramento via Datadog**  
Teste de flag no Datadog para leitura de certificados do cluster.  
  
**Automação no Jira**  
Desenvolvimento de automação com N8N para alertas e tickets.  
  
**Canais de Alerta**  
Definição de envio de alertas para canais específicos das equipes.

  
  

### **Decisões**

## **Alinhada**

  - **Lembretes no Slack para monitoramento de certificados** A equipe adotou o uso de lembretes no Slack como uma solução de curto prazo e de baixa complexidade para as notificações de expiração de certificados.

  
  

### **Próximas etapas**

  - \[Renato Zannon\] Contatar time Cobana: Entrar em contato com o time do Cobana para verificar o processo de renovação de certificados.
  - \[Renato Zannon\] Discutir monitoramento: Conversar com Leandro sobre o processo de monitoramento de certificados e a implementação de um agente no N8N.
  - \[Joseph Lopes\] Analisar Datadog operator: Investigar se o Datadog operator consegue identificar certificados com datas de validade desconhecidas.
  - \[Joseph Lopes\] Testar validade SSL: Avaliar o uso dos testes sintéticos do Datadog para validar certificados de servidores através de URLs.
  - \[Renato Zannon\] Obter acesso Cobana: Solicitar permissão de acesso à administração de certificados no portal do Cobana para auditoria.

  
  

### **Detalhes**

  - **Monitoramento de Certificados Internos no Datadog**: Renato Zannon apontou a existência de uma flag no Datadog capaz de ativar a leitura de todos os certificados presentes no cluster, permitindo a criação de monitores internos na ferramenta ([00:00:52](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.9a6ks1pua7ug)). Joseph Lopes e Renato Zannon discutiram o uso de uma planilha preenchida com campos relevantes de certificados e a ativação da função de verificação do operador do Datadog para cruzar dados e gerar alertas proativos de data de validade, reduzindo a dependência de atualizações manuais na planilha. O consenso estabelecido foi testar essa funcionalidade do Datadog, ponderando que certificados renovados automaticamente pelo gerenciador de certificados apresentam baixo risco operacional ([00:02:52](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.hznk4dulxvnv)).
  - **Revisão da Planilha de Certificados e Identificação de Casos Manuais**: O problema central abordado foi a necessidade de rastrear certificados que exigem renovação manual e representam riscos operacionais. Renato Zannon analisou 53 linhas na planilha de certificados, identificando itens críticos próximos ao vencimento, incluindo um certificado do Cobana com vencimento próximo ao dia primeiro de abril, e constatou que registros de integração mTLS com o sistema SNG e referências a cofres de chaves possuem datas idênticas ou carecem de localização e data de expiração clara ([00:04:48](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.pa3gcxir1rq8)). Renato Zannon mencionou que esses casos podem indicar conexões abandonadas ou exigir validação direta pelo operador do Datadog ([00:06:22](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.wkwz1huyjdp0)).
  - **Análise de Permissões e Histórico de APIs do Cobana**: O grupo debateu o histórico de atualizações de APIs do Cobana, onde certas alterações foram evitadas por receio de quebras sistêmicas, resultando em certificados expirados. Renato Zannon relatou dificuldades de acesso administrativo para listar certificados de ISO, mas obteve a confirmação de que um certificado de infraestrutura colateral expira em abril de 2027 ([00:14:23](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.76tvx12l7ua9)). Joseph Lopes argumentou que os elementos presentes no cluster e gerenciados pelo gerenciador de certificados já executam renovações automáticas, tornando mais relevante monitorar o próprio gerenciador do que cargas de trabalho individuais ([00:17:26](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.7eg8ybm8twn6)).
  - **Avaliação de Testes Sintéticos do Datadog para URLs**: Joseph Lopes apresentou a descoberta de um modelo de teste sintético no Datadog voltado para a validade de SSL, demonstrando via compartilhamento de tela que a ferramenta permite configurar asserções de expiração (como alertas para prazos superiores a 21 dias), versão de protocolo TLS e tempo de resposta de URLs ([00:20:30](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.hoo2hk1gn8rx)). Renato Zannon ponderou que essa abordagem valida apenas certificados de servidores externos via URL, enquanto o maior desafio reside em certificados de clientes e aplicações internos armazenados em cofres de chaves, os quais não podem ser validados automaticamente sem a inserção direta do certificado ([00:21:54](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.q2lm3mjuxwb5)).
  - **Implementação de Lembretes no Slack como Solução de Curto Prazo**: Joseph Lopes sugeriu o uso de lembretes enviados para canais do Slack com base nas datas de expiração como uma alternativa inicial viável, visto que a criação de limites lógicos diretos no Datadog apresenta dificuldades operacionais equivalentes ([00:21:54](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.q2lm3mjuxwb5)). Renato Zannon concordou com a adoção de uma solução de baixa tecnologia para o curto prazo, evitando complexidades excessivas no Datadog e mantendo atualizações manuais na planilha de controle ([00:23:38](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.ybuplzu3v7xt)).
  - **Gestão de Ativos e Ciclo de Vida no Jira**: Renato Zannon e Joseph Lopes discutiram a estruturação do controle de certificados no Jira, avaliando a necessidade de centralizar a gestão do controle em um time específico enquanto a responsabilidade técnica pelo ativo permanece com a aplicação proprietária ([00:25:22](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.wc70qr84l2fk)). Renato Zannon propôs o desenvolvimento de uma automação via ferramenta N8N para enviar notificações no Slack com 30 dias de antecedência e abrir um ticket de renovação no Jira 15 dias antes da expiração ([00:27:12](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.s4b6x6uow86z)). Renato Zannon também avaliou plugins pagos do Jira, como o gerenciador de licenças, mas manteve ceticismo sobre o potencial de automação em curto prazo ([00:28:29](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.pwinumetbw7k)). Ficou acordado direcionar a implementação do agente de notificação para Leandro ([00:30:16](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.rhbdug9t01s)).
  - **Definição de Canais de Alerta e Prevenção de Fadiga**: O grupo discutiu o formato ideal para o envio de alertas, avaliando se as notificações deveriam ser direcionadas a um canal centralizado ou diretamente ao canal da equipe responsável. Renato Zannon e Joseph Lopes concordaram que canais centralizados sofrem com o silenciamento por parte dos participantes quando grande parte do conteúdo não é relevante, sendo preferível direcionar os alertas para o canal específico da equipe detentora do ativo ([00:32:25](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.w0ifoir2bgv8)).
  - **Monitoramento da API do Cobana e Criticidade dos Certificados**: Renato Zannon investigou a API do Cobana e identificou um endpoint para gerenciar, incluir, excluir e listar certificados cadastrados na conta, além de integrações diretas mapeadas com o N8N ([00:37:11](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.agtvwo8uyfql)). O grupo debateu a criticidade dos certificados do Cobana, Crio e parceiros bancários como BTG e Itaú, com Renato Zannon mencionando um certificado de conexão do Itaú renovado automaticamente e acompanhado por Keila ([00:35:54](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.2yk748wrys78)). O consenso final foi de que os certificados do Cobana, Crio e bancários possuem níveis equivalentes de criticidade para a emissão de boletos e contratos, e Renato Zannon encerrou a discussão alinhando a verificação dos processos de renovação ([00:40:08](https://docs.google.com/document/d/1MCqktR3NiMW7h6BRpmjszejWy2SiFrrRzgn6fRh8Vy4/edit?ouid=108913238464406425154#heading=h.174beo1b0lht)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=2555OMkvnJwUxZJitwMFDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 14, 2026

## **Gestão de certificados - Monitoramento e alertas - Transcrição**

### **00:00:52**

  

**Joseph Lopes:** Ano, beleza.

**Renato Zannon:** Eu vi que tem uma flag no datg que dá para ativar lá, que ele lê todos os certificados que tá no no cluster também. E aí a partir daí a gente consegue montar monitor no Dog, só que só porque é interno, né? Sim, porque externo de fato, a gente garoto.

**Joseph Lopes:** Tô ouvindo. Só não vejo.

**Renato Zannon:** Colocar você.

**Joseph Lopes:** Eu só tô vendo o Rodrigo. ouvindo. Tu

**Renato Zannon:** Tá vendo só Rodrigo? É por causa da da posição da câmera aqui. Parece que tá meio de lado. É a parede, sei lá. Aí ó, se eu tivesse aqui não precisava nem entrar na cal, era só fazer todo mundo presencial. Ó,

**Joseph Lopes:** Pois é,

**Renato Zannon:** mas eu tô aqui que eu tô no computador.

**Joseph Lopes:** né? Beleza.

**Renato Zannon:** Você quer entrar aí para mostrar? Entra na na mítica. Ah, sim. Mais fácil porque sabe que só Linux que funciona aqui. Como é que apanha para colocar na TV?

**Joseph Lopes:** Ele não tanca, né? Eu já conectei aí, ele fica travando.

**Renato Zannon:** Deixa lado ele pega também.

  
  

### **00:02:52**

  

**Joseph Lopes:** É demais para ele.

**Renato Zannon:** Tem um esqueminha aqui, ó, do compartilhar a loja de aqui, ó. Era se o bag entrasse, né? Ele que montou ou não? É, ele voltou a planilha com que ele entendia que era importante ali de campos e a gente vai para enchendo. Eu vou, eu tirei o filtro dos respirados ali que tava que eu tinha colocado para testar. Boa. Bastante coisa aqui. Eu tava comentando com eles aqui, Joseph, eh, daquela função do checkls lá do datadog, do datadog operator. De repente, dá pra gente ativar lá e testar se vai se vai bater a lista que o datog vai enxergar com a lista que foi levantada. E aí a partir daí a gente consegue gerar alguns monitores lá no datadog de data de validade, prosperidade com data de aspiração, dá para o que for de certificado interno dá pra gente monitorar mais proativamente, né? Não precisa ficar tão dependente de uma de atualizar na planilha também. Mas esses cara, esses certificados que são atualizados automaticamente de search manager e tal, são os que mesmo me preocupam. É assim, pode ter um problema operacional ali dele e tal, a gente tem que monitorar e tal, mas a chance desses não terem algum tipo de problema é muito baixo, sabe?

  
  

### **00:04:48**

  

**Renato Zannon:** Aham. Eh, justamente porque são renovados automaticamente. O problema são os casos que a gente precisa veração manual. Já tem ali, ó, coisa que dá para vencer, que é do cobana. Coisa boa. Já, já entregou o valor já. Tá próximo dia primeiro já. Na última reunião tinha falado de colocar 15 dias paraas notificações, né? 30 dias, 15 dias. Isso é amanhã já tem já tem que alertar tirar. Esses não tem valor agora, né? Eu acho que não. Acho que não. Senão já tinham gritado, né? Tem uns 10 11 aqui. Robando, também esses aí que são de de aplicação, como é que eles foram para aí? O time levantou aqui o que era solução externa que tinha certificado cadastrado Cobana, pelo que eu entendi, direta no portal deles. Eh, MTS. M. Tá. Então, então é uma credencial, não é um certificado, não é um certificado. Agora ten uma dúvida aqui se eles emitem, se é o banco que emite, a gente cadastra na plataforma.

  
  

### **00:06:22**

  

**Renato Zannon:** Ah, entendi. Faz sentido para pro Cobana poder se autenticar no banco e poder nosso nome. Exato. Sim. Entendi. Linha certa por data aqui. Deixa eu ver se acho uma parada experimentando. Aproveito e mostro para vocês que quer ver, ó. Inclusive, esse aqui é um exemplo. Ah, vi, gente, são só 53, não são tantos quanto tá listado, né? Entre que tá OK, atenção e crítico são só 53 linhas. Crít tá muito perto de espiral. É, são só dois primeiros. E os que tá a tensão aqui é mês 10 e 11 e um que tá sem data bem. É, esse a gente não conseguiu achar. Cadê a respiração? Hum. Onde que ele fica? Se cubernetes é acho que sim, mas não dá para saber se ele tá rodando em algum lugar, né? A gente sabe que ele existe, mas sabe onde ele tá, né? Store. É, talvez para esse caso aqui seria bom se conseguisse rodar o pelo datadog operator, tentar achar ele e ver se expõe a data. Acho que esse seria o primeiro caso que trazer trazer algum valor, né?

  
  

### **00:08:13**

  

**Renato Zannon:** É, ali tá mencionando senha do K store, né? Não tem ali a aplicação que ele tem como referência responsável aliáos e é um certificado para integração com a SNG. A gente descobre DMTLS. Nossa, nem sabia desse caso de TS. possivelmente conexões associadas Não pô, mas todos têm essa observação aqui, possivelmente abandonado, né? São bem poucos que quatro ou cinco, só que não tem. Será que confere? É, aí é um excelente momento para sanitizar se precisa. É estranho tudo isso aqui com vencimento, com o mesmo vencimento 272727, mas sem uso. RS é do é o B3 para registro de gravando. Alenação de a coisa brasileira de ficar dando sistema com nome de sigla. Tudo cara tudo é nome de uma sigla. Você nunca descobri que tá negócio. Deixa eu ver se eu descubro se esse certificado tá no limite. E a gente já matei esse cara também. Так. Nossa, minha bateria tá um bicho. Что? Ah, tá compartilhando na tela ali. Vai acabar. Tchau. Ele vai acabar.

  
  

### **00:14:23**

  

**Joseph Lopes:** Beleza.

**Renato Zannon:** Tudo bem? Boa tarde. Certificados. Usei a IA para tentar pegar achar todos os certificados que existem na WS. Não, mas não é nem esse não. A dúvida, a dúvida são uso do cobana. Ah, tá. Cobana, tem alguns apontamentos aqui que você fez sobre possivelmente abandonada influência selecionadas a ele, entre outras coisas. Tá, teve um de boa. Teve uma época que eles pediram pra gente atualizar as APIs, só que a gente ficou com medo de remover coisas e acabar quebrando. Então daí a gente deixou algumas coisas que acabou sendo inspirado. E ali tem uns tipos que estão marcados como outro. Esses caras não são perdão. Pra esquerda o aqui, ó, que tá marcado como outro. Esses caras são o quê? Mais pra esquerda, por favor. Cara, eu acho que são MTL, MTLS, desculpa. MTLS é melhor. Mas de todo jeito assim certificado é certificado. É, é só se eu consigo ter acesso Iso. Verificamos. Eu não tô autorizado a executar essa são. Não consegue listar.

  
  

### **00:17:26**

  

**Renato Zannon:** Não táando vir aqui em administração certificados tem essação não e tem mas eu não tenho. A gente consegui aqui que tá de férias. Tá de férias. Eu tenho, é, eu tenho um casal do cubano aqui. Eu posso mandar mensagem lá. Peguei aqui quando espira é em abril de 27ng. Qual desse? Esse esse de PSP colateral. Vou colocar aqui, ó, certinho. Ligar no canal. Tá longe, mas não tão longe. Mas a pergunta fundamental, com essas informações, a gente conseguiria criar um mecanismo de Então, eu dei uma olhada se tinha tem um esquema no datog de reference table que você consegue subir uma planilha e usar para algumas coisas, mas não dá para usar como fonte de valor para monitor. Então isso já tá descartado. A questão do checkls, tudo que tiver rodando no cluster, a gente consegue ver com ele. Eu preciso só implementar isso lá para ver quais métricas ele vai liberar. Eu já vi que tem a métrica de expation date e aí a partir disso sim a gente consegue gerar um retorno. Quer falar?

**Joseph Lopes:** Eh, eu ia dizer que o o que tem no cluster ali, a gente não precisa se preocupar em relação à aplicação, porque, tipo, manager, ele já faz a a renovação automática e, inclusive, eu acho que faria mais sentido ter um monitor em cima dele do que eh alertas de certificados de workloads.

  
  

### **00:20:30**

  

**Joseph Lopes:** É, e eu tava dando uma olhada aqui, a gente tem dentro do teste sintético do data Dog, tem um template de SSL eh validity que você consegue eh ter acesso a essa informação. Eu acabei de descobrir isso, ó. Eu vou compartilhar rapidão só para

**Renato Zannon:** Pode puxar aí. Vou dar conhecimento ali, tá?

**Joseph Lopes:** tá dando para ver.

**Renato Zannon:** Oh.

**Joseph Lopes:** Ó, eu vou fechar aqui. Eu eu tinha vindo em novo teste, que é usando o sintético teste, né? E aí ele tem um template já de validação de SSL. E aqui, ó, em assertions, ele coloca certificate. Vai, ele falando que certificado vai inspirar em mais de eh em mais de um de do que 21 dias. Aí ele coloca a versão do TLS, coloca o spons time. Então a gente consegue ter algumas informações do certificado. Eh, esse teste aqui é de browser. Imagino que a gente consiga colocar um link, eh, uma ORL e ele vai fazer essa validação.

**Renato Zannon:** Eu

**Joseph Lopes:** Agora, eh, não sei se ele vai funcionar para todos os casos, a gente pode estudar isso,

**Renato Zannon:** acho que

**Joseph Lopes:** mas pegar os certificados ali que são de URLs, que a gente já conhece. e testar. Eu acho que seria válido.

  
  

### **00:21:54**

  

**Renato Zannon:** é que esse aí me parece ser um certificado e ele vai validar certificado de server, né? Então ele vai, você vai dar uma URL para ele, ele vai conectar e ver a validade do certificado.

**Joseph Lopes:** Sim.

**Renato Zannon:** Eu acho que os mais problemáticos pra gente são certificados de cliente, que aí eu não vejo uma forma que ele conseguiria validar de automático assim, sem a gente passar o certificado de alguma forma para ele. Eu acho que é mais uma questão de p\*\*\*, a gente tem uma lista estática e a gente garantir que a gente recebe um alerta quando tá chegando a data. com base na data ali que a gente é porque cara tava criptografado dentro do k store da aplicação quando que o número aí essa parte de server me preocupa menos essa parte de aplicação mesmo. Não que não possa ser, por exemplo, a gente já teve problema certificado da nossa VPN, sei lá, que tem que renovar manualmente, mas cara são bem adios. Normalmente nossos certificados são automáticos.

**Joseph Lopes:** Eh, lá no grupo que a gente tem no Slexo, no canal, né? O o Lê ele tinha mandado falando do uso do de uns reminders eh chegando Vlack. Eh, eu sei que não é a melhor solução, mas dado que a gente tem a data de inspiração, eh, adicionar os reminders ali, mandando pros canais corretos, seria uma opção, tipo, só pra gente ter algo, né?

  
  

### **00:23:38**

  

**Renato Zannon:** Sì.

**Joseph Lopes:** Tô colocando isso porque me parece que a gente olhando pro data do Dog,

**Renato Zannon:** Eu

**Joseph Lopes:** a gente consegue eh saber, ter um dash com as informações, só que a gente tem muita dificuldade em eh ter um thrash que faça sentido para fazer basicamente a mesma coisa que esse reminder no slack, né? Então, sei lá, de repente, a gente pode começar pequeno usando esses lembretes no slack e avançando, mas me parece uma opção viável nesse momento.

**Renato Zannon:** concordo, cara. Eu acho que uma solução mais lowtech para agora faz mais sentido, senão a gente vai ter vai se dobrar para conseguir enfiar isso noitad de algum jeito para ter uma solução, um resultado similar. Como vocês pensam na manutenção dessa banca? Quando renovou, vem e atualiza a nova data. pelo menos curto prazo. Imagino isso. Bem processo mesmo. Não ganhe nenhuma ferramenta de mercado de de inventário de certificado. Eu eu tô com a sensação que deveria ter algo no gira. Então eu tô tô me segurando para não falar isso, porque é extremamente processual, né? Falar de gira, abrir ticket. Não tá nem falando disso. É, tô falando de cara gestão de de assets mesmo, né?

  
  

### **00:25:22**

  

**Renato Zannon:** Porque tem alguma coisa que a gente tá fazendo lá já, por exemplo, pro para acessos, né, relacionado ao gira mesmo. Tipo, tem uma parte de assistente do gira, tá com a sensação de que, pô, deveria ter alguma coisa lá relacionada certificado também. outra categoria é referente certificado. Toda vez que vai mudar o certificado, a gente passa por ali. Não, mas aí entra no processo que eu comentei. Então o fato de ter o os ativos mapeados no giras. Sim, mas como ficaria esse fluxo de atualização, entendeu? assim, a atualização, como a gente tem muitos eh assim falar de eh padronizar a forma que a gente gerencia esses certificados é outra conversa, certo? E até sete que a gente vai conseguir automatizar tudo. Uhum. Eh, eu focaria em ter um controle central assim. E se eh se for no gira, eu acho que fica inclusive familiar pro time de offs poder ser o dono disso. Tudo bem, pode escolher a planilha, aí vai fazer uma uma escolha deles, mas eh lá pelo menos eu imagino que a gente consegue criar algum tipo de de alerta o dashboard do que ele tá próximo de espirar e fazer um controle de ciclo de vida para mim. É, se forizar e cada time for responsável por atualizar aqui a data, a renovação, entre outras coisas, pode ser que isso se perca no meio do caminho.

  
  

### **00:27:12**

  

**Renato Zannon:** A gente colocar para um time só. É, eu quis dizer algo nessa linha do tipo um time que é dono do controle. Sim. E o time que quando a renovação acontece e atualiza. Não que vai ser o time que vai atualizar, mas gestor do controle, né? E o H owner fica para time da aplicação. Exato. Eu acho que é o que dá para fazer funcionar. Ah, daria para fazer até um agente para ficar mandando notificação, né? Pô, falta 30 dias para para inspirar um certificado. Ele manda no canal do Slag, falta 15 dias, ele abre um um giro de inovação. Pensei num outro N8N. Eu pensei também. É que eu conheço menos N8N, né? Mas daí centraliza a gente. Uhum. Você é é não não tem nada de não determinístico aqui que você vi gente, né? Mas deixa eu, deixa eu recomendar algo que eu não li. Rapidinho, eh, rapidinho. Mas, ó, eh, cara, tô aqui na classe, como que agora entendi, entendeu? Recomendi, ó.

  
  

### **00:28:29**

  

**Renato Zannon:** Mas aqui o monitoramento de de inspiração de domínios e certificados direto no gira. Esse é bem o nosso problema. Tem um artigo semelhante a esse no data do Dog. Posso até mandar, posso até recomendar também. Não, mas a diferença é que no data do Dog ele vai falar de coisas que estão trackadas no Dog. É, a gente vai voltar na mesma discussão que o que tá no Data Dog não é o nosso problema. É, parece que tem um plugin chamado License Manager. Já mand Excelzão aqui, ó. Pronto. Claro que é um clubinho pago. Você tinha dúvidas, né? Mas é bem isso. Headline feature monitor domain certificência. Enfim aí. Ah, mas você só inventário de certificado. Ele vi SSD mesmo. Tinha uma na de baixo aí. Esse é nada que não dê para fazer com a planilha. Mas pelo menos vai ter a parte de de alertas e tbs aí meio que pronto já. Acho que é uma escolha quase de detalhes de implementação, né, do Mas assim, eu eu sou cético no potencial de automação para esse problema, pelo menos no curto prazo. Isso.

  
  

### **00:30:16**

  

**Renato Zannon:** Precisaria do Leandro aqui, só para bater o só para passar o problema para ele. É, exatamente. Só para ele registrar a criança do nome dele. Tem alguma informação estranha nessa planilha aí que a gente preench? Eu fechei aqui, cara. Tudo certo. O do cubano pedir acesso aqui só para deixar ela mais redonda. Acho que não é eu posso pegar aqui era em 2020 é a mesma data em 2025 só de dias restantes ali na data ah tá você arrast acho que tem uma forma se você arrastar de cima para baixo vai pegar Será que tem eu acho que tá sem não, ele só não de cima cima ali. Se você arrastar de cima para baixo, ele traz a Hum, boa. Que os outros tá com na aqui, eu não achei que tinha. Talvez até nem precisasse da data ali para calcular. Tinha de emissão, né? Não deveria precisar, né? Deveria precisar. Só tava sem a fórmula na bom. entendo que é isso. Então, aí agora a gente precisa eh entregar o filho pro pai. Vou aproveitar essa semana aqui. Eu combino com ele sinceramente de uma agenda, mas botar na mão do Leandro, já que ele inventou um jeito de fazer um agente para ficar notificando isso aí.

  
  

### **00:32:25**

  

**Renato Zannon:** Ele tá na na vibe aí, tá na hype, né? Coisa que eu senti falta aqui, eh, vai lá pro finalzinho, final da lista ou última coluna? Não, da, é, não sei. Hum. Precisaríamos ter uma página para centr. alizar o, né, para isso não ficar parado sim que tá em branco, né? Esse po alertas eu não sei se eu entendi a proposta acho que seria o canal em que a gente avisa quando a inspiração tá chegando. Vamos centralizar um canal só do time, né? Isso aí se perde, cara. Tid. É, eu entendo o espírito da coisa, que é você não ter que pedir pra empresa inteira ficar monitorando um canal de certificados que 99% vai ser relevante para ele. Então pode não ser um canal, mas tem que ter algum jeito de contatar o pode ser e-mail, SMS, não sei. Talvez, talvez notificar um no canal centralizado que a maior parte da galera vai mutar e um que do do time responsável, né? Sim. É, mas aí tem que ter o, acho que esse é o propósito do canal de alerta, que é ter o canal em que eu falo com esse time. É, mas acho que é, tem que ser o canal do time, senão pode entrar.

  
  

### **00:34:07**

  

**Renato Zannon:** Acabou contando, né? Quem não se criar mais um canal só para receber alerta de certificado quem não fizer parte do fluxo vai acabar mudando. Botar isso com os alertas do É normal. Quando 90% do conteúdo não é relevante para você, você perde os outros 10. Boa. Isso eu tenho aqui pelas duas mesas e pra gente com os outros times. Eh, o do Run Book, a renovação do Coban, você sabe se são todas iguais? É a mesma coisa. Não sei. Acho que não é a mesma coisa. Não sei como vai ser enolação. Aí talvez a gente precise chamar o ting? Eu nunca participei dessa não. Às vezes não é anual. da cadência é maior. Se nem sabia que tinha certificado no comando. Tem um aqui que é o que tá próximo. Que que é o cubano? Cano é a solução que faça interface com os bancos cobrança para emissão dos boletos e tem alguma coisa ou algumas tem o o portal, mas a gente consome muita coisa para, né, as emissões. Será que não dá para monitorar ele com o datadog? Não passar ordem alguma coisa.

  
  

### **00:35:54**

  

**Renato Zannon:** você diz para saber a saúde dele quando é outra vez para ver Bom, é que daí vai ser só os certificados que estão lá, né? Não, e não tá todos lá, né? É exato. Assim, resolve parte do problema. Só vou ficar surpreso se pela PI dele tiver data de inspiração dos certificados que estão lá. Pode ser que tenha, mas parece menos provável, né? Provável se tivesse alguma integração, né? Alguma alguma forma de coletar essas, mas mais que não é nem esse o problema, é que esse tipo de certificado aí que tem outra instituição no meio e tal, um negócio burocrático assim. Você tem que saber um tempo relevante de acidência para não ter dor de cabeça. Aí eu tô pensando numa forma de de saber desse saber desses certificados sem ter que ficar atualizando a planilha, né? A pior parte do trabalho é garantir que essa planilha vai estar sempre atualizada. Se resolver esse problema, a forma de notificação é o melhor dos problemas. Tem um outro aqui que vai ter que ser assim, por exemplo, os que estão no crio Uhum. não tem como tá no ambiente dos caras, só dá para saber se logar na ferramenta, ir lá em certificado e saber o que que aconteceu.

  
  

### **00:37:11**

  

**Renato Zannon:** É assim, eu não acho que atualizar a planilha é o problema se você colocar essa responsabilidade em alguém e você falar que todo tipo de renovação do certificado passa por esse tipo. Sim. O cubana parece que tem uma peli que li certiquificado. Queimar minha língua. Tá errado nessa a minim de mim certificados está todo certificado cadastrado na conta com filtros opcionais de paginação. Pegar ele aí. É, então ver respostas aí que exemplo tem queimei na língua. Muito bom. E mas eu vi que eles têm N8N implementação direta com N8N, direto com eles. Eu não sei se o tempo é certificado. Aí tem que isso aí é o suficiente. Você tem um end point pra gente é p para excluir certificado e incluir certificado ainda. Isso legal. Mas aí a gente tem que ter o certificado, né? E se é que é um certificado deituição, na verdade a parte é essa. Acho que perdi aqui, mas vou achar fal que N8M também. Ai meu Deus. Ah, acho que integrações não. tem o acesso nos bancos para fazer esse tipo de autorização no banco ou no Cobana? No banco, porque imagino que a gente tem que entrar em contato com o banco para emitir o certificado novo.

  
  

### **00:40:08**

  

**Renato Zannon:** Acho que o primeiro que chegou pra renovação, que eu tô aqui na acreditas foi esse do Santander agora que eu falei para vocês lá no canal. É, eu eu perguntei justamente porque eu vi a sua mensagem. Talvez quem soubesse responder o Moreira. Cara, tu cobana dá para levar, parece que dá para levar pro Dot Dog. Sim. Se eu acho aqui no históri Encontrei umas dimensionando, mas nada muito iluminador, né? pesquisar melhor aqui, mas parece que dá para para eu levar algumas coisas do do colônio pro data do criar um monitor a partir disso. O mais crítico do certificado seria o cubano. Não sei se é o mais crítico. Acho que acho que os do Crio são mais críticos, né? falando de pensa que os certificados do COBAN a gente não consegue cobrar, certo? a gente tem a gente não consegue, é, a gente não consegue originar, consegue gerar os contratos. Então, os dois são muito É assim como o BTG, BTG a gente não paga. Uhum. Eu não sei se dá para classificar o mais crítico não, hein? Acho que os três têm o mesmo, momentos diferentes da esteira, mas a mesma criidade. Cara, é bem legal que ele tá falando aqui sobre o Cubana, mas não é exatamente sobre isso. Всё. Ixe, já se perdeu já. de sintético. É, não, já mudou todo o contexto do negócio. É, ele voltou naquela solução que o o Joseph, mas parece que dá para monitorar, só que parece que ele não tá não tá falando principalmente do certificado ali. A não ser que crie um crie um um monitor especificamente para aquele end point do do Star certificados lá. Eu consegui pegar um histórico aqui de 6 de julho que a Keila que é do time Cobana para o certificado usado na conexão de Itaú é renovado automaticamente ou melhor manda esse link também já depois pode ser depois deixar aqui para você nessa. Beleza. Eu vou saiu, nem vi saiu. Ele falou, ele mandou mensagem que precisar sair agora. F continuo aqui de falar com ver o processo de renovação com o É o No.

  
  

### **A transcrição foi encerrada após 00:44:45**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr