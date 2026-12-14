# **ð Observações**  

 ago. 21, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MjFUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19qCvbe1nBhWaalYzATpU9lWBoliE0Vqz-g6SrDvYwI0/edit?usp=drive_web&tab=t.ghbwn32jyq9m) 

  
  

### **Resumo**

Reunião de alinhamento técnico cobriu revisões de código, padronização de agentes de IA e tendências de mercado.  
  
**Fluxo de Código e Observabilidade**  
Discussões focaram no PR 3022 e na necessidade de resolver comentários de IA antes dos commits. Atualizações de observabilidade incluíram 3 PRs sobre Sigma e Data Dog.  
  
**Padronização de Agentes e Documentação**  
O time decidiu centralizar a padronização de agentes de IA para evitar redundâncias e definiu o Confluence como base canônica para documentações. Decisões de arquitetura devem permanecer nos repositórios.  
  
**Tendências de Mercado e IA**  
Análise sobre o impacto da IA na produtividade mostrou maior eficiência em pesquisas, apesar do tempo extra em revisões. Discussões abordaram relatórios financeiros da Alibaba e movimentos estratégicos como a aquisição da OpenRouter.

  
  

### **Próximas etapas**

  - \[Luiz Morais\] Finalizar tela erro: Finalizar a tela de erro específica para o tempo de 45 segundos e realizar a validação em produção.
  - \[Thiago Lobo da Silva\] Revisar PRs: Reservar tempo para revisar os pull requests do dia.
  - \[The group\] Desenvolver Smart OCR: Continuar desenvolvendo o contrato do Smart OCR até receber instrução contrária.
  - \[The group\] Compartilhar documentações: Encaminhar as documentações atualizadas sempre que houver perguntas de funcionamento ou integração.
  - \[Gustavo Akira Uekita\] Enviar link: Compartilhar o link de acesso ao repositório de artigos técnicos do Google Research com a equipe.

  
  

### **Detalhes**

  - **Revisão de Código e Ferramentas de IA**: Gustavo Akira Uekita e Thiago Lobo da Silva discutiram o andamento de revisões de código, com foco no PR 3022. Gustavo destacou a necessidade de Thiago finalizar e resolver os comentários da ferramenta de IA antes de realizar o commit para garantir que o modelo mantenha o contexto correto, evitando retrabalho nas verificações.
  - **Discussões Casuais**: Os participantes conversaram brevemente sobre eventos esportivos, incluindo os resultados recentes dos times Corinthians, Santos e Botafogo, além de uma breve análise sobre uma partida entre as seleções da Argentina e da Espanha.
  - **Slack Code e Ambientes de Desenvolvimento**: O grupo debateu a introdução do recurso de codificação no Slack e a preferência por ambientes de desenvolvimento integrados. Luiz Morais e Gustavo Akira Uekita discutiram a conveniência do VS Code e a possibilidade de centralização de conectores (MCPs) para evitar a fragmentação de ferramentas.
  - **Atualização de Observabilidade - Luiz Morais**: Luiz Morais relatou a submissão de três PRs focados em observabilidade, cobrindo eventos do Sigma e Data Dog, além de ajustes nos dashboard de ingestão de documentos. Luiz também mencionou uma reunião com Érica para revisão de layouts, onde foi solicitada a criação de uma tela específica para mensagens de erro quando processos de ingestão excedem o limite de 45 segundos.
  - **Atualização de Integrações e Políticas - Gustavo Akira Uekita**: Gustavo Akira Uekita informou que está aguardando as credenciais da SDK da Unico. Em relação à parte de políticas, Gustavo mencionou discussões com o time de fraude sobre a cobertura contratual do Smart OCR e a necessidade de continuar o desenvolvimento enquanto a situação contratual é resolvida pela TransUnion.
  - **Status do PR 3022 e Planejamento - Thiago Lobo da Silva**: Thiago Lobo da Silva atualizou a equipe sobre o progresso do PR 3022, relacionado à ingestão e concorrência de polling, afirmando que o código foi organizado para facilitar a revisão. Thiago planeja iniciar os trabalhos no PR 3038, que visa tornar as ações atômicas.
  - **Padronização de Agentes de IA**: O time identificou uma fragmentação no uso de agentes de IA, com cada integrante utilizando configurações próprias. Houve consenso sobre a necessidade de criar um repositório compartilhado ou padronizar as habilidades (skills) dos agentes, evitando que cada um desenvolva soluções redundantes para os mesmos problemas.
  - **Refinamento de Agentes e Over-engineering**: Os participantes discutiram os desafios de utilizar IA em revisões de código, apontando que, sem o ajuste fino dos prompts do sistema, as ferramentas tendem a gerar respostas prolixas que exigem correções manuais. Foi mencionado o uso de recomendações da Antropic para estabelecer padrões de workflow.
  - **Gestão de Conhecimento e Documentação**: A equipe concluiu que o Confluence deve ser a base de conhecimento canônica para documentações explicativas, enquanto as decisões de arquitetura (ADRs) devem permanecer nos repositórios. O grupo reconheceu que, embora a documentação dentro dos repositórios seja necessária, ela frequentemente se torna desatualizada ou negligenciada.
  - **Impacto da IA na Produtividade**: O grupo analisou que, embora a IA tenha acelerado pesquisas em três a cinco vezes, o tempo gasto em revisões e comentários aumentou devido à necessidade de refinamento. Eles observaram que a taxa de alucinação dos modelos diminuiu significativamente, tornando-os mais confiáveis do que versões anteriores como o GPT-4.
  - **Tendências de Mercado: Alibaba e Rillet**: Gustavo Akira Uekita comentou sobre o relatório financeiro da Alibaba, que apresentou um crescimento de 45% na receita vindo de IA, mas com uma queda de 75% no lucro devido aos custos operacionais. Também mencionaram a Rillet, uma empresa de ERP nativa em IA, destacando seu crescimento rápido com avaliações de mercado de 1 bilhão de dólares atingidas em rodadas de investimento.
  - **Estratégias de Mercado e Infraestrutura**: A conversa abordou a aquisição da OpenRouter pela Stripe, interpretada como uma aposta estratégica em roteamento e monetização de modelos de IA. O grupo especulou que o futuro das plataformas em nuvem, como AWS e Google Cloud, será focado em facilitar fluxos de trabalho de agentes com interfaces simplificadas.
  - **Fontes de Pesquisa e Desenvolvimento Profissional**: Para manter a atualização técnica, o grupo mencionou o acompanhamento de artigos via Google Research e a curadoria de redes sociais para filtrar conteúdo técnico relevante. O encontro foi encerrado com a concordância de compartilhar links de papers interessantes nos canais de comunicação da equipe.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=QGlu7Ros0zV8xvxtF2NHDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 21, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:01**

  

**Gustavo Akira Uekita:** Bom dia, Thiago.

**Thiago Lobo da Silva:** Bom dia, mano.

**Gustavo Akira Uekita:** Beleza.

**Thiago Lobo da Silva:** Beleza,

**Gustavo Akira Uekita:** Eu tava revisando seu PR agora, na verdade, a manhã inteira seu PR analisando algum.

**Thiago Lobo da Silva:** boa.

**Gustavo Akira Uekita:** Hoje em dia eu tô analisando, eu tô analisando análise do CL

**Thiago Lobo da Silva:** Uhum.

**Gustavo Akira Uekita:** e eu tô dando, o bom é que dá para dar contexto antes, etc. Ele já eliminou alguns finds que não fazem sentido. Aí eu tô só finalizando a var minha varredura em cima dos finding

**Thiago Lobo da Silva:** Boa. Não fechou.

**Gustavo Akira Uekita:** deles.

**Thiago Lobo da Silva:** É chatinho mesmo. Eu abri um outro que é o 3022 porque tava muito,

**Gustavo Akira Uekita:** Ah, não,

**Thiago Lobo da Silva:** tava muito,

**Gustavo Akira Uekita:** é esse mesmo que eu tô vendo.

**Thiago Lobo da Silva:** tá? Abri um outro pé e tá muito sujo o outro. Aí,

**Gustavo Akira Uekita:** Uhum.

**Thiago Lobo da Silva:** esse tá mais fácil de ler.

**Gustavo Akira Uekita:** Sim.

  
  

### **00:00:54**

  

**Thiago Lobo da Silva:** Boa.

**Gustavo Akira Uekita:** Eu vi algumas preocupações do Kai em relação a ingestões com mais de uma captura, mas isso eu já isso não existe,

**Thiago Lobo da Silva:** Да.

**Gustavo Akira Uekita:** então tá tudo bem. Então tá certíssimo ois.

**Thiago Lobo da Silva:** Boa.

**Gustavo Akira Uekita:** Ã, só uma só só uma dica, tá? Quando tiver um Kiai que eh como você faz normalmente para dar um done no KI, numa num finding do Kualmente.

**Thiago Lobo da Silva:** Ah, geralmente don.

**Gustavo Akira Uekita:** Uhum. Tipo, como você dá o resolve,

**Thiago Lobo da Silva:** Ah,

**Gustavo Akira Uekita:** como se fala?

**Thiago Lobo da Silva:** eu respondo e marco resolve.

**Gustavo Akira Uekita:** Uhum. Antes do commit ou depois do commit?

**Thiago Lobo da Silva:** depois o comit porque chama de novo,

**Gustavo Akira Uekita:** Eh, o funcion o o funcionamento do KI é o seguinte,

**Thiago Lobo da Silva:** né?

**Gustavo Akira Uekita:** na verdade, cara, quando você tem um finding do Ki, ã, o ideal é fazer o a resposta e finalizar antes, se você não for executar o que exatamente tá naquela

**Thiago Lobo da Silva:** Ah, entendi, entendi.

**Gustavo Akira Uekita:** trade.

  
  

### **00:02:02**

  

**Thiago Lobo da Silva:** Senão ele puxa, eu notei, mas que ele puxa de novo, você tem que fazer um commit

**Gustavo Akira Uekita:** Exato.

**Thiago Lobo da Silva:** depois.

**Gustavo Akira Uekita:** O que que acontece? Ele dá de miss naquela naquele comentário quando você dá done antes do outro comit, senão ele vai rodar sem ter aquele contexto.

**Thiago Lobo da Silva:** Faz

**Gustavo Akira Uekita:** Aí eu foi uma dica até que peguei com Evandro,

**Thiago Lobo da Silva:** sentido.

**Gustavo Akira Uekita:** Camargo, eu acho, Evandro Camargo, que é o cara de que fica lá responsável pela parte do Claud, etc.

**Thiago Lobo da Silva:** Uhum. Não

**Gustavo Akira Uekita:** Aí eu peguei,

**Thiago Lobo da Silva:** irado.

**Gustavo Akira Uekita:** na verdade o Kiai antes de ser esse símbolo e

**Thiago Lobo da Silva:** Miséria.

**Gustavo Akira Uekita:** etc. Eu eu peguei o Kai primeira versão petinha assim,

**Thiago Lobo da Silva:** Ah,

**Gustavo Akira Uekita:** tipo, esse não tava funcionando antes, agora tá funcionando.

**Thiago Lobo da Silva:** boa.

**Gustavo Akira Uekita:** M. É aí, cara. Contar o dia

**Thiago Lobo da Silva:** Seestou,

**Gustavo Akira Uekita:** cestou.

  
  

### **00:03:04**

  

**Thiago Lobo da Silva:** né? Acho que eu a passei o negócio ontem. Deixa eu te passar aqui, mano, que a gente conversou aí agora foi.

**Gustavo Akira Uekita:** Ah, sim.

**Thiago Lobo da Silva:** Lembrei aqui. Eh,

**Gustavo Akira Uekita:** Você

**Thiago Lobo da Silva:** estou, cara. Fi assisti o futebolzinho ontem.

**Gustavo Akira Uekita:** estou

**Thiago Lobo da Silva:** Corinthians passou na bacia das almas, né?

**Gustavo Akira Uekita:** graças ao meu bom Deus.

**Thiago Lobo da Silva:** Boa.

**Gustavo Akira Uekita:** Meu Deus do céu.

**Thiago Lobo da Silva:** Mas eu subia que passar,

**Gustavo Akira Uekita:** Não sabia que ia passar o problema que não precisava ser tão difícil.

**Thiago Lobo da Silva:** cara. Eu eu tava apostando que ia passar no nos pênaltis.

**Gustavo Akira Uekita:** Eh, eu eu eu achei que ia ser 1 a 0 mesmo, mas eu achei que seria 1 a0,

**Thiago Lobo da Silva:** Eu achei,

**Gustavo Akira Uekita:** sabe aquele gol chorado?

**Thiago Lobo da Silva:** é, sei. Achei, eu acho, tava pensando que ia ser um a um, mano, e passava aí.

  
  

### **00:03:54**

  

**Gustavo Akira Uekita:** Hum.

**Thiago Lobo da Silva:** O, a sorte foi que o copete lá errou aquele aquele gol, mano.

**Gustavo Akira Uekita:** Na hora que tá que eu falei assim:"Nossa senhora, fodeu".

**Thiago Lobo da Silva:** É, então quando ele errou,

**Gustavo Akira Uekita:** E não é ganhamos.

**Thiago Lobo da Silva:** aquele gol, eu falei, Corinthians ganhou.

**Gustavo Akira Uekita:** Faz assim,

**Thiago Lobo da Silva:** Futebol.

**Gustavo Akira Uekita:** não.

**Thiago Lobo da Silva:** Futebol não tem segredo, cara. Quando o cara errou, aquele gol ali.

**Gustavo Akira Uekita:** Ganhamos.

**Thiago Lobo da Silva:** É. É, não, nada faria não se classificar. Aí teve teve o Vasco que ganhou ganhou de muito ontem, 4 a 1,

**Gustavo Akira Uekita:** Ah,

**Thiago Lobo da Silva:** né?

**Gustavo Akira Uekita:** mas é que o time da Olimpenc é um time muito f Nossa

**Thiago Lobo da Silva:** Muito fraco, né? Santos.

**Gustavo Akira Uekita:** Senhora.

**Thiago Lobo da Silva:** Nossa, o Santos é um jogo horrível com

**Gustavo Akira Uekita:** Com macarar.

**Thiago Lobo da Silva:** bacar.

**Gustavo Akira Uekita:** Nossa, que jogo foi 0 a 0,

  
  

### **00:04:38**

  

**Thiago Lobo da Silva:** Nossa.

**Gustavo Akira Uekita:** feio.

**Thiago Lobo da Silva:** Ah, Santos tava sem seis titulares, né?

**Gustavo Akira Uekita:** Ah, sim.

**Thiago Lobo da Silva:** que não viajou.

**Gustavo Akira Uekita:** MTS até pelo

**Thiago Lobo da Silva:** Mas nossa, jogo muito feio, velho. Muito feio.

**Gustavo Akira Uekita:** e o C, o Botafogo ganhou do Cenciano de 1 a 0, mas não faz diferença nenhuma.

**Thiago Lobo da Silva:** Nossa, tomou um pau,

**Gustavo Akira Uekita:** Nossa senhora.

**Thiago Lobo da Silva:** né?

**Gustavo Akira Uekita:** O Cenciano deu 6 a 1 lá na lá no que se era da onde?

**Thiago Lobo da Silva:** Peru.

**Gustavo Akira Uekita:** Eu não sei da cência no Mas lá no Peru

**Thiago Lobo da Silva:** É do Peru.

**Gustavo Akira Uekita:** eles meteram 6 a 1 lá no Botafogo. Eu falei:"Nossa, gente, que

**Thiago Lobo da Silva:** Não, doideira. Curiosidade, mano.

**Gustavo Akira Uekita:** isso?

**Thiago Lobo da Silva:** O Santos em 2003 perdeu a semifinal da da Copa Sul Sul-Americana pro Cienciano.

**Gustavo Akira Uekita:** Caraca\!

**Thiago Lobo da Silva:** Foi 1 a 1 e 2 a 1. E aí o Cienciano jogou a final com o Riverplate, se eu não me engano, e ganhou.

  
  

### **00:05:36**

  

**Gustavo Akira Uekita:** c\*\*\*\*\*\*, ciência, eu pensando que ciência tinha sido fundado mês passado.

**Thiago Lobo da Silva:** Pois é, mano. Eu fiquei surpreso.

**Gustavo Akira Uekita:** Ó, band.

**Luiz Morais:** Bom dia, pessoal.

**Thiago Lobo da Silva:** Buenos dias. Yeah.

**Luiz Morais:** cara que tem de futebol.

**Thiago Lobo da Silva:** T para quem, Luiz?

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** Yeah.

**Luiz Morais:** torço pro Flamengo, mas se perguntar quais são os craques,

**Thiago Lobo da Silva:** É verdade.

**Luiz Morais:** eu não sei nem que você não acompanha no ultimamente, não ter

**Thiago Lobo da Silva:** Na Flamengo tá fase boa.

**Luiz Morais:** acompanhado.

**Thiago Lobo da Silva:** Via tá acompanhando.

**Gustavo Akira Uekita:** É, é a fase mais tranquila que eu já vi do Flamengo, sendo bem sincero nos anos de vida.

**Thiago Lobo da Silva:** Verdade.

**Luiz Morais:** é um torcedor muito acompanha só que tem

**Thiago Lobo da Silva:** Ah, tá certo também. É isso aí.

**Gustavo Akira Uekita:** Ah, é.

**Luiz Morais:** jogo bom final ultimamente eu tenho assistido só finais deatado qualquer um que tiver aí for jogo bom eu assisto,

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** senão eu até

**Gustavo Akira Uekita:** mas é que tem umas final de campeonato que é feio,

  
  

### **00:06:47**

  

**Luiz Morais:** desligo.

**Gustavo Akira Uekita:** né? Putz, grila. Mas assim, mas assim, tipo, tá certo, né, pô? O time dele tá chegando em final ou tá errado assistir assim, né?

**Luiz Morais:** falar que é feio aquele Argentina,

**Thiago Lobo da Silva:** Да.

**Luiz Morais:** acho que Argentina e França, foi aquele jogo Argentina Espanha.

**Gustavo Akira Uekita:** Ah, não. Argentina, Espanha. Argentina, Espanha. Foi

**Luiz Morais:** Jogo feio, mano. Horrível de assistir.

**Gustavo Akira Uekita:** fei.

**Luiz Morais:** No finalzinho foi que melhorou um pouquinho, mas era pessoal tudo travado, lá parado. Acho que os times se fecham

**Gustavo Akira Uekita:** É que a Espanha não conseguia passar e a Argentina tava no modo defesa suprema,

**Luiz Morais:** muito.

**Gustavo Akira Uekita:** né? 11 na linha do gol.

**Luiz Morais:** É bem essa jogada del Quem ganhou mesmo, cara? Até eu esqueci.

**Gustavo Akira Uekita:** É Espanha.

**Luiz Morais:** Espanha. Ah, foi mesmo. Espanha. Ah, eu não lembro até tanta teoria da conspiração que é aquele cara craque da Espanha.

  
  

### **00:07:40**

  

**Thiago Lobo da Silva:** Amin, né?

**Luiz Morais:** Eh, quando ele era, quando ele era criança, teve uma uma coisa da UNICEF que levaram um monte de criança para

**Gustavo Akira Uekita:** No.

**Thiago Lobo da Silva:** 19.

**Luiz Morais:** eh esqueci lá, era alguma coisa de de coisa. O mestre dando banho n um monte de criança. Aí tiraram uma foto, mestre dando banho nele. Era cada teoria da conspiração, tá vendo? Tava tudo marcado. O cara tem 19 anos no dia 19, camisa 19.

**Gustavo Akira Uekita:** Uhum.

**Thiago Lobo da Silva:** Coincências do universo, né?

**Luiz Morais:** Cara, fica procurando um monte de

**Gustavo Akira Uekita:** Vocês viram o Slack Code?

**Luiz Morais:** detalhezinho.

**Gustavo Akira Uekita:** Ã, basicamente o Slack agora colocou code engla,

**Thiago Lobo da Silva:** Não.

**Gustavo Akira Uekita:** então você pode chamar o COD, etc, para fazer o fluxo dentro do Slack, sem precisar de uma IDE na teoria. Então é uma coisa interessante,

**Thiago Lobo da Silva:** Que queira?

**Luiz Morais:** É, não sei,

**Gustavo Akira Uekita:** mas ao mesmo tempo,

**Luiz Morais:** não sei se muito não,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** porque tanto os caras tão pensando muito em ar, é muita coisa pra gente se dividir.

  
  

### **00:08:45**

  

**Gustavo Akira Uekita:** Ah, não. Да, vamos.

**Luiz Morais:** Agora se algo como tipo o cursor ele colocasse, por exemplo, rodar, é porque o cursor é cursor, não junta com cloud, por exemplo, o cloud, o cloud mesmo, ele facilitarse C'est conectores, a ideia deles ficasse tipo VS Code aqui, porque aí eu ainda uso VS Code, cara. Não é possível.

**Gustavo Akira Uekita:** Ah, eh, tiver coisa é bom, né?

**Luiz Morais:** É, se eu inventasse uma idee,

**Gustavo Akira Uekita:** Eh,

**Thiago Lobo da Silva:** Eu

**Gustavo Akira Uekita:** eh,

**Luiz Morais:** que já tivesse os MCPs, os conectores, tudo para você fazer tudo no canto só, aí ia ganhar,

**Gustavo Akira Uekita:** é,

**Luiz Morais:** viu?

**Gustavo Akira Uekita:** é que o o VS Code é leve, né? Ele tem muita coisa que você adiciona plugin na mão, etc.,

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** mas o próprio VS Code em si é lep, útil. Eh, não tem muito o que fazer pirula também, né? Não tem muita configuração difícil para fazer. Então ele ele tirei o antigo Sublime, só que eu acho ainda melhor que Sublime,

**Luiz Morais:** Microsoft tinha errado no Visual Studio e aí acertou no que eu

  
  

### **00:09:49**

  

**Gustavo Akira Uekita:** mas certo encher.

**Luiz Morais:** vi Visual Studio era pesado. Agora usei o Res para fazer aplicativo Zammering e algumas aplicações desktop lá para expedição da Chark, mas bicho era pesada demais. Você é doido. Passava ainda mais quando tinha o HD, não tinha surgido o SSD ainda. Era bem uma hora baixando, bicho. 1 giga, quase nós vi Gigab. Bora para ver aí, pessoal.

**Gustavo Akira Uekita:** Bora

**Luiz Morais:** Ordem. Deixa dar essa ordem doido. Ah, eu tirar nada. Mandei o último PRG ontem. Eh, tinha um PR de observabilidade na fila, mandei também que era dos eventos eventos do Sigma e Data Dog Run. Aí criei outro PR de migrando para observabilidade Aacud e todos os dashboardes que envolvia ingestão de documentos. é para facilitar a atualização. E também mandei um terceiro PR para eh logs, algumas coisas que tava diferente do dos outros para alinhar e melhorar essa instrumentalização de logs.

**Gustavo Akira Uekita:** Mhm.

**Luiz Morais:** Então, foram três PR de observabilidade, todos meados já, a Deus. Eh, depois eu descobri em fazendo mais testes aqui, reteste que tinha uma diferença nos outros SDC na questão de inspiração e retentativas.

  
  

### **00:11:47**

  

**Luiz Morais:** Ele tinha alguma diferença? Eu já abri SPR e já mandei também. Foi feito para ajustar isso daí. Esse daqui é do outro dia,

**Gustavo Akira Uekita:** M.

**Luiz Morais:** eh, É, à tarde fiz uma call com Érica, onde a gente repassou todas as telas,

**Gustavo Akira Uekita:** Угуm.

**Luiz Morais:** todos os layouts e tudo. Ela pediu para criar uma tela nova de um erro, uma mensagem de erro específica sobre aqueles 45 segundos quando ultrapassa, ele dá um erro. não tava no protótipo porque acho que eles essa informação veio depois do protótipo. Ela achei interessante colocar isso porque senão o usuário poderia ter dificuldade até ficar tentando alinhar mais, achar que era a questão de resolução e acabar gastando mais tempo. E falando nisso, acho que vale um pós dele no final, eh, pra gente ver se vai ser questão do tempo que você aumentar um pouquinho, etc. Eh, então eu estou já no final aqui. São seis itens, seis ajustes entre ajustes de coisas mais pequenas, como aumentar um texto para colocar golf BR que não tinha, etc. Seis no total maior é dessa tela, só falta o dessa tela. Então, os outros já estão OK. eh terminar essa tela de mand para ver a questão da validação em produção.

  
  

### **00:13:08**

  

**Luiz Morais:** Eu tinha planejado fazer ontem, mas achei interessante já fazer isso daqui antes de subir paraa produção e até evita eh alguém topar com isso e também não abrir a trad porque senão a gente acabar discutindo coisas que já foram estúpidas com Érica. Terminar aqui aí. Em resumo, é isso. Sem impedimentos só para tá pontinho no

**Gustavo Akira Uekita:** Boa.

**Luiz Morais:** pós-querda.

**Gustavo Akira Uekita:** Da minha parte, eu ainda tô esperando a questão da SD da Único, ou seja, estou esperando as credenciais. da parte de políticas ainda estão esperando a Ah,

**Luiz Morais:** Pô, na carta é bem legal que a gente mesmo cria, né, as credenciais.

**Gustavo Akira Uekita:** é esse é verdade. É da CAF é muito melhor. Eh, da parte da política a gente tá ainda esperando pessoal da Transúionor resolver a parte do drive da parte de OCR. Ontem a gente tava fazendo uma discussão junto com o time de fraude sobre contrato do Smart OCR. Aparentemente eles estão não estava no contrato Smart CR, então a gente tá conversando com ele sobre como vai funcionar, se a gente continua desenvolvendo ou não, mas vamos continuar desenvolvendo, tá? Nessa parte até eles falarem que para ou não, tá bom?

  
  

### **00:14:27**

  

**Gustavo Akira Uekita:** Que tecnicamente isso é mais uma questão contratual que pode ser um impeditivo, tá? Em relação a outras coisas que eu fiz ontem, foi a parte de revisões, que é uma parte que eu tô tentando liberar agora, já que uma das partes dos meus das meus afazeres tá bloqueado e também estou respondendo pessoas no direct, em algumas trads. totalizando a nossa documentação também para ficar mais fácil de vocês mandarem as documentações em que

**Thiago Lobo da Silva:** Yeah.

**Gustavo Akira Uekita:** relação são a perguntas, etc. Faz umas duas documentações ontem e minha recomendação é se tiver alguma pergunta de funcionamento, integração, vocês mandarem as documentações pro pessoal dar uma olhada também. Isso ajuda nós a manter as documentações atualizadas e também a fazer a manutenção dos

**Luiz Morais:** О.

**Gustavo Akira Uekita:** nossos sistemas a partir da documentação. Boa da minha parte.

**Thiago Lobo da Silva:** Boa.

**Luiz Morais:** บ

**Thiago Lobo da Silva:** Ontem passi grande parte do dia na situação da 302, né? Acho que é a parte das mais complexas aí, tanto de tanto de da ingestão quanto do do concorrência do polling. Acho que a gente chegou numa solução bacana lá e abriu outro pé, inclusive, acho que mesmo nome, né?

  
  

### **00:15:56**

  

**Thiago Lobo da Silva:** 3022, mas abriu. Tá muito sujo aquilo lá. Acho que agora dá mais fácil até para revisar. E o do DTO segue depois

**Luiz Morais:** Nem é sujo.

**Thiago Lobo da Silva:** desse.

**Luiz Morais:** É porque ali é um ponto que todo mundo tá com medo,

**Thiago Lobo da Silva:** Ah, é aqui o

**Luiz Morais:** né?

**Gustavo Akira Uekita:** da verdade, né? Se eu for pensar,

**Thiago Lobo da Silva:** 35.

**Gustavo Akira Uekita:** é, é, é um pouquinho sujo, mas a maior parte é pela superfície de contato,

**Luiz Morais:** A parte é crítica.

**Gustavo Akira Uekita:** né? É muito contato em um PR só pra gente ficar analisando de uma vez, né?

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** crítico assim é bem legal você ter dividido, porque nossa senhora, é muita parte crítica, pouco para uma visão humana de mais de 20 arquivos. É bem complicadinho mesmo.

**Thiago Lobo da Silva:** Exatamente. Ã, e aí dot tá lá já. Acho que essa parte é mais tranquila, né? Mas ele tá sempre atualizando ali o 302. E aí já começa a dar olhadando nos outros ali que tá em progress, principalmente na 30 38, que é tornar asções atômicas ali e tudo mais.

  
  

### **00:16:56**

  

**Thiago Lobo da Silva:** Ã, no mais, ã, sem impedimentos, acho que só, né, essas últimas questões aí e vou reservar um tempo também para dar uma olhada nos reviews de hoje, sem dúvida alguma.

**Luiz Morais:** Boa. Eu li lá que você tá com dois PRs. Um, aparentemente já tá tudo resolvido. Já passei aqui o Claudinho, agora vou ver o diagnóstico dele e fazer o meu review também. Ele foi ele.

**Thiago Lobo da Silva:** Fechou, fechou.

**Gustavo Akira Uekita:** Eh,

**Thiago Lobo da Silva:** Valeu.

**Gustavo Akira Uekita:** eu também tô fazendo review lá do 302 da parte de polling, né, que a parte save polling e Mas um monte de coisa também,

**Thiago Lobo da Silva:** Uhum.

**Gustavo Akira Uekita:** mas assim é bom per assim que e a gente consegue fazer um diagnóstico bem fácil da solução inteira, mas alguns findings são bem estranhos do cloud, então eu tô fazendo uma limpa nos finds porque também se a Yeah.

**Thiago Lobo da Silva:** B.

**Gustavo Akira Uekita:** Colocar todos os finds que o Claud coloca. É um overir bem grande. Às

**Luiz Morais:** É, cara,

**Gustavo Akira Uekita:** vezes

**Luiz Morais:** eu faço toda vez eu mato mais da metade dos paes do Cláudio por engineer e cosmetics.

  
  

### **00:18:14**

  

**Luiz Morais:** Ele normalmente faz uns cinco a sete.

**Gustavo Akira Uekita:** eu tô

**Luiz Morais:** Aí eu mato normalmente uns três ou

**Gustavo Akira Uekita:** e eu tô na média também de matar uns três ou quatro findings por PR,

**Luiz Morais:** quatro.

**Gustavo Akira Uekita:** porque cara é muito overendir. Tem umas coisas que você fala, gente, mas isso aqui não vale nem a pipe que vai rodar. Tem coisa que a pipe a pipe não,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** eh, não paga nem a

**Luiz Morais:** é, não,

**Gustavo Akira Uekita:** pipe.

**Luiz Morais:** não tá se pagando agora, eu acho, mas tá valendo o a evolução, que acho que tudo não tem para correr muita coisa para automatizar.

**Gustavo Akira Uekita:** Ah, sim. É, é igual a parte de responder comentários. Eu tô fazendo uma meio que um agente só para fazer isso, porque eu tô percebendo que muit das vezes o Cloud tá mandando umas respostas bem,

**Luiz Morais:** É bem.

**Gustavo Akira Uekita:** como se fala, estranhas, por se assim dizer, né? Para ser um

**Luiz Morais:** Então é isso que eu e cara a gente precisa conversar para aumentar

**Gustavo Akira Uekita:** PR.

**Luiz Morais:** essas essas ferramentas de a gente tá meio que a gente tá parando de usar as compartilhadas, cada um criando e voltando aos e voltando a usar muito

  
  

### **00:19:25**

  

**Gustavo Akira Uekita:** tá só criando. Isso é verdade.

**Luiz Morais:** chat.

**Gustavo Akira Uekita:** É, é que é uma questão tipo assim, é incomoda, a gente faz, só que a gente esquece, não tem tempo de compartilhar às vezes.

**Luiz Morais:** Deixar para depois. Vamos deixar para depois. Vamos,

**Gustavo Akira Uekita:** Vamos deixar para depois.

**Luiz Morais:** vamos resolver logo aqui a demanda para não atrasar aqui.

**Gustavo Akira Uekita:** Vamos deixando, vamos deixando, deixando, deixando, deixando, deixando. Aí, mas lá a gente viu, eu tô com 17 agentes diferente, com três diferente do Luiz também, que tem outros 17 agentes. O Thiago também deve ter uns 17 agentes ali, tipo, todo mundo separado e fazendo do jeito que deu para fazer. É legal a produtividade, mas ao mesmo tempo a gente não tem padrão nenhum. É, é interessante. Na verdade, eu acho que a agenda de hoje é bem para isso, na verdade. Se eu for

**Luiz Morais:** A gente poderia combinar isso. Daí a gente não precisa usar o meu, nem o seu.

**Gustavo Akira Uekita:** pensar,

**Luiz Morais:** Na verdade, teria o ideal fosse que a gente combinasse, por exemplo, vamos usar para review um agente ou um skill, trocar ideia lá e aí a gente escolher e a gente mandando o PR de melhoria aqueles que a gente porendo, né?

  
  

### **00:20:31**

  

**Gustavo Akira Uekita:** e eu eu eu acho legal a gente ter um repositório pra gente fazer esse work, esses esses compartilhamentos, sabe? Eu não gostaria de colocar, por exemplo, em Trust mais skill, porque não faz

**Luiz Morais:** Não é bom porque tem skills que é agnóstica,

**Gustavo Akira Uekita:** sentido de

**Luiz Morais:** ela, por exemplo, revisão de de IPS, tem s a parte lá do system prompt,

**Gustavo Akira Uekita:** Yes.

**Luiz Morais:** que é o o o a alma do agente. muita coisa é igual. para qualquer repositório. Agora, na hora que ele vai levantar contexto e aí sim cada repositório, é ideal que tenha um barrado dox lá que busca o contexto lá. E aí essa essa a gente padronizar isso, talvez documentar e a gente escalando toda vez que a gente senti uma melhoria, por exemplo, ah, tá muito over de ní, vamos lá e manda um P para ele fazer minutinho.

**Gustavo Akira Uekita:** diminuir pra gente ter um padrão, né? Porque eu sinto que muitas das vezes o que eu faço, que você faz, o que Thiago faz, é três coisas diferentes que tem o mesmo propósito. Mas são três coisas,

**Luiz Morais:** Ne.

**Gustavo Akira Uekita:** são três maneiras diferentes de fazer a mesma coisa,

  
  

### **00:21:30**

  

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** o que é normal, sendo bem sincero, a gente tá em fase de suplementação, é uma questão mais de coisas novas, né? Não são padrões já definidos de mercado, por exemplo.

**Luiz Morais:** É

**Gustavo Akira Uekita:** Não tem, na verdade, definidos por mercado. Eu já li artigos, não tem ninguém falando sobre padrão. Sendo bem sincero, o pessoal fala sobre uma coisa de design pattern,

**Luiz Morais:** Não,

**Gustavo Akira Uekita:** mas padrão específico de mercado que todo mundo entrou em

**Luiz Morais:** mais tem mais padrão de agente,

**Gustavo Akira Uekita:** conselar.

**Luiz Morais:** mais padrão de agente, tipo Plan Cre, RPI, mas não deu para abraçar muita coisa do dia a dia ainda, não.

**Gustavo Akira Uekita:** na paraçar nada,

**Luiz Morais:** A verdade é que se a gente não tiver cuidado.

**Gustavo Akira Uekita:** né?

**Luiz Morais:** E a verdade é que também a I ela ela vai você gastar mais tempo não deveria. E às vezes antes tem que mandar uma mensagem de meia linha mais ou menos para para nos grupos, nos canais, os PRs. E agora a gente vai querer fazer algo mais completo. Aí pede pra Iar, a IA vai lá e traz o negócio meio inchado.

  
  

### **00:22:35**

  

**Luiz Morais:** Aí a gente vai lá, não tá muito demais, agora tem que especificar agora. Então a gente acaba gastando muito mais tempo e a gente fica meio

**Gustavo Akira Uekita:** Cara,

**Luiz Morais:** perfeccionista.

**Gustavo Akira Uekita:** ela vaiando e você vai percebendo que ela tá daqui a pouco ela te mandou um texto de 33 páginas explicando porque aquilo funciona daquele jeito. Eu falo assim:"Não precisa, duas linhas, tá

**Luiz Morais:** Eh, a gente gasta muito mais tempo em algumas coisas como comentári de PR,

**Gustavo Akira Uekita:** ótimo".

**Luiz Morais:** pode gastar muito mais tempo se a gente não ligar. É por isso que a gente afinando skills e agentes que fazem isso, já evita aquele rio man delup da gente ficar só dizendo:"Não, tá grande demais, tá pequeno demais, tá muito prolixo, tá agora tá seco demais". E a gente refinando no sistema promp delas, a gente vai gastar menos tempo nessas nessas nesses loops

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** uma coisa que é legal é a gente levar em consideração, por exemplo, a antrop tá tem os certificados dela, né? Muita das partes dos certificados delas já tem a parte de recomendações para o que que é um workflow, recomendações para o que que é um agente tinha que fazer.

  
  

### **00:23:45**

  

**Gustavo Akira Uekita:** É interessante a gente levar em consideração o que a antropic fala é porque tecnicamente eles são referência. Tecnicamente tem claro vários competidores no mercado.

**Luiz Morais:** Merece respeito. Tá bom. A já criou a certificação. Agora acho que eu não vou fazer agora não.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** esperar um pouco que daqui a pouco fica tudo obsolvo.

**Gustavo Akira Uekita:** Ah, na verdade, se a gente for pensar, tudo que a gente tá fazendo hoje pode virar obsoleta amanhã. Se, sendo bem sincero, se eu já vi, tipo assim, o que eu estudava há 4 meses atrás virou obsoleto há três meses atrás, dois meses atrás, um mês atrás. Algumas bases se mantiveram sim, mas uma parte bem boa se tornou obsoleta, porque agentes estão, os modelos estão melhorando, retrieves estão melhorando. Por exemplo, tava lendo ontem um resarch da Google falando sobre retrieves sem ser externos, né? Retries internos da própria do próprio modelo.

**Luiz Morais:** É, a gente a gente criava R, aquelas bases de conhecimento,

**Gustavo Akira Uekita:** A torta ter direita.

**Luiz Morais:** obsidian e tudo. E hoje, assim, muitas coisas se provou que não é bom para mim.

  
  

### **00:25:00**

  

**Luiz Morais:** Fo conhecimento. Já criei com obsídian,

**Gustavo Akira Uekita:** Угуm.

**Luiz Morais:** criei eh local e tipo fica difícil de manter incha ou consome mais tokens. Depois você entra em outro projeto entre outra frase, outra fase fica aquilo obsoleto. E a memória dos agentes, por exemplo, o cloud tem uma memória própria dele, né? Além do cloud mesmo que a gente pode colocar que é o Rag local, aquilo que já funciona muito bem. E a base de conhecimento, por exemplo, confluence hoje é uma base de conhecimento maravilhosa. Então não faz mais sentir a gente ficar criando obsídia aqui. Às vezes sentido a gente colocar os spikes, criar e atualizar documentações no próprio Conflux, que é uma base de conhecimento mais canônica,

**Gustavo Akira Uekita:** Sim. E mais humanos também, né? a gente consegue,

**Luiz Morais:** um gatite.

**Gustavo Akira Uekita:** você consegue fazer o humano leio aí a lei de forma fácil. Isso é de fácil compreensão também que assim,

**Luiz Morais:** Ч.

**Gustavo Akira Uekita:** vou ser bem sincero, documentações em repositório, a maioria das vezes o humano não vai ler. Eu sendo bem sincero, eu leio mais o confluence do que as documentações que tá dentro do,

  
  

### **00:26:05**

  

**Thiago Lobo da Silva:** Да.

**Gustavo Akira Uekita:** por exemplo, de trust.

**Luiz Morais:** É, a gente acaba não lendo, fica meio desatualizado lá. Algumas coisas faz mais sentido deixar no doc muito baixo nível, não confus fica muito muito inchado,

**Gustavo Akira Uekita:** pesado

**Luiz Morais:** então vale equilibrar.

**Gustavo Akira Uekita:** também.

**Luiz Morais:** Aí tem as outras coisas, os ADR já são separados, eu concordo. Não dá para deixar ADR dentro do repositório, nem seria legal no Confluence. Mas, por exemplo, a Credit já tem muitas bases de conhecimento. Conflu, o Creditas Hub agora já acesso, agora o

**Gustavo Akira Uekita:** O a base de ADRs também é uma parte muito interessante

**Luiz Morais:** design system também virou uma base, virou uma base de conhecimento de fronte de coisa daqui a pouco alguma documentação do Lemon Pai. Então ela já tem muita, né? Aí a memória local meio que caraiada. Tá se tá tá automatizando muita coisa, tá dobrando, talvez, vamos lá, dobrando entre alguns triplicam, outros nem tanto, outros gastam mais tempo com perfeccionismo e cosmética. Então vamos que aí a dobrou a produtividade geral, né?

**Gustavo Akira Uekita:** Ja.

  
  

### **00:27:16**

  

**Gustavo Akira Uekita:** assim, eh, mas para equipes muito maduras, né? A gente tem que levar em consideração que a gente é uma equipe muito madura, muito estável. H, isso leva em consideração que cada equipe vai ter uma produtividade diferente com a IA, que for uma equipe muito nova, que não tem tanta maturidade em seus devs, muito provavelmente vai ter um retrabalho bem maior que a gente tem, por exemplo.

**Luiz Morais:** É, então acho que aí a trouxe mais isso,

**Gustavo Akira Uekita:** Ja.

**Luiz Morais:** essa essa velocidade maior para algumas coisas, para outras nem tanto, mas ela não muda, na verdade não vai mudar tanta coisa assim como as pessoas estavam imaginando, né? Ah, vai ter a metade das coisas que fazia antes. Você vai deixar só os agentes fazendo sozinho. Acho que não.

**Gustavo Akira Uekita:** difícil deixar

**Luiz Morais:** Acho que ela vai fazer pesquisa mais o que ela faz pesquisa muito mais rápido. Três a cinco vezes mais rápido. Pesquisa é uma coisa top com I hoje em dia, não você ler um repositório inteiro,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** olhar, fazer os astros do lado tudo, é 10 vezes mais rápido do que antes.

**Gustavo Akira Uekita:** Ela

  
  

### **00:28:24**

  

**Luiz Morais:** o refinamento mais rápido, mas nem tanto, que ela também a gasta um tempo ali limpando as a

**Gustavo Akira Uekita:** ela ela mantém um Então,

**Luiz Morais:** fême que ela faz

**Gustavo Akira Uekita:** tipo,

**Luiz Morais:** lá.

**Gustavo Akira Uekita:** para mim, a questão mais demorada para mim tá sendo a parte de comentários e reviews.

**Luiz Morais:** É o texto que aí a fase é muito cru,

**Gustavo Akira Uekita:** Para mim ela aument ela aumentou muito,

**Luiz Morais:** cara. Você tem que fazer muito loop para ir

**Gustavo Akira Uekita:** ela aumentou o para mim ela diminuiu o tempo de interação de desenvolvimento,

**Luiz Morais:** refinando.

**Gustavo Akira Uekita:** experimenta, ela diminuiu tempo de experimentação e discover ela, mas só que ela aumentou o tempo de review e de comentários.

**Luiz Morais:** É, é. Tá alucinando bem menos agora.

**Gustavo Akira Uekita:** É um tradeof interessante.

**Luiz Morais:** Quase não alucina aí hoje em dia, né, cara?

**Gustavo Akira Uekita:** É,

**Luiz Morais:** Impressiona.

**Gustavo Akira Uekita:** não muito raro.

**Luiz Morais:** Ela não alucina,

**Gustavo Akira Uekita:** É,

**Luiz Morais:** praticamente não alucina mais. É que ela tenha excessos, né?

**Gustavo Akira Uekita:** sim.

  
  

### **00:29:15**

  

**Gustavo Akira Uekita:** Excessos tem bastante até, mas alucinações que nem antigamente que era tipo assim, fazer uma coisa totalmente estranha não faz mais, graças a Deus,

**Luiz Morais:** Loucura senhora, se dá uma raiva.

**Gustavo Akira Uekita:** né? Não. Às vezes eu falava assim,

**Luiz Morais:** GPT4 era barreu.

**Gustavo Akira Uekita:** deixa que eu faça na mão, né?

**Luiz Morais:** GPT4 varreiu.

**Gustavo Akira Uekita:** Nossa Senhora, é

**Luiz Morais:** A ver para você ajustar uma linha de teste fazer um loop terrível conversando com

**Gustavo Akira Uekita:** difícil.

**Luiz Morais:** ele. E aí às vezes eu di, poxa, é melhor ir fazer sozinho lá e alterava a linha.

**Thiago Lobo da Silva:** Tú

**Luiz Morais:** Aí daqui a pouco eu começo a continuar fazendo outra coisa. Daqui a pouco a linha tava voltando de de volta lá que parece que ele tinha uma memória,

**Gustavo Akira Uekita:** Vocês

**Luiz Morais:** desfazia o que eu fiz manualmente. Era horrível, mas agora é diferente. Agora os modelos estão muito bons.

**Gustavo Akira Uekita:** viram C.

**Luiz Morais:** Mais

**Gustavo Akira Uekita:** Vocês viram que na verdade o mercado de o mercado de a por exemplo da vocês viram a receita da Alibabá?

  
  

### **00:30:07**

  

**Thiago Lobo da Silva:** Não vi.

**Gustavo Akira Uekita:** A Alibabá aumentou 45% da receita com IA, só que o lucro caiu 75% pelos custos. Então, aparentemente, as grandes empresas ainda não souberam dosar o quanto utilizar e até que ponto o custo se justifica. Eh, a gente tem o nosso custo bem fixo, né? Então, a gente sabe exatamente quanto a gente pode gastar, como utilizar e quais formas de organizar, né? Mas aparentemente quando você usa IPI, etc, diferente do que a gente usa, que é por semana, né?

**Thiago Lobo da Silva:** Угуm

**Gustavo Akira Uekita:** limite semanal fica bem mais difícil de

**Luiz Morais:** É muito caro.

**Gustavo Akira Uekita:** controlar. Eu acho a governança da Creditos incrível,

**Luiz Morais:** Tem que eita,

**Gustavo Akira Uekita:** na verdade, nesse ponto. Se for pensar

**Luiz Morais:** tem que a criar entre as 10 as 10 empresas do Brasil que estão entre as 500 melhores do mundo, né?

**Gustavo Akira Uekita:** sim, se você for ver a relet,

**Thiago Lobo da Silva:** бака.

**Luiz Morais:** Startup.

**Gustavo Akira Uekita:** por exemplo, é outro outro totalmente outro 500. Você sabe qual quem é?

  
  

### **00:31:18**

  

**Thiago Lobo da Silva:** Não, como que é?

**Gustavo Akira Uekita:** Ret R I L L E T.

**Thiago Lobo da Silva:** Não, não conheço. They are Native

**Gustavo Akira Uekita:** É,

**Thiago Lobo da Silva:** RP.

**Gustavo Akira Uekita:** ela é um um RP com e a Nativa praticamente. Então, sabe quantas chegaram de valor de mercado?

**Thiago Lobo da Silva:** É.

**Gustavo Akira Uekita:** 1 bilhão de dólares.

**Thiago Lobo da Silva:** Meu

**Gustavo Akira Uekita:** Bicho, para uma empresa que não nasceu a tanto tempo assim,

**Thiago Lobo da Silva:** Deus.

**Gustavo Akira Uekita:** 1 bilhão de dólares é muita coisa.

**Luiz Morais:** até especulativo, mas ajuda muito, né? que entra

**Gustavo Akira Uekita:** Oh, nossa senhora.

**Luiz Morais:** grana.

**Gustavo Akira Uekita:** Eles estão na série C agora de rodada de investimentos. Eles chegaram a uma avaliation de 1 bilhão. Série C, acredita, só para vocês tomar noção, acho que foi até série, ó. Série,

**Thiago Lobo da Silva:** Série F ou

**Gustavo Akira Uekita:** nossa, é série F. Eu tava,

**Thiago Lobo da Silva:** G?

**Gustavo Akira Uekita:** eu tava tentando lembrar se era G ou F, por aí.

  
  

### **00:32:15**

  

**Gustavo Akira Uekita:** As séries são o Cada

**Thiago Lobo da Silva:** Rodadas de abertas de capital,

**Gustavo Akira Uekita:** rodada.

**Thiago Lobo da Silva:** né?

**Gustavo Akira Uekita:** Uhum. Cada entrada de capital é uma série. Então, tipo assim, você vai ter a série A, B, C, D, E, F, G, H e cada uma representando uma série de uma rodada de investimentos. Então, é dinheiro entrando a rodo.

**Luiz Morais:** É, sabendo gastar, né? Desperdição,

**Gustavo Akira Uekita:** Se tiver um bom investimento em relação ao que ao dinheiro que entrou, você ela você vai com Deus, você alavanca muito bem.

**Luiz Morais:** é saber alavancar. Talvez se tiver a oportunidade de transformar,

**Gustavo Akira Uekita:** Crescimento rápido, retorno.

**Luiz Morais:** é, deer de transformar isso de de crescimento real, né? Teve muitas empresas na no boom aí da pandemia que elas cresceram, mas só falar empresa não sei quantos bilhões de bilhões, mas quando via lá era só aporte,

**Gustavo Akira Uekita:** Hum.

**Luiz Morais:** valor só de aporte, não é? Não falo mais o patrimônio líquido.

**Gustavo Akira Uekita:** Vocês viram a stripe?

**Thiago Lobo da Silva:** A stripe não.

  
  

### **00:33:21**

  

**Gustavo Akira Uekita:** Aham.

**Thiago Lobo da Silva:** O que aconteceu?

**Gustavo Akira Uekita:** Ela comprou a Open Holter.

**Thiago Lobo da Silva:** Pode crer. De gerenciamento de de

**Gustavo Akira Uekita:** roteamento de modelos. Ela comprou o Open Holter,

**Thiago Lobo da Silva:** modelos.

**Gustavo Akira Uekita:** eu falei assim:"Nossa, a Strap tá ganhando dinheiro pô para comprar Open

**Thiago Lobo da Silva:** Nossa,

**Gustavo Akira Uekita:** Holter,

**Thiago Lobo da Silva:** Stripe ganha muito dinheiro, mano. Muito

**Gustavo Akira Uekita:** que é a parte de roteamento de modelos, né?

**Thiago Lobo da Silva:** jeito

**Gustavo Akira Uekita:** Então a Stripe tá apostando que troca roteamento de modelos

**Luiz Morais:** Olha

**Gustavo Akira Uekita:** e monetização a partir disso vai dar um dinheiro bom para eles.

**Luiz Morais:** só roteamento

**Gustavo Akira Uekita:** É o que extração,

**Luiz Morais:** modelo.

**Gustavo Akira Uekita:** medição e monetização de consumo de modelos.

**Luiz Morais:** O datad dos agentes.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** É,

**Gustavo Akira Uekita:** É, é uma aposta pro futuro, sendo bem sincero, tudo que é em relação a que eles estão desenvolvendo,

**Luiz Morais:** é.

**Gustavo Akira Uekita:** né, Stripe, Google, ã, Antropic, todo mundo tá

  
  

### **00:34:22**

  

**Luiz Morais:** Agora eu apostaria em nuvem para agentes,

**Gustavo Akira Uekita:** postando.

**Luiz Morais:** a WS, a Google Cloud partir na frente,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** talvez eu tiar no futuro facilidade de agentes plugar fluxos com drag drops.

**Gustavo Akira Uekita:** Ali Uhum. Alibaba Cloud,

**Luiz Morais:** Só tipo

**Gustavo Akira Uekita:** por exemplo. No eh, na verdade, para mim,

**Luiz Morais:** NN,

**Gustavo Akira Uekita:** o futuro é tipo,

**Luiz Morais:** só que mais mais fácil ainda, né?

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** O N8N já é bem fácil,

**Gustavo Akira Uekita:** Aí é bem fácil.

**Luiz Morais:** cara.

**Gustavo Akira Uekita:** Vamos ser

**Luiz Morais:** Agora o problema é que o Neno pro gameplay com ainda

**Gustavo Akira Uekita:** certo.

**Luiz Morais:** não é muito usado por engenharia,

**Gustavo Akira Uekita:** Ah, sim.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** é muito mais usado por pessoas de negócio ou propriamente como o time de fraude faz. Incrível. Mas assim, pessoal, eh é interessante a gente verificar o que o mercado tá fazendo pra gente ver se tem alguma prática pra gente trazer para dentro de cá. E também é interessante por causa que a gente vê as movimentações do que deu errado também, né?

  
  

### **00:35:28**

  

**Luiz Morais:** É muito aprendizado,

**Gustavo Akira Uekita:** que principalmente,

**Luiz Morais:** a gente precisa acompanhar.

**Gustavo Akira Uekita:** por exemplo, eu leio muito paper. Paper são os artigos. Eu leio muito artigo.

**Luiz Morais:** Clip de qual de qual fonte? Eu eu leio muito aquele arco.

**Gustavo Akira Uekita:** Eu normalmente tô eu tô lendo muito do Google atualmente, do Google Research. Eles têm, sabe, os, eles têm um repositório de de papers que eles lançam papers todas vai toda semana, não, ไป periodicamente para

**Thiago Lobo da Silva:** Manda lá no gente.

**Gustavo Akira Uekita:** o link. Mando.

**Thiago Lobo da Silva:** que tem tem o de prim o mind lá deles,

**Gustavo Akira Uekita:** Sim. É que o Google Research é literalmente o os papers de eles colocam vários tipos de paper lá. Então, tipo, não é só tecnologia, também tem tecnologia aplicada a a alguns tipos de problemas, né?

**Thiago Lobo da Silva:** Go\!

**Gustavo Akira Uekita:** Além de eles colocarem as últimas inovações que eles que eles têm os produtos, etc. Eu gosto de ler pelo Google Research porque eles eles colocam até os links do paper em si, eles dão uma resumida bem boa no paper também.

  
  

### **00:36:50**

  

**Gustavo Akira Uekita:** que tem paper que eu só quero ler resumo, só quero dar a conclusão e o e o metodologia.

**Thiago Lobo da Silva:** Ah, é,

**Gustavo Akira Uekita:** Eu tenho,

**Thiago Lobo da Silva:** tem uns que não dá.

**Gustavo Akira Uekita:** e tem outros papers que eu leio inteiro mesmo, que eu quero saber como foi o processo de pesquisa, o que que aconteceu durante a pesquisa para entender. Mas é é interessante o Google Research. Eu tô procurando o Google Academics também é interessante, mas para Papers tecnologia eu tô usando mais o Google Search. Eu tô tentando pesquisar mais se antró que tem um tem um repositório que nem esse, né, de papers. E também eu tô acompanhando alguns alguns influenciadores que estão postando alguns papers, né? Tipo, eles fazem resumo dos papers para você não ter que ler o paper inteiro e eles colocam o link

**Luiz Morais:** Eu também com

**Gustavo Akira Uekita:** do paper

**Luiz Morais:** muito cedo.

**Gustavo Akira Uekita:** embaixo.

**Luiz Morais:** Eu quero que eu faço questão de fazer pesquisas, principalmente YouTube, porque aí vai ensinando o algoritmo a mandar novidade para mim, né?

**Gustavo Akira Uekita:** Sim. Eh,

**Luiz Morais:** pesquisas.

**Gustavo Akira Uekita:** eu faço isso com o meu Instagram.

**Luiz Morais:** Vai agora

**Gustavo Akira Uekita:** Meu Instagram é só TI. Só para você ter uma noção, meu Instagram é ti mesmo,

**Thiago Lobo da Silva:** Fechou.

**Gustavo Akira Uekita:** mas é mais ti do que meme.

**Luiz Morais:** deu

**Gustavo Akira Uekita:** Minha minha namorada fala que o meu Instagram é chato. Mas é isso, pessoal. Eu cestou um bom almoço para vocês, um bom trabalho. Se precisarem de mim, eu tô aí.

**Luiz Morais:** pessoal.

**Gustavo Akira Uekita:** Valeu, pessoal. M.

**Luiz Morais:** é

  
  

### **A transcrição foi encerrada após 00:38:42**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr