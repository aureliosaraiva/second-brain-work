# ð Observações  

 jun. 19, 2026

## Sync Eng BUs

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [Sync Eng BUs](https://calendar.google.com/calendar/event?eid=NDZxcmV1ZGMzNnAwMXA2cGoxOXBzaXBxbmpfMjAyNjA2MTlUMTkwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Notes - \[Proposta\] Sync Eng BUs](https://docs.google.com/document/d/1neCOqO4BCcaRv7r6u75pFhRyPkK0V6tKk8ekJys9DQQ/edit)

  
  

### Resumo

A reunião abordou reestruturação da equipe, mapeamento de riscos operacionais e diretrizes para autonomia técnica.  
  
**Reestruturação interna de papéis**  
Realinhamento de responsabilidades ocorreu após desligamentos, centralizando temporariamente demandas de ferramentas e comunicações. Estabilidade operacional foi mantida durante esta fase de transição interna.  
  
**Mapeamento de riscos operacionais**  
Identificação de processos críticos e falhas de redundância em backups na Amazon Web Services ocorreu durante a revisão. Estratégia de inteligência artificial focou em concentrar conhecimento internamente para garantir continuidade.  
  
**Autonomia e migração tecnológica**  
Decisão de migrar a arquitetura atual para novas tecnologias através de projetos paralelos independentes contornará a rigidez dos processos de aprovação.

  
  

### Próximas etapas

  - \[Eduardo Maçan\] Compartilhar Dashboard: Compartilhar com a equipe o painel automatizado de acompanhamento da estrutura e métricas de alocação de produtos.
  - \[O grupo\] Finalizar Mapeamento Riscos: Revisar e preencher o questionário de riscos da área focando nos processos críticos e incidentes dos últimos 24 meses.
  - \[Rafael Poltronieri Xavier Borges\] Desenvolver Seguro: Planejar soluções de seguro para motoristas de aplicativo que adquirirem veículos novos pelo financiamento do BNDES.
  - \[Leandro Varella Tocachelis\] Planejar Produto Carro Novo: Desenvolver o plano de produto para atender à nova demanda de financiamento de veículos para motoristas de aplicativos.
  - \[Andre Da Silva Cardoso\] Assumir Tarefas PM: Gerenciar a criação de iniciativas, o levantamento de histórias de usuário e o suporte técnico aos times de produto.
  - \[Eduardo Maçan\] Validar Controles Segurança: Validar as informações sobre autenticação multifator, acessos e vulnerabilidades com Zanon em reunião individual para preencher o questionário de auditoria.
  - \[Eduardo Maçan\] Compartilhar apresentação: Localizar e enviar a apresentação sobre o processo de pós-ordinação para a equipe.
  - \[Eduardo Maçan, Michele, Thago\] Planejar IA Seguros: Elaborar plano sobre o futuro da inteligência artificial em seguros para alinhar com Ricardo e apresentar na reunião com Sérgio.
  - \[Ronaldo Dias, Renan Santos\] Monitorar prazos arquitetura: Acompanhar o cronograma da nova arquitetura e alertar sobre eventuais atrasos.
  - \[Eduardo Maçan\] Revisar permissões produção: Investigar com Zanon as restrições de acesso em produção e fornecer retorno sobre a autonomia do time.
  - \[Leandro Varella Tocachelis\] Planejar migração Home: Conversar com Eron sobre a alocação de tempo para a migração tecnológica do Home Fim.

  
  

### Detalhes

  - **Mudanças na Equipe e Performance**: Eduardo Maçan, Andre Da Silva Cardoso e os demais participantes discutiram o desligamento do colaborador Túlio e a saída de Sony da empresa. Foi observado que, apesar de Túlio ter sido um Product Manager (PM), o time tem mantido uma boa performance com membros mais júnior, como Gui, que está gerenciando dois times com sucesso, e Lucas, que está atuando bem em diversos contextos. Sobre a reestruturação, a Gabi centralizará provisoriamente as demandas de Customer Journey Tools (CJ2) e a designer Carol assumirá as comunicações, sendo um movimento que o grupo considera temporário.
  - **Redistribuição de Tarefas de Produto**: Andre Da Silva Cardoso assumiu a responsabilidade pelas tarefas técnicas de PM, incluindo a criação de iniciativas, levantamento de histórias e tarefas. A visão estratégica de produto será conduzida pela Gabi, que fará a ponte com os stakeholders, enquanto a Tati continuará dando suporte conforme necessário, mantendo o bom alinhamento que o time já possui.
  - **Saída de Sony**: A equipe confirmou que a semana em curso é a última de Sony na organização, classificando o processo de saída como rápido.
  - **Consolidação de Estrutura com IA**: Eduardo Maçan compartilhou que está consolidando as diversas fontes de dados sobre a estrutura do time, métricas e densidade de produto por engenharia utilizando uma ferramenta de IA para evitar a dependência de planilhas desatualizadas ou divergentes. O processo envolve o uso do Google Drive for Desktop para editar arquivos localmente, mantendo a consistência dos dados, com o objetivo de reduzir o uso de ferramentas de comunicação em tempo real para focar na automatização.
  - **Mapeamento de Riscos de TI**: O grupo debateu o preenchimento de um questionário de mapeamento de riscos operacionais que exige a listagem de sistemas críticos. Foi pontuado que, embora existam backups automáticos de snapshots para o RDS na Amazon Web Services (AWS), não há um processo de validação desses backups, ao contrário dos bancos SQL Server que já possuem testes de restore.
  - **Identificação de Processos Críticos**: Foram definidos como processos críticos para a área: comunicação com clientes, analytics e BI (Redshift, Metabase e Looker), formalização e assinatura digital (Click Sign), além de biometria e documentoscopia. A equipe confirmou que há redundância para a biometria com provedores como Serasa, Unico e Acerta, mitigando riscos de falhas de um único fornecedor.
  - **Histórico de Incidentes**: Para o relatório de riscos, foram discutidos incidentes passados relevantes dos últimos 24 meses, incluindo instabilidades com o Crivo (e problemas associados ao fornecedor Transunion), o Bassen e a MDO. O grupo relembrou um incidente específico em fevereiro onde houve impacto financeiro documentado devido à paralisação da esteira de análise de crédito e propostas travadas.
  - **Projeto de Financiamento BNDS**: Eduardo Maçan detalhou um novo projeto envolvendo uma linha de crédito do BNDS para motoristas de aplicativo comprarem carros novos, com um programa que opera até 15 de setembro. O fluxo envolve validação no portal GovBR/BNDS, aplicação das políticas internas da Creditas, emissão de CCB e desembolso direto pelo BNDS. Há incerteza sobre a responsabilidade pela cobrança pós-originação, que pode ficar a cargo do BNDS. Uma iniciativa similar para motocicletas está prevista para julho.
  - **Estratégia de Inteligência Artificial em Seguros**: O time discutiu a continuidade do projeto de IA em seguros, decidindo não delegar a iniciativa para a IA Factory neste momento para evitar atritos de demanda/fornecedor e manter o conhecimento concentrado no time. Existe uma possibilidade forte de incorporar um profissional da Compasso, cujo contrato termina em setembro e que detém conhecimento central sobre os agentes de IA, para garantir a continuidade e a evolução da arquitetura.
  - **Governança e Processos de Deploy em Produção**: Jonattas Pedroso manifestou descontentamento com o processo centralizado de execução em produção (Kafka e aplicações), que impede especialistas e principals de realizarem deploys autônomos. Foi argumentado que o modelo atual gera fricção e dependência excessiva, sendo preferível um modelo de autonomia com responsabilização, onde o time responde pelos erros sem a necessidade de um bloqueio geral.
  - **Investigação de Acessos**: Eduardo Maçan reconheceu que a centralização dos processos de deploy pode ter sido uma consequência de uma revisão de segurança e controle de acesso realizada recentemente devido a uma exposição desnecessária de API. O gestor se comprometeu a verificar com Zanon os detalhes dessa governança e reavaliar a possibilidade de flexibilizar as permissões para o time.
  - **Planejamento de Desenvolvimento Técnico (Side Project)**: Eduardo Maçan propõe que o desenvolvedor Eron reserve 20% do tempo de trabalho para um projeto paralelo ('side project'), com o objetivo de aprender e implementar novas tecnologias como Spring Boot e React. A intenção é avaliar a viabilidade de realizar uma transição gradual da arquitetura atual, que utiliza Laravel, para o novo stack tecnológico. Leandro Varella Tocachelis compromete-se a tratar dessa possibilidade técnica com Eron.
  - **Autonomia Operacional e Processos**: Eduardo Maçan defende uma revisão nos processos atuais para evitar a rigidez excessiva que exige permissão para qualquer iniciativa técnica. A equipe estabelece que a migração tecnológica deve ser conduzida de forma 'shadow', ou seja, sem a necessidade de uma aprovação formal por parte do negócio, visto que essa etapa seria difícil de viabilizar através dos canais de aprovação padrão. Eduardo Maçan expressa que, para inovações desse tipo, prefere pedir desculpas posteriormente do que pedir permissão antecipadamente.
  - **Experiências Profissionais Anteriores e Encerramento**: Eduardo Maçan compartilha relatos sobre a carga de trabalho e o estresse profissional vivenciados em experiências anteriores na Globo, especificamente relacionados à gestão de infraestrutura durante as votações do programa Big Brother Brasil. A reunião é encerrada após uma breve discussão informal sobre esses temas e a coordenação de futuras comunicações com Zanon e Aurélio.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=_MdwYG09dLutBDPISNJkDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis