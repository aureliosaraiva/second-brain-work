---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-10-15
datetime_madrid: "2026-10-15 16:37"
datetime_brt: "2026-10-15 11:37"
source: gemini-meet-notes
drive_id: 13PKiMwgJW9zZHTBHXQHokWLhrcA8AVL3QnDQqXQ4lo8
drive_url: null
owner: null
language: null
guests: [Adrielly Pacheco, Ana Brun, Andre Da Silva Cardoso, Aurelio Saraiva, Bruna Iosimura, Dalton Concencio, Daniel Gonçalves, Daniely Luz Santos, Eduardo Maçan, Erika Miwa Takahama, Fernando Guimaraes De Andrade Ferreira Dos Santos, Francisco Tega (Tega), Guilherme Malinski, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Jovana Caetano, Leonardo Cruz, Leonardo Sciola, Lilian Celeguim, Lucas Satiro, Marcela Esteves Brito, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Maria Moreira, Mateus Alcova, Max Barroso, Miriam Komatsu, Natasha Barros, Paula Carolina Silva, Raul Sobota, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Victor Barros Maciel, Vitor Ribeiro, Walace Silva, Yasmin Alves]
absent: [Andre Sanches Baliulevicius, Carolina Gancev, Chinnon Santos, Eduardo Costa, Felipe Bergamin, Felipe Lopes Cuore, Flávio Costa Schechter, Gabriela Marques, Guilherme Dekker, Lucas Souza, Renato Filippelli, Thais Matos, Vinicius Gomes Felipe]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-15_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-QqXQ4lo8.md
raw_id: reu-2026-10-15-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

Jornada do garantidor alinhada com fluxos manuais e automáticos via e-mail e SMS.

**Jornada e Requisitos do Garantidor**
Inclusão do perfil garantidor visa elevar conversão de leads de 4 para 5 por cento. Coleta de dados cadastrais e biometria exigidas sem necessidade de comprovante de renda.

**Fluxo Operacional e Assinatura**
Processo inicial manual no portal com separação de tarefas de backoffice. Assinatura de contrato do garantidor ocorrerá via token na plataforma ClickSign.

**Tratativa de Erros e Regras**
Discussão sobre documentoscopia em casos de top-up e ajustes nas tags de cross-sell. Definição de fluxos paralelos para otimizar a formalização.

## Detalhes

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
