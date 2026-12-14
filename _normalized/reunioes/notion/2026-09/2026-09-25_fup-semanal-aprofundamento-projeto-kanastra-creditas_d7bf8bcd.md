---
title: FUP semanal - Aprofundamento projeto Kanastra-Creditas
date: 2026-09-25
datetime_madrid: "2026-09-25 19:39"
datetime_brt: "2026-09-25 14:39"
source: notion-meeting-notes
notion_page_id: 3e6ed3be185b81259332e35dd7bf8bcd
notion_url: "https://app.notion.com/p/3e6ed3be185b81259332e35dd7bf8bcd"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 2525
raw: _raw/reunioes/2026-09-25_fup-semanal-aprofundamento-projeto-kanastra-creditas/notion-d7bf8bcd.md
raw_id: reu-2026-09-25-fup-semanal-aprofundamento-projeto-kanas
---

# FUP semanal - Aprofundamento projeto Kanastra-Creditas

## Resumo

### Tarefas
- [ ] Realizar conversa na segunda-feira sobre comunicação direta com Vianga (era feita direto, precisa trazer via Creditas)
- [ ] Rafa fornecer resposta na segunda-feira sobre Alto 10 e a questão da outra empresa envolvida
- [ ] Pegar relação dos contratos no Tempos 2 e Tempos 4 com banguela e enviar para alteração (confirmar com Erika)
- [ ] Levantar expectativa de volume de reestruturações de banguelas e enviar no canal de tech
- [ ] Elisa enviar detalhes sobre marcação de parcelas com data prévia no canal de tech
- [ ] Rafa programar sessões de venda de Alto 11 nos primeiros dias após tombamento do fundo para permitir testes
- [ ] Agendar sessão assistida entre Creditas e Canastra em homologação (possivelmente sexta dia 9 ou começo da semana anterior)
### Progresso
**Conciliações CERC**
- Documentação da CERC foi atualizada, agora é possível fazer conciliação a nível de parcela
- Time de tecnologia criou estoques na base para conciliações mais rápidas
- Conciliação automática dos fundos foi finalizada ontem
- Sistema roda diariamente, gera base de desconciliados e envia comandos de conciliação
- Testes planejados para hoje e segunda-feira, depois começam a atacar todos os fundos
**Contratos e Banguela**
- Resolvidos problemas de contratos que não estavam no fundo (cadastro Tempos 3 como cedente, colunas preenchidas errado na planilha)
- Alinhamento feito com contabilidade e processamento para movimentos
- Alteração das faixas de PVD no Tempos 4 já parametrizada no estoque
- Sessão de banguela provavelmente ficará para o mês que vem (sem data de movimentação ainda)
**Reestruturação de Banguelas**
- Mecanismo de automação em desenvolvimento
- Acúmulo mensal resultará em mais reestruturações no mesmo período
- Processo funcionará como renegociação normal de contratos
- Impacto no fundo atual no próximo mês, depois migra para API
**Cronograma de Migração**
- Desenvolvimentos finalizados em 9 de outubro
- Dia 13/10: início com primeiro fundo (Autônoma)
- Semana seguinte: Alto 10 (segunda) e Tempos 4 (quarta)
- Dia 26/10: Tempos 2 (maior fundo), com ressalva para evitar conflito com conciliação de data prévia
- Acompanhamento de todos os processos em produção durante a semana do primeiro fundo
**Outros Avanços**
- Documentação da venda de ativos definida (mesma documentação, só muda identificação)
- Fluxo interno em discussão desde quarta-feira para projetar solução
- Solução técnica e consumo de API já pacificados
### Bloqueios
**Volume de Reestruturações**
- Dúvida sobre capacidade de processamento de altos volumes de reestruturações (ex: aumento de mil para cinco mil no mesmo dia)
- Aparentemente não há limitação, mas precisa validação interna
**Marcação de Parcelas com Data Prévia**
- Nas reestruturações, parcelas serão marcadas internamente como averbadas ou não em data prévia
- Indefinição sobre necessidade de passar essa informação para Canastra e formato da marcação
- Possível impacto em PDD, mas precisa discussão mais detalhada
**Disponibilidade de Caixa para Testes**
- Alto 11 tem pouca sessão de venda
- Problema não é volume baixo, mas falta de caixa disponível por conta de reservas de amortização
- Necessário coordenar com Mato e Lucas para liberar sessões de teste em produção

## Transcrição

deles lá também não sei se. E assim é um serviço extra que a gente estaria prestando bem que eu acho que vai envolver a questão comercial que não é dano se eu tiver errado. Se tiver esse ponto, a gente descarta aqui do nosso lado, nesse primeiro momento. Como quer, desculpa, eu não prestei atenção no Venom. Eles queriam rodar as validações dos critérios do End Bank aqui.
Aí eu acho que tem aquele contrato de SaaS, Software as a Service, lá tem algumas gestoras que usam para fazer a validação. Não acho que a gente pode só inclutar isso.
É, não. Sim, isso geralmente a gente coloca em contrato, mas só para entender, isso é uma etapa pré vir para o fundo? Não. Não tem nada a ver, é uma parada totalmente separada. Mas pode descartar, eu acho que o principal ponto aqui é a ANGAR, que eles se comunicavam direto com vocês A gente precisa trazer essa comunicação direta, porque eles dizem O Endbank seria só um paralelo, tá Tito, que a gente tava conversando
Ah não, beleza. Aí na segunda a gente já traz uma atualização. Isso já está batido, vamos trazer via Creditas o que era feito com o Vianga? Não, não está batido, segunda-feira vai ser a conversa com ele. Ah, perfeito, tá bom.
O Rafa eu vou aproveitar aqui, só te atualizando cara, não sei se chegou a ver minhas mensagens, tem aquela questão das conciliações né, do CERC. que eu te falei, o pessoal lá eles atualizaram a documentação deles, agora a gente consegue fazer a conciliação a nível de parcela. O nosso time de tecnologia criou esses estoques na nossa base, então a gente consegue fazer as conciliações mais rápido.
E a gente finalizou ontem uma conciliação automática dos fundos, onde já faz toda a análise dos contratos, mais ou menos na ideia do... o cockpit, mas que ele já vai ficar acionando ali a conciliação. Foi o que ele falou que a gente vai testar entre hoje e segunda, tá? Boa. E aí, conforme identifica inconsistência, já concilia?
Essa é a ideia, ele roda diário, aí ele gera uma base de desconciliados e no final do dia ele manda a conciliação dessas parcelas. Isso é uma melhoria institucional que vai ser para todos os clientes. Não sei se vai estar 100% automático nesse primeiro momento.
Mas, pelo menos essa base dos desconciliados vai estar automático, agora o comando eu acho que o pessoal ainda vai ter que entrar lá e enviar os comandos via API para conciliar. Mas, cara, é algo, assim, é uma evolução muito grande que consegue aqui mesmo, então se funcionar do jeito que a gente tá desenhando aqui, eu acho que resolve bem nossas dores, tá?
Bom, e aí vocês vão testar hoje e na semana que vem? É, a ideia era testar hoje, vou ver com o pessoal se vai dar certo, não poupei aqui hoje ainda, mas o plano... O plano era testar hoje e na segunda a gente ia começar a atacar todos os fundos, tá? Boa. Aí tem aquela questão do Orlando, os contratos que não estão no fundo.
Cara, teve N problemas disso, mas assim, eu acho que hoje a gente consegue matar. Um dos problemas era cadastro, tempos 3 como sedente. Outros eram algumas colunas que a gente preencheu errado na planilha, mas hoje deve sair isso aí também, tá? Tá bom. Já alinhei com contabilidade, com processamento, já deixei todo mundo avisado para fazer os movimentos.
Sobre banguela, já teve alteração das faixas de PVD no Tempos 4, já está parametrizado no estoque, o estoque de ontem já vai vir com essa nova faixa. E aí, pelo que o Margulhos acabei de ver aqui, ele respondeu lá, não vamos ter sessão hoje e provavelmente vai ficar para o mês que vem, né, ô Rafa? Isso mesmo, a não ser que mude alguma coisa na segunda ou na terça, mas até então sem data de movimentação, tá Tiago?
Mas é bom que já ficou pronto. do nosso lado, se quiser eu posso te mandar um exemplo de um contrato para a gente testar a mudança, mas não tem nenhuma sessão ainda, tá bom? Boa, aí a Gabriela Lodge veio falar comigo hoje. Ela perguntou se ia ter impacto no Tempos 2 se a gente alterar os contratos já existentes no Punto Tembaguela. Aí eu falei, Gabi, é mais com o time de vocês aí entender se vai ser só desses novos da recompra
ou se vai olhar pro histórico do fundo e a gente chumba daqui, tá? Olha, pelo que eu lembro, seria o que já tivesse no fundo também. Então se já tá virado, já tá implantado, eu posso pegar a relação dos contratos no tempo e já mandar pra vocês mudarem.
E tem um piso com a Erika daqui a pouco eu já confirmo com ela e te mando a relação. Boa, se tiver já pode fazer que a gente pode adiantar, não precisa ficar esperando a sessão, tá? Tá bom, beleza. A gente já deixa pronto o que tá lá. Tem pros dois e tem pros quatro, né?
Isso, fechou.
Pode falar. Eu queria aproveitar o tema de banguelas para trazer um outro, tem a ver com banguelas, mas é um outro assunto, que é sobre reestruturação de banguelas. A gente está desenvolvendo aqui um mecanismo para a gente... automatizar do nosso lado a reestruturação de banguelas, a gente não tem um acúmulo mensal, então todo mês a gente vai ter um volume de banguelas para ser reestruturado. E aí isso significa que para vocês, vocês vão receber mais reestruturações no mesmo período do mês.
Aí eu queria entender com vocês, Thiago, se a gente precisa organizar alguma coisa aqui, se vocês estão preparados para receber altos volumes. Isso eu digo no processo atual e antes da gente migrar para a PI e aí depois, obviamente, para a PI. Boa, antes que migrar com a API, a gente aceita qualquer volume aqui, tá, Elisa? É só, pelo que eu entendi, pode ser tanto contratos novos quanto contratos já existentes, né?
Isso. É, vai ser... A gente vai fazer solto o legado no próximo mês e depois, nos meses seguintes, as banguelas que aparecerem, a gente também vai reestruturar. Qualquer volume ali naquele modelo que o Adriano mandou, a gente só quer catar aqui, tá? Que modelo? A planilhazinha que ele mandou, tipo o título...
É que ali não vai ser marcação, a gente vai reestruturar, é uma reestruturação mesmo, é pegar e fazer uma renegue.
Tá, mas você enviaria uma renegue de um contrato que tem banguela, é isso? É igual a gente faz hoje já.
Não, tô pensando aqui, acho que eu não entendi. É uma reestruturação de contrato, normal. Lá nos parcelas e novo renegociação. Mas qual que é a dúvida? O volume, porque hoje a gente faz um volume, mas eu não sei quanto que é na canastra específica do volume que a gente consegue fazer. Mas esse volume vai aumentar.
Então, pra vocês é uma reestruturação. A questão é, tipo, se aumentar de mil pra cinco mil no mesmo dia, sabe? Não sei se a gente tem essa limitação de renegue, tá, Elisa? Eu vou perguntar o pessoal aqui, mas eu acho que não tem não, tá? Eu também acho que não. A gente pode levantar aqui do nosso lado uma expectativa de volume.
de quando estou na canastra, posso mandar naquele canal ali de tech, porque isso vai impactar no fundo atual no mês que vem, porque a gente não vai ter migrado ainda. nos próximos vai ser pela PI. Então não sei se vocês estão preparados do lado de vocês mas eu alinho no canal. Eu já perguntei ele aqui mas eu realmente acho que não tem não.
Tá bom, a gente traz os outros, eu tenho mais umas outras dúvidas relacionadas a esse tema de Banguela, mas posso trazer para você e aí você vê internamente possivelmente. Nessas reestruturações, a gente vai fazer uma parte interna e data prévia, né? A gente tem a parcela berbada na data prévia. Internamente, a gente vai marcar as parcelas que a gente vai ter conseguido abervar na data prévia ou não.
Essa informação a gente vai precisar passar para vocês possivelmente de alguma forma. Não sei se vai ser uma marcação igual essa que a gente está falando aqui das banguelas atuais ou uma nova marcação. Você se entendeu o que eu quis dizer. É um processo um pouco confuso. Eu caí aqui. Eu não escutei os últimos 30 segundos. Mas eu entendi que você vai fazer com a data breve.
e você não sabe se vai precisar fazer uma marcação como essa da banguela. Mas assim, a marcação da banguela é para impactar a PDD, né? Tipo, essa questão da data prévia tem alguma relação com isso? Eu entendo que sim, porque vai virar uma parcela APF, não necessariamente uma parcela que vai poder ser cobrada na PJ. Então essa seria a diferença para vocês, ela vai estar a verbátima nota prévia, significa que vai ter o desconto em folha.
ou não. No mesmo contrato. Então, na minha cabeça, é o que a gente faz hoje de marcação, mas eu não sei se pra vocês teria alguma diferença. É, não, eu tô pensando aqui, eu acho que não tem impacto, mas depois você manda mais detalhado ali pra gente discutir aqui, tá, Elisa?
Mas eu não acho que a gente precisa receber isso não, tipo, se não mudar a identificação da parcela, se não mudar o valor, se não mudar a data de vencimento, se não mudar a marcação do PDD, eu não sei porque que a gente precisaria marcar daqui, tá? E vai mudar na estruturação é mas aí você vai enviar como se fosse uma renai normal sim tá eu vou posso centralizar naquele canal nosso que o certo tá bom pode ser lá
Eu escrevo, eu mando, a gente entende.
De dúvidas que eu tinha acho que era isso de. Esse tema de banheiros. Aí não sei se tem outros pontos pessoal. Ana Lu você quer passar pelo só só para a gente atualizar que aproveitar que o Dani está aqui também. pelo cronograma de vocês eu acho que era bom passar no cronograma em conjunto na semana passada eu lembro que a gente falou sobre documentação da venda de ativos e aí vocês retornaram que a documentação era mesma só ia mudar uma identificação né
Eu não sei pessoal, se tem mais algum ponto do nosso lado que a gente tá pendente, precisa do apoio aqui da Canastra para destravar.
no momento não a gente conseguiu seguir aqui é pendente não que a gente combinou quarta-feira boa tarde pessoal combinou na quarta-feira foi que nós discutiríamos o nosso fluxo interno para projetar isso como solução aqui, que tem alguns trabalhos que são meio que operacionais, então aí é fechar esse desenho, mas de solução técnica, do que a gente vai consumir de API, enfim.
que o risco já tá pacificado é e a gente desenha o interno e as dúvidas eu mandei lá no canal tudo saiu dessa mesa e sobre os prazos alguém tá vendo algum risco lembrando que que eu tenho aqui de cabeça acordada, a gente finaliza os desenvolvimentos em 9 do 10 e aí dia 13, na volta do feriado, a gente começa o primeiro fundo. Qual ficou mesmo o primeiro fundo?
Autônoma, e aí a gente teria aí o mês de outubro, gostaríamos de não levar o mês inteiro, mas num pior cenário, mês de outubro, pra rolar o taco dos fundos, certo? Isso, a gente fez um cronograma inicial, pode ser que mude quando a gente migrar o primeiro, a ideia seria dia 13 do 10 volto 11.
Aí a gente acompanha essa semana, como é o primeiro fundo, a gente acompanha todos os processos em produção. Na semana seguinte, na segunda, a gente faz o alto 10. Continuando tudo certo, na quarta a gente já faz o Tempos 4, e aí o Tempos 2, que é o maior, fica para o dia 26. E aí esse 26 do 10...
ele tem uns asteriscos porque depende da data prev. A gente migrar um fundo no mesmo dia que, por exemplo, a gente tiver tendo conciliação de data prev é maluquice, né? Então, se a data prévia a gente recebeu os repasses na semana anterior, aí a gente segue dia 26. Se no dia 26 chegar repasse, aí a gente espera a finalização da conciliação da data prévia e aí a gente consegue migrar o fundo.
mas ainda nessa semana. É expectativa, tá? Tinha um fundo específico que tinha uma complexidade maior porque tinha uma outra empresa envolvida, agora eu esqueci o nome. É o ódio 10, que é esse ponto que o Rafa vai ter na segunda-feira a resposta.
Só queria pedir um apoio do Rafa, quando for fazer os testes Elisa de Alto 11, a gente tem pouca sessão de venda de Alto 11, né Rafa? E aí, em homologação, acho que vocês vão precisar testar, já devem estar testando, mas quando tombar o fundo, deixar algo programado aí, Rafa, pra gente fazer sessões de venda ali nos primeiros dias.
A gente só vê se vai ter caixa disponível. O problema não é nem o volume baixo de seção, é quando não tem caixa mesmo, por conta das reservas de amortização. Então a gente passou, por exemplo, semana passada, a gente não fez nenhum movimento. o que não tinha ali na nossa projeção tá bom e a mais um contrato não é um contrato ali separado se não tiver problema
Não depende do volume, né? Não, não muda nada. Eu vim aqui com o Mato e com o Lucas e eles liberam pra gente. Ah, porque a ideia é a gente conseguir testar todos os fluxos de todos os fundos em produção. Então, nesses intervalos, tá? E aí, Thiago, eu ia pedir pra vocês, aí talvez a gente alinhe mais pra frente exatamente a data.
Mas pra gente fazer uma sessão assistida, acreditas e canastra em homologação mesmo. A gente junto, fazendo todos os fluxos, a gente vem de... talvez até na própria sexta do dia 9. ou a gente fazer um dia naquela semana. Boa, perfeito. Acho que pode ser até um pouco antes, né, Elisa? Caso tenha algum erro ali no fluxo, dá tempo de ajustar antes de fazer o tombamento.
Sim. Talvez no começo da semana. Tá. É, a gente quando tiver chegando mais perto, não que nós esteja perto, né, porque a gente tem duas semanas, mas chegando mais ali a gente organiza-se. Boa, vamos sim.
Beleza, acho que do meu lado é isso, meu turma.
Não sei se vocês têm mais algum ponto aí, se quiser aproveitar a agenda aqui também.
Nós estamos todos ansiosos para começar a rodar o primeiro filme, ver tudo isso ponta a ponta, rodando maravilhosamente bem. É isso. Vamos embora. Deixou boas sextas aí pra vocês, bom final de semana, valeu demais. Um abraço. Valeu galera.
