# **ð Observações**  

 out. 16, 2026

## **Sync Eng BUs**

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [Sync Eng BUs](https://calendar.google.com/calendar/event?eid=NDZxcmV1ZGMzNnAwMXA2cGoxOXBzaXBxbmpfMjAyNjEwMTZUMTkwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Notes - \[Proposta\] Sync Eng BUs](https://docs.google.com/document/d/1neCOqO4BCcaRv7r6u75pFhRyPkK0V6tKk8ekJys9DQQ/edit)

  
  

### **Resumo**

Reunião abordou infraestrutura e alinhamento de processos e prioridades operacionais.  
  
**Problemas de infraestrutura**  
Instabilidades severas afetaram conexões e acesso a ferramentas de trabalho. Chamados de suporte foram registrados para resolver falhas.  
  
**Discrepâncias e métricas**  
Divergências na conversão exigiram investigação prioritária no topo de funil. Dados analíticos demonstraram necessidade de novas bases.  
  
**Estratégia operacional**  
Equipes priorizaram entregas para operadores e testes seguros com dados históricos. Ajustes finais foram definidos para reuniões de precificação.

  
  

### **Decisões**

## **Alinhada**

  - **Priorização de entregas para o portal de consultores** A equipe estabeleceu como prioridade a entrega de funcionalidades do portal de operação para consultores nas frentes de autos, equity e seguros.
  - **Replicação literal do comportamento da esteira antiga** Ficou definido o padrão de implementar as novas funcionalidades replicando rigorosamente o comportamento e as regras da esteira antiga para garantir paridade nas originações.
  - **Estratégia de espelhamento de esteira antiga** Ficou definido o uso de dados de esteiras antigas na esteira nova com o motor de crédito real, aplicando simulação (mock) apenas no Serasa e omitindo comunicações aos clientes.

  
  

### **Próximas etapas**

  - \[Rafael Poltronieri Xavier Borges\] Abrir Ticket: Abrir ticket para a máquina extra e solicitar dados da pessoa vinculada para a Angélica.
  - \[Andre Da Silva Cardoso\] Comunicar Time: Explicar para o time de alto na segunda-feira sobre a movimentação e a mudança de estrutura.
  - \[Tatiana Nogueira\] Validar Leads: Validar com a Paula como está a puxada manual dos leads para entender os atuais percentuais de conversão.
  - \[Ronaldo Dias\] Verificar Dados: Verificar com a equipe de dados se conseguem realizar a replicação da base de dados sem custos elevados de desenvolvimento.
  - \[Andre Da Silva Cardoso\] Identificar Responsável: Contactar o Zaca para identificar o responsável atual pelo time de Collections e tratar a questão do uso excessivo de recursos no Camunda.
  - \[Ronaldo Dias\] Compartilhar Limpeza: Compartilhar com o Thiago a sequência de tabelas para limpeza manual do banco de dados do Camunda.
  - \[Renan Santos, Ronaldo Dias\] Participar reunião pricing: Comparecer à reunião agendada para as 17:15 horas para discutir mudanças em precificação.
  - \[Ronaldo Dias, Renan Santos\] Pesquisar alternativa leads: Investigar métodos de geração de leads sintéticos ou espelhamento de dados históricos para realizar testes na nova implementação.
  - \[Renan Santos\] Convidar para reunião: Solicitar a Marcelinho a inclusão dos participantes na agenda da reunião sobre precificação das 17:15 horas.

  
  

### **Detalhes**

**Instabilidade de Conexão e Rede**: Henrique Luiz Sousa relatou problemas severos de instabilidade com o Cloudflare Wamp, resultando em quedas constantes de conexão com o Wi-Fi e baixo aproveitamento nas atividades diárias. Andre Da Silva Cardoso comentou que Eduardo Maçan enfrentava a mesma falha e que a situação estava anormal.

-----

**Chamados de Suporte para Linux e Mac**: Rafael Poltronieri Xavier Borges questionou sobre a abertura de tickets para o time de "red slide sets", e Henrique Luiz Sousa mencionou contato com Víor Leme e o registro de chamados. A instabilidade também afetou usuários de Mac, gerando dificuldades de acesso à ClickSign.

-----

**Ajustes de Acesso à ClickSign e Entrega de Máquinas**: Henrique Luiz Sousa explicou que o acesso à ClickSign foi retirado de dentro do proxy e redirecionado para fora. Eduardo Maçan comentou sobre o andamento das assinaturas de contratos e a expectativa para a entrega das máquinas sob a responsabilidade de Leandro Razia.

-----

**Prazos e Tickets para Máquinas Extras**: Rafael Poltronieri Xavier Borges conversou com Fernando Wesper, definindo a terça-feira como data para as máquinas ficarem prontas, condicionadas à confirmação do contrato assinado, além da possibilidade de abrir um ticket para uma máquina extra com o apoio de Angélica. Eduardo Maçan detalhou o status pendente das assinaturas entre Creditas e Compas, aguardando a finalização por parte de Mazuk e representantes jurídicos.

-----

**Logística de Retirada de Equipamentos**: Eduardo Maçan e Rafael Poltronieri Xavier Borges alinharam que as máquinas prontas para a terça-feira devem ser retiradas e não enviadas diretamente, permitindo o avanço da preparação independentemente da conclusão final das assinaturas físicas.

-----

**Remanejamento do Time de Home**: Andre Da Silva Cardoso informou que conversou com o time de home sobre a modificação estrutural sugerida por Ronaldo Dias, com início previsto para a próxima semana (terça ou quarta-feira). Andre Da Silva Cardoso também relatou interações com o time de auto e conversas com Marson sobre solicitações de capacidade (CC), esclarecendo a necessidade de direcionar pedidos especificamente para o time de alto (pessoal do Sítio C) para evitar sobrecargas.

-----

**Prioridades Jurídicas e Dependências Operacionais**: Eduardo Maçan destacou as assinaturas de contratos como prioridade alta e relatou ter cobrado rigor para evitar um efeito dominó de atrasos decorrentes de trâmites jurídicos, com Andre Da Silva Cardoso concordando sobre os riscos de orquestração e dependências sequenciais.

-----

**Reunião com o Time de Crédito e Funcionalidades**: Ronaldo Dias ingressou na reunião após atraso decorrente de um debate com o time de crédito sobre a funcionalidade de análise manual, mencionando que a equipe de crédito inicialmente desejava uma ferramenta complexa de DIFF para rastrear mudanças em leads, proposta que foi considerada desnecessária.

-----

**Comparativo entre Esteira Antiga e Nova Esteira**: Ronaldo Dias e Tatiana Nogueira discutiram a divergência de modelos entre a esteira antiga e a nova esteira. Na esteira antiga, há uma bifurcação onde parte do tráfego vai para a inteligência artificial e a maior parte vai diretamente para o consultor, que atua ponta a ponta. Na nova esteira, o cliente é direcionado 100% para a inteligência artificial, que transborda para o consultor apenas em caso de dificuldades.

-----

**Distribuição de Tráfego e Dados de Performance**: Tatiana Nogueira consultou Bergamin e informou que atualmente cerca de 90% do volume (como perfis ouro de donos de veículo) vai para autoatendimento e 10% para puxada manual. Ronaldo Dias apontou divergências em painéis de controle e métricas de conversão, especialmente ligadas ao comportamento do topo de funil.

-----

**Problemas no Topo de Funil (TopUp) e Métricas**: Ronaldo Dias explicou que discrepâncias em seu dashboard ocorreram porque leads de TopUp iniciam diretamente na análise de crédito e pulam a etapa de autorização do Banco Central, o que distorceu os controles e revelou que os leads de TopUp apresentam conversão nula ou inferior no volume atual. Eduardo Maçan e Ronaldo Dias concordaram que investigar o problema no TopUp é a prioridade número um.

-----

**Análise de Queda de Conversão e Atendimento**: Ronaldo Dias apontou que, mesmo excluindo garantidores, a conversão atual está em 6.4% (518 leads aprovados em crédito com 33 pagos), enquanto o perfil equivalente na esteira antiga convertia 10%. Como a queda não é causada por falta de funcionalidades, a suspeita recai sobre o atendimento. A equipe discutiu consultar Paula e Ana Brumão do comercial, embora tenham identificado a carência de métricas consolidadas sobre o trabalho dos consultores.

-----

**Falta de Dados Analíticos e Infraestrutura**: Ronaldo Dias e Eduardo Maçan debateram a ausência de bases analíticas estruturadas para acompanhar métricas de tempo de fila e tarefas concluídas pelos consultores. Ronaldo Dias mencionou discussões anteriores com o time de dados (EV data e Felipe Core, desde 24 de setembro) sobre a necessidade de gerar indicadores e a dificuldade de priorização com a equipe de dados.

-----

**Alternativas de Replicação de Base e Eventos**: Ronaldo Dias explicou que uma alternativa para contornar a demora da equipe de dados é emitir eventos que repliquem automaticamente para o Redshift, evitando depender de cópias completas da base quente que geram altos custos. Eduardo Maçan defendeu que, apesar dos custos, a visibilidade e replicação da base da LP são investimentos necessários para avançar com o projeto.

-----

**Gerenciamento e Custos da Base do Camunda**: Ronaldo Dias e Eduardo Maçan discutiram sobre a base do Camunda, ponderando sobre conceitos de arquitetura, prazos de desenvolvimento de eventos em Kotlin e a remoção de dados antigos.

-----

**Alertas do Comitê Finops sobre o Camunda em Staging**: Andre Da Silva Cardoso relatou que o comitê de Finops abordou o tamanho da base de dados de staging do Camunda (atingindo cerca de 4 terabytes, impulsionado por loops exponenciais gerados pelo time de collections). Ronaldo Dias confirmou que o problema decorre da lógica de loops no fluxo do Camunda e sugeriu aplicar truncamentos em dados com mais de um mês em staging, alinhando o contato com o time da Lu e Zaca.

-----

**Limitações Técnicas e Histórico de Custos do Camunda**: Ronaldo Dias explicou que exclusões automáticas em massa não podem ser ativadas na base de produção do Camunda devido ao risco de derrubar o banco de dados, exigindo limpeza manual via API ou scripts baseados em tabelas específicas. Foi lembrado que a base já custava entre 32 mil e 34 mil dólares por mês no passado devido ao volume massivo (128 GB de memória e 26 teras de disco). Andre Da Silva Cardoso expressou preocupação com 1 terabyte de staging, enquanto Ronaldo Dias mencionou que o suporte da Camunda na versão Kitty é limitado e que Ronaldo Dias e Marcelinho são as referências internas na ferramenta.

-----

**Status dos Front-Ends e Divergências de Conversão**: Renan Santos atualizou o andamento dos front-ends, destacando o avanço do home office, os percentuais de conversão ainda abaixo do desejado no GT, e as dificuldades em comparar dados entre a esteira antiga e a nova. Renan Santos também mencionou o andamento da descoberta do garantidor, os impasses na análise de crédito manual travada em discussões de pricing, e a segmentação de repetição encaminhada para motores.

-----

**Prioridade Absoluta em "War Mode" para Funcionalidades Operacionais**: Eduardo Maçan reforçou que a prioridade máxima em "war mode" é fornecer funcionalidade completa aos operadores e consultores o mais rápido possível, equiparando-se à esteira antiga para validar teses de conversão. Foi mencionado que Ricardo determinou que os times de auto e equity não devem ter headcount reduzido, enquanto recursos serão realocados de forma temporária para apoiar home (com a movimentação planejada de Luana e outras pessoas).

-----

**Tratamento de Casos Específicos e Edição de Dados**: Renan Santos e Ronaldo Dias discutiram corner cases operacionais, como a edição de e-mail e dados cadastrais. Ronaldo Dias alertou sobre riscos de segurança onde a alteração de e-mail desvincula a conta de acesso do cliente, exigindo fluxos robustos de recuperação com biometria e OTP, conforme detalhado por Henrique Luiz Sousa sobre os processos de user account e user asse.

-----

**Validação de Renda Presumida e Abordagem "Bug-by-Bug"**: Ronaldo Dias levantou a polêmica sobre a manipulação da renda pelos consultores na esteira antiga para burlar o modelo de renda presumida (Renditas), prática que é bloqueada no home. Eduardo Maçan defendeu a adoção estrita de uma implementação "bug-by-bug" (fazendo alusão ao FreeDOS) para replicar o comportamento exato da esteira antiga e evitar quedas indesejadas na originação antes de introduzir melhorias futuras.

-----

**Funcionalidade do Garantidor e Atributos de Segurança**: Ronaldo Dias questionou se o fluxo do garantidor na esteira antiga exige biometria ou se resume à gravação de voz e links. Renan Santos indicou que o uso de links é comum, enquanto Eduardo Maçan ponderou que validações como OTP no autoatendimento são válidas, embora o foco atual deva permanecer na entrega de funcionalidades para o operador.

-----

**Histórico em Notas no Backoffice versus Expectativas de Stakeholders**: Ronaldo Dias e Renan Santos relataram resistência do time de crédito em utilizar o histórico por notas (timeline) no backoffice, pois a área buscava ferramentas novas e mais limpas para rastrear alterações de leads. Ronaldo Dias e Renan Santos argumentaram que a nova esteira deve ser minimamente equivalente à antiga e que o registro em notas cumpre o papel histórico sem exigir desenvolvimentos excessivos.

-----

**Testes com Dados Sintéticos e Validação da Esteira de Home**: Eduardo Maçan sugeriu explorar a geração de dados sintéticos ou a utilização do histórico de leads reais para realizar validações e testes na esteira de home — seja em produção sem exibição ao usuário final, seja em staging —, o que foi ponderado por Ronaldo Dias quanto aos desafios e riscos de consultas indevidas ao Serasa.

-----

**Testes da Esteira Nova com Dados Históricos**: Eduardo Maçan e Ronaldo Dias discutem alternativas para testar a esteira nova de empréstimos sem prejudicar o volume de originação, sugerindo o reaproveitamento de respostas e o espelhamento de dados da esteira antiga. Ronaldo Dias propõe utilizar dados históricos preenchidos por clientes reais em solicitações passadas para rodar simulações na esteira nova, permitindo que a operação analise o fluxo. Renan Santos aponta que os motores possuem uma função nativa de simulação (mock) para evitar impactos, mas Ronaldo Dias prefere acionar a política de crédito e limites de maneira real para validar o comportamento do código, desde que sejam tomadas precauções para não enviar mensagens ou realizar consultas prejudiciais ao score do cliente no Serasa. Ronaldo Dias avalia que custos internos marginais, como R$ 15 para gerar uma certidão, são pequenos diante do aprendizado gerado. Diante das limitações de testes restritos com conhecidos, Eduardo Maçan solicita que a equipe se aprofunde e detalhe essa alternativa de teste.

-----

**Aprendizados de Projetos e Reunião de Precificação**: Eduardo Maçan destaca que para o próximo marco (Muffly), a equipe deve adotar critérios mais rigorosos inspirados nos aprendizados obtidos com o projeto de Auto Equity. Por fim, Ronaldo Dias e Renan Santos tratam de uma reunião sobre precificação marcada para as 17:15, e Renan Santos assume a tarefa de solicitar a Marcelinho a inclusão de ambos no compromisso.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=fTHaw3otG4OJD1BLu-htDxIPOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis