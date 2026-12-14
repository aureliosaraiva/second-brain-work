# ð Observações  

 abr. 23, 2026

## Daily CJ Tools - Backoffice Platform Squad

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjA0MjNUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Reunião de status técnico abordando correções de ambiente, implementações de funcionalidades e padronização de documentação técnica.  
  
**Status de ambientes e integrações**  
Problemas no Menu de Opções foram atribuídos a falhas de conexão VPN. Implementações do Tarefitas foram validadas com sucesso.  
  
**Desenvolvimento e visibilidade de dados**  
Funcionalidades de visualização de dados de propostas avançaram com a criação de abas dedicadas para análise. Ajustes de layout estão pendentes.  
  
**Centralização da documentação técnica**  
Decidiu-se que toda documentação técnica será centralizada na pasta doc do repositório para garantir acessibilidade e histórico estruturado.

  
  

### Próximas etapas

  - \[Naionara Ramos De Maceda\] Puxar PR: Alterar variáveis do PR existente de Aurelio; aplicar a mesma fórmula para o projeto Carteiritas.
  - \[Eduardo Alves Leonardo\] Criar Draft PR: Puxar ajustes de alteração para ARL e L flow; deixar o PR em formato draft pronto para merge.
  - \[Érica\] Revisar Layout: Verificar o layout das novas abas de dados da proposta; determinar ajustes necessários.

  
  

### Detalhes

  - **Discussão sobre o MDO (Menu de Opções) em Staging**: Kauan Takeda levantou uma dúvida sobre o MDO de home estar em branco no ambiente de \*staging\*, perguntando se seria alguma alteração em curso ou um problema específico de \*home\*. Naionara Ramos De Maceda verificou a situação e confirmou que, para eles, o MDO está "full working" tanto em \*staging\* quanto em produção, sugerindo que o problema pode estar relacionado à conexão VPN da colega.
  - **\*\*Atualizações sobre o \*Closing Lowance\* e \*Tarefitas\*\*\***: Naionara Ramos De Maceda informou que o \*closing lowance\* foi subido recentemente e que a tela inicial não deveria estar com problemas. Naionara Ramos De Maceda relatou ter usado o \*Pull Request\* (PR) de Aurélio Saraiva para o \*Tarefitas\* como exemplo, alterando variáveis, e confirmou que a solução está funcionando em produção e \*staging\*. Eles também mencionaram que tentaram aplicar a mesma lógica no \*Carteiritas\*, mas sem sucesso até o momento.
  - **\*\*Proposta de auxílio no \*Carteiritas\*\*\***: Naionara Ramos De Maceda se ofereceu para puxar o código (PR) que Aurélio Saraiva havia feito para o \*Tarefitas\* e apenas alterar as variáveis, buscando fazer com que a solução funcione para o \*Carteiritas\* também. Aurélio Saraiva agradeceu a oferta, indicando que já havia começado outras tarefas que desviaram sua atenção.
  - **Status do Visualizador de LAPs e Próximos Passos**: Eduardo Alves Leonardo mencionou que o ticket referente a essa área ainda estava em fase de entendimento e questionou se havia algo mais urgente para priorizar. Eduardo Alves Leonardo estava considerando preparar ajustes relacionados à ARL e ao L flow, possivelmente deixando um PR em \*draft\* pronto para quando o ambiente fosse liberado. Kauan Takeda confirmou que, por enquanto, o trabalho no visualizador de LAPs estava concluído, dependendo apenas de novas demandas de Érica.
  - **Atualizações sobre os Dados da Proposta**: Aurélio Saraiva descreveu que criou várias abas para os dados da proposta, incluindo informações de pagamento, contrato, documento, análise de políticas e o sistema de notas utilizado em Alto Fim. Esses dados estão todos em um PR funcional, embora ajustes de \*layout\* sejam necessários, e Érica fará as devidas revisões. Aurélio Saraiva também confirmou a Kauan Takeda que todos esses dados são provenientes da plataforma.
  - **Discussão sobre a Documentação da CONEC**: Kauan Takeda perguntou sobre o local adequado para armazenar a documentação da CONEC, mencionando que estavam tentando usar o Confluence. Aurélio Saraiva esclareceu que existem dois locais: o Confluence para regras e fluxos de negócio, e o repositório do projeto para documentação de estrutura e organização. Eles enfatizaram que a documentação do projeto deve estar no repositório, especificamente na pasta \*doc\*, para evitar dispersão de informações entre diferentes Confluences de equipes.
  - **Critérios para Escolha da Localização da Documentação**: Aurélio Saraiva sugeriu que, se a documentação for relevante e não for apenas para a execução de uma tarefa momentânea, o repositório é o melhor lugar, pois o histórico da aplicação não se altera. Documentação como instruções para adicionar novas abas ou parametrização deve ir para o repositório, onde a própria IA pode ler e usar como referência. Kauan Takeda concordou com a lógica, e ficou definido que a documentação técnica será colocada na pasta \*doc\* do repositório.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=uUVPne-nQU7ZWBDK2XZ3DxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis