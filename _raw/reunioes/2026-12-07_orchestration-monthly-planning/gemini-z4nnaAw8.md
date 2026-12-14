# **ð Observações**  

 dez. 7, 2026

## **\[Orchestration\] Monthly Planning**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leonardo Willers Alves Pinto](mailto:leonardo.willers@creditas.com)

Anexos [\[Orchestration\] Monthly Planning](https://calendar.google.com/calendar/event?eid=MGFpbzFodnJscmk0cWI0djk1cG4xYnIyczhfMjAyNjEyMDdUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[OLAAH\] Monthly Planning](https://docs.google.com/document/d/1gtYqr3tZ-ird5A60MO0XqdlBw7vIuShwAGs8yBkORzw/edit)

  
  

### **Resumo**

Revisão da arquitetura cobriu conversão de propostas com migração planejada para dezembro e janeiro.  
  
**Experiência de Proposta**  
Usuários permanecem estáticos na tela de escolha após interação com a inteligência artificial. A equipe avaliou fluxos para evitar sobreposições indesejadas no processo.  
  
**Migração e Conversão**  
A conversão atingiu 5,26 por cento para o perfil ouro, equiparando-se à arquitetura atual. O rollout seguirá em dezembro caso o indicador externo alcance patamares próximos de 2 por cento.  
  
**Ajustes Técnicos e Encerramento**  
Limite de envios diários de código por atualização de página exigiu persistência em formato JSON web token. Bugs críticos que impeçam a expansão receberão prioridade máxima.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Persistência do código OTP no armazenamento** A proposta de persistir o código de verificação OTP no armazenamento local para reutilização em atualizações de tela foi debatida, mas sua priorização imediata foi postergada.

  

## **Alinhada**

  - **Cronograma de rollout e desligamento do fallback** A equipe estabeleceu religar o fallback de forma inteligente no dia 10, expandir gradualmente os perfis para 100% da nova arquitetura até o final do ano e encerrar a esteira antiga em fevereiro.
  - **Reclassificação da meta de contratos assinados** O grupo definiu tornar secundária a meta de porcentagem de contratos assinados na nova arquitetura, priorizando a equalização da conversão.

  
  

### **Próximas etapas**

  - \[O grupo\] Definir UX de proposta: Mapear a experiência do usuário quando ele é interrompido na tela de proposta e não precisa mais escolher. Descrever o comportamento esperado para evitar confusão na interface.
  - \[Tatiana Nogueira\] Investigar conversão IK: Analisar o gargalo da conversão de IK externo caso o desempenho não iguale aos níveis esperados nesta semana. Investigar hipóteses com dados caso o problema persista.
  - \[Zé de analíticos\] Analisar impacto financeiro: Calcular a perda financeira estimada caso o perfil de IK externo continue performando abaixo da meta durante o rollout de dezembro.
  - \[Mateus Alcova\] Implementar persistência OTP: Salvar a verificação do código de autenticação no armazenamento local do cliente. Evitar que o recarregamento da tela esgote o limite de 5 envios diários de senha de uso único.
  - \[Tatiana Nogueira\] Validar componente OTP: Confirmar com outros times se o componente de autenticação utilizado em outras áreas já possui uma solução para o limite de envios. Avaliar a possibilidade de reutilizar essa implementação.

  
  

### **Detalhes**

**Experiência do Usuário na Tela de Proposta**: Ronaldo Dias apresentou um cenário em que o usuário permanece estático na tela de escolha de proposta após concluir a seleção por outro canal ou após a interação com a IA. Tatiana Nogueira e Ronaldo Dias discutiram que a experiência atual exigiria uma nova escolha que sobrescreveria o processo anterior ou avançaria caso já estivesse concluído, embora esse caso específico não estivesse mapeado.

-----

**Contexto e Planejamento da Migração para a Nova Arquitetura**: Tatiana Nogueira apresentou o contexto da migração de todo o fluxo de autoec para a nova arquitetura ao longo do ano, destacando que o foco mudou para equalizar a conversão antes do rollout em massa. Embora dezembro permita uma margem para testar e lidar com eventual perda de originação, janeiro exige total preservação da taxa de originação sem margem para quedas.

-----

**Análise de Conversão por Perfil e Desempenho do IQ Externo**: Tatiana Nogueira detalhou que a safra de D7 para o perfil ouro e não isentos atingiu conversão de 5,26%, equiparando-se à arquitetura atual de 5,7%, enquanto o IQ externo permaneceu em 0,42%, distante da meta de 2%, apesar de ajustes no prazo de expiração da proposta de 15 para 30 dias e entregas do CJ Tools para mitigar conflitos com o atendimento da IA. Gustavo Bertolino e Ronaldo Dias debateram os gargalos do IQ externo, com Ronaldo Dias apontando que a queda expressiva ocorre antes da assinatura do cliente, descartando vencimentos de boletos pós-assinatura como causa principal.

-----

**Estratégia de Fallback Inteligente e Cronograma de Rollout**: Tatiana Nogueira explicou que, caso o IQ externo alcance patamares próximos de 2%, o rollout seguirá em dezembro, avaliando eventuais impactos financeiros com o auxílio da equipe de analytics. Após desligar o fallback na semana anterior, a equipe planeja religá-lo em 10 de dezembro sob uma estratégia inteligente que exclui casos de desistência, fraude e crédito negado, elevando a elegibilidade de 10% inicialmente até atingir 100% no final de dezembro ou início de janeiro, com o desligamento definitivo da arquitetura antiga previsto para fevereiro.

-----

**Capacidade Técnica para Segmentação e Filtros de Motores**: Renato Filippelli questionou sobre a capacidade de segregar o tráfego por perfil, enquanto Tatiana Nogueira esclareceu que seria necessário implementar marcações específicas na PQ e múltiplos flags de controle. Gustavo Bertolino e Tatiana Nogueira debateram a viabilidade de filtrar perfis específicos como garantidores diretamente nos motores no início da originação, concordando que a infraestrutura atual já permite regras de política e filtragem de informações declaradas.

-----

**Ajustes no Envio de Código OTP e Limite de Tentativas**: Mateus Alcova relatou um problema em que usuários esgotam o limite de cinco envios diários de código OTP por e-mail e SMS ao atualizar a página com F5, gerando novos tokens a cada atualização. Mateus Alcova propôs persistir o ticket de verificação em formato JWT no storage do cliente para reutilizar o token existente dentro da janela de validade, solução que Tatiana Nogueira avaliou para inclusão nas demandas prioritárias de expansão.

-----

**Planejamento de Vistorias e Encerramento da Reunião**: Tatiana Nogueira informou que o sniper será direcionado aos alertas durante a semana, priorizando bugs críticos apenas se impedirem o processo de expansão, como o caso do OTP relatado por Mateus Alcova. A reunião foi encerrada com agradecimentos gerais aos participantes após a revisão dos pontos de atenção para o rollout.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=a4FFUhkglbTyMBfATcjWDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis