---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-09-17
datetime_madrid: "2026-09-17 16:13"
datetime_brt: "2026-09-17 11:13"
source: gemini-meet-notes
drive_id: 1e24Zq1csJGtbPi3fNi2cc1yoJ22p9P5kZhcdgAJF4B8
drive_url: null
owner: null
language: null
guests: [Ana Brun, Andre Da Silva Cardoso, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Chinnon Santos, Daniel Gonçalves, Daniely Luz Santos, Eduardo Costa, Eduardo Maçan, Erika Miwa Takahama, Felipe Bergamin, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Francisco Tega (Tega), Guilherme Dekker, Guilherme Malinski, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Jovana Caetano, Leonardo Cruz, Lilian Celeguim, Lucas Satiro, Lucas Souza, Marcela Esteves Brito, Marcelo Lucio Onofre Nogueira, Maria Moreira, Max Barroso, Miriam Komatsu, Natasha Barros, Paula Carolina Silva, Raul Sobota, Renan Santos, Rodrigo Silva De Carvalho, Tatiana Nogueira, Thais Matos, Victor Barros Maciel, Vinicius Gomes Felipe, Vitor Ribeiro, Walace Silva, Yasmin Alves]
absent: [Carolina Gancev, Dalton Concencio, Flávio Costa Schechter, Gabriela Marques, Leonardo Sciola, Marcelo Rodrigues (Marcelinho), Renato Filippelli, Ronaldo Dias]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-17_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-dgAJF4B8.md
raw_id: reu-2026-09-17-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

Revisão de esteiras com ajustes contratuais e fluxos de cartões e portais operacionais.

**Ajustes em Esteiras e Cartões**
Falhas na filtragem de leads exigiram nova ativação de fluxo. Regras de cartões foram mantidas.

**Funcionalidades no Portal**
Planilha comparativa destacou ausência de permissões cadastrais. Validação de contatos foi debatida.

**Documentos e Reabertura**
Solicitações de anexos e reabertura de tarefas enfrentam barreiras arquiteturais. Análises automáticas foram priorizadas.

## Detalhes

- **Falhas na Filtragem de Leads na PQ e no Aplicativo**: Tatiana Nogueira apontou um caso que passou indevidamente pela esteira e destacou que a filtragem não está ocorrendo na PQ, mas apenas no aplicativo, possivelmente devido a leads originados de formulários de captação. Tatiana Nogueira projetou que, com a ativação do fluxo, esse problema deixaria de ocorrer.
  - **Gestão de Ofertas de Cartão de Crédito e Informações de Flag**: Tatiana Nogueira comentou sobre a sobrecarga com o fluxo de cartões devido às férias de Gabi e a necessidade de preparar materiais para a próxima sexta-feira. Felipe Lopes Cuore relatou uma discussão com Bruna e Renan sobre o recebimento de informações da Flag tratadas por Gustavo e Fernando, confirmando que a regra será mantida com a inclusão dessas informações.
  - **Ajustes na Política de Contrato e Ausência de Chamados Formais**: Tatiana Nogueira e Felipe Lopes Cuore discutiram ajustes necessários na política de contrato, incluindo um erro interno entre motores e risco, além do tratamento para quando o cliente não informa a flag, ponderando também sobre a importância de registrar chamados formais em vez de apenas debater em reuniões para facilitar a avaliação pelas equipes.
  - **Restrições Jurídicas para Oferta de Cartão a Parceiros**: Tatiana Nogueira e Felipe Lopes Cuore discutiram os testes com novos parceiros atléticos e os impedimentos contratuais de ofertar cartão de crédito a quem ainda não é cliente da Creditas. Tatiana Nogueira levantou a necessidade de análises jurídicas sobre quais parceiros podem receber ofertas, enquanto Felipe Lopes Cuore mencionou que Nalu e Zaka investigaram e desligaram o fluxo de cartões para endereçar a questão.
  - **Top-up com Cédula de Crédito Bancário Mãe e Perfis Turbo**: Tatiana Nogueira abordou falhas em casos de top-up com Cédula de Crédito Bancário mãe que passaram pela esteira atual sem filtrar na PQ, embora a subida do top-up devesse mitigar o problema. Chinnon Santos ponderou sobre o esforço necessário, enquanto Tatiana Nogueira confirmou que os perfis turbo inspection já foram ativados a 100% na nova esteira.
  - **Lacunas de Funcionalidades no Portal de Operações e Edição Cadastral**: Tatiana Nogueira apresentou uma planilha comparativa com Walace Silva sobre funcionalidades existentes no MDO que faltam no portal de operações, focando na permissão para alterar dados cadastrais de clientes como renda, endereço, chave Pix, telefones, e-mails e atividade profissional. Walace Silva argumentou que a alteração de telefones e e-mails é essencial para o recebimento de tokens de confirmação quando há divergências de cadastro.
  - **Validação por Protocolo de Autenticação e Confiabilidade de Canais**: Tatiana Nogueira e Chinnon Santos detalharam o uso do protocolo de autenticação para obrigar a validação de e-mail e telefone dos clientes, embora existam cenários sem telefones cadastrados. Chinnon Santos e Tatiana Nogueira debateram a confiabilidade e os custos operacionais do envio de mensagens via SMS, cotado a 25 centavos, em comparação ao e-mail, além de avaliarem a parametrização de contratos sem a exigência de tokens.
  - **Restrições de Alteração de Contatos no Back-office e Fluxos de Recuperação**: Tatiana Nogueira e Chinnon Santos discutiram as limitações para alterar telefones e e-mails diretamente pelo back-office, ressaltando a necessidade de validação por token para evitar erros de digitação e garantir a segurança gerida pelo time de autenticação. Chinnon Santos explicou que atualizações de contatos ocorrem no aplicativo, enquanto a recuperação de contas utiliza fluxos específicos.
  - **Links de Biometria, Vistoria e Canais de Atendimento**: Tatiana Nogueira mencionou que a inclusão do link de biometria facial e de vistoria no portal de operações será avaliada com menor prioridade, pois já existem links direcionando para hubs. Sobre a unificação dos canais de atendimento, Tatiana Nogueira e Walace Silva confirmaram a inclusão do histórico de conversas e a criação de filas de transbordo na ferramenta Trilho.
  - **Permissão para Anexar Novos Documentos e Reabertura de Tarefas**: Walace Silva solicitou permissão para anexar novos documentos, como comprovantes de renda extra, mesmo após o cliente entrar em status de refluxo ou formalização. Tatiana Nogueira e Chinnon Santos explicaram as dificuldades arquiteturais de gerar novas tarefas em paralelo, ponderando que a formalização leva cerca de 30 minutos, e discutiram alternativas para permitir que o comercial solicite refluxos ou edições de renda antes da conclusão da formalização.
  - **Visualização de Documentos Anteriores e Complexidade de Reabertura**: Walace Silva defendeu a importância de a equipe visualizar documentos anteriores, como o Crio, para ajudar na quebra de objeções de crédito com clientes. Tatiana Nogueira e Chinnon Santos detalharam que a nova arquitetura automatiza análises após alterações de dados, tornando a reabertura de tarefas um processo complexo que requer validações automáticas de renda para evitar erros na emissão de contratos.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=jftYEoB2bc3xF5477BEMDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
