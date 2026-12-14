# **ð Observações**  

 nov. 23, 2026

## **Creditas \<\> Payflow | Tech Workshop**

convidado <luke@payflow.es> [Shirlei Silva](mailto:shirlei.silva@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) <benoit@payflow.es> <sergi@payflow.es> <avinash@payflow.es> [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com)

Anexos [Creditas \<\> Payflow | Tech Workshop](https://calendar.google.com/calendar/event?eid=N2lzamZuMm5kZmNoMDRocGJyNGx1cmV1YWsgc2hpcmxlaS5zaWx2YUBjcmVkaXRhcy5jb20uYnI)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?usp=drive_web&tab=t.j43g2zz5j5c8) 

  
  

### **Resumo**

Reunião analisou arquitetura de software e expansão internacional, com foco na migração para microsserviços.  
  
**Arquitetura e infraestrutura de tecnologia**  
A infraestrutura em nuvem utiliza AWS com segurança avançada e automação via Terraform. A migração do sistema para microsserviços será concluída até o 2 trimestre de 2027.  
  
**Portfólio de produtos e pagamentos**  
O mecanismo de pagamentos processa mais de 500.000 transações mensais com alta confiabilidade. Inteligência artificial aumentou a produtividade da equipe de desenvolvimento em 50 por cento.  
  
**Expansão para novos mercados**  
A expansão internacional avalia mercados como Brasil e Colômbia aproveitando a infraestrutura técnica existente. Integrações exigem coordenação com múltiplos parceiros e softwares de folha de pagamento.

  
  

### **Próximas etapas**

  - \[The group\] Alinhar Cronograma: Alinhar o cronograma de expansão e desenvolvimento de produtos com os novos acionistas conforme o plano estratégico.
  - \[Avinash Sukhwani\] Agendar reunião de integração: Realizar uma chamada na quarta-feira para detalhar a estratégia de integração com softwares de folha de pagamento.

  
  

### **Detalhes**

**Visão Geral e Estrutura da Equipe de Produto e Engenharia**: Sergi Tomas apresentou o contexto operacional da Payflow como uma plataforma B2B2C que interage entre empregados, empresas e ecossistemas parceiros de folha de pagamento, processando mais de 565.000 pagamentos mensais e movimentando mais de 22 milhões de euros para mais de 1.000 clientes B2B e 665.000 usuários em quatro países. O departamento de produto e engenharia conta com 14 a 15 membros liderados por Sergi Tomas como CPO, com Aurelio Saraiva atuando como engineering manager responsável pelo squad de serviços e confiabilidade (Squad 1), um tech lead liderando o squad de integrações com mais de 60 softwares de folha de pagamento (Squad 2), e Luke Chettle atuando como engineering manager do squad responsável por novos produtos, escalabilidade e DevOps (Squad 3) ([00:06:00](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.rp4u1claxwk8)). Sergi Tomas destacou que a equipe mantém estabilidade sem nenhuma saída há mais de um ano, graças à cultura de trabalho implementada na empresa ([00:08:10](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.s5il4d4h5xeo)).

-----

**Portfólio de Produtos e Complexidade de Configuração**: O portfólio de produtos voltados aos colaboradores inclui o Payflow Earn Access para acesso salarial instantâneo ([00:08:10](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.s5il4d4h5xeo)), o Flexflow para benefícios flexíveis via cartões Mastercard, o Extra flow para pagamentos de bônus, e o Hubflow marketplace com serviços de parceiros, enquanto as empresas utilizam um painel de controle baseado em nuvem. Sergi Tomas explicou que a verdadeira complexidade operacional reside no trabalho de campo necessário para acomodar a heterogeneidade de clientes de 50 a 35.000 funcionários em setores variados dentro de uma única base de código ([00:09:38](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.3fgy8qz7tpeq)). Foram destacados diversos eixos de configuração do produto, como ciclos de pagamento mensais ou quinzenais, modelos de financiamento próprios ou titulizados, e critérios específicos de elegibilidade definidos pelas empresas ([00:11:22](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.xr2itvy9g56w)).

-----

**Arquitetura de Software e Migração para Microsserviços**: Sergi Tomas apresentou a arquitetura de software dividida em três camadas principais, iniciando pela camada voltada à internet que engloba aplicativo móvel, painel web administrativo, API pública e SFTP residual ([00:12:45](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.gmegnnm214nd)). A lógica de negócios migrou de uma abordagem monolítica inicial para microsserviços devido à complexidade do produto, englobando módulos como payment engine, flex engine, integration engine, communication engine, ledger engine e um core module final. A camada de dados utiliza PostgreSQL para 90% dos microsserviços, MySQL para o core module com previsão de substituição até o segundo trimestre de 2027 para completar 100% da migração para microsserviços, Redis para armazenamento em memória, RabbitMQ e SQS como brokers de mensagens, e AWS S3 para armazenamento de documentos ([00:14:38](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.7ke9zg37t6gj)). Em resposta a uma pergunta de Ana Lucia sobre o atendimento aos fluxos de trabalho de clientes e empregados, Sergi Tomas e Luke Chettle esclareceram que a gestão é atualmente realizada pelo core module, que está em processo de conversão para microsserviço ([00:17:02](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.x85mlzwzm9ea)).

-----

**Infraestrutura de Nuvem e Segurança**: Luke Chettle apresentou a infraestrutura baseada integralmente na AWS, utilizando ambientes separados para produção e pré-produção, com o AWS WAF atuando como firewall de entrada e servidores distribuídos em múltiplas zonas de disponibilidade dentro de uma VPC ([00:18:37](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.5m9cg4x7qowv)). A segurança conta com o provedor Calea para antivírus e monitoramento em servidores e laptops de colaboradores, enquanto o Terraform é utilizado como infraestrutura como código para versionamento e automação ([00:20:07](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.8hawayjf2hsb)). Os deploys são automatizados via GitHub e pipelines de CI/CD para produção com imagens Docker rodando em containers no ECS com autoscaling e balanceadores de carga, e as alterações de banco de dados são executadas exclusivamente por migrações de código ([00:21:26](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.diw9mmm0uw68)). O sistema emprega soluções de monitoramento, logs e alertas, além de controle rigoroso de autorização e acesso remoto via AWS SSO, políticas de privilégio mínimo e VPN ([00:22:57](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.6j36jzlf0q05)).

-----

**Ecossistema de Integrações e Casos de Uso**: Sergi Tomas destacou que o ecossistema de integrações agrupa-se em quatro categorias: softwares de folha de pagamento com mais de 60 sistemas, provedores de serviços de pagamento com mais de 10, veículo de securitização e provedores de comunicação com mais de 200 pontos de contato ([00:24:03](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.xzj5o57v2qmi)). O integration engine sincroniza dados bidirecionais de funcionários e transações, lidando com a alta heterogeneidade tecnológica do mercado e padrões rigorosos de segurança de dados pessoais ([00:27:43](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.vzlbasiwngl)). Para ilustrar a complexidade, Sergi Tomas detalhou o caso hipotético de um funcionário que se junta a uma empresa com determinado salário, realiza retiradas antecipadas, entra em licença médica com pausa automática de retiradas, retorna para usar o cartão de benefícios flexíveis e posteriormente é transferido para outra subsidiária com alteração de carga horária, exigindo o fechamento e reabertura de folhas de pagamento ([00:29:27](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.q2l2zn44gby9)).

-----

**Mecanismo de Pagamentos e Otimização de Custos**: O payment engine gerencia o acesso salarial sob demanda, garantindo disponibilidade superior a 99,8% e instantaneidade em mais de 99,3% das transações por meio de um algoritmo de roteamento inteligente que direciona os pagamentos com base no país, banco de destino e rail de pagamento ([00:31:15](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.ihyokzy7qdks)). Sergi Tomas apontou que esse ecossistema concorrente de parceiros permitiu reduzir os custos por pagamento na Europa em cerca de 80% nos últimos anos. O sistema lida com picos de mais de 200 pagamentos por minuto, aplicando failover automático e idempotência caso a API de um provedor caia, retornando ao provedor original com custos mais baixos assim que o serviço é recuperado ([00:33:05](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.bux34tscurg)).

-----

**Mecanismo de Benefícios Flexíveis e Regras de Negócio**: O flex engine gerencia o produto de benefícios flexíveis integrado à Mastercard, processando cerca de 2.100 transações mensais com uma janela de validação de 1,5 segundos que avalia critérios como status ativo do funcionário, país, conformidade do estabelecimento comercial e limites disponíveis baseados no salário e horas trabalhadas ([00:35:13](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.2tt3gjg20mym)). Aurelio Saraiva questionou sobre o tratamento de saldos disponíveis na saída de funcionários em diferentes países ([00:38:39](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.l73b7cpqhrul)), e Sergi Tomas esclareceu que o modelo padrão opera sob demanda e de forma proporcional ao período trabalhado, gerando relatórios automáticos de transações para o software de folha de pagamento no momento da inativação ([00:40:16](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.jf3vlrt50hmr)). Sergi Tomas acrescentou que para empresas com alta rotação, como a Five Guys, o sistema pode ser configurado no modo diário, enquanto em contextos como o Brasil mencionado por Aurelio Saraiva onde cartões mantêm saldo fixo mensal pós-rescisão, a plataforma permite ajustar a configuração para disponibilizar o valor integral no início do mês e deduzi-lo progressivamente na folha ([00:41:49](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.ba3crbw8e6xw)).

-----

**Ciclo de Desenvolvimento de Software e Uso de Inteligência Artificial**: O ciclo de desenvolvimento de software na Payflow parte de roadmaps de alto nível trimestrais alinhados no Notion, passando por discovery com PRDs e RFCs, quebra de tarefas no Linear, e desenvolvimento utilizando GitHub, TypeScript e cursor para revisão de código em pull requests ([00:43:27](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.o8ld87jv8ko1)). O processo de testes combina métodos manuais e automáticos, seguido por um processo de liberação de três portas que abrange validação técnica, QA técnico e revisão de produto, UX e UI ([00:45:57](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.rc6o2ogeh4cz)). Sergi Tomas destacou que a implementação de inteligência artificial na geração de documentação, auxílio ao desenvolvimento, revisão de código e criação de casos de teste gerou um aumento de 50% na saída de story points comparando o primeiro e o quarto trimestre ([00:48:11](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.f4k7rgm1v7qi)).

-----

**Cadência de Lançamentos e Roteiro de Produtos para os Próximos Anos**: Luke Chettle esclareceu que a frequência de lançamento varia conforme o escopo, levando de dois a três dias para tarefas menores e de duas a três semanas para recursos maiores, publicados de forma iterativa em produção ([00:50:10](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.q2m29hbci4le)). Sergi Tomas apresentou o roteiro de produtos para os próximos três anos, destacando os lançamentos de 2026 como a introdução do marketplace Hubflow, a expansão europeia para grandes empresas como o caso da Calon na França, e a introdução de cartões para o acesso salarial. Os planos futuros incluem a abertura de novos países para benefícios flexíveis como Colômbia e Peru, e a estruturação de playbooks para expansão em novos mercados como o Brasil ([00:51:53](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.3jzg23oplazy)).

-----

**Perspectivas Futuras e Aplicação de Inteligência Artificial para Usuários**: Em resposta a um questionamento de Ana Lucia sobre interações de inteligência artificial com o cliente final por meio de chat ou agentes pessoais, Sergi Tomas explicou que o uso de inteligência artificial voltada ao usuário final é testado primariamente no Hubflow marketplace com parceiros em áreas como educação e assessoria financeira, mantendo os produtos principais isolados devido a rigorosos requisitos de segurança ([00:53:58](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.4vly14enaqcu)). Sergi Tomas concluiu detalhando objetivos futuros como adaptar o produto para o modelo de autoatendimento para pequenas e médias empresas, eliminar custos de transação tornando-se provedor de serviços de pagamento, avaliar a entrada no México em 2027, e manter um plano de expansão conservador ajustável aos objetivos estratégicos e ao crescimento da equipe ([00:56:29](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.dn4rd5yxkvft)).

-----

**Estudos e Complexidade de Expansão para o Mercado do Brasil**: Aurelio Saraiva questionou se havia estudos, planos ou análises de complexidade realizados para a entrada no mercado brasileiro. Avinash Sukhwani respondeu que a empresa investigou diversos mercados, incluindo Equador, Brasil, México, França e Itália, acumulando experiência com mais de 1.000 clientes e diversos cenários possíveis. Para adicionar novos PSP, o trabalho exigiria cerca de duas a três semanas com apenas um engenheiro, tirando proveito do mecanismo de pagamento global construído internamente ([00:58:56](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.a3y8c3wnc943)). Sergi Tomas acrescentou que a abordagem seria comparável à aplicada na Colômbia, ressaltando que o Pix possui similaridades operacionais a nível de trilhos de pagamento. Aurelio Saraiva mencionou a estimativa de 120 dias para concretizar a primeira integração no Brasil ([01:00:41](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.vni9iospgqf4)), consolidando o entendimento de que a base técnica está estruturada ([00:58:56](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.a3y8c3wnc943)).

-----

**Processos de Integração e Execução Operacional**: Avinash Sukhwani explicou que as integrações com softwares de folha de pagamento dependem de possuir um cliente interessado em firmar parceria, o qual deve convencer o software de pagamento a disponibilizar a documentação necessária. A equipe já desenvolveu cerca de 60 tipos diferentes de integrações utilizando API, web services e SFTP ([01:00:41](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.vni9iospgqf4)). Embora o processo seja complexo para quem não possui bagagem no setor, Avinash Sukhwani pontuou que, para a estrutura atual que conta com mais de 900 clientes ativos e sete anos de atuação, trata-se de uma atividade rotineira, citando como exemplo a recente inclusão da Decathlon na França, concluída em duas ou três semanas ([01:02:25](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.usypr2mdxic6)).

-----

**Gestão de Projetos e Parcerias Comerciais na Integração**: Avinash Sukhwani destacou que um dos maiores desafios reside na gestão de projetos, exigindo a coordenação simultânea de aproximadamente cinco partes distintas, tais como o cliente, o representante do software do cliente e a equipe de engenharia, agravado pela ausência de documentação formal além da programação. Sergi Tomas complementou que a parceria comercial e de desenvolvedores, amparada por diretrizes de atuação estruturadas, é de suma importância para fazer o processo funcionar para além da vertente puramente técnica. A conclusão enfatizou que o êxito operacional depende fortemente da articulação entre múltiplos intervenientes e do alinhamento comercial ([01:02:25](https://docs.google.com/document/d/1ua8IBCbERzBq_FP38EC0xe0WXnpZy89NznLKVguRfWI/edit?ouid=108913238464406425154#heading=h.usypr2mdxic6)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=zNgLU2zwpoBN2NKelKrCDxIXOAIIigIgABgDCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 23, 2026

## **Creditas \<\> Payflow | Tech Workshop - Transcrição**

### **00:00:01**

  

**Sergi Tomas:** Hello.

**Aurelio Saraiva:** Ah\!

**Sergi Tomas:** How are you? A ni me

**Aurelio Saraiva:** Ah\! Eles são espanhol ser a espalhol

**Sergi Tomas:** in English?

**Aurelio Saraiva:** espanhol. Sério? Eu eh eu vio para em bal.

**Sergi Tomas:** Ok. Perfesaol igual.

**Aurelio Saraiva:** Ah, não, prefiro espalhar.

**Sergi Tomas:** Valencia

**Aurelio Saraiva:** E está muito bem agora porque agora la temperatura está está buena.

**Sergi Tomas:** perora

**Aurelio Saraiva:** Só está em Valência. Estou aí. Sim, sim, sim,

**Sergi Tomas:** ah bueno,

**Aurelio Saraiva:** sim, sim. Devo cas 4 anos em Valência.

**Sergi Tomas:** uno de nuestros ingenieros en Valencia uno de los engineering managers de Rusia, pero viviendo en Valencia y está encantado.

**Aurelio Saraiva:** Sim. Bale, balecia fenomenal. Sim, exceto Elberano. Elberano é fatal.

**Sergi Tomas:** turismo o calor

**Aurelio Saraiva:** Ah, calorismo está buena

**Sergi Tomas:** ya

**Aurelio Saraiva:** peral es impossível de viver sem aire conado.

**Sergi Tomas:** no mastigado

**Aurelio Saraiva:** Sì. E e me ha passado me ha passado um problema porque visto que que vivo el área com central e tinha estava não estava

  
  

### **00:01:45**

  

**Sergi Tomas:** Ajá. No, no.

**Aurelio Saraiva:** opcionando havia parado de opcionar e eh caseiro 12 meses para arreglar

**Sergi Tomas:** Ya, ya. no priso mira lual

**Ana Lucia:** Bom dia. Muy bien. por s

**Sergi Tomas:** inl vamos a una pran

**Luke Chettle:** M.

**Ana Lucia:** una palabra in português conento pereda solo avisar

**Sergi Tomas:** We will make it work. Noa

**Avinash Sukhwani:** Так.

**Ana Lucia:** perdão.

**Sergi Tomas:** basada Brasil.

**Ana Lucia:** Estou em Brasil vivo e una lamada Santos Sim. Cid praia próximo a São Paulo.

**Sergi Tomas:** Encantado.

**Aurelio Saraiva:** О.

**Luke Chettle:** No, cantado.

**Sergi Tomas:** Fantástico veo que estáis acostumbrados también al remote remote setting con Aurelio en Valencia en Brasil ahora mismo

**Shirlei Silva:** M.

**Aurelio Saraiva:** Так, Да.

**Sergi Tomas:** ok fantástico si Par empezamos de nuestro lado habíamos preparado una sesión para hacer un recorrido completo a lo que es producto y ingenier en Payflow lo que nos garra bien esta hora para cubrir lo que es el equipo de producto y ingeniería para que entendis bien

**Shirlei Silva:** Так. Yeah.

**Sergi Tomas:** trabajamos los principales productos y módulos de nuestro

  
  

### **00:04:05**

  

**Aurelio Saraiva:** M.

**Sergi Tomas:** aplicativo la parte tecnológica de arquitectura infraestructura que no haya ninguna duda de lo hemos construido la parte más de ecosistema de integracies con partners tanto de pay softwares como payment service providersego desarrollamos código como software development life cycle en payfow y terminar con product roadmapemos planteado. Entonces si queremos aprovechar bien esta hora nosotros encantados de hacer el recorrido todo el deck y cualquier pregunta que pueda ver encantado de contestarlas o podemos guardar algo.

**Aurelio Saraiva:** Você

**Sergi Tomas:** Q& o lo que necesitis parece venga

**Ana Lucia:** Sì.

**Aurelio Saraiva:** para mim perfeit

**Ana Lucia:** F.

**Sergi Tomas:** vo a compartir pantalla vo disculpar en inglés la presentación perfecto.

**Aurelio Saraiva:** para lá.

**Sergi Tomas:** pensamos ir al inglés asío lo vamos entiendo la presenta per

**Ana Lucia:** Sì, sì, sì, sì. Yeah.

**Sergi Tomas:** antes de souro lado es el cofundador de Payflow en Madrid empezab en BCG Rocket Internet Luke es engineering manager en Payflow está en Barcelona de 4 años y má de 10 de experiencia en distintos departamentos de ingeniero soy Sergi soy el CPO tengo un background de operaciones y de businesso basado en Barcelona me un payfow ahora voy a cumplir 5 años y antes de eso hab consultor estratégica simplemente de que nos situeis un un poco más.

  
  

### **00:06:00**

  

**Sergi Tomas:** Entonces si empezamos con la presentación y para daros un poco más de contexto aquí super importante entender que Payflow es un producto que está entre esa intercre empleados compa payroll y ecosistema de partners con trabajamos para deler our service un crítico que afecta payrollant la fiabilid del producto es crítica Y a nivel orden de magnitud, como veis en pantalla, actualmente estamos procesando más de 565000 pagos mensuales, má de 22 millones de euros que entran y salen de money movementos los meses. Tenemos una base de más de 1000 clientes B2B y más de 665000 usuarios son empleados de estas empresas a los que damos servicio y todos son cuatro paes vale para situarnos a nivel grandes números entonces a nivel equipo equipo de producto ingenier

**Aurelio Saraiva:** Угу.

**Sergi Tomas:** liderado por mando como CPO som 14ado 15 y estamos organizados dividimos trabajo o el ownership en tres frentes primat que lider vive en valencia aurelio es engineering manager y el squad se encarga de lo que services y reliability del producto es responsable por toda la parte de estabil etanto incluye lo que es QA luego tenemos el squad que está liderado por un lado por la parte business por Fed Integrations, por la parte técnica por Harold que es squadlit y ellos se encargan de todas las integracies con los pays con los más de 60 payroll software con con los que nos integramos y luego tenemos el squad 3 liderado por Luke que está en cargo del nuevo producto los nuevos desarrollos y la escalabilidad de la plataforma la función de

  
  

### **00:08:10**

  

**Sergi Tomas:** DevOps está en squad squad 3 que lo haka entonces también un product manager Paula y un TPM Nico que es la única persona basada en Colombia resto based in Spain lo que estoy bastante orgulloso es que no ha habido es el mismo equipo hace má de un air no ha habido ninguna renuncia no ninguna salida del equipo en de un año y creo que es Esto es gracias a una buena cultura y una buena forma de trabajo que tenemos implementada en payflow y en concretamente en el departamento de producto ingeniería, ¿no? para que nos sitemos a nivel equipo a nivel producto voy a ir rápido porque creo que los conocéis es importante.

**Aurelio Saraiva:** M.

**Sergi Tomas:** Aquí destacar que nuestro modelo es B2B2C nuestro cliente es la empresa y luego se lo ofrecemos al al colaborador. Entonces para el colaborador o empleado tenemos estos cuatro productos primero payfow earn access que es el que permite a un camarero de guys que tiene una emergencia mitad de m poder acceder a parte de su salario trabajado a través de la app de forma instantánea luego lo complementamos con flexow flexible benefits que te permite esos ahorros no en impuestos cuando consumes en ciertas categorías de gasto como puede ser comida, transporte a través de esos consumos con la tarjeta de Mastercard.

  
  

### **00:09:38**

  

**Sergi Tomas:** Nosotros trabajamos con Mastercardo lo complement con extra flow ser añadir los bonus payments que pueden tener los empleados 13 pagas 14 pagas incluimos esa parte también y por último el hubowits marketplace es decir son una serie de productos y servicios de partners que lo ofrecemos en la plataforma para alguna forma apalancar la base de usuarios de 665 5000 que tenemos, ¿no? Esto es lo que se presenta a nivel usuario y lo que se presenta a nivel compañía es el dashboard que es cloud based control panel para que la compañía pueda configurar sus servicios lo que utilizan las 1 compañas con que trabajamos entonces aquí un comentario que creo es relevante hacer es que para poder escalar no a esas compañías en cuatro países de distintos sectores distintos tamaños lo que nos encontramos en estos casos de compañ es que la complejid verdadera nos la encontramos en todo ese trabajo en el terreno groundwork necesit para entenderl deb la flexibil en beber en el producto para poder servir a estos distintos clientes, ¿no? Como os decía, trabajamos desde empresas de 50 empleados a 35000 empleados desde sectores como la restauración a sectores como industrial con cada uno sus distintas necesidades no entando conseguimos entender es lo que necesitaban y luego no en un mismo code base cuando realmente conseguimos empezar a escalar porque sin eso no ganamos a los clientes, ¿no?

  
  

### **00:11:22**

  

**Sergi Tomas:** Aquí fue donde fue la verdadera complejid al empezar a construir el producto y durante estos 6 años que llevamos. Entonces para ilustrar este punto eso es muy ilustrativo, ¿no? Pero para hacernos entender mejor aquí lo que hemos querido ilustrar son una serie de product configuration access ejes de configuración del producto que pueden ir desde distintos payroll cycles. tener compañías que pagan monthly y otras by weekly a distintos modelos de funding compañías que van a través de nostro vehículo de titulización y hay otras que son selfunded son operativas distintas y luego pues distintas reglas y criterios que las empresas pueden definir para la eligibilidad de los beneficios en función del del empleado del colectivo eta, etcétera. Entonces, bueno, simplemente para ilustrar algunos de los ejes que tiene nuestro producto a nivel configuración, que es lo que precisamente nos permite dar servicio a una compañía que pu estar en España que pu ser una cadena restaurantes con sus necesidades y productos que quieren contratar y otra compañía que pue ser una empresa industrial en Colombia con una serie de criterios completamente distintos y todo es de la misma base de código, ¿no?

  
  

### **00:12:45**

  

**Sergi Tomas:** Y eso es lo que nos ha permitido realmente escalar y ganar cada uno de los mercados en los que estamos, que no lo hemos dicho, pero es espa, Portugal, Colombia y Perú. Entonces me interrumpal duda por favor veo pantalla sin problema.

**Aurelio Saraiva:** Да.

**Sergi Tomas:** Entramos en TTAC, hablemos de arquitectura, hablaremos también de infraestructura aquí lo que vemos es de este

**Aurelio Saraiva:** M.

**Sergi Tomas:** diagrama lo tenéis en el data room en grande, pero lo que queríamos hacer es el recorrido para que no hubiera ninguna duda a la hora de entender no funciona. Entonces la arquitectura de software de payflow se puede dividir en tres principales capas que son las que damos aquí. La primera es todo lo que es internet facing y aquí incluimos el user mobile app, el company admin web dashboard, public API y SFTP que es residual esa parte del SFTP que van a la segunda capa ser la que business logic superimportante contexto por empez con un enfo monoltico un monol que esto nos funcionó bien durante los primeros clientes que eran más estándar, pero a medida que escalamos se convirtió en completamente ingestionable sobre la heterogeneidad del producto y la complejid del producto asociada entonces esto nos forz a migrar de un enfoito a un enfoque de microservicios que es el enfoque actual en el que cada microservicio gestiona su propia parte de la lógica del negocio y sus complejidades asociadas interactúa con resto pues bajo demanda entonces aquí los módulos o microservicios principales son los que vemos en

  
  

### **00:14:38**

  

**Sergi Tomas:** pantalla empezando por el payment engine ahora entraremos más en detalle porque son claves estos microservicios pero a modo resumen payment engine lo hace funcionar wage accesso flex engineulo encargado del flex benefit productsegoemos integration engine que el que nos permite hablar con más de 60 pay softwares distintos luego tenemos el communication engine que automatiza todas las comunicaciones tanto a nivel B2B como a nivel B2C importante las doseging engine mensuales no to la parte contable de money movement entre las distintas partes involucr finalmente SFTP es residual al cor module que es se encarga de la gestión de las compañías y los empleados a nivel workflows asociados. Entonces, este es el último paso que nos queda para completar la migración al 100% de microservicios. Estamos ya más del 90% y estimamos que Q2 del 27 enfoque 100% microservicios. Luego tercer gran bloque de a nivel arquitectura sería el data layer que aquí a nivel base de datos trabajamos con postgql para los microservicios del 90% que decía antes y mysql para core module ser retirado una vez migremos a ese nuevo microservicio de gestión de empleados y compañías postqlqoma de memory stores Open para loss rabbit MQ y SQS como message brokers Amazon Web Service S3 para almacenamiento de documentos ser esas tres tres pilares que conforman la arquitectura que a su vez interact con lo que perd system externos sistemas externos nos agrupamos en son serían los de aquí clientes que son tanto los usuarios B2C como los clientes B2Bres y luego ecosistema de

  
  

### **00:17:02**

  

**Sergi Tomas:** integracies con partners que aquí es es un mundo porque incluye integracies con payre softwares integracies con los payment service providers tanto para ofrecer salario demanda como flex benefits interacción con securityation vehicle el fondo habilita la liquidez de todas esas operaciones y finalmente con los communication providers, emails, WhatsApps, push et para resumir y cerrar con la parte arquitectura, principal mensaje es que la complej del producto nos hizo migrar de un enfoque má monolítico a microservicios estamos prácticamente finalizados y todo ese gran work que hemos ido haciendo durante este tiempo entendiendo necesita producto para poder escalar

**Aurelio Saraiva:** M.

**Sergi Tomas:** Lo hemos hecho, lo conocemos y es un producto que está 100% preparado para escalar.

**Ana Lucia:** Eh, o pergunta la parte de serviço a cliente,

**Sergi Tomas:** Sì,

**Ana Lucia:** se empleado ou na empresa, qual sistema este trabajo de serviçar a cliente Ok.

**Sergi Tomas:** la parte gestiona los workflows al empleado y la empresa actualmente es el core module que es el último microservicio que está trabajando en estos momentos equipo para convertirlo en el que lo que va a ser timer para completar esta estructura de microservicios al 100%.

  
  

### **00:18:37**

  

**Ana Lucia:** Да. M.

**Luke Chettle:** Não, não. las que tenemos de los empleados de la app del dashboard se va a ir a la arquitectura de microservicios

**Sergi Tomas:** Entonces, si parece avanzamos a la infraestructura va a presentar Lukoo Ja.

**Luke Chettle:** perloocas

**Aurelio Saraiva:** Passa lá.

**Luke Chettle:** Yes. Ok. So um AWS as you've seen is our cloud provider. Um our entire infrastructure is built on it. We have multiple environments. We have one for production, three for preproduction. So we have AWS W as the firewall as the point of entry for any outside traffic coming from the internet protects us from the common you know the most common but tax. Then every environment is within a VPC. virtual private cloud in it all the servers, the databases and other types of applications such as message brokers or memory stores and everything is splits uh between different availability zones to make sure that BF is always operational if a zone were to were to go down. Um then outside the VPC we have the object storage so where we have both public and private content public and private documents.

  
  

### **00:20:07**

  

**Luke Chettle:** Private documents are only available through signed URLs and then the SFTP that's talked about um and clients authenticate with it with SSH. Then to note that we have Calea which is our cyb security provider and they run an antivirus and monitoring agent on all of our servers and also on the employee laptops and their loot whenever there's some misbehavior. So if we if there's an intrud in the system weed quickly about it. Um then the production preproduction environment is quite simply an exact replica of the production environment. So whatever works in preproduction works in production. Then for the orchestration we use ter as the infrastructur code. So it enables us to have infrastructure version controlled through code. So we have a history of all changes. It allows us for automation. Um so whatever we build in preproduction just with the click of a button we can reproduce it in production. Also for scalability if we have 100 resources to build in the cloud with terform is very painless. And if we have a need to reproduce the infrastructure in another cloud provider for example or another region also with is very quick and easy to do.

  
  

### **00:21:26**

  

**Luke Chettle:** the CCD pipelines that we have. So everything is automated with it and um on get merge it's deploy to production automatically. Um GitHub is is the is the provider and um for preproduction is not deployed automatically to the to the preproduction environments because in that case when you merge something the developer

**Sergi Tomas:** M.

**Luke Chettle:** actually the QA person uh wants to you know pick and shoes the environment that they going to they going to use so it's only automated in the production environment. Then um our code is shipped as docker image docker images and running on containers on ECS. So ECS allows us to have autoscaling, right? So depending on the traffic that you may have during the day, during the day you usually have more traffic during the night less traffic. So you can, you know, um start up and down instances depending on the traffic that you have. Everything is automatic there thanks to ECS and everything is behind load balances which distributes the

**Sergi Tomas:** อ

**Luke Chettle:** traffic depending on uh if a particular server particular application is overwhelmed the traffic is redirected somewhere so all of this AWS tak it then for database changes um so modifications, schema updates, back fields etc all of this is done via code migration we don't do anything uh manually everything is via code and so in the same way that we have version control of every change that we do through terform we also have the same for the database for every change that we make to the database and then we have in

  
  

### **00:22:57**

  

**Luke Chettle:** place alerts monitoring logging solutions to make sure that we have an observable system if something if we have a server crashing or if we have an error that is thrown we are alerted uh very quickly and we can act on it then the final block is authorization and remote access so we have a strict informance of roles and policies So we control within our infrastructure which resource has access to to which other resource. Um to access the AWS platform we have AWSSO with costume policies to enforce least access privilege. Not everybody not every developer needs to have access to all the resources in AWS. It depends on the group that you have that you have access to some resources and not others. Um for for instance a junior developer will be quite limited in what they can access in the production environment. whereas develops person would have like the system administration profile and they have access to a lot of things. And then finally uh to for external access to our internal resources we have VPN and um and then the same thing applies.

  
  

### **00:24:03**

  

**Luke Chettle:** Um least access privilege meaning that there are different groups. You may have access to the VPN but depending on who you are on your profile on which team you are within Payflow you have access to certain resources and others not. So this is this is the overview of our infrastructure and as you can see everything is built with reliability scability and security in mind. Onde é o Sinh?

**Sergi Tomas:** Genial solamente clarificar documento también room cono detalle Así que bueno, el objetivo era también haceros el recorrido para facilitar un poco el entendimiento y que no haya no haya dudas al respecto. Entonces para avanzar siguiente capítulo ser de integracies y el ecosistema de integracies que nos parece lo más relevante deo es una de las grandes barreras no tiene Payflow como como producto. Entonces, como habíamos anticipado ya un poco en la sección de arquitectura, nos gusta agrupar las integraciones con external systems en cuatro categorías principales son las que vemos en pantalla. La primera sería con payroll softwares. Aquí básicamente lo que buscamos es sincronizar toda la información de empleados del payroll software a payfow y grabar toda la información de pagos y operaciones y movimientos las 565000 que hacemos todos los meses de vuelta al payroll software para poder preparar payroll liquidation lo que necesite el cliente y nos permite automatizar las operacies a nivel B2B a nivel cliente.

  
  

### **00:25:48**

  

**Sergi Tomas:** Entonces, uno de los módulos clave actualmente soportamos más de 60 integracies con distintos softwares. Cubrimos prácticamente la totalidad de nóminas en los cuatro mercados en los que estamos y bueno, aquí tenéis poco las fotos o los logos de algunos de ellos. El segundo gran grupo sería las integracies con los payment service providers. Aquí estamos integrados con más de 10 distintos. Para qu para garantizar operaciones que van 247 365 días del año, operaciones que son tienen que ser instantáneas para cumplir con la promesa de valor del wage access benefits y de una forma super fiable al final estamos afectando nómina payroll for employes. El tercer bloque sería securitization vehicle. Esa es la gestión técnica con el fondo que suministra la liquidez de todas esas operacies. No requere que esa conexión también sea instantánea, coincida en todo momento, sea bajo demanda, etc. Entonces aquí es la parte financiera en la que nos integramos a nivel producto y luego tenemos todos los proveedores de comunicación aquí para SMS, email, WhatsApp, pushemos de 200 que llamamos communication touch points tanto a nivel B2B como nivel B2C para poder escalar no llegar a esos má clientes y 665000 usuarios que actualmente tienen Payflow Vamos a entrar en detalle en los dos primeros que probablemente sean de lo más producto y ingeniería.

  
  

### **00:27:43**

  

**Sergi Tomas:** Entonces, nos vamos a centrar aquí y vamos a ver el payment engine, vamos a ver el flex engine que nos dan servicio aquí. Entonces, si empezamos con con el integration engine, como decía antes, es el que nos permite automatizar las operacies para nuestros clientes, nuestros clientes B2B. Lo hace sincronizando toda la información que necesita viajar en las dos direcciones, información de empleados, información de transacciones. Entonces, ¿dónde está la complejid en este módulo? Primero en que os podréis imaginar el payroll software ecosystem que es super heterogéneo con distintas tecnologías desde API, web service distintos data models distintos requisitos para esas sincronizcies. Entonces lo que nos tocó fue construir ese internal data model que se adapta a esas distintas tipologías de softwares que tiene el mercado y que es una realidad de modo que podamos soportar de 60 integracies funcionando en paralelo, ¿no? Eso es uno. Segundo, hay distintos flows de información con distintas necesidades y necesitas tenerlos todos para poder realmente cumplir con la promesa valor de la automatización del cliente que es una de las claves para la venta, no ganar al cliente y luego tiene que ser with high security standards no al final estamos tratando con personal data tratando con payroll es un crítico por lo que se requieren, ¿no?

  
  

### **00:29:27**

  

**Sergi Tomas:** Una serie de operacies para garantizar esa seguridad. Entonces creo que se entiende muy bien un poco d está el challenge, ¿no? este integration engine con un ejemplo que lo hemos querido aterrizar de modo ilustrativo para que veáis suele funcionar un empleado de Gise por ejemplo que se pueden dar esas casuísticas y nosotros necesitamos tener en todo momento esta información actualizada en nuestros sistemas un empleado que puede unir puede incorporarse en la socied Ah. con un salario de 1600 al mes. Luego en los 3 días retirar 40 de salary advance para pagar lo que sea lo que necesite luego puede estar de baja por la razón que sea y el cliente Five Guys no quiere que el empleado pueda retirar más dinero cuando está de baja. Entonces esa persona tiene que estar pausada o inactivante este periodo. Luego vuelve a trabajar y el 23 utiliza la tarjeta de Flex Benefits para hacer una transacción de 25 para el ticket de transporte y luego ao cabo de este empleado que estaba la subsidiaria A o restaurante A restaurante B. Entonces, hay que hacer la liquidación del restaurante A y darle de alta en el restaurante B y adem pasa a trabajar part 20 horas en lugar de 40 aquí para que visualis como el disponible que tiene para retirar este empleado la activa inactivación como los distintos productos que utiliza se combinan requiere esos cierres de nómina y abrir de nuevo en otra socied o en otro mes hay complejid solamente unemplo veis la complej

  
  

### **00:31:15**

  

**Sergi Tomas:** asoci integration engine hacer esto con de0 pay softwares con más de 1000 clientes y de 665000 usuarios es algo complejo aquí ilustrativo de los software con que nos integral colombia y per

**Ana Lucia:** M.

**Sergi Tomas:** avanente engine ser payment engine como antes, es el módulo permite salario bajo demanda access lo que hemos aprendendo es que la promesa de valor para ser exitosos en salario bajo demanda es primero que el producto disponible 247 las emergencias aparecen cuando aparecen entonces necesitas que estés siempre disponible y para ello reere un ecosistema de partners integrados para poder orquestrarlos en base a las circunstancias de cada uno y poder asegurar esa disponibilidad en nuestro caso más del 99,8% pero esto no es suficiente solo necesitas añadir que los pagos sean instantáneos, sean inmediatos y aquí la diferencia entre el recibir el dinero ahora o hoy es absolutamente crítico para negocio. Entonces aquí lo que tenemos es lo que llamamos un smart routing algoritm que lo que hace es un árbol de decisión que en base al país en el que está el usuario banco destino al que hacemos la transac tipo rail de pago disponible distribu el pago al proveedor que más probabilidad tiene de hacer llegar ese dinero de forma instantánea.

  
  

### **00:33:05**

  

**Sergi Tomas:** Entonces, esto para el user experience es clave y a día de hoy más del 99,3% de nuestras transacciones son instantáneas. Antes hablábamos de 565000 pagos al mes que se dividen en 355000 para lear access y el restante para 200000 aproximadamente para flex benefits transacci a la tarjeta valeo por eso estáo aquí y por último no es suficiente que sea disponible 247 instantáneo perene ser costo sobreo para nuestros números, ¿no? Entonces, al tener este ecosistema de partners que luchan entre ellos, creamos esa competencia optionality lo que nos ha permitido bajar los costes radicalmente y deo en los últimos aos en Europa hemos bajado el coste por pays de un 80% estamos en unos números muy muentes entonces a modo ilustrativo y como hacíamos antes paraos entender el poré es necesario encontrar en sábado que estemos en Power en el que se está haciendo más de 200 pays por minuto y aquí vamos disparando con el provider que es momento funcionando mejor imaginar que por la razora cae API goes down proveedor lo que haríamos es automáticamente activendo en cuenta que ojo un payout provider no significa un fail paylave mantener ese id potency para asegurar que no hay pagos fallados que no hay duplicados etegura ese smart routing algorm queemos dentro del payment engine cuando provider se recupera automáticamente hacemos reroing nuevo a ese provider porque los costes son bajos en ese momento, ¿no?

  
  

### **00:35:13**

  

**Sergi Tomas:** Entonces, bueno, eso sería un ejemplo ilustrativo de tener un buen ecosistema de partners para la gestión de pagos en salario bajo demanda y timo para terminar capítulo de integration ecosystem vamos a ver en detalle el módulo que habilita flex benefits que es el flex engine. Entonces este es una de las piezas de software más complejas por porque tiene una parte regulatoria importante y porque hay muchas partes involucradas, ¿no? Desde el emisor de tarjetas, mastercard et como os decía antes, aquí movemos unos 2100 transacciones por mes de la tarjeta Mastercard. M. Ye está la complejid o la hemos encontrado por un lado en la parte de las necesidades del payment validation nos da una ventana de 1,5 segundos para decidir si aceptamos o rechazamos el pago ese aceptar o rechazar el pago depende de un long list de variables que ahora veremos pero necesitas un código eficiente esa time window que te da no la segunda complejid en que mastercera derecho de actualizarte los pagos tanto amount como el status en un periodo de 90 pero 90 habido tres ciclos de nómina no de payroll neer un flex engine estos cambios y asegure que nómin se van haciendo cualquier actualización entonces necesitas esa flexibilidad para propagar esos potenciales cambios que puedes sufrir.

  
  

### **00:37:05**

  

**Sergi Tomas:** Y por último decía, el aspecto regulatorio compliance que esto aplica a nivel usuario, a nivel individual en función del salario cada uno los consumos históricos, etc. Entonces para ilustrar lo que sucede cada vez que alguien hace un pago de 4 para comprarse el desayuno en el bar de abajo, sería el usuario paga y en esos 1,5 segundos lo que hace el flex engine es hacer recorrido de todos los criterios de decisión para aceptar o rechazar ese pago. ¿Cuáles son esos criterios? que el empleado activo, que la tarjeta activa, que sucediendo el pago en un país que aceptamos que el merchant datono de la empresa cumpla con la legisla categorías de pago correctas que la cantidad que voy a pagar sea inferior al disponible que tengo un disponible que a su vez depende de lo que haya consumido la fea de los límites que ha configurado la empresa, de los límites del empleado individual en función de su salario, de las horas que ha trabajado trabajador ese mes, etcétera, etcétera, ¿no? Y por último la fecha que se esté sucediendo una fecha que la empresa ha habilitado no en función de sus propios ciclos de preparación de nómina buo es todo lo que sucede cada vez que se hace uno de estos 2100 pagos sabiendo que puede haber actualizada 90 días y que es un sistema flexible suficiente para acomodarlo.

  
  

### **00:38:39**

  

**Sergi Tomas:** Y cerramos aquí capítulo integracies parao describiros veis

**Aurelio Saraiva:** Olá, eh, olá, Lucia. Eh, quais são os países que que estão operando com com este produtor?

**Sergi Tomas:** retribu flexible disponible

**Aurelio Saraiva:** Ah, só vai Colômbia, Peru

**Sergi Tomas:** colombia y perora lo veremos en product roadmapemos estudiado el mercadoemos los proveedores seleccionados tenemos todo lo necesario a nivel producto wireframes preparados y es un tema de alinear no con si pasa a ser el nuevo shareholder siemos hacerlo empezar en timings et pero lo veremos en el prodio

**Aurelio Saraiva:** Perfetto. Outra, outra dúvida. Eh, que passa quando, eh, quando la persona eh sa della empresa e e ten algum algum valor disponível, por exemplo, na carreta de para comida ou aceit M.

**Sergi Tomas:** preguntao es una de las preocupiescies de las empresas precisamente no enton funciona es gracias integration engine antes cada vez que hay una baja en la empresa por ejemplo guys da baja

**Aurelio Saraiva:** M.

**Sergi Tomas:** trabajador a un trabajador automáticamente hay un eventas trigger a nuestro lado lo que hace es inactiva persona por lo que no va a

  
  

### **00:40:16**

  

**Aurelio Saraiva:** Угу.

**Sergi Tomas:** poder hacer retiros de access la tarjeta de nuestro lado Lo que enviamos a F de vuelta a través de la integración es el reporte de todas las transacciones que hao esta persona hasta el momento de la inactivación. Entonces, imagínate 120 en Night Access y 35 en comida y 15 en transporte y eso queda grabado automáticamente en el payrollo.

**Aurelio Saraiva:** Vai, entendi. Então você eh e é o valor que que está que está disponível na tarjeta, vou ver ela imprensa e se e se dá barra

**Sergi Tomas:** Nuestro enfoque es on demand es deciro si estoy a día 10 he trabajado un tercio del mes, entonces voy a tener un tercio del salario vale pero lo mismo puede pasar con el flex benefits solo consumir aquello que haya trabajado

**Aurelio Saraiva:** Ah, B.

**Sergi Tomas:** no ha problema overspending

**Aurelio Saraiva:** Ah, B. em Brasil è un poco un poco diferente. Por exemplo, la persona eh recebe 300 € em la tarreta e se se d barra de uma empresa, la tarreta continua funcionando e 300 € para

**Sergi Tomas:** Sì,

**Aurelio Saraiva:** para consumir durante o tempo que necessário.

  
  

### **00:41:49**

  

**Sergi Tomas:** mira deo es un buen punto y voy a volver un segundo sin perder el hilo, Pero antes que ha deos configuration accessitas en el producto uno de ellos ser a ver si lo flex configuration vale hay empresas c\*\*\* rotación como puede ser Five Guys que lo que nos piden eser un producto flex en el que solo se pueda gastar lo correspondiente a los trabajados que ser day by Pero quizemos una empresa que no tenga este problema y quiera disponibilizar el total amount del mes a inicioo habilit un enfo entonces si habilit enfoal amountle too disponible a inici de m lo que vaar es cuandoando si empleado sigue teniendo ese disponible para consumir la empresa se lo va a deducir lo vairando durante aunque fuera de la empresa vale pero la empresa lo habrá incluido payroll pero es buen

**Aurelio Saraiva:** Ah, entendi. Entendi. Interessante.

**Sergi Tomas:** punto es una de las cosas queast no enfrentas a problem con solucionar

**Aurelio Saraiva:** Sim, sim. Aí muita muitas informações são diferentes as reglas de de Espanha e Brasília. Creio que Colômb Peru é muito diferente também.

  
  

### **00:43:27**

  

**Sergi Tomas:** tien un common ground no ctas categoricies deo gastarlo en periodos de forma lo haar adaptaro

**Aurelio Saraiva:** Perfecto. Gracias.

**Sergi Tomas:** a pared tres hojas solamente pero que pensamos que es importante queo explicar no trabajamos nosotros como equipo y ver como analitis con créditas hemos pintar software development life cycle que seguimos en payfow para hacer producto entonces funcionamos es nosotros un high level roadmap lo que hacemos es alinearlo con los distintos departamentos payfow y se aterriza en roadmaps trimestrales vale roadmap trimestral conectado con el roadmap a 3 aos estratégico per al final lo aterriz en periodos de 3 meses enton esto va notion y una vez está alineado empezamos con la fase dos de discovery y aquí entra la función de producto desarrollamos todos los PRDs desarrollamos los RFCs loss la documentación asociada y una vez hecho al punto que es la descomposición en tareas originalmente trabajamos con gira tran migrado a linear no si lo conocéis bastante bueno y una vezemos todo el break de tareas linear empieza el desarrollo no aquí como medio ha introducido look antes es id development con con asistencia de IA la siguiente hoja hablaremos de inteligencia artificial utilizamos git como version utilizamos GitHub como repositorio de código, un pipeline CCD integrado con con GitHub Typescript como principal lenguaje de programa yemos backpot en cursor para la parte la calidad del código que trabaja en cada p request y obviamente también la parte human reviewada release Una vez terminado el desarrollo, vamos a la parte de testing.

  
  

### **00:45:57**

  

**Sergi Tomas:** Aquí combinamos desde testing manual, testing automático y tratamos de hacer esos test types durante todo el ciclo de desarrollo. Y pasamos a lo que sería el release y aquí siempre hacemos un proceso de tres puertas lo primero el técnico, el segundo QA técnico. visto aquí y luego siempre le añadimos la parte de producto UXUI una revisión con producto de que efectivamente todo está segaba y una vez los tres stakeholders han dado OK de monitorización y review del item durante los siguientes semanas para asegurar que está todo y todo esto viene acompañado de lo que knowledge sharing mechanism asegurar no conocimiento se qued todo el equipo. Aquí tenemos tanto la documentación que decía antes de PRD, RFC, tenemos documentada estilo de código convencioo notionego todo el código que cambiamos va a requerir review QA testing. Entonces habrá más de una persona involucrada y por último cada dos semanas hacemos un knowledge sharing session en tratamos los distintos puntos críticos de nuestro software, ¿no? un meetingar del integration engine lo presentaremos equipo novedades cambios iremos al payment enginea foro mo up to speedí trabajamos y es poco la noved implementado entiendo como vosotros es la parte de implementación de no y lo que hemos ha sido tratar de añadirla en los distintos pasos desde software development que veíamos ahora entonces para mostrar o poner en valor alguna de las inicitivas que están funcionando un workspace AI shirt que vamos construendo y aendoo conocimiento en git al lado del código

  
  

### **00:48:11**

  

**Sergi Tomas:** nos permite uniformizar la for la auda al proceso de desarrollo. Segundo, AI assistant development desde la parte de la documentación la parte del task breakdate la planificación la generación de código la revisión de código testos del ciclo. Luego el code review con la enada pool request se ejecuta y por tim la generación de test cases via permite expandir q coverage entonces lo que hemos visto ahí que me garro lado no ha sido impacto si hablado de forma masiva el desarrollo pero nosotros lo que hemos visto es que nos permite deler software de una foretitiva con un conocimiento que va haciendo compounding over ese proceso permite uniformizar ese dely software ciclos delyada vez son cortos y cada vez con menos defectos que llegan a producción y el output que lo hemos medido recientemente hemos crecido un 50% versus Q1 del 26 nosotros utilizamos story points como medida de output y si comparas los story points de Q1 versus Q4 ha incrementado un 50% más o menos y tratamos de que esto continúe no por a lo que me gusta y creo que los equipo de ingenier agrade foco má alto nivel no en temas estratégicos principales decisiones técnicas durante el proceso y no tanto el código peroo ha sido un poco un overview de lo que vení

  
  

### **00:50:10**

  

**Aurelio Saraiva:** Olá, olá, eh, a cada quanto tempo entra uma revista e outra que que você tada

**Sergi Tomas:** a pueet medio cortado.

**Aurelio Saraiva:** a cada quanto tempo eh entre uma relase e outra, por exemplo,

**Sergi Tomas:** Vale,

**Aurelio Saraiva:** eh, desde a Discover hasta publicação Угуm.

**Luke Chettle:** Depende depende la ficha realmente cada semana normalmente nuevas cosas de producción entonces tenemos fichas grandes que otras que pueden llevar digamos a semanas otras medianas digamos que pueden ser dos o tres semanas desde que momento que empecemos a diseñar la implementación a hacer código a testear en producción y despés buo lo tareas pequeñas estamos hablando do tr días y también si hacemos como iteracies pequeñas o arreglamos bugs código podemos ver como

**Aurelio Saraiva:** Agora v

**Sergi Tomas:** Так.

**Luke Chettle:** solemos casuc y puede ser tan rada També temos pequenas iterações em produção também.

**Aurelio Saraiva:** Ah, tá. Eh, mas entendi. Ess que havia entendido que nas relesa um conjunto, um conjunto de muitas features, ou se, ou seja, né? Eh, eu vou publicar alguma coisa introdução com duas, três, quatro feature de uma única vez, não?

  
  

### **00:51:53**

  

**Aurelio Saraiva:** Entonces, por lo que estou entendendo, então cada feature é uma release

**Luke Chettle:** C

**Aurelio Saraiva:** é a mesma coisa que o mesmo que trabalhamos aqui também Пшка.

**Sergi Tomas:** Genal queda solo una hoja ser la parte exciting que es lo que se vi no high level product roadmap lo

**Aurelio Saraiva:** M.

**Sergi Tomas:** ser los próximos 3 años aquí obviamente no depende no estar alineados con créditas nuevo shareholder pero el product roadmap propondramos con el que trabajar el siguiente. En 2026 los grandes releases que hemos querido destacar ha sido primero el lanzamiento del hubow antes producto el benefits marketplace funcionando y la verdad que ha sido muy positivo. El siguiente que ha sido lanzado es EU Enterprise Crossell. Entonces, grandes clientes con los que trabajamos en España o en Portugal proactivamente nos piden ampliar operaciones en otros países en Europa por ejemplo el caso de Calon. Entonces, bueno, ya está funcionando en Francia y estamos generando revenci a este nuevo producto. Y el tercero ser el plantear, introducir las tarjetas no solo para flex benefits sino también para salario bajo demanda para accesso ser lo que hab plante para 2026 pero pensando sobre los siguientes 3 años y lo que decí antes new flex country planteamos colombia o perbo de producto hecho para poder lanzarlo Entonces es más un tema de alinearnos con nuevo shareholder quemos apuntar luego tendría sentido

  
  

### **00:53:58**

  

**Sergi Tomas:** abrir un nuevo ser Brasil y desarrollar no playbook de apertura nuevo país para hacerlo crecer y plantear también desarrollar un nuevo producto aquí hay un tema importante del benefits marketplace o hotfow que hemos comentado que es que esto nosotros lo vemos como focus group scale por nos permite testaremos unos 10 productos nos permite testares realmente tienen fit conos clientes, nuestros usuarios y nos permite orientarnos hacia ir para desarrollar nuevo producto. Entonces, la idea es entenderl han sido los productos má exitosos y desarrollarlo desde Payflow de a si pensamos en adelante

**Ana Lucia:** Una pregunta la parte in software development per evoluindo

**Sergi Tomas:** sì.

**Ana Lucia:** algo con il cliente final

**Aurelio Saraiva:** M.

**Ana Lucia:** como utilizando algo como un MCP con con chat GPT, ossia il cliente potrà una consulta algo solo mobal agentes personales, algo de esto.

**Sergi Tomas:** deo pregunta lo queemos es nuestros core products fuera digamos de lo que sería AI implementation porque hay asociado impacta requiere muchos capas de seguridad entonces donde podríamos plantear y ver la introducción de productos para usuario final AI based serían en la parte hubowits marketplace entonces estamos precisamente haciendo estos test con distintos partners que les hemos abierto las puertas no de sus productos y servicios a la plataforma de payfow con más de 600000 usuarios Y lo que estamos viendo es ver cuáles generan más atracción o menos para el usuario,

  
  

### **00:56:29**

  

**Sergi Tomas:** ¿no? Entonces podemos visualizar desde educación financiera con ella desde asesoramiento financiero con ella ha desaldur productos y servicios inblege seguro No.

**Aurelio Saraiva:** peremplo para para que empleado solicite M. O solicito valores usando usando chat, por exemplo. Eh,

**Sergi Tomas:** noem AI user facing AI en laate desarrollo de código 100%ido y en la parte de business operations internamente eficiencias

**Aurelio Saraiva:** vale, vale. Perfeito.

**Sergi Tomas:** recorrido runtar a adaptar el producto para que sea completamente self serviceo permetar SBS small and medium enterprises recibimos inbound marketing que no podemos servir hoy por un tema de tamaño de empresas y eficiencia en la operación luego plantearnos convertirnos nosotros en el payment engine payment service provider for remover eliminar los costes de las transacciones y mejorar gross margin y ser un segundo producto derivado de este ejercicio que estábamos comentando en base al focus group generalizado que estamos haciendo con HFW y ir planteando de cara 202 una potencial apertura a México y a partir de ahí la nueva expansión en productos países que consideremos como compañoo superimportante remarcar no hay nada business plan presentado asociado a ninguno de estos productos y que adem planteamos crecer equipo por dos en el business plan por lo que este roadmap es muy muervador y en función de los objetivos o hacia queramos ir se puede ajustar Так.

  
  

### **00:58:56**

  

**Aurelio Saraiva:** B eh la parte de de integração com Brasil,

**Sergi Tomas:** Угу.

**Aurelio Saraiva:** eh vocês tem algum algum estúdio, algum algum plano? Eh, hai algo que já chegaram a estudiar alguma coisa assim complexidade de de Brasil, como que como que entraria em Brasil ou ou é solo um plano e não não foi aprofundado. M.

**Avinash Sukhwani:** La real compa stand alone quiz no hubiésemos Brasil como mercado, no es quizemos ejemplo Franciao overlapentes, ¿no? Dicho nosotros hemos investigado en bastante detalle s mercados diferentes. Ecuador, Brasil, Béxico, eh, Francia, Italia. Entonces, Hemos estado ahí, hemos estado consultando con empresas y la verdad es que al final todos los países en cuanto a lo que es ja funcionan muy parecido porque hay casuísticas que son diferentes de un país a otro pero una vez que tienes una muestra de cuatro países y que tienes 1000 clientes realmente has visto casi todos los ed cases prácticamente todas las configuracies posibles hemos visto, ¿no? En el caso de Brasil lo que tendríamos que hacer es de cara los PSP, los p service providers que añadir PS no entrabaj con 11 proveedores para nosotros añadir uno más es muy poco tiempo

  
  

### **01:00:41**

  

**Aurelio Saraiva:** Угу.

**Avinash Sukhwani:** como dos o tres semanas con con un ingeniero no la for construido global payment engineo para añadir y PSP Pit.

**Sergi Tomas:** y adem si me permites un comentario Aquí sería un enfoque parecido al que tenemos en Colombia con breve deo práticamente la total

**Avinash Sukhwani:** Uhum.

**Sergi Tomas:** transacci breve tengo entendido que Pixo parecido no a nivel rieles de pago. experiencia sentido. Ja.

**Avinash Sukhwani:** habr integracies con software de nóminas que deo estamos con organizando otra llamada para el miércoles que ver pero ahí básicamente el truco lo primero que necesitas es un cliente queere trabajar contigo y enton ese cliente le convence al pay software de abrirte la documentación no sea Brasil, Perú, Colombia, la verdad es que no cambiao el proceso de integración, no tenemos que lo importante es que tenemos 60 hemos creado integracies de todos los tipos con API, con web services, con SFCP con conocemos todas las opciones, ¿no? son las preguntas que tenemos que hacer para identificar la mejor forma de hacerlo

**Aurelio Saraiva:** M.

**Avinash Sukhwani:** técnicamente Ehm

**Aurelio Saraiva:** Perfecto. eh ten uma informação que para entrar em Brasíl seria 120 dias, por exemplo, uma estimação de de tempo para para la primeira integração, né?

  
  

### **01:02:25**

  

**Aurelio Saraiva:** Então, cre alguna eh alguma empresa, algumas cosas assim para creio que não há nada por

**Avinash Sukhwani:** noos noch Pero por ejemplo,

**Aurelio Saraiva:** hora.

**Avinash Sukhwani:** por dar un ejemplo de un new market, o sea, si lo fuese hacer alguien que no tiene nuestra experiencia,

**Aurelio Saraiva:** Угуm.

**Avinash Sukhwani:** que no ha hecho ya 60 integracies y que tiene más de 900 clientes live con todas las integracies que llevas 7 años haciéndolo, es un trabajo muy complejo pero para nosotros que es nuestro bread anderalmente lo

**Aurelio Saraiva:** Угу.

**Avinash Sukhwani:** queamos haciendo durante aos Eh, o sea, hacer una integra adicional para que te hagas una idea. Hemos metido el caso de Catlón en Francia hace poco y ha sido un trabajo de dos

**Aurelio Saraiva:** Sì.

**Avinash Sukhwani:** o tres semanas no es la primera vez que trabajamos en Francia la primera vez que trabajamos con sa Francia y simplemente como experiencia creandoantas integracies diferentes sabemos construir Bra.

**Aurelio Saraiva:** Perfecto. Alô, queria falar.

**Ana Lucia:** prima agenda sobre integraciar algo como perima Ah.

**Avinash Sukhwani:** problema la próxima empezar detalhe ha sido un resumen de empezamos por contaros en má detalle hemoso para construir esas integraciones porque realmente el proveedor no tiene ningabar con nosotros una de las partes complejas es el project management de manejar tantas manejar alguien del cliente alguien del software de cliente equipo de ingeniera tienes como cinco parties diferentes que tienen que trabajar a la vez para poder construir esa integración y realmente la complejid está más ahí y en el hecho que no existe documentación má que en la programación Não.

**Sergi Tomas:** legacy software bankers necesitas la parte comercial no developnership superimportanteo el playbook que trabaja desarrollado más allá de la complejid técnica hacerlo funcionar obviamente

**Ana Lucia:** Sì, sì,

**Avinash Sukhwani:** mias

**Aurelio Saraiva:** Perfek.

**Ana Lucia:** gracier

**Sergi Tomas:** un placero.

**Aurelio Saraiva:** Próxima prazer também.

**Ana Lucia:** conoscerloso.

**Luke Chettle:** Не.

**Avinash Sukhwani:** graci Hallå

**Ana Lucia:** Tá.

  
  

### **A transcrição foi encerrada após 01:05:15**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr