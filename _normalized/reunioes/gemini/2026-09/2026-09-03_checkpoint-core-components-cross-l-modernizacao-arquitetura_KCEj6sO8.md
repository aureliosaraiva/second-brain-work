---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-09-03
datetime_madrid: "2026-09-03 16:03"
datetime_brt: "2026-09-03 11:03"
source: gemini-meet-notes
drive_id: 1P-eIFVsFm28U6ElGq0jSJXzai2onCrWW49YKCEj6sO8
drive_url: "https://docs.google.com/document/d/1P-eIFVsFm28U6ElGq0jSJXzai2onCrWW49YKCEj6sO8/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Ana Brun, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Dalton Concencio, Daniel Gonçalves, Daniely Luz Santos, Eduardo Costa, Eduardo Maçan, Erika Miwa Takahama, Felipe Bergamin, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Guilherme Malinski, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Leonardo Sciola, Lilian Celeguim, Lucas Satiro, Marcelo Rodrigues (Marcelinho), Maria Moreira, Max Barroso, Natasha Barros, Paula Carolina Silva, Raul Sobota, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Victor Barros Maciel, Vitor Ribeiro, Walace Silva, Yasmin Alves]
absent: [Andre Da Silva Cardoso, Carolina Gancev, Chinnon Santos, Guilherme Dekker, Jovana Caetano, Leonardo Cruz, Lucas Souza, Marcelo Lucio Onofre Nogueira, Miriam Komatsu, Vinicius Gomes Felipe]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-03_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-KCEj6sO8.md
raw_id: reu-2026-09-03-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

Discussão sobre otimização de fluxos de distrato e gestão de leads via automação e modularização arquitetural.

**Fluxo de Distrato e Leads**
O fluxo de desistência requer automação para casos pós-assinatura e a regra de descarte de leads foi definida em 30 dias de inatividade.

**Estratégias de Vistoria Automatizada**
A integração de dados via provedores externos foi priorizada para reduzir análises manuais e ampliar o perfil de isenção de vistoria nos processos.

**Arquitetura e Modularização**
A nova estrutura permite processamento paralelo de políticas, evitando dependências de fluxos monolíticos e melhorando a eficiência operacional das tarefas.

## Detalhes

- **Discussão sobre Fluxo de Distrato**: Tatiana Nogueira iniciou o debate sobre o fluxo de distratos. Renan Santos e Ronaldo Dias ponderaram que, com a nova esteira, casos de desistência pós-assinatura podem surgir precocemente, sendo necessário mapear esse processo. A equipe identificou que, embora o atendimento comercial brife o cliente, a automação e o fechamento via Inteligência Artificial podem trazer comportamentos distintos na formalização de desistências.
  - **Processo Atual de Distrato**: Walace Silva explicou que o processo atual de distrato não passa por crédito e é inteiramente manual, envolvendo o envio de e-mails, salvamento de prints ou PDFs no sistema MDO e validação pela formalização. A equipe discutiu a necessidade de verificar com o time de risco ou a pessoa responsável pela formalização se é possível automatizar essa comprovação visual, atualmente feita por e-mail.
  - **Fluxo de Distrato com Desembolso**: Tatiana Nogueira questionou como o fluxo de distrato opera em casos onde já houve desembolso. A equipe debateu se isso envolveria o time de Customer Experience ou de BSP, mas concluiu-se que, uma vez realizado o pagamento, o fluxo segue regras diferentes das desistências sem desembolso.
  - **Validade da Cédula de Crédito Bancário e do Crédito**: Durante a discussão sobre o abandono de contratos pelo cliente, Felipe Lopes Cuore esclareceu que a aprovação de crédito tem validade de 30 dias. Dalton Concencio adicionou que a Cédula de Crédito Bancário expira após 7 dias se não houver avanço para pagamento, impactando o fluxo de desistência.
  - **Revisão da Regra de Descarte de Leads**: Ronaldo Dias propôs rever a regra atual que descarta automaticamente o lead para a esteira antiga após 7 dias de inatividade na nova esteira. A equipe sugeriu aumentar esse prazo para 30 dias, alinhando-o à validade da proposta, para evitar prejuízos na conversão de leads que seguem para a esteira antiga por falta de engajamento.
  - **Precificação e Data de Referência**: Marcelo Rodrigues (Marcelinho) e Felipe Bergamin debateram se a precificação deve usar a data de criação do lead ou a data de aprovação de crédito. Ficou registrado como um ponto de atenção para ajustes futuros na lógica de precificação.
  - **Capacidade Operacional e Nível de Serviço**: Lilian Celeguim mencionou que o tempo máximo de atendimento na mesa é de 2 dias, mas ressaltou preocupações com falhas de fornecedores (como no birô de CEP) que podem travar o processo além desse período.
  - **Criação de Leads na Nova Estrutura**: Walace Silva indagou sobre a possibilidade de o consultor criar leads na nova arquitetura, visto que hoje o sistema barra a criação manual. Renan Santos e Ronaldo Dias discutiram a necessidade de avaliar uma funcionalidade para criação interna de leads, algo atualmente fora do escopo, mas relevante para evitar quebras de expectativa do cliente.
  - **Automação e Atendimento Humano**: Flávio Costa Schechter e Eduardo Maçan argumentaram a favor de focar em automação e agentes de Inteligência Artificial para criação de leads, reduzindo processos manuais. Contudo, Andre Sanches Baliulevicius ponderou que, para clientes que insistem em atendimento humano, a ferramenta deve estar preparada para que o time de atendimento possa atuar com eficiência.
  - **Edição de Dados do Lead**: Ana Brun e Bruna Iosimura levantaram a necessidade de permitir a edição de informações do lead (como e-mail, telefone e endereço) na esteira nova. Foi discutida a importância de rastrear essas alterações e rodar novamente as políticas de crédito ou contrato para garantir a veracidade dos dados.
  - **Políticas de Vistoria e Residência**: Renan Santos questionou a obrigatoriedade de consultar dados externos para tarefas de vistoria e residência. Bruna Iosimura esclareceu que, para vistoria, a política de formalização antiga ainda é usada, mas deve ser evoluída para uma política de vistoria que traga as informações necessárias de forma mais eficiente.
  - **Análise de Vistoria e Reconhecimento Óptico de Caracteres**: Felipe Lopes Cuore explicou que a vistoria atual exige uma análise manual para conferir dados do veículo (chassi, placa, Renavan) contra documentos e sistemas, devido à falta de uma ferramenta de reconhecimento óptico de caracteres automatizada. A equipe reconheceu a oportunidade de evoluir para uma automação no futuro.
  - **Uso de Car Big Data**: Flávio Costa Schechter mencionou o avanço na contratação de um escopo ampliado com a Car Big Data (base completa), que pode trazer dados estruturados para auxiliar na análise de risco e vistoria, reduzindo a necessidade de depender exclusivamente da análise visual de fotos.
  - **Estratégia de Isenção de Vistoria**: Bruna Iosimura propôs separar a estratégia em duas frentes: usar a Car Big Data para aumentar o perfil de isenção de vistoria e, para os casos não isentos, utilizar um único fornecedor para trazer dados de deparo (como Nortix, Infocar ou B3) em vez de rodar uma política complexa.
  - **Modularização do Fluxo na Nova Arquitetura**: Renato Filippelli e Marcelo Rodrigues (Marcelinho) reforçaram a importância de modularizar as políticas e fluxos na nova arquitetura. Foi destacado que o novo fluxo permite o processamento paralelo de tarefas, evitando que o fechamento da pasta dependa de uma única política monolítica no final.
  - **Tratamento de Débitos e Serviços de BSP**: Renan Santos trouxe uma questão do time de BSP (Business Support Platform) sobre o preenchimento automático de valores de dívidas extras que pode gerar erros ou divergências. A equipe decidiu realizar um fórum separado para alinhar o tratamento desses dados com o time responsável.
  - **Ajustes em Consultas de Unidade Federativa**: Renan Santos comentou brevemente sobre a necessidade de ajustes na política de Unidade Federativa para permitir automatização, observando que, embora não seja urgente, é uma melhoria a ser tratada.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=JoZ57K_zb0knp7YwYhgQDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
