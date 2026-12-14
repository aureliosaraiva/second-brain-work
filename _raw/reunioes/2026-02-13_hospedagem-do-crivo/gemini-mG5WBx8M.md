# ð Observações  

 13 de fev. de 2026

## Hospedagem do Crivo

Convidados [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com) [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Mariana Marcela Mercier De Oliveira](mailto:mariana.mercier@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com)

Anexos [Hospedagem do Crivo](https://www.google.com/calendar/event?eid=Mzd1b3FqbHQyczExMmpwc290cnIzcWU2aWdfMjAyNjAyMTNUMTQzMDAwWiBhbmEubHVjaWFAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.drn71hjkkfr2) 

  

### Resumo

Rafael Leonardo iniciou o encontro para finalizar o documento de recomendações sobre a hospedagem do crivo e o plano de migração, apresentando três opções de hospedagem, enquanto Cleonice Dos Santos Cavalcante propôs uma quarta opção, Opção D, para criar um ambiente inicial no SQL Server e Aurora rodando em paralelo para evitar impacto no negócio devido à perda de *cache*, mas Renato Zannon e Rafael Leonardo levantaram dúvidas sobre a viabilidade técnica e o esforço duplicado. Cleonice Dos Santos Cavalcante também levantou a questão da falta de operação 24/7 para o sistema crivo, que Eduardo Costa e Jefferson Schwantes consideram um risco e algo a ser estruturado em outro fórum, concordando em adicionar um risco mapeado sobre a falta de processo organizacional de sobreaviso.  
Rafael Leonardo e Jefferson Schwantes inclinaram-se pela Opção C (Aurora PostgreSQL) como a mais simples e com ganhos operacionais a longo prazo, com Cleonice Dos Santos Cavalcante e Mariana Marcela Mercier De Oliveira tecnicamente endossando-a, mas a decisão foi adiada para quantificar o prejuízo da perda do *cache* inicial; Miriam Komatsu reforçou que o *downtime* (estimado em dezenas de minutos na Opção C) seria preferível ao tempo de inatividade prolongado que o reaproveitamento de *cache* (Opção B) causaria. Rodrigo Silva De Carvalho questionou se o estudo considerou o aumento de volumetria de médio e longo prazo, e Jefferson Schwantes e Eduardo Costa reiteraram que a sustentação da Transunion, que tem custos mensais de R$ 540.000 a R$ 640.000, é a maior dor devido à falta de escalabilidade. Rafael Leonardo sinalizou que a Opção C era o consenso (enviesado), mas que o documento seria revisado e enviado a Ricardo com a ressalva de que a decisão final dependeria dos números de custo do *cache*.

### Detalhes

  - **Fechamento de Documento de Recomendações e Plano de Migração** Rafael Leonardo iniciou a reunião destacando a necessidade de finalizar o documento de recomendações sobre a hospedagem do crivo e definir um plano de migração de alto nível para fornecer expectativas de próximos passos ou prazos à companhia. Renato Zannon perguntou se todos estavam confortáveis com as três opções de hospedagem em avaliação, e Mariana Marcela Mercier De Oliveira confirmou, mencionando uma quarta opção sugerida em conversa com Cleonice Dos Santos Cavalcante ([00:00:00](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.cqsus475rbk7)).
  - **Proposta de Estratégia de Migração Intermediária** Cleonice Dos Santos Cavalcante propôs uma quarta opção, sugerindo a criação inicial de um ambiente no SQL Server, com um ambiente Aurora rodando em paralelo para criar o *cache* necessário antes de migrar totalmente para o Aurora ([00:00:00](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.cqsus475rbk7)). Renato Zannon expressou dúvidas quanto à possibilidade de transferir ou reutilizar o *cache* entre o SQL Server e o PostgreSQL ([00:01:53](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.j3mubs1oknpj)). Eles consideraram esta Opção D como uma estratégia intermediária tecnicamente possível, embora envolvesse ter duas janelas de migração, o que seria uma desvantagem ([00:03:23](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.elevtwk2n0ue)).
  - **Objetivo da Alternativa Intermediária e Desafios de** ***Cache*** Rafael Leonardo buscou esclarecimentos sobre a variável que Cleonice Dos Santos Cavalcante estava tentando otimizar com a alternativa D, perguntando se era para evitar o impacto no negócio de precisar reprocessar clientes ou otimizar o custo de consultas a birôs por falta de *cache*. Cleonice Dos Santos Cavalcante confirmou que o objetivo era reduzir o impacto no negócio ([00:04:55](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.pmr4barxenbt)). Renato Zannon reforçou que, tecnicamente, a reutilização do *cache* em uma mudança de SQL Server para PostgreSQL parecia improvável, o que tornaria a Opção D, com duas janelas de migração, menos viável em termos de esforço e tempo ([00:06:13](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.vdsyf3d61bib)).
  - **Necessidade de Operação 24/7 para Sistema Crítico** Cleonice Dos Santos Cavalcante levantou a questão da falta de operação 24/7, sobreaviso e plantão para o sistema crivo, que consideram ser crítico ([00:07:27](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.qsptv78wl0a6)). Eduardo Costa observou que a Creditas não possui formalmente operação 24/7 para nenhum sistema, mas que o procedimento atual envolve alertas e acionamento de pessoas ([00:09:04](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.217ythbcjga)). Cleonice Dos Santos Cavalcante mencionou que este ponto já havia sido levado ao Forcano, com planos de mapeamento e preparação para uma operação 24/7, e sugeriu que o custo do sobreaviso deveria ser incluído no documento de custos de internalização ([00:10:04](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.yhyphayz5xo4)).
  - **Custo e Risco de Sobreaviso para Aplicações Críticas** Rafael Leonardo questionou a inclusão de um custo adicional de sobreaviso, dado que isso não existe para nenhum outro contexto de aplicação crítica na Creditas. Eduardo Costa concordou que não deveria ser um pré-requisito, mas sugeriu destacar o cenário atual de risco e a necessidade de avaliar a estruturação de um atendimento mais formal em outro fórum ([00:12:43](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.b5kt3qnrs97j)). Jefferson Schwantes complementou que, no caso do banco, o agravante é a tecnologia Windows e a falta de *skill* interno para sustentação ([00:14:17](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.palyfpbfcp6h)). Rafael Leonardo incluiu uma observação sobre o custo de pessoal listado e adicionou um risco mapeado relacionado à falta de processo organizacional de sobreaviso ([00:15:30](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.9s51xrcu0b0q)).
  - **Recomendação Preliminar da Opção C e Incerteza do Custo do** ***Cache*** Rafael Leonardo e Jefferson Schwantes inclinaram-se pela Opção C (Aurora PostgreSQL) com base na complexidade da janela de migração, facilidade de *rollback* e força operacional a longo prazo, incluindo o custo de infraestrutura. Mariana Marcela Mercier De Oliveira ressalvou que a decisão dependia da quantificação do prejuízo por não ter o *cache* ([00:17:30](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.thxwpzo5wg6m)). Eles estavam buscando dados de custo, incluindo a possibilidade de a economia se pagar, embora o tempo para isso fosse incerto ([00:18:57](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.w6a9dg6l0sc)).
  - **Análise Técnica da Opção C (Aurora PostgreSQL)** Cleonice Dos Santos Cavalcante e Mariana Marcela Mercier De Oliveira tecnicamente endossaram a Opção C por ser a mais simples, sem necessidade de migrar dados, apenas configurar o ambiente e testar antecipadamente ([00:20:20](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.caoi1ot1diai)). Mariana Marcela Mercier De Oliveira destacou que restaurar o backup do SQL Server levaria muitas horas, tornando o *rollback* arriscado ([00:21:33](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.1o5ko1g3bau6)). Eles observaram que a Opção C ofereceria ganhos de performance e estaria alinhada com a AWS, mas ressalvas financeiras persistiam em relação ao custo de perda do *cache* inicial e o custo de manter histórico e backup com a Transunion ([00:22:32](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.t7vrfw5zj5f8)).
  - **Impacto no Negócio e** ***Downtime*** **da Migração** Miriam Komatsu questionou a ordem de grandeza do *downtime* na migração ([00:23:47](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.d0htcp7cvojn)). Rafael Leonardo estimou que a Opção C envolveria um *downtime* de dezenas de minutos (tempo de propagação da virada das aplicações) ([00:25:20](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.erjwotrlwp2e)). Em contraste, a Opção B (reaproveitamento de *cache*) poderia envolver um *downtime* de algumas horas, devido ao tempo de transferência e restauração do backup ([00:26:37](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.wu3ieel9hwbj)). Miriam Komatsu enfatizou que, se tivessem que ponderar entre o *cache* e o tempo fora do ar, o *cache* seria sacrificado, visto que uma hora sem crivo resultaria em perda de entrada de *leads* e, portanto, de dinheiro ([00:34:05](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.be10bsj9i1z7)).
  - **Estratégias de Teste e Validação Antes da Virada** Eduardo Costa sugeriu usar a estratégia da Opção B de realizar um backup completo e restaurá-lo alguns dias antes para testar o ambiente em geral ([00:26:37](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.wu3ieel9hwbj)). Rafael Leonardo concordou que isso era plausível para as Opções B e C ([00:28:05](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.fbhyzqd11ilc)). Eduardo Costa ressaltou que o ambiente de homologação atual não é suficiente para testes, e seria necessário preparar políticas e amostras de análises para rodar testes no novo ambiente antes da virada, para mitigar riscos de incompatibilidade e falhas em *drivers* ([00:31:09](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.vmnomctsdfv3)).
  - **Definição de Cronograma e Volumetria Futura** Rafael Leonardo admitiu que o cronograma de internalização era o item mais em aberto, dependendo de informações da Transunion e estimativas internas. Rodrigo Silva De Carvalho levantou a questão se o estudo considerou o aumento de volumetria de médio e longo prazo e o consequente aumento de custo para a Creditas ao gerenciar a infraestrutura internamente ([00:39:05](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.3r3lm9r0vulv)). Rafael Leonardo respondeu que isso não fez parte do estudo de TDR, pois faltava observabilidade nas instâncias e informações da Transunion sobre o impacto do aumento da demanda ([00:41:51](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.7837ktgih0dj)).
  - **Desafios e Custos Atuais com a Transunion** Jefferson Schwantes e Eduardo Costa reiteraram que a maior dor era a sustentação da Transunion, que não atende às necessidades de escalabilidade ([00:44:33](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.jg96r99ski2t)). Rafael Leonardo compartilhou dados de última hora, indicando que os gastos médios mensais com a Transunion foram de R$ 540.000 (janeiro a dezembro de 2025) e R$ 640.000 (média dos últimos 3 meses) ([00:47:36](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.srz6438d25ar)). Eles suspeitaram que parte desse valor (R$ 550.000) era pelo uso do produto crivo e uma parcela menor (R$ 67.000) por consultas a fontes externas, mas concordaram que era necessário esperar o detalhamento da Miriam ([00:51:21](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.asudh5u39oqq)).
  - **Próximos Passos e Fechamento do Documento** Rafael Leonardo concluiu que havia um consenso (enviesado) em favor da Opção C, mas que não havia uma decisão final devido à dependência dos números de custo do *cache*. Eles decidiram sinalizar que não seria possível ter todas as informações para o Forcano ([00:37:17](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.mwe26ngnr8yh)). Eles se comprometeram a deixar claro no documento que a decisão poderia mudar com base nos custos associados e que Rafael Leonardo tentaria descrever as etapas de migração para revisão, para que o documento fosse enviado ao Ricardo até o final do dia ([00:53:04](https://docs.google.com/document/d/1RmCGT4YrhKZc5SeFEQuk3JZkkbo5hSgMVrYmG5WBx8M/edit?ouid=108913238464406425154#heading=h.qlyq6eppbkrm)).

### Próximas etapas sugeridas

  - Mariana Marcela Mercier De Oliveira irá registrar no documento a recomendação de seguir com a Opção C, com ressalvas em relação aos custos e a necessidade de conversar com a C6 antes de bater o martelo.
  - Rafael Leonardo irá descrever as etapas de migração em alto nível e solicitar que os outros participantes revisem a descrição no canal para enviar o documento final ao Ricardo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=K7khskDkm_80Fv-EtWf8DxIWOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 13 de fev. de 2026

## Hospedagem do Crivo - Transcrição

### 00:00:00

   
**Rafael Leonardo:** eh, valeu para quemou o Gemini, eh, a gente precisa fechar doc de recomendações em relação à hospedagem do cripo e conseguir definir algum eh minimamente eh em alto nível, algum plano de como essa migração funcionaria, para que a gente consiga dar uma expectativa de de próximos passos ou de prazos ou etc para companhia. Eh, acho que primeira dúvida aqui, todo mundo eh leu a documentação recentemente, enfim, tem alguma dúvida ou acha que precisa de mais contexto para que a gente continue aqui? Sim.  
**Jefferson Schwantes:** Eu já li, já li, já revisei.  
**Mariana Marcela Mercier De Oliveira:** Sim, também.  
**Renato Zannon:** Pô, todo mundo confortável com as três opções que a gente tá avaliando.  
**Mariana Marcela Mercier De Oliveira:** Sim. Eh, tava conversando com a Clé hoje de manhã e temos uma sugestão de mais uma  
**Renato Zannon:** Вот.  
**Mariana Marcela Mercier De Oliveira:** opção. Quer falar aí, Cléo?  
**Rafael Leonardo:** Boa. Perfeito.  
**Mariana Marcela Mercier De Oliveira:** Ah.  
**Cleonice Dos Santos Cavalcante:** Eh, bom dia, pessoal. Eu não sei se é possível, mas conversando com a Mari mais cedo, surgiu uma ideia de eh a gente ter criar esse ambiente no SQL Server, tá? Eh, em paralelo a gente ter um ambiente eh com o Aurora e a gente rodar em paralelo ali junto no Aurora para criar o cash que a gente precisaria para passar a utilizar o  
   
 

### 00:01:53

   
**Rafael Leonardo:** é  
**Cleonice Dos Santos Cavalcante:** Aurora futuramente. Então, quanto tempo que é de cash que a gente precisa ter? Qual período de cash?  
**Rafael Leonardo:** produtivo.  
**Cleonice Dos Santos Cavalcante:** 6 meses. Se meses é bastante tempo. É, para manter esses dois ambientes. Seria possível rodar num ambiente, sei lá, de stagem ali no Aurora pra gente ir criando esse cash para depois a gente desligar, poder desligar o SQL Server e usar o Aurora. Eu não sei se isso é possível ou se é viável também eh falando em termo de grana, mas como a diferença de custo entre SK Server e Aurora é muito grande, eh me surgiu essa essa ideia.  
**Renato Zannon:** Pô, eu não sei se vai ser possível a gente transferir ou reusar o cash de um formato para outro. Eh, e a gente pode até questionar eles, mas a minha impressão é que não, que não seria possível, por exemplo, a gente está rodando com SQ Server e de alguma forma eh replicar esse mesmo cash pro para um para um banco postings, pra gente poder fazer uma virada posterior. Eh, dito isso, acho que assim, pode ser uma opção D, independente desse ponto do cash, a gente falar eh que olha, a gente vai fazer uma primeira migração para Scary Server e depois uma segunda migração para Postigres como redução de custo.  
   
 

### 00:03:23

   
**Renato Zannon:** Acho que a principal desvantagem aí é é a gente ter que ter duas já delas, né? Eh, mas a gente pode listar como uma opção tecnicamente possível, né, que aí a gente já tá dentro de casa num lifting shift o mais parecido possível e depois fica com mais margem para fazer uma redução de custo e otimização, né, depois. Mas fala aí, Rafa.  
**Rafael Leonardo:** Eu, cara, eu concordo com com com o ponto que que você trouxe eh em relação a isso eventualmente se tornando uma estratégia intermediária e tal. Acho que só um ponto que me chamou atenção do nosso papo com a Transunion é o fato deles terem sido enfáticos em relação a brother, a gente já tentou no passado, eh, não deu bom, a gente não dá suporte a mudança de tecnologia de de persistência de dados. Eh, enfim, o o não vou lembrar o nome do jovem, mas eh ele chegou a citar uma experiência com DM, citar que o DMS existia. Mas ele também citou uma experiência passada que eles tiveram de tentativa de tradução de esquima. Eh, então, eh, acho que, enfim, ah, eu, eu, eu acho que cabe listar uma alternativa D. Eu só queria explorar um pouco mais contigo, Cléu, qual variável você tá tentando otimizar com uma alternativa, com essa alternativa.  
   
 

### 00:04:55

   
**Rafael Leonardo:** Tipo, no caso, eh, a variável seria não gerar o impacto no negócio que a Miriam comentou ontem, de eventualmente precisar reprocessar um cliente que vai receber um resultado pior numa nova consulta, num birô e aí consequentemente eh vai ficar insatisfeito com Acreditas. Eh, ou você tá tentando otimizar o custo de consultas a birô por falta de e reprocessamento de política por falta de cash. Porque daí eu acho que para que a gente consiga decidir entre a opção A, B, C e agora D, eh, a gente precisaria conseguir quantificar o quanto esse custo representa hoje.  
**Cleonice Dos Santos Cavalcante:** Eh, não, o que eu queria realmente é é reduzir esse impacto no negócio, tá? para atender o que a gente, como a gente tem hoje, a gente teria que usar o SKL Server, que tem um custo muito mais elevado, que a gente já, né, já tá mapeado aqui. E pro diretamente pro Aurora a gente perde o cash, tem esse impacto no negócio. Então, tava buscando uma alternativa para minimizar esse impacto no negócio. Seria esse o objetivo, tá? Mas eu não sei se como eh fazer a migração de uma tecnologia para outra provavelmente não funciona. Por quê?  
   
 

### 00:06:13

   
**Cleonice Dos Santos Cavalcante:** Porque eles têm uma aplicação diferente. Então ela não é uma mesma aplicação que aceita conexão em bancos diferentes. São aplicações diferentes. Então provavelmente o que tem lá dentro do banco tá muito diferente e a gente tentar migrar esses dados, levar para lá não funcionaria, né? eh, seria muito arriscada. Aí surgiu essa ideia, mas não sei nem se vale a pena a gente cogitar isso agora, se tá tão nebuloso, talvez não seja uma alternativa nesse momento, tá? Yeah.  
**Renato Zannon:** É, eu acho que poderia ser se o problema de migração do cash fosse só o volume de dados na hora da da migração. Mas acho que não é só isso. É, a gente não não tem clareza se é tecnicamente possível a gente reusar o cash numa mudança de de SC server para postes. A impressão é que não, pelo que eles falaram, ou pelo menos a gente teria que inovar aqui e fazer algo que eles não conseguiram fazer até agora. E aí, até pensando pelo aspecto de esforço, né, porque a gente tá falando de duas janelas de migração, times eh, focados nisso por um tempo maior, né, por ter fazendo duas migrações, etc.  
   
 

### 00:07:27

   
**Renato Zannon:** Eu imagino que não é uma alternativa que a gente seguiria, mesmo que fosse tecnicamente possível. M.  
**Cleonice Dos Santos Cavalcante:** Beleza. Acho que a gente pode seguir com com o que a gente já tinha mapeado aqui. Eh, não sei como é que você vai tocar aqui, Rafa, mas teve um outro ponto que eu conversei com a Mari mais cedo. Eh, trago agora. Você você quer seguir aqui, ó, eh, a parte de operação 24 por7. Tá, hoje a gente não tem, né, operação de 4x7, não tem sobre aviso, não tem plantão. E aí eu senti falta disso aqui está apontado nesse documento, tá? que a gente tá falando em trazer mais pessoas pro times, pessoas que sejam capacitadas para dar sustentação para esse ambiente Windows, mas acho que faltou a gente citar aqui que seria necessário uma operação de 4x7, já que é um sistema crítico.  
**Eduardo Costa:** Mas assim, na teoria, a gente não tem para nenhum oficialmente para nenhum sistema da acreditas. Como que funciona na eh na prática se se um banco de dados crítico falhar hoje na madrugada ou um sistema ou sei lá, o cluster do Kubernets explodiu, sei lá, alguma coisa assim.  
   
 

### 00:09:04

   
**Eduardo Costa:** Acho que isso é um problema, acreditas. Talvez vale reforçar que a gente não tem formalmente, mas hoje a gente segue um procedimento, tipo, vai ter os alertas, a gente vai acionar alguém, onde entra nenhum, etc. M.  
**Cleonice Dos Santos Cavalcante:** É, hoje a gente vive com emoção, sabe? A gente teve sorte. Exatamente. O o zap do Zon, eh, a gente teve sorte de não ter nada muito crítico, mas quando acontece algum incidente em algum banco, por exemplo, citando DBRE, que acontece hoje já, aí eu ligo pro Toca, eu ligo pra Mari, Mari, você consegue entrar, Mar? Só que nem sempre a pessoa tá ali disponível naquele momento. Ah, me dá 15 minutos, me dá 20 minutos. Quando eu tô falando do crio, a gente vai poder esperar 20 minutos até a pessoa entrar, acessar a máquina, entender qual o problema para voltar, né? Eh, e esse ponto, tava falando com com o Thiago um pouco antes dessa reunião, ele falou que eles já levaram isso pro pro Forcano, tá?  
   
 

### 00:10:04

   
**Cleonice Dos Santos Cavalcante:** falaram para ele que esse é um problema, né, que a gente não tem e aí vai ser mapeado, vai começar eh a a preparar para que a gente tenha essa operação 24x7, até por causa do cartão de crédito também, mas não só pelo cartão. Então acho que vale a pena a gente citar nesse documento aqui que essa a gente trazer o crio para dentro de casa também vai ter além de ter contratar mais pessoas também vai ter esse custo de uma operação 24 por7 ali. o custo do sobreviso é do plantão.  
**Renato Zannon:** É, eu eu acho que vale mencionar que é uma não só é uma infraestrutura Windows, como uma infraestrutura Windows crítica, eh que é uma aplicação, né, na nomenclatura que a gente tá estabelecendo, é uma aplicação TIR, que é eh precisa de um nível de observabilidade e resiliência eh, né, entre os principais da Acreditas, mas eu não sei se eu divergiria muito o documento para entrar nesse ponto de sobreaviso, etc., Porque eu acho que isso vai acabar entrando no escopo de aplicações críticas da acreditas como um todo. Eh, do tipo, não adianta nada o crio tá de pé se o crio collector tiver caído, por exemplo.  
   
 

### 00:11:20

   
**Renato Zannon:** Então eu eu não sei se tem muita diferença do criamente além do fato dele ser uma aplicação crítica.  
**Rafael Leonardo:** Se quiser reagir, pode passar na frente, Clau.  
**Cleonice Dos Santos Cavalcante:** Eh,  
**Rafael Leonardo:** Ja.  
**Cleonice Dos Santos Cavalcante:** só para, é, porque como a gente tava falando em relação fazendo um comparativo de custo entre que a gente tem hoje eh ele hospedado, né, lá na transúion e aqui com a gente, ah, aí eu acho que vale a pena a gente colocar esse ponto também, tá? Porque aqui a gente tá fazendo um comparativo de custos, mas a gente não colocou que vai ter o sobreaviso e vai ter esse custo de sobreaviso também aqui.  
**Renato Zannon:** Ah, entendi.  
**Cleonice Dos Santos Cavalcante:** Não,  
**Renato Zannon:** Você você tá mencionando aquele ponto do curso dos profissionais estimado ali, né?  
**Cleonice Dos Santos Cavalcante:** isso, isso.  
**Renato Zannon:** Não, justo, justo. Bom ponto.  
**Rafael Leonardo:** É, então, mas daí, cara, daí vocês me pegaram, hein? Porque a gente vai ter um custo adicional de sobreviso, dado que para aplicações críticas a gente não tem sobreviso. Eh, e se a gente tiver um custo adicional de sobreviso aqui, eh, na verdade a gente não vai ter um custo de sobreviso na Creditas inteira, porque isso vai fazer parte de um programa de eh sobreviso para, por exemplo, aplicações críticas.  
   
 

### 00:12:43

   
**Rafael Leonardo:** Eh, eu, enfim, acho que parte da da internalização aqui é assumir um risco relacionado à falta de um processo organizacional de sobreviso. E aí o risco da falta do monitoramento precisa est listado, mas eu não sei se faz sentido considerar um custo adicional, dado que isso não existe para nenhum outro contexto, inclusive eh, como o Zanon destacou, até mais críticos do que o crio isoladamente.  
**Eduardo Costa:** É, eu concordo que não deveria ser um pré-requisito, mas eu acho que vale reforçar o cenário atual, né, que como foi comentado, existem vários outros componentes que são tão graves quanto o crio hoje, atualmente e que se tiver uma disponibilidade hoje fora do horário, a gente ainda tem um processo maduro, né, para atendimento. Então a gente pode destacar, né, que essa é uma aplicação que vai ser classificada como crítica dentro das categorias que a gente tem. eh feito ultimamente, que hoje não tem um processo formal, etc., de de plantão, etc. E tem esse esse esse risco. E que é necessário em um em um outro fórum, um outro programa, avaliar uma a necessidade de estruturar algo eh mais formal em relação a essas etapas para ter um atendimento com mais pessoas. E aí essa seria uma aplicação legível, mas dado o cenário atual que não temos, é um risco que a gente vai assumir eh caso a gente traga para fazer a gestão da infraestrutura aqui dentro de casa.  
   
 

### 00:14:17

   
**Eduardo Costa:** M.  
**Cleonice Dos Santos Cavalcante:** Beleza, concordo. Mais importante a gente ter isso pontuado, até porque até essa semana forcando não tinha essa visibilidade de que não tínhamos essa operação 24x7. Então é bom ressaltar isso aqui para que depois caso aconteça algum problema, a gente falassim, mas vocês não pensaram nisso, vocês não não sabíamos disso aqui, né? Beleza, concordo.  
**Renato Zannon:** É, eu ia eu ia sugerir só de forma tática, talvez colocar um asterisco ali na estimativa de custo dos profissionais, falar que a gente tá assumindo o modelo de trabalho da Creditas hoje, mas possivelmente seria maior por conta do sobreviso, modelo de plantão, etc. Não acho que isso muda a decisão aqui necessariamente.  
**Jefferson Schwantes:** Boa. Só dando meus 50 centavos aqui também. Acho que eh no caso de banco é é mais um sistema que a gente, né, não tem o sobreviso. Acho que o talvez o agravante aqui é a questão da tecnologia Windows, né, para as aplicações da gente não ter hoje eh esse skill dentro de casa, inclusive para poder numa eventualidade acionar alguém, né? A gente tá falando de trazer pessoas para daí sim compor esse time, né?  
   
 

### 00:15:30

   
**Jefferson Schwantes:** Só esse ponto aí.  
**Renato Zannon:** trazer pessoas e ir já assumindo que elas ficariam de sobreviso.  
**Jefferson Schwantes:** Exato.  
**Eduardo Costa:** Eu acho que quando a gente fizer aquele trabalho lá de mapeamento dos tier 0 1 2, aí eu acho que vai ajudar bastante a gente voltar a falar sobre essa questão do sobre avviso, se faz sentido ter algo ou não, né? M.  
**Renato Zannon:** Mudo, Rafa.  
**Eduardo Costa:** A a gente já teve no passado,  
**Rafael Leonardo:** Eu adicionei  
**Eduardo Costa:** né? Mas sei lá,  
**Rafael Leonardo:** uma  
**Eduardo Costa:** foi uns dois, tr anos atrás que a gente deixou de ter.  
**Rafael Leonardo:** basicamente porque o número de acionamentos era baixíssimo. Eh, adicionei uma observação em relação ao custo listado como personal aqui e adicionei um risco eh lá dentro de riscos mapeados. Eh, que cara, a gente não tem uma resposta para isso agora. E enfim, é isso. Não é a resposta que gostaríamos de ter, mas é a resposta que nós temos.  
**Renato Zannon:** Bom, pra gente encaminhando aqui, eu ia perguntar eh se vocês acham que a gente já tem uma opção  
**Rafael Leonardo:** Eu  
**Renato Zannon:** recomendada.  
**Rafael Leonardo:** ia falar justamente sobre isso,  
**Mariana Marcela Mercier De Oliveira:** Yeah.  
**Rafael Leonardo:** eh, cara, de foundation.  
   
 

### 00:17:30

   
**Rafael Leonardo:** Eu basicamente transcrevi a conversa que eu tive com Jeff em algum canal, eh, pra gente pensando em, eh, complexidade de janela de migração, facilidade de rollback e força operacional no longo prazo, faz muito mais sentido seguir com opção C.  
**Jefferson Schwantes:** custo de infraestrutura, né?  
**Rafael Leonardo:** Exatto.  
**Jefferson Schwantes:** Também, né? Uhum.  
**Mariana Marcela Mercier De Oliveira:** É, em relação a banco de dados, sem problema a gente seguir com a opção C, desde que a gente tenha conseguido medir ali o número de, né, o tamanho do prejuízo e não ter o cash. A gente ainda não tem esse valor e eu não sei dizer se seria tão mais vantajoso em termos de custo. Eh, a gente sabe que a diferença é muito grande, mas eu também não sei qual que é o tamanho do prejuízo. Então assim, a gente tá um pouco suspenso assim sobre essa decisão.  
**Rafael Leonardo:** Eh, eu puxei o Felipe, tá? Eu tô tentando conseguir o quanto a gente a Miriam tava a Miriam tá consultando isso paralelamente e com business, mas eu puxei o Felipe de compras para tentar chegar no coeficiente do quanto a gente tem gasto eh atualmente, tenta entrar no detalhe do quanto, qual que é a nossa volumetria, os custos associados. Eh, acho assim, com certeza custo é uma variável mega importante aqui.  
   
 

### 00:18:57

   
**Rafael Leonardo:** Eu só, enfim, acho que eu e o Jeff talvez tenha sido tenhamos sido envieszado pelo comentário do Zanon acerca de, cara, R 15 milhão e deais no ano não é o que a gente eh gasta com crio atualmente. Então, a economia parece se pagar, mas mas perfeito seu ponto. Acho que se se a gente for gastar mais aqui, eh, talvez a gente reavalie a recomendação também.  
**Jefferson Schwantes:** Eh, e só acho que é um complemento aqui também. a gente também realmente não sabe qual que é esse impacto do custo do cash, mas eu acho que assim eh pelo menos na minha avaliação, o o principal peso ou o maior peso aqui é a a criticidade da janela de migração. A gente sabe que se a gente tiver qualquer problema e a gente não conseguir cumprir uma janela de imigração e porventura ficar um dia fora, qualquer economia que a gente fizer nesse sentido, ela vai totalmente por água abaixo, né? Então a gente assim tá tá colocando talvez um maior peso para reduzir risco da janela de imigração, tá? M.  
**Renato Zannon:** Pô, é, eu acho que só complementando aqui, acho que tem essa variável importante do custo de curto prazo pra gente avaliar. Eh, mas de todo jeito, eh, ele vai se pagar, a gente só não sabe em quanto tempo, certo?  
   
 

### 00:20:20

   
**Renato Zannon:** eh, a gente não sabe se é em um mês, se é em um ano. E aí ajuda nessa variável, mas a gente sabe que no fim vai sair mais barato. Eh, eu só ia eh talvez pedir para Mariana, para para Cléo, para colocar aqui uma recomendação do ponto de vista técnico, especificamente. A gente deixa um asterisco com relação ao custo, porque tem essa incerteza, mas do ponto de vista de DBRE, que que parece mais interessante aqui? Postgres ou enfim ou ou uma transúnion? Enfim, acho que é legal ter essa ter essa visão também.  
**Cleonice Dos Santos Cavalcante:** Pra gente o mais a opção C, aí você pode até falar, Mari que a gente nem discutiu assim, que você achava, mas seria realmente o mais simples. Por quê? Porque a gente não vai trazer dado nenhum, a gente só vai configurar o ambiente e aí a gente pode fazer tudo isso, né? Tem que fazer tudo isso antecipadamente, testar, ver se tá conectando tudo certinho conforme o esperado. Se for Cerver, a gente precisa fazer todo esse trabalho para testar, trazer, ver se funcionou, restaurar backup, medir o tempo para depois fazer tudo isso valendo.  
   
 

### 00:21:33

   
**Cleonice Dos Santos Cavalcante:** E aí, pelo tamanho que tem lá hoje, se a gente comparar com da Minuto, D minututo é bem menor e demora 7, 7 horas, Mari,  
**Mariana Marcela Mercier De Oliveira:** É o backup da minuto hoje pra gente fazer todo o processo de backup. Eh, e é acho que metade, né? A gente tá falando de 4 teras na transúnion. A gente tá falando de 2 teras na minuto, leva de meia-noite a 7:45 da manhã para fazer o backup. Então você imagina como seria, é um ambiente SQL Server também e tal. Então assim, eh tem a diferença de que não é um RDS, né? Mas de qualquer forma, eh, enfim, são muitas horas ali pra gente considerar um restor. A gente acha realmente essa questão de trazer o backup, né, ou tudo ou nada. Traz o backup, depois faz o DIF e aí acabou. Não tem como, né, fazer uma coisa de forma mais gradual. Ela é um pouco arriscada, né? Assim, pode ser que não dê certo e a gente tem que fazer um roback depois de muitas horas de trabalho.  
   
 

### 00:22:32

   
**Mariana Marcela Mercier De Oliveira:** E aí, eh, realmente não, não, a gente assim, no meu entendimento, de tudo que a gente discutiu com a nossa primeira reunião com a transúnion e tal, seguir com o Aurora Post Gris me parece uma opção adequada, sim. Não só pela questão eh financeira ali da diferença do comparativo entre o RDS Server com Aurora PS, mas também por uma questão de trazer isso para dentro da AWS, ter ali as questões do Aurora em termos de performance, né? A gente tem alguns ganhos em relação à performance. Eh, só que eu tenho essas ressalvas que é a gente não sabe o custo inicial ali que a gente vai perder em prejuízo em relação ao CASH. E a gente também não sabe ao longo prazo quanto que a Transúnion cobraria para manter os nossos backups pelos próximos 5 anos e para manter o nosso histórico para que a gente possa consultar isso nos próximos 5 anos, caso haja caso haja algum requisito legal aí no meio do caminho. Tirando isso, eu acho que eh se a gente souber pelo menos um pouco de, né, saber ali uma base desses custos de quaria envolver isso no cálculo e realmente o Aurora tiver um um continuar com esse com essa vantagem financeira muito maior, bem expressiva, eu acho que sem problemas a gente seguir com essa tecnologia.  
   
 

### 00:23:47

   
**Mariana Marcela Mercier De Oliveira:** Eu gostaria de, antes de bater o martelo, acho que não vai dar, antes de bater o martelo, conversar com a C6, que já mudou e entender se eles o que que eles sentiram em, né, utilizar o Aurora PG como infra do crivo. Mas se não der, a gente vai recomendar com essas ressalvas de que a gente precisa ter esses números para bater um martelo.  
**Renato Zannon:** Acho que vai comentar que também aqui não é uma decisão do caminho, só uma recomendação dada a informação que a gente tem agora, né? Caso a gente descubra mais como a gente marca com C6 conversando com a transúnia, com testes, etc. A gente pode ainda mudar de caminho.  
**Rafael Leonardo:** Boa. Eh, você registra depois aqui, por favor, Mari. Ah,  
**Mariana Marcela Mercier De Oliveira:** Sim, vou colocar.  
**Rafael Leonardo:** fechou. Eh, pô, Edu e Rodrigo, Miriam.  
**Miriam Komatsu:** Eu eu tô com uma dúvida assim, dentro dos parâmetros que a gente conversou ontem, né, de 6 meses de relatórios e não levando cash. Qual que é uma ordem de grandeza aqui de migração de downtime? Minutos,  
**Rafael Leonardo:** Eh,  
**Miriam Komatsu:** horas.  
**Rafael Leonardo:** a gente precisa experimentar isso em ambiente não produtivo ainda, mas assim, basicamente na opção C, a gente tá falando de uma escala de grandeza de dezenas de minutos, eh, porque a gente teria um ambiente pré-preparado ecional até a janela de imigração.  
   
 

### 00:25:20

   
**Rafael Leonardo:** Na janela de imigração, a gente vira as nossas aplicações para passarem a consulta ao nosso ambiente interno, não. Então, é basicamente o tempo dessa propagação,  
**Miriam Komatsu:** Ah.  
**Rafael Leonardo:** seria a janela de migração, e começa e e começa a acompanhar se se as aplicações continuam conseguindo eh enfim, dar sequência no trabalho internamente. Se elas não conseguirem, eh, a gente faz exatamente o mesmo processo que fazer o rollback. Então, a gente vira do nosso ambiente interno pro ambiente da transúion e é o tempo que a gente vai levar para eh atualizar as aplicações internamentes. Então, a gente tá falando de uma escala de grandeza de dezena de minutos. aqui na janela de imigração da opção B, onde a gente reaproveita a cash, eh, é o que a Mari comentou, a gente vai precisar medir quanto tempo a gente vai levar eh a partir do momento, falando de downtime, eh, começa a janela de imigração, eh, começo o processo final, a etapa final de imigração agora. Então, eu paro as minhas consultas nesse momento, eu paro basicamente as aplicações que interagem com a Crivo, faço um backup do que eu tenho dentro da CRIOV. transfira esse backup para acreditas e aí o tempo de transferência vai depender do tamanho do backup. Restaura esse backup no ambiente da crializa as minhas aplicações olhando pro novo ambiente.  
   
 

### 00:26:37

   
**Rafael Leonardo:** E se eu tiver algum tipo de problema, daí o processo de de revert é exatamente o mesmo, né? Porque eu não tive dado novo sendo salvo na base da Creditas, né? Ou se tiver, a gente vai ter que decidir se a gente descarta eh o que a gente gravou de um lado para não ter que transferir e restaurar na transúion. Mas daí a gente tá falando de uma ordem de grandeza, possivelmente de algumas horas, eh, ou algo próximo disso.  
**Miriam Komatsu:** Tá, o Gustavo acaba de me dizer aqui que ele tá ainda no levantamento do do da economia com cash, que ele provavelmente ele não consegue, certamente ele não consegue hoje, que ele mandaria numa boa hipótese na quarta. Eh, aqui, Miriam, só eu não acho que a economia seja tão grande. Seria muito pior a gente ficar muitas horas parados sem originação, sem entrada de leads por conta disso. Então, entre um e outro, eu ainda eu ainda tendo, né? Pode ser que esse relatório dele venha com uma surpresa.  
**Eduardo Costa:** Tava vendo que, por exemplo, na opção B ali, a gente teria uma estratégia de fazer o um backup, restaurar um backup full, né, alguns dias antes, deixar o ambiente funcionando para quando a gente de fato se fosse fazer o rollout no dia, né, a gente fazer só o incremental e aí seguir com a virada de chave.  
   
 

### 00:28:05

   
**Eduardo Costa:** Eh, nessa estratégia de a gente fazer o backup de alguns dias antes, de já fazer a configuração, eh, a gente poderia aproveitar para testar o ambiente de forma geral e isso já tá sendo esperado. Por exemplo, a gente pode separar a execução de todas as políticas que são executadas para rodar algumas algumas solicitações alguns dias antes nesse ambiente que não vai estar produtivo. Então a gente consegue reprocessar análises com os mesmos parâmetros de produção, tudo certinho, só para ter a certeza que, tipo, o ambiente está funcionando, os acessos não tem problema para tentar minimizar os erros no dia da virada mesmo. Vocês já estavam considerando fazer isso e e seria viável de fazer?  
**Rafael Leonardo:** Desculpa passar na frente de todo mundo. Eh, eu só ia comentar que isso é viável tanto nas opções B quanto nas opçã quanto na opção C. No caso da opção B, a gente tá considerando que a gente só vai ter um backup full um pouco antes da janela de migração. Então, a gente traz o backup full para dentro de casa, restaura, tem um ambiente relativamente parecido que a gente consegue rodar alguns reprocessamentos nele para poder comparar resultado. eventualmente eh, para que a gente consiga se preparar antes da janela de imigração e ser mais assertivo em relação a a ter mais tempo, na verdade, para fazer correção de falhas, a gente pode pedir exatamente o mesmo backup que a gente pediria na opção C para Transunion, que é definição de políticas, birô e eh acessos à plataforma, porque a gente vai precisar de algum nível de exporte de dados na opção C, eh para que a gente consiga já ir processando isso, inclusive em ambiente eh e eh no ambiente de staging eventualmente.  
   
 

### 00:29:51

   
**Rafael Leonardo:** Ah, então, cara, eu diria que isso a gente vai precisar se aprofundar ainda no método de execução, mas isso me parece plausível, né? Me parece plausível assumir essa possibilidade tanto na opção B quanto na opção C.  
**Renato Zannon:** Deixa eu só reagir rapidinho. Eh, eu concordo a princípio, mas acho que tem alguns asteriscos aí se a gente vai fazer um backup físico ou uma restauração lógica do banco de dados. Aí pode ser que a gente tenha que provisionar um banco de testes a partir do backup full inicial e depois fazer um que que a gente usa para testes que a gente joga fora e depois provisiona um novo que vai ser o que a gente vai trazer o incremental só para os bancos não divergirem, né? Mas eu eu concordo.  
**Jefferson Schwantes:** Com certeza. Uma vez que tu restaurou o backup full e tu abrir ele paraa escrita,  
**Renato Zannon:** Угуm.  
**Jefferson Schwantes:** depois tu já não aplica mais um backup diferencial, né? Tem que ser um restó para jogar fora depois mesmo.  
**Eduardo Costa:** Eh, e o Rafa comentou sobre ambiente de homologação staging. Hoje a gente tem uma máquina, né, que é de homologação, mas ela é muito pouco utilizada e as políticas eh as configurações, elas não tão eh configuradas e replicadas em homologação, sabe?  
   
 

### 00:31:09

   
**Eduardo Costa:** Eu diria que nem 5% das regras de políticas que isso contempla acesso a fornecedores externos está no ambiente de homologação. Ele é muito pouco usado e quando é usado é muito moque e muita coisa mais simples. Então, eh, pra gente fazer esse teste, o ideal era ter o a cópia do que seria o ambiente de produção de fato, e a gente executar essas análises, mesmo que a gente pague novamente pelas consultas, né? porque a gente vai em fornecedores externos, mas com certeza isso vai trazer uma tranquilidade muito maior assim pra gente não chegar no dia e pegar alguns problemas mais simples, como ah tem um tem um fornecedor externo que a gente não tá conseguindo chegar lá para um erro de permissionamento, alguma coisa assim. Então acho que isso é é necessário assim. Então aí aqui do lado do time de engenharia, a gente teria que preparar, né? Eh, várias, o ideal era conseguir levantar o máximo de políticas diferentes que foram executadas no último período, retirar uma amostra disso e deixar isso pronto para conseguir rodar um teste nesse ambiente novo antes de a gente tentar fazer a virada de fato. Так.  
**Rafael Leonardo:** É, até, desculpa, foi mal, Rodrigo, mas só reagindo a esse ponto, tinha um risco mapeado aqui de, não exatamente por esse motivo, mas que acaba tocando eh nesse problema também, que é uma eventual incompatibilidade de setup.  
   
 

### 00:32:31

   
**Rafael Leonardo:** Então, cara, os drivers que a gente usa podem depender de parâmetros ou eh eh pacotes que estão no CO, que vão estar diferente entre o setup da Crevo e o da Transone e o setup da Creitas. Então, eh, putz, para conseguir mitigar esse risco e não ter que dar um rollback pós janelas de migração por conta de, eh, falha em drivers, a gente vai precisar testar tudo antes. Acho que talvez o grande ponto é, a gente tava prevendo fazer isso em staging eh inicialmente, mas tá tudo bem, não vai dar para fazer em staging. A gente vai ter que eh ter um working group para fazer isso em produção.  
**Renato Zannon:** Yeah. Rodri.  
**Rodrigo Silva De Carvalho:** Eh,  
**Rafael Leonardo:** Ok.  
**Rodrigo Silva De Carvalho:** eu não sei se vocês já tinham pacificado esse assunto, porque eu não consegui entrar na última, mas aqui quando a gente tá falando dessa opção C, mesmo com plataforma, a gente vai conseguir migrar gradualmente as políticas ou vai ser um shot consumindo transúel e virou, passa a consumir creditas. É isso.  
**Rafael Leonardo:** Eh, one shot políticas, usuários e birôs. Eh, acho que o grande ponto, eu, pô, excelente ponto, eu acho que isso não tava registrado, mas no caso da opção C, eh, a gente tá falando de gerar um bap antes, eh, para poder preparar o ambiente.  
   
 

### 00:34:05

   
**Rafael Leonardo:** A gente vai ter que explorar isso com acreditas, com a transunion. Eh, porque assim, num primeiro momento, a gente tava falando de ter um freezing de alteração em política para que a Transunion possa exportar isso pra gente, a gente possa restaurar isso aqui e se preparar paraa janela de migração. É, mas e eventualmente para não ter esse impacto no negócio e não precisar ter um freezing de alteração política, eh a gente, enfim, vale tentar explorar com a transúnia o quão isso é exportável momentos antes ou no dia da migração para que a gente consiga reduzir essa janela, mas basicamente é bap esporte das políticas, usuários e birôs de um lado e importe do outro.  
**Rodrigo Silva De Carvalho:** Uhum. E eu não sei se isso já foi dito aqui, mas há um downtime eh possível assim aceitável pela operação ou não?  
**Renato Zannon:** Eh, a gente tava falando  
**Rodrigo Silva De Carvalho:** do tipo, a gente pode ficar aqui, sei lá, num domingo, 5 horas fora ou isso é  
**Miriam Komatsu:** faz parte da do roll de questões que eu tô buscando com business, né? O ideal é que não hajam horas. Uma hora sem crio é uma hora sem entrada de lead.  
**Rodrigo Silva De Carvalho:** Uhum.  
**Miriam Komatsu:** Isso é dinheiro. Se a gente eh se tivermos que ponderar entre cash e tempo fora do ar, a gente vai abrir mão de cash, imagino eu.  
   
 

### 00:35:31

   
**Miriam Komatsu:** Mas a gente tá esperando os números exatos. M.  
**Rodrigo Silva De Carvalho:** Entendi.  
**Eduardo Costa:** É, e tem produtos que seriam mais afetados do que outros, porque a gente não vai perder essas mensagens, né? tudo que não for processado vai ficar parado nas filas de processamento. Só que dependendo da característica do produto, né, se o resultado não for feito numa mesma hora, o cliente basicamente não fecha o negócio. Já tem outros fluxos que já t um lead time maior, então não seria um problema processar essa política algumas horas depois, mas, por exemplo, o produto de consignado, que a gente fala muito, é um caso que seria bastante afetado, né? porque a pessoa não teria o resultado na hora e ela desistiria do do fluxo, mas ainda assim a gente consegue reprocessar depois para gerar em base de CRM, entrar em contato com eles. Então eh acho que sempre vai ter essa ideia de o menor down time possível, mas a princípio, pelo que eu entendi, a gente ia trabalhar na janela da madrugada, né, para que não estendesse, sei lá, no começo do dia, no cenário pior possível. Ok.  
**Rodrigo Silva De Carvalho:** Beleza.  
**Rafael Leonardo:** Eh, boa. Fechados ou não. Valeu. Mas acho que do ponto de vista de de eh operacionalização dessa mudança, se Rodrigo e Eduardo, vocês têm uma eh recomendação, acho que talvez com foco em, principalmente janela de downtime sobre eh qual dos modelos de migração a gente recomenda?  
   
 

### 00:37:17

   
**Rafael Leonardo:** ou se vocês recomendam que a gente continue na transúion, Ok.  
**Eduardo Costa:** É, eu eu tendo a gostar mais da opção C, devido aos benefícios que a gente vai ter em termos das tecnologias envolvidas, né? Só tem, a gente só precisa fazer o levantamento ainda dos dados de cash, etc. Mas parece que seria o melhor caminho.  
**Rafael Leonardo:** Boa. É, cara, a gente tem um um consenso, então, talvez envieszado e, enfim, eu como facilitador peço desculpas, não consegui remover vieses aqui, mas vida que segue. Eh, a gente para conseguir fechar o documento e compartilhar com Forcano, acho que de largada vale sinalizar que a gente não vai conseguir ter todas as informações, então a gente ainda não tem um direcionamento de qual opção nós vamos seguir. Eh, mas a gente tem uma eh opção em mente no momento que tá que depende de eh números para que a gente consiga ter uma definição. Então, acho que minimamente eh no próximo BPM a gente já consegue falar que a gente tá comparando, duas alternativas de internalização, porque a gente entende que não faz sentido eh seguir com a transunion, dado eh dados problemas que a gente teve até o momento. Eh, acho que talvez o o único ponto que ainda tá completamente em aberto e, enfim, acho que e em algum nível a gente precisa dar uma pincelada, eh, porque isso com certeza vai ser uma pergunta.  
   
 

### 00:39:05

   
**Rafael Leonardo:** Eh, como é que a gente vislumbra o cronograma de alterações aqui? Eh, quanto tempo a gente tá falando que vai ser necessário para fazer essa essa internalização? Eh, acho que confesso, esse é o item que tá mais eh em aberto, que eu tô tendo mais dificuldade para poder para poder ah começar a me aprofundar, porque a gente aqui também depende de informações da Transúnion, né? Então, enfim, quanto eh qu em quanto tempo eles conseguiriam engajar pessoas? Acho que internamente a gente também tem esse desafio. Eh, e quanto tempo para cada uma das etapas a gente eventualmente levaria? acho que minimamente uma noção de uma expectativa de eh em quanto tempo a gente conseguiria eh internalizar o o crivo. Se a gente tá falando de uma ordem de grandeza de dias, de semanas ou de trimestres, é importante ter em mente.  
**Rodrigo Silva De Carvalho:** Só uma última dúvida aqui, a gente acabou passando e e eu não perguntei. Eh, dentro desse trabalho aqui, a gente estimou o aumento de volumetria já a médio e longo prazo, que isso naturalmente vai envolver no custo ano, semestre, enfim, que a gente tinha um custo X com a transúnion, pelo que eu entendi. Se eu tiver errado aí, fique à vontade para mim corrigir.  
   
 

### 00:40:30

   
**Rodrigo Silva De Carvalho:** Mas aí a gente passa a ter esse custo aqui dentro de casa e precisaria trabalhar nessa nessa provisão, né, com base no aumento da volumetria. Isso também fez parte do estudo ou isso vai ficar para uma fase dois?  
**Rafael Leonardo:** Cara, eh, TDR não fez parte do estudo. Eh, resposta longa, eu não entendi que aumento de volumetria. Você tá falando da defasagem do contrato da Transunion em relação à infraestrutura que a gente tem lá com eles e que vai ser reajustada, porque a gente tá chegando em fase de renovação contratual, eh, ou do aumento do uso da ferramenta mesmo.  
**Rodrigo Silva De Carvalho:** é aumento de uso da ferramenta. E aí eu entendi que com a Transun a gente tem um um contrato ali de hospedagem, digamos assim, e esse valor ele não tem variações, eles são responsáveis por escalar até atender o SLO ali, digamos assim. Quando a gente traz isso para dentro de casa, essa responsabilidade fica a carga da acreditas e isso, o autonom ali naturalmente tem um tem um custo. Aumentei o uso da ferramenta, vou precisar escalar a infraestrutura, isso vai aumentar o custo. faria parte do estudo para fazer para ser uma variável de de  
**Rafael Leonardo:** Eh,  
**Rodrigo Silva De Carvalho:** tomada de decisão aqui para trazer ou não.  
   
 

### 00:41:51

   
**Rafael Leonardo:** cara, eu entendo que a gente não consegue avaliar isso porque a gente simplesmente não tem observabilidade nas instâncias atualmente para conseguir correlacionar isso com uma projeção de aumento de cargo, assim, a não ser que a gente considere eh o que a gente tem com a Transunion nesse momento como eh relação um para um, né? Então, para atender o nosso volume atual, a gente precisa de n instâncias. Logo, para crescer esse volume,  
**Rodrigo Silva De Carvalho:** Угуm.  
**Rafael Leonardo:** eu cresço de forma linear o número de instâncias, para conseguir ter uma aproximação grosseira eh do quanto isso representaria. Mas acho que tem só um ponto que é a Transunion, ela tem um lag de repassar custo de infraestrutura pra gente, mas eles já sinalizaram que na próxima renovação a gente vai precisar rever a quantidade de instâncias e consequentemente o nosso custo no vai continuar sendo fixo, mas não nos patamares atuais. Eh, então se você tiver esse volume, a gente pode tentar fazer esse exercício, Rodrigo, ou se você conseguir, a gente pode tentar fazer essa projeção e estender a projeção de curso, não pro curso anual, mas para um período de 3 anos. Eh, mas isso vai ser uma aproximação bem aproximada. Eh, e não levando em consideração, eh, e talvez, talvez não, né?  
   
 

### 00:43:14

   
**Rafael Leonardo:** com certeza não vai ser fidigna, porque a gente não vai tá levando em consideração o custo, o aumento de custo na transúion, caso a gente aumente nossa demanda por máquina lá.  
**Rodrigo Silva De Carvalho:** Eh, acho que esse assunto ele inclusive ele tá ganhando maturidade agora, viu, Rafael? Porque primeiro que a Transúnion não consegue chegar num consenso ali de TPS pra gente, mesmo a gente passando a volumetrizes não conseguem calcular isso. Há uma complexidade de política, entre outras coisas. E o comitê paraa avaliação dessa volumetria com base em campanha, entre outras coisas, parcerias aqui dentro da Creditas, tá embrionário ainda, tá começando agora. Então, eu só achei importante comentar com todos se eventualmente isso ia fazer parte ou não do estudo, mas eu não eu não sei dizer se a gente tem todas as informações para conseguir gerar essa essa estimativa, sabe? E aí, Eduardo, enfim, quiser ajudar aqui, complementar, por vontade.  
**Eduardo Costa:** É, tem essa dificuldade mesmo que não é uma ciência exata, né? Você a gente falar que eu vou aumentar o número de solicitações pro crio. Isso vai demandar uma máquina mais ou duas, porque as políticas são muito diferentes. Hoje elas podem evoluir com tempo, ela pode ser mais ou menos pesada, né?  
   
 

### 00:44:33

   
**Eduardo Costa:** O aumento de volumetria pode ser de um produto ou de outro. Então é bem complicado. E tem esse ponto aí que o eh que o Rodrigo trouxe, que é a gente pediu já para transú um número aproximado, mas isso já tem algumas semanas e eles estão trabalhando nisso, no sentido que eles iriam trazer um número, ah, dado o ambiente atual de cinco máquinas, a gente consegue suportar X requisições por dia. E aí, se a gente tivesse esse número, a gente conseguiria espelhar para uma projeção interna, né? Conforme a gente aumenta, talvez a gente vai ter que disponibilizar máquinas adicionais, mas hoje a gente não tem essa visão, né? Então, eh, acho que pelo menos isso pode tá colocado como observação, né, que hoje a gente tá replicando o número de distâncias e as configurações, assim como tá na Transúnion, mas que conforme o aumento de de demanda e uso da plataforma, a gente vai precisar rever isso e talvez adicionar instâncias adicionais que podem gerar um custo.  
**Jefferson Schwantes:** É, eu só ia te complementar, né, que acho que até pelo pelo tempo que foi dado aqui para fazer um um primeiro estudo, né, ainda nessa semana aqui, a gente acabou eh dedicando muito mais tempo para olhar pro cenário eh para tentar resolver a maior dor, que na verdade hoje é a Transunion como nosso fornecedor.  
   
 

### 00:46:03

   
**Jefferson Schwantes:** E por mais que a gente pague um custo, vamos considerar baixo aí os 50.000 por mês, eles simplesmente não nos atendem e qualquer necessidade de escalabilidade a gente fica totalmente de mãos amarradas e eles mesmo também ficam porque dependem de uma infraestrutura nos Estados Unidos em que depende de abertura de ticket e demorar talvez até um mês para poder subir um novo ambiente, né? Então, acho que o maior peso aqui não é nem a questão financeira que a gente levou em conta e acho que nessa avaliação entre eh colocar no nosso ambiente versus manter na transúion, né? Porque o maior peso é a própria sustentação que eles estão deixando muito a desejar, né?  
**Eduardo Costa:** Ah, e hoje a gente tem esse contrato que é um valor fixo, ele não é variável por instâncias, mas eh dado todos esses problemas e aumento de recurso, não sei se isso pode mudar, né? Eh, acho que é março ou abril que a gente vai ter a janela de renovação, então pode ser também que esse valor aumente, as condições que eles tragam paraa gente, mas enfim, acho que a gente tem que trabalhar com o que tem hoje, que são essas condições. Mas eu concordo. Acho que dado um trabalho inicial que a gente fez ao longo da semana, né, ainda não conseguindo levantar alguns números, eh, acho que acho que a gente tem bastante formação nesse material.  
   
 

### 00:47:36

   
**Eduardo Costa:** Talvez só deixar claro esses pontos, né, que algumas formações a gente ainda não conseguiu levantar, etc. Mas acho que como o primeiro trabalho tá muito bom assim, talvez só revisar ao longo do dia pra gente fechar uma uma versão do fim da tarde.  
**Rafael Leonardo:** Pô, eu eu tava quieto porque eu consegui uma no última hora, a galera de compras compartilhou comigo o os gastos dos últimos meses. Isso ainda não tá aberto por por eh por atributo cobrado? Eh, enfim, não tem um detalhamento, algo que tenha acompanhado a nota, mas na média a gente tem gasto eh R$ 540.000 por mês com a transunion, já considerando cash. Então, enfim, eh por mês  
**Eduardo Costa:** Em qual período?  
**Rafael Leonardo:** de ah janeiro a dezembro de 2025.  
**Eduardo Costa:** Pera aí. É o valor anual ou mensal  
**Rafael Leonardo:** Ah,  
**Eduardo Costa:** isso?  
**Rafael Leonardo:** essa média mensal, a média dos últimos 3 meses de 2025 foi de 640.000. foi um pouquinho  
**Eduardo Costa:** É por isso que eles não gostam de fazer a gestão de infra,  
**Rafael Leonardo:** maior.  
**Eduardo Costa:** né? Para eles é é um valor muito pequeno e muita dor de cabeça, né?  
**Rafael Leonardo:** Exatamente. Eh, novembro e dezembro inclusive tiveram praticamente o mesmo valor.  
   
 

### 00:49:28

   
**Rafael Leonardo:** Eh, e aí teve um salto de outubro para novembro. Então, eh, talvez vale a concentrar na média dos dois últimos meses do ano, que foi de 670.000. Não sei como é que esse custo fica quando a gente tira o elemento cash da jogada, Isso.  
**Eduardo Costa:** É porque a gente tem uso da uso da plataforma mesmo. Então para um para o mesmo cliente que aí eles consegue fazer uma amarração lá por um CPF, eh tem uma cobrança diária. Então se esse cliente executou uma política no crio uma ou 10 vezes, vai ter um custo fixo por dia. E aí, fora isso, vai ter eh as consultas variáveis tem que a gente faz dentro das políticas, né? E aí, e aí é onde entrar a questão do cash para pra gente reduzir,  
**Rafael Leonardo:** M.  
**Eduardo Costa:** mas eu não tenho assim noção de ordem de grandeza entre esses valores, sabe o quanto é cash, quanto é o custo diário unitário.  
**Rafael Leonardo:** Eu acho que eu consegui acesso a uma nota fiscal. Eh, é, eu consegui acesso a uma nota fiscal, mas ela não detalha o que que é o quê. Então, enfim, eu não consigo chegar nesse grau de informação. Ah, tava vendo se eu conseguia adicionar algum eh adicionar não, se eu conseguia adiantar alguma coisa, mas acho que não vai ser o caso.  
   
 

### 00:51:21

   
**Eduardo Costa:** Valor bem alto, né?  
**Rafael Leonardo:** São ah, eu tenho, é que não tem referência aqui, na verdade tem. Eh, vamos lá. Eu tenho uma nota de eh, cara, vou ter que compartilhar isso aqui para dezembro.  
**Eduardo Costa:** Угуm.  
**Rafael Leonardo:** Eh, esse serviço, o hosting e o valor me dá a entender que é o serviço que a gente quer tirar deles, que é hospedagem puramente. Não tem mais nenhuma informação aqui. Daí a gente tem esse outro aqui, tem uma quantidade, 1.700 alguma coisa. Eh, R$ 500.000, R$ 550.000. E tem esse outro valor aqui que é o locup aí de status online de R$ 67.000. Não sei qual que é a diferença entre o Lucap e o e o Crivo. Se eu tivesse que chutar pelo que você comentou, Edo. Eh, mas aí acho que vale a gente esperar a confirmação de alguém que saiba do que tá falando e não um chute de alguém que tá lendo a descrição de uma nota fiscal. Eh, eu diria que 551 que a gente paga para crio pelo uso do produto e trulocap é o que a gente paga por uso das fontes externas. Não me surpreenderia se eu tivesse enganado, mas enfim, pela quantidade cobrada, eh, parece razoável assumir isso.  
   
 

### 00:53:04

   
**Eduardo Costa:** É, eu não sei, porque o grande diferencial do sistema deles pra gente é justamente o fato de eles  
**Rafael Leonardo:** Что?  
**Eduardo Costa:** terem já implementado integração com vários fornecedores externos, né? Então, quando precise de algum birô, algum fornecedor externo, ao invés de eu fazer o desenvolvimento aqui interno dentro de casa e manter isso funcionando, eles disponibilizam isso. Eh, e aí acho que é onde eles ganham bastante dinheiro em relação a isso também. Só que eu não sei o quanto a gente faz uso disso e o quanto a gente de fato faz cash desses dados. Às vezes faz menos cash devido a precisar de um dado atualizado. Eu confesso que eu fico na dúvida entre as proporções também do 56 de  
**Rafael Leonardo:** É assim, é assim,  
**Eduardo Costa:** 60.  
**Rafael Leonardo:** a gente a gente sabe quanto a gente gasta com crivo por mês nesse momento. A gente tem isso de forma até precisa porque veio de quem paga, mas acho que o o desdobramento disso em o que que se refere aqui, eh, a gente vai ter que esperar a o input que a Miriam ficou de trazer mesmo, porque eh putz, tem a ordem de a margem de de erro aqui é de 10 vezes em cima do valor, né? A gente pode assumir que é 550.000 ou que é 55. Então, eh, pô, perfeito. Ah, acho que a única coisa que falta, então, é só deixar claro no documento que a gente não tem resposta para alguns para alguns riscos e a gente não tem uma decisão porque ela pode mudar com base nos custos que estão associados, apesar da gente ter uma recomendação eh com as informações que a gente tem no momento. Eh, e acho que, enfim, eu posso me comprometer aqui a ao longo do restante da tarde, eu tentar descrever um pouco melhor como é que seriam as etapas de migração. E aí eu peço para vocês revisarem no canal, pelo menos em alto nível.  
**Mariana Marcela Mercier De Oliveira:** Beleza.  
   
 

### A transcrição foi encerrada após 00:55:36

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr