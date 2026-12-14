---
title: Reunião de Alinhamento - 19 de Agosto ‣
date: 2026-08-19
datetime_madrid: "2026-08-19 15:06"
datetime_brt: "2026-08-19 10:06"
source: notion-meeting-notes
notion_page_id: 3c1ed3be185b80fca36ed979c9b933a2
notion_url: "https://app.notion.com/p/3c1ed3be185b80fca36ed979c9b933a2"
series: Alinhamento Semanal
type: Alinhamento
language: PT
topics: [Data & CRM, IA & Agentes, Arquitetura]
people: []
has_summary: true
has_transcript: true
transcript_words: 2815
raw: _raw/reunioes/2026-08-19_reuniao-de-alinhamento-19-de-agosto/notion-c9b933a2.md
raw_id: reu-2026-08-19-reuniao-de-alinhamento-19-de-agosto
---

# Reunião de Alinhamento - 19 de Agosto ‣

## Resumo

### Tarefas
- [ ] Puxar conversas com Thiago e Maçã para alinhar sobre a solução de consentimento
- [ ] Fazer discovery mais completo sobre a solução de consentimento com Léa e demais envolvidos
- [ ] Verificar com Carol sobre direcionais da reunião de quinta-feira
- [ ] Dar status pelos canais sobre evolução das conversas de alinhamento
- [ ] Aprovar e fazer merge da aplicação do agente WhatsApp para liberar namespace em produção
### Progresso
**Base de Consentimento**
- Base já está feita e rodando em stage
- Trabalho concluído na parte de API, criação de consentimento e revogação
- Foco atual: confiabilidade da informação, consumindo dados da Creditas para alimentar a base
- Meta de finalizar fase 1 dentro de agosto mantida
- Outros times já estão trabalhando em cima da solução que está sendo estruturada
**Agente WhatsApp**
- Problemas de segurança identificados foram corrigidos
- Versão de Node atualizada e fixes de segurança resolvidos
- Testes automatizados criados (pelo menos 50% de cobertura)
- Aguardando aprovação do restante do time para merge
### Bloqueios
**Falta de Alinhamento sobre Solução Final**
- Solução atual resolve problema específico de parcerias, mas não é a solução final de consentimento para Creditas
- Time de CRM deveria puxar discussão sobre todas as comunicações e regras
- Preocupação de lançar API de Consentimento sem plano completo e ter que refazer integração em 2 meses
- Aurélio reforçou que não deve subir aplicação nova em produção para resolver problema pontual sem solução completa definida
- Possível problema de comunicação - desenvolvimento foi iniciado sem alinhamento completo
- Necessidade de arredondar discussões com Thiago, Maçã e Marcelo para todos ficarem na mesma página
**Más Práticas de Desenvolvimento**
- Aplicação foi criada desatualizada e sem testes automatizados
- Cultura de projetos com 600 dias sem update
- Uso de IA (Arca) pode replicar más práticas se contexto do time tiver código desatualizado
- Aplicações novas em produção devem passar pelas ADRs, independente do tamanho do teste

## Transcrição

Essa não é a solução final de consentimento para acreditas, essa é o primeiro passo que vai resolver o problema nas parcerias, mas ainda precisa de uma discussão maior e que daí foi o ponto que o Jota trouxe na última reunião. que o ideal seria que o time de CRM puxasse sobre todas essas comunicações, como regras piratas, como é o caso do que o time trouxe de costume da You.
Então tem uma discussão maior por trás, aqui a gente resolveu um case muito específico, que é não manter uma base de consentimento e não mandar comunicação quando o líder do parceiro... Porque tem regras de negócio que, se a gente rompe, pode acarretar perda de contrato, problemas jurídicos, tá? Então, acho que aqui é importante a gente ter essa visão.
A gente segue com a ideia de terminar essa base de consentimento ainda dentro de agosto, enquanto os outros times estão trabalhando na melhor forma de entender como consumir. E se precisar fazer alguma adaptação, também o time está à disposição para isso, tá bom? Carlos, Shinon, alguém tem alguma dúvida?
ou algum ponto? Não, dúvida não, eu vou só dar um status report ali, então, o que a gente está trabalhando agora, a gente já trabalhou na parte, na base da PI, né, na parte de criação de consentimento, de refogação... Agora é mais na parte de confiabilidade na informação, então é escutar alguns elementos que a gente tem na Acreditas para alimentar essa base, a gente tem um dado mais confiável.
Então é nisso que a gente tá trabalhando agora, mas a base ela já tá feita, né? Ela tá rodando em stage, atualmente, e daí depois que a gente tiver tudo isso pronto a gente já vai jogar pra produção, mas dentro desse prazo que o Léo passou, né? A gente tá confiante aí que...
Dentro de agosto a gente termina essa fase 1 aí.
Aproveitar que o Aurélio tá aqui. Aí, Aurélio, acho que a gente pode, em paralelo, puxar algumas conversas para explorar todos aqueles pontos importantes que você trouxe de... de usar os IKEs, de a gente entender mesmo qual que é a solução que a gente acredita. O time do CRM vai puxar mais esse tema a partir de agora, mas acho que a gente pode já começar a pensar nessas questões mais técnicas da implementação.
E daí eu conto muito com a sua ajuda, até porque os pontos que você trouxe são tão complexos pra gente que a gente nem conseguiu chegar a entender que era um problema. Acho que aqui é o momento de a gente começar a fazer esse levantamento e aquela reunião que o Marcelo também tinha pedido para a gente fazer para conversar e entender melhor, tá? Não sei se teve... Eu fiquei afastado alguns dias, eu não sei se teve algum outro alinhamento nesse período.
Mas eu acho que essa podia ser a linha assim da gente seguir com essa solução. Resolve o problema aqui de parceiros enquanto a gente... na solução Creditas, que também é importante. É porque no meu entendimento a gente tinha pausado isso até compreender a dimensão completa do...
desenvolvimento. O que eu não gostaria é a gente lançar um serviço chamado Consenso API depois de dois meses eu vou falar pra vocês, vocês tem que migrar e refazer toda a integração de vocês ah, isso aí pra mim é... Porque a gente pensou em resolver o problema da glória, mas resolveu o problema completo. Então, essa é a minha preocupação.
Ou seja, se a gente vai fazer uma solução para resolver o problema de agora, a gente não vai subir nenhuma aplicação nova. Ou seja, vamos resolver com o que existe hoje dentro de solução. Eu não vou liberar uma aplicação nova em produção para resolver um problema pontual. Então, isso aqui tem que ficar bem claro.
Se o problema é pontual, a gente vai resolver com quaisquer ferramentas que a gente tem atualmente. Eu não vou criar uma nova aplicação em produção para ver se a gente não tem uma solução completa do Resolver Pony daquele dia. E não estou falando de desenvolver a solução do D0, sabe, com todas as funcionalidades. Mas se a gente não tiver um plano claro de como é que a gente vai resolver, né?
Não faz sentido subir uma aplicação nova, né? Pra ser mais uma aplicação pra dar manutenção, mais uma aplicação que faz a segurança, mais uma aplicação com um monte de suporte por equidade.
Faz sentido, Aurélio, acho que aqui talvez tenha sido um problema de comunicação porque a gente acabou mandando no grupo avisando que a gente ia começar o desenvolvimento, talvez... faltou alinhamento para ter um pouco mais de clareza se a gente ainda não deveria ter começado a fazer o desenvolvimento, porque a gente entendeu...
que faria sentido começar a solução por isso. Até os outros times já estão trabalhando em cima dessa solução que a gente está estruturando. Aqui eu acho então que a gente tem que fazer uma conversa meio urgente pra entender como a gente segue. Fiquei um pouco preocupado. Tem que dar uma conversa aí principalmente com o Thiago, tá? O Thiago e o Maçã, tá?
E a gente estava com outro entendimento em algumas outras reuniões que a gente estava fazendo ali, inclusive a gente se não me engano ia... Delegar o Discovery para a Comunication, alguém da Comunication em si, não lembro exatamente, aquele que fala com o Thiago e com o Marcelo. Mas isso é o que eu tinha de conhecimento. Pode ter mudado, tá, Léo? E algumas conversas pra cá.
É, só para também esclarecer, seria aqui comigo, tá? Mas aí eu comentaria, ontem eu estava doente, então não consegui explorar um pouco mais sobre isso, a minha ideia é explorar um pouco mais entre hoje e amanhã, aí eu vou chamando o Léa, vou chamando todo mundo para conversar para a gente conseguir fazer esse discovery um pouco mais completo, tá?
Mas pensando nisso que você falou, Aurélio, para a gente não desperdiçar o desenvolvimento que está sendo feito agora, acho que fazendo o que o Léo exatamente falou, usar como base essa solução que já foi feita. Tive uma conversa com o Carlos essa semana também, na segunda-feira, para conseguir pegar um pouco mais de contexto e entender exatamente que solução foi essa. Aí acho que agora é muito mais fazer esse descovery mesmo com mais calma.
Mas de qualquer forma, na quinta-feira é que eu entrei de licença na quarta, na quinta-feira tinha uma reunião que o Ti tinha puxado para dar status sobre isso, Aurélio, talvez... ele tenha dado algum direcional, eu vou ver com a Carol, mas eu acho que a gente tem que puxar essa conversa de Maçã, a gente, pra gente meio que...
arredondar a bola e todo mundo ficar na mesma página, mas talvez tenha acontecido bastante coisa nesses dias que eu não estava e eu tô pensando com a cabeça de uma semana para trás, tá? Mas vamos arredondar essa bola e entender o melhor de seguir, mas eu gosto da linha do que a Shiva trouxe, de usar esse entendimento como base para o discovery que eles estão fazendo.
Mas vamos entender se tem algum direcional novo aí, é importante o time, porque o Carlos tá focado o tempo todo nisso, então se não for a melhor solução, eu queria... que o Carlos não trabalhasse, tem uma solução que a gente não vai usar, então vou fazer esse trabalho agora. Claro, é assim, a minha maior preocupação é só a gente vir aqui a dois meses e falar que tem que refazer o negócio, tem que fazer o refleto, sabe?
Sim. Não, a nossa também, porque aí é desperdício não só de dinheiro da Creditas, mas também do tempo de quem está desenvolvendo, né, então... tem todas essas questões que a gente precisa alinhar. Acho que aqui no geral, gente, o status que a gente tinha de evolução foi esse que a gente já trouxe.
tem essas discussões que a gente precisa fazer pra chegar nessa solução definitiva da Acreditas que o Aurélio sempre traz pra gente, tá? Tu, principalmente, Fê, Victor, vocês têm algum ponto que vocês queiram ter entendimento agora? Se não, acho que a gente ganha uns minutinhos aqui.
Tchau, tchau.
Beleza, então gente, eu vou dar status para vocês para a gente não esperar uma semana para se atualizar. A gente vai dando status pelos canais que a gente tem, de como está evoluindo essa conversa. E na próxima semana a gente tenta chegar dentro do possível, até porque eu tenho todo o processo de discover do time de communication que a Shibata tá puxando.
um pouco mais mastigado para a gente ter uma discussão um pouquinho mais alinhada, tá bom?
Gente, acho que ganhamos uns minutinhos. Aurélio, você tem cinco minutinhos para eu tirar umas dúvidas com você? Claro. Fechado.
Aurelio, eu vou aproveitar a oportunidade que você está aqui na reunião. Eu queria tirar uma outra dúvida com você sobre uma outra iniciativa que você está ajudando a gente com as questões de segurança. que é o agente do WhatsApp, o time trouxe alguns apontamentos importantes de segurança que a gente precisava corrigir e...
Eu só queria entender com você, porque eu não tô falando isso de uma forma para parecer que eu tô pressionando, mas a gente teve uma reunião com o Sérgio, e aí a gente tomou um puxão de orelha do Sérgio. que a gente fica muito preso nas regras e nas validações de outros times e que a gente precisa colocar esse agente pra rodar logo daí...
De novo, não estou usando isso para ser um peso para você colocar na frente, na fila, mas eu queria entender, junto com você, o que seria impreferível, assim, a gente subir para, de correção, fazer um teste, porque o que o Sérgio pediu, para a gente fazer um teste pequeno. 500 disparos, o mais rápido possível.
para a gente entender como seria esse fluxo, se ele é funcional e ter algum aprendizado. Você consegue me dar um pouquinho mais de norte sobre isso? E daí, Ritinão, desculpa se você já tiver falado com o Aurélio sobre isso ou o Carlos. Só que eu tô chegando agora, eu tô tentando destravar as coisas que estavam na minha fila. Não, tá tranquilo. Cara, assim, aplicações novas em produção, cara, tem que passar pelos conceitos da ADR.
Então, independente se é um teste de duas pessoas, um teste em produção para duas mil pessoas, não importa, elas tem que passar pelas ADS. E assim, não tem sérgio que vai dar bypass nisso aí, tá? Eu sei que não é o ponto que você trouxe, mas não tem sérgio que vai dar bypass nisso aí.
Ele fala pra isso, eu mesmo vou falar pra ele, porque a gente tem questões, a gente tem normativa, a gente tem regulamentações, a gente tem... Problemas de segurança, e a gente tem boas práticas de desenvolvimento de software. Só que os pontos que pegaram nessa, vou trazer esse exemplo aí.
Pra mim, esse exemplo faltou boa prática do time, tá? Boa prática do time em termos de desenvolvimento só. Independente se tivesse ADR ou não, tá? Cara, pra mim é inadmissível subir uma aplicação desatualizada. Cara, isso, assim, qualquer profissional sênior...
O mínimo que ele tem que fazer é subir a aplicação atualizada. Se ele subir a aplicação desatualizada, cara, ele não fez o trabalho dele de fazer um básico ali. O segundo, assumir uma aplicação sem teste automatizado. Cara, inadmissível, hoje em dia, alguém criar uma aplicação nova, querer mandar de produção independente sem teste.
sem testes unicários para o mínimo para validar sabe, então assim, isso é boas práticas como esse software que, cara, independente de ADR ou não esse tipo de coisa não deveria passar, não deveria nem ser projetado pelo time e ainda mais agora com o uso de Arca
dizer que não teve tempo para fazer, aí ela consegue fazer isso muito rápido ou é prompt mal escrito, a pessoa colocou lá e não priorizou para escrever um teste Colocou para não manter a aplicação atualizada, não especificou para usar versões mais atualizadas. Então assim, eu acho que houve aí uma má prática no desenvolvimento do software.
não é só questões de regras, então por isso que acabou parrando muitas coisas tem outras coisas que a gente deixou lá passar, calma, tranquilo, a gente ajusta depois Mas os principais, os dois principais itens que realmente causaram complicação foi a aplicação desatualizada que não recebe uma espécie de segurança.
do Node e aplicação sem teste, então tá muito nesse sentido aí. Boa, esses pontos a gente corrigindo... Você acha que se a gente corrigisse até o fim do dia de hoje, até sexta, a gente conseguiu uma nova validação sua? É tipo, só pra eu entender prazos, assim, porque daí...
consigo passar. Semana que vem a gente deve estar com tudo certo. Sim, qual que é o nome da aplicação mesmo? Eu até esqueci, era... Não, eu não lembro, você tem certeza? Lengue, gráfico, aquisition a gente, eu também, quem tava cuidando era a Isis e o Carlos, mas eu concordo com os pontos do Aurélio.
é mais é uma cultura, viu? Aqui a gente tem projeto que tem 600 dias sem nenhum update, então é assim, não é nem o pessoal acostumado a subir a aplicação com Node e inversão que não recebe update e achar normal subir sem teste, então... Eu vou até pedir desculpa aí pela vergonha que a gente tá passando aqui, né, de você tá reportando esse tipo de coisa que é bem básica mesmo, mas é meio que é...
aí eu vou eu vou reforçar isso com o time lá de caramba tá pedindo lá é o básico então mas é acho que a acquisition a gente Foi um repositório novo que funciona assim, a gente estava usando o Languagraphic que o time de iFactor criou, deixou tudo pronto lá e a gente estava usando. Aí na hora de subir para a produção, falou, a gente não está usando mais o Languagraphic.
é LengFlow, agora é LengGraphic. Só que aí pra usar o LengGraphic não compensa atualizar o projeto antigo e cria um repositório novo, aí cria o repositório novo. Provavelmente na hora que criou esse repositório novo usou um template atualizado, não atualizaram nada.
subir assim o pé e aí na verdade não é assim literalmente a aplicação ela foi feita inteira como já né e aí as instruções para ela corretamente ela vai usar a memória que ela tinha do momento que ela foi treinada. Isso. Não, na verdade ela usa o contexto do time, né? Ela pega outros projetos do time, analisa o código, como que aquele time trabalha, como que a pessoa trabalha, e usa pra não ficar muito diferente do que a pessoa faz.
aí como os projetos é tudo desatualizado aí ele acaba não vou colocar na última versão que ele não é acostumado a usar a última versão né e aí acaba ficando esse negócio não vou criar muitos testes porque o projeto que ele usa trabalha diariamente, não tem muitos testes, aí vira esse, né, ele acaba usando como contexto o próprio trabalho da pessoa. Não, tranquilo. Aí, aí, tá, eu tava olhando aqui, tá, eu já tinha pedido essas alterações pra Isa e pro Carlos, tá, eles já tinham feito, tá, ontem, ontem mesmo, ontem tinha dado um ok na aplicação pra subir, tá.
O problema já tinha sido resolvido, eles atualizaram a versão de Node, resolveram os fixos de segurança. Criaram os testes mínimos, pelo menos 50% dos testes que eles criaram, e eu tinha dado um aqui na DR. Assim que o restante do time aprovar e eles fizerem merge, eu já libero o namespace para subir em produção. Mas assim, essa é a explicação de porque demorou tanto aí no processo.
E a gente não, né? Obviamente o Shinon já entendia isso, mas pra mim foi importante entender porque eu tenho certeza que você não ia colocar trava assim, se é necessário. Mas é importante ter o feedback mais claro, de onde a gente errou, errou não, onde a gente poderia ter feito do jeito documentado.
Então, obrigado pelo esclarecimento, Aurélio. Obrigado pela ajuda de sempre e acho que por enquanto é isso. Mas, de novo, obrigado tanto nesse ponto agora, do que a gente estava discutindo na reunião de mais cedo. E nesses agora sobre o agente Diável, se eu puder ajudar de alguma forma também, eu tô aqui pra isso. Melhorar alguma questão, tá bom? Beleza, então, valeu! Valeu!
ADR com a nova aplicação, eu já crio o namespace para liberar a impressão. Fechado. Muito obrigado, viu Arélio Obrigado.
