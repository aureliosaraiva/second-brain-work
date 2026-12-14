---
title: "[Novo Auto Equity] Troca de Conhecimento"
date: 2026-03-03
datetime_madrid: "2026-03-03 19:07"
datetime_brt: "2026-03-03 15:07"
source: gemini-meet-notes
drive_id: 1FFXGO6sQreeGfaKasNcu6X9U21VCABk3ZVm1Q5CkGjU
drive_url: "https://docs.google.com/document/d/1FFXGO6sQreeGfaKasNcu6X9U21VCABk3ZVm1Q5CkGjU/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Core Components - Arquitetura Auto/Home & Implantação - Devs, Core Components - Orchestrator & LAP - Devs, Eduardo Alves Leonardo, Henrique Luiz Sousa, Naionara Ramos De Maceda, Renan Santos, Ronaldo Dias, Rudolfo Borges Oliveira, Tatiana Nogueira]
absent: [Aurelio Saraiva]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-03_novo-auto-equity-troca-de-conhecimento/gemini-1Q5CkGjU.md
raw_id: reu-2026-03-03-novo-auto-equity-troca-de-conhecimento
---

# [Novo Auto Equity] Troca de Conhecimento

## Resumo

Mateus Alcova apresentou o Portal de Operações, uma iniciativa de unificação dos *backoffices* da empresa em uma estrutura de *monorepo* modular orientada a domínio, visando integração, reuso de código e melhorias de performance e segurança. A solução utiliza NX Affected para otimizar a *pipeline* de *build* e *deploy*, garantindo testes e *builds* apenas nos projetos alterados, e incorpora um Design System customizado (Marty UI) e autenticação centralizada, sendo Aurélio o responsável por modificar o *generator* NX para a criação de novos pacotes. Naionara Ramos De Maceda e Mateus Alcova discutiram o caso de uso da migração da tela de formalização de *autofim*, que gerou economia, e Mateus Alcova revisou as métricas de performance da aplicação, indicando que a performance está "bem legal". Marcelo Rodrigues (Marcelinho) agradeceu o compartilhamento das informações.

## Detalhes

- **Evolução da Plataforma Backoffice**: Mateus Alcova apresentou a iniciativa Portal de Operações, visando unificar todos os backoffices (MDOs) da empresa em uma única estrutura, migrando de sistemas isolados com \*stacks\* separadas. Essa unificação busca resolver problemas de isolamento de sistemas, aproveitando o \*backoffice\* guarda-chuva anterior, mas introduzindo uma estrutura de \*monorepo\* para permitir a integração e o reuso de código entre os sistemas, garantindo velocidade, consistência e controle.
  - **Estrutura Modular e Orientada a Domínio (Monorepo)**: A solução utiliza um \*monorepo\* modular orientado a domínio de negócio, estruturado em pastas \*apps\* (contendo o aplicativo e o BFF) e \*packages\*. Essa separação de responsabilidades isola bem as funcionalidades, com \*packages\* de \*app\* focados no cliente (componentes, páginas) e \*packages\* de BFF contendo regras de negócio e \*gateways\* para chamadas externas.
  - **\*\*Arquitetura de Consumo e \*Build\*\*\***: As aplicações \*App\* e BFF são as únicas que fazem \*deploy\* isolado, consumindo os pacotes diretamente, que não são carregados em um registro privado do NPM. Esta arquitetura garante um único arquivo \`package.json\` para todas as bibliotecas, e as aplicações são direcionadas ao \*deploy\* (atualmente via Cloud Flare) conforme a necessidade.
  - **Otimização de Pipeline com NX Affected**: Para garantir uma \*pipeline\* sustentável e evitar lentidão no \*build\* e \*deploy\* em um \*monorepo\* crescente, a plataforma utiliza a ferramenta NX com o recurso NX Affected. O NX Affected cria um grafo de dependências e, em caso de alteração em um pacote, ele identifica e informa apenas os projetos afetados, permitindo que somente os testes e \*builds\* dos itens alterados sejam executados no \*Quality Gate\* e no \*pipeline\* de CI/CD.
  - **Otimização na Criação de Artefatos**: A otimização do processo está centrada na criação de artefatos, onde o sistema empacota apenas o que foi alterado, evitando um \*build\* "burro" que geraria artefatos para todo o \*codebase\*. Esta segmentação de empacotamento é crucial para a sustentabilidade da ideia de \*monorepo\*, conforme Mateus Alcova afirmou.
  - **Melhoria da Experiência de Desenvolvedor (DevEx)**: A adesão à nova estrutura é suportada por melhorias na experiência de desenvolvimento, como o uso de um \*generator\* NX modificado por Aurélio. Este \*script\* permite gerar um novo pacote (para um novo \*backoffice\* ou fluxo) com uma única linha de comando, já seguindo o padrão de separação de responsabilidades (EP e BFF isolados).
  - **Implementação e Uso do Design System**: A equipe desenvolveu um Design System de forma rápida, utilizando o Material UI (Marty UI) e aplicando um método de \*style overhide\* (customização via tema) em vez de criar uma camada de abstração. Isso permite que, ao importar um componente do Material UI, ele já reflita as alterações visuais personalizadas, o que facilita o uso de agentes de IA.
  - **Benefícios e Métricas da Nova Estrutura**: Os benefícios da estrutura incluem manutenção e resolução de problemas de segurança em escala devido à centralização no \*monorepo\*. Além disso, a plataforma conseguiu garantir uma cobertura mínima de 80% nos testes unitários do projeto, graças ao uso do NX Affected, que permite aplicar o \*Quality Gate\* apenas nos pacotes alterados.
  - **Case de Migração de Formalização de Autofim**: Um caso de uso notável foi a migração da tela de formalização de \*autofim\* (antiga solução com Sales Force) para uma solução que utiliza o Zorro CRM e um microsserviço interno chamado CRM Bridge. Este projeto entregue no final do ano anterior gerou uma economia de 2 milhões por ano e foi concluído em aproximadamente um a dois meses.
  - **Funcionalidade e Contexto da Tela de Autofim**: A nova tela de formalização de \*autofim\* está dentro do \*monorepo\* e utiliza o \*Design System\* da plataforma, fornecendo um \*layout\* padrão (com \*bread crumb\* e título). A Naionara Ramos De Maceda esclareceu que a proposta só chega ao \*backoffice\* para atuação da operação após o lojista inserir informações suficientes (a partir da versão 15 ou 16).
  - **Melhoria no Desempenho do Quality Gate**: Um desafio inicial foi a demora do \*Quality Gate\* (chegando a 16 minutos) quando uma alteração afetava todos os pacotes. A solução foi o aumento do poder da máquina de \*build\* (oito núcleos) e a otimização com o NX, que executa processos em paralelo, resultando em uma redução de tempo de até 50%.
  - **Status e Gargalos de Staging**: Embora o projeto ainda não possua um link de \*preview\* por \*Pull Request\* (PR), o que é considerado crucial, as PRs atuais vão direto para o ambiente de \*staging\*. Existe uma previsão de que a ausência de um \*preview\* por PR se tornará um gargalo à medida que mais pessoas começarem a trabalhar na plataforma.
  - **Autenticação Centralizada e Controle de Acesso**: A autenticação está centralizada nos pacotes \`authentication\` e \`authorization\`, lidando com controle de acesso e utilizando um \*gateway\*. A arquitetura permite o controle de permissões em diferentes níveis (componente, tela, rota), como implementado na tela de formalização de \*autofim\*, por meio de um \*hook\* customizado que abstrai o \*use permissions\* genérico.
  - **Processo de Criação de Novo Módulo (Package)**: Para criar um novo módulo, o desenvolvedor executa o comando via NX (o que gera a estrutura) e, em seguida, precisa configurar manualmente as rotas nas duas aplicações (\*App\* e BFF). Além disso, é necessário adicionar manualmente a chave \*code owners\* em cada pacote novo para garantir o processo de revisão de código, um passo que foi identificado como potencialmente automatizável.
  - **Integração com Microsserviços e Segurança (Graphql)**: Para comunicação com microsserviços externos e \*APIs\*, a plataforma utiliza um cliente HTTP interno que se integra ao pacote de autenticação, garantindo que o processo seja semelhante para todas as requisições. A plataforma utiliza um GraphQL centralizado para uso interno, que possui seu próprio processo de autenticação.
  - **Escopo Atual e Prioridades de Teste**: O projeto está focando apenas em testes unitários, com uma cobertura mínima de 80%, e por enquanto não possui testes \*end-to-end\* (como Cypress). A priorização de testes unitários foi uma escolha de tempo para garantir a cobertura mínima, já que o projeto é relativamente novo.
  - **Revisão da performance e page views**: Mateus Alcova revisou as métricas de performance e page views da aplicação, utilizando o DataDog para analisar o tráfego e outros dados, embora notando um novo serviço de \*session replay\* que não foi contratado. Eles observaram que a performance está "bem legal" e que a aplicação está "saudável". A análise indicou que há um acesso considerado bom, com um \*page view\* (PV) ao longo de uma semana.
  - **Encerramento da apresentação**: Mateus Alcova concluiu a apresentação dos dados e métricas, indicando que era tudo o que tinham para compartilhar. Marcelo Rodrigues (Marcelinho) agradeceu o compartilhamento das informações. Todos se despediram ao final da sessão.

## Próximos passos

- Gustavo Bertolino irá verificar se é possível criar uma 'skill' que possa executar e injetar as chaves de code owners automaticamente nos pacotes.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=2Hcs8Cjiomvn1vzMPuG_DxIUOAIIigIgABgFCA&detailid=standa
