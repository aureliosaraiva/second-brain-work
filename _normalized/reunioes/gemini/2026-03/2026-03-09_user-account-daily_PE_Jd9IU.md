---
title: "[User Account] Daily"
date: 2026-03-09
datetime_madrid: "2026-03-09 14:50"
datetime_brt: "2026-03-09 10:50"
source: gemini-meet-notes
drive_id: 1vpCgCpv4WZt6UxkMKdN-pby6DuIhb5Q8HSdPE_Jd9IU
drive_url: "https://docs.google.com/document/d/1vpCgCpv4WZt6UxkMKdN-pby6DuIhb5Q8HSdPE_Jd9IU/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: [Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-09_user-account-daily/gemini-PE_Jd9IU.md
raw_id: reu-2026-03-09-user-account-daily
---

# [User Account] Daily

## Resumo

Rudolfo Borges Oliveira apresentou uma *pull request* sobre a persistência de dados da FIP e Molicar, concluindo o fluxo de trabalho e iniciando o mapeamento de testes e a criação de *tasks* de *layout*, além de ajustar o *Code Owner* e corrigir a linkagem de ferramentas. David Alves Pereira resolveu duas *tasks*, implementou ajustes de *deployment* e informou sobre a criação do *endpoint* de testes, notando também que as alterações de *linting* impactaram o BFF, enquanto Lucas Souza questionou sobre o volume de chamadas no Slack e levantou a preocupação de Ronaldo sobre um *gap* na migração de *Person* para contratos com garantidor. A equipe concordou em liberar a edição do campo de nome no *backoffice* para consultores como uma solução para dados corrompidos.

## Detalhes

- **Revisão de Código e Implementações na FIP/Molicar**: Rudolfo Borges Oliveira apresentou uma \*pull request\* (PR) em revisão de código, abordando preocupações anteriores sobre a unicidade de dados e o preenchimento da origem da FIP, informando que a persistência dos dados da FIP e Molicar foi implementada. Foi esclarecido que atualmente não é possível fazer a inserção de novos dados ou \*updates\* no \*assets\* diretamente, apenas alterando todos os valores ou atualizando dados de tabela FIP e Molicar. Rudolfo Borges Oliveira planeja criar um \*thread\* para resumir as descobertas sobre inserção de informações específicas e as alternativas necessárias.
  - **Progresso em Tarefas de Layout e Mapeamento de Testes**: Rudolfo Borges Oliveira concluiu o fluxo de trabalho na sexta-feira e começou a mapear o restante dos testes para implementação no \*boot\*, iniciando a criação das \*tasks\* para o \*layout\* das telas. David Alves Pereira mencionou que as duas \*tasks\* sob a responsabilidade delu foram resolvidas e estão prontas para avaliação, incluindo ajustes para resolver problemas de \*deployment\* e a remoção de itens sugerida por Alcov. David Alves Pereira informou também que está aproveitando códigos de um \*endpoint\* anterior para criar o \*endpoint\* de testes, e validará o contrato com Rudolfo Borges Oliveira posteriormente.
  - **Ajustes de Code Owner e Linkagem de Ferramentas**: Rudolfo Borges Oliveira mencionou que adicionou o \*Code Owner\* e corrigiu questões de linkagem nas ferramentas que não estavam funcionando corretamente, um ponto levantado por Covel. David Alves Pereira observou que as alterações de \*linting\* também afetaram o BFF, trocando aspas simples por duplas em arquivos de autenticação, e a ferramenta ajustou os \*generators\* para impactar apenas o módulo gerado, evitando alterações indesejadas em outros projetos. Rudolfo Borges Oliveira planeja priorizar a criação das telas de \*layout\*, fazendo a integração com o BFF e o \*layout\* em paralelo com o trabalho de David Alves Pereira no BFF.
  - **Engajamento da Equipe e Comunicação no Slack**: Lucas Souza perguntou sobre o volume de chamadas e tickets no Slack, e Rudolfo Borges Oliveira respondeu que na última semana houve apenas casos no canal de \*collection fins account\*, sem chamadas no privado. Rudolfo Borges Oliveira confirmou ter conversado com Samuel, passando detalhes sobre os casos, mas adiou o refinamento da questão de exclusão de endereço, pois a semana está sobrecarregada, e focará em terminar o P. Eles concordaram que quatro casos de problema com endereço não justificam um refinamento urgente.
  - **\*\*Discussão sobre Migração e Dados Corrompidos (\*Person\*)\*\***: Lucas Souza levantou uma preocupação de Ronaldo sobre um \*gap\* na migração de \*Person\* para contratos com garantidor, que causou a falta de dados em alguns registros, e a preocupação de surgimento de novos casos. Rudolfo Borges Oliveira e David Alves Pereira confirmaram que o problema pode ocorrer quando a última versão do V1 e V2 são idênticas e estão sem dados, apesar de versões anteriores do V1 possuírem as informações, o que não é resolvido pela migração padrão. David Alves Pereira mencionou que mapearam e ajustaram esses casos na base, mas a identificação de todos os casos hoje é complexa e pode exigir acesso à base de \*Person\* para uma correção em massa.
  - **Proposta para Liberar Edição de Nome no Backoffice**: Rudolfo Borges Oliveira sugeriu que, para resolver o problema de dados corrompidos (onde a falta do nome quebra o fluxo SGM), seria útil liberar a edição do campo de nome no \*backoffice\* para os consultores. Atualmente, os consultores só podem editar contato e endereço, mas no \*Green Care\* eles resolviam esses problemas sozinhos. A liberação da permissão é simples, envolvendo a adição de permissões para alteração de dados pessoais no \*yaml\* de permissionamento, e Aurélio já deu o aval. A equipe concorda que, por ser uma alteração rápida, vale a pena o esforço para fechar este pacote de edição.

## Próximos passos

- Rudolfo Borges Oliveira fará um resumo na thread sobre o que foi coletado para definir o que será incluído, especialmente se for preciso inserir alguma informação específica.
  - Rudolfo Borges Oliveira começará a puxar as tasks de criação de layout das telas.
  - David Alves Pereira validará com Rudolfo Borges Oliveira o contrato certinho que voltará para o pro.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ZFQVrzQVTb6O-8kyRpO5DxITOAIIigIgABgFCA&detailid=standa
