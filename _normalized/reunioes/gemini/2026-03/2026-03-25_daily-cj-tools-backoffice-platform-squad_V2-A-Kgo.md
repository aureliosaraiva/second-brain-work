---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-03-25
datetime_madrid: "2026-03-25 15:33"
datetime_brt: "2026-03-25 11:33"
source: gemini-meet-notes
drive_id: 1y9lMG4ks3WOZdzYOxuiyWC0uYxReQb4CM-YV2-A-Kgo
drive_url: "https://docs.google.com/document/d/1y9lMG4ks3WOZdzYOxuiyWC0uYxReQb4CM-YV2-A-Kgo/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-25_daily-cj-tools-backoffice-platform-squad/gemini-V2-A-Kgo.md
raw_id: reu-2026-03-25-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

O novo projeto do visualizador de Proposta de Empréstimo (LAP) exige a agregação de dados de diversos domínios via um novo módulo de *Application* para evitar consultas a múltiplas plataformas.

**Refinamento do Visualizador de LAP**
O progresso inicial foi limitado, concentrado em refinar o visualizador de LAP, que exigirá dados de *person assets* e *pricing*. O desafio é estruturar a nova página de visualização de LAP dentro do *backoffice*.

**Estrutura do Módulo de Application**
O módulo *Application* será o agregador central, contendo duas rotas principais: uma para busca e outra para a visualização de abas de detalhes. Esse módulo previne a duplicação de componentes, garantindo a manutenção pela equipe de domínio específico.

**Estratégia de Desenvolvimento e Dados**
A estratégia de desenvolvimento inicial é construir a interface do usuário com componentes React e dados *mockados* dentro do novo pacote **application**. A consulta de dados será simplificada via uma rota REST no *frontend* que executa *queries* de GraphQL no *backend*.

## Detalhes

- **Atualizações de Progresso e Refinamentos Iniciais**: O progresso nos pacotes atuais foi limitado, com Naionara Ramos De Maceda relatando que o "Middel" ainda está em teste na parte das "tarefitas". Eduardo Alves Leonardo não avançou muito, concentrando-se em refinamentos para o visualizador de LAP (Proposta de Empréstimo), e busca ajuda para integrar a parte de acesso à base de conhecimento via Confluence. Kauan Takeda indicou que já existem histórias escritas, mas ainda há definições pendentes sobre o visualizador de LAP.
  - **Contextualização do Novo Projeto (Visualizador de LAP)**: O time está desenvolvendo uma nova página que incluirá uma funcionalidade de busca para exibir várias LAPs. Ao clicar em uma LAP, uma página de visualização será aberta para mostrar informações detalhadas do cliente, que inicialmente se pensava que viriam apenas da LAP, mas agora se sabe que exigirá dados de "person assets" e possivelmente de \*pricing\*. O desafio principal é estruturar isso dentro do \*backoffice\* e da plataforma.
  - **Estrutura de Pacotes e Roteamento de Módulos**: O módulo da LAP será um pacote, similar a \*Person\*, e terá duas rotas principais: uma para busca (listar CPF e afins) e outra para listar o conteúdo e as abas de detalhes. O conteúdo de cada aba não residirá necessariamente no componente principal da LAP; ele virá de outros pacotes, pois cada pacote deve ter um contexto distinto. Aurelio Saraiva demonstrou que um componente de outro pacote pode ser importado para ser renderizado.
  - **Gerenciamento de Dados e Componentes Inter-Pacotes**: O componente (como, por exemplo, o de biometria) deve ser importado do seu respectivo módulo, e é responsável por coletar seus próprios dados, exigindo apenas o ID do que será processado. Dentro do componente, existe sua própria lógica de \*getters\* e rotas de API para lidar com o processo de coleta de dados. A LAP é essencialmente um agregador de pouquíssimos dados que se encontram dispersos em diversas plataformas.
  - **\*\*Motivação para o Módulo de \*Application\* como Agregador\*\***: O módulo de \*Application\* serve como um agregador central para as informações de uma proposta de empréstimo. A criação deste módulo evita que a operação tenha que consultar dados em múltiplas plataformas separadas (como dados de \*Person\*, \*Conditions\*, \*Assets\* e \*Timeline\*) para obter uma visão clara. Essa abordagem também impede a duplicação de componentes, como \*panels\*, garantindo que a manutenção seja feita pela equipe responsável pelo contexto específico, sem a necessidade de alterações no módulo da LAP.
  - **Estrutura do Header e Abas por Tipo de Produto**: O \*header\* da página deve ser dinâmico, mudando conforme o tipo de produto (ex: \*auto\*, \*home\*, \*seguro\*), para exibir informações rápidas relevantes. O componente do \*header\* pode residir dentro do módulo de \*Application\* e ser renderizado condicionalmente pelo tipo de produto da LAP. Atualmente, não há um pacote \*auto\* ou \*home\*, pois existem pacotes que são domínios de negócio.
  - **Uso de GraphQL para Simplificar a Consulta de Dados**: Para simplificar o processo de consulta, é possível usar GraphQL, mas ele só é acessível via \*backend\*. O \*frontend\* deve chamar uma rota REST que, por sua vez, executa a \*query\* do GraphQL, buscando e agregando dados de \*LAP\*, \*Assets\* e \*Person\* para retornar o resultado. Isso é feito por razões de segurança, para prevenir o vazamento de dados e garantir que o usuário final não possa manipular a resposta.
  - **Implementação de GraphQL e Esquemas de Dados**: Não há um servidor GraphQL rodando, mas sim uma biblioteca \*standalone\* chamada \*\*Platforma Graphic\*\*. Esta biblioteca contém toda a estrutura de mapeamento de campos e esquemas que são compartilhados. O desenvolvimento se concentrará em criar a \*query\*, pois o restante da estrutura de dados já está disponível, incluindo esquemas de \*Pricing\*. Se um novo campo precisar ser adicionado, o time deverá abrir um \*Pull Request\* para atualizar o esquema de dados na biblioteca.
  - **Estratégia de Desenvolvimento para a UI**: Aurelio Saraiva sugere que, inicialmente, se construa toda a interface do usuário (UI) dentro do pacote \*Application\*, usando componentes React e dados \*mockados\*. Uma vez que a UI esteja totalmente funcional, o time deve começar a trabalhar nas chamadas de API e, só então, mover os componentes de dados para seus respectivos pacotes de contexto.
  - **Dados de Pricing na LAP e Testes**: Eduardo Alves Leonardo levantou dúvidas sobre como obter o ID de \*pricing\* ou o ID de simulação, que é um dado necessário para o \*endpoint\* de \*pricing\*. Foi confirmado que o dado de \*pricing\* está em \*conditions\* dentro da documentação da LAP. Como muitos campos da LAP são opcionais, é provável que o time precise gerar uma LAP mais completa ou realizar operações de POST/PATCH para criar a informação necessária para os testes.
  - **Próximos Passos e Nomenclatura de Pacotes**: Kauan Takeda agradeceu o esclarecimento e indicou que o time começará a trabalhar na UI, prevendo que a ajuda de Aurelio Saraiva será necessária na próxima semana para o primeiro \*endpoint\*. Aurelio Saraiva recomendou criar o pacote com o nome \*\*application\*\* (no singular, como os demais pacotes existentes no \*backoffice\*), sem o prefixo \*Loan\*. Isso ocorre porque o serviço de \*Loan Application\* será renomeado no futuro para incluir outros produtos, como seguros.

## Próximos passos

- Kauan Takeda e a equipe construirão toda a UI com componentes React e painéis com dados mocados dentro do pacote de application, e só depois começarão a trabalhar nas chamadas DPI e nos gateways, movendo os pacotes para os contextos corretos.
  - Kauan Takeda criará o pacote com o nome 'application' (singular), sem a palavra 'Long' na frente, seguindo o padrão dos outros pacotes existentes.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=_nBdjugdnf-JkY1Id8n_DxIOOAIIigIgABgFCA&detailid=standa
