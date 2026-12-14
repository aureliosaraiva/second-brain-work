# **ð Observações**  

 ago. 28, 2026

## **Steering Committee: Accounts & OptIns**

convidado [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Carlos Gabriel Sluzala](mailto:carlos.sluzala@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Charley Oliveira](mailto:charley.oliveira@creditas.com) [Washington Da Silva Florentino](mailto:washington.florentino@creditas.com)

Anexos [Steering Committee: Accounts & OptIns](https://calendar.google.com/calendar/event?eid=MGdvN20wYXJrNjhzbDZnNXE5MmJwaTFrbmQgZWR1YXJkby5tYWNhbkBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?usp=drive_web&tab=t.ufdi9oicm2sl) 

  
  

### **Resumo**

Discussão estratégica alinhou gestão de consentimento e arquitetura de contas para mitigar riscos legais e operacionais.  
  
**Desafios operacionais e legais**  
O modelo atual de exclusão de contas gera passivos legais significativos e riscos ao negócio. A falta de uma base unificada de opt-in prejudica a conformidade com leis de proteção de dados.  
  
**Limitações técnicas de cadastro**  
A dependência da entidade pessoas inviabiliza fluxos de entrada e normalização de dados básicos. A resolução de identidade deve utilizar plataformas de dados externas, separando o consentimento do registro de pessoa.  
  
**Arquitetura de consentimento definida**  
Foi decidido implementar um serviço de consentimento desacoplado da estrutura de pessoas, utilizando chaves de contato naturais como identificadores primários.

  
  

### **Decisões**

## **Alinhada**

  - **Arquitetura de Opt-in definida como independente** A estratégia de implementação para o Opt-in foi definida como uma solução apartada da entidade Persons, priorizando a resolução da dor imediata apesar da possibilidade de geração de débito técnico futuro.
  - **Separação das entidades Persons e Accounts** Ficou estabelecido que as entidades Persons e Accounts são conceitos distintos, com propósitos, ciclos de vida e necessidades de gestão diferentes, devendo manter essa separação na modelagem.
  - **Integração do OptIn à discussão de Persons/Accounts** A discussão sobre OptIn será vinculada e tratada junto à análise da relação entre pessoas e contas (Persons/Accounts).

  
  

### **Próximas etapas**

  - \[Cleonice Dos Santos Cavalcante, Leonardo Cruz, Carlos Gabriel Sluzala\] Reunião com Fabrício: Reunir com o Fabrício da equipe de plataforma de dados para discutir a arquitetura da Segment e o cenário de unicidade de contatos. O objetivo é aprofundar o conhecimento técnico sobre o ecossistema e encontrar formas de mitigar problemas de dados atuais.
  - \[Leonardo Cruz\] Analisar fluxo opt-in: Apresentar à equipe a sugestão de redirecionar usuários para um fluxo de opt-in em vez de bloquear o cadastro em casos de contatos duplicados. Essa medida visa reduzir o atrito na experiência do usuário mantendo a consistência dos processos internos.
  - \[Leonardo Cruz\] Compartilhar fluxograma: Compartilhar o fluxograma de desativação de conta com Renato Zannon para que ele possa revisar a dinâmica proposta.
  - \[Eduardo Maçan\] Identificar responsável: Verificar internamente quem é o atual responsável pelo tema de Persons dentro do time de orquestração.
  - \[Cleonice Dos Santos Cavalcante\] Alinhar responsabilidades: Alinhar com Charley Oliveira a responsabilidade pela condução dos temas de Persons, Accounts e OptIn durante a próxima semana.
  - \[Leonardo Cruz, Cleonice Dos Santos Cavalcante\] Organizar reunião: Organizar a reunião da próxima semana para discutir a validação da solução de OptIn e a estrutura de relação entre Persons e Accounts.

  
  

### **Detalhes**

  - **Contextualização e Histórico da Discussão de Accounts e Opt-Ins**: Thiago Goncalves iniciou a reunião contextualizando quem não participou da conversa de segunda-feira (como Eduardo Maçan), explicando que o time de channels começou a puxar a discussão sobre accounts, personal accounts e opt-ins para resolver problemas de opt-ins e cancelamento de contas que hoje impactam o time de legal por exigências jurídicas ([00:03:21](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.oinbbr4vs6md)). A discussão se ampliou por causa do tema de accounts, levando o time (Leonardo Cruz, Cleonice Dos Santos Cavalcante e especialistas) a fazer um levantamento inicial, consultar o jurídico, analisar referências de mercado e receber a recomendação de se basear no Open Finance como um dos melhores sistemas nacionais para divisão de accounts e persons ([00:05:13](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.xqo60xf802h0)).
  - **Dores de Negócio - Base Unificada de Opt-In e Riscos com Parceiros**: Leonardo Cruz detalhou que a primeira dor em channels é a base unificada de opt-in, originada pelas regras rígidas de contatar leads impostas por parceiros como BTG e PicPay. Nos últimos meses, leads desses parceiros receberam comunicações indevidas sobre produtos não autorizados, o que gera um risco crítico de negócio, visto que a perda de um parceiro como o PicPay significaria perder 40% da originação de parcerias da Creditas de uma só vez ([00:06:47](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.ysjvhhhfj8c)).
  - **Dores de Negócio - Fluxo de Exclusão de Conta e Passivo LGPD**: Leonardo Cruz explicou que o fluxo atual de exclusão de conta no aplicativo (botão no perfil) não faz uma exclusão sistêmica, sendo encaminhado para o time de legal como exclusão de dados de LGPD. Isso gerou 26.000 pedidos de exclusão de dados só no ano passado (volume considerado alarmante pelo legal em caso de auditoria da ANPD) e acumula um passivo histórico de mais de 61.000 pedidos cujos dados ainda precisam ser armazenados, tornando a gestão insustentável para o time de legal ([00:08:02](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.vpdeq8f3zv4)).
  - **Requisitos de Negócio e Referência no Open Finance**: Leonardo Cruz apresentou os requisitos de negócio definidos com o jurídico, divididos em três ações que precisam ser separadas: desativar o login (suspender o acesso ao aplicativo sem afetar outras áreas), excluir dados (direito do titular via LGPD) e realizar o opt-out de comunicações. Foi reiterado que o Open Finance é a referência por separar cadastros de pessoa, produto, conta e cartão em APIs próprias, mantendo o consentimento apartado dessas estruturas ([00:09:12](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.gcrxntati074)).
  - **Limitações de Inbound e o Problema da Exigência de CPF**: Leonardo Cruz destacou uma barreira operacional nos projetos de inbound (ex: newsletter ou calculadora de veículos, onde se pede apenas nome, e-mail, telefone e placa), nos quais não se exige o CPF para não prejudicar a conversão ([00:10:32](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.k0azsc5ddj1l)) ([00:17:45](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.bwvj5wai9hsb)). Atualmente, sem o CPF, a Creditas não consegue inserir esses dados nem no ecossistema da empresa nem no CRM (Braze), o que resultou na perda de uma base histórica de quase 1 milhão de cadastros de newsletter do blog por falta de integração ([00:10:32](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.k0azsc5ddj1l)) ([00:23:50](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.224avlnk33s6)).
  - **Diagnóstico do Cenário Atual em Channels**: Leonardo Cruz sintetizou três grandes problemas atuais: contatos dependem obrigatoriamente de uma pessoa cadastrada (sem CPF não trafegam entre ecossistemas, exigindo exportação manual e enriquecimento); cada time mantém sua própria base para contornar problemas de forma isolada sem uma solução cross ([00:11:55](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.ywjnol4lxbtr)); e o pedido de exclusão de conta pelo cliente hoje é "tudo ou nada" (ou exclui tudo ou não exclui nada), alimentando o passivo de 61.000 solicitações ([00:13:03](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.fw6cra2z5tnp)).
  - **Descobertas Técnicas e Limitações em Persons**: Carlos Gabriel Sluzala detalhou os achados técnicos do discovery para a API de consentimento/opt-in, explicando que tentar salvar em \`persons\` inviabilizou o projeto de newsletter pois a entidade \`persons\` exige um CPF para criar o guarda-chuva de contatos, endereços e documentos. Adicionalmente, identificou-se que o campo \`full\_name\` em alguns registros contém e-mails, existem e-mails duplicados para cadastros comerciais e pessoais (impedindo chave única), e há falta de normalização nos telefones (cadastros sem o sinal \`+\`), o que gera chaves duplicadas ([00:14:23](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.n2g06n98ib)).
  - **Proposta Arquitetural para o Consentimento (Opt-In)**: Carlos Gabriel Sluzala e Leonardo Cruz explicaram que a arquitetura atual obriga o uso de \`persons\`, mas para a solução de opt-in optou-se por um serviço apartado ([00:15:25](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.mrx9yaazrxbg)). A proposta define que a chave identificadora do consentimento seja a chave natural do próprio contato (e-mail ou telefone normalizado) em vez de uma pessoa (\`person\`), permitindo vincular posteriormente o consentimento a uma \`person\` por meio de eventos assíncronos quando o cadastro for completado ([00:16:28](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.2co61ev5yes2)) ([00:42:27](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.c1ba88k3b4tg)).
  - **Discussão sobre o Papel da CDP (Segment) na Identificação**: Renato Zannon questionou a ausência da CDP (Segment) no desenho proposto, sugerindo que o rastreamento de pré-cadastros deveria ser feito via Segment usando \`anonymous\_id\` sem a necessidade de alterar o modelo transacional de \`persons\` ([00:19:22](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.yfjgjhtlwser)). Thiago Goncalves e Eduardo Maçan concordaram que usar a infraestrutura de IDs anônimos da Segment/CDP é um caminho promissor para relacionar os contatos antes da criação de uma \`person\` oficial, devendo-se alinhar os detalhes técnicos com Fabrício da equipe de Data Platform ([00:20:46](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.p93ggzaso5vv)) ([00:26:06](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.n329amxvvnvi)).
  - **Desafios de Unicidade de Contato e Reuso por Clientes**: Renato Zannon apontou que \`persons\` não força a unicidade de contato e que a tentativa de forçar isso na camada de \`individuals\` (autenticação) gera falhas, pois cerca de 5% dos cadastros não entram em \`individuals\` devido a inconsistências causadas por clientes reutilizando o mesmo e-mail para propostas de familiares (ex: mãe e filho) ou garantidores ([00:28:42](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.j421xsnp366l)) ([00:36:58](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.y3utj6h0lnm6)). Renato Zannon e Thiago Goncalves argumentaram que forçar a unicidade no banco transacional é simplista e que a resolução de identidade deveria ser feita via CDP ou algoritmos específicos ([00:31:44](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.z8xd176o70sn)).
  - **Validação de Posse de Contato e Regras de Negócio**: Washington Da Silva Florentino propôs que, em vez de focar na resolução total da unicidade, a empresa deveria replicar para todas as bases a ferramenta de confirmação de posse do contato (desenvolvida por Carlos Gabriel Sluzala no opt-in) para direcionar as comunicações com segurança ([00:34:15](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.l7t6lhtiu7z4)). Cleonice Dos Santos Cavalcante e Ana Lucia debateram se o negócio deveria bloquear e-mails duplicados na simulação ou redirecionar o cliente para um fluxo de login/simulação sem amarras. Leonardo Cruz revelou que só na semana anterior 535 leads foram barrados na originação por duplicidade de e-mail (417 em auto fin, 63 em home fin e 19 em auto fin), reforçando a necessidade de melhorar a experiência do usuário ([00:35:37](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.ey24ct31435r)) ([00:38:29](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.t67rtv6rz2du)).
  - **Desvinculação do Consentimento em Relação à Unicidade de Pessoa**: Renato Zannon e Carlos Gabriel Sluzala reforçaram que a gestão de consentimento (opt-in) não deve ter como chave o ID de \`persons\` e nem depender da unicidade de contatos ([00:41:11](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.i2u7ybzd34)). O serviço de consentimento deve responder se um determinado contato (e-mail/telefone normalizado) pode receber comunicação para um fim específico, independentemente de estar associado a uma ou mais pessoas ([00:42:27](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.c1ba88k3b4tg)).
  - **Gestão de Preferências e Vinculação Futura a Persons**: Eduardo Maçan e Renato Zannon ressaltaram que, embora o consentimento possa nascer desacoplado, é vital manter a rastreabilidade e a ligação com a \`person\` assim que ela for identificada. Isso garante que o usuário consiga gerenciar suas preferências e exercer o direito de opt-out/revogação diretamente no seu perfil, além de respaldar a empresa legalmente quanto ao uso das bases de dados ([00:44:37](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.i1bcnpj2j5yo)).
  - **Estratégia e Escopo para Accounts vs. Necessidades Imediatas**: Thiago Goncalves e Eduardo Maçan abordaram a dificuldade de aprofundar o tema de \`accounts\` no momento ([00:47:00](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.l3m18lbw3ttf)). Eduardo Maçan explicou que \`accounts\` está no contexto da equipe de Core Components, a qual está temporariamente despriorizada e sem time dedicado, mas defendeu que as discussões devem começar para resolver a sobreposição de responsabilidades entre IAM (usuário interno) e o cliente final (usuário externo) ([00:48:23](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.lxmjehwbe5qb)).
  - **Alinhamento dos Próximos Passos e Definição de Opt-Ins**: Cleonice Dos Santos Cavalcante, Ana Lucia e Thiago Goncalves direcionaram as próximas ações ([00:49:48](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.ws088v4epgah)) ([00:57:40](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.93pjzhpleg56)). Ficou acordado que o time de channels agendará reuniões com Renato Zannon e Fabrício para validar a solução imediata de opt-in de comunicação/marketing (diferenciando-o de opt-ins contratuais como BACEN ou cartão) ([00:49:48](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.ws088v4epgah)) ([00:52:43](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.wbhy795xzpl9)). Para a reunião da próxima semana, serão dedicados 30 minutos para fechar o opt-in e 30 minutos para discutir a diferenciação conceitual e técnica entre \`persons\` e \`accounts\`, bem como o fluxo de desativação de conta ([00:56:21](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.jbl1bfarslon)) ([00:58:47](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.vre25wu3ihi5)).
  - **Fluxo de Exclusão de Conta e Restrições de Usuário**: Renato Zannon levantou questões sobre as restrições e impactos do botão de exclusão de conta, incluindo se qualquer usuário pode acioná-lo, como rever a ação e suas implicações nas comunicações de opt-in. Leonardo Cruz explicou que já possui um fluxograma inicial desenhado com os \*guard rails\* e processos para exclusão, concordando em compartilhar o desenho com Renato Zannon para revisarem e definirem a melhor dinâmica com o grupo ([01:00:09](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.bfb4shc9xkrb)).
  - **Agenda da Próxima Reunião e Alinhamento de Opt-In**: Thiago Goncalves propôs dividir a próxima reunião em dois blocos: desativação de conta (envolvendo a discussão entre \*persons\* e \*accounts\*) e opt-in, com o objetivo de bater o martelo sobre a questão de opt-in na semana seguinte ([01:00:09](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.bfb4shc9xkrb)). Ana Lucia destacou que o opt-in também se conecta à discussão de \*person accounts\*, pois é preciso definir se o opt-in é atrelado à pessoa ou à conta; se for ligado à pessoa, a revogação deve derrubar todas as contas associadas legalmente ([01:01:21](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.808x4h4ro21)).
  - **Envolvimento de Especialistas em Persons e Accounts**: Para aprofundar o tema de \*persons\* versus \*accounts\*, Ana Lucia recomendou envolver Aurélio e Eduardo Maçan. Eduardo Maçan se colocou à disposição e comprometeu-se a verificar quem é o responsável atual por \*Persons\* na equipe de orquestração para trazê-lo para a conversa ([01:01:21](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.808x4h4ro21)). Ana Lucia salientou que a estrutura de \*person\* possui uma governança diferente da de \*accounts\* ([01:02:25](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.c7h52il3ujn2)).
  - **Transição de Responsabilidades e Cobertura de Férias**: Leonardo Cruz informou que sairá de férias na terça-feira, mas garantirá o suporte até lá e deixará tudo organizado. Cleonice Dos Santos Cavalcante definiu que deixará Charley Oliveira responsável por puxar o tema na semana seguinte, confirmando que alinharia com ele durante a reunião de CFS ([01:02:25](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.c7h52il3ujn2)). Thiago Goncalves sugeriu que Leonardo Cruz e Cleonice Dos Santos Cavalcante organizem o apoio do lado de produto com Carol, Charley Oliveira ou Carlos Gabriel Sluzala, que também está à frente do tópico ([01:03:26](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.j8jdjthbfwfb)).
  - **Encerramento da Reunião**: Thiago Goncalves, Cleonice Dos Santos Cavalcante, Eduardo Maçan, Ana Lucia, Charley Oliveira, Washington Da Silva Florentino, Carlos Gabriel Sluzala e Eduardo Costa finalizaram a sessão com despedidas gerais e confirmação dos encaminhamentos organizacionais ([01:03:26](https://docs.google.com/document/d/1ilBEDrgeliPiabiNADOmjm1qM5j8N-e73-1ojanHuaQ/edit?ouid=108913238464406425154#heading=h.j8jdjthbfwfb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=YOQ7-6heywy0p6nABVXwDxIUOBEBMgUIigIgABgFCA&detailLevel=longer&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 28, 2026

## **Steering Committee: Accounts & OptIns - Transcrição**

### **00:00:33**

  

**Thiago Goncalves:** E, Léo, tudo

**Leonardo Cruz:** Че?

**Thiago Goncalves:** bem?

**Cleonice Dos Santos Cavalcante:** Bom dia,

**Leonardo Cruz:** Ка.

**Thiago Goncalves:** Tudo bem?

**Eduardo Costa:** Bom dia,

**Thiago Goncalves:** E aí, tudo

**Washington Da Silva Florentino:** Olá, bom dia,

**Cleonice Dos Santos Cavalcante:** Bom dia, Yeah.

**Washington Da Silva Florentino:** galera.

**Thiago Goncalves:** bem? E aí, Tom? Tudo bem?

**Washington Da Silva Florentino:** Opa, tudo bem, Thiago?

**Carlos Gabriel Sluzala:** Bom dia,

**Eduardo Maçan:** Olá, minha gente.

**Cleonice Dos Santos Cavalcante:** Bom dia, Yeah.

**Eduardo Maçan:** Че?

**Leonardo Cruz:** Ora

**Renato Zannon:** Bom

**Thiago Goncalves:** Bom dia,

**Renato Zannon:** dia.

**Thiago Goncalves:** Zanão.

**Washington Da Silva Florentino:** Opa,

**Thiago Goncalves:** Tudo bem?

**Washington Da Silva Florentino:** bom dia, Zanão.

**Renato Zannon:** Tudo certo.

**Thiago Goncalves:** Já tá quase todo mundo aí. Bora começar então. Falta Aurélio, mas não ver se ele confirmou.

**Eduardo Maçan:** Bora.

**Thiago Goncalves:** Pessoal confirmou.

**Cleonice Dos Santos Cavalcante:** desconfirmados. Só falta na Lu.

  
  

### **00:03:21**

  

**Thiago Goncalves:** Deixa eu dar um ping aqui na você para conseguir entrar.

**Washington Da Silva Florentino:** Es

**Thiago Goncalves:** Boa. Eh, só vou fazer uma introdução aqui bem rápida, tá? Só para colocar também eh quem não participou da discussão na segunda-feira a parte aí. Acho que mais o Edu, algumas pessoas, né? Na segunda, bom, a gente começou a discutir a questão de accounts, personal accounts e upams. Aqui eu Maçan, Nalu, eh, Carol, eh, Aurélian. H, muito para pra gente entender como que a gente resolve alguns problemas que aqui no time de channels a gente tá tendo tanto do ponto de vista de OptIns, por exemplo, quanto também do ponto de vista de cancelamento de contas hoje que se materializa pelo time de, mas que que na realidade tem tem uma necessidade jurídica e afins ali e é um desafio que a gente tem na acredit como um todo, tá? Com isso, a gente a gente combinou do da estrutura de chans aqui, o time de channels começar a puxar essa discussão sobre accounts, opins e afins. Então a gente começou a puxar essa discussão ali no passado por causa do problema de OptIns, especificamente.

  
  

### **00:05:13**

  

**Thiago Goncalves:** Então a gente tava indo para um caminho, uma solução e afins. A gente começou a ter uma discussão e essa discussão ela se ampliou um pouco, eh, e agora ela se ampliou mais por causa de accounts. Então, desde que a gente combinou na segunda, o time aqui com o Léo, a Cléo e o os meninos aqui também, especialistas do time, eles fizeram um pequeno levantamento com o que deu para levantar sobre o tópico agora. Conversou com o jurídico, Léo, conversou com o jurídico, conversou com alguns times, pegou referência de de mercado também. a gente recebeu uma recomendação sobre se basear também no Open Finance como um um dos melhores sistemas aí nacionais que tem sobre essas divisões de accounts, persons e afins. Eh, e aí a ideia aqui na realidade é a gente trazer para vocês o que a gente conseguiu evoluir. Discutimos um pouco aqui também internamente que a gente descobre, conseguiu conversar com o negócio, mas principalmente entender próximos passos pra gente conseguir aprofundar nessas discussões, né? E aí na próxima semana a gente conseguir ver mais maduro também para pra discussão, tá? Então, bom, vou deixar aí, não sei se Cléo ou Léo querem complementar algum ponto, senão podem podem tocar aí.

  
  

### **00:06:47**

  

**Leonardo Cruz:** Acho que da minha parte eu vou passando no material. Você tem algum ponto, CL?

**Cleonice Dos Santos Cavalcante:** Não pode passar.

**Leonardo Cruz:** Boa. Bom, acho que só materializando um pouco do que eu o que eu te trouxe, eh, quais são as grandes dores que a gente tem no momento aqui em Chanels? a a primeira discussão que é a questão do da base unificada de opte,

**Thiago Goncalves:** Ja.

**Leonardo Cruz:** ela surgiu porque no time de parcerias, cada parceiro tem uma regra de se pode ou não contactar o lead. Então, alguns parceiros que são muito importantes, eles têm regras muito duras, como o BTG, o PicPay. E nos últimos meses, pelo menos o BTG e o PicPay, os leads deles receberam comunicações eh indevidas. a gente não podia comunicar os produtos e acabou chegando comunicação. A nossa dor com isso é que a gente tem alguns parceiros como PicPay que concentram muito a originação. Então, toda vez que esse tipo de situação acontecia era um vídeo muito grande, eram semanas até a gente conseguir explicar e e retomar a normalidade da parceria. Então aqui a gente tem um problema de criticidade. Se a gente perde um parceiro como PicPay, a gente perde 40% da originação de parcerias de uma vez.

  
  

### **00:08:02**

  

**Leonardo Cruz:** Então, eh, foi com base nisso que surgiu essa primeira discussão e no meio dessas primeiras discussões, entrou a discussão da exclusão de conta. Hoje a gente tem um fluxo de exclusão de conta no aplicativo. Então, a pessoa tem um botão no perfil onde ela pode clicar e escolhir a conta. Só que o fluxo que é feito hoje, ele não é uma exclusão de conta sistêmica, ele vai para legal e ele entra num fluxo de exclusão de dado de LGPD. O que que isso tá gerando? Só no ano passado foram 26.000 pedidos de exclusão de dados de LGPD. Eh, pode parecer um volume não tão grande, mas no pelo que o time de liga eu trouxe, no contexto de LGPD, é muito crítico, porque é um volume muito alto, acima do normal. E se chega uma auditoria da NPD, é difícil eles conseguirem explicar porque tá tendo tanto pedido de exclusão de conta. Fórum passivo que a gente já tem de exclusão histórica.

**Eduardo Maçan:** M.

**Leonardo Cruz:** Yeah. que a gente ainda tem que armazenar os dados, já são mais de 61.000 pedidos de exclusão de conta. Então, pro time de liga gerenciar isso se tornou um problema muito grande. E aí foi quando a gente começou a tentar estruturar mais ou menos o que que a gente realmente precisa

  
  

### **00:09:12**

  

**Eduardo Maçan:** Ja.

**Leonardo Cruz:** fazer e e os pontos que a gente precisa separar. Hoje, o que que a gente precisa fazer como requito de negócio? A gente tá tá dividindo em três momentos. Isso aqui a gente fez junto com o time de legal. esse desenho do que que a gente precisa fazer, que é eu preciso conseguir desativar o login e isso tem que ser apartado de excluir os dados, todos os dados que a gente tem e também tem que ser apartado do OptIn. Então, o desativar o login, ele só suspende o acesso ao app sem afetar a as outras as outras áreas. O excluir o dado é um direito do titular, é LGPD. Então as pessoas têm o direito sim de pedir para excluir todos os dados que Acreditas tem. Eu não entendi, perdão.

**Thiago Goncalves:** Acho que vazou o áudio

**Leonardo Cruz:** Ah, perdão, desculpa, gente.

**Thiago Goncalves:** só.

**Leonardo Cruz:** Eh, e a gente também tem a necessidade do usuário poder fazer o optout das comunicações, que também tem que ser apartado das outras três. O time de liga, como ti colocou, eles trouxeram que a referência no Brasil para esse tipo de de estruturação seria o Open Finance. lá eles separam cadastro de pessoa, de produto, conta, cartão, cada um tem uma uma API própria.

  
  

### **00:10:32**

  

**Leonardo Cruz:** O consentimento ele fica fora da dessa desses cadastros. Então aqui é um bom exemplo, mas eu já queria trazer um ponto me antecipando, é um ótimo exemplo. Se todo mundo tivesse identificado onde que aqui a gente tem uma barreira, eu vou falar um pouquinho mais no próximo slide, mas eu já queria contextualizar porque a gente tá falando de open finance. Nós temos projetos de inbound. Nem sempre num projeto de inbound a gente pede o CPF. É um cadastro mais curto. A gente pega pílulas de cadastro eh para conseguir evitar que a pessoa tenha que preencher todo um lad pra gente ir gerando entendimento para fazer ofertas mais assertivas. Um exemplo que a gente traz muito é a questão da newsletter. A newslether a gente só pede nome um projeto de calculadora de inbound,

**Thiago Goncalves:** M.

**Leonardo Cruz:** a gente pede nome, e-mail telefone e placa do carro. Esse tipo de de dado hoje a gente não consegue colocar ele para dentro da base da Creditas por conta do CPF e nem para dentro da base do CRM. CRM também precisa do CPF, que é o que eles usam para fazer o identificador dentro da braze. Então, a gente chegou a ter uma base de newsled quase 1 milhão de pessoas cadastradas para receber comunicação via blog da Acreditas, que nunca conseguiram receber uma comunicação porque a gente não conseguia colocar dentro das ferramentas de CRM.

  
  

### **00:11:55**

  

**Leonardo Cruz:** Então isso é uma, tá sendo uma dor muito latente, já é uma dor histórica. histórica, mas acho que aqui acho que é a hora da gente começar a pensar como que a gente resolve esse tipo de questão. E o que que eu consigo observar do cenário atual? A gente tem três grandes situações aqui em Tiênas que têm impactado o nosso dia a dia. Contato depende de pessoa cadastrada. Eu eu me adiantei um pouco no no outro slide, mas foi esse ponto que eu falei. Sem CPF associado, eu não consigo nem levar pro pro ecossistema de growth e nem colocar dentro do ecossistema de creditas, como a gente faz hoje. A gente salva numa base de aquisition, a gente tem uns dados lá, mas eles não conseguem trafegar. Quando a gente precisa fazer isso, a gente tem que exportar a base, encaminhar pros outros times que vão enriquecer a base para depois subir. Então, é sempre um processo aqui eh bem trabalhoso quando a gente precisa utilizar essas bases sem CPF. Cada time mantém sua base. Então, quando a gente tem que contornar, é o que eu tá, o que eu acabei de trazer, a gente criou uma base emquisition para contornar um problema. Comunication contorna da sua própria forma.

  
  

### **00:13:03**

  

**Leonardo Cruz:** Todos os times estão tentando achar uma forma de contornar um problema, mas não é uma forma unificada. A gente tá agora num processo em OptIn, onde a gente tá sentando e discutindo pela primeira vez como channels, uma solução cross, mas eh até então cada um tava tentando resolver da melhor forma, mas em uma forma individual. E hoje o pedido do cliente de exclusão de conta, que é aquele exemplo, ele é tudo ou nada. Ou exclui tudo ou não exclui nada. E é isso que gera aquele passivo que eu comentei no começo, de 61.000 eh exclusões históricas que a gente já tem. Então esse é o cenário dos problemas. O que a gente precisa fazer é separar aquelas três ações e conseguir encontrar uma forma coletiva de resolver esses problemas. Aí o time aqui de de engenharia. Daí, Carlos, acho que vale até você apresentar essa parte porque acho que tem mais contexto técnico. Acho que você consegue falar um pouco melhor.

**Carlos Gabriel Sluzala:** Bom dia, gente. Deixa eu só tomar um golinho de água aqui que meio ruim da garganta. Então, o que que a gente encontrou ali na hora que a gente tava fazendo a descoberta para pra PID de consentimento, né, que seria, né, do prop team?

  
  

### **00:14:23**

  

**Carlos Gabriel Sluzala:** Ah, então ali, né, a causa, né, o contato só pode ser criado dentro de um cadastro de pessoa. Então,

**Thiago Goncalves:** อ

**Carlos Gabriel Sluzala:** eh, a gente tentou fazer uma solução onde a gente colocava em persons, mas isso inviabilizou porque, igual o Léo bem colocou ali, a gente tem esses casos, por exemplo, de newsletter que a gente vai ter um nome, um e-mail e a gente não tem como criar uma pessoa em person sem um CPF. Então, isso inviabiliza muito a gente ter desenvolvido lá. Então, por isso que a gente começou a ir por um caminho de um serviço apartado. E bom, a gente tem algumas evidências de que,

**Thiago Goncalves:** M.

**Carlos Gabriel Sluzala:** né, por exemplo, o campo full name ali de dos registros contém o e-mail. Então isso aí foi nas pesquisas que eu fiz aqui, eu foi preciso criar uma pessoa para guardar um contato. Então isso é muito básico dentro de personals. A gente precisa sempre ter o guarda-chuva ali para daí sim a gente conseguir criar contatos, endereços, documentos para essa pessoa. A gente não consegue criar um contato sem isso ali dentro.

  
  

### **00:15:25**

  

**Carlos Gabriel Sluzala:** E as outras coisas também, as outras coisas, como endereço, documento e tal, não é um problema. o problema tá mais em contato mesmo, então é mais focado nisso aqui. Eh, aí a gente tem alguns problemas que o mesmo meio aparece duas vezes o mesmo cadastro, então ele ele vem com tipos diferentes, comercial e pessoal, então a gente não tem uma chave única de contato. Isso complica também a gente fazer essa relação de consentimento. E o telefone também, a falta de normalização, isso já apareceu em alguns casos aqui, não relacionados só a isso, né? Então a gente tem, a gente consegue cadastrar sem o o mais ali na frente, então aparece muita chave duplicada e um dos pontos é a gente fazer essa normalização também. Léo, quer ir pro próximo? Dei uma passada. Boa. Então, como que é a estrutura hoje, né?

**Thiago Goncalves:** Yes.

**Carlos Gabriel Sluzala:** Eh, a gente tem app, um consultor, uma, tá errado ali, né? Era alf, o Cloud não entendeu ali, né? Mas tudo bem. É alf de autorization.

  
  

### **00:16:28**

  

**Carlos Gabriel Sluzala:** Então a gente passa a fonte obrigatória a Persons, a gente consegue fazer isso com esses três. Acho que não tem um problema muito latente nisso, mas daí o problema começa a aparecer quando a gente não tem, igual eu falei, né, o CPF para vincular e,

**Thiago Goncalves:** Ja.

**Carlos Gabriel Sluzala:** né, aí eu não vou falar por comunication aqui, mas eu coloquei ali eh os pontos que a gente tinha conversado, mas pegando a parte do massa do E aí a parte de OPIN, eh, eh precisaria vincular a pessoa e a gente não consegue fazer isso, né, pelos motivos que eu já passei. Então, a nos desenhos que a gente fez, daí eu vou falar só daí se o Tom quiser falar de communication, mas eh a parte de consentimento,

**Thiago Goncalves:** M.

**Carlos Gabriel Sluzala:** os desenhos que a gente fez foi muito voltado ao identificador ser uma chave natural do contato mesmo, né? a gente focar no contato e não na pessoa. A gente consegue, por evento fazer esse vínculo posterior. Então, a gente entende que se esse contato for adicionado a a uma a um person, a gente consegue, por evento fazer esse vínculo com o consentimento. Mas a chave identificadora para você consultar se alguma coisa,

  
  

### **00:17:45**

  

**Thiago Goncalves:** Ja.

**Carlos Gabriel Sluzala:** se você tem o consentimento de determinado contato,

**Thiago Goncalves:** Так.

**Carlos Gabriel Sluzala:** é o próprio contato e não e não a pessoa vinculada a ele. Então, é, é, é, É esse, é esse grande ponto aí que a gente não conseguiu resolver no primeiro momento e a gente partiu para uma para uma solução apartada de persons. É a o fato do contato ser uma entidade que talvez deveria existir por si só e ela tá atrelada a persons de uma maneira que a gente não consegue fazer uma criação de contato sem criar uma pessoa, daí sem CPF isso inviabiliza. Eu acho que eu dei uma passada meio geral, Léo. Não queria me aprofundar muito.

**Leonardo Cruz:** Bom, mas acho que a aqui era aqui tá tá o contexto do problema que a gente tem mapeado no momento. Então, as dores de negócio são e a gente precisa separar aquelas três ações e que a

**Thiago Goncalves:** อ

**Leonardo Cruz:** gente ainda tem um terceiro ponto que é como que a gente lida com as iniciativas do time de light cycle de inbound, porque hoje a gente tem uma complexidade. Então, na calculadora de auto, por exemplo, era para ser algo simples. dois, três campos, a gente teve que colocar o CPF para que conseguisse esse dado, entrasse na Braise para receber comunicação, para fazer toda uma iniciativa que o CPF a gente sabe que é um campo que derruba a conversão, mas hoje a gente sempre tem que colocar o CPF e isso sempre impacta o resultado das ações de inbounde.

  
  

### **00:19:22**

  

**Leonardo Cruz:** Então a gente tem esses quatro pontos aqui e acho que essa visão do Carlos ajuda a entender um pouco o tamanho do problema. E o que a gente queria agora, eh, é tentar uma uma Ah, desculpa, Zan.

**Thiago Goncalves:** Ja.

**Leonardo Cruz:** Fala aí. Não tinha visto não.

**Renato Zannon:** Não, perdão, nunca não queria te interromper não. Eh, eu eu ia eu ia, na verdade, perguntar e e até comentar, na verdade, a nesse desenho aqui, eh, eu senti falta da gente discutir o papel da Segnet, eh, porque e assim, eu acho que parcialmente o motivo disso é é um pouco o que você tocou agora, Léo, que é a gente identifica o usuário lá na segment/Braz usando o CPF,

**Leonardo Cruz:** Sim.

**Renato Zannon:** mas isso não é um pré-requisito da CDP. Na verdade, eu acho que é isso. A gente transportando uma modelagem que a gente tem interna para segment de forma meio direta, sendo que a segment teria justamente o papel de ajudar a gente a identificar esse caso, não eh do do pré-cadastro ali, sabe? Eh, acho que colocando de outra forma, eh, a gente não vai querer mudar a modelagem de Persons, né? Person tem um papel específico. Não, não tô entrando no ponto de normalização.

  
  

### **00:20:46**

  

**Renato Zannon:** Enfim, isso aí eu acho que concordo mais taticamente, a gente pode rever, mas POS continua sendo uma pessoa identificada pra gente. É, e talvez um pouco das dores que a gente tá relatando aqui sejam justamente porque a gente não tem uma solução pro que vem antes disso e um pipeline eh de como isso que vem antes vira uma person eventualmente. Eu tenho a suspeita aqui que a resposta é a CDP que já tá colocada.

**Thiago Goncalves:** É um bom ponto, Zannon, pra gente aprofundar também ali o papel da CDP dentro da criação do cadastro lá na CDP, quer dizer, um capturador de informações, vamos dizer assim. Não sei qual que é o melhor termo aqui, não necessariamente é um cadastro, mas dentro da CDP a gente cria o usuários antes dele virar um usuário oficial, só que ele vira um usuário identificado lá dentro da CDP somente quando a gente cria uma person aqui, que é a forma que eu consigo vincular os dados que tão internos creditas de quem é aquela pessoa, com os dados que eu tenho lá, informações que eu tenho de toda a jornada dele antes dele fazer um cadastro. Então, lá dentro da segment tudo vira um anonymous ID. Então, ele tem um anonymous ID. Eh, então cada usuário não identificado ali que tem traços semelhantes, ele agrega como anonimus ID.

  
  

### **00:22:17**

  

**Thiago Goncalves:** Mas, por exemplo, se a pessoa deu um contato dela, um telefone, e a gente consegue identificar ela através de um telefone, ela recebe sempre esse mesmo anonimus ID. Eu sempre vou ter essa informação sobre a pessoa. A grande questão realmente é, é esses anônimos IDs que a gente tem na segment são milhares que tem informação de contato. Tem que ver, tá? Só se tem informação de contato, porque não necessou uma decisão um tempo atrás junto com o marketing que informações de blog não iriam para paraa CDP porque era um custo muito alto para para um baixo retorno por causa de pagar por eventos e afins. Aumenta muito o número de de usuário ou monfracker users, né? Mas em tese a gente tem essa informação lá, sim, tem que que validar. Eh, e aí eu acho que o grande ponto é essa informação do Anônimus ID, ela não passa para dentro da Creditas e nem pros sistemas de comunicação e afins, que é como a gente cria essa ponte aqui, né?

**Leonardo Cruz:** Só complementar rapidinho. Essa questão no blog é uma questão importante também, porque aqui é uma coisa que leva a outra. Como a gente não consegue comunicar quem os leades que se cadastram pelo blog, nunca vai fazer sentido a gente conseguir colocar segment para trquar o blog, porque o ganho é muito baixo.

  
  

### **00:23:50**

  

**Leonardo Cruz:** O ganho hoje de blog é a pessoa clicar num banner e fazer um lead. Só que é, como eu comentei, a gente chegou a ter uma base de 1 milhão de pessoas que na migração de webs esporte para seus force, como ninguém comunicava aquela base, esqueceram de migrar essa base. A gente perdeu uma base de mais de 1 milhão de pessoas que tinham se inscrito para receber e-mails da Acreditas conteúdo por conta disso. Então o tipo blog ele acaba sendo sempre prejudicado porque a gente não consegue evoluir por essa questão. Tipo, o que a gente capta no blog é sempre o pré-lead, que a gente chamava aqui, né? Então, acho que isso é um ponto legal mesmo pra gente pensar.

**Thiago Goncalves:** Ô, ô, Maçan, só perdão só para emendar nesse ponto aqui do do Léo bem rápido. Ô, Léo, eu só tenho uma dúvida, tá? Porque em tese tudo que é capturado no blog, eu não sei se é exatamente o blog, tá? Mas tem lá Market Cloud, não tem? Eh, e se eu não me engano, pelo que eu conversei com o Felipe, eles fazem um gerenciamento de OPTIN dessa dessa parte antes de virar um cadastro aqui, sabe?

  
  

### **00:24:52**

  

**Thiago Goncalves:** Fiquei com um pouco de dúvida se a gente não consegue de fato comunicar para essas pessoas que fazem que ainda não viraram lead pra gente aqui oficialmente, sabe? ou se, na verdade, a gente tem uma perca do do link entre aquele cliente quando ele tava só lá no blog, afim, sabe? eh com o cliente que fez um um lead,

**Leonardo Cruz:** a hoje só reagindo hoje,

**Thiago Goncalves:** mas essa

**Leonardo Cruz:** como é que a gente faz? a gente exporta a base do do Market Cloud e leva pro time do Vinícius Gomes. E aí eles fazem uma tratativa nisso para tentar incluir na Brazy. Mas qual que é a tratativa? Eles tentam achar os o e-mail eh e encontrar um MATE dentro da base Creditas e quando acha o restante dos dados com o CPF, aí eles trazem pra base. E daí a gente sempre acaba perdendo porque tem gente que ainda não fez um lead ou algum cadastro com CPF. Então a gente sempre tem essa perda. Então isso já é um já é um problema meio que histórico assim. E como é difícil fazer esse processo, eles não fazem com tanta frequência. Então a gente sempre quando precisa de algo nessa linha é uma coisa que a gente tem que azeitar antes, tipo, olha, a gente vai precisar que vocês subam na brace para fazer comunicação.

  
  

### **00:26:06**

  

**Leonardo Cruz:** Então, é sempre um processinho um pouquinho mais lento e demorado,

**Thiago Goncalves:** Perfecto.

**Leonardo Cruz:** mas tem um jeito de fazer,

**Eduardo Maçan:** Meu meu ponto é, eu acho que olhando pelo processo natural em que uma pessoa começa a interagir sem dar dados pra gente, sem se identificar e ela vai eh gradativamente fazendo isso e a partir do momento ela vira a chave e entrega ali, sei lá, um CPF, alguma coisa. Mas me parece que o o caminho mais natural seria a gente partir desse dessa identificação de ID anônimo que que a gente já tem. Não gosto muito da ideia da gente amarrar isso a uma alguma coisa externa que vem de um fornecedor, mas talvez a gente tomando o cuidado de abstrair um pouquinho esse ID para trazer ele para dentro, a Gente, come começa a estruturar uma coisa um pouquinho mais robusta, né? A gente começa com os IDs anônimos. a partir do momento em que a gente tem um ID anônimo eh atrelado a uma pessoa, ele passa a ser ali uma maneira de chegar a pessoa e me parece o o caminho pra gente não acabar perdendo informações na hora que a gente troca e a gente poder depois conectar com person de uma maneira mais robusta e gerenciar a partir de lá também, né? Então, não sei, eu chutaria que esse caminho seria um bom fio da meada pra gente começar a puxar daqui.

  
  

### **00:27:41**

  

**Thiago Goncalves:** É, para essa parte de cadastro, eu eu confesso que também acho que é interessante. Tem só que sentar junto com o Fabrício entender um pouco melhor como é que é essa parte lá dentro da segment. Inclusive, eu acho que a gente traz esse cad esse esse esse dado assim, eu não confesso que eu não lembro agora. a arquitetura aqui todos os componentes, mas

**Renato Zannon:** de todo jeito, mesmo que a gente traga do ponto de vista mais analítico, né, não transacional. A gente não tem isso relacionado em person, por

**Thiago Goncalves:** Ah, não, perfeito, perfeito. Não tem, cara, como é que é o nome?

**Renato Zannon:** exemplo.

**Thiago Goncalves:** Como é que é o nome da mediator? Eu não sei porque eu lembro que tem algum link lá com com a med, lembra da mediator?

**Renato Zannon:** Mediator é o nome antigo do Arv.

**Eduardo Costa:** É,

**Thiago Goncalves:** Mediator.

**Eduardo Costa:** e hoje ainda é o nome do banco de dados de aquisition, então ficou esse risquício aí. Aquisition.

**Thiago Goncalves:** Eu eu não sei por eu lembro que tem alguma relação com mediator, mas eu confesso que eu não ia lembrar, eu não lembro exatamente o que que é.

  
  

### **00:28:42**

  

**Thiago Goncalves:** Mas mas acho que aqui a gente precisa ali, Cléo e Léo e Carlos, sentar junto com o o Fabrício para para entender um pouco melhor, o Fabrício de de data Platform lá, tá? Aí ele tem no detalhe, ele manja bastante de de todo esse

**Renato Zannon:** Bom,

**Thiago Goncalves:** ecossistema.

**Renato Zannon:** eu ia juntar essa discussão que eu que eu quis levantar sobre a segment com um outro ponto que agora eu não lembro estava na apentação se o Léo só mencionou, eh, o Carlos só mencionou, mas é o fato da unicidade do contato. Eh, isso é uma dor no sentido de a gente não achou bem como fazer isso ainda, tá? Porque pers não não enforce unicidade. Eh, já individuals lá no authentication, sim. Eh, e no momento em que a gente tenta fazer essa unicidade, a gente tem problema, tá? Porque o nosso cliente ele reusa principalmente email entre pessoas diferentes. Então eu tenho, eu vou fazer um pedido de empréstimo para mim, depois vou fazer um pedido de empréstimo paraa minha mãe e eu quero que os dois, eu quero reusar esse e-mail entre esses cadastros diferentes, tá? Nosso cliente tenta fazer isso. nosso cliente apanha ao tentar fazer isso, porque a gente tem eh essa unicidade enforçada em algumas camadas, tá?

  
  

### **00:30:08**

  

**Renato Zannon:** Eh, e eu acho que a gente tem um exemplo bom lá na camada da individuals sobre como isso não funciona na prática, tá? a gente tem ali uma taxa eh aí então talvez meio corrija com os dados mais atualizados, mas a gente tem uma taxa ali de uns 5% de cadastros que nunca entram na individual porque eles são completamente inconsistentes entre si do tipo, eh, tem uma lógica ali de resolução de identidade, né? Quand eu, por exemplo, eu tenho um indivíduo já cadastrado pro pro TI e aí eu usa thiago@creditas, o e-mail, o telefone e tal, a gente, eu quero enviar um e-mail para Thiago@acreditas, a individual faz o lookap e descobre quem que é o o cadastro relacionado a esse esse contato. Tem alguns casos que a gente não consegue resolver outros cadastros, né? Porque chega um um segundo cadastro que tem @acreditas, só que o telefone é o telefone de outra pessoa. Então eu tenho uma um conflito entre três cadastros diferentes. Porque as pessoas fazem essa maluquícia assim de de misturar esses contatos. e tem uma questão de modelagem ali eh na indivíduo que assume que esse contato seria único. Eh, eu eu tô comentando isso porque eu vejo que parcialmente, pelo menos como a a CDP se propõe a resolver isso por aquela questão de resolução de identidade, né?

  
  

### **00:31:44**

  

**Renato Zannon:** Então, talvez a gente esteja tentando um pouco reinventar a roda ao tentar forçar essa unicidade, eh, e seria melhor usar uma solução de mercado que faz isso, ou pelo menos, sei lá, ter um algoritmo explícito para essa resolução de identidade, eh, sem que seja forçado a nível de linha de bancos de dados ali, porque isso, pelo menos pro nosso case, parece talvez um pouco simplista.

**Thiago Goncalves:** É, eu não vejo como a gente consegue fazer isso de uma maneira eficiente, olhando do lado transacional. Eh, por quê? Eh, não, acho que independente de ser transacional, não. O que que eu tô querendo dizer? Muitas vezes pra gente conseguir confirmar eh aquela pessoa e afins, a gente precisa de diversas informações que estão descentralizadas sobre ela, traços de comportamento e alguns algoritmos específicos que vão ficar rodando ali para tentar eh identificar qual é o melhor contato para aquela pessoa e afins e tudo mais. Tô falando isso porque esse é um dos pontos lá que em tese a gente trabalhou. trabalhou bastante no MDM e mesmo assim a gente tem problemas também. Eh, por isso que a gente tem quarentena, tem um monte de cenário lá, eh, que eu nem acho que é o caminho.

  
  

### **00:33:13**

  

**Thiago Goncalves:** Bom, acho que é um, sei lá, a gente deve resolver 90% dos casos, talvez, mas tem muito caso que, de fato, a gente não consegue resolver pela natureza do dos problemas, igual o Z não comentou, assim, sabe? Então eu acho que como essa informação também tá lá na CDP, eu concordo com vocês ou não, talvez a gente precise dar uma olhada melhor ali para ter mais sinergia, porque parte disso pode ser resolvido ou já foi resolvido lá, não cenário ideal, sabe? Com certeza. E esse é um problema comum, tá? Tava conversando com o time de marketing semana passada sobre isso, porque eles trouxeram esse ponto. Ah, isso daqui eu e aí a gente falou:"Gente, como é que a gente resolve isso?" Porque isso é um problema. Eh, e a primeira coisa que eu pedi para eles, na verdade, foi até um indicador. Falei, gente, mas quão bom, quão ruim a gente tá? Como é que a gente consegue saber disso? Sabe porque acho que a gente não consegue nem perseguir muito aqui esse ponto. Mas esse esse também é um ponto bom para ver junto com aí esse aí, Cléo, Carlos.

  
  

### **00:34:15**

  

**Thiago Goncalves:** Então, também dá pra gente conversar com o Fabrício, tá? T ver se também tem um pouco de contexto para ver Sì.

**Washington Da Silva Florentino:** É, eu eu acredito que esse ponto da unicidade vai ser um problema difícil de contornar ali no no 100% dos casos mesmo. É, mas eu acredito que ele é muito mais escalado ali, porque a gente não tem uma réplica ali, uma replicação justamente da eh de uma ferramenta que o Carlos ele implementou na parte de OPTIN, que é a confirmação de de posse daquele contato. se a gente tivesse uma confirmação de posse de contato, eh, no caso de duplicidade ali, tipo, um uma um identificador de um de um contato tivesse indicando para duas pessoas, a gente poderia pelo menos eh direcionar de forma mais fácil pro pro contato que é dono daquele contato mesmo. A gente não iria transferir isso. Eh, ainda eu eu sei que não ficaria 100%, não cobriria todos os casos, mas facilitaria pelo menos a gente a olhar pro contato e saber para quem a gente tem deveria enviar uma comunicação ou então eh definir que aquele contato é aquele e-mail é do Thiago mesmo, ou então ele eh porque ele vai tá confirmado para ele mesmo.

  
  

### **00:35:37**

  

**Washington Da Silva Florentino:** E eu acho que a gente poderia pensar mais na forma de replicar essa essa posse para todas as bases antes de tentar resolver tudo. Eu acho que a resolução vai ser bem difícil para esse ponto.

**Cleonice Dos Santos Cavalcante:** E do lado do negócio faz sentido?

**Thiago Goncalves:** Yeah.

**Cleonice Dos Santos Cavalcante:** a gente permitir que pessoas diferentes utilizem o mesmo e-mail no momento do cadastro, faz sentido que a gente permita ou a gente deveria lá no início validar e fazer como algumas empresas fazem. Já existe um cadastro utilizando esse contato ou eu não sei, talvez teria que pensar do lado de negócio a implicação que isso teria. Tá, só tem um telefone, só tem porque talvez a gente devesse bloquear lá no cadastro. A gente não vai resolver o passado, mas resolveria daqui pra frente. Só não sei se faz sentido pro negócio isso ou a gente acabaria se prejudicando de alguma forma. M.

**Renato Zannon:** Só eu eu ia até comentar outra coisa, mas respondendo respondendo a Cléu, a gente já faz isso, tá? Quando o cliente se cadastra, eh, a parte de autenticação ela obriga que um determinado e-mail, determinado telefone seja associado só com a pessoa.

  
  

### **00:36:58**

  

**Renato Zannon:** Então, você não consegue fazer um cadastro do zero usando um e-mail existente. Tem umas asterísticas aqui, algumas ficções do ponto de vista do cliente, mas assim, no limite isso é enforçado ali. Eh, eu acho que o que o ponto principal é principalmente em casos e empréstimos que envolvem múltiplas pessoas, né, o caso de tem garantidor e tal, o que acontece é que às vezes surgem outros outras pessoas associadas àquele empréstimo no decorrer do ciclo de vida. Essas pessoas precisam ter cadastros individuais também, porque a gente, né, por modelo a gente não não obriga a unicidade e isso vai gerar dor de cabeça de de unificação depois.

**Thiago Goncalves:** Ja.

**Renato Zannon:** Porque a gente não tem esse enforcement de que o cadastro é único em todas as camadas. Por exemplo, você vai lá no core, você vai criar um o segundo form lá do do do garantidor, ele não vai dizer que o garantidor é obrigado a ter um e-mail diferente. Você pode colocar o mesmo e-mail do do principal, por exemplo, e aí isso vai dar problema quando a gente for unificar isso lá no indivíduo ou no background. Eh, então tem tem outros outros pontos de entrada de informação que não garantem essa coesão.

**Leonardo Cruz:** E eu ia falar, eu ia falar bem na linha do Zanon e só quantificando, acho para, pra gente ter clareza que hoje a gente já barra, só para vocês terem noção do volume, semana passada, considerando todos os produtos aqui em Exition,

  
  

### **00:38:29**

  

**Leonardo Cruz:** foram 535 leads que a gente barrou a criação por causa de duplicidade de meio. Então eu tenho até o número bem, porque eu tô discutindo isso com o time. Foram 417 leades de alto fim, 63 de home fim e 19 de alto fim. Então a gente já faz essa trava assim, a pessoa não consegue criar.

**Thiago Goncalves:** อ

**Leonardo Cruz:** Só aqui só deixando claro que a gente tem um problema, a gente não avisa pra pessoa porque que ela não conseguiu criar. Então aqui a gente tá discutindo como que a gente lida para deixar essa experiência mais clara pro usuário, porque hoje ele simplesmente no terceiro step não consegue criar. Então, a gente tá trabalhando para tentar diminuir o atrito aqui.

**Ana Lucia:** Posso vou passar aqui, Dan rapidinho,

**Thiago Goncalves:** M.

**Ana Lucia:** só para complementar esse ponto do Léo. Eu acho que tem que revisitar Léo. Eh, a gente tava até comentando lá em estruturação e reestruturação um pouco desse fluxo, né, do que a gente chegou a comentar. Mas eu acho assim, se a gente detecta que aquele contato é um contato já existente, a gente não deveria impedir a pessoa de fazer uma simulação, que é aquele problema que a gente tem, que hoje a gente amarra o cadastro na simulação.

  
  

### **00:39:42**

  

**Ana Lucia:** Se a pessoa quiser só simular, tá tudo bem. ela usar um contato que já existe, é que hoje a gente tem algumas amarras, mas uma outra possibilidade é, se eu sei que aquele contato já existe, ao invés de eu dar um erro pro cliente, eu redireciono ele para um fluxo de top, né? Então acho que tem algumas possibilidades tanto de a gente entender que até o momento da proposta tanto meio que tanto faz, a gente tá fazendo uma prospecção só, né? E também a partir de um determinado momento, se a gente vê que o cliente já tá cadastrado, redirecionar para um fluxo de top.

**Leonardo Cruz:** Não, me perdoa só passar na sua frente. Faz faz todo sentido, né, Luô? Era mais ou menos nessa linha que eu tava discutindo com o time, mas a gente ainda tava ontem a gente conseguiu encontrar o melhor jeito de levantar o problema. Daí por isso que eu eu sabia já o volume exato de de impacto que a duplicidade traz. Mas é um ótimo ponto. Eu vou eu vou levar isso pro time. A gente vai continuar a discussão.

**Renato Zannon:** Pô, eu eu eu até teria o que contribuir nessa discussão aqui, mas eu queria dar uma uma redirecionada aqui na conversa,

**Thiago Goncalves:** Угу.

**Renato Zannon:** porque a gente começou a discutir unicidade, eh, mas eu tenho a impressão de que a unicidade não é necessária pro tema que a gente se propôs aqui, eh, que é o tema de gestão de de consentimento.

  
  

### **00:41:11**

  

**Renato Zannon:** Eh, o que a gente não pode é partir da premissa da unicidade para resolver o consentimento. Então, a chave do meu consentimento não pode ser o ed de pers, certo? Eu tenho que permitir eh ou pelo menos considerar na modelagem que um determinado contato, independente de quem que é dono daquele contato, pode dar consentimento ou não.

**Eduardo Maçan:** e depois em algum momento ele vai ser atribuído a um Person,

**Renato Zannon:** ou pelo

**Eduardo Maçan:** mas ele pode existir independente disso, né? M.

**Renato Zannon:** é, e não só isso, o fato da gente não ter unicidade pode significar que aquele contato ele está considerado em mais de uma pessoa. É, então, pegando pegando um exemplo que acho que é mais direto, é o caso do do garantidor de home, assim, é o garantidor, enfim, o o cônjuge de home, que é, cara, eu coloquei lá o segundo o o e-mail igual para segunda pessoa, sabe? Eh, então, desde que a gente não parte da premissa da unicidade, eu acho que a gente consegue tratar do team independente dela.

**Carlos Gabriel Sluzala:** Só comentando esse ponto ou não, a gente eh a gente foi dado as discussões que a gente teve no grupo, a gente foi por um caminho, por esse caminho mesmo.

  
  

### **00:42:27**

  

**Carlos Gabriel Sluzala:** E tanto que o identificador é a chave natural, então a gente considera o tipo que é esse contato e o cont e o valor do contato em si, né? Então ele muito semelhante ao que é em persons, né? A gente tem a lista de contatos lá baseado se é um telefone e o valor desse telefone. E a única o único ponto que daí entra ali é a normalização, né? Pra gente conseguir conversar entre sistemes temas, é importante que ele esteja normalizado. Aí a gente tem algumas, a gente pode ter uma biblioteca, por exemplo, para para ter essa normalização de de contato e e garantir que todo mundo vai conversar do mesmo jeito. E com o tempo entra essa questão dos bindies. Daí a gente pode associar o identificador de persons e e a esse contato, mas ele é muito voltado para eh a gente tem uma evidência daquele consentimento,

**Thiago Goncalves:** Ja.

**Carlos Gabriel Sluzala:** então pode ser um termo aceito, a gente vai ter a data que aquele consentimento foi dado e também ali a a parte de produto também. Então você vai perguntar pro, você nunca vai perguntar dado esse person ID, eu posso não. Dado esse contato aqui e eu quero contatar ele por causa disso, disso, disso.

  
  

### **00:43:35**

  

**Carlos Gabriel Sluzala:** Eu posso ou não posso? Então vai ter uma lista de consentimento, pode ter várias, pode ser de e igual você colocou ali, pode ser de várias várias pessoas diferentes, né? Usou o contato em outro lugar e deu consentimento. Então, baseado nisso, a gente devolve se pode ou não contatar. Nunca nunca vai precisar ser atrelado a uma pessoa. Eu acho que esse caminho a gente já foi por um lado legal. O ponto é só essa. A gente nunca considerou unicidade,

**Thiago Goncalves:** Так.

**Carlos Gabriel Sluzala:** então a gente nunca considera que só pode ter um deles, não tem esse tipo de bloqueio. Mas eu acho que é só talvez a refinar melhor essa parte como que essa PI vai se comportar em casos de consentimento que às vezes eu dei um consentimento baseado de outra pessoa. Então, eu usei a minha esposa aqui para fazer um empréstimo, coloquei o e-mail dela. Meu consentimento, será que vale para para isso? sabe? É, é mais esses cases, mas a gente já tá, acho que num caminho mais ou menos pelo que você falou ali.

  
  

### **00:44:37**

  

**Carlos Gabriel Sluzala:** Yeah.

**Eduardo Maçan:** Ah, o meu comentário era só essa futuro vínculo de persons,

**Thiago Goncalves:** Так.

**Eduardo Maçan:** porque isso é importante, porque assim, pro altoviço, uma vez eu eu passei a ser identificado e tive meus contatos agrupados e atribuídos a mim. Se eu quiser mudar alguma permissão, eu vou fazer isso a partir da minha identificação de persons, etc. eu vou poder fazer essa alteração. Então assim, eh, é importante que a gente cuide dessa ligação para esses consentimentos não ficarem voando ali, né, sem uma eh como é que eu volto neles e depois e altero ou como é que a gente de repente para exercer uma base legal, a gente, sei lá, se resguarda que eu posso mandar um determinado e-mail para Eduardo Maçã, mesmo que sabe, a gente precisa ter essa esse vínculo bem forte depois. Eu acho que a gente vai meio que ser obrigado a a seguir um caminho de ir recolhendo, recolhendo, recolhendo, agrupando ao redor de uma identidade ainda anônima. Muitas vezes quando a gente identificar que, opa, esse contato é a mesma pessoa por trás desse contato. E aí a partir do momento que a gente se identifica,

**Thiago Goncalves:** Так.

  
  

### **00:45:43**

  

**Eduardo Maçan:** a gente vai ter que de alguma maneira link com esse agrupado de contatos aqui para ela também poder gerenciar, olhando assim num grandes blocos, uma história de como isso aconteceria, né?

**Renato Zannon:** Perfeito.

**Eduardo Maçan:** Por isso que eu acho

**Renato Zannon:** E eu ia falar inclusive no no caso da revogação também, né, do do consentimento, que é todo ponto, né, para você poder fazer optout. Eh, você não vai querer fazer optout em que o cliente tem que falar:"Olha, o e-mail tal, estou fazendo o optout do eh do da do consentimento, não é, cara? Eu quero que vocês não falem mais comigo, só que aí a gente tem que ter uma definição do que falar com aquela pessoa significa, né? E aí você tem que ter os contatos associados. Eh, é uma modelagem um pouco mais crítica, tá? Porque não é nem um nem outro. Eh, é é quase um many to mani, talvez, né? Eh, mas eu acho que a gente tem que pensar para tem que ter os dois usicas em mente, eh, para conseguir fazer uma modelagem que vá não vá ter um case muito,

**Thiago Goncalves:** Ah.

**Renato Zannon:** eh, específico também, né? eh, do tipo serve única e exclusivamente para esse cenário aqui.

  
  

### **00:47:00**

  

**Renato Zannon:** Eu acho que o ponto do Massan de no limite pensar é uma questão de gestão de preferências, né, de contato, enfim, eh tá tá ali próximo também, né, de você do cliente poder falar qual que é o telefone que ele eh que ele prefere ser contatado ou falar:"Eu não quero ser contatado por telefone". A gente tem que pensar como essas coisas conversam, por mais que não seja tudo no mesmo serviço.

**Thiago Goncalves:** Eh, agora a gente focou nessa discussão aqui. Eu acho que a discussão principal, uma das discussões principais que é a count, a gente não conseguiu aprofundar tanto, né? Eh, embora tenha um pouco de de relação aqui, mas acho que o o meu ponto até sobre accounts é que, de fato, a gente teve um pouco de dificuldade de como a gente vai aprofundar esse tema e Yeah. Um do do dos pedidos até era um apoio de vocês pra gente ver quem que a gente consegue conversar, pra gente aprofundar esse tema na próxima semana, sabe? Fazer algumas reuniões e afins. Inclusive entender aqui também que problemas de fato accounts resolve agora e se é o momento da gente focar nisso depois dessa discussão um pouco mais aprofundado, sabe?

**Eduardo Maçan:** Eu acho que é natural que a gente

  
  

### **00:48:23**

  

**Thiago Goncalves:** Eh,

**Eduardo Maçan:** tenha um problema de curtíssimo prazo que tá urgente, que a gente comece por ele, né? Por isso que a gente acho que falou um pouco mais sobre essa,

**Thiago Goncalves:** tem não. Com certeza. Com

**Eduardo Maçan:** mas a accounts acho que tem algumas outras questões.

**Thiago Goncalves:** certeza.

**Eduardo Maçan:** A gente tá tá tá com o contexto dentro do de Cor Componics, né?

**Thiago Goncalves:** Uhum.

**Eduardo Maçan:** e só que ele tá no momento disperiorizado por uma série de de questões internas ali. A gente nem tem um time dedicado neste momento. A ideia eu acho que é a gente começar essas discussões, eh, olhar pr pra duplicação de ou pra sobreposição de responsabilidades que a gente tem em accounts e aí já começar a trazer essa discussão pro time que a gente vai refundar ali para cuidar disso, né? Porque uma das coisas que sempre fica na minha cabeça é essa sobreposição de responsabilidade entre IAM, né? olhar o nosso usuário interno e o usuário, o nosso cliente final, usuário externo, que para mim são duas coisas com ciclos de vida, com necessidades completamente diferentes e estão no mesmo lugar. Então acho que tem uma discussão ali depois de estrutura organizacional também, além de responsabilidades pra gente pra gente discutir.

  
  

### **00:49:48**

  

**Thiago Goncalves:** อ

**Cleonice Dos Santos Cavalcante:** Acho que o ponto mais eh imediato relacionado ao team, a gente já tá eh praticamente resolvido, né? O Carlos já trabalhou nesse tema, o Tom também. Eu não sei se vocês conseguiram marcar um papo com o Zanon hoje para para poder apresentar e validar eh a solução. Então, a gente já tá perto de chegar eh a uma solução. E eu acho que a questão do optim é a discussão que a gente vai ter de OptIn na semana que vem, acho que é para avaliar se a solução que a gente tem imediata, ela vai atender depois que a gente avaliar accounts, persons, né, se ela vai continuar atendendo. Mas é uma discussão mais para frente. Agora a gente tem que olhar mesmo a estrutura que a gente tem hoje de accounts. Eu ainda vejo um problema de modelagem ali em Persons. Acho que contato deveria estar fora, né? E e a gente conseguir relacionar ali com Person. Eh, até porque conversando com os STFs aqui, eu percebi que sempre tem um que contornar algo, fazer um contorno por fora para conseguir se adequar à forma que Person está modelada.

  
  

### **00:51:06**

  

**Cleonice Dos Santos Cavalcante:** Então isso para mim é um problema. Se a gente tem que ficar fazendo contorno para poder utilizar, talvez a gente tenha que olhar pra modelagem como um todo e entender qual seria a modelagem que atenderia a maioria dos casos, né? Então acho que tem uma discussão aqui que a gente precisa aprofundar. E aí queria deixar aqui como os próximos passos o o time aqui de STF de Channels, puxar o Zanon, eh chamar o Fabrício também, né, pra gente falar de segment, entender quais são as outras pessoas, talvez do time do Maçã que poderiam colaborar com a gente ali, que já tem um pouco mais de contexto desse tema, que poderiam colaborar com a gente pra gente tentar entender, aprofundar aí qual a solução que a gente pode apresentar.

**Ana Lucia:** Eu entrei atrasadíssima e não vou pedir para darmos vários passos para trás, mas é só uma dúvida. A gente chegou num consenso se vamos separar a persono? M.

**Thiago Goncalves:** já que você já que você tocou nesse tema, eh, essa era uma pergunta que eu ia fazer.

**Eduardo Maçan:** A

**Thiago Goncalves:** Eh, acho que assim, a gente buscando aqui com um pouco de refinamento que a gente conseguiu fazer, mas buscando referências de mercado, né, eh, e boas práticas, o que a gente percebe, vocês me complementam aqui, é que tem uma separação das três entidades, op team, accounts e person, né?

  
  

### **00:52:43**

  

**Thiago Goncalves:** eh, que de alguma maneira elas se relacionam, mas não necessariamente são a mesma coisa. Então, mas eu não sei se a gente acho que a gente não tem um consenso, porque na verdade a gente não discutiu isso na na minha visão, essa separação ou não e afins, né? Eh, e aí, inclusive na próxima semana, talvez além da do aprofundamento que a gente vai fazer de optim validar e afins, eu acho que uma coisa que seria importante seria a gente tentar separar o que que seria person, o que que seria counts. E aí, optim para mim é meio óbvio, mas qual era a diferença e a relação entre persons pra gente entender se a gente tem essa mesma visão, sabe? Todo mundo

**Ana Lucia:** É, e quando a gente fala de optim, deixa bem explícito qual optim de marketing, optim, porque hoje a gente tem muitos optins jornadas.

**Thiago Goncalves:** aqui.

**Ana Lucia:** Tem OPTIN de consulta no Bassen, tem OPTIN de cartão de crédito. E eu lembro que num passado, não sei se ainda tá assim ou não, a gente chamava tudo isso de OP, meio que colocava no mesmo bolo. Eu acho que até em Aquisition a gente chegou a ter alguma estrutura que salva o optins, mas como um todo.

  
  

### **00:53:59**

  

**Ana Lucia:** Ne. sei se deveria ficar em acquisition, porque nem todos esses optins relação com a entrada do cliente, com a criação do lead. Às vezes isso pode acontecer mais pro decorrer da jornada. Então, eh, talvez até nomear esse optim sobre quais, que tipo de optin, né, dentro da conversa aqui.

**Thiago Goncalves:** Eh, eh,

**Renato Zannon:** M.

**Thiago Goncalves:** desculpa de novo, perdão, só, mas esse é um ponto bom, tá, sobre o optin, talvez de aprofundar um pouco do ponto de vista aqui de refinamento. Eh, quando eu penso em base unificado de optim, eu penso todos optins. Não, não necessariamente isso é verdade do que a gente tá se propondo a resolver e talvez nem seja a melhor solução. Então, é até bom clarificar esse tema aqui, se a pretensão é opins de comunicação e afins aqui de centralizar, opins do produto. Eh, é um ponto bom. É um ponto bom.

**Renato Zannon:** Eh, eu eu só reagir nesse último ponto.

**Thiago Goncalves:** Eu

**Renato Zannon:** Eu minha impressão inicial é que juntar aceite de políticas eh e consultas e coisas do tipo com comunicação para mim é um pouco estranho. Eu eu deixaria separado, mas acho que a gente pode afunilar depois e discutir isso melhor, sem problema.

  
  

### **00:55:15**

  

**Thiago Goncalves:** só tenho uma dúvida aqui que me parece que a forma que a gente estrutura os nossos contratos, quando a pessoa dá um optim, ela dá optim de tudo. pelo que eu e o Léo tava até conversando, mas eu não tenho tanta certeza assim se não é casos

**Ana Lucia:** Depende, tem casos e casas.

**Thiago Goncalves:** de casos

**Ana Lucia:** Bassenha e data prév. Sim, eu acho que tá no mesmo, mas a gente a gente tá colocando agora optin de cartão, tem o team do seguro do empréstimo que é oferecista, que o cliente pode tirar inclusive e tá separado. Depende, tá? Tem alguns que sim, outros não.

**Renato Zannon:** É,

**Eduardo Maçan:** Eh Так.

**Renato Zannon:** eu acho que o requisito em cima desses temas são diferentes, né, do do ponto de vista de aceite contratual, enfim, é o requisito é muito maior de de auditoria, tá? Eh, eu ia só comentar sobre o ponto de accounts. Eh, acho que, enfim, eu levantei a mão até antes do Charley comentarem no chat, mas account já é separado, tá? Eh, a gente já existe accounts, já existe em person, são coisas relacionadas, mas diferentes. Eh, o que a gente pode rever é a modelagem aí se a gente mudaria alguma coisa entre as coisas.

  
  

### **00:56:21**

  

**Renato Zannon:** Eh, mas isso a gente já tem essa separação, tá? Só inclusive os dois chamam tem sistemas de ser persos.

**Eduardo Maçan:** É, eu ia comentar que para mim são separadas e e tem que ser mesmo, porque uma coisa é a identificação e outra coisa é a sessão do usuário, tipo tudo aquilo que tá atrelado eh primeiro como ele se identifica, né? depois como a gente mantém eh o registro e dele identificado ali e como é que a gente faz. E aí entram questões tipo single signon, entre app e web, entra um monte de de coisas nessa questão da sessão. A outra coisa são os atributos desse usuário e a outra são os optins. Para mim são assuntos separados e mesmo nos opetins a gente já viu aqui, a gente tem níveis diferentes de necessidade, né? Um que tá atrelado a alguma coisa eh mais contratual, outro que é, sei lá, o aceite implícito da política de privacidade, sabe? Isso também tem um optin que é necessário coletar quando a gente cria uma conta. Então assim, talvez a gente consiga aproveitar a modelagem e os sistemas para para armazenar diferentes tipos de optins. Sim, mas eu acho que a gente tem que separar em níveis de requisito.

  
  

### **00:57:40**

  

**Eduardo Maçan:** Eh, a gente tem que olhar muito bem para que tipo de optin a gente tá falando. Como eu disse na Lu, acho que aqui a gente tava começando pelos optins de comunicação, né, e de comunicação mais geral, não aquele necessariamente comunicação de eh sua parcela tá em atraso, né?

**Ana Lucia:** é marketing, né? Não é transacional,

**Eduardo Maçan:** Exatamente.

**Ana Lucia:** relacional.

**Thiago Goncalves:** Sim, sim. Acho que aqui então só pra gente, só pra gente dar combinar próximos passos aqui e ver se todo mundo tá alinhado. Vamos, vamos aprofundar aqui. O time já tá aprofundando. Vamos aprofundar na validação dessa solução do optin que a gente tá tá conversando. Inclusive, a solução já tá na cara do gol, ela tá praticamente pronta. O que a gente quer garantir aqui só é se a gente coloca essa solução no ar, a gente vai tá fazendo algo muito diferente que a gente vai ter que refazer totalmente lá no no futuro e e a gente chegar num alinhamento, pô, como já é um negócio que tá praticamente pronto, a gente resolve um problema, nasce como um débito técnico, depois a gente resolve.

  
  

### **00:58:47**

  

**Thiago Goncalves:** Beleza? Então a gente fazer esse aprofundamento e essa avaliação. E aí na semana que vem no Aí Maçã pode jogar sua reunião paraa próxima sexta de novo. Eh, a gente fazer mais esse papo aqui para ter aí 30 minutos focado no OptIn e 30 minutos pra gente entender eh a diferença de persons e accounts. eh quais são ali as relações, que que seria a diferença de uma ou outra. Tentar dar uma aprofundada nesse tema de entre persons e accounts. E aí a gente e desativação de conta, porque persons e accounts tem relação com a desativação de conta, né? A gente tem até uma solução aqui, um caminho proposto pelo pelo Léo e pelo time que a gente consegue resolver isso de maneira não ideal com o que a gente já tem hoje, mas de maneira ideal a gente teria que ter essa discussão mais aprofundada sobre persons e accounts. Aí a gente consegue talvez aqui pelo menos direcionar para onde que a gente vai nesses tópicos. Faz sentido?

**Renato Zannon:** Só eu eu acho Enfim, eu só ia perguntar se do ponto de vista de comportamento a gente já tem clareza o que que a gente quer com a desativação de conta de comportamento desejado.

  
  

### **01:00:09**

  

**Renato Zannon:** Digo, do ponto de vista do usuário, eu apertei um botão, eh, tem alguma restrição para apertar esse botão? Todo mundo pode. Eh, se tem, se eu tenho como rever isso, se eu tenho, eh, se isso implica num OPT de comunicação, quais comunicações, enfim. Yeah.

**Leonardo Cruz:** Eu tenho esse fluxo desenhado mesmo na nessa nesse fluxograma. Então a pessoa clica no excluir conta, o que que tenta fazer primeiro? O que quais são os guard rails para ele não conseguir? Eu já tenho esse fluxo desenhado, ano, mas eu acho que a gente pode rever isso. Eh, óbvio, aqui foi uma um desenho inicial e não tinha todo esse quórum aqui qualificado para para fazer a essa primeira versão. Daí eu compartilho com você e daí a gente começa a entender se ele faz sentido, se essa é a melhor dinâmica, tá? M.

**Thiago Goncalves:** Boa, então. Então vamos dividir então a próxima reunião em dois grandes blocos. Um é desativação de conta. Aí desativação de conta vamos entrar invariavelmente nessa discussão de persons e accounts, correto? Faz total sentido. Esse daqui vai ser uma com certeza porque aí a gente mostra a solução aqui num cenário não ideal e talvez esses caminhos tentando diferenciar e a gente conversar um pouco sobre isso.

  
  

### **01:01:21**

  

**Thiago Goncalves:** E o outro optim, porque aí na semana que vem a gente consegue fechar e bater o martelo aqui do que a gente faz com optim especificamente. E aí talvez accounts e persons a gente tenha que ter mais algumas conversas.

**Ana Lucia:** Talvez o, não sei se eu vou falar uma groselia, mas talvez o OptIn também entre na discussão de person accounts, porque tem um ponto que a gente entendeu o OptIn vai ficar relacionado ao quê? A uma pessoa ou a uma conta? Porque se o cliente der opt, a gente deveria derrubar tudo, toda, tudo relacionado à aquela pessoa, mesmo que ele tenha n contas, né?

**Thiago Goncalves:** Perfetto.

**Ana Lucia:** Se for associado a account, de repente eu derrubo numa conta, mas não derrubo nas outras legalmente, etc. Qual que é o caminho? Eu não sei, mas acho que a gente passa por essa discussão também,

**Thiago Goncalves:** Perfeito. Sobre accounts,

**Ana Lucia:** né?

**Thiago Goncalves:** person, quem é a pessoa aqui que a gente pode puxar para conversar um pouco mais sobre isso?

**Ana Lucia:** Aurélio e Edu. O Edu também conhece bastante aqui,

**Eduardo Maçan:** É,

**Thiago Goncalves:** Auréliu?

**Ana Lucia:** ó. Eu já O Edu nem levantava.

  
  

### **01:02:25**

  

**Ana Lucia:** O Edo tava assim. Não, nem vou pegar essa bucha para mim.

**Eduardo Maçan:** e eu também posso ver lá eh quem é que tá agora com o tema de eh de Persons dentro do time de orquestração lá e trago também. Não me lembro agora de cabeça quem que ficou.

**Thiago Goncalves:** Beleza. Aí, L, você coordena,

**Renato Zannon:** E e não,

**Thiago Goncalves:** perdão, Zão. Fala

**Renato Zannon:** imagina eu eu que não levantei.

**Thiago Goncalves:** aí

**Renato Zannon:** Eh, fala vai partir comigo.

**Thiago Goncalves:** com você, né?

**Ana Lucia:** O pai de person é um distinguish do pai de accounts é outro,

**Renato Zannon:** Uhum.

**Ana Lucia:** entendeu? É isso.

**Leonardo Cruz:** Só um problema que eu saio de férias na terça, eu consigo apoiar até terça, mas daí a gente só precisa ver como a gente conduz

**Thiago Goncalves:** Mas vocês estão todo mundo saindo de férias.

**Leonardo Cruz:** depois.

**Cleonice Dos Santos Cavalcante:** Não,

**Leonardo Cruz:** Perdão.

**Thiago Goncalves:** Brincadeira.

**Cleonice Dos Santos Cavalcante:** eu ia até comentar isso. Eh, o Léo tá saindo de férias, então, eh, o Charley não sabe, mas eu vou deixar ele responsável por puxar esse tema na próxima semana, tá?

  
  

### **01:03:26**

  

**Cleonice Dos Santos Cavalcante:** Aí eu vou alinhar daqui a mais tarde na reunião de CFS, eu alinho com ele para ele tocar esse tema.

**Ana Lucia:** Você viu,

**Thiago Goncalves:** Tá,

**Cleonice Dos Santos Cavalcante:** M.

**Thiago Goncalves:** vocês se organizem.

**Ana Lucia:** Charley? Você deu risada do Edu, sobrou para você aí, ó. Yeah.

**Charley Oliveira:** É.

**Thiago Goncalves:** Ô, vocês se então vocês se organizem aí, Léo, e Cléo, para ver quem que pode apoiar do lado de produto, quem pode apoiar e vamos organizar para ter essa conversa na semana que vem. Aí, Léo, eu acho que a Ju já vai ter voltado, mas é uma troca de contexto maluco, né? Mas eh vê com a Carol se se ela toca qualquer coisa aí como produto. Combina aí com Charlie, Carlos. Carlos também tá bem à frente do

**Leonardo Cruz:** Não pode, pode deixar.

**Thiago Goncalves:** tópico.

**Leonardo Cruz:** Eu só comentei mesmo para para ninguém estranhar que sexta não votar, mas pode deixar que até terça vai est tudo organizado.

**Thiago Goncalves:** Beleza. Eu eu acredito. Confio em você. Beleza, pessoal. Fechou.

**Eduardo Maçan:** Valeu, gente.

**Cleonice Dos Santos Cavalcante:** Valeu, gente.

**Washington Da Silva Florentino:** Galera.

**Cleonice Dos Santos Cavalcante:** Obrigada.

**Ana Lucia:** Valeu,

**Carlos Gabriel Sluzala:** Gente,

**Ana Lucia:** seou.

**Eduardo Costa:** Так.

**Cleonice Dos Santos Cavalcante:** Ciao.

**Thiago Goncalves:** M.

**Cleonice Dos Santos Cavalcante:** Ciao.

**Charley Oliveira:** Falou,

**Ana Lucia:** Beijo.

**Charley Oliveira:** pessoal.

  
  

### **A transcrição foi encerrada após 01:04:45**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr