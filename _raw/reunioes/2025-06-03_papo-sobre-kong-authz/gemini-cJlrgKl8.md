# ð Anotações  

 3 de jun. de 2025

## Papo sobre Kong Authz

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Bruno Rocha](mailto:bruno.rocha@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Reinaldo Bocchi](mailto:reinaldo.bocchi@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Aristoteles Coutinho Costa](mailto:aristoteles.costa@creditas.com) [Diogo Nunes](mailto:diogo.nunes@creditas.com)

Anexos [Papo sobre Kong Authz](https://www.google.com/calendar/event?eid=M3RwZWUycGxyNHN2NXQzOWozZWRpdXM3amEgcmVpbmFsZG8uYm9jY2hpQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.gewntpq2sf4k) [Gravação](https://drive.google.com/file/d/1K-IxD2w3Sjaz-iS_2Y3IPff02D_b_UXu/view?usp=drive_web) 

  

### Resumo

Reinaldo Bocchi levantou problemas de granularização de acessos, exposição indevida no Kong, vulnerabilidade do GraphQL e confiança excessiva no plugin Credita JWT, com Aurélio complementando a discussão sobre os tipos de tokens e a falta de restrições. Para mitigar essas questões, foi decidido avançar com a implementação do Credita JWT no Ingress, descartando a abstração de host no Kong, e tornar obrigatória a declaração de aplicações comunicantes nesse processo. Os participantes Reinaldo Bocchi e Aurélio discutiram detalhadamente os desafios da migração, coexistência com o IPGate, tratamento de exceções e a necessidade de um design bem definido, além de explorarem brevemente o potencial do Cloudflare Zero Trust e a autenticação no núcleo com o IDC do Kubernetes.

### Detalhes

  - **Problemas de Granularização de Acessos e RBAC** Reinaldo Bocchi iniciou a discussão sobre as limitações na granularização de acessos na infraestrutura, mencionando a ausência de um controle de acesso baseado em papéis (RBAC). Ele exemplificou a problemática com credenciais de serviços mantendo acesso mesmo após a saída de um usuário da empresa, expondo a falta de gerenciamento de permissões no Kong ([00:00:00](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.wfxzsr5w68zl)) ([00:02:51](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.k9tc336v8ulk)).
  - **Exposição Indevida no Kong e Tipos de Tokens** Reinaldo Bocchi e Aurélio discutiram a exposição excessiva de aplicações para a internet através do Kong, utilizando diversos tipos de tokens (cliente, integração, consultor, interno) sem restrições adequadas. Foi identificado que muitas aplicações aceitam qualquer tipo de token, permitindo acesso indevido a dados sensíveis ([00:01:38](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.b82903wu6x1m)). A ausência de um guideline e de um code review criterioso para a exposição de aplicações e o uso de tokens foi apontada como um problema básico ([00:02:51](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.k9tc336v8ulk)).
  - **Vulnerabilidade do GraphQL** Reinaldo Bocchi mencionou que o GraphQL também apresenta um problema de segurança, pois uma aplicação exposta por um motivo específico pode ser usada para consultar outros endpoints GraphQL, potencialmente expondo dados PII indevidamente ([00:02:51](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.k9tc336v8ulk)).
  - **Confiança Excessiva no Plugin Credita JWT e Falta de Restrições** Reinaldo Bocchi exemplificou como serviços ativam o plugin Credita JWT, confiando na autenticação interna, mas sem restringir os tipos de clientes ou personas aceitas por endpoints sensíveis. Aurélio comentou que alguns endpoints aceitam múltiplos tipos de clientes (internal client, consultant, user account) sem a devida restrição, expondo uma falta de granularidade no controle de acesso ([00:04:17](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.xowm46l8p1h)).
  - **Implementações Específicas e Legado** Reinaldo Bocchi apontou que algumas aplicações mais novas implementam proteções específicas, restringindo o acesso a certos tipos de clientes ou até mesmo a usuários específicos (via username) ([00:05:44](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.xrrg41un7kk8)). No entanto, ele observou que a replicação de templates sem a devida configuração e um legado de aplicações criadas antes da implementação de padrões de segurança resultam em exposições inadequadas ([00:07:01](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.6u5ann3p5409)).
  - **Hosts e Diferenciação entre Ambientes** Reinaldo Bocchi mencionou a falta de conhecimento sobre a diferença entre os hosts (como IPI.creditas vs. cong.creditas) e a prática de simplesmente copiar configurações, levando à exposição desnecessária de aplicações internas na internet. Foi esclarecido que IPI.creditas é para comunicação interna, enquanto cong.creditas e IPI.creditas são expostos externamente ([00:08:08](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.ci126mxac8ek)).
  - **Possível Melhoria com Pré-Processamento de Arquivos do Kong** Reinaldo Bocchi sugeriu que, como os arquivos de configuração do Kong são pré-processados, seria possível adicionar uma abstração para a definição de hosts, como um campo "publicamente exposto". Isso facilitaria a configuração e evitaria erros na definição de quais hosts devem ser utilizados para diferentes tipos de exposição (interna ou externa) ([00:13:51](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.wgtx35gkqnpd)).
  - **Estratégia de Utilizar o Kong do Componente para Comunicação Interna** Reinaldo Bocchi propôs a ideia de utilizar o Kong do componente para comunicação interna, o que permitiria um controle mais rigoroso sobre a exposição à internet, cobrando justificativas para qualquer PR que exponha um serviço externamente ([00:15:11](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.c8psaa8ecrkq)).
  - **Uso do Plugin no Ingress e Solução de Backoffice Unificado** Reinaldo Bocchi mencionou duas propostas no Canvas que se complementam: permitir o uso do plugin no Ingress para autenticação interna e a unificação dos serviços de backoffice. A ideia é que serviços internos não precisem ser expostos no IPGate, com a autenticação sendo feita internamente, e o IPGate ficaria restrito a serviços para clientes ([00:16:28](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.vwyljqvqyjqw)). A solução de backoffice notificado, segundo Reinaldo Bocchi, permitiria expor apenas o backoffice, com as aplicações internas sendo acessadas através dele ([00:18:14](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.mlrk72wo2ohd)).
  - **Redução de Camadas e Latência com Backoffice** Reinaldo Bocchi discutiu como a estrutura atual, com múltiplos Kong Ingress, gera um fluxo complexo e com potencial para latência, especialmente para requisições entre front de backoffice e APIs internas. A unificação do backoffice poderia simplificar esse fluxo, reduzindo a latência e melhorando a visibilidade dos logs ([00:19:26](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.pmanomlgn9no)).
  - **Migração para Backoffice e Foco nas Novas Aplicações** Reinaldo Bocchi informou que haverá um time dedicado ao backoffice para migrar aplicações como MBO e AGM para essa nova estrutura ([00:20:47](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.pjqshds6ncmv)). Isso permitiria focar em restringir e fechar as aplicações atualmente expostas, sem a necessidade de resolver o problema individualmente em cada uma delas inicialmente ([00:22:03](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.1dbr5ukqlmg)).
  - **Granularidade de Autorização na Cloudflare com Backoffice Unificado** Reinaldo Bocchi levantou uma preocupação sobre a perda de granularidade de autorização na Cloudflare ao unificar tudo sob uma única aplicação de backoffice. Ele explicou que, ao expor aplicações independentemente na Cloudflare, é possível definir regras de acesso mais específicas, inclusive baseadas na máquina do usuário (com a adoção do Zscaler Trust) ([00:23:28](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.ghsgstmozj1v)). Aurélio ponderou que, se a estrutura de paths for consistente, ainda será possível criar amarrações para garantir um certo nível de controle ([00:24:46](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.18vuxufsrl8i)).
  - **Estratégia para BFFs e APIs Internas com Backoffice** Reinaldo Bocchi esclareceu que a estratégia do backoffice cobriria os BFFs, retirando sua exposição direta à internet e limitando seu uso ao ambiente interno. No entanto, para BFFs de mobile e lead form, que são expostos diretamente, e para casos onde o mesmo BFF é usado tanto internamente quanto externamente, soluções de engenharia específicas serão necessárias ([00:26:15](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.75q9hfd0vsk6)).
  - **Dificuldade de Controlar Permissões no GraphQL** Reinaldo Bocchi e Aurélio discutiram a dificuldade de controlar permissões de forma granular no GraphQL em comparação com APIs REST, onde é possível restringir acessos por prefixos de path. No GraphQL, seria necessário inspecionar o payload e conhecer as queries e mutations específicas, o que é mais complexo e dependente da nomenclatura utilizada por cada desenvolvedor. Aurélio mencionou que a recomendação nos fóruns de frontend é evitar o uso de GraphQL devido à dificuldade em garantir o controle de permissões ([00:27:33](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.7n7kko1zrlxu)).
  - **Desafios na Gestão de Permissões e Observabilidade** Reinaldo Bocchi apontou que a gestão de permissões no code review é difícil e requer microgerenciamento. Ele também mencionou a péssima observabilidade das aplicações atualmente, dificultando a identificação e resolução de problemas de performance ([00:28:59](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.m7kq62txn9fu)).
  - **Restrição de Acesso Interno no Kong para Internal Client e Consultant** Reinaldo Bocchi sugeriu restringir o acesso interno no Kong para apenas os tipos de token internal client e consultant, como uma medida inicial sem necessidade de configuração imediata pelas aplicações ([00:30:06](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.2bg1txkbpsz9)). No entanto, Aurélio levantou o problema de aplicações desenvolvidas externamente que não usam o mecanismo de autenticação interna, como o Backstage ([00:32:00](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.eqfv9e5tovoz)).
  - **Pré-requisitos de Infraestrutura para a Mudança no Kong** Reinaldo Bocchi explicou que o plugin do Kong atualmente é compilado com uma versão do SDK que não é compatível com a versão do Ingress em uso ([00:32:00](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.eqfv9e5tovoz)). Para resolver isso, será necessário atualizar o Kong Gate primeiro e, em seguida, gerar uma nova release do plugin com o SDK mais recente. Também haverá questões de pipeline a serem resolvidas, pois a imagem oficial do Kong no Ingress precisará ser substituída por uma imagem customizada para incluir o plugin ([00:33:23](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.k8iu8jpii6q)).
  - **Estratégia de Adoção e Remoção de Rotas Internas no IPGate** Reinaldo Bocchi enfatizou que a disponibilidade do plugin não garante seu uso, sendo necessário definir uma estratégia de adoção no Creditas ([00:33:23](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.k8iu8jpii6q)). Ele mencionou que não se costuma fazer mudanças globais sem uma release do Creditas, para evitar surpresas para os times. Será necessário alinhar a eventual remoção das rotas internas no IPGate para incentivar a adoção da nova solução no Ingress ([00:34:53](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.6fz0yisdjsnk)).
  - **Trabalho de Migração e Descoberta de Clientes** Reinaldo Bocchi descreveu o trabalho de formiguinha necessário para a migração, incluindo a comunicação com os times para que atualizem as configurações de suas aplicações. A mudança em si (do Kong para o Ingress) não parece complexa, envolvendo principalmente a alteração do host. A maior dificuldade pode ser descobrir os clientes de cada aplicação para saber onde realizar a mudança, mas a instrumentação do IPGate pode auxiliar nesse processo ([00:36:17](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.wnzgmr6efri)).
  - **Consideração de Exigir a Declaração de Aplicações Comunicantes** Aurélio questionou se, aproveitando a introdução de configuração, seria possível exigir que cada aplicação liste quais aplicações podem se comunicar com ela. Reinaldo Bocchi explicou que o plugin já possui essa funcionalidade, mas forçar essa obrigatoriedade seria uma mudança de design significativa e exigiria que as aplicações identificassem seus clientes ([00:37:31](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.2gkg61w1al0b)). A ferramenta Application Dependency Map do Request Analyzer poderia facilitar essa identificação ([00:38:41](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.9wv272n61fdk)).
  - **Repensar Defaults e Evitar um Modelo Próprio de Service Mesh** Reinaldo Bocchi sugeriu repensar os defaults de configuração para evitar que aplicações recebam tráfego de fontes desconhecidas ([00:38:41](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.9wv272n61fdk)). Rafa levantou a preocupação de que a solução proposta poderia se aproximar de um modelo próprio de service mesh, mas sem todas as vantagens. Foi discutido se valeria a pena considerar a migração para um service mesh no futuro, mesmo que a migração atual para o Ingress seja mais simples ([00:39:52](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.cff316yr0szl)). Aurélio ponderou que a migração para um service mesh poderia ser mais complexa, envolvendo refatoração de código nas aplicações ([00:41:23](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.birp8in3h8zl)).
  - **Decisão de Seguir com o Credita JWT no Ingress e Descarte da Abstração de Host** Após discussão, Reinaldo Bocchi propôs descartar a opção de abstração de host no Kong e seguir com a estratégia de implementar o Credita JWT no Ingress. A decisão foi tomada com o entendimento das implicações de infraestrutura e a necessidade de resolver as dependências de versão e adaptação no plugin e design do Creditas ([00:46:26](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.cthouxndjwxr)).
  - **Momento para Tornar Obrigatória a Declaração de Aplicações Comunicantes** Reinaldo Bocchi sugeriu que a obrigatoriedade de declarar quais aplicações podem se comunicar com um serviço seja implementada no mesmo momento da introdução do Credita JWT no Ingress. Isso evitaria um segundo esforço de cobrar essa atualização posteriormente ([00:48:03](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.y8rsomgojmhl)).
  - **Necessidade de End of Life para Rotas Internas no IPGate** Aurélio questionou se seria necessário definir um prazo para o fim do suporte a rotas internas no IPGate após a implementação da nova funcionalidade no Ingress. Reinaldo Bocchi explicou que isso poderia ser gerenciado no nível do Creditas, sem necessariamente alterar o plugin do Kong Gate inicialmente. Foi levantada a questão do período de coexistência e se haverá um comportamento diferente no Kong Gate, dado que ele será descontinuado para rotas internas ([00:49:17](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.9ia8izgfa0mj)).
  - **Design Detalhado para Coexistência e Isolamento de Tipos de Token** Reinaldo Bocchi enfatizou a necessidade de um design mais minucioso para lidar com a coexistência do plugin rodando potencialmente em dois modos (Ingress e Gate) e como isso afetará a interação. Foi destacado que o objetivo é isolar os tipos de token em cada gateway, com o Ingress aceitando apenas internal client (ou consultant) e o Kong Gate não expondo mais o internal point ([00:50:36](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.8dbwlps8bdp)).
  - **Desafios na Migração de Aplicações Legadas e Consumo Clandestino** Reinaldo Bocchi mencionou que muitas aplicações que não estão por trás do backoffice hoje ainda utilizam o Credita JWT no IPGate, como as da área de Sales ([00:51:50](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.uiay3mxwwld2)). Ele também apontou o "consumo clandestino" de serviços internos via posting com token de consultor, o que demandará uma abordagem mais gradual e consideração de processos de negócio ([00:53:04](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.15tny4jnssfw)).
  - **Timeline de Depreciação e Tratamento de Casos de Exceção** Reinaldo Bocchi e Aurélio concordaram com a necessidade de uma timeline de depreciação para o suporte a internal client no IPGate, permitindo que os times façam a migração. Foi discutido como lidar com casos de exceção, como o do Eris, que possui muitos clientes e utiliza um domínio que passa pela Cloudflare, mas com internal clients batendo no Gate ([00:54:53](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.onzqxr19aw8o)). A decisão foi de tratar esses casos como exceções e focar nos 90% das aplicações ([00:56:30](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.dyqbi025x96f)).
  - **Aprofundamento no Como da Implementação e Design Doc** Reinaldo Bocchi e Aurélio concordaram que, tendo selecionado a alternativa, é crucial se aprofundar nos detalhes da implementação e criar um design doc bem detalhado para amarrar todos os pontos ([00:56:30](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.dyqbi025x96f)).
  - **Revisão de Docs e PR Templates no Kong (Posteriormente)** A sugestão de reestruturar a documentação e os templates de Pull Request no Kong, considerando seu uso exclusivo para acessos externos, continua fazendo sentido, mas será abordada mais tarde, após o início da adoção do Credita JWT no Ingress ([00:58:10](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.n3phj19l0hn0)).
  - **Revisão de Defaults do CRTA JWT Mantida para o Hong Ingress** A ideia de revisar os defaults do CRTA JWT, que poderia ser uma breaking change, será implementada inicialmente apenas no Kong Ingress e não no IP Gatory. Isso elimina a necessidade de fazer o backg Japt nesse contexto ([00:58:10](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.n3phj19l0hn0)).
  - **Plugin e Feedback de Erro** Reinaldo Bocchi mencionou que o plugin do Kong permanece inalterado quanto ao acesso direto. Ele também destacou a importância de colocar validações no \`cleditas\` para fornecer um feedback de erro melhor em relação a configurações do plugin do Kong, que atualmente são consideradas ruins. Reinaldo Bocchi sugeriu que o time do Zan poderia fazer uma configuração customizada e, ao perceberem o problema, isso poderia evoluir para um novo \`shadow\` do Wingers ([01:00:05](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.iegxx3stdy0k)).
  - **Policy Enforcement e Validações** Reinaldo Bocchi levantou a possibilidade de discutir ou começar a implementar \`policy enforcement\` com ferramentas como Caiver ou Gatekeeper para validações direcionadas em Kong plugins, o que tornaria os erros tratados pelo \`cleditas\` mais claros. Ele ponderou se esse era o melhor caso, considerando que já possuem outro \`ring\` onde o enforcement pode ser feito. Reinaldo Bocchi também expressou a preocupação sobre a falta de instrumentação para detectar bypasses em configurações do \`cleditas\`, sugerindo que, embora eventos no ambiente pudessem ser uma base, o overhead justificaria a exploração de soluções de \`policy enforcement\` mais consolidadas na comunidade Kubernetes ([01:01:11](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.gqm4y9b8zgd9)). Ele comparou colocar lógica no \`cleditas\` a inserir regra de negócio no frontend, com as limitações de que usuários podem inspecionar o código e mensagens de erro nem sempre são claras ([01:02:40](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.nqx48g5608sn)).
  - **Exposição de Serviços via Cloudflare Zero Trust** Reinaldo Bocchi questionou se a discussão sobre permitir a exposição de serviços via Cloudflare Zero Trust se limitava ao backoffice ou se estenderia para outros usos. Ele vê vantagens para casos administrativos como Backstage e Metabase, embora concorde que para a maioria dos casos, a estratégia de backoffice é suficiente, mesmo que levar tudo para trás dele leve tempo ([01:02:40](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.nqx48g5608sn)). Reinaldo Bocchi sugeriu que um intermediário com ganhos de autorização poderia ser útil, mesmo sem a migração completa do backoffice, e se fosse fácil de usar, valeria a pena tentar forçar tudo por essa via, com exceções sendo consideradas depois. Ele propôs começar um piloto na próxima semana para testar as configurações necessárias, oferecendo sua ajuda e mencionando que abrirá um ticket para o Kevin ([01:04:29](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.wf4tgbc725k0)).
  - **Integração Auth e Credit JWT com Cloudflare Trust e Autenticação no Núcleo** Reinaldo Bocchi comentou sobre a dificuldade em tornar a integração entre Auth e Credit JWT (ou entre Credit JWT e Cloudflare Trust) mais fluida, especialmente se impactar apenas o backoffice, preferindo manter duas autenticações por enquanto. Ele mencionou a ideia de serviços no núcleo utilizarem o IDC do Kubernetes para autenticação, creditando a ideia como antiga, mas complementar ao ecossistema, embora não necessariamente essencial para a discussão atual ([01:06:04](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.phspd9jwmun4)). Reinaldo Bocchi explicou que a ideia seria abolir a credencial de \`internal client\` para serviços no núcleo, utilizando o IDC do Cub como provider, o que exigiria uma implementação na LIB das aplicações. Houve uma discussão sobre a analogia com a autenticação de \`service account\` da AWS e as recentes mudanças na AWS para remover a dependência do OEDC do próprio EKS, favorecendo o uso de \`Web Identity\` e autorizadores dentro do Kubernetes ([01:07:34](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.e9b28zsw1h5n)). Reinaldo Bocchi admitiu que estava buscando uma justificativa para priorizar o backlog de manutenção da plataforma. A conversa se aprofundou em detalhes técnicos da AWS sobre roles de nodes e pods e a autenticação via \`service account\` e \`Web Identity\`, incluindo as mudanças recentes no EKS para simplificar o processo ([01:09:20](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.bv89td61oyit)). Foi mencionado um problema com o Gaia contabilizando vulnerabilidades de repositórios arquivados, e a dinâmica de atualização dessas informações foi discutida ([01:10:58](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.gj56f8yxyyg)). Reinaldo Bocchi e outro participante discutiram as implicações dessas mudanças para a autenticação de aplicações rodando em múltiplos clusters e a remoção da necessidade de scripts customizados para migrar service accounts. A discussão abordou a necessidade do CLI conhecer o EKS e o impacto no fluxo de DLC ([01:13:56](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.x794zlorlmjl)). Reinaldo Bocchi ponderou sobre a dificuldade de encontrar suporte para essas novas funcionalidades no Terraform antigo utilizado. Ele concluiu que ir por esse caminho exigiria associar nomes a serviços e \`internal clients\` no authentication, o que ele considerou complicado, sugerindo copiar a estratégia anterior de ensinar o authentication a consumir o token, mas vendo isso como uma questão de camada ([01:15:04](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.uo9pfmal743m)). Reinaldo Bocchi afirmou que essa discussão complementa a estratégia de facilitar a autenticação de aplicações internas no authentication sem gestão de credenciais. Ele mencionou que a ideia surgiu ao analisar como o Consul se identifica com os pods ([01:16:35](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.1t1vct6i7ibi)).
  - **Plano de Ação e Conclusão** Ficou definido um plano de ação para marcar uma reunião para discutir o design da adoção do suporte ao Crist no privado. Reinaldo Bocchi considerou a reunião produtiva ([01:16:35](https://docs.google.com/document/d/1bUzxSZHtgbx3dSe7hP3L31elgUUYCRCKLqCcJlrgKl8/edit?ouid=108913238464406425154#heading=h.1t1vct6i7ibi)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=y4BUOzn3dcjDA4uJjeADDxIVOAIIigIgABgDCA)

# ð Transcrição  

 3 de jun. de 2025

## Papo sobre Kong Authz - Transcrição

### 00:00:00

   
**Reinaldo Bocchi:** Bom, basicamente o motivo do fórum aqui é porque a gente tem alguns eh acho que inicialmente começou com mais acho que era o Bruno, talvez Bruno, o Rélio, o Rafa, o Diogo. Não sei se o Zão já tava nesse papo de começo, acho que não, porque ele tava de férias, acho que foi mais ou menos esse esse período. E teve, enfim, a base, cara, a gente tem algumas, não vou dizer limitações, mas algumas limitações, né, sobre como a nossa infraestrutura funciona sem principalmente na granularização de acessos. Então isso é essa é essa é uma das dores, tipo assim, você cria uma umas não sei se a gente tá não sei se é isso mesmo, sou tô falando da dor que para mim é mais mais grave assim, mas eh você tem um cria um uma um client assim, uma chave de uma credencial para um serviço da acreditas que vai fazer, sei lá, benefício onde não trabalha mais e esse caro tem acesso a qualquer outra coisa dentro da da melhor diz. Não sei se eh então basicamente não tem RBAC. Sim, eu acho que e aí tem somado a isso, tá tendo aí, olha, se quiser falar melhor que é uma questão relacionada ao graphic que tá pelo menos na naquela naquele canal lá.  
   
 

### 00:01:38

   
**Reinaldo Bocchi:** Eh, tinha tinha você comentou alguma coisa sobre isso? É, eu acho que assim o o Graf acho que ele eh a gente sinalizou para um problema, né, que a gente tava expondo muita muita coisa para fora, né? Eh, só que aí durante a conversa, né, durante o mapeamento, a gente a gente deixou o grafel de lado, tá? Deixou o gráfico de lado e e olhamos para um problema que tava muito mais básico antes de chegar no grafel. O grafikel tem uns problemas, né? Eh, mas a gente tava olhando polinome básico que era o Cong, né? com um monte de exposição de aplicações paraa internet, eh, com tokens, né, com tokens que são com que a gente que é arterístico da vida, porque eu aceito de qualquer tipo de toque. A gente tem o token de cliente, a gente tem o token de integração de eh afiliados externos, tem o token de consultor e um token interno client para comunicação entre serviços. E aí, eh, tem várias aplicações que aceit qualquer tipo de token, né? Então, por exemplo, eu posso pegar um token de um cliente que acabou de se lograr no BFM e bater numa IPA interna da Creditas e consultar o que eu quiser, sabe?  
   
 

### 00:02:51

   
**Reinaldo Bocchi:** Consultar dados sensíveis, eu posso consultar o o que tiver disponível, né? Então a gente começou a olhar assim, a gente tem um problema muito mais básico, assim, o grafical é um problema, mas a gente não conseguiu nem resolver o ponto inicial que é como que a gente gerencia a os controles de permissão eh no Conk. né? Como é que a gente não tem eh um guideline, a gente não tem um code review mais criterioso, gente, por que que você tá expondo essa aplicação de internet? Por que que você por que que ela essa aplicação precisa de todos os token? Então a gente esbaram problemas básicos, né, que a gente não tem no dia a dia. E acho que só complementando, tipo, graphic é um problema, porque você consegue usar uma aplicação que foi exposta pra internet para por uma motivação X. eh, e fazer com que ela e e de certa forma não fazer com que ela te impersone impersone, mas usar ela para poder consultar outros end points que também estão sendo expostos no formato graphicl e aí de repente uma é um end point que não deveria est expondo dados pii e para quem tá acessando ele eh acaba sendo usado para essa funcionalidade. Eh, acho que trazendo luz pro que o Aurélio comentou, eu peguei um serviço aleatório aqui no como, eh, sei lá, esse serviço aqui que tá exposto, ele tá ali em plugins habilitando o plugin do Credita JWT.  
   
 

### 00:04:17

   
**Reinaldo Bocchi:** O que que isso significa? Que ele tá usando autenticação interna da Creditas. Da hora. Eh, mas tipo, que tipo de cliente, que tipo de eh de persona pode eh tipo é aceita por esse end point, o Aurélio comitou de três, o internal client, o consultant e o user account. Eh, aqui eu tô aceitando os três porque eh eu não tô restringindo eh qual deles e eventualmente eu tenho alguma rota dentro do meu serviço que é sensível, tipo, sei lá, o barra de mim do atwork deveria ser restrito para um tipo para um público específico. É, pô, se sim, aqui não tá restrito. Como virtualmente a gente tem diversos serviços que eh replicam esse mesmo modelo de tipo, pô, tô ativando lá o plugin crito JWT, eu acho que eu tô eh protegido. Isso demonstra de certa forma que os usuários confiam muito na gente, eh, como, enfim, né, plataformas no geral e tal. eh eh virtualmente todo o serviço que tá exposto paraa internet dessa forma eh aceita a autenticação que foi gerada eh no contexto de sei lá de um fluxo específico como form. Eh, tem só um adendo, né, que é é em víde de regra é assim, mas dentro do authentication tem algumas coisas que a gente consegue fazer, já tem uma uma granularidade de de acesso.  
   
 

### 00:05:44

   
**Reinaldo Bocchi:** Então, por exemplo, o end point novo que a gente tava trabalhando lá, não é qualquer usuário, embora o cara tenha token de, por exemplo, internal plant, ele não consegue, se não for, uso o username lá com a coisa que a gente fez agora. Então tem isso, mas eh a nível geral, a nível é exatamente isso que fala, não tá, mas tem algumas coisas que estão sim protegidas ali, entendeu? Essa daqui, por exemplo, tá? Tipo, eh, como eu aleatoriamente fui pegando e encontrei uma que tá usando plugin do Crdita JWT, eh, mas ele só tá aceitando o internal client, por exemplo. Eh, então, usuários do tipo consultant ou do tipo eh, user account, user account, daqui até o final da da metinha, eu vou gravar o affiliate e user account, mas esses outros três tipos aqui, por exemplo, não estão sendo aceitos. já tá menos ruim do que um percentual relevante dos e em casos em que aceita só o affiliate e ainda tem um filtro para verificar o username da do internal clic. Então o internal clide com username x PTO é quem acessa outro não acessa. É o o que o que acontece isso nas aplicações mais novas, tá?  
   
 

### 00:07:01

   
**Reinaldo Bocchi:** Eh, e aí tudo depende de como que a pessoa usa de template para criar outra aplicação, tá? que é isso que acontece. Então, a pessoa vai lá quer uma eh quer expor uma aplicação, ela copia um arquivo de algum local, se esse arquivo tiver ali, por exemplo, descrito os padrões e beleza, aí ela vai até seguir alguma alguma algum padrãozinho para restringir. Agora, se a aplicação só tiver o crédito JWP, ela refleta, né? E aí, por quê, né? Porque nem sempre a gente teve essas configurações no plugin. Eu eh era somente o o plugin, né? Ele aceitava qualquer token e e aí muitas aplicações foram criadas um longo tempo, depois a gente criou esse padrão, né? E ficou um legado. Uhum. Aí esse legado foi replicando de acordo com quem vai replicando configurações ali, né? E e aí tá, a gente vai deixando passar do jeito que a pessoa copiou. Se não tiver erro no arquivo, a gente a gente aprova o PR, digamos assim. Esse PR aqui é de cinco dias atrás, então a gente expôs um novo serviço e esse novo serviço foi exposto em produção desse jeito aqui, né?  
   
 

### 00:08:08

   
**Reinaldo Bocchi:** Então é exatamente que a Orel tá falando, assim, depende muito do gosto do cliente de qual template ele tá usando como base. É, aí tem outro detalhe também, tá? Aí tem a daicação, né? Quando vai e tem os hosts, tá? Host também as pessoas não sabem qual que é a diferença em cada um deles, né? e simplesmente repete. Só que beleza, muitas aplicações não precisam estar expost. Poderia estar sendo usado só o IPI. Prodi, porque é só para comunicação interna, mas não, a gente acaba listando tudo ali. Por quê? Porque copia do lugar, repete e beleza. O que tá funcionando, segue a segue aí, é, multiplicando. É um ponto. É, acho que só colocando em plx assim, o IPI.O ele não é exposto pra internet. Então, pô, quem usa IPI. creditas. Quem precisa usar o plugin de autenticação para falar com aplicações internas ou para ser consumido internamente. Eh, o o cong.creditas. E o IPI.creditas.  
   
 

### 00:09:08

   
**Reinaldo Bocchi:** São expostas paraa internet. Então, e para esses caras é, eu preciso expor para fora da creditas. Eu uso esses dois domínios. Na prática, como ninguém decora a diferença, todo mundo tem barra bonito. Me esconda aqui atrás. Boa. E gente, bom dia. Você vê que ela foi, cara, que sorte, porque eu passei meia hora atrás, tava desci no Brookly, né? Mas meu, meu problema não foi na live, foi na verde. Ah, porque eu pego a verde, depois a é que se mola. É verdade. Você mola de p\*\*\* aí. É, é quase hoje teria sido mais rápido eu ir a pé até ch. Eh, aproveitar um um gancho que tu falou assim e vocês mencionarem, ah, às vezes o cara usa os três ali, isso tá descrito em algum lugar ou tu acha que ou tá ou tá descrito e a galera mesmo só copia mesmo porque não leu lá, cara. Possivelmente até esteja descrito. Eu confesso que eu não lembro de estar, mas honestamente, tipo, mesmo que esteja, entendo, entendo.  
   
 

### 00:10:27

   
**Reinaldo Bocchi:** É que eu tô pensando em outra coisa, mas só para entender, é porque eu realmente também não saberia. Ou bater o olho ali, tipo, ah, isso não vai para dentro, vai para fora, vai para onde, né? Onde que eu acho isso? Poderia ser aqui no pé, inclusive para garantir que exponga um novo serviço, a galera vai ver. É que eu já tô pensando uma justificativa. É, não uma justificativa, mas um reminder, tipo, pô, você precisa marcar esse porque o P request analyzer faz com que você tenha que marcar todos os cheques de PR para garantir que você viu alguma coisa. é para garantir que aquele PR pode passar pra frente. Eh, e um dos cheques de PR pode poderia ser eh, pô, você sabia que o domínio tal é para expor internamente, o domínio Y é para expor externamente. Esteja ciente de que se a sua aplicação é só interna, você não deveria usar e tal. Mas enfim, eh, acho que a gente queria conversar sobre como resolver isso mais a fundo, mas talvez de curto prazo seja umer interessante. Tô ligando com as conversas de ontem, tava pensando antes, enfim, em outra coisa já mais na frente.  
   
 

### 00:11:40

   
**Reinaldo Bocchi:** O o ponto é o apo é é que tá a tava explicando, por exemplo, que as pessoas copiam template, né? E aí não só o plugin da autorização, né, que vem com os padrões, beleza, a pessoa repete o problema, né? Aí eu trouxe o exemplo, beleza? Ó, também não temos hosts aqui, as pessoas copiam os host do mesmo jeito que tá em outro arquivo, replicam. Eh, mas ela não sabe a diferença, por exemplo, do que que é que um deles é público, outro deles é privado, quando deveria usar cada um, né? Pessoa só copia e repete no arquivo, né? exemplo que eh que a gente não tem eh pessoas não tem conhecimento, não tem documentação, a gente não tá trabalhando esse ponto com ela. Sim. É, vira um cargo coach, na verdade, né? Tipo, eu sei que esse esse serviço funciona, eu quero que o meu funcione, então eu copio dele e pronto. Eh, não da variável, funcionou, stage, pode bateu lá, deu, deu OK, certo. É isso. Quando não vai no mesmo PR, stage em produção, que é algo que sempre me buga, né?  
   
 

### 00:12:43

   
**Reinaldo Bocchi:** Tipo, cara, você não tá nem testando, você nem testou ainda como você tá jogando pra produção direto. Mas é a mesma coisa do Clevita Zenit Stage Pro de na inicialização de uma nova app. Tipo, pô, tô começando uma app, nem vi se o nome do repositório é o que eu gostaria, mas eu já inicializei nos três ambientes, nos dois ambientes e é lá jogando dinheiro fora, porque a gente tem dinheiro infinito, então vcar recurso em produção, não tem problema. Eh, enfim, eh, range de outras coisas. Eh, desse desse específico dos hosts, a gente tem uma possibilidade que é aqueles arquivos que a gente tem lá no repositório do Cong, eles já são pré-processados, porque assim, o a forma que a gente usa de configuração do Cong, ela é o que eles chamam de declarative, né? Declarative configuration, que é em oposição ao a usar um banco de dados pro Conk, né? A gente coloca tudo em configuração declarativa e o formato que o Kong recebe isso é um único arquiviano para todos os serviços. É assim, eu lembro que ele junta tudo ali e manda fazer um merge. É.  
   
 

### 00:13:51

   
**Reinaldo Bocchi:** Eita tá. O merge é nosso, né? O scripzinho maroto ali, show de bola que na época parecia overengine engineering, porque a gente tinha tipo uns seis serviços. Ah, pô, como separar isso aqui? Acho que separa uma boa ideia. E aí hoje em dia a gente tem uns 500 ali, então acho que um único arquivo com 500 serviços ia ser meio enviado. Eh, mas enfim, comentando para dizer que a gente já prprocessa aqueles arquivos. Então, por exemplo, tem tem espaço paraa gente criar uma pequena abitação ali, talvez do tipo de ao invés de você listar quais são os hosts, você falar: "Ah, sei lá, é publicamente exposto, true", sabe? alguma coisa assim seria bem simples de fazer na verdade daria parair o host pelo pela pessoa de acordo com isso. Exato. Variáveis mais alto nível e aí coloca um custom lá porque sempre vai ter exceção. Alguns casos que você tem que configurar o host mesmo. Mas esses casos padrão dá para subir o nível de abstração um pouquinho. Casos de exceção seriam como foi, por exemplo, a vinda da Casas ou da SCD banquinho para dentro do Cong, eh eles usam hosts que são diferentes da plataforma e em alguns casos nem vem pela cloud, inclusive.  
   
 

### 00:15:11

   
**Reinaldo Bocchi:** É, o caso do do Alf é assim também, o Authentication também é um host antigo que não é uma peditas. Um host custom tem várias. Adicionando essa nota lá na anotações brainstorm em melhorias de autenticação, autorização. É isso, é bem uma assim, é um loring fruit, nãoé? É loring fruit não é assim é um ganho de exposição dos serviços, mas é um assim, um by test fácil. Eh, é só porque tá mais exposto do que necessário, mas a gente não pode considerar isso uma um grande ganho. O serviço não tá deixando de ser exposto no Cong, a gente só tá criando uma barreirinha adicional ali. Mas eh, beleza, mas a gente não tem um ganho claro aí, né? Mas e se a gente quiser, se a gente tirar o cong da jogada e o cong geral? A gente não tinha ideia lá botar o cong do componente para fazer a comunicação interna. Sim, sim, sim. E aí, aí sim, porque aí qualquer PR que abre no cong ali, né? Ah, exposição internet, né? Sim. É, você consegue cobrar mais do por que você tá perfeito.  
   
 

### 00:16:28

   
**Reinaldo Bocchi:** Abrir aqui per aqui. Perfeito. É, eu acho que esse é o caminho e e na verdade eu acho que tem duas coisas que eu tinha colocado lá no no Canas lá que acho que se complementam nisso do tipo um é a gente permitir que o plugin seja usado no inverse que aí ataca esse ponto que você tá falando mais diretamente de cara a gente não deveria ter serviços que não são expostos publicamente no integatum e aí a gente permitindo que o plugin possa ser usado no Ins. A gente permite que as aplicações façam essa migração e passa, processo de autenticação ele passa a poder ser feito internamente também e aí tira essa necessidade. Vai ter um processo longo de migração também, porque tem um monte de serviço lá e vai ter que fazer migração e tal dos clients desses serviços. Enfim, mas pelo menos a gente abre essa porta. Eh, e um segundo que também fala sobre isso e aí para mim um pouco mais f sobre como resolver ainda, eh, serviços que a gente só usa na acreditas, são coisas que são backoffices e APIs usados por esses backoffices. A gente também não deveria precisar expor no nosso IPAT, a gente deveria conseguir ter eh formas. E aí pensando em juntar com uma outra iniciativa, que é a iniciativa da gente usar o Zot Trust da Cláudica, se a gente juntar essas pontas e cara a gente tiver um jeito fácil de você expor um serviço para os virores da Cloudf de um jeito que você consegue deixar a autenticação simples, como é hoje.  
   
 

### 00:18:14

   
**Reinaldo Bocchi:** Uhum. Aí a gente tira esses casos completamente do IPGate IPGate fica sendo só serviço para cliente. Aí fica top. Entendi. É o do o do ponto do do backs n ali, né? A gente teoricamente, né? Eh, com a solução de backops noificado lá, né? A gente só precisa expor o backs, tá? Porque internamente ele é uma aplicação interna nossa, né? Que aí então eles eh todas as chamadas de BFF ou IPI que ele tá fazendo para expod, né? passa tudo eh pela aplicação interna, ou seja, não precisa expor nenhuma das aplicações que tá alimentando o backoffice, né? Tudo passa pelo pelo pelo backofice ali, porque a gente acaba lidando como autenticação via, né, via PEF ali, né? Sim, sim. Né via Japt, né? Japt tá internamente na na aplicação, né? Uhum. Sim. É uma Então assim, aí a gente consegue fechar completamente inclusive solução de backs, né? Sim. É, de certa forma, o Black Ops acaba sendo um segundo próx reverso, né, nesse nesse um pouco mais de regra de negócio, mas ele no final ele é o eu brinco que é o Kong do F. Sim, sim.  
   
 

### 00:19:26

   
**Reinaldo Bocchi:** É, no dia isso, mas eh acho que até uma evolução possível, cara, a gente pensar em talvez tirar uma das um desses hops que a gente tem, né? Porque falando do do backoffice, porque pensa que eu tô usando um front que é backoffice, aí eu quero bater numa API que tá por trás do BFF. Minha request faria o seguinte desenho. Minha request sai do meu browser, passa pela cloudf, chega no congate, passa no con Ingress, bate no no BFF, BFF passa pelo Kong Gator, passa pelo Kong Ingress de novo e chega na aplicação. É, é um rolê, é um rolê que daria pr diminuir aí por latência, por visibilidade de logos, é, é o é o que acontece hoje, porque como eu preciso hoje do JW para bater no nos BFF, né? E esses BFF que apesar de estão no no internos, né, que eu não precisaria estar expondo, né, eu tenho que expor, né, para usar o plugin para chegar a autenticação correta nas aplicações. Sim, sim. Cara, é uma pena que o nosso tráfego cross hoje em dia é tão barato, porque é comparativamente, porque o que a gente deve pagar de cross a Z por conta dessa quantidade deum, você não precisa nem falar de cross Z, a gente paga e para comunicação interna.  
   
 

### 00:20:47

   
**Reinaldo Bocchi:** É que o o volume de de de tráfego é pequeno porque é só, né, cara? Mas e aí não aparece na conta, mas cara, pra gente falar de um serviço interno para outro, a gente sai com internet volta, por mais que seja na WS, mas a gente sai pelo IP público e passa pelo ARB do CO de novo. Isso aí é é que a gente não tem que lidar com o e-commerce indica e Black Friday, né? Senão a gente ia ver esse essas camadas toda aí entrar em conflito de caos, né? Não, até a próxima corrida em outra coisa. Cara, ganhou uma ideia de MNA aí e mudou tudo assim. Acredita Star V2. Mas e esse ponto do Becosta eh eu acho que é viável, tá? A gente fazia o fazia essa mudança aí do da aplicação backofice e depois internamente a gente muda com a solução do plugin para bater direto no nas aplicações, né? Eh, porque a gente vai ter um time dedicado a isso, tá? Então, eh, a gente tem uma frente dedicada a backofice que a gente tá abrindo vaga, né? Que aí sim a gente vai começar a pegar, por exemplo, MBO, AGM, vai jogar tudo dentro do backf, do jeito que tá hoje, né?  
   
 

### 00:22:03

   
**Reinaldo Bocchi:** Ou seja, então eu não preciso resolver o problema dessas aplicações. Aí eu vou pegar essas aplicações, jogar para baixo com backofice, que teoricamente tá dentro do dessa nova estrutura, tá? Então, a gente vai limitando elas e fechar todas essas aplicações que tão eh expostas expostas aí, né? Nesse caso do POFS, eh ter uma experiência mais fluída entre o Alf e o Clad Zero TR é um requisito ou tipo, tudo bem se a gente mantiver duas autenticações, por exemplo, para uma sessão de beofs, que é o que acontece hoje, né? Aham. Então é hoje, hoje assim hoje eu não vejo um problema hoje eu ter eu tenho as duas ali, tá? Primeiro eu passo pela autenticação do CF, né? Eh, e depois eu faço autentificação no Office, tá? Eh, a gente pode manter isso tranquilamente aí, tá? Não tá sendo problema para ninguém relator: "Ah, eu tenho que autentificar duas vezes, tá? Eh, se a gente puder resolver isso no no futuro, melhor, mas não é um problema hoje, tá? É, o acho que o um downside que eu vejo dessa dessa estrutura do backofice, eh, que não quer dizer que que por conta disso tem que mudar, eh, é que a gente perde um pouco a granularidade que a gente tem eh de autorização na cloud, quanto bem, porque tudo se torna uma aplicação backofice, certo?  
   
 

### 00:23:28

   
**Reinaldo Bocchi:** Se eu tivesse, por exemplo, exposto de forma independente, MDO, OGM, por aí vai, na cloud Fira, eu consigo colocar regras diferentes sobre quem consegue acessar isso e requisitos inclusive sobre a máquina da pessoa para conseguir acessar esses esses casos. Então, agora que a gente fez a contratação do do Z Trust e a galera vai começar a usar o ARP na máquina, eu consigo falar, por exemplo, que para você acessar determinada aplicação, você tem que estar com antivíos autorizado. Eh, a gente perde essa granularidade colocando os dotários de backoffice, porque aí fica sendo só uma aplicação só. Sim, mas a gente a gente não consegue fazer mapeamento por perto se ele quisesse, se a gente quisesse restrugir. Eu não sei porque tá tudo via pea. Então assim, tô, por exemplo, barra benefício, cara, eu tô eu tô bloqueando tanto frontend quanto quanto todas as IP que bate no relacionado benefício, tá? Né? Então, eh tá tudo eh organizado nesse, nesse nível, apesar, beleza, a gente tem um, eh, se chama de permissão permissão lá que é usando grupos do do chatt que é gerenciada pelo time de aí depois. Sim, mas assim, dá para estender para para perto, né?  
   
 

### 00:24:46

   
**Reinaldo Bocchi:** Uhum. É, eu acho que se a se a estrutura de PF estiver consistente, dá, é, a gente pode amarrar, pode criar mais amarração ali para garantir que ela não fuja do padrão, por exemplo. Uhum. né? Acho que dá para evoluir isso aí, mas cara, acho que é o principal é um site que eu veria assim também acho que mesmo que se a gente não conseguir resolver isso, ainda me parece contajoso essa estratégia. Eh, acho que talvez entrando um pouco mais no como, eh, aqui a gente tá considerando que a terminação do cloud flywp seria no ingress. Eu acho que no caso do back, se a gente for para essa estratégia de focar no backoffice, a gente tem até mais opções, porque a gente, sei lá, a gente pode concentrar uma implementação e de integração com o cloud flare dentro do backoffice, por exemplo. Se for um lugar só é mais fácil, né? Porque é programático, ou seja, é uma aplicação, né? Não é não é um proxim para baseado em configuração disso. É, acho acho que isso só limita o escopo geral, né? Porque daí a gente ainda tem eh a gente ainda tem os BFFs, inclusive alguns grafical que a gente expõe no PGAT atualmente e a gente tem as APIs que só são roteadas internamente que estão lá no PG.  
   
 

### 00:26:15

   
**Reinaldo Bocchi:** Essa estratégia do backofice você não cobriria? É, no caso do BFF sim, porque a gente vai pegar essas aplicações, eu tiro ela de exposi sobre internet, tá? e elas passam a a a ser o o uso interno, tá, dentro da nossa infraestrutura, tá? Por mais que o grafel tá lá expondo, eu posso fazer várias quest para considerar dados com qualquer token interno client, né? E eu tô limitando a uso interno, eu limitei o acesso a token de de cliente, tá? Ou a exposição direta na internet, né? Eh, a gente só vai ter que resolver isso nas nos BFFs, por exemplo, de mobile, né, lead form, que são exportes diretamente, não tem como nesse caso, né? E aí a gente tem alguns outros casos que é o mesmo BFF sendo usado no lead form ao mesmo tempo. Sim, sabe? Aí, ou seja, com um toque de cliente eu posso consultar todas as tarefas de um consultor interno. Acredite? Então assim, tem alguns casos pontuais, a gente vai precisar resolver aí não tem, aí vai ter que envolver engenharia porque tem que ter que resolver o problema e não não libert mesmo, talvez duplicar, segregar, não dá para usar o mesmo, né?  
   
 

### 00:27:33

   
**Reinaldo Bocchi:** Mesma coisa. É. E e a dificuldade de graf é que é mais difícil a gente fazer isso fora da aplicação, porque uma payest você consegue pelo menos determinar prefixos, né? 24 barra aprovação de crédito não é para ser acessível pro cliente. Então a gente consegue fazer isso no nível do plugin. Por exemplo, graph não. Eu teria que inspecionar o payload para conhecer as queres específicas para saber quais que eu deveria autorizar ou não. Não. E aí vem a nomenclatura, porque cada um pode usar uma quiser. Então não possível garantir, ah, um chama de pressa, outro chama de people. Uhum. Eu teria que criar um pluginho de autorização para grafic e que conheça os formatos e que seja configurado com as mutations específicas. É bem mais complicado do que proest. É, eu eu acho bem complicado mesmo, eh, tanto que eu eh nos fórum de frontend a gente tinha colocado inclusive em algumas definições que, cara, a gente não deveria usar graf eh em último caso, na assim, deveria usar graf em último caso, assim, a recomendação é não usar grafical, porque a gente não consegue ter garantia da de controle de granular de permissão ali eh no graf, por se eu tô expondo uma query pro front, eu posso fazer a mesma query e do jeito que eu quiser para qualquer coisa, né?  
   
 

### 00:28:59

   
**Reinaldo Bocchi:** E aí quem que vai inspecionar no PRK se a gente tá gerenciando corretamente as permissões. É possível. É, mas é, é possível, mas eu ten que eu tenho que gerenciar isso no code review. Aí eu tenho que trabalhar a cultura, ter que criar algum mecanismo na aplicação, no time. É muito difícil controlar. Eu tenho que fazer microgerenciamento de tudo que entra na de comit e aí não funciona muito bem. Tem o resto tem o mesmo problema, né? Mas se a pessoa bate no P o rest e ele retorna só nome CPF, é só nome CPF. Eu não, eu não estendo ali a eh ali, ah, agora me traz o endereço e e o e o telefone da pessoa também, né? Não consigo estender, né? Quantidado, tô expondo um dato mais limitado, né? maior observabilidade das aplicações que honestamente todas que eu lidei até hoje tem péssima observabilidade. Eh, tipo, de cara, você tentar entender porque que tá lento, você não consegue. Eh, a aplicação tem que ser mega instrumentada manualmente para você conseguir ter um APM minimamente decente. 200 B request.  
   
 

### 00:30:06

   
**Reinaldo Bocchi:** É isso. Log, então, log não existe. Boa. Eh, a gente falou um monte, mas temos um plano, então acho que ou pelo menos temos uma estratégia do backf, mas eh queria voltar no ponto do lá com lá porque a gente pode colocar, a gente consegue habilitar isso. Não tem, olha só, porque tecnicamente a gente não precisa nem configuração para as pessoas na minha opinião, tá? Eh, porque assim, eu coloco um pouquinho lá, restringo ele com interno clátic porque assim ou ele dá o máximo talvez de consultor, né? Eh, e só porque eu não tenho que ti ali eh, cliente e filiado para pro aplicção interna, tá? Entendi seu ponto. Então assim, eu não eu não preciso eh eu talvez eu conseguiria usar o plugin hoje sem necessariamente eh entregar uma configuração para as pessoas inicialmente. Inicialmente, né? Pode deixar mais paraa frente, só básico pro jeito que tá hoje. É que aí a gente delega o confia em todo mundo que tá paraa internet hoje, não confia em todo mundo que tá dentro do cluster. Isso é, na verdade não, porque o que eu tô sugerindo é as a gente é que eu tenho algumas três aí que você falou, mas seria a gente falar que todas as aplicações internamente eh, aliás, que recebem request direto no seu domínio interno, elas deveriam estar autenticadas ou pro internal client ou pro consultant.  
   
 

### 00:32:00

   
**Reinaldo Bocchi:** seria mais restritivo do que eu acho. É isso que você tá dizendo isso. Putz, aí a gente tem um problema. É, eu acho que a gente tem alguns problemas. Por quê? Porque tem aplicação para caramba que tá rodando que é desenvolvida externamente, por exemplo, e que não usa eh o nosso mecanismo de autenticação carne. Conseguiria fazer request cross serviço. Backstage é um caso desses, por exemplo. É, não tem vários, sei lá, o brain temas, é, tem várias aplicações que são tem uso administrativo interno, né? Uhum. Não, seramente é que eu tô partindo para que todas as aplicações que estão no ali estão no estão no congel mas assim, eu acho que o princípio pode valer, a gente pode até arriscar se daria para pensar no modelo de op. Eh, mas assim, dando um passo passo anterior, tá? falando de design primeiro, é, mas antes de falar de design, eh, na infra a gente tem alguns pré-requisitos para resolver isso. Eh, o nosso plugin do com hoje ele é compilado com uma versão do SBK, do com, que não funciona com a versão do Ingress que a gente usa no cluster.  
   
 

### 00:33:23

   
**Reinaldo Bocchi:** porque o ingles tá mais novo. Eh, a gente é sempre essa luta. Eh, mas isso não é um, assim, não é uma um rewrite para mudar isso. Na verdade, o a maior mudança que a gente tem que fazer é atualizar o congate primeiro, eh, para aí a gente poder gerar uma release do do plugin que usa o STK novo. E aí, a nível de código, a mudança é muito pequena, eh, a gente gera uma release nova, atualiza com GP gator e aí usando um plugin novo. E aí a partir daí a gente consegue instalar esse plugin no convers. Também tem uma questão de pipeline que a gente tem que ver, porque a gente usa a imagem oficial do Kong no Immer. a gente teria que passar usar uma imagem própria pra gente poder colocar o plugin junto. Enfim, tem alguns detalhes aí de pra gente conversar, mas não acho que tenha nada muito gigante. Aí a gente entra na questão do design, que é beleza, o plugin tá lá, plugin está lá, não significa p\*\*\*\* nenhuma se ninguém usar. Aí a gente tem que ver a nível do cliditas se a gente vai querer habilitar algo por default que nem o tav sugerindo. Se a gente solta uma release nova em que isso é uma feature optin que a galera começa a usar.  
   
 

### 00:34:53

   
**Reinaldo Bocchi:** Eh, a princípio a gente não faz coisas globais eh sem uma release do creditos. Então as aplicações elas não têm configuração mudada sem que você tenha feito um update, tu creditas e um deploy. Isso eh a premissa é essa até pra galera não ser muito pega de surpresa. Eh, cara, acho que tem tem mais um prato para ser equilibrado nessa equação que você comentou, que é, pô, não adianta ter uma nova release do Creditas com suporte ao do Vind Kong, se eu continuo suportando aplicações sendo expostas internamente no IPAI Gameplay. Então, uma parada que a gente vai ter que alinhar é eventualmente a remoção das rotas internas que estão lá. Eh, ou algo nesse sentido para causar um para gerar um efeito de adoção na engenharia, porque senão vai ser mais uma feature do que, pô, muito legal, muito bom, mas eu vou continuar fazendo faço aqui. Mas mas isso aí aí uma vez que a gente, beleza, que tá habilitado, já tem uma versão release funcionando, né, cara? Aí a gente eh eh mensava e atrás de mensagem em cima do CADEC, em cimo de liderança, pra gente fazer imigração, fazer imigração, fazer fazer relatório de pra galera mudar mudar as configurações das aplicações que precisa.  
   
 

### 00:36:17

   
**Reinaldo Bocchi:** Aí, aí é um trabalho de Aí é um trabalho de eh formiguinho com a gestão mesmo, tá? E não é uma configuração, na minha opinião, não parece uma algo tão dolorido fazer a mudança do Cong para pro pro inglise, tá? Se eu já tenho a configuração, a pessoa vai configurar alguma coisa no Credita lá, né, no na no Yemen, né, e na aplicação que tá consumindo, cara, é o host, só vai mudar o host, não vai mudar mais nada. É, eu acho que a parte chata pode ser descobrir os clientes da aplicação para saber onde mudar para poder trocar. Mas acho que um pouco de instrumentação do IPG que pode ajudar nisso, tipo a gente listar pra pessoa, olha, são todas essas aplicações que estão se autenticando para bater nessa PI. Aí a gente consegue consegue extrair isso do log do Cong. Essa informação tá lá. A gente fez como como sistematizar isso. Eh, aqui eh mas quer falar pedindo c\*\*\*\*\*\*. Tinha algo muito interessante. Eu eu tenho eu tenho outra coisa assim, talvez eu desvio um pouco do foco aqui, né? Mas é eh PC e esse, né?  
   
 

### 00:37:31

   
**Reinaldo Bocchi:** Se já que já, né? O famoso Jaqui, né? Já que a gente tá colocando configuração, a gente não conseguiria colocar já que a aplicação doveria listar quais são as aplicações que pode se comunicar com ela. Será que a gente já não deveria já ter a a ter isso ali já configurado? É, fale service sem usar service, é? Ou que eu seja assim, mas pelo menos eu tô eu tô eu tô na minha aplicação, né? Eu digo na minha configuração de cara, quem que me comunica comigo? Se eu preciso me comunicar ali, alguém precisa ir ali e me habilitar. Isso. Vai lá pro fluin já tem isso não. O plugin tem isso. Mas como é que a gente força que não? Tudo bem. É uma mudança de design que a gente pode fazer e des falar que isso passa a ser obrigatório, mas é que todo mundo consegue falar. Eh, cara, dá pra gente conversar. Eh, seria uma breaking significativa. É porque a pessoa já vai ter que adaptar isso aí e vai ter que identificar os clientes que estão se comunicando com a aplicação, né? E assim, cara, nada impede de a gente ir ali e listar o já beleza, eu identifiquei um client que vai ter que mudar, cara.  
   
 

### 00:38:41

   
**Reinaldo Bocchi:** Vou ter que trocar o host e beleza, me fala qual que é o número do seu usuário da sua aplicação para mapear no no cara, o application dependency map do request analyzer dá uma facilitada nesse tranco. É uma fonte adicional, talvez. Eh, porque ele já traz esse mapeamento para engenharista, já tá no cataloguinho Femo, inclusive. Eh, e isso seria pimpa para falar sobre DRP. É, só tem um problema, tá? Pode ser que seja fácil resolver, mas o número dos usuários da aplicação não sermento é o longo do repositório, tá? Eu já peguei alguns casos aí que os nomes dos usuários estão estão escrito errados, né, por erro de grafias, né, de type e o repositório tá outro, tá certo? Então beleza, dá para resolver, mas é só para É, acho que é mais isso daqui é um advisor, não é a fonte da verdade, porque é isso, tá? Eh, acho que é um caminho que a gente pode explorar assim, tipo repensar algum aproveitar essa mudança para repensar alguns defaults, alguns defaults, sabe? Não deixar o defô arterístico ali que eu não sei quem que tá chegando minha aplicação. Sim, sim, sim.  
   
 

### 00:39:52

   
**Reinaldo Bocchi:** Acho que faz sentido. Eh, só para só para fechar, eh, uma coisa que eu ia comentar, Rafa, que lembrei agora, só para comentar que ia fazer. Eh, essa é uma feature que, pelo menos para aplicações novas, eu acho que chama atenção da galera, porque você tem uma PR menos para fazer, justo. Você consegue na sua própria aplicação definir e expor e acabou. Você não tem que mais olhar pro IPG. Justo. Mas aí eu no caso da migração corporé, isso aí vai ser trabalho de cara. Eh, serve s V2 transparente praticamente eh uma vez isso terminado, porque a gente já tem um mapa claro de quem conversa com quem e vai filhando com a exceção de eh aplicações que não usam authentication, né, tipo backstage, etc. É, eu acho que é algo pra gente só pensar com carinho dormir em cima, porque a gente tá muito perto de reinventar um modelo próprio de sub se mexer, só que sem várias das vantagens também. Exatamente. Então, se a gente vai para esse modelo aí, assim, se a gente investe nisso, para mim faz menos sentido ainda a gente um dia migrar para serv. Então é só a gente tá certo de que a gente de fato não vai querer um dia, porque se a gente quiser às vezes vale mudar e a gente fala: "Quer saber f\*\*\*-se essa m\*\*\*\* de JWT".  
   
 

### 00:41:23

   
**Reinaldo Bocchi:** Vamos investir em ter um service e aí é mais aplicável porque você tem requisito zero, a princípio, a nível de aplicação, né? Tipo, porque acredito a JWT, ele tem requisitos a nível de aplicação, ele coloca requisitos sobre seus clientes, basicamente, né? Você tem que tá autenticado com autentication, tal, tem que mandar o condo jeito, top do jeito e já serve smch, não, já é transparente a nível de aplicação, no máximo você vai ter que trocar o bolst lá. É, eu tenho minha dúvida porque eh uma eh usar o plugin hoje, tá? Eh, é uma mudança simples que as pessoas não tem como fazer nada na aplicação. Se eu usar o C semétrico, talvez eu tenha que refatorar o código para não usar talvez autenticação, certo? Para bater de outra forma. Sim. Então aí a gente aumenta a complexidade de adoção de imigração. Não, eu concordo, eu concordo com isso. Talvez. E aí, talvez a gente tem que preparar o o o plugin do Spring Boost lá do preparar ele, preparar o kit. Tem várias camadas aí. E aí eu tenho versões do plugin que é para versão 3.5 do Spring Code, né?  
   
 

### 00:42:39

   
**Reinaldo Bocchi:** E aí e as aplicações antiga, né? Eu começo a entrar numa num outro problema que é refector de aplicação. Eu concordo 100%. Eh, eu acho que o esforço seria muito maior. Minha minha eu quis comentar só porque eh só para garantir que a gente não tá só procurando um mínimo o máximo local, sabe? Eh, porque esse é o tipo de discussão, por exemplo, que talvez se 5 anos a gente tivesse tido e tivesse decidido por ir full num ser semestre, a gente estaria numa melhor, uma situação melhor agora. Sim. Uhum. Então, por mais que seja uma dor migrar agora, por exemplo, p\*\*\*, talvez daqui 3 anos a gente olhe para trás e fala: "p\*\*\*, que da hora que a gente migrou naquela época porque agora a gente tá numa base melhor". Então é só, enfim, tomar uma decisão informada, por mais que eu eu também tô mais parcial a gente para esse caminho. Fazer sentido. Perfeito. Eh, pô, fazendo run up de tem me 15 segundos. Ah, tem meia hora, pô. Eu jurava que era 10, cara.  
   
 

### 00:43:48

   
**Reinaldo Bocchi:** falar pedir 10 segundos aqui. Vai ter que hora e meia c\*\*\*\*\*\*. Pô, se você quiser terminar em 10 segundos para ficar com meia hora de agendar livre. Acho que a gente consiga. Inclusive já gastei os 10 segundos. Eh, mas acho que fazendo pap a gente ah meio que descartou a ideia, pelo menos não se aprofundou sobre o template de c\*\*\*\*\*\*, macaco aqui sobre o template de pé no Kong e eh desculpa, isso isso é outra coisa. Eh, a gente falou sobre abstrair a definição de roxos no Kong e eventualmente ter um eh campo customizado que afere qual ROS deveria estar sendo usado em suporte a customs. Eh, isso continua fazendo sentido como uma lhe fruit, enquanto a gente resolve as dependências de versão e eh adaptação no plugin, design do Creditas, etc, para eh fazer com que o problema deixe de crescer. Eu fico na dúvida só pela quantidade de mudanças que a gente poderia acabar fazendo num período relativamente curto de tempo. Justo. Tem que ser sido a mesma coisa. É do tipo, ah, gente, agora é assim e daqui a um mês e meio, gente, agora não é mais daquele jeito, agora é assim, sabe?  
   
 

### 00:45:15

   
**Reinaldo Bocchi:** E o agora assim ainda implica em tipo, eh, pô, o que que a gente vai fazer quando estiver, por exemplo, notificando um serviço que já tá exposto. Sim, sim, sim, sim. Então, eh, eu fico na dúvida se vale a pena pelo time. O esforço ele é baixo. Vou fazer uma anotação aqui, tá? Você acha que a gente tem que fazer a mudança no conç? Eu não sei se vale a pena, porque se as outras frentes virem mais rápido, talvez ela falesse por muito pouco tempo. E aí não valeria falar pra galera: "Gente, agora é assim, para daqui a pouquinho a gente falar: "Agora é a sábado, tá legal?" Entendi. Não, pode ser. Eu acho uma boa. Eh, assim, se a gente quiser colocar alguma coisa um pouco mais dinâmica aí, a gente pode fazer via por tá? Sim, sim. a gente pode criar uma mudança lá que eh crie comentários de pergunta no meio do perto da pessoa, por exemplo, no host XPTO, se eu preciso desse host aqui, a aplicação vai ficar exposta na internet. Então eu consigo criar um tipo um code review ali dinâmico no próprio, assim, eu tô dando exemplo, né?  
   
 

### 00:46:26

   
**Reinaldo Bocchi:** Mas eh daria para fazer alguma coisa assim, eu não impacto na mudança do time, eu coloco alguma coisa para revisar, fazer pergunta paraa pessoa. E aí você fala para no Techelh hands que isso é uma funcionalidade de e aí a gente vira pra galera de machine learning e fala e é um monte de if. Talvez no final do dia vai ser if. É o bom pilot lá ao pé. Mas assim, eu eu se for gastar expulso, eu iria também já para pro ingresso. Direto, cara. Eh, então a gente a gente deixa eu colocar uma marcação aqui. A gente eh descarta a opção de abstração de host e acho que todo mundo, quem eh quem concorda permaneça como está. Beleza? Eh, e aí a gente segue com a estratégia de levar o crédito JWT com Iners novamente, mesmo com as implicações de infraestrutura que isso causa, que são eh uma atualização do A gente deu risada porque o problema já foi o contrário, o IPEG já esteve mais atualizado do que o Inverse e aí a gente teve que remover o plugin por isso. E aí agora a gente não consegue colocar o plugin porque, enfim, é exato. Eh, mas a gente segue com o uso do CRD JWT Ingressers novamente e resolve essa porção de infraestrutura que é lidar com atualizações, etc.  
   
 

### 00:48:03

   
**Reinaldo Bocchi:** e tal. Eh, e, pô, a gente vai ter um trampo de design no Creditas para falar sobre eh de estratégia de implementação. E aí, nesse momento, a gente já, ó, o Lucas não concordou. de acordo. Ah, saiu, tava com 70, já é para baixo. Eh, mas a gente resolve essa trita de design no queitas de como é que isso vai ficar no manifesto de app nesse momento. Eh, e aí o que fica de, o que eu não consegui captar eh, pô, enquanto a gente tá falando de fazer isso no Creditas, a gente já muda o formato de uso do do CR JWT para tornar eh obrigatório que eu declare quem pode falar comigo eh nesse mesmo momento ou isso vira uma mudança posterior e primeiro a gente faz num formato is e depois a gente evolui para agora vocêou ser obrigado a falar quem fala contigo. Eu já colocaria aqui, cara, porque a pessoa vai ter que identificar o cliente. E nesse momento identificar um client, cara, é uma uma linha com o nome do do se eu pedir para fazer isso depois, né? Eh, vai a gente passar você dois trabalhos de de formiguinha aí para cobrar as pessoas para para atualizar.  
   
 

### 00:49:17

   
**Reinaldo Bocchi:** Perfeito. Mas uma é só enfim conformando entendimento, uma vez no ar essa funcionalidade ou enfim esse novo, essa nova forma de adoção, eh eu necessariamente preciso ter um um end of life para rotas internas no porque no IPGator, porque a gente, por exemplo, não vai querer portar essa obrigatoriedade de declar quais voltas podem falar contigo pro Kongpat. É, eu acho que depende do nível que a gente querar isso. Eh, isso poderia ser no nível doitas, por exemplo, que o plugin continua com a interface que tem hoje, mas o leditas na prática te obriga a informar para renderizar o manifesto. Não preciso cortar isso para plugin. Não, total. Isso é que eu tô pensando mais no período de coexistência das duas coisas, tá? Eh, por enquanto o Kong Ingers e o Kongp Gat ambos estiverem suportando o o Cristal JWT para rotas internas, eh, ou a gente vai querer ter um comportamento diferente eh no Congate, independentemente de como o enforço tá sendo aplicado no Creditas, porque ele vai ser descontinuado, eh, e a gente tem um end of life, claro, ou eventualmente a gente vai querer portar essa obrigatoriedade também pro com?  
   
 

### 00:50:36

   
**Reinaldo Bocchi:** Eu acho que a gente na prática vai precisar usar do plugin em dois modos quando pensar agora, porque imaginando um futuro em que a gente não tem mais aplicação interna exposta no ITG, o ITGator não teria por aceitar a autenticação de interno client. Então já é algo que a gente vai querer repensar. Anyway, eu acho que a gente vai ter que fazer esse design mais minucioso aí, tá? Porque, por exemplo, eh, em determinadas, o tugin na prática vai rodar duas vezes e aí a gente tem que ver como que ele vai interagir consigo mesmo. Exato. Então, tem tem acho que um design bem minucioso aí para fazer, ver se a gente, sei lá, inventa uma variável de ambiente que modo o modo dele ou se ele pega algum header especial. Acho que tem mais detalhe aí. É, mas o o bom o bom dessa separação aí, né, é que a gente tem os quatro tipos de talking, né, que eles vão ficar claramente eh isolados, né, por exemplo, porque o no ingress, né, é só interno client ou o máximo como todo. Eu não vou estar mais cliente e nem afiliados por ali. Uhum.  
   
 

### 00:51:50

   
**Reinaldo Bocchi:** Assim como no com diretamente, eu não vou mais expor o internal point, ou seja, eu vou limitar os tipos de token em cada gift. Ah, idealmente nem consulta também, né? Eh, direto, direto não. Eh, mas aí o JWT resolveria isso, né? conseguiria fazer a transformação lá com security contact, mas isso é um trabalho mais demorado pra gente fazer o pessoal propagar o header e consumir corretamente é eu eu compraria um pouco as batalhas com calma porque essa, por exemplo, do consultant no IPGate, tem muita aplicação que não tá por trás do backoffice hoje, que vai continuar lá hoje. E, por exemplo, a galera de Sim usa para c\*\*\*\*\*\* o credito JWT para fazer autorização de grupos. Então, pô, determinada rota só é acessível por determinados grupos de usuário. Não quero chegar para essa galera e fala: "Put, que vocês estão fazendo não funciona mais, esquece, vai ter que jogar tudo por trás de cof, que são inclusive adopter desse dessa feature, sabe?" Então, eu acho que tem um caminho de migração. Eu acho que o caso mais crítico é o caso de aplicação interna de fato que é só consumida por outros backends expostos também p e eu atacaria isso primeiro.  
   
 

### 00:53:04

   
**Reinaldo Bocchi:** É. E e a gente tem consumo consumo clandestível de de serviços, tá? Então assim, cara, o time de BP, né, faz autenticação via posting, um monte, um monte de gente que área de negócio, tá? Faz uma autenticação via posting ali, eh, eh, de para aplicações internas, né? Então assim, tem tem bar no sentido usando toque de construtor. Então assim, não eh eu acho que é uma batalha um pouco mais longa essa aí que que aí a gente vai ter aí a gente vai mexer em processo de de negócio, certo? Tá? Então, eh, rampap do do CR JWT Ingress, a gente eh a gente não se tem que as cartas tem selecionado. Essa é uma alternativa selecionada. a gente vai precisar ir mais a fundo sobre detalhes como em detalhes como coexistência, estratégia de adoção e, enfim, compatibilidade. Eh, eventualmente avaliar se a gente não quer deixar isso de lado e eh enfim, considerado do São João Serv, mas estamos tendendo a não por não ir por esse caminho. num primeiro momento, o IPGAT deixa de suportar tokens do tipo internal client e o con Ingress deixa de eh muda o comportamento do crito JWT para eh permitir só comunicação autorizada de forma explícita para caso de internal parte.  
   
 

### 00:54:53

   
**Reinaldo Bocchi:** Para caso de internal parte, sim. Eh, eu acho que esse o primeiro ponto que é o tem deixar de aceitar internal cliento, mas a gente vai precisar de uma timeline de prate para justamente a galera poder fazer a migração e tal. Eh, tô pensando aqui na dinâmica. Talvez a gente acabe fazendo opção acredita 012 nessa feature e aí a galera tem que migrar pro Vita 012 para ir para ir poder usar a feiture nova para poder tirar do IPG. Perfeito. Então tem uma timeline, acho que vai ter que ser um pouco estendida nisso de e aí a gente pensa em um modelo de reporting, talvez de falar quais aplicações ainda tão dessa forma. tem que pensar em casos mais específicos, eh, tipo dois, por exemplo, que o ele, cara, inviável alistar todos os clientes dele, deve ter dezenas. Eh, então a gente vai precisar pensar em alguma opção para que o Eris consiga manter um asterismo, sei l eh o Eris também lembrar de outro cor que o Hermis usa um domínio que acreditas com BR que passa pela cloud, só que tem vários sem internal clients batendo nesse nesse carro. Então ele vai passar pelo gate. A gente tem que pensar e tem muito clients.  
   
 

### 00:56:30

   
**Reinaldo Bocchi:** Ah, mas é é e eu trataria esses casos aí como caso de exceção. Beleza? O foco ali, a gente tem o 90% que são as aplicações, a gente foca nessa e remover com e ir pro pro ingress, né? Eh, e aí a gente pensa em parte resolver do aí total deve ter outras aplicações. Sim, serve sim. Deve ser assim também. Eh, as aplicações mais antigas o que eu ia comentar é acho que a gente vai precisar de uma timeline dessa deprecation e aí detalhar exatamente às vezes pensar em um modelo de request analyzer que você não consegue incluir novas, por exemplo, mas a gente mantém essa tomar, não sei. Ah, o tipo de coisa que até um link no um link no ajuda a resolver assim, não necessariamente, mas perfeito. Eh, tá, você selecionou uma alternativa e acho que tá claro que a gente vai precisar se aprofundar no como Uhum. dessa alternativa mesmo feita. Eh, precisar de um design doc bem bem criterioso, justo para amarrar. Eh, pô, a gente tinha um item sobre reestruturar docs e PRS templates no Cong, eh, porque se ele passa a ser exclusivo para acesso externos, a gente pode exigir mais de quem quer expor um serviço ali.  
   
 

### 00:58:10

   
**Reinaldo Bocchi:** Eh, essa alternativa continua fazendo sentido? Acho que sim, mas pô, depois o a partir do momento que a gente começa a adução do Cristal JWT no no Inver no Invers, né? Sim, sim. Acho que ela faz sentido, mas mais para frente. Ficaria fácil nessa sala o dia inteiro. Muito confortável. Na moral, dá para ir lá reservar tipo um mês antes daqu, né? Talvez o time fique chateado para eles perceberem, mas que dá fala que a gente tá paraatum da discussão aqui, né? No próximo vai sala todo dia para cantar que a gente teve não por duas horas. Boa. Ah, perfeito. E aí a gente tem um item sobre reverdevos do CRTA JWT, que seria uma breaking? Acho que o que a gente tem de anotação aqui é que a gente segue com isso num primeiro momento, pelo menos só no Hong Inverse, eh, e não no IP Gatory. É, é que aí nesse caso a gente não precisa mais fazer o backg Japt, né? Porque a quem vai exigir, né, vai ser o yemo do do creditor que vai amarrar ali o precisa definir o padrão.  
   
 

### 01:00:05

   
**Reinaldo Bocchi:** Então o plugin segue igual, né? Porque você não vai ter acesso ao plugin direto, né? Cultura. Então até teria, né? Não, o wers mais visão da massa no repositório. Ah, tá. OK. Aí, mas aí é o que a gente precisa é que uma pessoa faça. Daí depois disso vai ser igual perde no Congeno de que não vai ser no Kong, a gente não vai ver. Uhum. Não, just. Acho que acho que dá para pensar no enforce no nível do plugin. Mas de todo jeito eu acho que é importante colocar no digital, porque o tipo de feedback de erro que você vai ter de ter um erro de configuração do plugin do Kong Perfeito. É bem ruim. Perfeito. É bem ruim. Então é, acho que na camada do Cledidas a gente consegue dar um feedback mesmo. É malucos que vão fazer um configuração customizada, mas é assim, o Zan vai fazer uma por conta de um case como case bizarro e aí vão perceber e esse rolê vai virar um novo shadow do do Wingers, eh, como acontece muitas vezes.  
   
 

### 01:01:11

   
**Reinaldo Bocchi:** Mas cara, eu acho que aqui talvez seja uma oportunidade interessante para voltar a falar de ou começar, na verdade, porque a gente nunca começou sobre policement no cara aí. Aí tem algo como um Caiver, um gatekeeper e etc, onde a gente faz validações direcionadas em um comb plugin. Eh, e torna um erro não amigável que o Ligitas vai est tratando. Uhum. Né? Não, não amigal, mas enfim. É, eu acho que esse é até um caso que a gente não precisa, porque a gente tem outro ring que é nosso e a gente consegue fazer um enforcement naquele mês, né? Eh, não que eu seja contra a ideia de de ir pra policy no Mas o o você não consegue saber hoje quando alguém usa configação de creditas e ela fez uma customização na hora de declar para gerar um alerta para vocês, cara, que a pessoa dê um bypass ali na na configuração hoje a gente não tem nada instumentado nesse sentido. Eh, assim, a gente até poderia baseado em evento no no ambiente, mas, pô, o overhead de de criação de casos como esse parece justificar alternativas mais consolidadas na comunidade CUB, como um mecânico, um motor de policion e etc.  
   
 

### 01:02:40

   
**Reinaldo Bocchi:** No fim do dia, qualquer coisa que a gente coloca no creditos é o equivalente a colocar regra de negócio no front. Exatamente. Placebo não. Pego não. Se o usuário não der F12, tá? Usuário a mensagem de erro que às vezes indica o que que não tá sendo suportado. Eh, não é pássego não, cara. Alguns casos aí. Sim. questionáveis questionáveis e aí sobre permitir a exposição de serviços via Cloudf Zero Trust. Aqui a gente tá falando especificamente apenas do backofice ou a gente tá falando sobre estender isso para outros usas? Eu eu ainda vejo como vantagem para alguns cases administrativos. Eh, por exemplo, backstage, tá? Ainda acho que tem backstage, tem o metabase, por exemplo, também tem o brain, tem o dash, tem sei lá, acho que o efeito é bem menor, né? Não, justo, justo. Concordo. A maior parte dos casos a gente consegue tratar assim, por mais que a gente tenha estratégia do do backf, eh, eu acho que até a gente colocar tudo por trás dele é um tempão.  
   
 

### 01:04:29

   
**Reinaldo Bocchi:** Às vezes a gente ter um intermediário que a gente consegue ter algum ganho de autorização, mesmo que não seja o a migração do backoffice. E se for fácil de usar, talvez compense, eu tentaria pra gente tentar forçar tudo precos de exceções que não vão procur e ainda mais que ele bateu a frente ali, né? E a gente vai captar esforço já para configurar algumas coisas já um par já. Se a gente não conseguir, beleza. Mas eu acho que a primeira opção tinha que ser primeiro proc e essa doce usando o zero test aí, a gente pode pode começar uma poca isso aí já um teste aí na próxima semana, tá? Posso puxar isso aí e tentar implementar stage isso aí já para pra gente ver todas as configurações ver o que precisa também. Bom, eu gostaria muito de ajudar. Eu só não tenho essa cara. Opa isso aí. Aí eu e o time deixa inteiro assim a gente também. É. Tá, mas boa. Se eu não tiver eu sei quem tem. Vou abrir um ticket para ver se o Kevin vai fechar de novo, né? Tomei um toco. Falei, eu quero só region na cloud fl e tal e perereêará.  
   
 

### 01:06:04

   
**Reinaldo Bocchi:** Tickete cancelado. Justificativa. Lembrando. Bom, cara. Caiu atirando, né, cara? Brutal. Eh, pô, tornar a integração entre o Alf e o Crdita JW ou entre o Credit JWT e o Claud Flir Trust mais fluída. Acho que se só impactam e use case momento e de backofice, né? E aí é isso aí eu desperaria para chegar fazer duas autenticação mesmo, cara. Vou deixar como layer aqui porque não é que enfim a gente não vai fazer como abstração de definição de hosting com mas é algo que não tão cedo. E aí serviços no núcleo utilizando a IDC do Cubernetes para autenticação. Essa daqui tem cara de coisa usar nunca. Certo. Não foi não. Não é não. Aí não. Ah, mas você você acha que a ideia vai dar onde? Só só fui o mensageiro. Eh eh essa ideia antiga, justo. Eh mas que eu acho que assim, eu acho que ela complementa o o ecossistema. Não sei se ela é necessária para essa discussão.  
   
 

### 01:07:34

   
**Reinaldo Bocchi:** Eh, mas a ideia é basicamente que para serviços que rodem no núcleo, a gente conseguir abolir a credencial de interno client que o authentication o authentication já tem o IDC para alguns exces para feits e consultas. A gente poderia introduzir um IDC para entrar no client. cujo provider é o cub. E aí isso teria que ser casado com uma implementação lá na LIB das aplicações doication Spring para deixar isso reduto. Seria fazer algo análogo ao que o SDK da WS faz paraa autenticação de service account. Tá, mas isso não se você descreveu uma service account e assim descrever uma service account. O que que representaria? Eh, como é que fica o vínculo entre user internal client no authentication e a aplicação dentro pode rodando X? A princípio é o nome, né? A gente pode pensar em alguns setting para casos de acessório, tá? Talvez a gente tivesse que ensinar o o Alf a consumir a B. Ah, eu eu perguntei mais porque, cara, a WS, sei lá, no último um ano e meio para autenticação do serviço dentro do clube tem ido para uma linha de remover a dependência com o OEDC do próprio EKS. E aí eles estão eh ao invés de usar a federação via eh OBC Provider para assumir rolls, eles estão usando esquema de eh, como é que é o nome?  
   
 

### 01:09:20

   
**Reinaldo Bocchi:** V identity. Não, na verdade eles só usando isso para substituir a RSA. Deixa para lá. É, é que a WS tem um autorizer dentro do cube. É, exato. Então é um pouquinho diferente. Exato. Não é confundir. Eles estão, eles estão usando para substituir a federação via eh I e RSA. E aí facilitando assumir roll de eh rolls na WS dentro de pódios no clube. Uhum. Mas enfim, eventando mais responsabilidade para row no contexto do clube. Ah, mas mas deixa para lá. É algo que a gente não adotou ainda no núcleo. Eh, eu tava só procurando uma justificativa para conseguir priorizar backloger de manutenção da plataforma, mas não foi dessa vez. É, mas isso daí é mais sobre a, só para ver se eu entendi, isso aí é mais sobre a aquela treta da do role do node versus role do pod também, tá? Eh, mas tipo aqui hoje eh dentro do cub da WS que roda na planea um pod um uma anota uma service account com ARN de uma row que aquele pode deveria usar, se o thelp daquela row tá certa, eh o que o EKS faz é ele vai na WS, vai na STS, gera uma sessão para você e monta essa sessão dentro do seu contêiner como um volume.  
   
 

### 01:10:58

   
**Reinaldo Bocchi:** E aí as versões mais novas do SDK, da WS sabem fazer autenticação com base naquele volume gerado pro Web Identity. Uhum. E aí o que eles estão fazendo agora é ao invés de você precisar anotar, ao invés de você precisar configurar o service account com com o OIDC do cluster que você quer autenticar, eh você simplesmente delega service o trans relationship da service account pro EKS. E aí quando você vai fazer o o processo de assumir row, ele tipo antes de fazer, quando você cria service account, você precisa criar um uma entidade nova, um um CR novo dentro do clube, que é um pô, não, deixa eu ver a a doc, mas aqui você precisa criar Quem tá tocando o Gia agora? Eu. Eita p\*\*\*\*. Ah, já tá na master das paradas. A gente, o G tá ignorando repositórios arquivados, que eu tenho um caso aqui em seguros aqui, né, tá com repositório lá antigo que a aplicação já foi desligada e o pessoal tava querendo remover o o repositório, remover literalmente para baixar no Gaia, porque o Gaia tava contabilizando ainda. Putz. Ah, eu falei, gente, não, a gente não remove código do KitHub para só para baixar vulnerabilidade.  
   
 

### 01:12:50

   
**Reinaldo Bocchi:** Nada, né? Eh, cara, é estranho porque deveria, é que se não estava arquivado e agora está, talvez por conta disso não deu baixa nas vulnerabilidades. Deixa eu ver quanto foado. E tem uma treta de interval, né, que acho que a gente roda e em gestão de a gente checa atualizações habilidades que estão na G a cada 7 dias. É, ah, cada difica aqui. O pessoal arquivou foi dia 2 agora. Ah, foi ontem. Pô, anteontem. Tá, tá. Não, beleza. É, não tem que checar se não é automático, tá? Eu eu confesso que eu não sei qualquer dinâmica nesse caso. É, eu lembro de ter constado isso porque a gente fez um arquivaço de repos in foundation e era há s dias. Ah, não. Perfeito. Só guardar. Eh, cara, que acho basicamente na service account não muda mais e a você não anota mais nada na service account. E aí depois que você cria row, a voice, etc., você cria no EKS, eh, então você delega para WS um podent association, tá?  
   
 

### 01:13:56

   
**Reinaldo Bocchi:** E aí ele cria um recursozinho para você, tipo, pô, esse é o cluster, essa esse é o namespace e essa é service account e esse é o rolar. E aí você ganha um um association ID, mas isso se torna algo externo ao cluster que você tá rodando, que os cas isso habilita. Cara, eu quero eu quero que uma app rode em múltiplos clusters ao mesmo tempo, porque eu tô fazendo, ao invés de fazer um pidate in place, eu vou eh fazer um um sei lá, um blue brind cluster e a vou subir a app num cluster novo e eu preciso que ela consiga se se autenticar dois. Exatamente. E aí você remove a dependência que uma vez a gente teve que criar uma partn scpt customizada para para migrar service. Isso aí a desvantagem aí é que você tem que fazer o cli conhecer a PKS, né? Bom, já conheço para Discovery, mas não é algo que você consegue delegar pro CAP, que a gente faz a maior parte das coisas. Exatamente. É bom. É que no caso isso impacta só o fluxo de DLC, né? Pra aplicação as paradas continuam iguais. Não, justo, justo.  
   
 

### 01:15:04

   
**Reinaldo Bocchi:** E aí você continua montando. A boa sorte de achar isso aí no derraform antigo que a gente usa. Não, pô. Mas aí o provider da WS é atualizável. É, é de boa. É de boa. Mas você monta isso na app dessa forma aqui depois que a câmera tá aqui. Ué. Boa. Ah, boa. Isso continua virando um volume. Uhum. Eh, só que agora gerenciado pelo pelo audiência vira podcs amazon.com. Uhum. Eh, mas desculpa, eu não, de boa, de boa. Fez. Eh, eu acho que não faz sentido ir para esse caminho, porque seria fazendo analogia, a gente teria que na payutication ter um jeito de você associar names a serv e a a internal client. Acho que seria meio justo. Se for para ter algum tipo de override para casos em que o nome não bate, copiaria a estratégia anterior e colocaria. ensinaria o autenticate a consumir total. Mas acho que anyway a gente tá falando de um layer aqui, né?  
   
 

### 01:16:35

   
**Reinaldo Bocchi:** Total, total é que a gente entrou num num buraco aí, mas acho que isso complementa essa estratégia porque aí a gente facilita que aplicações internas consigam se autenticar no authentication, eh, sem ficar fazendo gestão de credenciais e para essa comunicação interna. Perfeito. Inclusive a cada 90 dias. Zo. Eh, inclusive essa ideia eh eu tive quando eu parei para olhar como o console se faz para identificar os os pods. Então, é mais uma coisa que a gente tá fazendo, nossa prota sempre se mexe. É, mas enfim, eh, a ideia vem daí. não cria uma uma livre para cada pessoa. Também lá cria e inventa a volta por tudo bem. Perfeito. Pô, a gente tem um plano de ação, então, que é marcar uma reunião para falar sobre design da da migração do da migração não, né? Mas da adoção do suporte ao ao Crist no privado. Achei produtivo. 1 hora e meia a gente conseguiu marcar na reunião. É, cara, curti, curti. Bom, bom 1 hora e meia sentado confortável. p\*\*\*\*, feito suora e meia capina no lote, meu amigo. Opa.  
   
 

### A transcrição foi encerrada após 01:18:31

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr