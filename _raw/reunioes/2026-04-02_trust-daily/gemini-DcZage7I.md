# ð Observações  

 2 de abr. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA0MDJUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.zi6f2gw48fil) 

  

### Resumo

Revisão da transição de férias de Gustavo Akira Uekita com foco na padronização de componentes, mitigação de riscos de deploy do Microservice Toolkit e planejamento futuro para Documentoscopia e Observabilidade.  
  
**Transição de Férias e Documentação**  
Gustavo Akira Uekita compartilhou a documentação de transição de férias (6 a 26 de abril), detalhando tarefas e monitores cruciais para as equipes de App, Orquestração e Components. O documento inclui o status das iniciativas atuais e a lista de chamados abertos com Components.  
  
**Padronização e Riscos de Deploy**  
Luiz Morais finalizou as configurações do catálogo no Documents, e Thiago Lobo Da Silva avançou na parametrização de ícone, preparando um PR para padronização. A equipe levantou preocupação sobre o PR que contém 60 minors do Microservice Toolkit, sendo decidido que Luiz Morais e Thiago Lobo Da Silva discutirão os riscos com Components e Samuel.  
  
**Correções e Foco Q2**  
Gustavo Akira Uekita identificou um erro no caminho PEF do MongoDB em Docut que impede as migrations automáticas desde 2024, e ele criará uma atividade para corrigir o caminho. O foco do Q2 será em documentoscopia, implementando o segundo fornecedor e migrando os componentes de Trust Apps para serem widgets no Customer Journal.

### Detalhes

  - **Preparação para as Férias de Gustavo Akira Uekita**: Gustavo Akira Uekita forneceu à equipe um documento detalhado contendo informações sobre o trabalho em andamento, pontos de atenção e monitores que precisam ser revisados durante a sua ausência. Ele especificou que as tarefas envolvem acompanhamento e apoio eventual às equipes de App, Orquestração e Components ([00:00:00](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.7qvqadoi1lp)). Gustavo Akira Uekita mencionou que estará de férias do dia 6 até o dia 26 de abril, retornando no dia 27 de abril ([00:39:43](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.2evag5ums0nb)).
  - **Compartilhamento de Documentação de Transição**: O documento de transição compartilhado inclui todos os monitores cruciais, chamados abertos com a equipe de Components, e os últimos passos da integração, exceto se houver a parte do CR ([00:03:29](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.752peqab6dsd)). Gustavo Akira Uekita também inseriu uma tabela com as iniciativas atuais (estrutura de Top API, novo orquestrador, cartão de crédito, benefícios), o escopo de cada mudança (documentoscopia, biometria App) e o status de cada iniciativa para auxiliar a equipe ([00:04:32](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.cgec2526pq8l)).
  - **Questões Pendentes de Validação (Documentoscopia)**: Gustavo Akira Uekita está validando se são necessárias \*laps\* no documento \*copy manager\* e planeja conversar com Aurélio sobre isso até o final do dia. Ele espera resolver essa questão antes de sair de férias ([00:03:29](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.752peqab6dsd)).
  - **Revisão e Otimização de Monitores**: Gustavo Akira Uekita sugeriu que a equipe pode desativar ou eliminar o monitor de erro de Serasa e o monitor de \*sem face\*, pois eles podem não ter tanto valor atualmente ([00:04:32](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.cgec2526pq8l)). Eles também discutiram sobre as temperaturas e a umidade nas cidades de Salvador/Lauro de Freitas e São Paulo, notando a diferença de sensação térmica ([00:07:00](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.93s8lr1jnp10)) ([00:08:30](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.l9wgyjl7e22a)).
  - **Problema de Configuração de Migrations em Docut**: Gustavo Akira Uekita identificou que há um erro no caminho (\*PEF\*) no MongoDB em \*Docut\* que impede a execução automática das migrations, sugerindo que elas nunca foram executadas desde 2024 ([00:05:36](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.ywl0aid3g8pj)) ([00:23:14](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.xsdmjepa9qwz)). Ele irá criar uma atividade para corrigir o \*PEF\* para que as migrations sejam executadas corretamente, o que atualmente está causando problemas de desempenho e pesquisa por falta de índices ([00:24:25](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.z54ky8d16u6l)) ([00:26:48](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.7gyk2qtcjf2k)).
  - **Atualizações de Luiz Morais (Components e Padronização)**: Luiz Morais informou que a adição das configurações do catálogo no \*Documents\* está finalizada, mas aguardando a issue do \*bem\*. Ele abriu uma nova \*task\* para renomear \*lapid\* para \*low application id\* em produção, seguindo o pedido de Aurélio para evitar abreviações, e planeja subir o PR em breve ([00:15:15](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.qv7vdhyg57tt)). Além disso, ele subiu um PR em \*Code Review\* para criar o arquivo \*Agents MD\* a fim de padronizar o desenvolvimento de agentes do \*Open Code\* ([00:16:40](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.s3bhfehxtmcp)).
  - **Atualizações de Gustavo Akira Uekita (Integração e Testes CAF)**: Gustavo Akira Uekita está adicionando a chamada de \*relation de lap\* para \*documentoscopia\*, após já ter concluído a parte de \*biometria\* ([00:16:40](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.s3bhfehxtmcp)). Eles estão configurando todos os \*end points\* para bater na CAF \*stage\*, mas a conclusão dos testes CAF depende da definição se o OCR será incluído na V0 ([00:17:52](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.815qq5jyjqd1)).
  - **Progresso de Thiago Lobo Da Silva (Padronização de Ícone)**: Thiago Lobo Da Silva informou que avançou bastante na parametrização do ícone, que está muito próximo do design da Érica, e ele espera abrir o PR hoje, após um \*merge\* devido às alterações recentes em \*Trash Apps\*. Ele mencionou que há um PR em aberto no \*interest\* feito por Samuel ([00:19:05](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.z2dbvzlgs1fo)).
  - **Discussão sobre o PR com 60 Minors do Microservice Toolkit**: Gustavo Akira Uekita expressou preocupação com o PR que está subindo 60 \*minors\* do \*Microservice Toolkit\*, argumentando que é arriscado subir uma nova versão de biblioteca junto com uma nova funcionalidade, o que pode mascarar a causa de possíveis problemas ([00:19:05](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.z2dbvzlgs1fo)). A recomendação de Gustavo Akira Uekita é deixar em \*stage\* por um tempo para analisar todos os impactos e possivelmente dividir o \*deploy\* em fases, se a equipe de \*components\* não quiser a solução perfeita de imediato ([00:20:33](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.chn5p0f2y6e2)).
  - **Necessidade de Conversar sobre Riscos do Deploy**: A equipe concorda que subir 60 \*minors\* representa um risco significativo para a estabilidade da aplicação \*Trust\*, e Luiz Morais e Thiago Lobo Da Silva ficaram responsáveis por conversar com o pessoal de Components e Samuel para explicar os pontos de vista e mensurar o impacto, já que o PR não será aprovado sem essa discussão ([00:22:00](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.x2oa5xp8tqnq)).
  - **Alerta sobre Biometria App e Novos Gráficos**: Gustavo Akira Uekita informou que o Biometria App ainda não retornou ao patamar anterior de 86% a 95% de conclusão, operando entre 70% e 80%. Ele criou gráficos adicionais (gráfico de pizza) no \*dashboard\* de erros em Biometric Z para facilitar a visualização dos tipos de erro, códigos de status e a quantidade de erros por hora, auxiliando a equipe nas investigações ([00:29:04](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.uo9tumg3gbvi)).
  - **Suporte a Problemas em App**: Luiz Morais demonstrou preocupação com a questão do \*App\*, mas Gustavo Akira Uekita confirmou que o time de \*Components\* pode lidar com a maioria das questões, a menos que envolva a implantação de algo novo ([00:30:21](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.ck8mzk6mjpii)). Como nem Thiago Lobo Da Silva nem Luiz Morais têm o ambiente de \*App\* configurado, qualquer problema na aplicação deve ser encaminhado para a equipe de \*Components\* e Gabriel/Samuel ([00:31:26](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.jypbhudvs0pa)).
  - **Visão Futura para Componentes e Biometria**: Gustavo Akira Uekita compartilhou uma ideia futura de que os componentes poderiam gerenciar toda a biometria para o externo, usando a \*LAP\* como identificador principal, simplificando os fluxos e pesquisas. Ele mencionou que essa é uma ideia, mas não há nada concreto em iniciativas atuais ([00:32:36](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.bbtu3t8zdjey)).
  - **Próximas Migrações e Foco do Q2**: Existem migrações pendentes, como a de Hermes para Iris (nova plataforma) ([00:32:36](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.bbtu3t8zdjey)). O foco do Q2 será em \*documentoscopia\*, implementando o segundo fornecedor (comprovante de renda e residência), possivelmente OCR, e migração dos componentes de \*Trust Apps\* para serem \*widgets\* dentro do \*Customer Journal\* ([00:33:40](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.nnuu5ucyg1bc)).
  - **Evoluções Futuras em Trust (Web e Observabilidade)**: O orquestrador \*web\* atual é baseado em \*backend/eventos do front\*, diferente do \*CMS\* usado no \*App\* ([00:36:03](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.943vv1fz0rlb)). As evoluções futuras do \*Trust\* incluem a migração de eventos para \*segment\* e a emissão de eventos para o \*Mix Panel\* para auxiliar o time de \*Design\* com visibilidade e observabilidade das novas telas e métodos de fluxo ([00:36:59](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.cmxwr8efirob)).
  - **Necessidade de Acompanhamento de Monitores**: Gustavo Akira Uekita reforçou o pedido para que a equipe monitore os indicadores, pois a equipe de \*Components\* é pequena (dois desenvolvedores) e não tem capacidade para monitorar todos os sistemas que mantêm (Contracts, Trust, User Assets, Nuts) ([00:36:59](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.cmxwr8efirob)). Ele forneceu os monitores principais no documento de transição ([00:38:22](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.5ngyzjqa963)).
  - **Dúvidas e Contatos de Apoio**: Gustavo Akira Uekita estará fora por 20 dias, retornando em 27 de abril ([00:39:43](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.2evag5ums0nb)). Eles compartilharam contatos para Serasa e Único para eventuais problemas ([00:40:35](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.51y4udjw9omr)). Para questões sobre \*document\*, a equipe pode contatar Eduardo Costa, e para dúvidas sobre contexto e fluxos, podem falar com Aurélio ([00:45:06](https://docs.google.com/document/d/1ZhkzMbN606xpFIdEMlvb0W95htfgzVhnmEBDcZage7I/edit?ouid=108913238464406425154#heading=h.y70prdvpxhnf)).

### Próximas etapas sugeridas

  - \[Gustavo Akira Uekita\] Criar Atividade Fix: Criar atividade para corrigir o PEF errado em document. Garantir execução correta das migrations pendentes desde 2024.
  - \[Gustavo Akira Uekita\] Enviar Catálogo Erros: Tirar print do catálogo de erros da Laum. Enviar print para Thiago e Luiz.
  - \[Thiago Lobo Da Silva, Luiz Morais\] Revisar Documento Férias: Analisar o documento de transição de férias compartilhado. Esclarecer quaisquer dúvidas pendentes com Gustavo.
  - \[Thiago Lobo Da Silva, Luiz Morais\] Monitorar Sistemas: Ficar de olho nos monitores principais. Garantir estabilidade durante ausência de Gustavo.
  - \[Thiago Lobo Da Silva, Luiz Morais\] Discutir Único: Conversar com Henrique sobre o decisioning da Único. Garantir continuidade do tópico.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=-TsEP03pt5R9ru2Ora5iDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 2 de abr. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Tá. Bandago.  
**Thiago Lobo Da Silva:** Bom dia. Tudo bem?  
**Gustavo Akira Uekita:** Beleza. M.  
**Thiago Lobo Da Silva:** Belezinha. Pronto paraas férias.  
**Gustavo Akira Uekita:** Bem,  
**Thiago Lobo Da Silva:** Aí sim.  
**Gustavo Akira Uekita:** deixei pronto para vocês um documentozinho de tudo que tá rolando,  
**Thiago Lobo Da Silva:** Ah,  
**Gustavo Akira Uekita:** o que tá rolando,  
**Thiago Lobo Da Silva:** legal.  
**Gustavo Akira Uekita:** alguns pontos de atenção, alguns alguns monitores para serem revistos. Deixando trabalho para vocês aí.  
**Thiago Lobo Da Silva:** Não é  
**Gustavo Akira Uekita:** Verdade,  
**Thiago Lobo Da Silva:** normal.  
**Gustavo Akira Uekita:** mais não, é só umas questões de acompanhar, eh, dar apoio eventual, tipo, pro time de app, dar apoio eventual pro time de orquestração, nada muito específico e ajudar o time de components no  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** geral.  
**Thiago Lobo Da Silva:** Show. Você vai viajar?  
**Gustavo Akira Uekita:** Cara, eu vou, tô pensando em uns dias na praia, relaxar um pouco.  
**Thiago Lobo Da Silva:** Ah, com certeza vai  
**Gustavo Akira Uekita:** Hum.  
   
 

### 00:03:29

   
**Thiago Lobo Da Silva:** sim.  
**Gustavo Akira Uekita:** Eu acabei de compartilhar o documento com vocês. Tem, ah, e também eu coloquei lá todos os todos os monitores importantes, que eu acredito que sejam os mais importantes durante minhas férias,  
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** que vocês vão ter. H, todos os chamados que a gente tem aberto com components, caso vocês, caso vocês pensem, ah, tem esse erro aqui, será que a gente já tem chamado component? Eu já coloquei lá os dois, os dois chamados que a gente tem aberto com eles. Ã, os últimos passos da integração dá certo, né? Caso não tenha a parte do CR,  
**Thiago Lobo Da Silva:** Ok.  
**Gustavo Akira Uekita:** tá? Se tiver a parte do CR, esquece o que eu escrevi aqui. Bola paraa frente. Ã, coloquei coloquei alguns pontos de validação ainda que eu tô validando se precisa de da laps no em documento copia manager. Acredito que precise, mas eu vou conversar com a Auréliia.  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** Espero, espero conseguir conversar com ele até o final do dia.  
   
 

### 00:04:32

   
**Gustavo Akira Uekita:** E análise de alguns monitores de que é monitor de face, monitor de erros de Serasa. Eu acho que dá pra gente quebrar o monitor de erro de Serasa e monitor de sem face. Eu acho que vocês podem matar ele. Eu acho que não tem tanto tanta valia assim não. Mas de resto eu coloquei uma tabelinha com os com as iniciativas que tem, né? estruturação de top aí, novo orquestreador, cartão de crédito, benefícios,  
**Thiago Lobo Da Silva:** Não mandou bem.  
**Gustavo Akira Uekita:** o escopo de cada de cada mudança que eles estão fazendo, né? Se é documentoscopia,  
**Thiago Lobo Da Silva:** Obrigado.  
**Gustavo Akira Uekita:** se é document, se é se é biometria app. Aí eu coloquei lá o produto, o fluxo também, se for de alguma, se for de algum produto e status ou atenção sobre a o a iniciativa. Isso deve ajudar vocês já,  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** mas eu acredito que vocês até sem isso saberam tocar  
**Thiago Lobo Da Silva:** Não, vamos que vamos.  
**Gustavo Akira Uekita:** tranquilo.  
**Thiago Lobo Da Silva:** Eu e o falar pro Luís pra gente ficar mais de sintonia aqui nesse período.  
   
 

### 00:05:36

   
**Gustavo Akira Uekita:** Hum.  
**Thiago Lobo Da Silva:** Vai dar tudo certo.  
**Gustavo Akira Uekita:** Não.  
**Thiago Lobo Da Silva:** O Henrique não vai conseguir participar.  
**Gustavo Akira Uekita:** Desculpe.  
**Thiago Lobo Da Silva:** Imagina.  
**Gustavo Akira Uekita:** Esse daqui foi eu conversando com Eduardo Costa sobre uma coisa em Docut.  
**Thiago Lobo Da Silva:** Ne. Ja.  
**Gustavo Akira Uekita:** Ai, Deus do céu. Eh, é que tem uma configuração, né, lá no Mong pra gente rodar as migrations de forma automática, né, quando identifico no migration, etc. Aparentemente o caminho do PEF tá errado, então acho eu e o Cost tá supondo que nunca rodou essa coisa.  
**Thiago Lobo Da Silva:** No.  
**Gustavo Akira Uekita:** Aí eu tô assim, aí eu tô assim olhando, aí eu tô olhando aqui, eu ali, reli, e falei: "Nossa, pior que deve ter nunca rodado esse negócio." Isso explica muita coisa.  
**Thiago Lobo Da Silva:** Muita coisa. Bom dia, Luiz.  
**Gustavo Akira Uekita:** Dia dois,  
**Luiz Morais:** pessoal  
**Thiago Lobo Da Silva:** Tudo bem?  
**Gustavo Akira Uekita:** tudo bem?  
**Thiago Lobo Da Silva:** Calor por aí, Luiz?  
**Luiz Morais:** normal já estamos acostumados ali.  
   
 

### 00:07:00

   
**Gustavo Akira Uekita:** Aquele um só para cada um.  
**Thiago Lobo Da Silva:** Nossa, aqui tá quente hoje, viu? Tá um dia  
**Gustavo Akira Uekita:** Vou táar um dia lindo aqui em São Paulo.  
**Thiago Lobo Da Silva:** bonito.  
**Luiz Morais:** On tava abafado aquele não gosto quando a sei se é a humidade que tá muito  
**Gustavo Akira Uekita:** Nossa.  
**Luiz Morais:** forte e agora tá meio nublado,  
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** Uhum.  
**Luiz Morais:** meio ensolarado. É gostoso.  
**Gustavo Akira Uekita:** Aí sim.  
**Thiago Lobo Da Silva:** Aqui aqui em São Paulo agora tá 27º,  
**Gustavo Akira Uekita:** Aqui tem o quê?  
**Luiz Morais:** É.  
**Thiago Lobo Da Silva:** mano.  
**Gustavo Akira Uekita:** que tá e tá e tá um sol muito  
**Thiago Lobo Da Silva:** É bem a janela aqui,  
**Gustavo Akira Uekita:** forte.  
**Thiago Lobo Da Silva:** ó. Ó o som como tá.  
**Gustavo Akira Uekita:** Nossa  
**Thiago Lobo Da Silva:** Tá.  
**Luiz Morais:** Tá 28º,  
**Gustavo Akira Uekita:** senhora.  
**Luiz Morais:** mas 28º aqui, cara, é quase  
**Thiago Lobo Da Silva:** É normal. Mas Luí, deixa, deixa eu tentar adivinhar.  
**Luiz Morais:** frio.  
   
 

### 00:07:41

   
**Thiago Lobo Da Silva:** Você tá em Eu nunca sei se é Salvador, né?  
**Luiz Morais:** É, está rodou. É Lauro de Freitas, mas é colado. É tipo Guarulhos  
**Thiago Lobo Da Silva:** Não, perfeito.  
**Luiz Morais:** aqui.  
**Thiago Lobo Da Silva:** É que eu achei  
**Gustavo Akira Uekita:** É, é, é, é uma cidade que a pessoal confunde  
**Thiago Lobo Da Silva:** que  
**Luiz Morais:** É colado, mas é colado,  
**Gustavo Akira Uekita:** até.  
**Luiz Morais:** colado, colado mesmo.  
**Thiago Lobo Da Silva:** é Ah, tipo grande salvador, digamos assim, né?  
**Luiz Morais:** É grande Salvador. Não tem tipo a fasta sem sem ruas e depois tem ruas, não é tudo colado. Por exemplo, tem Salvador, aí tem o aeroporto que é tipo na difisa de Salvador.  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** Aí próximo aeroporto já sou eu.  
**Thiago Lobo Da Silva:** E mas é outra é outra prefeitura ou é a mesma?  
**Gustavo Akira Uekita:** Legal.  
**Luiz Morais:** É,  
**Thiago Lobo Da Silva:** Ah, tá.  
**Luiz Morais:** é a diferença.  
**Thiago Lobo Da Silva:** Legal.  
**Luiz Morais:** Mas eu também moro bem no na divisa de Lauro,  
**Gustavo Akira Uekita:** No.  
**Luiz Morais:** na entrada de Lauro de Freitas, finalzinho de São Rodor.  
   
 

### 00:08:30

   
**Luiz Morais:** Entrada de Lauro de Freitas. Então o pessoal me pergunta: "Você conhece aqui de Lauro?" Falei: "Rapaz, eu ando mais em Salvador do que  
**Gustavo Akira Uekita:** Acontece.  
**Thiago Lobo Da Silva:** A minha a minha eu eu moro em São Paulo, né?  
**Luiz Morais:** então  
**Thiago Lobo Da Silva:** Mas a minha minha família, meus pais moram em Itapistriga da Serra. Aí é quase isso.  
**Gustavo Akira Uekita:** Nossa, tá cerica.  
**Thiago Lobo Da Silva:** Você nem percebe, mas tá em outra cidade assim.  
**Gustavo Akira Uekita:** É tipo Osasco. Osasco você também não percebe. Você tá andando em São Paulo, do nada você pode em Osasco, você fala: "Bãe,  
**Luiz Morais:** agora, rapidinho,  
**Thiago Lobo Da Silva:** É verdade,  
**Luiz Morais:** antes de entrar no outro assunto, a umidade tá quanto aí?  
**Gustavo Akira Uekita:** pô,  
**Thiago Lobo Da Silva:** cara.  
**Gustavo Akira Uekita:** aí é uma boa pergunta.  
**Thiago Lobo Da Silva:** Aqui hoje a gente deve tá uns 65 mais ou menos.  
**Luiz Morais:** Interessante. Aqui também tem 64.  
**Thiago Lobo Da Silva:** É, eu  
**Luiz Morais:** É porque normalmente tem alguma diferença que a temperidade com a mesma  
   
 

### 00:09:12

   
**Thiago Lobo Da Silva:** tenho.  
**Luiz Morais:** temperatura aí aqui, aí parece mais quente. Parece como tá. Essa é só a sensação costume mesmo quando tava aí, cara.  
**Thiago Lobo Da Silva:** É.  
**Luiz Morais:** Fazia 25º aí eu sentia abafada assim uma dificuldade para respirar.  
**Thiago Lobo Da Silva:** Ah, é. Acho que aqui fica mais seco porque ah,  
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** muito muito carro,  
**Luiz Morais:** Menos também.  
**Thiago Lobo Da Silva:** muito prédio.  
**Luiz Morais:** Parece que conta menos também,  
**Thiago Lobo Da Silva:** Acho que fica,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Ah,  
**Thiago Lobo Da Silva:** né?  
**Gustavo Akira Uekita:** aqui é aqui na verdade o problema é outro. O problema é tá muito sequar, você começa,  
**Luiz Morais:** É isso. Se com a umidade que aqui é tipo uns 3 km da praia.  
**Gustavo Akira Uekita:** você começa a torcir  
**Luiz Morais:** Aí a problema já é umidade demais  
**Thiago Lobo Da Silva:** É,  
**Gustavo Akira Uekita:** ai.  
**Thiago Lobo Da Silva:** é verdade,  
**Luiz Morais:** já.  
**Thiago Lobo Da Silva:** verdade.  
**Gustavo Akira Uekita:** Uhum. Ah, é a mesma coisa quando a gente desce para Santos, n?  
   
 

### 00:10:01

   
**Gustavo Akira Uekita:** Negócio é calor, umidade, você começa a olhar pra frente do meu  
**Luiz Morais:** Cara, de noite uma neblina assim, velho. V ver coisa que vem da praia de noite,  
**Gustavo Akira Uekita:** amigo.  
**Luiz Morais:** mano. Chega, dificulta a visibilidade. Os carros também corrói muito rápido por causa do  
**Thiago Lobo Da Silva:** Não, verdade.  
**Luiz Morais:** sal.  
**Gustavo Akira Uekita:** Sim,  
**Thiago Lobo Da Silva:** Carro na praia é tem que fazer manutenção preventiva sempre, né?  
**Gustavo Akira Uekita:** sim. senão enferruja tem problema de nossa,  
**Thiago Lobo Da Silva:** Vocês,  
**Gustavo Akira Uekita:** o motor tem um problema massa se você não ficar cuidando do motor, principalmente se você não ficar rodando com o carro, você vai deixar ele parado, você tá  
**Thiago Lobo Da Silva:** antes de começar aqui de novo,  
**Gustavo Akira Uekita:** ferrado.  
**Thiago Lobo Da Silva:** vocês vocês curtem, tipo, vocês são aquelos caras dos carros assim? Vocês nada a  
**Gustavo Akira Uekita:** Eu gosto,  
**Thiago Lobo Da Silva:** ver.  
**Gustavo Akira Uekita:** eu gosto de carro. Eu só é que só brind de mecânico também, mas aí mas aí tipo assim, eu gosto tanto de carro antigo quanto uma uns carros novo, tipo asos novos da Toyota.  
   
 

### 00:10:58

   
**Luiz Morais:** M.  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** Os design voltou a ser bonito, pelo  
**Thiago Lobo Da Silva:** Voltou a ser bonito, cara.  
**Gustavo Akira Uekita:** menos.  
**Thiago Lobo Da Silva:** Eu só só um comentário rápido aqui. Eu gosto muito de ach que o nome dele é Stanley. Ele faz review de carro, né? Também gosto de carro assim, mas não não sou gosto bastante, na verdade. E aí ele ele fez o review do rio do Novo Creta, o de entrada da da Hyundai.  
**Gustavo Akira Uekita:** Ah, o de entrado  
**Thiago Lobo Da Silva:** Mano, não sei se vocês viram isso,  
**Luiz Morais:** novo.  
**Thiago Lobo Da Silva:** mas o novo Creta tá custando R$ 104.000 e ele não vem com  
**Gustavo Akira Uekita:** R$ 4.000.  
**Thiago Lobo Da Silva:** multimídia, vem um vem um buraco no  
**Gustavo Akira Uekita:** Espero que não vem mesmo.  
**Thiago Lobo Da Silva:** meio,  
**Gustavo Akira Uekita:** E eh sabe aquele aquele aquela hora que eles falam assim:  
**Luiz Morais:** Ah, o tá assim horrô,  
**Gustavo Akira Uekita:** "Vendem, vendemos peças separadamente?  
**Luiz Morais:** mano.  
**Thiago Lobo Da Silva:** mano. Bizarro.  
   
 

### 00:11:41

   
**Thiago Lobo Da Silva:** Tipo assim, não é que os caras colocou um plásticozinho assim para você tirar e colocar, não.  
**Gustavo Akira Uekita:** Não,  
**Thiago Lobo Da Silva:** Tá aberto com os fios lá,  
**Luiz Morais:** Ixe.  
**Thiago Lobo Da Silva:** mano.  
**Gustavo Akira Uekita:** F tá mesmo.  
**Luiz Morais:** É porque carro também subiu, né? E aí o povo criou essa é o quid  
**Gustavo Akira Uekita:** Um quid tá 70.000.  
**Thiago Lobo Da Silva:** É. Aí é um Corolla,  
**Gustavo Akira Uekita:** Um quid era um carro.  
**Luiz Morais:** tá 70.000. Antigamente 70.000 Era era ó,  
**Gustavo Akira Uekita:** OK.  
**Thiago Lobo Da Silva:** pô.  
**Luiz Morais:** eu comprei o Sport por 69 lá atrás e hoje tá uns 100,  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** quase 120, né?  
**Gustavo Akira Uekita:** 120.  
**Luiz Morais:** É 120.  
**Gustavo Akira Uekita:** Eu acho que é esporte é um export do ano  
**Luiz Morais:** Você é doido.  
**Gustavo Akira Uekita:** com com uma 0 km deve tá um 120, 110,  
**Luiz Morais:** Eu já acabei pagando mais de 100 ainda porque foi carta de consórcio.  
   
 

### 00:12:18

   
**Gustavo Akira Uekita:** dependendo da onde é.  
**Luiz Morais:** E aí assim eu mudei um pouco a questão do gosto de carro.  
**Gustavo Akira Uekita:** Nossa.  
**Luiz Morais:** Eu gosto mais de ver, de brincar, mas eu fiz a conta, ó, paguei mais de 100.000. Aí quando eu vendi, vendi 40 e poucos miles. Perdi 60.000. Falei:  
**Thiago Lobo Da Silva:** Eita,  
**Luiz Morais:** "Você é doido". Aí eu mudei a minha minha ideia.  
**Thiago Lobo Da Silva:** Tá.  
**Luiz Morais:** Agora, agora eu gosto mais de algo mais assim, carro de 5 anos para lá e para pegar o e investir em alguma coisa,  
**Thiago Lobo Da Silva:** Uhum.  
**Luiz Morais:** ter um sítio, investir em água, comprar uns uns coisas,  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** uns bichinho.  
**Gustavo Akira Uekita:** eh, tem que tomar, tem que tomar cuidado com o carro  
**Luiz Morais:** E aí eu eu isso porque eu disse:  
**Gustavo Akira Uekita:** dois.  
**Luiz Morais:** "É doido, ó, 60.000 eu perdi no carro e foi uma janela assim de uns 4 anos. Eu perdi 60.000 a mesma janela de 4 anos,  
   
 

### 00:13:00

   
**Luiz Morais:** meu avô morreu lá na pandemia, eu comprei um sítio e aí eu foi exatamente o contrário, foi baratinho que eu tava assim cateado sí tudo só.  
**Gustavo Akira Uekita:** Tudo  
**Luiz Morais:** Eu comprei por 40 e pouco, depois comprei uma parte vizinha e fui comprando.  
**Gustavo Akira Uekita:** quebrado.  
**Luiz Morais:** No final de contas eu botei uns 100. Ele já vale hoje uns mais 200 só ele, entendeu?  
**Thiago Lobo Da Silva:** Mhm.  
**Luiz Morais:** Então rapaz, eu quero brincar mais com carro, não vou brincar com o imóvel.  
**Thiago Lobo Da Silva:** É, não,  
**Gustavo Akira Uekita:** Carro é realização pessoal.  
**Thiago Lobo Da Silva:** carro.  
**Gustavo Akira Uekita:** Para mim carro para mim é mais,  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** se você gosta é mais realização.  
**Thiago Lobo Da Silva:** É,  
**Luiz Morais:** é,  
**Gustavo Akira Uekita:** Eh, investimento não. Para mim carro é tipo gasto.  
**Luiz Morais:** é carro gasto.  
**Gustavo Akira Uekita:** Tu IPVA.  
**Luiz Morais:** Gasto. É, não é pouco.  
**Gustavo Akira Uekita:** IPVA, licenciamento, manutenção,  
**Thiago Lobo Da Silva:** seguro.  
**Gustavo Akira Uekita:** seguro, cara. Manutenção de uns carros aí,  
   
 

### 00:13:47

   
**Luiz Morais:** A de 1 a 2.000,  
**Gustavo Akira Uekita:** pelo amor de Deus.  
**Luiz Morais:** carro assim de carro de 100 120.000, Ele você perde todo mês nele,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** todo mês de 1 a 2000.  
**Gustavo Akira Uekita:** é por aí.  
**Thiago Lobo Da Silva:** Caraca,  
**Luiz Morais:** Sim. Carro quase popular de 120.000, né?  
**Thiago Lobo Da Silva:** hoje eu eu tenho um HB20 e,  
**Gustavo Akira Uekita:** e  
**Thiago Lobo Da Silva:** cara,  
**Luiz Morais:** É legal.  
**Thiago Lobo Da Silva:** não penso em trocar porque a manutenção dele é OK.  
**Gustavo Akira Uekita:** é o  
**Thiago Lobo Da Silva:** Eh, tá, tá pago.  
**Gustavo Akira Uekita:** quê?  
**Thiago Lobo Da Silva:** Tipo, tem o IPVA e o seguro que pesa um pouquinho no começo do ano, mas no mais assim, trocar  
**Gustavo Akira Uekita:** Não vale, não vale a pena não,  
**Thiago Lobo Da Silva:** S.  
**Gustavo Akira Uekita:** cara. O HB20 2018 tá bem, tá tá bem. A manutenção dele não é tão cara ainda. Provavelmente não rodou ainda seus 100.000.  
   
 

### 00:14:26

   
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** 1000 também. Então deve tá tranquilo,  
**Luiz Morais:** é um to muito bom,  
**Gustavo Akira Uekita:** principalmente sim. Eh,  
**Luiz Morais:** hein?  
**Gustavo Akira Uekita:** HP20 no geral são bem OKs, eles não têm tanta manutenção. Você só tem problema se você come você não rodar muito com ele e depois depois começa a dar uns problemas. Mas se você roda mais ou menos pelo menos umas três vezes por semana,  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** não dá problema  
**Thiago Lobo Da Silva:** Aí já tá OK. É.  
**Gustavo Akira Uekita:** não.  
**Thiago Lobo Da Silva:** É isso. Muito caro. O Brasil  
**Gustavo Akira Uekita:** Ah, Brasil. Eh, eh,  
**Thiago Lobo Da Silva:** é  
**Gustavo Akira Uekita:** como o professor falava, as coisas não estão caras, nós que é pobre.  
**Thiago Lobo Da Silva:** uma boa fala essa. Bora lá, pessoal. Acho que só a gente mesmo, né?  
**Gustavo Akira Uekita:** Vai lá.  
**Thiago Lobo Da Silva:** Com certeza.  
**Luiz Morais:** Eu  
**Thiago Lobo Da Silva:** Começando aqui da direita pra esquerda.  
   
 

### 00:15:15

   
**Thiago Lobo Da Silva:** Luís  
**Luiz Morais:** mandei para Don uma,  
**Thiago Lobo Da Silva:** Угуm.  
**Luiz Morais:** só não lembro qual foi aí adicionar aquela só do do adicionar o aquelas configes do catálogo aí no em documents. Eh, essas que estão em blocket, na verdade elas estão finalizadas, tá? esperando essa essa aí do bem. Eu eu criei ficou clone,  
**Thiago Lobo Da Silva:** Угуm.  
**Luiz Morais:** ó o clone ficou fixo o clone. Depois eu vou apagar essa embaixo aí que é renomear o lapid para low application id me para produção como lapid em biometria e documentoscopia, mas lá no microcesso pro kit o Aurélio pediu para renomear para não usar  
**Gustavo Akira Uekita:** Abre isso.  
**Luiz Morais:** eh abregações. Eu pensei que já era canônico lá até, mas enfim.  
**Gustavo Akira Uekita:** É canônico, tá? Só para,  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** só para falar assim, é canônico, só que o Aurélio fala que assim, a gente falar tá tudo bem, o problema é na aplicação.  
**Luiz Morais:** aham, boa. E então vou vou fazer, na verdade, eu tava fazendo essa padronização do ícone do fluxo e aí como durante o review dessas outras aí surgiu essa questão do rename, eu abri essa outra tescou fazer ela rápida aqui para fazer esse rename, subir esses PRs aí e voltar para essa padronização do item.  
   
 

### 00:16:40

   
**Luiz Morais:** Além disso, eu subi esse outro PR, criei esse outro aí do que está em COD review, que é criar o agentes MD para padronizar o desenvolvimento de agentes do Open Code. Esse agente MD é um arquivo principal de regras do Open Code.  
**Thiago Lobo Da Silva:** Legal.  
**Luiz Morais:** A gente bate barra init, aí ele procura o barra programa e, né?  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** E aí eu subi porque ele ajuda os agentes a ficarem mais eficientes até o próprio BCO. Aí a gente pode ir melhorando ele juntos da minha parte.  
**Thiago Lobo Da Silva:** Show de bola.  
**Luiz Morais:** Isso.  
**Thiago Lobo Da Silva:** Beleza. Acabei de ver o seu per. Vamos lá. Aira.  
**Gustavo Akira Uekita:** Eh, eh, da minha parte eu tô adicionando a chamada de relation de lap para document. Eh,  
**Thiago Lobo Da Silva:** Ч.  
**Gustavo Akira Uekita:** de biometria já foi. Agora eu vou fazer a parte de documentoscopia. Eh, ele tá agora em progress de novo, né? É uma tarefa de duas partes. Eu já tô também em relação aos testes da CAF, eu já tô configurando todos os os end points pra gente bater na CAF stage.  
   
 

### 00:17:52

   
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** Só que enquanto a gente não tiver definições em relação a o OCR, se vai entrar na V0 ou não, a gente não pode dar como pronta CAF, né? Mas eu vou eu já vou fazer o documento de testes em stag, já já configurei todos os MOCs. Então, nesse sentido já tá tudo OK. Eh, a gente tem alguns outros pontos de paz dele, como eh tava falando o Thiago antes da da própria do próprio começo da Daisy, mas do board é isso, pessoal. também tô dando uma desacelerada que eu semana que vem eu não tô aqui.  
**Thiago Lobo Da Silva:** Não, não. Show de bola.  
**Luiz Morais:** A partir de segunda que você fez de férias. Eita. Então, hoje é o hoje é o último dia.  
**Gustavo Akira Uekita:** Isso  
**Luiz Morais:** Se deu bem, hein? feriado aí  
**Thiago Lobo Da Silva:** É, foi  
**Gustavo Akira Uekita:** eu eu deixei para vocês também um documento explicando todas as iniciativas que eu tenho conhecimento,  
**Luiz Morais:** com  
**Thiago Lobo Da Silva:** esperto.  
**Gustavo Akira Uekita:** todas as partes que vocês vão ter que dar, provavelmente dar apoio eventual também escrever todas as questões de chamados que a gente tem aberto componentes, erros conhecidos, tudo tá lá dentro do que eu compartilhei com vocês, tá?  
   
 

### 00:19:05

   
**Thiago Lobo Da Silva:** Show de bola. Valeu aqui por  
**Luiz Morais:** mandou por e-mail, compartilha  
**Gustavo Akira Uekita:** Isso é, tá por aí.  
**Thiago Lobo Da Silva:** e-mail.  
**Luiz Morais:** M.  
**Thiago Lobo Da Silva:** Boa. Eh, essa parametrizar o ícone já avancei bastante, tá muito próximo do que a Érica desenhou. Acredito que hoje eu preciso só dar um um pô aqui porque acho que Gabriel subiu alguma coisa ontem de novo no Trash Apps, né? Aí, eu só preciso dar um um merge aqui, mas acho que hoje eu já consigo abrir o PR sim desse cara aí, sem qualquer impedimento também. Ah, pós dele tem um PR aberto lá no no interest, né, do Samuel.  
**Gustavo Akira Uekita:** É, é, é um pne um pouquinho complicado porque assim, gente, eh, estão subindo 60 miners, não,  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** 60 é 60 miners do Microsoft to Kit. Eh, assim, eu não gosto muito de fazer eh deploys de subida de versão de de biblioteca junto com uma versão nova. junto com alguma coisa nova. Acho que cria muito problema. E além do mais pode ser que não seja nem culpa da própria implementação nova e seja culpa de de da Lib.  
   
 

### 00:20:33

   
**Thiago Lobo Da Silva:** Дали  
**Gustavo Akira Uekita:** Então,  
**Thiago Lobo Da Silva:** Пила.  
**Gustavo Akira Uekita:** 60 minors é muita coisa. Pode ser minor, pode ser minor, mas assim ainda é muita coisa. Ele foi da 2.10 que a gente tava para  
**Luiz Morais:** Foi da 10 74.  
**Gustavo Akira Uekita:** 74. É bastante coisa. O que que eu recomendaria? Então, é uma opinião minha. Eh, deixa em stage por um tempo, vamos analisar todos os impactos possíveis. Eh, vamos verificar isso. Se eles quiserem mesmo fazer esse deploy em uma parte só, porque querendo ou não, poderia ser dividido em duas partes, poderia ser dividido até em três fases. Podia ser uma primeira fase fazendo sem o Microservice to kit, fazendo via um post normal,  
**Thiago Lobo Da Silva:** Ne.  
**Gustavo Akira Uekita:** sem problema.  
**Thiago Lobo Da Silva:** Ja.  
**Gustavo Akira Uekita:** A gente colocava isso em produção mais rápido possível por causa que é um bug para e bug para f também. autoequity, autofim. E isso causam alguns problemas,  
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** desde cobranças duplicadas até mesmo questões de eh desempenho da própria aplicação, mas ao mesmo tempo, se eles quiserem, porventura ser o perfeito logo de cara, a gente vai ter que demandar um tempo a mais pra gente avaliar,  
   
 

### 00:22:00

   
**Gustavo Akira Uekita:** porque assim, subir 10 miners é uma coisa coisa subir 60 é outra.  
**Thiago Lobo Da Silva:** Nossa, é muita coisa, gente.  
**Gustavo Akira Uekita:** Tem tanto change log nessa 60 que eu nem sei como eu leria. Eh,  
**Thiago Lobo Da Silva:** Não é mandar fazer um resumo no no cloud  
**Gustavo Akira Uekita:** sendo bem sincero.  
**Thiago Lobo Da Silva:** aí.  
**Gustavo Akira Uekita:** E olhe lá, hein, você não se perde o caminho. Então, e essa questão da ds dois converse com pessoal de componentes, conversa com Samuel, explica os nossos pontos,  
**Luiz Morais:** É, vou conversar.  
**Gustavo Akira Uekita:** explica  
**Luiz Morais:** tava vendo a descrição do PR aqui,  
**Gustavo Akira Uekita:** os  
**Luiz Morais:** mas não dá  
**Gustavo Akira Uekita:** não dá pra gente simplesmente aprovar com todos esses riscos  
**Luiz Morais:** Ah.  
**Gustavo Akira Uekita:** envolvidos, né? Tipo, eh, eu entendo, eu super entendo, eles quiserem, eles quiseram fazer do melhor jeito possível com as melhores práticas que a gente hoje em dia tá tendo, mas eu acho que deixar tanto risco para uma aplicação tão ehal que é trusth, eh traz alguns problemas, principalmente em relação à estabilidade das nossas esteiras. Por exemplo,  
   
 

### 00:23:14

   
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** ontem a gente parou benefícios  
**Luiz Morais:** ficou muito a versão, não ficou muito motivo de ter subido a versão aqui, só basicamente citou. Então vou perguntar lá para ver se a gente consegue mensurar algum impacto.  
**Thiago Lobo Da Silva:** É, ele marcou a gente numa trade lá hoje de novo. Aí a gente comenta sobre isso.  
**Gustavo Akira Uekita:** É, mas eh perfeito puação, ô Thaago, se vocês quiser se vocês quiserem, vocês podem já começar a conversar com o pessoal. Eh, eu só não vou entrar,  
**Thiago Lobo Da Silva:** Com certeza.  
**Gustavo Akira Uekita:** eu só não vou entrar muito na conversa porque tá de férias, aí eu acho que sai sai um pouco do foco,  
**Thiago Lobo Da Silva:** Não,  
**Gustavo Akira Uekita:** né?  
**Thiago Lobo Da Silva:** fica tranquilo.  
**Gustavo Akira Uekita:** H post daily que eu tenho, pessoal, document, a gente tá com um, a gente tá com P errado lá em document, então as migrations não estão sendo executadas. Isso desde 2024. Então eu acho que nenhuma migration rodou até hoje. Graças a Deus a gente não fez nenhuma mudança de banco. A única mudança de banco foi a que a Fábi Casagrande fez nos nas últimas duas, eu acho que na semana retrasada.  
   
 

### 00:24:25

   
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** Eh, e isso meio que ligou o alerta pra gente que não tá rodando. Por que não tá rodando? Porque o PEF tá errado, tá como br.com.trtrtrust. tá apontando para trust em vez de apontar para document, pro package de document. Isso faz com que o a migration não rode porque não vai ter log, ela não vai encontrar, vai dar erro. Eu vou criar uma uma atividade para isso, pra gente fazer esse fix. Eh, mas essa iniciativa de do pessoal de benefícios, né, que é o pessoal lá da Fabi Casagrange, Zaca, etc., é para fazer pesquisas de documentoscopia, tá, pessoal? Eles querem pegar documentos que passaram por documentoscopia a 180 dias no máximo. Isso para isentar, eu acho que pessoas de fazerem documentoscopia. É alguma coisa nesse sentido. Não fiquem preocupados em relação à questão de fraude, por causa que o pessoal de fraude já está ciente desse dessa iniciativa. Então, tá tudo bem. Eh, mesmo sendo um pouco estranho, mas tá tudo bem. Eh, no mais, eu coloquei algumas coisas para vocês reverem lá no documento.  
   
 

### 00:25:47

   
**Gustavo Akira Uekita:** Sei que o documento ficou bem  
**Luiz Morais:** Eh, desculpa aqui antes de ir a seguir esse assunto,  
**Gustavo Akira Uekita:** pequeno.  
**Luiz Morais:** essa isso aí que o pessoal eh chamou, eles só conversaram uma conversa que foi ventilada ou já foi alguma tesque,  
**Gustavo Akira Uekita:** O quê?  
**Luiz Morais:** alguma coisa sobre isso que tava falando aí?  
**Gustavo Akira Uekita:** Do quê?  
**Luiz Morais:** Desculpa que eu tava até ouvindo a mensagem do do Henrique aqui administrar o assunto. Eh, tava falando aí que o pessoal pediram tr documents aí para não ter que fazer refazer a documentoscopia. Isso aí foi só uma conversa mesmo ou vai ter que fazer alguma tese que tem um tio Du? Tem algum tio Du?  
**Gustavo Akira Uekita:** Tem o tem o nosso de fazer a tesque que eu ac que de mong  
**Luiz Morais:** Ah, voltou, né?  
**Gustavo Akira Uekita:** de para rodar migration certinho por causa senão ela tá pegando eh a migration não tá rodando, né? Por causa que ela tá apontando para um package que não  
**Luiz Morais:** Não, eu falo aquele depois disso você falou que o pessoal tava querendo,  
**Gustavo Akira Uekita:** existe.  
**Luiz Morais:** se eu não me engano, ler alguma coisa de document, os últimos documentos mais já foi feito,  
   
 

### 00:26:48

   
**Gustavo Akira Uekita:** Ah, não, eles já fizeram as mudanças.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** Então é só,  
**Gustavo Akira Uekita:** a gente a gente só tá fazendo com que as migration sejam rodadas para criar os  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** índices por causa que tá sem índice agora as pesquisas e tá  
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** com uma demora de bem grande,  
**Luiz Morais:** Então é só do Então as duas coisas tem relação e o du é só do índice,  
**Gustavo Akira Uekita:** fica inviável.  
**Luiz Morais:** né? Massa.  
**Gustavo Akira Uekita:** Isso não,  
**Luiz Morais:** Na na tes que tu já colocou o a referência aí do PEF ou não?  
**Gustavo Akira Uekita:** eu já vou eu eu vou criar tes que eu vou colocar toda referência de PF,  
**Luiz Morais:** Да.  
**Gustavo Akira Uekita:** eu vou colocar todas as questões para deixar tudo certinho para vocês. Ã, tem uma evolução futura que o Eduardo Costa pediu para m pra gente fazer, mas isso daí eu vou deixar em outra test, vai ser evolução. Pessoal tá precisando disso agora. Eu é como a gente fala, a gente faz, a gente faz funcionar primeiro, depois a gente melhora, eh, por causa que ele quer que a gente faça uma uma um action anterior, fazer a parte de migration, depois fazer um steps em steps, né, diferente do que a gente faz em trusth, que a gente faz isso num step, só que aí são é faseado esse step, mas isso daí é outra questão.  
   
 

### 00:28:00

   
**Gustavo Akira Uekita:** Não é outro, é outro assunto. É uma evolução que o Eduardo Costa nos falou para fazer e eu vou deixar votado.  
**Luiz Morais:** Aham.  
**Gustavo Akira Uekita:** Beleza?  
**Luiz Morais:** Já vai criar tesca aí  
**Gustavo Akira Uekita:** Uhum. É isso.  
**Luiz Morais:** também.  
**Gustavo Akira Uekita:** Eu vou criando as testes. Eh, sintam-se à vontade também para criar testes que vocês queiram, porque vocês têm visibilidade que vai ser uma melhoria possível para trust. Eh, isso é importante, tá? Eh, a gente é uma squad que basicamente muito das atividades vem da gente.  
**Thiago Lobo Da Silva:** Угуm.  
**Luiz Morais:** Угу.  
**Gustavo Akira Uekita:** Vocês vão perceber que muita tarefa é que foi eu, Gabriel, o Luiz mesmo, escreveu muita tarefa já. Então, a gente a gente é uma squad que gosta de escrever tarefas por causa que a gente vê evolução na própria, na própria aplicação. Eh, vejam o documento e me falem se ficou alguma dúvida, tá? Aproveitem que eu ainda tô ainda tô hoje aqui o dia inteiro. Eh, no mais, eu acho que eu acho que não vai ter mais nenhum problema, pessoal.  
   
 

### 00:29:04

   
**Gustavo Akira Uekita:** Eh, sendo bem sincero, depois depois disso a gente só tem a questão que biometria ainda não voltou pro patamar anterior. Tecnicamente ele tá ainda rodando entre 70% de conclusão, 80, que não era o patamar anterior. Patamar anterior era de 86 para 90, 90, 86 para 90, 90, 95. Tá?  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** Essa é normalmente as variações que a gente tinha. Eh, ainda tá um pouquinho menor. Eu fiz alguns gráficos adicionais para vocês para ficar um pouquinho mais fácil de visualizar o tipo de erro, quais são os erros que estão acontecendo lá em Biometric Zap para caso vocês precisem fazer alguma investigação, ser mais fácil. Tá lá no dashboard, é o último gráfico criado. Lá lá vai ter tanto o status quanto o code que tá que do erro lá da Laum.  
**Luiz Morais:** no dashboard de  
**Gustavo Akira Uekita:** Erros em biometric Z. É, o último gráfico é um gráfico de pizza e detalhando qual o tipo de o error code status que aconteceram na última hora junto com o número de  
**Thiago Lobo Da Silva:** О.  
**Gustavo Akira Uekita:** erros. Isso deve facilitar para vocês fazerem as análises.  
   
 

### 00:30:21

   
**Luiz Morais:** Esse aqui erro de captura por códigos está massa.  
**Gustavo Akira Uekita:** Isso, isso deve facilitar para vocês. Eh, acho que vocês têm a parte de erros da lav, né? O catálogo de erros da L. Se não tiverem, eu eu tiro um print e mando para  
**Luiz Morais:** Não,  
**Gustavo Akira Uekita:** vocês.  
**Luiz Morais:** se eu puder aí se eu não lembro,  
**Gustavo Akira Uekita:** Eu e eu tiro um print e mando para vocês.  
**Luiz Morais:** não lembro que eu anotei.  
**Gustavo Akira Uekita:** Eh, eu acho que tem lá em core companyte, se tiver eu mar com vocês dois, mas eh no geral é isso. Eu tô já criando toda uma gama para vocês ficarem tranquilos em relação à análise. Tô tentando fazer uma qualidade de vida melhor para vocês, porque ontem eu percebi que a gente não tem nada do front. É tipo nada é nada. Nossa senhora,  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** como foi, como foi chato de fazer trouble  
**Luiz Morais:** Cara,  
**Gustavo Akira Uekita:** shot.  
**Luiz Morais:** agora tô mais preocupado com o questão do app, mas o app pessoal de compon lá ele toca, né?  
**Gustavo Akira Uekita:** Ah, eles eles tocam.  
   
 

### 00:31:26

   
**Luiz Morais:** Porque  
**Gustavo Akira Uekita:** Se tiver alguma coisa que não se é assim, se não for implantação, se for se foi implantação de coisa nova, é nós,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** tipo as coisas.  
**Luiz Morais:** Eu nem configurei esse ambiente aqui ainda, tá focando mais nos outros  
**Gustavo Akira Uekita:** Putz.  
**Luiz Morais:** aqui.  
**Gustavo Akira Uekita:** Eh, eu acho que ninguém aqui de mim eu tenho isso configurado.  
**Luiz Morais:** Só tu Thaago não configurou ainda,  
**Gustavo Akira Uekita:** Então,  
**Luiz Morais:** né, o app, né, ambiente do  
**Thiago Lobo Da Silva:** Não.  
**Gustavo Akira Uekita:** tá.  
**Luiz Morais:** appro  
**Gustavo Akira Uekita:** Então, o seguinte, se tem algum problema em app, fala pro time de components mesmo e fala pro Gabriel se virar.  
**Luiz Morais:** Primeiro pede a Deus para não Eh,  
**Gustavo Akira Uekita:** O Gabriel e o Samuel já instruí como faz, como tem tudo lá. Se tiver algum problema em app, conversa com eles. Eh, mas no geral, pessoal, não é tão diferente do que a gente tem em biometria web. Eh, só o ambiente mesmo que é diferente, etc. Mas os padrões são os mesmos. Ã, tem uma diferençazinha que em vez de vir uma biometria já criada pro componente, o componente em si já cria a biometria, seguindo possivelmente um um padrão futuro, tá?  
   
 

### 00:32:36

   
**Gustavo Akira Uekita:** que eu tava conversando com o pessoal, eu acho que a gente no futuro pode ser que os componentes criem toda a parte de biometria pro pro externo, né? Ou seja, nós o próprio fluxo não saber disso.  
**Luiz Morais:** Hum. Eu só mandar o lápis e aí voltar com o lápis.  
**Gustavo Akira Uekita:** Exato. Só ter aí a gente faz toda o gerenciamento disso por causa que fica mais simples. A BU não precisa ficar sabendo, ah, esse Bio aqui não, ele manda a LAP pra gente. A LAP já vai ser o nosso identificador. Isso já isso facilitaria os fluxos,  
**Luiz Morais:** Ма  
**Gustavo Akira Uekita:** isso deixaria mais fácil de pesquisas também. Eh, mas isso é futuro, tá, pessoal? Isso daí é implementação futura, ideias futuras, eh, seria muito interessante, mas por enquanto não tem nada concreto em nenhuma iniciativa. A gente ainda tem outras migrações para fazer, tá, pessoal? A gente tem questões de, por exemplo, Hermes. Hermes também é uma coisa que a gente tem que mirar. Não dá para ficar no Hermes para sempre. A gente tem a Iris, que é a nova plataforma, a gente tem que migrar para Iris depois.  
   
 

### 00:33:40

   
**Gustavo Akira Uekita:** Isso que é três, eu acho que é três ou Q4. Mas assim, isso são coisas que estão anotadas, que possivelmente no futuro a gente vai ter que fazer. Eh, tendo, dando visibilidade para agora, que dois vai ser basicamente documentoscopia,  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** o segundo fornecedor, né, que seria certo, comprovante de renda e residência, as telas, né, além do que a gente já tá terminando em Q1, ã, possivelmente o OCR, tá? Se for aprovado, você da CAF e migração dos  
**Luiz Morais:** É mais o próximo aprovado.  
**Gustavo Akira Uekita:** componentes. É muito provável que seja imigração dos componentes. Imigração dos componentes de Trust Apps pro para serem widgets dentro de custom journal. Customer journal orquestração lá pessoal lá de Lap. Tanto que quem tá cuidando disso é o Mateus Alcovo. Eh, ele é um senior de front para quem não conhece. Mateus,  
**Luiz Morais:** Mateus. Mateus.  
**Gustavo Akira Uekita:** Mateus é o c\* ajudou para caramba já.  
**Luiz Morais:** Ele essa primeira primeira coisa de ele postou um vídeo um dia desse,  
   
 

### 00:34:52

   
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** até salvei aqui. É esse cara, né, que postou um vídeo que terminou a primeira jornada e  
**Gustavo Akira Uekita:** isso é Mateus Alc.  
**Luiz Morais:** tal.  
**Gustavo Akira Uekita:** Ele ele é ele mais ou menos cuida das questões de frontente da Creditos desde da saída do PNG. Eh, nossa, nossa. Eu acho que você tem um cara que não tá aqui faz muito tempo agora.  
**Luiz Morais:** PG bem bem  
**Gustavo Akira Uekita:** Nossa Senhora.  
**Luiz Morais:** original.  
**Gustavo Akira Uekita:** Não é, é que ele era ele era ele era príncipe. Me focava em fronte. Tanto que ele que fez as a estrutura que a gente tem hoje de frontes, que é a monorrapo, é dele, ele que criou, etc. Cara,  
**Luiz Morais:** Угуm.  
**Gustavo Akira Uekita:** faz tempo que esse daí faz tempo puxei do baú. Mas assim, é isso, pessoal. T2 vai ser basicamente foco em documentoscopia, migração dos componentes e adequações paraa nova esteira de auto equity. É isso.  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** Isso vai ser Q2 de trust.  
   
 

### 00:36:03

   
**Gustavo Akira Uekita:** Q3. Eu não faço a menor ideia. Pode ser íris,  
**Luiz Morais:** Você também essa questão da da  
**Gustavo Akira Uekita:** pode ser um monte de coisa. Ã,  
**Luiz Morais:** migração  
**Gustavo Akira Uekita:** tem alguns impactos, sim, mas não por agora. Por quê? Porque o que que acontece?  
**Luiz Morais:** web.  
**Gustavo Akira Uekita:** App é uma estrutura à parte.  
**Luiz Morais:** Eles não estão fazendo esse orquestrador no não.  
**Gustavo Akira Uekita:** app.  
**Luiz Morais:** É só no né?  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** Por enquanto.  
**Gustavo Akira Uekita:** eles têm o próprio adquestrador, na verdade.  
**Luiz Morais:** O app já tem aquele CMS.  
**Gustavo Akira Uekita:** Aham.  
**Luiz Morais:** Eles vão  
**Gustavo Akira Uekita:** Eles desenvolveram o CMS inteiro já. Eles terminaram o desenvolvimento do CMS.  
**Luiz Morais:** hum  
**Gustavo Akira Uekita:** Eles estão conseguindo já fazer as telas, os fluxos a partir do CMS.  
**Luiz Morais:** acabaram meio que eh replicando esse modelo do app no no web, né? Só que parece que deram uma melhorada ainda, né?  
**Gustavo Akira Uekita:** Não. Sim. é que o app ele é baseado num CRM lá de app que eles fazem via visual até até muito é muito legal depois se vocês tiverem tempinho para conversar com o time de app, mas assim eh é diferente.  
   
 

### 00:36:59

   
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** O nosso orquestrador do web é baseado em backend, backend/eventos do fronte. Eh tudo é via segment. Depois eu tenho que conversar com o Henrique sobre a nossa migração de eventos para segment barra, não só eventos de cáfica, mas também eventos do próprio frontend de verificação de melhorias, a gente conseguir emitir eventos pro mix panel, por exemplo, para ajudar a Érica. Eh, isso são evoluções de trust que a gente precisa fazer no futuro, tá, pessoal? Isso são coisas muito importantes de visibilidade e observabilidade, não só pra gente, né, como desenvolvedores, mas também pro pessoal de design, etc., para eles poderem ter uma noção de como tá indo a evolução, quais impactos teve as novas telas ou novos métodos de fazer a parte de fluxo. Então, no geral, a gente vai ter muitas evoluções em questões de nova esteira. a gente vai ter muitas evoluções em questão de adequação aos padrões daos novos padrões acreditas e também resolução de problemas antigos que eu acho que Componence  
**Luiz Morais:** Ah.  
**Gustavo Akira Uekita:** não vai conseguir pegar. Time de componentes é muito pequeno, eh, são duas pessoas, tecnicamente são dois dev.  
   
 

### 00:38:22

   
**Gustavo Akira Uekita:** Então a gente, eu acho que a gente vai ter que continuar com os verificando os monitores. Eu peço encarecidamente porque vocês de monitores durante esse meio tempo que eu estou fora. Eh, como por exemplo, os incidentes de anteontem, hoje e ontem foram identificados pela gente. Tenho orgulho que os nossos monitores pelo menos pegaram, mas eh ao mesmo tempo fico preocupado que time de componentes não consegue ficar  
**Thiago Lobo Da Silva:** Ja.  
**Gustavo Akira Uekita:** olhando. É, querer ou não, essa parte devia ser como de components, mas eu acho que eles não têm capacity para isso e normal, né? Tem contracts, tem trust, tem contract, trust, user assets, tem n tem nuts que são que componentes faz manutenção. Eh, então fiquem de olho nos monitores. Eu anotei os principais monitores para vocês ficarem de olho lá no documento. Eu alonguei um pouquinho essa posta dele para deixar tudo redondo para vocês.  
**Luiz Morais:** Ótimo.  
**Gustavo Akira Uekita:** Eh, para para quando eu sair de férias. Alguma pergunta, pessoal?  
**Luiz Morais:** Mas por enquanto não, vou dar uma olhada no teu documento aqui. Na verdade, eu vou tentar subir logo essas tescas para não subir muito à tarde de sexta-feira.  
   
 

### 00:39:43

   
**Luiz Morais:** Assim que acabar aqui, eu vou dar uma lida bem mais profunda aqui na tua tesca.  
**Gustavo Akira Uekita:** Eu  
**Luiz Morais:** E aí, qualquer dúvida, vou perguntando. Sei sego tem agora. Tem uma dúvida mesmo que eu acabei não perguntando. É quanto tempo mesmo tua dois dias,  
**Gustavo Akira Uekita:** vou ficar do dia 6 até o dia 20.  
**Luiz Morais:** três dias.  
**Gustavo Akira Uekita:** Eu eu fico do 6 ao 26. Então eu tô de volta dia 27 de  
**Luiz Morais:** Não tá saindo som. Ah,  
**Gustavo Akira Uekita:** abril.  
**Luiz Morais:** não tá saindo o som. Não sei se é só aqui.  
**Gustavo Akira Uekita:** Alô, alô, tá me ouvindo?  
**Luiz Morais:** Nada.  
**Thiago Lobo Da Silva:** Uhum.  
**Luiz Morais:** Tá escutando,  
**Thiago Lobo Da Silva:** Eu tô tô ouvindo os  
**Luiz Morais:** Thaago? Ah, então acho que é para mim. Thaago tá falando.  
**Gustavo Akira Uekita:** É,  
**Thiago Lobo Da Silva:** dois.  
**Luiz Morais:** Eu não tô ouvindo também nada.  
**Gustavo Akira Uekita:** é, eu acho que o L ficou sem som. Bugs do Mac acontece  
**Luiz Morais:** É, ele puxou pro para algum Bluetooth aqui sem querer.  
   
 

### 00:40:35

   
**Gustavo Akira Uekita:** bastante.  
**Luiz Morais:** Gente, já desliguei.  
**Gustavo Akira Uekita:** Então é o seguinte, Lu. Eu volto dia 27 de abril, eu fico do dia 6 até o dia 26. São 20 dias de férias. Eh, vem de 10 dias com todo ser humano normal, graninha. Mas assim, eu volto dia 27. Não deve explodir nada, pessoal. Depois dessas dois incidentes com Serasa. Eu acho que o Serasa vai ficar de olho porque eles não são nem malucos de ficar dando problema toda  
**Luiz Morais:** Угу.  
**Gustavo Akira Uekita:** hora. A gente já deu muita ameaça neles para eles eles darem problema. Eu espero, tá, pessoal, sendo bem sincera, se tiver qualquer problema com Sera, eu não sei se vocês estão no grupo com Serasa do WhatsApp, mas a gente tem tanto grupo do WhatsApp com Serasa quanto vocês podem enviar e-mail. Eu deixei o e-mail do Serasa nos monitores para vocês mandarem e abrir  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** o abrir chamado para eles. Eh, não esqueçam da Único, por favor, não esqueçam da Único.  
   
 

### 00:41:49

   
**Gustavo Akira Uekita:** O único, eu esperava que eu saísse de férias depois que a gente implementasse a único, mas eh aparentemente não. Então, a único tá em questões de decisioning. Ã, falem com o Henrique sobre isso depois. Eh, no mais, eu acho que eu não tenho mais nenhum ponto para lembrar vocês. Eu acho que é só isso. É só tudo isso, na verdade, né? Chegou e-mail para vocês? Tô  
**Luiz Morais:** Pegou, eu abri  
**Gustavo Akira Uekita:** boa,  
**Luiz Morais:** aqui.  
**Thiago Lobo Da Silva:** Го.  
**Gustavo Akira Uekita:** boa, boa. E  
**Luiz Morais:** Ótimo. Bastante completo. naquela pegada lá, pouco texto falando  
**Gustavo Akira Uekita:** é é pouco o texto,  
**Luiz Morais:** muito.  
**Gustavo Akira Uekita:** pessoal. Eh, para mim o esse esse esse documento é para vocês bater o olho e saber o que tá  
**Luiz Morais:** Tá perfeito.  
**Gustavo Akira Uekita:** acontecendo.  
**Luiz Morais:** Objetivo.  
**Gustavo Akira Uekita:** Não é para vocês eh não é para vocês ficarem lendo muitas horas. Não é um documento de técnico, é um documento mesmo meu.  
   
 

### 00:43:03

   
**Gustavo Akira Uekita:** Ninguém pediu para eu fazer isso, mas eu fiz porque preocupação com o time, né? bem-estar de vocês. Eh, eu acho que é importante vocês estarem cientes de tudo que tá acontecendo. E, por favor, se vierem com papo de web viw, tentem bloquear, tentem. Eh, eu sei que não vai ser possível na maioria das vezes, mas tentem. Boa, pessoal.  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** Eh, qualquer dúvida me chamem. Eu acho que a gente tem uma agenda ainda hoje que é o acordo do time.  
**Luiz Morais:** É, tomara,  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** já adiaram tanto que eu já vou entrar de férias.  
**Thiago Lobo Da Silva:** Ne. Ne.  
**Luiz Morais:** Quase o último.  
**Gustavo Akira Uekita:** Assim,  
**Luiz Morais:** Oh.  
**Gustavo Akira Uekita:** pessoal, já pode colocar ali. Eu já tô quase colocando ali, ó, prefere. Mas assim, eu já qualquer dúvida, qualquer coisa que vocês quiserem me perguntar, etc., Eu também tô à disposição. Se precisarem muito de mim, tenho.  
   
 

### 00:44:11

   
**Gustavo Akira Uekita:** Vocês têm meu WhatsApp, mas assim, precisa muito assim, tipo,  
**Thiago Lobo Da Silva:** Não.  
**Gustavo Akira Uekita:** tá pegando fogo,  
**Luiz Morais:** Isso aí é quase um crime.  
**Gustavo Akira Uekita:** bicho,  
**Luiz Morais:** É um crime.  
**Gustavo Akira Uekita:** tá explodindo tudo.  
**Luiz Morais:** É um crime social.  
**Gustavo Akira Uekita:** E aí sim o pom chamou, mas eh eu acredito que não tenha nada, pessoal. As nossas aplicações são bem estáveis. maioria das vezes a gente não tem nem ação, a gente só ocupa, a gente só tem que mandar e-mail pro fornecedor. Eh, é meio triste até falar que a gente não tem atuação quase nenhuma em nossos incidentes, mas é isso, a gente não tem medo. Eh, a maioria dos incidentes, na verdade, nunca foram ocasionados por trust de quatro BOP,  
**Luiz Morais:** Graças a Deus.  
**Gustavo Akira Uekita:** eu acho que eu só partei de um, que foi culpa nossa.  
**Luiz Morais:** Graças a Deus. Só assim tem que ficar até meia-noite ali atuando.  
**Gustavo Akira Uekita:** Graças a Deus. Só isso. Eu acho que só aconteceu uma vez e era durante consignado.  
   
 

### 00:45:06

   
**Gustavo Akira Uekita:** Eh, de resto, nunca mais. Ó, e fiquem tranquilos, a gente não é o time de cartões, então a gente não vai trabalhar sábado e domingo.  
**Luiz Morais:** Parece que lá tá puxado,  
**Gustavo Akira Uekita:** Time de cartões é os bicho.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Falar para você que a gente dá a gente dá sorte de ser de trecho, cara. E e eu falo para vocês. E a gente é um time muito bom, a gente é um time muito independente, gosto muito de como a gente trabalha, pessoal. Tô muito feliz com o time e tenho certeza que vocês vão mandar muito bem durante minha ausência.  
**Luiz Morais:** Vamos segurar as pontas aqui. Time completo, mas tem que tem que tem que enfrentar,  
**Gustavo Akira Uekita:** Que isso,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Luiz? F o segundo mais vel trust. Vamos lá, pô.  
**Luiz Morais:** Eh  
**Gustavo Akira Uekita:** Que brincadeira, né? Com certeza que vocês não conta.  
**Luiz Morais:** Ah.  
**Gustavo Akira Uekita:** Nunca rola nada em Trush. Vocês viram? A gente teve um BOPE no tempo que o Thigo tá aqui, no tempo que o Luís tá aqui, teve só dois BOP e os dois foi culpa do Serasa.  
**Luiz Morais:** É, graças a  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** Deus.  
**Gustavo Akira Uekita:** eh, Bobing Trust, gente, é muito raro. Eh,  
**Luiz Morais:** Tá bem, tá bem acontece,  
**Gustavo Akira Uekita:** não, também quando acontece para metade acreditos,  
**Luiz Morais:** hein?  
**Gustavo Akira Uekita:** mas é raro. Eh, tentem eh, toda vez, se tiverem alguma dúvida sobre document, mandem mensagem pro Eduard Costa. Ele tem um contexto muito bom de document. Eh, tendo qualquer dúvida sobre contexto e fluxos, mandem mensagem para Aurélio, eh, que eu acho que tá mais fácil que Rodolfo hoje em dia. Rodolfo tá Rodolfo tá mais difícil que tudo, porque tem entrega semana que vem, se eu não me engano, ou era essa semana, eu não lembro. tinha alguma entrega em algum desses dias aí para user assets, então ele tava bem enrolado. Na verdade tá tendo muita entrega em user assids, então tá muito rolado mesmo lá. Eh, ah, no geral é isso, pessoal. Não tem mais nada.  
**Thiago Lobo Da Silva:** Bom almoço pessoal, boas férias, querido.  
   
 

### A transcrição foi encerrada após 00:47:54

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr