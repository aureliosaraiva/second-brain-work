# **ð Observações**  

 nov. 16, 2026

## **\<AF-SD\> Planning**

convidado [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjExMTZUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?usp=drive_web&tab=t.997zxpy3dyc2) 

  
  

### **Resumo**

Reunião analisou métricas do Chi e planejou testes do Harness com telemetria.  
  
**Métricas e Evolução do Chi**  
Métricas semanais demonstraram que o uso do Chi reduziu pela metade a taxa de falha e o retrabalho. Equipe debateu a remoção de outliers e focará em estabilizar métricas e integrar subagentes.  
  
**Telemetria e Harness Alpha**  
Telemetria do Harness foi demonstrada com sucesso usando o Datadog em ambiente de staging. Nova versão beta será testada internamente para evitar quebras no ambiente geral.  
  
**Alinhamento e Ajustes Finais**  
Reunião de arquitetura será usada para refines e configuração da telemetria nas máquinas. Atividades do Harness ficarão em espera temporária para evitar manutenção simultânea.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Criação de versão de teste para o Harness** O time discutiu criar uma versão alfa ou beta separada para testes internos antes de subir alterações estruturais do Harness para toda a empresa.

  

## **Alinhada**

  - **Suspensão temporária das atividades de Harness** O grupo concordou em colocar em espera as atividades e melhorias do Harness para focar em testes.
  - **Implementação de opt-in para atualizações** A equipe aprovou a exigência de uma variável de ambiente de opt-in para as atualizações automáticas antes de liberá-las para todos.

  
  

### **Próximas etapas**

  - \[Manoel Jose De Freitas Neto\] Investigar bloqueio de PRs: Investigar a causa do bloqueio de PRs que, embora classificados como aprováveis pelo sistema, não permitem a finalização do merge.
  - \[Manoel Jose De Freitas Neto\] Integrar AI Memory: Integrar o AI Memory ao MCP Gateway e garantir a conexão com o zelador via GitHub Actions.
  - \[Aleff Alves Porto\] Criar dashboard de métricas: Criar um painel de métricas dedicado no dashboard para visualização das classificações de risco e performance.
  - \[Aleff Alves Porto\] Configurar limpeza de aprendizados: Habilitar o job de limpeza automática dos registros de aprendizado no Chi.
  - \[Aleff Alves Porto\] Atualizar Chi: Atualizar o Chi para a versão mais recente do upstream do Alibaba.
  - \[Mateus Teixeira Castro\] Melhorar Harness: Assumir iniciativas de melhoria no Harness para aumentar o contexto e proficiência na ferramenta.
  - \[Daniel Gonçalves\] Compartilhar artigo de engenharia: Compartilhar o artigo da engenharia da Uber sobre estruturas de grafos para comunicação entre sistemas internos no canal da equipe.
  - \[O grupo\] Configurar Telemetria: Configurar a coleta de telemetria do Harness nas máquinas de desenvolvimento para permitir testes iniciais.
  - \[Manoel Jose De Freitas Neto\] Preparar Proposta Harness: Elaborar um plano de versionamento para a nova versão do Harness e definir a estratégia de implementação.
  - \[O grupo\] Discutir Arquitetura: Debater a proposta de versionamento e a configuração das máquinas durante a reunião das 15 horas.
  - \[Aleff Alves Porto\] Solicitar Mudança: Solicitar a Leandro que realize a alteração de organização na plataforma de trabalho.
  - \[Manoel Jose De Freitas Neto\] Atualizar Documento: Finalizar o documento de design incorporando as observações e ADRs sugeridas por Joseph e Woodson.

  
  

### **Detalhes**

**Abertura e Relatos de Viagem**: Daniel Gonçalves, Aleff Alves Porto e Mateus Teixeira Castro conversam no início da reunião sobre o fim de semana e os perrengues enfrentados no trânsito durante o retorno para casa devido a obras e trechos de pista única na rodovia Fernão Dias e na rota para o triângulo mineiro ([00:00:16](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.vtvyxklpn23j)).

-----

**Problemas de Saúde e Atraso de Manoel**: Manoel Jose De Freitas Neto entra atrasado na reunião e justifica que estava em consulta médica tratando de uma forte infecção urinária, mencionando o uso de medicamentos como bactrim e a ingestão de muita água e chá ([00:02:38](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.j34x04k05rbu)).

-----

**Problemas Técnicos de Computador**: Daniel Gonçalves relata lentidão e travamento em seu computador por falta de reinicialização após hibernação prolongada, enquanto Aleff Alves Porto comenta sobre o consumo excessivo de memória causado por instâncias de Docker rodando em sua máquina ([00:03:39](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.3wqoadqtmmwk)).

-----

**Planejamento da Semana Curta e Dependências do Chi**: Daniel Gonçalves aponta que a semana é mais curta devido a um feriado na sexta-feira e questiona o fluxo da planejamento, relembrando a dependência do trabalho de Aleff Alves Porto sobre categorização de pull requests (PRs) no request analyzer para permitir que o Chi atue como aprovador válido em repositórios nível 2 sem depender exclusivamente do nível 1 ([00:05:57](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.vb2jm7y2wj42)).

-----

**Status da Classificação de Risco e Merge de PRs pelo Chi**: Manoel Jose De Freitas Neto confirma que a classificação automática de risco de PRs pelo Chi já está ativa e bloqueia ou libera PRs, embora relate um problema no repositório de memória do AI (AI memory) onde um PR classificado como necessitando de codex foi impedido de ser mesclado mesmo pelo Codex ([00:07:44](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.h67zvr323lq7)). Daniel Gonçalves e Manoel Jose De Freitas Neto esclarecem que a aprovação humana para o merge continua sendo obrigatória, mas que o botão de automação pode ser habilitado para o Chi, tarefa que Manoel Jose De Freitas Neto se compromete a verificar ([00:09:14](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.g8g3ojjgsbl3)).

-----

**Métricas de Desempenho do Chi e Produtividade**: Daniel Gonçalves apresenta métricas analisadas na semana anterior mostrando que, mesmo sem ser o aprovador único, o uso do Chi reduz o lead time e melhora a qualidade da pipeline, aumentando o throughput e reduzindo pela metade a taxa de falha de alteração (change failure rate) e a taxa de retrabalho (rework rate). Manoel Jose De Freitas Neto valida que usou esses dados em reunião com a liderança de LAAS para afirmar que o Chi aumenta a produtividade ([00:10:55](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.ct0v6a5alhi6)).

-----

**Refinamento e Filtragem de Métricas de Repositórios**: Manoel Jose De Freitas Neto sugere remover o repositório Creditas Plugins oficial das métricas para evitar distorções por ser um outlier com muitos commits, mas Daniel Gonçalves argumenta que faz parte do trabalho da factory ([00:17:19](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.bf397vdfcf2c)). Após debate, Manoel Jose De Freitas Neto propõe focar em repositórios Kotlin padrão para obter métricas mais fidedignas do uso pelos desenvolvedores. Daniel Gonçalves concorda e sugere quebrar as métricas por tipo de repositório (Kotlin, TypeScript, monorepos) ([00:18:49](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.qrx9azcyndko)). Aleff Alves Porto aponta que o backoffice em TypeScript está com uso dobrado pela equipe ([00:20:16](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.ok9om2ojrip3)).

-----

**Definição de Gargalos e Foco para a Evolução do Chi**: Daniel Gonçalves questiona onde estão os gargalos atuais do Chi que devem ser o foco da equipe ([00:22:24](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.oh4xlry7x7yi)). Aleff Alves Porto avalia que o Chi está menos verboso graças aos aprendizados e à funcionalidade incremental focada apenas no push, indicando que seu foco será estabilizar as métricas, criar um painel separado e atualizar o Chi com o upstream do Alibaba ([00:23:58](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.lbxlflcezfa8)). Manoel Jose De Freitas Neto aponta a necessidade de conectar o AI memory ao MCP Gate e melhorar a orquestração do Chi com subagentes especializados sem vieses (focados em padrões de código, especificações e ADRs) ([00:25:13](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.i74d3q2h24hw)) ([00:29:57](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.reryoh5q2su7)).

-----

**Discussão sobre Subagentes e Arquitetura de Memória**: Manoel Jose De Freitas Neto propõe que o Chi atue como condutor disparando subagentes paralelos e limpos de contexto para code review especializado ([00:25:13](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.i74d3q2h24hw)) ([00:27:42](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.30u4ad8dvla8)). Mateus Teixeira Castro questiona se seria necessária uma memória por repositório para cada subagente, ao que Manoel Jose De Freitas Neto responde que a memória é um bônus útil, mas o principal é a independência de contexto em relação ao Chi para evitar vieses ([00:28:57](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.73q1ad10l5sr)). Aleff Alves Porto pondera que o aumento de análises paralelas pode tornar o processo mais moroso, exigindo cautela semelhante à evolução do Harness ([00:31:02](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.wdj47p7z5s29)).

-----

**Planejamento de Tarefas e Limpeza de Aprendizados do Chi**: Aleff Alves Porto relata que criou quatro cards baseados na spike para subir à nova dashboard e menciona um card pendente para ativar a limpeza frequente (job de limpeza) dos aprendizados (learnings) do Chi, que estão acumulando muito volume ([00:42:42](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.d8rz6ti0aanz)).

-----

**Implementação da Telemetria do Harness por Mateus Teixeira Castro**: Mateus Teixeira Castro compartilha sua tela para demonstrar a configuração de telemetria do Harness utilizando o AI Observability do Datadog em ambiente de staging ([00:45:12](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.vqz7hotmg6rh)) ([00:49:30](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.ua5v0abfni83)). Ele demonstra que é possível rastrear traces, agentes executados, quantidade de tokens de input/output, custos estimados, taxa de cache e latências sem expor caminhos locais de pastas dos usuários ([00:46:29](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.4k42883ip7jt)) ([00:48:29](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.ozksj65wfdjv)). Mateus Teixeira Castro explica que para implantar para toda a empresa, a equipe de segurança da informação (Infosc) precisará apenas inserir o token no Kendin dos usuários e habilitar a coleta de telemetria no arquivo de configuração global do Cloud JSON. Manoel Jose De Freitas Neto sugere embutir essa atualização diretamente no atualizador do Harness ([00:51:32](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.nl1jpvfcfgh6)).

-----

**Criação de Versão Beta/Alfa do Harness para Testes**: Manoel Jose De Freitas Neto relata que concluiu o estudo de planejamento e remoção do plan no Harness, resultando em grandes mudanças que equivalem a um Harness 2.0 onde a execução de atividades será concentrada no comando barra tesc ([00:54:26](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.3f1ifj5jawlh)). Temeroso de que subir essa versão diretamente quebre o ambiente de toda a Creditas, Manoel Jose De Freitas Neto propõe criar uma versão beta ou alfa exclusiva da equipe para testes internos durante uma semana, proposta apoiada por Daniel Gonçalves ([00:53:28](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.oxxt7n6gfysz)).

-----

**Alinhamento de Reuniões e Validação de Requisitos**: Daniel Gonçalves e Manoel Jose De Freitas Neto combinam de utilizar o horário da reunião de arquitetura (que não possui pauta e poderá ser cancelada) às 15 horas para realizar os refines necessários, configurar a telemetria nas máquinas do time e estruturar a versão de testes do Harness. Por fim, Manoel Jose De Freitas Neto confirma que Joseph e Woodson responderam positivamente ao design document para o Hyper Care, solicitando apenas a adequação a algumas ADRs da Creditas, ajustes que Manoel Jose De Freitas Neto já realizou e aguarda retorno final ([00:56:57](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.ljg6jvk6kxsr)).

-----

**Manutenção de Produtos e Atividades do Harness**: Daniel Gonçalves apontou a necessidade de evitar a manutenção simultânea de dois produtos para viabilizar o fluxo de trabalho. Como resultado dessa discussão, Daniel Gonçalves sugeriu colocar as atividades relacionadas ao Harness em estado de espera (\*hold\*), com o que Manoel Jose De Freitas Neto concordou temporariamente. Em relação à telemetria de Mateus Teixeira Castro, Manoel Jose De Freitas Neto avaliou que o desenvolvimento pode prosseguir, mas determinou a interrupção das melhorias gerais para a realização de testes ([00:59:26](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.uoby8csy7374)).

-----

**Funcionalidade de Autoaprendizado no Harness**: Manoel Jose De Freitas Neto informou que enviou uma funcionalidade (\*feature\*) de autoaprendizado para o Harness na versão atual, orientando o grupo a testá-la mediante a ativação de um parâmetro de \*opt-in\* via variável de ambiente ([00:59:26](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.uoby8csy7374)). Aleff Alves Porto sugeriu que a atualização automática ocorresse inicialmente apenas para quem possuísse a variável configurada, permitindo a liberação generalizada e a remoção da verificação em um momento posterior. Manoel Jose De Freitas Neto concordou com a proposta apresentada por Aleff Alves Porto e registrou a diretriz ([01:00:35](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.hefkt4i94kq8)).

-----

**Interação com a Ferramenta Claude e Funcionalidade de Resumos**: Mateus Teixeira Castro, Aleff Alves Porto e Manoel Jose De Freitas Neto realizaram um teste de chamada com a ferramenta Claude, verificando o retorno automatizado da inteligência artificial ([01:00:35](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.hefkt4i94kq8)). Adicionalmente, Mateus Teixeira Castro compartilhou que uma ferramenta de planejamento e resumos em tempo real passou a ser exibida na aba de reuniões, funcionando de forma similar ao Granola. Manoel Jose De Freitas Neto demonstrou interesse pelo recurso e indicou o uso da função de entrada automática (\*auto join\*) ([01:01:32](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.ryslqsxk7bf4)).

-----

**Alteração de Organização de Acesso**: Aleff Alves Porto relatou a necessidade de contatar Evandro para solicitar a alteração de sua organização e recuperar a visualização dos itens. Daniel Gonçalves sinalizou que Leandro poderia realizar essa alteração caso Evandro estivesse ausente por férias, levando Aleff Alves Porto a decidir por chamar Leandro para resolver o problema de acesso ([01:01:32](https://docs.google.com/document/d/1W0Mnr82FhP7XQ310jJAj_SxhBVu7MOvXxVHBy6Y0-WQ/edit?ouid=108913238464406425154#heading=h.ryslqsxk7bf4)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=zL28jhTn6gGatBbG6JqmDxIPOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 16, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:16**

  

**Aleff Alves Porto:** Opa, bom dia.

**Daniel Gonçalves:** Bom dia. Passou bem aí fim de semana.

**Aleff Alves Porto:** Passei, graças a Deus. E por aí,

**Daniel Gonçalves:** suave também.

**Aleff Alves Porto:** fala, Mateus.

**Mateus Teixeira Castro:** Opa,

**Daniel Gonçalves:** E aí, Mateus?

**Mateus Teixeira Castro:** pessoal,

**Daniel Gonçalves:** Voltou bem aí?

**Mateus Teixeira Castro:** voltei. Cheguei e voltei ontem na real acabou que eu ia voltar sábado, aí acabou esticando lá. Aí eu voltei ontem, eu peguei um trânsito, cara. Era para chegar, tipo, a previsão era para chegar em casa às 3 horas, chegar quase 6 hor da tarde.

**Aleff Alves Porto:** Qu na chuva, muito acidente.

**Mateus Teixeira Castro:** Não, então até que não. A gente acidente, a gente pegou acho que um só na BR que a gente viu, mas tava eles estão mexendo na estrada e aí tem muito trecho que, tipo assim, deixa porque a Fernão Dias tem muita parte que são três pistas. Tem muito treo, tem muito trecho que deixa de ser três pistas e eles se duas porque estão mexendo, aí fica uma pista só.

  
  

### **00:01:34**

  

**Mateus Teixeira Castro:** Então fica aquele congestionamento quilométrico ali, porque é muito caminhão, né? Muito carro que passa. E olha que a gente voltou domingo, tivesse voltado o dia de semana ou na ou no sábado que pegava mais trânsito grande de caminhão, ia tá impraticável.

**Aleff Alves Porto:** Nossa\!

**Daniel Gonçalves:** É,

**Mateus Teixeira Castro:** Eh,

**Daniel Gonçalves:** eu fui voltado em person que eu tava em BH. Aí ontem que eu vim para minha cidade

**Aleff Alves Porto:** E é quanto tempo, ô Dani, até a sua cidade mesmo? Você deve ter comentado.

**Daniel Gonçalves:** umas 3 horas por aí.

**Aleff Alves Porto:** Ah, não é tão próximo não, né?

**Daniel Gonçalves:** Não, é só uma parte dela que é duplicada. Depois ela fica simples também.

**Aleff Alves Porto:** Entendi. aqui na manto.

**Mateus Teixeira Castro:** Para qual lado que é que você falou, Dan? até falou, mas esqueci para que lado que era.

**Daniel Gonçalves:** É para é indo pro triângulo mineiro.

**Mateus Teixeira Castro:** Ah,

**Daniel Gonçalves:** Você sai de BH,

**Mateus Teixeira Castro:** é verdade.

**Daniel Gonçalves:** você 262.

  
  

### **00:02:38**

  

**Manoel Jose De Freitas Neto:** Opa, gente, desculpa demora.

**Aleff Alves Porto:** Fala, Manu.

**Mateus Teixeira Castro:** Mano,

**Daniel Gonçalves:** tava surfando. M.

**Manoel Jose De Freitas Neto:** Não, pô, eu tava tendo uma uma consulta, velho. Eu tô com uma p\*\*\* infecção urinária, bicho.

**Daniel Gonçalves:** Czem

**Mateus Teixeira Castro:** Que isso, mano?

**Manoel Jose De Freitas Neto:** Ah, mano, que m\*\*\*\*, velho. É São Paulo, cara. São Paulo,

**Aleff Alves Porto:** Já ia falar isso.

**Mateus Teixeira Castro:** Eu ia falar isso agora, velho. Também.

**Aleff Alves Porto:** BB

**Manoel Jose De Freitas Neto:** sei lá, velho. Aí eu, pra bicho, eu tava tendo ali, aí, pô, vou tomar, vou tomar bactrinhas, caramba.

**Mateus Teixeira Castro:** Nossa, aí é rolê, hein, velho.

**Manoel Jose De Freitas Neto:** Não, tomando água, chá para c\*\*\*\*\*\*.

**Mateus Teixeira Castro:** Nossa, eu já tive, já tive infecção urinária assim, né? Não é muito agradável sensação não, viu?

**Manoel Jose De Freitas Neto:** p\*\*\* m\*\*\*\*, velho.

**Aleff Alves Porto:** spoiler já.

**Manoel Jose De Freitas Neto:** Ô, já, cara.

  
  

### **00:03:39**

  

**Mateus Teixeira Castro:** Eu vi, eu vi no Linquedinho,

**Manoel Jose De Freitas Neto:** É boa essa garrafa.

**Mateus Teixeira Castro:** galera.

**Aleff Alves Porto:** Boa. Gostei, velho. Mochila tá aqui também.

**Mateus Teixeira Castro:** É térmica a garrafa ou é só aquela de alumínio?

**Aleff Alves Porto:** Só de alumínio, mas já segura um pouquinho,

**Mateus Teixeira Castro:** Ou seja, o canal se fosse térmica zona,

**Aleff Alves Porto:** né?

**Mateus Teixeira Castro:** né, velho? Tipo camada dupla zona assim assim escrom

**Daniel Gonçalves:** Quando Eu

**Manoel Jose De Freitas Neto:** É aí que foi,

**Mateus Teixeira Castro:** acho que o Dani acho que o Dani tava falando aí Yes.

**Manoel Jose De Freitas Neto:** Travou.

**Daniel Gonçalves:** acho que eu vou ter que reiniciar meu PC que ele ele funciona em alguns momentos e aí depois do nada ele trava e volta. É aquele negócio de colocar para ibernar por mais de um mês seguido, nunca reiniciar. Aí acho que

**Aleff Alves Porto:** Pode ter uns, não, é, não sei aí, mas de vez em quando fica uns dockers aqui rodando, eu vou ver. p\*\*\* que pariu, sumindo na memória da p\*\*\*\*.

  
  

### **00:04:46**

  

**Aleff Alves Porto:** Tá mutado o

**Manoel Jose De Freitas Neto:** Então vai ter o mesmo de ter 400 meg só liberado.

**Mateus Teixeira Castro:** O cara também rodando lá, tinha 30 dockers na máquina do carro. O cara tava achando que ele tava com servidor, ui dava para fazer um

**Aleff Alves Porto:** notebook pelando.

**Mateus Teixeira Castro:** pão na chapa lá. Era só fechar assim, ó. Па.

**Daniel Gonçalves:** Eh, a Carol ela não deu aceite, né? Eu não sei se ela vai chegar. O Aurélio tirou férias. Eh, sabia que pegava fé, não achava que sem parar.

**Manoel Jose De Freitas Neto:** Ja.

**Aleff Alves Porto:** Então, velho, eu acho que ele deixou o bote dele aí para tirar a feira velador.

**Daniel Gonçalves:** É,

**Mateus Teixeira Castro:** Ô mano, você mandar mensagem para ele é perigoso o bote dele responder, viu?

**Aleff Alves Porto:** Pois é.

**Daniel Gonçalves:** com certeza eu ten uns botes dele rodando aí mesmo.

**Mateus Teixeira Castro:** А сего

**Daniel Gonçalves:** Eh, eu tava olhando o nosso board e a gente tem bastante coisa em to aqui.

  
  

### **00:05:57**

  

**Daniel Gonçalves:** Eh, aí eu vi que tem muita coisa do Shi, do projeto do Shi. Tem coisas do Harness, eh, melhorias e tem coisas do EI memory aqui, né? Eh, e essa semana ela é uma semana mais curta. Eu tinha esquecido que a gente tem um feriado sexta-feira, porque para mim esse feriado é novo, né? Tipo, acho que é relativamente novo que antes era só em São Paulo, aí ficou

**Manoel Jose De Freitas Neto:** Ele era, ele ele começou ano passado mesmo. M.

**Daniel Gonçalves:** é só no passado que federalizou, né? Aí que eu queria ver com vocês sobre a planning, esse gol aqui, né, tipo da do fluxo pra gente. Aí, tipo, a gente tem uma dependência do que o Aleff tava fazendo para aquela questão de categorizar os PRs, né? Tipo, se a gente quiser eventualmente expandir pro X ser um aprovador válido para PRS, para repositórios tier 2, por exemplo, eh, tipo, ele tava colocando uma categorização de PRs lá no request analyzer para ver se era o PR crítico ou não crítico, se era que ia depender do PR, eh, não precisaria de aprovação de coder e a gente não ficaria tão refém somente do tier eh, pro X ser um aprovador, essas coisas.

  
  

### **00:07:44**

  

**Daniel Gonçalves:** Mas eu confesso que antes dele sair de férias, eu não eh eu não peguei um update se ele já tinha feito isso, que você lembra disso, mano, que é ele tinha rodado uns back test com pers ali, acho que desde o início do ano para ter um baseline e tal, mas eu acho que isso aqui ainda não tá no ar, né? Tipo, ele

**Manoel Jose De Freitas Neto:** Pô, tá no ar, mas já já tá até meio que funcionando ali em alguns casos. A a classificação ela já bloqueia eh PRs e já

**Aleff Alves Porto:** Что?

**Manoel Jose De Freitas Neto:** libera PRS também, mas eu confesso que eu ainda não faço ideia como é que funciona, porque eu tive ali umas um uns problemas para no próprio AI memory, né, no rapple memory ali. Eu, o PR, o PRA ele classificou como classificou o risco como precisa de um cod, né? Eu mandei pro Alex abrir aprovar um PR ali e aí ele ele não deixou não deixou não deixou mergiar, mesmo que o K possa mergiar e tudo mais, ele não deixou.

  
  

### **00:09:14**

  

**Manoel Jose De Freitas Neto:** Aí como é que é o restante disso daí, velho? Eu confesso que eu ainda não fui atrás.

**Daniel Gonçalves:** Uhum. Mas aí chegaria até o merge? Eu achava que o merge continuava eh sendo obrigatório um humano.

**Manoel Jose De Freitas Neto:** Não, não.

**Daniel Gonçalves:** Угу.

**Manoel Jose De Freitas Neto:** E o o M o M continua sendo obrigatório humano, sabe? Mas aí seria caso de habilitar o botão lá do autom, sabe? E tipo, só o que ia provar ou ou ou coisa parecida.

**Daniel Gonçalves:** Угу.

**Manoel Jose De Freitas Neto:** Eu posso dar uma olhada nisso essa semana, cara. Eu já tô

**Daniel Gonçalves:** Não, beleza. Era mais para entender. Mas assim, eh, eu peguei algumas métricas do X semana passada, eh, em questão de lead time, de outros pontos. mesmo o X não sendo o aprovador eh válido, né? Tipo o único aprovador necessário para um PR, tipo tier 2, tier 1, os PRs que passam pelo XI como aprovador, eles reduzem o lead time e também tem qualidade ali na na pipeline, né, tipo real rate e outros pontos.

  
  

### **00:10:55**

  

**Daniel Gonçalves:** Então, eh, eu sei que quando a gente destrava o X como aprovador, principalmente a velocidade do de entrega dos PRs ali, ela reduz bastante, eh, aumenta, na verdade, né? Mas o X já gera valor mesmo se ele não se não sendo o aprovador válido ali. Eh, aí se a gente olha pro só fazer uma coisa. Pera aí.

**Manoel Jose De Freitas Neto:** Só tirar uma dúvida aí. Não, eu não sei se eu falei m\*\*\*\*, mas é baseado nisso que você falou. Eu tava numa reunião ali com o Rodrigo e o time de las a liderança de Laz, e eu falei que o que eu afirmei categoricamente que o que aumenta a produtividade do pessoal. que os justamente por isso que você falou, tá certo eu afirmar isso? A gente tem essas métricas aí.

**Daniel Gonçalves:** Tá certo. Eh, eu só mudar a conexão aqui que eu acho que talvez eu Wi-Fi que tá com pau.

**Manoel Jose De Freitas Neto:** É, aí quando é quando é Wi-Fi, mano, aí é f\*\*\*, pô.

  
  

### **00:12:16**

  

**Manoel Jose De Freitas Neto:** E ainda você tá no Ah, não, mano. Manda no R$ 2 a hora aí, ó.

**Daniel Gonçalves:** É o

**Manoel Jose De Freitas Neto:** Criativo. Criativo.

**Daniel Gonçalves:** da galera que conectar. Eu passei pro pro mob e vamos ver se vai mudar, porque isso sim tem um tempo passo que eu não reseto, que é o modem aqui de casa. Talvez é então eu não tenho um dash do X, mas eu gerei algumas métricas semana passada. Deixa eu ver se eu resgato aqui. É, tipo, depois eu posso gerar isso em um def, mas eh se a gente olha o truput aí, tipo, tem um viés também, né? Tipo, a galera que tá usando o Shi e o Harness, por exemplo, são devs normalmente de vanguarda que já tem uma produtividade melhor também do que pessoas que são mais eh exploram menos, né? Tipo, tão mais no dia a dia ali. Mas se a gente olha o truput, que é volume de trabalho eh de PRs, isso aqui eu tava olhando é outubro e novembro, né?

  
  

### **00:14:29**

  

**Daniel Gonçalves:** Tipo, os meses completos ali. Ah, na verdade é desde agosto ali, né? Aí o truput é maior quando é o volume de trabalho que passa pelo X versus os que não passam, os PRs por dia útil também. Eh, change failure rate, né, que é a quantidade de reverts de problemas ali que dá na hora que sobe um PR. Yeah. Ele também é mais baixo, eh, quase metade do do volume que não passa. E o rework rate, né, com a aquele percentual do PR que precisa ser reescrito depois de 15 dias, ele também é mais baixo eh com o X versus sem o X, sabe? Então, eh, se a gente olha o lead time também, eh, de todos os PS, com o XI, ele é de 1,65, sem o XI é de 3, quase 4 horas. Eh, esse aqui é uma métrica legal, porque que que é o histórico íntegro aqui, né? É porque eu não acho que é só por conta do Harness, mas eh tem muito PRS, muitos PRs passam por rebase, aí tipo eles meio que resetam o tempo de vida do PR ali.

  
  

### **00:15:54**

  

**Daniel Gonçalves:** Eh aí esse aqui é o histórico de o L time sem os rebases e esse aqui é considerando os rebases. eh por conta do rebase, tipo, alguns eh principalmente os pers do Harl, tipo alguns perrs eles têm o primeiro commit eh com tempo zerado, só que aí, tipo, às vezes eh distorce um pouco a métrica do lif time aqui, sabe? Mas de toda forma, mesmo se os que não tem rebase, né, pegando o dado real aqui, ele o tempo de vida do PR também é bem mais baixo do que o X. Então, basicamente todas as métricas de velocidade e e qualidade, né, se a gente olha o pipeline de engenharia, eh, com o X melhora. Então, o que você afirmou para LAAS ali, Manu, é verdade, sabe?

**Manoel Jose De Freitas Neto:** Ô, mas aí eu fiquei na dúvida, cara, porque nessas métricas a gente vai ter que tirar o o Creditas Plugins oficial, velho. Porque uma vez eu tava vendo com o Aleff lá o as métricas do TI e mano, tinha plugins oficial, parece que tinha uns 1000 comits velho.

  
  

### **00:17:19**

  

**Manoel Jose De Freitas Neto:** era comit era PR lá revisão aberta tenta depois tirar pegar essas mesmas métricas ignorando o Creditas Plugins oficial porque às vezes eu penso que a gente tá trabalhando muito nele e a gente vira um outlier desgraçado, sabe?

**Daniel Gonçalves:** É, tipo, pode ser, mas querendo ou não,

**Aleff Alves Porto:** Ah.

**Daniel Gonçalves:** tipo, é parte do trabalho também, né? Tipo, evolui oitas plugin official. Então, se a gente remove ele, tipo, eh, só se a gente fosse trabalhar com uma pipeline muito diferente para remover, sabe? Igual, por exemplo, Creditas e a Agent, eh, ali é full bot, né? Tipo, aí é difícil comparar o humano com robô. Aí, aí não faz tanto sentido de colocar ele na na métrica, mas o Creditos Plugin ele é trabalho aqui da factory, né? Então, se a gente remove eh completamente assim, eu não sei se seria uma boa, sabe? para

**Manoel Jose De Freitas Neto:** Mas não, mas ó, pensa o seguinte, do se a gente tem, se a gente o lead time, o o a pipeline, tudo bem que a gente tem uma pipeline até é bem complexa ali do Harnas, mas a gente tá meio que comparando mexer em Mark, que é o Harnus.

  
  

### **00:18:49**

  

**Manoel Jose De Freitas Neto:** Harnas é um repositório de MarkD com repositório cottono.

**Aleff Alves Porto:** Ч.

**Manoel Jose De Freitas Neto:** Vai ter uma pipe, já vai ter uma pipeline mais demorada, já vai ter algumas coisas assim. Eu entendo o que você tá falando, concordo contigo, mas a gente, nós mesmos aqui, já temos uma velocidade muito diferente do pessoal. Então eu acho que uma coisa seria uma para aprimorar as métricas seria a gente verificar tipo repus cotlin, por exemplo, pra gente entender que baseado no num repositório padrão, né, de código aqui da gente da Creditas, um repositório normal de produto, por exemplo, como seria esse lead time?

**Daniel Gonçalves:** M.

**Manoel Jose De Freitas Neto:** Porque aí seria, eu entendo que seria uma métrica, verdade, não, não, não que seja verdadeira, seria uma métrica mais voltada pro que o pro que os dev estão usando, sabe isso?

**Daniel Gonçalves:** uma métrica mais fidedigna.

**Manoel Jose De Freitas Neto:** Exato.

**Daniel Gonçalves:** É, tipo, dá para fazer um eh uma quebra da métrica, né, tipo do por tipo do repositório, tipo repositório cotlin, repositório typescript, monorpos, monoritos, eh, tal, que aí dá para ver até onde que o Xi tá sendo mais efetivo, né?

  
  

### **00:20:16**

  

**Daniel Gonçalves:** Tipo, às vezes, dependendo do da stack ali, ele eh faz mais comentários, menos comentários, tipo, deve presta mais atenção, menos atenção. são métricos que a gente pode acompanhar, né?

**Aleff Alves Porto:** Boa. Eh, tem um ponto aí do do rap, mano. Eh, a gente até tem muito commit no Creditas Plugin mesmo, mas comit eu falo PR no geral, né, revisado. Mas olhando aqui a dash, é o que mais tá com atuação atualmente é o backoffice. E aí o backoffice, eu acredito que seja cot, né?

**Daniel Gonçalves:** El beко.

**Manoel Jose De Freitas Neto:** Não, scpt. M.

**Aleff Alves Porto:** Typecript. Isso. E ele tá tipo o dobro, viu? Então, a galera lá tá usando muito bem.

**Manoel Jose De Freitas Neto:** Pô, isso daí é um negócio, isso aí é exatamente o que eu tô querendo falar. Sabe que se você parar para pensar que a gente aqui como como factory compara o c\*\*\*\*\*\* no dobro mesmo, velho. Olha só que massa.

  
  

### **00:21:22**

  

**Manoel Jose De Freitas Neto:** Porque assim, pensa o seguinte, a gente, beleza, a gente, é isso que eu tô falando, sabe? A gente tem uma uma pipeline de deploy bem complexa. A gente faz vários testes, esval e assim. Se a gente pega para fazer ó o Cláudio entrando. Alguém colocou.

**Mateus Teixeira Castro:** Eu eu foi mal, galera. Tava testando aqui, apareceu aqui para adicionar o Cláudio.

**Manoel Jose De Freitas Neto:** Tá tudo bem.

**Daniel Gonçalves:** Vamos experimentando aí.

**Manoel Jose De Freitas Neto:** É, pô, porque é isso que eu tô falando, sabe? Se a gente pega, a gente vai eh eh as métricas em si é muito boa, mas a gente vai a gente tem que comparar maçã com maçã. Então não dá para comparar um projeto, o nosso repositório, que é um repositório de MarkD, basicamente com cota. E eu acho que essa e eu acho que a gente vai conseguir fazer com que o pessoal não é que tenha mais, não é que acredite, mas tenha mais fé, sabe?

  
  

### **00:22:24**

  

**Daniel Gonçalves:** Sim. Não, tipo, eu acho que tem as métricas gerais, que aí é para ver a qualidade da pipeline como um todo e dá para fazer as quebras, né? Tipo, em eh nesses categorias, tipos de de repositório, tipo de trabalho, né? Que dá pra gente olhar. Aí vem uma pergunta, né? Tipo, a gente tem alguns cards do XI aqui em to. Eh, e assim, igual é com Harness, que é é um produto que vai ter desenvolvimento contínuo enquanto ele existir, o Shi também, o zelador também, eh, tipo ambiente de stage eventualmente também, que Mateus escolhou. Ah, tipo, onde que vocês entendem que o Xi tá gargalando no momento, que deveria ser o foco nosso para resolver problemas, né? Tipo, eu lembro que a gente já tinha olhado que dependendo dos apontamentos, eh, tipo, ele era muito verboso, tipo, a gente até pensou em algumas coisas ali para reduzir e os findings e tal. Eh, que que vocês acham que deveria ser o foco da nossa semana aqui olhando pro X, eh, para evoluir ele, né, O

  
  

### **00:23:58**

  

**Aleff Alves Porto:** Então, é, É assim, senso próprio. Eu acredito que o X já tá bem menos verboso. Eu acho que os learnings funcionando agora tão tão melhorando ele e também a funcionalidade de incremental. Então ele tá olhando somente o push ali. E isso tá, eu acho que tá fazendo diferença. Agora a minha ideia é tipo, como a gente discutiu semana passada em estabilizar as métricas, é criar isso, deixar esse painel separado e a gente acompanhar. E também ainda tô tô criando os PRs aqui para atualizar o X. Então eu entendo que é mais uma coisa mais voltada pra gente mesmo. Talvez não vai ter um um ganho nessa semana assim pros usuários.

**Daniel Gonçalves:** Atrolizar o X é para lá do upstream,

**Manoel Jose De Freitas Neto:** Mas

**Daniel Gonçalves:** né? né? Tipo do Alibabá.

**Aleff Alves Porto:** Isso.

**Manoel Jose De Freitas Neto:** eu vejo outras coisas também, tá? Ali velho, por exemplo, eu vejo que o o ITI ele é tem, eu acho que tem a questão do do EI memory lá.

  
  

### **00:25:13**

  

**Aleff Alves Porto:** Mhm.

**Manoel Jose De Freitas Neto:** Eu vou ter uma reunião hoje para entender como é que a gente vai conseguir conectar o o subir o AI memory no MCP Gate aí, fazer o conectar com o zelador lá dentro. Porque eu entendo que eu entendo o seguinte, que o chi ele tá bom, ele tá muito bom, ele é excelente, mas a gente consegue ainda fazer algumas melhorias nele naquele sentidos que eu tava falando dele ter uma orquestração melhor, dele ter subagente, dele coordenar suagentes para ele subagentes fora do contexto, né? limpo do limpo limpo de contexto, a gente vai a gente começar a eleger alguma algumas métricas para ele. Métricas no sentido de como deve ser um feito um code review. E aí eu vou bater na tecla de novo. Tô sendo até coisado com tô sendo até repetitivo aqui, porque eu acho que isso é muito importante pra gente, pra gente ter alguma alguns algumas alguns eixos de code review, sabe? Então aquele negócio lá dos padrões de código do projeto, dos padrões da empresa, da speec e assim por diante.

  
  

### **00:26:25**

  

**Manoel Jose De Freitas Neto:** E aí eu tem isso, tem a questão do do chi ele não pegar o a memória do repositório, que é que é o é o memory que eu tô fazendo ali e vida que segue. Ne.

**Aleff Alves Porto:** Sim, eu entendo assim, acho que a gente tem pode ir melhorando nele. arquitetura, eh, fluxos, mas eu penso também, tipo, tangibilizar ele primeiro, sabe? Tipo, gente, ter, pô, a gente vai atacar taloura agora. Eh, velocidade, eu acho que a velocidade a gente voltou pro pro GLM5, assim, de métrica, melhorou muito. Eh, aí entender a qualidade agora, né, pegar os liers, porque eu vejo que dá para fazer isso pelos pelos pelo custo. Os perros que t mais custo são os que geram mais gargalo, né? E aí talvez esses PRs a gente vai entrar nessa fase aí de pô memória, estruturar o que que o que que aconteceu de errado ali no fluxo para esses casos eles terem melhoras, né? Mas eu concordo,

**Manoel Jose De Freitas Neto:** Sim, Так.

  
  

### **00:27:42**

  

**Aleff Alves Porto:** mano. Concordo. A questão, essa questão lá que você falou de da gente ter fases de de por requests, eh, faz sentido eh ele aprovar em camadas, né? X camadas foram aprovadas.

**Manoel Jose De Freitas Neto:** É porque é assim, ó. Pensa, pensa no seguinte. Quando você tem um, o que é que o que é que eu que eu tenho visto assim na comunidade algumas coisas assim? Se eu se antigamente eu se a gente sou um PR, eu ia ver uma coisa no PR. Se vê outro, Daniel V outro, Mateus ia ver outro, o Cláudio ia ver outro. Agora a gente sobe o PR, o TI, ele tem as diretrizes dele, mas ele vê tudo de uma vez. a gente seria interessante a gente fazer com que o TI disparasse subagentes especializados em cada coisa que a gente tá pensando. E aí o Ti não e o Ti fizer isso, beleza?

  
  

### **00:28:57**

  

**Manoel Jose De Freitas Neto:** O Aleff disse que precisa disso daqui, Daniel disse que precisa disso aqui, o Mateus falou que tá com que o problema é esse e assim por diante, sabe? E aí a gente faz ele como um condutor ali do do que tá acontecendo.

**Mateus Teixeira Castro:** Para isso, mano, vai ter que ter aquela memória lá, né, de cada repositório, né, para criar esse suba agente.

**Manoel Jose De Freitas Neto:** Não, não,

**Mateus Teixeira Castro:** Não vai cer não porque eu penso assim,

**Manoel Jose De Freitas Neto:** não. О.

**Mateus Teixeira Castro:** teria que ter eh quando se propôs doagente, pensei, tipo, teria cada subagente especialista especializado naquele repositório, por exemplo, lá pegar um repositório X, tem um agente especializado em código e outro em regra de negócio. Não vai precisar disso não.

**Manoel Jose De Freitas Neto:** precisa não, não. A memória é um plus, a gente precisa. Vai ser legal. A a o a questão mais é esse é você ter uma é você disparar subagentes sem o contexto do

  
  

### **00:29:57**

  

**Daniel Gonçalves:** M.

**Mateus Teixeira Castro:** Угуm.

**Manoel Jose De Freitas Neto:** Ti, sem eles poderem falar com ti, porque pensa que o ti ele vai, ele já tem um viés e aí esses suagentes não podem ter o mesmo viés do TI. Então, pô, um vai olhar, e aí eu vou voltar aqui no que eu tô pensando, um vai olhar todos os padrões de código do projeto. E aí a gente pode tem achar uma forma e aí é claro que o EA e memoria ia ajudar para caramba nisso, saber os padrões de os code standards, né, do projeto, do repositório. Aí o outro vai olhar o a spec, pô, a spec aqui é o gira tal, pá, a gente dá um jeito. Aí o outro vai olhar as adrs, o API style e assim por diante, sabe?

**Aleff Alves Porto:** Não concordo.

**Mateus Teixeira Castro:** Não, perfeito.

**Aleff Alves Porto:** Mas assim, eu ainda acho que assim a gente tem que ter uma um ponto ali do que é bom e do que o não é bom, né?

  
  

### **00:31:02**

  

**Aleff Alves Porto:** Porque,

**Manoel Jose De Freitas Neto:** Não. Sim.

**Aleff Alves Porto:** por exemplo,

**Manoel Jose De Freitas Neto:** A gente precisa de uma baseline. Esse negócio que você tá fazendo das métricas é é fundamental, bicho.

**Aleff Alves Porto:** e tipo, provavelmente vai aumentar o tempo, mesmo que rode em paralelo, né? vai ter mais finds. A gente pode querer isso. Então eu entendo que eu entendo, tipo assim, a gente é que nem o Harners, né? O Harnes ataca, ele começou bom para tarefas grandes, mas ficava moroso para tarefas pequenas. E a gente tem que ir pensando nisso também, né?

**Manoel Jose De Freitas Neto:** Sim, sim, eu concordo. Eu concordo. Eu acho que que são pontos que a gente vai ter que pensar, que melhorar. E eu acho que talvez seria bom a gente até fazer uns refines essa semana, tá? De da gente tentar entender isso daí e trazer mesmo, fazer uns desenhos mesmo, sabe?

  
  

### **00:32:04**

  

**Aleff Alves Porto:** Eu concordo.

**Daniel Gonçalves:** É tipo os refines dedicados ali, né, para pra frente. você já tinha comentado, mano, de da AI memory aí acho que é mais a gente conseguir encaixar, tipo, essa semana

**Manoel Jose De Freitas Neto:** E ele morreu.

**Aleff Alves Porto:** Travou.

**Manoel Jose De Freitas Neto:** Wi-Fi dele, esses R$ 2 aí não tá dando conta, velho.

**Aleff Alves Porto:** Tira print aí. Ele ficou numa posição legal.

**Manoel Jose De Freitas Neto:** Pô, vou aproveitar que a gente tá que o Dan não voltou. M. Mas eu fiz um ajuste ali no reviewer do do Harn. Vai Dan voltou, depois eu falo. Continua aí, Dan que você tá falando que a gente talvez pegar o

**Daniel Gonçalves:** Até que horas vocês pegaram aí?

**Manoel Jose De Freitas Neto:** E memoria e alguma coisa e aí é isso.

**Daniel Gonçalves:** É, é porque enquanto você tava falando do Chi aí com Alif, você tinha mencionado de alguns avanços que você quer fazer com AI memory. É mais entender o o que que você acha que cabe essa semana em relação a esse contexto do EIM?

  
  

### **00:33:31**

  

**Manoel Jose De Freitas Neto:** Cara, eh, eu acho que eu, eu focando no EI memory aí, eu acho que eu consigo entregar uma primeira versão dele, tá? Ele ainda tá muito embrionário porque então a gente vai ter que fazer umas modificações ali no no Claude para ele funcionar junto com Creditas e tals. E eu vou ter que entender como com o time de segurança como é que eu vou conectar ele no MCP Gate. E aí pro pro K, o harness e o zelador escutarem ele, o Key e o Harness é suave, a conexão com eles é suave. Só precisa entender como é que o zelador via GitHub Actions vai conseguir se conectar nele. Aí eu vou lá entender isso com eles. Já tem uma proposta lá que foi uma coisa que o próprio Evandro fez com outro projeto aí de memória, só que e aí eu acho que vai a gente vai pelo mesmo caminho. E aí nesse sentido, é mais codar mesmo.

  
  

### **00:34:39**

  

**Manoel Jose De Freitas Neto:** As tarefas já estão lá, já tá tudo planejado. É pegar e codar.

**Daniel Gonçalves:** Uhum. Mas se for colocar em um bullet por

**Manoel Jose De Freitas Neto:** 20 segundos. 22 segundos. 17.

**Daniel Gonçalves:** cara, eu nada ti da cabeça que esses todas essas

**Mateus Teixeira Castro:** vai explodir.

**Daniel Gonçalves:** aplicações que a gente usa É, são globais, né? Tipo gira, outras coisas, elas estão tudo deteriorando IA.

**Manoel Jose De Freitas Neto:** Concordo, cara. Concordo. Mas assim, colocar em um bullet, como assim? seria fazer com que o K já começasse a a colocar coisas do Ro lá de repente.

**Daniel Gonçalves:** Tipo, o que começar a alimentar essa memória. É isso.

**Manoel Jose De Freitas Neto:** Isso. Visado que o Ras

**Aleff Alves Porto:** Mas esse I memory seria tipo meio que global para acreditos.

**Manoel Jose De Freitas Neto:** pros agentes, né? Então assim, o ele é aquilo que eu tava falando, o ele tem uma memória ativa, ele tem os learnings ativos lá dos problemas que tiveram naquele R,

  
  

### **00:36:17**

  

**Aleff Alves Porto:** Mhm.

**Manoel Jose De Freitas Neto:** mas o que ele não sabe o que que aconteceu com o PR. Depois que o pé remergeado, ele não consegue saber. Então imagina o que ele vai responder que a gente não vai poder utilizar o, sei lá, um exemplo que eu tava, um exemplo que eu tinha dado para outra pessoa é o o você não você não você não pode o que vai falar, eu aprendi que eu não posso que o esse rap utiliza classe invés de data classe ou record invés de de de classe, sabe? O o AI R Mory vai falar que o a mudança do a mudança do PRX afetou o código de tal forma, entendeu? Porque imagina, imagina isso aí se conecta com Harner da seguinte maneira e com o zelador. Toda vida que a gente abre um PR e esse PR é meiado, quando o existe existe várias escolhas ali, várias decisões e várias comunicações, conversas, né, de trades resolvidas ou não, o que ele sabe dos aprendizados daquele PR, mas depois que aquele PR é mergiado e ele entra em contato com a M, o que ele não sabe, nem o zelador sabe, nem o Rner sabe.

  
  

### **00:37:45**

  

**Manoel Jose De Freitas Neto:** Então, tipo, um trecho de código, uma funcionalidade foi modificada, o Harness não sabe o porquê, não sabe quais foram as não sabe quais foram os motivos. E a ideia é que esse esse AI reple memory ele fale: "Beleza, esta funcionalidade foi modificada por conta de tais PRs e esses tais PRs o ti falou desta forma. Aí a ideia é que tanto o Harnos quanto o Ti, quanto o zelador leiam esta memória também para que eles entendam o seguinte: poxa, beleza, essa feature aqui agora tá sendo retrabalhada ou essa nova feature vai ser vai ser feita em cima do código que já foi que já foi em merergeado. Então eu vou eu vou codá-lo desta forma, eu vou eu vou revisá-lo desta outra forma, entendeu? Esta essa é a visão do IR memory, sabe?

**Aleff Alves Porto:** Entendi. Então vai ser com escopo de repositório, Tipo,

**Manoel Jose De Freitas Neto:** Isso, exatamente. Gente,

**Daniel Gonçalves:** Cara, eu tava lendo um um post lá da galera de engenharia Uber.

  
  

### **00:38:57**

  

**Manoel Jose De Freitas Neto:** Угу.

**Daniel Gonçalves:** E eu acho que esse contexto da memória ele é tipo é uma camada, mas eu vi um tipo, acho que depois é vale compartilhar vocês verem lá também o que que fala do artigo, mas é porque essa memória que você tá comentando, Manu, ela é tipo a memória de implementação. mesmo, né?

**Manoel Jose De Freitas Neto:** Isso.

**Daniel Gonçalves:** Eh, é porque tem uma camada de memória que eu acho que eventualmente vai ser útil pro Hyper Care, pro eh experimentação AB, outros pontos ali, que é uma memória compartilhada em entre serviços internos ali, tipo, igual, por exemplo,

**Manoel Jose De Freitas Neto:** As coisas que aconteceram,

**Daniel Gonçalves:** a gente já tem,

**Manoel Jose De Freitas Neto:** né?

**Daniel Gonçalves:** é, tipo, a gente tem o MCP do Dog, do Gira, eh, do Confluence, que tem dados ali de de business, de negócio, né, e tal.

**Aleff Alves Porto:** Ja.

**Daniel Gonçalves:** Eh, sei lá, quando um incidente acontecer ou um alerta disparar, eh, o que que precisa checar para fazer esse rback automático ou fazer um uma melhoria pequena ali em relação a um teste AB, alguma coisa desse tipo?

  
  

### **00:40:20**

  

**Daniel Gonçalves:** Os caras aqui da Uber, eles criaram um uma estrutura de grafos para eh para esses sistemas internos ficarem mais fáceis de conversar. Tipo, o gráfico ali é mais um um indexador mesmo, né? Tipo, ah, eu preciso buscar uma informação no data Dog. ao invés de pegar o MCP cruzão lá, que ele vai tentar achar a informação, ele vai achar de alguma forma em algum momento, mas vai ser bem mais lento. Eh, tem uma estrutura de eh de grafo ali para facilitar a incontrabilidade de informações entre os serviços, sabe? Eh, aí com isso os caras conseguiram eh automatizar Robec, essas coisas em questões de segundos e antes era minutos ali que a IA ficava tentando achar os problemas e tal. Eu acho que a gente ainda não tá nesse nesse patamar, mas eventualmente e eu não sei se esse AI memory ele seria incrementável para esse para essa camada ou seria uma estrutura diferente que também eh consumiria dessa memória que você tá implementando, sabe? Mas isso aqui eu acho que é um pra gente trocar a ideia depois também.

  
  

### **00:41:36**

  

**Manoel Jose De Freitas Neto:** Pô, me manda depois, cara, que aí eu vou eu vou ler e eu vou entender, porque esse o AI Repu Memory e ele não tem essa essa função. Mas eu achei fenomenal, cara, porque sim, porque são diversas memórias, né, cara? Então assim, se a eh cada uma das e cada camada dessa a gente tem que tomar um cuidado imenso. para não sujar e tudo mais. Então, tem a memória do Ti, tem essa memória que é a memória de repositório, do que que aconteceu com o repositório. Essa essa daí que você está falando, eu achei fenomenal, que é o que aconteceu com o sistema, né?

**Daniel Gonçalves:** Uhum.

**Manoel Jose De Freitas Neto:** Acho massa para caramba, cara.

**Daniel Gonçalves:** Sim. Tipo, eu acho que provavelmente vai ser uma iniciativa que a gente como factory pode propor, sabe? Tipo essa estrutura de comunicação entre os sistemas ali,

**Manoel Jose De Freitas Neto:** Lógico,

**Daniel Gonçalves:** sabe?

**Manoel Jose De Freitas Neto:** não. E e outra, quando a gente a gente já tem a o aprendizado da memória do Ti, a gente vai ter um o ali, beleza, ele é só da ele é só local, né?

  
  

### **00:42:42**

  

**Manoel Jose De Freitas Neto:** Tô falando local só do TI. Aí agora a gente vai ter o aprendizado do Ipu memory, como é que ambos vão funcionar. E aí depois é o aprendizado de várias memórias ao redor, várias memórias. Como é que, tipo, ambas se comunicam, como é que eles vão buscar de onde? Pô, isso aí é fantástico.

**Daniel Gonçalves:** Sim, boa. Aí eu acabando aqui eu compartilho lá no no nosso canal aí se vocês quiserem dar uma olhada fica bem legal.

**Manoel Jose De Freitas Neto:** Beleza.

**Daniel Gonçalves:** Beleza. Aí tem eh tem a questão do chi era com Alibabá e tem eh acho que refinar as métricas também, né, Alf que você comentou.

**Aleff Alves Porto:** Então, eh, a gente fez da Spike lá.

**Daniel Gonçalves:** Угу.

**Aleff Alves Porto:** Aí eu gerei quatro cards. Aí eu devo subir eles para para dashboard, criar uma dash separada ali mais visível pra gente. E aí tem também tem um ponto dos learnings também que tem uma tarefa que tá em Turdu, que é meio que para ligar a limpeza do do dos learnings também.

  
  

### **00:43:50**

  

**Aleff Alves Porto:** O já já tem um job, mas ele tá desligado. E aí agora, como a gente tá tendo muito learning, aí vai precisar limpar ele, tipo frequentemente também.

**Daniel Gonçalves:** Beleza. Aí eu vi que tem alguns cards de melhoria do Harness em si também.

**Manoel Jose De Freitas Neto:** p\*\*\*\*, tem vários

**Daniel Gonçalves:** É,

**Aleff Alves Porto:** H

**Daniel Gonçalves:** aí tava pensando talvez até pro Mateus pegar mais contexto do Harnes em si, tipo se eu não sei o que que vocês acham também, mas talvez o Mateus puxar algumas dessas iniciativas de melhoria ali para habituar mais também como que o

**Aleff Alves Porto:** Угу.

**Daniel Gonçalves:** Harness funciona, traz ali esses pontos.

**Manoel Jose De Freitas Neto:** Pô, meu herói, cara, eu acho, eu acho excelente, bicho. Что?

**Daniel Gonçalves:** Pode falar.

**Manoel Jose De Freitas Neto:** Ча.

**Mateus Teixeira Castro:** Eh, eu também acho da hora isso puxar E também tem um ponto também que eu não tá ali no talvez tá em backlog ali, que foi aquele caso que a gente começou lá no impon de metrificação do do harness como um todo no ambiente credita.

  
  

### **00:45:12**

  

**Mateus Teixeira Castro:** Então assim, eh, a telemetria aí eu acho, ô Dan,

**Aleff Alves Porto:** Så

**Mateus Teixeira Castro:** posso roubar sua tela 2 minutos?

**Daniel Gonçalves:** Claro.

**Mateus Teixeira Castro:** mostrar aqui. Deixa eu compartilhar aqui com vocês. Eh, na semana passada eu configurei na minha máquina como ficaria configurado na máquina de todo mundo, eh, a visão que o que precisaria fazer. Então, o que a gente precisaria ter nas máquinas era um contexto do harness do próprio cloud, né? Um harnessemetry do próprio cloud habilitado e o a o token do

**Manoel Jose De Freitas Neto:** Что?

**Mateus Teixeira Castro:** data Dog ali habilitado também dentro do do Ktin ali adicionado pelo pessoal de de Infosc. Então, eh eu fiz o que seria o que eles teriam que fazer. Eu fiz meio que na minha máquina aqui para para teste e afins. Então, a gente tem aqui no ambiente staging, isso já tá já tá lá aberto para quem quiser, quem quiser ver. E aí hoje ainda hoje eu pedi até para tinha um PR meu que tava em aberto e aí eu pedi pro Harness utilizar o babysitat ali para ele corrigir ali o que tava no PR.

  
  

### **00:46:29**

  

**Mateus Teixeira Castro:** E esse aqui foram os o as demetrias que a gente mandou ali. Então a gente consegue ver os traces ali, né, de cada o que que cada agente ali atuou naquele momento. Então consegue ver ali qual que foi o agente que rodou. Igual nesse caso aqui foi o Ai, meu Deus, cadê o negócio? Eh, esse aqui, né, o review Autofix. Eh, qual repositório que que tá utilizando isso? Quais eh quantidade a quantidade de tokens que a gente teve, né? Quantidade de tokens totais ali, tanto de input, output, token, tava queixado para criação, para leitura, chamadas de tools que a gente teve ali. E aí nas chamadas de tools também a gente consegue ver aqui o que cada comando fez. Isso sem o sem frei ali também eh a máquina da pessoa. Então eu tirei isso também ali para não ficar mostrando tipo assim, ah, o ALF, o sistema de pasta do ALF tá assim, então não vai mostrar tipo qual que é a pasta, qual que o usuário tá utilizando,

  
  

### **00:47:28**

  

**Aleff Alves Porto:** Угу.

**Mateus Teixeira Castro:** mas a gente consegue ver o comando que foi foi o B que foi enviado ali naquele naquele momento. Então e a gente consegue ver também aqui todos os dados. Com isso, a gente consegue ver aqui em applications aqui. Meu PC também tá meio meio lento aqui porque tá rodando muita coisa e tá compartilhando tela também. Então aqui,

**Manoel Jose De Freitas Neto:** Ô,

**Mateus Teixeira Castro:** Eu

**Manoel Jose De Freitas Neto:** ô, ô, Mateus, só rapidão, só enquanto carrega aí У. Você fez o que a gente, eu e o, eu, Dani, o time de segurança, imaginamos fazer, só que o time de segurança falou: "Não, é muito difícil."

**Mateus Teixeira Castro:** fiz lá na Imperson lá, a galera fala que nem person trabalha e quebrou lá

**Manoel Jose De Freitas Neto:** Não, porque tipo, eles falaram que os caras falaram que tipo, não, não vai ser possível não botar o prompt do usuário, não vai ser possível não fazer o a as coisas dos usuários e o caramba. M.

  
  

### **00:48:29**

  

**Mateus Teixeira Castro:** É, eu tirei ali eh aqui nesse caso aqui só só filtra coisas do hardest. Então a gente tem o main e o main e chama os agentes do hardas. Então, única coisa que tá mostrando aqui é a parte do Ras, mas tem como também, ah, eu quero, eu quero ver tudo o que todo mundo faz, se eu quiser ver o que que o Manuel usa de cloud code na máquina da do da Creditas ali, dá para ver, entendeu? Mas ele nesse caso não tá configurado para isso. Mas dá para fazer isso também, dá para ter isso. Eh, eu peguei ali por conta da dor que eu vi que a gente teve ali na na semana passada, quando a Carol trouxe ali pra gente ali assim meio que cab baixo, falar tem um time que tá usando, a gente não tem métrica para ver ali o design create, a gente não consegue ver outras coisas e até mesmo do nosso lado também. Você pode ter gente de produto que usa o harness para fazer planejamento de tarefa, criar spike, criar as tarefas no gira, mas como isso não é como isso não sobe com o pé, a gente não consegue ver.

  
  

### **00:49:30**

  

**Mateus Teixeira Castro:** Então, com essa visão aqui agora, a gente consegue ver tudo que o Harness passa. Então, a gente consegue ver aqui mais ou menos a quantidade de token que o Harness tá utilizando, quanto que ele usou, tipo, isso aqui é só na minha conta. Eh, tem um um total costimado aqui, né? Então, tipo, uma estimativa, como a nossa conta não é eh eu esqueço o nome da conta quando é assim, quando é paga, o token pago, né? Então, a gente consegue ver isso aqui, eh, a gente consegue ver, né, o o cash rate dele, então os tokens foram enviados e aqui, né, os o as chamadas de de LLM mais caras que a gente já teve, então os modelos que a gente teve, eh, total estimado de de custo. Então, e assim a gente consegue ter muita visão aqui dentro aqui usando o próprio AI observer Brit do Dog. Então, dá para ver qual que foi o agente que tá sendo mais usado naquele dia. Então, no dia aqui o eu utilizei o book read, então a gente consegue ver, tipo, ah, dos nossos agentes aqui do do hardness, pô, o que mais a gente tá usando é o de PR Open ou é o de build.

  
  

### **00:50:36**

  

**Aleff Alves Porto:** Ja.

**Mateus Teixeira Castro:** Então, a gente consegue ver ali, tem uma métrica geral. Isso assim, só tá configurado em uma máquina. seria da hora de ter mais de uma para testar isso também, quais quais foram os agentes que a gente teve, né? Quais que foram o tempo que eles gastaram e tal? E aqui a maior latência dos agentes aqui. Então assim, cara, dá para, eu dei uma esmiuçada aqui nessa observabilidade aqui dos agentes,

**Daniel Gonçalves:** M.

**Mateus Teixeira Castro:** dá para ter muita coisa. E aí, uma coisa que talvez eh vai brilhar até os olhos do Manu, que é o cara dos EVS ali, a gente consegue metrificar os EVALs aqui, tá ligado? Então aqui tem um lugar aqui que a gente consegue criar os eval aqui.

**Manoel Jose De Freitas Neto:** Vorado.

**Mateus Teixeira Castro:** Aqui ó, a gente consegue criar os evalations aqui dentro, pegar o que tá lá, trazer para cá e a gente validar o nosso nosso agente aqui, como é que tá o hardas, como que ele tá funcionando aqui dentro do dentro da máquina das ali.

  
  

### **00:51:32**

  

**Mateus Teixeira Castro:** Aí a única coisa que precisa conversar é, ainda não conversei isso, nas quinta-feira, o Rafael tava lá no no escritório, aí eu mostrei isso para ele, trquei uma ideia com ele também e ele pediu para trocar uma ideia com o pessoal de Infosc. E a única coisa que seria trampo do pessoal Infosc era inserir a a variável ali, o token no Kendin dos usuários ali e trocar o no cloud Jason. global da máquina do cara ter habilitado lá a coleta de telemetria. Então, precisaria só tipo meio que só isso pro pessoal de Infosc para gente conseguir rodar.

**Manoel Jose De Freitas Neto:** Cara, eh eh eu acho que eu diria que só precisa do primeiro, tá? Quando a gente atualiza o harness lá, o a gente pode fazer com que na hora de atualizar o harness faça essa atualização lá também. Aí é suave.

**Mateus Teixeira Castro:** Fechou? Não, fechou.

**Manoel Jose De Freitas Neto:** Matei, cara.

**Mateus Teixeira Castro:** Aí é isso,

**Manoel Jose De Freitas Neto:** Tá lindo, viu?

  
  

### **00:52:36**

  

**Manoel Jose De Freitas Neto:** Tá lindo mesmo. p\*\*\*

**Mateus Teixeira Castro:** gente.

**Manoel Jose De Freitas Neto:** m\*\*\*\*.

**Mateus Teixeira Castro:** E aí em paralelo tá rolando lá o Harness OS, né? Tá tô subindo uns PR lá dele lá daquela visualizaçãozinha lá da tela lá. Aí assim, aquilo lá vai ser opcional. A pessoa usa se ela quiser, se ela não quiser, não tem necessidade dela ver. E que a gente já começa também já ambientar a galera com futuras atividades, futuras coisas novas que vão entrar ali.

**Daniel Gonçalves:** É, tipo,

**Manoel Jose De Freitas Neto:** Oh.

**Daniel Gonçalves:** eu abri PR, acho que na sexta-feira já tava aparecendo para mim lá, tipo,

**Mateus Teixeira Castro:** Mas a visualização do Harness OS terminal no terminal ou harness na no navegador?

**Daniel Gonçalves:** não, tipo, no,

**Manoel Jose De Freitas Neto:** Para mim tava no navegador.

**Daniel Gonçalves:** é,

**Mateus Teixeira Castro:** Tá aparecendo o navegador.

**Daniel Gonçalves:** se eu clicasse lá ia pro navegador.

**Mateus Teixeira Castro:** Então fechou então.

**Manoel Jose De Freitas Neto:** Ô, ô, Mateus, tenho duas duas questões aqui.

  
  

### **00:53:28**

  

**Manoel Jose De Freitas Neto:** Eu acho que já a gente já pode conseguir fazer ah usar o a telemetria dentro da minha máquina, da máquina do Dan do Alf ali já pra gente entender, testar, né, primeiro aqui. E é isso, mano. paraa frente.

**Mateus Teixeira Castro:** É, então aí tem um ponto que é o seguinte. Era até um ponto que o Manu trouxe pra gente lá no Inerson, que eu acho que é válido, porque é o seguinte, hoje a gente sobe plugin, a gente sobe a partir do momento que a gente faz o Ah.

**Daniel Gonçalves:** й

**Mateus Teixeira Castro:** Man, on su WPR para M, aquele plugin fica disponibilizado para geral. Aí, isso aqui vocês acham que talvez daria para fazer eh sobe para mim isso que só quando a pessoa tiver telemetria que começa pegar ou a gente sobe, tipo assim uma versão nossa aqui dentro aqui a gente testa essa versão, vai utilizando essa versão, ela fica andando junto com a main, só que com essa melhoria agora que é com a questão da telemetria.

  
  

### **00:54:26**

  

**Mateus Teixeira Castro:** E aí a gente começa a testar ela ali, porque isso só tá no local na minha máquina. Esse código só tá na minha máquina.

**Manoel Jose De Freitas Neto:** Pô, eu queria eu queria puxar esse assunto para vocês aqui, porque de fato eu acho que isso aí vai ser super importante pra gente, porque eu quebrei o Harness inteiro. Se eu subir o Harness do jeito que tá, sem a gente testar nada, o toda acreditas vai ficar com quebrado. E aí, o que que eu falo quebrado? Eu terminei lá o estudo do plan, da remoção do plen, tive resultados muito incríveis, de verdade, mas e fiz várias correções, tanto nos EVAL quanto nos no nos arquivos de build e tudo mais, mas o harness mudou e a gente pode, eu categorizo dizer que a gente tem um harness 2.0 agora porque a gente só vai basicamente só vai ter o barratesc. Eh, e aí vai ter os outros comandos, né? Mas para fazer uma execução de atividade vai ser só barra tesc alguma coisa.

  
  

### **00:55:43**

  

**Manoel Jose De Freitas Neto:** E aí, velho, não queria subir isso sem passar pelo menos uma semana da gente mexendo nisso daí. Cara, eu acho que vai ser importante a gente ter uma versão do Harne só nossa.

**Daniel Gonçalves:** que é o que vocês tinham comentado lá no impormente. A gente tem um um beta, um alfa, sei lá, qualquer letra do grego aí.

**Manoel Jose De Freitas Neto:** É um, né? Vamos pensar nisso daí, cara. Como é que a gente faz isso hoje? Porque realmente se eu subir do jeito que tá hoje, amanhã todo mundo vai entrar em contato com a gente, a gente recebe até popcionando, não consigo mais fazer play. Que que tá fazendo?

**Daniel Gonçalves:** Não, vamos estruturar isso aí. Eh, você acha que vale talvez um refim à tarde, alguma coisa assim para isso ou sei lá?

**Manoel Jose De Freitas Neto:** Cara, eu acho que vale. Eh, eu vou estudar aqui agora pra gente entender. Ah, e eu acho que vale a gente conversar.

  
  

### **00:56:57**

  

**Manoel Jose De Freitas Neto:** A gente tem hoje uma reunião de arquitetura.

**Aleff Alves Porto:** Вот.

**Daniel Gonçalves:** Então essa aí ela é uma reunião que é de todas as factories, só que tipo não tem pauta para hoje. poder cancelar el na verdade

**Manoel Jose De Freitas Neto:** Pô, se cancelar, acho que a gente usa esse mesmo 3 horas aí pra gente conversar. Aí eu já trago uma proposta e aí beleza, vamos paraa frente. Aí vai ser bom pra gente até configurar o harness aqui, o R telemetry aqui nas nossas máquinas.

**Daniel Gonçalves:** é bom que a gente aproveita para fazer isso também, então. Beleza. Acho que temos bastante coisinha aí paraa semana.

**Manoel Jose De Freitas Neto:** E a semana a ideia é curta.

**Daniel Gonçalves:** É. Ah, eu ia perguntar eh, Manu, se o pessoal de o Joseph, o Woodson responderam lá

**Aleff Alves Porto:** M.

**Manoel Jose De Freitas Neto:** p\*\*\*, eu ainda bem que você falou isso que eu esqueci. Responderam sim. Eh, eh, eu tenho aqui, eu tenho, eles comentaram ali no na no design document e aí eles falaram que só umas atualizações, o design do design document que eu fiz tava OK, tava perfeito, mas tinha que levar em consideração algumas ADRs da Creditas.

  
  

### **00:58:23**

  

**Manoel Jose De Freitas Neto:** E aí eu fui lá e atualizei o Design Document. Tô esperando só, e já avisei para eles, tô esperando só um retorno deles para que eu avance com esse aspecto também.

**Daniel Gonçalves:** Uhum. Não, beleza. Só para pra gente ir acompanhando que isso aí é um pré-requisito lá pro Hyper Care, né?

**Manoel Jose De Freitas Neto:** Sim,

**Daniel Gonçalves:** Aí o que a gente for conseguindo fazer do nosso lado.

**Manoel Jose De Freitas Neto:** só que aí é uma coisa que eu vou poder que falar, a gente vai ter que conversar hoje à tarde. Se o plan, se a gente decidir mesmo remover o plan, que é que eu sugiro aqui? sugiram a gente não subir nenhuma versão do Harness até a gente validar que todo que tudo que eu fiz tá certo. Não fazer nenhuma melhoria no harness também pra gente validar, porque senão a gente vai ter um problema de que, pô, fizemos um break change, mas fizemos também em várias atualizações na versão um, né?

  
  

### **00:59:26**

  

**Daniel Gonçalves:** Sim. É porque senão a gente vai começar a manter dois produtos, né? Não, não rola.

**Manoel Jose De Freitas Neto:** Isso aí eu vou eu vou eu vou fazer uma proposta, vou levar pra gente conversar ali e aí a gente entendendo eu a gente sobe.

**Daniel Gonçalves:** Uhum. Beleza? Então aquelas atividades de harness que estão ali, a gente deixa um hold, né?

**Manoel Jose De Freitas Neto:** Por enquanto,

**Daniel Gonçalves:** Ninguém.

**Manoel Jose De Freitas Neto:** sim. M. O que pode pode ir de boa. Acho que a telemetria do Mateus também pode ir de boa, mas ali eu acho que a gente já tem deve parar ali as melhorias pra gente testar algumas coisas.

**Daniel Gonçalves:** Mhm.

**Manoel Jose De Freitas Neto:** Ah, e aí, só uma coisinha, eu subi uma fature de autoaprendizado no Harnas, já tá nessa versão aqui agora. Queria muito vocês testassem, ó. Tem que ligar, tem que dar o optim nessa feature. Aí eu mando lá no

  
  

### **01:00:35**

  

**Aleff Alves Porto:** Como, como que faz?

**Manoel Jose De Freitas Neto:** canal, mas é legal uma variável de ambiente,

**Aleff Alves Porto:** Show. Ou essa questão aí é uma ideia também, né? A questão do autate aí do telemetro pode ser assim também, né?

**Manoel Jose De Freitas Neto:** não é? O, é isso que eu tô falando, update. A gente mexe pro autate já mexer no cloud, já era.

**Aleff Alves Porto:** Não, eu digo até de tipo, primeiramente só fazer esse autupdate se tiver uma variável setada por alguém.

**Manoel Jose De Freitas Neto:** Um optin, né?

**Aleff Alves Porto:** É, depois liberar para todo mundo, a gente remove essa verificação, sei lá.

**Manoel Jose De Freitas Neto:** É verdade, né? Verdade. Fechou. Vamos levar, vamos levar isso em consideração, ouviu, né, Claude? Vamos entender se isso daí vai dar certo.

**Aleff Alves Porto:** Claude.

**Mateus Teixeira Castro:** Ô, eu queria testar esse negócio do Cloud. Parece você chamar ele, ele ele consegue te responder.

  
  

### **01:01:32**

  

**Mateus Teixeira Castro:** O Alex

**Manoel Jose De Freitas Neto:** É, eu chamei ele, ele não respondeu.

**Mateus Teixeira Castro:** Cloud,

**Manoel Jose De Freitas Neto:** Ele tá com um

**Mateus Teixeira Castro:** é, tá mutado. Claude testa,

**Aleff Alves Porto:** Ó, tá respondendo.

**Mateus Teixeira Castro:** tal.

**Aleff Alves Porto:** Respondeu, pô.

**Mateus Teixeira Castro:** Ah, aí sim. Lá, ó.

**Manoel Jose De Freitas Neto:** carro de business.

**Aleff Alves Porto:** Caramba,

**Daniel Gonçalves:** Eh

**Aleff Alves Porto:** velho. É muita tecnologia para mim, velho. Acho que eu não tô conseguindo acompanhar não.

**Manoel Jose De Freitas Neto:** Ó, anotei a ideia do optin, velho. Olha aí que doido,

**Mateus Teixeira Castro:** Ou e tem o,

**Manoel Jose De Freitas Neto:** mano.

**Mateus Teixeira Castro:** eu não sei se tá aparecendo para vocês, mas para mim eu tá aparecendo a planen, tipo assim, fica na aba de reuniões agora. Aí ele gera igual no o Gemini, só que tipo assim, ele gera, eu achei melhor do que o Gemini, tá? O resuminho que ele tá gerando, ele vai gerando em tempo real. Consigo ver acompanhando aqui as paradas.

**Manoel Jose De Freitas Neto:** Pô, que nem o Granola, pô. É isso, é isso, é isso. Eu vou dar, eu vou botar até o auto join aqui, mano. Você tá louco.

**Aleff Alves Porto:** Ô, tem que conversar com o Evando para ele me mudar de organização, velho. Eu não consigo ver nada.

**Manoel Jose De Freitas Neto:** Tem mesmo, velho.

**Aleff Alves Porto:** Eu

**Manoel Jose De Freitas Neto:** Tem mesmo.

**Daniel Gonçalves:** Mas isso aí dá para mudar, ô Alef.

**Aleff Alves Porto:** consigo.

**Daniel Gonçalves:** Eh, acho que o o Evandro, não sei se ele ainda tá de férias, mas a gente pode pedir para aquele ler rasia que Eh,

**Manoel Jose De Freitas Neto:** É o Leandro.

**Aleff Alves Porto:** Ah,

**Manoel Jose De Freitas Neto:** Verdade.

**Aleff Alves Porto:** Tá, vou chamar ele então. Beleza,

**Manoel Jose De Freitas Neto:** Então vou indo nessa aqui, gente.

**Aleff Alves Porto:** valeu. Vem mais tarde, então.

**Manoel Jose De Freitas Neto:** Valeu,

  
  

### **A transcrição foi encerrada após 01:03:28**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr