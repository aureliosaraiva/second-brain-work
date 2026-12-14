---
title: Update programa arquitectura Seguros
date: 2026-11-10
datetime_madrid: "2026-11-10 15:04"
datetime_brt: "2026-11-10 11:04"
source: notion-meeting-notes
notion_page_id: 414ed3be185b80eba040e24860301850
notion_url: "https://app.notion.com/p/414ed3be185b80eba040e24860301850"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 11198
raw: _raw/reunioes/2026-11-10_update-programa-arquitectura-seguros/notion-60301850.md
raw_id: reu-2026-11-10-update-programa-arquitectura-seguros
---

# Update programa arquitectura Seguros

## Resumo

### Tarefas

- [ ] Compartilhar backlog revisado e timeline completo — incluindo vistoria, Zendesk (plataforma de pós-venda/CX), fluxos de pós-venda e todos os temas após a venda bruta
- [ ] Criar roadmap completo com visão end-to-end (incluindo vistoria e itens pós-venda), com meta de atingir taxa de conversão necessária para migração
- [ ] Coletar resultados da régua de cadência (subida na última sexta-feira) e avaliar impacto no atendimento
- [ ] Realizar teste de comunicação idêntica ao legado na Nova Arquitetura para aumentar engajamento de leads
- [ ] Desenvolver filtro de elegibilidade (leads não elegíveis) na Nova Arquitetura — atualmente ausente, penalizando a conversão
- [ ] Investigar divergência de oferta/preço nas seguradoras Porto Seguro (Toc Marini), Azul e Suhai (Iuzi) na nova arquitetura — possível erro de cálculo ou parâmetro diferente
- [ ] Planejar treinamento dos consultores para a nova plataforma (ex: como fazer desconto comercial no novo fluxo)
- [ ] Marcar reunião de \~30 min na próxima semana para revisar o roadmap completo
- [ ] Trazer ao menos dois consultores para a nova arquitetura (atualmente só um) para melhorar comparabilidade

### Progresso

<b>Seguros — Nova Arquitetura vs. Legado</b>

- Meta de conversão correta para comparação com a nova arquitetura é <b>5,35%</b> (excluindo o perfil "diretogênio" — leads que ligam diretamente, exclusivos do legado com 60% de conversão); a nova arquitetura está em <b>\~3%</b>
- A nova arquitetura não possui número de telefone próprio nem criação de leads manuais — capacidade ainda a ser desenvolvida
- Conversão semanal: gap de 4,5% eliminado em setembro; queda recente no legado por problema de agentes de atendimento (não impactou a nova arquitetura)
- Taxa de atendimento: legado 23% vs. nova arquitetura 15% — gap principal é de regras de comunicação/cadência, não capacidade dos consultores
- Conversão comercial: legado 18% vs. nova arquitetura 12% — features de edição de perfil e oferta em andamento para melhorar esse número
- Recálculo de cotação: subiu de 10% para 22% na nova arquitetura (meta é chegar nos 60% do legado); desconto comercial ainda não disponível na nova arquitetura
- Emissão: apenas \~50% dos contratos vendidos são emitidos na nova arquitetura; vistoria é o principal ponto de desistência — processo de pós-venda sendo desenhado para suprir
- <b>Entregas recentes:</b> cartelização, 3 de 4 fluxos de edição de perfil, router de atendimento WhatsApp, regras de cartelização e discador (em operação)
- <b>Em andamento:</b> último fluxo de edição de perfil, URA telefone, inclusão de agentes de atendimento no WhatsApp para seguro novo, correção de pauta
- Próxima entrega prioritária: disponibilizar plano cadastrado manualmente (fora do portal) na jornada online do cliente — desbloqueará desconto comercial e outras edições; prazo estimado: <b>11 de dezembro</b>
- Fluxo de renovação e fluxo de cancelamento estão sendo construídos em paralelo (escopo separado)

<b>Home Equity — Estratégia de Migração</b>

- Esteira atual: Camunda (84 tarefas de usuário) + PipeFy (50-60 colunas) + processos manuais; experiência do cliente vai até coleta de documentos
- Abordagem de migração escolhida: <b>meio-termo entre Big Bang e incremental por etapa</b>
  - <b>Release 1:</b> análise de crédito e oferta na nova arquitetura; cliente devolvido ao legado após essa etapa (sem B2B e top-up inicialmente); controle de tráfego gradual tipo A/B
  - <b>Release 2:</b> desenvolvimento contínuo da análise de crédito até emissão de contrato/assinatura — sem retornos incrementais ao legado; risco de Big Bang mitigado com testes backstage com dados reais
- Minutador (sistema de confecção de contrato, desktop em ElectronJS) sendo portado pelo time de KTLO para novo componente — será adaptado para usar APIs novas na Release 2
- Assinatura de contrato (via Oxxo, certificados digitais, sem ClickSign): complexidade alta, não será abordada agora; discovery necessário
- Etapa jurídica identificada como a mais complexa — alinhamento para antecipar discovery mesmo sem iniciar desenvolvimento
- Pagamento em Home Equity depende de alienação de garantia em cartório — métrica com maturação de 15-20 dias; "pagamento em protocolo" (antecipado, 75% do valor) ocorre em \~50% dos casos
- Time atual: Renato Filipelli (staff, 90% HE), Marcos Marçon e Leonardo Willers (devs); Luana Nascimento prevista para entrar em breve

### Bloqueios

- Filtro de elegibilidade ausente na nova arquitetura: leads não elegíveis entram e pioram conversão e atendimento — desenvolvimento pendente
- Desconto comercial não disponível na nova arquitetura; consultores ainda fazem desconto diretamente no site da seguradora e cadastram manualmente, sem visibilidade para o cliente
- Dados de emissão (outubro inteiro) não são comparáveis com o legado por diferença de maturação de safra — comparação direta gera leitura errada
- Vistoria e processos pós-venda (incluindo Zendesk) não estão no roadmap atual, sem visibilidade de backlog e prazos
- Apenas um consultor operando na nova arquitetura — impossibilita comparação confiável de performance
- Treinamento de consultores para o novo portal não está planejado — risco direto para conversão
- Renato Filipelli alocado 50% em Contracts — pode precisar de rebalanceamento conforme fase de documentos se aproxima

## Transcrição

um pouquinho sobre o direcional que a gente está acompanhando aqui de meta, então a gente tirou um dos perfis aqui dentro da nova arquitetura para alinhamento, porque ele não acontece na nova arquitetura, ele acontece no legado, então só para a gente alinhar aqui esse ponto em relação à conversão, a gente vai trazer um pouquinho também da visão de como está a conversão.

por conta das entregas que a gente está fazendo, para a gente ver a evolução.

Um pouquinho dos gaps que a gente está avaliando em relação ao legado.

E o Roadmap que a gente tem aqui em relação aos próximos empregos, tá? Aí, falando um pouquinho aqui sobre esse perfil, é o que a gente chama de diretogênio hoje, né? Então, dentro do Legado, a gente tem um perfil que é um lead que liga para o nosso número de telefone, ele tem uma taxa de conversão de 60%, tá?

É um cliente que já é decidido, ele já sabe o que ele quer, então ele acaba puxando aqui a nossa conversão pra cima. Na esteira antiga, né? Isso, na esteira antiga. E aí dentro da nova arquitetura a gente não tem esse perfil de líder, porque a gente não tem, por exemplo, o número da nova arquitetura.

ali, o que a gente tá fazendo de venda comparado com o legado, a gente tira esse perfil. Então, quando a gente tira esse perfil, a gente tem uma conversão de 5.35. Então, quando a gente vai olhar aqui pra o que a gente tá fazendo na nova arquitetura, que é 3, a gente tá comparando com esses 5.35.

Porque a gente nunca vai conseguir chegar nesses 7.8, tá? Mas aí estamos falando de leads criados manualmente pelo consultor, não? Isso. Esses 7.8 são leads criados manualmente, que vem do telefone, vem de indicação, né? Mas essa capacidade temos que desenvolver também?

Sim, a gente vai ter isso. É que são 2,5%, né? É redundante. demonstrando a meta como 7,84, só que na verdade a gente deveria estar olhando para o 5,34. Mas por que não melhoramos já o número? É porque hoje a conversão na nova arquitetura está mais baixa, então se a gente migra esse perfil a gente pode ter perdas e também essa questão que você comentou do criar o relógio manual.

Hoje a gente, na nova arquitetura, ainda não tem a criação de lides manuais. Ah, ok. Então, ainda não temos.

Hoje ele teria que criar no próprio leadform. Sim. Só que aí como a gente tá controlando o tráfego, ele só tem um... Ele não consegue criar todo o leadform. Porque ele vai mandar leitor.

e a gente faz o que a Michelle comentou, de mandar esse número para a nova arquitetura. Aí nem precisaria criar um novo número, já utilizaria o mesmo número.

um pouquinho desse conceito. Aí, olhando aqui um pouquinho sobre a conversão semanal que a gente tinha, então, o que a gente estava fazendo ali em setembro, a gente conseguiu eliminar um gap de 4,5%

acabou afetando porque ele não chegava dentro da esteira, não chegava para o consultor, então isso acabou derrubando aqui a produção, então é por isso que a gente vê essa queda aqui. E a gente também teve um problema aqui, se você olha esse 5,35, é aquela meta que a gente estava falando no slide anterior.

Mas aí se você vê aqui na última semana... legado, a gente também teve maquete, que foi um outro ponto que a gente teve ali em relação aos agentes de A, que também não estavam transbordando para a operação e aí acabou influenciando. Isso não influenciou a criatura nova, influenciou só a maquete.

Então por isso que a gente olha que o nosso menor é 535. e a ideia é ele voltar a normalizar ali pro tempo, tá? Aí, olhando aqui pro mês fechado de outubro, olhando pro funil, né, então a gente ainda tem aqui esse ponto de atendimento. Então, no legado, a gente faz ali 23% dos lides que são atendidos por algum consultor versus 15% na Nova Arquitetura. Aqui, de atendimento, a gente subiu na sexta-feira passada uma régua de cadência. Então, a ideia é que a gente colete essa semana resultados para entender se a gente teve algum resultado de aumento.

E a gente também está alinhando um teste em relação à comunicação que a gente dispara. Então, a gente tinha feito modificações nessa comunicação dentro da Nova Arquitetura. a ideia é a gente testar com a comunicação idêntica ao que a gente faz no legado pra entender se mais leaders vão interagir com essa comunicação e a gente também aumentar esse percentual. Então esse é um dos pontos que a gente vai testar e avaliar e acompanhar durante a semana.

para a gente diminuir aqui esse gap. Mas o que você fala é que é um tema das regras de comunicação, não é um tema da capacidade de atendimento do consultor. Esse atendimento aqui é basicamente de todos os leads que eu criei, quantos foram para um atendimento.

com o consultor. Então isso depende das regras que eu mando, então se eu não tô mandando comunicação suficiente, eu não tô engajando esse cliente, ele acaba nem chegando com o consultor, que é o nosso principal fator aqui de conversão dentro do meio. Mas não tem nada a ver com a capacidade de atendimento dos consultores? Não.

Aqui falando um pouco sobre a conversão comercial, aqui a gente tem esse número de conversão comercial é dos leads que o consultor comercial atende e quantos eles estão vendendo. de 1 polegada, eles fazem 18% e aqui na nova arquitetura a gente está em 12%. Aí aqui tem o ponto das features, então a gente está entregando ali as features de edição, de perfil, de oferta, e a ideia aqui também é que esse número aumente, então a gente entregou, a gente faziou a...

Esse aqui comentou um pouquinho sobre o perfil dos usuários que chegam na nova arquitetura. Então, o time comercial a gente trouxe também que a gente tem bastante leads de carro, de aplicativo. entrando dentro da nova arquitetura que acaba é um pouco pior de conversão e dentro da do legado a gente acaba filtrando esses níveis, então o comercial tá sentindo muito esse fold e um dos fatores aqui que eles trouxeram pra gente é sobre esse perfil que tá influenciando nessa conversão também.

com o legado, ele tem uma taxa de atendimento maior, só que ele tem uma conversão...

de como as curadoras querem, então eles convertem em termos. E aí no legado a gente tem o tributo dos elegíveis, que a gente chama que é uma negra de parâmetro. Então lá a gente tira esses lives. Eu não faço um atendimento proativo pra eles. Se ele ligar pra cá, interagir com o e-mail, no...

O botão lá de Whatsapp, ele entra e a gente atende, só que eu não faço comunicação proativa com ele. Mas na legado ele tá, esse público? Não, não tá. Não tá também? Não tá, só que na nova arquitetura não tá. A gente quer desenvolver o filtro. Pra entrar em seus filmes na arquitetura não.

Então a arquitetura tá carregando um peso, a nova que no outro não tem. Exato.

Você penaliza a taxa de atendimento ou você aumenta a conversão quando você desenvolver o filtro? Exato, só que aqui ele está menor nos dois, né? Então, se eu fazer esse filtro, provavelmente vai diminuir mais. mas a conversão vai subir a visão ponta-a-ponta que daí a gente vai virar porque a gente tem que entender qual a

Devemos colocar o filtro, isso vai impactar no porcentagem de atendimento e depois temos que trabalhar em subir o porcentagem de atendimento. É que eu entendi que colocar o filtro tem um efeito líquido positivo na conversão no final, que é o que a gente quer, certo?

Sim, só que o ponto é, ainda temos que...

Então, se eu pegar o filtro, ele vai diminuir mais. Devia ser maior de 23.5 antes do filtro. Mas, desculpa, só para insistir um pouco nesse ponto. É que o que você falou agora, me parece que a gente está querendo otimizar também esse aprendimento, na verdade.

a conversão, certo? Porque está tudo bem se você colocar o filtro e cair o atendimento para essa conversão aumentar. Sim, mas é que a questão é, hoje o legado está maior com o filtro do que o menor. Mas pode ser por outros problemas também, certo? Sim, esse que é o ponto, porque eu vou ajustar a conversão...

mas eu ainda vou ter um problema. Isso, o problema de atendimento vai ser por outras questões. Mas ele vai ficar mais claro, né? O tema é que o rabo de atendimento vai aumentar. Exato. Vamos ter que trabalhar mais no rabo de atendimento. Exato, é isso.

Mas antes a gente tinha um problema que a gente não enxergava. Agora, fazendo isso, a gente vai ter clareza sobre o que a gente precisa fazer pro atendimento.

todos esses pontos que acabam influenciando a conversão, e é que a gente também tem um ponto de atenção em relação à emissão, né? Então, do que a gente converte ali no bem da adulta, só 50%, né, mais ou menos, em relação à... a gente emite, né, em relação à nova arquitetura. Aí aqui tem muito também peso em relação à vistoria, vistoria que a gente está realizando ali dentro da nova arquitetura que não existe, não é verdade, existe. Então a gente está... é um dos principais pontos que a gente tem de desistência hoje.

É falta de feature. É, falta de feature. Mas aí aqui a gente está desenhando um processo pra ser feito ali pelo... pelo time de pós-vendas para poder sanar esse povo. Estes dados são de todo mês de outubro, porque talvez seria melhor olhar a última semana ou os últimos dois dias, porque senão aqui temos dados de temas que já resolvimos, está um pouco mislead.

Porque agora não é 3.07, é 3.51, na verdade.

Porque eu preciso pegar a emissão da seguradora e colocar no nosso sistema. E isso às vezes tem um delay de algumas dias. Então, esses números não são comparáveis. com a mesma maduração. A mesma safra, não. Ele não é visão safra, é visão posição. Então, eu não colocaria os números. Não, das duas, a comparação aqui, ok. Só que ele ainda vai... Esse número vai mudar ainda.

a comparação certa. Ou fazemos a comparação das safras, ou melhor, não fazemos a comparação. Porque se não, o mensalhe é errado. O gap não é de 1.5% do sac, porque 4.5% já é com maturidade. em 1.52 ainda precisa amadurar. Não, os dois amaduram. Ah, os dois estão amadurados. Por exemplo, se eu faço essa visão disso para cá, ele vai amaturar ainda porque tem muita coisa que vai entrar de emissões aqui. Mas o 4% também? Sim, o 4% também. Só que o que pode influenciar?

Uma visão de safras. Se as minhas safras recentes estão melhores que as das... A visão do mês vai influenciar, isso também tem efeito, porque a safra do legado não tem melhorias.

Eu acho que sempre vale também reforçar que daí pra diante é muito mais dependente da nossa interação com os sistemas das seguradoras do que com o que a gente está construindo aqui agora, né? Porque a gente vai até a venda bruta. A vistoria, tudo isso é acompanhado em outros lugares. Mas tá mapeado tudo isso? Porque a gente tem falado um pouco sobre isso, né? Isso, sim. A gente, pelo menos nos GTs, a gente fala pouco sobre essa parte da vistoria.

Eu acho que deveríamos meter aqui dentro do programa, manter avisado o trabalho que temos pendente. Se não estamos focando em resolver o problema, mais. temos outra parte do problema, que não temos visibilidade. Isso aí é um dado que vem na Apolice, a Apolice tem esse dado e quando é um perfil de lead que tá votando com a gente e ele já tem uma Apolice com outra corretora, a gente precisa desse dado pra poder vender o seguro pra ele. Então, se ele não passa essa informação pra gente, que a gente só pega depois da votação, aí fica pendente e a gente não consegue transmitir e aí vira uma desistência.

É porque isso no autosserviço ainda não tem alguns campos de informações que eu preciso pra transmitir. E aí os clientes não preenchem. Eu preciso ir atrás deles, pedir a solicitação, se eles não entendem, ele virou uma venda bruta, só que ele não vai pedir, então potencializa a minha desistência. Então, a minha sugerência é, vamos continuar com a apresentação, mas depois da reunião assíncrona, seria interessante ver qual é o backlog desses outros temas que estão depois desse processo, para ter avisado eventualmente.

Vocês comentaram agora dois, mas para a gente temos mais, o backlog, o timeline de ser usado esse backlog, etc. Isso foi uma discussão que a gente teve grande lá no começo, se a gente iria até a venda bruta ou se a gente avançaria end-to-end na nova arquitetura.

É, não me lembro agora exatamente como é... Precisa recuperar aqui... Entendeu, sim. Sim. Não, não pode. Sim, eu entendi. Então, podemos fazer com a nova arquitetura, como se chama, mas temos que atingir em 2M, se não, não... Sim, é mais um ponto de pós-morte, porque, na verdade, a gente conhece que todo negócio, a conversão é fim a fim, isso é básico, a gente não viu isso, mas é uma questão de pós-morte, então tudo certo, vamos trabalhar.

Desculpa, Natriz. Você tem até... Porque a gente desenhou os waterfalls exaustivos desse pra esse, pelo que eu me lembro. Eu não vi um waterfall desse pra esse. Eu acho que não é nem do que o Ricardo falou. Vamos criar a lista certinho, desenhar esse waterfall e começar a trabalhar nisso também.

Mas assim, a visão era fazer um processo automatizado, ponta a ponta, no sentido de, acho que as discussões que tiveram era, a gente pega uma seguradora e eu vou fazer o processo de transmissão, pretensão e emissão, tudo... automatizado na nova, aí foi avaliado. Só que isso cortou em algum momento, a gente falou, não vou fazer isso. Não, não faz sentido, aí o que que a gente falou? Vamos conseguir com o tipo de tecnologia, vamos entender aqui com os outros tipos de processo o que que a gente consegue fazer, aí é isso que a gente está fazendo.

Só que isso não está aqui no roadmap, acho que o ponto é tentar... Mas você está gerenciando isso? Sim, sim, sim. Tem uma questão também da Zorro Desk, que é uma plataforma nova, que a gente não tem, que também teria que estar aqui essa visão, porque os times de pós-venda e CX vão atuar via essa plataforma, e isso também não está aqui, eu acho que vocês entendem.

Então, vamos continuar com este escopo, mas compartilhe assim. revisado o backlog, o timeline, de tudo.

A gente elencou várias hipóteses aqui pra entender um pouco desse gap que a gente tá ali em relação àquela linha de conversão bruta. A gente avaliou o perfil de cliente, a quantidade de ofertas que a gente tá fazendo numa... estrutura em outra, os preços da maior oferta que a gente está apresentando, então a gente elencou várias hipóteses e essas que eu comentei estão iguais nas duas esteiras, então não estão fazendo diferença. Uma das coisas que a gente viu aqui que está acontecendo é que dentro da Toc Marini, da Azul e da Iuzi, que é o que mais vende ali no legado,

A gente ou tá deixando de ofertar um tipo de produto, ou ele tá ficando um pouco mais caro dentro da nova arquitetura. Então, um dos pontos que a gente tá avaliando aqui é por que isso tá acontecendo dentro da nova arquitetura, algum parâmetro que a gente colocou diferente, sendo que o perfil mesmo isso não deveria acontecer.

Então, o time tá avaliando pra entender se é algum erro de cálculo, algo que tá acontecendo aqui. E aí, se a gente achar ali a fonte dessa divergência, a ideia é que a gente tenha um ganho aqui naquele número de conversão de 100, pontos percentuais, então a gente passaria aqui pra 3.8 a 4, tá? Dentro desse... Agora isso parece um pré-desconto, né? A gente tá falando deles que saem do cálculo sem nenhum ponto. Exatamente.

O segundo ponto aqui é em relação às negociações, que eu comentei ali sobre a edição de perfil. Então, 60% das vendas hoje, no legado, passam por uma cotação refeita pelo consultor. Então, ele edita os dados do perfil, edita a oferta, então tem bastante influência.

Só que dentro da... A gente já viu os primeiros sinais de venda, que estão passando por recalque, onde a gente saiu de 10 para 22%, mas a gente ainda não viu esse impacto em conversão. Então também é que a ideia é a gente avaliar... nas próximas semanas se a gente vai ter, com as entregas que a gente está fazendo aqui de edição, se a gente vai ter algum impacto na conversão, porque é o que a gente estava esperando. Esse 22% é similar ao que temos na esteira antiga? Não, na esteira antiga a gente tem 60%.

60%.

Mas vem cá, não necessariamente passar por recálculo significa que vai fechar, ele pode fechar sem passar por um recálculo, entendeu? Sim, mas recálculo estamos falando de desconto. Não necessariamente, tem vários motivos, tem desconto, pode ser alguma alteração, sei lá, de endereço, precisa alterar...

alguma informação que ele passou errada, então pode ser por vários motivos. O 60% tem um porcentagem de desconto. Sim. Não sei quanto é. 15% mesmo. 15% dos 60? Esse 15% sim que deveríamos ter na nova, porque senão só tem um impacto na conversão, obviamente.

É 15 pontos porcentuais em 60? Não. 15% de todas as edições que eles fazem é por desconto. E esse 22% estaria incluindo um 15% de desconto, mais ou menos, ou não? A gente não tem desconto comercial ainda, né? A gente tá trabalhando naquela outra feature de... É de apresentar o... Esqueci o nome. Hoje, eles fazem algumas edições, por exemplo, assim, de desconto dentro do site da Seguradora. E depois eles trazem essa oferta que eles fizeram dentro da Seguradora pra dentro do nosso...

Hoje, esse plano que eles cadastram manual, o cliente não consegue ter essa visualização dentro do plano de serviço. Então, eu fiz esse plano na Segurador e cadastrei no nosso portal. Se eu tiver que vender para o cliente, ele não consegue ver isso no site, ele não consegue cadastrar o uso da data.

de pagamento no site, então fica tudo manual, ele fica mandando print...

Acho que foi um pouco do que eu mandei lá na DED, que isso entrou em prioridade em relação ao discurso comercial, porque o discurso comercial pode ser feito direto no Brasil.

necessariamente eu preciso ter essa integração, essa visão de disponibilizar o plano outros na visualização.

É, quem dá o desconto é o consultor.

finaliza, mas tem uma interação do consultor por trás. E é uma das coisas que nem toda seguradora oferece API pra gente fazer. Se é que a porta oferece, eu digo, quero saber se é.

É, para fazer essas ofereças.

E como eu comentei, a gente acabou de entregar na sexta-feira passada ali a parte das cadências, então a gente espera aqui que esse volume de atendimento... aumenta, aumente, e a gente também vai fazer ali os testes em relação à comunicação que a gente tá disparando, né? Então, usar ali a mesma comunicação que a gente faz no legado, né? Testar outras coisas.

para ver se a gente consegue aumentar esse percentual.

Falando aqui um pouquinho do que já foi, mas para as próximas a gente traz também essa visão do todo, não só focado no que a gente tem aqui em relação à conversão com o Bruta, mas a gente entregou ali a parte da cartelização, a parte de edição de perfil a gente entregou três cursos, então falta só o último.

A gente também subiu o router de atendimento ali no WhatsApp, as regras de cartelização. na última sexta-feira, e o discador Aorolos, que está com a operação. Em andamento, a gente está com o último fluxo de edição de perfil, a URA ali para o telefone, então a gente está desenvolvendo...

esse fluxo, a inclusão dos agentes de ar também no Whatsapp aqui para o time de seguro novo e aquela correção de pauta que eu comentei ali no começo, né? Desculpa, só uma dúvida. Por que a licença está definida ali, mas já está operando no discador? É que a gente vai ter que abrir para mais...

licenças, a gente ainda tá com as licenças só para as pessoas que estão na nova arquitetura, mas uma vez que a gente aumenta o share, a gente tem que negociar com as licenças. E comentamos também na prévia sobre a autoequidade, mudanças que estamos fazendo da experiência do consultor.

Temos algum tipo de treinamento previsto?

Queremos, por exemplo, desconto comercial, pode ser feito, mas de um jeito diferente. Isso tem que ser aprendido pelos consultores, não?

Vamos seguir planejando isso, porque isso vai afetar a conversão. Se o consultor, já temos toda a funcionalidade, mas se o consultor está vindo de uma plataforma... com esse perfeito ambiente de multa de ideias, que dá de repente uma nova, e que nem sequer sabe onde pode fazer o desconto, conversá-lo acai. O importante é planejar isso, e isso é como vamos a...

Acho que aqui a gente está bem parecido com AutoEquity, tem poucas pessoas usando o portal, as lideranças estão todas envolvidas, mas vale a gente, claro, expandir e fazer treinamento para isso.

O que está como o próximo passo, principalmente, que acaba influenciando o consultor é esse ponto que a gente comentou da oferta, aquele cadastro manual, aparecer na jornada online. Isso substituiu, entrou como prioridade em frente o que a gente tinha do desconto comercial, porque isso também é uma das coisas que afeta o desconto comercial.

Então, ele afeta o desconto comercial e todos os outros tipos de edição que eles precisam fazer fora do portal. Então, neste escopo, o planejamento seria que para 11 de dezembro temos feito todo o bagulho pendente para Tinguirá.

Não, não, aqui são só os próximos. Faltam algumas outras coisas aqui nas notas, mas a gente ainda tem o fluxo de renovação que está sendo construído. também, que é uma esfera separada de seguro novo. Tem uns cálculos ali que a Michelle comentou, né, de pós-vendas do CI, que a gente comentou que a gente também tem que fazer isso dentro do

serviço, a gente tem um fluxo de cancelamento também porque a gente precisa entender quais aportes foram canceladas pra quando eu iniciar meu processo de renovação. Então, se eu tirar esses casos da conta...

Aí há de renovação também, então aqui é que está um pouco mais separado do fluxo de renovação. Nós não temos aqui o rosmar de renovação? Não, nesse aqui não. Mas em tal, quando seria a expectativa de completar? Primeiro, tudo seguro novo. Isso seria final de dezembro ou de anel?

Eu acho que duas coisas, quando que a gente consegue igualar a conversão, aquele 5,35 e quando que a gente entrega tudo que está previsto para seguro novo, que a gente não necessariamente precisa entregar tudo para igualar o 5,35.

Quando que a gente enquadra o 535? Não, mas é que não é o 535, é o Entuen. Se não atingimos o Entuen, não vamos amigar. É verdade. Não estou tratando de pressionar nada, estou tratando de entender o trabalho que está pendente pela frente. Os custos de vistoria, a gente precisa colocar isso no roadmap para poder ter essas dadas. É importante isso, não é? Então, eu acho que a conclusão é, vamos criar esse roadmap, incluindo tudo, com a visão de, para fazer a migração, precisamos atingir a taxa de comissão em 2M.

a ter a visa, em janeiro, fevereiro, não sei quando seria, não estou pensando tanto na data, estou pensando ter a visa completa, de tudo o que precisamos ainda fazer. Eu acho que a gente está forçando a gente a ter visão global, porque tem alguns assuntos que estão sendo tratados em fóruns diferentes. Por isso, por isso. É bom concentrar toda uma mesma visão, porque vamos descobrir coisas que não estão bem coordenadas.

Por exemplo, os treinamentos ainda não tínhamos previstos.

de investimento de captação, consigo trazer um pouco mais e esse um pouco mais que eu trago, garante que eu vou, a minha meta de originação no mês, ela ainda se mantém. Pode ser essa a estratégia. Não, excelente. Aqui, esses dois pontos de cálculo de atendimento. Porque isso é como 0,8 mais 0,8 é 1,6. Não é 3,1, é 3,5, na verdade. 3,5 mais 1,6. Praticamente, já estamos na conversa objetivo deste escopo.

Talvez Deus esperaria a fazer estes dois desenvolvimentos, já tínhamos, já se ha começado neste escopo, também podemos ir aumentando de 5 a 6, 7, ir vendo um pouco. mas logo temos que completar o resto. Porque hoje a gente só tem um consultor trabalhando na nova arquitetura e aí é um pouco ruim que a gente não tenha comparação. Vai trazer pelo menos dois...

E é até importante, a gente falou na outra ali, de começar a ter as pessoas que vão ser multiplicadores para os demais, que vão se juntar depois, umas pessoas só, né? e acho que a gente não acabou não incluindo nada ali mas a gente também tem a frente da renovação né andando lá com a migração

E depois a gente tem que ficar no final de dezembro para migrar todo o restante que... Enfim, todo o resto é para a gente poder desligar o banco de dados. Então... Mas tá dando bem. Sem impedimentos, a galera tá conseguindo simular bem a questão dos acessos. Eu acho que o pessoal ali dentro da DEA, junto com a gente, tem um contato muito próximo com eles, né?

não vai ser uma documentação que resolve, então precisa dar as mãos para conseguir desenrolar alguns problemas, então acho que esse tipo de interação mais próxima está funcionando bem. Claro, é muito cedo ainda, né? O que a gente tem percebido é que eles estão...

bem em alerta a qualquer tipo de coisa que pode atrasar, então talvez pela pressão que a gente deu deles em relação ao prazo, então qualquer dúvida, se não for tirada em uma hora, até uma hora ele já manda um slack pra mim e pedir uma ajuda. Amanhã a gente tá... eles tão bem... eles tão bem passando... cavucando motivo pra poder falar assim vamos atrasar um monte de mulheres. Então a gente tá bem esperto.

Não, um trabalho. Estava pensando que talvez podermos marcar uma reunião na próxima semana. Seria meia hora para revisar o ROCMA completo. E ao invés de compartilhar assim com o Bruno, pode ser útil. Marca você! Perfeito! Obrigado!

A gente tem vários modelos novos ali no teladropo.

Ah cara, na verdade eu tava no bedrock, mas assim, eu posso te passar uma lixa depois ali, tá? A gente tem o GLM 3.5, tá?

de repetir sol, tem feito um bom trabalho de refinamento e tem o deep-seek também.

mas eu te passo a lista o PNI também? não, é da ZEI ah, daquela ZEI eu vou te passar a lista ali e você faz o teste porque eu fiz os testes ali e tem uns modelos que fazem refinamentos melhores do que os outros

A gente vai pegar esse layout e ele vai customizar com as coisas dentro. Esse teste aqui que eu mostrei, ele é exatamente o layout.

A gente bate neles pra avisar, mas que a gente já definiu que vai ser um longo processo.

Se você quiser ver também, a gente tem a tabela de tempestade, esse que foi desde o final do aviso, eu fiz no começo aqui, pra desenhar e pra implementar.

E dá pra achar que não dá pra pensar.

um minutinho no banheiro

Ah, não vim com ele hoje não, preguiça.

ele é um pouco mais seco pra caminhar então ele é muito seco você consegue fazer tudo com ele ele parece uma... na lua eu até consigo assim aqui dentro é tranquilo e lá fora eu acho ele confortável até quando tem muita corrida no treino horrível eu não vou com ele eu coloco o outro porque não, se for muita corrida com ele você tem que ir mais devagar

Mas você tá fazendo ainda? Sim, ainda faço. Tirando os dias que eu não venho pra cá. Quase sempre. Aqui tem um curacete bem legal. Eu tava indo no Medoc aqui. Não, tem um na Berlín. É, não é tão... Outra Berlín? Ah, a Black Sheep tá lá ainda. Sim, tem a Black Sheep ali e não sei se ainda tem o Bronx, que era do lado da Acreditas antes. Ah, na Pracinha? Na Pracinha. Não sei. Ali eu vou achar outro. Faz tempo que eu não passo lá. O Madoc é bom. É, o Madoc aqui é sensacional. E aqui perto. É, é bonitinho.

Eu só acho ruim ir sozinho, andando até lá. Sim, eu tava indo, eu peguei um mês, né, que eu vim no Impaestum, eu peguei uns dias e fui todo dia lá, pra ver se toda vez que eu vim pro Impaestum eu ia lá treinar, né. Só que eu achei muito ruim a dinâmica de ter que ir até lá andando.

Não te dá muita segurança, aí pegar Uber o tempo inteiro não vale a pena. Então vamos lá, passando pela agenda, pensei em passar uma visão rápida de como é a esteira atualmente, acho que até pelo contexto de... racionais e desafios que a gente pensou aqui para a estratégia de migração. Passar qual foi a abordagem que a gente entendeu que era a mais interessante aqui para atacar essa migração em home apt e como estamos em estrutura de time nesse momento e uma visão de próximos passos.

Então, esteira atual, que é uma visão bem sintetizada, não representa paralelismos e outras atividades que acontecem na esteira, mas ela evidencia macroetapas e onde cada uma dessas coisas são orquestradas e onde a gente tem experiência do cliente e onde não temos, tá?

Então, o cliente ele entra no e-deforme, ele passa por uma pré-análise ali, APQ, depois ele passa por uma análise de crédito, segue para uma etapa onde a gente coleta alguns documentos da etapa de laudo. Na sequência, a gente tem análise de crédito e jurídico pós-laudo, que é com base no... A primeira análise de crédito é com base em dados que o cliente forneceu, sem validação. Nesse ponto, a gente já faz uma análise de crédito com o valor correto da garantia e com a renda validada.

Então, a gente já tem uma aprovação de crédito mais definitiva. Ela pode mudar ainda por desejo do cliente, mas ela tem de confirmação e segue na sequência, nessa etapa inicial tem o capunda, journey de orquestração, aqui não tem orquestração, a partir daqui a gente já tem orquestrado o capunda.

Passando desse ponto, a gente entra no PipeFy como orquestrador, então as atividades são colunas, um quadro cambando do PipeFy e a gente tem alguns sistemas de apoio, que aí no caso é o aumentador para emissão do contrato, mas em grande parte não tem muito sistema a esteira aqui é bastante manual, gerenciando o trabalho ou pelo próprio PipeFy, ou por algum Google Sheets, não tem um suporte sistêmico muito grande

E a experiência do cliente, ela vai até mais ou menos essa etapa de coleta de documentos no topo do funil. Então, daqui pra frente, tudo é muito gerenciado pelo consultor e as áreas internas de risco. Então, acho que é uma visão bastante simplificada aqui de como é a esteira hoje. E até isso mostra um certo histórico também, porque antes era tudo PipeFy. Isso, exato. O Camundo entrou para eliminar o PipeFy e foi até aqui. E agora a gente está começando uma nova tarefa para eliminar isso tudo.

A gente também tinha a preocupação de não criar mais uma tentativa de migração. Um proxério pela metade. Um proxério pela metade. Exato. E aí, trazendo em volume, tá? Aqui desde a forma muito resumida, mas a gente tem aproximadamente, só de tarefas de usuários no Camunda, aproximadamente umas oitenta e quatro tarefas acontecendo.

No Pacify não é uma correlação exata, tem colunas de espera, coluna de o que a gente um volume bastante grande aqui também, 50, 60 colunas do PipeFive. Apesar de estar representado em caixinhas, elas são um conjunto grande de atividades que acontecem ali.

Dado esse contexto rápido, vou para o ponto mais interessante de a gente prolongar a discussão que foi a abordagem que a gente encontrou para fazer a migração A esteira de home equity é bastante longa e a gente não tem um perfil simplificado da mesma forma que a gente tem um perfil muro em auto equity

Então, ter uma única entrega que compreendesse a esteira inteira, ela seria uma entrega longa. Seria alguns meses de desenvolvimento até a gente conseguir ter ponta a ponta um cliente nascendo na esteira nova e gerando o contrato, a assinatura, o onboard desse contrato em serviço.

Por outro lado, fazer uma entrega incremental, de grande etapa em etapa, foi os caminhos que a gente escolheu no passado e por aprendizados anteriores a gente entendeu tudo. toda a complexidade de sincronismo de formação, a gente também trava demais a criação da nova esteira associado a mecânicas da antiga, então...

Vamos dizer que, por exemplo, a APU entendeu que a etapa de jurídico no ponto onde ela está não é o ideal, e a gente tem dados que comprovem isso eventualmente. A gente precisaria fazer a nova exatamente dessa forma. Se a gente for migrando etapa em etapa, de certa forma a gente associa essas ineficiências que já são conhecidas na história antiga serem representadas na nova.

Então a gente tentou encontrar um meio do caminho aqui, entre essas duas formas. A ideia seria ter uma release inicial, em que a gente tem o início da criação do lead form, mantendo a estrutura como é hoje, dentro de Acquisition. A pré-qualificação ainda na estrutura legada.

mas a etapa de análise de crédito e oferta já serem na arquitetura nova. A partir desse ponto, na primeira entrega, a gente devolveria esse cliente para a arquitetura antiga. Por que disso? A PQ rodando aqui na estrutura antiga facilita a volta desse cliente na estrutura antiga, então simplifica fallback, simplifica essa retomada, e a gente não tem uma preocupação tão grande de atualização de dados. Então eu não tenho, até esse ponto, um sincronismo de dados necessário para acontecer, porque todo o dado que é utilizado aqui, ele vem do uniforme.

Eu não tive nenhuma atualização de documentação, informação e um número limitado de sistemas envolvidos. Basicamente, eu preciso devolver para a esteira antiga a informação do que eu calculei de oferta e o sinal de que o cliente gostou daquela oferta.

Isso é importante para a priorização das etapas seguintes na esteira antiga. Porém, a segunda release... Mas só... Papo, pode falar. Não. Você comentou aqui a análise de crédito, né? Tipo, a gente prejuzou isso aí porque hoje também é uma necessidade do time de home, né? Tipo, se a gente não prioriza aqui, eles vão desenvolver alguma coisa para lá.

Então, assim, a gente meio que juntou, né? Para poder entregar algum valor para a esteira atual e, ao mesmo tempo, que a gente está focado na esteira nova também, tá? Então, por causa dessa estratégia. tem entrega de valor, mas a gente tá mirando nessa. Então, nessa Release 1, a ideia seria migrar toda a operação a esse novo componente. Exato. Essa etapa envolve mais de um componente. Mas essa etapa, toda a operação vai acontecer já na nova arquitetura, ou não?

Não, não toda. Aqui tem uma questão do público elegível. A ideia seria abrir muito público grande. sim, mas excluindo B2B e excluindo top-up. O porquê disso, né? B2B a gente tem um overhead adicional de implementação, porque tem toda a relação com o parceiro, integração com o portal do parceiro, e a gente pode reduzir o escopo aqui, simplificando a primeira entrega, assim, esse pool.

Topap tem algo semelhante, então a gente também tem características muito próprias de Topap, a gente talvez queira lidar de uma forma mais detalhada do que pro First Law. E também temos estruturação, reestruturação, e toda uma relação que a gente também teve que entender com eles ali.

Então, os demais perfis, a ideia é poder abranger todos eles nessa etapa da esteira. Mas primeiro vamos ter, como sempre, que testar se temos impacto na conversa ou não, antes de extender a todo o público. Perfeito. Então, a gente está fazendo um controle.

de tráfego e um controle de público para a gente poder, gradativamente, liberando o público para essa solução, conforme a gente for e qualidade do tráfego. É quase um teste AB dessa etapa aqui, com relação à esteira antiga. A gente tem uma oportunidade muito grande porque essa fase aqui na esteira antiga é reconhecidamente ruim.

Então, deveríamos melhorar a conversão. Essa é a expectativa. Porque hoje tem uma dificuldade muito grande, na história antiga, do tempo. Tem uma série de processos legados, ineficientes, que acontecem entre a criação do lead e a gente conseguir disponibilizar uma oferta, que fazem com que o cliente, ele entra, ele vê um loading e, para a maior parte dos casos, ele vai levar uns 4 minutos para conseguir ter uma oferta.

Então, ele não espera nesse loading ali. Ele acaba desistindo da experiência e a gente reengaja ele de WhatsApp. voltar e escolher o que tem interesse de seguir. Esse processo de tirar o cliente da jornada, naturalmente, já parece uma hipótese muito forte de ser um motivador de perda de conversão. A ideia é que com a nova arquitetura, a gente elimine esses processos ineficientes, otimize, para que a gente chegue em algo mais próximo do que o cliente consiga esperar em tela.

Aqui já vi um disclaimer importante, até uma preocupação que a gente já está levantando. A gente está desenhando, obviamente, para ganhar velocidade nessa etapa. mas a gente não vai ficar pulindo ela exaustivamente. Então, no momento que a gente entregou, que ela está equivalente, provavelmente mais rápida, vamos dizer que a gente saiu de quatro minutos, está em um. Um minuto, talvez, ainda seja muito tempo para o cliente esperar em tela.

Mas a gente tem uma série de outras coisas para fazer. Então, muito provavelmente, uma evolução maior para reduzir mais 10, 15 segundos, não seria o foco principal nosso. Nesse momento, talvez, estaria aqui equivalente. Não no backlog do futuro, né? Mas estaria na frente, por exemplo, da Rebeca.

Então ela vai ter um time ali e ela pode otimizar isso com capacidade que ela tiver ali, tá? Ok, ok.

Tá, por isso, dois. Boa, aí release dois. Na release dois, a gente, como eu citei, a gente não vai ficar etapa a etapa voltando pra estrela antiga. Seria uma loucura e foi... muito da complexidade que a gente conseguiu fugir em seguros e em alto. Então a ideia é, de fato, ir ponto a ponto. Então a gente vai ter um período maior de desenvolvimento para conseguir ir da etapa de análise de crédito que já está implementada até a etapa de emissão de contrato, geração de contrato e assinatura.

maior de desenvolvimento sem entregas tão incrementais. Aqui a gente entende o risco de uma entrega um pouco mais Big Bang, mas o trade-off de tentar fazer incremental pareceu não ser um caminho viável, dado todo o histórico. Pensamos em várias abordagens para tentar mitigar o efeito de um Big Bang, então conforme a gente for evoluindo, a gente poderia tentar pegar dados reais e fazer um teste backstage para simular cenários variados, ver se a gente tem cobertura, isso pode mitigar uma série de coisas e trazer aprevisado, obviamente

sempre tem o risco de a gente descobrir algo diferente quando o cliente de fato tiver um contato real com a cesteira, mas foi uma forma que a gente pensou de mitigar um pouco o efeito de uma entrega mais prolongada de alguns meses. desenvolvendo. E aí um disclaimer importante, para a gente ter um componente em home que não existe hoje nas novas arquiteturas Acreditas, que é um sistema mais robusto para

confecção do contrato. A gente tem a plataforma de contratos, mas ela tem templates de contratos mais pré-determinados. Ela tem o formato pré-determinado de contrato, a gente manda as variáveis e ela modifica aquele... contrato geral. Em home, pela complexidade de cada cartório, tem uma característica muito própria, a área de formalização que é responsável pela emissão do contrato tem esse sistema que ela consegue ter uma...

emissão de contrato padrão, para os casos que isso funciona, mas ela tem uma liberdade de customização muito grande de todo o conteúdo que vai nesse contrato, que é o papel do minutador. E a gente pensou em não focar de forma muito... não reconstruir ele nessa primeira entrega, porque já seria uma...

um adicional maior. Então, já está sendo feito pelo time de KTLO, hoje esse é um sistema desktop feito em ElectronJS. O time de KTLO da BU hoje já está levando ele para o componente, e a gente faria, nessa primeira entrega, uma adaptação dele para não depender do legado, depender das APIs novas, mas ainda utilizando, no primeiro momento, esse componente, e ainda botando as outras áreas, a liberação, as áreas seguintes, na estrutura legada.

Então, no próximo passo, aí sim a gente vira avançar esses componentes, as etapas seguintes. Aqui é um recorte, já é um recorte grande, mas foi um formato que a gente encontrou de conseguir antecipar um pouco mais essa entrega de valor que já parece ser longa.

Complementando, então, é só a parte do complementador, né? Assim, toda a parte de assinatura de contrato, ela é mais complexa do que só a geração do contrato ali, né? A gente tem o fato de que a gente tem um outro bancarizador, que não é SCD, é Oxxo, né?

Oxxo. A gente tem um processo de assinatura diferente, não temos click sign nesse processo, temos emissão de certificados digitais para poder fazer a assinatura, né? Então, assim, é um cenário bem complexo e trocar, por exemplo, para BSP Contract, que é o nosso componente, envolveria que esse time que tem que fazer a implementação, ele tem que se envolver em um monte de coisas e ele não tem capacidade para atuar nesse ponto.

Por quê? Situações relacionadas a receber banho e tudo mais. Vamos deixar isso de lado um pouco, mas não significa que a gente não tenha que fazer o discovery para ir mapeando o cenário. Até a questão de trocar click sign, teria que conversar com a Oxy antes e tudo mais. É um processo complexo para a gente analisar ainda, então a gente resolveu não tocar nessa parte por enquanto.

Em todas estas etapas, onde pensamos que está a maior complexidade em termos de refluxos, corner cases, etc? A parte mais complexa da cesteira... provavelmente etapa de jurídico. Ela envolve uma gama muito grande de documentos e validações.

Tem uma orquestração de tarefas, um controle de checklist. Essa é a etapa jurídica, ela é bem complexa. Estou pensando no aprendizado que tivemos com auto-equity e seguros, etc. Que deixamos para o final do processo o mais complexo de atender por ter muita granularidade de corner cases. Então, trataria de ver que podemos concluir desse aprendizado. Que no extremo seria, que não tem sentido que eu vá falar, mas vamos começar por jurídico.

Porque se a maior complexidade de casos, corner cases, etc. está lá, vamos começar... mais complexo para ter mais tempo para depois ir resolvendo. Não tenho sentido começar por lá, mas pensemos um pouco desse ponto de vista para horribilizar. como podemos antecipar essa complexidade, porque não sei se essas 5 etapas do Release 2, se vamos trabalhar em paralelo, sequência, não sei como você está pensando isso, mas tenhamos em conta essa visão de complexidade.

Apesar de a gente não poder iniciar por ela, tem um trabalho importante que a gente pode fazer que é o trabalho de discovery. Levantar, mapear, entender o que hoje funciona bem e o que não funciona bem. Porque a gente vai ter um aprendizado importante também, né?

A gente não vai... ou vai estudar muito bem o caso, de ter mudanças muito disruptivas de várias coisas Mas tem coisas que são muito óbvias, que não faz sentido a gente replicar Em laudo tem um exemplo clássico, você tem 84 tarefas Hoje existe uma tarefa que a pessoa recebe o laudo da empresa terceira, que fez a listoria e ela completa uma tarefa, na sequência ela vai pegar esse mesmo cliente e analisar São duas tarefas separadas que a mesma pessoa faz uma na sequência da outra

É uma ineficiência de processo ali, que só gera complexidade, que a gente precisa reproduzir exatamente como está hoje. Tem a etapa de jurídico sendo em paralelo à... a etapa de laudo, atualmente, que a Beo já manifestou que não tem total certeza se foi positivo que você ganha em SLA da esteira, porém você perde o efeito do filtro que a própria esteira traz que você traz mais volume pra essa área que antes não existia então, aqui é uma etapa que a gente pode já antecipar, não só em desenvolvimento, mas em definição e discovery pra quando a gente chegar na etapa de implementação efetivamente

já está muito mais perto de como tem que ser exatamente essa implementação. Ok. Foquemos no processo de discovery, não? E aqui tem muitos desconhecidos e desconhecidos. Existe muita automação aqui, mas é feita por business process e a gente precisa...

o que eventualmente pode ser aproveitado. Esse é um pouco o aprendizado autoequídico, não é? É. Queremos fazer um bom discovery em profundidade da ideia. antes de entrar no desenvolvimento, senão vamos descobrir coisas no meio do caminho. E depois eu fiquei pensando sobre o tamanho do Release 2 e como podemos testar a longo do caminho.

e depois tentar ter produção contra novos problemas, atrasar, entrar aí em um processo... Então, pensemos como podemos fazer esses testes de cada etapa individualmente, da integração das etapas... Nós temos uma possibilidade também, é que como a esteira de home é muito longa, é um problema a gente devolver o cliente lá para o início de Apple Back. A gente vai ter essa capacidade se a gente já está implementando no início.

de poder descer. No caso de algum problema, ele pode voltar para a antiga. Para um N muito controlado, seria possível a gente combinar com a operação de... entreguei essa etapa e eu devolvo pra estereotipo e a gente manualmente leva ele ao ponto onde ele estava tipo, num número limitado a gente também consegue fazer este tipo de coisa então são várias formas pra gente testar um pouco

e minimizar o efeito do Big Bang. Uma que tem a ver com o tamanho do release, então vamos ver como podemos mitigar esse risco, como fazer esses testes com clientes reais, etc. e a outra com fazer o Discovery completo, e depois encontrar coisas prontas. Vamos dedicar mais tempo, se precisarmos agora, ao Discovery. Eu acho que é melhor ter um atraso agora, porque o Discovery fica um pouco mais longo do que tínhamos planejado, que ter o atraso depois, porque não fizemos o Discovery completo.

Então, vamos invertir tempo lá.

que a gente traz essa última visão também. A gente sempre acompanha desde o início a conversão final. Tá, mas aqui não é pós-venda não, tá? Aqui é, tipo, enquanto a gente não pagar o cliente, ainda é originação. Então, você pode originar. Eu acho que eu fiz a palavra errada, porque lá também não é um pós-venda.

Isso, lá eles usam a equatória errada também. Isso, é o pós-usador. É, eu entendi. É que aqui vai ter mais trabalho do time de contracts, por exemplo. de Home Equity, mas o time de Contracts ele já tá fazendo o discovery dessa parte, por exemplo. O único desafio que a gente tem nessa etapa final desse terremoto é que...

O pagamento em home equity depende da alienação da garantia e esse processo nos cartões de imóveis pode demorar, é uma métrica que a gente vai ter um atraso de maturação, mas é se acostumar com ela, porque se a gente ajusta o ponteiro a gente não vê esse reflexo cinco dias depois, pode levar quinze, vinte dias pra gente começar a ver reflexo.

Mas faz parte do... É importante acompanhar. Inclusive tem uma exceção interessante aí, que às vezes a gente desembolsa antes da... Exato. Que isso acontece em rua. Pagamento... A gente chama de pagamento em protocolo, que é esse pagamento que ocorre de forma antecipada no momento em que a gente abre o pedido de alienação da garantia.

Não é pra todo mundo. É, acho que é 50%, né? Bastante. Bastante, e a gente libera 75% do valor nessa etapa. Justamente por essa questão que demora, né? Tem alguns cartórios que vão ser super rápidos, mas alguns cartórios podem demorar, o cartório pode demorar e pendenciar, e aí você entra no trâmite todo.

Que é uma exceção importante, porque nos fluxos de AutoEquity ele é sequencial, né? A gente já aprovou tudo, já desembolsa, etc. Aqui a gente tem um desembolso antes do final, né? O cliente que não tem débito em AutoEquity É, na verdade a gente tem débito antes da alinhação também, a gente às vezes paga o contrato antes de alinhar a garantia, né, aí por exemplo a gente paga e depois fica um processo lá porque às vezes pode demorar, né.

Então, posso comentar? Então, aqui é uma foto macro, acho que o público geral aqui, tem quem tá aqui no geral, acho que tem o Eduardo Costa que tá se aproximando da gente, do time hoje a gente conta com o Renato Filipelli, que é o nosso staff, ele tem uma locação 50% aqui, 50% em contracts,

Pode dizer que antes era 50% em contracts, 50% em auto-equity. Isso, a gente trouxe pra cá, ele tem uma visão, ele já tem todo esse histórico clássico importante. Temos com o desenvolvedor o Marcos Marçon e o Leonardo Willers, e a gente já tá prevendo aqui a vinda da Luana...

nascimento, que atualmente ela está no catelior de alto fim, e ela também viria para compor esse time aqui. Só que tem que entregar algumas coisas, né? Uma dúvida. A gente tem expectativa de deixar o Renato 100% aqui, porque não parece que vai funcionar muito bem, né?

De ficar meio a meio numa iniciativa que é extremamente complexa, né? O problema é que a gente está tendo encontros, é uma parte... bastante estratégica agora também. Não, mas beleza, mas a gente pode planejar, por exemplo, beleza, qual que é o time de corte dele, assim, é essa entrega aqui, depois ele é 100%. É, isso eu já tenho um congresso com ele, agora a gente está numa fase super crítica em home app, planejamento, estrutura inicial, então a alocação dele está muito mais aqui do que lá, 90 a 10, mas a gente pode precisar balancear de forma diferente, principalmente porque está chegando...

uma questão toda de documentos, para contratos, que é super relevante e a presença dele também seria importante nessa tarefa. Aí a gente vai ter que encontrar o ponto de fita. Perfeito. Looks good. Obrigado. Vamos lá.

Vamos cortar uma... Vamos abrir uma champanhe?

Tá, mas aí a gente vai ter que fazer alguma coisa. Ah, a Stata não vai conseguir processar o seu Bitcoin.

Eu acho que a gente vai ter que lidar com a Mirian se ele está considerado fechado ou... Acho que ainda... Talvez, Igor... Eu não sei se alguém... Tirei que colocar de uma maneira mais resumida ali naquela conversa, porque tem o botão PDF, né? Eu não sei se alguém abriu e deu o botão PDF, eu acho que é mais assim, ó...

Eu acho que fica o PDF como detalhado e fala assim, ó, foi processado isso, falta isso, isso e isso Isso aqui precisa de etalação, isso aqui precisa de etalação, pra ficar, tipo, muito claro O negócio não está finalizado, esses contratos que estavam ok, não precisavam de um ajuste, isso aqui fechou. Agora esse aqui que precisa de uma convenção de tal lado, isso aqui está em atraso.

que daí deixa mais óbvio, assim, que o negócio...

E aí tu bota detalhes de todos os cenários que estão no PDF, mas eu acho que o texto vai ajudar a dar um movimento ali.

Tá. É tipo assim, vamos almoçar?

Você vai almoçar agora ou vai almoçar mais tarde? Vou almoçar agora e descer também. Vou comer alguma coisa no... Acho que barraquinha.

Aqui do lado? Não, é aqui. Deixa eu ver. Não sei. É... Ah, chupou de praia aqui. Tu vai agora? Vou, vou. Tá. Vai também? Vamos ser juntos? Vamos!

Preciso fechar algumas coisas aqui.

Sim, o Backstage tem essa informação. Ou ele é um front-end, ou ele é um website. Aí está na especificação do backstage, né?

É, que não for um front-end não, micro front-end né, ou ele é um website, geralmente são aplicações que são realmente front-end.

Eu vou dar uma investigada aqui, mas eu acho que ele já tá pegando isso nesse agente que roda toda segunda-feira.

Entendi. É porque às vezes também de uma tarefa vai sair vários problemas. Tá.

Fechou? Eu coloquei aqueles pontos lá, mas pra gente... Ah, tipo, como a gente vai fazer e aí eu acho que é onde a gente vai discutir, mas vê se tá fazendo sentido, porque eu acho que são aquelas coisas que a gente precisa bater, assim, pra...

E eu só queria saber o que eu faço das próximas, eu vi que tem um custom property, até tinha te mandado, tem um custom property. que liga ou desliga aqueles cheques. Isso. Eu vi que tu desligou, é isso? Isso, eu desliguei, é isso aí. Tá, então se tiver que ser outra pessoa, tem outros projetos de Libs. Não vai conseguir, só a Alnus pode mudar esse cheque. Ah, tá. Então tem que abrir, tem que...

Mas eu sou de Foundation ali. Ah. É? Não? Não, sim, mas sim, sim. Eu ia fazer isso. Eu até, quando eu vi o caso, eu olhei outros projetos e falei, não, vou fazer isso. Mas eu pensei, vou confirmar contigo, até tinha que te mandar uma mensagem. Isso. Agora eu vi que o que tu fez foi isso, então beleza, se aconteceu de novo, desliga aquela flag ali. Mas teoricamente a gente só tem 4 projetos técnicos, a gente tem um lá em...

Tem um lá em Finops, tem um lá em Rentals, HomeFin, tem o Microservice do KIT e aí tem esse do México. É, poucos também. Não vale a pena criar toda uma lógica pra... é só desligar aqui. É só isso daí, é um simples regime. Eu vi um projetinho que era de livre, que nessa época...

deixa eu ver como é que é os outros, né? Os caras criaram os cheques vazios só para existir. Tem um outro projeto que é o de Lipe também, só que a flag está ligada lá. E como é que esses caras estão passando? Eles criaram os cheques, mas o cheque não faz nada, só para existir o cheque. Ah é?

Eu vou dar um jeito de bloquear esse negócio aqui, olha aí. Sim, malandro. Já vou colocar lá no Evolucite para não aceitar. Muito esperto, cara. Tá, mas beleza, daquele caso, então, tá feito. Cara, o esperto do... Sim, eu vi o cheque aí, tá escrito lá. Esse cheque não faz nada, ele só serve pra passar no... E tá explícito aí. Se quiser eu te mando o link. Não, me manda aí. Vou ver depois uma fórmula de roll set.

Porque isso na verdade é uma repretação, é uma falha, né? Sim, pô, o cara não poderia criar um check fake, né? É, eu posso fazer isso com sem grépio, com qualquer outro. Se não, tu vai fazer com qualquer um, né? Pô, aí é saco, né? Tá, valeu, meu. Beleza.

Mas aí, tipo, a gente também demora pra ter qualquer coisa, é o nosso bilhete que fica maior. E aí, assim...

a partir desse processo.

Geralmente só passa a congelada, né? A gente quer achar as casas artesanais ali.

Não, ele ia acertar de débito só, entendeu? Não vai...

Bom, eu não ia colocar o Janderson ou a Logitech, mas a gente ia colocar visto que a chamada não está dando certo e aí a gente vai ter que ligar mais o dispositivo.

E se tem quantos que estão diferentes, que somente ele está dando comentação, e quais são as fases, a linha está limpa.

É, mas chegou, cara, você teve um pouco com o Edu também, porque o Edu acho que meio que sacou essa discussão pra gente se enfarar, tipo, encostando algumas pessoas pra ver se encontram, não sei.

para saber quem será o victim mais.

Eu acho que eu faria tipo uma coisa de produção, dentro de produção. Tab perfil.

Por isso que a gente precisaria pensar um pouco melhor nessa árvore, isso que hoje é muito fácil de ver.

Porque dentro disso eu ainda posso criar mais coisa.

Eu até ia fazer aqui, mas não sei como é. O que eu fiz? Vou criar as 4 pastas em todos e depois a gente vai...

Aí eu criei uma descrição também, pra galera não ficar maluca, pra gente colocar...

Simplificam muito as coisas. Talvez eu simplifiquei demais. Mas tipo... Tem coisa bem... Esses dois aqui estavam hippie, né? Então eu deixei assim mais ou menos só pra gente... Tipo nomear depois. Que é... Mas basicamente o que a gente tinha eram essas três coisas aqui, back office, auto-revisto e experience. Aí back office agora vai lá pra...

Porque aqui tem um monte de iniciativa, é tipo... Porque, cara, tem coisa de 2024 aqui.

E eu acho que ele vai ser um princípio bom.

E o que foi reendufado não necessariamente está em prática, mas tem coisa que já foi entregue com engenharia, e aqui seria só o exis da jornada sempre atualizada.

E o antigo a gente pode ter pasta por...

Olha, aqui o que eu peguei, o meio para dar uma organizada. Eu prefiro organizar essa pasta de antigo do que excluir. Vai que você precisa.

A organização assim nem é feia, mas é tipo... Ah, eu não aguento isso.

Porque hoje não estou a ver o fim, não estou a ver o fim. E ninguém conhece o fim.

Eu ainda coloquei uma... Ele fez tudo aqui. É meio ruim de... Fechar.

Nossa, vai ficar da hora demais, porque aí a gente consegue colocar até, tipo, do Zen Dojo, sabe? Você já viu do Zen Dojo? Já. Muito bonitinho, né?

É, tipo, isso aqui é muito feio, sabe? Não é feio, isso aqui é assim, né? Pelo menos eu dividi ele com as... Com a nossa divisão, né? Então eu tenho aqui o que é layout, o que é content...

Aí, hoje eu marquei... marquei não, né? Tem esse... a minha ideia era falar sobre o negócio do...

Então, a gente... o Waze sugeriu falar com o Alcova ali também, pra gente definir quem que cuida do quê, quem que desenha o quê, pra isso não ficar muito ruim. Só com a convidada de férias. Então hoje a ideia era mais... Falar...

Porque quando a gente fez numa aplicação nova, fez bonitinho ali, mas quando a gente fez dentro do Widget aí ficou um negócio chumbado. E aí depois eu fiz e aí você viu que ele... Eu falei, vamos conseguir essa lógica. Ele não desenha não, nem o header, nem a navegação.

Aí a gente precisava resolver isso, mas acho que é só esse ponto, assim, é só pra deixar todo mundo meio a par. O que que vai entrar? Vai entrar só o Luiz e a Mari.

Um que é criando um catálogo, um catálogo íntimo.

Porque tem dois testes, dois componentes lá que estão com acessibilidade pagando, não critiquem. Tá, beleza.

Aí eu vou te mandar um Mashem 80 com a Tarkiva E o outro... Eu não sei, eu vou ver ali agora

Eu acredito que a Zé me entende, o oponente, e o outro é essa correção do chefe.

Não vai dar pra usar o EIG pra levar uma camada de memória Por que? Porque ele não serve esse perfil Ele não consiste em se conectar os dois agentes no...

na mesma base de dazena mas ele foi feito pra isso? ele foi feito pra usar vários hardware? tipo, ele foi feito pra eu começar um negócio no cloud, depois exportar o deck depois exportar em code e usar o mesmo hardware mas aí a gente vai ter que modificar ele mas vai ter que modificar ele, porque ele é feito pra isso, beleza mas ele é focado em code agent

Eu vou precisar pesquisar mais ali. Talvez o zelador, não o zelador não, mas o XI, talvez ele tenha que bater alguma decódice para consertar os dados. É porque o XI ele já tem uma camada de memória, né? E ele tem um bloco de memória também lá. Abre uma ishu no projeto lá, a gente chamou aqui, tá? A gente chamou aqui é, é uma boa.

Esse aqui? Aqui. Onde é que é a sala? Aqui mesmo. Aqui é certinho. Olha, senta lá. Ah, não.

discutir, mas a minha sugestão é que a gente não contrate pessoas especificamente para fazer esse trabalho, mas que isso seja uma disciplina dentro dos times. Também acho, né? Entendeu? E que aí, assim, talvez o que a gente tem que ter é, assim como a gente tem um hardware de desenvolvimento com todo, a gente ter uma solução centralizada de como fazer o voo na criação.

A gente vai criar um agente pra fazer, vó.

Mas aí cada time que tem os seus agentes deveria estar responsável pelos seus evós, né? É, com certeza.

É, não tem como alguém ter a centralizada com isso.

disciplina. Talvez ter pessoas nesse perfil, só que acho que assim como no passado, a gente também tinha disposicionado para não ter que ir a ato. E cada time cuida, eu acho que não é paralelo, mas é quase, acho que a questão principal é a digressão mesmo.

E aí eu só anulou esse ponto, tá? Do que a gente conversou, e aí eu coloquei as tarefinhas, Laura, de cada perfil. Tá bom. Você perguntou o que cada motivo ia fazer.

Sabe que eu refleti bastante ali, eu acho que o BBRE dá super pra gente fazer e... Mas sabe o que eu estava pensando? De observabilidade, a gente está lutando com uma pessoa agora que é o Woodson, que foi para a iniciativa de Agent Ops. A gente manter a observabilidade como um Enabling Team e usar o TGN1.

como esse braço de apoio em obstrução da habilidade. Porque eles estão se formando em tentatórios. Eles estão se desenvolvendo.

corre esses treinos. Eles têm que desenvolver entre eles as capacidades que um treino tem que desenvolver, então o N1 pode pegar a parte de observabilidade com essa pessoa. agrega e os outros aprendem com eles. O DEV deveria ensinar essa galera a codar também. Desenvolver agentes, fazer estudos, sabe? E o DBR também, né? Então, no final, assim, eles têm, obviamente, o...

conhecimento que eles têm mais profundidade, já isso que o central deles, mas é meio que aquele profissional clichê, que eu tenho uma vertical, que eu sou especialista, mas eu me viro no resto também, se é preciso.

Estou em um minuto.

Dormiu melhor? Não, dormiu melhor não.

Eu sei o soldo de outro. Não, porque a gente tem solda. Não, isso não. Pode ser que a gente esteja relacionado, então. Pode ser que tenha uma parte relacionada, mas é... Eu peguei uma outra parte.

Eu acho que eu consigo saber 5 minutos, mas não sei se serve. Quer falar em chinês? Quer?

Das MDO ist kaputt. Eu fiz dois semestres de alemão também e depois larguei.

É, italiano também é assim, você chega assim, primeiro, o que você aprende primeiro quando você estuda uma língua? É, artigo, singular, plural, masculino, feminino, sabe? Tipo, italiano é uma zona, cara, porque assim, o... O artigo, você faz plural com essa, você faz plural mudando o final da palavra. Tipo, se você conseguir passar das primeiras duas aulas, você vai até o fim do curso, mas já tem uma barreira ali pra você desistir logo das primeiras duas.

Ele comprava livros por correspondência, eles mandavam para a sua casa, um livro alemão em 30 dias.

Estão aprendendo alemã ou o que? Estava falando das frustrações linguísticas.

Este é o tema, não? Eu não tenho nenhum outro tema, não sei se algum de vocês tem algum outro tema urgente, ou se não fazemos um pouco monográfico disso. Eu acho que a gente tem um início de discussão aqui, na verdade. Tem muita coisa que a gente poderia fazer antes e a gente conseguiria avançar. Mas é importante a gente dar esse cofre quanto antes. Acho que isso todo mundo compartilha. Eu acho que a nossa ideia aqui, Ricardo, como se hoje, não é necessariamente trazer um desenho final.

mas é validar um pouco das ideias se a gente tá alinhado na visão. Se a gente estiver alinhado na visão, aí acho que tem detalhes que depois a gente aqui senta, define, etc.

E eu, como uma pessoa ansiosa, que não gostaria de 24 de dezembro, estar falando com o Masuki de novo. Porque não? Fantástico, falar com o Masuki aí. Fazendo a ceia de Natal e falando com o Masuki. Não, Masuki, o teu número está errado. Eu nem marquei férias ainda, por conta do passado.

Eu nem marquei férias ainda. Eu falei assim, vamos dar uma adiantada, e os times também estão um pouco ansiosos, os managers, os deles, para entenderem como a gente vai se organizar. E aí, entendi que temos uma premissa, que Cataréu e Projetos Azores seguem separados para o ano que vem. Sim, deixem-me compartilhar com vocês o que falamos ontem.

Sergio, os veñen soriso, que tivemos unha primeira sesión de priorización.
