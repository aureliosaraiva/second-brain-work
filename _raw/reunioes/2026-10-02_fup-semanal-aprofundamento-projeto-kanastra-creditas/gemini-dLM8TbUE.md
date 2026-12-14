# **ð Observações**  

 out. 2, 2026

## **FUP semanal - Aprofundamento projeto Kanastra-Creditas**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com) [Erica De Goes Stols](mailto:erica.stols@creditas.com) <thiago.caetano@kanastra.com.br> [Ana Lucia](mailto:ana.lucia@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Lucas Giampietri](mailto:lucas.giampietri@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Rafael Macedo](mailto:rafael.macedo@creditas.com) <manuel.netto@kanastra.com.br> <daniel.bastos@kanastra.com.br> [~~Kaique Alves~~](mailto:kaique.alves@creditas.com) [~~Maria Cazorla~~](mailto:maria.cazorla@creditas.com) [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com)

Anexos [FUP semanal - Aprofundamento projeto Kanastra-Creditas](https://calendar.google.com/calendar/event?eid=bzJyODA0bzY5ZGJxMjN0NnU0NGtvM2kzcjJfMjAyNjEwMDJUMTczMDAwWiBlcmljYS5zdG9sc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?usp=drive_web&tab=t.kcbjt8li7l3k) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/18e08haUG88GeUMZW-xIELeMsP6VgKTS4SDSYEvu9P5U/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Reunião discutiu integração técnica com Angar e PDD via API e CERC.  
  
**Integração com a Angar**  
Ordem de lançamento dos fundos foi ajustada para priorizar Auto 11 devido a riscos de prazo.  
  
**Atualização de PDD**  
Ajuste no sistema foi concluído para marcação de PDD utilizando base enviada.  
  
**Inconsistências na CERC**  
Contratos desconciliados na CERC serão cancelados para reduzir custos de transação.

  
  

### **Decisões**

## **Alinhada**

  - **Nova ordem de migração dos fundos** Ficou alinhada a definição da nova sequência de migração dos fundos para Escale 11, Tempos 4, Tempos 2 e Auto 10.
  - **Cronograma de transferência dos fundos** Ficou acordado realizar a transferência dos fundos Auto 8 e Auto 9 dentro do mês, aplicando cinco dias de operação paralela com a outra administradora após a limpeza do passivo.

  
  

### **Próximas etapas**

  - \[Thiago Caetano\] Contatar Angar: Realizar contato na segunda-feira para agendar reunião introdutória entre os times de tecnologia.
  - \[Thiago Caetano\] Analisar reestruturação: Verificar o fluxo de marcação de PDD para o novo caso de reestruturação até segunda-feira.
  - \[Rafael Macedo\] Revisar CERC: Identificar e cancelar contratos presentes exclusivamente na plataforma CERC para reduzir custos operacionais.
  - \[Rafael Macedo\] Alinhar transferência: Confirmar com Gabriela detalhes sobre a limpeza de passivo e o cronograma de movimentação dos fundos.

  
  

### **Detalhes**

  - **Liberação de Jonathas da Reunião**: Thiago Caetano verificou se havia pessoas da área de auditoria e contabilidade presentes na chamada para decidir se Jonathas poderia ser liberado. Como não havia participantes dessas áreas, Thiago Caetano comunicou a liberação de Jonathas, que encerrou a participação na reunião ([00:00:01](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.rsx27ssvw7qf)).
  - **Integração com a Angar e Cronograma de Lançamento dos Fundos**: Elisa Basbaum De Souza Vieira questionou o andamento da comunicação com a Angar para a troca da API do lado deles, o que impactaria diretamente a ordem de lançamento dos fundos, prevista inicialmente entre Auto 11, Auto 10, Tempos 4 e Tempos 2 ([00:02:31](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.nvyexft11618)) ([00:05:50](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.9xhrkwwoxini)). Thiago Caetano explicou que a movimentação interna foi realizada para iniciar os contatos na semana seguinte, visando agilizar a integração técnica ([00:03:52](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.mrxusq6487lf)). Ana Lucia apontou que havia um risco alto nos prazos, e o grupo concordou que, se necessário, a ordem dos tombamentos poderia ser alterada para priorizar o Auto 11 e deixar o Auto 10 por último, o que Rodrigo Silva De Carvalho e Rafael Macedo confirmaram não impactar o desenvolvimento ([00:04:50](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.giapdwujx4sv)). Adicionalmente, Elisa Basbaum De Souza Vieira esclareceu que o fluxo com a Angar continuará por arquivo, exceto pela sessão que exigirá a nova API ([00:07:06](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.dp6wojio8tbc)).
  - **Justificativa da Angar para Validação Própria**: Thiago Caetano questionou os motivos pelos quais a Angar recusou utilizar a validação na plataforma da empresa ([00:07:06](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.dp6wojio8tbc)). Rafael Macedo respondeu que a Angar argumentou que realizar o procedimento na plataforma não caracterizava o gestor realizando a validação, além da necessidade de alimentar o sistema próprio com as operações. Thiago Caetano discordou do argumento de descaracterização, apontando que outras gestoras externas utilizam o sistema, mas encerrou o tópico após Rafael Macedo relatar que a posição da Angar foi irredutível após várias tentativas de negociação ([00:08:02](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.pwgxe8w3v2mm)).
  - **Marcação de PDD e Tratamento de Reestruturação**: Elisa Basbaum De Souza Vieira cobrou atualizações sobre as demandas de PDD, e Thiago Caetano informou que o ajuste no sistema foi concluído e validado pela manhã para a marcação da PDD de ambos os fundos utilizando a base enviada por Rafael Macedo. Em relação ao novo caso de reestruturação com prazo de conclusão em 15 de janeiro, Thiago Caetano assumiu que não havia analisado os detalhes a fundo, comprometendo-se a trazer uma resposta na segunda-feira ([00:09:04](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.ohci9irkerco)). Rafael Macedo e Elisa Basbaum De Souza Vieira discutiram se o volume dessas operações permitiria o uso da API para evitar problemas de troca de arquivos, decidindo verificar o volume primeiro para definir se aguardariam a migração do fundo ([00:11:06](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.aelak7a103lq)).
  - **Transferência de Fundos e Limpeza de Passivo**: Daniel Bastos levantou dúvidas sobre as transferências e a movimentação de passivo relacionada à ata do Auto 8 ([00:11:55](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.uhd3kajyzy5g)). Thiago Caetano explicou que o fundo SIG 5 fará um aporte na sub para gerar caixa e limpar as superiores, garantindo que o passivo será limpo antes da transferência. Daniel Bastos sugeriu estabelecer um prazo de cerca de cinco dias de operação paralela com a administradora anterior após esse movimento, repetindo o processo para o Auto 9, com concordância de Rafael Macedo ([00:12:55](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.rj5lao79ypxu)). Adicionalmente, Daniel Bastos informou que a ata já foi enviada ao jurídico para análise, podendo viabilizar a transferência já na semana seguinte ([00:13:51](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.rgui4fglnzlu)).
  - **Gestão de Contratos e Inconsistências na CERC**: Rafael Macedo questionou o procedimento aplicável à CERC durante as incorporações de fundos, ao que Daniel Bastos e Thiago Caetano explicaram que ocorre a transferência e incorporação da carteira. Thiago Caetano apontou que o fluxo da CERC apresenta erros recorrentes, e Rafael Macedo alertou sobre a existência de diversos contratos desconciliados na CERC para o Auto Veículos, Auto 9 e Auto 8 ([00:14:36](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.z6b5ghpq7vfr)). Para mitigar problemas, Thiago Caetano sugeriu que a contraparte identifique e cancele os contratos que estão apenas na CERC sem conciliação de parcelas, o que reduziria custos de transação e do Tempos, e Rafael Macedo se comprometeu a verificar essa frente na semana seguinte ([00:15:33](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.s9b9wkclmfs2)).
  - **Atualização sobre IDT e Gestão de Lastros**: Daniel Bastos questionou se os fundos possuem registro na IDT, e Rafael Macedo confirmou que o tombamento do legado já foi realizado na IDT e que a equipe de lá está ciente da necessidade de formalização da incorporação. Thiago Caetano e Rafael Macedo discutiram o fluxo técnico, esclarecendo que o processo exigirá apenas a mudança de titularidade e do criador para o Tempos 2 no mesmo repositório, tornando a operação mais simples do que na CERC ([00:16:34](https://docs.google.com/document/d/18YqDfg5O7RV9a5HKUlibiid7Ofh5mvbbJeOdLM8TbUE/edit?ouid=108913238464406425154#heading=h.lsxq6oqyoh5v)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=v9EP3dimBILXTydxApkmDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 2, 2026

## **FUP semanal - Aprofundamento projeto Kanastra-Creditas - Transcrição**

### **00:00:01**

  

**Rodrigo Silva De Carvalho:** E aí, pessoal? Boa tarde,

**Rafael Macedo:** Boa tarde,

**Elisa Basbaum De Souza Vieira:** Tá.

**Ana Lucia:** Tudo bom, pessoal? Yeah.

**Daniel Bastos:** Ar mais alguém aqui? M.

**Jonathas:** Certo.

**Thiago Caetano:** E aí, Jonas? Firme?

**Jonathas:** Beleza. E vocês?

**Thiago Caetano:** É sim.

**Daniel Bastos:** Boa. Да.

**Rafael Macedo:** Tudo certo também por aqui.

**Thiago Caetano:** Beleza. Ah, sabe se o se alguém de auditoria e contabilidade vai entrar aqui hoje? Senão eu vou liberar o o Jonatas.

**Rafael Macedo:** Cara, aqui do nosso lado acho que não tem nem ninguém no convite. Tá bom. Só tinha a Maria, mas ela recusou.

**Thiago Caetano:** Tinha, tinha um Kaiquetambém. Ele tá de férias.

**Rafael Macedo:** C tá recusado aqui também. Tá fora.

**Thiago Caetano:** É isso, então, Johnny tá liberado.

**Jonathas:** Boa. Beleza, pessoal. Aluma coisa tô feliz like aqui. Valeu. Tchau.

**Thiago Caetano:** Valeu,

**Jonathas:** Tcho.

**Thiago Caetano:** turma. Acho que a gente, esse fórum aqui é mais para para se atualizar, né?

  
  

### **00:02:31**

  

**Thiago Caetano:** todos a as áreas aqui. Eh, acho que a gente tá bem atualizado ali, né, do teve a reunião quarta-feira, então acho que a gente não precisa entrar tanto no detalhe. Eu queria só eh perguntar se tem alguma coisa que vai fugir, né, da dos prazos estipulados, se mudou alguma coisa de quarto para cá, eh, se os testes estão indo bem e se tem alguma coisa que a gente precisa fazer aqui para ajudar vocês aí também, tá?

**Elisa Basbaum De Souza Vieira:** Boa. Eh, tá tudo encaminhado aí. Que eu queria ver com você, Thiago,é os pontos que a gente falou na quarta. Eu queria ver se se conseguiu avançar ou pelo menos ter uma previsão, alguma resposta que era o ponto da angli de falar com eles para eles terem que trocar a PI lá do lado deles também,

**Thiago Caetano:** Sim.

**Elisa Basbaum De Souza Vieira:** porque aí dependendo da resposta da angá, a gente vai precisar trocar a ordem de quais fundos a gente vai fazer, porque a que a gente tinha falado era auto 11, alto 10, tem pros quatro, tem pros dois, mas se a angar não tiver pronta para para ali na próxima semana do dia 13, então ali pro dia 20, 21, não, 19, desculpa, ali pra semana do dia 19. Aí a gente vai ter que trocar a ordem do da do nosso Лауч.

  
  

### **00:03:52**

  

**Thiago Caetano:** Boa. O o Rafa tem até mais propriedade para falar que eu, porque ele conversou com o time deles lá, mas do nosso lado, eh, a gente tem um time específico aqui de implantação que fica disponível quando é migração, é diferente de quando é criação, né? Igual o caso de vocês que estão se integrando, quando eles já, como eles já são integrados, o processo é bem mais rápido, né? meio que muda as rotas ali, muda a documentação, mas é um processo mais rápido. A gente tem um time específico só para atender esse tipo de caso. Eh, e aí a partir de semana que vem a gente vai entrar em contatos com eles, vai puxar para fazer o mais rápido possível. Porém, eu acho que o Rafa falou aí, Rafa, me complementa aqui, que eles tinham dado uma previsão de duas ou três semanas, se eu não me engano, né?

**Elisa Basbaum De Souza Vieira:** É, não, isso eu foi que eles passaram pra gente na segunda, porque eu questionei isso, eles falaram que as print deles são duas semanas e aí a próxima começaria na outra semana, né?

  
  

### **00:04:50**

  

**Elisa Basbaum De Souza Vieira:** Então, na semana do dia 13 mesmo. Aí, só que a gente não mandou nada para eles porque a gente não sabia o que que eles já tinham, o que que eles precisariam trocar. Aí você falou que conseguia falar com eles. Aí eu queria ver se tinha andado isso já.

**Thiago Caetano:** É, não,

**Elisa Basbaum De Souza Vieira:** Só pra gente saber aqui do nosso lado a ordem.

**Thiago Caetano:** eu movimentei mais internamente, tá? Comuniquei os times aqui, falei: "Turma, mudou o fluxo auto 10, Angar vai ter que se integrar com a gente, a gente precisa puxar eles aí para semana que vem, call os recorrentes, etc, enviar documentação para eles começarem a se integrar." Então, o plano de ação é mais começar na segunda mesa, tá, Elisa?Aí eu vou tentar falar com ele na segunda cedo para ver se a gente já faz o primeiro call introdutório na segunda à tarde entre os times de tecnologia, tá?

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Ana Lucia:** Mas dados nossos prazos, eu entendo que aqui tem um risco alto, certo?

  
  

### **00:05:50**

  

**Thiago Caetano:** É, mas se precisar a gente muda a ordem dos tombamentos, né? Eu não sei quão oneroso é para vocês aí, mas faria auto 11 os tempos e por último auto 10.

**Ana Lucia:** Eu preciso de apoio do time. Entendo que a questão da ordem era mais por causa dos volumes, né, que a gente tava indo meio que na sequência. M.

**Thiago Caetano:** Sim.

**Rodrigo Silva De Carvalho:** É, não impacta o desenvolvimento em si, mas aí tentinhar aqui com Macedo e time para entender o impacto de trocar, né, a migração de um fundo pelo outro, o início, pelo menos pro desenvolvimento não faz muita diferença.

**Thiago Caetano:** Esse

**Rafael Macedo:** Pra gente também não tem muito impacto não, viu? R, acho que a gente já tava até meio que alinhando ali junto com Elisa que talvez seria o último a gente fazer a virada, né? Então, OK.

**Rodrigo Silva De Carvalho:** Beleza.

**Elisa Basbaum De Souza Vieira:** É da escaria 11, tempos 4, tempos 2 e auto 10.

**Thiago Caetano:** Eh, só para eu para eu ficar informado aqui, como é que vai funcionar o envio de vocês para Angar?

  
  

### **00:07:06**

  

**Thiago Caetano:** também vai ser via PI. Vocês vão se integrar com eles.

**Elisa Basbaum De Souza Vieira:** Não vai seguir por arquivo igual é hoje. Eles não têm API ainda desenvolvido.

**Thiago Caetano:** Ah, mas é só é só fluxo de sessão, né? É só compra mesmo.

**Elisa Basbaum De Souza Vieira:** Uhum.

**Thiago Caetano:** Ele só faz validação de critério.

**Elisa Basbaum De Souza Vieira:** É.

**Thiago Caetano:** Então, todos os fluxos vocês vão encaminhar pra gente normalmente, né? Só a sessão que a gente vai receber da Angar.

**Elisa Basbaum De Souza Vieira:** Isso. A sessão continua sendo exatamente como é hoje. A única diferença é que a vai precisar trocar a forma que vocês se comunicam, que aí ele falou que já é a PI, aí a troca para outra PI e é o resto tudo minha normal.

**Thiago Caetano:** Boa. Beleza.

**Elisa Basbaum De Souza Vieira:** M.

**Thiago Caetano:** Melhor sim. Ô, Rafa, você entrou num detalhe com eles do por que eles não conseguem usar a nossa validação?

**Rafael Macedo:** Tanto eu quanto Elisa, tá bom?

  
  

### **00:08:02**

  

**Rafael Macedo:** Ti, eles trouxeram muito que fazendo na plataforma de vocês não caracteriza o gestor realizando a validação, tá bom? Inclusive a gente trouxe que seriam os mesmos critérios e no final eles teriam uma tela de aprovação e ainda assim eles querem rodar no sistema deles. Eu imagino que além disso deve ter o ponto de alimentar o sistema deles com as nossas operações, né? Então seria já uma forma de ter os dados correndo ali no sistema deles, mas a gente levou, tá bom?

**Thiago Caetano:** Boa sobre sistema,

**Rafael Macedo:** Mas eles foram bem taxativos em relação a isso.

**Thiago Caetano:** eu concordo, né? Eles têm que ter o dado lá. Isso poderia ser algo pós sessão, mas sobre descaracterizar gestores, não é verdade não, tá? Eh, a gente tem vários fundos de gestoras externas e eles são os únicos que não fazem validação conosco. Os gestores fazem a validação aqui. Sim, mas beleza. Era mais para entender mesmo. Eh, obrigado aí.

**Rafael Macedo:** A gente tentou uma, duas, três vezes ali na reunião de formas diferentes para ver se mudava a opinião e não não conseguimos, tá?

  
  

### **00:09:04**

  

**Thiago Caetano:** Tranquilo. Eh, boa. Acho que acho que do meu lado não tem mais ponto, tá, turma? Se alguém tiver mais algum ponto aí.

**Elisa Basbaum De Souza Vieira:** É, eu queria ver das banguelas. Minha eu hiperfoco aqui com você, Thiago.

**Thiago Caetano:** Eu,

**Ana Lucia:** Nosso novo hiperfoco.

**Elisa Basbaum De Souza Vieira:** É.

**Thiago Caetano:** cara, eu escutei tanto essa palavra nas duas últimas semanas, mas eu peço até desculpa, mas eu adiantei com o Rafa aqui antes de vocês entrar, porque o Neto tinha acabado de me ligar para falar disso. Eh, ajustou do nosso lado, não sei se vocês viram a resposta lá, a gente conseguiu fazer o ajuste ali no sistema. Eh, e aí a gente vai fazer aquela base que o Rafa enviou pra gente hoje para ambos os fundos, né? Fazer a marcação da PDD daqueles caras. Eh, a gente validou alguns contratos, então sim, já tá funcionando. A gente validou hoje pela manhã. Agora, daquele novo caso lá da reestruturação, eles, eu confesso que eu não parei para olhar ainda no detalhe, tá?

  
  

### **00:10:10**

  

**Thiago Caetano:** Mas eu faço isso para segunda-feira. Com certeza. Eu vou até anotar aqui na minha agenda para eu não esquecer,

**Elisa Basbaum De Souza Vieira:** Tá,

**Thiago Caetano:** tá?

**Elisa Basbaum De Souza Vieira:** por favor, porque esse, como a gente quer reestruturar no dia 15, é importante a gente saber se o fluxo que já tá, né, definido ali da marcação serve, que aí se for aquele a gente já tem um caminho ou você vai ter que mudar alguma coisa do que do que já existe, porque aí a gente vai ter que desenvolver aqui em uma semana só.

**Thiago Caetano:** Posso mandar? É, não deveria ter trago isso já para você hoje, tá?

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Thiago Caetano:** Mas a gente, eu trago uma resposta assim que ali para vocês.

**Elisa Basbaum De Souza Vieira:** Beleza.

**Thiago Caetano:** Provavelmente vai surgir dúvidas no meio do caminho, então acho que vai gerar uma discussão ali, tá?

**Elisa Basbaum De Souza Vieira:** Ah, beleza. Aí se quiser também a gente puxa a conversa. Enfim, é que esse assunto a gente precisa ser rápido porque o prazo que a gente tem é curto.

  
  

### **00:11:06**

  

**Thiago Caetano:** Beleza.

**Rafael Macedo:** Tem ideia de volume ali?

**Elisa Basbaum De Souza Vieira:** Eu não ve,

**Rafael Macedo:** Eu

**Elisa Basbaum De Souza Vieira:** não sei quanto tem na Kanastradaquele daquele lote. Mas é que como vai ser uma coisa todo mês, né? Então em algum momento algum contrato vai est vai est num tempos com certeza absoluta.

**Rafael Macedo:** ia perguntar se a gente não conseguiria fazer ele já via PI, tá bom? pra gente não esbarrar nos problemas que a gente tem ali na troca de arquivo, sistema que processa, outro que não processa. Eu sei que a gente não vai ter feito o tombamento ainda, mas se os testes estão dando certo, que nem a gente tá acompanhando de Reneg, poderia ser a modalidade para não parar a operação. Tá bom?

**Elisa Basbaum De Souza Vieira:** É porque aí o fundo não vai ter migrado, né? O tempos dois,

**Rafael Macedo:** Verdade.

**Elisa Basbaum De Souza Vieira:** no tempos dois ele ficaria Dá para depois aí. Mas assim, eu acho que o que dá para ver é volume de quantos estão na canastra do daquele volume total.

  
  

### **00:11:55**

  

**Rafael Macedo:** Uhum.

**Elisa Basbaum De Souza Vieira:** Dep coisa a gente conversa ali com a Érica, com a Tati e tal, da gente segura esses, espera ter a migração do fundo e faz a a Reneg. Eu acho que a gente pode entender com eles.

**Rafael Macedo:** É, vamos ver o volume primeiro. A gente levanta ali. Mas era só para ter uma noção, um cheiro pelo menos.

**Elisa Basbaum De Souza Vieira:** Do meu lado era isso, gente.

**Thiago Caetano:** Boa, Dani. Tem algum ponto aí?

**Daniel Bastos:** Bom, eu queria tirar uma dúvida rapidinho só sobre as transferências com você, Rafa. Eh, eu vi que vocês mandaram o primeiro, foi a Gabriela, né, que mandou o primeiro,

**Rafael Macedo:** Isso.

**Daniel Bastos:** a a primeira ata do, eu acho que é do auto oito. Eh, eu não entendi se o movimento de passivo que tá tendo é também do auto da limpeza ali do Diga.

**Rafael Macedo:** Posso posso confirmar com ela? Ela que tá tocando mais ali,

**Daniel Bastos:** Tá.

**Rafael Macedo:** viu, Dani? Não vou afirmar nada aqui não.

  
  

### **00:12:55**

  

**Daniel Bastos:** Ah, bom, tá bom, tá bom. Você sabe, Gainon, não sei que você estava acompanhando também na trad. Pergunto isso porque assim, e daí acho que pra gente ter em mente, é bem mais fácil a gente conseguir limpar o passivo antes de trazer para cá e trazer para cá só com a sub, tá? Que a sub eu acho que é só o sigs, né?

**Thiago Caetano:** Que que que acontece, Dani? precisa de caixa para poder limpar as superiores.

**Daniel Bastos:** Aham.

**Thiago Caetano:** Aí o SIG 5 é o único cotista desse fundo do SIGs, né? Eh, então o Sig 5 vai aportar na sub dele e eles vão usar esse caixa para limpar a

**Daniel Bastos:** Tá bom. Abord.

**Thiago Caetano:** superior,

**Daniel Bastos:** Perfeito. Ah, tá bom. Tá bom.

**Thiago Caetano:** entendeu?

**Daniel Bastos:** Tá claríssimo.

**Thiago Caetano:** Então vai limpar o passivo sim antes de vir para cá. Vai ser só com sub.

**Daniel Bastos:** Ô, esse sendo assim, Gon e aí, pra gente alinhar aí, Rafa, também com a Gabi, eu acho que a partir do momento que a gente fizer essa esse movimento, eu daria, sei lá, uns cco dias já pra gente fazer de paralelo com outra administradora para trazer para cá.

  
  

### **00:13:51**

  

**Daniel Bastos:** E aí a gente repete isso pro nove.

**Rafael Macedo:** Beleza.

**Daniel Bastos:** Pode ser.

**Rafael Macedo:** Por mim eu não vejo problema não.

**Daniel Bastos:** Acho que tem,

**Rafael Macedo:** A gente consegue matar os dois dentro do mês.

**Daniel Bastos:** acho que vai ser. É isso aí. Beleza. É isso,

**Thiago Caetano:** Ô Dani,

**Daniel Bastos:** pessoal.

**Thiago Caetano:** eu acho que eu acho que não tem a ata ainda de transferência. Eu acho que sem isso a galera lá não vai começar a se movimentar da outra DN. Tá.

**Daniel Bastos:** Não, não, não tem problema, não tem problema. A ata já tá aqui do nosso lado, tá, Gã? Então é a gente devolver.

**Thiago Caetano:** Ah,

**Daniel Bastos:** Eh,

**Thiago Caetano:** é.

**Daniel Bastos:** é, é,

**Thiago Caetano:** Ah,

**Daniel Bastos:** então sim,

**Thiago Caetano:** não tava sabendo.

**Daniel Bastos:** o Ligabô mandou ontem pro jurídico, o jurídico deve estar analisando hoje, mais tardar segunda, se a gente tiver com esse movimento pronto para semana que vem, dá para jogar a transferência para outra já,

**Thiago Caetano:** Ô, maravilha.

**Daniel Bastos:** entendeu?

  
  

### **00:14:36**

  

**Thiago Caetano:** Então, boa

**Daniel Bastos:** Tá bom? Aí, só todos terem em mente aí a gente vai trocando lá no grupo.

**Rafael Macedo:** Só só aproveitar e tirar uma dúvida. Quando a gente faz incorporação, eu não lembro como que foram dos outros, que que a gente faz com a CERC?

**Daniel Bastos:** A gente transfere a carteira.

**Thiago Caetano:** incorpora.

**Daniel Bastos:** É,

**Rafael Macedo:** Tem do jeito que vai estar lá,

**Daniel Bastos:** a gente transcorporando

**Rafael Macedo:** né?

**Thiago Caetano:** Uhum.

**Rafael Macedo:** Tá bom,

**Daniel Bastos:** dois assim.

**Rafael Macedo:** tá bom. Belezinha,

**Thiago Caetano:** Mas deu deu alguns erros na CERC, cara. Eh, é um fluxo simples deles que não funciona direito. Essa é a verdade.

**Rafael Macedo:** tá?

**Thiago Caetano:** Mas na época a gente entrou com eles, teve várias discussões, disseram que arrumaram. Vamos ver como é que vai ser para essa agora.

**Rafael Macedo:** É, eu acho que é só deixando porque aproveitando até o fórum, tem bastante coisa desconciliada na CERC deles. Tanto do Auto Veículos quanto do Auto nove.

**Daniel Bastos:** do 8. Ah.

**Rafael Macedo:** Então,

  
  

### **00:15:33**

  

**Daniel Bastos:** Ah, tá.

**Rafael Macedo:** tava até pensando aqui porque assim, vai entrar, vai aparecer mais contratos conciliados ali na base. Eh, só pra gente pensar numa estratégia para isso também. Então vamos pros contratos pingário, que já foi elegí, a gente conseguir ceder, mas sem ter problema na CERC.

**Thiago Caetano:** Cara,

**Daniel Bastos:** Tá bom.

**Thiago Caetano:** o que dá o que daria para adiantar, Rafa, é eles olharem contratos que estão só na CERC, porque vai diminuir o custo do Temps quando incorporar, vai diminuir o curso de transação e aí para eles fazer isso, eles vão ter que cancelar todos esses contratos que estão só na certa,

**Rafael Macedo:** Tá bom.

**Thiago Caetano:** não contratos desconciliados, né? Tipo uma parcela. contrato.

**Rafael Macedo:** que tá lá aberto na CERC ainda.

**Thiago Caetano:** Exato.

**Rafael Macedo:** Tá bom, vou ver se eu consigo já puxar isso na semana que vem. a gente vai adiantando aqui em paralelo,

**Thiago Caetano:** Boa,

**Rafael Macedo:** beleza?

**Thiago Caetano:** boa. Foi rato hoje, então.

**Daniel Bastos:** Aproveitando essa levantou de cer, eu lembrei, ID, todos esses fundos também tão com ID ou estavam ainda na cliente migrou tudo,

  
  

### **00:16:34**

  

**Rafael Macedo:** A gente já fez o tombamento do legado,

**Daniel Bastos:** toda a parte de formalização,

**Rafael Macedo:** já tá na Tt já.

**Daniel Bastos:** tá? A gente vai ter que fazer a mesma coisa na idtin de, sei lá, tipo a incorporação lá com eles, tá?

**Thiago Caetano:** Lastros, né?

**Rafael Macedo:** Uhum.

**Daniel Bastos:** É exatamente fazer a guarda toda junto.

**Thiago Caetano:** Boa.

**Rafael Macedo:** ADT também já tá ciente.

**Thiago Caetano:** Bom,

**Rafael Macedo:** Tá bom. Então,

**Thiago Caetano:** mas esses fundos já rodam na IDT ou Rafa R.

**Rafael Macedo:** a gente não vende o contrato para lá, né, Tia? Então, a gente só fez o tombamento do bucket e tá lá parado. A gente tava aguardando a incorporação já,

**Thiago Caetano:** Mas tem uns buckets desses fundos lá já. Ah,

**Rafael Macedo:** já tem.

**Thiago Caetano:** não, vai ser de boa. Então,

**Rafael Macedo:** É só mudar a titularidade pro tempos dois.

**Thiago Caetano:** é diferente da Securs, Dani. Na Secrets, literalmente eles tinham que fazer transferência de arquivo entre buckets.

**Rafael Macedo:** Não, ali eu acho que é só mudar o cedor,

**Thiago Caetano:** Lá eles lá eles só muda o É,

**Rafael Macedo:** né?

**Thiago Caetano:** eles só mudam o criador.

**Rafael Macedo:** É mais simples porque no final eles ficam tudo no mesmo repositório, pelo que eu entendi junto com eles, mas só a visualização que fica distinta.

**Daniel Bastos:** Golaço daí.

**Thiago Caetano:** É.

**Daniel Bastos:** Beleza.

**Ana Lucia:** OK, valeu gente. Boa sexta aí para vocês.

**Rafael Macedo:** Valeu,

**Ana Lucia:** Bom final de semana.

**Rafael Macedo:** gente. Obrigadão,

**Thiago Caetano:** Valeu,

**Rafael Macedo:** viu?

**Thiago Caetano:** turma.

**Rafael Macedo:** Ciao.

**Daniel Bastos:** Olha,

**Elisa Basbaum De Souza Vieira:** Okay.

**Rafael Macedo:** Ciao.

**Daniel Bastos:** pessoal.

**Rodrigo Silva De Carvalho:** Valeu,

**Thiago Caetano:** Abraço.

**Rodrigo Silva De Carvalho:** pessoal.

**Daniel Bastos:** M.

**Ana Lucia:** M.

**Rodrigo Silva De Carvalho:** T mais. Cia. Ciao.

  
  

### **A transcrição foi encerrada após 00:17:50**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr