# ð Observações  

 24 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjAzMjRUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.pg4owtpr0geo) 

  

### Resumo

O estudo da engenharia de contexto e a rápida obsolescência do conhecimento devido à IA motivaram a discussão sobre os ganhos de produtividade da inteligência artificial, que variam de 10% a mais de 300% em tarefas de engenharia, com a ressalva de que o avanço no design ainda está aquém.  
  
**Ganhos de Produtividade com IA**  
Apesar de dados internos do Google indicarem um ganho de 10% na engenharia com IA, as experiências pessoais mostraram ganhos percebidos muito maiores, como a implementação de testes de API em 20 minutos. A percepção do ganho de produtividade com IA pode variar drasticamente, com estimativas de até 300% para alguns usuários, enquanto outros podem enfrentar resultados negativos.  
  
**Automação e Agentes Especializados**  
Foi relatada a criação de um agente de IA que gerou 70 endpoints de API em 30 minutos, um trabalho que levaria 3 semanas para ser feito manualmente. Um agente customizado de Code Review, especializado em Trust e com contexto pré-configurado, foi criado e será integrado ao repositório via Pull Request.  
  
**Status das Tarefas e PI Planning**  
A implementação do endpoint de callback de análise da CAF e a verificação de assinatura do CBAC foram concluídas, e o fallback do Orquestrador em produção foi testado com sucesso. Foi definido que a documentação de produto será assumida internamente e que o PI Planning de 4 horas para o Q2 abordará Comprovante de Renda, Verify AI, e as soluções de Documentoscopia e Biometria.

### Detalhes

  - **Contexto de Engenharia e Obsolescência Tecnológica**: Luiz Morais compartilhou que tem estudado engenharia de contexto e percebeu a vasta quantidade de conteúdo, com novas informações surgindo rapidamente, o que torna o conhecimento obsoleto em pouco tempo. Gustavo Akira Uekita concordou com essa dinâmica, mencionando que a rápida obsolescência torna difícil fazer planejamentos de estudo de longo prazo, sendo mais prático estudar continuamente e fazer um resumo para Henrique. Luiz Morais comentou que seu mapa de desenvolvimento para o próximo ano já está parcialmente obsoleto, e eles precisam conversar com Henrique sobre as mudanças ([00:00:00](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.rpq24uialdo)).
  - **Visão sobre a Eficiência da IA**: Gustavo Akira Uekita informou que metade do seu mapa de desenvolvimento teve que ser ajustado, embora o tema central permaneça o mesmo. Luiz Morais mencionou ter visto um vídeo de um cofundador do Google que trouxe uma visão equilibrada sobre o futuro da IA, indicando que o ganho real de velocidade na engenharia com IA medido internamente é de cerca de 10% ([00:01:37](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.tmyqfixn8fb8)). Luiz Morais observou que a percepção de ganho é muito maior, mas existe o risco de entrar em "loops" ajudando a IA a corrigir seus próprios erros ([00:02:41](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.izovyelpr7ep)).
  - **Percepção de Ganho de Velocidade com IA**: Henrique Luiz Sousa compartilhou sua experiência na validação do Stark Bank, onde conseguiu implementar todas as integrações e testes de API em cerca de 15 a 20 minutos usando IA, o que, manualmente, levaria cerca de três dias ([00:03:57](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.grxrn918a673)). Henrique Luiz Sousa afirmou que seu ganho percebido foi muito maior do que os 10% citados anteriormente, pois conseguiu revisar a implementação em meio dia, o que faria o processo total levaria muito menos tempo. Luiz Morais concordou que a percepção de ganho é maior, estimando que para algumas pessoas que aprendem a usar a IA, o ganho pode ser de 300%, enquanto outras podem ter um resultado negativo devido à "sujeira" no código gerado pela IA, sugerindo que 10% pode ser uma média geral da empresa ([00:05:08](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.3f8obbqbuast)).
  - **Experiência Pessoal com Agentes de IA**: Luiz Morais relatou ter criado um servidor VPS (luizlab.com) e instalado agentes Open Code customizados para um projeto CRM de brincadeira. Ao modelar o banco de dados e scripts SQL e arrastar os arquivos para o prompt, a IA leu todos os scripts e criou uma API inteira, com cerca de 70 \*endpoints\*, em um único comando, o que levaria cerca de três semanas para ser produzido manualmente ([00:06:07](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.d9kftwwagkw8)). O processo levou meia hora de processamento e resultou em alguns problemas de arquitetura (controlador chamando o repositório diretamente), mas foram corrigidos com comandos de refinamento ([00:07:10](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.4zel5k6h4te7)).
  - **Utilização de IA na Área de Design**: Erika Miwa Takahama observou que o avanço da IA para design ainda não está tão desenvolvido quanto para engenharia, especialmente na prototipagem, onde ela gasta mais tempo refinando o que a IA produz ([00:07:10](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.4zel5k6h4te7)). O time utiliza a IA para tarefas como pesquisas e documentos no MIRO, mas para prototipagem o ponto de qualidade não é ideal para o uso diário. Erika Miwa Takahama expressou a preocupação de que o uso excessivo da IA possa levar à falta de criatividade e à padronização das experiências ([00:08:25](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.h8eraeij5c8s)).
  - **\*\*Atualizações sobre Tarefas Concluídas e Documentação de \*Document\*\*\***: Gustavo Akira Uekita atualizou o time sobre a conclusão da implementação do \*endpoint\* \*callback\* de análise da CAF e a adição da verificação de assinatura do \*CBAC\*. Eles informaram que o \*external controller\* já está liberado no \*Kong\* e que também estão trabalhando na documentação de \*document\* no \*Confluence\* ([00:09:20](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.fpgy6rlut17a)). A documentação visa criar um guia de integração e outras informações, pois a documentação existente era básica ([00:10:26](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.w36iog948ay)).
  - **Distribuição de Tarefas de Documentação**: Gustavo Akira Uekita perguntou a Henrique Luiz Sousa sobre a tarefa de documentação de produto relacionada à CAF. Guilherme Malinski se ofereceu para assumir a documentação de produto, alinhando-a com as duas soluções que eles irão desenvolver ([00:13:00](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.cy8yzan3c44f)). Gustavo Akira Uekita também explicou que não puxou algumas tarefas de monitoria porque o time ainda precisa das métricas e da verificação, que dependem de uma tarefa de Thiago ([00:13:53](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.3oz4lf50fyhh)).
  - **Conclusão e Evidências dos Testes de Orquestrador em Produção**: Luiz Morais concluiu a tarefa de teste de integração do Orquestrador em produção, fornecendo evidências de que o \*fallback\* está funcionando corretamente ([00:13:53](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.3oz4lf50fyhh)). A funcionalidade do orquestrador foi testada com sucesso, mostrando que quando o serviço primário (Único) não aceita tráfego, o \*fallback\* (Serasa) é ativado, e vice-versa. A \*flag\* do orquestrador está habilitada no \*dashboard\*, mas os fluxos não estão configurados para usá-lo, fazendo com que o sistema ignore a orquestração se o tráfego não for aceito ([00:15:23](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.fzixq697qk8g)).
  - **\*\*Criação de Agente Customizado de \*Code Review\*\*\***: Luiz Morais criou um agente customizado e especializado em \*Trust\* para \*Code Review\*, com modelos e informações de arquitetura pré-configuradas. Este agente tem o contexto de \*Trust\*, alucina menos e consome menos \*tokens\*. Luiz Morais abriu um \*Pull Request\* para subir o projeto para o repositório, seguindo o padrão de manter agentes especialistas dentro do próprio repositório para que sejam reconhecidos automaticamente ([00:16:50](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.wcjoajr21b5)).
  - **\*\*\*P.O. Day\* e Comunicação com o Time de \*Autofin\*\*\***: Gustavo Akira Uekita relatou que Vinícius do time de \*Autofin\* tem enviado mensagens no canal \*Risk Solutions\*, pois o time \*Trust\* ainda não possui um canal público formal. Gustavo Akira Uekita tem respondido às dúvidas técnicas, que incluem adições de \*CRCP\* (certificado de lojista da Indock) e questões sobre o serviço de \*background check\* e verificação de \*KYC\* ([00:18:13](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.3exjdtl8fop4)). Gustavo Akira Uekita solicitou que as comunicações fossem mantidas em um canal público e formalizado ([00:19:43](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.oacu1hnz82nm)).
  - **\*\*Discussão sobre \*Inner Source\* e Organização da Tribo\*\***: Gustavo Akira Uekita mencionou que há um \*Pull Request\* aberto de \*Inner Source\* para \*light benefit\* em \*document\* para que outros times possam fazer pesquisas por quem validou a documentoscopia. Henrique Luiz Sousa verificará se a tribo possui um canal formal para direcionar mensagens e evitar usar o canal de \*Risk Solution\* ([00:20:58](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.5oor5w4ijjmy)). A tribo é \*Core Component\*, o \*squad\* é \*Trust\*, e a aliança é \*Business Platform\*, que também inclui \*Data Products\* e \*Channels\* ([00:22:06](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.pg4jcfw95o4)).
  - **Planejamento e Alinhamento do Q2 (PI Planning)**: Erika Miwa Takahama informou que haverá um \*PL Planning\* de quatro horas na quinta-feira, onde o \*roadmap\* será apresentado, seguido por uma dinâmica entre \*devs\*, \*PMs\* e \*designers\* para discutir complexidade e estimativas, e o \*roadmap\* será finalizado ([00:23:13](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.x647vwikqu8b)). Gustavo Akira Uekita revisou o \*roadmap\* da tribo, identificando as duas questões principais: \*Comprovante de Renda\* e \*Verify AI\*. Guilherme Malinski e Henrique Luiz Sousa adicionaram a \*Segunda Solução de Documentoscopia\* e a \*Solução Adicional de Biometria\* (incluindo \*custom tabs\*) como iniciativas a serem discutidas no \*planning\* ([00:25:01](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.4hsnxjuiv4nq)).
  - **Objetivos do Encontro de Planejamento (PI Planning)**: Luiz Morais leu os objetivos da reunião de \*planning\*: garantir o alinhamento para o próximo ciclo de entregas (Q2), mapear dependências entre tribos e realizar ajustes necessários no \*backlog\* ([00:26:05](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.yrlm1bikl0gg)). O resultado esperado é um \*roadmap\* consolidado e alinhado entre todas as áreas ([00:27:20](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.29zrbv7rzntv)). Guilherme Malinski já mapeou as dependências, e as outras tribos dependem de \*Trust\* para algumas entregas ([00:30:17](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.w5p8y55z3bqh)).
  - **Preocupações com a Duração e Foco do PI Planning**: O time expressou preocupação de que as quatro horas de planejamento possam ser caóticas e improdutivas devido à amplitude dos tópicos e à participação de toda a empresa. Henrique Luiz Sousa e Luiz Morais sugeriram que a discussão detalhada do \*roadmap\* de outras áreas seria de alto nível e desnecessária, sendo mais apropriado para a liderança repassar a informação ([00:28:28](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.3uvoew73c8fg)).
  - **Iniciativas Pessoais de Automação com IA**: Luiz Morais compartilhou que criou o \*Luiz Lab\* (em uma VPS da \*Local Web\*) para projetos pessoais, usando o \*Open Code\* e agentes, incluindo \*skills\* para rodar comandos SSH via chat ([00:31:16](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.rut7f37yecp6)). Gustavo Akira Uekita revelou que tem brincado com vários modelos internos na máquina da empresa ([00:33:11](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.hzc5ruf9lvnf)). Henrique Luiz Sousa está configurando o \*Open Dev\* para conectar-se ao \*Telegram\* e realizar tarefas, como limpar pastas e, no futuro, ler e-mails para gerar listas de tarefas ([00:34:44](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.rsp8a5tpvoks)).
  - **Otimização de Custos e Automação de Diagnósticos com IA**: Gustavo Akira Uekita está automatizando a parte de \*RAG\* para \*Trust\* para consumir menos \*tokens\*, pois atividades grandes podem gastar centenas de milhares de \*tokens\*. Gustavo Akira Uekita planeja criar automações para diagnóstico de \*documentoscopia\* e \*biometria\* para evitar o processo manual de coleta de informações de vários serviços ([00:36:39](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.lg0yulofsmmu)). O objetivo é gerar relatórios mensais automáticos para identificar a evolução das métricas e os principais motivos de recusa ([00:37:57](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.4v5929jeiq20)).
  - **Gestão de Tarefas KTLO (Keep the Lights On) e Suporte**: Gustavo Akira Uekita e Luiz Morais discutiram a criação de agentes internos para analisar o sistema e propor melhorias, alimentando o \*backlog\* ([00:37:57](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.4v5929jeiq20)). Henrique Luiz Sousa reforçou que o \*KTLO\* deve ser visto como uma extensão do time ([00:38:53](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.e14f2mlrnmc6)). Gustavo Akira Uekita sugeriu usar o épico de suporte existente (RBO) para alocar tarefas de \*KTLO\* e facilitar o compartilhamento com o time de suporte ([00:40:06](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.a13mkfuavkcr)). Henrique Luiz Sousa aprovou a estratégia de manter as tarefas no épico de suporte ([00:42:15](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.t0r70kppymrq)).
  - **\*\*Comunicação com o STF e Documentação de \*Document\*\*\***: Gustavo Akira Uekita pediu a Henrique Luiz Sousa que revisasse as respostas técnicas que ele forneceu a Vinícius, nas quais ele marcou Rodolfo, o STF, para mantê-lo informado ([00:42:15](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.t0r70kppymrq)). Gustavo Akira Uekita levantou a questão de que o serviço \*document\* tem sido negligenciado em termos de documentação, o que pode ser uma tarefa de \*KTLO\* ([00:43:08](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.ejs0b4klsu5z)). Henrique Luiz Sousa compartilhou a visão de que a definição de \*KTLO\* versus melhoria de produto pode ser uma "zona cinzenta" dependendo do ponto de vista ([00:43:58](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.ibsh4lq7b5qi)).
  - **Definição de Responsabilidades e Próximos Passos**: O time concordou em realizar as tarefas de documentação internamente. Gustavo Akira Uekita registrará as melhorias de \*log\* e adição de parâmetros para o \*app\* de biometria no épico de suporte ([00:45:20](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.7ilq6dqrhhs0)). As melhorias de \*log\* no \*mobile BFF\* são importantes para garantir que as mudanças em \*Trust\* não quebrem o \*app\* sem o conhecimento do time ([00:41:05](https://docs.google.com/document/d/1WatB9qtbeycUT8KWAVdvZLwMSzuBGiodNRnLqBry-mI/edit?ouid=108913238464406425154#heading=h.xb38uo6eqsda)).

### Próximas etapas sugeridas

  - Luiz Morais irá ajeitar seu mapa de desenvolvimento e falar com Henrique Luiz Sousa sobre as mudanças e acréscimos.
  - Gustavo Akira Uekita irá refazer o comentário da documentação no Jira, devido a um bug.
  - Henrique Luiz Sousa irá providenciar o épico para a tarefa de documentação que Gustavo Akira Uekita fez.
  - Guilherme Malinski irá cuidar da tarefa de documentação de produto da CAF, usando como base o modelo anterior.
  - Henrique Luiz Sousa irá verificar com Ronaldo sobre a existência de um canal da tribo para direcionar mensagens e, se necessário, criar um para evitar o uso do canal de Risk Solutions.
  - Gustavo Akira Uekita irá continuar respondendo as últimas dúvidas do Vinícius sobre a documentação de document, solicitando que ele formalize no chat público.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=PGcXHdjSqkQECrUqr--PDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 24 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Yeah.  
**Luiz Morais:** ontem eu tava estudando mais sobre ra, engenharia de contexto, rapaz. Mas é tanto conteúdo que a gente passa estudando, né? aparece mais daqui a pouco de  
**Gustavo Akira Uekita:** Ah, o pior de tudo que você tá estudando,  
**Luiz Morais:** novo.  
**Gustavo Akira Uekita:** vira o pistoleto, daqui a pouquinho você tem outra coisa para estudar. Eu já tô assim, gente.  
**Luiz Morais:** A é  
**Gustavo Akira Uekita:** Eu não vou fazer nenhum, eu não vou fazer nenhum planejamento mais, eu vou só estudando.  
**Luiz Morais:** cansativo.  
**Gustavo Akira Uekita:** Aí no final eu faço um resumão do que eu estudei pro Henrique e vai ser isso, porque não tem como, cara. Você estuda uma coisa, semana que vem fica obsoleto, daqui a pouquinho a coisa que ficou, a coisa que veio substituir a coisa que você tava estudando, ficou obsoleto também.  
**Luiz Morais:** Aí eu tinha montado lá o plano de o mapa de desenvolvimento e carava olhando lá, já tá meio obsoleta, já tinha já até mudei um pouquinho o título assim, no próximo ano a ano vou ajeitar falar com o Henrique porque a gente planejou uma coisa, já tem algumas coisas a mais  
   
 

### 00:01:37

   
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** aqui.  
**Gustavo Akira Uekita:** eu já falei pro Henrique, Henrique, o meu one vai, no próximo ano a one, eu vou te explicar porque eu mudei meu mapa de desenvolvimento,  
**Luiz Morais:** Ai  
**Gustavo Akira Uekita:** metade dele foi embora, virou outra coisa, mas ainda continua no mesmo tema. Mas o tema não mudou, né? O que mudou foi a execução, as partes que vão ser executadas, mas o tema ainda Mas nossa  
**Luiz Morais:** oi cara,  
**Gustavo Akira Uekita:** senhora.  
**Luiz Morais:** um dos fundadores, cfundadores do Google, eu vi um vídeo dele hoje que foi, eu achei, eu achei um dos vídeos mais equilibrados. Não sei se é porque ele é também esperançoso, né? E hoje tá dessa loucura aí,  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** né? De a vai substituir tudo, não sei o que, mas não, como é que vai ser o futuro? E aí ele trouxe uma visão assim que eu achei bem equilibrada. Ele fala que eh eles estão medindo lá a real  
**Gustavo Akira Uekita:** Угуm.  
**Luiz Morais:** eficiência de ganho real eh o real ganho de velocidade com IA. E ele disse que chegou lá uns 10%, né?  
   
 

### 00:02:41

   
**Luiz Morais:** É a real velocidade que aumentou com os agentes de ASA, porque tem muito eh voltando rapidinho, ves que entraram agora, eu vi um uma fala do de um dos cofundadores do Google, né? eu achei bem equilibrada, eh, porque tá essas todas essas opiniões, né, de que como vai ser a vai substituir os empregos, o que é que vai acontecer no futuro. E aí ele trouxe uma visão, eles que estão fazendo testes lá da para medir a real, ganho de velocidade de engenharia com A e ele disse que os números lá são de 10% de velocidade a mais. Parece bem mais, né?  
**Henrique Luiz Sousa:** Parece bem  
**Luiz Morais:** E ele trouxe algumas visões que eu achei eh parece bem mais, mas na verdade a gente entra em loops que a gente eh tipo é uma janela de distorção do tempo. Se a gente não tiver cuidado, a gente não percebe o tempo passando. só ajudando a Iá a consertar o que ela criou errado.  
**Henrique Luiz Sousa:** É, então eu vou falar pela percepção que eu tive assim, quando a gente tava validando a Stark Bank, fui eu quem fiz ali a análise de documentação, análise análises das APIs e tudo mais, né? E aí durante essa validação,  
**Luiz Morais:** Угу.  
   
 

### 00:03:57

   
**Henrique Luiz Sousa:** uma das coisas que eu executei foi chamadas mesmo, né, para pras APS deles e para coletar tempo de resposta. Fiz vários testes lá, né, cara. Eu peguei assim, isso foi em outubro, foi no ano passado ainda, tava nem estava tão evoluído, mas eu peguei ele com o cursor, cara, eu joguei a documentação da Stark Bank, ele já implementou todas as integrações para mim.  
**Luiz Morais:** É,  
**Henrique Luiz Sousa:** comunicação, sei lá, tipo,  
**Luiz Morais:** cara.  
**Henrique Luiz Sousa:** foi 15, 20 minutos, eu já tava, já tinha comunicação com a API deles. E aí eu fui evoluindo o script, comece,  
**Luiz Morais:** Ur.  
**Henrique Luiz Sousa:** fiz uma uma primeira carga de teste sequencial,  
**Luiz Morais:** Да.  
**Henrique Luiz Sousa:** depois eu fiz, eu fui fui fui falando com a ali para evoluir, fazer multitreading, aí eu cheguei a colocar ali umas 10 trads, eh, para rodar e e fazer as requisições ali para coletar os tempos do cara. Foi muito rápido. Tipo, aquilo ali, se eu fosse pôr a mão no código para mexer, eu diria que ia levar, sei lá, três, uns três dias vai de mexendo assim,  
   
 

### 00:05:08

   
**Luiz Morais:** É. О,  
**Henrique Luiz Sousa:** fazer para fazer toda a implementação. Você faz a integração, aí você testa, aí dá aquele erro, você ajusta, vai na documentação, lê de novo, né? Então, olhando para tudo aquilo, cara, pô, eu fiz em 2 horas uma coisa que levaria levaria, sei lá, três dias. Se eu fosse revisar tudo que ela fez, pensando que é um projeto para da empresa, assim, que tem que tá dentro dos padrões, cara, eu ia levar mais meio dia para revisar e tipo sei lá,  
**Luiz Morais:** Eh,  
**Henrique Luiz Sousa:** eh,  
**Luiz Morais:** É,  
**Henrique Luiz Sousa:** e é muito, foi muito mais do que 10% ganho, na minha percepção.  
**Luiz Morais:** não é muito mais do que 10%.  
**Henrique Luiz Sousa:** He.  
**Luiz Morais:** A percepção ainda é muito maior. Agora eu acho que eles fizeram assim a média geral da empresa. Eu acredito que tem pessoas que aprendam a não usar, ela consegue 300%.  
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** Já outras pode ter negativo, né? Porque tem muita gente fica só no vibe code ali, deixa sujeira e acaba reduzindo a vida útil do código, acaba sendo negativo. Acho que isso deve ser uma média para eles.  
   
 

### 00:06:07

   
**Luiz Morais:** Eu acredito de pessoa para pessoa pode variar. Eu mesmo, eu sinto que eu tô uns três vezes mais entregando mais rápido, fazendo coisas mais rápidas. Eu criei um servidor, servidor VPS meu, contratei, aí coloquei até um domínio, luizlab.com. Aí coloquei o open code lá, instalei uns agentes e tudo, customizei, coloquei skills e aí inventei um projetinho de CRM para brincar. E aí, mano, foi que eu fiz? Eu eu pensei, eu modelei o banco de dados em Postigres, modelei, criei o script todo de SQL, tudo, porque eu imaginei que ele lendo o script, ele seria mais proativo. E aí criei vários scripts, assim, são as 30 tabelas. Aí eu separei em arquivinhos, eh, por exemplo, tabelas de usuários e um arquivo. Aí eu joguei o arquivo do usuário no prompt. Aí disse: "Faça o SQL do o os end points do SQL." Eu não especifiquei que era de usuário porque eu tinha achado que ele ia inferir porque eu arrastei pro prompt não deixei os outros.  
**Henrique Luiz Sousa:** Угу.  
**Luiz Morais:** Ele leu a pasta dos SQLs todos e fez a PI inteira de um comando só.  
   
 

### 00:07:10

   
**Luiz Morais:** Passou a meia hora processando, criou uns cento e poucos arquivos, criou a P inteira no comando só. Só que ele passou os 30 minutos de processão. Eu usei o óculos, o E aí só que aí ele criou problemas de de arquitetura,  
**Henrique Luiz Sousa:** Uhm.  
**Luiz Morais:** ele fez o controller chamar diretamente o repository. Aí depois eu fiz uma análise lá, vi o que é que tinha para refinar, coloquei os as orientações direitinho,  
**Henrique Luiz Sousa:** Mhm.  
**Luiz Morais:** mandei no outro comando, pronto, já tava a play completa, cara. Acho que tinha uns 70 points. E eu fiquei impressionado, cara. API completa que eu demorarei umas três semanas para produzir. no comando.  
**Henrique Luiz Sousa:** É bem legal, bem legal mesmo. E vocês, Érica, em design, vocês t ferramentas que t ajudado também? Como que tem sido a IA para vocês?  
**Erika Miwa Takahama:** tem, mas confesso que eu acho que para design não tá tão avançado que nem pra engenharia, viu? Principalmente pra parte de prototipagem, assim,  
**Henrique Luiz Sousa:** Ja.  
**Erika Miwa Takahama:** a gente testou alguns alguns umas ferramentas diferentes. O próprio Figma tem uma IA para ser utilizada, só que a gente viu vários problemas, assim, a gente tinha que ficar mais tempo refinando do que eh aproveitando a IA assim.  
   
 

### 00:08:25

   
**Erika Miwa Takahama:** Eh, então a gente usa muito para tipo pesquisas,  
**Henrique Luiz Sousa:** M.  
**Erika Miwa Takahama:** tem algumas outras que são muito boas, assim. Pesquisa, por exemplo, é uma que a gente tem no mês e ajuda bastante assim. Então, pesquisa no MIRO, a gente usa também muito para fazer documentos, fluxos e tal, mas paraa prototipagem, hum, ainda não tá lá assim num ponto bom assim, sabe, que a gente consegue usar no dia a dia.  
**Henrique Luiz Sousa:** Uhum,  
**Erika Miwa Takahama:** Triste.  
**Henrique Luiz Sousa:** entendi.  
**Erika Miwa Takahama:** É triste.  
**Henrique Luiz Sousa:** Vai melhorar. Vai melhorar.  
**Erika Miwa Takahama:** Eu tô que vai, assim, eu acho que vai mesmo, só que precisa dar um tempo assim porque não sei,  
**Henrique Luiz Sousa:** É.  
**Erika Miwa Takahama:** envolver o lado criativo também às vezes é um pouco complicado, né? Porque vai ficar tudo um copia e cola, tudo igual assim, né? Se a gente mandar fazer tudo aí vai ficar tudo tudo todas as experiências do mundo vai ficar igual.  
**Henrique Luiz Sousa:** É,  
**Erika Miwa Takahama:** Eu  
**Henrique Luiz Sousa:** mas vai ter o tempo de maturação também das ferramentas, né? Vai vai evoluindo e vão trazendo mais recursos, né?  
   
 

### 00:09:20

   
**Henrique Luiz Sousa:** Mas legal,  
**Erika Miwa Takahama:** acho que sim. É,  
**Henrique Luiz Sousa:** interessante  
**Erika Miwa Takahama:** mas coisa básica também eles são muito bons assim,  
**Henrique Luiz Sousa:** saber.  
**Erika Miwa Takahama:** sei lá, tipo renomeação, agrupamento, organização, assim do dos nossos arquivos, eles ajudam bastante.  
**Henrique Luiz Sousa:** Uhum.  
**Erika Miwa Takahama:** É bom.  
**Henrique Luiz Sousa:** Legal. O Thaago me avisou aqui que ele não vai conseguir vir para dele. Ele não tá muito bem agora. Agora de manhã tá o sinusite atacado lá.  
**Luiz Morais:** da esquerda pra direita.  
**Gustavo Akira Uekita:** Pá,  
**Luiz Morais:** Agora pegou a Kira.  
**Gustavo Akira Uekita:** pá. Beleza, pessoal. Ã, ontem eu coloquei para Don a questão do implementar end point callback da análise da CAF, ou seja, agora a gente já tá com o end point callback do external. Como o external controller já fica responsável, já tá liberado lá na parte do cong, a gente não precisa se preocupar com isso. Ah, e também de adicionar verificação de assinatura do CBAC, por causa que o Cback em si da CAF vem como HMEC de chá 256, se eu não me engano.  
   
 

### 00:10:26

   
**Gustavo Akira Uekita:** Mas caso venha outros chás também já tá previsto lá no objeto. I da parte dos don. É isso. Eu tô eu fiz umas documentações para document em relação com a tanto pro tanto guia de entregação quanto outras coisas para ficar salvo no confluence, porque a gente não tinha nenhuma documentação de document. Basicamente a gente tinha uma que o Aurédio fez, mas tava bem básico. Escrevi mais algumas partes. Eh, o link tá ali na tarefa, se vocês quiserem, mas também tá nas nossas soluções, ó, dentro do confluence de trust.  
**Luiz Morais:** Não tô aparecendo aqui não.  
**Gustavo Akira Uekita:** Sério? Jurava que tinha colocado.  
**Luiz Morais:** Pode ter ficado  
**Gustavo Akira Uekita:** É aqui tá comentado.  
**Luiz Morais:** aí.  
**Gustavo Akira Uekita:** Rob estranho.  
**Luiz Morais:** Deve ter ficado alguma coisa.  
**Gustavo Akira Uekita:** Ah, não. É que é comentário. Não era para tá em draft.  
**Luiz Morais:** comentário, tá? Não, bugzinho  
**Gustavo Akira Uekita:** É bug do giro. Depois eu recomendo então.  
**Luiz Morais:** já.  
**Gustavo Akira Uekita:** Mas tá lá no no confluence de trust dentro da parte de nossas soluções.  
   
 

### 00:11:46

   
**Gustavo Akira Uekita:** Agora eu peguei a tarefa de fazer a documentação do guia de  
**Luiz Morais:** Ah, rapaz,  
**Gustavo Akira Uekita:** integração.  
**Luiz Morais:** eu foi eu que documento, documento eu abri foi essa em progressa. Na verdade, você tá falando dessa, né?  
**Gustavo Akira Uekita:** É isso. Eu tô falando do stage validação. Isso tá aí embaixo.  
**Luiz Morais:** Pronto.  
**Gustavo Akira Uekita:** tava assim, jurava que tinha colocado o comentário, mas assim, Henrique, se você conseguir colocar para mim depois o épico dela, que eu não sei se eu coloco em suporte ou se eu coloco outra coisa, mas eu é mais por causa que eu t por causa que a gente não tinha,  
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** o Eduardo Costa pediu também para fazer, então já já fiz aí, ajudou bastante nesse ponto.  
**Henrique Luiz Sousa:** Tá bom. Eu vejo, eu vejo um épico para ela.  
**Gustavo Akira Uekita:** E da parte do da guia de integração, eu tô escrevendo lá, vai ficar debaixo do do da página de verify AI que a gente dividiu, né, as soluções, tanto documentoscopia como verify AI. Então, eu tô escrevendo essa documentação do gate de integração. Eh, só uma dúvida, em relação às as próximas tarefas da CAF, tem uma de documentação de produto.  
   
 

### 00:13:00

   
**Gustavo Akira Uekita:** A gente faz também,  
**Henrique Luiz Sousa:** Desculpa, era era para mim.  
**Gustavo Akira Uekita:** é que é que é isso eh a gente a gente tem  
**Henrique Luiz Sousa:** Desculpa, cara.  
**Gustavo Akira Uekita:** uma tarefa de documentação,  
**Henrique Luiz Sousa:** Ah.  
**Gustavo Akira Uekita:** documentar solução de produto, a gente documenta também.  
**Guilherme Malinski:** Eu acho que essa daí pode deixar comigo, ô Akira, que daí conforme a gente for fazer as duas soluções ali, eu vou est no início desse projeto aqui, eu consigo ir documentando já de produto, tá? Compartilhando um pouco da visão. Aí eu tento pegar alguma de base lá que o pessoal fazia já, não sei quem que fazia de produto antes aqui.  
**Gustavo Akira Uekita:** Uhum.  
**Guilherme Malinski:** Daí eu tento pegar alguma que já tá pronta lá para ir fazendo no mesmo modelo. Beleza?  
**Gustavo Akira Uekita:** Beleza.  
**Guilherme Malinski:** Eu vou olhar aquela sua, tá? Só não olhei ontem porque não consegui  
**Gustavo Akira Uekita:** Sem problemas, cara. É uma documentação viva. A gente pode ir aprimorando ela.  
**Guilherme Malinski:** ainda.  
**Gustavo Akira Uekita:** Se a gente vê que falta alguma coisa, a gente vai colocando.  
   
 

### 00:13:53

   
**Gustavo Akira Uekita:** É só para todo mundo tá na mesma página, ver se não escrevi alguma abobrinha.  
**Luiz Morais:** Ah.  
**Gustavo Akira Uekita:** Mas também eu acho que não.  
**Guilherme Malinski:** Não fechou.  
**Gustavo Akira Uekita:** Ah, e essas duas tarefas eu não puxei de monitoria por causa que a gente precisa da tarefa do Thiago ainda paraa gente poder ter as métricas e pelo menos em station pra gente ter a verificação, etc. Eu eu não coloquei elas em blocked porque tecnicamente elas não tm bloqueadas,  
**Luiz Morais:** Tchau.  
**Gustavo Akira Uekita:** né?  
**Luiz Morais:** O tio Du.  
**Gustavo Akira Uekita:** Uhum. da minha parte.  
**Luiz Morais:** Pronto. O Guilherme foi aquele cardinou, já falou. Tá aqui percebendo colocar o filtro aqui. Eu fiz essa daqui, conclu essa daqui que era o teste de integração do orquestre em produção. Já, coloquei aqui as evidências tanto sem fall, né, realizando o normal lá, um procedimento da biometria sem fallback para mostrar que quando está aceitando o tráfego, ele não acontece o fall, ele continua no fluxo que eu testei, ele só trabalha por fluxo, se não tiver configuração por fluxo ele ignora. E aí ele indo para Único, porque o único tava aceitando tráfego.  
   
 

### 00:15:23

   
**Luiz Morais:** E aqui depois com o único não aceitando tráfego no mesmo fluxo, ele já jogou pro Ser. Então aqui a evidência acontecendo no Fback também aqui, podendo acompanhar no gráfico fall. Eh, então, graças a Deus, tá finalizada o a questão do orquestre, até mesmo testado em produção. Eh, o a flag do orquestrador tá habilitada, você pode acompanhar ele no dashboard, mas eh os fluxos eles não tm nenhum fluxo habilitado para usar a orquestação. Então, mesmo que o Serasa ou mesmo único que a gente ligue venha ficar não aceitando tráfego, ele vai ignorar a orquestação, vai só registrar os eventos de erro e de  
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** processamento. Eh, durante essa tesc aqui, eu fiz alguns comites, precisa fazer alguns ajustezinhos na lógica que foram aparecendo, né? fazendo três por requests e além disso fiz um ajuste na visualização do erro rate e do ac tráfico no dashboard. Coloquei o dashboard aqui, inclusive o backup dele. Aí se vocês quiserem dar uma olhada, né, dá para acompanhar legalzinho aqui. Ahã. Aí mover assim para don também. Depois, eh, na verdade aqui eu já aproveitei algo que eu já estava utilizando, tá?  
   
 

### 00:16:50

   
**Luiz Morais:** COD Review, eu tinha criado um agente customizado, especializado em Trust, né? Já já até coloquei aqui, eh, ele já tem templates, eh, algumas informações de arquitetura, ou seja, ele já tem um contexto de trusth, né? ele consegue eh ser mais rápido do que os outros, alucinar menos, ser mais consistente, porque ele conhece os padrões e convenções dos do projeto, gasta menos token porque ele precisa de menos informação pro contexto. E aqui é só selecionar ele aqui onde seleciona o agente. E aí eu já tava usando, já tava achando legal. Eu criei esse PR subir projeto, para subir pro repositório, porque pelo que eu pesquisei, tá se tornando esse padrão em que agentes, assim especialistas nos repositórios ficam dentro do próprio repositório. Então, abrir esse PR para subir lá. É quem quiser baixar, ao baixar, automaticamente ele já vai reconhecer o agente. Você pode selecionar ele aqui. Eh,  
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** depois disso, puxei essa do da CAF, ajuste no end point de callback do BR Scan. E aí tô nessa daí terminar, vou ver o que é que como é que vai ser as prioridades aqui. Você já tá liberado essas outras.  
   
 

### 00:18:13

   
**Luiz Morais:** Resumo é isso. Não tem pós day.  
**Gustavo Akira Uekita:** Hã, pois deles, alguém quer falar primeiro? Eh, beleza. Então, pessoal, eh, lá no Risk Solutions,  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** já que eu não a gente não tem um canal público ainda,  
**Henrique Luiz Sousa:** Olou  
**Gustavo Akira Uekita:** né? O Vinícius do time de Autofim tá mandando algumas mensagens lá para direcionado pra gente.  
**Henrique Luiz Sousa:** pra  
**Gustavo Akira Uekita:** Eh, pedi para ele por causa que é para manter isso em algum lugar público, né, todo mundo poder ver, etc.  
**Luiz Morais:** fiquei em dúvida se era KTL,  
**Gustavo Akira Uekita:** Eh, eu eu tô respondendo as dúvidas porque tecnicamente são dúvidas rápidas de responder, mas ele tá mandando pra gente eh algumas coisas são são adição de coisas, então, por exemplo, são adição de CRCP, se eu não me engano, que é um certificado lá de logista da Indock. Eh, temos outras coisas que é em relação a até eu esqueci. Tinha outras dúvidas em relação ao serviço de esqueci o nome background check que a questão de verificação de KYC, etc. Estava estavam com dúvida em algumas coisas.  
   
 

### 00:19:43

   
**Gustavo Akira Uekita:** Eu respondi lá que pra gente não é necessariamente ruim eles mudarem o product, eles só teriam o que ver com crio. Se eles Mas eu falei que era para manter o custo, centro de custo, porque senão eu teria que mudar o centro de custos aqui, teria que mudar o centro de custo no crio e ia ser uma bagunça. E no geral é isso. Eu tô indo lá responder as últimas dúvidas deles que ele mandou para mim que eles tinham mais algumas dúvidas de document. Mas no geral eu pedi para ele colocar no no chat público, formalizar, etc. Porque é bom todo mundo tá ciente do que eles estão querendo fazer. Eles quer, eles falaram de fazer um inner source pra gente não ter para que a gente não tenha que fazer as mudanças nos enutos, apesar de que são enos também, né? Mas é bom a gente não ter esforço nisso. A gente só teria esforço de fazer a revisão mesmo.  
**Luiz Morais:** regra dele é sempre, né? Você para não ter vazamento de contexto,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Isso. Isso. Ah, e outra coisa, tem um PR aberto de Winner search light benefício, se eu não me engano, em document.  
   
 

### 00:20:58

   
**Gustavo Akira Uekita:** O Eduardo Costa já tá vendo, mas é bom pessoal, a gente tá todo mundo aqui na mesma página. tá tendo um inner source para eles para eles fazerem uma pesquisa por who validated, mas eu acho que é mais por causa que eles querem saber, querem pegar a documentoscopia por quem validou, que é mais fácil porque aí vai ser validado por trust e não por document, mas no geral é isso. Mais algum p dele, pessoal?  
**Henrique Luiz Sousa:** Sobre esse caso, eu até tô perguntando pro Ronaldo se a gente já tem um canal da tribo para direcionar mensagens assim. Se não tiver, eu vou vou ver de vou ver com ele da gente criar pra gente não ficar lá na de Risk solution,  
**Gustavo Akira Uekita:** Hum.  
**Henrique Luiz Sousa:** senão daqui a pouco a Miriam vai me mandar mensagem que falou: "Ó, Trust não é dessa estrutura mais não.  
**Gustavo Akira Uekita:** Eu também fiquei com medo de a gente levar uma bronca,  
**Luiz Morais:** A  
**Gustavo Akira Uekita:** mas eu falei bronca ou tá no público.  
**Luiz Morais:** gente  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** Tá no público, não vou ter que explicar  
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** a gente é código componente trust ou só ou de trust?  
**Gustavo Akira Uekita:** isso.  
**Luiz Morais:** A gente código cord component de trust,  
   
 

### 00:22:06

   
**Henrique Luiz Sousa:** Oi.  
**Gustavo Akira Uekita:** É. Qual é componentes?  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** É, a nossa tribo é core component,  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** o nosso squad é trust.  
**Luiz Morais:** Squad trust.  
**Henrique Luiz Sousa:** E agora a gente tem a tem a aliança também, né, que eu esqueci o nome dela. Alguém lembra aí?  
**Gustavo Akira Uekita:** Nossa,  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** pessoas ser  
**Henrique Luiz Sousa:** Aliança agora é um agrupamento de tribos. Deixa eu ver  
**Gustavo Akira Uekita:** tribus. A gente é uma aliança de caraca,  
**Henrique Luiz Sousa:** aqui.  
**Erika Miwa Takahama:** alguma coisa de business, business platform.  
**Gustavo Akira Uekita:** era era é alguma coisa assim mesmo, mas eu eu não lembro.  
**Henrique Luiz Sousa:** Business platform. Exatamente.  
**Luiz Morais:** M.  
**Henrique Luiz Sousa:** Business platform.  
**Gustavo Akira Uekita:** Boa.  
**Henrique Luiz Sousa:** Aí em business platform a gente tem core components, las eh data products e channels. É  
**Luiz Morais:** depois que tiver esse atualizado, porque eu eu já printei tantos diferentes aqui das reuniões,  
**Henrique Luiz Sousa:** isso.  
**Luiz Morais:** quero apresentar  
**Gustavo Akira Uekita:** Falando nisso, a gente tem que atualizar lá no na página da Squad.  
   
 

### 00:23:13

   
**Gustavo Akira Uekita:** A  
**Henrique Luiz Sousa:** Ah, tem também.  
**Gustavo Akira Uekita:** equipe  
**Henrique Luiz Sousa:** Eu tá no meu list aqui, gente. Só que meu todo list só aumenta.  
**Gustavo Akira Uekita:** é gigante.  
**Henrique Luiz Sousa:** Se alguém quiser mexer lá também, fica à vontade. O confluência é nosso, mas tá na minha,  
**Gustavo Akira Uekita:** Поката.  
**Henrique Luiz Sousa:** tá na minha lista aqui, ó. Mandando para vocês aqui. Ah, toda a estrutura, né?  
**Gustavo Akira Uekita:** Eh  
**Henrique Luiz Sousa:** Tem a gente chegar a nível de tribos nesse caso aqui. Deixa eu ver se tem algum nível de squad. E aí já  
**Gustavo Akira Uekita:** a tem uma reunião quinta-feira gigante na à  
**Henrique Luiz Sousa:** é  
**Gustavo Akira Uekita:** tarde de PPI, eu acho.  
**Henrique Luiz Sousa:** hum PL lá,  
**Gustavo Akira Uekita:** Pi, pipi alguma coisa p plan.  
**Henrique Luiz Sousa:** né?  
**Luiz Morais:** Planning  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** Isso não é.  
**Henrique Luiz Sousa:** É, né? É, das duas às seis.  
**Luiz Morais:** As duas  
**Gustavo Akira Uekita:** Nossa.  
**Henrique Luiz Sousa:** Parece que eles chamaram a empresa inteira e eu não tô entendendo o porquê disso  
   
 

### 00:24:16

   
**Erika Miwa Takahama:** Eh,  
**Henrique Luiz Sousa:** ainda.  
**Erika Miwa Takahama:** no invite tem um linkzinho de uma apresentação que eles falam o que que vai acontecer no dia. Parece que eles vão juntar, tipo,  
**Henrique Luiz Sousa:** M.  
**Erika Miwa Takahama:** vai mostrar acho que inicialmente o roadmap e aí depois eles vão juntar tipo eles, devs, PMs, designers, assim, todos juntos. E aí para acho que conversar um pouco sobre complexidade, sei lá, estimativas, enfim. E aí depois no final eles vão bater de novo o roadmap. Cara, que é isso que vai rolar.  
**Henrique Luiz Sousa:** Hum,  
**Luiz Morais:** Tem tem um textinho,  
**Henrique Luiz Sousa:** entendi.  
**Erika Miwa Takahama:** Mas 4 horas vai ter uma dinâmica.  
**Henrique Luiz Sousa:** Vai ter uma dinamicazinha aí,  
**Luiz Morais:** um resuminho.  
**Henrique Luiz Sousa:** então.  
**Gustavo Akira Uekita:** É de lema que é de grupo aquela.  
**Erika Miwa Takahama:** É por isso que cham todo mundo.  
**Henrique Luiz Sousa:** Ah, é. Tá bom. Vamos testar. Vamos ver.  
**Gustavo Akira Uekita:** Vamos ver. Ah, eu é eu fui ver o nosso roadmap, né, que lá tem por separado por tribo, etc.  
   
 

### 00:25:01

   
**Gustavo Akira Uekita:** Eu vi que a gente se tem eh só duas questões, né, que é comprovante de renda e verify AI, né, que tava marcado lá pelo menos no arquivo que eles colocaram lá no e-mail pra gente,  
**Henrique Luiz Sousa:** Isso é para Q2,  
**Gustavo Akira Uekita:** mas isso para dois eles colocaram lá  
**Henrique Luiz Sousa:** né? Uhum.  
**Gustavo Akira Uekita:** verify ao tecnicamente  
**Luiz Morais:** Já zeramos que um todo foi trust tá  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** trust.  
**Gustavo Akira Uekita:** Mas assim, eh, aí seria só esses dois mesmo que a gente discutir que é verify a e o comprovante renda de residência. Ou tem mais algum que a gente tá  
**Henrique Luiz Sousa:** Então, eh,  
**Gustavo Akira Uekita:** planejado?  
**Henrique Luiz Sousa:** a segunda solução de documentoscopia acho que deve também deveria entrar, né?  
**Gustavo Akira Uekita:** Hum.  
**Guilherme Malinski:** ela também, tá? E aí lá na E aí na solução adicional de biometria,  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** Também.  
**Guilherme Malinski:** a gente tem lá também o como que é o nome daquele negócio lá do custom tabs para fazer no época.  
**Gustavo Akira Uekita:** Ah,  
**Guilherme Malinski:** Eu deixei mapeado lá também um époco sobre essa iniciativa,  
**Gustavo Akira Uekita:** sim.  
   
 

### 00:26:05

   
**Guilherme Malinski:** tá? E aí vai ser mais sobre quando a gente prioriza lá, tal, mas também tá incluso.  
**Gustavo Akira Uekita:** Boa. Eh, era só para ver se alguém tinha mais noções que eu do que tá acontecendo lá no P Plan e eu tava assim,  
**Henrique Luiz Sousa:** Bo  
**Gustavo Akira Uekita:** tem uma reunião de du das 2as às 6 numa quinta-feira.  
**Luiz Morais:** Eles deixaram resumindo.  
**Gustavo Akira Uekita:** Eh, Ne.  
**Henrique Luiz Sousa:** Yeah.  
**Luiz Morais:** O objetivo principal desse desse encontro é garantir o alinhamento de tranços no nosso próximo ciclo de entregas. Eh, o que faremos? Mapear dependências existentes entre tribos. Realizar ajustes necessários nos backlogs. Output esperado. Um roadmap consolidado e alinhado entre todas as áreas.  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** Como é que é? Desculpa, não entendi. Ô, ô,  
**Luiz Morais:** Eh,  
**Henrique Luiz Sousa:** Luiz,  
**Luiz Morais:** tem um, deixa eu compartilhar,  
**Henrique Luiz Sousa:** né?  
**Luiz Morais:** ó. Tem um resuminho aqui, ó.  
**Henrique Luiz Sousa:** Ah,  
**Luiz Morais:** Eh,  
**Henrique Luiz Sousa:** tá.  
**Luiz Morais:** o objetivo principal desse encontro é garantir alinhamento entre o alinhamento, desculpa, garantir o alinhamento do nosso próximo ciclo de entregas Q2.  
   
 

### 00:27:20

   
**Luiz Morais:** O que faremos nessa reunião? Mapear as dependências existentes entre as tribos,  
**Gustavo Akira Uekita:** He.  
**Luiz Morais:** realizar os ajustes necessários nos backlogs, tipo, em roadmap consolidando, consolidado e alinhado entre todas as áreas. Acho que é bom gente dar uma olhada no backlog,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** tá?  
**Erika Miwa Takahama:** você clicar nesse nesse link planning que tem embaixo, ele tem um slide mostrando o que que vai rolar.  
**Henrique Luiz Sousa:** Em cada time, né?  
**Luiz Morais:** Ah,  
**Erika Miwa Takahama:** É meio que o as dinâmicas  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** nossa slide bonito,  
**Henrique Luiz Sousa:** Ah, boa.  
**Gustavo Akira Uekita:** E eles e eles mandaram por e-mail os documentos de cada tribo do que tá  
**Luiz Morais:** hein?  
**Gustavo Akira Uekita:** mapeado junto com os épicos, os, eu não sei o que significa,  
**Erika Miwa Takahama:** Vai  
**Gustavo Akira Uekita:** mas os que ficam acima dos épicos, eu acho que são as iniciativas,  
**Henrique Luiz Sousa:** Ah.  
**Gustavo Akira Uekita:** né? Iniciativas épicos e dividiram lá. Perra  
**Luiz Morais:** Plane piloto. Essa iniciativa nova. Vamos testar, né?  
   
 

### 00:28:28

   
**Luiz Morais:** Slide muito lindo, né?  
**Gustavo Akira Uekita:** na teoria.  
**Luiz Morais:** Mas  
**Erika Miwa Takahama:** ser uma bagunça esse essas 4 horas, tenho certeza.  
**Guilherme Malinski:** Também acho que vai. Não vai ser tudo isso bonitinho não, eu acho.  
**Henrique Luiz Sousa:** Olha,  
**Luiz Morais:** 4 horas. É que eu não estendi  
**Henrique Luiz Sousa:** eu eh eu estava com as minhas dúvidas aqui,  
**Luiz Morais:** muito.  
**Henrique Luiz Sousa:** não queria nem comentar,  
**Gustavo Akira Uekita:** eh  
**Henrique Luiz Sousa:** mas eu eu quero ver qual vai ser a produtividade disso, porque é todo mundo parado meio-dia e vai começar a falar: "Ah, insurance, não sei o quê". Gente, é legal eu saber, mas é alto nível, né? Não preciso entrar no detalhe do roadmap deles,  
**Luiz Morais:** É, acho que é muito alto nível isso, né?  
**Gustavo Akira Uekita:** No detalhe.  
**Henrique Luiz Sousa:** né? É.  
**Luiz Morais:** Acho que deveria ser só com a liderança isso daí. depois a liderança trazer pra gente, talvez.  
**Gustavo Akira Uekita:** É que famoso. A gente vai ficar vendo todos os ro. A gente vai ter umas áreas que nem conecta com a gente.  
**Henrique Luiz Sousa:** É,  
   
 

### 00:29:22

   
**Guilherme Malinski:** É isso que eu ia falar,  
**Henrique Luiz Sousa:** vamos  
**Guilherme Malinski:** coitado do time de seguros,  
**Henrique Luiz Sousa:** ver.  
**Guilherme Malinski:** porque eu fiz um pulinho lá já para entender se eles usam alguma coisa e não dá para usar nada, né? Nem de trust, nem de contract, nem de nada, porque é tudo terceirizado com seguradora,  
**Henrique Luiz Sousa:** Pois é.  
**Guilherme Malinski:** né?  
**Henrique Luiz Sousa:** É rentals também,  
**Guilherme Malinski:** Então,  
**Henrique Luiz Sousa:** né? Bem a a universo à parte, né? Mas é,  
**Guilherme Malinski:** sim.  
**Henrique Luiz Sousa:** vamos ver como é que vai ser. Eh, eu gosto da ideia de ter visão de de de todos os projetos, tudo que a gente tá tá fazendo na empresa, mas só o ideal é que seja bem uma visão macro, né? Você não precisa entrar no detalhe, né? Ah, nós estamos planejando entregar não sei o quê e fazer não sei o que lá, sei lá.  
**Guilherme Malinski:** Isso aí eu fiz tudo.  
**Luiz Morais:** cadrastrar no gira prworking antes de  
**Henrique Luiz Sousa:** Hum.  
**Guilherme Malinski:** Sei se a gente já conseguiu  
**Luiz Morais:** realizarmos cerimônia necessário que as tribos forneçam o prwork.  
   
 

### 00:30:17

   
**Luiz Morais:** Cadastrar no gira todas as iniciativas cadastrar os  
**Guilherme Malinski:** fazer  
**Gustavo Akira Uekita:** que é  
**Henrique Luiz Sousa:** O G já fez  
**Luiz Morais:** épicos.  
**Gustavo Akira Uekita:** dois.  
**Luiz Morais:** Mapear possíveis dependências nas iniciativas. Construir documento da tribula.  
**Gustavo Akira Uekita:** Pelo menos a gente não tem muitas dependências com os outros.  
**Guilherme Malinski:** os outros,  
**Gustavo Akira Uekita:** A gente é mais independente.  
**Guilherme Malinski:** os outros ficam independência de nós bastante.  
**Gustavo Akira Uekita:** Exato. Exatamente.  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** Ainda falta mapear alguma dependência.  
**Guilherme Malinski:** Não, já mapei todas,  
**Luiz Morais:** O Guilhermeou tudo,  
**Guilherme Malinski:** tá?  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** valeu,  
**Guilherme Malinski:** Eu acho que a maioria das das iniciativas tem dependência lá com a Daí eu marquei  
**Henrique Luiz Sousa:** Right.  
**Luiz Morais:** Top.  
**Guilherme Malinski:** lá. Na verdade é oo contrário, né? É o dependo, mas eles dependem da gente, né? De entregar a iniciativa para que o lado dele saia lá também. Já marquei tudo. A única coisa que eu não coloquei, eu até falei pra Carol, ela falou que não tinha problema, era o esforço, porque diferente das outras iniciativas, a gente não teve um período onde a gente conseguiu sentar com os deviss, planejar quantos de iam ficar em esforço em cada iniciativa.  
   
 

### 00:31:16

   
**Luiz Morais:** M.  
**Guilherme Malinski:** Então só ela falou que não tinha problema, mas o resto tá tudo preenchido. Vai ser só essa. Eu acho que o WordMF vai mudar, tá? Um pouco, porque eu só coloquei lá as datas macros, né? Tipo, ah, vai ser dois meses, né? Vai ser um mês terminando essa. E aí provavelmente mude só enquanto eu não faço documento nosso aqui também.  
**Gustavo Akira Uekita:** Ainda vai ter minhas Ainda vai ter minhas férias no meio do caminho.  
**Guilherme Malinski:** Vai ter também quem que liberou,  
**Henrique Luiz Sousa:** eh  
**Guilherme Malinski:** hein? Vamos cancelar então. Brincadeira. Tô zoando.  
**Henrique Luiz Sousa:** aqui você tá de férias, mas os seus botes continuam trabalhando, hein? alimenta eles aí para continuar entregando.  
**Luiz Morais:** Ai falar em bote. Ó,  
**Henrique Luiz Sousa:** Eh,  
**Luiz Morais:** eu criei aqui um Luiz Lab. É só para projetos pessoal brincar que eu colocar a senha aí tem uns botezinhos aqui que ele fica fazendo projeto para mim,  
**Henrique Luiz Sousa:** aí sim,  
**Luiz Morais:** só que eu não acesso aqui no no trabalho,  
**Henrique Luiz Sousa:** cara.  
**Luiz Morais:** óbvio, né?  
   
 

### 00:32:20

   
**Luiz Morais:** Só horário livre e quando eu tô na rua também eu olho se ele terminou e peço para  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** ele continuar.  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** Legal. Tá onde isso?  
**Gustavo Akira Uekita:** Legal.  
**Henrique Luiz Sousa:** O Luiz Lev tá na Amazon.  
**Luiz Morais:** Eu criei um não local web e mais  
**Henrique Luiz Sousa:** Ah.  
**Luiz Morais:** barato.  
**Gustavo Akira Uekita:** Local web. No,  
**Luiz Morais:** A Amazon ia ser um custo enorme porque eu já pago R.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** Aí pagar mais a Amazon ia ser muito caro. Eu criei só o domíniozinho na Golder.  
**Gustavo Akira Uekita:** Ja.  
**Luiz Morais:** Aí criei o contratei um VTS Local Web, instalei lá a VTSinha de 8 GB mais ou menos e aí instalei o Open Code,  
**Henrique Luiz Sousa:** Mhm. Mhm.  
**Luiz Morais:** coloquei os agentes e essas coisas. E aí e tem o chat,  
**Henrique Luiz Sousa:** Sì.  
**Luiz Morais:** posso acessar o mesmo chat que a gente fala que a gente conversa no  
**Gustavo Akira Uekita:** Угуm.  
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** mesmo chat que a gente faz e o web aqui, ele acessa remotamente também.  
   
 

### 00:33:11

   
**Luiz Morais:** Aí dá para ver aí eu criei umas skills que eu consigo rodar comando através do chat.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** Eu criei um eu criei um um arquivo SSH e quando eu digito barra cmd, aí eu consigo rodar comando na VPS sem ter que entrar na VPS só pelo chat.  
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** Justo  
**Luiz Morais:** Eu  
**Henrique Luiz Sousa:** quando vai sobrando um tempinho, eu tô brincando com open já viram?  
**Gustavo Akira Uekita:** já.  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** Bom,  
**Luiz Morais:** tenho vontade de instalar o Open Cloud de tirar esse aqui e colocar o Open  
**Henrique Luiz Sousa:** Aí,  
**Gustavo Akira Uekita:** e vou vou ser bem sincero,  
**Henrique Luiz Sousa:** deixa eu ver.  
**Gustavo Akira Uekita:** eu tô rodando tudo interno aqui dentro da minha da máquina da empresa,  
**Luiz Morais:** Cloud.  
**Gustavo Akira Uekita:** assim, tipo, eu não sei se podia instalar, mas tá instalado. Aí depois,  
**Henrique Luiz Sousa:** Eh,  
**Gustavo Akira Uekita:** se não puder, eu peço desculpas pro pessoal de segurança.  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** Mas assim,  
**Henrique Luiz Sousa:** Eh,  
**Gustavo Akira Uekita:** eu eu tô eu tô brincando com várias coisinhas também, tipo, eu tô rodando muito modelo do interno na máquina,  
   
 

### 00:33:54

   
**Henrique Luiz Sousa:** Eh,  
**Gustavo Akira Uekita:** judiando do Mac,  
**Luiz Morais:** criei tudo. Eu criei um guito.  
**Gustavo Akira Uekita:** mas  
**Luiz Morais:** Eu criei um uma conta de GV só para isso, porque eu sou eu sou meio cismado. Olha, legal.  
**Gustavo Akira Uekita:** aí também é bom.  
**Luiz Morais:** Chama tempo para brincar com o open cloud também.  
**Gustavo Akira Uekita:** Isso daí é bom, hein,  
**Henrique Luiz Sousa:** aí eu instalei ele aqui,  
**Gustavo Akira Uekita:** Henrique?  
**Henrique Luiz Sousa:** ó.  
**Luiz Morais:** Massa.  
**Henrique Luiz Sousa:** Aí eu ainda não tô manjando muito não, tá? Ele tem um chatzinho aqui, você consegue criar os agentes, né? Trazer as skills para ele. Mas aí eu já fiz uma integraçãozinha legal.  
**Gustavo Akira Uekita:** Sì.  
**Henrique Luiz Sousa:** Eu é que não tá sobrando tempo para para zoar para zoar com ele aqui para testar. Mas ó, quer ver? Ó, deixa eu pegar um Telegram aqui. Cadê meu Telegram?  
**Luiz Morais:** É tanta automação para para automatizar nossas tarefas que a gente aquare não tem mais  
**Henrique Luiz Sousa:** Eh, vou ter que configurar a janela inteira,  
   
 

### 00:34:44

   
**Luiz Morais:** tempo.  
**Gustavo Akira Uekita:** O o Graças a Deus.  
**Henrique Luiz Sousa:** cara.  
**Gustavo Akira Uekita:** O e o open code tá me economizando bastante tempo, cara.  
**Luiz Morais:** É  
**Henrique Luiz Sousa:** É aqui,  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** mass.  
**Gustavo Akira Uekita:** eu tô conseguindo estudar sobre open hag esses  
**Henrique Luiz Sousa:** ó.  
**Gustavo Akira Uekita:** dias.  
**Henrique Luiz Sousa:** Eu tava, eu tava configurando o Trelo agora para, Opa,  
**Gustavo Akira Uekita:** Just.  
**Henrique Luiz Sousa:** vocês estão vendo meu,  
**Luiz Morais:** Ah, eu tô tentando o MCP do Noxo.  
**Gustavo Akira Uekita:** Estamos sim.  
**Henrique Luiz Sousa:** meu Telegram aqui, ó? É, por exemplo, ó, com eh liste o conteúdo do de meus documentos. Vamos ver se ele vai falar aqui.  
**Gustavo Akira Uekita:** Deixa eu ver  
**Henrique Luiz Sousa:** Ah, tá pedindo permissão aqui porque ele não tinha  
**Gustavo Akira Uekita:** quantas.  
**Henrique Luiz Sousa:** ainda.  
**Luiz Morais:** Vamos  
**Henrique Luiz Sousa:** Ó lá, ó.  
**Luiz Morais:** lá.  
**Henrique Luiz Sousa:** Aí você, tipo, ele já ele já tá conectado na máquina. Eu mandei ele limpar a pasta downloads aqui, ele já deletou tudo.  
**Luiz Morais:** É.  
**Gustavo Akira Uekita:** Caraca,  
   
 

### 00:35:46

   
**Luiz Morais:** Aí, Henrique,  
**Henrique Luiz Sousa:** Aí você  
**Gustavo Akira Uekita:** legal.  
**Luiz Morais:** eu criei o o comandinho que eu criei, Henrique, por exemplo, aí eu tenho essa parte daí,  
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** Serasa. Aí se eu digitar barracmaza, ele entra, ele vai navegando. Eu criei um skillzinho,  
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** eu tipo navego como se fosse no próprio  
**Henrique Luiz Sousa:** Ah,  
**Luiz Morais:** terminal.  
**Henrique Luiz Sousa:** da hora aí. Então agora, tipo, ele já tá lendo, ele tá vendo isso aqui. Aí, o próximo passo que eu vou fazer é vou conectar ele no meu e-mail. gostaria, né, que ele lesse meus e-mails e gerasse tudo lists para mim, baseado no e-mail, no que chega ali. Então, aí depois eu vou tentar filtrar as coisas do Serasa para pra gente para ir gerando relatórios, né? O meu objetivo é baseado nos chamados que a gente abriu com o Serasa,  
**Gustavo Akira Uekita:** Pera.  
**Henrique Luiz Sousa:** eu quero que ele eh relacione os números de chamado que o Serasa deu, o tempo de abertura e o RCA que o Serasa respondeu.  
   
 

### 00:36:39

   
**Luiz Morais:** Massa.  
**Gustavo Akira Uekita:** E eu eu tô automatizando agora a parte de ra para tr. Tô estudando open pra gente consumir menos token,  
**Luiz Morais:** А  
**Gustavo Akira Uekita:** porque 100.000 1 tokens por execu por tarefa tá me matando um pouco.  
**Henrique Luiz Sousa:** É, é muito  
**Gustavo Akira Uekita:** É, é muito token, cara. Principalmente para atividades muito grandes. Por exemplo, tem algumas atividades que a gente tinha escrito que estavam bem grandinhos, é porque não tem como dividir também. E cara,  
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** é tipo assim, eu gastei 200.000, 300.000 1 tokens e uma atividade. É, principalmente por causa que era uma era uma tarefa bem complexa, mas era mas tipo assim,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** é gastar 300.000 o e eu e eu tô  
**Henrique Luiz Sousa:** Ainda é muito.  
**Gustavo Akira Uekita:** querendo também fazer uma algumas algumas automações, principalmente pra gente fazer diagnóstico, eh, principalmente dos diagnósticos de curso de documentoscopia e biometria para eu não ter que  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** fazer o apavuro, que é sempre pegar lá do RESH, pegar as pegar RES, pegar a parte de document, puxar de document, puxar de puxar o ID de PDA, pegar o PDA e mandar para pegar em trust o resultado,  
   
 

### 00:37:57

   
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** por causa que esse é o fluxo para você pegar o detalhamento do de documentos copia digital.  
**Luiz Morais:** A gente tá pensando o quê?  
**Henrique Luiz Sousa:** Pode crer.  
**Luiz Morais:** Aí juntando MCP com sub agentes, ele faz isso  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** também.  
**Gustavo Akira Uekita:** Eu tava pensando em fazer uma tomação para que os agentes mesmos fazam isso para mim, tragam, tragam, por exemplo, um mensal, um relatório, façam um relatório mensal pra gente, pra gente ter uma noção se, ah, melhorou, piorou, de acordo com o mês passado, mês retrasado, pra gente ter uma noção também, pra gente saber quais são os principais motivos de recusa de de alguma coisa. por exemplo, lá tivemos muitos recusos por causa de não passiva de análise, aí já saberia e aí dar  
**Luiz Morais:** É isso. Boa. podia ter iniciativas assim,  
**Gustavo Akira Uekita:** diagnósticos.  
**Luiz Morais:** Henrique, pra gente criar agentes internos para ele ficar analisando e propondo melhorias para para alimentar o backlog da gente com base nessas análises, né?  
**Gustavo Akira Uekita:** É que eu não sei se viria para algumas coisas viriam para catóol,  
   
 

### 00:38:53

   
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** Kto deve ser uma boa para KT,  
**Gustavo Akira Uekita:** outras viriam pra gente.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Aquela hora, aquela hora que a gente é que senão a gente taca muita coisa para catol  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** É, daqui a pouco vai tá Graç,  
**Gustavo Akira Uekita:** também.  
**Henrique Luiz Sousa:** Então é, a gente tem um backlog de catelió,  
**Luiz Morais:** mas criar  
**Henrique Luiz Sousa:** tá? E esse backlog tem que assistir, não tem jeito. Eh, pensa que Cateló é uma extensão do nosso time, entendeu? Hoje tá com eles, mas a hora que a gente fechar essa fase de  
**Gustavo Akira Uekita:** Kedi  
**Henrique Luiz Sousa:** de cateló e e focar nessas entregas, isso vai voltar para nós, entendeu? Então, alimentar o backlog é importante. Aí a gente pode ir alimentando em trust sobre demanda, vai movendo para lá ou já vai fazendo coisas que facilitem a visualização lá também, mas em algum momento isso vai voltar para nós. Esse esse movimento da gente ter catelhó não vai ser para sempre.  
**Gustavo Akira Uekita:** Eh, graças a Deus é muito confuso na minha cabeça, mas eh eu então o que que eu tava pensando em fazer?  
   
 

### 00:40:06

   
**Gustavo Akira Uekita:** A gente taca tudo que a gente acha que é cató para suporte, por causa que aí a gente manteria tudo no mesmo épico, né? O que é a KTLO,  
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** a gente poderia compartilhar com o time de KTLO de um jeito mais fácil,  
**Luiz Morais:** Угу.  
**Gustavo Akira Uekita:** mas ao mesmo tempo a gente estaria de alimentando isso em trust.  
**Henrique Luiz Sousa:** É, você  
**Gustavo Akira Uekita:** Aí a gente não teria isso.  
**Luiz Morais:** M.  
**Henrique Luiz Sousa:** fala.  
**Gustavo Akira Uekita:** O o nosso époco de suporte que é o RBO, não vou lembrar o nome,  
**Henrique Luiz Sousa:** Ah,  
**Gustavo Akira Uekita:** eu não vou lembrar o número, mas é RBO alguma coisa. A gente tá alimentando ele faz um tempo já.  
**Henrique Luiz Sousa:** eh, a gente tem uns labels também que dá para pôr, né, nos cards.  
**Gustavo Akira Uekita:** Sim,  
**Henrique Luiz Sousa:** A gente pode pôr um label de KTL. Que que vocês acham?  
**Gustavo Akira Uekita:** pode ser por causa que eu eu tô eu tô colocando algumas atividades de biometria  
**Luiz Morais:** О.  
**Henrique Luiz Sousa:** Deixa eu ver.  
**Gustavo Akira Uekita:** app como melhorias, ã algumas adicionar logs também para facilitar a parte de monitorir e e  
   
 

### 00:41:05

   
**Henrique Luiz Sousa:** Como que o label aparece?  
**Gustavo Akira Uekita:** também para e também para adicionar alguns blogs em no mobile BFF por causa  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** que são coisas diferentes, né? A gente tem o nosso BFF, mobile tem um deles. Então eu tô querendo fazer essa parte mais abrang para abranger melhor as outras partes.  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** A gente também tem uma monitoria melhor das outras partes. E a gente não sofreu com, por exemplo, mudanças em trust, quebrando o PFF sem quem quebrando app sem a gente saber, porque isso é ruim. H, além do que o time de app tá mexendo bastante com biometria app agora eles estão bem eles estão bem conectados com biometria app.  
**Luiz Morais:** estão usando a nossa mesmo,  
**Gustavo Akira Uekita:** Então eu acho isso,  
**Luiz Morais:** né? Já criando outra não,  
**Gustavo Akira Uekita:** isso eles estão usando a nossa,  
**Luiz Morais:** mas  
**Gustavo Akira Uekita:** só que eles estão colocando no CMS deles, eles estão verificando quais os parâmetros que eles vão colocar no CMS e assim por diante.  
**Luiz Morais:** depois aquele acho que poderia fazer algumas coisas,  
**Gustavo Akira Uekita:** Ja.  
**Luiz Morais:** não sei se é de KLO para talvez já juntar o repositório, aqueles três repositórios em um, né?  
   
 

### 00:42:15

   
**Luiz Morais:** Facilitar o Word, a criação,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** fazer algumas coisinhas para facilitar o setup.  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** Ô Akira, eh,  
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** faz sentido se manter no de suporte mesmo que você comentou, viu? A gente pode manter lá. Eh, acho que fica visual paraa gente eh paraa gente olhar.  
**Gustavo Akira Uekita:** beleza.  
**Luiz Morais:** É o RBO 16. RBO.  
**Henrique Luiz Sousa:** Eu tava testando aqui o label,  
**Luiz Morais:** Yeah.  
**Henrique Luiz Sousa:** mas ele não fica visível depois paraa gente entender ali que tá  
**Gustavo Akira Uekita:** Hum. Beleza.  
**Henrique Luiz Sousa:** acontecendo.  
**Gustavo Akira Uekita:** Eh, ô Henrique, depois você vê as respostas que eu dei lá pro Vinícius, eu respondi a ele todas as perguntas que eles mandaram.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Só eu só não marquei vocês usei o Rodolfo para ver se vocês querem adicionar algum ponto,  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** colocar alguma coisa de gerência, né, mesmo para eles. Mas as respostas técnicas eu já respondi, já sintetizei para eles o que que acontece, quais são os pontos,  
   
 

### 00:43:08

   
**Henrique Luiz Sousa:** Bora.  
**Gustavo Akira Uekita:** qual grupo eu recomendo que eles coloquem o novo tipo também.  
**Henrique Luiz Sousa:** Uhum. Tá, eu vou dar uma olhada lá também.  
**Gustavo Akira Uekita:** Eu tô marcando Rodolfo,  
**Henrique Luiz Sousa:** Beleza.  
**Gustavo Akira Uekita:** mas eu não sei se eu tiveria marcar o Rodolfo. Eu marco Rodolfo  
**Henrique Luiz Sousa:** Sim, ele é nosso STF.  
**Gustavo Akira Uekita:** mesmo.  
**Henrique Luiz Sousa:** Pelo menos estar por dentro, ele deveria.  
**Gustavo Akira Uekita:** Ah, não.  
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** Aqui vai que ele tá fazendo outras coisas,  
**Henrique Luiz Sousa:** o foco é não,  
**Gustavo Akira Uekita:** etc.  
**Henrique Luiz Sousa:** mas ele é é importante a gente ir dando contexto para ele. Ele não consegue ainda nos ajudar aqui,  
**Gustavo Akira Uekita:** Eu  
**Henrique Luiz Sousa:** mas vale vale a gente ir ir passando.  
**Gustavo Akira Uekita:** tô marcando ele sempre, então, basicamente ele ele vai ser notificado.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** As as únicas questões é que document é uma é um serviço que a gente tá meio que negligenciando um pouco em relação à documentação.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** É uma coisa que eu percebo e seria cater ou não?  
   
 

### 00:43:58

   
**Henrique Luiz Sousa:** Tá. A documentação. Vou te falar uma coisa que o que o Ronaldo me falou, tá? Depende do ponto de vista.  
**Gustavo Akira Uekita:** Que é isso?  
**Henrique Luiz Sousa:** Ai, ai,  
**Gustavo Akira Uekita:** Então deixa que nós faz.  
**Henrique Luiz Sousa:** ai.  
**Gustavo Akira Uekita:** Tudo bem,  
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** a gente faz.  
**Henrique Luiz Sousa:** cara, eh, tá, é difícil, difícil. Tem, tem demandas que são mais difíceis definir para onde deveriam ir.  
**Gustavo Akira Uekita:** É  
**Henrique Luiz Sousa:** Eh, o depende do ponto de vista foi o que ele,  
**Gustavo Akira Uekita:** just.  
**Henrique Luiz Sousa:** eu perguntei para ele assim, falei: "Ô, Ronaldo, essas otimizações que a gente tem feito eh de documentoscopia, por exemplo, né? Isso seria mesmo KLO ou será que não deveria estar em trust?" Aí ele falou: "Cara,  
**Gustavo Akira Uekita:** Ч.  
**Henrique Luiz Sousa:** depende do ponto de vista olhando para isso aí. Pode, você pode olhar do ponto de vista de que você tá melhorando a experiência do produto e que você, né, aí já são palavras minhas, né, que você tá reduzindo a quantidade de chamados de clientes perdidos e aí faz todo sentido tá lá em KLO, mas também pode ser uma coisa de projeto, né, de evolução do da ferramenta.  
   
 

### 00:45:20

   
**Gustavo Akira Uekita:** Да,  
**Henrique Luiz Sousa:** Eh,  
**Gustavo Akira Uekita:** продукция.  
**Henrique Luiz Sousa:** a gente tá meio que indo  
**Luiz Morais:** É, talvez cuidado da documentação. cuidar da documentação, refinar,  
**Henrique Luiz Sousa:** pelo  
**Luiz Morais:** seja KTLO, mas criar documentação pode ser, né?  
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** É,  
**Henrique Luiz Sousa:** é,  
**Gustavo Akira Uekita:** é que entra nos dois pontos.  
**Luiz Morais:** É,  
**Henrique Luiz Sousa:** é.  
**Luiz Morais:** fica mais  
**Henrique Luiz Sousa:** Tem uma zona cinzenta dos dois,  
**Gustavo Akira Uekita:** Você é uma linha bem entre criar e  
**Henrique Luiz Sousa:** né? É. Uhum.  
**Luiz Morais:** cinzenta.  
**Gustavo Akira Uekita:** refinar por causa que tipo fica ali,  
**Henrique Luiz Sousa:** Pois é. Mas é, é,  
**Gustavo Akira Uekita:** né?  
**Henrique Luiz Sousa:** a gente vai no dia a dia ali tentando definir a melhor estratégia,  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** mas nesse caso vamos fazer aqui a documentação, vamos atualizar.  
**Luiz Morais:** É,  
**Henrique Luiz Sousa:** Eh,  
**Luiz Morais:** principalmente como a tem mais contexto,  
**Henrique Luiz Sousa:** eu vou  
**Luiz Morais:** talvez seja indicado, né?  
**Gustavo Akira Uekita:** Eh, mas beleza. Então, a gente faz aqui dentro mesmo,  
**Henrique Luiz Sousa:** é,  
**Gustavo Akira Uekita:** não tem problema. As coisas de app eu vou deixar anotado, mas eu não sei se a gente vai pegar ou eles vão pegar. Então, vou colocar como o squad, vou colocar como suporte. Então,  
**Henrique Luiz Sousa:** tá bom.  
**Gustavo Akira Uekita:** é por causa que são melhorias de log, melhorias de parâmetros também, adição de parâmetros que eu percebi que uma hora vai precisar, mas não por enquanto. Eh, e isso vai gerando mais coisas pra gente fazer,  
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** né? são melhorias de produto, mas ao mesmo tempo seria uma melhoria da experiência do cliente e e seria melhoria também de CL, a vida de Cató também. Então fica ali no os três seria bem estranho. Eh, e por enquanto é isso, pessoal, para não tomar muito mais tempo de vocês, um bom almoço. Um bom almoço, pessoal, que daqui já é 11 horas. Bom, valeu, pessoal.  
   
 

### A transcrição foi encerrada após 00:47:07

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr