# ð Observações  

 mai. 15, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MTVUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?usp=drive_web&tab=t.yckkdbqpy962) 

  
  

### Resumo

Revisão da integração do SDK, estratégia de rollout e arquitetura para otimizar processos de desenvolvimento técnico.  
  
**Integração do SDK Unico**  
Complexidade técnica do SDK limita a escalabilidade de domínios. Decisão de manter armazenamento de chaves atual por velocidade.  
  
**Estratégia de Rollout**  
Rollout do SDK limitado a 10% para monitoramento de estabilidade. Fluxo paralelo de contingência será desenvolvido.  
  
**Arquitetura e IA**  
Arquitetura hexagonal adotada via ADR 004. Uso de agentes de IA focado em tarefas de alta repetitividade.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Solicitar fluxo de validação: Solicitar ao time de benefícios a geração de um fluxo para validação com o novo SDK.
  - \[Gustavo Akira Uekita, Henrique Luiz Sousa, Luiz Morais, Thiago Lobo Da Silva\] Testar SDK em produção: Realizar o teste do novo SDK em ambiente de produção com o time de benefícios, mantendo o acompanhamento por 1 hora.
  - \[A equipe\] Ativar Unico: Ativar o uso da Unico em 10 por cento entre segunda e terça-feira.
  - \[A equipe\] Desenvolver contingência: Desenvolver a feature de contingência do SDK para outros fluxos em paralelo.
  - \[Gustavo Akira Uekita\] Criar tarefas: Criar as tarefas de desenvolvimento do SDK e o spike de refatoração no sistema de gestão de projetos.
  - \[Gustavo Akira Uekita\] Documentar diretrizes: Documentar as diretrizes de uso de host e chave para novos produtos que utilizarem o SDK.
  - \[O grupo\] Criar épico refatoração: Elaborar um épico para reestruturar a arquitetura das aplicações backend conforme definido na reunião.
  - \[O grupo\] Documentar arquitetura backend: Registrar os detalhes e padrões da nova arquitetura de quatro camadas adotada.
  - \[Gustavo Akira Uekita\] Comunicar nova demanda: Registrar e informar aos interessados sobre a nova regra identificada, mantendo o equilíbrio sobre a estimativa de esforço.

  
  

### Detalhes

  - **Desafios na Integração do Unico SDK**: Gustavo Akira Uekita e Thiago Lobo Da Silva discutem as dificuldades na integração do SDK da Unico, mencionando a necessidade frequente de responder a perguntas detalhadas do fornecedor sobre o uso dos SDKs. Eles observam que a complexidade de gerenciar múltiplos SDKs gera uma carga de trabalho adicional para a equipe ([00:00:00](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.k9nhzy898rzs)).
  - **Conclusão de Treinamento Obrigatório**: Thiago Lobo Da Silva informa que concluiu o treinamento obrigatório, e Gustavo Akira Uekita confirma que também o realizou ([00:02:51](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.zhab12spv245)).
  - **Votação do Sindicato**: Gustavo Akira Uekita e Thiago Lobo Da Silva comentam sobre a votação do sindicato, observando que, embora o reajuste de 4% possa ser visto negativamente, a inclusão do aumento na PPR (Participação nos Lucros e Resultados) torna a proposta aceitável ([00:04:09](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.k0f65ennypi2)).
  - **Atualização do SDK**: Thiago Lobo Da Silva e Gustavo Akira Uekita observam a inflação oficial de 4.22% e confirmam que o novo SDK da Unico foi disponibilizado no canal do Slack para análise ([00:05:12](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.1uuf30lr470c)).
  - **Segurança e Implementação do SDK**: Gustavo Akira Uekita e Henrique Luiz Sousa discutem a segurança do novo SDK, avaliando se há riscos na validação de contas ([00:05:12](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.1uuf30lr470c)). Luiz Morais sugere a injeção do host via cabeçalho para evitar alterações em contratos, o que é debatido como uma solução técnica ([00:06:10](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.4wzlz86ubcqe)).
  - **Estratégia de Rollout do Unico**: Henrique Luiz Sousa solicita que o rollout da Unico para o time de benefícios seja feito em 10%, com a equipe monitorando os dados por algumas horas para análise antes de expandir ([00:08:03](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.fhkaiiiv8s9j)). A equipe decide realizar a ativação de forma colaborativa, compartilhando telas por um período de 30 minutos a 1 hora para garantir a estabilidade ([00:09:16](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.7ey1hhnqoug)).
  - **Desenvolvimento de Contingência**: A equipe decide seguir com o ajuste paralelo do SDK para que ele funcione como contingência para outros fluxos, mesmo que o foco imediato seja o teste em benefícios ([00:09:16](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.7ey1hhnqoug)). O plano é ter o ajuste pronto entre segunda e terça-feira ([00:10:28](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.xy69s189re89)).
  - **Gestão de Projetos e Tickets**: Gustavo Akira Uekita e Luiz Morais revisam o status de tickets e spikes, incluindo o componente de residência, que deve ser concluído até segunda ou terça-feira ([00:12:35](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.ila7pb1eix8g)).
  - **Estratégia de Migração para Monorepo**: Luiz Morais apresenta três planos para a migração, variando de manter a estrutura atual até a refatoração completa com API Composition ([00:14:06](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.1kadeoocr9xj)). A equipe decide, após discussão, não adotar GraphQL devido aos riscos de latência e instabilidade na infraestrutura, optando por um caminho que mantém a estabilidade ([00:15:37](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.ppcyahl7gjha)) ([00:19:11](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.n66wtgefir52)).
  - **Estimativas e Uso de IA**: Luiz Morais discute as estimativas de tempo para a migração, utilizando o método de análise otimista/pessimista com o auxílio do assistente de IA "Cláudio" ([00:15:37](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.ppcyahl7gjha)) ([00:21:15](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.d9lfmfv1lw1f)). A equipe concorda que a revisão de PRs longos e complexos consome tempo significativo, sendo necessário cuidado para não comprometer a produtividade ([00:22:10](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.ak5jt6l8xwxw)).
  - **Limitações Técnicas do Unico SDK**: Gustavo Akira Uekita explica que o SDK exige uma chave única para cada host, o que impede o uso de domínios genéricos como coringa (asterisco) ([00:23:14](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.2lad3wui7u9q)) ([00:24:58](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.t43nd44a2wa8)). Eles concluem que a solução não escala facilmente, pois cada novo produto ou domínio exigirá a configuração de uma nova chave ([00:24:09](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.69vl054mobx)).
  - **Estratégia de Armazenamento de Chaves**: A equipe delibera sobre armazenar as chaves em banco de dados com criptografia ou via variáveis de ambiente ([00:25:57](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.q44aqubypaeg)) ([00:27:49](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.rgehggfs9ncd)). Optam, por questões de velocidade, manter a abordagem atual de curto prazo, planejando uma refatoração futura para uma solução mais escalável em banco de dados ([00:28:48](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.83yfq0cuq606)).
  - **Documentação de Processos**: Henrique Luiz Sousa e Gustavo Akira Uekita enfatizam a importância de documentar claramente que, para qualquer host fora do padrão, os produtos devem contatar a equipe para a configuração das chaves necessárias ([00:30:02](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.yhrrdghqin6b)).
  - **Arquitetura e Revisão de PRs**: Gustavo Akira Uekita e Luiz Morais revisam os PRs de Aurélio, que centralizam mappers de DTOs para Command/Query ([00:31:53](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.v0mgroadebfa)). Eles avaliam positivamente a adoção de conceitos de arquitetura hexagonal e limpa, conforme descrito na ADR 004, que propõe uma estrutura de 4 camadas para aplicações backend ([00:34:18](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.uzv21e3nxf4l)) ([00:36:20](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.jemylamxdyo)).
  - **Comunicação de Demandas Externas**: A equipe discute como comunicar a nova regra de host/chave do Unico aos interessados sem parecer ineficiente ([00:41:43](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.bkgp6s4rhrmd)). Decidem adotar uma fala que apresente a demanda como uma regra nova identificada ontem, demonstrando boa vontade sem assumir falha no planejamento inicial do spike ([00:43:33](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.azfukjtekjgv)).
  - **Experiência com Ferramentas de IA (Paper Clip)**: Luiz Morais compartilha a experiência de testar a ferramenta "Paper Clip" para orquestrar agentes de IA (CEO, Dev, QA) em uma VPS ([00:47:06](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.yni724w2uees)) ([00:52:30](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.qa7i6jtba18)). Eles discutem o uso de GPT Plus com DeepSeek como fallback para otimizar custos e a eficácia da ferramenta em automatizar tarefas repetitivas ([00:49:02](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.jtdjze4hn031)) ([00:52:30](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.qa7i6jtba18)).
  - **Limites da Automação**: A equipe conclui que, embora a automatização com agentes de IA seja promissora, o custo de instrumentação pode superar o benefício em demandas que não possuem alta repetitividade ([00:50:01](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.s2t2ohyvvlxo)) ([00:54:54](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.4ytcj6ne8dwn)). Eles concordam em continuar explorando a tecnologia com cautela, focando onde faz sentido para o ganho de produtividade a longo prazo ([00:53:51](https://docs.google.com/document/d/11V4U6lVx36D54C4ELBF-svYKo3micI32LMcPY022SPE/edit?ouid=108913238464406425154#heading=h.gkklbebgf4rv)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=1mjeMfZ4g73EWPHtp69EDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 15 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Fala tchau. Bom dia.  
**Thiago Lobo Da Silva:** Bom dia. Beleza.  
**Gustavo Akira Uekita:** Cara, negócio da Unico tá tá  
**Thiago Lobo Da Silva:** Tá tomando um  
**Gustavo Akira Uekita:** naquelas  
**Thiago Lobo Da Silva:** caminho.  
**Gustavo Akira Uekita:** que eu falo assim, só me gera outro SDK aqui, cara.  
**Thiago Lobo Da Silva:** Sim.  
**Gustavo Akira Uekita:** Tipo assim, não precis tanta pergunta. Ela pergunta: "Ah, se é um hubo falando assim, não vou as entradas. Cliente pode fazer só, pode ser cliente pode ter só um link de biometria ou tá estrando pela experiência. Eh, e eu não sei porque o fornecedor precisa desses pormenores, mas tudo bem.  
**Thiago Lobo Da Silva:** Mano,  
**Gustavo Akira Uekita:** Para mim tinha que, para mim tinha que ser mais fácil, porque, cara, era só adicionar o rost lá, funcionar tudo certinho, mas não, ele Tem que criar vocêk aqui. Aí vai ter que ter dois SDK aqui dentro de biometri biometri e ficar vendo o host para ver se a gente faz a ou faz B. Faz aí, cara. Como você tá?  
**Thiago Lobo Da Silva:** Tudo certo?  
   
 

### 00:02:51

   
**Thiago Lobo Da Silva:** Se friou, hein?  
**Gustavo Akira Uekita:** Foi aí, cara. Nossa Senhora.  
**Thiago Lobo Da Silva:** Да.  
**Gustavo Akira Uekita:** Tá com eu ainda tô mais tranquilo que aqui dentro do apartamento até que é quente. Mas nossa  
**Thiago Lobo Da Silva:** É, então,  
**Gustavo Akira Uekita:** senhora  
**Thiago Lobo Da Silva:** exatamente.  
**Gustavo Akira Uekita:** cara, semana que vem a gente semana que vem a gente tem que ir lá, né, pô? Que isso?  
**Thiago Lobo Da Silva:** Ne.  
**Gustavo Akira Uekita:** Justo da semana de impér Cara, pior que vendo foi tipo do nada. Antes estava quente, estava tranquilo o tempo, pá. Chegou perto da semana de impé já começar assim, ó, esferiar,  
**Thiago Lobo Da Silva:** Mano,  
**Gustavo Akira Uekita:** chor,  
**Thiago Lobo Da Silva:** parce quando Eu quando eu ia mais frequentemente, sempre chovia, meu.  
**Gustavo Akira Uekita:** né? É, é  
**Thiago Lobo Da Silva:** Era clássico.  
**Gustavo Akira Uekita:** triste.  
**Thiago Lobo Da Silva:** Deixa eu ver. Ah, terminei ontem. Tava vendo Carindário aqui.  
**Gustavo Akira Uekita:** Ah,  
**Thiago Lobo Da Silva:** Acabei ontem o treinamento  
   
 

### 00:04:09

   
**Gustavo Akira Uekita:** boa.  
**Thiago Lobo Da Silva:** obrigatório.  
**Gustavo Akira Uekita:** Eu eu já fiz também, cara. Pior que Ah, você viu o e-mail do do sindicato para acessar assia do sindicato? Tem que fazer cadastro em outra. Tem que fazer cadastro outro negócio. Trisa.  
**Thiago Lobo Da Silva:** Não é, mano. Rei de B, tem que tem que votar,  
**Gustavo Akira Uekita:** É cara,  
**Thiago Lobo Da Silva:** né, a favor. Claro,  
**Gustavo Akira Uekita:** você não vai voltar  
**Thiago Lobo Da Silva:** cara. Vou te falar, se fosse só, se fosse só os 4%, eu acho que eu votaria contra.  
**Gustavo Akira Uekita:** Ah, não. Aí,  
**Thiago Lobo Da Silva:** Não,  
**Gustavo Akira Uekita:** mas  
**Thiago Lobo Da Silva:** como inclui o aumento na PPR, né?  
**Gustavo Akira Uekita:** é é uma coisa coloca tudo junto pra gente botar.  
**Thiago Lobo Da Silva:** Ah, isso é o jogo. Tá tudo bem,  
**Gustavo Akira Uekita:** Ah,  
**Thiago Lobo Da Silva:** né?  
**Gustavo Akira Uekita:** cara, não tem muito o que fazer,  
**Thiago Lobo Da Silva:** Bem, é, é o jogo.  
   
 

### 00:05:12

   
**Gustavo Akira Uekita:** né?  
**Thiago Lobo Da Silva:** Tá tudo certo.  
**Gustavo Akira Uekita:** Bom dia, Luiz.  
**Thiago Lobo Da Silva:** E aí, Luiz? Beleza.  
**Luiz Morais:** Beleza.  
**Thiago Lobo Da Silva:** É porque também eu eu fiquei assim ficou acho que foi 4:22,  
**Luiz Morais:** Да.  
**Thiago Lobo Da Silva:** né? 4:20 e pouco a inflação oficial, mano. Por 0.20 pontos,  
**Gustavo Akira Uekita:** Sì.  
**Thiago Lobo Da Silva:** mano. Pelo amor de Deus, tudo bem, né? Quem sou eu? Mas fosse o caso.  
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** Fala aí, Henrique.  
**Gustavo Akira Uekita:** B de  
**Henrique Luiz Sousa:** Bom  
**Gustavo Akira Uekita:** gente até  
**Luiz Morais:** Bom  
**Henrique Luiz Sousa:** dia.  
**Luiz Morais:** dia.  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** que nos enviou o SBK aqui de Pen Prod no Slat lá no grupo o novo SDK aqui.  
**Henrique Luiz Sousa:** Hum. Mandou lá para todo no canal para todo  
**Gustavo Akira Uekita:** Exato.  
**Henrique Luiz Sousa:** mundo.  
**Gustavo Akira Uekita:** Eu eu tava eu eu tô eu tô analisando isso. Falei: "É, OK,  
   
 

### 00:06:10

   
**Henrique Luiz Sousa:** Parece seguro.  
**Gustavo Akira Uekita:** eu acho seguro, gente. Vocês acham? Não, não viola nenhum tipo de segurança de da  
**Henrique Luiz Sousa:** Interessante.  
**Gustavo Akira Uekita:** informação.  
**Luiz Morais:** Só dá para criar uma conta fake, validar ela e pedir o empréstimo.  
**Gustavo Akira Uekita:** Exato. Chama, ela tá pedindo data de data de virada. Eu tô assim, ó, pessoal. Eu eu d bo  
**Henrique Luiz Sousa:** A data de virada tá dependendo agora da deles. É.  
**Gustavo Akira Uekita:** da boa d boa vontade do seu sistema funcionar.  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** Mas assim, a gente tem esse desenvolvimento para fazer, eu vou criar tarefa pra gente fazer também. Eh, mas a gente só tem um pequeno desenvolvimento para fazer, né? Então, frontend, já que é só sdq aqui que  
**Luiz Morais:** Tava pensando em passar o rosto via cabeçalho,  
**Gustavo Akira Uekita:** muda.  
**Luiz Morais:** viaber. O que vocês acham? A gente não tem que mexer em contrato, nada. Aí o próprio front injeta o host no nos readers.  
   
 

### 00:07:07

   
**Luiz Morais:** Aí o back pega e aí seleciona  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** aí.  
**Gustavo Akira Uekita:** não, não é nem APQ, cara. É só o STK aqui mesmo. Eu não tenho mudança de API aqui. Mas então a gente só tem as questões de  
**Thiago Lobo Da Silva:** อ  
**Gustavo Akira Uekita:** SDK.  
**Luiz Morais:** M.  
**Henrique Luiz Sousa:** É uma chave diferente na SDK para cada URL,  
**Gustavo Akira Uekita:** Isso,  
**Henrique Luiz Sousa:** tá? E eles ajeitaram,  
**Gustavo Akira Uekita:** isso,  
**Henrique Luiz Sousa:** eles alteraram lá pra gente validar com benefícios agora ou ainda não?  
**Gustavo Akira Uekita:** sim, sim, sim. Eles mudaram e eu tô,  
**Henrique Luiz Sousa:** Sim.  
**Gustavo Akira Uekita:** eu já pedi para benefício Bidã.  
**Henrique Luiz Sousa:** Tá. Aí você gerou uma biometria e pediu para não pediu para benefícios gerar um fluxo para  
**Gustavo Akira Uekita:** Isso,  
**Henrique Luiz Sousa:** validar.  
**Gustavo Akira Uekita:** isso.  
**Henrique Luiz Sousa:** Tá bom.  
**Gustavo Akira Uekita:** e pedir para benefício gerar um fluxo para paraa validação. E assim que eles validarem eu já coloco lá no lá no canal pra gente prosseguir com as coisas em  
   
 

### 00:08:03

   
**Henrique Luiz Sousa:** Uhum. Tá. Eh,  
**Gustavo Akira Uekita:** produção.  
**Henrique Luiz Sousa:** o time de fraude tá já eh também ele pediu pra gente envolvê-los quando a gente for subir para 10%. Então, assim que tiver liberado, eh, me avisa, por favor.  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** E aí vamos abrir uma trad a ideia é a gente rodar hoje algumas horas em 10%, 2, 3 horas, não sei, um um uma quantidade de tempo que possibilite a gente ter  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** uma amostra legal para analisar os dados. E aí nós no final do dia nós desligamos e entre segunda e terça nós ativamos a Único em  
**Gustavo Akira Uekita:** Boa.  
**Henrique Luiz Sousa:** 10%.  
**Gustavo Akira Uekita:** Ah, a questão maior é só tomar cuidado para não ativar o errado, né? Não colocar 10% em alto,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** por exemplo, que aí é para causa que eles usam via link,  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** né?  
**Henrique Luiz Sousa:** Uhum. Tá aí. A minha sugestão é a gente fazer isso, é, fazer juntos, tá?  
   
 

### 00:09:16

   
**Henrique Luiz Sousa:** Então, a hora que for subir pros 10%, a gente pega, sei lá, pelo menos de de 30 minutos a 1 hora, não sei, eh, ativa junto. Quem for ativar,  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** compartilha a tela. A gente vai olhando ali a as seis mãos, oito mãos, quantas quantos puderem participar, mas a gente ativa, começa a acompanhar juntos. Eh, se a gente vê que tá tudo bem, a gente mantém. Se qualquer problema que a gente pegar, a gente já desativa. Aí depois de um certo tempo rodando, que a gente viu que tá tudo bem e a gente pode continuar acompanhando a SNC,  
**Gustavo Akira Uekita:** M. H,  
**Henrique Luiz Sousa:** belê.  
**Gustavo Akira Uekita:** em questão de, só última coisa sobre esse assunto, em questão de desenvolvimento paralelo, né, que a gente vai ter que desenvolver essa feature de STK aqui.  
**Thiago Lobo Da Silva:** Não.  
**Gustavo Akira Uekita:** a gente já a gente já faz para agora pra gente liberar junto com junto com esse teste em benefícios ou a gente deixa o teste benefício rodar e depois a gente em outro momento já coloca paraas outras busar  
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** na no teste de hoje, né?  
   
 

### 00:10:28

   
**Henrique Luiz Sousa:** É, eh, eu acho que a gente já precisa iniciar esse ajuste também,  
**Gustavo Akira Uekita:** Então,  
**Henrique Luiz Sousa:** que é porque nós precisamos da contingência, entendeu? Não, não vai, a gente vai fazer o rollout da da Únic, ela vai ficar como como concorrente em em benefícios, que acaba que nem vai ser concorrente de verdade, porque por conta da quantidade de biometrias que a gente pode fazer no mês, né? Mas a gente precisa ter ela como contingência pros outros fluxos também. Então, eh, importante a gente  
**Gustavo Akira Uekita:** Beleza? Então,  
**Henrique Luiz Sousa:** ajustar.  
**Gustavo Akira Uekita:** a gente a gente já puxa essa tarefa em paralelo. A gente faz os testes hoje só com só em produção, né, para benefícios, etc., pra gente ter um número.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Mas aí provavelmente de segunda, a terça, no máximo, a gente já tem esse ajuste pronto já.  
**Henrique Luiz Sousa:** Beleza.  
**Gustavo Akira Uekita:** Não ajuste tão tipo demorado, não.  
**Henrique Luiz Sousa:** Maravilha.  
**Gustavo Akira Uekita:** Vai fazer daquele jeito mesmo, né, Luiz? Que a gente já que a gente tinha conversado, né, de verificar o host e trocar o STK  
   
 

### 00:11:33

   
**Thiago Lobo Da Silva:** Угу.  
**Luiz Morais:** Isso. Agora,  
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** aqui.  
**Luiz Morais:** eh, uma pergunta antes, o que acha de a gente jogar pro PS dele aí? Pode ser?  
**Gustavo Akira Uekita:** Pode ser.  
**Luiz Morais:** Porque é uma questão sobre se isso tá nas do front ou se a gente vai colocar no back, porque aqui é algo que o front vai utilizar lá e tá acontecendo de fronte com fronte, né? No nosso front,  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** na verdade pro servidor deles que pode ser back, provavelmente é backso front, o back deles aí tem alguns trofs pra gente ver. Acho que é bom na po dele que vocês acham? Pode ser.  
**Thiago Lobo Da Silva:** Fech  
**Gustavo Akira Uekita:** É que a gente tem aqui no nosso, a gente tem um único SDK hush name e o único SDK hush key no nossos viss do front já  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** tá tanto que isso que é uma coisa que eu lembrei que eu acho que eu vou ter que mudar pros testes em  
**Luiz Morais:** Boa,  
**Gustavo Akira Uekita:** stage, mas aí eu já mudo isso aqui rapidinho para time de benefício testar como eles não me responderam ainda, tá tudo bem. para  
   
 

### 00:12:35

   
**Luiz Morais:** ó, para dele. Então, eh, compartilhei aqui, né? A última vez foi o Thagão.  
**Thiago Lobo Da Silva:** Boa. Eh, c de review esse do Biedit. E aí, esperando o review de vocês, mas eh tô trabalhando também já no nas tarefas do Spike da cota para trazer esses caras e aí focar nesse que a gente combinou. No mais sem impedimentos.  
**Luiz Morais:** Boa. Acho que eu vou depois eu puxar o card, eu criar um outro card relacional. Então colocar como aqui,  
**Thiago Lobo Da Silva:** Boa.  
**Gustavo Akira Uekita:** Ô,  
**Luiz Morais:** ó.  
**Gustavo Akira Uekita:** eu tô continuando esse spike do componente de componente de residência. Eh, ainda tô fazendo alguns ajustes, tô nas últimas telas já para começar a escrever as atividades. Eh, no geral tá indo bem, né? Não tem nenhum impedimento. Eu tô fazendo o mesmo padrão que a gente faz em trush. Tela de uma uma só tela de feedback que muda a partir do que que do que de que caso foi para ela, né? Se foi um erro de comprovante, vai mostrar uma tela.  
   
 

### 00:14:06

   
**Gustavo Akira Uekita:** Se for um erro de um erro genérico, vai mostrar outra tela. Se for um se for sucesso, mostra a tela de sucesso. E o e as ações de cada botão de acordo com esse tipo, com esse estado. É mais fácil de reaproveitamento, né? Então, no geral tá indo bem. deixar. Espero terminar no máximo na segunda ou na terça, se não tiver mais nenhum tipo de empecío como houve nos últimos dias de ter que parar, analisar alguma coisa, tá gente?  
**Luiz Morais:** eu já puxei o slide aqui para review, tá disponindo aqui, vocês quiserem dar uma olhada. Eu sei que a gente vai discutir lá, mas só uns comentários só para quando vocês forem revisar. Eh, como tá seguindo o outro spike, a gente já tinha até conversado lá que ia ser aquele spike, depois ia fazer já esse outro spike em sequência. Não tô repetindo o que tá no outro já sobre como funciona o monorepo, essas coisas, especificações lá do monorp. Já coloquei a referência para seguir aqui, tá? basicamente mais as informações específicas da migração. Eh, e aí criei os três planos, um preservando a estrutura atual de Trust Apps, outro refatorando a estrutura padrão para essa estrutura padrão do novo monorret e outro incluindo também a refatoração de estrutura, tanto essa refatoração de estrutura quanto o da PI composition.  
   
 

### 00:15:37

   
**Luiz Morais:** Esse daqui um comentário antes aí, eu sei que a gente vai discutir no refly, mas um comentário bem rápido. Eh, ele a a não acrescenta muito, eu até deixei uma estimativa aqui muito viés do cloud aqui, eh, como pertimista, psimista e é mais provável pra gente avaliar aqui, tomar como referência a visão dele. Eh, mas o do gráfico acrescenta basicamente um, quase dois dias só. não faz muita diferença no sentido da implementação, porém, eh, pelo que eu analisei, ele pode trazer imprevistos de mexer com a estabilidade da infra, porque quando move pro gráfico pode aumentar latência. Eh, uma principal risco é latência, né, para não aprofundar muito aqui. E a gente ter que ficar lidando, fazendo Tânia, etc. e acabar eh concorrendo com as outras nossas demandas. Então tem esse ponto aí pode ser mais razoável a gente pegar aqui essa daqui. Alguém levantou a  
**Henrique Luiz Sousa:** Eu levantei uma dúvida rápida,  
**Luiz Morais:** mão?  
**Henrique Luiz Sousa:** Luiz. Eh, a gente, nós somos obrigados a fazer graphic well ou a gente pode partir pro lado da API também? Porque acho que vale uma discussão em cima disso e como nós já temos as APIs prontas, eu acredito que seja um caminho melhor para nós.  
   
 

### 00:17:07

   
**Luiz Morais:** Ah, deixa eu entender. Você falou o caminho melhor com o gráfico é ou sem graf no dois aqui no dois,  
**Henrique Luiz Sousa:** Não, sem grafel,  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** né? Em tudo,  
**Luiz Morais:** Boa.  
**Henrique Luiz Sousa:** tudo do nosso contexto. A gente não usa grafel.  
**Luiz Morais:** Perfeito. Não é obrigatório, inclusive não é recomendável até por causa desses imprevistos que podem ter na infra,  
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** né? Então, mais razoável é esse daqui. Continua no refile,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** mas é bom já para review já considerar isso daqui. Esse daqui acrescenta basicamente dois dias só além desse daqui.  
**Henrique Luiz Sousa:** Tá.  
**Luiz Morais:** Então, não faz sentido a gente enxugar demais.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** Aqui a gente vai ficar bem equilibrado entre o os padrões do novo monorpo e não ter concorrência nem previstos com as outras demandas nossas. Eu eu achei bem razoável.  
**Henrique Luiz Sousa:** Tá.  
**Luiz Morais:** Depois a gente vai olhar que isso aqui com a estimativa mais feita com Cláudio mesmo, ó. Leva um pouco mais de uma semana só.  
   
 

### 00:18:00

   
**Luiz Morais:** Agora, outra coisa que eu notei é que há muita dependência.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** A gente até conversou ontem em não criar tesques, a princípio, eh, depois do refin criar tesquec, mas aqui não teve muito, ter que abrir uma exceção, porque basicamente aqui é planejar o plano de migração, que na prática é tesca, né, passo a passo. Eh, e tem muita dependência, então faz mais sentido ou uma pessoa ou duas pessoas no máximo aqui, se não vai ter muito blocked. E aqui, como o plano de migração,  
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** ele pode abrir vários PRs de vez ou vários drafts a gente revisando, então uma pessoa com a IA pode ser até mais produtiva do que duas pessoas nesse caso aqui. Então, as considerações são essas aqui. Eh, já terminei, acabei de puxar aqui, talvez eu de só uma uma espiada aqui no estilo para deixar mais prof,  
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** mas o as informações eu Já validei, já calculei, já calculei várias vezes aqui. Cloud, aquela super powers ajudou bastante. Achar outra coisa agora.  
**Henrique Luiz Sousa:** Boa. Eh, bom, a gente tendo essa possibilidade, eu preferiria não usar graphic.  
   
 

### 00:19:11

   
**Luiz Morais:** Eu  
**Henrique Luiz Sousa:** Aí eu não sei a opinião de vocês, se vocês eh pensam diferente.  
**Luiz Morais:** concordo  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** Então vamos sem fala aí aqui,  
**Gustavo Akira Uekita:** eh,  
**Luiz Morais:** perfeito.  
**Gustavo Akira Uekita:** são eh, a questão do Drafkel,  
**Henrique Luiz Sousa:** ó.  
**Gustavo Akira Uekita:** ele é basicamente um, eu não sei se é um padrão novo, tá? Mas ele é padrão tanto em mobile quanto nos novos.  
**Luiz Morais:** É novo. O o É novo. O Aurélio criou há faz pouco tempo,  
**Gustavo Akira Uekita:** faz pouco tempo. Então eu concordo com vocês.  
**Luiz Morais:** certo?  
**Gustavo Akira Uekita:** Para mim não faz sentido a gente fazer essa migração, tá? Agora eu não sei se vocês vão falar alguma coisa nesse sentido que é o novo padrão,  
**Luiz Morais:** Não, certeza não vai não,  
**Gustavo Akira Uekita:** etc.  
**Luiz Morais:** né? No grafel não. Até porque o Aurélio já autorizou até o primeiro esse primeiro plano pra gente aí.  
**Gustavo Akira Uekita:** E não foi assim.  
**Luiz Morais:** Só que primeiro não faz muito sentido porque é dois dias a mais o segundo e a gente iria criar um passivo e criar  
   
 

### 00:20:00

   
**Gustavo Akira Uekita:** É sim.  
**Luiz Morais:** retrabalho.  
**Gustavo Akira Uekita:** Mas eu não vejo sentido em migrar pro grafel, tanto que a gente, tanto porque a gente também não tem tantas tantas coisas pra gente ficar fazendo pique  
**Luiz Morais:** É pouca, é pouca. A gente pode acabar migrando, sei lá, três end points, três consultas que faz a P Composition. Essas três consultas é rápida de fazer, mas pode desestabilizar nossa infra aumentar 50% de latência,  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** mexer com timeouts, criar eh eh muitos problemas em cadeia e isso aí ser o pior, isso aí é imprível de calcular. Hoje o esforço é foi um dia mais, um dia e pouco a mais só pior que sai para eu acho que já então já  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** entramos no dele, né? Meio que o po dele que eu tinha a gente já entrou diretão.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Aí se alguém não quiser mais comentar isso daí a gente com aquele do aquira do  
**Henrique Luiz Sousa:** É, rapidinho,  
**Luiz Morais:** SDK.  
**Henrique Luiz Sousa:** só com relação à execução. Eh, você comentou, né, que não dá para paralelizar muito e a gente não não pela quantidade  
**Luiz Morais:** Ja.  
   
 

### 00:21:15

   
**Henrique Luiz Sousa:** de coisas que a gente tem para fazer também, a gente nós não conseguiríamos ir paralelizando, tá? Então, assim que fechar essa parte do do desse spike, ô Luiz, eh, já começa a desenvolver aí. Manda, manda o o Cláudio, o Cláudio trabalhar aí e bora para  
**Luiz Morais:** O o Cláudio disse que faz em duas horas a primeira estimativa  
**Henrique Luiz Sousa:** cima.  
**Luiz Morais:** dele. Aí eu fiquei questionar  
**Henrique Luiz Sousa:** Aí você mandou para ele.  
**Luiz Morais:** ele.  
**Henrique Luiz Sousa:** Duvido.  
**Gustavo Akira Uekita:** Então eu já t assim, então faz para mim, vamos  
**Luiz Morais:** Ele falou:  
**Henrique Luiz Sousa:** Faz daí.  
**Gustavo Akira Uekita:** ver.  
**Luiz Morais:** "Faço dois,  
**Henrique Luiz Sousa:** Vamos ver  
**Luiz Morais:** passa duas horas." Quando eu comecei a questionar ele, ele terminou na hora.  
**Henrique Luiz Sousa:** então.  
**Luiz Morais:** Honestamente, quantos tempo de espera para revisão de PR, tudo pau? Aí jogou uma semana. Aí eu pedi para ele jogar o método pest, que é fazer uma estimativa otimista, pessimista, tá mais realista, que é legal também,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** mas eu achei bem legal também.  
   
 

### 00:22:10

   
**Gustavo Akira Uekita:** Boa.  
**Luiz Morais:** Ficou bom.  
**Gustavo Akira Uekita:** É que senão o Clud, o Cloud só chuta às vezes que Nossa  
**Luiz Morais:** Eu não duvido que um  
**Gustavo Akira Uekita:** Senhora.  
**Luiz Morais:** dia ele consiga abrir os PR tudo. A gente passou os outros dias basicamente revisando e testando,  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** não. Sim, mas 2 horas 2 horas sacanagem  
**Henrique Luiz Sousa:** Eh,  
**Luiz Morais:** que se  
**Gustavo Akira Uekita:** também,  
**Luiz Morais:** empolga.  
**Henrique Luiz Sousa:** eh.  
**Thiago Lobo Da Silva:** He.  
**Gustavo Akira Uekita:** porque é para criar todos os testes, fazer para todos os testes passar, fazer as nuances, não sei  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** quê.  
**Luiz Morais:** ele jogou um monte de coisinha aqui no casadinha que eu tive que enxugar, mas mesmo assim, cara, cada dia ele precisa revisão e menos revisão.  
**Henrique Luiz Sousa:** Sì.  
**Luiz Morais:** Tá bom demais,  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** ainda mais com essas ferramentas estratégia. Boa. Fechou isso daí, né? Então,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** o do Akira aí, Akira, eh, tu que já testou lá, puder só fazer um um resumo do do dos desafios aí para ver o contexto, porque pelo que eu entendi, a gente vai fazer algo lá no fronto.  
   
 

### 00:23:14

   
**Luiz Morais:** O desafio é de front deles,  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** né? E aí quando diferente,  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** então a gente tem que tratar no front. Tem que mexer no back. A princípio pareceu que tem back,  
**Gustavo Akira Uekita:** não,  
**Luiz Morais:** mas agora não, né?  
**Gustavo Akira Uekita:** não, não, não, não tem que mexer no back. O que que acontece, pessoal? Ah, quando a gente faz o setup do SDK único, a gente tem que mandar duas duas coisas para eles, o host name a skin, tanto? Então, o que que acontece? A gente vai ter que identificar qual é o host name que tá vindo pra gente, né? Ou seja, se a gente tá sendo utilizado via link, a gente vai ter que mandar lá truststaging.creditas.com. Eh, e quando for o, e quando for isso, a gente muda para host respectiva, né? Ou seja, se for se a gente vai ter uma roxa aqui tanto pro app staging quanto para o trust stage, quanto trust.creditos.com, que é produção, quanto app.creditos.com, créditos.com que a produção  
   
 

### 00:24:09

   
**Luiz Morais:** Até quantos rost pode ter? Chegou a vez.  
**Gustavo Akira Uekita:** infinitos eles falaram, você pode ter uma T,  
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** como ela mostrou lá os exemplos de empresas, né? Tem muitas empresas que tem mais de uma host, mais de uma aqui, muito mais de uma aqui, por exemplo, ela mostrou qual lá, nem lembro mais qual empresa ela mostrou.  
**Luiz Morais:** Então a gente vai ter que ter um rosto para cada aqui, uma uma aqui para cada roxo.  
**Gustavo Akira Uekita:** Isso. Uma k para cada host. Ou seja, se a gente tiver mais hosts, a gente vai precisar de mais. Por exemplo, a gente vai, por exemplo, se a gente quiser uma terceira aqui, porque acredita comprou mais um domínio, aí a gente vai precisar de mais um.  
**Henrique Luiz Sousa:** Meu Deus.  
**Gustavo Akira Uekita:** Mais um. E a gente vai escalando.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Daqui a pouquinho a gente vai ter, daqui a pouquinho a gente vai fazer um array de host k h  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** names,  
**Henrique Luiz Sousa:** Que horrível. E não dá para pôr um host  
   
 

### 00:24:58

   
**Gustavo Akira Uekita:** não é?  
**Henrique Luiz Sousa:** asteriscoitas.com.  
**Gustavo Akira Uekita:** Não dá. Eles proibiram. Eles falaram que tem que ser o host completo. Ou  
**Luiz Morais:** É isso aí. Eu achei bem,  
**Henrique Luiz Sousa:** Cara,  
**Gustavo Akira Uekita:** seja,  
**Henrique Luiz Sousa:** vai que isso não escala porque e aí se uma experiência mudar mudar  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** ali o domínio, mudar, sei lá, cara,  
**Gustavo Akira Uekita:** se mudar o tom  
**Henrique Luiz Sousa:** para cada experiência que a gente for criar,  
**Gustavo Akira Uekita:** acabou.  
**Henrique Luiz Sousa:** a gente tem que criar um host novo. Putz,  
**Gustavo Akira Uekita:** É escala.  
**Henrique Luiz Sousa:** não escala.  
**Gustavo Akira Uekita:** Não escala. Eu eu tava, eu fui analisar, ah, tipo, a gente vai ter que fazer o quê? a gente vai ter que anal um arrate nos na Zen, que já é uma coisa muito ruim pra gente fazer um pra gente fazer a correlação. Hoje a gente vai ter que fazer uma as chaves para gente fazer correlação entre um host e uma aqui,  
**Henrique Luiz Sousa:** อ Cara,  
**Gustavo Akira Uekita:** que a gente vai ter que fazer essa  
   
 

### 00:25:57

   
**Henrique Luiz Sousa:** eu não.  
**Gustavo Akira Uekita:** correlação.  
**Henrique Luiz Sousa:** Será que vale a gente ir paraa Envy ou seria melhor a gente ter isso na nossa num banco de dados, por exemplo, pra gente poder escalar sem ter que reiniciar a  
**Gustavo Akira Uekita:** Ah,  
**Henrique Luiz Sousa:** aplicação?  
**Gustavo Akira Uekita:** o ideal é tá num banco. A gente poderia fazer isso num banco, mas só que o que que acontece aí? A gente teria que fazer que nem o  
**Luiz Morais:** retorno response no banco retorna em response e expõe nass.  
**Henrique Luiz Sousa:** Eu  
**Gustavo Akira Uekita:** Luiz  
**Luiz Morais:** A o react ele faz uma forma que ele não ele não  
**Henrique Luiz Sousa:** sei.  
**Gustavo Akira Uekita:** não expõe.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** expõe.  
**Gustavo Akira Uekita:** A gente teria que fazer uma segurança mais nessa chamada,  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** por exemplo, a gente teria que colocar o MTS no meio pra gente ter certeza de pra gente ter certeza de segurança nesses casos.  
**Luiz Morais:** Так.  
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** Ah.  
**Gustavo Akira Uekita:** mas assim, se for do próprio navegador sempre vai estar exposto por causa que se expõe mesmo. Eh, essa DK aqui para eles é bem diferente.  
   
 

### 00:26:52

   
**Gustavo Akira Uekita:** Problema, cara, a gente teria que mandar de uma forma que o host tivesse visto pelo back end. Então,  
**Henrique Luiz Sousa:** Так.  
**Gustavo Akira Uekita:** a gente poderia fazer que nem o Luiz Fallout, a gente mandar em uma mandar o read. Eh, igual data do Dog faz. Datadog.  
**Luiz Morais:** no response a gente vai responder com aqui pro fronte. Aí enquanto tem que ter cuidado para não expor, a gente poder aplicar alguma criptografia.  
**Gustavo Akira Uekita:** Isso.  
**Luiz Morais:** Agora o problema seria porque o front teria para descriptografar, teria que ter  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** achado  
**Henrique Luiz Sousa:** uma vez que já estaria no front, a pessoa ia conseguir achar de qualquer forma,  
**Luiz Morais:** agora,  
**Henrique Luiz Sousa:** cara.  
**Luiz Morais:** se eu não me engano, o React appvis ele tem uma forma que ele não não se põe no fronte a a ENV, tem uma tipo de secreta no react. Se você guarda no servidor,  
**Gustavo Akira Uekita:** Ah, sim.  
**Luiz Morais:** puxa, tem uma tem um mecanismo do React que ele protege  
**Gustavo Akira Uekita:** O porque isso aparece na request no navegador? Aí é porque a única faz request com aqui de qualquer  
**Henrique Luiz Sousa:** né?  
   
 

### 00:27:49

   
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** jeito.  
**Henrique Luiz Sousa:** o ponto é que a gente não consegue proteger isso 100%.  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** Não é isso? É impossível.  
**Henrique Luiz Sousa:** Не.  
**Gustavo Akira Uekita:** A única questão agora é pra gente ver o que escala mais. Porque o que que acontece? A gente duas variáveis,  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** duas coisinhas,  
**Luiz Morais:** back.  
**Gustavo Akira Uekita:** beleza? Problema. Se a gente tiver 40 hosts, começa a ficar um pouquinho complicado.  
**Henrique Luiz Sousa:** Угу.  
**Luiz Morais:** Escala mais no back que a gente pode alterar variável de ambiente sem de deploy no front para fazer qualquer mudança precaria de deploy, né?  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** Ou a gente podear em banco também,  
**Gustavo Akira Uekita:** a gente precisaria do deplode.  
**Luiz Morais:** não precisa nem de M.  
**Gustavo Akira Uekita:** A gente, na verdade, para mim é mais fácil a gente colocar num banco mesmo, fazer alguma coisa em sentido de  
**Luiz Morais:** criptografar no banco. Aí sim,  
**Gustavo Akira Uekita:** configuração.  
**Luiz Morais:** ao criptografar no banco e aí ao ao enviar pro fronte des criptografa e só vê nesse ponto aí para que quem tem acesso ao banco não tem acesso a  
   
 

### 00:28:48

   
**Gustavo Akira Uekita:** Exato. É uma informação sensível, etc.,  
**Luiz Morais:** ela.  
**Gustavo Akira Uekita:** né, pra gente. Então, é, então no banco a gente criptografa, a gente manda pro front, o front, o front faz, ele vai saber descriptografar e aí a gente usa  
**Luiz Morais:** Eu acho que aí aí equilibra segurança de de armazenamento, não vai ter segurança de transferência, né? Ser segurança de armazenamento e escalabilidade,  
**Gustavo Akira Uekita:** é transferência.  
**Luiz Morais:** né? Porque se o front mudar aí pode mudar, alterar facilmente no no banco, um post ele  
**Gustavo Akira Uekita:** A aí a gente aí a gente tem duas questões, tá pessoal? Aí a gente aumenta o tempo de desenvolvimento por causa que a gente teria que fazer coisas no backend, a gente teria que fazer alguns testes a mais, mais uma coleção no mongo. Eh, e isso aumentaria o tempo de desenvolv agora. Então, o que que eu proponho? A gente pode fazer via por enquanto, né? A gente faz o via agora paraa gente ter velocidade. A gente coloca um, a gente coloca uma atividade pra gente refatorar isso no futuro. Quando a gente aí a gente refatória, porque eu não vejo nenhuma nenhuma possibilidade por enquanto de a gente ficar aumentando muitos hosts rapidamente.  
   
 

### 00:30:02

   
**Gustavo Akira Uekita:** Pelo menos não tenho visibilidade disso. Então,  
**Henrique Luiz Sousa:** É, não vai rapidamente não,  
**Gustavo Akira Uekita:** eh,  
**Henrique Luiz Sousa:** não vai aumentar rapidamente, mas cada produto que for utilizar, a gente vai ter que lembrar disso,  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** Eh  
**Gustavo Akira Uekita:** Eh, cada produto novo que entrar,  
**Henrique Luiz Sousa:** né?  
**Gustavo Akira Uekita:** a gente vai ter que falar assim: "Então, cara,  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** qual o seu host?"  
**Henrique Luiz Sousa:** É, inclusive é bom a gente deixar isso bem  
**Gustavo Akira Uekita:** Sim, a gente tem,  
**Henrique Luiz Sousa:** documentado.  
**Gustavo Akira Uekita:** a gente coloca lá no na documentação se você tiver um host diferente dos do um host diferente do habitual, né, que é o app.creditas.com, creditas.com, que é o padrão para as experiências e com diferente e se você precisar de um link  
**Henrique Luiz Sousa:** Mhm.  
**Gustavo Akira Uekita:** diferente também a gente pode a gente deixa bem explícito para eles que eles vão ter que falar com a gente,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** que a gente vai ter que adicionar,  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** etc.  
**Henrique Luiz Sousa:** Não,  
**Gustavo Akira Uekita:** Beleza?  
   
 

### 00:30:57

   
**Gustavo Akira Uekita:** Então vai ter,  
**Henrique Luiz Sousa:** beleza.  
**Gustavo Akira Uekita:** eu vou criar essa atividade no Kinens. Eu vou criar essa atividade no Kinens e o outro da refatoração eu vou deixar com spike no Kinens caso a gente B.  
**Henrique Luiz Sousa:** O épico da Único tá aberto ainda.  
**Gustavo Akira Uekita:** Isso é uma boa pergunta.  
**Henrique Luiz Sousa:** Tá. É, se tiver aberto no da único, a gente põe no da no dela, senão vai quick win mesmo.  
**Gustavo Akira Uekita:** Beleza,  
**Thiago Lobo Da Silva:** No.  
**Henrique Luiz Sousa:** Beleza,  
**Gustavo Akira Uekita:** beleza.  
**Henrique Luiz Sousa:** gente, eu vou precisar ir para a próxima agenda.  
**Luiz Morais:** Beleza,  
**Henrique Luiz Sousa:** Valeu, pessoal. Bom dia para para todos.  
**Luiz Morais:** valeu.  
**Gustavo Akira Uekita:** Hi última coisa,  
**Henrique Luiz Sousa:** Valeu,  
**Luiz Morais:** Fund.  
**Gustavo Akira Uekita:** pessoal. Ah,  
**Thiago Lobo Da Silva:** Ме  
**Gustavo Akira Uekita:** eu a gente tá vendo os os perss do  
**Luiz Morais:** Mas que eu pensei, pensei, eu me disse que eu,  
**Gustavo Akira Uekita:** Aurélio.  
**Luiz Morais:** como é que você diz? Eu imaginei que você tava pensando mesmo que eu.  
   
 

### 00:31:53

   
**Luiz Morais:** Até falei, vou falar PR para ali dizer que  
**Gustavo Akira Uekita:** É, é os PS do Auréli. Eh, eu tô analisando cada um,  
**Luiz Morais:** eu  
**Gustavo Akira Uekita:** tá? Eh, mas assim, esses PRs são bem extensos, estão demorando um pouco de tempo realmente para eu dar uma analisada  
**Luiz Morais:** se ele muda código,  
**Gustavo Akira Uekita:** do Eu eu eu fiquei eu eu acho  
**Luiz Morais:** cara, que ele criou  
**Gustavo Akira Uekita:** que nesse último eu fiquei mais de uma hora vendo PR  
**Luiz Morais:** a era só reli esse último aqui  
**Gustavo Akira Uekita:** do eu fique eu fiquei um bom tempo fico revisando esse cara. Esse último eu revisei foi durante 1 hora e meia tentando entender o que que deu cada ponto,  
**Luiz Morais:** aqui.  
**Gustavo Akira Uekita:** cada coisinha. Eu aprovei já, mas tipo, eu fiquei uma horinha revendo os peres dele, 1 hora e meia. O que que acontece nesse PR? Nesse PR ele parou de utilizar os DTOs diretamente no service. Antigamente, o que que acontece em document? Document usava todos os DTOs de API dentro do dentro dos serviços. O Aurélio, o que o que que o Aurélio fez?  
   
 

### 00:32:56

   
**Gustavo Akira Uekita:** Ele centralizou todos os mappers de de DTO para Commands, que é esse arquivo aí que o Luiz tá mostrando.  
**Luiz Morais:** Опа.  
**Gustavo Akira Uekita:** Ã, e o e para cada um deles ele colocou lá  
**Luiz Morais:** Mostrament  
**Gustavo Akira Uekita:** ponand dentro dos controllers. O outro depois ele criou dentro das portas, ele mudou que as portas agora recebem o negócio lá que eu esqueci o nome.  
**Luiz Morais:** que se a errar uma vírgulazinha aqui pode dar problema.  
**Gustavo Akira Uekita:** Ah, sim.  
**Luiz Morais:** Come trato,  
**Gustavo Akira Uekita:** Se a Sim, se se a eu tive que conferir cada contrato porque  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** senão pum, mas mas assim eh separou outras coisas, deixou outras coisas mais claras também, mas assim, no geral ele pegou tudo que era tudo que era  
**Luiz Morais:** Fica lindo,  
**Gustavo Akira Uekita:** DTO,  
**Luiz Morais:** fica fica top aqui.  
**Gustavo Akira Uekita:** vira virou Command query.  
**Luiz Morais:** Mas  
**Gustavo Akira Uekita:** Command query, né? E o padrão agora é command query.  
**Luiz Morais:** é fica muito bom aqui.  
**Gustavo Akira Uekita:** Tá tudo bem.  
**Luiz Morais:** O o é o a gente revisar rápido,  
**Gustavo Akira Uekita:** A leitura fica muito mais fácil.  
**Luiz Morais:** né?  
   
 

### 00:34:18

   
**Gustavo Akira Uekita:** Ah, não. Assim, não. Isar rápido é muito difícil. Eu eu eu demorei uma hora e pouco para verificar todos os contratos, tá? Se não ia quebrar nada. E mesmo assim eu não tenho certeza.  
**Luiz Morais:** Mas isso aqui, apesar de aumentar a complexidade, a curva de aprendizagem, fica muito mais escalável,  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** fica muito mais fácil também. Fica muito mais separada também.  
**Luiz Morais:** Mais seguro depois que tá testado  
**Gustavo Akira Uekita:** As fica muito mais fácil.  
**Luiz Morais:** jáável.  
**Gustavo Akira Uekita:** E segundo que, por exemplo, eh, agora sim a gente tá usando arquitetura hexagonal, né? Agora a gente tá separando realmente as camadas. As uma camada não conhece a outra, não. Não tem que conhecer a outras, tem  
**Luiz Morais:** Isso. Misturando um pouco,  
**Gustavo Akira Uekita:** necessidade.  
**Luiz Morais:** né? Tem até o ADR lá, DR0 4. Depois você dá uma olhada. Ela mistura abordagem de arquitetura de camadas com arquitetura hexagonal e arquitetura  
**Gustavo Akira Uekita:** A 004.  
   
 

### 00:35:12

   
**Luiz Morais:** limpa. Parece a mesma coisa,  
**Gustavo Akira Uekita:** Epa.  
**Luiz Morais:** mas é diferente. Eu achei muito bom,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** cara, porque arquitetura limpa, arquitetura exagonal, tem umas coisas que elas são pesada,  
**Gustavo Akira Uekita:** que é chato, é chato você  
**Luiz Morais:** elas ela aumenta muita complexidade, é coisa tipo assim,  
**Gustavo Akira Uekita:** fazer.  
**Luiz Morais:** mais para pro capricho mesmo. E e ele enxugou esse capricho, cara, e deixou mais a coisa que realmente resolve o problema. Eu achei,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** ficou perfeita essa mistura aí.  
**Gustavo Akira Uekita:** Então assim, a abordagem é muito boa aqui dentro, acreditos. A gente não tem nenhum tipo de exagero muito forte em relação à arquitetura. A única coisa que eh é que Document realmente era uma bagunça, é uma bagunça arquitetural. Uma coisa que sempre a gente sempre falava quando pegou documenta meio largado. Eh, como a gente não era responsável antes, então a gente podia falar isso. CL era meio largado. Eh, mas assim, no geral, eh, a gente vai ter que fazer isso com trust também uma hora, mas até lá que é o 004.  
   
 

### 00:36:20

   
**Luiz Morais:** Próxima autenticação veio público. Acho que não. Acho que é o Deixa eu ver aqui. Pronto.  
**Gustavo Akira Uekita:** Tanto que esse é o novo, esse é um novo repositório dia 10, né?  
**Luiz Morais:** Ah, porque eu acho que era quadra de backend, a padronização de arquitetura de aplicações backend. A gente vai ter que depois puxar um Eu  
**Gustavo Akira Uekita:** Vamos ter que puxar um épico para refazer muita  
**Luiz Morais:** achei lindo, cara, porque ó,  
**Gustavo Akira Uekita:** coisa.  
**Luiz Morais:** ó, tudo em camadas, não, na verdade dividiram essas quatro camadas. E aí, eh, cadê aqui aqui, ó, arquitetura limpa, hexagonal e tem arquitetura em camadas também, ó. Decisão, adotar uma arquitetura em quatro camadas com padrões para todas as aplicações backend CO, combinando conceitos de arquitetura em camadas, arquitetura limpa e arquitetura hexagonal. E puxou o melhor de cada uma, ficou enxuto. Óbvio que aumenta um pouco a complexidade e tudo, mas quando o domínio precisa para manter,  
**Gustavo Akira Uekita:** Sì,  
**Luiz Morais:** para escalar, faz sentido, né? E fica limpo, cara. Algo só com hexagonal,  
   
 

### 00:37:44

   
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** um projetinho pequeno, microsserviço, de nada. Fica o negócio aqui três vezes. Esse esse daqui acho que eu acho  
**Gustavo Akira Uekita:** Um heagonal bem o heagonal feito a risca. Nossa senhora.  
**Luiz Morais:** que ficou top porque, ó, tudo de entrada, a camada de apresentação aqui entre point, a camada deação de cas de uso,  
**Gustavo Akira Uekita:** aplicação, né?  
**Luiz Morais:** a camada de domínio,  
**Gustavo Akira Uekita:** Aplication de infra  
**Luiz Morais:** a camada de infra, configurações também tem infra no na hexagonal,  
**Gustavo Akira Uekita:** configuration. É,  
**Luiz Morais:** mas eh as portas de entrada e de  
**Gustavo Akira Uekita:** é esse daí vai de gosto. Input  
**Luiz Morais:** saída e ajuda a fazer a é o que faz a inversão de dependência para que o  
**Gustavo Akira Uekita:** output  
**Luiz Morais:** domínio não dependa da infra.  
**Gustavo Akira Uekita:** não dependa  
**Luiz Morais:** En e ficou bem chuto.  
**Gustavo Akira Uekita:** do  
**Luiz Morais:** Eu acho que tipo assim a complexidade que foi adicionada foi a mínima possível, não tinha como enxugar mais e eu acho que ficou muito top, muito escalável aqui, mano.  
**Gustavo Akira Uekita:** Sim. Eu eu sou contra deixar a configuration fora do de  
   
 

### 00:38:42

   
**Luiz Morais:** Muito  
**Gustavo Akira Uekita:** infra, talvez. Mas assim, eh,  
**Luiz Morais:** isso.  
**Gustavo Akira Uekita:** isso é isso é de gosto.  
**Luiz Morais:** Não faz muita diferença.  
**Gustavo Akira Uekita:** É o que eu falei, é de gosto isso aí.  
**Luiz Morais:** Não faz muita diferença também, né?  
**Gustavo Akira Uekita:** Não faz muita diferença.  
**Luiz Morais:** Porque quando inverte aqui, olha, você tá protegendo o domínio. Aí se você colocar bons links para não deixar quebrar as regras,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** pronto, não tem mais.  
**Gustavo Akira Uekita:** sim,  
**Luiz Morais:** O resto é só visual mesmo, estilo  
**Gustavo Akira Uekita:** sim. Aí é de gosto de cada programador.  
**Luiz Morais:** mesmo.  
**Gustavo Akira Uekita:** Tem gente que gosta de colocar infra configuration de infra, tem gente que não gosta.  
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** E  
**Luiz Morais:** Mas eu achei bem showo, ó. Use case, os mappers aqui que é para converter quando vem da campada de apresentação. Aí quando vem da info,  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** você recupera o dado de um usuário, vem a senha aí mapeia para tirar a senha, por exemplo, devolver pro DTO.  
   
 

### 00:39:33

   
**Luiz Morais:** concentrou aqui, ficou bem limpinho. Eu já vi outras estruturas que o tinha vários mapers e aí aumentava demais o o boiler  
**Gustavo Akira Uekita:** complexidade também, porque vai ter mepper na infra,  
**Luiz Morais:** plate.  
**Gustavo Akira Uekita:** vai ter mapper no entry point, não ia ser muito legal não. Já vi gente colocar mapper até  
**Luiz Morais:** É, eu acho que ficou muito bom, né? Depois vale, já tá fazendo em docums, né? Depois a gente fazer também.  
**Gustavo Akira Uekita:** Sim, vale a pena a gente fazer tudo que é em relação a cot que  
**Luiz Morais:** Ah,  
**Gustavo Akira Uekita:** eh tem que ver.  
**Luiz Morais:** só depois eu acho as demandas todas, viu? Porque a gente tava tava,  
**Gustavo Akira Uekita:** Nossa, não esquece não,  
**Luiz Morais:** ele tava pedindo demanda, mas agora caiu por tantas de vez, mano,  
**Gustavo Akira Uekita:** não, não,  
**Luiz Morais:** que backlog encheu,  
**Gustavo Akira Uekita:** não esquece daqui. Esse daí é quando é foi quando backlog não existe.  
**Luiz Morais:** hein,  
**Gustavo Akira Uekita:** Quando backlog pelo menos diminui pela  
**Luiz Morais:** cara.  
**Gustavo Akira Uekita:** metade.  
**Luiz Morais:** Esse backlock, se a gente tiver cuidado, a gente vai tomar bronca de  
   
 

### 00:40:31

   
**Gustavo Akira Uekita:** Ah, cara,  
**Luiz Morais:** atraso.  
**Gustavo Akira Uekita:** só pel só pelo replanejamento desses desses últimos tempos, eu já tô assim, cara. Tem perível que nós não tomou bronca pelo replanejamento.  
**Luiz Morais:** Já fez uma crítica ontem. Se não mudasse  
**Gustavo Akira Uekita:** Se não mudasse tanto da pra gente ver mais tá errado.  
**Luiz Morais:** tanto,  
**Gustavo Akira Uekita:** Sim. É que trust em si nunca a gente nunca teve um planejamento muito a longo prazo, né? A gente sempre foi uma estrutura de curto prazo, porque PU, BU sempre mudou muito de ideia, muito rápido e também as necessidades negócios não deixaram a gente ter uma  
**Luiz Morais:** é inteligência de negócio, né?  
**Gustavo Akira Uekita:** planejamento.  
**Luiz Morais:** Ela não depende muito do técnico, mas do negócio mesmo.  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** Concorrente muda já se adaptar.  
**Gustavo Akira Uekita:** a gente precisa se adaptar regras governamentais, tá certo que regra governamental não tr faz tempo,  
**Luiz Morais:** Graças a Deus, eu tô com alívio tanto  
**Gustavo Akira Uekita:** graças a Deus. Eh, graças a Deus tudo cai em price, mas assim,  
**Luiz Morais:** disso.  
**Gustavo Akira Uekita:** eh, a gente precisa tom as questões agora eh, alguma, a velocidade da de desenvolvimento da Único, vou criar tarefa.  
   
 

### 00:41:43

   
**Gustavo Akira Uekita:** Eh, vou deixar o time de benefícios testando lá em stage. Vou subir alguma coisa em stage agora.  
**Luiz Morais:** priorizar o máximo a único.  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** Eu achei interessante, né? Qualquer coisa terminando isso aí já.  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** Enquanto eu tô tentando terminar também o o o o Spike aqui. Duas atenção ao mesmo  
**Luiz Morais:** é,  
**Gustavo Akira Uekita:** tempo.  
**Luiz Morais:** agora acho que melhor para usar da unic porque o pessoal tá com muito de  
**Gustavo Akira Uekita:** Ah, nossa,  
**Luiz Morais:** olho.  
**Gustavo Akira Uekita:** o o pessoal de de nem é pessoal de benefícios, mas é o pessoal de fraude já tá de olho já. Pressão de fronte já  
**Luiz Morais:** É, Ronaldo já perguntou também. Eu falei:  
**Gustavo Akira Uekita:** é  
**Luiz Morais:** "Não, naquela tava dependendo da transúion e agora deve tá de olho" aí. O pessoal deve tá dizendo: "Agora tá a bola tá com trust".  
**Gustavo Akira Uekita:** a a eu vou falar assim então, gente. É o único trollou a gente.  
**Luiz Morais:** É importante que fique claro isso no chat, viu?  
   
 

### 00:42:36

   
**Luiz Morais:** Nem que seja daquela forma mais sutil.  
**Gustavo Akira Uekita:** É.  
**Luiz Morais:** Vamos implementar essa nova necessidade que vocês nos passaram ontem.  
**Gustavo Akira Uekita:** Ah, não, ela já falou. E e esse ajuste eu assim,  
**Luiz Morais:** ajuste. Parece que a gente fez  
**Gustavo Akira Uekita:** ah, eu vou falar, eu vou falar assim,  
**Luiz Morais:** errado.  
**Gustavo Akira Uekita:** tá? Esse ajuste que foi identificado ontem, esse ajuste que foi identificado em conversas  
**Luiz Morais:** Não colocar como ajuste,  
**Gustavo Akira Uekita:** ontem,  
**Luiz Morais:** que ajuste é quando fez e precisa aar o que fezo.  
**Gustavo Akira Uekita:** tem a gente não fez dentro da teoria.  
**Luiz Morais:** Aí é uma nova feit que foi nos passada ontem.  
**Gustavo Akira Uekita:** Eh, eu vou colocar essa nova demanda aqui.  
**Luiz Morais:** É que vocês passaram ontem,  
**Gustavo Akira Uekita:** Essa nova demanda demandará um tempo.  
**Luiz Morais:** não tem a documentação,  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** não é cheio. Você tem alguma do sobre isso? Não, não precisa.  
**Gustavo Akira Uekita:** eu acho que também tu precisa de tanto,  
**Luiz Morais:** Você já  
**Gustavo Akira Uekita:** né? Não,  
**Luiz Morais:** vai  
**Gustavo Akira Uekita:** eu não quero queimar nosso filme também com fornecedor.  
   
 

### 00:43:33

   
**Gustavo Akira Uekita:** É assim, tipo assim, a gente a gente tem que estar no meio termo, tá, pessoal?  
**Luiz Morais:** procurar  
**Gustavo Akira Uekita:** A gente não pode fazer com que o fornecedor não goste de nós e também a gente não pode fazer com que aqui dentro ache que a gente tá errando. Então a gente precisa estar no meio termo de ah essa nova que foi identificada  
**Luiz Morais:** é mais suave.  
**Gustavo Akira Uekita:** ontem, iremos iremos fazer um iremos fazer um esforço, mas estamos prevendo  
**Luiz Morais:** É, tem que ter cuidado muito com a comunicação.  
**Gustavo Akira Uekita:** que  
**Luiz Morais:** Isso não fica, por exemplo, se parecer que foi nós que não percebemos isso antes, também fica ruim pra nossa imagem,  
**Gustavo Akira Uekita:** essa nova demanda não,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** mas assim, tipo, ah, o que que eu vou escrever? essa nova demanda identificada ontem com conjuntamente com eh essa nova demanda identificada ontem em conjunto, eh estamos priorizando ela com estamos conversando em time para  
**Luiz Morais:** nova regra que vocês nos passaram ontem, assim que fique mais claro que a gente não eh não foi falha do spike,  
**Gustavo Akira Uekita:** É  
**Luiz Morais:** não foi falha da implementação que eles trouxeram de última hora, não tinha documentação, não tinha nada.  
   
 

### 00:44:39

   
**Gustavo Akira Uekita:** eu vou colocar essa nova regra. Eh, essa nova regra vista ontem, eh,  
**Luiz Morais:** Tomamos conhecimento ontem,  
**Gustavo Akira Uekita:** essa e essa nova regra vista ontem,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** eh, vai demandar um tempo de desenvolvimento do nosso lado, não é um juste tão simples e estamos calculando internamente contínuo.  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** Ótimo,  
**Luiz Morais:** Isso. Agora não é não é bom também dar a entender que vai demorar muito não,  
**Gustavo Akira Uekita:** porque  
**Luiz Morais:** porque o pessoal tá meio eles vão achar que a gente eh, como é que se diz? Eles vão achar que a gente é lento também, né? Aí tem que ter aquele equilíbrio, né? Nem pode parecer que a gente errou no spike, nem que a gente errou na  
**Gustavo Akira Uekita:** vou eu vou colocar,  
**Luiz Morais:** implementação.  
**Gustavo Akira Uekita:** estamos analisando em estamos analisando internamente, porém acreditamos que seja rápido.  
**Luiz Morais:** Boa, boa. Porque senão parece que a gente tá botando dificuldade também ficaria ruim, né?  
**Gustavo Akira Uekita:** Uhum. Essa nova regra identificada ontem em conjunto eh em conjunto em conjunto está sendo analisada internamente pelo  
   
 

### 00:45:34

   
**Luiz Morais:** Perfeito.  
**Gustavo Akira Uekita:** time pelo time, mas acreditamos que seja rápido. Pronto, vai ser essa minha fala, porque basicamente demonstra que é uma regra nova pra gente.  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** É, a não nos comprometemos com nenhuma data.  
**Luiz Morais:** E mostra a reação e boa vontade da gente.  
**Gustavo Akira Uekita:** Aí mostra boa vontade pra  
**Luiz Morais:** Perfeito.  
**Gustavo Akira Uekita:** gente.  
**Luiz Morais:** Tentando achar que você já tinha essa regra lá do SDK.  
**Gustavo Akira Uekita:** Faço a menor ideia. É,  
**Luiz Morais:** Não,  
**Gustavo Akira Uekita:** cara, o Aurélio tá tá um  
**Thiago Lobo Da Silva:** Fire, né?  
**Gustavo Akira Uekita:** fire  
**Luiz Morais:** ó do Aurélio mesmo. Aurélio deve est com alguns clones mesmo, porque t que esse hom tá mandando  
**Gustavo Akira Uekita:** não que  
**Thiago Lobo Da Silva:** Cara, não tá usando nem code,  
**Gustavo Akira Uekita:** isso os  
**Thiago Lobo Da Silva:** mais tá usando deven lá que é um agente  
**Luiz Morais:** daqui. Acho que é mais tranquilo.  
**Gustavo Akira Uekita:** car os caras tem o Aurélio tem quatro PR aberto em trust document cinco, na verdade não, quatro. Um é do Gabriel,  
   
 

### 00:47:06

   
**Luiz Morais:** ser mais tranquilo.  
**Gustavo Akira Uekita:** acho. Eh, eu acho que é mais tranquilo. Nossa senhora. O cara, o cara tá um file. Eu já, eu, eu já vou falar assim, então, o cara não quer refatorar também o conceito de document, não? Aproveita, já tá tanto trabalho  
**Luiz Morais:** Ah,  
**Gustavo Akira Uekita:** mesmo.  
**Luiz Morais:** falar em clones do Aurélio, velho. Eu precisoar com você. Tô muito empolgado. Tô, eu tenho uma VPS, né, a Hostinger. E eu tô testando lá o hardness do Paper Clip.  
**Thiago Lobo Da Silva:** Ah,  
**Luiz Morais:** Cara, eu tô gostando demais, você é doido.  
**Gustavo Akira Uekita:** Carack.  
**Thiago Lobo Da Silva:** qual,  
**Luiz Morais:** E aí o Paper Clip.  
**Thiago Lobo Da Silva:** qual vai?  
**Gustavo Akira Uekita:** Paper  
**Luiz Morais:** E aí ele tem um painel completo.  
**Thiago Lobo Da Silva:** Obrigado.  
**Luiz Morais:** Quando instalar ele,  
**Gustavo Akira Uekita:** clip.  
**Luiz Morais:** ele sobe um, tem umas formas de instalar pelo próprio hosting. Você já pode instalar ele lá que ele já aparece instalado, mas você não versiona.  
   
 

### 00:48:03

   
**Luiz Morais:** Se perder para migrar é horrível. Aí a versão melhor para migrar é você criar um repositório, criar o docosto, subir o PP clipe com ele as config foi como eu fiz. Quando ele sobe ter um painel,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** você gerencia tudo pelo painel. Aí você cria lá configura company, eh, o aí tem o o os agentes, ele já cria um CEO, depois eu transformei ele para Team Lead e criei um dev e um engenheiro de qualidade. Mas você podia criar mais. E aí, cara, a gente cria os agentes, a gente dá as metas, ele é task driven, o a forma que ele trabalha, né? Ou seja, por teste. Você pode criar tesque, ele vai lá e faz,  
**Gustavo Akira Uekita:** Mhm.  
**Luiz Morais:** mas você pode criar metas, eh, e ele vai lá e cria tesques para aquela meta, trabalha sozinho. Por exemplo, que tem um CRMzinho, né? E aí, ah, colocando assim, eh, a meta é pesquisar CRMs de pro público tal, tal e implementar filtros para melhorar e tal, t tal. Aí ele vai ficar pesquisando a internet e criando filtros e criando tesques para isso.  
   
 

### 00:49:02

   
**Thiago Lobo Da Silva:** Ja.  
**Luiz Morais:** E tem um board já pronto, cara. Lá, ó, to in progress blocket. Quando ele quando ele precisa de alguma coisa, coloca em block. aparece o aviso lá que eu tenho que responder e mover para Tiu de novo. Eh, massa demais, cara.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Massa demais. Você consegue ver os agentes. Eu configurei ele com um open code local usando de C que ele tá hoje.  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** Mas de ontem eu também configurei o Codex dentro do Open Code para eu poder  
**Gustavo Akira Uekita:** Ah, cara, é  
**Luiz Morais:** usar GPT Plus.  
**Gustavo Akira Uekita:** legal.  
**Luiz Morais:** Eu botei também a API do da Open para puxar o Codex pela API. Mais cara, eu botei 10 ontem, comeu 3 assim poucos minutos no dá certo.  
**Gustavo Akira Uekita:** Угуm.  
**Luiz Morais:** Não compensa não. Aí que eu fiz, usei o GPT Plus que é fixo lá, é 20 por mês. E aí coloquei como fallback os modelos do Deepsic. A gente tem como colocar. Aí quando o Codex bateu, estourar a a o pacote dele da franquia,  
   
 

### 00:50:01

   
**Gustavo Akira Uekita:** Just  
**Luiz Morais:** aí ele joga nos modelos do deepsic. são mais lentinhos, mas devagarinho eles conseguem quebrar as testes.  
**Gustavo Akira Uekita:** ah P que sempre foi mais lentinho mesmo.  
**Luiz Morais:** Cara, o bom é, por exemplo, a gente pode dar uma meta, por exemplo, manter a documentação X sempre atualizada, para ficar olhando lá. Toda vez que tiver alguma coisa atualizar, ele vai lá, faz uma análise, faz o coisa e abre um PR. Beleza? A legal. Não dá para usar em tudo não, mas dá para automatizar algumas coisas com equilíbrio também, porque às vezes só a gente o custo de instrumentar tudo às vezes é mais maior do que você ir lá e fazer sozinho, né? Tem que fazer sentido, tem que ser alguma coisa que vá usar muito no futuro.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Não faz sentido a gente criar isso, por exemplo, para KLO, não tem muita coisa repetida. É umas coisas que ater que pode fazer sentido,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** mas tipo bug que todo dia é um bug diferente, não vai valer a pena.  
**Gustavo Akira Uekita:** É verdade. Caraca.  
**Luiz Morais:** Mas eu gostei, mano.  
   
 

### 00:51:10

   
**Luiz Morais:** Tô gostando. E é grátis, é open source. A gente instala lá. Eu criei até um domíniozinho, paperclip.com.  
**Gustavo Akira Uekita:** Companies. Caraca, esse cara é literal é literalmente um um  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** arcanograma. Olha que legal.  
**Luiz Morais:** tô gostando demais, cara. Vou testar mais. Ontem foi o depois que eu saí do trabalho, onde passa a noite toda brincando com ele meio viciado, viciado nele. E aí o ideal que eu criei uma open local na minha máquina, meu PC pessoal. E aí eu criei uma chave SSH para VPS. Então, tipo, basicamente eu faço meu PC local e ele configura na VPS, depois so agente, joga no YouTube, comida e depois cria os outros agentes. Então é, a facilidade é muito grande, mano. Se der problema lá, ele mesmo, o agente do Open meu Note mesmo, vai lá, entra na VM, olha os logs e aí  
**Gustavo Akira Uekita:** Угуm.  
**Luiz Morais:** eu uso do Opencode local para configurar esse harness aí, ajustar e tudo. E aí os agentes mais para fazer já o desenvolvimento, criei um repositório lá de front de back, um apzinha para testar, entendeu?  
   
 

### 00:52:30

   
**Luiz Morais:** E aí os do paper clip fica trabalhando nessa AP aí, nesse front precisa mexer no paper clip ou alguma coisa mais local, eu jogo no local. Não tá muito, ainda falta configurar algumas coisas ainda. Tá bem no início. Eu no início eu tinha feito isso manualmente. Eu tinha criado um board e eu tinha criado agentes no openboard para isso com aquele RPI lá e feito manualmente. E agora eu vi que o PaperCP faz tudo isso automaticamente, cara, né? Traz um board. Pronto, metas, configuração dos agentes. Você vê a execução deles, pode fazer teste de saúde dos agentes para você tá olhando, colocar fullback de de modelos. conectar via API com o modelo. Como é que conectava via e pelo copyright, pelo code, mesma coisa, o open todo roda dentro dele. Aí eu tô usando os agentes do open code aqui, ó. A licença que eu tenho do pessoal do copilot. Aí quando acaba a franquia back para o deep city. Mas acho massa, inclusive uma experiência muito boa, cara, porque a gente fala tanto de Harness agora e é uma forma fácil de aprender hardness. Ele tem um hard automatizado com interface visual. Eu achei, tô achando muito, muito bacana.  
   
 

### 00:53:51

   
**Luiz Morais:** No na host tem do open cloud também, mas tô achando melhor o paper clip, porque o paper clip você pode colocar até o open cloud dentro dele. E a questão dos agentes trabalhando é bom, é quando a gente cria agentes, ele cria o a instruções dos agentes. Nas configurações tem as instruções do agente, que na prática é o aqueles arquivin MD que a gente tem do agente aqui. Tem skills, tem tudo. Pode criar skills. Basicamente ele é para orquestrar com interface visual ainda. E ainda esse test driving que você dá a meta, ele facilita  
**Gustavo Akira Uekita:** Uhum. Interessante, cara.  
**Luiz Morais:** demais.  
**Gustavo Akira Uekita:** Eh, mas beleza, pessoal. Eh, eh, muito legal as coisas de ar. A gente tem que verificar o que a gente pode utilizar aqui dentro, porque nossa senhora,  
**Thiago Lobo Da Silva:** Ne.  
**Gustavo Akira Uekita:** é tanta coisa, mas a gente pode ir vendo aos poucos, porque literalmente a gente tem tanta coisa para fazer que tá  
**Luiz Morais:** É muito, é, tem que ter cuidado também,  
**Gustavo Akira Uekita:** maluco.  
**Luiz Morais:** porque o custo de instrumentar, de preparar é alto.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Sentido para você automatizar demandas que vai ter muito no futuro.  
   
 

### 00:54:54

   
**Luiz Morais:** Por exemplo, esse mesmo que a gente pensou de automatizar, talvez o Microsoft t\*\*, só ele assim, só por ele mesmo é mais rápido a gente mesmo implementar do que a gente parar, gastar um tempo para criar um harness e tudo aqui só para isso,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** entendeu? Para fazer sentido, teria que ter mais coisas, a menos que seja uma visão da empresa querer eh ver ou treinar os déficitos a criar reso. Aí já faz sentido por essa para essa por esse assunto aí.  
**Gustavo Akira Uekita:** É, é por essa prática, mas  
**Luiz Morais:** Mas eu mesmo passei umas 4 horas ontem e ele  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** ainda tá precisando de muita coisa.  
**Gustavo Akira Uekita:** Uhum. Boa, pessoal. Um bom trabalho aí, pessoal.  
**Luiz Morais:** Valeu,  
**Gustavo Akira Uekita:** Bom,  
**Luiz Morais:** pessoal.  
**Gustavo Akira Uekita:** bom trabalho e se a gente não se vê,  
**Thiago Lobo Da Silva:** Valeu, time.  
**Luiz Morais:** Até mais,  
**Gustavo Akira Uekita:** um bom final de semana.  
**Luiz Morais:** né? Final de semana.  
**Gustavo Akira Uekita:** Valeu, pessoal.  
**Luiz Morais:** Valeu,  
**Thiago Lobo Da Silva:** Valeu,  
**Gustavo Akira Uekita:** É, nós  
   
 

### A transcrição foi encerrada após 00:55:54

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr