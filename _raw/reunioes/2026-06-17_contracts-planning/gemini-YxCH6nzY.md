# ð Observações  

 jun. 17, 2026

## \[Contracts\] Planning

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Planning](https://calendar.google.com/calendar/event?eid=M2tjOTdwdGNjMTZ2c2ZuZW1namZuNDlrMXNfMjAyNjA2MTdUMTgwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1lhmBsyc2vYBFDSCpEvMmIxtDLEmh2kycC6CYxCH6nzY/edit?usp=drive_web&tab=t.y18h4n8v2asp) 

  
  

### Resumo

Reunião de alinhamento revisou status do Q2, pendências de acesso administrativo e iniciativas estratégicas para o Q3.  
  
**Status Q2 e integrações**  
O ajuste de perfis para garantidor foi concluído. Decidiu-se investigar a viabilidade técnica de integrar a plataforma Contracts como backend para BSP.  
  
**Acesso e assinaturas automáticas**  
A implementação da assinatura automática aguarda acesso administrativo na Clix. A equipe buscará padronizar acessos administrativos via I\_A\_M para sustentação.  
  
**Planejamento para o Q3**  
As iniciativas para o próximo trimestre incluem modernização da arquitetura e migração para Fintech. Discussões sobre integração com o produto Consignado continuam visando evitar retrabalho.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Alinhar estratégia Contracts: Entrar em contato com André Pais para entender a visão estratégica do Contracts ser o backend da plataforma BSP e alinhar com Gabi.
  - \[Guilherme Malinski\] Investigar previsões Contracts: Verificar internamente se existe alguma previsão ou planos concretos sobre a migração de backend para o Contracts para ficar a par do tema.
  - \[Maicon Barbosa Fiuza\] Obter acesso admin: Entrar em contato com Victor Bajio para verificar se ele consegue realizar o cadastro de admin na conta da ClickSign para o time.
  - \[Henrique Luiz Sousa\] Padronizar acesso admin: Avaliar com o time a possibilidade de incluir todos como administradores na ferramenta através do sistema IAM para padronização.
  - \[Renato Filippelli\] Revisar guia integração: Ler a documentação reescrita por Natan sobre a integração de consignado e outros produtos na nova arquitetura.
  - \[Guilherme Malinski\] Discutir arquitetura widgets: Agendar reunião com Aurélio, incluindo o time, para discutir a viabilidade de utilizar os widgets de assinatura em consignado antes da modernização completa.

  
  

### Detalhes

  - **Plataforma BSP e Integração com Contracts**: Natan Rodrigues De Oliveira questionou se houve alguma conversa sobre utilizar a plataforma Contracts como backend para a plataforma BSP, uma ideia histórica mencionada em discussões passadas. Guilherme Malinski afirmou que não há discussões atuais sobre esse tema. Ficou definido que Guilherme Malinski conversará com André Pais e Gabi para alinhar se existe alguma visão ou planejamento futuro sobre essa integração ([00:05:23](https://docs.google.com/document/d/1lhmBsyc2vYBFDSCpEvMmIxtDLEmh2kycC6CYxCH6nzY/edit?ouid=108913238464406425154#heading=h.x4ieyvaaacvb)). Foi pontuado que, por tratar-se de outra aplicação e escopo, a viabilidade técnica e estratégica ainda não foi validada ([00:06:26](https://docs.google.com/document/d/1lhmBsyc2vYBFDSCpEvMmIxtDLEmh2kycC6CYxCH6nzY/edit?ouid=108913238464406425154#heading=h.h8pt4qj2flb)).
  - **Atualização de Q2 - Ajustes de Perfis**: Guilherme Malinski apresentou o status das atividades para o final do Q2. O ajuste de "outros perfis para o garantidor", realizado por Natan Rodrigues De Oliveira, foi concluído e não requer mais esforço de desenvolvimento, seguindo apenas para acompanhamento ([00:07:26](https://docs.google.com/document/d/1lhmBsyc2vYBFDSCpEvMmIxtDLEmh2kycC6CYxCH6nzY/edit?ouid=108913238464406425154#heading=h.bs66ek8sv48c)).
  - **Implementação de Assinatura Automática e Bloqueio de Acesso**: Maicon Barbosa Fiuza está implementando a assinatura automática de contrato, mas o progresso está impedido pela falta de acesso administrativo na conta da Clix. Henrique Luiz Sousa identificou, através de uma planilha, que a maioria dos antigos administradores do time BSP deixou a empresa e que Víctor Bajio ainda possui permissão. Henrique Luiz Sousa contatará Víctor Bajio para solicitar auxílio na concessão do acesso administrativo necessário para o time ([00:08:40](https://docs.google.com/document/d/1lhmBsyc2vYBFDSCpEvMmIxtDLEmh2kycC6CYxCH6nzY/edit?ouid=108913238464406425154#heading=h.aolbhhcemct7)) ([00:17:00](https://docs.google.com/document/d/1lhmBsyc2vYBFDSCpEvMmIxtDLEmh2kycC6CYxCH6nzY/edit?ouid=108913238464406425154#heading=h.n253pj6pjaub)).
  - **Prazo e Expectativas para o Final do Q2**: Guilherme Malinski estabeleceu o prazo até a metade da semana seguinte para a entrega da tela de assinatura e da tela de sucesso, visando permitir os testes pela equipe de Autor. Este prazo foi alinhado com o time de PPMA. Caso a automação não esteja pronta, o processo seguirá via assinatura manual no e-mail, conforme o fluxo atual, mas a automação é considerada a solução ideal ([00:09:35](https://docs.google.com/document/d/1lhmBsyc2vYBFDSCpEvMmIxtDLEmh2kycC6CYxCH6nzY/edit?ouid=108913238464406425154#heading=h.xniakyo2e8l0)).
  - **Suporte para Implementação de Faturas**: Maicon Barbosa Fiuza confirmou que está em contato com Igor para tratar da implementação do caminho de fatura não vencida. Igor fornecerá suporte na fase de testes, após a finalização do desenvolvimento, e auxiliará na geração de leads de cartão, caso necessário ([00:11:37](https://docs.google.com/document/d/1lhmBsyc2vYBFDSCpEvMmIxtDLEmh2kycC6CYxCH6nzY/edit?ouid=108913238464406425154#heading=h.j6w1gp4keq78)).
  - **Planejamento de Iniciativas para Q3**: Guilherme Malinski apresentou as iniciativas planejadas para o Q3, que incluem a modernização da arquitetura de contratos, a migração da Creditas SCD para o modelo de Fintech, o desenvolvimento de componentes de garantidor com Erika Miwa Takahama e a habilitação de disparos de contratos para assinatura via WhatsApp, utilizando a plataforma interna (Íris) para evitar custos com a API da Clix. Uma reunião foi agendada para o dia seguinte para estruturar essas atividades ([00:12:28](https://docs.google.com/document/d/1lhmBsyc2vYBFDSCpEvMmIxtDLEmh2kycC6CYxCH6nzY/edit?ouid=108913238464406425154#heading=h.j3fm8qjzevke)).
  - **Integração e Documentação para BUs**: Com o desenvolvimento da API 3.0 e a nova arquitetura, o time discutiu a necessidade de orientar as unidades de negócio (BUs) sobre como realizar a integração. Renato Filippelli sugeriu a criação de guias claros e o compartilhamento de templates. Natan Rodrigues De Oliveira confirmou a existência de um guia de integração e compartilhará a versão revisada com Renato Filippelli para garantir que as instruções para cenários como consignado e outros produtos estejam adequadas ([00:14:53](https://docs.google.com/document/d/1lhmBsyc2vYBFDSCpEvMmIxtDLEmh2kycC6CYxCH6nzY/edit?ouid=108913238464406425154#heading=h.1n5yvojwvx8i)).
  - **Padrão de Acesso Administrativo via IAM**: Henrique Luiz Sousa sugeriu que, além de buscar acesso imediato com Víctor Bajio, o time avalie a inclusão de acessos administrativos via IAM para todos os membros responsáveis pela sustentação da ferramenta, visando alinhar o processo ao padrão da Creditas. Renato Filippelli concordou com a necessidade de avaliar essa abordagem junto aos responsáveis ([00:17:00](https://docs.google.com/document/d/1lhmBsyc2vYBFDSCpEvMmIxtDLEmh2kycC6CYxCH6nzY/edit?ouid=108913238464406425154#heading=h.n253pj6pjaub)).
  - **Uso de Widgets no Produto Consignado**: Guilherme Malinski levantou um ponto sobre a possibilidade de utilizar a nova tela de assinatura (desenvolvida no monorrepositório) no produto Consignado. Houve uma preocupação inicial levantada por Malu e Aurélio sobre possíveis retrabalhos e a ausência de uma arquitetura de orquestração completa para Consignado no momento. Renato Filippelli, Henrique Luiz Sousa e Guilherme Malinski discutiram o equilíbrio entre migrar parcialmente para a nova estrutura de widgets ou aguardar a modernização total. O time agendará uma reunião para discutir tecnicamente com Malu e Aurélio a melhor forma de avançar sem gerar retrabalho excessivo ([00:19:05](https://docs.google.com/document/d/1lhmBsyc2vYBFDSCpEvMmIxtDLEmh2kycC6CYxCH6nzY/edit?ouid=108913238464406425154#heading=h.xfo5y0wngxd8)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Rs3jjWlrdm-ywvTXLxIxDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 17, 2026

## \[Contracts\] Planning - Transcrição

### 00:03:34

  

**Natan Rodrigues De Oliveira:** Ei, Renato\! Alô,

**Maicon Barbosa Fiuza:** Alô.

**Natan Rodrigues De Oliveira:** Marco. Alô,

**Maicon Barbosa Fiuza:** Alô.

**Natan Rodrigues De Oliveira:** alô,

**Maicon Barbosa Fiuza:** Ah.

**Natan Rodrigues De Oliveira:** alô.

**Renata Dias Batista:** E pessoal,

**Natan Rodrigues De Oliveira:** Me ouve bem?

**Renata Dias Batista:** sim.

**Natan Rodrigues De Oliveira:** Tá. Ah, pode crer.

**Maicon Barbosa Fiuza:** O meu tava ruim.

**Natan Rodrigues De Oliveira:** Me

**Maicon Barbosa Fiuza:** Te uso.

**Natan Rodrigues De Oliveira:** ouve.

**Guilherme Malinski:** E aí,

**Maicon Barbosa Fiuza:** E

**Guilherme Malinski:** galera?

**Natan Rodrigues De Oliveira:** E bele

**Renata Dias Batista:** Ja.

**Maicon Barbosa Fiuza:** aí,

**Guilherme Malinski:** Triaca,

**Renata Dias Batista:** Yeah.

**Guilherme Malinski:** né? Por mano,

**Maicon Barbosa Fiuza:** deu uma esquentadinho até.

**Guilherme Malinski:** aqui é muito gelado no meu quarto. Não bati só o dia inteiro na minha janela aqui,

**Maicon Barbosa Fiuza:** Put,

**Guilherme Malinski:** mano. Não bate nada. E é muito frio aqui. Muito frio. É muito gelado

  
  

### 00:05:23

  

**Natan Rodrigues De Oliveira:** Ah,

**Maicon Barbosa Fiuza:** caraca,

**Guilherme Malinski:** aqui.

**Natan Rodrigues De Oliveira:** beleza, Renato.

**Maicon Barbosa Fiuza:** tranquilo.

**Natan Rodrigues De Oliveira:** Ô, ô, Gui, pergunta, cara.

**Guilherme Malinski:** Olha

**Natan Rodrigues De Oliveira:** Eh, alguém já chegou em você com a ideia de trazer a plataforma

**Guilherme Malinski:** aí.

**Natan Rodrigues De Oliveira:** BSP para contracts e o backend dela ser o contract,

**Guilherme Malinski:** Não.

**Natan Rodrigues De Oliveira:** tá?

**Guilherme Malinski:** Quem? Quem te procurou para

**Natan Rodrigues De Oliveira:** Não, eh, foi uma conversa que eu tive há um tempo com o André Pais e assim,

**Guilherme Malinski:** falar?

**Natan Rodrigues De Oliveira:** cara, é uma coisa histórica, tá? Lá em BSP, a gente sempre falou de fazer o contract ser o backend da plataforma BSP, mas recentemente a gente conversou sobre um PR dele ali que ele tinha aberto e aí ele falou: "Não, mas veja bem, no futuro contract vai ser o back endal". Aí eu fiquei pensando se isso tá sendo conversado, dado toda essa estruturação que a gente fez para core components,

**Guilherme Malinski:** É, não tá não.

**Natan Rodrigues De Oliveira:** né?

**Guilherme Malinski:** Eu vou chamar ele, tá, para entender lá se eles têm alguma visão disso e eu vou alinhar com a Gabi também.

  
  

### 00:06:26

  

**Guilherme Malinski:** E antes de eu chegar, a Gabi tava sabendo de tudo da dos próximos passos, né, para compra que eles tinham previsto, mas eu não tô sabendo de nada não,

**Natan Rodrigues De Oliveira:** Tá? Porque um ponto aqui, a, o pagamento assim, se isso acontecer no futuro,

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** o pagamento é muito transparente pra gente, né? Eh, se isso vier a acontecer, talvez a gente tem que ter um pouco mais de conhecimento ali sobre, principalmente sobre o comprovante de pagamento, a gente pegar esse PDF e colocar lá na plataforma de documents, né?

**Guilherme Malinski:** Mhm.

**Natan Rodrigues De Oliveira:** Mas só devaneios

**Guilherme Malinski:** Mas é esquisito,

**Natan Rodrigues De Oliveira:** aí.

**Guilherme Malinski:** né? Porque é outra aplicação, né? O banquinho lá, né? Tipo, é, foge um pouco do escopo de contrax hoje, né? Pensando bem assim, né? Não sei, por mais que a gente fosse ser o dono do back end uma coisa totalmente diferente, né?

**Natan Rodrigues De Oliveira:** Então, eh, pelo que eu lembro assim da discussões do passado, é que aquela tela de BSP, BSP, né, a plataforma BSP, na verdade ela é uma plataforma, um frontin, um backoffice para lidar com os contratos,

  
  

### 00:07:26

  

**Guilherme Malinski:** M.

**Natan Rodrigues De Oliveira:** né? Então ali tem questão de assinatura, questão de pagamentos, tudo mais, né? Aí estavam querendo no passado trazer isso para contracts. Mas enfim, eu confesso que eu não tenho muito contexto do das motivações, tá? Mas deixa isso pro futuro.

**Guilherme Malinski:** Vou anotar.

**Natan Rodrigues De Oliveira:** Se não se não chegou, então menos

**Guilherme Malinski:** Tá,

**Natan Rodrigues De Oliveira:** mal.

**Guilherme Malinski:** vou anotar aqui só para ver lá se eles tem alguma previsão de alguma coisa, só para mim ficar mais tranquilo sobre esse tema aí também.

**Natan Rodrigues De Oliveira:** Fechou.

**Guilherme Malinski:** Beleza? Boa. Bom, vamos lá então puxar aqui. Então, estamos na terceira semana de junho, quase finalizando o Q2. Aqui tem meia semana dessa semana e mais uma semana semana que vem pra gente finalizar e aí a gente já vai entrar em Q3 ali para julho. Beleza? Aí só pra gente alinhar o que a gente tá tocando aqui agora, o Natasu ajuste ali de contrax outros perfis pro garantidor que ele passou ali na dele assíncrona pra gente e aí agora ele tá testando nos contratos ali o que ele tá fazendo, tá?

  
  

### 00:08:40

  

**Guilherme Malinski:** Mas daí eu considerei aqui que não tem mais nenhum ajuste do controx outros perfis aqui para fazer e a gente entregou. Beleza? Mas o acompanhamento ali daí tranquilo, não tem esforço de desenvolvimento, mas a gente segue acompanhando ali. Aí tem a assinatura automática de contrato, que é o que o Maicon tá implementando aqui. Então eu vi que ele tem um detalhe ali do técnico que ele tá mexendo e tem o empendimento do chamado ainda lá para criar a conta de mim pra gente. Aí uma dúvida, a gente consegue escalar para alguém dar uma prioridade nesse chamado aí para liberar? É acesso no quê? É a conta da Clix ou é interno aqui?

**Maicon Barbosa Fiuza:** Cara, precisa de alguém que tem acesso de admin lá na conta da Crix para configurar pra gente,

**Guilherme Malinski:** Vocês

**Maicon Barbosa Fiuza:** porque a gente pediu acesso, mas aí deram um acesso normal pra gente, não de admin,

**Guilherme Malinski:** sabem alguém que tenha esse acesso de admin hoje?

**Maicon Barbosa Fiuza:** Cara, lá no chamado aqui.

**Henrique Luiz Sousa:** Eu rapidão,

**Maicon Barbosa Fiuza:** Perdão, Henrique, pode

**Henrique Luiz Sousa:** eh, eu consegui uma uma planilha lá da Click

  
  

### 00:09:35

  

**Maicon Barbosa Fiuza:** falar.

**Henrique Luiz Sousa:** Signas com acesso de admin. Eu tava eu consegui peguei peguei quase agora ela. Tô vou procurar uma pessoa que tenha esse acesso para possa nos

**Maicon Barbosa Fiuza:** Uhum.

**Henrique Luiz Sousa:** ajudar.

**Maicon Barbosa Fiuza:** Thank you demais.

**Guilherme Malinski:** Então, maravilha. Então, e daí a gente já desbloqueia essa parte ali. Daí eu eu acho que não tá tendo impedimento nas outras tarefas do Michael, mas ela é o impeditivo pra gente poder liberar depois de testar,

**Maicon Barbosa Fiuza:** M.

**Guilherme Malinski:** né? Mas boa, boa beleza. Aí a gente tem aqui a criação da cela de assinatura e sucesso. A Renata comentou ali também na dele o que ela tava puxando e tava fazendo ali, mas sem impedimento do lado dela ali por enquanto. Então acho que não precisa escalar nada aqui pra gente se ajudar. Bom, eu acho que é isso. E para que para fechar Q2, é isso que é esperado aqui da gente entregar. Vocês estão confortável com o prazo aqui? Eu coloquei da assinatura em tela e a tela de sucesso até meio da semana que vem pra gente tá liberando pra galera de Autor tá testando.

  
  

### 00:10:36

  

**Guilherme Malinski:** Você tá confortável, Renato, com esse?

**Renata Dias Batista:** Uhum. Sim,

**Guilherme Malinski:** Tá, eu passei,

**Renata Dias Batista:** acho que vai tá sim.

**Guilherme Malinski:** tá? Eu passei as datas lá e eu já tô alinhando com o time de PPMA, que é a galera que faz a gestão das nossas iniciativas aqui, esse prazo, tá? Se for cair, precisa me avisar um pouquinho antes de cair mesmo para eu poder renegociar com eles lá o que vai cair para Q3, tá? Mas eu tô considerando que não vai cair nada, tá bom? Já passei as datas lá para eles. E o da assinatura eu considerei até a última semana do mês ali pra gente não tem impedimento lá com PPMA, porque não envolve modernização de arquitetura e não tem dependência com ninguém ali no geral, né? Mas daí é importante por conta do cartão de crédito, como do período que a gente lançou até dar um mês de contratação de cartão de crédito e alguém usar essa fatura de cartão de crédito, vai se incar certinho com time caso alguém não pague uma fatura e a gente tem essa assinatura automática, tá? Se não lançar, não tem problema, vai cair no e-mail lá da Júlia, ela vai assinar o manual por enquanto, mas se tiver pronta a automação aqui já é excelente, tá?

  
  

### 00:11:37

  

**Guilherme Malinski:** Beleza?

**Maicon Barbosa Fiuza:** Perfeito, Gu. He.

**Guilherme Malinski:** Aí, Maon, tipo, acho que só para alinhar também, não sei se eu te passei também, eu falei com com o Anderson recente e aí ele passou, eu não sei se o André Passo tá, não sei se você chamou o André Passo para tirar alguma dúvida de alguma coisa, ele falou que tá meio corridão lá com algumas coisas. Se você precisar de alguma ajuda para entender em qual implementação eles fizeram lá aquele caminho da fatura não vencida, você chama o Igor, tá? Eu acho que acho que eu cheguei a mandar em algum momento.

**Maicon Barbosa Fiuza:** Falei com ele, até me passou ele.

**Guilherme Malinski:** Ah, tá.

**Maicon Barbosa Fiuza:** Aí ele até falou que vai apoiar quando a gente finalizar o desenvolvimento para testar lá se precisar de lead do cartão, ele gera pra gente.

**Guilherme Malinski:** Não demorou porque era ele ele que ficou à disposição lá pro para ajudar a gente aqui, tá? Para apoiar a gente aí nessa iniciativa. Bom, é isso no geral aqui. Vocês têm algum outro ponto, alguma coisa? Eu tô eu tenho algumas iniciativas do Q3, mas eu marquei uma agenda para amanhã pra gente falar, tá?

  
  

### 00:12:28

  

**Guilherme Malinski:** até para pegar aqui do nosso lado aí o Natã, até para pedir ajuda do Nathan de tudo que a gente identifica como modernização de contracts pra gente poder fazer em que três, estado. Daí a gente levanta aqui o esforço. Nota comenta daquela migração do banco até hoje pra gente lá, mas aí a gente tem que ver se é bom, se vai dar tempo de fazer isso, o quão de esforço é, se tem que envolver o trisquad. Mas eu acho muito bom, né, do do nosso ponto de vista de contrato, a gente já começar entrar no modelo de créditas fintec, né, usar o serviço da crédit Fintec e já passar tudo que precisa passar para pro padrão para padrão da empresa, né? Então, migrar lá para post banco, enfim, sair da Creditas SCD e vir para Fintec. Eh, tem algumas coisas de garantidor aqui. Eu eu tive uma agenda com a Tati ontem sobre ontem. foi ontem sobre garantidor. E aí eu vou estudar com a Érica aqui agora que a gente liberou os componentes de renda a experiência do garantidor em contract como que a gente tava pensando para fazer e ela vai ser um dos itens de Q3 também, tá? E também habilitar o canal para disparar o contrato para assinar via o canal do WhatsApp usando a plataforma interna aqui da da Creditas, tá?

  
  

### 00:13:42

  

**Guilherme Malinski:** usando a íris lá toda o o time de communication se precisar para para alguma coisa, pra gente poder fazer esses disparos do link via WhatsApp. Então a gente tem esse serviço, tá, para disparar no WhatsApp do cliente sem precisar usar a API interna lá da Clix, porque eles têm um custo para isso. Se a gente já tem a plataforma interna que é melhor, tá? Mas daí amanhã a gente conversa, tá? Eu tô terminando de estruturar as primeiras semanas aqui, a gente vai falando juntos lá o que que tem de oportunidade. Beleza, galera? Eu acho que é só isso, tá? Eu não sei se tem algum ponto para alinhar aqui de contrix. Eu acho que não com o Renato ali de orquestração, mas eu acho que não. Eu acho que só quando as telas ficarem prontas aqui de assinatura e sucesso, elas já vão estar lá no modelo de widgets paraa nova arquitetura poder consumir e utilizar. E vai ter um ajuste que vai ter que fazer, que é de chamar a nova API para utilizar essa assinatura em tela, que é o que a gente desenvolveu da API 3.0 e o orquestrador, o a autoecity nova arquitetura que vai ter o domínio do seu template de contrato para mandar para Contrax fazer emissão também.

  
  

### 00:14:53

  

**Guilherme Malinski:** Então acho que tem esse ajuste para ser previsto em orquestração, tá? para poder utilizar essa versão aqui.

**Renato Filippelli:** Boa.

**Guilherme Malinski:** M.

**Renato Filippelli:** Esse é um ponto que assim a BU não tem noção do que é isso, tá? Então talvez uma forma de informar as BUUS o que que elas precisam fazer ajuda. Acho que o Natão começou a documentar ali no no Confluence um tempo atrás, né? confluente ou confluência, eu sempre confundo. Eh, mas a gente precisa de alguma forma deixar claro pros nossos clientes o que que eles precisam, que caminho eles precisam seguir ou minimamente qual que é o ID do template para que eles utilizarem se for esse cenário, sabe? Porque como tá no domínio muito aqui dentro, o pessoal de fora não tem ideia do que seja

**Guilherme Malinski:** 와 O Natã já chegou até montar, né, Natã? Acho que já tá até pronto ali o gu de integração,

**Renato Filippelli:** isso.

**Guilherme Malinski:** não

**Natan Rodrigues De Oliveira:** É, então a gente tem esse guia,

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** mas se se eles precisarem a gente pode passar o template também, tá? Acho que foi é uma boa que o Renato comentou.

  
  

### 00:15:53

  

**Natan Rodrigues De Oliveira:** A gente tem uns templates aqui, por exemplo, de consignado. A gente pode passar todos os templates para eles ali para eles poderem

**Renato Filippelli:** É,

**Natan Rodrigues De Oliveira:** manejar.

**Guilherme Malinski:** Tá.

**Renato Filippelli:** a gente precisa meio que se ajudá-los a conseguir migrar, sabe? Então, eh, tipo um guia consignado, você vai precisar executar essas tarefas aqui dessa forma, eh, autoepit, dessa outra forma. Acho que assim é ganha ganha, sabe? A gente consegue desligar as aplicações, os recursos que a gente tem no modelo antigo e o pessoal consegue migrar de uma forma mais fácil também.

**Natan Rodrigues De Oliveira:** Então, fechou aí. Ô re, eu vou te eu vou compartilhar contigo novamente a a doc, porque eu fiz uma rescrita, acho que você já tinha partido lá pro para Nova York, né? Eh, aí se tu pudesse só dar uma lida, porque eu tentei deixar meio que assim também pro pro consignado, autoep, tal.

**Renato Filippelli:** Boas.

**Natan Rodrigues De Oliveira:** Aí você dá uma lida lá novamente.

**Renato Filippelli:** Beleza.

**Henrique Luiz Sousa:** Eh, olhando aqui o relatório, tem uma notícia ruim e uma boa, tá? Eh, a ruim é que parece que todo mundo já foi embora da da Creditas que que tinha permissão de administrador.

  
  

### 00:17:00

  

**Henrique Luiz Sousa:** A não, todo mundo não, só Víctor Bajio tá aqui, né, ainda. Então, ele tem permissão de administrador lá. talvez com ele já consiga fazer esse cadastrar aí,

**Maicon Barbosa Fiuza:** Угу.

**Henrique Luiz Sousa:** vê se ele consegue, vê se ele quebra essa pra gente. E pelo que eu tô vendo aqui, os administradores antes eram eram os membros do time de BSP, né? O Aníbal era administrador, Milena Costa, Vinícius Vilar, Wudson Santos. Então, acho que a gente vai poder seguir essa linha também e ser administrador, né, dessa dessa conta pelo menos da LRT.

**Maicon Barbosa Fiuza:** O Bajo, eu vou mandar mensagem para ele que eu trabalhei com ele um tempinho aqui.

**Henrique Luiz Sousa:** Eh,

**Maicon Barbosa Fiuza:** Então já vou encher o saco dele lá já.

**Henrique Luiz Sousa:** boa. É, vê se ele consegue ajudar nesse cadastro aí do do que precisa.

**Maicon Barbosa Fiuza:** Uhum.

**Henrique Luiz Sousa:** Se se ele não conseguir, a gente para inclusão do do time, né, como de mim.

**Maicon Barbosa Fiuza:** Boa. Tak.

**Henrique Luiz Sousa:** Boa.

**Renato Filippelli:** Acho que só esse ponto de fornecedor, Henrique, acho que a gente precisa de alguma forma entrar num padrão Creditas, que é um, não sei como funciona,

  
  

### 00:18:14

  

**Henrique Luiz Sousa:** Então,

**Renato Filippelli:** mas eu ah,

**Henrique Luiz Sousa:** já tem via IAM, né? Mas é,

**Renato Filippelli:** já é assim.

**Henrique Luiz Sousa:** o acesso normal é via IAM, só que a gente eh não tem essa opção de admin hoje. Talvez valha incluir lá também através do do IAM para tá no padrão,

**Renato Filippelli:** Ah, sim, com

**Henrique Luiz Sousa:** né?

**Renato Filippelli:** certeza.

**Henrique Luiz Sousa:** Mas como time, eh, entendo que todos nós precisamos ter, né? A gente quem sustenta a ferramenta,

**Renato Filippelli:** Não sei.

**Henrique Luiz Sousa:** você acha que não é?

**Renato Filippelli:** É, acho que vale uma avaliação junto com ele, sabe?

**Henrique Luiz Sousa:** É boa. Mas beleza,

**Renato Filippelli:** Pessoal,

**Henrique Luiz Sousa:** eu vou vou tocar essa parte.

**Renato Filippelli:** tem uns questionamentos interessantes que pra gente faz sentido, não é? No final das contas ali por de trás, às vezes faz sentido, às vezes não, sabe? Mas é bom tá liando com ele.

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Boa. Eh, eu tenho outro ponto aí. É mais uma dúvida aqui. Dúvida não, mas é uma provocação.

  
  

### 00:19:05

  

**Guilherme Malinski:** Eu falei com a Malu lá sobre essa assinatura em tela, que ela ia poder utilizar em consignado, dado que o Mateus Alcova falou que a gente consegue, outros produtos conseguiriam utilizar essa experiência que tá lá no monorrepositório aí pensando principalmente em consignado para comprex. E aí eu já tava conversando com ela tal de ela prevê o esforço em Q3 para poder implementar essa tela. eles conseguirem ajustar consignado para entrar no novo fluxo de contracts. E aí ela comentou que ela teve uma reunião com o Aurélio no qual ele não recomendou consignado que tá fora da nova arquitetura utilizar os os as telas que estão lá em widgets, né? E aí me preocupou um pouco porque dado roadmap de orquestração, a gente vai demorar a chegar em consignado, né? Q4 seria home. Se a gente fosse como orquestração para consignado para fazer modernização de arquitetura, seria lá para Q1, Q2 e olhe lá, sabe? E até lá consignado não colheria do fruto dessa tela que a gente criou e eles poderiam utilizar, né? E aí eu até entendo o por que ele falou, mas é por conta do retrabalho, né? eh em uma estrutura onde tem orquestração para ir chamando as ações através dos steps lá que a gente vai ter.

  
  

### 00:20:22

  

**Guilherme Malinski:** Sem o orquestrador tem que acionar um end point diretamente, fazer tudo isso ali bem bem hardcoded ali no produto, né? Então depois quando viesse a nova arquitetura, eu entendo que teria que adaptar tudo para que o orquestrador fizesse tudo isso, mas eu não sei se é legal esperar tanto tempo, sabe? Então eu eu vou puxar uma agenda aqui depois, acho que é só para alinhar com o Aurélio. Aí eu ia concluir vocês do time também,

**Renato Filippelli:** Eh, para mim acho que na verdade são é mais de um tema,

**Guilherme Malinski:** porque

**Renato Filippelli:** tá? Acho que não é migrar tudo para nova arquitetura, dá para fazer meio caminho. Eu, se eu puder me incluir nessa

**Guilherme Malinski:** tá bom, porque é isso,

**Renato Filippelli:** aí

**Guilherme Malinski:** sabe? Eu acho que conseguir nada pode colher já do benefício da tela sem acontecer essa modernização lá, sabe? por enquanto.

**Renato Filippelli:** no a parte de backend só mudariam pro widget.

**Guilherme Malinski:** Isso, isso aí, entendeu? Só para utilizar o widget apontando lá pro repositório de wids,

**Renato Filippelli:** Tem.

**Guilherme Malinski:** utilizando a estrutura de contra, sem mais nada, sabe?

  
  

### 00:21:20

  

**Guilherme Malinski:** Eles fazendo todo toda a integração aqui,

**Renato Filippelli:** Uhum.

**Guilherme Malinski:** né? Então, só esse o ponto, porque eles já poderiam ter um baita de um ganho lá, né? Malu tá esperando essa iniciativa aqui também da gente, né?

**Renato Filippelli:** É, é bom para comandar com a Malu.

**Guilherme Malinski:** Tá.

**Renato Filippelli:** Fala, Malu, já vem com pé embaixo. Que que vai dar de turn aí fazendo isso? Que que imagina? Que aí tecnicamente a gente conversa.

**Guilherme Malinski:** Beleza, eu vou avisar ela aqui e aí eu vou marcar uma agendinha pra gente trocar essa ideia,

**Henrique Luiz Sousa:** Me inclui também, Gui, por favor. Acho que biometria e documentoscopia são afetados também,

**Guilherme Malinski:** senhores.

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** Mus

**Renato Filippelli:** Eh,

**Henrique Luiz Sousa:** É, porque o ideal,

**Renato Filippelli:** por quê?

**Henrique Luiz Sousa:** o ideal é que eles migrem pro CJ Wedits pra gente descontinuar o que tá lá em trust, né? Senão a gente vai ter que ter convivência dupla.

**Renato Filippelli:** Então,

**Henrique Luiz Sousa:** Aí não é sustentável.

  
  

### 00:22:08

  

**Renato Filippelli:** mas o o ponto é esse, eh,

**Henrique Luiz Sousa:** Aham.

**Renato Filippelli:** não dá para matar se não tiver no orquestrador.

**Henrique Luiz Sousa:** Hum.

**Renato Filippelli:** Enquanto não tiver numa esteira única, a gente vai ter que ter dois eh dois canais de entrada,

**Henrique Luiz Sousa:** Entendi.

**Renato Filippelli:** né? Não

**Henrique Luiz Sousa:** Hum. Mas a gente não pode eh você aí você esteve lá em benefícios,

**Renato Filippelli:** sei.

**Henrique Luiz Sousa:** você tem até bastante contexto para responder isso. A gente não pode usar o o idit como como é usado no no que foi implementado anteriormente. Adicionar lá o IT, injetar ele.

**Renato Filippelli:** Cara, é a mesma dúvida que o Mat falou que é possível, mas não sei se tem alguma coisa a mais por outros outros

**Henrique Luiz Sousa:** É. Uhum. Né? Porque,

**Renato Filippelli:** componentes.

**Henrique Luiz Sousa:** sei lá, a gente engessa muito, né, se ficar dependente do orquestrador.

**Guilherme Malinski:** é que vai ter bastante trabalho,

**Henrique Luiz Sousa:** Bom, enfim,

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** Você você não acha? Tipo,

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** a gente migra vários componentes lá para usar o edit,

**Renato Filippelli:** É, acho que o ponto é esse.

**Henrique Luiz Sousa:** Depende.

**Renato Filippelli:** ficar migrando pouquinho pouquinho,

**Guilherme Malinski:** né?

**Renato Filippelli:** vale a pena já migrar tudo,

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** mas acho que é uma discussão boa. M.

**Guilherme Malinski:** Beleza?

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Bom, é isso, galera. Aí amanhã a gente troca ideia mais aqui, só para refletir o Q3 aqui. Beleza, fechou?

**Henrique Luiz Sousa:** Fechou.

**Guilherme Malinski:** Bele, então qualqu coisa vocês dão um toque no SL. Valeu, galera.

**Henrique Luiz Sousa:** Valeu, gente.

**Natan Rodrigues De Oliveira:** Valeu,

**Erika Miwa Takahama:** Valeu, pessoal.

**Maicon Barbosa Fiuza:** Valeu, gente.

**Renata Dias Batista:** Ai, minha gente.

**Maicon Barbosa Fiuza:** Ч.

  
  

### A transcrição foi encerrada após 00:23:50

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr