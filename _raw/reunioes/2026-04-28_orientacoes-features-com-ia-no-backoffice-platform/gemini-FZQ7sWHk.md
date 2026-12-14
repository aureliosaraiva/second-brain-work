# ð Observações  

 abr. 28, 2026

## Orientações features com IA no backoffice-platform

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Darlene Da Silva Coelho](mailto:darlene.coelho@creditas.com) [Fabiana Mendes (Fabi)](mailto:fabiana.mendes@creditas.com)

Anexos [Orientações features com IA no backoffice-platform](https://calendar.google.com/calendar/event?eid=NDZyMjVxNTA0MTdnNjIzamltaWs0dTYxMmEgZmFiaWFuYS5tZW5kZXNAY3JlZGl0YXMuY29t)

Registros da reunião [Gravação](https://drive.google.com/file/d/1TUqWyoufawA8OcS0mbgOjCJufu1g2ZZa/view?usp=drive_web) 

  
  

### Resumo

Demonstração focada na automação do desenvolvimento com IA via comandos personalizados create plan e execute plan utilizando Cloud Code, enfatizando a aceleração do fluxo de trabalho e autonomia na criação de novos módulos.  
  
**Demonstração de comandos de IA**  
A demonstração cobriu a utilização dos comandos personalizados create plan e execute plan no Cloud Code, mostrando como a IA analisa tarefas do Jira para gerar planos de execução passo a passo. O processo utiliza um ciclo chamado *dev loop* que implementa, revisa código e executa testes 5 vezes antes de comitar automaticamente.  
  
**Disponibilidade e Fluxo de Trabalho**  
Os comandos de IA funcionam no terminal, independente da IDE, e o *plugin* será liberado em breve, permitindo que as equipes comecem a utilizar o fluxo automatizado imediatamente. Foi discutida a limitação atual do sistema em usar imagens de referência e o foco mínimo em *prompting* para o desenvolvimento funcional.  
  
**Estrutura para Módulos Específicos**  
Foi decidido que o recomendado é criar um pacote específico para Insurance dentro do backoffice platform para alojar o BFF e esquemas Graph. Essa estrutura garante que o time de seguros terá autonomia total para aprovar *merges* e fazer alterações sem depender da equipe CJ Tools.

  
  

### Próximas etapas

  - \[Aurelio Saraiva\] Preparar Exemplo Plataformas: Criar exemplo de implementação no Backoffice Platform e Creditas Lab. Demonstrar padrões de prompt ou ferramentas próprias para ganho de agilidade.
  - \[Aurelio Saraiva\] Liberar Plugin: Finalizar e disponibilizar o plugin com comandos personalizados. Garantir que esteja pronto para instalação entre hoje e amanhã.
  - \[Fabiana Mendes (Fabi)\] Configurar Cloud Code: Instalar e configurar o Cloud Code no terminal local. Realizar a autenticação e testar a utilização no dia a dia.
  - \[Fabiana Mendes (Fabi)\] Criar Módulo Seguros: Rodar comando para criar package Insurance dentro do Backoffice Platform. Criar branch separada e abrir PR somente com a estrutura básica do módulo vazio.

  
  

### Detalhes

  - **Introdução e Objetivo da Demonstração da IA**: Fabiana Mendes (Fabi) iniciou a reunião solicitando a Aurelio Saraiva uma demonstração de como eles estão utilizando a IA para agilizar o desenvolvimento da nova parte de \*backoffice\* (LOA), buscando entender o que pode ser implementado para ganharem agilidade. Aurelio Saraiva afirmou que estava preparando a demonstração e que iria mostrar \*prompts\* e comandos que utiliza para compartilhar com a empresa, os quais estavam sendo reunidos em um \*plugin\* para ser instalado no \*Cloud Code\*.
  - **\*\*Comandos Chave e Fluxo de Trabalho com o \*Create Plan\*\*\***: Aurelio Saraiva explicou que, geralmente, eles utilizam o comando \`create plan\`, que recebe a descrição da tarefa (do \*Jira\*) e analisa o projeto para escrever um documento \*MarkDAL\* no repositório com as tarefas organizadas em um processo passo a passo. O \`create plan\` garante que as tarefas sejam executadas em ordem de dependência, e embora o plano possa ser revisado, Aurelio Saraiva afirmou que, na maioria das vezes, eles não revisam mais o plano para economizar tempo.
  - **\*\*Processo de Implementação e Ciclo de \*Dev Loop\*\*\***: Após a criação do plano, o comando \`execute plan\` é acionado para ler o \*MarkDAL\* e iniciar o processamento. Este processo é chamado de \*dev loop\*, que implementa, faz \*code review\* e executa testes por cinco vezes antes de passar para a próxima tarefa. Ao final, tudo é comitado automaticamente, e a única coisa que precisa ser feita é abrir um \*Pull Request\* (PR).
  - **Instalação e Ambiente de Execução dos Comandos**: Os comandos são executados diretamente no terminal e não dependem de uma \*Integrated Development Environment\* (IDE) específica. Aurelio Saraiva indicou que os agentes utilizados são baseados no \*Open\*, e para que os comandos funcionem, é necessário instalar um \*plugin\* de codificação e \*code review\*, seguido pelo \*plugin\* que libera os comandos específicos. O \*plugin\* é instalado no terminal, e não no editor de código.
  - **\*\*Conscientização sobre Dependências e Limitações do \*Cloud Code\*\*\***: Aurelio Saraiva demonstrou o fluxo rodando um comando no \*Cloud Code\* dentro do projeto \*backoffice\*, explicando que o comando já entende onde mexer porque é executado de dentro do diretório do projeto. Fabiana Mendes (Fabi) levantou a questão sobre o \*Cloud Code\* não ser compatível com \*Linux\*, mas Aurelio Saraiva esclareceu que o \*Cloud Code\* é uma interface de terminal e deveria funcionar. Uma limitação atual é que o sistema não consegue utilizar imagens de referência, embora existam \*prompts\* sendo desenvolvidos para acessar o \*Figma\*.
  - **\*\*Uso Mínimo de \*Prompting\* e Foco no Processo de Desenvolvimento\*\***: Aurelio Saraiva enfatizou que eles não gastam muito tempo escrevendo \*prompts\*, concentrando-se no processo. Eles recomendam passar as instruções da tarefa, o padrão do projeto e detalhes específicos (como se é uma tabela), permitindo que o sistema construa o \*layout\* e a estrutura seguindo o padrão \*Material A\*. Fabiana Mendes (Fabi) notou que o sistema é mais eficaz no desenvolvimento funcional do que o \*Copilot\* do VS Code, que elas usam para a parte visual.
  - **Status da Disponibilidade dos Comandos e Outras Funcionalidades**: O conjunto de comandos personalizados (como \`create plan\` e \`execute plan\`) ainda não está disponível para instalação. Aurelio Saraiva informou que eles planejavam finalizar a liberação do \*plugin\* entre aquele dia e o dia seguinte, permitindo que a equipe de Fabiana Mendes (Fabi) comece a utilizá-los. Além disso, Aurelio Saraiva mencionou a existência de outros comandos automatizados, como o \`fixi\` para resolver problemas de \*Continuous Integration\* (CI) e o \`retrô\` para analisar o fluxo de trabalho e sugerir melhorias para a próxima vez.
  - **Estrutura de Projeto para Componentes Específicos e Autonomia**: Fabiana Mendes (Fabi) solicitou esclarecimentos sobre a implementação de \*features\* específicas de seguros (Insurance) e onde deveriam estar, pois a intenção era realizar a \*request\* direto no \*Backoffice Platform\*. Aurelio Saraiva explicou que o \*Backend For Frontend\* (BFF) é sempre necessário e que o recomendado é criar um pacote específico para \*Insurance\* dentro do \*backoffice platform\* para alojar o BFF e os esquemas \*Graph\*. Essa abordagem garante que o time de seguros tenha autonomia total para aprovar \*merges\* e fazer alterações dentro de sua pasta sem depender do time de \*CJ Tools\*, desde que não mexam em componentes \*cross\* ou compartilhados.
  - **Criação e Implementação de Módulos Específicos**: Aurelio Saraiva mencionou que existe um comando pronto para criar novos \*packages\* com a estrutura inteira. Eles recomendaram criar o módulo \*Insurance\* vazio em uma \*branch\* separada e enviar um PR para aprovação da estrutura básica antes de adicionar \*features\*. Aurelio Saraiva sugeriu que Fabiana Mendes (Fabi) tentasse pedir ao agente para ler a documentação de criação de módulos e criar o módulo \*Insurance\* via agente, pois o comando também funciona dessa forma.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=FmWeMnfnSsKOfbTmCyMfDxIYOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis