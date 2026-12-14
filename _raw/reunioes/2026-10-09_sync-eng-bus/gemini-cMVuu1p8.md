# **ð Observações**  

 out. 9, 2026

## **Sync Eng BUs**

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Leandro Varella Tocachelis~~](mailto:leandro.tocachelis@creditas.com)

Anexos [Sync Eng BUs](https://calendar.google.com/calendar/event?eid=NDZxcmV1ZGMzNnAwMXA2cGoxOXBzaXBxbmpfMjAyNjEwMDlUMTkwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Notes - \[Proposta\] Sync Eng BUs](https://docs.google.com/document/d/1neCOqO4BCcaRv7r6u75pFhRyPkK0V6tKk8ekJys9DQQ/edit)

  
  

### **Resumo**

Revisão de apresentação e reorganização de equipes com discussões sobre qualidade de código e alocação de arquitetura  
  
**Apresentação e Reorganização**  
Estruturação de slides para reunião e movimentações de engenharia definidas para priorizar frentes.  
  
**Qualidade e Arquitetura**  
Discussão sobre riscos do código gerado por inteligência artificial e formalização da arquitetura de seguros.  
  
**Contratos e Recursos**  
Implementação de assinatura em tela e aprovação de licenças de software e recursos operacionais.

  
  

### **Decisões**

## **Alinhada**

  - **Reestruturação dos times e priorização estratégica** Ficou acordada a movimentação de Marson e Léo Willers para focar nas novas esteiras prioritárias de Auto Equity e sub.
  - **Transferência total da arquitetura de seguros** Ficou estabelecido que a arquitetura de seguros ficará 100% sob a responsabilidade de Toca.
  - **Estratégia de rollout para nova esteira** Ficou alinhado realizar o rollout primeiro na nova esteira de auto e, após validação, habilitar para consignado com divisão 50/50 antes da ativação total.

  
  

### **Próximas etapas**

  - \[Andre Da Silva Cardoso\] Conversar com Igor: Explicar para o Igor a reestruturação do time de Cateló e a redução da equipe.
  - \[Ronaldo Dias\] Definir foco Léo: Estabelecer com o colaborador Leonardo Willers que o foco principal de sua função será 100% em desenvolvimento.
  - \[Andre Da Silva Cardoso\] Analisar tempo reviews: Analisar futuramente a média de tempo de review de Pull Requests dos times para avaliar a qualidade dos processos.
  - \[Andre Da Silva Cardoso, Toca\] Falar com Vand: Agendar e realizar a conversa pendente na terça-feira.
  - \[Eduardo Maçan\] Formalizar transição: Registrar oficialmente a responsabilidade da arquitetura de seguros com o colaborador Toca.
  - \[Henrique Luiz Sousa\] Atualizar material: Incluir no documento as informações sobre a nova experiência sem uso de token e as opções de flexibilidade validadas.
  - \[Henrique Luiz Sousa\] Solicitar aumento de tokens: Abrir chamado com Gabriel para solicitar a mudança de plano na Antropic e expandir a capacidade.
  - \[Eduardo Maçan\] Requisitar tokens pessoais: Registrar pedido individual de aumento de limite de tokens para uso nas automações pessoais.
  - \[Rafael Poltronieri Xavier Borges\] Aprovar tokens: Autorizar a solicitação de expansão de limites de tokens submetida pelo Eduardo Maçan.

  
  

### **Detalhes**

  - **Preparação para a Apresentação da Revisão de Core Components e Auto**: O problema central consistiu em alinhar a construção do material para a apresentação solicitada por Mazuk para a terça-feira às 8:30 da manhã. Ronaldo Dias, Tati, Renan Santos e Thiago Corga estruturaram três slides focados em métricas de conversão, projeções de crescimento de tráfego e expansão de público, abrangendo não donos e garantidores, espelhando o modelo da última revisão de seguros. Ronaldo Dias expressou preocupação com o prazo apertado devido ao feriado, enquanto Eduardo Maçan enfatizou a importância de manter o cronograma para realizar um checkpoint na terça-feira no primeiro horário. O consenso estabelecido foi o de manter a programação para fechar o material e garantir que o grupo esteja apto para eventuais dúvidas.
  - **Reorganização das Equipes de Home e Auto**: O problema abordado foi a necessidade de reestruturar os times de engenharia para priorizar as frentes de auto equity e novas esteiras. Andre Da Silva Cardoso detalhou as movimentações planejadas, indicando que Marson e Léo Willers serão alocados para o time de home, visando melhorar a orquestração e superar desafios de clima organizacional no ambiente. Eduardo Maçan e Ronaldo Dias ressaltaram que o processo de desenvolvimento deve seguir fluxos rigorosos de trabalho e que essas mudanças devem ser comunicadas a Vand e Carlos. O consenso foi de prosseguir com as movimentações após conversas alinhadas na semana seguinte.
  - **Qualidade de Código, Revisões de Pull Requests e Uso de IA**: O problema discutido envolveu os riscos e as consequências de longo prazo associadas à geração de código por inteligência artificial e pull requests excessivamente extensos e sem contexto. Eduardo Maçan e Renan Santos relataram casos de pull requests contendo mais de sessenta arquivos, nomes de classes em português e ausência de contexto claro, questionando se as revisões humanas estão sendo feitas de forma aprofundada ou se a equipe atua apenas como aprovadora. Andre Da Silva Cardoso e Ronaldo Dias pontuaram a falta de dados históricos sobre a longevidade desse código gerado e a importância de monitorar métricas como o tempo médio de revisão. O consenso foi de que, embora a produtividade aumente, é necessário incentivar a equipe a manter uma postura crítica sobre o código produzido.
  - **Alocação de Arquitetura de Seguros**: O problema tratado foi o reequilíbrio de carga e responsabilidades entre as lideranças técnicas. Eduardo Maçan propôs formalizar a atribuição da arquitetura de seguros integralmente a Toca, retirando essa frente do escopo de outras pessoas participantes para balancear o volume de trabalho. O consenso foi o fechamento da proposta, oficializando Toca como responsável por 100% da arquitetura de seguros.
  - **Experiência de Contratos e Implementação de Assinatura em Tela**: O problema abordado foi a melhoria da experiência nos fluxos de contratos de auto e consignado. Henrique Luiz Sousa e Eduardo Maçan discutiram a implementação da assinatura em tela, removendo a dependência exclusiva de tokens, com validação inicial na nova esteira de auto na terça-feira e posterior rollout de cinquenta por cento no consignado para monitorar a taxa de conversão. O consenso foi que Henrique alinhará com Érica para garantir que essa evolução de produto conste nos materiais executivos.
  - **Solicitações de Limite de Tokens de IA e Licenças de Software**: O problema consistiu na gestão de recursos operacionais, especificamente o esgotamento de janelas de tokens de inteligência artificial e a necessidade de licenças de software. Henrique Luiz Sousa relatou que Gabriel atingiu o limite de tokens da Anthropic, situação compartilhada por Eduardo Maçan em suas automações, enquanto Renan Santos informou sobre a solicitação de vinte licenças do Zoho para a unidade de negócios de auto. O consenso foi de que Eduardo Maçan aprovará as licenças do Zoho e os chamados para expansão de tokens serão encaminhados.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=_yiR9C0t3H4K1Et-97nfDxIPOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis