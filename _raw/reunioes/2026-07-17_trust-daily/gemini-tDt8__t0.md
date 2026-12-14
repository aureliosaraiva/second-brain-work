# **ð Observações**  

 jul. 17, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MTdUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?usp=drive_web&tab=t.38fyhcmv40c8) 

  
  

### **Resumo**

Reunião abordou riscos da automação com IA e finalizou a padronização dos ambientes conforme padrão definido.  
  
**Automação e riscos associados**  
Discussão destacou riscos da dependência excessiva de inteligência artificial em decisões críticas. Equipe reforçou cautela ao delegar infraestrutura para ferramentas automáticas.  
  
**Implementações e atualizações técnicas**  
Analytics foram integrados ao CJ Web e a migração de CI/CD para o padrão da ADR 0013 está em fase final. O foco permanece na estabilização dos processos.  
  
**Padronização de ambientes definida**  
Ambientes de sandbox, stage e produção foram estabelecidos, eliminando a necessidade de aprovação da liderança tecnológica para deploys. Processo será validado via revisão de Pull Request.

  
  

### **Próximas etapas**

  - \[Gustavo Akira Uekita\] Discutir testes integração: Criar atividade para avaliar a viabilidade da implementação de testes de integração no CI e definir o melhor caminho com a equipe.
  - \[Gustavo Akira Uekita\] Escrever tarefa spike: Elaborar o detalhamento da tarefa referente ao spike de documentoscopia após a aprovação do desenho da solução.
  - \[Gustavo Akira Uekita\] Adicionar inner source: Incluir inner source em decision para adicionar o grupo de documentos do evento de gerenciamento de documentoscopia.
  - \[Luiz Morais\] Finalizar investigação carregamento: Retornar à análise do problema na tela que não carregava e concluir a investigação técnica.
  - \[Luiz Morais\] Finalizar criação dashboard: Concluir o card de criação do painel após revisar os comentários pendentes na tarefa.

  
  

### **Detalhes**

  - **Abertura e disponibilidade da equipe**: Luiz Morais e Gustavo Akira Uekita iniciaram a reunião na ausência de Henrique e Thaago, observando também que Érica retornará de férias na semana seguinte. A conversa abriu com uma reflexão sobre a percepção de aceleração do tempo e o aumento das demandas de trabalho devido à automação ([00:04:04](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.zcg69tmpprs7)).
  - **Segurança e automação com inteligência artificial**: Foi discutida a tendência crescente de automação em processos de teste de penetração (pen test) e os riscos associados à delegação excessiva de infraestrutura e código para a inteligência artificial, mencionando o uso de ferramentas como o Code Rabbit ([00:05:33](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.o441k3qepklh)). Luiz Morais e Gustavo Akira Uekita concordaram que a confiança excessiva em automações para delegar decisões críticas representa um risco ([00:06:51](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.tggzbez4jpd8)).
  - **Implementação de analytics no CJ Web**: Gustavo Akira Uekita reportou a conclusão da tarefa de injetar analytics via propriedades (props) para os componentes de residência, documentoscopia e biometria no CJ Web, um processo que não estava funcionando anteriormente devido à falta de padronização na injeção dos dados. A implementação foi aprovada por Mateus Alcovo e identificada através do Mixpanel ([00:08:03](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.8ac886d1uh0n)).
  - **Acesso a ferramentas de monitoramento**: Gustavo Akira Uekita e Luiz Morais confirmaram a importância de manter acesso ao Mixpanel e ao QuickSight. Foi ressaltado que o Mixpanel é a prioridade por oferecer uma visão focada na experiência do usuário e na operação, enquanto o QuickSight fornece uma visão de produto, sendo necessário solicitar acesso aos responsáveis caso necessário ([00:09:25](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.jwy7htcwomlj)).
  - **Migração de CI/CD conforme a ADR 0013**: Gustavo Akira Uekita informou que está na fase final da migração da integração contínua (CI) e entrega contínua (CD) para o novo padrão definido pela ADR 0013. As atividades incluíram a atualização do LocalStack para a versão 4.4.12 e a preparação para a migração do Redis, com previsão de implementação para a manhã da segunda-feira seguinte ([00:10:38](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.yrioryjno0k6)).
  - **Adição de testes de integração**: Gustavo Akira Uekita levantou a necessidade de incluir testes de integração no pipeline, que atualmente são ignorados ou executados apenas localmente ([00:10:38](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.yrioryjno0k6)). Embora o padrão já exista, Luiz Morais e Gustavo Akira Uekita decidiram que o assunto requer uma discussão mais ampla com a equipe completa antes de ser implementado, para avaliar se o esforço é viável neste momento ([00:15:54](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.k4od2yfzauf)).
  - **Adição de documentoscopia ao spike**: Gustavo Akira Uekita mencionou a tarefa de adicionar a documentoscopia ao spike, tendo já disponibilizado o desenho para revisão ([00:11:50](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.ucvjtgpn32ea)). O início da escrita das tarefas da solução aguarda a aprovação desse desenho ([00:12:48](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.j0mn30kc1b3i)).
  - **Correções de SDK e dashboard**: Luiz Morais identificou um problema com o Software Development Kit (SDK) na esteira de auto-app do CJ Web e já enviou a correção via Pull Request. Além disso, Luiz Morais está retomando a tarefa de criação de dashboard e a finalização do preenchimento dos check-ins, após ter priorizado os problemas de estágio (staging) que surgiram ([00:12:48](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.j0mn30kc1b3i)).
  - **Estratégia de InnerSource**: Gustavo Akira Uekita está realizando contribuições via InnerSource para facilitar o trabalho de outros times, especificamente adicionando o grupo de documentos ao evento de documentoscopia para facilitar a identificação de tipos de documentos na política ([00:14:37](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.n7kp401gnvmp)). Essas ações visam dar suporte a futuras mudanças na política de gerenciamento de documentoscopia ([00:15:54](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.k4od2yfzauf)).
  - **Padronização dos ambientes de implantação**: Luiz Morais e Gustavo Akira Uekita alinharam a compreensão sobre a nova estrutura de ambientes definida pela ADR 0013. Ficou definido que haverá um ambiente de sandbox/preview para testes individuais, o ambiente de stage para homologação e integração entre times, e o ambiente de produção, eliminando a necessidade de aprovação da liderança tecnológica para deploys em produção, já que o processo passa por revisão via Pull Request ([00:18:19](https://docs.google.com/document/d/1pNdsqqM8wKGTjPJvbIJNYbRmg0lBe_j-my9tDt8__t0/edit?ouid=108913238464406425154#heading=h.o1j8tlh1b7iy)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=e5v4ws76Z1oXS9pkeDMtDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 17, 2026

## **\[Trust\] Daily - Transcrição**

### **00:04:04**

  

**Luiz Morais:** A, bom dia. Tudo

**Gustavo Akira Uekita:** Bom dia, Luiz. Tudo bem?

**Luiz Morais:** bom?

**Gustavo Akira Uekita:** Beleza. Só espera um pouquinho que eu talvez o Henrique entre, né?

**Luiz Morais:** O Thaago não vai entrar, né?

**Gustavo Akira Uekita:** Não, o Thago vai profa, se eu não me engano, Thaago. A Érica, a Érica só volta semana que vem.

**Luiz Morais:** Passa rápido as férias. Até as

**Gustavo Akira Uekita:** Nossa senhora.

**Luiz Morais:** férias.

**Gustavo Akira Uekita:** Rapidão, ela já volta segunda-feira já.

**Luiz Morais:** Eu acho que nesse

**Gustavo Akira Uekita:** Caraca.

**Luiz Morais:** tempo é muita, muita coisa concorrendo com a nossa atenção e a percepção que o tempo passa tá cada vez mais rápida,

**Gustavo Akira Uekita:** Ah, sim. Eu tô,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** eu, por exemplo, desses últimos dois dias, eu tô fazendo três atividades diferentes. É, eu concluí uma das três já, já tô na metade da segunda e e uma tô só esperando vocês verem o desenho lá do da solução.

**Luiz Morais:** Quanto mais automa,

**Gustavo Akira Uekita:** B,

  
  

### **00:05:33**

  

**Luiz Morais:** quanto mais automação aparece, mais aparece

**Gustavo Akira Uekita:** nossa senhora.

**Luiz Morais:** tarefas.

**Gustavo Akira Uekita:** Quanto mais, quanto mais, quanto mais tempo me dão pra cabeça, mais rápido eu encontro um problema.

**Luiz Morais:** Tem um vídeo interessante, o o cara chega lá do no interior,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** na cidade, aí fala lá e aí o vendedor começa a oferecer S. geladeira, máquina de avar, microondas. Ele fala: "Uai, para que serve isso daí?" Ele falou: "É para economizar seu tempo. Você pode fazer outras coisas. Aí ele fala: "É, vou fazer outras coisas ou eu vou ter que gastar muito mais tempo trabalhando para pagar

**Gustavo Akira Uekita:** É,

**Luiz Morais:** você?

**Gustavo Akira Uekita:** é, é um bom ponto aquela hora. Ah, cara, o o que me impressiona é que, tipo assim, a gente tá cada vez mais automatizando as coisas, né? A gente tá automatizando até coisa de de segurança, né? Você viu que o pessoal lá de security tá tá fazendo automatização de processo de pen test? Então é,

**Luiz Morais:** Perce por aí.

**Gustavo Akira Uekita:** é interessante por um lado que nossa, a gente vai ter tudo testado.

  
  

### **00:06:51**

  

**Gustavo Akira Uekita:** Por outro lado, p\*\*\*\*, penest dependendo do penest às vezes é uso deixar para ya,

**Luiz Morais:** É, eu acho que vai começar a ser mais arriscado quando o pessoal delegar mais coisas,

**Gustavo Akira Uekita:** mas

**Luiz Morais:** dois, duas coisas, quando tiver muita infraestrutura nas mãos da IA em

**Gustavo Akira Uekita:** sì.

**Luiz Morais:** rede e quando as pessoas começaram a confiar demais e delegar muito

**Gustavo Akira Uekita:** É, por exemplo, você delegar, por exemplo, código com autorização de owner, por exemplo, para ir a não acho saudável não.

**Luiz Morais:** C Harbit já tá já tá com muito moral,

**Gustavo Akira Uekita:** E code rapt já é um já tá já é um pré-hwer já.

**Luiz Morais:** hein?

**Gustavo Akira Uekita:** Ele só não só não é de ele só não funciona em repositório específico, né? Mas ele já é um, ele já conta nos repositórios, como se fala, comparti. Isso já acho meio perigoso.

**Luiz Morais:** Aí coloca request changes ali. Dá uma moral

**Gustavo Akira Uekita:** É.

**Luiz Morais:** lá.

**Gustavo Akira Uekita:** Ah, e ele e ele tem mais poder que nós às vezes.

**Luiz Morais:** Pois é. Eu acho que Henrique não vai entrar não.

  
  

### **00:08:03**

  

**Gustavo Akira Uekita:** Justo. Bora tocar.

**Luiz Morais:** Ah, começa a dar pra direita agora. Tiago já falou dessas aqui lá no canal,

**Gustavo Akira Uekita:** Sei boa.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Eh, para Don eu movi a questão de implementar, injetar os analytics via props nas telas na para os componentes de renda, residência, documentoscopia e biometria. Não tava sendo injetado em CJ web os props de analytics, então não tava funcionando. Eu inetei eles via prop na própria página, né? Que diferentemente dos dasas próprias das próprias passadas pros outros componentes, a gente tem uma página específica dentro de CJ web. Então essa página que tiveria passar os próprios, em vez de eu ser injetado de forma padronizada, né, como os outros que só são via rota. Ã, eu já fiz isso, Mateus Alcovo aprovou, já foi para Doni. Isso foi uma até que foi rápido de identificar. Eh, eu eu identifiquei isso a partir do Mixpanel. Eu consegui acesso, graças a Deus.

**Luiz Morais:** tá mandando pro mix panel O

**Gustavo Akira Uekita:** É, agora eu eu eh mixp,

  
  

### **00:09:25**

  

**Luiz Morais:** Pixite

**Gustavo Akira Uekita:** esses casos são mix panel por causa que eles vão pro segment aí. Segue o quickite.

**Luiz Morais:** já tem acesso a o Pixite

**Gustavo Akira Uekita:** Sim, eu também tenho.

**Luiz Morais:** abrir

**Gustavo Akira Uekita:** Eh, abre e pede pro Henrique. Abre e já manda o link pro Henrique. O Henrique já aprova e a área responsável aprova também, né? Normalmente eles são rápidos. Eh, principalmente mix panels. O, o quickite demorou um pouquinho, mas aí qualquer coisa você só manda no slack de quem for responsável e ele aprova normalmente.

**Luiz Morais:** M.

**Gustavo Akira Uekita:** Mas eh eu recomendo principalmente MXPEL por causa que é uma coisa que afeta mais a gente. O Quicksite é interessante pra gente ter a visão de produto,

**Luiz Morais:** Угу.

**Gustavo Akira Uekita:** mas o mais importante pra gente é a visão do mixpanel por causa que é uma visão do usuário, né? Então é visão de experiência. Eh, querendo ou não, a gente é mais operacional. Ã, a próxima tarefa que eu tô fazendo neste momento é a parte de de emigrar os nossos ICD para trust, de trust para o novo padrão, né, da DR0013.

  
  

### **00:10:38**

  

**Gustavo Akira Uekita:** Eu já tô, eu já tô nos finalmentes, já, já rodei a P inteira praticamente de testes, a, a atualização do local stack para 4.4.12. Já já fiz um monte de testes em relação a isso, já fiz relação a também do Reds também, que é outra coisa que a gente vai migrar. Eu vou recomendar a gente com depois mais uma tarefa pra gente começar a ter os integration tests, tá? a gente ainda, a gente ignora eles normalmente, a gente normalmente roda isso local e depois e não tem nenhuma coisa para fazer rodar no CI. Eh, isso vai depender muito se a gente vai querer isso ou não. Eu vou colocar atividade pra gente discutir, tá? Então, é mais uma atividade pra gente discutir se vale a pena ou não colocar no CI, mas já tem um padrão definido para isso, tá? Então já tem lá o integration testes. Se aí ele roda se existir. Se não existir ele só coloca como job cancelado. Mas já tá praticamente pronto. Eu já tô testando isso tudo. Eu não vou colocar isso paraa produção essa semana mesmo, aprovado, tá?

  
  

### **00:11:50**

  

**Luiz Morais:** É isso que eu ia falar. Vou deixar boa.

**Gustavo Akira Uekita:** Mas eu vou colocar segunda-feira de manhã. Bom, eu sei como é os ciscos e eu não quero ficar na outra semana aqui não. Então, e como é uma tes que até que grande,

**Luiz Morais:** Так.

**Gustavo Akira Uekita:** eu coloquei todos os detalhes aí, tá? Se vocês quiserem ler depois, é uma é um é uma um lugar bem grande, tá? São mudanças bem significativas, elas não são impactantes para o funcionamento, mas elas são impactantes pro CD. Então, é interessante dar uma lida. Mas eh o PR também já tá bem bem descritivo em relação às mudanças. Beleza?

**Luiz Morais:** Beleza, então.

**Gustavo Akira Uekita:** A última coisa a fazer é adicionar documentoscopia da certa o spike. Eu coloquei o desenho lá para vocês darem uma olhada. Eu vou escrever a tarefa daqui a pouquinho, já que eu criei a tarefa também.

**Luiz Morais:** Uhum. terminar o o preencher o chequinho aqui.

**Gustavo Akira Uekita:** Mas

**Luiz Morais:** Já preenchi o meu. Falta só última parte do do Henrique.

  
  

### **00:12:48**

  

**Gustavo Akira Uekita:** boa,

**Luiz Morais:** Já reviso

**Gustavo Akira Uekita:** boa. Mas aí revisando isso, eu já aí eu já revisado o desenho, aprovado o desenho,

**Luiz Morais:** aqui.

**Gustavo Akira Uekita:** eu já começo a fazer a parte do de digitação de spike em si. Já tô fazendo, mas como ainda o desenho não foi aprovado, eu já eu tô meio que dando uma segurada na escrita das tarefas, da solução em si, porque depende muito do desenho. da minha parte é isso.

**Luiz Morais:** A minha parte eu identifiquei que a Ô tava com problemas de SDK na nova esteira de autoep lá no J. Ahã. Não tava, tava dando um erro lá que não era aparente porque nesse fluxo estava SDK ID. Como components eh tá com Gabriel de férias, já mandei esse PR também, já resolveu. O Felipe de Aut me procurou também porque tava com aquela tela aguarde carregando e não saía. Eu abri essa outra, esse outro card aqui para investigar. A princípio identifiquei a diferença de versões o SD que tá em produção trash apps, já subi um PR com deploy em stage, mas o comportamento persistiu e eu tive que dar um tempo, colocar essa tesque de lado para poder finalizar o chequin, preenchimento do checkin.

  
  

### **00:14:37**

  

**Luiz Morais:** Agora aqui da da um pouco mais próximo da bolsa. Vou retornar para ela e finalizar.

**Gustavo Akira Uekita:** Boa.

**Luiz Morais:** Vou ver os comentários que você colocou lá também. Eh, também estava com essa de criação de dashboard,

**Gustavo Akira Uekita:** О.

**Luiz Morais:** finalização dela também, mas ela ficou de lado tanto por causa desses dois problemas que apareceram stage, quanto também para preenchimento do chequin. Mas eu já preenchi o meu, já estou no quarto e último ponto de preenchimento do Henrique, que questão de minutos, eu encerro e já retorno essas duas, priorizando aquelas revisões para não ter gargala. A minha parte era só

**Gustavo Akira Uekita:** Eh Em relação aos psías,

**Luiz Morais:** isso.

**Gustavo Akira Uekita:** eu só vou deixar para anotar, tá? Eu provavelmente vou adicionar mais um inner search pra gente fazer lá em decision para adicionar o document group do evento de documentos copia manager para ficar mais fácil de identificar o tipo de documento fe o tipo de documento lá na política. Isso já vai ajudar eles.

**Luiz Morais:** Oh.

**Gustavo Akira Uekita:** Eh, também já vou deixar preparado isso paraa próxima política que a gente vai ter que fazer, que é a mudança na política de documentoscopia manager em si para certa. Isso já vai dar um apoio pro time,

  
  

### **00:15:54**

  

**Luiz Morais:** M.

**Gustavo Akira Uekita:** pro pessoal e também porque dej não tá com muito capacity neste momento. Tanto tanto, na verdade que eu recomendo que eu tô fazendo os inner sources para facilitar pros times pros outros times também. Tô fazendo, fiz o inner CJ web, né, que é pro time de orquestration. Tô fazendo iners agora. Vou fazer mais iners lá em 10. Já fiz três iners 10, na verdade eu tô indo pro quarto. E esses inner sources tão dando bastante contexto para mim, para eu também se precisar o time e a gente consegue verificar o que dá para fazer. Beleza.

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** Boa. Mais algum

**Luiz Morais:** Beleza.

**Gustavo Akira Uekita:** ponto?

**Luiz Morais:** Não, sobre eh não é um ponto que eu tô falando

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** eh sobre a questão do teste de integração.

**Gustavo Akira Uekita:** Ah, test de trush,

**Luiz Morais:** É, eu concordo que precisa,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** só que acho que é vale a gente discutir numa voz dele que tenha mais pessoas, mas é algo meio que padrão que tem que ter, né?

**Gustavo Akira Uekita:** Uhum.

  
  

### **00:17:12**

  

**Luiz Morais:** É uma boa prática,

**Gustavo Akira Uekita:** Concordo.

**Luiz Morais:** mas é melhor a gente não tocar nesse

**Gustavo Akira Uekita:** Ah, não. Sim.

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** A gente discute quando tiver, quando o pessoal tiver aqui, a gente discute com Henrique, com o Thiago e o aí a gente vê o melhor caminho. Mas por enquanto eu vou deix eu vou deixar SPR sem as integration testes. Eu vou criar uma atividade separada pra gente tempo, né, também de fazer, verificar, escrever as integration tests também, né, que a gente só tem acho que umas três integration tests. Mas querendo, mas querendo ou não, isso não impacta ness na tarefa que eu tô fazendo agora, porque a primeira tarefa é só migração, né? A gente pode fazer tarefas de melhoria posteriormente.

**Luiz Morais:** О. Tô aproveitando que entrou nisso daí, eh,

**Gustavo Akira Uekita:** О.

**Luiz Morais:** eu ainda vou ter que dar lida no ADR, mas o padrão que tá lá em esteja é para pergunta,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** tem um uma pessoa que aprova, mas em produção ficar sem uma pessoa que aprova,

**Gustavo Akira Uekita:** E eh eh o

**Luiz Morais:** tipo dois a já foi.

  
  

### **00:18:19**

  

**Gustavo Akira Uekita:** padrão eh o que que acontece? O que o padrão da DR003 é o seguinte. Produção não tem aprovação por causa que passou por PR. Então você admite que o PR já é aprovação, então produção não vai ter esse gargalho de pedir paraa liderança. Staing eles tem dois caminhos de de fazer deploy stage via merge na master, né? Beleza? O CD vai fazer essa parte e também via PR, só que via PR, como não teve aprovação ainda, eles querem que tenha uma aprovação da de technological leadership, que seria tanto a parte do Aurélio, Eduardo Costa, Principles no geral, principles é principles steps, não tá, mas é principles Ah, não, step também é principal stuffs e é stff mais praticamente principal

**Luiz Morais:** deve ser mais, né?

**Gustavo Akira Uekita:** distinguish de entre outros. Isso para stage, para preview não

**Luiz Morais:** Isso nós vamos ter o ambiente de preview,

**Gustavo Akira Uekita:** preciso.

**Luiz Morais:** não precisa, nós podemos fazer o teste do preview, então não temos endimento por causa disso.

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** É em não precisamos nos preocupar porque vai ter atualização automática com deploy em produção.

  
  

### **00:19:45**

  

**Luiz Morais:** A menos quando a gente queira fazer um teste ou homologação que vai envolver um outro consumidor da gente, colocar lá subir a produção e aqui a gente vai precisar disso,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** porque vai ser situações pequenas e o cara não vão deve demorar para dar uma então acho que vai ser legal.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** О.

**Gustavo Akira Uekita:** a a visão desse ADR é para manter a estabilidade de stage por causa que tá virando bagunça. De acordo com até o próprio PR, eles falaram que stage deixou de ser uma entrega uma um para teste de integração, começou a ser para testes aleatórios, ou seja, testes de componentes do próprio time, que não faz sentido para pra maioria das vezes, porque outros times dependem de outros times também. Então você pode acabar atrapalhando testes de outros times. E isso vem com uma premissa de previews, que é um padrão do frontend já, né, que o front end de muitas de muitos repositórios já tem o ambiente de preview. E agora a gente padronizou pro back endw nossos testes do time em si. ST realmente está para, como você falou, a gente vai estar mais para testes de integração com outros times, ter, por exemplo, uma mudança que pode quebrar outro time, a gente quer testar primeiro.

  
  

### **00:21:05**

  

**Gustavo Akira Uekita:** Aí beleza, é realmente uma é uma situação pra gente fazer o uma um deploying stage antes de subir o pé. Mas para mudanças do dia a dia que não tem ninguém consumindo, que não tem impacto sobre outros times, eu eu só previ já vai

**Luiz Morais:** É,

**Gustavo Akira Uekita:** bastando.

**Luiz Morais:** no caso ficou como aquele padrão que a gente tinha conversado um ambiente sandbox para nossos testes que vai ser chamado de preview,

**Gustavo Akira Uekita:** Uhum. Sim.

**Luiz Morais:** o ambiente de homologação que vai ser o de stage e o de produção,

**Gustavo Akira Uekita:** Isso sim.

**Luiz Morais:** três ambientes massa. Tô legal agora então já chegou aquilo que tinha pensado. Maravilha melhor

**Gustavo Akira Uekita:** É, e a gente não precisou pedir para ninguém, não teve que aprendir. E graças a Deus foi melhor ainda.

**Luiz Morais:** ainda.

**Gustavo Akira Uekita:** A gente só tá seguindo o novo padrão.

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** Boa,

**Luiz Morais:** fechou, né?

**Gustavo Akira Uekita:** fechou.

**Luiz Morais:** Valeu,

**Gustavo Akira Uekita:** Valeu,

**Luiz Morais:** Akira,

**Gustavo Akira Uekita:** Luiz.

**Luiz Morais:** até mais.

**Gustavo Akira Uekita:** Até mais. Ciao. Ciao.

  
  

### **A transcrição foi encerrada após 00:22:09**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr