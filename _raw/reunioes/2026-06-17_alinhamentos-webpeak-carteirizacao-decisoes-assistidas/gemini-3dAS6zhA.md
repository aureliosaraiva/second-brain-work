# ð Observações  

 jun. 17, 2026

## Alinhamentos WebPeak: Carteirização Decisões Assistidas

convidado <marcos.custodio@webpeak.com.br> <thairinck.silva@webpeak.com.br> [Mônica De Paula](mailto:monica.depaula@webpeak.com.br) [Natasha Barros](mailto:natasha.barros@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Ana Brun](mailto:ana.brun@creditas.com.br)

Anexos [Alinhamentos WebPeak: Carteirização Decisões Assistidas](https://calendar.google.com/calendar/event?eid=MDdkaWNnaWxoaDRuZG5wYTlma3FhZW44dmMgdHVsaW8uZnJlaXRhc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?usp=drive_web&tab=t.lqdz5lk4pfth) [Gravação](https://drive.google.com/file/d/1nALkCdti1BkJ9CDJEFDUbEhWo_hSLrVL/view?usp=drive_web) 

  
  

### Resumo

Reunião de alinhamento com foco na implementação de tarefas no Zoho para escalabilidade e processos operacionais.  
  
**Escopo e Estrutura Técnica**  
Definiu-se a criação de um módulo customizado no Zoho CRM para gerenciar tarefas de formalização de Auto Equity separadamente das oportunidades comerciais. A nova estrutura permitirá métricas de produtividade e controle de carga de trabalho.  
  
**Modelo de Distribuição Definido**  
Adotou-se o modelo de distribuição de tarefas via Round Robin para assegurar uma implementação rápida e eficiente. Esta abordagem inicial prioriza a estabilidade operacional frente às variações de turno dos analistas.  
  
**Cronograma e Prazos Críticos**  
A implementação deve estar concluída até agosto para suportar o crescimento esperado no volume de tarefas do terceiro trimestre. O projeto requer definições rápidas das regras de negócio para viabilizar a operação.

  
  

### Próximas etapas

  - \[O grupo\] Simular integração de tarefas: Realizar um teste prático enviando um exemplo de negócio via API para entender a estrutura de vínculos e proprietários no CRM.
  - \[O grupo\] Definir regras de negócio: Mapear as prioridades de tarefas e estratégias de distribuição para garantir que o desenvolvimento da ferramenta seja eficiente e finalizado em uma única rodada de implementação.
  - \[Thairinck Silva\] Enviar exemplos Postman: Compartilhar exemplos de chamadas API via Postman para auxiliar a equipe técnica na configuração da integração.
  - \[O grupo\] Implementar caracterização no CRM: Construir o módulo de atividades e configurar as regras de distribuição de tarefas no Zoho CRM para atender a demanda de formalização do Auto Equity.
  - \[Thairinck Silva\] Compartilhar documentação: Compartilhar com a equipe toda a documentação das APIs e as informações necessárias para os testes.
  - \[Andre Da Silva Cardoso, Nauan\] Avaliar esforço: Entender o esforço necessário para o envio de tarefas.
  - \[Dalton Concencio, Natasha Barros, Paula Carolina Silva\] Revisar regras: Revisar e atualizar o documento de regras de atribuição considerando as sugestões apresentadas.
  - \[Marcos Custódio\] Formalizar ticket: Enviar ticket formalizando a criação do módulo e da regra de atribuição.
  - \[Tulio Coelho Lemos Freitas\] Agendar reunião: Agendar reunião de acompanhamento para a próxima semana.

  
  

### Detalhes

  - **Introduções e Contextualização do Projeto**: Tulio Coelho Lemos Freitas dá início à reunião, recebendo os participantes e introduzindo o objetivo do encontro: implementar a caracterização de tarefas para o time de formalização de Auto Equity ([00:00:00](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.boecqjqtdcw8)). É destacado que o time atual, composto por profissionais como Naionara Ramos De Maceda, Dalton Concencio e Paula Carolina Silva, precisa familiarizar-se com a plataforma, uma vez que a solução atual de operações, usada em uma fase de POC, permite que analistas atribuam tarefas a si mesmos livremente, o que não é sustentável para o escalonamento esperado ([00:01:58](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.tnxvlzggvie4)).
  - **Definição de Escopo e Diferenciação de Entidades**: Tulio Coelho Lemos Freitas explica que a nova demanda foca em tarefas internas às propostas, como vistoria, análise de documentos e biometria, diferenciando-se do projeto anterior que lidava com a proposta como um todo ([00:02:57](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.q59svtxlb5lw)). Aurelio Saraiva reforça a necessidade técnica de separar a entidade "oportunidade" (comercial) das "tarefas" de formalização, garantindo que equipes distintas operem as validações de fraude e vistoria, evitando conflitos de interesse ([00:06:29](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.ghgkxzizyiz5)).
  - **Desafios na Distribuição de Tarefas**: Dalton Concencio expressa preocupação sobre a distribuição, pontuando que tarefas de uma mesma proposta devem, preferencialmente, ser encaminhadas ao mesmo analista para assegurar consistência na tomada de decisão ([00:17:33](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.azg8a3fgi9g7)). Aurelio Saraiva esclarece que a lógica interna do fluxo de trabalho pode cancelar automaticamente tarefas paralelas caso um cliente seja rejeitado em uma etapa inicial, o que mitiga o risco de decisões conflitantes entre diferentes operadores ([00:18:43](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.vp2zcxxtcfe5)) ([00:22:02](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.b0jpresddkte)).
  - **Estrutura Técnica no Zoho CRM**: Marcos Custódio demonstra a estrutura atual no Zoho e confirma a viabilidade de criar um módulo customizado para estas novas atividades. Ficou definido que este módulo conterá campos essenciais como horário de criação, modificação, proprietário, nome da tarefa e status, viabilizando a geração de métricas de produtividade e controle de carga de trabalho para o time de gestão ([00:11:46](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.1ls3gk5koc1u)) ([00:24:56](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.sd6msmnz942l)).
  - **Definição do Modelo de Distribuição (Push vs. Pull)**: A discussão aborda os modelos de "empurrada" (sistema distribui automaticamente) e "puxada" (usuário seleciona a próxima tarefa da lista) ([00:16:47](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.gwat4ug8k11m)) ([00:43:41](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.6iuihzu1ppcd)). Aurelio Saraiva e Tulio Coelho Lemos Freitas avaliam que, embora a "empurrada" seja um objetivo, o modelo de "puxada" é mais aderente à realidade operacional atual, lidando melhor com as variações de turno e a disponibilidade dos analistas, sendo, portanto, a abordagem inicial preferencial ([00:32:29](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.2x4nlocgigy2)) ([00:43:41](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.6iuihzu1ppcd)).
  - **Planejamento de Implementação e Regras de Negócio**: Paula Carolina Silva e Dalton Concencio propõem analisar o modelo ideal de priorização, considerando critérios como scores de clientes, regiões ou fontes dos leads, enquanto Andre Da Silva Cardoso enfatiza a importância de definir uma lógica consistente desde o início para evitar retrabalho ([00:29:06](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.7utz79m2mfh8)). Foi decidido adotar uma regra básica de "Round Robin" (distribuição equilibrada) como ponto de partida para garantir uma implementação rápida e eficiente ([00:26:45](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.vpkjsq1iqg8b)) ([00:31:21](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.5pqcltptcy1w)).
  - **Cronograma e Urgência do Projeto**: Aurelio Saraiva alerta que a expansão de leads prevista para o Q3, que inicia em julho, elevará significativamente o volume de tarefas, projetando um crescimento de 1% para 30-50% de abrangência na esteira. Diante disso, a implementação deve estar operacional no máximo até o início de agosto, tornando a definição das regras de negócio uma prioridade crítica ([00:34:42](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.e7m2gpxid8qv)) ([00:36:17](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.10b9xb3f7vty)).
  - **Próximos Passos e Ações Imediatas**: Tulio Coelho Lemos Freitas estabelece que Thairinck Silva compartilhará a documentação técnica e exemplos de Postman com a equipe técnica. O time de negócios (Dalton Concencio, Natasha Barros e Paula Carolina Silva) ficará responsável por revisar as regras de distribuição, enquanto o time de engenharia iniciará os testes de integração com o novo módulo do Zoho, com um novo ponto de contato agendado para a semana seguinte para monitorar o progresso ([00:33:42](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.293q3ifznddw)) ([00:39:15](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?ouid=108913238464406425154#heading=h.prrrtdvwyefy)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=I-Txc0m-yIN3kRgLebRbDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 17, 2026

## Alinhamentos WebPeak: Carteirização Decisões Assistidas - Transcrição

### 00:00:00

  

**Naionara Ramos De Maceda:** Olá, boa tarde.

**Mônica De Paula:** Oi, boa tarde. Tudo bom?

**Naionara Ramos De Maceda:** Tudo bem com

**Mônica De Paula:** Tudo certo, pessoal? Deve estar entrando aí.

**Naionara Ramos De Maceda:** você?

**Mônica De Paula:** Oi, André,

**Andre Da Silva Cardoso:** Tudo bem?

**Mônica De Paula:** boa tarde.

**Andre Da Silva Cardoso:** Desculpa, Mônica. Acabei me atrasando aqui. Perdão.

**Mônica De Paula:** Imagina.

**Andre Da Silva Cardoso:** Oi, Nai. Tudo bem?

**Naionara Ramos De Maceda:** Oi, André, boa tarde. Tudo bem com você?

**Andre Da Silva Cardoso:** Boa tarde. Tranquilo

**Dalton Concencio:** Boa tarde,

**Andre Da Silva Cardoso:** também.

**Dalton Concencio:** gente.

**Mônica De Paula:** Oi, boa

**Naionara Ramos De Maceda:** Boa tarde,

**Mônica De Paula:** tarde. Ô Aurélio,

**Aurelio Saraiva:** E aí,

**Mônica De Paula:** tudo bom?

**Aurelio Saraiva:** pessoal, tudo bom,

**Andre Da Silva Cardoso:** Aurélio,

**Mônica De Paula:** Tudo bom.

**Aurelio Saraiva:** Mônica?

**Andre Da Silva Cardoso:** tudo bom?

**Mônica De Paula:** Bastante tempo já,

**Dalton Concencio:** Чи M.

  
  

### 00:00:51

  

**Mônica De Paula:** hein?

**Andre Da Silva Cardoso:** Tá bom.

**Mônica De Paula:** Oi, Marlon.

**Aurelio Saraiva:** Acho que é quase um ano

**Mônica De Paula:** É,

**Aurelio Saraiva:** já.

**Mônica De Paula:** então vamos pro pra próxima, né? Próximos desafios.

**Tulio Coelho Lemos Freitas:** Boa

**Mônica De Paula:** Oi,

**Andre Da Silva Cardoso:** Boa tarde,

**Mônica De Paula:** boa tarde.

**Andre Da Silva Cardoso:** Mm.

**Tulio Coelho Lemos Freitas:** tarde.

**Mônica De Paula:** Marcos deve est entrando aí também. Tô dando um ping também no Ty. Para ele entrar.

**Tulio Coelho Lemos Freitas:** Tá bom.

**Mônica De Paula:** Vamos falando nele aí.

**Tulio Coelho Lemos Freitas:** Yeah.

**Mônica De Paula:** E aí, Marcos?

**Marcos Custódio:** Boa tarde. Tudo bom? Beleza.

**Mônica De Paula:** Eh, Mar precisa dar um

**Marcos Custódio:** Não, chama ele lá. A gente pode começar já. É isso aí. Podemos, pessoal, quando quiserem, tá?

**Tulio Coelho Lemos Freitas:** Tá bom. Eh,

**Andre Da Silva Cardoso:** Eu ia perguntar se

**Tulio Coelho Lemos Freitas:** primeiramente você ia falar, André, pode

**Andre Da Silva Cardoso:** dava para esperar mais uns dois minutinhos só até o Kauan chegar,

  
  

### 00:01:58

  

**Marcos Custódio:** Ah, claro.

**Andre Da Silva Cardoso:** mas não, eu acho que não precisa não. A Nai tá aqui e o Aurélio tá aqui.

**Marcos Custódio:** Так.

**Andre Da Silva Cardoso:** Eu acho que qualquer coisa a gente também tem o o transcriptão.

**Tulio Coelho Lemos Freitas:** Boa. Beleza. Eh, seguinte, vamos lá. A gente teve uma primeira conversa semana passada, eu, André e a Mônica. E aí agora a gente trouxe algumas pessoas eh novas aqui, né? O Aurélio já conhece pessoal da PIC, o Marcos também já tive contato com eles. A Na é do nosso time de engenharia, o Marlon, eh, olha, sempre olhou aí pr pra parte da Azor, participou da implementação no final do ano passado. O Dalton é do time de auto eh auto equity e a Paula também. E trouxemos eles aqui para eles já irem se familiarizando com com a plataforma. Seguinte,

**Marcos Custódio:** Угуm.

**Tulio Coelho Lemos Freitas:** a gente tem uma demanda eh que é a de carterização de tarefas. A gente já deu um overview paraa Mônica, mas agora que temos mais pessoas aqui.

  
  

### 00:02:57

  

**Tulio Coelho Lemos Freitas:** Eh, que basicamente a gente tem dentro a, vamos falar de escopo aqui, né? A gente tá falando de autoequity e nesse momento a gente tá falando de do time de formalização, tá? Eh, e aí o time de formalização de autoequity, ele tem algumas tarefas que eles precisam executar. Exemplo, eles têm tarefas de vistoria, eles têm tarefas de análise de documento, de bibliometria, etc. Eh, e aí, atualmente, a solução que está desenhada dentro do nosso portal de operações, ela não tem uma caracterização, ou seja, eh, cada um pode atribuir a tarefa a si mesmo a qualquer momento. Porque para eh a fins de de POC, né,

**Marcos Custódio:** Угуm.

**Tulio Coelho Lemos Freitas:** de um projeto que tá começando agora, parece fazer sentido, mas se a gente pensa em escalar e aumentar o número de de analistas usando essa ferramenta de decisões assistidas, eh a gente precisa ter uma caracterização para os analistas. Por isso a gente eh chamou vocês da web, Mônica, Marcos, acho que o Tyrik, não sei se ele já tá aqui, acho que tá, né? Eh, para que vocês nos ajudem a fazer algo bem similar ao que a gente fez no final do ano passado, que é fazer uma carterização, diferentemente da carterização que a gente fez lá no final do ano passado junto com a Luía.

  
  

### 00:04:20

  

**Marcos Custódio:** É o contrário agora, né?

**Tulio Coelho Lemos Freitas:** É,

**Marcos Custódio:** Vai ser o contrário,

**Tulio Coelho Lemos Freitas:** a gente tinha a caracterização de proposta,

**Marcos Custódio:** né?

**Tulio Coelho Lemos Freitas:** a proposta como um todo. Agora a gente tá falando de tarefas que estão dentro da proposta,

**Marcos Custódio:** Uhum.

**Tulio Coelho Lemos Freitas:** né?

**Marcos Custódio:** Uhum.

**Tulio Coelho Lemos Freitas:** Entendeu? Eh, e aí a

**Marcos Custódio:** Угу.

**Mônica De Paula:** E aí são aquelas tarefas atreladas às etapas,

**Tulio Coelho Lemos Freitas:** gente

**Mônica De Paula:** né? Então cada etapa pode ter um conjunto de tarefa diferente, certo?

**Aurelio Saraiva:** Так.

**Tulio Coelho Lemos Freitas:** acredito que sim.

**Mônica De Paula:** Bele. Yeah.

**Tulio Coelho Lemos Freitas:** Aí a gente precisa, obviamente, a a Paulo, Dalton aqui vão dar mais contexto sobre isso.

**Marcos Custódio:** Угуm.

**Tulio Coelho Lemos Freitas:** Eh, mas então assim, só finalizando o meu overview. Então, no final das contas, o que a gente vai precisar é o seguinte. Eh, nós aqui da Creditas vamos ter que enviar as tarefas para Zorro, assim como a gente envia o ID da Lap, né, as propostas que a gente fez lá no final do ano passado.

  
  

### 00:05:09

  

**Tulio Coelho Lemos Freitas:** Agora a gente vai virar as tarefas para que dentro da Zorro eh seja feita o o cadastro da dos analistas, né, que vão atender eh o cadastro das filas, né, que vão determinar qual analista atende determinada fila e as regras, assim por diante para fazer o MET com essas tarefas e assim eh o portal de operações poder consumir isso e exibir, né, num front end da nossa solução. Então esse é o 360. Eh, aí assim, a gente pode começar aqui talvez eh falando do envio das tarefas, de como que a gente pode enviar essas tarefas, uma parte mais técnica e num segundo momento a gente trazer o time de eh de Autoe para falar um pouco das regras e tirar algumas dúvidas, entender um pouco mais do contexto da ZRA. Gorelo.

**Aurelio Saraiva:** Eh, particularmente, eu tô menos preocupado com as regras, tá? E e talvez muito mais em, eu acho que em garantir que a eh que o time da Webpic entenda os conceitos, né, para saber como que a gente vai organizar isso da Zor CRM,

**Marcos Custódio:** Угуm.

**Aurelio Saraiva:** sabe? Eu acho que esse que tá o maior desafio aqui, tá? Eu vou compartilhar aqui eh um par branco só para desenhar e aí começar pra gente interagir aqui para explicar alguma algumas coisas, tá?

  
  

### 00:06:29

  

**Aurelio Saraiva:** E aí a gente já pega o gancho aí de como é que foi feito eh anteriormente, tá? Lá eh vamos lá. Eu tenho aqui, tá? Como a gente fez a integração lá da do projeto anterior, eu tenho uma proposta, tá? que na verdade aqui eu tenho eh long, tá? Que é o que vocês têm ali, tá? Então, basicamente hoje dentro da da Zorro, tá? Lá pro projeto inicial, isso é uma continuação do projeto inicial, tá? Então, é importante ver entender essas as particularidades aqui, tá? Eu tenho cada um desses daqui, tá? Eh, é o que a gente criou lá dentro, aí me corrijam, tá? que é o a entidade oportunidade, né?

**Marcos Custódio:** OK, perfeito.

**Aurelio Saraiva:** É isso,

**Marcos Custódio:** É isso o que o Mocelin iniciou.

**Aurelio Saraiva:** né?

**Marcos Custódio:** É isso aí, oportunidade.

**Aurelio Saraiva:** Isso. Oportunidade. OK. Então, beleza. Só pra gente falar a mesma língua aqui, tá?

  
  

### 00:07:29

  

**Aurelio Saraiva:** Então, a gente criou uma oportunidade lá que representa eh representa uma uma proposta inteira nossa aqui, uma jornada, tá? E aí a gente tem um processo de distribuição, né, dessa dessas propostas com as regras lá de autofim, tá? Eh, esse é um modelo. A gente vai fazer isso também por novo projeto aqui de autoect, mas eu acho que talvez seja um outro papo, tá? Que aí eh a gente deve integrar um novo produto aqui dentro de CRM usando o mesmo conceito. Mas o ponto ali de de tarefa que o T comentou, tá? Vamos lá pro para tarefas. Botar aqui, separar. Eh, cada proposta dessa, tá? A gente tem eh uma tarefa, né, que pode ser um processo manual que alguma pessoa interna, tá? Então, eu tenho aqui endereço, né? Vamos supor, botou endereço, não, né? Eh, validação de endereço, tá? de endereço, tá? Eh, eu posso ter outra tarefa aqui que é, sei lá, valiação de fraude, tá? Porque algo, nossa política nãoctou, eu posso ter uma outra tarefa que é eh deixa eu ver historias, tá?

  
  

### 00:08:58

  

**Aurelio Saraiva:** Então assim, cada eh cada proposta aqui, tá, ela tem ela pode ter n tarefas dentro do processo, tá? Então aqui essa aqui não tem vistoria, né? Ah, essa aqui não tem endereço, tá? Então eu tenho uma lista de várias tarefas. as pessoas que fazem eh a avaliação dessas tarefas não é a mesma pessoa que analisa essa proposta aqui inteira, tá? Porque nessa proposta aqui, tá, de oportunidade, é um vendedor, né, ou seja, uma pessoa de comercial. Essas tarefas aqui, elas são análises de que a gente chama de formalização, que são processo de fraude. Ou seja, né, se for a mesma pessoa fazendo a venda e análise de fraude, eu tenho conflito de interesse. Então, a gente tem dois dois processos de eh dois times diferentes, tá? O time de comercial tá focado com cliente e um time de eh de tarefa, né? Ele tá olhando para essas tarefas aqui, né? Que são alguma coisa que os nossos motores, né, não conseguiram validar. Então, a gente roda validação automática, né? A gente tem birôs, né, para verificar fraude, verificar vistoria, verificar endereço, né?

  
  

### 00:10:16

  

**Aurelio Saraiva:** Mas ocorre que algumas situações, né? Eh, essas validações caem numa num cenário de inconclusão, tá? onde eu não consigo nem aprovar nem rejeitar. Quando isso acontece, eu tenho que transbordar essa essa esse processo para um humano que ele vai lá olhar o endereço da pessoa, pega o comprovante, compara algumas coisas e e ele mesmo vai marcar como aprovado ou rejeitado essa essa atividade, tá? E aí, né, eh, eu tenho um bucket, tá? eh um bucket de eh várias tarefas de várias propostas diferente que eu precisaria mandar isso talvez para Zorro, né? E lá dentro da Zorro a gente fazer distribuição dessas tarefas para cada pessoa eh dentro de um time específico, tá? E aqui eu posso ter uma tarefa eh por exemplo, eu tenho uma proposta aqui, tá? Eh, com três tarefas. Cada tarefa aqui pode ir para uma pessoa diferente. Eu posso ter um time especializado em endereço, outro time especializado em fraude e outro especializado em vistoria, né? Ou eu posso ter regras também que uma única pessoa, né, possa fazer validação das três ao mesmo tempo, né? Então, eh, eu queria trazer esse ponto aqui para trazer o o onde que entra a proposta, né, a oportunidade e o que que a gente tá chamando de tarefas aqui, né, pra gente entender e conseguir debater aqui, né,

  
  

### 00:11:46

  

**Aurelio Saraiva:** como que isso se organizaria dentro da da Sor CRM, né?

**Marcos Custódio:** Tá certo. Tá certo. Perfeito. Eu posso compartilhar minha tela talvez aqui na conta do CRM,

**Aurelio Saraiva:** Claro, claro.

**Marcos Custódio:** ó. Aí eu tô na conta de vocês, eu vou, por favor, vocês me guiem para ver se eu tô no local exato aqui. Mas se eu não me engano, é esse módulo aqui, ó. Tô compartilhando agora, tá certo? E ele tem os vínculos ali basicamente no contato e na garantia, que são módulos, um padrão e um personalizado, que assim, gente, no final do dia, mesma coisa, OK?

**Aurelio Saraiva:** M.

**Marcos Custódio:** E dentro de todos os registros do CRM vocês têm essas atividades, né? Inclusive atividade tarefas.

**Aurelio Saraiva:** Угуm.

**Marcos Custódio:** Aí a atividade tarefas, ela tem um layout também que pode ser manipulado, OK? Eh, a gente poderia eh atribuir os grupos. Aí a gente só precisa depois pensar lá a melhor maneira da atribuição dos dos grupos para as tarefas, tá? Mas eu posso entrar com esse registro que é o o os itens das tarefas agrupados para quem deve atender.

  
  

### 00:13:04

  

**Marcos Custódio:** Beleza? Essa vocês que vão criar essas tarefas aqui, tem um end point lá, tranquilo? Eh, atribui um proprietário hoje. É o que vocês fazem lá. Vocês atribuem lá um proprietário, né? Aqui a gente vai falar de um de um outro ID, né? que é o LAR ID, que é o ID da atribuição. Eh, deixa eu duplicar aqui aí nesse meu exemplo o tasks aqui, OK? Mas poderia ser qualquer módulo,

**Aurelio Saraiva:** M.

**Marcos Custódio:** seja padrão ou seja um módulo personalizado. Não, não, não muda, né? Eh, aqui eu posso

**Andre Da Silva Cardoso:** Então eu posso ter, desculpa, só para aproveitar o ponto específico,

**Marcos Custódio:** escrito.

**Andre Da Silva Cardoso:** eu posso ter uma oportunidade para um consultor e uma tesque para outro, não é um problema.

**Marcos Custódio:** Não, não é um problema. Não é um problema.

**Andre Da Silva Cardoso:** Obrigado.

**Marcos Custódio:** Aí aqui vai ser o proprietário da tarefa, OK? Da tarefa. Eh, os critérios de de entrada do registro e da assinatura, né? Aí, Orel, tipo, como que você vai mandar lá? você manda um um um algum dos critérios que estão que estão no seu payload,

  
  

### 00:14:17

  

**Aurelio Saraiva:** Угуm.

**Marcos Custódio:** eles vão estar refletidos aqui no layout, beleza? E, pô, vou vou colocar aqui que, sei lá, o status é que isso aqui eu tenho certeza, tá? É o concluído. Eu vou dar um match aqui com um determinado usuário.

**Aurelio Saraiva:** Угу.

**Marcos Custódio:** Tô chumbando um cara, tá? Tudo vai cair para uma pessoa. Uma, se eu não me engano, cabem mais aqui. É isso. Uma ou mais pessoas aqui. Hing hobbing, tá? Eh, aqui é um critério também do usuário, né? Então, para esse grupo de tarefas, eu atendo aos usuários que têm esse determinado grupo. Aqui essas informações que são do layout do usuário,

**Aurelio Saraiva:** Perfetto.

**Marcos Custódio:** OK? Aí atendeu esses critérios, ele vai distribuindo. Aí tem, eu não vou criar a primeira aqui, mas vocês podem fazer tipo 25 variações dentro de uma regra.

**Aurelio Saraiva:** Perfeito. Então, eh, se eu entendi, eh,

**Andre Da Silva Cardoso:** Era

**Aurelio Saraiva:** o processo também de distribuição, ele vai funcionar igual o do a da proposta.

  
  

### 00:15:35

  

**Marcos Custódio:** Exatamente. Exatamente.

**Andre Da Silva Cardoso:** isso que eu ia perguntar,

**Marcos Custódio:** Só que, ó,

**Andre Da Silva Cardoso:** porque aí você tá setando a pessoa diretamente.

**Marcos Custódio:** hoje é diferente. É hoje.

**Andre Da Silva Cardoso:** A pessoa conseguiria ver isso numa lista e puxar.

**Marcos Custódio:** Sim, sim, sim, sim. Ó, aí deixa só para para vocês. Hoje na hora que eu acessei aqui, ó, vocês viram que não tinha nada, né? Eu criei lá o teste que eu já deletei aqui, ó. Teste sem critério de um módulo hoje que se vocês olharem aqui, ó, entre tarefas aqui, ó, usa-se já essas tarefas, OK? Eu tô falando apenas vocês vincularem tarefas dentro de da da dos registos que estão dentro daquele daquele determinado item, ó. Não é o mesmo lá, talvez o fluxo lá do do Mcelin que a gente tava mostrando aqui,

**Aurelio Saraiva:** Mhm.

**Marcos Custódio:** mas as tarefas hoje já são utilizadas, né? Só que hoje é diferente, ó. Eh, hoje o sistema ele diz quem é o usuário, a aplicação Creditas, OK? Ela tá mandando aqui para um ID de um proprietário, OK? Aqui, quando eu olho para essa regra de assinatura, é Azorro define quem é e vocês consomem, OK?

  
  

### 00:16:47

  

**Aurelio Saraiva:** Isso é esse esse esse mesmo processo, tá? Aí a gente teria os dois modelos também. É que eu acho que a gente não chegou a implementar todos eles, né?

**Marcos Custódio:** Então,

**Aurelio Saraiva:** Mas eu tenho um modelo onde Azorro impur tarefa, né, eh, dado alguns critérios para um grupo de pessoa e usuários específicos, né, e eu poderia ter o outro modelo que é que é que a gente chama de puxada,

**Tulio Coelho Lemos Freitas:** que é a puxada,

**Aurelio Saraiva:** né? Ou seja,

**Tulio Coelho Lemos Freitas:** né?

**Aurelio Saraiva:** né, eh, me dá a minha próxima tarefa, ou seja, pego uma que tá na lista ordenada lá, né,

**Marcos Custódio:** que aí é o modelo da L aí que trabalhou lá com o com o Mocelin.

**Aurelio Saraiva:** e isso

**Marcos Custódio:** É esse esse é o fluxo, né?

**Tulio Coelho Lemos Freitas:** Isso. A gente hoje hoje o que existe é o modelo puxado,

**Marcos Custódio:** Hoje é

**Tulio Coelho Lemos Freitas:** que é segundo que o Aurélio falou, tem uma lista ou na lista quando clica ele se ele puxa. É, mas aí aí vai depender,

**Marcos Custódio:** aí.

  
  

### 00:17:33

  

**Tulio Coelho Lemos Freitas:** né, da autopaula aqui na taxa, é, de qual seria a regra que a gente vai determinar pr pra auto equity aqui, se vai ser nesse modelo de puxada ou de empurrada.

**Marcos Custódio:** Mas isso,

**Tulio Coelho Lemos Freitas:** M.

**Marcos Custódio:** esse é um ponto. Esse daí é um ponto. OK. Eh, todos precisam ter usuários, tá, dentro do do CRM para que isso funcione, né? Então, de ambas as formas a gente consegue, eu vou direcionando aqui na tela aí, Dalton.

**Dalton Concencio:** Eu ia complementar que independente de ser puxada ou empurrada, isso para nós não faria muita diferença, né? Porque o ideal é chegar na pessoa analista sem ela ficar escolhendo o que vai pegar, né? Mas sim ser de um modo aleatório. Mas o que é ainda mais importante é que no conjunto de tarefas que seja paraa mesma solicitação, eh, isso ou precisa ser encaminhado paraa mesma pessoa concluir todas, né? Porque se for encaminhado para pessoas diferentes, a decisão precisa ser no mesmo tempo, né? Porque a pessoa pode vir, por exemplo, com residência para fazer e vistoria para fazer. E e hoje a gente tem um fluxo específico, né?

  
  

### 00:18:43

  

**Dalton Concencio:** Ela passa primeiro pela vistoria, depois vai para eh residência, mas pensando que isso venha no mesmo tempo, a pessoa pode ser negada em um e não na outra. E se ela estiver com pessoas diferente, pode ser um pouco complicado conforme essa decisão for concluída, né? E principalmente se for uma situação que a gente tá recusando por fraude, porque de repente eh a pessoa pode tá OK com comprovante de residência, mas o documento de identidade tá fraudado. Então esse é o é o principal cuidado que a gente eh avaliou do que foi proposto, porque o restante acredito que tá na estrutura que a gente entende que é a lógica mesmo. Só esse ponto de de qual tarefa que vai para quem que precisa, a princípio ser dessa forma, né? porque poderia causar algum tipo de confusão no fluxo da tomada de decisão.

**Aurelio Saraiva:** Tá? Ô, ó, Dalton, acho que nesse ponto aí a gente resolve internamente, tá? Eh, isso tá, por exemplo, dentro do do nosso fluxo, né? Ou seja, se eu tiver três tarefas a habilitada ali em uma delas e e uma e a primeira que foi feito a análise e o cliente já foi rejeitado, as outras duas tarefas automaticamente são canceladas e não existe mais possibilidade de distribuição, tá?

  
  

### 00:19:57

  

**Aurelio Saraiva:** Então, eh, isso a gente resolve internamente dentro do fluxo, né? Até porque, né, eh, diferente da da esteira atual que às vezes chega eh três, quatro tarefas de uma vez só, aqui, ela pode chegar em tempos diferente. pode chegar de manhã, o cliente pode uma e pode chegar uma tarefa de manhã, pode chegar uma tarefa à tarde, pode chegar uma tarefa daqui a dois dias, né, de forma de diferente, por causa que o modelo de distribuição de orquestação, né, não eh é um pouco mais dinâmico que o que o atual, né, mas eu acho que vale esse ponto aí, né, se a gente tem muitas tarefas que foram abertas, né, eh pro mesmo mesma proposta, né, já poderia pegar elas e distribuir pra mesma pessoa, né, se eu se eu tenho três tarefas abertas

**Dalton Concencio:** Isso é porque se a conclusão for assim, né? A hora eu concluo um de manhã e hora de tarde,

**Andre Da Silva Cardoso:** Ja.

**Aurelio Saraiva:** Угуm.

**Dalton Concencio:** beleza, porque aí tem um intervalo, né? Então eu posso ter eh essa decisão diferente. Mas quando elas estão todas para finalizar a proposta, né? Isso deveria ficar em conjunto com uma única pessoa para evitar isso, mas no restante eu entendo que deveria ser assim mesmo.

  
  

### 00:21:00

  

**Dalton Concencio:** A princípio a gente sempre organiza pelo horário de quem chegou primeiro. Então quem chegou primeiro cai primeiro, né? Então, a primeira tarefa que foi concluída, cai primeiro para quem está disponível aqui para atender. E existe algumas outras particularidades ali por organização com time comercial mesmo, mas talvez a gente possa eh fazer isso internamente também, que seria setar uma coisa ou outra do que poderia passar na frente. Ча.

**Andre Da Silva Cardoso:** uma dúvida bem rápida nesse tema. E aí, Aurélio é a pergunta pro Aurélio principalmente, mas considerando que a gente tá numira, se tiver um passo que tiver no GRE zone, a gente não segue, né? a gente não vai continuar seguindo o processo. Então eu acho que a gente não teria duas ao mesmo tempo da mesma LAN ou teríamos só

**Aurelio Saraiva:** Não. Eh,

**Andre Da Silva Cardoso:** tirando uma dúvida,

**Aurelio Saraiva:** temos temos temos essa possibilidade, tá?

**Andre Da Silva Cardoso:** tá?

**Aurelio Saraiva:** Porque eh, por exemplo,

**Andre Da Silva Cardoso:** Beleza?

**Aurelio Saraiva:** a gente habilita três tarefas para usuários ao mesmo tempo, né, de interface, por exemplo, biometria,

**Andre Da Silva Cardoso:** Ah,

**Aurelio Saraiva:** documentoscopia e comprovante de de renda.

  
  

### 00:22:02

  

**Aurelio Saraiva:** O usuário pode preencher tudo ao mesmo tempo,

**Andre Da Silva Cardoso:** beleza.

**Aurelio Saraiva:** né, e cada uma delas pode gerar uma tarefa de forma paralela,

**Andre Da Silva Cardoso:** 100% maravilha.

**Aurelio Saraiva:** né, só que ele não avança, né, ele não avança,

**Andre Da Silva Cardoso:** Obrigado.

**Aurelio Saraiva:** por exemplo, para dados bancários enquanto as três tarefas não tiverem concluídas.

**Andre Da Silva Cardoso:** Não estiverem OK.

**Aurelio Saraiva:** Aí sim a gente tem uma um bloque aí.

**Andre Da Silva Cardoso:** É, então é melhor ainda porque os casos são limitados, né? Não vai ser, não tem, não existe possibilidade da esteira inteira poder aparecer, né? Isso é bom.

**Aurelio Saraiva:** Isso, isso.

**Andre Da Silva Cardoso:** Obrigado.

**Aurelio Saraiva:** Não, não. Aiteira não vai aparecer não.

**Tulio Coelho Lemos Freitas:** Desculpe. Eita, minha filha tá chorando aqui no fundo, não sei se tá dando para escuter. Mas então assim, no final da da das contas aqui, né, sendo mais prático, paraa definição de de próximos passos. Eh, pergunta para Auréli, na verdade, a gente já tem essa estrutura de tarefas prontas para ser enviado ou a gente precisa que isso seja construído e refinado pra gente começar já a enviar isso para Zorro?

  
  

### 00:22:58

  

**Aurelio Saraiva:** Eh, não, isso já já tem, tá? Já tá sendo. A gente tem MIT evento cfrca aí para cada tarefa dessa aí, tá? Já tem point, tem todo o processo e eh é só organizar com com o time da Yepic como que vai estruturar e para mandar isso para lá,

**Tulio Coelho Lemos Freitas:** Tá ótimo.

**Aurelio Saraiva:** né?

**Tulio Coelho Lemos Freitas:** Então aí, André, nosso time já pode começar a trabalhar junto com com o time da Webque aí para fazer esse envio de como que vai ser feita a estruturação e etc. É, acho também, Marcos, que tem que ser feita a a construção, né, da da de onde vai

**Marcos Custódio:** Não, aí eu eu queria assim pra gente poder ter um ponto lá no olhando para aquele deal, OK? Vocês vão listar tarefas.

**Andre Da Silva Cardoso:** Так.

**Marcos Custódio:** A gente poderia pegar um deal de exemplo em um outro call, tá? para que a gente simulasse a entrar essas tarefas, para vocês terem uma visão de como seria isso, esses vínculos, que eu não sei se eventualmente ali também vocês vão consumir informação do do contato, da garantia, que não está especificamente lá no de, né? Aí tá em outros módulos ali, ó.

  
  

### 00:24:09

  

**Marcos Custódio:** Eu queria tentar simular ele como como, ó,

**Aurelio Saraiva:** Eh,

**Marcos Custódio:** como se vocês enviassem via API, caracterizando para o meu usuário. Como que chega isso no CRM aqui, ó?

**Aurelio Saraiva:** tá. É, eu acho que vale fazer uns testes, tá? tem esteja,

**Andre Da Silva Cardoso:** Com

**Aurelio Saraiva:** tem bastante pra gente fazer eh para fazer esses testes aí,

**Marcos Custódio:** Угу.

**Andre Da Silva Cardoso:** certeza.

**Aurelio Saraiva:** tá? Eh, mas eu acho só também paraar aqui, tá? A gente deve ir na mesma linha que o que as propostas, tá? Eh, os analistas, né, eles não vão ter acesso ao Zorro CRM, né? Então, eh, tecnicamente eu não preciso levar para Zorro também várias informações sobre a tarefa, né? Muitas vezes eu vou levar somente aquilo que é necessário,

**Marcos Custódio:** Eu

**Aurelio Saraiva:** né, para conseguir fazer a distribuição, tá? Mas eu acho que vale esse teste aí, tá?

**Marcos Custódio:** entendo,

**Aurelio Saraiva:** Eh,

**Marcos Custódio:** pô,

**Aurelio Saraiva:** para simular e enviar algumas coisas.

  
  

### 00:24:56

  

**Marcos Custódio:** se tiver ali uma ID interno Zorro e dizer quem é e eu dizer quem é o proprietário aqui dentro, é isso que você precisa, né, Aurélio? É isso, né?

**Aurelio Saraiva:** Sim, isso mesmo. É o mesmo processo de da proposta

**Marcos Custódio:** o controlando o status,

**Aurelio Saraiva:** Lili.

**Marcos Custódio:** a descrição da tarefa aqui no CRM indiferente para

**Andre Da Silva Cardoso:** Sim.

**Aurelio Saraiva:** Não,

**Marcos Custódio:** vocês.

**Aurelio Saraiva:** muito provavelmente vai ter só o título da tarefa, que é tipo análise de endereço, análise de renda. Eh,

**Marcos Custódio:** Uhum.

**Aurelio Saraiva:** vai ser muito nessa nessa linha, né? Vai ser muito básico,

**Marcos Custódio:** Uhum. Ó,

**Aurelio Saraiva:** né?

**Marcos Custódio:** então eu não utilizaria o o módulo de tarefas do CRM.

**Andre Da Silva Cardoso:** M.

**Marcos Custódio:** a gente cria um um módulo customizado para essas atividades que vocês vão denominar aí o a nomenclatura atividades de oportunidades lá, beleza? De de do da área,

**Tulio Coelho Lemos Freitas:** Decisões assistidas.

**Marcos Custódio:** etc.

**Tulio Coelho Lemos Freitas:** Decisões

**Marcos Custódio:** É isso. Perfeito.

**Tulio Coelho Lemos Freitas:** assistidas.

  
  

### 00:25:41

  

**Aurelio Saraiva:** M.

**Marcos Custódio:** Aí esse módulo ele inicialmente ele vai ter hora de criação, hora de modificação, proprietário, nome da tarefa, OK? Nome da tarefa. Isso aí é a estrutura do módulo, OK? Então tá, esse aí tá simples. Isso que a gente faz agora.

**Aurelio Saraiva:** Isso. E o e o status também,

**Marcos Custódio:** Quatro campos e o status.

**Aurelio Saraiva:** tá? É importante, tá?

**Marcos Custódio:** Beleza? Então,

**Aurelio Saraiva:** Isso porque é importante o pessoal depois gerar métricas ali,

**Marcos Custódio:** ó,

**Aurelio Saraiva:** né? O da alta o pessoal aí conseguir gerar métricas também dentro do de como é que tá a fila de distribuição,

**Marcos Custódio:** tá,

**Aurelio Saraiva:** como é que tá a carga,

**Marcos Custódio:** tá perfeito.

**Aurelio Saraiva:** tá?

**Marcos Custódio:** Eh, beleza. Então, estrutura do módulo. Agora, a carterização em si. Olha só, se a se esses qual desses campos aí que eu vou usar para carterizar, para falar que eh todo mundo recebe equivalente? Vou vou dar um exemplo para vocês, ó. Um dos campos dessa tarefa, ele é o F. Tudo que é SP vai cair pro Marcos, RJ cai paraa Mônica.

  
  

### 00:26:45

  

**Marcos Custódio:** Esse é um exemplo de regra de carteirização,

**Andre Da Silva Cardoso:** M.

**Marcos Custódio:** ó. O s não é R de R hobin. Ó, o que chegou eu distribui sem registros três agentes. Um vai ficar com 34.

**Aurelio Saraiva:** Tá. Eh, eu acho que esse ponto, o Dalt Paulo, a taxa aí, eh, esse aí é assim, a gente precisa ter claro aí com vocês, né, qual que é a como que é distribuída essas tarefas. Eu entendo que hoje a gente não tem talvez muitos critérios, né? Meio que uma fila, né? Mas, por exemplo, o o que ele tá explicando aqui é a gente pode levar outras propriedades sobre a propostas, tá? Como por exemplo, eh, qual que é o score do cliente, qual que é o estado da pessoa, qual onde que o veículo tá tá registrado, né? qual estado posso levar, qual que é o valor da proposta e eu posso usar isso para distribuir tarefas, né, com alta prioridade. Por exemplo, pessoas com score A, né, eu vou mandar para duas pessoas lá do time especificamente que são especializadas nisso para dar

**Marcos Custódio:** É isso.

  
  

### 00:27:48

  

**Aurelio Saraiva:** avção rápido, porque o SLA deveria ser menor, né? ou eu posso ter eh três pessoas do meu time aqui que são especializados em lidar com vistoria eh de São Paulo, porque, cara, já tá especializado. Então, assim, tem esse nível de flexibilidade que vocês podem estar explorando para poder fazer a distribuição, tá, da das tarefas aí e ganhar autonomia e velocidade para dar vazão nessa nessa na conclusão, tá? Então, só para explicar para vocês esse ponto,

**Marcos Custódio:** É isso. Só inicialmente com esses cinco campos aí que a gente falou, eu vou conseguir fazer o hobbing, tá? Vai colocar lá os usuários, vai ser distribuído para eles. Qualquer campo adicional para compor essa tarefa aí vocês creditas lá no CRM, numa tela amigável conseguem fazer essas regras distribuições. Vocês podem fazer da maneira com que vocês quiserem. Beleza, é isso.

**Andre Da Silva Cardoso:** A Paula tá com a mão levantada já um tempão.

**Paula Carolina Silva:** Beleza. Só eh só complementar aqui.

**Andre Da Silva Cardoso:** Vamos.

**Paula Carolina Silva:** Eu acho que o o time aqui da Natáa sabe melhor os detalhes de como é feito hoje, mas eu acho que vale a gente fazer esse exercício de olhar para como é feito hoje e pensar como como seria o modelo ideal com as possibilidades que a gente tem.

  
  

### 00:29:06

  

**Paula Carolina Silva:** Então talvez coletar algumas informações com vocês do que é possível e a gente fazer o desenho disso juntos. Eu acho que vai ser um bom exercício. Hoje eu sei que tem algumas, acho que o Dalton pode eh confirmar melhor, a gente tem algumas priorizações de de leads e algumas priorizações de eh e na parte do consultor, desde que ele não veja ali, né, qual que a tarefa, é a distribuição muito de pegar a primeira disponível. Eh, mas eu acho que a gente pode trabalhar tanto nessa priorização de lead e a questão do consultor versus o perfil hoje não tem muito, não sei se vai fazer muito sentido consultor notpo do analista, mas tem analistas especializados em alguns tipos de tarefas, né? Então acho que vale também rever esse modelo ainda faz sentido ou se vai fazer sentido um modelo mais híbrido. Então acho que a gente podia fazer esse exercício juntos de pensar como que seria o modelo ideal com as possibilidades que tem.

**Dalton Concencio:** A gente pode avaliar aqui internamente, sim, é meio que todo mundo faz um pouco de tudo, mas hoje a gente tem algumas prioridades que estão acordadas com comercial, por exemplo, de alguns parceiros, né, que é o sor, sei lá, a fonte da onde que a pessoa veio, mas hoje é meio que distribuído pelo perfil de leads, né?

  
  

### 00:30:20

  

**Dalton Concencio:** Então a gente tem eh turbo, inspection, topup, um tantão de coisa que isso a gente faz já mudar. Eh, mas o ideal mesmo seria a gente ter essa possibilidade de mexer por eventuais necessidades mesmo, estratégias da empresa comercial e tudo mais. M.

**Tulio Coelho Lemos Freitas:** Boa, André. Pode, pode falar s na frente

**Andre Da Silva Cardoso:** O meu é muito rápido. Só basicamente,

**Tulio Coelho Lemos Freitas:** aí.

**Andre Da Silva Cardoso:** eu gostaria, eu acho que seria importante a gente levantar todas essas possíveis regras de negócio, todas essas análises, essas possibilidades e qual é qual é a forma que a BU gostaria de fazer, a gente analisar do nosso lado tecnicamente para poder combinar para quando a gente criar no no Zorro, a gente criar de uma vez só e não de repente criou. Ah, não, não é exatamente assim. Volto cria de novo. A gente valida, cria a lista, define a lista, valida essa lista, tando OK, a gente implementa. Porque eu não gostaria de ficar indo e voltando e voltando, porque isso gasta um tempo de todo mundo, né? E até alinhar todo mundo numa mesma reunião, a gente vai perder muito tempo.

  
  

### 00:31:21

  

**Aurelio Saraiva:** Eh, eu na verdade eu ia na direção oposta aí, tá? Mas é a sugestão, tá? Eh, é que eu acho que eh talvez não precise a gente sabe também desenhar o modelo perfeito, tá? A gente pode começar com modelo básico, tá? Eh, modelo que vocês estão imaginando aí, né? Eh, e assim dá para acionar a web pique, né, com no momento que precisar para evolução, tá, do dos modelos em si de distribuição, tá? Eh, e aí, G, a gente tem que fazer só um equilíbrio aqui, né? Tipo, o modelo perfeito pode levar três meses paraa gente definir, porque tem que alinhar muita gente. Um modelo OK, a gente consegue definir às vezes em duas semanas e a gente consegue sair com alguma coisa que é um pouco melhor do que a gente tem hoje, tá?

**Marcos Custódio:** É isso.

**Aurelio Saraiva:** Então, só pra gente também

**Marcos Custódio:** O R hobin é o é o mais rápido.

**Andre Da Silva Cardoso:** válido

**Marcos Custódio:** É o mais rápido porque é basicamente um nome eh da tarefa. Simples assim, ó. Eh, eu vou ter o campo padrão do usuário e, cara, é uma é uma regra de uma linha assim, ó.

  
  

### 00:32:29

  

**Marcos Custódio:** Esse daí é realmente rápido para estruturar no CRM. Aí, pô, tipo, para essa demanda em si, é hora de suporte aí, gente, para essa demanda em si, tá? A criação da regra e do módulo, eu não vou demorar uma hora para fazer com cinco campos, entendeu? E sabendo que é hobbin para os usuários que vocês vão definir, então tem muito segredo aqui, né? É, aí você vai basicamente enviar para um novo end point muito similar ao que você já conhece, OK? Eu vou dizer idêntico ao que você já conhece. com os campos que forem definidos aqui para essa criação, que é apenas o nome. Eh, e aí você pode colocar tipo de validade e tal para, enfim, né,

**Aurelio Saraiva:** M.

**Marcos Custódio:** o nome ali para desse registro e é mandar quem tiver dentro dessa regra lá de usuário, absolutamente tá no hobbing de 100 registos, um fica com 34, né? Se tiver, se fossem três usuários, né? Eh, se você tiver quatro, ele vai equilibrar ali, ó, 25 para cada. Eh, vai, conforme enviou, ele já vai carterizar. A única mudança que você faz hoje do que você já tem, não manda mais pro ANER, vai mandar pro Lar ID.

  
  

### 00:33:42

  

**Marcos Custódio:** O Tyrik pode mandar um exemplo de postmans,

**Aurelio Saraiva:** Угуm.

**Marcos Custódio:** ó. E esse aí tá simples, né, T? Já tem tem outros exemplos aí, né, de Laraid, né?

**Thairinck Silva:** Sim.

**Marcos Custódio:** É

**Aurelio Saraiva:** Tá legal. É,

**Marcos Custódio:** isso.

**Aurelio Saraiva:** acho que vocês podem depois trocar uma ideia.

**Tulio Coelho Lemos Freitas:** Boa.

**Aurelio Saraiva:** Aenária aí tá à frente aí e o e o Kauan, né? Eh,

**Tulio Coelho Lemos Freitas:** Uhum.

**Aurelio Saraiva:** se precisar de para conversar com vocês com a parte técnica aí também, tá? E aí, eh,

**Marcos Custódio:** Tá bom.

**Aurelio Saraiva:** o que eu também ia comentar também, eu acho que, eh, com Dalt Paula, na taxa aí, né, eh, expectativas de datas, tá? Até pra gente conseguir, para que a gente precisa acelerar essa frente aqui, tá? Eh, em Q3 a gente deve fazer eh eh fazer expansão, né, do número de de leads que vai cair na esteira, tá? Ou seja, hoje a gente tá trabalhando com 1%, tá?

  
  

### 00:34:42

  

**Aurelio Saraiva:** Só para vocês terem uma ideia, tá? É 1% ali em eh em Q13 a gente vai subir esse número aí para 30, 40, 50%. Tá? Ou seja, a quantidade de tarefas que vai chegar hoje, por exemplo, hoje eu consigo trabalhar numa lista ali, uma única pessoa, né, organiza e é assim, tem cinco, sete tarefas que vão trabalhar para testar, mas na medida que eu vou expandindo, eu vou ter um número muito maior. E pra gente expandir, a gente precisa desse processo de carteirização aqui. Por quê? Porque senão vai ficar muitas tarefas, né? E aí vai entrar naquele processo que vocês comentaram ali, a pessoa vai ficar escolhendo tarefa, né? Porque ela vai ter que ir para uma lista, tá? Então,

**Paula Carolina Silva:** Não,

**Aurelio Saraiva:** eh,

**Paula Carolina Silva:** só uma dúvida que na opção que tem hoje,

**Aurelio Saraiva:** é importante.

**Paula Carolina Silva:** eles não visualizam a lista de tarefa eles não visualizam todas, é só empurrado ali pro para quem acessar aquela fila,

**Aurelio Saraiva:** Uhum. Isso não, mas hoje,

  
  

### 00:35:32

  

**Paula Carolina Silva:** certo?

**Aurelio Saraiva:** hoje no modelo que a gente tá ali, né, a gente não tem essa opção, né? Ou seja, eu tenho uma lista com tudo, né? Então, por isso isso,

**Paula Carolina Silva:** Eles vão ver então e selecionar,

**Aurelio Saraiva:** isso preço de 1%, tá?

**Paula Carolina Silva:** tá?

**Aurelio Saraiva:** Preço de 1% porque a gente tá validando todo o processo, né? Mas pra gente expandir para 10, 20, 30, 40%, o número de tarefas, eu vou ter quase todo o time trabalhando de formalização, né? Ou seja, não dá mais para ter uma lista ali para com tudo. Eu preciso de empurrar tarefas. Então, por isso que é importante a gente eh ter esse modelo de de distribuição, né? Eh, pronto já assim ali para Q3. Q3 começa quando? Começa em setembro, né? É isso,

**Tulio Coelho Lemos Freitas:** Não,

**Aurelio Saraiva:** né?

**Tulio Coelho Lemos Freitas:** Q3. Q3 começa agora em julho.

**Aurelio Saraiva:** É,

  
  

### 00:36:17

  

**Tulio Coelho Lemos Freitas:** Não,

**Aurelio Saraiva:** est bem perdido. Eh, então, gente,

**Tulio Coelho Lemos Freitas:** daqui 13 dias tá todo mundo cobrando.

**Aurelio Saraiva:** a gente precão,

**Tulio Coelho Lemos Freitas:** Cadê o planejamento de Q3? Ok. Yeah.

**Aurelio Saraiva:** a gente precisaria ter isso funcionando em julho, tá, gente? tá no máximo ali comecinho de de agosto. Então, só para vocês terem uma ideia aí de tempo. Então, por isso que isso é importante, tá? Definir essa data, porque você vai definir o quanto que vocês querem entrar em detalhe e de regras que vocês querem na distribuição, sabe? Então, assim, o modelo perfeito que a gente comentou ali, né, que o André tinha comentado, né? O modelo perfeito,

**Dalton Concencio:** Eu

**Aurelio Saraiva:** eu levo dois semanas para definição. O modelo intermediário talvez eu consiga definir uma semana, duas aqui no máximo,

**Andre Da Silva Cardoso:** Sim,

**Aurelio Saraiva:** né, numa conversa e a gente segue.

**Andre Da Silva Cardoso:** a implementação começa hoje. A implementação começa hoje.

  
  

### 00:37:00

  

**Dalton Concencio:** posso posso fazer um documento com a Natasha e a gente direciona para vocês?

**Aurelio Saraiva:** É.

**Andre Da Silva Cardoso:** Inclusive, eu ia pedir para vocês a Ah, desculpa, Túlio,

**Dalton Concencio:** Yeah.

**Andre Da Silva Cardoso:** tá ótimo. Eu queria a documentação, as APIs, todas as informações que a gente tem, porque a Nai trabalhou no passado já com Azurro, mas o Kauan ainda não. Então, toda a documentação que vocês tiverem, a documentação da API, principalmente como já tá utilizando hoje, seria ótimo pra gente já, porque a ideia eles já estão muito avançados, a equipe. Então, cara, se a gente pegar essa documentação, a gente já começa, pode começar a testar hoje,

**Marcos Custódio:** Bom,

**Andre Da Silva Cardoso:** sem

**Marcos Custódio:** então, eh, pra gente poder,

**Andre Da Silva Cardoso:** exagero.

**Marcos Custódio:** primeiro dividindo aqui, vocês já conseguem autenticar hoje já na zorro, já tem um modelo da autenticação já conseguem assim, vocês todos estão confortáveis com a autenticação.

**Aurelio Saraiva:** É, é a mesma,

**Andre Da Silva Cardoso:** Acredito que sim.

**Aurelio Saraiva:** né, que hoje

**Andre Da Silva Cardoso:** É, se não mudou para autofim, tá tranquilo.

**Marcos Custódio:** É isso. Então, beleza.

  
  

### 00:37:52

  

**Marcos Custódio:** Para ter o end point específico que nós falamos hoje aqui é criar um módulo de um campo padrão aqui, ó, que é o nome. Depois vocês vão falar o que vocês querem lá, a gente vai criar rapidamente, porque é é um módulo. Esse módulo ele vai gerar um end point já com os seus nomes de API, OK? Como é uma regra eh hobbing, essa regra eu de verdade conseguiria fazer isso agora aqui, ó. Eh, é tudo apartado, tá? Tudo apartado do que existe hoje. Não tem a a única coisa que existe é o vínculo nesse novo módulo, OK? Aí aí vocês já saem com end point, tá? El que já poderia compartilhar um postman lá para criar esse registro. Os usuários que vocês vincularem nessa regra de Hobbing aqui, eles já são carterizados automaticamente já nesse modelo do Postman que o Tar que vai compartilhar. E aí, tipo, já sai usando hoje, inclusive, que eu pensei que tinham pôr várias vários campos que tinham que ter com os outros vínculos, né? como é vinculada a o amadurecimento do processo já existe, o esforço ali já foi a um módulo muito mais simples aqui, estruturalmente pensando CRM não é interface de uso. Eu já desenrolo esse end point a carterização agora para vocês aqui.

  
  

### 00:39:15

  

**Tulio Coelho Lemos Freitas:** Ótimo. Então, beleza. Melhor ainda, né? Se é mais simples que a gente imaginava. Excelente. Então, como next steps, acho que é assim, eh, Ty compartilha com a gente toda a documentação aí. Eh, nosso time aqui, André, Nauan que que não conseguiu entrar, vamos entender aí eh a parte de esforço pra gente conseguir já enviar, fazer esse envio quanto antes tarefas. E aí, time de negócios aí, né, Dalton Natasha Paula, eh, vocês ficam com a tarefa de casa. Eu sei que vocês já têm um documento, mas acho que é legal rever e revisitar, falar, usar as sugestões do André e do Aurélio, né, para ver qual que é o melhor aí, talvez começar de uma maneira mais simples pra gente assim. eh não demorar muito a já criar essas regras na zorra e começar a testar, já que a gente vai expandir logo ali no começo de de julho, tá? Eu acho que a gente pode ter uma um novo touch point na semana que vem, nesse mesmo horário. Vou replicar essa essa reunião aqui pra gente ver como é que foi o andamento desses três pontos que a gente acabou de mencionar.

  
  

### 00:40:15

  

**Tulio Coelho Lemos Freitas:** Eh, e aí daí para frente a gente def define a frequência se precisa ser semanal ou se vai ser mais rápido do que isso. A gente vai vai observando o status de como a gente tá andando. Belê? Além tem mais algum ponto? tão fechados.

**Paula Carolina Silva:** Acho que se só rapidinho, se puder só compartilhar com a gente aquela opção que já tem mais fácil pronta, pra gente ter uma ideia de tipos de regra que a gente pode criar ali. Eu acho que ajuda pra gente ter visão aqui, conectar com o negócio.

**Tulio Coelho Lemos Freitas:** falas de alto fim que existem de propósito.

**Paula Carolina Silva:** É ali aquela parte que ele mostrou do que que já tem pronto que dá para configurar de de regra de atribuição, pra gente ter uma ideia do que poderia dar para fazer.

**Marcos Custódio:** Não, hoje hoje nada, né? Porque parte de uma tela em branco, eh, a gente, ó, aí túi vou vou mandar um ticket aqui formalizando para vocês, tá? Que a gente vai adicionar o módulo lá, tal, e essa regra de atribuição a esse módulo, OK? Aí vão vão nascer ali os end points, Tari vai conseguir mandar a documentação aí para vocês, tá?

  
  

### 00:41:23

  

**Marcos Custódio:** Aí, com base nessa regra, Paulo, eu consigo já também te mandar ali, ó, com base nesse módulo que nasceu, qualquer informação que você queira, ele ele se transforma em uma forma de qualificar essas tarefas, tá? Para um operador. Vai ter basicamente dois layouts que a gente vai trabalhar. E aí a gente faz, eu o o Tark manda um exemplo lá eh do do operador, por exemplo, se você não for dizer nomes, quiser pegar grupos, ele também tem que ter uma classificação lá. Eh, se for apenas nome, você vai selecionar assim, ó, eles, ó, eh, valores de X a Y. O campo lá é o valor, né, de X a Y vai cair especificamente pro Marcos. Do de outro valor cai pra Mônica, superior a tal cai pro pro Túlio, né? Aí qualquer campo que você queira,

**Paula Carolina Silva:** M.

**Marcos Custódio:** ele vai, ele vai aparecer ali na nessa opção. Mas quando a gente criar a primeira regra e o e esse módulo, vai ficar muito mais fácil para vocês entenderem ali. Eu dou eu dou um exemplo aí com a localização de de como você configura isso depois,

**Paula Carolina Silva:** Tá.

**Marcos Custódio:** tá?

**Paula Carolina Silva:** E daria para mandar para alguém dentro de um determinado grupo paraa primeira pessoa que ficar disponível na ferramenta também.

  
  

### 00:42:32

  

**Marcos Custódio:** Exato.

**Paula Carolina Silva:** Tá bom. Perfeito.

**Aurelio Saraiva:** Isso.

**Paula Carolina Silva:** Obrigada.

**Aurelio Saraiva:** E até para ver os os valores ali, tá, Paula, você pode você pode considerar que qualquer informação que a gente tem internamente sobre a proposta do cliente pode ser utilizado como parâmetro de distribuição, tá? Então assim, não a não tá limitado ao que tá aparecendo na tela ali, tá? Então a gente tem exatamente todas as informações, qualquer informação do veículo, qualquer informação da pessoa, qualquer informação da da de price da proposta, tá? Então, eh, o seu universo é os dados que a gente tem internamente,

**Paula Carolina Silva:** Perfeito. Obrigada.

**Aurelio Saraiva:** tá?

**Marcos Custódio:** É aí,

**Paula Carolina Silva:** Yeah.

**Marcos Custódio:** gente, só só num ponto que Paula falou aqui agora, ó, sobre a disponibilidade do operador lá, tá? Então, tipo, você me mandou uma tarefa aqui, eh, se aquele operador não tiver online, eu vou mandar para ele de todo modo, tá? Porque eu não tô controlando a disponibilidade dele aqui no CRM, ele tá lá na aplicação Creditas, né? Eh, esse é um ponto. Se se o cara tiver de folga, mas tiver na lista de atribuição, cair tarefa para ele, é um problema para nós aqui, porque isso pode acontecer, né, com essa regra de atribuição hoje, ele não usando CRM.

  
  

### 00:43:41

  

**Paula Carolina Silva:** é que hoje eles trabalham com bastante variação ali de turno, tem banco de horas porque tem trabalham no final de semana, feriado. Então tem essa pode ser que o operador não esteja disponível naquele momento e aí ficar parada a tarefa atribuída a ele é um problema.

**Aurelio Saraiva:** Uhum. É por por isso que foi feito ali em autofim, tá? O processo de de puxada, tá? Porque quando a pessoa ela tá disponível, ela puxa a próxima tarefa, né? Então ela não recebe ali 10 tarefas de uma vez só. ela puxa uma, resolve, eh, e puxa a próxima e resolve e assim vai, né? Eh, e seria um modelo para intermediário,

**Dalton Concencio:** Ja.

**Aurelio Saraiva:** né? Enquanto esse modelo de de agente de disponível, né, naquele momento, eu lembro que a gente conversou com isso aí com a Érica, né, tudo, tudo deve lembrar isso aí, né, eh, pra gente ter isso na plataforma, mas a gente não desenvolveu isso aí ainda, né? E só que essa parte de distribuição eh de disponibilidade levaria um pouquinho mais de tempo, tá?

  
  

### 00:44:39

  

**Aurelio Saraiva:** Então, talvez um caminho intermediário aqui é talvez seguir para um caminho de eh puxada, né? Tipo, pessoa vai puxando sempre a próxima tarefa,

**Paula Carolina Silva:** É sim. É sem ter essa questão do status,

**Aurelio Saraiva:** né?

**Paula Carolina Silva:** porque hoje a gente empurra para consultoria baseada no status, só para quem tá alugada e disponível, mas se não é puxada.

**Aurelio Saraiva:** Uhum.

**Paula Carolina Silva:** E aí, eh, só teria, no caso, a priorização do do lead e a questão dos grupos que podem, eh, puxar aquele determinado tipo de tarefa. Yeah.

**Tulio Coelho Lemos Freitas:** Exato.

**Aurelio Saraiva:** Sì.

**Tulio Coelho Lemos Freitas:** Essa questão da empurrada da disponibilidade, o time de Altofim até já levantou a mão com relação a isso. Acho que é uma evolução do produto que a gente vai ter que fazer, mas para esse momento, sendo bem sincero, minha opinião, acho que talvez vale a pena a gente começar pela puxada porque já tá mais pronto, tá mais fácil e a gente evolui à medida que dores forem surgindo nesse processo.

**Dalton Concencio:** A puxada é mais aderente também ao nosso dia a dia, assim, né, pelos motivos que a Paula falou e até porque as pessoas não necessariamente ficam somente na fila

**Tulio Coelho Lemos Freitas:** Uhum.

**Dalton Concencio:** a maior parte do tempo, né? Elas cuidam de outras demandas também. Então, eh, seria ideal que no momento que ela precisar se ausentar, ela deixa de pegar a tarefa e faz outra coisa e depois ela volta com mais adequado.

**Tulio Coelho Lemos Freitas:** Uhum. Certo. Beleza, pessoal. Muito obrigado. Vou marcar nesse mesmo horário. Na próxima semana a gente volta fazer um touch point e as coisas vamos tentar ir andando aí no no paralelo pra gente evoluir.

**Marcos Custódio:** Beleza, valeu.

**Tulio Coelho Lemos Freitas:** Valeu. Co?

**Marcos Custódio:** Falô.

**Aurelio Saraiva:** Valeu,

**Dalton Concencio:** Tchau, gente.

**Thairinck Silva:** Valeu,

**Dalton Concencio:** นะ

**Aurelio Saraiva:** gente.

**Mônica De Paula:** É,

**Thairinck Silva:** valeu.

**Mônica De Paula:** mais

**Natasha Barros:** Obrigada.

**Aurelio Saraiva:** André, 5

**Andre Da Silva Cardoso:** Voltei. Ah, não. อ

  
  

### A transcrição foi encerrada após 00:50:51

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr