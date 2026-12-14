# ð Observações  

 mai. 26, 2026

## B2B / Novo AutoEquity

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Chinnon Santos](mailto:chinnon.santos@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Paluan Batista Zamproni](mailto:paluan.silva@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Carlos Gabriel Sluzala](mailto:carlos.sluzala@creditas.com) [Reginaldo Luis De Luna Junior](mailto:reginaldo.junior@creditas.com)

Anexos [B2B / Novo AutoEquity](https://calendar.google.com/calendar/event?eid=MGprOTVxMzVxYXVsaTRkZzd1dW5hYmd1OGcgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?usp=drive_web&tab=t.8r0q707aoslx) 

  
  

### Resumo

A reunião alinhou a integração B2B à nova arquitetura e priorizou a migração da API de leads.  
  
**Arquitetura e Fluxos B2B**  
A integração B2B deve utilizar o orquestrador e os passos da Loan Application em vez de acesso direto aos componentes. O fluxo de elegibilidade será substituído pela análise de crédito e política de pré-qualificação.  
  
**Priorização e Backlog Técnico**  
O grupo priorizou a migração da API de leads de Auto Equity e postergou ajustes no portal do parceiro. O backlog deve ser revisado para despriorizar dependências da arquitetura legada.  
  
**Estratégia de Status Macro**  
A implementação de status macro na Loan Application foi aprovada para simplificar a visualização de etapas para parceiros. O foco no terceiro trimestre será o rollout agressivo para leads B2B.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Leonardo Cruz\] Enviar dados volumetria: Compartilhar o percentual de leads provenientes do portal e o volume de originação associado a esses clientes.
  - \[Leonardo Cruz\] Compartilhar contato Vitor: Enviar o identificador do colaborador para viabilizar consultas sobre processos de comissionamento e relatórios de desempenho.
  - \[Aurelio Saraiva\] Validar comunicação marketing: Verificar junto à equipe responsável se o planejamento de comunicações contempla as regras específicas de parcerias.
  - \[Leonardo Cruz\] Projetar Receita: Fazer um recorte na planilha com os dados de leads mensais e criar uma projeção de receita para os leads de originação.
  - \[Ronaldo Dias\] Consultar GT: Verificar com a Tati se já existe pauta para o GT de sexta-feira ou se é possível incluir a discussão sobre o corte de parceiros B2B.
  - \[Aurelio Saraiva\] Discutir Estratégia: Discutir com Lucas a estratégia de médio e longo prazo para os parceiros, focando no corte de parceiros B2B.
  - \[O grupo\] Mapear Eventos: Mapear os eventos da esteira nova com os eventos de web hook que são enviados aos parceiros.
  - \[O grupo\] Realizar Discover: Realizar um discover técnico de integração na próxima semana para definir as adaptações necessárias para o rollout de Q3.
  - \[Leonardo Cruz\] Revisar Backlog: Rever o backlog de B2B para identificar e despriorizar tarefas que dependem da esteira antiga antes do final do ano.
  - \[Leonardo Cruz\] Comunicar Parceiros: Conduzir dinâmicas com o time de parcerias para comunicar as mudanças de processo e a necessidade de adequação dos parceiros.

  
  

### Detalhes

  - **Integração B2B e Nova Arquitetura**: Aurelio Saraiva iniciou a reunião para alinhar o trabalho de integração do B2B com a nova estrutura da plataforma, expressando preocupação de que o processo esteja sendo simplificado demais. Eles explicaram que os componentes de plataforma (como precificação) não devem mais ser acessados diretamente pelo B2B, mas sim através do orquestrador e dos \*steps\* da \*Loan Application\* (LAP), o que implica mudanças técnicas significativas.
  - **Fluxo de Elegibilidade e Simulação**: Chinnon Santos questionou como ficarão as consultas de elegibilidade e simulação na nova estrutura, destacando que hoje a elegibilidade verifica se o CPF do cliente do parceiro possui crédito pré-aprovado e a simulação retorna valores de parcelas e taxas ([00:01:24](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.kqv0o9j8fyhv)). Aurelio Saraiva observou que o conceito de elegibilidade não existe da mesma forma no novo fluxo (\*Low Application\*), que utiliza análise de crédito e a política PQ (\*Pre-Qualification\*) para direcionar o cliente para a esteira nova ou antiga ([00:13:12](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.uw2lf4y3dzrn)).
  - **Processo de Proposta e Criação de Leads**: Chinnon Santos descreveu que, após a simulação, a formalização ocorre com a criação de uma proposta, que gera um \*lead\* na BU (Unidade de Negócio) através do sistema de \*Acquisition\* ([00:04:01](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.mgwxbtthnh19)). Ronaldo Dias e Aurelio Saraiva confirmaram que os dados recebidos para a criação da proposta devem ser os mesmos da jornada padrão, incluindo o valor pretendido pelo cliente ([00:05:10](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.ib9tf1j698og)).
  - **Autenticação e Conflitos de CPF**: Aurelio Saraiva levantou o problema de conflitos quando um CPF de um parceiro B2B já existe na base de dados da Creditas, o que muitas vezes exige autenticação. Chinnon Santos explicou que, se o usuário já possui uma conta, eles recuperam o ID e o direcionam para o login; no caso do PicPay (único parceiro que redireciona para a área logada atualmente), é feito um login transparente ou via \*passwordless\* (token por e-mail) ([00:07:23](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.8fly6x90vspf)).
  - **Experiência do Cliente e Envio de Documentos**: A discussão abordou como o cliente continua a jornada (biometria e documentos) após a criação do \*lead\*. Chinnon Santos detalhou dois fluxos: um manual, onde o analista do parceiro envia documentos por e-mail para o analista da Creditas (que os insere no sistema), e um de autoatendimento, onde o cliente é direcionado para a área logada da Creditas e segue o fluxo padrão ([00:10:36](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.y3m5mv286e31)).
  - **Representatividade do Portal do Parceiro**: Leonardo Cruz apresentou dados dos últimos sete meses mostrando que 97% dos \*leads\* de \*Auto Equity\* vêm via API (719.000 \*leads\*), enquanto apenas cerca de 3% (20.000 \*leads\*) utilizam o Portal do Parceiro ([00:27:47](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.ge7f1mremxo)). Diante do baixo volume de originação financeira desse portal para automóveis (cerca de R$ 1,1 milhão por mês), o grupo decidiu priorizar a migração da API e postergar ajustes complexos no portal para o próximo ano ([00:28:56](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.nlpyt2dqnluh)) ([00:36:45](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.ilo5ds9v5bzw)).
  - **Problemas no Fluxo Manual de Documentos**: Aurelio Saraiva e Leonardo Cruz criticaram o processo atual do portal, onde o consultor do parceiro envia documentos por e-mail para consultores internos da Creditas, que precisam baixá-los e subir manualmente no MDO (\*Middle Office\*) ([00:30:06](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.v6leq6nyla1l)) ([00:32:06](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.4mz2gsvuff5)). Leonardo Cruz mencionou que muitos parceiros sequer sabem que existe uma funcionalidade de envio de documentos no portal e que a meta é mover esse processo para que o cliente realize o envio diretamente via link de autoatendimento ([00:20:32](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.6o8ebfm0u9kw)) ([00:33:15](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.fpego2wx80vh)).
  - **Regras de Comunicação e Marketing**: Leonardo Cruz destacou a complexidade das regras de comunicação, pois cada parceiro tem restrições sobre quando a Creditas pode contatar o cliente ([00:24:33](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.71fgwjjqwrec)). Foi mencionada a necessidade de criar uma base centralizada de \*opt-in/opt-out\* para respeitar essas regras de negócio e evitar incidentes, como o ocorrido com o PicPay, onde comunicações indevidas geraram problemas operacionais ([00:25:24](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.94ldiacx1wll)).
  - **Monitoramento de Comissões**: Ronaldo Dias questionou como os parceiros acompanham os pagamentos. Leonardo Cruz explicou que, para grandes parceiros como PicPay, Serasa e Gringo, o acompanhamento é feito manualmente via planilhas discutidas em reuniões semanais, e não necessariamente através de interfaces do sistema ou do Quicksight ([00:34:05](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.icgkekmqwzgj)).
  - **Mecanismos de Atualização (Webhooks e Eventos)**: Reginaldo Luis De Luna Junior esclareceu que o B2B se atualiza majoritariamente por eventos via \*Webhooks\* enviados aos parceiros, com exceção da consulta de elegibilidade que acessa o \*Core\* ([00:39:30](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.dch53pw00bhw)). Aurelio Saraiva sugeriu que, no futuro, o B2B deveria consultar informações como nome e CPF diretamente da \*Loan Application\* (fonte da verdade) via IDs, em vez de replicar e persistir grandes volumes de dados em tabelas próprias para otimizar a sincronização ([00:40:24](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.p73z0t6w5b4h)) ([00:43:28](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.334m5dmtznmc)).
  - **Mapeamento de Status e Timeline**: Chinnon Santos expressou preocupação de que o mapeamento atual de status prende o B2B ao cenário antigo da BU ([00:46:32](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.mvhud0xx1smo)). Aurelio Saraiva e Leonardo Cruz concordaram que será necessário um trabalho de UX para definir quais novos \*steps\* da LAP são relevantes para o parceiro ver na \*timeline\*, evitando exibir informações sensíveis ou tecnicamente irrelevantes por questões de LGPD ou estratégia comercial ([00:47:45](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.bhrm7ukhthsu)).
  - **Simplificação de Status na LAP**: Renato Filippelli propôs que a LAP ofereça um recurso de "status macro" (ex: pendente cliente ou em análise interna) para que sistemas consumidores não precisem inferir regras complexas a partir de cada \*step\* técnico ([00:49:34](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.xv1uaqj1kro8)). Aurelio Saraiva e Ronaldo Dias concordaram em discutir essa possibilidade para facilitar a exposição de informações para parceiros externos ([00:50:45](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.2m2d90wxz032)).
  - **Cronograma e Priorização do Q3**: Aurelio Saraiva reforçou que o \*rollout\* agressivo (10% a 20%) para todos os \*leads\* B2B deve ocorrer até a metade do terceiro trimestre (Q3) ([00:51:42](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.gxal9fmipjvl)) ([00:57:31](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.qylwplw92iue)). Leonardo Cruz confirmou que o foco total da equipe será adaptar a API para o novo fluxo de \*Auto Equity\*, deixando melhorias de interface de documentos do portal para o produto de \*Home Equity\*, onde o volume manual é maior ([00:56:14](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.cbzpsgcl4kvt)).
  - **Revisão de Backlog e Descarte de Legado**: Aurelio Saraiva alertou que qualquer desenvolvimento atual conectado à esteira antiga pode ser descartado em breve. Eles orientaram Leonardo Cruz a revisar o \*backlog\* de B2B até o final do ano para despriorizar o que depende da arquitetura legada e concentrar esforços na modernização e adaptação à nova esteira ([00:56:14](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.cbzpsgcl4kvt)).
  - **Priorização da Esteira de Alta e Suporte Técnico**: Aurelio Saraiva defendeu o início de uma abordagem mais agressiva para a esteira de "leaders de alta". Leonardo Cruz reforçou que esta é a maior prioridade atual para a equipe de back-end e solicitou o apoio de Chinon Santos, Paulo e Carlos Gabriel Sluzala para definir um norte técnico e estabelecer os prazos necessários para essa adaptação ([00:58:23](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.prsjyx9q6bqj)).
  - **Mapeamento e Planejamento para o Discovery Técnico**: Chinon Santos confirmou que a equipe conseguirá realizar o mapeamento técnico necessário para fundamentar a iniciativa. Aurelio Saraiva sugeriu a realização de uma reunião na próxima semana para discutir o "discovery" técnico, ressaltando que, embora não precise ser um plano 100% refinado, é essencial para alinhar as ideias iniciais ([00:58:23](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.prsjyx9q6bqj)).
  - **Sincronização em Reunião de Alinhamento**: Ronaldo Dias indagou se Leonardo Cruz participará da reunião de alinhamento de sexta-feira, recebendo confirmação positiva. Ronaldo Dias destacou que esse fórum é o momento ideal para sinalizar atualizações, "updates" ou quaisquer desvios de rota, garantindo que todos os envolvidos permaneçam informados sobre o progresso do projeto ([00:58:23](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.prsjyx9q6bqj)).
  - **Encerramento e Próximos Passos**: Aurelio Saraiva finalizou a sessão informando que agendará o próximo encontro para a semana seguinte, mantendo o mesmo horário. O grupo concluiu a reunião com saudações de despedida de Chinnon Santos, Renato Filippelli, Carlos Gabriel Sluzala e Reginaldo Luis De Luna Junior ([00:58:23](https://docs.google.com/document/d/1pdf-hYhF1hbvKP4tjtxfCg8vGvPLkIWpFcc04TTCvDU/edit?ouid=108913238464406425154#heading=h.prsjyx9q6bqj)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8Jh-mcEEvrvewAXUObs-DxIOOAIIigIgABgFCA&detailid=detailed&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 26 de mai. de 2026

## B2B / Novo AutoEquity - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** É, vamos lá. Eu puxei essa esse papo aqui pra gente trocar uma ideia, tá? Eh, eu vi depois no canal ali de B2P eh as estruturas de que  
**Renato Filippelli:** Ja.  
**Aurelio Saraiva:** o Shinon mandou ali, né, alguma alguns pontos, né? Eh, só que assim, eu queria eu queria ver se a gente realmente tá tá alinhado sobre o o realmente o que que precisa ser feito aqui com relação ao B2B, tá? Porque eh o que deu a impressão é que a gente vai conectar com alguns alguns componentes de plataformas ali que vocês precisam em B2B, só que eh eu não sei se tá claro que vocês não se conectam mais esses componentes de plataforma diretamente, sabe? Tipo, vocês não chamam mais price diretamente, vocês não chamam mais uma série de componentes diretamente, né? Ou seja, eu acabo precisando de toda uma interação em volta da longation, inclusive em volta do orquestrador, né? Então, quem decide as próximas etapas, tudo mais, é tudo isso vem através do orquestrador, através de step da Lap, né? Então assim, eu acho que tem eh talvez este eh tem uma várias mudanças ocultas, né, que a gente talvez esteja simplificando num processo de de integração com P2B, né?  
   
 

### 00:01:24

   
**Aurelio Saraiva:** E aí eu queria repassar novamente o modelo técnico pra gente ver aí se a gente discutir e a gente vai interando aqui em cima, né?  
**Chinnon Santos:** Boa.  
**Aurelio Saraiva:** Так.  
**Chinnon Santos:** Ali, Aurélio, eh a gente tem dois pontos ali que é bem crítico em questão de de valores, que um lugar até bate em price direto, outro a gente já tá batendo na bu. Como que ficaria hoje pra gente chamar, por exemplo, elegibilidade, saber se se o o o cliente do parceiro é elegível ali a um pré-aprovado ou não. Aonde a gente teria isso na aplicação do de de do low application? E o outro cenário é para de fato simular, né? na simulação ali, onde a gente pega de fato um valor, parcela, taxa, isso também na LP, esse a gente já tá usando da PU, mas a aonde ficaria essa consulta o na nova estrutura  
**Aurelio Saraiva:** Tá. Deixa eu abrir meu quarinho branco aqui. Só um  
**Renato Filippelli:** Eu não sei, mas eu não,  
**Aurelio Saraiva:** minutinho.  
**Renato Filippelli:** desculpa, peço desculpa que eu não tenho contexto do início da jornada do B2B, então não sei se vale a pena repassar ou depois eu pego com alguém.  
   
 

### 00:02:49

   
**Aurelio Saraiva:** Ah, pode ser. Talvez. É, quer repassar? Acho não, só pra gente garantir que tá todo  
**Chinnon Santos:** É, eu não tenho um desenho aqui,  
**Aurelio Saraiva:** Угу.  
**Chinnon Santos:** Renato, mas para B2B funciona o seguinte, eh, o o parceiro B2B da Acreditas, ele tem a opção de validar se um cliente dele é elegível antes de fazer qualquer coisa aqui na Acredit. Eu tenho, tipo, eu tenho uma base de CPF. Antes de eu simular, criar proposta ou seguir na esteira, eu posso pegar uma base de CPF. o parceiro, né, pode pegar uma base de CPF e bater numa API chamada elegibilidade para que ela já comece a filtrar ali se esse CPF é favorável ou não, se ele tem um um pré-aprovado ou não, qual é as condições desse CPF, que muitas vezes eh para gerar uma simulação ou criar uma proposta, você precisa de muitos dados. Aí só com esse CPF você já faz um filtro ali. Essa é elegibilidade. Se você não quiser usar elegibilidade, já quiser ali já brincar com parcelas, taxas e valores, aí você vai pra p simulação, que a gente chama aqui de offer barra simulation, simulação, né?  
   
 

### 00:04:01

   
**Chinnon Santos:** Simulação e oferta. Nessa você já preenche mais dados, já meio que quase cria uma proposta, mas nela você tem valores de taxa, eh, parcelamento, valor total, máximo que você consegue. É a simulação mesmo. Você pode trocar número de parcela. Essa aí já é já é a simulação, mas ainda não é nada formal. E a proposta aí já é a formalização, que é tipo, beleza, eu quero entrar, eh, eu simulei aqui, gostei, agora vamos criar o lead, vamos avançar ali na esteira da BU, aí a hora que você criar a proposta, só que se criar proposta aí a gente não chama nenhuma operação de de price de porque aí a gente cria o lead e manda pra BU. Aí já é a parte com a BU, né? Quando a gente cria a proposta, é meio que criar o lead, criar  
**Aurelio Saraiva:** E, mas vocês criam o líd com com a com a proposta que o cliente selecionou e os dados o veículo, tudo  
**Chinnon Santos:** É, em alguns casos a gente anexa a oferta,  
**Aurelio Saraiva:** mais.  
**Chinnon Santos:** a simulação que ele selecionou, mas ali não tem garantia de que aquele valor, aquilo lá na proposta pode ser outro, que a prova na proposta pode ser  
   
 

### 00:05:10

   
**Aurelio Saraiva:** Não,  
**Chinnon Santos:** diferente.  
**Aurelio Saraiva:** mas quem devolve o a simulação é parte,  
**Chinnon Santos:** Isso hoje é  
**Aurelio Saraiva:** tá?  
**Renato Filippelli:** E o canal de integração é é um API para parceiro ou é um uma jornada  
**Chinnon Santos:** um apel.  
**Renato Filippelli:** mesmo?  
**Chinnon Santos:** A gente tem hoje o portal do parceiro que também usa B2B API. As informações vem de B2B API e tem o B2BA API que é ali a nossa fronteira, né? nosso BFF ali com sistemas do parceiro. Aí é o Bitb que bate nas internas da  
**Ronaldo Dias:** Mas aí o Bit BPI ele bate para criar o lead,  
**Chinnon Santos:** credito.  
**Ronaldo Dias:** né? Criar proposta, bate só em acquisition ou bate em mais coisas para para popular aqui dentro da da BU  
**Chinnon Santos:** Só acquisition. Ele cria o leading acquisition.  
**Ronaldo Dias:** aí.  
**Chinnon Santos:** Aquisition faz a completude, né? Quando completa, notifica de pelo evento de completude. Au vem e clica o lead. E aí entra na esteira  
**Ronaldo Dias:** Então, acho que do ponto de vista de dados,  
**Chinnon Santos:** da  
**Ronaldo Dias:** eu acho que deve ser o mesmo mesmo conjunto de dados que a gente recebe quando vem do lad paraa criação da  
   
 

### 00:06:16

   
**Chinnon Santos:** Isso, mesma coisa. Isso, mesma coisa.  
**Ronaldo Dias:** proposta.  
**Chinnon Santos:** A diferença do parceiro é que ele tem mais possibilidade um CPF do que o lead Former. O lead Former preencheu, criou o lead, acabou, mandou para PU, acabou. Já no no parceiro, no B2B, ele pode primeiro validar elibilidade do CPF, ele pode simular n vezes se criar nenhum lead, aí sim, na hora que ele cria a proposta quer o criar o lead, aí bate em aquisi lead, notifica pu e segue o mesmo fluxo do  
**Aurelio Saraiva:** Mas,  
**Chinnon Santos:** for  
**Aurelio Saraiva:** mas naquisition. Tem a informação da simulação ali, não me lembro agora se tem. Não tem,  
**Chinnon Santos:** é só link,  
**Ronaldo Dias:** Só o valor,  
**Aurelio Saraiva:** né?  
**Chinnon Santos:** é só link Isso só valor pertendido.  
**Ronaldo Dias:** só o valor pretendido, né? Citado, sei lá.  
**Chinnon Santos:** Por isso é que eu digo que quando ele cria a proposta,  
**Aurelio Saraiva:** Calma.  
**Chinnon Santos:** mesmo que ele anexe ali uma simulação, uma oferta, nada garante que vai ser aquele mesmo parcelamento, aquelas mesmas coisas, né?  
**Aurelio Saraiva:** O que que acontece nesse caso aí quando o CPF já existe na base de dados?  
   
 

### 00:07:23

   
**Aurelio Saraiva:** caso de Bitb.  
**Chinnon Santos:** Quando ele tá dentro de uma esteira rodando,  
**Aurelio Saraiva:** Não,  
**Chinnon Santos:** né?  
**Aurelio Saraiva:** não, não esteira rodando, mas registra usuário, né? Porque hoje eh hoje a gente a Aquisition, né, acaba forçando a criação de um uma conta se o CPF não existir.  
**Chinnon Santos:** Isso,  
**Aurelio Saraiva:** Mas o que acontece é que existe 300 CPF na nossa base de dados já e isso  
**Chinnon Santos:** isso  
**Aurelio Saraiva:** dá choque de conflito e e muitas vezes a pessoa precisa de auticação para passar, fazer algumas coisas. E como é  
**Chinnon Santos:** é no o do parceiro, eh, ele ele passa pelo login. Se ele já tiver account, a gente recupera o ID de account dele em persons e aí a gente direciona ele pro login quando tem  
**Aurelio Saraiva:** que  
**Chinnon Santos:** um fluxo que o lad sai do parceiro e vem pra nossa área logada. Que só tem um parceiro que faz isso hoje, que é o Pckpay, não é regist ou não sei se tem mais, mas que eu sei é só o PicPay que faz isso,  
**Reginaldo Luis De Luna Junior:** Yeah.  
**Chinnon Santos:** que é o que depois que o PckPay cria o o o lead pra gente, ele direciona esse lead pra nossa área logada da Creditos para aproveitar as funcionalidades que a gente tem lá.  
   
 

### 00:08:28

   
**Reginaldo Luis De Luna Junior:** Mhm.  
**Chinnon Santos:** Aí tem duas dois cenários,  
**Reginaldo Luis De Luna Junior:** M.  
**Chinnon Santos:** first account, que aí o cara nunca teve esse a conta com a gente, a gente faz o login transparente, ele já entra logado e a o cliente que já tem já teve lead, já teve algum fluxo com acreditas antes, a gente direciona ele pro login, ele faz aquele password les, né? Recebe o token no e-mail, faz o login e entra na área logada. Esse é o fluxo  
**Renato Filippelli:** Bom, em resumo,  
**Chinnon Santos:** hoje.  
**Renato Filippelli:** eu tô entendendo que ele acaba caindo na jornada que é que a gente criou ali do na da arquitetura, né? Então tem esses passos antes da da parte do B2B que ou é via parceiro ou ele interage, pega algumas informações a mais, mas de fato ele chega a criar um lead como se fosse o cliente entrando na jornada,  
**Chinnon Santos:** Lead normal. Isso como se ele tivesse preenchido o leitorn,  
**Renato Filippelli:** né?  
**Chinnon Santos:** por exemplo. A diferença é que tem um source ali, um atributo chamado source que vem um código do parceiro. M.  
**Renato Filippelli:** Aí só linkando do que a gente tá querendo na nova arquitetura,  
   
 

### 00:09:27

   
**Aurelio Saraiva:** M.  
**Renato Filippelli:** né? Eh, a bifurcação seria bem naquela parte da depois da PQ, né? Ele cai sempre no mesmo cenário. Eu tô entendendo. Esses leads de B2B acabam caindo ali também. Onde é hoje a gente só tá no perfil ouro, mas a gente poderia trazer esses clientes também paraa nova arquitetura.  
**Ronaldo Dias:** É, pelo que eu entendi é esse fluxo mesmo,  
**Aurelio Saraiva:** Entende que sim.  
**Ronaldo Dias:** porque vai ser o evento de acquisition de lead criado. A BU pega esse onboard nesse lead, cria, roda PQ. Aparentemente até aí é tudo igual pra gente não muda tanto.  
**Aurelio Saraiva:** É, eu acho que o que muda, eh,  
**Ronaldo Dias:** Eurка.  
**Aurelio Saraiva:** o que muda aí draticamente é que, eh, não tá claro se quem que completa o restante da esteira, né? Acho que não é o lead de B2B, por exemplo, o próprio cliente ou por exemplo o cara lá no Sera, tá? Eu fui lá no aplicera, fiz um vídeo, uma circulação. Beleza, eu gostei de uma proposta aqui, eu cliquei, eu quero, gostei dessa proposta, ele vai criar um lead de aquisi tá?  
   
 

### 00:10:36

   
**Aurelio Saraiva:** Eh, onde que o cliente consegue? O cliente consegue continuar sozinho, tipo, ele consegue entrar na experiência de acreditas e fazer a biometria, fazer documento, eh, ele recebe um link para isso ou como é que a gente vai faz nesse ponto  
**Chinnon Santos:** Na maioria dos casos,  
**Aurelio Saraiva:** aí?  
**Chinnon Santos:** quando é parceiro, eh, o analista do parceiro é que faz isso pelo portal do parceiro lá ou direto com a comunicação com analista da credita, se envio de documentos por e-mail. Inclusive, a gente tem uma funcionalidade aí que a gente tá priorizando de melhorar essa estrutura de envio de documentação. A maioria dos casos é dessa forma, mas para essas integrações aonde o parceiro direciona o lead dele pra nossa área logada, aí o próprio cliente segue o fluxo como se ele tivesse seguindo no lead,  
**Aurelio Saraiva:** Ah.  
**Chinnon Santos:** envio de documento, segue na esteira, vê o visual, tudo na área logada lá, como se fosse um cliente creditas. Aí tem esses dois fluxos, o que é intermediário pelo analista do parceiro junto com o analista da Creditas, uma troca de informações ali, envio de documento, preenchimento de coisa. Aí eu acho que o analista da Credits, ele preenche isso direto no backoffice da BU, né, se eu não me engano.  
   
 

### 00:11:51

   
**Reginaldo Luis De Luna Junior:** Mhm.  
**Chinnon Santos:** E tem essa questão aonde o é um um autoatendimento, aonde o o lead do do parceiro é direcionado pra nossa área logada e ele segue como se fosse um lead creditos, um cliente creditos padrão. M.  
**Aurelio Saraiva:** Tá, até aqui parece, pelo menos essa parte do serviço parece ainda dentro do nosso fluxo ali, caso de aquisi tudo mais, né? Tem a parte de eligibilidade ali, né? Que esse este esse que vocês consultam eligibilidade ali, você passa só uma lista de CPF, né? Uma é totalmente dependente, né? é uma política totalmente dependente, né? Eh, isso eu acho que talvez continuaria por isolado mesmo. E aí depois é ele faz a simulação,  
**Chinnon Santos:** É,  
**Aurelio Saraiva:** porque ele não tá  
**Chinnon Santos:** nessa Essa de nessa de elegibilidade eh e simulação, era interessante a gente usar o mesmo do que vocês estão usando no perfil ouro, porque nessa de elegibilidade a gente já poderia mostrar parceiro se ele, por exemplo, é o perfil ouro, né, tem a super facilidade ali de andar na esteira mais rápido, já seria um um algo interessante. E na simulação, provavelmente o perfil tem condições melhores, taxas melhores, valores maiores, não sei.  
   
 

### 00:13:12

   
**Chinnon Santos:** Aí também seria interessante a gente estar usando a mesma fonte de informação.  
**Aurelio Saraiva:** é que tecnicamente a gente não tem o conceito de legisibilidade no Lostiro, né? A gente tem o o análise de crédito e a e a gente tem a PQ, né? Mas não tem o conceito necessariamente elegibilidade, né? Ali eh nesse ponto eu acho que essas políticas acabam sendo diferente para BB, né? E porque a gente roda, é, a gente roda ali a a PQ, né, que roda antes da esteira e depois a pré-análise, né?  
**Ronaldo Dias:** É, é meio que um conjunto de políticas, né? é a PQ, a a análise de crédito e uma série de isenções. Se o cliente passa em tudo, ele entra na estena nova. Se ele não passa, ele deriva paraa antiga. Então não tem uma uma regra concentrada que diz que aquele cliente é do nosso perfil ou  
**Aurelio Saraiva:** É, e a questão do do cliente perfil ouro aí,  
**Ronaldo Dias:** não.  
**Aurelio Saraiva:** né, ele é uma eh ele é um filtro de rollout, né, ele não é um filtro importante pra gente, se for pensar em termo de de propagação,  
**Ronaldo Dias:** É.  
**Aurelio Saraiva:** né, É, a gente só tá e usando, a gente só tem umas características de alguns clientes que a gente chama de perfil ouro pro rollout, né?  
   
 

### 00:14:32

   
**Aurelio Saraiva:** Mas na medida que a gente vai adicionando capacidade na esteira, a gente vai removendo esses filtros de de perfil ouro, ou seja, eu não vou aceitar mais só perfil ouro, eu vou aceitar qualquer tipo de perfil. Então, mesmo pro parceiro, né, é irrelevante ele saber se é perfil ouro ou não, né? Eh, até porque talvez isso pode expor regras complexas nossas, né?  
**Ronaldo Dias:** E não, só uma dúvida aqui. Quando você comentou do autoserviço que o cliente pode fazer lá, né, o o que não é via atendimento, né, o cliente mesmo se se autosservindo ali no do parceiro, eh, ele faz isso por dentro do portal ou ele faz isso na nossa jornada padrão web?  
**Chinnon Santos:** na nossa jornada padrão web.  
**Ronaldo Dias:** Ah,  
**Chinnon Santos:** Inclusive,  
**Ronaldo Dias:** então perfeito.  
**Chinnon Santos:** uma vez que o lead foi criado mesmo por B2B e a gente cria o account dele aqui,  
**Ronaldo Dias:** Вот.  
**Chinnon Santos:** se ele por curiosidade acessar sistema da Creditas e tentar preencher um link, a gente vai identificar que ele tem uma conta e ele automaticamente direciona ele pro login. Ele fez o login, ele segue ali, vai mostrar para ele a oferta, né, a proposta, ele pode clicar, avançar ou, né, ele aceitou, tá faltando documentos pendentes, pode enviar por ali também.  
   
 

### 00:15:49

   
**Chinnon Santos:** Então tem toda essa dinâmica também que mesmo ele vindo por B2B, se ele por alguma por algum motivo pro nosso paraa nossa área, ele também se loga e cai na área logada ali para seguir o fluxo normal de cliente. A a diferença do B2B é que a gente só tem umas integrações ali para permitir que o parceiro crie crie simulações e propostas por API e também possa fazer algumas operações no portal de parceiros ali, que é listar as propostas do próprio parceiro, ver alguns status, como é que tá avançando, né, os leads dele. É mais, é nesse sentido, mas criação do lead e avanço posterior é igual. Tanto B2C, B2B é a mesma coisa.  
**Aurelio Saraiva:** Tá. E o fluxo de que é que é manual,  
**Ronaldo Dias:** ب  
**Aurelio Saraiva:** né, que por exemplo tem um assistente lá do lado do parceiro conversando com alguém para fazer ver a backofice, né? Explica um pouquinho mais como é que funciona esse fluxo aí, né? O que que o que que é possível fazer, o que que não é, né?  
**Chinnon Santos:** Deixa eu mostrar aqui como é que é esse portal para vocês terem uma ideia. Esse aqui, ó, é o portal do parceiro.  
   
 

### 00:17:11

   
**Chinnon Santos:** Geralmente e todos os parceiros usam, mas quem faz mais operações manuais aqui é mais parceiro pequeno que tem não tem recursos financeiros suficientes para implementar tudo uma estrutura de aplicações, sistemas de integrações, geralmente, né, eles fazem tudo pelo portal. Aí aqui, por exemplo, eu tenho uma conta de teste que ela tem autorização para criar eh eh trabalhar com produto de imóvel em garantia, financiamento e veículo em garantia. Aqui, por exemplo, são minhas propostas de teste, ó. Aqui mostra o nome do meu cliente, o CPF, a etapa que ele tá na esteira, eh, status e data de criação. Aí eu posso clicar aqui em ver mais detalhes, que que ele fez, simulação. Eh, crio, posso criar uma nova proposta, né? Escolho aqui o produto, fecha com o veículo. Aí preenche como se fosse o leitform mesmo, ó. Mesma coisa, vai avançando nas etapas, virou uma proposta lá e entra na esteira normal da B, como se tivesse criando um lead normal pelo lead form.  
**Aurelio Saraiva:** Tá. E aí você comentou de etapa de documentos, envu documento, que que era que é essa etapa que você citou? Tipo, o parceiro manda o a senh do cliente pra gente vipa e manual.  
   
 

### 00:18:32

   
**Chinnon Santos:** É isso.  
**Aurelio Saraiva:** Que que é o que que  
**Chinnon Santos:** Isso aí hoje, por exemplo, documento se vistoria.  
**Aurelio Saraiva:** faz?  
**Chinnon Santos:** Aí o, eu, por exemplo, se eu fosse um parceiro da Acreditas, eu pegaria todos os dados do meu cliente aqui, foto, CNH, comprovante de GD, tudo. Mandaria por um por e-mail pro analista, pro meu contato aqui executivo da Creditas, né, que ele fica aqui, ó, mandaria para ele, ó, se quer os documentos lá do livest CPF, pá, pá, pá. Aí ele lá, o analista acredita internamente avançar com esses com esses dados, essas informações.  
**Reginaldo Luis De Luna Junior:** Oxe, não, rapidinho.  
**Ronaldo Dias:** Ja.  
**Reginaldo Luis De Luna Junior:** Pelos detalhes da proposta aí, não dá para mandar também o documento.  
**Chinnon Santos:** Aqui eu acho que  
**Reginaldo Luis De Luna Junior:** É, não, né? A gente não chegou a fazer isso,  
**Ronaldo Dias:** Ah, tem ó  
**Reginaldo Luis De Luna Junior:** acho.  
**Chinnon Santos:** até eh até tem uma estrutura, só que eu acho que ela não é utilizada, né, Léo? Você sabe disso?  
**Reginaldo Luis De Luna Junior:** Ah, tá.  
   
 

### 00:19:26

   
**Reginaldo Luis De Luna Junior:** Yeah.  
**Chinnon Santos:** que vai tá até priorizando uma funcionalidade agora de usar o a documentoscopia lá do time de Trush. A gente tem até um papo com eles paraa gente automatizar isso,  
**Leonardo Cruz:** Isso.  
**Chinnon Santos:** que é enviar, fazer uma análise automatizada de IA para categorizar a qualidade do documento, o tipo do documento. E isso tá tá integrado ali com a esteira da vi, mas é tá em estudo ainda.  
**Ronaldo Dias:** Isso para alto, né?  
**Reginaldo Luis De Luna Junior:** Beleza.  
**Ronaldo Dias:** Porque para home eu acho que tinha como enviar documento.  
**Chinnon Santos:** Isso é aqui, ó. Aqui tem, ó, na verdade, faz um envio aqui. Isso aqui eu nem  
**Reginaldo Luis De Luna Junior:** É,  
**Chinnon Santos:** sabia.  
**Reginaldo Luis De Luna Junior:** então eu lembrava que a a Inala tinha feito isso, por isso que eu perguntei. envia,  
**Chinnon Santos:** Hum.  
**Reginaldo Luis De Luna Junior:** a gente fez um estudo sobre esse envio,  
**Chinnon Santos:** Aí.  
**Reginaldo Luis De Luna Junior:** aí envia para Auto e para Home também. A gente até levantou como que tava sendo agrupado isso lá no middle Office, né, que é uma problemática porque a gente enviava e eu desagrupado e agora eles vai nos grupos certinhos de documentos lá da ficha do lead, né?  
   
 

### 00:20:32

   
**Chinnon Santos:** que é essa PI documentos, né? Tá aqui pro parceiro.  
**Reginaldo Luis De Luna Junior:** Isso.  
**Leonardo Cruz:** A gente tem essa feature,  
**Aurelio Saraiva:** M.  
**Leonardo Cruz:** mas os parceiros não usam.  
**Reginaldo Luis De Luna Junior:** Aham.  
**Leonardo Cruz:** No fim do dia eles mandam por e-mail e os consultores adicionam direto no no MDO.  
**Reginaldo Luis De Luna Junior:** Угуm.  
**Leonardo Cruz:** Consultor Creditas, né? Adicionam direto no MDO. É mais um exemplo da que a gente conversou ontem de feature que existe, mas o parceiro nem sabe que existe. A gente lançou, mas não explicou como funcionava.  
**Aurelio Saraiva:** Uhum.  
**Leonardo Cruz:** Mas se isso daí for melhor, também é uma coisa que a gente pode correr com eles para eles fazerem.  
**Aurelio Saraiva:** Tá. Uma dúvida. Eh, qual que é a situação que a pessoa manda o documento pelo cliente aí? Sabe por que que o parceiro não manda o link da Creditas e o cliente se resolve sozinho?  
**Leonardo Cruz:** Porque não é o cliente que resolve. Quem resolve aqui é o consultor do parceiro. E na pior das hipóteses, o consultor do parceiro manda pro consultor creditas e o consultor acredita sobe o documento.  
   
 

### 00:21:25

   
**Aurelio Saraiva:** Não, mas eh existe alguma restrição do tipo do parceiro deles de mandar o link  
**Ronaldo Dias:** Eh,  
**Aurelio Saraiva:** da, por exemplo,  
**Ronaldo Dias:** que  
**Aurelio Saraiva:** mandar um SMS com o link da proposta e a pessoa acessar e ela mesmo mandar o documento dela por si só?  
**Ronaldo Dias:** aqui é minha minha visão comercial, tá, Aurélio? Eh, do que eu já tive de contato ou vi um pouquinho. Eh, o parceiro ele cota em vários players. Eh, e aí ele aí vai um pouco da índole de cada parceiro, né? Mas eh ele não necessariamente abre pro cliente tudo que ele pegou de oferta. Ele faz um mix da melhor condição pro cliente barra para ele. Então às vezes, sei lá, acreditas tá com algum incentivo, alguma coisa que favoreça ele a fechar mais aqui, ele vai priorizar mostrar ofertas da Creditas. Sei lá, um outro player tá com uma meta de que fechou cinco contratos no mês,  
**Aurelio Saraiva:** Угу.  
**Ronaldo Dias:** ganhou uma viagem para Disney, ele vai priorizar outro contato, ainda que as condições não sejam as melhores. Então, pro parceiro, nem sempre ele vai querer mostrar o tudo onde ele tá cotando pro cliente. Experiência de home, porque eu já ouvi isso pouco pessoal falando isso lá.  
   
 

### 00:22:37

   
**Ronaldo Dias:** Não sei se para alto é igual, mas imagino que deve ser.  
**Aurelio Saraiva:** Так. Eh, qual que é o perceitual desse tipo de lead versus o que a gente manda o link? A gente tem essa essa informação, Léo?  
**Leonardo Cruz:** em parceiros.  
**Aurelio Saraiva:** Isso. E em parceria, sabe qual é o percentual de pessoas que eh leades, né, que do total de leades que chega BB, né, eh que eles fazem esse processo aí, manda manda o PDF, manda todos os documentos por e-mail para fazer esse processo  
**Leonardo Cruz:** Quase auto quase nada, porque quase todos os clientes de auto são via API,  
**Aurelio Saraiva:** mais.  
**Leonardo Cruz:** mas home é investimente proporcional. home. Quase todos fazem esse e alto não.  
**Aurelio Saraiva:** Tá auto. Ah, tá. Mas beleza. Eh, home,  
**Leonardo Cruz:** Alta via  
**Aurelio Saraiva:** vamos tirar home de fora. Isso, home. Vamos,  
**Leonardo Cruz:** API.  
**Aurelio Saraiva:** vamos tirar home de fora que a gente home por enquanto não funciona ainda na nova arquitetura.  
**Leonardo Cruz:** É,  
**Aurelio Saraiva:** Então, alto não tem quase  
**Leonardo Cruz:** eu acho que é uns são uns 5% dos leads de auto que de parceiros que passam  
   
 

### 00:23:34

   
**Aurelio Saraiva:** nada,  
**Leonardo Cruz:** pelo portal. São só os parceiros que não têm consultorno, são os parceiros menores que não estão integrados na PI.  
**Aurelio Saraiva:** tá? Então é bem cor é bem corne 15,  
**Leonardo Cruz:** Mas é um volume muito baixo.  
**Ronaldo Dias:** Да.  
**Aurelio Saraiva:** então, né?  
**Leonardo Cruz:** Ó, deixa eu até pegar aqui. Eu tenho esse número. Deixa eu só lembrar onde eu apresentei. Eu mandei para Tat. Eu tenho esse número.  
**Aurelio Saraiva:** Não,  
**Leonardo Cruz:** Mas pode eu já eu pego já.  
**Aurelio Saraiva:** não, tranquilo.  
**Ronaldo Dias:** É porque eu  
**Aurelio Saraiva:** Poder mandar esse perceitual e até também qual é o volume de originação que esses clientes fazem  
**Leonardo Cruz:** Ó, deixa eu então mostrar aqui, ó.  
**Aurelio Saraiva:** também.  
**Leonardo Cruz:** Eu lembrei onde tá tava na apresentação que a gente fez sexta passada, sexta retrasada  
**Chinnon Santos:** É, tem um ponto também, Aurélio, que a maioria dos parceiros não gosta, que acredita, se comunique com o cliente dele, muito pelo oalto explicou um pouco e outra pelo caso dele, depois que tá tudo pronto ali, é só assinar o contrato. Aí é a hora que o parceiro vai envolver o cliente.  
   
 

### 00:24:33

   
**Chinnon Santos:** Ele, ó, tem uma proposta bacana aqui para você, o valor é Xudo, mas já tá tudo pronto. Então, é o cliente assinar o contrato mesmo e pegar a grana.  
**Leonardo Cruz:** aqui.  
**Chinnon Santos:** Aí até essa parte ele não quer saber nem quer tá simulando com a gente aqui, sabe? Mas ele tem todos os dados do cliente dele para poder enviar,  
**Aurelio Saraiva:** Isso. Mas, mas esse é o 5%,  
**Chinnon Santos:** sabe?  
**Aurelio Saraiva:** né? Mas esse é o 5% que o Leo comentou,  
**Chinnon Santos:** É, é isso.  
**Leonardo Cruz:** Ah.  
**Chinnon Santos:** E e tem os grandes também,  
**Aurelio Saraiva:** né?  
**Chinnon Santos:** eu acho que não sei, foi o BTG, Léo, que falou que não queria receber nenhuma comunicação da créditos clientes.  
**Leonardo Cruz:** Quase todos,  
**Chinnon Santos:** Tem muito líos  
**Leonardo Cruz:** cada parceiro tem uma regra de comunicação. Então, tipo, tem parceiro que a gente só pode contatar depois se tiver contrato fechado.  
**Chinnon Santos:** grande.  
**Leonardo Cruz:** Tem parceiro que se for, teve um lead antes nosso e depois deles,  
**Chinnon Santos:** Isso.  
**Leonardo Cruz:** a gente pode contatar desde o começo. tem muitas regras de de  
**Ronaldo Dias:** Mas a gente contata desse jeito porque em Home é suprimido.  
   
 

### 00:25:24

   
**Leonardo Cruz:** parceiro.  
**Ronaldo Dias:** Se é B2B não manda nenhuma comunicação. É até legal saber  
**Leonardo Cruz:** Sim, a gente comunica porque se ele é um lead de parceiro,  
**Ronaldo Dias:** isso.  
**Leonardo Cruz:** mas antes ele foi um lead creditas, a gente pode comunicar. Se ele é um lead que é o primeiro lead dele e é de parceiro, a gente não pode comunicar. Até a gente tá discutindo uma questão mais complexa, que é a gente mandou uma comunicação pro PicPay quando não deveria mandar, só que era uma era uma gerente super sior lá que tava testando o fluxo, deu um bo enorme. Agora a gente tá com um projeto gigante de opin e aí a gente vai ter que implementar todas as regras nessa base de opte.  
**Aurelio Saraiva:** Дай.  
**Leonardo Cruz:** E cada parceiro, até o time de parcerias, tipo, cada parceiro tem um tipo de direcional. Então aqui também tem, sei lá, se isso aqui não não conversa com o que a gente tá fazendo, mas a gente vai ter que fazer um desenvolvimento de uma grande base creditas de OPT inim para controlar com essas regras de negócio quem eu posso falar e quem eu não posso.  
**Aurelio Saraiva:** Tá? É, esse é um ponto de atenção que a gente precisa aí, Ronaldo, pra gente propagar corretamente, né?  
**Ronaldo Dias:** Eh  
   
 

### 00:26:41

   
**Aurelio Saraiva:** E e a gente tem que dar uma olhada depois com o time de marketing ali, se eles estão, por exemplo, todo aquele planejamento que eles estavam fazendo com relação à comunicação, né? Todas elas estão prevendo parcerias também,  
**Leonardo Cruz:** Aham.  
**Aurelio Saraiva:** né? Não, olhando todas essas regras aqui,  
**Leonardo Cruz:** Eu acho que não tão e eu acho que eles têm  
**Aurelio Saraiva:** não sei se ficou claro lá esses pontos, né?  
**Leonardo Cruz:** bem pouco controle sobre essas regras, porque não é a primeira, não é a segunda, não é a terceira vez que dá esse problema. Meio que eles comunicam e vê o que acontece.  
**Aurelio Saraiva:** Угуm.  
**Leonardo Cruz:** Na maioria das vezes não dá problema, mas algumas vezes como o BTG já deu, como o PicPay deu ágo, eles comunicam mesmo sem poder.  
**Ronaldo Dias:** Boa. E pessoal, só um outro ponto também de dúvida enquanto o Léo procura o arquivo ali,  
**Leonardo Cruz:** Poder.  
**Ronaldo Dias:** eh, relacionada à comissão, vocês têm domínio de como que é feito esse processo que hoje imagino que deve ter algum relatório que eu não sei nem se a gente expõe via alguma interface pro pro parceiro ou se,  
**Aurelio Saraiva:** Ja.  
**Ronaldo Dias:** sei lá, mandamos por e-mail mesmo, alguém fim do mês, mês de mês, sei lá, gera esse em algum lugar e manda para ele para ele saber o quanto ele vai receber,  
   
 

### 00:27:47

   
**Leonardo Cruz:** Eu  
**Ronaldo Dias:** porque vai mudar a fonte de dado aqui, né? Acho que imagino que antes o pessoal devia consultar isso no core, os clientes fechados e agora vai passar a consultar numa outra estrutura.  
**Leonardo Cruz:** achei  
**Aurelio Saraiva:** É até um ponto, até um ponto importante, porque hoje eles vinculam viaism,  
**Leonardo Cruz:** aqui.  
**Aurelio Saraiva:** né? E na verdade eles precisam do da LAP, né? Não, de aquisition,  
**Ronaldo Dias:** É.  
**Aurelio Saraiva:** né?  
**Leonardo Cruz:** Ó, aqui são os dados dos últimos seis meses, né? Então, leads de autoecity via API foram 719.000, lead via portal do parceiro 20.000. Então, dá mais ou menos pra gente ter a proporção. E via link tá guiado, que é o que já pode rodar agora, foram 1591. Esse aqui a gente já pode rodar agora porque ele passa pelo pelo leitad formagado que normalmente é vivo o 99 tec,  
**Aurelio Saraiva:** Uhum. Tem o portal do parceiro,  
**Leonardo Cruz:** mas essa é a proporção assim.  
**Aurelio Saraiva:** mas ali. Volta no passeiro  
**Leonardo Cruz:** É, são 20.000, 1000. Então vai fazer  
   
 

### 00:28:56

   
**Chinnon Santos:** Mas a dúvida desses,  
**Aurelio Saraiva:** ali.  
**Chinnon Santos:** Léo, é a origem desses dados.  
**Leonardo Cruz:** Угу.  
**Chinnon Santos:** Se a gente, aonde que a gente tá linkando o link criado aqui com a proposta aprovada, esse contrato assinado.  
**Ronaldo Dias:** Não,  
**Chinnon Santos:** Т.  
**Ronaldo Dias:** mas são são duas dúvidas. Acho que essa é importante também, porque o portal do parceiro parece ser bastante complexo ser adaptado pra nova esteira. Então, até num recorte inicial de valor, a gente vai ter que priorizar a PI,  
**Leonardo Cruz:** Ja.  
**Ronaldo Dias:** que parece tá muito mais na cara do gol, do que de fato botar uma energia no portal. O portal até uma discussão mais ampla se a gente deveria ter suporte  
**Leonardo Cruz:** É,  
**Ronaldo Dias:** nele, se vale esse esforço todo, sabe? Eu acho que aqui ou talvez uma versão mais simplificada, sabe?  
**Leonardo Cruz:** em 97%,  
**Aurelio Saraiva:** É, esse é o Não,  
**Leonardo Cruz:** perdão,  
**Aurelio Saraiva:** não pode completar aí.  
**Leonardo Cruz:** 97% de dos leads B2B de auto equity é via PI.  
**Aurelio Saraiva:** Угуm.  
**Leonardo Cruz:** Se a gente tem a meta lá de 90% até o fim do ano, se a gente não migrasse o portal até o fim do ano, se a gente decidisse que é uma coisa pra gente ver o ano que vem, a gente ainda conseguiria chegar nessa meta dos 90%.  
   
 

### 00:30:06

   
**Leonardo Cruz:** Então eu eu concordo com o Ronaldo, o foco tem que ser na B2BI, mas a gente não pode ignorar o portal do parceiro porque ainda tem muita tem alguns parceiros que precisam dele para para originar, mas para mim faz sentido essa essa dinâmica que o que o Analdo comentou, focar onde é mais simples e a gente reporta que pela complexidade Portal do parceiro não é a prioridade. Agora eu vou mandar até aqui a planilha para você.  
**Aurelio Saraiva:** Uhum. É, não legal. Era justamente por isso que eu tinha perguntado qual que era a representatividade, né? Porque me parece que 5% é um corner, né? do processo, né? Eh, e que a gente precisa estudar, né? Porque ali eu teria que criar uma um uma esteira praticamente 100% manual, né? Praticamente ali. Eh, e eu não sei se é o que a gente quer, né? E e não e não só isso, né? É um processo meio meio burro, né? do tipo, o consultor manda o o consultor do cliente manda o e-mail pro para um consultor interno que copia o documento, joga no MDO, que faz a análise,  
   
 

### 00:31:09

   
**Leonardo Cruz:** Ah.  
**Aurelio Saraiva:** né? Tipo, por que que eles não fazem isso eh direito dentro do portal, né? Eh, diretamente já direto no ponto e e o consultor interno nosso só acompanha o processo, né? Então tem alguns pontos aí pra gente explorar, né, de mudança, tá? Mas eu eu não colocaria energia nessa nesses 3% nesse início, né? Só no B2B. E até a gente ver, né, o quanto que isso vale a pena. Vai chegar no final, talvez. Era, sei lá, tem 5% aqui. Qual volume de originação? 5 milhões por mês. 5 milhões. f\*\*\*-se. Vamos.  
**Ronaldo Dias:** É,  
**Aurelio Saraiva:** Tchau, parceiros.  
**Ronaldo Dias:** e assim se não significa não significa que a gente vai perder.  
**Aurelio Saraiva:** Muito bom trabalhar com vocês.  
**Ronaldo Dias:** Às vezes é orientar que agora para esse público aí tem que ir pelo pelo alosserviço  
**Leonardo Cruz:** Mas sendo honesto, gente, o jeito que a gente faz hoje no portal do parceiro é ele é mais piora  
   
 

### 00:32:06

   
**Ronaldo Dias:** aí.  
**Leonardo Cruz:** a nossa relação com os parceiros do que a melhora, porque a pessoa manda e-mail para pro time de parcerias aqui da Creditas, essa pessoa vai receber 100 e-mails até ela pegar pegar os 100 e-mails, baixar um por um documento, subir no MDO, aí a esteira rodar, atualizar o link, atualizar as informações dentro do portal do parceiro. O parceiro que não acreditas, ele não olha o portal do parceiro, aí ele vai mandar mensagem pro time de parcerias para ver como que é o status do lead. Hoje por todo parceiro é mais um problema do que uma solução. Aqui se a gente vai para uma linha dessa, tipo, ó, quem tem que tem que enviar é o cliente e o parceiro só entra no portal para acompanhar status, tipo, acho que é o sonho da vida deles, assim, tipo, não fazer nada no portal.  
**Aurelio Saraiva:** Uhum.  
**Leonardo Cruz:** O portal é só para entrar e ter as informações que precisa.  
**Aurelio Saraiva:** Só para ver a comissão.  
**Leonardo Cruz:** Mas aí só para ver,  
**Aurelio Saraiva:** Só para ver comissão e  
**Ronaldo Dias:** Eh,  
**Leonardo Cruz:** é a status aonde travou, porque travou para ele poder falar pro cliente,  
**Aurelio Saraiva:** status.  
**Leonardo Cruz:** cliente entra aqui e manda esse documento porque você mandou errado.  
   
 

### 00:33:15

   
**Leonardo Cruz:** É, é isso que o parceiro precisa saber. Tipo, o parceiro não quer ficar mandando documento porque isso dá mais trabalho para ele. Então, se a gente tiver alguma solução,  
**Aurelio Saraiva:** É mais fácil para ele mandar mandar o e-mail, na verdade, né?  
**Leonardo Cruz:** é sempre mais fácil ele mandar o e-mail e alguém fazer por ele, porque eles não entendem. Eu acho que a maioria, a gente fez entrevista com mais de 10 parceiros,  
**Aurelio Saraiva:** Так.  
**Leonardo Cruz:** nenhum sabia que tinha esse negócio de enviar documento. Tanto que eu não sabia também, porque eu descobri o portal do parceiro há pouco tempo. Eu descobri enquanto conversava com eles. Eu nem sabia que tinha essa feature de enviar o documento. Então eles nem sabem que tem. Às vezes eles já podiam estar fazendo.  
**Aurelio Saraiva:** Угу.  
**Leonardo Cruz:** Então acho que o portal do parceiro não é tão  
**Ronaldo Dias:** E tinha uma época, tinha uma época que não era integrado.  
**Leonardo Cruz:** crítico.  
**Ronaldo Dias:** Tinha uma época que ou não integrava muito bem. Alguma coisa que vocês explicaram, porque eu lembro que o cliente era enviado os documentos para home, né? Era enviado os documentos, mas o processo não avançava porque não tava classificado ou não vinha pro pro core, né?  
   
 

### 00:34:05

   
**Ronaldo Dias:** pro Homecore. Então acho que esse ajuste eu lembro que foi relativamente recente, por isso que eu lembro, eu falei: "Pô, não, mas eu lembro que tinha essa feature que eu lembro de ver uma mensagem no releases dessa evolução do do time de B2B, eh, garantindo essa sincronia ali, sabe?  
**Leonardo Cruz:** Uhum.  
**Ronaldo Dias:** Mas e Léo, você sabe essa parte de comissionamento, como que é feito? Se é pelo portal, se é algum relatório que a gente envia?  
**Leonardo Cruz:** Ó, o que eu acompanho é o Víor, que ele ele tem PicPay, gringo, que são os parceiros que originam hoje a Picpay Gringo Serasa. E ele faz um acompanhamento numa planilha que ele semanalmente mostra pro parceiro. É porque como eles são os parceiros maiores, eles têm essa dinâmica.  
**Ronaldo Dias:** Так.  
**Leonardo Cruz:** Então, PicPay, Serasa e Gringo e Sem Parar, que é o mesmo grupo,  
**Aurelio Saraiva:** Угуm.  
**Leonardo Cruz:** ele tem uma reunião semanal onde ele mostra os resultados, discute resultado. Mas eu acho que o parceiro também tem acesso a essa planilha, mas eu acho que é a planilha, porque o parceiro sempre sabe, o parceiro tá sempre cobrando. Ah, não bateu a meta do dia anterior, mas é uma planilha, eu acho que eles não olham nada.  
   
 

### 00:35:12

   
**Aurelio Saraiva:** Quem que é? Quem que é a pessoa? Você falou,  
**Leonardo Cruz:** É o Vor. Isso,  
**Ronaldo Dias:** É Vítor do Víor.  
**Leonardo Cruz:** o Vittor.  
**Aurelio Saraiva:** Vitor,  
**Leonardo Cruz:** Víor.  
**Ronaldo Dias:** O quê?  
**Leonardo Cruz:** Pera aí. Mariele. Marliele. Ah, deixa eu mandar  
**Aurelio Saraiva:** não. Legal isso.  
**Leonardo Cruz:** aqui.  
**Aurelio Saraiva:** Mandar aí o arro dele também aí. Aí a gente dá um ping nele para só para entender um pouquinho mais se a gente tem  
**Leonardo Cruz:** Ah, porque sempre que eu que eu pergunto para ele, ele mostra a planilha.  
**Aurelio Saraiva:** tudo,  
**Leonardo Cruz:** Ele não olha nem no Quicks, ele olha numa planilha que ele tem, apesar de ter no Quicks também, né, essa  
**Aurelio Saraiva:** tá? Outra coisa rapidinho, eh,  
**Leonardo Cruz:** informação.  
**Aurelio Saraiva:** voltar no ponto ali do recorte, né, desses 3% aí que vai via portal, né? Eh, você falou que tem 20.000 leades que chega via portal, né?  
**Leonardo Cruz:** Isso é 20.000 nos últimos 7  
   
 

### 00:35:53

   
**Aurelio Saraiva:** Eh, há um volume bem alto aí, né? Mas eh, tipo, a gente não recebe 20.000,  
**Leonardo Cruz:** meses.  
**Aurelio Saraiva:** meio de documento,  
**Leonardo Cruz:** Eh,  
**Aurelio Saraiva:** né?  
**Leonardo Cruz:** são mais ou menos 2800 leads por mês no portal do parceiro para o Tut. É que aqueles 20.000 Aqueles 20.000 era em 7 meses e e a maioria manda o documento.  
**Aurelio Saraiva:** Que manda ah em s meses, tá? 2000 lips,  
**Leonardo Cruz:** É, é isso.  
**Aurelio Saraiva:** ó. Ah, tá. Então, se puder fazer um recorte ali naquela na planilha ali,  
**Leonardo Cruz:** 2800  
**Aurelio Saraiva:** né, desse tipo mensal, né, e se você tiver então uma só uma uma ideia aí de projeção de valores,  
**Leonardo Cruz:** passo.  
**Aurelio Saraiva:** quanto que isso aí gera de receita por mês para acreditas, né, de originação.  
**Leonardo Cruz:** Faço agora.  
**Aurelio Saraiva:** E e aí mais um, se aí se você tiver, não sei se vocês vão ter, é que qual que é a quebra, né? pessoas que geraram um lead versus o consultor interno recebeu um e-mail com os documentos,  
   
 

### 00:36:45

   
**Leonardo Cruz:** Tá. Isso eu preciso  
**Aurelio Saraiva:** tá? Ou seja, né? Ou seja, eu tenho 2.000 leades ali, né? Mas teoricamente só 500 foram pra frente e recebeu 500 e-mailos  
**Leonardo Cruz:** procurar.  
**Aurelio Saraiva:** de de documentos só, porque imagina, p\*\*\*\*, 2000, e-mail por mês ali, né? Eh, com documento é bastante coisa, né?  
**Leonardo Cruz:** Não,  
**Aurelio Saraiva:** Mas imagino que tem tem um corte  
**Leonardo Cruz:** ele é sim. E mas eles estão extremamente sobrecarregados. Eu não duvido que eles estejam fazendo isso.  
**Aurelio Saraiva:** grande.  
**Leonardo Cruz:** Ó, eu fiz aqui, ó, a média mensal de lead. é 287 nos últimos 7 meses e a média de originação é 1.1461.000. Então é pouco.  
**Aurelio Saraiva:** É, é muito, é muito pouco.  
**Leonardo Cruz:** É,  
**Aurelio Saraiva:** Hoje não vale,  
**Leonardo Cruz:** só para vocês terem noção,  
**Aurelio Saraiva:** não vale, não vale ler o esforço de  
**Leonardo Cruz:** ó, PicPay, só PicPay sozinho origina 24,  
   
 

### 00:37:32

   
**Aurelio Saraiva:** fazer.  
**Leonardo Cruz:** 25 milhões por mês. Só PicPay. Então, é, e é um parceiro pequeno de API, o portal do parceiro não é desprezível, que é um, enfim, é 1 milhão e meio, mas não é algo que a gente deveria,  
**Aurelio Saraiva:** Uhum.  
**Leonardo Cruz:** acho que a gente tá gastando mais energia aqui do que do que vale mesmo, mas a gente tem,  
**Aurelio Saraiva:** Sim.  
**Leonardo Cruz:** a gente tem que arrumar,  
**Aurelio Saraiva:** Eh,  
**Leonardo Cruz:** a gente não pode deixar  
**Aurelio Saraiva:** não, tranquilo. Eu acho que esse é um ponto pra gente conversar ali com o Ronaldo,  
**Leonardo Cruz:** Ah.  
**Aurelio Saraiva:** com Lucas também, né,  
**Ronaldo Dias:** Isso.  
**Aurelio Saraiva:** nas priorizações, até para eles, para ele e o Fábio, cara, ele pensar o que que que a gente vai querer fazer com isso, né? você tem alguma estratégia em mente de médio e longo prazo para esses para esses parceiros, né? Ou se tá ali só porque é conveniente hoje, né? Porque às vezes o custo de implementar não manter esse cliente não é tão factível,  
**Ronaldo Dias:** Exato.  
**Aurelio Saraiva:** né?  
**Ronaldo Dias:** Vou ver com a Tati se já tem pauta pro GT de sexta.  
   
 

### 00:38:32

   
**Ronaldo Dias:** Eh, ou se dá pra gente encaixar essa pauta. Qualquer coisa a gente já leva lá esse tema e a  
**Aurelio Saraiva:** Tá. É, eu eu deix eu deixaria para depois, tá? Renaldo, eu só eu só eu só levaria pro GT o corte que a gente vai fazer de IPI,  
**Ronaldo Dias:** Tá  
**Aurelio Saraiva:** né? Eh, o perce o percentual ali de parceiros que a gente não vai atacar nesse momento.  
**Ronaldo Dias:** beleza.  
**Aurelio Saraiva:** E aí, eh, e aí eu eu só levaria esse tema do do Lucas com o Lucas, né, em um papo específico pra gente discutir isso aí, não pro GT, talvez,  
**Ronaldo Dias:** Muita gente, né?  
**Aurelio Saraiva:** mas é, eu acho que muita gente não vai não mostro lugar, mas eu levaria o corte que a gente vai fazer de B2B, tá? Isso eu acho que faz sentido.  
**Ronaldo Dias:** Boa, boa. E galera, outra, uma outra dúvida rápida aqui. Eh, B2B se atualiza só por eventos, no caso de de acompanhamento de status ali, falando de API mesmo, tá? Não, num portal agora, eh, só por eventos. Eu sei que tem eventos lá, ou também consulta de formativa, alguma coisa no core, alguma coisa assim.  
   
 

### 00:39:30

   
**Ronaldo Dias:** Vocês sabem?  
**Chinnon Santos:** É, tem estrutura de web hooks, né? Essa parte aí.  
**Reginaldo Luis De Luna Junior:** Tem é a estrutura de Hooks, ela também é por evento.  
**Ronaldo Dias:** Tá.  
**Reginaldo Luis De Luna Junior:** A única coisa que ele faz uma consulta ativa de fato é o de elegibilidade, né? Que aí ele pega, faz uma consulta, se eu não me engano, no core, eh, para verificar se ele tem lá o lead ativo, tal, para aquele CPF email.  
**Ronaldo Dias:** É o Active Lead.  
**Reginaldo Luis De Luna Junior:** Isso aí, todo o resto é por evento, assim, as políticas, é recebimento de crédito de análises, é créditate, PQ, essas coisas, é tudo por evento. E o Web Hook também. M.  
**Ronaldo Dias:** Boa. A isso  
**Chinnon Santos:** Aí era aquela parte do mapeamento de estatus que a gente tava discutindo lá na trave lá de que  
**Ronaldo Dias:** facilita.  
**Aurelio Saraiva:** Tá.  
**Chinnon Santos:** quais status mudas, quais os eventos que é um dis que foi um evento novo. A gente tem que mapear esse evento.  
**Aurelio Saraiva:** Tá. Mas assim, mas o web hook é interno ou web hook externo?  
   
 

### 00:40:24

   
**Reginaldo Luis De Luna Junior:** N  
**Aurelio Saraiva:** Web hook pro parceiro ou é o web hook pra gente salvar no nosso banco de dados de  
**Reginaldo Luis De Luna Junior:** é para o parceiro.  
**Aurelio Saraiva:** B2P?  
**Chinnon Santos:** Паси.  
**Reginaldo Luis De Luna Junior:** No.  
**Aurelio Saraiva:** Ah, tá.  
**Reginaldo Luis De Luna Junior:** Yeah.  
**Aurelio Saraiva:** Então é notificação do parceiro,  
**Chinnon Santos:** Yeah.  
**Aurelio Saraiva:** tá? Então, teoricamente eh se for pensar o vocês vão escutar o os eventos da LAP, né, da Long Application, des steps, né, com a com as ações. Vocês vão traduzir isso para pro os eventos de web hook que os parceiros já compreendem, né? E vocês vão disparar o web hook. Na verdade não é uma replicação interna da baseada de vocês,  
**Chinnon Santos:** É exatamente isso que você falou.  
**Aurelio Saraiva:** tá? Ah, tá legal.  
**Chinnon Santos:** A gente  
**Aurelio Saraiva:** É que eu inicialmente eu tava achando até que era, a gente tava usando o web hook para fazer comunicação interna, né? Tá? E aí dentro de B2B, eh, o quanto que vocês t de banco de dados salvando, replicando informação, tá?  
   
 

### 00:41:23

   
**Aurelio Saraiva:** Por que que eu pergunto isso, né? Porque seria interessante eh a gente ver a possibilidade, né, de tudo que eu tô mostrando no portal na hora que eu tô exibindo ou até IPI de consultar informação do lead, né, tudo isso aí seja consultado diretamente da da Long Application, né, que é a fonte da verdade, né? E aí isso seria um ponto interessante, né? Porque evitar ter que sincronizar dados, né, parece pior, né?  
**Chinnon Santos:** Boa. Eu eu gosto dessa dinâmica aí. Eu sempre acho melhor eh expor as informações diretas da fonte.  
**Aurelio Saraiva:** Mas hoje como é que  
**Chinnon Santos:** Hoje a gente persiste persiste esses estados,  
**Aurelio Saraiva:** tá?  
**Chinnon Santos:** correto?  
**Reginaldo Luis De Luna Junior:** persiste, a gente persiste a tabela de propôo,  
**Chinnon Santos:** Tem  
**Reginaldo Luis De Luna Junior:** né? A gente persiste bastante informação lá. Bower, não, Bower não, desculpa, colateral persiste alguns dados eh gerais ali. Eh, aí o que a gente pega de informação do Acquisition, a gente tem o Acquisition ID, né, o application ID também para pegar essas informações e fazer essas referências.  
   
 

### 00:42:32

   
**Reginaldo Luis De Luna Junior:** E também tem algumas algumas persistência de dados dentro da tabela de ofertas que seria das simulações, né? Que aí a gente tem também, se eu não me engano, borower, collateral e aí os dados para pra gente fazer para criar essa  
**Aurelio Saraiva:** Угуm.  
**Reginaldo Luis De Luna Junior:** proposta. Eu não sei se era esse esse tipo de replicação que você estava perguntando ou se era mais algum outro tipo.  
**Aurelio Saraiva:** É, não é tipo replicação assim, né?  
**Reginaldo Luis De Luna Junior:** Uhum.  
**Aurelio Saraiva:** Que eu acho que tipo porque dados de colátero tá em asset,  
**Ronaldo Dias:** Так.  
**Aurelio Saraiva:** dado de person tá em pers, né?  
**Reginaldo Luis De Luna Junior:** Uhum.  
**Aurelio Saraiva:** Status price tá em price e licate, né?  
**Reginaldo Luis De Luna Junior:** Ah, sim.  
**Aurelio Saraiva:** Teoricamente,  
**Reginaldo Luis De Luna Junior:** É.  
**Aurelio Saraiva:** teoricamente dentro da estrutura de vocês, vocês só precisariam salvar os ID de longé e no máximo, eh,  
**Reginaldo Luis De Luna Junior:** Uhum.  
**Aurelio Saraiva:** alguma informação de otimização de de consulta, por exemplo, ah, eu quero trazer o nome e o CPF do cliente para poder listar mais rápido, né?  
   
 

### 00:43:28

   
**Reginaldo Luis De Luna Junior:** Sim.  
**Aurelio Saraiva:** Eu não ter que consultar três sistemas diferentes para lixar essas informações,  
**Reginaldo Luis De Luna Junior:** Sim,  
**Aurelio Saraiva:** né?  
**Reginaldo Luis De Luna Junior:** essas informações a gente realmente replica. Por exemplo, do offer lá, quando a gente pega os dados do pricing, a gente tem um um Jon B ali que já a gente armazena o retorno ali do das eh dos termos, né, de dos parcelamentos, tal,  
**Aurelio Saraiva:** Uhum.  
**Reginaldo Luis De Luna Junior:** das taxas. Então, tem isso também.  
**Aurelio Saraiva:** Tá legal. É, eu acho que não, não, a gente não precisa mudar isso agora, não, tá? Eh, eu acho que eu acho que vai aumentar muita complexidade aí e porque a gente vai ter uma, tipo, lead criada até de X datas, vão ter dados até outra data só VIPi, né?  
**Ronaldo Dias:** Aí torna completo.  
**Reginaldo Luis De Luna Junior:** No.  
**Aurelio Saraiva:** Mas eu acho que é legal a gente pensar mais para frente em como que a gente eh eh desidrata,  
**Ronaldo Dias:** Mas  
**Aurelio Saraiva:** né, o banco de dados de B2B, né, e ele passa a consultar informações de plataforma, né?  
   
 

### 00:44:18

   
**Aurelio Saraiva:** Essa é só uma curiosidade mesmo,  
**Ronaldo Dias:** mas dá para fazer pensando nesse futuro,  
**Aurelio Saraiva:** tá?  
**Ronaldo Dias:** porque se a gente, por exemplo, hoje não tá persistindo algum desses IDs, né? Eh, e a gente passa a persistir conforme o tempo, esses os lead ciclam na base e aí torna viável fazer sem ter que ter esse controle de quem tá na base e quem não tá, sabe? E a gente já tem o identificador ali.  
**Aurelio Saraiva:** Ah, não é sim. É, eu acho que eu acho.  
**Ronaldo Dias:** Aí fica mais simples o futuro faturar.  
**Aurelio Saraiva:** Não, eu acho que essa é viável, né? Poderia, tá?  
**Ronaldo Dias:** Boa.  
**Aurelio Saraiva:** Eh,  
**Ronaldo Dias:** Да.  
**Aurelio Saraiva:** não sei se tem mais assim. Me parece que tá tá OK. Eh, eu acho que o talvez o que a gente não aprofundou são necessariamente eh aí no caso mais é de vocês, tá? Eh, falta a gente fazer um descover técnico realmente de integração, né, mais aprofundado, eh, mapeando os eventos, cáfrica que vocês vão precisar consumir, sabe? Eu acho que tem bastante coisa.  
   
 

### 00:45:19

   
**Aurelio Saraiva:** Eh, tem que fazer depara de step da Lapos eventos que vocês mandam pros parceiros. Acho que precisa ser ter esse deparo completo,  
**Ronaldo Dias:** Acho que esse esse é um ponto importante. Pode ser que a gente não tenha uma correspondência exata.  
**Aurelio Saraiva:** né?  
**Ronaldo Dias:** Eu não tenho certeza aqui, tá? Mas pode ser que não exista uma correspondência exata com tudo que vocês têm hoje de steps ali, porque a esteira não é exatamente igual a esteira  
**Aurelio Saraiva:** Isso é para começar,  
**Ronaldo Dias:** nova.  
**Aurelio Saraiva:** por exemplo, a gente não tem nenhum evento de pasta completa, né? Não existe não, não sei se vocês têm esse caso aí, mas por exemplo,  
**Ronaldo Dias:** É,  
**Aurelio Saraiva:** teoricamente a gente não tem nenhum tipo de de step pasta completo, né, que tem na esteira antiga.  
**Ronaldo Dias:** então acho que acho que vale também esse olhar. A gente pode passar a lista dos steps que a gente tem aqui na na esteira nova no momento, né? Eh, podem estão surgindo alguns novos aí com perfis novos, mas pro perfil atual eu já consigo passar essa lista de steps e e é legal ver se depara porque acho que além da compatibilidade de dados, acho que essa compatibilidade do de como vocês mapeiam o momento da esteira pro cliente hoje versus a nova esteira, pode ser um desafio aí também, tá?  
   
 

### 00:46:32

   
**Ronaldo Dias:** A gente tá centralizado em algum canal, galera, para para conversar.  
**Aurelio Saraiva:** tem um canal eh autoacte B2B, porque foi lá que a gente inclusive marcou essa reunião aqui.  
**Ronaldo Dias:** Boa. Deixa eu ver se eu tô  
**Aurelio Saraiva:** Eh, eu vou inserir você aqui se você não  
**Ronaldo Dias:** lá.  
**Aurelio Saraiva:** tiver. Ah, você tá no canal.  
**Ronaldo Dias:** Eu tô no canal.  
**Aurelio Saraiva:** É, marquei no canal aí, tá?  
**Ronaldo Dias:** Valeu,  
**Chinnon Santos:** Essa parte de estado seria interessante a gente pensar em alguma coisa que a gente consiga  
**Aurelio Saraiva:** Ja.  
**Chinnon Santos:** informar um parceiro sobre qual que é o andamento do estado sem est preso a a esse formato específico, sabe? Você viu ali que tem umas bolas aqui lá prende muito a gente ao cenário atual da BU. Então a BU muda lá, se não mudar aqui quebra ou sempre que eles mudam eles têm que notificar. Eu vejo que seria interessante se a gente tivesse algum mecanismo que mapeasse os estatus ali, mantesse o parceiro informado sobre o andamento da proposta dele, mas se a BU adicional removeu algum status, isso fosse transparente aqui pra gente e não quebrasse esse essa essa tradução que a gente tá fazendo hoje aqui, igual nesse caso aí a esteira é diferente, né?  
   
 

### 00:47:45

   
**Chinnon Santos:** tal. A gente vai mapear o desugar, mas com certeza a gente vai ter que mudar aquele aquele design ali, aquele aquele timeline lá que tá lá, porque quebra,  
**Aurelio Saraiva:** Eh, vai sim, tá? A gente tem muito mais status aí,  
**Chinnon Santos:** né?  
**Aurelio Saraiva:** né? Eh, não sei se tudo é relevante pro parceiro, né? Mas aquela lista ali de timeline, ela cresceria um pouco, tá? mesmo olhando só o os básicos, cresceria bastante.  
**Chinnon Santos:** Sì.  
**Aurelio Saraiva:** Eh, não sei se a gente quer simplificar ou não,  
**Chinnon Santos:** M.  
**Aurelio Saraiva:** mas eh eh até aproveitando o Léo aí, né, eu acho que envolveria IOX para saber o que que a gente vai querer exibir ali, né,  
**Leonardo Cruz:** É,  
**Aurelio Saraiva:** nesse  
**Leonardo Cruz:** isso a gente tá fazendo agora. Aurélio, a Paloma tá trabalhando nisso porque tem o que o parceiro quer ver,  
**Aurelio Saraiva:** ponto.  
**Leonardo Cruz:** mas tem o que a gente quer mostrar. Então não pode ser todos os status, mesmo que a gente tenha,  
**Aurelio Saraiva:** Uhum.  
**Leonardo Cruz:** tem coisas que a gente não quer mostrar por LGPD, porque não é interessante comercialmente.  
   
 

### 00:48:41

   
**Leonardo Cruz:** A gente tem uma reunião quarta para apresentar o resultado da pesquisa que a gente fez com os parceiros que usam o portal e na daqui a 15 dias a gente vai ter um um Oriframe com essa timeline. Daí nesses períodos a gente pode discutir isso aí. Ó, a gente queria faz sentido esses eventos, tem como mostrar esses eventos? O que que não tem? Da que a gente vai ter esse essas duas semanas para olhar para  
**Aurelio Saraiva:** Uhum. Tá.  
**Leonardo Cruz:** isso.  
**Aurelio Saraiva:** É, eu acho que não vai dar fugir muito do depara aí. Eu acho que não.  
**Leonardo Cruz:** É,  
**Aurelio Saraiva:** Tipo,  
**Leonardo Cruz:** é,  
**Aurelio Saraiva:** vocês vão ter que sempre codar do lado de vocês aí o que mostrar e o que não mostrar,  
**Leonardo Cruz:** infelizmente,  
**Aurelio Saraiva:** né?  
**Leonardo Cruz:** acho que vai ter que ser assim, porque a gente não quer mostrar todos os  
**Aurelio Saraiva:** Tipo, é porque não,  
**Leonardo Cruz:** status.  
**Aurelio Saraiva:** assim, não vai ter nenhuma informação na lap que diz assim, ó, esses são os steps disponíveis para os parceiros, né? Então vocês vão ter que listar um deparo lado de vocês,  
**Chinnon Santos:** É, é tipo,  
**Aurelio Saraiva:** infelizmente.  
   
 

### 00:49:34

   
**Chinnon Santos:** tipo um, uma timeline. Onde que esse parceiro tá nessa timeline? A gente só eh eh transferisse isso,  
**Aurelio Saraiva:** Угуm.  
**Chinnon Santos:** mas ou ter também eh status e mais importante, sabe? Por exemplo, envio de documentação seria algo que ele e isso não muda. Todas as esteiras vai ter que enviar documento e sei lá, assinatura de contrato. Em todas as esteiras vai ter o momento ali de assinar o contrato.  
**Aurelio Saraiva:** M.  
**Chinnon Santos:** Acho que são os mais importantes a gente ter isso, porque no meio disso vocês podem adicionar, remover, mudar, mas pra gente aqui é, ó, agora tem que enviar documento, agora é assinar contrato. E é, sabe, só mais isso pra gente não ficar, tá,  
**Aurelio Saraiva:** Угуm.  
**Chinnon Santos:** agora isso, agora aquilo, agora isso, agora aquilo. O cara vê aquele tanto de coisa, a gente toda hora tá fazendo e se depara talvez não seja muito produtivo.  
**Renato Filippelli:** Sabe o que eu acho, Aurélio? Que a LAP, o recurso principal deveria ter essa característica, né, de ter um um resumo do do de onde o cliente tá, independente do step, terno ali de, por exemplo, eh, pendente documentação ou em análise, acredita, sabe?  
   
 

### 00:50:45

   
**Renato Filippelli:** para não precisar toda hora ficar inferindo nos steps, eh, e cada componente que consome ter essa essa necessidade de entender se tá pendente eh o cliente ou pendente alguma análise interna da Creditos, não sei se faz sentido,  
**Aurelio Saraiva:** Ah, pode um filtro, você quer dizer, né? Um filtro ali só para retornar as steps que estão pendente,  
**Renato Filippelli:** cara. Não, nem na Step,  
**Aurelio Saraiva:** né?  
**Renato Filippelli:** eu acho que era um recurso principal da Lap mesmo, tipo um status, sabe?  
**Ronaldo Dias:** É que eu acho que não sei se dá para grupar num campo só, Renato, porque vão ter momentos que vai ter um monte de coisa em paralelo, sendo possível  
**Renato Filippelli:** É,  
**Ronaldo Dias:** fazer,  
**Renato Filippelli:** mas eh a princípio o que que é mais forte? O cliente mandar documentação,  
**Ronaldo Dias:** tá? uma pendência do lado do cliente é uma pendência mais forte,  
**Renato Filippelli:** tipo ter essa regra do esse domínio do lado da low amplication mesmo,  
**Ronaldo Dias:** geralmente.  
**Renato Filippelli:** sabe? Para conseguir facilitar essa exposição de o status da low application, um status mais macro.  
**Aurelio Saraiva:** Uhum.  
**Renato Filippelli:** Mas a gente pode discutir aí.  
**Aurelio Saraiva:** Podemos discutir.  
   
 

### 00:51:42

   
**Aurelio Saraiva:** Bom, mas beleza,  
**Ronaldo Dias:** É.  
**Aurelio Saraiva:** a gente tá falta 5co minutinhos aqui só pra gente fechar. Então, eh, eu acho que vale a gente ver um começar fazer um descover técnico, tá? Desse ponto. Eh, eu não sei o quanto tá tá claro para todo mundo aqui, mas a gente precisa fazer o rolo sair pelo menos na metade de Q3. tá? De todos os leaders B2B 100%, tá? Querendo os 3% ali de portal, então é algo que precisa andar com uma certa velocidade aí, tá? O descovo e tudo mais, pra gente priorizar isso e fazer os ajustes quanto antes, né?  
**Chinnon Santos:** Boa de impacto aqui eu entendi que tem a questão lá dos eventos, né? A gente fazer mapear isso, a os status. Eh, tem uma parte de documentação ali também que a gente usa uma PI, tem que bater, né? se essa per ela tá no fluxo correto ali. E eu entendi também que todos os leads, a uma vez que ele entrou ali para o fluxo, para replicação da própria BU, isso já automaticamente segrega entre fluxo novo ou não. Então isso a gente não se preocupar.  
   
 

### 00:53:03

   
**Chinnon Santos:** Minha preocupação aqui mais mesmo é é status por parceiro, evento de web hook e se a de documento tá correta ou não, certo?  
**Aurelio Saraiva:** É isso aí.  
**Ronaldo Dias:** Isto.  
**Aurelio Saraiva:** E eu acho que a gente já consegue, né, porque assim, ô Ronaldo, o apesar de cliente ser B2B aí, né, a gente deve receber um monte de Bitb ouro, né, também deve receber,  
**Ronaldo Dias:** Deve, deve, deve ter.  
**Aurelio Saraiva:** né, só que a gente deve tá filtrando aí, né?  
**Ronaldo Dias:** A gente filtrou pelo  
**Aurelio Saraiva:** Então isso é um isso é então isso é um bom ponto aí porque assim muito mais rápido a gente  
**Ronaldo Dias:** SC.  
**Aurelio Saraiva:** fizer os ajustes da das integrações da da PI, né, a gente já consegue tipo rolotar o 1% 2% de P2B para ver se o fluxo de IPI e evento de vocês tá funcionando corretamente, tá? Então já dá para fazer esse esse fluxo aí com o que tem hoje,  
**Chinnon Santos:** Perfeito,  
**Aurelio Saraiva:** né?  
**Chinnon Santos:** perfeito. Aí faz sentido, Léo, eh priorizar uma questão de sempre fornecer link para envio de documento do que a gente implementar esse upload,  
**Leonardo Cruz:** Ne.  
**Chinnon Santos:** né, naquela nova,  
   
 

### 00:54:01

   
**Leonardo Cruz:** M.  
**Chinnon Santos:** naquele cube que você tá querendo que refina e tudo já faz sentido. E fica mais, porque se as coisas evoluírem de lá, automaticamente o link, né, segue esse fluxo já correto e a gente não precisa reimplementar aqui.  
**Leonardo Cruz:** Sim, mas aqui é uma discussão que a gente é uma discussão mais é de negócio até mais que de produto.  
**Chinnon Santos:** Sim.  
**Leonardo Cruz:** a gente precisa que o time de parcerias entenda que é uma mudança de processo que é necessária e que eles têm que começar a conversar com os parceiros para fazer isso. Mas acho que antes da gente fazer como produto, tem que ter esse convencimento, porque até porque ser um volume tão baixo, talvez a gente não migreu do parceiro esse ano, porque até convencer todo mundo, as pessoas começarem a fazer de verdade, eu acho que a gente não consegue isso em seis meses,  
**Aurelio Saraiva:** Não, eh,  
**Leonardo Cruz:** dado quant desculpa.  
**Aurelio Saraiva:** é, eu assim, eu não colocaria foco nesse esse ponto, tá? Não desviaria foco nesses 3% nesse caso, tá? Colocaria o esforço, gente,  
**Leonardo Cruz:** Beleza.  
**Aurelio Saraiva:** 100% no B2BI ali, o que vem via, tá?  
**Leonardo Cruz:** Tá de acordo?  
   
 

### 00:55:14

   
**Leonardo Cruz:** E daí eu vou fazendo essas dinâmicas com o time de parcerias,  
**Aurelio Saraiva:** Eh,  
**Leonardo Cruz:** passando esse contexto novo para eles.  
**Aurelio Saraiva:** tá bom. E aí, eh, p\*\*\*, eu ia falar alguma outra coisa, esqueci. Eh, o discover acho que é assim, gente. Já era. Foi embora. Em embora o pensamento.  
**Chinnon Santos:** É aí a do Auréli que hoje perdeu o contexto.  
**Ronaldo Dias:** Exato.  
**Aurelio Saraiva:** É.  
**Ronaldo Dias:** Estourou. Estourou.  
**Aurelio Saraiva:** Eh,  
**Chinnon Santos:** Aí a história também.  
**Ronaldo Dias:** Estourou o contexto.  
**Aurelio Saraiva:** estourou a janela.  
**Ronaldo Dias:** Estourou.  
**Aurelio Saraiva:** Estourou. estourou a janela de contexto. Já era.  
**Ronaldo Dias:** Passou de 1 milhão de tokens aí,  
**Aurelio Saraiva:** Eh, já foi. Eh,  
**Ronaldo Dias:** ó.  
**Aurelio Saraiva:** mas assim, eu acho que é só a gente ver a parte do dos prazos aí, tá? Eu acho que esse é um ponto importante. Ah, lembrei o que eu ia falar.  
   
 

### 00:56:14

   
**Aurelio Saraiva:** Przas aí assim, mas não nada a ver com prazas. Eh, Léo, eu acho que eh vale rever, cara, eh, o que que você tem de backlog e de B2B até o final do ano, tá? Porque assim, se tiver alguma coisa que se conecte a esteira antiga, tudo mais, cara, tudo que você tá fazendo, eh, pode ser jogado fora, tá? Então, eh, e é um momento, talvez a gente tenha essas priorizações para você ver, mas é um momento pra gente rever, cara, o que que vocês têm priorizado, que tem uma dependência com com a esteira atual, tá? que talvez a gente deveria desperiorizar, porque o que que adianta vou priorizar ele se eu talvez eu vou ter que descontinuar isso no no final do ano, né? Mesmo que seja mesmo que sobre aqueles três portinho ali, né? Eh, talvez o é melhor que a gente talvez transfira o esforço para adaptar 100% a modernização, né? E já ir pelo caminho mais correto, tá?  
**Leonardo Cruz:** de API é sempre eh a gente tem duas coisas. B2B e a na API é resolver esse problema do novo equity. é o que a gente tinha planejado para ser a nossa entrega do Q3, assim, a gente durante o Q3 a gente entregar essas adaptações e a gente ainda ia mexer no portal do parceiro, mas mais focado em home.  
   
 

### 00:57:31

   
**Leonardo Cruz:** Então toda essa dinâmica de envin de documento, de melhoria que a gente quer fazer é para home, porque lá a maioria dos parceiros não estão não estão implementados na na API. Então aqui em autoequity, meu meu foco na minha cabeça era 100% resolver esse problema para não chegar no Q4, a gente não ter problemas de bater aquela meta que a gente estabeleceu dos leads passando pela nova esteira. Então, para mim, eu já já tava com isso na  
**Aurelio Saraiva:** Isso. Não, legal.  
**Leonardo Cruz:** cabeça.  
**Aurelio Saraiva:** Mas a eh só para lembrar, mas é assim, a gente precisa do do desse ajuste aí para metade de Q3, né? Já, né?  
**Leonardo Cruz:** Não,  
**Aurelio Saraiva:** Ou seja,  
**Leonardo Cruz:** perfeito.  
**Aurelio Saraiva:** né?  
**Leonardo Cruz:** A gente vai começar agora,  
**Aurelio Saraiva:** Metade isso,  
**Leonardo Cruz:** então.  
**Aurelio Saraiva:** porque o a meta do final do ano é é é rollout agressivo, né? Ou seja, né?  
**Leonardo Cruz:** Uhum.  
**Aurelio Saraiva:** É metade de de Q3, né? Eu deveria começar a fazer rollout agressivo do tipo 10,  
**Leonardo Cruz:** Não,  
**Aurelio Saraiva:** 20% e não só B2B, tá?  
   
 

### 00:58:23

   
**Aurelio Saraiva:** Mas assim, de todos os leaders de alta, começar a agressividade para para esteira,  
**Leonardo Cruz:** deu só peço ajuda,  
**Aurelio Saraiva:** né?  
**Leonardo Cruz:** Chinon, Paulo. e Carlos, de vocês darem um pouco de norte se a gente vai conseguir, qual que é o prazo que a gente precisa para essa adaptação, mas aqui do meu lado, essa é a maior prioridade de de back ends  
**Aurelio Saraiva:** Tá.  
**Chinnon Santos:** Então sim, essa  
**Aurelio Saraiva:** Vocês acham que rola uma reunião para pra próxima semana pra gente ver no  
**Chinnon Santos:** parte  
**Ronaldo Dias:** Já  
**Aurelio Saraiva:** descover técnico assim, mas pegar uma ideia?  
**Ronaldo Dias:** evolução.  
**Aurelio Saraiva:** Não que seja 100% refinado,  
**Chinnon Santos:** sim pode ser sim.  
**Aurelio Saraiva:** mas  
**Chinnon Santos:** Até lá a gente consegue fazer esse mapeamento sim.  
**Ronaldo Dias:** Boa, Léo. Você tá no nosso alinhamento de sexta-feira?  
**Aurelio Saraiva:** tá  
**Ronaldo Dias:** Boa. Perfeito. Que acho que ali é é um bom momento também para sinalizar qualquer atualização,  
**Leonardo Cruz:** Sim.  
**Ronaldo Dias:** update, desvio. É importante para para manter todo mundo informado, tá?  
**Leonardo Cruz:** Tá bom.  
**Aurelio Saraiva:** Show, gente. É isso,  
**Ronaldo Dias:** Deixou, galera.  
**Aurelio Saraiva:** eu vou mand próxima semana no mesmo horário aqui,  
**Chinnon Santos:** Valeu. Boa.  
**Ronaldo Dias:** Valeu,  
**Chinnon Santos:** Valeu.  
**Renato Filippelli:** Alo.  
**Aurelio Saraiva:** ó.  
**Chinnon Santos:** Tá.  
**Carlos Gabriel Sluzala:** Valeu,  
**Reginaldo Luis De Luna Junior:** Fô pessoal. Tem mais  
   
 

### A transcrição foi encerrada após 00:59:33

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr