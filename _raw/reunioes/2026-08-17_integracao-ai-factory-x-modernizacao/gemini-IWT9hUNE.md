# **ð Observações**  

 ago. 17, 2026

## **Integração AI Factory x Modernização**

convidado [Guilherme Dekker](mailto:guilherme.dekker@creditas.com.br) [Henrique Hideki](mailto:henrique.hideki@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Beatriz Sanches Da Silva](mailto:beatriz.sanches@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Isabella Sakis](mailto:isabella.sakis@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com)

Anexos [Integração AI Factory x Modernização](https://calendar.google.com/calendar/event?eid=MWV2MGE3c2N0ZHBkZGoxanVyMW04bHFqYWpfMjAyNjA4MTdUMTYwMDAwWiBiZWF0cml6LnNhbmNoZXNAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?usp=drive_web&tab=t.2s6kofwha27) 

  
  

### **Resumo**

A equipe debateu métricas de Inteligência Artificial, priorizou a versão inicial e resolveu pendências de integração técnica.  
  
**Desempenho e métricas**  
A análise de conversas demonstrou que a Inteligência Artificial opera de forma saudável, embora falte visibilidade analítica. Discrepâncias pontuais em valores de leads foram consideradas características operacionais esperadas.  
  
**Priorização de Roadmap**  
A equipe decidiu focar exclusivamente na entrega da versão 0, priorizando a estabilidade do sistema. Evoluções de fluxo e suporte humano foram movidas para o planejamento da versão 1.  
  
**Desafios de integração**  
Falhas na ingestão de documentos via WhatsApp foram identificadas devido a lacunas na associação de identificadores. A integração com o sistema de contratos exige ajustes para validações consistentes.

  
  

### **Próximas etapas**

  - \[Isabella Sakis\] Criar Dashboard: Desenvolver um painel no Datadog para monitorar as consultas e a efetivação de trocas de propostas pelo MCP. Compartilhar este painel com a equipe.
  - \[Tatiana Nogueira\] Confirmar Consultor: Verificar e confirmar qual consultor será responsável pelo atendimento comercial na nova esteira.
  - \[Beatriz Sanches Da Silva\] Compartilhar Base Conhecimento: Enviar para a equipe o material de base de conhecimento utilizado pela IA para orientar os clientes sobre documentação.
  - \[O grupo\] Configurar status de IA: Adicionar propriedade de controle no L application para sinalizar atendimento por IA.
  - \[O grupo\] Desenhar transbordo: Definir e desenhar o fluxo de transbordo entre a IA e o atendimento humano.
  - \[O grupo\] Ajustar ingestão de documentos: Analisar erro no processo de ingestão de documentos e realizar ajustes na arquitetura da IA Factory.
  - \[Isabella Sakis\] Consultar link de biometria: Questionar Luiz do time de Trust sobre a viabilidade de utilizar o link de biometria atual na nova arquitetura.
  - \[Isabella Sakis\] Validar associacao: Replicar e verificar se a associacao de documentos com intencoes esta correta.
  - \[Isabella Sakis\] Atualizar backlog: Informar a equipe sobre a necessidade de adicao de correcoes ao backlog caso a falha seja confirmada.
  - \[A equipe\] Realizar spikes: Executar spikes para obter melhor visibilidade sobre os proximos passos do projeto.
  - \[A equipe\] Atualizar canal: Informar o status das validacoes no canal de comunicacao da equipe.

  
  

### **Detalhes**

  - **Feedback sobre valores de empréstimo e expectativas dos clientes**: Guilherme Dekker relatou que alguns clientes não estão satisfeitos com os valores de crédito aprovados, resultando em desistências, e discutiu a necessidade de estratégias como o cross-sell, especificamente mencionando a possibilidade de oferecer produtos como crédito com garantia de imóvel, embora essa prática ainda não esteja implementada.
  - **Estratégia de garantia de crédito**: Ronaldo Dias e Guilherme Dekker discutiram o comportamento comum de clientes que inicialmente solicitam crédito sem garantia, mas que podem ser convertidos para um modelo de garantia de veículo durante a conversa, destacando que essa flexibilidade é um caso de uso interessante para a experiência conversacional ([00:00:56](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.54xe5letbags)).
  - **Anomalias nos dados dos formulários de lead**: A equipe discutiu discrepâncias nos valores solicitados pelos clientes, como o caso de um lead com solicitação de 50.122, observando que esses valores específicos podem vir de preenchimentos no formulário, e a equipe decidiu que isso é uma característica que pode ocorrer ocasionalmente ([00:01:52](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.tao8833ff068)).
  - **Valor da experiência conversacional**: Guilherme Dekker e Ronaldo Dias ressaltaram que a presença e a capacidade de resposta da experiência conversacional permitem engajar clientes que, de outra forma, não avançariam na jornada, funcionando como um diferencial importante ([00:02:36](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.cslywjxkwlkk)).
  - **Limitações de métricas e rastreabilidade**: A equipe identificou a falta de métricas de funil para avaliar o sucesso das conversas e discutiu a dificuldade de isolar quais leads foram editados pela IA em comparação com o site, observando que o sistema de auditoria não oferece filtros diretos para isso ([00:03:29](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.bfn4yzcvcq1h)).
  - **Auditoria de ações da IA**: Isabella Sakis propôs criar um dashboard no DataDog para compartilhar com o time, visando visualizar as ações do MCP (conversas e trocas de proposta), enquanto Aurelio Saraiva explicou que, no Redshift, é possível filtrar essa base de dados para entender quais ações foram realizadas pela IA ([00:04:28](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.vwrrpoizi89u)).
  - **Monitoramento de saúde da IA**: Guilherme Dekker observou que, com base na análise das conversas, o comportamento da IA está dentro do esperado e saudável, embora tenha concordado com a necessidade de números mais analíticos para complementar a visão qualitativa ([00:05:25](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.xu5e8n3u5r1f)).
  - **Estratégia para "refluxo" (reprocessamento)**: Tatiana Nogueira explicou a nova lógica para evitar o descarte de leads, onde erros (como documentos ilegíveis) agora resultam em pendência, permitindo que o cliente resolva via autosserviço na Hub, com o apoio de comunicação direcionada ([00:06:38](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.jf1i1xz10x8v)).
  - **Implementação técnica de fluxo**: Ronaldo Dias esclareceu que a lógica de "refluxo" para vistoria, renda e residência já está no ar para perfis fora do padrão ouro, e que o desafio técnico é simples, envolvendo a abertura de um "step" que os desenvolvedores já conhecem, sem ser um "bicho de sete cabeças" ([00:09:00](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.v675q7kzdyse)).
  - **Disparo do agente em situações de refluxo**: A equipe debateu sobre como disparar o atendimento humano em situações de refluxo, com Guilherme Dekker sugerindo que, por enquanto, não é necessário realizar alterações imediatas, mas que a avenida para evolução está aberta com o refluxo no backend ([00:10:16](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.8hwcl0l99kh8)).
  - **Priorização do Roadmap (V0 e V1)**: Ronaldo Dias e Tatiana Nogueira alinharam que o foco atual é a V0, com a evolução para lidar com refluxo sendo considerada uma melhoria para a V1, priorizando a coleta de dados e a estabilidade da entrega atual ([00:11:28](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.3801xo41thkj)).
  - **Estratégia de atendimento (Autosserviço e Humano)**: Tatiana Nogueira reforçou a estratégia de priorizar o autosserviço, com o humano atuando apenas em exceções (transbordo), e explicou que o objetivo é que o consultor possa apoiar o cliente nas demais etapas à medida que as ferramentas forem evoluídas ([00:12:35](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.ytm7s3jbmhvo)).
  - **Risco de "limbo" no atendimento**: Renan Santos expressou preocupação sobre clientes que, ao encontrarem refluxo, possam esperar um atendimento humano e ficar sem resposta se a IA não filtrar ou direcionar corretamente, exigindo um transbordo obrigatório para evitar o abandono ([00:13:59](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.obiv3b65lkqf)).
  - **Priorização baseada em dados**: Marcelo Rodrigues (Marcelinho) sugeriu o uso de insights das conversas para priorizar quais pontos de refluxo são mais recorrentes e, portanto, mais importantes de serem resolvidos primeiro, embora Guilherme Dekker tenha ponderado que isso deve ser discutido com calma no futuro próximo ([00:13:59](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.obiv3b65lkqf)).
  - **Capacidades do consultor comercial**: Tatiana Nogueira, Renan Santos e Ronaldo Dias esclareceram que, no momento, o consultor comercial não consegue realizar o processo de ponta a ponta, estando limitado à seleção de oferta, devido à complexidade de variáveis e necessidade de novas interfaces ([00:15:14](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.c05zusydziit)).
  - **Alocação de consultores**: A equipe discutiu se seriam utilizados os consultores atuais da IA Factory ou um novo grupo, com Ronaldo Dias sugerindo a manutenção do modelo de comissionamento já previsto para os consultores atuais para facilitar a operação ([00:17:03](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.d2qkf4eu9ft5)).
  - **Evolução do suporte do consultor**: Tatiana Nogueira detalhou que, no curto prazo, o consultor atua em situações específicas de abandono para guiar o cliente via autosserviço, com o objetivo de, no longo prazo, permitir que o consultor execute as ações pelo cliente ([00:17:56](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.djg5x8w463i7)).
  - **IA como suporte consultivo**: Beatriz Sanches Da Silva explicou que a IA já consegue tirar dúvidas sobre processos (ex: documentos), mesmo que não possa realizar a ação de upload, funcionando como um suporte consultivo que direciona o cliente ao link correto ([00:20:16](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.gs8l1fnnxz1n)).
  - **Complexidade técnica de validações**: Renan Santos destacou que muitas etapas, como uploads de documentos e Pix, exigem validações complexas que o sistema atual roda no backend, tornando a execução manual pelo comercial um desafio técnico e operacional ([00:22:17](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.v86202130if2)).
  - **Definição de "pasta"**: A equipe definiu "pasta" como o processo entre a escolha da oferta e a formalização, e concordou que o próximo passo é evoluir o agente e o backoffice para suportar essas etapas, como o envio de documentos ([00:23:15](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.pg1ty6pfc36j)).
  - **Facilitação do autosserviço via consultor**: Beatriz Sanches Da Silva reiterou que a IA já é capaz de orientar o cliente, e o diferencial seria o consultor também estar apto a guiar o cliente nesse autosserviço, o que já é uma prática possível ([00:25:31](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.oet15qtkeceu)).
  - **Esforço técnico de integração**: Renan Santos e Tatiana Nogueira discutiram que, embora o transbordo exija adaptações, o esforço técnico para a IA é menor do que construir interfaces para o comercial, devido às complexidades de carterização e sistemas de incentivo ([00:26:50](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.vzocsdk8grqw)).
  - **Complexidade do backoffice vs. IA**: Renan Santos argumentou que o backoffice é mais complexo que a IA porque, ao contrário da IA, não há certeza de quando o consultor conclui uma etapa, exigindo um desenho cuidadoso para não comprometer as validações ([00:28:30](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.atqzzy58ru9)).
  - **Confiabilidade das validações**: Guilherme Dekker e Renan Santos discutiram a confiabilidade do processo, com a observação de que a IA pode oferecer melhor orientação do que o cliente sozinho, embora a validação de documentos ainda dependa de tecnologias como OCR, que estão sendo implementadas ([00:30:15](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.93l6ev55w03t)).
  - **Validação de canal**: Aurelio Saraiva esclareceu que a IA realiza uma validação de canal, similar a uma máscara de formulário, ajudando a garantir a qualidade dos dados antes de bater no backend ([00:33:11](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.v8635espb0ga)).
  - **Mecanismos de transbordo e sinalização**: A equipe discutiu como sinalizar no sistema (Zorro/CRM Bridge) quando um atendimento está sendo realizado pela IA ou por um humano, para evitar que o sistema tente carterizar leads que já estão sob controle de um bot ([00:33:57](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.gjnje3y6z7oj)).
  - **Formalização e decisão assistida**: Aurelio Saraiva explicou que a formalização funciona como uma decisão assistida por tarefa, sendo individual, e não global para toda a aplicação ([00:38:03](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.ffb9ekndqdyz)).
  - **Necessidade de autenticação (OTP)**: A equipe debateu a necessidade de autenticação e OTP (One-Time Password) como um potencial bloqueador futuro, com Aurelio Saraiva esclarecendo que isso é um requisito de segurança para garantir a posse dos dados e gerar tokens de autenticação ([00:39:37](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.ii5nhaugau5s)).
  - **Dependência do time de Comunicação**: Aurelio Saraiva informou que o problema de autenticação/tokens está sendo tratado pelo time de Comunicação, e que qualquer esforço paralelo deve ser sincronizado para evitar retrabalho ([00:44:37](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.hgyjmeclhndz)).
  - **Estado da autenticação como bloqueador**: Foi concluído que, embora a autenticação não seja um bloqueador imediato para os testes atuais, ela se tornará obrigatória em algum momento, e o time deve estar ciente dessa dependência para evitar que o trabalho seja descartado no futuro ([00:45:48](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.1vp28hme1j0t)).
  - **Redirecionamento para biometria**: Ronaldo Dias sugeriu que, para fluxos complexos como biometria, o redirecionamento para o site é inevitável e resolveria o problema da autenticação, mantendo a jornada simples ([00:48:36](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.tso15lc2tdbj)).
  - **Planejamento de segurança**: Aurelio Saraiva garantiu que o time não será pego de surpresa, pois as implementações de segurança serão coordenadas com antecedência para que todos possam se adequar aos novos requisitos ([00:50:31](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.ds5z6q9358a)).
  - **Implementação de uploads de documentos**: Marcelo Rodrigues (Marcelinho) e Isabella Sakis discutiram o ajuste necessário no sistema para permitir que a IA realize o upload de documentos de forma integrada, superando um erro de validação anteriormente identificado pelo time de Trust ([00:55:03](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.myrgpzkrg2yb)).
  - **Auto Lons e Política de Contratos**: Renan Santos e Marcelo Rodrigues (Marcelinho) discutiram como o Auto Lons reage a alterações automatizadas, confirmando que o sistema continuará validando essas ações mesmo no canal WhatsApp. Marcelo Rodrigues (Marcelinho) destacou a necessidade de alinhamento com o time de motores para garantir que as validações estejam consistentes com a política de contratos, dado que o novo canal possui características diferentes ([00:58:57](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.4ayed6xqpc11)).
  - **Validação de Links de Integração**: Renan Santos sugeriu que Isabella Sakis verifique com Luiz se o link de geometria existente pode ser mantido ou se requer alterações. Foi mencionado que, embora a interface tenha mudado devido à internalização do front-end em um novo projeto de widget, a API permanece a mesma, o que sugere a possibilidade de manter a integração atual ([00:59:35](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.rufjgz8wky56)).
  - **Atribuição de Tarefas para Documentos**: Isabella Sakis abordou a definição de responsabilidades entre os times para as alterações necessárias nos documentos. Renan Santos confirmou que, caso o time de Isabella Sakis encontre dificuldades em implementar as mudanças no Auto Lons, a equipe de Renan Santos pode intervir e auxiliar na execução ([01:00:22](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.k1wkqurstf5z)).
  - **Erro de Ingestão de Documentos no WhatsApp**: Marcelo Rodrigues (Marcelinho) relatou um erro técnico no processo de WhatsApp, causado pela ausência da etapa de ingestão de documentos que o sistema exige. Marcelo Rodrigues (Marcelinho) esclareceu que o processo atual foca apenas no upload, sem a etapa necessária de ingestão, o que impede a validação pela IA ([01:00:22](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.k1wkqurstf5z)).
  - **Necessidade de Ajustes na Integração**: Renan Santos explicou que, como o front-end é responsável por realizar a ingestão de documentos no momento da interação, o canal WhatsApp precisa realizar a chamada ao endpoint para obter o ID necessário. Foi discutido que a equipe de Marcelo Rodrigues (Marcelinho) precisa implementar essa etapa de ingestão antes que o Auto Lons possa processar e reagir aos documentos, garantindo a associação correta entre o documento e a intenção gerada ([01:01:12](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.sxrnj3vnlzzp)).
  - **Investigação de ID e Associação de Documentos**: Marcelo Rodrigues (Marcelinho) e Renan Santos analisaram a possibilidade de o erro estar relacionado ao ID utilizado na API, que não está sendo encontrado. Renan Santos pontuou que o sistema não armazena o ID do documento na \`lap\`, sendo necessário garantir que o upload do documento esteja devidamente associado à intenção gerada anteriormente ([01:02:01](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.adnjm55nl06b)).
  - **Próximos Passos e Planejamento**: Isabella Sakis se comprometeu a replicar o cenário de teste para validar a necessidade de alterações e, se necessário, adicionar a tarefa ao backlog do time de Marcelo Rodrigues (Marcelinho). Beatriz Sanches Da Silva observou que a equipe ainda precisa realizar algumas \*spikes\* para obter uma visão mais clara e fornecer uma previsão de cronograma, prometendo atualizar o restante do grupo através do canal de comunicação ([01:02:48](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.fvmrbcmvfk6a)).
  - **Encerramento da Reunião**: Após a conclusão dos tópicos principais, a reunião foi encerrada, com Ronaldo Dias solicitando um momento adicional com Renan Santos e Marcelo Rodrigues (Marcelinho) para esclarecer dúvidas sobre um \*lead\* ([01:02:48](https://docs.google.com/document/d/1YWK9COY3lMSvU96zRyM6-nb6AYlDgQDjwkzIWT9hUNE/edit?ouid=108913238464406425154#heading=h.fvmrbcmvfk6a)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=5C4Ndjydwzj27BB6hrFiDxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 17, 2026

## **Integração AI Factory x Modernização - Transcrição**

### **00:00:01**

  

**Guilherme Dekker:** ó. Esse cliente aqui não gostou do valor do empréstimo aí. Aí, ó, a gente tenta aqui mais um pouquinho. Aí tem uma rotina que dispara que o cliente não respondeu. Aí é o o outro agente que é o que retoma a conversa, tá retomando aqui. Aí o cliente respondeu que é 120.000. Aí não dá 120.000 porque o cliente só tem 12.000 de crédito aprovado e aí o cliente não quis mais.

**Renan Santos:** 120.000 para carro.

**Ronaldo Dias:** Aí é um pouco longe,

**Renan Santos:** É difícil também, né,

**Ronaldo Dias:** né?

**Tatiana Nogueira:** pergunta se ele tem um imóvel.

**Renan Santos:** cara?

**Guilherme Dekker:** É, a gente não faz crossel ainda, mas é o jeito,

**Ronaldo Dias:** É o próximo passo.

**Guilherme Dekker:** né?

**Ronaldo Dias:** É porque nessa faixa de preço é é um Romecut.

**Guilherme Dekker:** Tá vendo? Eu cliquei junto com vocês as conversas, tá? Eu não vi muito ainda. Vamos pegar outro aqui do Daniel. Aí esse que quer um crédito de garantia sem veículo, aí complica, né?

  
  

### **00:00:56**

  

**Ronaldo Dias:** Curioso que ele botou, ele foi aprovado na PQ, né? Ele colocou uma placa de um carro,

**Guilherme Dekker:** Colocou um Volkswagen Voyage.

**Ronaldo Dias:** então em teoria ele deve ter.

**Guilherme Dekker:** É, não é porque o cara tem um carro que ele quer botar como garantia.

**Ronaldo Dias:** Quer dar como garantia?

**Beatriz Sanches Da Silva:** Exato. Isso é isso é comum, tá?

**Guilherme Dekker:** Exatamente.

**Beatriz Sanches Da Silva:** Alguns clientes virar e falar que cria empréstimo sem garantia. M.

**Tatiana Nogueira:** О, дар.

**Guilherme Dekker:** Aí não,

**Tatiana Nogueira:** fc.

**Guilherme Dekker:** só na conversa. E aqui a Ana que a agente principal respondeu aí. é que o ele parou, ele não respondeu o cliente, aí o agente de retomada retomou conversa, aí nas a uma hora ele conseguiu retomar o agente de retomada sem garantia, algum valor liberado, com garantia do veículo, um valor maior, ó. Opa, que a gente mudou o ângulo aqui em menos meses. Deixa eu mostrar as condições. Seu carro tá quitado, sim, quitado, está meu nome. 50.000 não consigo, mas 20.000 eu consigo.

  
  

### **00:01:52**

  

**Renan Santos:** Que valor que é esse de 50.000 que ele que ele pegou aí de farm.

**Guilherme Dekker:** Ele deve ter colocado no lead form esse valor.

**Renan Santos:** Boa.

**Guilherme Dekker:** Mas por que 50.000 122, né? Que

**Renan Santos:** É, então que eu achei estranho e ele ter falado que não queria garantia,

**Guilherme Dekker:** específico.

**Renan Santos:** tipo, mas enfim, faz sentido ele pegou de algum.

**Guilherme Dekker:** Deixa eu ver se tem aqui em cima valor solicitado 50.122.

**Renan Santos:** É,

**Guilherme Dekker:** Ou veio do forme ou veio de algum lugar.

**Renan Santos:** é que

**Guilherme Dekker:** Isso aí.

**Marcelo Rodrigues (Marcelinho):** É de forme, né? um valor

**Renan Santos:** ser,

**Guilherme Dekker:** Eu

**Renan Santos:** né? Se o máximo, se o máximo é 20,

**Marcelo Rodrigues (Marcelinho):** solicitado.

**Renan Santos:** não ia ter outro lugar para selecionar esse valor mais alto.

**Guilherme Dekker:** achei estranho 122.

**Marcelo Rodrigues (Marcelinho):** É

**Ronaldo Dias:** Ele é um pessoa bem específica, né?

**Marcelo Rodrigues (Marcelinho):** esquisito.

**Ronaldo Dias:** Ло.

**Guilherme Dekker:** É.

**Isabella Sakis:** acontece ter uns valores quebrados assim. Já vi algumas conversas.

  
  

### **00:02:36**

  

**Marcelo Rodrigues (Marcelinho):** Tinha que comprar um jet skis,

**Isabella Sakis:** M.

**Marcelo Rodrigues (Marcelinho):** sei lá, algo específico, né? E é o valor exato, né?

**Guilherme Dekker:** Ó, essa aqui não gostou. Ele até achou aqui a taxa, mas ele achou pouco. Aí a gente tenta dar um miguezão nele, mas não sei se vai voltar esse cliente. Muitas vezes os crimes voltam, tá? Às vezes eles, tipo, eles vão no mercado assim, vej vê o que que tem e acabam voltando para cá.

**Ronaldo Dias:** é ver que a realidade Да.

**Guilherme Dekker:** M.

**Ronaldo Dias:** Mais mais ou menos essa não tem almoço grátis,

**Guilherme Dekker:** E e é por isso que a experiência conversional funciona assim,

**Ronaldo Dias:** né?

**Guilherme Dekker:** sabe? Porque você tá ali com o cliente assim, você tá ali, tá presente, tá respondendo, sabe?

**Marcelo Rodrigues (Marcelinho):** É realmente outra experiência, né?

**Guilherme Dekker:** É,

**Ronaldo Dias:** Mas aquele lado queria sem garantia, depois já começou a entrar na conversa. Foi foi um case interessante, né? É um cliente que provavelmente talvez não engajaria, eu acho,

**Guilherme Dekker:** você vai mudando a opinião do do cliente,

**Ronaldo Dias:** na web.

**Guilherme Dekker:** sabe?

  
  

### **00:03:29**

  

**Guilherme Dekker:** Fala alguma coisa que que faz sentido. É a experiência consultiva. Tô. Querem ver mais casos ou?

**Renan Santos:** Tem algum que fechou,

**Tatiana Nogueira:** อ

**Renan Santos:** tipo, que aceitou e se viu ou não dá para saber?

**Guilherme Dekker:** Ah, não sei. Eu tô vendo aqui junto com vocês agora.

**Renan Santos:** Tem que olhar o

**Guilherme Dekker:** A gente não tem tipo métricas, funil, essas coisas. A gente não tem.

**Renan Santos:** Ah,

**Isabella Sakis:** Acho que ainda não teve nenhum, pelo que eu vi por cima.

**Ronaldo Dias:** Porque eu não sei isolar. Quando foi pelo site e quando foi pelo pelo agente, será que a gente teria alguma forma do nosso lado aqui? Renant não dá para eh o a lap que ela

**Renan Santos:** para ver se o cliente se viu.

**Ronaldo Dias:** marca quem completou o step. Eu não lembro se tem o um audit ali, não, né?

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Renan Santos:** lá tem que tem na base,

**Ronaldo Dias:** Talvez o Aurélio saiba também.

**Renan Santos:** tipo, dá para saber pela step, né? Eh, a gente consegue ver, acho que sempre tem a láp na step lá, né? É a forma que tem que mover no redest.

  
  

### **00:04:28**

  

**Aurelio Saraiva:** Não tem sem informação ali, tá? O audit mostra tudo, né? Quem editou a lap e quem modificou a step,

**Renan Santos:** Ah,

**Ronaldo Dias:** Ah,

**Aurelio Saraiva:** né?

**Renan Santos:** você quer saber se foi editado pela pela

**Ronaldo Dias:** então tem do step,

**Renan Santos:** IAP?

**Ronaldo Dias:** Ne.

**Renan Santos:** Ah, não sei se tem filtro, né? Como é que a gente faz para filtrar leadas que foram editados pela IAP? Não sei se a gente tem essa base.

**Aurelio Saraiva:** Ah, não, filtro não tem, tá? E para isso aí teria que fazer via headshift, tá? Aí no headshift tem a base de dados, né? Aí você consegue filtrar, né? Mas VIPI não tem essa capacidade, tá? Você tem que saber aí se você quiser olhar, você olha, né? Tá ali

**Tatiana Nogueira:** Eu até provoquei o Decker se não deveria ser uma segmentação de agente.

**Aurelio Saraiva:** ela.

**Guilherme Dekker:** É, acho que pode ter. Tô pensando aqui, se tipo se você tem uma mensagem na no headshift antes do OK no site, sabe?

  
  

### **00:05:25**

  

**Guilherme Dekker:** Tipo, acho que por lógica de querer assim, acho que dá para para resolver a charada.

**Isabella Sakis:** O que eu ia falar é que na laps fica ali no audit como o username da long long application proposal, porque é o que a gente tá usando para salvar a proposta. Então, tá ficando isso como a o sistema que que salvou a proposta, mas eu vou criar um dash lá no no Detadog e compartilhar com vocês, mandar para vocês para eh mostrar M. eh ações que o nosso MCP tá fazendo, sabe? Consultas e também efetivação da troca de proposta. da gente consegue ter uma visão.

**Tatiana Nogueira:** Bom, ô neer, eu tô tentando lembrar que sexta no GT a gente falou alguma coisa que a gente poderia discutir aqui.

**Guilherme Dekker:** Eu

**Tatiana Nogueira:** Eu só tô tentando lembrar o que que era. Você

**Ronaldo Dias:** Acho que é carterização,

**Tatiana Nogueira:** lembra?

**Ronaldo Dias:** não é? É a forma de distribuir os leades.

**Tatiana Nogueira:** Deixa eu ver se tu saiu na anotação. Pera

**Guilherme Dekker:** tenho outros dois temas na minha cabeça aqui pra gente discutir.

**Tatiana Nogueira:** aí.

**Guilherme Dekker:** Um, tinham três, né? Um era se tava com saúde.

**Renan Santos:** Угу.

**Guilherme Dekker:** Isso aqui pelas conversas que eu abri todas parece bom,

  
  

### **00:06:38**

  

**Tatiana Nogueira:** Uhum.

**Guilherme Dekker:** tá? O comportamento assim, tudo bem dentro do esperado. Eh, mas eu concordo que tem um número aí mais analítico e menos qualitativo, né? Segundo que eu queria discutir é tipo qual é a V, sei lá,

**Ronaldo Dias:** Просто

**Guilherme Dekker:** se essa foi a V0 e aí combinar esse jogo com vocês e eu queria escutar um pouco sobre aquele negócio dos refluxos que talvez a V1 possa envolver alguma coisa, tipo ir até pasta mais refluxos. Queria expar de vocês como é que tá essa como é que foi ali o release.

**Ronaldo Dias:** Boa.

**Tatiana Nogueira:** que é a parte mais técnica ou é, se for mais técnica, eu ia deixar pros meninos. Acho que eu posso falar meio resumido,

**Guilherme Dekker:** No.

**Tatiana Nogueira:** tá? assim de forma aí eles entram na parte técnica, mas o que que a gente assim a gente tem uma ordem lógica aqui de de como que a gente quer atender o cliente. Então assim, a gente na experiência que a gente tá criando, a gente tá tentando evitar refluxo, então a gente já mudou algumas coisas nos componentes para tentar evitar, mas o que não dá para evitar, a gente quer possibilitar o tratamento via autoerviço. E aí ainda tendo a possibilidade do de um agente ou de um consultor apoiar nessa etapa, porque nem nem sempre via serviço ele vai se resolver, mas o que a gente implantou agora foi o viaerço.

  
  

### **00:07:53**

  

**Tatiana Nogueira:** Então quando chegou o cliente ali na primeira primeira experiência ali, ele passou pelo componente, mandou uma foto ilegível, vou mandar, vou usar esse exemplo mais simples, tá? vai chegar isso pro time de formalização. Quando o time de formalização for validar, porque ainda não tem o OCR, né? For validar aí, você já fala: "Ah, tá ilegível". Hoje ele tava eh descartando o lead, o que que ele vai passar a fazer? Ele vai passar a pendenciar e aí e ele seleciona o motivo lá no portal de operações, a documento ilegível. E aí no momento que ele faz isso no portal de operações, aí volta pro cliente resolver vios serviço. Ele vai cair na hub, ele vai receber uma comunicação falando desse refluxo, tá? Yasmin tá ajudando aqui, ele vendo essa comunicação, eh, falando, ó, o você tem que refazer a etapa de documentoscopia. Ele vai clicar no link, vai cair na hub, a hub vai falar: "Ó, você precisa fazer a documentoscopia de novo porque está elegível". Ele clicando nisso, ele cai no componente para refazer a etapa, tá? Eu dei um exemplo meio ruim,

**Renan Santos:** Yeah.

**Tatiana Nogueira:** porque de documentoscopia não tá no ar.

  
  

### **00:09:00**

  

**Tatiana Nogueira:** O que tá no ar de de refluxo é para vistoria, comprovação de renda e residência.

**Ronaldo Dias:** Opa,

**Guilherme Dekker:** Então, a gente já tá atendendo o público fora da do ouro lá do

**Ronaldo Dias:** tá falando mudo.

**Guilherme Dekker:** três

**Ronaldo Dias:** Esse é o perfil fora do perfil ouro,

**Tatiana Nogueira:** Isso faz tempo, não

**Ronaldo Dias:** que éonde tá a nossa maior nosso maior gap de conversão,

**Guilherme Dekker:** tá.

**Ronaldo Dias:** né? Se for ver, eh, a gente tudo bem que na esteira antiga também é uma é uma conversão mais baixa, né? Nossa, é é baixo também, é um pouco melhor, mas é baixo. E trazendo um pouco pro lado mais técnico, não deveria ser um bicho de sete cabeças para vocês se vocês já estiverem olhando para steps, porque na prática o que a gente tá fazendo é abrir um step e lá tem um atributo que faz referência a esse a essa pendência, né? Eh, aí o Marcelinho, o Renan tem até mais o detalhe ali de como fica exatamente, mas eh é na prática a gente só tá abrindo um step que vocês em teoria já estão acostumados a lidar também ou estariam, né, nessas próximas etapas ali. Так.

**Tatiana Nogueira:** Mas aí que que você acha que dá para pôr já da que tipo, é porque daí esse o como que startaria o agente, né?

  
  

### **00:10:16**

  

**Tatiana Nogueira:** Porque ele vai tá a comunicação do refluxo, a gente quer estimular al serviço, né? Primeiro seria alguma cadência para mim do refluxo. Então, tipo, ele não, eu mandei uma comunicação para ele fazer via serviço, ele não fez, aí ele recebe a cadência já podendo abrir conversa com com agente. Não sei, mas o agente ainda não tá pronto, né? É aquela tabelona lá que eu te mandei que tem que mapear.

**Renan Santos:** Pode responder primeiro. Eu ia perguntar outra coisa.

**Guilherme Dekker:** Ah, tá. Eh, é, eu acho que tem que desenhar assim. Acho que a gente não vai sair com a solução aqui. O agente da esteira antiga, ele também não lida ainda com com o refluxo. Então, acho que não tem nada para fazer por agora, mas isso é muito bom que quando a gente quiser evoluir, a avenida já tá aberta assim, né? E como o refluxo tá no back end, então acho que a gente vai conseguir lidar bem ali, como o Ronaldo falou, só tem uma coisa de gerenciar que é tipo, ah, seu cliente estava no site, talvez a gente quer abrir com cadência de refluxo e não com a gente falando. Mas enfim, tem que tem que desenhar.

  
  

### **00:11:28**

  

**Guilherme Dekker:** A gente não vai matar aqui esse

**Ronaldo Dias:** É, o que eu ia comentar,

**Guilherme Dekker:** tema.

**Ronaldo Dias:** talvez é que acho que vale mais a gente adiantar, talvez a próxima conversa que foi que você falou do que seria V1,

**Guilherme Dekker:** Угуm.

**Ronaldo Dias:** né? Colocamos no ar V0 porque me parece que isso é uma evolução da V1.

**Guilherme Dekker:** M.

**Ronaldo Dias:** Eh, eu acho que se a gente conseguir no primeiro momento fizer fazer a coleta desses dados e depois evoluir para lidar com refluxo, parece um caminho, um recorte mais fácil da gente abraçar aqui, né?

**Tatiana Nogueira:** Ja.

**Ronaldo Dias:** Was?

**Aurelio Saraiva:** Yeah.

**Tatiana Nogueira:** Yeah. E aí eu acho que avançar com a gente nas outras etapas é mais prioritário do que isso, porque eh a gente tá falando do refluxo de leades que são elegíveis a

**Ronaldo Dias:** Eh

**Tatiana Nogueira:** fazer vistoria, renda, residência, que é a minoria, né? Então eu prefiro que o gente atue, tipo, em drops outras etapas ali. Eh, e aí eu lembrei o que que era do GT. Acho que eu mostrei o slide lá da estratégia, né, que a gente quer estimular autossviço, depois a gente e o humano em exceção, mas que a gente mudou um pouquinho essa ordem e a estratégia que a gente tá caminhando para isso, que daí veio como que a gente vai fazer isso.

  
  

### **00:12:35**

  

**Tatiana Nogueira:** Mas a estratégia é a gente na parte de escolha da oferta, a gente coloca o consultor para eh, desculpa, na escolha da oferta. a gente já tá prep, já tá estimulando a serviço e tendo o agente para poder resolver e sendo realmente humano na exceção que é o transbordo. E pras demais etapas a gente vai fazer a mesma coisa, mas a gente vai evoluindo aos poucos. Então, em paralelo, que o a gente vai se preparando para também, por exemplo, na montar a pasta, poder atuar ali apoiando o cliente, a gente nasce em paralelo com o consultor fazendo isso para depois a gente migrar para essa ordem de autoserviço, agente e humano, né? Então, da das etapas depois de escolha da oferta, a gente tá iniciando com alosserviço humano e depois entra o agente quando tiver pronto, né? E aí a gente discute um pouquinho de como que seria a lógica para fazer isso, né? Então, tipo, eh, vai ser um retrabalho aqui pra gente, para cada time colocar eh, isso de pé ou a gente consegue, né, toda vez já deixar o agente pronto para sempre puxar em qualquer etapa. Tá um pouquinho disso.

**Renan Santos:** É, eu ia perguntar o que que o se tiver refluxo na CD antiga, será pro comercial, né?

  
  

### **00:13:59**

  

**Renan Santos:** Porque se se o cliente falou com já conversou no começo, é bem provável que o refluxo ele queira tratar a mensagem, né? Se ele já não foi para ao serviço na primeira conversa, na segunda é pouco provável que ele vá também. Talvez a tendência seja ele querer resolver com alguém ali. Nesse caso, a Ia nem filtra nem nada, vai direto pro comercial, né? A gente vai ter que ter esse ponto, tá? Uma vez que a gente começa um atendimento, eu tenho que ter esse transbordo obrigatório. Então, se eu não for tratar o refluxo, caso o cliente manda mensagem, não dá para deixar ele num limbo, né? Caso ele não queira seguir pela pela, enfim, o pensando em hoje sem aiá, o cliente mandou uma mensagem, talvez não chega para ninguém, ele nunca respondido, a única opção que ele tem é pelo site. Mas se alguém já falou com ele antes, ele vai ficar talvez esperando que alguém retorne para ele de novo ali, sabe?

**Marcelo Rodrigues (Marcelinho):** Eh, aí é outro assunto. Eh, será que a gente consegue tirar insites das conversas?

**Aurelio Saraiva:** Não.

**Marcelo Rodrigues (Marcelinho):** eh para ver quais pontos eh que a gente vale a pena a gente priorizar para fazer refluxo, por exemplo, que o cliente pediu lá de repente na condução da conversa, a gente entende e fala: "Ah, vamos fazer eh priorizar esse refluxo aqui que acho que é mais recorrente.

  
  

### **00:15:14**

  

**Marcelo Rodrigues (Marcelinho):** Ть.

**Guilherme Dekker:** Eu eu é tô pensando se eu se eu

**Tatiana Nogueira:** se quiserem reagir.

**Guilherme Dekker:** reajo. Sobre o teu ponto Marcelinho. Sim, a gente tem uma ferramenta que a gente consegue tirar em sites em massa das conversas, mas eu acho que a gente tá tipo entrando numa derivada bem específica assim de refluxo como um todo. E eu acho que tipo é é uma discussão boa daqui a um mês assim, sabe? Eu acho que é, eu acho que eu queria retomar aquele ponto da Tati assim de qual que é o plano assim de já, por exemplo, transbordar hoje, você, você já consegue transbordar para um consultor e o consultor atender até o final? E tipo,

**Ronaldo Dias:** Ainda

**Guilherme Dekker:** quando que vocês imaginam conseguir fazer isso para fazer aquele plano que a Tati

**Ronaldo Dias:** não.

**Tatiana Nogueira:** Calma,

**Guilherme Dekker:** falou?

**Tatiana Nogueira:** calma. Hoje já não dá para transbordar na escolha da oferta.

**Renan Santos:** Não, até o final a gente transborda.

**Ronaldo Dias:** Não, até final.

**Tatiana Nogueira:** Ah, não, até o final. Beleza.

**Renan Santos:** É só seleção de oferta e não tem mais nenhuma outra opção.

**Tatiana Nogueira:** Isso, isso.

  
  

### **00:16:09**

  

**Tatiana Nogueira:** Entendi a pergunta.

**Renan Santos:** O eh o fazer até o final depende de muitas variáveis, cara. Eh, porque eu posso precisar alterar quase todos os dados do cliente, dependendo do cenário que o cliente trouxer.

**Aurelio Saraiva:** Sì.

**Renan Santos:** Eu tenho, eu tenho que ter opção de subir todos os documentos possíveis que eu posso pedir pro cliente com evento. Então, é bem extenso. A gente não chegou a desenhar esse fluxo completo do comercial ainda. É algo que a gente quer fazer já, mas não tem. Aí a gente poderia priorizar coisas talvez mais complicadas pro usuário fazer, sabe? eh, que é a documentação, subir documento, assim, esse tipo de coisa, tirar foto do documento, são coisas que o comercial poderia apoiar. Seria uma forma de priorizar talvez o que o comercial conseguiria fazer sozinho. Só que seria uma conversa estranha, tanto para quanto pro comercial, tipo, pô, eh, agora vai, vai pro site lá e conclui o resto, porque eu só só consigo ter girar com a documentação aqui. Para você concluir, você tem que seguir sozinho agora, sabe? É, enfim, mas é uma

**Guilherme Dekker:** Sim,

**Tatiana Nogueira:** Ja.

**Guilherme Dekker:** pensando no resultado que você tem que chegar.

  
  

### **00:17:03**

  

**Tatiana Nogueira:** Tak.

**Guilherme Dekker:** Para mim essa é a coisa, assim,

**Renan Santos:** opção

**Guilherme Dekker:** essa é a coisa que vai virar o resultado de vocês, é conseguir desenvolver esse backoffice que a gente consiga transbordar pro consultor e ele seguir ali da ali pra frente. E aí a outra pergunta que eu ia emendar é vocês tem um consultor para transbordar hoje,

**Renan Santos:** a gente usar os de vocês lá, né?

**Tatiana Nogueira:** Não, não tem. Tem um lá já alocado,

**Guilherme Dekker:** tá?

**Tatiana Nogueira:** a Pádua, sei lá, esqueci sobre o nome.

**Renan Santos:** Mas é ele que vai atender. Eu achei que ia ser a galera que já tava atendendo para ir a mestre antiga.

**Tatiana Nogueira:** Ah, é, não sei.

**Ronaldo Dias:** É,

**Renan Santos:** Não tenho certeza

**Tatiana Nogueira:** Posso confirmar?

**Ronaldo Dias:** acho que a gente não abordou tão bem o tema, mas eu tinha ficado com o mesmo entendimento,

**Renan Santos:** também.

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** Hum. M.

**Ronaldo Dias:** que eu acho que é mais fácil a gente eh lidar com cenário de comissionamento, de como já tá previsto já pro pros consultores que já estão atendendo dentro da EI Factory, do que a gente mudar todo esse modelo para outros consultores.

**Guilherme Dekker:** é que tem um, é que, por exemplo, no no que vai para IA, que vai pro nosso consultor da FEC.

  
  

### **00:17:56**

  

**Renan Santos:** Oké.

**Guilherme Dekker:** Eu concordo em seus consultores da factory para atender aqui, mas tá propondo tipo,

**Ronaldo Dias:** Aham.

**Guilherme Dekker:** é um outro paralelismo, só para ver se eu também tô, se eu não tô viajando, tá? Tem um outro paralelismo que a Tati vai transbordar para consultores independente da IA, certo?

**Ronaldo Dias:** Ah, tá, entendi.

**Guilherme Dekker:** E aí, para isso que precisa de um outro consultor.

**Tatiana Nogueira:** É, hoje a gente assim, eh, o atendimento comercial tá só em alguns casos específicos, por isso que a gente tá com uma pessoa e o comercial é acionado mediante formalização. Então, formalização vê um faz uma análise e fala: "Putz, isso aqui precisa resolver com o cliente". Ele manda pro consultor, o consultor fala com o cliente, resolve e volta paraa formalização. O que a gente vai fazer aqui agora, tendo a IA é também ter o atendimento do comercial, mas daí era o que o Renan tava falando, a gente ainda não consegue que o comercial faça de ponta a ponta. Então é o que tá um pouco nesse slide. No curta, no curto prazo, o consultor ele vai existir para eh para resolver o abandono do cliente, mas via autosserviço. Então ele vai falar com o cliente, eu vi eu vi que você não esc não escolheu a oferta, não.

  
  

### **00:19:03**

  

**Tatiana Nogueira:** Vi que você não mandou o documento, acessa aqui. Agora você tem que anexar esse documento. Você tá com alguma dúvida, então vai ser meio ruim assim, mas vai ser alto serviço. A segunda é a gente ir viabilizando essas features pro consultor poder fazer pelo cliente em linha. E aí ele conseguir fazer realmente de ponto a ponto. Então, como o Renan disse, ah, vou viabilizar o consultor, poder anexar um documento, poder editar uma proposta, poder, né, todas as features necessárias para ele conseguir fazer o cliente ir até a assinatura. Eh, e aí voltando pro ponto lá eh de como que a gente vai fazer isso de uma forma, digamos, inteligente, desenvolvendo, a provocação que eu fiz, eu lembrei agora, foi se, por exemplo, hoje o agente eh quando ele não sabe responder alguma coisa ou resolver, aí ele transborda pro consultor. A minha provocação foi nas demais etapas a gente já não poderia estar funcionando assim. Então, por exemplo, chegou aqui pro agente eh falando, ó, eu tô com dúvida aqui para anexar documentos. O agente ainda não está preparado para isso. Ele vai sa vai ver que não sabe e transborda pro consultor. E aí a eh a mediante isso cairia, porque o que que a gente tava pensando antes?

  
  

### **00:20:16**

  

**Tatiana Nogueira:** A gente tava pensando de habilitar a tarefa pro comercial atender quando o cliente abandonasse uma etapa, não quando ele respondesse, quando a tivesse transbordo do agente, entendeu? Então eu fico na dúvida se a gente já poderia nascer e aí conforme o o a gente for se preparando para atender isso, já vai tá pronto. Então ao invés dele transbordar ele vai manter e responder, manter a conversa.

**Guilherme Dekker:** É, eu acho que vai ser assim como você descreveu, se eu entendi bem,

**Tatiana Nogueira:** Mas não está preparado assim, né?

**Guilherme Dekker:** quando a gente não souber, ele transborda pro consultor.

**Tatiana Nogueira:** Isso. Ele tá preparado só paraa parte de oferta,

**Guilherme Dekker:** Isso.

**Tatiana Nogueira:** né?

**Guilherme Dekker:** Mas conforme a gente for evoluindo, é é exatamente assim que fica.

**Tatiana Nogueira:** Então,

**Guilherme Dekker:** É exatamente

**Tatiana Nogueira:** mas a minha provocação já estar assim,

**Guilherme Dekker:** assim.

**Beatriz Sanches Da Silva:** ele ele tá preparado só para fazer a parte de oferta,

**Tatiana Nogueira:** entendeu?

**Beatriz Sanches Da Silva:** mas ele também tem uma base de conhecimento para tirar dúvidas sobre as outras etapas. Então, se o cliente, ah, posso mandar o comprovante de residência em nome da minha mãe? Ou a gente sabe responder isso aí.

  
  

### **00:21:24**

  

**Beatriz Sanches Da Silva:** A diferença é que ele responde e fala: "Pode sim, volta lá pro link e coloca". Ele tá direcionando novamente para pra experiência.

**Tatiana Nogueira:** Uhum. Ah, hoje já tá fazendo isso.

**Beatriz Sanches Da Silva:** Exato. Hoje ele dá esse trabalho consultivo. Ele só não sabe fazer, mas ele sabe tirar dúvida. Sim.

**Renan Santos:** Então, teoricamente, o lead consegue seguir até o final só com a

**Beatriz Sanches Da Silva:** Tirando dúvida.

**Renan Santos:** eh,

**Beatriz Sanches Da Silva:** Sim.

**Renan Santos:** ou ele fazendo e perguntando para e respondendo e ele fazendo sozinho.

**Beatriz Sanches Da Silva:** Exato.

**Renan Santos:** É,

**Tatiana Nogueira:** É porque da fala aí, desculpa, Ren No.

**Renan Santos:** eu não se eu só eu só falei que eu eu comentei que são muitas possibilidades pro comercial

**Beatriz Sanches Da Silva:** Exatamente.

**Renan Santos:** fazer, mas teoricamente se a gente for focar no que a experiência permite fazer, não é tanta coisa. A gente tem escolha do patrimônio, que é um campo adicional, e o Pix são os únicos dois campos na maioria dos casos ali, tem um outro para caso específos, né? Mas é Pix e um campo adicional.

  
  

### **00:22:17**

  

**Renan Santos:** O ponto é que todos eles têm validação, né? Documento tem validação, todos eles hoje. Alguma validação que tem que rodar após as upload. Eh, Pix tem validação também. E aí eu não tenho certeza se deveria fazer essa validação quando for via comercial também. Comercial preencher o Pix, isso vai cair pro pra pessoa lá também ou não, sabe? Se precisa acontecer esse esse processo, se precisar é mais uma valer. Então no fim não são tantas coisas, tá? Documentoscopia é o documento identidade. A gente roda análise, biometria link, tem que a pessoa fazer por conta própria mesmo. Os outros dois possíveis documentos que a gente tem, a pessoa eh pode mandar os documentos, a gente faz análise. Historia mais chata, a pessoa tem que fazer também. E os outros dois, o que tem de dados adicionais mesmo é Pix e patrimônio. A gente não tem tantos dados que precisam ser editado, sabe? Acho que o que vai pegar mesmo é do é documento para validar, fazer validação. Se a gente for seguir com validação manual é mais rápido, mas talvez a gente não queira ter validação manual na nova prequitura. Depender só de validação manual, né?

  
  

### **00:23:15**

  

**Renan Santos:** Sem passar para um fornecedor. É uma coisa que dá para pensar em aos poucos, mas se a IA já faz eh ajudando o cliente aí paraa aplicação, acho que acho vai fazer sua vida mesmo, né?

**Guilherme Dekker:** ou a gente tem um pré-validad, a gente dá uma uma olhadinha no documento e meio que faz um micro refluxo eh dependendo de como que vem o documento. Mas nem era isso que eu te ia te responder. Eu acho acho que acho que talvez seja fácil evoluir, não é? Por um lado parece fácil evoluir pra pasta te escutando, porque parece menos coisa. Por outro a gente sofreu bastante na esteira antiga para evoluir até pasta, tá? A gente achou que ia ser mais rápido e a gente sofreu assim. Eh, mas até eu queria discutir um pouco de próximos passos, dado que parece estável a entrega atual e a gente continua monitorando, vocês concordam que o próximo passo do agente é evoluir até pasta? Assim, eu não sei se existe esse conceito de pasta, mas algo análogo a isso.

**Ronaldo Dias:** É,

**Renan Santos:** A gente tenta não fazer existir,

**Ronaldo Dias:** a gente é o a gente tá considerando que tudo depois da escolha da

**Renan Santos:** mas existe.

**Marcelo Rodrigues (Marcelinho):** É.

  
  

### **00:24:18**

  

**Ronaldo Dias:** proposta até o momento que quebra a formalização, a gente chama tá meio que virou pasta, apesar de a tentar quebrar esse conceito aí.

**Marcelo Rodrigues (Marcelinho):** É, mas é que não existe isso, né? Porque a gente já antecipa tudo de formalização na hora que a pessoa faz. Subiu o documento, já tá validando. Então não é bem o mesmo conceito, sabe? M.

**Ronaldo Dias:** Mas respondendo, eu concordo, tá? Eu acho que a gente vai tá agora CJ TS ali focando em, na minha opinião, em conseguir fazer o envio de documentos, por exemplo, no backoffice. E eu acho que o agente deveria caminhar no mesmo sentido,

**Renan Santos:** Ja.

**Ronaldo Dias:** sabe? eh, que eu acho que são os pontos mais atritados, sabe? Acho que é, se a gente conseguir talvez focar no documento de identificação, renda e residência, eh,

**Renan Santos:** Что?

**Ronaldo Dias:** o restante das informações me é dado pro cliente preencher ali, mas é mais simples, né? Eu acho que esses são os mais complexos. E biometria tem que jogar pro site. Então, esse é esse seria um simples de resolver, na verdade, né? Não tem como fugir da gente gerar um link e pedir pro cliente acessar o site.

  
  

### **00:25:31**

  

**Beatriz Sanches Da Silva:** Eu só ia dar 2 centavos aqui de contribuição falando que se a gente aposta que talvez a ligação pro cliente seja o diferencial para ajudar ele a incentuar no a experiência lá no web. De fato, a gente não faz isso, mas se a gente quer apostar que talvez alguém lá do do comercial ajudando o cliente, mesmo que seja no WhatsApp, tirando dúvida e tudo mais, hoje aí ela já é capaz de fazer isso. Eu posso até compartilhar com vocês eh hoje a HAG que a gente tem de tirar dúvidas, o o material ali específico que orienta qual é a documentação para vocês verem se de fato tá tá nessa linha, se faltou alguma coisa, mas hoje a IA já tá apta para tirar essa dúvida e orientar o cliente dos próximos passos. Ela só não tem ação de fazer, mas até aí o comercial também não teria,

**Tatiana Nogueira:** Uhum.

**Beatriz Sanches Da Silva:** né? Kom.

**Tatiana Nogueira:** Sim. Tá. Eh, aí eu tô pensando aqui assim, eh, beleza, a gente tá pronto, né? A gente vai evoluindo, mas a minha dúvida é, a cada a cada etapa a gente vai ter que ter alteração dos dois lados, que eu quero dizer. Então, tipo, ah, hoje tá para o agente de seos tá lá atuando em oferta e transbord.

  
  

### **00:26:50**

  

**Tatiana Nogueira:** Quando eu quiser que ele comece a atuar também na pasta, a gente vai ter que ter a alteração dos dois lados para isso acontecer. para para o que eu digo o transbord acontecer ou é simplesmente ah,

**Aurelio Saraiva:** M.

**Tatiana Nogueira:** eu preciso habilitar as features pro consultor conseguir atender um transbordo e é isso.

**Renan Santos:** Pensando em transbordo, imagino que o ideal fosse que o comercial pudesse fazer o que quer que a IA possa fazer.

**Tatiana Nogueira:** Sim,

**Renan Santos:** Eh,

**Tatiana Nogueira:** mas é o que a gente já tá priorizando,

**Renan Santos:** mas a gente não precisa,

**Tatiana Nogueira:** né?

**Renan Santos:** é,

**Tatiana Nogueira:** Ah,

**Renan Santos:** a gente não precisa dessa limitação.

**Tatiana Nogueira:** não.

**Renan Santos:** Até tava escrevendo aqui, tipo, para IA é relativamente mais fácil fazer essa integração do que pro comercial.

**Tatiana Nogueira:** Tá

**Renan Santos:** Comercial mo, mais trabalho porque envolve pessoa, envolve interface. envolve questão de comissão, vári carterização,

**Tatiana Nogueira:** sim.

**Renan Santos:** coisas muito mais chatas ali de lidar do que só a integração. A IA vai ser basicamente API. Então é muito mais fácil para I pegar um documento do cliente subir direto do que pra gente construir essa interface certinha pro comercial fazer.

  
  

### **00:27:44**

  

**Tatiana Nogueira:** Угу.

**Renan Santos:** Aí, aí eu acho que a gente vai tá limitando o avanço da Iá para ter o comercial podendo fazer as mesmas

**Tatiana Nogueira:** Ah, sim. Só por só por causa do transbordo.

**Renan Santos:** coisas.

**Tatiana Nogueira:** Mas daí a gente faz o que acho que a Bia falou, a gente pode transbordar, mas o consultor vai fazer via autoserviço, né?

**Renan Santos:** Vai ter que fazer guiando a pessoa na aplicação.

**Tatiana Nogueira:** Guiando via serviço. É isso.

**Renan Santos:** Exato.

**Tatiana Nogueira:** Boa.

**Renan Santos:** Teria que ser alguma coisa assim até a gente ter,

**Tatiana Nogueira:** Fechou. Yeah.

**Renan Santos:** né? Tem que chegar a ter as features para facilitar, mas até lá acho que seria guiando

**Guilherme Dekker:** Mas achei boa a dúvida da Tati.

**Renan Santos:** mesmo.

**Guilherme Dekker:** Imagina que a gente for até pasta aqui com a Agora estamos indo até pasta. Vocês tm que fazer alguma coisa do lado de vocês ou é só tipo fazer o backoffice se acompanhar?

**Renan Santos:** Seria mais o backofice acompanhar se a gente quiser que o comercial eh consiga fazer as mesmas

**Guilherme Dekker:** Vocês não tem que mexer nada no sistema ainda.

**Renan Santos:** coisas.

**Tatiana Nogueira:** É por é, eu acho que não.

  
  

### **00:28:30**

  

**Tatiana Nogueira:** Essa foi a minha dúvida.

**Ronaldo Dias:** É.

**Renan Santos:** Não depende é que aí que tá. a gente não tem a caracterização.

**Tatiana Nogueira:** Ah,

**Renan Santos:** Se eu se se eu tiver falando de um volume alto de consultores,

**Tatiana Nogueira:** tá. Uhum. Ah, precisa ter carterização.

**Renan Santos:** talvez eu já deva já já eu tenha que ter a carterização do

**Tatiana Nogueira:** É, mas assim, não tem nada técnico para ser feito. Eh, são coisas que a gente precisa habilitar.

**Renan Santos:** câmica.

**Tatiana Nogueira:** Então, tipo, ah, eh, poderia habilitar o consultor anexar documentos no portal de operações. Eh,

**Renan Santos:** Não, não tem,

**Tatiana Nogueira:** poderia habilitar uma carterização ou tem tipo ah,

**Renan Santos:** tem mais coisa.

**Tatiana Nogueira:** tá bom,

**Renan Santos:** Então,

**Tatiana Nogueira:** tipo, ah, eu tenho que fazer tal coisa no orquestrador,

**Renan Santos:** é, por exemplo,

**Tatiana Nogueira:** ó. Yeah.

**Renan Santos:** subir um documento, o consultor já consegue subir um documento lá. O problema é que se essa subir documento não vai atualizar step, não vai rodar uma análise automática. Eh, isso que a gente teria que adaptar. E aí quando quando a interface é um pouco mais complexa do que a IA, porque a IA sabe melhor quando iniciou e quando finalizou uma etapa para ir pra próxima, então ela consegue concluir.

  
  

### **00:29:17**

  

**Renan Santos:** Eh,

**Aurelio Saraiva:** He.

**Renan Santos:** no com com o comercial subindo, eu não tenho como ter certeza se ele concluiu uma etapa ou não. Se ele subir um documento errado, por exemplo, não posso assumir que ele concluiu, que ele pode apagar o documento e subir de novo. Subiu certo. Então não tem como ter certeza com não que o cliente não possa fazer errado também, sabe? Mas aí não vai validar o documento errado, vai cair no refruto. O comercial talvez valide e queira refazer na hora, sabe? Então tem várias nuances que a gente tem que pensar que talvez eu pro comercial eu não consiga fazer essa etapa bonitinha, uma depois da outra como a gente tem pro cliente. Talvez eu ten que fechar tudo no final, talvez eu tenha que ter uma etapa diferente das que o cliente tem específica pro comercial que sobrepõe as outras. Então tem um estudo ainda pra gente entender a melhor forma de lidar com isso. Por isso que é mais complexo do que o falei IA é muito mais fácil de fazer do que o precof.

**Guilherme Dekker:** Eu posso reagir esse ponto do Renan aqui. Eh, então você confia mais na IA, depois no cliente, depois no seu consultor. Essa é a ordem que você confia mais aí para mandar o Não, brincadeira.

  
  

### **00:30:15**

  

**Guilherme Dekker:** Eh, mas é, se você tem a validação em tempo real do documento, né, mesmo via sistema de backofice, você consegue saber se o se o consultor anexou coisa certa ou não anexou,

**Renan Santos:** É, hoje a gente não tem validação.

**Guilherme Dekker:** né?

**Renan Santos:** Acho que talvez tô com muito escopinha um pouco melhor ali, mas acho que nem ela tem o CR assim, sabe? Para confirmar. É, é tudo validação de fraude.

**Guilherme Dekker:** Talvez a SPAD de backofice consiga trazer isso pra gente no futuro,

**Renan Santos:** Eh,

**Guilherme Dekker:** né? Uma validação em tempo real de um documento

**Renan Santos:** é, a ideia é implementar o CR no em todos eles ali.

**Guilherme Dekker:** individual.

**Renan Santos:** A gente tem fornecedor para cada um,

**Aurelio Saraiva:** M.

**Renan Santos:** dá para implementar. O que tem validação mais eh em tempo real é Pix, que é aquele de fazer o o a transferência de um centavo, você confirma na hora que que é os dados da pessoa. Esse é o único que a gente tem mais em tempo real. Os outros de documentoscopia e biometria, né? Biometria também peg em tempo real. o documentoscopia que acho que não tem o CR, então a gente não confirma, ele só faz fraude.

  
  

### **00:31:05**

  

**Renan Santos:** Os outros dois, os dois dois dois documentos também. Eh, mas questão de confiança, assim, comercial com acesso full, comercial do NDO, por exemplo, cara, é o que vai conseguir converter mais, porque ele vai ter lá, ele vai ter um pouquinho mais ainda do que a eh, depois dele aí a o cliente faz um monte de cagada, cara. A gente pegou um monte de cliente essa semana passada que a gente tava, a gente ficando um bug porque um monte de gente eh tava sendo descartada na hora de formalização e era o cliente mandando documento errado, mandando documento tipo que não fazia sentido. Então ele erra muito quando é só pela interface. É, provavelmente com a IA é melhor do que o cliente sozinho, porque a IA vai dar um exemplo melhor. Por mais que ela não veja o documento, ela vai te explicar talvez um pouco melhor o que que precisa subir ele, sabe, de informação. Então mais por isso e em tempo, né? Custo benefício agora seria acho que a primeiro

**Beatriz Sanches Da Silva:** Mas é que ela é no sentido de ele tá colocando documentação lá no na web, não na IA, entendeu? Então ela não vê. Se o cliente não manda no WhatsApp, aí ela não tá

  
  

### **00:32:09**

  

**Renan Santos:** É,

**Beatriz Sanches Da Silva:** vendo.

**Renan Santos:** mas mas você vocês falam que ela vê se eu Mas ela vê e valida se eu mandar um RG no lugar de um de um CP um

**Beatriz Sanches Da Silva:** Aham.

**Renan Santos:** CP num carteira de motorista ela v aí sóento de identidade né outros

**Beatriz Sanches Da Silva:** Sim, ela valida comprovante renda e residência

**Renan Santos:** imaginam que ainda não

**Beatriz Sanches Da Silva:** também.

**Renan Santos:** também é,

**Beatriz Sanches Da Silva:** Aham.

**Renan Santos:** então já já seria melhor do que implementação que a gente tem agora, que a nossa só olha só de fraude por enquanto.

**Isabella Sakis:** E

**Renan Santos:** Tanto que chega muito documento embaçado naqueles aquele documento ilegível,

**Isabella Sakis:** aí,

**Renan Santos:** esse tipo de coisa, sabe? para

**Isabella Sakis:** ela tá validando tanto se tá legível quanto se tá dentro da validade,

**Renan Santos:** formatção.

**Isabella Sakis:** quando é um comprovante de renda, residência e quando é qualquer outro arquivo que não seja válido, ela também retorna pro cliente. Aí na Ester nova já vai est esse agente que processa documentos, ele vai est ativo. Só que ele não vai est fazendo upload pro application, né? Aí ele vai estar só respondendo pro cliente: "Ah, seu documento está válido.

  
  

### **00:33:11**

  

**Aurelio Saraiva:** Uhum. É que funciona como nesse caso aí, né, ô Renan, como validação de interface, tá? Isso é validação do canal, né, em si. É como se eu tivesse uma validação de campo, uma máscara de campo no formulário web, né? Só que nesse caso eu tenho agente de a, né, fazer uma pré-validação antes, né? Então é benefício do canal,

**Renan Santos:** É pro web.

**Aurelio Saraiva:** né?

**Renan Santos:** Isso para web dependeria de um fornecedor fazer uma CR,

**Aurelio Saraiva:** Canal.

**Renan Santos:** identificar se os dados estão acho que a gente não

**Aurelio Saraiva:** Isso. Ué, isso na web, na web eu tenho que bater ou exclusivamente backend para bater nos fornecedores,

**Renan Santos:** tem.

**Aurelio Saraiva:** né? E aqui eu tenho a fazendo esse processo. Tá batendo backend também, né? Mas eh ela não depende do fornecedor,

**Renan Santos:** Pô,

**Aurelio Saraiva:** né?

**Renan Santos:** então respondendo a dúvida do Decker lá e a melhor comercial para Est agora.

**Guilherme Dekker:** Não, não confiei nem em live não, gente.

  
  

### **00:33:57**

  

**Guilherme Dekker:** Skynet aí vem atrás de todos nós. Eh, eu ia mudar um pouco o ângulo, voltando lá naquela pergunta da Tati, tipo, se a gente for até pasta, se vocês têm que fazer alguma coisa, a gente começou a discutir ali transbordo e na esteira antiga é assim, ó. Então, tipo, a IA, ela percebe um problema ou percebe uma situação que ela não consegue resolver e a IA chamou uma tool, que é uma Tool de transbordo. E essa to de transbordo, o nosso time já consegue entender que esse transbordo precisa acontecer e o nosso time lá na Tuilho já

**Renan Santos:** M.

**Guilherme Dekker:** e e no MDO antigo consegue carterizar para um para um consultor nosso. Então essa essa stack de transbordo na esteira antiga a gente resolveu do nosso lado. Na estteranov, eu tenho dúvidas se vai funcionar dess dessa exata ou se na verdade a gente, a nossa Tool de transbordo avisa vocês e vocês constróem um transbordo eh pros consultores. Tipo isso eu tenho essa

**Renan Santos:** Quando você fala carterizar,

**Guilherme Dekker:** dúvida,

**Renan Santos:** é a carterização da Tilho ou a integração com a carteira do MDO que existe hoje

**Guilherme Dekker:** tá?

  
  

### **00:34:55**

  

**Renan Santos:** lá,

**Guilherme Dekker:** As duas coisas, né, Isa?

**Renan Santos:** tá?

**Isabella Sakis:** Sì. M.

**Renan Santos:** O caracterização na esteira nova vai ser de uma integração com azurro. Eu não tenho muito detalhe ainda, agora que eu tô entrando mais jeitos ali para acompanhar. Então eu não sei te dizer o que que seria melhor, tá? Eh, se a I carterizar direto ou passar por nós, não vejo, talvez necessidade de passar por nós, considerando que vai ficar que Azorro aqui. Enfim, o que vai ter para nós de importante ali nesse caso é que quando você marcar na Zorro lá que tá o cliente editar o consultor, eh, quando ele acessar a nossa tela, ele vai ver, ele vai ter uma tela backf, eu que importa mesmo, que é os leads da pessoa ali do consultor. Mas acho que a integração poderia ser feita direto lá com com vocês ou passar por aqui. Eu não sei, Aurélio, se você sabe, inclusive é uma conversa que a gente vai ter hoje, né? Essa integração hoje com é o CRM Bridge lá, né? que aquele que a gente tá mexendo é só esse sistema que tem entre os dois ali.

**Aurelio Saraiva:** Sim, é só Sim. Eh, a comunicação casorro é exclusivamente pelo CRM Breeder, tá?

  
  

### **00:35:54**

  

**Renan Santos:** M.

**Aurelio Saraiva:** Eh, e essa essa aplicação ela escuta todos os eventos, tudo que acontece na Lap, né, e vai propagando e sincronizando, tá? Então aí nesse caso aí, como a gente tem um agente de a, né, e talvez a gente não queira fazer o transporte pro humano, né, eh, em algum momento, talvez a gente tenha que de alguma forma sinalizar na L application, tá? Eh, que a gente tá fazendo o atendimento via IA, tá? Eh, a gente não tem estrutura de campos para para isso, tá? Eh, mas a gente tem uma tem uma propriedade, ó, Marcelin lá, que é o que a gente permite colocar algumas variáveis adicionais que a gente não sabe exatamente os contextos ainda, sabe? Eh, acho que eh adicional property atributo,

**Marcelo Rodrigues (Marcelinho):** additional data,

**Renan Santos:** data.

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** é, é, a gente pode criar uma um valor ali, né, para sinalizar que tá pro i ou não, pro ou falso, tá? E aí o agente do Decker ali do time e consegue sempre que a iniciar o atendimento, ele consegue assumir o controle, né? E quando não assumir desmarcar novamente, tá?

  
  

### **00:37:05**

  

**Aurelio Saraiva:** E aí essa propriedade também é enviada sincronizada para Zorro, tá? A gente pode mandar para Zorro e aí lá na Zorro, na hora que tem as regras de carterização, como os consultores atendem ou não, né? A gente pode, por exemplo, ignorar que um consultor, que isso caia na fila de um consultor depois, sabe? A gente consegue filtrar lá que olha, aquela longation aí tá sendo atendida por um bote, então o consultor não deveria carterizar ela,

**Renan Santos:** Ja.

**Aurelio Saraiva:** talvez, né? Tô dando um exemplo, né? Tem que ver o fluxo, né? Mas daria para sinalizar na Zorro que aquela Lication tem uma IA pra gente definir qual que seria o fluxo, tá?

**Renan Santos:** Eu tenho duas dúvidas antes do pessoal seguir ali só sobre isso, né? Eu acho que talvez a gente já possa fazer algo definitivo. A primeira primeira dúvida é sobre formalização,

**Aurelio Saraiva:** Угу.

**Renan Santos:** como é que ficou, porque isso já tá pronto, a gente vai testar hoje inclusive, mas eu não entendi ainda como que a LAP sabe que tá formalizado, se é uma análise que marca como é que foi feita essa integração da Zorro com a LAP.

  
  

### **00:38:03**

  

**Renan Santos:** E a segunda é que a gente vai, a segunda não é dúvida, a gente ainda vai começar a planejar a parte comercial, talvez já vale já fazer um eh a gente tá falando aqui de ser mais rápido por causa do transbordo. Eh, mas esse transbordo agora ele não tem carterização ainda. Esse transbordo é só chegar na trilho para alguém lá e alguém acessar lá e fazer na mão ali as coisas.

**Aurelio Saraiva:** Uhum.

**Renan Santos:** A gente já poderia fazer algo mais definitivo. Só que eu queria entender como é que ficou formalização, porque a gente teria formalização comercial e crédito para ter essa informação na LAP, né?

**Aurelio Saraiva:** Ah,

**Renan Santos:** Aí não sei se

**Aurelio Saraiva:** tá. É quealização é decisão,

**Renan Santos:** ele

**Aurelio Saraiva:** é decisão assistida, tá?

**Renan Santos:** isso porta.

**Aurelio Saraiva:** Então aí é individual por tarefa, tá?

**Renan Santos:** Ah, entendi. A gente usa a própria, aquela própria marcação de pessoa tem lá.

**Aurelio Saraiva:** Isso, isso é individual por tarefa,

**Renan Santos:** Entendi.

**Aurelio Saraiva:** tá? É assim, lá na Zorro pode ter uma regra lá que eu pego cinco tarefas,

  
  

### **00:38:44**

  

**Renan Santos:** Tá.

**Aurelio Saraiva:** né, de de uma única lap e assuma para uma única pessoa, mas ainda assim são cada uma delas tem uma marcação individual,

**Renan Santos:** Tá.

**Aurelio Saraiva:** tá? Eh, no caso do comercial, né, a gente tem uma pessoa comercial paraa láp inteira, né, que assume o controle de ponta a ponta. Claro, pode mudar, né, com com o tempo, mas eu sempre tem uma pessoa eh atendendo eh aquela pessoa, tá?

**Renan Santos:** Sim,

**Aurelio Saraiva:** Só que aí é o comercial acaba entrando no mesmo modelo que o que o agente,

**Renan Santos:** sim.

**Aurelio Saraiva:** né? Ou é um agente ou é uma um humano atendendo, né? Um ou outra tem que ligar e desligar esse fluxo, né?

**Renan Santos:** Pô,

**Aurelio Saraiva:** Não sei

**Renan Santos:** então acho que quando a gente for planejar ali a parte comercial já vale pensar numa estrutura final mesmo para para isso.

**Aurelio Saraiva:** que

**Renan Santos:** Daí não precisa usar o additional day, não.

**Aurelio Saraiva:** isso é que a gente não a gente não tem modelo de item de carterização dentro do da lo application, tá? Não existe esse

**Renan Santos:** É, mas mas é que eu entendo que o que você tem que fazer é ter um responsável ali,

  
  

### **00:39:37**

  

**Aurelio Saraiva:** conceito.

**Renan Santos:** né, tipo um assign de alguém ali na lap.

**Aurelio Saraiva:** Isso é que não precisa essa informação tá na Zorro, né? Essa informação acaba tando na Zorro por enquanto. A gente não colocou ali ainda. Eh, talvez tenha que pensar, tá? Mas eh, mas a gente pode falar depois, tá? também sobre

**Renan Santos:** Pronto.

**Beatriz Sanches Da Silva:** Pô, eh,

**Aurelio Saraiva:** isso.

**Renan Santos:** Eu

**Beatriz Sanches Da Silva:** só um ponto aqui que um dos motivos da gente ir até a oferta também era por conta das questões do OTP que não tinham sido resolvidas. Então, quando a gente fala de ir até pagos, a gente não pode perder isso de vista de que isso faz parte do processo até a documentação, não é simplesmente só pegar a oferta e já ir paraa documentação.

**Aurelio Saraiva:** Nossa\!

**Renan Santos:** resolveria o TP do jeito.

**Ronaldo Dias:** Acho que dá para só pedir pro cliente acessar o site fazer.

**Renan Santos:** Muito fácil, né?

**Ronaldo Dias:** Acho que é isso que você tá sugerindo,

**Renan Santos:** Não, eu ia pular ele, cara.

**Ronaldo Dias:** né?

**Renan Santos:** A gente tá falando que o cliente no WhatsApp ali,

  
  

### **00:40:35**

  

**Aurelio Saraiva:** อือ

**Renan Santos:** tipo, validação do telefone e daria para fazer ali já confirmar que a gente sabe, sabe? Seria não fazer validação de meio mesmo. Mas aí eu não sei, Aurélio, que tem um pouco mais de contexto do histórico ali da gente colocar o TP, né? Porque por que que eu falo isso? Hoje a gente só tá validando e-mail no ATP e a nossa comunicação principal é por telefone para tanto para comunicação WhatsApp quanto para mandar o SMS lá com o link da contrato. Então hoje eh inclusive o contrato só vai por SMS, acho que não vai por e-mail paraa assinatura, né? Eh, então o telefone importa, vamos dizer assim, é mais importante hoje pra gente, se a pessoa já tá numa conversa com WhatsApp, acho que a questão é aquilo que que eu tinha falado da outra vez, cara. Você tem que só saber se a pessoa é dona daquela lápis mesmo. E você pegar o número dela, bater com a person que tá na lápis, você já confirma. Ah, eu não sei se a gente tem alguma questão de segurança para em relação a a aqueles telefone clonado, por exemplo, tipo de coisa. Acho que seria o único cenário que poderia acontecer ali,

**Aurelio Saraiva:** Uhum.

  
  

### **00:41:36**

  

**Renan Santos:** sabe? Mas validar o telefone quando você já tá conversando com a pessoa no WhatsApp não tem muito sentido.

**Aurelio Saraiva:** Tá. Eh,

**Renan Santos:** M.

**Aurelio Saraiva:** acho que assim, eh, o OTP tá, pra gente tá é irrelevante, tá? Assim, o OTP, gente, eh, só serve paraa gente validar que o a pessoa tem posse do e-mail ou o telefone, tá? Eh, no final do dia, tá? M. É claro, a gente precisa do ATP para confirmar isso, né? Eh, só que também a gente usa o mesmo método de OTP para autenticação, tá? Então, o que que a gente precisa? A gente precisa de autenticação. Não, não é OTP. OTP, né? Eh, eh, acaba sendo a mesma a mesma a mesma estrutura aí, ou seja, né? Eh, a gente usa, envia o código para ver se a pessoa tem posse, né? Mas também usa esse mesmo código para verificar a autenticação, tá? Eh, a gente precisa dos dois, no caso do WhatsApp, não.

  
  

### **00:42:33**

  

**Aurelio Saraiva:** Eh, se se eu posso usar o telefone ou posso usar o e-mail,

**Renan Santos:** M.

**Aurelio Saraiva:** qualquer um dos dois que a pessoa para fazer autenticação, tá claro? Eu posso eh melhorar o fluxo ali do tipo, ah, eu fiz autenticação por e-mail, mas a pessoa não tem o ATP do telefone. p\*\*\*, eu vou validar o o A OTP do telefone também, talvez se se eu quiser no fluxo, posso fazer isso aí, tá? pra gente aumentar a nossa nossa base de dados, mas no final do dia eu preciso de autenticação, tá? No caso do telefone ali, renasci, ele é o mesmo da pers mesmo da da autenticação. Eh, o problema não é validar se um bate com outro, tá? O ponto é, mesmo que você verifique que se bate a informação, o Alf não vai te dar um toquen.

**Renan Santos:** É que acho que a nem usa token de cliente, né?

**Aurelio Saraiva:** É, mas para bater em perto vai precisar do toque do cliente,

**Renan Santos:** Hoje

**Aurelio Saraiva:** você precisar mudar algumas coisas, tá? Então, eh, então assim,

**Renan Santos:** é que pega o toque do

**Aurelio Saraiva:** mais que você validou ali o telefone bate não bate, o Alf vai dizer para ti,

  
  

### **00:43:34**

  

**Renan Santos:** cliente,

**Aurelio Saraiva:** ó, é problema seu. Eu preciso do de um código ATP aqui para te devolver um token, tá?

**Renan Santos:** mas ah, acho que eu entendi o que você quis dizer, né? Tipo, eu vou, a IA poderia eh fazer como se fosse o processo de login. Ela falar: "Tep, mandei um token aí no teu e-mail, teu telefone SMS, preciso que você me retorne o token aqui." Eh, que é meio estranho. Eu ficaria com receio de fazer isso e passar um token que eu recebi, mas enfim, queras empresas, tá? Tá, tá lá o chequezinho, acreditas? Fechou? Eh, e com esse token, a própria IA pegaria o token para fazer a validação e e teria o o autenticação do cliente, né?

**Aurelio Saraiva:** Sim.

**Renan Santos:** para poder fazer por

**Aurelio Saraiva:** Aí com esse token ela bate, é o que a gente faz hoje no BFF, né? Tipo, a gente pega esse token, bate no né, e agora ele me devolve um me devolve um token do cliente,

**Renan Santos:** ele.

**Aurelio Saraiva:** tá? Aí eu consigo usar esse token, né, para escrever, né, nos ecossistemas ou fazer as ações e nome do cliente, tá?

  
  

### **00:44:37**

  

**Aurelio Saraiva:** Eh, mas esse processo assim, eh, eu acho que não vale a pena a gente fazer nada com relação a isso ainda, tá, Renan? Nem deck. Eh, isso tá com Zanon, tá? Tá com time de communication. Eles estão trabalhando numa solução aí para vários canais de uma vez só no Alfre, tá? Então, qualquer esforço que a gente tiver fazendo aqui nesse lado, eu acho que é Eh,

**Ronaldo Dias:** Yeah.

**Aurelio Saraiva:** tem que ser sincronizado com eles porque pode ser duplicado, tá?

**Beatriz Sanches Da Silva:** O meu ponto aqui é só que tecnicamente esse step vai continuar aberto, né? E e é igual você falou sobre o ALF. Então, pra gente falar de pasta completa, eu tenho que falar que o cliente vai me mandar documentação no WhatsApp e eu vou precisar colocar isso no sistema, bem como também informação de Pix, patrimônio e afins. E se isso for impeditivo para que a gente consiga atualizar isso no no backend, eh isso não pode ser se a gente de fato não for olhar para OTP agora. e também a questão do step aberto. O, considerando todos os steps abertos, o step de ATP ele vai continuar aberto mesmo aí avançando para documento, dados complementares aí só para

  
  

### **00:45:48**

  

**Renan Santos:** Não tem, não tem repetitivo, tá? Só para ter responder ali.

**Beatriz Sanches Da Silva:** levantar.

**Renan Santos:** O você consegue concluir step e a step não valida se o que quer que ela tenha que fazer foi feito.

**Beatriz Sanches Da Silva:** Uhum.

**Renan Santos:** Você pode concluir step de ATP mesmo não fazendo o processo de

**Beatriz Sanches Da Silva:** Ah, beleza.

**Renan Santos:** ATP.

**Aurelio Saraiva:** É, mas assim, então algumas coisas você consegue porque não tem uma camada, não foi colocada ainda, tá? Mas o ponto é que é o seguinte, eh eh vocês conseguem mandar o documento hoje sem a validação do ALF, tá? Só que a gente vai colocar a avaliação do ALF e isso vai quebrar, tá? Eh, a gente precisa garantir que a a as informações que o cliente mande sempre venham assinadas pelo cliente, tá? Eh, OK. Assim, daria para começar a fazer um teste paraa semana que vem? Daria fazer tranquilamente, tá? Eh, só que tem que dar uma consideração que simplesmente pode quebrar de um dia para outro porque a gente vai habilitar validações aí, né, adicionais para garantir a a segurança em algum momento, né?

  
  

### **00:46:50**

  

**Aurelio Saraiva:** Claro, depois a gente pode comunicar, mas a gente precisa alinhar para fazer os ajustes, tá? Mas em algum momento vai ter que ter a validação de qualquer jeito,

**Guilherme Dekker:** Tá? Então a autenticação ela hoje não é blocker,

**Aurelio Saraiva:** tá?

**Guilherme Dekker:** mas deveria ser blocker ou pode ser que em algum momento suba essa autenticação aí que vai ser blocker e aí

**Aurelio Saraiva:** Lebo block, tá?

**Guilherme Dekker:** resolução,

**Aurelio Saraiva:** Block parece um Gon blocker. Tá, Dekker.

**Guilherme Dekker:** mexer no Pix em sei lá botar lá o Pix que o cliente recebe implica mexer em

**Aurelio Saraiva:** Não, esse tá direto na lap,

**Guilherme Dekker:** person.

**Aurelio Saraiva:** tá? Então esse não precisa.

**Renan Santos:** Mas o person V1 você disse também

**Aurelio Saraiva:** Ah,

**Renan Santos:** porque a gente imputa em V1,

**Aurelio Saraiva:** não. Parece parou o

**Renan Santos:** né? É, mas a gente imputa os dados em V1,

**Aurelio Saraiva:** V2.

**Renan Santos:** se eu não me engano, que é o só seria o patrimônio, na verdade, a única alteração direta com persono de patrimônio ali.

  
  

### **00:47:32**

  

**Marcelo Rodrigues (Marcelinho):** V1.

**Renan Santos:** Mas é V1 eu não teria para agora não tem problema.

**Aurelio Saraiva:** Ah,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Aurelio Saraiva:** se for V1 aceita. Isso.

**Guilherme Dekker:** Так.

**Renan Santos:** Mas isso,

**Aurelio Saraiva:** Mas da hora que migar para P2 aí ent vai que vai assim vai quebrar encascata quem tiver com usando,

**Renan Santos:** exato, mas pode passar também só.

**Aurelio Saraiva:** né?

**Renan Santos:** E aí

**Ronaldo Dias:** Eh, é, eu só ia comentar aqui pensando o curto prazo,

**Renan Santos:** são

**Ronaldo Dias:** então, né, que a gente poderia ter. Eu acho que ainda que possa mudar, né, da gente ter uma questão de autenticação ão para resolver.

**Aurelio Saraiva:** Угуm.

**Ronaldo Dias:** Eu acho que o colocar no ar e o aprendizado que isso nos traz, eu acho que vale colocar no ar sabendo que tem coisa para frente para ser revista relacionado à autenticação. Então acho que é válido. O ponto do ATP eu talvez eu não eu não acho que é um problema por ser só para agora, tá? Eh, por quê? A gente vai ter que pedir pro usuário acessar o site para fazer biometria, não tem como fugir. E eu iria numa linha do fazer biometria, joga ele pro site para para ele acessar, se ele cair hoje no site da forma como tá, ele vai passar pelo OTP.

  
  

### **00:48:36**

  

**Ronaldo Dias:** A gente vai pedir o OTP para ele antes da biometria. Então, o OTP meio que se resolve junto com direcionar ele pro site,

**Aurelio Saraiva:** M.

**Ronaldo Dias:** mas não resolve autenticação. É só para não ter o o step travado ali da LAP, sabe? Talvez a gente não precisa se preocupar necessariamente com eh resolver o ATP no agente. Agora só jogando pro site em conjunto ali com a biometria. Eu acho que já

**Aurelio Saraiva:** Tá, deixa só rapidinho reagir,

**Ronaldo Dias:** funcionaria.

**Aurelio Saraiva:** ô Ren eh hoje tá hoje tá assim, tá, Ronaldo, mas assim eh no mundo ideal aqui, tá, de evolução, a gente deveria ir para um caminho que assim Se eu tenho que fazer biometria, eu mando o link pro cliente fazer biometria e ele já cai direto na biometria sem autenticação, tá? É um link, digamos assim, autenticado, ele cai,

**Ronaldo Dias:** lugar.

**Aurelio Saraiva:** faz a biometria e segue o canal no WhatsApp novamente, tá? É como se tivesse abrindo, talvez um popupzinho, às vezes direto no WhatsApp ali, faz o processo e finaliza e avança. Mesma coisa também, se eu tiver que fazer documentoscopia, né, via web e não quiser fazer via WhatsApp,

  
  

### **00:49:35**

  

**Renan Santos:** M.

**Aurelio Saraiva:** né, mesma coisa, né, o linkicado, faço o processo, né, e e devolvo ele, tá? Mas assim, a gente pede o ATP hoje por causa do fluxo que a gente tem,

**Ronaldo Dias:** a jornada como ela tá,

**Aurelio Saraiva:** mas eh se eu tiver que fazer direcionar o cliente para web,

**Ronaldo Dias:** né? É

**Aurelio Saraiva:** né,

**Ronaldo Dias:** pro

**Aurelio Saraiva:** eu tenho que reduzir o máximo de flexão, jogar direto para pra opção para ele concluir e voltar pro canal que ele tava, né? Talvez.

**Ronaldo Dias:** fluxo do garantidor, a gente vai ser obrigado a ter esse esse tipo de jornada, porque a gente não vai sair criando autenticação para todo mundo que tá envolvido na operação,

**Aurelio Saraiva:** É, não, isso é isso.

**Ronaldo Dias:** né?

**Aurelio Saraiva:** O garantidor é um caso ehótico.

**Ronaldo Dias:** Vai nos forçar a a muitas mudanças.

**Renan Santos:** Eh, eu só ia comentar que, ok, a gente segui com o teste assim, só que era bom saber isso aí, Aurélio, que você comentou de que eles estão fazendo lá e vai travar, porque se a gente começa, planeja tudo aqui, semana que vem trava, não pode, a gente vai meio que vai perder o esforço, sabe?

  
  

### **00:50:31**

  

**Renan Santos:** Não sei se é algo para curto prazo ou médio prazo, mas é legal a gente saber mais ou menos quando que vai passar a não poder fazer sem autenticar, não poder fazer nada sem autenticação pra gente poder até se planejar aqui, porque se atrasa um pouquinho, a gente talvez ule isso e já vai pro caminho certo,

**Aurelio Saraiva:** É,

**Renan Santos:** sabe?

**Aurelio Saraiva:** essa questão de autentical não é tá com vocês, tá? Renan assim, eh,

**Renan Santos:** Mas eu entendi que é uma dependência lá que o Zannon tá puxando com o time de communication,

**Aurelio Saraiva:** que que não não assim não.

**Renan Santos:** né?

**Aurelio Saraiva:** Beleza?

**Renan Santos:** Mais ampla.

**Aurelio Saraiva:** Assim, não, o Zanon tá fazendo a dependência de fazer eh eh fazer com que o canal de agente ou canais de chat, tá, consigo fazer autenticação independente do canal, tá? Seja WhatsApp, chat, Twitter ou qualquer coisa do gênero aí, tá? Eh,

**Renan Santos:** Так.

**Aurelio Saraiva:** ele tá fazendo o suporte para como isso vai ser usado no nosso sistema depende da gente. Então, quem vai quem vai habilitar o bloqueio, isso tá com com component, tá?

  
  

### **00:51:23**

  

**Aurelio Saraiva:** Ou seja, eh, tem o serviço de treste na hora que tá recebendo documentação, quem bloqueia é o serviço de trust, ou seja,

**Renan Santos:** Ah,

**Aurelio Saraiva:** tá dentro do corponent.

**Renan Santos:** entendi.

**Aurelio Saraiva:** Ah,

**Renan Santos:** Tem controle

**Aurelio Saraiva:** temos que mudar de V1 para V2 de perso.

**Renan Santos:** aí,

**Aurelio Saraiva:** Cara, isso tá com corponente. Vocês é que vão ter o controle disso aí a hora que tá habilitar isso ou não.

**Renan Santos:** tá?

**Aurelio Saraiva:** Mudar também outros componentes que precisam aí de de autenticação, tá? Com os componentes core component também, tá? Então, eh, é um, é uma evolução que o time de Corcom Compon tem que fazer a nível de segurança da da proposta. Então, eh, o planejamento depois vai ficar com vocês, notificar quem quem for impactado,

**Renan Santos:** Boa.

**Aurelio Saraiva:** né?

**Renan Santos:** Mas aí pensando assim que vamos dizer que não é o interesse nosso agora, porque eu não quero, porque eu tô testando apanhar. É quem que alguém vai chegar uma hora e forçar e falar todo mundo tal data. Alguém pode ser Laurélio talvez, mas tal data todo mundo vai ter que tá certo.

  
  

### **00:52:19**

  

**Renan Santos:** Isso pode acontecer em sei lá alguns

**Aurelio Saraiva:** pode acontecer, tá?

**Renan Santos:** meses.

**Aurelio Saraiva:** Aí vai ser provavelmente eu, o Zannon aí e o time de segurança, eh,

**Renan Santos:** Beleza.

**Aurelio Saraiva:** falando que olha, até o final do ano para se adequar

**Renan Santos:** Tá beleza.

**Guilherme Dekker:** Ele tá esperando você implementar, ô Renan, para te forçar a se adequar ao

**Renan Santos:** Aham.

**Aurelio Saraiva:** também.

**Renan Santos:** Hora que tiver,

**Aurelio Saraiva:** Também é assim,

**Renan Santos:** a hora que tiver pronto deve começar

**Aurelio Saraiva:** não dá não dá não dá não dá pra gente cobrar um negócio quando as coisas não funcionam,

**Renan Santos:** mensagem.

**Guilherme Dekker:** negócio.

**Aurelio Saraiva:** né?

**Renan Santos:** Boa, boa. Então, resumo da ópera, dá pra gente seguir com o teste aqui da

**Aurelio Saraiva:** Dá para ser ninguém vai ser pego surpresa,

**Renan Santos:** integrando.

**Aurelio Saraiva:** tá?

**Guilherme Dekker:** Sim,

**Renan Santos:** Beleza.

**Guilherme Dekker:** mas resumo da ópera também alguém tipo tem que tá pensando já e como é que resolve essa parada, porque uma hora vai dar

**Renan Santos:** É, eu colocaria dependência lá em communication.

**Guilherme Dekker:** ruim.

  
  

### **00:53:08**

  

**Renan Santos:** Para mim tem que ser um geral de autenticação do cliente para qualquer IA. Não deveria ser IA do Decker fazer. Daí lá no backofia vai fazer daí deveria ser um geral. Se se tiver um backlog de alguém para isso mesmo, tá?

**Guilherme Dekker:** Concordo. Vou dar letra para vocês que, cara, todo mundo disputa backlog de communication,

**Renan Santos:** Confirmando.

**Guilherme Dekker:** então tipo, vocês vão perder a meta se não tiver bem estabelecido lá no backlog de communication, sabe? Tipo, né? Eu ficaria bem bem próximo ali para ver se vai rolar mesmo,

**Renan Santos:** Tá,

**Guilherme Dekker:** sabe?

**Renan Santos:** mas no pior dos casos a gente poderia implementar aqui, né? Até tirar essa dúvida, o ATP autentica também, né? Se eu fizer uma confirmação de ATP, ele também retorna o token usar ou eles não retornam

**Aurelio Saraiva:** Sim, os dois. É, é que tá, é que a gente acaba confundindo chamaturo de JTP,

**Renan Santos:** Вот.

**Aurelio Saraiva:** tá? Eh, mas aí no final é eh, na verdade Eu eu uso eu uso ATP para confirmar que o telefone existe, que a pessoa tem posse, mas também uso ele para autenticação.

  
  

### **00:54:05**

  

**Aurelio Saraiva:** Só que de e só se o cliente volta daqui uma semana, ele já fez o ATP. Na verdade, eu tô usando para fazer autenticação,

**Renan Santos:** Solta

**Aurelio Saraiva:** não tô usando para validar os dados.

**Renan Santos:** indicação

**Aurelio Saraiva:** E aí é eh não necessariamente eu preciso pedir telefone, e-mail, né? Se eu já eu posso pedir qualquer um dos dois.

**Renan Santos:** boa. É porque daí talvez, né, que se for necessário Comunication não tiver uma solução, a gente implementa o ATP pela IA e autentica com o próprio TP. Só que daí tem que ser, imagino, é um problema até pra gente pensar porque teria que ser antes da oferta, teria que fazer a primeira coisa, né? Porque até a oferta daí seria autenticado, mas acho que é básico daí para quem modifica alguma coisa pelo

**Guilherme Dekker:** Tá bom.

**Renan Santos:** WhatsApp.

**Guilherme Dekker:** Eu eu só queria fazer um s cheque que só para ver se tá todo mundo na mesma página. Então, time de AI Factory aqui na nova arquitetura. a gente vai evoluir até pasta para fazer o agente evoluir até pasta, se integrar com as coisas que faltam, com esse conceito de pasta. E vocês estão trabalhando para que o backoffice tenha todas as funções que faltam, certo?

  
  

### **00:55:03**

  

**Guilherme Dekker:** Só só para ver se vocês estão fazendo mesmo. Tem essa questão da autenticação em aberto que uma hora vai precisar ser resolvida. A gente entendeu que não é blocker, mas uma hora vai precisar ser resolvida. E essa questão, outra questão que eu acho que tem aberto, que a gente pode ter num outro papo desenhar em conjunto, é essa questão do transbordo. Eu acho que vale desenhar, a gente pode fazer a quatro mãos aqui. Vocês enxergam dessa mesma forma?

**Renan Santos:** É isso.

**Guilherme Dekker:** Legal.

**Isabella Sakis:** Eu lembrei de um de um detalhe, uma tradha aberto algumas semanas atrás perguntando sobre validações de documentos. E aí o Marcelinho acho que entrou e respondeu nessa tradita, não lembro em qual projeto que é, para que a gente consiga fazer o upload, mandar lá para para page documents e rodar documentoscopia direto. Eh, e aí, Marcelinho, a última mensagem sua tinha sido se a gente conseguiria absorver essa mudança. Então, o ideal então é que a gente continue, se a gente, eu vou avaliar porque agora o Hideki tá de férias, o que que é que tem que ser feito melhor, mas se a gente conseguir o que a gente faça e daí você apoia nos testes. Isa.

  
  

### **00:56:19**

  

**Marcelo Rodrigues (Marcelinho):** Isso é o que acontece. O canal hoje que a gente tem é só paraa web, né? Então a interface web que a gente chama lá o idgate deles, carrega e tem toda a experiência de documentoscopia. Então a gente não chama nativamente nenhuma IPI fora disso, só a intenção para fazer o documento e conduzir pelo front end. Aí essa daí seria uma nova implementação pra gente conseguir fazer esse upload lá,

**Isabella Sakis:** Угу.

**Marcelo Rodrigues (Marcelinho):** né? Agora não tenho certeza como esse fluxo,

**Renan Santos:** Mas acho que eu acho que não precisa,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** Marcelinho, porque se eu criar intenção, a o que a interface, o que ela faz na prática lá é fazer a coleta de documento upload, que eu entendi que vem para document. Então a gente pega ali de document, a questão é irá fazer esse processo que a tela faz, né? consegue associar. Então eu tenho intenção, eu tenho que subir um documento e de alguma forma associar com essa intenção de de documentos que a gente fez, que eu não sei como é feito hoje.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Isabella Sakis:** Hum.

**Renan Santos:** E e aí é conclusão do step, ele pode concluir step lá a e acionar step,

  
  

### **00:57:09**

  

**Isabella Sakis:** Eu acho que o Hideki simulou esse

**Renan Santos:** eu crustador aciona step seguinte, sabe?

**Isabella Sakis:** passo a passo. Ele foi fazendo manualmente, daí ele viu que foi barrado em algum momento na validação, deu error. Aí o Luiz Moraes que aí fez uma análise e viu o que que precisava ser feito para conseguir

**Renan Santos:** Ah,

**Isabella Sakis:** passar.

**Renan Santos:** se mas se for modificação, o Luiz ele é de Trust, ele que é o time responsável pelo componente lá. Talvez seja uma modificação em Trust mesmo, tá? Aí a gente pode analisar com Luiz.

**Isabella Sakis:** É em auto Ah.

**Marcelo Rodrigues (Marcelinho):** Não. Então é que que acontece? Eh, agora eu lembrei desse ponto. Em autoecutilas lá tem uma validação lá que é feita, ele espera um identificador específico. Aí é uma alteração mesmo aqui da no sistema para não atrapalhar aí a coisa e deixar a validação acontecer, fluir. É que tá dando erro mesmo, que essa opção não tem, né? Quando tá lá. É, então esse aí é do nosso lado.

**Renan Santos:** Entendi.

  
  

### **00:58:05**

  

**Marcelo Rodrigues (Marcelinho):** Esse aí acho que a gente pode puxar aqui.

**Renan Santos:** Tá aí uso não proposal para oferta,

**Marcelo Rodrigues (Marcelinho):** É

**Renan Santos:** mas eles usariam a teste lows então para fazer essa fonte de ou a IA vai direto

**Marcelo Rodrigues (Marcelinho):** aqui.

**Renan Santos:** pra Trust, por exemplo, a T la bate em Trust para gerar a invenção.

**Marcelo Rodrigues (Marcelinho):** Intenção.

**Renan Santos:** A IA bateria em trust ou a Era usaria algum end point de auto?

**Marcelo Rodrigues (Marcelinho):** Isso

**Renan Santos:** Porque se ela for usar act não tem de point hoje para nada praticamente, eu

**Marcelo Rodrigues (Marcelinho):** não é trust. Mas aquele ponto que eu falei da comunicação é isso que precisa alterar do lado de Air Factory.

**Renan Santos:** acho.

**Marcelo Rodrigues (Marcelinho):** Acho que é só esse ponto que precisa alterar em Air Factory. Mas acho que é o que até o RDEC já tinha olhado, né, que aí só esbarrou, acabou esbarrando na segunda parte que é a validação do nosso lado que deu problema, mas eu entendi que ele fez essa parte pilotinha esquecido desse detalhe.

**Renan Santos:** Ah, o que deu problema foi o validation lá do

**Marcelo Rodrigues (Marcelinho):** Isso o validation que acontece depois.

**Renan Santos:** Autons.

**Marcelo Rodrigues (Marcelinho):** Esse aí a gente consegue alterar

  
  

### **00:58:57**

  

**Renan Santos:** É, esse é um problema legal, né?

**Isabella Sakis:** Ab.

**Marcelo Rodrigues (Marcelinho):** aqui,

**Isabella Sakis:** Yeah.

**Renan Santos:** Porque o Auto Lons eventualmente vai reagir a alguns algumas alterações que a gente faz ali, né? Somente os automáticos.

**Marcelo Rodrigues (Marcelinho):** e deve reagir, tá certo?

**Renan Santos:** Tá certo?

**Marcelo Rodrigues (Marcelinho):** Ele vai continuar reagindo mesmo quando é o WhatsApp.

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** Ele vai fazer essa validação. Só que aí como tem esse canal novo, ele tem uma característica diferente. Só que isso aqui vai,

**Renan Santos:** Beleza.

**Marcelo Rodrigues (Marcelinho):** a gente vai ter que combinar com o time de motores, porque motores também, ah, vamos abrir aqui a torneira, vocês precisam segurar aí na política de contrato, entendeu? Vocês estão validando na política contrato, então é esse tipo de alinhamento que a gente vai ter que ter aqui.

**Renan Santos:** É, mas eu eh enfim, eu não entendi muito bem o erro, mas enfim, acho que você já entendeu. Se for alteração nossa, a gente faz aí o que for precisar.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Eh, e aí talvez tenha um problema parecido com os outros documentos,

  
  

### **00:59:35**

  

**Marcelo Rodrigues (Marcelinho):** Sim.

**Renan Santos:** mas acho que não. Deve ser algo específico de documentos. Você perguntou do link, acho que vale marcar o Luiz lá para confirmar, tá? Também na na ele tá no canal de vocês lá, né? com a gente. Pergunta para ele se existe hoje o link, se o link de geometria que já existe dá para continuar usando, que acho que é uma dúvida ali que você que você levantou e eu não tenho certeza se dá para usar o mesmo com a mesma com o mesmo processo.

**Marcelo Rodrigues (Marcelinho):** Ah.

**Isabella Sakis:** Ah.

**Renan Santos:** Yeah. de abrir, eu acho que a PI é a mesma, provavelmente dá. É só o front que mudou lá,

**Aurelio Saraiva:** Что?

**Renan Santos:** que eles internalizaram o front no num projeto de widget que a gente tem, que é do da arquitetura nova.

**Isabella Sakis:** Hum.

**Renan Santos:** Eh, mas acho que o link ainda funciona, a integração lá normal do

**Isabella Sakis:** Tá.

**Renan Santos:** PI.

**Isabella Sakis:** Se eu vou li dar em stage e funcionar também,

**Renan Santos:** Aí você decide.

**Isabella Sakis:** né?

**Renan Santos:** Acho que eu eu perguntaria,

**Isabella Sakis:** Tá bom.

**Renan Santos:** é mais rápido,

**Isabella Sakis:** Uhum.

  
  

### **01:00:22**

  

**Isabella Sakis:** Tá bom.

**Renan Santos:** mas dá para testar também.

**Isabella Sakis:** Tá. Eu só lembrei dessa questão dos documentos, porque daí pensei que era, a gente tava fazendo uma análise de quais itens precisa fazer em cada time, né? Aí se vocês absorvem essa aí também, a gente faz o nosso lado.

**Renan Santos:** Isso. O que tiver de alteração no Lons ali,

**Isabella Sakis:** Que precisa.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** vocês não conseguirem fazer, a gente consegue puxar aqui, a gente

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Isabella Sakis:** Tá bom,

**Renan Santos:** combina.

**Isabella Sakis:** valeu.

**Marcelo Rodrigues (Marcelinho):** Te mandei a trad aí, Renan. Eh, é que o ponto lá é que a gente, eles não têm etapa, etapa de ingestão de documento, é uma etapa lá só de upload, sabe? aquele processo lá de ingestion e aí dá erro por causa disso porque não tem esse inestion ali.

**Renan Santos:** eles lá e ácidos.

**Marcelo Rodrigues (Marcelinho):** Isso pela IA não tem esse processo.

**Renan Santos:** Ah, então mas ela ela teria que passar a ter, acho que esse é o ponto. Ela teria que fazer ingestão quando iniciar a etapa. Isso não tem step daí, né?

  
  

### **01:01:12**

  

**Renan Santos:** Não tem uma step que faz porque é o front que faz, tá? O front faz na tela, quando o cliente cai na tela de documentoscopia ou na tela anterior, não lembro agora, a gente faz a injeção na hora. Então é o front que tá lidando com isso. O WhatsApp teria que fazer essa é bater no point e pegar um ID lá, esse ID que você usa. Esse vocês teriam que fazer na própria A. Por isso que acho que por isso que deu erro, mas aí não tem ajuste em autoex lons. Se vocês fizerem essa etapa antes, o autoex la lon vai conseguir reagir. Eu acho. Só tem que ver a questão da associação, que eu não sei bem ali como é que ele associa o documento, tá? Quando não passa pela interface.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Mas é,

**Marcelo Rodrigues (Marcelinho):** não cheguei para para analisar isso daí como que funciona.

**Renan Santos:** mas se tiver como fazer depois também opção,

**Marcelo Rodrigues (Marcelinho):** Pou.

**Isabella Sakis:** Eu também não tenho certeza de todos os detalhes,

**Renan Santos:** tá?

**Isabella Sakis:** mas eu acho que ele fez a ingestão no teste dele, tá? Olhando por cima assim dá para olhar melhor depois.

**Marcelo Rodrigues (Marcelinho):** É,

  
  

### **01:02:01**

  

**Renan Santos:** Tá.

**Marcelo Rodrigues (Marcelinho):** talvez é só o código que foi usado, porque a IPI tá dando um get lá tentando achar esse ID e não tá vindo. Então, talvez só um detalhe de qual ID foi usado, se foi da Lap, como foi,

**Renan Santos:** A gente não guarda na lap,

**Marcelo Rodrigues (Marcelinho):** a gente pode validar.

**Renan Santos:** né, Marcelinho? O ID documento.

**Marcelo Rodrigues (Marcelinho):** Pelo que eu lembro,

**Renan Santos:** Eu acho que é trust que você bate com a lap.

**Marcelo Rodrigues (Marcelinho):** não é interest

**Renan Santos:** É, então, provavelmente ele não achou lá um documento para aquela lap.

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** Esse foi o erro dele.

**Marcelo Rodrigues (Marcelinho):** Externa.

**Renan Santos:** Aí o que associa é a ingestão.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Você faz a ingestão com a lapí ele retorna o ID. Não sei se a gente usa o ID para alguma coisa ali quando faz o a a acabei de falar o nome, já esqueci, a intenção, né? Quando você faz a intenção, você meio que tá mandando a lá porque ele cria uma intenção lá, uma estrutura para pro para documento. Aí na hora do upload que eu não sei como é feito, tá?

  
  

### **01:02:48**

  

**Renan Santos:** Como é que você associa o documento com aquela intenção, isso eu não sei como é que é feito. É lado strh, né? Tem que confirmar. Talvez seja isso que faltou, tá? o upload do documento. Não, não. Eh, ele tem que ter alguma associação esse doc lá com a com a caria de nome, esqueci de novo. A intenção lá com a intenção que foi gerada e aí na validação ele já tem essa esse anexo. Pode ser isso, não ter

**Isabella Sakis:** Tá

**Renan Santos:** certeza.

**Isabella Sakis:** beleza.

**Marcelo Rodrigues (Marcelinho):** Eh, aí então como que a gente faz? Você vai chegar, vai olhar esse ponto ou se quiser a gente pode fazer uma conversa aí pra gente ver isso aí?

**Isabella Sakis:** Tá. Eu acho que dá para eu replicar, validar ali se não tem mesmo, se é mesmo, tem que fazer alteração. Aí eu te mando para adicionar no backlog de vocês aí.

**Marcelo Rodrigues (Marcelinho):** Ah, beleza. Uhum.

**Renan Santos:** ou no aberto aí também sempre que quiser.

**Isabella Sakis:** Dá pro Claudinho.

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** Isso aí.

**Beatriz Sanches Da Silva:** Fechou, galera. Então, os próximos passos são aqueles que o Decker disse. Eu acredito que aqui do nosso lado a gente ainda vai ter que fazer algumas spikes, né, Isa, para conseguir ter um uma visão melhor ou a gente já tem tudo para dar uma

**Marcelo Rodrigues (Marcelinho):** Угу.

**Beatriz Sanches Da Silva:** previsão.

**Isabella Sakis:** É, temos quase tudo. Falta acho que essas validações pontuais assim.

**Beatriz Sanches Da Silva:** Boa e aí a gente atualiza vocês lá no canal, tá bom?

**Renan Santos:** Beleza.

**Ronaldo Dias:** Boa.

**Beatriz Sanches Da Silva:** Feixou, pessoal.

**Renan Santos:** Consigo.

**Ronaldo Dias:** Valeu,

**Beatriz Sanches Da Silva:** Muito obrigada.

**Ronaldo Dias:** Renan. Marcelinho, vocês consegu conseguir ficar um minutinho.

**Isabella Sakis:** Beleza.

**Ronaldo Dias:** Queria tirar uma dúvida de um lead aqui.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Vou só desligar o resumo para não atrapalhar tem. Se bem que o

  
  

### **A transcrição foi encerrada após 01:04:34**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr