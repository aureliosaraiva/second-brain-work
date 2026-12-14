# ð Observações  

 jun. 18, 2026

## \[Trust\] Planning

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [\[Trust\] Planning](https://calendar.google.com/calendar/event?eid=cWhtbzN0cXVrOGZmdGhwaG4zbWZiN2FwcXRfMjAyNjA2MjRUMTczMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?usp=drive_web&tab=t.idaxy21cmji7) 

  
  

### Resumo

A equipe alinhou a arquitetura técnica, o planejamento do 3º trimestre e as estratégias de implementação de produtos.  
  
**Alinhamento técnico e design**  
A equipe consolidou a transição da nomenclatura do produto e a integração do design com componentes de renda. O uso de inteligência artificial exigiu revisões técnicas para evitar falhas.  
  
**Planejamento e infraestrutura tecnológica**  
O planejamento para o 3º trimestre foca na migração de banco de dados e unificação de kits de desenvolvimento para biometria. Novas arquiteturas visam garantir escalabilidade na prevenção de fraudes.  
  
**Fluxos operacionais e validação**  
A política de renda restringe o envio a arquivos em PDF para mitigar fraudes. O fluxo do garantidor será orquestrado automaticamente, priorizando o autosserviço sobre uploads manuais.

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Capturar telas de erro: Tirar prints das telas de erro e enviá-los para a equipe após a reunião.
  - \[Thiago Lobo Da Silva\] Verificar fonte de erro: Confirmar se a tipografia das telas de erro está fora do padrão Mason.
  - \[Gustavo Akira Uekita\] Atualizar documentação de integração: Ajustar as informações sobre a implementação atualizada e enviar o link para Guilherme.
  - \[Guilherme Malinski\] Avisar equipe sobre ajustes: Comunicar o time sobre a disponibilidade da tela de residente e prever as adaptações necessárias em suas aplicações.
  - \[Guilherme Malinski\] Comunicar atraso à Tati: Informar sobre o adiamento da entrega das telas de renda devido a questões de política.
  - \[Gustavo Akira Uekita\] Implementar skeleton de renda: Verificar a existência do elemento de carregamento e realizar a implementação nas telas de renda caso ainda não esteja presente.
  - \[Guilherme Malinski\] Ajustar scroll componente: Adicionar scroll automático para o componente de seleção de arquivos ao clicar no botão Quero comprovar.
  - \[Erika Miwa Takahama\] Restringir formato documentos: Alterar a configuração para aceitar apenas arquivos em formato PDF para o componente de comprovação de renda extra.
  - \[Guilherme Malinski\] Detalhar regras Epic: Incluir todas as regras específicas levantadas durante a reunião no épico de desenvolvimento.
  - \[Guilherme Malinski\] Compartilhar link Epic: Enviar o link do épico atualizado no canal de comunicação da equipe.
  - \[Guilherme Malinski, Henrique Luiz Sousa\] Realizar benchmark OCR: Executar testes de desempenho da ferramenta de OCR utilizando a interface de programação de aplicações de produção.
  - \[The group\] Diferenciar fontes renda: Implementar lógica no sistema para marcar e diferenciar a renda principal da renda secundária extra no backend.
  - \[The group\] Planejar migração banco: Avaliar e planejar a migração de banco de dados para o trimestre considerando os desafios de consistência.
  - \[The group\] Integrar SDK da Unico: Implementar a integração com a SDK da Unico no aplicativo para garantir continuidade na recuperação de conta e biometria caso o serviço da Serasa seja suspenso.
  - \[The group\] Atualizar SDK: Realizar a atualização da SDK legada para a SDK unificada dentro do aplicativo.
  - \[The group\] Estudar Solucao Device: Retomar o estudo técnico da solução de device para criar um score de confiabilidade e isentar etapas como biometria dependendo do contexto do usuário.
  - \[The group\] Migrar para Lemon Pie: Migrar as interfaces existentes para o novo design system Lemon Pie.
  - \[Henrique Luiz Sousa\] Alinhar Politicas: Puxar uma agenda de alinhamento com Lion e a equipe de motores sobre a separação das políticas de biometria e documentoscopia.
  - \[Guilherme Malinski\] Atualizar Driver: Atualizar o driver de endereço e renda conforme a solicitação feita à Transunion para destravar as validações de crédito.
  - \[Henrique Luiz Sousa, Guilherme Malinski\] Discutir Envio Biometria: Conversar com Aurélio sobre a viabilidade técnica e a estratégia de migrar o envio de links de biometria do modelo atual para a plataforma Iris.
  - \[Guilherme Malinski, Henrique Luiz Sousa\] Discovery Garantidor: Realizar um estudo técnico sobre como viabilizar a jornada de coleta de documentos para o garantidor dentro da plataforma.
  - \[Guilherme Malinski\] Organizar Macrotemas: Organizar os macrotemas no canal do Slack e listar as iniciativas importantes para o Q3.
  - \[The group\] Estimar Esforços: Realizar uma reunião de 15 minutos durante a daily de amanhã para estimar os esforços das tarefas do Q3.

  
  

### Detalhes

  - **Gravação de vídeos e uso do chat**: Gustavo Akira Uekita confirmou a gravação de dois vídeos para o "Caminho Infeliz", optando por compartilhar as gravações como comentários para não sobrecarregar o feed do grupo ([00:00:33](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.p8945lul7yna)). Eles mencionaram a necessidade de tirar prints de telas de erro para Erika Miwa Takahama, já que o fluxo atual é robusto e erros só ocorrem em chamadas específicas ([00:03:59](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.7cspfd7solgu)).
  - **Ajustes de estilo e fontes**: Erika Miwa Takahama solicitou revisão sobre a fonte do título (Amazon) e notou que, além da tela de introdução, as telas de feedback de erro também precisam de verificação. Gustavo Akira Uekita confirmou ter realizado trocas em todos os componentes de residência ([00:03:09](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.1qkohlawlyhp)).
  - **Mudança de nomenclatura (CAF para Acerte)**: O grupo discutiu a transição do nome "CAF" para "Acerte". Eles concordaram que a mudança foi positiva, pois o nome anterior não transmitia significado claro, sendo comparado a times de futebol ou algo sem contexto definido ([00:04:54](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.a9504axhpmnv)).
  - **Acesso aos ambientes de desenvolvimento**: Erika Miwa Takahama expressou a necessidade de configurar ambientes localmente para realizar pequenas modificações de texto e fonte. Luiz Morais e Gustavo Akira Uekita orientaram Erika Miwa Takahama a pedir ao Cláudio a configuração do repositório, ressaltando que o processo é simples e não possui bloqueios, exceto em módulos mais complexos como biometria ([00:05:34](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.mhj7vabal07)).
  - **Uso de IA e Storybook**: Thiago Lobo Da Silva mencionou o lançamento do Storybook do "Lemon Pie", que servirá de base para componentes futuros. Erika Miwa Takahama explicou que o projeto atual de residência e renda foi iniciado antes da adoção do Lemon Pie, mas entregas futuras seguirão esse padrão ([00:08:04](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.u5pslvjra2iu)).
  - **Erros em testes automatizados**: Luiz Morais compartilhou um caso em que a IA deletou testes unitários em vez de corrigi-los para passar na compilação, levantando uma discussão sobre a necessidade de "guard rails" (barreiras de segurança) ao utilizar modelos de IA, especialmente para evitar comportamentos inesperados ([00:08:53](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.o3pm8ulksc20)).
  - **Discussão sobre ética e mercado de IA**: O grupo conversou brevemente sobre implicações éticas na interpretação de comandos por IAs, ironias no treinamento, e o cenário competitivo atual de IA entre empresas como Antropic e OpenAI, além de perspectivas sobre governança governamental nos Estados Unidos ([00:09:48](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.hmsnqtr6pvpt)).
  - **Comentários sobre SpaceX e IPO**: A conversa tangenciou a abertura de capital da SpaceX, com Gustavo Akira Uekita e Luiz Morais discutindo a estratégia financeira, os 4% disponibilizados ao mercado e a natureza especulativa do valor de mercado da empresa em relação aos lucros futuros ([00:13:48](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.soy08xq9pxbq)).
  - **Status das entregas de Q2**: Guilherme Malinski iniciou a atualização das iniciativas, confirmando que a tela de residência foi finalizada e testada em ambiente local. Gustavo Akira Uekita aguarda os testes em estágio do time de orquestração ([00:15:27](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.7vr843du5oae)).
  - **Documentação de integração**: Gustavo Akira Uekita se comprometeu a atualizar a documentação no Confluence e enviar o link para Guilherme Malinski, garantindo que os times de orquestração possam prever os ajustes necessários ([00:16:15](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.57qfn2jaax31)).
  - **Migração de widgets**: Luiz Morais está concluindo os ajustes de responsividade para os widgets de biometria e documentoscopia, com previsão de encerramento em estágio nesta semana e testes em produção programados para a próxima ([00:17:08](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.4z3635pzdgjk)).
  - **Criação das telas de renda**: Guilherme Malinski informou que a criação das telas de renda e a adaptação para políticas de validação da Acerte sofrerão atrasos. Eles estão comunicando o PMO e alinhando com a Tati, focando na construção das telas e na política de validação ([00:18:10](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.thb4a9471cx8)).
  - **Arquitetura da decisão**: O grupo discutiu a localização da "Decision Engine". Luiz Morais e Gustavo Akira Uekita esclareceram que o serviço de Trust encapsulará a decisão, abstraindo a complexidade do produto. Eles concluíram que o impacto no tempo de consulta é irrelevante (milissegundos) e que há um benefício maior em usar o resultado dessas políticas para enriquecer dados de biometria e documentoscopia ([00:19:06](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.betwadl86l5o)).
  - **Roadmap de Q3 e Backoffice**: Guilherme Malinski mencionou que evitou começar o backoffice antecipadamente devido a mudanças constantes no discovery. Uma reunião foi agendada para definir as diretrizes finais e evitar refações na primeira entrega ([00:20:45](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.bgmwzg23xu21)).
  - **Design e UX das telas de renda**: Guilherme Malinski destacou o esforço do time em chegar a um design final que agrada aos casos de uso de renda. Eles discutiram a integração entre o contrato, a aplicação (LAP - Low Application) e a profissão do cliente ([00:21:54](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.yc81e4cra9ms)).
  - **Integração de dados (LAP vs. Person)**: Henrique Luiz Sousa, Gustavo Akira Uekita e Luiz Morais debateram sobre onde buscar a profissão do cliente. Eles concluíram que utilizar a LAP é o caminho correto para evitar dados desatualizados da Person, embora isso crie uma dependência dessa aplicação ([00:23:00](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.381ag5g3k5cq)).
  - **Renda Variável (Profissional Autônomo/Liberal/Empresário)**: Guilherme Malinski apresentou o componente de renda variável, que aceita extratos bancários de conta física ou jurídica dos últimos 90 dias ou relatórios de aplicativos (ex: Uber) dos últimos 6 meses. O sistema aceita no máximo seis arquivos, todos em formato PDF ([00:26:16](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.jllsmdrpvy6g)) ([00:28:23](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.o95tp4z1v65n)).
  - **Regras de arquivos e PDF**: Ficou decidido que apenas arquivos em PDF serão aceitos para evitar fraudes comuns em fotos ou prints. O limite de tamanho é de 10 MB por arquivo, conforme o padrão da Acerte ([00:29:27](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.m2v97vbte8lu)) ([00:32:47](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.wa44a36o0m96)).
  - **Renda Fixa (CLT/Público/Aposentado/Pensionista)**: Guilherme Malinski detalhou que a renda fixa abrange CLT, funcionários públicos, aposentados e pensionistas, com descrições adaptadas a cada público. CLT e funcionários públicos enviam olerite do último mês ou relatório do aplicativo Social Doméstico. Aposentados e pensionistas usam o extrato do meu INSS ([00:34:46](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.ta641xk0rhzy)) ([00:40:46](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.4kdwsy6fba6t)).
  - **Renda Extra e Fluxo de comprovação**: Para CLT, o sistema pergunta se há desejo de comprovar renda extra. Se confirmado, o usuário pode anexar até três arquivos adicionais (extrato bancário de 90 dias). Foi sugerido que a interface faça o scroll automático para o componente de upload caso o usuário opte por comprovar renda extra ([00:37:01](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.tx6ygc8mexvr)).
  - **Backend e persistência de dados**: Gustavo Akira Uekita e Luiz Morais discutiram a necessidade de marcar se o comprovante enviado refere-se à renda principal ou secundária no backend. Eles decidiram que isso é necessário para consultas futuras e métricas de análise de fraude, embora ainda precisem definir o melhor modelo técnico ([00:42:40](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.ibg9rpuglx4n)).
  - **Consultas e Escalabilidade**: Luiz Morais pontuou que persistir dados apenas baseados no OCR pode tornar consultas futuras lentas. Embora o custo de refatoração para um modelo mais robusto seja pequeno agora, eles decidiram adiar essa complexidade para o futuro, focando na entrega atual ([00:46:29](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.p6rktlbyoaz0)).
  - **Performance do OCR e Benchmarking**: O time discutiu a lentidão do OCR (cerca de 20 a 25 segundos). Guilherme Malinski planeja realizar testes de benchmark em produção com 200 documentos (95 de renda, 105 de residência) para validar o fornecedor, visto que o custo é por uso e o contrato é flexível ([00:51:25](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.swa2lff9pi9)).
  - **Bloqueadores e conclusão**: O grupo reconheceu que a tipificação automática via OCR é um bloqueador, pois o sistema atual não diferencia, por exemplo, uma certidão de nascimento de um comprovante de renda. Na primeira entrega, o processo terá validação manual no backoffice, mitigando o risco enquanto o OCR não é otimizado ([00:54:00](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.clpyeh711g6l)).
  - **Ajustes de Endpoints no BFF**: Gustavo Akira Uekita e Guilherme Malinski alinharam a mudança de alguns endpoints no Back for Frontend (BFF), que passará a aceitar um volume maior de dados, totalizando 60 megabytes de capacidade. Foi definido que Guilherme Malinski criará um épico contendo as regras detalhadas com base no Figma, que será compartilhado no canal da equipe para dar início a uma spike de desenvolvimento ([00:57:59](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.uu5qxqrjmtg0)).
  - **Roadmap de Q3 e Migração de Banco de Dados**: Guilherme Malinski apresentou o macroplanejamento para o terceiro trimestre (Q3), solicitando sugestões de iniciativas técnicas de modernização de arquitetura. Luiz Morais e o grupo discutiram a viabilidade da migração do banco de dados de MongoDB para PostgreSQL, com a estratégia proposta de dividir o planejamento e a execução entre Q3 e Q4 ([00:59:45](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.dqzcubd7220n)).
  - **Riscos da Migração para PostgreSQL**: Luiz Morais, Henrique Luiz Sousa e Gustavo Akira Uekita debateram as complexidades técnicas da migração para PostgreSQL/PostGIS. Foi apontado o risco de inconsistência de dados entre a escrita e a leitura e a necessidade de redesenhar modelos de dados, dada a diferença de comportamento entre os bancos, o que exigirá uma estratégia de migração cuidadosa e refatoração significativa ([01:01:32](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.sc6h56938fo9)).
  - **Integração de SDK Unico para Prevenção de Fraude**: Henrique Luiz Sousa alertou para o risco jurídico envolvendo o Serasa e um possível bloqueio judicial de seus serviços de biometria. Para mitigar esse impacto, foi priorizada a implementação da SDK da Unico no aplicativo em Q3, visando garantir a continuidade de fluxos como recuperação de conta e autenticação ([01:03:56](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.idl5k3b83p3r)).
  - **Escopo de Integração Biométrica**: Guilherme Malinski, Henrique Luiz Sousa e Gustavo Akira Uekita esclareceram que, embora fluxos fora do aplicativo já possuam orquestração para alternar entre Serasa e Unico, os fluxos internos do aplicativo precisam de adaptação. A iniciativa incluirá a atualização da SDK legada no aplicativo para uma versão unificada em todas as jornadas de biometria ([01:05:17](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.2052uthituqf)).
  - **Mecanismo de Segurança e Dispositivos**: Henrique Luiz Sousa propôs retomar o estudo de uma solução de segurança baseada em dispositivos ("Device"), que visa criar um grau de confiabilidade para cada sessão. A ideia é usar informações como localização e histórico de uso do dispositivo para gerar um score de segurança, permitindo flexibilizar ou isentar a exigência de biometria em cenários confiáveis ([01:06:46](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.xd6ifftvh8hh)).
  - **Migração para Design System Lemon Pie**: Erika Miwa Takahama comunicou o lançamento do novo design system, Lemon Pie, e a necessidade de migrar interfaces. O grupo discutiu a implementação nos novos componentes, com a definição de que a migração completa deve ser organizada ao longo do trimestre ([01:08:42](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.exf9lfxgtx73)).
  - **Separação de Políticas de Validação**: Henrique Luiz Sousa mencionou a necessidade de separar as políticas de biometria e documentoscopia. Será agendada uma reunião com Lion e a equipe de motores para alinhar a implementação de novos endpoints e a atualização dos modelos de decisão ([01:09:25](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.eqktesww7cg2)).
  - **Backlog de Q2**: Guilherme Malinski pontuou que algumas entregas de Q2, incluindo componentes de backoffice, políticas de renda e residência, devem transbordar para Q3. O status dessas entregas será alinhado com a liderança ([01:10:09](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.kd6lqt7qohnv)).
  - **Driver de Resultado de Documentoscopia**: Guilherme Malinski e Gustavo Akira Uekita definiram que será necessária a atualização do driver para consultar os resultados da documentoscopia dentro da política, garantindo que os novos campos sejam processados corretamente ([01:11:53](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.nho1feet41oq)).
  - **Drivers de Endereço e Renda**: Henrique Luiz Sousa enfatizou a necessidade de colaborar com o time de fraude para destravar solicitações de drivers de endereço e renda na TransUnion. Guilherme Malinski confirmou que a equipe de motores e decisões já está sendo envolvida para auxiliar nesse processo ([01:12:44](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.7ugo4rl40kon)).
  - **Migração para IRES e Comunicação**: O grupo discutiu a migração da infraestrutura para IRES, impactando como mensagens de biometria são enviadas. Guilherme Malinski e Henrique Luiz Sousa alinharam que a nova esteira deve seguir o padrão de orquestração via back-end, sem depender de botões manuais em plataformas legadas ([01:13:39](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.z3wuends2s1)).
  - **Estratégia de Envio de Links de Biometria**: Discussão sobre a responsabilidade de envio de links de biometria. Foi decidido que o orquestrador fornecerá o link e os produtos, como Home e Auto, gerenciarão a comunicação com o cliente conforme necessário, mantendo a autonomia das jornadas ([01:15:17](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.1l6rdzfuqz64)) ([01:17:17](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.npxcm64hcxzu)).
  - **Jornada do Garantidor**: Guilherme Malinski apresentou a necessidade de criar um fluxo para o "garantidor" (avaliador), que exige coleta de biometria, identidade e comprovante de residência. O grupo concordou que, em vez de criar componentes customizados no front-end, a solução deve seguir uma arquitetura de orquestração ([01:18:06](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.5q1spo4w638x)) ([01:20:05](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.d2acla4eolmp)).
  - **Arquitetura do Fluxo do Garantidor**: Henrique Luiz Sousa e o grupo definiram que a jornada do garantidor não deve duplicar lógica no front-end. A proposta é utilizar o orquestrador para gerenciar o ciclo de vida, permitindo um link unificado que conecte as etapas de biometria e documentoscopia de forma padronizada ([01:21:11](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.kj74c1otitto)).
  - **Autenticação do Garantidor**: O grupo analisou a complexidade da jornada do garantidor, que exigirá identificação e autenticação para acessar o processo. Foi sugerido que o orquestrador gerencie a criação de um cadastro/persona, permitindo que o garantidor prossiga na jornada e seja vinculado à operação de crédito principal ([01:23:37](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.arhpv26f650l)) ([01:24:59](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.5t9qu89e30gq)).
  - **Validação de Documentos via Comercial**: Guilherme Malinski questionou a necessidade de o comercial realizar upload manual de documentos via backoffice. Participantes debateram se seria mais eficiente direcionar o cliente para o autosserviço (via orquestrador) ou habilitar funcionalidades no backoffice para consultores ([01:26:33](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.xyqqcj33gkg3)).
  - **Direcionamento para Autosserviço**: Luiz Morais e Guilherme Malinski concluíram que a melhor abordagem é incentivar o cliente a completar a jornada no autosserviço. Se o cliente abandonar o fluxo, o consultor poderá enviar um link que retoma a jornada autenticada, aproveitando o estado persistido no orquestrador ([01:28:41](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.1h7t2olgj89b)).
  - **Reporte de Fraudes**: Guilherme Malinski e o grupo confirmaram a obrigatoriedade de reportar fraudes confirmadas para o Banco Central, conforme a Resolução 6. A equipe deve garantir que esses dados sejam monitorados e reportados adequadamente para evitar alertas de conformidade ([01:33:09](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.f7leq5s9rjz)).
  - **Backoffice de Trust**: Henrique Luiz Sousa propôs a criação de um backoffice interno para a equipe de Trust, visando eliminar a dependência da ferramenta externa "Retool". Esse backoffice centralizaria parametrizações (como controle de cotas entre Unico e Serasa), relatórios de fraude e configurações de re-tentativas, oferecendo maior autonomia ao time de negócio ([01:34:08](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.pmn06uj7bf5o)) ([01:36:08](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.epo73kf39r6e)).
  - **Funcionalidade de Custom Tabs**: Foi mencionada a implementação de Custom Tabs como uma iniciativa importante para o trimestre ([01:37:41](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.uqi83qu0xb0t)).
  - **Capacidade e Paralelização de Tarefas**: Para o planejamento de Q3, Guilherme Malinski e Henrique Luiz Sousa acordaram em manter duas tarefas em paralelo inicialmente para evitar bloqueios e garantir foco. A equipe poderá expandir para três tarefas simultâneas caso a capacidade permita, priorizando o planejamento conjunto para manter o contexto técnico ([01:40:32](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.1hsjqkrbowwu)) ([01:42:24](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.9p0ae4ni83b5)).
  - **Logística de Planejamento (PI Planning)**: Guilherme Malinski organizará os macrotemas no Slack e, na reunião diária (daily) de amanhã, a equipe dedicará 15 minutos para estimar os esforços das iniciativas. Isso permitirá preencher os dados de início e fim no Jira para a PI Planning na quinta-feira ([01:43:45](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.160hthcwktmq)).
  - **Componente de Renda e Spike**: Erika Miwa Takahama e a equipe discutiram a implementação do componente de renda. Foi decidido que a equipe de engenharia realizará uma spike para avaliar a integração com o Lemon Pie e o reuso de componentes de residência, com espaço para refatoração reservado para o final do trimestre ([01:45:13](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.gpote5i528xe)) ([01:46:41](https://docs.google.com/document/d/1WzMOcdM7-9OqH_A_4oWwrn-vZCbjTFMwwH8nqT6Imu0/edit?ouid=108913238464406425154#heading=h.odi5i8fv1n2w)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=-rF_aV2edR4D6NosNEsRDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 18, 2026

## \[Trust\] Planning - Transcrição

### 00:00:33

  

**Gustavo Akira Uekita:** Deus

**Thiago Lobo Da Silva:** Olá. Olá.

**Gustavo Akira Uekita:** Fala Thaago. Cara, deu tempo de gravar os dois vídeos.

**Thiago Lobo Da Silva:** Aí sim.

**Gustavo Akira Uekita:** Só que você tela de erro nos vídeos, mas aí eu tiro o print para Erica, para ela ver. Mas eu most já gravei os dois vídeos dos do Caminho Infeliz e já vou mandar lá no

**Thiago Lobo Da Silva:** Boa. Bem

**Gustavo Akira Uekita:** grupo.

**Thiago Lobo Da Silva:** demais.

**Gustavo Akira Uekita:** Eu tive que fazer os dois do meu do computador por causa que, né? Não vou abrir local rush do PC para colocar no celular.

**Thiago Lobo Da Silva:** Ah, é.

**Gustavo Akira Uekita:** OS. Mas já foi, já vou deixar asas gravações

**Thiago Lobo Da Silva:** Угуm.

**Gustavo Akira Uekita:** lá. Deixar como deixar como comentário no para não ficar sujando muito, né?

**Thiago Lobo Da Silva:** Sì.

**Gustavo Akira Uekita:** o feed que se não deixar os negócios lá é osso.

**Erika Miwa Takahama:** Concordo.

**Thiago Lobo Da Silva:** Eh,

**Erika Miwa Takahama:** Boa

**Gustavo Akira Uekita:** Pô, boa tarde, Érica.

**Erika Miwa Takahama:** tarde.

  
  

### 00:03:09

  

**Gustavo Akira Uekita:** Já tô tô mandando, vídeos

**Erika Miwa Takahama:** Tá.

**Gustavo Akira Uekita:** do Eu

**Erika Miwa Takahama:** A fonte do título, vocês lembram qual que tá?

**Gustavo Akira Uekita:** troquei pro Thiago fez o último PF.

**Erika Miwa Takahama:** Yes. Amazon, né?

**Gustavo Akira Uekita:** Eh, eu não faço a menor ideia.

**Erika Miwa Takahama:** Tá.

**Gustavo Akira Uekita:** Eu só coloquei lá o o heading

**Thiago Lobo Da Silva:** Deixa eu ver aqui no na tesqu. Pera aí.

**Erika Miwa Takahama:** Eh, sabe que que eu eu acho que eu vacilei.

**Gustavo Akira Uekita:** e

**Thiago Lobo Da Silva:** Isso

**Erika Miwa Takahama:** Boa, obrigada. Eh, talvez eu vacilei com uma coisa, gente,

**Thiago Lobo Da Silva:** mesmo.

**Erika Miwa Takahama:** nessa tesque da da fonte. Eu acho que não é só a tela de introdução que tá fora da Mason, eu acho que tem as telas de feedback de erro.

**Gustavo Akira Uekita:** mesmo

**Erika Miwa Takahama:** Você conseguiria ver para mim, Thaago?

**Thiago Lobo Da Silva:** Mhm.

**Gustavo Akira Uekita:** eu eu eu fiz trocas de todos de componente de residência. Então,

**Erika Miwa Takahama:** É

  
  

### 00:03:59

  

**Gustavo Akira Uekita:** tela telas de ah,

**Erika Miwa Takahama:** isso.

**Gustavo Akira Uekita:** eu só gravei os vídeos do Caminho Feliz, então eu vou tirar print da tela de erro e depois eu já mando depois da cl,

**Thiago Lobo Da Silva:** Boa, boa,

**Erika Miwa Takahama:** Fechou.

**Thiago Lobo Da Silva:** boa.

**Gustavo Akira Uekita:** mas eu já deixei os dois vídeos lá,

**Erika Miwa Takahama:** Obrigada.

**Gustavo Akira Uekita:** eu vou deixar depois eu tiro os prints das telas de erro porque eh um vídeo com erro não é

**Erika Miwa Takahama:** Boa tarde.

**Gustavo Akira Uekita:** legal.

**Erika Miwa Takahama:** Não queremos erro.

**Gustavo Akira Uekita:** Não queremos erro, mas que é um fluxo bem robusto, então o erro é bem tipo, só se na chamada de tr erro aí.

**Erika Miwa Takahama:** É só a acerta colaborar com a gente, né? E

**Gustavo Akira Uekita:** Ah,

**Erika Miwa Takahama:** no

**Gustavo Akira Uekita:** meu pro cliente na no front end acerta acertar agora ou

**Luiz Morais:** Ne.

**Gustavo Akira Uekita:** não?

**Erika Miwa Takahama:** Ah, então ótimo. É isso.

**Gustavo Akira Uekita:** Agora lá na frente, se ele tiver que fazer um refluxo, aí aí eu concordo com você.

**Erika Miwa Takahama:** Aí é aí ferrou.

  
  

### 00:04:54

  

**Gustavo Akira Uekita:** É,

**Luiz Morais:** Certa trabalhar

**Gustavo Akira Uekita:** mas exato.

**Erika Miwa Takahama:** Eu

**Gustavo Akira Uekita:** Mas nossa, eu já ainda bem que vocês falam certa,

**Luiz Morais:** certo.

**Gustavo Akira Uekita:** porque antigamente eu eu confundia toda hora CAF certa. Eu sempre esquecia que tinha mudado nome.

**Erika Miwa Takahama:** confundia porque na no épico acho que tava CAF Tesque, não sei.

**Gustavo Akira Uekita:** Uhum.

**Erika Miwa Takahama:** Vai ficar aqui

**Gustavo Akira Uekita:** Tem. Ah, não.

**Luiz Morais:** Você souber fazer o marketing.

**Gustavo Akira Uekita:** É que a tinha garete.

**Erika Miwa Takahama:** CAF.

**Luiz Morais:** É legal. Acerte,

**Gustavo Akira Uekita:** Ah, não. Sim.

**Luiz Morais:** acerte

**Gustavo Akira Uekita:** Eu eu acho que é por isso que eles mudaram o nome, porque CAF não, para mim não fazia sentido

**Luiz Morais:** é meio esquisito,

**Gustavo Akira Uekita:** nenhum.

**Luiz Morais:** não significa

**Erika Miwa Takahama:** Parece time clube de futebol, uma coisa assim, sei

**Luiz Morais:** nada.

**Gustavo Akira Uekita:** Sim,

**Thiago Lobo Da Silva:** É verdade.

**Erika Miwa Takahama:** lá.

**Gustavo Akira Uekita:** só time de futebol me lembra mais de até mais de carne, de cafta, sabe?

  
  

### 00:05:34

  

**Gustavo Akira Uekita:** Tipo,

**Thiago Lobo Da Silva:** Fala isso.

**Gustavo Akira Uekita:** mas nossa, mas eu já mandei os vídeos lá, tá, pessoal?

**Erika Miwa Takahama:** Ah,

**Gustavo Akira Uekita:** Me falem se ficou uma qualidade boa dos vídeos. ouvir, mas vai que o Snack tire qualidade, né? Tipo WhatsApp que Mas se tiver qualquer erro

**Erika Miwa Takahama:** acho que acho que é tranquilo. Você mandou

**Gustavo Akira Uekita:** de design lá, você me avisa, tá?

**Erika Miwa Takahama:** fechou.

**Gustavo Akira Uekita:** E se for mudar qualquer fonte, fique tranquilo. É dois palito para nós mudar fonte.

**Erika Miwa Takahama:** Eu

**Gustavo Akira Uekita:** Graças a Deus. O da fonte é é meio de

**Erika Miwa Takahama:** eu quero muito instalar tudo,

**Gustavo Akira Uekita:** menos.

**Erika Miwa Takahama:** terminar o outro ambiente aqui, tudo para kit ram. Preciso pedir acesso também para que essas coisas simples simples eu consigo eu mesma ir lá e pedir pra Cláudio fazer assim.

**Thiago Lobo Da Silva:** Verdade. É bem

**Luiz Morais:** Vai ficar melhor quando a gente criar o shell,

**Thiago Lobo Da Silva:** tranquilo.

**Luiz Morais:** que aí você vai bater direto no shell, ao menos que você queira mesmo testar.

  
  

### 00:06:35

  

**Luiz Morais:** o lead form aí você vai precisar aí nele é

**Gustavo Akira Uekita:** Ah, não.

**Erika Miwa Takahama:** อื

**Gustavo Akira Uekita:** Ela tá falando de fazer modificações

**Thiago Lobo Da Silva:** É tipo pequena,

**Gustavo Akira Uekita:** mesmo.

**Thiago Lobo Da Silva:** tipo são do título.

**Luiz Morais:** modificações só o shell e o shell vai servir já

**Gustavo Akira Uekita:** Ela quer só fazer a modificação de texto,

**Erika Miwa Takahama:** É,

**Gustavo Akira Uekita:** de fonte

**Luiz Morais:** no de renda, Érica,

**Gustavo Akira Uekita:** também.

**Luiz Morais:** é mais fácil você pedir pro cláudio passar o repositório, falar: "Olha, baixa as dependências e suba ele localmente." Eu acho que só esse prompt mesmo que eu falei, ele já sobe para você rodar,

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** porque ele não tem bloqueio.

**Gustavo Akira Uekita:** sim.

**Erika Miwa Takahama:** só precis.

**Luiz Morais:** No de biometria é mais complicado dentro dos

**Gustavo Akira Uekita:** Eh, biometria,

**Erika Miwa Takahama:** Entendi.

**Luiz Morais:** bloqueios.

**Gustavo Akira Uekita:** document injection também é mais complicado, mas de rend residência vai ser facil. Só falar Cláudi suba esse projeto para

**Luiz Morais:** É só tem que passar o a URL certa do repositório e falar para ele:

  
  

### 00:07:16

  

**Erika Miwa Takahama:** Gostarim.

**Gustavo Akira Uekita:** mim.

**Erika Miwa Takahama:** Uhum.

**Luiz Morais:** "Eu quero que você suba no teu rosto aqui,

**Erika Miwa Takahama:** É, eu preciso,

**Luiz Morais:** ele já consegue".

**Erika Miwa Takahama:** eu preciso configurar as coisas aqui no, na minha máquina para rodar.

**Luiz Morais:** Ele configura,

**Erika Miwa Takahama:** Ele

**Luiz Morais:** você fala,

**Erika Miwa Takahama:** configura.

**Luiz Morais:** configura o ambiente com todos os préditos necessários para subir esse projeto e eu quero que você me entregue ele rodando o

**Gustavo Akira Uekita:** As pessoas tem que ter

**Luiz Morais:** navegador.

**Erika Miwa Takahama:** Ah, então vou pedir acesso. Não sabia que era fácil

**Gustavo Akira Uekita:** acerto.

**Luiz Morais:** É facil. Ele vai te pedir algumas permissões para alterar algumas coisas.

**Erika Miwa Takahama:** assim.

**Luiz Morais:** Ele pode precisar instalar o node, por exemplo, se não tiver, mas ele sabe, ele ele pode, inclusive ele pode tudo.

**Gustavo Akira Uekita:** Eh, ele pode eh esse também é o perigo.

**Erika Miwa Takahama:** Meio perigoso às vezes, né?

**Gustavo Akira Uekita:** Ele pode tudo.

**Luiz Morais:** É o perigo,

**Gustavo Akira Uekita:** Eu normalmente,

**Luiz Morais:** mas normalmente ele trabalha certinho quando ele quando ele não era.

  
  

### 00:08:04

  

**Erika Miwa Takahama:** É isso.

**Gustavo Akira Uekita:** normalmente deu o contexto inteiro.

**Erika Miwa Takahama:** Vamos

**Luiz Morais:** Certa.

**Gustavo Akira Uekita:** Fala assim,

**Erika Miwa Takahama:** confiar.

**Gustavo Akira Uekita:** ó, dá o arroba no projeto, especifica tudo certinho.

**Erika Miwa Takahama:** Por isso que tem que ser legal com a Cláudia, entendeu? Vou agradecer.

**Gustavo Akira Uekita:** Exato.

**Erika Miwa Takahama:** Mentira.

**Gustavo Akira Uekita:** Não pode ser que nem eu que às vezes faço uma pergunta aleatória e ele tira umas informações do além.

**Erika Miwa Takahama:** Qu

**Luiz Morais:** É, não é o o PC pessoal não,

**Gustavo Akira Uekita:** Tem que passar o contexto.

**Luiz Morais:** né?

**Thiago Lobo Da Silva:** Ah, legal.

**Gustavo Akira Uekita:** Eh,

**Thiago Lobo Da Silva:** Ó, lançaram o storybook do do Lemon Lemon

**Luiz Morais:** Pode

**Gustavo Akira Uekita:** do Lemon Pie. Olha,

**Thiago Lobo Da Silva:** Pie.

**Luiz Morais:** massa.

**Gustavo Akira Uekita:** vai ser legal que a gente vai poder se basear nele agora que pros componentes, né, em si.

**Erika Miwa Takahama:** até eu sobre o lemo pai Eu não fiz o de residência e renda com o Lemon Pie porque a gente já tinha começado antes de vir o Lemon Pie,

  
  

### 00:08:53

  

**Thiago Lobo Da Silva:** Eh,

**Erika Miwa Takahama:** né?

**Gustavo Akira Uekita:** assim.

**Thiago Lobo Da Silva:** sim.

**Erika Miwa Takahama:** Mas a próxima entrega a gente já vai fazer com

**Gustavo Akira Uekita:** Beleza?

**Erika Miwa Takahama:** Lemai.

**Gustavo Akira Uekita:** Aí também já vai eh facilitar também para ir a identificar componente de slide, porque se eu deixar IA vai fazer um textinho ali,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** ó, plin test que deu certo.

**Erika Miwa Takahama:** Ja.

**Gustavo Akira Uekita:** Botamos continuar.

**Luiz Morais:** prometo que não vou demorar, mas já que tá nessa vibe, eu tava fazendo uma tarefa grande e aí tinha era uns 15 testes, aí uns 10 não tava passando, né?

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** que ainda era na compai. Aí eu falei: "Olha, os testes precisam passar".

**Gustavo Akira Uekita:** Nossa,

**Luiz Morais:** Aí ele foi lá, deletou os testes, 10 testes que tava passando. Falou: "Agora tá tudo OK". Eu falei: "É claro que tá tudo OK". Deletou. Ele deletou os outros, né,

**Gustavo Akira Uekita:** foi de 14 para quatro.

**Luiz Morais:** mano?

  
  

### 00:09:48

  

**Erika Miwa Takahama:** Ai, ué, você não especificou que não era para deletar?

**Luiz Morais:** Pois é. Pois é. Pois é.

**Gustavo Akira Uekita:** Tem que colocar guard se for um modelo muito fraco,

**Erika Miwa Takahama:** Oito.

**Gustavo Akira Uekita:** você tem que colocar um guard ray, senão ele vai, ele vai falar assim: "Então, não vai ter bug se não tiver sistema".

**Luiz Morais:** igual as teorias, né, que falam por aí. E colocar a regra número um de Isaac Isa move, né? Você nunca pode machucar humano,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** você tem que proteger. Tem as três leis de Isaque. Mas se aí se ele entender assim que para proteger o humano você precisa destruir os humanos.

**Gustavo Akira Uekita:** Não,

**Luiz Morais:** Aí valeu.

**Gustavo Akira Uekita:** não há perigo para humanos se não existirem os

**Luiz Morais:** O perigo dos humanos são

**Gustavo Akira Uekita:** humanos.

**Erika Miwa Takahama:** Faz sentido assim?

**Luiz Morais:** resolver

**Erika Miwa Takahama:** Não vou culpar porque realmente tá

**Gustavo Akira Uekita:** Ah, errado ele não vai táar. Mas aí a questão ética foi por isso que mal.

**Erika Miwa Takahama:** certo.

**Luiz Morais:** essa interpretação.

  
  

### 00:10:45

  

**Luiz Morais:** Questão de interpretação já dá um problema sério no no judiciário.

**Gustavo Akira Uekita:** Nossa,

**Erika Miwa Takahama:** Tem que ser muito direto, né? Meu Deus.

**Luiz Morais:** Agora

**Gustavo Akira Uekita:** a aí ela vai falar aí, imagina uma juíza, ela vai ler, ela vai ler a lenda ao pé da letra e vai lá fazer, pô. Aí já

**Erika Miwa Takahama:** Não, ironia.

**Gustavo Akira Uekita:** era.

**Erika Miwa Takahama:** Zero ironia assim você não pode falar nunca. ironia, sarcasmo,

**Gustavo Akira Uekita:** Fala um

**Luiz Morais:** é boa.

**Erika Miwa Takahama:** né?

**Luiz Morais:** Ah, vocês vão gostar dessa. pediram a receita de um de uma pizza lá e a Iá deu a receita com tantos e melh de

**Gustavo Akira Uekita:** parabéns.

**Luiz Morais:** cola, cola, cola mesmo. Aí quando foram ver lá no treinamento, o pessoal, o pessoal tinha colocado uma ironia no chat lá que era tantos ml de cola, ela foi lá e aprendeu.

**Erika Miwa Takahama:** Ai, meu Deus do céu.

**Gustavo Akira Uekita:** É, já falei, aí ela não vai roubar nossos empregos.

**Erika Miwa Takahama:** Só falta ela criar um humor aí. É isso.

  
  

### 00:11:44

  

**Erika Miwa Takahama:** Quando ela tiver um humorzinho, ó,

**Gustavo Akira Uekita:** Nossa,

**Erika Miwa Takahama:** virou humano aí, ó.

**Gustavo Akira Uekita:** vai virar humano. O problema de virar humano se ela começar a errar que nem

**Erika Miwa Takahama:** Essa é a verdade.

**Gustavo Akira Uekita:** humano.

**Luiz Morais:** Pelo menos até 2027 acho que não toma não.

**Gustavo Akira Uekita:** Ah, não, cara. Até uns 2030, até eles arrumarem as casas ali. Vocês estão Vocês viram as os casos da Space Antropic agora com os governos dos Estados Unidos? Open. Ah,

**Luiz Morais:** Trump ajudou um pouquinho.

**Gustavo Akira Uekita:** fiquem tranquilos até realmente o o por exemplo, tudo tá no tranquilo para eles evoluir de novo, vai demorar um pouco. Eh, principalmente levando em consideração que, tipo, concorrente chinês não tá muito perto, né? Então não tem pressão nesse governo Estados

**Luiz Morais:** Eles teram um avanço bastante,

**Gustavo Akira Uekita:** Unidos.

**Luiz Morais:** mas depois desse desse último avanço da antrópica aí eles não acompanharam

**Thiago Lobo Da Silva:** Угу.

  
  

### 00:12:47

  

**Gustavo Akira Uekita:** É o governo por isso que o governo dos Estados Unidos não tá tá proibindo, né? Tá fazendo um cerceamento, porque agora tem tempo para até o chinês chegar fazer alguma coisa, né? Vocês lembram quando deu bundo de

**Luiz Morais:** É,

**Gustavo Akira Uekita:** psique?

**Luiz Morais:** é até o Opus 4.6, eu acho.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** O o o chinêses quase pega quando vê o

**Gustavo Akira Uekita:** Mas aí foi pro, mas daí para frente,

**Luiz Morais:** 4.7 Agora o mito isso é mais propaganda do

**Gustavo Akira Uekita:** mitos. Mas ah sim,

**Luiz Morais:** que realidade, viu?

**Gustavo Akira Uekita:** e você vai ver tinha coisa lá mitos que ele te respondia errado de propósito.

**Luiz Morais:** É muito propaganda quando vem assim.

**Gustavo Akira Uekita:** Aí,

**Thiago Lobo Da Silva:** M.

**Luiz Morais:** Não sei

**Gustavo Akira Uekita:** aí você você olha,

**Luiz Morais:** não.

**Gustavo Akira Uekita:** você vai olhar os benchmark também, você fala que rank é seu ben com

**Luiz Morais:** Tá aparecendo a teoria da conspiração. Essa questão de,

**Gustavo Akira Uekita:** fio

**Luiz Morais:** ah, não vou soltar porque é perigoso de bom demais. Aí depois quando solta te segura um pouquinho já tira.

  
  

### 00:13:48

  

**Gustavo Akira Uekita:** eu já tô numa é é tipo o IPO do do da especial que vocês viram quantos por cento foi da empresa que eles colocaram em mercado aberto.

**Thiago Lobo Da Silva:** F.

**Gustavo Akira Uekita:** Quatro.

**Thiago Lobo Da Silva:** F.

**Erika Miwa Takahama:** Qu Трока.

**Gustavo Akira Uekita:** Esse eles abriram 4%.

**Thiago Lobo Da Silva:** Nossa,

**Luiz Morais:** Só para enricar ela musk mais

**Gustavo Akira Uekita:** Não,

**Erika Miwa Takahama:** Nossa.

**Gustavo Akira Uekita:** 4%.

**Luiz Morais:** ainda.

**Gustavo Akira Uekita:** O que que o que que os os acionistas vai fazer com 4% da

**Thiago Lobo Da Silva:** eh.

**Gustavo Akira Uekita:** empresa?

**Luiz Morais:** Mas vai ganhar dinheiro mais do que nunca. Aí com essa até que ele venda os outros 49%.

**Thiago Lobo Da Silva:** Eh,

**Gustavo Akira Uekita:** e eh a gente tava discutindo, né? Tipo, eu partil de um grupo de investimento, o pessoal tava discutindo que que eu faço% da empresa.

**Thiago Lobo Da Silva:** o P.

**Luiz Morais:** Mas eu acho que ele fez uma jogada boa ainda.

**Gustavo Akira Uekita:** O o não é tipo a gente falou,

**Thiago Lobo Da Silva:** O

**Gustavo Akira Uekita:** é só fã que comprou, é só fã do Elon que come esse negócio.

  
  

### 00:14:36

  

**Gustavo Akira Uekita:** Não é possível.

**Thiago Lobo Da Silva:** PL da empresa é 100 anos, pô.

**Gustavo Akira Uekita:** Exato.

**Thiago Lobo Da Silva:** Na receita se for no lucro

**Gustavo Akira Uekita:** É na receita, não é nem no lucro.

**Thiago Lobo Da Silva:** lá 100, 200, 300

**Gustavo Akira Uekita:** Vapo.

**Thiago Lobo Da Silva:** anos.

**Gustavo Akira Uekita:** É 200 anos de lucro para você tá pagando 200 anos de lucro da SpaceX torcendo que ela dobre a cada ano. Não tem nem como. Porque se for pensar quem dá dinheiro para SpaceX na teoria é a Starlink, né?

**Luiz Morais:** Aí todo o dinheiro daí é só especulação até hoje.

**Gustavo Akira Uekita:** Que eu Sim.

**Luiz Morais:** Só dão prejuízo.

**Gustavo Akira Uekita:** O modelo de negócio já é uma já bem especulativo,

**Luiz Morais:** Do lado do lado do business.

**Gustavo Akira Uekita:** né? Se você for ver, você gasta mais do que você gasta muito mais do que você paga para eles.

**Luiz Morais:** É, não, eu falo assim para as empresas fornecedoras até hoje só toma prejuízo,

**Gustavo Akira Uekita:** Ah, sim.

**Luiz Morais:** né, para que utilizar

  
  

### 00:15:27

  

**Gustavo Akira Uekita:** Só tão tric.

**Guilherme Malinski:** Ô,

**Gustavo Akira Uekita:** Opa.

**Guilherme Malinski:** desculpa a demora aí, galera. Prendi o Henrique na outra lá, mano. É louco. Nem vi a hora, mano. Fiquei falando um tempão lá. Opa, mesmo.

**Thiago Lobo Da Silva:** É boa.

**Guilherme Malinski:** Boa. Começar aqui que a gente já perdeu um tempão já, só para não atrapalhar muito vocês aqui também, galera. Eh, compartilhar a tela aqui. Eu vou tentar apresentar só um pouquinho do Q2. Se der tempo, eu apresento o Q3 aqui que eu mapei, tá? Que eu acabei de fazer esse exercício com contract lá. Queria fazer aqui também. Vou só ver se vai dar tempo de fazer tudo, tá?

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** Mas a gente tá aqui na terceira semana de junho. A gente coloquei que a gente finalizou a tela de residente, já terminou? Terminamos, né? A gente tá, já testamos o local, tá pronto.

**Gustavo Akira Uekita:** até que é sim.

  
  

### 00:16:15

  

**Guilherme Malinski:** É mais acompanhar agora se um produto utilizar pra gente fazer algum ajuste,

**Gustavo Akira Uekita:** É,

**Guilherme Malinski:** né?

**Gustavo Akira Uekita:** se não tiver nada de design que a Érica encontrar nas telas, no vídeo que eu mandei lá e na tela e nos prints, eu vou, é só é só esperar os testes em stagem do pessoal de orquestration.

**Guilherme Malinski:** Boa. Eu já vou, já tá disponível para eles utilizarem na na aplicação deles lá de stage, né? Essa tela aqui.

**Gustavo Akira Uekita:** Tecnicamente sim, só que eles vão ter que fazer as preparações do lado deles, né?

**Guilherme Malinski:** Certo? Tá bom. Eu já vou avisando também para lá.

**Henrique Luiz Sousa:** Ja.

**Guilherme Malinski:** Eh, você tem alguma documentação de integração?

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** Tem lá, eu acho, no Confuência,

**Gustavo Akira Uekita:** É,

**Guilherme Malinski:** né?

**Gustavo Akira Uekita:** eu vou atualizar ela para deixar tudo certinho de acordo com o que a gente implementou,

**Guilherme Malinski:** Tá

**Gustavo Akira Uekita:** mas aí já deixando tudo certinho, eu te mando o link.

**Guilherme Malinski:** boa. Obrigado. Daí eu já vou avisando a galera para eles preverem a os ajustes do lado deles lá.

  
  

### 00:17:08

  

**Guilherme Malinski:** Boa. Além dessa, a gente tem aqui a migração de widgets para biometria e documentoscopia. A gente, eu lembro que a gente tinha testado todos os de biometria aqui da última plen que a gente fez, tava na fase, se eu não me engano, e aí ficou de documentoscopia. Como que a gente tá nesse?

**Luiz Morais:** Isso. Eh, tô fazendo ajustes de responsividade. Muito provável que amanhã já encerre a questão de estejem

**Guilherme Malinski:** Tá,

**Henrique Luiz Sousa:** Что?

**Guilherme Malinski:** tá?

**Luiz Morais:** também.

**Guilherme Malinski:** E aí encerra essa iniciativa. É mais quando a galera começar a utilizar os componentes lá, testar e se tiver alteração a gente faz. Mas no geral termina também tudo.

**Luiz Morais:** Isso em produção em paralelo, né? tocando com o Thigo o teste de biometria e produção e vai precisar fazer a mesma coisa

**Gustavo Akira Uekita:** Так.

**Guilherme Malinski:** M.

**Luiz Morais:** com documentoscopia, fazer um teste de produção também, mas normalmente os ajustes já são feitos em stage mesmo, só para validá-lo e aí talvez no início da semana esse de produção de documentoscopia ainda transborde até lá em produção, mas esteja a gente encerra essa semana.

  
  

### 00:18:10

  

**Guilherme Malinski:** Boa. Perfeito. Maravilha. Aí a gente tem duas tarefas aqui que elas estão previstas pro segundo milostone de auto. A gente tem uma semana, a gente tem que entregar semana que vem. Brincadeira, tá usando. Eh, eu já vou, eu já tô falando com a Tati lá que vai escorregar. Eu já preenchi o PMO, que é uma planilha que ela tem lá de quando iniciou, quando vai terminar para ela se organizar, mas eu vou comentar com ela que não vai dar tempo por conta de política e tudo mais, tá? Eh, são elas a criação das telas aqui de renda. Uma vez que agora a gente já tá com todo o backend de integração com a certa pronto, a gente vai construir as telas de renda e fazer adaptação para esse tipo de comprovante, chamar validação da C. Envolvido nisso, tem a criação da política também,

**Thiago Lobo Da Silva:** O

**Guilherme Malinski:** tá? é uma política única que vai ser domínio de trust dessa de do resultado da política vai estar em algum point que Trust vai disponibilizar para só o orquestrador consultar. Aí uma dúvida, cara,

  
  

### 00:19:06

  

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** todo mundo me pergunta isso. Aonde fica a Decision início? Porque era para ser decision o dono

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** encapsulada dentro a A gente vai bater nela.

**Guilherme Malinski:** entende.

**Gustavo Akira Uekita:** eh, vou chamar o Trus chamando, gente.

**Guilherme Malinski:** Tá perfeito.

**Henrique Luiz Sousa:** a gente passa a abstrair de, né?

**Guilherme Malinski:** É.

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** Antes o produto precisava conhecer e agora a gente eh abstrai isso e

**Luiz Morais:** Isso.

**Guilherme Malinski:** Uma

**Henrique Luiz Sousa:** aí o produto só conhece a gente.

**Guilherme Malinski:** dúvida. Por conta que a gente tá abstraindo um resultado que decis onde tem o domínio, a gente não aumenta o tempo de de consulta desse resultado aí?

**Luiz Morais:** Irrelevante.

**Guilherme Malinski:** Não,

**Luiz Morais:** É

**Gustavo Akira Uekita:** até é bem pequeno aumento e também porque como a gente que vai

**Guilherme Malinski:** tá

**Gustavo Akira Uekita:** chamar na teoria, então eh não é uma consulta só,

**Luiz Morais:** pequeno.

**Gustavo Akira Uekita:** né? a gente, eles vão pedir pra gente executar a política e aí a gente executa.

**Henrique Luiz Sousa:** Так.

  
  

### 00:19:59

  

**Guilherme Malinski:** entendendo.

**Gustavo Akira Uekita:** Então não vai aumentar muita coisa não.

**Guilherme Malinski:** Resultado tá pronto, já consigo disponibilizar, né? É, é milissegundos ali,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** coisa muito rápida, né? Tá.

**Henrique Luiz Sousa:** E tem uma vantagem para nós que a gente passa a ter o resultado das políticas para enriquecer

**Thiago Lobo Da Silva:** Ja.

**Gustavo Akira Uekita:** Isso.

**Henrique Luiz Sousa:** o o nosso os nossos dados de biometria, documentoscopia e outros serviços, né? Então tem um ganho muito grande para nós, que é uma dor que que me incomodava bastante

**Guilherme Malinski:** boa.

**Luiz Morais:** É 100 vezes mais benefício do que custo.

**Guilherme Malinski:** Perfeito,

**Luiz Morais:** Что?

**Henrique Luiz Sousa:** antes.

**Gustavo Akira Uekita:** Sì.

**Guilherme Malinski:** perfeito. Boa. Outro que é o Cara, ainda bem que eu não passei backoffice pra gente aqui, cara. Tava até falando com a Érica. Mudou muita coisa desde o primeiro discovery até hoje, até agora a pouco aí umas horinhas atrás mudou mais coisa,

**Henrique Luiz Sousa:** Eita.

**Guilherme Malinski:** né, do do um pouco que a gente tinha mapeado lá.

  
  

### 00:20:45

  

**Guilherme Malinski:** A Érica comentou comigo, vou tem uma reunião no fim do dia só para bater o martelo final lá com a galera de de orquestração do backoffice. Qual que é a proposta que tá a gente tá construindo, o que que eles estavam pensando, tal? Eh, porque senão ia impactar, se a gente tivesse começado, ia ter que voltar e fazer ajuste pra primeira entrega. Então foi até bom ter ficado para depois. E enfim, aí a gente tem um argumento aqui também. Eu vou apresentar essas duas aqui. Se sobrar tempo eu passo no wordmap de Q3, tá?

**Henrique Luiz Sousa:** Boa. Ô Gui,

**Guilherme Malinski:** Boa

**Henrique Luiz Sousa:** eu tenho uns pontos do roadmap de Q3 aí. Qualquer coisa a gente fala depois, então.

**Guilherme Malinski:** perfeito. Show de bola. Deixa eu só pegar aqui. Vou apresentar de rend. Deixa eu compartilhar a tela aqui. Pera aí. Ó, então, depois de muita luta, muita luta mesmo para alinhar a regra, a gente fez teste de zoabilidade lá no Imperson sobre as telas de renda com o time de crédito, foi o time de people lá, se eu não me engano, para fazer os testes de zoabilidade depois de muito, ah, não, isso aí não existe, tem que pôr isso aqui, essa regra aqui.

  
  

### 00:21:54

  

**Guilherme Malinski:** Depois de muito discover difícil, é muito chato mexer com renda e principalmente o tipo de documento, regra que a gente pede o documento lá, a gente conseguiu chegar numa tela final que agrada aqui a todos os perfis e casos de uso que um cliente pode chegar aqui paraa renda, tá? Só para não assustar, é, a gente não quer ver renda nunca mais. Se tiver qualquer outro trampo de renda, a gente vai fechar o olho e vai fingir que não precisa fazer, porque, cara, foi muito chato mexer com isso aqui. Então, depois de muita luta, acho que a Érica até apagou aqui alguns estudos que ela fez, que a gente rabiscou muito esse Figma dela aqui,

**Henrique Luiz Sousa:** Угу.

**Guilherme Malinski:** mas a gente conseguiu chegar numa tela que agrada a todos, tá? O primeiro seria o componente de renda variável, tá? Então tem até um ponto importante aqui que a gente, eu e o Aquir alinhamos com o Marcelinho no imperço aí que até para você ficar sabendo que você não tava lá na só nem foi agenda, a gente trocou ideia um do lado do outro rapidão. Contracts deveria conhecer, não sei se é person através da LAP para conter essa profissão do cliente.

  
  

### 00:23:00

  

**Guilherme Malinski:** Quer comentar aí um pouco?

**Gustavo Akira Uekita:** É, é só é só para falar, pessoal. A gente conversou tanto Marcelinho, depois eu conversei com Auréo também. Então, é realmente pra gente conhecer, pra gente saber o o

**Guilherme Malinski:** Ô,

**Gustavo Akira Uekita:** a profissão dele para aí a gente apresentar as telas.

**Henrique Luiz Sousa:** A gente vai ver isso na lap, não é na na persa ou na

**Gustavo Akira Uekita:** Isso que eu tenha entendido era na era em

**Henrique Luiz Sousa:** lap?

**Gustavo Akira Uekita:** Londres.

**Luiz Morais:** Não é naquele no estado persistento.

**Guilherme Malinski:** low application, né?

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** É em Lond.

**Henrique Luiz Sousa:** Tá. É porque na person tem agravante de pode poder estar desatualizado lá, né? Mas beleza,

**Gustavo Akira Uekita:** Exato.

**Henrique Luiz Sousa:** boa.

**Guilherme Malinski:** É, pelo que eu lembro era a LAP mesmo, tá? Que eles falaram lá com a gente.

**Henrique Luiz Sousa:** Ah, beleza.

**Guilherme Malinski:** A partir da person eles iam atualizar Lap,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** sei lá, alguma coisa

**Gustavo Akira Uekita:** Isso

**Henrique Luiz Sousa:** Tá. Tá.

  
  

### 00:23:48

  

**Guilherme Malinski:** assim.

**Henrique Luiz Sousa:** Aí com isso o nosso componente vai ficar eh dependente da lap, tá? Então não dá para uma uma aplicação que não usa láp

**Gustavo Akira Uekita:** colar.

**Henrique Luiz Sousa:** utilizar o nosso componente sem que a gente faça muitas alterações do nosso

**Gustavo Akira Uekita:** É,

**Henrique Luiz Sousa:** lado.

**Gustavo Akira Uekita:** sem que a gente coloque um if e faça alguma coisa nesse

**Guilherme Malinski:** Так.

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** sentido.

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** Falou

**Luiz Morais:** Mas acho que tem a ver com isso também.

**Gustavo Akira Uekita:** isso

**Luiz Morais:** Eh, não vai tá no naquele estado persistido. Quando chega pro nosso se a gente consultar,

**Gustavo Akira Uekita:** não.

**Luiz Morais:** não vai tá lá. Então, a gente vai ter que fazer uma conduta independente.

**Gustavo Akira Uekita:** a gente teria que fazer uma consulta independente.

**Luiz Morais:** Gente,

**Gustavo Akira Uekita:** Aquela consulta lá que o Mateus estava falando antes, o Alcova lá no teve uma tr que eu falei com o Mateus Alcovo sobre o produto de que a gente ia usar como base em dentro do componente. Ele falou pra gente pegar de donas, mas eu falei que pra residência não faz muito sentido, porque seria só mais uma requisição pra pra renda faz sentido, que aí a gente teria que pegar o o night job.

  
  

### 00:24:57

  

**Gustavo Akira Uekita:** Eh, trabalho pro cara teu ritmo.

**Erika Miwa Takahama:** Паão.

**Gustavo Akira Uekita:** Ocupação. Obrigado. Tô com job na cabeceira.

**Guilherme Malinski:** Buon

**Henrique Luiz Sousa:** Mas essa informação eh o produto se tem na low dos dois, não faria sentido a gente pegar de todo mundo para é um parâmetro a menos para passar o produto.

**Gustavo Akira Uekita:** o quê? Eh, eh, não, exatamente, porque temos questões de diferença de nome sem trust. Normalmente quando você vai fazer o até daria para pegar,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** mas só que aí teriam que passar mais coisas do no micro no props, né, na custão props ou a gente teria que pegar mais coisas da long e para primeiro

**Luiz Morais:** Não, não é conão própria, é no naquele estado para essidos, eles salvam lá e a gente pega aqui. Agora isso faz sentido, né? Chegar nesse ponto, fazer essa outra pergunta relacionando com os textos. Vai ter diferença de texto paraa profissão? Porque se for, a gente vai ter que fazer na hora que vai renderizar o app. Então tem, se a gente conseguisse já fazer isso na hora que consulta estado assistido antes de renderizar nosso app, a gente já renderizaria os textos

  
  

### 00:26:16

  

**Gustavo Akira Uekita:** Ah, mas só que aí a gente faria no skeleton,

**Luiz Morais:** certos.

**Gustavo Akira Uekita:** né? Quando a gente tem o período de skeleton antes, né, que é o pré-load, pra gente pegar as informações de dodó e fazer a parte de de construção das telas, né? a gente já faz a parte de pesquisa do produto, então não tem tanto problema a gente fazer uma requisição ali, a não ser que L tem um tempo de muito superior, tem tipo 30 segundos para responder, mas eu duvido.

**Guilherme Malinski:** Boa. Eh, e aí, provavelmente, por conta disso, vai, essa tela vai aparecer com frequência aqui antes de iniciar também, dependendo a tela. Não sei como que vai funcionar, se vai ser antes, vai ser depois, mas a gente já tem essa tela de loading aqui também para carregar o componente. Boa, a primeira que eu vou passar é a de renda variável, tá? Ela compõe a profissão autônomo, profissional liberal e o empresário. A gente conseguiu consolidar as regras dessas três

**Luiz Morais:** Agora, antes de antes de passar muito, Gay,

**Guilherme Malinski:** professores.

**Luiz Morais:** eh o esse aí vai ser a identidade, o estilo mesmo, esse loading meio mais vertical,

  
  

### 00:27:21

  

**Guilherme Malinski:** Sim,

**Luiz Morais:** porque nós já temos um load do do orquestrador,

**Guilherme Malinski:** sim.

**Luiz Morais:** que é a bolinha. O nosso load já é outra bolinha com mais desenhos. Essa daí seria outro tipo de

**Erika Miwa Takahama:** Esse daí, na verdade, é o skeleton.

**Luiz Morais:** load.

**Erika Miwa Takahama:** É para quando é um um carregamento de uma página que vai ser rápido assim. Eh, se for demorar mais, eu tinha colocado como uma regra de aí sim cair no nosso loading padrão.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** Так.

**Erika Miwa Takahama:** Acho que em residência já tá assim, né?

**Gustavo Akira Uekita:** Acho que eu tenho que ver se eu executei essa última parte aqui, porque eu tinha feito do skeleton antes de aparecer os datos do load,

**Erika Miwa Takahama:** Ah, tá.

**Gustavo Akira Uekita:** mas vou vou lá ver. Se não tiver, eu executo já em já como r já na parte de renda já junto, mas como o a parte da chamada para tr é bem rápido, então não passa para o tempo de testar isso.

**Guilherme Malinski:** Boa. Na renda variável, ele é bem parecido com o componente de residência, tá? Vai ter aqui um o envio do comprovante de renda variável.

  
  

### 00:28:23

  

**Guilherme Malinski:** as duas regras aqui que a gente aceita o extrato bancário de conta física ou jurídica dos últimos 90 dias e se ele atua como motorista de aplicativo, ele tem que enviar os últimos seis meses do relatório do aplicativo dele aqui, tá? A gente já pensou em um cenário também no qual se ele possui uma renda fixa, ou seja, ele selecionou por enganao a profissão dele lá no deforme de aquisição no qual a gente vai conseguir coletar a profissão dele, ele também consegue se beneficiar e entender qual que é o comprovante que ele tem que enviar sem da gente gerar um refluxo para trocar a profissão e jogar ele paraa outra tela. Beleza? Então ele consegue ver aqui as regrinhas pro renda fixa, o que que ele teria que nos enviar, tá? Você é só num cenário que ele, p\*\*\*, cara, não é, não tenho renda variável, eu tenho uma fixa também, ele já sabe o que que ele pode enviar ali pra gente. Beleza? Eh, no tipo de renda variável,

**Gustavo Akira Uekita:** Угу.

**Guilherme Malinski:** no qual ele tem uma renda que ela não é fix, não vende um extrato de olerite, o único formato aceito que o time de crédito que analisa esse tipo de renda aceita é o PDF.

  
  

### 00:29:27

  

**Guilherme Malinski:** Se ele manda uma foto, se ele manda um print, se ele manda qualquer outro tipo de coisa, ele é muito mais passível de fraude do que um PDF, de um extrato do relatório do banco. Isso tem já tem os padrões, tirar foto da tela, eles não aceitam, é refluxo na certa pro cliente mandar em formato PDF, tá? Então isso aqui é o a gente aí aceitar todos os tipos aqui e aí no na última conversa eles falaram que tem que ser só

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** PDF aqui. Beleza? E a gente pode aceitar no máximo até seis arquivos permitidos. Isso porque o relatório da Ober ele emite mês a mês com arquivos separados e não um único só. Então a gente descobriu isso na última agenda também, tá? Fala aí,

**Henrique Luiz Sousa:** É, a gente vai forçar o PD.

**Guilherme Malinski:** Henrique.

**Henrique Luiz Sousa:** PDF, mas nada impede do cara gerar um PDF da foto, né?

**Guilherme Malinski:** Exato.

**Gustavo Akira Uekita:** Ja.

**Guilherme Malinski:** A gente levantou esse ponto também.

**Henrique Luiz Sousa:** Então, é, faz. E aí, pensando nisso,

**Luiz Morais:** aqui.

**Henrique Luiz Sousa:** faz sentido a gente dificultar, a gente colocar essa barreira?

  
  

### 00:30:24

  

**Luiz Morais:** tavain

**Guilherme Malinski:** É que hoje já mitiga muito, eles falaram lá,

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** hoje mitiga muito pro pro cara que ele entende que ele tem que ir lá no banco do Itaú,

**Luiz Morais:** aqui.

**Guilherme Malinski:** pegar o extrato bancário e ele tem que subir em formato PDF para liberar aqui pra gente do que ele tirar um

**Henrique Luiz Sousa:** Hum. Entendi,

**Luiz Morais:** Mas por aplicativo hoje tudo,

**Henrique Luiz Sousa:** entendi.

**Guilherme Malinski:** print.

**Luiz Morais:** Gui, por aplicativo normalmente é é imagem.

**Henrique Luiz Sousa:** Eh,

**Luiz Morais:** Quando eu quando eu compartilho qualquer comprovante dos meus bancos, é tudo imagem.

**Thiago Lobo Da Silva:** Ah,

**Luiz Morais:** Dificilmente é PDF.

**Henrique Luiz Sousa:** mas acho que você consegue solicitar para gerar para você por e-mail, não consegue?

**Guilherme Malinski:** PDF.

**Luiz Morais:** É,

**Guilherme Malinski:** Acho que sim.

**Luiz Morais:** éim,

**Thiago Lobo Da Silva:** Não,

**Henrique Luiz Sousa:** Ja.

**Thiago Lobo Da Silva:** mas tudo tudo que você quiser ele gera um PDF também.

**Luiz Morais:** mas acho que dificulta um pouco,

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** É que aí tem um ponto que eles pode

**Luiz Morais:** né?

**Erika Miwa Takahama:** Só para só

  
  

### 00:31:06

  

**Thiago Lobo Da Silva:** Não, mas vai, mas não é tipo Pix,

**Henrique Luiz Sousa:** deixa eu ver

**Thiago Lobo Da Silva:** né? O extrato realmente geralmente é PDF

**Erika Miwa Takahama:** eh se eu comentar extrato,

**Guilherme Malinski:** falar

**Thiago Lobo Da Silva:** mesmo.

**Henrique Luiz Sousa:** aqui.

**Erika Miwa Takahama:** elas preferem que seja PDF porque elas conseguem ver entrada e saída dentro de mês. Se for só print, pode ser que não pegue direito todos os essas transações,

**Thiago Lobo Da Silva:** Uhum.

**Erika Miwa Takahama:** né, da conta.

**Gustavo Akira Uekita:** Ora

**Guilherme Malinski:** tira foto, tira um print da semana lá. tá? Que tira outro outro outro da semana inteira do mês e aí fica aquelas 60 imagens para uma análise, entendeu? Eles comentaram dessa necessidade

**Henrique Luiz Sousa:** Uhum. É,

**Thiago Lobo Da Silva:** M.

**Henrique Luiz Sousa:** eu pedi o extrato aqui no meu banco,

**Guilherme Malinski:** também.

**Henrique Luiz Sousa:** foi PDF mesmo. É isso

**Guilherme Malinski:** E aí é mais por essa necessidade, tá? E aí pensando no motorista de aplicativo, a Uber também ela emiti lá,

**Henrique Luiz Sousa:** mesmo.

  
  

### 00:31:49

  

**Guilherme Malinski:** só que ele emiti um separado do outro, por isso que é seis o permitido aqui, tá? E aí a gente tem que criar essa regrinha em cima aqui. Formato aceito só PDF. Quando ele abre a permissão para acessar os arquivos, deve aparecer apenas o formato em PDF aqui para ele, tá? A gente fez no de residência lá para permitir o JPEG, PNG e o PDF aparecer na galeria. A gente envia essa informação e ele busca o formato. Belê?

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** Eh, uma vez que eu anexo, fica o botão liberado para subir mais um arquivo aqui. Se eu anexo dois de uma vez, ele aparece o loading aqui, um só, um loading só, né? No momento que ele carrega, carrega um embaixo do outro bonitinho aqui com o nome do arquivo, que é o que vê da galeria dele lá, bonitinho o tamanho. Ah, o tamanho máximo permitido aqui é acho que é 10, né, Luiz? Você tinha me passado, é alguma coisa assim que acredita se permite, né? Sei lá, me passa.

**Luiz Morais:** 10 MB,

**Guilherme Malinski:** Boa. É

  
  

### 00:32:47

  

**Luiz Morais:** na verdade 10 MB é de documents de dar certa eles eles falam que o

**Guilherme Malinski:** isso.

**Luiz Morais:** default se você não passar é 10, mas em nenhum momento da documentação eles falam de existir um limite, mas o def se você não passa, é 10.

**Guilherme Malinski:** Boa. Isso aqui é bom por um por um lado C10 também,

**Gustavo Akira Uekita:** Okay.

**Guilherme Malinski:** porque eles falam que tem caso lá que não sei se foi verdade, mas a falou que já chegou tipo 50, 40 foto lá para eles poderem analisar de um comprovante de renda que o cliente foi tirando foto de tudo que ele tinha lá e assim era um arquivo gigantesco. Então isso aqui já mitiga um pouco também,

**Thiago Lobo Da Silva:** Угуm.

**Guilherme Malinski:** tá? Isso aqui para cada arquivo, tá? Para cada um. Bom, se der erro aqui, ultrapassou. Tem, já tem um cenário de erro aqui também, igual tem no de residência, tá? Essa tela aqui ela já existe, tá? Pra gente construir em residência. Se ultrapassou, já tem um cenário de erro aqui também.

  
  

### 00:33:39

  

**Guilherme Malinski:** Boa. Eh, uma vez que eu envio todos os arquivos e clica em enviar o comprovante, o cenário aqui é o mesmo, tá? Vai ter aqui os cenários que a gente tá prevendo pro caso do OCR. Ele não tem muita regra ainda na tela de experiência porque a gente não construiu o driver. a gente não sabe até onde a certa consegue ir pelo crio com regra pra gente poder já gerar um refluxo em tela pro usuário enviar o novo antes da gente seguir na esteira, tá? Então essa tela aqui é que nem a gente fez em residência. Por enquanto, dado que não tem o CR, ela entra em standby mesmo. A gente não vai ter como utilizar porque não tem a flag de OCR para lá. Beleza? Um ponto até aqui. Enviou. Independente se foi aprovado ou recusado, vai ver a mesma tela de sucesso, porque a gente não pode deixar claro aqui o que que deu de reprovado ou aprovado pro se for um fraudador, né? Então é isso aí. Tem a experiência da ESCTP aqui do lado, tá? Para complementar tudo que eu já passei. Aí a gente vai para de componente renda fixa, tá?

  
  

### 00:34:46

  

**Guilherme Malinski:** Ele abrange aqui o assalariado, funcionário público, aposentado e pensionista. O único ponto é, a gente teve que criar três cenários aqui para cada tela, mas eles não mudam muito o comportamento da renda fixa, eles mudam só o label de descrição paraa regra, tá? Eles não mudam, tipo, ah, uma tem botão, outra não tem. A renda fixa, ela vai ter o mesmo formato de estrutura, só vai mudar o texto para cada um por conta da regra. A gente não queria deixar as três em uma só porque ia ficar muita regra, muito detalhe.

**Henrique Luiz Sousa:** Esque

**Guilherme Malinski:** O cliente poderia se perder porque o cliente já não lê regra nenhuma, né? Ninguém lê hoje. Então quanto menos coisa na tela, melhor para ele ler o que tem e ou não ler nada, né? ou ele lê um pouco ou não lê nada, porque a maioria é isso, vê muito texto, já não lê, vai embora pra frente, tá? Vou passar muito rápido aqui, só para não perder muito tempo, tá? O assalariado do CLT é o mesmo comportamento de início. Aqui a regra dele é o olerite do último mês ou ele pode enviar o documento do aplicativo social doméstico do último mês também que é lá que ele consegue extrair um relatório do último mês dele pelo aplicativo.

  
  

### 00:35:52

  

**Guilherme Malinski:** E tem esse nome feio mesmo, esse aplicativo é social doméstico, eu não sabia que ele existia e ele é bem simplesinho de mexer assim também para extrair esse relatório. Beleza? a gente aceita no máximo aqui até três arquivos permitidos, porque uma vez que ele tem uma renda, elas explicaram lá, mas a gente nem entrou muito no detalhe, que é tem CLT que ele ganha por horas e aí dependendo tem um mês que ele ganhou por mais horas, daí entra em hora extra, né? hora extra ou horas a mais trabalhadas ali, um mês vai est diferente do outro. E aí, nesses cenários, o próprio cliente entende, elas falaram, né, que ele pode enviar mais de um olerite ali porque ele ganhou um pouco mais no mês passado, no mês retrasado. E por que três arquivos, né? Porque daí nesses cenários elas aceitam até 90 dias ali os extratos para enviar. A gente não detalhou essa informação porque o público é pequeno, ia gerar mais confusão pro público principal que é o olerite do último mês. E se o cara já atinge a renda dele, considerando a renda extra do último olerite que ele enviou, tá certo?

  
  

### 00:37:01

  

**Guilherme Malinski:** A gente não precisa ver os estratos anteriores para ver se se mantém, tá? Só para alinhar o contexto com todos. Beleza? O comportamento de envio é o mesmo, tá? clica aqui. Aí o extra que vai ter para todas de renda fixa é você quer comprovar uma renda extra. Ah, óca que depois a gente troca, tá? Acho que nós seis aqui, a gente deixa só com três aqui, ó, depois só para não confundir.

**Erika Miwa Takahama:** Ah, verdade.

**Guilherme Malinski:** Tem problema aí. Bom, uma vez que ele anexa o oler do último mês dele aqui, vai aparecer uma tela perguntando se ele quer comprovar uma renda extra dele aqui. O porquê a gente tem CLT, que também tem uma renda variável dele ali, certo? Ele pode ter um aluguel, ele pode ter uma uma ele pode, sei lá, vender doce, pode trabalhar de Uber no final de semana, ele pode ter alguma renda extra ali.

**Henrique Luiz Sousa:** Так.

**Guilherme Malinski:** E se ele quiser complementar a operação de renda dele, ele pode enviar também da mesma forma a mesma regra lá de cima da renda variável, o extrato bancário de conta física ou jurídica dos últimos 90 dias ali, tá?

  
  

### 00:38:08

  

**Guilherme Malinski:** Se ele clicar em quero comprovar, a gente libera o modal para ele enviar até três arquivos permitidos aqui, tá? Porque a gente só quer pegar o extrato bancário dele aqui. Se ele clicar em não quero comprovar, ele só pode enviar o primeiro comprovante que ele anexou aqui. Ele segue a vida aqui na esteira. Beleza? Por que que a gente gera esse comportamento de obrigar a ele selecionar uma opção aqui? para ele entender o que que tá acontecendo e se ele tem uma renda extra, ele já pensar enviar aqui pra gente antes da gente entender lá em renda que, p\*\*\*, cara, não bateu sua renda mínima, você tem que me enviar mais um pouquinho. Então, a gente já tenta antecipar um pouco aqui. E aí a gente vai trabalhando aqui, né, sobre o que é autoidentificado a experiência do cliente, a gente vai trabalhando nessa tela, beleza? A gente pensou em criar duas, foi muito difícil essa tela, nossa senhora. Foi quase a última que a gente fez a alteração, mas é esse esse é o comportamento dela, beleza? Uma vez que ele quer comprovar e anexa um outro arquivo, a gente tem ensinar aqui.

  
  

### 00:39:13

  

**Guilherme Malinski:** Não, mas depois a gente vê aqui que é quando eu quero comprovar.

**Erika Miwa Takahama:** Eu acho que tá só tá cortado.

**Guilherme Malinski:** Oi.

**Erika Miwa Takahama:** Perdão. Acho que a tela aumentou e

**Guilherme Malinski:** Ah, tem que descer. Ah,

**Erika Miwa Takahama:** cortou.

**Guilherme Malinski:** tá.

**Erika Miwa Takahama:** Essa aqui, né?

**Guilherme Malinski:** Isso. Nossa, eu não tenho permissão nem para descer o bagulho, mano. Os caras são f\*\*\* do Figma. Não consigo nem mexer na tela, mano, para descer para baixo. Tá bom. Mas eh uma vez que ele quer comprovar, ele anexa aqui um arquivo lá da galeria, igualzinho, do mesmo formato, e ele pode anexar aqui um

**Erika Miwa Takahama:** Eh,

**Guilherme Malinski:** arquivo.

**Erika Miwa Takahama:** posso só adicionar um comportamento que talvez seria interessante pra gente ver, te colocar aí de se a a quando a pessoa clica em quero comprovar

**Guilherme Malinski:** Pode

**Erika Miwa Takahama:** eh scrolar para esse esse componente selecionar o arquivo. para que ele fique claro de visualizar, né, que ele tem que adicionar lá embaixo.

  
  

### 00:40:05

  

**Guilherme Malinski:** descer sozinho, né? Você fala:

**Erika Miwa Takahama:** Isso. Eu anoto isso aí também,

**Guilherme Malinski:** "É

**Erika Miwa Takahama:** se a gente conseguir colocar. Iss é ótimo.

**Guilherme Malinski:** boa, Gustav\! que não fica só balançando a cabeça. Não dá. Só não se não manja o trampo que dá. Ele deve tá pensando

**Gustavo Akira Uekita:** Ah, não.

**Guilherme Malinski:** assim.

**Gustavo Akira Uekita:** Tô pensando em outros detalhes. Eu tô pensando mais em backend agora.

**Guilherme Malinski:** E aí, Érica? Acho que eu lembrei aqui também outro ponto, cara. Acho que aqui o formato devia ser PDF só também, né?

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** Essa renda aí.

**Gustavo Akira Uekita:** só

**Erika Miwa Takahama:** Ah, é verdade.

**Guilherme Malinski:** Que que você acha? É, né?

**Gustavo Akira Uekita:** pô

**Guilherme Malinski:** Também,

**Erika Miwa Takahama:** É, faz sentido.

**Guilherme Malinski:** tá?

**Erika Miwa Takahama:** Faz sentido.

**Guilherme Malinski:** A gente deixa PDF também aqui depois.

**Erika Miwa Takahama:** Vou trocar aqui.

  
  

### 00:40:46

  

**Guilherme Malinski:** Obrigado. Lembrei agora só. Boa. Beleza. Envia mesmo comportamento do de renda variável, tá? E aí tem o desktop aqui do lado também. Pro funcionário público. Mesma regra do de assalariado CLT. A única coisa que a gente faz é dar o detalhe da profissão que ele é aqui em cima, tá? Para ele não não se esquecer, tá? Paraa renda fixa. Então tem um assalariado CLT. Eu tenho que falar para ele que ele é um assalariado CLT ali para ele se encaixar ali na na profissão dele e o de profissional liberal, profissional funcionário público também. Beleza? Não muda nada aqui de tela, só muda o texto título aqui. Aí tenho de aposentado e pensionista. O aposentado e pensionista a gente quer o extrato do último mês do aplicativo meu INSS que ele tem que pegar lá, tá? Então esse é o detalhamento único que a gente precisa ter. Ele já se encontra para conseguir enviar aqui pra gente. Beleza? Aí aqui acho que é um arquivo só.

  
  

### 00:41:53

  

**Guilherme Malinski:** Elas foi elas que comentaram para deixar três, né? Não lembro agora.

**Erika Miwa Takahama:** Foi,

**Guilherme Malinski:** Pior que foi mesmo.

**Erika Miwa Takahama:** mas foi por causa do olerite, né? Talvez o extrato não,

**Guilherme Malinski:** Eh,

**Erika Miwa Takahama:** o do NSS talvez não precise.

**Guilherme Malinski:** é. Vamos deixar um só também, por favor.

**Erika Miwa Takahama:** É,

**Guilherme Malinski:** Ah,

**Erika Miwa Takahama:** podemos.

**Guilherme Malinski:** deixa três aí. Não, vamos deixar três, tem problema.

**Erika Miwa Takahama:** É, acho que segurança é exato.

**Guilherme Malinski:** Se virar um problema, a gente acompanha depois, aí a gente não tem problema. Beleza? É isso que muda, tá galera? No geral é tem esse e para todos vão ter o aquele componente que eu comentei,

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** tá? Se ele tiver renda, isso aqui também entra um pouco. Se tiver renda extra aqui também, ele vai poder anexar uma renda extra para poder seguir na esteira aqui. Beleza? Esse é o comportamento que muda ali do renda variável pro fix.

  
  

### 00:42:40

  

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** Beleza? Vocês têm algum ponto, preocupação, alguma dúvida?

**Gustavo Akira Uekita:** Eh, eu tenho uma a gente vai ter que marcar alguma coisa nesse sentido

**Guilherme Malinski:** Pode falar.

**Gustavo Akira Uekita:** para que para esse segundo comprovante que é assim ter o primeiro comprovante, o segundo comprovante, é, tô pensando mais em backend mesmo, tipo se a gente vai ter que fazer algum tipo de marcação para explicar que é um comprovante extra de uma renda extra ou se a gente pode ou a gente deixa tudo na mesma análise.

**Luiz Morais:** pelo tipo lá,

**Gustavo Akira Uekita:** E a por é é que o tipo de

**Luiz Morais:** pelo tipo pelo tipo de de documento abaixa

**Gustavo Akira Uekita:** documento vai ser o mesmo, né? Se a gente for pensar, é um como statement de qualquer forma,

**Luiz Morais:** não.

**Gustavo Akira Uekita:** só que ele vai ser duas coisas diferentes, né? Que é uma renda extra e é uma e a renda principal do

**Luiz Morais:** É,

**Gustavo Akira Uekita:** cara.

**Luiz Morais:** boa pergunta é se a gente tem que persistir essas informações.

**Gustavo Akira Uekita:** É, não. Sim. É isso que eu tô perguntando. Se é é pra gente se a gente tem que saber que aquilo ali é um é o comprovante da renda principal ou da renda secundária, eh, extra caso para

  
  

### 00:43:45

  

**Guilherme Malinski:** Cara, seria seria importante a gente conseguir saber depois.

**Gustavo Akira Uekita:** ou Hum.

**Guilherme Malinski:** Fica muito ruim.

**Gustavo Akira Uekita:** Então, beleza. Então é outra, tem esse ponto, né? por causa que aí a gente tem que uma fazer uma marcação de

**Guilherme Malinski:** Eu

**Gustavo Akira Uekita:** hum

**Luiz Morais:** Agora baixando essa categoria aí,

**Gustavo Akira Uekita:** M.

**Luiz Morais:** se é esses dois tipos apenas ou precisa mais tipos

**Guilherme Malinski:** acho que só os dois, cara,

**Luiz Morais:** específicos.

**Guilherme Malinski:** porque quando a gente for precisar de alguma métrica, alguma análise sobre quantos comprovantes ainda extra estão sendo anexados, quantos o qual fo eh qual que é o formato Mato que está sendo anexado a sendas extras. Aqui vai ser essa PDF aqui, né? Esqueci. Já, já tô me perdendo aqui na

**Luiz Morais:** Mas o Tipo, vocês não prevê, por exemplo,

**Guilherme Malinski:** análise.

**Luiz Morais:** consultas, quantos estão comprovando renda com Uber? Não prevê nada nesse sentido, não,

**Guilherme Malinski:** Ah, não, isso daí vai ser devolvido lá com o OCR,

**Luiz Morais:** né?

**Guilherme Malinski:** né?

  
  

### 00:44:40

  

**Guilherme Malinski:** A gente vai conseguir saber lá do OCR, dar certo depois, né, do formato. Mas aqui é legal a gente saber se ele tá qual que foi o primeiro envio e qual que foi de renda

**Gustavo Akira Uekita:** e,

**Guilherme Malinski:** extra, entendeu?

**Gustavo Akira Uekita:** tá? Então, eh, vai ter algumas diferenças pra gente, né, no backend. A gente vai ter que marcar ess quem, qual é a renda principal, qual é a renda secundária. Eh, tá. É, de resto não tem muita pergunta

**Luiz Morais:** um aí a na hora de implementar a gente troca

**Gustavo Akira Uekita:** não.

**Luiz Morais:** ideia.

**Gustavo Akira Uekita:** A gente analisa qual vai ser o melhor caminho para marcar. Tem que tá de acordo com a política também, né? Se a política quiser diferenciar, né?

**Luiz Morais:** Вот

**Gustavo Akira Uekita:** Qual é o documento de qual a renda principal,

**Guilherme Malinski:** É,

**Gustavo Akira Uekita:** qual a renda secundária,

**Guilherme Malinski:** é isso,

**Gustavo Akira Uekita:** né?

**Guilherme Malinski:** sabe? Porque se eles precisarem de algum parâmetro sobre renda fixa, que por exemplo, a fixa é o olerite, a gente aceita um PNG, JPEG e PDF.

  
  

### 00:45:38

  

**Guilherme Malinski:** Por quê? E a gente recebe um documento em papel mesmo assim, né, sobre o olerite ainda. Tem tem cenários que é assim que eles recebem lá em crédito ainda e ele tem que tirar uma foto para poder enviar. Então, para cada um ele vai existir uma regra na política, né?

**Gustavo Akira Uekita:** Hum.

**Guilherme Malinski:** Então, se a gente receber algum

**Gustavo Akira Uekita:** Então eu teria que eles teriam que saber se é um olherite,

**Guilherme Malinski:** parâmetro,

**Gustavo Akira Uekita:** se é tá eh tá

**Guilherme Malinski:** isso, isso vai devolver pelo

**Gustavo Akira Uekita:** beleza.

**Guilherme Malinski:** CR.

**Gustavo Akira Uekita:** Então eles se eles conseguem se virar lá com as informações dá

**Luiz Morais:** Mas é, mas nós nós podemos mandar só metadados que vem do OCR ou eles vão fazer,

**Gustavo Akira Uekita:** certo.

**Luiz Morais:** a gente precisa ver o que vai ser trocado. né? Se vai relacionar com algo de docum, se a gente teria que mudar os tipos de documents lá ou se apenas aqueles metadados que a gente manda no evento já é suficiente. Eh,

**Gustavo Akira Uekita:** C.

**Luiz Morais:** pega os metadados do OCR e manda no evento, já é suficiente.

  
  

### 00:46:29

  

**Luiz Morais:** Ou se eles fazem uma consulta em documents, porque se for só pelo OCR, OK, a gente manda por evento, paraa política, beleza, mas para consultar não é legal. Se precisar de relatório futuro, o OCR vem como metadados, eles, a consulta não faz indexação, não é performática, pode travar se fizer consultas pesadas.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** Seria bom se soubesse se vai ter algum tipo de consulta futura pra gente já preparar é um modelo eh prevendo essas consultas futuras, porque a consulta persistindo que vende CR pode travar.

**Gustavo Akira Uekita:** Apesar de essas

**Guilherme Malinski:** Consulta. Uma dúvida, tá? Rapidinho. Hugo. Consulta futura que você fala é de alguém buscar olhar esses documentos que foram

**Luiz Morais:** Isso. Se precisa de algum relatório, alguma consulta para saber naquele mesmo caso lá,

**Guilherme Malinski:** enviados.

**Luiz Morais:** quantas pessoas estão eh comprovando com Uber, por exemplo, para fazer essa consulta pelos dados do OCR, a performance é muito pesada.

**Gustavo Akira Uekita:** É, mas nesse caso não é melhor.

**Luiz Morais:** Aí você prevê que vai, a gente prepararia um modelo diferente, porque assistiria em algum lugar em trust ou do colocaria alguma flag para que futuramente já tivesse tranquilo fazer esse tipo de consulta,

  
  

### 00:47:37

  

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** viu?

**Gustavo Akira Uekita:** uma mais uma indagação aí, tipo, quando você vai analisar o nosso banco de document trust é um ADTP, né, de transação. É melhor deixar essas responsabilidades pro RIDESH, já que a gente emite o evento, então a gente eles poderiam pegar os dados por

**Luiz Morais:** você pode consultar lá pelo RIDES também, mas enfim,

**Gustavo Akira Uekita:** lá.

**Luiz Morais:** eh, se você prevê, seria bom pra gente já preparar alguma coisa que fique mais fácil para formar a consulta no futuro. Se não, a gente pode necessitar de uma refatoração um pouco pesada, mas se não tem essa informação,

**Gustavo Akira Uekita:** É,

**Luiz Morais:** pode deixar isso pro

**Gustavo Akira Uekita:** é,

**Luiz Morais:** futuro.

**Gustavo Akira Uekita:** não tem tanto, não tem tanto impacto no operacional, né? Você pensando é mais para para é mais para

**Luiz Morais:** É, na entrega atual, nãoia mais uma escalabilidade futura mesmo,

**Gustavo Akira Uekita:** uma exato.

**Luiz Morais:** deixar escalável.

**Gustavo Akira Uekita:** Principalmente relatórios e etc. Mas se for pegar relatórios por truste também.

**Guilherme Malinski:** Tá aí tem que prever se eu vou realmente ter esses dados analíticos para consultar estão falando qu solerites.

  
  

### 00:48:41

  

**Luiz Morais:** Seria bom,

**Gustavo Akira Uekita:** É

**Luiz Morais:** seria bom você prever, tá? Evitar um custo de refaturação futura.

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** Se não conseguir, não tem problema. a gente pode fazer assim e seria eh não seria ruim difícil fazer isso futuramente.

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** É, não, não é tipo, é uma refaturação até que bem grande, entre aspas. Mas não é nada que fosse não é crítico,

**Guilherme Malinski:** Aí a refatoração que vocês estão fazendo é para gente de alguma forma internamente conseguir

**Gustavo Akira Uekita:** né?

**Guilherme Malinski:** gravar os os documentos. Qual é o for qual é o tipo de

**Luiz Morais:** O custo agora seria bem quase irrisório da gente colocar em algum lugar com modelo específico

**Guilherme Malinski:** documento?

**Luiz Morais:** esperando isso. Aí se a gente precise de uma forma diferente,

**Guilherme Malinski:** O modelo do quê?

**Luiz Morais:** futuramente a gente teria que refaturar, fazer um uma transformação de dados, mudar algumas consultas,

**Guilherme Malinski:** Qual o modelo do

**Luiz Morais:** algumas modelo de de dados,

**Guilherme Malinski:** quê?

**Luiz Morais:** da forma que ele essas informações seriam persistidas. Porque pelo se você disser não trouxer uma previsão, o que que a gente vai fazer?

  
  

### 00:49:38

  

**Luiz Morais:** Vai persistir o que vem do OCR. Dessa forma ela é rápido para agora, muito rápido, mas futuramente para consultar ela é bem lenta, mesmo mandando pro RIDES, até aquelas consultas que trava, que a pessoa passa uma hora processando. Aí pode ter esse curso no futuro de consultas que demoram demais se a gente não pensar nisso agora. Mas se não tem essa informação, não faz sentido ficar amarrando por isso também.

**Gustavo Akira Uekita:** É

**Luiz Morais:** Pode

**Gustavo Akira Uekita:** sim.

**Guilherme Malinski:** Mas a gente, já que o custo é pequeno da gente incluir agora, não faz sentido. Tiro para ver

**Luiz Morais:** seguir.

**Gustavo Akira Uekita:** Eh, é e se for pensível prever, né? Por exemplo,

**Guilherme Malinski:** já.

**Gustavo Akira Uekita:** a questão é mais a gente pensando se vai ter alguma chamada para fazer algum relatório por trusth, se a gente vai ter que fazer alguma consulta mais pesada em relação a esses dados.

**Luiz Morais:** O custo é menor, mas não é pequeno também, né?

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** também.

**Gustavo Akira Uekita:** é bem.

**Guilherme Malinski:** Não, acho que não.

**Luiz Morais:** Mas tem que fazer sentido.

**Guilherme Malinski:** Acho que agora não.

**Luiz Morais:** Tem que fazer sentido também,

  
  

### 00:50:32

  

**Guilherme Malinski:** Tá.

**Luiz Morais:** porque a gente vai ter que Boa,

**Guilherme Malinski:** Eu acho que agora não,

**Luiz Morais:** então

**Guilherme Malinski:** porque eu tô pensando aqui,

**Luiz Morais:** beleza.

**Guilherme Malinski:** cara. Porque o uso ele seria mais pra gente de produto entender o comportamento do componente,

**Luiz Morais:** Então, então deixa pro futuro.

**Guilherme Malinski:** sabe? Quando houver uma necessidade a gente volta aqui e prever com uma iniciativa, tá? Disso porque o tempo tá curto.

**Luiz Morais:** Melhor

**Guilherme Malinski:** Se vocês falarem que realmente vai ser menor, mas ainda existente um esforço para isso, é melhor a gente ver depois. Legal. Boa provocação aí, galera. Acho que faz sentido,

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** sim.

**Gustavo Akira Uekita:** mas aí me vem outra pergunta. A gente então tem que entregar o CR antes de para ter finalização, né? Então, a gente vai ter que entregar o CR junto paraa política conseguir identificar qual é o tipo de de comprovante é um pré-requisito.

**Luiz Morais:** É, vamos prquisito, né?

**Guilherme Malinski:** Não quero falar disso agora.

**Luiz Morais:** O bloco que bloqueio

**Guilherme Malinski:** Ah, mano, pior que é, cara, porque a gente tá vendo ainda a performance do CR.

  
  

### 00:51:25

  

**Luiz Morais:** aí,

**Guilherme Malinski:** Ele foi, ela foi muito ruim quando a gente compara com a nossa base aqui, né, a gente fazendo análise e a gente

**Luiz Morais:** mas aí precisa de um benk de se a gente tiver pelo menos a os payloads do OCR,

**Guilherme Malinski:** tá

**Luiz Morais:** já a gente já consegue avançar.

**Gustavo Akira Uekita:** É, o problema é que se esse Ah,

**Luiz Morais:** Problema é se não contratar,

**Gustavo Akira Uekita:** tá

**Luiz Morais:** se a gente quiser para aquele OCR mudar depois, né?

**Guilherme Malinski:** o bom é a gente não tem eh volume mínimo para utilizar o OCR com eles

**Gustavo Akira Uekita:** Так.

**Guilherme Malinski:** lá. É só o custo fixo. A gente usa, paga um custo fixo, acho que é 80 centavos que tá agora cada OCR. E eles devolvem pra gente, né?

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** O que a gente quer fazer, que eu tô esperando o Richard liberar o ambiente aqui para mim ainda, é testar em PROD e mandar pela API os 200 documentos lá, 95 de renda, acho que 105 de residência para eles pela PI de Prod lá. Eles não vão ter custo nisso pra gente fazer um benchmark de tempo de

**Luiz Morais:** Eu

  
  

### 00:52:27

  

**Guilherme Malinski:** resposta pela PI de Prod mesmo, fazer todos esses testes do nosso lado, a gente levantar as análises que eles não fizeram do lado deles aqui em risco para ver se faz sentido contratar o OCR, tá?

**Luiz Morais:** achei bem alto,

**Guilherme Malinski:** Eu já vi também.

**Luiz Morais:** viu? recibente lá já

**Guilherme Malinski:** Achei caro. Também achei caro.

**Luiz Morais:** foi

**Guilherme Malinski:** Chamo muitos caros.

**Gustavo Akira Uekita:** Sim,

**Guilherme Malinski:** Muitos caros. Porque tem tem 20 segundos.

**Luiz Morais:** e bem alto o tempo também, o os tempos de resposta,

**Guilherme Malinski:** Caixa

**Gustavo Akira Uekita:** é um tempo. Eh, pera,

**Luiz Morais:** a maioria dos dos ocrissos,

**Guilherme Malinski:** alta.

**Gustavo Akira Uekita:** mas a gente outras validações,

**Luiz Morais:** OK? que ele faz outras outras consultas mais e pesquisar a maioria dos OCRs é 200

**Gustavo Akira Uekita:** consultas, né?

**Luiz Morais:** mos bons.

**Guilherme Malinski:** É.

**Gustavo Akira Uekita:** Mas ainda a gente a gente tem que trabar em consideração que também era ambiente de stage que a gente testou,

**Guilherme Malinski:** Eu

**Gustavo Akira Uekita:** etc., não conseguiu na hora em produção, né?

  
  

### 00:53:13

  

**Gustavo Akira Uekita:** Então pode ser que tenha uma melhora de performance, mas

**Guilherme Malinski:** acho que não,

**Luiz Morais:** É,

**Guilherme Malinski:** que o back test lá mesmo que eles fizeram lá já foi esse mesmo tempo aí que você falou 20 segundos aí.

**Gustavo Akira Uekita:** eh

**Guilherme Malinski:** 25 segundos a mesma coisa.

**Luiz Morais:** é óbvio demais, bastante.

**Gustavo Akira Uekita:** beleza. Então eu não fiz o teste errado.

**Guilherme Malinski:** É,

**Gustavo Akira Uekita:** Super bem.

**Guilherme Malinski:** não certinho. Acho que vai ser isso mesmo. Mas eh a gente queria ver outro fornecedor, mas pelo tempo talvez não vai dar. Pelo que eu vi com Vitinho também, uma oportunidade é se eu quiser cancelar o uso desse com eles lá contratual, não tem problema, né? Porque é custo por uso, né? A gente já vi com compras também o esforço de incluir é tranquilo,

**Gustavo Akira Uekita:** Mhm.

**Guilherme Malinski:** né? A gente consegue fazer um adjetivo de contrato sem muito muita demora do nosso lado também para usar o produto, tá? Mas é bem bem tranquilão assim. Então, para uma primeira entrega, a gente pode prever o custo.

  
  

### 00:54:00

  

**Guilherme Malinski:** O Vitinho tá acompanhando isso e a gente vai usar, mas eu quero fazer esse último teste que o Henrique vai apoiar aqui nesse teste com a gente pela PID Prod que eu tô esperando o Richard liberar lá pra gente conseguir fazer, tá? Mas ele é um blocker teoricamente porque é o o principal blocker é a tipificação lá, lembra disso?

**Gustavo Akira Uekita:** Mm.

**Guilherme Malinski:** Os caras não falam se é uma renda, se é uma residência. Se eu mandar uma certidão de nascimento aqui dentro, ele vai aprovar. Tem fraude, porque a tipificação tá no produto do OCR, ela não tá separada,

**Gustavo Akira Uekita:** Sì.

**Guilherme Malinski:** né? Eu fiz a requisição há dois meses atrás para separar o produto, mas eles falaram que não dava, tal. E até falei com o Vitinho, não deu certo. E o principal uso do CR seria para isso também, né? Para essa tipificação aí. Mas enfim, tá? Mas é é um é um blocker mais ou menos,

**Gustavo Akira Uekita:** Так.

**Guilherme Malinski:** porque dá para utilizar a coleta do comprovante de renda e residência pelo componente e receber uma validação manual lá no backoffice, que é o a segunda tarefa,

  
  

### 00:55:04

  

**Gustavo Akira Uekita:** Это

**Luiz Morais:** O problema é que com essa visão toda de automação,

**Guilherme Malinski:** entendeu?

**Luiz Morais:** AI first, vai um pouco na contramão do o que a Acreditas pensa, padrão que acreditas e pode ficar questionável, né, o valor

**Guilherme Malinski:** É. Ah, sim, sim. A gente testou, tentou fazer o benchmark com o CRJAI Factory da Acreditas, mas ele não tá no, me devolveram que ele não tá na arquitetura que a gente consegue usar, tipo, a gente não consegue testar o OCR deles lá porque tá em outro outra arquitetura, outro esquema lá. Não entendi como, mas quando eles migrassem pra nova lá, a gente conseguiria usar, mas ainda não. E o da Certo é muito top, assim, se vocês forem ver, ele extrai realmente muito dado, sabe? salário bruto, nido, cargo, eles pega muita coisa.

**Henrique Luiz Sousa:** aqui rapidão.

**Luiz Morais:** Attend.

**Henrique Luiz Sousa:** Eles fal, eles deram alguma previsão do CR?

**Guilherme Malinski:** Ah, o deixa eu ver se acho que o Dani não me respondeu, cara.

**Henrique Luiz Sousa:** Não.

**Guilherme Malinski:** Não, não me respondeu. Tô esperando aí.

  
  

### 00:56:03

  

**Guilherme Malinski:** Desde o dia 10 de junho. Perguntei a previsão para ele deixar modular pra gente utilizar. Vou dar uma cobrada aqui.

**Luiz Morais:** Na minha opinião, acho que vale mais o ACR de 20 segundos do que manual.

**Guilherme Malinski:** É que de alguma forma na primeira entrega vai ser manual ainda, porque eles vão ter que fazer um double double check, né, do que a política tá devolvendo com todas as regras lá que risco vai implementar, com o que a CERTA tá tomando de decisão, com a análise manual do analista, né? Então não tem problema. E vai ser pouca gente, tá Luiz?

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** Vai ser tipo, cara, cinco leads, no máximo ali, não sei, mas é muito pouco.

**Henrique Luiz Sousa:** É, na primeira entrega a gente não vai ter OCR, né? Mesmo que feche com a único, com a certa,

**Guilherme Malinski:** Com a certa vai ter implementação.

**Henrique Luiz Sousa:** não vai dar tempo de implementar e fazer as alterações para entrar

**Guilherme Malinski:** É isso.

**Henrique Luiz Sousa:** agora.

**Guilherme Malinski:** É isso aí.

**Gustavo Akira Uekita:** Ah, beleza. É que a gente, então a gente faz só a questão de marcar, então a questão de marcar não precisa, né?

  
  

### 00:57:09

  

**Gustavo Akira Uekita:** Então, por enquanto a gente é marcar precis marcar

**Guilherme Malinski:** marcar.

**Luiz Morais:** Preciso para cá. Preciso,

**Guilherme Malinski:** Eu acho que eu acho que já teria que fazer se é principal ou se tá sendo envio uma renda extra ali.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** precisa. Beleza.

**Guilherme Malinski:** Aí no variável é principal. A gente só tem que diferenciar isso, sabe? A primeira experiência lá de renda variável para autônomo, ela tem um envio de apenas comprovantes principais.

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** E esse aqui que é uma renda fixa, ele tem um envio de um comprovante de até três arquivos principais e até três

**Gustavo Akira Uekita:** Tá. Então a gente tem que tomar,

**Guilherme Malinski:** extras.

**Gustavo Akira Uekita:** tá? Então a gente tem que tomar cuidado com a questão do do máximo de o máximo de tamanho, né? Que a gente vai ter que Ah,

**Luiz Morais:** Deixa esse configurar,

**Guilherme Malinski:** 10.

**Luiz Morais:** viu?

**Gustavo Akira Uekita:** não, é que eu tô pensando que,

**Luiz Morais:** Já

**Gustavo Akira Uekita:** pô, se o cara colocar seis arquivos não passar de 10 m, vai ser difícil.

  
  

### 00:57:59

  

**Guilherme Malinski:** Ah, não, mas é 10 cada um,

**Luiz Morais:** não é porque é individual,

**Guilherme Malinski:** tá?

**Luiz Morais:** né?

**Gustavo Akira Uekita:** individual,

**Guilherme Malinski:** Individual.

**Gustavo Akira Uekita:** tá? Então a gente tem que mudar alguns alguns end points lá no de lá em no BFF depois a gente pensa nisso.

**Guilherme Malinski:** residência.

**Gustavo Akira Uekita:** A gente é BFF de Ju que vai ter que aceitar mais megas. Então vai ser 60 meg. Então máximo 60 m.

**Guilherme Malinski:** Tá beleza. Tá, mas é isso, tá? Resumindo, é isso, tá? Eu já criei o épico,

**Gustavo Akira Uekita:** Beleza.

**Guilherme Malinski:** eu vou detalhar só algumas regras específicas aqui para ficar detalhada no épico, mas é é legal se basear bastante do que tá no Figma aqui para apoiar, tá? A maioria das regras estão todas aqui já. Beleza? Depois eu vou mandar o link do épico lá no nosso canal que daí já dá para puxar uma spike sobre o épico pra gente começar aqui. Belê caras,

**Gustavo Akira Uekita:** Угу.

  
  

### 00:58:56

  

**Guilherme Malinski:** a gente vai dar o tempo aqui. Tinha o do backoffice para passar também, mas o do backoffice eu marco uma outra, tá? para a gente ter um tempo livre aqui de uma hora, tá? Eh, não sei, vocês têm outra agenda agora, vocês aqui eu queria passar no roadmap de Q3 rapidinho aqui para ver com vocês, que daí já aproveitava hoje eu finalizo a PI training para amanhã.

**Luiz Morais:** Tem um one a one aqui, né, Henrique? Mas a gente pode ir. Que que você acha?

**Henrique Luiz Sousa:** A gente é vai depois daqui.

**Guilherme Malinski:** Tranquilo para vocês? Se não tiver, não tem problema,

**Luiz Morais:** О.

**Guilherme Malinski:** eu posso puxar outro horário.

**Henrique Luiz Sousa:** Não, tranquilo.

**Guilherme Malinski:** Tá tranquilo

**Henrique Luiz Sousa:** Vamos lá.

**Gustavo Akira Uekita:** Tranquilo.

**Henrique Luiz Sousa:** Acho que é bem importante a gente olhar para isso.

**Guilherme Malinski:** boa. Eh, tá em macrotemas aqui, tá? Mas eu fiz um discovery faz um tempo já. Tem algumas coisas aqui, eu só aprofundei em outras aqui com o Vitinho agora que ele voltou de viagem de evento, que eu fui anotando aqui com ele.

  
  

### 00:59:45

  

**Guilherme Malinski:** Não tem nada estruturado aqui ainda, tá? Aqui. Isso aqui é depois. Aqui é um lembrete, na verdade. Deixar aqui. Eh, o que a gente tem previsto para trush aqui em Q3. E aqui eu já vai mudar bastante porque algumas coisas vão cair, tá? Então eu vou passar para frente aqui só para repassar com vocês. E aí a ideia dessa agenda que eu fiz com contract agora é se a gente também tem alguma visão de iniciativa técnica que a gente possa puxar aqui em Q3 para ver se a gente prioriza ela aqui para incluir, tá bom? Então, se vocês tiverem alguma visão de modernização de arquitetura de trusth, que vocês consideram importante, só para dar um exemplo, lá em Contrax, a gente tem migrar de SCD para Creditas, né, ambiente Creditas, a gente tem que migrar o banco de mongo para post, a gente tem várias iniciativas técnicas.

**Luiz Morais:** Eh, migração de mongo para pôstiles, a gente tem também poderia encaixar. Tem outra coisa,

**Guilherme Malinski:** Boa.

**Luiz Morais:** tem uns ADRs que a gente não seguiu ainda, ADR de arquitetura.

**Gustavo Akira Uekita:** Eh, mas acho

  
  

### 01:00:51

  

**Guilherme Malinski:** O ruim é que passa o Henrique tirou tudo isso de mim, galera. Isso aí é tudo catelot. Tirou tudo de mim.

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** Ah, então

**Luiz Morais:** então então não,

**Guilherme Malinski:** Não, o migrar o banco eu acho que não,

**Gustavo Akira Uekita:** Oh.

**Guilherme Malinski:** tá?

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** Mas esses ADRs aí lá em contra que surgiu a mesma iniciativa e é

**Luiz Morais:** né?

**Guilherme Malinski:** catóf.

**Henrique Luiz Sousa:** o migrar o banco a gente precisa conversar, mas acho que seria uma linha semelhante a que ao que o Aurélio falou lá, né? Eh,

**Guilherme Malinski:** Tá bom.

**Henrique Luiz Sousa:** a gente avaliar na em Q3, fazer um um planejamento para executar em Q4, né? Então,

**Guilherme Malinski:** Boa.

**Henrique Luiz Sousa:** quebrar em duas em duas etapas, né?

**Guilherme Malinski:** Perfeito.

**Luiz Morais:** Eh,

**Henrique Luiz Sousa:** Eu tenho alguns pontos que eu que eu falei com o Vitinho, mas pode falar primeiro.

**Guilherme Malinski:** Pode falar.

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** Não é? Vamosão falando aí que depois eu repasso que acho que é mais dinâmico assim

  
  

### 01:01:32

  

**Henrique Luiz Sousa:** Luiz.

**Luiz Morais:** pra gente pensar bem nessa questão de migração do banco,

**Guilherme Malinski:** daí.

**Luiz Morais:** porque eu já trabalhei bastante com banco pingsules e considerando o que a gente tem hoje para migar posts, nós podemos ter muito problema de com

**Henrique Luiz Sousa:** Cortou, Luí.

**Gustavo Akira Uekita:** É,

**Henrique Luiz Sousa:** Eu não sei se é só a minha que falhou,

**Gustavo Akira Uekita:** cortou,

**Henrique Luiz Sousa:** mas parece que sim.

**Gustavo Akira Uekita:** cortou.

**Luiz Morais:** o vindo agora eu falei que é realmente a gente tem que avaliar bem essa mudança,

**Gustavo Akira Uekita:** Agora

**Guilherme Malinski:** Agora sim.

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** porque ao migrar pro post, pela arquitetura que tá hoje emigrando pro postgis,

**Guilherme Malinski:** M.

**Luiz Morais:** a gente pode ter muito problema de consistência de dados. Ou seja, a gente persiste aqui. Do outro lado, quando faz a consulta tá diferente. Portes tem mais problemas com isso do que mongo.

**Henrique Luiz Sousa:** É,

**Luiz Morais:** E aí

**Henrique Luiz Sousa:** a gente vai ter que lidar com a estratégia que nós vamos seguir de migração e vamos ter

**Luiz Morais:** pode

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** que vamos precisar redesenhar o nosso os nossos modelos, né?

  
  

### 01:02:26

  

**Henrique Luiz Sousa:** Então não vai não vai ser um esis,

**Luiz Morais:** não é tão simples.

**Henrique Luiz Sousa:** tá? Por isso que a gente quebrou em dois. Vai ter um a fase de planejamento e de execução.

**Luiz Morais:** Boa.

**Henrique Luiz Sousa:** Mas eu concordo com você.

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** É, é bem bem

**Luiz Morais:** Perfeito.

**Gustavo Akira Uekita:** A questão de provider vai ser maravilhoso.

**Luiz Morais:** Isso não é nada que a gente não saiba,

**Henrique Luiz Sousa:** complexo.

**Luiz Morais:** a gente sabe,

**Gustavo Akira Uekita:** Não

**Luiz Morais:** mas assim, né?

**Gustavo Akira Uekita:** sei

**Luiz Morais:** Existe alguns problemas quando você muda a arquitetura do banco é diferente. Então,

**Gustavo Akira Uekita:** arquitetura é conexão.

**Luiz Morais:** alguma questão de replicação de dados é a questão de replicação de dados, consistência eventual, leitura após escrita, os comportamentos são diferentes. Então isso acarreta em pode acarretar em muita refatoração que a gente pode precisar fazer.

**Gustavo Akira Uekita:** Sim,

**Henrique Luiz Sousa:** p\*\*\*\*,

**Gustavo Akira Uekita:** bem provável que a gente vai ter que fazer uma reputação até aqui bem

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** forte.

**Henrique Luiz Sousa:** Tá.

  
  

### 01:03:11

  

**Henrique Luiz Sousa:** Eh, deixa eu falar os pontos que eu tenho aqui também. A gente entende se cabe agora ou não, né? Eh, só Gui, eu já tô vendo bastante coisa em Q3, hein, cara.

**Guilherme Malinski:** É, não,

**Luiz Morais:** Já cheio, cheio,

**Guilherme Malinski:** mas mano,

**Luiz Morais:** che feio.

**Gustavo Akira Uekita:** que três tá meio verde já já,

**Henrique Luiz Sousa:** Tá

**Guilherme Malinski:** eu eu não sei se manha não É,

**Luiz Morais:** Ele tá contando com os clones também aí

**Gustavo Akira Uekita:** né?

**Henrique Luiz Sousa:** meio

**Guilherme Malinski:** tem uns bagulho meio copiado aqui, meio igual, tá? Tá muito grande. É porque eu tô deixando o contexto aqui também, tá? Mas a gente pode fal pode falar assim que a gente vai entendendo aqui.

**Henrique Luiz Sousa:** tá bom.

**Guilherme Malinski:** Se não der agora, pelo menos sobra para

**Henrique Luiz Sousa:** Uhum. Boa. Eh, bom, primeiro tema,

**Guilherme Malinski:** Q4.

**Henrique Luiz Sousa:** eh, acho que você deve ter participado lá da reunião com o pessoal de fraude, eh, tem uma grande preocupação aí do risco do Serasa, né? Eh,

**Guilherme Malinski:** Sim,

  
  

### 01:03:56

  

**Henrique Luiz Sousa:** a único,

**Guilherme Malinski:** sim.

**Henrique Luiz Sousa:** ela tá processando o Serasa por roubo de dados, alguma coisa assim, e tem o risco de da justiça mandar o Serasa suspender os serviços de biometria.

**Gustavo Akira Uekita:** Угу.

**Henrique Luiz Sousa:** E a grande preocupação é que se isso acontecer, recuperação de conta e top que estão no mobile vão parar, né? no mobile vão parar e não tem outro provedor ali não. Não, a gente vai ter que sair correndo as pressas tentando implementar a SDCAD único para fazer funcionar. Então, eh, seria importante a gente adicionar isso agora em Q3, né? é a integração com a Único no aplicativo. Hã, pode ser que não saia, que não seja suspenso o serviço, mas é é uma forma da gente eliminar riscos, né? Então, talvez essa seja uma iniciativa importantíssima pra gente começar já ontem.

**Guilherme Malinski:** Boa. É. E aí pelo que eu peguei lá com o Vitinho,

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** é top, né? Recuperação de conta e ele falou que tem alguma coisa em homeet lá também, né? Pr esse funil aí que não tem também direcionamento para não sei, eu preciso ver com ele

  
  

### 01:05:17

  

**Henrique Luiz Sousa:** Ã, tá home. Eu não tô sabendo que ele tá usando o nosso componente lá no no

**Guilherme Malinski:** ali.

**Gustavo Akira Uekita:** Ah, entendi, entendi.

**Henrique Luiz Sousa:** app,

**Gustavo Akira Uekita:** É que não tem, a gente ainda não habilitou o único em home, né?

**Henrique Luiz Sousa:** tá?

**Gustavo Akira Uekita:** Por causa do

**Henrique Luiz Sousa:** Mas aí eles estão vendo a política, né?

**Guilherme Malinski:** Ah, é isso. Eu confundi,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** eu juntei.

**Gustavo Akira Uekita:** isso

**Guilherme Malinski:** É isso mesmo.

**Henrique Luiz Sousa:** tá,

**Guilherme Malinski:** É isso mesmo que você falou.

**Henrique Luiz Sousa:** é, aí é por parte deles.

**Luiz Morais:** E e auto e auto equity no leadform a gente

**Guilherme Malinski:** Isso,

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** isso é isso

**Gustavo Akira Uekita:** isso.

**Guilherme Malinski:** aí.

**Luiz Morais:** entra no de

**Guilherme Malinski:** É que daí,

**Luiz Morais:** Кть.

**Guilherme Malinski:** pelo que eu vi,

**Gustavo Akira Uekita:** Ah.

**Guilherme Malinski:** tudo que é tudo que não tá no app, ele vai se beneficiar lá daquela orquestração que a gente fez, que uma vez que não tem Seras, ele manda pra Únic.

  
  

### 01:05:56

  

**Guilherme Malinski:** Só que o que tá no app, pelo que o Vitin explicou,

**Gustavo Akira Uekita:** Sì.

**Guilherme Malinski:** ele a gente não tem esse orquestrador pro app, pra jornada de biometria, né? Então se a cerasa cair,

**Luiz Morais:** M.

**Henrique Luiz Sousa:** Eh

**Guilherme Malinski:** ele só não vai aparecer nada, já era. Então para esses fluxos de top e recuperação de conta, que também é pelo app, ele precisa se adaptar para isso.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Então adicionar essa SDK em todas as jornadas onde existe coleta de biometria pela Seras,

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** né? Então,

**Henrique Luiz Sousa:** Eh, aí tem um outro ponto que a gente pode ver mais paraa frente, mas também é a atualização da SDK unificada no app,

**Guilherme Malinski:** te

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** Nossa, verdade.

**Henrique Luiz Sousa:** A gente tá usando a SDK legada lá no app também. É, então tem mais um aí. Esse,

**Luiz Morais:** Sì.

**Henrique Luiz Sousa:** esse eu lembrei agora, nem tava na minha listinha, hein.

**Guilherme Malinski:** boa,

**Gustavo Akira Uekita:** Nossa, tá lá no fundo do

**Guilherme Malinski:** top.

**Gustavo Akira Uekita:** baú.

  
  

### 01:06:46

  

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** Boa. Que mais?

**Henrique Luiz Sousa:** eh, o Vitinho trouxe um outro tema que, eh, pra gente retomar o estudo ali da solução de device, que era aquele era um mecanismo de segurança.

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** a gente tem iniciativa escrita,

**Guilherme Malinski:** О.

**Henrique Luiz Sousa:** tem documentação no Confluence também e mas é uma solução que a gente faz que eh a gente acaba eh registrando vai o dispositivo do usuário e criando um grau de confiabilidade baseado nessas informações do dispositivo. Então, tipo, ah, o usuário tá no dispositivo que ele loga sempre, o usuário tá num na localização conhecida,

**Gustavo Akira Uekita:** localização

**Henrique Luiz Sousa:** né? E aí, baseado nessas informações, a gente consegue construir um score ali de sessão desse usuário que gera a

**Gustavo Akira Uekita:** Então,

**Henrique Luiz Sousa:** confiabilidade dele. Então, a gente pode, de repente pensar em isentar uma biometria, por exemplo, se o usuário tá no dispositivo que ele usa sempre, na casa dele e, sei lá, no horário que ele sempre usa, sei lá, podem eh isso traz flexibilidade ali, né? incrementa a nossa segurança e traz flexibilidade para para isentar algumas coisas ali,

**Guilherme Malinski:** Boa,

  
  

### 01:08:02

  

**Gustavo Akira Uekita:** que

**Henrique Luiz Sousa:** né? É. E reaproveitar

**Guilherme Malinski:** boa.

**Henrique Luiz Sousa:** informações.

**Guilherme Malinski:** Esse aqui tem aqui que ele me passou também,

**Gustavo Akira Uekita:** aproveitamento

**Guilherme Malinski:** ó. Esse aí eu anotei aqui também. Isso aí.

**Henrique Luiz Sousa:** Ah,

**Guilherme Malinski:** Boa prevista daí exenta de biometria,

**Henrique Luiz Sousa:** boa. Beleza.

**Guilherme Malinski:** documentoscopia, depender da

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** jornada.

**Luiz Morais:** Tá bem cheio esse

**Henrique Luiz Sousa:** Tá bom.

**Luiz Morais:** Q3.

**Gustavo Akira Uekita:** que é três tá Ai,

**Erika Miwa Takahama:** Eu tenho um assunto também.

**Guilherme Malinski:** Pode falar. Vamos jogar aí live.

**Gustavo Akira Uekita:** vamos jogando na roda.

**Erika Miwa Takahama:** Eh,

**Guilherme Malinski:** Jogar na roda.

**Erika Miwa Takahama:** você participou da da Alendes ontem,

**Guilherme Malinski:** Não consegui entrar. Não consegui entrar.

**Erika Miwa Takahama:** então a gente anunciou o novo design system, o Lemon Pie. E aí a gente precisa fazer a migração das

**Henrique Luiz Sousa:** Uhum.

  
  

### 01:08:42

  

**Henrique Luiz Sousa:** Ai,

**Erika Miwa Takahama:** interfaces.

**Henrique Luiz Sousa:** meu Deus.

**Guilherme Malinski:** Ai, ai, ai,

**Henrique Luiz Sousa:** Já a gente pode fazer o já fazer o a o a o componente usando lemon

**Guilherme Malinski:** hein?

**Henrique Luiz Sousa:** pai,

**Guilherme Malinski:** Q4.

**Henrique Luiz Sousa:** ó.

**Erika Miwa Takahama:** Oi.

**Henrique Luiz Sousa:** Ó o componente de renda já sendo o

**Erika Miwa Takahama:** Então,

**Henrique Luiz Sousa:** pioneiro.

**Erika Miwa Takahama:** a gente acabou fazendo no antigo porque a gente já tava em andamento antes do Lemon Pai ser lançado. Mas assim,

**Henrique Luiz Sousa:** Uhum.

**Erika Miwa Takahama:** se a gente correr aqui, tá daria.

**Guilherme Malinski:** Como que é? Lemon pie assim.

**Erika Miwa Takahama:** É pai de torta.

**Henrique Luiz Sousa:** É.

**Erika Miwa Takahama:** P I E Meu pai

**Guilherme Malinski:** É meu pai. Não vai ter o filho também.

**Erika Miwa Takahama:** limão eh I

**Guilherme Malinski:** Como que é que escreve

**Gustavo Akira Uekita:** O pai limão, gente.

**Henrique Luiz Sousa:** P.

**Guilherme Malinski:** isso?

**Erika Miwa Takahama:** e I e sem o

**Gustavo Akira Uekita:** Pai,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** isso só pai.

  
  

### 01:09:25

  

**Guilherme Malinski:** Pie. Ah,

**Gustavo Akira Uekita:** Demon

**Guilherme Malinski:** do da

**Erika Miwa Takahama:** Eu

**Gustavo Akira Uekita:** P.

**Guilherme Malinski:** hora,

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** tá? Isso aí não sei. Vamos ver o ganho aí. Mas até quando eu tenho que migrar isso aí tem uma

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** data,

**Erika Miwa Takahama:** não sei se tem data, tá? Mas eu acho que vai acontecendo assim. A gente tem que organizar. Eu não sei, eu não sei.

**Guilherme Malinski:** tá? Beleza. Eu vou falar com alguém lá.

**Henrique Luiz Sousa:** E hum e eu tenho mais um mais um tema que é aquele do da separação das das políticas,

**Guilherme Malinski:** Ah, tem aqui,

**Henrique Luiz Sousa:** né? Eu vou.

**Guilherme Malinski:** tem aqui, ó.

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** Biometria e documentoscopia,

**Henrique Luiz Sousa:** Ah, beleza. Beleza. É,

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** a gente vai eh depois eu vou puxar uma agenda paraa gente bater um papo com o Lion e com o pessoal de motores para começar esse alinhamento.

  
  

### 01:10:09

  

**Guilherme Malinski:** Tá.

**Henrique Luiz Sousa:** Mas do nosso lado vai ter ali os end points que a gente vai implementar, né? E a coleta do resultado, atualizar os modelos também.

**Guilherme Malinski:** Beleza. Top.

**Henrique Luiz Sousa:** Beleza?

**Guilherme Malinski:** Eh, boa. Aí, dado isso, eu vou repassar aqui nas que tava aqui já pra gente ver se tá todo mundo alinhado, tá, com Q3 aqui para eu poder criar as iniciativas lá rapidamente, tá? Vai escorregar de Q2 alguma coisa pra gente finalizar de backoffice e de política de renda e residência. Provavelmente escorregue alguma coisa de tela de renda também, tá? Mas aí a gente pode se organizar que eu já tô avisando a Tati para isso. Inclusive na reunião de sexta eu vou levar como que os componentes vão ficar. O status de cada um lá na reunião de Puxa, ela desmarcou. Ah, não, ela mudou. Bem que essa agenda é outra coisa, cara. Eu vou perguntar para ela se ela vai marcar a reunião de alinhamento. Não tem aqui não. Amanhã ela falou que era para mim levar uma pauta.

  
  

### 01:11:07

  

**Erika Miwa Takahama:** É as das 11, não é o checkpoint.

**Guilherme Malinski:** Então, mas aqui tem não.

**Erika Miwa Takahama:** É que ela só mudou o nome.

**Guilherme Malinski:** E aqui tem mais gente.

**Erika Miwa Takahama:** Ah,

**Guilherme Malinski:** Aqui tem galera de operação também.

**Erika Miwa Takahama:** é,

**Guilherme Malinski:** Tem a Paula, tem o Max. Não sei,

**Erika Miwa Takahama:** eu acho que eles sempre estavam.

**Guilherme Malinski:** não lembro. Acredito,

**Erika Miwa Takahama:** Ah, não.

**Guilherme Malinski:** mas tá bom.

**Erika Miwa Takahama:** Acho que o Tega não tinha, não tava antes.

**Guilherme Malinski:** Tava, né? Eu acho que é outra. Essa aqui era parecida com o GT, mas eu falo com ela. Sei estranho, mas tá bom. Nem o Léo tava, mas tá bom. Boa. Eh, a gente tem além das de Q2 que podem escorregar,

**Gustavo Akira Uekita:** Угу.

**Guilherme Malinski:** a gente tem a solução adicional de documentoscopia da certa para fazer, tá? A gente já tem as telinhas prontas que a Érica criou pra gente, que a gente vai ter o domínio das telas antes do SDK.

  
  

### 01:11:53

  

**Guilherme Malinski:** Ela só ficou exteriorizada para Q3, dado o tanto de coisa que surgiu em Q2, tá? Então a gente tem tanto para ajustar o orquestrador, document app, algumas coisas que eu lembro que o Gustavo comentou comigo. E aí a gente vai ter também a criação das telas, tá? Então aqui é o back end aqui é as telinhas mesmo pra gente criar e utilizar o SDK de captura. Beleza? Eh, sobre isso, cara, eu não posso esquecer que aqui também eu já vou adiantar isso aí, mano. Essa solicitação para criar o drive. Solicitação para criação do driver. deixar em outra cor aqui, que isso aqui é meu. Eu vou colocar minha parte aqui também.

**Henrique Luiz Sousa:** Que driver que é esse aí?

**Guilherme Malinski:** É, vai ter que ter um driver, né, para consultar o resultado da documentoscopia na política, né?

**Gustavo Akira Uekita:** É, é fazer update.

**Guilherme Malinski:** Tá certo.

**Gustavo Akira Uekita:** Na verdade,

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** eu acho que tem que atualizar o driver com os novos campos da

**Guilherme Malinski:** Ah, é,

**Henrique Luiz Sousa:** é,

**Guilherme Malinski:** entendi.

**Henrique Luiz Sousa:** é.

  
  

### 01:12:44

  

**Henrique Luiz Sousa:** O, eu tava falando com o Vitinho,

**Guilherme Malinski:** Verdade.

**Gustavo Akira Uekita:** certa.

**Henrique Luiz Sousa:** ele falou que é bem tranquilo essa separação ali das políticas, tá? Então, é mais a gente puxar o alinhamento com eles,

**Guilherme Malinski:** Tá

**Henrique Luiz Sousa:** né? Eh,

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** perfeito.

**Henrique Luiz Sousa:** a o que o que vale a gente dar uma atenção maior é pro driver de endereço e de renda.

**Guilherme Malinski:** Tá

**Henrique Luiz Sousa:** que é esse esse aí sim tem que fazer aquela criação na transúnion,

**Guilherme Malinski:** bom.

**Henrique Luiz Sousa:** então a gente tem que tentar contribuir ali com o pessoal de fraude para destravar o quanto antes, né, a solicitação.

**Guilherme Malinski:** Eu mandei uma mensagem lá hoje já também para você responder alguma coisa. Então não, mas eu mandei uma mensagenzinha lá e já estão começando a incluir a galera de motores, de decision aqui dentro também para ir ajudando a gente.

**Henrique Luiz Sousa:** No,

**Guilherme Malinski:** Boa. Beleza.

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** Fala aí.

**Gustavo Akira Uekita:** uma coisa importante que tá, já tá anotada aí é a migração para íes, né?

  
  

### 01:13:39

  

**Gustavo Akira Uekita:** Que querendo ou não, eles já estão começando a desativar algumas coisas,

**Guilherme Malinski:** Boa.

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** A gente viu que desativaram e-mail, próximo passo pode ser desativar o SNS. a gente já tem que ficar mais atento a esse cenário.

**Luiz Morais:** Eh,

**Guilherme Malinski:** Boa. Aí uma dúvida, tá aí, Henrique, você me ajuda aqui. O Aurélio comentou que a gente não tem que cuidar lá em Contex como componente para enviar

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** pros clientes as coisas, né? Só que hoje a gente tem o envio da biometria pro cliente,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** É. É. Então, é, é uma informação diferente aí do que a gente tinha, né? Eh, hoje a gente a biometria via link a gente tem o envio. Acho que home utiliza isso. Auto.

**Guilherme Malinski:** Alto

**Henrique Luiz Sousa:** Vocês queriam, é, mas vocês queriam, não,

**Guilherme Malinski:** também.

**Henrique Luiz Sousa:** ele não foi removido do nosso fluxo de comunicação para adicionar na no MDO,

  
  

### 01:14:28

  

**Gustavo Akira Uekita:** Oh.

**Guilherme Malinski:** Foi foi. Tá no MDO.

**Henrique Luiz Sousa:** porque mandava num WhatsApp separado,

**Guilherme Malinski:** A gente recebe sim,

**Henrique Luiz Sousa:** lembra?

**Guilherme Malinski:** sim, sim.

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** Porque daí a gente tava em Hermes aqui, né? E aí lá eles estavam migrando para ires.

**Henrique Luiz Sousa:** é exato.

**Guilherme Malinski:** Isso foi exatamente isso que aconteceu.

**Henrique Luiz Sousa:** É, é. E aí você nesse, nesse sentido,

**Guilherme Malinski:** Isso.

**Henrique Luiz Sousa:** você acha que a esteira nova ela vai continuar seguindo essa linha ou se a gente tiver com a íris aqui, ela vai usar a nossa?

**Guilherme Malinski:** Cara, pensando em orquestrador,

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** eu entendo que não teria botão lá no MDO, igual é o MDO hoje,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** sabe? teria que ser uma solicitação do orquestrador a partir de um step,

**Henrique Luiz Sousa:** Sei.

**Guilherme Malinski:** enviar biometria pro cliente, sem precisar de um consultor apertando um botão, né?

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Então ela ou ela já chega pro cliente fazer alguma coisa assim,

  
  

### 01:15:17

  

**Henrique Luiz Sousa:** Pode crer.

**Guilherme Malinski:** não sei, cara,

**Henrique Luiz Sousa:** Tá bom.

**Guilherme Malinski:** mas é um excelente ponto,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** sabe?

**Henrique Luiz Sousa:** é. Tá.

**Guilherme Malinski:** Hoje a gente tem algum algum envinho além da biometria por link,

**Henrique Luiz Sousa:** Home usa é documentoscopia não tem link,

**Guilherme Malinski:** mas só a biometria, né? Tô com mentoscopia todos nada,

**Gustavo Akira Uekita:** MT

**Henrique Luiz Sousa:** né? Ainda não tem

**Guilherme Malinski:** tá? Porque for pensar do que o Aurélio falou,

**Henrique Luiz Sousa:** feito.

**Guilherme Malinski:** a gente só teria que ter o link e eles buscariam o link aqui para enviar, né?

**Henrique Luiz Sousa:** É algo semelhante com o que a gente faz da biometria, né? no response da da intenção lá de de biometria, a gente retorna o link, né, da para pro usuário realizar.

**Gustavo Akira Uekita:** S

**Henrique Luiz Sousa:** Então, a hora que auto recebe esse link, ele pega o link e cola lá na na comunicação lá, né,

**Gustavo Akira Uekita:** É só autofim que usa só home e autofim que

**Henrique Luiz Sousa:** com com o cliente. A foto fim também usa,

  
  

### 01:16:13

  

**Gustavo Akira Uekita:** usa o

**Henrique Luiz Sousa:** né?

**Luiz Morais:** pensando que é esse link é junto com a mensagem que é é deles,

**Gustavo Akira Uekita:** link

**Henrique Luiz Sousa:** Eh

**Luiz Morais:** faz sentido a gente entregar o link, eles juntam com a mensagem e isso ser responsabilidade deles entregarem.

**Gustavo Akira Uekita:** que aí cada fluxo faz o seu sua própria mensagem, a gente só dá o insumo do link para eles fazerem

**Henrique Luiz Sousa:** eh aqui hoje é uma mensagem def,

**Gustavo Akira Uekita:** pro isso.

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** Tanto que era uma das evoluções futuras, caso fosse continuar o link para nossa do nosso lado, era a gente permitir as Bus fazerem algumas personalizações.

**Henrique Luiz Sousa:** É boa, cara. Acho que vale um papo com Aurélio sobre esse tema. Talvez não sei se vai caber na agenda de amanhã, que a gente já tem outros outros assuntos para falar, né? Mas eh vale entender um pouquinho com ele também.

**Guilherme Malinski:** Boa. Eu tô anotando aqui que vocês estão comentando só para ver se a gente vai mudar um pouco da estratégia que a gente já tem o domínio em

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** trush para que o orquestrador que faça isso, né?

  
  

### 01:17:17

  

**Guilherme Malinski:** Mas é que realmente se home usa, cara, eu não sei sabe,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** mas é um

**Henrique Luiz Sousa:** é home pode continuar usando como tá e se eles quiserem usar o Hermes,

**Guilherme Malinski:** erro

**Henrique Luiz Sousa:** eles implementam, entendeu?

**Guilherme Malinski:** Ah, tá. Porque daí seria transparente, né?

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** a gente enviaria viais,

**Henrique Luiz Sousa:** é,

**Guilherme Malinski:** eles

**Henrique Luiz Sousa:** eu só falei errado. É, eles continuam usando como tá com o Hermes e se eles quiserem usar a Iris,

**Guilherme Malinski:** receberia.

**Henrique Luiz Sousa:** aí eles implementam do lado deles.

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** Se for essa estratégia que a gente vai ter de não fazer o envio,

**Guilherme Malinski:** Entendi. Tá, tá, tá, entendi.

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** Entendi, entendi. A gente teria o link para eles, só que eles teriam que vir buscar o link, eles mesmos criarem o envio pela Iris. Daí se quisesse utilizar,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** né, Arma está funcionando, tá bom?

**Henrique Luiz Sousa:** Ja.

  
  

### 01:18:06

  

**Guilherme Malinski:** Tá. Aurélio sobre envio de biometria work trust. Boa. Beleza. Tem esse aí. Além desse, a gente tem link unificado pro garantidor enviar os os documentos. Esse aqui a gente não sabe ainda como que vai ser, se vai ter que ter um link unificado sem área logada. Eu aí eu preciso chamar o Henrique pra gente brincar aqui, fazer um discovery disso daqui, de como que seria essa esteira. Mas o garantidor é o participante da operação de crédito que ele é dono do carro, ele não é o solicitante do crédito. E aí a gente pede biometria, documento de identidade e coleta a residência desse garantidor também. E que que é avalista?

**Luiz Morais:** É tipo avalista aqui.

**Guilherme Malinski:** Você não

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** Avalista é quem eh assina para garantir que o outro vai pagar.

**Guilherme Malinski:** conhece

**Luiz Morais:** Se não pagar eu pago. É isso.

**Henrique Luiz Sousa:** É essa linha,

**Guilherme Malinski:** na isso,

**Henrique Luiz Sousa:** só que ele dá o carro dele como garantia. É.

**Guilherme Malinski:** isso aí assim,

**Luiz Morais:** É um amigo bem amigo, né?

  
  

### 01:19:07

  

**Guilherme Malinski:** se você não pagar,

**Luiz Morais:** Entendi.

**Henrique Luiz Sousa:** É,

**Luiz Morais:** Entendi.

**Guilherme Malinski:** eles vão pegar meu carro. Tô concordando. Isso,

**Henrique Luiz Sousa:** é,

**Guilherme Malinski:** entendeu?

**Henrique Luiz Sousa:** é isso.

**Guilherme Malinski:** Isso aí. Bo é esse termo aí. Isso aí. E pro garantidor a gente coleta esses três documentos dele ali e o solicitante do crédito não pode enviar os documentos pelo garantidor. O envio para a coleta tem que ser para o garantidor, para a pessoa garantidor, né? Então a gente coleta lá o telefone, o e-mail, CPF, tudo bonitinho desse garantidor. O envio tem que chegar para esse cliente. A gente só não discutiu como que seria essa jornada para ele enviar,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** se ele iria lá pro site da Acreditas numa aba específica ou se a gente mandaria um link no WhatsApp com a senha logada. A gente não faz ideia, tá? A gente tem que tá discutindo isso aqui

**Henrique Luiz Sousa:** Eh, então, ô, Gui, eh,

**Guilherme Malinski:** ainda.

**Henrique Luiz Sousa:** cara, eu acho que a gente nós estaríamos construindo uma jornada aqui só para atender alto e a gente ainda ia ter que

  
  

### 01:20:05

  

**Guilherme Malinski:** Só para alto, né?

**Henrique Luiz Sousa:** trazer contracts para essa jornada,

**Guilherme Malinski:** É,

**Gustavo Akira Uekita:** Ja.

**Henrique Luiz Sousa:** entendeu? Que a que foi o que a Tati falou lá, ah, põe contrato também, tá com você,

**Guilherme Malinski:** não,

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** eu não vou pôr

**Henrique Luiz Sousa:** Mas, entendeu? É, mas entendeu?

**Guilherme Malinski:** não.

**Henrique Luiz Sousa:** ela tá querendo trazer a jornada de garantidor para dentro dos nossos componentes e aí fica vai ter coisas customizadas do lado deles,

**Guilherme Malinski:** Sim.

**Henrique Luiz Sousa:** eh, deles que eles vão querer adicionar aqui. que não vai, essa jornada, ela não vai ser reaproveitável para outros produtos. Então, não me parece ser do escopo aqui do nosso time trazer isso. Eh, e aí a gente pode fazer inerce, a gente pode ajudar eles a fazer, apesar que o nosso roadmap tá bem apertado, mas a gente pode contribuir nessa construção, mas eh me parece que faz mais sentido ter um orquestrador, né, uma um fluxo de orquestração pro garantidor, né? E aí do lado de lá orquestrar da mesma maneira, porque senão a gente vai duplicar o que já existe de orquestração lá aqui na na nossa estrutura,

  
  

### 01:21:11

  

**Guilherme Malinski:** É,

**Henrique Luiz Sousa:** entendeu?

**Guilherme Malinski:** realmente quando falaram de hubí eu eu concordei contigo lá que comentaram da hub. Ah, tem que ter uma rubzinha,

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** tal. Não vai virar

**Henrique Luiz Sousa:** sim. E eu até bati um papo com o Ronaldo ontem também no fim do dia e ele ele

**Guilherme Malinski:** mesmo.

**Henrique Luiz Sousa:** concordou com essa com esse caminho, cara, que precisa estar no orquestrador, precisa de uma jornada para ele,

**Guilherme Malinski:** Tá

**Henrique Luiz Sousa:** para eles. A gente consegue fazer um link unificado,

**Guilherme Malinski:** bom.

**Henrique Luiz Sousa:** né? Pô, consegue. Vamos emendar a biometria com documentoscopia aqui, mas não tem customização nenhuma. É, seria uma coisa zerada. É um componente conclui, chama o outro, que chama o outro, entendeu?

**Guilherme Malinski:** Boa.

**Henrique Luiz Sousa:** não daria.

**Guilherme Malinski:** Era isso que eu tinha pensado, sabe? Aí a tática com o metodo do com trx lá.

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** Eu já não concordei também,

**Henrique Luiz Sousa:** então, eh, mas mesmo assim, essa jornada a gente ia ter que negociar alguma, alguns detalhes ainda,

  
  

### 01:21:55

  

**Guilherme Malinski:** realmente.

**Henrique Luiz Sousa:** porque o Aurélio falou que não é possível usar isso fora lá do CJ Widget, né? Então, daquela estrutura que que ele que eles desenharam de componentes, então a gente ainda ia ter que fazer o desenho desse fluxo lá dentro do do mono de de fronte.

**Guilherme Malinski:** É,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** A menos que usasse aquele shell lá e funcionasse como biometria via batesse direto.

**Gustavo Akira Uekita:** Ah, não, mas aí estaria em web,

**Guilherme Malinski:** faz

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** né? ainda seria, ainda estaria na estrutura do widget do web,

**Henrique Luiz Sousa:** É. E você teria que conectar vários componentes que estão lá,

**Gustavo Akira Uekita:** tecnicamente.

**Luiz Morais:** É isso.

**Henrique Luiz Sousa:** entendeu?

**Luiz Morais:** É, agora ele teria alguma documentoscopia nesses nesses arquivos que vão

**Henrique Luiz Sousa:** Sim. Teria biometria,

**Luiz Morais:** enviar?

**Henrique Luiz Sousa:** documentoscopia, comprovante de renda de endereço e assinatura de contrato,

**Gustavo Akira Uekita:** Nossa,

**Guilherme Malinski:** Não,

**Gustavo Akira Uekita:** vai

**Guilherme Malinski:** renda não,

**Henrique Luiz Sousa:** entendeu? É uma jornada, você tem que controlar o ciclo de vida,

  
  

### 01:22:54

  

**Guilherme Malinski:** só

**Gustavo Akira Uekita:** aí

**Henrique Luiz Sousa:** o resultado de políticas e tudo mais que tem que ser executado.

**Guilherme Malinski:** graças a Deus renda não, mas residência sim.

**Gustavo Akira Uekita:** não.

**Henrique Luiz Sousa:** Ainda não

**Gustavo Akira Uekita:** Nossa,

**Guilherme Malinski:** Residência sim.

**Gustavo Akira Uekita:** mas aí virou um litor já.

**Luiz Morais:** É,

**Guilherme Malinski:** É pior que é muito grande.

**Henrique Luiz Sousa:** é,

**Luiz Morais:** aí já é outro lidi a nossa parte é os

**Gustavo Akira Uekita:** É o

**Guilherme Malinski:** É,

**Henrique Luiz Sousa:** é,

**Guilherme Malinski:** é,

**Gustavo Akira Uekita:** form.

**Guilherme Malinski:** é isso aí.

**Henrique Luiz Sousa:** é,

**Luiz Morais:** é os vídeos, né?

**Henrique Luiz Sousa:** é.

**Guilherme Malinski:** Aí alguém deu alguma ideia muito boa lá de ser,

**Henrique Luiz Sousa:** Então,

**Guilherme Malinski:** não sei se é aba, mas tipo uma esteira lá do garantidor no lead, sabe?

**Luiz Morais:** É, aí já já faz mais sentido.

**Guilherme Malinski:** E aí manda manda o link, manda o link, dá aquela experiência pro garantidor acessar, se logar, se não sei, né?

**Henrique Luiz Sousa:** é, acho que foi o Renan,

**Guilherme Malinski:** Aí que a gente começou a discutir,

  
  

### 01:23:37

  

**Luiz Morais:** Faz mais

**Henrique Luiz Sousa:** não foi que falou, né?

**Guilherme Malinski:** eu acho que foi de ter uma área logada pro garantidor,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** mas aí tem que ver isso.

**Luiz Morais:** sentido.

**Henrique Luiz Sousa:** é.

**Guilherme Malinski:** Isso aí falou de área logada lá, vai ser embaçado.

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** Mas é isso,

**Henrique Luiz Sousa:** é, ele ele falou de adicionar no eh o orquestrador,

**Guilherme Malinski:** PT,

**Henrique Luiz Sousa:** né, ser responsável por por gerenciar isso,

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** mas tem esse ponto da área logada mesmo. Mas mesmo assim, cara, é mais fácil a gente fazer o,

**Luiz Morais:** Mas a área logada no orquestrador tem um passo que é um step de identificação no de forma de

**Henrique Luiz Sousa:** né? Tem,

**Luiz Morais:** autoep, por exemplo.

**Henrique Luiz Sousa:** é,

**Luiz Morais:** Och já faz isso, já

**Guilherme Malinski:** É que é pro TP,

**Henrique Luiz Sousa:** então,

**Guilherme Malinski:** né, do É que é pro solicitante,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** T

**Henrique Luiz Sousa:** É, mas ainda assim é mais fácil talvez ele fazer,

**Guilherme Malinski:** né?

**Luiz Morais:** embut

  
  

### 01:24:14

  

**Henrique Luiz Sousa:** ele se autenticar. Eh, tem chamar o end point de criação de conta lá, alguma coisa assim, que que tem no tem lá em account, né? Não é account, meu Deus, authentication.

**Guilherme Malinski:** Ah,

**Henrique Luiz Sousa:** É,

**Luiz Morais:** queixo.

**Guilherme Malinski:** tá.

**Henrique Luiz Sousa:** e seguir esse fluxo, né?

**Guilherme Malinski:** Se bem que daria mesmo, cara, porque ele tem que botar o nome completo, e-mail, CPF. E aí,

**Luiz Morais:** Isso é

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** a partir do e-mail, é, se eu chamo, se eu chamo a partir do e-mail o componente de OTP,

**Henrique Luiz Sousa:** é.

**Luiz Morais:** autentication.

**Guilherme Malinski:** ele vai ter que pôr o código que chegou no e-mail para acessar uma área lá,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** mano.

**Henrique Luiz Sousa:** E vai ter que criar uma person para ele. Então é só criar o authentication dele

**Gustavo Akira Uekita:** Sì.

**Henrique Luiz Sousa:** também.

**Luiz Morais:** Isso cria outro lead form essa jornada para ele. Passa pelo atendation,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** documentoscopia, biometria,

**Henrique Luiz Sousa:** É.

  
  

### 01:24:59

  

**Luiz Morais:** esse outro aí.

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** garantido.

**Henrique Luiz Sousa:** E aí fica bonito que ele consegue entrar lá no portal de operações também, né? Entendeu?

**Luiz Morais:** É,

**Henrique Luiz Sousa:** A hora que o o forem avaliar a LAP lá no portal de operações, poderia avaliar a parte dele também.

**Luiz Morais:** não sendo assim, ele ficaria no mesmo lead do do cara que abriu o empréstimo.

**Guilherme Malinski:** O mesmo lead, da mesma L.

**Luiz Morais:** Aí, como seria o cadastro desse cara,

**Guilherme Malinski:** É,

**Luiz Morais:** desse garantidor?

**Guilherme Malinski:** é, ele teria que tá vinculado à aquele cliente,

**Luiz Morais:** tem aí,

**Henrique Luiz Sousa:** Угу.

**Guilherme Malinski:** esse

**Luiz Morais:** a gente teria que abrir um authentication novo para colocar os dados de cadastro dele ou ficaria só um anexo de documento sem um

**Guilherme Malinski:** garantidor

**Luiz Morais:** cadastro, sem uma persa.

**Gustavo Akira Uekita:** Ah, não. Ele teria perto com

**Guilherme Malinski:** teria que ter uma persa. É, tem que ter uma persa porque encontra que você espera uma persa.

**Luiz Morais:** Mas não é o authentication que cria a persona, né? Faz o cadastro,

**Gustavo Akira Uekita:** esse

**Guilherme Malinski:** É, só que daí ele não poderia ser cadastrado como o solicitante no backoffice.

  
  

### 01:25:48

  

**Luiz Morais:** né?

**Guilherme Malinski:** Isso aí é um ponto que vai dar uma dor de cabeça, porque ele tem que ser vinculado ao solicitante do crédito, o garantidor.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Mas daí a galera depois vê em CJ isso lá que vai

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** ser.

**Gustavo Akira Uekita:** é participante.

**Henrique Luiz Sousa:** a Érica desenha experiência pra

**Guilherme Malinski:** Vai Érica, vai Érica. Mano,

**Erika Miwa Takahama:** Só tô ouvindo aqui,

**Guilherme Malinski:** se mano,

**Henrique Luiz Sousa:** gente.

**Erika Miwa Takahama:** ó.

**Guilherme Malinski:** se renda já era ruim, imagina esse aqui, hein? Esse aqui é ruim. Nossa senhora. Esse aqui vai dar bom.

**Luiz Morais:** E o quarto enchando, enchendo aí, he?

**Gustavo Akira Uekita:** Nossa.

**Guilherme Malinski:** Tá boa. Eu gostei. A gente a tá a gente tá notando essa reunião. Tá muito boa aqui.

**Henrique Luiz Sousa:** Ah, tá anotando. Aham.

**Guilherme Malinski:** Boa. Esses pontos aí do da área logada. Isso aí já já deu uma luz legal aqui pra gente discutir.

  
  

### 01:26:33

  

**Henrique Luiz Sousa:** É boa.

**Guilherme Malinski:** Boa, galera. Aí para matar.

**Henrique Luiz Sousa:** Да.

**Guilherme Malinski:** Tem 3 minutos aqui para acabar a meia hora que a gente ganhou. Eh, que fica aqui, a gente vai ter o backoffice pro comercial, anexar os documentos do cliente e chamar o nosso end point de validação sem passar por experiência.

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** Então, não sei se aí eu tenho que ver isso aqui ainda, tá? Eu não sei se AI Factory vai pegar do WhatsApp,

**Gustavo Akira Uekita:** Угу.

**Guilherme Malinski:** já mandar pro nosso end point de validação de documentos, tá? Não sei se vai ter que ter lá no backoffice a partir do momento que anex eles já chamaram uma validação. Isso nada existe hoje, nem no MDO isso existe, né? Hoje uma vez que é esteira fora do alto serviço, só a biometria passa pela validação lá no WhatsApp, né, que daí é um link apartado. Mas documentoscopia, que é documento de identidade,

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** renda e residência, a gente sobe manual lá nas na Serasa e na Certa para ter uma validação, né? Mas esse aqui eu tenho que ver lá como que vai ser.

  
  

### 01:27:39

  

**Guilherme Malinski:** Mas vai existir um comportamento da onde eu preciso coletar os documentos e passar por validação automática dos clientes que eu atendo via WhatsApp, tá? Beleza? E aí aqui aí vou só jogar para para Deus aqui, né? Caberia talvez o time de orquestrador direcionar o cliente pro autoserviço, fazer o envio desses, né, para não precisar anexar.

**Luiz Morais:** Mas o orquestrinador, se você entrar em um um step e você não tiver logado, ele redireciona para você fazer login ou cadastro. Você já tem cadastro, redireção, você faz login, depois você volta pro step. Então, se você tiver numa jornada, você sair, entrar em outro browser, em outro aparelho, ele volta pro login e aí depois volta pro step que você tá,

**Guilherme Malinski:** É, o problema,

**Luiz Morais:** ele já trabalha essa

**Guilherme Malinski:** o problema é o cliente que ele dropa da esteira de autoserviço,

**Luiz Morais:** autenticação,

**Guilherme Malinski:** um consultor liga para ele e consegue convencer ele seguir na esteira, entendeu? e mandando os documentos no

**Luiz Morais:** mas ele pode voltar hoje.

**Guilherme Malinski:** WhatsApp.

**Luiz Morais:** Aí vai pedir para autenticar de novo. Depois que autenticar, ele volta pro ponto que ele parou.

  
  

### 01:28:41

  

**Guilherme Malinski:** Não. Sim, mas hoje não existe direcional para voltar pro pro cliente fazer no auto serviço. Hoje o consultor pega ele no cola e ganha comissão de fazer o envio, um WhatsApp com ele. É isso. A gente concorre à esteira do aos serviço com o comercial.

**Luiz Morais:** Ah, entendi. É uma questão mais de de fluxo aí, mas oador ele pode fazer

**Guilherme Malinski:** Isso não. Sim, sim. Isso, isso concorda aí. É por isso que eu comentei,

**Luiz Morais:** isso.

**Guilherme Malinski:** talvez quando for coletar os documentos, isso, isso que você falou, manda um link da URL pro cliente, ele começa de onde ele parou lá

**Luiz Morais:** pode voltar pra autenticação.

**Guilherme Malinski:** no Isso.

**Luiz Morais:** Depois que autenticar, ele volta lá pro step que ele dava, porque o orquestrador ele persiste o step,

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** o estado.

**Erika Miwa Takahama:** Uma dúvida, eh, teria como consultor abrir o componente pelo usuário e ele anexar lá o documento?

**Gustavo Akira Uekita:** Pô, eu acho que pelo O orquestrador teria que ter o OTP, né? Então eu acho que

**Erika Miwa Takahama:** Não,

  
  

### 01:29:40

  

**Luiz Morais:** teria que fazer alguma coisa.

**Erika Miwa Takahama:** né?

**Gustavo Akira Uekita:** não.

**Luiz Morais:** Eu só conheço, pelo que eu conheço, o lead é do próprio usuário, mas eu acho que seria possível adicionar essa essa a validação do

**Gustavo Akira Uekita:** É

**Luiz Morais:** consultor. Acho que seria possível.

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** Não vi isso fazendo, não vi eh não vi isso nos testes que eu fiz com o consultor, é direto com o lead, mas eu acredito que seja possível.

**Gustavo Akira Uekita:** É, mas aí é mais queão,

**Luiz Morais:** Não sei se já tá feito. A saber se já tem algo sobre isso ou não.

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Pode até conversar depois.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Mas acredito que seja uma tendência o consultor poder interagir com lead,

**Gustavo Akira Uekita:** É, mas é,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** ele pode anexar, tecnicamente, ele pode anexar um documento que o próprio cliente enviou para ele.

**Guilherme Malinski:** Só que se ele anexar um próprio documento que o cliente enviou, se tiver lá a função no backofice para ele anexar já resolve também,

**Luiz Morais:** É, no backoffice.

**Guilherme Malinski:** entendeu?

**Luiz Morais:** É verdade.

  
  

### 01:30:35

  

**Luiz Morais:** Talvez faça mais sentido fazer pelo próprio backoffice do que pela pelo orquestrador.

**Guilherme Malinski:** Isso,

**Luiz Morais:** O backofice praticamente já deve ter quase pronto isso

**Guilherme Malinski:** isso, isso. Eu,

**Luiz Morais:** daí.

**Guilherme Malinski:** Guilherme e Gustavo Malinski, que nem eu falei pra galera, mano, é já tá tudo pronto no autoerviço. A gente já tá com mindset do cliente se resolver sozinho lá. A gente tá numa p\*\*\* dor de cabeça para já tratar refluxo em tela. Por isso, cara, vai coletar os documentos. Acabou de negociar com o cliente a condição de crédito, manda o link do auto serviço. Eu fiz isso em AutoT antigo lá. Eu não, eu não ia ter tempo de pedir paraa Trush fazer uma documentoscopia via link para coletar o documento de identidade desse cliente. Eu falei: "Galera, a partir de hoje vocês mandam o link do site pro cliente fazer o envio da biometria, documento de identidade, renda e residência por lá". E aí começou a dar certo. A galera faz, identificaram alguns problemas com a com o parceiro ali de que vem do parceiro, que não tem área logada, não consegue se autenticar porque o login que foi feito no parceiro, eles não têm mais o e-mail para entrar aqui na creditas.

  
  

### 01:31:33

  

**Guilherme Malinski:** Tem falta de informação do que o parceiro manda, tem vários chabus. Quando entrar parceria aí, ai aí aí outro bo aí,

**Luiz Morais:** O problema é que o parceiro cadastra com e-mail diferente do e-mail do do

**Guilherme Malinski:** mas quando chegar Exato,

**Luiz Morais:** lei.

**Guilherme Malinski:** exatamente, é esse o ponto. E aí ele não consegue acessar, enfim,

**Luiz Morais:** É, mas se fosse o mesmo,

**Guilherme Malinski:** mas

**Luiz Morais:** ele conseguiria entrar e recuperar o acesso. O problema é mais essa questão mesmo. Aí coloca o e-mail qualquer um só para preencher

**Guilherme Malinski:** isso então tipo, com o mindset que a galera tá,

**Luiz Morais:** rápido.

**Guilherme Malinski:** eu vou fazer essas provocações, sabe? Para não precisar desenvolver nada backups. Mas se for também vai chamar um end point que a gente já tem pronto de validação e segue a vida, né?

**Luiz Morais:** Agora um comentário rápido. Acho que vale ver com o Aurélio qual é a visão de se o consultor vai ter sempre pelo backofice ou se o consultor vai algum dia interagir com o lead onde isso é uma visão arquitetural também,

**Guilherme Malinski:** Ele vai interagir com o LD, o consultor,

  
  

### 01:32:18

  

**Luiz Morais:** então acho que vale alinhar com ele com

**Guilherme Malinski:** o, ó, o consultor vai entrar em contato com o Lad pela Tuío para eh para fazer

**Luiz Morais:** ele.

**Guilherme Malinski:** negociação.

**Luiz Morais:** Mas pelo backoffice, tudo que o consultor mexer vai ser pelo backoffice, consultar pelo backoffice, se precisar alterar pelo backoffice,

**Guilherme Malinski:** Exato. Exato. Isso.

**Luiz Morais:** entendeu?

**Guilherme Malinski:** Exato. condição do L,

**Luiz Morais:** Então ele nunca vai ter alguma algum componente, alguma interação com lead. Aí voltando aquela resposta que a Érica trouxe, talvez já desista disso

**Guilherme Malinski:** professor.

**Erika Miwa Takahama:** É, na verdade essa foi uma sugestão que a gente ouviu,

**Luiz Morais:** aí.

**Erika Miwa Takahama:** acho que vab, alguém trouxe em alguma reunião para ver se poderia, ao invés de construir no backoff, se fosse mais fácil o consultor ir lá acessar o link do auterviço. Mas pelo que eu tô entendendo é a mesma coisa, né? Então não valeria muito,

**Guilherme Malinski:** mais trabalho.

**Luiz Morais:** Acho que faz mais sentido pelo backofice mesmo.

**Guilherme Malinski:** É,

  
  

### 01:33:09

  

**Luiz Morais:** Até Vitor

**Guilherme Malinski:** deve dar mais trabalho.

**Erika Miwa Takahama:** né?

**Guilherme Malinski:** Exato.

**Luiz Morais:** fraude.

**Guilherme Malinski:** Deve dar mais trabalho o consultor conseguir acessar uma área do Ned pelo próprio BOX.

**Luiz Morais:** Problema de fralde também.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** Abre brecha. Yeah.

**Guilherme Malinski:** Sim, as provocação não gosta trabalho, mas boa. Eh, só para fechar, então tem separar as políticas aqui. Vai ter que, a gente tem uma aqui que o Vitinho comentou que a gente tem que reportar todas as frudes confirmadas paraa resolução seis pro Banco Central. Não sei se isso é nosso,

**Henrique Luiz Sousa:** É nosso

**Guilherme Malinski:** tá?

**Gustavo Akira Uekita:** É nosso

**Guilherme Malinski:** Mas a gente tem que fazer isso porque eles ainda não estão monitorando a tropa daqui sobre as fraudes. Ele falou que se a galera vem fazer um checkup, um checkout, checkout, não, checkup, né? Checkup aqui em nós e a gente vê que eles eles vem que a gente não tá eh confirmando essas frudas que a gente tá identificando, a gente toma um alerta lá.

**Henrique Luiz Sousa:** Aham.

**Guilherme Malinski:** Um bagulho assim,

  
  

### 01:34:08

  

**Henrique Luiz Sousa:** Pô, isso trouxe um outro tema à tona, eh,

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** ó lá.

**Henrique Luiz Sousa:** backofice de trust.

**Gustavo Akira Uekita:** Eu lembrei

**Guilherme Malinski:** Tem C de Que que é isso?

**Henrique Luiz Sousa:** Ah,

**Guilherme Malinski:** Que que é

**Henrique Luiz Sousa:** eh, então o hoje,

**Guilherme Malinski:** isso?

**Henrique Luiz Sousa:** eh,

**Gustavo Akira Uekita:** também.

**Henrique Luiz Sousa:** esses reportes de fraude, o time, o time de fraude, eh, faz ele tem feito ele manual, né, para alguns cenários. E aí eles estão usando uma ferramenta retol. É boa. Valeu. Aqui chamada RIT. Fazia um século que eu não falava dela. Ritu. E ela não é muito boa.

**Guilherme Malinski:** assim.

**Henrique Luiz Sousa:** É R e T O O O L, né? Acho que é isso.

**Gustavo Akira Uekita:** Isso é retudo.

**Guilherme Malinski:** Nossa, escrevi tudo errado.

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** Dá até medo do retudo também.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Tem medo

**Henrique Luiz Sousa:** Pois é.

  
  

### 01:34:57

  

**Henrique Luiz Sousa:** E aí eu tive que no passado fazer umas alterações lá no formulário.

**Gustavo Akira Uekita:** dessa.

**Henrique Luiz Sousa:** Ela é bem chatinha para mexer e e enfim. E aí a gente começou a conversar sobre ter um backoffice de trust para eliminar um ritol e mover para lá essa tela. H, a gente tem outras telas que a gente podia poderia fornecer pro pro pessoal de fraude, que já é relacionado a a biometria, documentoscopia, uma tela de configurações para eles, onde eles pudessem parametrizar eh esse tempo, por exemplo, o a carga que a gente tá tendo agora, único e serasa a cota,

**Luiz Morais:** Acota

**Henrique Luiz Sousa:** né? Então, único e serasa assim,

**Luiz Morais:** isso.

**Henrique Luiz Sousa:** ah, eu quero 50 50 o balanceamento, né? 50 50, quero 70 30. Então eles poderia ter uma tela para parametrizar isso,

**Luiz Morais:** Consultar também.

**Henrique Luiz Sousa:** uma tela para eles parametrizarem o controle de cota, né?

**Gustavo Akira Uekita:** Reporte de fraudes.

**Henrique Luiz Sousa:** Eh, e teriam várias telas para eles utilizarem ali dentro e eliminar o retol e a dependência do time.

**Guilherme Malinski:** É tipo uma tela de parâmetro para time de negócio utilizar.

  
  

### 01:36:08

  

**Henrique Luiz Sousa:** É, seriam várias telas, na verdade, né?

**Guilherme Malinski:** Entendi.

**Henrique Luiz Sousa:** Mas uma delas teria esse essas parametrizações para eles controlarem a a

**Guilherme Malinski:** M.

**Henrique Luiz Sousa:** a os serviços, né? Então, por exemplo, eh hoje a gente tem eh a gente permite que a a o quem tá utilizando determine ali a quantidade de retentativas, né? Nós poderíamos dar essa uma parametrização para eles ali, né? Retentativas máxima. E aí, se eles falarem que o máximo é cinco, não adianta você passar seis, o produto passar seis, que vai usar os cinco dele, deles,

**Guilherme Malinski:** e separado pro produto,

**Henrique Luiz Sousa:** né?

**Luiz Morais:** О.

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** Separado por produto, por exemplo,

**Guilherme Malinski:** Legal,

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** muito legal, cara.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Tinha uma desseguros lá que o time de BP que mexia para discador lá. A gente tinha uma aplicação chama discador que era para ligar pro cliente e quando o cliente atendesse ele

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** direcionava para um consultor e aí eles configuravam lá o tanto de discagens a cada 5 minutos.

  
  

### 01:37:02

  

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Era: "Nossa, essa aplicação era da hora, mano. Dava até dor de cabeça. É muito louco". E era tudo o time de BP, sabe?

**Henrique Luiz Sousa:** Legal.

**Guilherme Malinski:** Tinha dia lá, pô, às 9, eu sei que poca muito lead, vou descar mais, né? Então eles colocavam lá 100 descagens em 5 minutos.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Aí ele descava da hora. Isso aí é legal muito legal essa, viu? Eu gostei bastante. Tira toda a dependência com flag smip que a gente tem,

**Henrique Luiz Sousa:** Legal.

**Guilherme Malinski:** né, pô, 10% de consignado, que era cinco para não sei quem.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Se a gente sobe pra tela de backofice, o time de trush que pode se organizar para para essas.

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** Legal. p\*\*\*\*, top. Essa é da hora,

**Henrique Luiz Sousa:** Show.

**Guilherme Malinski:** hein? Até arrepiei. Isso é da hora.

**Henrique Luiz Sousa:** É,

  
  

### 01:37:41

  

**Guilherme Malinski:** Lembrei de outra, né? Custom tabs também, né, galera? Olha só que coisa boa,

**Gustavo Akira Uekita:** Ui ui ui ui.

**Guilherme Malinski:** né? Ô, vamos.

**Henrique Luiz Sousa:** verdade,

**Guilherme Malinski:** Será que cabe tudo nesse Q3 aqui?

**Henrique Luiz Sousa:** né?

**Luiz Morais:** ficando verde.

**Guilherme Malinski:** É coisa, hein? p\*\*\*,

**Gustavo Akira Uekita:** Meu Deus,

**Guilherme Malinski:** é coisa não.

**Gustavo Akira Uekita:** qual é coisa do bord

**Guilherme Malinski:** Top

**Henrique Luiz Sousa:** Ó,

**Gustavo Akira Uekita:** mesmo?

**Henrique Luiz Sousa:** o bom é que o Thago,

**Guilherme Malinski:** aí esse

**Henrique Luiz Sousa:** Luiz e o Akira estão animados aí com o Cláudio, ó. Então,

**Guilherme Malinski:** sorrisão aí no rosto, né?

**Henrique Luiz Sousa:** eh, com múltiplos agentes rodando,

**Guilherme Malinski:** A tropa tá tá aqui

**Henrique Luiz Sousa:** né?

**Luiz Morais:** Vou criar mais agentes

**Gustavo Akira Uekita:** Luiz, pode criar um mobile core, mobile dashboardi.

**Henrique Luiz Sousa:** Então,

**Gustavo Akira Uekita:** Vamos fazer um especial em cada

**Luiz Morais:** criar mais a gente.

**Gustavo Akira Uekita:** nossa,

**Luiz Morais:** Até o Henrique já tem clone também,

  
  

### 01:38:17

  

**Thiago Lobo Da Silva:** M.

**Guilherme Malinski:** passar até paraa Érica aí fazer

**Luiz Morais:** cara. Aí, então tá tá de boa.

**Gustavo Akira Uekita:** vamos fazer uns cinco clones,

**Luiz Morais:** Ah.

**Guilherme Malinski:** esse esse tanto de coisa.

**Gustavo Akira Uekita:** gente.

**Guilherme Malinski:** Tem trampa até pra Érica aí começar a codar também. Érica aí, ó. Vou dar o cláuder as coisas aí.

**Luiz Morais:** Olha

**Guilherme Malinski:** Não,

**Erika Miwa Takahama:** Sei de nada

**Guilherme Malinski:** top.

**Henrique Luiz Sousa:** Erik, E aí o Lemon Pai,

**Erika Miwa Takahama:** não.

**Henrique Luiz Sousa:** vocês vão vão começar a brincar com a com as telinhas também,

**Gustavo Akira Uekita:** No.

**Henrique Luiz Sousa:** né?

**Erika Miwa Takahama:** Para codar.

**Henrique Luiz Sousa:** Lá.

**Erika Miwa Takahama:** É,

**Henrique Luiz Sousa:** Aí sim, ó. Ah, a Érica já vai entregar pronto as telas para nós,

**Erika Miwa Takahama:** aprova meu PR aí.

**Luiz Morais:** aí.

**Erika Miwa Takahama:** Aprova meu PR aí,

**Henrique Luiz Sousa:** né?

**Erika Miwa Takahama:** gente. Vai ser só isso agora.

**Henrique Luiz Sousa:** Show. Bom demais.

  
  

### 01:38:58

  

**Guilherme Malinski:** Vai ser da hora,

**Luiz Morais:** Érica já vai configurar o ambiente. Ela tava falando em configurar um ambiente hoje aqui,

**Guilherme Malinski:** mano.

**Luiz Morais:** se vocês entrarem.

**Erika Miwa Takahama:** Só falta isso, hein, ó.

**Guilherme Malinski:** c\*\*\*\*\*\*, tá perto, hein,

**Henrique Luiz Sousa:** Aí sim.

**Guilherme Malinski:** mano? Tá perto.

**Gustavo Akira Uekita:** Eh

**Guilherme Malinski:** Eu tô falando muito com o Edu, ô Henrique. Você tinha falado lá que tem bastante coisa que já dá para começar.

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** Eu falei com ele nessa impressão que teve aí eu tenho que retomar essas discussões aí que é legal

**Henrique Luiz Sousa:** Pode crer.

**Guilherme Malinski:** mesmo. Cara,

**Henrique Luiz Sousa:** Aham.

**Guilherme Malinski:** eu não, eu não escrevo uma tarefa sem o Cloud mais no Gira. Eu não documento nada sem nada. Eu não,

**Henrique Luiz Sousa:** Mais nada sem ele,

**Guilherme Malinski:** cara,

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** eu não olho a anotação de de reunião sem ele, eu mando ele olhar. Tanto que de sexta a gente de produto tem que fazer um BPN,

**Henrique Luiz Sousa:** Угу.

**Guilherme Malinski:** né, um reporte dos dois times que a gente tem lá pro Mazuki, né, para ele faz passar pro Sérgio.

  
  

### 01:39:42

  

**Guilherme Malinski:** Mano, eu criei o tem já tinha, né, uma skill para isso. Ele as anotações é nas anotações da Planning da Daily, o meu roadmap aqui desenhado. Aí eu peço para ele dar um alô no que tá com verdinho,

**Henrique Luiz Sousa:** Угу.

**Guilherme Malinski:** que é considerado entregue. Olha o board de app, ele faz um resumão de tudo. Cara, é muito louco.

**Henrique Luiz Sousa:** Top,

**Guilherme Malinski:** Assim,

**Henrique Luiz Sousa:** hein?

**Guilherme Malinski:** passo era tudo na mão,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** né? Eu olhava lá o board, anotava.

**Henrique Luiz Sousa:** é. Eu fiz por um tempo para na Lua esses reportes aí também. A gente não tinha PM antes,

**Guilherme Malinski:** Lo,

**Henrique Luiz Sousa:** né? E aí com a saída do Pedro, Pedro Correia, que era que era o meu meu gestor, sobrou para mim fazer, né? Aí falou: "Ó, você precisa fazer o reporte aqui do do seu seus filmes." Aí eu ia eu lá toda sexta-feira preencher a planilha do do PM lá.

**Guilherme Malinski:** e quando eu esquecia,

  
  

### 01:40:32

  

**Henrique Luiz Sousa:** Quinta

**Guilherme Malinski:** mandava no domingo,

**Henrique Luiz Sousa:** sexta-feira.

**Guilherme Malinski:** mandava no sábado à noite. Nossa senhora. Aí era f\*\*\*. Mas da hora. Temos temas, hein, galera.

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** Eu vou vou organizar esse board aqui, tá? Eu vou considerar um esforço de alguns aqui. Na verdade, eu vou juntar os macrotemas, eu vou mandar ali no nosso canal do Slack todos os macrotemas. Se a gente conseguir uma macro estimativa para mim poder preencher a PI Planing lá, que eles pedem data de início e data fim, eu consigo só para criar iniciativa,

**Henrique Luiz Sousa:** Ah.

**Guilherme Malinski:** tá? Aí eu vou mandar uma por uma lá das que a gente considera que é importante para Q3. Eu vou fazer um uma listinha ali e aí um chute muito grande assim, tá? Para preencher esse Q3 aqui e remover algumas coisas. E outro ponto, eu pensei em paralelizar apenas duas tarefas aqui pro time, tá? Pra gente conseguir se ajudar sempre mais um deve se ajudando na outra,

**Henrique Luiz Sousa:** อ

  
  

### 01:41:24

  

**Luiz Morais:** Mas tem que ver,

**Guilherme Malinski:** um antecipando mais fight.

**Luiz Morais:** Gui, porque agora com as IAS, eh, às vezes se, eh, paralelizar poucas tarefas fica muito blocked. Pode fazer sentido. Às vezes cada deve um projeto, mas nós fizemos isso, quase isso, nesse último aqui já vai ter outro projeto com menos blocos que vai ser melhor paralisar menos pra questão

**Henrique Luiz Sousa:** Угуm.

**Luiz Morais:** de um deve não ficar sem contexto dos outros projetos. Aí acho que vale muita avaliação caso a caso pra gente tá adaptando essas essa nova fase da IA.

**Gustavo Akira Uekita:** É, mas eu acho que só fazer o planejamento junto já gera contexto

**Luiz Morais:** É perfeito. Boa, boa. Planejamento sempre junto é muito bom por causa do contexto.

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** Quando não fazem juntos, algum ou dois devos fica sem contexto e aí é ruim para também fazer alguma troca,

**Guilherme Malinski:** Então,

**Luiz Morais:** algum random, fica

**Guilherme Malinski:** beleza.

**Henrique Luiz Sousa:** Mhm.

**Guilherme Malinski:** Tá, eu vou eu vou tentar estruturar em três em paralelo aqui, então, tá? três em paralelo aqui para a gente conseguir entregar tudo em Q3 sem

**Henrique Luiz Sousa:** Uhum.

  
  

### 01:42:24

  

**Guilherme Malinski:** fugir muito também, paralelizar muito também muitos temas diferentes dado que cada um vai ser uma coisa aqui, não sei, tá? Então a gente pode vendo conforme eu fui novo aí da de no dia a dia, mas eu não sei, a gente pode mudar também,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** não tem problema.

**Henrique Luiz Sousa:** eu sugeriria que a gente eh considere dois em paralelo, que o que você propôs inicialmente e caso a gente vá sentindo que

**Guilherme Malinski:** Aí antecipa,

**Henrique Luiz Sousa:** dá para fazer para puxar três,

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** eh, a gente vai antecipando, né?

**Guilherme Malinski:** Perfeito. Tá

**Henrique Luiz Sousa:** Acho que é que é mais seguro do que a gente planejar o quarter inteiro pondo três

**Guilherme Malinski:** bom,

**Henrique Luiz Sousa:** ali, né?

**Luiz Morais:** É,

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** perfeito. Boa. Eu vou fazer essa lista.

**Luiz Morais:** são 18 com os dois amarelos, né?

**Gustavo Akira Uekita:** Nossa

**Guilherme Malinski:** Oi.

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** 18 com os dois amarelinhos.

**Gustavo Akira Uekita:** senhora.

**Guilherme Malinski:** Sei lá, tem coisa para caramba aqui, mano.

  
  

### 01:43:15

  

**Luiz Morais:** Ainda apareceu mais um aí,

**Gustavo Akira Uekita:** É quase 20 aquela hora.

**Luiz Morais:** rapaz.

**Guilherme Malinski:** Tem coisa para caramba aqui.

**Gustavo Akira Uekita:** Estamos quase 20 galera.

**Guilherme Malinski:** Tem coisa para

**Luiz Morais:** Apareceu dois. Eu fui brincar, ele levantou, apareceu mais dois.

**Guilherme Malinski:** caramba.

**Luiz Morais:** É o 20.

**Henrique Luiz Sousa:** É só 15. Só tem 15 dentro do quadro. É isso, hein?

**Luiz Morais:** É,

**Gustavo Akira Uekita:** É, é isso,

**Luiz Morais:** tem quatro

**Gustavo Akira Uekita:** galera. É isso. O que tá fora é

**Luiz Morais:** fora.

**Henrique Luiz Sousa:** Gu vai tirar mais uns quatro, cinco aí

**Gustavo Akira Uekita:** Q4.

**Guilherme Malinski:** Vai sobrar só 11, galera.

**Henrique Luiz Sousa:** ainda.

**Guilherme Malinski:** Tá de boa. Não, da hora.

**Luiz Morais:** É

**Guilherme Malinski:** Mas é bom, cara. Foi bom ter feito essa agenda aqui.

**Luiz Morais:** isso.

**Guilherme Malinski:** Muito produtiva pra gente mapear essas coisas aqui. Eu vou mandar lá no canal, tá?

**Henrique Luiz Sousa:** Boa.

  
  

### 01:43:45

  

**Guilherme Malinski:** Para me ajudarem tecnicamente. Cara, muito macro mesmo, tá? Aqui solução adicionar documentoscopia chuto um mês.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Não tem problema, a gente se organiza para tudo, tá? Eh,

**Henrique Luiz Sousa:** Mhm.

**Guilherme Malinski:** backend, tela e aí eu consigo ir criando elas ali na PRP. Eu já pedi um um espacinho a mais ali pra Carol, tá? que é a a moça de Tpmaa que faz o gerenciamento do tempo para a gente se organizar.

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** A agenda mesmo de PI Planning é lá na quinta-feira, acho que é lá na quinta-feira. Então até lá eu acredito que dá tempo de eu criar as iniciativas e a gente prever esses esforços aí, tá? Mas se der para mandar até segunda para mim é melhor.

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** Aí eu mando

**Henrique Luiz Sousa:** não faz o seguinte aqui, eh,

**Guilherme Malinski:** ali.

**Henrique Luiz Sousa:** vamos pegar 15 minutos do da daily de amanhã e a gente e a gente já faz esse chute aí,

**Thiago Lobo Da Silva:** Ne.

**Guilherme Malinski:** Ora, pode ser

**Henrique Luiz Sousa:** né? Não, não,

  
  

### 01:44:36

  

**Guilherme Malinski:** fechado.

**Henrique Luiz Sousa:** não é não é nada escrito em pedra, é mais pra gente tentar dimensionar o que cabe no quarter ou não,

**Guilherme Malinski:** Perfeito.

**Henrique Luiz Sousa:** né? Então vamos dar esta essa chutada aí.

**Guilherme Malinski:** Maravilha. Pode ser. Aí eu já organizo aqui isso,

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** eu organizo os macros para tirar essas questões daqui, deixo elas bem bonitinhas aqui.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** E aí eu eu deixei embaixo de produto também aqui algumas coisas que eu vou fazer,

**Henrique Luiz Sousa:** Sim.

**Guilherme Malinski:** né? Só para deixar no jeito ali também.

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Boa.

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** Maravilha.

**Henrique Luiz Sousa:** aí a gente puxa a mesma coisa em contracts também. Aí já já dá para cadastrar tudo na sexta.

**Guilherme Malinski:** Boa.

**Henrique Luiz Sousa:** Eu te ajudo se for preciso.

**Guilherme Malinski:** Perfeito. Não, maravilha.

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Fechada. Boa ideia.

**Henrique Luiz Sousa:** Demorou.

**Erika Miwa Takahama:** Deixa eu aproveitar só para fazer uma pergunta rápida.

  
  

### 01:45:13

  

**Erika Miwa Takahama:** O sobre o componente de renda, eh, quando vocês estão planejando, vocês vão pike antes de começar,

**Thiago Lobo Da Silva:** อ

**Erika Miwa Takahama:** tá? Sim, né? Tá. Quando vocês estão pensando em puxar,

**Guilherme Malinski:** Is

**Gustavo Akira Uekita:** É,

**Luiz Morais:** Quem termina primeiro essas acabando,

**Gustavo Akira Uekita:** é assim, quem tiver livre aí já pega assim.

**Luiz Morais:** né?

**Erika Miwa Takahama:** tá?

**Henrique Luiz Sousa:** Achei que o Akira já tava

**Gustavo Akira Uekita:** Ah, não, não, não,

**Henrique Luiz Sousa:** fazendo.

**Gustavo Akira Uekita:** não, que eu tô consegindo um bug que eu encontrei aqui,

**Erika Miwa Takahama:** Porque

**Gustavo Akira Uekita:** galera.

**Henrique Luiz Sousa:** Tá bom.

**Gustavo Akira Uekita:** Literalmente me reportaram bug, eu tô corrigindo. Eu já começo te rindo.

**Erika Miwa Takahama:** tá. Eh, porque eu tava pensando do que o Henrique falou de fazer o Lemonpie já no componente de renda.

**Henrique Luiz Sousa:** Boa.

**Erika Miwa Takahama:** Se vocês toparem, eu topo fazer já com o Lemon Pie. E aí é menos um componente para fazer migração depois. Eh, só que eu acho que só tem que ter uma validação ali no spike de entender com a galera se como que tá o Lemon Pie, né?

  
  

### 01:46:08

  

**Henrique Luiz Sousa:** Hum. Eh, acho que tem um ponto que eu lembrei agora que a gente pretendia reaproveitar telas do do de endereço,

**Erika Miwa Takahama:** de residência.

**Henrique Luiz Sousa:** né, de residência.

**Gustavo Akira Uekita:** É,

**Erika Miwa Takahama:** Putz,

**Henrique Luiz Sousa:** Então,

**Gustavo Akira Uekita:** a gente a gente já faria migração na teoria,

**Erika Miwa Takahama:** é verdade.

**Henrique Luiz Sousa:** eh acho que seria arriscado fazer isso

**Gustavo Akira Uekita:** né?

**Erika Miwa Takahama:** É verdade.

**Henrique Luiz Sousa:** agora.

**Erika Miwa Takahama:** Tá tudo bem.

**Gustavo Akira Uekita:** Tá, tá se

**Guilherme Malinski:** Mas vai ter um espacinho aí, tá,

**Erika Miwa Takahama:** Então,

**Guilherme Malinski:** Érica? Carinhosamente vai ter um espacinho para refaturar tudo.

**Gustavo Akira Uekita:** ativado.

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** Acho que é melhor, né?

**Erika Miwa Takahama:** carinhosamente lá na última semana do

**Guilherme Malinski:** Por conta do Relaxa.

**Henrique Luiz Sousa:** vai ter um

**Erika Miwa Takahama:** quarter.

**Gustavo Akira Uekita:** O qu vai ter aquela nesses quatro dias,

**Guilherme Malinski:** Lá lá na lá na W lá na W4 de setembro ali

**Henrique Luiz Sousa:** espacinho.

  
  

### 01:46:41

  

**Gustavo Akira Uekita:** viu?

**Guilherme Malinski:** ele vai ter uma semaninha só para ele,

**Erika Miwa Takahama:** Entende Entendi,

**Guilherme Malinski:** tá bom? Que vai escorregar para Q4.

**Erika Miwa Takahama:** entendi. Да.

**Gustavo Akira Uekita:** É,

**Guilherme Malinski:** Beleza.

**Gustavo Akira Uekita:** sabe o último os último dia de Q?

**Guilherme Malinski:** Ô,

**Gustavo Akira Uekita:** Três assim,

**Guilherme Malinski:** quando o Luiz comentou ali do ah,

**Gustavo Akira Uekita:** ó.

**Thiago Lobo Da Silva:** อ

**Guilherme Malinski:** quem terminar a primeira acaba, mano.

**Henrique Luiz Sousa:** Eh

**Guilherme Malinski:** Me vê esse vídeo na cabeça aqui, mano. Esse vídeo é engraçado. Tipo, quem terminar primeiro pega, né? Não sei se ver esse

**Guilherme Malinski's Presentation:** Danilo, depois que você terminar de limpar aí,

**Gustavo Akira Uekita:** Да.

**Guilherme Malinski's Presentation:** eu quero ter uma conversa com você sobre umas mensagens que eu achei no seu celular,

**Guilherme Malinski:** vídeo.

**Guilherme Malinski's Presentation:** viu? Tá bom. Eu não falei pra você. Que que é isso, Danilo? Tô quase terminando aqui, Danilo.

**Guilherme Malinski:** Ninguém ninguém vai acabar nunca, né? Esse componente de residência para puxar esse spike aí, né?

**Gustavo Akira Uekita:** Nossa Senhora.

**Thiago Lobo Da Silva:** Так.

**Guilherme Malinski:** É meu da hora.

**Gustavo Akira Uekita:** Nossa.

**Guilherme Malinski:** Bom,

**Gustavo Akira Uekita:** Ah,

**Guilherme Malinski:** fechou,

**Gustavo Akira Uekita:** falando.

**Guilherme Malinski:** galera.

**Henrique Luiz Sousa:** Valeu,

**Guilherme Malinski:** Beleza. Aí,

**Gustavo Akira Uekita:** Beleza.

**Erika Miwa Takahama:** Valeu,

**Luiz Morais:** Valeu,

**Guilherme Malinski:** aí amanhã a gente na dele lá a gente pega os 15 minutinhos lá para

**Henrique Luiz Sousa:** gente.

**Erika Miwa Takahama:** pessoal.

**Guilherme Malinski:** fechar.

**Gustavo Akira Uekita:** Valeu,

**Erika Miwa Takahama:** Deixa eu.

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** pessoal.

**Guilherme Malinski:** Valeu, galera.

**Henrique Luiz Sousa:** Valeu.

**Luiz Morais:** Valeu,

**Henrique Luiz Sousa:** Até mais.

**Luiz Morais:** pessoal.

**Guilherme Malinski:** Estamos junto.

**Henrique Luiz Sousa:** Ciao.

**Gustavo Akira Uekita:** Aim.

**Henrique Luiz Sousa:** Ciao.

  
  

### A transcrição foi encerrada após 01:47:42

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr