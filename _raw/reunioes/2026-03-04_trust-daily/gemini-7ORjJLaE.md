# ð Observações  

 4 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=Y3VnaDJzYTRnMnZ0OG8wZDBlNDVyYzluZTFfMjAyNjAzMDRUMTQwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.82jn4frswd0l) 

  

### Resumo

Gustavo Akira Uekita, Luiz Morais, Henrique Luiz Sousa e Rudolfo Borges Oliveira participaram da reunião onde Rudolfo Borges Oliveira informou a impossibilidade de comparecer ao evento presencial e compartilhou atualizações sobre as três frentes de trabalho. Gustavo Akira Uekita reportou que adicionou um campo de *biometric token* ao *dashboard* e continua verificando problemas de conversão, enquanto Luiz Morais sugeriu a criação de um painel de *endpoints* (similar ao do Serasa) e completou o relatório de teste de um PR para compatibilidade de provedores. Os participantes discutiram as condições contratuais e a dependência de motores para o *go-live* da Único, com Henrique Luiz Sousa confirmando que o *go-live* está condicionado à resolução dessas questões e solicitou a Gabriel uma estratégia de validação para a SDK Unificada. Henrique Luiz Sousa propôs focar no refinamento do documento do Orquestrador, concordando com Rudolfo Borges Oliveira em agendar para as 16h, e também discutiram a resolução de erros de câmera em *web views* pelo time de *Component* Biocore e ajustes de *flags* no Flagsmith.

### Detalhes

  - **Status da Conexão Inicial e Reinício de Equipamento**: No início da reunião, Luiz Morais mencionou que estava com a câmera preta e precisou reiniciar o equipamento porque a câmera havia travado. Gustavo Akira Uekita notou que Luiz Morais estava com a câmera preta e comentou que era um padrão em todas as reuniões ([00:00:00](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.v46xkjxdbb82)). Henrique Luiz Sousa e Gustavo Akira Uekita também compartilharam comentários sobre o tempo de atividade de seus computadores, com Henrique Luiz Sousa relatando 12 dias de \*uptime\* em seu Mac ([00:02:36](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.lyzbh8kciauv)).
  - **\*\*Atualização de Participação e Demandas de Projeto \*In-Person\*\*\***: Rudolfo Borges Oliveira informou que não poderia participar do evento presencial (\*in-person\*) devido às demandas atuais, mencionando que estão gerenciando a execução de dois projetos simultaneamente e tocando o ATP ([00:02:36](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.lyzbh8kciauv)). Eles também citaram que está em andamento a migração de uma base legada de \*consign\* e participantes de Lua, resultando em três frentes de trabalho ao mesmo tempo. Rudolfo Borges Oliveira planeja participar dos eventos presenciais em abril, maio e junho, e novamente em setembro ([00:03:39](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.xjwl1cyvyg92)).
  - **\*\*Atualizações sobre o \*Dashboard\* de Métricas e Análise de Conversão\*\***: Gustavo Akira Uekita iniciou a \*daily\* reportando que adicionou um campo de \*biometric token\* aos metadados de análise para igualar os dados criados em \*capture\* e \*análise\*. Eles também continuam verificando a questão dos números de conversão, pois os valores não mudaram mesmo após a atualização para a versão 5.1.19 do componente IT, e planejam enviar outro e-mail ao Serato cobrando a resolução ([00:04:41](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.aqssbwxkn94b)). Mais \*widgets\* foram adicionados ao \*dashboard\* de \*frontend\* de métricas, incluindo latência de novos \*endpoints\* da Único e comparação entre provedores de captura ([00:05:56](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.rbgwyxiiv4ua)).
  - **\*\*Discussão sobre Painel de \*Endpoints\* e Colocação em Produção\*\***: Luiz Morais sugeriu a criação de um painel de \*endpoints\* similar ao do Serasa, cobrindo \*error rate\*, \*throughput\* e latência ([00:05:56](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.rbgwyxiiv4ua)). Gustavo Akira Uekita explicou que isso tem algumas restrições, como o fato de nem todos os \*endpoints\* estarem em uso e questões contratuais, além da necessidade de motores para analisarem os metadados. Eles concordaram que a falta dessas condições impede a colocação em produção, mas a sugestão de Luiz Morais de usar \*regex\* para cobrir \*GET\* e \*POST\* foi considerada ([00:07:10](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.linoroyccuff)).
  - **Melhorias em Logística e Relatório de Teste de PR**: Luiz Morais informou que enviou um \*pull request\* (PR) testado para a compatibilidade de provedores, o qual está aguardando o \*merge\*. Aproveitaram para implementar uma melhoria na logística que ajudará a testar e acompanhar provedores, permitindo identificar qual provedor de captura e análise foi utilizado no log de biometria ([00:08:12](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.v7sj1jik9wyx)). Luiz Morais também completou o relatório de testes do PR, notando que a performance foi superior à observada no Casavas, com bons tempos de carregamento ([00:09:51](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.qbjyk9aqf404)).
  - **\*\*Resultados dos Testes de \*Liveness\* e Próximos Passos de Luiz Morais\*\***: Os testes de \*liveness\* em \*smartphones\* tiveram 100% de sucesso, tanto em cenários diurnos quanto noturnos, mas em \*notebooks\* houve alta incidência de falhas. Luiz Morais notou que a taxa de \*liveness\* é melhor que a do Serasa (versão beta 13), mas não é aceitável em \*notebooks\*, sugerindo a possibilidade de recomendar o uso de \*smartphone\* se a detecção for em \*notebook\* ([00:09:51](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.qbjyk9aqf404)). Enquanto aguardam a liberação da \*flag\* para teste, Luiz Morais revisará os \*spikes\* e buscará a próxima tarefa, após já ter concluído um \*spike\* ([00:11:21](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.4nxuubp8bs3t)).
  - **Status das Tarefas de Thiago e Transição de Cartões no JIRA**: Thiago concluiu o \*dashboard\* de observabilidade e está adaptando o \*frontend\* de biometria com um parâmetro para padronizar a experiência de texto ([00:11:21](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.4nxuubp8bs3t)). Henrique Luiz Sousa e Gustavo Akira Uekita discutiram a transição de cartões no JIRA, com Henrique Luiz Sousa planejando mover os formulários de \*me ajuda\* e \*trust\* para o \*board\* de \*Component\* e para o \*board\* apropriado ([00:13:10](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.7i8g8y3bxti4)).
  - **Discussão e Agendamento para Refinamento do Documento do Orquestrador**: Henrique Luiz Sousa precisará ficar ausente à tarde para resolver questões no consulado e ir para São Paulo, mas propôs que a equipe focasse no refinamento do documento do Orquestrador enviado por Luiz Morais. Luiz Morais e Gustavo Akira Uekita já haviam lido o \*spike\* do Orquestrador e concordaram que a versão está bem concisa e simplificada ([00:14:11](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.4ojlgfe7hrwy)). Rudolfo Borges Oliveira sugeriu marcar o refinamento logo após o almoço, e foi acordado que eles tentariam agendar para as 16h, com Rudolfo Borges Oliveira lendo o documento antes para ajustes finais. Luiz Morais se prontificou a criar as tarefas e o épico, se necessário, e atualizar caso haja alterações ([00:16:36](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.m1cfmpur8uzy)) ([00:18:21](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.rlmjgrhttjcu)).
  - **\*\*Condições para o \*Go-Live\* da Único\*\***: Gustavo Akira Uekita levantou a questão de que, mesmo após a conclusão dos testes, o \*go-live\* da Único precisará esperar a resolução de questões contratuais e de motores ([00:19:27](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.giniip5u9e1z)). Henrique Luiz Sousa confirmou que a data de 16 de março está sendo considerada, mas sem a resolução contratual eles não devem prosseguir, a menos que haja uma diretiva diferente. A ativação também depende dos motores coletando o resultado e disponibilizando nas políticas no Crio. Eles notaram que o chamado para a Transunion (responsável por 10 dias úteis de mudança) provavelmente alinha a liberação para a data de 16 de março ([00:20:14](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.rr1t82bfqjt8)).
  - **Estratégia de Validação da SDK Unificada e Tratamento de Erros**: Henrique Luiz Sousa solicitou a Gabriel uma estratégia para garantir que a SDK que inicia a captura é a mesma que a conclui, o que é crucial para obter métricas e evitar falhas na validação da SDK unificada ([00:21:27](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.uh87ehvcwcsr)). A meta, no futuro, é que em caso de erro, o processo possa fazer a transição para outro provedor (como do Serasa para Único), mas, por ora, a estratégia precisa garantir a aderência do provedor para os testes A/B ([00:22:51](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.vcq7t7sb1y1k)). A ideia de tratar por tipo de erro foi levantada, permitindo que certos erros de inicialização da SDK sejam tratados como única tentativa, sem trocar de provedor ([00:23:48](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.85h9mr40ngsu)).
  - **\*\*Resolução de Erros de Câmera e Tarefa de \*Component\* Biocore\*\***: Gustavo Akira Uekita informou que o Serasa encontrou uma solução para os erros de inicialização de câmera como vídeo nas \*web views\*. A solução é adicionar uma configuração adicional de \*webview\* ([00:23:48](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.85h9mr40ngsu)). Eles identificaram que essa mudança deve ser realizada pelo time de \*Component\* na Biocore, e Gustavo Akira Uekita se comprometeu a criar um cartão no \*board\* do \*Component\* com todos os detalhes da tarefa ([00:24:48](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.jjnj0l8rryjv)).
  - **\*\*Ajustes de \*Flags\* no Flagsmith\*\***: Rudolfo Borges Oliveira solicitou a Luiz Morais e Henrique Luiz Sousa apoio para ajustar algumas \*flags\* ([00:25:31](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.y9en2ku90ta0)). Eles compartilharam a tela para mudar a \*flag\* de \*capture provider\* de \`Transfer\` para \`Transfer data Prev\` para o ambiente de teste ([00:26:20](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.mzajb7uxlfjm)). Henrique Luiz Sousa explicou o funcionamento da \*feature\* AB no Flagsmith, que permite definir pesos para \*overrides\* ([00:26:57](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.ptwytho6wtti)). Gustavo Akira Uekita enfatizou a importância de ter cautela com o Flagsmith, pois mudanças em \*staging\* podem, em raras ocasiões, refletir em produção, o que exige atenção constante ([00:29:22](https://docs.google.com/document/d/1S9QcixrgrHMJiSzxAD3MTL8LcBJgi9q2hIR7ORjJLaE/edit?ouid=108913238464406425154#heading=h.l0brf89ec15o)).

### Próximas etapas sugeridas

  - Gustavo Akira Uekita irá mandar um e-mail para o Serato cobrando novamente a mudança dos números de conversão, caso a análise continue sem alteração após a atualização do IT component para 5.1.19.
  - Gustavo Akira Uekita irá abrir um card no board de Components descrevendo a modificação necessária na Web Biocore, incluindo a nova propriedade e o procedimento, para resolver os erros de câmera inicializando como vídeo do nas web viws.
  - Rudolfo Borges Oliveira irá ler o spike do Orquestrator antes da discussão final para comentar possíveis ajustes, permitindo que Luiz Morais faça as alterações necessárias.
  - Luiz Morais irá criar as tarefas e o épico do Orquestrator e atualizar se houverem alterações após a discussão.
  - Gustavo Akira Uekita, Luiz Morais e Rudolfo Borges Oliveira irão marcar uma reunião das 16h às 17h para discutir e concluir as atividades do Orquestrator.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=mME4B71JnC-QtOOiGNTBDxIOOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 4 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Luiz Morais:** Opa, bom dia, Kira. Eu tô de preto aqui. Pera aí que eu já ajeito. Minha câmera travou aqui. Acho que eu vou ter que reiniciar.  
**Gustavo Akira Uekita:** Sempre Rodolfo. Bom dia, Rodolfo. Eh, Rodolfo, eu não consigo ouvir você não.  
**Rudolfo Borges Oliveira:** Estando é t na casa  
**Gustavo Akira Uekita:** Agora sim. Hum.  
**Rudolfo Borges Oliveira:** dos  
**Gustavo Akira Uekita:** Luiz. É.  
**Rudolfo Borges Oliveira:** stream  
**Gustavo Akira Uekita:** Exatamente. Tá no A no UBS. Ele era ele é um streamer reservado. Ele tá tá ele tava de câmera preta.  
**Rudolfo Borges Oliveira:** Eh,  
**Gustavo Akira Uekita:** Toda vez é isso. Toda vez que inicia uma reunião, o Luí aparece de câmera preta até até ela ajeitar tudo. Ai ai.  
**Rudolfo Borges Oliveira:** aí fala  
**Gustavo Akira Uekita:** Ah. Bom dia, Henrique.  
**Henrique Luiz Sousa:** Senhores, bom  
**Gustavo Akira Uekita:** É,  
**Henrique Luiz Sousa:** dia.  
**Gustavo Akira Uekita:** só tá reiniciando a a máquina dele porque eu a câmera dele foi com Deus.  
   
 

### 00:02:36

   
**Gustavo Akira Uekita:** Ele tá reiniciando.  
**Henrique Luiz Sousa:** Pô, meu Mac tá resistindo sem reiniciar.  
**Gustavo Akira Uekita:** Caraca, tô, eu deixo no máximo uns dois dias.  
**Henrique Luiz Sousa:** Deve ter uns dois.  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** Deixa eu ver aqui. Apesar que acabou a bateria dele outro dia. Eu acho que isso conta como reinício, né? Hum.  
**Gustavo Akira Uekita:** É  
**Henrique Luiz Sousa:** Vamos ver aqui. Up time. Ah, 12 dias up.  
**Gustavo Akira Uekita:** justo  
**Henrique Luiz Sousa:** Vou desligar ele para ir pro imperson,  
**Gustavo Akira Uekita:** aí.  
**Henrique Luiz Sousa:** só para eu ficar trancado de fora de novo. Toda vez eu faço isso, cara. Eu desligo na ida para São Paulo. Aí a hora que eu chego lá eu fico preso de  
**Gustavo Akira Uekita:** Ai, cara,  
**Henrique Luiz Sousa:** fora.  
**Gustavo Akira Uekita:** eu eu já vou pro imperson assim já com os dados móveis ligados para já compartilhar a internet com os computador.  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** Tristeza.  
**Henrique Luiz Sousa:** Ô, você vai dessa vez, Rodolfo, nesse agora?  
**Rudolfo Borges Oliveira:** Não, cara, eu vou, eu ia agora, mas por conta dessas demandas aí,  
   
 

### 00:03:39

   
**Henrique Luiz Sousa:** Não.  
**Rudolfo Borges Oliveira:** aí quando veio com com Ronaldo para quem abriu,  
**Henrique Luiz Sousa:** Ah, boa.  
**Rudolfo Borges Oliveira:** trocou que o Kid tá fora, cara.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** E tá a correria louca. A gente tá tocando dois projetos ao mesmo tempo, tocando e tocando ATP.  
**Henrique Luiz Sousa:** Pode  
**Rudolfo Borges Oliveira:** E aí se ainda tá rolando algumas coisas ainda de migração lá,  
**Gustavo Akira Uekita:** Pode crer.  
**Henrique Luiz Sousa:** crer.  
**Rudolfo Borges Oliveira:** não sei se o Lucas comentou, mas nós migramos aquela base legada lá do com sign legado e migramos os participantes de  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Lua. Então tá, é,  
**Henrique Luiz Sousa:** Hum.  
**Rudolfo Borges Oliveira:** três frentes ao mesmo tempo ali se dividindo,  
**Henrique Luiz Sousa:** Caraca.  
**Rudolfo Borges Oliveira:** mas tá indo, tá indo,  
**Henrique Luiz Sousa:** Aí  
**Gustavo Akira Uekita:** Caraca.  
**Rudolfo Borges Oliveira:** tá  
**Henrique Luiz Sousa:** sim.  
**Rudolfo Borges Oliveira:** rolando  
**Gustavo Akira Uekita:** Pá, dois voltou ainda. Tá com a câmera  
**Rudolfo Borges Oliveira:** aqui do de férias ainda, né?  
**Gustavo Akira Uekita:** preta.  
**Luiz Morais:** Pegar  
**Rudolfo Borges Oliveira:** Aí eu de em abril, vou em maio, vou abril e vou junho.  
   
 

### 00:04:41

   
**Rudolfo Borges Oliveira:** Aí vou em depois só setembro, né?  
**Gustavo Akira Uekita:** É,  
**Rudolfo Borges Oliveira:** Aí vou setembro  
**Gustavo Akira Uekita:** tá 70.  
**Rudolfo Borges Oliveira:** também.  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** Boa, boa, pessoal.  
**Henrique Luiz Sousa:** Да.  
**Gustavo Akira Uekita:** Bora começar daily. Thiago não vai conseguir participar e o É, Thiago não vai conseguir participar. Já deu uns 5 minutinhos pro resto do pessoal aparecer, então eu acho que eles não vão conseguir vir. Eh,  
**Rudolfo Borges Oliveira:** Ja.  
**Henrique Luiz Sousa:** Вот.  
**Gustavo Akira Uekita:** começando da esquerda para direita, na parte de Doni, eu coloquei tanto o spike da custom tap, quanto uma atividade que eu criei hoje de manhã, eu percebi que os os metadatos de análise, quando a gente ia pro provider de análise, tava faltando um campo que era o biometric token. Eu já adicionei ele agora. Agora, os tantos os metadados criados em capture quanto em análise vão ser iguais. Isso já foi corrigido. Na questão da análise daquela dos números de conversão, eu ainda estou, eu verifiquei ontem que o pessoal IT component já atualizou para 5.1.19.  
   
 

### 00:05:56

   
**Gustavo Akira Uekita:** Eu tô verificando,  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** mas os números não estão mudando. Eu vou, se continuar assim, eu vou mandar um e-mail pro Serato de novo, cobrando porque não mudou os números mesmo, eles falando que iam mudar, né, com a nova atualização. E da parte das métricas, eu adicionei mais alguns widgets, tanto a latência da dos novos end points da Único quanto a parte de é comparação entre os provedores de captura no na dashboard de frontend, porcentagem de biometrias que viram ao menos um erro, biometrias que iniciaram com o processo com qual provedor, etc. Eu ainda tô  
**Luiz Morais:** Seria bom um painelzinho com os headponts também aqueles aqueles que  
**Gustavo Akira Uekita:** verific  
**Luiz Morais:** tem.  
**Gustavo Akira Uekita:** eh não consegui te ouvir. Eh,  
**Luiz Morais:** Opa.  
**Gustavo Akira Uekita:** não sei se eh pode falar de novo.  
**Luiz Morais:** Ah, seria bom, seria bom um painelzinho com eh os end points também, os end points que nem tem do sera, tipo error rate, eh, putut, latência, pra gente acompanhar, né, começo  
**Gustavo Akira Uekita:** Eh, sim. Eh,  
   
 

### 00:07:10

   
**Luiz Morais:** agora.  
**Gustavo Akira Uekita:** porém, eh, temos alguns pontos, né, que primeiro que não tem todos os end points ainda, porque o end point de get ainda não foi utilizado porque não teve nenhum ping até agora.  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** Eh, temos também a questão da do contrato também, que eu não sei se já fizeram, e temos a questão de motores, que hoje de manhã eu tive uma conversa com eles junto com o time de fraude, eles estão verificando os metadatos, né, que eles vão ter que mandar pro pro motor agora, né, para eles analisarem na política.  
**Luiz Morais:** Agora se você quiser usar o rejex,  
**Gustavo Akira Uekita:** Sem isso a gente não pode colocar paraa  
**Luiz Morais:** aí você pode usar o rejex no colocar o 3 depois.  
**Gustavo Akira Uekita:** produção.  
**Luiz Morais:** Aí já pega o get posto agora quando aparecer depois ele já vai  
**Gustavo Akira Uekita:** Ah, não.  
**Luiz Morais:** caindo.  
**Gustavo Akira Uekita:** Sim, sim, sim. Eh, só uma questão de eh o esforço, né?  
**Luiz Morais:** É, não dá para testar agora.  
**Gustavo Akira Uekita:** Porque exato,  
**Luiz Morais:** Não dá para visualizar agora, né?  
**Gustavo Akira Uekita:** não dá para visualizar e também e nesse sentido, mas tipo assim, é claro, vou fazer tanto que essa tarefa não tá nem com devew ainda, eu tô ainda analisando mais pontos para colocar,  
   
 

### 00:08:12

   
**Luiz Morais:** Assim,  
**Gustavo Akira Uekita:** mas boa boa lembrada. Eh, da minha parte é isso.  
**Luiz Morais:** eu mandei o PR testado e tudo dessas da compatibilidade de dos providers. Eh, já tá até aprovado, só que ele tá pediu uma atualização da Brent e aí ficou processando, por isso eu não subir ainda, mas acho sai já deve estar liberado já para fazer o mecho. Eh, nesse ponto eu aproveitei e fiz uma melhoria num logia e esse log vai ajudar a gente tanto a testar e acompanhar provides agora, como tem provide diferente de captura biometria. você colocar a biometria lá no log, ele já vai dizer qual foi o prová de captura e de análise. E também para acompanhar rollout, por exemplo, se quiser ver quanto tá indo procurar em produção, um um um percentual que tá colocando um provider, dá para fazer a consultinha também e ver lá os casos que estão caindo de uma forma mais até mais detalhada. Era o mesmo logistia, fez pequenas melhorias, gastou até pouco tempo, né? Mas vai ser muito útil. Ah, fechou sobre isso daí. Teste de PR. Já terminei, já até coloquei um relatório, se puder abrir aí enquanto eu falo, Gabriel, já coloquei o relatório.  
   
 

### 00:09:51

   
**Luiz Morais:** É, não coloquei em dono ainda porque é, tô só esperando vocês liberarem o aquela flag lá que eu pedi para fazer o teste secro, mas não deve interferir no relatório porque ele vai basicamente testar aqui da cultá passando aí foram resultados bem superiores aos que a gente tem observado no Casavas, né? O tempo de carregamento dele é muito bom. Tem uma telinha branca de 2 segundos, mas acredito que é coisa normal ali a gente pode fazer um tratamento de também, né? Eh, lives em smartphone, 100% de sucesso em todos os cenários perfor tanto carregamento quanto liv smartphone, tanto de urno quanto noturno. Testei de noite também é mesma coisa, funciona muito bem. Só em notebooks que tá com alta incidência de lives. Eh, eu não coloquei um percentual no relatório  
**Henrique Luiz Sousa:** F.  
**Luiz Morais:** porque não sei, talvez eu testar com um só aparelho, já que o L ele tem a ver com a resolução, pode não fazer muito sentido, né? Então, talvez pra gente ter uma noção mais precisa do taxa de living seja mesmo fazer um rollout, mas a taxa é assim um pouco melhor do que o do Serasa. pelo menos do beta 13, não sei dessa última versão. Eh, mesmo assim é uma coisa que não é não não é muito agradável em notebook.  
   
 

### 00:11:21

   
**Luiz Morais:** Se não aumentar, pode ser o caso da gente de repente até colocar recomendação pro usuário que que foi detectado que entrar no notebook a ele usar o smartphone, né? Não é muito tipo a maioria e da erro de light. Então foi esse ponto de atenção aí. Não mais o provider é muito bom. Ele tem uns tempos com bolinha lá processando e tudo, mas aquela coisa pesada de biometria mesmo, né? No geral ele performa muito bem. Resum isso. Eh, enquanto aguardo a liberação da SECO, eu vou fazer umas revisões aqui no nos spikes daqui. Não deu uma olhada ainda. Dasbago. E aí pegar a próxima testa. O Spike também eu já tinha colocado ontem. Não sei se tá bom, Rodolf Henrique Rodolfo. Já coloquei o spike para também que já tem comentário lá. Tá bem a parte de força.  
**Gustavo Akira Uekita:** Boa. Thaago. Falou que ele já terminou a parte do dashboard de observabilidade e ele tá fazendo a parte de adaptação no frontend de biometria com o parâmetro lá que para deixar do mesmo jeito que a gente tem a experiência na do Serão do texto mais claro aqui na experiência facec.  
   
 

### 00:13:10

   
**Henrique Luiz Sousa:** Boa. Eh, quem tá tá puxando é o Akira. É, né, Kira?  
**Gustavo Akira Uekita:** Isso.  
**Henrique Luiz Sousa:** Só o que que a gente tem ainda para para fazer aí, cara.  
**Gustavo Akira Uekita:** Eh, esse aqui não são nosso.  
**Henrique Luiz Sousa:** esses dois, tá? Eh, é o formulário de me ajuda lá para componente já tá sendo criado. Aí assim que fechar lá, a gente pode transferir para eles, tá? Eh, depois eu vou fechar o formulário de trust,  
**Gustavo Akira Uekita:** Bra.  
**Henrique Luiz Sousa:** a gente não vai receber. Aliás, eu posso mandar pro board deles. Ah, eu vou ver isso. Acho que dá para mandar pro board de lá, cara. Já dá para mandar os de user account e de trust para lá. Beleza. Boa, boa. Nossa, nem lembrava. Porque o que que acontece? A gente no gira, a gente tem um filtro onde a gente pega o type trust e traz pro nosso board. Então eu posso pegar esse esse filtro e mandar também pro pro mandar pro board deles ao invés do nosso.  
   
 

### 00:14:11

   
**Henrique Luiz Sousa:** Beleza?  
**Gustavo Akira Uekita:** Boa.  
**Henrique Luiz Sousa:** Eh, gente, eu ia falar o seguinte, eh, eu não consegui ainda ler o documento do Orquestrator, mas eu queria saber se vocês conseguiram já dar uma lida também aí a Kira Rodolfo, que o que o Luiz mandou lá. E eu vou precisar ficar off agora à tarde, né? Eu tenho que resolver umas coisas no consulado e eu vou ter que ir para São Paulo. Então eu eu iria propor para vocês já dar uma focada um pouquinho  
**Luiz Morais:** muda para mim também para  
**Gustavo Akira Uekita:** Ah,  
**Rudolfo Borges Oliveira:** Muda.  
**Gustavo Akira Uekita:** deve ficou mudo do  
**Luiz Morais:** você.  
**Gustavo Akira Uekita:** nada. É, é, mas em relação ao spike do do eu já tenho uma lida e já já passei. É, já dei uma lida, já deu uma analisada. Vou repassar de novo. Mas que eu vi tá tudo certo,  
**Luiz Morais:** Fou bem chuta aquela versão.  
**Gustavo Akira Uekita:** pelo menos.  
**Luiz Morais:** Bem rápido, né? Jogou o peso pro Reds,  
**Gustavo Akira Uekita:** Sim. Hum.  
**Luiz Morais:** mas desculpa bem.  
**Gustavo Akira Uekita:** E ficou bem menos tarefas também.  
   
 

### 00:15:21

   
**Luiz Morais:** Eu tinha falado 10,  
**Rudolfo Borges Oliveira:** Eu não lembro.  
**Luiz Morais:** mas na verdade ficou 11. Eu na quando eu revisei eu acrescentei uma que é do não é da  
**Gustavo Akira Uekita:** Ainda não conseguimos te  
**Luiz Morais:** Renque.  
**Gustavo Akira Uekita:** ouvir.  
**Rudolfo Borges Oliveira:** Так.  
**Gustavo Akira Uekita:** Vê se tem alguma configuração do meeting, sei lá, pode ser ter desconfigurado que é bem estranho do nada parar de mutar.  
**Henrique Luiz Sousa:** Oi, vocês estão me ouvindo?  
**Rudolfo Borges Oliveira:** Agora foi.  
**Gustavo Akira Uekita:** Agora sim.  
**Henrique Luiz Sousa:** Boa. Eh, a, eu tava falando com vocês aqui, a minha filha pegou meu celular para fazer fazer uma ligação e o o meu celular tava conectado nesse fone também. Aí de repente eu parei de ouvir vocês e comecei a ouvir ela discando lá. Tive que desconectar. Ai, bom. Eh, eu ia já falar para vocês focarem em puxar esse refinamento. Eh, se o Rodolfo conseguir hoje, hein? hoje à tarde ainda para vocês já desbloquearem já eh, se se já tiver tudo OK, né, ali tecnicamente a gente já puxar ali a quebra dos cards, puxar a pontuação deles ali, o refinamento certinho para a gente já atacar isso também, né?  
   
 

### 00:16:36

   
**Henrique Luiz Sousa:** Acho que a gente tá já tá precisando aí de de mais tarefas.  
**Luiz Morais:** Para adiantar,  
**Rudolfo Borges Oliveira:** Vocês  
**Luiz Morais:** eu já vou criar as tarefas e o épocinho.  
**Henrique Luiz Sousa:** Boa,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Se alterarem, eu eu atualizo, não tem problema não. Eu matar,  
**Henrique Luiz Sousa:** boa.  
**Luiz Morais:** tá?  
**Henrique Luiz Sousa:** Eh, a gente tem um épico criado já. O ou não? Não, se eu não me engano, eu já tinha aberto.  
**Gustavo Akira Uekita:** Eu acho que não  
**Henrique Luiz Sousa:** Será que não?  
**Luiz Morais:** Tranquilo.  
**Gustavo Akira Uekita:** sei,  
**Henrique Luiz Sousa:** Hum,  
**Rudolfo Borges Oliveira:** querem marcar depois do almoço  
**Henrique Luiz Sousa:** deixa eu ver.  
**Rudolfo Borges Oliveira:** logo?  
**Gustavo Akira Uekita:** pode ser. Eu remarco o meu canal. com o Luiz.  
**Rudolfo Borges Oliveira:** Não, mas daí eu tenho também de quatro a cinco.  
**Luiz Morais:** A ideia é a gente fazer, hein, Rodolf? A ideia a gente fazer um assim pra última cal já sei de finalização, mas se tu conseguir antes, ó, eu tô disponível a tarde toda. Pode me chamar aquira qualquer momento.  
   
 

### 00:17:27

   
**Luiz Morais:** Que que tu  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** acha?  
**Gustavo Akira Uekita:** por mim tudo bem. Eu já dei uma lida no Spike, então para mim tudo bem a gente puxar a hora que vocês conseguirem, principalmente Rodolfo no caso, né, que é o cara que tem menos agenda,  
**Luiz Morais:** Agora é agora se tu puder dar uma lida antes,  
**Gustavo Akira Uekita:** é o cara que tem mais agenda da gente.  
**Luiz Morais:** Rodolfo, vê se tem mais alguma coisa antes de fazer aquela final discussão. Aí tu comentar eu já faço os ajustes para na cal a gente já final.  
**Rudolfo Borges Oliveira:** Boa. Eu vou ler agora saindo aqui da David. Vou dar uma lida. Tem uma, eu tenho uma conversa com David 11:30, mas dá para dar uma lida rápida e se não conseguir depois da conversa com ele, eu termino. Lá e se quiserem marcar as Ah, duas o o Aquil tem,  
**Luiz Morais:** Vai puxar qualquer horário aí que tiver  
**Rudolfo Borges Oliveira:** né? É, eu só tenho de duas às três ou de quatro às cinco.  
**Luiz Morais:** livre.  
**Rudolfo Borges Oliveira:** essas duas opções hoje. melhor para vocês.  
**Gustavo Akira Uekita:** Três à quatro  
   
 

### 00:18:21

   
**Henrique Luiz Sousa:** É, eu tinha criado o o ele sim, só que ele tava no board errado, tava no board de iniciativas, mas já tá aqui, ó. Colei aqui no chat. Vou lá no Slack também pro Luiz.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Boa, boa.  
**Henrique Luiz Sousa:** Aí vai,  
**Luiz Morais:** Eu tenho para abrir  
**Henrique Luiz Sousa:** falta só completar a descrição dele ali e manda bala nos cards  
**Luiz Morais:** aqui.  
**Henrique Luiz Sousa:** também.  
**Luiz Morais:** Eu só tenho uma uma call hoje que é inclusive com fase o o Thiago Lobo sobre a  
**Rudolfo Borges Oliveira:** Да.  
**Luiz Morais:** ingestão de documentoscopia. A gente fazia segunda parte, né? Mas se você quiser depender a gente pode até empurrando ela também.  
**Rudolfo Borges Oliveira:** Então eu tenho quatro a cinco que aí depois cinco já entra a nossa nossa colg, né? É, talvez a gente a gente poderia marcar quatro a cinco e aí se se a gente sentir necessidade de avançar a gente avança  
**Luiz Morais:** Pronto.  
**Rudolfo Borges Oliveira:** e remarca depois o o nosso conversa, né? A gente conclui aqui que acho que é mais importante nesse momento ali concluir essas atividades, colocar no boot, né?  
**Luiz Morais:** Se tu conseguir dar a lida antes aí,  
**Rudolfo Borges Oliveira:** Eu lei,  
   
 

### 00:19:27

   
**Luiz Morais:** qualquer coisa até já deixa  
**Rudolfo Borges Oliveira:** eu vou ler agora.  
**Luiz Morais:** o,  
**Rudolfo Borges Oliveira:** Se eu não conseguir terminar logo pelo moço, já volto ali, termino e mando qualquer coisa,  
**Henrique Luiz Sousa:** Maravilha.  
**Rudolfo Borges Oliveira:** manda lá no canal.  
**Luiz Morais:** mas acho que ficou bom aquela última discussão.  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** Ficou bem massa aquela simplificação que a gente pensou.  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** Pegou peso pro Reds, mas o Reds não faz tanto não,  
**Gustavo Akira Uekita:** ficou.  
**Luiz Morais:** ele aguenta e ficou bem fácil de manter  
**Gustavo Akira Uekita:** Eu nosso RS é bem pequeno também.  
**Rudolfo Borges Oliveira:** Ja.  
**Luiz Morais:** o  
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** ainda. Então eu acho que não tem problema colocar mais  
**Luiz Morais:** E como é assíncrono,  
**Gustavo Akira Uekita:** carga.  
**Luiz Morais:** não tem problema porque não vai aumentar latência, não vai ser de falha.  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** Se falhar não quebra biometria. Muito bom. M.  
**Gustavo Akira Uekita:** em relação ao único, pessoal, e a gente vai mesmo que a gente termina os testes agora, a gente vai ter que esperar um pouco ainda para colocar em produção, né?  
   
 

### 00:20:14

   
**Gustavo Akira Uekita:** por causa por causa de motores e eu contrato.  
**Henrique Luiz Sousa:** Eh, A único, o Vitinho sinalizou que eles estão trabalhando com a data de 16 de março para subir, só que ainda tem tendência ali de contrato, precisa resolver, senão não sei se a gente vai liberar, aí vai precisar envolver outras pessoas para tomar essa decisão se a gente libera ou não, né?  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** Mas a a princípio o que eu entendo é que sem o contrato a gente não sobe e a não ser que a gente tenha alguma diretiva diferente aí do do maçã, né, ou sei lá, ou de fraude,  
**Gustavo Akira Uekita:** É,  
**Henrique Luiz Sousa:** mas a princípio é isso.  
**Luiz Morais:** Já fizemos essa  
**Gustavo Akira Uekita:** eh, sim. É, mas sem motores também não daria para subir,  
**Henrique Luiz Sousa:** É, é,  
**Gustavo Akira Uekita:** tá gente?  
**Henrique Luiz Sousa:** precisa de motores coletando o resultado e e disponibilizando lá na nas políticas no  
**Gustavo Akira Uekita:** Ah, no crio.  
**Henrique Luiz Sousa:** crio.  
**Gustavo Akira Uekita:** E é que eles vão abrir um chamado para Transunion. Aí a Transunion tem normalmente eles dão 10 dias úteis, tá pessoal? Eh, 10 dias lá para fazer as mudanças.  
   
 

### 00:21:27

   
**Gustavo Akira Uekita:** Então, se eles abrirem amanhã, por exemplo, é mais 10 dias, daria. É, provavelmente vai dar quase o prazo que eles deram mesmo lá do dia 16 paraa frente.  
**Henrique Luiz Sousa:** Boa. Beleza. Ah, beleza, gente. Deixa eu ver. Eu tinha mais algum ponto para falar. É, minha cabeça tá tá doidona hoje. Ah, caramba, cara. Ah, eu lembrei. Eh, eu sobre a validação da SDK do Serasa Unificada, eu tô eu pedi pro Gabriel eh olhar para uma estratégia onde a gente consiga garantir, né, nesse momento que a SDK iniciou a captura é a mesma que vai concluir, né? Por quê? Porque a gente, eh, na validação da unificada, a gente pegou muito caso assim, primeiro teste tava em 10%, né? Primeiro, primeira captura eh SDK unificada, aí deu um erro de inicialização da SDK, aí a próxima captura ia paraa Laum e e terminava,  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** né? E a gente precisava naquela validação e depois para Único também, né?  
   
 

### 00:22:51

   
**Henrique Luiz Sousa:** a gente vai precisar garantir que eh se der erro, que vai dar erro na STK que tava que tá seguindo ali, né?  
**Gustavo Akira Uekita:** Mhm.  
**Henrique Luiz Sousa:** Então,  
**Luiz Morais:** Essa que eu subi é só para garantir que o da análise seja compatível com da captura, mas não cobra esse cenário aí.  
**Henrique Luiz Sousa:** boa. É,  
**Gustavo Akira Uekita:** Sì.  
**Henrique Luiz Sousa:** aí eu pedi pro Gabriel garantir isso também. Não é uma coisa que a gente quer ter sempre, né? Porque é é legal se a gente tiver a possibilidade, pô, começou na Sera, a Serasa deu deu um erro, vai para Único, a único concluiu, beleza, perfeito. É, é o que a gente quer. Agora, nesse momento, a gente precisa que, que seja garantido para conseguir ter métricas.  
**Gustavo Akira Uekita:** pros testes AB e fazer comparação.  
**Luiz Morais:** para contingência.  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** Depois tem que abrir de novo, né?  
**Gustavo Akira Uekita:** Ah, sim.  
**Henrique Luiz Sousa:** é.  
**Gustavo Akira Uekita:** Mas até lá a gente tem que pensar numa estratégia para deixar isso possível também quando for  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** contingência,  
**Henrique Luiz Sousa:** É, aí o Gabriel deu a ideia de de tratar por tipo de erro,  
   
 

### 00:23:48

   
**Gustavo Akira Uekita:** Nej.  
**Henrique Luiz Sousa:** né? Então, para aquele tipo de inicialização lá da SDK, por exemplo, a gente tratar como uma retentativa só e não deixar trocar. Eu achei, eu gostei dessa,  
**Gustavo Akira Uekita:** Pode ser.  
**Henrique Luiz Sousa:** dessa,essa ideia também.  
**Gustavo Akira Uekita:** É, a gente a gente só precisa, eles só vão precisar mapear todos os erros certinho,  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** mas faz sentido.  
**Luiz Morais:** eu trabalho parazin  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** Ah, só um ponto que eu lembrei graças à discussão sobre serata. Eh, pessoal,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** lembra dos erros de câmera inicializando como vídeo do nas web viws? Eh, o Serasa respondeu a gente,  
**Henrique Luiz Sousa:** Sim.  
**Gustavo Akira Uekita:** eles falaram que tem um campo adicional, uma configuração adicional de webview, que eles precisam ser colocados para isso ser resolvido.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Eles conseguiram reproduzir do lado deles e deu certo com essa nova propriedade. Eh, teria que modificar lá numa Biocore.  
**Henrique Luiz Sousa:** Tá bom.  
**Gustavo Akira Uekita:** Beleza.  
   
 

### 00:24:48

   
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** aí isso seria, eu não sei se isso seria nosso,  
**Henrique Luiz Sousa:** Components.  
**Gustavo Akira Uekita:** seria de components.  
**Henrique Luiz Sousa:** Components. Vou te pedir um uma ajuda aqui.  
**Gustavo Akira Uekita:** Beleza,  
**Henrique Luiz Sousa:** Abre um card escrevendo isso lá no board components,  
**Gustavo Akira Uekita:** beleza?  
**Henrique Luiz Sousa:** por favor.  
**Gustavo Akira Uekita:** Eu escrevo assim,  
**Henrique Luiz Sousa:** Valeu,  
**Gustavo Akira Uekita:** eu vou escrever,  
**Henrique Luiz Sousa:** cara.  
**Gustavo Akira Uekita:** eu vou escrever toda a tarefa. Vou escrever onde vai ter, onde vai modificar, qual é o a propriedade nova e como fazer  
**Henrique Luiz Sousa:** Muito  
**Luiz Morais:** A gente só acompanha até o parto agora,  
**Gustavo Akira Uekita:** aí.  
**Luiz Morais:** né? Eu compri.  
**Henrique Luiz Sousa:** obrigado.  
**Gustavo Akira Uekita:** É. Ah, mas o único ruim que vai demorar um pouquinho ainda para entrar em vigor,  
**Luiz Morais:** Yeah.  
**Gustavo Akira Uekita:** que como tudo em app. É,  
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** é o único problema de  
**Henrique Luiz Sousa:** câmera desligou.  
**Gustavo Akira Uekita:** appum.  
   
 

### 00:25:31

   
**Henrique Luiz Sousa:** Tá bom. Eh, não, beleza. Eu é vai ter sempre esse fluxo demorado, né? É paraa maioria das pessoas começarem a sentir a a evolução rápido. Mas  
**Gustavo Akira Uekita:** É, vai ter pessoas que vão sentir depois ou quando eles reclamarem para CX e CX falar  
**Henrique Luiz Sousa:** é,  
**Gustavo Akira Uekita:** para eles atualizarem o web.  
**Henrique Luiz Sousa:** atualiza o aplicativo. É,  
**Gustavo Akira Uekita:** Exato.  
**Henrique Luiz Sousa:** a minha câmera bugou, gente. Desculpa aí,  
**Gustavo Akira Uekita:** Tranquilo.  
**Henrique Luiz Sousa:** tá?  
**Luiz Morais:** Vivo.  
**Henrique Luiz Sousa:** Não. Beleza. Beleza,  
**Gustavo Akira Uekita:** Mais algum ponto,  
**Rudolfo Borges Oliveira:** Ô Lu,  
**Gustavo Akira Uekita:** pessoal?  
**Rudolfo Borges Oliveira:** você tem 10 minutinhos?  
**Henrique Luiz Sousa:** galera.  
**Rudolfo Borges Oliveira:** Só pra gente mudar ali o as flags juntos ali, só para fazer besteira. Aí eu tô acostumando com esse  
**Luiz Morais:** Pronto.  
**Henrique Luiz Sousa:** Valeu, gente.  
**Rudolfo Borges Oliveira:** ainda,  
**Henrique Luiz Sousa:** Bom dia.  
**Luiz Morais:** Agora o Henrique que sabe mais essas flags aí flag  
**Henrique Luiz Sousa:** Oi. Que flag?  
   
 

### 00:26:20

   
**Henrique Luiz Sousa:** Que que que é que vocês precisam mudar?  
**Rudolfo Borges Oliveira:** não,  
**Luiz Morais:** smessa  
**Rudolfo Borges Oliveira:** é só é só para saber ali porque eu vi que você colocou flow chain, só para poder entender ali. É só,  
**Henrique Luiz Sousa:** É,  
**Rudolfo Borges Oliveira:** é só esse ponto mesmo.  
**Luiz Morais:** vez é só mudar peirou por peirou transpirou data pr onde tiver  
**Henrique Luiz Sousa:** compartilha sua tela aí, ô, ô Rodolfo,  
**Luiz Morais:** peirou isso onde tá  
**Rudolfo Borges Oliveira:** Ah, tá beleza.  
**Henrique Luiz Sousa:** que aí a gente já dá uma passada aí e fica todo mundo por  
**Rudolfo Borges Oliveira:** Boa, boa, boa. Já resolve aqui,  
**Luiz Morais:** peirou  
**Rudolfo Borges Oliveira:** né?  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** dentro.  
**Rudolfo Borges Oliveira:** Seria esse aqui, né? Seria esse web trust.  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** Transfer.  
**Gustavo Akira Uekita:** é o capture é capture provider.  
**Luiz Morais:** É isso. Vai ser o de baixo agora. Vai ser o de baixo.  
**Rudolfo Borges Oliveira:** Esse é o capture.  
**Luiz Morais:** Transfer data prév.  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** Aí você vai aí.  
**Rudolfo Borges Oliveira:** Ah, aqui vai botar  
   
 

### 00:26:57

   
**Henrique Luiz Sousa:** Tá?  
**Luiz Morais:** Isso.  
**Henrique Luiz Sousa:** Eh,  
**Luiz Morais:** E aí?  
**Henrique Luiz Sousa:** volta um pouquinho rapidão só para eu explicar um pouquinho para vocês aqui. Eh, aí entra na na biométrica de novo, né, nessa feature. Isso aí, tá? Ó, eh, essa primeira parte é o valor default do da feature, né?  
**Rudolfo Borges Oliveira:** M.  
**Henrique Luiz Sousa:** Aí eu, como a gente tá fazendo o AB, eu fui e criei um AB, né, na primeira lá de val mesmo, velho. Aí eu criei esse AB de baixo, coloquei o valor que que defe, né, e definir ali o o peso dela, né?  
**Rudolfo Borges Oliveira:** M.  
**Luiz Morais:** Transperou data PR. Isso  
**Gustavo Akira Uekita:** Eh, tudo que for trust é nosso.  
**Luiz Morais:** vai colocar único aí. Aí como não tô usando mais o outro, aí coloca o IDF lá no lugar da Único, porque aí libera pro Gabriel testar lá aí. Pode entrar. Valeu. Testar.  
**Gustavo Akira Uekita:** É muito bom a gente ter dois fluxos para testar produção.  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** Imagina a gente tendo que toda hora ficar 5050 e test chutando captura.  
   
 

### 00:29:22

   
**Luiz Morais:** é, tem que fazer várias.  
**Gustavo Akira Uekita:** Nossa, tá, o resto tá  
**Luiz Morais:** Já vou testar aqui.  
**Gustavo Akira Uekita:** certo. Cara, eu tenho medo de mexer isso em stage, porque teve uma vez que eu mexi, eu tava mexendo em stage com Zaca, eh, era 4 horas da tarde, 5 horas da tarde em perso. Eu falei assim: "Izaca, modifica isso aqui para mim stage". Ele foi lá, mudou. Eu falei, testei, deu certo, fui embora. Eu tava no shopping jantando, cai cai um monte de coisa em produção assim, incidente. Aí o que que aconteceu? Esse ambiente de stationing da do Flagsmi, às vezes por um bug, ele reflete em produção. Aí você tem que ficar muito atento quando tá mudando só stage para ver se não refletiu em produção, caso porque se tiver mudado, você vai ter que ir lá multiplicar em produção de para voltar. Então tome muito cuidado com Flexm, porque para dar um cabum é dois palitos. É. É, é, é teste na raça, gente. É, é assim que aprende, a gente. É teste na raça e bora que bora.  
   
 

### A transcrição foi encerrada após 00:31:39

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr