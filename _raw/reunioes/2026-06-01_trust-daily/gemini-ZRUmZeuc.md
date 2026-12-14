# ð Observações  

 jun. 1, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA2MDFUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?usp=drive_web&tab=t.qo53046uimra) 

  
  

### Resumo

Reunião abordou status de migração, otimização de IA, automação de fluxos e estratégias de custos operacionais.  
  
**Status da Migração Biometria**  
A equipe decidiu manter a biometria no sistema Trust temporariamente para evitar retrabalho. Definir a arquitetura do link permanece como prioridade pendente.  
  
**Otimização IA e Automação**  
Automação supervisionada demonstrou maior produtividade que sistemas autônomos. A persistência de arquivos de contexto simples foi definida para evitar latência em IAs.  
  
**Ferramentas e Custos Operacionais**  
O grupo optou pelo modelo Sonnet devido à melhor relação custo-benefício. Práticas de estruturação de prompts foram reforçadas para mitigar falhas de processamento.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Henrique Luiz Sousa\] Cobrar retorno: Enviar mensagem para a equipe responsavel solicitando definicao sobre a biometria via link.
  - \[Luiz Morais\] Enviar review: Disponibilizar a revisao do ultimo documento de migracao para o Gustavo.
  - \[Gustavo Akira Uekita\] Adicionar spike: Criar pull request para integrar o novo spike de migracao no repositorio Trust.
  - \[Luiz Morais\] Analisar starter kit: Verificar se o starter kit possui relacao com a memoria persistida do Cloud.
  - \[O grupo\] Avaliar melhorias: Analisar formas de incrementar o starter kit com as funcionalidades de memoria observadas.
  - \[Luiz Morais\] Revisar PR e Spike: Analisar os documentos e enviar feedback ou pontos de melhoria no grupo.
  - \[Gustavo Akira Uekita\] Criar Plano de Ação: Elaborar o plano com base no feedback recebido e validar sua coerência com a equipe.
  - \[Gustavo Akira Uekita\] Criar e Iniciar Tarefas: Executar os comandos no sistema para gerar as tarefas e puxar o trabalho para a execucao.

  
  

### Detalhes

  - **Status de Migração e Biometria via Link**: Luiz Morais reportou a conclusão da migração de código e a abertura de 15 novos Pull Requests (PRs), restando apenas a finalização de testes, documentação e telas de sucesso. Foi discutida a pendência referente à biometria via link, especificamente sobre a decisão arquitetural de direcionar para o widget ou via orquestrador, com Luiz Morais aguardando um retorno do time para avançar ([00:05:26](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.3dts3wgloj2c)). Henrique Luiz Sousa e Gustavo Akira Uekita analisaram caminhos alternativos, como importar o componente diretamente no Customer Journey Web ou criar uma aplicação do tipo RUTA, mas concordaram que uma definição clara é necessária antes de proceder ([00:08:20](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.28rdedbuyk4g)).
  - **Estratégia de Coexistência de Biometria**: O time decidiu manter a implementação atual da biometria dentro do sistema 'Trust' como medida temporária, evitando retrabalho enquanto não há uma definição sobre a migração para a nova estrutura de link ([00:10:16](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.kv8ko3wl01l7)). Henrique Luiz Sousa comprometeu-se a contatar os responsáveis pela decisão via marcação na thread de discussão para agilizar o processo ([00:11:13](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.q9qbybpznh7a)).
  - **Uso do Cloud MD e Procedimentos de Backup**: Luiz Morais destacou que a utilização do Cloud MD para persistência de memória em sessões trouxe ganhos de performance ([00:12:03](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.xw2ezlj1eami)). Henrique Luiz Sousa alertou a equipe sobre a necessidade de realizar o backup do Cloud MD antes da instalação do 'Starter Kit' para evitar perdas, mencionando que validou esse procedimento em uma reunião de alinhamento com outros times ([00:13:03](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.q6h84pr1pibq)).
  - **Status dos PRs e Componente de Resiliência**: Gustavo Akira Uekita informou que os PRs de metadados dos provedores estão em andamento nos ambientes de 'Events', 'Staging' e 'Trust', visando permitir que o time de 'Riskols' consuma esses dados para o CRI. Quanto ao componente de resiliência, Gustavo Akira Uekita está ajustando os spikes após receber comentários de Luiz Morais e Thiago, preparando-se para iniciar o plano de ação ([00:15:04](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.rimvvznyf2j9)).
  - **Eficiência da IA na Revisão de Código**: Houve uma discussão sobre a assertividade da IA na revisão de PRs ([00:16:35](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.8bsa4vqruynq)) ([00:18:46](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.tclj851njtlf)). Luiz Morais e Gustavo Akira Uekita notaram que, embora a IA identifique bugs críticos com precisão, a taxa de sucesso em correções menores é de cerca de 30%, sendo necessária a supervisão humana para garantir a qualidade das entregas. O grupo concluiu que a automação supervisionada apresenta maior produtividade do que a execução totalmente autônoma ([00:16:35](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.8bsa4vqruynq)) ([00:19:40](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.d2qmczax0ao)).
  - **Versionamento de Contexto para IA**: O time debateu a estratégia de persistir arquivos de contexto (como o MD dos spikes) para melhorar a performance da IA ([00:20:20](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.yl0w9a47v6g6)). Ficou definido que devem ser mantidos arquivos simples e organizados para fornecer contexto ao projeto, evitando o inchaço da base que causaria latência ou consumo excessivo de tokens ([00:22:54](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.syctjao0gi4u)). Luiz Morais mencionou a possibilidade futura de implementar uma base de conhecimento compartilhada ou RAG ([00:24:39](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.p2gskl6490ov)).
  - **Revisão de Interface**: Gustavo Akira Uekita solicitou a revisão de Luiz Morais para as novas telas (V3/V4), enfatizando a importância de manter os componentes enxutos para evitar alucinações da IA durante o desenvolvimento ([00:26:58](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.8k763cb95abb)).
  - **Automação de Agentes e Fluxo de Trabalho**: Luiz Morais apresentou a configuração de um grupo de agentes ('Plan', 'Execute', 'Critic') que operam em um orquestrador para automatizar a criação e o teste de Pull Requests, onde o 'Critic' valida as entregas ([00:28:52](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.d6rdrawzjf8v)). Gustavo Akira Uekita descreveu seu setup de automação, que inclui agentes especializados (PM, QA, Engenheiro) operando em autopilot e uma rotina que verifica PRs a cada 8 horas para gerar novas tarefas ([00:30:38](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.kxxrb5ngdypa)).
  - **Integração com GitHub Projects e Scripts de Rotina**: O grupo discutiu o uso do GitHub Projects para gerenciar o ciclo de vida das tarefas ('To Do', 'In Progress', 'In Review', 'Done') ([00:31:32](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.h6l3uvbccf0b)). Luiz Morais detalhou scripts automatizados que verificam tarefas bloqueadas e o status dos projetos, visando reduzir o consumo de cotas e tokens ao lidar com rotinas repetitivas, como verificações de ambiente ([00:32:33](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.nfeduxxy544k)).
  - **Ferramentas de IA e Otimização de Custos**: O time comparou ferramentas como Copilot, GPT, Codex e Opus ([00:35:54](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.5zjpne0rdvf)). Gustavo Akira Uekita e Luiz Morais observaram que o modelo 'Opus' possui um custo elevado (cerca de 10x a cota), optando por alternativas como o 'Sonnet' pela melhor relação custo-benefício ([00:39:31](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.4in8rf5aza2i)). Para melhorar o desempenho, o grupo reforçou a prática de priorizar informações relevantes no início e fim dos prompts, mitigando problemas de "lost in the middle" ([00:38:33](https://docs.google.com/document/d/1MeFgGk2Z0USsm4-0jEu_Lciof0Y_I1uJCdIZRUmZeuc/edit?ouid=108913238464406425154#heading=h.bkcsvclhabbh)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=_hj3R9ZnRFh3JNTphOZtDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 1 de jun. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Guilherme Malinski:** E aí, Gu, bom dia.  
**Gustavo Akira Uekita:** Bom dia, Gui. Tranquilo,  
**Guilherme Malinski:** Vamos, tranquilo você?  
**Gustavo Akira Uekita:** tranquilo. E como foi o final de semana?  
**Guilherme Malinski:** Tranquilão, mano. Descansei bastante. Muito frio aqui. Nossa Senhora, mano.  
**Gustavo Akira Uekita:** Senhor, tá frio mesmo.  
**Guilherme Malinski:** Por aí, tranquilão também.  
**Gustavo Akira Uekita:** Tranquilo. Final de semana foi bom. Só esse fio que tá de lascar,  
**Guilherme Malinski:** Você é louco.  
**Gustavo Akira Uekita:** mas tá  
**Guilherme Malinski:** Eu não tenho blusa,  
**Gustavo Akira Uekita:** tranquilo.  
**Guilherme Malinski:** mano. Tá f\*\*\* botar uma blusa que botar mais uma, mano. Tá muito frio.  
**Luiz Morais:** Bom dia,  
**Guilherme Malinski:** E aí,  
**Luiz Morais:** pessoal.  
**Guilherme Malinski:** beleza.  
**Luiz Morais:** Aqui tá friozinho, gostoso.  
**Gustavo Akira Uekita:** Bist  
**Luiz Morais:** Parecendo ar condicionado. Legal.  
**Guilherme Malinski:** Aí é bom, hein?  
**Luiz Morais:** Meu cabelo tá rebelde. Quantos graus aí nesses dias?  
   
 

### 00:03:49

   
**Guilherme Malinski:** Deixa eu ver aqui. Tava frio, hein? Você é louco. Aqui venta muito, cara. Qualquer ventinho aqui vem gelado demais. E aí, aqui a minha casa bate muito vento assim, porque se abre uma janela, ela quer sair pela outra, bate muito vento para cá. Agora tá 16 graus aqui, mas no final de semana ele chegou a descer até ali, ó. muito gelado.  
**Luiz Morais:** Quando eu morava tava um dia 8º no elevador tinha uma vizinha que era do Rio Grande do Sul. Bela short de blusa assim normal, manga, regata. Eu perguntei: "Você não tá com frio?" Ela falou: "Oxe, isso daqui é calor lá do Rio Grande do Sul.  
**Guilherme Malinski:** Você tá abrido  
**Henrique Luiz Sousa:** Bom dia.  
**Gustavo Akira Uekita:** Bom dia,  
**Luiz Morais:** Bom dia,  
**Gustavo Akira Uekita:** Henrique.  
**Guilherme Malinski:** Henrique?  
**Henrique Luiz Sousa:** Ja.  
**Guilherme Malinski:** Bom dia,  
**Luiz Morais:** Ja. Será que mais alguém vai  
**Henrique Luiz Sousa:** Vamos começando.  
**Luiz Morais:** entrar?  
**Henrique Luiz Sousa:** Tem problema?  
**Luiz Morais:** Ah\! da última vez para quem começou.  
   
 

### 00:05:26

   
**Luiz Morais:** Como Thiago não tá aqui, vai começar a esquerda, direita para esquerda. Ah, depois da última dele, eu consegui passar alguns mes, todos de antes, de quinta passei, mas como quinta, de quinta para sexta eu abri mais 15 novos ps aí, tá? esses 15 na fía, né? O resultado, a boa notícia é que já fez toda a migração da parte de código, as pendências que tem apenas de isso aqui é um spike que tinha de externalização e melhoria e de biometria via link. Eh, biometria tem uma trad. Eh, já até já perguntei qual a decisão do pessoal sobre questão de ir direto pro widget. Eles não responderam ainda. Parece que eles estão ainda vendo isso. Então o que falta agora é só testes, dashboard, documentação. Ali foi de biometria, documentoscopia e implementar as telas de sucesso. Eu vou, enquanto despacho esses PRs, eh, e tá na fila mais de documentoscopia, já vou iniciar o teste aqui de biometria paralelo.  
**Henrique Luiz Sousa:** É, eu não entendi o que que que você que que é a pendência com relação à biometria via  
**Luiz Morais:** Eh, hã,  
**Henrique Luiz Sousa:** link.  
**Gustavo Akira Uekita:** Não decidiu ainda como vai fazer,  
   
 

### 00:07:00

   
**Luiz Morais:** foi alguém  
**Gustavo Akira Uekita:** né? Ainda estão vendo métodos de como eles vão fazer para abrir o link e ir direto pra  
**Luiz Morais:** isso  
**Gustavo Akira Uekita:** biometria. Isso eu tenho até a trad que o Luiz falou que tá aberto, mas não tem nenhuma definição ainda lá.  
**Luiz Morais:** e e eu até já cobrei até para trazer um pouco mais de contexto, porque isso ocorreu mais quando o Henrique tava de fé. Nós fizemos o spike de imigração geral e eh essa questão aí o Mateus trouxe que não tem feature para isso ainda, tudo é dependente do lead formetria, por exemplo. Eh, então ele recomendou abrir essa tradução antes de sair de férias, depois que ele voltou, dia que ele voltou, eu coloquei outra mensagem para ver se o pessoal tinha retorno. pessoal não retornou ainda, parece que ainda estão atuando nisso daí para decidir nisso daí, como algumas coisas que foram decididas lá na época do Spike, questão da observabilidade, etc. Enfim, vou ver aí, eu vou marcar a tradou,  
**Henrique Luiz Sousa:** Eu eu eu achei ela aqui. Achei. Já achei.  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** Eh, tá. Hoje como é que a gente faz? A gente tem uma tela, uma uma tela que usa o componente, certo?  
   
 

### 00:08:20

   
**Gustavo Akira Uekita:** Eh, é que se você tem um lead form, na verdade, que chama o componente, que aí abre que aí abre o componente,  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** né, que é como se fosse uma tela principal, né, que é o lead forme que  
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** Mas ele não bate no nosso componente,  
**Gustavo Akira Uekita:** chamo.  
**Henrique Luiz Sousa:** Lead farm.  
**Luiz Morais:** ele em outro componente, aí vem sendo orquestrado até chegar  
**Henrique Luiz Sousa:** Não, mas na via link é,  
**Gustavo Akira Uekita:** Ah, não. Você tá falando do atual via link, né?  
**Henrique Luiz Sousa:** eu tô falando da atual via link pra gente pensa.  
**Gustavo Akira Uekita:** A gente tem o nosso monorpo que a gente tem sim a nossa página que abre o nosso  
**Henrique Luiz Sousa:** Hã,  
**Luiz Morais:** Ele bate direto no nosso  
**Gustavo Akira Uekita:** vialink.  
**Luiz Morais:** MF.  
**Henrique Luiz Sousa:** tá. E o isso tá dentro do nosso o mono, o o nosso front end, o nosso mono e o nosso mono não pode continuar usando o componente que tá  
**Gustavo Akira Uekita:** Isso tá dentro do nosso R.  
**Luiz Morais:** Isso  
**Henrique Luiz Sousa:** lá.  
**Gustavo Akira Uekita:** E eu não sei se tem um imports lá. Se tiver, a gente  
   
 

### 00:09:13

   
**Henrique Luiz Sousa:** Acho que a gente pode tentar explorar essa linha.  
**Luiz Morais:** não, a gente pode,  
**Gustavo Akira Uekita:** consegue.  
**Luiz Morais:** a gente pode inclusive eles têm um já no novo,  
**Henrique Luiz Sousa:** É.  
**Luiz Morais:** no novo, na nova esteira, nova orquestração, o orquestrador ele importa o nosso edit hoje, já existe,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** tem até uns caminhos que a V  
**Henrique Luiz Sousa:** É, a gente tem que teria que importar o de lá agora.  
**Luiz Morais:** isso, isso, isso. Ah, agora tenho que ver se mesmo ele importando o nosso, ele ainda porque não bate no o widt, nada bate direto no MFE, ele bate direto no custom journal web, que é o orquestrador. Aí ele chama o link de form,  
**Henrique Luiz Sousa:** Ah,  
**Luiz Morais:** aí vem os passo a passos na regrinha,  
**Henrique Luiz Sousa:** entendi, entendi,  
**Luiz Morais:** entendeu?  
**Henrique Luiz Sousa:** entendi. E aí nós teremos que bater no id.  
**Luiz Morais:** Temos que bater  
**Henrique Luiz Sousa:** Eu acho que é uma das um dos caminhos que a gente pode propor lá também,  
**Luiz Morais:** noite.  
**Henrique Luiz Sousa:** né? Se eles não ou a gente construir uma, você falou que é no customer journey, a gente construiu uma no customer journey, uma biometria, via link  
   
 

### 00:10:16

   
**Luiz Morais:** Isso foi o que o Mateus recomendou,  
**Henrique Luiz Sousa:** lá.  
**Luiz Morais:** construir um app do tipo RUT lá no custom Journe para que através disso batesse direto e eu chamo nosso NFE.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** Então a gente  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** rode  
**Henrique Luiz Sousa:** E é, tá, aí a gente tem que entender a diferença de complexidade, né?  
**Luiz Morais:** seria bom se o pessoal colocasse alguma resposta lá,  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** mas parece que eles não tiveram tempo de ver isso ainda.  
**Henrique Luiz Sousa:** É, mas aí a gente não conclui a migração sem isso,  
**Luiz Morais:** Isso.  
**Henrique Luiz Sousa:** né?  
**Gustavo Akira Uekita:** É, tecnicamente a gente pode,  
**Luiz Morais:** Agora já tá na hora de  
**Gustavo Akira Uekita:** tecnicamente a gente pode deixar como tá, né?  
**Luiz Morais:** É.  
**Gustavo Akira Uekita:** Atualmente a gente pode deixar o pessoal com a biometria atual lá dentro de trust. Eh, dentro de trechs, né? Não tem problema. Eles podem coexistir por um tempo. Até o pessoal decide a migração também.  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** Não tem nenhuma perda nesse sentido.  
   
 

### 00:11:13

   
**Luiz Morais:** temporadamente.  
**Gustavo Akira Uekita:** A gente só teria que ficar com de qualquer jeito, a gente ficaria com esse  
**Luiz Morais:** O ruim seria que a gente é,  
**Henrique Luiz Sousa:** Dura é manter os dois, né?  
**Luiz Morais:** eu durei isso.  
**Gustavo Akira Uekita:** repositório.  
**Henrique Luiz Sousa:** Não, o ideal é a gente já ter uma solução para para tratar isso, mas tá bom. Eh, é um é uma é um caminho também no  
**Gustavo Akira Uekita:** Eh, não, assim, eu entendo que não é o melhor dos camis, mas tipo, enquanto o pessoal não decide,  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** né, e paraa gente não fazer nenhuma coisa que a gente vai ter que ter refazer depois, por exemplo, um lead for,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** seria bom,  
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** não sei se seria o melhor método também a gente começar a fazer alguma coisa que pode ser que mude daqui a duas  
**Luiz Morais:** É por isso que eu bom seria eles responderem lá formar  
**Gustavo Akira Uekita:** semanas.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** pragmática.  
**Henrique Luiz Sousa:** Sim. Tá bom. Eu bom,  
**Luiz Morais:** Se puder dar um dá um oi lá, Henrique, para ver se o pessoal movimenta.  
   
 

### 00:12:03

   
**Henrique Luiz Sousa:** eu vou mandar um eu vou mandar um um ar lá @ alguém.  
**Luiz Morais:** Boa.  
**Henrique Luiz Sousa:** Beleza.  
**Luiz Morais:** Perfeito. Em resumo, é isso. Não tem impedimento. Só esse feedback que depois que eu coloquei o Cloud Man, ele tá mais rápido ainda. Tá muito melhor. Cada dia é melhor.  
**Henrique Luiz Sousa:** Ah,  
**Gustavo Akira Uekita:** Sim,  
**Henrique Luiz Sousa:** é,  
**Gustavo Akira Uekita:** C ajuda bastante.  
**Luiz Morais:** O Cláudio Mes, você já sabe o que é o Claudim mesmo.  
**Henrique Luiz Sousa:** hum. É um, é, é, ele persiste a memória, né, do das sessões.  
**Luiz Morais:** Multissão. Isso. Multissão. as decisões,  
**Henrique Luiz Sousa:** Aham.  
**Luiz Morais:** o que ele aprende durante a sessão, ele vai lá parafra ele já acorda sabendo de tudo  
**Henrique Luiz Sousa:** Uhum. É legal.  
**Luiz Morais:** isso.  
**Henrique Luiz Sousa:** E isso isso foi instalado junto com Starter Kit.  
**Luiz Morais:** Não, esse aí eu instalei antes. São só dois comandos simples. A gente roda lá,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** ele já tá tudo funcionando.  
   
 

### 00:13:03

   
**Luiz Morais:** Tem banco vetorial, tem um monte de coisa. Toda mecânica ele já já tem a inteligência do próprio plugin. Aquele starter kit eu vou analisar direitinho. Tem umas questão de start e update de contact. Eu vou verificar se tem a ver com memória persistida. Se não tiver acho que faz sentido continuar usando o  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** cloud.  
**Henrique Luiz Sousa:** Tá. Eh, acho que vale a gente pensar, avaliar como que a gente incrementa, né, o starter kit.  
**Luiz Morais:** Eu  
**Henrique Luiz Sousa:** Se falta isso e e a gente acha bem interessante, eh,  
**Luiz Morais:** já tava pensando em isso.  
**Henrique Luiz Sousa:** a gente pode agregar lá.  
**Luiz Morais:** Agregar lá.  
**Henrique Luiz Sousa:** Uhum. Boa.  
**Gustavo Akira Uekita:** Так.  
**Henrique Luiz Sousa:** Eh, eu instalei o starter kit e acabei não fazendo backup do meu Cloud MD.  
**Luiz Morais:** Boa.  
**Henrique Luiz Sousa:** Depois que o Evandro falou, mandou um comando lá de backup, não sei se você tava fazendo o passo a passo lá. Aí eu na sexta-feira, só para dar contexto, teve uma teve uma agenda a com pessoa de cada time e essas essa pessoa vai ser a responsável ali por disseminar pros times o conhecimento.  
   
 

### 00:14:05

   
**Luiz Morais:** Eu  
**Henrique Luiz Sousa:** Aí foi o Luiz, foi lá junto comigo e e aí nessa agenda a gente começou a fazer o setup, né? E aí você você tava fazendo o setup também, Luiz, ou não?  
**Luiz Morais:** fiz, rodou tudo aqui no meu para ser sincero.  
**Henrique Luiz Sousa:** Você tinha feito o backup do seu Cloud MD ou não? Já não perdeu também  
**Luiz Morais:** Não, mas o meu não tem muita coisa aqui,  
**Henrique Luiz Sousa:** não.  
**Luiz Morais:** então eu restalo rapidinho.  
**Henrique Luiz Sousa:** Ah,  
**Luiz Morais:** Não tem muita coisa dependente aqui,  
**Henrique Luiz Sousa:** boa.  
**Luiz Morais:** não. Tudo que tem base conhecimento, tudo tá extra fora externalizado. Então não tem problema se tem problema no  
**Henrique Luiz Sousa:** Uhum. Ah, então é mais, foi mais tranquilo,  
**Luiz Morais:** cloud.  
**Henrique Luiz Sousa:** então. Mas acho que vale sempre quem for quem tiver usar bastante o Cloud MDA e for fazer starter kit, tem que fazer o backup, né,  
**Luiz Morais:** Eh  
**Henrique Luiz Sousa:** para não perder e e acrescentar depois de novo. Ah,  
**Luiz Morais:** Вот.  
**Henrique Luiz Sousa:** beleza. Desculpa, eu causei na dele aí, gente. Vamos voltar.  
   
 

### 00:15:04

   
**Gustavo Akira Uekita:** Boas, tranquilo. Eh, da minha parte eu tô fazendo a o estou esperando o review, né, da parte do metadatados dos provedores. Já tá em events. Tem, já passou o PR em Event Sta, já testei em Staging, já ten o PR em Trust e já tem o PR em event. Tem que passar evento, depois a parte do PR Trust, mas nada muito fora do que a gente já tem de padrão em trust, né? adicionar os metadados do provedor no evento para que o time de Riskols consiga fazer o fazer o consumo desses metadados e mandar pro CRI. Então não tem nenhum impedimento. Ã e da parte de componente de residência, eh, o Luís e o Thigo fizeram alguns comentários em cima dos dos spikes que eu fiz. Eu já fiz as mudanças aí, se tiver tudo OK, eu já vou começar a fazer o plano de ação em cima disso pra gente começar já desenvolver a parte deste componente.  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** Ô, ah, e hoje de manhã eu te separei para fazer revisão de spy e de coderv,  
**Luiz Morais:** No.  
**Gustavo Akira Uekita:** né? Ah, hoje de manhã passou um dos perros do Auré, que era de workers, né?  
   
 

### 00:16:35

   
**Gustavo Akira Uekita:** Separar os podios de workers, separar os pods de sceder, né? Do de document.  
**Henrique Luiz Sousa:** Вот  
**Gustavo Akira Uekita:** Deu certo, tá tudo tranquilo, a gente já subiu pra produção e tá agora o aberto PR de SQS. Também eu vi os PRS do Luiz.  
**Luiz Morais:** Muitos PR, né? Até esqueci de falar também que PR do Auré.  
**Gustavo Akira Uekita:** É muito pé,  
**Luiz Morais:** É muito muito muito o o agente  
**Gustavo Akira Uekita:** Ricardo. É muito pé.  
**Luiz Morais:** aqui que eu criei tá até me ajudando bastante que ele já ajuda. Eu passo o ID do PR, ele já traz os comentários. Eu só julgo se ele alucinou ou não.  
**Henrique Luiz Sousa:** E e como que tá o nível de de pedido de de correção, de de encontrar problema quando vocês estão fazendo as PRs?  
**Gustavo Akira Uekita:** Ah, depende, depende. Tipo assim, se você for analisar, por exemplo, o Aurélio, os botes do Aurélio, o que que eles falam? Eles trazem alguns problemas, fecha, eles trazem muitos problemas, né, problemas, entre aspas, né, eles trazem muitos fixes pequenos.  
   
 

### 00:17:44

   
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** Normalmente 30% centro ali faz  
**Gustavo Akira Uekita:** Sim, 30% faz sentido.  
**Luiz Morais:** sentido.  
**Gustavo Akira Uekita:** Os bugs críticos realmente fazem sentido na maioria das vezes,  
**Henrique Luiz Sousa:** Угуm.  
**Gustavo Akira Uekita:** mas quando você vai ir pro low, o mais low,  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** não faz tanto sentido assim, não.  
**Luiz Morais:** mas é porque no caso dele é totalmente automático,  
**Henrique Luiz Sousa:** Угу.  
**Luiz Morais:** então a rotina roda o agente e aí o agente já posta lá.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Eh, aqui esse agente que eu falei aqui, eu automatizo só a leitura, revisão, pesquisa, confronto e tudo. Depois eu faço uma última revisão e aí supervisiono antes de mandar. Eu já instrumo essas over engenhari, essas coisas. Então, por enquanto tá mais assertivo quando a gente faz uma última supervisão.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** Mas tá melhorando cada dia,  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** cara.  
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** é que  
**Henrique Luiz Sousa:** mas por exemplo, eh, a revisão que a gente tá precisando executar dentro do time mesmo, como que que tá sendo assim a a assertividade da do que tá entregando, entendeu?  
   
 

### 00:18:46

   
**Henrique Luiz Sousa:** Tipo, ah, o Luiz abriu uma PR agora em geral, eh, aqu a Kira você tem encontrado issos e vice-versa, tá?  
**Luiz Morais:** defect rate dos PR,  
**Henrique Luiz Sousa:** Aqui abriu uma uma eh vocês tm que vocês têm encontrado pontos de  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** evolução, pontos de melhoria,  
**Gustavo Akira Uekita:** Eh Assim,  
**Henrique Luiz Sousa:** entendeu?  
**Gustavo Akira Uekita:** tem vezes que encontro, sim, tem alguns,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** tem alguns pontos de melhoria, mas ou são coisas que a gente já falou que é um padrão pra gente, né,  
**Henrique Luiz Sousa:** Ah.  
**Gustavo Akira Uekita:** que a gente aceita como débito técnico, ou são coisas que,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** por exemplo, não tá tão bem especificada na tarefa. Tem alguma coisa meio nebulosa ainda,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** principalmente com migração,  
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** né? Tinha coisa nebulosa  
**Luiz Morais:** Eu acho que o Henrique quer saber se a taxa de  
**Henrique Luiz Sousa:** Entendi. Tá.  
**Luiz Morais:** problemas de erros aumentou depois que a gente tá automatizando mais,  
**Gustavo Akira Uekita:** ainda.  
**Luiz Morais:** delegando mais a implementação pro pro Z,  
   
 

### 00:19:40

   
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** pro Cloud, né? Não,  
**Henrique Luiz Sousa:** eh,  
**Luiz Morais:** não aumentou não.  
**Henrique Luiz Sousa:** na verdade eu queria saber se reduziu e,  
**Luiz Morais:** Tá igual a sempre.  
**Henrique Luiz Sousa:** eh,  
**Luiz Morais:** Tá a mesma coisa, né?  
**Henrique Luiz Sousa:** eu queria saber se reduziu e se é então,  
**Luiz Morais:** Aquele eu acho que tá a mesma coisa.  
**Gustavo Akira Uekita:** Sim.  
**Henrique Luiz Sousa:** mas a ideia é mais saber se reduziu e se de repente a gente pode rever alguma forma,  
**Gustavo Akira Uekita:** Uhum. Eh,  
**Henrique Luiz Sousa:** entendeu?  
**Gustavo Akira Uekita:** por enquanto tá a mesma coisa para mim. Eh, tem a mesma tem os mesmos problemas, entre aspas, né,  
**Luiz Morais:** Ej,  
**Gustavo Akira Uekita:** de que se a gente sempre teve.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** H, a gente pode revisar sim alguns processos, porque a IA não tá tão produtiva se a gente for pensar de em questão de abrir  
**Henrique Luiz Sousa:** Угуm.  
**Gustavo Akira Uekita:** BR,  
**Luiz Morais:** se ela decela sozinha, ela não fica tão produtiva.  
**Gustavo Akira Uekita:** porque não assim aí a  
**Luiz Morais:** Aí a mais supervisionada, eu acho que ela tá bem mais produtiva.  
   
 

### 00:20:20

   
**Gustavo Akira Uekita:** supervisional tá bem mais produtiva. É, a única questão é que ã como a gente tá com muitos perres abertos, a gente cria um gargola muito grande. Sendo bem sincero,  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** eu tô eu tô separando uma hora do dia para fazer fazer review e mesmo assim às vezes deixa PR ainda tá aberto.  
**Henrique Luiz Sousa:** Uhum. É, é, esse, esse é o, acho que hoje é o nosso tradeoff, né? eh velocidade versus conseguir ainda garantir a qualidade do que a gente tá entregando. Então vai, a gente olhando assim, a gente vai ter um limite ali, um ponto que bate ali com a velocidade de entrega e qualidade, né?  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** Eu quero ver como qual o novo jeito que a gente tá fazendo os os spikes, se vai melhorar a assertividade de de primeiro.  
**Luiz Morais:** Boa. Eu tôcando um ponto que eu tava aguardando aqui, eh, pra gente, o que é que vocês acham da gente, eh, versiones spikes, por exemplo, esse, esse MD do Akira, você colocou aí, a gente tem um lugarzinho para ver eh plano de migração, migration plan que eu fiz, ainda que a gente não chega a um specd, que é algo que a gente vaiar mais coisas, mas pelo menos esses essas esses MDS que vão servir para contexto de podia criar um AI context dentro do nosso projeto.  
   
 

### 00:21:47

   
**Luiz Morais:** Eu acho que já tem o esse starter kit já criou AI contas, não sei se a gente cria junto ou separado pra gente persistir essa versionar essa esses arquivos aí porque eu tenho usado eles manualmente aqui tem sido muito úteis, mas cada sessão a gente tem que carregar e como consome mais tokens é um processo ainda manual. Se a gente persistir de uma forma bem organizada, eu acredito que melhora ainda mais a performance da IA, até mesmo nas revisões, porque quando ela for revisar, ela considera isso.  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** Que que vocês  
**Gustavo Akira Uekita:** Eu não acho ruim a gente vai chamar os spikes.  
**Luiz Morais:** acham?  
**Gustavo Akira Uekita:** A gente só tem que tomar cuidado pra gente não colocar draft lá, né? Mas os spikes em si,  
**Luiz Morais:** É só o último,  
**Gustavo Akira Uekita:** eu acho,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** eu acho interessante sim da gente colocar para contexto de A e a vai conseguir fazer revisões mais assertivas de acordo com a ideia principal, né? Quando ela precisa rever. Ã, eu acho que com o Cloud Man, tá, isso fica bem mais fácil também. Eu já fiz o load de várias coisas aqui, vários projetos aqui dentro de do cloud.  
**Luiz Morais:** Eita\!  
   
 

### 00:22:54

   
**Gustavo Akira Uekita:** Ficou bem  
**Luiz Morais:** Agora, se eu se eu colocar muita coisa grande assim,  
**Gustavo Akira Uekita:** interessante.  
**Luiz Morais:** ele fica inchado, porque isso aí teria já uma base de conhecimento, a gente poder ter uma base de conhecimento, como a gente não tem ainda, aí a gente vere um base conhecimento  
**Gustavo Akira Uekita:** Ah, não. Sim, sim. Eu só dei load de do do cloud.  
**Luiz Morais:** nada,  
**Gustavo Akira Uekita:** MD dos outros.  
**Luiz Morais:** porque o cloud men ele ele ele acessa muito, então se tiver muita coisa, ele vai começar a aumentar a latência, começar a ficar confuso na hora de processar as sessões. Tem que ser uma uma é mais decisões, tipo assim, um bug que ele gastou lá 10 etapas quando deveria ser uma, aí ele persiste porque aí outra vez que acontecer ele entrar naquele loop lá, ele consulta, mas não muita coisa,  
**Gustavo Akira Uekita:** Isso.  
**Luiz Morais:** não com base de conhecimento, mas como como memória só  
**Gustavo Akira Uekita:** Ah, não. Base de conhecimento. A gente tem rag, obsidian, se precisar também.  
**Luiz Morais:** isso aí por enquanto, nesse caso aí seria uma ideal ou version doc/ spikes barra alguma coisa ou então base conhecimento,  
**Gustavo Akira Uekita:** Sim.  
   
 

### 00:23:45

   
**Luiz Morais:** como a gente não tem ainda Fase conhecimento compartilhada que a gente pode pensar no futuro, mas é algo que tem que ter cuidado porque pode ser custoso e também vale é um negócio não é tão tranquilo. Basta  
**Gustavo Akira Uekita:** Eh, você tem que pensar em grafos,  
**Luiz Morais:** conhecimento.  
**Gustavo Akira Uekita:** você tem que pensar em como você vai fazer as metadatados de cada de cada  
**Luiz Morais:** E eu mesmo já tô tendo dificuldade para manter ela atualizada aqui,  
**Gustavo Akira Uekita:** ponto.  
**Luiz Morais:** porque eu já trabalhei em três projetos. Aí quando eu entro num projeto novo, é mais fácil pedir a ele para fazer um resumo do projeto, deixar um MDzinho aqui, entendeu? Então tem um custo para manter base conhecimento.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Se a gente ficar enchando ela não vai servir, vai piorar, vai aumentar latência. Mas é uma coisa que pode ser muito útil, mas tem exige uma engenharia, um esforço maior. A princípio pra gente melhorar a performance de revisão, essas coisas que a gente já tá tendo dificuldade nessidade agora. Acho que o MD simples do projeto ali para ele conhecer tudo do projeto, a lista de tescas, o que é no scope que é fora de scope,  
**Gustavo Akira Uekita:** Spikes de  
   
 

### 00:24:39

   
**Luiz Morais:** é o do Spike, ele já ele vai conhecer o projeto inteiro,  
**Gustavo Akira Uekita:** gente.  
**Luiz Morais:** né? É uma forma dele receber contexto do projeto inteiro já par, né?  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** E a gente pode no cloud colocar uma refer, na verdade ele já vai colocar automaticamente que ele já tá trabalhando com aquele projeto. Então quando carregar a sessão, você não quando carregar a sessão,  
**Gustavo Akira Uekita:** Mana  
**Luiz Morais:** ele já vai saber no cloud memb o contexto do projeto é esse arquivo aqui. Então ele já vai ler automaticamente sem você nemar quando ele precisar, né? E assim o Cloud mesmo, ele já leva isso pra próxima sessão.  
**Gustavo Akira Uekita:** S.  
**Luiz Morais:** Se você mandar, ele carrega lá quando precisar aquele MD para não encher o token também trazer aquesses problema de attention de lation, mais injetta de fazer, já tá até feito. Se você já fez e já vai funcionar muito bem agora, né?  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Aí o próximo passo disso seria uma base de conhecimento em nuvem, talvez a gente criar o e depois a gente  
**Gustavo Akira Uekita:** Criar um database mesmo, né? Se a gente usa,  
**Luiz Morais:** teria naquele naquela carro que a gente vai fazer, tem tanta coisa que a gente poderia fazer,  
   
 

### 00:25:46

   
**Gustavo Akira Uekita:** pô, a gente podia fazer um sistema de ha  
**Luiz Morais:** a gente poderia criar um host, é um harness mais automatizado, onde no tivesse um host,  
**Gustavo Akira Uekita:** mesmo.  
**Luiz Morais:** um pod com o reg, o pod rodasse também o cloud lá dentro, tu podias colocar umas rotinas para bater no cloud lá, chamar umas esqu por exemplo, fazer algumas coisas automáticas, né? Poderia ter um pod com harness,  
**Gustavo Akira Uekita:** Fazer um processo de injeção. A gente podia fazer uma ingestão, por exemplo, a gente podia fazer uma injeção,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** né? a gente fazer um já pronto pra gente consumir todos os nossos nossos projetos porque a gente achar revant  
**Luiz Morais:** É. É, agora essa questão de de ingerir conhecimento, eu acho que a gente precisa aprender um pouco mais. No meu caso mesmo aqui, eh, tipo, não foi aquela coisa que instalou e já tá funcionando em tudo,  
**Gustavo Akira Uekita:** Não.  
**Luiz Morais:** parece que precisa de de um pouco mais. Eh, mas já essas coisas que já tá funcionando, como rodar o cloud, algumas rotinas, essa questão do e defini, mas realmente faz sentido a gente conversar sobre uma base de conhecimento compartilhada  
   
 

### 00:26:58

   
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** também.  
**Gustavo Akira Uekita:** mas isso a gente pode pensar em outro momento.  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** Agora a gente a Agora sim.  
**Luiz Morais:** é melhor até depois de mais alguns aprendizados.  
**Gustavo Akira Uekita:** Primeiro a gente mantém esses spikes em docs, né, quando a gente terminar os reviews deles. Ã, quando quando você fizer o review do último documento lá, você me manda, você coloca lá, aí eu já aí já qualquer coisa eu abro um PR para adicionar esse spike dentro de  
**Luiz Morais:** Pronto,  
**Gustavo Akira Uekita:** Trust.  
**Luiz Morais:** eu já fiz aquele do das telas, né? Tá faltando agora que mesmo?  
**Gustavo Akira Uekita:** Ah, não.  
**Luiz Morais:** Faltando Ah,  
**Gustavo Akira Uekita:** É que eu fiz uma modificação lá das telas. Você já viu?  
**Luiz Morais:** beleza. Fazer de novo.  
**Gustavo Akira Uekita:** A eu mandei ao V3,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** eu acho V4.  
**Luiz Morais:** Mas ele tá bem friendly, cara. Ficou muito bom, viu?  
**Gustavo Akira Uekita:** Ah, eu eu pensei,  
**Luiz Morais:** Enxuto também.  
**Gustavo Akira Uekita:** eu eu pensei,  
**Luiz Morais:** Tem que ser enxuto para ser friend também.  
   
 

### 00:27:49

   
**Gustavo Akira Uekita:** eu vou ter que fazer tem que ser enxuto porque senão aí alucina que é uma  
**Luiz Morais:** Ш.  
**Gustavo Akira Uekita:** beleza. Eu eu pensei no jeito mais fácil possível pra gente usar I. Eu falei assim, ó, a gente vai usar IA, vai ter que usar IA porque senão também o prazo tá apertadíssimo e conhar é mais é mais eficiente. Então eu falei: "Ah, vou deixar o mais eficiente possível do jeito que eu conheço para para não ter problema".  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** E se você pensar em um jeito mais rápido,  
**Luiz Morais:** eu mudei.  
**Gustavo Akira Uekita:** melhor também,  
**Luiz Morais:** Não, por enquanto aquele tá ótimo.  
**Gustavo Akira Uekita:** a gente tá todos ouvidos.  
**Luiz Morais:** O jeito mais rápido. Tô, eu ia até falar aqui algo que depois a gente pode tentar experimentar, mas eu mudei aquele harness paper clip que eu tava testando bem rápido aqui.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** O parênteses e não tava entregando muito bem, cara. parece que eh tem alguns, não sei se é bug, eu tava, ele não tava, ele tentava fazer PR em outro projeto lá e ignorava o repor do projeto e também eu colocava algumas regras e ele ignorava totalmente.  
   
 

### 00:28:52

   
**Luiz Morais:** Parece que ele tem algumas instruções já da da configuração deles que vem da instalação e eu até reci tudo,  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** não funcionou.  
**Gustavo Akira Uekita:** Boa semana  
**Luiz Morais:** E valeu,  
**Guilherme Malinski:** Valeu,  
**Luiz Morais:** Gu,  
**Guilherme Malinski:** galera.  
**Gustavo Akira Uekita:** aqui.  
**Luiz Morais:** valeu. E agora eu criei um hardness bem tranquilo, cara, com open code mesmo, na nuvem PS. Eu criei quatro agentes,  
**Gustavo Akira Uekita:** Justo.  
**Luiz Morais:** um orquestrador miservão. É, eu coloquei aquele agente pattern, o plan,  
**Gustavo Akira Uekita:** Qual? Ah,  
**Luiz Morais:** o executo e o critic.  
**Gustavo Akira Uekita:** o  
**Luiz Morais:** E cara, o critic é danadinho,  
**Gustavo Akira Uekita:** justo.  
**Luiz Morais:** mano. Ele tou ele vai fazer o plan, aí joga pro critic, aí fica entre o plan,  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** entre o plen e o crític, até o crític aprovar. Aí eu clico e falado reprovado porque falta não sei o quê, não sei o quê. Aí vai, ele vai lá e vem de novo sozinho. Tudo isso sozinho.  
   
 

### 00:29:37

   
**Luiz Morais:** Aí depois que aprova, aí joga pro oquestrador, joga pro executor. Aí o executor vai lá, faz abre o PR, tudo.  
**Gustavo Akira Uekita:** Mhm.  
**Luiz Morais:** Aí quando termina não PR não, ele manda pro Crit dizer o que ele fez. Aí o Crit fala: "Reprovado, não tem evidência esse teste, só fez o teste de unitário, faltou o teste de integração. É danadil." Aí volta lá pro o orquestrador pega o a saída  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** do critic aí joga, manda um prompo, executo, fala: "Ó, ajuste esses critérios aí que esses pontos que o Critic apontou e tal". Aí o executor vai lá, faz ajusta igual um PR. É muito bacana,  
**Gustavo Akira Uekita:** Sim, cara,  
**Luiz Morais:** cara.  
**Gustavo Akira Uekita:** eu tô eu tô fazendo eh desenvolvimento baseado em só em a, né, na parte lá do meu cloud code padrão. Eu tô rodando, eu deixo o meu computador pessoal ligado sempre,  
**Luiz Morais:** Угуm.  
**Gustavo Akira Uekita:** então ele tá rodando algumas rotinas para ele e zerando isso. O que que acontece? Eu, o processo é o seguinte, eu ele gera uma spike, né?  
   
 

### 00:30:38

   
**Gustavo Akira Uekita:** Gera alguns alguma coisa para eu olhar, né? Eu odio, reviso, né? Coloco tudo certinho para ele, né? Porque também ele não, ele não vai tirar da cabeça dele alguma feature, né? Não é essa tarefa daí, ó.  
**Luiz Morais:** É ele sozinho demais também. Planejar no autopilot não funciona.  
**Gustavo Akira Uekita:** Não funciona.  
**Luiz Morais:** Ele funciona executar no  
**Gustavo Akira Uekita:** Aí eu deixo ele executando no autopilot.  
**Luiz Morais:** autopilot.  
**Gustavo Akira Uekita:** Eu criei um time de agentes, né? Eu crieio, criei um lead, um engineer lead, eu criei um PM para verificar a feature no final eu criei também um K e um e um engineer software,  
**Luiz Morais:** Угу.  
**Gustavo Akira Uekita:** né? Um senor Software engineer sner engineer. Aí o que que acontece? Eu deixo eles se executando, né? Enquanto eu e o outro a gente tá discutindo as features e quando eles terminam, eles abrem o PR, eles já o o eu tenho um outro agente que é executado a cada não sei quantas horas, eu não lembro mais,  
   
 

### 00:31:32

   
**Luiz Morais:** Угуm.  
**Gustavo Akira Uekita:** eu acho que eu falei aqui para ele executar cada 8 horas para ele verificar o os PRs abertos, criar issos baseado nesses PRs. Aí eu vou ler as issues que ele criou lá no GitHub. lendo as issues aí eu vou aí eu vou lá escrevo se vai ser executado ou não  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** e mando o cara  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** executar.  
**Luiz Morais:** Eu também uso assim ass. Tu tu já tá usando o project é mais que ele tem um board.  
**Gustavo Akira Uekita:** Ah, sim.  
**Luiz Morais:** O meu que é o board de in progress é backlog read in progress block  
**Gustavo Akira Uekita:** Eu eu tô pensando em colocar isso na  
**Luiz Morais:** in review e don. Aí eu  
**Gustavo Akira Uekita:** twet. Eu eu tio não,  
**Luiz Morais:** eu a trelo agora no gitub é bem  
**Gustavo Akira Uekita:** Trelo. Aham. Colocar um MCP com tro  
**Luiz Morais:** é mesma coisa do Trelo praticamente. E é bom que já integra o PR a ISO. A iso já fica entregado PR em project lá no no repositório.  
**Gustavo Akira Uekita:** justo.  
   
 

### 00:32:33

   
**Luiz Morais:** Aí tem aquelas abas, né? por request actions. Tem um lugar que tem projects. Quando a gente cria em project, aí ele pede a os boards, as colunas que a gente quer. Aí eu coloquei essas colunas aí. E aí, como eu faço? Eu criei uma skill issuei create, onde eu passo o contexto e aí o o plan,  
**Gustavo Akira Uekita:** Угу.  
**Luiz Morais:** o executor vai planejando o contexto da criação da ISU. E fazendo essa questão de crítica. Aí quando termina, ele coloca lá o que ele fez para eu aprovar. Posso pedir ajuste ou aprovar. Quando eu aprova, aí ele vai lá e cria em read. Não, na verdade ele pergunta se eu já quero mandar pro read ou pro backlog.  
**Gustavo Akira Uekita:** Угу.  
**Luiz Morais:** Aí se eu quiser ver depois eu jogo no backlog. Se não jogo no read. E aí tem a rotina que chama a cada um minuto ela vê se tá rodando automaticamente. Essa aí eu fiz na máquina só com open code, os open codex. E aí ele verifica, cada um minuto ele olha, já tem open code rodando esse processo? Se tem, esquece, para encerra.  
   
 

### 00:33:36

   
**Luiz Morais:** Se não, ele vai lá e começa. Aí quando ele começa, ele chama uma uma skill, ele roda o open code e já chama skill issue to do e passa lá a quantidade um. Dizer que pegue um, posso colocar mais do que um, mas é um dizer que pegue uma tesque que tá em read. Aí ela lá pega uma tes que tá em W, planeja, aí conversa entre os agentes e tudo. Aí gera o PR. Quando gera o PR, ele tá programado para jogar em em review. Aí eu vou lá e reviso o que eles fez.  
**Gustavo Akira Uekita:** Так.  
**Luiz Morais:** Lá em review ele já coloca o link dos PR e tudo. Então olho direitinho relatório que ele fez, clico no PR e olho lá. Se tiver eu aprovo o PR o ou os PR, que exam de fonte, um de back. E aí vou lá e ter o mesmo rasto de review para don. Eh, e aí agora eu tô ajustando a questão de bloqueios, né? Porque ele tá bloqueando para tudo onde para. Eu tô criando para ele jogar numa para ele persistir o estado onde ele bloqueou, ele jogar o card em blocket. E aí quando eu vejo que tem o Carlin block, ele jogar o estado lá também, eu olhar se às vezes é questão de permissão, ele não conseguiu ler alguma coisa do GitHub, precisa ajustar todas essas coisas, né?  
   
 

### 00:34:48

   
**Luiz Morais:** Aí eu lá ajustar e eu vou vou fazer essa parte ainda de quando eu responder,  
**Gustavo Akira Uekita:** S  
**Luiz Morais:** tá pronto, não sei o quê, ele pegar e continuar. E uma coisa que eu tô fazendo legal, cara, é que algumas coisas são feitas por scripts dash ao invés do deles. Por exemplo, essa questão de ver se tem eh essa questão de ver se tem algo em blocket, por exemplo, essa parte ainda, como como eu falei,  
**Gustavo Akira Uekita:** Угуm.  
**Luiz Morais:** ainda vou fazer de blocket. Eu vou fazer para o próprio skript já checar se tem blocked ou não para dizer se ele tem que pegar uma skill em block ou se tem que pegar um skill em read. A de read ele já lê automaticamente, mas já tem scripts best que já faz, por exemplo, e atualiza o o ambiente, verifica se tá clonado o projeto, verifica se o projeto tá atualizado, se tem que fazer pull na branch, tudo isso porque consome tokens e requests premiums. Tudo que é rotineiro,  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** eu já tô criando o próprio script com o próprio agent que eu criei outro agent chamado Harness Engineer Engineer.  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** E todas essas coisas repetitivas eu já jogo, porque aí consume menos cota de de Iar,  
   
 

### 00:35:54

   
**Gustavo Akira Uekita:** Ó,  
**Luiz Morais:** cota e token,  
**Gustavo Akira Uekita:** cara,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** cota é um negócio que eu  
**Luiz Morais:** Caso eu uso pelo copilot, eu tenho duas assinaturas pelo copilot,  
**Gustavo Akira Uekita:** quiser.  
**Luiz Morais:** pelo GPT Plus. E aí o GPT Plus não tem cotas assim, mas quando eu uso muito ele ele bota para eu esperar.  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** Aí também é bom evitar.  
**Gustavo Akira Uekita:** que já viu, né? Tipo, se a gente deixa muito tempo, né?  
**Luiz Morais:** É, mas eu vou eu vou programar também, como eu tinha feito no paper clip, que é um fall deep si, só que o deepic não é lentinho,  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** não compara o Codex.  
**Gustavo Akira Uekita:** Nossa senhora.  
**Luiz Morais:** O Codex ele tá bem próximo do Cloud,  
**Gustavo Akira Uekita:** O depis não,  
**Luiz Morais:** velho.  
**Gustavo Akira Uekita:** o Codex. Codex tá bem próximo. A, o Codex é mais,  
**Luiz Morais:** É bonzinho demais.  
**Gustavo Akira Uekita:** eu chamo que o Codex é mais maluco, né? Tipo, ele você vê que ele não perde tanta permissão quanto o Cloud.  
   
 

### 00:36:46

   
**Luiz Morais:** Não, ele é  
**Gustavo Akira Uekita:** E e se você deixar o o Codex livre,  
**Luiz Morais:** bonzinho.  
**Gustavo Akira Uekita:** ele vai ele faz o que ele  
**Luiz Morais:** E é,  
**Gustavo Akira Uekita:** quiser.  
**Luiz Morais:** eu acho que eles aprenderam com a versão 4 5 do GPT. A versão 4 GPT tudo ele perguntava e ele tentava dizer:  
**Gustavo Akira Uekita:** Sei tem  
**Luiz Morais:** "Você pode fazer isso com comando X?" Eu ficava com a raiva de falava várias vezes, você que tem que executar.  
**Gustavo Akira Uekita:** que fazer. Não sou  
**Luiz Morais:** Aí o cinco, ele faz muito isso,  
**Gustavo Akira Uekita:** eu.  
**Luiz Morais:** mas ele ele já executava, mas ele perguntava muita coisa. Se você quiser, eu faço isso.  
**Gustavo Akira Uekita:** Aí você fica você fazer.  
**Luiz Morais:** Eu já falei para você fazer tudo,  
**Gustavo Akira Uekita:** Eu escrevi literalmente  
**Luiz Morais:** eu já deixei tudo ela.  
**Gustavo Akira Uekita:** faça.  
**Luiz Morais:** O código já não pergunta mais, né? Falei, eu fiz isso e aí prov depender do da permissão lá.  
**Gustavo Akira Uekita:** Ele só ele só faz assim, ó. Toma.  
**Luiz Morais:** A diferença é que ele ainda é um pouco mais lento do que o Cláudio,  
   
 

### 00:37:27

   
**Gustavo Akira Uekita:** Não, não. Sem ele é mais.  
**Luiz Morais:** mas eu acho que e assim para contexto muito grande ele ainda não é como Cláudo, mas contexto médio assim, mas médio, ele ele é bem tranquilinho para ele ficar trabalhando, trabalhando sem parar ali, ele é bom  
**Gustavo Akira Uekita:** Cara,  
**Luiz Morais:** demais.  
**Gustavo Akira Uekita:** eu eu fui testar a velocidade do COD e do Codex em projetos pequenos, né, cara? É a mesma coisa. Quase. É quase a mesma coisa.  
**Luiz Morais:** Pequena é a mesma coisa.  
**Gustavo Akira Uekita:** Eh, tem uma diferença de,  
**Luiz Morais:** É.  
**Gustavo Akira Uekita:** sei lá, demorou, eu acho que um minuto a mais, 2 minutos a mais. Não foi muita coisa não.  
**Luiz Morais:** É pequena a mesma  
**Gustavo Akira Uekita:** Eh, grande,  
**Luiz Morais:** coisa.  
**Gustavo Akira Uekita:** eu tô vendo ainda porque eu tô eu meio que tô fazendo eles fazerem um projeto grande agora. Eh, eles se perdem um pouco, tipo assim, se você eles se perdem um pouco às vezes por causa que eh eles  
**Luiz Morais:** É.  
**Gustavo Akira Uekita:** tiram alguns eles meio que quando eles quebram a janela de contexto, né, eles meio que pegam aquele artigo, né, que vai, eu esqueci o nome, compactado, compact.  
   
 

### 00:38:33

   
**Gustavo Akira Uekita:** Eles pegam o compactado, né, do da conversa, entre aspas,  
**Luiz Morais:** Ali é o system prompt,  
**Gustavo Akira Uekita:** aí ele fica meio ruim.  
**Luiz Morais:** ele compacta o system prompt dele,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** a janela de contexto e o system prompt.  
**Gustavo Akira Uekita:** Aí às vezes fica ruim, mas só por causa que é  
**Luiz Morais:** É por causa do lost de midle.  
**Gustavo Akira Uekita:** tipo E o  
**Luiz Morais:** Todos os modelos tem a tendência de priorizar o início e o fim. E o meio ele não vai considerando importante. Aí ele perde muita informação do meio. Se você passou informações relevantes.  
**Gustavo Akira Uekita:** final  
**Luiz Morais:** É aí que as estratégias de contexto engenheiro, externalização de contexto eh já não faz, por exemplo, como você fez o spike ali, fez instituto e fez com muitas referências. Primeiramente, vai ser difícil dele fazer um um overflow no contexto wi. Segundo, ainda que aconteça, você tem várias referências, então ele recupera as referências. Eh,  
**Gustavo Akira Uekita:** assim.  
**Luiz Morais:** como você coloca mais informação no início de forma insulta, ele vai pegar aquela informação que tá lá no início e vai recuperar de uma forma mais rápida. Então,  
   
 

### 00:39:31

   
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** as estratégias de contexto engir muito bom,  
**Gustavo Akira Uekita:** isso realmente eu tô eu tô usando o Eu fui testar  
**Luiz Morais:** cara.  
**Gustavo Akira Uekita:** o Opus esses dias, cara.  
**Luiz Morais:** Pô, tá consumindo uns toques também,  
**Gustavo Akira Uekita:** Ele já vem com Nossa Senhora,  
**Luiz Morais:** mano.  
**Gustavo Akira Uekita:** bicho. Eh,  
**Luiz Morais:** Bota  
**Gustavo Akira Uekita:** e eu eu usei por 3 minutos.  
**Luiz Morais:** son  
**Gustavo Akira Uekita:** Ele gastou 30% da minha da da minha cota semanal. Falei, né? Sai fora. Vou usar por nada. A qualidade aumentou pouco,  
**Luiz Morais:** modo. Eu não vi não muita coisa.  
**Gustavo Akira Uekita:** pouquíssimo.  
**Luiz Morais:** Eu não sei se é porque eu uso pouco, eu não posso nem falar,  
**Gustavo Akira Uekita:** E é tipo assim, a qualidade subiu de um deve senior para um snior  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** meio. Sior meio assim, sabe? aqueles aqueles c que você fala assim: "Ah, tá subindo, mas ainda vai demorar um pouco".  
   
 

### 00:40:24

   
**Gustavo Akira Uekita:** É, literalmente foi essa diferença.  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** Eu falei, "Não é não justifica o  
**Luiz Morais:** Se eu não me engano,  
**Gustavo Akira Uekita:** preço."  
**Luiz Morais:** eu vi no chatzinho do copilot que o Ops tava comendo 10. Cota aqui não tá aparecendo mais.  
**Gustavo Akira Uekita:** 10x é 10x.  
**Luiz Morais:** Não sei se eles mudaram já, mas uma vez eu  
**Gustavo Akira Uekita:** Ah, o o son é bem melhor em custo benefício.  
**Luiz Morais:** vi.  
**Gustavo Akira Uekita:** Tá doido que eu fui ver, né? Deu 10x. Além deus 10x, eu tive que fazer um meio que eu falando assim, c\*\*\*\*\*\*, velho, 10x. Além disso, eu tive que desativar aquele modo,  
**Luiz Morais:** 300. Essas 30 coisas já acabou.  
**Gustavo Akira Uekita:** aquele modo.  
**Luiz Morais:** Essas 30 request já acabou.  
**Gustavo Akira Uekita:** Ah, já acabou. Mas é isso, Luiz. Cara, valeu pela conversa.  
**Luiz Morais:** Valeu,  
**Gustavo Akira Uekita:** Verifica o PR para pro request para não, além de verificar o PR mim, por favor, verifica o Spike, tá? manda lá no grupo se tiver mais algum ponto de melhoria no spit aí eu vou criar o plano de ação em cima disso. E criando o plano de ação, a gente já tem as tarefas, a gente já discute se o plano de ação ficou coerente. Plano de ação coerente, a gente já, eu já crio as tarefas, já mando o comandzinho no gall para criar as tarefas e já começa a puxar. Boa.  
**Luiz Morais:** Boa. Valeu.  
**Gustavo Akira Uekita:** Valeu. Até mais, cara.  
**Luiz Morais:** Valeu. Aquele até mais. Ciao. Ciao.  
   
 

### A transcrição foi encerrada após 00:42:01

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr