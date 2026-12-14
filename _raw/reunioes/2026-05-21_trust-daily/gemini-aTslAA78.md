# ð Observações  

 mai. 21, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MjFUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1j8HLYl0SRU5qwZD9KIGZ4y2KHxVu2_UoOE7aTslAA78/edit?usp=drive_web&tab=t.obm1pqyihdqd) 

  
  

### Resumo

Reunião de alinhamento técnico sobre infraestrutura, desenvolvimento de funcionalidades, testes de tráfego e padronização de rankings.  
  
**Infraestrutura e desenvolvimento técnico**  
Equipe discutiu configuração do escritório e progresso na implementação do Document Injection. Fluxo de trabalho foi otimizado via pull requests em modo draft.  
  
**Testes e métricas Único**  
Teste de 10% de tráfego com provedor Único obteve sucesso confirmando o fluxo de Trust. Problema em variáveis de Decision segue sob investigação.  
  
**Padronização de rankings internos**  
Equipe decidiu criar o padrão Acreditas para converter dados de diferentes fornecedores. A padronização facilita análises e garante escalabilidade nas integrações futuras.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Abrir Ticket: Abrir um ticket para a equipe de Decision para corrigir o problema identificado em uma das variáveis.
  - \[Gustavo Akira Uekita\] Sugerir Rank: Sugirir ao Lion a criação de um ranking padronizado da Acreditas para normalizar os critérios de análise de todos os fornecedores.

  
  

### Detalhes

  - **Configuração do ambiente de trabalho**: Os integrantes da reunião discutiram detalhes sobre o escritório, localizado no 30º andar, destacando a disponibilidade de espaços individuais chamados de "phone booths" e várias salas de reunião ([00:06:34](https://docs.google.com/document/d/1j8HLYl0SRU5qwZD9KIGZ4y2KHxVu2_UoOE7aTslAA78/edit?ouid=108913238464406425154#heading=h.nuf10v1e78sz)). Erika Miwa Takahama e Henrique Luiz Sousa também comentaram sobre as condições climáticas, observando que o dia chuvoso impedia a visualização da paisagem externa a partir do escritório ([00:07:41](https://docs.google.com/document/d/1j8HLYl0SRU5qwZD9KIGZ4y2KHxVu2_UoOE7aTslAA78/edit?ouid=108913238464406425154#heading=h.oe8x9qf0t1pe)).
  - **Atualização sobre desenvolvimento de Document Injection**: Luiz Morais informou sobre o progresso na implementação das funcionalidades de "document injection", abrangendo a criação da estrutura de pacotes, esquemas, gateway e serviço ([00:08:45](https://docs.google.com/document/d/1j8HLYl0SRU5qwZD9KIGZ4y2KHxVu2_UoOE7aTslAA78/edit?ouid=108913238464406425154#heading=h.iv85cneep2s0)). Para lidar com o alto volume de arquivos e otimizar a cadência de revisão dos \*pull requests\* (PRs), Luiz Morais explicou que está enviando os PRs em modo \*draft\* e realizando \*rebases\* constantes para evitar bloqueios no fluxo de trabalho ([00:10:48](https://docs.google.com/document/d/1j8HLYl0SRU5qwZD9KIGZ4y2KHxVu2_UoOE7aTslAA78/edit?ouid=108913238464406425154#heading=h.sdus8otsnm16)).
  - **Status dos testes de tráfego com o provedor Único**: Gustavo Akira Uekita reportou que um teste de 10% de tráfego foi realizado com sucesso para o provedor Único, confirmando que o fluxo de "Trust" está operando corretamente. Foi identificado um problema com as variáveis recebidas pela equipe de "Decision", o qual está sendo investigado e será formalizado através da abertura de um \*ticket\* para a resolução ([00:12:07](https://docs.google.com/document/d/1j8HLYl0SRU5qwZD9KIGZ4y2KHxVu2_UoOE7aTslAA78/edit?ouid=108913238464406425154#heading=h.ycmiaivuozrg)).
  - **Discussão sobre rankings de segurança no back-office**: Gustavo Akira Uekita e Erika Miwa Takahama debateram a exibição de rankings de segurança no \*back-office\* de \*persons\*, visto que o provedor Único não fornece um número de classificação similar ao do Serasa ([00:12:07](https://docs.google.com/document/d/1j8HLYl0SRU5qwZD9KIGZ4y2KHxVu2_UoOE7aTslAA78/edit?ouid=108913238464406425154#heading=h.ycmiaivuozrg)). Como o provedor utiliza outros critérios, como variáveis de "Fraud" e "Único ID result" para decisões de aprovação ou reprovação, a ausência de um ranking numérico deixa o campo vazio no painel, gerando questionamentos sobre a clareza da informação ([00:13:26](https://docs.google.com/document/d/1j8HLYl0SRU5qwZD9KIGZ4y2KHxVu2_UoOE7aTslAA78/edit?ouid=108913238464406425154#heading=h.llqctkspq5mf)).
  - **Proposta de padronização de rankings**: Luiz Morais, Henrique Luiz Sousa, Gustavo Akira Uekita e Erika Miwa Takahama avaliaram possíveis soluções para a inconsistência dos dados, descartando a ideia de manter mapeamentos específicos para cada fornecedor por ser uma prática de difícil manutenção e escala ([00:15:43](https://docs.google.com/document/d/1j8HLYl0SRU5qwZD9KIGZ4y2KHxVu2_UoOE7aTslAA78/edit?ouid=108913238464406425154#heading=h.kpo9wqxqbl5d)). O grupo entrou em consenso sobre a sugestão de criar um padrão interno de ranking, denominado "Acreditas", que converteria os dados de diferentes fornecedores para um formato único, facilitando tanto a análise manual quanto integrações futuras ([00:16:45](https://docs.google.com/document/d/1j8HLYl0SRU5qwZD9KIGZ4y2KHxVu2_UoOE7aTslAA78/edit?ouid=108913238464406425154#heading=h.f7tojyjv4bpm)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=w_-Iq5gpyl3Sn-vCtHSgDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 21 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Bom dia, Erik.  
**Erika Miwa Takahama:** E aí, tudo bom?  
**Gustavo Akira Uekita:** O pessoal não tá aqui 10.  
**Erika Miwa Takahama:** É, eu tava até verificando se cancelaram dele, porque eu achei estranho que ninguém entrou.  
**Gustavo Akira Uekita:** Eu sei que o Thiago não vai participar. Thiago não vai participar. Vou perguntar pro Luiz.  
**Henrique Luiz Sousa:** Tão me ouvindo? Tá me ouvindo? Estão me ouvindo? Bom, bom dia, Érica.  
**Erika Miwa Takahama:** Bom dia. Tudo bom?  
**Henrique Luiz Sousa:** Bem você?  
**Erika Miwa Takahama:** Tudo bem? Ansiosa para essa imparção acabar.  
**Henrique Luiz Sousa:** Eh, 3 horas eu tô indo  
**Erika Miwa Takahama:** Ai, que inveja.  
**Henrique Luiz Sousa:** embora.  
**Erika Miwa Takahama:** Bom dia.  
**Henrique Luiz Sousa:** Você ainda tem agenda à tarde?  
**Erika Miwa Takahama:** Eu tenho um refinamento às 3 às 3:50.  
**Henrique Luiz Sousa:** Entendi.  
**Erika Miwa Takahama:** Tristeza. Não, e pior que é a única reunião, dá vontade de ir embora no almoço e fazer de casa essa reunião.  
**Luiz Morais:** Vocês  
   
 

### 00:06:34

   
**Henrique Luiz Sousa:** Cí  
**Luiz Morais:** aí t o sala de reunião e o corkzin, né?  
**Henrique Luiz Sousa:** tem  
**Erika Miwa Takahama:** É, mas cada um tem sua própria mesa,  
**Luiz Morais:** Nossa.  
**Erika Miwa Takahama:** digamos assim. Yeah.  
**Henrique Luiz Sousa:** É, deixa eu ver se eu consigo mostrar para você aqui, ó. H, preciso tirar os Será que Não, ainda não. Aqui, ó. Ó, a gente tem as Tá com o blur ainda aqui.  
**Luiz Morais:** Ah,  
**Henrique Luiz Sousa:** Pera aí.  
**Luiz Morais:** legal bonito  
**Erika Miwa Takahama:** Lu,  
**Luiz Morais:** que então desde que  
**Erika Miwa Takahama:** você nunca veio nesse escritório? M.  
**Henrique Luiz Sousa:** Minha câmera tá  
**Luiz Morais:** eu eu vim acabou de ser obrigatório.  
**Henrique Luiz Sousa:** estranha  
**Luiz Morais:** Eu vou entrar essa então. Quando eu entrei a dessa, tá um pouco desfocado, mas dá para ver. Bem bacana. Parecido com a foto que eu vi. Ah,  
**Henrique Luiz Sousa:** aí.  
**Luiz Morais:** agora top.  
**Henrique Luiz Sousa:** Agora sim, ó. Tá vendo? E é o espaço é bem grande. Vai até lá no fundo.  
   
 

### 00:07:41

   
**Henrique Luiz Sousa:** A aca ali, ó. faz,  
**Luiz Morais:** Gente,  
**Henrique Luiz Sousa:** dá um tchauzinho aí, ó lá, ó,  
**Luiz Morais:** eu vendo  
**Henrique Luiz Sousa:** né? Aí, além disso, a gente tem aqui, ó, são aqui são fonebooks, né? Então, são espaços quase individuais. E aqui são as salas de reunião, ó. Tem várias salas aqui no no canto aqui, ó. Aí tem a lateral, tem um outro lado também. É bem grande nosso andar.  
**Erika Miwa Takahama:** É, e tem outros andares ainda. Tem um lá em cima que é um pouco menor e tem um lá embaixo, o décimo que é bem grande também.  
**Henrique Luiz Sousa:** Verdade. É, e nós estamos no 30º andar.  
**Luiz Morais:** Ah, isso é gosto. Legal. Essa parte é bem  
**Erika Miwa Takahama:** até mostraria a vista, mas a vista tá extremamente branca assim,  
**Luiz Morais:** parecida.  
**Erika Miwa Takahama:** não dá para ver nada lá fora.  
**Henrique Luiz Sousa:** É, tá chovendo, tá, é um dia bem feio hoje.  
**Luiz Morais:** Nossa.  
**Henrique Luiz Sousa:** Boa.  
   
 

### 00:08:45

   
**Henrique Luiz Sousa:** Vamos paraa daily, galera.  
**Luiz Morais:** Так.  
**Henrique Luiz Sousa:** Aí o tempo para reclamar os hoje. Galera pede algumas coisas, né? táando  
**Luiz Morais:** Já é 10:09,  
**Henrique Luiz Sousa:** Brasil da  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** rede  
**Gustavo Akira Uekita:** Ча.  
**Luiz Morais:** Thaago não entrou, começou por ele de ontem. Esquerda  
**Henrique Luiz Sousa:** eh  
**Luiz Morais:** ho falou alguma coisa?  
**Henrique Luiz Sousa:** não.  
**Luiz Morais:** Pronto. Ah, boa. Pronto. Então, começando, desde a última dele, eu fiz uns umas sugestões que o Aurélio eh pediu no PR e depois implementei mais essas três tes aqui. a primeira de criar a estrutura de pacotes do documento injection, ã, que é a inicial, na verdade, que cria a estrutura toda, mais de 100 arquivos. Depois implementei essa de documento injection esquemas. Depois fui para essa outra teste aqui de implementar o documento injection gateway, que é o que faz a bate no trust para fazer as consultas. E puxei essa outra aqui de implementar documento injection service. Ã, poderia ter feito mais ainda, não fosse a cadência do o de revisão dos PRs, né?  
   
 

### 00:10:48

   
**Luiz Morais:** tá bem rápido, bem rápido. Estou avaliando reduzir a granularidade ainda, mas também avaliando eh que se reduzir pode ser pior a cadência da revisão, porque os escopos já estão ficando muito grandes. Eh, PS com muitos arquivos, muitos, muitos mesmo. E aí a estratégia que tá mais funcionando, ao invés de mexer na granularidade, que já tá média, é, eu estou fazendo o seguinte, estou mandando a fila de PR em draft, deixando só o o que precisa ser revisado aberto e abrindo a próxima tesque, sempre fazendo rebase com a tesque a brente da tesquec anterior, porque assim eu não tenho dependência, não trava nada, só o PR lá fica lento, mas eu consigo ir mandando a fila de PRS normal. E inclusive já tá bem grande, ó. Tô vendo a fila aqui, ó. Tá bem bem grande, mas dessa forma eu não travo, só fica o PR lento,  
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** né? E não tem não tem trava nenhum local. E equilibra um pouquinho a granularidade do escopo do PR não ficar eh muito grande. Eh, rapidinho, só para ver. Então essas daqui estão aguardando o P, usando essa estratégia aí.  
   
 

### 00:12:07

   
**Luiz Morais:** Ah, da minha parte não tenho pós deles, tá indo bem, falta quatro tesques só para finalizar, só que essas próximas quatro após essa elas vão demorar um pouco mais, ela vai ter repatoração, validação, etc. Mas tá muito tranquilo agora aqui,  
**Gustavo Akira Uekita:** Opa, beleza, pessoal.  
**Luiz Morais:** ó.  
**Gustavo Akira Uekita:** Eh, ontem a gente colocou o 10% para único, né, durante um tempo. Os testes foram bem eh na na nossa parte trusth, né? Os clientes foram aprovados, eles conseguiram finalizar a experiência. Isso já é ótimo pra gente. Então quer dizer que o o em produção tá tudo bem em relação à Trush. Tivemos um problema em relação uma das variáveis que chegou no crio. O time de Decision a gente já está vendo isso. Time de Ricús. Conversei ontem com o Gabriel e Gabriel Zagueto. Ele tá, eu vou abrir um ticket para eles para eles fazerem essa parte, mas eles já fizeram investigação e identificaram onde tava o problema. Além disso, o Lion estava perguntando algumas coisas do backofs e basicamente são, é por causa que tem um rank do Serasa que não existe na único e vai ficar meio estranho lá no no backof city persons porque vai ficar um rank sem nada aí mesmo sendo bom meter aprovado, mas isso não é impacta  
   
 

### 00:13:26

   
**Erika Miwa Takahama:** É, é ranking de,  
**Gustavo Akira Uekita:** somente  
**Erika Miwa Takahama:** perdão, é, é ranking de segurança com as, as imagens que a gente recebeu. Ah,  
**Gustavo Akira Uekita:** sim isso é tipo pensa assim no serasa você tem um rank de 0 a de  
**Erika Miwa Takahama:** tá.  
**Gustavo Akira Uekita:** confiança naquela biometria, certo? Só que na único não tem esse rank. Você no máximo tem nas casos da CPRO especificamente que vão para do e consignado, tem a o a similar o rank de similaridade da CPR, mas pro resto é só um sim ou não. Então a gente não tem esse número mais. E como o card, né, da Backof Personatório, porque existia em todas as biometrias anteriores, ã, fica um pouco estranho que o rank tá vazio. Aí eu te expliquei para ele sobre esse ponto e talvez quando a gente for mudar isso para o novo backofice, né, a gente retire esse rank, né, porque não faz sentido se não tem todos os tipos de biometria. Pode  
**Erika Miwa Takahama:** Eh, mas me relembra um ponto.  
**Gustavo Akira Uekita:** falar,  
**Erika Miwa Takahama:** A a o ranking ele a partir dele que a gente sabe se tá aprovado, reprovado GRON ou a gente tem outro dado para isso.  
   
 

### 00:14:42

   
**Gustavo Akira Uekita:** depende, depende do ponto, tá? Ã, a gente tem inúmeros tipos de biometria e inúmeros tipos de provedores, tá? os tipos de biometria da cerasa cadastral e transacional. Sim, a gente depende do ranking para saber se tá provado ou reprovado, mas para único isso não existe. A gente leva em consideração outros insumos que o o fornecedor dá. Por isso que nesses casos não existe rank da único, mas existe outras coisas, como por exemplo, ã, Frauder, que é uma das variáveis que eles têm, tem outro único ID resulte também. Então a gente leva em consideração outros  
**Erika Miwa Takahama:** Tá? Então,  
**Gustavo Akira Uekita:** fatores.  
**Erika Miwa Takahama:** quando tiver único e a gente eh vê que tem um alerta com esses outros fatores, a gente manda paraa Grisone ou rejeito já.  
**Gustavo Akira Uekita:** Ah, ou manda para GRone ou rejeita diretamente. Isso vai dep isso a gente tem mapeado lá em tranche.  
**Erika Miwa Takahama:** Ah, tá.  
**Gustavo Akira Uekita:** O que que a gente considera GRON? O que que a gente considera aprovado, o que que a gente considera reprovado aí?  
   
 

### 00:15:43

   
**Erika Miwa Takahama:** Ah, tá. Que susto. É porque eu pensei que não ia ter GR. Eu falei: "Ué, mas aí o portal que faz com Gzone?  
**Gustavo Akira Uekita:** Não, mas não, isso existe sim. Tá tudo bem. A gente tem isso tudo uma piada dentro do trest. Pode falar, Luiz.  
**Luiz Morais:** você já falou em retirar eh a solução, ao meu ver, mais prática e preferível, né, porque não tem custo manutenção, caso não passe como plano B, que também não é bom a gente falar para eles agora, mas só entre nós, de fazer um para daquelas sugestões da Único, alguns parâmetros da Únic como aquelas sugestões conclusivo, etc., né? A gente poderia, seria uma opção B, mas a opção mais prática, mais eh mais escalável seria só retirar do que ficar fazendo manutenções em algum tipo de  
**Gustavo Akira Uekita:** Imagina, a gente tem um terceiro provedor que faz outra Outra coisa,  
**Luiz Morais:** mapeamento.  
**Gustavo Akira Uekita:** a gente vai ter que começar a fazer um mapeamento maluco para tentar só escrever uma var, escrever um dado na fronte. Eu ia fazer  
**Luiz Morais:** Se ele mudar quebrar, né?  
   
 

### 00:16:45

   
**Gustavo Akira Uekita:** muito Sim,  
**Luiz Morais:** Então, por isso é preferido só não lidar com isso aí.  
**Gustavo Akira Uekita:** concordo. Ah, então mas perfeito. Sim, a gente tem que ter um plano B caso não seja aceito.  
**Henrique Luiz Sousa:** um uma ideia é algo que eu tinha comentado com eles antes, mas é a gente criar o rank creditas e aí fazer um depara de todos  
**Gustavo Akira Uekita:** Sim. E aí fazendo  
**Henrique Luiz Sousa:** os fornecedores pro nosso padrão também.  
**Luiz Morais:** Isso aí seria um ACL, né? Aí seria mais breakin,  
**Henrique Luiz Sousa:** Amen.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** entendeu?  
**Gustavo Akira Uekita:** Aí o AED é responsável por isso e a gente teria que desenvolver de qualquer jeito e seria muito bom pra gente.  
**Henrique Luiz Sousa:** Sim. Aí acho que vale sugerir para ele, ô Akira, se essa informação é importante pra gente analisar, criar o o da Acreditas, o da Acreditas. E a gente faz um depara do que vem do fornecedor pro nosso padrão.  
**Luiz Morais:** Isso facilitaria novas integrações, né? Não precisaria ficar mudando, lidando com regra de cada tipo, de cada fornecedor as integrações com cri com os outros.  
**Erika Miwa Takahama:** facilita também paraa análise do de quem tá atuando manualmente, né? Porque a cada um tem que ficar vendo critérios diferentes.  
**Luiz Morais:** Olha o Len ali.  
**Henrique Luiz Sousa:** É, ele já chegou aqui, aqui do lado aqui já vou bater um papo com ele. Então, beleza. Tem tem mais algum ponto, gente?  
**Luiz Morais:** Parti  
**Henrique Luiz Sousa:** Não. Então, fechou, galera. Bom dia para todos e qualquer coisa chama no SL.  
**Erika Miwa Takahama:** Valeu, pessoal. Ciao. Ciao.  
**Gustavo Akira Uekita:** C  
   
 

### A transcrição foi encerrada após 00:18:44

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr