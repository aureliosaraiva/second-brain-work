# ð Observações  

 mai. 25, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MjVUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1rAVnjHdHJqVsDaf4dOAtEerLFFuV5udVuOT5OqCNfp0/edit?usp=drive_web&tab=t.dpgj33ja7lfk) 

  
  

### Resumo

Reunião abordou riscos de segurança, gestão de revisões de código e status da integração de biometria.  
  
**Ataques e fluxo código**  
Ataques DDoS contra agentes de IA foram identificados. Equipe estabeleceu reserva de 1 a 2 horas diárias para revisões de Pull Requests.  
  
**Experiência usuário e refatoração**  
Problemas no botão da Unico estão sob análise para mitigação. Refatoração do serviço de biometria e documentoscopia foi finalizada.  
  
**IA e biometria CAS**  
Uso de IA para revisões paralelas foi discutido visando eficiência. Integração de biometria CAS permanece desativada até correção nos contratos VSP.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Tratar cancelamento Unico: Verificar erro ao fechar SDK e implementar tratamento para evitar recusa indevida de clientes durante o cancelamento.
  - \[Gustavo Akira Uekita\] Planejar estratégia Unico: Realizar reunião para definir plano de ação sobre a remoção do botão na experiência da Unico.
  - \[Luiz Morais\] Finalizar documentoscopia: Concluir os três PRs pendentes de documentoscopia e realizar refatoração final do módulo.
  - \[O grupo\] Otimizar revisões: Dedicar tempo diário para revisão de código e explorar a implementação de múltiplos agentes de revisão para acelerar o processo.

  
  

### Detalhes

  - **Segurança em Agentes de IA**: Gustavo Akira Uekita compartilhou uma pesquisa sobre ataques de negação de serviço (DDoS) direcionados a agentes de IA. O ataque explora a capacidade de pensamento da IA, forçando-a a entrar em um processo de pensamento infinito, o que consome rapidamente os tokens da empresa alvo. Foi enfatizado que o objetivo desses ataques é causar prejuízo financeiro e operacional à empresa, sem ganho direto para o atacante ([00:01:38](https://docs.google.com/document/d/1rAVnjHdHJqVsDaf4dOAtEerLFFuV5udVuOT5OqCNfp0/edit?ouid=108913238464406425154#heading=h.qudhlvzhzz74)).
  - **Gestão de Revisão de Código (Pull Requests)**: Thiago Lobo Da Silva e Luiz Morais discutiram o acúmulo de Pull Requests (PRs). Henrique Luiz Sousa recomendou que a equipe não segure as entregas devido ao volume e sugeriu que os integrantes reservem de 1 a 2 horas diárias focadas exclusivamente em revisões para manter o fluxo ([00:03:40](https://docs.google.com/document/d/1rAVnjHdHJqVsDaf4dOAtEerLFFuV5udVuOT5OqCNfp0/edit?ouid=108913238464406425154#heading=h.zfli3vr60200)). Luiz Morais sugeriu a utilização de PRs em formato \*draft\* e a realização de \*rebase\* para evitar interrupções na fila de dependências ([00:06:05](https://docs.google.com/document/d/1rAVnjHdHJqVsDaf4dOAtEerLFFuV5udVuOT5OqCNfp0/edit?ouid=108913238464406425154#heading=h.imse6o4y32z)).
  - **Experiência do Usuário e Botão da Unico**: Gustavo Akira Uekita relatou problemas com a experiência do usuário no botão da Unico, descrevendo-o como inútil e uma fonte de erro, especialmente em dispositivos móveis, onde é clicado acidentalmente ([00:06:05](https://docs.google.com/document/d/1rAVnjHdHJqVsDaf4dOAtEerLFFuV5udVuOT5OqCNfp0/edit?ouid=108913238464406425154#heading=h.imse6o4y32z)). Gustavo Akira Uekita está conduzindo um \*spike\* para encontrar uma forma de remover ou mitigar o impacto desse botão e planeja coordenar um plano de ação com a equipe ([00:07:11](https://docs.google.com/document/d/1rAVnjHdHJqVsDaf4dOAtEerLFFuV5udVuOT5OqCNfp0/edit?ouid=108913238464406425154#heading=h.w8apu0b4mlhr)). Henrique Luiz Sousa sugeriu que o botão de fechar seja tratado como uma saída segura que preserva o estado do usuário, em vez de forçar um reinício, e Gustavo Akira Uekita concordou em verificar a implementação técnica para evitar penalizações aos usuários por saídas não intencionais ([00:08:23](https://docs.google.com/document/d/1rAVnjHdHJqVsDaf4dOAtEerLFFuV5udVuOT5OqCNfp0/edit?ouid=108913238464406425154#heading=h.qkc23v5koj7n)).
  - **Progresso de Desenvolvimento e Refatoração**: Luiz Morais detalhou o progresso de várias tarefas, incluindo a implementação do Biometric Service, Biometric Hooks e o registro de biometria no BFS principal. A migração e refatoração da parte de biometria foram concluídas. Além disso, dois PRs de documentoscopia foram submetidos, restando três pendentes para finalizar essa frente, momento em que o trabalho será direcionado para os \*cards\* de \*frontend\* ([00:10:33](https://docs.google.com/document/d/1rAVnjHdHJqVsDaf4dOAtEerLFFuV5udVuOT5OqCNfp0/edit?ouid=108913238464406425154#heading=h.uqixufzat0gr)).
  - **Estratégias de Revisão com IA**: A equipe discutiu o gargalo causado pelo alto volume de PRs. Henrique Luiz Sousa propôs o uso de modelos como o Copilot para auxiliar na revisão. Luiz Morais sugeriu a implementação de um sistema multiagente (com agentes focados em casos de borda, arquitetura e regras de negócio) para processar revisões em paralelo. Essa abordagem visa aumentar a eficiência, dado que a revisão humana se tornou desproporcional ao volume de código gerado e a IA pode, ocasionalmente, sugerir refatorações inadequadas, como \*try-catch\* desnecessários ([00:14:15](https://docs.google.com/document/d/1rAVnjHdHJqVsDaf4dOAtEerLFFuV5udVuOT5OqCNfp0/edit?ouid=108913238464406425154#heading=h.fm5zu0dwr2un)).
  - **Contexto e Vieses em Revisões Automatizadas**: Foi discutido o risco de perda de contexto quando a IA é utilizada para criar e, posteriormente, para revisar o código, especialmente ao transitar entre diferentes modelos (como Claude e Copilot). Gustavo Akira Uekita e Luiz Morais observaram que os modelos podem se tornar enviesados se compartilharem muito contexto de sessão, tendendo a validar a implementação original em vez de criticá-la. A equipe concordou em manter a vigilância e não seguir sugestões automatizadas cegamente, reconhecendo que certas revisões, como os comentários automáticos do "Aurélio", podem apresentar excessos ou perda de regras de negócio ([00:18:24](https://docs.google.com/document/d/1rAVnjHdHJqVsDaf4dOAtEerLFFuV5udVuOT5OqCNfp0/edit?ouid=108913238464406425154#heading=h.oa2j77wpo30o)).
  - **Status da Biometria e Integração com CAS**: Guilherme Malinski questionou a situação da implementação da biometria da CAS. Gustavo Akira Uekita esclareceu que a funcionalidade está desativada devido a um erro identificado nos contratos de VSP, especificamente na variável que determina o envio de dados para a Serpro. A equipe aguarda a finalização da correção por parte dos responsáveis pelos componentes para, então, reativar a integração com a Unico ([00:21:23](https://docs.google.com/document/d/1rAVnjHdHJqVsDaf4dOAtEerLFFuV5udVuOT5OqCNfp0/edit?ouid=108913238464406425154#heading=h.lj6avcpdp4up)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=5d6HYJPMxzvTN__n4khpDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 25 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Thiago Lobo Da Silva:** Bom dia, mano.  
**Gustavo Akira Uekita:** Beleza.  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** Eh  
**Thiago Lobo Da Silva:** Foi tudo ótimo, mano. Friozinho terrível, né? Então,  
**Gustavo Akira Uekita:** Éão,  
**Thiago Lobo Da Silva:** passei grande parte em casa. Foi bom.  
**Gustavo Akira Uekita:** cara, São Paulo tá frio, né, cara? Nossa senhora.  
**Thiago Lobo Da Silva:** Ah, mano, tá frio demais. Nossa.  
**Gustavo Akira Uekita:** Tô ficando em casa já assim, ó, naquela, naquela parte assim.  
**Thiago Lobo Da Silva:** né? E o seu fez alguma coisa  
**Gustavo Akira Uekita:** Não,  
**Thiago Lobo Da Silva:** diferente?  
**Gustavo Akira Uekita:** ficar em casa, eh, estudar um pouco. Tô, eu peguei a licência do Cloud Cultim, pessoal. Tô fazendo um,  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** eu eu tenho eu tenho seguido uns roadmap de  
**Thiago Lobo Da Silva:** Legal.  
**Gustavo Akira Uekita:** estudos, não sei se você conhece, tem um site chamado roadmap. H,  
**Thiago Lobo Da Silva:** Uhum.  
   
 

### 00:01:38

   
**Gustavo Akira Uekita:** eu tô seguindo o a o PEF de AI engineer deles.  
**Thiago Lobo Da Silva:** Que legal. Não sabia que eles tinham agora  
**Gustavo Akira Uekita:** É bem legal, cara. Eles explicam tudo certinho.  
**Thiago Lobo Da Silva:** PF.  
**Gustavo Akira Uekita:** Qu a parte de agentes Rex, Bending Models, eh, MCP, Safety, né?  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** Multimodal. Cara, você viu que teve tá um paper,  
**Thiago Lobo Da Silva:** Eu  
**Gustavo Akira Uekita:** não sei se não lembro de quando é esse paper, mas eu tava no paper esses dias que se o pessoal descobriu como fazer ataque ddos em em Argentina IA.  
**Luiz Morais:** Sério? Bom  
**Thiago Lobo Da Silva:** vi.  
**Gustavo Akira Uekita:** P Bom dia Luiz. Sim, os caras descobriu como fazer DDOS em agente de IA. Aí o que que acontece?  
**Luiz Morais:** dia.  
**Gustavo Akira Uekita:** Ah, aí fica em processo de pensamento infinito. Aí como aí como ela fica pensando infinitamente,  
**Thiago Lobo Da Silva:** Caraca.  
**Gustavo Akira Uekita:** ela vai gastando os tokens da empresa da empresa alvo, né?  
**Thiago Lobo Da Silva:** Nossa,  
**Gustavo Akira Uekita:** Aí se você não ficar atento há quanto tempo eh há quanto tempo a Ia tá pensando,  
   
 

### 00:02:41

   
**Thiago Lobo Da Silva:** inovaram.  
**Gustavo Akira Uekita:** né? Sabe aquelas vezes que a o a cloud fica lá pensando no que te responder, etc.  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** Ele fica infinitamente pensando. Então, se a empresa não tiver atenta, quando o a IA tá pensando muito, né, a IA travou em pensamento, ela fica lá gastando os tokens e fica e zera os tokens da empresa inteira se deixar. Pá, bom dia, Gui. Bom dia, Henrique.  
**Guilherme Malinski:** Bom dia,  
**Henrique Luiz Sousa:** Bom dia,  
**Thiago Lobo Da Silva:** Bom dia,  
**Guilherme Malinski:** galera.  
**Thiago Lobo Da Silva:** pessoal.  
**Gustavo Akira Uekita:** Eu tava falando para eles que o pessoal descobriu como fazer DDOS  
**Henrique Luiz Sousa:** Ja.  
**Gustavo Akira Uekita:** em e para ficar em pensamento  
**Guilherme Malinski:** Beleza.  
**Gustavo Akira Uekita:** infinito.  
**Luiz Morais:** Agora não ganha nada com esse ataque, né? Só para dar prejuízo mesmo.  
**Gustavo Akira Uekita:** Não, não é só para prejudicar a empresa mesmo. Não é nem por questões de ali ganhar alguma coisa, é só prejudicar a empresa mesmo. É aqueles hacker que literalmente só quer prejudicar.  
   
 

### 00:03:40

   
**Luiz Morais:** Ja. Bora para dele. Então,  
**Gustavo Akira Uekita:** Bora.  
**Guilherme Malinski:** Bora.  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** Bora  
**Luiz Morais:** eu comprei o outro fone aí no dia seguinte que eu comprei, minha mãe achou lá na casa dela. Tá muito alto.  
**Henrique Luiz Sousa:** com dois agora.  
**Luiz Morais:** É,  
**Thiago Lobo Da Silva:** Não tá, tá ótimo.  
**Luiz Morais:** vou dar pra minha esposa.  
**Henrique Luiz Sousa:** Ótimo.  
**Luiz Morais:** Tá, tá bom.  
**Gustavo Akira Uekita:** Tá.  
**Henrique Luiz Sousa:** É.  
**Luiz Morais:** Bom, que bom. Eh, da última vez não lembro que foi, cara. Tá pelo Thagão aqui. Tiagão.  
**Thiago Lobo Da Silva:** Boa,  
**Luiz Morais:** Eu vi que tem dois no COD review. Eu já comecei a fazer review disso aqui.  
**Thiago Lobo Da Silva:** boa. É, tem esses dois aí, tá? É que tá steca de PR, né? Tá o ponto do tá esperando um primeiro, mas aí qualquer atuação já vai pro outro também, né? Tem esses dois caras. Acho que o Aquira tinha dito alguma coisa na semana passada nisso daí tinha corrigido, mas aí eu espero o review de vocês.  
   
 

### 00:04:52

   
**Thiago Lobo Da Silva:** E aí, para não ficar muito stacked ali, né, um atrás do outro, eu tô esperando uns reviews aí para iniciar ponto três, a a três ali, aí fica melhor desenvolvimento. Mas eh sem impedimentos. Acho que os dois seguiram ali o a tesquec e aí eh qualquer coisa eu altero aí comentário de vocês.  
**Henrique Luiz Sousa:** Eh,  
**Thiago Lobo Da Silva:** Угуm.  
**Henrique Luiz Sousa:** esse é um tema bem delicado, né? Eh, mas acho que a gente não deve ficar segurando muito as PRs, não, tá? Vamos mandando. Ah, tem 10, tem tem um volume grande. Beleza. A gente tem que lidar agora com uma realidade de separar mais tempo para revisar código. Então, eh,  
**Gustavo Akira Uekita:** Так.  
**Henrique Luiz Sousa:** o a gente vai chegar num momento que a gente vai ter mesmo cada um mandando quatro, cinco, seis PRs num dia. E aí daqui pra frente acho que vale assim, sei lá, uma, duas horas no dia para focar em PR ou o necessário pra gente dando vazão também, mas a gente vai ter que balancear isso,  
**Thiago Lobo Da Silva:** Sim,  
**Henrique Luiz Sousa:** é o volume do que a gente tá entregando com os PRS,  
   
 

### 00:06:05

   
**Thiago Lobo Da Silva:** total.  
**Henrique Luiz Sousa:** mas a minha a minha recomendação é não segurar as entregas agora por conta disso. Vamos abrindo as PRs e tentando otimizar esse processo de revisão também.  
**Thiago Lobo Da Silva:** Uhum.  
**Henrique Luiz Sousa:** Boa.  
**Luiz Morais:** Perfeito. Depois a gente pode até discutir ferramentas para revisão, né?  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** Se vocês puderem utilizar, tem uns agentes de revisão, ele ajuda bastante para mim. Outra coisa que funciona bastante, por exemplo, eu mando o draft, o PR desse, deixo isso daqui como draft. E essa terceira aqui eu faço rebase com a branch dessa daqui, porque já pega tudo que tem nessa e assim evita também que fure a fila do da  
**Thiago Lobo Da Silva:** Uhum.  
**Luiz Morais:** dependência.  
**Thiago Lobo Da Silva:** Fechou.  
**Gustavo Akira Uekita:** Па. Boa. Beleza. Eh,  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** em relação a de remover botão da experiência da Únicum, eh, eles falaram que não tem jeito. Eu só recebi um não tem jeito de remover esse botão.  
**Luiz Morais:** inútil aquele botão, né?  
**Gustavo Akira Uekita:** Não, e o problema ele ele além de ser inútil, atrapalha.  
   
 

### 00:07:11

   
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** Ele atrapalha a experiência porque o cliente pode simplesmente clicar ali sem querer.  
**Luiz Morais:** sem querer.  
**Gustavo Akira Uekita:** Já rolou comigo no celular. Eh, isso causa um erro. Além disso, fica como se o cliente mesmo tivesse saído da experiência. Pode ser que ele só clicou sem querer, porque fica numa posição meio ruim no celular. E eu tô pensando em alguma alguma forma de tirar isso da experiência, sendo bem difícil de eu fazer essa essa remoção, porque se eu abro o expensionar elemento lá em stagem trava tudo. Então eu tô tentando ver alguma maneira.  
**Henrique Luiz Sousa:** О.  
**Gustavo Akira Uekita:** ao mesmo tempo que eu continuo, eu tô continuando, eu já terminei o spike praticamente, eu vou marcar pra gente conversar hoje à tarde para a gente para primeiro  
**Henrique Luiz Sousa:** Kira  
**Gustavo Akira Uekita:** que eu quero fazer de uma forma diferente esse spike, que eu não quero já chegar com as tarefas prontas, eu quero discutir primeiro o que quais são seus pontos pra gente fazer, né? já que aí já tá faz pra gente criar um plano de ação em cima disso, já que a o plano de ação vai ser mais efetivo e também porque a IAK vai desenvolver de qualquer forma, né?  
   
 

### 00:08:23

   
**Gustavo Akira Uekita:** Então é muito mais importante o plano de ação tá todo coerente com o que a gente tá pensando do que realmente ah qual vai ser a atividade, como a gente vai quebrar. Então eu já vou fazer esse spike à tarde, provavelmente ou amanhã de manhã, beleza?  
**Henrique Luiz Sousa:** Boa. Só ia comentar sobre essa questão da Único. E vale a gente analisar se o botão fechar, não deveria só fechar a câmera mesmo e manter ele na no mesmo número de tentativas e no mesmo número na mesma ação ali de iniciar. Pensa, pô, comecei agora, não, pera aí, eu não quero fazer agora, sei lá,  
**Gustavo Akira Uekita:** Faz  
**Henrique Luiz Sousa:** preciso pentear o cabelo para fazer a biometria.  
**Gustavo Akira Uekita:** sentido.  
**Henrique Luiz Sousa:** Ele clica em fechar, vai lá, faz o que ele tem que fazer, volta agora eu quero fazer, entendeu?  
**Gustavo Akira Uekita:** Não faz sentido.  
**Henrique Luiz Sousa:** a gente tratar esse comportamento como só fechar esse DK  
**Gustavo Akira Uekita:** Como é um como é uma ação que pode ser sem querer, né,  
**Henrique Luiz Sousa:** mesmo.  
**Gustavo Akira Uekita:** que não tem nenhum tipo de confirmação do usuário, eu acho justo porque vai que o o usuário tem um dedo gordo, por exemplo, e já aconteceu comigo, então era pros outros pros nossos clientes,  
   
 

### 00:09:29

   
**Henrique Luiz Sousa:** Mhm.  
**Gustavo Akira Uekita:** né?  
**Luiz Morais:** Ja. Pelo que eu lembro, acho que tem que tratar alguma coisa para ficar como o Henrique falou, né? Que eu concordo que é fica legal,  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** mas se eu não me engano ao fechar ele vai considerar um erro de SDK. A gente tem que tratar isso, né?  
**Gustavo Akira Uekita:** sim,  
**Luiz Morais:** Vale um carro  
**Gustavo Akira Uekita:** a gente tem que tratar isso. É, eu vou eu vou deixar nesse card mesmo pra gente tratar. Então, desse jeito. Eu só vou verificar qual é o erro e tratar isso pra gente não ter nenhum tipo de problema com o cliente, né? a gente não recusar nenum cliente porque ele clicou várias vezes em cantelar sem querer ou querendo para voltar depois, já que não conseguimos retirar isso de forma sistêmica, né, por causa da Único.  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** Oi,  
**Henrique Luiz Sousa:** Ah.  
**Luiz Morais:** Boa. É um comentário rápido sobre isso que você falou de gastar mais tempo no planejamento. Eu concordo. Tanto planejamento quanto revisão. Eh, eu acho que realmente a gente precisa eh gastar mais tempo para poder equilibrar, porque quanto mais a gente refinar o planejamento, menos a IA vai errar e vai ser mais produtivo também.  
   
 

### 00:10:33

   
**Luiz Morais:** Quando a gente não faz, quando a gente passa cedo demais para implementação, a Iá coloca muitas coisas ali que é, né, sujeirinha, acaba gastando tempo pra gente tratar.  
**Gustavo Akira Uekita:** Perfeito. Ja.  
**Luiz Morais:** Ah, sexta. Iniciei com PS na fila, já passei seis, passei esses seis aqui de implementar o Biometric Service. Depois essa outra de implementar o Biometric Houts, depois de registrar a biometria no BFS principal. Depois dessa parte aqui, eu criei essa tesque de cadê aqui de Não, não tá aqui. Pois eu tenho que ver porque está aqui essa daqui de refatoração de de qualidade. É porque, como eu falei, eu tinha adiado algumas sugestões e já fiz a repatoração da parte de biometria, porque encerrei a migração dele, a o os PR de migração dele. Eh, não fiz alguns que me pareceu só um overengineer dos de algum agente de quem tava colocando review lá. fiz alguns que eram realmente mais mais eh faziam mais sentido. E aí já foi essa parte de biometria toda. Eh, estou eu também passei dois aqui, dois PRs de já de documentoscopia. Eh, só faltam esses três aqui de documentoscopia para terminar.  
   
 

### 00:12:12

   
**Luiz Morais:** No final, vou fazer mais uma refatoração de documentoscopia e pronto. Encerro isso daqui. Eh, eu acredito que é rápido aqui também. E já inicio puxando cards do front. Aliás, é aqui vai ficar na espera. Então, já vou começar a puxar card do fronte já enquanto aguardo a revisão desses outros três. Da minha parte é isso. Eh, só reforçando o que o Henrique falou, realmente a revisão ela tá segurando bastante aqui essa vazão e acho que vale realmente a gente gastar mais tempo na revisão e também no planejamento. Aos poucos a gente vai amadurecendo, mas já tá ficando mais visível essas partes aí, né? Da minha parte é isso, sem voz deles e sem  
**Gustavo Akira Uekita:** Угу.  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** pedit  
**Henrique Luiz Sousa:** vale a gente tentar entender quanto que a gente consegue deixar o cloud trabalhando em background enquanto a gente faz uma revisão, né? Eh, eu não sei qual é o nível de supervisão que vocês têm feito com o Cloud quando ele tá executando as tesques,  
**Luiz Morais:** Bem  
**Henrique Luiz Sousa:** mas eh eu ia falar exatamente isso.  
**Luiz Morais:** pouco.  
**Henrique Luiz Sousa:** Eu eu ten sim para tudo e deixa ele executar ali.  
   
 

### 00:13:27

   
**Luiz Morais:** Basicamente tô no PR,  
**Henrique Luiz Sousa:** E aí é só no final que eu que eu  
**Luiz Morais:** só no PR que eu vi, eu reviso também.  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** Eu basicamente faço uma revisão de PR.  
**Henrique Luiz Sousa:** Exato.  
**Gustavo Akira Uekita:** Ah, não. Quando eu tô fazendo algo que é PR, né, desenvolvimento em si, eu deixei ele fazendo a spike spike eu tô mais em cima para ver se não tá  
**Luiz Morais:** Mas  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** outro,  
**Gustavo Akira Uekita:** cinando, etc. É mais  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** mas outro tempo que eu gasto,  
**Gustavo Akira Uekita:** chatinho.  
**Henrique Luiz Sousa:** Буга.  
**Luiz Morais:** que eu acho muito eficiente, é aqui na preparação da tese, que é o critérios de aceitos bem definidos, referências técnicas de documentação, inclusive com links, não, com textos aqui. Aí eu gasto um tempinho assim no início e aí ao começar ele já entende tudo.  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** Basicamente eu só reviso o meu próprio PR do draft. Aí quando tá OK eu eu abro o  
**Gustavo Akira Uekita:** Hum. Eu,  
**Luiz Morais:** PR.  
**Gustavo Akira Uekita:** mas eu percebi mesmo que tá tendo uma um certo tipo de gargalo com relação aos PRs.  
   
 

### 00:14:15

   
**Gustavo Akira Uekita:** Tanto que eu tô vendo PR e Gabriel, Luiz, Thaago.  
**Luiz Morais:** É muito P, cara.  
**Gustavo Akira Uekita:** Eu eu acho que eu eu acho que eu coloquei um comentário no em um dos seus juízos, eu coloquei algum comentário respondendo Auréli, então é muito perf, tipo, a gente tem que conseguir alguma coisa para automatizar esses automatizar ou disso mais de uma forma mais rápida,  
**Luiz Morais:** Eh, isto.  
**Gustavo Akira Uekita:** né? Porque eh não dá para abrir mão da qualidade, né? Mas é bem complicado porque,  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** tipo, Luís, Luí abriu nove PR, entende? Eh, eu demoro normalmente de meia hora a 1 hora para revisar um PR se ele for grande,  
**Henrique Luiz Sousa:** Угуm.  
**Gustavo Akira Uekita:** por exemplo. Então, então é tipo desproporcional.  
**Luiz Morais:** abre PR de 100 arquivos de 40 lá.  
**Gustavo Akira Uekita:** Sim. É, aí eu eu vou lá, beijo, analista, demora um pouco.  
**Henrique Luiz Sousa:** Eh, aí este, tipo, esse cenário da migração aí é um um exercício, né? Mas será que vale a pena a gente gastar muito tempo olhando?  
   
 

### 00:15:26

   
**Henrique Luiz Sousa:** Não sei se a gente chega a bater assim, ah, aqui esse end point deveria se comportar assim mesmo, né? Quase uma regra de negócio ali do do comportamento, mas eh pensando que é um um que a gente tá fazendo e que no fim a gente vai ter que fazer um teste integrado daquilo, né? a gente vai ter que garantir que tá que tem todos os fluxos funcionando. Então, vamos precisar testar ali várias biometrias de várias maneiras diferentes,  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** testar na experiência. Será que eh a gente não consegue balancear, sabe, alguma coisa assim de  
**Thiago Lobo Da Silva:** É, acho que água se a se pensar a partir de agora,  
**Luiz Morais:** Perfeito.  
**Thiago Lobo Da Silva:** né? Nem tudo precisa estar como a gente fazia  
**Henrique Luiz Sousa:** uma  
**Gustavo Akira Uekita:** Sì.  
**Thiago Lobo Da Silva:** antigamente, né? Tão perfeitamente. Acho que tem uma margem, né? Hoje para pra velocidade que a gente tá entregando, né?  
**Luiz Morais:** Perfeito.  
**Henrique Luiz Sousa:** é a gente ainda precisa ficar de olho nos padrões, né, Smelcou.  
**Thiago Lobo Da Silva:** Uhum.  
**Henrique Luiz Sousa:** pode ali não deixar eh entrar, mas eh eu tenho sentido que o os testes precisam ser  
   
 

### 00:16:26

   
**Gustavo Akira Uekita:** L  
**Henrique Luiz Sousa:** mais um pouco mais cuidadosos agora, pegando mais casos de borda, né? E talvez a revisão a gente sair um pouco desse do nível regra de negócio, não sei, né?  
**Luiz Morais:** Ja. Eu perfeito,  
**Henrique Luiz Sousa:** Aí é só uma opinião assim,  
**Luiz Morais:** eu perfeito,  
**Henrique Luiz Sousa:** fala aí, Luiz.  
**Luiz Morais:** cara. Eu tô sentindo exatamente isso agora. Esse projeto tá sendo mais diferente do que os outros aqui. Eu tô sentindo que realmente a gente tem que fazer isso porque senão a gente trava na invasão da implementação. Eu acho que realmente a gente tem que deixar eh eh coisas mais finas para validação final mesmo, os testes finais em que a gente vai acabar testando muito mais pedaços. Se a gente gastar muito tempo testando poucos pedaços, eh, pedaços menores, não vamos aproveitar o potencial da IAP. É uma coisa, outra coisa, na verdade, é isso, né? a gente já tá vendo quatro quatro estratégias e outra que eu acredito seria a gente criar mais  
**Henrique Luiz Sousa:** Угу.  
**Luiz Morais:** agente de revisão. Agente revisão de caso de borda, a gente revisão de de arquitetura,  
**Gustavo Akira Uekita:** Sim.  
   
 

### 00:17:33

   
**Luiz Morais:** a gente revisão até de regra de negócio para que na hora da review a gente chame, por exemplo, quatro agentes, deixa ele processando em paralelo. O cloud mesmo tem como chamar um time de agente.  
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** E aí a gente automatiza mais a revisão também,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** porque a revisão ela tá aumentando, até porque a IA ela pode também criar o vend de n, né? Ela ela à vezes pega um código lá e tenta colocar um trcat para refinar, mas ela que não é bom, porque muda o comportamento, pode quebrar, já pegamos alguns casos assim. Então realmente a gente automatizar mais a revisão.  
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** Eu acho que criando mais agente de revisão para colocar três, quatro agentes ao mesmo tempo para rever ajuda achar  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** É,  
**Henrique Luiz Sousa:** Inclusive a gente pode usar o copilot,  
**Luiz Morais:** coisa.  
**Henrique Luiz Sousa:** né, para te pegar um modelo fora da Antropic para sair do de repente um viés do modelo ali  
**Gustavo Akira Uekita:** sim.  
**Henrique Luiz Sousa:** para revisar,  
**Gustavo Akira Uekita:** É,  
**Henrique Luiz Sousa:** né?  
**Gustavo Akira Uekita:** a gente pode fazer que nem o time de collection platform, né, que fizeram o revisão do copilot deles com um arquivo, né, que eles customizaram a própria revisão do copilot que a gente coloca lá lá no  
   
 

### 00:18:24

   
**Henrique Luiz Sousa:** Угу.  
**Luiz Morais:** ali ficou top, cara. Agora, sabe uma coisa que eu percebi? Ah, quando a perda de contexto de uma sessão para outra,  
**Gustavo Akira Uekita:** PL.  
**Luiz Morais:** se eu crio com cloud, reviso com cloud, a revisão dele é mais assertiva. Quando eu crio com cloud, reviso com copile, às vezes até mesmo o compile do GitHub, ele se perde, ele cria muito mudança de comportamento. Essa coisa que eu falei, colocar tricat, lembra daquele do do caso do do Aurélio? Teve outros também. Então,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** ele não pega o contexto da sessão, eh, ele acaba se perdendo um pouquinho no contexto e cria mudança de comportamento, algumas coisas que não é legal.  
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** Aí pode até ser a gente passar de um pro outro mesmo. Agora a gente achar uma forma de transmitir o contexto da sessão. Eu criei uma coisa que eu acho bem  
**Gustavo Akira Uekita:** Mas ao mesmo tempo,  
**Luiz Morais:** legal.  
**Gustavo Akira Uekita:** mas ao mesmo tempo que tipo se a gente passar contexto da sessão, a gente também envia envia um pouco porque vai tá com que a e a implementou com o pensamento  
**Luiz Morais:** É,  
   
 

### 00:19:27

   
**Gustavo Akira Uekita:** dela também. É a mesma coisa que tipo eu pegar e eu mesmo revisar o código que eu fiz. Fica meio estranho.  
**Luiz Morais:** é verdade. Pode ser o caso da gente tentar um equilíbrio entre essas duas abordagens aí,  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** porque você o o ideal seria que o contexto tivesse nas duas.  
**Henrique Luiz Sousa:** marcador aqui.  
**Gustavo Akira Uekita:** o contexto, beleza, mas eu acho que a janela de sessão, por exemplo, não devia estar nas duas, porque o as duas podem se revizar, as duas podem começar a se a concordar entre si, né? Porque aí ela tende a a concordar com o que foi dito para ela.  
**Luiz Morais:** Por isso que eu acho que vale um multiagentes,  
**Gustavo Akira Uekita:** Ela tende,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** Tanto gente que pega a sessão ali para saber o que tava fazendo e revisar se tá seguindo o que tava fazendo sem alucinar muito, sem viajar muito e outras que fazem uma revisão mais agnóstica, sem sem vi sem o viés do da sessão também é importante. Eu acho que vale a gente tentar até aí puxar nosso R mais para esse lado aí de multiagente de revisão, focando mais em revisão mesmo.  
   
 

### 00:20:33

   
**Luiz Morais:** Eu acho que vai ter ganho aí.  
**Gustavo Akira Uekita:** S  
**Henrique Luiz Sousa:** Boa. Bacana. Acho que é um é um tema pra gente ir ir debatendo aí, né?  
**Luiz Morais:** Cara,  
**Henrique Luiz Sousa:** Mas legal,  
**Luiz Morais:** viu um brecho,  
**Henrique Luiz Sousa:** gente. É,  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** alguém tem mais algum ponto?  
**Gustavo Akira Uekita:** Ah,  
**Henrique Luiz Sousa:** Fechamos.  
**Gustavo Akira Uekita:** os servi os do Aurélio, os automáticos, às vezes eles colocam change request. Eh, nem sempre faz sentido.  
**Thiago Lobo Da Silva:** É,  
**Luiz Morais:** É,  
**Thiago Lobo Da Silva:** eu tô vendo agora os comentários dele.  
**Luiz Morais:** eu mesmo fiz alguma lá, pediu cinco coisas,  
**Gustavo Akira Uekita:** Nem sempre faz sentido.  
**Luiz Morais:** eu fiz só a primeira lá.  
**Gustavo Akira Uekita:** Então, tipo, às vezes eu tô respondendo nos setent request que eu vejo, que não faz muito sentido.  
**Luiz Morais:** Clone dos o clone do Aurélio.  
**Gustavo Akira Uekita:** Tô respondendo lá.  
**Luiz Morais:** Ele tem uns clone mesmo. A gente vê lá.  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** É claramente um um uma IAK fez aquilo, aquela revisão.  
   
 

### 00:21:23

   
**Luiz Morais:** Tem umas vezes que fica top,  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** mano. Eu tenho umas vezes que fica overendinho um pouquinho.  
**Gustavo Akira Uekita:** Eh, às vezes perde o contexto, a regra de negócio em si. Então é bom a gente ficar de olho só para não seguir cegamente  
**Thiago Lobo Da Silva:** Mhm.  
**Luiz Morais:** Так.  
**Gustavo Akira Uekita:** também.  
**Guilherme Malinski:** Rapidão, eh, só para tirar uma dúvida. Não sei se vocês já falaram, mas a a gente voltou lá pra biometria da CAS e deixou biometria em alguma porcentagem ou como que  
**Gustavo Akira Uekita:** Ah, o que que aconteceu?  
**Guilherme Malinski:** tá?  
**Gustavo Akira Uekita:** sexta-feira, eh, o pessoal lá percebeu que em PCP contracts teve um erro em relação a a variável que eles estavam considerando para serprole ou não serpro para eles mandarem a os dados paraas para data prév. Eu tinha esquecido, eu tinha esquecido o nome.  
**Guilherme Malinski:** Так.  
**Gustavo Akira Uekita:** Aí eles estão fazendo a modificação, eu não sei se eles terminaram, que aí o pessoal de componentes ficou responsável para fazer a mudança lá em BSP Contracts. Aí a gente parou até essa mudança estar em produção.  
   
 

### 00:22:32

   
**Guilherme Malinski:** Tá. Então a único continua ligada.  
**Gustavo Akira Uekita:** Não, a gente desligou e a gente tá esperando a finalização da mudança em VSP Contracts para comportar único e será.  
**Guilherme Malinski:** Entendi,  
**Henrique Luiz Sousa:** Eh,  
**Guilherme Malinski:** entendi.  
**Henrique Luiz Sousa:** desligou porque tava dando erro na hora de fazer o onboarding do contrato aqui, tá? Essa, esse parâmetro é importante para pro envio da data prévia. que aí a gente eh tá vai adaptar,  
**Guilherme Malinski:** Entendido.  
**Henrique Luiz Sousa:** né, a forma de considerar se se teve o notfund de CERPRO ou não. Aí com isso vai ficar transparente para qualquer outro fornecedor, né? São então se chegar um novo depois a gente eh já não vai ter esse impacto de novo.  
**Guilherme Malinski:** Show de bola. Fechou. Era isso.  
**Henrique Luiz Sousa:** Fechou? Valeu, galera. Boa semana para todos.  
**Guilherme Malinski:** Valeu, galera.  
**Gustavo Akira Uekita:** pessoal,  
**Guilherme Malinski:** Pode ficar aí.  
**Gustavo Akira Uekita:** boa semana.  
**Thiago Lobo Da Silva:** Valeu,  
**Luiz Morais:** Valeu,  
**Thiago Lobo Da Silva:** pessoal.  
**Gustavo Akira Uekita:** M.  
   
 

### A transcrição foi encerrada após 00:23:38

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr