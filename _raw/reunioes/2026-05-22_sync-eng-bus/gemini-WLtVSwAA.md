# ð Observações  

 mai. 22, 2026

## Sync Eng BUs

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Andre Da Silva Cardoso~~](mailto:andre.cardoso@creditas.com) [~~Renan Santos~~](mailto:renan.santos2@creditas.com)

Anexos [Sync Eng BUs](https://calendar.google.com/calendar/event?eid=NDZxcmV1ZGMzNnAwMXA2cGoxOXBzaXBxbmpfMjAyNjA1MjJUMTkwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Notes - \[Proposta\] Sync Eng BUs](https://docs.google.com/document/d/1neCOqO4BCcaRv7r6u75pFhRyPkK0V6tKk8ekJys9DQQ/edit)

  
  

### Resumo

Reunião abordou integração de equipe e migração de infraestrutura com foco na eficiência operacional via IA.  
  
**Integração e Infraestrutura**  
A equipe focou na transição de novos membros e na redução de custos de 80000 dólares. A migração para Redshift visa otimizar operações e mitigar problemas de banco de dados.  
  
**Estrutura e Migração**  
Foi decidida a separação das tribos de Core Components e Seguros para garantir eficiência. O foco do trimestre será a migração total de seguros e autos.  
  
**IA e Desenvolvimento**  
O uso de IA para código foi padronizado para aumentar a produtividade. Métricas de produtividade baseadas em linhas de código foram desconsideradas por serem ineficazes.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Eduardo Maçan\] Viabilidade Migracao: Realizar o estudo de viabilidade para a migracao dos bancos de dados transacional e analitico para o Redshift. Documentar os resultados para suportar a decisao de investimento.
  - \[Ronaldo Dias\] Revisar Observabilidade: Avaliar os alertas e a observabilidade configurados para o time de risco. Criar novos alertas caso as configuracoes atuais sejam insuficientes ou estejam em canais desatualizados.
  - \[Leandro Varella Tocachelis, Rafael Poltronieri Xavier Borges, Ronaldo Dias\] Sumario Entregas: Elaborar um resumo das entregas realizadas recentemente e das prioridades pendentes. Compartilhar essas informacoes para alinhar o planejamento futuro com os marcos estabelecidos.
  - \[Ronaldo Dias\] Compartilhar Gravação: Enviar o arquivo da apresentação sobre Cloud para todos os membros da equipe.
  - \[Eduardo Maçan\] Reunir com Seguros: Agendar conversa com o time de seguros para tratar de temas da pesquisa de clima e eficiência operacional.
  - \[Ronaldo Dias\] Definir Reuniões: Estabelecer a frequência de reuniões semanais ou quinzenais para alinhamento sobre boas práticas de IA.
  - \[Eduardo Maçan\] Criar Plugin: Desenvolver uma ferramenta para que a equipe de ouvidoria possa baixar e pesquisar arquivos de voz.
  - \[Henrique Luiz Sousa\] Validar Métricas: Confirmar com o colaborador os motivos da divergência nos dados de uso da ferramenta.
  - \[Ronaldo Dias\] Solicitar Acesso API: Requisitar ao responsável técnico a liberação da API de analytics para construção de um painel de indicadores.
  - \[O grupo\] Discutir Widget: Incluir nas discussões da equipe a implementação de um novo componente básico de interface.

  
  

### Detalhes

  - **Apresentações e Integração da Equipe**: Eduardo Maçan conduz a reunião semanal de cinco, enfatizando a importância da integração de Leandro Varella Tocachelis na equipe, garantindo que as recorrências de agenda estejam alinhadas para facilitar sua transição.
  - **Custos de Infraestrutura e Migração de Banco de Dados**: A equipe discute o alto custo mensal da infraestrutura atual, estimada em US$ 80.000, decorrente de instâncias de SQL Server rodando em máquinas virtuais Windows para suportar o legado. Eduardo Maçan menciona que a consultoria Keiros está liderando a migração do banco transacional e analítico para o Redshift, visando eficiência operacional. Leandro Varella Tocachelis confirma as dificuldades operacionais, como alertas de espaço e problemas de backup, apoiando a migração para instâncias gerenciadas (RDS) ou para a nova arquitetura para mitigar a carga de trabalho do time.
  - **Estrutura Organizacional**: Houve uma discussão sobre a divisão dos times de Seguros entre as tribos de Core Components e Seguros, uma decisão administrativa para isolar a evolução da arquitetura e garantir eficiência operacional, mantendo a consistência organizacional conforme solicitado por Sérgio.
  - **Incidente na API Crio**: Ronaldo Dias relata um erro 500 no Crio causado pela ausência de dados de renda mensal (monthly income) em leads recebidos no dia 20, impactando o fluxo para a Customer Experience. Eduardo Maçan solicita uma revisão na observabilidade e nos alertas, que possivelmente estão configurados em canais de risco (Risk) e não sendo monitorados pelos times de vendas atuais.
  - **Status do Time**: Renan está ausente devido a uma cirurgia no joelho, com retorno previsto para a terça-feira seguinte.
  - **Escalabilidade e Lições de Infraestrutura**: Eduardo Maçan e Ronaldo Dias refletem sobre experiências passadas em escalabilidade (Globo.com e parcerias com Nubank), destacando os desafios de lidar com picos de tráfego e a importância do escalonamento automático para evitar quedas.
  - **Escolhas de Stack Tecnológica**: Eduardo Maçan compara o uso de Go e Java, ressaltando a superioridade do Go em termos de performance, binários compilados e rápido tempo de inicialização (ramp-up), enquanto Java é mantido em certas áreas devido a bibliotecas financeiras consolidadas.
  - **Mudança para CNPJ Alfanumérico**: O grupo debate a necessidade de adaptar os sistemas para o formato alfanumérico do CNPJ, ressaltando o risco de erros de banco de dados se colunas não forem ajustadas corretamente e discutindo as melhores práticas para evitar operações de \`ALTER TABLE\` bloqueantes em tabelas grandes.
  - **Metas de Migração e Eficiência**: Eduardo Maçan estabelece como objetivo para o Q4 migrar 100% dos seguros, 90% dos autos e iniciar a migração de "Home equity". O foco será o consumo do backlog de migração e a otimização da capacidade entre os times.
  - **Estratégia para Home Equity**: O plano é desviar 1% do tráfego para a nova esteira de Home equity no Q4. Ronaldo Dias enfatiza a necessidade de criar um "scaffolding" ou "skills" que permitam a criação simplificada de tarefas e widgets, reduzindo o esforço de implementação para suportar a decisão assistida.
  - **Comunicação e Voz**: Rafael Poltronieri Xavier Borges discute a transição da Meta para uso de aliases em vez de números de telefone e o custo do armazenamento de voz na Twilio. A equipe cogita copiar um plugin de busca de conversas já existente e investigar o uso de IA para transcrição e busca de áudios para a ouvidoria.
  - **Uso de IA no Desenvolvimento**: Ronaldo Dias apresenta padrões de uso do Cloud Code, incentivando a disseminação de conhecimento entre os membros da equipe para nivelar a proficiência através de apresentações e troca de experiências.
  - **Eficiência Operacional**: Eduardo Maçan reforça o foco em eficiência operacional, mencionando que a equipe está preparando material para repactuar a percepção sobre esse trabalho, utilizando IA não apenas para resposta a tickets, mas para resolução automática.
  - **Estratégia de Programação com IA**: Eduardo Maçan orienta que os desenvolvedores devem utilizar a IA para escrever código, instruindo que quebrem problemas em tarefas pequenas e solicitem que a IA execute cada etapa, avaliando o progresso continuamente antes de avançar para a próxima.
  - **Governança de Código e Code Review**: A equipe discute o desafio de equilibrar a velocidade de entrega com a qualidade e coerência do código gerado por IA. Henrique Luiz Sousa aponta o volume elevado de Pull Requests (PRs), sugerindo que para tarefas menos críticas, revisões rigorosas podem ser suavizadas, enquanto tarefas críticas devem manter o foco e, quando possível, serem revisadas por uma segunda pessoa.
  - **Métricas de Uso de IA**: Ronaldo Dias compartilhou um documento de extração de uso do Cloud Code, notando que Aurélio se destaca como o maior usuário, mas reconhecendo que a coleta de dados de uso precisa ser aprimorada para garantir precisão na identificação de todos os desenvolvedores na planilha.
  - **Relatório de Uso do Cloud**: Ronaldo Dias esclareceu que os dados de uso do Cloud, referentes ao período de 1º a 19 de maio, são extraídos diretamente da plataforma com base nas linhas geradas. Houve uma discussão entre os participantes sobre possíveis divergências nos dados, com Henrique Luiz Sousa levantando a dúvida se o método de uso — via terminal, interface de nuvem ou \*Cloud Code\* — impacta o registro dessas informações.
  - **Clarificação de Métricas e Escopo da Ferramenta**: Rafael Poltronieri Xavier Borges questionou a distinção entre a quantidade total de linhas geradas e as linhas efetivamente utilizadas, um ponto sobre o qual Ronaldo Dias consultou Evandro, embora sem obter total confiança na precisão dos números. Foi reforçado que o relatório atual contabiliza apenas o uso do Cloud, e não do Copilot, o que gerou confusão entre as equipes que ainda utilizam ambas as ferramentas.
  - **Perspectiva sobre KPIs e Produtividade**: Ronaldo Dias enfatizou que medir a produtividade de desenvolvedores por linhas de código é uma prática ineficaz, considerando isso um "bad pattern". Rafael Poltronieri Xavier Borges comentou que o discurso atual é focado em incentivar o uso da licença, com a observação de que licenças não utilizadas podem ser revogadas para redistribuição, conforme mencionado por Nati. Ronaldo Dias também alertou contra o uso exclusivo de volume de consumo de tokens como métrica de sucesso, ressaltando que o uso integral do pacote não garante, necessariamente, uma utilização qualificada.
  - **Exploração de API e Estratégia de Dashboards**: Ronaldo Dias identificou a existência de uma API analítica do Cloud e está tentando obter acesso com Evandro para desenvolver um \*dashboard\* próprio. Essa iniciativa visa permitir uma análise mais detalhada e a definição de indicadores de desempenho (KPIs) mais adequados, visto que as limitações da interface atual impedem uma extração de dados completa.
  - **Investigação sobre Falhas no Rastreamento de Uso**: Henrique Luiz Sousa informou que Luís utiliza a versão \*desktop\* do aplicativo, mas os dados não estão sendo rastreados corretamente. Ronaldo Dias observou que o caso difere de Filipelli, cujo uso via \*desktop\* foi registrado com sucesso, indicando uma inconsistência técnica. Ronaldo Dias comprometeu-se a investigar a razão pela qual o rastreamento falha para certos usuários, orientando a equipe a não considerar os números atuais como absolutos até que o processo seja validado.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=F3Yo70lx-EG9pULuoL-5DxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis