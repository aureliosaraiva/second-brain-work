# **ð Observações**  

 jun. 29, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA2MjlUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?usp=drive_web&tab=t.7f2yvpqxt3bq) 

  
  

### **Resumo**

O encontro abordou a finalização de componentes de renda e ajustes táticos nos fluxos de sistemas corporativos.  
  
**Desenvolvimento e Integração de Sistemas**  
A implementação do componente de renda avança para a fase de testes, enquanto o kit de ferramentas para microsserviços centraliza requisições REST para garantir consistência. O backoffice de residência está praticamente concluído após a geração de arquivos essenciais.  
  
**Otimização de Hardware e Processos**  
Foi identificado que a limitação de 16GB de memória RAM impacta a produtividade, sugerindo a adoção de hardware mais robusto. A equipe validou que formulários de aquisição devem tratar a ausência de profissão como erro de sistema.  
  
**Ajustes de Requisitos e Prazos**  
Alterações nos requisitos de front-end, como a simplificação de modais de reprovação, resultaram no adiamento de funcionalidades complexas para focar em entregas imediatas. A integração de decisões assistidas sofreu pausas devido a refatorações necessárias na comunicação entre camadas.

  
  

### **Próximas etapas**

  - \[Gustavo Akira Uekita\] Criar Controller e Service: Desenvolver um novo controller em data decision data provider e um service correspondente.
  - \[Gustavo Akira Uekita\] Migrar Integrações: Transferir integrações externas, como as de document e 10, para o Microservice Tool Kit.
  - \[Gustavo Akira Uekita\] Alinhar Testes: Conversar com Vinicius sobre o status da integração e dos testes realizados no widget.
  - \[Luiz Morais\] Atualizar PR: Ajustar o pull request referente à modal de motivos conforme as novas definições da reunião.
  - \[Thiago Lobo Da Silva\] Auxiliar Akira: Colaborar com Gustavo Akira Uekita na execução e finalização das tarefas pendentes.
  - \[Mateus Alcova, Luiz Morais\] Coordenar Tarefas: Alinhar a distribuição de tarefas para a implementação de renda e anexos de documentos.

  
  

### **Detalhes**

  - **Desenvolvimento do Componente de Renda**: Gustavo Akira Uekita explica que a implementação do componente de renda está sendo finalizada, restando apenas os testes para os cenários de funcionário público, PJ e aposentado/pensionista. Gustavo confirma que os testes de residência e de renda fixa e variável já foram concluídos e o sistema está funcionando corretamente ([00:02:12](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.op2canoga1af)). Além disso, a equipe precisa normalizar a política e continuar o trabalho no "innercing" destinado aos times de Solutions e Risk ([00:03:45](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.fkkudp5omkoi)).
  - **Limitações de Hardware e Equipamentos**: Thiago Lobo Da Silva e Gustavo discutem problemas de performance em seus computadores, que possuem 16GB de memória RAM, relatando travamentos ao rodar simultaneamente Docker, IntelliJ e Chrome. Eles avaliam a possibilidade de solicitar modelos MacBook M4 com 32GB de RAM para melhorar a produtividade, mencionando que as equipes de design e de desenvolvimento mobile já realizaram essa atualização de hardware ([00:04:55](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.p31o4wynhrhy)).
  - **Validação de Profissão em Leads**: Guilherme Malinski levanta uma questão sobre a possibilidade de um lead ser criado sem uma opção de profissão informada no formulário de aquisição. Gustavo e Guilherme concluem que, como o formulário exige o preenchimento desta informação, esse cenário não deve ocorrer, mas concordam que, caso aconteça, o sistema deve tratar como um erro identificável ([00:07:18](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.rhk3bva5jdlx)).
  - **Análise Tática e Expectativas para o Jogo**: Os participantes conversam sobre suas previsões para o jogo da seleção brasileira contra o Japão, compartilhando análises táticas sobre as dificuldades do Brasil contra times que adotam blocos baixos na defesa ([00:08:19](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.tpdwdvxps5n)). A discussão inclui uma reflexão sobre a influência do estilo de jogo de técnicos italianos, como Ancelotti, na equipe e a falta de criatividade no meio-campo ([00:10:20](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.qnvj95bky4m9)).
  - **Microservice Toolkit**: Gustavo explica que o Microservice Toolkit é uma biblioteca centralizada utilizada para padronizar todas as requisições REST dentro da Creditas ([00:12:23](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.7zf4en5s0az2)). O objetivo é garantir que todas as plataformas e unidades de negócio integrem seus serviços de forma consistente, utilizando as mesmas bibliotecas e mantendo as atualizações de versões automatizadas sempre que possível ([00:13:32](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.nexzaav29gpb)).
  - **Teste e Integração de Documentação**: Gustavo detalha os planos para realizar os testes de integração dos tipos de renda restantes, reiterando que o foco atual é a fase de testes, já que as implementações foram concluídas ([00:14:46](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.44xiv05ftcdc)). Guilherme confirma com Gustavo que o componente de residência já está funcional, com o upload operando corretamente ([00:17:37](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.dsr51xb3arm5)).
  - **Status do Backoffice de Residência e Renda**: Guilherme informa que o trabalho de backoffice de residência, conduzido por Luiz Morais e Mateus Alcova, está quase finalizado, faltando apenas ajustes nos motivos e testes complementares. Sobre o módulo de renda, Guilherme relata que houve um refinamento na regra de renda confirmada e a equipe está empenhada em finalizar essas tarefas até quarta-feira ([00:17:37](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.dsr51xb3arm5)).
  - **Progresso Individual das Tarefas**: Thiago relata que a política foi concluída e está aguardando apenas a validação da mudança no evento ([00:18:38](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.s8a6ajadt1ge)). Gustavo destaca que terminou a integração de renda, passando agora a focar nos testes locais via BFFs de stage, enquanto continua o trabalho no "innercing" do \*decision data provider\* ([00:19:49](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.i6nr4l3uo3zd)).
  - **Integração da Modal de Decisão Assistida**: Luiz Morais discute o progresso na integração da modal de decisão assistida, mencionando a necessidade de refatorações devido a mudanças na comunicação entre \*front-end\* e \*back-end\* ([00:22:33](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.6mux9z944e4b)). Luiz aponta que, após uma reunião, novos campos e \*endpoints\* solicitados foram postergados para uma versão futura, bloqueando temporariamente algumas tarefas específicas ([00:24:05](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.a6jt925qekdo)).
  - **Finalização do Backoffice de Residência**: Mateus Alcova reporta a conclusão do backoffice de comprovante de residência, que resultou na geração de 90 arquivos e na abertura de três \*pull requests\* ([00:25:26](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.lqm9r3jjyt6r)). Mateus e Luiz acordam conversar posteriormente para definir a responsabilidade pelas tarefas de renda, visando aproveitar o contexto que Mateus já possui para otimizar a entrega ([00:26:33](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.p848je3sdmy)).
  - **Ajustes de Requisitos e Prazos**: Erika Miwa Takahama apresenta mudanças nos requisitos de \*front-end\*, incluindo a remoção da necessidade de motivos detalhados nas modais de reprovação e pendência, passando a utilizar apenas a opção "outros" ([00:26:33](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.p848je3sdmy)). A equipe concorda que estas alterações, junto com a decisão de simplificar a atualização de renda, resultam no adiamento de funcionalidades mais complexas para após o dia 6, focando na entrega imediata necessária ([00:29:03](https://docs.google.com/document/d/1-aQAMIv335A-gYJ7POlQYjgMMZUMgoxuNyDh2n3MhE8/edit?ouid=108913238464406425154#heading=h.q23lp73lir3x)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=0-Q7suo0jO2miTFluSWeDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 29, 2026

## **\[Trust\] Daily - Transcrição**

### **00:02:12**

  

**Thiago Lobo Da Silva:** Fala.

**Gustavo Akira Uekita:** Fac tranquilo.

**Thiago Lobo Da Silva:** E aí? Beleza.

**Gustavo Akira Uekita:** Ele é você. Alô.

**Thiago Lobo Da Silva:** Alô. Alô. Tá me ouvindo?

**Gustavo Akira Uekita:** Agora sim. Boa.

**Thiago Lobo Da Silva:** Boa.

**Gustavo Akira Uekita:** É, agora só. Nossa Senhora, quanta coisa para fazer, cara. Nossa senhora.

**Thiago Lobo Da Silva:** hoje eu vou te apoiar aí acabando esse

**Gustavo Akira Uekita:** Uhum.

**Thiago Lobo Da Silva:** Sì.

**Gustavo Akira Uekita:** Aí, aí eu só vou ter que agora fazer um novo. Eu tô, eu vou ter que fazer um controller em 10, em data decision data provider. Vou ter que fazer um service novo também

**Thiago Lobo Da Silva:** Угуm.

**Gustavo Akira Uekita:** no e vou e vou ter que e da parte componente de renda, só falta testar a de funcionário público, a de PJ e a de aposentado, pensionista.

**Thiago Lobo Da Silva:** Угуm.

**Gustavo Akira Uekita:** Eh, por, mas eu já testei a de CBT, tanto mandando só o mandando só a renda fixa ou a ou renda fixa mais renda variável.

  
  

### **00:03:45**

  

**Gustavo Akira Uekita:** Já consegui testar os dois, tá funcionando certinho. Então, tecnicamente,

**Thiago Lobo Da Silva:** No.

**Gustavo Akira Uekita:** a primeira entrega tá pronta assim, né, entre aspas, né, que é componente de renda e componente de residência. Aí precisa só duas coisas.

**Thiago Lobo Da Silva:** Aha.

**Gustavo Akira Uekita:** Ã, normalizar a parte da política, né? A gente tem que criar política e terminar os inerci que eu tô fazendo em 10. né? Eu chamo de 10, mas é pro time, é pro time, tá? Então, tipo, é para solutions ou Risk,

**Thiago Lobo Da Silva:** M.

**Gustavo Akira Uekita:** é, tem, não vou lembrar o nome deles, não. É o time lá do Max, da da Lí. Uma hora eu decoro. Uma hora eu decoro o nome do time

**Thiago Lobo Da Silva:** É, mano,

**Gustavo Akira Uekita:** deles.

**Thiago Lobo Da Silva:** eh, vamos dividir as tarefas aí porque aprovando aquela mudança no evento lá, já tô livre.

**Gustavo Akira Uekita:** Uhum.

**Thiago Lobo Da Silva:** Só uma mais uma dúvida off topic aqui. Você usa MAC, né?

  
  

### **00:04:55**

  

**Gustavo Akira Uekita:** Sim,

**Thiago Lobo Da Silva:** O seu é 16 ou 32?

**Gustavo Akira Uekita:** eu acho que é 16. Deixa eu só checar aqui rapidinho. 16 GB.

**Thiago Lobo Da Silva:** 16 tá batendo no limite também já,

**Gustavo Akira Uekita:** Nossa,

**Thiago Lobo Da Silva:** hein?

**Gustavo Akira Uekita:** eu já eu já vi meu meu o meu PC travar, cara.

**Thiago Lobo Da Silva:** Não tá travando esses dias também.

**Gustavo Akira Uekita:** Você acredita?

**Thiago Lobo Da Silva:** Meu cara, se vou falar para vocês, se eu abro o Chrome aqui e abro o Intell J, ele

**Gustavo Akira Uekita:** Não,

**Thiago Lobo Da Silva:** já

**Gustavo Akira Uekita:** ele já ele ele já começa a apitar um pouquinho quando a gente quando a gente coloca tudo. Então já era. Quando eu coloco Docker,

**Thiago Lobo Da Silva:** nossa,

**Gustavo Akira Uekita:** IntelJ, Chrome,

**Thiago Lobo Da Silva:** o Docker dá vontade de pagar ele às vezes,

**Gustavo Akira Uekita:** poxa,

**Thiago Lobo Da Silva:** porque o que o Virtualization toma de RAM lá,

**Gustavo Akira Uekita:** nossa senhora.

**Thiago Lobo Da Silva:** sei que é pedido demais, talvez, mas podia ter um refresh aí, né?

  
  

### **00:05:47**

  

**Gustavo Akira Uekita:** Podia.

**Thiago Lobo Da Silva:** Podia rolar um refresh, cara.

**Gustavo Akira Uekita:** Ah, podia rolar bastante coisa, na verdade.

**Thiago Lobo Da Silva:** Ó, esse que eu tô é um M1 2020, mano. Já

**Gustavo Akira Uekita:** Eu eu acho que o meu

**Thiago Lobo Da Silva:** tá.

**Gustavo Akira Uekita:** também.

**Thiago Lobo Da Silva:** A gente podia pegar um M4 aí, 32.

**Gustavo Akira Uekita:** Sim.

**Thiago Lobo Da Silva:** Aí ficaria lindo a

**Gustavo Akira Uekita:** Aí dram do

**Thiago Lobo Da Silva:** coisa.

**Gustavo Akira Uekita:** dram.

**Thiago Lobo Da Silva:** Eu sei que a Érica trocou ano passado. Eles trocaram do time de design.

**Gustavo Akira Uekita:** O, eu sei que o time de como se fala mesmo? aquele o time que fica responsável

**Thiago Lobo Da Silva:** Ja.

**Gustavo Akira Uekita:** por mobile. O pessoal de app,

**Thiago Lobo Da Silva:** Mhm.

**Gustavo Akira Uekita:** eles trocaram para M4 também, que é que é

**Thiago Lobo Da Silva:** Tem que começar a falar com o Henrique a gente também usa mobile também não tá

**Gustavo Akira Uekita:** o V,

**Thiago Lobo Da Silva:** renderizando.

**Gustavo Akira Uekita:** eu vou tentar cara, eu vou bem sincera que tô querendo uma M4 aí

  
  

### **00:07:18**

  

**Thiago Lobo Da Silva:** Ah, mas pior que é verdade,

**Gustavo Akira Uekita:** ajudar só não

**Thiago Lobo Da Silva:** mano. Se a gente vai renderizar mobile aqui, não vai, tá ligado?

**Gustavo Akira Uekita:** dá.

**Thiago Lobo Da Silva:** Só não dá. No Mercado Livre eles dão o PC depois de de um tempo de casa, né?

**Gustavo Akira Uekita:** Угуm.

**Thiago Lobo Da Silva:** Bem legal. Um amigo meu trabalha lá, ele falou isso. Não sei se o pessoal tá na outra cal. Eu tive que sair rapidão porque minha internet tá bem ruim. Daí eu até pra sala aqui.

**Guilherme Malinski:** E aí, galera,

**Thiago Lobo Da Silva:** Aí pessoal,

**Guilherme Malinski:** bom dia.

**Gustavo Akira Uekita:** Onde é?

**Thiago Lobo Da Silva:** e aí beleza?

**Guilherme Malinski:** Beleza, então.

**Gustavo Akira Uekita:** Não.

**Guilherme Malinski:** Ô, Gu, existe caso de vir lá para opção não informada.

**Gustavo Akira Uekita:** Ah, não. Eu tô pensando se

**Guilherme Malinski:** Ah, tá. É porque eu fiquei com medo daí,

**Gustavo Akira Uekita:** vier.

**Guilherme Malinski:** porque hoje para todo lead ser criado por aquis, ele tem que informar uma profissão lá em na no lead form aquisição, sabe?

  
  

### **00:08:19**

  

**Guilherme Malinski:** Então eu acho que nem vai chegar esse cenário aí,

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** mas é até bom paraa gente identificar,

**Gustavo Akira Uekita:** Se chegar vai dar erro.

**Guilherme Malinski:** né? Quando der algum problema, a gente já sabe que tá rolando. Beleza? Yeah.

**Gustavo Akira Uekita:** Uhum.

**Thiago Lobo Da Silva:** E o qual que é o bolão de vocês pro jogo?

**Gustavo Akira Uekita:** 2 a 1.

**Guilherme Malinski:** 2 a um também,

**Gustavo Akira Uekita:** Brasil.

**Thiago Lobo Da Silva:** Para mim é 2 a 0, mas não toma gol.

**Guilherme Malinski:** pô. Tomara, viu, mano? Porque o Japão tá na tá na melhor fase da vida deles,

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** né, mano?

**Gustavo Akira Uekita:** não é nem pelo Japão que tá na melhor fase da vida deles.

**Guilherme Malinski:** p\*\*\*\*.

**Gustavo Akira Uekita:** É que eu não confio nas nossas nossos

**Thiago Lobo Da Silva:** É,

**Gustavo Akira Uekita:** volantes.

**Thiago Lobo Da Silva:** na zaga eu acho que tá Parquinhos tá bem e o Gabriel Magalhões

**Gustavo Akira Uekita:** Nossos volantes estão de sacanagem.

**Thiago Lobo Da Silva:** agora

  
  

### **00:09:11**

  

**Gustavo Akira Uekita:** Toda hora tem alguém um contra um contra um zagueiro, eu falo: "É, ele foi o melhor zagueiro do mundo, mas um contra um é pegado,

**Thiago Lobo Da Silva:** é pegada.

**Gustavo Akira Uekita:** porque qualquer coisinha, qualquer errinho do zagueiro no um contra um acabou, né? É gol\!

**Guilherme Malinski:** E aí,

**Gustavo Akira Uekita:** Porque o goleiro também não vai fazer um milagre. O Alisson não faz milagre, né, gente?

**Guilherme Malinski:** Só se for o vozinha contra a Espanha. Aí vira leão,

**Gustavo Akira Uekita:** Aí vira não,

**Guilherme Malinski:** né?

**Gustavo Akira Uekita:** mas e mas assim,

**Thiago Lobo Da Silva:** Так.

**Gustavo Akira Uekita:** nossa senhora, a gente, por exemplo, eu eu tava calculando eh as possibilidades, né, tipo, ah, um dois a um, legal, vai ser bacana. O meu medo é que, tipo assim, o Japão vai fazer o que ele faz, que a gente não joga muito bem assim, que é um bloco baixo mesmo, tipo um bloco baixíssimo e eles esperarem a gente jogar porque a gente não tem o

**Guilherme Malinski:** É.

**Gustavo Akira Uekita:** o beleza, a gente tem o Vin Júnior, etc.

  
  

### **00:10:20**

  

**Gustavo Akira Uekita:** Mas assim, nosso time não é um time muito criativo. A gente taca paraa frente e espera os caras correr. É mais ou menos o que a gente faz com todos os jogos. Tipo, a gente vai ver os gols que a gente fez contra a Escócia. Eh, a gente deu a bola pros caras e os caras errou na saída de bola e uma correria do Vini Júnior. Então, tipo, se for um time muito fechado, o Brasil sofre porque porque o H,

**Thiago Lobo Da Silva:** Sofre, sofre. Eh

**Gustavo Akira Uekita:** até o Haiti jogou assim. O, o Haiti foi ele veio meio que linha média. Eu achei muita loucura por parte do Haiti. Eu falei assim: "Nossa,

**Thiago Lobo Da Silva:** ja

**Gustavo Akira Uekita:** os cara tem linha média contra a gente, nós tá mal, hein? Nós tá valendo nada. White tá em linha média contra a gente. Nós não tá valendo nada.

**Thiago Lobo Da Silva:** n foram usar

**Guilherme Malinski:** É, pelo que você falou, se o se o Japão jogar bem recuado ali, vai ser meio chato do jogo, né?

  
  

### **00:11:25**

  

**Guilherme Malinski:** Porque o o Brasil joga bem nesse contra-ataque aí mesmo, tá ligado? Quando os caras erra alguma coisa da linha de da linha do meio pra frente, a gente vai e corre, faz a correria lá no meio do jogo para poder entrar na área e fazer o gol,

**Gustavo Akira Uekita:** Sim,

**Guilherme Malinski:** tá ligado? Mas eu vejo que quando tá muita gente ali acumulada nesse nesse fundo ali do do gol, não sai muita coisa dali não, mano.

**Gustavo Akira Uekita:** é que é difícil, né? Porque tipo,

**Guilherme Malinski:** É.

**Gustavo Akira Uekita:** os times do Anchelote,

**Guilherme Malinski:** M.

**Gustavo Akira Uekita:** né? Os times que o Antielot gosta de fazer são times de contra-ataque e de pressão alta, né? uma pressão alta, mas só que se o Japão ficar chutando a bola pra frente, torcer para um contra-ataque e nós ter que criar alguma coisa, não é muito o estilo do Antilote. O Ancelote gosta de um time muito muito compacto atrás

**Thiago Lobo Da Silva:** Да.

**Gustavo Akira Uekita:** e de correria, típico de técnico italiano também, né? A gente contratou um técnico italiano, ele vai jogar como técnico italiano joga.

  
  

### **00:12:23**

  

**Gustavo Akira Uekita:** Eh, linha linha m linha média alta junto com-ataque de

**Thiago Lobo Da Silva:** Totalmente

**Gustavo Akira Uekita:** correria. Não é muito estilo de Brasil, né? O Brasil gosta muito de ter a bola no pé e tentar fazer criativo, mas não é muita característica hoje em dia.

**Thiago Lobo Da Silva:** nem tem para isso mais, né?

**Gustavo Akira Uekita:** Ah,

**Thiago Lobo Da Silva:** Meio campo vazio.

**Gustavo Akira Uekita:** o meio campo parece que morreu metade.

**Thiago Lobo Da Silva:** Ô, ô, Akira, o que, o que que é esse? Eu nunca fui muito ao fundo. O que que é esse microservice do

**Gustavo Akira Uekita:** O Microsoft do Kit,

**Thiago Lobo Da Silva:** kit?

**Gustavo Akira Uekita:** ele é meio que uma biblioteca pra gente centralizar todas as requests dos nossos serviços dentro da Creditos. O que que acontece?

**Thiago Lobo Da Silva:** Угуm.

**Gustavo Akira Uekita:** Toda requisição Rest eh tem que ter uma representação do Microsoft to kit para as pessoas se integ para as outros serviços se integrar de forma mais fácil. A ideia é que todas as plataformas estejam dentro do microservice do kit para que uma BU, por exemplo, quando vai fazer uma integração, ela esteja no padrão da Creditas.

  
  

### **00:13:32**

  

**Gustavo Akira Uekita:** Então, todo mundo vai estar usando a mesma a mesma integração do mesmo jeito,

**Thiago Lobo Da Silva:** Угу.

**Gustavo Akira Uekita:** com as as mesmas vantagens, as mesmas desvantagens dentro do COT, tá? O Microsoft Sol Kit é só para serviços não tem para outros tipos de serviço. E ele é uma biblioteca central tanto para nós quanto para des quanto para outros serviços. Tanto que a gente tem que atualizar o Microsoft do Kate periodicamente. A gente faz, não, a gente deveria, mas assim,

**Thiago Lobo Da Silva:** M.

**Gustavo Akira Uekita:** com o tempo que a gente tem, não é, não é não é nenhum sacrilégio a gente atualizar de acordo com a demanda. Quando a gente tiver um tempinho a mais, a gente para e atualiza isso periodicamente, da forma correta, etc.

**Thiago Lobo Da Silva:** Угу.

**Gustavo Akira Uekita:** Mas a ideia era que cada vez que tivesse uma atualização de end point ou de resposta, né, qualquer coisa de entrada ou saída, eh tivesse uma atualização no Microsoft Kit e aumentava uma versão lá. Graças a Deus que Microservice do Kix hoje a gente atualiza a versão automática. Antigamente a gente tinha que fazer isso na mão, eu tinha que escrever lá no grad.

  
  

### **00:14:46**

  

**Gustavo Akira Uekita:** Hoje em dia é automático, você só abre o PR e tudo vai certinho. Graças a Eu perdi as contas de quantas vezes eu quase eu quase subi um PR porque sem atualizar a versão o Eduardo Costa tava assim, então tem que atualizar a versão. Eu Ah, verdade. Boa. Mas cara, assim, é uma coisa mais, como se fala?

**Thiago Lobo Da Silva:** Угуm.

**Gustavo Akira Uekita:** é uma coisa mais secundária que é importante para times, por exemplo, de BU que realmente utilizam, tem gente que não utiliza, mas eh todos deveriam na teoria utilizar o Microsoft Kit. Tanto que uma das iniciativas que eu vou colocar depois é a gente migrar todas as integrações que a gente não tá usando, Microsoft to kit pro Microservice do Kit, por exemplo, de document, que é o que a gente tá usando um client próprio, mas a gente devia tá usando o platform document que existe lá dentro de do Microsoft to kit, a integração com 10 também a gente fez fora do Microsoft Tool Kit, a gente tem que colocar isso para dentro depois. Mas eu escrevo isso depois. No momento foi o que deu para fazer e era rápido. Então a gente tenta agilizar o processo.

  
  

### **00:16:06**

  

**Thiago Lobo Da Silva:** Uhum. É que o Vin tá Vinícius tá pedindo

**Gustavo Akira Uekita:** Uhum.

**Thiago Lobo Da Silva:** lá.

**Gustavo Akira Uekita:** Ah, eu já escrevi. Eu vou detalhar mais a tarefa para ficar mais fácil para você pegar, mas ela já ela até tá em tiu

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** já,

**Thiago Lobo Da Silva:** Да.

**Gustavo Akira Uekita:** cara. Mas assim, eu vou criar agora os meus queridíssimos alguns as versas também paraa gente ir testando o o os outros tipos de

**Thiago Lobo Da Silva:** Угу.

**Gustavo Akira Uekita:** documento, né, os outros tipos de de trabalho, né, que a gente tem dentro de documento de renda que aí depois eu ter criado era assalariado, não cá Tem, então vai faltar funcionário público aposentado e é aposentado e o e o PJ mesmo.

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** Aí, aí como a gente já tá em período de testes, né? A gente já terminou as as implementações, agora a gente tem que testar.

**Guilherme Malinski:** Ô Gu, uma dúvida. O dia de residência a gente conseguiu testar lá com o Vini?

  
  

### **00:17:37**

  

**Guilherme Malinski:** Tem mais algum ponto pendente lá ou não?

**Gustavo Akira Uekita:** Ti, eu saiba, tá tudo tranquilo.

**Guilherme Malinski:** Tá

**Gustavo Akira Uekita:** De residência, de residência. Ele já conseguiu fazer o upload. que tá tudo tranquilo.

**Guilherme Malinski:** bom,

**Gustavo Akira Uekita:** Os meninos, o Alcov falou que tinha pegado um certo detalhe, mas ele tava investigando, mas era um por menor e o mas ainda não tá integrado certinho na esteira, né? Tipo, eles já conseguiram apresentar na esteira, mas com uma gambia rasinha por parte para eles conseguirem mostrar na tela, mas não é da nossa alçada, né? Já é uma coisa só de

**Guilherme Malinski:** Sim. Não. Beleza.

**Gustavo Akira Uekita:** orquestração.

**Guilherme Malinski:** Então o aí só para avisar do backoffice lá, o o Luiz e o Alcovo avançaram bastante de residência tá quase pronto lá já. Luiz só tá colocando os motivos e fazendo alguns testes. Parece já tá quase tudo pronto.

**Gustavo Akira Uekita:** Mhm.

**Guilherme Malinski:** E o de renda eu refinei lá um ponto que mudou lá com ele sobre renda confirmada, mas já passei pros dois aqui também. Eles estão correndo aqui também para entregar,

  
  

### **00:18:38**

  

**Gustavo Akira Uekita:** Eu

**Guilherme Malinski:** tá? Acho que vai dar tudo certo. Até quinta, quarta-feira eles devem terminar já.

**Gustavo Akira Uekita:** já Bora, bora fazer a dele, pessoal, que eu acho que os outros tá Aí o

**Guilherme Malinski:** É, bora, bora. M.

**Thiago Lobo Da Silva:** Bora.

**Gustavo Akira Uekita:** lado

**Thiago Lobo Da Silva:** Deixa eu

**Gustavo Akira Uekita:** quer pegar a tela hoje, Thaago.

**Thiago Lobo Da Silva:** p tô puxando aqui. Bora lá.

**Gustavo Akira Uekita:** О.

**Thiago Lobo Da Silva:** Deixa eu dar um refresh aqui. Ã, vamos lá. Começando por mim aqui. Eh, na sexta-feira tinha tudo acabado. Na quinta acho que tinha tudo acabado a política, né? E aí, sexta a gente discutiu sobre adicionar o campo de referência do grupo, né, lá no evento PR tá aberto tanto em trust quanto em events, tá? E aí a gente tá só aguardando e aí o pessoal já vai conseguir ter o grupo lá que vai facilitar para eles.

**Luiz Morais:** О.

**Thiago Lobo Da Silva:** Ã, no mais é isso. Depois de terminar esse cara aqui, eu vou eh juntar com a Kira aí para dar uma força para ele, que a política basicamente acabou.

  
  

### **00:19:49**

  

**Thiago Lobo Da Silva:** vai ter o kit, né, que é para fazer, mas aí vou paralelizando aqui o máximo que eu puder pra gente percorrer juntos, mas eh sem impedimentos, só aguardando esse cara aqui mesmo para finalizar esse essa tesqueira.

**Gustavo Akira Uekita:** Boa. Ah, da minha parte, eu semana passada terminei a última parte de renda, né, que é o última parte de integração. Eu só agora tô testando a parte de tanto de seder, eu já testei, tá funcionando certinho. Vai ter agora texto da parte PJ, funcionário público e também de aposentado. Tava esquecendo. H, mas as telas já estão prontas. O parte de backend tá funcionando também, então já já já dá para ter liberar pro pessoal testar. ao mesmo tempo que eu também já terminei a primeira parte do do innercing desã aprovado, já tá em produção. Agora eu vou pra segunda, agora vou pra segunda parte do inerscing des colocar um novo end point e também um novo service dentro de decision data provider para o pessoal do cri bater em vez de diretamente em decision tem impedimentos. Eh, eu tô fazendo o mesmo processo de testes que eu fiz em residência, tá, pessoal?

  
  

### **00:21:23**

  

**Gustavo Akira Uekita:** Então, não tô testando no na própria ortração, tô testando o local batendo em nos BFF de stage.

**Thiago Lobo Da Silva:** Show de bola. Vamos embora lá.

**Luiz Morais:** A Kira já tá já tá chegando a no lead lá no nogetk de renda, sabe?

**Gustavo Akira Uekita:** Isso é mais paraa parte de orquestração, cara. Então, tipo, a gente tem que, eu vou, eu vou conversar pro início, eu sei que ele já criou a parte de, eu acho que ele já criou a parte de criar,

**Luiz Morais:** Tap,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** né?

**Gustavo Akira Uekita:** a criar o negócio. Já criou também a parte da integração com o próprio próprio widget. Eu só não sei se ele tá testando. Eu acho que ele não não tá testando ainda. Eu vou conversar com ele sobre isso.

**Luiz Morais:** Ele tá com tanta coisa lá que Tomara que ele não

**Gustavo Akira Uekita:** Ah, não,

**Luiz Morais:** esqueça.

**Gustavo Akira Uekita:** cara. Tá tendo muita coisa ao mesmo tempo.

**Luiz Morais:** Ah, beleza. Tá no meu aí, desculpe. Pronto,

**Thiago Lobo Da Silva:** Imagina.

  
  

### **00:22:33**

  

**Luiz Morais:** pessoal. Eh, vamos lá. Eh, sexta-feira. Eu até puxei um pouquinho sábado para dar uma acelerada. Ah, terminei de implementar, coloquei em code review esse daí de integrar a modal de decisão assistida com aprovar, reprovar, penciar, todos os detalhes conforme o protótipo. Eh, o Bertolini passou já depois que eu tinha passado nessa daí o tá lá no canal um spike e uma questão de refluxo que interferiu em uma criação de duas coisas que seriam mais algo interno ali entre o a comunicação com front e o back. Por isso já criei essas tescas aí de eh incluir novos campos no catálogo de motivos eh e realizar. Aponta, por favor, nessa segundo card aí, Tadão.

**Thiago Lobo Da Silva:** Perdão.

**Luiz Morais:** Aponta, por favor, no segundo card só para ver o título dele,

**Thiago Lobo Da Silva:** Desse aqui.

**Luiz Morais:** eh, do que tá em block.

**Thiago Lobo Da Silva:** Ah, tá. Desse aqui, né?

**Luiz Morais:** Isso que é integrar novos motivos de decisão assistida com a PID RSON. Eh, assim, resumindo,

**Thiago Lobo Da Silva:** Угуm.

**Luiz Morais:** criou novos campos subtestes que ele passou lá, onde tinha que passar rangs, onde tinha passar o motivo para algum lugar.

  
  

### **00:24:05**

  

**Luiz Morais:** E por isso eu criei eh foi necessário criar essas testes aí para bater nesses

**Thiago Lobo Da Silva:** Ficou mudo para mim. Mas para é sou eu.

**Mateus Alcova:** Ficou ficou mudo mesmo.

**Gustavo Akira Uekita:** Ficou muito para ficou muito mesmo.

**Henrique Luiz Sousa:** Fou.

**Luiz Morais:** estão ouvindo agora?

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** Pronto, deixei o draft pronto delas duas porque tava dependendo do deles liberarem essa parte, adicionar esses novos campos e um end point a mais no na lap lá. Eh, hoje em CAL nós fomos informados, eh, algumas coisas inclusive mudou durante a própria CAL e isso foi postergado para a segunda, eh, a próxima versão, então nem vai entrar dia 6. Então, isso aí vai ficar bloqueado por mais um tempo, mas já está pronto aí. Tô esperando eles liberarem. Eh, só para resumir essa parte, o que vamos subir para essa versão depois dessa ca de hoje é apenas isso que está em code review, que é o Henrique entrou aí, vou só repetir mais uma vez, que é a aprovação, reprovação e pendenciar de residência, isso que a gente vai subir agora. Então, isso já tá pronto lá em COD review. Eu puxei já essa mesma parte em renda, que é as três eh modais na parte de renda.

  
  

### **00:25:26**

  

**Luiz Morais:** Acredito que vai ser bem mais rápido em renda, porque vai ser basicamente replicar. Ah, eu tive que mudar algumas coisas porque só tinha vistoria.

**Thiago Lobo Da Silva:** Вот.

**Luiz Morais:** Aí como vai ter iria ter dois compartilhar na mesma modal, eu tive que fazer algumas refatorações, alguns padrõzinhos para ficar limpinho, mas paraa renda agora mais rápido, eu estimo que ali do do meio da tarde pro final já 08. E aí vou puxar outras coisas, ajudar em outras coisas aí. parte difícil, pessoal. Eh, agora o pós dele, eh,

**Thiago Lobo Da Silva:** Tem um

**Luiz Morais:** como as pessoas daqui não tava lá,

**Thiago Lobo Da Silva:** o

**Luiz Morais:** teve algumas mudanças que é válido da gente propagar aqui no pós

**Thiago Lobo Da Silva:** Beleza. Só passar o Mat ali. Acho que a gente já pode entrar.

**Mateus Alcova:** Ah, bom, do meu lado, pessoal, eh, eu passei para don algumas coisas, eh, e eu tô deu certo aqui o backoffice de comprovante de residência, eh, gerou, tipo, basicamente, 90 arquivos. Então, aí agora eu tô abrindo três PRs ao mesmo tempo aqui para separar um pouco aqui.

  
  

### **00:26:33**

  

**Mateus Alcova:** Eh, e aí depois disso a ideia é pegar o renda, né? Mas aí a gente pode conversar, tá, Luiz? Aí eu não sei se eh se você quer pegar isso, eu ajudo na parte de anexos. A gente pode se conversar depois aqui, tá?

**Luiz Morais:** É, a gente conversa depois, porque você já tem um contexto aí, como é muitos arquivos, pode ser mais rápido você replicar paraa renda e a e aí você me dá uma mão em documentos.

**Mateus Alcova:** Tá

**Luiz Morais:** A gente conversa depois, né?

**Mateus Alcova:** bom.

**Luiz Morais:** para eu pegar todo esse contexto, vai ter um delay que pode acabar sendo pior essa opção.

**Mateus Alcova:** Sim. Beleza, faz sentido. Eh, beleza. Да.

**Thiago Lobo Da Silva:** Fechou. Eh, acho que mais nenhum ponto aqui. Podemos passar para o pós dele.

**Luiz Morais:** Pronto. Pós dele. Eh, eu já falei de duas mudanças que impactou em adiar ainda mais esses dois PS meu aí, mas teve também outras duas mudanças de fronte. O Gui não tava lá. Acho até mais sentido aqui que é Gui eles aquele car de aquele eh componente de colocar renda caiu.

  
  

### **00:27:51**

  

**Luiz Morais:** Falaram que não precisa mais por causa de outras mudanças que teve. E a segunda coisa é a modal de motivos. você tinha acabado de passar pra gente hoje, tinha a não tinha, né, registrado ainda lá e eles falaram que vão tirar aqueles motivos também, eh, porque isso não pode ser usado nos próximos fluxos devido outro outras questões. Então, acho que a quem tá compartilhando aí é viu,

**Erika Miwa Takahama:** Sou

**Luiz Morais:** a É. Pronto, a Érica já até já passou aí como foi a proposta dele.

**Erika Miwa Takahama:** eu.

**Luiz Morais:** Simplesmente colocar outros.

**Erika Miwa Takahama:** É só tava adaptando aqui, eh, tanto vai manter ainda o botão reprovar e o penciar aqui na tela principal, só que quando ele abrir o modal, tanto aqui no reprovar quanto o penciar, a gente vai ter só um motivo chumbado, que é o outros. Quando ele selecionar aqui, não vai preencher nada aqui nas notas automaticamente. E aí, caso a formalização queira dar algum detalhamento daqui, por que penciou reprovar, pode colocar e vai salvar na notas, só que esse lead ele vai cair proback na esteira atual. E aí, eh, não precisaria então dos motivos separadinhos, porque todo mundo vai cair na esteira atual.

  
  

### **00:29:03**

  

**Luiz Morais:** Isso. um retrabalho na minha no meu PR que eu já abri, mas eu mando um convite rápido aí para tirar

**Mateus Alcova:** Mesma coisa com a renda daí, né? Que é o campo lá de atualizar a renda, né?

**Erika Miwa Takahama:** Isso, exato.

**Mateus Alcova:** Beleza.

**Erika Miwa Takahama:** Mesma coisa. E aí, acho que e só para explicar pro Gu que esse já fica como acho que não te dou para logo depois do dia 6, tá? Essa é a entrega pro dia se paraa gente conseguir eh entregar, até porque a gente não tem hub, então não tem como fazer esse refluxo pro cliente direto. Então por isso que veio essa decisão de cortar e aí a gente só deixa isso agora e depois a gente tudo

**Guilherme Malinski:** Aí uma dúvida. O de renda confirmada não vai colocar também?

**Erika Miwa Takahama:** esse. confesso que eu fiquei também um pouco assim em dúvida, mas é porque como não, eu acho que a galera pensou aqui, como não não vai importar com de nada essa informação

**Luiz Morais:** não vai utilizar em canto nenhum,

**Erika Miwa Takahama:** porque é e aí tiraram

**Luiz Morais:** só deixar na nota aí.

**Guilherme Malinski:** É, utilizaria na verdade em top, né, se a confirmada fosse essencial lá para poder gerar a operação, né, que eu acho que é lá que

  
  

### **00:30:10**

  

**Luiz Morais:** Mas pelo consultor do que para por algum fluxo lá

**Guilherme Malinski:** impacta. Não é nem pelo consultor, é mais pelo fluxo da LAP mesmo,

**Luiz Morais:** do

**Guilherme Malinski:** sabe? Porque uma vez que eu salvo a renda confirmada na Lap, quando eu for gerar um top, a estrutura reaproveitar o que aconteceu na operação anterior para eu utilizar as mesmas informações pro top, né? Eu não sei se é hoje é gerado um novo lead reaproveitando a mesma informação, né? Mas aí eu não

**Luiz Morais:** Tati até falou. Isso, mas depois o pessoal na conversa decidiu um pouco tirar

**Guilherme Malinski:** sei. Ah, tá bom. Eu levantei a necessidade lá só, mas se a galera entende que não, acho tranquilo paraa segunda entrega lá. Aí acho que pode ser aquilo lá que a gente conversou, ó, cover luiz lá daquela tela centralizada, a predição de informação, sabe? Daí veria posteriormente aí já mata tudo na

**Mateus Alcova:** É sim,

**Guilherme Malinski:** residência.

**Mateus Alcova:** é legal que daí já é bom que a gente já entende uma dor, né, e já cria uma fiture mais voltada a resolver todos os problemas e não algum uns ajustes em vários locais, né?

**Guilherme Malinski:** Isso. Mas acho que beleza, então tá

**Luiz Morais:** Ups.

**Gustavo Akira Uekita:** Mais algum ponto, pessoal?

**Luiz Morais:** Ш.

**Mateus Alcova:** Eh, galera, eu entrei bem cedo hoje. umas 7 da manhã, aí eu vou sair a 1 agora, tá? Mas eu vou deixar tudo pronto aqui as PRs e já vou mandar paraa aprovação, tá?

**Guilherme Malinski:** Fechou. Valeu. Então, galera, se falou aí. Vou.

**Luiz Morais:** Valeu, pessoal.

**Erika Miwa Takahama:** Valeu, pessoal.

**Gustavo Akira Uekita:** På No.

**Luiz Morais:** M.

**Thiago Lobo Da Silva:** Valeu,

**Mateus Alcova:** Valeu, galera.

**Thiago Lobo Da Silva:** Чи?

  
  

### **A transcrição foi encerrada após 00:32:01**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr