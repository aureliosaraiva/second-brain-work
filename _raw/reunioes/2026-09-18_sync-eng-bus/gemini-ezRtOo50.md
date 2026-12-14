# **ð Observações**  

 set. 18, 2026

## **Sync Eng BUs**

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [Sync Eng BUs](https://calendar.google.com/calendar/event?eid=NDZxcmV1ZGMzNnAwMXA2cGoxOXBzaXBxbmpfMjAyNjA5MThUMTkwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Notes - \[Proposta\] Sync Eng BUs](https://docs.google.com/document/d/1neCOqO4BCcaRv7r6u75pFhRyPkK0V6tKk8ekJys9DQQ/edit)

  
  

### **Resumo**

Reunião abordou melhorias operacionais, desafios de engenharia e estratégias futuras via SRE  
  
**Otimização de processos internos**  
Equipes discutiram o refinamento de consultas no OGM e o avanço no contrato de home equity. Decisão sobre unificação de frentes e gestão de KTLO foi debatida.  
  
**Desempenho e esteira de auto**  
Avaliação de desempenho apontou gargalos no KTLO e correções necessárias na esteira de auto equity. Ajustes na regra de IQ foram estruturados com riscos.  
  
**Infraestrutura e compliance**  
Debate sobre burocracia em deploys e adoção de automações em Python. Encerramento reforçou a conclusão do treinamento obrigatório.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Transformação do KTLO em disciplina de SRE** Estudo da hipótese de transicionar o modelo de KTLO para uma disciplina especializada de SRE/DevOps a partir de 2027.
  - **Criação de repositórios para automações RPA** Proposta de permitir a criação de repositórios em branco no creditas.dev para versionamento de RPAs e bases de conhecimento, pendente de alinhamento de segurança e uso de Vault.

  

## **Alinhada**

  - **Adoção do Harness com meta de 90%** Estabelecida a diretriz de enforcement para atingir 90% de adoção do Harness pelas equipes no mês de setembro.

  
  

### **Próximas etapas**

  - \[Andre Da Silva Cardoso\] Negociar Eduardo: Solicitar ao Ronaldo a transferência do Eduardo para o time na segunda-feira.
  - \[Andre Da Silva Cardoso\] Documentar Home: Melhorar a documentação do time de Home antes de realizar a movimentação de novos membros.
  - \[Eduardo Maçan\] Definir MR: Discutir com Ricardo a estratégia de apresentação para a Monthly Review.
  - \[Eduardo Maçan\] Preparar Apresentação: Elaborar o material da apresentação para a Monthly Review incorporando as discussões sobre o time de Home.
  - \[Rafael Poltronieri Xavier Borges\] Discutir Burocracia: Conversar com Zanon para entender e otimizar os processos de deploy e criação de credenciais.
  - \[Rafael Poltronieri Xavier Borges\] Instalar Harness: Instalar e iniciar o uso da ferramenta Harness nos projetos do time conforme a diretiva da empresa.
  - \[Eduardo Maçan\] Realizar Treinamento: Realizar o treinamento sobre lavagem de dinheiro antes do prazo final.
  - \[Rafael Poltronieri Xavier Borges, Jonattas\] Alinhar Segurança: Agendar reunião com o time de segurança e o Jonattas para alinhar o tráfego de dados e o uso de RPAs.
  - \[Eduardo Maçan, Jonattas\] Criar Repositório: Criar um repositório com template em branco no portal creditas.dev para o projeto de RPAs utilizando as práticas de engenharia definidas.
  - \[Eduardo Maçan\] Enviar Feedback: Enviar feedback positivo para a equipe responsável sobre a melhoria na didática e objetividade do treinamento de lavagem de dinheiro.

  
  

### **Detalhes**

  - **Refinamento das Consultas no OGM**: Leandro Varella Tocachelis questionou a possibilidade de agrupar a quantidade de consultas enviadas pelas equipes para execução no OGM em duas ou três \*queries\*, otimizando o processo e avaliando o tratamento de dados sensíveis. Rafael Poltronieri Xavier Borges respondeu que a demanda foi encaminhada a Chas para realizar o refinamento e estudar a melhor forma de execução.
  - **Movimentação de Pessoal e Planejamento de Equipes**: Andre Da Silva Cardoso relatou as negociações em curso para a integração de Eduardo Maçan à respectiva equipe a partir da próxima segunda-feira, aguardando a chegada de Ronaldo para formalizar o pedido. Adicionalmente, Andre Da Silva Cardoso expressou o objetivo de unificar as frentes de \*home\* e \*auto\* em uma única grande estrutura para permitir a movimentação fluida de colaboradores, ressaltando a necessidade prévia de aprimorar a documentação da área de \*home\* e apontando fragilidades generalizadas no processo de \*onboarding\*.
  - **Congelamento de Vagas e Sobrecarga nas Equipes de KTLO**: Rafael Poltronieri Xavier Borges levantou o problema do congelamento total de novas contratações frente às baixas registradas no ano. Andre Da Silva Cardoso explicou que a estratégia de manter o modelo de KTLO (\*Keep The Lights On\*) pretendia preservar essas vagas, mas destacou que a criação contínua de novos projetos paralelos nas equipes de KTLO — como a inserção de demandas de cartão em \*home equity\* — tem gerado uma sensação generalizada de esgotamento nos profissionais envolvidos.
  - **Lançamento de Contrato de Home Equity**: Andre Da Silva Cardoso informou sobre a realização de uma reunião rápida (\*micro room\*) com os departamentos jurídico e de \*pricing\* para sanar lacunas de informação e viabilizar a assinatura de um contrato de \*home equity\*. O esforço contou com a participação de Oli e Thaís, e Andre Da Silva Cardoso pontuou que a entrada de Eduardo Maçan trará maior direcionamento para a condução do tema.
  - **Avaliação de Desempenho das Atividades de KTLO**: Eduardo Maçan apresentou uma avaliação crítica sobre o desempenho das frentes de KTLO, destacando que o time de \*core components\* e o KTLO de \*auto\* estão indo muito bem, enquanto as frentes de \*home\* e \*insures\* situam-se nos patamares inferiores, com \*home\* abaixo de \*insures\*. Eduardo Maçan atribuiu 70% da responsabilidade pelo cenário ao perfil e à responsabilidade da engenharia — enfatizando a necessidade de profissionais seniores capazes de lidar com a ambiguidade —, e os 30% restantes à priorização de produto.
  - **Futuro do KTLO e Possível Transição para Modelo SRE**: Eduardo Maçan debateu a estratégia original de liberar gradualmente as equipes de KTLO por meio de automações para atuar em novas iniciativas, apontando eventuais falhas na estimativa de volume de trabalho. Como hipótese em discussão para o quarto trimestre e o ano de 2027, Eduardo Maçan mencionou a criação de uma equipe menor dedicada a KTLO global ou a formalização dessa atribuição em uma disciplina de SRE e \*DevOps\*, inspirada no modelo do Google, voltada à continuidade de negócios com menor contingente.
  - **Preparação para as Reuniões Mensais (Monthly Reviews)**: Eduardo Maçan orientou a equipe sobre a preparação intensa para as reuniões mensais (\*monthly reviews\*) da nova arquitetura de seguros e \*auto equity\* agendadas para a semana seguinte. As entregas incluem a atualização de backlogs solicitada a Nati para seguros e a Tati para \*auto equity\*, além da análise de indicadores de desempenho (KPIs e SLAs), com Eduardo Maçan assumindo a responsabilidade direta pela condução devido às férias de Gabi.
  - **Resultados e Melhorias na Esteira de Auto Equity**: Renan Santos apresentou um aumento de 20% na conversão da nova esteira de \*auto equity\* impulsionado pela resolução antecipada de débitos, evitando o descarte tardio de \*leads\* que possuíam apenas pendências dessa natureza. Renan Santos destacou que a automação e o cadastro manual de débitos funcionaram bem e reduziram os entraves operacionais iniciais.
  - **Fal വിവര and Problemas com a Política de IQ**: Renan Santos relatou problemas ocorridos com a validação de IQ (\*Information Questionnaire\*) na esteira de \*auto equity\*, decorrentes de desalinhamentos com o time de formalização e falhas de implementação na política. A política estava retornando valores genéricos (\*IQ = true\*) sem consultar fontes externas ou considerar adequadamente os parâmetros informados pelos usuários, resultando em retenções indevidas e quedas temporárias na conversão.
  - **Lições sobre Suposições e Alinhamento com Motores e Risco**: Eduardo Maçan reforçou a diretriz de evitar suposições sem validação prévia (\*"when you assume, you make an ass out of you and me"\*), destacando a importância de realizar \*double checks\* com especialistas do negócio antes de implementar regras automatizadas. Renan Santos esclareceu que o time de motores atua apenas aplicando a lógica solicitada via API, enquanto os verdadeiros proprietários das regras de política de contrato são as equipes de risco e formalização, lideradas por Bruna e André Bad Vícius.
  - **Impactos na Conversão e Correções na Esteira**: Renan Santos explicou que, após a identificação da falha, a equipe se reuniu com Bruna, formalização e motores para estruturar corretamente a regra de IQ, constatando a necessidade de ajustes manuais. Embora os percalços tenham gerado quedas na conversão semanal, a correção está sendo finalizada e será implementada, respeitando os cuidados operacionais em relação a deploys na sexta-feira à tarde.
  - **Burocracia em Processos de Deploy e Credenciais**: Rafael Poltronieri Xavier Borges manifestou insatisfação com a burocracia excessiva e a lentidão nos processos de aprovação para criação de credenciais e realização de \*deploys\*, citando um \*card\* aberto há mais de cinco dias que bloqueou atualizações na semana. Eduardo Maçan atribuiu parte da demora à sobrecarga de Zanon e Aurélio — exemplificada por um atraso de meses na obtenção de uma VPN para o México —, além de fatores relacionais decorrentes do isolamento da frente de seguros.
  - **Capital Relacional e Integração com a Creditas**: Eduardo Maçan argumentou que a baixa participação das equipes nas discussões gerais da Creditas, planejada inicialmente para focar na nova arquitetura isolada de seguros, limitou o capital relacional com gestores como Aurélio, Zanon e Edu. Eduardo Maçan destacou a necessidade de investir em maior integração com a empresa como um todo para superar barreiras operacionais e de aprovação.
  - **Qualidade de Documentações e Rejeição de Pull Requests**: Eduardo Maçan mencionou o relato de Zanon sobre a rejeição de um \*pull request\* (\*PR\*) devido ao uso de documentações geradas por inteligência artificial contendo lacunas e instruções incompletas. Rafael Poltronieri Xavier Borges argumentou que o tempo de espera para aprovação de aplicações padronizadas gera gargalos operacionais. Leandro Varella Tocachelis ponderou que os atrasos e o alto volume de comentários decorrem do fato de a documentação padrão definida nas ADRs não ter sido seguida rigorosamente na abertura do \*PR\*.
  - **Adoção do Harness nas Equipes**: Rafael Poltronieri Xavier Borges reconheceu que a adoção do \*Harness\* estava atrasada em relação à inteligência artificial, embora a velocidade de entrega das equipes tenha sido mantida, e afirmou o compromisso de cumprir a diretiva da empresa de alcançar 90% de adoção em setembro. Rafael Poltronieri Xavier Borges elogiou o suporte prestado por Daniel Gonçalves no auxílio aos times durante a transição.
  - **Mudança de Postura em Relação à Infraestrutura da Creditas**: Eduardo Maçan reforçou a necessidade de as equipes abandonarem a postura de meros clientes da infraestrutura da Creditas e assumirem um papel de coproprietários (\*co-owners\*) dos processos e da arquitetura. Essa mudança de mentalidade foi apontada por Eduardo Maçan como essencial para melhorar a fluidez nas aprovações, garantir a qualidade das entregas e evitar atritos na adoção de sugestões técnicas.
  - **Criação de Repositórios e Uso de RPAs em Python**: Eduardo Maçan relatou um alinhamento com Zanon para remover barreiras burocráticas relativas à restrição de criação de repositórios apenas para projetos em Kotlin. Ficou acordado que os repositórios para automações em Python (\*RPAs\*) e bases de conhecimento MDS poderão ser criados livremente no \`creditas.dev\` com templates em branco, permitindo que a engenharia aplique práticas estruturadas de desenvolvimento e garanta automações eficientes para o pós-vendas de seguros.
  - **Riscos de Segurança e Gestão de Credenciais**: Rafael Poltronieri Xavier Borges e Eduardo Maçan debateram os riscos de segurança associados ao tráfego de dados sensíveis e ao armazenamento local de senhas em navegadores por equipes de atendimento (\*BP\*), o que já gerou vulnerabilidades e fraudes operacionais. Eduardo Maçan sugeriu utilizar automações em RPA integradas a cofres de senhas (\*Vault\*) e interfaces centralizadas para isolar o acesso humano a aplicações críticas, prevendo uma reunião com Jonatas e o time de segurança para tratar dos riscos mapeados.
  - **Lembrete sobre Treinamento de Compliance**: Eduardo Maçan encerrou a reunião lembrando os participantes de concluírem o treinamento obrigatório sobre prevenção à lavagem de dinheiro, visto que o prazo está próximo do encerramento. Andre Da Silva Cardoso confirmou que todas as equipes sob sua responsabilidade já constam como regularizadas.
  - **Discussão sobre Respostas e Auxílio em Atividades**: Eduardo Maçan mencionou a intenção de utilizar recursos de nuvem para a execução de tarefas, ao passo que Leandro Varella Tocachelis afirmou já ter concluído as atividades e se ofereceu para compartilhar as respostas com os demais. Andre Da Silva Cardoso expressou preocupação quanto à necessidade de recorrer a colar nas perguntas, enquanto Eduardo Maçan pontuou que, embora houvesse a possibilidade de assistência externa, tal prática não seria adotada.
  - **Avaliação Positiva e Feedback sobre o Formato do Curso**: Renan Santos destacou como ponto positivo que o curso atual passou por uma redução considerável em seu conteúdo, contrastando com versões anteriores que eram excessivamente extensas e carregadas de textos e blocos de imagens que dificultavam a leitura. Renan Santos ressaltou que, embora a prova continue sendo muito fácil, o novo formato tornou-se mais direto ao ponto e facilitou o aprendizado. Diante disso, Eduardo Maçan sugeriu que o grupo forneça um feedback positivo aos responsáveis, propondo que essa abordagem mais objetiva seja estendida aos outros 20 cursos pendentes que o grupo precisa realizar.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=wPg34HgGFctOg4OUJXJ9DxIPOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis