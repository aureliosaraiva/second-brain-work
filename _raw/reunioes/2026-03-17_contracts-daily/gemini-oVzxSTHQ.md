# ð Observações  

 17 de mar. de 2026

## \[Contracts\] Daily

Convidados [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Renata Dias Batista](mailto:renata.batista@creditas.com) [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [Maicon Barbosa Fiuza](mailto:maicon.fiuza@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjAzMTdUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.a4ih6rzazl19) 

  

### Resumo

Problemas de contratos de cliente Ouro surgiram em meio à preparação do endpoint V2 e ao debate sobre a arriscada mudança de arquitetura de controle de steps dos contratos.  
  
**Investigação de Contratos com Erro**  
A equipe investigou erros em 2 contratos de cliente ouro, que pareciam ter falhado na busca de score via Acquisition ID, e a pendência de validação do board com Renata foi revisada. O cartão 'buscar score' foi cancelado, pois o trabalho foi realizado de uma vez, e não em partes.  
  
**Finalização do Endpoint V2**  
A equipe finalizou a base do endpoint V2, incluindo ajustes para multiproduto e documentação, comunicando ao time de cartão que a implementação estava fechada do lado deles. A próxima etapa é subir para stage para rodar um consignado de teste e, então, enviar para produção.  
  
**Risco de Mudança na Arquitetura**  
Guilherme Malinski expressou preocupação sobre o risco de mudar a arquitetura de BSP Contracts para permitir que Auto controle 100% dos steps, o que pode forçar a segmentação das esteiras. Foi decidido agendar uma reunião com o time de Auto para entender o ganho e o esforço dessa mudança.

### Detalhes

  - **Problemas com Contratos Cliente Ouro e Troca de Banco de Dados**: Natan Rodrigues De Oliveira expressou o desejo de trocar o banco de dados se houvesse espaço liberado, pois o atual estava causando incômodos ([00:00:00](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.ny601ocu0rah)). Guilherme Malinski confirmou que dois contratos de cliente ouro haviam dado erro, e a equipe estava investigando os casos, que parecem ter tido problemas na busca de \*score\* via \*Aquisition ID\* ([00:02:30](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.yi7mplco71xd)).
  - **Acompanhamento da Validação do Board e Refinamento**: Natan Rodrigues De Oliveira informou que tinha uma pendência no \*board validation\* com Renata, que compartilhou um documento que eles planejavam revisar e agendar uma reunião de refinamento após o retorno delx ([00:05:18](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.rf18a3r0vb77)). Maicon Barbosa Fiuza mencionou que Renata havia subido o \*wireframe\* para \*stage\* e estava aguardando a validação dos eventos ([00:06:48](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.455qrkjjuhs5)).
  - **Revisão de Código e Documentação de Endpoint V1/V2**: Maicon Barbosa Fiuza estava atualizando a documentação dos \*endpoints\* V1 e V2 e abriria para revisão novamente, pois o V1 já estava configurado corretamente, mas não documentado. Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza trabalharam em \*pair programming\* na tarde anterior para deixar a base do \*endpoint\* V2 pronta, incluindo ajustes para multiproduto ([00:07:23](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.u95saexk3x2b)).
  - **Status da Implementação do Endpoint V2 e Ações Pós-Revisão**: A equipe fez o \*Megazord\* dos códigos para o \*endpoint\* V2 e gerou a documentação (\*doxí\*) necessária para a equipe de cartão. Natan Rodrigues De Oliveira comunicou ao time de \*credit card\* (através do Anderson) que a implementação estava fechada do lado deles, e o próximo passo seria subir para \*stage\* para rodar um consignado de teste e, em seguida, enviar para produção ([00:08:17](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.t586m778uy2c)).
  - **Cancelamento da Tarefa de Busca de Score**: Maicon Barbosa Fiuza sugeriu cancelar o cartão "buscar score", que foi mapeado para ser feito em partes, mas perdeu o sentido depois que a equipe decidiu realizar tudo de uma vez ([00:09:11](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.ev96vmr2jrwh)). A equipe concordou em cancelar o cartão e criar um novo se o \*auto equity\* precisasse subir para \*LAP\* ([00:09:54](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.3wssqbcy9fv0)).
  - **Dúvidas sobre a Nova Arquitetura de BSP Contracts e Gerenciamento de Steps**: Guilherme Malinski levantou dúvidas sobre uma solicitação da equipe de \*auto\*, que queria mudar a arquitetura de \*BSP Contracts\* de um modelo orquestrado internamente (onde um evento chama o próximo) para um modelo onde eles controlam os \*steps\* a serem exibidos. Essa mudança exigiria que o time de \*contracts\* parasse de chamar o próximo evento, esperando que \*Auto\* criasse o passo e avisasse quando ele deveria ficar \*pending\* ([00:10:59](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.za3l3v8whvs8)).
  - **Discussão sobre o Risco da Mudança para V1 e Gerenciamento de Componentes**: Guilherme Malinski expressou preocupação sobre a necessidade de implementar essa mudança para a V1 (prevista para o final de março) e o risco associado às alterações ([00:12:15](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.wctub8pwvgyn)). Henrique Luiz Sousa e Maicon Barbosa Fiuza concordaram que seria arriscado para a V1 e que o gerenciamento do componente não deveria ser feito externamente ([00:13:21](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.mezou68zbnv5)).
  - **Esclarecimentos sobre Eventos de Backend e Orquestração do Desembolso**: Natan Rodrigues De Oliveira esclareceu que os eventos em questão são processos de \*backend\* (não de microfrontend) e que o processo de geração do contrato já exige que todas as etapas com as plataformas de crédito estejam concluídas antes de confeccionar as informações ([00:14:22](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.p5irzc4j0h44)). Eles notaram que permitir que as \*BUs\* manipulem o pagamento (desembolso) seria benéfico, removendo regras de negócio internas para datas futuras de desembolso ([00:19:26](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.ietxy5t1om7j)).
  - **Conflito de Orquestração de Steps e Risco de Duas Esteiras**: Henrique Luiz Sousa identificou um conflito, pois o time de \*auto\* quer controlar 100% dos \*steps\* no orquestrador, mas o time de \*contracts\* também usa esses \*steps\* ([00:16:27](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.128guh464nu)). Guilherme Malinski mencionou que seria necessário segmentar as esteiras (uma por evento, outra por \*endpoint\*), mas isso traria o risco de não ser aprovado por Aurélio devido à complexidade de manter duas esteiras ([00:24:42](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.39scr4hw8my2)).
  - **Agendamento de Reunião para Definição e Esforço da Mudança**: Guilherme Malinski confirmou que é necessário agendar uma reunião com o time de \*auto\* (incluindo Renan e Marcelinho) para entender o ganho e o esforço dessa mudança ([00:18:28](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.zcfd2k322ljr)). Eles decidiram reagendar a \*planning\* do time para a manhã seguinte, definindo o horário das 11h ao meio-dia para o encontro com \*auto\*, visando incluir Aurélio, para quem a discussão seria importante ([00:26:04](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.ftkips5vjzh)) ([00:29:08](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.6ca2lojpdoau)).
  - **Confirmação da Execução da Política de Contrato**: A equipe confirmou que a política de contrato (validação de elegibilidade) é executada externamente antes de chamar o time de \*contracts\*. Guilherme Malinski explicou que \*Auto\* antecipará algumas regras da política e rodará as demais após coletar a chave Pix, visando flexibilidade, o que motiva o desejo deles por um esquema baseado em eventos ([00:29:46](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.5y6xwf9e1zjp)).
  - **Proposta de Migração do Banco de Dados**: Natan Rodrigues De Oliveira sugeriu aproveitar a construção da nova esteira (\*endpoint\* novo) para fazer a alteração do banco de dados, utilizando um novo repositório para matar o uso do Mongo. Henrique Luiz Sousa recomendou adiar a migração do banco para priorizar a garantia da V1 e a revisão de telas com Guilherme Malinski, com a promessa de reavaliar o débito técnico após fechar as atividades da V2 ([00:31:29](https://docs.google.com/document/d/1U3N7euiYjrRx-1gvi5YFNkDQrlKo7HhgszGoVzxSTHQ/edit?ouid=108913238464406425154#heading=h.nab63le69kg2)).

### Próximas etapas sugeridas

  - Natan Rodrigues De Oliveira irá revisar o documento compartilhado por Renata, aguardar seu retorno, e agendar uma reunião de refinamento para repassar o item no board validation e compartilhar o documento com o grupo.
  - Maicon Barbosa Fiuza e Natan Rodrigues De Oliveira irão subir o end point V2 em stage para rodar um consignado e verificar se está tudo certo, e depois subir para produção, deixando na master.
  - Guilherme Malinski, Maicon Barbosa Fiuza, Natan Rodrigues De Oliveira e Henrique Luiz Sousa irão participar de uma reunião amanhã pela manhã (entre 11h e meio-dia) para entender a visão do pessoal sobre os ajustes necessários nos steps de contrato para a nova arquitetura e negociar prazos.
  - Guilherme Malinski irá revisar o world map e compartilhar com o grupo a expectativa da V2 (assinatura em tela).
  - Henrique Luiz Sousa e o grupo irão analisar o backlog na próxima planning, após a conclusão da V1 e a análise das atividades da V2, para planejar o momento da migração do banco de dados.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=qmYxytJSe52o0WlTEaSaDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 17 de mar. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, man? Beleza?  
**Natan Rodrigues De Oliveira:** E aí, meu mano?  
**Maicon Barbosa Fiuza:** E aí,  
**Natan Rodrigues De Oliveira:** Bom,  
**Maicon Barbosa Fiuza:** tudo  
**Natan Rodrigues De Oliveira:** um caminhão desceu aqui do meu das minhas costas, dos meus ombros.  
**Maicon Barbosa Fiuza:** poxa, mano? Correria, hein? Caraca.  
**Natan Rodrigues De Oliveira:** Foi, foi. É, sempre é, né? Infelizmente,  
**Maicon Barbosa Fiuza:** É.  
**Natan Rodrigues De Oliveira:** mas  
**Maicon Barbosa Fiuza:** Ah, mas eu eu acho que agora vai ficar mais de boa,  
**Natan Rodrigues De Oliveira:** hum.  
**Maicon Barbosa Fiuza:** pelo menos, né? Sem quer zicar, né?  
**Guilherme Malinski:** Bom dia. Bom dia,  
**Maicon Barbosa Fiuza:** Bom  
**Natan Rodrigues De Oliveira:** Bom  
**Guilherme Malinski:** Ja.  
**Natan Rodrigues De Oliveira:** dia.  
**Maicon Barbosa Fiuza:** dia,  
**Natan Rodrigues De Oliveira:** E aí, se liberar espaço, eu queria já ver de fazer a troca do banco de dados, mano. Você está me incomodando  
**Maicon Barbosa Fiuza:** cara. Ia ser um ganho bom demais.  
   
 

### 00:02:30

   
**Natan Rodrigues De Oliveira:** muito.  
**Maicon Barbosa Fiuza:** Всё.  
**Natan Rodrigues De Oliveira:** Ô Gui, eu vi que entrou dois contratos hoje, cliente ouro pelo contract, mas deu erro ali, mano. Não sei se tu tá acompanhando aí.  
**Guilherme Malinski:** Sim, sim. Eu eu cheguei a falar pra galera lá também quando passou, eles já estavam olhando os dois casos. Chegou a dar um problema mesmo ali antes de gerar o contrato. Foi na busca pelo score, não conseguiu buscar lá, aparece pelo Aquisition ID. Aí a galera tá dando uma olhada lá.  
**Natan Rodrigues De Oliveira:** Isso aí.  
**Guilherme Malinski:** Eles vão tentar ver o que que é ajustar e subir de novo.  
**Natan Rodrigues De Oliveira:** Eu só vou pedir meu almoço aqui rapidão. Hoje eu não, eu não,  
**Guilherme Malinski:** Tá bom.  
**Natan Rodrigues De Oliveira:** eu não cozinhei ontem.  
**Maicon Barbosa Fiuza:** Tranquilamente.  
**Natan Rodrigues De Oliveira:** Quando o pessoal não entra.  
**Henrique Luiz Sousa:** Bom  
**Maicon Barbosa Fiuza:** Entendi.  
**Natan Rodrigues De Oliveira:** Bom  
**Guilherme Malinski:** Bom dia, Henrique.  
**Henrique Luiz Sousa:** dia.  
**Natan Rodrigues De Oliveira:** dinheiro.  
**Henrique Luiz Sousa:** Eh, o alguém de vocês teve alguma notícia da Renata, né?  
   
 

### 00:05:18

   
**Natan Rodrigues De Oliveira:** Não tive.  
**Henrique Luiz Sousa:** mandarap lá, ela não respondeu. Tá bom, vamos começar então,  
**Maicon Barbosa Fiuza:** Uhum.  
**Henrique Luiz Sousa:** galera.  
**Natan Rodrigues De Oliveira:** Bora.  
**Maicon Barbosa Fiuza:** Posso mandar aqui?  
**Natan Rodrigues De Oliveira:** Posso posso puxar aqui?  
**Maicon Barbosa Fiuza:** Você vai.  
**Natan Rodrigues De Oliveira:** Ontem você puxou,  
**Maicon Barbosa Fiuza:** É isso.  
**Natan Rodrigues De Oliveira:** Mar?  
**Maicon Barbosa Fiuza:** Beleza.  
**Natan Rodrigues De Oliveira:** Eu puxo aqui,  
**Maicon Barbosa Fiuza:** Да.  
**Natan Rodrigues De Oliveira:** senão começa a abusar muito aí o cara fica cobrando depois.  
**Henrique Luiz Sousa:** Ai, credit car credit car banquinho finops vai ter uma agenda hoje.  
**Natan Rodrigues De Oliveira:** Vai. Ô, gente, me dá um minutinho só, só para eu fazer o Pix aqui da marmita.  
**Henrique Luiz Sousa:** Beleza.  
**Natan Rodrigues De Oliveira:** Não consegui cozinhar ontem. 2 minutos feito. Bora lá. Eh, então, começando no board validation, a gente tem um com a Renata, ela compartilhou o documento comigo. Eu vou vou aproveitar para dar uma olhada hoje, pelo menos para ir adiantando algumas coisas, mas acho que eu vou esperar ela vou esperar ela retornar para pra gente agendar uma uma reunião de refinamento, tá?  
   
 

### 00:06:48

   
**Guilherme Malinski:** M.  
**Natan Rodrigues De Oliveira:** Pra gente poder repassar com por esse cara aqui. Beleza?  
**Henrique Luiz Sousa:** Beleza.  
**Maicon Barbosa Fiuza:** Beleza.  
**Natan Rodrigues De Oliveira:** Aí eu vou compartilhar com vocês também. Ela mandou aqui,  
**Henrique Luiz Sousa:** Да.  
**Natan Rodrigues De Oliveira:** mandou ontem.  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** Eh,  
**Maicon Barbosa Fiuza:** Eu acho que você tava comentando do wifame,  
**Natan Rodrigues De Oliveira:** vamos lá.  
**Maicon Barbosa Fiuza:** né?  
**Natan Rodrigues De Oliveira:** Perdão,  
**Maicon Barbosa Fiuza:** Acho que você tava comentando o que tá em doin, né? Na real.  
**Natan Rodrigues De Oliveira:** ô. My bad, cara. My bad. É esse cara aqui, gente.  
**Maicon Barbosa Fiuza:** Mas é que o outro ela comentou que ela subiu para stage ali,  
**Natan Rodrigues De Oliveira:** Perdão.  
**Maicon Barbosa Fiuza:** só faltava validar novamente ali para ver se tava rolando todos os eventos.  
**Natan Rodrigues De Oliveira:** Sim,  
**Maicon Barbosa Fiuza:** Acho que ela tinha deixado ontem lá o comentário,  
**Natan Rodrigues De Oliveira:** boa. Fechou.  
   
 

### 00:07:23

   
**Maicon Barbosa Fiuza:** né?  
**Natan Rodrigues De Oliveira:** Fechou. Então é, esse cara aqui tá tá independente, então a gente espera ela retornar. Eh, Michael, em coach review tem um com você atualizar a documentação do point  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** V1.  
**Maicon Barbosa Fiuza:** Eu tô subindo mais uma um ajuste nesse cara ali que ontem a gente ficou em per ali eu e o Nathan e mudou algumas coisinhas ali no V2. O V1 já tá certinho, só não tava documentado. Apesar eu esqueci de colocar no card ali, mas é o end point V1 e o V2 aí, né? no caso a documentação. Aí eu tô ajustando a do V2. Eu vou abrir para review  
**Natan Rodrigues De Oliveira:** Fechou.  
**Maicon Barbosa Fiuza:** novamente.  
**Natan Rodrigues De Oliveira:** Deixa eu só anotar aqui. Beleza. Eh, esses dois você quer falar junto também?  
**Maicon Barbosa Fiuza:** Ah, pode ser. Uhum. Ontem a gente ficou de per ali à tarde, aproveitamos para já deixar a base ali do end point V2 feita, né?  
   
 

### 00:08:17

   
**Maicon Barbosa Fiuza:** Já com os ajustes também pro multiproduto ali que vai precisar. Então, o Natan já tinha feito uma parte, aí a gente juntou com a parte que eu fiz e fizemos o Megazord ali dos códigos. Aí estamos escatar em review, acho que o Natan também gerou a doxí que o pessoal precisava de cartão ali. E tem mais algum comentário, Natã? O ponto.  
**Natan Rodrigues De Oliveira:** Eu, só para avisar, eu mandei ali pro pessoal, né? Eles pediram. Eh, eu conversei ali com o Anderson também, eu não sabia que tinha um grupo, mas eu mandei direto pro Anderson, que é o EL do time. Falei que a gente já fechou aqui do nosso lado. Aparentemente vamos seguir por aquele caminho e se eles precisarem da nossa ajuda, com algum entendimento, com alguma coisa, eles podem contatar. Beleza? Aí, ô Michael, a gente pode a gente pode subir em stage ali para ver se tá tudo certinho, rodar um consignado, só para, né, garantir.  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** Aí a gente sobe pra produção, deixando na master esses caras aqui,  
   
 

### 00:09:11

   
**Maicon Barbosa Fiuza:** Fechadísimo.  
**Natan Rodrigues De Oliveira:** tá beleza? Eh, aí sobre esse buscar score aqui,  
**Maicon Barbosa Fiuza:** É esse cara aí,  
**Natan Rodrigues De Oliveira:** quer  
**Maicon Barbosa Fiuza:** cara. Eu acho que cancela agora,  
**Natan Rodrigues De Oliveira:** comentar?  
**Maicon Barbosa Fiuza:** porque esse daí eu tinha mapeado pensando muito em fazer em partes, né, que ia ser a a PI nova lá pra gente buscar as coisas da LAP. Só que a gente juntou para fazer tudo ontem de uma vez. Aí essa tarefa acabou perdendo pouco sentido. Então acho que pode cancelar ela.  
**Natan Rodrigues De Oliveira:** Tá, a gente só fica com a pendência da V1, então, né? Se o se o se o se o pessoal,  
**Maicon Barbosa Fiuza:** Hum.  
**Natan Rodrigues De Oliveira:** por exemplo, subir na V1, a gente só teria que que  
**Maicon Barbosa Fiuza:** Uhum. Posso puxar ela deixando para alterar na V1.  
**Natan Rodrigues De Oliveira:** alterar.  
**Maicon Barbosa Fiuza:** Que vocês acham? Aí só ficaria em draft esperando o momento que pudesse dar  
**Natan Rodrigues De Oliveira:** Então, é, é que eu não sei se o pessoal vai alterar direto na V1.  
   
 

### 00:09:54

   
**Maicon Barbosa Fiuza:** o  
**Natan Rodrigues De Oliveira:** Eh, eu eu acho que dá para esperar se o pessoal falar, ó, vamos subir aqui com com a lap e a gente rapidinho a gente coda ali, porque é uma coisa simples, né? Bem bem simples.  
**Maicon Barbosa Fiuza:** justo.  
**Natan Rodrigues De Oliveira:** Que que vocês acham? Pode ser cancelar então.  
**Maicon Barbosa Fiuza:** Pode ser.  
**Natan Rodrigues De Oliveira:** Beleza. E aí, se auto equity ligado subir para lá, a gente abre um novo card cancelado.  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** Então,  
**Maicon Barbosa Fiuza:** Ja.  
**Natan Rodrigues De Oliveira:** gente, é isso do Bordet. algum comentário sobre o bord ou algum comentário  
**Guilherme Malinski:** Fora só. Eh,  
**Natan Rodrigues De Oliveira:** extra?  
**Guilherme Malinski:** eu tenho uma dúvida aqui, pessoal. Galera de alta acabou de mandar uma mensagem aqui. Depois eu vou marcar na trad ali para vocês me darem mais um pouco de visão. Mas eu tava falando lá com o Renan e resumindo aqui, né, hoje como que funciona a esteira de BSP Contracts, né? Eles acionam um end point pra gente e a gente vai orquestrando as coisas que estão rolando, né?  
   
 

### 00:10:59

   
**Guilherme Malinski:** Então, pô, eu acionei o end point de contract generation lá, ele vai ficar pending, ele vai se completar quando tiver pronto e ele já vai chamar sozinho o próximo lá que é o contract signatory pending. E ele vai se completar quando o cliente assinar. Ele também vai chamar o outro lá que é o de desembolso e por aí vai. Hoje é assim que funciona, tá? paraa nova arquitetura e até pensando em componentização e flexibilização do nosso componente de contrato, o que que seria o ideal? Automanda o step que ele quer exibir. Então, por exemplo, eles mandam lá pelo orquestrador deles que eles querem um contract generation pending agora. A gente fala: "Opa, auto quer o pending agora, tô mandando o pending lá, completei, eu vou lá e atualizo a láp". Aí eu espero, não chamo o próximo evento, né, que é o de signature lá. Eu tenho que esperar autofazer essa criação de step e avisar que eles querem que fique pending e aí quando começar a ficar pending e a gente completar, a gente se atualizando na lá. Aí a próxima etapa seria um desembolso. Aí a gente espera auto falar que ele quer que esse step fique pending pra gente poder completar e atualizar na lap de novo.  
   
 

### 00:12:15

   
**Guilherme Malinski:** Meio que é isso que eles querem lá. Eu tinha entendido com o Renan e o Marcelinho ontem que não seria obrigatório para essa V1, que eles poderiam ir se adaptando lá do jeito que dá. E isso muito pensando no microfrontend também, porque se hoje eu chamar a experiência do microfrontend, ela vai estar toda atrelada nessa experiência única, né? Não pode desvincular nada, vai ser sempre essa linha linear aí dos steps que a gente tem em BSP ContractX, né? Só que, por exemplo, se no microfrontend lá, quando o cara viu o resumo do contrato e eu for chamar o contrato para gerar para ele poder assinar, eu quiser rodar uma política separado, sabe? Não vai dar para esperar esse tempo da política terminar para aí sim eu chamar a geração de contrato, porque hoje é uma esteira toda atrelada que a gente tem aqui, certo? E aí, pelo que eu entendi aqui, depois eu marco vocês só para dar uma olhada, mas eles vão precisar disso para essa V1, cara. Aí eu eu não sei, eu não sei o esforço, eu não sei como que faz isso. O Henrique já tinha me esclarecido um pouco que poderia trazer um pouco de risco a gente tentar entregar essa primeira versão agora já, porque ia ter um monte de alteração, né?  
   
 

### 00:13:21

   
**Guilherme Malinski:** Meio que seria a gente parar de escutar, meio que eles não acionariam end points mais para chamar BSP Contracts, mas mandariam os steps e os eventos aqui, né? Então, putz, eu quero um pending agora desse step, aí você inicia a jornada aí para mim contrax, sabe? I ser mais ou menos essa estrutura que eles iam querer lá. Fala aí,  
**Henrique Luiz Sousa:** Boa.  
**Guilherme Malinski:** Henrique.  
**Henrique Luiz Sousa:** Eh, cara, V1 eu acho arriscado. V1 tá falando é dia 30 de março ali, né?  
**Guilherme Malinski:** p\*\*\*, pior que é, mano. Só que eles falaram que não dá,  
**Henrique Luiz Sousa:** 31 de final de março.  
**Guilherme Malinski:** sabe? Isso que é o BO. Eles falaram que não dá.  
**Henrique Luiz Sousa:** Hum.  
**Guilherme Malinski:** Seria inviável nascer no modelo atual. O Renan falou aqui.  
**Henrique Luiz Sousa:** Cara, bom, eu vou vou dar palavra pro Maonel e pro Nathan eh dar a opinião de vocês, mas o gerenciamento do do nosso componente não tem que tá fora. Aí vale a gente entender o que que a gente pode dar de controle para eles, mas não deveria eles gerenciarem.  
   
 

### 00:14:22

   
**Henrique Luiz Sousa:** Ah, agora você tem que criar o contrato, agora você tem que validar o contrato, agora você tem que fazer tal coisa. Cara, não faz sentido, na minha opinião, tá? Eh, aí vou dar a palavra para vocês agora. Fala aí, Michael Natan, que vocês acham?  
**Natan Rodrigues De Oliveira:** Mais como que é que lá?  
**Maicon Barbosa Fiuza:** Eu concordo com o Henrique, sabe? Realmente não sei se se ele melhorou caminho não. Ah.  
**Natan Rodrigues De Oliveira:** Ah, um ponto que então, ô gente, eu eu tô eu tô com um pouco de dúvida nesses eventos, porque vocês estão falando muito de eventos do componente,  
**Henrique Luiz Sousa:** Угу.  
**Natan Rodrigues De Oliveira:** né, de microfrontend e tudo mais, mas esses caras eles não são do componente, na verdade eles são o nosso processo do back end aqui, né? Se a gente eh se a gente é chamado para criar um contrato, a gente manda esse evento. Mas tudo isso passa por fora do front, tá? O front ele não escuta esses eventos, ele não emite esses eventos. Por isso que eu tô um pouquinho na dúvida, tá? Mas assim, o processo de geração do contrato, ele já exige que todas as etapas com as plataformas créditas estejam concluídas.  
   
 

### 00:15:31

   
**Natan Rodrigues De Oliveira:** Então não tem como rodar no meio da geração do contrato, rodar uma política, rodar alguma coisa, porque a gente já precisa dessas informações prontas na hora de confeccionar as informações do  
**Henrique Luiz Sousa:** Угуm.  
**Natan Rodrigues De Oliveira:** contrato.  
**Guilherme Malinski:** Ah.  
**Natan Rodrigues De Oliveira:** Esse é o ponto. Agora, sobre orquestrar ali o o desembolso, eu eu não sei o ganho de negócio, tá? A gente pode discutir isso depois, mas era até uma vontade nossa no passado, as BUs falarem pra gente quando que a gente tem que desembolsar ou não, né? Era ter uma vontade nossa no  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** passado.  
**Henrique Luiz Sousa:** Isso não tem que tá atrelado à assinatura do  
**Guilherme Malinski:** Nat.  
**Henrique Luiz Sousa:** contrato.  
**Natan Rodrigues De Oliveira:** Pode, pode repetir, Henrique, por  
**Henrique Luiz Sousa:** Essa assinatura não tem que tá atrelada a assinatura do contrato.  
**Natan Rodrigues De Oliveira:** favor.  
**Guilherme Malinski:** Não necessariamente. Hoje tá, mas não necessariamente precisa, sabe? Hoje é o gatilho que puxa um outro, né? Então, assim que eu assinei,  
**Henrique Luiz Sousa:** É,  
**Guilherme Malinski:** eu já vou chamar o desembolso automático.  
   
 

### 00:16:27

   
**Henrique Luiz Sousa:** mas o contrato seria um pré-requisito, né?  
**Guilherme Malinski:** Isso.  
**Henrique Luiz Sousa:** Após assinado,  
**Guilherme Malinski:** Assinatura isso.  
**Henrique Luiz Sousa:** poderia chamar depois.  
**Natan Rodrigues De Oliveira:** Ама  
**Henrique Luiz Sousa:** Entendi. Eh, só mais uma dúvida, esses status que que a gente tem, né, de geração de contrato, de assinatura, a gente gerencia o ciclo de vida na Lap, o nosso back endou, Natã, ou não tem nada a ver?  
**Natan Rodrigues De Oliveira:** Sim,  
**Henrique Luiz Sousa:** Tem sim, né?  
**Natan Rodrigues De Oliveira:** sim. A gente manda para LAP.  
**Henrique Luiz Sousa:** Hum, entendi.  
**Natan Rodrigues De Oliveira:** Só que eh só que isso é é um processo muito do back end, tá? O frontend nem tem nada a ver com  
**Henrique Luiz Sousa:** Tá.  
**Natan Rodrigues De Oliveira:** isso.  
**Henrique Luiz Sousa:** E é o mesmo campo que o pessoal da arquitetura nova tá usando de step lá.  
**Natan Rodrigues De Oliveira:** São são os steps. São os  
**Henrique Luiz Sousa:** Ah, entendi. Aí eles estão querendo, o problema, a questão é que eu acho que tá,  
**Natan Rodrigues De Oliveira:** steps.  
**Henrique Luiz Sousa:** tá rolando alguma confusão, que eles estão querendo controlar 100% das steps no orquestrador.  
   
 

### 00:17:14

   
**Henrique Luiz Sousa:** E a gente usa essas essas steps também, né? Eh,  
**Natan Rodrigues De Oliveira:** É por isso que eu também tô  
**Henrique Luiz Sousa:** é, tal, talvez essas a gente pudesse avaliar de do nosso,  
**Natan Rodrigues De Oliveira:** confuso.  
**Henrique Luiz Sousa:** do ciclo de do ciclo de vida do nosso domínio ficar fora da da lap lá, desses steps. Será que faria sentido ou tá já? Não, nem daria para pensar nisso.  
**Natan Rodrigues De Oliveira:** A,  
**Guilherme Malinski:** É o É,  
**Henrique Luiz Sousa:** Hã?  
**Natan Rodrigues De Oliveira:** manda aí.  
**Guilherme Malinski:** eu ia falar que o Marcelinho falou que não daria para subir do jeito que tá hoje, né, pra gente meio que não não fazer essa esse se a gente não fizer esse ajuste que eles pediram, auto ia ter que criar mais steps lá só pro produto ir reagindo a esses steps e chamando contracts aqui, escutando os eventos de dos steps. Parece que ia dar uma gambiarra lá. falou  
**Natan Rodrigues De Oliveira:** Pô, eu confesso que eu queria entender um pouco mais sobre esses steps e o porque eles querem escutar, tudo mais, porque a gente o o o objetivo de trafegar esses steps é justamente paraa BU poder tanto tanto para poder sinalizar quanto paraa BU também poder reagir.  
   
 

### 00:18:28

   
**Natan Rodrigues De Oliveira:** Por exemplo, aquele contract generation completed, a BU escuta ele e aí já solicita a assinatura, por exemplo, entendeu?  
**Henrique Luiz Sousa:** Угуm.  
**Natan Rodrigues De Oliveira:** Então é é uma coisa mais de back end ali pra gente orquestrar o o ciclo de vida do contrato que já tá em originação, já tá correndo.  
**Guilherme Malinski:** Tá, eu posso marcar um Eu acho que vai, vai ser necessário a gente marcar um tempinho com o pessoal lá,  
**Henrique Luiz Sousa:** Papo com  
**Guilherme Malinski:** que daí eles dão a visão.  
**Natan Rodrigues De Oliveira:** Vale a pena.  
**Henrique Luiz Sousa:** ele.  
**Guilherme Malinski:** Se, eu não faço ideia do esforço. Eu tô ficando bem mais perdido que vocês, eu acho, porque isso aqui não tava planejado pra gente fazer.  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** Вот.  
**Guilherme Malinski:** E a galera trouxe ontem numa agenda,  
**Henrique Luiz Sousa:** Угу.  
**Guilherme Malinski:** eu nem estava esperando também esse tema e então a gente precisa só entender com o pessoal lá o que que eles realmente querem aqui para fazer, qual que é o ganho. Pra gente, eu já vejo um ganho, tá, de desvincular um pouco esses steps aqui, porque tem o seguinte, eu vou dar um exemplo bem futuro de autofim. Autofim primeiro gera um contrato e só lá no fim da esteira que vai ser feito um desembolso.  
   
 

### 00:19:26

   
**Guilherme Malinski:** Gera um contrato no início da esteira. É muito louco. Então não necessariamente eu posso pagar um cara logo no início da esteira. Eu gero um contrato, eu só vou pagar lá no fim da esteira. Então pro futuro já traria benefício. Só que para esse momento corrido, que é fim de março, né, esses ajustes que a galera espera, talvez fique um pouco complicado pra gente fazer tudo, testar. Acho que vai ficar um pouco corrido ali, mas daí você aí acho que vocês têm muita visão aí do fluxo. Vocês só vocês dão a opinião de vocês ali do que que vocês acham ali. A gente conversa junto com todo mundo e dá a visão de prazo,  
**Maicon Barbosa Fiuza:** Угу.  
**Guilherme Malinski:** como que vai ser tudo isso, sabe? Que daí a gente tenta negociar com a galera  
**Natan Rodrigues De Oliveira:** Ah, fechou. Tem um tem um outro ponto também,  
**Guilherme Malinski:** lá.  
**Natan Rodrigues De Oliveira:** é um ganho que a gente teria é com consignado, consignado todo mês ali por volta do dia 20, eles param a originação porque a data prévia entra em em virada de competência e aí se a gente deixar com que a BU eh manipule a gente para fazer o pagamento, é até melhor, tá?  
   
 

### 00:20:25

   
**Natan Rodrigues De Oliveira:** porque aí a gente não precisa colocar regra de negócio aqui dentro para eh para essa data de desembolso futuro.  
**Guilherme Malinski:** Sim.  
**Henrique Luiz Sousa:** Угу.  
**Natan Rodrigues De Oliveira:** Então, para esse ponto, eu vejo ganho. Eu só não entendi mesmo com essas questões aí de componentes associadas a esses eventos, mas aí nessa reunião a gente tira as dúvidas certinho?  
**Guilherme Malinski:** O componente do microfrontend você fala,  
**Natan Rodrigues De Oliveira:** Isso porque eh eh vocês estão falando de eventos e microfront eh eh  
**Guilherme Malinski:** tá?  
**Natan Rodrigues De Oliveira:** componente front ao mesmo tempo, só que esses esses eventos são específicos do back. Aí isso me confundi um pouco,  
**Henrique Luiz Sousa:** Tá?  
**Natan Rodrigues De Oliveira:** mas aí a gente conversa  
**Henrique Luiz Sousa:** É que tá relacionado com a os steps,  
**Natan Rodrigues De Oliveira:** depois.  
**Henrique Luiz Sousa:** né? Então, quando a gente atualiza a aquela aquele campo de step, tem um orquestrador que reage aos eventos dessa atualização. E aí esse orquestrador baseado no evento,  
**Natan Rodrigues De Oliveira:** Ah\!  
**Henrique Luiz Sousa:** ele dispara a próxima a próxima ação que tem que ser executada, né? Então ele atualiza a step, eh, lança ali o micro, sei lá, ele atualizar biometria.  
   
 

### 00:21:24

   
**Henrique Luiz Sousa:** Aí o o o quem tá lidando com essa com essa step definida carrega o microfrontend de biometria, segue até o fim, aí atualiza pra biometria concluída. Aí o orquestrador reage isso e fala: "Ah, então agora que concluiu biometria, vamos pro contrato". Aí ele ele e esse campo ele utiliza para orquestrar o a próxima tela, as coisas que têm que ser carregadas. Acho que tá dando um conflito em cima disso.  
**Natan Rodrigues De Oliveira:** Sim, até porque a gente a gente não tem muita tela depois que o cliente solicita contrato e eh confirma, né, a a revisão do contrato.  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** Aí a partir daí é tudo back end mesmo,  
**Henrique Luiz Sousa:** Sim,  
**Natan Rodrigues De Oliveira:** né? A gente não tinha essa noção de que a gente poderia ser  
**Henrique Luiz Sousa:** né? Depois que ele confirma o contrato,  
**Natan Rodrigues De Oliveira:** orquestrado.  
**Henrique Luiz Sousa:** aí a gente manda para ele lá o link via e-mail, via e-mail, né, do contrato para ele assinar e executa todas as os processos ali via back end,  
**Natan Rodrigues De Oliveira:** É.  
**Henrique Luiz Sousa:** né? Entendi.  
   
 

### 00:22:21

   
**Guilherme Malinski:** Então hoje, ô, ô, Natã, não tá tipo assim, por exemplo, esse aqui é o contract generation pend, não é isso? Não tá assim hoje.  
**Natan Rodrigues De Oliveira:** Não, não,  
**Guilherme Malinski:** Esse aqui é o completed, não é assim que funciona.  
**Natan Rodrigues De Oliveira:** esse esse é o completed. Esse é o completed,  
**Guilherme Malinski:** Esse é o complited.  
**Natan Rodrigues De Oliveira:** por exemplo.  
**Guilherme Malinski:** O pending não é essa tela,  
**Henrique Luiz Sousa:** Tá?  
**Natan Rodrigues De Oliveira:** Não.  
**Guilherme Malinski:** tá?  
**Natan Rodrigues De Oliveira:** M.  
**Guilherme Malinski:** É um ponto também que a gente precisa olhar lá  
**Henrique Luiz Sousa:** A gente tem algum Figma da das telas que a gente tem hoje  
**Guilherme Malinski:** para é  
**Henrique Luiz Sousa:** na Ah,  
**Guilherme Malinski:** essa aqui.  
**Natan Rodrigues De Oliveira:** E e isso daí é um figado,  
**Henrique Luiz Sousa:** mas não é não é essa daí porque essa tela não tem.  
**Natan Rodrigues De Oliveira:** né?  
**Henrique Luiz Sousa:** A primeira tela não tem. Eu queria um mais eis, sabe? o Figma do que a gente tem.  
**Natan Rodrigues De Oliveira:** Não,  
**Henrique Luiz Sousa:** E aí eu não sei se existe, mas a minha dúvida era mais essa,  
**Natan Rodrigues De Oliveira:** mas é é esse aí, ô Henrique.  
   
 

### 00:23:14

   
**Guilherme Malinski:** É essa  
**Henrique Luiz Sousa:** né? É esse aqui.  
**Natan Rodrigues De Oliveira:** São essas são nossas  
**Guilherme Malinski:** aqui,  
**Henrique Luiz Sousa:** Mas a gente só não tem a primeira a primeira tela não é dentro de contrac,  
**Natan Rodrigues De Oliveira:** telas,  
**Henrique Luiz Sousa:** ela é dentro de consignado. É isso.  
**Guilherme Malinski:** não, ela é de contract.  
**Henrique Luiz Sousa:** Estamos analisando seus dados.  
**Natan Rodrigues De Oliveira:** não é? Essa é a nossa já.  
**Guilherme Malinski:** Só que o que o Natan tá falando é que o step pending de contract generation não tá  
**Henrique Luiz Sousa:** Hã. Ah,  
**Guilherme Malinski:** associado a esse microfrontend aqui.  
**Henrique Luiz Sousa:** tá. Ah, saquei, saquei, saquei. Entendi.  
**Guilherme Malinski:** Então, possivelmente a gente teria que rever. Então, por exemplo, essa etapa aqui que deu erro, ele seria o contract generation rejected, sei lá. A gente tem que deixar bem definido aqui os steps de cada etapa do microfront também, sabe?  
**Henrique Luiz Sousa:** Uhum. Boa.  
**Guilherme Malinski:** Então esse aqui seria o pending. Se não deu certo, ele cai no rejected e quando completou mostra a tela de revisão.  
   
 

### 00:24:00

   
**Guilherme Malinski:** Aí aqui já seria o momento que eu tô aguardando uma assinatura, então que seria o contra signature e pending. Aí o cara assinou no e-mail, vai para completed. Sei lá, né? Não, aqui não tem.  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** Ou é sim ou não, né? Enfim, tem essa jornadinha já é nossa,  
**Henrique Luiz Sousa:** Tá  
**Guilherme Malinski:** mas a gente já teria que atrelar também os steps dentro de cada microfont,  
**Henrique Luiz Sousa:** bom.  
**Guilherme Malinski:** dentro de cada tela do frontend.  
**Henrique Luiz Sousa:** Ah,  
**Guilherme Malinski:** Aqui viajei não,  
**Henrique Luiz Sousa:** entendi. Não, beleza. É,  
**Guilherme Malinski:** né, Natã? A gente teria que fazer esse ajustezinho também,  
**Henrique Luiz Sousa:** beleza.  
**Natan Rodrigues De Oliveira:** Não é isso mesmo.  
**Guilherme Malinski:** né?  
**Natan Rodrigues De Oliveira:** É isso mesmo. A gente só precisa entender certinho com o pessoal do orquestrador,  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** Tá.  
**Natan Rodrigues De Oliveira:** porque a gente pensou nesses eventos focados em backend,  
**Guilherme Malinski:** Backend. Perfeito.  
   
 

### 00:24:42

   
**Guilherme Malinski:** Não,  
**Natan Rodrigues De Oliveira:** cara.  
**Guilherme Malinski:** e não tava errado, tá? Eu acho que na primeira forma que a gente construiu, tá perfeito.  
**Natan Rodrigues De Oliveira:** Uhum.  
**Guilherme Malinski:** É que vai ter esse orquestrador lá.  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** E aí é f\*\*\*, mano. Também não queria fazer agora isso aí, né? Isso aí traz um ganho pra gente,  
**Henrique Luiz Sousa:** O,  
**Guilherme Malinski:** mas corrido assim, eu não sei.  
**Natan Rodrigues De Oliveira:** É,  
**Guilherme Malinski:** Eu vou marcar essa aí.  
**Henrique Luiz Sousa:** e o duro é o duro é que a gente ainda tem que fazer uma o ajuste mantendo a compatibilidade com a  
**Natan Rodrigues De Oliveira:** pode com benefício.  
**Henrique Luiz Sousa:** esteira antiga, entendeu? Eh, a gente trocar os status agora da tabela lá de da LOA, mexer naquilo ali significa impacto na esteira antiga também. Então, a auto vai ter que adaptar isso aqui lá do lado deles, essa orquestração,  
**Guilherme Malinski:** Ah, não, boa.  
**Natan Rodrigues De Oliveira:** M.  
**Guilherme Malinski:** Ele falou uma coisa legal aqui que eu anotei. Eu não sei aonde eu anotei agora,  
   
 

### 00:25:19

   
**Henrique Luiz Sousa:** né?  
**Guilherme Malinski:** mas eles comentaram que daria pra gente segmentar uma esteira da outra ali, porque uma ela vai ouvir evento e a outra vai ser acionar o end point, né?  
**Henrique Luiz Sousa:** Mum.  
**Guilherme Malinski:** Porque hoje lá em alta a gente aciona os end points e eles vão fazendo todo o trabalho ali, né, de dos steps.  
**Henrique Luiz Sousa:** Tá  
**Guilherme Malinski:** E aí nessa nova seria por evento, né? Então,  
**Henrique Luiz Sousa:** boa.  
**Guilherme Malinski:** auto manda o evento contract generation pending, a gente recebe, faz o que tem que fazer, sabe? Então, terei que ter um if lá.  
**Henrique Luiz Sousa:** Tá,  
**Guilherme Malinski:** O Renan falou,  
**Henrique Luiz Sousa:** entendi.  
**Guilherme Malinski:** eu não gosto porque o Aurélio já não gosta também,  
**Henrique Luiz Sousa:** E não eh.  
**Guilherme Malinski:** né, de duas esteira rodando. Ele vai falar ruim lá pra gente,  
**Natan Rodrigues De Oliveira:** Pode crer.  
**Henrique Luiz Sousa:** Ah,  
**Natan Rodrigues De Oliveira:** Pode crer.  
**Henrique Luiz Sousa:** o Aurélio não vai nem querer aprovar isso,  
**Guilherme Malinski:** mas não mesmo,  
**Henrique Luiz Sousa:** cara.  
**Natan Rodrigues De Oliveira:** Ja.  
**Henrique Luiz Sousa:** Vale a gente pôr Aurélio ness nesse papo também, viu, Gui?  
   
 

### 00:26:04

   
**Guilherme Malinski:** tá? Eu vou criar aqui,  
**Henrique Luiz Sousa:** É.  
**Guilherme Malinski:** eu já vou falar para eles que é legal a gente conversar e aí eu marco aqui pra gente abrir essa essa visão aí de como que  
**Henrique Luiz Sousa:** Aham.  
**Maicon Barbosa Fiuza:** بس  
**Guilherme Malinski:** tá.  
**Henrique Luiz Sousa:** Tá. Eh, eu, a gente tinha tem a plan hoje à tarde, mas eu acho que isso meio que vai definir o que que a gente vai fazer na próxima  
**Guilherme Malinski:** Vai. Exato.  
**Henrique Luiz Sousa:** semana, né? Então,  
**Guilherme Malinski:** Exatamente.  
**Henrique Luiz Sousa:** é, eh, cara, eu queria trazer o Aurélio para esse papo também com o pessoal.  
**Guilherme Malinski:** Vou  
**Henrique Luiz Sousa:** Eh, só que o Aurélio acho que não vem, não consegue ir hoje, hoje à tarde.  
**Guilherme Malinski:** levar  
**Henrique Luiz Sousa:** Eh, a minha proposta ia ser pra gente fazer ali das três às 3 às 4 esse papo com eles, que era o horário que a gente tinha ali para fazer o o a planning, né?  
**Guilherme Malinski:** sim.  
**Henrique Luiz Sousa:** Mas é,  
**Guilherme Malinski:** Aurélio,  
**Henrique Luiz Sousa:** então, né? Pode ser, acho que pode ser.  
   
 

### 00:26:57

   
**Henrique Luiz Sousa:** Põe. Ah,  
**Guilherme Malinski:** qualquer coisa depois eu peço pro Renan dar uma falada a sócio com  
**Henrique Luiz Sousa:** eh, validar com Aurélio. É.  
**Guilherme Malinski:** isso. Só ele e o e o  
**Henrique Luiz Sousa:** Ah, ou eu chamo Aurélio também aqui.  
**Natan Rodrigues De Oliveira:** О.  
**Guilherme Malinski:** Aurélio,  
**Henrique Luiz Sousa:** Tá bom. Marca esse primeiro papo. Pode ser, pode ser às três.  
**Guilherme Malinski:** tá?  
**Henrique Luiz Sousa:** Aí a gente move o nosso, a nossa planning para amanhã e aí já baseado no que sair dessa conversa, a gente consegue planejar as próximas atividades que a gente vai fazer.  
**Guilherme Malinski:** Так.  
**Henrique Luiz Sousa:** Deixa eu ver. Ó, o Aurélio colocou que ele fica que ele sai às 4, então dá dá para tentar ver se ele consegue entrar nessa também.  
**Guilherme Malinski:** É, o f\*\*\* é que eles vão ter uma lá, não vai dar das três às quatro o time tem uma lá,  
**Henrique Luiz Sousa:** Hã.  
**Guilherme Malinski:** o Renan e o Marcelinho.  
**Henrique Luiz Sousa:** Hã. Mas você sabe do que que é?  
**Guilherme Malinski:** Sei é do novo autoecut de crédito, né?  
   
 

### 00:27:52

   
**Guilherme Malinski:** Eles vão falar com o time de crédito lá,  
**Henrique Luiz Sousa:** Putz.  
**Guilherme Malinski:** o Tega, a Miriam e tá todo mundo com acept aqui.  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** O Ronaldo vai também, Flávio, o diretor também vai todo  
**Henrique Luiz Sousa:** Hum. Tá bom.  
**Guilherme Malinski:** mundo.  
**Henrique Luiz Sousa:** É, não vai ter jeito. E se fosse, sei lá, mais cedo, às  
**Guilherme Malinski:** É, tem das duas as três,  
**Henrique Luiz Sousa:** duas?  
**Guilherme Malinski:** mas aí o Natan tem a de crédit car, né?  
**Natan Rodrigues De Oliveira:** A gente a gente pode se dividir.  
**Henrique Luiz Sousa:** Eh, cara, era importante, seria importante você participar dessa, Natã, a de credicar. Tá, então puxa para amanhã.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Henrique Luiz Sousa:** Ô, ô, ô, Gui,  
**Natan Rodrigues De Oliveira:** Ча.  
**Henrique Luiz Sousa:** amanhã pela manhã aí tenta pôr,  
**Guilherme Malinski:** Так.  
**Henrique Luiz Sousa:** sei lá, em no nos primeiros horários ali entre as entre as após a partir das 9 e se se eu tiver algum conflito de agenda nosso, eu a gente remarca. Então, pode ser daily de time, a gente a gente move um pouquinho, né?  
   
 

### 00:29:08

   
**Guilherme Malinski:** Tá,  
**Henrique Luiz Sousa:** Ou alguma coisa assim.  
**Guilherme Malinski:** vou vou marcar no horário da nossa daily de contracts, que é o horário que vai a galera vai conseguir remarcar que tem o Anaw do Renan e do Marcelinho,  
**Henrique Luiz Sousa:** Hum.  
**Guilherme Malinski:** eles vão remarcar e aí a gente remarca um pouquinho depois talvez a nossa daily de contracts aqui do meio-dia ao meioia e meio,  
**Henrique Luiz Sousa:** Beleza. Beleza.  
**Guilherme Malinski:** se der,  
**Henrique Luiz Sousa:** É,  
**Guilherme Malinski:** vou marcar das 11 ao meio-dia,  
**Henrique Luiz Sousa:** qualquer coisa a gente pode até fazer a dele assíncrona,  
**Natan Rodrigues De Oliveira:** Eu  
**Henrique Luiz Sousa:** né?  
**Guilherme Malinski:** pode ser, não tem problema.  
**Henrique Luiz Sousa:** Aí a gente tem um faz um planning à tarde.  
**Guilherme Malinski:** pouca coisa no Word.  
**Maicon Barbosa Fiuza:** Mhm.  
**Guilherme Malinski:** É,  
**Henrique Luiz Sousa:** É bom.  
**Guilherme Malinski:** sim. Fechado. Eu já marquei aqui já.  
**Henrique Luiz Sousa:** Beleza,  
**Guilherme Malinski:** E aí a gente só refina com a galera lá. Vou precisar de de muito apoio que eu não tô entendendo nada, galera.  
**Natan Rodrigues De Oliveira:** também preciso de muito apoio,  
   
 

### 00:29:46

   
**Henrique Luiz Sousa:** boa.  
**Natan Rodrigues De Oliveira:** tá?  
**Guilherme Malinski:** Tá bom,  
**Henrique Luiz Sousa:** Todo mundo junto.  
**Guilherme Malinski:** pode deixar.  
**Maicon Barbosa Fiuza:** Vamos.  
**Henrique Luiz Sousa:** Então,  
**Guilherme Malinski:** Estamos todo mundo junto nesse mesmo barco  
**Henrique Luiz Sousa:** eh, uma última dúvida rápida.  
**Guilherme Malinski:** aí.  
**Henrique Luiz Sousa:** Eh, a gente só eles, o pessoal lá me fez uma pergunta e eu fiquei um pouco fiquei, eu respondi, mas eu fiquei na dúvidas. Queria queria só confirmar para morrer de certeza. A política de contrato é executada antes de da gente de chamar de chamar a gente, né? E executa a política de contrato,  
**Guilherme Malinski:** Isso,  
**Henrique Luiz Sousa:** valida a elegibilidade, aí depois chama a gente.  
**Guilherme Malinski:** isso,  
**Henrique Luiz Sousa:** É isso, né?  
**Guilherme Malinski:** isso.  
**Henrique Luiz Sousa:** Boa,  
**Guilherme Malinski:** Eles vão rodar. É,  
**Henrique Luiz Sousa:** boa.  
**Guilherme Malinski:** na verdade eles fizeram uma um negocinho lá que eles vão antecipar algumas regras da política de contrato antes de iniciar novo fluxo de auto.  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** E aí depois que coletou a chave Pix, antes de chamar a experiência aqui de contracts, eles vão rodar novamente usando o caixamento de informação, né, do que rodou lá no início do fluxo.  
   
 

### 00:30:38

   
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** Rodar só o que faltou para ter informação de aprovado ou não para chamar o contrato.  
**Henrique Luiz Sousa:** Ah, beleza. Boa.  
**Guilherme Malinski:** Aí entra nós aqui.  
**Henrique Luiz Sousa:** Maravilha. Então,  
**Guilherme Malinski:** E aí é bem aí também que eles querem, por isso que eles querem também ter esse esse esquema de evento, tipo,  
**Henrique Luiz Sousa:** obrigado,  
**Guilherme Malinski:** eles querem deixar uma coisa mais flexível. Pô, será que eu quero chamar contraxo incluso agora ou eu quero deixar para depois se acontecer alguma coisa no meio do fluxo? Por exemplo, depois que eu terminei de gerar o contrato e se eu não quiser esperar a assinatura, se eu não quiser mandar para ele já o contrato, eu quero rodar uma outra política, sei lá, entendeu?  
**Henrique Luiz Sousa:** entendi.  
**Guilherme Malinski:** Fala aí, Natã.  
**Henrique Luiz Sousa:** Tá.  
**Natan Rodrigues De Oliveira:** Não. Beleza, gente, entendi. Eh, só um ponto que eu queria puxar aqui um pouco mais de eh de de outro assunto. Eu queria entender com vocês como é que tá a expectativa de tarefas, de demandas que a gente vai ter, eh, já considerando essa essa alteração do fronte,  
   
 

### 00:31:29

   
**Henrique Luiz Sousa:** Угуm.  
**Natan Rodrigues De Oliveira:** mas porque eu queria já aproveitar pra gente fazer alteração de banco neste momento. Por que eu digo isso, ô, Henrique? Porque como a gente vai ter um end point novo, uma esteira nova, totalmente novo, aí eu já queria ver de colocar isso em um outro reposto, em um outro banco de dados pra gente matar o o mongo. Eh, primeiro, você acha que dá, que faz sentido, que a gente tem capacity para isso?  
**Henrique Luiz Sousa:** Cara, eu acho que não, tá? Tô falando um acho, tá? Eh, eu também gostaria muito já de sair do mongo em todos os os times que eu tô. Já já a gente ir pro pro padrão. Mas e eh vamos fazer o seguinte, vamos eh eu marquei a próxima planning até com um tempo de 1 hora de de, aliás, eu não sei o que que eu fiz que eu zoei aqui o meu horário. Eh, bom, eu marquei a planning com 1 hora de duração. Aí a gente analisa um pouco melhor o nosso o nosso  
**Guilherme Malinski:** Eu  
**Henrique Luiz Sousa:** backlog, as coisas que a gente tem que fazer, tá? Eh, a gente precisa tá garantir a eh que tá tudo certo para V1.  
   
 

### 00:32:51

   
**Henrique Luiz Sousa:** E aí acho que vale a gente dar uma uma repassada já junto com o Gui nas telas que a gente tem. Se a gente conseguir até abrir stage mesmo ali a a experiência para do nosso microfrontend pra gente revisar isso e fechar. Eh, a gente mata mata todas as demandas da V1 e vamos olhar paraa V2. Eh, a V2 já tem uma data dele, do pessoal de auto de expectativa dela.  
**Guilherme Malinski:** tenho aqui world map, eu só vou revisar aqui que é a da assinatura em tela,  
**Henrique Luiz Sousa:** É, aí você compartilha com a gente,  
**Guilherme Malinski:** né?  
**Henrique Luiz Sousa:** por favor, a expectativa da da V2. Aí o que que a gente faz? A gente olha para V1, olha as atividades que tem para V2 para fazer. E aí, baseado nisso, a gente eh a gente pensa ali no momento em que a gente consegue trazer essa migração de banco,  
**Natan Rodrigues De Oliveira:** De  
**Henrique Luiz Sousa:** tá? Acho que é o melhor caminho aí pra gente não impactar alto e conseguir  
**Natan Rodrigues De Oliveira:** boa.  
**Henrique Luiz Sousa:** organizar também os nossos débitos técnicos.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** Fechou? Pode ser essa data pode ser até para amanhã. Ô, ô, Gui, tranquilo. Mas é mais pra gente olhar isso no horário da planning.  
   
 

### A transcrição foi encerrada após 00:34:30

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr