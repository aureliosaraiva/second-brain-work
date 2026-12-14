# ð Observações  

 25 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjAzMjVUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.l7u32hd25gjt) 

  

### Resumo

O progresso do projeto CAF está em testes, com foco na correção de lógica, em meio à preparação para a Ped Planning do Q2 e discussão do design de anexos de documentos.  
  
**Status do Projeto CAF**  
A equipe está focada na correção de erros de lógica nos testes do projeto CAF, aguardando a liberação de credenciais de acesso para iniciar a primeira fase completa de testes. Luiz Morais finalizou ajustes no endpoint de callback da BR Scan no CAF e espera concluir as pendências relacionadas até o fim do dia.  
  
**Planejamento e Documentação**  
O grupo se prepara para a Ped Planning do Q2, antecipando um evento caótico devido ao grande número de 400 participantes. Gustavo Akira Uekita possui duas documentações em validação e Thiago Lobo Da Silva realizou testes para o serviço de registro de documentos na CAF.  
  
**Decisão de Design CAF**  
Foi discutida a implementação própria de telas de anexo de documentos para maior controle da interface, evitando o microfrontend limitado da Serasa. A equipe decidiu prosseguir com a implementação própria para o upload de documentos, focando na melhor experiência do usuário.

### Detalhes

  - **Sintomas de Sinusite e Instalação de Vacina**: Thiago Lobo Da Silva comentou sobre a dificuldade com o tempo seco e sintomas de sinusite, mencionando a dor no rosto e a pressão. Gustavo Akira Uekita também compartilhou que teve sinusite e mencionou que viu notícias sobre uma vacina para essa condição, o que considerou uma "mão na roda" ([00:00:00](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.vsgzerept0ca)).
  - **Progresso do Projeto CAF e Fases de Teste**: Gustavo Akira Uekita está testando o projeto CAF, encontrando alguns problemas, principalmente erros de lógica, como um parâmetro esquecido em \`document\` ([00:00:00](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.vsgzerept0ca)). Eles estão verificando os últimos detalhes de token para realizar a primeira fase completa de testes (\*testing stage\*) e aguardando a liberação de acesso da Bruna para criar credenciais na CAF. O próximo passo após os testes será a fase de produção (\*testem prod\*), seguida da entrega ([00:06:05](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.qeztr38tv2gj)).
  - **\*\*Discussão sobre Q2 e \*Ped Planning\*\*\***: O grupo está se preparando para a \*Ped Planning\* agendada para amanhã, onde será discutido o Q2, e antecipam que será um evento caótico devido ao grande número de pessoas envolvidas, estimando cerca de 400 participantes ([00:06:05](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.qeztr38tv2gj)). Luiz Morais e Thiago Lobo Da Silva acham que será "meio tenso" e difícil de entender o que está acontecendo ([00:07:15](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.3xjzbf1v9uqf)).
  - **Atualização de Status de Luiz Morais**: Luiz Morais está trabalhando no ajuste do \*endpoint\* de \*callback\* da BR Scan no CAF, e já implementou a funcionalidade localmente. Eles estão dedicando mais tempo a essa tarefa de três pontos devido à necessidade de revisar documentações e códigos, mas esperam finalizá-la até o final do dia ([00:08:17](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.g2y5zcm7ovmr)). Luiz Morais também mencionou ter finalizado uma tarefa de configuração no cartão, que já está em revisão ([00:09:36](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.7p6tgfrypl0n)).
  - **Atualização de Status de Gustavo Akira Uekita**: Gustavo Akira Uekita tem duas documentações na fase de validação e solicitou que o pessoal verificasse quando tiverem tempo ([00:09:36](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.7p6tgfrypl0n)). Eles puxaram os testes em \*staging\* e estão encontrando alguns erros, o que resultará na abertura de \*pull requests\*. A finalização dos testes e o acesso aos tokens e credenciais dependem da liberação de acesso ao portal da CAF por Bruna ([00:11:03](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.ccp0hflomuv6)).
  - **Atualização de Status de Guilherme Malinski e Thiago Lobo Da Silva**: Guilherme Malinski se designou para a documentação de produto da CAF, mas ainda não começou a trabalhar nela. Thiago Lobo Da Silva abriu um \*PR\* e realizou testes para a implementação do serviço de registro de documentos (\*register document servory\*) na CAF. Thiago Lobo Da Silva agradeceu a Gustavo Akira Uekita pelos testes em \*staging\* e produção, observando que os problemas encontrados não estavam relacionados à tarefa deles ([00:11:03](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.ccp0hflomuv6)).
  - **Definição de Design para Anexo de Documentos no CAF**: O grupo discutiu o design da interface para anexar documentos na CAF, levantado por Guilherme Malinski, que perguntou se poderiam usar o formato apresentado por Erika Miwa Takahama no Figma. Erika Miwa Takahama compartilhou telas em rascunho (\*wip\*), focando no ponto de anexar documentos, que envolve um microfrontend da Serasa que pode ter limitações de customização ([00:12:26](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.d0ohk6ehd68l)). Guilherme Malinski sugeriu que o time pudesse desenvolver suas próprias telas de anexo, em vez de usar o microfrontend da Serasa, que é considerado visualmente indesejável e pouco flexível ([00:13:47](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.xvfhxluhr5h8)).
  - **Discussão sobre Implementação Própria vs. Microfrontend do CAF**: O grupo debateu se deveriam implementar suas próprias telas de upload de documentos, o que permitiria maior controle sobre a interface e experiência do usuário, ou usar o microfrontend existente do CAF/Serasa ([00:14:55](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.7cldztgf9a9j)). Gustavo Akira Uekita afirmou que não há problema em seguir com o esquema próprio de \*verify guy\*. Confirmou-se que o OCR será executado tanto para renda quanto para residência ([00:15:56](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.t8d77469tcrn)).
  - **Impactos da Customização Própria de Telas**: O principal impacto de desenvolver telas próprias para \*upload\* de documentos seria o aumento do tempo de desenvolvimento, pois a lógica de anexar e selecionar documentos já está pronta na CAF ([00:16:55](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.8aeygy1jdl0x)). Luiz Morais e Erika Miwa Takahama notaram que a customização do SDK da CAF é limitada a cores e mensagens, e não à estrutura ([00:18:06](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.xyo09a3dsj5c)).
  - **Estratégia de Implementação e Priorização da Experiência CAF**: Luiz Morais sugeriu que o esforço extra da customização própria poderia resultar em um projeto muito grande, e propôs dividir a entrega em duas fases: primeiro, entregar a experiência de \*upload\* da CAF, que é mais rápida, e depois criar um épico para customizar a interface ([00:18:06](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.xyo09a3dsj5c)). Gustavo Akira Uekita concordou que isso é totalmente viável, mas a decisão final dependeria da importância da experiência customizada para o cliente ([00:19:23](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.47lxc0zdebxw)).
  - **Próximos Passos para a Decisão de Customização**: Erika Miwa Takahama se comprometeu a finalizar o estudo sobre a customização das telas próprias, que pode oferecer ganhos como melhor orientação ao usuário sobre como anexar arquivos ([00:20:43](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.nguvxzoh4tpl)). A equipe discutiu que, ao finalizar o estudo, será possível analisar melhor a complexidade da customização e decidir se farão a quebra da entrega ou se puxarão os ajustes customizáveis de uma vez ([00:22:02](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.bkqod37wbcc1)). Guilherme Malinski sugeriu que Erika Miwa Takahama explorasse também o microfrontend existente da Serasa, pois seu uso imediato evitaria atrasos na entrega de renda e residência ([00:22:02](https://docs.google.com/document/d/1h0WkYHLJCC_PL0_bBQVTPlZOLDFOEKpCYcptxnQaHPM/edit?ouid=108913238464406425154#heading=h.bkqod37wbcc1)).

### Próximas etapas sugeridas

  - Erika Miwa Takahama finalizará o estudo sobre a customização das telas de upload e, em seguida, apresentará ao grupo o resultado, incluindo uma análise do microfrontend da certa, para definir a abordagem a seguir.
  - Guilherme Malinski e Erika Miwa Takahama brincarão com o microfrontend da certa, e quando estiver pronto, apresentarão aos meninos para a definição do caminho a seguir.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=PR4VtuhtZOqmP2Q88JiQDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 25 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Bom dia, Thaago.  
**Thiago Lobo Da Silva:** Bom dia.  
**Gustavo Akira Uekita:** Tá melhor, cara.  
**Thiago Lobo Da Silva:** Deu para esse tempo seco é tenso.  
**Gustavo Akira Uekita:** Eu lembro da que eu tinha sinusite, cara. Nossa,  
**Thiago Lobo Da Silva:** Não dá demais o rosto, cara. Amassando o rosto.  
**Gustavo Akira Uekita:** fica aquela pressão aqui. Nossa.  
**Thiago Lobo Da Silva:** Aí você mexe a cabeça assim, parece que dói tudo.  
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** Aí fiz na instalação ontem.  
**Gustavo Akira Uekita:** Nossa,  
**Thiago Lobo Da Silva:** Tudo  
**Gustavo Akira Uekita:** boa.  
**Thiago Lobo Da Silva:** certo,  
**Gustavo Akira Uekita:** É sinusite.  
**Thiago Lobo Da Silva:** cara. Eu vi que ia ter uma vacina para isso. Você acredita?  
**Gustavo Akira Uekita:** Mão na roda, hein? Caraca.  
**Thiago Lobo Da Silva:** É.  
**Gustavo Akira Uekita:** E a gente dá bastante, cara. Tô testando a CAF, tá tendo uns probleminhas. Nada demais, mas tipo,  
**Thiago Lobo Da Silva:** Mhm.  
**Gustavo Akira Uekita:** algumas algumas coisas que a gente deixou passar e outras que eu tô estranhando bastante, mas aí é mais erro de lógica do que de coisas.  
   
 

### 00:06:05

   
**Gustavo Akira Uekita:** A gente, eu esqueci de colocar um parâmetro lá em document, mas isso aí é tranquilo. Já já sps.  
**Thiago Lobo Da Silva:** Boa.  
**Gustavo Akira Uekita:** Eu só tô verificando as últimas coisas de token, etc. Para poder fazer o primeiro testing stage completo  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** e esperando a Bruna me liberar o acesso para eu fazer as credenciais lá na CAF. Nossa, cara. O bom já estamos na época de testing stage, depois é testem prod e depois entregamos  
**Thiago Lobo Da Silva:** É,  
**Gustavo Akira Uekita:** caros.  
**Thiago Lobo Da Silva:** não. Tá, todo mundo tá de  
**Gustavo Akira Uekita:** Sim, tá tranquilo.  
**Thiago Lobo Da Silva:** boa.  
**Gustavo Akira Uekita:** Basta. Aí depois é só essa pele plen amanhã pra gente ver o que que a gente vai fazer que é dois inteiros, né?  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** Tá, a gente tá até conversando que vai ser uma baguncinha, hein? O que vai ter de gente lá?  
**Thiago Lobo Da Silva:** O quê?  
**Gustavo Akira Uekita:** O que vai ter de gente lá para conversar amanhã na Ped Planning? Vai  
   
 

### 00:07:15

   
**Thiago Lobo Da Silva:** Nossa, vai ser meio tenso, né? Não consegui  
**Gustavo Akira Uekita:** ser  
**Thiago Lobo Da Silva:** nem entender ainda direito o que tá acontecendo.  
**Gustavo Akira Uekita:** vai ter umas 400 pessoas ali, todo mundo junto querendo falar sobre Q2. Eu assim, é, vai dar muito isso aqui, pessoal.  
**Thiago Lobo Da Silva:** Ai, que bizarro.  
**Gustavo Akira Uekita:** Aí est pessoal não ter chegado até agora.  
**Thiago Lobo Da Silva:** Ah, então.  
**Gustavo Akira Uekita:** Eu sei que o Henrique não vai conseguir entrar  
**Thiago Lobo Da Silva:** Ah, é  
**Gustavo Akira Uekita:** aí.  
**Thiago Lobo Da Silva:** beleza.  
**Gustavo Akira Uekita:** O Luiz eu tava falando agora. Opa,  
**Luiz Morais:** Opa, bom dia,  
**Gustavo Akira Uekita:** falei no Luiz.  
**Luiz Morais:** pessoal.  
**Thiago Lobo Da Silva:** Não morre mais.  
**Gustavo Akira Uekita:** Bom dia,  
**Luiz Morais:** Tô  
**Gustavo Akira Uekita:** Luiz. Como sempre a tela como sempre sua câmera quando você entra na reunião tá  
**Luiz Morais:** vendo.  
**Gustavo Akira Uekita:** preto.  
**Luiz Morais:** Acho que desta vez travou. Talvez só reiniciando, né?  
**Gustavo Akira Uekita:** É, mas fica tranquilo.  
   
 

### 00:08:17

   
**Luiz Morais:** Ah,  
**Gustavo Akira Uekita:** Câmera de mesa.  
**Luiz Morais:** vou falar assim mesmo. Não vai iniciar atrasar.  
**Gustavo Akira Uekita:** Bora lá.  
**Thiago Lobo Da Silva:** Mais alguém vai entrar?  
**Gustavo Akira Uekita:** F. Acho que não, cara.  
**Thiago Lobo Da Silva:** Será?  
**Gustavo Akira Uekita:** Qualquer coisa a gente, se tiver algum ponto, a gente conversa com o pessoal depois.  
**Thiago Lobo Da Silva:** Pera aí que eu vou precisar espirrar. Só mentinho.  
**Gustavo Akira Uekita:** Tranquilo. M.  
**Thiago Lobo Da Silva:** Pronto. É, eh, boa. Vamos lá, então, começar aqui. Ã, da direita paraa esquerda, Luiz.  
**Luiz Morais:** Opa, eu tô nessa daí de ajustar o end point de callback da BR Scan no CAF.  
**Thiago Lobo Da Silva:** Uhum.  
**Luiz Morais:** Ah, até já implementei ela localmente. Tô fazendo um teste, fazendo aquelas últimas revisões. Tô demorando um pouco mais nessa daí,  
**Thiago Lobo Da Silva:** Угу.  
**Luiz Morais:** porque além dela ser uma tesque de três pontos, eu eh fiquei tinha ficado por último lá no outro épico do orquestrador e agora que eu essa aí a primeira, eu vou entrar nessa époco do CAF, que eu precisei tirar um tempo para ver documentações, códigos, etc.  
   
 

### 00:09:36

   
**Luiz Morais:** Então tá um pouco mais lenta do que as demais, mas até o final do dia acredito que eu já uma tela essa daí. Eh, ontem também eu subi, tá? Em Don, uma tes que estão no finalzinho de don  
**Thiago Lobo Da Silva:** Alguma dessas aqui.  
**Luiz Morais:** de isso, essa daí. Na verdade, o do agente eu já tava em C de review subi,  
**Thiago Lobo Da Silva:** Угуm.  
**Luiz Morais:** mas eu uma que eu peguei ontem mesmo foi aproveitei e incluí logo essa configpar para já deixar no no card. Aí o Henrique compartilhou para outra squad lá do components, se confundo porque tá até no meu mapa de desenvolvimento para pesquisar sobre essas coisas de a e compartilhar e tudo. Aí eu já aproveitei para compartilhar juntos daí.  
**Thiago Lobo Da Silva:** Não. Beleza.  
**Luiz Morais:** É isso. Em resumo, é isso.  
**Thiago Lobo Da Silva:** Boa Valquira.  
**Gustavo Akira Uekita:** Opa,  
**Thiago Lobo Da Silva:** Deixa eu colocar  
**Gustavo Akira Uekita:** pessoal. Eh, da questão dos cards eu em stage em validação,  
**Thiago Lobo Da Silva:** aqui.  
**Gustavo Akira Uekita:** eu tenho duas documentações que eu tô esperando o pessoal verificar. Favor de quando derem um tempinho deem uma olhada.  
   
 

### 00:11:03

   
**Gustavo Akira Uekita:** Ã, e puxei ontem os testes em stag. Eu tô já fazendo os testes em stag, tô pegando alguns erros, tô vou abrir alguns pergos.  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** Aí eu espero conseguir já fazer os testes sem stage ainda hoje, passar alguns testes hoje, mas também temos que esperar a Bruna, que ela tá verificando o um acesso para mim no portal da CA para a gente conseguir fazer os tokens e as credenciais. Por enquanto eu tô testando só o fluxo da minha parte. É isso.  
**Thiago Lobo Da Silva:** Boa. quer comentar isso daqui?  
**Guilherme Malinski:** Daí eu só coloquei meu nome aí que eu ia fazer essa documentação de produto aí do da CAF, mas eu não peguei para fazer ainda não,  
**Thiago Lobo Da Silva:** Tranquilo.  
**Guilherme Malinski:** tá?  
**Thiago Lobo Da Silva:** Ah, bom. Ontem eu abri o PR lá e fiz alguns testes. Isso da cadê? Pera aí. da CAF, né, de implementar o register documento servory. Ã, obrigado a Kira por ter testado ontem tarde bastante em staging mais ou menos umas quatro ali foi pra produção também fiquei observando os alertas ali.  
   
 

### 00:12:26

   
**Thiago Lobo Da Silva:** A gente encontrou algumas coisas, mas nada relacionado a essa tarefa, né? Aí agora eu ã tô criando as métricas pro provider. Acredito que a final do dia sem impedimentos vai estar pronto.  
**Gustavo Akira Uekita:** Ótimo.  
**Thiago Lobo Da Silva:** Mais algum ponto aqui?  
**Gustavo Akira Uekita:** Так.  
**Guilherme Malinski:** quer falar alguém primeiro? Eu tenho só um ponto da CAF aí que Aí, ô Eric, você tem aquele Figma lá que você me apresentou ontem? Eu já pergunto aqui pro Gu se dá pra gente seguir naquele formato da gente mesmo criar nossas telas lá  
**Thiago Lobo Da Silva:** Ah.  
**Guilherme Malinski:** de de  
**Erika Miwa Takahama:** Ah, boa.  
**Guilherme Malinski:** anexo.  
**Luiz Morais:** Tava até vendo  
**Erika Miwa Takahama:** Quer que eu compartilhe a tela aqui? Acho que é mais fácil,  
**Guilherme Malinski:** Você que sabe.  
**Erika Miwa Takahama:** talvez.  
**Guilherme Malinski:** Eu puxa aqui também. Isso aqui manda.  
**Erika Miwa Takahama:** Eu compartilhar aqui,  
**Guilherme Malinski:** Beleza.  
**Erika Miwa Takahama:** gente. Tá tudo em wip, tá? A gente até, eu e o Gu falamos ontem, tem coisa que preciso ajustar e eu não consegui ajustar até agora, mas eh você queria falar sobre o ponto de anexar documento, né?  
   
 

### 00:13:47

   
**Guilherme Malinski:** Isso.  
**Erika Miwa Takahama:** Tá boa.  
**Guilherme Malinski:** Aquele lá embaixo lá que você tinha mostrado.  
**Erika Miwa Takahama:** Esse aqui, né?  
**Guilherme Malinski:** É o outro, na verdade,  
**Gustavo Akira Uekita:** Угуm.  
**Guilherme Malinski:** aquele lá que você mostra o do Isso,  
**Erika Miwa Takahama:** Ah.  
**Guilherme Malinski:** esse aí, ó. Então, Luí e Thiago também, esse daqui é o microfrontend que provavelmente a certa tem lá pra gente fazer o anexo do documento, tá? Então, a primeira tela é aquela feia lá, que é um modal com botãozinho preto ali. Ele vai ter uma tela de loading também do modal. O sim deu certo aqui o seu anexo e o não deu. Beleza?  
**Gustavo Akira Uekita:** Угуm.  
**Guilherme Malinski:** a que eu tinha falado com a Érica, que eu acho que daria para fazer, porque esses modais são muito, não é muito legal, a gente não sabe se dá para tirar, por exemplo, o ícone do X ali e o modal é ruim no geral, o próprio modal já não é muito legal, tá? E aí o que eu tinha falado para ela, como nesse cenário não necessariamente a gente precisa usar muito o microfrontend deles, porque é um anexo do documento, não é como se fosse a gente tirar a foto na hora que a gente se aproveita da iniciativa, né, de fotografia em real time lá, da gente fazer com outro desenho lá.  
   
 

### 00:14:55

   
**Guilherme Malinski:** Pode voltar lá, por favor, Érica, no que você tinha desenhado da gente mesmo ter as nossas telinhas de anexar o documento ao invés de usar o microfrontend dar certo, porque eu acredito que vai ser meio que assim, né? ele, a gente vai coletar o documento, vai salvar em documents e de documents eu vou fazer uma solicitação para validação lá na certa e aí a certa vai me devolver os eventos, se deu certo ou não. Então aquele microfrontend teoricamente ele poderia ser nosso. E aí, por exemplo, tem ali, eu vou receber o documento, né? Aqui nem a Érica comentou, tá em draft aqui ainda, ela tá rascunhando. Enviei. Se deu certo aí, pode passar um pouquinho, por favor. Se deu certo, a gente exibe igual em documentoscopia, no anexo. Aí outra dúvida, né? A tela de anexo de documentoscopia é da das da Serasa ou é nossa?  
**Gustavo Akira Uekita:** Eh, da  
**Guilherme Malinski:** Tá beleza.  
**Gustavo Akira Uekita:** ser  
**Guilherme Malinski:** Eles têm até essa paradinha aí de remover o negocinho. Caramba. Então os cara beleza.  
   
 

### 00:15:56

   
**Gustavo Akira Uekita:** dess  
**Guilherme Malinski:** Então a gente teria essas telas do nosso lado. Aí aí outra dúvida, a gente vai rodar o CR em renda e residência ou não?  
**Gustavo Akira Uekita:** planejado de fazer o CR.  
**Guilherme Malinski:** Perfeito. Então depois aí a Érica atualiza ali. E aí, ó, pode passar mais um, por favor. Ah, não. Cadê aqueles que você mostrou lá, que era o verdinho e o vermelhinho? Ali, ó. Beleza. Ali, ó. Beleza. E aí, por exemplo, a gente conseguiria saber, né, se deu certo o envio com sucesso, porque provavelmente emitiu um evento pra gente e o não deu certo, a gente conseguiria também manipular a tela para ficar bonitinho assim. Então, dá para fazer assim também ou tem algum impedimento?  
**Gustavo Akira Uekita:** H, sendo bem sincero, na parte de verify guy, não tem problema. A gente pode seguir com esse esse esquema, pois não temos certeza do que retorna da CAF, né? Eu ainda não consegui perguntar para eles se eles verificam a parte do SDK, né?  
   
 

### 00:16:55

   
**Gustavo Akira Uekita:** E se eles vão fazer a parte de verificação direta da residência ou não dentro do SDK, né? que eu tinha falado até com a Érica sobre isso, mas eu não vejo tanto problemas no começo porque o usuário seria obrigado a falar o que ele vai mandar primeiro. Certo?  
**Guilherme Malinski:** Isso. Isso. Então, teria primeiro, na verdade, é o que a Érica comentou, a gente teria uma tela para renda e residência separado, né? Uma para cada uma. E aí ela tá trabalhando nessa telinha ali que é a do escolha como enviar. Se ele vai tirar a foto, ele abre o SDK de captura e se ele vai enviar um pilot da galeria, ele seleciona um botão ou alguma outra coisa ali na tela, sabe? E aí depois que ele termina a residência, aí ele vai pra próxima que é a de renda, sabe?  
**Gustavo Akira Uekita:** não tem problema. Eh, os únicos impactos seriam é um maior tempo de desenvolvimento por causa que isso já tá pronta na parte  
**Guilherme Malinski:** Так.  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** da CAF e a gente teria que desenvolver essa parte. Toda a lógica de anexar o documento, eh, ele poder escolher outro documento depois, a gente teria esse impacto.  
   
 

### 00:18:06

   
**Gustavo Akira Uekita:** Eh, vem mais algum impacto, Luís Thiago?  
**Guilherme Malinski:** Mas já tem isso pronto na dia  
**Luiz Morais:** Não,  
**Gustavo Akira Uekita:** Eh  
**Guilherme Malinski:** upload.  
**Gustavo Akira Uekita:** Ja.  
**Luiz Morais:** eles tem uma telinha de upload e essa esse link que eu passei aí pode customizar. É, pelo que eu entendi que a Kira falou, a gente criando o front, a gente teria que fazer todo esse trabalho dele e a gente usaria o back, né? A telinha de customizar, ela tem algumas opções, mas ela assim,  
**Gustavo Akira Uekita:** Yes.  
**Luiz Morais:** a interface mesmo, pelo que eu olhei na nas docs, eh, não dá para controlar tudo da interface,  
**Erika Miwa Takahama:** É,  
**Luiz Morais:** um estilo.  
**Erika Miwa Takahama:** eu tinha visto que é mais cor de fundo e do modal, cor de texto, de botão, mas isso. O ícone eu vi que não vi nada sobre eh  
**Luiz Morais:** Uhum.  
**Erika Miwa Takahama:** não acho que não vi nada também sobre tipo responsividade nem nada disso. Só vi que tava para para alterar cor mesmo.  
**Luiz Morais:** Eh, e como a K falou, cordo, pode gastar bastante tempo e pode ser uma boa até mesmo dividir em duas fases. Primeiramente, fazer uma entrega com a experiência de upload deles e depois criar um outro épico para customizar essa parte aí, talvez.  
   
 

### 00:19:23

   
**Erika Miwa Takahama:** teria, talvez já sei a resposta, mas teria um meio termo onde a gente conseguiria customizar mais o front da SDCAD certa.  
**Gustavo Akira Uekita:** Eh, tem, mas assim, é meio que uma gambiarra.  
**Luiz Morais:** mais cores e mensagens, labels,  
**Gustavo Akira Uekita:** É, tá,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** mas no geral a gente não consegue mudar a estrutura da do SDK.  
**Luiz Morais:** É.  
**Gustavo Akira Uekita:** a gente teria que seguir ainda a estrutura deles. Olha, a gente consegue sim fazer o que vocês estão pensando em relação a ser as nossas telas de upload, nossas partes, dá para fazer isso, não é um problema. O problema mais seria quanto tempo demoraria mais pra gente saber o impacto em cima. Como o Luiz falou, uma boa ideia seria a gente se pedid em duas partes. A gente entrega primeiro com a experiência da CAF, né, que é mais rápido, a gente já tem as coisas prontas e depois a gente poderia ir para uma experiência nossa. é um eu acho totalmente viável, mas aí depende. Por exemplo, se for uma questão muito importante que a o anexo seja por parte nossa já para uma experiência melhor do cliente, aí a gente pode ver se a fazer também não há problema.  
   
 

### 00:20:43

   
**Gustavo Akira Uekita:** Thaago, tem alguma alguma consideração em cima disso?  
**Thiago Lobo Da Silva:** Ops. Não, tranquilo.  
**Gustavo Akira Uekita:** Não, tranquilo.  
**Luiz Morais:** Porque como já vai ser só um adendo nessas falas ainda de  
**Gustavo Akira Uekita:** อ  
**Luiz Morais:** acordo, ah, a seta, ela já vai ter um uma certa mudança no fluxo, né? A gente já vai ter que criar várias telas, várias coisas. E aí essa parte do upload, a gente personalizar ainda seria um volume de de esforço ainda maior. Pode ficar um projeto muito grande, não muito legal de fazer entrega.  
**Gustavo Akira Uekita:** Mas isso é tudo estimativo, tá gente?  
**Luiz Morais:** É estimativa.  
**Gustavo Akira Uekita:** A gente tem que realmente a gente tem que ainda ver de verdade como vai ser. A gente tem que planejar o planejar tempo, planejar as tarefas. Só aí a gente vai poder dar um parecer mais forte, né? Por enquanto a gente tá muito no mundo das ideias falando o que que pode acontecer, mas aí a gente teria que calcular realmente qual quanto esforço seria a mais.  
**Erika Miwa Takahama:** Boa. Eh, eu vou finalizar o estudo que eu tava fazendo aqui com a gente customizando as nossas eh nossas telas, eh, porque também tem alguns outros ganhos que acho que a gente conseguiria ter aqui, né?  
   
 

### 00:22:02

   
**Erika Miwa Takahama:** Por exemplo, orientar melhor sobre como anexar o arquivo, que pelo que eu vi também aqui na certa, eles não têm orientação nenhuma, assim, é bem simples. É só seleciona e vai.  
**Luiz Morais:** É mais feio do que o Serasa. Quer dizer, será até mais ou menos, mas dá certo. É muito certo.  
**Erika Miwa Takahama:** Eh, então talvez eh eu finalizando os estudos fique mais claro também o quanto de ganho a gente vai ter nessa experiência customizada. E aí, acho que terminando isso, eh, eu mostro para vocês. A gente tenta analisar um pouco mais, eh, eu sei que não vai ser 100%, né? Mas a gente tenta analisar um pouco melhor como que vai ser o a complexidade disso. E aí a gente decide então eh se a gente faz esse essa quebra ou se a gente já puxa de uma vez só eh os ajustes customizáveis,  
**Guilherme Malinski:** Beleza.  
**Erika Miwa Takahama:** beleza?  
**Guilherme Malinski:** E aí, Érica, eu ia te pedir só mais uma coisa. Se talvez você conseguir brincar com o microfrontange que já tem da certa,  
**Erika Miwa Takahama:** Угуm.  
**Guilherme Malinski:** porque eu também eu não acho ruim, sabe? Porque querendo ou não, e o esforço dessas telas meio que já vai tá contabilizado quando a gente for montar lá a coleta pelo tirar a foto na hora, sabe? Aí no anexo já ia tá pronto aqui todos os eventos, todas as telas, seria meio que usar o que já tá pronto e aí não travaria de fato a entrega, sabe, para renda e residência. Aí a gente só negociaria, pô, galera, tá assim, a gente tá trabalhando para ficar desse jeito, com a cara acreditas, dando as orientações melhor pro cliente, mas aí já é um uma coisa positiva, sabe, que também defende aqui o nosso produto, né? Já tá pronto,  
**Erika Miwa Takahama:** Perfeito.  
**Guilherme Malinski:** já tá entregue e aí a galera só direciona o esforço total depois paraa criação das telinhas lá quando a gente for puxar, tá?  
**Erika Miwa Takahama:** fechado. Fechou.  
   
 

### A transcrição foi encerrada após 00:24:13

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr