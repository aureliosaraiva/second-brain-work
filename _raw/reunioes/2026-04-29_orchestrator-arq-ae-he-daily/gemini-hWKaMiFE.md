# ð Observações  

 abr. 29, 2026

## \[Orchestrator/Arq. AE/HE\] Daily

convidado [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com)

Anexos [\[Orchestrator/Arq. AE/HE\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA0MjlUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?usp=drive_web&tab=t.oum73o3puroq) 

  
  

### Resumo

O time revisou o fluxo de produção, ajustou dependências técnicas e resolveu gargalos de validação em tempo real.  
  
**Ajustes e Estratégia Técnica**  
A equipe configurou o Dependabot para ignorar atualizações do Kotlin visando manter compatibilidade com o Detected. O time alinhou a divisão de tarefas, incluindo o monitoramento de logs via Datadog.  
  
**Monitoramento e Testes Produção**  
O grupo priorizou o aumento do tempo limite de validação Pix para evitar erros de transação. Foi decidido ajustar a nomenclatura da variável de crédito na régua de comunicação.  
  
**Experiência e Fluxo Usuário**  
Foram identificadas inconsistências no carregamento de campos e restrições de formato nos documentos enviados. O time monitorará o fluxo de leads e a eficácia das comunicações via WhatsApp.

  
  

### Próximas etapas

  - \[Gustavo Bertolino\] Finalizar Ajuste: Receber aprovações, fazer merge do ajuste pré-filtro. Acompanhar mudança no fluxo AutoT long.
  - \[Renato Filippelli\] Criar Campo: Criar campo rótulo Low Application.
  - \[Renato Filippelli\] Atualizar Avro: Criar atualizar esquemas Avro. Incluir data inspiração.
  - \[Renato Filippelli\] Criar Cron Job: Criar Chrome Job Low Application. Expirar propostas diariamente.
  - \[Mateus Alcova\] Script Code Owner: Implementar script code owner. Automatizar responsabilidade PR nos widgets.
  - \[Ronaldo Dias\] Realizar Teste: Priorizar executar teste end-to-end. Validar comunicação após mudança Aurélio.
  - \[Mateus Alcova\] Ajustar DataDog: Aumentar taxa captura DataDog para 100%. Incluir gravação tela Web/Widget.
  - \[Renato Filippelli\] Duplicar Dashboard: Criar tarefa duplicar dashboard. Acompanhar fluxo novo consignado.
  - \[Renan Santos\] Coordenar Mudança: Contatar Silvio sobre teste da tarde. Coordenar mudança regra motores.
  - \[Gustavo Bertolino\] Ajustes Dependabot: Finalizar ajustes pendentes. Ajustar configuração Dependabot.
  - \[Vinicius Rodrigues\] Investigar Aquisição: Investigar mapeamento aquisição. Ligar ao lead correto durante criação application.
  - \[Silvio\] Investigar PQ Stage: Investigar endpoint incorreto. Entender por que PQ Stage está rejeitando.
  - \[Tatiana Nogueira\] Preparar Release: Preparar texto release Core Components Releases. Compartilhar texto com Renan Santos.
  - \[Tatiana Nogueira\] Reagendar Reunião: Reagendar reunião das 11h para 11h45. Reduzir duração para 15 minutos.
  - \[Ronaldo Dias\] Agendar Reunião: Agendar conversa com contato Temporal. Incluir equipe no circuito.
  - \[Renato Filippelli\] Falar com Malu: Entrar contato Malu (Maria Luíza). Obter visão funis Analytics.
  - \[Ronaldo Dias\] Mapear MDM: Mapear uso MDM. Coordenar com time Dados.
  - \[Renan Santos\] Questionar Integração: Perguntar a Aurélio se integração do evento usa user tracker.
  - \[Vinicius Rodrigues\] Checar Integração: Verificar código para entender integração do customer. Analisar se evento Max está sendo enviado.
  - \[Vinicius Rodrigues\] Analisar Lead: Olhar dados de lead de Ronaldo no Customer. Entender causa da falha na comunicação.
  - \[Mateus Alcova\] Enviar Log: Enviar log Datadog do erro Pix para canal PRC. Marcar Thiago Kidia e Kiddo.
  - \[Andre Da Silva Cardoso\] Aumentar Timeout: Priorizar aumento do limite de tempo para validação Pix. Usar 1 minuto como solução de curto prazo.
  - \[Andre Da Silva Cardoso\] Backlog Teclado: Adicionar ao backlog análise para impedir alteração de teclado no campo Pix.
  - \[Renan Santos\] Atualizar Agenda: Atualizar descrição da agenda para clarificar status opcional dos participantes.
  - \[Mateus Alcova\] Recuperar Gravação: Procurar gravação da tela de Ronaldo no Datadog. Usar vídeo para auxiliar na explicação dos problemas.
  - \[Renan Santos\] Criar Grupo: Gerar grupo de distribuição Core Components completo.
  - \[Vinicius Rodrigues\] Informar Yasmin: Informar Yasmin sobre ajuste de regra de comunicação. Trocar o campo esperado max low amount para max approved total value.
  - \[Vinicius Rodrigues\] Revisar PR: Revisar Pull Request de Aurélio.

  
  

### Detalhes

  - **Ajuste de Pré-filtro e Problemas de Teste no Stage**: Gustavo Bertolino ajustou o pré-filtro para se adequar ao \`Alcal EP Lons\` em relação à mudança de padrão do \`AP Rest\`, mas não conseguiu testar em \*stage\* devido a um problema em \`PQ Stage\`, onde o \*mock\* estava retornando rejeitado para CPFs específicos. Existe a possibilidade de subir a alteração para produção, assumindo o risco de não ter realizado o teste em \*stage\*, o que impactaria apenas o fluxo do \`AutoT long\` e não o fluxo da esteira atual ([00:00:00](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.hpzwfgotn5ii)).
  - **Atualizações de Dependências e Conflito com Detected**: Gustavo Bertolino está realizando ajustes de dependências do \*Dependabot\* e atualizações de versão, levantando a questão de travar as versões \*minor\* do Kotlin e outras dependências até que o problema com a atualização do \*Detected\* seja resolvido ([00:00:00](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.hpzwfgotn5ii)). O \*Detected\* atualmente não possui uma versão estável compatível com a atualização do Kotlin para 2.3, o que força a dependência a rodar apenas na versão 2.0 ou 2.1 ([00:01:33](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.c4lqkgh0l7u7)).
  - **Estratégia para Atualizações de Versão**: A equipe discutiu se deveriam manter as atualizações \*minor\* e \*major\* do Kotlin e JVM travadas até resolver o problema do \*Detected\*, embora Renato Filippelli tenha expressado que travar versões \*minor\* é desvantajoso, pois impede a aplicação de correções de segurança ([00:01:33](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.c4lqkgh0l7u7)). Gustavo Bertolino considerou a opção de usar uma versão instável do \*Detected\* para permitir as atualizações ([00:02:49](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.zdlt1qo4sllr)).
  - **Contenção de Vulnerabilidades e Atualizações de Kotlin**: Renan Santos sugeriu não atualizar o Kotlin no momento para evitar problemas com o \*Detected\* e que a equipe não deveria se preocupar em ter o sistema com zero vulnerabilidade, mas sim focar em mantê-las em uma taxa baixa ([00:04:06](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.t8kmluaedxk0)). O problema central é que a tentativa de atualizar o Kotlin pelo \*Dependabot\* falha porque o \*Detected\* só é compatível com o Kotlin na versão 2.0 ([00:02:49](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.zdlt1qo4sllr)).
  - **Configuração do Dependabot para Ignorar Atualizações**: Gustavo Bertolino está configurando o \*Dependabot\* para ignorar atualizações \*minor\* do Kotlin, o que exigirá que o Kotlin seja fixado em uma versão compatível com o \*Detected\* ([00:05:09](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.hoakysjo34u4)). A equipe discutiu a possibilidade de o \*Dependabot\* abrir um \*Pull Request\* (PR) automático, mas ignorar o PR para resolver a vulnerabilidade pontual ([00:06:15](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.49foosrhiyw1)).
  - **Divisão de Tarefas (Tasks) e Spikes**: Vinicius Rodrigues reportou que não tem tarefas pendentes e focou nas agendas de teste, sugerindo discutir a divisão das tarefas ([00:06:15](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.49foosrhiyw1)). Gustavo Bertolino deixou um comentário na documentação sobre a parte de \*Acquisition\*, e a equipe concordou em revisar as \*spikes\* para direcionar melhor as tarefas ([00:07:27](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.toixiahyks93)).
  - **Ajuste da Low Application (LAP) para Data de Expiração**: Renato Filippelli está trabalhando no ajuste do LAP para a data de expiração, focando na estrutura inicial ([00:07:27](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.toixiahyks93)). A ideia é criar um campo no \*label\* da \*Low Application\* e implementar um \*Cron Job\* no LAP para descartar propostas se o campo for preenchido pela BU, alterando o status de "on" para "Discarded" ([00:08:23](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.a3fq7yyisucb)).
  - **Tarefas de Mateus Alcova (Widgets e Onboarding)**: Mateus Alcova finalizou tarefas essenciais, preparou o projeto para o uso de IA para otimizar o consumo de \*tokens\*, e está em \*Code Review\*. Ele documentou o processo de \*onboarding\* do \*Widget\* no \*Citas Dev\* e fez o mesmo para a \*web\*, que está em PR ([00:08:23](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.a3fq7yyisucb)). Ele também puxou uma tarefa para adicionar um \*script\* de \*code owner\* aos \*widgets\* para automatizar a aprovação por cada time ([00:09:52](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.3wdmzbt6soox)).
  - **Tarefas de Mariana Munari Sampaio (Quality Gate e Projeto CJ Web)**: Mariana Munari Sampaio recebeu um \*overview\* do Mateus Alcova sobre os projetos e está finalizando o PR para remover o \*quality gate\* ([00:09:52](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.3wdmzbt6soox)). Em paralelo, ela está tentando rodar o projeto do \*CJ Web\* para entender melhor, em antecipação às férias do Mateus Alcova ([00:11:15](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.u7mfqne9d3e3)).
  - **Teste em Produção e Organização de Prontidão**: Ronaldo Dias sugeriu ligar a funcionalidade em produção para um público pequeno, fora do \*Test Family Friends\*, para acompanhamento à tarde, após ter recebido aprovação de outro colega. A equipe precisa se organizar para acompanhar logs e possíveis erros durante o movimento ([00:11:15](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.u7mfqne9d3e3)).
  - **Comunicação da Régua e Bloqueadores (Blockers)**: Renan Santos alertou que a comunicação da régua não está 100% pronta; um PR de Aurélio está pendente para corrigir o envio do valor máximo de crédito, pois atualmente os clientes estão recebendo a mensagem com o valor zero ([00:13:02](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.ybkgkqxbzl3v)). Embora a falta de envio de comunicação não seja um \*blocker\*, o envio de comunicação errada (como crédito zero) é considerado um \*blocker\* ([00:15:01](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.cffyd45dk68h)).
  - **Plano de Ação para Teste em Produção**: O plano de ação inclui esperar a subida da mudança de Aurélio e realizar mais um teste com Ronaldo Dias para garantir que a comunicação esteja correta, o que deve ocorrer após o Mateus Alcova habilitar o aumento da gravação de tela para 100% no \*Datadog\* ([00:15:44](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.9g6hdfq52t4k)) ([00:28:33](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.kcnehxakcjss)). Renan Santos deve notificar o time de motores para ajustar a regra após a conclusão bem-sucedida do teste ([00:23:09](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.qll50pmri5wl)) ([00:31:52](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.2lveu6ejqpll)).
  - **Acompanhamento de Logs e Dashboard (LAP)**: Ronaldo Dias levantou a necessidade de organizar o acompanhamento do teste em produção ([00:16:33](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.1vlw94o45qmd)). Renato Filippelli sugeriu priorizar a criação de um \*dashboard\* com base nos passos (\*steps\*) da \*Low Application\* para rastrear o que está acontecendo com cada etapa (aprovado/rejeitado) ([00:17:27](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.w099ch3l8igj)).
  - **Detalhe do Acompanhamento por Lead e DataDog**: Renan Santos enfatizou a importância de conseguir identificar casos específicos por \*lead\* no acompanhamento inicial, além dos números totais ([00:18:31](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.7tkmzsnlaxzb)). Mateus Alcova confirmou que adicionou \*logs\* com o LAP para os \*steps\* retornados ao \*front-end\*, facilitando a filtragem no \*Datadog\* ([00:19:36](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.daub74rmcyy8)).
  - **Configuração do Datadog para Teste em Produção**: Mateus Alcova informou que a configuração atual do \*Datadog\* é de 70% de gravação. Renan Santos sugeriu aumentar a gravação para 100%, incluindo gravação de tela, no \*Widget\* e na \*web\*, durante o teste em produção para facilitar o acompanhamento inicial, retornando ao padrão na semana seguinte ([00:19:36](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.daub74rmcyy8)).
  - **Problema no MOC e Batimento de Endpoint**: Vinicius Rodrigues identificou que o problema no \*mock\* (MOC) do \*stage\* é que o sistema está batendo em outro \*endpoint\*, e não no \`crivel WSDL\` configurado, o que está causando as rejeições. Ele e Silvio estão investigando por que isso está ocorrendo, suspeitando que pode ser a execução da política ou um problema de chaveamento não gerenciado pelo \*Ten Experience\* ([00:29:29](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.wykr5twniwf1)).
  - **Divisão de Responsabilidades para a Tarde**: A divisão de tarefas ficou alinhada: Gustavo Bertolino fará o acompanhamento em produção e finalizará os ajustes do \*Dependabot\*. Renato Filippelli trabalhará na criação do \*dashboard\* ([00:27:16](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.5sn9p04an64p)). Mateus Alcova ajustará a alteração de percentual no \*front-end\* ([00:24:10](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.rwq4z4q0l8eg)). Vinicius Rodrigues acompanhará o teste com Ronaldo Dias e depois investigará as \*spikes\* de \*Acquisition\* e o ponto de retomada no código ([00:27:16](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.5sn9p04an64p)).
  - **Problemas no Fluxo de Teste em Produção (Mobile)**: Ronaldo Dias compartilhou a tela do celular durante o teste, observando que o formulário \*cross\* de empréstimo não estava solicitando o número da residência ([00:53:35](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.8jpe5dh2hd4j)). Ele também notou que o motivo de empréstimo escolhido ("pagar dívidas") estava sendo mapeado incorretamente como "outros" no LAP, o que é um possível erro de mapeamento na cópia de \*acquisition\* ([00:57:30](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.g10oct2yqouw)).
  - **Comunicação com Customer.io e Segment**: A equipe discutiu a duplicação de eventos de comunicação para \*Segment\* e \*Customer.io\* no caso de refluxo de \*leads\* ([00:41:27](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.oimdezwygrsf)). Vinicius Rodrigues confirmou que os eventos são enviados para ambos de forma separada (\*User Track\* para \*Segment\* e \*Automated Campaigns\* para \*Customer.io\*) ([00:45:22](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.3mlhljiqhppi)). A duplicação dos eventos de aprovação é um risco conhecido que a equipe precisa gerenciar e discutir com as áreas envolvidas ([00:42:31](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.7tfly6sdsn7e)).
  - **Problema com o carregamento automático da placa e análise de políticas**: Ronaldo Dias relatou que é necessário digitar a placa e clicar fora do campo para carregar as opções, sugerindo que o sistema deveria carregar automaticamente. Renan Santos mencionou que este é um problema conhecido, para o qual eles haviam submetido uma \*issue\* há dois anos e meio, que foi recentemente cancelada, e que um teste A/B anterior com carregamento automático não foi aproveitado. A discussão sobre o "pooling infinito" foi resolvida, indicando que o processo estava na etapa de processamento de isenções e propostas, e não em erro de redirecionamento ([00:58:27](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.pmox90a8u5w8)).
  - **Validação do fluxo de comunicação via WhatsApp após tempo limite**: Vinicius Rodrigues e Ronaldo Dias notaram que, após um estouro de tempo na análise, o aplicativo promete retomar a comunicação via WhatsApp ([00:59:31](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.ayn0lqkb4jx5)). Vinicius Rodrigues sugeriu que era importante validar se essa comunicação realmente chega ao usuário, pois eles tendem a fechar o aplicativo e aguardar a mensagem para dar continuidade ao processo. Ronaldo Dias verificou no \*customer\* que a tentativa de envio da mensagem resultou em erro ([01:00:29](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.qovgdsunbap3)).
  - **Diferença na variável de valor máximo aprovado na comunicação**: Foi identificada uma discrepância na nomenclatura da variável de valor máximo aprovado (Max Approved Total Value) entre o que foi definido no \*pull request\* (PR) e o que estava sendo esperado. Renan Santos observou que a variável enviada estava como \`max approv total value\`, e não como \`max low amount\`, que era esperado ([01:00:29](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.qovgdsunbap3)). A discussão se concentrou em como o evento está sendo rastreado e se as variáveis estão sendo passadas corretamente para o \*customer\* ([01:02:15](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.7dtgghstripq)).
  - **Comunicação de eventos e o User Tracker**: Renan Santos discutiu o mapeamento de eventos, mencionando que a alteração feita por Aurélio foi no \*user tracker\* ([01:03:10](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.rylqw0bh66cg)). A expectativa era que o campo \`max approved total value\` existisse, mesmo que vazio, após o \*step proposal plan\* ([01:04:34](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.golysglch81g)). Ronaldo Dias notou que a comunicação não estava vindo como esperado, sugerindo uma falha no rastreamento e na forma como as variáveis estão sendo capturadas ([01:05:49](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.sst8wnavsjrn)).
  - **Necessidade de esclarecer a integração Customer/User Tracker**: Renan Santos expressou desconfiança de que a integração com o \*customer\* não seja feita apenas via \*user tracker\*, e que o evento para o \*customer\* poderia ser separado. Vinicius Rodrigues se ofereceu para verificar se o \`Max\` estava sendo enviado para ambos os destinos ([01:07:02](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.adoa9tux88t1)). Foi confirmado por Ronaldo Dias que o que vai para o \*user tracker\* não é o mesmo que chega ao \*customer\*, pois o \*payload\* só continha \`created\` e \`updated\`, mas não o esperado \`max approved total value\` ([01:07:56](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.h69rfkntk4gz)).
  - **\*\*Estrutura de \*payload\* para o serviço Hermes\*\***: Ronaldo Dias, consultando um código antigo, explicou que a chamada para o \*track\* do Hermes usa um DTO com \`event name\`, \`metadata\`, e \`properties\`. Eles deduziram que as variáveis dinâmicas deveriam ser passadas no campo \`properties\` para o \*endpoint\* \`/track\` ([01:09:23](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.zbovjq4xs7mm)). Vinicius Rodrigues confirmou que o ajuste feito por Aurélio no \*data class\* do \*user track\* também é usado para o Hermes, mas que a integração para a \*low application\* atualizada é via evento Kafka ([01:12:01](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.2yvzeyllbf39)) ([01:18:36](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.99skoyr25of4)).
  - **Ajustes visuais em botões e fluxo de documentoscopia**: Mateus Alcova levantou a questão do alinhamento do \*loading\* dos botões, sugerindo que alguns usam \*loading\* e outros não. Renan Santos informou que já conversou com o designer sobre a padronização, e que a prioridade é mais baixa, sendo uma melhoria que provavelmente será resolvida em nível de componente com a equipe de \*Trust\* ([01:14:59](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.yqngu8wuf190)).
  - **Teste com documentação em PDF e formato de arquivo**: Ronaldo Dias relatou que, durante o teste, caiu em uma versão do fluxo que exigia um arquivo único em PDF, em contraste com a versão anterior que permitia arquivos separados em JPEG ou PDF ([01:15:55](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.kuf8nmbxttj8)). Eles tiveram que interromper brevemente para preparar o documento no formato exigido ([01:17:09](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.n00199h3im2q)).
  - **Problemas na captura de fotos para documentoscopia e biometria**: A interface para tirar fotos apresentou inconsistências, como um feedback lento e a ausência inicial de um botão para tirar foto ([01:20:33](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.g129ty4cmlbn)). A experiência de biometria foi descrita como exigente, com Renan Santos comentando que um cliente real poderia ter desistido do processo. Mateus Alcova sugeriu que uma tela introdutória poderia mitigar as falhas do SDK ([01:22:33](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.g1la4y6z3h4b)).
  - **\*\*Problema de \*timeout\* na validação Pix e conflito de transação\*\***: Após o tempo de \*loading\* se esgotar durante a validação Pix, Ronaldo Dias recebeu o Pix de 1 centavo, mas o sistema retornou um erro de chave Pix inválida ([01:27:16](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.mfr7erjb6igg)) ([01:31:51](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.suhhnxoje5u)). Ao tentar novamente, o sistema gerou um erro 500, indicando um conflito de transação (\`Row has updated or deleted by another transaction\`) ([01:28:35](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.x1x6b7lwri76)). Ronaldo Dias e Mateus Alcova presumiram que o processo, embora validado, estava em conflito com uma nova tentativa ([01:31:51](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.suhhnxoje5u)).
  - **Análise da falha de validação Pix e sugestão de mitigação**: Andre Da Silva Cardoso e Mateus Alcova discutiram a necessidade de um \*webhook\* para alterar o \*status\* do Pix, já que a validação pode ocorrer após o tempo limite. Ronaldo Dias sugeriu que aumentar o tempo limite do \*loading\* para 1 minuto, como em outro \*loading\*, mitigaria o problema a curto prazo ([01:32:58](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.bq7slowd2m1x)) ([01:36:00](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.cajdqjfzr0cp)). Andre Da Silva Cardoso concordou em aumentar o tempo no curto prazo e colocar a análise para um \*callback\* no \*backlog\* ([01:36:47](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.esf1gkuwc25)).
  - **Problema na máscara de campo e no teclado do celular**: Ronaldo Dias apontou que, ao digitar o CPF, o teclado do celular mudou para numérico, o que dificulta o processo ([01:34:00](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.7iaiy7wcwswf)). Andre Da Silva Cardoso concordou que o teclado não deveria mudar, especialmente porque chaves Pix podem ser alfanuméricas, sugerindo que o teclado deveria permanecer padrão ([01:35:04](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.p84tyl3c2msu)). Renan Santos notou que aceitar e-mail como chave Pix já invalida o uso de um teclado puramente numérico ([01:36:00](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.cajdqjfzr0cp)).
  - **Ajustes de prazo e acompanhamento do teste em produção**: O grupo decidiu aumentar o \*timeout\* do Pix como solução de curtíssimo prazo para habilitar o teste em produção à tarde ([01:37:55](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.6vh8kp2u8y8)). Andre Da Silva Cardoso e Ronaldo Dias concordaram que o problema do \*timeout\* na validação Pix é o mais crítico e deve ser priorizado ([01:39:33](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.k9gr6si27cqp)). Eles combinaram que o time fará o acompanhamento do teste em produção ([01:40:38](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.n5ys2wca3dr6)).
  - **Correção da variável de comunicação e ajuste na regra**: Vinicius Rodrigues confirmou que o evento para comunicação é acionado no \*proposal plan completed\*, mas que a informação \`Max Approved\` vem em outro evento (\*lap updated\*), o que requer retentativa ([01:42:15](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.ujtixx6urehs)). Renan Santos compartilhou que Aurélio fez a correção, mas Vinicius Rodrigues notou que o nome do atributo enviado (\`max approve total value\`) difere do esperado na regra (\`max low amount\`), e eles decidiram mudar o nome na regra de comunicação ([01:43:17](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.g82xcvejuup)).
  - **Disponibilidade da gravação no DataDog e inconsistências no fluxo**: Mateus Alcova confirmou que a gravação do teste no DataDog estava disponível, embora fracionada ([01:41:27](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.e3tgy6uhy4gq)) ([01:47:28](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.ijee50wmgs2c)). Renan Santos e Mateus Alcova observaram inconsistências nos textos do fluxo, como a exigência de PDF ou CNH no SDK, mas o texto anterior falando em RG ([01:48:28](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.dsshos14py61)). O DataDog agrupou o fluxo por etapas, e foi notado que a gravação não captura a filmagem da câmera durante a biometria ([01:51:06](https://docs.google.com/document/d/1eyamdKKqyJqqjtK84N_VeycCNf1re-ffCWEhWKaMiFE/edit?ouid=108913238464406425154#heading=h.hteyxtb830uv)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=vKkItBAZ73GEds4uYz0ODxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 29 de abr. de 2026

## \[Orchestrator/Arq. AE/HE\] Daily - Transcrição

### 00:00:00

   
**Gustavo Bertolino:** Coloquei aqui,  
**Renato Filippelli:** Boa.  
**Gustavo Bertolino:** deixa eu entrar nos dois dashes aqui. Bom, vou começar por mim aqui. Eh, fiz lá o ajuste do pré-filtro para se adequar a o Alcal EP Lons na mudança lá de padrão de AP Rest. Eh, só que eu não consegui testar em stage para pelo menos garantir ali que não vou quebrar nada em prod e tudo mais, por mais que seja um ajuste bem pontual. Então, pô, eu não eh não sei se o problema lá da PQ Stage se resolveu, mas é o MOC lá que tá retornando rejected inclusive para CPFs 89. Eu não consegui entender porque ainda tá tá ocorrendo isso. Não sei se foi mudança de alguém que fez ajuste algum eh moque lá, mas não consegui ainda descobrir porquê. O que a gente poderia fazer é subir e com esse risco de não ter testado em produste pontual ali no Long Simulation que vai só entrar pro fluxo do AutoT long, impactaria o fluxo da esteira atual. Aí se for OK, eu eh recebo os approves lá e faço merge e acompanho. Beleza? É, aí tô fazendo os ajustes lá de dependa da bote e atualizações lá de versão. Renato perguntou lá a questão de, ah, a gente vai também travar as versões minor de de Cotlin e tudo mais?  
   
 

### 00:01:33

   
**Gustavo Bertolino:** Tendo que sim, porque até a gente resolver a questão lá do da atualização do do do detected, né, que não tem uma versão eh compatível com o que a gente tá tentando atualizar lá, que é a 2.3, compatível com a versão do Cotlin, né? E a detect só, pelo que eu entendi, só tem uma uma versão stable naquela versão lá que a gente utiliza atualmente. Do contrário seria versões alfa, eh versões eh que poderiam ser breaking changes. Então aí a gente tem uma decisão a fazer também,  
**Renato Filippelli:** Eu  
**Gustavo Bertolino:** tipo, a ideia é que manteria travado até a gente manteria travada atualizações minor e majorcotlin, JBM, etc. até que a gente resolva essa questão do detected,  
**Renato Filippelli:** não entendi o problema, mano. Mas depois a gente pode falar. Eu acho ruim a gente travar miner, tá?  
**Gustavo Bertolino:** tá?  
**Renato Filippelli:** Porque aí de fato a gente não vai conseguir evoluir se tiver uma um security  
**Gustavo Bertolino:** É, eu consigo manualmente colocar até uma versão 2.3 do Cotlin,  
**Renato Filippelli:** fix.  
**Gustavo Bertolino:** só que acho que já na 2.3 ele já teve problema. Então eu teria que ajustar algum alguma versão minor ali para ele ser compatível.  
   
 

### 00:02:49

   
**Gustavo Bertolino:** Do contrário seria 2.0 ou 2.1 travado. Ou a gente tipo inverte totalmente o a lógica, tipo, a gente tenta usar um uma versão de detected mesmo que não estável para ter essa abertura.  
**Renan Santos:** O problema é uma var uma variável, não, uma dependência específica que tá com uma um problema lá de vulnerabilidade e a gente quer fixar numa versão que funciona, que não tem essa vulnerabilidade. É isso o resumo ou  
**Gustavo Bertolino:** Resumo é a detectada que é incompatível com atualiza com atualizações do  
**Renan Santos:** errado.  
**Gustavo Bertolino:** coping.  
**Renan Santos:** Ele já tá travado a versão dele  
**Gustavo Bertolino:** É, se a gente for atualizá-lo,  
**Renan Santos:** antigo,  
**Gustavo Bertolino:** ele vai para uma versão que não é estável ainda, que não é estável ainda.  
**Renan Santos:** mas por que que a gente precisa atualizar ele?  
**Gustavo Bertolino:** A gente não precisa atualizar o detect, a gente precisa atualizar, deixar o cotlin e atualizável, né?  
**Renan Santos:** quatro que precisa atualizar e aí depende,  
**Gustavo Bertolino:** Só que a gente tem é aí aí quando aí quando  
**Renan Santos:** teria que atualizar o o detect junto  
**Gustavo Bertolino:** a gente tenta atualizar o cotlin, o depend da bot,  
**Renan Santos:** para  
**Gustavo Bertolino:** ele quebra porque o detect fala: "Ó, eu rodo numa versão só 2.0 do CEN, não rodo mais do que do que isso."  
   
 

### 00:04:06

   
**Renan Santos:** boa. É, eu ia comentar, cara, que assim, vulnerabilidade, cara, a gente não deveria mirar sempre no zero, tá? Porque senão você vai ficar todo dia olhando o sistema toda hora, toda hora atualizando ess coisa. Acho que dá para ter uma sempre uma redução, uma taxa baixa assim, tal. Eh, eu, cara, não me preocuparia com agora. Tipo, não atualizo o Cotlin ainda. Depois que a gente tiver uma nova incidência de dependa da bot em relação à versão, talvez o detect a versão que precisa lá, tá? Mas pr pra gente não a gente não deveria ter levar tanto tempo para fazer esses updates, sabe? Aí não sei, o Renato pode confirmar ali que a visão dele também, mas não nem sempre a gente vai conseguir, cara, ter o sistema zerado de vulnerabilidade, tá? Porque é o que eu falei, às vezes é uma vulnerabilidade nova, uma uma dependência que ainda não atualizou a versão para corrigir, você teria que ficar voltando versão. Se a gente tiver que ter esse trabalho sempre, sabe? É muito custoso assim, cara. Eh, não é não é o ideal, obviamente, né, ter vulnerabilidades, mas nesses casos em que fica mais travado, cara, eu deixaria assim, pularia para uma, deixaria para um segundo momento, sabe?  
   
 

### 00:05:09

   
**Gustavo Bertolino:** Foi essa abordagem. Aí o Renato questionou essa abordagem,  
**Renato Filippelli:** É, para mim são duas coisas,  
**Gustavo Bertolino:** entendeu?  
**Renato Filippelli:** uma atualizar a dependência e outra atualizar o dependa da bot para não fazer algum update.  
**Renan Santos:** Вот  
**Renato Filippelli:** Então eu separaria isso porque você tá mexendo na mesma PR em duas coisas, né, Gu?  
**Ronaldo Dias:** Yeah.  
**Gustavo Bertolino:** Atualmente eu tô mexendo só no dependa da bot para ele, tipo, não olhar essas eh atualizações minor  
**Renato Filippelli:** Não, mas eu pelo em uma atividade que eu vi lá,  
**Gustavo Bertolino:** também,  
**Renato Filippelli:** não sei se é essa PR, tinha bumpies e tinha alteração no depind da bote.  
**Gustavo Bertolino:** é que foi o que o Marcelinho fez, né? Eu fiz o merge lá e aí quebrou essa questão do da versão do Patlin,  
**Renan Santos:** Oh.  
**Gustavo Bertolino:** né, em relação ao ao detect. Aí eu fui ajustar para justamente o detect, o depend da bot ignorar essas essas atualizações do coton  
**Renan Santos:** Mas uma uma dúvida aí,  
**Gustavo Bertolino:** aí  
**Renan Santos:** você falou que a gente tá configurando de bot para ignorar a minor ou é uma minera que a gente tá ignorando?  
**Gustavo Bertolino:** para ignorar minus, porque aí eu eu vou ter que chumbar ele na versão dois, na versão que o detective funciona, né?  
   
 

### 00:06:15

   
**Renan Santos:** Não dá para fazer por ele, ele abre o PR automático, né? Aí funciona dessa forma ali, né? Pro backend. Não dá para só ignorar pontual, tipo, ó, essa vulnerabilidade eu vou ignorar agora  
**Gustavo Bertolino:** É, é uma coisa que eu tinha pensado também, a gente pode deixar ali,  
**Renan Santos:** porque  
**Gustavo Bertolino:** tipo, ele atualizando as versões, porém a gente ignora o  
**Renan Santos:** boa, vamos deixar pro pós dele,  
**Gustavo Bertolino:** PR.  
**Renan Santos:** vamos passar pelos outros ali, aí eu, enfim, a gente rediscutir melhor. M.  
**Renato Filippelli:** Sempre temos pós daily. Será que vale uma agenda de pós daily?  
**Renan Santos:** Cara,  
**Gustavo Bertolino:** Ja.  
**Renan Santos:** a gente a gente a gente chegou a aumentar o tempo da daily uma época lá para poder considerar esse espacinhos de pós daily, tá?  
**Gustavo Bertolino:** Você  
**Renan Santos:** em algum momento do time anterior.  
**Renato Filippelli:** talvez trabalhou um pouco mais aquec nesses temas, mas a gente vai conversando.  
**Vinicius Rodrigues:** Boa.  
**Gustavo Bertolino:** tá com  
**Vinicius Rodrigues:** Tô sem agora no momento.  
**Gustavo Bertolino:** alguma?  
**Vinicius Rodrigues:** Tô sem tesque. Eh, acho que ontem, durante a tarde, eu foquei mais ali nas agendas de teste.  
   
 

### 00:07:27

   
**Vinicius Rodrigues:** É, e agora a gente, não sei se tem posse dele, a gente pode eh discutir ali a divisão das tescas, tá? Que que nós conversamos ontem,  
**Renan Santos:** É, eu não queria ainda,  
**Vinicius Rodrigues:** não sei se Sim,  
**Renan Santos:** Vini. Tô querendo agora. Eh, mas dá para pensar pelas spikes,  
**Vinicius Rodrigues:** sim,  
**Renan Santos:** tá? O Gustavo deixou um comentário na doc lá já com uma parte doquisition ali.  
**Vinicius Rodrigues:** exato.  
**Renan Santos:** Eh, enfim, aí a gente vê ali o que que precisa entender ainda sobre esses spikes para poder direcionar  
**Vinicius Rodrigues:** Fechou.  
**Renan Santos:** melhor.  
**Gustavo Bertolino:** Você tem alguma aí,  
**Renato Filippelli:** Tem um.  
**Gustavo Bertolino:** Renato?  
**Renato Filippelli:** Acho que tá no outro board. Eu tô puxando o ajuste da lap do da data de inspiração.  
**Renan Santos:** Hum.  
**Renato Filippelli:** A princípio, somente a estrutura por  
**Renan Santos:** Ah, foi mal. Eh, Gus, tem o ali embaixo,  
**Renato Filippelli:** enquanto.  
**Renan Santos:** ó, tem um delivery orchestrator lá na esquerda lá, tá? No menu da esquerda. Dois itens para baixo do teu sem o dois. Esse, esse é o que tem todos juntos,  
   
 

### 00:08:23

   
**Gustavo Bertolino:** Ah, boa.  
**Renan Santos:** tá?  
**Renato Filippelli:** Aí, qual que é a ideia? Ah, a gente vai criar na low application um campo no label e se tiver preenchido, a ideia a gente ter um Chrome job na LAP para esperar propostas. Então, se a BU preencher esse campo, vai ter um job diário que vai rodar na Low Application e vai mudar para de on para Discared. Tem mais duas atividades além dessa aí que é uma criar os árvoros, né, com essa informação, atualizar os avos e a outra criar o Chrome Job de  
**Mateus Alcova:** Угу.  
**Renato Filippelli:** fato.  
**Gustavo Bertolino:** Aonde que vai morar o Chron Job  
**Renato Filippelli:** L application.  
**Gustavo Bertolino:** aí em L application para servir para qualquer BU. Então,  
**Renato Filippelli:** Sì.  
**Gustavo Bertolino:** tá.  
**Mateus Alcova:** Boa, galera. Eh, bom, eu fiz todas as dots que eu achei essencial, tá, pessoal?  
**Gustavo Bertolino:** Ма  
**Mateus Alcova:** E preparei mais o projeto para usar a gente de e tal, né? Para não consumir muitos tokens de vocês, vocês foram usar lá. E tá em convie.  
**Vinicius Rodrigues:** O  
**Mateus Alcova:** Coloquei lá no Citas Dev também todo como funciona o processo de onboard ali do Widget, né?  
   
 

### 00:09:52

   
**Mateus Alcova:** que basicamente com script você consegue criar todo um todo o widget novo, pronto pro deploy ali e tudo mais. E fiz isso também pro web, tá? Aí o web tá em PR agora se vocês puderem ver.  
**Renan Santos:** M.  
**Mateus Alcova:** E aí eu puxei essa tesca agora. Basicamente é uma tesca muito rápida. É eh preciso colocar um script de code owner eh nos widgats, né? A ideia é que cada time ali fica responsável pelo seu widgate, né, na hora da PR. Aí isso deixa automático. Eh, e eu acho que é isso para também evitar ficar mandando para vocês, né? Para aprovação, né? Aí, principalmente para Mario, eu acho. M.  
**Gustavo Bertolino:** Eh, se quiser comentar,  
**Mariana Munari Sampaio:** Eh,  
**Gustavo Bertolino:** vai  
**Mariana Munari Sampaio:** ontem o Mateus me passou um overview dos projetos, né, principalmente do CJ Web. E aí eu comecei a puxar as tarefas também que ele tinha listado, né? E aí eu peguei essa do remover quality gate. Eu já finalizei, tô finalizando a abertura do PR, tá passando no da pipeline.  
   
 

### 00:11:15

   
**Mariana Munari Sampaio:** E em paralelo também eu tô tentando rodar o projeto lá o do CJ, que ele me passou também. tá dando alguns probleminhas, alguns erros, que eu não tô conseguindo entrar na tela de arta, mas eh como é um projeto importante para quando ele tiver de férias, aí se eu precisar entrar, eu tô tentando entender um pouco mais ele também enquanto eu faço as outras tarefas.  
**Gustavo Bertolino:** Tem mais alguma coisa aí? Bom, entendo que não. Se tiverem posse dele.  
**Ronaldo Dias:** Pô, galera, na verdade, eh, queria ver com vocês,  
**Gustavo Bertolino:** Eh  
**Ronaldo Dias:** eu puxei a trad lá no, no canal de components sugerindo pro Maçã se a gente não deveria ligar em produção para um público pequeno, já deixar alguma coisa eh rodando fora do teste Family Friends no período da tarde. É, pelo que eu entendi ali da resposta dele, acho que topou. Eu acho que aí só seria importante a gente se organizar os tamis de prontidão ali para poder acompanhar se a gente fizer esse movimento, tá? Eh, sei lá, a gente não vai ter o mesmo nível de detalhe de informação do teste que a gente tava fazendo interno aqui, mas dá para ver log, ver se algum ele estourou, ver quantos usuários avançaram. Eu acho que era legal a gente tá atento nisso.  
   
 

### 00:13:02

   
**Ronaldo Dias:** Eh, eu queria ver com vocês como que faria sentido a gente se organizar para esse acompanhamento, se abre sala, se a gente vai a, se vocês vem alguma restrição da gente  
**Mateus Alcova:** Так.  
**Ronaldo Dias:** ligar.  
**Renan Santos:** Eh, acho que do nosso lado aqui não tem restrição. A princípio, a gente não tem nenhum ajuste pendente, nada pendente ali para seguir, mas tem comunicação ainda não tá 100% pronta, tá? A regra de comunicação lá. Eh, o Aurélio tava abrindo um PR hoje, acho que ele já abriu, na verdade, se ele emergiou, tá? Que tava mandando o valor máximo que acho que é a única coisa que faltava ali de informação, tá? Eh, sem aquele valor, tá chegando, tá chegando a mensagem pro cliente com o zero, né? Pá, você tem um crédito de zero, tu acreditas.  
**Ronaldo Dias:** Ja.  
**Renan Santos:** Aí tem que só testar se esse valor máximo vai funcionar o campo ali, a integração para chegar ao valor correto. Eh, e aí as outras comunicações eu não vi que as lints a gente teve, até porque acho que a gente não chegou com nenhum ID muito longe depois que ela montou lá. Aí eu sugiro a gente fazer um um mais um teste com LT, talvez que a gente sabe que vai passar ali como fazer ele chegar até o final, só para ver se tá redondinho mesmo essa questão da comunicação, todos os pontos que a gente precisa, sabe?  
   
 

### 00:14:12

   
**Ronaldo Dias:** Boa. Eu achei estranho porque eu não recebi comunicação nenhuma. Eu não recebi essa com zero. A outra  
**Renan Santos:** O o Gustavo é o Gustavo ontem recebeu no teste lá, cara. Um deles falou porque eles,  
**Ronaldo Dias:** filtrou.  
**Renan Santos:** eu só sei que ele recebeu porque um deles falou desse valor zero que recebeu uma mensagem lá agora não sei foi Silvio,  
**Vinicius Rodrigues:** E o Silvio.  
**Renan Santos:** né? Foi o Gustavo. Silvio falou aí. Eu inclusive é um bom ponto, tá? Não tenho certeza se o Gustavo recebeu essas comunicações. Tem que ver. Ele deveria  
**Ronaldo Dias:** É porque mas o meu contato é meio bagunçado.  
**Renan Santos:** receber  
**Ronaldo Dias:** Eh, então não é tanto parâmetro.  
**Renan Santos:** boa. É,  
**Ronaldo Dias:** Meu contato  
**Renan Santos:** a gente pode ter um problema de entrega, isso acontece, tá? WhatsApp lá, tipo, de não não deixar você enviar uma mensagem pro cliente mesmo,  
**Ronaldo Dias:** é  
**Renan Santos:** mas não deveria, ainda mais que não tá retestando várias vezes, né? Não sei se ele pega como spam ver alguma coisa assim.  
**Ronaldo Dias:** até as travas de 24 horas de mensagem.  
**Renan Santos:** Eh,  
**Ronaldo Dias:** Tem uma  
**Renan Santos:** isso tem umas regrinhas lá do de WhatsApp, então,  
   
 

### 00:15:01

   
**Ronaldo Dias:** série  
**Renan Santos:** mas o e-mail pelo menos não teria não deveria ter esse problema, sabe? E acho que a gente manda WhatsApp. Ah, pior que não sei, cara.  
**Ronaldo Dias:** não que WhatsApp,  
**Renan Santos:** Na esteira atual a gente manda WhatsApp e e-mail,  
**Ronaldo Dias:** só WhatsApp.  
**Renan Santos:** aliás, WhatsApp. É, então,  
**Ronaldo Dias:** A gente tá mandando seu WhatsApp  
**Renan Santos:** boa.  
**Ronaldo Dias:** agora.  
**Renan Santos:** E acho que isso é a ideia mesmo para nova arquitetura, será? Ou a gente só fez porque começou por  
**Ronaldo Dias:** Meil e-mail acho que talvez começou por,  
**Renan Santos:** ele.  
**Ronaldo Dias:** mas e-mail tem bem menos força hoje em dia, né? É mais barato.  
**Renan Santos:** Não,  
**Ronaldo Dias:** É muito,  
**Renan Santos:** beleza.  
**Ronaldo Dias:** é muito barato mandar um e-mail. WhatsApp já é mais caro, uns 50 centavos por mensagem,  
**Renan Santos:** Beleza.  
**Ronaldo Dias:** dependendo do tipo de mensagem, né?  
**Renan Santos:** Boa. Aí eu aí eu não sei se eu acho que não enviar comunicação não é blocker.  
**Ronaldo Dias:** É  
**Renan Santos:** Dá para conviver com isso, mas enviar comunicação errada é blocker.  
**Ronaldo Dias:** bloc.  
**Renan Santos:** Colocar lá que tem créditos é alguma coisa deção quebrada aí.  
   
 

### 00:15:44

   
**Ronaldo Dias:** É aí é aí é ruim. Boa.  
**Renan Santos:** Por isso que eu faria achar mais um teste daí ou não?  
**Ronaldo Dias:** Então,  
**Renan Santos:** Não sei se você tem disponibilidade para fazer, mas fora isso não tem nenhum problema. poderia  
**Ronaldo Dias:** tem eh vamos só esperar então o os a  
**Renan Santos:** ser.  
**Ronaldo Dias:** subida do do Aurélio e aí eu já priorizo esse teste aí se ele conseguir  
**Renan Santos:** Deixa eu confirmar que esse  
**Mateus Alcova:** Boa. E aí, Ronaldo,  
**Ronaldo Dias:** subir.  
**Renan Santos:** jogo  
**Mateus Alcova:** como eu saio de férias amanhã, cara? Eu fico de prontidão aí, qualquer problema. Ah, hoje durante o dia,  
**Ronaldo Dias:** Boa.  
**Renan Santos:** a gente vai a gente vai ligar e desligar,  
**Mateus Alcova:** todo tranquilo.  
**Renan Santos:** Mat. Não vamos deixar não, cara. eh ligar,  
**Mateus Alcova:** Ah,  
**Renan Santos:** passar uns links,  
**Mateus Alcova:** tá.  
**Renan Santos:** desligar  
**Ronaldo Dias:** É,  
**Mateus Alcova:** Ah, tá.  
**Ronaldo Dias:** é,  
**Mateus Alcova:** Entendi.  
**Ronaldo Dias:** mas é legal ter alguém para poder fazer essa análise do do que foi aí,  
**Mateus Alcova:** Que que eu que que eu fiquei sabendo?  
**Ronaldo Dias:** não? E acho que defina bem essa sua prontidão.  
   
 

### 00:16:33

   
**Ronaldo Dias:** A prontidão é hoje, né? Amanhã você tá de folga,  
**Mateus Alcova:** É exato.  
**Ronaldo Dias:** pelo amor de Deus.  
**Mateus Alcova:** Muito bom.  
**Ronaldo Dias:** Aí,  
**Vinicius Rodrigues:** Ja.  
**Ronaldo Dias:** curta as férias. Se você tá fazendo  
**Mateus Alcova:** Não ficou sabendo. Essa frase é a melhor, cara. Não tem como.  
**Ronaldo Dias:** errado.  
**Renato Filippelli:** Como que a gente vai acompanhar? A gente vai ter o em alguma ferramenta de comunicação, né? o acompanhamento do dos steps do fronte ali.  
**Renan Santos:** Cara, acompanhamento é nosso do assim,  
**Ronaldo Dias:** É,  
**Renan Santos:** analíticos conseguem acompanhar, mas se eu não me engano eles não acompanham em tempo real, tá? O deles é de, não sei se é menos um, mais um, como é que a gente fala lá,  
**Ronaldo Dias:** não é,  
**Renan Santos:** mas é,  
**Ronaldo Dias:** é, dá para ver pelos eventos da Lap é em horas, tá? Eu acho que é horas,  
**Renan Santos:** né?  
**Ronaldo Dias:** é alguns que é 15 minutos, eu não tenho certeza.  
**Renan Santos:** Mas tem um dash de analíticas que eles conseguem acompanhar e quase em tempo real ali  
**Ronaldo Dias:** Putz,  
**Renan Santos:** ou  
**Ronaldo Dias:** aí eu não sei se eu se se ele já tá com nesse nível de estrutura de dash.  
   
 

### 00:17:27

   
**Ronaldo Dias:** Pronto, tá. Eh, a gente aqui consegue,  
**Renan Santos:** é porque auto isso é eu  
**Ronaldo Dias:** a gente consegue montar as cleres aqui e fazer acontecer a  
**Renan Santos:** ia me direcionar para isso, tá?  
**Ronaldo Dias:** magia.  
**Renan Santos:** O acompanhamento é nosso aqui. A gente tem que ter um dashbro, a gente tem que ter um uma sequência de logs ali que a gente sabe que tem que acontecer para se organizar, tá? Aí, Renato, e time, vocês acharem que precisaria talvez criar uma tesque aí para alguém montar isso, porque eu imagino que não tem,  
**Renato Filippelli:** Exato.  
**Renan Santos:** tá?  
**Renato Filippelli:** Aqui eu vou compartilhar uma visão que a gente tem com base em cima dos steps da low application, tá? Pro novo consignado. Então, cada etapa eh a gente consegue ter no período através de logs, o que que aconteceu, se foi aprovado, se for rejeitado. Eu entendo que isso poderia ficar num dash do da Laprado por produto e a gente conseguir evoluir isso a quando a gente for implementando novos produtos. Então,  
**Mateus Alcova:** M.  
**Renato Filippelli:** eu acho que vale a pena a gente priorizar eh quanto antes, porque cada vez que a gente for abrindo para mais clientes, vai ficar mais difícil a gente acompanhar logos, né?  
   
 

### 00:18:31

   
**Renato Filippelli:** não vai ficar numa forma linear,  
**Mateus Alcova:** Exato. Yeah.  
**Renato Filippelli:** talvez com base nesse do consignado trabalhador trabalhador e a gente consiga puxar  
**Renan Santos:** Eu  
**Renato Filippelli:** alguém de lá para dar um overview pra gente de como fizeram. Eh, vale a pena. Não sei o que vocês acham. Eu tô só focando aqui, tá, gente? Desculpa. Só nessa parte aqui, ó.  
**Renan Santos:** acho bem válido, tá, cara? Eh, só que aí a gente tem os big numbers, né? A gente sabe quem passou, quantos passaram. Se eu precisar eh se eu precisar identificar um caso específico, sabe? Tipo, ah, sei lá, tem muito lead que tá na etapa e pouco que avançou. Eu queria quiser olhar para esses lead que estão num etapa específica, o por que eles pararam, se teve erro ou não teve erro. Acho que esse que é o acompanhamento principalmente nesse início, tá? Que é possivelmente, a gente testou várias vezes, possivelmente vai ter algum erro, algum erro que a gente não pegou, tá? E acho que esse é o ponto assim, tipo, é legal ter o total pra gente ver até onde quantos avançaram, mas era bom já ter mais ou menos um caminho para para pegar por lead.  
   
 

### 00:19:36

   
**Renan Santos:** Se tiver um filtro de lápis, é, acho que perguntar se tiver um filtro de lápis,  
**Renato Filippelli:** Да.  
**Renan Santos:** pode ser aí se tiver, enfim, mas a gente ter isso mais à mão,  
**Mateus Alcova:** É,  
**Renan Santos:** tá? Para não precisar ficar montando na hora alguma coisa assim.  
**Mateus Alcova:** eu e pessoal, eu coloquei em logs também do que do step que é retornado por front, eu coloquei log com a lap, entendeu? Aí fica fácil no datadog você vir e filtrar aí.  
**Renan Santos:** E uma outra dúvida pro Front Mat, como é que tá a configuração do datadog lá de percentual de gravação geral e gravação de  
**Mateus Alcova:** Cara, tá 70,  
**Renan Santos:** tela?  
**Mateus Alcova:** acho que é o padrão, acreditas, tá? Eles pediram 70%. Eh, dá para aumentar também nesse começo, acho  
**Renan Santos:** É, eu pensei em deixar 100,  
**Mateus Alcova:** que  
**Renan Santos:** cara, e com gravação de tela, tá? Eh, 100% gravação de tela. Não sei, Ronaldo,  
**Mateus Alcova:** sim.  
**Renan Santos:** se a gente tem algum problema com isso em relação a custo lá, mas sei lá, a gente vai passar 20, 30,  
   
 

### 00:20:24

   
**Ronaldo Dias:** o nosso volume,  
**Renan Santos:** 40 L,  
**Ronaldo Dias:** nosso volume vai ser pequeno, né?  
**Renan Santos:** mas daí aí já deixa meio preparado, né? Tipo, liga, deixa 100% pra gente acompanhar aqui e e disse lá, qualquer coisa a gente retorna, tomar chavinha, alguma coisa ali, volta pro pro antigo. Mas eu deixaria 100% até a próxima semana, cara. Da gente desliga depois quando formar mais o  
**Mateus Alcova:** Uhum. Beleza.  
**Renan Santos:** Lid.  
**Mateus Alcova:** Nos dois, né? Eh, no Widgish e no web, né?  
**Renan Santos:** É,  
**Mateus Alcova:** Ah, o tá.  
**Renan Santos:** exato.  
**Mateus Alcova:** OG é, desculpa, ele é outra coisa. É isso,  
**Renan Santos:** O o web gravando,  
**Mateus Alcova:** não tem dat.  
**Renan Santos:** ele pega tudo, né?  
**Ronaldo Dias:** Só no pota no leform,  
**Mateus Alcova:** Aham.  
**Ronaldo Dias:** gente. A parte do lado,  
**Renan Santos:** Ah, não, não é, não precisa.  
**Ronaldo Dias:** o volume é muito grande. Estouramos o rolê.  
**Renato Filippelli:** Boa. Aqui só trazendo exemplo, né, os steps que a gente vai ter, né, daquele desse mapeamento.  
   
 

### 00:21:10

   
**Mateus Alcova:** M.  
**Renato Filippelli:** Então, basicamente, ele traz o que que tá acontecendo para cada um. Então, acho que é uma boa abordagem paraa gente ter uma visão. Mas isso aqui é bem técnico. O pessoal tem a parte de analytics, um funil bem legal na parte de benefícios. Eu não sei quem toma conta. Talvez vha a pena trocar uma ideia com a Malu, que é de produto, que ela consegue dar umas visões ali que o pessoal precisou criar e até evolução como foi um produto novo,  
**Ronaldo Dias:** А  
**Renato Filippelli:** né? Tem uns inses legais pra gente conversar aí.  
**Renan Santos:** Malu, Malu é Maria,  
**Renato Filippelli:** Eu sugestão.  
**Renan Santos:** né, cara? Desculpa.  
**Renato Filippelli:** Oi.  
**Renan Santos:** Malu é Maria Lua, alguma  
**Renato Filippelli:** Ah, mano,  
**Renan Santos:** coisa.  
**Renato Filippelli:** nunca sei.  
**Ronaldo Dias:** É ser vilano o sobrenome dela.  
**Renato Filippelli:** É,  
**Ronaldo Dias:** Coisa  
**Renato Filippelli:** é Malu Cervelando,  
**Renan Santos:** E Maria Luía.  
**Ronaldo Dias:** assim.  
**Renato Filippelli:** é Maria Luía.  
**Renan Santos:** Tá beleza. Vou ver a  
**Tatiana Nogueira:** com Z.  
**Renato Filippelli:** E aí eu sugiro a gente separar mesmo,  
   
 

### 00:22:02

   
**Renan Santos:** ver.  
**Renato Filippelli:** tipo dividir para conquistar, né? uma galera fica olhando eh nessa parte de de produção e a outra puxa as demandas que a gente refinou. Essa ideia, né?  
**Gustavo Bertolino:** É, a gente fez uma quebra ontem de demandas ali mais de evolução e a gente eh iria pontuar hoje no refinamento,  
**Renan Santos:** Ah, no pior dos casos, a gente red o refinamento,  
**Gustavo Bertolino:** né?  
**Renan Santos:** cara, sem problema, a gente faz ele amanhã. Eh, acho que eu fazendo é mais importante testar isso hoje, tá? Eh, nem só por a gente pegar erros e corrigir erros, tá? Mas mais para para pública mesmo, sabe? Mostrar para para outras áreas que a gente, ó, testamos, fizemos um aqui, já tem clientes novos passando pela estrutura. Acho que para não ficar nessa pegada de quando que vai,  
**Ronaldo Dias:** Já pensou se a gente assina o contrato? Olha muito,  
**Renan Santos:** imagina.  
**Ronaldo Dias:** hein?  
**Renan Santos:** É bom.  
**Ronaldo Dias:** Nossa.  
**Renan Santos:** Nunca é impossível, né,  
**Ronaldo Dias:** Ah,  
**Renan Santos:** cara?  
**Ronaldo Dias:** deixa eu sonhar, mano. Deixa eu sonhar,  
**Renan Santos:** Exato. Não, não é impossível.  
   
 

### 00:23:09

   
**Ronaldo Dias:** hein?  
**Renan Santos:** Beleza. Então eu vou Bom, vamos decidir já, cara. Vocês acham que então a gente usa esse horário do do refinamento ali e antes dele, né, que era das ou a partir das 15 ali, por exemplo, para já fazer isso. E aí a gente faz isso focado, então, tá? A gente pega ali um horário e faz esse teste de pra live ali, tá? Primeiro teste com o Ronaldo ali, ponto a ponto de novo para ver se tá tudo certinho, comunicação tá OK, não tem problema. Em em sequência ligar o a flag. A flag, ah, desculpa, cara, tem outro ajuste, não é só flag, tá?  
**Ronaldo Dias:** motores, né?  
**Renan Santos:** motores tem que combinar com o círculo. Eu falei com ele ontem, ele falou que é relativamente rápido, só que eu nunca sei esse relativamente deles ali, eles nunca, ah, uma hora faz, eh, eu não sei se vai levar uma hora mesmo, sabe? Então é bom já combinar com eles, porque a gente tem que fazer as duas coisas, tá? Tem que testar o teu lead, tem que estar com a regra de CPF ainda para testar o teu. E se a gente conseguir testar antes das 15, acho que até melhor.  
   
 

### 00:24:10

   
**Renan Santos:** Eh, e aí fazer zerar a flag para ele arrumar a regra lá e depois subir a flag um percentual muito baixo. É um caminho ali pra gente conseguir liberar. Eu eu já posso mandar mensagem para ele aqui. Aí eu t falar, Renato, se você quiser puxar essa alteração do dashboard ali, puxa a tesque se quiser ali para ter no no board, mas para fazer essa duplicação do dashboard, né, pra gente ter o acompanhamento.  
**Vinicius Rodrigues:** Угу.  
**Renan Santos:** E o e o mat puxa ali a alteração do front lá, que acho que é mais tranquilo, né, de percentual. Isso já daria para fazer agora que não tem muita gente ali no daria para até para testar o do Mateus ali, o teste do Ronaldo, a gente já consegue ver se a gravação vai pro data do dá para ver a gravação  
**Gustavo Bertolino:** O,  
**Renan Santos:** certinho.  
**Gustavo Bertolino:** a regra de motores não entendi muito bem. É mudar a regra para que não pegue os CPFs fixos lá.  
**Renan Santos:** É voltar à regra original em vez de pegar CPF fixo, pegar aquela regra que a gente estipulou.  
**Gustavo Bertolino:** Entendi.  
**Renan Santos:** motores. É  
**Gustavo Bertolino:** M.  
**Renan Santos:** isso.  
   
 

### 00:25:07

   
**Vinicius Rodrigues:** para agora. Eh, então, se eu entendi o o Renato puxa o dashboard, né?  
**Renan Santos:** Pode ser. Não sei. Se se decidir se se alguém quiser puxar  
**Vinicius Rodrigues:** Não é, eu ia perguntar sobre a spike do Acquisition.  
**Renan Santos:** também.  
**Vinicius Rodrigues:** Tá com alguém? Não encontrei. É que tem uma spike que que o Gu criou há um tempo, né? Mas ela ela era mais geral da ideia antiga de de definir quem  
**Gustavo Bertolino:** É, acho que são duas,  
**Vinicius Rodrigues:** vai ou quem não vai pro  
**Gustavo Bertolino:** é, são duas coisas.  
**Vinicius Rodrigues:** refluxo.  
**Gustavo Bertolino:** entender sequisition tem de fato a chave forte ali dentro do contexto do lead no core e eu entendo que não, pelo que eu até coloquei lá no comentário. E a questão de qual o ponto que vai ser a retomada de fato.  
**Vinicius Rodrigues:** Exato.  
**Gustavo Bertolino:** Aí eu eu puxei, eu puxaria, eu eu tinha puxado essa de ver qual é o ponto de retomada ali. M.  
**Vinicius Rodrigues:** Tá.  
**Renan Santos:** Era  
**Vinicius Rodrigues:** Então não tem spike mais, né? Cas duas, as duas spikes eram essas, né?  
**Renan Santos:** uma para ver a questão de aquisition, outra para entender em que ponto ali, o que como é que a gente faria o em que ponto a gente faria o ouviria o evento para avançada, que ponto do código lá, se vai ser na no naum na na parte de application já geração da application,  
   
 

### 00:26:13

   
**Renato Filippelli:** Так.  
**Vinicius Rodrigues:** E  
**Renan Santos:** se vai ser ainda na PQ, em qual etapa a gente conseguiria retomar o lead, tá?  
**Vinicius Rodrigues:** que essa é a spike que o Gu  
**Renan Santos:** Isso é que ele comentou.  
**Vinicius Rodrigues:** comentou.  
**Renan Santos:** E a segunda era doquisition.  
**Gustavo Bertolino:** Isso não,  
**Renan Santos:** Ah, o já pegou as duas.  
**Gustavo Bertolino:** eu peguei. Só de retomada, eu tava olhando só em que ponto que ele faria a retomada de fato. Agora de Aquisition, eu fiz lá o comentário aproveitando que eu já tinha de conhecimento ali.  
**Vinicius Rodrigues:** Aham. É, até que exist olhei e é aquilo mesmo, tá? Não é chave forte. Eh, eu só ia olhar como que como que o sistema hoje lida com isso, né? Eh, de alguma forma ele se vira quando porque na no processo de criação da application ele só tem um acquisition em mãos. O lead já foi criado, só que só tem um acquisition. como que ele como que ele mapeia pro pro lead correto, né, para alimentar a application. Então eu posso ver esse esse esse ponto extra aí, tá? Eh, a gente já confirmou ali, então, que não é chave forte, mas eu eu faço os próximos passos aqui.  
   
 

### 00:27:16

   
**Gustavo Bertolino:** Tá bom, beleza. Eu eh bom, eu vou então eu fico aqui disponível para acompanhar Prod e aí paralelo vou fazendo o o finalizo ali os ajustes do DEPEN da Rod. É essa essa divisão que vocês entendem aí. Aí o Renato ficaria no dash, né?  
**Renato Filippelli:** Sì.  
**Gustavo Bertolino:** Se for essa divisão, estamos estamos  
**Renan Santos:** É, eu só ia eh,  
**Gustavo Bertolino:** alinhados.  
**Renan Santos:** talvez, talvez, talvez não pegar ainda a spike, Vini, Mas fazer esse teste com o Ronaldo ali, acompanhar junto com o Ronaldo o teste, eh, só para confirmar se tá tudo certo, comunicação e que era uma história que você já fechou, tá? Que era de acompanhamento de testes ali, mas acho que seria legal acompanhar esse último teste com o Ronaldo ali primeiro para a gente confirmar que tá certinho. Os estatus tá chegando até contrato, aí o Ronaldo consegue ver a comunicação se tá chegando, se a gente conseguir incluir as min também para ela já eh avaliar ali.  
**Ronaldo Dias:** Eu  
**Renan Santos:** Acho que seria legal antes de olhar para esse outro tema, tá? Só vai se tá em produção,  
**Vinicius Rodrigues:** E esse teste com Ronaldo é que horas?  
**Renan Santos:** L. Não, não tá marcado.  
**Vinicius Rodrigues:** Ah,  
   
 

### 00:28:33

   
**Renan Santos:** Seria puxar ali com ele.  
**Vinicius Rodrigues:** não tá marcado, não. É o de três, né? Ah,  
**Ronaldo Dias:** acho que é,  
**Vinicius Rodrigues:** tá.  
**Renan Santos:** É,  
**Ronaldo Dias:** eu acho que dá para só confirmar se subiu a mudança do Aurélio. Se subiu, a gente já poderia testar. Acho que tem a questão da gravação, né?  
**Renan Santos:** já subiu.  
**Ronaldo Dias:** E a gravação e a do Aurélio já subiu a do Aurélio. Legal.  
**Renan Santos:** Ador já.  
**Ronaldo Dias:** Aí tem outro ponto que dá para testar também. Não interfere o nosso teste de produção, mas o não acho que foi o David. David corrigiu aquele erro que tava dando no OTP de telefone, né? Então já dá para validar isso aí também.  
**Mateus Alcova:** Na verdade, aquele comportamento mega estranho, né?  
**Ronaldo Dias:** É, então daria para testar esses dois e seguir.  
**Vinicius Rodrigues:** Fechou. Então aí eu assim que você quiser, Ronaldo, você me procura a gente testa.  
**Ronaldo Dias:** Então acho que é só, nesse caso, é só o Mate habilitar. Se o Mate conseguir habilitar aí rapidão para nós. Eu não sei o quanto é difícil não aumentar de 70 para 100 ali o dat  
   
 

### 00:29:29

   
**Mateus Alcova:** Ah, oh,  
**Ronaldo Dias:** doc.  
**Mateus Alcova:** tá. Posso fazer agora aqui?  
**Ronaldo Dias:** Aí eu já testo. E a Tati tá com a Ah,  
**Tatiana Nogueira:** Já volto.  
**Ronaldo Dias:** sabe que eu falei para falar?  
**Tatiana Nogueira:** Pera aí.  
**Ronaldo Dias:** Ela saiu.  
**Vinicius Rodrigues:** sobre a PQ. Tragou. Eu tô olhando aqui e tá o comportamento tá estranho porque o esperado é que batesse no end point crivel WSDL, que é o que onde tá configurado os mocos, mas por algum motivo tá batendo em outro end point e por isso tá sendo rejeitado. Aí eu já procurei o Silvio aqui, ele disse que vai dar uma olhadinha também.  
**Gustavo Bertolino:** Ja.  
**Vinicius Rodrigues:** Achou um pouco estranho que potencialmente pode estar batendo em outra coisa, talvez até executando a política mesmo, tá? por isso que tá trazendo esse esse rejeitado. E eu vi também que o retorno tá muito grande, ou seja, a tem informações lá que a gente não configurou no mock, então só reforça que realmente tá batendo em outro lugar,  
**Gustavo Bertolino:** Pode crer.  
**Vinicius Rodrigues:** beleza?  
**Tatiana Nogueira:** Eu só ia perguntar, hoje é o último dia do Mateus, né? Tá tudo certo, Mateus, tem algum ponto que precisa fazer passagem de bastão?  
   
 

### 00:30:45

   
**Tatiana Nogueira:** Так.  
**Mateus Alcova:** Tá tudo certo. Eu criei as as docos, passei contexto para Mari também, a gente tá se conversando e a não peguei tarefas que eu vou acabar tipo amanhã, sabe? Super OK. Acho que é isso.  
**Tatiana Nogueira:** Então, boas férias. M.  
**Mateus Alcova:** Obrigado, P.  
**Ronaldo Dias:** É até o legal do teste também hoje é que se a gente pegar alguma coisa a gente ainda consegue contar com o reforço do mate aí se precisar de alguma emergência aí d para Mas acho que a gente testou bastante gente que vai  
**Mateus Alcova:** О.  
**Gustavo Bertolino:** Ô Vin, sobre o MOC, em que momento que é feito o chaveamento pro MOC ou para de fato uma execução, uma integração com com cri É em 10.  
**Vinicius Rodrigues:** Tô tô mutado. A gente não, essa polícia que não é executada via 10, tá? É via o legado aí c experience.  
**Gustavo Bertolino:** É  
**Vinicius Rodrigues:** Eles, se eu não me engano, eles tem uma fiture flag,  
**Gustavo Bertolino:** credence.  
**Vinicius Rodrigues:** cara. Tem uma tem uma flag ali que decide para qual caminho tomar. Então eles querem experience,  
**Gustavo Bertolino:** Eles credence.  
**Vinicius Rodrigues:** eles crivam, na verdade.  
   
 

### 00:31:52

   
**Vinicius Rodrigues:** Eh, então é só esperar o Silvio mesmo para entender se se foi pedido, se foi a pedido de alguém aí essa essa  
**Gustavo Bertolino:** Entendi.  
**Vinicius Rodrigues:** alteração.  
**Gustavo Bertolino:** Então não é nem no nível do prox ali, o credence é no nível do do crio já.  
**Vinicius Rodrigues:** Isso já dentro do cri já é já é é do criou pra  
**Gustavo Bertolino:** Ah, tá, entendi.  
**Vinicius Rodrigues:** frente.  
**Gustavo Bertolino:** Boa. Obrigado aí pela  
**Vinicius Rodrigues:** Nada. Yeah.  
**Gustavo Bertolino:** contexão.  
**Tatiana Nogueira:** Fechamos, exploramos time box.  
**Gustavo Bertolino:** Boa. Bom, beleza, pessoal.  
**Renan Santos:** É, aqui a gente pode seguir com teste na na agenda daily aqui, tá? Do Ronaldo ali. É agora, né, Ronaldo? Consegue boa.  
**Gustavo Bertolino:** É, aí entend entendi que eles fazendo,  
**Renan Santos:** Eu acho que  
**Gustavo Bertolino:** conseguindo fazer o teste, a gente avisa o Silvio lá para para mudar a regra,  
**Renan Santos:** é, eu já vou avisar o Silv, na verdade,  
**Gustavo Bertolino:** certo?  
**Renan Santos:** que a gente vai testar à tarde para eles já ficarem espertos ali com horário para poder mudar a regra. Eh, mas aí eu vou falar para eles esperar um OK nosso antes de mudar, né?  
   
 

### 00:32:55

   
**Renan Santos:** Pra gente esperar finalizar o teste aqui. Finalizando o teste,  
**Gustavo Bertolino:** Sim.  
**Renan Santos:** eles já poderiam mudá-lo e a gente volta a flor.  
**Tatiana Nogueira:** Aí a gente liga para todo mundo hoje. Para todo mundo não, né? Procentual lá.  
**Renan Santos:** Isso é à tarde a gente ligaria para cliente final.  
**Tatiana Nogueira:** Tá bom.  
**Renan Santos:** Não precisa ser o percentual final lá,  
**Tatiana Nogueira:** Boa.  
**Renan Santos:** tá? Seria mais passar alguns leads ali pra gente acompanhar até onde vão,  
**Mateus Alcova:** M.  
**Renan Santos:** como é que tá acontecendo o  
**Tatiana Nogueira:** Combinado. Aí a gente põe lá no auto equity,  
**Renan Santos:** processo.  
**Tatiana Nogueira:** como é que é o nome do do releases lá do canal?  
**Ronaldo Dias:** Elias component  
**Tatiana Nogueira:** Não, mas o que você criou? Core components.  
**Renan Santos:** Core componentes relases.  
**Tatiana Nogueira:** Tá bom.  
**Ronaldo Dias:** Elizes.  
**Renan Santos:** Ah, tá. Acho que já dá para montar já o texto de release lá,  
**Tatiana Nogueira:** Tá. Vou fazer aqui.  
**Renan Santos:** né?  
**Ronaldo Dias:** É boa.  
**Tatiana Nogueira:** Daí eu compartilho com você.  
**Ronaldo Dias:** E Tati, eh tem a continuação agora às 11. Eu vou focar um pouco mais aqui, tá?  
   
 

### 00:33:39

   
**Tatiana Nogueira:** Eh, eu vou remarcar.  
**Ronaldo Dias:** Se eu você vai remarcar,  
**Tatiana Nogueira:** Acho que eu vou remarcar. Eu acho melhor,  
**Ronaldo Dias:** tá?  
**Tatiana Nogueira:** porque daí acho que tem até um tiu para você e você não deve ter conseguido fazer, mas daí você consegue participar só dos primeiros 10 minutos, 5 minutos, que daí a gente só se alinha lá e eu vou até já reduzir o tempo da reunião para 15 minutos e aí a gente só se organiza e eu remarco pra semana que vem.  
**Ronaldo Dias:** Tá? Então joga ela mais pro para perto do meio-dia ao invés de encurtar ela de início,  
**Tatiana Nogueira:** Bom,  
**Ronaldo Dias:** porque aí tem mais chance da gente ser terminado aqui.  
**Tatiana Nogueira:** beleza.  
**Ronaldo Dias:** Pode ser.  
**Tatiana Nogueira:** Coloquei 15 para meio-dia. Valeu,  
**Ronaldo Dias:** Beleza,  
**Tatiana Nogueira:** gente.  
**Gustavo Bertolino:** Valeu, pessoal. Bom  
**Tatiana Nogueira:** Eu vou ficar de, vocês vão fazer aqui o teste mesmo. Vou ficar de curiosa  
**Ronaldo Dias:** não vou ficar.  
**Renan Santos:** É, quem quiser sair vontade para focar,  
**Tatiana Nogueira:** aqui  
**Ronaldo Dias:** E e só e só para eu relembrar meu tio Du esqueci completamente que eu  
**Renan Santos:** tá?  
**Gustavo Bertolino:** trabalho.  
   
 

### 00:34:28

   
**Tatiana Nogueira:** do brainstorm.  
**Ronaldo Dias:** tinha que ter que que  
**Renan Santos:** Aí  
**Tatiana Nogueira:** Depois eu vejo aqui que eu não lembro de cabeça.  
**Ronaldo Dias:** é você levantou uma bola aí.  
**Tatiana Nogueira:** Preciso puxar. Eu pedi paraa Cláudio me ajudar.  
**Ronaldo Dias:** Será que eu  
**Tatiana Nogueira:** Ah,  
**Ronaldo Dias:** fiz?  
**Tatiana Nogueira:** eu também tinha esquecido. Deixa eu ver que que era.  
**Ronaldo Dias:** Espero que eu tenha  
**Tatiana Nogueira:** Mas podem ir fazendo aí já. Tá.  
**Ronaldo Dias:** feito.  
**Tatiana Nogueira:** Deixa eu achar aqui.  
**Ronaldo Dias:** A gente gravou a  
**Tatiana Nogueira:** Gravou.  
**Ronaldo Dias:** última.  
**Tatiana Nogueira:** Deixa eu ver aqui que que vamos ver. Nada é filha. Ó, mapear uso do MDM com time de dados.  
**Ronaldo Dias:** Tá, não lembro mesmo. Deixa eu botar  
**Tatiana Nogueira:** Mapear correções na política de residência.  
**Ronaldo Dias:** aí.  
**Tatiana Nogueira:** PET para garantir renda informada.  
**Renan Santos:** Ela  
**Tatiana Nogueira:** presumida. Depois a gente fala, é também acho engraçado que o Ronaldo que seu filho. Fala para ele.  
**Renan Santos:** tá ouvindo a gente.  
**Tatiana Nogueira:** Põe no ouvido, filha. Agora tá.  
**Renan Santos:** Oi.  
**Tatiana Nogueira:** Tá falando para você,  
   
 

### 00:35:52

   
**Mateus Alcova:** Oi,  
**Tatiana Nogueira:** filha. Ó,  
**Renan Santos:** Oi,  
**Tatiana Nogueira:** tô te dando tchau. Você não vai dar tchau para eles?  
**Mateus Alcova:** oi.  
**Ronaldo Dias:** Ja.  
**Tatiana Nogueira:** Tá séria?  
**Renan Santos:** tá sério.  
**Tatiana Nogueira:** Acordou agora. Ah\! Ah\!  
**Mateus Alcova:** Eita,  
**Tatiana Nogueira:** Tá dando papazinho.  
**Mateus Alcova:** boa, né?  
**Tatiana Nogueira:** Tá dando papazinho para eles.  
**Ronaldo Dias:** Mas eu acho que esse de ele deve ter se perdido nesse aqui. Mapear o que há de correção nas políticas de residência para ajustar. Mas eu não ajusto política.  
**Tatiana Nogueira:** É, então também eu acho que ele errou.  
**Ronaldo Dias:** É com motores.  
**Tatiana Nogueira:** Mas o do MDM acho que tinha.  
**Ronaldo Dias:** É o MDM. comigo  
**Tatiana Nogueira:** É, acho que era só isso do MDM. É isso aí.  
**Ronaldo Dias:** mesmo. É, galera, essa história de botar o menino para para brincar de programador, eu me lasquei porque eu tô todo dia agora tendo que subir aqui no fim do dia e fazer jogo no RPG Maker.  
**Tatiana Nogueira:** Ah, é? Cadê a foto?  
**Ronaldo Dias:** Não, ele não tá não tá trocado ainda.  
   
 

### 00:37:56

   
**Ronaldo Dias:** Ele entra meio-dia na escola,  
**Tatiana Nogueira:** Ah,  
**Ronaldo Dias:** mas ele tá fazendo,  
**Tatiana Nogueira:** tá.  
**Ronaldo Dias:** vim todo dia fazer joguinho com ele no RPG Maker.  
**Mateus Alcova:** Ah, muito bom.  
**Tatiana Nogueira:** Ele se empolgou.  
**Ronaldo Dias:** Mudou nada. Mudou nada,  
**Tatiana Nogueira:** Deixa eu ver.  
**Ronaldo Dias:** né? Ó o nosso joguinho.  
**Tatiana Nogueira:** Ah, que legal.  
**Ronaldo Dias:** E aqui que mudou? Tem um joginho.  
**Mateus Alcova:** Jok  
**Ronaldo Dias:** Ah,  
**Tatiana Nogueira:** Ah.  
**Ronaldo Dias:** ele falando com ele, né? E aqui que que tem de legal aqui que a gente fez? Dá para cair no buraco do esgoto, né? Sim. Aí é só apertar o botão aqui, né? Ó, esse botão aqui que a gente aperta, né, gente? Esse aqui, né? Aperta aí pra gente mostrar, ó. Ele roda lá na frente e p caiu aqui. Aí, que que dá para fazer aqui, Rique? E ele vai para cá e ele vai pra caverna. Ah, se a gente entrar aqui, vem parar nessa caverna, gente. Legal. na água ele não entra, né?  
**Vinicius Rodrigues:** Так.  
**Ronaldo Dias:** Ó, ele tá querendo que entrar na água.  
   
 

### 00:38:53

   
**Ronaldo Dias:** Entrar na água. Então você quer que ele anda na água na água.  
**Tatiana Nogueira:** Se colocar isso nas redes sociais vai fazer sucesso.  
**Ronaldo Dias:** Então tem isso. Só que eu deixei a fera um pouco aqui na minha mesa. Marquei bobeira. Tava entretido fazendo a animação do boneco cair no buraco. Meu meu pé tem um buraco, né? Eu fiz um buraco nele de ansiedade. Aí o Ricardo conseguiu destruir meu que pé. Agora eu vou ter que me render e comprar um que pé de novo.  
**Mateus Alcova:** M.  
**Tatiana Nogueira:** É, não dá muito certo. Так.  
**Ronaldo Dias:** Não deu muito certo não. Mas agora virou. Tô relembrando meus bons tempos quando eu era moleque que eu fazia jogo no RPG mak.  
**Vinicius Rodrigues:** Ele tá com quantos anos? Sonha é muito novinho.  
**Ronaldo Dias:** Vai fazer quatro. fazer 4 amanhã,  
**Vinicius Rodrigues:** É legal.  
**Ronaldo Dias:** mais especificamente. Falando nisso, gente, eh, eu devo me ausentar um pouquinho amanhã à tarde, porque tem a festinha na escola, aí tem que levar os trem lá, então, levar bolo, salgadinho, esses rolê tudo dia à  
**Mateus Alcova:** Boa. Eu mandei a PR aqui no Boa.  
   
 

### 00:40:01

   
**Ronaldo Dias:** tarde.  
**Mateus Alcova:** Eu mandei a PR no na cal aqui, tá? No chat do data doog.  
**Ronaldo Dias:** Ла.  
**Mateus Alcova:** Coloquei eh só em prod daí, tá? Stage pros nossos testes, pelo menos ninguém vai vai ser menos,  
**Renan Santos:** Boa.  
**Mateus Alcova:** tá?  
**Renan Santos:** Проважа  
**Mateus Alcova:** Beleza. M.  
**Renan Santos:** Marquei à tarde, então roubei o nome de uma agenda de cartões lá que é Go Live. Eh, eu ia perguntar só Tati, tem mais alguém que você acha que precisaria participar desse teste à tarde de produção? Acho que não precisa ser área de negócio ainda, mas eu coloquei o Lucas,  
**Tatiana Nogueira:** Não,  
**Renan Santos:** coloquei pessoal de motores,  
**Tatiana Nogueira:** para mim não. Acho que só você acha que é a Marina.  
**Renan Santos:** Lucas Sir,  
**Tatiana Nogueira:** A Marina já.  
**Renan Santos:** é, eu falei o Lucas,  
**Tatiana Nogueira:** Oi.  
**Renan Santos:** mas não é o Lucas de negócio, coloquei o Zé.  
**Tatiana Nogueira:** Tá bom. É legal que a gente vai ver no métrico. A Marina sempre traz pontos importantes. A prevola não sei se ela já tá de férias.  
**Renan Santos:** Ah, legal, legal.  
   
 

### 00:41:27

   
**Renan Santos:** Acho que ainda não. Acho que eu já  
**Tatiana Nogueira:** E a Yasmin para testar régua de  
**Renan Santos:** tô  
**Tatiana Nogueira:** comunicação. Ela já implantou toda a régua.  
**Renan Santos:** pronto.  
**Tatiana Nogueira:** Valeu.  
**Renan Santos:** Resmin. Se ela conseguisse agora, vou ver se ela consegue entrar agora para testar aqui com o vídeo do  
**Tatiana Nogueira:** Pode ser.  
**Renan Santos:** Ron.  
**Vinicius Rodrigues:** Só um só um pensamento aqui, tá? vai ter algum problema eh ter esses eventos aí que vão pro segment, os da régua, serem publicados mais de uma vez naquele caso de refluxo, porque vamos supor o lead entra na na esteira, vai publicar vários eventos, quando ele voltar esses eventos serão republicados, né? São os mesmos, se eu se eu entendo bem, né? A gente não criou específico para esteira  
**Renan Santos:** São os mesmos mesmos eventos.  
**Vinicius Rodrigues:** nova  
**Renan Santos:** Ele vai republicar o de AC só, né? Porque o Ah, não, vai replicar republicar os dois, né? PQ vai mandar evento e também.  
**Vinicius Rodrigues:** também. Também. Aham. No fim vai ser todos, né? Não sei quantos.  
   
 

### 00:42:31

   
**Vinicius Rodrigues:** Quantos  
**Renan Santos:** Eh, eu acho que não tem problema porque a LAPA é diferente,  
**Vinicius Rodrigues:** quantos  
**Renan Santos:** mas agora tô na dúvida se eles o a que identificador que eles se apegam, né? A gente vai passar Láp como identificador, né?  
**Vinicius Rodrigues:** a e a persones o que mais importa no fim no fim das contas  
**Renan Santos:** Aqui e a Pers.  
**Vinicius Rodrigues:** é a person.  
**Renan Santos:** Ah, então eles vão ter os dois cenários lá, cara, de aprovação duplicada mesmo.  
**Vinicius Rodrigues:** Então, mas é bom,  
**Renan Santos:** começa a ser  
**Vinicius Rodrigues:** é bom destacar isso com eles depois,  
**Ronaldo Dias:** Eh,  
**Vinicius Rodrigues:** né? Acho que  
**Ronaldo Dias:** se a gente quiser ser muito purista,  
**Renan Santos:** Ja.  
**Ronaldo Dias:** eu acho que a galera,  
**Vinicius Rodrigues:** mesmo  
**Ronaldo Dias:** a gente já conversou disso, eu acho que a galera topou duplicar, tá? Mas se a gente quiser ser muito purista no próprio customer, dá para você suprimir a mensagem se algum evento anterior já rodou. Aí é é ele é  
**Vinicius Rodrigues:** é porque tem eventos que não vão Aham. É que tem uns que não passa pelo custom,  
**Ronaldo Dias:** configurável.  
**Vinicius Rodrigues:** né? Vai direto pro segment.  
   
 

### 00:43:23

   
**Ronaldo Dias:** Não, mas esses que vão direto pro pro segment, eles também vão pro customer IO, não vão? Porque o disparo da antiga é via customer Ion, não é via brace. É só CRM ou já  
**Vinicius Rodrigues:** É porque então é porque eh o a gente o que que a gente faz?  
**Ronaldo Dias:** tem?  
**Vinicius Rodrigues:** A gente primeiro publica via user track. O Zrack, se eu entendi bem, ele vai ele vai direto pro pro, acabei de falar pro segment. Na sequência a gente também manda pro customio via o sistema automate de  
**Ronaldo Dias:** Não,  
**Vinicius Rodrigues:** campaines. Então não sei,  
**Ronaldo Dias:** sim.  
**Vinicius Rodrigues:** tá? Não sei. Tá, Ronaldo, mas eu suspeito nos pelo menos nos testes que eu fiz, cara, só pingava evento no segment. Eu não via ele aparecendo ali no no canot, tá? Mas vale destacar esse ponto bem.  
**Ronaldo Dias:** Eh, eu eu olhei no no C, eu até peguei, eu testei a régua de comunicação, foi aí que eu peguei aquele do Max Vy, que ainda não tinha subido, eh,  
**Vinicius Rodrigues:** Uhum.  
**Ronaldo Dias:** e peguei um que deveria ter enviado e não enviou, eh, que era o de documentos.  
**Vinicius Rodrigues:** Isso você você pegou porque envia pros dois  
   
 

### 00:44:28

   
**Ronaldo Dias:** Aí é,  
**Vinicius Rodrigues:** mesmo.  
**Ronaldo Dias:** então eu não sei qual que é o critério lá de onde, por onde ele pegou, mas chegou uma vez só lá só tava uma vez.  
**Vinicius Rodrigues:** Hum. Ah, tá,  
**Ronaldo Dias:** Será que o segment não envia pro customer?  
**Vinicius Rodrigues:** entendi.  
**Ronaldo Dias:** É só o o M de  
**Renan Santos:** Segment não enviava, não enviava para o customer na esteira a antiga,  
**Ronaldo Dias:** Campinens.  
**Renan Santos:** na nova parece que é assim, tá?  
**Vinicius Rodrigues:** Ah,  
**Renan Santos:** É via segment os eventos que vão pro customer  
**Vinicius Rodrigues:** é,  
**Renan Santos:** agora.  
**Ronaldo Dias:** Será? Eu acho que o Aurélio implementou as duas coisas lá no na LAP. Não  
**Vinicius Rodrigues:** é exato. Exato. É assim que  
**Ronaldo Dias:** foi  
**Renan Santos:** É, não é? Ele falou que tem um esquema que é vias, é outro aplicação lá. Era falta pel Não,  
**Vinicius Rodrigues:** funciona.  
**Ronaldo Dias:** cara. É 20 track, não é? Íris.  
**Renan Santos:** então o o user track ele é segment, que vai pro user track, vai para segment,  
**Ronaldo Dias:** Isso.  
**Renan Santos:** mas ele tinha comentado uma outra integração lá, então não tenho certeza agora, tá?  
   
 

### 00:45:22

   
**Renan Santos:** Se o que vai pro segment vai do segment pro customer ou a gente manda pros dois, manda pro segment via user track e manda pro customer via alguma outra.  
**Vinicius Rodrigues:** A gente manda pros dois. Isso, isso é fato.  
**Renan Santos:** são separados  
**Vinicius Rodrigues:** Isso tá no código. É, primeiro a gente manda via Zrack,  
**Renan Santos:** mesmo.  
**Vinicius Rodrigues:** depois e pro customo, via automated campaigns.  
**Renan Santos:** Bom, então não, então não é segment mesmo, tá? Segment não manda pro C, cara.  
**Ronaldo Dias:** E galera, tá até outro ponto também d'água pro vin aqui. Eh, muito provavelmente semana que vem eu vou puxar um papo com o cara da temporol lá. Ele tá doidinho para falar com a gente, então eu vou fazer a vontade dele,  
**Mateus Alcova:** Empresa grande,  
**Ronaldo Dias:** tá?  
**Renan Santos:** Ele quer,  
**Mateus Alcova:** né, cara? Cas,  
**Renan Santos:** já quer oferecer.  
**Mateus Alcova:** né?  
**Renan Santos:** E aí, tem mais gente querendo usar? Ih,  
**Mateus Alcova:** É,  
**Renan Santos:** como é que a gente faz expandir isso?  
**Mateus Alcova:** deu certo no produto.  
**Ronaldo Dias:** Eh, não, porque eu cheguei,  
**Mateus Alcova:** Muito bom.  
**Ronaldo Dias:** eu ignorei a primeira conversa com ele, eu falei: "Cara, a gente já conhece produto, a gente só quer comprar isso aí, tem que ser rápido e vamos que vamos".  
   
 

### 00:46:32

   
**Ronaldo Dias:** Aí ele não curtiu muito, falou: "Não, nosso padrão é sempre fazer uma conversa". Falei: "Cara, a gente vai perder tempo já com esse produto". Eh, já tá até desenvolvendo na versão o trial dele. Eh, eu preciso ser rápido aqui, senão você vai me lascar. Aí ele topou e seguiu, mas ele tá doidinho para falar com a gente. Eu vou botar vocês no circuito, vocês menos o mat que vai estar de férias.  
**Mateus Alcova:** Boa.  
**Ronaldo Dias:** Faz o meme da, eu esqueci o nome da menina que tá no Canadá,  
**Renan Santos:** Alo.  
**Mateus Alcova:** Ah, nossa,  
**Ronaldo Dias:** Luía.  
**Mateus Alcova:** cara. Luía,  
**Ronaldo Dias:** Nossa,  
**Mateus Alcova:** só legal,  
**Ronaldo Dias:** eu eu lembrei da Luía porque eu vi uma matéria esses dias falando como que está a Luía. A menina teve que fazer terapia 300 anos,  
**Mateus Alcova:** c\*\*\*\*\*\*.  
**Ronaldo Dias:** gente, porque do mê ela não tinha nada a ver, coitado. E estragou o intercâmbio dela, porque foi interrompido o intercâmbio que ela tava fazendo no Canadá, porque os repórter começou a encher o saco lá na casa que ela tava.  
**Vinicius Rodrigues:** Nossa\!  
**Ronaldo Dias:** E aí foi quebra de contrato, né?  
   
 

### 00:47:31

   
**Ronaldo Dias:** Você não pode ter esse tipo de coisa.  
**Mateus Alcova:** Nossa,  
**Ronaldo Dias:** ela de volta.  
**Mateus Alcova:** car.  
**Ronaldo Dias:** Ela perdeu o intercâm por um comentário avusto da Luía no Canadá.  
**Vinicius Rodrigues:** vários. É porque o o meme foi que ficou repetindo, né? Tipo, menos a Luía que tá no  
**Ronaldo Dias:** O Canadá.  
**Vinicius Rodrigues:** Canadá.  
**Ronaldo Dias:** Ai ai os memes de antigamente. Aí eu fui ver um outro também que me chamou atenção, ele fui resgatado a memória, é aquele do Nissen Oror Fali. Vocês lembram esse do que ele canta uma a música do o One Direction no Baritsva, acho que é aluma coisa assim o nome numa cerimônia judia judaica.  
**Mateus Alcova:** Nossa,  
**Vinicius Rodrigues:** อ  
**Mateus Alcova:** esse aí não é normal.  
**Ronaldo Dias:** Eu não vou cantar aqui, mas ele fez uma paródia da música.  
**Mateus Alcova:** Manda link, manda  
**Ronaldo Dias:** Eh,  
**Mateus Alcova:** link.  
**Ronaldo Dias:** pô, fez ma sucesso também. Estragou a vida do menino, coitado. Ele tinha 13 anos e a musiquinha ficou engraçadinha até. Aí ele já tá adulto agora, né? Faz um tempão que aconteceu isso aí.  
   
 

### 00:48:38

   
**Ronaldo Dias:** A esposa dele no casamento, tem um vídeo, voltou a repercutir de novo que a esposa dele no casamento cantou uma paródia também do da mesma música do do One Direction ali. Fez brincadeira do meme.  
**Renan Santos:** Okay.  
**Mateus Alcova:** Bom, Ronaldo subiu, tá?  
**Ronaldo Dias:** Vamos lá. Então depois eu mando nesse senhor F para vocês aí reviver o meme.  
**Mateus Alcova:** Что?  
**Ronaldo Dias:** Eh,  
**Mateus Alcova:** Quer fazer uma edição no celular? O,  
**Ronaldo Dias:** pode ser, hein?  
**Mateus Alcova:** a gente não testou o celular ainda, né? mais a  
**Ronaldo Dias:** Vamos ver.  
**Mateus Alcova:** fundo. Tem como talvez é f\*\*\* é privacidade, né? Mas daria para você entrar com o celular na, se possível, entrar na na call.  
**Ronaldo Dias:** Ah, é mesmo,  
**Mateus Alcova:** Aí simula,  
**Ronaldo Dias:** hein?  
**Mateus Alcova:** ele. A gente fez bastante  
**Ronaldo Dias:** Pera aí.  
**Mateus Alcova:** isso.  
**Ronaldo Dias:** Pronto. ativar o som. Boa. Acho que agora vocês não me escutam. Tá preto só para mim ou tá preto aí para vocês também?  
**Mateus Alcova:** Tá preto. É, acho que alguma proteção do seu celular mesmo, né, de de compartilhamento, talvez.  
   
 

### 00:51:45

   
**Ronaldo Dias:** Deixa eu ver de novo que aparece umas opções aqui de compartilhamento. Eu não, eu melhor. Inteira. Vamos ver se assim ficou melhor. Acho que agora deu certo. Sabe por quê? Porque eu tô no mapa anônima. Tem alguma coisa?  
**Mateus Alcova:** Pode ser, talvez. Nossa, não sei, Ronaldo, não posso. Eu se é Android,  
**Ronaldo Dias:** Como é que eu é?  
**Mateus Alcova:** né? Ó lá, consigo ver o esse acho que é aba anônima mesmo,  
**Ronaldo Dias:** É só um pode ser.  
**Mateus Alcova:** talvez. Então,  
**Ronaldo Dias:** Deixa eu fechar aqui a aba  
**Mateus Alcova:** você tá no Chrome, né? É.  
**Ronaldo Dias:** é ganhando aba  
**Mateus Alcova:** Putz.  
**Ronaldo Dias:** normal. Que interessante ele não compartilhar aba anônima. Eu fui por ali porque eu fiquei com reso de já ter cook, já ter alguma coisa bagunçar seu cadastro.  
**Mateus Alcova:** Entendi. M.  
**Ronaldo Dias:** Ah, eu caí no forme zoado. Esa um minuto. Será que eu vou conseguir? Ou ele tem trava que me joga sempre no mesmo. Ah, que sacanagem.  
   
 

### 00:53:35

   
**Ronaldo Dias:** Vamos.  
**Mateus Alcova:** อ  
**Renan Santos:** Ть.  
**Ronaldo Dias:** M. Que estranho se ele de forma não pede o número. Não pede o número da residência.  
**Mateus Alcova:** Verdade. Quando tá no modo responsivo,  
**Ronaldo Dias:** Sol.  
**Mateus Alcova:** ele não. Mas esse é outro cross  
**Renan Santos:** Cara,  
**Ronaldo Dias:** Esse é aquele  
**Renan Santos:** tá, mas não, mas ele tá errado, então, cara.  
**Mateus Alcova:** cross?  
**Renan Santos:** Não era Ah,  
**Ronaldo Dias:** cross.  
**Renan Santos:** desculpa, tá certo. Ir pro cross a hora aí que ele decide quando te mostrar depois que você escolher que você quer alta, alguma coisa assim, né?  
**Ronaldo Dias:** É,  
**Renan Santos:** É que é um ab deles  
**Ronaldo Dias:** eu escolhi alto. É, eu escolhi alto.  
**Renan Santos:** lá.  
**Ronaldo Dias:** Aí ele me jogou para uma step dois aqui. Data de nascimento CP, mas não pede o número aí.  
**Renan Santos:** É, é, provavelmente é um problema, tá? vai ser um problema ali paraa frente que o número, sem o número você não vai passar no flex residência lá, tá? Eh, eu sugiro assim, é um teste válido também que eu não sabia que tinha esse formulário cross vindo do do de alto, sabe?  
   
 

### 00:55:22

   
**Renan Santos:** Achei que achei que ele decidia só bom se do site,  
**Ronaldo Dias:** É,  
**Renan Santos:** né?  
**Ronaldo Dias:** pô, mas eu queria fazer um caminho até o fim, né? Se a gente ficar travando aqui, vai ser ruim.  
**Renan Santos:** A a troca o RL na mão, então, cara. Coloca lá a, eu vou te posso te passar aqui no chat, fica mais fácil. Acho que você tá na agenda no app também ou não tá, né? Boa que daí você consegue clicar.  
**Ronaldo Dias:** Тото  
**Renan Santos:** Aí você vai direto pro lead form, certo? A gente torce para não ter algum redirecionamento estranho que que força aí pro cross porque você foi segmentado com o cross.  
**Ronaldo Dias:** como é que eu limpo o c no celular. Ah, da última hora. Da última hora. Tem menos que isso. Uns 15 minutos. Estranho. Não pegou da CR. Não gerou não. Pera aí, deixa eu pegar aí. Certo.  
**Mateus Alcova:** Ah, agora sim. Aí, legal. O CP ali foi numérico, né? O input.  
**Ronaldo Dias:** Nem reparei, mano. Eu fui no piloto automático.  
   
 

### 00:57:30

   
**Ronaldo Dias:** Ó,  
**Mateus Alcova:** Legal.  
**Ronaldo Dias:** uma coisa que eu achei curioso, tá? Eh, eu já notei esse padrão. O meu motivo de empréstimo na Lapis sempre tá ficando  
**Vinicius Rodrigues:** Угуm.  
**Ronaldo Dias:** outros.  
**Mateus Alcova:** Motivo de empréstimo.  
**Renan Santos:** Sério? A, eh,  
**Ronaldo Dias:** É,  
**Renan Santos:** mas  
**Ronaldo Dias:** ó, pode pode reparar.  
**Renan Santos:** bom,  
**Ronaldo Dias:** Eu coloquei pagar dívidas, certo? Você vai ver que vai virar  
**Renan Santos:** boa. Acho que vale confirmar lá,  
**Ronaldo Dias:** orders.  
**Renan Santos:** Vini, na cópia de acquisition, se a gente tá recebendo certo o motivo, se já tá vindo errado de  
**Vinicius Rodrigues:** Eh, não deve deve ser algum erro de mapeamento ali,  
**Renan Santos:** requisition.  
**Vinicius Rodrigues:** tá? Ele ele ele tenta mapear o texto que vem desse leitad pros enuns que a LAAP espera.  
**Renan Santos:** Ah,  
**Vinicius Rodrigues:** Tem uma conversão e nessa conversão de não deve tá não deve tá certa e tá caindo no fall que é  
**Renan Santos:** deve ser eh deve ser  
**Vinicius Rodrigues:** outras. Boa. Mas vou já vou dar olhada aqui.  
**Ronaldo Dias:** Ó,  
**Renan Santos:** fé  
**Ronaldo Dias:** aqui não é nosso, mas a usabilidade é bem ruim no celular, né?  
   
 

### 00:58:27

   
**Ronaldo Dias:** Eu tenho que clicar, digitar a placa e clicar fora do campo para ele carregar as opções. Ele tinha que entender que eu digitei uma placa e  
**Renan Santos:** cara, há 2 anos e meio atrás,  
**Ronaldo Dias:** carregar.  
**Vinicius Rodrigues:** Так.  
**Renan Santos:** eu botei uma is lá no lead form sobre isso. Esses dias eles completaram minha is só cancelando assim, tipo, ignoraram completamente. Depois depois de dois anos e meio, alguém foi ver a iso lá e ti eu eu sei disso porque  
**Ronaldo Dias:** É, então  
**Renan Santos:** a a gente fez um teste AB uma época em Alc nesse campo aí pro o A o A era esse campo, o B era um campo que eu fiz e eu fiz com a correção de fazer automático, né? Você digita a placa último dígito,  
**Ronaldo Dias:** sim.  
**Renan Santos:** ele já roda e aí eles não quiseram aproveitar. Ó, maravilha que ele não é o primeiro, né, cara? Ele não não tá com loading. Tá infinito agora, Mati. O o  
**Mateus Alcova:** Eh,  
**Renan Santos:** puling porque o pul tava limitado  
**Mateus Alcova:** então será que dá?  
**Renan Santos:** lá aquela vez que os dois pul ia para erro, né? Agora não caiu para erro, então eu tô imaginando que ele tá  
   
 

### 00:59:31

   
**Mateus Alcova:** O pulo infinito é para pegar o Lap, eu acho, cara.  
**Renan Santos:** Ah, desculpa,  
**Mateus Alcova:** A gente tinha conversado já é o processamento de políticas.  
**Renan Santos:** esse aí já é o processamento, né? Não é o redirecionando. Tá boa,  
**Mateus Alcova:** É.  
**Renan Santos:** boa. Tá certo.  
**Mateus Alcova:** E aí, se  
**Renan Santos:** Então aí não tem aí ele tá rodando isenções,  
**Mateus Alcova:** der,  
**Renan Santos:** proposalo, tá rodando tudo lá agora.  
**Ronaldo Dias:** É um bom teste. Geralmente os meus foram mais rápidos. Nunca tinha ficado o tempo todo aqui. Tá  
**Mateus Alcova:** então,  
**Ronaldo Dias:** esperando  
**Mateus Alcova:** mas acho que Ah, legal. Ufa, que bom. Tinha esquecido que eu tinha colocado essa tela aí.  
**Ronaldo Dias:** mensagem.  
**Mateus Alcova:** Caraca, mano. Coisa tem  
**Ronaldo Dias:** Deixa eu dar um refresco aqui. Vamos  
**Mateus Alcova:** lá.  
**Ronaldo Dias:** ver.  
**Vinicius Rodrigues:** Perinta, nesse ponto aí que que é o lance que Ronaldo comentou, né, que ele não recebe a comunicação ali quando termina a análise, porque a mensagem que tá ali é, ó, não deu tempo, eh, a gente estoura o tempo e aí o aplicativo diz que vai retomar pelo WhatsApp.  
   
 

### 01:00:29

   
**Vinicius Rodrigues:** Seria interessante validar esse fluxo,  
**Ronaldo Dias:** É,  
**Vinicius Rodrigues:** né?  
**Ronaldo Dias:** ó, dá pra gente ver o Se eu recebi a mensagem. Pera aí. lá no customer  
**Vinicius Rodrigues:** Que que eu imagino, tá? o o usuário, pô, vê essa mensagem, vai fechar o app,  
**Ronaldo Dias:** um  
**Vinicius Rodrigues:** vai fazer outra coisa e vai aguardar a mensagem chegar, né, para dar continuidade no processo.  
**Ronaldo Dias:** deveria. Essa daqui ele tentou mandar e deu erro.  
**Mateus Alcova:** variable. Ah, lá o max low amount.  
**Vinicius Rodrigues:** Ai missing?  
**Mateus Alcova:** Será que  
**Ronaldo Dias:** Não,  
**Vinicius Rodrigues:** Mas tá. Será que o o Ronaldo realmente subiu o PR? O Ronaldo, ó, perdão, o Aurélio  
**Ronaldo Dias:** não. Alinha,  
**Renan Santos:** Ele subiu, talvez o campo técnico com nome diferente lá. Deixa eu dar uma olhada no que que ele  
**Ronaldo Dias:** dá para ver isso aqui. Pera aí.  
**Renan Santos:** passou.  
**Ronaldo Dias:** Se for isso, dá para ajustar de boa.  
**Renan Santos:** Só quero ver o nome que ele  
**Mateus Alcova:** Que interface massa e easy também.  
**Renan Santos:** colocou.  
**Mateus Alcova:** Que  
**Ronaldo Dias:** É, vem de boa.  
   
 

### 01:02:15

   
**Ronaldo Dias:** Ó,  
**Mateus Alcova:** isso?  
**Ronaldo Dias:** ele mostra aqui o que vem no evento.  
**Renan Santos:** Tá max approv total value, cara. No nome do PR, tá? Deixa eu confirmar o código.  
**Ronaldo Dias:** Não, mas não veio. Só se tiver nos atributos.  
**Renan Santos:** É no evento desse aqui,  
**Ronaldo Dias:** Ele mandou no evento mesmo,  
**Renan Santos:** ó. Max, PR  
**Ronaldo Dias:** né?  
**Mateus Alcova:** Ó, mas tá, tá. Você tá vendo 20 eventos?  
**Renan Santos:** tend,  
**Mateus Alcova:** Vai pro lado na seta ali. Eh, Ronaldo.  
**Ronaldo Dias:** Ah, não, mas ó, esse aqui ocorreu há 2 minutos atrás e a Láp tá aqui,  
**Renan Santos:** por exemplo, Ronaldo,  
**Ronaldo Dias:** ó. Deixa eu ver, ó.  
**Renan Santos:** ó,  
**Ronaldo Dias:** 4 a 4. Deixa eu ver se é essa.  
**Renan Santos:** eu mandei um outro aqui, ó, condition net valories. Ele já existia na estrutura que o Aurélio alterou.  
**Ronaldo Dias:** Essa lap mesmo.  
**Renan Santos:** Vê se esse tem aí no no custom,  
**Ronaldo Dias:** Não,  
**Renan Santos:** cara. Então ele alterou em outro lugar aqui.  
**Ronaldo Dias:** não tá vindo para cá não.  
**Renan Santos:** É porque o que a alteração que ele fez foi no evento eh events  
   
 

### 01:03:10

   
**Mateus Alcova:** О.  
**Renan Santos:** longs event. Que que esse evento foi no topo dele aqui? É user tracker event, então é o que ele passa pro user tracker, tá? Então, ou user tracker é realmente ele tá sendo usado ali para ir pro customer ou falta alterar alguma outra parte aqui do  
**Mateus Alcova:** O  
**Renan Santos:** código.  
**Ronaldo Dias:** Ah, pera aí. Eu tô no evento de  
**Renan Santos:** Ah, boa. Tem que ver qual que é o evento,  
**Ronaldo Dias:** step name bem que data.  
**Renan Santos:** né?  
**Ronaldo Dias:** Não, não, isso aqui é outra. Tá, tá misturado as coisas aqui. Curioso que o final da lap bateu.  
**Vinicius Rodrigues:** Mas é porque você é seu usuário, né? Você vai ver, você vai ver o compilado de todos os eventos. Quer ver?  
**Ronaldo Dias:** T curioso.  
**Vinicius Rodrigues:** Só se você for ali em  
**Ronaldo Dias:** Document proposal  
**Vinicius Rodrigues:** humo.  
**Ronaldo Dias:** choice.  
**Vinicius Rodrigues:** É porque para cada step ele ele manda o evento pro CMIO,  
**Ronaldo Dias:** É,  
**Vinicius Rodrigues:** né?  
**Ronaldo Dias:** então a gente deveria ter ouvido proposal choice com essa informação,  
**Renan Santos:** Sim,  
**Ronaldo Dias:** certo?  
**Renan Santos:** a partir do proposal plen, na verdade, ele já teria é que o que que ele colocou lá de regra, tá?  
   
 

### 01:04:34

   
**Renan Santos:** Eh, o max approved total value, ele vai buscar lá no max approved conditions, o valor que tá lá. Se não tiver valor nenhum, ele manda vazio. Então, no mínimo,  
**Ronaldo Dias:** Fou a  
**Renan Santos:** campo, o campo deveria existir. Então, beleza?  
**Ronaldo Dias:** campanheira.  
**Renan Santos:** No mínimo o campo deveria existir, né? Só não eh chegaria vazio ali. M.  
**Vinicius Rodrigues:** Então, então deixa eu ver se deixa eu ver se entendi o que que era o esperado. É pr aquela, pr aquela comunicação lá de análise, comunicação lá que apareceu lá na tela do Ronaldo, para ela acontecer, na verdade, para ela acontecer, não, o trigger dela vai ser o step proposal plan. Seria isso, Renan? proposal plan completed.  
**Renan Santos:** Não, cara. O Ah, sim, sim. Assim, qual que é o ponto lá? O user tracker ele, o que que o Aurel editou lá? É um default de envio para user tracker. Todo evento, todo evento da LAP vai enviar pro user tracker. Aí nesse mapeamento ele colocou lá max total valel. Então para todo evento que eu emiti para segment ele vai buscar esse max approve total val.  
   
 

### 01:05:49

   
**Renan Santos:** Se não existir ainda, ele vai mandar vazio e se já existir, ele vai pegar o valor que tá lá. Então todos os eventos deveriam ter esse valor depois do proposal pleno. Então qualquer isenção e o já deveria  
**Vinicius Rodrigues:** Entendi.  
**Renan Santos:** ter  
**Vinicius Rodrigues:** О.  
**Ronaldo Dias:** Ah, foi mal aí, gente. Voltei.  
**Renan Santos:** tranquilo. Mas pode ser falha lá no track,  
**Ronaldo Dias:** Sim.  
**Renan Santos:** cara. Eu não sei como é que os track funcionam. Nós teria que ver com, eu vou marcar, eu vou perguntar aqui, Aurélio, Aurélio não, Ronaldo, para uma conversa nossa com Aurélio, se eh como é que funciona  
**Ronaldo Dias:** Beleza? Porque ele pega algumas variáveis, ó,  
**Renan Santos:** aqui.  
**Ronaldo Dias:** execution type automatic, o low application id. Isso aqui ele tá pegando de algum canto. Product, status, step name, algum ameamento de do evento, ele tá pegando, porque não são, não é dado padrão isso aqui. O máximo que é padrão é time stamp. duplication ID, esse tipo de coisa é padrão,  
**Renan Santos:** Eu  
**Ronaldo Dias:** o resto, não é? Então, eh, a comunicação tá com treta ainda, tá? Desse evento que acho que depende dessa  
   
 

### 01:07:02

   
**Renan Santos:** tô achando que ele que é separado,  
**Ronaldo Dias:** variável.  
**Renan Santos:** igual o Vini tinha falado antes, cara. É um pro user tracker e outro para outra coisa. E ele só mexeu no user tracker lá, tá? Eu vou questionar com ele aqui se a integração é user tracker mesmo,  
**Vinicius Rodrigues:** Да.  
**Renan Santos:** mas se vocês conseguirem ver no código, Vini e Renato também da Lon lá, eh, como que funciona, não sei se dá para tem um jeito fácil de entender ele, tá? Tá na boa. É que tu tava só de ouvindo,  
**Vinicius Rodrigues:** Posso posso olhar aqui?  
**Renan Santos:** então, mas Vine, pode seguir, pode. Aham.  
**Vinicius Rodrigues:** Aham.  
**Renan Santos:** Pode  
**Vinicius Rodrigues:** Ver entender se se o evento,  
**Renan Santos:** focar  
**Vinicius Rodrigues:** se o Max ali tá sendo enviado pros dois, né?  
**Renan Santos:** isso. Na verdade, entender se a integração, é, não sei se é fácil entender, né? Se a integração com o customer é viser tracker mesmo, sabe? Se a gente tem ou se seria de algum evento alguma coisa assim. É, ó, porque por que que eu tô eh desconfiando que não é, tá?  
   
 

### 01:07:56

   
**Renan Santos:** O tem outros campos ali, ó. condition total values, condition net values, que é a Ah, se bem que esse é do da escolha do cliente, Ronaldo, iria vazio também, tá, para esse cenário que a gente tá, porque é o condition que a pessoa escolheu. Os únicos campos que tem aqui no payload, além desse,  
**Ronaldo Dias:** Uhum.  
**Renan Santos:** são created e updated. Esse daria para ver, tá, se chega no customer, ó.  
**Ronaldo Dias:** Pera aí. OTP proposal choice não. É que ele abre vários pendings, né?  
**Renan Santos:** Eh, Tava tá explicando aqui,  
**Vinicius Rodrigues:** Sim.  
**Renan Santos:** cara. O o created de ped, ele deveria em qualquer evento, porque ele sempre existe, né? O condition, condition total e condition net, ele só vai, só vai existir depois que a pessoa selecionar uma condição.  
**Ronaldo Dias:** Oh.  
**Renan Santos:** Então seria do proposal esse approved pra frente e o max approv total valory, ele só vai ter valor depois do proposal plan pra  
**Vinicius Rodrigues:** Isso.  
**Ronaldo Dias:** É,  
**Renan Santos:** frente.  
**Ronaldo Dias:** já tem um problema porque só tem jet. Eu não tenho update,  
**Renan Santos:** É, então não é a mesma coisa, cara.  
**Ronaldo Dias:** não  
**Renan Santos:** O que vai pro user tracker é ou tem algum outro filtro lá do user tracker pro  
   
 

### 01:09:23

   
**Ronaldo Dias:** é?  
**Renan Santos:** customer que tem que incluir também? Desculpa,  
**Ronaldo Dias:** Até ver uma coisa aqui. Tinha um lugar que a gente implementava isso. Pera aí.  
**Renan Santos:** talvez demore um pouco para responder. Vou ver com o Fabrício lá.  
**Ronaldo Dias:** Adapter.  
**Vinicius Rodrigues:** П.  
**Ronaldo Dias:** Event DTO. Como é que é esse DTO? É porque um evento do Hermes, ele tem um event name, metadata, um propert. Eu acho que a gente tem que passar no property, imagino eu, né? Eu tô olhando um código lá de home para ver aqui, hein?  
**Vinicius Rodrigues:** Desculpa, Ronaldo, como é que é?  
**Ronaldo Dias:** Ó, a gente chama em home eh o barra  
**Vinicius Rodrigues:** Hum.  
**Ronaldo Dias:** track do Hermes, passando esse DTO aqui no no payload. Então, basicamente, ele tem um evit, um metadata e um property, né? O properties é um map de strings e o  
**Vinicius Rodrigues:** Uhum.  
**Ronaldo Dias:** metadata aqui no nosso caso ele é fixo, né? Um reference que acho que deve ser medo de referência sece type são fixos  
**Vinicius Rodrigues:** Sece type, né?  
**Ronaldo Dias:** também. Então imagino eu que as variáveis,  
**Vinicius Rodrigues:** Uhum.  
**Ronaldo Dias:** né, que é o que é dinâmico, vai no properthante  
   
 

### 01:12:01

   
**Vinicius Rodrigues:** Boa.  
**Ronaldo Dias:** aí na hora de chamar o barra track.  
**Vinicius Rodrigues:** É, é exatamente assim, tá? Deixa eu só ver se o ajuste que Auréli que Aurélio fez eh funciona tanto pro user pro pro user track quanto pro para esse evento que tu comentou aí, tá? Que é o o Hermes barra automated.  
**Renan Santos:** Ele fez é só O que ele fez é sóer track, cara.  
**Vinicius Rodrigues:** Então é porque ele alterou ele alterou a ele alterou um uma classe lá, um um data classo, tá? Então você vai, então pode ser que só aquele ajuste lá já tenha sido  
**Renan Santos:** Entendi. É,  
**Vinicius Rodrigues:** suficiente.  
**Renan Santos:** é porque o nome é que tá estranho, então porque o nome tá lá, tipo, user tracker e  
**Vinicius Rodrigues:** O o nome tá user track, né? Mas ele é usado também aqui no pro herm também,  
**Renan Santos:** messager.  
**Vinicius Rodrigues:** tá? Esse mesmo user track.  
**Renan Santos:** Ah, minto, cara. Tem tem mais coisa ali. Eh, não tá certo. É que ele fez um específico, né? No mesmo arquivo tem aquele específico de pré pr prequalification e tem o status change embaixo.  
**Vinicius Rodrigues:** Uhum.  
   
 

### 01:13:32

   
**Vinicius Rodrigues:** Max approval total value ele tá você chegou a olhar se o aquele net valor tá indo preenchido.  
**Ronaldo Dias:** Pera aí, pera aí. 1 2 3 9 8. Eh, não tinha nenhuma outra variável customizada que não para mim não tava vindo.  
**Renan Santos:** O Net Valers não tava lá.  
**Ronaldo Dias:** M.  
**Renan Santos:** Acho que eu perguntei ali que era o Net Valors, só que o Net Valers ele não estaria mesmo, tá? Porque ele vende conditions, mas aí tem o create de e updated de that. O Ronaldo falou que update. Então vai, cara.  
**Vinicius Rodrigues:** Então é porque que que acontece? Que que que eu tô atendendo aqui? Tá, o Aurélio, ele ele criou um um uma ele tem essa essa essa classe de user track e ela é a mesma independente do evento. Então, se naquele se naquele step a informação tiver presente, ótimo, ela vai vir preenchida. Se não tiver, ela vai ela ela vem vazia. Então, por exemplo, ah, se é step de proposal plan completed, deveria ir com a informação de max approved e max approv preenchido, tá? Mas eu vou confirmar.  
**Mateus Alcova:** Tava fazendo café aqui, esqueci de ver a tela.  
   
 

### 01:14:59

   
**Mateus Alcova:** Já já tá em documentoscopia. É isso,  
**Ronaldo Dias:** Isso. Tô fic avançando,  
**Mateus Alcova:** né?  
**Ronaldo Dias:** tá gente?  
**Mateus Alcova:** Ah,  
**Ronaldo Dias:** Estão vendo aí?  
**Mateus Alcova:** legal.  
**Ronaldo Dias:** Por enquanto tá tudo bonitinho,  
**Mateus Alcova:** Ah,  
**Ronaldo Dias:** tá?  
**Mateus Alcova:** é. Você colocou o o OTP do telefone ali. Deu bom,  
**Ronaldo Dias:** Perfeito.  
**Mateus Alcova:** né?  
**Ronaldo Dias:** Deu bom,  
**Mateus Alcova:** Uma coisa que a gente esqueceu, eu acho, é só o loading dos botões ficar alinhado,  
**Ronaldo Dias:** bonitinho.  
**Mateus Alcova:** sabe, Renan? Tipo, uns coloca com load, outros não.  
**Renan Santos:** Isso aí sim, cara. Isso aí eu já falei com o designer para eles olharem, tipo, a sequência completa também, cara, para para pegar esses pontos assim do que que poderia ser igual, tamanho de botão, pode ter várias coisas diferentes, né? Eles vão trazer uma proposta mat depois de ter telas intermediárias, igual a gente tem lá no benefícios, tá?  
**Mateus Alcova:** Pô,  
**Renan Santos:** De de trust,  
**Mateus Alcova:** legal.  
**Renan Santos:** trust ali, né? Que é documentoscopia e biometria.  
   
 

### 01:15:55

   
**Renan Santos:** Mas daí, tipo,  
**Mateus Alcova:** Sim.  
**Renan Santos:** eu falei prioridade é mais baixa, tá? A gente não vai eh vai fazer a hub primeiro,  
**Mateus Alcova:** Aham.  
**Renan Santos:** provavelmente. E outro ponto é que eu combinei com eles de talvez ficar no componente, tá? Não, no no próprio componente ter sua tela de  
**Mateus Alcova:** Sim. Essencial. Tá essencial,  
**Renan Santos:** processo que daí vai ficar lá com time de trust mesmo,  
**Mateus Alcova:** Renão. Muito bom.  
**Renan Santos:** porque são os dois componentes deles que precisariam ter quando eles trouxerem Сто.  
**Mateus Alcova:** É, beleza. Aham. É, eu tive uma reunião ontem com o Luiz apresentando a estrutura do projeto e explicando para ele. Aí ele comentou dessa migração, né? para eles vai ser um pouco mais mais interessante porque eles precisam ter um link cara do Widg, entendeu? para fazer a biometria somente neles. Então é um caso de uso diferente.  
**Ronaldo Dias:** Agora eu caí na versão que pede o arquivo junto em PDF. Cada hora pede um jeito. Aí eu tinha enviado os arquivos separados, agora eu tive que pegar o arquivo junto.  
   
 

### 01:17:09

   
**Mateus Alcova:** Nossa\!  
**Renan Santos:** Ele deve tá reclamando por ser foto, né? Tipo da da foto ser não tá legível,  
**Ronaldo Dias:** Não, não, não é nem isso.  
**Renan Santos:** talvez.  
**Ronaldo Dias:** Ele só, ele pede um arquivo único em PDF. Aquela outra versão,  
**Renan Santos:** Mas Ah,  
**Ronaldo Dias:** ele pediu o arquivo separado e podia ser em JPEG ou  
**Renan Santos:** tá.  
**Ronaldo Dias:** PDF.  
**Renan Santos:** Mas ele ele ele pediu não pediu os dois, né? Primeiro você mandou as fotos,  
**Ronaldo Dias:** Não,  
**Renan Santos:** depois ele pediu.  
**Ronaldo Dias:** não, não, não deixou escolher.  
**Renan Santos:** Ah, nem deixou.  
**Ronaldo Dias:** Nem deixou. Ó, ele fala aqui no texto, né? Ó, envio CNH o SIM digital e um arquivo único, formato PDF, o tamanho máximo de 1 M. Aí eu tinha mandado a foto, ó. A foto ele não deixa eu selecionar, então tive que pegar em PDF. p\*\*\* vida. Vou ter que fotografar um documento. Pera aí que eu tenho que pegar minha CNH.  
**Vinicius Rodrigues:** Na verdade, ô Renan, entendi a diferença aqui, tá? Eh, as aquelas essas informações de max approval, de conditions, condition total valors, elas só são enviada, elas são enviadas sempre que a a low application atualizada.  
   
 

### 01:18:36

   
**Vinicius Rodrigues:** Então, o que que então que acontece na prática? Low application atualizada. Isso, isso virou um evento cáfica. A gente consome esse evento e publica e sempre que esse evento é consumido, a gente publica uma mensagem pro customio com essa informação, tá? Então isso o que que qual que é a ideia do ali do Aurélio, né? Porque toda vez que você receber um desses atributos na Lap, você vai enriquecendo o customio para que na hora da publicação do evento eh você tem esses dados em mãos, tá? O que pode ter acontecido, cara, é que quando houve um descasamento de tempo ali, tá? Mas aí por isso eu vou quero quero olhar com mais cuidado aqui o o lead do Ronaldo no canto meio para entender se foi esse o caso.  
**Ronaldo Dias:** Voltei, galera.  
**Vinicius Rodrigues:** Ronaldo, qual que é o e-mail que você tem, que você você usou para esse lado, por favor?  
**Ronaldo Dias:** Eh, Ronaldo Sufi, Suf é su  
**Vinicius Rodrigues:** Ah, certo.  
**Ronaldo Dias:** f@gmail.com.  
**Vinicius Rodrigues:** Ah, boa. Obrigado.  
**Tatiana Nogueira:** Sempre sobra pro Ronaldo testar. Coitado. Olha o parção aí. Ô Ronaldo.  
**Ronaldo Dias:** Tá difícil.  
**Renan Santos:** É a pressão da da Tá olhando ali na sua direita.  
   
 

### 01:20:33

   
**Tatiana Nogueira:** Cheguei para atrapalhar.  
**Renan Santos:** Esquerda.  
**Tatiana Nogueira:** Fui lá atrapalhar o da minha filha. Agora tá atrapalhando o teste  
**Ronaldo Dias:** Oi.  
**Tatiana Nogueira:** aqui.  
**Ronaldo Dias:** Ah, agora tem um botão para eu tirar foto. Ou tinha um botão e eu não tava vendo?  
**Tatiana Nogueira:** Ah, não repare  
**Ronaldo Dias:** Hum. Acho que não tinha botão não, hein. Oxe. Fecha o documento.  
**Tatiana Nogueira:** Ó, gostei que ele deu a orientação.  
**Ronaldo Dias:** Não é assim que ele falou, né?  
**Tatiana Nogueira:** Acho que sim.  
**Mateus Alcova:** Nossa, muito ruim. Caraca, Ronaldo, entendi agora. Tipo, ele pediu a foto, mas ele não especificou, né, que era só o lado frontal.  
**Ronaldo Dias:** Eh, eu Nossa, e o feedback é muito lento. Eu tirei a  
**Tatiana Nogueira:** Ah, lá em cima tá escrito lado com foto.  
**Ronaldo Dias:** foto.  
**Tatiana Nogueira:** Ué, você vai ter que botar grafar de novo.  
**Ronaldo Dias:** Nossa, acho que é o tempo de upload da foto e ele mantém na câmera. Beleza, agora pera aí, deixa eu guardar aqui.  
**Tatiana Nogueira:** vai ser legal de assistir. Atenção,  
**Ronaldo Dias:** Não,  
**Tatiana Nogueira:** pessoal.  
**Ronaldo Dias:** você você não viu meu vídeo?  
   
 

### 01:22:33

   
**Renan Santos:** Eu  
**Ronaldo Dias:** Você não viu meu vídeo? Eu vergonha leia.  
**Mateus Alcova:** Gravem aí, pessoal.  
**Ronaldo Dias:** Nossa.  
**Mateus Alcova:** Gravem aí.  
**Ronaldo Dias:** Nossa. Não, você tem que pegar o vídeo que eu gravei do notebook. Que vergonha,  
**Renan Santos:** pô,  
**Ronaldo Dias:** gente.  
**Renan Santos:** eu já teria dropado aí já se eu fosse cliente mesmo, cara, nessa parte documento ali, cara.  
**Ronaldo Dias:** Muito empenho, né, para passar,  
**Renan Santos:** Tá louco,  
**Ronaldo Dias:** né?  
**Renan Santos:** cara. Demais.  
**Ronaldo Dias:** Pera aí que eu vou vou tirar o o óculos e o fone aqui, gente. Aguenta aí.  
**Mateus Alcova:** Ô Renan, é nesses pontos que a tela introdutória vai ser bom,  
**Renan Santos:** Beleza.  
**Mateus Alcova:** cara, para amenizar essas falhas aí do SDK, saca?  
**Renan Santos:** Ah, mas não tem uma porque essa tem essa aqui do do biometria ali, né? Uma telinha documentoscopia,  
**Mateus Alcova:** Eu  
**Renan Santos:** não tem?  
**Vinicius Rodrigues:** Kom.  
**Renan Santos:** Uma também deles lá de do componente explicando como é que vai ser.  
**Mateus Alcova:** acho que explicando mais a fundo, eu acho que não.  
**Renan Santos:** Ah,  
**Mateus Alcova:** Ou tem no lugar  
   
 

### 01:23:23

   
**Renan Santos:** então é, pode ser que a gente tenha parado,  
**Mateus Alcova:** parei.  
**Renan Santos:** mas deveria ter, cara. Co.  
**Mateus Alcova:** Ai, bom.  
**Tatiana Nogueira:** Mateus nem guardou para ele a diversão.  
**Mateus Alcova:** Esqueci de mutar. Tati. Droga.  
**Tatiana Nogueira:** A câmera você tirou.  
**Renan Santos:** Vai tirar a concentração no Ronaldo lá que ele não pode rir agora.  
**Tatiana Nogueira:** É verdade.  
**Mateus Alcova:** É verdade.  
**Tatiana Nogueira:** Ah, ficou direitinho.  
**Renan Santos:** Senão,  
**Tatiana Nogueira:** Rô,  
**Renan Santos:** senão tem que refazer.  
**Mateus Alcova:** Ah, ficou certinho,  
**Tatiana Nogueira:** tá bom.  
**Mateus Alcova:** ó. Aí,  
**Renan Santos:** Boa.  
**Tatiana Nogueira:** Não foi tão tão tão  
**Mateus Alcova:** ó.  
**Tatiana Nogueira:** triste.  
**Renan Santos:** Eu fiz uma no PC. Eu tava gravando a tela. Falei para vocês aí. Eu tenho uma tela na direita aqui.  
**Tatiana Nogueira:** Tava comigo, né?  
**Renan Santos:** Aí eu eu gravando, olhando pro pro monitor, eu tinha que ficar olhando pro lado aqui, ó.  
**Ronaldo Dias:** Ah,  
**Renan Santos:** Aí eu fiquei na foto,  
**Ronaldo Dias:** ele não  
   
 

### 01:24:10

   
**Renan Santos:** ele não aceita,  
**Tatiana Nogueira:** Não,  
**Renan Santos:** fiquei com olho pro  
**Tatiana Nogueira:** e ele não.  
**Ronaldo Dias:** aceita.  
**Tatiana Nogueira:** E ele não me avisou que ele tava fazendo. Eu falei: "Ren que que tá acontecendo?  
**Renan Santos:** lado.  
**Mateus Alcova:** Nossa, carregou muito rápido, velho. Aquela questão do prefetting tá muito legal, pessoal. Que isso? Você viu? O Pix carregou, mano, muito rápido.  
**Renan Santos:** Pô, eu eu falava muito isso no em em alto,  
**Tatiana Nogueira:** É mesmo. Tá bem rápido.  
**Renan Santos:** cara. Fala, falei, cara, não faz sentido a gente se preocupar com performance, porque nossas telas são basicamente estática. É texto e campo de formulário, cara. A gente deveria ser sempre bem rápido assim mesmo. Só que a gente tem muito load, né, de tipo, ah, agora com essas coisas de externo, né, cara, isso que é  
**Ronaldo Dias:** Ó,  
**Mateus Alcova:** É total Renan.  
**Ronaldo Dias:** apanhei um pouco aqui no celular enquanto eu tava digitando meu CPF,  
**Renan Santos:** f\*\*\*.  
**Ronaldo Dias:** ele tava achando que meu CPF era um telefone.  
**Tatiana Nogueira:** Você tá recebendo comunicação,  
   
 

### 01:25:05

   
**Ronaldo Dias:** Aí depois ele,  
**Tatiana Nogueira:** régua de comunicação ou não?  
**Ronaldo Dias:** putz, marcamos bobeira porque tinha que ter esperado 10 minutos na documentoscopia,  
**Tatiana Nogueira:** Ah, tá.  
**Renan Santos:** Por quê?  
**Ronaldo Dias:** que ela tem uma espera de 10 minutos.  
**Tatiana Nogueira:** Para receber uma mensagem.  
**Ronaldo Dias:** É, quer ver?  
**Renan Santos:** Ah, ela colocou um se parar 10 minutos.  
**Ronaldo Dias:** Tem um delay.  
**Renan Santos:** Entendi.  
**Tatiana Nogueira:** É para não gastar dinheiro à toa, né? Se a pessoa tá indo, deixa.  
**Renan Santos:** Mas aí a gente testa em PROD depois.  
**Tatiana Nogueira:** Tá bom.  
**Renan Santos:** Acho que o que importa mesmo é o primeiro e o de contrato,  
**Ronaldo Dias:** É.  
**Renan Santos:** cara. O de você foi aprovado e o de contrato lá, de contrato gerado, alguma coisa assim. Esses são os mais importantes. Os outros dá para testar comente final depois.  
**Ronaldo Dias:** Ó, eu não recebi, mas ele disparou. Eu não recebi  
**Tatiana Nogueira:** Tá ótimo.  
**Renan Santos:** Então tá bom.  
**Tatiana Nogueira:** A gente já tem  
**Renan Santos:** Você conseguem ver com com que informação ele disparou?  
**Ronaldo Dias:** qu  
**Renan Santos:** Desculpa, T.  
**Tatiana Nogueira:** problema.  
**Renan Santos:** Só para ver se não chegou com texto zerado,  
   
 

### 01:25:56

   
**Ronaldo Dias:** dá  
**Renan Santos:** porque esse texto zerado não vai rolar, cara. Se a gente não conseguir resolver o Max, tem que tirar lá o  
**Tatiana Nogueira:** Tá ótimo, mas tá uma bosta,  
**Renan Santos:** valor.  
**Tatiana Nogueira:** né? Tinha que ter recebido.  
**Renan Santos:** Não,  
**Ronaldo Dias:** ver. Eu acho que  
**Renan Santos:** mas é que aí pode ser o WhatsApp, né?  
**Ronaldo Dias:** era,  
**Tatiana Nogueira:** Pode ser.  
**Ronaldo Dias:** ó, o K que ele fez foi esse aqui.  
**Renan Santos:** travando.  
**Ronaldo Dias:** Automated campaignes, web hook messages. Ó, first name Ronaldo. A mensagem foi essa e o Arms Contact ID foi esse aqui. Aí depois tem que bater esse esse Hermes contact aqui. Eu tenho sempre eu tenho treta de contato lá no Hermes. É, não sei o que acontece. Eu tenho problema para receber mensagem mesmo, tá? Nesse ponto eu não sou muito parâmetro, mas ele montou aqui. Tem um content aqui que eu não sei, mas pode ser que não tenha realmente nenhum conteúdo que precisa ser enviado, gente. Então, vou seguir pra próxima. Ah, vocês não estão vendo a tela do meu monitor, né, do PC. Vocês estão vendo só o celular, mas acredita em mim,  
**Mateus Alcova:** Isso.  
   
 

### 01:27:16

   
**Ronaldo Dias:** foi o que eu falei, tá? Eu vou seguir  
**Mateus Alcova:** Beleza. Ele tá validando o Pix agora.  
**Ronaldo Dias:** aqui. Hm. Eu recebi o  
**Vinicius Rodrigues:** Segunda  
**Ronaldo Dias:** Pix,  
**Tatiana Nogueira:** É de contrato.  
**Ronaldo Dias:** não é o validação do Pix. Eu acho que demorou mais do que o tempo do load.  
**Vinicius Rodrigues:** vez que isso acontece,  
**Tatiana Nogueira:** Hum.  
**Vinicius Rodrigues:** né, Ronaldo? Porque você já recebeu dois pics um centavo  
**Ronaldo Dias:** É  
**Tatiana Nogueira:** Ó, vai ficar rico,  
**Vinicius Rodrigues:** já.  
**Mateus Alcova:** Mas o tentar novamente não foi,  
**Tatiana Nogueira:** hein?  
**Ronaldo Dias:** boa.  
**Mateus Alcova:** né, pra tela de redirecionamento, não, não. Você teve que dar um Tá,  
**Ronaldo Dias:** Eu tenho que dar um  
**Mateus Alcova:** é,  
**Ronaldo Dias:** refresh.  
**Mateus Alcova:** tem que dar só um bug disso aí, eu acho, pessoal, de tentar de novo aí.  
**Tatiana Nogueira:** É, eu acho que tem que ver isso aí.  
**Mateus Alcova:** M.  
**Tatiana Nogueira:** Não vai ficar confuso pro  
**Ronaldo Dias:** Nossa, e a máscara tá ruim de digitar aqui,  
**Tatiana Nogueira:** cliente.  
**Ronaldo Dias:** hein, no celular.  
**Tatiana Nogueira:** É, esse é o estilo. Vou ter que pegar isso aí.  
   
 

### 01:28:35

   
**Tatiana Nogueira:** Yeah.  
**Ronaldo Dias:** Eh  
**Mateus Alcova:** Nossa,  
**Ronaldo Dias:** M.  
**Mateus Alcova:** mas ele foi para erro direto. Deixa eu ver aqui o que que ele falou no Edgar. Dog  
**Ronaldo Dias:** O teclado muda, é isso que fica esquisito. Quando ele entende que é um alguma outra coisa, ele muda o teclado para número. É, agora eu travei aqui,  
**Mateus Alcova:** quer colocar uma outra chave.  
**Ronaldo Dias:** gente.  
**Mateus Alcova:** Estranho porque ficou sempre redirecionando para erro. Isso aí é um caso para levar pro pessoal lá de user account.  
**Tatiana Nogueira:** Deixa eu ver se eu vou castar aqui. É o André também. Não, eu fou lá, né?  
**Ronaldo Dias:** É o André.  
**Tatiana Nogueira:** Deixa eu ver se o André tá aqui mais fácil.  
**Mateus Alcova:** Ah,  
**Ronaldo Dias:** Será que ele já deu erro e derrubou minha lap?  
**Mateus Alcova:** deixa eu acho que tá,  
**Ronaldo Dias:** Lá tá ativa  
**Mateus Alcova:** senão você ia ser redirecionado,  
**Ronaldo Dias:** ainda.  
**Mateus Alcova:** tá? Eh, deixa eu ver se na PM aqui do do Widgard se tem alguma coisa.  
**Ronaldo Dias:** Eu acho que agora eu fui de base mesmo, viu? Já voltei. M.  
   
 

### 01:30:21

   
**Tatiana Nogueira:** de  
**Mateus Alcova:** Ronaldo, você tomou um erro 500 aqui no bank account.  
**Ronaldo Dias:** Hum.  
**Mateus Alcova:** Deixa eu ver aqui. Row has upidated or deleted by another transaction.  
**Ronaldo Dias:** Eu acho que o ponto foi esse, ó. Eu devo ter, eu, eu recebi o primeiro Pix e acabou o tempo. Aí eu acho que agora ele tá tentando fazer de novo, mas o processo já foi feito antes. E aí ele deve ter algum tipo de conflito.  
**Mateus Alcova:** Hum,  
**Ronaldo Dias:** Eu imagino eu que deve ser  
**Mateus Alcova:** entendi. Ele não conseguiu referenciar,  
**Ronaldo Dias:** isso.  
**Mateus Alcova:** né, o qual que ele deveria deletar.  
**Ronaldo Dias:** Você tá falando que a gente tá no mudo, Tati.  
**Tatiana Nogueira:** Obrigada. Mas é bom ter isso porque senão as pessoas vão ficar roubando um centavo nosso. Vai fazer várias vezes, vai ficar rico de 1 centavo.  
**Ronaldo Dias:** Nossa, hein? Tem tá muito  
**Tatiana Nogueira:** Não, mas isso no banco acontece, né?  
**Ronaldo Dias:** desesperado.  
**Tatiana Nogueira:** Tipo, os gerentes de agência e tal, vai pegando um centavinho ali de cada cliente, ninguém vê e ele fica com dinheirinho. Então pode ter o espertinho que vai fazer isso, vai fazer até uma automação para fazer isso,  
   
 

### 01:31:51

   
**Ronaldo Dias:** É, aizado. Aí é mais possível. Só dando um contexto aqui,  
**Tatiana Nogueira:** entendeu?  
**Ronaldo Dias:** André, eu tava fazendo teste de produção no Mobile, é o primeiro teste no mobile que a gente faria, tá? eh, ponta a ponta em produção. E que que aconteceu, né? Eu coloquei a minha chave Pix, meu CPF bonitinho da Hell, ele colocou o load, ele rodou o load. E aí acabou o tempo de loading. Aí ele deu aquele erro de chave Pix inválida. Nesse meio tempo eu recebi eh o push do banco, falando que eu recebi um Pix de 1 centavo. Eu cliquei no voltar tudo ali, fui pro caí de novo na tela do do dados de pagamento, preenchi o Pix de novo. E aí agora eu só tomo erro. Eu imagino que aí até que eu tava falando antes ali, né? Eu imagino que o que deve ter rolado é que por eu ter sido validado depois  
**Andre Da Silva Cardoso:** Eu  
**Ronaldo Dias:** que o tempo de loading acabou, eh, provavelmente ele não tá aceitando mais o processo porque ele já foi feito em teoria.  
**Mateus Alcova:** É,  
**Ronaldo Dias:** E eu acho que deve ser alguma coisa do tipo.  
**Mateus Alcova:** André, eu tenho log aqui, tá?  
   
 

### 01:32:58

   
**Mateus Alcova:** Que aconteceu? A  
**Andre Da Silva Cardoso:** ia falar isso. Provavelmente a gente não tem um web hook que altera o status,  
**Mateus Alcova:** boa.  
**Andre Da Silva Cardoso:** né? Mas fala Mateus,  
**Mateus Alcova:** Não, tranquilo.  
**Andre Da Silva Cardoso:** perdão.  
**Mateus Alcova:** Só tem um log aqui do do datadog. Eu mando para quem for investigar esse problema, tá?  
**Andre Da Silva Cardoso:** Pode mandar no nosso canal no eu não sei se você tá ou então fazer o seguinte, me tagueia, taguei, é o Kiddo e o eu vou mandar  
**Mateus Alcova:** É,  
**Andre Da Silva Cardoso:** aqui isso,  
**Mateus Alcova:** eu vou mandar no PRC, então.  
**Andre Da Silva Cardoso:** Thiago Kidia a gente, cara. Isso aí não pode. E a gente discutiu, é porque a Érica, vocês não chamaram a Érica porque até porque não tem nada a ver, mas a gente discutiu muito esse problema do Pix. Eles falaram exatamente isso. O Pix é uma coisa que muitas vezes valida depois do tempo  
**Mateus Alcova:** He.  
**Andre Da Silva Cardoso:** limite,  
**Ronaldo Dias:** Talvez o tempo limite maior mitiga um pouco também,  
**Andre Da Silva Cardoso:** entendeu?  
**Ronaldo Dias:** tá?  
**Tatiana Nogueira:** É isso.  
   
 

### 01:34:00

   
**Andre Da Silva Cardoso:** Mitiga um pouco,  
**Ronaldo Dias:** Talvez curto prazo não resolve,  
**Tatiana Nogueira:** No.  
**Andre Da Silva Cardoso:** mas não vai resolver todos os problemas. Eh, eu, essa é a minha preocupação. Eu falei,  
**Ronaldo Dias:** né?  
**Andre Da Silva Cardoso:** eu falei justamente isso. Falei, cara, por isso que a gente até tava discutindo, não sei se o Rena vai lembrar, a gente falou sobre o orquestrador, como que o orquestrador ia trabalhar com isso, né? Porque o PR o ele vai continuar a esteira enquanto tá esperando a resposta do Pix. Pix validou, eu eu dou um update na na lá nos status dizendo: "Olha, tá validado o Pix, entendeu? mais para frente, você pode continuar esteira sem o Pix está validado efetivamente.  
**Ronaldo Dias:** Aí acho que só um outro ponto, eh, menos crítico, mas eu acho que é algo válido a gente ver também, tá? Ó, repara no meu teclado, ó. Eu vou começar a digitar meu CPF, tá? 367 932  
**Andre Da Silva Cardoso:** M.  
**Ronaldo Dias:** 198.  
**Tatiana Nogueira:** Não vai dar problema agora.  
**Ronaldo Dias:** Ah, só deu.  
**Tatiana Nogueira:** Ah,  
**Ronaldo Dias:** Você viu que meu teclado mudou?  
   
 

### 01:35:04

   
**Ronaldo Dias:** Ele virou teclado numérico.  
**Andre Da Silva Cardoso:** Putz.  
**Ronaldo Dias:** Aí é ruim porque sei lá, eu pode ser que eu que sou um usuário meio estranho, mas ele tava, ele entendeu naquele momento que era um telefone até aí tranquilo, tá transitando. Mas trocar o teclado nesse ponto não é a vantagem, porque me quebra que eu tô na digitação, de repente, pá, meu teclado mudou.  
**Andre Da Silva Cardoso:** Não, não é só isso. O teclado não deveria mudar ponto porque agora porque agora a gente pode colocar CNPJ alfa numérico. Então, por mais que seja um caso só, cara, não vou ficar checando se o cara, eu acho que eu deixaria o teclado alfa numérico ponto.  
**Ronaldo Dias:** sempre o teclado padrão. É menos crítico,  
**Andre Da Silva Cardoso:** É,  
**Ronaldo Dias:** mas é legal da gente ver,  
**Andre Da Silva Cardoso:** mas pontos de atenção,  
**Ronaldo Dias:** tá?  
**Renan Santos:** Aceita a chave  
**Ronaldo Dias:** É,  
**Andre Da Silva Cardoso:** sim.  
**Ronaldo Dias:** na verdade não,  
**Renan Santos:** aleatória.  
**Ronaldo Dias:** a gente não aceita, só aceita CPF, telefone e e-mail, tá? Ele tem que tá diretamente ligado à pessoa, tem que ser uma chave perene.  
**Renan Santos:** Pô, poderia tá na descrição ali, então, cara, que é só esses três, né? Porque tem,  
   
 

### 01:36:00

   
**Ronaldo Dias:** É.  
**Renan Santos:** não, não sei, não é tão comum, mas tem quem usa. Tem e-mail também que você pode usar, tem,  
**Ronaldo Dias:** Ah, não.  
**Renan Santos:** se eu não me engano.  
**Ronaldo Dias:** E-mail pode. E-mail, telefone e  
**Renan Santos:** Ah, não. É, então só o fato de usar e-mail já não faz sentido de morder a  
**Ronaldo Dias:** CPF.  
**Andre Da Silva Cardoso:** Exatamente. Não faz sentido. É, não, não.  
**Renan Santos:** panj.  
**Andre Da Silva Cardoso:** Péssimo, péssimo o que eu quero dizer no sentido de que péssimo que a gente não conseguiu pegar isso. Mas cara, vamos levar isso em consideração. Sim, por favor.  
**Ronaldo Dias:** Eh, pro curtíssimo prazo, cara, sugestão, tá, tá bem curto o tempo. Se a gente colocar o o tempo do nosso outro loading, ele tá 1 minuto, se eu não me engano. Eu acho que daria para colocar 1 minuto aqui. É o tempo máximo que o usuário esperaria na tela. mitiga um pouco e a gente ganha tempo para uma solução mais definitiva.  
**Andre Da Silva Cardoso:** Uhum.  
**Tatiana Nogueira:** E se for mais rápido,  
**Ronaldo Dias:** Que que vocês acham?  
   
 

### 01:36:47

   
**Andre Da Silva Cardoso:** Tá.  
**Tatiana Nogueira:** sai do loading, né?  
**Ronaldo Dias:** Se for mais rápido, ele sai do loading.  
**Tatiana Nogueira:** Tá  
**Ronaldo Dias:** Isso acontece. Eu não espera até o final para seguir.  
**Tatiana Nogueira:** bom.  
**Ronaldo Dias:** M.  
**Andre Da Silva Cardoso:** Tá  
**Tatiana Nogueira:** Você consegue direcionar aí,  
**Andre Da Silva Cardoso:** beleza.  
**Tatiana Nogueira:** André, por favor?  
**Andre Da Silva Cardoso:** Consigo. Tá, tá fazendo o resumo da reunião que é, inclusive eu passo, já dou forward pra galera, falei: "Pessoal, olha, aconteceu isso, isso isso. A gente pegou essas essas situações aqui. A gente teve que fazer uma parada parecida em no C, tá? a gente teve que aumentar o tempo que tava de time out com o com a Credere, justamente por causa desse tipo de situação, mas a eh num primeiro momento a gente vai aumentar o tempo, vai botar no backlog o o a análise para fazer um um callback e trocar o a parte do Pix para não ter mais não alterar o o teclado. Teoricamente ele não deveria nem ter alterado,  
**Ronaldo Dias:** É,  
**Andre Da Silva Cardoso:** tá? Eu não sei nem como é que ele fez isso para ser honesto.  
**Renan Santos:** ele deve trocar o type do input, no campo ali, cara.  
   
 

### 01:37:55

   
**Andre Da Silva Cardoso:** Pô, mas cara,  
**Ronaldo Dias:** é,  
**Andre Da Silva Cardoso:** trocar taque de input é é não é uma  
**Renan Santos:** Não faz sentido.  
**Ronaldo Dias:** é que deve tá deve tá associado à máscara.  
**Andre Da Silva Cardoso:** parada pode  
**Renan Santos:** É, pode ser que a máscara force esse,  
**Ronaldo Dias:** Troca a máscara, troca o troca o tipo de  
**Andre Da Silva Cardoso:** ser.  
**Renan Santos:** porque se ele mandar,  
**Andre Da Silva Cardoso:** É, se for  
**Renan Santos:** se ele mudou pro typel,  
**Andre Da Silva Cardoso:** a  
**Ronaldo Dias:** input.  
**Renan Santos:** que não tem type CPF nem nada assim, né? Tipo, e o number não funciona, mas o Typeet existe, ele ele faz isso,  
**Andre Da Silva Cardoso:** Entendi.  
**Renan Santos:** tá?  
**Andre Da Silva Cardoso:** Tá. É, vou ter que levar isso em consideração.  
**Ronaldo Dias:** Aí, qual que é o ponto, André? a gente estava querendo colocar em prod para um público rápido ali, um teste rápido do público real, eh, à tarde. Eh, então por isso eu iria numa solução talvez mais menos definitiva até mas mais curto prazo pra gente poder ligar. Se for só aumentar o tempo e resolve. Se o pessoal der uma analisada e mitiga, eu acho que já daria pra gente talvez fazer essa mudança e acompanhamos enquanto a gente  
   
 

### 01:38:45

   
**Andre Da Silva Cardoso:** Beleza.  
**Ronaldo Dias:** trabalha numa um pouco mais definitivo ali, tá? Se vocês vem que vai ser algo mais complexo que pode afetar essa nossa janela e  
**Andre Da Silva Cardoso:** Beleza.  
**Mateus Alcova:** M.  
**Ronaldo Dias:** muito testar as três, né? Ligar as três, foi isso que a gente combinou, né, galera?  
**Andre Da Silva Cardoso:** Três.  
**Ronaldo Dias:** As três,  
**Andre Da Silva Cardoso:** Tá show.  
**Ronaldo Dias:** tá? Então, se até lá vocês conseguirem, ia ser show de bola.  
**Andre Da Silva Cardoso:** Não,  
**Ronaldo Dias:** Eu,  
**Andre Da Silva Cardoso:** eu  
**Ronaldo Dias:** eu, cara,  
**Andre Da Silva Cardoso:** vou  
**Ronaldo Dias:** foi pouquíssimo segundo depois eu recebi o push, cara. Eu acho que era, se esperasse um pouco a mais,  
**Andre Da Silva Cardoso:** não. Mesmo assim.  
**Ronaldo Dias:** teria dado certo, tá?  
**Andre Da Silva Cardoso:** Sim.  
**Mateus Alcova:** Eh,  
**Andre Da Silva Cardoso:** Não,  
**Ronaldo Dias:** Tanto que eu testei várias vezes e deu  
**Andre Da Silva Cardoso:** não é,  
**Ronaldo Dias:** bom.  
**Andre Da Silva Cardoso:** não é, mas por mais que seja um caso, como é que é o nome? Extremo, a gente tem que levar isso em consideração, cara. Eu eu acho, pelo menos,  
**Ronaldo Dias:** Ó, o Kid já tá  
   
 

### 01:39:33

   
**Andre Da Silva Cardoso:** porque a experiência porque quando falha, porque quando o problema maior é quando falha,  
**Ronaldo Dias:** olhando.  
**Andre Da Silva Cardoso:** não é uma coisa chata, é uma coisa que vai impedir você de continuar, entendeu? Então, eu acho que é  
**Ronaldo Dias:** Ou se foi, se vem um 409 ali,  
**Andre Da Silva Cardoso:** essencial,  
**Ronaldo Dias:** significa que é um conflito, né, que já rolou a validação. Pode ser que seja só entender que tá resolvido e deixar seguir, né? Eh, mas aí o Quido já viu a mensagem do Mateus?  
**Andre Da Silva Cardoso:** isso já respondeu, inclusive eu vou  
**Ronaldo Dias:** Aí vocês avaliam. Eu acho que esse é o mais crítico, tá? O da máscara menos impactante. Acho que é coisa que a gente pode evoluir depois.  
**Andre Da Silva Cardoso:** 100 em termos de prioridade é esse sim.  
**Ronaldo Dias:** Belê.  
**Andre Da Silva Cardoso:** Beleza, qualquer coisa a gente continua falando. Eu vou dar um update aqui para eles e vou pedir pra gente priorizar isso ao máximo agora, principalmente esse do time  
**Ronaldo Dias:** Fechou, fechou. Aí a gente acabou,  
**Andre Da Silva Cardoso:** out  
**Ronaldo Dias:** acho que não colocando vocês também. Acho que será que é legal nesse nosso teste em prod de acompanhamento em  
   
 

### 01:40:38

   
**Andre Da Silva Cardoso:** com certeza da equipe.  
**Ronaldo Dias:** prod?  
**Andre Da Silva Cardoso:** Com certeza. Eu não vou conseguir. Eu provável, é bem possível que eu não consiga por causa do, eu tenho mesmo one ones com a equipe do México,  
**Ronaldo Dias:** Aham.  
**Andre Da Silva Cardoso:** entendeu?  
**Ronaldo Dias:** Ah, mas acho que vale mais o Davidin até,  
**Andre Da Silva Cardoso:** Mas é a partida,  
**Ronaldo Dias:** né? Tá lá o o David ou Kido.  
**Andre Da Silva Cardoso:** com certeza. Com certeza. Os dois,  
**Ronaldo Dias:** Talvez não precisa nem tá precisa nem estar na cal necessariamente se não quiser.  
**Andre Da Silva Cardoso:** eu colocaria os dois.  
**Ronaldo Dias:** Tipo, é mais para saber que tá no ar, a gente talvez avisar todo mundo que tá no ar e ficarem de olho pelo  
**Renan Santos:** Ah,  
**Ronaldo Dias:** menos.  
**Andre Da Silva Cardoso:** Beleza.  
**Renan Santos:** eu tô marcando muita gente como opcional, cara. Mas nem sempre fica claro, tá? Para as pessoas como opcional. Vou deixar na descrição da agenda ali, tá? Que eu tô colocando bastante gente. Vai durar algum tempo. É, é mais para eles terem contexto se eventualmente a gente precisar de aula.  
**Andre Da Silva Cardoso:** Sim.  
**Renan Santos:** É o que de quem?  
   
 

### 01:41:27

   
**Andre Da Silva Cardoso:** E o David  
**Renan Santos:** Desculpa.  
**Andre Da Silva Cardoso:** Alves,  
**Ronaldo Dias:** E acho que é bom.  
**Renan Santos:** Ah, eu vou colocar todos então. Tá.  
**Ronaldo Dias:** É  
**Andre Da Silva Cardoso:** se quiser botar a Érica. Por causa da experiência,  
**Ronaldo Dias:** o  
**Andre Da Silva Cardoso:** esse negócio da do Pix,  
**Renan Santos:** Lucas  
**Andre Da Silva Cardoso:** por exemplo, ela pode ter, ela poderia ter pego, talvez,  
**Ronaldo Dias:** É,  
**Andre Da Silva Cardoso:** entendeu?  
**Ronaldo Dias:** a gente habilitou 100% da gravação. Depois até para para mostrar a gravação,  
**Andre Da Silva Cardoso:** Ah,  
**Ronaldo Dias:** hein? Hein, Mat,  
**Andre Da Silva Cardoso:** boa.  
**Ronaldo Dias:** será que a gente consegue pegar minha gravação lá?  
**Mateus Alcova:** Ô, verdade. Deixa eu dar uma olhadinha  
**Renan Santos:** legal.  
**Mateus Alcova:** aqui.  
**Ronaldo Dias:** Que aí pode até ficar mais fácil de tangibilizar.  
**Andre Da Silva Cardoso:** Seria útil para caramba.  
**Ronaldo Dias:** Você tá lutando para explicar aqui o que aconteceu,  
**Andre Da Silva Cardoso:** Sim.  
**Ronaldo Dias:** às vezes o vídeo mostra bem.  
**Renan Santos:** Nossa, cara, eu vou eu vou gerar um grupo core components completo lá, tá? Porque ficar lembrando de cada um aqui que é que é f\*\*\* corp completo porque tem times que não estão envolvidos, né, cara?  
   
 

### 01:42:15

   
**Renan Santos:** Tem tem seguros,  
**Ronaldo Dias:** É,  
**Renan Santos:** tem components lá,  
**Ronaldo Dias:** gente,  
**Renan Santos:** talvez um do projeto.  
**Andre Da Silva Cardoso:** Sim.  
**Ronaldo Dias:** eu só tô atrasado pra próxima. Belê,  
**Renan Santos:** Beleza, Ronaldo,  
**Andre Da Silva Cardoso:** Beleza.  
**Ronaldo Dias:** foi mal aí.  
**Andre Da Silva Cardoso:** Tá lá.  
**Ronaldo Dias:** Falou.  
**Renan Santos:** valeu pela pelo teste.  
**Andre Da Silva Cardoso:** Não,  
**Ronaldo Dias:** M.  
**Andre Da Silva Cardoso:** tranquilaço.  
**Renan Santos:** Não sei se ele vai lembrar de sair do celular também.  
**Andre Da Silva Cardoso:** Beleza.  
**Mateus Alcova:** No. Lembrou, lembrou.  
**Renan Santos:** Броле  
**Andre Da Silva Cardoso:** Beleza, cara. Eu vou avisar o pessoal agora. Eh, eu tenho que ir no médico agora rapidinho, só para dar uma olhada nesse olho aqui, mas 1 e meu eu espero no máximo tá de volta. Beleza?  
**Mateus Alcova:** Beleza, valeu, André.  
**Andre Da Silva Cardoso:** Valeu, pessoal. Até mais.  
**Mateus Alcova:** Valeu.  
**Andre Da Silva Cardoso:** Yeah.  
**Vinicius Rodrigues:** Rina,  
**Mateus Alcova:** M.  
**Vinicius Rodrigues:** sobre o ponto da comunicação lá, cara, eh, é o que eu falei mesmo, tá? A trigger para comunicação é em cima do evento de proposal playing plan completed, porém a informação que esperada esperada do do Max approved lá, ela vem em outro evento que é o de lapizada.  
   
 

### 01:43:17

   
**Vinicius Rodrigues:** Então a triga fica retentativa, tá? Então eventualmente eh então mais tarde esse evento da lapa atualizada chega e quando e quando a gente retentar a informação já deveria estar disponível.  
**Renan Santos:** Ô, cara, eu não te avisei de desculpa te cortar,  
**Vinicius Rodrigues:** Porém  
**Renan Santos:** mas eu te mandei um PR aqui que o Aurélio fez a correção, tá?  
**Vinicius Rodrigues:** agora,  
**Renan Santos:** É esse a última mensagem que eu mandei aqui,  
**Vinicius Rodrigues:** ah,  
**Renan Santos:** no chat,  
**Vinicius Rodrigues:** desculpa. Ah,  
**Renan Santos:** foi mal.  
**Vinicius Rodrigues:** Vini mandou @vini ali.  
**Renan Santos:** É que é que é que a roupa aqui não funciona,  
**Vinicius Rodrigues:** Ah, ótimo.  
**Renan Santos:** não serve para nada.  
**Vinicius Rodrigues:** Deixa eu ver se o que ele fez é o que eu tô imaginando aqui.  
**Renan Santos:** Mas é não é separado,  
**Vinicius Rodrigues:** Tem que renomear o atributo,  
**Renan Santos:** cara. É separado mesmo.  
**Vinicius Rodrigues:** né?  
**Renan Santos:** O que o que aquela é user tracker vai pro user tracker. Ele fez numa outra estrutura que é o que vai pro pro custom. Ele até me falou que tem que tá uma m\*\*\*\*  
**Vinicius Rodrigues:** Tá.  
**Renan Santos:** isso aí. Tem que dar um jeito de unificado aí.  
   
 

### 01:43:59

   
**Vinicius Rodrigues:** Tá, não tá bom mesmo. Não, boa. Ah,  
**Renan Santos:** Tá.  
**Vinicius Rodrigues:** maravilha. Então, é só tem uma diferença, tá? Ele tá mandando como max approve total value e lá na lá na régua é esperado max low amount.  
**Renan Santos:** Ah, mas daí a gente muda na regra, cara.  
**Vinicius Rodrigues:** Ah, na régua.  
**Renan Santos:** Muda na na regra.  
**Vinicius Rodrigues:** Beleza. Boa.  
**Renan Santos:** Você você tem acesso à produção.  
**Mateus Alcova:** M.  
**Vinicius Rodrigues:** Tem sim,  
**Renan Santos:** É, muda lá. Depois a gente avisa. Deve ser simples de mudar, né? Ou de pensar.  
**Vinicius Rodrigues:** cara. É,  
**Renan Santos:** É só é melhor falar para  
**Vinicius Rodrigues:** então fala para Yasmin, né? Tipo, ó, o nome é o nome do campo é é o que o Ronaldo tá mandando,  
**Renan Santos:** ela.  
**Vinicius Rodrigues:** o que o que o Aurélio tá mandando aí. Tá.  
**Renan Santos:** É, put,  
**Vinicius Rodrigues:** Como é que  
**Renan Santos:** eu queria pegar uma com  
**Vinicius Rodrigues:** você  
**Renan Santos:** ela.  
**Vinicius Rodrigues:** tá te mandando aí o nome do campo que o Aurélio definiu e a régua que tem que ser ajustada?  
   
 

### 01:45:28

   
**Renan Santos:** Ah. Marque, avisei o Silvio e o Gustavo ali. E agora parte chata, cara. mandar uma mensagem no canal lá para todo mundo ficar ciente do teste. Se puder revisar o PR do hor lá também, cara,  
**Vinicius Rodrigues:** Sim, sim. Olhando  
**Renan Santos:** porque eu eu basicamente só aproveito, tá? Eu dei uma olhada rápida só para bater os nomes ali, né?  
**Vinicius Rodrigues:** aqui.  
**Renan Santos:** M.  
**Mateus Alcova:** que o Data Dog não subiu ainda o replay, cara. Estranho.  
**Renan Santos:** Será que não pegou?  
**Mateus Alcova:** Hum. Muito estranho,  
**Renan Santos:** Deveria ter um só e deveria ser do Ronaldo.  
**Mateus Alcova:** né?  
**Renan Santos:** Ah, um só não, né? Porque já tinha regra em produção com 20 lá, né? Talvez tenha, mas de hoje é só ele. Tá olhando pro  
**Mateus Alcova:** Exato. Em pró,  
**Renan Santos:** mesmo?  
**Mateus Alcova:** eu dá para ver aqui os erros, por exemplo, ó. E quando eu clico no Ó lá, ó, dá para dar play nos nos exemplos, né?  
**Renan Santos:** É, o que tem play, ele é vídeo normalmente, porque tem aquele playzinho do  
   
 

### 01:47:28

   
**Mateus Alcova:** Isso, isso.  
**Renan Santos:** lado.  
**Mateus Alcova:** Mas ele não fica aí. Foi  
**Renan Santos:** É que às vezes ele fica,  
**Mateus Alcova:** aqui.  
**Renan Santos:** ele considera que ainda tá em andamento, cara. Ele não deixa você assistir a  
**Mateus Alcova:** A gravação é muito estranho, cara. Ele não fechou a gravação completa.  
**Renan Santos:** gravação.  
**Mateus Alcova:** Ela tá fracionada assim, digamos. Mas eu consigo voltar e ver o fluxo inteiro. Mandar aqui para vocês verem.  
**Renan Santos:** Tá, eu ia tentar chegar lá e tá muito lerd aqui para mim.  
**Mateus Alcova:** Mas foi chato achar, viu? Não ficou num menu fácil de acesso.  
**Renan Santos:** Como é que é o nome do Dev ali de contrato mesmo lá? A gente chama às vezes é Natã.  
**Vinicius Rodrigues:** Não.  
**Renan Santos:** Boa.  
**Mateus Alcova:** Nat.  
**Renan Santos:** Tava com o nome do outro que não é do Sul, né?  
**Vinicius Rodrigues:** Boa. Vou ainda almoçar, tá? Então, até mais tarde, então, gente.  
**Mateus Alcova:** Valeu, mano.  
**Vinicius Rodrigues:** Valeu. Até mais. Так.  
**Mateus Alcova:** Tá.  
   
 

### 01:48:28

   
**Renan Santos:** Beleza.  
**Mateus Alcova:** Ah, legal. Ah, dá para ver tudo, cara. Muito bom.  
**Renan Santos:** É um pouco em teoria campo campo digitável ele coloca os asteriscos, né?  
**Mateus Alcova:** Aham.  
**Renan Santos:** Não mostraria.  
**Mateus Alcova:** Lá, Renan. Ó lá, ó. Envia uma foto frente e verso do seu doc de de identificação. Eh,  
**Renan Santos:** Ele pediu frente vera,  
**Mateus Alcova:** eh, aí, mas aí na hora lá,  
**Renan Santos:** então  
**Mateus Alcova:** tipo, mas é frente e verso,  
**Renan Santos:** é,  
**Mateus Alcova:** né?  
**Renan Santos:** a gente fala que é sempre frente verso e o SDK decide que não era lá, né?  
**Mateus Alcova:** Ele decidiu coisas aleatórias.  
**Renan Santos:** Ah, pegou do lad, que massa. Ele pegou a gravação desde o ladit lá. Eh, conta oferta oferta oferta oferta. Não, certo. Oferta. Isso que eu quero ver se todos processos dados. Beleza. Caiu para oferta. Ficou um pouco parado em oferta porque a gente tava testando, falando de outras coisas. retomou, selecionou uma oferta, foi paraa identidade.  
   
 

### 01:49:55

   
**Renan Santos:** É, envia uma foto diversa no seu documento de indicação por ano ser regist com até 10 anos de emissão. Beleza? Aí passou pela saga ali de ó o texto deles lá já é diferente cara, da STK, ó. envie documento, CNH ou sim digital um arquivo único do formato PDF com o tamanho máximo.  
**Mateus Alcova:** Iso.  
**Renan Santos:** Então é meio ruim que a gente tá falando RG lá e aqui fala que não, aqui não tem RG de escrito, sabe?  
**Mateus Alcova:** Entendi.  
**Renan Santos:** E eu tenho não tenho certeza se ele aceita. Se a gente botar um RG, se ele vai aceitar.  
**Mateus Alcova:** É, então, exato,  
**Renan Santos:** É porque ele tá falando que tem CCNH ou sim  
**Mateus Alcova:** né?  
**Renan Santos:** aqui.  
**Mateus Alcova:** O próprio texto da introdução já quebra, né?  
**Renan Santos:** É o cuidado com esses vídeos aqui do DataD. que é tipo, por exemplo, ele vai renderizar uma imagem que é a foto do documento ali. Deixa eu ver. O DataDog identificou automático o que que tá rolando, porque ele ele agrupou por setores, né?  
**Mateus Alcova:** Sì.  
**Renan Santos:** Esse do documento, tá? Documento em biometrical verification.  
   
 

### 01:51:06

   
**Mateus Alcova:** Olha,  
**Renan Santos:** A gente não passa isso, né? Ele faz capítulos, né? Tipo, primeiro capítulo, personal and vehicle details. O segundo offer selection and authentication. Ele pegou ATP, provavelmente.  
**Mateus Alcova:** cara,  
**Renan Santos:** Document biometric e daí bank details insisting errors.  
**Mateus Alcova:** é cara uma fit bem completa.  
**Renan Santos:** Ah, cara, o SDK esconde, tá? Quando ele tá com a câmera lá, a gravação não pega. Quando ele tá com a câmera filmando, a gração não pega,  
**Mateus Alcova:** Muito massa, né?  
**Renan Santos:** menos mal.  
**Mateus Alcova:** Muito massa,  
**Renan Santos:** Vamos ver. A bimetria foi mais rápida aqui, acho.  
**Mateus Alcova:** velho.  
**Renan Santos:** Ó, ele pegou um fotográfico do documento, mas ele não mostra a imagem do documento. Boa. Geometria, eu imagino que também seja o mesmo  
**Mateus Alcova:** Isso vai ser bom, cara. a gente vai conseguir avaliar bastante o usuário no no fluxo.  
**Renan Santos:** ponto.  
**Mateus Alcova:** Muito legal  
**Renan Santos:** Performance Diagnostics 47 isses aqui de  
**Mateus Alcova:** o datog.  
**Renan Santos:** performance,  
**Mateus Alcova:** Caraca. Op. Deixa eu ver.  
   
 

### 01:52:14

   
**Renan Santos:** mas que não deve ser nada sério,  
**Mateus Alcova:** É,  
**Renan Santos:** cara.  
**Mateus Alcova:** deve ser os erros que é retornado. Eh, deixa eu ver  
**Renan Santos:** Pode  
**Mateus Alcova:** aqui.  
**Renan Santos:** ser.  
**Mateus Alcova:** Cara, isso aqui é uma quest Ah, tá, ó. É tudo Elecou uma coisa com a outra, ó.  
**Renan Santos:** pega des uniforme,  
**Mateus Alcova:** O é exato, mano. Mas olha,  
**Renan Santos:** né?  
**Mateus Alcova:** dá dá até medo dos links, cara, que ele bloqueou com CSP, ó, MCP Prod, um link nada a ver. Isso aqui é tudo analytics, velho,  
**Renan Santos:** Uhum.  
**Mateus Alcova:** que tá injetando, né,  
**Renan Santos:** Sim. Nossa, for é um monte cara,  
**Mateus Alcova:** mano?  
**Renan Santos:** é um monte de coisa que  
**Mateus Alcova:** Olha is Olha o quanto, cara. Meu Deus.  
**Renan Santos:** já  
**Mateus Alcova:** Aí os nossos só foi erro mesmo do 5 spa que é 409 ali e tal e  
**Renan Santos:** boa. Dados do  
**Mateus Alcova:** erro.  
**Renan Santos:** pagamento.  
**Mateus Alcova:** Ô, ô, Renan, sabe o que eu ia te perguntar, mano? Eh, sobre o Code Clim, você tem acesso ao meu perfil lá agora ou não?  
**Renan Santos:** Passei a ter, cara. Essa semana eu consegui fazer o  
**Mateus Alcova:** passou. Tá, eu tô preocupado com uma questão só,  
**Renan Santos:** esquenão.  
**Mateus Alcova:** cara. Todos meus líders anteriores, os últimos, vamos chutar uns três últimos ali, eh, a gente não tinha essa recorrência.  
**Renan Santos:** Deixa eu, deixa eu parar,  
**Mateus Alcova:** Oi.  
**Renan Santos:** deixa eu parar aqui só um pouquinho para não ficar no resumo aqui que daí um dependendo do que a gente falar. Yeah.  
   
 

### A transcrição foi encerrada após 01:53:59

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr