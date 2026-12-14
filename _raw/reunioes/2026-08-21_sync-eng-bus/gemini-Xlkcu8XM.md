# **ð Observações**  

 ago. 21, 2026

## **Sync Eng BUs**

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [Sync Eng BUs](https://calendar.google.com/calendar/event?eid=NDZxcmV1ZGMzNnAwMXA2cGoxOXBzaXBxbmpfMjAyNjA4MjFUMTkwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Notes - \[Proposta\] Sync Eng BUs](https://docs.google.com/document/d/1neCOqO4BCcaRv7r6u75pFhRyPkK0V6tKk8ekJys9DQQ/edit)

  
  

### **Resumo**

Reunião de gestão abordou estratégia de fornecedores, governança de APIs e alinhamento sobre treinamentos de conformidade obrigatórios.  
  
**Gestão de fornecedores e custos**  
A equipe planeja diversificar fornecedores de assinatura eletrônica via DocuSign e centralizar a governança de custos de OCR. Foi aprovada a realização de uma prova de conceito com modelos de linguagem para otimizar a extração de documentos.  
  
**Governança técnica de APIs**  
Decidiu-se implementar rate limiting e controle de acesso em APIs internas para mitigar riscos de Shadow IT. A implementação ocorrerá com cautela para evitar interrupções operacionais em produtos críticos.  
  
**Treinamentos e compliance**  
A equipe reforçou a necessidade de cumprir os treinamentos obrigatórios de compliance e segurança do trabalho. Discussões esclareceram que reprovações exigem a repetição dos testes para garantir a conformidade institucional.

  
  

### **Próximas etapas**

  - \[Núbia\] Analisar Custos Assinatura: Realizar planilha para simular custo por volumetria do fornecedor de assinatura e avaliar cenários de renovação.
  - \[The group\] Avaliar Docusign: Investigar e documentar as mudanças necessárias na jornada do cliente para implementar o Docusign como novo fornecedor de assinatura.
  - \[Henrique Luiz Sousa\] Compartilhar Contexto OCR: Compartilhar a thread de mensagens da Bruna sobre a análise do custo do serviço de OCR.
  - \[Henrique Luiz Sousa\] Prova de Conceito OCR: Criar uma prova de conceito para testar o uso de LLM na extração de dados de documentos OCR para avaliar viabilidade técnica e de custo.
  - \[Andre Da Silva Cardoso\] Comunicar Projeto Motofim: Enviar os detalhes sobre a data prevista para a conclusão do projeto Motofim para inclusão no material de divulgação.
  - \[Andre Da Silva Cardoso\] Agendar Reunião APIs: Organizar uma reunião na segunda-feira para analisar as APIs atuais e definir limitações de segurança em conjunto com a equipe de segurança da informação.
  - \[Andre Da Silva Cardoso\] Implementar Rate Limit: Adicionar limites de taxa de acesso nas APIs internas para garantir a governança e segurança dos serviços.
  - \[O grupo\] Concluir Treinamentos: Finalizar os módulos pendentes sobre política de presentes e segurança do trabalho.

  
  

### **Detalhes**

  - **Introdução e Contexto**: O encontro iniciou com uma conversa informal entre os participantes sobre nomes e origens familiares, servindo como uma quebra de gelo antes dos temas de trabalho.
  - **Reunião com a Clicks e Renovação de Contrato**: Eduardo Maçan informou sobre uma reunião agendada para às 16:30 com a Clicks para discutir a renovação e volumetria do serviço. O time expressou frustração com o modelo de precificação da fornecedora, considerado confuso, e Eduardo Maçan mencionou que Núbia ficou responsável por criar uma planilha para simular os custos de diferentes volumes.
  - **Diversificação de Fornecedores de Assinatura**: Eduardo Maçan defendeu a introdução de um segundo fornecedor de assinatura eletrônica para evitar a dependência exclusiva de uma única empresa. Após consultar a área de risco e não encontrar impedimentos, a equipe planeja avaliar a DocuSign como uma alternativa, visando mitigar os riscos de centralização.
  - **Experiência do Usuário em Assinaturas**: Houve uma discussão sobre a jornada de assinatura ideal, com foco na implementação técnica. A equipe prefere manter o processo de assinatura dentro da própria interface da Creditas, evitando redirecionamentos, e planeja realizar um "discovery" entre o final do Q3 e o início do Q4 para entender melhor as opções de integração, possivelmente utilizando iframes como solução temporária.
  - **Migração de Seguros e AWS**: Eduardo Maçan forneceu uma atualização sobre a migração do projeto de seguros, mencionando conversas com a AWS para negociação de descontos. O objetivo atual é simplificar o escopo do projeto para reduzir a sobrecarga da equipe e o gerenciamento de terceiros.
  - **Logística de Offsite**: Os participantes discutiram brevemente a logística para o evento de offsite marcado para setembro, além de planos para a participação de uma equipe da Creditas em uma corrida de revezamento.
  - **Governança na Avaliação de Serviços de OCR**: Henrique Luiz Sousa questionou se o time de fraude deveria ser o único responsável por determinar a viabilidade financeira de serviços, como o OCR da Serasa. O ponto levantado foi que as unidades de negócio (BUs) deveriam participar dessas decisões de custo-benefício. Eduardo Maçan concordou com a necessidade de centralizar a governança dessas contratações.
  - **Proposta de Solução Técnica para OCR**: Ronaldo Dias e Eduardo Maçan discutiram a possibilidade de utilizar modelos de linguagem (LLMs) para realizar extração de OCR e tipificação de documentos a um custo menor. Henrique Luiz Sousa comprometeu-se a encaixar uma prova de conceito (PoC) no roadmap da equipe para testar essa alternativa, visto que as soluções internas atuais são manuais ou não escaláveis.
  - **Burocracia de Provisionamento de Ambientes**: Ronaldo Dias e Eduardo Maçan comentaram sobre as dificuldades e a burocracia excessiva para provisionar ambientes dentro da estrutura de IA da Creditas. Sugeriu-se a utilização de ferramentas como N8N ou Make para facilitar testes e provas de conceito sem a necessidade de processos complexos.
  - **Contextualização de Serviços de Documentoscopia**: Andre Da Silva Cardoso e Henrique Luiz Sousa esclareceram que os serviços de análise de documentos (como o da Serasa) anteriormente integrados à plataforma eram pagos e não constituíam uma solução interna gratuita, o que ajuda a situar as discussões de custo atuais.
  - **Comunicação de Projetos (BPM)**: Eduardo Maçan solicitou atualizações sobre projetos de Auto Equity para o BPM da próxima segunda-feira. Andre Da Silva Cardoso destacou o progresso do projeto MotoFim, com a expectativa de prontidão para a primeira venda em 25 de agosto.
  - **Gestão de Acesso a APIs Internas**: Andre Da Silva Cardoso expressou preocupação com pedidos de outras áreas para acessar APIs internas da equipe. Ronaldo Dias relembrou problemas históricos de indisponibilidade causados por acessos não controlados de automações da equipe de BP (Business Partners), reforçando a necessidade de governança, rate limiting e autenticação.
  - **Governança de Soluções "Shadow IT"**: Ronaldo Dias demonstrou o uso de ferramentas de automação (como Make) por outras áreas, que executam processos críticos sem governança formal. O grupo discutiu como essas soluções, inicialmente temporárias, tornaram-se críticas e agora geram riscos operacionais por falta de escalabilidade e segurança.
  - **Necessidade de Controle em APIs**: A equipe reforçou que, embora a implementação de rate limiting no Kong seja necessária e viável, a adição de autenticação (secrets) em processos existentes poderia causar paradas operacionais graves. O consenso é que o dever de casa técnico precisa ser feito, mas com cautela para não interromper processos em produção.
  - **Importância das Integrações para a Operação**: Ronaldo Dias ressaltou que as automações, embora pareçam simples ou "shadow IT", são vitais para o funcionamento de produtos como Auto Equity e Home, e que qualquer mudança deve ser comunicada e planejada para evitar efeitos dominó negativos.
  - **Próximos Passos para APIs**: A equipe discutiu a viabilidade técnica de implementar rate limiting por usuário ou por tipo de token no Kong e concordou que é necessária uma comunicação formal para todas as áreas sobre a limitação de acesso que será aplicada às APIs.
  - **Processo de Vouchers e Benefícios**: O time abordou as complexidades burocráticas para solicitar vouchers de benefícios, que exigem antecedência de 20 dias, e os desafios de reembolso para despesas pagas pessoalmente, alertando sobre o impacto no fluxo de caixa.
  - **Políticas de Presentes e Compliance**: O encontro terminou com uma discussão sobre as políticas de presentes, conflitos de interesse e a necessidade de completar os treinamentos obrigatórios de segurança do trabalho e compliance, esclarecendo que pequenos presentes podem ser aceitos, mas valores elevados exigem consulta ao comitê.
  - **Políticas de Testes de Treinamento**: Ronaldo Dias comentou sobre o desempenho nas avaliações, mencionando que não é possível verificar facilmente quem realizou os testes, independentemente das notas atingidas (sete ou dez). Renan Santos indagou sobre a obrigatoriedade de refazer as provas em caso de reprovação, e Henrique Luiz Sousa confirmou que, de fato, é necessário realizar o teste novamente para obter a aprovação.
  - **Problemas Técnicos e Timeout em Testes**: Henrique Luiz Sousa compartilhou que enfrentou um problema de "time out" durante o teste de segurança no trabalho, o que resultou inicialmente em uma reprovação, mas a situação foi resolvida após refazer a avaliação. Renan Santos relatou ter passado por uma situação similar, explicando que o sistema encerrou o acesso porque foi aberta uma segunda aba no navegador para consulta durante a prova, prática que foi abandonada após a ocorrência para garantir o funcionamento correto.
  - **Importância dos Conteúdos de Treinamento**: Ronaldo Dias discutiu que, embora as perguntas sejam semelhantes para quem já está na Creditas há mais tempo, os conteúdos apresentam informações relevantes para quem realiza o treinamento pela primeira vez. Ronaldo Dias destacou o módulo sobre lavagem de dinheiro e o COAF como exemplos de temas essenciais, enfatizando a necessidade de compreender o funcionamento desse órgão e a obrigatoriedade de declarar operações financeiras suspeitas, exemplificando com o cenário de transações imobiliárias realizadas com dinheiro em espécie.
  - **Encerramento da Reunião**: Ronaldo Dias sugeriu o fim da reunião, observando que o expediente de sexta-feira já estava concluído.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=p8AiMXmXj7LgUAGgXP34DxIOOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis