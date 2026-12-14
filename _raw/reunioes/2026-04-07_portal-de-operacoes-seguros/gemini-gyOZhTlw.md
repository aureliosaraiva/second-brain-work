# ð Observações  

 7 de abr. de 2026

## Portal de operações - Seguros

Convidados [Fabiana Mendes (Fabi)](mailto:fabiana.mendes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Filipe França](mailto:filipe.almeida@creditas.com) [Darlene Da Silva Coelho](mailto:darlene.coelho@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Nathalie Lopes](mailto:nathalie.lopes@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com)

Anexos [Portal de operações - Seguros](https://www.google.com/calendar/event?eid=N25iNXVqanZvOG5wNzBjMmV1NzA0c2U4cnMgbmF0aGFsaWUubG9wZXNAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.6ae4ci1nq90t) 

  

### Resumo

A reunião discutiu a estrutura de dados do Portal de Operações e o uso do GraphQL para a customização da busca, com foco na padronização do cadastro de informações para leads de seguros, decidindo o envio de dados veiculares ao Assets V0 no início do processo.  
  
**Dados e Estrutura GraphQL**  
A discussão inicial sobre o Portal de Operações focou na necessidade de customização por produto, onde se esclareceu que a agregação de dados fixos é feita via GraphQL e que a busca da console será implementada com essa abordagem.  
  
**Definição e Armazenamento de Leads**  
Decidiu-se que os dados do veículo devem ser enviados para o Assets V0 desde o início, salvando o ID na application, mantendo a consistência do padrão Creditas de cadastrar todas as informações desde o momento zero. Embora haja um erro conceitual entre 'lead' e 'cliente', a nomenclatura 'lead' será mantida internamente na Creditas por questão de padronização.  
  
**Estratégia e Customização da Tela**  
Discutiu-se que o foco estratégico do portal de operações deve ser o mínimo esforço e o autoatendimento, priorizando links para a jornada online do cliente em vez de extensas ferramentas para o consultor. O uso de permissões e grupos de usuários foi proposto para renderizar filtros e componentes específicos para o time de Seguros, simplificando a gestão da tela.

### Detalhes

  - **Discussão Inicial e Estrutura de Dados do Portal de Operações**: Nathalie Lopes iniciou o encontro para discutir pontos do portal de operações, buscando entender as necessidades e as dúvidas do time de CJ, especialmente sobre a customização por produto. Aurelio Saraiva esclareceu que as informações fixas (como CPF, celular, placa, status) não estão necessariamente em \`application\`, mas sim em outro serviço conectado a ele ([00:00:00](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.q5hhcwu3xoxb)). As informações são agregadas através do GraphQL, compondo \*queries\* para atender às necessidades de dados ([00:01:22](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.p133moy8hpeu)).
  - **Status da Implementação do GraphQL**: Kauan Takeda confirmou que o time ainda não implementou a busca de dados utilizando GraphQL na \*console\*, mas essa é a abordagem planejada para a listagem. Fabiana Mendes (Fabi) tinha dúvidas técnicas sobre onde e como configurar itens customizáveis, optando por aguardar a conclusão da explicação de Aurelio Saraiva para, então, abrir o código e discutir os detalhes ([00:01:22](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.p133moy8hpeu)).
  - **Filtro de Produto e Dados Necessários**: Nathalie Lopes questionou se haverá um filtro de produto na tela e se ele estará pronto para esta versão, buscando entender como diferenciar os filtros. Também perguntou a Jonattas Pedroso sobre a disponibilidade de dados (celular, placa, veículo, tipo de produto, status da venda) em outras aplicações, como \`person\` e \`assets\` ([00:02:28](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.fwcnfj4bn243)).
  - **Conceito de "Lead" versus "Cliente" e Informações do Veículo**: Jonattas Pedroso levantou uma questão conceitual, afirmando que o time trata o indivíduo como "lead" (prospecção) e não "cliente" (alguém com vínculo contratual), o que precisará ser revisto na apresentação ao consultor. Eles não enviarão informações do veículo para \`assets\` no momento inicial, mas somente no final da venda do seguro, devido ao modelo de negócio gerar múltiplas cotações sem vínculo imediato de carro e pessoa ([00:03:27](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.h5b8fw98do4r)).
  - **Disponibilidade da Placa e Recomendação de Assets V0**: Jonattas Pedroso observou que a placa não estará disponível em todos os casos, sendo a minoria, e o nome do veículo, apesar de disponível, não será enviado para \`application\` inicialmente, exigindo busca de outro lugar ([00:04:30](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.6q00g08ho4ue)). Aurelio Saraiva recomendou enviar os dados do veículo para o \`V0\` de \`assets\` desde o momento zero, mantendo-o atualizado, para que a informação esteja disponível e possa ser convertida para \`V1\` no final da proposta ([00:05:15](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.gxnms9ox02tn)).
  - **Padronização de Cadastro de Informações no Creditas**: Aurelio Saraiva explicou que o padrão em todos os produtos da Creditas é cadastrar todas as informações desde o momento zero, mesmo que não estejam validadas, para manter a consistência ([00:07:15](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.xrosotwbz431)). Jonattas Pedroso expressou preocupação de que enviar os dados para \`assets V0\` seria um esforço desnecessário apenas para facilitar a exibição na tela, sem benefício prático para o time de Seguros ([00:06:15](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.seiztwafelsd)).
  - **Necessidade de Informações do Veículo para Leads**: Fabiana Mendes (Fabi) argumentou que as informações do veículo são essenciais, pois o negócio não se resume apenas a vendas concretizadas, mas também lida com cotações e leads gerados, sendo o veículo parte da constituição do lead ([00:07:15](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.xrosotwbz431)). Aurelio Saraiva concordou que cada cotação para veículos diferentes feita pelo mesmo CPF resulta em um lead distinto e, portanto, em uma linha na tabela ([00:09:14](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.yx9v2dhpgk4v)).
  - **Associação de Dados e Nomenclatura Padrão do Creditas**: Jonattas Pedroso aceitou que o armazenamento dos dados de \*lead\* e veículo será feito, mas o ponto de discussão é enviá-los ao componente geral ([00:09:52](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.3zjwnu9hbhdw)). Aurelio Saraiva confirmou que o vínculo de \`asset\` (veículo) e \`person\` (pessoa) é feito através do \`application ID\` ([00:10:33](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.sd572447bz2a)). Eles concordaram que, apesar do erro conceitual (lead não é cliente e vice-versa), a nomenclatura "lead" será mantida internamente na Creditas devido ao padrão estabelecido ([00:11:20](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.k47ssq9pif5i)).
  - **Ajuste na Estrutura de Assets para Veículo**: Jonattas Pedroso aceitou a necessidade de ajustar a estrutura para enviar os dados do veículo para o \`assets V0\` no início, e não apenas no final da proposta, salvando o ID no \`application\` ([00:13:21](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.pm1hrcyyeb9o)). Nathalie Lopes e Jonattas Pedroso alinharam que a \`person\` é criada no preenchimento do lead, enquanto o cliente só é criado na emissão da \*policy\*, sendo a nomenclatura da tela (onde está "cliente") apenas uma questão a ser ajustada ([00:14:11](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.dpuenlr4fuqc)).
  - **Definição de Produto e Permissões para Filtros**: Nathalie Lopes perguntou sobre o envio da informação de tipo de produto e as tags que Aurelio Saraiva havia sugerido para diferenciar os produtos ([00:15:01](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.v0huxidismf9)). Aurelio Saraiva disse que, embora a \`application\` não tenha tags, é simples criar um \*endpoint\* para guardar essa informação ([00:16:11](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.103ognxkd4yy)). Fabiana Mendes (Fabi) planeja utilizar as permissões para renderizar filtros específicos para o time de Seguros, pois esses filtros não fariam sentido para outros produtos ([00:21:13](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.qamtwkhw1wco)).
  - **Estrutura de Dados e Componentes Visuais Customizáveis**: Aurelio Saraiva explicou que a busca de dados é unificada pela \`low application\`, que filtra e retorna a lista de registros; em seguida, os dados adicionais são carregados de acordo com o tipo de produto, o que pode resultar em dados e estrutura visual diferentes por linha ([00:16:11](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.103ognxkd4yy)). Aurelio Saraiva recomendou manter a lógica do detalhe da linha e dos filtros específicos de seguros dentro do \`application\`, e não fora, para simplificar a gestão e evitar a complexidade de gerenciar componentes pouco reutilizáveis ([00:18:05](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.6p9vzefkgpom)).
  - **Configuração de Permissões e Grupos de Usuários**: Fabiana Mendes (Fabi) demonstrou como a tela utiliza o \`getting permissions\` para decidir qual conteúdo renderizar e como ela configurou um componente para ser exibido apenas para o tipo "seguros", dependendo do dado retornado da busca por CPF ([00:21:13](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.qamtwkhw1wco)). Aurelio Saraiva compartilhou o link do serviço de autorização para cadastro de \*roles\* e permissões, que são atribuídas por grupo de pessoas ([00:22:19](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.taq5uc8m9q6q)). Nathalie Lopes confirmou que precisariam criar um grupo de Seguros e usar uma \*role\* genérica por enquanto ([00:23:14](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.c2uouhqwg0am)).
  - **Restrições na Busca por Telefone e E-mail**: Nathalie Lopes questionou se seria possível customizar a busca para incluir telefone ou outras variáveis. Aurelio Saraiva explicou que \`person\` não suporta busca por telefone ou e-mail, pois podem estar vinculados a várias pessoas, e a única chave confiável para unicidade é o CPF ([00:23:14](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.c2uouhqwg0am)). Fabiana Mendes (Fabi) sugeriu a necessidade de buscar leads sem o CPF (apenas por \*status\*), o que é possível (vai direto para \`low application\`), mas a complexidade aumenta ao tentar filtrar esses resultados por dados da pessoa ([00:24:08](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.o28v01ls88s3)).
  - **Obrigatoriedade do CPF para Atendimento**: Aurelio Saraiva e Nathalie Lopes discutiram que, no contexto de produtos financeiros, se a pessoa não fornecer o próprio CPF, o consultor não deveria atender, e essa reflexão é importante para Seguros ([00:25:14](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.eg596f2u9b4h)) ([00:27:59](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.owgxiuboqbzd)). Nathalie Lopes se comprometeu a alinhar com o time de comunicação para incluir a solicitação de CPF nos contatos de WhatsApp, já que a busca por telefone tem alta cardinalidade de dados e pode ser inútil ([00:26:19](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.kbq4ckx78i7a)).
  - **Busca Vazia e Utilização de Filtros**: Nathalie Lopes perguntou se a tela pode carregar vazia e ser preenchida apenas com o uso de filtros (como buscar por \*status\* "criado") ([00:27:59](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.owgxiuboqbzd)). Fabiana Mendes (Fabi) e Kauan Takeda explicaram que a estrutura atual é alimentada pelo resultado da busca por CPF, o que exige a implementação de um novo tipo de busca para alimentar a mesma tabela sem ID ou CPF ([00:28:50](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.n1jftix7uc2v)).
  - **Personalização da Tela de Detalhes da Proposta**: Fabiana Mendes (Fabi) questionou se seria melhor criar uma tela exclusiva para seguros ou usar condicionais na tela existente, dado que o cabeçalho e as abas seriam diferentes (mostrando múltiplas cotações/produtos) ([00:30:26](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.2kgwpmarvysr)). Aurelio Saraiva sugeriu enviar para a mesma tela e tentar ter menos condicionais, estruturando o layout internamente na \`application\`, focando no reaproveitamento ([00:31:22](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.1gghn7m1otl)).
  - **Direcionamento Estratégico: Foco no Cliente e Eliminação de Backoffice**: Jonattas Pedroso e Aurelio Saraiva discutiram que muitas das informações da tela (como ofertas e pós-venda) estão sendo retiradas do portal de operações e transferidas para a jornada online, visando o autoatendimento do cliente ([00:32:43](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.h2nmpa1z14b8)). O foco deve ser resolver o problema do cliente, e não criar ferramentas extensivas para o consultor ([00:34:51](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.1f0wajwko617)). Aurelio Saraiva enfatizou que a Creditas está buscando soluções (como IA) para matar as telas de \*backoffice\* em alguns meses, e o esforço deve ser mínimo em ferramentas internas para a operação ([00:35:54](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.dfg0j0jl5slc)) ([00:39:31](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.3143tvdvhwld)).
  - **Novo Design com Links para Jornada Online**: Jonattas Pedroso confirmou que a nova estratégia é que o consultor acesse a mesma tela que o cliente (modo supervisor), com foco em links para a jornada online, evitando duplicar o OGM ([00:36:53](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.ocigujx10dri)). Fabiana Mendes (Fabi) concordou que a tela do portal de operações terá o mínimo de informações, como o cabeçalho com tags, e talvez um resumo da compra, mas o foco será em links para a tela do cliente ([00:37:54](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.tt3fo21ml6wb)).
  - **Ajustes Finais e Próximos Passos**: Aurelio Saraiva alertou que a liderança questionará o esforço dedicado a uma ferramenta (portal de operações) que a empresa espera eliminar em seis meses. Jonattas Pedroso confirmou que o time já havia mudado o design com base nessa discussão ([00:40:30](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.ev6vaen000m1)). Fabiana Mendes (Fabi) concordou em enviar um \*print\* para definir a localização de um pacote de código (se dentro ou fora de \`application\`), garantindo que a estrutura seja consistente ([00:40:30](https://docs.google.com/document/d/1WSpKBB7nvnxrI-IBkWSvqmpNvXqi-RMODtZgyOZhTlw/edit?ouid=108913238464406425154#heading=h.ev6vaen000m1)).

### Próximas etapas sugeridas

  - \[Jonattas Pedroso\] Ajustar Assets: Ajustar o envio de dados do veículo para Assets V0 no início do processo. Salvar o ID do Asset na Application.
  - \[Aurelio Saraiva\] Criar Tags API: Criar endpoint de serviço de autorização para guardar tags e fazer o vínculo.
  - \[Aurelio Saraiva\] Liberar Documentação: Liberar documentação do novo endpoint de tags criado.
  - \[Nathalie Lopes\] Alinhar Comunicação: Alinhar com o time de Comunicação a inclusão da solicitação de CPF. Definir se o CPF será pedido via mensagem ou buscado via API no contato de WhatsApp.
  - \[Fabiana Mendes (Fabi)\] Definir Localização: Enviar print da estrutura de código para Aurelio. Fazer a definição da localização dos componentes específicos de seguros.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=BmeGzlnvxmbVbJH2vTo3DxIXOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 7 de abr. de 2026

## Portal de operações - Seguros - Transcrição

### 00:00:00

   
**Fabiana Mendes (Fabi):** Tard.  
**Aurelio Saraiva:** Quanta gente?  
**Nathalie Lopes:** Bora lá. A ideia desse papo aqui é mais a gente discutir aqui os pontos do portal de operações e entender eh o que que a gente precisa, né, para começar a tirar as dúvidas aqui que a gente tem também em relação a o que que o time de CJ está fazendo, né, onde que a gente entra, como que a gente faz a parte eh os itens ali que são personalizáveis, né, para cada para cada produto. Então, como que a gente vai trabalhar nesse nesse formato? Eh, aí para para começar, deixa eu mostrar aqui a minha tela. Acho que a gente já discutiu no último papo um pouquinho dessa dessa telinha aqui de busca, né, de como que ela vai funcionar. E aí até o o horário deu um contexto aqui de que essas informações aqui são fixas, né, para todos os produtos. Então todos os dados precisam estar na em application, né, se eu se eu não me engano. Aí uma das dúvidas que eu tenho é se essa linha aqui de baixo, como ela vai ser customizável por por produto, esses dados também precisam estar em application.  
**Aurelio Saraiva:** Eh, não necessariamente estão em application, tá? Eles estão em outro serviço, né? Conectado a application, tá?  
   
 

### 00:01:22

   
**Nathalie Lopes:** Так.  
**Aurelio Saraiva:** Eh, e aí eh, me corrige. Aí a gente usou com gráfico aí, né? Correto, né?  
**Kauan Takeda:** Ainda não,  
**Aurelio Saraiva:** nessa consola  
**Kauan Takeda:** a gente ainda não fez, não tá puxando, mas a ideia é assim, eh, ah,  
**Aurelio Saraiva:** tá a listagem.  
**Kauan Takeda:** não, é isso. Gente, não, não terminou. Tá fazendo com graphical.  
**Aurelio Saraiva:** Isso marca um gráfico , né? Tá? Eh, então assim, eh, o que acontece, tá? De base vem vem a L application aí, tá? E se a gente precisar consultar outros dados, é, a gente consulta diretamente de Pon, diretamente de assets, né? E assim por diante, eh, dentro do grafel. Então é uma composição ali de quereres, né, para fazer a agregação dos dados que precisam de acordo com as necessidades em si, tá?  
**Nathalie Lopes:** E você quer falar, F?  
**Fabiana Mendes (Fabi):** Não, não esperar você você concluir sua parte porque, tipo, eu já dei uma para eu construí algumas coisas ali e aí eu tô com algumas dúvidas técnicas de, né, relacionada a onde que a gente vai disponibilizar, como é que a gente vai configurar algumas coisas da nossa parte, mas aí pode pode passar sua parte primeiro,  
   
 

### 00:02:28

   
**Aurelio Saraiva:** M.  
**Fabiana Mendes (Fabi):** né, que aí depois eu vou abrir código aqui e vou vou mostrar a tela pra gente tirar as dúvidas mais técnicas. M.  
**Nathalie Lopes:** Não, beleza. Acho que era é só pra gente, acho que tem esse ponto, teve um ponto que a gente discutiu também sobre ter algum filtro de produto aqui. Aí eu também queria entender se isso já tá pronto ou não vai tá não vai tá pronto nessa versão ou não. Como que a gente pode trabalhar com isso para poder diferenciar aqui, né, essa parte de filtros. Acho que vocês estavam discutindo isso em alguma tradi, né, de deixar para todo mundo. Eu não sei como que ficou isso. Isso ficou definido.  
**Aurelio Saraiva:** Mhm.  
**Nathalie Lopes:** Eh, mas acho que era isso que a gente tinha comentado na no outro ponto. Aí, só antes de passar a palavra aqui pro pessoal, ô Jonathan, essas informações aqui que o o Aurélio comentou, né, que a gente precisa estar em persons em tudo mais, a gente tem esses dados aqui em outras, em alguma das aplicações, né, esse celular, placa, veículo, o tipo lá que a gente discutiu um pouquinho do tipo de produto, o status da venda,  
**Jonattas Pedroso:** veículo algum.  
   
 

### 00:03:27

   
**Nathalie Lopes:** a gente vai conseguir,  
**Jonattas Pedroso:** Calma aí, vamos lá.  
**Nathalie Lopes:** né?  
**Jonattas Pedroso:** dados por dados, a gente vai mandar as informações de person, né, que a gente tem planejado hoje. Então, todas as informações de lead a gente vai ter eh até olhando aí e acho que já tem uma uma questão conceitual, né? Porque a gente chama de lead, a gente não chama de cliente, porque o o lead ele é uma prospecção. O cliente ele já tem um vínculo com a empresa. Então quando você empreste um um formador, você não tem nenhum vínculo ainda de contratação. Eh, a gente talvez a gente precisa rever isso como a gente vai colocar, apresentar isso pro consultor, porque a gente vai ter os dois conceitos aqui em seguros. Eh, informações sobre o veículo, a gente não vai ter nesse primeiro momento enviando para assets, tá? a gente vai enviar só no final.  
**Aurelio Saraiva:** M.  
**Jonattas Pedroso:** Ou no final eu digo quando a gente de fato fazer a venda do seguro, porque a gente consegue vincular uma pessoa, um carro, porque o o nosso modelo de de business aqui, a gente fica fazendo um monte de cotação, né?  
   
 

### 00:04:30

   
**Jonattas Pedroso:** E muitas vezes essa cotação, ela não existe vínculo nenhum entre um carro, é só uma prospecção para saber o valor do veículo. Então a gente não teria nesse primeiro momento, tá? Mas eu não tô vendo informação do veículo aí. Pô, pelo menos eu não tô enxergando.  
**Aurelio Saraiva:** É, tem placa do e o nome do o nome do veículo.  
**Jonattas Pedroso:** Ah, tô vendo aqui. Ah, tá menorzinho. Então,  
**Aurelio Saraiva:** Uhum.  
**Jonattas Pedroso:** placa a gente não vai ter em todos os casos. Na verdade, a minoria dos casos, né? N você você deve ter até o, não sei se lembra dos números de cabeça, mas é bem menor do nú o volume que a gente tem pla.  
**Aurelio Saraiva:** Ah, mas esse detalhe foram feito por vocês. Essas as informações não é não foi pela gente.  
**Jonattas Pedroso:** É, então é, a gente não vai ter o quatro,  
**Aurelio Saraiva:** Não foi pela gente.  
**Nathalie Lopes:** É isso aqui,  
**Jonattas Pedroso:** é.  
**Nathalie Lopes:** Jonathan, foi essa linha aqui de baixo, seria meio que os dados necessários para que o fio alinou ali com a operação que o time precisaria para  
   
 

### 00:05:15

   
**Jonattas Pedroso:** Sim,  
**Nathalie Lopes:** pesquisar.  
**Jonattas Pedroso:** é placa não vai ter todos. O nome do veículo a gente vai ter, só que a gente não vai mandar pro application nesse momento. Então a gente teria que buscar de um outro  
**Aurelio Saraiva:** É, então é,  
**Jonattas Pedroso:** lugar.  
**Aurelio Saraiva:** então aí esse buscar de outro lugar é que aí a gente começa eh eh talvez entrar numa complexidade, tá? Uma coisa é consultar eh agregar todas as dados nos componentes base,  
**Jonattas Pedroso:** Так.  
**Aurelio Saraiva:** né? Outra coisa é começar a acessar coisas específicas do ambiente de seguros, né? Para mostrar coisas aí, tá? Eh, então esse que que é o ponto, tá? Eh, a minha recomendação é assim, eh, a gente daria para a gente tem duas versões de, tá?  
**Jonattas Pedroso:** Угуm.  
**Aurelio Saraiva:** Ô, Jonathan, eh, a gente podia mandar para para Vzer, tá? Sabe? E você sempre mantém ela atualizada, sabe? Ela não tem vínculo com pessoa, sabe? Ela é só uma grande estrutura de para armazenar a informação do veículo e ela teria disponível aqui, né?  
   
 

### 00:06:15

   
**Aurelio Saraiva:** Eh, e no final da no final da proposta vocês mandam isso pro para para V1, né? Vocês convertem ela em uma versão estável, né? Né? Porque aí eu vou aí sim o o a gente consegue agregar todos os dados aqui, né?  
**Jonattas Pedroso:** Sim, mas será que faz sentido mesmo? Às vezes parece que a gente tá meio que dando uma volta só para mandar em asset aparecendo um componente, tipo,  
**Aurelio Saraiva:** Então é que tá é só por causa que porque eh eh as informações que vocês precisam  
**Jonattas Pedroso:** mas  
**Aurelio Saraiva:** disso aqui, tá?  
**Jonattas Pedroso:** é, eu não, eu parece que é meio que uma volta, sabe? Só para mandar para lá, para aparecer aí de forma mais fácil, sendo que pra gente não tem benefício nenhum. Então, será que a gente não tá amarrando um negócio que talvez possa não fazer sentido?  
**Aurelio Saraiva:** É o que? A exibição da tela ou  
**Jonattas Pedroso:** Mandar, por exemplo,  
**Aurelio Saraiva:** a  
**Jonattas Pedroso:** no momento da cotação ou mandar o a mesmo que seja na V0, por exemplo.  
**Aurelio Saraiva:** Ah, eu assim, eu não vejo eu não vejo um problema da gente mandar para para Vzer, tá?  
   
 

### 00:07:15

   
**Aurelio Saraiva:** Porque isso vai automaticamente pro paraas nossas estruturas, né? Eh, porque assim, em se for analisar todos os produtos que a gente tem, tá? Todos os produtos a gente cadastra tudo dentro desde o momento zero, tá? Eh,  
**Jonattas Pedroso:** Ja.  
**Aurelio Saraiva:** mesmo que a informação não esteja validada ainda, né? Então, se a gente for analisar, eh, só seguras não tá salvando a informação desde o momento zero, né? Eh, porque assim, desde o momento que eu coletei uma primeira informação da pessoa, tô salvando componente nos componentes de plataforma já, né?  
**Jonattas Pedroso:** Sim, é que é que a gente saava do nosso lado, né? a gente não saava esse componente geral  
**Aurelio Saraiva:** Isso é, é, então esse que é o ponto que eh aí, né, que é eh essa duplicidade de de informação salva do lado de seguros, né, que acaba fazendo esse cenário, né,  
**Fabiana Mendes (Fabi):** Então assim, Jonathon, eu não entendi foi porque que você tá você falou de de questão de tipo não ter não fazer sentido informação do veículo e tal, porque assim, ó, eh, beleza, a venda não foi concretizada, mas o nosso negócio ele não se resume só a venda concretizada.  
   
 

### 00:08:21

   
**Fabiana Mendes (Fabi):** A gente tem cotações e a gente faz negociação em cima dessas cotações, que é a partir do momento que se gera o lead, né? Por mais que a gente não tenha transformado o lead em um cliente, essa tela ela vai ser para lidar com leads, não só com clientes, porque a gente vai procurar cotações em aberto, enfim, né? Eh, então a gente tem sim, não tem como eu fazer uma cotação sem o veículo. A gente faz cotação para o veículo. O lead ele constitui na combinação que tem a placa, né? tem o modelo do veículo. Então eu não entendi muito bem porque que você falou que não faz sentido essa informação  
**Jonattas Pedroso:** É que o problema é outro, né? É que o problema é outro.  
**Fabiana Mendes (Fabi):** aí.  
**Jonattas Pedroso:** A gente mandar para,  
**Aurelio Saraiva:** M.  
**Jonattas Pedroso:** por exemplo, o o que que a gente, como funciona os outros negócios? a gente v, a gente tem mais claro ali o que que é um veículo ligado com o cliente, porque ele utiliza, por exemplo, para fazer financiamento ou utilizar o veículo para conseguir um empréstimo, juros menor.  
   
 

### 00:09:14

   
**Jonattas Pedroso:** Então, a gente tem esse vínculo. nosso modelo, eh, chega, por exemplo, o André, ele vai trocar de carro que ele recebeu o PLR, ele vai cotar 30 carros diferentes e eu vou gerar 30 registros, por exemplo, eu vou fazer 30 vezes cotação até ele achar o o carro que ele quer vai ser uma das variáveis ter o valor do seguro.  
**Aurelio Saraiva:** Não,  
**Jonattas Pedroso:** Então,  
**Aurelio Saraiva:** mas ô Jonathan,  
**Jonattas Pedroso:** é esse  
**Aurelio Saraiva:** mas assim, por assim,  
**Jonattas Pedroso:** modelo,  
**Aurelio Saraiva:** mas por mais que ele faça 30 cotações aí, né, eu só vou seguir com uma.  
**Jonattas Pedroso:** não faço as 30. Eu  
**Aurelio Saraiva:** Não, não, não, não. Mas assim,  
**Jonattas Pedroso:** se  
**Aurelio Saraiva:** eu só vou seguir com uma porque assim, agora eu vou mostrar aqui 30 contações diferentes para mesmo veículo. Aqui são 30 linhas,  
**Fabiana Mendes (Fabi):** Não é, na verdade vão ser 30 leads.  
**Aurelio Saraiva:** não vão ser 30  
**Fabiana Mendes (Fabi):** Vão ser 30 leads.  
   
 

### 00:09:52

   
**Aurelio Saraiva:** linhas.  
**Jonattas Pedroso:** Uhum.  
**Fabiana Mendes (Fabi):** Se eu digitar o CPF desse dessa pessoa,  
**Aurelio Saraiva:** Uhum.  
**Fabiana Mendes (Fabi):** ele fez a cotação com o mesmo CPF para 30 veículos diferentes.  
**Aurelio Saraiva:** Ah,  
**Fabiana Mendes (Fabi):** São 30 linhas nessa tabela.  
**Aurelio Saraiva:** beleza. Não,  
**Fabiana Mendes (Fabi):** Então, mas aí eu não tô vendo o problema porque realmente cada linha vai ser um veículo.  
**Aurelio Saraiva:** tudo bem.  
**Fabiana Mendes (Fabi):** É, é,  
**Jonattas Pedroso:** É onde a gente armazena.  
**Fabiana Mendes (Fabi):** é linha por lead.  
**Jonattas Pedroso:** Fabi, essa é a questão do nosso lado, a gente vai armazenar do mesmo jeito, tá tudo certo, a gente tem informação. A questão é mandar pro componente geral. É, é mais ou menos  
**Aurelio Saraiva:** Ah, então, mas é que é o é o comportamento padrão que a gente tem já, ô Jonathan, é assim,  
**Jonattas Pedroso:** isso.  
**Aurelio Saraiva:** em todos os serviços assim, né? Porque assim, não tá não necessariamente tá vinculado a uma pessoa, né? Eh, o cara ele tá lá, pelo contrário, ele já é um problema hoje, tá?  
   
 

### 00:10:33

   
**Aurelio Saraiva:** Del fato de eu não tá vinculado a nenhuma pessoa, né? Eu simplesmente tenho um assets e solto, né?  
**Jonattas Pedroso:** E como você vincula a pessoa?  
**Aurelio Saraiva:** Eu tenho uma informação direita. Hã,  
**Jonattas Pedroso:** Como você Como você vincula o lead?  
**Aurelio Saraiva:** o eu vinculo isso na L application.  
**Jonattas Pedroso:** Tá,  
**Aurelio Saraiva:** O associação é na é na L application.  
**Jonattas Pedroso:** entendi.  
**Aurelio Saraiva:** A low application que tem um veículo  
**Jonattas Pedroso:** Então na L application você tem um ID do asset que você manda ali na L application você tem o ID do Person.  
**Aurelio Saraiva:** com o person.  
**Jonattas Pedroso:** Aí se  
**Aurelio Saraiva:** Aí eu tenho eu tenho o long person e o asset. Aí eu tenho o vínculo,  
**Jonattas Pedroso:** liga.  
**Aurelio Saraiva:** tá? A V1 de asset, né? Tá eh tem estrutura para salvar quink e outras coisas assim, sabe? Então lá tá sendo evoluído, mas ainda tá em cara em rascunho esse negócio, né? Né?  
**Jonattas Pedroso:** Tá.  
**Aurelio Saraiva:** Porque eh porque a gente manda esse negócio desde o começo e a gente mantém a gente consegue manter consistência aí na na nas estruturas aí, né?  
   
 

### 00:11:20

   
**Jonattas Pedroso:** Угу.  
**Aurelio Saraiva:** Não precisa recriar, né? E aí sobre o que, como você comentou ali sobre cliente, né? Lead, né? Cara, mesma coisa, não acredita, tá? Eh, continua sendo leader também para internamente, tá? Eh, mesmo que esse é um negócio difícil, tá? Conceitualmente, algumas coisas são erradas, mas existe uma um entendimento claro de de algumas nomeclaturas. Então, mesmo que a gente saiba que tá errado, a gente usa elas, sabe? É padrão da Credita. Então, se você tenta mudar, eh, cara, dá muito problema. Você tem que fazer um esforço muito grande. Então, a gente sabe que lead não é cliente e cliente não é lead, né? São coisas de diferentes aí, sabe? Mas no final do dia todo mundo chama OD lead. inclusive cliente e ou chama cliente pessoas que nunca fecharam contrato com acreditas, tá? Então é meio, a gente pode até renomear isso aí para nome salvo da pessoa, eh,  
**Jonattas Pedroso:** Sim.  
   
 

### 00:12:23

   
**Aurelio Saraiva:** só  
**Jonattas Pedroso:** É porque a gente vai ter o conceito dos dois, essa é a questão, né? Porque a gente vai, qual que é a ideia também? E isso funciona muito bem, Aurélio, na parte de crossell, porque quando você tem um cliente de fato que ele tem uma relação com creditas, seja ele fechando um seguro, seja fechando auto equity, você sabe o produto que ele tem contratado. E é esse link que a gente vai fazer, por exemplo, dentro de seguros. Eu sei quando ele fechou seguros em outro momento, ou se eu tô trabalhando numa questão de renovação ou se eu tô fechando um segundo seguro com o segundo carro dele. Então eu consigo trazer condições especiais,  
**Aurelio Saraiva:** Mhm.  
**Jonattas Pedroso:** coisa que hoje a gente trata e e é uma reclamação inclusive da operação nossa, a gente trata de forma linear, né? Tipo, o cara tem que avisar pra gente e aí a gente tem que entender e aí tem que caçar o leídio perdido que ah, eu fechei o carro da minha esposa, agora eu tô fechando o meu carro. Não, na verdade o cara é um cliente, entendeu?  
**Aurelio Saraiva:** Não, não, tranquilo.  
   
 

### 00:13:21

   
**Aurelio Saraiva:** explicando só que eh que por mais que os conceitos das palavras estão estão invertidos,  
**Jonattas Pedroso:** B,  
**Aurelio Saraiva:** né, acredita a gente o pessoal da da operação  
**Jonattas Pedroso:** tá? Esse negócio de veículo, então, do asset, a gente vai ter que ajustar, então a gente vai ter que fazer porque a gente vai ter que mandar para assets já no início e não só no final, assets v0 e salvar lá no application id a gente recebe,  
**Aurelio Saraiva:** Isso. Fazendo isso aí,  
**Jonattas Pedroso:** tá?  
**Aurelio Saraiva:** a gente tá para fazer já o vínculo  
**Jonattas Pedroso:** Uhum.  
**Aurelio Saraiva:** tólic  
**Jonattas Pedroso:** Tá bom.  
**Nathalie Lopes:** Так.  
**Jonattas Pedroso:** Onde tem documentação desse negócio? Porque eu já pego para fazer isso aí, porque eu já tô fazendo justamente interação com lor da  
**Aurelio Saraiva:** o do quê? Do para mandar  
**Jonattas Pedroso:** passet.  
**Aurelio Saraiva:** pret.  
**Jonattas Pedroso:** Isso.  
**Nathalie Lopes:** Eh,  
**Aurelio Saraiva:** mandar aqui.  
**Fabiana Mendes (Fabi):** falando.  
**Nathalie Lopes:** só não era só para ver se eu entendi aqui  
**Fabiana Mendes (Fabi):** Ai,  
   
 

### 00:14:11

   
**Aurelio Saraiva:** M.  
**Fabiana Mendes (Fabi):** pode falar, Nad.  
**Nathalie Lopes:** para fechar então esse assunto. Ô Jonathan, então a gente cria a person mesmo quando é lead, né? Tipo quando eh preenche o lead personal,  
**Jonattas Pedroso:** Ah, isso já faz. Isso já faz. Isso já tá implementando,  
**Nathalie Lopes:** aí é só o ponto de cliente que a gente só cria quando ele emite a policy,  
**Jonattas Pedroso:** né?  
**Nathalie Lopes:** né? É isso aí. É que eu acho que o único ponto é o quando a gente for vincular com a low application,  
**Jonattas Pedroso:** Exatamente.  
**Nathalie Lopes:** a gente vai ter que vincular o person. Então aqui eu acho que é só mais uma nomenclatura, né? Então, tipo, vocês estavam comentando que aqui tá escrito como cliente, mas é basicamente o que que a gente vai vincular aqui com com a proposta, né? A pessoa que a gente tá vinculando com a proposta, não necessariamente ela é uma um cliente. Era  
**Jonattas Pedroso:** Não é, é mais a nomenclatura mesmo.  
**Nathalie Lopes:** isso,  
**Jonattas Pedroso:** O resto é questão dos dados, tá tranquilo. com esse asterisco aí pra placa que nem sempre a gente vai ter, tá?  
   
 

### 00:15:01

   
**Nathalie Lopes:** tá?  
**Jonattas Pedroso:** Quer dizer,  
**Nathalie Lopes:** Não.  
**Jonattas Pedroso:** na maioria dos casos não vai  
**Aurelio Saraiva:** É, é a nomenclatura é só azeitar ali uma nomenclatura que fique é neutra e tá  
**Jonattas Pedroso:** ter.  
**Aurelio Saraiva:** bom.  
**Nathalie Lopes:** Beleza. Aí acho que daqui tem esse ponto ali de assets que a gente tava conversando do veículo, mas tem esse outro ponto aqui que a gente tava discutindo também no último papo sobre o tipo do produto. Eu não sei como que a gente ficou acordado aqui para mandar essa informação. Acho que o Aurol até tinha comentado alguma coisa em relação a tags, né, para que a gente poderia passar como tag ao invés de colocar seguro seguro novo, alguma coisa assim. Eh, como que funciona essa parte da das tags para poder apresentar aqui a gente? conseguir consumir tudo no mesmo lugar.  
**Aurelio Saraiva:** Eh, application não tem tags ainda, tá? Eh, eu dei a sugestão da tag ali, né, pra gente como uma forma da gente diferenciar esses pontos aí, porque não é só os seguros que vai precisar disso, né? Eh, vários produtos precisam dessa diferenciação aí, tá? Eh, só que não sei se a gente vai conseguir fazer essas tags.  
   
 

### 00:16:11

   
**Aurelio Saraiva:** Eh, na verdade assim, fazer um point para guardar essa tag é relativamente simples, tá? Então, a gente pode usar essas tag, tá? Ô, Jonath, que que você acha? Tipo, eu pode achar que eu crio esse S point com essas tags lá e faço esse esse vínculo já. Aí eu libero a documentação para você.  
**Fabiana Mendes (Fabi):** A minha dúvida era mais ou menos, minha dúvida era mais ou menos em relação a isso também, porque tipo, nessa linha de baixo, como a gente vai ter configurado, tipo, eh, poderia ser uma coisa diferente para auto fim, outra para seguros, outra para home, enfim, né? Cada um pode ter uma informação diferente ali nessa segunda linha, a gente vai todo mundo chamar mesmo point, a mesma PI, ou cada um vai configurar o seu, a gente pode puxar de lugares distintos.  
**Aurelio Saraiva:** Eh, assim, ele vai buscar de lugares distintos, porém unificado. Tá? Porque o que acontece aqui? A gente tá trazendo todas a a o registro vem pela longation. Então ele vai fazer o filtro, ele vai retornar longe. Uma vez que eu tenho uma lista de longe, né, eu vou carregar agora os dados adicionais de acordo com o tipo da longe do registro.  
   
 

### 00:17:19

   
**Aurelio Saraiva:** Então eu vou ter uma lista lá com 10 long e eu vou vai retornar eh dados inclusive diferentes por linha, né? E aí eu vou ter que exibir essa informação aqui, né? de acordo com o tipo de de produto,  
**Fabiana Mendes (Fabi):** Então o local que vai retornar é o mesmo,  
**Aurelio Saraiva:** tá?  
**Fabiana Mendes (Fabi):** só que a gente vai passar o producte. De acordo com o producte, ele vai retornar informações diferentes,  
**Aurelio Saraiva:** Ele vai carregar, ele vai carregar os dados, sim,  
**Fabiana Mendes (Fabi):** estrutura de dados diferente,  
**Aurelio Saraiva:** vai carregar os dados sométicos,  
**Fabiana Mendes (Fabi):** tá?  
**Aurelio Saraiva:** tá? E aí, eh, eh, outra coisa também, tá? O componente aqui visual, tá? O componente visual vai mudar também o React, tá? Eu vou ter um componente de acordo com o producte, né?  
**Fabiana Mendes (Fabi):** É, essa parte eu já vi aqui,  
**Aurelio Saraiva:** Porque Ah,  
**Fabiana Mendes (Fabi):** eu até já implementei a parte de insurance aqui,  
**Aurelio Saraiva:** tá. Mas dentro de application.  
   
 

### 00:18:05

   
**Fabiana Mendes (Fabi):** não é? Uma das dúvidas que inclusive eu tinha falado com Ca mais cedo, eu ele até me perguntou se na reunião a gente ia a gente ia falar sobre isso,  
**Aurelio Saraiva:** Uhum.  
**Fabiana Mendes (Fabi):** eh,  
**Aurelio Saraiva:** Uhum.  
**Fabiana Mendes (Fabi):** justamente pra gente definir eh aonde que vão ficar essas coisas específicas de cada bu ali, né? Tipo, tem essa linha, tem um header que é diferente.  
**Aurelio Saraiva:** Tá.  
**Fabiana Mendes (Fabi):** Os filtros, por exemplo, eu até comentei lá da gente colocar também por por producte, né? colocar um,  
**Aurelio Saraiva:** Uhum.  
**Fabiana Mendes (Fabi):** aliás, por product, não, por permission, que aí às vezes a gente vai ter que criar uma permission para seguros.  
**Aurelio Saraiva:** Tá,  
**Fabiana Mendes (Fabi):** Então, essas coisas mais técnic também eu queria ver se dava tempo da gente ver.  
**Aurelio Saraiva:** tá. Não, perfeito. Eh, recomendação, tá? Tudo dentro de application, tá? Eh, por exemplo, ah, o detalhe da linha aí, o que que da linha de seguro dentro da aplication, os filtros dentro da application, tá?  
   
 

### 00:18:51

   
**Aurelio Saraiva:** O que que vai ficar fora as a o conteúdo das abas na tela mais complexa, tá? porque senão a gente começa a levar muita coisa que são muita coisa muito pequeninha, tá? Para fora do contexto. E aí a gente já começa a tornar um pouco mais complexo a gestão, até porque eh pensa que aquele componente ele deveria existir por conta própria, autossuficiente fora. Então assim, o filtro eu vou botar para fora, ele eu consigo usar em outro lugar? Não, não vou conseguir porque ele tá amarrado um application, né? O a linha aqui eu consigo para outro, cara? Eu não consigo. Ele tá amarrado a essa estrutura aqui, né? Agora o conteúdo de uma aba, né, que eu tô carregando os dados da pessoa, eu posso colocar fora. Por quê? Porque eu passo perto de ele vai carregar os dados da pessoa, né? E eu posso usar em qualquer local, né? Então é é mais nesse sentido, tá? Então essas coisas pequenas mantém dentro aqui, tá? Para simplificar o simplificar.  
   
 

### 00:19:45

   
**Aurelio Saraiva:** Se a gente vê que começa a crescer, aí a gente pensa numa outra estrutura. Então eu partiria da eh simplificar agora nesse momento, tá? Aí nada impede de vocês organizarem ali dentro, por exemplo, criar uma pastinha lá dentro do próprio projeto mesmo, dentro de de application, né, seguro, né, e separar o em termos de código, tá? Tá bom. Não, calma. É só para cá  
**Nathalie Lopes:** Outra dúvida aqui que eu não, vocês falaram aí que mudou, mas eu não sei se vocês estão falando dessa parte aqui do o front mudou. Eh, como que vai funcionar essa questão do produto, diferenciação do produto que até vocês estavam comentando de eh permissão, vai ser através de permissão, então eles vão selecionar aqui o produto. Como que vai funcionar isso?  
**Fabiana Mendes (Fabi):** Deixa eu mostrar aqui rapidinho para você entender mais ou menos como é que  
**Nathalie Lopes:** Pode pegar.  
**Fabiana Mendes (Fabi):** é. Vocês estão vendo a tela aí, ó?  
**Jonattas Pedroso:** Sim.  
**Fabiana Mendes (Fabi):** Quando a gente faz um login aqui, Nati, eh, e acessa tela inicial, ele faz um getting permissions. E aí ele vem com uma lista de permissões, tá?  
   
 

### 00:21:13

   
**Fabiana Mendes (Fabi):** Essa lista de permissões, ela vai decidir que conteúdo eu posso renderizar, editar, enfim, tudo que a pessoa que acessou aqui vai poder fazer, né? E aí a minha ideia pros filtros, né, que a gente teria aqui, seria utilizar essas permissions, porque é um componente apartado que ele só seria eh renderizado para pessoas de seguros, entendeu?  
**Nathalie Lopes:** M.  
**Fabiana Mendes (Fabi):** Porque só a gente poderia utilizar eles para filtrar, porque pros outros não faz sentido. Ninguém vai filtrar por status, né, por tipo igual a gente. Então, a minha ideia seria utilizar isso aqui para isso. E aí, uma das coisas que eu precisava tirar dúvida é essa, aonde que cria, aonde que a gente define isso aqui e como que a gente insere a lista,  
**Aurelio Saraiva:** M.  
**Fabiana Mendes (Fabi):** né, de pessoas que vão est com essa permissão. Eh, e aqui eu só para pra gente poder ver. Eh, por exemplo, aí aqui eu já configurei, ó, tipo seguros, a gente vai renderizar dessa forma aqui, né? E aí ele pega através disso aqui, ó.  
   
 

### 00:22:19

   
**Fabiana Mendes (Fabi):** Ele vê o retorno que vem da que vem do da busca desse CPF aqui. E de acordo com o dado que vem aqui, ele vai renderizar ou não essa linha. Então, é o que eu comentei, tipo, pode ter uma linha que vai tá desse jeito, mas pode ter uma linha aqui que é de home, que vai tá renderizada de outra forma, tá?  
**Nathalie Lopes:** Entendi.  
**Fabiana Mendes (Fabi):** Ele vai validar de acordo com isso daqui.  
**Aurelio Saraiva:** Uhum. Eu mandei no o link aí da do serviço de autorization,  
**Fabiana Mendes (Fabi):** Eh,  
**Aurelio Saraiva:** tá? Para onde você tem que alastrar as roles lá, né? E as permissões, né, adicionais.  
**Fabiana Mendes (Fabi):** ah,  
**Aurelio Saraiva:** A a atribuição é feita por grupo de de pessoas,  
**Fabiana Mendes (Fabi):** boa.  
**Aurelio Saraiva:** tá? Então são pessoas dentro de um grupo específico que tem acesso  
**Nathalie Lopes:** Ah, eu acho que eu vi isso aqui. Então, por exemplo, só falando, aproveitar que a gente tá falando disso, Fabi, pelo que eu vi, a gente vai ter que criar um grupo de seguros que hoje a gente não tem, e aí adicionar as pessoas.  
   
 

### 00:23:14

   
**Nathalie Lopes:** E aí a questão da Roller que a gente comentou foi que a gente não vai ter nada específico, né? Vai deixar uma genérica por enquanto, né?  
**Fabiana Mendes (Fabi):** É,  
**Nathalie Lopes:** Aí  
**Fabiana Mendes (Fabi):** tipo, entraria todo mundo no mesmo balalar,  
**Nathalie Lopes:** você  
**Fabiana Mendes (Fabi):** entendeu? Tipo, deve corretor, é, quem for vender, né, enfim, todo mundo seguros entraria nesse mesmo  
**Nathalie Lopes:** Uhum. Tá bom.  
**Fabiana Mendes (Fabi):** balai.  
**Nathalie Lopes:** Aí, só um outro ponto em relação ainda essa tela, eh, a parte ali da busca, né? A gente comentou que a gente busca também por telefone, outras coisas. Isso é editável? A gente consegue por produto também deixar essa busca por outro outras variáveis?  
**Fabiana Mendes (Fabi):** Ла.  
**Nathalie Lopes:** M.  
**Aurelio Saraiva:** Eh, mais ou menos. Personta pesquisar por outras variáveis aí, tá? Porque assim, eu posso ter múltiplos telefone entre uma mesma pessoa e ela inclusive pode estar em múltiplas pessoas também. O telefone não é, né? Não tem unicidade entre pessoas. Eh, a mesma coisa é o e-mail, tá?  
   
 

### 00:24:08

   
**Aurelio Saraiva:** Então assim, então eh Persa não suporta pesquisar por telefone, e-mail assim, porque ele pode retornar em várias pessoas, tá? Muitas pessoas mesmo. Eh, e esse é bem comum, tá? Eh, a única chave que a gente tem certeza é a CPF, tá?  
**Fabiana Mendes (Fabi):** Aí o que a gente precisaria ver nesse ponto, Aurel, é o seguinte, porque no caso de seguros, a gente teria que disponibilizar uma busca eh inclusive sem o CPF. Tipo, eu não sei qual que é o CPF, mas eu quero puxar todo mundo que tá com status, eh, por exemplo, seguro novo criado,  
**Aurelio Saraiva:** Não,  
**Fabiana Mendes (Fabi):** entendeu?  
**Aurelio Saraiva:** aí até aí tudo bem, tá? E você vai pesquisar, você vai retornar todo mundo que tá com status novo, porque ele vai direto na L Playation, tá? Então você consegue fazer uma listagem. O ponto é eh dessas pessoas eu tenho que filtrar por filtrar pela eh dessas propostas eu tenho que filtrar por dados da pessoa, sabe? Aí eu começo a aumentar eh aí o nível de complexidade, porque eu ter que pesquisar num ponto primeiro e retornar no outro.  
   
 

### 00:25:14

   
**Aurelio Saraiva:** Só que ele vai retornar um monte de dados que não necessariamente você vai conseguir vincular as propostas.  
**Fabiana Mendes (Fabi):** Então aquele outro tipo de busca não seria um problema. O problema realmente é a gente adicionar alguma outra coisa aqui que não seja D ou  
**Aurelio Saraiva:** É, e assim eh,  
**Fabiana Mendes (Fabi):** CPF.  
**Aurelio Saraiva:** vou e assim, e até vou vou trazer o ponto de vista, a gente tem um da acreditas em si, tá? acreditas no na parte de financiamento, né? Eh, se a pessoa tá no telefone em qualquer tipo de suporte e ela não for conhecer nenhum o CPF dela, ela não deveria nem ser atendida, porque a gente tá falando de um produto financeiro em si, né? Então, se a pessoa não conseguiu confirmar nem o próprio CPF, né? Então, o consultor interno ele também não deveria nem chegar nessa pessoa, tá? e não deveria nem conseguir. Então, não sei, vale a reflexão aí no nos em seguros, tá? Eh, pode ser cenário diferente, mas se a pessoa tá num atendimento, ela não forneceu o próprio CPF, né? Eh, a gente não deveria nem tá consultando os dados, né?  
   
 

### 00:26:19

   
**Nathalie Lopes:** Não, beleza. Acho que isso aqui é mais também pra gente alinhar, porque a gente vai também fazer essa parte de comunicação. Então, ah, chegou no WhatsApp, né?  
**Aurelio Saraiva:** Ah.  
**Nathalie Lopes:** Quais são os dados que eu tenho? Inicialmente a gente não teria, só teria telefone, tá? Então, por isso que eu tô perguntando. Mas aí eu já coloco isso como um item obrigatório, a gente pegar o CPF dentro do dos contatos que a gente vai receber, mas era só para saber se a gente conseguia ou não. Mas aí, já que não dá, eu vou vou ter que colocar incluir isso dentro dos contatos que a gente recebe de WhatsApp, né? a gente solicitar isso ou então consultar via alguma para através do telefone buscar, né? Eu vou ver ali com o time de  
**Aurelio Saraiva:** É assim, não, não é que não dá, tá?  
**Nathalie Lopes:** comunication.  
**Aurelio Saraiva:** É assim, não temos recurso hoje dentro de person para pesquisar por esses dados, né? E até porque vai retornar uma cardinalidade alta de dados aí, tá? eh na hora de retornar,  
**Nathalie Lopes:** Угу.  
**Aurelio Saraiva:** o que pode tornar essa busca quase que inútil, né, para vocês. Então, tem que analisar um pouquinho mais eh eh como vai implementar, né, e até mesmo se o esforço vai valer a  
   
 

### 00:27:15

   
**Jonattas Pedroso:** Não entendi esse pede o CPF. É, a gente pede o CPF no  
**Aurelio Saraiva:** pena.  
**Nathalie Lopes:** Não,  
**Jonattas Pedroso:** Lform.  
**Nathalie Lopes:** mas aqui o ponto de até que, por exemplo, pro, vamos supor que é o consultor de vendas, hoje a venda,  
**Jonattas Pedroso:** Uhum.  
**Nathalie Lopes:** ele só vai receber o lead quando o lead mandar uma mensagem no WhatsApp e aí vai cair para ele. Aí no fluxo que ele tá caindo pro WhatsApp,  
**Jonattas Pedroso:** Tá.  
**Nathalie Lopes:** a única informação queia é é o telefone,  
**Jonattas Pedroso:** Ah, busca. Tá bom, entendi.  
**Nathalie Lopes:** é como ele acharia o lead, entendeu?  
**Jonattas Pedroso:** Ah, tá. Não, beleza.  
**Nathalie Lopes:** Aí aqui o que eu vou ter que alinhar com o time de communication é que eles vão ter que ou criar alguma mensagenzinha ali para pedir o  
**Jonattas Pedroso:** Aí,  
**Nathalie Lopes:** CPF ou então eles conectarem alguma PI para buscar de pers alguma coisa para buscar o  
**Jonattas Pedroso:** sim. É que eu tinha entendido outra coisa que eu concordo com o falou.  
**Nathalie Lopes:** CPF.  
**Jonattas Pedroso:** Se a gente não valida o CPF, beleza, mas a gente na prática já validou o CPF.  
   
 

### 00:27:59

   
**Aurelio Saraiva:** Não,  
**Nathalie Lopes:** Ah,  
**Aurelio Saraiva:** não,  
**Nathalie Lopes:** iso.  
**Aurelio Saraiva:** não, não é validar, né? A pessoa entra em contato, né? E e se a pessoa que tá entrando em contato sobre alguma proposta, ela não consegue nem fornecer o próprio do CPF dela, então a gente não deveria dar nenhum tipo de atendimento para ela.  
**Jonattas Pedroso:** Sim.  
**Aurelio Saraiva:** Quase,  
**Jonattas Pedroso:** Aí no caso ela teria que fornecer pelo WhatsApp pra gente fazer a busca aqui.  
**Aurelio Saraiva:** ela deveria fornecer algum canal, ela tinha confirmar.  
**Nathalie Lopes:** Isso.  
**Aurelio Saraiva:** Falta o CP hoje é padrão para qualquer coisa,  
**Jonattas Pedroso:** Uhum.  
**Aurelio Saraiva:** né?  
**Jonattas Pedroso:** Sim.  
**Nathalie Lopes:** Beleza. Aí só para fechar aqui então essa parte da busca, OK? E aí, se a gente não buscar por nada, é possível fazer deixar igual a Fabi comentou, a gente só utilizar os filtros sem utilizar essa busca e aí o filtro aparecer aqui uma listona de tipo, ah, todos os leados que estão, sei lá, status criado, né? Isso vai ser possível também.  
**Aurelio Saraiva:** É sim, até isso aí, até porque eh se eu não me engano, né, eu acho que essa tela aí ela vai carregar vazia, tá?  
   
 

### 00:28:50

   
**Aurelio Saraiva:** Nunca carrega dados, né? Então você sempre tem que iniciar com alguma coisa, alguma pesquisa lá no CPF ou usar o filtro,  
**Nathalie Lopes:** Tá bom,  
**Aurelio Saraiva:** né?  
**Nathalie Lopes:** fechou.  
**Aurelio Saraiva:** Me me confirma depois aí, ô Caval, mas só pra gente lembrar,  
**Jonattas Pedroso:** É, mas pela lógica sim, né? Porque se você busca pelo ID pelo sequência,  
**Fabiana Mendes (Fabi):** Ela carrega assim,  
**Aurelio Saraiva:** né?  
**Jonattas Pedroso:** é,  
**Fabiana Mendes (Fabi):** ó.  
**Jonattas Pedroso:** não tem como trazer um um CPF defult, né?  
**Aurelio Saraiva:** Uhum.  
**Kauan Takeda:** Não sei como ficar essa parte do filtro carregando todo mundo, né, com com o criado ou algum outra, algum outro filtro aí sem passar uma ID, o CPF,  
**Aurelio Saraiva:** É, talvez tenha que falar  
**Kauan Takeda:** não sei em qual. Uhum. Talvez precisa dar uma mexida.  
**Jonattas Pedroso:** É, mas eu acho que não é dor não, tá Cal pessoal filtrar ali,  
**Kauan Takeda:** Угуm.  
**Jonattas Pedroso:** sabe? Carregar do mesmo jeito que já tá, depois entra lá no filtro e busca por criado, por exemplo.  
   
 

### 00:29:39

   
**Jonattas Pedroso:** Acho que isso não é uma dor, não, tá?  
**Nathalie Lopes:** Não, acho que o que ele comentou de que não dá para filtrar se não se não buscar alguma informação do lead,  
**Fabiana Mendes (Fabi):** Não,  
**Nathalie Lopes:** né?  
**Fabiana Mendes (Fabi):** é porque da forma como tá hoje é o seguinte,  
**Kauan Takeda:** Ah.  
**Fabiana Mendes (Fabi):** você digita o CPF aqui e a estrutura aqui ela é alimentada pela pelo resultado dessa busca, entendeu? A estrutura que que foi criada, ela não tá esperando um outro tipo de busca para alimentar a mesma tabela. É isso que o C tá falando, né, Ca?  
**Kauan Takeda:** E como nem existe componente filtro, né,  
**Fabiana Mendes (Fabi):** Isso aí o que a gente precisa implementar é isso, é um novo tipo de busca para alimentar a mesma tabela,  
**Jonattas Pedroso:** Uhum.  
**Aurelio Saraiva:** Uhum.  
**Fabiana Mendes (Fabi):** entendeu?  
**Jonattas Pedroso:** Sim.  
**Aurelio Saraiva:** Ah, beleza. Isso aí tranquilo. Tá. Próximo item aí pra gente ver.  
**Fabiana Mendes (Fabi):** Você tem mais algum, né? Tip para passar,  
   
 

### 00:30:26

   
**Nathalie Lopes:** Não, acho que nessa tela aí tá  
**Fabiana Mendes (Fabi):** tá? Aí tá aqui, ó, que eu queria tirar a dúvida também é o seguinte,  
**Jonattas Pedroso:** Так.  
**Fabiana Mendes (Fabi):** porque aqui a gente já tem implementado tipo um clique aqui que vai para essa tela, certo? Eh, o que que seria melhor? Eu queria até entender com você com com Aurélio, eh, a gente fazer um redirect para uma outra tela exclusiva para seguros ou a gente personalizar fazendo condicionais, porque aqui, por exemplo, esse header, ele vai ser diferente para seguros também. Não vai ser detalhes da proposta, por exemplo, vai ser uma uma outra coisa, porque aqui a gente vai ter uma página que vai mostrar um monte de cotações de produtos diferentes. Tem o produto A, produto B, produto C. Deixa eu ver se eu consigo encontrar  
**Aurelio Saraiva:** Tá. Não,  
**Fabiana Mendes (Fabi):** aqui,  
**Aurelio Saraiva:** eu eu lembro a tela ali já assim. Fabi assim, o ideal é manda pra mesma tela,  
**Fabiana Mendes (Fabi):** ó,  
**Aurelio Saraiva:** tá?  
**Fabiana Mendes (Fabi):** porque aí a gente vai ter que fazer um condicional pro título, um condicional para esse aqui, porque tem um monte de tag diferente,  
   
 

### 00:31:22

   
**Aurelio Saraiva:** Eh,  
**Fabiana Mendes (Fabi):** depois tem abas diferentes. Então eu tô pensando se não seria melhor uma outra tela do que ficar colocando condicional em tudo, sabe?  
**Aurelio Saraiva:** tá. Eh, desde assim, talvez, eh, faz sentido, né? Eh, acho que desde que eu acho que talvez esteja dentro da mesma estrutura de application ali, tá? E a gente reaproveite alguma algumas estruturas aqui. Claro, o conteúdo da aba tá fora do do conteúdo ali, né? Como tal, talvez organizar internamente, dá para pensar em ter menos condicionais aí, né? E ter tipo layouts definidos dessa tela já estrutura. Aí tem que ver como organizar aí, né? Pode trocar uma ideia com o CBA aí, a gente vocês vê como como estruturar, tá? Eh, eu só não queria deixar muito longe de application esse processo, porque quando a gente precisar mudar de layout, mudar a estrutura, eh, a o negócio tá espalhado, né? E aí a gente não consegue fazer as alterações, né?  
**Jonattas Pedroso:** Ô, Fabi, mas isso seria na ideia antiga que a gente tá falando do portal de operações, né?  
   
 

### 00:32:43

   
**Jonattas Pedroso:** por exemplo, esses dados de cotação, Porto Seguro e tal, a gente não teria mais  
**Fabiana Mendes (Fabi):** Hum, mais ou menos, pelo que eu entendi,  
**Jonattas Pedroso:** aí  
**Fabiana Mendes (Fabi):** eh, beleza essa questão das ofertas, sim, mas a gente ainda vai ter dados aqui que é exclusivos do que são exclusivos do do corretor, né? Tipo, algumas coisas só ele vai poder ver.  
**Jonattas Pedroso:** tipo evento histórico,  
**Fabiana Mendes (Fabi):** E aí, histórico.  
**Jonattas Pedroso:** beleza?  
**Fabiana Mendes (Fabi):** Isso.  
**Jonattas Pedroso:** Mas, por exemplo,  
**Fabiana Mendes (Fabi):** E esse header também aqui,  
**Jonattas Pedroso:** dado até para até para explicar pro pro  
**Fabiana Mendes (Fabi):** tipo, vai ser assim, né?  
**Jonattas Pedroso:** pessoal aqui, a gente tá tirando um pouco essas informações do portal de operações e jogando na jornada online, tá? Por quê? Quando a gente olhou isso aí, gente, é o Aurel que conhece isso aí tá meio com cara de OGM, a gente tá meio que duplicando o OGM aí dentro porque tem muita informação  
**Aurelio Saraiva:** Ja.  
**Jonattas Pedroso:** de ofertas e principalmente coisas de pós-venda.  
   
 

### 00:33:41

   
**Jonattas Pedroso:** Então a nossa ideia é transformar isso 100% na jornada autoserviço pro cliente  
**Fabiana Mendes (Fabi):** Yeah.  
**Jonattas Pedroso:** preencher, pro cliente visualizar e principalmente o consultor poder visualizar o que o cliente está vendo com permissionamento diferente, senão a gente vai duplicar. Essa é a preocupação, porque o desenho original a gente colocou um monte de campo que é o que a pessoa,  
**Aurelio Saraiva:** M.  
**Jonattas Pedroso:** a galera usa para trabalhar, entendeu? Então a gente tá meio que duplicando a gem num lugar novo. Isso gerou, levantou um pouco a nossa orelha, né?  
**Aurelio Saraiva:** É, então esse foi um direcionamento que eu dei, por exemplo, quando a gente tava fazendo a a nova esteira de autoec ali, né? eh que eu falei assim, eh eu falei exatamente com essas palavras para várias pessoas, tá gente? assim, eh, não me interessa, né, eh, se o, eh, se aquela informação, se o consultor precisa daquela informação ou não precisa daquela informação para trabalhar, eh, ou se, eh, tipo, se o consultor ele vai conseguir fazer as ações ali, assim, eu não vou não quero construir uma tela para ele, sabe?  
   
 

### 00:34:51

   
**Aurelio Saraiva:** Eu não quero um consultor, eu não quero uma pessoa ali trabalhando na nessa tela. Então eu não para para mim assim, eu não quero gastar tempo, tá? Aí eu não quero gastar tempo querendo filtro pro consultor, sabe? Eh, por telefone,  
**Jonattas Pedroso:** Mhm.  
**Aurelio Saraiva:** por e-mail, por CPF, por status, um monte de coisa. Porque assim, ele não, para mim o consultor não deveria, a gente não devia estar trabalhando para fazer eh ferramenta para eles, não deveria estar criando, por exemplo, um monte de coisa na dentro da da tela de detalhes da proposta, né, porque torou conseguir fazer recálculo, dados, fazer um monte de coisa. Por quê? Porque a partir do momento que eu faço isso, tá, dentro da nova estrutura que eu do auto é que eu dei, tá, gente? A partir do momento que eu faço isso, eu começo a entregar, eu começo a focar muito mais em como resolver os problemas do consultor do que como resolver resolver o problema do cliente, tá? Porque assim, eh, quem que vai ser maior demandante aqui dentro da Credit? Cara, vai ser o consultor, ele vai reclamar, olha só, o campo não tá funcionando, o botão não tá funcionando, vai muita coisa.  
   
 

### 00:35:54

   
**Aurelio Saraiva:** Aí a gente começa a fazer lá, ah, agora coloca mais esse campo, coloca essa regra, coloca esse botão aqui, né? Porque o consultor interno tá mandando. Só que assim, a gente não parou para pensar como que eu resolvo isso na ponta pro cliente se resolver sozinho. Eu devia o foco, eu tirei o foco do cliente e e coloquei o foco no consultor. Não significa que eu eu esqueci o cliente. Só que eu eu apenas tô olhando o cliente como eh como uma peça de conversão para converter ele, né? e não como um cliente para tentar fazer com que ele se resolva sozinho. Sabe por quê? Porque o meu cliente deixou de ser o o cliente, né, o cliente terno, ele passou seu cliente interno. Então esse é um ponto que tem que tomar bastante cuidado aí com como a gente vai construir as ferramentas internas, sabe, cara? Assim, fazer o mínimo necessário paraa operação. Se ela vai ter trabalho, eh, tudo bem,  
**Andre Da Silva Cardoso:** M.  
**Aurelio Saraiva:** sabe por quê? Porque o trabalho dela deveria ser substituído daqui a se meses.  
   
 

### 00:36:53

   
**Aurelio Saraiva:** Se meses não, daqui a um mês. Eu deveria estar trabalhando ferramentas para não precisar daquela daquela ação manual ali, tá? Então esse é um ponto que talvez você deveriam levar talvez para seguro,  
**Andre Da Silva Cardoso:** Да.  
**Aurelio Saraiva:** sabe? Se focar em nas ferramentas de backoffice, cara, daqui a daqui a se meses se replicaram a solução atual e você não vão conseguir olhar para self service.  
**Jonattas Pedroso:** Não foi o mesmo direcionamento que a gente deu aqui,  
**Aurelio Saraiva:** Sì.  
**Jonattas Pedroso:** a mesma coisa. Por isso que a gente vai levar tudo pra jornada online. Quando a gente olhou essa tela inicial, que eu acho que tá no canto direito da tela da Fabia aí, eh, meu, isso aqui é o OGM com facelift e a gente cortou. Então, por isso que eu até perguntei essas coisas de ofertas assim e tudo mais, meu, vamos jogar tudo pra jornada online. E o que que a gente tá usando de estratégia pro consultor ter autonomia e conseguir atuar é ele acessar a mesma tela que o cliente acessa. Ele meio que tem um modo supervisor sobre a tela. Então, a mesma oferta que o cliente está vendo na tela de oferta lá, segurou, vocês podem cotar agora, o consultor vai acessar pela mesma tela,  
   
 

### 00:37:54

   
**Aurelio Saraiva:** M.  
**Jonattas Pedroso:** pelo mesmo link e ali ele vai poder recalcular também, da mesma forma que o cliente também vai. Então a gente tá dando toda a ferramenta e a força ali pro cliente e também pro consultor fazer  
**Aurelio Saraiva:** M.  
**Jonattas Pedroso:** o trabalho. Mas assim, o foco é o cliente. Então aí a gente, por isso que esse monte de informação a gente não vai ter, a gente quer deixar o mínimo possível, que eu acho que essa questão do histórico e tudo mais e talvez esse cabeçalho, né,  
**Andre Da Silva Cardoso:** بس  
**Jonattas Pedroso:** Fabi, ali de cima que tem as taginhas, né,  
**Aurelio Saraiva:** Угуm.  
**Fabiana Mendes (Fabi):** Isso que eu tenho certeza aqui,  
**Jonattas Pedroso:** o restante  
**Fabiana Mendes (Fabi):** eu acho que vai ser só esse cabeçalho essa questão que eu falei, né,  
**Jonattas Pedroso:** Sim.  
**Fabiana Mendes (Fabi):** que vai que nosso vai ter mais tags, mas de resto aqui eu acho que teria só esse aqui, ó, que a gente tinha falado, que é tipo um resumo da compra com com campo de vistoria e transmissão.  
**Jonattas Pedroso:** até o online,  
**Fabiana Mendes (Fabi):** ou talvez nem isso,  
   
 

### 00:38:38

   
**Jonattas Pedroso:** até o online nem isso.  
**Fabiana Mendes (Fabi):** na verdade,  
**Aurelio Saraiva:** É,  
**Fabiana Mendes (Fabi):** porque a gente teria só os links para ir  
**Jonattas Pedroso:** O a gente vai ter link daí a forma que você falou, a gente falou também de uma outra forma, falou assim: "Não importa se o consultor vai dar três ou quatro cliques para ver a mesma informação.  
**Aurelio Saraiva:** também não me interessa.  
**Jonattas Pedroso:** Beleza, ele clica.  
**Aurelio Saraiva:** Так.  
**Jonattas Pedroso:** Ah, mas seria melhor tá aí porque ele diminui o clique". Não, não importa. Ele vai ter um link que ele clica aí, por exemplo, ele vai ver exatamente a oferta que o cliente fechou, que é o resumo da oferta, mas é a tela do cliente, entendeu? Então assim, vindo para um lado, pro outro, não importa, o foco é o cliente final. Então,  
**Aurelio Saraiva:** É,  
**Jonattas Pedroso:** por isso que esse monte de informação a gente não vai  
**Aurelio Saraiva:** e assim e o eh e assim e e outra coisa assim eh na hora que você  
**Jonattas Pedroso:** ter.  
**Aurelio Saraiva:** estiverem fazendo, por exemplo, as definições aí, tá, cara, tem uma coisa que a gente tá discutindo muito aqui, é, eh, cara, a gente não quer colocar eh foco, tá, em construir ferramenta pro consultor.  
   
 

### 00:39:31

   
**Aurelio Saraiva:** Então, se eu tô gastando, se eu tô gastando muito tempo construindo uma tela de backoffice, tá? Eu tô no caminho errado. Por quê? Porque, eh, em seis meses a gente não deveria ter mais tela de backoffice. Eu não deveria mais ter um uma pessoa trabalhando ali,  
**Jonattas Pedroso:** M.  
**Aurelio Saraiva:** sabe? Atende todas as casas, não, não atende, tá? Mas assim, o nosso foco deveria tá em como matar essas telas. Eu não quero ter essas telas dentro da Creditas. Isso a gente tem discutido bastante ali. O André tá tá de prova aí, né, eh, de como é que a gente usa a IA para fazer esses processos, tá? E eu eu não tem pessoas tá trabalhando no no nessa nessa frente, tá? Então, eh, a gente tá evitando ao máximo ter qualquer tipo de de esforço altíssimo com ferramentas de internas, tá? E essa mesma discussão vai chegar também para vocês, tá gente? Eh, em alguns fóruns aí.  
**Jonattas Pedroso:** Угу.  
**Aurelio Saraiva:** vai rolar monográficos, tá?  
   
 

### 00:40:30

   
**Aurelio Saraiva:** Eh, vai ser questionado, por exemplo, portal de operação que vocês citam ali um monte de coisa e assim com toda certeza o Sérgio e Forcando vão questionar o quanto que de esforço vocês estão colocando em cima de uma ferramenta que deveria morrer em se meses, tá? Então, só esse essa reflexão para vocês aí trabalhar, tá? Não não quero mudar nada do que vocês estão fazendo agora, tá? Só para vocês ficarem radar,  
**Jonattas Pedroso:** Não, mas já tem essa discussão semana passada disso aí.  
**Aurelio Saraiva:** tá?  
**Jonattas Pedroso:** A gente mudou todo esse design aí, a gente não vai fazer mais nada disso, não. Tem muita coisa.  
**Nathalie Lopes:** É basicamente a tela com link para pra jornada lá, que é a mesma do cliente.  
**Jonattas Pedroso:** Uhum. Fechamos,  
**Kauan Takeda:** Pode deixar.  
**Aurelio Saraiva:** Eu também,  
**Jonattas Pedroso:** gente. Temos mais  
**Aurelio Saraiva:** eu também preciso.  
**Fabiana Mendes (Fabi):** Acho que sim,  
**Aurelio Saraiva:** Mas o,  
**Fabiana Mendes (Fabi):** né?  
**Aurelio Saraiva:** gente, mas o Kauan consegue ajudar você,  
**Jonattas Pedroso:** dúvidas?  
**Fabiana Mendes (Fabi):** Nós também precisamos.  
**Aurelio Saraiva:** tá,  
**Fabiana Mendes (Fabi):** Uhum.  
**Aurelio Saraiva:** Fab?  
**Fabiana Mendes (Fabi):** É aquela tem só uma definiçãozinha ali de de localização mesmo ali, mas acho que a gente pode tratar assim, eu mando lá certinho, só pra gente definir onde vai ficar, se é dentro do de um pacotinho que tá dentro de application ou se é fora. Mas a gente consegue ver isso assim. Tá tranquilo. A gente tem uma outra agora também já tá para começar, mas aí eu mando lá o printzinho e a gente faz essa definição, porque aí já fica fixo para todo mundo.  
   
 

### A transcrição foi encerrada após 00:42:25

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr