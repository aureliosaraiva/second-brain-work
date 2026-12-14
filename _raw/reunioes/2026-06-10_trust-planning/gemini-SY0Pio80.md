# ð Observações  

 jun. 10, 2026

## \[Trust\] Planning

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [\[Trust\] Planning](https://calendar.google.com/calendar/event?eid=cWhtbzN0cXVrOGZmdGhwaG4zbWZiN2FwcXRfMjAyNjA2MTBUMTczMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1xjCbuwFPgwt-G6-oAz3Ctam1Lccq6utU1f7SY0Pio80/edit?usp=drive_web&tab=t.ugol8npyp41a) 

  
  

### Resumo

Reunião definiu padronização técnica e autonomia estratégica visando maior escalabilidade no desenvolvimento dos produtos.  
  
**Validação e padrões técnicos**  
A equipe decidiu internalizar a validação de documentos e adotar padrões de busca nos widgets para organizar o código. O uso de buscas substitui condicionais para garantir manutenibilidade.  
  
**Autonomia das unidades**  
Decidiu-se centralizar textos e chaves de fluxo internamente para reduzir dependência das unidades de negócio. Essa estratégia viabiliza autonomia para testes e ajustes rápidos na experiência do usuário.  
  
**Arquitetura e escopo**  
O time definiu que a comunicação será restrita aos serviços da plataforma. Optou-se por focar em escalabilidade evitando registros de decisão arquitetural formais devido à alta volatilidade dos requisitos.

  
  

### Próximas etapas

  - \[Thiago Lobo Da Silva\] Finalizar tarefa de carregamento: Concluir a tarefa de carregamento para possibilitar a integração com o módulo de orquestração.
  - \[Gustavo Akira Uekita\] Criar tarefa de textos: Escrever uma nova tarefa para a implementação de textos dentro dos componentes de interface.

  
  

### Detalhes

  - **PROTEC e Validação de Documentos**: Gustavo Akira Uekita e Thiago Lobo Da Silva discutiram a consolidação das conversas mantidas com Orlando sobre o PROTEC. Eles concordaram que a validação de autenticidade e a verificação da validade de documentos devem ser tratadas como responsabilidades internas do produto ([00:00:00](https://docs.google.com/document/d/1xjCbuwFPgwt-G6-oAz3Ctam1Lccq6utU1f7SY0Pio80/edit?ouid=108913238464406425154#heading=h.j4vsrflljtmh)).
  - **Análise de Documentos e Padrões Técnicos**: Gustavo Akira Uekita e Thiago Lobo Da Silva avaliaram o domínio de análise de documentos, especificamente o FRA. Gustavo Akira Uekita sugeriu utilizar padrões de busca (lookup) em vez de condicionais (if) dentro dos widgets para manter a organização do código. Além disso, Gustavo Akira Uekita mencionou que a tarefa de orquestração foi concluída e a equipe aguarda a finalização da tarefa de carregamento por parte de Thiago Lobo Da Silva para dar continuidade ao desenvolvimento ([00:02:50](https://docs.google.com/document/d/1xjCbuwFPgwt-G6-oAz3Ctam1Lccq6utU1f7SY0Pio80/edit?ouid=108913238464406425154#heading=h.3k82yfjagslw)).
  - **Estratégia de Textos no Widget**: A equipe discutiu a centralização dos textos dentro do widget para evitar dependência excessiva das Unidades de Negócio (BU). Gustavo Akira Uekita e Thiago Lobo Da Silva concordaram que, ao assumir a responsabilidade pela conversão e pelos textos, a equipe ganha autonomia, restando às unidades de negócio apenas realizar a integração com o trabalho desenvolvido ([00:04:23](https://docs.google.com/document/d/1xjCbuwFPgwt-G6-oAz3Ctam1Lccq6utU1f7SY0Pio80/edit?ouid=108913238464406425154#heading=h.r73iq54q9x84)).
  - **Dificuldades de Agenda**: Luiz Morais, Gustavo Akira Uekita e Henrique Luiz Sousa discutiram as dificuldades logísticas para reunir a equipe, observando que o atraso na entrada de participantes como Érica e Gui ocorreu devido a reuniões anteriores que se estenderam ([00:05:33](https://docs.google.com/document/d/1xjCbuwFPgwt-G6-oAz3Ctam1Lccq6utU1f7SY0Pio80/edit?ouid=108913238464406425154#heading=h.fb1m5ozcfkoe)).
  - **Consenso Arquitetural**: Luiz Morais revisou o debate ocorrido no canal sobre a arquitetura, confirmando que, embora tenha havido incerteza sobre o acoplamento, o caminho escolhido traz vantagens práticas. Luiz Morais propôs um padrão de busca (lookup), o qual obteve concordância de Gustavo Akira Uekita e, aparentemente, de Aurélio, conforme discutido no grupo ([00:06:27](https://docs.google.com/document/d/1xjCbuwFPgwt-G6-oAz3Ctam1Lccq6utU1f7SY0Pio80/edit?ouid=108913238464406425154#heading=h.gzcjkj3mgrlr)).
  - **Escalabilidade do Padrão Adotado**: Luiz Morais, Gustavo Akira Uekita e Henrique Luiz Sousa discutiram a segurança e a simplicidade do padrão de busca proposto. Foi estabelecido que o padrão é altamente escalável e de fácil manutenção, permitindo que a equipe realize alterações futuras com tranquilidade, caso necessário ([00:07:28](https://docs.google.com/document/d/1xjCbuwFPgwt-G6-oAz3Ctam1Lccq6utU1f7SY0Pio80/edit?ouid=108913238464406425154#heading=h.mzsjd92ky0ut)).
  - **Autonomia em Relação às Unidades de Negócio**: Gustavo Akira Uekita e Luiz Morais debateram a autonomia da equipe em relação às Unidades de Negócio. Eles concluíram que gerir a chave dos fluxos e textos internamente é preferível, pois permite que a equipe realize testes A/B e ajustes de experiência do usuário sem a necessidade de consultar constantemente as unidades de negócio, tornando o processo mais flexível e agnóstico ([00:08:17](https://docs.google.com/document/d/1xjCbuwFPgwt-G6-oAz3Ctam1Lccq6utU1f7SY0Pio80/edit?ouid=108913238464406425154#heading=h.vt474murqr0d)).
  - **Refatoração e Limitações de Comunicação**: Gustavo Akira Uekita e Luiz Morais discutiram a refatoração do código e a implementação do padrão de busca. Gustavo Akira Uekita reforçou uma diretriz clara de Aurélio: a equipe não deve realizar comunicação com serviços que não sejam de plataforma, como serviços de benefícios ou automotivos, restringindo o escopo técnico apenas aos serviços da plataforma ([00:10:37](https://docs.google.com/document/d/1xjCbuwFPgwt-G6-oAz3Ctam1Lccq6utU1f7SY0Pio80/edit?ouid=108913238464406425154#heading=h.pti73edkdilq)).
  - **Adaptação a Requisitos Dinâmicos e ADRs**: Luiz Morais e Gustavo Akira Uekita conversaram sobre a volatilidade dos requisitos, notando que o cenário de contratos e padrões muda com frequência. Eles concordaram que, no momento, pressionar pela criação de registros de decisão de arquitetura (ADR) não é eficaz devido às mudanças constantes, sendo melhor manter o equilíbrio entre simplicidade e escalabilidade para evitar retrabalho ([00:11:41](https://docs.google.com/document/d/1xjCbuwFPgwt-G6-oAz3Ctam1Lccq6utU1f7SY0Pio80/edit?ouid=108913238464406425154#heading=h.bou2t9fsmb30)).
  - **Ajuste do Horário da Reunião**: Devido aos conflitos de agenda, Henrique Luiz Sousa reorganizou o tempo da reunião, definindo o novo período das 14:30 às 14:55 para que os demais participantes pudessem ingressar ([00:13:20](https://docs.google.com/document/d/1xjCbuwFPgwt-G6-oAz3Ctam1Lccq6utU1f7SY0Pio80/edit?ouid=108913238464406425154#heading=h.rz6rrk9pklvq)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=v__Fp8Wy_XURcLs6b5dGDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 10, 2026

## \[Trust\] Planning - Transcrição

### 00:00:00

  

**Thiago Lobo Da Silva:** Yeah.

**Gustavo Akira Uekita:** Ó, Thaago.

**Thiago Lobo Da Silva:** Beleza,

**Gustavo Akira Uekita:** Beleza.

**Thiago Lobo Da Silva:** mano.

**Gustavo Akira Uekita:** Ah, o Gu e a Érica estão em outra reunião. Daqui a pouco eles chegam.

**Thiago Lobo Da Silva:** Beleza. Boa.

**Gustavo Akira Uekita:** É, eu já eu já você viu que eu coloquei lá no grupo lá no ProTEC

**Thiago Lobo Da Silva:** Uhum. Uhum.

**Gustavo Akira Uekita:** PRTEC. É aquilo que o Aural falou, né? Eu meio que sintetizei as conversas que eu tive com Orando, né,

**Thiago Lobo Da Silva:** Uhum.

**Gustavo Akira Uekita:** que aí eu eu expuso nossos pontos,

**Thiago Lobo Da Silva:** Vamos.

**Gustavo Akira Uekita:** né, ele falou o ponto dele e no final até que faz sentido os pontos deles. Tecnicamente, data de validação também devia ser uma um negócio nosso por produto, né,

**Thiago Lobo Da Silva:** Sim, é

**Gustavo Akira Uekita:** que que se for pensar,

**Thiago Lobo Da Silva:** verdade.

**Gustavo Akira Uekita:** a gente tem que a gente tá valendo validando nossa autenticidade, mas também a gente devia verificar se o documento é válido, né?

  
  

### 00:02:50

  

**Gustavo Akira Uekita:** Querendo, querendo ou não,

**Thiago Lobo Da Silva:** Sim.

**Gustavo Akira Uekita:** isso passa por FRA, passa pelo domínio de análise de documento. É, deixar todos os textos lá dentro, eu acho que faz sentido, porque a gente pode fazer o o que o Luiz falou de lookap, aí a gente só para não fazer os ifs, né? fazerbu é muito feio,

**Thiago Lobo Da Silva:** Hum. Sim.

**Gustavo Akira Uekita:** mas a gente pode fazer assim os os lookups, só que deixando tudo dentro de tr do widget a BU não precisa saber de nada o que acontece a vai aceitar o nosso patrão. Agora,

**Thiago Lobo Da Silva:** Sì.

**Gustavo Akira Uekita:** se ela tiver algo a reclamar sobre a conversão, alguma coisa nesse sentido, aí aceitaremos e dicas de de texto para colocá-la.

**Thiago Lobo Da Silva:** Não, perfeito.

**Gustavo Akira Uekita:** Eh, no resto basicamente eu já terminei a orquestra minha tarefa da orquestração, graças a Deus, mas aí eu só vou esperar sua tarefa ficar pronta que é do loading, né? Que senão eu vou que eu coloquei um place holder,

**Thiago Lobo Da Silva:** А

**Gustavo Akira Uekita:** né, por enquanto para só para fazer os testes da minha tarefa. Aí quando você terminar a sua, tio, do loading, eu já puxo já pro meu e já que aí já adianta a tarefa também.

  
  

### 00:04:23

  

**Gustavo Akira Uekita:** Eh,

**Thiago Lobo Da Silva:** Boa.

**Gustavo Akira Uekita:** aí eu só vai só vamos esperar o resto do time para ver se todo mundo concorda com as coisas que o AED falou. Se todo mundo concordar, a gente já a gente já eu já escrevo uma tarefa pra gente colocar os textos lá dentro de do widget e e a gente já puxa ela também. Aí já terminou quase as telas,

**Thiago Lobo Da Silva:** É,

**Gustavo Akira Uekita:** né? Já terminou praticamente tudo, graças a Deus. Aí só vai faltar esses textos testar e aparentemente a BU não vai

**Thiago Lobo Da Silva:** exatamente.

**Gustavo Akira Uekita:** querer rodar análises dos negócios do document processo. Vão, aparentemente vão querer rodar separado para tarde dois.

**Luiz Morais:** E aí, pessoal?

**Gustavo Akira Uekita:** Tranquilo.

**Luiz Morais:** Tranquilo? Tá em P?

**Gustavo Akira Uekita:** Sim, eu tô no imperso.

**Luiz Morais:** M.

**Gustavo Akira Uekita:** Aproveitei a sala que o Henrique tinha tinha alugado,

**Thiago Lobo Da Silva:** Ah,

**Gustavo Akira Uekita:** tinha reservado.

**Thiago Lobo Da Silva:** boa. Ah.

**Gustavo Akira Uekita:** A Érica e o Gui tão em outra reunião agora neste momento, né?

  
  

### 00:05:33

  

**Gustavo Akira Uekita:** reunião tá, a reunião deles tá estendendo um pouco. E o Henrique eu não sei.

**Luiz Morais:** Não sabe se tá esperar para ver se ele entrar aqui, né? Talvez todo mundo atrás no par.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Por isso que mudaram a rentes pro outro dia, que era muita coisa, parece dificuldade pessoal ter agendas,

**Gustavo Akira Uekita:** Ah, sim. Nossa Senhora. Só, só pr você ter uma noção,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** eu tive muita sorte de pegar o na enquanto ele tava na cadeira dele, porque depois de 2 minutos ele só sumiu assim.

**Luiz Morais:** Afinal de contas,

**Gustavo Akira Uekita:** Ele usar num Ah,

**Luiz Morais:** todo mundo concordou lá, né?

**Gustavo Akira Uekita:** sim. É só uma a questão que você falou é só a questão de como fazer, né?

**Luiz Morais:** Isso,

**Gustavo Akira Uekita:** Tecnicamente todo mundo tá falando a mesma coisa.

**Luiz Morais:** Henrique.

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** Aproveita que Henrique entrou. Não sei se o pessoal vai entrar mais. Vai esperar pro Érica. Você falou que ele tá terminando uma agenda,

**Gustavo Akira Uekita:** Yugi,

  
  

### 00:06:27

  

**Luiz Morais:** né?

**Gustavo Akira Uekita:** esse ele tá numa outra agenda agora junto com a Érica sobre Não sei, eu não sei o que a agenda é, mas eu sei que eles estão em uma

**Luiz Morais:** Pronto. Enquanto dá um tempo para ver se eles entram,

**Gustavo Akira Uekita:** agenda.

**Luiz Morais:** que vale a pena a gente bater, a gente falar desse assunto. Já encerrando a questão do pós dele, teve a discussão, não sei se todo mundo já pode acompanhar lá no canal. Eh, começando pelo fim, no afinal de contas, todo mundo concordou. Eh, a princípio pareceu que ia ter esse acoplamento, mas a gente olhando na prática, eh, ele simplesmente fecharam a porta, mas existem outras portas e esse caminho que eles preferem traz outras vantagens. A gente analisando o código, então, eh, faz sentido da gente seguir. Ã, eu propus um padrão lá, a arquitetura não deixa livre. O ruim é que do jeito que tá, um pode fazer de um jeito, o outro pode fazer de um outro. Eu propus o padrão de Locap. Acho que pelo que eu entendi, acho que a Kira concordou já também, né, Kira?

**Gustavo Akira Uekita:** Uhum. Para mim não tem

  
  

### 00:07:28

  

**Luiz Morais:** Eh, o Aurélio também,

**Gustavo Akira Uekita:** problema.

**Luiz Morais:** nas palavras dele concordou, ele só não deu muita atenção à questão de carimbar o padrão ou não,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** mas me pareceu ser uma esquiva porque ele não teve tempo de analisar e ele preferia não carimbar o que ele não

**Henrique Luiz Sousa:** M.

**Luiz Morais:** analisou. Acho que ele vai deixar mais leito por um tempo, mas esse padrão é seguro pra gente, né? Ainda que o pessoal, outros escolham outro padrão, é difícil ter um melhor, porque isso é muito simples e bem escalado. Então, a tendência de todo mundo seguir. Se não seguir pra gente mudar, seria bem tranquilo também. A gente tanto pode manter usando esse quanto a gente poderia mudar de uma forma bem fácil. Então acho que todos concordarem, acho que a gente já fecha essa pauta aí dessa forma e acho que fica bom para todo mundo,

**Thiago Lobo Da Silva:** Угуm.

**Luiz Morais:** tanto paraa arquitetura quanto para implementação, quanto para necessidade de negócio. Todo mundo fecha.

**Gustavo Akira Uekita:** Para mim tudo bem.

**Luiz Morais:** Fechamos, né?

**Gustavo Akira Uekita:** Eh, como como Aurel falou, a gente tecnicamente não vai ter nenhuma,

  
  

### 00:08:17

  

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** um nenhum texto de BU, né? Ã, pelo pelo falei com Aurélio, a gente vai ter texto de produto tecnicamente. Então, internamente a gente já deveria isso é como no geral,

**Luiz Morais:** Acreditos, né? Falou.

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Se bem que isso é só uma forma de falar na prática doo mesmo,

**Gustavo Akira Uekita:** é que na verdade conceitualmente a gente fecha algumas coisas,

**Luiz Morais:** mas

**Gustavo Akira Uekita:** né? Porque, por exemplo, a gente fecha algumas portas em relação a BU realmente ter uma fala muito forte em relação aos nossos textos, né? Então, os

**Luiz Morais:** então vale a gente pensar a chave pro BU, porque pode ficar fechada a questão da BU e ainda que não fizível,

**Gustavo Akira Uekita:** os

**Luiz Morais:** pode parecer que a gente tá amarrando a BU. Acho que esse ponto talvez vale a gente discutir, mas isso aí pode ser na hora de implementar, né, os PR da vida

**Gustavo Akira Uekita:** é que na verdade o pelo texto que a horário colocou lá,

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** ã, tecnicamente a gente vai fechar a BU de qualquer forma, né? Porque se for pensar, quem é responsável pela conversão é a gente, pelo menos pelas falas do Aurélio, a conversão é nossa.

  
  

### 00:09:27

  

**Gustavo Akira Uekita:** Então, é o nosso trabalho pensar nos melhores textos também para auxiliar o usuário.

**Luiz Morais:** Bom,

**Gustavo Akira Uekita:** Então,

**Luiz Morais:** aí que entre Érica e o ex tudo a gente já onde passou aqui a gente entender a linguagem de

**Gustavo Akira Uekita:** exato.

**Luiz Morais:** cada fluxo,

**Gustavo Akira Uekita:** Isso,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** exatamente por isso que por

**Luiz Morais:** Talvez até a gente mudar a chave pro fluxo e não pro

**Gustavo Akira Uekita:** Sim, um producte,

**Luiz Morais:** bu.

**Gustavo Akira Uekita:** alguma coisa assim nesse sentido, para mim é ótimo porque isso deixa mais autonomia na nossa mão, né? Quanto mais autonomia a gente tiver, porque, por exemplo, se a gente quiser fazer um teste AB, fazer alguma coisa nesse sentido, a gente vai poder fazer sem ter que ir lá perguntar pra BU como ela quer. A gente não fica preso à BU. para bu também fica mais simples por causa que ela só vai integrar com a gente, a gente que vai ter que realizar esses tipos de trabalho. Então eu não vejo eh maiores danos, né? A gente só vai ter que pensar um pouco mais em um X e um I, mas eh em relação a ficar presos a alguma BU, como a gente faz, como a gente iria fazer para perguntar sobre textos ou ela mesmo fazer, né?

  
  

### 00:10:37

  

**Luiz Morais:** Foi até melhor agora. Ficou até melhor assim. Fica mais escalável, mais flexível, mais agnóstico.

**Gustavo Akira Uekita:** E sim,

**Luiz Morais:** E a refatoração é pequena. Dá um prompt no cloud, ele já

**Gustavo Akira Uekita:** é, a gente fala pro Cloud,

**Luiz Morais:** refatora.

**Gustavo Akira Uekita:** ó, quero que seja por Lucap e a partir de producte, acabou ou a partir de E aí quando chega a renda a gente adiciona o a questão da LO. Eh, uma coisa que o Aurélio deixou bem claro é que a gente não deve fazer nenhum tipo de comunicação com serviços que não sejam de plataforma. Então, serviços de, por exemplo, de benefícios, serviços de eh auto que sejam específicos, a gente não precisa, a gente não deve fazer nenhum tipo de comunicação com eles além deles com a

**Luiz Morais:** Aí já traz uns pontos novos.

**Gustavo Akira Uekita:** gente.

**Luiz Morais:** Você tá falando nesse momento de da virada de step ou você é

**Gustavo Akira Uekita:** É,

**Luiz Morais:** uma regra

**Gustavo Akira Uekita:** eu acho que eu vi.

**Luiz Morais:** geral?

**Gustavo Akira Uekita:** Ah, ah, não, é uma regra geral, tipo nós não devemos nos preocupar com coisas específicas de implementação da BU,

**Luiz Morais:** Seria bom isso tem ter tem ADR.

  
  

### 00:11:41

  

**Gustavo Akira Uekita:** então ah,

**Luiz Morais:** Isso acho ele deve estar processando ainda. Daqui a pouco deve sair ADR.

**Gustavo Akira Uekita:** tem muita coisa, cara. É, é, é, tem

**Luiz Morais:** É muita coisa que não tem coisa mudando. A questão do contrato lá,

**Gustavo Akira Uekita:** muita.

**Luiz Morais:** cara, eu perguntei várias vezes e aí já existe ali de forma. Não, não existe ainda. Não pensamos nisso. Daqui a pouco, ah, contrato já fez assim. Pareceu até que eu tava por fora do assunto,

**Gustavo Akira Uekita:** Ah, não.

**Luiz Morais:** mas é porque o pessoal tá mudando de ideia o tempo todo.

**Gustavo Akira Uekita:** Eh, o o Marcelinho me pegou eh falou comigo ontem porque eles decidiram isso ontem,

**Luiz Morais:** Coisas incompletas. É,

**Gustavo Akira Uekita:** sabe? Tipo, não é uma coisa que a gente tá por fora,

**Luiz Morais:** é.

**Gustavo Akira Uekita:** a gente pensou errado ou a gente não perguntou.

**Luiz Morais:** Eu acho que não faz sentido

**Gustavo Akira Uekita:** É muito uma questão de tipo decidiram ontem por uma

**Luiz Morais:** a gente pressionar por ADR, por definir padrão e tudo.

  
  

### 00:12:18

  

**Gustavo Akira Uekita:** questão,

**Luiz Morais:** Acho que a gente tem que se adaptar a esse momento, porque não dá para também para ser determinístico agora, senão pode ter retrabalho.

**Gustavo Akira Uekita:** não tem nem como, porque tem muitas squads, tem muitas coisas, tem muitos padrões que a gente não sabe. algumas coisas estão sendo decididas no dia a dia mesmo até lá por ai no nos nos termos mais altos, né? Mesmo quando a gente tá fazendo de uma abstração mais alta, ainda tá sendo decidido algumas coisas. Então, eh, pressionar por ADR não vai dar muito certo,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** não.

**Luiz Morais:** eu acho que nesses casos a optando pelo equilíbrio entre a simplicidade e a escalabilidade para não ter problema futuro, eu acho que fica bom.

**Gustavo Akira Uekita:** Serve.

**Luiz Morais:** Mas no mais, assim, o que é estrutural,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** eu acho tá muito bom já no monle, até essas coisas que parecem controversas quando a gente vai analisar é uma coisa que foi muito bem pensada.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Eu acho que tá

**Gustavo Akira Uekita:** Assim, eh, muitas coisas já foram muito bem pensadas e tem muita coisa que ainda tá sendo pensada e que

  
  

### 00:13:20

  

**Luiz Morais:** tranquilo.

**Gustavo Akira Uekita:** a gente tem algum tipo de liberdade para fazer. Eh, eh, vocês querem que eu vá lá perguntar para eles vem paraa reunião.

**Luiz Morais:** Se for perto,

**Gustavo Akira Uekita:** Eu dou um toquezinho nes rapidinho.

**Luiz Morais:** eu acho que vale, né?

**Gustavo Akira Uekita:** Eu dou lá, eu vou lá rapidinho se precisar.

**Henrique Luiz Sousa:** né? Eles estão tão terminando lá. Eu vou fazer o seguinte, vamos eh ajustar aqui a hora da reunião. Ah,

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** deixa eu ver. Normalmente a gente leva meia hora, né?

**Gustavo Akira Uekita:** É mais ou

**Henrique Luiz Sousa:** Então eu vou reduzir, é,

**Gustavo Akira Uekita:** menos.

**Henrique Luiz Sousa:** vou reduzir ela para ser das 2:30 às 2:50. Aí, enquanto isso, eu pingo um guia aqui e a gente segue fazendo outra outras atividades aí.

**Gustavo Akira Uekita:** Beleza.

**Henrique Luiz Sousa:** Beleza? Então aqui, ó,

**Gustavo Akira Uekita:** Boa.

**Henrique Luiz Sousa:** 2:30 às 2:55, salvo. Pronto, a sala 30 continua sala 27 continua reservada. E beleza,

**Gustavo Akira Uekita:** Valeu,

**Henrique Luiz Sousa:** então, valeu,

**Luiz Morais:** Valeu,

**Henrique Luiz Sousa:** gente. Até daqui a pouco.

**Luiz Morais:** pessoal.

**Gustavo Akira Uekita:** até daqui a pouco, pessoal.

  
  

### A transcrição foi encerrada após 00:14:46

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr