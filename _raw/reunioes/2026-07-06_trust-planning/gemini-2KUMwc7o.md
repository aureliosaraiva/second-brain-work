# **ð Observações**  

 jul. 6, 2026

## **\[Trust\] Planning**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [\[Trust\] Planning](https://calendar.google.com/calendar/event?eid=cWhtbzN0cXVrOGZmdGhwaG4zbWZiN2FwcXRfMjAyNjA3MDhUMTczMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?usp=drive_web&tab=t.3zqv0jtq0b00) 

  
  

### **Resumo**

A reunião abordou atualizações de design, definições estratégicas para o 3 trimestre e ajustes de arquitetura.  
  
**Atualizações de design desenvolvimento**  
Ajustes no rodapé da versão mobile estão em fase final. Documentação de comprovantes de renda foi concluída com sucesso.  
  
**Planejamento estratégico do Q3**  
O foco inclui a migração para widgets, biometria e documentoscopia. A equipe decidiu implementar o novo microfrontend de biometria diretamente no Trust Apps.  
  
**Refinamento de roadmap técnico**  
Integrações de reconhecimento óptico de caracteres e novas políticas de decisão assistida compõem o plano. Otimizações na biometria transacional visam reduzir custos operacionais.

  
  

### **Próximas etapas**

  - \[Luiz Morais\] Adicionar Henrique à reunião: Incluir Henrique na pauta ou convite da reunião de refinamento com o time de orquestração.
  - \[Luiz Morais, Gustavo Akira Uekita\] Discutir biometria via link: Apresentar a proposta de migração para o componente de biometria na reunião de refinamento.
  - \[Guilherme Malinski\] Alinhar inclusão de motivos: Conversar com os stakeholders sobre o prazo para a reintrodução dos motivos dinâmicos no backoffice.
  - \[O grupo\] Integrar endpoints de preenchimento: Realizar a integração dos novos endpoints para o preenchimento automático dinâmico no sistema.
  - \[Guilherme Malinski\] Analisar planilha de motivos: Avaliar a planilha da equipe de orquestração para garantir que a separação entre motivos de renda fixa e variável seja contemplada.
  - \[Guilherme Malinski\] Cobrar análise Bruna: Obter o parecer técnico sobre o teste de OCR realizado com a Certa para prosseguir com a implementação.
  - \[Guilherme Malinski\] Agendar reunião IA: Incluir Henrique e os especialistas da equipe de renda para alinhar o uso da tecnologia de extração de dados.
  - \[Guilherme Malinski\] Revisar telas: Validar com a Erika a usabilidade e a completude dos fluxos de interface desenvolvidos para a documentoscopia.
  - \[Luiz Morais, Thiago Lobo Da Silva\] Finalizar migração: Executar a conclusão dos testes em produção e documentar os processos de biometria e documentoscopia.
  - \[Guilherme Malinski\] Reorganizar roadmap: Atualizar visualmente o quadro de tarefas e estruturar as próximas prioridades do time.

  
  

### **Detalhes**

  - **Discussão Inicial sobre a Eliminação da Seleção Brasileira**: Os participantes (Henrique, Thiago, Guilherme e Erika) iniciaram a reunião comentando sobre a recente eliminação da seleção brasileira na Copa, discutindo o desempenho individual de jogadores como Endrick, a escolha dos batedores de pênaltis, como Bruno Guimarães e Vinícius Júnior, e comparando com as estratégias de outros times, como a Inglaterra ([00:00:06](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.b5bzcahydgm3)) ([00:01:39](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.hu9q5kfdgpnb)).
  - **Status do Design e Ajustes no Rodapé**: Gustavo Akira informou que está finalizando ajustes no design, especificamente atendendo às solicitações de Erika sobre o espaçamento da borda e a questão do rodapé que desaparecia na versão mobile, com a previsão de que tudo esteja pronto até quarta-feira ([00:06:56](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.6pozrtkr7ui)).
  - **Atualizações de Desenvolvimento**: Thiago concluiu a documentação para o comprovante de renda e corrigiu problemas de carregamento na tela de documentos. Luiz relatou que possui duas tarefas em revisão de código e outras atividades relacionadas ao backoffice ([00:09:22](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.re2ystxrfcdz)) ([00:29:57](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.u6om0xuckik)).
  - **Estratégia de Migração para Widgets**: Guilherme apresentou o planejamento para o terceiro trimestre (Q3), focando na migração para widgets, biometria e documentoscopia ([00:10:37](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.sygmcevvcbjv)). A equipe discutiu o desafio de gerenciar dois repositórios simultâneos (Trust Apps e Widgets), buscando evitar retrabalho e padronizar a arquitetura ([00:11:34](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.eh4y8k8ur85j)) ([00:17:49](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.xb0bbe65mega)).
  - **Proposta de Arquitetura de Microfrontends**: Henrique propôs injetar o novo microfrontend de biometria do CJ Widget diretamente no Trust Apps, seguindo o modelo já adotado na jornada de benefícios ([00:12:56](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.ph2hiuxmbuhl)) ([00:18:58](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.pqxe851tbuwj)). A equipe analisou a viabilidade de eliminar o microfrontend legado após essa integração, observando que o caminho técnico depende de definições a serem discutidas em uma reunião de refinamento com o time de orquestração ([00:11:34](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.eh4y8k8ur85j)) ([00:20:06](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.x0ubcbp1m4za)).
  - **Ajustes no Fluxo de Motivos no Backoffice**: Luiz informou sobre uma mudança de requisito referente à lista de motivos, que anteriormente seria estática e agora precisará de preenchimento dinâmico e integração com novos endpoints ([00:30:51](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.hm64iepnrlxm)). Guilherme enfatizou a necessidade de separar essa atividade como um novo épico para evitar que o fluxo atual se torne excessivamente complexo e gere retrabalho ([00:31:51](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.3nw4v6yd9b2d)).
  - **Integração de OCR e Inteligência Artificial**: Guilherme e Henrique planejaram a implementação de OCR via Certa para comprovantes de renda e residência, com Guilherme mencionando a intenção de verificar também uma IA existente no time de renda ([00:33:45](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.c94f0hbpb2xs)). Foi agendada uma reunião para as 16h30 com a equipe responsável pela IA para alinhar essa possibilidade ([00:35:50](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.e8wu89k3813r)).
  - **Separação de Políticas e Decisões Assistidas**: A equipe discutiu a necessidade de separar as políticas de biometria e documentoscopia para viabilizar "decisões assistidas" no backoffice. Henrique e Guilherme alinharam uma conversa para o dia seguinte para refinar a estratégia, garantindo que o sistema não trave o usuário em casos de indisponibilidade (gray zone) ([00:36:43](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.4q0i66xdouk2)) ([00:43:21](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.5z2meflpsc6r)).
  - **Roadmap e Soluções para Documentoscopia**: Guilherme confirmou a inclusão da segunda solução de documentoscopia da Certa para o Q3, com o front-end já preparado por Erika ([00:36:43](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.4q0i66xdouk2)) ([00:44:37](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.gl6dppxkwl64)). Também foi destacada a importância de atualizar o SDK para o SDK unificado da Único em todas as jornadas, visando manter a Serasa como fallback ([00:37:50](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.o5nzf1vlzg0o)).
  - **Descobertas e Oportunidades de Otimização**: Guilherme levantou a possibilidade de isenção de documentoscopia baseada em biometria prévia, o que aumentaria a taxa de conversão ([00:38:56](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.uq6m5w9a86oi)). Além disso, identificou-se uma oportunidade para implementar biometria transacional 1 para 1 no consignado, reduzindo custos com biometria cadastral ([00:40:03](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.5sa6lqvdf7ty)).
  - **Alinhamento de Tarefas e Conclusão**: Henrique sugeriu que Thiago e Luiz trabalhem em paralelo nas tarefas de dashboards e documentação ([00:41:08](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.f2cwiyshvtna)). Guilherme encerrou a reunião reforçando que reorganizará o roadmap com base nas discussões sobre os motivos e as novas frentes de trabalho ([00:45:48](https://docs.google.com/document/d/1EKS1l1DYE5Ng6pypgFZGBRh0MXDvEr-Tmej2KUMwc7o/edit?ouid=108913238464406425154#heading=h.albx8gu954oo)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=jtE0btNotlho7ERSmkD9DxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 6, 2026

## **\[Trust\] Planning - Transcrição**

### **00:00:06**

  

**Henrique Luiz Sousa:** E aí,

**Thiago Lobo Da Silva:** Bom dia, Henrique.

**Henrique Luiz Sousa:** bom dia.

**Thiago Lobo Da Silva:** Beleza, tudo bem?

**Henrique Luiz Sousa:** Beleza. E você?

**Thiago Lobo Da Silva:** Tudo certo.

**Henrique Luiz Sousa:** Bom demais.

**Thiago Lobo Da Silva:** Perdemos ontem, mas vida que segue, né?

**Henrique Luiz Sousa:** Pois é,

**Thiago Lobo Da Silva:** Ai,

**Henrique Luiz Sousa:** vida que segue.

**Thiago Lobo Da Silva:** ai.

**Henrique Luiz Sousa:** Vai torcer para quem agora?

**Thiago Lobo Da Silva:** Putz, cara. Eu acho que eu tô entre Espanha e Inglaterra, viu?

**Henrique Luiz Sousa:** Ah,

**Thiago Lobo Da Silva:** Você assistiu Inglaterra ontem,

**Henrique Luiz Sousa:** legal.

**Thiago Lobo Da Silva:** México?

**Henrique Luiz Sousa:** Não vi, cara.

**Thiago Lobo Da Silva:** p\*\*\*, foi um jogão, cara.

**Henrique Luiz Sousa:** É,

**Thiago Lobo Da Silva:** p\*\*\*, foi 3 a do e foi

**Henrique Luiz Sousa:** é, o médico foi embora.

**Thiago Lobo Da Silva:** embora pra

**Henrique Luiz Sousa:** Eh, foi 3 a do 3 a 2 para Inglaterra.

**Thiago Lobo Da Silva:** Inglaterra.

**Henrique Luiz Sousa:** Pô, legal, hein? Deve ter sido um jogão mesmo.

**Thiago Lobo Da Silva:** jogão meio eu gosto da Inglaterra jogando,

  
  

### **00:00:56**

  

**Henrique Luiz Sousa:** Uhum.

**Thiago Lobo Da Silva:** é um time bem, o Binga tá jogando muito, acho que vai dar a chance a dar Inglaterra, viu?

**Henrique Luiz Sousa:** Pô, eu prefiro, hein, cara. Queria que não desse nem França, nem Argentina,

**Thiago Lobo Da Silva:** É, até porque vai, talvez se repita uma final, né, que a gente já viu a vingança entre eles

**Henrique Luiz Sousa:** né? Pode crer.

**Thiago Lobo Da Silva:** ali.

**Henrique Luiz Sousa:** Deixa eu ver, cara, né? Eu eu eu gostaria de ver o Cristiano Ronaldo também sendo campeão,

**Thiago Lobo Da Silva:** É,

**Henrique Luiz Sousa:** cara.

**Thiago Lobo Da Silva:** não é porque é porque eu já acho que eu que hoje eles vão cair. Eu já acho que não vai dar para eles hoje.

**Henrique Luiz Sousa:** Uhum.

**Thiago Lobo Da Silva:** Ah, sim. Pô,

**Henrique Luiz Sousa:** Né,

**Thiago Lobo Da Silva:** seria irado ver o Cristiano

**Henrique Luiz Sousa:** né? Mas eles também não.

**Erika Miwa Takahama:** Bom dia.

**Henrique Luiz Sousa:** Bom dia,

**Thiago Lobo Da Silva:** Cel.

**Henrique Luiz Sousa:** Érica, né?

**Erika Miwa Takahama:** E calma, não tô ouvindo vocês.

  
  

### **00:01:39**

  

**Henrique Luiz Sousa:** Mas eu acho que Portugal não.

**Erika Miwa Takahama:** Tem que sair aqui, reiniciar.

**Henrique Luiz Sousa:** Tá. Então, mas eu acho que Portugal não aguentaria jogar com a França também.

**Thiago Lobo Da Silva:** Não, não. Ô, a França é um time muito absurdo, muito desigual,

**Henrique Luiz Sousa:** É.

**Thiago Lobo Da Silva:** né?

**Guilherme Malinski:** Bom dia,

**Henrique Luiz Sousa:** Pois é.

**Guilherme Malinski:** galera.

**Henrique Luiz Sousa:** E aí, Gui?

**Thiago Lobo Da Silva:** Bom dia,

**Henrique Luiz Sousa:** Bom dia.

**Guilherme Malinski:** Beleza?

**Henrique Luiz Sousa:** Não, estamos aqui comentando sobre o nossa nossa

**Guilherme Malinski:** Ah, mano,

**Henrique Luiz Sousa:** eliminação.

**Guilherme Malinski:** tô Nossa, só só de lembrar já fico irritado, mano. Para que que o Bruno Guimarães vai bater pênalti, cara? O cara nem é, p\*\*\*\*, pelo amor de Deus, cara. Tipo, é uma coisa muito básica que os caras estão errando. Os caras são pagos para jogar bola o dia inteiro e não sabe como que joga a bola, cara. Ah, tá de brincadeira. Vinícius Júnior é a copa do cara, não dá ele para bater o pênalti, cara.

  
  

### **00:02:30**

  

**Guilherme Malinski:** Os últimos cinco pênaltis ele acertou todos, cara. Nossa senhora.

**Thiago Lobo Da Silva:** Então eu acho que eu eu penso assim,

**Guilherme Malinski:** Vou tirar um É

**Henrique Luiz Sousa:** Pois é.

**Thiago Lobo Da Silva:** né? Quem bate penalti em Portugal? Cristiano Ronaldo,

**Guilherme Malinski:** lógico. No na Argentina é o Messi, né?

**Thiago Lobo Da Silva:** na França é Mbappé,

**Guilherme Malinski:** Aí eu de brincadeira,

**Thiago Lobo Da Silva:** aí no Brasil é um volante.

**Guilherme Malinski:** cara.

**Thiago Lobo Da Silva:** Tipo,

**Guilherme Malinski:** Nossa, eu fiquei doido com isso aí,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** mano. E outra

**Henrique Luiz Sousa:** você via ele tremendo na antes de correr para bater a bola.

**Guilherme Malinski:** coisa,

**Henrique Luiz Sousa:** O cara tava tremendo já,

**Thiago Lobo Da Silva:** ele tem,

**Henrique Luiz Sousa:** cara.

**Thiago Lobo Da Silva:** ele tem três pênaltis na vida em bola rolando, pô. Três pênaltis.

**Guilherme Malinski:** não. E acho que teve o jogo da Inglaterra ontem, se eu não me engano também. Aí quem bateu o pênalti da Inglaterra, o o aquele mano lá, o o Harry Kane lá.

  
  

### **00:03:10**

  

**Erika Miwa Takahama:** K.

**Guilherme Malinski:** p\*\*\*

**Thiago Lobo Da Silva:** É claro.

**Guilherme Malinski:** que pariu. Tipo, não tem como, cara. É os astros do time que tem que bater o pênalti, pô. É uma p\*\*\* responsa. Aí, pô, o Bruno Guimarães bate, perde o pênalti, pô. Pode arruinar a carreira do cara um bagulho desse, cara, que é um p\*\*\* de um gol importante ali. Nossa, seria outro jogo, mano, pro Brasil, porque os caras ficou ligeiro o primeiro tempo inteiro lá com ataque do dos norueguês,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** ficava em cima do Ralland lá. Se sai um gol ali, era só trancar tudo na defesa o jogo inteiro, igual foi no primeiro tempo.

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** p\*\*\*\*.

**Henrique Luiz Sousa:** E o gol do Hendrick,

**Guilherme Malinski:** Nossa,

**Henrique Luiz Sousa:** que ele gol

**Guilherme Malinski:** doido, mano. Do céu,

**Henrique Luiz Sousa:** perdido.

**Guilherme Malinski:** cara. Era, mas ali era muito, eu penso que é muito difícil ali também,

**Henrique Luiz Sousa:** Ô louco,

**Guilherme Malinski:** sei lá,

  
  

### **00:03:47**

  

**Henrique Luiz Sousa:** cara, ele saiu na cara do

**Guilherme Malinski:** mano. É que tinha um cara muito em cima dele ali,

**Henrique Luiz Sousa:** goleiro.

**Guilherme Malinski:** mano. Ele não conseguiu caprichar direito com a esquerda

**Thiago Lobo Da Silva:** É, eu eu acho que ele ele errou no segundo toque.

**Guilherme Malinski:** dele.

**Thiago Lobo Da Silva:** No segundo toque a bola escapou pra frente.

**Guilherme Malinski:** Capou muito. Aí foi tentar consertar e foi muito longe do gol.

**Thiago Lobo Da Silva:** Aí foi foi cacete ali.

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** Pior que foi f\*\*\*,

**Thiago Lobo Da Silva:** O cara que é a chance do cara camisa nove não pode errar,

**Henrique Luiz Sousa:** É,

**Thiago Lobo Da Silva:** né?

**Henrique Luiz Sousa:** então não,

**Guilherme Malinski:** mano.

**Henrique Luiz Sousa:** aí aí já fez aquela revisão na cabeça da gente,

**Thiago Lobo Da Silva:** Mas

**Henrique Luiz Sousa:** né? Pô, eu tô a copa inteira pedindo pro cara ser titular. A hora que ele entra, que ele tem uma chance de fazer um gol desses, ele perde assim,

**Thiago Lobo Da Silva:** pô, eu eu eu odiei o Andrick ontem,

**Henrique Luiz Sousa:** cara.

  
  

### **00:04:22**

  

**Thiago Lobo Da Silva:** viu? Porque ele entrou, ele perdeu esse gol no primeiro toque e daí ele ficou maluco. Ele, ele pegou a bola,

**Henrique Luiz Sousa:** Uhum.

**Thiago Lobo Da Silva:** teve um lance que acho que logo o lance em seguida ele pegou a bola, o Vini Júnior tava livre na ponta assim, não situação de gol, mas era o cara mais óbvio para ele tocar, ele foi lá e chutou lá de longe,

**Henrique Luiz Sousa:** Uhum.

**Thiago Lobo Da Silva:** meu,

**Guilherme Malinski:** É, eu senti a galera meio perdida

**Thiago Lobo Da Silva:** buscando assim um protagonismo que que não deveria buscar,

**Guilherme Malinski:** mesmo.

**Thiago Lobo Da Silva:** sabe?

**Henrique Luiz Sousa:** Pois é.

**Thiago Lobo Da Silva:** Tava muito bem o Martinelli, pô.

**Guilherme Malinski:** Tirou o Martinelli,

**Thiago Lobo Da Silva:** Marcel tava jogando não,

**Guilherme Malinski:** cara. Hora que tirou martinela, eu juro, eu joguei tudo aqui no quarto, joguei tudo.

**Thiago Lobo Da Silva:** pior que eu fal tava 0 a 0, né? Eu virei assim e falei: "Gente, ele tirou o Martinelli que é um,

**Guilherme Malinski:** Да,

**Thiago Lobo Da Silva:** tá sendo o motor do time, tá pressionando, tá tá tá armando o jogo.

  
  

### **00:05:05**

  

**Thiago Lobo Da Silva:** Eu acho que a gente perdeu ali,

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** ver escalação do mano ali,

**Thiago Lobo Da Silva:** viu?

**Guilherme Malinski:** mano. Respeito. Cara muito esquisito escalando. Sei

**Henrique Luiz Sousa:** torcer para ele ir embora,

**Guilherme Malinski:** lá.

**Henrique Luiz Sousa:** né? Porque ele renovou até a próxima

**Guilherme Malinski:** f\*\*\*,

**Thiago Lobo Da Silva:** Ah,

**Guilherme Malinski:** né?

**Thiago Lobo Da Silva:** difícil ir embora,

**Henrique Luiz Sousa:** Copa.

**Thiago Lobo Da Silva:** hein? Porque o grande problema da dessa geração, dizem que foi os três técnicos, né? Foi o Dorival, Diniz,

**Henrique Luiz Sousa:** Uhum.

**Thiago Lobo Da Silva:** depois ele que aí não teve tempo. Acho que vai manter ele aí.

**Henrique Luiz Sousa:** Putz. Tá bom,

**Thiago Lobo Da Silva:** Se fosse,

**Henrique Luiz Sousa:** né?

**Thiago Lobo Da Silva:** se fosse brasileiro já tava

**Henrique Luiz Sousa:** Brasileiro caí é mais fácil.

**Thiago Lobo Da Silva:** fora.

**Henrique Luiz Sousa:** Ai, ai. Eu mandei mensagem pro Luiz e pro Akira aqui. Vamos ver se eles já vem.

  
  

### **00:05:53**

  

**Guilherme Malinski:** Elisa.

**Thiago Lobo Da Silva:** Não, o que me irritou também ontem foi o, pô, o Neymar foi bater pênalti brincando com o goleiro. tá sendo eliminado, gente. Aí ele ficou dando risadinha, provocando o cara.

**Guilherme Malinski:** É,

**Thiago Lobo Da Silva:** Putz.

**Guilherme Malinski:** eu vi que o o time da Inglaterra manteve alta classe até antes de entrar no jogo, né, mano? o os comentários nas entrevistas, os caras são muito bem de cabeça assim, né?

**Thiago Lobo Da Silva:** Não.

**Guilherme Malinski:** Você é louco.

**Gustavo Akira Uekita:** Aí pessoal,

**Guilherme Malinski:** E aí,

**Thiago Lobo Da Silva:** E aí,

**Gustavo Akira Uekita:** desculpa demora,

**Thiago Lobo Da Silva:** beleza?

**Gustavo Akira Uekita:** pessoal.

**Guilherme Malinski:** mano?

**Gustavo Akira Uekita:** Na verdade, eu ainda tô em duas reunião. Luiz tá conversando sobre alguns pontos com o time de CJ Web.

**Thiago Lobo Da Silva:** Beleza.

**Henrique Luiz Sousa:** Ah, boa. Bom, vamos,

**Guilherme Malinski:** Vamos começando então, né,

**Henrique Luiz Sousa:** vamos começando.

**Guilherme Malinski:** para Boa. Beleza.

**Henrique Luiz Sousa:** Aham.

**Guilherme Malinski:** Boa, galera.

  
  

### **00:06:56**

  

**Guilherme Malinski:** Deixa eu só compartilhar a tela aqui. Aí vocês querem fazer a delo então? E aí eu puxo a plan aqui

**Henrique Luiz Sousa:** Cara,

**Guilherme Malinski:** normal.

**Henrique Luiz Sousa:** acho que que a gente pode passar cada um falar só os seus pontos ali rapidinho, né? Fazer dele em pé aqui e a gente já inicia.

**Guilherme Malinski:** Pode ser. Então alguém alguém mostra a tela aí. É, tocando os pontos.

**Henrique Luiz Sousa:** Pode ser um Eu compartilho aqui a

**Guilherme Malinski:** Так.

**Henrique Luiz Sousa:** tela. Hum. Opa.

**Thiago Lobo Da Silva:** Acho que é o tá no board.

**Henrique Luiz Sousa:** É, tá no bord errado, p\*\*\*\*.

**Thiago Lobo Da Silva:** É o camb.

**Henrique Luiz Sousa:** Eu qu Ah,

**Thiago Lobo Da Silva:** Acho que tá star ali,

**Henrique Luiz Sousa:** gente,

**Thiago Lobo Da Silva:** né?

**Henrique Luiz Sousa:** é, pode crer,

**Thiago Lobo Da Silva:** Cor

**Henrique Luiz Sousa:** eu tô procurando. Foi mal, gente. Ah, vai lá, Kira.

**Gustavo Akira Uekita:** Opa, eu tô terminando, eu tô terminando algumas mudanças que a Érica pediu para fazer o design, né? Tô fazendo algumas ajustes, terminando alguns ajustes também, né?

  
  

### **00:08:26**

  

**Gustavo Akira Uekita:** Eu já subi dois ps em relação ao design do comprom. Eu tô indo fazer só a última coisa que era deixar mais espaçado a borda, né? SP entre, né?

**Thiago Lobo Da Silva:** Sì.

**Gustavo Akira Uekita:** da porta do botão gero.

**Henrique Luiz Sousa:** Beleza.

**Erika Miwa Takahama:** Você consegue conseguiu ver qual covo o negócio do fut?

**Henrique Luiz Sousa:** tá no mudo.

**Erika Miwa Takahama:** Você tá com mick desligado?

**Henrique Luiz Sousa:** M.

**Erika Miwa Takahama:** Tá com mick desligado, querida?

**Gustavo Akira Uekita:** Eu estou falando,

**Erika Miwa Takahama:** Ué,

**Gustavo Akira Uekita:** eu já, eu já tô falando com Alcova sobre essa questão do Foter, então ele falou que ele vai checar pra gente, tá

**Erika Miwa Takahama:** tá, valeu.

**Gustavo Akira Uekita:** bom?

**Henrique Luiz Sousa:** Acho que ele tá em duas causas. Ô,

**Erika Miwa Takahama:** Ah,

**Henrique Luiz Sousa:** Érica.

**Erika Miwa Takahama:** tá. Ah, é verdade.

**Gustavo Akira Uekita:** Eu tô indo galera.

**Erika Miwa Takahama:** É coitada. Okay.

**Henrique Luiz Sousa:** Thaago,

**Thiago Lobo Da Silva:** Boa.

**Henrique Luiz Sousa:** fala aí.

  
  

### **00:09:22**

  

**Thiago Lobo Da Silva:** Eh, terminei de escrever documentação ali para comprovante de de renda, né, baseado ali no que tava no de residência e também corrigi um corrigi o load lá que acho que se perdeu ali, mas a gente já eriu esse ponto no carregamento da tela de documento e tô disponível aí sem pedimentos que tipo para apoiar o time hoje estou aberto.

**Henrique Luiz Sousa:** Beleza. O do Luís tem duas em andamento. Depois a gente pega com ele então a hora que ele vi para cá. Eh, beleza. Aqui, Gui, vamos, vamos lá. É com você.

**Guilherme Malinski:** Bora compartilhar a tela aqui a partir dos status da dele aqui. Eu já dei uma arrumada aqui também. Deixa eu mostrar aqui. Boa, galera. Então, finalizamos ali Q2 junho. A gente tá agora na primeira semana do mês de julho, dia 6, aqui para começar a iniciar aqui as tarefas de Q3, tá? Eu ainda tô considerando aqui que a gente tá tocando a tela de renda, porque é o que o Akira comentou, tem esses pequenos ajustes, tem algumas coisas ali para subir ainda, então acho que vale detalhar aqui o esforço ainda.

  
  

### **00:10:37**

  

**Guilherme Malinski:** E o do Luiz tem duas em code review e tem uma que ele tá tocando aqui do backoffice ainda, não sei o que é, mas deve ser algum ajuste ali que apareceu para ele mexer,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** tá bom? Depois que a gente finaliza essas duas, eu já incluí aqui também, que ela já tá até ali no, vou botar ela um pouquinho mais paraa frente, só para não considerar que a gente já puxou ela, que é a de voltar para aquela tarefa de migrar para widgets, a biometria e a documentoscopia. Aí eu acredito que não, uma vez que a gente toca ela, ela não demora mais que uma semana ali pra gente finalizar, porque agora é só a fase de testes ali,

**Luiz Morais:** Yeah.

**Guilherme Malinski:** tudo que falta para poder entregar essa tarefa aqui, tá? Então, finalizando uma dessas aqui, já vem para tocar a migração aqui para biometria e documentoscopia, tá? que daí eu acho que só tá em teste de stage lá e produção. Fala aí,

**Gustavo Akira Uekita:** Tem um ponto,

**Guilherme Malinski:** Gu.

**Gustavo Akira Uekita:** tem um ponto em relação a isso, até que o Luiz estava falando com o pessoal lá de orquestration agora, que é a parte aonde tem a biometria vendente.

  
  

### **00:11:34**

  

**Gustavo Akira Uekita:** Que que acontece? Atualmente a gente ainda não orquestration não decidiu e a gente também vai fazer um refining, né? Tem 3 horas, tenho refine agora com o time de orquestration pra gente poder falar sobre esse ponto. Porque quando a gente vai migrar isso, beleza, a gente pode migrar primeiro isso, mas depois a biometria ia ficar dois repositórios pra gente cuidando. a gente ficar cuidando tanto de Trash Apps quanto de do widget em si e fazer essa mudança de, como se fala, mudança em dois lugares ao mesmo tempo, como melhorias, padronização do design e ficar um pouco custoso. Ã, a gente ainda vai falar sobre isso, mas não sei se entraria nesse época em específico. Ja.

**Guilherme Malinski:** quer falar aí primeiro? Lí pode falar. Yeah.

**Luiz Morais:** Bom, é sobre esse assunto mesmo. E esse o aquilo trouxe o ponto certo, cara. Talvez seja fosse melhor a gente adiar para outro é porque isso já é a terceira mudança. Primeiramente eles trouxeram que não tinha nenhuma feature, aí depois eles trouxeram que o contrasture que a gente poderia utilizar semelhante ao que faz hoje com o Trust Apps e o I que fica como shell root, um app lá no custom no app para chamar nosso widgeting e assim poderia bater diretamente biometria violine.

  
  

### **00:12:56**

  

**Luiz Morais:** Só que hoje, eh, sentindo que eu que a gente ia precisar aqui, eu puxei o assunto do pós dele lá e eles pediram para segurar pra gente entrar no refine hoje à tarde, porque eles estão pensando em fazer uma terceira mudança sobre isso por uma questão arquitetural. E aí, devido tanto indefinição, talvez o risco ainda de mudar, se a gente puder colocar outra demanda para dar um tempo para eles definirem isso, pode evitar retrabalho pra gente.

**Guilherme Malinski:** Boa. Quer falar, Henrique? Comentar sobre. Eu ia só trazer outra coisa.

**Henrique Luiz Sousa:** Eu quero eh eu vou voltar num ponto que

**Guilherme Malinski:** Yeah.

**Henrique Luiz Sousa:** eu bati no passado, a gente acabou deixando de lado, mas eh na última conversa que a gente teve com o Aurélio, eu perguntei como que ficaria o caso de benefícios, por exemplo, para usar o nosso componente. e ele falou que eh na jornada de benefícios seria totalmente possível eh injetar o nosso microfrontend lá, da mesma forma como eles fazem com com repositório antigo agora, né? Então o o Aurélio falou que não deveria ter nenhuma barreira para que isso acontecesse, que deveria ser super possível que benefícios utilizasse. Então, voltando para a questão da biometria via, eu acredito que nós deveríamos fazer a mesma coisa.

  
  

### **00:14:19**

  

**Henrique Luiz Sousa:** A gente tem um microfrontend aqui em trust de biometria e o nosso microfrontend não deveria utilizar o o componente que a gente criou lá em CJ widget aqui injetado nessa experiência e a gente mantém a biometria via de dentro de Trust.

**Luiz Morais:** Mas me tira uma dúvida, Henrique. Você tá falando essa biometria violink chamando o widget novo ou o

**Henrique Luiz Sousa:** Eu

**Luiz Morais:** antigo?

**Henrique Luiz Sousa:** tô falando da biom do nosso do nosso microfrontend

**Gustavo Akira Uekita:** eh, do nosso contó,

**Henrique Luiz Sousa:** chamar o edit novo e o nosso front end quem é o responsável por gerar o link e mantém os endereços tudo certinho.

**Luiz Morais:** Ah,

**Henrique Luiz Sousa:** A gente só injeta o

**Luiz Morais:** boa,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** boa, boa. Isso a gente, eu até citei lá também nessa que a gente tava ventilando isso,

**Henrique Luiz Sousa:** núcleo.

**Luiz Morais:** eh, e eles pediram pra gente discutir isso à tarde, porque para eles teriam tempo que eles falaram que não conseguiram pensar nisso. Eh, o ideal é que a gente obviamente traga essas sugestões até mesmo como ineçou mesmo, porque eles não tendo tão tempo de de ver muita coisa e a gente precisa resolver nosso problema, né? Então,

  
  

### **00:15:34**

  

**Henrique Luiz Sousa:** Mhm.

**Luiz Morais:** eu acredito que esse caminho e essa solução, se eles continuarem nessa indefinição, a gente vai ter que resolver por esse caminho mesmo. Eles só pediram,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** eles só pediram pra gente levar esse assunto pro repres, viu? Mas se eles continuarem nessa, acho que vai ser vai fechar nisso aí mesmo. Agora esse ponto eh a gente tá falando de quem já usa biometria violink hoje pelo pelo antigo, a gente fazer um caminho novo eh para eles, né? Eh, uma pergunta, porque eu não tenho muito contexto essa parte. E o pessoal da esteira nova, eles usam biometria vialink?

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Teria necessidade de se preocupar?

**Gustavo Akira Uekita:** no.

**Luiz Morais:** Não. Perfeito, então tá resolvido, viu?

**Henrique Luiz Sousa:** No.

**Gustavo Akira Uekita:** Eh

**Luiz Morais:** Porque se tivesse, se tivesse alguém que usasse, aí a gente teria mais motivo para ver aquela questão semelhante a tá sendo feito com contracts,

**Gustavo Akira Uekita:** Eh

**Luiz Morais:** etc., que inclusive dá até mais trabalho do que essa que o Henrique falou, não tendo, só tendo o pessoal que ainda não migrou, esse caminho é mais curto para nós. Eu, pelo que eu já vi, eu acho que é bem viável.

  
  

### **00:16:39**

  

**Luiz Morais:** Nós só vamos, me respeito até o pedido deles, levar pro lá para ver para eles confirmar e tudo, mas eu acredito que no status que tá esse caminho vai ser o o mais viável mesmo.

**Gustavo Akira Uekita:** Só alguns pontos, tá? Eh, já a gente já fez esse estudo, na verdade, eh, tinha sido até pedido do Henrique para fazer esse estudo antes pra gente ver sobre biometria Vinking, pra gente poder importar esse o componente novo na esteira da nossa do nosso contêiner. Eh, tem alguns pontos, principalmente em relação à versão do React. A gente teria que migra do React do nosso contêiner atual.

**Luiz Morais:** Eh

**Gustavo Akira Uekita:** a gente teria que fazer algumas algumas coisas que não são tão rápidas,

**Luiz Morais:** Угуm.

**Gustavo Akira Uekita:** eh, principalmente em relação ao token, por exemplo, eles injetam o token diretamente no widget. a gente ainda, a gente não nosso frontend a gente não sabe nem o que é token direito, então a gente teria que fazer essa parte de reconhecimento, fazer a parte de refine também, parecer um refine bem novo. Então é só um adendo que você pode levar um tempinho.

**Luiz Morais:** Isso mesmo.

**Guilherme Malinski:** Boa. É, eu tô com uma dúvida aqui só para me entender,

  
  

### **00:17:49**

  

**Henrique Luiz Sousa:** О.

**Guilherme Malinski:** eh, sobre esses links, é, é mais pra gente ter o link disponível para que possa ser acessado à experiência. E por conta que a gente tem duas experiências rodando, que uma é a do CJ web e a outra 100. É isso que seria ruim pra gente manter essas esses esses dois fluxos? É isso?

**Gustavo Akira Uekita:** Eh, no na teoria, né, que tipo assim, atualmente o que que acontece? A gente tem o widget que tá em CJ web e a gente tem o nosso antigo microfrontend que tá dentro de

**Guilherme Malinski:** Tá,

**Gustavo Akira Uekita:** Trash Apps. O link tá usando o antigo,

**Guilherme Malinski:** tá,

**Gustavo Akira Uekita:** ele ainda tá usando o antigo MFE, né, o antigo microfrontend.

**Guilherme Malinski:** tá.

**Gustavo Akira Uekita:** O idar o novo, já vai usar o novo que a gente migrou e manter os dois para ir evoluindo os dois ao mesmo tempo, isso gera retrabalho, né? Por causa que a gente teria que manter aqui e aqui. A ideia do Henrique é a gente pegar esse esse cara que já tá no edit e importar aqui. Então a gente manteria os dois. A gente manteria ainda manteria os contêiner aqui, mas ainda mas estaria usando mesmo widtin CJ web.

  
  

### **00:18:58**

  

**Luiz Morais:** Isso

**Gustavo Akira Uekita:** Aí a gente estaria pensando nisso nesse

**Henrique Luiz Sousa:** Ô, ô, Gui,

**Luiz Morais:** Exato.

**Henrique Luiz Sousa:** posso roubar sua tela?

**Guilherme Malinski:** Pode, fica à vontade.

**Henrique Luiz Sousa:** É um desenhinho bem simplesinho,

**Gustavo Akira Uekita:** momento.

**Henrique Luiz Sousa:** mas só para ilustrar o que eu tô tentando fazer, tá? Eh, a gente tem hoje benefícios, né? Ele pega e ele injeta o MFE de biometria. Aí, pelo que o MFE pode estar aqui dentro, mas eu só separei para facilitar a a visualização, tá? Aqui vamos aqui em Trust é a mesma coisa, né? Então, a gente tem aqui Trush Apps, que aí vamos falar aqui via link, né? Então, a biometria via link injeto esse MFE também,

**Gustavo Akira Uekita:** Sì.

**Henrique Luiz Sousa:** mando o link pro cliente e completo a experiência. Ah, aí o que eu perguntei pro Aurélio aquele dia foi como que benefícios vai lidar com isso pra gente não manter a biometria nesses dois lugares, né? Aí o Aurélio falou: "Ah, você vai, você precisa trocar o apontamento de benefícios para começar a usar o componente que tá em CJ widget e não mais no MFE. E aí a minha proposta era a gente analisar para fazer a mesma coisa pro Trust App,

  
  

### **00:20:06**

  

**Luiz Morais:** Isso.

**Henrique Luiz Sousa:** né? Aí as mudanças que o Akira falou que tem que precisam ocorrer, a gente já vai precisar fazer por conta de benef não não,

**Luiz Morais:** Perfeito.

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** Não, não tem benefícios faz

**Henrique Luiz Sousa:** benefícios precisaria atualizar do lado deles e a gente tem que atualizar o React aqui no nosso para poder usar

**Gustavo Akira Uekita:** isso.

**Henrique Luiz Sousa:** o CJ Widget, né? Mas aí eh, pensando que a gente tá prolongando bastante, eu gostei da proposta do Luiz do Akira, acho que foi o Luiz que falou, né, de da gente quebrar eh entregáveis. Então, a primeira entrega a gente eh fecha com a disponibilização de documentoscopia e biometria no lá no CJ Widget. A segunda entrega a gente olha paraa biometria via link. a atualiza isso aí vai dar tempo de passar pelo refinamento do pessoal lá também, né, de do componente e a gente e a gente eh prioriza ela em num num próximo momento. Lembrando que ela é importante entrar para que a gente não tenha isso aqui, né? Esses essas duas caixinhas significam para nós manutenção em dois lugares. Então a gente tem que eliminar essa caixinha aqui, esse MFE aqui de de biometria,

  
  

### **00:21:23**

  

**Gustavo Akira Uekita:** Угуm.

**Henrique Luiz Sousa:** pra gente reduzir a manutenção. E aí a gente pode manter a biometria via do nosso lado. E aí, ô, ô Luís e Akira, a decisão de manter biometria via do nosso lado tá dentro do nosso time. Não, não vejo a tanta influência do time lá do do refinamento do pessoal de de orquestration lá. Não sei bem qual é o time, tá? Mas essa decisão é nossa, não é deles falar: "Ah, vocês têm que manter aqui ou vocês não têm que manter". É claro, se a gente tem,

**Luiz Morais:** Nesse fluxo,

**Henrique Luiz Sousa:** desculpa,

**Luiz Morais:** nesse fluxo.

**Henrique Luiz Sousa:** só para concluir, ô Luiz, rapidinho,

**Luiz Morais:** Ah, desculpa. M.

**Henrique Luiz Sousa:** se a gente se tiver se eles tiverem desenhado uma estrutura aqui para utilizar, claro, vamos utilizar, mas se vocês sentirem que isso aqui tá travado, que vai demorar para sair, a gente segue por esse caminho aqui e não precisamos não precisamos nem falar lá naquela, naquela agenda, nem abrir discussão com eles, entendeu? O máximo,

**Luiz Morais:** Isso nesse S.

**Henrique Luiz Sousa:** o máximo, o máximo é o Aurélio, quem quem tem opinião aqui.

  
  

### **00:22:30**

  

**Henrique Luiz Sousa:** Mas o Aurélio já, já, pelo que eu entendi, tá, tá tudo bem para ele, não faz tanta diferença. Boa. Pode falar, Luiz.

**Luiz Morais:** Boa. É isso mesmo. É nesse fluxo, principalmente nesse caminho de eh, desculpa, eu roubei a tela aqui de principalmente nesse caminho,

**Henrique Luiz Sousa:** Fica tranquilo.

**Luiz Morais:** alter nesse caminho que a gente tá falando, é dessa opção que você trouxe,

**Henrique Luiz Sousa:** No.

**Luiz Morais:** a gente não precisa falar nada com eles. É, sei que você já desenhou um desenho muito bacana aí, mas só para ilustrar esse outro fluxo aqui, ó, benefica aqui, vamos supor benefício no fluxo atual. Ele bate em TRF, biometria via link e biometria vialink bate aqui no MF e biometria. Aqui o legado. Eh, hoje tem um novo indiget de biometria. Hoje tem um novo de biometria. Ó, a sugestão do Henrique, principalmente por esse caminho aqui, a gente precisa zero falar com o pessoal do e orquestrador. Seria, seria aqui, né, Henrique, sua gestão. Benefice bate em Trash Apps, Trash Apps bate no novo

**Henrique Luiz Sousa:** Não, benefícios bate,

  
  

### **00:23:55**

  

**Luiz Morais:** interço.

**Henrique Luiz Sousa:** vai bater direto em em widget, né?

**Gustavo Akira Uekita:** É,

**Henrique Luiz Sousa:** Ah, tá.

**Gustavo Akira Uekita:** é,

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** é por causa que ele tá falando em caso de viagem que é que benefício não tem

**Henrique Luiz Sousa:** é que é benefícios não usa via.

**Luiz Morais:** Isso. Em caso de via link.

**Gustavo Akira Uekita:** viagem

**Luiz Morais:** Isso.

**Henrique Luiz Sousa:** via link,

**Luiz Morais:** Casa de via link.

**Henrique Luiz Sousa:** quem usa é auto e o time de formalização lá no

**Luiz Morais:** Então,

**Gustavo Akira Uekita:** isso.

**Luiz Morais:** esse pessoal que vem via link aqui,

**Henrique Luiz Sousa:** backoffice.

**Luiz Morais:** beleza? Benefit pode bater direto aqui em qualquer um dos dois, é tranquilo. Não precisa de orquestrador. Pessoal que bate via link, ele precisa ter um shell. Hoje nós utilizamos esse shell aqui,

**Henrique Luiz Sousa:** Mhm.

**Luiz Morais:** trs que bate diretamente no nosso microfrontend de biometria. Eles não conseguiriam bater aqui porque aqui ele não é um servidor web,

**Henrique Luiz Sousa:** Угуm.

**Luiz Morais:** então precisaria de um shell. A proposta que a gente tinha conversado, questão de ficar semelhante a contrax seria aqui ter um shell, vamos chamar de shell de trade.

  
  

### **00:24:59**

  

**Luiz Morais:** A gente pode fazer esse caminho aqui, ó.

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** Quem vem via link pode bater no shell e do shell pode ir para qualquer para aqui, pro novo, pro antigo, entendeu? E aí já já é um caminho também, seria um caminho que a gente tava falando que se não quisesse mais manter o legado, a gente poderia, né, já bater diretamente aqui. E quem usa biometria via também, eh, já usar isso daqui, aí a gente tiraria 100% legado. Acabou, acabou o uso do antigo, né?

**Henrique Luiz Sousa:** Uhum. E o trust chef Zui também poderia ser

**Luiz Morais:** seria esse caminho.

**Henrique Luiz Sousa:** eliminado.

**Luiz Morais:** E no caso Trusti, ele vai ser substituído por esse carinha aqui,

**Henrique Luiz Sousa:** O trust.

**Luiz Morais:** ó. Isso.

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** Pelo trash. É essa parte que a gente precisa considerar talvez ali o que

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** o orquestrador vão refinar, porque isso aqui envolve algumas questões arquiteturais, mas se a gente quiser utilizar por esse caminho aqui alternativo, a gente não precisa falar nada com eles. O que como é que eu posso dizer?

  
  

### **00:26:12**

  

**Luiz Morais:** do tradeoff. É porque se a gente faz esse caminho aqui,

**Henrique Luiz Sousa:** Угуm.

**Luiz Morais:** mais cedo ou mais tarde a gente vai ter que abandonar esse carinha também. Ainda vai ficar utilizando uma peça legada. Esta peça legada aqui, que ela ela inclusive a gente tem que fazer atualização de biblioteca e tudo aqui já seria o caminho 100% novo. Então seria esses dois caminhos aqui que a gente teria que escolher. Esse caminho a gente, ideal seria a gente esperar para não ter retrabalho. Se a gente quiser adiantar, a gente pode fazer o shell direto lá e depois refatorar sem problemas também é um caminho, entendeu?

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** Então se hoje à tarde no refinamento o pessoal já trouxer uma solução definitiva para esse caminho,

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** ele é o ideal porque é o caminho que não precisa mais de retrabalho no futuro. A gente não vai trabalhar com nenhuma peça legada.

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** Então, por isso vale a pena a gente escutar eles hoje. Mas se aqui continuar com essa indefinição, aí a gente avalia se ou é melhor a gente usar aqui com risco de refatoração, mas a gente não usar mais nada alegado, é um tradeof, ou se aqui o risco de refaturação for grande, faz sentido a gente continuar por esse caminho aqui, entendeu?

  
  

### **00:27:18**

  

**Henrique Luiz Sousa:** Legal. Boa,

**Luiz Morais:** ideal a gente tomar essa,

**Henrique Luiz Sousa:** boa.

**Luiz Morais:** a gente observar hoje o refinamento deles para tomar essa decisão, porque eh é bem esse ponto mesmo, se a gente usa esse caminho ou esse

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** caminho.

**Henrique Luiz Sousa:** Legal. Beleza. Me adiciona também no refinamento, por

**Luiz Morais:** Boa,

**Henrique Luiz Sousa:** favor.

**Luiz Morais:** boa.

**Guilherme Malinski:** Boa. Acho que ficou claro aqui para mim agora, tá? Eu vou puxar aqui a tela de novo, só pra gente conseguir tocar a planin aqui. E aí eu coloquei aqui,

**Henrique Luiz Sousa:** Ora

**Guilherme Malinski:** tá? ele na frente aqui. Biometria via link que eu coloquei um fluxo aqui, foi da maneira que eu entendi. Hoje a gente tem dois aí a gente teria um fluxo só fazendo algum dos mecanismos que a gente viu na tela ali, ou que o Luiz falou que a gente cria um shell ali, ele aponta aqui pro pro nosso pra nossa esteira de biometria que vai tá lá em Widgets ou segue a do Henrique lá que bate em Trust Apps, Trust Apps mira lá pro Mas daí depois a gente vê certinho, beleza?

  
  

### **00:28:11**

  

**Guilherme Malinski:** Então aí só para

**Henrique Luiz Sousa:** Só só, ô Gui, só um último último comentário.

**Guilherme Malinski:** falar

**Henrique Luiz Sousa:** O melhor caminho é o que o Luiz mostrou ali, tá? Passando pelo pelo shell do CJ Widget.

**Guilherme Malinski:** boa.

**Henrique Luiz Sousa:** Eh,

**Luiz Morais:** Isso

**Henrique Luiz Sousa:** eu só eu só viria pelo caminho que eu comentei se seguir bloqueado lá, que é o que eu tinha comentado. Se se tiver bloqueado lá ainda,

**Luiz Morais:** aí

**Henrique Luiz Sousa:** eu não gostaria de deixar isso travando a gente, porque eh ficar com duplicidade do nosso lado é ruim.

**Luiz Morais:** perfeito.

**Henrique Luiz Sousa:** Então, para não ter a duplicidade,

**Luiz Morais:** Uhum.

**Henrique Luiz Sousa:** eu prefiro ter um um trabalhinho a mais ali depois fazendo a troca do dos shells.

**Luiz Morais:** Hum.

**Henrique Luiz Sousa:** Mas vamos vamos ver como é que sai lá de as definições. E aí a gente pode até considerar fazer um innerce, já que a gente já ia mexer nisso do nosso lado, a gente mexe do lado de lá também.

**Luiz Morais:** Perfeito, perfeito. Só um último adendo. Esse melhor caminho a gente tem essa dependência do pessoal de

**Henrique Luiz Sousa:** Поum.

  
  

### **00:29:03**

  

**Luiz Morais:** de Crist lá.

**Gustavo Akira Uekita:** M.

**Luiz Morais:** Eh, então é é esse ponto que hoje à tarde tendo esclarecido ou não, que vai nos apontar o melhor caminho para para o momento, né? Mas esse caminho ainda vai ser o melhor caminho pro futuro.

**Gustavo Akira Uekita:** Eu

**Henrique Luiz Sousa:** Boa. Vamos lá. Pode seguir, Gu. Desculpa, tumultuar mais um pouquinho aí.

**Guilherme Malinski:** Imagina, pô. Tranquilão. Boa. Eh, aí, só para mim finalizar essas primeiras aqui, essa de renda aqui, você acha que leva mais quanto tempo, Aquila, para finalizar os ajustes ali e a gente liberar essa tesque aqui?

**Gustavo Akira Uekita:** tô finalizando os últimos ajustes. Tô vendo também qual cobo a questão do footer que desaparece no mobile,

**Guilherme Malinski:** Tá,

**Gustavo Akira Uekita:** mas eu acho que no máximo até quarta tá tudo pronto.

**Guilherme Malinski:** beleza. Então, fechou aí do backofice, decisões assistidas lá, Luiz, tinha duas tarefas ali com você, duas em code review e uma lá. Como que

**Luiz Morais:** Eh,

**Guilherme Malinski:** tá?

**Luiz Morais:** mas aquelas tarefas elas não são impeditivas.

  
  

### **00:29:57**

  

**Luiz Morais:** Na verdade, uma só que a questão do tá faltando, já tem dois aprovos, faltou um, que é a questão da nota ficar opcional, mas o pessoal libera já. E tem outras duas que é mais uma questão quase cosmética que o pessoal tava pedindo umas melhoriazinhas, porque quando entrou mais um contexto fez sentido fazer uma pequena refatoraçãozinha arquitetural, mas é algo que a gente pode vai subir hoje sem isso ou pode subir hoje sem isso, não depende,

**Guilherme Malinski:** Não, perfeito.

**Luiz Morais:** tá?

**Guilherme Malinski:** É mais para mim organizar aqui aonde que a gente tá mexendo, tá? Porque o que eu considero entregue aqui é a gente não olhar mais pro tema, tá? Então se a gente ainda tá tocando, acho que vale deixar o esforço ali, só para não a gente não acabar se embolando quando pegar outra testa.

**Luiz Morais:** Boa, boa.

**Guilherme Malinski:** Beleza?

**Luiz Morais:** Então, esforço tem.

**Guilherme Malinski:** Tá

**Luiz Morais:** Então, e tem outro também que eu tô tirando um filtro que tinha mais,

**Guilherme Malinski:** bom.

**Luiz Morais:** tinha um filtro comprovante de renda e outro filtro renda. Tinha um artigo lá,

**Guilherme Malinski:** Certo.

**Luiz Morais:** mas é só não que tá finalizado aí,

  
  

### **00:30:51**

  

**Guilherme Malinski:** Mas você acha que essa semana finaliza tudo isso ou não?

**Luiz Morais:** é só esperar o review,

**Guilherme Malinski:** Boa.

**Luiz Morais:** viu?

**Guilherme Malinski:** Fechou. Então, beleza. Aí, galera, assim que a gente finaliza qualquer uma dessas aqui, a gente já pode puxar o que falta ali para migrar de paraitometria, documentoscopia, que são os testes ali que a gente vai precisar fazer nas duas jornadas, tá? Fala aí,

**Luiz Morais:** Gui, antes de você ir pro outro assunto,

**Guilherme Malinski:** Luiz.

**Luiz Morais:** pedir desculpa aqui que eu lembrei de algo que a questão dos motivos, lembra que tinha colocado uma lista de preenchimento automático,

**Guilherme Malinski:** Sim.

**Luiz Morais:** depois eh o pessoal encontrou alguma inviabilidade lá por questão do refluxo e voltou tudo para outros. Então, a gente vai precisar de um esforço aí sobre voltar,

**Guilherme Malinski:** Sì.

**Luiz Morais:** ficar com preenchimento automático. E eles trouxeram algo além do protótipo que é esse preenchimento automático que antes estaria estático, ele vai passar a ser dinâmico também, o que vai acrescenta mais umas duas tarefas de integração com head points.

**Guilherme Malinski:** Calma aí.

**Luiz Morais:** Então tem um esforçozinho,

  
  

### **00:31:51**

  

**Guilherme Malinski:** Não entendi. Não entendi.

**Luiz Morais:** tem já tão trabalhando isso,

**Guilherme Malinski:** Eles querem voltar os motivos.

**Luiz Morais:** começaram hoje.

**Guilherme Malinski:** E aí?

**Luiz Morais:** Mas é para próxima releas.

**Guilherme Malinski:** Mas aí a tesque é nossa aqui já.

**Luiz Morais:** Nós temos duas tesques de integração aos end points que eles vão criar. Ou seja, eu falei que não tinha esforço, mas tem esse outro esforço aí pouquinho.

**Guilherme Malinski:** Tá, eu vou, cara, eu não sei, ô Luiz, eu queria separar, mano. Eu queria finalizar primeiro essa primeira entrega com outros. Deixa assim, eu vou falar com eles lá hoje à tarde para ver em que momento a gente vai puxar para incluir os motivos de novo,

**Luiz Morais:** Boa,

**Guilherme Malinski:** senão vai ficar um épico gigantesco esse daqui do Black Ops,

**Luiz Morais:** perfeito. Mas poderia criar como outro época aí de melhoria,

**Guilherme Malinski:** tá?

**Luiz Morais:** talvez, né?

**Guilherme Malinski:** Já com os motivos prontos no backoffice, tudo bem certinho, porque já vai liberar com motivo.

**Gustavo Akira Uekita:** Ja.

**Guilherme Malinski:** Aí a galera voltou atrás lá para botar o outro.

**Luiz Morais:** Não, esse primeiro release vai ser só com

  
  

### **00:32:52**

  

**Guilherme Malinski:** Não. Sim, mas é isso que eu tô falando.

**Luiz Morais:** outros.

**Guilherme Malinski:** Gera retrabalho pra gente puxar e adaptar de novo para exibir aquela lista o motivo devolver lá preenchido automaticamente, entendeu? A gente vai ter que puxar de novo a tesque agora, entendeu? Eu falei pra galera antes lá pra gente.

**Luiz Morais:** Mas de toda forma não tem como subir sem outro nesse primeiro release.

**Guilherme Malinski:** Não. Sim, Luiz. Eu só tô com o outros, na verdade, ele é uma decisão nossa, porque quem vai atuar lá é um analista, ele poderia colocar qualquer motivo e esse motivo virar um fallback paraa esteira antiga, que é o que eles estão tomando de decisão de negócio. Só que eles só que eles decidiram mexer no na tabela de motivos. Se qualquer motivo dali virasse para um paback, seria a mesma coisa do outro, só que daí não teria impeditivo aqui do nosso lado depois para adaptar, entendeu? Só que agora a gente vai ter que mexer para adaptar a lista de novo lá.

**Erika Miwa Takahama:** é que é que a própria lista de motivos não tava pronta. Eh,

**Luiz Morais:** Isso.

**Erika Miwa Takahama:** por isso que não deu para fazer esse essa puxada.

  
  

### **00:33:45**

  

**Guilherme Malinski:** Ah, entendi.

**Luiz Morais:** Exato. E aí no caso você pode considerar um novo app.

**Guilherme Malinski:** Entendi.

**Luiz Morais:** Inclusive eu recomendo colocar o novo appra vez isso daí, senão vai ficar a gente criando teste nova de de mais, entendeu? Outra coisa, se você puder já olhar essa planilha que eles criaram,

**Guilherme Malinski:** Beleza.

**Luiz Morais:** porque tem muita coisa nova, e aí tenta ver a questão de como fica renda fixa, renda variável lá, viu? Outros novos motivos.

**Guilherme Malinski:** Tá beleza. Anotei aqui para não esquecer. Fechou. Boa. Beleza. Aí uma vez que a gente termina esses dois, a gente vem aqui para olhar, para migrar, para o ID se finalizar o que falta ali, tá? de biometria e documentoscopia, que são os testes ali. E aí, galera, as próximas tarefas que a gente tem aqui, a gente tem de implementar o OCR lá da Certa. O Luiz, o Henrique conseguiu fazer ali o back test com o pessoal da Certa, já mandou ali os resultados na tradude. E aí eu vou só dar uma cobradinha ali na Bruna para ver se ela conseguiu fazer uma análise ali sobre esse esse back test que a gente fez para ver se faz sentido ou não contratar a certa nesse momento pra gente já começar a implementar um fluxo automático na esteira de residência e renda ali, tá bom?

  
  

### **00:34:59**

  

**Guilherme Malinski:** porque é muito, muito ganho ali pra gente. E depois que a gente implementa esse OCR, vai ter uma alguma outra atividade em algum outro canto aqui desse roadmap que eu tô planejando, que vai ser para puxar o OCR com a IA do time de renda que ele já tem criada lá, tá? Eu não sei como que vai funcionar isso. Eu tô começando algumas conversas agora para começar a entender e aí eu vou incluir o Henrique para me apoiar ali para me ajudar, porque eles parece que tem uma IA que já extrai alguns dados ali de um comprovante de renda lá no time de renda, tá? Então a gente fazer bem que um AB ali com que a CERTA tá devolvendo versus o que a IA de renda tá trazendo, mas só ia funcionar paraa renda essa IA por enquanto, mas só trazendo um pouco de visão ali,

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** tá?

**Henrique Luiz Sousa:** É o time de é lá do time do Flávio.

**Guilherme Malinski:** Isso, ele mesmo.

**Henrique Luiz Sousa:** Ah,

**Guilherme Malinski:** Isso é,

**Henrique Luiz Sousa:** você tinha marcado alguma agenda com ele já?

**Guilherme Malinski:** eu não marquei ainda,

**Henrique Luiz Sousa:** Porque eu não

**Guilherme Malinski:** eu só falei com ele aqui no slack para ele me indicar as principais pessoas da lá ele me mandou e aí agora eu consigo

  
  

### **00:35:50**

  

**Henrique Luiz Sousa:** eh Aham.

**Guilherme Malinski:** marcar já.

**Henrique Luiz Sousa:** Cara, eu acabei de antes de você falar que eu marquei uma agenda com ele hoje às às

**Guilherme Malinski:** Ten então.

**Henrique Luiz Sousa:** 4:30, a gente pode até aproveitar ela, já adiciona mais pessoas aí. Vamos ver o que que eles usam

**Guilherme Malinski:** Boa. Fechou. Eu vou incluir aqui as as pessoas que ele me mandou,

**Henrique Luiz Sousa:** lá.

**Guilherme Malinski:** que são a galera que tá mexendo com a IA, que criou lá no time dele, porque é do time dele essa IA, né? Não foi o time de AI Factory que mexeu,

**Henrique Luiz Sousa:** Top.

**Guilherme Malinski:** parece.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** E aí a gente já pode falar juntos lá.

**Henrique Luiz Sousa:** Boa. Ah.

**Guilherme Malinski:** Beleza, boa. Valeu, Henrique. Aí depois que a gente implementou o CR da certa que a gente vai ver se é viável, né? Só vou cobrar a Bruna ali. A gente vai precisar separar as políticas de biometria e documentoscopia. O Henrique também já me ajudou, já puxou um papo aqui para amanhã pra gente falar sobre isso aqui, porque isso daqui vai viabilizar esse outro fluxo aqui que é o de decisões assistidas lá de biometria e documentoscopia.

  
  

### **00:36:43**

  

**Guilherme Malinski:** Uma vez que a gente tem a política separada e a consulta do resultado dentro de trusth, a gente consegue criar uma tarefa lá no backoffice para elas, tá? Uma vez que dá um gray zone, que dá um fonte indisponível e a gente não quer que o usuário fique parado na esteira, a gente pode fazer uma tarefa assistida para isso, tá? Aqui eu só vou refinar um pouco mais a estratégia lá com os times de como que eles querem, só para não desalinhar do entregável deles. Mas é isso, tá? Aí a gente teria aqui também a solução adicional de documentoscopia da certa, que era pra gente ter puxado em Q2, não deu muita entrega. Agora a gente puxa ela aqui em Q3, tá? Para poder ter a segunda jornada de documentoscopia. Aqui não tem nenhum impeditivo do nosso lado. A Érica já me ajudou na criação das telas. Eu só vou revisar com ela amanhã para ver se tem algum outro ponto para de aprendizado das novas telas que a gente criou para incluir lá também, que a gente fez muito legal as telinhas de renda e residência. E se não tiver nada nenhum ajuste, ela já tá pronta ali também. A gente só organiza quando que vai puxar ali para ter essa esse segundo, fala fallback, mas essa segunda solução ali mesmo paraa documentoscopia, tá?

  
  

### **00:37:50**

  

**Guilherme Malinski:** Outro tema que é muito importante que é adicionar esse cada único em todas as jornadas ali que a gente tem a Serasa, né? E principalmente falando de app, né? Recuperação de conta, o topup ali também, porque caso a Serasa venha desligar algum serviço ali, a gente já tenha único como fallback nessas esteiras também, tá? E aí, da mesma forma que a gente já vai mexer lá no app para trocar SDK, incluir uma nova, a gente já aproveita e atualiza esse DK da para SDK unificada lá no app também, beleza? já faz um blocão ali de entregas do app para aproveitar que já tá mexendo lá. Aí eu tinha colocado esse épico aqui que é do backofice para anexo de documento, mas eu vou tentar separar ele porque além disso que a gente fez paraa decisão assistida, eu acredito que pro consultor anexiar um documento de identidade lá no backoffice, isso falando em consultor que tá em contato com o cliente pegando um documento via WhatsApp, eu acho que vai ser do nosso time, tá? Eu só tô entendendo lá como que eles estão se dividindo para isso, porque se sobrar pra gente, eu já consegui prever um pouco do esforço aqui para começar a criar isso, tá?

  
  

### **00:38:56**

  

**Guilherme Malinski:** Mas eu tô dando algumas sugestões para eles lá também para alinhar esse fluxo aqui, tá? Então, se tem o campo para anexar e for anexado, eles podem pedir uma validação daquele documento já diretamente pela nossa pelos nossos end points aqui, que pede a validação lá na CERASA ou, enfim. do documento de identidade anexado, né? E aí paraa renda e residência pode ter a mesma coisa ali pro fluxo da certa também. Aí eu só tô dividindo aí com eles por enquanto. E depois tem aqui acho que a última tarefa que tem aqui planejada fora. Eu deixei um espacinho sobrando porque tem algumas coisas que eu preciso fazer discovery aqui ainda aqui embaixo para ver se a gente vai conseguir encaixar que é muito legal. Principalmente essa daqui da base da Celas e da Único. A partir de uma biometria que o cliente faz, a gente consegue reaproveitar o documento de identidade dele. Então não precisaria ter a fase de documentoscopia caso ele já passasse aqui nesse fluxo, tá? Que daí pra galera de alta isso daqui é um motivo muito bom ali de festa, de comemoração, porque quanto menos documentos você pede para um cliente ali, maior é a conversão dele na esteira, tá?

  
  

### **00:40:03**

  

**Guilherme Malinski:** Então aqui é, a gente nunca falou antes de isenção de documentoscopia e essa iniciativa é uma que vai viabilizar isso, tá bom? Mas eu tô ten que entender aqui ainda se legal e compliqu próximas semanas já. Beleza? E a última que tem aqui do World Map que eu tinha comentado que é da meiometria um para um transacional lá pro consignado, que hoje não tem, tá? Hoje já existe para auto, para autofim, acho que para home também já existe alguma coisa, mas para consignado ainda a gente não tem. E existe oportunidade aqui também para economizar o custo lá com biometria cadastral para ser a transacional a partir de uma mesma face, né? E lá a galera tende a pedir mais, né? Mais o mais o produto do benefício tende a vir a mesma pessoa pedindo mais de uma vez lá também. Então aqui tem um baita de um ganho também. Beleza? Bom, galera, é isso. Acho que só pra gente se organizar aqui na dessas primeiras semanas. Uma vez que finaliza aqui um desses dois, a gente já olha aqui para finalizar a migração. Enquanto a gente tá finalizando e olhando pra migração, a gente já tá puxando esse papo aqui da separação das políticas, tá?

  
  

### **00:41:08**

  

**Guilherme Malinski:** Para poder refinar o que que o time vai precisar fazer. A gente tem um papo amanhã e o dos OCR aqui também, tá? A gente tá vendo lá com a Bruna como que a gente pode ver o do OCR aqui também para já poder antecipar e já deixar tesque pronto para vocês puxarem, tá?

**Henrique Luiz Sousa:** Boa. Eh, ô, ô, Gui, só um ponto. O Thigo já comentou que ele tá disponível, né? Aí, eh, acho que vale ajudar o Luís e o Akira. Não sei se vocês veem também algum ponto que ele pode entrar junto para atuar ou a gente já poderia olhar para alguma coisa para ele puxar aqui do nosso roadmap.

**Gustavo Akira Uekita:** Da minha parte,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** eu acho que é melhor já puxar outra parte do map. Eu tô fazendo ajustes mais finos, último ajuste fino aqui. Depois eu só tô esperando alconder sobre o

**Henrique Luiz Sousa:** Que que você

**Gustavo Akira Uekita:** fúter.

**Luiz Morais:** também já ia pedir,

**Henrique Luiz Sousa:** acha?

**Luiz Morais:** já ia pedir outra demanda para mim, que eu tô já visualizando que talvez até a próxima deles já fique liberado aqui.

**Henrique Luiz Sousa:** Tá.

  
  

### **00:42:11**

  

**Henrique Luiz Sousa:** Ah, você para você, eu diria então para para fechar a migração de biometria e documentoscopia, tá? Aí você vê a atuação conjunta, dá para vocês dois atuarem junto ou a gente puxa outra coisa pro pro

**Luiz Morais:** Vamos lá.

**Henrique Luiz Sousa:** Thiago?

**Luiz Morais:** Eh, tô hoje no teste de produção de documentoscopia. Já fizemos de biometria. Fora isso,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** tem dashboards e documentação. Isso dá para paralelizar. Inclusive dashboard de documentação é o que talvez leve dois dias ou mais. Então ainda dá para encaixar os dois.

**Henrique Luiz Sousa:** Tá bom? Então vocês podem, a, acho que você, eh, faz sentido vocês já paralelizarem isso para,

**Thiago Lobo Da Silva:** Ups.

**Henrique Luiz Sousa:** para fechar essa entrega e acredito que até concluir essa essa migração, a gente já tenha desbloqueado os outros pontos que estão por aqui. Concorda, Gui?

**Guilherme Malinski:** Concordo sim. Pode ser tranquilo. Eh, aí eu vou ver só esse daqui do motivos para dado que o Luiz trouxe que teria o ajuste para depois implementá-los aqui,

**Henrique Luiz Sousa:** Tá

**Guilherme Malinski:** eu só vou ver aqui para já tentar trazer ele mais cedo,

  
  

### **00:43:21**

  

**Henrique Luiz Sousa:** bom.

**Guilherme Malinski:** porque como ele já tá mais claro ali do que que vai precisar fazer, só dividi o entregável, né?

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** outra entregável aqui pro pro backoffice, pra decisão assistida, mas daí a gente já puxa ele na sequência ali para dar um pouco mais de tempo aqui pra gente fechar esses temas aqui, tá?

**Henrique Luiz Sousa:** Beleza. Eh, ô Gui,

**Guilherme Malinski:** Deixa falar.

**Henrique Luiz Sousa:** talvez a implementação do OCR ainda fique bloqueado por um tempinho

**Guilherme Malinski:** É, tá.

**Henrique Luiz Sousa:** e a a separação das políticas, ela vai depender bastante do time de motores. É, mas aí eu não sei, a gente a gente aí pergunta pro pro time, né? A gente tem alterações do nosso lado ou que a gente fez aquele end point de chamada de política já contemplaria chamar uma outra política também paraa biometria?

**Gustavo Akira Uekita:** a gente teria que adicionar outros end points para biometria,

**Henrique Luiz Sousa:** Ah,

**Gustavo Akira Uekita:** por exemplo. Documoscopia digital,

**Henrique Luiz Sousa:** tá bom.

**Gustavo Akira Uekita:** se a gente precisar, por exemplo, se a gente precisar mandar documentoscopia digital,

**Henrique Luiz Sousa:** Tá.

**Gustavo Akira Uekita:** a manager em si, eu acho que a gente só teria que adicionar a o Power ID, né, que a gente já tá fazendo separação por tipo de grupo, né, por grupo de documento.

  
  

### **00:44:37**

  

**Gustavo Akira Uekita:** Então só você precisaria saber qual é o ID da política pra gente chamar política. Então é de documentos cup manager seria menos

**Henrique Luiz Sousa:** Tá?

**Gustavo Akira Uekita:** trabalho.

**Henrique Luiz Sousa:** Então, ainda tem uma adaptação do nosso lado, mas o ideal seria que a gente já tivesse as políticas prontas para não ter retrabalho, né? Tá bom? E aí depois disso, o que que a gente pode puxar que já tá definido ali que não bloquearia o time? A a talvez a documentoscopia adicional.

**Guilherme Malinski:** É porque vai, além da criação das telas aqui, a gente pode finalizar essa parte da backend aqui, né? Que esse aqui eu vou até mudar o nome, mas a gente vai ter que mexer ali. O o o Gut me mandado, acho que é document app depois tem que mexer em alguma coisa desse orquestrador aqui também para documentoscopia. Então a gente tem que ajustar esse backend para depois puxar as telas aqui.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Então acho que dá também.

**Gustavo Akira Uekita:** Eh,

**Henrique Luiz Sousa:** Acho que dá para fazer os dois. Não dá.

**Guilherme Malinski:** Dá, dá sim.

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** Tô tô só separando para porque as duas atividades, entendeu?

  
  

### **00:45:48**

  

**Henrique Luiz Sousa:** Ah,

**Guilherme Malinski:** Aí tem essa do back end aqui e tem a das telas aqui também para fazer.

**Henrique Luiz Sousa:** tá bom.

**Guilherme Malinski:** Elas já estão prontas, né? Acho que só amanhã eu só eu consigo até refinar com a Érica amanhã se tem alguma coisa adicional para fazer nas telas

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** ali, mas a gente já tinha feito junto as telinhas de documentoscopia e eu acho que já dá pra

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** gente puxar ela assim,

**Henrique Luiz Sousa:** Tá bom.

**Guilherme Malinski:** tá?

**Henrique Luiz Sousa:** Então, beleza. Eh, uma outra sugestão, pô, eh, colocar nas caixinhas uma outra cor para quem para porque já tá em andamento.

**Guilherme Malinski:** Ah, é beleza.

**Luiz Morais:** Boa.

**Henrique Luiz Sousa:** Boa, mas boa. Tá bom. Então, assim que a gente fechar a migração ali de documentoscopia e biometria para CJ CJ WID, a gente pode, se não tiver desbloqueado alguma das outras que são importantes, a gente já pode olhar paraa solução adicional de documentoscopia. E aí a gente quebra em épicos, né? A gente pode ter um épico pro de fronte, um épico para fazer aquela questão do orquestrador e tudo mais, orquestrador e limita limite de cota ou e alguma alguma outra modificação de de back end.

  
  

### **00:46:53**

  

**Guilherme Malinski:** Boa. Vou fazer essa reorganização aqui do que a gente falou agora.

**Gustavo Akira Uekita:** Ja.

**Guilherme Malinski:** V entender esse daqui do motivos também onde que ele vai entrar. E aí até até amanhã na próxima dele ali eu já consigo dar um um detalhe melhor ali rapidinho, tá?

**Luiz Morais:** Tá, já que tu falou um friso rápido,

**Gustavo Akira Uekita:** M.

**Luiz Morais:** eh, quando o pessoal apresentou a planilha, eu perguntei onde ficaria essa separação de renda e residência. Eles falaram que não contempla ainda, aí é bom você dar uma questão sobre isso, viu? Porque eles até criaram um grupo e um tipo, só que apesar de parecer são coisas diferentes. Essa questão de motivo de renda, motivo de residência e não tem nada que contemple isso ainda na

**Henrique Luiz Sousa:** Mas aí

**Guilherme Malinski:** residência ou renda fixa e renda variável.

**Luiz Morais:** planilha. Desculpem, me perdoe, me perdoe. Pixel variável.

**Guilherme Malinski:** É porque a renda ela seria avaliada sobre eh ela não vai ter diferenciação no backoffice mesmo.

**Henrique Luiz Sousa:** no

**Guilherme Malinski:** É isso? Ela vai ser sempre a renda fixa e a renda variável em um único backofice lá, em em uma única atividade.

  
  

### **00:47:48**

  

**Guilherme Malinski:** E aí vai ter uma lista de motivos pros dois dentro do mesmo do mesmo documento de renda.

**Henrique Luiz Sousa:** mesmo motivo.

**Luiz Morais:** Isso, isso.

**Henrique Luiz Sousa:** Não.

**Guilherme Malinski:** Isso

**Luiz Morais:** Mas lembra que você pediu para fazer uma separação lá?

**Erika Miwa Takahama:** Não.

**Luiz Morais:** Renda fixa. Aí os motivos de renda fixa,

**Guilherme Malinski:** sim.

**Luiz Morais:** renda variável, os motivos de renda variável.

**Guilherme Malinski:** Isso. Mas dentro do mesmo documento,

**Luiz Morais:** Eh,

**Guilherme Malinski:** né?

**Luiz Morais:** isso dentro do mesmo documento. Aí a planilha tá ignorando totalmente isso daí,

**Guilherme Malinski:** Isso não não tá sendo que planilha?

**Luiz Morais:** mas só dar uma olhadinha.

**Guilherme Malinski:** Eu não sei que planilha que é essa aí no

**Luiz Morais:** Planilha de planilha de motivos de steps.

**Guilherme Malinski:** sheets.

**Luiz Morais:** Isso pé de pessoal lá do de orquestrador que eles criaram essa planilha nova, apresentaram hoje, entendeu?

**Guilherme Malinski:** Tá,

**Luiz Morais:** Criaram, não mudaram.

**Guilherme Malinski:** eu preciso entrar nessas reuniões aí que foi na dele de orquestração. Isso. Que reunião que foi essa?

**Luiz Morais:** Isso,

**Guilherme Malinski:** Tá beleza.

**Luiz Morais:** isso.

**Guilherme Malinski:** As próximas eu vou entrar aqui, daí eu vou vou, mas eu vou perguntar hoje aqui para entender. Boa.

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Fechou então galera,

**Gustavo Akira Uekita:** Boa galera.

**Guilherme Malinski:** valeu. Boa semana aí.

**Luiz Morais:** Valeu,

**Gustavo Akira Uekita:** Pessoal,

**Luiz Morais:** pessoal.

**Henrique Luiz Sousa:** Valeu,

**Gustavo Akira Uekita:** boa semana.

**Henrique Luiz Sousa:** gente.

  
  

### **A transcrição foi encerrada após 00:49:03**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr