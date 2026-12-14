# ð Observações  

 jun. 2, 2026

## Carteirização Decisões Assistidas

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Suenne Baduy](mailto:suenne.baduy@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Ana Brun](mailto:ana.brun@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Walace Silva](mailto:walace.silva@creditas.com) [Miguel Costa](mailto:miguel.costa@creditas.com) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com.br) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Natasha Barros~~](mailto:natasha.barros@creditas.com)

Anexos [Carteirização Decisões Assistidas](https://calendar.google.com/calendar/event?eid=N3VnbGNxM2k4YTQ4bnZkb2Y1aG9wdmgzcjEgdHVsaW8uZnJlaXRhc0BjcmVkaXRhcy5jb20)

Registros da reunião [Gravação](https://drive.google.com/file/d/1pr3PEsAWxzVObpMl30jK_HP2hLajLVRn/view?usp=drive_web) 

  
  

### Resumo

Reunião definiu arquitetura e implementação da carterização no Portal de Operações para otimizar fluxos de trabalho.  
  
**Prioridades e Arquitetura técnica**  
Definiu-se que o foco imediato é a carterização em Auto Equity via Zorro CRM. A integração técnica será conduzida por equipes internas com suporte especializado externo.  
  
**Segurança e Fluxos**  
Implementou-se controle de acesso por filas para evitar conflitos de dados. Diferentes modelos de fluxo entre áreas foram validados, mantendo o escopo exclusivo de distribuição de tarefas.  
  
**Governança e Cronograma**  
Designaram-se pontos focais para liderar a configuração e padronização dos processos. A implementação técnica será concluída em 2 ou 3 semanas, mantendo flexibilidade para modelos operacionais distintos.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Tulio Coelho Lemos Freitas\] Organizar Kickoff Projeto: Organizar o encontro com a equipe da Webpic para tratar da caracterizacao de tarefas. O convite deve incluir os responsaveis pelas areas de Auto Equity e Formalizacao.
  - \[O grupo\] Contatar Webpic: Solicitar o cadastro dos analistas e a configuracao das filas no sistema Zorro CRM junto a Monica. Esta acao e essencial para viabilizar a distribuicao das decisoes assistidas.
  - \[Dalton Concencio, Natasha Barros, Paula\] Mapear Regras Atuais: Levantar e documentar as normas de distribuicao de tarefas de formalizacao e credito. A analise identifica melhorias para implementar na nova arquitetura do portal de operacoes.

  
  

### Detalhes

  - **Contextualização e prioridades do time**: Tulio Coelho Lemos Freitas abriu a reunião coletando informações sobre o tamanho das equipes de comercial e crédito, estabelecendo que a implementação de "Decisões Assistidas" no Portal de Operações tem como foco imediato a área de Auto Equity, enquanto projetos relacionados a Home Equity estão previstos para o terceiro ou quarto trimestre.
  - **Necessidade de distribuição de tarefas**: A equipe discutiu a implementação da carterização para o sistema de Decisões Assistidas, com a concordância de Ana Brun, Walace Silva e Dalton Concencio sobre a necessidade de estruturar a distribuição de tarefas dentro da ferramenta.
  - **Arquitetura da solução**: Tulio Coelho Lemos Freitas explicou que o Zorro CRM funcionará como a plataforma de orquestração, onde o time de CJ Tools enviará as tarefas, e as equipes de planejamento de vendas ou Business Partners serão responsáveis pelo cadastro de usuários e regras de fila, sendo que o Portal de Operações consumirá essas informações para exibir as tarefas aos analistas.
  - **Configuração e suporte especializado**: A configuração das regras e usuários no Zorro CRM será realizada com o auxílio da Webpic, uma empresa terceira especializada na ferramenta, com a supervisão técnica do time de CJ Tools junto à equipe de Auto Equity.
  - **Controle de permissões e segurança**: Em resposta a preocupações sobre conflitos de interesse e acessos indevidos, Ronaldo Dias e Tulio Coelho Lemos Freitas esclareceram que o sistema restringirá a visibilidade das tarefas com base em permissões de fila, garantindo que analistas apenas visualizem as atividades correspondentes aos seus grupos de acesso.
  - **Controle de acesso aos dados**: Ronaldo Dias observou que, além da distribuição de tarefas, haverá a implementação de controles de acesso para gerenciar quais informações específicas cada colaborador pode visualizar no sistema.
  - **Escopo do projeto**: Ronaldo Dias reiterou que a iniciativa atual foca exclusivamente na distribuição de tarefas (carterização) e não engloba, neste momento, a gestão de carteira de leads ou responsabilidades de longo prazo por parte dos consultores.
  - **Fluxo de trabalho de formalização**: Dalton Concencio detalhou que o time de Formalização opera em um modelo de "puxada" através do sistema Surprise, onde os analistas assumem as tarefas conforme a disponibilidade e os Acordos de Nível de Serviço (SLA), sem a necessidade de manter o mesmo lead com o mesmo consultor.
  - **Fluxo de trabalho comercial**: Walace Silva explicou que o time comercial utiliza um modelo híbrido, alternando entre "empurrada" (responsabilidade do início ao fim) e "puxada" (dependendo da efetividade do contato), o que difere dos processos da área de Formalização.
  - **Escopo das decisões assistidas**: Ronaldo Dias esclareceu que as Decisões Assistidas concentram-se em tarefas de decisão, não em atividades de Customer Relationship Management, sendo que a integração para o time comercial está planejada para o terceiro trimestre.
  - **Cronograma e execução do projeto**: Tulio Coelho Lemos Freitas definiu que CJ Tools conduzirá a integração técnica com o Zorro, enquanto o time de Auto Equity deverá colaborar com a Webpic para as configurações de regras, com a expectativa de concluir a implementação em duas ou três semanas.
  - **Pontos focais do projeto**: Dalton Concencio e Natasha Barros foram designados como os pontos focais para o projeto na área de Formalização, sendo responsáveis por participar das sessões de trabalho com a Webpic.
  - **Governança de carterização**: A discussão sobre a governança revelou que, embora o planejamento de vendas gerencie a carterização em outras áreas, na Formalização essa responsabilidade é decentralizada, apresentando uma oportunidade para centralizar e padronizar os processos para maior eficiência operacional.
  - **Próximos passos e otimização de processos**: Tulio Coelho Lemos Freitas planejou uma reunião de início de projeto (kickoff) envolvendo Dalton Concencio, Natasha Barros e Paula para revisar as regras atuais, incentivando a equipe a utilizar o momento para avaliar melhorias, como uma possível migração do modelo de "puxada" para o de "empurrada".
  - **Flexibilidade técnica**: Tulio Coelho Lemos Freitas concluiu que a arquitetura de integração desenvolvida é flexível o suficiente para suportar diferentes modelos de trabalho, exigindo apenas ajustes simples na interface do Portal de Operações conforme necessário.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=pyJzAC1h5nn8eREy87UMDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis