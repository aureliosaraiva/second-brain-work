# **ð Observações**  

 set. 28, 2026

## **\<AF-SD\> Planning**

convidado [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjA5MjhUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?usp=drive_web&tab=t.98651jhpf0dw) 

  
  

### **Resumo**

Reunião de tecnologia abordando adoção e melhorias de ferramentas via feedback e alinhamentos operacionais  
  
**Adoção do Harness**  
Monitoramento da taxa de utilização da ferramenta indicou necessidade de expandir o uso na equipe. Decisão de continuar monitorando.  
  
**Desativação do Code Rabbit**  
Avaliação qualitativa apontou limites operacionais no fluxo diário. Decisão de desativar a ferramenta e padronizar o uso do Shi.  
  
**Integração do Zelador**  
Discussão sobre fluxos automatizados e métricas. Decisão de priorizar a evolução do Zelador.

  
  

### **Decisões**

## **Alinhada**

  - **Direcionamento de esforços para o fluxo de preview** Ficou acordado focar os esforços da equipe em romper a barreira do ambiente de preview e revisão de código.
  - **Desativação da ferramenta Code Rabbit** Ficou acordado desativar o Code Rabbit e utilizar o Shi como a única ferramenta de revisão de código.
  - **Criação de Spike B para review** O grupo concordou em criar um card de Spike B para alinhar o direcionamento inicial e entender os caminhos da frente de review.

  
  

### **Próximas etapas**

  - \[Manoel Jose De Freitas Neto\] Configurar lembrete férias: Definir reminder na agenda para tirar férias antes do vencimento.
  - \[Daniel Gonçalves\] Finalizar decisão Code Rabbit: Concluir a avaliação da POC para decidir se a ferramenta será mantida ou descartada.
  - \[Daniel Gonçalves\] Contatar Code Rabbit: Informar a Code Rabbit sobre a suspensão do método de pagamento e a simplificação do fluxo de revisão de código.
  - \[Manoel Jose De Freitas Neto\] Integrar Ferramentas: Implementar a integração entre a ferramenta Xi e o Zelador para gerenciar revisões de código via Harness.
  - \[Aleff Alves Porto\] Atualizar Plugin Harness: Mover o código do Harness para um monorepo de plugins e realizar a atualização de versão necessária.
  - \[Manoel Jose De Freitas Neto\] Criar Card Spike: Criar um card do tipo Spike para pesquisar e mapear caminhos para a resolução dos problemas no fluxo de revisão.
  - \[Daniel Gonçalves\] Alinhar Processo Equipe: Discutir com Carol e Raul sobre a automação do fluxo de orquestração e o uso do Zelador em seus processos manuais.

  
  

### **Detalhes**

  - **Adoção e Taxas de Utilização do Harness**: O problema central abordado foi a mensuração precisa da adoção do Harness após a diretoria torná-lo obrigatório para toda a companhia ([00:05:07](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.il8n7gtnihl1)). Daniel Gonçalves apresentou que a taxa fechou entre 33% e 34% na semana passada com base no volume total de PRs, enquanto a métrica individual em uma visão de 30 dias indica que 52% das pessoas usuárias utilizam a ferramenta ([00:06:25](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.i3z6j5inbsx6)) ([00:10:14](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.lsfv9kdub4i9)). Aurelio Saraiva argumentou que a alta volumetria de PRs gerada por determinados perfis de desenvolvedores acaba achatando o índice geral de adoção, além de apontar uma limitação operacional em que o Harness não consegue abrir PRs fora do repositório ativo em sessões multirrepositório ([00:09:00](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.3d15f284uji9)). A decisão foi continuar monitorando e buscar oportunidades para expandir o uso da ferramenta na equipe ([00:10:14](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.lsfv9kdub4i9)) ([00:05:07](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.il8n7gtnihl1)) ([00:09:00](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.3d15f284uji9)).
  - **Evoluções Técnicas e Comandos de Upstream do Harness**: A discussão focou na necessidade de aprimorar a performance e refatorar o plano e testes do Harness. Aleff Alves Porto relatou que puxou as primeiras ondas de melhoria, realizou o \*merge\* de comandos de \*upstream\* em segundo plano e subiu os comandos de \*discovery\* e \*refinement\*. A decisão foi manter Aleff Alves Porto prosseguindo com a sequência técnica dessas ondas evolutivas conforme o feedback da equipe de desenvolvimento ([00:07:45](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.femvpfd98d7a)) ([00:16:38](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.px0uxfjhkszj)).
  - **Propostas de Monitoramento de IA e Riscos de Proxy**: O problema debatido foi como rastrear com precisão o uso de inteligência artificial e \*prompts\* nas máquinas da equipe. Manoel Jose De Freitas Neto propôs a instalação do agente de observabilidade do Datadog em todas as máquinas para realizar o \*tracing\* do Cloud Code ([00:12:23](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.rs5cfc2q68wm)). Aurelio Saraiva e Daniel Gonçalves argumentaram que a captura integral de \*prompts\* é altamente invasiva, e que a rotação por um sistema de proxy geraria instabilidades severas capazes de derrubar toda a área de tecnologia da empresa caso ocorresse uma queda. O consenso foi descartar o uso de proxy neste momento devido ao risco crítico de estabilidade ([00:13:37](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.y556124k3wdf)) ([00:15:41](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.sysq6xe95fpn)) ([00:12:23](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.rs5cfc2q68wm)).
  - **Execução Online do Harness e Integração com o Zelador**: O problema levantado por Daniel Gonçalves foi a demanda da equipe de produto (Carol e Raul) para executar fluxos automatizados integrando métricas do Mixpanel e Datadog para detecção e correção de bugs ([00:22:38](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.mj135jm0sfow)). Aurelio Saraiva argumentou que o Zelador já executa fluxos automatizados similares utilizando GitHub Actions e máquinas virtuais temporárias distribuídas, o que evita a necessidade de uma infraestrutura local pesada, embora persista a dificuldade de associar métricas de negócio genéricas aos repositórios corretos ([00:23:59](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.59e0bjq01cwd)) ([00:29:20](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.m0ct4u5p9xhs)). A decisão foi priorizar a evolução do Zelador em vez de construir uma estrutura monolítica online para o Harness ([00:29:20](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.m0ct4u5p9xhs)) ([00:35:19](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.u3v75ol4e9ld)) ([00:22:38](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.mj135jm0sfow)).
  - **Viabilidade Financeira e Custos de Tokens de IA**: Aleff Alves Porto levantou preocupações sobre a viabilidade financeira e o custo elevado de preços de API do Harness online em comparação com assinaturas mensais ([00:30:21](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.7qkq54ebsnvx)). Aurelio Saraiva argumentou que os modelos de assinatura barata atuais não sustentam as empresas de IA a longo prazo e que o volume de contas múltiplas estoura os limites de licença ([00:31:33](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.tng1azumogkw)). Daniel Gonçalves e Manoel Jose De Freitas Neto acrescentaram que a adoção de modelos abertos como GLM reduz drasticamente os custos por token e elimina a dependência exclusiva da Anthropic ([00:32:45](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.7nrf85mipl7p)). O consenso foi que a migração para modelos abertos viabiliza a execução online sem bloqueios de custos excessivos ([00:33:51](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.m10txdxpaizo)) ([00:30:21](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.7qkq54ebsnvx)).
  - **Avaliação da Ferramenta de Revisão Code Rabbit**: O problema discutido foi o feedback qualitativo negativo da equipe em relação ao Code Rabbit, devido ao excesso de comentários volumosos em múltiplas rodadas e aos limites de requisições (\*rate limits\*). Aleff Alves Porto e Aurelio Saraiva relataram que o volume excessivo de revisões prejudica a fluidez do fluxo de trabalho, levando Aurelio Saraiva a desativar a ferramenta por conta própria. O consenso foi reconhecer os limites operacionais do Code Rabbit no fluxo diário da equipe ([00:43:13](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.5mm83j1sh4bi)) ([00:52:29](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.moyp54o4j0dc)).
  - **Sustentabilidade e Manutenção do Shi em Comparação a Soluções de Mercado**: O debate centrou-se na confiabilidade de manter uma ferramenta interna (Shi) versus uma solução especializada de mercado (Code Rabbit). Aurelio Saraiva argumentou que empresas como Code Rabbit possuem equipes inteiras dedicadas à segurança e otimização contínua, enquanto o Shi é um subproduto interno da Creditas que pode ficar defasado sem manutenção dedicada de um squad ([00:47:06](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.1b4eianikk26)) ([00:49:59](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.a3o0df458iln)). Manoel Jose De Freitas Neto ponderou que confiar no Shi para aplicações críticas de nível zero (tier 0) poderia gerar danos financeiros severos caso a ferramenta falhe. O consenso manteve a divergência sobre o nível de confiança em aplicações de nível crítico, mas alinhou a necessidade de reavaliar o uso das ferramentas ([00:49:03](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.u85juebc27wx)) ([00:47:06](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.1b4eianikk26)).
  - **Decisão Final sobre a Padronização do Shi e Desativação do Code Rabbit**: Diante da POC em andamento, Daniel Gonçalves ponderou sobre a necessidade de focar os esforços em uma única ferramenta para evitar a dispersão técnica ([00:45:55](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.piciik22jmx)). Aurelio Saraiva sugeriu adotar o Shi para fluxos gerais e níveis a partir de tier 1, deixando em aberto a transição futura se necessário ([00:53:49](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.kr2tbyxara5m)). O consenso final estabelecido por Daniel Gonçalves foi desativar o Code Rabbit temporariamente, padronizar o Shi como a ferramenta oficial de revisão e agendar uma reunião com os fornecedores do Code Rabbit para encerrar a POC e suspender os pagamentos ([00:54:48](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.tgydcfpm3yho)) ([00:45:55](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.piciik22jmx)) ([00:53:49](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.kr2tbyxara5m)).
  - **Implementação de Travas em Ganchos para Criação de PR**: O problema levantado por Manoel Jose De Freitas Neto foi a necessidade de garantir que a equipe siga estritamente o fluxo correto do Harness durante a abertura de PRs. Manoel Jose De Freitas Neto sugeriu criar um \*hook\* para interceptar e bloquear comandos como \`gh pr create\` caso o fluxo não seja obedecido ([00:57:06](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.eivqudlk6gd0)). Aleff Alves Porto confirmou que um mecanismo de \*hook\* baseado no agente do Zelador já existia, mas que enfrentava falhas quando o Harness perdia contexto em janelas grandes ([00:58:15](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.w267kgy2iboz)). A decisão técnica foi validar o uso de \*hooks\* para forçar a criação correta de PRs ([00:57:06](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.eivqudlk6gd0)).
  - **Atualizações de Versão e Resolução de Conflitos no Repositório**: A discussão abordou os problemas técnicos enfrentados por Aleff Alves Porto com subversões e atualizações de código do Harness ([00:58:15](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.w267kgy2iboz)). Aurelio Saraiva orientou Aleff Alves Porto a migrar o código do Harness para o \*monorepo\* de plugins, onde a versão atualizada já se encontra estável e funcional. A decisão operacional foi realizar essa movimentação no \*monorepo\* para permitir que a equipe suba a nova versão do fluxo obrigatório ([00:59:23](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.pe6u04qvr1y0)) ([00:58:15](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.w267kgy2iboz)).
  - **Movimentação de Tarefas e Mapeamento no Harness**: Aurelio Saraiva relatou que moveu os itens do \*architectic\* e que outro item pode ser movido tranquilamente. Daniel Gonçalves apontou que as evoluções e os cards do Harness estão mapeados, mas faltam os cards da frente de \*review\*, questionando Manoel Jose De Freitas Neto sobre a melhor abordagem, sugerindo uma \*spike\* ou um \*discover\*. Manoel Jose De Freitas Neto concordou em criar um código para um card de \*spike\* B com uma ideia inicial ([01:00:18](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.hvzd6bitfsow)).
  - **Fluxo de Orquestração do Zelador**: Daniel Gonçalves comentou que Carol e Raul desejam usar o fluxo de orquestração, atualmente feito manualmente de forma diferente do catálogo. Daniel Gonçalves detalhou que eles extraem dados do Mixpanel com um plugin, buscam dados como MCP e chamam o Harness localmente, perguntando se poderiam usar o zelador. Aurelio Saraiva explicou que não é preciso estar online, bastando ter acesso ao GitHub para abrir uma \*issue\* no repositório correto com a etiqueta do zelador para a execução ([01:01:28](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.ici7uy9wg564)). Aurelio Saraiva acrescentou que, em vez de rodar o Harness localmente na máquina, executa-se a \*skill\* e abre-se uma \*issue\* para iniciar a codificação e validar a entrada de demanda antes de colocar a primeira parte online ([01:02:39](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.2ukjfj33pey8)).
  - **Desafios de Integração de Dados do Mixpanel e Datadog**: Daniel Gonçalves mencionou que Carol e Raul precisam colocar online a obtenção de dados do Mixpanel e Datadog. Aurelio Saraiva argumentou que é necessário gerar mais aprendizado antes de colocar o recurso online, pois extrair dados do Mixpanel é muito abstrato ([01:02:39](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.2ukjfj33pey8)). Aurelio Saraiva esclareceu que métricas do Datadog funcionam porque há um repositório por serviço, o que não ocorre com o Mixpanel, exigindo a compreensão dessa dinâmica. Daniel Gonçalves expressou preocupação com o fato de pessoas não técnicas estarem puxando essa frente, o que pode gerar ruído, mas pontuou que conversará com elas, enquanto Aurelio Saraiva destacou a necessidade de revisão de \*pull request\*, cuja automação foi sugerida por Daniel Gonçalves ([01:03:26](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.9p77n6hx0k0i)).
  - **Reforço na Equipe da Fábrica**: Daniel Gonçalves informou, após conversar com Thiago e Nalu, que Mateus provavelmente integrará a fábrica em meados de outubro. Daniel Gonçalves explicou que Mateus tirará férias e concluirá uma atividade de catálogo antes de se juntar à equipe. Aleff Alves Porto e Manoel Jose De Freitas Neto avaliaram positivamente a chegada de mais uma pessoa para somar criatividade ao grupo ([01:03:26](https://docs.google.com/document/d/159HrolM4Yiu7IAc3pRVycDTFNhHLynJbrTFWg_vRRKo/edit?ouid=108913238464406425154#heading=h.9p77n6hx0k0i)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=vTCdk3ZjNujkfWGaDc70DxIOOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 28, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:46**

  

**Aleff Alves Porto:** Opa,

**Daniel Gonçalves:** E aí, beleza?

**Aleff Alves Porto:** bom dia.

**Daniel Gonçalves:** Bom dia. Bom dia. Como é que foi de fim de semana?

**Aleff Alves Porto:** Nos foi bom, viu? Bom, produtivo.

**Daniel Gonçalves:** Hum.

**Aleff Alves Porto:** Não entrei dentro desse desse quarto aqui.

**Daniel Gonçalves:** Tá bom demais.

**Aleff Alves Porto:** Sim, é bom. E por aí, pro lado aí.

**Daniel Gonçalves:** Ah, foi bom também. Não, não fiz muita coisa não. Fim de semana tava tendo um festival na cidade vizinha aqui de cidade chama Medeiros. que ela fica na porta ali da Serra da Canastra.

**Aleff Alves Porto:** Certo.

**Daniel Gonçalves:** Aí foi um festivalzinho do que de canasta,

**Aleff Alves Porto:** Aham.

**Daniel Gonçalves:** meio gastronômico assim. Então, aí eu fui ontem lá para almoçar.

**Aleff Alves Porto:** Ah, show de bola. Bom demais. Comida de boteco,

**Daniel Gonçalves:** É,

**Aleff Alves Porto:** comida de restaurante.

**Daniel Gonçalves:** é tipo a feirinha, sabe?

**Aleff Alves Porto:** Aham.

**Daniel Gonçalves:** Barraquinha assim. Aí tinha um, eu nunca tinha comido o sorvete de goiaba com queijo canastra, sabe?

  
  

### **00:02:02**

  

**Daniel Gonçalves:** Derretido no sorvete.

**Aleff Alves Porto:** Da hora. Será que somos só nós hoje?

**Daniel Gonçalves:** Então, acho que o Manu volta hoje.

**Aleff Alves Porto:** Ah, o Manu volta hoje. Caramba,

**Daniel Gonçalves:** Eh,

**Aleff Alves Porto:** passou rápido demais, hein? Não é não,

**Daniel Gonçalves:** pois é.

**Aleff Alves Porto:** senor. É na próxima. Não é não.

**Daniel Gonçalves:** Não, eu conversei com Rodrigo, que é o manager dele lá de lá, ele falou que ele voltava hoje. Deixa eu ver aqui.

**Aleff Alves Porto:** Ó, tirou só cinco dias.

**Daniel Gonçalves:** M.

**Aleff Alves Porto:** Então parece que ele tá online mesmo, né?

**Daniel Gonçalves:** É online, tá? Mas ele ainda não me respondeu aqui,

**Aleff Alves Porto:** Ah, deve que ele voltou. Voltou então, né? Show de bola. Show.

**Daniel Gonçalves:** ó. Falando o cara aí.

**Manoel Jose De Freitas Neto:** E aí,

**Aleff Alves Porto:** Caramba. Ó o cara aí, pô.

**Manoel Jose De Freitas Neto:** p\*\*\*\*, velho,

**Aleff Alves Porto:** Caramba, esse um mês de férias que você ficou aí, mano.

  
  

### **00:04:05**

  

**Aleff Alves Porto:** Putz, velho.

**Manoel Jose De Freitas Neto:** você ver

**Aleff Alves Porto:** Passamos mal aqui, pô.

**Daniel Gonçalves:** Oi.

**Manoel Jose De Freitas Neto:** já me fala aí,

**Daniel Gonçalves:** E aí,

**Manoel Jose De Freitas Neto:** me fala o que aconteceu.

**Daniel Gonçalves:** como é, como é que foi de férias aí?

**Aleff Alves Porto:** Brincando.

**Daniel Gonçalves:** Deu uma descansada, arrumou uma obra para mexer. Como é que foi?

**Manoel Jose De Freitas Neto:** Não deu, pô. Deu para descansar, deu para arrumar umas paradas aqui em casa. Sair com menino para sua vida e estamos aí. Velho, não queria ter sido ainda, não. Queria ter preparado melhor a coisa melhor.

**Daniel Gonçalves:** Ah, já coloca na agenda aí quando que é. Provavelmente já tem férias novas, né? Então já coloca um reminder aí, tipo tirar antes de vencer.

**Manoel Jose De Freitas Neto:** É, vou precisar fazer isso mesmo, viu? Você tá fora. Aí,

**Daniel Gonçalves:** Cara,

**Manoel Jose De Freitas Neto:** aí me contem o que é que aconteceu.

  
  

### **00:05:07**

  

**Daniel Gonçalves:** cara, do nosso lado aqui, a gente teve o Tech Hends quarta-feira passada que a gente divulgou a obrigatoriedade do Harness para pra companhia toda e tipo Analu, Thaago, os diretores lá reforçaram, né? Tipo, o discurso, depois eu posso até te mandar se quiser ver, mas era mais trazer tipo, ó, beleza, agora é obrigatório e aí para dar uma aliviada, aí eu trouxe os benefícios, né, tipo a forma de trabalhar, a gente precisa planejar mais antes de colocar aí para começar a mexer em coisas que tão mais especificadas ou especificadas pela metade, essas coisas. Eh, aí na quarta-feira ainda, porque o Alentes foi de manhã, aí de tarde aí O Alif apresentou lá naquela quinzenal que a gente tem os

**Manoel Jose De Freitas Neto:** Угу.

**Daniel Gonçalves:** embaixadores, é a primeira que esses dois apresentaram e a de quarta o Alef trouxe um pode falar também, eh, trouxe um o fluxo que ele usa para evoluir o harness aqui, né? Eh,

**Aurelio Saraiva:** E aí,

**Daniel Gonçalves:** tipo um renzol mesmo.

**Aurelio Saraiva:** gente?

**Daniel Gonçalves:** Opa, e aí? um handzol mesmo.

  
  

### **00:06:25**

  

**Daniel Gonçalves:** Eh, o público foi grande, tipo, nesse handone eu contei ali, tinha uns 50, 60 pessoas, eh, só que poucas delas que perguntaram, interagiram ali, sabe? Eh, acho que a galera ainda tá pouco receosa. Eh, só que a adoção já aumentou. Eu gerei a métrica ali hoje, semana passada fechou em 33% por ali, 34. Só que eu acho que esse número tá subdimensionado. Eh, rolou uma trad semana passada, o Al atéou em algumas delas, que a gente consegue metrificar se a galera tá usando harness pela label do PR ou naquela no trail lá na descrição, tem o comando que foi utilizado e afins. E tem alguns cenários que esses tracings estão se perdendo. Eh, aí eu eu vi que o Alif já atuou em alguns deles. Acho que outros, talvez a gente tenha que ver alguma oportunidade, mas o que tá acontecendo, tipo, a galera tá usando harness iniciando, tipo, com vai fas, por exemplo, e em algum momento a LLM resolve abrir um PR por um outro caminho não ortodoxo, que não é o PR opener do Arnes.

  
  

### **00:07:45**

  

**Daniel Gonçalves:** Aí não gera as coisas. Eh, eu acho que é isso aí. Tipo, essa semana o Alif também tem trabalhado eh semana passada em naquelas evoluções, naquelas ondas lá de melhoria do R, de questão de performance e tal. Eh, se quiser comentar aí, ó,

**Aleff Alves Porto:** Isso. Eu dei, puxei as primeiras ondas ali, que era meio que fazer alguns passos ali para pro Harnes ter algum alguns comandos ali de peguei aquela onda que você tinha criado de de upstream. E aí eu fui mergiando ela também porque tem uma parte da nossa da onda que a gente tinha gerado que era para refaturar o plane ali e depois o tesc. E aí eu já fiz aquele merge, fiz o merge de uma stack lá que tava tava em em background

**Aurelio Saraiva:** Okay.

**Aleff Alves Porto:** ali. Aí meio que já até subiu o comando de discovery de refinement ali também.

**Manoel Jose De Freitas Neto:** Ô, que massa, velho. M.

**Aleff Alves Porto:** Aí agora tocando a sequência, a gente pode ir conversando aí os próximos passos.

  
  

### **00:09:00**

  

**Manoel Jose De Freitas Neto:** de bando.

**Aurelio Saraiva:** Ô Daniel, uma dúvida. Quando você pega ali o índice de adoção, né, você tá pegando o índice de adoção pelo percentual de Ps criados ou você tá pegando pro usuário?

**Daniel Gonçalves:** Como assim? Tipo,

**Aurelio Saraiva:** Tipo, eh, por exemplo, você tá analisando PRS e APRs, né, independentes do usuário, né, ou seja, percentual por 23% de todos os perros criados estão sendo com Harness, né, ou você tá olhando para uma médica 23% da 23% do time de tecnologia tá usando harness independente da quantidade de pern

**Daniel Gonçalves:** tá. É, a métrica geral é o volume total de PRs,

**Aurelio Saraiva:** Uhum.

**Daniel Gonçalves:** mas eu tenho um dash separado que ainda não tá para geral, que é aí pega individual ali. Aí eu consigo saber o percentual de pessoas que estão adotando hard, certo?

**Aurelio Saraiva:** Tá. E essa métrica a gente tem hoje, você tem uma uma mesmo que não completa ainda, tipo, qual que é o percentual do time de tecnologia que de certa forma abre pelo menos um PR com Harnes dentro do intervalo de métrica que você calcula?

  
  

### **00:10:14**

  

**Daniel Gonçalves:** Eh, até mostrar aqui. M.

**Aurelio Saraiva:** Por que que eu ia perguntar esse? Porque eu ia sugerir, cara, você remover algumas pessoas eh da análise do percentual pra gente até analisar o percentual de uso, né, que é tipo, cara, eu, Edu, né, o Zanon, algumas pessoas aí, cara, tem uma volumetria de PR bem alta, né? Ou seja, e os nossos PR realmente não estão saindo pelo árvore, né? Só que eles acabam, por exemplo, eles fazem com que a gente achate o número talvez do de adoção, né?

**Daniel Gonçalves:** É tipo, essa aqui é uma visão dos últimos os 30 dias,

**Aurelio Saraiva:** Uhum.

**Daniel Gonçalves:** aí 52% das pessoas tão utilizando harness. Acho que mesmo vocês sendo users de código, né, não do harness em si,

**Aurelio Saraiva:** Mhm.

**Daniel Gonçalves:** eh, eu acho que tem esse cenário, mas eu acho que ainda é muita oportunidade,

**Aurelio Saraiva:** Угу.

**Daniel Gonçalves:** tipo, metade da galera tá usando, tipo, em um momento que tiver 80, 90%, aí eu acho que dá paraa gente pensar em achatar esse, não achatar esse número por causa dos PRs de vocês.

  
  

### **00:11:24**

  

**Daniel Gonçalves:** Outro ponto também é a gente tentar ver uma oportunidade, tipo, para alguns cenários vocês conseguirem usar também, né? Tipo ele ser benéfico em alguns pontos, né? Mas aí é coisa mais pra frente.

**Aurelio Saraiva:** É, eu eu até tava tentando, por exemplo, fazer as aberturas dos PRS, pelo menos usando hard, não usando o hard completo, né?

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** Mas eu eu acabo esbarrando em alguns outros problemas ali com o Harl, que é o Harl não consegue abrir pers em eh fora do repositório que ele tá trabalhando, né? Tipo, às vezes eu tô numa sessão que eu tô trabalhando em 10 repositórios ao mesmo tempo e aí E ele não consegue abrir um P em cada

**Manoel Jose De Freitas Neto:** M.

**Aurelio Saraiva:** repositório, sendo que eu tô naquela sessão, né, que startou tudo, né? Então,

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** é, eu até tentei ajustar ali, né? Mas isso pode ficar para depois, tá? Eu posso trocar uma ideia depois com Manu e com Alef.

**Daniel Gonçalves:** Угуm.

**Manoel Jose De Freitas Neto:** Posso trazer um trem?

  
  

### **00:12:23**

  

**Aurelio Saraiva:** Ah.

**Manoel Jose De Freitas Neto:** Quando a gente tava lá no Cson, eu e o e o e o e o Rafael lá, a gente tomou trocou uma ideia de traz de levar o aquele agente observability do do datad para todas as máquinas, pra gente ver como é que o pessoal tá tá usando o cloud code, trazer o fazer o trace deles e tudo que nem o colocamos ali no zelador pelo Pelo que eu entendi com eles, era muito factível de fazer isso, tanto o Will lá de segurança quanto o Rafael. Seria melhor a gente fazer isso para que a gente consiga metrificar melhor, porque aí a gente consegue metrificar pelo datadog.

**Daniel Gonçalves:** É isso. Tá no radar, né? Tipo, semana passada até o Will ele participou da nossa planinha aqui. Eh, só que a gente ainda, é porque a gente tem que fazer de uma forma que não seja extremamente invasivo, né? tipo colocar, tipo, ah, a gente vai começar a traquear tudo que o dev usa de prompt, talvez ali no cloud code, alguma coisa desse tipo que pode.

  
  

### **00:13:37**

  

**Daniel Gonçalves:** Eh, eu acho que assim, é o ideal, é só a gente precisa alinhar o discurso com as lideranças de engenhari, pô, vamos fazer isso com esse propósito para ganhar isso aqui e tal, eh, antes de sair ativando, sabe? Mas eh para ser mais assertivo na métrica, isso é é factível mesmo.

**Manoel Jose De Freitas Neto:** Ah, eu eu entendo eu entendo isso aí que você tá falando, sabe? Eh, mas assim, eu acho que a gente já monitora os o os computadores, né? tipo, eh, eh, tirando, a gente deveria também monitorar o uso da IA, sabe? Eh, e aí, ó, a gente acho que consegue lá ver como é que o como é que tá sendo usado. O Rafa tinha me falado lá que dava para tirar o tom da da visão ou buscar também. A gente podia pensar nisso daí, sabe?

**Aurelio Saraiva:** É, o ponto que se você se você tirar o prompt, tá? Eh, você vai perder a capacidade de fazer track.

  
  

### **00:14:41**

  

**Aurelio Saraiva:** Você só vai ter capacidade de saber quanto tempo dura a sessão, mas você não sabe qual é o comando que executa, tá? Eh, eu tiro, por exemplo, do zelador, tá? A primeira configuração eu coloquei sem colocar o prompt, tá, cara? Mostrou lá todas as tu que ele chamou, tá? Serviu para alguma coisa, não? Ela foi só uma méica para dizer qual o tempo de cada tu, né? Aí o que o que acontece aí eu tive que habilitar para ele mandar os prompt, né?

**Manoel Jose De Freitas Neto:** Угу.

**Aurelio Saraiva:** Aí nessa aí ele mandou, mas assim é uma configuração que não é um filtro, ah, manda isso ou manda aquilo, né? Ou ele captura o prompt ou ele não captura o prompt, né? Saída e e saída e entrada, né? Eh, então ele por si só sem prompt não vai ajudar muito, né?

**Manoel Jose De Freitas Neto:** É verdade.

**Daniel Gonçalves:** Sì.

**Manoel Jose De Freitas Neto:** É,

**Daniel Gonçalves:** Sì.

**Manoel Jose De Freitas Neto:** a gente vai ter que ir para um sistema de proxy mesmo, cara, para evoluir evoluir pelo esquema de prox mesmo antes de chegar no antrop.

  
  

### **00:15:41**

  

**Manoel Jose De Freitas Neto:** Aí beleza, a gente consegue tirar o consegue tirar tudo que a gente precisa quer tirar. Deixar só o pronto normal.

**Aurelio Saraiva:** É, mas aí,

**Manoel Jose De Freitas Neto:** Pronto.

**Aurelio Saraiva:** mas ainda esbarra no mesmo problema, tá, Manu? Porque esbarra ainda no problema do eh do quão invasido a gente vai ser, né? Se passar um prox ou passar via data do Dog, né? É a mesma coisa, você captura todos os exatamente tudo que passou, sabe? E aí o proxe gera uma outro problema pra gente que a gente tava até discutindo no person, cara, se o prox cai eu derrubo a empresa, a área de de tecnologia inteira, né? uma estabilidade ali, eu derrubou ali e assim a hora que a gente der uma pequena estabilidade ali, cara, eh, assim, o cál vai est instaurado, ninguém mais sabe codar hoje em dia sem sem abrir o promp.

**Manoel Jose De Freitas Neto:** Não, não,

**Aurelio Saraiva:** Então,

**Manoel Jose De Freitas Neto:** eu tenho razão.

**Daniel Gonçalves:** Co?

**Aurelio Saraiva:** esse esse é o maior risco, né?

  
  

### **00:16:38**

  

**Manoel Jose De Freitas Neto:** era um risco que eu tinha pensado mesmo, velho.

**Daniel Gonçalves:** Sim, mas assim eu acho que antes da já dá pra gente pensar estrategicamente em colocar essa esse tracing, mas eh eu acho que tem outras coisas dado o nosso capacity, né, nosso tamanho de time aqui. Acho que a gente poderia eh tem alguns pontos pra gente umas barreiras pra gente romper, sabe? era até um ponto que tava eh tipo, Auréli, a gente fez um ano a no sexta-feira, a gente conversou de alguns pontos. Eh, que que que eu tenho pensado aqui? Eu acho que a gente tá alinhados, na verdade, né? Mas eh só mostrar esse slide, acho que para mostrar o um pouco do racional. Assim, a gente colocou o Harness como obrigatório e eu acho que a gente tem algumas coisas de sustentação, evolução do próprio Harness ali, que eu acho que o até o AL já tá trabalhando, ainda tem coisas ali para evoluir daquelas ondas. Acho que conforme a galera vai usando mais também, a gente vai ter mais feedbacks, tipo, em questão de performance,

  
  

### **00:17:50**

  

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** consumo de token, features mesmo do Harness, que aí eu acho que como é um produto que vai existir, tipo, enquanto ele tiver vivo, a gente M. vai ter sustentação para fazer. Tipo, agora ele tá ali no ar. O é o outro, só que aí, beleza, além do harness, o que que a gente como factory a gente poderia atacar, né? Eh, um lado que a gente poderia apoiar seria tipo antes do development loop, né? Tipo, a gente já tá com aquelas, isso aqui tá desatualizado porque, tipo, essa semana que a gente tá colocando os comandos ali do refinement de discover, por exemplo. Mas dá para dizer de alguma forma que o nosso harness ele atua atualmente tanto no development loop, na etapa de prototipação, interface building ali com o design system e outras coisas, na etapa de discovery também, em alguns momentos agora, quando o dev pega alguma coisa para fazer, a gente tem instrumentação do harness para abrir o capô ali e entender, né, tipo, ah, quais repositórios que isso aqui vai mexer e afins que eh esses comandos fazem.

  
  

### **00:19:03**

  

**Daniel Gonçalves:** tem oportunidade da gente fazer algumas coisas ainda em upstream, obviamente. Tem outras também, tipo, ah, eh, o Harness hoje ele roda local na máquina do dev, né? Tipo, ele é um plugin do cloud code e tal. Eu acho que eventualmente a gente precisa pensar como que a gente deixa essa estrutura de alguma forma online, né, para ela eh viver independentemente ali do caminho do da máquina local. Só que isso eu acho que é uma barreira que a gente não precisaria focar neste momento, eh, porque eu acho que tem outras coisas que são mais relevantes do que isso nesse momento, que é a gente de fato romper essa barreira do development loop, né? Tipo, a gente chega num ponto ali de, beleza, a IA implementou código, a gente já fez alguns pontos ali de AI review, autofix e tal, só que essa barreira até chegar no ambiente preview, por exemplo, ela ainda não tá bem ajeitada, né? Acho. Ah, esse é até um ponto de evolução, mano, que eh semana passada o Evandro conseguiu entregar o Shi em Prod, então ele tá já tá numa versão bem menor, que é bem melhor, mais elegante ali.

  
  

### **00:20:19**

  

**Daniel Gonçalves:** Eh, e a gente ainda tem o Code Rabbit ativo. Eu ainda não fechei a poque lá com eles, eh, porque eu acho que ainda vale a gente tomar uma decisão. Mas o que eu penso que a gente poderia trabalhar, tipo, essa semana, na próxima, a gente continuar esse fluxo, sabe? Tipo, a gente, beleza, fizemos o development loop e como é que a gente agora entrega esse código ou revisa esse código, faz o aceite desse código eh instrumentado com IA para a gente conseguir de fato dar uma vazão, né, que o code review ele ainda um gargalo ali em diversos pontos, né?

**Manoel Jose De Freitas Neto:** Pô, eu tenho, eu acho que eu tenho uma uma coisa que dá para fazer. com uma coisa que dá para fazer com os harders para deixar ele online e deixar fazer ele funcionar com o zelador. Eh, eu tava usando, eu tava usando o tipic Rent lá com Cloud L do do p\*\*\*\* do Evandro.Caramba. E aí eu consegui, aí eu eu cortei o R do de um plugin para o plugin do cloud para um plugin mais genético, certo?

  
  

### **00:21:40**

  

**Manoel Jose De Freitas Neto:** Então aqui tem tem mais coisas, tem que tem scripts, tem skills, tem tem algumas coisas que são mais são genéricas ao cloudbook, sabe? Uma coisa que a gente podia fazer era colocar isso daqui dentro do Zelagobo. O open ele vai conseguir ler ler as skills aqui e os comandos. Aí a gente pode uma saída que a gente pode fazer.

**Daniel Gonçalves:** É,

**Manoel Jose De Freitas Neto:** Se a gente não quiser rotar isso agora,

**Daniel Gonçalves:** se isso,

**Manoel Jose De Freitas Neto:** tudo bem.

**Daniel Gonçalves:** se isso não for algo Hercúleu, né?

**Aurelio Saraiva:** Colho,

**Daniel Gonçalves:** Tipo uma coisa.

**Aurelio Saraiva:** nem lem sei que palavra é essa. Explica aí.

**Manoel Jose De Freitas Neto:** Rapaz, galera,

**Daniel Gonçalves:** É,

**Manoel Jose De Freitas Neto:** por favor,

**Daniel Gonçalves:** Hercúlio, vem de Hércules, uma coisa muito trabalhosa, muito.

**Aurelio Saraiva:** Ah, tá beleza. Valeu aí. Obrigado pelos seus conhecimentos cultos.

**Daniel Gonçalves:** É,

**Manoel Jose De Freitas Neto:** v, vou até, vou até usar hoje palavra em algum momento.

  
  

### **00:22:38**

  

**Manoel Jose De Freitas Neto:** Вот.

**Daniel Gonçalves:** ué, o dono do Hermes tem a tem a parte culta da da Grécia aí também.

**Aleff Alves Porto:** Так.

**Daniel Gonçalves:** né? É o Hérmes Hércules aí tá são parentes. Eh, por que que eu pergunto, né? Tipo, se isso for simples, entre aspas, porque o time ali da Carol, Carol de produto, Carol e o Raul, eh, eles queriam validar um fluxo com orchestration de eles pegarem uma métrica, eh, do Mix Panel, do data Dog e Afins eh identificar um bug, uma coisa pequena e entrar naquele loop de discover e afins. Aí, uma vez que dentro do fluxo deles, eles entendem que, ah, isso aqui vale uma implementação de correção de bug, de não é de coisa nova, eh, usar o harness para fazer essa esteira nossa, sabe? Então, é até um ponto que semana passada eu conversei com eles e eles tão rodando isso localmente na máquina do Raul. Pá, eles rodam uma skill, vai lá e busca no Mixpanel uma métrica de produto, vê a oportunidade, depois vai rodando passo a passo.

  
  

### **00:23:59**

  

**Daniel Gonçalves:** Só que eles querem colocar isso online em algum momento. E para colocar isso online em algum momento usar no harness, a gente precisa fazer bem isso que você falou, né? Tipo, eh, colocar na estrutura do zelador ou uma estrutura parecida com a do zelador para possibilitar invocar o harness de forma online. Então, se não for algo extremamente trabalhoso, é algo que a gente poderia focar, porque já tem pessoas querendo usar, sabe? Dessa forma.

**Aurelio Saraiva:** Então, eh, teoricamente a gente já consegue fazer isso aí, tá? A gente não precisa do RNES, tá, Daniel? O próprio zelador já faz isso aí, tá? Eh, tipo, eh, nada mais é, sabe, do que ele tá pegando lá. Abriu uma abriu uma issu no repositório do GitHub, tá? E o, e o zelador começa a fazer todo o processo de investigação, refinamento, execução e abrir o PR, né? Então, eh, teoricamente a gente já tem o focus, né? Ele só tem que fazer com que a a os sinais, né, os gatilhos, né, que estarta o processo cri uma iso, né, assim como, por exemplo, a gente já tem ali uma skill do tem uma skill,

  
  

### **00:25:09**

  

**Daniel Gonçalves:** O que é

**Aurelio Saraiva:** não tem um workflow do datad, né, que ele monitora os logs e monitora, monitora traces e abre eixos automaticamente, né? Eh, a mesma coisa, eu posso eh num processo de evolução isso aí, né? Eu posso ter um workflow, né, que acessa o mixpin automaticamente, gera os insight e abre o ases automaticamente, tá? Então, assim, observe que aqui nesse momento eu não tô nem falando de harness, isso é o próo próprio fluxo do do dos zelador já funcionaria para fazer isso aí, tá? Então tem tem oportunidade. Eu acho que a o maior a maior dificuldade é como que a gente associa o que tá no mixp com o repositório corretamente. Essa é a maior o maior problema, porque assim, às vezes a gente tem um monte de coisa espalhada em métricas de negócio, né? E ah, tal coisa quebrou, cara, qual que é a aplicação? O Haricamente não vai resolver isso aqui, nem mesmo o zelador, né? a gente precisa saber exatamente qual que é a aplicação. Por isso que eu eu tenho uma eh eu tenho trabalhado numa frente que é de reduzir o ecossistema que ela vejo mais, porque o sistema muito grande é difícil da gente eh até adivinhar onde que tá o problema, né?

  
  

### **00:26:27**

  

**Daniel Gonçalves:** Sim. É, pensando nisso, tipo, o que que vocês veem como mais viável? Tipo, a gente evoluir o zelador para ele ficar mais genérico. Mas eh porque eu acho que teve esse ponto, né, que acho que o zelador ele ainda tá muito no tá hábil para alguns repositórios específicos, né? Acho que você ia aumentar para 100 repositórios, talvez pro para ele começar a identificar e tal.

**Aurelio Saraiva:** Isso. Então eu ia colocar para uns 100 repositórios aí, né? Os principais repositórios acreditas. Tô comendo com o Igor ainda ali, né? Eh, como é que a gente vai fazer isso aí? Porque eu não quero colocar ele em repositório que a gente vai matar, né? Eh, colocar ele no repositório que realmente faça sentido. E aí ele estaria trabalhando ali já fazendo discover e atuação, né?

**Daniel Gonçalves:** Uhum. Aí a outra dúvida é tipo essa sugestão da eu te dou a palavra só porque tô com uma dúvida aqui ainda que tipo se ou a gente evolui o zelador para ele ser tipo a ferramenta oficial que vai ser online para resolver problemas de implementação ou há algum benefício de colocar a estrutura do Harness que a gente tem hoje ali também, porque para alguns cenários Pode ser melhor invocar o que o Zelador faz ou em alguns outros momentos pode ser interessante colocar o que o Harness faz

  
  

### **00:28:07**

  

**Aurelio Saraiva:** Tá.

**Daniel Gonçalves:** mesmo nessa estrutura online.

**Aurelio Saraiva:** Eh, eh, não, não necessariamente, tá, Daniel? Assim, a gente pode ter o zelador com o harness dentro, sabe? Assim, o harness do jeito que tá hoje, tá? Ele não funciona no zelador, tá? Isso é fato, até porque ele foi feito hoje pro cloud code, né? Eh, e ali a gente usa o openhend, né? Só que eh isso no final do dia, o harness ali, cara, nada mais é do que um monte de prompt, né, que qualquer gente, teoricamente, qualquer outro eh Harlin conseguiria conseguiria ler, sabe? Então a gente só precisa pegar ele e ser capaz de empacotar ele, né, de uma forma que o o open também consiga ler, tá? E e assim nada impede do que o o zelador continue ter o prompt dele até estruturado e também tem o os comandos do do Harnes aqui também, sabe? Trabalhando junto, ou seja, tá dentro lá e empacotado, instalado. Então, em coisas automatizadas, ou seja, tipo, ah, refector, coisa de bug e coisa assim, segue com ponto normal, quero fazer um negócio mais sofisticado, uso harness em si, né?

  
  

### **00:29:20**

  

**Aurelio Saraiva:** Tem coisa que dá para convergir, por exemplo, abertura de PR dá para convergir, né? Então tem coisas que dá para dá para otimizar em si, tá? Existe algumas vantagem da gente usar o o zelador do jeito que tá aí, tá? E não necessariamente uma aplicação. Eh, se a rede precisasse rodar uma aplicação hoje na Creditas, tá? Para suportar eh não vou nem falar 100 repositórios, vou falar uns 50 repositórios, tá? Rodando builds ao mesmo tempo. Aí eu precisaria de uma máquina com poder de capacidade altíssimo, tá? Eh, e hoje eu não preciso sair com zelador. Hoje eu uso o próprio Git Hub Action, né? eh com assim sistema de máquinas distribuídas, ou seja, ele tá criando máquina, no caso, cada git ali, né, cada workflow, ele cria uma máquina virtual. ali do GitHub eh temporária para aquele processo e morre, né? Então tem algumas vantagens da gente manter isso ali, não ter que lidar com infraestrutura, né? E máquinas extremamente grandes aí para suportar rodar em vários repositórios, tá?

  
  

### **00:30:21**

  

**Aurelio Saraiva:** E e eu vou dizer que eh a gente já tem alguns déverslando, não borlando, mas assim com a criatividade muito boa, né? de pegando tarefas que são que estariam, por exemplo, no gira e colocando pro zelador fazer, tá? Pessoal tá copiando alguma coisa, abrindo a isso, marcando as labels e mandando ele executar em paralelo lá para porque são coisas pequenas, né? Ele vai lá e executa, não consome o token do do dev, ele tá focado em outras coisas que são mais importantes. Ele já tá, de certa forma já tem algumas pessoas burlando esse essa essa essas ideias aí de usar para fazer coisas aleatórias, tá?

**Aleff Alves Porto:** Bacana. Não. Então o você até falou de token aí. Minha dúvida sempre de P Harness online é sobre a questão de subscription, que eu entendo que o pay é um pouco mais caro do que as subscrições ali da galera que que a gente usa, né? Então, pô, a gente vai automatizar qual tarefa e entender de tipo, pô, esse custo aqui seria viável de de API Price, dear tudo isso aqui para pagar pay price?

  
  

### **00:31:33**

  

**Aleff Alves Porto:** É, é mais esse ponto, sabe? E tipo, ah, a gente vai passar as skills do Huners lá pro Open Hands, beleza? Aí todo mundo vai ir online ali, vai criar um no GitHub, mas a partir disso a gente vai tá consumindo do do Badrock, né?

**Aurelio Saraiva:** Sim. Eh, cara, eh, notícia ruim pra gente, tá, cara? Subscritor não não paga a conta da das empresas. Esse negócio subscrit aí com barato, desse jeito aí vai durar pouco,

**Aleff Alves Porto:** Ja.

**Aurelio Saraiva:** não vai durar muito, tá? Isso deve durar mais alguns meses, talvez um ano aí, mas assim, cara, não deve, isso não sustenta, sabe? O preço, o preço do toque que a gente paga na nossa subscrito, cara, é ridículo, sabe? Então, eu não acho que eh a gente vai ficar nesse modelo durante muito tempo, tá? A fora que a gente tem várias orgs, né, várias contas da do cloud para poder suportar todas as licenças que a gente tem. Teoricamente a gente nem poderia dentro dessa estrutura, deveria ter uma ORG só, ou seja, que acaba estourando o limite, fazendo com que todo mundo pague o preço de PI token ali, né, e não via subscription.

  
  

### **00:32:45**

  

**Aurelio Saraiva:** Então, eh, em algum momento vai morrer, tá?

**Aleff Alves Porto:** Entendi. Sì.

**Aurelio Saraiva:** Essa questão aí de diferença entre esses valores aí, tá?

**Daniel Gonçalves:** É, e só reagindo, eh, eu acho que a gente como factory a gente tem que expor, a gente ah, vai custar tanto, tipo, igual Aureliojá tem um dashboard ali do do gelador mostrando custo. afins, mas tipo, a gente não pode ser o que vai bloquear, sabe? Tipo, a gente, ó, se quiser usar dessa forma online aqui,

**Aurelio Saraiva:** O sea,

**Daniel Gonçalves:** vai custar tanto, então usecimônia ou se chegar o Sérgio e falar assim: "Não, pode gastar vontade disso aqui que não importa". Beleza, mas eh acho que é isso, né? Tipo, a gente confere tem que trazer esses prós e contas, acho que vai ser mais caro, talvez custar tanto ou nem sempre também, né? Porque às vezes, tipo, hoje a gente tá com Harness, a gente tá forçado a usar modelos da Antropic, né? Tipo, e tem modelos mais open hoje em dia, que talvez mesmo API por aí eh based eh pode ser não ser tão caro assim, né?

  
  

### **00:33:51**

  

**Daniel Gonçalves:** Tipo, acho que o XI tá usando GLM, se eu não me engano,

**Aurelio Saraiva:** É, o zelador também usa GLM.

**Daniel Gonçalves:** é,

**Aleff Alves Porto:** É bom.

**Daniel Gonçalves:** aí a gente ganha isso também, né? Colocando ele onar, a gente não fica preso somente antrópico.

**Manoel Jose De Freitas Neto:** É o o isso aí também. Nossa, eu esqueci para que levou. Mas o custo o custo de token é já caiu muito, sabe? Tipo, não, a gente tem uma visão de custo de token caro porque a gente usa nitor de Deus caríssimo. Mas se a gente pegar o GLM ou dif mesmo, o o Splash, pô, você consegue fazer um um absolutamente com esses tão baratinhos, né?

**Aleff Alves Porto:** É, eu acho que a gente ganha liberdade, né? saindo ali do cloud code ali para testar tanto modelos ali e formas de construir o workflow, né? Bacana.

**Daniel Gonçalves:** Eh, eu só tô na dúvida aqui o que que porque que porque assim eu comecei a aprender em pensar numa coisa, mas conforme a gente foi conversando, eu acho que eu mudei de ideia.

  
  

### **00:35:19**

  

**Daniel Gonçalves:** Eh, a não ser que a gente consiga atacar mais de uma frente ao mesmo tempo, mas eu acho difícil dar do nosso tamanho atual. Vocês acham para essa semana a gente poderia pensar nessa questão do Harness online, colocar esse development produto online ou a gente escopa o esforço aqui rompendo essa barreira do development duplo para etapa de preview ali, além de claro, essas frentes que o árvore tá tocando de melhorias do Harness, que eu acho que ainda vai delongar um pouco ali dessa semana, né? Então, não acho que a gente deveria focar em duas coisas disrupíveis ao mesmo tempo, sabe? Tipo harness e o AI review, AI, a aprovação de PRs de forma automática ali, sabe? Tipo, ou o harness online ou AI review automático, sabe?

**Aurelio Saraiva:** É uma sugestão, eu iria aí pelo ainda pelo pelo preview aí, tá? O time de catelior, eles vão integrar com o zelador, tá? Que eles vão fazer a triagem de tickets ali, né? E dependendo do ticket, do bug que tá vindo lá da da parte de catelor, né, eles vão delegar isso pro zelador fazer, ou seja, vai ter o vai ter a primeira ah eles vão construir a primeira integração de certa forma externa, manual, né, de cero para fazer o processo de execução, tá?

  
  

### **00:36:52**

  

**Aurelio Saraiva:** Eu esperaria a gente gerar alguns aprendizados com isso aí, né, antes de evolu, por exemplo, por causa do mixpion aí do e até criar outros mecanismos aí, né? Tem alguns aprendizados rodando aqui, sabe? Só que aí que tá, ainda assim a gente vai travar sempre no preview e no review. Então, sei lá, eu tentaria tentar quebrar essa barreira do da última etapa do fluxo aí, que ela que vai travar a gente, né?

**Daniel Gonçalves:** Sim. Concordo aí

**Manoel Jose De Freitas Neto:** uma coisa para isso aqui. A gente já tá o aquele off lá já tá já tá liberado que foi um que tava pando e tal, já tá internation

**Aurelio Saraiva:** O quê?

**Manoel Jose De Freitas Neto:** tá criando para ter um ambiente de preview e tals.

**Aurelio Saraiva:** Não, obvi já existe já.

**Manoel Jose De Freitas Neto:** Não.

**Aurelio Saraiva:** O tipo,

**Manoel Jose De Freitas Neto:** M.

**Aurelio Saraiva:** na verdade, ele já existe. A gente faz deploy novamente que preview, né? Cada em si, ele constrói infraestrutura, claro, banco de dados de DLC não, mas a aplicação ele roda numa no ambiente que preview, tá?

  
  

### **00:38:13**

  

**Aurelio Saraiva:** Eh, os pipelines das aplicações estão rodando com isso aí. E aí o que vai acontecer a partir do dia primeiro, agora de outubro é que todo deploy do Credit que não tiver usando o

**Aleff Alves Porto:** Sì.

**Aurelio Saraiva:** novo workflow do Creditor, né, ele vai bloquear e o novo workflow, ele vai ele força algumas regras de de estrutura de pipeline, né? Ou seja, todo PR, né, tá disponível para criar um um ambiente de preview, né, eh, não só B preview, mas também fazer um deploy em stage, tá? Então, eh, dessa forma tá pronto já isso aí, tá? Desafios aí nesse ponto. Eh, a gente não tem ainda um ambiente de preview muito bem estruturado para frontend. Algumas aplicações tem, outras não, tá? Então é bem pontual esse ponto. E aí o que acontece para testar testar preview de de frontend, acabo tendo que para stage e não pro ambiente de preview. Ou seja, eu tenho que fazer o deploy stage, né, em alguma aplicação para poder então acessar o RL e conseguir fazer a navegação.

  
  

### **00:39:21**

  

**Aurelio Saraiva:** Então tem alguma alguns desafios aí vai depender da tipo da natureza da tarefa, né? Se a natureza da tarefa é muito focada em API, né? Eh, o próprio Har conseguiria fazer o deploy, né, liberar o deploy do do GitHub, né, fazer o preview, fazer os testes de chamando de requisição de API, eh, e validar todo o fluxo, né? Agora, se eu tiver que navegar em tela, eu tenho que talvez mandar isso para stage, né, e aí usar algum tipo de navegação com Chrome e com Play White para conseguir testar, né? Então tem alguns desafios aí que é interessante para um dizer complexo.

**Daniel Gonçalves:** É aí eu acho Acho que a gente tá falando já do de instrumental ambiente de preview mesmo, né? O eu tô pensando aqui, é o que que falta pra gente romper essa barreira do AI review, né? Tipo abrir um PR, tipo em alguns cenários a gente já tá rolando um approve, né? tipo repos tier 3, alguns pontos ali, só que para tier 0, 1 e do por exemplo, eh me parece que ainda tá uma zona meio cinzenta assim, tipo se a gente deve aprovar ou não e tal.

  
  

### **00:40:39**

  

**Aurelio Saraiva:** Sì.

**Daniel Gonçalves:** Eh, com I deve ter human the loop, mas tipo em outubro, né, esse aqui é um ponto que tô discutindo ali com o pessoal, eh, a gente deveria conseguir romper a barreira do que a gente tá chamando de aceite técnico, né? tipo, abri um PR com IA, a IA revisou. Esse é o o assist técnico, é aquele código faz sentido para aquela evolução de eh naqueles requisitos do Giro, daquele card, daquele ponto, aquilo ali tá uma IA aprovou, sabe? Ou ela reprovou, eh, escalou para humano por conta de uma coisa muito bizarra que aconteceu, por exemplo, eh, fluxo de exceção nesse caso, né? Mas tipo, o que que falta da pra gente ajeitar bem essa etapa do aceite técnico, tipo, ou não? Tipo, a gente já tá, é, é mais questão de espalhar isso mesmo, tipo, independente se é X, se é Code Ravit, afins, é, tipo, é, não importa a ferramenta aqui nesse caso.

**Manoel Jose De Freitas Neto:** A técnico para mim evoluir é evoluir evoluir o uso do time ou conjurante, velho. Tá, porque a gente já tem no hard, a gente já tem o insuficiente para para codificar as coisas do do autofix, né?

  
  

### **00:42:13**

  

**Manoel Jose De Freitas Neto:** a gente evoluir, sei lá, o zelador, por exemplo, para trabalhar junto com o Ti, já seria uma uma segunda evolução ali para que, sei lá, o TI chama o velador, abre uma lei ou alguma coisa do tipo dentro do TR, sabe? Os dois estão trabalhando em conjunto. A gente tem que conectar as coisas.

**Daniel Gonçalves:** É, o zelador já tá usando X, não tá?

**Aurelio Saraiva:** Sim, mas ele não consegue, mas o zelador ele não revisa PR que não foi aberto por ele mesmo.

**Daniel Gonçalves:** Hum.

**Aurelio Saraiva:** Então mesmo que tenha lá review ou coisas assim, ele não faz correção dele mesmo, né? P

**Daniel Gonçalves:** Entendi.

**Manoel Jose De Freitas Neto:** Ah, mas aí eu tô falando tipo de um de eu ter subindo PR e ele te revisar zerador trabalhar no no código, sabe?

**Aurelio Saraiva:** isso não, não, eu entendi. Eu tô dizendo que não tem isso hoje, né? Teria que ser implementado, né? Tem que ser configurado.

**Manoel Jose De Freitas Neto:** É,

  
  

### **00:43:13**

  

**Aurelio Saraiva:** Ja.

**Manoel Jose De Freitas Neto:** então acho que a se for pra gente trabalhar em re, cara, acho que esse é

**Daniel Gonçalves:** E tem um outro ponto. que na minha visão a gente precisa tomar uma decisão sobre code rabbit. Eh, a gente vai seguir com esses caras para alguma coisa ou não?

**Aleff Alves Porto:** Olha,

**Daniel Gonçalves:** Eh, pra gente de fato finalizar essa poc, sabe? Tipo, vocês vem caminho do chi codapt coexistindo, tipo, para fluxos diferentes ou faz sentido a gente tratar o XI como a ferramenta de revisão nossa e a gente descarta o code rabbit, por exemplo?

**Aleff Alves Porto:** eu não sei se pode aparecer ambigo, né? É, mas eu não sei se descartar o Cabit, mas eu acho que no fluxo de A a gente tem que usar o X, ter por velocidade ali, customização também, mesmo que o code rabit dá uns insightes bons ali,

**Aurelio Saraiva:** Sì.

**Aleff Alves Porto:** mas eu acho que por um fluxo ali de muitos reviews, muitos PRs, muitas interações ali não funcionaria.

**Aurelio Saraiva:** É, eu pedi pro Evandrodesativar o meu Roder Bebit já, tipo, tô só com com ali, né?

  
  

### **00:44:46**

  

**Aurelio Saraiva:** Eh, a gente precisa realmente tomar uma decisão porque manter os dois polui mais o processo, tá? Eh, onde que eu usaria o Code R? Talvez em aplicações mais mais críticas, sabe? Aplicações que talvez fossem TI Z0, TI1. Olha lá ainda se tira um, mas talvez não tire zero. Problema é que a gente a licença é por usuário, né? Ou seja, dependendo quem abrir já não vão funcionar. Então eu nem sei como funcionaria esse processo aí, né? Nesse cenário aqui,

**Daniel Gonçalves:** É tipo, nesse caso,

**Aurelio Saraiva:** se ti se não tivesse não não se tirando esse cenário aí por

**Daniel Gonçalves:** pode falar.

**Aurelio Saraiva:** mim poderia tirar o código.

**Daniel Gonçalves:** É porque assim, se fosse, ah, vamos deixar o cod para tier zero, aí daria até para mapear quem que abre PR para aplicações tier zero e da s para ele. Só que é falho, né? Tipo, alguém pode ter que abrir alguma coisa dentro. E essa questão do review limit, dado nossa estrutura ali de stacks, ela é muito fácil de ser batida revisão.

  
  

### **00:45:55**

  

**Daniel Gonçalves:** Então me parece fazer sentido a gente evoluiu, trabalhar como o chi como a ferramenta e a gente evolui ele pro cenário da pipeline creditas, eh, porque senão acho que a gente vai gastar muito com Code Rabbit e o foco também, né? Tipo, apesar de o Code não vai ser uma ferramenta que a gente vai evoluir, é o fornecedor, mas tem a questão de instrumentar de certo, de acompanhar evoluções dele e tal, eh, a tensão fica difusa, né, de rabbit e shield. Aí se a gente foca em uma coisa só, acho que parece que fica mais coerente, sabe?

**Manoel Jose De Freitas Neto:** Ah, eu vou tipo,

**Daniel Gonçalves:** Eu

**Manoel Jose De Freitas Neto:** por que que a gente não por que que a gente não testa o não confio no ti para usar no T0? zero, não sei, não zero um da vida, tipo,

**Daniel Gonçalves:** não sei dizer.

**Manoel Jose De Freitas Neto:** é, me parece que me parece que a gente ainda não não confia no ti, sabe? Tipo do vou escolher o Vou escolher o C Rabbit porque Sim

  
  

### **00:47:06**

  

**Aurelio Saraiva:** Ah, e assim, a acho que o motivo é que eh a COD RIT tá é uma empresa especializada nisso. tá o tempo inteiro fazendo otimização no em termos de fase de segurança, otimização de código e várias questões durante o dia a dia deles, tá? Eh, enquanto o, cara, é um negócio deles, sabe? Eles fazem isso o tempo todo. Enquanto o Xi,

**Manoel Jose De Freitas Neto:** Não, mas isso que eu tô У.

**Aurelio Saraiva:** cara, é um subproduto dentro da Creditas que eh tende a receber atualizações muito esporádica, a gente não tem equipe monitorando o mercado, a gente não tem equipe monitorando a ferramenta para fazer o melhor COD review em termos de segurança, em termos de um monte de coisa. Então, é uma ferramenta que eh existe a possibilidade de ficar defasada, por mais que ela esteja fazendo co review, OK? Mas ela tende a ficar esquecida dentro da crita em algum momento, assim que ela estabilizar, sabe? A gente só vai lembrar dela quando ela começar a bloquear algum PR aleatório e aí a gente tem que lá e fazer alguma atualização para resolver o problema, sabe?

  
  

### **00:48:06**

  

**Aurelio Saraiva:** Então tá muito mais nesse sentido, tá? Do que não é necessariamente que a gente confere o X, tá? A questão é evolução de produtos.

**Manoel Jose De Freitas Neto:** Mas aí aí Aurélio, aí que você tá falando, eu vejo dois problemas. Primeiro, eu super entendo. É isso, isso eu acho que entra na confiança,

**Aurelio Saraiva:** Угуm.

**Manoel Jose De Freitas Neto:** porque faz total sentido isso daí. Só que usar usar o dessa forma como você tá falando de que ele vai ficar esquecido, eu já entro no sentido de poxa, não faz sentido usar o titada, velho, porque se ele vai ficar esquecido, a gente tem muito mais tempo pro tier 3 do que tier zero. E a e a gente tá ali trampando nos tier tr. O pessoal tá trampando nos tier tr nos tier z0. Se se tem alguns muito mais no tier zero, no dia trê no dia dois. Desculpa, tenho alguns repors que não param acreditando, mas a gente gera um dono financeiro.

  
  

### **00:49:03**

  

**Manoel Jose De Freitas Neto:** Se o título, se a gente separar o time e o Code Rabbit, por exemplo, nesses dois, nesses dois, nesse cenário específico, o tio e o Tifará, a gente a gente toma um dano, a gente toma um dano financeiro aqui da acredita, sabe? Então ele não pode ser nesse sentido.

**Aurelio Saraiva:** Mhm.

**Manoel Jose De Freitas Neto:** Falando falando somente desse nesse sentido, eu não iria, eu não falaria mais, não teria mais não acredit eu teria que contratar.

**Aurelio Saraiva:** É, acho que assim, é assim, não seramente, cara, ele não é que ele vai ficar esquecido, ele tá ali, cara, sabe? Ele tá ali, por exemplo, a gente tem a gente tem outras plataformas internas, a gente tem por request analyzer, tá? A gente tem o próprio Creditas, sabe? Eh, cara, ela eh, a gente tem o Cong, tá? Ou seja, você acha que essas aplicações aqui mesmo ela tem interna nossa? Você acha que ela recebe quanto que ela recebe da atualização? Por mais que ela tenha um time dedicado para ela, cara.

  
  

### **00:49:59**

  

**Aurelio Saraiva:** Eh,

**Manoel Jose De Freitas Neto:** Ja.

**Aurelio Saraiva:** esquecido,

**Manoel Jose De Freitas Neto:** Yes.

**Aurelio Saraiva:** esquecida, ela não tá, ela tá recebendo manutenção, mas assim, eh, isso não é um negócio da acreditas, a gente não vai colocar ali, né, cinco pessoas ali assim, por exemplo, trabalhando num squad para evoluir essas ferramentas aqui, sabe? Elas ficam ali, elas estão recebendo manutenção, elas estão recebendo evoluções, cara. Mas é comparado a a o esforço que a gente faz para manter essas aplicação aqui, OK? funcionando versus uma empresa de mercado especializada nisso, cara, eh, não tem não tem comparação. Tipo, se comparar o Cleditas com o Heroco aqui, cara, o Heroco tem uma equipe inteira trabalhando em cima dele, atende ser possível no cenário, talvez não atende 100% no nosso cenário, mas o Citas atende bastante aqui no nosso cenário, mas no final do dia a Herco, ela tem uma uma equipe inteira trabalhando nesse nesse ponto. É muito nesse sentido aí, sabe?

**Manoel Jose De Freitas Neto:** Não, então por isso que eu tô falando, eh, por isso que eu falei, tô olhando só esse sentido, mas assim, eu tô o que eu tô pensando o que eu tô pensando É de Os test é assim, os testes que a gente fez no pod foram, pô, bicho, foram muito absurdamente para a gente não testou, a gente sempre barrou, sempre foi barrado no na rede de a gente pode utilizar de algo, a gente pode utilizar de tipo ter um rap,

  
  

### **00:51:32**

  

**Manoel Jose De Freitas Neto:** né? Pode ser o Aurélio, pode ser os STS, pode ser a liderança. E aí ele vai fazer o o C Rabbit ai review, sabe? E aí as pessoas não vão poder. Mas isso, pelo que eu tô entendendo, o pelo que pelo que eu já entendi lá com eles, o R não é possível. Então o que eu tô o que eu o que que eu tô querendo falar aqui? Primeiro, a gente vai ter que escolher, na minha visão. Em segundo, eu acho que o Code, a gente tem que falar com COD Raptesão disponíveis para te retirar aquele rate link deles. Senão a gente vai, a gente vai para outro cara, a gente vai para outro outro code review assim, porque o code rapt ele não ele não não suficiente pra gente.

**Daniel Gonçalves:** É, tipo,

**Manoel Jose De Freitas Neto:** A gente vai ter que fazer uma porrada de vierra aqui.

  
  

### **00:52:29**

  

**Daniel Gonçalves:** é tipo a nível de rate limit, se a gente fecha com eles, eh, a gente não fica capada naquele limite lá de review, o excedente que eu acho que ele vai passar a custar tipo 25 cent de dólar review, alguma coisa assim. Quando eu conversei com Evandro no último imperson sobre esse custo, parece que o XI ele tem um custo parecido com esse ou um pouco maior. Então o review extra do Code Rabbit, ele tá mais e ou no mesmo valor ou mais barato que o Shi. e puramente em questão de custo. Não tô falando tipo eh se o Cod faz apontamentos melhores ou piores e afins ali do que o eh então assim, em termos de custo, viabilidade, o code rapid seria factível, sabe? Eh, então acho que é mais a gente, eu não sei, porque os feedbacks qualitativos que eu tenho tido de COD Rabit que a galera no geral parece que não gosta, só que aí o por que não gosta Por que não gosta?

**Aleff Alves Porto:** Muito review, irmão. Pelo menos assim,

**Aurelio Saraiva:** Eh, não sei.

  
  

### **00:53:49**

  

**Aleff Alves Porto:** meu sentimento, né? Muita, muito, muito comentário. Uma rodada, beleza. Duas já tá ruim. Três, passou de três rodadas, já era. E o R Limit, né? Sim.

**Aurelio Saraiva:** Mas assim, gente, Oh. Eu me preocuparia tanto com essa essa questão, tá? E de tipo termo escolher é assim particularmente, tá? Eu definiria que a gente usaria o Xi agora, sabe? E usa ele para no fluxo inteiro, tá? Talvez eu ti aplicações tier zero, cara, a gente não vai confiar no num processo dele, tá? Mas no talvez no ch a gente confie até o nível o nível tier um em diante, tá? Eh, isso aí já vai gerar uma série de aprendizados pra gente, tá? Independente se a gente vai continuar esse produto daqui a um ano ou não, pode ser que daqui a um ano a gente simplesmente, cara, a China não vale a pena financeiramente vale a pena a gente contratar o code rabbit agora e substituir ele em tudo. Vai mudar alguma coisa no nosso workflow, no aprendizado?

  
  

### **00:54:48**

  

**Aurelio Saraiva:** Não, não vai mudar. Eu só vou trocar a ferramenta que faz o o code review, sabe?

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** Então, eh, nesse momento de aprendizado, talvez não vale a pena usar o code rabbit, sabe, para escalar e fazer todo o processo.

**Aleff Alves Porto:** M.

**Aurelio Saraiva:** Mas e aí eu uso o SH nesse momento agora com um produto interno nosso, por mais que eu não tenha uma equipe, eu não, dificilmente eu vou conseguir bater uma empresa de especializada nisso aí, mas em algum momento a gente vai ter oportunidade de nossa agora o custo benefício vale a pena. Ou seja, vou pagar o rate limite dele, vou pagar para todo mundo e eu vou liberar ele em toda a empresa, porque eh eu não tô mais gerando aprendizado. Eu já mudei minha forma de trabalhar na empresa, né? Eu só tô substituindo a ferramenta que faz o review e o approve, sabe? Então assim, eu não me preocuparia nesse sentido agora, tá?

**Daniel Gonçalves:** Uhum. Ah, então vamos comi, vamos desativar o C Rabbit por hora. Eh, eu vou ten uma agenda com eles essa semana.

  
  

### **00:55:49**

  

**Daniel Gonçalves:** Eh, como a gente tá em a nível de poque ainda, a gente vai basicamente informar eles se a gente suspende o o meio de pagamento em placa e é melhor a gente despoluir esse fluxo de review, eh, deixar só uma ferramenta e tal. Eh, dado isso aí, Manu, você acha que você consegue tocar essa parada? Tipo,

**Manoel Jose De Freitas Neto:** de desligar.

**Daniel Gonçalves:** não, tipo de é porque assim, a gente discutiu mais ou menos a nível,

**Manoel Jose De Freitas Neto:** Ah, de usar o o ti e o zelador junto, né? Yeah.

**Daniel Gonçalves:** é porque tipo eu mesmo, Daniel, não sei exatamente o como que a gente precisa resolver esse problema do review, sabe? A gente eh pensar de alguma forma, né? tipo, talvez aplicações tier 3, tier 2, eh, eu acho que o o zelador também, mas um dev abrir um PR via Harness,

**Aurelio Saraiva:** Yes.

**Daniel Gonçalves:** eh, o Sheet ser essa ferramenta oficial de review do Harness, foi um ponto que a gente até conversou em alguns eh algumas planes passadas, tipo, será que a gente consegue instrumentar o Harness?

  
  

### **00:57:06**

  

**Daniel Gonçalves:** Yes. para ele conseguir dizer qual que é a ferramenta de review que deve ser usada para aquele PR, né, que no caso aqui vai ser o XI, tal. Eh, como a gente vai ter só uma, eu não sei se vale também. Isso aqui era no caso da gente ter mais de uma, né? Mas também instrumentar, né, de PRs via harness, ter o o X como revisor, ter um fluxo de autofix, ter um caminho que aquele PR chega no ambiente de preview já com aceite de uma IA, sabe? Acho que é a barreira é essa aí, no caso.

**Manoel Jose De Freitas Neto:** Não, fechado. Fechado. Vou pegar vontar isso daí. Tem uma questãozinha aí que eu tava querendo falar daquele daquele daquele bagulho PL lá. V se ao invés de fazer via prova, cria um hook para bloquear o para analisar o GH PR create lá que aí com o Hook a o cloud ele vai obedecer melhor do que do que a próxima e ele vai ser bloqueado realmente, sabe?

  
  

### **00:58:15**

  

**Manoel Jose De Freitas Neto:** E geralmente ele vai de qualquer forma ele vai usar o GH GH perquate ou GHP. Então a gente bloque, analisando esses dois, a gente consegue forçar ele a criar o pé direito.

**Aleff Alves Porto:** Beleza. É assim, até tinha um Hul, só que o Hulk a gente até se baseou no no agente que ali do que o Aurélio criou do zelador, mas lá tinha uma era um pouco mais aberto que tipo assim ele entendia se tava no fluxo do Harness, estava executando commands e aí ele ele chamava esse hook para travar. E o que eu entendi que tá rolando é tipo o Harners, ele tá vindo no fluxo dele, mas tá perdendo o contexto ou talvez a janela ficando grande e ele para de executar o harness. Aí a gente adicionou essa trava agora porque como HNES é obrigatório, então todo mundo tiver instalado. Agora o o Hul atualizou ele, só que agora eu tô com um probleminha aqui só de subversão. Aí eu tô apanhando aqui.

  
  

### **00:59:23**

  

**Aleff Alves Porto:** O Aurélio tá me ajudando. Eh, o Evandro pedi umas ajudas dele também, mas eu acho que vai subir essa versão aí.

**Aurelio Saraiva:** Tá o só sobre a versão aí, tá? Eh, eu tava resolvendo ali, tá? Mas se quiser já dá para subir no monorp lá, tá? Você pode mover o código do do Harlin para um monorap de plugin. Tá lá, já tá funcionando já. Inclusive tem versão do Harner já que tava lá, tá?

**Aleff Alves Porto:** Ah, boa.

**Aurelio Saraiva:** Então, se você mover para lá,

**Aleff Alves Porto:** Show.

**Aurelio Saraiva:** ele já vai só acho que só tem que atualizar porque eu acho que tá desatualizado em relação quando o Manu copiou aí, tá? Eu testei.

**Manoel Jose De Freitas Neto:** Ah, tá.

**Aleff Alves Porto:** Então beleza.

**Manoel Jose De Freitas Neto:** Ah, tá f

**Aurelio Saraiva:** Eu testei agora a pouco aí, tá? E tá funcionando direitinho, tá? Não sei se vai ter que alterar alguma coisa especificamente na os rod que a gente já usa, tá? Mas não sei, esse aí já tá funcionando, tá?

  
  

### **01:00:18**

  

**Aurelio Saraiva:** Se você quiser já usar.

**Aleff Alves Porto:** Nos show de bola. Então eu

**Aurelio Saraiva:** Eu movi o eu movi o do arquitectic para ir já, né? Então dá para mover outro também tranquilamente agora.

**Aleff Alves Porto:** Ah, beleza, show de bola.

**Daniel Gonçalves:** Show. Eh, aí a eu acho que do Harness as evoluções e os cards estão mapeados ali na Acho que conforme vai ter mais inputs também, mais feedbacks, a gente vai criando. O que não tem é os cards dessa frente, né, Manu, do review e afins. Eh, como é que você acha que é melhor assim, tipo, ter um uma spike que entender caminhos ali? Eh, acho que vai ser um discover ali mesmo.

**Manoel Jose De Freitas Neto:** É, eu acho que vai ser. Vamos criar um código ali de um card ali de Spike B. Eu já tenho uma ideia inicial do que fazer e aí eu troqueio lá.

**Daniel Gonçalves:** Uhum. Boa. Eh, aí sobre o zelador, Aurélio, eu tô com a a Carol e o Raul, né?

  
  

### **01:01:28**

  

**Daniel Gonçalves:** Eles querem usar aquele fluxo lá de orquestration,

**Aurelio Saraiva:** Угу.

**Daniel Gonçalves:** que eu acho que é diferente do de cator. Eh, ou na verdade, talvez a gente pode instrumentar isso pro time de cateló, tipo esses, porque eles já estão fazendo isso manualmente. Tipo, eles pegam eh dados ali do Mixpanel, tipo, tem um um plugin lá que o Raul roda na no PC dele, busca ali os dados, tipo MCP e afins. Aí gera a o fluxo lá de KPI e afins. E na hora de implementar ele ele tá chamando harness localmente na máquina dele. em algum momento vai achar isso online,

**Aurelio Saraiva:** Tá?

**Daniel Gonçalves:** daria para usar o zelador.

**Aurelio Saraiva:** Eh, cara, não precisa nem usar os Não precisa nem tá online, tá? Assim, você acha que o dele ele eh e a sessão que ele tiver tiver acesso ao GitHub, né? Eh, ele pega todos os dados, ele manda abrir uma iso no repositório, se ele sabe exatamente qual repositório, né? Eh, abre iso repositório, marca a label do do zelador e ele executa.

  
  

### **01:02:39**

  

**Aurelio Saraiva:** Tipo,

**Daniel Gonçalves:** Угуm.

**Aurelio Saraiva:** o ponto é em vez dele executar o hard na máquina dele, né, tipo dar o comando, ele só faz a skill dele e manda abrir uma iso do uma iso no repositório para iniciar o a codificar. teoricamente não modelada no dia a dia aqui dele, mas ajuda a validar essa essa entrada de essa entrada de demanda, né? Uma vez que validou,

**Daniel Gonçalves:** Угу.

**Aurelio Saraiva:** né? Aí sim a gente deixa essa primeira parte online aí, né? Independente se é catelol ou não, né?

**Daniel Gonçalves:** Угу. M. Não, beleza. Mas antes de tudo ele também precisa deixar online essa questão de pegar dados do Mixpen e o Dodg afim, né?

**Aurelio Saraiva:** É sim,

**Daniel Gonçalves:** Tipo,

**Aurelio Saraiva:** mas eu acho que eles têm que gerar mais aprendizado ainda, né? Do que a gente colocar esse negócio online, né?

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** Porque tem que ver o que que eles estão fazendo aí, né? Pegar d mixpin é uma coisa muito abstrata, né? Eh, do tipo,

  
  

### **01:03:26**

  

**Daniel Gonçalves:** Sim.

**Aurelio Saraiva:** cara, eh, existe marcação que aquela métrica do mixpenio é desse repositório, né? Então, se não tiver isso claro, né? Não adianta eu conectar o mixpen ali, né? Por que que eu consigo pegar médico datad?

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** Porque existe um repositório por eh por serviço, né?

**Daniel Gonçalves:** Sim,

**Aurelio Saraiva:** E o Mixpenner não tem essa marcação, né? Então, a gente tem que entender um pouquinho mais dessa dinâmica aí antes de querer eh deixar ela online, né?

**Daniel Gonçalves:** sim. É, eu acho, eu acho curioso, né? Tipo, beleza, que é bug de produto, essas coisas, mas tipo, tem pessoas nada técnicas puxando essa frente ali, sabe? Eu acho que vai gerar ruído ali na frente, mas vou trocar essa ideia com eles ali.

**Aurelio Saraiva:** É, alguém tem que revisar ainda ess perde, né?

**Daniel Gonçalves:** Sim, mas uma vez que a gente resolve a revisão do PR também, talvez nem isso é alguém.

**Aurelio Saraiva:** Sim, verdade, gente. Vou precisar ir para a próxima. Vou falou.

**Daniel Gonçalves:** Beleza. Eu acho que de planning é isso, galera. Eh, eu conversei com o Thiago também, com Thiago conversou com a Nalu. É provável que o Mateus venha para nós aqui. Eh, deixa eu só ver a data. É em outubro, mas eh na metade de outubro ainda não tem uma data certa, é porque parece que ele vai tirar férias agora. Eh, aí ele voltando das férias e finalizando uma atividade lá de Catelió, então a gente vai receber um reforço aí de mais uma pessoa pra nossa factory.

**Aleff Alves Porto:** Muito bom.

**Manoel Jose De Freitas Neto:** É, vai ser bom.

**Aleff Alves Porto:** Mais uma mente para pensar aí nas ter mais criatividade.

**Daniel Gonçalves:** Sim. Beleza, pessoal. Acho que é isso. Eh,

**Manoel Jose De Freitas Neto:** Bora.

**Daniel Gonçalves:** vamos conversando aí.

**Manoel Jose De Freitas Neto:** Fechou. Valeu,

**Daniel Gonçalves:** Valeu,

**Manoel Jose De Freitas Neto:** gente.

**Daniel Gonçalves:** pessoal.

**Manoel Jose De Freitas Neto:** É nós.

**Aleff Alves Porto:** Valeu. Bom dia,

  
  

### **A transcrição foi encerrada após 01:05:55**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr