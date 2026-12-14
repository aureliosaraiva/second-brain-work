# ð Observações  

 mai. 28, 2026

## \[Orchestrator/Arq. AE/HE\] Daily

convidado [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com)

Anexos [\[Orchestrator/Arq. AE/HE\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA1MjhUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1SvzAEsvU_BGaQznlI_bpHabfKBRgz9o18ak5GgL3ifI/edit?usp=drive_web&tab=t.bqd22zc5osn9) 

  
  

### Resumo

Reunião de alinhamento técnico definiu a priorização da integração de cartões sobre débitos técnicos pendentes.  
  
**Status técnico e pendências**  
Equipe revisou correções de vulnerabilidades no S Grab e progresso do Hub com erros 401. Widgets e eventos de interface estão em fase de revisão final.  
  
**Priorização da integração cartões**  
Decidiu-se priorizar o desenvolvimento da iniciativa de cartões na aplicação de empréstimo. O débito técnico foi adiado para acomodar os ajustes necessários nos serviços.  
  
**Planejamento e alinhamento cross**  
Discussões focaram na reestruturação de dependências entre squads e mapeamento de usuários. Implementação de cartões foi postergada para garantir estabilidade nos testes.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Marcelinho\] Manter Registro: Manter um registro diario de pendencias para organizar as tarefas.
  - \[Mateus Alcova\] Auxiliar Mariana: Auxiliar Mariana no avanco da tarefa do hub apos o termino de suas atividades atuais.
  - \[Mateus Alcova\] Testar e Documentar: Testar a implementacao em ambiente de staging e realizar a documentacao dos eventos.
  - \[Mateus Alcova\] Compartilhar Eventos: Enviar os eventos de clique implementados para Tatiana apos a finalizacao.
  - \[Marcelinho\] Ajustar Cartoes: Realizar os ajustes necessarios na adocao de cartoes nos servicos de auto low e proposal.
  - \[Renato Filippelli, Marcelinho\] Discutir Dependencias: Realizar reuniao para discutir dependencias tecnicas e explorar discussoes abertas de orquestracao.
  - \[Marcelinho\] Liderar Mapeamento: Liderar o mapeamento dos novos passos da esteira com o time e materializar o fluxo.
  - \[Tatiana Nogueira\] Alinhar Liberacao: Alinhar com Gabi a data de liberacao da funcionalidade de cartoes para a proxima segunda feira.

  
  

### Detalhes

  - **Atualizações pessoais e viagens da equipe**: Durante o início da reunião, houve um breve relato sobre a organização do trabalho remoto, com Tatiana Nogueira e Vinicius Rodrigues comentando sobre seus ambientes de escritório. Em seguida, Renato Filippelli anunciou que viajará para Nova York no dia 5 para participar de um evento da Data Dog com o pessoal da Foundation. A equipe celebrou a oportunidade, e Renato mencionou que pretende trazer \*insights\* para compartilhar posteriormente em reuniões.
  - **Débito técnico: Vulnerabilidades do S Grab**: Vinicius Rodrigues informou que está trabalhando na correção de cerca de cinco vulnerabilidades identificadas na aplicação (S Grab). Vinicius esclareceu que a maior parte das questões refere-se a dependências transitivas do Spring Boot, exigindo a fixação de uma versão de \*patch\*. O trabalho envolve testes de \*build\* e a abertura de um \*pull request\* será feita em breve.
  - **Desenvolvimento do Hub e correções de erro 401**: Mariana Munari Sampaio reportou que continua trabalhando no \*spike\* da tarefa do Hub e solicitou suporte de Mateus Alcova para validar o progresso. Paralelamente, Mariana está atualizando os \*pull requests\* relacionados ao erro 401, que estão em processo de \*code review\*, com a tarefa dividida em várias entregas menores para facilitar o processo.
  - **Implementação de widgets e eventos de interface**: Mateus Alcova apresentou atualizações sobre a implementação de segmentos nos widgets, confirmando que o código principal está em \*code review\* e que o \*bot\* de Aurelio Saraiva está respondendo conforme o esperado. Mateus esclareceu que os eventos implementados focam em \*page views\* e não em eventos de clique individuais, embora isso possa ser discutido futuramente com Tatiana Nogueira para alinhamento com os desenhos do Figma. A expectativa é finalizar as três \*pull requests\* restantes ainda esta semana.
  - **Validação da propagação do Clan**: Renato Filippelli informou que está validando a propagação do Clan em ambiente de \*staging\*. Foi identificado um \*bug\*, para o qual uma \*pull request\* foi submetida, e a previsão é concluir essa validação na parte da manhã.
  - **Migração do recurso de cartões na aplicação**: Vinicius Rodrigues trouxe um ponto urgente solicitado por André: a adoção de um novo recurso na aplicação de empréstimo (Loan Application) para a iniciativa de cartões. A equipe discutiu que o fluxo atual não está aderente à nova integração, sendo necessário realizar ajustes em dois serviços (auto low e proposal) para que a integração volte a funcionar. Ficou decidido priorizar essa tarefa, despriorizando o débito técnico mencionado anteriormente, com o compromisso de que Marcelinho Rodrigues (Marcelinho) poderá assumir essa frente se necessário.
  - **Gestão de dependências entre squads**: Renato Filippelli levantou a preocupação sobre os temas de \*cross\* na Loan Application, que possuem dependências de reestruturação capazes de bloquear outras equipes. Renato sugeriu que a equipe se reúna para analisar esses casos e criar um fórum de discussão, uma vez que existem \*drafts\* pendentes que precisam ser explorados. Tatiana Nogueira confirmou que já agendou uma reunião com o time de estruturação para realizar esse alinhamento.
  - **Atualizações da equipe e planejamento para o segundo trimestre**: Tatiana Nogueira comunicou que Marcelinho Rodrigues (Marcelinho) está retornando de licença médica, enquanto Renan permanece afastado, com Renato Filippelli cobrindo as demandas necessárias. Tatiana também introduziu a necessidade de mapear as tarefas de usuário para os novos componentes de vistoria, renda e residência, com prazo de conclusão para o final do segundo trimestre. A equipe discutiu a necessidade de realizar um mapeamento detalhado desses cenários.
  - **Mapeamento de cenários e processos de usuário**: Foi discutida a necessidade de materializar o mapeamento dos novos cenários de tarefas de usuário, evitando o descarte de fluxos que ocorria anteriormente. Marcelinho Rodrigues (Marcelinho) assumirá a liderança desse mapeamento, alinhando com a equipe sobre quando realizar a reunião necessária. Renato Filippelli esclareceu dúvidas técnicas sobre a atualização das informações de Clan e o fluxo atual, garantindo que o contexto fosse compartilhado com todos.
  - **Cronograma para implementação da funcionalidade de cartões**: Tatiana Nogueira, após verificar que a implementação de cartões estava sendo requisitada para o dia, decidiu alinhar com Gabi sobre a possibilidade de realizar a ativação apenas na segunda-feira. A estratégia visa garantir estabilidade, permitindo que a equipe realize testes com calma antes da entrada em produção. A equipe concordou com essa abordagem para evitar impactos negativos, mantendo o compromisso de concluir os ajustes técnicos necessários.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=-8tUJjNGC83K7IUQZ1PHDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 28 de mai. de 2026

## \[Orchestrator/Arq. AE/HE\] Daily - Transcrição

### 00:00:00

   
**Tatiana Nogueira:** pro Clou, eu falo assim, ó, no final do dia eu peço para ele rodar um um catadão do que que ficou de coisa para eu fazer. Eh,  
**Marcelo Rodrigues (Marcelinho):** isso ajuda,  
**Tatiana Nogueira:** é porque, tipo, eu tenho muita reunião,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Tatiana Nogueira:** às vezes falando fica ruim de parar e anotar, sabe? E aí às vezes eu esqueço, sei lá.  
**Marcelo Rodrigues (Marcelinho):** Nossa, uma boa mesmo,  
**Tatiana Nogueira:** Enfim,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Tatiana Nogueira:** eu fiz um  
**Marcelo Rodrigues (Marcelinho):** Vou vou começar também.  
**Tatiana Nogueira:** schedule.  
**Marcelo Rodrigues (Marcelinho):** Ninguém  
**Tatiana Nogueira:** Eita, Vini, tá dando para ver nada.  
**Marcelo Rodrigues (Marcelinho):** tá no Japão aí, tá?  
**Tatiana Nogueira:** Deu ruim aí. Ah, voltou. Ah, você tem aquele traquinho da câmera.  
**Vinicius Rodrigues:** Exato.  
**Tatiana Nogueira:** Hum.  
**Vinicius Rodrigues:** trabalha no quarto, então tem que cair o tempo todo aqui para não vacilar.  
**Tatiana Nogueira:** É,  
**Vinicius Rodrigues:** Tá  
**Tatiana Nogueira:** eh, eu trabalho num quarto que que é de visita assim,  
**Vinicius Rodrigues:** difícil.  
**Tatiana Nogueira:** né? Mas, mas só tem uma cama aqui atrás, né?  
   
 

### 00:00:59

   
**Tatiana Nogueira:** E aí minha filha dorme comigo, então às vezes eu durmo aqui para, né, a gente ficar mais à vontade assim com espaço.  
**Vinicius Rodrigues:** M.  
**Tatiana Nogueira:** Meu marido também ficar com espaço, ele dorme no quarto, eu durmo nesse aqui de baixo. Aí foi até engraçado que esses dias eu cheguei, né, daí uma amiga minha veio ver o berço da minha filha que eu vou dar para ela, que ela tá grávida e vou comprar uma caminha ali para ela, né? Já comprei, na verdade. E aí eu falei: "Filha, mostra o seu quarto pra Silvana". Aí ela veio para esse quarto da f: "Não, filha, seu quarto é outro". Ah, falei: "Caramba, tá achando que esse é o dela".  
**Vinicius Rodrigues:** E aí,  
**Mateus Alcova:** Bom dia,  
**Vinicius Rodrigues:** Marcelinho?  
**Mateus Alcova:** pessoal.  
**Vinicius Rodrigues:** Bom,  
**Marcelo Rodrigues (Marcelinho):** E aí,  
**Vinicius Rodrigues:** bom dia.  
**Marcelo Rodrigues (Marcelinho):** bom dia.  
**Vinicius Rodrigues:** E aí,  
**Marcelo Rodrigues (Marcelinho):** E aí,  
**Vinicius Rodrigues:** como é que foi de férias?  
**Mateus Alcova:** Marcelinho.  
**Marcelo Rodrigues (Marcelinho):** ah, foi bom conseguir descansar.  
**Vinicius Rodrigues:** Bom demais.  
**Marcelo Rodrigues (Marcelinho):** Vai ser praia lá também dois,  
   
 

### 00:01:50

   
**Vinicius Rodrigues:** Maravilha,  
**Marcelo Rodrigues (Marcelinho):** três dias aí.  
**Mateus Alcova:** Ah,  
**Vinicius Rodrigues:** ó.  
**Mateus Alcova:** bom demais, cara. Gostoso, hein?  
**Vinicius Rodrigues:** Legal.  
**Tatiana Nogueira:** O próximo imponia da semana do dia 8. Ah,  
**Marcelo Rodrigues (Marcelinho):** Угуm.  
**Tatiana Nogueira:** legal. Boa, Renato. Vai também e tá mudo.  
**Renato Filippelli:** Oi.  
**Vinicius Rodrigues:** Ôique  
**Renato Filippelli:** Eu não vou est não,  
**Tatiana Nogueira:** Oi.  
**Renato Filippelli:** eu vou estar no evento do Data Dog com o pessoal de Foundation.  
**Tatiana Nogueira:** Ah, é, você falou. Verdade, eu tinha  
**Renato Filippelli:** É, até compartilhando aqui,  
**Tatiana Nogueira:** esquecido.  
**Renato Filippelli:** galera. Vou para Nova York. Quem quiser coisas aí é só  
**Mateus Alcova:** Oh,  
**Renato Filippelli:** pedir.  
**Mateus Alcova:** que massa. Nossa,  
**Tatiana Nogueira:** Achei chique.  
**Marcelo Rodrigues (Marcelinho):** Show,  
**Vinicius Rodrigues:** demais,  
**Marcelo Rodrigues (Marcelinho):** hein?  
**Vinicius Rodrigues:** cara.  
**Mateus Alcova:** top  
**Renato Filippelli:** Legal, né?  
**Tatiana Nogueira:** Eu não sabia que era lá não.  
**Renato Filippelli:** Eu vou,  
**Mateus Alcova:** demais.  
   
 

### 00:02:32

   
**Tatiana Nogueira:** Bom, nunca fui para  
**Renato Filippelli:** eu vou na sexta que vem, que é dia 5, 4,  
**Tatiana Nogueira:** lá.  
**Renato Filippelli:** 5, se eu não me engano, e volto na outra sexta.  
**Mateus Alcova:** Vocês vão enquanto as pessoas,  
**Renato Filippelli:** Eh, total quatro.  
**Mateus Alcova:** que  
**Renato Filippelli:** Vai eu,  
**Mateus Alcova:** legal.  
**Tatiana Nogueira:** É patrocinado isso aí, ó.  
**Renato Filippelli:** graças a Deus.  
**Tatiana Nogueira:** Que legal.  
**Mateus Alcova:** Graças a Deus.  
**Marcelo Rodrigues (Marcelinho):** É importante que senão Nossa  
**Renato Filippelli:** Eh, eu de engenharia, né, mais de engenharia,  
**Tatiana Nogueira:** Parabéns.  
**Renato Filippelli:** então vou representar,  
**Mateus Alcova:** important  
**Renato Filippelli:** vou nos representar. Eh, espero fazer isso bem. Eh, vai a Júlia de Foundation, o Joseph, o Rafa Lelerson, que é o manager. Então, são cinco pessoas.  
**Tatiana Nogueira:** Uhum. Top.  
**Marcelo Rodrigues (Marcelinho):** Show.  
**Tatiana Nogueira:** É, vai que o Jamin a Jaminai anotando tudo aí para te  
**Renato Filippelli:** E a ideia é a gente,  
**Tatiana Nogueira:** ajudar.  
**Renato Filippelli:** é, a ideia é a gente trazer os insightes ali, compartilhar no rends, no nos  
   
 

### 00:03:26

   
**Tatiana Nogueira:** Top, muito bacana.  
**Renato Filippelli:** próximos.  
**Tatiana Nogueira:** Muito. Vamos começar a dele.  
**Mateus Alcova:** Оп.  
**Tatiana Nogueira:** Quem puxa o board?  
**Renato Filippelli:** Sim.  
**Vinicius Rodrigues:** Posso  
**Tatiana Nogueira:** Marcelinho já conseguiu se situar ou vai se situar aqui?  
**Vinicius Rodrigues:** puxar?  
**Tatiana Nogueira:** Vai se situar aqui, né?  
**Marcelo Rodrigues (Marcelinho):** Mais ou menos. Eu tenho uma dúvida depois que conversar com  
**Tatiana Nogueira:** Bom, a gente vai a gente te coloca na mesma página.  
**Vinicius Rodrigues:** Boa. Bora lá começar por mim, então.  
**Renato Filippelli:** F.  
**Vinicius Rodrigues:** Eh, então, puxei esse esse débito técnico aqui, né, que é para corrigir as vulnerabilidades apontadas ali no low application do S Grab. Eh, temos cerca de cinco ali, tá? Eh, e boa parte, na verdade, quase todas são transitivas, então são em libências transitivas do Spring Boot, então tem que marretar ali, né, fixar uma versão de pet. Eh, tô tô fazendo alguns testes aqui para ver se se o build funciona bem. Eh, mas é isso, logo mais abre o PR. Beleza. Eh, Mari.  
**Renato Filippelli:** Так.  
   
 

### 00:04:46

   
**Mariana Munari Sampaio:** Bom dia. Eu puxei o spike da tarefa do hub. Eu ainda trabalhando nela, não consegui finalizar. Mateus,  
**Aurelio Saraiva:** Ne.  
**Mariana Munari Sampaio:** se você puder me dar uma ajuda depois mais tarde, a hora que eu já tiver avançado mais para mostrar para você também o que eu já consegui fazer. E em paralelo, eu tô atualizando os PRs do 401 ali,  
**Renato Filippelli:** M.  
**Mariana Munari Sampaio:** do erro 401 que tá em code review, conforme os PRs vão subindo, né? Porque eu divido, desculpa, eu dividi ele em vários péss pequenos. Aí em paralelo eu tô fazendo isso também. E é isto.  
**Vinicius Rodrigues:** Boa, Mateus.  
**Mateus Alcova:** Ah, deixa eu ver. A sua tela não tá aparecendo aqui ainda para mim. Eh, apresento. Ah, bom, tem algumas em code review. Eh, o bote do Aurélio tá respondendo legal lá. Eu também tô ajustando conforme ele tá respondendo ali.  
**Aurelio Saraiva:** M.  
**Mateus Alcova:** Eh, mas é legal que emergiou a última PR da parte da da implementação do segmento mesmo nos widgets.  
   
 

### 00:05:57

   
**Mateus Alcova:** Então, desculpa, tá na última PR, né? Aí eu vou vou testar eh mais a fundo também eh integrando em stage e tal. E acho que é isso. Acho que o core já tá tudo em code review. Depois é mais eh documentação, como funciona. Eh, e aí, ô Tad, o que tá indo é mais os page viws, tá? Não é eventos de clique em cada widgate especificamente, tá bom? Eh, tipo, aqueles eventos do Figma, a gente pode ter conversar aqui se a gente implementar mais a fundo.  
**Tatiana Nogueira:** É, vamos marcar, vamos marcar depois quando você tiver todos você me passa,  
**Mateus Alcova:** Eh,  
**Tatiana Nogueira:** porque daí a gente tem que compartilhar lá com a Dani de Dita.  
**Mateus Alcova:** tá. Tá bom.  
**Tatiana Nogueira:** Aí eu preciso entender  
**Mateus Alcova:** Não,  
**Tatiana Nogueira:** direitinho.  
**Mateus Alcova:** mas eu digo os eventos específicos de clique no botão aqui e tal, conforme o Figma, tá? Eh,  
**Tatiana Nogueira:** Uhum.  
**Mateus Alcova:** beleza.  
**Vinicius Rodrigues:** Renato.  
**Tatiana Nogueira:** Desculpa, só uma pergunta, Mateus. Tem muita coisa ainda que falta ou tá?  
   
 

### 00:07:00

   
**Tatiana Nogueira:** É, são esses aí que estão no bard. Só falta esse aí que tá na  
**Mateus Alcova:** É, mas basicamente essas três PRs mesmo,  
**Tatiana Nogueira:** esquerda.  
**Mateus Alcova:** que tá em CV.  
**Tatiana Nogueira:** Tá. Você tá com a expectativa de terminar essa semana ou não?  
**Mateus Alcova:** Sim, sim, sim.  
**Tatiana Nogueira:** Tá boa.  
**Mateus Alcova:** Tá ainda hoje, talvez.  
**Renato Filippelli:** Boa. Eh, a propagação do clan ali, eu tô validando em stagione. Eu achei um um bug, eu mandei uma PR ali, se vocês puderem avaliar. E a ideia é terminar isso na parte da manhã.  
**Vinicius Rodrigues:** Boa. Fechou. Eh, acho que eu passei por todos, né? Mais algum ponto do B, gente? Beleza. Eh, sobre o Não, não sobre o board, né? Mas já falando que o André hoje me procurou para falar sobre a iniciativa de cartões, eh ontem durante a noite eles passaram a adotar o novo recurso lá da  
**Aurelio Saraiva:** C.  
**Vinicius Rodrigues:** Lap, tá? Então eles já fizeram a migração. Hoje pela manhã eles ligaram e já passaram alguns casos ali para validar o fluxo em produção.  
   
 

### 00:08:16

   
**Vinicius Rodrigues:** Então com isso, a gente agora também precisa fazer fazer essa adoção. Aí eu não sei o quanto isso é prioridade, mas são ajustes pontuais, tá? Basicamente a gente vai deixar de escrever em um lugar e passar a escrever em outro em outro ponto do da Low Application.  
**Aurelio Saraiva:** Eles já fizeram toda alteração lá para aquele cred de off tal.  
**Vinicius Rodrigues:** E exato, já fizeram o ajuste.  
**Aurelio Saraiva:** Tá legal. É, eu acho que do nosso lado aqui, se eles mudaram isso, talvez eles eles tiveram que mudar lá no em BSP contract, né? Não sei como é que BSP contract reagia,  
**Renato Filippelli:** mudou.  
**Aurelio Saraiva:** né?  
**Renato Filippelli:** Fizeram uma PR ontem disso  
**Aurelio Saraiva:** Já alterou, né? Então,  
**Renato Filippelli:** já.  
**Aurelio Saraiva:** a nossa implementação simplesmente vai chegar lá e não vai ser reconhecida como cartão.  
**Renato Filippelli:** Isso. Se a gente não fizer o ajuste, na verdade, assim, eh, eu acho que é precisa entender se tem algum ajuste do nosso lado,  
**Aurelio Saraiva:** Não.  
**Renato Filippelli:** Vini, porque em teoria o componente credit card que faz isso, né? Eh, a gente chama o componente de credit card e ele atualiza a LAP com as informações se de fato o cliente aceitou ou não.  
   
 

### 00:09:26

   
**Aurelio Saraiva:** E mas eu acho que tem alguma coisa no proposo lá, tá, Renato? Eh, eu lembro que teve um questionamento que eu tinha feito propos.  
**Vinicius Rodrigues:** Isso não.  
**Aurelio Saraiva:** Não, desculpa. Lá vini explique  
**Vinicius Rodrigues:** Então são são dois são dois atributos que que nós salvamos,  
**Aurelio Saraiva:** aí.  
**Vinicius Rodrigues:** né? Tem a e tem o OPTIN, que também agora tem um campo específico ali nesse novo subrecurso da Lap e tem também a préelegibilidade que a gente resgata da do output da AC.  
**Renato Filippelli:** Boa.  
**Vinicius Rodrigues:** Então são são na verdade são os dois, né? Tanto nós quanto eles que escrevem na  
**Renato Filippelli:** Вот.  
**Vinicius Rodrigues:** lap, você entende que já vale a gente parar para fazer esse ajuste e e se adequar a esse esse comportamento?  
**Tatiana Nogueira:** Qual que é o impacto? Desculpa.  
**Vinicius Rodrigues:** O impacto é que da forma que tá hoje meio que a gente não funciona, né? É, a hoje a gente não tá mais aderente à integração esperada por credit card, então a gente precisa fazer esse ajuste para para voltar a ter uma uma integração  
**Tatiana Nogueira:** Tá. Então é melhor porque eles vão querer que fique igual para subir,  
   
 

### 00:10:28

   
**Vinicius Rodrigues:** funcional.  
**Tatiana Nogueira:** né? Eh,  
**Vinicius Rodrigues:** Exato.  
**Tatiana Nogueira:** que que você despriorizaria?  
**Vinicius Rodrigues:** Então, puxei esse débito técnico aqui, tá? ontem o fim da tarde,  
**Tatiana Nogueira:** Uhum.  
**Vinicius Rodrigues:** então acho que dá para voltar ele para pegá-lo aqui e dar mais prioridades para esse de cartões.  
**Tatiana Nogueira:** Tá bom. Tá bom. Fechada.  
**Aurelio Saraiva:** Tá? Eh,  
**Marcelo Rodrigues (Marcelinho):** Mas se quiser  
**Aurelio Saraiva:** vale só lembrar, tá, que essa alteração que vai ser feita aí, eh,  
**Marcelo Rodrigues (Marcelinho):** Eu  
**Aurelio Saraiva:** ela afeta somente as laparam pela proposta naquele momento após alteração, ou seja, tudo que foi até esse momento, né, gerado, eh, vai chegar lá no final sem cartão, mesmo que a pessoa tenha selecionado cartão, tá? Então, só para a gente estabelecer aqui um baseline de expectativa,  
**Vinicius Rodrigues:** Uhum.  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** não sei se faz sentido, mas eu poderia puxar essa daí.  
**Vinicius Rodrigues:** Perfeito.  
**Marcelo Rodrigues (Marcelinho):** Eu não sei o que que tem mais de prioritário. Ainda não puxei tesque lá porque aí não precisaria te parar aí.  
   
 

### 00:11:29

   
**Vinicius Rodrigues:** Pô, pô, você que sabe. Essa, esse débito técnico aqui, eu tô eu tô avaliando ali se ele faz sentido, porque eu tô com porque eu tô com medo de quebrar alguma coisa na L application, cara, devido à as dependências que precisam ser ajustadas.  
**Renato Filippelli:** F.  
**Vinicius Rodrigues:** Então, inclusive, eu já ia até talvez puxar o Renato, puxar alguém para ver se realmente fazia sentido. Eh, pô, mas se tu quiser, cara, pode tocar essa aí.  
**Marcelo Rodrigues (Marcelinho):** ou se quiser a gente pode inverter. Então você me passa isso daí. Você já tem contexto também de cartões,  
**Vinicius Rodrigues:** О.  
**Marcelo Rodrigues (Marcelinho):** né? Porque isso daí mais dependência.  
**Renato Filippelli:** Eh, o que eu ia sugerir, Marcelinho, a gente tem bastante tema de cross na LAP com dependência e estruturação, reestruturação.  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Renato Filippelli:** Tem alguns temas ali que estão bem eh bem quentes assim, que a gente pode estar travando algum algum time, sabe? Eu sugeri talvez a gente sentar e a gente começar a ver esse esses casos, tá? Não tem gira específico para isso, mas são as dependências que a gente tá tá tendo ali como orquestrador e lap para pra evolução ali da esteira.  
   
 

### 00:12:40

   
**Marcelo Rodrigues (Marcelinho):** Ah, entendi. Tem tem as discussions abertas. Você  
**Renato Filippelli:** É, eu eu criei umas drafts,  
**Marcelo Rodrigues (Marcelinho):** fala,  
**Renato Filippelli:** eh, draft da draft da draft. Então, é bem resumido ali. Acho que a gente pode começar a explorar um pouco mais elas, tá?  
**Marcelo Rodrigues (Marcelinho):** Uhum. Tá  
**Renato Filippelli:** A minha, acho que vale a pena a gente separar o esforço nesse nesse ponto.  
**Marcelo Rodrigues (Marcelinho):** beleza.  
**Renato Filippelli:** E querendo ou não, acho que de segurança é importante, mas  
**Marcelo Rodrigues (Marcelinho):** É, já estamos convivendo, né?  
**Tatiana Nogueira:** Eu te coloquei numa agenda agora,  
**Renato Filippelli:** Eh  
**Tatiana Nogueira:** Renato, com o time de estruturação, reestruturação para de alinhamento. Na verdade, assim, a gente, eu ainda não tá tão claro ali o que que eles estão priorizando e se vai se cruzar com algo de outra squad, enfim. Aí acho que vai ajudar aqui na organização e a gente entender o que que você precisa fazer alguma coisa do nosso  
**Renato Filippelli:** Esse é um tema que estruturação,  
**Tatiana Nogueira:** lado.  
**Renato Filippelli:** fez estruturação, ele a gente tá bem assim em questão técnica, tá assim, em questão de de atuação a gente tá assim, né?  
   
 

### 00:13:47

   
**Tatiana Nogueira:** Isso.  
**Renato Filippelli:** Acho que vai ser bom.  
**Tatiana Nogueira:** Mas eu tô tentando organizar isso, tá? Ah,  
**Renato Filippelli:** Beleza.  
**Tatiana Nogueira:** te coloquei o Ronaldo tá lá, mas eh o Renan não voltou,  
**Renato Filippelli:** Так.  
**Tatiana Nogueira:** né? Então o acho que Marcelin não tá sabendo. Ele fez a cirurgia do joelho, daí ele tá de licença, tá? Eh, era para ele voltar hoje, mas tô achando que vai voltar semana que vem. Então, eh, aí eu coloquei o Renalto tá me ajudando a cobrir daí, Marcelinho, você voltando também vou te envolver mais em algumas coisas, tá?  
**Marcelo Rodrigues (Marcelinho):** Beleza.  
**Tatiana Nogueira:** Eh, e aí acho que a gente só terminou o board, mas daí pro Marcelinho também ficar na mesma página. Ontem a gente eh puxou um refinamento, eh não foi nem refinamento, tá? Foi mais um mapeamento. Eh, então as outras squads estão evoluindo para trazer os outros componentes ali de vistoria, renda, residência e a gente também vai ter que mexer no orquestrador, né? Eh, e a gente não parou para fazer esse mapeamento de tipo o que que a gente precisa fazer e qual que é o esforço disso.  
   
 

### 00:14:45

   
**Tatiana Nogueira:** Então, e tem que tá pronto no final de Q2. Então, a gente começou a fazer esse exercício ontem de mapeamento e aí minha dúvida pro time aqui se a gente precisa puxar outra agenda disso, provavelmente, né? Não deve ter, eu tive que sair antes,  
**Renato Filippelli:** Não  
**Tatiana Nogueira:** provavelmente ontem não deu tempo de mapear tudo ou deu? Como é que vocês evoluíram lá?  
**Renato Filippelli:** piamos  
**Tatiana Nogueira:** Tá, foi mais uma conversa.  
**Marcelo Rodrigues (Marcelinho):** Seria seria o cadastro de steps novos, né, na na esteira,  
**Tatiana Nogueira:** É, talvez assim, ó. Ô Renato tá cheio de coisa.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Tatiana Nogueira:** Marcelinho, se você puder liderar essa frente de mapeamento aqui com o time, acho que seria legal. Eh, aí a linha entre vocês ali, quando vocês acham que é melhor eh se juntar para também não atrapalhar as outras coisas, eh se for melhor segunda, não tem problema, tá? Acho que ainda deve tá em tempo. Ou se vocês falarem: "Não, Tati, é melhor a gente olhar hoje, tô preocupada, deixo na mão de vocês, tá?" Eh, porque daí a ideia, a gente mapeando isso, a gente chama algum uma conversa com Zs ali das outras squads, com Aurélio também, e se se a linha se organiza  
   
 

### 00:15:53

   
**Renato Filippelli:** É, o que a gente conversou ontem é que não tem nada documentado, né? Pelo menos nem Miro, nem nada, né? Talvez isso a gente começar a materializar, fica mais fácil da gente até fazer assim que e continuar o processo. É o que a gente conversou ontem com o Ronaldo.  
**Marcelo Rodrigues (Marcelinho):** aquele de historia, né? fazer aquela historia automática,  
**Renato Filippelli:** É, o acho que assim, na prática a gente precisa entender quando vai criar esses steps e fazer com que o orquestrador, dependendo de uma resposta de política, habilite uma tarefa de usuário, sabe? o Marcelinho evoluir aqueles cenários que a gente tem hoje que acaba descartando, mas agora a gente vai começar a ter eh, e é bom a gente mapear todos os cenários, vamos começar a ter tarefas de usuário.  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Renato Filippelli:** Então,  
**Marcelo Rodrigues (Marcelinho):** Ainda sem refluxo, né?  
**Renato Filippelli:** é  
**Marcelo Rodrigues (Marcelinho):** Refluxo a gente vai tratar no segundo momento ainda, n?  
**Renato Filippelli:** ainda sem refluxo.  
**Marcelo Rodrigues (Marcelinho):** Beleza.  
**Renato Filippelli:** Sim, isso.  
**Marcelo Rodrigues (Marcelinho):** Combinado. Eu anotei aqui para olhar também.  
   
 

### 00:17:06

   
**Marcelo Rodrigues (Marcelinho):** Então essa daí e a questão dos da discussion aberta.  
**Renato Filippelli:** Eh, ali alguns pontos, mas a, eu vou marcar um papo para pra gente, acho que faz mais sentido. Aí a gente coloca  
**Marcelo Rodrigues (Marcelinho):** Ah, boa.  
**Renato Filippelli:** tudo.  
**Marcelo Rodrigues (Marcelinho):** É que eu tinha, eu tô com dúvida até naquela de OTP entender melhor ali como que  
**Renato Filippelli:** É,  
**Marcelo Rodrigues (Marcelinho):** ficou.  
**Renato Filippelli:** OTP a gente tá subindo agora em produção. Em teoria, essa aí já é o o fluxo atual já tá atualizando as informações de de  
**Marcelo Rodrigues (Marcelinho):** Ah, boa.  
**Renato Filippelli:** clim.  
**Marcelo Rodrigues (Marcelinho):** Aí que entend que eu li um histórico lá que tava sendo usada a versão de de person sem pet não precisou de pet da clan. Eu achei estranho só porque tinha visto que tinha perda de dados, né, quando a gente mudava, né,  
**Renato Filippelli:** É, isso foi resolvido.  
**Marcelo Rodrigues (Marcelinho):** se a gente usar.  
**Renato Filippelli:** Se você quiser entrar mais no detalhe, eu consigo te explicar.  
**Marcelo Rodrigues (Marcelinho):** Ah, show. Valeu. Queria só entender mais ou menos como funciona aí para não perder o contexto.  
   
 

### 00:18:03

   
**Renato Filippelli:** Boa.  
**Tatiana Nogueira:** Gente, só mais uma coisa antes da gente terminar. Eh, ô Vini, esse essa não sei nem como que a gente chama, essa história que você vai puxar de cartões, você tem noção de esforço ou não?  
**Vinicius Rodrigues:** Tenho eh ela são são a gente vai ter que alterar dois serviços, tá? Que é o auto low e o proposal, mas são ajustes pontuais, tá? Então, acredito que hoje até o fim da tarde já esteja com os perros mergiados ali.  
**Tatiana Nogueira:** Ah, tá bom. Tá, porque eu acabei de receber, acabei, não recebi uma mensagem do Ronaldo que eu só tô vendo agora que parece que eles querem rolar cartões hoje. Eh, mas aí qualquer coisa a gente liga amanhã, daí a gente testa com calma. Eu só vou alinhar a eh com a Gabi se é pra gente ligar também, mas talvez seja melhor a gente ligar na segunda. Deixa eles ligarem primeiro, a gente vê que deu certo, sei lá, e aí a gente liga na segunda, o que que vocês acham? Tá bom? Então, vou alinhar pra gente, pra gente ligar na segunda. Eh, e aí na dele, na segunda eu confirmo com vocês antes de pra gente ligar, tá bom?  
   
 

### 00:19:11

   
**Renato Filippelli:** É, o importante é toda alteração de cartão eles serem responsáveis, independente da esteira. Acho que talvez eles avaliaram os impactos para isso, né? Porque se a gente for reativo nesse momento, a gente vai perder o time, no meu ponto de vista. Acho que tudo bem nessa a gente puxar, mas nos próximos ter que tá mapeado deles que tem duas esteiras rodando, né?  
**Tatiana Nogueira:** É, eu tô preocupada com isso, né? Tudo bem.  
**Marcelo Rodrigues (Marcelinho):** A gente já teve leads com cartões entrando ou a gente nunca ligou cartões na  
**Tatiana Nogueira:** Tudo bem que teve,  
**Marcelo Rodrigues (Marcelinho):** estan?  
**Tatiana Nogueira:** tiveram dois que daí são funcionários.  
**Renato Filippelli:** Não, mas a gente não ligou na espera nova não.  
**Tatiana Nogueira:** Ah, na nossa não. Na nossa não.  
**Marcelo Rodrigues (Marcelinho):** Nossa.  
**Tatiana Nogueira:** É na a gente não ligou na nossa. A gente só testou, tá? Beleza, fechado, gente. Eh, aí, Marcelinho, eh, quiser baixar algum outro papo. Minha agenda tá meio caótica, mas a gente dá um jeitinho, vai falando assim que qualquer coisa, mas acho que deu para dar um geralzão aqui, né?  
**Marcelo Rodrigues (Marcelinho):** Sim. É,  
**Tatiana Nogueira:** Tá bom.  
**Marcelo Rodrigues (Marcelinho):** não consegui ver o entendi o  
**Tatiana Nogueira:** Eu te marquei também na trad lá do da nossa squad do da planning da  
**Marcelo Rodrigues (Marcelinho):** ponto.  
**Tatiana Nogueira:** semana,  
**Marcelo Rodrigues (Marcelinho):** Ah, show. Obrigado.  
**Tatiana Nogueira:** tá bom?  
**Marcelo Rodrigues (Marcelinho):** Então, o foco agora é essa questão da dos componentes aí que estão voltando, que a gente vai ter que reconectar e ver as discussions em aberto, né,  
**Tatiana Nogueira:** É, acho que é a gente ficar mais seguro do que que precisa fazer também,  
**Marcelo Rodrigues (Marcelinho):** também.  
**Tatiana Nogueira:** mas eh falando ali de roadmap, né, a gente tem a parte do Mateus que tá terminando os eventos e a hub, né, da gente já começar aí evoluindo na hub. Cartões eu tô considerando concluído, já divulguei para todo mundo. Fechou, gente. Bom dia aí. Ciao. Ciao.  
**Vinicius Rodrigues:** Bom dia.  
**Marcelo Rodrigues (Marcelinho):** Ciao Co?  
**Renato Filippelli:** Ja.  
**Vinicius Rodrigues:** Até mais.  
**Mateus Alcova:** Valeu,  
**Vinicius Rodrigues:** Ne.  
   
 

### A transcrição foi encerrada após 00:20:58

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr