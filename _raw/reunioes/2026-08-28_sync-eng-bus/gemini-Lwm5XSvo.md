# **ð Observações**  

 ago. 28, 2026

## **Sync Eng BUs**

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [Sync Eng BUs](https://calendar.google.com/calendar/event?eid=NDZxcmV1ZGMzNnAwMXA2cGoxOXBzaXBxbmpfMjAyNjA4MjhUMTkwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Notes - \[Proposta\] Sync Eng BUs](https://docs.google.com/document/d/1neCOqO4BCcaRv7r6u75pFhRyPkK0V6tKk8ekJys9DQQ/edit)

  
  

### **Resumo**

Discussão técnica cobriu gestão de agendas e operações, priorizando a migração de sistemas legados e automação.  
  
**Gestão e Vendas Operacionais**  
Equipes enfrentaram bloqueios em testes de ponta a ponta e gestão de calendários. O foco comercial priorizou incentivos para conversão de vendas antes do evento externo.  
  
**IA, Observabilidade e Governança**  
Integrações de inteligência artificial automatizam fluxos entre design e engenharia para minimizar divergências. Falhas de observabilidade e riscos de segurança em automações de baixo nível foram identificados.  
  
**Migração de Sistemas Legados**  
Equipes decidiram realizar a reescrita do sistema legado de finanças para a pilha de tecnologia padrão da empresa. O planejamento envolve isolar componentes para garantir estabilidade operacional.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção de calendários por time** A criação de calendários específicos por time é estabelecida como o padrão de gestão de agendas para evitar problemas de permissão e modificação associados a agendas individuais.
  - **Estratégia para venda da moto** A venda da moto antes do offsite é definida como uma prioridade estratégica, permitindo o uso de descontos ou incentivos extras para concretizar o negócio caso a venda não ocorra organicamente.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Criar calendário diário: Criar um novo calendário para as reuniões diárias das ferramentas do CJ para facilitar o gerenciamento de permissões.
  - \[Andre Da Silva Cardoso\] Detalhar problemas SIS Open: Enviar os detalhes técnicos sobre os problemas com o SIS Open e os webhooks para possibilitar a tratativa.
  - \[Eduardo Maçan\] Escalar SIS Open: Entrar em contato com a L para direcionar os detalhes recebidos sobre as pendências do SIS Open.
  - \[Eduardo Maçan\] Compartilhar planilha certificados: Publicar o link da planilha de monitoramento de certificados de aplicação no canal da equipe.
  - \[Eduardo Maçan\] Validar certificados HTTPS: Desenvolver um script para conectar via HTTPS em cada URL da lista, extrair os dados dos certificados e verificar sua validade.
  - \[Ronaldo Dias\] Compartilhar gravação: Enviar gravação da sessão para os interessados e adicionar novos participantes ao convite da próxima reunião.
  - \[Ronaldo Dias\] Apresentar dashboard: Preparar e apresentar uma sessão sobre automação de dashboards e análise de relatórios.
  - \[Ronaldo Dias\] Convidar Manuel: Entrar em contato com Manuel para convidá-lo a realizar uma apresentação na próxima sessão do Cloud with Me.
  - \[Andre Da Silva Cardoso\] Planejar agenda: Estabelecer uma cadência de reuniões com Eron para planejar os próximos passos da refatoração e preparar uma apresentação para Eduardo Maçan.
  - \[Eduardo Maçan\] Documentar módulos: Analisar a estrutura da aplicação e gerar uma documentação detalhando o papel de cada módulo.
  - \[O grupo\] Atualizar BPM: Notificar Eduardo Maçan sobre quaisquer novidades ou implementações relevantes para a atualização do documento do BPM.

  
  

### **Detalhes**

  - **Alocação de Convites de Calendário**: Andre Da Silva Cardoso tentou transferir convites de reuniões de CJ para Renan Santos, mas o processo falhou, levando Renan Santos a anunciar o cancelamento das reuniões diárias a partir da próxima semana para criar um novo calendário. Ronaldo Dias expressou receio em deletar convites antigos de suas agendas, citando reuniões como a do "chapter de desenvolvimento", devido ao risco de removê-los para todos os participantes.
  - **Gerenciamento de Agendas e Calendários por Time**: Para evitar falhas de permissão e perda de eventos quando pessoas deixam a empresa, Renan Santos adotou a criação de calendários específicos por time, citando a inclusão de Ronaldo Dias e Tati no calendário do time de "Orchestration" para conceder autonomia de edição. Andre Da Silva Cardoso ressaltou que no México a gestão de agenda enfrenta instabilidades devido às alterações frequentes promovidas por Gabi conforme compromissos prioritários.
  - **Status da Operação de Venda e Financiamento de Motos**: Andre Da Silva Cardoso informou que o sistema de vendas de motos está funcional, aguardando apenas a conclusão completa da jornada por um comprador. Ele relatou que uma proposta chegou à etapa de formalização, mas foi negada ao final. Ronaldo Dias sugeriu o uso do sábado para tentar alavancar a operação, ressaltando que, com base em sua experiência no setor de \*Equity\*, o dia apresenta boa movimentação operacional.
  - **Estratégia Comercial e Meta do Offsite**: Eduardo Maçan enfatizou a meta de concluir a venda da moto antes do início do \*offsite\*, agendado para começar na segunda-feira. Ele revelou conversas com Sve e Carlos para aplicar ações agressivas, como dar descontos adicionais ou comissão maior ao vendedor, a fim de forçar o fechamento e registrar simbolicamente a venda antes do evento. Renan Santos concordou em oferecer incentivos para converter clientes hesitantes.
  - **Bloqueio nos Testes End-to-End com a Recupera**: Andre Da Silva Cardoso e Thyago Ranzula Nemeth relataram um bloqueio na execução de testes \*end-to-end\* envolvendo \*webhooks\* de acordo e boleto, ocasionado por pendências de contato com a equipe da Recupera (SIS Open / Collections). Ronaldo Dias sugeriu a mediação de Alu, que faz uso recorrente do sistema. Eduardo Maçan solicitou o envio dos detalhes do problema para direcionar a demanda diretamente a Alu na segunda-feira.
  - **Varredura e Mapeamento de Certificados Expirados**: Ronaldo Dias e Rodrigo mapearam uma lista contendo certificados de aplicações marcados como expirados no sistema da empresa. Ronaldo Dias compartilhou a planilha com Andre Da Silva Cardoso, Thyago Ranzula Nemeth e Leandro Varella Tocachelis. Renan Santos e Ronaldo Dias constataram que a maioria dos registros indicava datas de expiração antigas (como anteriores a 2020), afetando credenciais AWS, Kubernetes e Kibana.
  - **Hipóteses sobre os Certificados e Automação de Checagem**: Andre Da Silva Cardoso e Henrique Luiz Sousa sugeriram que os certificados vencidos podem ser resíduos de infraestruturas inativas, testes com DNS pendentes ou sobras de migrações anteriores. Eduardo Maçan sugeriu a criação de um \*script\* usando Claude para conectar via HTTPS e validar o status real das URLs em até duas horas. Andre Da Silva Cardoso relembrou sua experiência na Globo, onde utilizou \*scripts\* em Python para validar a validade de 36.000 URLs.
  - **Uso de Inteligência Artificial e MCP no Obsidian**: Eduardo Maçan demonstrou sua estrutura de organização pessoal usando o Obsidian integrado com o Model Context Protocol (MCP) do Claude, mapeando reuniões, projetos e pessoas (como o histórico de temas com Igor). Ele explicou que o agente responde diretamente sobre decisões passadas sem necessidade de ler históricos longos. Ronaldo Dias e Renan Santos compartilharam suas experiências com o uso de cadernos físicos e anotações informais em empresas anteriores.
  - **Handoff de Design para Engenharia com IA**: Renan Santos e Ronaldo Dias detalharam a iniciativa em conjunto com a equipe de produtos para automação de código e \*design system\* (Lemon Pie). O fluxo utiliza um agente/skill para criar histórias no Jira, que por sua vez alimenta a geração de telas no Figma pelo Claude Code através do MCP. A engenharia utiliza o \*harness\* do Claude Code para consumir tokens de \*design\* do Figma e implementar componentes no React/Vue de forma direta, minimizando divergências de espaçamento e tipografia.
  - **Monitoramento Automático de Usabilidade**: Renan Santos informou que um dos agentes de IA em teste utiliza dados do Datadog como referência para identificar erros de experiência do usuário (UI) e gerar automaticamente \*tasks\* de correção integradas ao fluxo do Figma. Ronaldo Dias mencionou que Mateus Alcova apresentou uma demonstração prática desse ecossistema em uma sessão do \*Cloud with Me\*, demonstrando a implementação de uma tarefa real via integração do Lemon Pie com o Figma.
  - **Sugestões para os Próximos "Cloud with Me"**: Eduardo Maçan e Ronaldo Dias discutiram temas para as próximas edições do evento interno \*Cloud with Me\*. As propostas incluem automações da equipe de componentes, visualização de métricas/dashboards operacionais e a divulgação do \*Starter Kit\* de IA — liderado por Daniel na IA Factory —, visando aumentar a adesão da ferramenta e otimizar o consumo de tokens.
  - **Desafios de Observabilidade e Alarmes Excessivos**: Andre Da Silva Cardoso reportou preocupação com a baixa observabilidade nos sistemas atuais de sua frente, ressaltando o risco de atuar "no escuro" e prometendo priorizar essa estruturação após a entrega da frente de cartões. Ronaldo Dias e Andre Da Silva Cardoso compararam o excesso de alarmes irrelevantes da infraestrutura ao "efeito do menino e o lobo", mencionando um incidente ocorrido no México no qual a operação ficou sem \*leads\* até as 15h porque a equipe ignorou o alarme habitualmente ruidoso. Eduardo Maçan e Andre Da Silva Cardoso sugeriram o uso do agente "Zelador" (Aurélio) para instruir e sugerir envios de eventos ao Datadog automaticamente.
  - **Governança de APIs e Riscos de Segurança**: Andre Da Silva Cardoso demonstrou receio em liberar APIs da estrutura de Home para usuários não técnicos. Ronaldo Dias ressaltou problemas graves de governança, citando que automações via N8N e Make criadas por \*Business Partners\* utilizam credenciais abertas. Ele relembrou um incidente anterior em que um fluxo do Make disparava 100 requisições por minuto contra um serviço legado de Home (que paginava em memória para 40 usuários), derrubando a aplicação repetidamente sem tempo para o \*autoscaling\* responder.
  - **Reescrita do Sistema Home Fin (PHP para Tech Stack Creditas)**: Eduardo Maçan, Andre Da Silva Cardoso e Leandro Varella Tocachelis abordaram o projeto stealth para reescrever o sistema legado do Home Fin, migrando a arquitetura sem \*framework\* em PHP/MySQL para as tecnologias padrão da empresa. Eron e Eduardo Maçan já estão executando a aplicação localmente via Docker. Andre Da Silva Cardoso agendou uma reunião com Eron para estruturar os passos do planejamento e propor alinhamentos semanais.
  - **Estratégias de Migração e Arquitetura do Legacy**: Eduardo Maçan e Ronaldo Dias discutiram a viabilidade de isolar o \*backoffice\* da intranet e os portais de clientes. Eduardo Maçan pontuou que a intranet em Laravel atua via chamadas de API contra o \*backend\* sem \*framework\*, o qual acumula regras de negócio espalhadas em instruções SQL e condicionais. Ronaldo Dias recomendou fatiar a migração em partes menores e priorizar os gargalos do \*backend\*, evitando reescrever toda a interface de uma só vez.
  - **Arquiteturas de Alta Volumetria e Histórico Técnico**: Eduardo Maçan e Andre Da Silva Cardoso compartilharam experiências em arquitetura de dados na Globo, relembrando a transição de \*inserts\* síncronos no Oracle para escrita em arquivos com consumo assíncrono direcionado ao BigTable no Globo Play. Eles discutiram também a logística de escalonamento para a votação do Big Brother Brasil e sistemas de apuração de eleições, ponderando sobre o desafio de convencer as áreas de negócio a aceitar dados em lote com \*delay\* (ex: D+1 hora) em troca de estabilidade e capacidade de processamento em larga escala.
  - **Relato sobre Migração de Código para Nuvem**: Ronaldo Dias compartilhou uma observação sobre como pegaram o código do Clou após o vazamento de código e o migraram inteiramente da noite para o dia, comentando que imaginava utilizar a nuvem, ponto que foi confirmado por Eduardo Maçan e Andre Da Silva Cardoso.
  - **Atualizações sobre o BPM e Ingestão de Dados com Redundância do Serasa e Certa**: Eduardo Maçan questionou se havia algo para reportar no BPM, mencionando a ativação da redundância do Serasa. Andre Da Silva Cardoso observou que nesta semana ocorreu um incidente com o Serasa, mas a entrega foi realizada da mesma forma. Henrique Luiz Sousa esclareceu que a captura foi ligada e que, na parte de ingestão, estão atualmente operando com duas SDKs: a do Serasa e a da Certa. Henrique Luiz Sousa explicou que a assertividade e a conversão estão sendo validadas na esteira nova.
  - **Status da Liberação na Esteira Nova e Próximos Passos no BPM**: Respondendo às perguntas de Eduardo Maçan sobre a abrangência e o período de funcionamento da funcionalidade, Henrique Luiz Sousa informou que ela está presente por enquanto apenas na esteira nova. Além disso, estão puxando o \*Inner search\* em benefícios para liberar a experiência, com expectativa de conclusão para a semana seguinte. Henrique Luiz Sousa explicou que testes de validação na esteira nova foram realizados nos dois dias anteriores, mas o sistema estava sendo desligado ao fim do dia. No momento do alinhamento, Luís estava finalizando a análise dos números para definir se a funcionalidade permaneceria ligada durante o fim de semana ou se seria desligada para ser ativada efetivamente na segunda-feira. Eduardo Maçan alinhou que o assunto será revisitado na semana seguinte, notando que a CNC apresentará no próximo BPM por estarem no \*offsite\*, e pediu que a equipe o avisasse sobre novidades implementadas para que pudessem ser editadas no documento do BPM durante o fim de semana.
  - **Encerramento da Reunião**: Eduardo Maçan, Ronaldo Dias, Henrique Luiz Sousa, Leandro Varella Tocachelis e Andre Da Silva Cardoso finalizaram a reunião desejando bom fim de semana e despedindo-se.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=4gM-cgKdCz_mxNs1D9V0DxIOOBEBMgUIigIgABgFCA&detailLevel=longer&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis