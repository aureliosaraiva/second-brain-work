---
title: FUP semanal - Aprofundamento projeto Kanastra-Creditas
date: 2026-07-17
datetime_madrid: "2026-07-17 19:32"
datetime_brt: "2026-07-17 14:32"
source: notion-meeting-notes
notion_page_id: 3a0ed3be185b81399be2fe7009000bf0
notion_url: "https://app.notion.com/p/3a0ed3be185b81399be2fe7009000bf0"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4810
raw: _raw/reunioes/2026-07-17_fup-semanal-aprofundamento-projeto-kanastra-creditas/notion-09000bf0.md
raw_id: reu-2026-07-17-fup-semanal-aprofundamento-projeto-kanas
---

# FUP semanal - Aprofundamento projeto Kanastra-Creditas

## Resumo

### Tarefas
- [ ] Montar apresentação com todas as funcionalidades do Dashboard e enviar até segunda-feira para feedback
- [ ] Abrir chamado com listagem de erros da CERC para análise do time do Bruno
- [ ] Cobrar liberação de tokens dos fundos complementares incorporados no Tempos 2 junto ao Maicon, Liba e Will
- [ ] Compartilhar processos desenhados para conexão por API após mapeamento interno
- [ ] Desmarcar agenda de quarta-feira da semana seguinte (reunião será reagendada)
- [ ] Escalar questão do extrato de custódia (Tiago e Neto)
- [ ] Conversar com auditor sobre checklists de auditoria
### Progresso
**Dashboard CERC**
- Conciliação CERC finalizada: estoque às 9h com ativos conciliados prontos para cessão
- Motivos de não conciliação disponíveis para exportação
- Ajustes solicitados por Rafa estão sendo implementados
- Retornos do Credit Assets e API da CERC ainda em desenvolvimento (previsão: semana seguinte)
**Implementação de Cross-Checks**
- Cross-check pré-envio é complicado, então será feito pós-envio
- Processo: enviar todas as carteiras, Thiago e time fazem check, e reprocessam/reenviam se necessário
**Migração CLIC para IDT**
- Prazo prorrogado
- Virada de chave dos fundos 2 e 4 prevista para semana seguinte (para testes)
- Expectativa: conclusão até final de julho/primeira semana de agosto
**Alinhamento com EndBank e ANGAR**
- Mais de 20 sessões não foram finalizadas
- Chamado aberto na CERC para reabrir sessões
- Rafa acompanhando de perto para resolver problemas de contratos cancelados e sessões finalizadas
**Módulo de Despesas**
- Último time onboarded foi o de garantias (call com Renata há 2-3 semanas)
- Todos os times já foram abordados e estão usando
**Processos Internos**
- Fluxos alinhados para descentralização de informação
- Time jurídico assumiu comunicação com Creditas quando necessário
- Redução da sobrecarga no time de contabilidade do Kaique
**Melhorias Sentidas**
- Chegada de Pedro ajudando o Gainon aumentou velocidade na resolução de problemas
- Comunicações mais frequentes e eficazes
- Volume de temas pendentes diminuiu significativamente
- Grupo de WhatsApp mais tranquilo
- Problemas de fechamento sendo atacados mais tempestivamente (resolvidos em 10-12 dias vs. mês inteiro anteriormente)
### Bloqueios
**Retornos da CERC**
- Status ainda são genéricos e não melhoraram
- CERC informou que análise erro a erro demandará tempo
- Prazo atrasado
**Tokens CLIC**
- Tokens liberados incluem apenas Tempos 2, mas não os fundos complementares incorporados
- Burocracia da CLIC para liberar acesso necessário para migração
**Integração por API (31 de agosto)**
- Prazo desafiador do lado da Kanastra
- Necessidade de mudanças de processo antes de conectar (exemplo: check antes de envio de renegociação e cessão)
- Objetivo: não apenas conectar por API, mas resolver problemas processuais subjacentes
- Foco em "amarrar bem todas as pontas" ao invés de apenas migrar tecnologia
**Fechamento Contábil**
- Ainda há reclassificações pós-fechamento pelo time de contabilidade
- Erros no fluxo de contingências (dois fundos com provisões incorretas)
- Fluxo redesenhado com times do Everton e da Júlia, mas ainda precisa ser testado
**Auditoria**
- Sem avanço visível ainda (aguardando novas auditorias)
- Pontos pendentes ainda não identificados
**Validação de Leitura de TED e Controle de Garantias**
- Em desenvolvimento, mas só terão impacto após tombamento dos fundos para novo sistema
**Tombamento para Orchestrator e IDT**
- Ainda não iniciados, dependem de integrações via API

## Transcrição

Tá, beleza, eu vou... depois eu crio um, porque eu acho que eu já estou com todos os materiais que eu precisava.
Não há tão como o cláudio, não é verdade?
E a Aurélia, muita festa aí na Espanha?
Ai, que povo sem graça!
ponto alto, né? Não é igual brasileiro. Não, mas domingo vai ter. Não vejo ninguém na rua aqui.
Espanha, não tem ninguém com bandeira em janelas do prédio, nada disso aí, nada, você não vê nada. A galera não tá animada, não. Não, Domingos... Espanhol é muito animado. Espanhol vai pro bar de segunda a segunda. Os caras são fanáticos também, não são? Futebol...
deles. O Brasileiro é bem extravagante. Então, comparado a nossa testa aí, cara, aqui é nada, assim, a galera parece que é um dia normal, né? E aqui no dia de jogo dava nove da manhã todo mundo já de roupa do Brasil todo mundo não é possível domingo vai tá cara porque
São muito festeiros na Espanha, os caras vão pro bar todo dia, é impressionante.
Os nossos espanhóis aqui estão animados. O Sérgio, a Maria e o Ricardo estão pilhados aqui. O Ricardo é fanático por futebol. Eu vi, eu vi.
você vai ver tem isso diferenças regionais possível é possível e eu confesso que Eu sou meio desligada, mas na Copa eu fico mais animada.
A gente espera mais alguém aí? O Neto vai entrar? A Dani falou que estava exiliante. Eu mandei mensagem para ele aqui, estou só vendo se ele vai, mas senão a gente vai tocando aqui de mais um ou dois minutos, se ele não respondeu. Eu já compartilho a tela aqui com o nosso Notion e a gente vai tocando, tá bom? Tô dormindo.
Não, isso chegou.
E neto.
E aí, tá terminando o mic.
Bom prazer. Prazer em vê-los todos. Olá. Você gostou? Não. Muito. Recomendo a todo mundo. Aqui na agenda agora tá a Nalu e a Elisa, tá? Eu não sei se vocês conhecem, se o Nath conhece porque os outros já conheceram. Mas a Nalu é de engenharia, a Elisa é de produto, e a Nalu, quando a gente começou as conversas, ela estava de férias E aí a gente depois colocou ela na conversa aqui também, porque ela que é responsável por a parte de tecnologia
Daqui do nosso tipo de funding, né? Toda essa parte aqui de funding.
Prazer, Netos. Demais a gente ver o quarta-feira, né? Sim. Exato. Boa, boa. E aí? Bora, vamos lá. Posso puxar aqui, Margulis? Só pra gente seguir o nosso rito. de todas vocês, eu vou compartilhar o Notion. Vocês estão vendo minha tela? Ainda não.
Eu pelo menos não. Agora sim.
Bom, eu vou passar aqui por status tá, acho que a gente tava passando a lista inteira, talvez não ficasse tão visual. Então, eu queria começar primeiro falando aqui... do que a gente teve de avanço essa semana, lembrando o último avanço, então, da semana passada que foi que a gente bateu a nossa reunião Margulhos, a implementação dos cross-checks.
Comentamos que fazer o crosscheck pré-envio é complicado, mas a gente... A nossa ideia é antecipar as análises dos questionamentos de vocês, tá? Então, a gente envia todas as carteiras pra gente não travar toda a cascata de fundos. O Thiago e o time dele, assim que receber as carteiras, fazem o check das carteiras. Eventuais necessidades de reprocessamento, a gente anticipa isso e reenviá-las para vocês.
Ok, isso foi o que batemos na semana passada. Para essa semana, o Thiago e o time também finalizaram ali o dashboard com as informações de SERC, com os retornos. Rogério, não, acho que vale você dar uma acordiça, que acho que você bateu com o Rafa hoje de manhã, né?
Boa! Assim, a gente não conseguiu ainda abrir para creditas para eles utilizarem, mas tá pronto o... A entrega é parcial, né? O que tá pronto primeiro é conciliação CERC, então, cara, o estoque 9 da manhã com os ativos já conciliados, prontos para serem cedidos.
Isso já está pronto e os motivos das não conciliações também Então conseguem exportar lá tudo que não está conciliado e qual que é o motivo da não conciliação Tem alguns ajustes que o Rafa pediu pra gente fazer, que eu acho que vai ajudar mais aí no operacional, fazer mais internet de editas, que a gente não tinha muita visibilidade.
Mas avançamos bem, tem outra parte do Dash que agora a gente vai implementando, que é os retornos do Credit Assets e os retornos da API da CERC, que falta implementar ainda no Dash, mas está em desenvolvimento. eu acredito que até semana que vem a gente finaliza, Margulhos, quer perguntar aí? Eu ia perguntar dos retornos da SERC, porque eu lembro que vocês estavam trabalhando nisso e também até...
ter retornos melhores, eu não sei o que evoluiu disso, porque alguns eram bem genéricos que vocês estavam reclamando deles. Posso puxar aqui, Guilhermão, porque a gente ainda está na mão da SERC disso, o Margulhos, o que a gente tem hoje são ainda com os status que a gente tinha anteriormente, a gente não conseguiu ainda a mudança do lado deles sobre isso.
Boa, mas ainda acho que eu não te atualizei, eu entrei com eles ontem para falar disso, a gente fez um call lá com o Bruno, ele me pediu a listagem, eu fiquei de abrir um chamado hoje com essa listagem de tudo Mas ele falou que provavelmente vai demandar um bom tempo lá do time dele para analisar erro a erro, o que deveria ser esse erro para ajustar os erros, tá? Mas ele está avançando também essa parte aí com o acerto, tá?
E aí depois eu posso mostrar aqui o Dash também, a gente entra mais no detalhe. Eu ia falar, vocês querem dar uma olhada ou Érica, Fábio, faz sentido de aprofundar ou a gente vai tocando com o Rafa mesmo? Podemos olhar, mas acho que é o Rafa e o time, o Rafa e a Lê, que de fato vão ser os maiores usuários. É, exatamente. Eu acho que é legal a gente estar participando da evolução.
Então, acho que, não sei se o micro a gente precisa, ou o Tiago diz a vontade para ver também, concordo com ele, manda para a gente, a gente, de repente, dá algum pitaco, mas a gente falando do que está evoluindo, do como foram as discussões, se estamos implementando, etc., acho que é legal.
Boa, eu vou montar uma apresentação aqui com todas as funcionalidades do Bash então e até segunda eu mando para vocês aí, espero o feedback de vocês aí ver o que é que... dá para melhorar e que a gente pode implementar também para ajudar mais aí, tá? Tá bem. É só uma dúvida, a gente estava tendo aqui esse ponto específico e eu vi que vocês colocaram alguns prazos aqui, esses são os prazos que a gente, quando fez aquela primeira janela, falou do curto prazo, médio prazo e os itens de longo prazo, vocês já setaram?
essas datas lá, e é isso que vocês estão mostrando aqui, se tá concluído ou se tá um track. É isso? Exatamente. Só pra eu ficar com o schedule na cabeça. Exatamente. Nesse meio do caminho, eventualmente, discussões que a gente teve nessa universidade, se a gente teve algum ajuste ou outro, tá?
de datas do que era aquela primeira apresentação que a gente fez lá, mas a ideia é justamente a gente passando sobre isso. Tá bom. Como concluído, os times de creditas que são os usuários também deram o green light, tipo, tô ok. Tá mesmo concluído, do meu lado tá funcional, é isso? É, a maior parte das coisas... esse aqui sim, o módulo de despesa sim, o resto eu acho que foram processos internos que a gente...
Preciso adaptar, eu acho que vocês vão sentir eles no tempo, inclusive também a gente aguarda feedback sobre isso, sobre os ajustes que a gente tem feito, e eu acho que esses últimos três pontos foram alinhamentos de processos internos, vocês devem sentir.
Aí no tempo também eu acho que eles dizem mais respeito a dor maior vinha na verdade do time do Kaique e da Maria, né? Eu acho que todos centralizando naquele ponto de... Decentralização de informação, então quando tinha um aumento de auditoria, a galera aqui no nosso time de contabilidade batia no time do Kaique para solicitar informações que a gente deveria ter internamente.
E organizamos todas as áreas internas, a gente alinhou um fluxo para isso não acontecer e para a gente não onerar o time de contabilidade. Ainda assim, tem informações... E a gente combinou um fluxo que o que a gente precisar de creditas, o nosso time jurídico vai pedir porque como o crédito ainda figura como agente de cobrança, tem informações que vocês...
De fato que correm atrás, a gente dá a procuração para acreditos em nome do fundo, correr atrás como advogados, despachantes, alguns prestadores de serviços. Então, para a gente tirar a dor do time da contabilidade, a gente alinhou um fluxo interno para, claro, repositórios serem feitos aqui internamente, todo mundo conseguir acessar, o que a gente não conseguir pegar, os jurídicos se falam porque isso já é alinhado entre eles.
Então acho que esses três pontos batem nisso eu acho que esses foram uns avanços aqui dessa semana eu vou. O Dani uma dúvida o modo de despesa eu lembro que ele estava. pronto e funcional, mas tinham alguns times lá dentro da Acreditas que lançavam notas de despesa que ainda não tinham sido onbordados.
que não era o Cor, eram alguns times. Você sabe se já foi apresentado para eles também? Foi, o último foi o time de garantias, o Gainon fez um call lá com a Renata há umas duas ou três semanas, né Gainon? Sim, foram abordados, tá né, quem tava faltando ali já foi abordado Tá bom O pessoal tá usando, Renan, só pra poder também cobrar
Sim, já estamos ouvindo. Tá bom.
Ok, então vamos lá porque tá...
Em desenvolvimento aqui em Discovery, acho que o que a gente comentou agora, Margulhos, sobre retornos da CERC, tá? A gente ainda não conseguiu avançar com eles, inclusive está atrasado em prazo. sobre isso. Migração do fluxo da CLIC para IDT. O que eu peguei aqui com o Merola internamente é que eles tinham...
é prorrogado o prazo, tá? Eu não sei se você tá a par disso, desse mês, eu precisava até alterar Sim, esse eu tô direto nesse aqui, tá? Obrigado. A gente deve, a semana que vem, fazer a virada de chave dos autos, tá? Tem os 2 e 4 ainda não, só pra começar a testar, porque é fundo final, menos mudança de...
de CCBs de um lugar para o outro, para começar a testar, mas a expectativa é que até final de julho, primeira semana de agosto, a gente tenha já virado tudo, tá?
Margot, só te atualizando daquela questão dos tokens, rapidamente, que vai ter que aplicar com o time de cadastro aqui para entender por que não foi para frente. nos tokens que eles liberaram para a gente só tem o Tempos 2 e não tem os fundos complementares e aí só que a Clit já fez a incorporação desses fundos no Tempos 2 e a gente deveria ter esse acesso dos fundos
foram incorporadas e não tem. Então tá com a clique a bola de conseguir liberar esse acesso pra gente, pra gente passar, tá? Tá bom, então pode deixar que eu cobro lá e eu falo direto com o Maicon então, porque não tem por que eles não liberarem isso.
Eles que notificaram a gente que vão encerrar o produto, aí ainda ficam com um monte de burocracia pra conseguir liberar os tokens aqui pra gente poder fazer a migração, né? Eu tava tratando com o Liba, acho que é Liba o nome dele, e o Will, tá? Tá, mas eu mando uma mensagem pro Will, eu vejo como que tá, qualquer coisa eu falo com o Michael, pode deixar.
Boa. Valeu.
Boa. Alinhar com a Andy Bank abaixa dos contratos na SERC. Os contratos precisam estar sempre com status cancelado na SERC. A gente já puxou a Endbank pra falar, então a gente vai ficar bem no pé deles E acho que não só com eles, a gente também sofreu com o Alto 12, acho, também Nessas semanas, né, Gai? Não lembro agora direito, mas a gente tá tentando alinhar
para que os processos sejam todos amarrados, porque senão ferra tudo. Exato, tem mais um ponto aí que além do contrato estar conciliado, eles precisam finalizar a sessão na sexta, não adianta... Exatamente, a gente falou com... com o Angar e falou com o Endband já, tá? Não sei se você viu a listagem ali, tá, Margulisa, mas eram mais de 20 sessões que não foram finalizadas. Eu vi, eu tava acompanhando o grupo. Eu vi o print do Excel lá que o Pedro compartilhou, era bastante coisa mesmo.
A gente teve que abrir chamado na CERC pra eles conseguirem reabrir lá, tá? Mas já tá alinhado, o Rafa ficou bem em cima lá do handbank pra resolver e também já puxou o pessoal da ANGAR Boa!
E aí sobre esse negócio de SEC, o que a gente já também tá vendo com o Andy Bank, porque também compromete bastante as movimentações pra gente ter que tirar contrato de lá. de manter também sempre atualizado, sempre conciliado os contratos, né? Ter muito problema com, principalmente, contratos renegociados lá, que eles não atualizam. Então, essa é uma das dores que a gente tem quando a gente vai fazer as movimentações, então...
A gente está puxando esse lado também, tá?
Maravilha!
Beleza. Validação de leitura de TED, isso é algo que está em desenvolvimento ainda do nosso lado. De qualquer maneira, isso aqui a gente só vai conseguir... Só vai ter impacto em créditos quando a gente tombar os fundos para o nosso novo sistema, tá? Porque isso é o que acontece no nosso novo sistema. E aí a gente chega então na parte de tombamento e desenvolvimento de rotas aí, do lado de vocês.
Tá, aí eu atualizo aqui, a gente começou a ter fóruns mais recorrentes e aí eu tinha até falado para a Erika, tem um monte de iniciativas que estão... que são mais ou menos parecidas e que a gente tem tocado e que a gente está tentando otimizar que as pessoas estão envolvidas em tudo o que acreditamos para fazer os desenvolvimentos, mas talvez a gente tenha que analisar um pouquinho melhor algumas mudanças de processo que a gente vai ter que ter, alguns aviões de tecnologia para conseguir.
preparar a conexão por API, 31 de agosto talvez nosso lado seja bastante desafiador, mas a gente vai correr, tá? Então, ficou do meu lado até uma atividade que eu já finalizei hoje. Depois eu vou compartilhar aqui todos os processos certinhos, desenhados, para que a gente consiga avançar nas próximas semanas.
A gente, como o Marguilito disse, está fazendo todo esse mapeamento para depois voltar com vocês com uma firmeza um pouco maior aqui do que realmente todo o processo do nosso lado que a gente vai ajustar. E aí até a agenda de quarta da semana que vem, a gente ia pedir pra gente desmarcar, porque eu acho que até quarta da semana que vem a gente ainda não vai ter todo esse ponto que a gente falou uma piada.
mas com certeza na semana seguinte, sim. E aí a gente aterriza um pouco melhor, revisita todo o cronograma aqui do nosso lado também, tá?
Eu tenho uma sugestão, não sei se vocês já estão envolvendo o Rafa em todo esse processo do Discover. mas eu acho que como ele tá mais no dia-a-dia do operacional e entra mais no detalhe eu acho que ele tem boas ideias ali para dar no de como deveria funcionar o GPI por exemplo
de renegue que ele comentou comigo, mesmo que a gente se entregue em API, vai continuar tendo os mesmos erros se não tiver pré-validação do contrato. Então, acho que essa visão dele é importante para poder desenhar o fluxo certinho. Ele está envolvido. É que quarta-feira só ele não conseguiu participar porque ele teve que resolver um outro problema, mas ele está envolvido sim.
E aí no começo da semana que vem a gente vai falar aqui internamente, o Rafa vai participar Mas a gente já tá com todos os mapeamentos aqui que a gente fez recentemente, tá? Maravilha, bom demais
Bom, o que eu ia perguntar é, cara, a gente fala de API, né, não é só ir lá e conectar pra receber o callback e mandar a informação, né, na verdade. O desafio está em consolidar as informações, armazená-las antes de ter a troca efetivamente por API E eu entendi que vocês estão terminando de validar, mas só um cheiro assim...
Existe alguma percepção negativa, algum risco muito grande que vocês foram aprofundando e enxergaram? Você diz em termos de escopo ou de data, né? Cara, desculpa, sinceramente eu tô menos preocupado se foge uma semana, duas semanas e mais porque a gente tá fazendo uma mudança tão estrutural, né, que eu tô olhando isso aqui pra anos na frente.
Eu acho que entra uma bandeira amarela se a gente entra em risco de data, mas me preocupa mais o escopo e capacidade de execução de fato, porque isso aqui é dependência de outras coisas, né?
Não, assim, eu não vejo que tem risco aqui, eu acho que o ponto é que talvez a gente tenha que alterar alguns dos processos, tem a frase analuga, vou falar mais uma vez aqui, a gente não quer mudar o problema de tecnologia. Então tem alguns ajustes que a gente vai ter que fazer aqui do nosso lado, algumas coisas que a gente já mapeou, já aprofundou, eu não compartilhei ainda.
com o pessoal aqui, com o pessoal de tecnologia, então com a Analu, com a Aurélio, com a Elisa, mas que já está levantado, está desenhado, alguns exemplos de algumas... de algumas mudanças de processo que a gente deveria fazer, uma que o Guy não falou, que é do cheque antes de envio de uma renegociação, que é uma das maiores dúvidas que a gente tem, mas também tem da cessão.
Algumas coisas que a gente vai ter que ajustar no processo do nosso lado antes de conectar, tá?
Mas por isso talvez demore mais do que a gente gostaria que demorasse, tá? Tá bom. Acho que o nosso objetivo no final é garantir que a gente vai amarrar bem todas as pontas, como a casa nos trouxe. E não só aqui, pô, legal, a gente plugou na plataforma nova, tá trocando por API, mas a gente tá com problemas muito semelhantes porque a gente não parou para entender o que tá por trás.
Perfeito, isso é a premissa. Tá bom, bora.
Tem outros dois pontos aqui, de novo, também ainda um going do nosso lado, o prazo parece confortável, mas também a gente só vai ver efeito a partir do momento que tiver que a gente tiver tombado os fundos para esse ambiente nosso, tá? Então, tanto o retorno em tela dos erros, quanto o controle de garantias.
E aí, no modo geral.
E aí, os pontos ainda não iniciados, tudo que diz respeito à IDT ainda... A gente tá focado ainda no tombamento das CCBs, tá? Então, esses dois ainda não foram iniciados junto com eles. O tombamento aqui do nosso lado pro Orchestrator, que é esse nosso sistema, ele ainda não foi feito, a gente depende aí do...
da questão das integrações via API. É... Eu acho que esse ponto aqui vai cair, né? A partir do momento que a gente consegue organizar... aí do lado de vocês né margulhos é eu não sei se a questão da o caso a gente tirar isso aqui daqui mas depois a gente pode discutir isso
Porque esse aqui está ligado com aquele ponto do que a gente deveria mandar. Exato. Para não mandar... Porque a gente tira uma foto no começo do dia, mas pode entrar uma renegociação, alguma coisa, acontecer um contrato ao longo do dia. Então, sei lá, você tem que criar um, tudo que você vai ceder tem que criar um bloqueio para não acontecer mais nada com o contrato, para depois que tiver cedido ele, ou se tivesse indo renegociar e acontecer alguma coisa, ter um bloqueio para a sessão.
perfeito eu acho que eu vou tirar ele daqui então tá porque ele tá em outro tópico e de processo não de tecnologia mas eu faço isso aqui na sequência Na renegociação aqui, esse último, a gente já tem um desenho, pelo menos do lado de processo do que a gente... O que você disse? É, esse último tópico.
Posso colocar então que está em andamento? Pode, pode colocar que está em andamento. E aí, o que eu ainda não olhei é se criar controle de venda de ativo. vai ser negociação. Esse eu tenho que falar, eu tenho que falar com o Rafa ainda. Ok. E por último, esse aqui que eu não comentei, eu acho que o Dash, ele é o meio do caminho pra isso aqui, tá?
Eu acho que a gente compartilhou com o Rafa, em algum momento a gente deve ter isso integrado no nosso sistema, mas ainda não iniciou, isso aqui provavelmente escorrega, tá? Falando em prazo.
Essa é a visão geral, tá, do momento que estamos aí, versus todos. Ô, Dani, esse tópico aí, rapidão, esse tópico aí o que ele faz é, ele pega as informações que o Dash disponibiliza... né, e passa a disponibilizá-las também no BEC, é isso? Pra acreditas ter acesso na hora que tá mandando as informações.
Eu não sei efetivamente como a gente pode executar isso, mas esses dados estão sendo organizados, se eu não me engano, no MetaBase, né, Gainon? Não, eu acho que esse ponto aí, Neto e Gainon, é exatamente isso que você falou, Neto. Quando acreditas em enviar uma renegue ou uma venda de arquivo, eles também receberam o retorno da search, se deu erro ou se não deu, entendeu? Porque só a gente hoje que recebe.
E o Dash vai ser algo visual, que acredito que você vai poder visualizar, mas a ideia dessa técnica é que eles recebam isso via TI. É por isso que o desenvolvimento é técnica. Mas isso deveria passar pelo Hub, né? Sim, sim. Bate no Hub e o Hub manda pra eles. É por isso que o Dash é meio do caminho ainda. Isso tá manual, né?
Beleza. Mano, isso é importante algum momento chegar, assim, a gente ter esse retorno dessa forma.
deixa eu só uma pergunta é para sentir onde a gente está agora e eu devia ter feito esse bate-papo interno antes mas não não não tive tempo então aproveitar que cai que tá aqui você também margulhos Mas para como que está... A gente já consegue, com essas entregas ali que o Daniel já apontou, vários temas internos de canastra, mas, enfim, já teve algumas coisas que foram construídas e processos mexidos.
Vocês já estão sentindo alguma melhora sensível nos processos que tinham mais dor? E aí pergunto tanto para você, do lado ali do Rafa Macedo, nas sessões, nos... Enfim, nos ativos, quanto do lado do Kaique, nas dores de contábil. Sim, não só com isso aí, com o que está sendo feito, mas também com a chegada do Pedro ali, que está ajudando o Gainô.
Legal. Tem tido muito mais velocidade para a gente resolver os problemas, acho que as comunicações elas estão acontecendo de uma forma melhor, né, acho que a gente tem, o Isaac tem... Tem rolado bastante mais do que rolava antes, né, Gainon? Não sei se você tem essa impressão ali, mas o dia a dia tá fluindo já melhor, isso é. Então a gente tem algumas dores que estavam meio paradas ali e a gente conseguiu voltar pra frente.
Muito bom. Caí, que tá com a gente aqui... Ah, desculpa, comenta aqui, por favor. Eu só ia comentar que eu vejo muito o reflexo da evolução nos calls semanais que eu tenho com os N times de vocês aí, Thayer. Você vê que o volume de temas P&N estimulou muito e o estresse também, né? Então, vê que a melhora dos processos está impactando no dia-a-dia aqui, tá?
Acho que um jeito de ver também é o Whatsapp lá, que ele procura o Whatsapp. Verdade, concordo. No news is good news para esse grupo. É só quando tem coisas só do dia a dia passando ali, tá tranquilo, tá tudo bem.
Do meu lado aqui, alguns temas foram implantados recentemente, mas em relação às trocas que a gente tem, falando do fechamento mensal... Elas estão mais fluidas, com a contabilidade já era, agora a gente está também um pouco mais próximo ao Tiago Mas a gente ainda não conseguiu ver...
tanta diferença em relação ao fechamento, o que eu quero dizer é esse mês, e aí imagino pela troca de sistema, tá? E já era algo que a gente tinha... Alinhado que o principal efeito a gente veria no mês que vem, não esse mês, porque foi durante o fechamento Só que a gente ainda vê, enfim, reclassificações a serem feitas pós fechamento pelo time da contabilidade
Tem também um ponto que você trouxe, Daniel, de revisão do fluxo de contingências. A gente também teve erros nesse fechamento. Então, aí mais uma vez, eu não quero estar sendo repetitivo aqui, se vocês me falarem. Pô, no próximo fechamento me cobrem isso e eu paro por aqui, tá?
O que são os erros de contingência? Desculpa, Kaique. Mensalmente o time de legal manda bases para vocês fazerem a provisão dos processos judiciais. E aí tiveram alguns, acho que foram dois fundos que estavam errados. Eu lembro que a gente falou disso mesmo na outra semana. A gente estava com essa entrega para hoje, tá?
Foram temas que a gente discutiu com os times quarta-feira tanto com o time do Everton quanto da Júlia que é de Liga, acho que você não conhece, até pra gente tornar isso um pouco mais, tentar deixar um pouco mais fluido. A gente redesenhou, não tenho a resposta se isso dará certo, a gente vai ter que testar e a gente vai precisar dessa troca e feedback junto com vocês, tá?
Espero que isso, para o próximo, sim, esteja mais redondo, Kaique. Tá bom. Kaique, só complementando aqui, uma evolução que eu vi principalmente atendendo o seu time de contabilidade. É que mesmo que tenha os erros de fechamento ainda, a gente ataca eles muito mais tempestivamente. Então, em vez de ficar o mês inteiro atacando e resolvendo os problemas...
de balancete, etc, eu não sei, acho que vocês devolvem ali em torno do sétimo dia útil. Cara, no décimo, décimo segundo dia útil a gente ia resolver os problemas. Tanto que esse último call que a gente teve com a Isabela, João Lova, cara, durou 5 minutos.
Tinha algumas dúvidas ali só, mas de tudo que estava pendente a gente já tinha matado já para o fechamento de junho, então. Fechou. Acho que esse é o caminho, de fato. Aqui a gente tem um prazo bem ousado, então a gente precisa, eu entendo também que é de forma cíclica, tá, então a gente vai se falando. Eu não sei...
Aí, eu tenho até um polêmico com a Larissa hoje, o ponto relacionado à editoria, eu não vejo avanço porque a gente não teve ainda editorias novas, tá? Então, se vocês também quiserem algum tipo de ajuda, é da gente conversar com o auditor pra ver se todos os checklists que vocês fizeram, pra atendê-los, tá completo Não sei qual foi a organização que vocês fizeram, mas se vocês quiserem compartilhar com a gente também pra ajudar a ter uma disposição
E em relação aos pontos que estavam pendentes, eu também não sei ainda quais foram, mas aí eu aviso vocês quando eu bater com a Larissa.
Beleza!
Acabei de receber uma resposta da Larissa aqui, pessoal, sobre o extrato de custódia, ela falou que o Tiago ia escalar com o neto, o Tiago me ajuda a escalar mais ou menos.
O Neto voltou de férias agora, eu vou pedir ajuda pra ele e isso com a gente, tá? Beleza? Tá. A minha chefe falou que eu não saio de férias se esses fundos são emitidos, olha só. Mas, boa, a gente vai se falando.
Beleza! Valeu pessoal! Valeu! Até! Tchau! Tchau!
