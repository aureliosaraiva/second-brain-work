# ð Observações  

 17 de mar. de 2026

## Semanal CJ Tools \<\> Business Platform

Convidados [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com)

Anexos [Semanal CJ Tools \<\> Business Platform](https://www.google.com/calendar/event?eid=MDUzNnRzY2s2Z2k1ZTE1dGtnY25lOWtlMHJfMjAyNjAzMTdUMTQzMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.wbhleiewcrw3) 

  

### Resumo

O alinhamento inicial da equipe revisou a arquitetura do novo sistema de busca de LAP para o Q1, definindo a estrutura detalhada da proposta e as abas iniciais.  
  
**Estrutura Inicial de LAP**  
A equipe planeja encaixar o desenvolvimento da nova tela de LAP no Q1, aproveitando o espaço da implementação da Creia. A tela V1 utilizará a estrutura do Autofim, exibindo um campo de busca e um filtro para o estado inicial, e o resultado da proposta após a pesquisa.  
  
**Detalhes da Proposta V1**  
Foi definido que os campos de dados não serão editáveis diretamente pelos consultores, mas sim por meio de uma calculadora separada. Decidiu-se que a funcionalidade de descarte de proposta não será incluída na primeira versão, embora um espaço tenha sido reservado.  
  
**Priorização e Roadmap V1**  
Os itens cruciais para a V1, com previsão de entrega em 6 de abril, incluem a busca por CPF, resumo da proposta, condições da proposta e a timeline básica de steps. Foi solicitada uma aba separada para exibir as políticas executadas para a proposta, restrita à equipe de formalização.

### Detalhes

  - **Alinhamento Inicial e Próximos Passos**: O encontro foi iniciado para um alinhamento sobre o progresso da equipe, seguindo a estrutura de um alinhamento de equipe \*in-person\*. Foi sugerido que a Erika Miwa Takahama mostrasse as telas de busca de \*LAP\* (Loan Application) para validação, caso outros participantes entrassem, o que foi confirmado ([00:00:00](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.cwh78fvci84)). A equipe pretende encaixar o desenvolvimento da nova tela no Q1, aproveitando o espaço remanescente após a implementação da \*Creia\* na tela principal ([00:04:04](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.qhec2gpzog5o)).
  - **\*\*Visualização da Busca de \*LAPs\* (V1)\*\***: Erika Miwa Takahama compartilhou o modelo de estrutura, que é baseado no sistema \*Autofim\*, para o novo sistema de busca de \*LAPs\*. A tela inicial exibirá a busca de todas as \*LAPs\*, incluindo um campo de busca e um filtro, mostrando um \*state\* antes da pesquisa. Após a pesquisa, o resultado da proposta será exibido e, ao clicar na linha da proposta, os detalhes serão abertos ([00:05:43](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.t5l06kbsmocd)).
  - **Estrutura dos Detalhes da Proposta (V1)**: A seção de detalhes começa com um resumo da proposta, contendo informações como nome, CPF, ID, produto, finalidade, versão e datas de criação/atualização, além do \*status\*. A estrutura detalhada segue o padrão \*drop-down\* do \*Autofim\*, com campos inicialmente desabilitados para edição, mas prontos para habilitação futura. Os detalhes incluem as condições escolhidas, taxa, custo efetivo total, totais e componentes, parâmetros de cálculo e limites ([00:06:56](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.hcmj58ddxec0)).
  - **Detalhes de Dados Pessoais (V1)**: A aba de dados pessoais exibirá a \*person\* (pessoa) associada à proposta, e em casos de mais de uma pessoa, como um garantidor ou cônjuge, todos os dados seriam mostrados. O clique nos detalhes expandiria para dados pessoais, de contato, endereço e pagamento ([00:08:08](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.heuj6w5k9wa2)) ([00:12:25](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.vntab5cmo7nu)). Foi implementado um ícone de link externo para que, ao clicar, a pessoa possa abrir o \*personal hub\* ([00:12:25](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.vntab5cmo7nu)).
  - **Implementação de Descarte e Priorização no Desenvolvimento**: Um ponto de discussão no \*in-person\* foi a ação de "descartar proposta", mas foi decidido que esta funcionalidade não seria incluída na primeira versão, embora um espaço para isso tenha sido mostrado ([00:08:08](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.heuj6w5k9wa2)) ([00:10:21](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.4sz17lleqi3n)). O desenvolvimento será realizado da esquerda para a direita, começando com os detalhes da proposta e adicionando conteúdo ao longo do tempo. Foi notado que dados de pagamento também não são prioritários e podem ser implementados em uma fase posterior ([00:09:17](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.1phrzniwomwp)) ([00:15:17](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.9f9h8t595ogv)).
  - **\*\*Sugestões para o Layout e Campos \*Read-Only\*\*\***: Renan Santos sugeriu que os campos que não permitem edição utilizem o formato \*read-only\* em vez de \*disabled\*, pois este último pode ficar acinzentado, prejudicando a visualização. A diferença é que o \*read-only\* se parece com um campo normal, mas não permite edição ([00:11:25](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.60iycz6unzwe)).
  - **\*\*Questões Sobre Garantia em \*Auto Application\*\*\***: Foi esclarecido que, no escopo da \*loan application\*, haverá apenas uma garantia, então não é necessário se preocupar com listas de garantias no momento. Contudo, Erika Miwa Takahama mencionou que a estrutura foi pensada de forma agnóstica para permitir futuras versões com múltiplos itens, se necessário ([00:11:25](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.60iycz6unzwe)).
  - **Mecanismo de Edição e Calculadora**: Aurelio Saraiva explicou que os campos listados não devem ser editáveis diretamente pelos consultores. A necessidade de edição é resolvida com a abertura de uma calculadora, onde novos \*inputs\* de cálculo são inseridos, e o resultado substitui os valores exibidos ([00:13:24](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.o0ducxgx4w8y)). Erika Miwa Takahama concordou que, com isso, os campos podem ser apenas texto para visualização, e a calculadora pode ser colocada ao lado para as alterações ([00:14:26](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.3h5rxb6k3crh)).
  - **Aba Separada para Dados de Pagamento/Bancários**: Aurelio Saraiva insistiu que dados de pagamento devem ter uma aba exclusiva, separada dos dados pessoais. Essa aba deve incluir informações além dos dados da conta, como a pessoa que está recebendo o valor, validação da conta e futuras informações sobre pagamentos e comprovantes ([00:15:17](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.9f9h8t595ogv)).
  - **\*\*Timeline e Histórico de Etapas da \*LAP\*\*\***: O histórico deve ser implementado como uma \*timeline\* focada nas etapas do processo da \*LAP\* (process \*timeline\*), sendo o item mais crucial para o time de CX ([00:16:10](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.ii19zwolmmgs)). Foi reforçado que o histórico deve registrar apenas as mudanças de \*step\* da \*LAP\*, e não alterações em dados editados (como a troca do nome de uma pessoa), pois a rastreabilidade dessas edições já existe na \*person\* ([00:17:03](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.4mbiajad1zcd)).
  - **Necessidade Futura de Histórico Mais Abrangente**: Renan Santos levantou a questão de que o histórico talvez precise ser mais complexo no futuro para o time comercial, que depende de \*timeline\* para entender eventos externos à mudança de \*step\*, como a rodagem de uma análise de crédito ou alteração de renda ([00:18:57](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.wnyjpof7zkdg)). Contudo, Aurelio Saraiva sugeriu adiar a implementação de um histórico abrangente até que a necessidade de negócios surja, para evitar a replicação de ineficiências de sistemas existentes ([00:19:48](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.f48qthi4xrao)).
  - **Aba de Políticas e Permissão de Acesso**: Aurelio Saraiva solicitou uma aba para exibir todas as políticas executadas para a proposta, similar ao que existe no consignado ([00:21:48](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.hmel7q2q65n2)). O acesso a esses detalhes de política será restrito ao time de formalização ([00:22:46](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.wbsv6a5dxgs7)). Foi confirmada a existência de controle de permissão que será implementado futuramente, seguindo o modelo \*Autofim\* ([00:23:34](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.v69zoqozuj0l)).
  - **Previsão para Documentos Digitais e Biometria**: Foi sinalizada a necessidade de abas para documentos digitais da proposta e informações de biometria. Embora o time de fraude precise acessar diretamente o \*face match\*, o documento físico e o resultado da biometria, esses itens podem ser priorizados para depois se não forem essenciais para a V0 ([00:23:34](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.v69zoqozuj0l)) ([00:25:20](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.36zcdqoozomd)). Foi sugerida uma aba específica para documentos e outra para biometria ([00:26:19](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.x678osbd2gp4)).
  - **Previsão de Abas para Contrato e Comunicação**: A estrutura da página deve prever espaço para abas futuras, incluindo uma aba de contrato com informações sobre a emissão, assinatura e opção de \*download\*. Outras abas, como comunicação (com mensagens enviadas manualmente ou pelo sistema) e até mesmo cartão de crédito, podem surgir, o que exige um \*layout\* flexível ([00:26:19](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.x678osbd2gp4)) ([00:27:57](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.h7ijsltqmulz)).
  - **Disponibilidade dos Dados para Consumo**: Tulio Coelho Lemos Freitas questionou se os dados a serem exibidos já estão disponíveis. Aurelio Saraiva confirmou que os dados da \*person\*, da proposta (\*price\*) e do veículo (\*assets\*) já estão disponíveis via serviços ([00:27:57](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.h7ijsltqmulz)). A \*timeline\* de etapas da \*LAP\* também está disponível para ser feita ([00:29:06](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.w81y9xb35ymg)).
  - **Escopo e Flexibilidade da Nova Arquitetura**: Renan Santos esclareceu que a nova arquitetura da \*Acreditas\* é para todos os produtos de empréstimo (Auto \*Equity\*, Home, Benefícios), sendo o Auto \*Equity\* o projeto piloto ([00:29:54](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.9s1bjla7v4lb)). O \*layout\* deve ser genérico, flexível e modularizado, permitindo que o conteúdo de cada aba se adapte ao produto (ex: \*asset\* de Auto é um carro, \*asset\* de Home é uma casa) ([00:30:47](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.xpgd5zh4lqfs)).
  - **Divisão de Responsabilidades Futuras**: No médio e longo prazo, a manutenção da estrutura da \*LAP\* não deve permanecer totalmente com o \*CJ Tools\*. O \*CJ Tools\* construirá a estrutura básica, mas cada time se tornará responsável por um bloco, como o time de Auto \*Equity\* por dados pessoais e veículos ([00:34:39](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.nwqpejgr7y9h)).
  - **\*\*Definição de \*Stakeholders\* e Padronização Visual\*\***: Renan Santos e Aurelio Saraiva foram confirmados como os \*stakeholders\* de primeiro nível para dúvidas durante a construção ([00:35:42](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.bpz4z5x07exy)). A equipe de \*CJ Tools\* deve também manter a padronização de \*layout\* e código, criando componentes e padrões de design no Figma, para que os times possam replicar ([00:36:40](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.hur6usdz4qbu)).
  - **Roadmap e Prazos de Entrega (V1)**: A equipe do \*CJ Tools\* fará um \*roadmap\* das entregas, mas Andre Da Silva Cardoso expressou preocupação com o \*throughput\* do time e a complexidade das entregas, indicando que o \*roadmap\* inicial pode não ter datas muito fixas ([00:39:42](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.khgjlsp9jj7g)) ([00:43:45](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.wdie2p6n1re6)). A primeira entrega (V1) está prevista para 6 de abril ([00:41:11](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.k5eyakyyjs9j)).
  - **Itens Inegociáveis para a V1**: Os itens inegociáveis para a entrega de 6 de abril são: funcionalidade de busca por CPF, resumo da proposta (\*header\*), condições da proposta e a \*timeline\* básica de \*steps\*. Esses itens são cruciais para que o time de CX possa, pelo menos, saber da existência e do \*status\* da proposta ([00:45:24](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.ejxy9nm162m9)) ([00:47:11](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.275t9zmtv4zx)).
  - **Priorização de Demandas e Disputa de Frentes**: Andre Da Silva Cardoso tem outras priorizações concorrentes, como a conexão com a \*Creia\* e demandas de formalização, o que será levado ao Maçã para redefinição de prioridades ([00:49:53](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.q6nbkrgelxwu)). Aurelio Saraiva sugeriu conversar com o Maçã sobre a necessidade de dividir o \*CJ Tools\* em frentes para não competir com demandas \*catwalk\* ([00:53:22](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.lwezwqsk0c0w)).
  - **Visão Estratégica sobre o Portal de Operações**: Tulio Coelho Lemos Freitas compartilhou que, em uma reunião, o Forcano expressou a visão de que o portal de operações será efêmero, com um prazo de no máximo nove meses, e que o foco da \*Acreditas\* será em agentes de IA. Aurelio Saraiva comprometeu-se a discutir essa visão com o Forcano, pois ela parece "mágica" demais e pode comprometer a usabilidade ([00:54:50](https://docs.google.com/document/d/1Duj2oUmmrYMVyH3fc3ujjpYCH5TnQsCp9GJvwRd2hPI/edit?ouid=108913238464406425154#heading=h.ie15awh25jlz)).

### Próximas etapas sugeridas

  - Erika Miwa Takahama fechará a estrutura do wireframe/layout design da tela de LAP no Figma nesta semana, mesmo que sem 100% dos campos definidos.
  - Tulio Coelho Lemos Freitas, Andre Da Silva Cardoso e Erika Miwa Takahama farão um dever de casa, olharão para dentro e verão o que é possível entregar em termos de escopo e prazo para a tela de LAP.
  - Tulio Coelho Lemos Freitas, Andre Da Silva Cardoso e Erika Miwa Takahama tentarão montar um roadmap para as entregas da tela de LAP e o compartilharão com os stakeholders o quanto antes.
  - Andre Da Silva Cardoso levará as priorizações de formalização, operação do autofim (relativas ao Zorro) e a construção da nova tela de LAP para o Maçã para definir a priorização para o time.
  - Aurelio Saraiva irá puxar uma conversa com Forcano para discutir a visão do portal de operações ser efêmero e ser substituído por IA.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=7RtcyMb8Umbd97rxhMS5DxIXOAIIigIgABgBCA&detailid=standard)

# ð Transcrição  

 17 de mar. de 2026

## Semanal CJ Tools \<\> Business Platform - Transcrição

### 00:00:00

   
**Erika Miwa Takahama:** Olá,  
**Andre Da Silva Cardoso:** Bom  
**Erika Miwa Takahama:** bom dia,  
**Andre Da Silva Cardoso:** dia, cara. Eu não sei o que que é essa agenda, o que que é a discussão exata sobre  
**Erika Miwa Takahama:** Então eu acho que deveria ser que nem um dos user inacets,  
**Andre Da Silva Cardoso:** isso.  
**Erika Miwa Takahama:** né, para dar um alinhamento de sobre o que que tá rolando na equipe.  
**Andre Da Silva Cardoso:** Pois é,  
**Erika Miwa Takahama:** Mas esse jeitus acho que é um pouco mais estranho,  
**Andre Da Silva Cardoso:** mas complicou.  
**Erika Miwa Takahama:** complicado, né? que não sei nem  
**Andre Da Silva Cardoso:** Sim. Pois é.  
**Erika Miwa Takahama:** definições.  
**Andre Da Silva Cardoso:** Se são 11:33. Daqui a mais uns 5co minutinhos de não entrar ninguém, a Чи M.  
**Erika Miwa Takahama:** É pior que eu tava pensando talvez mostrar as telas lá do busca de laps.  
**Andre Da Silva Cardoso:** Ah, boa. Se quiser.  
**Erika Miwa Takahama:** Ah, então se eles aparecerem eu mostro. Senão é,  
**Andre Da Silva Cardoso:** lógico.  
**Erika Miwa Takahama:** aí fica para depois também. É só validação, né? Tá, o negócio tá simples assim, não tá?  
   
 

### 00:01:38

   
**Erika Miwa Takahama:** Nossa\! mirabolante.  
**Andre Da Silva Cardoso:** Não, mas não nem nem adianta nem adianta ser muito mirabolante no primeiro momento,  
**Erika Miwa Takahama:** Ah, então  
**Andre Da Silva Cardoso:** até porque a gente tá tentando encaixar isso no pading do do  
**Erika Miwa Takahama:** eh,  
**Andre Da Silva Cardoso:** Q1.  
**Erika Miwa Takahama:** eu só fiz um copia e cola do sistema que a gente tem em autofim.  
**Andre Da Silva Cardoso:** É isso. Para mim é  
**Erika Miwa Takahama:** É  
**Andre Da Silva Cardoso:** suficiente.  
**Erika Miwa Takahama:** isso.  
**Andre Da Silva Cardoso:** Bom dia,  
**Aurelio Saraiva:** Oi,  
**Andre Da Silva Cardoso:** Aurélio. Tudo bem?  
**Aurelio Saraiva:** bom dia. Tudo  
**Erika Miwa Takahama:** Bom dia,  
**Aurelio Saraiva:** bom?  
**Andre Da Silva Cardoso:** K. M. Yeah. Deixa eu ver quem mais que deveria estar aqui que não está Renan e Tatiana Nogueiro.  
**Erika Miwa Takahama:** Acho que só é a Tati, acho que ela ainda tá de férias, se não me engano.  
**Andre Da Silva Cardoso:** Ela tá, como que é o nome? De férias até 22/03.  
   
 

### 00:04:04

   
**Andre Da Silva Cardoso:** Falar com Renan S. Se o Renão não entrar,  
**Renan Santos:** Bom  
**Andre Da Silva Cardoso:** Bom dia,  
**Renan Santos:** dia.  
**Erika Miwa Takahama:** Bom dia,  
**Aurelio Saraiva:** Eh, bom dia,  
**Renan Santos:** Acho que vai ser só a gente mesmo, né?  
**Aurelio Saraiva:** Yes.  
**Andre Da Silva Cardoso:** Sim, princípio sim.  
**Renan Santos:** Tá focado. Boa. Acho que aqui a tá de puxava mais para conversar sobre como estamos indo, né? O que a gente conversou no inerson lá era da era da parte do tela  
**Andre Da Silva Cardoso:** Mhm.  
**Renan Santos:** de dados da Lap, né? E a gente alinhou que seria feito então um layout novo baseado no autofim. E vocês puxariam o desenvolvimento também, né, dessa  
**Andre Da Silva Cardoso:** Isso.  
**Renan Santos:** tela.  
**Andre Da Silva Cardoso:** A gente vai tentar encaixar agora no Q1 mesmo, né? no espaço que sobrar agora do Olá, tudo. No espaço que sobrar agora que a gente tá terminando, quer dizer, tá andando com a com a implementação da Creia na tela principal. Aí a inclusive a a É tava comentando que ela tem um visual já para mostrar,  
**Renan Santos:** Вот  
   
 

### 00:05:43

   
**Andre Da Silva Cardoso:** pra gente ter uma noção de como vai ficar que mostrar Érica.  
**Erika Miwa Takahama:** Mas se quiser terminar aí o ponto e mostro depois.  
**Andre Da Silva Cardoso:** Não, eu acho que é isso.  
**Erika Miwa Takahama:** Posso? Beleza. Então, deixa eu compartilhar a tela aqui que nem você falou, Renan, a gente pegou o mesmo modelo de estrutura ali que a gente tem em Autofim para fazer a eh esse novo sistema, né, busca de LAP. Eh, a gente teria aqui inicialmente, né, claro que vai ter a home, né, que vai direcionar para cá. E aqui a gente teria a busca de todas as laps. Aí tem um campo de busca, né, possivelmente um filtro que a gente pode ver se faz sentido deixar aqui. Esse aqui é o state, né, antes de pesquisar. E quando a pessoa clicasse e pesquisasse já de por algum lead, né, seja pelo CPF ou a LEP, a gente já mostraria para ela o resultado dessa proposta. Eh, clicando aqui na linha da proposta, a gente teria o detalhes dela. Então, aqui inicialmente, no começo,  
**Aurelio Saraiva:** ช  
**Erika Miwa Takahama:** a gente teria um resumo sobre essa proposta.  
   
 

### 00:06:56

   
**Erika Miwa Takahama:** Então, a pessoa, o ID, aqui eu me baseio muito no Aurélio, tá? Sobre as informações que a gente eh precisaria ter eh mostrar aqui pro analista. Então eu coloquei aqui as informações da proposta, então nome, CPF, o ID, eh teria um ID externo, produto, finalidade, versão e quando foi criado e atualizado essa proposta. E também adicionei o status dela. E aqui embaixo a gente teria toda a estrutura de detalhes, né, daquelas condições do dados pessoais, o veículo, garantia, dívida, histórico. E aí aqui aqui nos detalhes eu pensei em ter esse dropd mesmo que nem a gente tem em Altofim. E aí quando a pessoa for abrindo item a item, ela consegue ver todos os campos aqui. Eh, no primeiro momento eu deixei eles todos eh desabilitados, né, porque não teria edição, mas deixei em campo para que no futuro, caso precisasse de edição, a gente só habilita essa esse campo aqui. Eh, e aí aqui do detalhes da proposta seria a os detalhes das condições escolhidas, taxa e custo efetivo total, eh totais e componentes. Esse daqui eu tô até pensando se vale a pena juntar com as condições escolhidas, mas eh não tinha certeza do que que era exatamente esses valores.  
   
 

### 00:08:08

   
**Erika Miwa Takahama:** E aí parâmetros de cálculo e os limites. Aí na aba de dados pessoais a gente teria a person, né, da da dessa proposta. Eh, se caso tenha mais de uma pessoa, mostraria, né, os dados dessas duas ou três mais pessoas aqui. Eh, e aí caso ela clique aqui no detalhe também abriria todos os detalhes dessa pessoa.  
**Andre Da Silva Cardoso:** Так.  
**Erika Miwa Takahama:** Então, teria dados pessoais, dados de contato, dados de endereço e os dados de pagamento daquela pessoa. Eh, aqui deu uma bugada no protótipo, mas ele mostrou aqui um um que uma um ponto que a gente tinha discutido no in person, que era o de descartar proposta. Eh,  
**Aurelio Saraiva:** Угуm.  
**Erika Miwa Takahama:** não sei se a gente entraria isso na primeira versão. Provavelmente não.  
**Andre Da Silva Cardoso:** A primeira versão eu fazia,  
**Erika Miwa Takahama:** Pelo não do Aur é isso.  
**Andre Da Silva Cardoso:** não é?  
**Erika Miwa Takahama:** Não entraria, mas como a gente tinha discutido de que talvez essa seria uma ação, eu acabei colocando aqui só para mostrar como ficaria. E aí o veículo aqui garantir a mesma coisa. a gente, se tiver mais de um veículo, né, ou possivelmente no futuro ali um imóvel também, a gente distinguiria aqui e mostraria vários caso a pessoa tivesse.  
   
 

### 00:09:17

   
**Erika Miwa Takahama:** E aqui o detalhes eh desse veículo, vai ter todas as informações dele, de placa, cor, modelo, enfim, e os valores. E aí, esse daqui eu ainda não fiz essa aba de dívida e de histórico, eh, até porque a gente tinha conversado que dívida também não seria talvez a prioridade pra gente fazer agora, né? Eh, e é histórico que eu só tô pegando o modelo mesmo que o pessoal de seguros tá fazendo para conseguir aplicar aqui na na mesma estrutura. Mas aqui a ideia seria ter todas as edições, né, que foram realizadas por dentro dessa proposta. Mas é isso.  
**Andre Da Silva Cardoso:** Rapidinho, antes de você falar, Renan, só para comentar, a ideia também é a gente ir desenvolvendo da da esquerda pra direita, tá? A gente vai primeiro mostrar os detalhes da proposta, aí depois vai trazer, vai desenvolvendo nessa ordem, né? As coisas vão adicionando eh conteúdo ao longo do tempo pra gente pra gente sempre tá entregando alguma  
**Erika Miwa Takahama:** E até,  
**Andre Da Silva Cardoso:** coisa.  
**Erika Miwa Takahama:** perdão, cortar fila, mas até aqui também a gente conversado, putz, talvez dados de pagamento não seja prioritário agora também. Então esse item aqui do dropd a gente implementa depois, assim, eh, a gente pode fazer essa priorização também.  
   
 

### 00:10:21

   
**Erika Miwa Takahama:** M.  
**Renan Santos:** Boa. Eh, eu anotei umas coisinhas aqui só. O descarte realmente não precisa ter agora. A gente tá alinhando lá que talvez CX não deveria ter opção de descartar. Esse descarte deveria entrar depois só na no no escopo de comercial. Mas caso CX, até uma coisa eu ia trazer para a também, tá? Caso CX, caso cai naquele cenário lá, tá? A gente conversou de p\*\*\* mandou mensagem, CX veio buscar aqui e ele não tem ação. A pessoa quer mudar a oferta, o CX não consegue mudar, não dá para passar pro comercial, ninguém consegue mudar, só o cliente consegue mudar. E às vezes nem o cliente, dependendo da da como a gente vai modelar a entrega ali, eh, talvez fazer de forma automática, né? Sempre que alguém criar uma ficha nova com aquele mesmo CPF e pode acontecer porque eles podem criar pelo MDO, tá? Eles podem pegar os dados clientes criar no MDO, a gente de alguma forma automática descartar a ficha da esteira nova, tá? Aí não precisaria ter essa dinâmica de descartar aqui manualmente, mas esse é uma ponto pra gente discutir depois. Eu ia falar uma uma sugestão de layout ali, tá?  
   
 

### 00:11:25

   
**Renan Santos:** Não sei se a gente tem, mas existe o disable, existe um que a gente chama de read only. O a diferença é que read only não fica cinza. Eh, não sei se tem no no design system, tá? Que é um pouco melhor para visualização do que o disable.  
**Erika Miwa Takahama:** Olhada lá no no design system.  
**Renan Santos:** Aí diferença é que ele é igual campo normal, só que ele não permite editar. você clica e ele acho que ele seleciona automático, tem alguma comportamento assim, tá? Acho que seria legal ali. Eh, e aí os outros itens existem, tipo, dívida realmente não é tão importante pra primeira, imagino. Ah, garantia não precisa se preocupar com lista, porque como a gente tá no escopo da da lo application, é sempre uma garantia só. Acho que não sei se para outros produtos existem os adicionar, né?  
**Erika Miwa Takahama:** É,  
**Renan Santos:** Mas aqui vai ser sempre direcionado uma garantia só.  
**Erika Miwa Takahama:** essa versão, acho que o Aurel até comentou no doc que seria só uma em alto, mas é, a gente tava pensando em de forma agnóstica, né? Se precisar de ter mais de um, a gente teria esse mesmo estrutura, mas a gente pode colocar isso depois também, assim, a gente tá de uma eh segunda versão.  
   
 

### 00:12:25

   
**Renan Santos:** Boa, porque são alguns dados que a pessoa consegue pegar lá na na person, né, se precisar lá no no das pessoas. Então, caso não ten não esteja disponível aqui ainda, eles têm a opção de buscar lá,  
**Erika Miwa Takahama:** Ah, eh, até sobre isso aqui eu deixei o iconezinho de link externo para que aí quando ela  
**Renan Santos:** né?  
**Erika Miwa Takahama:** clicasse ela consegue abrir a personalho.  
**Renan Santos:** Boa. Muito bom. E e legal já ter também o cônjuge ali, porque aqui a gente não tem esse essa definição de cônjuge em alto equity, mas tem o garantidor. Então existe uma opção de ter mais uma pessoa na ficha mesmo, não como cônjuge, mas como garantidor. Então é legal já ter previsto que tem mais pessoas, né? Acho que era isso por enquanto.  
**Aurelio Saraiva:** Não, pô. Eh, bom, eu achei que tá tá ótimo. Eu acho que a gente, pô, da com isso aí a gente já consegue fazer bastante coisa, tá, Érica? Eh, assim, eu acho que tem passei uma lista de campos ali, né, no documento. Eh, alguns campos vão ser criados novos ainda, outros a gente tem que ver se faz sentido ou não.  
   
 

### 00:13:24

   
**Aurelio Saraiva:** Eu passei, eu passei tudo que tinha, tá? Eh, em termos de estrutura. Então assim, eu acho que eh os campos, detalhezinho, o que que vai aparecer coisa, isso a gente ajuta no dia a dia ali que a gente vai trocando ideia, né, o que que vai, o que que é importante colocar lá em cima, né, eh, em termos de informação, né, e a gente vai ajustando esses componentes aí, tá? Eh, vamos lá, detalhes da proposta, tá? Eh, um ponto, um ponto importante aqui, tá? É assim, aí é mais uma questão de de ver como é que a gente vai querer organizar, tá? Eh, em nenhum caso, tá? A gente o consultor vai ter esses campos que você tá listando aí como disable, o consultor vai poder editar, tá? Em nenhum tipo de situação, tá? O que que acontece? Quando acontece a necessidade de editar, você abre uma calculadora, ele coloca alguns inputs de cálculo, o cálculo acontece e todos daqueles valores é substituído pelo resultado do do cálculo,  
**Erika Miwa Takahama:** Entendi.  
**Aurelio Saraiva:** tá?  
   
 

### 00:14:26

   
**Aurelio Saraiva:** Então ele não consegue chegar ali,  
**Erika Miwa Takahama:** Tá.  
**Aurelio Saraiva:** ah, eu quero mudar do nada de 12 vezes para 24 vezes. Não, não consegue. Ele abre, ele vai ter que ter uma opção de uma calculadora que ele vai colocar o valor, ele vai colocar o valor e a mudança de 12 para 24, ele vai recalcular tudo novamente.  
**Erika Miwa Takahama:** Uhum.  
**Aurelio Saraiva:** E aí sim, né, se ele selecionar, a gente substitui os valores todos de uma visão, tá? Então, só para você saber mais ou menos como é que funciona esse esse mecanismo aí, tá?  
**Erika Miwa Takahama:** Talvez com isso nem faça sentido então ser campo aqui. Eh, a gente pode deixar só como se fosse texto mesmo de visualização e aí quando a gente tiver a calculadora, a gente pode colocar a calculadora aqui no canto e aí ela consegue fazer esse esse  
**Aurelio Saraiva:** Isso, isso aí teria,  
**Erika Miwa Takahama:** alteração.  
**Aurelio Saraiva:** isso aí teria uma calculadora do lado que ela teria a opção para para editar, tá?  
**Erika Miwa Takahama:** Boa. Beleza.  
**Aurelio Saraiva:** Eh, tá, dados pessoais, tá?  
   
 

### 00:15:17

   
**Aurelio Saraiva:** Agora, eh, dados bancários é importante, eh, não tá dentro de pessoa, tá? Eu acho que é importante não, essa informação não tá aí dentro. A gente tem uma aba exclusivamente para dados bancários, dados de pagamento, desculpa, tá?  
**Erika Miwa Takahama:** Tá,  
**Aurelio Saraiva:** Por quê? Porque além de dados da conta, a gente vai precisar ter,  
**Erika Miwa Takahama:** Угу.  
**Aurelio Saraiva:** a gente vai precisar sinalizar quem que é a pessoa que tá recebendo valor, ver dizer se a se aquela informação tá validada, sabe? Se aquela conta tá validada, eh, e futuramente vai ter informação se já foi pago, não foi pago, qual que é o comprovante de pagamento, tá?  
**Erika Miwa Takahama:** Tá.  
**Aurelio Saraiva:** Então eu vou eu vou ter uma série de estruturas aí que eu preciso apresentar pro time de CX para ele conseguir dar o suporte, não é só saber os dados bancário, então a gente vai precisar agregar outras outras informações aí, tá? Então eh é legal a gente pensar nisso separado,  
**Erika Miwa Takahama:** Entendi.  
**Aurelio Saraiva:** tá?  
**Erika Miwa Takahama:** Beleza.  
**Aurelio Saraiva:** Eh dívida, eh a gente não precisa agora, né?  
   
 

### 00:16:10

   
**Aurelio Saraiva:** Mas é legal que a gente já prevê aí esse processo eh histórico, tá? Eh, o, eu não sei, eu não sei o que que a gente tá olhando como histórico aqui, né? Mas uma coisa que a gente vai precisar, tá, já nessa, pelo menos na D z0, na V0 aqui, que é uma timeline. A gente tem que ter uma timeline do que aconteceu, em que momento aconteceu, quando que competeceu e onde que ele parou naquele momento, tá? Essa essa em si, ela vai ser o item mais importante pro time de CX. Quando ele alguém ligar aqui, Mr. X vai olhar não só o status da proposta ali em cima está aberto, mas ele vai olhar ali assim o que que aconteceu, onde que parou,  
**Erika Miwa Takahama:** Perfeito.  
**Aurelio Saraiva:** tá?  
**Erika Miwa Takahama:** É a a  
**Aurelio Saraiva:** Então pode ser pode ser simples, tá? Pode ser simples. Pode ser só data, né?  
**Erika Miwa Takahama:** perdão.  
**Aurelio Saraiva:** E o nome das estátuas e o status delas. A gente dá para pensar, não precisa eh tanta tanta tanta etapas assim, não,  
**Erika Miwa Takahama:** Uhum.  
   
 

### 00:17:03

   
**Erika Miwa Takahama:** Perfeito.  
**Aurelio Saraiva:** tá?  
**Erika Miwa Takahama:** É, eu tava conversando com o pessoal de seguros e eles também estão pensando em fazer tipo uma timeline nessa no sistema deles. Então, a gente vai usar a mesma estrutura para isso. Então, a gente já faz eh a ideia é ter a mesma coisa mesmo. Então, estamos bem alinhado.  
**Aurelio Saraiva:** Eh, Eh, Eh, Eh,  
**Renan Santos:** A a minha dúvida, cumprimentando isso, Aurélio, era justamente isso, assim, o simples que a gente quer são atualizações desse sistema,  
**Aurelio Saraiva:** M.  
**Renan Santos:** só eh, de status, desculpa, só de etapas ali da Lap ou qualquer alteração de dados, né? Porque eu vi que a gente tem ali um linkzinho ali, por exemplo, sugestão atualizado em tal data. Eh,  
**Andre Da Silva Cardoso:** M.  
**Renan Santos:** qualquer atualização de dados a gente colocaria, tipo, sei lá, fui atualizei algum dado da persona, atualizei o dado de daquele específico que foi atualizado, a gente coloca ou é só da lap mesmo, igual tem  
**Aurelio Saraiva:** Eh,  
**Renan Santos:** benefícios.  
**Aurelio Saraiva:** assim, a parte de timeline seria só step, tá? Da LAP, ou seja, eh, assim, é timeline do processo, tá?  
   
 

### 00:18:01

   
**Aurelio Saraiva:** Não necessariamente eh é timeline da da jornada do cliente, de tudo que ele já fez por onde ele passou e não de coisas que foram editad ao longo do caminho. Então, por exemplo, se eu troquei o nome da pessoa, eu não deveria colocar no histórico, tá? Eh,  
**Renan Santos:** Так.  
**Aurelio Saraiva:** e eu acho que não vale a pena a gente colocar esse tipo de coisa, eh, criar uma um recurso para visualizar. Olha, mudou o número da pessoa, mudou o telefone, mudou blá blá blá, um monte de coisa. Por quê? Porque isso aí tá dentro da tá dentro de person já, sabe? Então, eh, a gente consegue linkar aqui, né? No máximo a gente consegue linkar ali, olha, mudou a versão, né, da Person e aí se a pessoa clicar, ele abre o abre o histórico que vem lá da de person que mostra exatamente o que que mudou, né? Mas eu não entraria no ponto de construir uma timeline, né, de de histórico de alterações,  
**Renan Santos:** Tá boa.  
**Aurelio Saraiva:** sabe?  
**Renan Santos:** Eu eu eu pergunto porque no futuro quando a gente for olhar o layout para comercial e aí eu imagino que a gente tem que revisar algumas coisas, tá?  
   
 

### 00:18:57

   
**Renan Santos:** Quando o comercial vai for tiver atuação aqui, eh eles são muito dependentes de algumas coisas de timeline para entender o que aconteceu assim fora do escopo  
**Aurelio Saraiva:** Угуm.  
**Renan Santos:** de mudança de step, né? Então tem um cenário muito comum lá que é alteração de renda. Quando altera a renda, a gente roda o renditas, a gente informa numa timeline que tem hoje que o renditas rodou, por exemplo. Eh, e isso deveria ser limitado, né? Em alto hoje não é limitado, deveria ter um limite de quantas pessoas, quantas vezes poderia digitar e tal, mas tem esse tipo de informação, tá? De alguma análise que rodou, análise de crédito foi aprovada, se bem que isso tá em lápida, mas algumas coisas de fora da lápide, de outras análises que são feitas assim, que o pessoal traz, tá? É mais por isso que eu perguntei. E hoje também, não querendo replicar o que tem hoje, tá? Mas hoje também tem histórico,  
**Aurelio Saraiva:** Ага.  
**Renan Santos:** mensagens, mensagem tem dois cenários, tá? Tem mensagens manuais que eu não imagino que a gente vai discutir no futuro se faz sentido ter. E tem mensagens que são não são manuais,  
   
 

### 00:19:48

   
**Aurelio Saraiva:** Угу.  
**Renan Santos:** mas são customizadas. É o sistema que faz, mas o sistema envia lá, tipo, criar mensagem da do tempo. Tem um end point para montar uma mensagem nova, sabe? fica no histórico. Eu queria entender essa questão de histórico, se é só realmente de edição de de jornada ou se ele se já seria teria alguma necessidade  
**Aurelio Saraiva:** Uhum.  
**Renan Santos:** de ser um pouquinho mais eh abrangente,  
**Aurelio Saraiva:** Tá. Eh,  
**Renan Santos:** né?  
**Aurelio Saraiva:** e eu eu não faria essa essas alterações nesse momento, tá? Eu esperaria a dor da operação surgir para saber o que que a gente deveria mostrar, tá? Porque senão a gente vai ter que tá a cada trig dentro do sistema começar a salvar informações ali assim, ó. Manda, ó, fiz tal coisa, faz uma cópia para pro histórico. Fiz uma coisa, faz outra cópia. Fiz uma coisa, faz outra cópia. Quando eu vou ver, né, eu tenho uma tabela que tá sendo usada para analíticas para fazer relatórios, que não deveria ser usado para relatórios, como acontece no MDO, né? Eh, assim, histórico a gente tem, tá?  
   
 

### 00:20:47

   
**Aurelio Saraiva:** Tudo que acontece na Lap, tá? Se a gente precisar reconstruir essas informações no futuro, ah, precisamos eh colocar aqui quando que foi o nome da pessoa, tá? A gente tem rastreabilidade de tudo que é editado em person, em asset e low application, tá? Então dá para reconstruir se precisar. Então eu só eu só mencionaria a gente pensar em colocar isso, cara, a hora que aparecer a dor mesmo, porque senão a gente vai est replicando o que tem hoje. E o que tem hoje é a timeline, ela resolve muito problema dali porque no MDO atual, né, pelas inconsistências que a gente tem no num produto atual, sabe? onde as coisas simplesmente acontecem lá e a gente não sabe da onde que da onde é que aconteceu. Então a gente meio que salva tudo na na no histórico, né,  
**Andre Da Silva Cardoso:** M.  
**Aurelio Saraiva:** para contornar uma eficiência do do processo, tá? Então eh eu só eu concordo com você, tá? Eu só deixaria para para depois e nem e assim eu nem daria a opção de de ter esse  
**Renan Santos:** Não, boa. Beleza,  
**Aurelio Saraiva:** nesse momento, tá?  
   
 

### 00:21:48

   
**Renan Santos:** boa. É, eu eu queria terer mais para por formato, tá?  
**Aurelio Saraiva:** Uhum.  
**Renan Santos:** Porque o de o de benefícios ele é bem simpleszinho assim, tipo ele é só o nome da step, né? Tipo, ele é uma é uma timelinezinha mesmo, né? E dependendo do exemplo que a área que for pegar lá, talvez seja já dê para aproveitar, né, depois pro coisa futura, mas eu concordo, tá? Vamos deixar o problema existir primeiro para pensar em como solucionar.  
**Aurelio Saraiva:** É, e aí eu sobre políticas, tá? Eu acho que aí aí vem a Éric aqui de novo, né? E eu preciso de uma, a gente talvez a gente vai precisar de uma outra aba aí, né? Que mostre todas as políticas que foram executadas para aquela para aquela proposta, tá? Eh, é muito similar ao que tem lá em consignado, tá? Então, se você olhar o de consignado, consignado vai ter lá, por exemplo, todas as políticas, tá? Isso é importante eh eh a gente ter, tá? Teoricamente não precisa construir esse componente, ele tá construído já. A gente meio que injeta lá da do do processo e da consignado, traz aqui, né?  
   
 

### 00:22:46

   
**Aurelio Saraiva:** Passa só que é o a referência e ele constrói já tudo que precisa, tá?  
**Renan Santos:** E e como que fica a questão de acesso disso? Tipo, aqui em alto a gente não abre para nem formalização, nem comercial, nem CX, eh, esses detalhes de política, tá?  
**Aurelio Saraiva:** Ah, não.  
**Renan Santos:** Qual política rodou?  
**Aurelio Saraiva:** Eh, fica restrito só ao time de formalização.  
**Renan Santos:** Formalização.  
**Aurelio Saraiva:** Sim, fica restrito ao time de formalização,  
**Andre Da Silva Cardoso:** Isso é outra  
**Renan Santos:** M.  
**Aurelio Saraiva:** sabe? Eh, lá na geralmente na BSP,  
**Andre Da Silva Cardoso:** coisa.  
**Aurelio Saraiva:** na um time de fraude, ele antes de fazer o depósito, eles precisam verificar as políticas manualmente antes, tá? Mas aí tem controle de permissão, tá? Quem deveria ter acesso ou não, tá?  
**Renan Santos:** Tá.  
**Andre Da Silva Cardoso:** É isso. Se a gente vai implementar mais para frente  
**Aurelio Saraiva:** Sim,  
**Andre Da Silva Cardoso:** também.  
**Aurelio Saraiva:** é, já tem, tá? Essa o quê? Já  
**Andre Da Silva Cardoso:** Não, permissionamento a gente já tem.  
   
 

### 00:23:34

   
**Andre Da Silva Cardoso:** Não, Minto. A gente não tem nessas páginas. a gente sabe como fazer porque a gente fez para outro fim. Então com para essas daqui de dentro a gente vai fazer também, mas não vai estar no primeiro ponto. Por isso que a gente começou com read  
**Aurelio Saraiva:** Ah, sim. Não, mas quando trazer trouxer o componente já para cá,  
**Andre Da Silva Cardoso:** only,  
**Aurelio Saraiva:** ele já tem ele já carrega a permissão junto já. Tá, ele já tem um conjunto de permissão aos associados já.  
**Andre Da Silva Cardoso:** beleza?  
**Aurelio Saraiva:** Mas é, eu concordo com você, tá? Vamos depois. Outra coisa que eu acho que precisa aqui, tá, Eric? Eh,  
**Renan Santos:** Tak.  
**Aurelio Saraiva:** eh, algum lugar, algum local a gente vai ter que ter documentos físicos de físicos não, digitais, né, da proposta, tá? Eh,  
**Erika Miwa Takahama:** né?  
**Aurelio Saraiva:** que foram que foram conectados,  
**Erika Miwa Takahama:** Tá.  
**Aurelio Saraiva:** tá? Eh, eu sei que daria para colocar dentro de dados pessoais, né?  
   
 

### 00:24:18

   
**Aurelio Saraiva:** Mas eu acho que vai começar a ficar complexo demais colocar ali, porque a gente vai talvez ter que ter eh estáus de validação, qual é a política que foi rodada também para aquele documento. Começa a colocar muita informação eh aninhada, tá? Então aí a minha meu receio aqui, tá, de colocar tudo em dados pessoais ali também, como se fosse dado da pessoa, tá?  
**Erika Miwa Takahama:** Tá, mas é que eh acontece a documentoscopia, né? Os campos são preenchidos também com aquele documento que foi anexado, né? Então tem isso. Não sei se daria algum problema de tipo, preciso alterar um dado e aí o comprovante não bate. Eh, eu sei que isso é problema de futuro, né?  
**Aurelio Saraiva:** É,  
**Erika Miwa Takahama:** Eh,  
**Aurelio Saraiva:** hoje hoje não tem esse controle, tá? A gente edita os dados e e não verifica os documentos os  
**Erika Miwa Takahama:** não.  
**Aurelio Saraiva:** documentos digitais que o cliente mandou, né?  
**Erika Miwa Takahama:** Uhum.  
**Aurelio Saraiva:** Eh, e aí coisa para prever também aqui é informação de biometria, tá? Se foi feito biometria para esse cliente, tá?  
   
 

### 00:25:20

   
**Aurelio Saraiva:** Eh, isso precisa também eh eu tô falando de biometria aqui, tá? Mas eh pode ser que fique para depois, tá? Nãoamente precisa agora, tá? Eu tô listando mais ou menos o que precisa, tá?  
**Renan Santos:** Isso não dá para pegar no histórico, tipo biometria e documentotopia, por exemplo, tipo,  
**Aurelio Saraiva:** Isso a gente vai pegar para ela estar aí, né?  
**Renan Santos:** não digo na ambiente histórico que fala por onde o usuário já passou ali, tipo, ou precisa ter acesso a essa biometria mesmo.  
**Aurelio Saraiva:** Eh, precisa ter acesso à biometria, porque às vezes eh eh o time de fraude, antes de fazer alguma análise lá, eles precisam acessar o facem match, a a o documento físico, acessar qual que é o a a o resultado da biometria, eh, diretamente o a política que executou, né? Então tem algumas validações ou até mesmo depois vai ter que ter evolução de ter um botão para enviar a biometria manualmente porque deu algum problema no processo,  
**Renan Santos:** Tá? Então,  
**Aurelio Saraiva:** tá?  
**Renan Santos:** talvez uma aba de documentos precisa ter também, né?  
**Aurelio Saraiva:** Isso é por isso que a documentos é o que eu comentei, né?  
   
 

### 00:26:19

   
**Aurelio Saraiva:** Vai ter que ter também documentos, né? Documentos digitais,  
**Renan Santos:** uma específica de geometria e outra  
**Aurelio Saraiva:** biometria. Sim. E outra que vai precisar é uma aba contrato, tá, Érica? contrato, a gente vai ter que ter uma aba que mostre eh informações se o contrato foi emitido, se ele foi assinado, né? Eh, alguma alguns status específicos, uma opção para fazer download do contrato, se for preciso, encaminhar pro cliente algum e-mail, tá? Eh, não preciso pensar tão nos detalhes, né? Mas é,  
**Erika Miwa Takahama:** Uhum.  
**Aurelio Saraiva:** mas é para você saber que a gente vai ter essas abuas aí para você considerar, né, eh, o espaço que você vai ter que ter aí na horizontal, né, conforme isso vai crescendo, tá? Então,  
**Erika Miwa Takahama:** Eh,  
**Aurelio Saraiva:** pode ser que surja mais coisa,  
**Erika Miwa Takahama:** mas  
**Aurelio Saraiva:** comunicação, né, eh, aba de todas as comunicações,  
**Erika Miwa Takahama:** o  
**Aurelio Saraiva:** como o Renan comunicou, abas com comunicação enviadas manualmente. Então, pode ter bastante abas, tá,  
   
 

### 00:27:14

   
**Erika Miwa Takahama:** Uhum.  
**Aurelio Saraiva:** para agrupar. Então, só para você levar isso em consideração,  
**Erika Miwa Takahama:** O boa.  
**Aurelio Saraiva:** tá?  
**Erika Miwa Takahama:** Eh, o contrato ele não é sempre, né, que tem, é só depois de ter realmente o contrato assinado ou antes disso já gera alguma aba? alguma informação de  
**Aurelio Saraiva:** Eh, já pode gerar alguma informação no contrato,  
**Erika Miwa Takahama:** contrato?  
**Aurelio Saraiva:** tá? Por exemplo, num produto de alto fim, eh, o contrato é é gerado logo após a seleção da proposta e a pessoa só faz a biometria, documentoscopia e outros outros dados e muito mais para frente.  
**Erika Miwa Takahama:** Uhum.  
**Aurelio Saraiva:** Só que a pessoa já gerou contrato, já assinou o contrato, né?  
**Erika Miwa Takahama:** Uhum.  
**Aurelio Saraiva:** E e eu já tenho essa informação,  
**Erika Miwa Takahama:** Sim, é verdade.  
**Aurelio Saraiva:** tá?  
**Erika Miwa Takahama:** Tá.  
**Aurelio Saraiva:** Então assim,  
**Tulio Coelho Lemos Freitas:** Yeah.  
**Aurelio Saraiva:** pode surgir várias abas assim pra gente dividir contextos. Aí pode ter que depois a gente ter uma aba só de cartão de crédito,  
   
 

### 00:27:57

   
**Tulio Coelho Lemos Freitas:** Eu  
**Aurelio Saraiva:** porque eu vou ter proposta relacionada de cartão de crédito, né? Eh, e assim a gente vai, né? Então, pode surgir muita coisa.  
**Tulio Coelho Lemos Freitas:** tenho duas dúvidas aqui rápidas, eh, talvez meio bobas, mas primeira coisa, eh, os dados que a gente vai exibir aí, eles são dados que já estão disponíveis para serem consumidos, tanto os dados de proposta, dados pessoais, etc. Tipo, ou é algo que a gente vai depender de alguém, de alguma bu construir, disponibilizar  
**Aurelio Saraiva:** Eh, já tá disponível no serviço. Os dados da de person, dados de pessoais vende perso, né?  
**Tulio Coelho Lemos Freitas:** proposta também.  
**Aurelio Saraiva:** Dados da proposta vende vende price e já tem o ID de price com todos os dados, né?  
**Tulio Coelho Lemos Freitas:** Boa.  
**Aurelio Saraiva:** Veículo vende assets, né? Então já tem ali dívida, eh não tem essa estrutura ainda, né? Eh, biometria, documento e contract. É, todos já tem, tá?  
**Tulio Coelho Lemos Freitas:** histórico que a gente tava falando agora, talvez não,  
**Aurelio Saraiva:** Isso.  
**Renan Santos:** histórico tem também.  
   
 

### 00:29:06

   
**Aurelio Saraiva:** O histórico a gente não sabe se vai fazer,  
**Tulio Coelho Lemos Freitas:** né?  
**Aurelio Saraiva:** né? Timeline, sim. Tá. A timeline a gente consegue fazer hoje,  
**Renan Santos:** Isso é a timeline,  
**Aurelio Saraiva:** tá?  
**Renan Santos:** a low application,  
**Tulio Coelho Lemos Freitas:** Tá.  
**Renan Santos:** ela tem tanto os dados da LAP, né, que a gente fala ali, os dados da proposta, quanto um histórico de etapas que o usuário passou. Então essa primeira, esse primeiro histórico vai ser essa timeline de etapas, eh,  
**Tulio Coelho Lemos Freitas:** Mhm.  
**Renan Santos:** bem crua ali mesmo. Mas e o outro ponto é pro futuro, tá? Só quando for ter a atuação humana e tudo mais, vai ser necessário talvez um histórico um pouquinho mais complexo.  
**Tulio Coelho Lemos Freitas:** Boa. Entendi. Aí o segundo ponto é esse fórum que a gente tá tendo aqui. Eh, aí, Renan, você tá representando mais assim auto equity ou também outras estruturas, tipo dessa migração, por exemplo, seguros também. Como é que tá isso aí? Só para  
**Renan Santos:** Não, a gente tá olhando eh para, na verdade, não é nem Autoex,  
   
 

### 00:29:54

   
**Tulio Coelho Lemos Freitas:** entender.  
**Renan Santos:** tá? A gente tá aqui como por nova arquitetura da Acreditas para todos os produtos ali que a gente tem de empréstimo a princípio, tá? O Autoac seria o piloto, vamos dizer assim, né, dessa nova arquitetura, o primeiro produto que a gente tá implementando. Então eu como tem histórico de Autoe também posso ajudar com dúvidas de AutoCT,  
**Tulio Coelho Lemos Freitas:** Mhm.  
**Renan Santos:** mas o escopo aqui mesmo é de arquitetura. Então em algum momento a gente vai paraa home e no futuro para benefícios.  
**Tulio Coelho Lemos Freitas:** Uhum.  
**Renan Santos:** Então começar incluindo essa arquitetura nova.  
**Tulio Coelho Lemos Freitas:** Tá, mas aí não deveria ter muitas mudanças, né? Tipo, talvez só aquele na aquela parte de veículos lá em home vai ser da do imóvel, etc.  
**Renan Santos:** Boa. Eh, você diz daqui pro futuro, né, do que a gente tá prevendo aqui pro futuro.  
**Tulio Coelho Lemos Freitas:** Eh,  
**Renan Santos:** Eh,  
**Tulio Coelho Lemos Freitas:** é.  
**Renan Santos:** o ideal é já pensar de forma genérica, tá? Eh, para produtos diferentes.  
**Tulio Coelho Lemos Freitas:** Uhum.  
**Renan Santos:** Seguros, eu não tenho certeza se entra no escopo agora, tá?  
   
 

### 00:30:47

   
**Renan Santos:** Acho que Aurélio, não sei se foi Aurélio, alguém comentou que no futuro a gente colocaria seguros também na nesse mesmo bolo, apesar de não ser necessariamente um empréstimo, né? Não ser um produto igual. Mas a o foco hoje dessa tela nova que a gente tá criando é com base em Autoact, mas ela vai servir no futuro para ser genérica para home, para benefícios e tudo mais. Do do modo que a gente tá construindo, ela já vai meio que caminhar para isso, tá? Todos os produtos estão usando a LAP, então a estrutura da Lap vai ser a mesma para todos. Todos os dados estão em pure. Então o que vai mudar ali é tipo, sei lá, o asset de alta é um carro, o asset de home é uma casa, mas asset é asset, não importa qual que o produto, então ficaria igual. Eh, e talvez alguns detalhes de campos, tá? Tem campos de home que eu vou ter, que não vou ter para alto e talvez não vou ter para benefícios ou políticos, enfim, algumas coisas v mudar, mas estruturalmente todos têm mais ou menos as mesmas etapas, mesmas camadas de dados, tá?  
**Tulio Coelho Lemos Freitas:** Boa. Valeu pelação. Vai Laura.  
   
 

### 00:31:45

   
**Aurelio Saraiva:** Eh, eu a a gente tá olhando muito paraa alto aqui, tá? Mas é só cumprimentar também o Renan aí. Eh, eu acho que assim, o importante, o o o mais importante é esse esse value frame completo, sabe, do jeito que tá aí, sabe? Essa estrutura, o header, né? Como é que a gente vai organizar as abuas, né? eh essa estrutura, porque o conteúdo que é aquele de que vai dentro da água, é o que a gente é o que vai ser modularizado. Então assim, tem coisas que eu não vou mostrar para para autoeket, tem coisa que é só para home, tem coisas que é só para autofim, tem coisas que é só para seguros. Então essas abas aqui elas tão dinâmicas, tá? Eh, pode ser que tem abas que elas são comum, né, a vários produtos, tá? Por exemplo, condições. Condições é igual para alto home e alto fim, né? dados pessoais é igual para seguros e todos os produtos, mas eu não vou ter biometria em seguros sendo listada,  
**Tulio Coelho Lemos Freitas:** M.  
**Aurelio Saraiva:** mas todo mundo vai ter uma timeline de tudo que aconteceu, né?  
   
 

### 00:32:42

   
**Aurelio Saraiva:** Então eu tenho esses blocos de construções aqui que eles são meio que eh deveriam ser flexíveis aí pra gente mudar, tá?  
**Tulio Coelho Lemos Freitas:** Угуm.  
**Aurelio Saraiva:** E lá em cima também aquele o header lá, né, com o resumo, né, eh, ele vai acabar sendo flexível também de acordo com com o produto que eu tô utilizando. Então, se for alto, eu vou trazer informações que são oportun para alto. Se for seguros, eu vou trazer um um header diferente, tá? Mas eu acho que mais mais importante é o wire frame, né, a a estrutura do da da página que permite a gente evoluir, né, do que os detalhezinhos. Exatamente. p\*\*\*, será que esse campo aqui é esse campo? Não, isso a gente define no dia a dia ali, né, e a gente mapeia, né?  
**Tulio Coelho Lemos Freitas:** Uhum.  
**Aurelio Saraiva:** Eu acho que é só pensar como organizar isso e os detalhes a gente a gente vai descobrindo no dia a dia, tá?  
**Tulio Coelho Lemos Freitas:** Tá  
**Aurelio Saraiva:** Mas aí respondendo a outra pergunta, tudo a gente tem na MPI já, tá? Pode ser que um campo ou outro ali assim a gente não tenha,  
   
 

### 00:33:36

   
**Tulio Coelho Lemos Freitas:** boa,  
**Aurelio Saraiva:** mas no diria que 95% tem tudo lá em Piagem.  
**Tulio Coelho Lemos Freitas:** boa. E aí, então, isso me surgiu uma outra dúvida aqui. Eh, qual é a expectativa eh para com o time de CJ Tools nesse âmbito? Deixa eu parafrasear. Eh, a gente vai, a Éca tá aqui fazendo a prototipação, mostrou a V1 aqui, vamos, vamos ter uma V2, etc. Depois nosso time vai colocar, nosso time de dev, né, de engenharia, vai colocar a mão na massa para ir desenvolvendo os campos, né, evoluindo ao longo do quarto. Mas aí esse ponto que você trouxe assim, ah, deveria ser flexível porque dependendo vai ser modularizável, né? A gente vai ter alguns campos diferentes para auto, para home, etc. o desenvolvimento de estudo, inclusive das padroniza eh das personificações ou das eh como é que fala, das particularidades, né, de cada uma das BU também ficaria aqui. Resumo é tipo todo esse contexto de LAP, eh a gente vai desenvolver o 80% e os outros 20 nós também que vamos fazer isso.  
   
 

### 00:34:39

   
**Tulio Coelho Lemos Freitas:** Ou vão ser as BE, resumo é lápis tá dentro de de jeito 100%. ou a gente constrói os 80 e e aí em algum momento a gente toca a bola para as be irem fazendo as modularizações.  
**Aurelio Saraiva:** eh, no médio e longo prazo, eh, toda essa estrutura não deveria ficar com o CJ Tools, tá?  
**Andre Da Silva Cardoso:** M.  
**Aurelio Saraiva:** Eu acho que CJ Tools constrói inicialmente a a estrutura básica ali assim, né, para para ajudar a sair sair do zero, tá? Eh, nesse ponto e aí eh cada time vai ficar responsável por um bloco desse aí praticamente, tá? Então, eh, o time deat vai ficar responsável pelo bloco de dados pessoais e e veículos, responsabilidade deles,  
**Tulio Coelho Lemos Freitas:** M.  
**Aurelio Saraiva:** né? O time de offs responsável pelo bloco de de condições da proposta. Então, teoricamente, a gente deve delegar esses blocos aí, né, de construção pros times que são expero do serviço para isso, tá?  
**Tulio Coelho Lemos Freitas:** Uhum. O resumo é,  
**Aurelio Saraiva:** Eh, isso no no médio prazo,  
**Tulio Coelho Lemos Freitas:** a gente a gente faz a tá nesse primeiro.  
   
 

### 00:35:42

   
**Aurelio Saraiva:** tá? no méo no médio prazo e a gente tá tentando sair do zero aqui.  
**Tulio Coelho Lemos Freitas:** É, não. Então é isso que eu tô porque assim, CJ Tools vai meio que fazer a a o embasamento, a arquitetura e fazer os, vamos dizer, os 80% iniciais para sair do zero. Aí daí paraa frente, tipo, tá entregue uma V1 aqui robusta. daí paraa frente, personalizações e modularizações, etc. Vai com as beus, não, né? Com os times responsáveis pelos dados. E último aqui para para matar que já passou um pouco do tempo, eh, nós podemos tomar como verdade que Renan, Aurélio, eh, e Tat, né, que tá de férias, mas no caso ela que tá tá representando por AutoECIT, são os nossos stakeholders, vocês são os nossos clientes. Exemplo, se tiver algum problema, alguma dúvida durante essa construção que a gente tá trazendo, são vocês que vão nos dizer ou tem alguma outra pessoa que deveria estar envolvida além de vocês?  
**Aurelio Saraiva:** Primeiro nível, pode chamar o Renan e eu aí.  
   
 

### 00:36:40

   
**Aurelio Saraiva:** Eh, e segundo nível, se a gente tiver algum problema voltar para negócio, a gente aciona negócio para para ajudar,  
**Tulio Coelho Lemos Freitas:** Tá bom, show de bola.  
**Aurelio Saraiva:** tá?  
**Renan Santos:** Boa. Eu ia só complementar ali sobre a essa questão do 8020, né? O acho que é legal também vocês terem esse status de eh padronização, tá? Porque o o quando a gente chegar num ponto de desenvolvimento que cada dev vai cada time vai poder estar desenvolvendo ali dentro do do backoffice, né? Eh, é legal passar pelo menos por vocês ali, tanto não só na criação de componentes, né, que o que a gente falou, né, tipo, precisa uma calculadora, a calculadora em si, como ela vai funcionar, talvez seja tudo possa fazer. Quem vai implementar essa calculadora em alto, algum dos times ali das outras quedas vai colocar, tá? Mas acho que essa padronização também de layout, de de para não ficar muito muita gente colocando coisa nova ali sem seguir um determinado padrão, tá? Acho que isso seria legal também ficar ficar um pouquinho no escopo de vocês ali no futuro,  
**Aurelio Saraiva:** Что?  
**Renan Santos:** né?  
**Erika Miwa Takahama:** Eh,  
**Tulio Coelho Lemos Freitas:** Boa.  
**Erika Miwa Takahama:** o que a gente tem pensado em design é a gente conseguir criar no Figma, por exemplo, esses próprios componentes assim e já deixar esse padrão definido,  
   
 

### 00:37:48

   
**Tulio Coelho Lemos Freitas:** No.  
**Erika Miwa Takahama:** tipo um card, vai ter sempre essa essa estrutura de título,  
**Renan Santos:** Isso.  
**Erika Miwa Takahama:** conteúdo, botão, etc. Eh, e aí eh qualquer pessoa que for pegar e precisar fazer essa essa adaptação, né, implementação, já consegue pegar esse padrão e já replicar.  
**Renan Santos:** Isso. Perfeito. O ideal é que os times consigam replicar coisas existentes. Já tenha uma piada em Figma. Talvez não precisa estar com código, tá? Você não precisam codar a calculadora porque não faz sentido, porque ela é uma integração com price e tal, não precisa ter, fica no escopo do de cada time. Mas essa padronização visual e talvez até uma padronização de código ali que já tem, né, do do que o Aurélio iniciou lá e o pessoal tem trazido.  
**Andre Da Silva Cardoso:** E tem o mono né, cara?  
**Renan Santos:** Legal  
**Andre Da Silva Cardoso:** Eu acho que o ideal é a gente tentar pensar na evolução do mono para atender isso.  
**Aurelio Saraiva:** S.  
**Renan Santos:** isso.  
**Tulio Coelho Lemos Freitas:** tem eh e cara, e aí uma coisa que ficou faltando que é super importante, eh já que vocês são os nossos clientes, É quando a gente colocar, começar a colocar a mão na massa disso, porque eu acho que não vai demorar, né, André?  
   
 

### 00:38:53

   
**Tulio Coelho Lemos Freitas:** A gente tá finalizando as outras demandas ali. Acredito que já em abril, semana que vem, na outra já começa a trabalhar mais nisso, né? A com relação às entregas, né? A gente, a Érica mostrou ali várias, vários campos, né? Tem o header, depois tem aquelas abas, aí tem a, como o André disse, da esquerda paraa direita, priorização, etc. Mas a gente deve colocar isso num roadmap, tá? Aí André vai, André e Eric vão me ajudar nós três aqui. Vamos colocar isso num roadmap assim que faça sentido.  
**Andre Da Silva Cardoso:** M.  
**Tulio Coelho Lemos Freitas:** A gente vai precisar da do apoio de vocês para dizer se tá fazendo sentido, porque imagino eu que a construção disso tudo que ela mostrou aqui, eu não sei o tamanho, tá? Eu não sou de engenharia, mas sei lá, deve durar um quarter até, até mesmo mais, não sei. Eh,  
**Aurelio Saraiva:** Qu não, cara.  
**Tulio Coelho Lemos Freitas:** mas às vezes depende do time,  
**Aurelio Saraiva:** Tá faz uma semana a gente v tá cordando isso aí já com  
   
 

### 00:39:42

   
**Tulio Coelho Lemos Freitas:** depende do time, né? Aí o André que vai me  
**Aurelio Saraiva:** Вот.  
**Andre Da Silva Cardoso:** A gente vai,  
**Tulio Coelho Lemos Freitas:** dizer.  
**Andre Da Silva Cardoso:** eu vou, vou. O time tá novo ainda, o pessoal ainda não tá acostumado com isso. Os três são plenos, então assim, eu vou, eles são bem bem, como é que é o nome? Bem proativos e sacam muito o Taqueda. Então tá sendo, Taqueda e o Eduardo são ótimos, a Naionara já conhecia um pouco. Então eu acho que tipo assim, exibir na tela, depois que a gente tiver a tela da Érica, eu acho que o o negócio é que eles vão ter que perguntando, conversando com a com os responsáveis, né? para ir trazendo as coisas, mas eu acho que eles vão evoluir bem para entregar isso tudo. Eu acho que talvez demore um pouco, mas vamos acompanhando, vendo como é que eles vão entregando. A gente vai batendo isso aqui semanalmente com  
**Tulio Coelho Lemos Freitas:** É, então aí que aí  
**Aurelio Saraiva:** É, eu sou, é, não te preocupa não,  
**Andre Da Silva Cardoso:** vocês.  
   
 

### 00:40:30

   
**Aurelio Saraiva:** também eu sou o stakeh hold que tá revisando PR aí, tá revisando PR e colocando os robozinho para trabalhar também junto, tá? Com o time, tá? Então o time não vai trabalhar sozinho nesse ponto,  
**Andre Da Silva Cardoso:** Maravilha.  
**Aurelio Saraiva:** não, tá? Eu vou vou dar uma mão aí para acelerar isso  
**Tulio Coelho Lemos Freitas:** Boa. Aí é porque o meu ponto era o seguinte,  
**Aurelio Saraiva:** aí.  
**Andre Da Silva Cardoso:** Maravilha.  
**Tulio Coelho Lemos Freitas:** porque assim, a gente vai ter que entregar isso em partes, né? Se for tão rápido quanto você falou e orelha uma semana, ótimo, né?  
**Aurelio Saraiva:** Tô tô zoando assim.  
**Tulio Coelho Lemos Freitas:** Mas assim, a gente vai precisar entender, tipo assim, cara, eu preciso ter aquela parte de persons até final do mês.  
**Aurelio Saraiva:** S  
**Tulio Coelho Lemos Freitas:** A gente vai precisar ter isso aqui até semana que vem. Eh, e aí vocês vão ter que ajudar a gente na na balização, mas a gente vai tentar montar um roadmapzinho aqui. O André vai dizer as capazes do time. A gente vai cruzar isso, eh, para tentar trazer para vocês.  
   
 

### 00:41:11

   
**Tulio Coelho Lemos Freitas:** Não sei se na semana que vem a gente já tem isso, talvez. Sim. Eh, vai depender da organização nossa de tempo, mas o quanto antes a gente tiver, a gente compartilha com vocês, tá bom?  
**Renan Santos:** Boa. Não, ó, essa primeira entrega, cara, a gente tá chamando de V1, tá? Ela é pro dia 6 de abril.  
**Tulio Coelho Lemos Freitas:** Угу.  
**Renan Santos:** Então, tem, contando com essa semana atual, tem três semanas. Aí a gente tá trabalhando muito com o final de março como prazo para ter essa semana de de primeira semana de abril ali mais tranquila, tá? Eh, mas pode considerar essa data, 6 de abril, e só aquele o que seria obrigatório ter ali, né, que o que a gente falou de priorização, eh, dados da proposta da LP em si, que que eu só tenho na LP, não tem como buscar em outro outro lugar, e o histórico, talvez, que também é a mesma coisa, ele só tem hoje na é só a Láp que traz esse histórico. Acho que esse seria o principal da primeira entrega, tá? Eh, que é a primeira aba que a que Érica mostrou e a do histórico lá que não tem pronto ainda, mas pode ser bem bem simplificada god benefícios.  
   
 

### 00:42:05

   
**Renan Santos:** o restante ali, contrato, esse tipo de coisa, dá para ir incrementando mesmo,  
**Tulio Coelho Lemos Freitas:** Tá.  
**Renan Santos:** tá?  
**Tulio Coelho Lemos Freitas:** Eh, quando você fala do histórico é a timeline, né?  
**Renan Santos:** Isso, aquela timeline mais básica ali.  
**Tulio Coelho Lemos Freitas:** Tá. Tá  
**Renan Santos:** Acho que isso é o que é mais importante agora para pelo menos a pessoa que for olhar essa tela se situar,  
**Tulio Coelho Lemos Freitas:** bom.  
**Renan Santos:** tá? De que existe uma proposta, é status, tá? Também status da proposta que fica no aquele resumão ali, a primeira aba ali que são dados da lap em si, né? Dados da proposta que eu não tenho em person, não tenho em outros componentes e esse histórico. Acho que isso que é o principal que essa tela precisa ter. Depois a gente incrementa com informações. É, como eu falei para Érica, se precisar put, precisa saber algum dado pessoal da pessoa, cara, eu vou no clientes lá, busco pelo CPF e tá lá, tipo, tem esses dados já no backoffice, né? Só não tá melhor experiência, porque a melhor experiência é que esteja tudo  
**Erika Miwa Takahama:** É que é que eu acho que o assets também a gente não tem nenhuma outra forma de  
   
 

### 00:42:48

   
**Renan Santos:** junto.  
**Erika Miwa Takahama:** acessar visualmente assim no backoffice.  
**Aurelio Saraiva:** Uhum. É isso.  
**Erika Miwa Takahama:** Eh,  
**Renan Santos:** Boa, boa. É, também precis precisaria ter o dado do veículo.  
**Tulio Coelho Lemos Freitas:** Mas aí é tudo,  
**Renan Santos:** Ah, que é dado do veículo,  
**Tulio Coelho Lemos Freitas:** mano.  
**Renan Santos:** dado da lapistórico.  
**Tulio Coelho Lemos Freitas:** É, mas assim, só dá dá é tudo que Ericaa mostrou praticamente. Tipo, ela mostrou 4 a, você falou três. Assim, eu é porque eu tô sofrendo aqui por antecedência, porque eu não sei o tamanho,  
**Aurelio Saraiva:** ansios  
**Tulio Coelho Lemos Freitas:** o tamanho disso, tipo André que é o cara da engenharia. E a Érica vai vai fazer vai vai fazer os ajustes ali.  
**Andre Da Silva Cardoso:** Não, eu eu preciso eu preciso entender ainda a o time tá me parecendo, eu tô me adaptando ao time ainda com o o truput do time, entendeu? as is ainda tão estavam um pouco genéricas, o pessoal ainda tá, a gente ainda tá se adaptando. Eu acho que quando a gente tiver uma coisa mais bem definida do que que é para fazer mais claramente, vai ficar bem mais tranquilo de evoluir.  
   
 

### 00:43:45

   
**Andre Da Silva Cardoso:** Mas ainda assim eu não, eu vou fazer um roadmap sem datas muito fixas ainda no primeiro  
**Tulio Coelho Lemos Freitas:** Mas, mas ô André,  
**Andre Da Silva Cardoso:** momento.  
**Tulio Coelho Lemos Freitas:** você escutou ele falando que ele quer para 6/04,  
**Andre Da Silva Cardoso:** A exibição da de quê?  
**Tulio Coelho Lemos Freitas:** tipo tudo.  
**Andre Da Silva Cardoso:** de tudo.  
**Tulio Coelho Lemos Freitas:** É praticamente tudo. que tá não tá batendo.  
**Renan Santos:** Ó, para dar uma tranquilizada, tá?  
**Tulio Coelho Lemos Freitas:** M.  
**Renan Santos:** O boa parte do que a Érica trouxe no layout são coisas que já tem, tá? Não é nada muito novo assim que, tipo, vai ser criado do zero, tá? Os campos formulário, todos têm padrão de aba, tem padrão de acórdeo ali,  
**Andre Da Silva Cardoso:** Угуm.  
**Renan Santos:** já tem algumas telas, tem coisas de autofim, tem coisas do de benefícios lá, muito dá para ser aproveitado, tá? Então o desenvolvimento não vai ser tipo um desenvolvimento do zero, como se aquele layout a gente fosse ter que escrever tudo que tem ali. Então ajuda a tranquilizar um pouco. Segundo ponto é que tem esse projeto especificamente do Becof, a gente tem usado bastante a ele tá bem documentado, dá para se apoiar bastante n nas ferramentas de a que a gente tem para desenvolver, tá?  
   
 

### 00:44:39

   
**Renan Santos:** Claro que vai depender da pessoa, como o André falou, tem que ver o time, tem ver como o time vai tá, como é que ele tá desenvolvendo, porque é novidade, tá? É novidade para várias pessoas ali. Então, entendo que tem esse ponto, tá? E acho que uma coisa talvez orelha para se confirmar, tá?  
**Andre Da Silva Cardoso:** M.  
**Renan Santos:** Se a gente chegar 6 de abril, putz, e não tem uma tela pronta ainda da Lap, cara, não é o maior problema do mundo, tá? É legal trabalhar com essa data, ter um escopo fechado para essa data, pro time ter uma visão. É, mas se a gente atrasar uma semana, alguns dias, cara, a gente contorna. Dá um jeito de contornar assim, sabe? Eh, se vocês, mas, mas de novo, acho que é melhor vocês avaliarem mesmo ali, tipo, pô, qual que é o escopo, o que que é o projeto, como é que o time sente que se se o time sente que vai dar para desenvolver ali ou não, e daí trazer pra gente, falar: "Cara,  
**Andre Da Silva Cardoso:** Угуm.  
**Renan Santos:** putz, a gente vai conseguir só pro dia 15 de abril, cara.  
   
 

### 00:45:24

   
**Renan Santos:** Beleza, a gente alinha aqui com o negócio, cara, ok, você x, tipo, ah, se precisar de informação, pede, abre um ticket nesse meio tempo, a gente dá um jeito, sabe?  
**Aurelio Saraiva:** É, eu acho que eh eu concordo com com Renan aí eh nesse ponto eh se não tiver no dia 6 de abril a todos os dados, tá tudo bem, mas eu não posso chegar no 6 de abril, não tem nada, sabe?  
**Andre Da Silva Cardoso:** Não,  
**Aurelio Saraiva:** Eu tenho,  
**Andre Da Silva Cardoso:** com certeza não.  
**Aurelio Saraiva:** eu tenho eu tenho que ser capaz,  
**Tulio Coelho Lemos Freitas:** Oh.  
**Aurelio Saraiva:** ó, 6 de abril, tá? O que que eu tenho que ser capaz, tá? Isso é innegociável, tá? Eh, eu tenho que conseguir buscar lá pelo CPF, tá? Eu tenho que ter o resumo lá em cima, eu tenho que ter os dados da condições da proposta,  
**Tulio Coelho Lemos Freitas:** Угу.  
**Aurelio Saraiva:** né? E eu tenho que ter pelo menos a a timeline, o step. Então assim,  
**Andre Da Silva Cardoso:** Ja.  
**Aurelio Saraiva:** esses esses três pontos são innegociáveis.  
   
 

### 00:46:09

   
**Aurelio Saraiva:** Por quê? Porque eu preciso saber onde que a pessoa parou. Você saber que existe uma proposta para aquela pessoa quando ela ligar para ser, né? Agora, se ela não conseguiu ver qual que é o e-mail dela que tá lá, qual que é o CPF dela que tá lá, se lá cadastrado, isso a gente vai ajudando aqui, sabe? Quando o problema maior é quando chega lá em TX, CX começa a pesquisar e não descobre, olha, eu não encontrei nada de você nessa na base de dados, eu não sei nem quem é você, tá? Então o ponto é, então eu acho que é só essa situar essa o básico que tem pro dia se, tá? E e aí o que que eu ia comentar?  
**Andre Da Silva Cardoso:** Ja.  
**Aurelio Saraiva:** E aí eu perguntava para paraa Érica, eh, quando que quando que a gente teria um a frame já estável assim, mesmo mesmo que eu não tenha os campos 100% definidos ainda de cada estrutura dessa aí.  
**Erika Miwa Takahama:** essas o performout design essa semana acho que a gente já consegue fechar o sem ter o,  
**Aurelio Saraiva:** Tá  
**Erika Miwa Takahama:** né,  
**Aurelio Saraiva:** legal.  
**Erika Miwa Takahama:** todos os campos certinhos.  
   
 

### 00:47:11

   
**Erika Miwa Takahama:** Certeza que vai tá vai implementar,  
**Aurelio Saraiva:** Isso,  
**Erika Miwa Takahama:** né?  
**Aurelio Saraiva:** isso. Mas o essa estrutura a gente já consegue já fechar essa semana, né?  
**Erika Miwa Takahama:** Uhum. Sim. M.  
**Aurelio Saraiva:** Tá legal? Porque aí é é fechando essa estrutura aí, né? Aí é eu entro junto com o time para ajudar o time a avançar com isso, tá?  
**Renan Santos:** Acho que um o você acha que o carro asset ali, Aurélio, é obrigatório pro dia se também ou dá para conviver assim ali?  
**Aurelio Saraiva:** Não, acho que assim, eh, seria bom ter, sabe? Mas a questão é eh o que que é mais sofrido no dia que a pessoa ligar para cá e perguntar algum suporte, pelo menos descobrir que ela tem um empréstimo e que ela tá e que ela parou na etapa X dentro do processo, sabe? E mesmo que eu não consiga saber o por que eu parei naquela etapa, né, eu acho que é é pelo menos não deixar o time de seit cego, né, com relação aqui em que eles estão no telefone. Aí vai acontecer ali a situação que a o Cleate quer confirmar o carro que ele colocou aqui na na proposta porque ele botou num carro XPT.  
   
 

### 00:48:16

   
**Aurelio Saraiva:** Gente, a gente vai tá ali, abre um canalzinho de crise, né, que a gente vai ter do lançamento e e a gente consulta no banco de dados e vê, olha, não, o carro dele é um Honda Cívica aqui, né? Beleza.  
**Renan Santos:** Boa. É,  
**Andre Da Silva Cardoso:** Mm.  
**Renan Santos:** eu pergunto mais claro, Lina, o que que é obrigatório, o que que é bom ter ali,  
**Aurelio Saraiva:** Угу.  
**Renan Santos:** que daí deixa o ID por último, que é o que a gente falou, né? coloca na ordem ali o que que é mais obrigatório para puxar primeiro. Precisar de apoio também, cara, galera de engenharia ali,  
**Andre Da Silva Cardoso:** Não é,  
**Tulio Coelho Lemos Freitas:** Ó,  
**Renan Santos:** tem o canal do Protect lá,  
**Andre Da Silva Cardoso:** a gente vai batendo nas semanalmente a gente vai batendo  
**Renan Santos:** eh, a gente se ajuda ali também.  
**Tulio Coelho Lemos Freitas:** é,  
**Andre Da Silva Cardoso:** M.  
**Tulio Coelho Lemos Freitas:** é que assim, eu não vou eu vou bater de novo na mesma tecla, tá? Tipo, vocês estão colocando obrigatório, etc. Eu sei que a Aurel vai ajudar e tal, Renan também vai ajudar, porém e nosso time não tá parado, a gente tá com algumas entregas para serem finalizadas.  
   
 

### 00:49:05

   
**Tulio Coelho Lemos Freitas:** A gente tá no dia 17/03. Eh, imagino que ess as coisas de IA que a gente tá fazendo, finalização da migração dos MDOs, tô chutando, tá, André? Você sabe mais do que eu aí, mas imagino que, sei lá, deve ter na final da semana que vem, dia 27. Então, realmente teria uma semana que é do dia 30 ao dia 3, que nem sei se tem feriado nessa data, mas acho que não, para fazer isso tudo. Então, assim, tá me preocupando, tô sofrendo por decedência, mas acho que André, Túlio e Erica vou ter que entrar aqui para dentro de casa e ver o que é possível. Vocês já vocês pediram o que vocês querem aqui agora. Agora a gente vai ter que entender e ver que que dá para entregar. Tô assim preocupado porque é bastante coisa e temos pouco  
**Renan Santos:** Boa. Eh,  
**Tulio Coelho Lemos Freitas:** tempo.  
**Renan Santos:** eu ia até perguntar sobre isso, cara. Vocês vocês conseguem repriorizar isso? Tipo, quem que é o stakeholder dessas demandas que estão agora?  
   
 

### 00:49:53

   
**Renan Santos:** Porque eu acho que o Aurélio consegue ajudar com essa repriorização daí,  
**Tulio Coelho Lemos Freitas:** Não, na verdade a gente precisa acabar o que a gente começou.  
**Andre Da Silva Cardoso:** Só tem uma coisa que tá na linha.  
**Renan Santos:** tá?  
**Andre Da Silva Cardoso:** É,  
**Tulio Coelho Lemos Freitas:** Yeah.  
**Andre Da Silva Cardoso:** a gente tá, a única coisa que a gente tá na linha é a conexão com a Creia, que tá bem avançada. Então, até parar agora no meio vai ser complicado. Isso é a visão do do final do ano que foi, p\*\*\*\*, a gente tava na reunião com Vorc Vorcano, né? Forcano. Então assim, essa a gente não vai conseguir parar agora, mas pelo menos a gente vai entregar essa primeira parte. E o, a gente já tinha conversado com o Maçã e o Maçã tinha comentado essa parada da do visualizador de lápis, uma coisa mais simples, eh,  
**Renan Santos:** M.  
**Andre Da Silva Cardoso:** nesse sentido e já tinha esse alinhamento. Então, a gente sabe, só que a ideia mais era, a gente vai aproveitar o espaço que sobrar no Kon para começar a fazer isso. Era um visualizador basicamente da LEP e como eu disse, a gente é adicionando os detalhes, né?  
   
 

### 00:50:45

   
**Andre Da Silva Cardoso:** Então eu acho que e isso obviamente vai depender da da velocidade do time. Eu acho que o eu acho que o time tem uma boa uma capacidade boa de entregar uma parte bem interessante. Agora, o quanto em termos de complexidade, eu não, eu não sei, mas obviamente eu acho que semana que vem a gente já começa a ver o quanto o pessoal avançou. A gente faz aqui, a gente tem as reuniões semanais, a gente bate, discute. Amanhã a gente tem uma reunião também com o, ah, como é que é o nome dele? Com Renato e com o o Renato Gonçalves, né? E o Maçã. Então, a gente traz isso para eles e já joga isso para eles e explica essa repriorização para eles. Eles podem também dar o ponto deles e aí a gente realinha com conversa para definir essas coisas.  
**Renan Santos:** Boa. É, eu até eu até perguntei, né, essa questão de reprização, porque lá no InPA eu falei com a Rafa, cara, eu falei, cara, se não vocês entenderem que não dá tempo mesmo de fazer, a gente poderia duplicar o benefícios, tá? Como tá benefícios hoje lá, porque pelo que a gente levantou, os requisitos são bem parecidos, né?  
   
 

### 00:51:47

   
**Andre Da Silva Cardoso:** M.  
**Renan Santos:** Não sei que que coralho acha,  
**Aurelio Saraiva:** É, então eh,  
**Renan Santos:** mas  
**Aurelio Saraiva:** eu acho que não vale, tá? Quando eu falei de replicar o benefício, seria replicar o layout, tá? A estrutura, ou seja, eu vou seguir aquela estrutura,  
**Renan Santos:** isso  
**Aurelio Saraiva:** mas for baixo, eu teria que codar tudo igual praticamente, tá? Eh,  
**Renan Santos:** So  
**Aurelio Saraiva:** mas assim, o o que me impede de usar o o consignado ali era a ausência, não, o que me fazia usar o consignado era a ausência da gente ter um layout, tá? Só que a ECA já fez esse layout e já fez esse varf frame. Então, com esse varfame a gente já consegue refazer tudo que a gente  
**Renan Santos:** É,  
**Aurelio Saraiva:** precisa.  
**Renan Santos:** mas eu digo por por velocidade mesmo, cara. Se eu duplicar o benefícios, eu, o meu esforço vai ser mais simples, porque eu só vou trocar o que tá intrínse aí de benefícios, conção,  
**Aurelio Saraiva:** Eh, não,  
**Renan Santos:** prção backend,  
**Aurelio Saraiva:** ele tá tem coisas amarradas ali.  
   
 

### 00:52:33

   
**Renan Santos:** não,  
**Aurelio Saraiva:** A, o BPL,  
**Renan Santos:** tá?  
**Aurelio Saraiva:** tá? Eu vou ter que dar,  
**Renan Santos:** Então seria tão difícil,  
**Aurelio Saraiva:** eu vou ter eu vou gastar vou ter que gastar um tempo.  
**Renan Santos:** tão difícil quanto  
**Aurelio Saraiva:** É, não é que tão difícil quanto, mas assim,  
**Renan Santos:** fazer.  
**Aurelio Saraiva:** eu vou acabar mexendo em coisa e fazer bifurcação com o código, tá? E depois eu vou ter que refatorar e porque, cara, vai dar vai dar ruim de manutenção depois, né?  
**Renan Santos:** Tá  
**Aurelio Saraiva:** E acaba não valendo a pena, tá? Então assim, quando eu mencionei de replicar o consignário,  
**Renan Santos:** beleza.  
**Aurelio Saraiva:** cara, era usar a estrutura do matri que a gente usou ali, né, e criar com base nela, né? Mas isso a Érica já definiu o layout, então defini o layout aqui a gente já consegue avançar.  
**Renan Santos:** Beleza.  
**Tulio Coelho Lemos Freitas:** Boa. Fechado. Vamos, eh, Túlio, Túlia, André e Erica, vamos fazer um dever de casa aqui e olhar para dentro aqui e ver o que é possível.  
   
 

### 00:53:22

   
**Tulio Coelho Lemos Freitas:** Se não for, a gente também fala com vocês. Vou pedir para Ah,  
**Andre Da Silva Cardoso:** E tem só um comentário extra.  
**Tulio Coelho Lemos Freitas:** não  
**Andre Da Silva Cardoso:** Eh, Thigo Nazaré aqui tá me pedindo coisas também relativas à formalização e operação do do autofim com relação a ao Zorro. Tem outras priorizações que o pessoal tá pedindo. Eu vou ter que levar isso tudo para maçã e definir a a priorização,  
**Aurelio Saraiva:** Uhum.  
**Andre Da Silva Cardoso:** porque o time novamente, cara, isso não é desmerecendo meu time de forma alguma, mas são três plenos, né,  
**Aurelio Saraiva:** É,  
**Andre Da Silva Cardoso:** cara? Isso é uma coisa que me preocupa um pouquinho.  
**Aurelio Saraiva:** é o o ponto é que deveria tá eh André, assim, o ponto é que a gente tem que conversar com maçã, tá? Porque assim, tem duas coisas aqui, tá? Uma coisa eh nova arquitetura, a gente deveria ter uma frente dedicada a isso, tá? E outra coisa é cató, né?  
**Andre Da Silva Cardoso:** Uhum.  
**Aurelio Saraiva:** Tipo essas frente aí é catelor e aí a gente não tá tendo essa divisão em CJ to, né,  
   
 

### 00:54:08

   
**Andre Da Silva Cardoso:** É, pois  
**Aurelio Saraiva:** assim como a gente fez com as outras friends. Então eu tentaria entrar com essa discussão com maçã porque precisa dividir,  
**Andre Da Silva Cardoso:** é.  
**Aurelio Saraiva:** porque a gente tá competindo com a atelió aqui com coisas que a gente precisa desenvolver novas, né?  
**Andre Da Silva Cardoso:** Sim,  
**Aurelio Saraiva:** Tá gente, eu vou precisar sair,  
**Andre Da Silva Cardoso:** eu acho que não.  
**Aurelio Saraiva:** tá?  
**Andre Da Silva Cardoso:** Eh,  
**Tulio Coelho Lemos Freitas:** Auréli,  
**Andre Da Silva Cardoso:** eu também.  
**Tulio Coelho Lemos Freitas:** eu preciso de um minuto com vocês. Aí se puder um minuto,  
**Renan Santos:** Pode falar.  
**Aurelio Saraiva:** É o Tá bom.  
**Tulio Coelho Lemos Freitas:** um minuto, um minuto,  
**Aurelio Saraiva:** Vai lá, vá lá,  
**Tulio Coelho Lemos Freitas:** um minuto.  
**Aurelio Saraiva:** vá lá. É que eu ten um bebê chorando.  
**Tulio Coelho Lemos Freitas:** Valeu, André. Tchau, Eric.  
**Aurelio Saraiva:** Ja.  
**Tulio Coelho Lemos Freitas:** Obrigado. É um minuto de bebê chorando é meio, mas é rápido, cara. Eh, reunião que a gente teve lá com o Forcano na quinta-feira passada no Imperson, ela foi bem eh não sei se você chegou a falar com alguém, Aurélio, sobre ela.  
   
 

### 00:54:50

   
**Aurelio Saraiva:** Ô,  
**Tulio Coelho Lemos Freitas:** Não.  
**Aurelio Saraiva:** falei com você.  
**Tulio Coelho Lemos Freitas:** Boa, cara. A visão que o que o forcano tem é de, tipo assim, que o portal de operações ele é efêmero. Essa palavra quem falou foi até o Igor, tipo que vai morrer muito daqui a pouco. De assim, a visão que o Forcano tem é que tudo vai virar IA e que daqui a pouco os consultores não vão ter que precisar de um portal, eles vai ser tudo agentes de IA, etc, etc. E falou que até o final do ano isso tem que tá pronto, que esse é o foco de acreditos. Enfim, esse é um resumão aqui de 30 segundos que rolou.  
**Aurelio Saraiva:** É, tá. É, eu vi, eu vi esse ponto aí. Eu vou ter que puxar uma conversa com Focando, que não é um,  
**Tulio Coelho Lemos Freitas:** É,  
**Aurelio Saraiva:** não é tão mágico assim.  
**Tulio Coelho Lemos Freitas:** é. Então, pois é.  
**Aurelio Saraiva:** Sim.  
**Tulio Coelho Lemos Freitas:** Aí o que me preocupou foi  
   
 

### 00:55:30

   
**Aurelio Saraiva:** Tipo, eu não vou,  
**Tulio Coelho Lemos Freitas:** porque  
**Aurelio Saraiva:** eu não vou mostrar todos os dados mal proposta do cliente numa numa mensagem de texto,  
**Tulio Coelho Lemos Freitas:** é,  
**Aurelio Saraiva:** sabe? Eu vou acabar com a usabilidade.  
**Tulio Coelho Lemos Freitas:** então assim, pois é. E aí no final das contas o que me preocupou foi isso de tipo assim,  
**Aurelio Saraiva:** Jesus  
**Tulio Coelho Lemos Freitas:** tudo que a gente tá fazendo, essas coisas que a gente tá fazendo aqui de Lap, a migração da nova arquitetura, etc e etc, etc. se o trem vai morrer, ele falou daqui se 9 meses no máximo e ele falou isso umas 10 vezes na reunião, tá? Que você pode perguntar para quem tava lá e foi muita gente que tava lá. Ficou assim tipo: "E aí a gente tá realmente construindo algo que vai morrer?" E tudo bem se for alinhado, mas não sei se é isso aí, talvez vha a pena bater no forcano e ver se a visão é realmente essa, porque a gente tá meio que assim no meio do barco aqui, né? Estamos estamos derivando. Tá bom. Tá bom.  
   
 

### A transcrição foi encerrada após 00:56:31

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr