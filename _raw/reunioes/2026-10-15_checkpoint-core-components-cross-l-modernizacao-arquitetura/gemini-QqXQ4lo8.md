# **ð Observações**  

 out. 15, 2026

## **Checkpoint Core Components & Cross l Modernização Arquitetura**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) <tulio.freitas@creditas.com> [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) <andre.paz@creditas.com> [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Max Barroso](mailto:max.barroso@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) <ivan.francisco@creditas.com> [Victor Barros Maciel](mailto:victor.maciel@creditas.com) [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Ana Brun](mailto:ana.brun@creditas.com.br) [Natasha Barros](mailto:natasha.barros@creditas.com) [Walace Silva](mailto:walace.silva@creditas.com) [Marcela Esteves Brito](mailto:marcela.brito@creditas.com) [Adrielly Pacheco](mailto:adrielly.silva@creditas.com.br) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [~~Lucas Souza~~](mailto:lucas.souza2@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Flávio Costa Schechter~~](mailto:flavio.costa@creditas.com.br) [~~Chinnon Santos~~](mailto:chinnon.santos@creditas.com) [~~Andre Sanches Baliulevicius~~](mailto:andre.sanches@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com) [~~Felipe Lopes Cuore~~](mailto:felipe.cuore@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com) [~~Felipe Bergamin~~](mailto:felipe.bergamin@creditas.com) [~~Thais Matos~~](mailto:thais.matos@creditas.com.br)

Anexos [Checkpoint Core Components & Cross l Modernização Arquitetura](https://calendar.google.com/calendar/event?eid=aTg1M2R0dXN1bDRlcmQwN3BoZnBnamNybjlfMjAyNjEwMTVUMTMzMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Alinhamento Core Components l Novo Auto Equity](https://docs.google.com/document/d/1AIThuhFuoMZMvcm7uLXH3AAgoN-Nszz-9KUTXP_Tu_E/edit)

  
  

### **Resumo**

Jornada do garantidor alinhada com fluxos manuais e automáticos via e-mail e SMS.  
  
**Jornada e Requisitos do Garantidor**  
Inclusão do perfil garantidor visa elevar conversão de leads de 4 para 5 por cento. Coleta de dados cadastrais e biometria exigidas sem necessidade de comprovante de renda.  
  
**Fluxo Operacional e Assinatura**  
Processo inicial manual no portal com separação de tarefas de backoffice. Assinatura de contrato do garantidor ocorrerá via token na plataforma ClickSign.  
  
**Tratativa de Erros e Regras**  
Discussão sobre documentoscopia em casos de top-up e ajustes nas tags de cross-sell. Definição de fluxos paralelos para otimizar a formalização.

  
  

### **Decisões**

## **Alinhada**

  - **Automação da execução da política do garantidor** A política de validação do garantidor será implementada para ser executada de forma automática com base nos dados cadastrais coletados.
  - **Envio manual do link de biometria** O link de biometria do garantidor será enviado manualmente pelo consultor a partir do portal de operações para redução de escopo técnico.
  - **Prazo de validade do link de biometria** O prazo de expiração do link de biometria do garantidor é estabelecido em 7 dias.
  - **Separação da tarefa de análise do garantidor** A análise do garantidor constituirá uma tarefa de backoffice distinta da análise de formalização para permitir maior paralelismo no fluxo.
  - **Uso exclusivo de token na assinatura do garantidor** A assinatura do contrato pelo garantidor ocorrerá exclusivamente via token da ClickSign, descartando a opção manuscrita para mitigar riscos de segurança.

  
  

### **Próximas etapas**

  - \[Adrielly Pacheco\] Responder sobre documentos: Verificar a questao dos demais documentos mencionados e responder ao Mateus Alcova.
  - \[Renan Santos\] Confirmar estrutura de dados: Validar como a estrutura de dados da Lap e person chega para a identificacao do garantidor.
  - \[Guilherme Malinski\] Avaliar ClickSign: Analisar melhorias na experiencia de geolocalizacao da ClickSign para facilitar a assinatura do garantidor.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Confirmar recepcao de dados: Validar o recebimento dos dados da Lap e a estrutura da person necessaria para a execucao da politica.
  - \[Renan Santos\] Resumir dúvidas: Consolidar as questões pendentes da reunião com auxílio de inteligência artificial. Enviar o resumo atualizado para a equipe nos canais de comunicação.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Alinhar regra documentoscopia: Discutir com os times de NR e Trust o prazo de validade ideal para a documentoscopia. Validar se a regra técnica necessita de ajustes conforme as normas de negócio.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Definir lógica Cross-sell: Alinhar com o time de GS a implementação da lógica de Cross-sell no motor de crédito. Avaliar a criação de políticas separadas para este processo.

  
  

### **Detalhes**

**Contexto e Objetivo da Jornada do Garantidor**: Tatiana Nogueira apresentou a pauta voltada à jornada do garantidor, reunindo as equipes de formalização, comercial e risco para alinhar dependências com motores e contratos antes de iniciar o desenvolvimento técnico. O problema central é que 24,8% dos leads de auto equity possuem perfil garantidor, mas a arquitetura atual os filtra logo no início, impedindo-os de seguir na nova esteira. A inclusão deste perfil visa elevar a conversão em 0,7 pontos percentuais, aproximando a conversão atual de 4,5% à meta de 6% a 7% registrada na arquitetura legada.

-----

**Requisitos e Dados Necessários para o Garantidor**: Durante a discussão sobre a elegibilidade, Tatiana Nogueira e as demais pessoas participantes pontuaram que o perfil garantidor não precisará comprovar renda, passar por análise de crédito ou utilizar OTP. No entanto, o fluxo exigirá a coleta de dados cadastrais (nome, CPF, data de nascimento, e-mail, telefone e endereço), realização de biometria, coleta de documento de identidade, comprovação de vínculo com a pessoa cliente e comprovante de residência (caso não residam no mesmo local), aplicando-se a mesma política de isenção utilizada para Fchelon.

-----

**Modelo Operacional Inicial e Tarefas no Portal de Operações**: Tatiana Nogueira explicou que o fluxo nascerá manual, sendo executado pelo time comercial por meio de uma tarefa específica aberta no portal de operações para imputação de dados, biometria e documentoscopia. A validação de vínculo será inteiramente manual pelo comercial e pela formalização, sem uso de OCR. A equipe de formalização apenas analisará a pasta completa quando receber tanto os dados da pessoa proponente principal quanto da garantidora. O portal contará com visualizador de laps e notas na hub para dar visibilidade sobre a existência de um garantidor.

-----

**Avaliação sobre a Automatização da Política do Garantidor**: Fernando Guimaraes De Andrade Ferreira Dos Santos questionou se a política do garantidor seria executada manualmente, ao que Dalton Concencio e Renan Santos esclareceram que a etapa inicial de identificação do não-dono já opera de forma automática, e a nova política do garantidor também será implementada para rodar automaticamente com base nos dados coletados. Embora Fernando tenha sugerido integrar a execução dentro da política de contratos, Dalton e Renan argumentaram que manter políticas separadas é mais adequado para evitar confusões visuais na operação e permitir o paralelismo das tarefas.

-----

**Detalhamento do Fluxo e Envio de Links de Biometria**: Erika Miwa Takahama apresentou o desenho detalhado do fluxo no Miro, estruturado entre solicitante, garantidor, orquestrador, comercial e formalização. Sobre o envio da biometria, Guilherme Malinski esclareceu que para reduzir escopo e evitar a criação de integrações complexas com a Íris e Twilio, a pessoa consultora copiará o link diretamente do portal de operações e o enviará manualmente para a garantidora. A documentoscopia também será coletada manualmente e enviada ao analista para subida no backoffice, enquanto o prazo de expiração da biometria foi mantido em 7 dias, conforme alinhamento entre Mateus Alcova e Adrielly Pacheco.

-----

**Validação de Dados e Separação de Tarefas na Formalização**: Renan Santos e Adrielly Pacheco debateram a validação das etapas de biometria, residência e documentoscopia, definindo que a execução das políticas do proponente principal e do garantidor deve ocorrer obrigatoriamente antes de a pasta chegar à mesa de formalização. Casos de grey zone na residência ou divergências gerarão tarefas manuais específicas de backoffice. Ficou decidido que a análise do garantidor constituirá uma tarefa de backoffice separada da análise de formalização geral do solicitante, permitindo maior paralelismo e redução de custos antes de acionar a política de contratos.

-----

**Modelo de Assinatura de Contrato para o Garantidor**: Guilherme Malinski explicou que, por questões de segurança exigidas pelo setor jurídico, a assinatura de contrato para a pessoa garantidora ocorrerá exclusivamente via token na jornada da ClickSign, uma vez que a garantidora não está em área logada e não possui OTP, o que inviabiliza o modelo manuscrito usado na autosserviço. A geolocalização da ClickSign foi descartada devido à baixa experiência de uso. Ronaldo Dias pontuou que a pessoa principal continua assinando no modelo manuscrito, mantendo-se modelos distintos para solicitante e garantidor.

-----

**Canal de Envio do Token e Considerações sobre SMS e E-mail**: Guilherme Malinski sugeriu o e-mail como canal padrão para o envio do link e do token de assinatura para evitar a instabilidade associada ao SMS. Em contraponto, Adrielly Pacheco e Renan Santos defenderam o telefone/SMS como canal principal devido à validação prévia de segurança, avaliando o WhatsApp como alternativa viável (com custo de 0,40 por disparo e necessidade de volume). Ronaldo Dias ponderou que o SMS, embora imperfeito, não representa um bloqueador técnico para o lançamento inicial.

-----

**Integração de Dados e Estrutura da LAP**: Fernando Guimaraes De Andrade Ferreira Dos Santos e Renan Santos discutiram a forma como os dados da pessoa garantidora serão repassados na application e na LAP, confirmando que a estrutura precisa distinguir claramente entre a pessoa proponente e a garantidora por meio de identificadores de tipo. Guilherme Malinski reforçou que a geração do contrato do garantidor deve ser solicitada em conjunto com a do solicitante para que sejam disparados simultaneamente, encerrando a pauta principal com encaminhamentos para alinhamentos assíncronos.

-----

**Tratativa de Erros na Documentoscopia em Casos de Top-up**: Em discussão posterior, Fernando Guimaraes relatou problemas em casos de top-up onde a documentoscopia da LAP gerava grey zone devido a um filtro padrão de 30 dias de registro no código de ciência de dados. Renan Santos sugeriu que Fernando leve o tema aos times de ciência de dados, Trust e nova renda para validar a regra de negócio sobre o prazo aceitável para reutilização de documentos antigos (como 180 dias ou menos), determinando se o sistema deve aceitar documentos anteriores ou exigir nova coleta.

-----

**Implementação de Regras e Tags de Cross-sell**: Fernando Guimaraes expôs dificuldades técnicas para construir a lógica de tags de cross-sell exigidas pelo time de crédito no motor. Renan Santos explicou que o sistema armazena tipos de operação na LAP e sugeriu agendar uma reunião com desenvolvedores para resgatar o contexto da arquitetura legada. A discussão detalhou como identificar contratos ativos versus quitados consultando os dados de empréstimos, definindo que as tags servem como output para marcar o backoffice e orientar regras específicas, podendo ser estruturadas em etapas separadas caso o motor exija.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=gSyVNJ9uQjfzxf98M7VJDxITOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis