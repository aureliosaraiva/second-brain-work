# **ð Observações**  

 set. 22, 2026

## **Aurelio / Eduardo**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Aurelio / Eduardo](https://calendar.google.com/calendar/event?eid=MmlrdmZkdXVjaHA0dnI3M2tmZm4wb3ZvN2tfMjAyNjA5MjJUMTIwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

Reunião abordou arquitetura de Home Equity e reutilização de serviços e planejamento.  
  
**Arquitetura Home Equity**  
Discussão sobre o início da arquitetura e reutilização do serviço de Autos.  
  
**Equipes e Legados**  
Definição do modelo das unidades de negócio e descontinuação de componentes legados.  
  
**Planejamento e Contratos**  
Mapeamento da jornada básica de Home Equity e gestão de templates de contratos.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Utilização da estrutura atual de contratos para Home** A equipe avaliou a possibilidade de manter temporariamente a estrutura contratual atual de Home na nova esteira devido ao alto esforço e às dependências de migração.

  

## **Alinhada**

  - **Estratégia de desenvolvimento da jornada Home** A equipe alinhou a adoção de uma jornada Home simplificada de ponta a ponta sem regras de negócio complexas iniciais como primeiro rascunho de entrega.

  
  

### **Próximas etapas**

  - \[Cláudio\] Criar slides: Elaborar slides fundamentados na transcrição do diálogo anterior e responder aos pontos questionados pelo cliente para a reunião de sexta-feira.
  - \[Eduardo Maçan\] Revisar material: Compartilhar o conteúdo dos slides com Aurelio Saraiva para edição e ajustes finais.
  - \[Eduardo Maçan\] Alinhar estratégia: Conversar com Ronaldo para definir os grandes passos e entender a viabilidade da migração para a nova arquitetura.
  - \[Eduardo Maçan\] Analisar transbordo: Explorar a viabilidade técnica de retomar o fluxo em uma etapa intermediária ao migrar da esteira antiga para a nova.
  - \[Henrique\] Analisar assinaturas: Estudar os requisitos e o fluxo de criação e uso de certificados digitais específicos para o contexto de Home Equity.
  - \[Eduardo Maçan\] Atualizar apresentação: Incorporar o resumo das discussões técnicas e decisões sobre arquitetura ao material que será apresentado na sexta-feira.

  
  

### **Detalhes**

  - **Apresentação e Preparação de Materiais para a Reunião de Sexta-feira**: Eduardo Maçan propõe utilizar a transcrição da conversa anterior para solicitar a Cláudio a criação de slides básicos que respondam aos pontos levantados na reunião de sexta-feira. Aurelio Saraiva concorda com a estratégia e sugere apresentar uma página de resumo para servir de guia na discussão das perguntas.
  - **Discussão sobre o Início da Arquitetura de Home Equity e Desafios de Transbordo**: O público-alvo de Home Equity será definido por Rebeca. Eduardo Maçan relata que Ronaldo avalia a viabilidade de transbordo e reaproveitamento entre a esteira antiga e a nova, mas Aurelio Saraiva manifesta ceticismo quanto à movimentação devido à complexidade da máquina de estado do Journey, Camunda e Pipefy, ressaltando que as etapas anteriores seriam perdidas e exigiriam a reexecução de políticas e validações de documentos.
  - **Reaproveitamento da Arquitetura de Autos em Home Equity**: Aurelio Saraiva explica que a arquitetura de Autos utilizou o serviço centralizado \`AutoCT LAS\` conectado à plataforma para evitar a criação de regras isoladas. Existe a possibilidade de reutilizar o mesmo serviço em Home Equity após a renomeação, mantendo a diretriz de evitar a criação de novos serviços específicos para o produto.
  - **Estrutura Futura das Unidades de Negócio e Equipes de Desenvolvimento**: Eduardo Maçan questiona o modelo das unidades de negócio após a entrega da nova arquitetura. Aurelio Saraiva aponta que cada unidade manterá uma equipe pequena dedicada a testes de fluxo de trabalho no orquestrador e interfaces específicas de suporte operacional, sem atuar diretamente em componentes centrais da plataforma e dispensando a dependência de fábricas de software externas que carecem de contexto profundo sobre os produtos.
  - **Descontinuação de Componentes Legados e Alocação de Vistorias e Laudos**: Componentes legados como minutadores, contratitas, simuladores e carteiras serão reescritos no portal de operações e orquestrador (\`journey\`). Aurelio Saraiva propõe dividir as responsabilidades futuras entre as equipes, atribuindo a vistoria de veículos ao time de Autos e o laudo imobiliário ao time de Home, mantendo estruturas enxutas de três a quatro pessoas por unidade e núcleo técnico.
  - **Planejamento e Cronograma da Jornada Básica de Home Equity**: Renato Felipe realizou o mapeamento da estrutura do formulário de lead (\`lead form\`) de Home e identificou o ponto de transbordo para a nova esteira. A meta estipulada é dispor de uma jornada básica de Home Equity de ponta a ponta (abrangendo simulação, ATP, documentoscopia, biometria, Pix e dados de contrato) em duas semanas, funcionando como um rascunho inicial sem regras de negócio complexas para permitir avanço progressivo.
  - **Gestão de Templates de Contratos e Requisitos de Assinatura Digital**: Eduardo Maçan aponta a complexidade do minutador na personalização de contratos conforme exigências específicas de cartórios. Aurelio Saraiva esclarece que o roteamento utilizará dados como localização (por exemplo, São Paulo) e perfil de propriedade aplicados no \`BSP contract\`. Adicionalmente, Henrique analisa os fluxos de assinatura com certificados digitais em Home (que exigem emissão assistida e nível elevado de segurança), avaliando-se a reutilização da estrutura atual de contratos em virtude do esforço de refatoração e amarrações com a SCD (\`oxial\`).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=M2QFxO4NMr8kLxR4s_KsDxIYOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis