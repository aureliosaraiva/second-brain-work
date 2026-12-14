# ð Observações  

 mai. 20, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MjBUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ScAPc9JyWL9q96g-Qyd7czGTbleG1o7HBWpooYLSccA/edit?usp=drive_web&tab=t.1aotfa7ci2ur) 

  
  

### Resumo

Reunião abordou atualizações de infraestrutura, implementações de biometria e a estratégia para integração de sistemas.  
  
**Atualizações de infraestrutura**  
A equipe implantou a infraestrutura de limite de taxa em produção sem falhas. O serviço de cota e lançamento segue em fase de revisão técnica.  
  
**Implementação e biometria**  
A integração com Unico versão 3.20.7 foi estabilizada. Decidiu-se liberar a funcionalidade para 10% dos usuários após o processamento de operações em lote.  
  
**Migrações e automação**  
A migração de biometria no Backend For Frontend foi concluída com sucesso. A equipe implementou automações para otimizar revisões de código e fluxo de trabalho.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Luiz Morais\] Finalizar Migração: Finalizar os comentários do código para o PR atual e iniciar as tarefas de migração de documentoscopia.
  - \[Luiz Morais\] Comitar Melhoria: Comitar e puxar a melhoria na ferramenta de revisão de solicitações de pull.
  - \[Henrique Luiz Sousa\] Confirmar SDK: Realizar uma busca mais profunda na documentação para confirmar a questão da SDK e responder na thread.
  - \[Gustavo Akira Uekita\] Iniciar Implantação: Iniciar a implantação de 10 por cento da atualização em produção após a conclusão do período de BOP.

  
  

### Detalhes

  - **Abertura e Logística da Reunião**: A reunião teve início com os participantes aguardando a chegada de Henrique Luiz Sousa ([00:00:00](https://docs.google.com/document/d/1ScAPc9JyWL9q96g-Qyd7czGTbleG1o7HBWpooYLSccA/edit?ouid=108913238464406425154#heading=h.npk1j5v8lphr)). Erika Miwa Takahama compartilhou dificuldades com o transporte público na linha lilás, relatando um tempo de deslocamento superior a uma hora, enquanto Thiago Lobo Da Silva comentou sobre o trânsito caótico no local, planejou uma visita ao escritório para o almoço e observou melhorias no ambiente local conforme informações do grupo de condomínio ([00:07:16](https://docs.google.com/document/d/1ScAPc9JyWL9q96g-Qyd7czGTbleG1o7HBWpooYLSccA/edit?ouid=108913238464406425154#heading=h.gjllczbofhgy)).
  - **Atualização de Infraestrutura e Cota**: Thiago Lobo Da Silva informou que a persistência e a infraestrutura do limite de taxa (rate limit) foram aprovadas e implantadas em produção sem intercorrências. A segunda tarefa, referente ao serviço de cota e lançamento (rollout), encontra-se em revisão de código, sem impedimentos técnicos no momento ([00:08:48](https://docs.google.com/document/d/1ScAPc9JyWL9q96g-Qyd7czGTbleG1o7HBWpooYLSccA/edit?ouid=108913238464406425154#heading=h.ae69wva1owla)).
  - **Integração com Unico e Testes**: Gustavo Akira Uekita detalhou operações realizadas com o sistema Unico, definindo a versão 3.20.7 para garantir estabilidade e evitar incompatibilidades. Após testes bem-sucedidos em ambiente de homologação (staging) e em produção, foram observados erros esperados relacionados à experiência de biometria ([00:08:48](https://docs.google.com/document/d/1ScAPc9JyWL9q96g-Qyd7czGTbleG1o7HBWpooYLSccA/edit?ouid=108913238464406425154#heading=h.ae69wva1owla)). A implementação de uma liberação para 10% dos usuários está aguardando o encerramento do processo de processamento de operações em lote (BOP) para garantir a segurança dos testes ([00:10:08](https://docs.google.com/document/d/1ScAPc9JyWL9q96g-Qyd7czGTbleG1o7HBWpooYLSccA/edit?ouid=108913238464406425154#heading=h.8k3l04mn3o1o)).
  - **Progresso em Migrações e Implementações**: Luiz Morais relatou um alto volume de produtividade, finalizando uma tarefa e implementando outras seis, incluindo a migração de biometria do sistema de Backend For Frontend (BFF), que está em fase de revisão ([00:10:08](https://docs.google.com/document/d/1ScAPc9JyWL9q96g-Qyd7czGTbleG1o7HBWpooYLSccA/edit?ouid=108913238464406425154#heading=h.8k3l04mn3o1o)). As atividades concluídas envolveram a remoção de widgets de biometria (mais de 100 arquivos alterados), a normalização da captura biométrica (mais de 100 arquivos alterados), além da implementação de esquemas, gateway, serviço e Interface de Programação de Aplicações (API) de biometria. O sistema biométrico foi registrado no BFF principal com o prefixo apropriado, e Luiz Morais planeja iniciar as tarefas de migração de documentoscopia após tratar os comentários pendentes na revisão de código ([00:11:37](https://docs.google.com/document/d/1ScAPc9JyWL9q96g-Qyd7czGTbleG1o7HBWpooYLSccA/edit?ouid=108913238464406425154#heading=h.glqagp8az4yn)).
  - **Uso de Ferramentas e Melhorias de Processo**: Luiz Morais destacou que o uso do Supabase tem otimizado o fluxo de trabalho, reduzindo etapas nas tarefas. Além disso, houve um aumento na velocidade de revisões (throughput) e Luiz Morais implementou uma melhoria em uma habilidade de automação para auxiliar na revisão de Pull Requests (PR), que já gera sugestões e análises automáticas com base nas instruções fornecidas ([00:13:05](https://docs.google.com/document/d/1ScAPc9JyWL9q96g-Qyd7czGTbleG1o7HBWpooYLSccA/edit?ouid=108913238464406425154#heading=h.l5jh9j1odxnh)).
  - **Discussão sobre Documentos de Vistoria e SDK**: Gustavo Akira Uekita mencionou que a equipe está criando documentos para vistoria de documentos, o que poderá exigir a criação de novos tipos ou grupos de usuários e ativos. Houve um debate sobre as restrições da Software Development Kit (SDK) do Unico, especificamente quanto ao uso de múltiplos hosts. A equipe identificou que a documentação oficial não é clara sobre essa possibilidade e planeja investigar mais profundamente para confirmar as diretrizes de segurança e atualização ([00:14:25](https://docs.google.com/document/d/1ScAPc9JyWL9q96g-Qyd7czGTbleG1o7HBWpooYLSccA/edit?ouid=108913238464406425154#heading=h.v3qcgp4kapds)).
  - **Iniciativa de Agentes de Documentoscopia**: Luiz Morais questionou sobre a criação de agentes de documentoscopia, mencionando uma possível iniciativa de terceiros. Gustavo Akira Uekita esclareceu que se trata de uma iniciativa da AI Factory, departamento apartado do grupo, e confirmou que ainda não houve conversas formais entre o time e a AI Factory sobre essa implementação ([00:17:35](https://docs.google.com/document/d/1ScAPc9JyWL9q96g-Qyd7czGTbleG1o7HBWpooYLSccA/edit?ouid=108913238464406425154#heading=h.jl1kjowryn1g)).
  - **Encerramento da Reunião**: A reunião foi encerrada com os participantes confirmando a localização no 30º andar e trocando votos de bom trabalho e um bom almoço ([00:17:35](https://docs.google.com/document/d/1ScAPc9JyWL9q96g-Qyd7czGTbleG1o7HBWpooYLSccA/edit?ouid=108913238464406425154#heading=h.jl1kjowryn1g)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=NqLrdgLqEltbaOcYbdpkDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 20 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Luiz Morais:** Thagão.  
**Thiago Lobo Da Silva:** Bom dia.  
**Luiz Morais:** Bom dia. Beleza.  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** Beleza. É bom pegar uma água aqui enquanto o pessoal chegar. M.  
**Thiago Lobo Da Silva:** Beleza, também vou ter que  
**Gustavo Akira Uekita:** Ah, bom dia, pessoal. Acho melhor, então beleza.  
**Thiago Lobo Da Silva:** Bom dia,  
**Gustavo Akira Uekita:** Eh, o Henrique tá conversando, tá em outro, tá em outra discussão ali. Provavelmente ele não vou entrar. Tá bem concentrado porque provavelmente não vai  
**Thiago Lobo Da Silva:** Beleza,  
**Gustavo Akira Uekita:** entrar. Tá concentrador também.  
**Thiago Lobo Da Silva:** quando quiser a gente começa aqui, então.  
**Gustavo Akira Uekita:** Vou perguntar pro Henrique se Я  
**Luiz Morais:** Ча. Да.  
**Thiago Lobo Da Silva:** A gente tá esperando o Henrique. Isso.  
**Luiz Morais:** Ele dis que ver se o Henrique ia entrar.  
**Thiago Lobo Da Silva:** M.  
**Luiz Morais:** Parece que os caras então lá na na questão da Único. A única cara no início ficou tão boa, fio legal. Agora no finalzinho tá dificuldade.  
**Gustavo Akira Uekita:** O Henrique já tá entrando, pessoal.  
   
 

### 00:07:16

   
**Luiz Morais:** Beleza.  
**Gustavo Akira Uekita:** compartil a tela. Tá vazando muito.  
**Luiz Morais:** Quase nada.  
**Henrique Luiz Sousa:** Bom dia.  
**Thiago Lobo Da Silva:** Bom dia, Ja.  
**Henrique Luiz Sousa:** Câmera não tá aparecendo. Que louco, cara. Olha isso, ela tá ativada aqui.  
**Gustavo Akira Uekita:** Да,  
**Erika Miwa Takahama:** Você não não ia vir, Thaago, hoje  
**Thiago Lobo Da Silva:** Ah, vou tentar ir um pouco mais tarde. Tá muito caótico aqui o ali no lado  
**Erika Miwa Takahama:** ainda bem, porque é é isso que eu ia falar. Eu tive que pegar lilás e assim, eu tava fazendo o cálculo,  
**Thiago Lobo Da Silva:** de  
**Erika Miwa Takahama:** eu fiquei mais de uma hora na lilás, só na lilás. Não recomendo.  
**Thiago Lobo Da Silva:** Ah, talvez eu no hora do almoço aí para almoçar junto, mas espero que tenha melhorado. Eu vi, tem um grupo aqui do condomínio que eles postam se acontece alguma coisa.  
**Erika Miwa Takahama:** É, já melhorou, tá? O designer da de seguros,  
**Thiago Lobo Da Silva:** Beleza,  
**Erika Miwa Takahama:** ele tá vindo agora. Ele mandou mensagem, falou que tá parando um pouco, mas tá bem melhor.  
   
 

### 00:08:48

   
**Thiago Lobo Da Silva:** show de bola. Então, vamos começar aqui. Pode ser desse lado aqui. Começar por mim. Ã, cadê? Ontem a gente passou paraa produção o a persistência e infraestrutura do rate limit, né, da cota foi aprovado pelo pessoal sem nenhum problema. E tá em code review a parte do da tarefa dois ali, né, que é o serviço de cota e rollout. Aí aguardando o review de vocês sem impedimentos. Vou passar aqui pro  
**Gustavo Akira Uekita:** O ã,  
**Thiago Lobo Da Silva:** Akira.  
**Gustavo Akira Uekita:** ontem eu tive que fazer algumas operações da Único, né? Eh, como a versão da Única que eles liberam no npm, nem sempre é a versão que a gente pode usar. Eu setei ela especificamente para 3.20, 3.7, pra gente não ter problemas, né? A última versão estável. Além do que eu fiz alguns testes em staging, eles falaram lá que era o comportamento esperado e agora eu acabei de fazer um teste em produção e deu tudo certo. Teve alguns erros lá que são erros esperados da experiência de biometria, né?  
   
 

### 00:10:08

   
**Gustavo Akira Uekita:** Mas nada demais. Eh, eu testei no meu no meu iPhone, no nos no computador é um pouquinho mais complicado. Eh, em relação a isso, a gente ainda não subiu 10% por causa que para testar em em benefícios, porque tá rolando BOP agora. Então, a gente tá esperando BOP parar pra gente poder começar a pelo menos 10% pra gente ver alguns leads e na esteira pra gente ver o que que tá ver o que acontece. E na parte, eu vou voltar na parte daqui a pouco, na parte componentes de residência no repositório de semedimentos.  
**Thiago Lobo Da Silva:** Boa. Passar aqui para o Luiz.  
**Luiz Morais:** Boa. Eu e o Claudio batemos o nosso recorde ontem. Foi uma tesque finalizada e seis novas tesques implementadas. Foi bem rápido. Acabei a migração de biometria já do do BFF. Ah, acabei a implementação, né? Tá em review. O tempo de PR segura um pouquinho. Eh, mas já vou entrar, já vou começar a puxar as tesques de documentoscopia. migração documentoscopia. Eh, só para ficar registrado aí na transcrição, as que foram feitas ontem.  
   
 

### 00:11:37

   
**Luiz Morais:** Eh, ontem eu finalizei essa tesque de remoção de widgets de biometria. Ah, foi bem fechada, ela envolveu mais de 100 arquivos. Eh, depois eu implementei essa da nova, desculpe, da normalização de biometric capture paraa biometria. E aí a gente tinha feito os estudos dessa forma e teve que renomear, reconfigurar para poder não ficar a redundância. Também envolveu mais 100 artos. Ah, depois eu implementei essa essa tesca aqui de implementar biometric esquemas. Depois eu implementei essa tese aqui de ã agora já tá na cor review, é de realizar, não, desculpe, de implementar o biometric gateway. Depois implementei outra tesque de implementar o biometric service. Depois eu implementei essa outra tesque de implementar Biometric API HS. E depois eu implementei essa outra tesca aqui de registrar o biomético no BFF principal com prefixo biomético, que é a rota dele, onde ele o o principal vai chamar ele. Eh, estou vendo, tem uns comentários de pod review. Aí eu vou tratar esses comentários para finalizar e começar a puxar testes já da migração de documentoscopia. Eh, não estou com impedimentos.  
   
 

### 00:13:05

   
**Luiz Morais:** Eh, a Super Base, só já trazendo feedback positivos, a Super Base tem ajudado bastante ajudar a fazer as tescas agora com menos passos. Além disso, eu tenho feito reviews também, o truput da galera toda tá muito alto e aí a gente tá fazendo muito reviews. Eh,  
**Thiago Lobo Da Silva:** Так.  
**Luiz Morais:** e aí eu até fiz uma pequena melhoria na skill aqui para quebrar ela para review de PR, onde ela já automatiza outras coisas também. tô testando localmente, foi uma um ajuste rápido feito pelo próprio cloud. Eh, funcionando direitinho, eu vou comitar e puxar até a próxima dele essa melhoria nas tesc de review também. Basicamente eu chamo agente @agente review, jogo a review e ele já tem todas as instruções do que fazer, já gera sugestões e já faz análise. Bem bacana. Pronto. Da minha parte era isso.  
**Gustavo Akira Uekita:** Boa.  
**Henrique Luiz Sousa:** Eu tenho  
**Gustavo Akira Uekita:** Eh, eu tenho só e eu só tenho um pst dele,  
**Henrique Luiz Sousa:** sói.  
**Thiago Lobo Da Silva:** Tá ecoando aí, gente.  
**Gustavo Akira Uekita:** pessoal, que o time de eu não sei qual é o time, eh, o Kid veio para me procurar para conversar um pouquinho sobre o document.  
   
 

### 00:14:25

   
**Gustavo Akira Uekita:** Eh, eles vão colocar os os documentos de vistoria de document agora. Então, eh, eles vão criar lá um tipo novo e, provavelmente eles vão ver se vai ter um grupo novo. Isso, user e asset. E nesses testes da Único, basicamente a gente já tá finalmente time de o time da Única vai falar lá que não era coisas novas, mas né, padrão sempre. A gente espera acho que colocar isso à tarde, né, depois do BOP. E mas é isso,  
**Henrique Luiz Sousa:** Só para confirmar aquela questão da SDK aqui que eles falaram que não é  
**Gustavo Akira Uekita:** pessoal.  
**Henrique Luiz Sousa:** restente, isso tinha em alguma documentação que eu vou responder lá na trada, mas é importante a confirmar isso antes,  
**Luiz Morais:** A gente tinha procurado rápida naquele dia,  
**Henrique Luiz Sousa:** né?  
**Luiz Morais:** não foi ainda não encontramos. Só que foi uma busca mais rápida que a gente questionou isso aí.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Mas vale uma busca mais profunda.  
**Henrique Luiz Sousa:** Mas só pode  
**Gustavo Akira Uekita:** Aí você já pode falar que não fica tão claro, porque mesmo que se se tiver não tá em lugar muito hábil pra gente verificar. E na versão geral do SDK, pelo menos que eu tô olhando aqui, ó, não tem nada falando sobre SDK aqui por host, pelo menos que eu tô olhando aqui.  
   
 

### 00:16:00

   
**Gustavo Akira Uekita:** É capitografia, não sei o quê. O ST também incluir oficação de código. É, não fica tão claro não. Com o máximo de segurança inf que seja devidamente atualizado, responsável do cliente acompanhar mais recentes, blá blá blá política de atualização não sei o quê.  
**Luiz Morais:** múltiplas SDK, Não.  
**Gustavo Akira Uekita:** Não devia tá na visão geral do STK, né? da teoria, pelo menos uma menção, tipo, sobre a menção das atualizações da FDC, você devia ter pelo menos um cardzinho a mais que escrito. Ah, se você tiver mais de uma US, mais de um host eh terá que ter mais de um SDK aqui. Não tem nada. Evite muito  
**Henrique Luiz Sousa:** Bom, a gente pode ver isso assim também depois,  
**Gustavo Akira Uekita:** tempo.  
**Henrique Luiz Sousa:** tá? Tá tudo bem. Eh, bom, beleza. Acho que não tenho nenhum ponto para hoje também.  
**Luiz Morais:** Всё.  
**Henrique Luiz Sousa:** Eh, aqui nós  
**Gustavo Akira Uekita:** Aqui nas melhores práticas também não tem muita coisa a ver com isso não. Não tem nada sobre rush não.  
   
 

### 00:17:35

   
**Gustavo Akira Uekita:** nem na visão geral, nem no nem nas melhores práticas da implementação.  
**Thiago Lobo Da Silva:** Так.  
**Gustavo Akira Uekita:** É, beleza, pessoal, a gente pode vero isso depois. né? Importante é a gente entregar isso com qualidade, produção. Pode falar,  
**Luiz Morais:** Já entrando em outro assunto,  
**Gustavo Akira Uekita:** bispo.  
**Luiz Morais:** acho que é o CF, né? Aquele tava na Taral junto com o Sérgio, falou que estão criando agentes de documentoscopia. Vocês sabem qual iniciativa é?  
**Gustavo Akira Uekita:** Ó, o C cara, eu acho que é uma das iniciativas lá do Tibet Factory, né?  
**Erika Miwa Takahama:** Seg.  
**Gustavo Akira Uekita:** A Factor, então e a gente pode até conversar mais com eles sobre isso, mas é uma iniciativa do pessoal de I Factor, que é tecnicamente apartado nosso de nós, né? Eles fazem várias iniciativas, eles podem estar atacando outra coisa também, mas tem isso no backlog, então a gente tem que ver. Mas não teve teve nenhuma conversa sobre isso, né, Henrique? Eu teve alguma conversa sobre ã utilização de agentes dentro de documentoscopia aí a Factor veio conversar com a  
**Thiago Lobo Da Silva:** Vocês  
**Gustavo Akira Uekita:** gente. Não teve nenhuma conversa em cima disso por enquanto, tá pessoal? pelo menos conosco.  
**Luiz Morais:** Beleza. Tak.  
**Thiago Lobo Da Silva:** estão em que andar aí, pessoal? Faz tanto tempo que eu não vou que eu não sei nenhum andar. da  
**Gustavo Akira Uekita:** Trzinho 30.  
**Thiago Lobo Da Silva:** 30º  
**Gustavo Akira Uekita:** Beleza, pessoal. Mais algum ponto? Boa, pessoal. Bom almoço, bom trabalho e boa vida. Boa pro trabalho também. Boa vinda para cá é complicado mesmo. Metrô de São Paulo é uma bela maravilha.  
**Thiago Lobo Da Silva:** daqui a pouco tô aí, galera.  
**Henrique Luiz Sousa:** Valeu, galera.  
**Gustavo Akira Uekita:** Nice.  
**Thiago Lobo Da Silva:** É nós.  
**Erika Miwa Takahama:** Valeu, pessoal.  
   
 

### A transcrição foi encerrada após 00:20:05

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr