# **ð Observações**  

 dez. 1, 2026

## **Novo AE - crédito e risco**

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Guilherme Mello Santos](mailto:guilherme.santos@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com) [Eduardo Mallet](mailto:eduardo.mallet@creditas.com) [Vilka Beckler](mailto:vilka.beckler@creditas.com) [Julia Santos](mailto:julia.santos@creditas.com) [Natasha Barros](mailto:natasha.barros@creditas.com) [Vinny Albuquerque](mailto:marcos.albuquerque@creditas.com) [Henrique Carreira](mailto:henrique.carreira@creditas.com) [Thais Matos](mailto:thais.matos@creditas.com.br) [Rafaela Alcantara Dalevedo](mailto:rafaela.dalevedo@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Fernando Guimaraes De Andrade Ferreira Dos Santos~~](mailto:fernando.ferreira@creditas.com) [~~Vitor Ribeiro~~](mailto:vitor.ribeiro@creditas.com.br) [~~Gustavo Bertolino~~](mailto:gustavo.bertolino@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com) [~~Silvio Luiz Gualberto Junior~~](mailto:silvio.gualberto@creditas.com) [~~Luccas Speranzini~~](mailto:luccas.speranzini@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Luiz Miguel Marques~~](mailto:luiz.marques@creditas.com) [~~Carolina Panissa~~](mailto:carolina.panissa@creditas.com) [~~Adrielly Pacheco~~](mailto:adrielly.silva@creditas.com.br)

Anexos [Novo AE - crédito e risco](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjEyMDFUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### **Resumo**

Reunião discutiu gestão de custos e arquitetura de dados e alinhou regras para leads.  
  
**Gestão de Custos e Limites**  
Volume potencial de 130000 consultas gerou receios de esgotamento de limites mensais. Falta de visibilidade contratual motivou discussões sobre prevenção de exaustão de recursos.  
  
**Arquitetura de Dados Offline**  
Processos em lote offline atenderão alta volumetria e consultas transacionais online cobrirão análises pontuais. Consultas de alta volumetria evitarão chamadas quentes para reduzir custos com fornecedor.  
  
**Governança e Logons Segregados**  
Implementação de logons estritamente segregados gerenciará consumo e evitará quedas operacionais. Canal de comunicação dedicado acompanhará a evolução e o consumo das franquias.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Avaliação de dispensa de Greyzone para leads top** O time de motores avaliará a viabilidade de dispensar a Greyzone em leads top que possuem CCB mãe quando a única pendência envolver restrições ativas ou atualização de DUT.
  - **Direcionamento antecipado de leads de repetição para análise manual** A equipe de engenharia validará a capacidade de identificar leads de repetição sem tags específicas para derivá-los antecipadamente à análise manual na nova esteira com opção de reversão.

  

## **Alinhada**

  - **Centralização de consultas na base full da Car Big Data** A equipe centralizará o uso de dados da Car Big Data por meio da ingestão e salvamento mensal de uma base full interna para cenários de alta volumetria.

  
  

### **Próximas etapas**

  - \[Flávio Costa Schechter\] Centralizar Carbig Data: Centralizar e organizar os acessos e tokens da Carbig Data, incluindo a realização de um encontro de contas e o monitoramento do consumo das franquias.
  - \[Flávio Costa Schechter\] Compartilhar Artefato: Criar e compartilhar uma versão inicial do artefato de controle de consumo da Carbig Data para coletar feedback e alinhar o acompanhamento do contrato.
  - \[Tatiana Nogueira\] Analisar Casos: Levantar uma amostra de casos onde clientes top com restrições ou pendência de atualização de DUT receberam Greyzone, para validar se a regra já está implementada no motor.
  - \[Gustavo De Paschoa Nolasco De Castro\] Validar Leads: Analisar, junto ao time de motores, a viabilidade de identificar leads de repetição na política de crédito atual e retornar com uma posição sobre a possibilidade de derivação para a esteira nova.
  - \[Renan Santos\] Planejar Rollout: Organizar o processo de rollout e definir os critérios de sucesso e pausagem para a integração dos leads de repetição na esteira nova.

  
  

### **Detalhes**

**Gestão de Custos e Limites de Consultas no CAR BIG DATA**: Tatiana Nogueira iniciou a pauta sobre leads de repetição e zonas cinzentas em TOP, enquanto Vinny Albuquerque levantou uma preocupação urgente sobre os tokens centralizados do CAR BIG DATA. Vinny Albuquerque relatou que Gustavo Barbosa mencionou um volume potencial de 130.000 consultas para verificação de garantias de veículos, gerando receios de que esse alto consumo esgote limites mensais (como o limite de 10.000) e bloqueie outros processos críticos, como a integração do TOP com CCB mãe. Vinny Albuquerque destacou a falta de visibilidade sobre os termos do contrato do fornecedor quanto aos custos por consulta e limites de volume, motivando discussões sobre como evitar a exaustão dos recursos.

-----

**Arquitetura de Casos de Uso para Dados Offline e Transacionais no CAR BIG DATA**: Eduardo Costa esclareceu que existem dois casos de uso distintos para o CAR BIG DATA que não devem ser misturados: um processo em lote offline que recebe a base completa processada internamente para necessidades de alta volumetria (como mais de 100.000 consultas), e consultas transacionais online para análises pontuais de veículos específicos. Eduardo Costa e Vinny Albuquerque concordaram que consultas de alta volumetria não devem utilizar chamadas quentes online para evitar custos excessivos com o fornecedor, devendo utilizar a base interna mensal armazenada assim que a infraestrutura estiver pronta. Flávio Costa Schechter observou que a integração do CAR BIG DATA nasceu de múltiplas frentes e formatos de produtos em áreas distintas, como originação e retomada.

-----

**Governança, Segregação de Logons e Canais de Acompanhamento do CAR BIG DATA**: Flávio Costa Schechter explicou que o CAR BIG DATA oferece diversos produtos, tais como acesso a plataformas web e monitoramento proativo por e-mail para bases de placas filtradas. Para gerenciar o consumo e evitar quedas operacionais — citando um incidente anterior em que o uso por parte da AI Factory derrubou acidentalmente a esteira de originação —, Flávio Costa Schechter propôs a implementação de logons estritamente segregados para diferentes sistemas e áreas. Adicionalmente, Flávio Costa Schechter criou um canal de comunicação dedicado para acompanhar a evolução e o consumo, solicitando aos representantes comerciais Felipe e Lucas que mantenham a equipe em cópia em todas as comunicações para alinhar o encontro de contas. Flávio Costa Schechter também mencionou estar trabalhando em uma versão de artefato HTML de consumo para acompanhar as franquias anuais.

-----

**Diferenciação entre Consultas em Lote e Consultas Quentes para Prevenção à Fraude**: Andre Sanches Baliulevicius contextualizou que consultas de formalização, reavaliação de garantia e retomada não exigem chamadas online e podem ser executadas em lote contra uma base completa. No entanto, Andre Sanches Baliulevicius enfatizou que a prevenção à fraude deve manter consultas quentes online, pois a verificação rápida de fraudes (como a detecção de carros clonados em múltiplos locais) exige dados em tempo real que atualizações mensais em lote não conseguem suprir. Flávio Costa Schechter confirmou que o contrato com o fornecedor contempla essas necessidades, embora tenha reiterado o risco de áreas utilizarem produtos incorretos inadvertidamente e esgotarem a franquia contratada.

-----

**Avaliação de Regras de Política para Leads TOP com Restrições**: Tatiana Nogueira apresentou uma proposta para ajustar regras de política de modo que leads TOP detentores de uma CCB mãe e enquadrados em zonas cinzentas exclusivamente por restrições de atualização de DUT ou restrições pudessem passar diretamente. Felipe Lopes Cuore esclareceu que restrições de gravame ativo já estão incorporadas nas regras do perfil do motor, embora exceções ou sub-restrições específicas ainda possam direcionar casos para a zona cinzenta de forma inesperada. Guilherme Mello Santos e Tatiana Nogueira concordaram que Tatiana Nogueira compilará uma amostra de casos recentes para compartilhar com Henrique Carreira, Felipe Lopes Cuore e Guilherme Mello Santos para verificar se as regras estão funcionando corretamente no motor.

-----

**Viabilidade de Direcionamento de Leads de Repetição para a Nova Esteira**: Renan Santos levantou o questionamento sobre se as regras do motor conseguem identificar leads de repetição mesmo sem tags específicas, permitindo direcioná-los para a nova esteira onde cairiam para análise de crédito manual. Gustavo De Paschoa Nolasco De Castro apontou a necessidade de avaliar se as informações atuais do motor permitem a identificação pura de repetição sem segregações adicionais, concordando em retornar com uma resposta após validação com a equipe. Lilian Celeguim e Vilka Beckler apoiaram a realização de testes da abordagem com um público específico, desde que haja um mecanismo de chave de reversão (flag para ligar e desligar), uma vez que os analistas precisarão consultar o SERVICE para resgatar o histórico do cliente até que as tags estejam implementadas. Renan Santos confirmou que a engenharia pode liberar essa alteração antes das tags, caso Gustavo De Paschoa Nolasco De Castro confirme a capacidade de identificação pelo motor.

-----

**Alinhamento Pendente sobre Alçadas de Aprovação de Crédito**: Flávio Costa Schechter introduziu uma dúvida pendente sobre alçadas de aprovação que Ronaldo havia mencionado na semana anterior. Renan Santos esclareceu que o escopo atual difere da proposta automatizada mais ampla de Ronaldo e sugeriu tratar o tema offline, observando que Ronaldo encontrava-se ausente da reunião no momento. Francisco Tega confirmou a ausência de Ronaldo, e a equipe concordou em encerrar a reunião e retomar o assunto posteriormente.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=gTLUk6cyJjX1DXjQCSKGDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis