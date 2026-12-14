# **ð Observações**  

 out. 6, 2026

## **Novo AE - crédito e risco**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com) [Eduardo Mallet](mailto:eduardo.mallet@creditas.com) [Carolina Panissa](mailto:carolina.panissa@creditas.com) [Vilka Beckler](mailto:vilka.beckler@creditas.com) [Julia Santos](mailto:julia.santos@creditas.com) [Natasha Barros](mailto:natasha.barros@creditas.com) [Vinny Albuquerque](mailto:marcos.albuquerque@creditas.com) [Adrielly Pacheco](mailto:adrielly.silva@creditas.com.br) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Miriam Komatsu~~](mailto:miriam.komatsu@creditas.com) [~~Gustavo Bertolino~~](mailto:gustavo.bertolino@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com) [~~Silvio Luiz Gualberto Junior~~](mailto:silvio.gualberto@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Luiz Miguel Marques~~](mailto:luiz.marques@creditas.com) [~~Guilherme Mello Santos~~](mailto:guilherme.santos@creditas.com)

Anexos [Novo AE - crédito e risco](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjEwMDZUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### **Resumo**

Reunião abordou arquitetura de crédito e ajustes na mesa para o lançamento do produto.  
  
**Tratamento da Zona Cinza**  
Desenho arquitetural da Zona Cinza foi refinado para viabilizar o rollout. Mesa de crédito manteve soberania sobre decisões e ajustes de valores.  
  
**Integração e Motor de Crédito**  
Arquitetura foi preparada para garantir retorno padronizado de dados ao motor. Versão inicial do produto foi mantida para entrega no quarto trimestre.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Adoção da Láp como fonte da verdade** A equipe avaliou a definição da Láp como fonte da verdade dos dados em detrimento do motor de Pricing, aguardando alinhamento e confirmação final com a área.

  

## **Alinhada**

  - **Acatamento de limites ajustados na calculadora** Ficou alinhado que a calculadora na tela passará a acatar o valor máximo e permitir a manipulação de valores excedendo os limites, inclusive da política.

  
  

### **Próximas etapas**

  - \[Bruna Iosimura\] Responder Pendência: Responder a pendência citada pelo Dalton antes de iniciar o período de férias.
  - \[Bruna Iosimura\] Enviar Relatório: Encaminhar o relatório solicitado pelo Dalton antes de sair de férias.
  - \[A equipe\] Definir Registro Dados: Estabelecer como registrar informações subjetivas e aprendizados obtidos pelo time da mesa para alimentar o motor de decisão.
  - \[Francisco Tega (Tega)\] Pesquisar Fluxo Tarefas: Investigar formas de estruturar tarefas isoladas para que os resultados retornem ao motor de decisão como insumos para automação.
  - \[O grupo\] Desenvolver política cross-sell: Desenvolver a política de cross-sell e as respectivas regras de automação para evitar processos manuais na mesa de crédito.
  - \[O grupo\] Mapear clientes cross-sell: Identificar e marcar os clientes que possuem múltiplos produtos para permitir a aplicação automática da política de crédito.
  - \[O grupo\] Discutir features da mesa: Agendar um fórum menor para discutir e definir as features específicas da mesa de crédito que precisam ser implementadas.

  
  

### **Detalhes**

  - **Pauta Principal e Urgência no Tratamento da Zona Cinza em Crédito**: Francisco Tega (Tega) iniciou a pauta da reunião centrada no atendimento e tratamento da Zona Cinza em crédito, abrangendo tanto empréstimos de primeiro ciclo (First Loan) quanto operações para top e top equity. O problema central discutido foi a urgência em viabilizar o tratamento de propostas na Zona Cinza para permitir a realização do rollout do produto. Ficou estabelecido que a equipe precisava refinar o desenho da arquitetura e garantir que nenhum detalhe fosse esquecido.
  - **Funcionamento da Calculadora e Soberania da Mesa de Crédito**: Francisco Tega (Tega) e Marcelo Rodrigues (Marcelinho) discutiram o funcionamento da calculadora em tela e a necessidade de a decisão da mesa de crédito ser soberana, mesmo quando já houvesse aprovação prévia pela política. Marcelo Rodrigues (Marcelinho) apresentou um documento indicando que, após a análise automática e o processamento de pricing para atualizar as condições máximas aprovadas, as propostas na Zona Cinza seriam direcionadas à mesa. O consenso foi que a mesa teria permissão para manipular e ajustar os valores excedendo os limites da política, com a possibilidade opcional de uma verificação posterior de segurança para registrar eventuais excedentes em relação aos limitadores estabelecidos.
  - **Alçadas, Comitês e Limites de Operação para Tickets Altos**: Francisco Tega (Tega) pontuou que o desenho inicial não contemplou o fluxo completo de comitês e permissionamentos por alçada (como aprovações necessárias por lideranças ou diretorias para tickets mais altos), o que atualmente é tratado de forma manual. O problema apontado foi a ausência de etapas automatizadas para esses casos na nova aplicação, exigindo que a ferramenta seja evoluída futuramente sem que isso trave a entrega planejada para o quarto trimestre (Q4). A decisão foi seguir com a versão inicial (MVP) proposta, mantendo a atenção para evoluções posteriores na qualidade das ferramentas e regras de alçada.
  - **Tarefas Assistidas e Arquitetura de Retorno ao Motor de Crédito**: Francisco Tega (Tega) e Marcelo Rodrigues (Marcelinho) debateram a arquitetura das tarefas assistidas (como validação de renda ou checagens cadastrais) e se os dados dessas análises deveriam obrigatoriamente retornar ao motor de crédito. A perspectiva defendida foi que todas as decisões manuais ou análises contextuais precisavam passar por um único ponto de decisão no motor para gerar versionamento, histórico estruturado e aprendizado para futuros agentes automatizados. Ficou acordado que, embora o modelo inicial permita a execução de tarefas na mesa, a arquitetura deve ser preparada para que as informações retornem ao motor de forma padronizada.
  - **Análise de Renda, Viés de Dados e Conversão de Clientes**: Vilka Beckler levantou a preocupação de que a análise de crédito feita na mesa baseia-se em dados de birô e pesquisas de internet, enquanto a análise de renda baseia-se estritamente em fatos, o que pode gerar uma curva de perda e custos operacionais caso o cliente seja aprovado preliminarmente mas venha a ser recusado após o envio de documentos. Francisco Tega (Tega) respondeu que o fluxo deve funcionar enviando recusas diretamente ao motor para encerramento imediato do processo, evitando desperdício de tempo e recursos em etapas paralelas desnecessárias.
  - **Ajustes Manuais de Limitadores e Regras de Exceção**: Francisco Tega (Tega) discutiu com a equipe sobre a prerrogativa da mesa de alterar limitadores de risco (como reduzir o percentual de LTV de 90% para 50% com base em análises subjetivas ou consultas a fontes externas). O debate girou em torno de como registrar essas modificações para que o motor de crédito processe as novas condições de forma soberana, garantindo que exceções e aumentos ou reduções de margem fiquem devidamente documentados e integrados às políticas vigentes.
  - **Integração com Motores e Extração de Métricas a Curto Prazo**: Marcelo Rodrigues (Marcelinho) questionou se a complexidade de alterar os motores de crédito para acomodar métricas e fluxos intermediários traria valor imediato ou se soluções de dados mais simples poderiam ser aplicadas a curto prazo. Francisco Tega (Tega) argumentou que a integração arquitetural com o motor é fundamental para padronizar os dados, treinar agentes de automação e garantir que a esteira funcione de maneira unificada, sem depender de soluções fragmentadas.
  - **Persistência de Dados e Consulta de Pricing na Arquitetura Nova**: Francisco Tega (Tega) e Marcelo Rodrigues (Marcelinho) discutiram os desafios de integração com o sistema de pricing e a persistência de dados na nova aplicação (LAP). Ficou acordado que a fonte oficial de dados consumida pelo pricing passará a ser registrada na LAP, permitindo que a mesa de crédito altere e simule valores mantendo a mesma dinâmica e consistência nas regras de negócio.
  - **Tratamento de Pessoas Politicamente Expostas (PEP), Tickets Altos e Cross-sell**: Francisco Tega (Tega), Julia Santos e Marcelo Rodrigues (Marcelinho) analisaram os volumes de propostas que caem na mesa devido a casos de Pessoas Politicamente Expostas (PEP), tickets altos e operações de Cross-sell (envolvendo múltiplos produtos como Auto Equity com Auto Fin ou Home Equity). Julia Santos destacou que o maior volume atual provém de operações de Cross-sell. A decisão encaminhada foi que a equipe técnica de motores estruturará regras específicas para automatizar essas validações em um prazo estimado de dois a três dias, desde que os parâmetros estejam definidos, evitando gerar zonas cinzas desnecessárias.
  - **Limitadores de PEP e Regras para Profissionais Freelancers**: Felipe Lopes Cuore questionou a existência de limitadores de PEP, incluindo valores, aplicados ao produto Fluch e como tratar pagamentos atuais de pessoas que atuam como freelancer ou não possuem essas travas. Francisco Tega (Tega) esclareceu que casos sem "back top" são descartados e que a equipe está construindo limitadores para garantir esse controle internamente, refinando o tempo de desenvolvimento. Francisco Tega (Tega) defendeu que a construção dessas travas deve ocorrer em paralelo, independentemente de processos anteriores.
  - **Arquitetura de Motores e Soberania de Dados com o Time de Pricing**: Francisco Tega (Tega) levantou dúvidas sobre a solução evitar o retorno ao motor pós-análise, avaliando se há impacto estrutural junto ao time de Price, dado que o Pricing considera o motor como soberano, enquanto a nova arquitetura propõe a Láp como fonte da verdade. Marcelo Rodrigues (Marcelinho) ponderou que o Pricing busca resguardar um sistema cross que suporta múltiplos fluxos, argumentando que o alinhamento de políticas de negócio deve trazer conforto a todas as pessoas envolvidas independentemente de limitações puramente técnicas. Francisco Tega (Tega) indicou que, havendo concordância sobre a Láp como o repositório ideal de dados atualizados, a dinâmica técnica será modificada, restando alinhar o tema com Carolina e o time de Price, com previsão de um fórum menor posterior para tratar das features da mesa.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=SoN-CpgVT8X5G71xA40WDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis