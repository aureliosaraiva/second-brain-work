# **ð Observações**  

 ago. 27, 2026

## **Checkpoint Core Components & Cross l Modernização Arquitetura**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) <tulio.freitas@creditas.com> [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) <andre.paz@creditas.com> [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com.br) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Max Barroso](mailto:max.barroso@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) <ivan.francisco@creditas.com> [Victor Barros Maciel](mailto:victor.maciel@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Ana Brun](mailto:ana.brun@creditas.com.br) [Felipe Bergamin](mailto:felipe.bergamin@creditas.com) [Natasha Barros](mailto:natasha.barros@creditas.com) [Walace Silva](mailto:walace.silva@creditas.com) [~~Lucas Souza~~](mailto:lucas.souza2@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Miriam Komatsu~~](mailto:miriam.komatsu@creditas.com) [~~Chinnon Santos~~](mailto:chinnon.santos@creditas.com) [~~Leonardo Cruz~~](mailto:leonardo.cruz@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com)

Anexos [Checkpoint Core Components & Cross l Modernização Arquitetura](https://calendar.google.com/calendar/event?eid=ZHNzNmg1cTdvb2w1Nm51MTVqMGgxN3VqMGNfMjAyNjA4MjdUMTMwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Alinhamento Core Components l Novo Auto Equity](https://docs.google.com/document/d/1AIThuhFuoMZMvcm7uLXH3AAgoN-Nszz-9KUTXP_Tu_E/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?usp=drive_web&tab=t.17amv5kyp5yl) 

  
  

### **Resumo**

Discussão sobre o fluxo do garantidor e a arquitetura técnica com definição sobre a nomenclatura de tags.  
  
**Proposta de fluxo garantidor**  
O fluxo inicial do garantidor operacionaliza-se através da equipe comercial, integrando biometria e documentoscopia antes da formalização. A arquitetura atual prioriza a agilidade no processo de conversão.  
  
**Estrutura técnica e orquestração**  
A implementação de componentes modulares mantém a independência dos serviços diante de possíveis falhas de fornecedores. O orquestrador gerenciará regras condicionais para evitar retrabalhos operacionais em cenários de risco.  
  
**Manutenção das tags detalhadas**  
A definição estratégica estabeleceu manter as tags de venda cruzada detalhadas, garantindo a eficácia do atendimento comercial e a segmentação correta de risco conforme os perfis e históricos de pagamento.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Refinamento do fluxo técnico** O detalhamento técnico do fluxo do garantidor, incluindo integração com motores e biometria, requer alinhamento adicional entre os times de formalização e tecnologia para definir a solução ideal.

  

## **Alinhada**

  - **Trava de envio para garantidor** A trava de envio da proposta no portal de operações foi estabelecida, impedindo o avanço antes da coleta e anexação da documentação do garantidor pelo comercial.
  - **Definição do fluxo do garantidor** O fluxo do garantidor está definido para operar com coleta manual via comercial, seguida da execução da política de contrato e posterior análise pelo time de formalização, com tarefas disparadas em paralelo às etapas do cliente.
  - **Manutenção das tags de cross-sell** A lista de tags de cross-sell será mantida com o mesmo nível de detalhamento da esteira antiga, sendo apenas descartada a tag 'Store' por descontinuidade do produto.
  - **Sequenciamento de tarefas em testes** O modelo de execução de tarefas não sequencial foi mantido para a fase de testes, visando avaliar a experiência do cliente antes de decidir por uma eventual mudança para modelo sequencial.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=8J13u5nQPUt0oxPoEjFHDxIVOBEQAjIGCIoCIAAYBQg&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=8J13u5nQPUt0oxPoEjFHDxIVOBEQAjIGCIoCIAAYBQg&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Dalton Concencio\] Enviar Critérios Verificação: Disponibilizar as regras e exigências de parentesco utilizadas atualmente pelo time de formalização para a análise de risco.
  - \[Vitor Ribeiro, Bruna Iosimura\] Detalhar Fluxo Garantidor: Elaborar o mapeamento detalhado da jornada incluindo requisitos de biometria e coleta de dados. Esta documentação servirá para alinhar as necessidades com o time de motores.
  - \[Tatiana Nogueira\] Alinhar Esforço Desenvolvimento: Refinar o escopo de desenvolvimento técnico e consolidar o cronograma com os envolvidos. Apresentar os dados de esforço na próxima reunião.
  - \[O grupo\] Validar Solução Técnica: Participar do alinhamento na próxima terça-feira para definir os passos da arquitetura e as integrações necessárias.
  - \[Bruna Iosimura\] Enviar Fluxo Garantidor: Disponibilizar no canal o desenho detalhado do fluxo de proposta do garantidor.
  - \[Tatiana Nogueira\] Discutir Fluxo Atendimento: Debater com Lucas Combel e Renato sobre a estratégia de realizar tarefas de forma sequencial ou paralela no atendimento comercial.
  - \[Renan Santos\] Definir Política Garantidor: Finalizar as definições da política de garantidor para alinhar com o time de motores até a próxima terça-feira.

  
  

### **Detalhes**

  - **Fluxo do Garantidor - Proposta para a Primeira Entrega**: Tatiana Nogueira apresentou a proposta inicial para o fluxo do garantidor na primeira entrega, que ainda não prevê o autoatendimento autônomo pela clientela, operando por meio do time comercial que entra em contato e deriva para a formalização. A política é executada após a aprovação de crédito e antes da escolha da proposta, onde a pessoa cliente realiza documentoscopia e biometria enquanto, em paralelo, a equipe comercial coleta dados do garantidor, dispara link para biometria e recolhe documentos de identidade e residência via WhatsApp para anexá-los no portal de operações ([00:00:00](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.uy4waqd4r07)). Tatiana Nogueira destacou que, se a política de contrato resultar em Grayzone, o caso é direcionado ao time de formalização para aprovar, negar ou pendiciar ([00:02:37](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.5xhmvrhtbyjp)).
  - **Validação de Parentesco e Melhorias na Política de Garantidor**: Dalton Concencio levantou dúvidas sobre a origem da localização de propriedade, confirmada por Tatiana Nogueira como sendo da política já existente. Bruna Iosimura pontuou que a política deve permanecer a mesma, mas exige melhorias como a integração automática de biometria e documentoscopia ([00:03:36](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.hudvs8vq3c8c)). Como não há produtos de mercado para validar vínculos de parentesco de primeiro a segundo grau automaticamente, a validação inicial baseia-se na declaração da pessoa cliente, sendo confirmada posteriormente pela formalização ([00:04:33](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.yfoajt44t8vn)). Ronaldo Dias e Bruna Iosimura discutiram que essa atualização reduz a obrigatoriedade de validações telefônicas prévias pelo comercial, restringindo a atuação da formalização a cenários de alto risco ([00:05:31](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.qr6t7ly3ifru)).
  - **Cronograma de Entrega e Alinhamento de Esforços com o Time de Motores**: Vitor Ribeiro questionou o prazo de entrega e comentou que as regras via driver poderiam ser disponibilizadas na primeira quinzena de setembro, permitindo aprovações e recusas automáticas de fraudes ([00:05:31](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.qr6t7ly3ifru)). Tatiana Nogueira relatou conversas com Fernando para avaliar os esforços necessários no motor de regras e propôs refinar o escopo com a equipe na semana seguinte, buscando alinhar os cronogramas de tecnologia para viabilizar a entrega na primeira quinzena de setembro, antecipando a expectativa original direcionada ao quarto trimestre (Q4) ([00:06:51](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.1yhj1gevjsvq)).
  - **Arquitetura da Política de Contrato e o Papel do Orquestrador**: Renan Santos questionou se a biometria e a documentoscopia do garantidor ocorreriam diretamente na política de contrato, ao que Bruna Iosimura esclareceu que a política de garantidor funcionará como um bloco extra acoplado quando houver operação com garantidor ([00:08:52](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.f824zyupxi5y)). Renato Filippelli discordou dessa abordagem arquitetural por centralizar excessivamente as regras na política de contrato, sugerindo o uso de um step anterior separado para disparar a jornada em paralelo e garantir maior flexibilidade por meio do orquestrador ([00:10:32](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.v4mrz5neo0m8)) ([00:13:32](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.wegwpd40jziy)).
  - **Visão de Médio e Longo Prazo para a Experiência do Garantidor**: Flávio Costa Schechter questionou se o garantidor não deveria ser tratado desde o início como uma pessoa física idêntica ao titular, o que Tatiana Nogueira esclareceu estar planejado para o quarto trimestre (Q4), sendo a proposta atual um arranjo de curto prazo estruturado para ser implementado em até duas semanas ([00:11:32](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.wvle10gty1q7)). Ronaldo Dias e Tatiana Nogueira reforçaram que a adoção de suporte via backoffice ocorreu devido à incerteza sobre a adesão ao autoatendimento e à urgência de conversão na arquitetura atual, visando evitar retrabalho estrutural prematuro ([00:12:21](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.20fpo6fi7509)).
  - **Componentes e Separação de Responsabilidades Técnicas**: Bruna Iosimura argumentou que componentes modulares (documento e biometria) devem permanecer apartados para lidar com falhas de fornecedores, mas a decisão final de risco do perfil do garantidor (analisando machine learning, Know Your Customer e dados vinculados) deve ocorrer de forma integrada na etapa final junto com a pessoa cliente ([00:14:49](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.ggv2gj8vzf5u)). Renan Santos reafirmou que a política de contrato consolidará a decisão final, enquanto a coleta de dados pelo comercial antecederá essa etapa ([00:15:51](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.pnxf053eiri2)).
  - **Identificação de Veículo em Nome de Terceiros e Travas no MDO**: Felipe Lopes Cuore explicou que consultas prévias via Enfocar identificam se o veículo está em nome de terceiros, exibindo um alerta na linha do tempo para a atuação comercial. Renan Santos e Tatiana Nogueira confirmaram que o fluxo na nova arquitetura replicará essa identificação gerando uma tarefa automática para o comercial ([00:17:48](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.b6rmyrc9yh90)). Felipe Lopes Cuore enfatizou a exigência de uma trava no MDO para impedir o avanço sem a comprovação do garantidor, ponto reforçado por Tatiana Nogueira e Dalton Concencio, que acrescentou que contatos telefônicos adicionais da formalização ocorrem estritamente por motivos de risco e fraude, como em graus de parentesco de segundo grau ([00:18:52](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.bi9ugn9aju4c)).
  - **Estrutura de Coleta de Dados, Biometria e Fluxo Paralelo versus Bifurcado**: Renan Santos, Renato Filippelli e Ronaldo Dias debateram a modelagem técnica dos steps e da coleta de dados adicionais do garantidor ([00:20:56](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.y0qu2599dnud)). Renan Santos esclareceu que o processo incorporará campos e documentos complementares do garantidor sem descontinuar o fluxo principal ([00:23:30](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.xjervu776wsi)). Vitor Ribeiro propôs desenhar um fluxo detalhado em conjunto com Bruna Iosimura e a diretoria de motores para validação conjunta na agenda da terça-feira seguinte ([00:26:02](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.8rjotuuu3cn7)).
  - **Validação por Voz e Soluções de Mercado para o Garantidor**: Felipe Lopes Cuore sugeriu a criação de uma experiência para o garantidor gravar uma mensagem de voz com texto predefinido para auxiliar na validação de identidade e mitigação de fraudes, o que Ronaldo Dias avaliou como teoricamente viável mediante análise de prioridade ([00:27:20](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.yl65ab4bb17o)). Vitor Ribeiro e Bruna Iosimura informaram que avaliam uma solução de mercado com a Kelc para validação de device e do conhecimento da proposta, visando substituir ligações manuais e complementar a biometria e documentoscopia integradas à política ([00:28:40](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.ltje97wafzqp)).
  - **Orientações sobre o DUT e Experiência de Assinatura do Contrato**: Dalton Concencio lembrou que a consultoria deve orientar obrigatoriamente sobre a atualização do documento (DUT) em até trinta dias após o registro do gravame para evitar problemas no pós-venda ([00:34:03](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.mptwc2tbwioa)). Tatiana Nogueira e Felipe Lopes Cuore ressaltaram a necessidade de prever a experiência de assinatura para o garantidor, assegurando o recebimento da CCB principal e da cédula vinculada após a execução da política de contrato ([00:35:03](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.9nd1z97gcio8)).
  - **Granularidade e Nomenclatura das Tags de Cross-sell**: Renan Santos levantou dúvidas sobre a necessidade de manter diversas tags detalhadas de cross-sell (como autofim, refim do fim, Creditas store, payroll e antecipação salarial) ou se seria possível agrupá-las ([00:38:14](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.suwj8xhmz486)) ([00:40:31](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.l8pmimtot4d0)). Ana Brun e Flávio Costa Schechter argumentaram que o detalhamento é imprescindível para a experiência da clientela no pitch comercial e fundamental para que a área de risco aplique políticas segmentadas conforme o perfil e histórico de pagamento ([00:39:16](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.5zf6ighjxp5i)) ([00:41:25](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.q6u0ti2oad89)). Lilian Celeguim e Renan Santos acordaram manter a nomenclatura detalhada idêntica à da esteira antiga ([00:42:13](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.tksexrzcw44c)).
  - **Casos Complexos Envolvendo IQ e Troca de Papéis com Garantidor**: Felipe Lopes Cuore alertou sobre a existência de propostas com IQ que possuem garantidor cadastrado, impactando a experiência operacional. Dalton Concencio e Marcelo Rodrigues (Marcelinho) apontaram cenários adicionais complexos, como propostas de IQ com garantidor e situações em que a pessoa atua como garantidor e posteriormente transiciona para o papel de solicitante (ou vice-versa), assumindo dívidas anteriores, exigindo cenários específicos de teste ([00:44:01](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.vcmi2ra2gjci)).
  - **Análise de Execução Sequencial versus Paralela de Tarefas e Custos de Birô**: Tatiana Nogueira expressou preocupação de que a execução de tarefas em paralelo gere retrabalho caso uma análise recuse a operação enquanto outra ande simultaneamente ([00:45:31](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.i1v80kwcg3fy)). Ronaldo Dias, Felipe Lopes Cuore, Flávio Costa Schechter e Renan Santos debateram os impactos de capacity e custos de birô antifraude, avaliando se o modelo sequencial previne refações ou se o modelo paralelo otimiza o tempo ([00:46:37](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.i9zaxnj9mkls)) ([00:50:29](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.u97uyiaz0p10)). Marcelo Rodrigues (Marcelinho) e Renan Santos sugeriram que o orquestrador pode gerenciar regras condicionais para reter tarefas de mesa quando houver Grayzone ([00:48:25](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.70n38bc45bl)).
  - **Testes com Consultoria Dedicada para Validação de Experiência e Custos**: Ana Brun propôs aproveitar a alocação de um perfil de consultoria dedicada (FTE dedicado) para conduzir testes controlados e mensurar a reação da clientela (segmentos CLT versus empresariais) a fluxos paralelos versus sequenciais ([00:54:38](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.alqmglmmc51k)). Tatiana Nogueira concluiu que a decisão sobre a adoção do modelo sequencial e a apuração de custos desnecessários deve ser levada a um fórum dedicado com Lucas e o time de atendimento comercial antes do rollout geral ([00:53:35](https://docs.google.com/document/d/1WmLU7k5C47OIGpB6c9mtM2m84YcNH5lTqqHdtvLLKs8/edit?ouid=108913238464406425154#heading=h.ncmc9bxfm01f)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=8J13u5nQPUt0oxPoEjFHDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 27, 2026

## **Checkpoint Core Components & Cross l Modernização Arquitetura - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** Boa. Eh, eu separei algumas pautas para hoje. Tem uma terceira que não sei quem que colocou, mas eh eu coloquei hoje pra gente falar um pouco sobre o fluxo do garantidor,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Tatiana Nogueira:** eh pra gente alinhar com vocês se faz sentido o modelinho que a gente tá eh

**Felipe Lopes Cuore:** Yeah.

**Tatiana Nogueira:** definindo paraa primeira entrega. o fluxo de distrato, que foi um tema que surgiu aqui pra gente também viabilizar isso na nova arquitetura, mas não só olhando pro cenário de IKEA externo, né, mas olhando para qualquer outro possível cenário de distrato. E tem um outro tema de tags crossell. Precisamos de todas ou podemos agrupar. foi, não sei se foi o Renan que colocou isso aqui ou outra pessoa. Ah, Renan, imaginei. Então, de repente, a gente fala eh dessa t de crossel antes do fluxo de distrato, mas eh deixa eu compartilhar a tela aqui pra gente falar do fluxo do garantidor. Então, e aí legal que temos os pontos focais aqui para discussão. Eh, nessa primeira entrega aqui do fluxo do garantidor, o que que a gente tá prevendo? A gente ainda não está prevendendo eh seguir aquela nossa prioridade de estimular serviço.

  
  

### **00:01:18**

  

**Tatiana Nogueira:** Então, aqui a gente eh não disponibilizaria na primeira entrega pro cliente fazer isso sozinho. A gente disponibiliz eh disponibilizaria através do comercial, entrando em contato com o cliente e isso derivando pro time de formalização. Então, basicamente, que que a gente pensou? Eh, a gente tem a gente já, eu tô chamando de política de garantidor, mas eu não sei o nome dela, tá? Mas pelo que a gente viu aqui, ela roda já depois da aprovação de crédito, antes do cliente começar a jornada ali de escolher a proposta. Eh, e aí a gente, o cliente faria todas as etapas que a gente já tem hoje, então, documentoscopia, biometria, ele segue o fluxo dele, mas em paralela, a gente criaria uma tarefa ali eh pro time comercial para coletar os dados desse garantidor. Então, eh os dados e aí eu preciso até entender quais são esses dados que a gente precisa. eh disparar um link para eh esse garantidor fazer a biometria. Eh, ele enviar ali no WhatsApp mesmo esse documento de identidade e ser anexado no portal de operações. Eh, e quando necessário também pedir o documento de residência e também o o comercial, o consultor anexar no portal de operações. A gente tendo isso, rodaria a política, já puxaria para rodar a política de contrato.

  
  

### **00:02:37**

  

**Tatiana Nogueira:** É, e aí ela daria Grayzone, porque é um é o comportamento que a gente tem hoje pra garantidor. Dando Greyzone, já temos aquela tarefa que cai pro time de formalização para poder analisar o garantidor e aí ele pode aprovar, negar ou pendiciar que daí voltaria ali pro refluxo. Por que que eu coloquei essas duas caixinhas pontilhadas? Frente. discutir se tem oportunidade aqui da própria política, ao invés de da Grezone, ter alguma decisão automática aqui e mandar ali paraa frente, tá? Mas eh o que eu queria validar com vocês aqui é se esse fluxo funciona. Eh e aí depois se ele funcionar a gente entrar mais no detalhe aqui de quais são os dados que

**Paula Carolina Silva:** M.

**Tatiana Nogueira:** precisa, eh se tem essa oportunidade mesmo da gente automatizar.

**Ana Brun:** He.

**Tatiana Nogueira:** Acho que é isso. Queria ouvir o pessoal aqui de formalização, risco comercial. Não sei se tem alguém. É, tem também. Funciona assim,

**Flávio Costa Schechter:** Eu quero falar,

**Tatiana Nogueira:** pessoal. M.

**Dalton Concencio:** Ô Tati,

**Flávio Costa Schechter:** mas eu quero falar,

**Dalton Concencio:** eh,

**Flávio Costa Schechter:** mas eu quero falar na fila.

  
  

### **00:03:36**

  

**Dalton Concencio:** desculpe,

**Flávio Costa Schechter:** Eu quero ser o último. Mas levantei a mão para ser o último.

**Dalton Concencio:** não, acabei não levantando a mão. Eh, falei primeiro,

**Bruna Iosimura:** Dá, pode começar.

**Dalton Concencio:** não. Eh, ia só comentar uma dúvida primeiro. Quando a gente falou ontem, eu não tinha entendido que seria uma nova política de garantidor que rodaria. Eu tinha entendido que, eh, a localização de propriedade viria da política que já roda inicialmente mesmo e a gente consegue localizar isso e daí a partir dela que consultoria já saberia que solicitante não é

**Tatiana Nogueira:** É essa mesma.

**Dalton Concencio:** proprietário do veículo.

**Tatiana Nogueira:** É que eu não tô sabendo o nome dela, tá? Mas é essa mesmo.

**Dalton Concencio:** Ah, tá boa. Beleza, então. OK. Ah, a princípio acho que funciona.

**Bruna Iosimura:** Boa. Eu só ia trazer esse ponto, né, que a política deveria se manter a mesma. Ela precisa passar por algumas melhorias, né, porque hoje ela tá não tem, por exemplo, biometria integrada para garantidor.

  
  

### **00:04:33**

  

**Bruna Iosimura:** Isso deveria ser uma parte da decisão da política. A documentoscopia também não tá integrada de forma automática. E o ponto importante também, eu vi que o bichinho vai depois. Eh, e o ponto importante também é que, eh, assim, pra gente ter uma experiência completa, igual a gente para cliente, deveria tudo ser acontecer ali naquela política. Só que a gente não consegue confirmar o parentesco dele eh com o que a gente tem hoje. Não tem produto que confirme, por exemplo, relação de cônjuge. Então a gente teria que confiar na palavra ali do cliente garantidor, presumir que de fato tem um um parentesco de primeiro a segundo grau e essa validação ser confirmada depois por formalização, porque a gente não tem produto eh assim disponível que vai validar a maior parte desses vínculos, sabe? Então a gente vai assumir que aquele garantidor a gente tá com garantidor de operação, sabe? É só um ponto aqui, mas por mim eu entendo que tudo bem, porque desde que formalização vai lide depois.

**Ronaldo Dias:** Então,

**Vitor Ribeiro:** Bom,

**Ronaldo Dias:** só para morrer de certeza aqui,

**Vitor Ribeiro:** ส

**Ronaldo Dias:** eh, então a gente pode automatizar alguma parte do trabalho via política, mas ainda assim por essa questão do vínculo,

  
  

### **00:05:31**

  

**Bruna Iosimura:** Isso.

**Ronaldo Dias:** a gente vai ter que air por formalização para dar esse esse cheque parentesco,

**Bruna Iosimura:** Exato. E aí, até para complementar,

**Ronaldo Dias:** né?

**Bruna Iosimura:** Ronaldo, um ponto importante. Hoje formalização faz boa parte do dos contatos ali com o garantidor. Comercial faz o contato telefônico com ele para confirmar da operação, porque a política ela tá bem desfazada. é uma política que não tem biometria, com muitoscopia integrada, formalização acaba fazer validação telefônica para alguns clientes, porque a gente não tem todos os pontos de risco dentro da política.

**Eduardo Maçan:** M.

**Bruna Iosimura:** Mas se a gente atualizar a política e biometria e documentoscopia passarem a ser uma parte dela, a gente já quebra essa essa obrigatoriedade de validação de comercial e deriva risco só paraa formalização validar quando for tipo de fato alto risco, sabe? A gente muda a forma como a gente olha garantidor.

**Vitor Ribeiro:** Qual que é a expectativa, Tati? De o Renato colocou aqui no chat que a política deve receber essas informações, provavelmente via driver, né? eh quando que vocês vão disponibilizar esses dados, até pra gente se preparar aqui com o time de na parte estratégica da regra para passar para autores, alinhar as datas, pra gente conseguir eh fazer acontecer, porque já respondendo ali de decisão, eu imagino que sim, a gente consegue até acho que aprovar uma parte automaticamente aí, acho que a gente tem uma oportunidade eh de utilizar alguns birô para validar o parentesco, né?

  
  

### **00:06:51**

  

**Vitor Ribeiro:** E tem oportunidade pra gente recusar automaticamente, né? Infelizmente, mês passado a gente acabou tomando uma fraude por conta desse processo de garantidor sem manual. Eh, então acredito que tem oportunidade para negar automaticamente também.

**Tatiana Nogueira:** Tá. Ontem eu falei com Fernando, falei:"Fernando, vamos avaliar se tem algum algum esforço do lado de motores." Então, a gente ainda não sabe e aí, pelo que eu tô vendo aqui, vai ter, né? Eh, então aí e tem que ser priorizado, tá? Eh, a gente também ainda vai priorizar aqui o desenvolvimento do nosso lado. Provavelmente devemos refinar na semana que vem com o time. Eh, então a gente tem que casar as datas para essas coisas andarem juntos, tá?

**Vitor Ribeiro:** Você acha que é a primeira quinzena de setembro

**Tatiana Nogueira:** Juntas.

**Vitor Ribeiro:** agora?

**Tatiana Nogueira:** Ah, eu gostaria, né? Espero que sim.

**Vitor Ribeiro:** Não,

**Tatiana Nogueira:** Mas eu acho que dá sim,

**Vitor Ribeiro:** porque a gente trabalha com autores aqui para entregar na primeira quinzena de setembro.

**Tatiana Nogueira:** tá? Não, acho, vamos combinar essa data, mas assim, eh, a expectativa era sair em Q4 e aí assim, para vir o resultado é importante que seja na primeira quinzena, assim, tá?

  
  

### **00:07:54**

  

**Tatiana Nogueira:** Aí assim, a gente vai refinar semana que vem com o time, daí eu posso semana que vem trazer uma data aqui do lado de tec aqui, o nosso esforço. E aí o Fernando também eh traz o esforço aqui do lado de motores e a gente casa as datas. Se desse antes do dia 15, seria até melhor, mas aí eu já não sei se se dá, porque tem até um feriado aí no meio.

**Flávio Costa Schechter:** quer falar aí, Renan?

**Renan Santos:** Posso falar? Eu ia, eu queria entender só essa questão da política ali, tá? Porque a gente tá falando de duas políticas. Tem a política de garantidor no começo, no um, e a política de contrato no três ali. A política do um, ela é para identificar se é um garantidor, se é não dono. Aquela política não dono, que é o nome que a gente tem lá, eh, ela não precisa de input novo nem nada, ela ela já sabe o que ela sabe para identificar. Ali a gente não muda nada, certo? que a gente tá comentando aqui de ter biometria, ter documentoscopia do garantidor, seria na própria política de contrato hoje, né? Ou vocês estão imaginando uma nova política igual a gente tá fazendo com os outros?

  
  

### **00:08:52**

  

**Bruna Iosimura:** Ah, não. Boa, Renan. Eu vou só, gente, Flávio vou pular rapidinho. Eh,

**Eduardo Maçan:** Yeah.

**Bruna Iosimura:** a gente tem uma política de garantidor hoje, né, que ela é apartada da de contrato, da todas, né? E aí quando até quando colocou ali no ponto um, isso, ela roda manualmente e aí que que deveria ser feito, né? Acho que o per depois pode falar que a gente tá combinando aqui o jogo junto com formalização, eh, a gente ligar essa política de garantidor na de contrato. Então, vamos colocar aqui ali o objeto foi coletado de que a o veículo tá em nome de terceiros, né? Aí, nessa política de validação de proprietário, quando a gente entender que tá em nome de terceiros e se confirmar o garantidor, então o cliente vai lá e fala:"É operação garantidor, eu confirmo que o garantidor é meu pai, é um parente de primeiro grau. Ter essa confirmação, a gente roda essa outra parte da política de contrato seria o garantidor." Então, é possível colocar isso, isso que o Vitin falou ali, o objeto, né, da análise política de contrato.

  
  

### **00:09:43**

  

**Bruna Iosimura:** Hoje ela é totalmente apartada, mas a gente poderia colocar ela no mesmo na mesma política, tá? Mas ela existe uma política apartada

**Renan Santos:** Mas mais mas mais uma dúvida só aqui, tá? esse colocar na mesma política,

**Bruna Iosimura:** hoje,

**Renan Santos:** eh, eu aciono a política de contrato, ela vai acionar de garantidor e resolver tudo internamente ali. ou eu teria que acionar de coridor para gerar insumo para de contrato.

**Bruna Iosimura:** não. E você vai treinar só de contrato e aí vai vir como, por exemplo, ela vai ser um objeto como se fosse um extra de quando tiver operação com garantidor. Então vamos supor que não tem operação garantidor, ela chama o que ela tem hoje que é o pertilowan normal. É operação garantidor, chamou fortila, dados do cliente, né? Porque a gente precisa validade também, mas o bloco de garantidor é como se fosse um bloco extra, sabe?

**Vitor Ribeiro:** É, e aí eu imagino eu imagino que seria a gente comentaria esses dados do garantidor via driver que o Renato comentou e executaria essas validações dentro da política de contrato.

**Renan Santos:** É boa.

**Vitor Ribeiro:** Ah.

  
  

### **00:10:32**

  

**Renan Santos:** Eu pergunto mais para saber se não é uma step a mais que teria que existir ali para rodar. Então não, vai ser direto na política de contrato.

**Renato Filippelli:** Pessoal,

**Renan Santos:** Fechou?

**Renato Filippelli:** eu acho que essa estratégia não é muito boa não, pensando pensando em arquitetura, tá? Porque a gente precisa separar essas responsabilidades. Porque eu digo, se fosse um step antes, a gente conseguiria disparar em paralelo a jornada do garantidor. Então, o comercial conseguiria entrar em contato. Eh, isso estando dentro da política de contrato hoje, ela já tem um escopo muito grande. Então, a gente vai ter que criar regras de negócio manualmente para conseguir lidar com cenários. Se for eh, pensando em arquitetura, tá? Se for um step, como o Renan trouxe, a gente consegue separar isso e flexibilizar caso a gente queira mudar as coisas de lugar para outro produtos. Então, minha sugestão seria a gente pensar nesse cenário, tá? mais médio longo

**Flávio Costa Schechter:** Eu vou, eu tava, tava ficando pro final, mas agora vou falar. Col, foi mal.

**Renato Filippelli:** prazo.

**Flávio Costa Schechter:** Eh, não, porque a minha dúvida e aí talvez seja mais

  
  

### **00:11:32**

  

**Eduardo Maçan:** Так.

**Flávio Costa Schechter:** teórica, eh, mas a gente não devia tá, a gente tá falando da nova arquitetura, a gente não devia tá pensando de maneira completamente diferente, né? Tipo, garantidor é um é uma pessoa física igual o proprietário. A gente não deveria estar bolando toda uma experiência automatizada para ele, né?

**Tatiana Nogueira:** Ah,

**Flávio Costa Schechter:** É,

**Tatiana Nogueira:** isso vai vir em Q4. A gente só tá,

**Flávio Costa Schechter:** beleza. Tá bom.

**Tatiana Nogueira:** essa é uma proposta de quiqueen para em duas semanas no máximo tá de pé,

**Flávio Costa Schechter:** Tá bom. Por isso que eu por isso que eu ia falar no final.

**Tatiana Nogueira:** entendeu?

**Flávio Costa Schechter:** Beleza. Então tá respondido.

**Tatiana Nogueira:** É, mas a gente quer criar um componente do garantidor que daí ele vai ter a experiência para fazer a biometria,

**Renato Filippelli:** Ma

**Flávio Costa Schechter:** É,

**Tatiana Nogueira:** né? Tudo isso.

**Flávio Costa Schechter:** é porque é uma pessoa física igual o cliente, né?

**Tatiana Nogueira:** Isso.

**Flávio Costa Schechter:** E aí você pode ter uma política depois que só trata diferente os caras, né?

  
  

### **00:12:21**

  

**Flávio Costa Schechter:** Mas enfim. É, eu não sei, eu não sei se o que a gente tá discutindo aqui de criin outra direção, depois vai ter que voltar e pegar a direção certa, outra coisa você já ir na direção certa, mas andar um pouquinho, né?

**Ronaldo Dias:** Eh, o o Flávio, acho que aqui o caminho que a gente tá indo é dar suporte via backofice, porque a gente precisa ter menos cuidado de experiência, digamos assim, porque para uso interno, né? o a pessoa que interna aqui que vai interagir com com o cliente. Mas o ideal é que sequência dos fatos, né, o fluxo, a jornada como ela acontece, política, tudo isso teria que ser igual na versão final. Acho que o mundo ideal é, ao invés de eu coletar via consultor, que a gente tá se propondo aqui, na versão final, eu fazer essa coleta de dados e e checagens e autoserviço, mas o restante a mecânica deveria ser mais definitiva.

**Tatiana Nogueira:** É, é.

**Ronaldo Dias:** É ruim a gente ter um retrabalho grande aqui nesse ponto.

**Tatiana Nogueira:** E a gente e a gente tomou essa decisão só porque a gente não

**Renato Filippelli:** Eh

**Tatiana Nogueira:** sabe o quanto o garantidor vai fazer esse fluxo via auto serviço. Então, e a gente tá precisando correr aqui com conversão na arquitetura atual, né?

  
  

### **00:13:32**

  

**Tatiana Nogueira:** Então, a gente sabe que comercial eh vai funcionar. Eh, então foi por isso, tá?

**Renato Filippelli:** Só um ponto, pensando em médio a longo prazo, pessoal, de novo, eh, eu entendo que não deveria estar na numa política de contrato isso, tá? e sim no step fora e ele ser elegível para trigar um novo processo ou uma nova jornada ou um novo atividade pro consultor. Eu acho que a gente não tá seguindo uma evolução médio a longo prazo se colocar na mesa política de contrato existente hoje, porque hoje, se a gente colocar lá, a gente vai criar regras técnicas para derivar para outros steps e regras de negócio que não faz sentido estar eh no backend do produto do auto equity. Ele poderia estar no orquestrador de novo, né? Qual que é a ideia do orquestrador? a gente conseguir mudar etapas e e evoluir eh processos cross produto. Se a gente joga essa responsabilidade pro orquestrador, a gente consegue flexibilizar, né, longo prazo as chamadas antecipar mais para frente, esquipar. Então eu já pensaria nessa estratégia, tá?

**Felipe Lopes Cuore:** reagir M.

**Bruna Iosimura:** É, eu ia só reagir esse ponto do Renato e acho que são duas coisas diferentes,

  
  

### **00:14:49**

  

**Felipe Lopes Cuore:** M.

**Bruna Iosimura:** né? A gente tem a parte de orquestrador que seria de componentes, né? documento, biometria, isso poderia continuar apartado. Eu acho que faz super sentido, porque são coisas que o cliente pode de fato agir. Então, por exemplo, ah, biometria que deu eh eh ali a nossa máxima tentativa, biometria que deu eh falhou na live ou vai precisar mudar de fornecedor. Isso a gente então componente que faz super sentido, mas a decisão final ali, por exemplo, do perfil do do garantidor é muito partido com a do cliente. Então, vai olhar ML, vai olhar QIC, vai olhar e dados e vinculados, vai olhar e residências por caso. Então acaba muito parecido. Por isso que faz sentido as decisões ali que são o BAS, aquele juntão de decisões que vão eh mini critérios ali de decisão de risco, prevenção, eles são na etapa final, mas acho que vale um papo apartado pra gente pensar nisso juntos, porque são componentes e o o todo.

**Renan Santos:** Eu

**Bruna Iosimura:** Mas acho que vale a gente marcar um papo melhor assim pr definir como que vai ser e tal, porque para mim ainda é muito claro ter componentes, mas a política rodar depois, sabe?

  
  

### **00:15:51**

  

**Renan Santos:** vou eu vou falar disso também, aproveitar aqui que era desse assunto. Eh, acho que Renato, o ponto ali é que o que vai ficar na política de contrato agora é a decisão mesmo. Então, tá correto? É a política de contrato que tem que fazer. ela não vai derivar um componente novo, não vai fazer nada novo, nenhum nenhuma fase nova pro usuário, nem pro comercial ali. Eh, o que daria para adiantar, que é o que que é o teu ponto ali, seria talvez eu que tá no item dois, né? Eu vou fazer essa coleta de dados. Então isso já tem que acontecer antes. É o orquestrador ali e sugerindo coleta de dados pro pro comercial coletado garantidor. Isso antes de rodar a política de contrato. Eh,

**Renato Filippelli:** ó

**Renan Santos:** isso a gente já tá prevendo para ter no na no próprio backoffice ali, tá? ou uma tarefinha, vamos dizer assim, a mais ali pro comercial fazer. Depois de rodar tem poderia ter uma segunda etapa que é de validação para que é a confirmação que a Bruno, acho que a Bruno comentou, formalização liga, né, pro cliente ou alguém liga pro pro cliente, não, pro garantidor para confirmar se ele tá ciente da operação e tudo mais.

  
  

### **00:16:49**

  

**Renan Santos:** Essa confirmação, isso poderia acontecer antes da política de contrato também. a gente teria que ter toda essa confirmação, isso tudo feito, por de contrato, aí tá certo, ela tem que conetar todos os dados do garantidor da pessoa para para decidir se a operação vai pra frente. Acho que o que falta aqui no meio no meio do do caminho é uma etapa de essa etapa de confirmação. Se for o próprio comercial que vai fazer essa etapa de confirmação e não formalização, já tá no item dois ali. No item dois, no coleta, ele já poderia fazer confirmação. Se for formalização, aí precisa de um segundo passo antes da política lá, que é uma tarefa a mais, não é? Não é a mesma tarefa de formalização de análise lá, é uma tarefa a mais aqui pra coleta que a gente pode rodar antes, tá? Isso pode ter. E aí esse caminho de ter uma política própria de berometria, eu entendo que faz mais sentido ela ficar separada quando tiver experiência do cliente, cliente fazendo, subindo todos os dados. Aí eu posso rodar uma política de do garantidor que já analisa todos esses dados do garantidor antes de ir paraa formalização. Aí dá para

**Felipe Lopes Cuore:** Minha dúvida era essa.

**Renan Santos:** fazer

  
  

### **00:17:48**

  

**Felipe Lopes Cuore:** Eh, hoje só dar um passo para trás, tá? De fluxo. Como a gente facilita a experiência pro comercial? A gente roda uma consulta da Enfocar. que adivida proprietário antes da política de contrato, justamente para consultar a propriedade do do veículo. Quando a gente tem o retorno que o que a propriedade do veículo não tá no nome do cliente, sobe uma mensagem na linha do tempo para ficar registrado pro comercial. Eh, aí beleza, o comercial vai lá e toma a ação. Eh, aí quando chega pra gente, já chega com o não dono, a gente puxa manualmente a do garantidor. Beleza? Na nova arquitetura, é possível fazer essa pesquisa e jogar ou atividade ou uma um alerta pro time comercial antes de fazer a pasta. Eh,

**Renan Santos:** É o é o mesmo processo.

**Tatiana Nogueira:** Mas é isso.

**Felipe Lopes Cuore:** era justamente,

**Renan Santos:** Essa política de não dono é exatamente a mesma da estera antiga lá que a gente identifica.

**Felipe Lopes Cuore:** tá

**Tatiana Nogueira:** É,

**Felipe Lopes Cuore:** bom?

**Renan Santos:** Aí a diferença é que a gente não tem a linha do tempo, né? Mas a gente vai identificar, vai conseguir marcar que é um não dono pro comercial como for atender.

  
  

### **00:18:52**

  

**Renan Santos:** O ponto é que não necessariamente vai cair automaticamente pro comercial.

**Renato Filippelli:** Так.

**Renan Santos:** Acho que é o ponto pra gente decidir também. Quando for não dono, eu já derivo um comercial ou

**Tatiana Nogueira:** é que é o que a gente colocou aqui. Eu vou ver aqui que é não dono.

**Renan Santos:** aí

**Tatiana Nogueira:** Eu mando uma tarefa pro comercial pegar lá o que precisar, né?

**Felipe Lopes Cuore:** Tá aí o meu ponto.

**Renan Santos:** a daí daí tem que ser uma deriva automática, não passo nem por Ja.

**Tatiana Nogueira:** Isso não. E aí, na verdade tem até um ponto de definição aqui eh com comercial,

**Renato Filippelli:** S

**Tatiana Nogueira:** é em qual etapa que a gente dispara isso aqui, né? Eh, pro garantidor, se a gente faz em paralelo, espera o cliente fazer tudo ali até chegar eh na tela de resumo, né? Acho que isso eu também queria definir e aí entender com risco aqui também quais são os dados que a gente tem que pegar desse

**Felipe Lopes Cuore:** Meu ponto também é hoje tem um bloqueio no MDO.

**Tatiana Nogueira:** garantidor.

**Felipe Lopes Cuore:** o comercial não sobe e passa se ele não comprovar eh ou se ele não anexou um garantidor ou se ele não comprovar que ele confirmou a titularidade realmente o cliente ou vai fazer a transferência ou o Detran tava desatualizado na consulta.

  
  

### **00:19:48**

  

**Tatiana Nogueira:** É

**Felipe Lopes Cuore:** Eh, então teria que ter essa trava nessa tarefa.

**Tatiana Nogueira:** sim. Isso vai ter que acontecer até eh antes da política de contrato rodar.

**Felipe Lopes Cuore:** Exatamente.

**Tatiana Nogueira:** A gente coloca essa trava. Uhum. Perfeito. Eh, fala aí, Renato. Eu ia falar outra coisa, mas Ah,

**Renato Filippelli:** Não,

**Ronaldo Dias:** Acho que é o D.

**Renato Filippelli:** acho que ali.

**Tatiana Nogueira:** dá.

**Dalton Concencio:** Não, eu só ia complementar que essa questão da coleta de dados, ela é sempre feita pela consultoria primeiro, exatamente por conta desse fluxo do envio da pasta.

**Renato Filippelli:** Perdão.

**Dalton Concencio:** Quando a gente fala de contato da formalização, é mais mesmo por questões de risco e fraude, né? Porque garantidor tem um volume maior de pessoas se passando pela outra. Então, por isso que a gente acaba fazendo um contato a mais para fazer essa confirmação. Eh, não acontece sempre, mas a gente tem perfis específicos, né? Então, por exemplo, quando é grau de parentesco de segundo grau, daí obrigatoriamente tem que ligar. Eu posso enviar essas regras para vocês depois, não é? Não é um não tanto para estender agora, mas é existe essa necessidade mais por risco e não pela coleta de dados, tá?

  
  

### **00:20:56**

  

**Dalton Concencio:** M.

**Eduardo Maçan:** M.

**Renato Filippelli:** Boa, pessoal. Então, na verdade, eu tinha entendido de errado. Então, né, no um, ele já vai bifurcar ali a avaliação do garantidor, né? Aí chegando na de contrato que ele vai rodar a regra única. Acho que foi isso que que eu entendi com a explicação do da Bruna e do Renan. Eh, o cliente hoje ele informa que qual que é o gatilho pra gente saber que é garantidor. Tem no lead, entendo eu, né, alguma coisa,

**Renan Santos:** Tem

**Renato Filippelli:** mas ele preenche os dados do garantidor.

**Renan Santos:** for,

**Renato Filippelli:** Qual que vai ser o trigger de alguma coisa buscar o

**Ronaldo Dias:** Nice.

**Renato Filippelli:** garantidor?

**Renan Santos:** a gente tem o lead form que o cliente pode informar se ele é o dono do veículo ou não, mas ele pode mentir também. Então a gente não confia nesse nessa informação 100%. para todo cliente a gente va dessa política de não dono, que é uma política que eu não sei o detalhe dela, quem quiser explicar onde que ela busca, mas ela vai descobrir quem que é o dono do cliente e vai marcar pra gente se ele é o titular ou não.

  
  

### **00:21:51**

  

**Renan Santos:** E não sei se ele chega a mostrar aqui, não mostra o gal de parentesco, esse é o ponto, tá? Eu sei que ele não é o titular. Aí para eu confirmar se ele conhece o titular do veículo, se é um parente dele, se é alguém que tá eh que é próximo dele ali e a gente consegue seguir que operação, é ligação, tem que é contato com o cliente. A gente vai informar para ele, ó, identificamos aqui que o veículo não tá no teu nome. Para você seguir cooperação, você tem que transferir pro teu nome ou eh essa pessoa tem que ser parente próximo lá, enfim, tem uma regra ali de parentesco para e ela tem que est ciente, tem que pegar os dados dela, enfim, que daí é o processo com garantidor. com essas opções que

**Renato Filippelli:** Aí,

**Renan Santos:** tem

**Renato Filippelli:** possivelmente pega o contato da pessoa, se for entrar pelo pela pessoa que entrou com a proposta.

**Renan Santos:** todos os dados. Você tem que pedir todos os dados da pessoa, o endereço eh dessa pessoa que é o dono do veículo, titular do

**Renato Filippelli:** E a gente vai precisar rodar políticas em cima de biometria,

**Renan Santos:** veículo.

**Renato Filippelli:** documentoscopia ou só

**Ronaldo Dias:** Tem que rodar a política para validar também,

  
  

### **00:22:41**

  

**Renato Filippelli:** coleta.

**Ronaldo Dias:** tá? Para ver se ela tá, porque só o resultado da da biometria ali vai da Sero, da único, não é o suficiente pra gente dizer que tá aprovado. Então, teria que rodar a política. Mas aí eu entendo que a política é a mesma, né?

**Renato Filippelli:** É, é, é, é, é assim, política é mesma,

**Ronaldo Dias:** Eh,

**Renato Filippelli:** mas pra gente conseguir trigar a política, a gente tem que ter um fluxo específico, né? Acho que é mais isso.

**Ronaldo Dias:** exato,

**Renato Filippelli:** É um fluxo subfurcando pro garantidor,

**Ronaldo Dias:** exato.

**Renato Filippelli:** que ele pode, por enquanto ser operação assistida, né? Mas falando a nível de orquestrador, tem as etapas desse desse cenário que é biometria,

**Ronaldo Dias:** É uma,

**Renato Filippelli:** OTP,

**Ronaldo Dias:** é,

**Renato Filippelli:** não sei,

**Ronaldo Dias:** é, acho que é o TP, não,

**Renato Filippelli:** não foi foi um exemplo.

**Ronaldo Dias:** mas é uma é uma biometria específica do garantidor para não confundir, porque pode ser que o garantidor, acho depende como a gente modelar o fluxo aqui, eu acho que não aconteceria, tá? Mas eh, vamos dizer que a gente paralelizou tudo aqui, né?

  
  

### **00:23:30**

  

**Ronaldo Dias:** pensando numa jornada futura de autosserviço, eu vou ter uma biometria do participante principal, do solicitante, e vou ter uma do garantidor. Isso tem que estar bem materializado de forma independente a coleta e validação, eh, em steps bem específicos, bem separados, eu acho.

**Renan Santos:** Só um ponto aqui antes, eh, não é necessariamente uma bifurcação, tá? Eh, todas as outras steps vão vão ter que acontecer igual o cliente vai ter que formar todos os dados dele também, eh, bibliometria dele. e tudo vai ser uma step a mais, tá? Eu vou ter tudo mais uma step de coleta de dados do garantidor. Coleta de dados e documentos do garantidor. Eu falo uma aqui e agrupando, tá? Pode ser que eu queira ter uma etapa para coletar, uma etapa para validar, eh, enfim, são steps a mais ali, tá? Mas ele

**Renato Filippelli:** Mas não é não é a pessoa que tá preenchendo,

**Renan Santos:** continua,

**Renato Filippelli:** né, Ren? Acho que é esse ponto. A gente precisa separar o principal do

**Renan Santos:** não, isso é, então, mas isso que eu falo, é uma step a mais. Na prática, eu vou ter no backoffice um outros campos lá de endereço,

  
  

### **00:24:20**

  

**Renato Filippelli:** garantidor.

**Renan Santos:** de eh dados pessoais, são dados do garantidor. Eu vou ter que subir o documento do garantidor além do documento do solicitante. Os todos os documentos ali, enfim, não sei quais são, eh, se são todos. E é as as duas coisas, tá? Eu não tenho uma bifurcação nesse nesse nesse

**Renato Filippelli:** É, na verdade você tem o o principal é eu tô pensando de fato tecnicamente tem um caminho que vai precisar ir para um lado ou pro

**Renan Santos:** processo.

**Renato Filippelli:** outro pra gente conseguir ir para um lado, pro outro garantidor ou

**Renan Santos:** É que não é um lado outro.

**Renato Filippelli:** principal.

**Renan Santos:** Eu vou ter os dois. Eu tenho o principal e eu tenho o segundo eh

**Marcelo Rodrigues (Marcelinho):** É,

**Renato Filippelli:** Hoje a gente tem um só.

**Marcelo Rodrigues (Marcelinho):** é só um if,

**Renan Santos:** solicitante,

**Marcelo Rodrigues (Marcelinho):** na verdade é só um ifenato,

**Renato Filippelli:** Não, mas hoje a gente tem um só.

**Marcelo Rodrigues (Marcelinho):** tipo isso não,

**Renato Filippelli:** Hoje a aplicação não olha nada de de principal e garantidor. A gente vai precisar burcar

**Renan Santos:** certo?

**Marcelo Rodrigues (Marcelinho):** mas é um if, tipo, sempre vai continuar o fluxo atual,

  
  

### **00:25:09**

  

**Renato Filippelli:** isso.

**Marcelo Rodrigues (Marcelinho):** mas se tiver garantidor também valide esse outro. Também faça coleta adicional.

**Renan Santos:** É,

**Ronaldo Dias:** também faço esses, abre esses outros

**Renan Santos:** é parecido com o renda de residência que a gente tem que a gente tem exenção.

**Renato Filippelli:** Abre outras steps. Não, mas eu eu tô no na pegada do Ronaldo de ser outro step

**Ronaldo Dias:** steps.

**Renan Santos:** Abre outra distância. Isso é isso.

**Renato Filippelli:** mesmo.

**Renan Santos:** É que é que quando você fala bifurcada entender que eu vou só para um lado e vou esquecer o outro do principal.

**Renato Filippelli:** Eh, não, eh, paralelo, desculpa.

**Renan Santos:** SP

**Renato Filippelli:** Bifurcar vai ter duas jornadas, né? O a normal e isso aí.

**Ronaldo Dias:** E aí volta no final pro ponto de encontro.

**Renato Filippelli:** Aí eh unifica no mesmo

**Renan Santos:** é que você tá pensando lá na frente com uma experiência que o garantidor teria uma jornada dele para ele colocar os dados.

**Renato Filippelli:** local.

**Renan Santos:** Aí sim, aí eu concordo que seria tipo jornadas paralelo com pessoas diferentes, mas aí mas nem enfim nem lá eu acho que ele vai ser tão tão separado assim, mas lá a gente fala depois

**Renato Filippelli:** Mas eu assim, a gente tem que estruturar pensando médio e longo prazo.

  
  

### **00:26:02**

  

**Renato Filippelli:** Acho que é essa a importância, né, para conseguir evoluir para isso.

**Eduardo Maçan:** Bom, tudo que a gente puder consultar antes e guardar o status para evitar uma duplicação de consulta ou uma criar grandes monolitos, né, cheios de de coisas ali, vai ajudar bastante na flexibilidade que a gente quer construir. M.

**Vitor Ribeiro:** Tá, eu vou preferir dar uns passos para trás. Vou alinhar aqui com a Bruna pra gente montar um fluxo mais detalhado para ter uma visão melhor de como tão as coisas, porque eu tô percebendo aqui que o conhecimento tá muito na cabeça das pessoas e para mim confesso que tá um pouco complexo juntar esse quebra-cabeça. Então, junto com a Bruna aqui, formalização, acho que pode ter diretoria de motores provavelmente de vocês também para entender melhor esse fluxo e ver qual que é a melhor eh solução, tá bom? até para passar para vocês, ah, a gente precisa de biometria,

**Tatiana Nogueira:** Boa.

**Vitor Ribeiro:** quais dados do cliente, quais que vão ser as decisões, enfim, tá bom?

**Tatiana Nogueira:** Ótimo. Podemos combinar na agenda de terça-feira que vem com o time de motores se vocês apresentarem isso, que daí a gente eh tangibiliza lá, né, melhor, põe os pingos nos IS e aí já motores também já eh identifica ali o que que precisa fazer,

  
  

### **00:27:20**

  

**Vitor Ribeiro:** Vamos tentar. Eu acredito que dá, mas eu confirmo para você mais tarde.

**Tatiana Nogueira:** tá? Tá bom.

**Felipe Lopes Cuore:** Gente, uma dúvida se é possível, se não é possível também que ajudaria na construção desse desse fluxo. Eh, essa parte da validação do comercial, seria possível criar uma experiência pro garantidor gravar uma mensagem de voz eh com o texto que a gente definisse, porque aí, por exemplo, a gente poderia criar uma tarefa na nova arquitetura paraa validação dessa mensagem de voz, sabe? que assim, às vezes o garantidor eh não vou entrar muito no detalhe de risco, mas ele pode ter a biometria, mas aí os dados às vezes não estão batendo. Ele pediu pro pai fazer a biometria, não explicou o porquê. E aí a mensagem de voz, às vezes a gente consegue até identificar às vezes uma pessoa de 70 anos com uma voz de 18 ou algo assim. Eh, seria possível criar isso na experiência com um texto do que que a gente precisa nessa mensagem de voz? Só curiosidade mesmo, que poderia pensar numa experiência eh para tirar necessidade de alguém parar e ligar, sabe?

**Ronaldo Dias:** possível. É, aí é só a gente entender impacto prioridade, porque é um componente um pouco mais diferente do que a gente tem até então, mas em teoria sim,

  
  

### **00:28:40**

  

**Bruna Iosimura:** Pessoal, eu ia com quer

**Ronaldo Dias:** tá?

**Vitor Ribeiro:** É, não sei se ia falar da mesma coisa, mas tem uma solução de mercado que a gente tá avaliando com a Kelc,

**Bruna Iosimura:** falar

**Vitor Ribeiro:** que é para fazer esse tipo de validação, para evitar a ligação, né? seria uma validação. A gente tá fazendo uma liberria, coletando dados device e passando as informações da proposta qual garantidor tem conhecimento, né, daquela proposta. M.

**Bruna Iosimura:** eu ia só complementar, porque como a gente fizer isso internamente, a gente não vai ter essa validação do por trás, né, do device e tal. Então, com uma solução que tem tudo isso interligado, seria legal. Mas só dando mais um passo para trás, porque acho que é isso que acho que isso vai ser muito importante a gente olhar para esse fluxo, por a gente faz essa validação telefônica hoje porque a política é bem desfazada e a gente não consegue ter certeza do que acontece no fluxo de garantidor, né, de a gente não tem rastreabilidade. A partir do momento que a gente vai ter documentoscopia, biometria, eh regras de bassem dentro da política, esse grupo que precisa de validação, de confirmar a operação, se torna menor, porque eu já vou ter essa confirmação dentro da política.

  
  

### **00:29:43**

  

**Bruna Iosimura:** Eu vou contar as regras lá que ele bateu as regras e aí se não bater aí teria esse fluxo de validação telefônica de confirmar a decisão, porque hoje a gente só faz para todo mundo porque não tem nada para ninguém, né? Então acho que por isso que vale a dentar o paciente para trás de definir. vai continuar ligando, não vai. Vai continuar pedindo tal coisa, não vai, né? Mas a gente pode rever.

**Marcelo Rodrigues (Marcelinho):** É, o que eu ia comentar um ponto lado de trás que a gente estava conversando, hoje a biometria ela só é validada na política de contrato. Então a gente não tem nenhuma validation, nenhum step de validation hoje para biometria. Então também não é prejuízo nenhum ali. Eu não vejo prejuízo, Renato, desse ponto de da coleta de biometria ali, ser feita por fora, por exemplo, porque a gente tá com comercial agora, não precisa de repente nem criar o step novo, porque eles já vão precisar acionar, talvez. E aí depois quando a gente tiver o componente lá a gente vai ter que ver porque não vai ser tão simples assim. A pessoa não vai logar com mesma conta, entendeu?

  
  

### **00:30:41**

  

**Marcelo Rodrigues (Marcelinho):** A gente vai precisar entender lá o o garantidor, ele vai ser como se fosse uma conta separada pra gente inferir a autenticidade dele, entendeu? não tá muito claro e ele não vai poder ter acesso às outras coisas como uma tarefa contínua, sabe, do cliente. Então tem outros aspectos que a gente vai ter que ver, por isso que mais para frente a gente vai ter que voltar nesse assunto.

**Ronaldo Dias:** Eh

**Marcelo Rodrigues (Marcelinho):** Mas de imediato já não vejo um prejuízo. Eh, a gente já faz isso hoje,

**Renato Filippelli:** É, é que hoje não tem duas pessoas na operação,

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** né? Os drivers acham que da Creditas não estão preparados para trazer garantidor, por exemplo,

**Marcelo Rodrigues (Marcelinho):** Tem o a esteira antiga faz isso, né?

**Renato Filippelli:** pela

**Marcelo Rodrigues (Marcelinho):** Ela traz é que assim são as informações que estão lá na por dentro do você

**Renato Filippelli:** LAP.

**Marcelo Rodrigues (Marcelinho):** consulta qualquer coisa, né? Eh, tipo dentro do driver lá você consegue acessar qualquer coisa, só passar um CPF diferente, não tem uma restrição. O ponto é só a gente ver como é que a gente fornece essa questão da biometria mesmo para essa experiência ser feita ali, né?

  
  

### **00:31:37**

  

**Marcelo Rodrigues (Marcelinho):** É, ó, tá vendo? Vou ver aí confirma, né? Consegue, né?

**Renato Filippelli:** Boa.

**Ronaldo Dias:** Boa. O que eu ia comentar, pessoal, eh, apesar de eu tô falando pro Core que talvez seja um negócio que a gente não teria que olhar com mais carinho aí para ver esforço, benefício, pode ser que tenha um us case que seja útil dessa mesma funcionalidade que é paraa coleta da da autorização do bastonado. Eh, que hoje é um público que é pequeno, o quem a gente não aprova pelo Ben padrão, mas poderia ser uma um autoerviço pensando nisso. Então, talvez esse mesmo componente pudesse ter um outro papel além desse. você comentou ali, tá? Então, levantar a bola aí que temos o bastfonado também, daria para aproveitar.

**Tatiana Nogueira:** Deixa eu só tirar uma dúvida. É obrigatório ter essa confirmação por voz? Porque daí teria que entrar nessa nesse item dois aqui também, né?

**Felipe Lopes Cuore:** Hoje sim, mas pelo que a Bruna e Vitinho falou, tá,

**Tatiana Nogueira:** Ah,

**Felipe Lopes Cuore:** já estão trabalhando para para tirar.

**Tatiana Nogueira:** mas não, mas enquanto não tiver o fornecedor,

**Felipe Lopes Cuore:** Mas hoje sim,

**Tatiana Nogueira:** comercial vai ter que pedir então, né?

  
  

### **00:32:43**

  

**Felipe Lopes Cuore:** hoje sim. Tem que ter a tarefa a tarefa que vocês colocaram,

**Tatiana Nogueira:** Tá bom.

**Felipe Lopes Cuore:** que é nessa coleta de dados o comercial teria que colocar a validação.

**Tatiana Nogueira:** Uhum.

**Felipe Lopes Cuore:** M.

**Bruna Iosimura:** É só um ponto.

**Tatiana Nogueira:** por voz.

**Bruna Iosimura:** comercial.

**Tatiana Nogueira:** Tá bom.

**Bruna Iosimura:** Vai precisar colocar isso, Tati, enquanto não tiver biometria e documentoscopia dentro da política. crítica quando tiver aí muda tudo,

**Felipe Lopes Cuore:** Isso.

**Bruna Iosimura:** muda o jogo completo.

**Tatiana Nogueira:** Aí não precisa gravação de voz quando tiver a

**Felipe Lopes Cuore:** Eh,

**Renan Santos:** Mas é que não é gravação, né? Isso eu tô na dúvida. Eles coloca a gravação da conversa com o garidor ali no

**Tatiana Nogueira:** gravação a gravação

**Felipe Lopes Cuore:** eh, eles colocam a validação deles,

**Bruna Iosimura:** Eles anexam, né,

**Felipe Lopes Cuore:** mas a gente pode pesquisar também.

**Tatiana Nogueira:** mesmo.

**Felipe Lopes Cuore:** Eh, tem a opção,

**Renan Santos:** no

**Bruna Iosimura:** Uhum.

**Felipe Lopes Cuore:** dependendo de onde eles fizeram a ligação,

**Tatiana Nogueira:** Mas daria para

**Felipe Lopes Cuore:** a gente consegue buscar a validação.

  
  

### **00:33:23**

  

**Tatiana Nogueira:** nascejar com a com a biometria e documentoscopia dentro da política para não precisar da

**Bruna Iosimura:** Se der é melhor dos mundos.

**Tatiana Nogueira:** gravação? Qual que é o a dependência que é motores? É isso?

**Bruna Iosimura:** Acho que não.

**Tatiana Nogueira:** Qual que é a

**Felipe Lopes Cuore:** S

**Tatiana Nogueira:** dependência?

**Renan Santos:** vários pontos. ali, tá? A gente tem que ainda pensar na coleta de biometria do garantidor. Como a gente vai coletar? Vai ser, vão ser duas biometrias. Lá pra política de contrato,

**Tatiana Nogueira:** Uhum.

**Renan Santos:** ela tem que saber lidar com as duas biometrias. Ela vai saber que vai ter que saber que uma é do cliente,

**Tatiana Nogueira:** Certo?

**Renan Santos:** outra garidor. Então, tem coisa nossa,

**Tatiana Nogueira:** Tá bom. Então a gente pode tratar separado,

**Renan Santos:** tem coisa na política.

**Tatiana Nogueira:** começa tendo a gravação, né?

**Renan Santos:** Não, não, mas eu eu eu concordo de já começar certo já.

**Tatiana Nogueira:** E é, mas parece que aumenta o escopo aqui, né, do nosso desenvolvimento.

**Renan Santos:** Mas é necessário. Não sei.

  
  

### **00:34:03**

  

**Renan Santos:** Eu acho que

**Tatiana Nogueira:** Beleza? Então, não vou colocar aqui a parte de gravação por voz,

**Renan Santos:** é

**Tatiana Nogueira:** porque a gente tá considerando que já nasceremos com a biometria e documentoscópia dentro da política. Boa. Eh, alguém tem mais algum ponto? Senão eu ia tentar fechar fala

**Dalton Concencio:** Eu só ia complementar rapidinho que nessa questão da experiência do garantidor tem que

**Tatiana Nogueira:** aí.

**Dalton Concencio:** ter também a orientação de atualização do DUT, que uma das funções da consultoria nesse ponto é falar sobre a atualização do documento, porque isso acaba dando problema de pós-venda depois quando não é muito bem explicado. Então, só para deixar claro que a gente também precisa abordar isso em algum momento paraa pessoa eh ter ciência.

**Tatiana Nogueira:** Tô com garantidor.

**Dalton Concencio:** Isso é do garantidor saber.

**Tatiana Nogueira:** É que tu vai morrer com CCB mãe, né?

**Dalton Concencio:** Não, mas a primeira primeira operação precisa ter a atualização do documento.

**Tatiana Nogueira:** Ah, sim.

**Renan Santos:** O que que é essa atualização do documento?

**Tatiana Nogueira:** É.

**Renan Santos:** Desculpa.

**Felipe Lopes Cuore:** 30 dias para atualizar o documento depois que a gente coloca o o nosso gravando.

**Renan Santos:** Mas a pessoa tem que atualizar o documento.

  
  

### **00:35:03**

  

**Tatiana Nogueira:** Não,

**Natasha Barros:** o proprietário do veículo,

**Felipe Lopes Cuore:** Sim.

**Tatiana Nogueira:** mas daí,

**Natasha Barros:** no

**Tatiana Nogueira:** tá bom.

**Natasha Barros:** caso.

**Tatiana Nogueira:** Por isso que vocês estão colocando esse ponto em relação ao garantidor, né? Porque o veículo é dele e aí tem que dar sens para ele. Tá bom. Acho que isso é mais script comercial,

**Natasha Barros:** Да.

**Tatiana Nogueira:** né? Não, tá bom.

**Felipe Lopes Cuore:** Eh, só um ponto,

**Tatiana Nogueira:** É agora até falar que

**Felipe Lopes Cuore:** tá gente? A gente tem muito problema na mesa. Eh,

**Tatiana Nogueira:** gost

**Felipe Lopes Cuore:** a gente tá pensando em experiência de documento e biometria, mas também tem que pensar na experiência do garantidor receber o contrato, tá? Eh,

**Tatiana Nogueira:** assinatura,

**Felipe Lopes Cuore:** a gente tem muito problema na mesa.

**Tatiana Nogueira:** né? Ele tem que assinar também.

**Felipe Lopes Cuore:** Sim.

**Tatiana Nogueira:** Bem lembrado.

**Felipe Lopes Cuore:** E é aí ele tem que receber,

**Tatiana Nogueira:** Só que eu tenho que colocar pro final

**Felipe Lopes Cuore:** ambos recebem. E como vai nascer a experiência de arranjo,

**Tatiana Nogueira:** depois,

**Felipe Lopes Cuore:** tem que receber as duas, tanto a do a da CCB de crédito quanto a vinculada.

  
  

### **00:35:42**

  

**Tatiana Nogueira:** tá? Eh, e aí isso seria depois da política de contrato rodar lá no final. Vou colocar bem lembrado, tá bom? E aí, gente? Então, paraa gente combinar aqui eh como fechamos, então eh a gente vai iniciar com esse fluxo mesmo de vai identificar na política, vai abrir uma tarefa pro comercial, fazer a coleta ali com o cliente e do dos dados necessários, biometria, documento, eh, e residência quando necessário. E aí vai ter lá no portal de operações uma aba do garantidor para inclusão de todo todas essas informações. Aí já volto aqui paraa gente já entender quais são os dados. Eh, aí esse daqui, essa tarefa a gente vai disparar em paralelo às outras que tem. Então o comercial já poderia, em paralelo o que o cliente tá fazendo, as outras etapas, né? ele já poderia eh solicitar aqui pro garantidor. Eh, roda aí, feito tudo, tanto do proponente principal quanto do garantidor, roda a política de contrato e aí algumas eh a algumas decisões vão ser tomadas direto na política, mas ainda tem coisas que vão ser necessárias cair pro time de formalização. Então vai derivar pro pro time de formalização para analisar o garantidor também e aí ele vai poder aprovar, negar ou registrar.

  
  

### **00:37:02**

  

**Tatiana Nogueira:** uma tendência e aí estando tudo redondinho, eh, aí vai para vai paraa etapa de deixa eu colocar assinatura tanto pro garantidor quanto para pro proponente eh principal. É isso, né? E aí, então, dos dados que quais dados a gente tem que pegar do garantidor? É nome, CPF, que que tem que pegar?

**Bruna Iosimura:** nome, CPF e se ele reside com o cliente ou não. Se não reside, eh, os dados de residência dele, né?

**Tatiana Nogueira:** Tá.

**Bruna Iosimura:** O aí vai depois os documentos.

**Tatiana Nogueira:** Tá. Mas de dados então é só nome CPF e o resto é

**Bruna Iosimura:** Isso. A placa do carro não fez,

**Tatiana Nogueira:** documenta,

**Bruna Iosimura:** porque daí o cliente que vai aprecher isso. Mas aí como eu vou desenhar o fluxo de propósito, acho que vai ficar mais tranquilo também. É, depois eu mando lá no canal

**Tatiana Nogueira:** combinado? E aí, então vamos tentar ter eh isso definido ali da parte de política eh para terça-feira que vem, que daí a gente já fecha com motores ali para motores já ir atrás do driver, já fazer o que for necessário ali pra gente colocar tudo isso de pé.

  
  

### **00:38:14**

  

**Walace Silva:** Tati, eu ia perguntar só sobre o grau de parentesco, porque a gente não vai ter linha do tempo, né? Vai ser, a gente vai deixar detalhado através das notas.

**Tatiana Nogueira:** Hum. Tem que colocar, pode ser um dado aqui,

**Ronaldo Dias:** Acho que a gente é,

**Tatiana Nogueira:** né?

**Ronaldo Dias:** acho que a gente coloca num campo eh estruturado.

**Tatiana Nogueira:** Acho que legal. É boa. Bom ponto. Beleza, fechamos o bloco de garantidor. Boa. Eh, Renan, aí eu acho que é melhor a gente falar das das tags aqui e aí a gente deixa paraa semana que vem o fluxo de distrato. Então, pode puxar aí,

**Renan Santos:** Esse das TEGS é uma dúvida rápida, tá? Que eu queria aproveitar essa agenda que estão todas as áreas aqui.

**Tatiana Nogueira:** beleza?

**Renan Santos:** Eh, a gente tem um monte de tag de crossell lá, autofim, tem refim do fim. Eh, essas tags, elas são relacionadas porque a gente tem vários produtos por BU. Payroll, por exemplo, tem vários lá que é payroll, acho que tem uns três diferente. Eh, a gente precisa saber especificamente o produto que foi gerado, como é que funciona para vocês ali quem consome hoje esse cross?

  
  

### **00:39:16**

  

**Renan Santos:** Porque eu não sei se se pode ser só da BU, tipo um processel de pay, procel de autofim, procel de home ou se tem que ser especificamente pay, alguma coisa, algum produto mais detalhado, sabe?

**Ana Brun:** É, olhando do ponto de vista aqui do comercial, é muito pensando na experiência do cliente, tá, Renan? Então, a gente utiliza muito no PIT ali pro cliente entender que eu sei que ele já

**Tatiana Nogueira:** О.

**Ana Brun:** teve algum produto conosco. Então, isso entra muito nessa questão de experiência do cliente, questão de documento, o que eu peço, o que eu não peço. E aí eu sei que as áreas de risco é muito mais para identificação, né? Anteriormente a gente só tinha um time que aqui tratava todos os cross. Hoje os cross estão espalhados na esteira inteira. Então hoje todos os consultores atendem. Eu não.

**Flávio Costa Schechter:** Cara, para risco, a gente tem que ter a possibilidade de fazer políticas diferentes para qualquer perfil diferente, né? Então, eh, essa essa segmentação ou essa flexibilidade, sei lá, é fundamental, assim, não sei dizer o como, tá? Eh, tô explicando a dor, a dor que temos, assim, necessidade.

**Lilian Celeguim:** É.

  
  

### **00:40:31**

  

**Renan Santos:** até para deixar um pouquinho mais ilustrado aqui, né, que eu tô falando de ir para céu, né? Eh, a lista que eu peguei, não sei se é completa aqui, tá? É essa aqui. Então, a gente tem o, por exemplo, autofim e refim do fim. Isso faz diferença paraa gente saber se é um ou outro ou basta saber que é um cliente que veio de autofim. E aí eu tô deduzindo que o refim do fim é alguém que veio de outo fim também. Mesma coisa para pay. Pir a gente tem creditas store, payroll lo payroll salary anticipation, que eu também não tenho nem certeza se são produtos que ainda existem, tá? que pela nomenclatura que eu não não sei exatamente quais são, mas essa diferenciação entre eles precisa ser exatamente assim. É só para saber se a gente replica como está hoje ou se daria para ter ser mais simplificado, sabe? Acho que esse é o

**Flávio Costa Schechter:** Eu acho que poderia existir, poderia rolar um exercício de limpar. A minha sugestão assim, concordo. Stor não existe mais.

**Renan Santos:** ponto.

**Flávio Costa Schechter:** Esse é um que tá aí que não deveria existir mais.

  
  

### **00:41:25**

  

**Flávio Costa Schechter:** Eh, com certeza absoluta. Os outros produtos existem, né? Mas vou dar um exemplo aqui que é o que achismo, tá? Achismo. Eh, qual qual que é a diferença do crossel autofim pro crossel refim do fim? Talvez o Crossel Autofim seja um cara que tá chegando em auto equity, vindo de autofim, mas não tem um crédito lá. Foi só o canal. É o refim do fim. Não, aí sim o cara tem um contrato ativo em auto em fim e aí a gente vai fazer um refim desse contrato, né? Tipo topup, né? Talvez seja para diferente.

**Dalton Concencio:** É exatamente isso que a gente considera. Yeah.

**Flávio Costa Schechter:** É isso, né? Então eu poderia ter políticas diferentes, né? Um cara políticas de risco, né? Uma coisa é o refim do fim. Beleza, o cara tem um contrato ativo em Altofim, tem histórico de pagamento, vai ter um monte de coisa ali, né?

  
  

### **00:42:13**

  

**Flávio Costa Schechter:** A outra coisa é só o canal. A política de crédito do cara, por exemplo, poderia ser de um first low, né, parecida. Então assim, quanto mais detalhe tiver de onde o cara tá vindo, pode fazer diferença na hora de você direcionar para uma política diferente de maneira genérica aqui.

**Renan Santos:** Boa. Então, acho que o mais eh mais seguro aqui seria replicar o detalhado

**Marcelo Rodrigues (Marcelinho):** É, aí tem uma explicação mais detalhada, Renan,

**Renan Santos:** mesmo.

**Marcelo Rodrigues (Marcelinho):** mas é basicamente um veículo, se ele é o mesmo, é outro. Se é o mesmo veículo do financiamento, ele entra fim do fim, né? Se não for, é autofim. M.

**Renan Santos:** Boa. Então, beleza. E a essa nomenclatura para vocês é claro também, não precisa mudar, né? Pode manter como refim do fim, fim.

**Lilian Celeguim:** Pelo amor de Deus, Renan, não muda isso

**Flávio Costa Schechter:** Pergunta pra Lilian. Renan,

**Ronaldo Dias:** É,

**Flávio Costa Schechter:** quando você quiser nomenclatura,

**Lilian Celeguim:** não.

  
  

### **00:43:06**

  

**Flávio Costa Schechter:** você fala com a Lilian. A Lilian é a mestra das Vai, é, volta comigo, vai com Deus. Eu tenho vários vários hashtags.

**Lilian Celeguim:** Não, deixa, deixa assim.

**Renan Santos:** Bom, então a gente não tem

**Ronaldo Dias:** é porque boa, porque até esse é um ponto importante, porque assim pra gente mandar paraa política e tudo mais, acho que aí é mais fácil, porque é uma pessoa só pra gente explicar, a A gente só explica pro Fernando ali como que a gente manda.

**Lilian Celeguim:** Exatamente. Gente,

**Ronaldo Dias:** Agora, o que a gente exibe em tela, eh, a gente acaba tendo um pouco mais de cuidado, porque dependendo do que a gente comunica não fica claro para todo mundo, né? Ou as pessoas entendem coisa errada. Então,

**Renan Santos:** Boa. Fechou. Era mais para tirar essa dúvida, tá?

**Ronaldo Dias:** boa.

**Renan Santos:** Então a gente segue com a lista como tá na hister antiga para nova também.

**Tatiana Nogueira:** Beleza. Alguém quer trazer mais algum ponto?

**Felipe Lopes Cuore:** Eu

**Tatiana Nogueira:** Porque eu acho que não vale a pena a gente falar do distrato agora, que vai ficar muito curto o tempo.

**Felipe Lopes Cuore:** eu lembrei de uma coisa, não sei se vale e conta para vocês, mas tem garantidor que tem experiência de IQ, tá?

  
  

### **00:44:01**

  

**Felipe Lopes Cuore:** eh, no fluxo. Então, vale deixar no radar que a gente tem propostas com IQ e que tem garantidor cadastrado. Então,

**Ronaldo Dias:** É,

**Felipe Lopes Cuore:** acho que impacta na experiência também.

**Ronaldo Dias:** superfícies se cruzam todos, né?

**Tatiana Nogueira:** Vamos.

**Ronaldo Dias:** Sei lá, po, ter um top com garantidor,

**Felipe Lopes Cuore:** Sim.

**Ronaldo Dias:** pode ter de um tudo,

**Renan Santos:** Ja.

**Dalton Concencio:** Tem também.

**Tatiana Nogueira:** Meu Deus,

**Dalton Concencio:** Aham.

**Marcelo Rodrigues (Marcelinho):** Ô louco.

**Dalton Concencio:** Top com garantidor também tem.

**Tatiana Nogueira:** vou falar. Não quero você

**Dalton Concencio:** E tem uma situação que é a melhor de todas,

**Ronaldo Dias:** né?

**Felipe Lopes Cuore:** Ка.

**Tatiana Nogueira:** não.

**Dalton Concencio:** que o Marcelinho vai até arrepiar a nuca dele ali, que eu tenho certeza que é quando a pessoa era garantidor e vira solicitante depois ou vice-versa.

**Tatiana Nogueira:** Hum.

**Dalton Concencio:** Isso também é um negócio que causa bastante quando a gente pega.

**Tatiana Nogueira:** Meu Deus.

**Ronaldo Dias:** Troca de papel.

**Tatiana Nogueira:** É isso aí o Marcelinho que vai resolver pra gente

**Marcelo Rodrigues (Marcelinho):** Ela assume a dívida da outra pessoa,

**Tatiana Nogueira:** aí.

  
  

### **00:44:42**

  

**Marcelo Rodrigues (Marcelinho):** né? Mas esse caso de Q é parecido, né? Ela tá assumindo a dúvida, a dívida também da outra pessoa, né?

**Tatiana Nogueira:** Tá,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Tatiana Nogueira:** mas muda alguma coisa no fluxo ou é mais a gente

**Renan Santos:** Não, não deveria mudar assim. A gente tem que prever como como a gente falou, são steps adicionais,

**Tatiana Nogueira:** tá

**Renan Santos:** né? Então eu posso ter uma step de garantidor que é para colocar mais coisas e vou ter uma step no final de IQ que incluir mais coisas.

**Renato Filippelli:** Eh

**Renan Santos:** Talvez vai mudar o direcionamento,

**Tatiana Nogueira:** bom.

**Renan Santos:** né? O IQ eu tô buscando é que o IQ é pela placa que a gente pega, né? Então a gente vai pegar de qualquer forma,

**Felipe Lopes Cuore:** É, não,

**Renan Santos:** não

**Felipe Lopes Cuore:** a gente vai ter a a regra.

**Renan Santos:** mudaria.

**Felipe Lopes Cuore:** né? Eh,

**Tatiana Nogueira:** M.

**Felipe Lopes Cuore:** por exemplo, o que eu tô, o que eu pensei é define o IQ pela política, aí cria o atributo, aí você já vai saber da nova arquitetura que ele precisa seguir esse fluxo de ter um boleto anexado, mas como vocês estão montando a de garantidor, acho que vale só deixar no radar que pode acontecer, porque é uma situação assim, volume é baixo,

  
  

### **00:45:31**

  

**Renan Santos:** É,

**Felipe Lopes Cuore:** mas acontece.

**Renan Santos:** mas acho que não é importante testar, tá? É importante ter esse esse cenário de teste de um garantidor com IP, mas eles são fases apartadas ali, né?

**Felipe Lopes Cuore:** Sim.

**Tatiana Nogueira:** Tá. Só uma coisa que eu tô meio preocupada, que daí eu tava pensando, eh, que a gente falou de andar em paralelo com essas tarefas, né? E aí tem um problema já que a gente já identificou, que é tipo o analista tá validando, analisando uma tarefa e em paralelo tem outra coisa sendo analisada. Então, às vezes um analista vai lá recusar e o outro tá olhando e aí é um trabalho ali que não precisava ter sido feito, né? Eu fico preocupada da gente startar uma jornada ali com garantidor e aí a gente já derrubar a proposta por alguma outra análise que tá sendo feita. Não sei se eu consegui me expressar bem aqui. Vocês

**Ronaldo Dias:** É, acho que vai,

**Tatiana Nogueira:** entenderam?

**Ronaldo Dias:** por exemplo, só para tentar materializar, né? o cliente que tem que comprovar renda, por exemplo,

**Renan Santos:** อ

**Ronaldo Dias:** se a gente abre muito em paralelo o fluxo do garantidor,

**Tatiana Nogueira:** garanti.

**Ronaldo Dias:** a gente vai est cutucando o garantidor e, sei lá, pode ser que a gente nem comprou na hora que cai pro pro time de de crédito,

  
  

### **00:46:37**

  

**Tatiana Nogueira:** É

**Ronaldo Dias:** validar a renda dessa primeiro que solicitante, a gente já derruba operação,

**Tatiana Nogueira:** isso.

**Ronaldo Dias:** por exemplo. Eu acho que é uma experiência melhor,

**Tatiana Nogueira:** Exatamente.

**Ronaldo Dias:** não sei se é mais otimizada, fechar tudo que tem que fechar do solicitante principal.

**Tatiana Nogueira:** e depois starta o garantidor.

**Ronaldo Dias:** para depois startar garantidor.

**Tatiana Nogueira:** Quero ouvir aqui formalização

**Felipe Lopes Cuore:** Tati,

**Tatiana Nogueira:** comercial.

**Felipe Lopes Cuore:** não dá para ser tarefas sequenciais ao invés de ser assíncro, né?

**Renato Filippelli:** Acho que é essa.

**Tatiana Nogueira:** Então acho que essa é uma decisão que a gente tem que tomar,

**Renato Filippelli:** É,

**Ronaldo Dias:** Eh

**Felipe Lopes Cuore:** É. Não, mas então,

**Tatiana Nogueira:** não só para isso no geral,

**Felipe Lopes Cuore:** mas é porque a gente já tinha,

**Tatiana Nogueira:** né? Dá

**Renato Filippelli:** é.

**Felipe Lopes Cuore:** a gente tinha comentado de,

**Tatiana Nogueira:** dá.

**Felipe Lopes Cuore:** eu não sei se vocês separaram para ela ser sequencial, só quebrado por área, por exemplo, né? a gente tava com esse conflito com crédito analisando junto com formalização. Eh, não dá,

**Tatiana Nogueira:** Угу.

  
  

### **00:47:23**

  

**Felipe Lopes Cuore:** mas aí o cenário ideal, eu entendo aqui da INAT pode completar, mas que teria que ser sequencial assim, porque senão vai gerar esforço e e acúmulo até de redout para uma coisa que não tem necessidade. Então, eu tô analisando o documento, eí tem outra analista, analisando a residência, só que eu vou recusar o documento, por exemplo, por algum motivo ou a residência. Eh, eu gastei esforço de um headcout que não vejo necessidade,

**Tatiana Nogueira:** Sim, hoje é sequencial.

**Ronaldo Dias:** Não.

**Felipe Lopes Cuore:** não. M.

**Renato Filippelli:** É isso.

**Tatiana Nogueira:** Vamos mudar.

**Renato Filippelli:** Isso a gente a gente tem que avaliar bem, porque acaba caindo num cenário de alto serviço. Isso a gente que vai contra o autosserviço nesse modelo sequencial,

**Flávio Costa Schechter:** Eu

**Renato Filippelli:** né? Mas acho que dá para separar as entregas aí. Talvez tem uma atividade nesse momento fazendo tudo, mas a gente tem que prever que em teoria no serviço poderia ser em paralelo,

**Tatiana Nogueira:** É, eu fico na dúvida aqui.

**Renato Filippelli:** né?

**Flávio Costa Schechter:** tenho uma preocupação enorme com custo,

**Tatiana Nogueira:** M.

**Flávio Costa Schechter:** porque se o autoserviço ele envolve a gente consultar um monte de birô, consultar a rua da motor, etc., e começar a fazer tudo em paralelo.

  
  

### **00:48:25**

  

**Flávio Costa Schechter:** A gente tem hoje umas uns degraus muito grandes no funil que salvam da gente centenas de milhares de reais por mês. Então, talvez tenha uma uma essa variável é uma variável nova a possibilidade de fazer em paralelo pra gente colocar

**Renan Santos:** Так.

**Flávio Costa Schechter:** na jogada, né? O que que é mais barato, né? mais caro.

**Marcelo Rodrigues (Marcelinho):** É, eu acho que é bom para fazer testes, né? Acho que talvez a gente vê uma funcionalidade aí pra gente fazer teste AB no fluxo hoje que não tem. Acho que é simples de fazer, mas hoje não tem. Eh, mas o que eu pensei que dá para com essa nova estrutura que a gente tem de orquestrador, é mais fácil a gente fazer coisas muito estranhas. Por exemplo, a gente roda a parte automática, mas se for derivar pra mesa, dá uma segurada. Então, se o nosso receio é head count ali, pô, eu vi que é grezone, putz, dá uma segurada, não abre agora. Primeiro termina essas tarefas e depois libera GRE zone. Ah, não, aprovou sozinho, então já fecha esse ponto.

  
  

### **00:49:22**

  

**Marcelo Rodrigues (Marcelinho):** Então você consegue fazer umas coisas mais elaboradas ali de fluxo.

**Renan Santos:** Eh, eu ia dar essa sugestão do Marcelinho Aparecido, tá? Eh, eu acho que ainda a gente poderia paralelizar o que é a atividade do do cliente e o que é atividade de formalização. Então, pegando o exemplo, o cliente eh fez ali a comprovante de renda e residência, subiu renda. Eh, antes dele subir residência, essa renda já gerou uma tarefa lá de formalização que alguém pode assumir. Quando o cliente terminar residência, vai gerar uma segunda tarefa. Talvez na camada de backoffice a gente fazer sequencial. Eu não libero ainda a tarefa. O cliente pode continuar normal lá, não preciso travar o cliente nem nada, mas eu não libero a tarefa. E eu preciso não preciso esperar o cliente terminar tudo, tá? Eu libero a tarefa primeiro, só que uma segunda tarefa do mesmo cliente eu só libero quando a primeira tarefa tiver concluída, por exemplo. Seria um cenário de você fazer um sequencial só na camada de backf, sabe? Sem onerar o cliente, sem quiser esperar até o final, talvez seja mais complexo que avaliar, tá? Mas tem, acho que tem opções, como Marcelin falou, né, com com o que a gente tem ali, eh, para tentar o melhor dos dois mundos, né, tipo não não voltar até o que a gente tem lá, que é chegar que pasta completa.

  
  

### **00:50:29**

  

**Renan Santos:** Vou esperar chegar até pasta para daí rodar uma análise,

**Renato Filippelli:** Ja.

**Renan Santos:** sabe?

**Felipe Lopes Cuore:** Ah,

**Renan Santos:** Aí sobre só ia falar sobre o custo,

**Felipe Lopes Cuore:** aí uma dúvida também pensando em tá

**Renan Santos:** Cir, desculpa, que daí essas essas ações manuais que a gente tem,

**Felipe Lopes Cuore:** bom.

**Renan Santos:** elas não envolvem custo de birô ainda, né? Só custo da pessoa que tá atendendo a princípio, né? É um custo mais é um mando ali mesmo.

**Felipe Lopes Cuore:** E aí o meu o ponto pensando da minha experiência é eh você ficar picando o refluxo pro cliente, né? Não é legal. Č. Sei lá, agora 10:55 você mandou que ele tá devendo um documento X, aí daqui 15 minutos você vai falar para ele de novo, ó, mas tá faltando um outro documento. Porque hoje o ideal da experiência, o que a gente alinha também com o comercial, é vai entrar em contato com o cliente, já resolve tudo. Eh, então também tem isso, não sei se dá para segurar, a gente define quais tarefas t essa necessidade e manda tudo pro cliente. Eu sei que é ruim, tá, gente?

  
  

### **00:51:27**

  

**Felipe Lopes Cuore:** Mas eh a gente vai ter que escolher qual seria a melhor experiência, mas às vezes o cliente ficar recebendo várias solicitações de 10 em 10 minutos porque faltou um documento, não é o não vejo como uma experiência boa pro cliente, não.

**Ronaldo Dias:** É um bom ponto.

**Flávio Costa Schechter:** Comentário curto, porém importante aí do que você falou, Renan. Ah, estamos olhando, não estamos olhando para para tarefa manual, tal, não sei quê, custo, tal. Acho que pior do que o custo aqui manual, que às vezes até uma frase, às vezes dependendo da situação, a gente até pode falar:"Ah, não, o manual nem é tão caro assim e tal, melhor derivado". Acho que tem um outro problema que é o direcionamento mais estratégico, que é capacity mesmo, assim, eh, a gente não vai poder aumentar, na verdade, a gente vai ter que diminuir, então, eh, não vai nem poder entrar na mesa o a possibilidade de calcular se paga ou não, tá? Então, esse é um ponto

**Renan Santos:** Não, eu falei falei errado, tá?

**Flávio Costa Schechter:** sangue.

**Renan Santos:** Tem custo sim, porque toda análise a gente passa num birô para ver a a questão de fraude, depois possivelmente o CR.

  
  

### **00:52:28**

  

**Flávio Costa Schechter:** Sim.

**Renan Santos:** Então, toda toda vez que o cliente refaz, a gente tem um custo assim de birô é para todos eles ali. Então tem tem os dois, tá? Eh, acho que vale avaliar mesmo, tá? Mais para frente ali, porque a gente tinha falado muito desse sequencial ali atrás. Aliás, lá atrás lá, sei se você vai lembrar, acho que era quem que eu falei foi o com a Bruna e o Victor, né? A gente falou disso aí. A gente falou:"Pô, vamos montar uma proposta para tentar fazer diferente". Mas no fim a gente acabou priorizando outras coisas, né? Para porque a gente ficou muito nessa assim, tipo, a gente não quer mudar aqui sem ter uma justificativa muito clara de que a opção de fazer sequencial, né? rodar tarefas no final. Eh, faço sentido. Lá na época a gente tava falando até sobre custo de era questão, não era nem de custo, era mais de de biometria lá, né? Da gente voltar a tarefa antes da pessoa terminar e ela saber que ela foi negada por causa daquela tarefa, esse tipo de coisa, né? Eh, mas casa com o tema aqui também, mas a gente segurar um pouco as análises ali, é que o a questão do custo, eu fico pensando que é um fica acaba ficando meio equilibrado, né?

  
  

### **00:53:35**

  

**Renan Santos:** Porque se eu se o cliente sobe renda, não sobe o restante, eu já reprovo na renda. Eu já economizei o custo do que o cliente ter que fazer, de pro Pix, análise do outro documento, talvez chegar para formalização e rodar uma outra política que pega outros birôs, né? Por isso que eu falei que o custo, talvez não, o custo de birô assim não é o o maior ganho, porque o leite que vai ser rejeitado, mas o leite que gera refluxo, esse é pior mesmo. Porque a a principalmente no outro serviço a gente tem pego ali, né? Muita refação do mesmo documento, né? Não consegue

**Tatiana Nogueira:** Boa. Ô Paulo,

**Renan Santos:** entender.

**Tatiana Nogueira:** eu acho que esse item talvez vale a pena a gente discutir com Lucas combel também para ver o ponto de vista deles do Renato, né? Não sei. Eh, e aí acho que a gente pode juntar naquele fórum que a gente vai eh falar sobre o atendimento comercial como um todo, né? E acho que acaba envolvendo formalização. Então, a princípio, não está sequencial. Eh, mas eu acho que é um ponto paraa gente decidir o quanto antes, né, se faz sequencial ou não.

  
  

### **00:54:38**

  

**Tatiana Nogueira:** E aí eu não sei se a gente consegue estimar, o Zé não tá aqui, mas seria legal a gente tentar estimar eh no na esteira que tá rodando agora já, né, o quanto que a gente pode tá eh tendo de de custo aqui desnecessário, né? Então, clientes que a gente realizou alguma etapa ali, ele foi descartado por alguma outra.

**Ana Brun:** É, ô Tati, o que eu ia comentar, eu que acho que agora a gente pode estressar alguns testes ali, até pensando que vai ter um consultor dedicado pra gente entender como que o cliente reage, porque existe a questão do custo, mas existe principalmente o ponto da experiência do cliente, né? E uma coisa tá totalmente atrelada a outra. Então, hoje paraa gente eh enviar tudo de uma vez, subente-se que funciona melhor pro cliente, que ele fica mais engajado, mas a gente não testou ainda ser eh segmentado. Então, é algo, já que estamos testando vári várias coisas e entendendo o que faz sentido ou não, eu acho que a oportunidade é agora, porque a gente tá falando de um nicho muito pequeno. Quando fizer o rollout, aí não vai dar. para voltar nesse assunto de novo e ter o entendimento se faz sentido ou não, sabe?

**Tatiana Nogueira:** Вот.

**Marcelo Rodrigues (Marcelinho):** É um ótimo ponto, né?

  
  

### **00:55:56**

  

**Marcelo Rodrigues (Marcelinho):** Inclusive o canal também muda, né? Será que é a mesma experiência? Porque a gente tá falando de atendimento do comercial, a gente tem o WhatsApp e o site, o aplicativo. Será que esses três canais se comportam da mesma forma?

**Ana Brun:** Exato. Tem perfil do cliente também, tem várias coisas, né? A gente sabe que, por exemplo, hoje um cliente CLT, qualquer espaço que ele tem na agenda dele, ele quer resolver as pendências que ele tem ali. Então, para ele,

**Renan Santos:** Oi,

**Ana Brun:** talvez não seja tão ruim ele receber as coisas picadas. ele não consegue ver tudo de uma vez só. O cliente empresário, a experiência dele é totalmente diferente. Ele tem muita pressa em fazer as coisas rápido. Então, acho que aproveitando que estamos com esse FTE dedicado, dá paraa gente testar algumas coisas e sentir como que o cliente recebe. E aí, enfim, ah, deu certo ou não deu certo? Aí tem que entender essa questão de custo, que é a via mais importante também. Amin.

**Felipe Lopes Cuore:** M.

**Tatiana Nogueira:** Combinado, pessoal. Obrigada.

**Dalton Concencio:** Beleza.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Dalton Concencio:** Tchau, gente.

**Marcelo Rodrigues (Marcelinho):** pessoal.

  
  

### **A transcrição foi encerrada após 00:58:11**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr