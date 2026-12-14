# ð Observações  

 mai. 5, 2026

## Refining Tecnico - Tarefador backoffice

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com) [~~Tulio Coelho Lemos Freitas~~](mailto:tulio.freitas@creditas.com)

Anexos [Refining Tecnico - Tarefador backoffice](https://calendar.google.com/calendar/event?eid=Mm5tMHIza2VjMzY2bGY3NzJkcnBxM2UzZzIga2F1YW4udGFrZWRhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?usp=drive_web&tab=t.swuae8t4b6bg) [Gravação](https://drive.google.com/file/d/1cjn0gv0MrvS4tAkGBXG9eW4mZXdJEr2y/view?usp=drive_web) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1Txnoh9yjRykHR9MGhgq7wpM1J9ufUxAA5fxqyex_TC4/edit?usp=meet_tnfm_email) 

  
  

### Resumo

O alinhamento técnico definiu fluxos de backoffice, regras de interface e padrões de arquitetura para tarefas.  
  
**Fluxos e Decisões de UI**  
Tarefas na zona cinzenta criam análises pendentes que exigem aprovação ou rejeição explícita via botões específicos. O design deve implementar ações claras para evitar ambiguidades no orquestrador.  
  
**Arquitetura e Endpoints GraphQL**  
Novos endpoints serão convertidos para GraphQL com mutations. A estrutura do projeto será modularizada em um módulo de revisão de decisão para separar componentes compartilhados de tipos de tarefas.  
  
**Regras de Acesso e Exibição**  
O acesso a tarefas é restrito ao responsável, permitindo apenas leitura para outros usuários. Filtros de responsáveis utilizarão e-mail e processamento no frontend para exibir nomes corretamente.

  
  

### Próximas etapas

  - \[Aurelio Saraiva\] Ajustar Layout: Solicitar Érica ajuste layout incluir botões Aprovar/Rejeitar tarefa completa.
  - \[Aurelio Saraiva\] Criar GraphQL: Converter especificações endpoints existentes formato GraphQL com mutações corretas.
  - \[Aurelio Saraiva\] Ajustar Filtro: Falar Érica mudança filtro responsável para campo texto recebe e-mail.
  - \[O grupo\] Converter E-mail: Implementar lógica frontend transformar e-mails padronizados em nomes. Aplicar primeira letra maiúscula e split.
  - \[Aurelio Saraiva\] Adicionar Produto: Trazer informações produto (product) backend aplicação.
  - \[O grupo\] Componentizar UI: Levar estruturas repetidas (títulos, abas, load, formatação) para componentes compartilhados (share).
  - \[O grupo\] Instruir IA: Configurar instruções para IA seguir padrões projeto. Forçar utilização máxima pasta componentes compartilhados.

  
  

### Detalhes

  - **Fluxo de Tarefas Automatizadas e Derivadas**: Aurelio Saraiva explicou que algumas tarefas são ações automatizadas em segundo plano (background) que executam uma política de risco, como validar documentos, vistorias ou biometrias. A política de risco na Crivo retorna três resultados: aprovado, rejeitado, ou "Gray Zone" (zona cinzenta) ([00:00:00](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.y5nv5tt5qkac)). Tarefas que caem na "Gray Zone" criam uma nova tarefa de \*backoffice\* no orquestrador, que pode ser atribuída a um consultor ou a um agente de IA para análise ([00:01:17](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.s4sl3rqv1wum)).
  - **Criação de Análises na Low Application (LAP)**: Os steps (etapas) do orquestrador são criados dentro da LAP, na seção de histórico. Quando o orquestrador cria uma tarefa do tipo \*backoffice\*, a própria \*Low Application\* cria automaticamente uma análise com o status "created" (criado). Todas as análises com status "created" são consideradas pendentes, mesmo que a pessoa que atuará ainda não tenha sido definida ([00:02:22](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.6178kpjkjfo2)).
  - **Transição de Status de Tarefas (Backoffice)**: Quando um consultor assume uma tarefa (o que presumivelmente é feito clicando em um botão), o sistema marca a tarefa como "pend" (pendente) e atribui automaticamente a tarefa àquele usuário. Após assumir, o consultor deve tomar a decisão final de "aprovar" ou "rejeitar" a tarefa como um todo, marcando-a como "approved" ou "reject" ([00:03:29](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.iy7bf3oj1hhm)). Uma vez aprovada ou rejeitada, essa informação é registrada no step como concluída e enviada ao orquestrador para continuar o fluxo ([00:04:37](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.8sz1v52480xu)).
  - **Necessidade de Aprovação/Rejeição Explícita na Tarefa**: Aurelio Saraiva solicitou a Érica que ajustasse o design do frontend para incluir botões explícitos de aprovação (\*approve\*) ou rejeição (\*reject\*), em vez de apenas um botão de "completar tarefa" ([00:04:37](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.8sz1v52480xu)) ([00:06:44](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.uma4rte4a65a)). Essa decisão ativa é necessária porque o orquestrador não consegue lidar com ambiguidades se, por exemplo, dois de quatro documentos forem aprovados e dois forem rejeitados ([00:05:40](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.ge3u09kfwx80)) ([00:07:51](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.lmuetkq221wj)). Se houvesse regras de negócio para determinar a aprovação ou rejeição no frontend (por exemplo, via uma declaração \*if\* no código), isso burlaria o processo de avaliação e complicaria o uso futuro de agentes de IA ([00:06:44](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.uma4rte4a65a)).
  - **Níveis de Avaliação**: O processo de backoffice deve envolver dois níveis de avaliação: primeiro, os subitens (como documentos individuais) serão marcados como aprovados ou rejeitados, e, em seguida, a tarefa como um todo terá uma conclusão final de aprovada ou rejeitada pelo consultor. Além disso, Aurelio Saraiva mencionou que tarefas pendentes ou criadas serão canceladas se a \*Low Application\* for encerrada automaticamente por expiração ou rejeição, e o consultor não conseguirá mais atuar nelas ([00:08:41](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.3zt8oxs6wr7e)).
  - **Estrutura dos Endpoints e Atualizações de Backend**: Os endpoints para as tarefas estão sendo criados, mas alguns ainda estão faltando. Aurelio Saraiva está trabalhando em um \*Pull Request\* para criar todos os recursos ausentes, e espera fazer o deploy hoje ou, no máximo, amanhã, atualizando-os no \*OpenAPI\* ([00:10:03](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.z1h5njekfvhi)). Foi decidido que todos os novos endpoints também serão transformados em GraphQL com os \*mutations\* corretos ([00:11:31](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.6qqgtoyf0dk4)).
  - **Filtro de Responsável e Exibição de Nome**: O filtro por responsável no layout não funcionará como um \*dropdown\*, pois o sistema não tem uma lista de todos os consultores disponíveis, nem seria viável listar centenas de nomes ([00:11:31](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.6qqgtoyf0dk4)). Em vez disso, o filtro deve ser um campo de texto que aceita o e-mail do consultor ([00:13:04](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.fhu5f5syy6j9)). Como os endpoints só retornam o e-mail da pessoa e não o nome completo, o frontend deverá processar o e-mail padronizado (primeiro nome.sobrenome) para exibir o nome da pessoa ([00:14:01](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.ps0p78z1ehz6)).
  - **Organização e Componentização do Projeto**: As tarefas de \*Gray Zone\* serão um módulo à parte, localizado em \`decision review\`, para evitar que fiquem dentro de \`application\` ([00:16:40](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.48hdcn725uzf)). É necessário organizar a estrutura do projeto para separar as tarefas por tipo (consignado, endereço, vistoria, biometria, etc.) para que diferentes layouts de abas possam ser renderizados dinamicamente de acordo com o tipo de tarefa ([00:18:36](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.p8kfuavy4ell)). Muitas estruturas repetidas entre \`application\` e \`tarifador\` devem ser movidas para componentes compartilhados (\*shared components\*), como títulos, estrutura de abas, formatação de dados e componentes de \*loading\* ([00:36:40](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.hre7yfgs1lp1)).
  - **Restrição de Tarefas por Usuário**: Não há restrição de que um usuário possa assumir apenas uma tarefa por vez neste momento inicial, e um usuário pode pegar 20 tarefas se desejar ([00:22:03](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.8s136mqslisb)). A regra de limitação de quantas tarefas uma pessoa pode assumir virá posteriormente, durante o processo de carteirização e distribuição, pois a regra pode depender do tipo de tarefa e do time (por exemplo, \*home act\* pode permitir cinco tarefas simultâneas, enquanto \*vistoria\* pode permitir apenas uma) ([00:23:39](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.3nadwdnwr90r)).
  - **Renderização de Abas e Produtos**: A complexidade de criar um \*header\* customizado por tipo de produto não deve ser implementada agora ([00:25:40](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.l5g6t8f8v7wp)). As abas devem ser renderizadas dinamicamente de acordo com o tipo de tarefa, e não pelo tipo de produto (como auto ou home), para evitar excesso de otimização e flexibilizar a introdução de novos produtos ([00:26:47](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.ulabo32el1p)).
  - **Modo Somente Leitura e Transferência de Tarefas**: Se uma tarefa já estiver com o status "approved" ou "reject", a pessoa só poderá visualizar, sem poder manipular o resultado ([00:29:25](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.shjfmiq9lcn4)). Além disso, apenas a pessoa que atribuiu (\*assigned\*) a tarefa a si própria pode aprová-la ou rejeitá-la, e qualquer outro usuário que acessar a tarefa entrará em modo somente leitura. Para permitir a transferência de tarefas, por exemplo, se um consultor sair de férias, um novo usuário poderá assumir a tarefa, substituindo o \*owner\* anterior por meio de um \*endpoint\* de \*assign\*. Foi decidido que o botão de assumir a tarefa deve estar centralizado na tela da própria tarefa, e não na listagem ([00:31:56](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.s0185l6jaxxm)) ([00:33:59](https://docs.google.com/document/d/1reC8EP5AgRq_U8mLK9FMuLvCW4a0dc9sBsCQ5-GfTSI/edit?ouid=108913238464406425154#heading=h.ukzvgityqe66)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=DofyQxPH_42qIkVVSDuSDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 5 de mai. de 2026

## Refining Tecnico - Tarefador backoffice - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Tá? Eh, e algumas dessas ações aqui, né, que são tarefas que o orquestrador ele tá trabalhando, né, ele são tarefas que ocorrem background, né, ou seja, a gente executa uma política de risco em cima daquele daquela daquela tarefa. E a tarefa ela pode ser validar um documento, validar uma vistoria, né, validar uma biometria. Eh, então várias dessas ações que ocorrem de forma automatizada, né, elas ocorrem por meio de política na crio, tá? A crivo, ela devolve pra gente três resultados. ou ela conseguiu aprovar, né, ou ela conseguiu rejeitar, ou aquela análise, ela ficou numa zona cinzenta que a gente não consegue, eu não consigo nem aprovar, nem rejeitar, ficou muito em cima do muro ali. Ou às vezes não só isso, às vezes o fornecedor tá fora do ar também, tá? Eh, que faz aquela avaliação e por alguma razão eu não consegui fazer aquela avaliação, só que eu não posso nem rejeitar e não posso nem aprovar, tem que derivar para algum fluxo manual. Fluxo eh fluxo caiu aí, né? tem que resolver, tá? Eh, quando ocorre esse processo aqui, né, essas tarefas, meio que a gente vai detectar assim, ó, qual que é o status que a política retornou?  
   
 

### 00:01:17

   
**Aurelio Saraiva:** A política vai retornar Mag zone, tá? Uma vez que eu devolvo Magware Zone, isso vai criar uma nova tarefa no orquestrador, tá? Eh, do tipo de backoffice, tá? A gente tem três tarefas no orquestrador hoje. Uma tarefa que depende do cliente concluir alguma coisa. tá? Eh, uma tarefa automatizada, que é um um processo em background que roda, e três é uma tarefa de backoffice, tá? E aqui uma tarefa de backofice não necessariamente é uma tarefa de consultor, tá? Ela poderia ser um agente de IA, né? Eh, atuando para para resolver aquela análise, tá? Então, eh, apenas uma uma atividade interna nossa aí que que foi derivada para alguém fazer análise, tá? Inclusive, eu poderia eh delegar primeiro para um agente, se o agente não conseguir resolver, então, delegar para humano, tá? Então tem vários níveis. A gente não vai chegar nesse nível de escalation nesse momento, tá? Mas só para saberem. Eh, e aí essas step, tá? Elas são criadas dentro da LAP, tá?  
   
 

### 00:02:22

   
**Aurelio Saraiva:** Então, lá dentro da LAP, naquela sessão de histórico, né? A gente tem todos os steps que ocorrendo ali, tá? Então, cada uma aquelas step são uma aquela uma daquelas step são tarefas que estão sendo criadas pelo orquestrador e foram executadas, tá? Quando chegar lá uma tarefa que o orquestrador vai criar lá do tipo backoffice, tá? Eh, a gente vai criar uma uma análise lá na na Low Application automaticamente. Então, a própria low application vai criar isso automaticamente, vai criar uma análise lá, né, com status created, tá? Então, tudo que tá como created, supondo que aquela tenha aquela aquela listagem lá que a Érica fez, né, para listar todas as tarefas. Eh, da onde que eu vou buscar aquelas informações? Eu vou buscar todas as análises que estão created basicamente, sabe? Então, tudo que tá pendente tá created. Eu não eu não sei quem é a pessoa que vai atuar ainda, mas eu sei qual é a tarefa. Eu sei que é um eu sei que é uma vestoria, eu sei que é uma biometria, eu sei que é um documento de validação, né?  
   
 

### 00:03:29

   
**Aurelio Saraiva:** Mas ela tá como create, tá? Eh, uma vez que o consultor, né, ele entra numa tarefa, ah, o consultor clicou numa tarefa específica ali, eu vou assumir essa tarefa. Eh, eu imaginei, eu imagino que a Érica deve ter feito um botão ali que onde o consultor ele vai dizer: "Ó, eu vou assumir, né, essa tarefa. Eu vou fazer essa". Uma vez que ele faz isso, né? Eh, a gente vai marcar essa tarefa como pend, ou seja, agora que eh essa tarefa tá pendente e eu vou atribuir aquela aquela tarefa a aquele usuário que acabou de clicar automaticamente. Então, baseado no usuário em sessão, né? Eh, eu sei quem é o quem que é o consultor, então eu vou atribuir automaticamente aquele consultor aquela aquela tarefa ali,  
**Andre Da Silva Cardoso:** M.  
**Aurelio Saraiva:** que vai marcar como pend. Eh, e aí depois disso aí, né, o consultor ele vai ter eh duas etapas, né? Ou ele vai aprovar ou ele vai rejeitar aquela aquela tarefa, tá? Então, ele tem que aprovar aprovar ou rejeitar. E aí ele marca a tarefa como approved ou reject, tá?  
   
 

### 00:04:37

   
**Aurelio Saraiva:** Eh, e aí uma vez que marca com approve reject, eh, essa informação já vai automaticamente para step, marcando como como concluída e já vai automaticamente pro orquestrador,  
**Apresentação de Aurelio Saraiva:** Er  
**Aurelio Saraiva:** tá? Para ele seguir com a com as próximas tarefas de de orquestração, tá? Eh, até aqui tranquilo. Dúvidas? Pode perguntar, gente.  
**Kauan Takeda:** E eu tenho eh no que a Érica desenhou,  
**Aurelio Saraiva:** Interrompa.  
**Kauan Takeda:** a parte de aprovar e reprovar, pelo menos na na aba que ela tinha desenhada, tá? Independente do completar tarefa, acho que era completar tarefa, não lembro exatamente o botão. São duas coisas separadas,  
**Aurelio Saraiva:** Mhm.  
**Kauan Takeda:** mas pelo que você estava falando aqui, parece que não são separadas. na hora que aprova ou rejeita, ele já completa o step que seria a tarefa,  
**Aurelio Saraiva:** Eh,  
**Kauan Takeda:** né?  
**Aurelio Saraiva:** é assim, isso eu vou ter que pedir ela para paraa Érica ajustar. Assim, a gente precisa de um apúvio reject da tarefa como um todo, tá?  
   
 

### 00:05:40

   
**Aurelio Saraiva:** Porque assim, eh, não tem como eu aprovar ou rejeitar e uma informação que eu tenho quatro listas de documento, por exemplo, eu tenho quatro listas de documento ali, aí dois eu rejeitei e dois eu aprovei. Qual que é o está que eu deveria botar? Aprovado ou rejeitado na tarefa?  
**Kauan Takeda:** Ah, então  
**Aurelio Saraiva:** Como que eu como como que eu deveria seguir?  
**Kauan Takeda:** temum  
**Aurelio Saraiva:** Sabe como é que o orquestrador deveria lidar com isso? ele não sabe. Então, eh eh a gente precisa que a gente tenha um approve de um reject, tá? Não, não só aproveitar, mas a gente tem o o até o próximo próprio Penciar, tá? Eh, não tá aqui, mas eh também de forma de forma clara, né? E não de forma tão manual, né? Eu eu poderia fazer manualmente isso no no backoffice, por exemplo. Ah, se duas tarefas foram marcadas e se for um tipo documento eh e foram rejeitada, então eu chamo de posto de aprovação na na tarefa concluída.  
**Kauan Takeda:** Угу.  
**Aurelio Saraiva:** Se for tal coisa, eu mando no rejecto.  
   
 

### 00:06:44

   
**Aurelio Saraiva:** Só que aí eu coloquei regra de negócio no frontend, entende? E aí eu aí eu coloquei regra de negócio com frontend. Aí quando eu colocar um agente de A para fazer, o agente de A pode ter uma regra diferente do do consultor de compreensão. Por quê? Porque se eu tô fazendo o se eu tenho um zif no código que para determinar ser aprovado ou rejeitado, né? No final eu tô eh burlando o processo de avaliação aqui, né? Então a gente precisa de desse approveit reject aqui, tá? Eh como conclusão, tá?  
**Kauan Takeda:** Então, no que tá certo ali, eh, ter só um completar mesmo e Eu em algum lugar depois a gente teria que analisar se seria aprovado ou rejeitado ou fora da  
**Aurelio Saraiva:** Não, não, não, não. O front tá errado. Eu tenho que ajustar ele com a com a Érica,  
**Kauan Takeda:** fronte.  
**Aurelio Saraiva:** tá? ali no fronte el deveria ter o consultor, ele deveria eh ativamente dizer que ele foi aprovou ou rejeitou eh ou penciou a tarefa como um todo, né? Justamente por causa disso, né?  
   
 

### 00:07:51

   
**Aurelio Saraiva:** Porque senão é eu tenho quatro quatro documentos para para avaliar, dois foram aprovados, dois foram rejeitados. Qual que é o status que eu deveria mandar pro para aquele para aquela tarefa? Tipo, ela ficou no meio do caminho,  
**Kauan Takeda:** Entendi.  
**Aurelio Saraiva:** sabe? Eu preciso de uma análise,  
**Kauan Takeda:** Uhum.  
**Aurelio Saraiva:** eu preciso tomar uma decisão, né?  
**Kauan Takeda:** A decisão que o consultor tomar, ele coloca, né?  
**Aurelio Saraiva:** É, a decisão consou tomar,  
**Kauan Takeda:** Ele escreve lá.  
**Andre Da Silva Cardoso:** Vale pro passo inteiro,  
**Aurelio Saraiva:** é o é o papel  
**Andre Da Silva Cardoso:** né?  
**Kauan Takeda:** Ah,  
**Aurelio Saraiva:** dele.  
**Kauan Takeda:** não tem um reprovar lá, mas eu não entendi como que chega naquele naquele Ah, não, não é, não é.  
**Aurelio Saraiva:** Ou reprovar o reprovar é o reject, né?  
**Kauan Takeda:** É,  
**Aurelio Saraiva:** Seria o reject também, tá?  
**Kauan Takeda:** tá.  
**Aurelio Saraiva:** Mas é que aqui eu tô falando da tarefa, tá? Como um todo, tá? Só que aí, por exemplo, eh, cada item lá que eu tenho que fazer uma avaliação, né, supondo que eu tenho quatro documentos novamente, tá?  
   
 

### 00:08:41

   
**Aurelio Saraiva:** Cada um deles, né, eh, é um subitem dentro disso aí que eu vou eu vou marcar reject aprovado para cada item nesse aí e depois um reject aprovado paraa tarefa como um todo,  
**Kauan Takeda:** Então três niss.  
**Aurelio Saraiva:** entendeu? Então, eu tenho eu tenho eu tenho eu tenho dois níveis aqui, tá?  
**Kauan Takeda:** M.  
**Aurelio Saraiva:** Eh, tem aqui. Tranquilo, beleza, né? Eh, aí tem um status também cancelado aqui, tá? Eh, esse status cancelado aqui não precisa fazer nada, tá? Mas é mais para você saber. Quando a low application ela for automaticamente encerrada porque ela foi expirada ou ela foi rejeitada, né, o dano, qualquer coisa do gênio, isso automaticamente vai cancelar essa essas atividades, tá? Ou seja, eu vou pegar tudo que não tá com status approvo de reject e vou cancelar. Tudo que tiver p cred vai ser cancelado, tá? Aí o consultor não vai conseguir fazer mais nada nessa tarefa. Tá? Eh, aqui mais que eu tava passando, por exemplo, o orquestrador vai criar uma tarefa lá cometer, né?  
   
 

### 00:10:03

   
**Aurelio Saraiva:** Backoffice pend, né? Isso vai tregar uma análise automaticamente que eu vou criar ela com tipo created, né? O consultor ele vai fazer uma análise do resultado em si, né? Não, ele vai lá pro o assign. Depois ele vai aprovar ou rejeitar isso. Uma vez que eu aprovo o rejeito, eu registro isso automaticamente em step e o orquestrador sabe seguir novamente com fluxo. Então essa decisão, por exemplo, a de seguir ou não com com fluxo de orquestração não é um escopo do frontend do backoffice, né? Eu só vou concluir aí internamente a própria L application, ela vai saber lidar com isso, tá? Tem aqui. Tranquilo.  
**Kauan Takeda:** Tranquilo.  
**Aurelio Saraiva:** Eh, e aí tá, os end points eles estão aqui dentro de vai de long, tá? Eh, no entanto, eh, tá faltando um monte de end points aqui, tá? Não existe eles ainda. Eh, mas eu já estou com eh já estou com PR aqui que tá criando todos os recursos ali que estão faltando, tá? Ele já vai criar todos os recursos ali que estão faltando, todo mapeamento,  
   
 

### 00:11:31

   
**Kauan Takeda:** Sì.  
**Aurelio Saraiva:** as regras automatizadas, tudo tá vindo por aqui, tá? Aí, provavelmente, eh, hoje ainda eu devo finalizar, talvez fazer o deploy disso, talvez no máximo amanhã. E isso já vai tá atualizado lá no no Opi, tá? Eh, para ser pego ali, tá? Eh, dúvidas até aqui, tá? Eh, OK. Eh, uma coisa que eu vou fazer aqui já, tá? Eh, esse point que vai, eu tô criando esse point, tá? Eu devo criar já o o graf kell, tá? Então eu já vou pegar essa mesma especificação aqui, né, e já vou transformar todos esses end point já em grafic com os mute corretamente, tá?  
**Kauan Takeda:** Beleza.  
**Aurelio Saraiva:** Então basicamente é só só atualizar ali, né, e e utilizar, tá? Eh, um ponto importante lá no no layout da Érica, né, eh lá traz a um filtro pelo responsável, tá? Esse filtro pelo responsável, eh, ele não funciona como dropd, tá? A gente não tem local, isso eu ten que depois eu vou ali depois com a Érica, tá?  
   
 

### 00:13:04

   
**Aurelio Saraiva:** Mas assim, a gente não existe local na Creditas fácil que a gente consegue uma lista de todos os usuários com o nome das pessoas, tá? Eh, então não dá para eu criar uma lista. Imagine só,  
**Kauan Takeda:** Ja.  
**Aurelio Saraiva:** eu tenho 300 pessoas de consultoras, como é que eu vou listar tudo isso aí ali, né? bio complexa. Então eu vou eu vou falar com ela ali pra gente ser um campo só de um campo de texto que recebe o e-mail do consultor. Então assim, quem tá filtrando pelo responsável, cara, o mínimo que a pessoa sabe é o e-mail do consultor que tá disponível no Slack, né? Então como não vai ter opção de duas ou três, ah, eu vou marcar o Kauan e vou marcar a Naonara, eu quero me trazer a tarefa dos dois. não tem esse recurso. A gente sempre, eu vou frutar a tarefa de uma pessoa que eu quero analisar, né, ou minhas próprias, né, ou de outra pessoa. Então, só ter o e-mail ali o suficiente, porque aí a gente bate no point só com aquele e-mail, né? Ó, me traz todas as tarefas dessa pessoa aqui.  
   
 

### 00:14:01

   
**Kauan Takeda:** Угуm.  
**Aurelio Saraiva:** É mais fácil do que eu tenho o dropd ali, né? Que a gente não consegue eh a gente não sabe de onde obter essa informação, tá? Eh, outro detalhe, tá? No end point aqui, tá? Deixa eu abrir aqui. Ah, cadê? Ã, um ponto. Ele não tá retornando à pessoa que é responsável. Eh, o que ia comentar é que assim,  
**Kauan Takeda:** Угу.  
**Aurelio Saraiva:** a gente não tem o nome da o nome da pessoa, tá? Então, em vários pontos do layout da eh da Érica, tá? A gente tem ali o nome da pessoa que que é responsável, tá? Na listagem e tudo mais. Eh, a gente consegue trazer o e-mail da pessoa, mas não sabe qual é o nome da pessoa, tá? Eh, o que pode ser feito aí para contornar esse processo é eh os nomes de de e-mail da crítica são padronizados. Então, assim, é só e-mail créditos que vai aparecer aí, não vai aparecer e-mail de nenhum outro local, tá?  
   
 

### 00:15:32

   
**Aurelio Saraiva:** Então, são padronizados. Então, a gente sabe que eh primeiro nome ponto o sobrenome da pessoa ou normalmente o último sobrenome da pessoa, tá? Então a gente pega, a gente só vai ter que trabalhar ali para pegar esse e-mail e transformar ele no no fone, tá? Só um detalhezinho ali,  
**Kauan Takeda:** Beleza.  
**Aurelio Saraiva:** tá? Deve ser coisa simples de transformar isso, né? Pega ali, separa, faz o split, né? Faz um camel case ali do camel case, não. Eh, transforma a primeira letra maiúscula e transforma e se o nome.  
**Kauan Takeda:** Mhm.  
**Aurelio Saraiva:** É isso aí, tá? Só para você saberem que para não ficar batendo a cabeça,  
**Kauan Takeda:** F.  
**Aurelio Saraiva:** procurando essa informação, porque não vai existir, tá? Eh, deixa eu ver. Ah, acho que é isso. Outro detalhe. Eh, eu já deixei criado o pacote onde vai ficar isso aí, tá? Então, isso não vai ficar dentro de application. Tá?  
   
 

### 00:16:40

   
**Aurelio Saraiva:** Isso vai ser como se fosse um módulo a parte de tarefas de eh tarefas de grade zone especificamente, tá? Depois a gente tem que pensar no exatamente no nome, se vai ser o menuzinho lá de decisão assistida, né? Ou que como é que a gente vai chamar esse esse módulo dentro do processo, tá? Mas ele é um módulo à parte, tá?  
**Kauan Takeda:** Tá.  
**Aurelio Saraiva:** E aí ele vai ficar aqui dentro de decision review, tá? Vai falar,  
**Kauan Takeda:** Não é, é isso.  
**Aurelio Saraiva:** Cal.  
**Kauan Takeda:** Quer perguntar o nome?  
**Aurelio Saraiva:** Isso aí já tá aqui dentro já.  
**Kauan Takeda:** Beleza.  
**Aurelio Saraiva:** Tá. Eh, já tá configurado já com com Graphel, tá? Já deixei preparado aqui já.  
**Kauan Takeda:** Uhum.  
**Aurelio Saraiva:** Eh, mas assim,  
**Kauan Takeda:** Daí os os pêners que a gente tem,  
**Aurelio Saraiva:** só o básico, tá?  
**Kauan Takeda:** a gente sai puxando tudo lá de application, de person.  
**Aurelio Saraiva:** Isso aí a gente tem lá na parte que é resumo da proposta, né?  
**Kauan Takeda:** Uhum.  
   
 

### 00:17:44

   
**Aurelio Saraiva:** Acho que tem ali que eu sei o link do do Figma,  
**Kauan Takeda:** Deixa.  
**Aurelio Saraiva:** a gente abre aqui, a gente vai passando  
**Kauan Takeda:** Não.  
**Aurelio Saraiva:** também,  
**Kauan Takeda:** Eh, tenho mais. Eh, dá para entender também  
**Aurelio Saraiva:** tá? Eh,  
**Kauan Takeda:** depois.  
**Aurelio Saraiva:** cada bloco daquele ali, né? A gente vai trazendo os pênals que já estão prontos, tá?  
**Kauan Takeda:** Uhum.  
**Aurelio Saraiva:** Eh, então assim, a gente vai trazer já o de condition, né? Eh, o de pessoas, de veículo e vai simplesmente colocar tudo ali.  
**Kauan Takeda:** Угу.  
**Aurelio Saraiva:** O histórico lá que tem lá, o timeline de histórico também do mesmo local, né? Vai vir lá o mesmo histórico que que apliquei, tá? Então não tem problema eu importar os pacotes de off locais, tá? Eh, a gente tem que é só evitando duplicar mesmo. Ou seja, basicamente eu vou fazer um grande apanhado de de vários pacotes aqui, tá?  
**Kauan Takeda:** Так.  
**Aurelio Saraiva:** O que vai ser preciso organizar aqui dentro, tá?  
   
 

### 00:18:36

   
**Aurelio Saraiva:** Dentro de desse review, eh, é alguma forma de a gente separar as tarefas de eh as tarefas de eh consignado, mas tarefas que são de, por exemplo, endereço, tarefas que são de vistoria, tarefas que são eh de biometria, ou seja, né, eu tenho que organizar cada estrutura dessa aí. tá? Para separar essas tarefas. Por quê? Porque na hora que eu vou renderizar, né, cada vez que eu abro uma tarefa, eu vou ter um layout diferente, que só uma aba  
**Kauan Takeda:** Ah, tá.  
**Aurelio Saraiva:** diferente.  
**Kauan Takeda:** Fazer um igual que a gente fez por produto ali, só que fazer por qual step, saber quais abas vai renderizar. É isso,  
**Aurelio Saraiva:** É isso, tá?  
**Kauan Takeda:** tá?  
**Aurelio Saraiva:** Qual ab vai renderizar de acordo com o tipo de o tipo da tarefa, tá? Se for endereço, vai ser um conjunto de de abas defult mais uma customizada, né? Se for biometria e assim por diante, né? Cada uma delas tem uma uma aba diferente, tá? Essas abas aqui elas vão ficar dentro do mesmo projeto, tá?  
   
 

### 00:19:42

   
**Aurelio Saraiva:** Decision review aqui, tá? Não vai ficar espalhada eh em outros locais,  
**Kauan Takeda:** Uhum.  
**Aurelio Saraiva:** tá? Porque todas elas vão depender do mesmo do mesma da mesma base, tá?  
**Kauan Takeda:** Certo? Eh, para pegar os uma tarefa precisa do ID do application mais ID da tarefa para pegar a lista  
**Aurelio Saraiva:** Como assim?  
**Kauan Takeda:** das tarefas. Não, pera aí. Deixa, pera aí, deixa eu reformular. Para pegar a lista da tarefa, de todas as tarefas que estão disponíveis, vai ser um get meio que livre assim, sem sem filtro praticamente,  
**Aurelio Saraiva:** Isso é o o end point que eu tô criando aqui.  
**Kauan Takeda:** né?  
**Aurelio Saraiva:** né? P que eu tô criando já vai ter esse ponto, então vai bater num único num único point que retorna todas as análises,  
**Kauan Takeda:** Uhum.  
**Aurelio Saraiva:** né, que estão pendentes, né? Eh, não pendente não, né? Todas as análises, né? Aí você vai passando filtro ali do que que você quer, né? Todas que estão abertas, todas que estão pendas que estão aprovada, rejeitada, né?  
   
 

### 00:21:01

   
**Aurelio Saraiva:** Você passa o filtro do que que você quer, tá?  
**Kauan Takeda:** Tá? E daí para quando a gente entrar numa página ali, numa das análises, a gente vai pegar de tá informações daquela análise específica para sei lá, botar ali no header algumas daquelas informações mais básicas que não é da de dentro das abas.  
**Aurelio Saraiva:** Isso.  
**Kauan Takeda:** Aí a  
**Aurelio Saraiva:** Normalmente, normalmente a análise, cara, não vai ter muita informação, tá? A análise, no máximo, cara, ela vai ter eh o nome dela,  
**Kauan Takeda:** gente  
**Aurelio Saraiva:** tipo, se é endereço, se é biometria, se é vistoria. todas as outras informações que estão ali na ah e o status, tá? Eh, só essas duas informação, todas as outras informações que estão lá no header, tudo mais ali, tudo isso aí vem da da Long Application, tá? Então, pensa o seguinte, no graphic você vai ter que você vai retornar a análise, tá? E você vai ter que encadear ali, por exemplo, agora me traz todas as informações da as informações que eu quero da L application relacionado a essa tarefa, tá? E aí, aí você vai ter que fazer encadeamento ali, né?  
   
 

### 00:22:03

   
**Aurelio Saraiva:** fazer a quer,  
**Kauan Takeda:** Beleza.  
**Aurelio Saraiva:** né? Mas no geral análise não tem nada,  
**Kauan Takeda:** Угу.  
**Aurelio Saraiva:** tá? Eh, vocês se tem mais alguma coisa? Eu acho que eu passei tudo aqui.  
**Andre Da Silva Cardoso:** Eu grave, eu gravei a partir de onde a gente entrou,  
**Aurelio Saraiva:** M.  
**Andre Da Silva Cardoso:** então se a galera tiver dúvida, a gente pode rever só. Mas galera, tira dúvida aí,  
**Kauan Takeda:** Uhum.  
**Andre Da Silva Cardoso:** se tiver dúvida,  
**Kauan Takeda:** Ah,  
**Andre Da Silva Cardoso:** agora tá ao vivo. Melhor do que tá guiar ele nos canais.  
**Kauan Takeda:** eu tenho eu tenho mais uma que eu tinha deixado adotada  
**Andre Da Silva Cardoso:** M.  
**Kauan Takeda:** aqui. Eh, tem aquela restrição de que cada eh usuário só pode estar com uma tarefa, né? Pode assumir só uma tarefa por vez. Eh, daí isso a gente restringe no front a gente vai lá, bate para saber quais tarefas são daquele Não.  
**Aurelio Saraiva:** Não, não, não. Essa essa restrição não faz parte nem do frontend e nem da low application, tá?  
   
 

### 00:23:39

   
**Aurelio Saraiva:** Eh, nesse momento, tá, nesse momento, eh, uma mesma pessoa pode pegar 20 tarefas ela quiser, tá? Não existe essa essa restrição. Por quê? Porque eh essa restrição ela vai vir depois do processo de carterização, quando a gente começar a trabalhar o processo de distribuição das tarefas, né? Aí sim a gente vai trabalhar nessas regras de limitação, né? Quantas quantas tarefas cada uma pode pegar, tá? Eh, então assim, por enquanto eu não envolveria nada com esse tipo de restrição, tá? Então, nesse momento, se a pessoa clicar em 20 tarefas e ela marcar paraas 20, assume as 20 e responsabilidade dela. Quando a gente tiver trabalhando com modelo de de distribuição, né,  
**Andre Da Silva Cardoso:** Да.  
**Aurelio Saraiva:** aí a gente vai analisando, tá? Por quê? Porque cada tipo de tarefa pode ter regra diferente, tá? Eu posso ter um pessoal na análise de eh uma mesa de crédito onde eu tenho uma única pessoa pode ter cinco tarefas simultariamente, mas eu posso ter uma análise lá de vistoria que a pessoa só pode ter uma por vez.  
   
 

### 00:24:44

   
**Aurelio Saraiva:** Então essa regra vai depender do time, do tipo de tarefa, de regras, de talvez de de vários fatores, né, que isso provavelmente vai est na fila de distribuição depois, tá? Então,  
**Andre Da Silva Cardoso:** É isso,  
**Aurelio Saraiva:** só para saber que não vai precisar nesse  
**Andre Da Silva Cardoso:** isso é bom. saber, porque a gente tava pensando numa versão inicial de ter um uma espécie de tag,  
**Aurelio Saraiva:** momento.  
**Andre Da Silva Cardoso:** tipo, a pessoa pegou uma, ela não pode pegar outra até ela terminar o processo. É bom, bom saber  
**Aurelio Saraiva:** É, não, não, não vale a pena a gente trazer isso aqui,  
**Andre Da Silva Cardoso:** disso.  
**Aurelio Saraiva:** tá? Porque qualquer coisa que a gente trouxer para cá vai ser engessado para de forma geral. E eu preciso trazer isso flexibilidade porque a gente vai ter time diferente atuando em tarefas diferentes, tá? E aí isso também muda de produto para produto,  
**Andre Da Silva Cardoso:** Beleza.  
**Aurelio Saraiva:** tá? Então, por exemplo, um time de alto pode trabalhar com uma tarefa simultaneamente, mas o time de home, que é um time que leva três meses para poder fechar um contrato, a galera pode ter cinco tarefas simultaneamente porque tá tudo bem,  
   
 

### 00:25:40

   
**Andre Da Silva Cardoso:** Sentindo.  
**Aurelio Saraiva:** né?  
**Kauan Takeda:** Uhum. Beleza? Eh,  
**Andre Da Silva Cardoso:** Beleza.  
**Kauan Takeda:** falando em produtos, também é bom eh o tipo de produto ser uma das um dos parâmetros que decide quais abas vai renderizar, né? Tipo, além de ser além de pelo step lá, pelo pela  
**Aurelio Saraiva:** Isso é aí você vai ter que tomar uma decisão ali,  
**Kauan Takeda:** etapa,  
**Aurelio Saraiva:** né, de acordo com o tipo de produto, né? Hoje,  
**Kauan Takeda:** tá  
**Aurelio Saraiva:** como a gente só tem eh tecnicamente a gente só vai mudar o o veículo,  
**Kauan Takeda:** bom?  
**Aurelio Saraiva:** tá? Ou seja, se é autoect, a gente vai listar ali o veículo. Se for home act, né, a gente listaria talvez as informação do do imóvel, né? Eh, como não tem nada por enquanto,  
**Kauan Takeda:** Угу.  
**Aurelio Saraiva:** eh, só vai existir tarefas desse tipo aqui de autoec, tá? Então assim, eh, nesse momento, tá, eu não entraria na complexidade de, tipo, vou criar um header lá, tá, customizado pelo pelo tipo de produto, tá?  
   
 

### 00:26:47

   
**Kauan Takeda:** Так.  
**Aurelio Saraiva:** Eu queria ali assim, baseando auto ah, eh, criar as abas, né, para ser construída de acordo com o tipo de produto, tá? Eh, eu também não criaria essa complexidade nesse momento agora, tá? Eh, eu só eh renderizaria as abas dinamicamente de acordo com o tipo da tarefa, tá? E não pelo tipo do tipo do produto, tá? Eh, só pra gente não antecipar, porque pode ser que na hora que a gente tiver colocando outro produto, pode ser que a gente descubra coisa diferente, tá? Então, talvez a gente possa estar fazendo uma excesso de otimização agora, tá? No caso de application,  
**Kauan Takeda:** Tá bom.  
**Aurelio Saraiva:** a gente acabou fazendo isso aí porque vinha eh vinha seguro junto, né? Mas se não tivesse seguro naquele junto ali, a gente só ia fazer para alto, tá? Porque quando a gente fosse fazer para home, aí a gente ia eh varia talvez a a flexibilização pelo tipo de produto ali, tá? Eh, acho que que eu ia falar aqui. Eh, é, eu tenho que trazer o product aqui também.  
   
 

### 00:28:00

   
**Aurelio Saraiva:** fazer mais algumas informações aqui. Eh, pera aí, manda alguma coisa, gente,  
**Andre Da Silva Cardoso:** Acho que não. Não do meu lado, pelo menos. Que que vocês pensam?  
**Aurelio Saraiva:** dos critérios ali. Eu quero passar os critérios que vocês fizeram refinamento, só para ver se a gente não tem nada que talvez não precise nesse momento,  
**Kauan Takeda:** Pode  
**Aurelio Saraiva:** como por exemplo essa restrição de e ter uma tarefa por pessoa só.  
**Kauan Takeda:** ser. Pode ser. Mas agora  
**Andre Da Silva Cardoso:** do meu lado.  
**Kauan Takeda:** já a gente pode dar uma  
**Andre Da Silva Cardoso:** Perdão, Cau  
**Kauan Takeda:** passada que tá com um tempinho aí. Mas é agora já vai ter várias coisas que não não vão estar batendo, né? Que a gente fez ali conforme a gente tinha imaginado  
**Aurelio Saraiva:** Não,  
**Kauan Takeda:** antes.  
**Aurelio Saraiva:** tranquilo. Mas daí a gente passa por elas aqui depois,  
**Kauan Takeda:** Deixa  
**Aurelio Saraiva:** né?  
**Kauan Takeda:** cobrando. É que ele tá grande também. Ih.  
**Aurelio Saraiva:** Não, vamos pela lista mesmo ali os itens.  
   
 

### 00:29:25

   
**Aurelio Saraiva:** Aí a gente se vê alguma coisa diferente a gente Isso  
**Kauan Takeda:** É que aqui ficou bem bem por É,  
**Aurelio Saraiva:** aí.  
**Kauan Takeda:** tá bem bem por cima aqui. Não sei se vai dar para pegar tanto. E ele não vai tá desfescado à regras aqui, só aqui dentro. Na verdade, eu não não tenho certeza como a gente faz isso, passando para ver se tem alguma coisa muito fora, mas ainda a gente vai dar  
**Aurelio Saraiva:** Uhum. Tô olhando aqui já.  
**Kauan Takeda:** ajustada.  
**Aurelio Saraiva:** É, eu acho que só o Ah, não é, vamos chamar de tesque mesmo, mesmo sendo da ali, óão, não, acho que é isso. Ah, eu acho que só um detalhe no também na interface, tá? que vocês vão precisar ter é se eu entrar numa tarefa que já tem uma decisão, tá, de aprovado ou rejeitado, eh a pessoa não, a pessoa só pode visualizar, ela não pode mais fazer nenhum tipo de ação, tá?  
**Kauan Takeda:** อ Ah,  
**Aurelio Saraiva:** Então isso precisa ser garantido ali, tá? Os end points eles vão estar garantindo que a pessoa não consegue mais digitar os dados,  
   
 

### 00:30:39

   
**Kauan Takeda:** tá.  
**Aurelio Saraiva:** tá? Mas é importante que a interface eh bloqueie manipulação do resultado, né?  
**Kauan Takeda:** Daí tem entra no celular de né,  
**Aurelio Saraiva:** Угуm.  
**Kauan Takeda:** a gente colocou aqui, mas eu não lembro se essa parte de completo a gente especificou, mas a gente colocou um modo somente leitura também para quando a pessoa não é dona da tarefa. E eu acho que era isso, para quando a pessoa não é dona da tarefa. Um um aceitado rejeitado, a pessoa continua sendo dona da tarefa? Tipo assumida ou fica sem ninguém de novo?  
**Aurelio Saraiva:** Eh, não fica 100% ela como responsável, tá?  
**Kauan Takeda:** Tá,  
**Aurelio Saraiva:** Tá.  
**Kauan Takeda:** tá  
**Aurelio Saraiva:** eh fica sempre como ela responsável  
**Kauan Takeda:** diferente.  
**Aurelio Saraiva:** e é porque vai ficar no histórico lá para você quem que aprovou, rejeitou, tá? Eh, uma coisa que talvez tenha que ter, tá?  
**Kauan Takeda:** Uhum.  
**Aurelio Saraiva:** Mas eu não sei se precise para essa primeira versão, mas é algo que tem que ser mapeado depois com a Érica, né? É alguém assumir uma tarefa de outra pessoa, tá?  
   
 

### 00:31:56

   
**Aurelio Saraiva:** Isso provavelmente pode acontecer. Imagino que é o seguinte, eu posso assumir uma tarefa hoje,  
**Kauan Takeda:** Угуm.  
**Aurelio Saraiva:** não conseguir concluir ela e sair de férias eh no dia seguinte, né? Eu preciso que outra pessoa vem e assuma aquela tarefa ali, né? Ah, e a e aí é outro ponto também, né? Quem eh só quem pode aprovar ou rejeitar aquela tarefa é quem é quem deu um uma assignela tarefa, tá? Então, outra pessoa que entrar dentro da tarefa e ela não for responsável, ela também entra no modo só leitura,  
**Kauan Takeda:** Угу.  
**Aurelio Saraiva:** tá? Tá, não sei se precisa de sair desse desse ponto agora, tá? A gente talvez não vai ter esse problema inicialmente, mas só para vocês ficar no radar também aí, tá? Os edpod vão estar bloqueando isso já no na low application, tá? Então, mesmo que vocês não construam essas informações na interface, tá? Tá tudo bem, tá? Ah, do ponto de vista de de fluxo, tá? O fluxo tá tá restringindo, tá?  
**Kauan Takeda:** Tá.  
   
 

### 00:32:57

   
**Kauan Takeda:** Então, mas se o botão tá ali, alguém vai lá e tenta fazer alguma coisa, vai restringir se ela não for dona. Mas a gente a gente acho que não é difícil fazer.  
**Aurelio Saraiva:** Sì.  
**Naionara Ramos De Maceda:** Mas nesse caso, como é que a gente faria a transferência de de ownership da tarefa? Porque se a pessoa sair, né, sair de férias e a tarefa tá com ela, outra pessoa busca como é que a gente permitiria que essa pessoa assumisse a tarefa que não é  
**Aurelio Saraiva:** Eh, por exemplo,  
**Naionara Ramos De Maceda:** dela?  
**Aurelio Saraiva:** do mesmo local que eu tenho um botão lá na interface que eh permite eu assumir a tarefa, tá?  
**Naionara Ramos De Maceda:** Uhum.  
**Aurelio Saraiva:** Se eu sou a pessoa que assume a tarefa, eu não vou mostrar mais o botão, provavelmente, tá? Mas se eu for outro usuário,  
**Naionara Ramos De Maceda:** Sì.  
**Aurelio Saraiva:** né, eu poderia eh colocar uma um botão ali, tipo, eh, assumir essa tarefa, né? E aí poderia mostrar um modalzinho pra pessoa do tipo, olha, você tem certeza que você quer assumir essa tarefa? O fulano vai deixar de ter capacidade sobre isso ou sobre eh sobre essa tarefa aqui, tá?  
   
 

### 00:33:59

   
**Aurelio Saraiva:** E aí a gente chama o end point de assign novamente, né, lá do do processo e eu consigo substituir o o alunner daquela tarefa, né?  
**Naionara Ramos De Maceda:** Tá,  
**Aurelio Saraiva:** Então seria mais ou menos esse fluxo aí,  
**Naionara Ramos De Maceda:** a gente a gente tinha conversado de deixar esse botão na estágem,  
**Aurelio Saraiva:** tá?  
**Naionara Ramos De Maceda:** não mais na tarefa. Então, nesse caso, talvez fosse sentido, fizesse sentido voltar pr pra tela da proposta, né?  
**Aurelio Saraiva:** É, o melhor é que isso esteja eh esteja na tela da proposta e não na listagem,  
**Naionara Ramos De Maceda:** Tá beleza.  
**Aurelio Saraiva:** tá? Mas eu no primeiro protótipo que a Éca tinha mostrado, isso tava na na dentro do process dentro do da tarefa, né?  
**Naionara Ramos De Maceda:** Tava só que durante a a o refinamento semana passada a gente ponderou que talvez fosse melhor ficar na listagem e por isso que a gente trocou. Mas nesse com esse novo cenário, talvez eh é melhor mesmo voltar para pra versão  
**Aurelio Saraiva:** É, é melhor que a gente coloque centralize as regras dentro da tarefa,  
**Naionara Ramos De Maceda:** antiga.  
   
 

### 00:35:11

   
**Aurelio Saraiva:** né, dentro da da tela da tarefa, né, do que na listagem, né, que começa a aumentar muita complexidade ali dentro também.  
**Naionara Ramos De Maceda:** Entendi. Ла.  
**Kauan Takeda:** Deixa matar Acho que é isso. Provavelmente vai a gente vai gerar outro daqui. Ou não só não gerar outro,  
**Aurelio Saraiva:** Uhum.  
**Kauan Takeda:** né? escrever eles. Vamos ver nessas asas informações e aí dá para  
**Aurelio Saraiva:** Não,  
**Kauan Takeda:** começar.  
**Aurelio Saraiva:** fechou. Eu vou ver se eu finalizo ali já a parte de eh da Long application, tá? Vou deixar pronto ali para vocês. E aí, tá? Se precisar de mais coisas que vão precisar ali para em termos de backend, eu eu vou fazer esse esses pontos aí, tá? Então você só precisa se preocupar com com o front, tá? Eh, o grafel eu vou manter ele atualizado também, tá? Então você não precisa se preocupar com o graf. Então, à medida que eu coloco alguma coisa na na application lá, né, de end point recurso, eu já vou replicar isso também pro Graphel para garantir que tá atualizado.  
   
 

### 00:36:40

   
**Aurelio Saraiva:** E aí aí eu só vou avisando vocês também ali quando surgir essas as atualizações aí, tá?  
**Naionara Ramos De Maceda:** Beleza, valeu.  
**Kauan Takeda:** Beleza.  
**Naionara Ramos De Maceda:** Что?  
**Aurelio Saraiva:** Fechou? E aí, gente, uma outra coisa eh você aí voltando só no ponto do de componentização, tá? vocês vão ver que eh muitas estruturas, tanto de application quanto do tarifador, vão acabar se repetindo, tá? Eh, então assim, é, esse é um ponto importante pra gente começar eh levar isso pro share, tá? Então, eh transformar isso em componente, né? E levar isso pro processo. Então, assim, vocês vão ver que títulos vão ficar igual, sabe? Estrutura de título, estrutura talvez de abas. Então, eh, esse tipo de estrutura, então é legal começar isso, levar pro pros componentes compartilhados e reaproveitar ali,  
**Kauan Takeda:** Tá? Por exemplo,  
**Aurelio Saraiva:** tá?  
**Kauan Takeda:** a barra de busca tarefas ou tarefas tabela também você acha que seria interessante ou é muito  
**Aurelio Saraiva:** Eh,  
**Kauan Takeda:** básico, sabe?  
   
 

### 00:37:48

   
**Aurelio Saraiva:** eh, eu acho que a tabela não tá eh porque a tabela vai mudar as colunas,  
**Kauan Takeda:** Угуm.  
**Aurelio Saraiva:** né? muda as colunas, muda uma série de de coisas ali e  
**Andre Da Silva Cardoso:** Mas os headers não, a a talvez os headers a o o como é que é o nome?  
**Aurelio Saraiva:** tentar  
**Andre Da Silva Cardoso:** O visual mesmo, né? o o componente de tabela, obviamente as  
**Aurelio Saraiva:** presente. Uhum. É, inclusive, eh, inclusive a gente tem story book, tá, da parte de sheder, tá? A gente tem componente lá, inclusive tem o header definido também, aquele head lá com um monte de informação, tá? eh não tem eh não tem o detalhe interno, mas a estrutura dele, como é que ele deveria ser renderizado no final e assim, isso tá no no sheder também, sabe?  
**Kauan Takeda:** Так.  
**Aurelio Saraiva:** Então,  
**Kauan Takeda:** Угу.  
**Aurelio Saraiva:** eh como que eu deveria renderizar títulos, né? Títulos de cada de cada aba, tá no shed, como deveria subtítulo, tá no shed também. Como que eu fazia o load?  
   
 

### 00:39:06

   
**Aurelio Saraiva:** O que que eu mostro quando tá carregando alguma coisa ali assim? tá no sh, né? Aí que tá, a gente tem dois tipos.  
**Andre Da Silva Cardoso:** M.  
**Aurelio Saraiva:** Tem aquele lá que fica aquele só que fica com os elementos visuais ali assim, esqueci o nome disso, e o outro que eu tenho só um loopzinho ali assim, né? Eh, isso poderia estar no ch tanto um quanto outro, né? Padronizado, né? Eh, o que que acontece quando a aba não tem nenhum tipo de conteúdo, né? Eu já tenho um componente chamado Empter lá também. Então tem várias coisas que a gente tá lá eh paralisando, né, que a gente deveria estar eh aproveitando aí, tá? Eh, formatação de data deveria estar no sh, formatação de números deveria estar no shed, formatação de valores de monetários sh também, sempre lá essas coisas, né? Sempre legal.  
**Kauan Takeda:** Sì. Boa. Deu. É para ter uma noção do que colocar para lá ou que dê, que não colocar  
**Aurelio Saraiva:** Bom, eh, se vocês forem usar IAI,  
**Kauan Takeda:** lá.  
**Aurelio Saraiva:** tá? Coloca uma instrução na IAL assim, olha, eh, siga os padrões de projetos, tá? Eh,  
**Kauan Takeda:** Uhum.  
**Aurelio Saraiva:** e utilize o máximo a pasta compartilhada possível. Fala para aí, ó. Utiliza a máximo compartilhada. Assim, se tiver eh classes úteis, utiliza de outras. Se quiser componente, usa o para instruir a e a forçar ela a ir lá e reaproveitar esses componentes, tá? Ela vai acertar sempre? Não, não vai acertar. Vai depender de vocês ajustar algumas coisas aqui, tá? Vai  
**Kauan Takeda:** Uhum.  
**Aurelio Saraiva:** caminho.  
**Kauan Takeda:** Fechou aqui.  
**Andre Da Silva Cardoso:** D.  
**Aurelio Saraiva:** Fechou. Valeu, gente.  
**Andre Da Silva Cardoso:** Valeu,  
**Naionara Ramos De Maceda:** Valeu,  
**Andre Da Silva Cardoso:** pessoal.  
**Naionara Ramos De Maceda:** até mais.  
**Eduardo Alves Leonardo:** Valeu,  
**Andre Da Silva Cardoso:** Boa tarde. Obrigadaço, Auréliia. Valeu,  
   
 

### A transcrição foi encerrada após 00:41:08

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr