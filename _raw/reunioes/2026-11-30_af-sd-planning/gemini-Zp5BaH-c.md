# **ð Observações**  

 nov. 30, 2026

## **\<AF-SD\> Planning**

convidado [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjExMzBUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?usp=drive_web&tab=t.l337bp6lek6n) 

  
  

### **Resumo**

Revisão operacional cobriu automação de PRs e segurança por design, com testes pilotos definidos para migração de interfaces  
  
**Funcionário virtual e segurança**  
O funcionário virtual atingiu a marca de 100 PRs verdes por dia, priorizando segurança e análise de código por inteligência artificial. A adoção de segurança por design tornou obrigatórios aspectos protetivos no fluxo de desenvolvimento.  
  
**Desafios do Lemonpie**  
A proposta de designers abrirem PRs para migração ao Lemonpie gerou debate sobre o acoplamento entre interface e regras de negócio. O produto Rentals foi definido como piloto para testes práticos de complexidade visual.  
  
**Rollback automático e telemetria**  
Testes de rollback automático ocorrerão em ambiente de staging, utilizando um canal centralizado no Slack para notificações. A configuração da telemetria foi concluída, restando apenas a execução de scripts.

  
  

### **Decisões**

## **Alinhada**

  - **Reordenação de prioridades do zelador** A ordem de prioridade de execução do zelador foi alterada para focar primeiro em segurança, itens do semgrep, DP da bot, falhas de código e, por fim, testes e refatoração.
  - **Inclusão de segurança por design no fluxo** O aspecto de segurança foi incorporado ao fluxo de desenvolvimento para se tornar um requisito obrigatório na implementação de código.
  - **Implementação da revisão de código em camadas** Foi estabelecida a implementação de uma arquitetura de revisão em camadas, dividida em ondas de segurança, arquitetura e design, para rodar em modo de avaliação.
  - **Definição do Rentals como piloto de migração** O produto Rentals foi definido como o projeto piloto inicial para testar o fluxo de migração de telas para o design system Lemon Pie.
  - **Ativação do rollback automático em produção** O rollback automático será ativado diretamente em ambiente de produção em 10 a 20 repositórios em modo de monitoramento sem comunicação prévia aos times para coleta rápida de dados.
  - **Centralização de canal de rollback no Slack** As notificações de rollback automático serão centralizadas em um único canal do Slack utilizando marcações automáticas baseadas no catálogo de recursos.
  - **Ativação faseada do revisor de código** O revisor de código (Shi) será ativado de forma faseada nos repositórios, sendo tier 3 no dia, tier 2 na quarta-feira e tier 1 na próxima segunda-feira.

  
  

### **Próximas etapas**

  - \[Daniel Gonçalves\] Implementar Security by Design: Incorporar obrigatoriedade de aspectos de segurança no fluxo de desenvolvimento.
  - \[Aleff Alves Porto\] Finalizar Revisão Camadas: Concluir as três ondas da revisão em camadas e avaliar os resultados em modo shadow.
  - \[Karoline Benatti\] Compartilhar Lista Repositórios: Enviar a lista de repositórios mapeados e priorizados para análise do Aurelio.
  - \[Karoline Benatti, Raul\] Realizar Migração Piloto: Executar teste de migração no projeto Rentals e definir padrões de front-end com a tribo.
  - \[Mateus Teixeira Castro\] Configurar Rollback Automático: Implementar o rollback automático em modo shadow para 10 a 20 repositórios.
  - \[Mateus Teixeira Castro\] Criar Canais Notificação: Estabelecer canais no Slack para cada time receber status do bot de rollback.
  - \[Mateus Teixeira Castro\] Verificar Propriedade Rollback: Validar se a ação do sistema Creditor permite a configuração do modo shadow para rollback.
  - \[Aurelio Saraiva\] Configurar canais rollback: Configurar a criacao automatica de canais para rollback no GitHub utilizando o catalogo de recursos e estrutura de times. O objetivo e evitar a multiplicidade de canais e garantir notificacoes precisas aos times responsaveis.
  - \[Aurelio Saraiva\] Habilitar classificador risco: Habilitar o uso de classificador de risco em pull requests e integrar o Type Safe ao Request Analyzer para analise nao deterministica. Finalizar a contratacao e configuracao com os times de compras e Inteligencia Artificial.
  - \[Aurelio Saraiva\] Habilitar revisor codigo: Habilitar o uso do revisor de codigo em repositorios tier 3, tier 2 e tier 1 de forma faseada durante a semana. Seguir o cronograma de liberacao gradual para evitar impactos de performance.
  - \[Karoline Benatti\] Avaliar padronizacao templates: Enviar o levantamento de padronizacao de templates para os membros do time avaliarem. Solicitar feedback sobre a viabilidade do conteudo apresentado no card de spike.
  - \[Mateus Teixeira Castro\] Cobrar telemetria Security: Cobrar o time de Security sobre a execucao dos scripts de telemetria via MDM. Validar o funcionamento das chaves do Datadog inicialmente nas maquinas de teste para posterior disparada geral.

  
  

### **Detalhes**

**Status do Funcionário Virtual e Aumento da Vazão**: Aurelio Saraiva relatou que o funcionário virtual atingiu a marca de cem PRs verdes por dia ([00:00:16](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.jugop579q3x9)). Houve um aumento na vazão para processar três repositórios em paralelo, priorizando itens como Semgrep, DBOT, falhas de segurança no código (como login com dados PII), e por último testes e refatoração ([00:02:55](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.j4pirq2uimgq)).

-----

**Implementação de Segurança por Design**: Daniel Gonçalves mencionou uma conversa com Will sobre a adoção de "security by design", tornando obrigatórios aspectos de segurança no fluxo de desenvolvimento, de maneira análoga ao fluxo de observabilidade por design ([00:02:55](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.j4pirq2uimgq)). Aurelio Saraiva acrescentou que a revisão manual de código está deixando de ocorrer para cerca de oitenta por cento dos PRs, com a análise sendo delegada a agentes de inteligência artificial ([00:04:22](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.z5x7v92rw5q3)).

-----

**Validação Automatizada de Bibliotecas**: Aurelio Saraiva apontou que revisões manuais tradicionais falhavam em verificar vulnerabilidades críticas em bibliotecas adicionadas aos projetos. Esse processo passou a ser executado por inteligência artificial para superar limitações humanas associadas à carga cognitiva e ao cansaço mental. Daniel Gonçalves comunicou a ausência temporária de Manu em virtude de licença médica por questões de saúde ([00:05:43](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.8k3u2ou4chh5)).

-----

**Evolução do Fluxo Agêntico e Revisão em Camadas**: Daniel Gonçalves revisou o progresso do fluxo agêntico, abrangendo desde a definição de KPIs e entrega de recursos até a geração de dados de telemetria por ferramentas como Mixpanel, além de melhorias no processo de prototipagem, branches \`next\`/\`main\`, e Hypercare ([00:06:59](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.vvpo55ljbgrv)). Aleff Alves Porto detalhou a revisão em camadas estruturada em ondas: a onda zero voltada para o setup, a onda um focada em segurança com o uso do Semgrep, a onda dois em arquitetura avaliando ADRs, e a onda três em design direcionada a componentes de frontend com Lemonpie ([00:09:43](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.u1x4fruqp42g)).

-----

**Desafios na Adoção do Sistema de Design Lemonpie**: Daniel Gonçalves propôs avaliar a possibilidade de designers abrirem PRs para migração de telas para o Lemonpie, visto que essas alterações supostamente não alteram regras de negócio ([00:12:16](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.vvchb44n6ix9)). Aurelio Saraiva argumentou que a interface e as regras de negócio estão profundamente acopladas, citando impactos em código TypeScript e testes de interface que quebram devido a mudanças estruturais no HTML ([00:15:11](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.7txqcteqsvpv)). Além disso, o classificador automatizado não consegue distinguir se alterações em código contêm regras de negócio, tornando indispensável a validação por engenheiros ([00:16:16](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.d5a9gsins48j)).

-----

**Planejamento de Pilotos para Migração de Interfaces**: Karoline Benatti explicou a estrutura de layout base do Lemonpie e o uso de regras de negócio para exibição de componentes ([00:18:19](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.8kakez2yztti)). Aurelio Saraiva recomendou testes práticos em uma aplicação específica para mensurar a complexidade antes de tentar qualquer automação em larga escala ([00:22:17](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.dkdctcpb35a5)). Karoline Benatti propôs utilizar o produto Rentals como piloto por se tratar de um escopo de menor prioridade na Creditas ([00:25:32](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.833l0gpozppu)). Aurelio Saraiva advertiu que fluxos de Acquisition são altamente sensíveis a variações visuais que afetam conversão e performance de marketing ([00:26:26](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.j05ucw8s2l84)), sugerindo também o Autofin como alternativa ([00:27:27](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.z74shwrhjr0q)), e apontou a necessidade de um fórum de frontend para unificar diretrizes e ADRs de componentes ([00:28:36](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.u3f9qrta94c7)).

-----

**Configuração Inicial do Rollback Automático**: Mateus Teixeira Castro apresentou o andamento das configurações de Hypercare e do rollback automático, destacando testes realizados junto com Rafael utilizando ações do GitHub ([00:29:40](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.zcwc60jo70qn)). O objetivo para o dia é concluir a etapa de reconhecimento de falhas e de inclusão de veredictos nos PRs ([00:30:48](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.lb4vpkcrzwuk)). Os testes preliminares serão conduzidos em ambiente de staging com o uso do \`Stage Takeover\` e ambientes de preview antes da promoção para produção ([00:33:01](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.ys2jp5j0bosb)).

-----

**Monitoramento em Modo Sombra para Rollback**: Aurelio Saraiva sugeriu ativar o rollback automático em caráter de modo sombra em dez repositórios, sem executar a reversão de forma imediata, mas registrando os resultados de métricas do Datadog diretamente nos logs dos fluxos de trabalho para calibração e coleta de dados sem gerar ruído operacional para os times ([00:35:10](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.73dweu2pyvzq)) ([00:38:12](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.l6mvc6qncdt2)).

-----

**Governança de Notificações de Reversão**: Mateus Teixeira Castro abordou a estrutura de comunicação de falhas e canais no Slack ([00:40:17](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.famt965tp5bq)). Aurelio Saraiva descartou a criação de múltiplos canais isolados por equipe para evitar problemas de governança, estabelecendo o uso de um canal centralizado com marcação automática das equipes (\`@\` do time) obtida por meio do catálogo de recursos do GitHub ([00:41:24](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.7tfg6s8v16ns)).

-----

**Classificador de Risco e Validação com Type Safe**: Aurelio Saraiva esclareceu que o classificador de risco atuará previamente ao merge automático para impedir que alterações em fluxos do GitHub ou em permissões sensíveis ocorram sem aprovação humana ([00:46:47](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.xzosmpk7jb0z)). Após uma rodada inicial de testes com dois mil PRs e calibração de caminhos restritos ([00:47:53](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.dknsgqcxtxq2)), o projeto aguarda a finalização do contrato de compras do Type Safe e a liberação pelo time de IA para habilitar a análise semântica por modelo de linguagem, com estimativa de conclusão em duas semanas ([00:50:21](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.ott3a04mxtjk)).

-----

**Agenda Comunitária e Rollout Gradual do Chi**: Daniel Gonçalves lembrou a agenda da comunidade de Product/Tech na quarta-feira para demonstração do Harness e do Chi ([00:51:34](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.i4qy433yhmir)). Aurelio Saraiva propôs a implantação gradual do Chi dividida por tiers para mitigar picos de custo e sobrecarga de infraestrutura: liberação para tier 3 no dia, tier 2 na quarta-feira, e tier 1 na segunda-feira seguinte ([00:56:52](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.3an240wzcuks)). Karoline Benatti informou que disponibilizará o link do Confluence contendo o mapeamento de repositórios e o card de spike para a padronização dos templates de frontend ([00:29:40](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.zcwc60jo70qn)) ([00:58:00](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.9e5i0rmbpgcb)).

-----

**Status da Telemetria e Bloqueios de Implantação**: Mateus Teixeira Castro informou que a configuração da telemetria está concluída e pronta para subida, restando apenas a execução de scripts pela equipe responsável. Houve tratativas na semana anterior com Woodson, Vittor Lem de Security e William Reace para viabilizar o disparo via MDM e o salvamento das chaves do Datadog em SK chains, porém o andamento está travado devido a outras demandas da equipe. Foi realizada uma cobrança na quinta-feira para efetuar um teste inicial nas máquinas de Mateus Teixeira Castro e RIDEC, sendo esta última baseada em Linux para validação da list. O plano subsequente consiste em disparar a lista encaminhada por Daniel Gonçalves e a lista de design enviada por Karoline Benatti para iniciar a coleta de dados, aguardando-se aprovação e execução para dar a entrega da telemetria como concluída ([00:59:13](https://docs.google.com/document/d/1xRBF2kB2VNSmgTOovtfIEEveyYeNKM5QW4BZp5BaH-c/edit?ouid=108913238464406425154#heading=h.3lpgg36krz5r)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=fT6FpENjEAFtQDtRS_F1DxIPOAIIigIgABgDCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 30, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:16**

  

**Daniel Gonçalves:** Pá,

**Aurelio Saraiva:** E aí, Dani?

**Daniel Gonçalves:** beleza.

**Aurelio Saraiva:** Ó, tudo ótimo. O o nosso funcionário virtual aí abriu sem per tudo verde hoje à noite.

**Daniel Gonçalves:** Ele já tá para todos os retos.

**Aurelio Saraiva:** Não, ainda tá para uns 80 e poucos por por aí assim. É que o problema é que a medida que aumenta a qualidade de R, né, aquela R tem um monte de particularidade de problema ficar revisando, né?

**Daniel Gonçalves:** Uhum.

**Aleff Alves Porto:** Opa, bom dia. Yeah.

**Daniel Gonçalves:** Onde é?

**Aurelio Saraiva:** E aí, bom dia.

**Daniel Gonçalves:** até para, sei lá, tipo, não corrigir algo que não é crítico e gastar ri de dinheiro de coms mais baixos assim, tipo de não gera tanto valor.

**Aurelio Saraiva:** Não, acho que o problema não é nem esse, né? Eh, até porque o custo tá ridiculamente baixo, tá? Tá falando de R$ 50 aí por por PR, tá? Baixíssimo. Eh, é, mas eh existe problemas em cada repositórios, sabe, que precisa resolver. Ou o Docker Compose não funciona bem, tá mal configurado, né?

  
  

### **00:01:38**

  

**Aurelio Saraiva:** ou a estrutura de teste lá no gradis alguma particularidade que é só faz funcionar a máquina local, mas quando tenta rodar, por exemplo, pelo pelo zelador dá problema, aí tem que ajustar. Tem várias particularidadezinhas pequenas aí, né, que precisa precisa ajustar em cada repositório, né, ou às vezes não é só repositório, né, às vezes fazer com que o o zelador se adequan às vezes de configuração, né? Então, o que eu faço, né, eh, eu aumento o número de repositórios, né, e aí ele começa a falhar alguns processos, tipo do discovery ou às vezes falha refinamento ou execução de código, né? Eh, e eu uso o, olha, analise todos estes ros que eu coloquei aqui, tudo que tá falhando, identifica a causa do problema e retroalimente o o zelador com para ele se autoresolver sozinho depois na próxima vez, né? E aí eu mando rodar tudo novamente,

**Karoline Benatti:** M.

**Aurelio Saraiva:** né? E até que esteja rodando no processo. Beleza, agora tá passando tudo verde, né? Tanto que agora agora tá bom, né? Agora tô com 100 100 perros por dia verdes já, né?

  
  

### **00:02:55**

  

**Daniel Gonçalves:** Bom demais.

**Aurelio Saraiva:** É, eu dei uma eu dei uma aumentada no no na vazão do zelador também para eh enviar três perositório, né? E priorizei agora eh segurança, né? Ah, os itens que estão no sem grap são os itens com maior prioridade. Depois eu vou pro DP da BOT, né? E depois eu vou para falha de segurança no código, como por exemplo login com dados PII. E e a última coisa é teste e refactory, né? Agora mudei um pouco da ordem de prioridade. Agora que a gente tá um pouco mais maduro, né? E já consigo dar uma mais vazão disso aí.

**Daniel Gonçalves:** Boa.

**Aurelio Saraiva:** E aí, gente,

**Daniel Gonçalves:** Falando.

**Aurelio Saraiva:** a gente tá paralelo aqui, desculpa.

**Daniel Gonçalves:** Não, mas zelador também é parte aqui. Falando em segurança, a gente teve um papo na sexta-feira, fim do dia, com o Will, eh, de Pradc. Aí a gente deve, da mesma forma que a gente colocou um, tipo no fluxo observabilidade por design, né, implementação de código com harness e tal, a gente também vai colocar isso o security by design também, sabe?

  
  

### **00:04:22**

  

**Daniel Gonçalves:** Eh, a gente vai começar a incorporar alguns pontos dentro do fluxo, né, seja na parte de , né, até na parte de desenvolvimento. Eh, a gente vai começar a incorporar ali também para tornar meio que obrigatório, né, tipo um aspecto de segurança quando vai implementar código ali.

**Aurelio Saraiva:** Isso é bom, até porque, cara, o o caminho que a gente vai seguir é cada vez menos a gente vai revisar o código.

**Daniel Gonçalves:** Sim.

**Aurelio Saraiva:** Achar que achar que alguém vai lá abrir o teu abrir teu PR e analisar, ver se você fez cagada ou não, você esqueceu alguma coisa. Cara, isso tá cada vez caindo por terra, cada vez mais, né?

**Daniel Gonçalves:** Sim,

**Aurelio Saraiva:** pelo pelo menos para 80% dos perros.

**Daniel Gonçalves:** pensa, né, tipo, anos atrás, quando, sei lá, você baixava uma liba, coisa meio suspeita, instalava na tipo nas dependências do repositório ali, tipo, sempre tinha um risco, né, de de ter algum alguma coisa, algum código ali nocivo e tal, mas agora com IA tem outros tipos de penetração ali, né? tipo de aí tem que ser pro robô mesmo, eu acho.

  
  

### **00:05:43**

  

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** Ah, Igual a pô, antes, antes a gente já não já não revisava já. Era verdade. A gente revisava bem mal. alguém colocava uma lib, mas assim, ninguém, cara, duvido assim, me apresento uma pessoa que eh na hora que eu vou adicionar uma lib, uma versão assim, entrou no site da biblioteca para ver se ela tinha vulnerabilidade crítica ao projeto. Cara, aposto que ninguém, mas ninguém mesmo faz isso, cara. Ninguém assim, por isso que aí agora com a IA, a gente usa Iá para fazer isso pra gente, fazer o que a gente não fazia,

**Daniel Gonçalves:** Sim.

**Aurelio Saraiva:** inclusive.

**Daniel Gonçalves:** e revisa com mais qualidade, né, tipo que a gente, né, tipo em caso de carga cognitiva, eh, cansaço mental, né, tipo simples.

**Aurelio Saraiva:** Sì.

**Daniel Gonçalves:** Bom, pessoal, o Manu ele não vai poder entrar que ele teve umas questões de saúde, ele tá bem, mas ele hoje ele tá tá de licença. Eh, acho que a nossa planin aqui ela não vai ser tão extensa não. Acho que a gente não vai pegar esse tempo todo.

  
  

### **00:06:59**

  

**Daniel Gonçalves:** Eh, mas legal que você tá aqui, olhando, pra gente falar um pouco do classificador de PRS lá, que eu acho que ele eh conversa bem com parte das nossas iniciativas aqui que a gente tem trabalhado. Se a gente olha pro fluxo aqui eh agêntico, né, tipo, desde a definição do KPI até a entrega de uma feature, de um serviço ali, eh, e a produção de sinais, né, tipo, olhando pro mixpen eh, data do, alguma outra ferramenta ali que produza eventos também em ambiente produtivo. a gente tem evoluído basicamente na etapa de prototipação interface building com o design system. Ah, quando a gente olha pro card, né, para pro requisito, a gente tem a productor ali com os critérios. Eu acho que tem algum ponto eventualmente paraa gente fazer evoluções ali para esses critérios ficarem mais coerentes ali. Acho que até um tempo atrás a gente conversou que sobre evoluir, né, tipo essa esse cara ali, mas não é tanto foco agora, não é onde tá a maior dor. Ah, aí no development do a gente tem um hard cmd que tá em constante evolução.

  
  

### **00:08:21**

  

**Daniel Gonçalves:** Agora a gente eh semana passada a gente estabilizou um um fluxo ali de next e de main, né? Eh que a gente vai experimentando algumas evoluções ali num numa branch de next. Quando a gente entende que ela tá elegível, a gente promove ela para para main. Eh, a gente fez algumas evoluções no M staging ainda bem incipiente ali, né? aquele Stage Takeover, que olha alguns note test, alguma coisa ali. Eh, e agora a gente tem trabalhado também no Hyperc, eh, olhando pro pro foco ali do Rbeck automático, outros pontos ali para garantir que a aplicação não quebrou depois que a gente sobe alguma coisa em produção. E o cabo aí esqueceu de falar que tem um X também que tá aqui na revisão de código, né? Eh, aí olhando até o nosso board também, eh, eu já até peguei, a gente tem, eh, aquele ponto que você iniciou semana passada, né, Alf, que é o revisão em camadas. Aí eu vi que você tá trabalhando na onda um aí se puder só comentar, tipo, quando que finaliza as ondas, né, tipo quais são essas ondas?

  
  

### **00:09:43**

  

**Daniel Gonçalves:** Eh, e o que que a gente espera ao final delas, né, tipo nessa revisão de em camadas.

**Aleff Alves Porto:** Pô, é, semana passada foi mais o criar arquitetura ali, entender se era viável e aí a gente criou os cards. Aí meio que as ondas é tipo a onda zero ali é meio que criar meio que o setup para pro fluxo ali ele entender que ele vai ter que ler algumas algumas outras etapas dentro do do job. E aí a etapa um é seria segurança e a dois seria arquitetura, meio que tentar olhar ali para as adrs, tipo no meio da revisão. E a três seria o design, que aí seria a parte ali de olhar pro lemon pai, ele entender que, pô, é de é um é um per ali de frontend que tá usando alib e coisas do tipo. Então essa etapa, essa primeira etapa seria de segurança, que foi até a o motivador da gente criar aquela calcumb. E aí a gente viu que meio que o sem gripe ali e as revisões de código do chi meio que elas não se sobrepõem.

  
  

### **00:10:52**

  

**Aleff Alves Porto:** Então a gente vai só separar ali, deixar algum prompt específico para segurança nessa parte e começar a avaliar ali em modo shadow mesmo, porque isso deve aumentar um pouco o custo e aí a gente ir avaliando isso.

**Daniel Gonçalves:** Não, boa. Então, tipo, para essa semana, você acha que cabe eh são três ondas aqui que você colocou, né? É, no épico ou tem mais?

**Aleff Alves Porto:** É, são três ondas. Teve algumas tarefas por fora aí, mas teoricamente são três ondas. E agora eu devo conseguir fazer isso tudo aí essa semana, pelo menos deixar testável só.

**Daniel Gonçalves:** Uhum. Aí início a gente resolve essa questão da revisão em camadas do X. Tipo, aí ele

**Aleff Alves Porto:** A ideia é sim, a ideia é que a gente já tem essa arquitetura, tipo assim, vai rodar normal, como tá rodando hoje, e vai ter meio que um outro fluxo rodando essas camadas e a gente vai comparar o que eles estão trazendo de finds, ver se faz sentido. E aí colocando essa arquitetura, a gente pode ir adicionando mais coisas que a gente entenda que faz sentido também.

  
  

### **00:12:16**

  

**Daniel Gonçalves:** Beleza? Eh, aí esse cara aqui, eh, eu coloquei,

**Aleff Alves Porto:** C.

**Daniel Gonçalves:** achei até bom a gente trocar uma ideia para entender se isso é viável também. Eh, qual que é o lance, né? Tipo, eu conversei com a Carol eh semana passada, aí a gente tem um desafio ali de tornar a adoção do Lemonpie, na verdade fomentar a adoção do Lemonpie ali como design system, eh, das telas de aplicações de acredit, né, tipo dos produtos. Eh, aí, tipo, é mais para telas eh, produtos web, né? Tipo, o aplicativo ele ainda não tá apto para receber os componentes ali do Lemon Pie. Só que a gente tá com um desafio grande que é como que a gente, tipo, os times da Creditas, né, eles estão ocupados fazendo outras coisas. Aí, tipo, a gente competir no backlog deles do tipo, ah, vamos fazer a migração do design sistema antigo pro Lemon Pie. Aí, tipo, isso competir com outras iniciativas lá das BU, dos produtos ali, eh, tá bem difícil da gente conseguir fazer um, eh, convencer, né, no caso.

  
  

### **00:13:41**

  

**Daniel Gonçalves:** Aí conversando com a Carol, pensei e eu acho que faz até sentido com os partners que a gente tem hoje, que é por que não os designers eles poderem ser as pessoas que eh fazam essas migrações, né? Tipo, a porque a quando a gente muda pro para um design system, tipo, a gente muda uma tela, a ideia não é que mude, beleza? A ideia não é que mude regra de negócio daquela tela, né? tipo, não vai mudar o comportamento, o cliente não vai deixar de fazer alguma coisa, ele não vai poder fazer coisas diferentes, eh, migrando a tela, né? Acho que não é mudança de interface nesse sentido, é mais de disposição do dos componentes aí. Cal pode até me corrigir também se for diferente. Aí como não é mudança de regra, tipo, não mexeria em código tipo type, um react, alguma coisa desse tipo, é mais interface mesmo. Eh, por que não os designers não possam ser as pessoas a abrir eh os pers ali para fazer essas migrações, sabe? Aí eu queria entender com vocês quais são esses riscos e pensar tipo, ah, no classificador de PRs, será que uma tela que um PR que só mexe com componente ali de tela que não mexe com regra, não muda eh estado da das coisas ali?

  
  

### **00:15:11**

  

**Daniel Gonçalves:** Eh, será que a gente poderia ter uma classificação diferente que aí ele poderia ir para um fluxo autônomo também com revisão do X, XI aprovando e afins, sem precisar de engenharia necessariamente para eh fazer essas mudanças de tela, sabe?

**Aurelio Saraiva:** Ja. Eh, é que assim, eh, mudança de de tela, tá, nesse nível, não necessariamente significa eh não existe separação, tá, entre o que é regra de negócio muita muito clara e o que é tela, tá? Isso é tudo uma coisa só, tá? Independente se a pessoa tá usando o Lopie ou tá usando o design sist antigo, tá? Eh, não existe. Por quê? Porque eu tenho tela. O botão ele só aparece se tal if acionar, porque esse tal if foi veio de tal local. sabe? Então, eh eh quando eu tô substituindo uma tela, por exemplo, que tem um formulário ou alguma alguma uns botões ali, né? Eh, a como esses componentes funcionam na tela depende de uma regra de negócio e não é uma substituição só de CSS em si.

  
  

### **00:16:16**

  

**Aurelio Saraiva:** Se fosse só CSS, OK, sabe? Muito simples. É só token, altera token, cara, entrega com 100% de autonomia. O problema é que não é isso. O problema é que vai tocar em TabScript, vai tocar em testes, vai quebrar testes, tá? Eh, porque eu tenho testes de interfaces que estão testando aquele componente antigo e agora eu tenho Lemon Pie com uma outra estrutura de GTML. Então, o teste que eu simulava clicando naquele botão para testar o resultado ali, ele não vai funcionar mais da mesma forma. Ou seja, né? Eh, claro,

**Daniel Gonçalves:** O

**Aurelio Saraiva:** o agente resolve boa parte desse desses problemas aqui, tá? Mas só para dar um um contexto aqui, né, que não necessariamente é só tela, como se imagina, tá? Existe uma uma mescla aí bem forte e ela é bem amarrada no final do dia, tá? Entre o que é interface e o que é regra de negócio de interface, tá? Eh, e assim, o classificador ele não consegue distinguir se a alteração é somente tela ou é somente ou tem alguma coisa de regra de negócio.

  
  

### **00:17:14**

  

**Aurelio Saraiva:** Ele vai saber,

**Daniel Gonçalves:** Да.

**Aurelio Saraiva:** olha, eu mexi na camada de apresentação, né? Eu consegui de distinguir ali, por exemplo, se foi só CSS, se foi só token, né? Mas eu não consigo saber, por exemplo, se o IF foi modificado e ele tem uma regra de negócio em si, o classificador não consegue fazer isso, tá? Então assim, eh dependendo da da situação, eh eu preciso ter um review um pouco maior em ambiente de stage, inclusive, tá? Eh para conseguir mandar isso para pra produção, tá? Eh, assim, eu não acho, tá? Se, por exemplo, se a Carol abre um PR ali de uma mudança de uma tela do design polema p ali, assim, cara, o desenvolvedor ele vai revisar, ele vai dizer: "Não, isso aqui quebrou a regra do negócio." Muitas vezes o desenvolvedor que tá revisando, ele nem ele sabe que existe aquela regra, sabe? Então isso eu acho que não vai mudar muita coisa, tá? Então eh eh eh o acho que o o ponto mais crítico aqui é como que a gente entrega talvez autonomia pro time des fazer as alterações, né?

  
  

### **00:18:19**

  

**Aurelio Saraiva:** E eles conseguirem fazer eh os testes de ambiente de stage, garantirem que tá tudo OK, sabe? Depois, no final do dia, o Dev, ele vai aprovar o PR. E gente, o a não ser que a pessoa tenha muito contexto daquela daquele da tela ali, na maioria das vezes a pessoa não vai saber nem as telas que nem a regra de negócio que tinha na tela, tá? Então, só para trazer um ponto aqui, tá? Pra gente pensar em soluções, né?

**Daniel Gonçalves:** M.

**Karoline Benatti:** Boa. Eu fico com uma dúvida porque a o Lemonp ele propõe ter uma estrutura ali de tela, né, que é baseado ali no base layout. Então, a gente fez ali o nosso layout customizado. Então, a ideia é que eh a depender da regra de de negócio de cada tela, a gente vai ligar ou a gente vai mostrar ou não mostrar determinadas coisas ali, né? Ah, vai mostrar ou não mostrar navegação ou o botão no footer ou o componente que vai tá dentro do body ali e tal. Então, a ideia era mais eh deixar o o as aplicações com essa estrutura já padronizada, mas com as regras de negócio definindo o que que mostra, o que que não mostra dentro daquela estrutura, sabe?

  
  

### **00:19:28**

  

**Aurelio Saraiva:** Oké,

**Karoline Benatti:** E aí a minha dúvida é se, tipo, muda alguma coisa com essa, sabendo que as regras de negócio estão tudo meio misturado ou fica meio separado. Ah, tá, tenho aqui essa estrutura e aí depender da regra que tem, eu vou mostrar ou não mostrar esses componentes e aí a gente pode seguir mais ou menos nessa linha para ir migrando assim, sabe?

**Aurelio Saraiva:** É, muda,

**Karoline Benatti:** Eh,

**Aurelio Saraiva:** muda assim, tá, Carol? Eh, quando você muda o mesmo problema para só camarada de apresentação, tá? Eh, muitas aplicações, tá? Aí depende de cada uma, tá? Num padrão diferente, tá? Mas, por exemplo, quando eu clico no botão, ele chama uma chamada de IPI, que recebe um dado e processa e apresenta uma uma nova ação na tela, tá?

**Karoline Benatti:** M.

**Aurelio Saraiva:** Ou ele vai pular para uma próxima tela ou ele vai mostrar alguma coisa adicional, né? Eh, tem gente que coloca isso encapsulado num ponto específico, tem gente que cria isso diretamente no próprio componente, no on click. Tem gente que clica, sei lá, faz uma série de de regras diferentes.

  
  

### **00:20:20**

  

**Karoline Benatti:** Eh,

**Aurelio Saraiva:** Então, assim, é esse pedacinho que conecta o componente com as regras de negócio, é o que vai mudar. a o comportamento. Isso é é essa que,

**Karoline Benatti:** da migração. Não.

**Aurelio Saraiva:** por exemplo, às vezes pode ser que eh você faça e não tem nenhum efeito, mas tem talvez em outro cenário ele vai lá e simula na tela para você ou a gente falar: "Não, simula. Cliquei no botão aqui, ele mostra outra tela, outro botão aqui, mas no final do dia ele não tá chamando API, que deveria estar comunicando o evento,

**Karoline Benatti:** Nenhuma.

**Aurelio Saraiva:** sabe? Então, eh,

**Karoline Benatti:** E então a gente deveria então fazer tipo um por um assim e pegando aplicação por

**Aurelio Saraiva:** tem

**Karoline Benatti:** aplicação para entender como que a gente monta essa porque a ideia é a gente ter um padrão de montagem,

**Aurelio Saraiva:** Угуm.

**Karoline Benatti:** né? Em vez de, tipo, a regra de negócio ficar dentro do componente, por exemplo, vai ficar do lado de fora, porque o componente ele só vai emitir o evento que ele já tem ali nativamente dele, eh, ou coisas que a gente definiu ali com a engenharia a respeito do segment, que que emite, que que não que que não emite, sabe?

  
  

### **00:21:18**

  

**Karoline Benatti:** O que que vai chamar? Eh, e não deixar as regras de negócio dentro, porque eu acho que é isso que que vai multiplicar os erros, assim, né? Tipo,

**Aurelio Saraiva:** Угуm.

**Karoline Benatti:** a gente vai ter várias telas montadas de maneiras diferentes ali e a ideia é a gente ter um padrão de montagem ali, né, para justamente ficar mais fácil da gente conseguir fazer essas melhorias de de design sistem padronizar as telas. E aí aí que mora a minha grande dúvida, assim, eu não sei como que a gente faria isso, sabe? tipo pegando na mão de cada uma,

**Aurelio Saraiva:** M.

**Karoline Benatti:** de cada squad, fazendo aos pouquinhos ou fazendo algum template ali no no monorpo, sei lá, para para ter essa primeira estrutura e aí vai montando lá dentro.

**Aurelio Saraiva:** Uhum.

**Karoline Benatti:** Não sei como que que seria a melhor forma assim.

**Aurelio Saraiva:** É, é, é que depende da,

**Karoline Benatti:** Yeah.

**Aurelio Saraiva:** da, eh, eu, eu diria que ultimamente, tá, não tá dependendo só do dev, tá? A própria IA decide o que fazer, sabe? Às vezes é uma operação tão simples, ela coloca dentro do da própria instrução ali, olha, faz tal coisa, sabe?

  
  

### **00:22:17**

  

**Aurelio Saraiva:** E dependendo da situação, ela coloca até fora, tá? eh do processo. Ah, a gente não tem meio que falta talvez uma um guia de de como que a Ia talvez se viria se comportar. E aí com base nisso aí a gente observa como como referência, tá? Mas no mas no final do dia, né? Eh, assim, eu tenho componente React e dentro do componente Reactes do Lemon Pag, né? Então assim, é uma composição de composição de de elementos, né? Então não dá para fugir muito de uma de uma grande separação. A gente consegue simplificar, mas não dá para fugir de uma grande separação. O próprio React foi feito para ser dessa dessa forma caótico, vesvô aí, né? Eh, mas o que o que eu faria talvez, Carol, acho assim, pegar talvez uma única aplicação e vocês fazerem teste por conta própria, sabe? independente independente do fluxo automógico, vocês têm que fazer esse teste por conta própria. Qual qual que é o nível de complexidade que vocês sozinho usando aí, né, eh consegue fazer para para fazer essa migração, né, para depois a gente talvez pensar em automatizar o o fluxo autônomo, né?

  
  

### **00:23:27**

  

**Daniel Gonçalves:** É.

**Aurelio Saraiva:** Porque eu acho que vocês vão ter bastante dificuldade da dado o que eu conheço das nossas estruturas de aplicações frontend, tá? Eh, elas estão cálc não que o não vai resolver, vai resolver, tá? Mas ela acha que seja um negócio tão autônomo quanto a gente imagina assim não, tá? Eh, e um outro ponto, né, que eu ia sugerir era pra gente mapear quais são as aplicações que a gente tem usando design antigo ou layouts antigos, né, que precisariam estar no Lemopie. Yeah. que a gente precisa descartar o que a gente tá marcado para morrer. Isso deveria tá tá sendo eh sair fora da lista de lemon pai, sabe? Por exemplo, vou dar um aqui, cara, qualquer coisa dentro do fluxo de autoec deveria morrer. Assim, eu não deveria gastar esforço para migrar ali, né? Então, tá dando exemplo aí, né? Mas eh qualquer coisa no fluxo de benefício, cara, nada. Poderia morrer tudo, não deveria fazer nada, né? Que que a gente, que que sobra aqui se for pensar, né?

  
  

### **00:24:30**

  

**Aurelio Saraiva:** A gente tem aqui e home, né? Que em certa forma uma parte deveria morrer, mas a a a migração de home não vai ser tão rápida quanto a gente imagina, né? Eh, B2B lead form de de acquisition, né? Não sei, tô pensando nos grandes macros aqui, tá? Deve ter coisas menorzinhas aí, então, eh, tem essas diferenças aí, tá? Não sei o quanto que você chegar nesse mapeamento,

**Daniel Gonçalves:** Sim.

**Aurelio Saraiva:** né, Car? Угуm.

**Karoline Benatti:** A gente fez um mapeamento aqui por repositório, né? Aí a gente conseguiu entender o que que é cliente direto, que que é backoffice para ver o que que vai pro green que que tá no greenstone, o que que vai pro material, o que que vai pro Lemon Pie, que pack tá e mais ou menos uma priorização ali, eh, que leva em consideração, ah, você tá instalado, já tá meio caminho andado, sabe? Eh, você tá usando componente, esse tipo de coisa. Eh, mas ainda não batemos um martelo assim, tipo, por onde a gente começa, né?

  
  

### **00:25:32**

  

**Karoline Benatti:** A gente tava pensando em pegar como piloto eh Rentals agora, né? Estamos em conversa ali com o Raul também para por ser uma coisa menos prioritária, assim, um produto menos prioritário do Acreditas, que talvez tenha um fluxo que a gente consegue fazer com Lemonp, pegar pequenas jornadas ali para ir migrando,

**Aurelio Saraiva:** Угуm.

**Karoline Benatti:** sabe? eh, entender esse esforço, mas talvez pode ser que seja outra squad, a o melhor caminho assim, né,

**Daniel Gonçalves:** Não,

**Karoline Benatti:** pra gente pegar,

**Daniel Gonçalves:** mas o pra gente testar o fluxo,

**Karoline Benatti:** eu não sei dizer,

**Daniel Gonçalves:** eu acho que pode ser essa, sabe? Que aí tipo é se der zebra,

**Karoline Benatti:** né,

**Daniel Gonçalves:** vai ser uma zebra pequena,

**Karoline Benatti:** menor, né?

**Daniel Gonçalves:** é vai ser um lugar para aprendizado, sabe? Aí a gente expande para outro.

**Karoline Benatti:** Boa. Eu tô, eu tô dentro.

**Aurelio Saraiva:** Uhum. É, eu acho que o mais difícil aí para vocês vai ser aquisition, tá? Aquisition de design antiga pro pro Lemon Pai. Eu imagino que vai ter alteração de visual de experiência.

  
  

### **00:26:26**

  

**Aurelio Saraiva:** Isso pode afetar drasticamente a conversão de de marketing e de performance, né? Ali eu acho que é o mais caminho mais crítico, né?

**Daniel Gonçalves:** Sim.

**Aurelio Saraiva:** Ali qualquer qualquer milímetro que a gente altera o botão de lado, a pessoa já não clica mais.

**Karoline Benatti:** Eh, mas o pessoal ele eh rolou um piloto ali em Acquisition, não foi mudado para nova estrutura ainda, mas alguns componentes eles mudaram ali pro Lemon Pie e eles fizeram um AB, deixaram eh metade ali no Glow Stone, metade Ade no Lemon Pie. Agora parece que eles já mudaram tudo pro Lemon Pie, porque teve uma conversão um pouquinho Então a ideia é essa, né? Que que seja um pouquinho um pouquinho só maior, já tá bom pra gente ir mudando assim, mas não foi pra estrutura toda, né? Foi só alguns elementos ali.

**Aurelio Saraiva:** Ага.

**Karoline Benatti:** Então não sei como que pack tá.

**Aurelio Saraiva:** É o outra sugestão que eu ia dar era alguma coisa voltado para autofim si, né? Vocês também pode fazer, tá? Assim, tem assim, não é tão não é tão crítico, né?

  
  

### **00:27:27**

  

**Aurelio Saraiva:** Mas eh eu acho que talvez tenha um pouco mais de peso que Rentor, né? Assim, eh Rent está até numa estrutura mais um pouco mais nova, tá? Agora, quando a gente pegar o finim e B2P, CC, aí eu diria que você vai pegar um pouco mais de cenário de como é que tá o realos componentes de acreditas,

**Karoline Benatti:** E lá é o pedid também,

**Daniel Gonçalves:** pensa.

**Aurelio Saraiva:** porque são aplicações já mais eh são aplicações que já passaram por vários design system,

**Karoline Benatti:** né?

**Aurelio Saraiva:** né?

**Karoline Benatti:** Uhum. M.

**Daniel Gonçalves:** E pensando nessa questão de padronização e tal, eh, tipo as EDRs que a gente tem, eh, criadas até agora, a gente tem alguma de front end, alguma coisa tipo algum direcionamento, tipo, ah, a estrutura deve ser assim ou tipo deve seguir tais guard rayos, alguma coisa desse tipo?

**Aurelio Saraiva:** Não, a gente tem a gente tem coisas de frontend, tá? Mas tá muito um pouco mais eh tá tá alto nível, né? muito a nível de organização do projeto, em termos de estrutura de bibliotecas, o que pode e o que não pode fazer em termos de acessos, né?

  
  

### **00:28:36**

  

**Aurelio Saraiva:** Mas a nível de componente muito baixo assim, a gente não tem detalhamento em si, tá? Eh, eu nem sei por eh por onde começar, né? Meu medo é ser uma DR muito baixo nível, né? Né? Não sei. Tem que pensar uma forma aí. Eu acho que teria que ter um fórum de frontendes para pra gente conseguir bater no martelo. Eh, Frontend tende a ter bastante tretas de padronização,

**Daniel Gonçalves:** Uhum. Não, beleza. Eh,

**Aurelio Saraiva:** mas eu acho que vale a gente puxar,

**Daniel Gonçalves:** acho que não,

**Aurelio Saraiva:** tá? Ô, Dan.

**Daniel Gonçalves:** é, acho que não invalida o teste que a gente vai fazer com o Raul ali, talvez, mas para seguir essa essa migração, talvez vha a pena, né? Aí acho que a gente pode até propor isso, Carol, a gente aí eu puxo isso contigo, tipo início o pap, né?

**Karoline Benatti:** Boa,

**Daniel Gonçalves:** Mas aí vai ter que ser a tribo de front para discutir junto ali.

**Karoline Benatti:** boa. E o Raul que tá na frente de alto também.

  
  

### **00:29:40**

  

**Karoline Benatti:** Então, de repente a gente troca uma ideia ali para ver o que que fica mais fácil pra gente pegar de piloto e de repente envolve alguém de frontend também para dar uma olhada em como que a gente vai fazer.

**Daniel Gonçalves:** Mhm.

**Karoline Benatti:** Eu

**Aurelio Saraiva:** Tá. E aí, Carol? Depois, se você puder compartilhar comigo a a lista, ali que você Vocês t mapeado com priorização dos repositórios. Eu posso dar um

**Karoline Benatti:** mandei aqui um link eh do Confluence, aí você pode dar uma olhadinha aqui aqui no chat.

**Aurelio Saraiva:** Ah, tá. Achei aqui. Depois eu dou uma olhada e eu dou uns espaculos aqui.

**Karoline Benatti:** Beleza.

**Daniel Gonçalves:** Boa. É, aí seguindo no fluxo aqui de Hypercare aí, Mateus, em que p a gente tá em relação à questão do do back automático?

**Mateus Teixeira Castro:** Boa. Eh, semana passada eu troquei uma ideia com a fal, olha, para entender como é que funciona aqui, o o hallback automático que tá no creditas ali para ver se a gente conseguia utilizar isso aqui do nosso lado.

  
  

### **00:30:48**

  

**Mateus Teixeira Castro:** E aí ele me passou ali como é que foi feito. Então, fiz fiz uns testes junto com ele ali. E aí a gente até conversei com vocês ali para saber qual recia utilizar para piloto, né, para para ver isso. E aí vocês deram a ideia de usar o próprio K. Então eu já comecei a configurar ele ali. Eh, na sexta eu subi uns PRs para ele eh para configurar a questão do de fazer o rollback mesmo, tem configuração do hallback ali. E aí hoje eu tô fazendo, trabalhando no harness em si para fazer os posts, né? Então eh como que tem, como vai funcionar o harness? Ele vai verificar os logs no datg e validar se aquilo ali foi o o per que subiu, né? quebrou ou não. E a caso tenha sido quebrada, ele vai fazer esse roub. Então a ideia é hoje fechar a M1 hoje, que é reconhecer esses planos, né? Então eh ver essas é avulsas e aí começar já a parte do comentar o veredito no PR.

  
  

### **00:31:46**

  

**Mateus Teixeira Castro:** Então a ideia hoje deixar essa parte de alientar o veredito PR ali para o Rob automático. Então ele comenta sim, ele não vai fazer ainda o Robec, mas ele já vai comentar a forma que vai ser feito, se não se para ser feito o Robec. Pode falar,

**Aleff Alves Porto:** Não pode concluir, mano.

**Mateus Teixeira Castro:** boa. E aí é sugerir, né, pelo pelo team dry. Então ele vai sugerir e nunca, mas não vai fazer o o Robert direto no workflow.

**Aleff Alves Porto:** Agora

**Mateus Teixeira Castro:** E aí a ideia para essa semana é isso, se tiver tempo já é adicionar na parte ali de Bog fix e criar a m depois do reverte, então voltar ali para amém depois do reverte, fazer um prége e as decisões, né, que vão ser nossas ali, vai ser cobrar e registrar isso, eh, pros times atualizarem os seus repositórios ali. Acho que para essa semana dá para fechar tudo aqui da parte dessa, essa parte do RBAC ali.

**Aleff Alves Porto:** É, o ponto que eu ia falar aqui é só do do X, é porque o fluxo de deploy dele ali, eh, a gente faz o merge na main e O automático é para staging.

  
  

### **00:33:01**

  

**Mateus Teixeira Castro:** Uhum.

**Aleff Alves Porto:** Então, tipo assim, se ele ficar avaliando logs de produção, aquela fit específica não vai tá lá. Mas eu acho,

**Mateus Teixeira Castro:** Sim.

**Aleff Alves Porto:** mas eu acho que tipo assim, para teste você pode subir uma massa de PR lá, que aí você vai conseguir validar esse reverte.

**Mateus Teixeira Castro:** É, então a gente, eu vi até até vi isso no K e até deixei uma piada aqui e aí a gente vai testar de stage por enquanto, justamente para não dar tipo problema de direto, né, tipo sub quebrada. Então a gente vai testar em stage, até porque o a gente tem o passo antes ali do hyper que é

**Aleff Alves Porto:** Так.

**Mateus Teixeira Castro:** o eu esqueci o nome do do que

**Daniel Gonçalves:** preview.

**Mateus Teixeira Castro:** faz é o o não é o preview, é aquele que que é o preview, que é o ambiente preview que a gente não tem, que é o stage takeover, ele sobe para stage.

**Daniel Gonçalves:** Ah.

**Mateus Teixeira Castro:** Então assim, dá pra gente pegar por stage e testar por ali, eh, para ele fazer o rollback direto de stage.

  
  

### **00:33:59**

  

**Mateus Teixeira Castro:** Então eu até deixei esses dois, essas duas opções, tanto de prod quanto de staging ali, eh, para ele fazer essa validação ali antes em stage, né, para caso seja quando ele for, subir para stage, ele vai liar stage. Quando mergar para para prod ele vai, ele vai liar e produnzinha, né? Ele vai ser sempre vai aparecer igual aparece hoje, tipo, depois que o baby city roda, ele ele aparece ali o comando para rodar o o takeover, né? O stage takeover também. Depois no final ele aparece ali para rodar como sugestão pra pessoa rodar ali o o hyper care ali.

**Aurelio Saraiva:** eh, dizer que complexo, eu dizer para lógico mais simples, a gente vai lá, pega 10 repositório, liga o autob, tá? Eh, só que acho que ele não precisa executar o comando a hback, tá? Ele pode só ler diretamente em prol de o resultado e e salvar na própria no próprio log do do workflow, tá? Eh, depois usa o e vê os dados de produção diretamente, sabe?

**Mateus Teixeira Castro:** Eh,

  
  

### **00:35:10**

  

**Aurelio Saraiva:** Isso já Isso porque assim, eh, a gente não tá falando aqui que ele deu deu fez o automerge e foi feito o Hback. E no final do dia é um PR que o desenvolvedor já tá mandando já, tá? Que ele já iria pra produção igual. Sabe? Então, se eu ligar o autock hoje aí, tá? Se eu ligar hoje para 100% dos repositórios, não afeta nada a gente,

**Mateus Teixeira Castro:** tá.

**Aurelio Saraiva:** sabe?

**Mateus Teixeira Castro:** Então,

**Aurelio Saraiva:** Eh,

**Mateus Teixeira Castro:** beleza.

**Aurelio Saraiva:** cara,

**Mateus Teixeira Castro:** É porque

**Aurelio Saraiva:** eu só não levaria 100% reposo porque vai gerar bastante ruído para pra gente ter que consumir dados depois, tá? Mas daria para ligar e tranquilamente para uns 10, 20 repositórios que tem bastante volumetria de perrs, tá? Eh, já joga por produção, sabe?

**Daniel Gonçalves:** Mas é isso,

**Aurelio Saraiva:** Não depende, não depende de

**Daniel Gonçalves:** questão. essa sugestão de hback tipo um shadow mode assim, tipo, vai pegar o log, só que não vai decidir dar o hback.

**Aurelio Saraiva:** Isso, isso não defbec porque a gente tem que calibrar as métricas ainda, né?

  
  

### **00:36:11**

  

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** Eh,

**Mateus Teixeira Castro:** О.

**Aurelio Saraiva:** e aí é a gente tá coletando e assim o próprio resultado pode ser salvo no próprio log do do proporflow, né? Depois usa o o Opus, né, para acessar esses dados, né, e ver e ver as informações, né, a gente pode até pegar o próprio opus para pegar essas 10 aplicações. Olha, acessa ao datadog dessas 10 aplicações aqui e crie métricas de anomalias, né, ou de, sei lá,

**Daniel Gonçalves:** Ja.

**Aurelio Saraiva:** problemas que precisa da RBEC para ser consumido pelo pelo processo.

**Mateus Teixeira Castro:** Aí um ponto, Aurélio, o disparo ficaria pelo lado do da desenvolvedor ou ele dispararia do do

**Aurelio Saraiva:** Disparador.

**Mateus Teixeira Castro:** desse comando para ele validar isso, pegar os dados, porque assim, o fluxo seria após o PR tá apto a ser meiado fazer esse depois que for, no caso, depois que for meado ele fazer esse rollback, que é como funciona hoje o rollback ali do, eu até testei com o Rafa, com o Rafael ali do Ciditas Demo, que ele é nas actions do do Kit Hub que ele faz o rollback.

  
  

### **00:37:16**

  

**Mateus Teixeira Castro:** Hoje teria que fazer assim, teria que fazer o MG, fazer o deploy e aí nas actions meio que o o cloud ele ficaria em meio que observando aquele evento, isso rodando no local. Então nesse caso será você acha que seria válido já levar isso para uma action, para algum lugar acho um um repositório aluma coisa assim? Eu não sei se seria um repositório certo, né? um projeto em si, mas como que a gente ia deixar para ele ficar tipo rodando meio que em shadow ali sem que a pessoa disparasse,

**Aurelio Saraiva:** No.

**Mateus Teixeira Castro:** porque esse é o problema que que eu vejo assim hoje, né?

**Aurelio Saraiva:** Tá? É que assim, eh, teoricamente a gente consegue, teoricamente não, na prática, tá? A gente consegue abertar o hallback aí automático. Eh, cara, isso não afeta ninguém em nenhum time, tá?

**Mateus Teixeira Castro:** Então não precisa usar tipo o IA para isso também.

**Aurelio Saraiva:** Não, não, não, não precisa, não tem a aqui nesse processo, sabe?

**Mateus Teixeira Castro:** Ah, entendi.

**Aurelio Saraiva:** Ela tem a eh o hbec aqui ele é puralmente determinístico,

  
  

### **00:38:12**

  

**Mateus Teixeira Castro:** Determiní.

**Aurelio Saraiva:** tá? Eh, e aí é a gente liga em 10 repositórios esse processo, tá? Eh, a gente faz só ajusta lá a ex lá do do creditor, né, que ele tá ela tá fazendo ping no datadog, tá?

**Mateus Teixeira Castro:** Sì.

**Aurelio Saraiva:** Ela tá fazendo ping datadog, pegando métricas dali de problemas.

**Mateus Teixeira Castro:** Угуm.

**Aurelio Saraiva:** Nessa que ele tá dando ping aí, né? Eu pega aí eh cospo o resultado no próprio workflow mesmo, sabe? e deixa ele ali. Só que se ele detectar que tem alguma anomalia, alguma coisa, tipo, ele só simplesmente ele só vai encerrar o fluxo do workflow com sucesso, como se tivesse deploy com sucesso. Ele não vai dar roback hoje, ele só tá fazendo, segurando a sessão e monitorando, né, e tudo mais. Isso a gente consegue liberar em uns 10, 15 repositórios. Não vai afetar ninguém, não precisa comunicar ninguém, porque não, teoricamente não muda nada na vida de cada um, tá? Eh, e eu não preciso de uma IA acompanhando e monitorando isso aqui, tá?

  
  

### **00:39:14**

  

**Aurelio Saraiva:** Você pode deixar rodando, por exemplo, uma semana, tá? Em 10, 20 repositórios, analisar o resultado. E lá na sexta-feira, olha, pega todos os os workflow desses 10 repositórios aqui em produção e agora analisa o processo de haback que foi executado ali, né? Você pode o da sua máquina, você só como time que tá gerenciando, né? e esse processo, analisar os logs e ver como melhorar o processo, mas a gente não precisa comunicar o time, o time não precisa fazer nada, né? E nesse aí você consegue ter autonomia para ir testando e validando o que que faz sentido, o que que não faz sentido, sem avisar o time.

**Mateus Teixeira Castro:** Entendi. até ficou até mais simples que eu precisava fazer,

**Aurelio Saraiva:** O que eu acho que precisa só, tá, é que eu acho que lá na exo do núcleo, tá, que o que o Rafa fez, tá, eu acho que não tem um um uma propriedade lá para habilitar o rollback em shadow mod. Não, não, não me lembro se tem ou não. Tá,

  
  

### **00:40:17**

  

**Mateus Teixeira Castro:** eu acho que tem deixa

**Aurelio Saraiva:** tá. Se tiver não, se tiver é melhor,

**Mateus Teixeira Castro:** Mas mas eu acho que eu não vou saber de É,

**Aurelio Saraiva:** mas se não tiver é só abrir o PR lá para criar, sabe?

**Mateus Teixeira Castro:** então eu não vou saber de cabeça,

**Aurelio Saraiva:** E aí a gente liga.

**Mateus Teixeira Castro:** mas eu acho que tem eh o único ponto que ele até me falou lá que isso aí teria que ver, ele até marcou você numa trad ali no, cadê? Ele tinha marcado numa trad aquele canal tempo e rollback automático, que era de criar o canal no Slack para cada time, porque hoje como que funciona ele tem hoje quando você roda o comando aqui,

**Aurelio Saraiva:** Угуm.

**Mateus Teixeira Castro:** eh, você passa o comando, né, ele tem uma, ele espera um canal que você configure ali no, no, no qual era o o arquivo. Mas ele o o eles ele pede para no action ali para você configurar qual que é o canal que aquele bote vai que o bote do git, né, da que ele vai disparar ali para que a questão ali do do status ali do do deploy.

  
  

### **00:41:24**

  

**Mateus Teixeira Castro:** E aí eh tem até esse ponto que aí já foi tá aqui também. Como que a gente faria isso? Porque foi até um ponto que eu até conversei com ele, que assim, como isso vai ser de vários repositórios, a gente teria que ter um canal para vários times, como ou cada time, cada repositório tem o seu canal ali.

**Aurelio Saraiva:** Eh, não, não. Eh, eu l eu lembro dessa trad, tá? Eu inclusive eu respondi na trad que ele abriu sobre isso aí, tá? E eu comentei que a gente não vai colocar o canal por time, tá? Eh, cara, eh, vai ser caótico esse processo, né? Eh, o que a gente vai fazer é usar o catálogo resource ali, que tem estrutura de time tanto no GitHub já e quanto as aplicações. E a gente vai criar@ dos teams nos automaticamente, tá?

**Mateus Teixeira Castro:** Então Vai, então,

**Aurelio Saraiva:** Aí a gente vai ter um canal só,

**Mateus Teixeira Castro:** que vai

**Aurelio Saraiva:** tá? a gente vai ter um canal só e nesse canal a gente vai abrir, olha só, tal repositório eh de rollback e a gente vai marcar o arro da do time que precisa que precisa resolver isso ali, tá?

  
  

### **00:42:27**

  

**Aurelio Saraiva:** Porque assim, a gente imagine que esse negócio não deve acontecer com tanta com tanta frequência, né? E se criar 20 canais, assim, a gente tem 500 aplicações aqui, tenho 20 e poucos times, ou seja, eu tenho 20 times para de canais para gerenciar. O o time usa usa um canal daqui a dois meses, tal, criou um canal diferente porque mudou uma letra do nome do dos cland, certo? Aí e e tá rolando um hback a cada dois meses. A galera nem vai lembrar que tem que mudar o nome do canal.

**Mateus Teixeira Castro:** Entendi. Não,

**Aurelio Saraiva:** Então assim,

**Mateus Teixeira Castro:** perfeito.

**Aurelio Saraiva:** é bem vai ser vai ser caótico de em termos de de governança esse esses canais,

**Mateus Teixeira Castro:** Hum.

**Aurelio Saraiva:** tá? Eu vou eu eu vou fazer isso essa semana,

**Mateus Teixeira Castro:** Aí,

**Aurelio Saraiva:** tá? Para deixar o a criação do do dos ar dos le, tá?

**Mateus Teixeira Castro:** tá. é que isso foi até um ponto que a gente tava conversando na hora lá no dia, porque assim, como é que a gente ia fazer isso?

  
  

### **00:43:15**

  

**Mateus Teixeira Castro:** Que que foi onde que justamente a gente surgiu esse ponto, falou assim, pô, a gente vai ter lá um grupo com todo mundo e aí assim tem um time de que praticamente não tem rollback. Aí vai ter um time de de outro de outro squad que tem o backck, não vou falar que tem direto, mas com mais frequência. E aí foi a gente falou assim: "Pô, time de mas a gente não tinha pensado nisso ali de marcar o nome do time, a o eh as pessoas ali, né, com o nome do time." Então acho que assim,

**Aurelio Saraiva:** Isso é que a gente é que a gente tem, né, agora, né, com a com o specaler e o catálogo tudo amarrado,

**Mateus Teixeira Castro:** é Uhum.

**Aurelio Saraiva:** né, eu sei exatamente quem que eu deveria notificar,

**Mateus Teixeira Castro:** é que aí fica mais é que a fica mais que a gente não precisa então ter esse

**Aurelio Saraiva:** né?

**Mateus Teixeira Castro:** esse quantidade grande de de canal. E foi o que você falou também,

**Aurelio Saraiva:** Угу.

**Mateus Teixeira Castro:** foi até um ponto que a gente teve, que a gente falou que a gente ia fazer, porque da manutenção nisso tudo ficaria com cada time.

  
  

### **00:44:10**

  

**Mateus Teixeira Castro:** E aí foi exatamente isso, pô. Se amanhã muda uma parada no time, se o time desfaz e deixa de ser um squad, vira outra que separa esses times, pô, as pessoas continuam sendo marcadas ali. E aí eu acho que agora fazendo assim com com os fica mais fácil porque se mudar vai mudar ali. Na hora que for mudar as pessoas ali já muda as pessoas daquele time ali e eles recebem as notificação. Mas perfeito.

**Aurelio Saraiva:** Tá. É, aí eu acho que essa é a questão, cara. O Rober que a gente manda produção e roda aí, tá? A gente pode trocar mais uma ideia ali, tá?

**Mateus Teixeira Castro:** Tá,

**Aurelio Saraiva:** Mas eh eu acho que a gente não precisa ficar rodando muito em shadow mod em stage e aí não quero,

**Mateus Teixeira Castro:** tá,

**Aurelio Saraiva:** colocamos isso em produção que isso não vai não mudar nada e a gente coleta resultado mais rápido sobre isso, tá?

**Mateus Teixeira Castro:** tá perfeito.

**Aurelio Saraiva:** E não precisa envolver times nesse ponto, tá?

  
  

### **00:44:55**

  

**Aurelio Saraiva:** os times des

**Mateus Teixeira Castro:** É que isso era um ponto que eu tinha também, porque assim, eh, fiquei, o Dani tinha até falado ali passado ali para usar o de communication, acho que foi que você falou, né,

**Daniel Gonçalves:** Conversation aí agents.

**Mateus Teixeira Castro:** do é conversation origin e aí a gente tinha pensado, falou assim, pô, usar esse, só que aí tem que comunicar o time, tem que ficar fazendo as coisas, mas como nesse modo a gente consegue rodar se usar comunicar o time,

**Aurelio Saraiva:** é isso.

**Mateus Teixeira Castro:** a gente vai só colher Isso me

**Aurelio Saraiva:** A gente a gente comunica o time depois que a gente validar o processo inteiro, tá? E a gente fala: "Não, cara,

**Mateus Teixeira Castro:** lembro.

**Aurelio Saraiva:** a partir desse momento agora esse repositório aqui, ele realmente ele vai fazer rback ser falhado, sabe? Aí a gente pega isso ali, mas aí eu já tenho todo o fluxo ajeitado aqui, né?

**Mateus Teixeira Castro:** Perfeito.

**Aurelio Saraiva:** E não preciso envolver o time tão no momento que é tão precoce ainda, né?

**Mateus Teixeira Castro:** Perfeito.

**Daniel Gonçalves:** Boa.

  
  

### **00:45:43**

  

**Daniel Gonçalves:** É, com isso aí acho que a gente ganha um leque de possibilidades aí de repositórios, tipo,

**Mateus Teixeira Castro:** Sim.

**Daniel Gonçalves:** a gente pode pegar repos que realmente trafegam muito dado, muita muita requisição nisso.

**Mateus Teixeira Castro:** É,

**Aurelio Saraiva:** Tá. É. E aí o povo?

**Mateus Teixeira Castro:** é até bom que dados para escritou repositórios que dá para fazer um levantamento para ver quais repositórios precisaram fazer rback e a gente conseguir colher esses dados ali mais precisos ali. J que a gente usar o que para fazer esses testing tipo assim, a gente ia subir PR quebrado justamente para ver o que rodando ali. Mas com isso a gente nem precisa subir PR quebrado de nada.

**Daniel Gonçalves:** Sim. Você falar aí,

**Aurelio Saraiva:** Bom,

**Daniel Gonçalves:** olha.

**Aurelio Saraiva:** eh, não, eu ia comentar o o onde que o o classificador de risco vai entrar aqui nesse processo do HBAC, tá? Para vocês terem uma uma noção, tá? Ver. Eh, o Rbec automático, tá, ele não vai eh por si só, né, liberar o merge automático de todos os peres, tá?

  
  

### **00:46:47**

  

**Aurelio Saraiva:** E tipo, aí tem o classificador de risco antes, né, que ele vai determinar se o per pode ser emergado ou não, né? E aí é tipo, se o PR es tiver tocando em workflow do GitHub, ele tiver tocando em culer, né, coisas que são propriedade do time, a gente sempre vai precisar de uma aprovação humana, tá? Eh, e aí é tudo que é for diferente disso, né? Não, não só isso, né, mas outras outras algumas outras questões de segurança, eh, o a gente vai ainda, vai precisar da aprovação humana, tá? Então, só paraa gente deixar claro aqui que não necessariamente a gente vai botar o o Automerge, né, padrão a partir de agora que o HBEC não, isso vai resolver 80%, né, dos PRs que a gente tem, tá? Mas, por exemplo, eu não posso deixar um agente, né, eh, autônomo, eh, modificar as próprias regras de guard que ele que ele tem, tá? Então, se ele tentar fazer qualquer coisa esse processo, eu preciso de aprovação humana. Se ele tentar liberar acesso a um eh a um end point, eu vou remover a permissão de end point, cara.

  
  

### **00:47:53**

  

**Aurelio Saraiva:** Revisão humana, né? Então tem algumas regrinhas aí que a gente precisa determinar que é eh que o agente não tem autonomia, né? Então por isso que a gente tá colocando esse classificador de risco aí, tá?

**Daniel Gonçalves:** Boa. Aí uma dúvida de como tá esse ponto que eu vi lá até que você compartilhou um estudo preliminar e o Aleff também até perguntou alguns pontos lá se ele pode contribuir também.

**Mateus Teixeira Castro:** О.

**Daniel Gonçalves:** Tipo, a gente ainda tá calibrando, tô entendendo, né? Tipo o classificador ali, né? Tipo, teve uma leva de estudos, tipo, de retroativos ali, né, e tal. Só que aí, tipo, gerou algumas alguns findings aí, tipo, agora tá na parte de calibração mesmo do dessa classificação antes de fazer um uma nova leva de de análise.

**Aurelio Saraiva:** Isso. Eh, eu deixei rodando com a primeira análise, tá? Nessa primeira análise gerou uns 2000 perrs aí, tá? Com a análise eh a volumetria de per tá bem alta, tá rodando em 100%, né? Então, eh, eu encontrei alguns, eh, alguns per classificado como bloqueantes, mas eles não foram bloqueados, tá?

  
  

### **00:49:10**

  

**Aurelio Saraiva:** que era, por exemplo, per que tava modificando configuração do Creditas, Per que tava alterando configurações do Cong, que era arquivo em, né, eh, de regra, e ele tava dizendo que ele podia emergear, mas na verdade ele não pode porque eu tô alterando permissionamento de profissão, né? Eh, então aí eu calibrei, né, os novos PEF, porque nesse momento eu tô fazendo só análise de quais são os tipos de PEF que são proibidos, né, ou tipos de estruturas básicos, né? E e aí com esse aí eu tô gerando essa amostra, né? Eu tô usando propós, né, para analisar o se faz sentido ou não, tá? E aí só que eu eu ainda tô dependendo de uma da liberação do type safe, tá? Ali pela pelo light lm para eu conectar no pro request live. Para quê? Aí eu vou vou pra parte agora não determinística, né? que agora uma vez que ele fez a classificação, eu vou pegar todo o DIF do PR, né? Vou mandar pro Type safe com algumas instruções do tipo, cara, esse PR altera alguma coisa relacionada à segurança da aplicação?

  
  

### **00:50:21**

  

**Aurelio Saraiva:** Tipo, ele tá alterando regras de permissionamento, ele tá alterando o tipo de autenticador ou autorizador, né? Eh, se tiver fazendo isso, né? Ele deveria rejeitar. Ah, o PR tá alterando alguma coisa relacionada a à esquima. p\*\*\*, a esquima eu não posso permitir automerge, né? Ah, o cliente eh remover um campo da IPI, cara, não posso remover. Então eu vou pegar isso aí, mandar pro Type Safe e ele vai gerar uma segunda classificação, né? com base nisso aí. Aí eu a gente consegue já começar a rodar os primeiros pilotos eh não como shadow mold, mas como realmente liberação mesmo, tá? Eh, o Type Safe já foi liberado pelo time de Security, tá? Agora tá com compras, tô esperando compras finalizar a finalizar a contratação depois eu dependo do time de Lim, né, do time de IA, eh, liberar isso lá para habilitar isso no no por Request Analyer, tá? por request live já tá pronto, já tá esperando já o resultado, já tá, já tá esperando, já tá lá, né, com o light ll conectado, né, só que tá desligado e aí é para fazer os testes depois, tá?

  
  

### **00:51:34**

  

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** Eu diria que umas duas semanas ainda, tá? completa paraa gente ter isso.

**Daniel Gonçalves:** Não. Beleza. Mas para pegar como é que tá. Eh, aí para essa semana também, na quarta-feira, a gente tem aquela agenda com a comunidade, né, de Projecttec aí, eh, para falar do Harners, de outras coisas aqui que a gente tem feito. Eu tinha conversado contigo, né, Aleff, tipo, talvez da gente usar essa semana, a gente fez bastante evoluções no Chico. Eh, acho que a gente pode fazer mais uma rodada aí, não só de apresentação, mas de eh trazer alguns exemplos, uns use cases. Eh, talvez a gente pode até ver com algum dev tipo eh que tá usando bastante, né? Tipo os PS que estão, sei lá, tem time que tá todos os PS estão passando pelo X já. eh a gente pegar algum relato deles, alguma coisa desse tipo. Eh, mas enfim, o papo seria para falar do Chile na quarta-feira.

**Aleff Alves Porto:** Não, boa. Faz sentido. Eh, pensando em passar mais pelo como instalar, né, que eu acho que tem algumas pessoas que ainda não instalaram nos repres e talvez mostrar os comandos ali, o fluxo.

  
  

### **00:52:59**

  

**Aleff Alves Porto:** A gente pode adicionar isso aí também de pegar feedbacks.

**Daniel Gonçalves:** Esse ponto, esse ponto de instalar é até um e tá ele tá aqui que foi até uma provocação do Thiago assim, tipo, ah, por que que a gente não força um optim das coisas ao invés de tipo esperar a galera adotar e tal? No caso do Shi, por exemplo, que é revisão de código, não é o caso do Harness, né? Tipo, a gente não tá, sei lá, moldando como deve deve trabalhar, né? Tipo eh,

**Aurelio Saraiva:** Да.

**Daniel Gonçalves:** no caso do chi é uma revisão de código que a gente entende que deve ser o padrão, tipo,

**Aleff Alves Porto:** Agora eu quero saber o que devemos fazer para nossa planeta

**Daniel Gonçalves:** em vez de realizar por um ano e tal, seria muito problemático a gente forçar um uma instalação do chi em todas as

**Aleff Alves Porto:** ficar saudado e o que não podemos fazer porque senão o nosso planeta vai ficar

**Aurelio Saraiva:** Não, eu sou favor, eu inclusive já falei isso já no meu trad, tá? Eh, eu acho que a gente não tem que pedir optim do do time,

  
  

### **00:53:52**

  

**Aleff Alves Porto:** águas.

**Aurelio Saraiva:** não, tá? Eh,

**Aleff Alves Porto:** Agora é talvez de chama.

**Aurelio Saraiva:** eu acho que a gente até falando num matéria de Por mim, eu ligaria em tudo, né? Eh, de uma vez só. Mas Evandro trouxe um ponto ali, a, vamos ligar por fase,

**Aleff Alves Porto:** Nossa,

**Aurelio Saraiva:** por questão de custo e até eh ruído, né?

**Aleff Alves Porto:** Elena.

**Aurelio Saraiva:** Então,

**Daniel Gonçalves:** táando áudio aí.

**Aleff Alves Porto:** Ah, desculpa.

**Daniel Gonçalves:** Угу.

**Aleff Alves Porto:** Yeah.

**Aurelio Saraiva:** valeu. Eh, mas assim, eu acho que é, eh, gente, gera uma lista e olha, vamos ligar de todos os repositórios tier 3, eh tier 2 e tier 1, só para sair. Ah, e eu habilito isso em todo em todos os repositórios, tá? De uma vez só,

**Daniel Gonçalves:** É,

**Aurelio Saraiva:** tá? Mas assim,

**Daniel Gonçalves:** por mim podia ser até o

**Aurelio Saraiva:** não precisaria a reza é comunicar assim, você pode mandar um aviso para pessoal, mas não ficar comunicando individualmente e nem pedindo para as pessoas aceitarem ou não, tá?

  
  

### **00:54:46**

  

**Daniel Gonçalves:** Uhum. É, por mim ativava para tudo, só tier zero que eu não sei se compensa ou não, mas ou sim também não sei.

**Aurelio Saraiva:** Так.

**Daniel Gonçalves:** Sì.

**Aleff Alves Porto:** Então, eu acho que o Xi no começo ele tava comentando muito. Eu acho que você já reduziu bem. Ele ainda comenta, mas acho que a fricção tá melhor. E o meu ponto seria mais por custo. E se a gente avaliar aqui que é tranquilo, porque é mais simples do que eu acho que o Aurélio fazer o que ele tem que fazer, né, de atualizar todos.

**Aurelio Saraiva:** É, eu ia fazer um comite em cada repositório.

**Aleff Alves Porto:** É só mudar, certo? Para todo mundo a gente só muda o default, default doy ali para ativo. E aí todo mundo que já tiver instalado já começa a usar.

**Daniel Gonçalves:** é questão de custo, eh,

**Aleff Alves Porto:** C

**Daniel Gonçalves:** com certeza vai ter um impacto ali, provavelmente vai forçar a gente a ter que otimizar mais o o chi ali com modelos mais baratos, mais otimizados, coisas desse tipo, mas não acho que deveria ser algo a gente eh focar antes do do problema acontecer,

  
  

### **00:55:54**

  

**Aleff Alves Porto:** você vai ganhar mais duas Corre,

**Aurelio Saraiva:** Quantos eh quantos por centos de repositório tá habilitado hoje? Temas.

**Daniel Gonçalves:** a nível de repositório,

**Aleff Alves Porto:** carot.

**Daniel Gonçalves:** acho e o pode pegar, Mas cerca de 50% dos PRs de novembro passaram pelo XI.

**Aurelio Saraiva:** Ah, tá. Isso não significa repositórios.

**Daniel Gonçalves:** É.

**Aurelio Saraiva:** eh que assim a gente tem uns 20% de repositório que responsável por quase 80% dos pers.

**Daniel Gonçalves:** N.

**Aleff Alves Porto:** Isso é lembrando assim de cabeça, me parece que é tipo uns 100 repositórios que estão habilitados e ativos assim.

**Aurelio Saraiva:** É tudo que tá o zelador. Todo é porque toda vez que eu habilito o habilito o X junto.

**Aleff Alves Porto:** Boa. Creio que seja isso. E eu acho que ativo pelo pelo que eu pedi o Cloud para mim mostrar ali, tem uns 600 repositórios ali que tiveram PRS ali, tipo no último mês.

**Aurelio Saraiva:** Tá? Se quiser a gente pode fazer o seguinte, tá? Até para não dar um bundo de uma vez só, tá?

  
  

### **00:56:52**

  

**Aurelio Saraiva:** Eu posso ligar todos os tier três, tá? Essa semana, tá? Eh, Eh, hoje, na verdade, tá aí na quarta eu habilito todos os tier tier 2, tá?

**Aleff Alves Porto:** เ

**Aurelio Saraiva:** E aí na segunda-feira que vem, tá? Lá durante o imperson, eu habilito o todos os tier um só pra gente

**Daniel Gonçalves:** Mm.

**Aurelio Saraiva:** não talvez não dá uma subida de uma vez, aí descobre que o chi começa a travar porque eh os pódios não estão

**Aleff Alves Porto:** Vou fazer três para você. Isso tem isso também.

**Aurelio Saraiva:** aguentando e aí vocês têm que ficar correndo para resolver o problema, sabe?

**Aleff Alves Porto:** Show de bola.

**Aurelio Saraiva:** Eh, só para precaução aí,

**Aleff Alves Porto:** Não concordo.

**Aurelio Saraiva:** que que vocês acham? Pode ser,

**Daniel Gonçalves:** Não pode ser. Aí é provável que surja bastante backlog pro aí com aprendizados.

**Aurelio Saraiva:** eu vou fazer isso então. Tá? Então eu habilito o tier3 hoje, aí quarta-feira eu habilito o tier e na segunda-feira eu habilito o tier um, tá?

  
  

### **00:58:00**

  

**Aurelio Saraiva:** Aí o tier zero a gente conversa depois se vai a pergunta.

**Daniel Gonçalves:** É porque é pouquíssimo PR que rola no tier zer também. Aí acho que não. Onde vai gerar mais valor vai ser tier dois e um.

**Aurelio Saraiva:** É, é cong zero e é um volumetri do PR alta.

**Daniel Gonçalves:** Hum. Boa. Beleza. Acho que de planing é isso. Eh, aí, Carol, eu vou eh a gente vai trocando ideia sobre esse ponto do Vamos esperar o Raul responder ali, né, que a gente mandou mensagem para ele na assista. a gente experimenta ali com ele e a gente anda com esse tema aí também do de começar a padronizar mais as aplicações frontend e tal e usar a migração do

**Aurelio Saraiva:** Что?

**Daniel Gonçalves:** Lemonp como um incentivo para isso também.

**Karoline Benatti:** Boa. E eu tenho um card de spike eh aberto que eu já fiz aqui também um levantamento para justamente a gente padronizar isso, esses templates. Aí eu vou mandar lá no canal interno para vocês darem uma avaliada assim para se tá fazendo sentido.

  
  

### **00:59:13**

  

**Karoline Benatti:** Qualquer coisa a gente pode conversar mais também sobre esse ponto.

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** O

**Daniel Gonçalves:** Escrevi aqui o que eu lembrei, mas depois eu furo melhor. Eh, beleza. Eh, algum ponto aí para a semana ou algo que a gente não falou aqui?

**Mateus Teixeira Castro:** Eh, eu tenho um ponto que é até de um época que eu tava tocando há um tempo, mas tá parado, que é a questão da telemetria, assim, já tá tudo OK, já tá tudo pronto para subir, Já. eh configurado, já tá configurado ali e a gente tá só real esperando ali o pessoal rodar o script. Eh, conversei semana passada com o Woodson, o Vittor Lem de Security e o William, acho que o William o nome dele é William Reace. Eh, para conseguir disparar ali via MDM ali esses scripts que vão salvar na na SKS, na falou na SK chains ali a questão do das chaves do datadog, porém ainda não ninguém não parece que a galera acho que táada por uma outra coisa. Eh, cobrei na quinta-feira se a gente conseguia fazer o teste ali inicialmente na minha máquina e na máquina do RIDEC. E ele usa Linux, a gente usa essas duas máquinas para validar a list, tá? OK. E aí depois fazer o disparo daquela lista que você passou, né, pra gente conseguir começar a colher os dados e também com a a lista que a Carol passou para colher os dados do design, porém não tive resposta ainda. Então tá travado essa parte da telemetria ali para dar realmente como 100% entregue, tá? Só tô só esperando eles ali aprovarem ali, rodarem esses grupos pra gente começar a colher esses dados. É isso.

**Daniel Gonçalves:** Boa. Beleza. É isso. Então, beleza. Boa semana aí, galera. Ok.

**Mateus Teixeira Castro:** Valeu, valeu. Вот.

  
  

### **A transcrição foi encerrada após 01:02:12**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr