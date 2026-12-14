# ð Observações  

 jun. 11, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA2MTFUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1037QcmuZQz3peTwhbpHw_jG5VMc7-wUcd1EGsfFYHDA/edit?usp=drive_web&tab=t.ejin5nvvnghj) 

  
  

### Resumo

Reunião de alinhamento técnico sobre WebShell, orquestração de documentos, biometria e estratégia de testes de widgets.  
  
**Atualizações de desenvolvimento técnico**  
A equipe concluiu a tela de carregamento do WebShell e a refatoração do orquestrador de documentos. Testes de biometria foram finalizados, aguardando ajuste técnico de engenharia na flag de produção.  
  
**Estratégia de testes adotada**  
A equipe decidiu injetar o widget diretamente no front-end do Trust como solução temporária. Essa abordagem acelera a validação e evita dependências complexas do Lead Form.  
  
**Correções de interface finalizadas**  
Identificou-se inconsistência no layout do botão continuar. A equipe definiu a padronização do elemento como rodapé nos widgets de biometria e documentoscopia.

  
  

### Próximas etapas

  - \[Luiz Morais\] Enviar Links Teste: Disponibilizar links do ambiente de homologação para permitir a validação.
  - \[Erika Miwa Takahama\] Avaliar Footer: Verificar a necessidade de melhorias de interface devido ao espaco excessivo entre os elementos na tela.
  - \[Luiz Morais\] Duplicar Tarefa: Criar uma segunda tarefa separada para realizar as alteracoes do botao em documentoscopia e biometria.
  - \[Guilherme Malinski\] Notificar Equipe: Orientar o grupo de orquestracao sobre a atualizacao necessaria do componente em ambiente de testes.

  
  

### Detalhes

  - **Condições meteorológicas**: Os participantes conversaram brevemente sobre o clima frio em São Paulo, com a temperatura atingindo aproximadamente 16 a 17 graus, e compartilharam experiências pessoais sobre como lidam com temperaturas baixas ([00:03:53](https://docs.google.com/document/d/1037QcmuZQz3peTwhbpHw_jG5VMc7-wUcd1EGsfFYHDA/edit?ouid=108913238464406425154#heading=h.133aoa6ba1eu)).
  - **Ausência do participante Henrique**: Foi notado que Henrique estava ausente no início da reunião devido à realização de um exame médico, com previsão de retorno para o dia seguinte ([00:07:55](https://docs.google.com/document/d/1037QcmuZQz3peTwhbpHw_jG5VMc7-wUcd1EGsfFYHDA/edit?ouid=108913238464406425154#heading=h.6wlqkrfegys4)).
  - **Atualização do Thiago sobre WebShell**: Thiago informou que a tela de carregamento para o ambiente de produção foi implementada e o estágio de documentos foi concluído. Thiago enviou a revisão para a equipe de risco e está trabalhando na revisão de código da tarefa do WebShell, que planeja discutir com a equipe para garantir testes imediatos ([00:08:44](https://docs.google.com/document/d/1037QcmuZQz3peTwhbpHw_jG5VMc7-wUcd1EGsfFYHDA/edit?ouid=108913238464406425154#heading=h.qg5on9zewct1)).
  - **Atualização do Gustavo sobre Orquestração**: Gustavo concluiu a refatoração do orquestrador de documentos estruturados para alinhar o código à nova arquitetura, removendo propriedades de texto desnecessárias. Gustavo está preparando as tarefas para padronizar os widgets e aguarda a aprovação de um Pull Request no Microsoft Toolkit ([00:09:51](https://docs.google.com/document/d/1037QcmuZQz3peTwhbpHw_jG5VMc7-wUcd1EGsfFYHDA/edit?ouid=108913238464406425154#heading=h.4v5lvzv3eop9)).
  - **Status da Biometria (Luiz)**: Luiz finalizou os testes do widget de biometria e o disponibilizou para validação em produção. Foi ressaltado que existe um pré-requisito técnico: a flag de produção está apontando manualmente para o legado, o que bloqueia o acesso ao novo widget, sendo necessário um ajuste por parte da engenharia ([00:12:33](https://docs.google.com/document/d/1037QcmuZQz3peTwhbpHw_jG5VMc7-wUcd1EGsfFYHDA/edit?ouid=108913238464406425154#heading=h.tkhqxxrfb7ip)).
  - **Desafios nos testes de Biometria**: Luiz explicou que testar o novo widget é complexo pois exige seguir toda a jornada do Lead Form, que possui regras de validação de ambiente de teste específicas. Devido a essas dificuldades, Luiz recomendou o uso do aplicativo "Leadstep Editor", que facilita a geração de dados e configurações necessárias para os testes ([00:15:03](https://docs.google.com/document/d/1037QcmuZQz3peTwhbpHw_jG5VMc7-wUcd1EGsfFYHDA/edit?ouid=108913238464406425154#heading=h.t2ternnuc0rw)).
  - **Discussão sobre arquitetura de testes**: O grupo debateu a necessidade de criar um "shell" ou um ambiente isolado para testar widgets sem depender obrigatoriamente do Lead Form. Gustavo e Luiz discutiram que, sem essa configuração, haveria risco de criar artefatos descartáveis ou interferir no trabalho de outras equipes ([00:17:18](https://docs.google.com/document/d/1037QcmuZQz3peTwhbpHw_jG5VMc7-wUcd1EGsfFYHDA/edit?ouid=108913238464406425154#heading=h.rlwuf0szcqpw)).
  - **Proposta técnica para testes**: Henrique sugeriu substituir a necessidade de um novo shell injetando o componente do novo widget diretamente na interface de usuário (front-end) do Trust existente. Esta abordagem permitiria testar a sequência completa de telas no ambiente atual de forma mais célere ([00:18:33](https://docs.google.com/document/d/1037QcmuZQz3peTwhbpHw_jG5VMc7-wUcd1EGsfFYHDA/edit?ouid=108913238464406425154#heading=h.8wyoi67phdbf)) ([00:24:03](https://docs.google.com/document/d/1037QcmuZQz3peTwhbpHw_jG5VMc7-wUcd1EGsfFYHDA/edit?ouid=108913238464406425154#heading=h.y78ikj8eya33)).
  - **Consenso sobre estratégia de testes**: A equipe decidiu adotar a sugestão de Henrique como uma solução temporária para desbloquear o progresso imediato, mantendo o plano de desenvolver uma solução definitiva de arquitetura para o terceiro trimestre. Foi acordado que, embora essa solução mantenha um débito técnico temporário, ela é o caminho mais eficiente para avançar no momento ([00:24:03](https://docs.google.com/document/d/1037QcmuZQz3peTwhbpHw_jG5VMc7-wUcd1EGsfFYHDA/edit?ouid=108913238464406425154#heading=h.y78ikj8eya33)).
  - **Alinhamento com Guilherme Malinski**: Após chegar à reunião, Guilherme foi atualizado sobre a conclusão dos testes do widget de biometria e sua liberação para produção. Guilherme se comprometeu a orientar a equipe de orquestração a atualizar seus componentes no ambiente de staging e ativar a flag correta para visualizar a nova experiência ([00:28:06](https://docs.google.com/document/d/1037QcmuZQz3peTwhbpHw_jG5VMc7-wUcd1EGsfFYHDA/edit?ouid=108913238464406425154#heading=h.k0omufpeu2e0)).
  - **Melhoria na interface de usuário (UI)**: Erika identificou uma inconsistência no layout onde o botão de "continuar" não está fixo na parte inferior da tela, o que prejudica a usabilidade. A equipe concordou com a necessidade de fixar o botão como um rodapé, e Erika duplicou a tarefa para que essa correção seja aplicada tanto no widget de biometria quanto no de documentoscopia ([00:29:10](https://docs.google.com/document/d/1037QcmuZQz3peTwhbpHw_jG5VMc7-wUcd1EGsfFYHDA/edit?ouid=108913238464406425154#heading=h.dt7xnkt8x9p1)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=xfJyJES6uTUaIbVz06SaDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 11, 2026

## \[Trust\] Daily - Transcrição

### 00:00:50

  

**Gustavo Akira Uekita:** Panco.

**Thiago Lobo Da Silva:** Bom dia.

**Gustavo Akira Uekita:** Beleza.

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** Erik.

**Erika Miwa Takahama:** Então,

**Luiz Morais:** Bom dia.

**Erika Miwa Takahama:** Bom dia.

**Thiago Lobo Da Silva:** Bom dia, pessoal.

**Erika Miwa Takahama:** Bom dia.

**Luiz Morais:** Telas lá finalmente acabou. Coloquei os prints lá. Não sei se você já viu.

**Erika Miwa Takahama:** É que eu cheguei no escritório aqui faz pouco tempo. Vou dar uma olhada. Ok.

**Luiz Morais:** Pronto.

**Gustavo Akira Uekita:** É, tá, já tá, já tá. As telas ficaram boas. É on, eh, só não vi a tela de sucesso hoje.

**Luiz Morais:** Não é, não foi feito ainda não. Ã, na migração, zerar, entregar.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Aí vou fazer logo documentoscopia porque aí já libera para fazer tanto essa quanto outra. Deixa eu mais fácil o trabalho paralelo que senão fica amarrando demais o o esse repositório aí.

**Gustavo Akira Uekita:** Yes.

**Erika Miwa Takahama:** Perfeito. Então,

**Luiz Morais:** Aí tem os dashes.

  
  

### 00:03:53

  

**Luiz Morais:** Enquanto um faz o dash, outro pode fazer essa tela aí. Fazendo muito frio aí São Paulo se

**Gustavo Akira Uekita:** É,

**Luiz Morais:** diz.

**Gustavo Akira Uekita:** tá

**Erika Miwa Takahama:** um pouco.

**Gustavo Akira Uekita:** frio.

**Thiago Lobo Da Silva:** Tá friozinho.

**Erika Miwa Takahama:** Hoje, hoje acho que é o pior dia assim, porque até até ontem tava com solzinho pelo menos.

**Gustavo Akira Uekita:** É, hoje tá um dia triste.

**Erika Miwa Takahama:** Tá triste. Acordou já com chuva, ó. Tudo bem. Yeah.

**Gustavo Akira Uekita:** Cinza.

**Luiz Morais:** A nem tá com roupa de frio.

**Gustavo Akira Uekita:** É que é eu tô em casa.

**Luiz Morais:** A não sente frio não.

**Gustavo Akira Uekita:** Eu olhei para fora,

**Luiz Morais:** P.

**Gustavo Akira Uekita:** falei: "Não, não,

**Luiz Morais:** Eita,

**Gustavo Akira Uekita:** já fui dois dias,

**Luiz Morais:** que é marcou

**Gustavo Akira Uekita:** tá bom".

**Luiz Morais:** para

**Gustavo Akira Uekita:** Eu olhei para fora, falei: "Nossa, tá chovendo, né?

**Luiz Morais:** aqui.

**Gustavo Akira Uekita:** Não

**Luiz Morais:** Deve tá uns 22º assim, aquilo maior climão,

  
  

### 00:04:58

  

**Gustavo Akira Uekita:** vou

**Luiz Morais:** um dia lindo. Agora quando aí tá tá um dia bom aqui, tá o calor de matar.

**Gustavo Akira Uekita:** aqui aqui deve tá quanto será Paulo?

**Erika Miwa Takahama:** Eu acho que a máxima sensação térmica da hoje era 17.

**Gustavo Akira Uekita:** É agora 17º.

**Erika Miwa Takahama:** É 17. É 18. É 18.

**Thiago Lobo Da Silva:** Sensação de 16.

**Erika Miwa Takahama:** Ah, é. Ah, é verdade. Nossa, que bugado. Meu celular ele mostra como se fosse 17 aqui, mas quando eu passo aqui o dedo, ele tá 16. Olha, Apple, tá errado, hein?

**Thiago Lobo Da Silva:** Не.

**Gustavo Akira Uekita:** 16º. Nossa, que gostoso.

**Erika Miwa Takahama:** Graç.

**Gustavo Akira Uekita:** E não vai mudar muita coisa próximos dias, não.

**Thiago Lobo Da Silva:** tende a piorar na verdade, né?

**Erika Miwa Takahama:** Eu só não queria chuva.

**Gustavo Akira Uekita:** É

**Erika Miwa Takahama:** Adoro frio.

**Gustavo Akira Uekita:** da

**Erika Miwa Takahama:** Pode vir mais, mas eu não quero chuva.

**Gustavo Akira Uekita:** Não precisava ser tão fã.

  
  

### 00:06:10

  

**Thiago Lobo Da Silva:** Mas chuvinha é bom às vezes casa, né?

**Luiz Morais:** de frio não. Eu fico assim, minha cabeça fica um chiado aí, ó. Fica uma indisposição terrível. Só quero ficar parado.

**Erika Miwa Takahama:** Quanto que você considera frio,

**Thiago Lobo Da Silva:** F.

**Erika Miwa Takahama:** Luiz?

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** És

**Luiz Morais:** de repente aqui às vezes 20º aqui eu frio matando aqui porque o a brisa do mat também

**Erika Miwa Takahama:** 20º.

**Luiz Morais:** que é muito próxima.

**Thiago Lobo Da Silva:** Eh

**Erika Miwa Takahama:** Ah, é verdade.

**Luiz Morais:** Aí a umidade alta,

**Gustavo Akira Uekita:** justo.

**Thiago Lobo Da Silva:** É.

**Luiz Morais:** aí a sensação é que aumenta devido, acho que é com a umidade maior, a condução térmica eh aumenta a sensação, sei lá, deve ter isso.

**Gustavo Akira Uekita:** M.

**Luiz Morais:** Mas assim, tem também a questão da do da minha adaptação, né? Tô acostumado com calor. Aí, então quando muda pro frio, rapaz, mas quando eu morei aí, o maior frio que eu peguei foi 8º. Era frio, gelado, com roupa de frio.

  
  

### 00:07:06

  

**Luiz Morais:** E a vizinha do Rio Grande do Sul, de bermuda e de coisas: "Pelo amor de Deus, não tá com frio não". Ela falou: "Isso aqui lá é

**Gustavo Akira Uekita:** Pior,

**Luiz Morais:** calor

**Gustavo Akira Uekita:** eu conheci um pessoal lá no Rio Grande do Sul que o pessoal falava assim: "Cara, 20º tá quente, cara, que isso?" Eu assim,

**Erika Miwa Takahama:** Ai,

**Gustavo Akira Uekita:** nossa.

**Luiz Morais:** a matando lá 20 gra.

**Erika Miwa Takahama:** para mim, para mim 20º tá quentinho assim, tá?

**Gustavo Akira Uekita:** Ah, não.

**Erika Miwa Takahama:** Não tá e calor.

**Gustavo Akira Uekita:** Eles estavam falando como se tivesse calor assim, tipo morto assim.

**Erika Miwa Takahama:** É.

**Gustavo Akira Uekita:** Eu falei: "Nossa, gente".

**Erika Miwa Takahama:** É.

**Gustavo Akira Uekita:** Aí eles lá menos um grau quase eles estavam lá tranquilinhos. Eu eu morrendo já de touca, quase um boneco de neve de tanta roupa que eu tava.

**Luiz Morais:** menos um.

**Thiago Lobo Da Silva:** Eu

**Luiz Morais:** Ele já pensa em uma roupa mais

**Gustavo Akira Uekita:** um pouquinho mais. E eu tava já um iglu,

**Luiz Morais:** comprida.

  
  

### 00:07:55

  

**Gustavo Akira Uekita:** eu já quase era um glu móvel. O pessoal tava só com uma blusinha, sabe? Tipo aquele sucesso um corta. Eu falei:

**Thiago Lobo Da Silva:** peguei menos quatro no Uruguai. A Érica que deve ter pegado uns clima tenso também pelo mundo aí,

**Gustavo Akira Uekita:** "Caraca,

**Erika Miwa Takahama:** Nossa,

**Thiago Lobo Da Silva:** né?

**Erika Miwa Takahama:** mas eu acho que menos qu eu não peguei no Uruguai, nem na Argentina, assim, eu acho que tava tipo uns 1 grau mais ou menos assim, acho que foi que eu peguei. Menos qu é bastante, Tha? bastante não,

**Gustavo Akira Uekita:** dá menos 4

**Erika Miwa Takahama:** muito pouco.

**Thiago Lobo Da Silva:** É,

**Gustavo Akira Uekita:** bastante.

**Thiago Lobo Da Silva:** muito frio, muito frio.

**Gustavo Akira Uekita:** É muito frio.

**Thiago Lobo Da Silva:** Acho que o Henrique tá fora, né,

**Gustavo Akira Uekita:** Eh,

**Thiago Lobo Da Silva:** pelo slike

**Gustavo Akira Uekita:** uma boa pergunta. Eu acho que sim.

**Thiago Lobo Da Silva:** dele.

**Gustavo Akira Uekita:** Ah, verdade. O Henrique tinha exame hoje.

  
  

### 00:08:44

  

**Gustavo Akira Uekita:** Eh, o Rick tem exame hoje.

**Thiago Lobo Da Silva:** Aham.

**Gustavo Akira Uekita:** Então, não, tá off mesmo. Tá off até amanhã. Que ele tava fazendo aquele exame lá de pressão, né?

**Thiago Lobo Da Silva:** Uhum. Beleza. Bora começar aqui então da direita paraa esquerda. Acho que ontem foi mais,

**Gustavo Akira Uekita:** Угуm.

**Thiago Lobo Da Silva:** ah, foi o do loading, né? O loading screen para prod lá do Wet. E em stagionamento lá do documento da certa, né? Já mandei no trust and financial risk lá o a revisão para eles. Aguardando o review deles. Acho que tá para deixar em validação ali. Ah, em code review, eu peguei essa tarefa do do webshell, né? Eh, adicionar o bem tranquila essa tarefa. Adicionar esse um structure document ali nesse blocked, eu vou revisar com vocês hoje na reunião ali que a gente já consegue fazer, né? Eh, acho que tem um pouco a ver com a tarefa que o Luiz terminou agora.

  
  

### 00:09:51

  

**Thiago Lobo Da Silva:** Daí a gente consegue testar já.

**Luiz Morais:** Isso. Depois dele,

**Thiago Lobo Da Silva:** E

**Luiz Morais:** queria até fazer uns comentários sobre ela, sobre a minha que envolve a de vocês,

**Thiago Lobo Da Silva:** beleza,

**Luiz Morais:** que eu acho que é bom seria um padrão, que a gente já tinha até conversado antes, mas o deixar depois

**Thiago Lobo Da Silva:** fechou. Eu marquei agend da nossa tarde também pra gente eh alinhar esses testes aí até iniciar. E aí peguei essa hoje de manhã do Webshell ali também. Aí já tô atuando em cima. No mais sem

**Gustavo Akira Uekita:** Boa,

**Thiago Lobo Da Silva:** impedimentos.

**Gustavo Akira Uekita:** boa.

**Thiago Lobo Da Silva:** Passar aqui pro

**Gustavo Akira Uekita:** Opa. Ontem passou a a parte de orquestração,

**Thiago Lobo Da Silva:** aira.

**Gustavo Akira Uekita:** né, da implementar orquest orquestrador de structure document. Eh, isso eu fui ver os padrões de dentro do próprio widget, né? A gente tava fora dos padrões por causa do orquestrador. Tinha algumas partes que não tavam condizentes com a nova arquitetura.

  
  

### 00:10:56

  

**Gustavo Akira Uekita:** Eu fiz a refatoração já, já tá em code review, se vocês quiserem lá ver, eu marquei vocês lá no no canal de code review. Eh, eu refatorei para não ter mais proping, eh, retirar os props já de textos também pra gente tá de acordo com o padrão. Ã, já tô também, já tô escrevendo as tarefas de look pra gente ir pro padrão que o Luiz sugeriu lá na tradurso já vai fazer com que a gente termine a parte de widgets e a gente depois dessas tarefas a gente já pode começar os testes em stage, beleza? Mas é isso do Microsoft to Kit. Eu respondi uma uma dúvida do Eduardo Costa e espero que ele aprove o PR pra gente já deixar livre pro pessoal de top.

**Thiago Lobo Da Silva:** Beleza, luz.

**Luiz Morais:** Boa. Eh, eu já movi para don aquela de do teste de biometria. Como eu falei, eu eu finalizei ontem, eu mandei ainda alguns PRs de ajuste ontem. Eh, tá liberado já para teste em pród essa de biometria. O detalhe é que precisa resolver a obra de Henrique.

**Henrique Luiz Sousa:** Bom dia,

**Luiz Morais:** Eh, aproveita que eu comecei agora voltar só um pouquinho,

**Gustavo Akira Uekita:** Ja.

  
  

### 00:12:33

  

**Luiz Morais:** acabei de começar. Eh, ontem teve um erro no orquestrador que ele ficava com dois load, o load continuava carregando, abriu uma trad. Se vocês já acompanharam lá também, pessoal, já abriu uma tesque para resolver, mandei os últimos péss de ajustes no no de biometria. Eh, no pós dele queria comentar alguns porque vale, possivelmente vai ter parecido nos outros. Finalizei o de teste de biometria, já coloquei para don card, já está liberado para testar em produção. Agora tem um pré-requisito que é resolver a flag de produção, que a flag de esteja tá manual, ele tá bloqueado inclusive para produção. Só aparecer o legado. Detalhe que eu retestei ontem, tanto o Legardo quanto o novo wid, tanto desktop, quanto em eh mobile, tanto do simulador quanto real. Eu recomendo fazer esses três eh cenários de teste porque teve diferenças,

**Henrique Luiz Sousa:** Ча.

**Luiz Morais:** viu? Tem diferenças de um pro outro. Eh, puxei o edit de ingestão de documentos. Agora eu vou fazer os testes dele.

**Henrique Luiz Sousa:** M.

**Luiz Morais:** No momento eu tô revisando o PRS. Eh, uma última fala sobre esse widget de biometria é que o legado ele não tem rodapé.

  
  

### 00:13:59

  

**Luiz Morais:** O novo tem um rodapé. E aí talvez vala vha dar uma olhada a Érica, se precisa fazer alguma melhoria de X, porque como antes não tinha nada embaixo para olhar, era mais tranquilo, algumas coisas ficavam no topo. Agora parece que tem um espaço muito grande, parece que algumas coisas deveram estar mais abaixo, talvez centralizada, talvez vale dar essa olhada aí, mas aí seria já como tes de melhorias. Pronto. Eh, para finalizar de documentoscopia e no momento tô refazendo essas revisões aí de PR e do Spider. Minha parte

**Erika Miwa Takahama:** Eh, você comentou que dava para testar em produção,

**Luiz Morais:** era

**Erika Miwa Takahama:** né? Eh, você consegue criar um link para mim para eu conseguir testar ou em stage mesmo, se for mais fácil?

**Luiz Morais:** eu consigo gerar um link para você. Esteja em produção, tá? tá liberado para começar a validação, mas tem que resolver essa questão da flag primeiro.

**Erika Miwa Takahama:** Ah,

**Luiz Morais:** Então você não vai conseguir,

**Erika Miwa Takahama:** tá bom,

**Luiz Morais:** só o engenheiro que vai conseguir.

**Erika Miwa Takahama:** tranquilo.

**Luiz Morais:** Mas eu já te passo o link em stage,

**Erika Miwa Takahama:** Pode ser.

  
  

### 00:15:03

  

**Erika Miwa Takahama:** Perfeito.

**Luiz Morais:** viu?

**Erika Miwa Takahama:** Se você conseguir fazer aquele mesmo esquema da outra vez de deixar várias vezes para eu conseguir testar tanto no celular e desktop, aí eu eh consigo fazer no mesmo link ou não tem

**Luiz Morais:** É, agora agora tem uns bloqueios.

**Erika Miwa Takahama:** como,

**Luiz Morais:** Eu vou deixar para falar no pós dele, porque eu acho que vale tanto comentar isso quanto outras coisas que vai servir para quem vai terar os outros widgets,

**Erika Miwa Takahama:** tá?

**Luiz Morais:** porque tem uns os caminhos é diferente, tem umas regras diferentes. Na no pós dele a gente fala, na verdade já acabou a dele, né? Então já vou entrar. Ó, agora a gente não pode bater direto nele, a gente tem que ir pelo lead form. Então, cada biometria que você tentar e finalizar, você vai ter que gerar um outro lei forum e começar do início de novo. Então, primeira coisa é essa. Eu não vou conseguir gerar daquela forma, mas a gente pode sempre ir te passando os links. Eh, outra coisa aqui pra gente testar biometria, a gente vai ter que, por exemplo, fazer o que tem antes, eh, preencher a questão de identificação, subir documentos, eh, e tudo isso tem dois caminhos. Já já comentar isso porque serve para quem vai testar os outros.

  
  

### 00:16:05

  

**Luiz Morais:** Um caminho é você preencher no de forma normal, só que é cheio de regrinhas de stage de mock, que é muito ruim. Eu mesmo tive muita dificuldade de parecer que não tinha dinheiro para mim, etc. Então tem um aplicativo que eles criaram para facilitar isso, é o Lapstep Editor. E aí tem um repositório, tem documentação, tudo para subir eles. Ah, tem que habilitar o cadastro de consultor. Pode pedir para Vinícius que tá lá no canal de review de Prodtec, ele que habilitou mais rápido falar quatro pessoas. Já citei esse noto dele. Esse aplicativo ele já gera os dados do jeito que tem, porque tem umas regrinhas, tem uma placa que tem que ser ela, a idade tem que ser mais de 50 anos. O aplicativo já gera tudo. Ele já gera inclusive o link para você cair no ponto certo, pegar, copiar os dados aqui, preencher ali, viu? Então eu recomendo quando for testar vocês usarem esse aplicativo porque ele evita muito muitos desafios da stage. Então em resumo é

**Erika Miwa Takahama:** Eu eu posso usar esse aplicativo,

**Luiz Morais:** isso.

**Erika Miwa Takahama:** talvez não tenha permissão, né?

**Luiz Morais:** Não, você pode, se você tiver o cad você pedir para ele habilitar o cadastro consultor, só que para configurar o ambiente você vai ter um trabalhinho.

  
  

### 00:17:18

  

**Luiz Morais:** Então inicialmente a gente pode te passar no link depois você tiver um tempo aí. Você pode, é, você teria que configurar o ambiente e tudo, porque ele não é algo instalável, ele é local.

**Gustavo Akira Uekita:** É boa. É que para pensar que a gente vai ter que testar o structured, por exemplo, a gente vai ter que pensar onde em que leit a gente vai colocar para testar ou se a gente vai criar um leit farm nosso para testes. Porque assim, ou a gente vai ter que injetar numa injetar ele para testar com o CJ web, né? Ou a gente só vai testar ele a parte de widget primeiro e depois quando já tiverem o a configuração pra gente não tá em não tá invadindo espaço de outra equipe, né?

**Luiz Morais:** para não ter que criar artefatos que depois vai jogar fora. Aí uma opção seria ou já saber em que etapa ele vai estar dando uniforme já colocar e tem como a gente colocar lá ele para ele não não rodar em produção ou então já criar

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** aquele shell que conversou, se vocês lembram, até com Aurélio para poder fazer fazer via link e a gente já bater

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** direto, porque eles não ficam hospedados no servidor web,

  
  

### 00:18:33

  

**Gustavo Akira Uekita:** M.

**Luiz Morais:** eles ficam só no artifactor. Com esse shell que a gente criaria, a gente poderia rodar ele através de arqu já testaria, já servia para testar e também já ficaria pronto esse isso aí já servindo para biometria ver link do V.

**Gustavo Akira Uekita:** Sì.

**Henrique Luiz Sousa:** Uma dúvida, eh, a gente não consegue na no front que a gente tem ali aquela naquela telinha

**Luiz Morais:** Você

**Henrique Luiz Sousa:** já de biometria, eh, utilizar o componente, substituir o que o que tá lá no o no a versão antiga pelo componente já do CJ Widit,

**Luiz Morais:** tá falando em produção ou para teste?

**Henrique Luiz Sousa:** para é para teste,

**Luiz Morais:** para

**Henrique Luiz Sousa:** para não ter que passar por todo esse esse fluxo, né? A gente tá vai ter que validar todo o ciclo de vida ali do lead para testar uma

**Luiz Morais:** teste.

**Henrique Luiz Sousa:** biometria, mas a ideia é que a gente possa usar o componente na no que a gente já tem agora

**Gustavo Akira Uekita:** Угу.

**Henrique Luiz Sousa:** e ter um um método de teste semelhante ao que a gente possui,

**Luiz Morais:** Uhum. Uhum.

**Henrique Luiz Sousa:** né?

**Luiz Morais:** Eh, em local host consegue. Quando a gente sobe, aí a gente consegue rodar por a gente tem o bloqueio do SDK.

  
  

### 00:19:52

  

**Luiz Morais:** Então, dá para ver pelo menos que o ID tá funcionando e tudo. Se o FDK não tem o pez alteração, você já vai ler dar a a tesque porque

**Henrique Luiz Sousa:** Mas prestage não não sobe, não rola.

**Luiz Morais:** o deploy hoje ele deploy só no artifactor, no JF, ele não planta em servidor web e só quem o o shell do web puxa lá do artifactor e aí injeta ele. É por isso que o o único acesso que tem hoje é

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** Não, mas o deploy seria o nosso front.

**Luiz Morais:** pelo

**Henrique Luiz Sousa:** A gente quer usar só o componente que tá lá. Eh, eu não quero apontar para eles, não quero usar nada. Eu quero injetar o componente na minha experiência.

**Luiz Morais:** isso é para isso precisa que a gente crie esse outro app root que vai fazer algo parecido com trust apps que a gente tem hoje. Aí esse app root ele teria sim um aplicativos em servidor web que aí injetaria a libro MF.

**Henrique Luiz Sousa:** Mas aí o appro tá a ruot criaria lá no no CJ widit para permitir que ele

**Luiz Morais:** Não, ele ele ele isso.

**Henrique Luiz Sousa:** sejautilizado.

**Luiz Morais:** Ele no CJ Widit ele na verdade que no CJ web que a gente cria ele como shell standalone app.

  
  

### 00:21:03

  

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** Ele fica fora do do lead form,

**Henrique Luiz Sousa:** Tá,

**Luiz Morais:** ele fica

**Henrique Luiz Sousa:** tá. Eh,

**Luiz Morais:** separado

**Henrique Luiz Sousa:** em para que seja possível utilizar em benefícios, a gente vai ter que fazer isso,

**Luiz Morais:** e benefícios é o via link, né?

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Ou não?

**Henrique Luiz Sousa:** não.

**Luiz Morais:** Não, se for ler de forme, do jeito que tá hoje,

**Henrique Luiz Sousa:** Fora do é o lead for,

**Luiz Morais:** a gente só precisaria criar outro,

**Henrique Luiz Sousa:** fora desse pipeline, fora dessa esteira. É, é outro,

**Luiz Morais:** aí teria que ser outro L de for aí outro L de forma.

**Henrique Luiz Sousa:** outro caminho. É.

**Luiz Morais:** A forma que estamos falando do nosso biometria Vlink não envolve de forma é um app do tipo shell que ele ele pode ser acessado pelo seu pelo navegador e aí ele a gente pode rodar qualquer outro mini app nosso dentro desse shell. Não tem a ver com le pra gente colocar em em benefícios. Aí provavelmente vai ter que ter o le de forma de benefícios até mesmo para a comunicação entre o deles ou não. Possivelmente ter que criar, provavelmente ter criar um outro uniforme.

  
  

### 00:22:02

  

**Gustavo Akira Uekita:** M.

**Luiz Morais:** Isso é possível fazer inclusive antes dele em migrar

**Henrique Luiz Sousa:** O que eu eh me explica um pouquinho um pouquinho melhor o que você se refere como lead

**Luiz Morais:** o eh

**Henrique Luiz Sousa:** form.

**Luiz Morais:** leador, tudo que o acontece no novo mono que o para

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** comunicar entre um edit e outro tem que ser com lead form. de forma uma configuraçãozinha que diz primeiro passo é o eh identificação ou login cadastro. Segundo passo é documento, terceiro passo é biometria.

**Henrique Luiz Sousa:** Tá bom.

**Luiz Morais:** É uma configuraçãozinha isso,

**Henrique Luiz Sousa:** Liforme a experiência do produto para fazer ali aquela para fechar aquele

**Luiz Morais:** né? A jornada são os passos da jornada,

**Henrique Luiz Sousa:** contrato com o cliente, a jornada. Tá? Tá bom. Agora vamos sair do lead form.

**Luiz Morais:** os steps da jornada.

**Henrique Luiz Sousa:** Vamos falar aqui. Eu tenho um uma paginazinha aqui, um front end. Pelo react. Não posso utilizar o componente que eu

**Luiz Morais:** Se você quiser bater só nele,

**Henrique Luiz Sousa:** criei.

**Luiz Morais:** você tendo esse shell, você já pode.

**Henrique Luiz Sousa:** Tem que ter o shell lá no no CD web,

  
  

### 00:23:04

  

**Luiz Morais:** Mas benef isso, isso aí esse shell serve para qualquer um que quiser bater diretamente,

**Henrique Luiz Sousa:** tá?

**Luiz Morais:** mas se você quer benefícios, ele vai ele vai ser como lead também, né?

**Henrique Luiz Sousa:** Ele vai ter,

**Luiz Morais:** Ou não?

**Henrique Luiz Sousa:** ele tem o lead form dele que tá fora da dessa, da esteira nova e eles vão precisar usar esse componente.

**Luiz Morais:** Então, para ele entrar na esteira nova, ele precisa configurar um L de for.

**Henrique Luiz Sousa:** Não, ele não vai entrar na esteira nova,

**Luiz Morais:** Então,

**Henrique Luiz Sousa:** não. Ele vai na esteira que ele tá,

**Luiz Morais:** hum

**Henrique Luiz Sousa:** ele precisa usar o nosso MFE, nosso

**Luiz Morais:** Ah, eu essa parte eu vou te dever que eu vou verificar,

**Henrique Luiz Sousa:** componente.

**Luiz Morais:** mas eu acho que ele consegue porque está no artifactory JF. Então, de lá pode injetar tanto no costume de no web quanto em qualquer outro.

**Henrique Luiz Sousa:** Tá, tá bom.

**Luiz Morais:** Eu acho que

**Henrique Luiz Sousa:** E aí agora, agora a minha pergunta para você,

**Luiz Morais:** ele

**Henrique Luiz Sousa:** a gente não pode injetar também no nosso front end de trust aqui?

**Luiz Morais:** injetar o novo do nosso frontend Trust.

**Henrique Luiz Sousa:** É, é,

  
  

### 00:24:03

  

**Luiz Morais:** Pode eh Trust Apps, o I pode injetar ele.

**Henrique Luiz Sousa:** é,

**Luiz Morais:** Então a gente pode substituir,

**Henrique Luiz Sousa:** é, é isso que eu que eu tava tentando falar,

**Luiz Morais:** pode, pode.

**Henrique Luiz Sousa:** mas eu não tá.

**Luiz Morais:** Perfeito. Então, dessa forma, a gente não precisaria eh manter dois. A gente pode manter só um

**Henrique Luiz Sousa:** É, aí para sta já poderia tá usando lá na nossa no Trust,

**Luiz Morais:** agora.

**Henrique Luiz Sousa:** eh, já tá utilizando isso e e permitiria testar toda toda a

**Luiz Morais:** Poxa, é legal isso aí, cara.

**Henrique Luiz Sousa:** sequência de

**Luiz Morais:** Perfeito.

**Henrique Luiz Sousa:** telas.

**Luiz Morais:** É uma forma da gente já aposentar o legado. Tanto pode fazer isso quanto pode eh qualquer BU ele injetar diretamente

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** do wid lá também, porque ele geram uma limba. Então a gente pode injetar o trest XY para bater direto via link, quanto eles podem chamar via parcel no

**Henrique Luiz Sousa:** É, aí não precisa nem gerar o link lá no no CJ web ouit.

**Luiz Morais:** deles.

**Henrique Luiz Sousa:** A gente pode gerar, continuar mantendo a experiência via link onde tá a intrust e a gente usa só o o componente, injeta o componente na nossa experiência.

  
  

### 00:25:09

  

**Luiz Morais:** Pode, é possível. Só tem um um tradeoff aí que a gente vai continuar trabalhando com repositório legado,

**Henrique Luiz Sousa:** Eu

**Luiz Morais:** parte legado, parte antigo, mas temporariamente pode ser uma

**Gustavo Akira Uekita:** Ja.

**Henrique Luiz Sousa:** acho que é um bom caminho temporariamente. Pode ser bem mais rápido, bem bem mais simples pra gente desbloquear agora.

**Luiz Morais:** boa. Inclusive,

**Henrique Luiz Sousa:** E

**Luiz Morais:** acho que agora já dá um prompt aí pro Claudinho,

**Henrique Luiz Sousa:** é,

**Luiz Morais:** ele já faz

**Henrique Luiz Sousa:** pô, e acho que isso já resolveria a questão do link,

**Luiz Morais:** isso.

**Henrique Luiz Sousa:** desbloquearia e a gente deixa mapeado para Q3 essa esse ajuste aí, fazendo toda a solução definitiva.

**Luiz Morais:** Uhum. Me tira uma dúvida. Eh, todos os que usam hoje via link estão sem o leadform, né?

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** Fora do leadform.

**Gustavo Akira Uekita:** todos que utilizam via links. Sim, é, na verdade, quase todo mundo tá fora do form.

**Henrique Luiz Sousa:** Ehm

**Gustavo Akira Uekita:** O deform em C só tem o de alto bem específico ainda que é do padrão ouro, né? Talmente

  
  

### 00:26:11

  

**Luiz Morais:** Pronto. Aí a gente só tem que ter esse cuidado para quando eles começarem a migrar não ficar vai no liforme,

**Henrique Luiz Sousa:** né?

**Luiz Morais:** volta no legado,

**Gustavo Akira Uekita:** isso

**Luiz Morais:** vai noforme.

**Henrique Luiz Sousa:** Mas normalmente quando eles optam pela solução via link é porque já saiu ali da experiência deles,

**Luiz Morais:** E

**Henrique Luiz Sousa:** o cliente precisa receber via WhatsApp,

**Luiz Morais:** já vão puxar de lá.

**Henrique Luiz Sousa:** SMS e, né,

**Luiz Morais:** Boa,

**Henrique Luiz Sousa:** e já tá fora mesmo, então não teria muito o que

**Luiz Morais:** perfeito.

**Henrique Luiz Sousa:** fazer.

**Luiz Morais:** Então,

**Gustavo Akira Uekita:** S

**Luiz Morais:** então temporariamente a gente já resolve rápido o via link já com o novo widit dessa forma aí. E aí fica pra gente criar o shell futuramente, porque a gente não vai ficar podendo usar esse trusts y legado. Não é legal ficar continuar usando ele. É legal criar a versão dele já de novo, mas por enquanto já vai funcionar e não vai entendir.

**Henrique Luiz Sousa:** É, é,

**Luiz Morais:** Beleza.

**Henrique Luiz Sousa:** fica um débito técnico pra gente corrigir,

**Luiz Morais:** Nossa,

**Henrique Luiz Sousa:** mas o mais importante é que os o os componentes já foram para lá, né?

  
  

### 00:27:08

  

**Luiz Morais:** já resolveu o problema,

**Henrique Luiz Sousa:** E a gente pode até remover eh depois remover do do

**Luiz Morais:** né, principal. Perfeito.

**Henrique Luiz Sousa:** remover de lá do local, né? Aí depois que benefícios migrar também, aí a gente já faz a remoção. Mas beleza.

**Luiz Morais:** Primeiro feito,

**Henrique Luiz Sousa:** A acho que a gente pode,

**Luiz Morais:** depois perfeito. Top.

**Henrique Luiz Sousa:** é a ideia pode ser ruim, né? que pode não dar tempo depois para fazer a virada,

**Luiz Morais:** Não, não é não.

**Henrique Luiz Sousa:** né? Mas eh acho que nesse momento de de fechamento aqui acho que é

**Luiz Morais:** Mas acho que é ótima, ótima ideia

**Henrique Luiz Sousa:** bom.

**Luiz Morais:** aí.

**Henrique Luiz Sousa:** Boa. Beleza.

**Guilherme Malinski:** Acabou, né? Cheguei atrasado. Foi mal, tropa.

**Henrique Luiz Sousa:** E aí, Gui?

**Gustavo Akira Uekita:** que tranquilo.

**Luiz Morais:** A notícia que eu acho que interessa muito a você é que teste de este de biometria já foi zerado,

**Henrique Luiz Sousa:** Beleza.

**Luiz Morais:** já tá liberado para começar teste de produção. Vou fazer o teste de documentoscopia.

  
  

### 00:28:06

  

**Luiz Morais:** Agora, como já tem muita coisa configurada e até aprendizado, vai ser que até mais rápido.

**Henrique Luiz Sousa:** Boa. Vale liberar pro pessoal de orquestration lá eh atualizar o componente em stage já para para eles testarem.

**Guilherme Malinski:** maior que vale.

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** Acho que sim. Eu vou dar um toque aqui no pessoal, aproveitar que eles estão aqui na minha frente, já falo com

**Henrique Luiz Sousa:** é que aí eles apontam já para pra experiência no edit

**Guilherme Malinski:** ele.

**Henrique Luiz Sousa:** e já já ganha a barriga em cima, né?

**Guilherme Malinski:** Já tá em show de bola.

**Henrique Luiz Sousa:** É.

**Luiz Morais:** em já dá para testar. Eh, agora tá com uma flag lá, porque o default é o legado para não mexer na experiência.

**Thiago Lobo Da Silva:** Ora

**Luiz Morais:** Então,

**Guilherme Malinski:** deal

**Luiz Morais:** quando entra no widget, tem que colocar uma flag para ele poder aparecer, viu?

**Guilherme Malinski:** de tá fechado.

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** Газ.

**Erika Miwa Takahama:** de lá uma duas alterações, tá no na tela. E o stepperzinho eu acho que não vai rolar para eles colocarem agora, porque todos os componentes têm que estar lá para começar a colocar os steppers.

  
  

### 00:29:10

  

**Erika Miwa Takahama:** Então faltaria o de documentoscopia também.

**Luiz Morais:** É,

**Erika Miwa Takahama:** เอ

**Henrique Luiz Sousa:** Так.

**Luiz Morais:** agora vale pensando quando colocar esse step em algumas telas vai ficar espremido, não vai dar para ver muita coisa importante. Teve algumas telas aí que já não, o botão de continuar já quase não aparece.

**Erika Miwa Takahama:** daquela primeira tela de introdução. É, esse é um outro ponto, na verdade, que eu Ah, é que é o primeiro print que você fez, né, que você mandou lá. Eh, esse é um ponto que a gente tinha conversado, lembra? É separado, Luiz, que da gente fazer o botão fixo lá embaixo.

**Luiz Morais:** tem o botão.

**Erika Miwa Takahama:** Isso também eu acho interessante a gente ter. A gente

**Luiz Morais:** E aí quando colocar o o o step indic mais menos telas vai

**Erika Miwa Takahama:** e exato.

**Gustavo Akira Uekita:** Eh

**Luiz Morais:** aparecer o

**Erika Miwa Takahama:** É, vai ser importante deixar ele fixo.

**Luiz Morais:** botão.

**Erika Miwa Takahama:** A gente tinha criado uma tese para isso, né? Eu lembro que eu falei, acho que eu falei contigo, Luizes, eu não lembro aonde eu criei isso.

  
  

### 00:30:15

  

**Luiz Morais:** A última que você falou era tela de sucesso que a gente tinha colocado lá. Essa daí eu não lembro.

**Erika Miwa Takahama:** Eu acho que deixa eu ver com histórico para nossa

**Gustavo Akira Uekita:** É,

**Erika Miwa Takahama:** conversa.

**Gustavo Akira Uekita:** mas depois a gente vai ter que migrar o o as coisas para os componentes certinhos, né? Porque a gente só migrou por enquanto do jeito que tava em trust. a gente ainda não fez migração, por exemplo, para base layout, nem nada nesse sentido, pelo menos o que eu tinha visto antes. Então, tecnicamente, a gente vai ter que fazer algumas algumas mudanças de componente mesmo.

**Luiz Morais:** Mas esse aí já tá usando o base layout ainda.

**Gustavo Akira Uekita:** Ah, não, nos botões, etc., Porque é só no seeder,

**Luiz Morais:** Ah, nos botões não, só no header.

**Gustavo Akira Uekita:** no footer e é mais que estão de conteúdo mesmo, porque aí a gente colocando no bas layout, o botão, por exemplo, ele sempre vai aparecer lá embaixo, vai tá de acordo com o padrão já de

**Erika Miwa Takahama:** Não, mas é que o, eu não sei se é exatamente isso que você tá falando, mas o de layout, o botão é fixo lá, só que o nosso não tá fixo.

  
  

### 00:31:22

  

**Erika Miwa Takahama:** O restante dos componentes tá fixo porque a gente fez fixos, né?

**Gustavo Akira Uekita:** Ah, não, é que o botão era para manter o padrão, né? Porque atualmente a gente tá fora do padrão mesmo e tipo para depois passar para ser fixos embaixo sem

**Erika Miwa Takahama:** É,

**Gustavo Akira Uekita:** sem maiores problemas mantendo eh como o resto do repositório.

**Erika Miwa Takahama:** tá. É boa. Eu mandei aqui no chat a tesca que eu tinha criado, só que eh eu tinha criado ele para mudar tanto em biometria e documentoscopia na mesma tesque. Não sei se vale separar, se ficou mais fácil para vocês. Aí só duplicar.

**Luiz Morais:** É, são dois PRs, então acho que faz sentido preparar. Vai, dá pra gente quebrar também coisa.

**Erika Miwa Takahama:** Você duplica então, por favor.

**Luiz Morais:** Pronto, pode ser.

**Erika Miwa Takahama:** Obrigada.

**Luiz Morais:** Essa, essa daí é do fixo,

**Erika Miwa Takahama:** é de deixar lá

**Luiz Morais:** né?

**Erika Miwa Takahama:** fixo.

**Luiz Morais:** E o botão quando a tela é grande ele sobe. Quando a tela é pequena, fica fixo. Tem que tratar essa responsabilidade aí,

**Erika Miwa Takahama:** Não,

**Luiz Morais:** né?

**Erika Miwa Takahama:** na verdade é deixar fixo para todo mundo e ele vai ficar tipo um footer.

**Luiz Morais:** Hum.

**Erika Miwa Takahama:** Quer que eu explique melhor até?

**Luiz Morais:** Não entendi. Entendi. E tem até alguns widgets de outras de outros steps, outros deus que já estão assim também.

**Erika Miwa Takahama:** É isso. Perfeito. Eu acho que quase todos os outros.

**Luiz Morais:** Acho que vale a gente olhar se não já tem lá esse componente compartilhado. Vou ter que criar o nosso. Provavelmente já tem.

**Henrique Luiz Sousa:** Fechamos, galera. Boa. Valeu,

**Erika Miwa Takahama:** Fechou,

**Henrique Luiz Sousa:** pessoal. Bom dia para todos.

**Guilherme Malinski:** Valeu, galera.

**Luiz Morais:** Valeu.

**Erika Miwa Takahama:** gente.

**Gustavo Akira Uekita:** Pessoal,

**Luiz Morais:** Bom dia,

**Gustavo Akira Uekita:** bom dia.

**Guilherme Malinski:** Yeah.

**Erika Miwa Takahama:** C.

**Gustavo Akira Uekita:** Так.

**Henrique Luiz Sousa:** Valeu,

  
  

### A transcrição foi encerrada após 00:33:44

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr