# ð Observações  

 mai. 27, 2026

## \[OL/AAH\] Refinamento Técnico

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com.br)

Anexos [\[OL/AAH\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA1MjdUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### Resumo

Reunião definiu estratégias para contratos, aditivos, componentes de jornada, priorização de desenvolvimento e orquestração do produto.  
  
**Refinamento de Contratos e Aditivos**  
Decisão de utilizar o campo de informações adicionais como solução temporária para vincular aditivos aos contratos originais. Equipe realizará Spike para definir melhor a implementação definitiva.  
  
**Componentes de Jornada e Orquestração**  
Equipe planejou a integração de novos componentes de vistoria, renda e residência no orquestrador. Mapeamento identificará ajustes necessários para fluxos de dados e tratamento de erros.  
  
**Priorização de Desenvolvimento e Hub**  
Time concentrará esforços na Hub para acelerar a entrega do front-end. Configurações dinâmicas por produto serão utilizadas para diferenciar rotas e etapas na plataforma.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Ronaldo Dias\] Criar issue de rastreabilidade: Criar uma issue no Jira sobre a necessidade de referenciar contratos anteriores em casos de aditivos na esteira de contratos. Isso visa viabilizar a rastreabilidade necessária para o time de contratos.
  - \[Renato Filippelli\] Iniciar discussion de vínculo: Iniciar uma discussion no sistema de documentação para debater a estrutura da nova informação de vínculo de contrato e envolver o Aurélio para validação. O objetivo é definir como essa informação será materializada sem bloquear o desenvolvimento atual.
  - \[The group\] Mapear fluxos de componentes: Mapear no Miro os fluxos de trabalho e as necessidades de ajuste no orquestrador para os componentes de vistoria, renda e residência. Incluir o comportamento esperado e as interações com o portal de operações.
  - \[Tatiana Nogueira\] Alinhar ajustes de Top: Alinhar com o time de estruturação e reestruturação sobre a responsabilidade de ajustes no orquestrador referentes ao produto de Top. Confirmar quem será o executor das mudanças solicitadas.
  - \[Ronaldo\] Verificar arestas renda: Validar com Tati se existem arestas soltas na mudança do perfil ouro e documentação de renda.
  - \[Renato\] Validar ATP Clan: Verificar se existem quebras no tema ATP Clan em produção e confirmar o funcionamento correto.
  - \[Ronaldo\] Compartilhar gravação Rends: Obter e disponibilizar a gravação da sessão Rends para o time.
  - \[Ronaldo\] Enviar convite reunião: Enviar o convite da sessão Cloud with me prevista para o dia 12 de junho.

  
  

### Detalhes

  - **Problemas com Aplicativo e Conversas Iniciais**: Tatiana Nogueira relatou problemas com o aplicativo do Ital, que impedia a realização de um Pix de R$ 270 sob a alegação de limite excedido. A conversa inicial também abordou temas informais, como o recebimento de itens promocionais da Copa do iFood por Ronaldo Dias e a discussão sobre colecionáveis da Coca-Cola.
  - **Retorno de Renan e Contexto de Saúde**: Foi discutido o status de retorno de Renan, que dependia de sua recuperação de uma cefaleia pós-raqui, um efeito colateral da anestesia. A previsão de retorno era para o dia seguinte, caso os sintomas tivessem cessado.
  - **Agenda de Refinamento de Contratos**: Tatiana Nogueira e Ronaldo Dias confirmaram o objetivo da reunião de refinar os requisitos para a CCB (Cédula de Crédito Bancário) "mãe". Ronaldo Dias apresentou uma lista de evoluções mapeadas pela equipe de contratos, incluindo o tratamento de débitos, que seria priorizado por Aurélio.
  - **Requisitos para Aditivos Contratuais**: Ronaldo Dias destacou que a equipe de contratos necessita de uma forma de referenciar um contrato anterior no caso de aditivos, algo que hoje não está representado na arquitetura. Foi discutida a possibilidade de usar um identificador, como um número de contrato ou a LAAP (Loan Application), para rastrear esse vínculo.
  - **Definição de Estratégia para Vínculo de Aditivos**: Para não interromper o desenvolvimento, foi sugerido utilizar o campo de informações adicionais (additional info) como uma solução temporária para o vínculo de aditivos, evitando a necessidade de alterações estruturais imediatas. Tatiana Nogueira propôs a abertura de uma Spike para definir melhor essa implementação e discutir com Aurélio.
  - **Componentes de User Asset e Planejamento**: Ronaldo Dias pontuou que o time de User Asset avançou no componente de vistoria e que a equipe de orquestração precisa se preparar para integrar esses novos componentes, incluindo renda e residência, à jornada.
  - **Mapeamento de Ajustes no Orquestrador**: Tatiana Nogueira propôs um exercício de mapeamento para identificar o que deve ser alterado no orquestrador para acomodar a vistoria, renda e residência. O objetivo é garantir que o sistema não falhe ao gerenciar fluxos que não seguem o perfil ouro original.
  - **Contexto do Componente de Vistoria**: Foi explicado que a vistoria envolve fornecedores terceiros (como Planetum e Autovist) e que a política de isenção está sendo revisitada. O processo atualmente é manual, mas a meta é evoluir para automação ou OCR (Reconhecimento Óptico de Caracteres) para reduzir a necessidade de validação humana pela equipe de formalização.
  - **Contexto dos Componentes de Renda e Residência**: Tatiana Nogueira detalhou que os componentes de renda e residência exigem que o cliente anexe comprovantes (ex: holerites, contas de consumo). A guarda desses documentos é necessária para que a equipe de formalização valide as informações, com o objetivo de minimizar a intervenção humana a longo prazo.
  - **Fluxos de Erro e Reenvio**: Foi discutido como tratar casos em que o cliente envia documentos inválidos ou fotos inadequadas. O fluxo deve prever a devolução da tarefa para o cliente, que será notificado via régua de comunicação e precisará anexar um novo documento válido através da plataforma.
  - **Papel da Equipe de Formalização**: Ronaldo Dias esclareceu que, no contexto de auto equity, a "formalização" cuida de todas as operações internas que não são comerciais nem de crédito, diferindo da estrutura de home equity.
  - **Automação e Inteligência Artificial**: Ronaldo Dias mencionou que o time de A Factory está trabalhando em uma automação via IA para a análise de vistorias, o que poderá reduzir a dependência de análise humana no futuro, embora atualmente o processo ainda conte com decisões assistidas.
  - **Priorização de Desenvolvimento (Hub vs. Backend)**: Renato Filippelli expressou preocupação com o acúmulo de tarefas de backend e sugeriu que o time deve priorizar o que é essencial para a entrega. Foi discutida a estratégia de concentrar esforços na Hub para dar vazão ao front-end, deixando outras evoluções para momentos posteriores.
  - **Aguardando Retorno para Fluxos do Orquestrador**: Renato Filippelli sugeriu aguardar o retorno de Marcelo para discutir a implementação de fluxos no Temporal e garantir que a orquestração dos novos componentes esteja alinhada.
  - **Estrutura de Rotas e Produtos na Hub**: Vinicius Rodrigues questionou como a Hub diferenciará os produtos (como First Loan e Aditivos) dentro da mesma rota. Mateus Alcova explicou que a ideia é ter configurações por produto e componentes reutilizáveis, onde a exibição de etapas pode ser dinâmica com base na LAAP.
  - **Documentação e Centralização de Links**: Mateus Alcova informou que criou um repositório centralizado para os links dos projetos, visando organizar o que antes estava disperso em vários locais.
  - **Evento de Programação Futuro**: Ronaldo Dias convidou o time para um evento "Cloud with me" programado para 12 de junho, seguindo um formato de colaboração proposto anteriormente por Renato Filippelli.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=dSLAkU13OUP_d6FaDJOJDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis