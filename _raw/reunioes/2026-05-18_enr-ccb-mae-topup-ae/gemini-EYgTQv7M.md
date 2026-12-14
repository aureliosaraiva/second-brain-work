# ð Observações  

 mai. 18, 2026

## EnR-CCB Mãe+TopUp AE

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [André Nery](mailto:andre.nery@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Anderson Goncalves Alves](mailto:anderson.goncalves1@creditas.com) [Mateus Coradini Santos](mailto:mateus.coradini@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com)

Anexos [EnR-CCB Mãe+TopUp AE](https://calendar.google.com/calendar/event?eid=NDk4YThydDQ4cTlxZzR1MG4zMWFobzY1YWsgYW1hbmRhLmNhc3RhbmhlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?usp=drive_web&tab=t.tw3ik1aihxkq) 

  
  

### Resumo

Reunião de planejamento para migração CCB Mãe via sistema BSP Contracts definindo prazos e responsabilidades técnicas.  
  
**Adoção do BSP Contracts**  
A equipe decidiu adotar o sistema BSP Contracts para padronizar a criação de CCB mãe e reduzir retrabalho. Esta solução minimiza custos técnicos comparada a gerenciar contratos diretamente pelo Core.  
  
**Riscos e Cronograma Técnico**  
O grupo identificou riscos críticos no prazo de junho para o público Auto Equity. Decidiu-se que a equipe realizará mapeamento de casos de uso para validar a viabilidade técnica.  
  
**Responsabilidades de Descoberta**  
Ficou definido que a equipe de Cartões conduzirá o processo de descoberta para fluxos da esteira atual. O objetivo é evitar suposições técnicas e garantir consistência na arquitetura.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[O grupo\] Mapear casos de uso: Definir todos os cenários de uso, incluindo originação, top-up e reestruturação, para compor o contexto de negócio. Esta etapa deve ser concluída até o final do dia atual.
  - \[Time de cartões, Time de contracts\] Desenho técnico: Analisar o código do sistema central e os fluxos de contrato para avaliar o esforço de integração técnica. Apresentar um desenho técnico detalhado com estimativas na quarta-feira.
  - \[Tatiana Nogueira\] Ajustar Estrutura CCB: Remover o aditivo incorreto da CCB. Excluir os registros associados ao componente durante a reestruturação.

  
  

### Detalhes

  - **Contexto da Migração para CCB Mãe**: A equipe discutiu a necessidade de implementar a Cédula de Crédito Bancário (CCB) mãe para a totalidade dos clientes de Auto Equity até o final de junho. O objetivo central é permitir que todos esses clientes possuam um cartão de crédito vinculado, independentemente de contratarem o cartão ou não, o que exige ajustes tanto na esteira de arquitetura atual quanto na nova ([00:04:57](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.x08ngypg4qni)).
  - **Adoção do BSP Contracts**: Após avaliar se a estrutura de criação de contratos deveria ser mantida no core ou migrada, o grupo concluiu que utilizar o sistema BSP Contracts é a solução mais eficiente ([00:03:46](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.69w3vgbvdben)) ([00:11:40](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.67q3fat76ice)). Essa abordagem permite padronizar as regras de criação de CCB mãe e garante que o desenvolvimento realizado seja reaproveitável entre a esteira atual e a nova, minimizando retrabalho ([00:04:57](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.x08ngypg4qni)) ([00:11:40](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.67q3fat76ice)).
  - **Desafios da Integração com ClickSign**: A mudança para a estrutura de CCB mãe implica alterações nos modelos de contratos via ClickSign, que atualmente preenchem documentos substituindo variáveis. Será necessário realizar uma reestruturação no processo de formalização para garantir que os dados sejam alocados corretamente e que o sistema reconheça a relação entre a CCB mãe e as filhotes ([00:06:14](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.wi8yrmux7x32)).
  - **Complexidade Técnica no Core**: André Nery destacou que tentar gerenciar a assinatura de contratos diretamente pelo sistema Core seria significativamente mais complexo e custoso do que realizar a integração com o BSP Contracts. A integração via BSP Contracts resolve a necessidade de gestão de múltiplos documentos e padroniza as informações enviadas ao banco ([00:11:40](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.67q3fat76ice)).
  - **Estimativa de Esforço e Recursos**: Com base em experiências anteriores, como a implementação do perfil ouro que demandou cerca de 4 meses com uma equipe de 3 a 5 pessoas, o time debateu a necessidade de alocação de pessoal ([00:17:02](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.yk8i1tbx38kp)). Foi reconhecido que, para atingir o prazo de junho, a equipe de Cartões pode precisar de reforços ou de uma realocação estratégica de pessoas para lidar com a carga de trabalho de ambas as esteiras ([00:01:00](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.m85zw3dyp6lk)) ([00:09:20](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.dgldrryck9eh)).
  - **Tratamento de Top-up na Estrutura Atual**: O grupo discutiu o risco de manter o desenvolvimento na esteira atual, que será substituída em dezembro ([00:02:11](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.92c46wnuqns)) ([00:31:46](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.150t7ps5dt06)). Para os casos de "top-up", a equipe concluiu que originar pela esteira atual e exigir que o cliente transite pela nova esteira para novas operações é um desafio técnico que requer mapeamento rigoroso para evitar inconsistências sistêmicas ([00:19:26](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.op6rxl5z0usr)).
  - **Gestão de Reestruturação de Contratos**: Foi debatido como proceder com a reestruturação de contratos, especificamente a alteração de datas de vencimento. Embora o contrato "filhote" funcione sistemicamente como um contrato independente, é necessário testar se a estrutura atual comporta as reestruturações sem a necessidade de quitar operações anteriores, mantendo o vínculo com a CCB mãe ([00:24:43](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.19zlv3oj6k3l)).
  - **Regras de Segmentação de Perfil**: A equipe esclareceu que o termo "perfil ouro" refere-se à segmentação de clientes com o máximo de isenções e regras específicas, que serão aplicadas pelo time de motores ([00:26:23](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.6j27rqthhxwf)). Existe a preocupação de garantir que a aplicação dessas regras seja consistente, independentemente da esteira de origem ([00:27:40](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.it8fk4xrvqy7)).
  - **Importância da Matriz de Casos de Uso**: Foi identificada a necessidade crítica de criar uma matriz detalhada de todos os casos de uso possíveis, como \*first loan\*, \*top-up\* e reestruturações. A compreensão desses eventos encadeados é essencial para garantir a experiência do cliente e a viabilidade técnica do layout dos contratos ([00:29:11](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.ucbadnxeu2gr)).
  - **Risco do Prazo de Junho e Cenários de Plano**: O grupo reconheceu o alto risco de não cumprir o prazo de 30 de junho para 100% do público de Auto Equity ([00:31:46](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.150t7ps5dt06)). Tatiana Nogueira sugeriu a criação de dois planos: um focado no cumprimento do prazo com recursos na esteira atual e nova, e outro focado exclusivamente na nova arquitetura, caso a complexidade técnica torne o prazo impraticável ([00:32:58](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.u5zcstvex8vu)).
  - **Preparação Técnica dos Times**: O time de Contracts já iniciou um \*spike\* para mapear os parâmetros necessários, incluindo dados de garantidor e fatura, e está preparado para receber os parâmetros da Business Unit (BU). A BU será responsável por criar seus próprios modelos, enquanto o sistema Contracts receberá os dados e os encaminhará ao banco ([00:35:23](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.e28hj5w8g2yg)).
  - **Definição de Responsabilidades de Descoberta**: Foi definido que a equipe de Cartões, com o apoio técnico necessário, será responsável por realizar o \*discover\* e desenhar os fluxos técnicos na esteira atual ([00:37:49](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.u1waf52g8q1e)). O objetivo é evitar suposições sobre a facilidade dos ajustes e validar tecnicamente as alterações necessárias no código do Core ([00:36:50](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.kf5p81poacy8)).
  - **Cronograma de Decisão**: A equipe estabeleceu a seguinte agenda para viabilizar a decisão: definir todos os casos de uso até o final do dia atual; realizar uma reunião de alinhamento técnico amanhã para detalhar os fluxos; e tomar a decisão final na quarta-feira, considerando os esforços necessários e a viabilidade do prazo de junho ([00:40:16](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.plsb4b90u2hb)).
  - **Arquitetura Técnica de CCB Mãe e Filhotes**: O grupo detalhou a estrutura técnica, onde a CCB mãe detém as regras de negócio, taxas e prazos, mas não representa um crédito em si ([00:42:37](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.qf2h3n59q8ou)). As CCB filhotes contêm os dados específicos da operação, o plano de parcelas e o vínculo de referência à mãe ([00:44:00](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.4lx90j48mlf1)). Aditivos e \*top-ups\* são tratados como filhotes ou instrumentos aditivos que somam ou subtraem valores, mantendo a conexão com a garantia original compartilhada ([00:45:32](https://docs.google.com/document/d/1awBPwAOFOfyEpevf4XcmGW7YhyUe7TvDYHwEYgTQv7M/edit?ouid=108913238464406425154#heading=h.tg6i6uowo12t)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Mjlw1bDgodc1vRoglQUyDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 18 de mai. de 2026

## EnR-CCB Mãe+TopUp AE - Transcrição

### 00:00:00

   
**Tatiana Nogueira:** utilizar, além da gente ajustar do nosso lado os perfis, né? Aí inserir a BU que tá sendo a migração. Isso para migrar débito Q, o F divergente e garantidor. Mas do lado de control não precisa. É pouco ajuste. A gente recebe o parâmetro e trafega pro banquinho, né? Pouca coisa. Acho. Mas aí a gente tá falando de hoje a gente tem dois fluxos, né? Então o ouro vai pro contrax, o que não é ouro não vai pro contrax. A gente tá falando fluxo que não é ouro ir por conta. Exatamente. A jornada que não é autoserviço. Vai passar pelo consultor, ele vai clicar lá em botão A e B, mas por baixo vai ter que passar por USB com R. É isso. Ah, então que conseguiria atender dois, seja na nova arquitetura quanto na antiga, na atual, porque é o mesmo esforço, né? Gente, eu acho que na arquitetura atual tem um esforço bem grande de migração pro para para o maior trabalho do esforço em alta. Não é, mas você de trazer os componentes, é, eles vão precisar eh deixar de apontar por o caminho que eles fazem hoje e migrar para conta.  
   
 

### 00:01:00

   
**Tatiana Nogueira:** E aí tem toda a integração, validação, que é o que a gente tá fazendo de trazer renda, residência, é isso. Renda, residência, mas é seria dentro de de cont mesmo. Aquele momento deção de contrat assinatura hoje é tudo por fora, tem que redesenhar a estrutura atual, o pipeline para apontar para pra cont a gente perdeu o ouro, demorou um tempinho até arredondar tudo e conseguir passar o primeiro caso. Eh, só quero sinalizar que tem um grande risco de não não dá tempo deles migrarem tudo isso que é nova. Mas aí o a velha a velha também. É, é, mas o tempinho que você diz é o tempinho de quanto tempo quantas pessoas depende. É, porque aqui a gente tá discutindo de realocar pessoas, você precisa, entendeu? Aham. É, eu não eu não participei da primeira da primeira parte do projeto perto ouro. Eu não tenho muita noção. Se for time de cartão vai ser emprestado pra gente fazer o É, mas acho que é o contrário, né? A gente traria para cá, para cartões, certo? pra gente fazer. Só que eu lembro que a L pode de ver também porque com a configuração que a gente tem hoje, Favorita, conseguiria fazer isso.  
   
 

### 00:02:11

   
**Tatiana Nogueira:** Ando, a gente vai falar que o time de está emprestado para fazer a adoção. É a mesma coisa. Fica mais fácil. É que teoricamente fica mais fácil a gente justificar que tem mais pessoas também. É porque assim, se você parar para pensar, eh, autoep equity é que tem que adotar sim para ter outros perfis usando o cartão. Então não seria um trabalho do, é uma questão de semântica, não seria o trabalho do time de cartão, vai ser o tiro de cartão provavelmente. Só que aí nisso tudo, acho que alguém levantou, só que aí nisso tudo a gente precisa entender qual é essa complexidade, porque dependendo do esforço aí, Tati, talvez a gente volte para um outro cenário que é, será que vale a pena a gente colocar todo esse esforço do mestre atual, sendo que tem uma nova sendo construída? Aí a gente volta para falar, é, você já não vai cumprir o prazo, né? Idealmente nós deveríamos cumprir esse prazo, mas eu acho que a gente vai rapidamente investigar esse Ah, deixa falar. Quer falar, Ren?  
**Renan Santos:** Boa. Semana passada eu tinha entendido que o que a gente queria era construir CC mãe na estrutura atual de auto lá de de geração de contrato, né?  
   
 

### 00:03:46

   
**Renan Santos:** Então, a integração que o core faz com a Clix, a gente teria que fazer uma CCB M lá na Clix e tal. E aqui a gente tá falando de um caminho diferente, que é direcionar todo o fluxo para eh BSP Con. E aí o CCB mãe que o o Gui faria ali, por exemplo, já serviria para todo esse público. É isso mesmo que é o a ideia agora aqui. Ao invés da gente mexer na estrutura atual de geração de contrato lá, que é core click sign, a gente jogaria todo o fluxo de leads para BSP contra. É isso,  
**Tatiana Nogueira:** É,  
**Renan Santos:** né?  
**Tatiana Nogueira:** é que assim, eh, o que que eu acho que a gente tem que pensar aqui, eh, a nova esteira de Autoquity, nós estamos pouco preocupados com o arranjo de CCB, não é objetivo de modernização de arquitetura. Sim, colocar a estrutura do CCB mãe para rodar. É, virou agora, mas até o final do ano. Aí assim, qual o que que a gente tá tentando atingir? Escala do cartão de crédito. A gente tá falando mais aqui de cartão de crédito, só que o produto de cartão de crédito, ele vem com uma CCD mãe, então é uma consequência.  
   
 

### 00:04:57

   
**Tatiana Nogueira:** Então acho que a gente tá tentando achar uma forma aqui de não tirar a atenção de modernização de arquitetura de auto equity, porque o objetivo não era esse, né? Não é esse. E a gente quer cumprir a meta que é até final de junho. Nós precisamos ter 100% do público de de auto equity tendo um cartão de crédito. Como é que essa galera vai ter um cartão de crédito? Como se demonha? E aí assim, eh, para mesmo se não contratar cartão, pelo que a gente entende, é uma flag para ele terc mãe. Então, entra no combo tanto se contratar cartão quanto não contratar cartão. Mas respondendo o Renan, o objetivo é que na esteira atual a gente crie mãe. A ideia de usar BSPC, porque uma vez que a gente faça a usa, a gente já ganha isso, né? porque já tá implementado ela internamente. Se a gente analisar e ver e falar que eu consigo manter do jeito que é hoje, sem usar BSP contrax, sen a gente vai conseguir garantir que vai ser criado uma CCD mãe meio que por fora, outro processo, atende também. É que usar a o BSP contra que seria melhor até por padronizar o uso de sistema e que a gente teria o mesmo lugar ali as regras de criação de CD.  
   
 

### 00:06:14

   
**Tatiana Nogueira:** Isso é garante algumas coisas que eu tive também, né? Se a gente vai fazer na atual, eh, que vai ser algo que vai ser jogado fora até o final do ano, que seja algo mais simples, pode ser um caminho também, pode ser algo manual assim, deixa do jeito que é hoje, aí no final só vai lá e cria relacionamento paraa mãe opção. Às vezes pode ser bem  
**Renan Santos:** Na prática, o que que muda ali? Tipo, a gente, por exemplo, a gente tem uma criação de de um template lá na Click Sign,  
**Tatiana Nogueira:** simples.  
**Renan Santos:** né? Então, envio para Click uns dados. A ClickSign com esses dados, ela preenche num doc X que a gente manda lá, ela substitui variáveis, enfim, tem uma estrutura assim. Quando eu falo de CCB mãe, a mudança que eu tenho é só na Click, é um template diferente, onde esses dados vão ser alocados diferentes, ou a integração com a Click muda de alguma forma. Tem que gerar mais de um contrato para passar para CSN mais o  
**Tatiana Nogueira:** muda o template e vai mudar algo também aqui interno,  
**Renan Santos:** contrato.  
**Tatiana Nogueira:** né? De contra porque daí uma vez que você tem uma mãe, todas as filhotes vão ter que ser vincoladas na mãe ali.  
   
 

### 00:07:14

   
**Tatiana Nogueira:** Aí toda essa estrutura teria que ser feito na antiga, na exter antiga  
**Renan Santos:** Entendi. Aí o cor tem que ter tipo uma base,  
**Tatiana Nogueira:** ali.  
**Renan Santos:** uns campos a mais para poder marcar quando uma um contrato é mãe de um contra filho, coisa do tipo, né?  
**Tatiana Nogueira:** Isso e mandar lá pro pro banquinho lá para para vincular sempre no mesmo fundo essas informações, sabe? Então, da mesma mãe, eu mando todos os filhos pro mesmo fundo. Então, de alguma forma tem que chegar esse lado,  
**Renan Santos:** Boa. Aí, antes da André falar só, André,  
**Tatiana Nogueira:** sabe?  
**Renan Santos:** eh, só uma outra dúvida. E aí, sobre o outro caminho que é direcionar para BCP Confract, a gente tem eh qual que é, eu não entendi o esforço ali, porque vocês comentaram que hoje tá só serviço, né? Eu teria que ter um esquema igual o Edu falou, a pessoa fez o contrato, eh, analisou o contrato, fez a formalização, né? Finalizou a formalização, vai gerar o contrato. O clique do botão de gerar o contrato, em vez de ir para T sign direto, eu vou pra integração com BSP Contact. O problema é a questão da LAP lá, né?  
   
 

### 00:08:09

   
**Renan Santos:** Porque a gente atualiza Lap. É isso que teria que mudar para todos os perfis, né? Ou tem mais coisa ali?  
**Tatiana Nogueira:** Eh, fala. Não é isso? Pode comparar. Tem o botão lá também, né? Hoje o botão pro analista gerar o contrato, eh, ele gera manualmente, né? Só gera perfil ouro em BSP Contracts quando aprova na política de contratos. Então, teria que desvincular essa regra ali também.  
**Renan Santos:** Mas é fácil desvincular a regra teoricamente.  
**Tatiana Nogueira:** É, sim. É, vai ter que só não deixar uma coisa agrupada na outra, sabe? Não pode ser uma ação chamar a geração de perfil, chamar a geração de contracts lá, porque aprovou na política, sabe? Você vai ter que só desvincular lá. E também tem o, deixa eu lembrar aqui, eh, lá quando integra em VSP Contex, aí não precisa do time de lideração lá em autoecity, né, para apertar um botão para solicitar o pagamento. Aí acho que é só realocar a tropinha lá de liberação, não vai precisa de ninguém lá, velho. Eu acho que são esses três pontos aí só. Política, o botão, né, para para isso e o e salvar os dados da LAP, que é onde contrad busca.  
   
 

### 00:09:20

   
**Tatiana Nogueira:** de débito, IQ, essas coisas aí. E aí tem o boleto, né? Boleto do IQ. Eu não sei como que é. Se eu não cheguei a ver. É, a gente tem que eu puxei, eu descobri o André criatal, mas ele volta em um minuto. Mas assim, ó, tô entendendo que o maior esforço é essa estrutura de eh de SP cont que se fizer para um já fica pro outro, certo? Para estrutura nova e dá para reaproveitar. Isso é, eu acho que o maior esforço é mexer na série de alta. É mais do que cont aí vai ter que alterar aqui tanto para nova quanto para ti, né? É, uma vez que quiser vai funcionar para todos os pontos. Porque talvez o esquema assim a gente focar aqui, se dividir, né? teralocar os times ali para focar nessa migração aí para, não sei se podemos chamar de migração. Eh, e aí a gente combinaria em relação às perfis para terem CCB mãe, cartão de se dividir. Então, tipo, parte a gente faria na nova arquitetura e parte a gente faria eh na atual, eh, para tentar cumprir o prazo. E aí, Gabi, e nesse cenário que eu falei, que foi o último que eu citei para você, a gente teria que pegar um perfil e assumir o risco de rolar o tá já na nova, que daí para mim seria talvez perfil outro porque já meio que começou e a gente poderia pegar algum que já tá em andamento,  
   
 

### 00:10:37

   
**Tatiana Nogueira:** tipo vistoria ou rend residência. É que assim, na esteira atual, se a gente fizer para um perfil que hoje não é ouro, a gente já vai fazer para todos. Isso. Mas só é, tá bom. Ah, tem os casos específicos, né, do boleto de que bem específica. É, tá, é, se já tá na estrutura ali de CCB, é pouca coisa. Ah, então não adianta, então acho que vai atingir todos assim na é que tem uma coisa que não é só não tá na estrutura de CCB mãe, né? Porque tem aquele ponto que uma vez que a gente sai com uma tortura de de receber mãe, a gente já tem que sair também habilitado para fazer top. Isso reestruturação. Isso. Isso. Então não é só só a só não é só o fchilor, né? É, não é só estruturar você mãe e filha. E aí também o maior esforço acho que é na esteira do alta. Isso. Mas isso é um problema. Não dá para fazer só um negócião. A gente faz um negocinho e tem um resto. Agora sim. Ainda para mim, eu acho que o André Vai, André, desculpa, o André voltou.  
   
 

### 00:11:40

   
**André Nery:** Voltei, voltei.  
**Tatiana Nogueira:** Ah, fala aí,  
**André Nery:** Oi,  
**Tatiana Nogueira:** então.  
**André Nery:** gente, só para comentar, porque vocês comentaram sobre de integrar CCB manja na esteira atual sem passar pro BSP Contracts. Eu acho que isso é uma complexidade bem grande, porque hoje é o CORP que faz toda a gerência ali de assinatura de contrato, de template. Então ia trazer uma um cargo, um é um cargo muito grande ali pro core e uma refaturação muito grande ali até pro MDO também, porque a gente tá sempre lidando ali com um documento e aí basicamente vamos ter que lidar com três e aí poderia ser mais complexo do que se integrar mesmo em BSP Complex de Fatum.  
**Tatiana Nogueira:** a gente consegue pensar em algum puxadinho então que nem você falou do de TCCV mãe na arquitetura atual, mas não em DSP cont. Acho que não. Acho que o mais fácil ser usar DSP cont. Tá? Então daí eu acho que assim, se a gente tá chegando aqui na conclusão que é vamos fazer na arquitetura atual, todo mundo tem CCCB mãe ali em best contracts com o time de cartões. Aí teria ter mais alguém aí no time de cartões pra gente cumprir o prazo, certo? Não tem como, mas eu ainda não entendi qual que é o plano aqui, porque o que eu tô entendendo que assim, se a gente faz em DCP contrix, já vai atendendo a esteira nova, a gente faz uma coisa só.  
   
 

### 00:12:55

   
**Tatiana Nogueira:** Então a gente consegue inclusive até fazer em duas mãos. Aí então a gente na esteira, se a gente trouxer na esteira nova perfil não ouro, passando por BSP contracts, a gente resolve também a a esteira nova. atual atual e antig atual e a solução é a mesma pras duas porque é um contrato, é um componente. Aí é o que o falou isso é que o esforço é se pegar a esteira atual, ela tem que se adaptar a compra, não o inverso, sabe? Isso porque não existe componente ainda, então não tem componente de vistoria, renda, residência, q debs, não tem nada. Então tem o esforço de trazer o componente e se conectar com o ST cont na atual é só só se é só se conectar atual que você tá falando é a nova não, atual é antiga. É, a gente tem esse problema de fala atual, mas calma, a complexidade da esfera atual, eu tava entendendo que era maior do que na nova, então não é para entend do lado de alto. Isso, do lado de alto. do lado. É, eu tô olhando a solução como como um todo, não tô separando? Eu acho que é mais difícil atender todos os nava. Isso é isso aí. É isso.  
   
 

### 00:14:15

   
**Tatiana Nogueira:** Definir como que a gente consegue atingir 100% de automaticamente CCB. Com CCB slower até final de junho. Qual que é o caminho? Antiga do atual. Então é, então é aquele mesmo caminho que a gente é esse do meio. Isso é o dom que na nova na nova de auto apontarem apontando para cont você consegue reaproveitar. Então o que a gente fizer na esteira atual vai ser reaproveitado pelo time de modernização de arquitetura. Tem que sentir contra ele tem contra do lado de conta. Perfeito do lado de contra fica para todo mundo. Au tem que fazer para chegar lá contra um pedaço só aí para também chegar lá que a esteira antiga, vou falar antiga é mais fácil antiga. Aí eles têm que migrar os outros perfis para chamar contracts na geração do contrato. Isso aí quem fal seria time de cartães. Só que o time de cartões sozinho eh não dá vazando dois. Teria que ter mais algum, mas o top fica aqui. Alguém quer fazer antigo? É porque senão a gente vai ter que conseguir atender todos os edes na vez, reestruturação. E aí é estruturação é reestruturação poderia ficar depois só o o novos ali, topup que daí também teria que ficar.  
   
 

### 00:15:52

   
**Tatiana Nogueira:** Mas a gente faria top na nova que você falou. Não, isso vai tá sendo feito em paralelo, mas é muito arriscado a gente dizer que na nova a gente vai conseguir atender 100% dos clientes que pagou atender uma porcentagem clientes que t mais iseições e tem tudo isso em top também tem débito. Aí de outros o IK não sei se vai ter mais, né? Porque daí não vou precisar quitar o o IK da reestruturação. I quitar o I interno para CCB. Mãe, mas eu não vou aproveitar a mãe sim. Só vou mudar o filhote. Pode ser que você mate a filhote e da prover. Mas se eu mato a filha, mas é a mãe que tá vinculada o o A mãe tá lá. Não, a mãe tá vinculada o IQ, certo? I da filha. Ah, é da filha. Ah, não. Então tem que ter sim. Filha. Eu achei que era a mãe. Que como que fica da filha? Mas não fica tr garantia fica na mãe. Fica a mãe também. A garantia vai ficar lá. Mas se você tá fazendo um contrato do você tem que matar o contrato antigo, você não matar a mãe.  
   
 

### 00:17:02

   
**Tatiana Nogueira:** Se você matar a mãe, você matou a operação inteira. Sim, sim. Você tem que Oke é da filha. Sempre filha. É, entendi. Então, por mais que eu faça uma reestruturação, eu tenho que vincular de novo o IQ, porque é uma outra filha. Se for uma filha que quita as questão vigentes, Sim. Que é o reestruturação, que é o reestruturação. Se não, não precisa. Aí vai depender de comprometimento de renda. Aí eu entendo que é o motor que vai falar pra gente quando é reestruturação. Entendi. Quanto tempo demorou mais ou menos para colocar o perfil ouro no CS cont? 4 meses. Mas era porque era coisa nova, né? A gente assim vai de quatro para um mês, né? Mas eu acho que não é dois pessas. Com quantas pessoas? Era o André, o Renato, o Renato não, o Reinaldo. Ô, Gu, mas aí tinha dependência do lado de contrax, né? Contrax teve que desenvolver todo o componente para que a pudesse, acho não é tudo isso. Acho que o a data que daria uma referência melhor pra gente é quando o contract liberou, que a outra começou ali a a trabalhar.  
   
 

### 00:18:17

   
**Tatiana Nogueira:** Quantos deve ser mais ou menos? Encontra disseram o Natã. Eu acho que era só os dois, se eu não me engano, comp. Incompr aí em alto era o André, era três, quatro, três pessoas, acho. Cinco pessoas trabalhando no fluxo. Três de cá e dois de lá. Cartões tem quantos? Mas contro que tem 13 pessoas hoje lá. Eu cartões tem mais, mas eu esse esse com certeza esse tema não seria absorvido por todo mundo. Eu acho que o próximo passo agora aceitar e ver como Sim. a gente precisa de um desenho mais técnico agora e qual seria os pontos chaves de alteração que a gente tem. Por exemplo, eu ainda tô na questão do top, eu tô meio confuso ainda, porque assim, se a gente vai fazer, a gente vai fazer estruturação de de top no fluxo antigo também vai ter que ter muitas o antigo teria que apontar pro novo, né? Eu penso que opinião, opinião, mas como é que serí o falou que todos os os perfis vão ter que limpar com acesso a top. É isso, sabe? Uma vez que eu tenho um cliente que ele já tem um top, tá? Ele já tem um fertil, tá?  
   
 

### 00:19:26

   
**Tatiana Nogueira:** Ele não tá nessa fura de CCB mãe. Se ele for vir pedir um top para mim, não. Aí não. Aí eu faço na nove, não faço aquela reestruturação para CCB. Mãe, não. Como que é isso? Então, é porque o tema é super compuso, né? É muita coisa que fazer assim. Gabi está desenhando um aula, gente. para lá. Tô trabalhando aqui. Aqui é a esfera antiga atual, né? É a melhor antiga. É melhor. Essa esteira aqui, ela já tem CCB mãe. Perf. Só que ela tem CCB mãe para perfil outro. Cartão é um flag, mas por enquanto é tá aqui é junho. Até junho eu preciso de receber mãe. Eu não, né? perfil cartão. Aí o cartão ele tá conectado com esses dois perfis aqui, né? Aí o que que vai acontecer? Vamos pensar no Aí a gente tem que ver qual que é a complexidade, que é isso que a gente tava falando aqui, se vale a pena eu colocar esse outro perfil aqui como ou sem cartão, né?  
   
 

### 00:21:50

   
**Tatiana Nogueira:** ou se vale a pena construir aqui. Se a gente vai fazer o cenário dois, que é, p\*\*\*, vou ter essa construção aqui e aqui. A gente precisa ver qual que é a complexidade disso. Aí, suponhamos que eu tenho um cliente que ele pegou um first lower aqui. Aí ele vai falar que era um top, ele foi originado na esteira atual e ele tem que seber mãe. Na minha cabeça, o pedido de top deveria ser feito aqui. Ele origina por aqui, tá? E ele deveria pedir um top por aqui, porque aí você para. Mas eu vou ficar com uma CCB mãe na antiga e uma CCB filho na nova. Na verdade não é que você é porque o sistema depois ele é o mesmo, entendeu? Não vai mudar, tá? Porque assim, na minha cabeça, a gente não deveria fazer mais desenvolvimentos aqui na esteira atual, porque não vai morrer. Então esse cliente que originou aqui, ele deveria pegar um top aqui, só que para ele pegar um top aqui, essa esteira ela tem que ter ouro tá porque ela vai sair, é um top filho. É uma filhote aqui, ó. Filhote. Poxa, ficar uma dúvida.  
   
 

### 00:23:22

   
**Tatiana Nogueira:** E o cara aqui, ele pede um first l antiga, mas ainda não entrou em CCB. Aí ele tá aqui. Aí você esquece tudo isso aqui e ele tem um top antigo. Ele vai ficar a vida toda del vai ficar aqui. Deixa ele para lá. Esquece isso aqui. Daqui para cá você esquece. Não, não. Ele vai pegar um top na jeito que existe hoje, mas vamos mudar nada. Deixa ele aqui. Depois a gente vai ter que ter um trabalho de migração desse negócio. Aí depois o que que a gente vai fazer? Quando esse cara aí a gente vai ter que colocar ele na estrutura de CCD mãe. Então não é agora que aí eu vouar não. Aí eu vou pegar todos os instrumentos dele, vou jogar no lixo, ele vai assinar um monte de contrato de novo, eu vou realar a garantia dele e eu vou fazer a migração dos contratos dele. Mas a gente não vai falar disso agora. Perfeito. Deixa para depois. Trabalho. Só que aí além do topup tem uma outra coisa aqui que é reestruturação, certo? que é esse cara que entrou aqui, ele pode falar assim: "Eu quero alterar minha data de certo? Tem que quitar,  
   
 

### 00:24:43

   
**Tatiana Nogueira:** né? Não precisa que tá, você vai aditivar o contrato dele. Só que hoje alterar data de vencimento é uma reestruturação. Não existe isso aqui. AT também deveria porque assim, como é que você vai originar um monte de gente com CCB mãe? O cara vai vir aqui e vou falar: "Você não pode alterar sua data de vencimento". Que foi que a gente perguntou ali na última conversa se também entrava. É, eu entendi que não é que assim, hoje o time de reestruturação, que ele, o que a gente tá mirando para junho é eh do papanovas, CCB mãe, ouro. Então já seria um risco muito grande considerar que ele atenderia não ouro e também não tá dentro do planejamento inicial a data de CL de gesturação. sabe o esforço para ajustar atual para colocar alterações de dados e vencimento. A gente não sabe nem se precisa. A gente tem um teste até hoje porque assim, um o contrato filhote, ele é como se fosse uma CC hoje. Uma CC. A única coisa é que ele tem lá um campo que ele faz referência à mãe. O que existe hoje de alteração de data de vez para esse funcione, porque ele é uma CCB solta, entendeu?  
   
 

### 00:26:23

   
**Tatiana Nogueira:** Sistemicamente não é diferente do que a gente tinha. A gente só tá, a gente só amarrou ele a uma CCB mãe, mas assim, ele é cedido sozinho, ele tem o seu próprio plano de parcelas, ele ele é um contrato solto. Então assim, pode ser que o que exista hoje funcione em termos de de reestruturação. Tem que testar para mim. Esse é como legado que tava pensando no top estruturação em geral. Mas se ele tem já uma CCB mãe, ele ele é um legado de CCB mãe. Então aí queria uma reestruturação. Então mas ele pode estar tudo uma nova já que é uma reestruturação também. Pode, mas tá considerando como leads algo novo que era fortil e top. Mas como que você tá fazendo para top e perfil ouro? Vocês vão usar a política de contrato para classificar perfil ouro? Como que é isso? Não vai ser. Como assim topar perfil ouro? Vocês estão vendo ele deve ter ou não? Não é o mesmo perfil ouro. A gente tá usando esse termo no sentido de que é um perfil para topar que tem o máximo de isenções. Mas ele tem uma pequena diferença.  
   
 

### 00:27:40

   
**Tatiana Nogueira:** Tem débito, essas coisas isso não pode ter débito. Tem uma política aí do teu padre. Acho que a ideia é usar mesmo, só que internamente lá o time de motores vai saber aplicar as regras diferentes. Isso lá em motores eles conseguem diferenciar a segmentação do perfil. Você é topar para for lá deve ter essa regra aí. Mas eu entendi agora fiquei com medo de você estarem usando talvez o resultado da do first l para fazer um topar, mas daí não dá, né? que eu tô com telex depois depois defendi agora vocês vem de novo. É, mas pra gente o perfil também seja assim mesmo. Pois é, tem mesmo, né? Agora eu nem cheg acho que agora nosso perfil virou qualquer um com verdade aí vai aumentar o escope. Se a gente pega entregar débito, a gente tem que até desenhar experiência pro cliente que nem pensa. Ô Gabid, eu queria abusar um pouco do seu desenho aí. mostrar para eles falar que a gente vai editar que estratégia fazer tudo naturalez que vai ser melhor de repente a gente tem que parar de fazer novo que ficou bom aquele desenho lá tirei foto. Eu acho que a gente tinha que tentar fazer, não sei se a gente já fez, que é o negócio que eu já tinha falado, caso de uso, é aquela gente precisa de todos os casos de uso, pensando de uma forma i\*\*\*\*\* aqui, por exemplo, ah, eu tenho um first lowan, que é CC de mãe, qual esteira que ele vai passar?  
   
 

### 00:29:11

   
**Tatiana Nogueira:** p\*\*\*, mas aí eu também posso ter um first low. É, não tem legado a gente vai querer fora. Se a gente tiver 100% dos leads de first low, eu não tenho mais legado. Aí eu tenho um top, putz, eu posso ter um topup com CCD mãe, mas também posso ter um top legado que passa tudo por lugares diferentes. A gente tinha que ter tudo isso. Putz, mas eu posso ter um for low que é perfil ouro, não? Eu tive que ter uma matriz grandona, não sei se a gente já fez com todos esses casos de uso. Sim, mas eu acho que dá para ser melhor naquela matriz lá, porque aí a gente vai bater o olho e vai conseguir entender o que que a gente precisa fazer agora. Porque assim, isso aqui tá tudoado, ó. Se eu tenho first lowan, que é CCB mãe, eu preciso deixar esse cara pegar um top. E se ele tá na estrutura de CCV mãe, ele precisa alterar a data de vencimento. E se passou 60 dias, ele tá indo na implate, como é que eu reestruturo um contrato que é filhote de uma CCB mãe? Então assim, não é só pensar em first lower, esse contrato, ele tem uma cadeia de eventos que podem acontecer com ele e são vários perfis.  
   
 

### 00:30:28

   
**Tatiana Nogueira:** Então eu acho que assim, se a gente a gente no o Mazuk hoje, ele ele é ele é o nosso o Mazuk e o Marguras, os dois têm CCB mãe se eles quiserem pegar o total. Não sei você entendeu o problema. Imagina que a gente expande isso em junho para todos os perfis e geralmente pega papo rápido, né? É o que ela tá também tinha mandado. A única forma da gente puxar reestruturações é topar pro outro time. Mas vocês entenderam? É uma cadeia de eventos que acontece. Então não é só pensar em force lower, tem topar, tem alteração de idade de vencimento, tem reestrutura, essas coisas elas andam juntas. E aí isso aqui tem impacto não só em originação, mas experiência do cliente, layout de contrato. Hoje não tem um contrato de um aditivo para data de vencimento de um uma filhote. Será que é o mesmo? Não sei. A gente vai precisar sentar com um jurídico. E reestruturação, como é que eu vou fazer? Dependendo do tipo de reestruturação, eu preciso aditivar Cho também no bolo. A gente começar a colocar mais coisa e a data de vencimento, às vezes o cliente pega, passar uma semana, ele muda a data de vencimento, porque a gente não dá escolha para ele no início da jornada.  
   
 

### 00:31:46

   
**Tatiana Nogueira:** Então, todas essas coisas caminham juntas. Então, quando a gente fala que a gente tem que atingir junho, a gente tem que pensar em tudo isso aqui. É, aqui assim, nesse slide também de forma macro, né? Quais são esses cakes? Acho que dá para detalhar um pouquinho melhor, mas assim, o time de cartões, se a gente tá falando que vai fazer nada, vai ser atual e na nova, né, mas na nova sem se preocupar com o prazo, a gente tem que ver se fazendo tudo pelo time de cartões, vai caber cartões de contras, né, se cabem que dois, se a gente não sabe responder aqui nessa reunião, então tem que ter um papo mais técnico aqui orar e tal e aí provavelmente não vai caber e eles vão ter que alocar mais pessoas para lá. É isso. Só que daí entra no ponto que Edu falou: "Ah, então beleza, vamos fazer tudo na atual real, gente? Aí eu vou fazer isso sendo que eu vou jogar fora em dezembro". É a gente lê, mas é por isso que a gente precisa entender complexidade dessas coisas, porque assim, essa data de junho a gente tá batendo muito nela, mas dependendo da complexidade que a gente achar nisso aqui, cara, a gente vai ter que voltar com o Sérgio e explicar para ele por que vocês não conseguem.  
   
 

### 00:32:58

   
**Tatiana Nogueira:** Olha, porque serve tem isso, tem isso, tem isso. Tecnicamente é assim, assim, assado. A gente vai demorar tanto tempo para fazer isso aqui. O plano tem que tá pronto, ó. Também é a mesma complexidade. Se eu quiser falar: "Ah, vou trazer também, vou só focar em trazer cartões para todos os perfis até Q2. Não tem, é a mesma dificuldade porque tem que receber mãe, né?" Sim. É, então tá tá complicado, entendeu? É difícil. Eu tenho um aranhado porque uma coisa puxa outra, não dá para separar. Vou fazer só isso. Só que daí se for isso, assim, por exemplo, ó, tem tudo isso e tem que ser feito, eu migraria para fazer a nova. Aí a gente é, vai ter mais pessoas trabalhando na nova, daí o risco de pode ser. Só que aí é uma arquitetura que ela é toda nova. Mas aí eu acho que a gente tem que ter os dois planos, como que é a gente trabalhando na atual e na nova e como que é a gente trabalhando só na nova. Então, provavelmente assim, seguimos o plano de atuar e novo pego por conta de risco, mas aí provavelmente vai ser que dois, vai ser q3, tipo, eu consigo fazer nas duas.  
   
 

### 00:34:03

   
**Tatiana Nogueira:** Eu acho que ou a gente vai ter que focar muito na antiga para atingir junho e vai despriorizar um pouco a norma. É, ou a gente fala assim, aguarda, a gente não vai fazer 30 de junho e não sei, depois de um mês, não sei quanto, vai tudo na nova. É que tem f acho que não é só um ou dois meses para fazer nova. Só uma coisa, eu fico confortável com essa sua sugestão porque eu vou reaproveitar na nova depois, certo? Vai, mas eu acho contar maior nem aproveita aquela marcação. Na verdade já já tá olhando para isso, já tá mexendo adequar nova. É, não, tipo, fazer a esteira antiga de auto usar usar contracts agora não vai beneficiar nada que a gente tá fazendo, porque já é o trabalho que a gente tá em andamento. Acho que o foco não esforço lá, o foco é se a gente investe esforço na esteira antiga de auto. Como que contract está se preparando para receber tudo sem esse mapeamento de casos de uso? Ah, não, a gente fez, tá? Já tá um spike rolando lá só para garantir o que que especificamente a BU precisa salvar na LAP e o que que precisa trafegar para chegar lá. A gente vai detalhar isso, sabe?  
   
 

### 00:35:23

   
**Tatiana Nogueira:** Mas a gente já mapeou tudo, tudo anap, CCB mãe, CCB filha única lá que você falou também tem o de fatura também do cartão de crédito que vai ter que ter assinatura automática e a gente tá mapeando tudo lá e aí a gente vai apresentar um desenhinho de tudo que precisa da BU mandar e contro que se ajustar também lá é simples porque pelo que o Natã falou é parâmetro. a gente recebe um parâmetro, a BU já vai ter a responsabilidade de criar o seu próprio tempo. O que a gente faz é receber os parâmetros e mandar pro banquinho. Como o banquinho já recebe débito, IQ, o F divergente, enfim, os outros perfis não ouro, é pouco esforço contra, sabe? Mas a gente tá partindo um pouco de premissa do SIS, né? Então, tem olhado pro a estrutura atual do legado, os parâmetros, as informações que são dadas para cada perfil que a gente tá desenhando também em contracts também, mas pode ser que a esteira nova quando eh aí nesse cenário que você mapeou tem alguma necessidade diferente que a gente vai ter que Isso Mas se a gente tá olhando agora, a gente tá puxando o spike dois para expandir pros outros perfis. Fala aí, Ren  
**Renan Santos:** Eh, eu acho que ainda tem um um trabalho aí que é o que a a esqueci quem tava apresentando ali, mas que alguém comentou da gente fazer um mapeamento,  
   
 

### 00:36:50

   
**Tatiana Nogueira:** He.  
**Renan Santos:** tá, de cenários dos cases, tal, os cenários que a gente tem, mas acho que tecnicamente, tá, já daria para puxar uma spike, um descover, alguma coisa, porque a gente tá muito supondo que o esforço é muito grande na esteira de auto. A gente tá supondo que para contrato é simples fazer, que seria só receber um parâmetro a mais. Acho que valeria olhar tecnicamente mesmo, olhar pro código lá do core, ver realmente o esforço eh enquanto a gente decide a questão do top, né? Porque a questão do top acho que é mais crítica mesmo no coreá. Então o first low do core ele tende a não ser tão simples, mas ele tem a questão garantidor que aí é o que o Gui falou, eu tenho que passar a L com garantidor lá pro pro BSP Contract. BSP Cont ele vai pegar da onde esse esses dados garantidor se eu não tenho na Lap, não tenho, sei lá, talvez em person tenha, né? Mas ele já tá preparado para buscar esses dados garantidor quando eu tenho débito e que ele tá preparado para receber isso, como que a gente envia para lá? Então esse tipo de coisa acho que tinha que ver do lado de contracts. Eh, isso para first lance durante o top ainda da estr atual, tá?  
   
 

### 00:37:49

   
**Renan Santos:** E aí olhar no core realmente lá qual que ser o esforço ali de passar esses leads, mesmo que não são autoserviço, pra frente. Eh, olhando o código, a gente vai saber de fato, tá? qual que é o esforço, o quanto, o quanto, quanto precisa alterar assim para saber, eh, e aí entender se um mês cabe ou não cabe, né? Acho que é o é o problema aqui que a gente tem, a gente tem um prazo muito curto.  
**Tatiana Nogueira:** Mas quem que tem que puxar essas spides?  
**Renan Santos:** Ah, quem que fica, quem que a gente definir que vai ser responsável por puxar o ajuste em alto hoje? Eh, faria esse discover em alto e contract que time de contract mesmo. Time de contras puxar esse descover ali.  
**Tatiana Nogueira:** Tá, eu fiz essa pergunta, eu sabia a resposta. Sim, seria time de cartões, só que assim, eles não têm conhecimento, entendeu? Só and é, então teria aqui a localin do nosso time. Mas eu posso fazer mapeamento por causa de uso. Aham. Não, mas olhar precisa, precisa de um desenho técnico. A gente precisa, a gente precisava, a gente precisava de uma reunião dessa para fazer o desenho técnico, colocar paz, o DRE, colocar e a gente faz desenho técnico.  
   
 

### 00:38:55

   
**Tatiana Nogueira:** É para dizer se cabe que, mas aí para fazer esse desenho técnico também precisa dos casos de uso, que é contexto de negócio que muda um pouco. Acho que sim, a gente vai só tipo mandar, sabe? Hoje por exemplo, de f divergente, é muita coisa por slide, planilha para passar lá pro banquinho. Então tem coisa que isso que é meio embaçado, sabe? A este antigo tá falando falando mais banquinho, a gente tá falando banquinho. Eu acho que não é o problema. Não vai precisar mexer nada no banquinho pergunta porque é legal ser legal ver é uma provocação boa para ter certeza que ele tá falando, a gente vai olhar no sistema nem vai ver essa regra essa regra hoje tá no slack é um fluxo que a operação faz por fora tá ruim isso aí que mas aí é bom dá para automatizar que dá para automatizar sim mas é aí que é a preocupação, né? Daí demora. Não é só mexer. Tô perguntando porque a galera tá, cara, eles estão, eles estão patinando aí no banquinho também para para ajustar. Tem muita coisa no banquinho ainda que tá. Eu só acho que assim, a gente precisa resolver isso rápido.  
**Renan Santos:** Так.  
**Tatiana Nogueira:** Sim. A gente já teve uns quatro, cincos papos.  
   
 

### 00:40:16

   
**Tatiana Nogueira:** A gente tem que colocar essa bola no chão, complexidade e rapidamente falar: "Olha, vamos seguir por aqui, vamos. Vai dar para atingir junho ou não?" E aí o nosso objetivo tem que ser atingir junho. Sim. Eh, vamos puxar essa. Você acha que dá para puxar amanhã? Mas sim, eu eu ia fazer uma sujeção da gente falar amanhã sobre os casos. Uhum. E na quarta a gente fala tecnicamente e na sequência a gente já toma uma decisão. Mas você acha que na hora sim vai ter uma Não, né? Não, né? Mas a esperança que fazer assim, ó. A gente vai ter que meio que vai ser a gente pode marcar 1 hora e meia. Isso. Tecnicamente a gente tenta forçar de desenhar de fato o fluxo de forma técnica. Entra aqui. Sim. Vamos fazer assim. Hoje a gente tem a missão de terminar o dia com todos os casos de uso. Uhum. Aí isso aqui é é nosso. Uhum. Amanhã a gente vai sentar aí. Vejam quem do time tem que precisa estar pra gente passar os casos de uso. A gente pode explicar um a um.  
   
 

### 00:41:23

   
**Tatiana Nogueira:** Uhum. Sem problema nenhum. Depois vocês se reúnem e aí vocês vão fazer o desenho técnico de como essa parada tem que funcionar. E aí a gente vai trazer para vocês amanhã todas as necessidades de negócio, data que a gente quer atingir, quais são os casos de uso que precisam estar contidos, a gente traz tudo para vocês. E aí na quarta-feira o tempo é super curto e vai ser curto mesmo. Aí vocês voltam com a gente, falam: "Olha, tanto tempo para isso, tanto tempo para aquilo, para atingir junho a gente sugere isso aqui." E pode até ser precisando de uma pessoa de É, eu preciso de X pessoas nesse time aqui. X nesse time aqui para poder atingir esse negócio. Beleza. Aí depois a gente se lá com certo sim. Ô Gabi, só para morrer de certeza. Peguei um first. A CCB mãe dele tem a garantia dele. Tá, mas eu tenho que fazer uma filhote que é uma firstilã também. Tem. É assim mesmo se não tem cartão, tá beleza? É a filha que eu vinculo o gravando. Não é a mãe. É a mãe. Mas por que que eu tenho que quitar o IQ quando eu for fazer uma reestruturação?  
   
 

### 00:42:37

   
**Tatiana Nogueira:** É porque eu tô confusão. Porque porque por que que isso importa? Você vai fazer assim aí. Por que que isso importa? Já já faz a concatenação contra a dúvida que eu tenho. Palavra é a fatura do cartão. Não, mas é uma filhote. A fatura do cartão é um filhote. É, é, tá. Essa aqui é sua mãe. Tá bom. Tá. Vai matar minha mãe. A sua mãe ela vai mandar na sua família, tá bom? Tá. Então, tudo que é regra tá dentro da sua mãe, tá bom? Todas as regras de negócio estão aqui dentro, tá bom? De crédito. Então, a sua mãe vai sair com quais informações? Ela vai ter taxas máximas e mínimas, prazos. Aqui tem vencimento pã valor. Só que valor eu vou colocar um asterisco porque tem uma especificidade por conta da nossa operação, tá? Ela tem valor e ela tem outras regras do jogo, tipo, ai, quando eu posso cobrar TC, quais produtos você pode pegar? Eh, eu vou emitir uma CCD, eu vou assinar por você.  
   
 

### 00:44:00

   
**Tatiana Nogueira:** Tudo que é regra do jogo, regra de negócio, tá aqui dentro da CCD mã, tá bom? Tá. E aí, uma coisa super importante, tá bom? A CCB mãe, ela não tem valor de crédito. Se você pegar essa CCB mãe e falar assim: "Ah, eu quero um desembolso". Você não consegue desembolsar nada com ela, tá? Ela não representa um crédito, tá? Ela representa regras do jogo. Tá bom. Bom, perfeito. Aí você fala assim: "Eu quero um first". Aí você vem aqui e tem uma CCB filhote. Dentro dessa CCB filhote tem uma informação super importante que é ela tem a referência da mãe. Acho que é a R. Começar. Que que é a R? É o número de contrato, né? Aí aqui dentro da CCD filhote tem o número da mãe. Por que que tem o número da mãe? Por conta disso aqui, principalmente, ó, toda e qualquer filha dessa CCD está compartilhando essa mesma garantia, tá? Por que que a gente faz isso? Porque quando você for gravamar a garantia, você vai gravamar ela como se ela fosse uma garantia compartilhada e ela vai no valor total.  
   
 

### 00:45:32

   
**Tatiana Nogueira:** E aí dentro dessa garantia, eu não sei quais informações tem lá quando você vai fazer o gravando, mas você referencia tudo dessa CCB mãe e a CCB mãe ela tá aqui dentro da CCB filhote. Então isso aqui tá tudo conectado, tá bom? Só que na CCD filhote, diferente da mãe que tem ranges de coisas, olha, tem taxa máxima e mínima, tem prazo máximo, tem valor máximo, ela é tudo range, ela não tem nada cravado. Na CCD fila você tem o seu plano de parcela, você tem a sua taxa, você tem o seu valor exato. Então aqui é exatamente a sua operação que você tá pegando, tá bom? Exatamente. Tá. E aí quando você diz: "Quero fazer um top", aí você vai ter uma CCB filhote. Essa CCB filhote ela tem dois caminhos. Ela pode somar ou ela pode subtrair quando ele soma, que é o aditivo, é nessa CCB filhote aqui que é um fertilon. Quando ele soma, você vai ter uma CC mãe com um filho, dois filhos. E aí essa CCB filhote, quando ela soma, ela soma o quê? Ela soma valor. Então uma CCB filhote que soma, ela sempre vem com o aditivo.  
   
 

### 00:47:08

   
**Tatiana Nogueira:** Então o aditivo é um filhote também. O aditivo pode ser uma CCB filhote aditivo. Não é uma CCB, ela é um legalmente é um instrumento de aditivo, não é uma cédula de crédito bancário. Esse aditivo, ele aditiva aqui, ó. Eu achei que era a neta, nãoela a gente criou, tá? A gente aconteceu isso? Não, mas aconteceu a cagada. Não era acontecer. Entendi. Agora eu entendi. É isso que eu tava que essa aditivo era dessa filhote aqui, ó. Tá bom? E aí quando você tem uma CCB filhote que ela subtrai, o que que ela faz? Ela também é um aditivo da CCB mãe. Só que eu tenho que tirar isso daí. Entendi. Tem que matar o irmão aí. Tudo que tava aqui dentro. Tudo assim, né? O valor ele vai somar. Entendi. E aí você também aditiva a CCB mãe porque você também tá mudando o valor dela. Tá bom. Fatura é um aditivo também da CCB mãe. Só que a fatura, ela sempre vai somar. Somar. Você nunca vai quitar nada. A fatura sempre soma e é sempre uma filhote e uma aditiva. Quando ele não paga a fatura, que daí vira isso daí que você falou, não é isso? Toda vez que ele não paga uma fatura, eu tenho uma CCD filhote vinculada ao cartão. O layout é outro, tá? Da mãe e um aditivo da Mor. Isso, tá? E ela sempre soma uma CCB filhote do cartão. Nunca vai matar uma CCB filhote que já tá vigente. Tá bom? A única forma de você matar uma CCB filhote é se você tiver uma CCB filhote de top vinculada ao auto que seja por reestruturação, que vocês chamam que seja reestruturação. Tá, ela  
   
 

### A transcrição foi encerrada após 00:49:24

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr