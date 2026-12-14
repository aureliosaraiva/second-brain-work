# **ð Observações**  

 dez. 3, 2026

## **Quinzenal Estruturação e Reestruturação \<\> Business Platform**

convidado [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Vinny Albuquerque](mailto:marcos.albuquerque@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [Quinzenal Estruturação e Reestruturação \<\> Business Platform](https://calendar.google.com/calendar/event?eid=OW83a2EzODEycmYxc2oxZGZxaXNvajA2cGlfMjAyNjEyMDNUMTczMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

Revisão de restrições de veículos e avanço do TOPUP, com desligamento temporário da integração B2B  
  
**Restrições de Transferência de Veículos**  
Clientes com CCB mãe enfrentam impedimentos operacionais para transferir veículos devido a exigências contratuais complexas. Decidiu-se manter o crédito sem permitir alterações manuais complexas.  
  
**Desenvolvimento TOPUP e B2B**  
Iniciativas TOPUP priorizam aditivos para quitação de múltiplos contratos simultâneos. Falhas na API B2B exigiram o desligamento temporário da integração para evitar o consumo de quota com leads inválidos.

  
  

### **Decisões**

## **Alinhada**

  - **Restrição de alteração para CCB mãe** Ficou estabelecido que clientes com CCB mãe não poderão realizar transferência de veículo por falta de fluxo para baixa e criação de novo contrato.
  - **Desenvolvimento de fluxo para endereço incompleto** Ficou acordado que a equipe priorizará alterações na API e em low products para forçar a exigência de comprovante de endereço.
  - **Desativação temporária da integração B2B** Foi decidido desligar temporariamente a integração B2B/motor durante a semana devido aos erros gerados pela ausência de dados de endereço.

  
  

### **Próximas etapas**

  - \[Ronaldo Dias\] Corrigir API B2B: Entrar em contato com o responsável pela B2B na squad de aquisição para solicitar a correção da API de endereço.
  - \[Mateus\] Implementar Pendência Vistoria: Implementar a funcionalidade de pendenciar vistoria para endereços sem número no fluxo de First Loan.
  - \[Renan Santos\] Alinhar Análise Automática: Alinhar com Guilherme e Henrique a análise automática de endereço para garantir a completude dos dados durante a aprovação.
  - \[Tatiana Nogueira\] Desligar B2B: Solicitar ao Henrique de Motores o desligamento temporário da B2B enquanto a correção da API não é implementada.

  
  

### **Detalhes**

**Restrições de Transferência de Veículos com CCB Mãe**: Tatiana Nogueira levantou um problema operacional em que clientes com CCB mãe que desejam transferir veículos enfrentam impedimentos, pois o fluxo atual exige a baixa da CCB mãe e a criação de um novo contrato. Tatiana Nogueira considerou o procedimento arriscado e propôs alinhar com a equipe comercial o descarte de clientes que solicitarem alterações de endereço incompatíveis com o sistema. Ronaldo Dias sugeriu comunicar de forma direta ao cliente que o procedimento seguirá o padrão estabelecido, sem dar margem para modificações complexas que exijam reestruturação contratual. Ficou acordado que Tatiana Nogueira validará com as áreas de formalização e comercial o direcionamento para manter o crédito sem permitir alterações manuais complexas.

-----

**Atualizações de Desenvolvimento da Iniciativa TOPUP**: Tatiana Nogueira apresentou um panorama das frentes em desenvolvimento para TOPUP, destacando que a validação de UF de licenciamento reutiliza o fluxo de restrições existente para First Loan. A priorização seguinte focará na criação de aditivos para permitir a quitação de múltiplos contratos simultâneos por parte do cliente, superando a limitação atual que restringe o processo a uma relação de um para um. Na sequência, a equipe planeja priorizar integrações envolvendo B2B e garantidores.

-----

**Queda no Volume de Captação de Leads e Bloqueios Operacionais**: Ronaldo Dias apontou uma redução expressiva na captação diária de leads de proprietários de veículos, caindo de cerca de 150 para menos de 100 entradas recentes. Renan Santos ponderou que a queda pode estar relacionada a incidentes de bloqueio de navegadores devido a restrições em versões atualizadas de agentes de usuário como o Chrome, embora a reversão já estivesse em andamento. A equipe discutiu a consulta a painéis de monitoramento, citando ferramentas como Amplitude e Mixpanel, além de mencionar a ausência temporária de responsáveis pela aquisição de leads como Chiba.

-----

**Ajustes na API B2B e Tratamento de Endereços Ausentes**: Ronaldo Dias e Renan Santos discutiram falhas na API B2B, na qual números de endereço informados por parceiros não são repassados corretamente para a aquisição. Renan Santos detalhou que o problema ocorre tanto no recebimento quanto no repasse interno, exigindo correções em sistemas parceiros e na arquitetura de aquisição. Mateus assumiu a responsabilidade de puxar um épico técnico para pendenciar o fluxo quando o número do endereço estiver ausente, com previsão de testes e entrega para o início da próxima semana. Renan Santos ressaltou que alterações adicionais precisarão contemplar ressalvas de análise automática e zonas cinzentas apontadas em conjunto com Gui e Henrique.

-----

**Desligamento Temporário da Integração B2B**: Tatiana Nogueira observou que TOPUP não possui etapas nativas de comprovação de endereço no fluxo de trabalho atual, o que impede que a solução de contorno resolva todos os casos automaticamente. Diante da falha contínua nos dados de B2B e da ausência de correção imediata até a próxima semana, Tatiana Nogueira tomou a decisão de solicitar a Henrique o desligamento temporário da integração B2B em motores e PQ para evitar o consumo de quota com leads inválidos.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Mg_nYXLX0JjyLJTiW7-vDxIROAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis