# **ð Observações**  

 out. 14, 2026

## **FinRisk \<\> Motores \<\> AI Factory**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) [Maria Moreira](mailto:maria.moreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com)

Anexos [FinRisk \<\> Motores \<\> AI Factory](https://calendar.google.com/calendar/event?eid=NmVidjFtYzU0YTVxYXNpZzlyazI2Y2hjam4gYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?usp=drive_web&tab=t.2th2c5uywuw7) 

  
  

### **Resumo**

Apresentação da fábrica de backoffice e discussão sobre automação e arquitetura.  
  
**Origem e escopo do projeto**  
Apresentação da missão da fábrica de backoffice para automatizar contratos. O escopo atual abrange formalização de autofim com alta acurácia.  
  
**Arquitetura e metas de automação**  
Discussão sobre agentes de inteligência artificial e metas para elevar a automação de 60 por cento para 80 por cento em autofim.  
  
**Estrutura organizacional e futuro**  
Debate sobre a evolução dos papéis organizacionais e a integração distribuída dos times de tecnologia.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Organização arquitetônica e governança dos agentes** A definição da alocação estrutural, propriedade de sistemas e governança dos componentes da AI Factory para a expansão futura foi debatida e adiada para aguardar maior maturidade da fase de experimentação.

  

## **Alinhada**

  - **Definição da AI Factory no CX Collection** A AI Factory foi adotada como a nova operação de vendas, cobrança e atendimento para o CX Collection.

  
  

### **Próximas etapas**

  - \[Ana Lucia\] Alinhar I-Factory e Trust: Realizar reuniões de alinhamento entre as equipes para identificar sinergias entre as estratégias de automação e as áreas de confiança.
  - \[Maria Moreira\] Migrar ambiente N8N: Migrar o sistema para ambiente auto-hospedado. Adaptar a imagem do Link Fields e estabelecer modelos de contingência de segurança.
  - \[O grupo\] Definir governança de políticas: Discutir a responsabilidade pela governança das políticas de decisão após a finalização das entregas iniciais da I-Factory.
  - \[Ana Lucia\] Criar grupo: Estabelecer um canal de comunicação dedicado para alinhar as atividades operacionais futuras da equipe.
  - \[Maria Moreira\] Enviar materiais: Encaminhar documentos complementares ao grupo para leitura e preparação da equipe.

  
  

### **Detalhes**

  - **Origem e Repercussão do Nome do Projeto Zelador**: Maria Moreira questionou a origem do nome "zelador" para o projeto, ao que Aurelio Saraiva esclareceu que o nome surgiu em uma apresentação com Sérgio, sendo posteriormente adotado devido à boa repercussão e visualizações geradas no LinkedIn ([00:01:28](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.sxqrdd6wa7uk)).
  - **Carga de Trabalho e Excesso de Reuniões**: Ana Lucia relatou, com base em levantamento feito por assistente pessoal, ter recebido convites para 250 reuniões no último mês, gerando 100 atividades e 36 pendências de entrega, ponto corroborado por Thiago Goncalves sobre a dificuldade de gerenciar agendas e responder a todas as pessoas ([00:02:26](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.jeibrminbues)).
  - **Apresentação da Fábrica de Backoffice**: Ana Lucia iniciou a pauta para que Maria Moreira e Mateus Malvar apresentassem o escopo, as entregas e as dores da fábrica de backoffice (AI Factory de Backoffice), destacando a necessidade de alinhar os trabalhos com equipes de decisão e engenharia ([00:05:30](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.lp6s9m2d0idp)).
  - **Missão e Pilares da Fábrica de Backoffice**: Maria Moreira apresentou a missão da fábrica de backoffice de transformar processos de backoffice para aumentar o percentual de contratos que fluem do lead ao desembolso sem intervenção humana, apoiada em quatro pilares: decisões imparciais, toque zero (maximização de leads que chegam à formalização sem analista), resiliência e governança com trilhas auditáveis, e desacoplamento do crescimento do portfólio em relação ao número de pessoas ([00:07:34](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.4irfgz22uown)).
  - **Escopo Atual e Métricas de Desempenho do Autofim**: Maria Moreira detalhou que o escopo atual abrange a formalização de autofim com expansão para auto equity, operando com quatro tipos de resposta (aprovação, reprovação, pendência e transbordo) e alcançando de 55% a 60% de decisões automáticas, com nível de acurácia de 97% monitorado por meio de falsos positivos, falsos negativos e falsas pendências ([00:11:46](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.f99znovzc45r)).
  - **Divisão de Responsabilidades entre Crédito e Formalização**: Ana Lucia, Maria Moreira e Flávio Costa Schechter discutiram as fronteiras entre decisão de crédito, antifraude, análise de renda (como olerites e extratos que variam entre crédito e formalização dependendo do produto como autofim, auto equity e home equity) e formalização ([00:14:13](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.uacmmz13m96i)).
  - **Arquitetura de Agentes de Inteligência Artificial**: Aurelio Saraiva, Ana Lucia e Maria Moreira discutiram como a fábrica atua como um motor de decisão baseado em agentes de inteligência artificial que encapsulam tarefas manuais, destacando os agentes existentes de documentoscopia de CNH, comprovante de residência, inteligência e cross-checks, vistoria veicular, débitos veiculares e o decisor central ([00:20:00](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.2bhnln76vcjx)).
  - **Automações de Rastreador e Quitação de Débitos**: Maria Moreira explicou os fluxos automatizados implementados após a aprovação do decisor, incluindo a instalação automática de rastreadores para logistas e a quitação automática de débitos integrada com fontes diretas, reduzindo a fricção operacional ([00:25:02](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.fyz6vxvprjby)).
  - **Governança, Testes e Metas de Automação para Autofim**: Maria Moreira apresentou o modelo de auditoria cega (reduzido de 100% para 25% de amostra conforme a acurácia aumentava) e detalhou que o foco atual para elevar a automação de 60% para 80% em autofim envolve ajustes de cluster (como RENAVAM) e melhorias na experiência de autosserviço do logista para resolver pendências diretamente na plataforma, evitando fluxos externos via WhatsApp e Slack ([00:27:26](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.c3nndcw8ictu)).
  - **Próximos Passos e Expansão para Auto Equity**: Maria Moreira indicou que os próximos passos envolvem migrar o N8N para ambiente self-hosted, adotar LangGraph e DV, além de iniciar a expansão para auto equity aproveitando 70% da sinergia de autofim, priorizando a análise de renda no início do processo ([00:31:21](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.vk13mo3ujf0f)).
  - **Alinhamento com Equipes de Trust e Modernização**: Ana Lucia pontuou a importância de conectar a atuação da fábrica de backoffice com equipes de Trust e com as iniciativas de modernização de produtos e autosserviço, garantindo que os componentes sejam reaproveitados e que a governança das políticas de decisão seja estruturada de forma coesa ([00:33:46](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.gfnyk243vyyl)).
  - **Contexto Histórico e Filosófico da Criação das Fábricas**: Thiago Goncalves contextualizou que as fábricas (CX, Collections, Sales, Backoffice) foram criadas no final do ano passado para acelerar frentes de trabalho, repensar operações e atingir metas de redução de custos e headcount por meio de inovação e abordagens não tradicionais ([00:37:20](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.ewnqwdqpgvnp)).
  - **Visão de Arquitetura e Governança de Sistemas**: Aurelio Saraiva argumentou sobre a necessidade de estruturar os sistemas em contextos corretos de engenharia (como motores de decisão e Trust) para evitar aplicações monolíticas e acopladas, garantindo que a governança seja mantida caso a frente de backoffice seja dissolvida ou reestruturada no futuro ([00:45:45](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.la4w086txhbs)).
  - **Debate sobre Estrutura Organizacional e Papel da Fábrica**: Maria Moreira, Mateus Malvar e Flávio Costa Schechter debateram sobre a evolução dos papéis organizacionais, o gerenciamento de contratos de birôs, a frustração histórica com investimentos no motor de decisão central e o questionamento sobre se a fábrica de backoffice atua como um agente temporário de transformação ou se precisa de uma área permanente de gestão pós-criação ([00:49:16](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.v96578zds6oy)).
  - **Maturidade da Expansão da Fábrica e Operações de Vendas**: Maria Moreira aponta que alguns temas são antecipados antes de alcançarem a maturidade necessária para aterrissagem, ponderando sobre a proximidade de fechar definições que ainda não estão claras, uma vez que a primeira factory está expandindo agora enquanto outras operam integralmente em business intelligence e equity. Maria Moreira acrescenta que as vendas de home equity têm início previsto entre novembro e dezembro. Em complemento, Thiago Goncalves destaca que, na área de CX Collection, a nova operação de vendas, cobrança e atendimento será definida diretamente como a AI Factory ([01:00:43](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.76y1h910vpnv)).
  - **Visão de Futuro e Estrutura da Fábrica de Inteligência Artificial para Backoffice e Software**: Thiago Goncalves avalia ser prematuro afirmar o futuro da AI Factory Software e da AI Factory Backoffice em relação a tópicos como união, sendo preciso amadurecer a visão de longo prazo. Thiago Goncalves sugere debatir com Malvar, Maria Moreira e a equipe o encaixe das peças, argumentando que a AI Factory de backoffice não deve ter uma separação rígida entre trust, motor e Crio. Em vez disso, Thiago Goncalves defende uma abordagem de resolução de problemas de ponta a ponta, integrando posteriormente os elementos na arquitetura e infraestrutura de forma distribuída entre múltiplos times ([01:01:53](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.ecnfgfqqm9hn)).
  - **Planejamento Operacional, Uso do Crio e Otimização de Custos**: Ana Lucia sugere direcionar a próxima reunião para uma pauta prática e operacional, abordando o uso do Crio, questões de caixa e como alinhar a autonomia atual da factory com o médio e longo prazo ([01:03:17](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.dklslac51wm0)). Ana Lucia ressalta que a principal preocupação é evitar desperdício de dinheiro e custos adicionais, garantindo o reaproveitamento do que é desenvolvido externamente. Para viabilizar esse alinhamento, Ana Lucia propõe a criação de um grupo de trabalho restrito, com o envio de materiais complementares por parte de Maria Moreira para leitura da equipe ([01:04:19](https://docs.google.com/document/d/1CSpv9aVzikTQxG0CRjGQzGJrBQmWw-dNKzojUsI_MZY/edit?ouid=108913238464406425154#heading=h.jcileubnut8i)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=sho-Ap2vzyApEsXxa42CDxIQOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 14, 2026

## **FinRisk \<\> Motores \<\> AI Factory - Transcrição**

### **00:01:28**

  

**Maria Moreira:** Oi, oi, boa tarde.

**Aurelio Saraiva:** Oi, Maria, tudo bom? Boa tarde.

**Maria Moreira:** Bem, ali, de onde você tirou o nome zelador?

**Aurelio Saraiva:** Zelador, não fui eu que dei. Na verdade,

**Maria Moreira:** Ah.

**Aurelio Saraiva:** eu não tinha dado nome nenhum. Aí a gente estava uma apresentação com com o Sérgio. Sério, vamos dar nome as coisas, vamos chamar de zelador. O que que vocês acham? E aí foi lá.

**Maria Moreira:** Eu

**Aurelio Saraiva:** Mas assim, eu não tinha pensado de nome nenhum, na verdade, do projeto. Eu, na verdade, eu só tava chamando de agente Lopimento.

**Maria Moreira:** achei o nome muito bom, na verdade.

**Ana Lucia:** Hello.

**Aurelio Saraiva:** É, mas não fui eu que quer o nome,

**Maria Moreira:** Ó,

**Aurelio Saraiva:** não bate.

**Maria Moreira:** pois fale pro Sérgio que o nome foi bom, porque eu li a postagem no LinkedIn por causa do nome. Não, o que faz um agente zelador.

**Aurelio Saraiva:** zelador.

**Maria Moreira:** Se talvez não fosse o nome, eu não sei se eu teria lido, mas achei que chamou atenção

  
  

### **00:02:26**

  

**Aurelio Saraiva:** Tem que dar bastante repercussão ali, tá? TV eh teve muita visualização.

**Maria Moreira:** no passado.

**Ana Lucia:** E eu ainda vou repostar também.

**Maria Moreira:** Acho que vai repostar. Vai repostar.

**Ana Lucia:** Eu vou falar Aurélio.

**Maria Moreira:** Ja.

**Ana Lucia:** Aurélio Rox. E é isso.

**Aurelio Saraiva:** Ah, agora vou vamos transformar o zelador no projeto open e a gente libera.

**Maria Moreira:** M.

**Aurelio Saraiva:** Não dá muito trabalho responder as pessoas.

**Ana Lucia:** você ia falar. você ia falar. Você quer isso paraa sua vida, você já tem filho.

**Aurelio Saraiva:** Não,

**Ana Lucia:** Olha,

**Aurelio Saraiva:** não quero, não quero. Já, eu já fico, já fico devendo resposta paraas pessoas da que não acredita.

**Thiago Goncalves:** M.

**Aurelio Saraiva:** Imagine se eu tiver que responder as pessoas externas.

**Ana Lucia:** você sabe que eu comecei a perder uns pacotes, né? Aí eu tô com a minha tentando me ajudar a me organizar nas minhas prioridades, nas minhas coisas, etc e tal. Aí ela assim para mim, no último um mês você esteve invitada em 250 gênos.

  
  

### **00:03:33**

  

**Ana Lucia:** Dessas 250 você saiu com 100 atividades.

**Aurelio Saraiva:** Quantas você fez?

**Ana Lucia:** Falta você entregar 36.

**Aurelio Saraiva:** Nenhuma.

**Ana Lucia:** Falei, veja bem, eu acho que era melhor não saber.

**Thiago Goncalves:** Eu recebi um feedback parecido

**Maria Moreira:** Veja as suas agendas. Yeah.

**Thiago Goncalves:** dela em relação à agenda. Você tá em não sei quantas agendas que você participou. Você tem que achar tempo para fazer coisas e não só participar em reunião.

**Ana Lucia:** É, ela não falou que eu participei porque eu realmente não participei de todas, né? Mas se você tá invitado, você tem a transcrição, ela fala: "Você estava invitado em 250". Pois é, né? Eu tento me tirar das agendas, mas só esperar o Rodrigo e o entrarem também. Oh.

**Flávio Costa Schechter:** E aí, gente? Desculpa demora aí.

**Thiago Goncalves:** E eu, esse negócio de conseguir responder todo mundo é um negócio Impossível, né? Também.

**Ana Lucia:** Não consigo. M.

**Thiago Goncalves:** E aí, Flávio, quando que você vai pagar um peixe para mim lá na rua do Porto?

  
  

### **00:04:46**

  

**Thiago Goncalves:** Agora tô morando perto de você, cara.

**Flávio Costa Schechter:** quer vir agora? Vem, vem, vem nadando.

**Thiago Goncalves:** A gente faz, é,

**Aurelio Saraiva:** Ja.

**Thiago Goncalves:** tá, tá para ir nadando.

**Flávio Costa Schechter:** Tá bom.

**Thiago Goncalves:** Tá maluco, né? chegarem no rio Pirascaba já era. Vira saudade.

**Flávio Costa Schechter:** Se você tá morando perto, você sabe o que eu tô falando. Tá uma tempestade aqui.

**Thiago Goncalves:** É, então aqui, cara, virou o tempo de repente aqui. Tá, o negócio tá horroroso também.

**Flávio Costa Schechter:** Para onde você tá? Onde você tá agora, cara?

**Thiago Goncalves:** Corumba tá aí, conhece? Pouquinho depois de Rio Claro.

**Flávio Costa Schechter:** Ah, beleza.

**Thiago Goncalves:** Aqui fica entre Rio Claro e São Carlos.

**Flávio Costa Schechter:** Aí sim. Ah, pô, pertinho. Vem aí. Vamos marcar, pô. Carioca sempre fala isso. Bora marcar. Bora marcar.

**Thiago Goncalves:** É.

**Flávio Costa Schechter:** Marca nada nunca. Macar. Yeah.

  
  

### **00:05:30**

  

**Ana Lucia:** Mas vamos aí, gente. Bom, acho que estamos a maior parte aqui. Só tá faltando o Rodrigo. Acho que primeiro não falta mais.

**Thiago Goncalves:** Ja.

**Ana Lucia:** Agora tá completo. Agora não falta mais só o Rodrigo. Eh, mas vamos lá. Por que que eu puxei essa agenda, tá? Eh, por alguns motivos. Eu acho que esse aqui é um grupo importante de alinhamento de trabalho, etc. dado as evoluções, tão que eu tenho visto aí bem sucedidas. as da Factory, né? Eh, de Beoffice. Eh, então o que que eu pedi até paraa Maria e pro Malvar? Acho, não sei se todos estamos na mesma página, não vou falar até por mim, tá? Eu e o Thiago a gente se fala direto, mas, por exemplo, assim, a gente nunca aprofundou o que que a galera tá fazendo nesse actory de backofice, a gente não abordou esse tema, né? Então acho que para esse grupo aqui seria super importante, e a Maria montou material para explicar pra gente o que que é factory de backoffice, o que que eles estão se propondo a resolver, um pouco de entregas que eles já fizeram, o que que eles estão imaginando.

  
  

### **00:06:35**

  

**Ana Lucia:** Eh, e também um pouquinho de algumas dores que eles têm hoje quando eles precisam usar a nossa indí de decisão, alguma, alguns algumas problemáticas que eles estão trazendo e etc. Então essa agenda nasceu tanto de um papo meu com a Maria e com o Malvar,trazendo algumas dores, pedindo como é que eles poderiam atuar e etc. Quanto um papo que o Aurélio me puxou no Imperson falando: "Nalu, o pessoal precisa lá plugar na decisão indíia. Aí o Edu tá fazendo o negócio, falei: "Pera, vamos colocar a bola no chão, vamos alinhar todo mundo onde estamos, como vivemos, do que nos alimentamos." Não tenho expectativa aqui uma agenda de uma hora para tudo isso que eu falei, né? Entender o que que ela a factor de bef, que que eles já fizeram, o que que eles estão fazendo, um pouco das dores. Não tenho expectativa de que hoje a gente vai tomar todas as decisões e resolver todos os problemas para todo mundo sair junto aqui do outro lado. Mas acho que é uma primeira agenda importante e daí a gente entender próximos passos, tá bom?

  
  

### **00:07:34**

  

**Ana Lucia:** como é que esse grupo se ajuda até para ir destravando a galera da I Factory e tudo mais. Beleza?

**Maria Moreira:** Boa.

**Ana Lucia:** Tak.

**Maria Moreira:** Vamos lá. Eh, deixa eu pegar aqui. Gente, tem vários materiais. Eu tentei deixar um bem sucinto, mas se precisar aprofundar eu posso ir abrindo outros para dar mais contexto. Aí, como vocês sabem, não sei se sabem todos, mas a toda factory tinha que ter uma missão, né? E assim como a de user para potencializar vendas, backofice, recuperação, etc. ou a de CX, a de backoffice, ela nasce como uma missão de transformar processos de backoffice, ou seja, de que não estão no fronto off com o cliente. Eh, e eu acho que essa palavra backoffice talvez não seja a melhor. Às vezes, dependendo da instituição, pode ser middle office ou backoffice, etc., mas em vantagem competitiva com IA, aumentando o percentual de contratos que fluem do líde ao desembolso sem intervenção humana, com decisões padronizadas, rastreáveis e auditáveis. a gente colocou com vontades competitivas utilizando IA, mas não necessariamente a nossa missão fica declarado que é só IA, né?

  
  

### **00:08:50**

  

**Maria Moreira:** Porque tem processos que podem ser automatizados sem a necessidade de A. E não é porque a gente é IF que tem que tomar decisões.

**Aurelio Saraiva:** M.

**Maria Moreira:** baseado só usando essa tecnologia. Ah, então nossa squad, ela é pautada em quatro pilares que orientam aqui o nosso dia a dia. A primeira delas é ter decisões imparciais. Então, um dos principais desafios quando se olha para processos eh de backoffice é que existem critérios que eles são subjetivos de acordo com os analistas ou com a experiência, etc. Por mais que você tenha um padrão de processo construído, existe muita subjetividade. Pode existir muita subjetividade. Então, a gente encontrou isso muito nas entrevistas mesmo. Lead foi tomado decisões diferentes, porque o analista carrega também dentro dele ali um pouco do escopo do da tomada de risco ou da indecisão e etc. Ah, então o nosso primeiro pilar é ter decisões imparciais, fazendo com que o mesmo procedimento padrão seja submetido de acordo com todos os agentes. é toque zero, ou seja, maximizar os leades que chegam a formalização sem analista, então conseguir ir até o final sem o intervenção humana, tendo resiliência e governança, ou seja, conseguir rastrear 100% da decisão do agente da resposta até o topo, quais foram os dados constados, como que foi a memória de cálculo dele, como que foi o o think ou reasonable que ele tem dentro.

  
  

### **00:10:20**

  

**Maria Moreira:** eh e garantindo que eu vou conseguir ter ter essa trilha auditável caso seja necessário um processo de auditoria externo ou interno e etc, conseguindo ter uma gestão da qualidade de forma contínua. E por último, que é desacoplar o crescimento do portfólio sem a necessidade de pessoas, né? Então, muitas vezes, alguns desenhos de processos foram tomados baseado na no limite que é as pessoas. Então, por exemplo, hoje mesmo estava conversando que lá em Altofim a vistoria obrigatoriamente tinha que acontecer no momento da pasta, porque para economizar o tempo do time com agentes você pode ter processos mais moduláveis porque você não vai ter mais o custo de pessoas, você consegue escalar sem necessidade de ter a mesma proporção de número de pessoas evoluindo. Então, o nosso objetivo era crescer o portfólio sem crescer o número de analistas na mesma proporção. Então, o nosso escopo atual tá voltado para formalização autofim com expansão para autoep. a gente hoje já tem ah parte do nosso time tá dedicado para incrementar, fazer melhorias contínuas em autofim, enquanto que outra parte já tá expandindo, olhando ali pra parte de formalização e renda autoequage de acordo com o roadmap que vai acontecer.

  
  

### **00:11:46**

  

**Maria Moreira:** Ah, todo agente que nós temos, eles podem ter quatro tipos de resposta. Então, pode ser uma resposta de aprovação, reprovação, pendência ou transbordo. transbordo é quando ele não consegue tomar uma decisão e vai para um analista eh complementar aquela decisão e seguir com o processo. Então, a nossa squad hoje ela é composta por eu como BIO, uma pessoa de BP que a gente chama aqui de AI Process Manager, eh o time de engenharia, pessoal de analytics e uma pessoa que é especialista no assunto. E aí ela pode ser rotacionada, né? Então, a gente trouxe é uma pessoa de formalização para dentro da factory para facilitar a comunicação e não ter que ficar indo e voltando. A gente trouxe alguém com senhoridade e até capacidade de decisão para ajudar ali no dia a dia. O que que já foi realizado hoje, né? Então, basicamente foi formalização autofim. Tá com uma média ali de ah 60, 55 a 60% de decisões automáticas. E aí essas decisões, elas automáticas podem ser aprovação automática, competência automática e reprovação automática.

  
  

### **00:12:58**

  

**Maria Moreira:** Nosso nível de acurácia, que é a forma de medição da qualidade, tá em 97%. Em outubro a gente faz ainda auditorias supervisionadas. Eh, saímos ali de 90% no começo para 97% agora. E e a gente tem também como indicador falsos positivos, falsos negativos e falsas pendências. O falso positivo é o que gera impacto em risco, ou seja, você aprovar sem a necessidade, sem sem deveria ter sido aprovado, deveria ter sido negado ou pendenciado, por exemplo. Falso negativo é quando eu recuso, mas poderia ter passado, poderia ter sido aprovado ou pendenciado. E falsa pendência, quando eu pencio, deveria ter se tomado outra decisão. Então, a gente acompanha esses três indicadores também. Além da Corá, ah, a gente tá em 6.4% 4% das aprovações, mas nem todas nem todo falso positivo eh significa que ele foi paraa frente, significa que o agente tomou uma decisão que poderia ter sido melhor. Ah, na nossa cadeia hoje. Opa, pode falar.

**Ana Lucia:** Rapidinho, Maria, tem um ponto na Acreditas que eu sinto desde sempre, assim, quando a gente fala formalização pode ser muita coisa.

  
  

### **00:14:13**

  

**Ana Lucia:** Então, quando a gente traz aqui que essa frente o objetivo é tudo isso que a gente falou, né, de tirar dependência de pessoas, ter um processo mais liso e e a gente fala que o foco é formalização, o que que a gente quer dizer com isso? por exemplo, decisão de crédito. Tem algumas coisas que em algum momento eu já vi dar uma escorregada para formalização ou ficar no time do Flávio ali mesmo. Então, na minha visão, a gente tem coisas que são decisão de crédito, uma questão de risco, tem coisas que são uma questão de antifraude também, que também é um risco de de fraude ali. E no final tem algumas coisas que são mais decisores de negócio e chequ.

**Aurelio Saraiva:** M.

**Thiago Goncalves:** Amin.

**Ana Lucia:** para que de fato a gente consiga fechar aquela operação. Quando você traz formalização, a gente tá falando de tudo isso, a gente tá falando mais desse escopo que realmente faz um cheque de tudo que aconteceu e meio que fecha aquele lead. Yeah.

**Maria Moreira:** Perfeito. É uma mistura mais os dois últimos do que do primeiro.

  
  

### **00:15:19**

  

**Maria Moreira:** No escopo de autofim, só tem um motivo que é uma decisão de crédito que foi para time de formalização, que é quando é o cliente creditas. Ah, basicamente eu acho que por por débito técnico da experiência, quando o cliente ele acreditas, o time de crédito ele não analisa o comprometimento de renda dele do que tem lá em servica, mas analisa de forma manual quando acontece, mas fica a cargo do time de formalização pedir aquitação para da dívida quando precisa para poder enquadrar. Então, por exemplo, isso seria um risco de você gerar um cliente com comprometimento acima do necessário, por exemplo. É só esse motivo que transbordou, que veio da mesa de crédito pro time de formalização. Eu acho que os outros estão todos redondos e ficam lá no escopo de lá. O que o time de formalização também olha, ele olha assim uma capacidade de antifraude também, tá? Então ele ainda faz documentoscopia no sentido de fraude,

**Thiago Goncalves:** อ

**Maria Moreira:** análise de fraude, mas também alguns pontos de contato de acordo com os croschecks para verificar validações com ligações ali com o cliente para esclarecer alguns motivos que foi apontado na política de decisão de de fraude.

  
  

### **00:16:39**

  

**Flávio Costa Schechter:** Eu tenho exemplos para complementar que eu não sei se a pergunta da Anu eh quer encostar nesses meus exemplos também. eh eh análise de renda de olerite, que é um tema que na teoria sempre deveria ter sido crédito, na prática sempre foi formalização, análise de olerite, extrato era crédito. Aí na nova arquitetura de auto equity, a gente tá na tá trazendo para crédito. Tem um outro ponto que é o KYC, quando ele deriva. Eh, hoje na operação é o que vai ser um tema dono, dono mesmo é latimo de PLD, né? Parte de de P de PLD, né? O que o o aspecto de PLD dentro do KC, né? Mas na operação responsável a crédito, como funciona hoje? Eh, tá na por conta de custo, tá na etapa, no final do funil, tá na etapa de formalização. IVA cai na na experiência do analista de formalização, a gente tem um canal no Slack, ele sobe lá e eu respondo os comitês pelo Slack.

  
  

### **00:17:57**

  

**Flávio Costa Schechter:** Existe um sistema no Slack. Eu respondo os comitês pelo Slack e a gente formaliza pelo Gira para ficar

**Maria Moreira:** Bem creditas.

**Flávio Costa Schechter:** registrado, tá?

**Maria Moreira:** Eu

**Flávio Costa Schechter:** É uma coisa que é de é de crédito, que tá em formalização hoje em dia, aí tá espalhado, tá? Isso aí a gente depende de de é um dos temas de base F que a gente precisa conseguir fazer em gestão para poder antecipar a decisão de QSC nas esteiras e derivar para crédito diretinho e deixar bonitinho, tá? Mas eu posso entrar em mais detalhes.

**Maria Moreira:** acho que esse exemplo, desculpa, só o de renda,

**Aurelio Saraiva:** Oi, M.

**Maria Moreira:** ele é até mais interessante porque cada bill é um formato, né, Flávio em Em autofim,

**Flávio Costa Schechter:** Ah, é cada B formato.

**Maria Moreira:** quem olha a renda é crédito. Em autoe equity,

**Aurelio Saraiva:** Что?

**Maria Moreira:** esteira legada. Quem olha a renda é estável é formalização, instável é crédito. Em autoe equity, nova esteira, quem olha é crédito que tá mudando e home é crédito também.

  
  

### **00:18:52**

  

**Maria Moreira:** Então é meio que às vezes bola dividida. Eu acho que às vezes até falta um pouquinho de martelo, assim, na minha visão, de estrutura organizacional, do que é o o componente de renda, por exemplo, e quem deveria ser responsável por quê?

**Flávio Costa Schechter:** Não, isso é isso é isso é claro, é crédito. A gente aí, é adepto técnico, a gente não consegue

**Aurelio Saraiva:** Não. Eh, eu acho que esses exemplos que você trouxe aí, Maria, eu acho que até eh corrobora até uma uma discussão que eu durante o imperso que eu tive oval, acho que tava, não sei se você não tava, né? Tava numa outra reunião, conseguiu participar, né? do quanto que o quanto que o trabalho do que o time de e a Factor de Backof tá fazendo, né? Eh, no final do dia, né, independente de a factory, né, ele é o motor de decisão, né, ele é uma sistema de política baseado em agentes de de IA, né, eh, e não necessariamente uma automatização de tarefa de precofice, né, ou seja, existe uma uma atividade manual, uma decisão humana que eu tô delegando ali com uma tarefa manual.

  
  

### **00:20:00**

  

**Aurelio Saraiva:** De certa forma, eu tô encapsulando ela e colocando ela para um agente de A para tomar uma decisão, né? Eh, no final do dia eu tenho opções, né? Ou seja, né, eu tenho decisões que passam pelo cri e tenho decisões que vão passar pelo agente, né? Em último caso, né? Eh, teoricamente se eh se essas atividades já tivessem já tivesse políticas no crio, né, elas nunca seriam uma atividade de backofice, né? Então, no final do dia, né, por causa que eh a ausência da da política, né, gerou o backofice, né, e daí agora gerou uma política de para automatizar esse processo, né?

**Ana Lucia:** É, eu ia só pegar o gancho, acho que para deixar a Maria terminar também, que eu interrompi no meio a explicação dela.

**Aurelio Saraiva:** Ah.

**Ana Lucia:** A gente acabou cortando. Eh, mas eu eu sinto que é um misto aqui pelo que a gente tá falando. Eu vejo coisas de trust muito claramente nessa lista que a gente tá passando.

**Aurelio Saraiva:** Так.

**Ana Lucia:** que na verdade são talvez evoluções dos componentes de tranche para alguma coisa mais agêntica.

  
  

### **00:21:06**

  

**Ana Lucia:** E no final a gente precisaria consumir as informações que esses modelos que o domínio me parece mais condizente com trusth, eh somariam a outras coisas em políticas que no final tomam uma decisão, né? Tipo CNH. CNH a gente tem um componente lá de documentoscopia. né, hoje com Serasa e acho que eles estão vendo uma contingência, né? É um domínio, é um contexto muito claro de trust, né? Eh, vistoria por imagem também é uma coisa muito ali de trust e tudo mais. Então, acho que é um mix, mas não queria cortar Maria também.

**Thiago Goncalves:** Maria quer concluir aí depois eu falo aí a o comentário do do Aurélio.

**Maria Moreira:** Eu, meu comentário ia ser exatamente o Dana Lu. Eu vejo que aqui são eh componentizações paraa tomada de decisão, sabe? Aí o aspecto de você olhar idoneedade, compli um olhar jurídico legal sobre garantia também sobre a pessoa ou sobre outras partes que se tem, porque você pode dividir o risco entre risco de crédito e risco de formalização. E dentro de formalização você tem os componentes de trush e os componentes sobre a análise da garantia ou jurídico, falando-se assim para conceder o crédito.

  
  

### **00:22:32**

  

**Maria Moreira:** Eh, eu acho que são perspectivas que se juntam. Eh, mas sim, eh, daí voltando o que a gente já tem hoje no A, né? Nós temos um agente de documentoscopia de CNH, eh, um de comprovante de residência e um de comprovante de residência para em nomes de terceiro, quando não é nominal, porque às vezes a pessoa não tem comprovante de residência, ela manda do cônjuge, quer que seja, no nome dela. Eh, a gente tem um agente que o que que a gente chama aqui de intelligence, que é o que aplica os cross checks da política do de decisão de alto fim e

**Thiago Goncalves:** Ah.

**Maria Moreira:** consegue ajudar na tomada de decisão do decisor. o de vistoria, que é da garantia, e esse junto aqui de crossck veicular, eles andam combinados, enquanto um analisa só as imagens do veículo, o outro faz um crossck sobre os dados do veículo e os documentos que se foram analisados também meio que a mistura de documentoscopia. Tem um agente de débitos veiculares, que é define quais são os débitos a serem condicionados à quitação.

  
  

### **00:23:39**

  

**Maria Moreira:** E aí todos eles mandam respostas por um decisor. E aí esse decisor coleta a resposta dos agentes antecessores e toma a decisão final, que é se vai aprovar, transbordar, ou reprovar. Cada um individualmente também toma essas decisões e o decisor ele junta. Por que a gente fez assim? assim para meio que eles os agentes serem meio que componentes, né? Você se quisesse usar só um, você a gente conseguiria usar para que ele não influenciasse sozinho no decisor e não eh e conseguisse fazer com que tivesse mais reaproveitamento. Até porque um dos grandes pontos que existem na nos produtos, eu acho que em todos, é que os processos eles não são lineares, eles são não lineares. É natureza dos processos terem idas e vindas dependências. Então, a, por exemplo, em Altofim, a taxa de refluxo é 50%, porque não necessariamente a pessoa quer seguir fazendo todos os inputs necessários. Então você consegue modular as respostas com o agente orquestrador para chamar somente aqueles agentes que precisam quando eles estão voltando. Ah, e aí olhando para além desses agentes, nós temos dois fluxos que estão em automação, que é após a aprovação do decisor, que é o fluxo do rastreador automático, que tá só automática de débitos.

  
  

### **00:25:02**

  

**Maria Moreira:** O que significa isso, né? Então, quando eu tenho uma um lead que é aprovado lá em autofim, formalização autofim, ah, se precisa por risco, né, pela política de risco, se precisa instalar um rastreador, tem uma automação que vai coloca na experiência do logista, pede para eles as datas que ele prefere que se instale, integra com o fornecedor, faz o pedido, agenda o pedido, o fornecedor vai lá na no na loja, instala o rastreador e depois isso sai da fila sozinho, porque tudo isso era feito feito por analistas, né, tanto de operações quanto de formalização. Então esse fluxo entrou, não tem a ver com agentes, mas a gente absorveu também para poder atingir aquele indicador de decisões sem intervenção humana. E o outro aqui tação automática de débitos. Aí se vocês conhecem, a Miriam super ajudou aqui no desenho junto com o zagueto desse, eh, que foi basicamente a gente tem os débitos identificados. Antes a gente pendenciava para o logista para ele fazer a quitação, ele quitava, enviava o comprovante de pagamento e a gente liberava para ele seguir.

  
  

### **00:26:11**

  

**Maria Moreira:** Então o que a gente fez foi incorporar a experiência. Eu identifico que ele tem a os débitos. O agente fala quais débitos estão condicionados paraa quitação, porque dependendo do estado ou do tipo de Detran tem regrazinhas específicas para eu saber se eu tenho que penciar um débito vencendo ou um débito vencido, por exemplo, e etc. ele aceita a quitação e ele segue paraa liberação, né? Então a gente tira ali a intervenção e tira a necessidade de fricção de ir e voltar com o logista para fazer essa quitação por fora e mandar os comprovantes. Ah, nós temos conexões diretas à fontes, então tem alguns fornecedores que a gente tem conexão direta e outros a fonte de dados a gente consome ali via crivo. É, então, por exemplo, os Pay, que é esse do débito. A gente consome o débito ali na hora que ele passa pelo agente débitos, pega o ID e esse débito tá conectado com a experiência de quitação. Ah, enfocar, a gente tem o uma fonte direta também como fallado do crio ele não vem ou quando a gente tem refluxo para não consumir um dado cacheado e nem executar a política inteira novamente.

  
  

### **00:27:26**

  

**Maria Moreira:** Autovist, que são as fotos do veículo, né, da vistoria que foram acontecendo e assim por diante. Ah, e aí a gente foi fazendo muitos testes de shadow mode e testes ABs com algumas fontes para entender quais são os níveis de falha e como que elas conseguiriam se comportar melhor e ter esse chaveamento para tentar não ter débitos de uma vez que alguma coisa falha caia a todos os agentes. Porque como eu tenho um agente decisor que depende de cinco outros, seis outros para responder, qualquer falha em um faz com que o indicador caia para baixo. E aí a a gente também tem produção, a nossa execução assíncrona, ah, e a governança das decisões contra gabaritos do analista. A gente montou um modelo de MVP que a gente começou auditando 100% das decisões. À medida que a curasse a responsividade ia batendo, reduzimos para 50 e hoje tá em 25%. Então, de forma aleatória, a gente pega por representação estatística o analista, que o agente que tomou a decisão automática, ou seja, que não foi transbordado, o analista faz a auditoria as cegas e aí a gente consegue comparar a resposta do agente com do analista para saber se nossos indicadores de falso positivos, falsos negativos ou falsos pendências estão dentro dos limares e o que que pode ser melhorado dentro dos agentes a partir desse ciclo.

  
  

### **00:28:54**

  

**Maria Moreira:** Ah, ou alguém tem mais alguma dúvida? Posso seguir? Seguir. E aí, o que que tá em curso agora? Então, para autofim, nesse mês e provavelmente ainda no próximo, a gente tá fazendo alguns ajustes de cluster, que é mudanças. Quando acontece mudanças na política da esteira ou no produto, a gente tem que adaptar os agentes. A gente tá fazendo isso agora do RENAV, do cluster, por exemplo. E o principal foco mesmo para sair de 60% para 80%, por exemplo, em altofim, a gente tem dois principais gaps. Um gap é por decisão de política mesmo. Tem que fazer contatos com o cliente para esclarecer algumas informações da política de fraude. E o outro são as pendências. Então, a experiência hoje do logista, quando ele tem uma pendência, ele não sabe o que que ele tem que resolver, como que funcionava. Ele mandava pelo WhatsApp de uma pessoa de operações que é quase que uma API, porque em Altofim não tem conversacional. São grupos mesmo no WhatsApp com cada logista que a operação tem.

  
  

### **00:30:05**

  

**Maria Moreira:** E daí eles mandavam por lá, a operação mandava pelo Slack, pro time de formalização, o time de formalização pegava no slack, colocava no sistema e tomava a decisão. Só que se você faz tudo isso fora de plataforma, os agentes não conseguem absorver essas fontes de entrada. a gente tá ajustando para dar mais visibilidade, mais capacidade paraa operação conseguir, pro logista conseguir se autosservir e ele seguir o máximo possível dentro da plataforma de autofim para não ficar fazendo caminhos infelizes por fora e aí a gente conseguir escalar. Então, por esse motivo, a gente congelou que um logista que tem a mesma pendência duas vezes, que ele não consegue se resolver porque não tá claro para ele na experiência e etc, a gente transborda de cara para não gerar fricção e não gerar perda de conversão na esteira, uma vez que tem esses pormenores para se corrigir na experiência. Ah, próximos passos, além disso, tem resiliência e escala. a gente tem que migrar o N8N para o ambiente selfost, ã, adaptar a imagem do Link Fiels e pensar em modelos fall e fallback de BOS também, por exemplo, coisas do tipo.

  
  

### **00:31:21**

  

**Maria Moreira:** E aí para depois é como a gente pensa um pouco mais em migrações para LAN GRAF, Juds, eh, e o DV, que é a nova modalidade ali de inteligência artificial, que para esse tipo de modelo de agente pode ser muito efetivo pro nosso caso, porque eles usam, tem menos, eh, menos saídas ah por modelo de linguagem, né, e mais saídas determinísticas, por exemplo. E aí, nesse mês, a gente começou a fazer o a expansão para Autoecos e basicamente 70% do que a gente fez em Altofim tem sinergia para autoecas. E aí o que a gente decidiu fazer de diferente foi a renda em auto em alto fim que nós não fizemos, a gente vai começar fazendo em autoecity e depois levando para alto fim. Esse vai ser o contrário, né? Porque lá em auto equity tá mais fácil de fazer. em autofim, é fora do sistema, é pelo Pipefi. Então, para pensar em como que vai conectar, etc. A gente achou melhor ir paraa nova arquitetura, que na arquitetura quando chegar a vez de renda, ficaria mais fácil de se conectar e orquestrar.

  
  

### **00:32:30**

  

**Maria Moreira:** Basicamente o que a gente tem de expansão para Autoequage é fazer o agente de comprovante residência, o de vistoria, o de renda e o de formalização. O que eu falo formalização é porque eu tô pegando o nome da tarefa. Não é bem um não é nem um bom nome, mas a diferença de autofim para autoequity é que autofim é um processo. Então tudo acontece na mesma etapa. Todos aqueles agentes acontecem na mesma etape. em Auto equity, como a nova arquitetura tá segmentada por tarefas, os fica até mais fácil de você colocar no ar eh meio que quase que um um em série, sabe? Porque a nova arquitetura já foi bem melhor pensada. Na antiga não, também ia ser muito parecida com a autofim. Ah, e é basicamente isso, gente. vocês quiserem me interromper para não ficar só o meu monólogo,

**Ana Lucia:** Não, eu acho que até que beleza, a gente entendeu um pouco o escopo, o que que vocês estão fazendo. Eh, realmente a sensação que eu fico é que a atuação de vocês é muito alinhada a construir agentes que ajudam a gente.

  
  

### **00:33:46**

  

**Ana Lucia:** construir agentes que ajudam a gente pode, mas construir agentes que nos ajudam a fazer tarefas de de trust no final do dia, né? Então vocês construíram uma questão ali de CNH, a gente tem a documentoscopia ali no time, né, que acho que tem que ter uma conversa em algum momento para ver a sinergia,

**Maria Moreira:** Sim.

**Ana Lucia:** porque no limear se a gente tivesse em alto fim, no auto serviço, o upload, eu não, né, como é hoje inconsignado e como tá indo a modernização de auto equity, nem precisaria de uma atividade de, entre aspas, backoffice para fazer isso. Então, acho que o primeiro ponto só, acho que isso tem que tá bem conectado, não só com a gente, mas acho que com o time de Trush, a as estratégias elas têm que se amarrando ao longo do tempo. Eh, e a gente precisa pensar em conjunto com eles ali essa evolução, não agora, mas assim, a gente se aproximando e entendendo. Eh, também tem uma amarração forte disso aqui com as modernizações, porque muito das atividades hoje de backoffice elas acontecem eh por uma inexistência de alto serviço, né, no nos produtos.

  
  

### **00:35:00**

  

**Ana Lucia:** Então, só pra gente não se atropelar lá na frente. Então, a modernização de alta equity, entregar coisas que o trabalho que vocês estão fazendo depois não vai fazer muito sentido, evitar esse tipo de cenário ou home equity ou então entender como potencializa, né, que eu acho que é o objetivo. Então, como é que vocês vão adiantando coisas que vai ajudar também nessa modernização e que não precisa ser necessariamente usado só num backoffice, mas sim também no alto serviço ser reaproveitado e tudo mais. Eh, e aí o final disso tudo tem políticas que pegam o resultado de várias coisas aí que a gente tá rodando, etc, e toma decisões. Aí sobre quem que quem quem que vai fazer a governança dessas políticas depois, né, passada aí as primeiras entregas da Factory, ferramental e etc. Acho que também é uma conversa que a gente tem que aceitar e ter. Então, para mim, o que que tem a ver com decisão em Dini? E aí, time aqui meu qualquer pessoa que discordar pode levantar a mão. Mas me parece que desse Joini tem a ver com essa questão da política, né, que vocês estão fazendo e etc.

  
  

### **00:36:07**

  

**Ana Lucia:** Eh, tem um ponto de atenção aqui de consulta direta a dados. Não vejo que seja um problema. Acho que é um problema quando a gente não consegue retroalimentar o crio com esses dados que foram consultados por fora. Aí é um problema, porque a gente tem uma questão de custo duplicado e etc, né? Eh, aí acho que o Edu consegue ajudar um pouco mais aqui. O Flávio também. A gente tem ali os conectores do criam os drivers, né, que conseguem conectar nas nossas bases internas. Acho que de alguma forma mesmo indo por fora, isso deveria se conversar pra gente num índice de custo. E além disso, aproximação acho que com trust. Eu vejo muito do que vocês estão fazendo, tendo muita sinergia com trust, né? M.

**Thiago Goncalves:** Gente, eu vou fazer um papo mais filosófico, tô brincando, não vai ser tão filosófico. É que eu quero passar o contexto lá do começo das factories, eh, e trazer a minha visão aqui do que a gente tá fazendo e talvez para onde que a gente vai certeza, em cima disso, mas é mais para tentar passar contexto que eu sei que praticamente ninguém que tá aqui tava lá desde a definição.

  
  

### **00:37:20**

  

**Thiago Goncalves:** Querem que eu faça isso ou vocês querem reagir ao ponto da da Lu primeiro para não perder a Mas

**Maria Moreira:** Vai\!

**Aurelio Saraiva:** Nada.

**Thiago Goncalves:** aí? Beleza. Eu acho que é legal trazer esse contexto porque, bom, eu acho que na realidade talvez o Aurélio participou de alguma discussão e afin mas entrou, né, de backoffice, mas eh trazendo lá dos primórdios, final do ano passado, os temas de discussão, tá? Qual era qual era a ideia, né? e vou ser bem transparente também aqui com vocês, dado que a gente também tá num fórum senior, né? Toda vez que alguém fala isso é porque vai vir alguma bomba, né? Mas a a gente a gente tinha um desejo de conseguir acelerar as frentes de dentro da acreditas como um todo e a gente entendia que o modelo de trabalho ele não tava funcionando de uma maneira adequada e na velocidade que a gente gostaria. Eh, e além disso, a gente entendia que existia um grande potencial de se pensar as coisas de uma maneira completamente diferente da que se que se faz para mudar de fato os processos e fãs ter uma cara completamente nova, uma nova roupagem da maneira que a gente faz as coisas e afins.

  
  

### **00:38:44**

  

**Thiago Goncalves:** Eh, e aí com isso a gente elencou cinco temas estratégicos. TX Collections que nasceram juntas. Hoje elas tá mesmo sobre a mesma gestão ali do Zandoná, mas na prática de time acabam trabalhando relativamente separados, né? Tem uma galera dedicada a CX e outra a collection sales, Decoxy e software development eram quatro, né? Aí tem que frente ali que tão mais paralelas. Eh, e sendo bem transparente, qual foi um dos critérios de de priorização em cima desses temas? temas que a gente entendia que tavam tinham grandes potenciais, como Iar conversacional, eh, e software development, e temas que que a gente também entendia que tinha grande potencial olhando para HCs de modo geral. Então, quando a gente tá falando de seios, quando a gente tá falando de cols, quando a gente tá falando de formalização, própria engenharia de software, produto e afins, eh, o objetivo original dos primeiros dos primeiros papos era, tá bom, a gente tem um potencial X, como que a gente consegue transformar essa operação pra gente atingir o objetivo de reduções que a gente precisa.

  
  

### **00:40:10**

  

**Thiago Goncalves:** Eh, e como que a gente transforma aquela operação, CX, Collections e Sales, eh, são bem mais simples da gente pensar nisso, né? No final é processo de atendimento, eu posso lá automatizar parte desse processo de atendimento, eu consigo de fato eh eh eliminar pessoas do do processo é mais deficiente pelo de modo geral. Vocês estão ouvindo uma perra? É, para eh beleza. Então, esse era o objetivo inicial. Quando a gente trouxe a Maria para cá, o objetivo da Maria foi Maria, precisamos pensar também num objetivo para Bex. Tem todos os desafios que existem ali, mas tem outros desafios adicionados a backofice de modo geral que é tempo lá em alto fim para para processar vendas e afins. A gente tem que reduzir isso drasticamente. Aí a Maria colocou a meta de 2 horas, se eu não me engano. Eh, toda hora eu erro esse número, Maria. E beleza, mas além disso, tem todo o desafio em cima de de repensar a operação. Então, as factors, na realidade elas também foram criadas não só para atingir um objetivo específico e um compromisso que a gente tem eh com alguns números e a frente de como a gente consegue atingir esses números e ajudar a creditas nos objetivos que a gente tem.

  
  

### **00:41:40**

  

**Thiago Goncalves:** Mas ela também nasce com o objetivo de repensar os processos e transformar o que já existe hoje. Então, acho que um ponto que o Aurélio trouxe que faz sentido e é uma linha que que é lógica é, pô, se tudo isso já existisse Sim, prov. Provente essa factory no crio, né? Não sei se você usou o crio aí como ter, provavelmente essa factor não existisse, na minha visão, não. Ela continuaia existindo na minha visão, muito provavelmente,

**Aurelio Saraiva:** S

**Thiago Goncalves:** mas ela existiria com objetivo um pouco diferente, talvez, eh, porque na realidade também foram escolhidos temas que são estratégicos para acreditas como um todo. E a factory como um todo, ao longo da sua concepção de a maternidade, ela foi mudando um pouco de de objetivo, divisão. e a gente foi cobrindo potenciais nela como como um dobro. Então eu acho que a deope para mim é uma das que tem maior potencial de transformação, de repensar a forma que a gente faz as coisas e até onde a gente pode chegar. Eh, então eu acho que esse trabalho que a gente tá fazendo aqui de aproximar as áreas do prazer também é um trabalho ótimo e importante para isso, porque eu acho que a gente precisa repensar um pouco as coisas da maneira que a gente faz e também tá abertos a tipo, cara, talvez a gente vai fazer as coisas de uma maneira completamente diferente, alinhadas aqui do ponto de vista de tecnologia, negócio e atêncio, mas uma maneira diferente do que a gente conhece, sabe?

  
  

### **00:43:15**

  

**Thiago Goncalves:** Eu tô trazendo esse ponto porque eu sei que a parte às vezes ela vai por caminhos não tradicionais para tentar resolver aquele problema que a gente precisa e afins, mas tem todo um critério também de inovação, de tentar pensar as coisas de uma maneira diferente que eh acaba favorecendo para esse tipo de de tomada de decisão. Eh, mas isso não quer dizer que depois a gente não tenha que se padronizar e discutir e evoluir, né, de uma maneira mais alinhada, mas eu acho que também traz perspectivas diferentes pras próprias áreas que estão ali trabalhando no dia a dia de como fazer as coisas de uma maneira diferente ou repensar a operação como um toda e tudo mais, tá? Eu falei que era filosófico, tá? Tô tô devagando aqui, mas é que para mim é um ponto importante da é

**Ana Lucia:** É o ar do interior.

**Thiago Goncalves:** o ar do interior. É o ar do interior e é o cheiro de queroso água ras estão passando por aqui e tá fazendo eu filosofar demais. Eu tô trazendo isso porque eu acho que a gente teve vários cenários que a gente mudou muita forma de pensar, principalmente nas que estão ali mais avançadas, eu falo de um pouco mais de tempo até, não sei o tempo da Mar, Colexel e outras que a gente tá transformando muita forma de de fazer as coisas.

  
  

### **00:44:33**

  

**Thiago Goncalves:** Software development também, né? E detoxy para mim não vai ser diferente. Eu acho que a gente só tá muito cedo ainda para entender até onde que é o potencial, né? até onde que a gente vai chegar, mas mas que os resultados são bem bem promissores, na minha visão, até agora que a gente conseguiu. Acho que tem bastante potencial, né? feito. Falei bastante, não falei nada. Não sei, mas é é paraa reflexão de fato.

**Aurelio Saraiva:** Vou vou criar um que eu chamado ler lero do Thiago.Eh,

**Thiago Goncalves:** Melhor que para falar coisa que não precisa.

**Aurelio Saraiva:** para dizer eh situações filosóficas aí assim, você é muito bom nisso. Sensacional. Eh, bom, vou trazer um ponto aqui do eh, cara, da visão de de arquitetura, tá? Arquitetura ou visão de engenharia da Creditor, tá? Eh, assim, como conceito assim, a Ifacture assim, concordo com você, nasceu ali assim para eh trabalhar uma frente separada, tá? Eh, e conseguir inovar e avançar no nos projetos, tá? Isso aí não tem questionamento, tá?

  
  

### **00:45:45**

  

**Aurelio Saraiva:** Eh, enquanto a gente tá experimentando, fazendo todo o processo ali de validando as ideias, validando as soluções, segue do jeito que tá, de qualquer jeito, sabe? O que der para funcionar funciona e a gente executa, tá? A partir do momento que a gente tem um mínimo de de de compreensão do que a gente tá fazendo, né? eh e perspectiva de expansão para outros produtos, para outras frentes. Assim, eu acho que a partir desse momento a gente precisa começar eh nomear as coisas corretamente, tá? Eh, e colocar isso dentro dos contextos de engenharia corretos, né? Independente da estrutura de time, tá? Não tô dizer que eh pode continuar dentro da Efector, mas eu acho que assim existem alguns con alguns contextos, né, de sistemas dentro da Acreditas que é, cara, o que que é o sistema de motor de decisão, o que que é o sistema de trust, né? Eh, o que que é o sistema de, sei lá, orquestrador, coisas assim, né? E eu tenho contexto específico, né? E aí é eh quando a gente vai for pensar agora na parte de expansão, né, a gente precisa começar a colocar essas caixinha no local que elas fazem sentido, né, independente de quem vai fazer fazer a a desenvolvement, se é o time de afect, né, se é o time de trust ou se é o time de eh de financial risque ali, né?

  
  

### **00:47:10**

  

**Aurelio Saraiva:** Então, essa é a minha maior minha maior eh eh ação aqui é que a gente colocar essas coisas no ponto certo, tá? para que a gente não cria, por exemplo, uma solução que é totalmente apartada de trusth, ou seja, é o o ele é ele faz um pouco de trusth, faz um pouco de financial risc e faz um pouco de seias ao mesmo tempo. E aí o que acontece, né, quando lá na frente a gente falar o seguinte, olha, não, agora o foco da do time de a factory, né, agora é dissolver essa frente e agora esse contexto passa para ser responsabilidade dos contextos que são aí o que que acontece, né? eu tenho um, eu tenho um contexto que tá totalmente amarrado, né, e que eu não consigo dividir, né? Então essa é a maior maior preocupação, ou seja, né, eh eu acabo que tendo que criar uma única aplicação tá? Onde o Alner vai ser trust e vai ser o time de falência risco ao mesmo tempo, sabe? Isso do ponto de vista de governança é horrível assim, entende?

  
  

### **00:48:09**

  

**Aurelio Saraiva:** Porque eu vou ter uma aplicação com dois a e no final eu não vou ter dono nenhum, né? Então a gente precisa pensar em como é que a gente estrutura isso, né? Eh, eh, pensando, olha que, OK, se amanhã eu tiver que dissolver a frente de a factor de backoffice para ela focar em outra coisa relacionado a IFOR, né? Eh, como que eu deixo a a os sistemas organizados, né, para que os times de plataformas, né, consigam absorver esse conceito, né, eh, dentro das suas estruturas, tá? Então assim, essa é minha maior eh preocupação aqui, tá? Em como é que a gente vai expandir isso aqui eh paraas demais eh para demais produtos, né? E começar a incrementar aquelas vezes mais fichas, né?

**Maria Moreira:** Eu conversei sobre isso até com o Ricardo, Taurel. Eu, na verdade, eu tive essa conversa em abril, foi quando ele veio com a proposta da Fofs, que é meio que a gente era uma mistura de tudo um pouco e nada ao mesmo tempo, né? Porque você tá numa perspectiva de componentização e etc.

  
  

### **00:49:16**

  

**Maria Moreira:** E você sair numa visão de silo para uma visão de valor é difícil para um para um modelo de negócio, porque tipo, ah, por exemplo, Trush, olha, valida-se um documento, é aquele documento e aí a factory faz a validação e a extração e a e a inserção da correção do do dado, por exemplo, em alguma aplicação. Até onde vai os crescimentos? até onde nasce até pegar aqui o exemplo do do Flávio no chat, né? Uma coisa é validar o documento de renda, outra coisa é validar, extrair, calcular e verificar se ele tá dentro da política. são componentes diferentes. E eu até eh o que ele me trouxe de resposta, que eu acho que fez bastante sentido, foi a gente tem que testar, ver se consegue fazer dentro de casa e depois que se preocupa em encaixar ou como vai evoluir a estrutura organizacional da Acreditas no sentido não só de gestão de operações, mas no sentido de gestão de de engenharias, etc. Tem mesma preocupação também sobre como ficam os próximos passos. Às vezes eu acho que pode ser um pouco cedo ainda para para se falar, porque a gente tem coisas ainda para avaliar, amadurecer e etc, mas eu gosto sempre da provocação quando o próprio Malvareu, enfim, do que que a gente fez consulta, por exemplo, na ZPI, tá?

  
  

### **00:50:31**

  

**Maria Moreira:** Mas faz pelo aplicação creditas para que qualquer outra pessoa também possa se plugar lá, né? Ou da Enfocar evolui o serviço, a aplicação da Infocar para que outros consumidores também possam se aplicar. pensa nos agentes de uma forma plataformizável, coisa que a gente não fez para o fim, que ficou muito plugado a a engenharia do produto. Mas como que você pensa nisso para que depois essa evolução seja mais fácil? Mas assim, na ver, vertente do que o do que o Ricardo traz muito. A gente tem três nuances ali de como vai se expandir. Pode ser que no futuro não exista a palavra factory, né? Porque não vai ser mais effect, vai ser operações é uma vertente, né? Gestão de portfólio é outra vertente, gestão de aquisição de cliente é outra vertente e meio que vai se misturar, né? Processo com tecnologias e e operações agênicas, digamos assim. Eh, mas eu acho que a provocação principal é que como a gente não consegue às vezes só evoluir com a gente se não corrigir o processo.

  
  

### **00:51:32**

  

**Maria Moreira:** Para mim, esse é o principal ponto de de dor assim de como que cresce. A gente poderia hoje estar em 90% de decisões automáticas, mas ia ter um uma perda muito grande, porque ia ficar num loop sem fim de pendências, por exemplo, pendências que o cara corrige, mas se eu usar um dado caixado, eu nunca vou conseguir evoluir, porque a gente pensou no modelo atual falando sobre autofim, especificamente num processo linear e feito para ser analisados por humanos, né, e não para várias conexões. Então eu acho que gera muito aprendizados e o legal de você ter alguém, um time desbravando esse aprendizado é como que vai retroalimentando. Eu gosto dessa discussão muito mais para gerar eh aprendizados e a gente conseguir pensar no futuro de modelo de trabalho, creditas, desenvolvimento de engenharia, produto e etc. E porque tem alguém encontrando esses detalhes pormenores do que falha, de níveis de falhas ou nível de acurácia ou de enfim, eh, como que é a não linearização do produto ou coisas de regras, se deveria vir A ou B antes. E até foi uma discussão que eu tive com o Mazuk, ah, putz, por que que a Factory tá fazendo os ajustes das pendências?

  
  

### **00:52:44**

  

**Maria Moreira:** Não é que a gente deveria fazer se for pensar que o o a regra natural é criar agentes, mas como que o agente vai performar melhor se o processo não tá bem desenhado, né? Então, a principal dificuldade é explicitar um processo para que ele faça sentido pro desenho do produto, para criar produtos que sejam coerentes à realidade do cliente ali no dia a dia. Acho que eu só filosofei junto com com o Thiago,

**Aurelio Saraiva:** Vou vou não, não,

**Maria Moreira:** mas

**Aurelio Saraiva:** tranquilo. Vou só vou só reagir rapidinho. Sal, Maria aí. Eh, eu concordo, tô 100% comparado com isso aí, tá? Eh, Maria, o meu ponto é assim, o momento que a gente, ou seja, a gente validou, a gente pretende começar a expandir, eu acho que aí a gente precisa eh dar um passinho atrás,

**Maria Moreira:** Sim.

**Aurelio Saraiva:** não todo, porque a gente tem muita coisa, mas assim, e tentar organizar algumas coisas no nos lugares certo, mesmo que vocês ainda sejam responsáveis por todo o contexto, eh, para fazer funcionar inteiro, sabe? Eu acho que a gente só precisa separar esses pontos, né?

  
  

### **00:53:40**

  

**Aurelio Saraiva:** Porque senão depois lá na frente eh quando a gente pensar a estrutura organizacional,

**Maria Moreira:** Sì.

**Aurelio Saraiva:** a gente não consegue pensar porque aí tá tá tudo amarrado, né? Então vai lá.

**Mateus Malvar:** Boa. Eh, eu acho que é um bom ponto que você trouxe com relação onde que a gente deve colocar, né, quem que vai ser os responsáveis, porque eh e não é só a parte de, sei lá, trash ou de infastado com a Bi hoje. E aí até tava falando com a Maria, com o Thiago, pô, talvez a gente devesse dar um passo atrás e não chamar de decisão ou algo assim, mas é mais uma experimentação e avaliação, sabe? Eh, e aí trazendo aqui, né, a gente saiu, né, de autim para agora tentar expandir, mas aí a gente tá dando um passo de expansão com relação a BIUS, mas ainda não de maturidade quanto talvez como que a gente vai organizar isso para acreditas como um decisor, mas sim para eh escalar aí os agentes e como que a gente vai segmentar, sabe? Eh, e aí o passo agora, o desafio técnico é tentar trazer os agentes de maneira eh agnóstica e aí ainda há um certo acoplamento com a viu que aí precisaria eh ver como que isso vai evoluir, né?

  
  

### **00:54:58**

  

**Mateus Malvar:** Se isso, por exemplo, pensando aí já pensando responsáveis, né? Eh, se isso ficaria dentro das bius ou se isso ficaria pra parte de thush, sabe? eh, que aí de fato tem um pouquinho de cada responsabilidade ali, né, nessa fase tanto da BIU, tanto quanto de Trush, quanto de 10 ali. Então, eh, precisa de um de uma certa maturidade ali para esses próximos passos. M.

**Flávio Costa Schechter:** por onde começar? Vocês falaram tanta coisa. Eu eu devia ter reagido alguns pontos da Lu antes da filosofia filosofada do Tiar. Alguns vou tentar ser super sucinto nos comentários. Eh, usando um exemplo aí de custo de birus, assim, fornecedores, não só custo, né? Falando próprio gestão, né? A gente faz a gestão do contrato, a gente tem um relacionamento com o birô e a gente acompanha o uso, né? Então, eu eu tenho esse ponto de atenção de como que e a AI Factoryversus o código versus o motor, sei lá, qualquer ponte possa eh conectar. Eh, eu eu eu acho que é um ponto que valeria a gente discutir governança, tal, eh centralizar isso no quem é o dono do contrato e e por aí vai, enfim.

  
  

### **00:56:19**

  

**Flávio Costa Schechter:** Eh, aí o ponto do Aurélio aí do até onde o motor vai e ali a AI Factoryvai ali adiante. Eu meio que concordo. Eh, eu concordo. O o o aqui aqui tem eu vou falar um pouco da frustração que eu tenho, porque a gente como empresa nunca investiu direito no motor, assim, literal. Tipo, em 12 anos, 14 anos de creditas foi começar a construir direito há 4, 5 anos atrás. 4 anos atrás, mas assim demorou para começar. e o time de motor mesmo no negócio e p\*\*\*, beleza, vamos trazer uma galera que manja, vamos começar a fazer mais regra, surgiu na metade do ano passado e a gente nunca poôde trazer o número de pessoas que a gente tinha desenhado para trazer, porque no muito muito rapidamente no meio do caminho a gente foi eh tolo. assim, eu sinto que eh poderia muito mais coisas estarem no motor, funcionando de maneira muito mais eh eh consolidada, como o mercado faz. Eh, e aí a gente de fato talvez acho que seria bom para todo mundo, acho que a Factory ia diminuir o scope e de fato atacar coisas que não seriam solucionáveis por uma regra mais determinística, mais simples de motor, sabe?

  
  

### **00:57:38**

  

**Flávio Costa Schechter:** Não sou eu que tô falando. Outro dia um fornecedor do que a gente tá mapeando aí, um deles fez esse comentário, falou: "Putz, vocês querem ver uma esteira ag cheia de agentes para CPF?" CPF geralmente é é simples. A gente os players resolvem tudo via motor. São as empresas que dão crédito PJ que estão trabalhando mais em agentes de A. Então, eh, eu tenho um pouco dessa frustração. Eu acho que, mas eu eu enxergo que no longo prazo pode ser, eu vejo como bom assim, eh, os as frentes se ajudarem eventualmente como que o motor pode gerar mais insumos para EI Factory, como que o motor pode entender como que a AI Factoryfunciona e e trabalhar, deixar as coisas prontas de um jeito que a AI Factoryse beneficie. como que a gente pode absorver coisas dentro do motor, tirar carga da E Factory ao longo do tempo, sabe? Eh, eh, eu, eu, eu gostaria de ver um cenário assim, eu acho interessante. E o último comentário, essa coisa aí, vou chendo uma olhada do que vocês falaram, eh, quem vira dono de quê, né?

  
  

### **00:58:41**

  

**Flávio Costa Schechter:** Aí eu não sei, mas eu já escutei eh, acho que no café da manhã lá que rola, no, eu escutei inclusive que para onde a I Factory vai depois. Aí, Maria, pode me ajudar a entender a impressão que eu fiquei é a Ifactory vem, constrói, é quase que um, eh, no bom sentido, tá? Um alienígena, colonizador, assim chega e depois vai para outro lugar. Eh, melhora um monte de coisa, mas depois vai para outro lugar. E depois quem é que toma conta, né? Eh, eh, eu tinha entendido isso, posso ter entendido errado, mas é na minha cabeça passa, cara. Eh, a gente aqui como motor, a gente não quer ser o time do crio também, né? entende que é uma área que gerencia eh dentro da área de negócios gerencia todas essas questões de até de alçadas e governança e tal. Será que não faria sentido centralizar eh num área robusta que que faça gestão disso pós criação? Eh, enfim, eu já pensei sobre isso, não sei se faz sentido.

  
  

### **00:59:42**

  

**Flávio Costa Schechter:** Esses são os meus comentários. 4 minutos.

**Thiago Goncalves:** Ah,

**Maria Moreira:** Só deixa só responder esse do Flávio super rapidinho.

**Thiago Goncalves:** não. F.

**Maria Moreira:** Eu acho que no começo a ideia da factor ela faz e depois vai para outro lugar e mudou totalmente porque uma coisa é a teoria, outra coisa é quando você vai pra prática. Acho que agora tá muito mais num faz e expande do que faz e movimenta, porque a gente viu que contextos e gera geração de conhecimento sobre a a tecnologia e etc. Muitas pessoas, até a gente tá desmistificando o próprio Sérgio que ah, vai lá e altera o prompt, cara. O agente é 20% prompt. É tipo, é muito mais outras coisas que se tem dentro dele, outros componentes, etc. como ele se pluga com a as MCP e e aí vai indo. Eh, e daí eu acho que mudou muito essa mentalidade. É tanto que o Ricardo vem muito provocando sobre a expansão e a gente já vem falando e aí como que vai ficar essas gestões, operações e tal.

  
  

### **01:00:43**

  

**Maria Moreira:** Sendo bem honesto, eu acho que às vezes a gente antecipa alguns temas que precisa esperar um pouquinho maturar para depois aterriçar. Não que eles não estejam acontecendo, porque o Ricardo já puxou várias agendas com a gente sobre isso, mas é o quão longe ou quão perto ainda estamos sobre bater martelos de coisas que ainda não estão claras, porque querendo ou não, a primeira factory que vai expandir é agora é essa. As outras estão 100% em uma bi, 100% em um em um tema. Então tá indo de alto fim e também pegando auto equity. Então a gente não teve esse espaço, tá? Seios. As seios começam em home equity em novembro. novembro para dezembro.

**Thiago Goncalves:** Ah, acho que só pegando esse gancho também aqui completamente Ana Maria, eh, obçou nesse nesse sentido, mas, por exemplo, pelo menos em CX Collection, lá a gente sabe que vai ser a nova operação. Então, lá estamos definindo que a nova operação de vendas e de cobrança e de atendimento vai ser a AI Factory.Então, a AI Factoryse transforma nessa nova operação.

  
  

### **01:01:53**

  

**Thiago Goncalves:** Tanto que lá as factors tem as pessoas da operação dentro da própria AI Factorytambém pegando como exemplo. Ah, isso vai acontecer aqui em a Factory Software, eh, A Factory Backoffice, a gente não sabe. Acho que é meio cedo pra gente afirmar eh muita coisa do que vai acontecer a União e afins. Então são coisas que a gente, como a Maria disse, a gente precisa amadurecer um pouco mais para entender qual que é visão de futuro ou para onde que as coisas vão, sabe? Eh, mas só não sendo filosófico aqui, que já gastei minha cota, eh, eu acho que o ponto da é um ponto bom que eu acho que a gente precisa discutir junto com o Malvar, junto com a Maria também, junto com o time que é, tá beleza, onde as peças se encaixam ou se faz sentido isso ou não, ou se é um caminho diferente aqui. Eh, e eu acho que e eu acho que minha visão sobre a AI Factoryde de backf, eu não sei se vai ter uma linha muito clara entre isso daqui é só trust, isso daqui é motor, crio e afin como o horário diz do do ponto do problema que a gente quer resolver, eu acho que a gente tem que olhar ponta a ponta do que a gente precisa fazer para conseguir resolver aquele problema, independente de quais são as caixinhas que que vão estar por baixo disso,

  
  

### **01:03:17**

  

**Thiago Goncalves:** né? E aí depois a gente encaixa isso dentro da arquitetura, infraestrutura como um todo. Mas acho que não vai ser restrito a um a um time ou outro, né? No final vão ter várias coisas que vão estar sendo resolvidas ali.

**Ana Lucia:** Boa. Eh, vou só tentar amarrar. E aí eu sabia que eu tava sendo otimista com a agenda, mas em termos de tempo pra gente passar pelas coisas, eu acho que tem uma coisa que é um pouco de ordem mais prática, que era a segunda parte, que é um pouco eh sobre o uso do cri algumas problemáticas que o pessoal pegou que pode estar no crio ou pode estar até do nosso lado ali na decisão en alguma coisa de cash, tudo que eu acho que vale uma agenda focada nisso pra gente falar mais desse dessa operação do dia. dia a dia e entender quais são os melhores caminhos, sabendo que a factory nesse momento é uma frente que tem uma vida própria, mas que lá na frente a gente precisa casar. Então, minha sugestão é a próxima agenda a gente focar nisso especificamente.

  
  

### **01:04:19**

  

**Ana Lucia:** E aí, como é que essas coisas todas vão se juntando? Eu acho que a gente precisa aterrizar mais um pouco nesse tema, eh, e se ajudar a pensar com clareza nesse médio e longo prazo para que a factory tenha a autonomia e a velocidade que ela precisa agora, mas que lá na frente a gente não fique se debatendo sobre o que que a gente vai fazer com isso também, né? Mas talvez nesse momento a gente ainda não tenha todas as respostas. É a primeira agenda para mim. Eu tô entendendo, por exemplo, aqui, acho que tem que sentar, pensar um pouquinho, mas minha sugestão de próxima agenda é essa, um pouco mais tática, operacional mesmo, para falar especificamente das questões ali do crio e como é que a gente se ajuda. Minha maior preocupação nesse momento é a gente só evitar desperdício de dinheiro, só custo, como é que mesmo as coisas acontecendo ali por fora e etc, a gente consegue reaproveitar isso e não gastar adicionalmente, beleza? Vou criar um grupinho nosso aí depois, Maria, se você puder mandar o material lá pro pessoal ler.

**Thiago Goncalves:** Так.

**Maria Moreira:** Manda, eu tenho outros mais extensos também, tipo que pode receber.

**Ana Lucia:** Eh, e aí depois a gente combina uma frequência pra gente se falando, só pra gente ir se mantendo alinhado também.

**Maria Moreira:** Obrigada,

**Ana Lucia:** Obrigada, viu, gente? Beijo. Tchau. Tchau.

**Flávio Costa Schechter:** Excelente iniciativa.

**Aurelio Saraiva:** Falou, gente. Tchau. Tá.

**Thiago Goncalves:** Valeu, valeu.

  
  

### **A transcrição foi encerrada após 01:06:00**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr