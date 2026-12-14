# **ð Observações**  

 ago. 20, 2026

## **Appsec e safe-settings**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Roberta Samistraro Tomigian](mailto:roberta.samistraro@creditas.com) [Reison do Vale](mailto:reison.vale@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br)

Anexos [Appsec e safe-settings](https://calendar.google.com/calendar/event?eid=M21qMTRvb3UwbDhhYTRhMjAwajlxdGRiMm8gcmVuYXRvLnphbm5vbkBjcmVkaXRhcy5jb20uYnI)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?usp=drive_web&tab=t.pb3x3alnn93x) 

  
  

### **Resumo**

Reunião validou mecanismos de bloqueio do GitHub via Rule Sets e Semgrep para segurança centralizada.  
  
**Análise de Bloqueios e Segurança**  
A equipe constatou que o sistema de segurança anterior era ineficaz, confirmando que bloqueios críticos não funcionavam conforme esperado. O grupo investigou a integração do Semgrep com GitHub para garantir bloqueios reais.  
  
**Validação de Rule Sets**  
Testes práticos no repositório Atlas confirmaram que o Semgrep bloqueia merges corretamente, apesar de falhas visuais no dashboard. Ficou decidido usar propriedades customizadas para testes controlados.  
  
**Estratégia de Implementação**  
Foi estabelecida a adoção de Rule Sets como padrão evolutivo de proteção, superando o Branch Protection. Decidiu-se aplicar o Semgrep obrigatoriamente em todos os repositórios para garantir conformidade total.

  
  

### **Próximas etapas**

  - \[Rafael Leonardo\] Desativar comentário: Desativar a notificação automatizada que provou ser inútil.
  - \[Rafael Leonardo\] Investigar logs: Analisar o histórico de logs do GitHub para verificar se o Semgrep funcionava antes da atualização.
  - \[Roberta Samistraro Tomigian\] Realizar merge: Efetuar a fusão da solicitação de envio aberta para permitir o teste.
  - \[Aurelio Saraiva\] Investigar configurações: Analisar as configurações dos repositórios e os logs de verificação para compreender o comportamento dos processos.
  - \[Willian Dos Reis\] Investigar PRs: Analisar se os pull requests não mesclados foram abandonados ou bloqueados pelo Semgrep.
  - \[A equipe\] Testar Ruleset: Criar Pull Request no safe settings para aplicar a condicional de custom property em um projeto de teste.
  - \[A equipe\] Abrir Chamados: Contatar o suporte do Semgrep para esclarecer as garantias de bloqueio de mesclagem em pipelines.
  - \[Renato Zannon\] Revisar Filtros: Investigar a falha de aplicação do Ruleset nos repositórios para garantir que o bloqueio funcione corretamente.
  - \[Rafael Leonardo\] Analisar Arquivos: Continuar a análise de divisão de arquivos para o Ruleset de segurança.
  - \[Roberta Samistraro Tomigian\] Criar Custom Property: Desenvolver a nova configuração de custom property para o repositório e enviar para aprovação do time.
  - \[Willian Dos Reis\] Agendar Reunião: Organizar uma sessão de acompanhamento pela manhã para compartilhar as notas e revisar o progresso.
  - \[O grupo\] Testar Configurações: Realizar os testes de merge e comportamento do Semgrep após as alterações nas configurações.
  - \[O grupo\] Planejar Annotations: Definir uma estrutura de custom property para os metadados de projetos como tier, tribe e squad.

  
  

### **Detalhes**

  - **Grupo de Automação e Permissões**: Roberta Samistraro Tomigian e Aurelio Saraiva discutiram a estrutura de permissões no GitHub, especificamente sobre o grupo Automation e o robô Banco Fácil. Aurelio Saraiva esclareceu que o "robô Banco Fácil" e o aplicativo de mesmo nome são entidades distintas; o aplicativo possui onipresença no GitHub e não pode ser adicionado a grupos, enquanto o "robô" funciona como um usuário humano para permitir liberações de bypass ([00:00:13](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.7hjzt1qbhgao)).
  - **Rate Limits do Developer Hub**: Rafael Leonardo explicou que o Developer Hub enfrenta limitações de taxa (rate limits) na API REST do GitHub devido ao alto número de repositórios (mais de 3 mil) escaneados periodicamente. Para mitigar isso, a organização utiliza múltiplas GitHub Apps, dobrando a capacidade de taxa, já que o limite é aplicado por aplicativo ([00:02:44](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.iuzrw76o94s6)).
  - **Exceções do Developer Hub**: Rafael Leonardo detalhou que a GitHub App do Developer Hub é usada exclusivamente por essa ferramenta, sem outros acessos externos. Como o processo de criação de repositórios e templates é centralizado no Developer Hub, o qual realiza commits automáticos na branch padrão, essa automação requer permissões de bypass para evitar problemas de bloqueio caso o processo de commit automatizado falhe ([00:04:05](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.qtmnob9699hb)).
  - **Safe Settings e Modo de Avaliação**: Willian Dos Reis, Rafael Leonardo e Aurelio Saraiva discutiram a implementação do Safe Settings no modo evaluate. O objetivo é permitir a visualização de potenciais bloqueios e impactos antes de aplicar a política de forma definitiva, evitando que erros na configuração do YAML bloqueiem a organização inteira durante o tempo de sincronização ([00:06:39](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.4gtky4b75vk0)).
  - **Labels de Bypass e Procedimentos de Emergência**: Willian Dos Reis e Rafael Leonardo abordaram como labels de bypass podem ser adicionados a Pull Requests após a aprovação nos critérios de incidente, permitindo o merge. Foi discutida a importância de manter esses processos para evitar chamados de emergência (on-call) desnecessários durante finais de semana ([00:09:51](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.b0o6m7cieidr)).
  - **Verificação da Segurança Anterior**: Renato Zannon, Rafael Leonardo e Aurelio Saraiva debateram se as regras de segurança estavam efetivamente funcionando antes da implementação do Safe Settings. Houve ceticismo geral sobre a eficácia do bloqueio anterior, com Aurelio Saraiva afirmando que, com base em testes recentes de scripts e atualizações, não houve bloqueios que deveriam ter ocorrido, sugerindo que o sistema de bloqueio anterior não estava operacional ([00:12:03](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.o9kqw6m2awor)).
  - **GitHub Required Checks e Automação**: Renato Zannon explicou o funcionamento dos "required checks" no GitHub, observando que, se uma regra exige um check, o GitHub bloqueia o merge mesmo que o check nem tenha sido executado (por exemplo, em pushes diretos sem Pull Request). Isso justifica a criação de exceções para automações que realizam pushes, garantindo que elas possam operar sem passar por solicitações de revisão ([00:15:10](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.1u6tto8zkm11)).
  - **Análise Histórica de Bloqueios**: Reison do Vale, Renato Zannon e Roberta Samistraro Tomigian discutiram por que vulnerabilidades críticas não pareciam estar bloqueando merges no passado. A conclusão foi que o bloqueio de Pull Requests por vulnerabilidades críticas provavelmente não estava funcionando conforme o esperado, e a percepção de que funcionava era falha ([00:17:43](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.1hypge38863l)).
  - **Investigação de Mecanismos de Bloqueio**: Rafael Leonardo e Renato Zannon investigaram se o comportamento de bloqueio era derivado de Rule Sets ou de outra funcionalidade do Semgrep. O grupo discutiu a necessidade de encontrar um Pull Request antigo para investigar o que causou o bloqueio ou a falta dele, visando entender as nuances do comportamento do GitHub ([00:20:30](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.yn2h9zlin67q)).
  - **Reprodução de Bloqueios e Sincronização**: Roberta Samistraro Tomigian e os participantes discutiram a tentativa de reproduzir bloqueios usando um Pull Request. Rafael Leonardo explicou que existe um atraso de cerca de 20 minutos para a aplicação de regras após o merge devido ao processo de sincronização do GitHub ([00:22:49](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.23h2g89v0nr1)).
  - **Feedback do Modo Evaluate**: Roberta Samistraro Tomigian e Renato Zannon notaram que o modo evaluate não gera mensagens visíveis no botão de merge do GitHub, o que dificulta o feedback imediato para o usuário sobre o que seria bloqueado. O grupo buscou esclarecimentos sobre o comportamento esperado dessa interface ([00:25:47](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.luukrdsinbsk)).
  - **Integração do Semgrep e Comportamento de Regras**: Willian Dos Reis e Rafael Leonardo examinaram a documentação do Semgrep sobre a criação de Rule Sets. Foi levantada a dúvida se a integração do Semgrep atua diretamente nos bloqueios de pipeline ou se depende totalmente da configuração externa de Rule Sets no GitHub ([00:29:03](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.jgcvdjl1pqi3)).
  - **Interação com Auto Merge**: Aurelio Saraiva explicou que o "Auto Merge" é utilizado em vários projetos para agilizar atualizações e deploys sem necessidade de revisão humana constante. O grupo discutiu como essa funcionalidade interage com as verificações de segurança e se bloqueios seriam aplicados corretamente nesse fluxo ([00:31:31](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.9picpein5ypk)).
  - **Lógica de Bloqueio**: Renato Zannon e Willian Dos Reis discutiram se o conceito de "blocking finding" do Semgrep implica automaticamente em um bloqueio de pipeline. Eles chegaram a um consenso de que, sem a configuração correta do Rule Set no GitHub, o Semgrep pode identificar problemas sem bloquear o merge ([00:34:32](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.t7fmzi19ln8f)).
  - **Estratégia com Custom Properties**: Aurelio Saraiva sugeriu o uso de propriedades personalizadas (custom properties) para aplicar Rule Sets apenas em repositórios específicos de teste, permitindo uma validação controlada antes da aplicação organizacional ([00:36:47](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.244f2ao8kd3f)).
  - **Revisão de Logs e Execução de Checks**: Rafael Leonardo revisou os logs dos últimos 180 dias e não encontrou histórico de remoção do check do Semgrep em Rule Sets. O grupo discutiu o comportamento de Pull Requests que não rodaram checks e como isso impede o merge, comparando com situações de indisponibilidade do GitHub Actions ([00:38:35](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.r228ytgh9qa)).
  - **Cenários de Falha de Check**: Renato Zannon e Rafael Leonardo destacaram o problema de design do GitHub onde não há diferenciação clara entre um check que falhou e um check que não executou, ambos resultando em bloqueios se forem marcados como obrigatórios ([00:42:13](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.fc2yi9slftpi)).
  - **Próximos Passos na Configuração**: Roberta Samistraro Tomigian e Willian Dos Reis concordaram em prosseguir com a implementação de custom properties para testar o bloqueio em um ambiente controlado, evitando impactos em toda a organização enquanto validam a eficácia da política ([00:44:36](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.m98u08otkv6t)).
  - **Conceitos de Dry Run vs Evaluate**: Willian Dos Reis e Renato Zannon discutiram a distinção entre "dry run" e o modo "evaluate". Eles esclareceram que o modo evaluate atual não simula o futuro, mas reporta o estado atual, e que a estratégia de testar em um projeto piloto com vulnerabilidades críticas inseridas propositalmente seria mais eficaz ([00:46:00](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.je1pr67aj4ox)).
  - **Plano de Suporte Externo**: O grupo decidiu abrir chamados de suporte para o Semgrep e outros fornecedores para obter esclarecimentos técnicos sobre como garantir que o bloqueio de merges ocorra conforme as severidades definidas, dada a complexidade e a falta de visibilidade nas configurações ([00:48:24](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.r04p8bebcoa6)).
  - **Teste em Tempo Real no Repositório Atlas**: Roberta Samistraro Tomigian realizou o reopening de um Pull Request no repositório Atlas para observar se o Rule Set aplicado teria efeito. Os participantes acompanharam o processo para validar se o bloqueio seria disparado ([00:51:21](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.ptkipuuprdk0)).
  - **Clarificação de Rule Sets vs Branch Protection**: Renato Zannon explicou que Rule Sets são a evolução do Branch Protection. Enquanto o antigo Branch Protection era focado em branches específicas, os Rule Sets oferecem regras mais sofisticadas e abrangentes, aplicáveis a múltiplas branches e com maior granularidade, sendo a ferramenta correta para gerenciar a proteção atual ([00:55:27](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.u23wx6h9f6t1)).
  - **Interação entre Rule Sets e Proteção de Branch**: Roberta Samistraro Tomigian e Renato Zannon discutiram a coexistência de Rule Sets (R sets) e a proteção de branch no GitHub. Renato Zannon esclareceu que ambos os recursos permanecem disponíveis e que a configuração de um não sobrescreve o outro; se uma regra de bloqueio for definida em qualquer um deles, a ação será impedida, funcionando como múltiplas camadas de verificação ([00:58:39](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.jhtymgvfcksk)).
  - **Investigação de falhas na execução do Semgrep**: Renato Zannon notou que o Semgrep não estava sendo executado em uma PR específica no repositório Atlas. Roberta Samistraro Tomigian e Renato Zannon debateram se a natureza privada ou interna do repositório afetava a execução, mas Renato Zannon verificou os filtros e confirmou que o Semgrep deveria ser acionado para ambos os tipos de repositório. Para diagnosticar a causa do problema, Renato Zannon decidiu criar uma nova branch e abrir uma nova PR ([00:59:35](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.w919suiuwyij)).
  - **Replicação da PR para fins de teste**: Durante a investigação, Renato Zannon e Roberta Samistraro Tomigian optaram por replicar a descrição da PR existente em uma nova branch para verificar se o problema persistia. A equipe discutiu o processo de teste enquanto realizava a configuração necessária para validar se o comportamento do Semgrep mudaria com uma nova tentativa de merge ([01:02:15](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.ymfwybw5pubk)).
  - **Diagnóstico do comportamento de execução no Dashboard**: Willian Dos Reis, Renato Zannon e Roberta Samistraro Tomigian analisaram por que o Semgrep não aparecia imediatamente na interface do Insight. A equipe concluiu que o job provavelmente é executado, mas a avaliação visual ou o reporte no dashboard pode ocorrer apenas no momento do merge ou apresentar um atraso. Renato Zannon demonstrou que, mesmo sem aparecer no painel de controle, o check do Semgrep estava bloqueando o merge, confirmando a funcionalidade do sistema ([01:04:52](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.mfzpy4azxvzi)) ([01:08:20](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.zguhd2w63ck4)).
  - **Estratégia de testes e Propriedades Customizadas**: Após confirmarem que o bloqueio de merge funcionava conforme o esperado, o grupo discutiu formas de testar bypasses sem afetar o ambiente de produção. Renato Zannon sugeriu utilizar uma propriedade customizada ou um Rule Set específico para um repositório de testes. Roberta Samistraro Tomigian se comprometeu a realizar as alterações nas propriedades e submeter para aprovação da equipe ([01:10:16](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.q1llu2qp6sjm)).
  - **Melhorias em anotações de repositórios**: Willian Dos Reis sugeriu a implementação de Rule Sets voltados para anotações de metadados, como nível (tier), tribo e squad, observando que muitos projetos carecem dessas informações, o que prejudica a visibilidade nos dashboards do Semgrep no Develop. A equipe concordou que essa estrutura facilitaria o filtro e a gestão dos projetos ([01:13:40](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.1sk7ts6own59)).
  - **Filtragem de repositórios e aplicações**: Renato Zannon e Willian Dos Reis discutiram como aplicar as regras do Semgrep, considerando aplicações públicas e privadas. Eles avaliaram a possibilidade de tornar o Semgrep obrigatório apenas para aplicações expostas publicamente, mas Renato Zannon alertou que essa estratégia seria ineficaz, pois o Semgrep deixaria de ser obrigatório para repositórios internos, comprometendo o bloqueio de vulnerabilidades críticas ([01:15:27](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.m39b3hdzs2o4)).
  - **Encerramento e próximos passos**: A equipe concluiu que o entendimento alcançado sobre o funcionamento do GitHub e do Semgrep será útil para futuras entregas. Eles planejaram finalizar as alterações e realizar os testes no dia seguinte. Willian Dos Reis agendou um encontro para a manhã seguinte para alinhar os resultados, embora Roberta Samistraro Tomigian tenha alertado sobre um compromisso com o evento Builders League após as 10:30 ([01:17:43](https://docs.google.com/document/d/1I63pG5RJ5XMZFe_CaaHyVo3QDqa3iWPubkJYC4MKwKA/edit?ouid=108913238464406425154#heading=h.2uo7x2j4i5cx)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=gJS2WrJVZQnhJzbw1IIUDxIVOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 20, 2026

## **Appsec e safe-settings - Transcrição**

### **00:00:13**

  

**Roberta Samistraro Tomigian:** Olá, boa tarde.

**Aurelio Saraiva:** Oi, Roberta, tudo bom?

**Roberta Samistraro Tomigian:** Tudo bem e você?

**Aurelio Saraiva:** Tudo bem. Estamos aqui mais um dia para falar de segurança.

**Roberta Samistraro Tomigian:** Que bom. Mais um dia. É isso.

**Aurelio Saraiva:** M.

**Roberta Samistraro Tomigian:** Chegamos com tudo aí causando aí. Então, ai Aurélio, aproveitando o Você tá aí, Will chegou a perguntar para ti a respeito aí, Will, você chegou a perguntar do robô aí?

**Willian Dos Reis:** Não, ainda não. Eu tava lendo ali. Boas tardes, pessoal.

**Aurelio Saraiva:** Oi,

**Willian Dos Reis:** Tá dando só uma lida ali.

**Roberta Samistraro Tomigian:** Boa tarde.

**Aurelio Saraiva:** gente, tudo bom?

**Roberta Samistraro Tomigian:** Primeiro, obrigada pela avaliação,

**Willian Dos Reis:** Belezinha.

**Roberta Samistraro Tomigian:** Aurélio. Eh, aí eu vi que vocês já aprovaram, já mandaram até um um outro comit antes, só que daí teve teve um que você colocou um grupo que é Automation, ah, esqueci o nome, deixa eu ver.

  
  

### **00:01:14**

  

**Aurelio Saraiva:** Automation.

**Roberta Samistraro Tomigian:** Automatic isso aí.

**Aurelio Saraiva:** Sì.

**Roberta Samistraro Tomigian:** Eu vi que dentro desse grupo tá o robô o robôob app. Eh, será que não daria para remover a linha? que a gente já tinha de integração com Robank fácil,

**Aurelio Saraiva:** Eh,

**Roberta Samistraro Tomigian:** grupo, né? Então, tipo, meio que talvez fique duplicado ele não

**Aurelio Saraiva:** eh, não, não, não é duplicado não, tá? Existe um aplicativo, tá?

**Roberta Samistraro Tomigian:** tá,

**Aurelio Saraiva:** Existe um aplicativo chamado robô Banco Fácil e existe um usuário chamado Banco Fácil,

**Roberta Samistraro Tomigian:** tá?

**Aurelio Saraiva:** tá?

**Roberta Samistraro Tomigian:** Ah, tá. Ele tem o mesmo

**Aurelio Saraiva:** O isso, isso, o aplicativo eles não conseguem entrar,

**Willian Dos Reis:** Eh,

**Aurelio Saraiva:** eh,

**Roberta Samistraro Tomigian:** nome.

**Aurelio Saraiva:** a gente não consegue adicionar aplicativo dentro de grupos do GitHub, né? Eles são eh, sei lá, onipresente, digamos assim, né?

  
  

### **00:02:00**

  

**Aurelio Saraiva:** Por isso que é assim,

**Rafael Leonardo:** Ja.

**Aurelio Saraiva:** são diferentes ali. E aí,

**Roberta Samistraro Tomigian:** Entendi.

**Aurelio Saraiva:** Rafa?

**Roberta Samistraro Tomigian:** É, Rafa.

**Willian Dos Reis:** então só os dois ids mesmo, né?

**Aurelio Saraiva:** São são aqui é um aplicativo do Ranf, o outro é um usuário do Banco Fáil, né? É que aí é é que aí também existe, por que que existe o grupo ali,

**Roberta Samistraro Tomigian:** Так.

**Aurelio Saraiva:** né? User automation, né? É porque a gente não consegue liberar permissão para um usuário específico fazer bypass.

**Willian Dos Reis:** Não,

**Aurelio Saraiva:** Não existe esse esse recurso ali, né? Então a gente só consegue liberar times, né? E aí a gente teve que criar um time user automation, botar o robô banc fácil dentro,

**Willian Dos Reis:** só para realmente dançar vários vários lugar.

**Aurelio Saraiva:** que é um usuário, digamos assim, humano fake, né, para poder liberar ali dentro.

**Willian Dos Reis:** mesmo que a pessoa entrada entregar às vezes é interessantear

**Aurelio Saraiva:** Tô dando contexto aqui,

**Willian Dos Reis:** mesmoão,

  
  

### **00:02:44**

  

**Aurelio Saraiva:** Rafa,

**Roberta Samistraro Tomigian:** Boa.

**Willian Dos Reis:** só para deixar bem clar

**Aurelio Saraiva:** do porque que existe vários diferentes.

**Roberta Samistraro Tomigian:** E aqueles outros lá do backstage, developer hub, eles são para outras automações.

**Rafael Leonardo:** Cara, M. mais ou menos. Eh, o, tipo, o Git Hub tem um problema que é você tem eh rate limit na IPI REST e cara, a gente bate porque a gente tem 3K repole e aí o Developer Hub escaneia todos os rep da organização de tempos em tempos e quando ele faz isso, ele bate o rate limit. Eh, a gente tem mais de uma GitHub app para poder ficar fazendo eh sutch do rate limit. E aí a gente dobra o rate, aumenta o rate, porque o rate limit é por app. Então se você tem duas apps numa instalação, numa numa aplicação só, você, se você consegue usar as duas, você soma o rate límite das duas. Eh, por isso que a gente tem algumas apps pro developer hub.

**Roberta Samistraro Tomigian:** Maravilha.

**Reison do Vale:** Entendido.

**Roberta Samistraro Tomigian:** Agora sentido.

**Rafael Leonardo:** E aí, ah, por que que eu tinha comentado que valeria ter sessão para ele? pelo menos inicialmente assim, cara, a GitHub app do developer Hub só é usada pelo Developer Hub, então não tem outras, tipo, ela não tem C, não tem outras pessoas que t acesso e tal.

  
  

### **00:04:05**

  

**Rafael Leonardo:** E hoje ele, o único fluxo de iteração dele de escrita em GitHub é quando ele vai criar um repositório. Eh, porque a gente agora as pessoas não podem mais criar repositório manualmente, elas não podem mais criar template manualmente, elas não podem mais fazer nada no Rub manualmente. Elas têm que ir lá no developer hubar o tempelas, se elas quiserem que elas sejam. E aí, tipo, hoje o essencialmente o time de foundation e technical leadership, só quem olha para lá é o Aurélio Edu, mas enfim, eh, Technical Leadership no geral são reviewers de novos templates. Eh, e aí com isso a gente consegue ter alguma porta de entrada, tipo, não é mais vársia de, ah, eu vou criar um template aqui que não faz o menor sentido e amanhã você olha lá na hora de criar um repositório, tem 20 templates diferentes, 10 são duplicados. Eh,

**Reison do Vale:** О.

**Rafael Leonardo:** então isso não existe mais na criação de template e nem na criação de repositório, porque agora para criar um repo, eh, você tem que ir lá no developer hub aí ele vai pegar o template, vai clonar e vai comitar arquivo na default. O que ele comita de arquivo é catalogue info, codeer, tipo esse tipo de coisa. Mas se ele quebrar eventualmente com algum problema de permissão, porque sei lá, o SRAP não deixou ele fazer comit arquivo, cara, o wapper disso por parte do do backstage é uma bosta.

  
  

### **00:05:31**

  

**Rafael Leonardo:** assim, o processo de trbucho tinha ficar péssimo, eh, dado que ele não é usado para comitar arquivos arbitrariamente. É, cara, eu acho que é o tipo de situação que que eventualmente talvez valha mais a pena a gente identificar no sem grap se tá tendo algum tipo de, sei lá, eh, vulnerabilidade crítica, sendo introduzida por ele e resolvendo o template, eh, do que, putz, de repente Yeah. uma experiência péssima de trouble shooting uma app que só cria repositório. E esse foi o racional de sugerir ele como uma das exceções listadas.

**Renato Zannon:** Boa tarde, gente. O cara que marca a reunião e chega atrasado, né?

**Willian Dos Reis:** Pode.

**Rafael Leonardo:** O cara que falou que eu e o Aurélio não tinha espaço na agenda,

**Reison do Vale:** M.

**Rafael Leonardo:** né?

**Renato Zannon:** Ô,

**Rafael Leonardo:** Enfim.

**Renato Zannon:** ô,

**Willian Dos Reis:** Eh, mas a gente tem um plano,

**Renato Zannon:** foi confirmar, foi confirmar porque os caras tavam,

**Willian Dos Reis:** mé,

**Renato Zannon:** tavam cheios.

**Willian Dos Reis:** mas ele envolve a Beleza. Eh, uma pergunta só nessa última versão, Rafa, o enforcement ele tá como evaluate, né? Vamos

**Rafael Leonardo:** Isso aí você vai conseguir ver o que seria, o que passaria e o que seria bloqueado.

  
  

### **00:06:39**

  

**Willian Dos Reis:** manter

**Rafael Leonardo:** E aí, cara, tipo, eh, quanto antes a gente meros dois aprovos. Eh,

**Willian Dos Reis:** que ganha

**Rafael Leonardo:** ele, sei lá, tem um delay de talvez 20 minutos entre você dar o merge e ele ser aplicado lá no organization,

**Willian Dos Reis:** que

**Rafael Leonardo:** mas aí ele tá mostrando um dif do que vai mudar nos depositórios.

**Willian Dos Reis:** academia

**Rafael Leonardo:** Eh, p\*\*\*\*, é bem louco isso aí, cara. Uma pena que para label ele, tipo, cara, o DIF é sem fim, porque ele vai listar todos os que ele vai label.

**Willian Dos Reis:** diferente.

**Rafael Leonardo:** Eh, na prática tá não usual isso aí,

**Willian Dos Reis:** E o plano mais básico.

**Rafael Leonardo:** mas enfim.

**Willian Dos Reis:** Daí essa é a lista do bypass, né?

**Rafael Leonardo:** Essa é a lista de é mais fácil ver no review, mano, do que nesse comentário aí.

**Aurelio Saraiva:** Esse comentário podia ser desativado,

**Willian Dos Reis:** Tá.

**Rafael Leonardo:** É,

**Aurelio Saraiva:** acho Porque parece que completo.

**Rafael Leonardo:** eu vou desativar porque é, prometeu muito,

**Roberta Samistraro Tomigian:** Eh Ja.

**Willian Dos Reis:** Ah, eu fui já no no Tá.

**Rafael Leonardo:** mas

**Willian Dos Reis:** E a gente vai manter os admins dos projetos,

**Rafael Leonardo:** não, não, não, não, calma, não vamos manter admin de projeto, não.

  
  

### **00:07:44**

  

**Rafael Leonardo:** Eh,

**Willian Dos Reis:** tá?

**Rafael Leonardo:** a organization admins são admins da organization da Credita do GitHub,

**Willian Dos Reis:** Hum.

**Rafael Leonardo:** não do projeto. Tipo, aí deve ter só, sei lá, o Aurélio Zon, time de AM. Eh, acho que eu e o Evandro ainda estamos, mas enfim. Eh, agora que a gente tem o Safe Serings, dá até para repensar quem é organization

**Willian Dos Reis:** Tá beleza.

**Rafael Leonardo:** admin,

**Willian Dos Reis:** Não fechou. Então a gente segue e analisa, né, os resultados, né?

**Rafael Leonardo:** cara. assim, eh, isso é só, isso é só subir no modo evaluate é essencialmente para, dado que isso já tava rodando,

**Willian Dos Reis:** Então

**Rafael Leonardo:** é essencialmente para evitar problema de síntax,

**Willian Dos Reis:** combina

**Rafael Leonardo:** tá? Eh, putz, eu não esperaria ver eh,

**Willian Dos Reis:** precisa terida.

**Rafael Leonardo:** eu não esperaria ver bloqueios acontecendo aqui,

**Willian Dos Reis:** Então praticamente a gente vai pode

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** dado que, putz, quando tava rodando, vocês viram um ou outro caso de gente dando bypass.

**Willian Dos Reis:** acreditar

**Rafael Leonardo:** né? Então, essencialmente eh eh isso é mais

  
  

### **00:08:47**

  

**Willian Dos Reis:** essa

**Rafael Leonardo:** conservadorismo de uma de uma empresa adotando uma nova tecnologia, no caso safe settings, do que imaturidade da política que tá lá no Sengrep. Yeah.

**Aurelio Saraiva:** É, e tem questão também do eh é que assim, quando a gente também tá fazendo via interface GitHub, né, é mais fácil a interface ela tá gerenciando uma série de configurações, nomenclatura, tudo mais, né? Quanto é fazendo viemo, eu posso botar um algum erro ali que assim ele não vai validar tudo e eu posso simplesmente colocar algo que bloqueia todo mundo de uma vez só, né?

**Willian Dos Reis:** Isso.

**Aurelio Saraiva:** E como tem um tempo ali de sincronização, né?

**Willian Dos Reis:** Eh,

**Aurelio Saraiva:** Abrir um PR para resolver, deixaria pelo menos eh pelo menos uma meia hora com tudo bloqueado. Então é bom ligar no valuation, né? Principalmente se a gente vai colocando cheques novos, porque isso não tem validação,

**Willian Dos Reis:** você

**Aurelio Saraiva:** né? Eh, vê o comportamento e aí abre o outro perilando, né? Coisa coisa simples,

**Willian Dos Reis:** aí ouve outro ponto

**Aurelio Saraiva:** né?

**Roberta Samistraro Tomigian:** M.

  
  

### **00:09:51**

  

**Willian Dos Reis:** seria acho que O bypass é que não tem nada relacionado aos BOPS, né? Não seria aqui, né? Por exemplo, a gente deixar o sem grap passar se for um BOP,

**Aurelio Saraiva:** Eh,

**Willian Dos Reis:** não seria nesse

**Rafael Leonardo:** Ah, isso já tá aqui,

**Roberta Samistraro Tomigian:** É naquele robô.

**Rafael Leonardo:** na verdade.

**Roberta Samistraro Tomigian:** É no robô bank.

**Willian Dos Reis:** Ah, tá. Já vai dentro do robô B, tá?

**Rafael Leonardo:** É esse esse bypassor aqui.

**Aurelio Saraiva:** ele tem essa permissão aí.

**Willian Dos Reis:** Tá.

**Aurelio Saraiva:** Ele ele dá autom ele dá autom.

**Willian Dos Reis:** Eh,

**Rafael Leonardo:** Tem uma labbook, você pode adicionar no PR depois que ele é aprovado lá nos critérios

**Willian Dos Reis:** vaiar

**Rafael Leonardo:** de eh classificação como incidente. E aí se você adiciona label, ele faz o

**Aurelio Saraiva:** Ah, ele já Ah,

**Rafael Leonardo:** merge.

**Aurelio Saraiva:** não sabia que ele fazia isso não. Não tinha prado atenção nesse

**Willian Dos Reis:** com diferente

**Rafael Leonardo:** É,

**Aurelio Saraiva:** detalhe.

**Rafael Leonardo:** eu devo, eu fiz broadcast dessa informação muito mal, mas foi proposital também. Eh, sim.

  
  

### **00:10:52**

  

**Willian Dos Reis:** Tá. Não, só porque evitar on call aí final de semana ou ficar a ligação e por causa de bop, né?

**Renato Zannon:** Perfeito. É, apesar de que é o que a gente tava conversando lá no eh lá na DM, né, cara, a gente tá falando de uma perra emergencial que está introduzindo uma vulnerabilidade e não pode esperar segurança. Cara, isso deveria ser o ed case do edim. Eh, então assim,

**Aurelio Saraiva:** Угуm.

**Renato Zannon:** legal que a gente já tá levando isso em conta, mas se não tivesse também não não p\*\*\*, né? Enfim. Eh, eu queria comentar só, na verdade,

**Willian Dos Reis:** Ка.

**Renato Zannon:** eh, eu tô na dúvida se isso estava funcionando

**Rafael Leonardo:** Total,

**Renato Zannon:** antes, eh, porque se tivesse, a gente já teria descoberto esse tipo de problema aqui do dos dos botes de automação.

**Rafael Leonardo:** cara, eu não fui atrás. atás de olhar o ditlog para ver quando mudou e quando desmudou, porque eu fiquei com preguiça,

**Willian Dos Reis:** fazer.

**Rafael Leonardo:** confesso, mas eu vou olhar agora e entender.

**Aurelio Saraiva:** Yeah.

**Willian Dos Reis:** Tá fazendo uma tá

**Rafael Leonardo:** desse eu disse fiz isso quando eu coloquei o Safe Serings ou se alguém fez antes.

  
  

### **00:12:03**

  

**Rafael Leonardo:** E inclusive até compartilhando assim,

**Willian Dos Reis:** fazendo

**Rafael Leonardo:** o motivo pelo qual a gente tá usando safe settings é essencialmente para desfazer coisas que eh eventualmente, enfim, pessoas têm permissão para editar manualmente lá na organization. Eh, agora a gente tem uma fonte da verdade revisável e etc para configuração pro set, porque cara,

**Willian Dos Reis:** graças a Deus tiver

**Rafael Leonardo:** você dormia, acordava, tinha um set novo lá no rolê, tava

**Aurelio Saraiva:** É, e por sinal, tá,

**Roberta Samistraro Tomigian:** M.

**Aurelio Saraiva:** eu testei isso agora a pouco, tá, Rafa? Eu eu fui fazer um teste lá com user automate lá,

**Rafael Leonardo:** filha da mãe.

**Aurelio Saraiva:** que eu falei pro Z na Cred lá,

**Rafael Leonardo:** M.

**Aurelio Saraiva:** né, que eu ia desligar, né, para fazer um teste. E aí eu desliguei isso aí, salvei a rolet, fui abrir o PR lá para tentar dar um bypass ali assim junto com o robô Banco Fácil,

**Renato Zannon:** Yeah.

**Aurelio Saraiva:** né, cara? Eh, o ele desfez a configuração em menos de 2 minutos.

**Willian Dos Reis:** M.

**Aurelio Saraiva:** Foi muito rápido.

**Rafael Leonardo:** Que bom.

**Aurelio Saraiva:** Assim,

  
  

### **00:12:59**

  

**Rafael Leonardo:** Yeah.

**Aurelio Saraiva:** não deu, não deu assim, eu não consegui testar para você ter uma ideia. Não deu tempo.

**Renato Zannon:** Coisa boa, coisa boa.

**Aurelio Saraiva:** Então, é, funcionou

**Renato Zannon:** Só faltou o tapa na mão, mas o desfazer a cagada já faz.

**Aurelio Saraiva:** bem.

**Renato Zannon:** Eh, mas então, cara, eu tô cético de que isso estava funcionando antes, para ser honesto. Eu eu estou suspeitando. Eh, e aí me corrija se eu tô tô interpretando a ordem dos fatos errados aqui, mas eu tô suspeitando que a gente só descobriu isso porque a gente levantou os números lá para para fazer o bloqueio do high. A gente viu que teve um bypass de critical, a gente foi ver que não foi bloqueado, a gente correlacionou com o safe settings e assumiu que foi o safe settings que sobrescreveu. Tô, tô lendo certo? Ou a gente teve alguma ligação direta entre e o safe

**Reison do Vale:** Sim.

**Renato Zannon:** settings.

**Willian Dos Reis:** que você produto

**Reison do Vale:** Não, foi exatamente isso que você falou.

**Roberta Samistraro Tomigian:** É,

**Renato Zannon:** Então é isso, cara. Eu acho que não tava funcionando antes e na real a gente tá resolvendo um bug aqui.

  
  

### **00:13:56**

  

**Willian Dos Reis:** não

**Aurelio Saraiva:** É, eu posso afirmar que não estava funcionando, tá?

**Willian Dos Reis:** se apresentou vem e recebe Aí aí

**Roberta Samistraro Tomigian:** Так.

**Aurelio Saraiva:** Posso afirmar isso que não tá funcionando, tá? Porque assim, eu tenho, cara, tô há três semanas fazendo zilhões de scripts aí, fazendo atualizações e repositórios, né? Eh, o catálogo overview também tá fazendo escrita assim, alguma coisa teria quebrado já nesse nesse tempo aí. Eu teria visto já ou fora fora que alguém do time de engenharia já teria reclamado que não tava conseguindo fazer alguma coisa, né? por assim, a galera sempre reclama de alguma coisa, então, eh, já teria aberto alguma alguma trad,

**Renato Zannon:** Bom, é aqui acho que vale comentar um quirk do Git Hubs,

**Aurelio Saraiva:** né?

**Renato Zannon:** eh, que esse ponto do require check, né? Não é que o Aurélio tá subindo modo de vulnerabilidade crítica de forma automática automatizada. Eh, pelo menos espero que não. Eh, eh, o ponto é que assim, quando você liga um required no lá no r set, ele bloqueia pses que não tenham passado por aquele require check, mesmo que, cara, aquilo tenha vindo fora de uma request.

  
  

### **00:15:10**

  

**Renato Zannon:** Então,

**Willian Dos Reis:** Meu trabalho vai bom.

**Renato Zannon:** por exemplo, eu tô ou eu tá com tá com vazando o mic aí um pouquinho, se puder só eu vou Não, tranquilo. É só porque eu não consigo. Eh, mas vamos lá. Então, se eu vou lá e, por exemplo, vou pegar o exemplo do backstage, eu crio um repositório vazio, né? eh, sem nada, não tem vulabilidade nenhuma. Só que eu tenho uma r set lá a nível de organização, por exemplo, eh checando isso com o require check, não é que é, não é que o check falhou, é que o check nunca rodou, só que o github ele não separa essas duas coisas do check ter falhado, do check não ter executado. Se é um require, ele vai bloquear. Então, se você não começa a criar exceções, você não consegue nem criar um repositório, porque o GitHub é é zoado desse jeito. Então, por conta disso, a gente tem que criar exceções para essas automações que fazem push, tá? Eh, então não é que eles, a gente quer que essas automações possam subir vulnerabilidades, é que a gente quer que essas automações possam subir comit sem passar por requests.

  
  

### **00:16:25**

  

**Renato Zannon:** É isso.

**Aurelio Saraiva:** É, e até pegando esse gancho aí, tá? Eh, isso justifica assim do por que para todas as rolet que a gente for criando com cheques, tá? A gente precisa que a lista de bypass seja consistente em todas as rolets, porque assim, não adianta eh uma delas ter o bypass e as outras não terem o bypass do daquele mesmo usuário. Por quê? Porque a hora que ele vou verificar, ele verifica tudo, né? Eu não consigo dizer assim, olha, eh, para esse usuário aqui, né, ele pode dar bypass para esse, para esse conjunto de de checks. Poderia fazer isso aí, mas quando eu tô falando de escrita na master, né, por processos autônomos, né, eh isso não funciona, tem que ser consistente, né, de ponta a ponta em todos os J sets. até um ponto aí e talvez a gente tenha que com a com aquela organização de emos ali, se a gente for separar ali, né, a gente pode criar tipo alguma, alguma estrutura padronizada, né, de dos bpés, né, para que não tenha que repetir sempre, porque assim vai ocorrer erro de a gente inserir alguma coisa, eh, e esquecer de de alguma rolet em algum momento, né?

  
  

### **00:17:43**

  

**Reison do Vale:** Só para tirar uma dúvida,

**Rafael Leonardo:** Eh,

**Reison do Vale:** Zanão.

**Rafael Leonardo:** Yeah.

**Reison do Vale:** Quando tu fala que tava desconfiando que não tava funcionando, tu fala que não tava desconfiando que não tava funcionando. Us grep bloqueando a o M do PR quando ele acha um crítico ou é algo relacionado ao safe?

**Renato Zannon:** É, na verdade o o eh é bem sutil, tá? Eh, o Sengrap estava falhando, só que minha suspeita é que talvez essa falha do SRP não impedir o usuário de mergear a P request.

**Reison do Vale:** Ah, eh, então alguns meses, esses meses atrás, eu e a Roberta, a gente foi fazendo bastante teste com relação à vulnerabilidade crítica no SREP. E a gente teve muitos casos em que ele falhava e ele impedia o MH.

**Renato Zannon:** Ele impedia,

**Roberta Samistraro Tomigian:** Sim,

**Renato Zannon:** bloqueava o botão de merge.

**Reison do Vale:** Sim.

**Roberta Samistraro Tomigian:** loava. Aham. E até eu queria perguntar quando que começou a entrar em vigor esse safe settings.

**Rafael Leonardo:** Cara, não mais de duas

**Roberta Samistraro Tomigian:** Ah,

**Rafael Leonardo:** semanas.

**Roberta Samistraro Tomigian:** é. E o único caso que a gente teve foi tipo de semana passada, né, durante todo esse mês.

  
  

### **00:18:43**

  

**Reison do Vale:** É, eu peguei os dados da irmã

**Roberta Samistraro Tomigian:** A gente um do Aurélio que que o Will comentou e não teve mais nenhum outro caso de

**Reison do Vale:** Roberta.

**Roberta Samistraro Tomigian:** bypass ou de chamado

**Aurelio Saraiva:** Ah, não.

**Renato Zannon:** A gente em Infosc chegou a criar algum reset?

**Aurelio Saraiva:** Do meu do meu caso eu não bloqueio,

**Roberta Samistraro Tomigian:** do

**Aurelio Saraiva:** não, tá? Só só só assim, o meu caso não teve bloqueio, não, tá?

**Roberta Samistraro Tomigian:** Ah,

**Aurelio Saraiva:** E assim,

**Roberta Samistraro Tomigian:** tá. Yeah.

**Aurelio Saraiva:** eu acionei o o Will ali sobre aquele cara caso do Gitback com aquela secret,

**Renato Zannon:** Perdão.

**Aurelio Saraiva:** né? Foi porque a gente tava eh listando esses erros aí inúmeras vezes, né? em vários repositórios, né? E o próprio workflow compartilhado, ele ia replicar esse mesmo problema em todos os repositórios praticamente,

**Reison do Vale:** Eh,

**Aurelio Saraiva:** né?

**Reison do Vale:** É porque o o caso de secret era uma severidade de nível high e aí hoje em dia a gente tá bloqueando só crítico.

  
  

### **00:19:29**

  

**Reison do Vale:** Aí ele realmente ele não tava bloqueando a a piplex, só crítico de

**Renato Zannon:** É, eu confesso que agora eu buguei como esse bloqueio estava funcionando,

**Reison do Vale:** autoconfiança.

**Renato Zannon:** então porque a gente chegou a criar um r set no nível organização por causa dop. Então como que ele bloqueava o request?

**Rafael Leonardo:** Cara,

**Aurelio Saraiva:** Não tem como bloquear.

**Rafael Leonardo:** será que ele não Então,

**Reison do Vale:** Não.

**Rafael Leonardo:** mas o ponto é, será que o próprio Sengrap não adicionou um rul site usando as permissões de quem fez o deploy dessa integração na organization?

**Willian Dos Reis:** Então,

**Renato Zannon:** FC, pode ser. E aí o set removeu?

**Rafael Leonardo:** Exatamente, porque aí ele não foi declarado código. Eu tô ol,

**Renato Zannon:** Faz sentido.

**Willian Dos Reis:** quando fala

**Rafael Leonardo:** eu tô olhando os logs do do Audit tril para

**Aurelio Saraiva:** Gente, eu posso eh tá eu posso afirmar vocês.

**Rafael Leonardo:** confirmar.

**Aurelio Saraiva:** Isso não estava funcionando. Não tinha rolet, tá? ou se ela tinha rolet, ela tava no modo evaluation, alguma coisa assim, sabe?

**Rafael Leonardo:** É,

**Aurelio Saraiva:** Porque assim,

**Rafael Leonardo:** eu fiz um orte, cara.

  
  

### **00:20:30**

  

**Aurelio Saraiva:** tem tem n tem n processo de git aqui,

**Rafael Leonardo:** Tipo,

**Aurelio Saraiva:** cara. Git rect não, desculpa, de apps, tá, que faz a escrita e eh eu usei bastante esse tipo de estrutura nas próximas nas últimas semanas assim. E cara, em nenhum momento isso foi um problema.

**Renato Zannon:** Que coisa, cara. ou isso. Então, tipo,

**Aurelio Saraiva:** Oh.

**Renato Zannon:** tem algum outro mecanismo que não é ro set para fazer bloqueio de request quando um

**Aurelio Saraiva:** M.

**Renato Zannon:** checkf. Mas eu tô eu tô confesso que eu tô bugado aqui sobre como tava funcionando.

**Rafael Leonardo:** Eh,

**Willian Dos Reis:** No os parâmetros que a gente mexeu foi dentro do sem grap,

**Rafael Leonardo:** Am

**Willian Dos Reis:** no GitHub app do Grap tinha um action block de pipe.

**Aurelio Saraiva:** Угуm.

**Willian Dos Reis:** Agora se tipo lá no sei lá, de maneira oculta ele escrevi um rul set, a gente não sabe, mas que a gente viu que o parâmetro de bloque dentro do Sengrap bloqueava eh merge no GitHub. Agora eu não sei dizer se era n rule set ou era uma outro parâmetro. Eh, foi

**Aurelio Saraiva:** A gente tem a gente tem algum algum per dessa época que tava bloqueando aí pra gente dar uma

  
  

### **00:21:38**

  

**Willian Dos Reis:** assim,

**Aurelio Saraiva:** investigada, porque isso ajudaria a gente entender o que que tava acontecendo, sabe? Se às vezes era uma roll set defida no próprio repositório, sabe? Porque assim, a definir o próprio repositório pode incrementar as

**Willian Dos Reis:** e

**Aurelio Saraiva:** regras da organização. Eh, pode ser um request change, não sei, mas me parece que o SRP faz request change. É, e assim, ele pode até bloquear o check ele assim, né, andando com vermelho, né, mas normalmente isso não gera um bloqueio, né, para para fazer o mech, né? Talvez gera o alerta pro usuário, né, pro dev tá ali, olha, eh, existe um problema, né, ele ainda pode dar merge, só que talvez ele não não quis dar merge, quis resolver porque é o medo da mensagem vermelha que aparece vermelho.

**Renato Zannon:** Tem um bagulho de segurança com X vermelho, né? Eu vou lá corrigir.

**Aurelio Saraiva:** É.

**Renato Zannon:** É que coisa, cara.

**Roberta Samistraro Tomigian:** Mistério.

**Willian Dos Reis:** Oi, Reison. Vocês têm algum PR que a gente fez os testes lá?

**Renato Zannon:** É.

  
  

### **00:22:49**

  

**Willian Dos Reis:** Eu não tenho nenhum

**Roberta Samistraro Tomigian:** Eles são fechados,

**Reison do Vale:** Esses antigos eu fechei e deletei tudo porque,

**Roberta Samistraro Tomigian:** tipo,

**Reison do Vale:** enfim,

**Willian Dos Reis:** mão.

**Renato Zannon:** Ah,

**Reison do Vale:** fis testes

**Renato Zannon:** mas dá.

**Roberta Samistraro Tomigian:** é,

**Renato Zannon:** Mas tem o histórico. Mas não tem problema.

**Roberta Samistraro Tomigian:** mas aí ele não vai aparecer, eu acho, lá no o botãozinho, né, tipo de do mer,

**Renato Zannon:** Ah, a gente pode tentar um reopen.

**Willian Dos Reis:** Qual é a

**Roberta Samistraro Tomigian:** mas aí realmente ele vai pegar a regratu atual,

**Willian Dos Reis:** atividade?

**Roberta Samistraro Tomigian:** não.

**Renato Zannon:** Ah,

**Aurelio Saraiva:** A gente pode investigar no rap que se o rap tem alguma configuração adicional,

**Renato Zannon:** verdade.

**Aurelio Saraiva:** se o que que aconteceu em cheques, a gente pode dar uma olhada para ver o que aconteceu,

**Roberta Samistraro Tomigian:** Vamosar aqui.

**Aurelio Saraiva:** tá?

**Roberta Samistraro Tomigian:** Eh,

**Renato Zannon:** Uhum.

**Roberta Samistraro Tomigian:** antes eu posso fazer então o merge daquele PR que a gente tem aberto,

**Willian Dos Reis:** que Ele fica muito forte.

  
  

### **00:23:27**

  

**Roberta Samistraro Tomigian:** tudo OK? Tá. Vou fazer uma mer aqui para ele já ir rodando.

**Reison do Vale:** Acho que a gente pode questionar o sangre também de se se ele usava algum tipo de configuração relacionando ao git deles para poder fazer esse bloqueio.

**Aurelio Saraiva:** M.

**Reison do Vale:** Porque, por exemplo,

**Roberta Samistraro Tomigian:** Sim.

**Reison do Vale:** a gente teve um papo com o pessoal da SNIC com relação a ao vulnerabilidades e eles dizem que não fazem esse bloqueio, tipo, é uma configuração nossa e o Sengrep já confirma pra gente que eles fazem o bloqueio dependendo da nossa configuração lá na plataforma Go\!

**Aurelio Saraiva:** Ó, já replicou, tá? Que o CGP foi rápido,

**Reison do Vale:** Кре

**Aurelio Saraiva:** tá?

**Rafael Leonardo:** É,

**Willian Dos Reis:** Não,

**Rafael Leonardo:** aquela lá demorou 20 mim porque ele tava no meio,

**Willian Dos Reis:** sem ingresso é rápido.

**Roberta Samistraro Tomigian:** M.

**Rafael Leonardo:** ele tinha demorado 20 mim naquele outro lá, Aurélio, porque ele tava no meio de um full sync e aí ele termina o full sync para depois processar os eventos que foram entrando no período.

**Aurelio Saraiva:** Top.

**Rafael Leonardo:** Mas agora como ele só tá fazendo sycã e full sync na verdade entra na orb.

  
  

### **00:24:40**

  

**Rafael Leonardo:** É, inclusive se você quiser testar agora,

**Willian Dos Reis:** É. Yeah.

**Rafael Leonardo:** Will, a gente Reisson, a gente deveria ver o P request sendo bloqueado. E se você tentar dar um bypass, a gente deveria ver a violação lá no no audit do dois, que é essencialmente que vai dizer pra gente se a safe mudar ele pro modo enforce, tipo depois de algum tempo de amostró.

**Reison do Vale:** A gente algum PR com vulnerabilidade a ponto do SCB querer bloquear. Tu tem tu tem aquele aberto ainda,

**Rafael Leonardo:** Iso aí.

**Reison do Vale:** Roberto?

**Roberta Samistraro Tomigian:** Aham. Tá. Eu tava aqui até pegando, tava no no silêncio. Eu tenho o que a gente tava trabalhando. Aham. Que que foi onde a gente tava validando essa semana, né? tá aqui. E eu tava vendo aqui, tem um que daí é mais antigo que daí vocês tinham perguntado, que esse aqui é do dia 24 de junho, que já tá fechado lá no Cleditas, que a gente fez uma série de avaliações, né?

  
  

### **00:25:47**

  

**Roberta Samistraro Tomigian:** Mandamos um questionário para as pessoas darem uma olhada e darem feedback sobre o comentário do SRAP, né? Eu acho que foi só de Pondente que participou, né, na real. Eh, e daí aqui para vocês verem, né, um que já tinha passado naquela época. Ã, vamos ver aqui. Então, aí a ideia é ele ficar aqui como required. Tem que fazer um novo push.

**Reison do Vale:** um lá,

**Roberta Samistraro Tomigian:** Será?

**Reison do Vale:** eu acho. fizer

**Roberta Samistraro Tomigian:** Ou dar um Vamos ver.

**Aurelio Saraiva:** É, não precisaria dar o tá porque eh eh porque

**Reison do Vale:** um

**Aurelio Saraiva:** senão eu pegaria um estado anterior e permitiria dar um byp na rolet, tá?

**Roberta Samistraro Tomigian:** Ah, mas então ele não apare, ele deveria aparecer required aqui ou alguma outra coisa.

**Rafael Leonardo:** Então, ainda não vai aparecer como required porque ele tá no modo de

**Roberta Samistraro Tomigian:** Ah, de OK,

**Rafael Leonardo:** audit.

**Roberta Samistraro Tomigian:** beleza.

**Aurelio Saraiva:** M.

**Roberta Samistraro Tomigian:** E daí?

  
  

### **00:26:43**

  

**Roberta Samistraro Tomigian:** Tá, então deixa eu só ver aqui. Deixa eu ver. Classificante que que tá faltando. Meu Deus. aqui. Então ele deveria aparecer alguma mensagem agora no Evalue.

**Renato Zannon:** Yeah.

**Roberta Samistraro Tomigian:** Como que é o comportamento que a gente tá esperando?

**Renato Zannon:** Na real, acho que o evaluate não tem reflexõe,

**Roberta Samistraro Tomigian:** Ah,

**Rafael Leonardo:** Não.

**Roberta Samistraro Tomigian:** não aparece nada.

**Renato Zannon:** né?

**Roberta Samistraro Tomigian:** Tá.

**Aurelio Saraiva:** Não aparece. Eu jurava que aparecia alguma coisa aqui. Não sei.

**Renato Zannon:** Hã?

**Aurelio Saraiva:** Eu tenho a impressão.

**Willian Dos Reis:** Ah.

**Aurelio Saraiva:** É que para outras coisas que eu fiz e aí o Git Hub mostrou uma mensagem gigante

**Roberta Samistraro Tomigian:** Hum.

**Aurelio Saraiva:** amarela.

**Roberta Samistraro Tomigian:** Tá,

**Reison do Vale:** Ne.

**Roberta Samistraro Tomigian:** vamos esperar então ele terminar, tá? Tem que fazer o update da rent aqui rapidinho, só para ver se ele vai aparecer alguma coisa aqui no botãozinho.

  
  

### **00:27:41**

  

**Roberta Samistraro Tomigian:** M.

**Rafael Leonardo:** Bypass by Actor. Nos últimos, na última semana, o usuário que mais teve bypass foi o Aurélio Saraiva com 903 bypass de de rulet.

**Aurelio Saraiva:** Ah, rodou um script aí. Forou rodou script atualizando catálogo info. Inserindo, acabei de inserir uma falha de segurança lá no IMO.

**Rafael Leonardo:** Ah,

**Aurelio Saraiva:** Quando eu rodar,

**Rafael Leonardo:** foi hoje

**Aurelio Saraiva:** vou roubar a senha de todo mundo.

**Rafael Leonardo:** 834,

**Aurelio Saraiva:** Всё.

**Rafael Leonardo:** c\*\*\*\*\*\*, velho. Vai com calma aí, bicho.

**Roberta Samistraro Tomigian:** O

**Willian Dos Reis:** Enquanto roda aí,

**Roberta Samistraro Tomigian:** pódio.

**Willian Dos Reis:** eu tô achando que aquela integração nativa via Apple do Srap, ela quebrava a pipe, mas eu acho que ela deixava opção do Scash ou Merge disponível. Nem que fosse ao menos o admin projeto,

**Roberta Samistraro Tomigian:** M.

**Willian Dos Reis:** mas acho que ficava para qualquer um só. Era pipe só mesmo. Daí, será que não tinha alguma brand protection do, sei lá, do tipo, se não passou e algum metá

  
  

### **00:29:03**

  

**Renato Zannon:** É que é que branch protection, que é equivalente ao ao versão antiga do reset,

**Willian Dos Reis:** Ja.

**Renato Zannon:** normalmente ela fala de um check específico. Então, por exemplo, eu consigo falar, cara, e é obrigatório você passar os testes para você poder fazer merge na master, mas aí o Sengrep entra como um outro check. Então, a não ser que alguém tenha criado um branch protection apontando para o sem grap, não, não deveria normalmente pelo menos bloquear.

**Willian Dos Reis:** pessoas que eram Ah, fiquei enculcado com isso.

**Renato Zannon:** Pois é,

**Roberta Samistraro Tomigian:** Pois é,

**Renato Zannon:** cara. Tá muito louco isso.

**Roberta Samistraro Tomigian:** M.

**Renato Zannon:** Eh,

**Willian Dos Reis:** que a proposta da sem grap diferente da Sneak é o via app você habilitar o bloco da pipe ali sem runner, sem action, sem nada,

**Renato Zannon:** Ja.

**Willian Dos Reis:** direto na console do grap.

**Renato Zannon:** ver se acha alguma doc do SRP sobre como que ele faz isso.

**Rafael Leonardo:** Cara,

**Willian Dos Reis:** É, eu

**Rafael Leonardo:** isso é meio bizarro porque olha essa doc aqui,

**Willian Dos Reis:** tô

**Rafael Leonardo:** eles falam sobre cria um roll set aí, brother. É exatamente o que a gente tá fazendo

**Willian Dos Reis:** será que a gente deixou de fazer metade da etapa de bloqueio de

  
  

### **00:30:10**

  

**Rafael Leonardo:** aqui.

**Willian Dos Reis:** pipeline?

**Roberta Samistraro Tomigian:** Eh, você lembra, tipo, você tinha algum algum depara antes, tipo, de fazerem essa atualização, tipo, de como tava o estado dos rats

**Rafael Leonardo:** Pô, então eu ia comitar isso, só que aí eu olhei e falei:"Pô,

**Roberta Samistraro Tomigian:** antes?

**Rafael Leonardo:** isso daqui vai gerar maior sujeira, só faz sentido na na migração. E eu fiz um cara crachar. Então eu comentei num PR, mas eu não comentei. Deixa eu ver se tá aqui no PR do config pers

**Roberta Samistraro Tomigian:** Tá.

**Rafael Leonardo:** nojados.

**Aurelio Saraiva:** Então, eu tava lendo a doc aqui, né? Aí lá na parte limitações, né? E aí fiquei na dúvida. O o Srap ele também vai rodar em quais eventos do Kit Hub ele roda? Push por request, porque a gente tem repositórios com mergway que eu preciso que dispara que não necessaramente é o request,

**Reison do Vale:** M.

**Aurelio Saraiva:** só que ele precisa rodar.

**Renato Zannon:** que não é um workflow, né? Aí eu não sei se a gente tem o mesmo, deve ser na plataforma que a gente configura.

  
  

### **00:31:31**

  

**Aurelio Saraiva:** Tá, tem que porque ele tem que rodar também no mergue, né? Porque senão as merg ficam bloqueadas, né? Eles não conseguem avançar. Tanto que eu no por request analyzer, né? Eu tive que eu tive que toda vez que recebe um evento no Mickey,

**Rafael Leonardo:** Так.

**Aurelio Saraiva:** eu tive que passar automaticamente todos os cheques do request, porque já tinha passado pelo PR, né? Então eu tive que eu fiz um bypass ali no para Magic Will,

**Rafael Leonardo:** Não

**Aurelio Saraiva:** né? Mas no caso de sem grap, eu não sei o que que ele faz aqui nesse cenário, né? Se ele reaproveita o cheque da do comit anterior,

**Renato Zannon:** Mas,

**Aurelio Saraiva:** né? da não

**Renato Zannon:** mas,

**Aurelio Saraiva:** sei.

**Renato Zannon:** mas qual que é o o projeto que a gente tá usando?

**Aurelio Saraiva:** Ah, diversos,

**Renato Zannon:** Magic.

**Rafael Leonardo:** tem.

**Aurelio Saraiva:** a maioria tá a maioria não, diversos projetos estão usando, principalmente Eier 3, com que a gente tá experimentando agora e eh merge automático, eh, merge automático com review de bote,

**Rafael Leonardo:** Cara,

  
  

### **00:32:32**

  

**Aurelio Saraiva:** sem passar por revisão.

**Rafael Leonardo:** o Kong tá com margong tá com

**Aurelio Saraiva:** Oi.

**Rafael Leonardo:** margar.

**Aurelio Saraiva:** OG.

**Renato Zannon:** Con tá com Magic

**Aurelio Saraiva:** Kong não, não,

**Renato Zannon:** K.

**Rafael Leonardo:** Deixa eu ver.

**Aurelio Saraiva:** o K não tem não.

**Rafael Leonardo:** OK. Não jurava que tinha. Pô,

**Aurelio Saraiva:** O K tem eh Não,

**Rafael Leonardo:** a gente tava tomando na cabeça esses dias,

**Aurelio Saraiva:** o Kong tem auto merge. É diferente.

**Rafael Leonardo:** tá? Não, não. Beleza.

**Aurelio Saraiva:** Autom é diferente de merg K.

**Rafael Leonardo:** Manjo, manjo, manjo a diferença. Eu jurava que a gente tava com mergill por motivos de de tinha muito PR entrando de forma concorrente.

**Renato Zannon:** É, seria um bom caso, inclusive, porque tem que serializar o deploy, né, no Kong.

**Rafael Leonardo:** Exato.

**Renato Zannon:** Mas, mas justamente por isso minha dúvida do tipo,

**Rafael Leonardo:** Exato.

**Renato Zannon:** eu não conheço muitos outros casos em que a gente tem esse mesmo requisito do do Kong, sabe?

**Rafael Leonardo:** Experience,

**Renato Zannon:** E e tem pro É

**Rafael Leonardo:** tá?

**Aurelio Saraiva:** É porque assim, a vantagem,

  
  

### **00:33:17**

  

**Renato Zannon:** boa.

**Aurelio Saraiva:** a vantagem da gente ter o magic em vários projetos, não, é que elimina a necessidade de a gente ficar fazendo atualização de brand para fazer merge.

**Renato Zannon:** Sim, sim.

**Aurelio Saraiva:** Então,

**Renato Zannon:** Faz

**Aurelio Saraiva:** quando a gente tem merge automático ali assim, né,

**Renato Zannon:** sentido.

**Aurelio Saraiva:** ele dá um merge automático, né, ele cria uma branch temporária, atualiza com a master e ele mesmo faz o processo novamente, né?

**Renato Zannon:** Uhum.

**Aurelio Saraiva:** E em vários projetos isso tem agilizado bastante. Backoffice também tá usando, pur application, né? Os projetos aí estão usando mer, né?

**Renato Zannon:** É, eu tava com essa impressão que talvez seja onde você tá tocando, Will aí no chat, que é eu tô com a impressão que blocking finding é o conceito do singrap, eh, que não necessariamente implica num bloque da pipeline.

**Willian Dos Reis:** Pois é, cara. Mas tipo, como que a gente justificou os testes do bloqueio daí? E a proposta da SRAP diferente da Snick é de fato o block mode sem interação com o CCD.

**Renato Zannon:** Não. E tudo bem,

**Rafael Leonardo:** Cara,

**Renato Zannon:** você pode fazer isso sem depender de um workflow,

  
  

### **00:34:32**

  

**Rafael Leonardo:** mas isso exato,

**Renato Zannon:** né,

**Rafael Leonardo:** isso é atingível com com R,

**Renato Zannon:** que é é o ponto é que tem a dependência no

**Rafael Leonardo:** mano, né?

**Renato Zannon:** reset. A gente não tem um workflow do sem grab, a gente não precisa disso porque é tudo gerenciado. Só que esse workflow, né, ele, enfim, essa esse check ele roda de forma independente do nosso GitHub actions e por conta disso mesmo ele não bloqueia se a gente não configura ele para bloquear.

**Willian Dos Reis:** O parâmetro na console tem que tá como action block e tem que habilitar a capacidade do block no CCD dentro do GitHub. É isso que tá sendo

**Renato Zannon:** É do tipo o é é o que eu o que tá me parecendo.

**Willian Dos Reis:** dito.

**Renato Zannon:** É para mim, só que aí a gente teria que chegar à conclusão que a nossa que o nosso teste deixou algum gap.

**Willian Dos Reis:** Uhum. É, e isso que tá conflituoso, os testes que fizemos e vimos bloqueios do que aconteceu,

**Renato Zannon:** Eu

**Willian Dos Reis:** porque lembra que vários não foram merdeados e é muito difícil acreditar que as pessoas não mergearam porque viram só o red flag,

**Renato Zannon:** não acho difícil não.

**Willian Dos Reis:** elas droparam a atividade porque vira o red flag,

  
  

### **00:35:44**

  

**Renato Zannon:** Eu acho plausível, cara. Eu acho plausível.

**Willian Dos Reis:** tá?

**Aurelio Saraiva:** também acho

**Willian Dos Reis:** Então a gente tem que analisar mesmo se a interação do pull request daqueles que não foram mergeados foi tipo o drop da atividade. de fato a inaptidão de seguir em frente. Acho que isso responde. E daí a gente cai no ponto de como que era a interação do sem grep, se de fato a pessoa que tentava ativar não conseguia.

**Aurelio Saraiva:** Tá. Ô, ô, talvez uma sugestão aqui, né,

**Willian Dos Reis:** Так.

**Aurelio Saraiva:** antes da gente ativar para todo mundo, então, fazer um double check daí de todas essas regras aí, tá? O que a gente pode fazer é deixar rolet ali, tá? A gente pode criar uma custom property na organization e dizer que a Rolet ela vai ser aplicada somente nos repositórios que tem essa essa custom property aí, tá? Aí vocês conseguem validar no ambiente mais controlado e habilitado o bloqueio de fato, né? Para vocês realmente verem o processo em execução. Depois a gente vai ali, tira essa essa custom property e bloqueia todo mundo, tá?

  
  

### **00:36:47**

  

**Aurelio Saraiva:** Não sei, uma sugestão aqui, tá, pra gente eh entender o que que tá acontecendo aí e de fato nas

**Willian Dos Reis:** Tá?

**Aurelio Saraiva:** corporações.

**Willian Dos Reis:** E o que que a gente colocaria? Quais projetos a gente colocaria com essas custom propert?

**Aurelio Saraiva:** Hum. Não sei.

**Renato Zannon:** qualquer um de teste,

**Rafael Leonardo:** Ahora

**Renato Zannon:** cara. Eu eu é é que assim,

**Willian Dos Reis:** Ah, pegaremos só um de exemplo.

**Renato Zannon:** dado que a gente não,

**Willian Dos Reis:** Só, só um, sim, só para testar. Tá,

**Renato Zannon:** eu eu acho que é pô,

**Roberta Samistraro Tomigian:** A gente já tava testando a vulnerabilidade.

**Renato Zannon:** é,

**Willian Dos Reis:** entendi.

**Renato Zannon:** eu ia dizer um um repositório que vocês têm liberdade de fazer p sem problema assim, porque a gente tá falando de algo que é de baixo volume, né, tipo vulnerabilidade crítica o high e tal, tipo não dá para esperar o GA subir para testar se o negócio funcionar.

**Willian Dos Reis:** Tá, entendi. Vamos pegar um de amostra então,

**Renato Zannon:** Acho que é melhor.

**Willian Dos Reis:** né?

**Renato Zannon:** Ah, pega, faz, usa um repositório de, né, como staging mesmo para testar e destrenchar isso.

  
  

### **00:37:47**

  

**Renato Zannon:** Bom que até dá para testar corri set do próprio repositório, né? Se quiser, tipo, primeiro antes da gente graduar ele para um para um nível organização, aí dá para ir na estratégia do Aurelia que ele comentou, que a gente usa uma property, eh, a gente faz no nível organização, só que filtra para uma property. Aí a gente valida no nível organização, depois a gente tira a property e fala que vale para todo mundo.

**Willian Dos Reis:** Tá. É mais como uma condicional para onde a política aplicar. Entendi. É,

**Renato Zannon:** É,

**Willian Dos Reis:** a gente vai voltar para voltar pra planchetinha e entender melhor o que aconteceu,

**Renato Zannon:** exato.

**Willian Dos Reis:** cara.

**Renato Zannon:** É só porque realmente a gente teve uma ordem aqui de que talvez a gente não entendeu 100% do mecanismo.

**Willian Dos Reis:** Uhum.

**Renato Zannon:** Não vale

**Willian Dos Reis:** Sim, sim.

**Renato Zannon:** só.

**Willian Dos Reis:** Verdade. Verdade.

**Rafael Leonardo:** Deixa eu falar, meu braço tá caindo aqui.

**Renato Zannon:** Perdão, vai lá.

**Willian Dos Reis:** Ah,

**Renato Zannon:** Perdão,

**Willian Dos Reis:** foi mal.

**Rafael Leonardo:** Eh,

**Willian Dos Reis:** M.

**Rafael Leonardo:** pô, primeira coisa, olhei pros últimos 180 dias e eu não achei histórico do check do

  
  

### **00:38:35**

  

**Renato Zannon:** perdão.

**Rafael Leonardo:** grap, eh, sendo adicionado ou removido em rulet. Então acho que isso, tipo, se eu tivesse removido, eu entenda se o safe settings, isso estaria na janela dos últimos 14 dias. M. Eh, cara, como não apareceu, eu acho que simplesmente não tava. Eh, dito isso, putz, eu eu não sei se a gente precisa honestamente ir para essa abordagem de usar custom propert para

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** subscrever repositório. Não, cara. Eh, sua funcional deidade aqui de Evaluate do GitHubby funciona muito bem para isso. E tem eh, tipo, tem alguns PRs aqui do Aurélio que teriam sido reprovados no Secur Gate, eh, comites, na verdade, na full brand. Eh, ah, eh, vamos, vamos olhar esse, esse comit aqui. Ele não passou ou ele não?

**Renato Zannon:** Ele não teve rodado, né? O teve check rodado.

**Rafael Leonardo:** Exatamente. Ele Ah, porque direto na defult, não foi um TR, então tá valendo isso

**Renato Zannon:** É um foi um push.

**Rafael Leonardo:** aí.

**Aurelio Saraiva:** Aí tá que tem que pegar alguma que é de o request, não sei se tem como filtrar aí, né, que são Eh,

  
  

### **00:39:57**

  

**Rafael Leonardo:** Mas,

**Aurelio Saraiva:** vai sem porquest.

**Rafael Leonardo:** ó, essa daqui

**Roberta Samistraro Tomigian:** Isso.

**Rafael Leonardo:** rodou.

**Willian Dos Reis:** Esse current inside com dry run das sets.

**Rafael Leonardo:** Esse o quê,

**Willian Dos Reis:** Esse secret insides on você tá testando é tipo um dry one para ver se ia bloquear ou não antes de

**Rafael Leonardo:** cara? Não é o é o histórico,

**Willian Dos Reis:** jogar?

**Rafael Leonardo:** na verdade, tipo o outcome esperado da Ruly 7. E aí eu tô filtrando pelos que estão em status evaluate pelo ru set security gate. Mas a gente poderia estar olhando para um que tá ativo, por exemplo, para ver o cenários que ele falhou ou aprovou.

**Willian Dos Reis:** Eu

**Rafael Leonardo:** é que por aqui, com ele do jeito que tá roloutado por organization inteira, daqui a sei lá um par de horas vocês já conseguem ter insites sobre o que que falharia para poder avaliar se deveria falhar ou não.

**Willian Dos Reis:** Так.

**Rafael Leonardo:** Porque cenários onde ele vai falhar, onde o ruet não rodar, eh, ou onde o RL 7 de fato falhar, tipo, e aí o o desculpa cenários onde o R vai falhar, onde a app do o check do SREP não rodar, onde o cheque do SREP falhar. Daí, nesse caso vai falhar e a pessoa não vai poder seguir com P.

  
  

### **00:41:21**

  

**Willian Dos Reis:** Pensei nisso. Se o grap tiver fora, ele não vai executar o security gate e ele vai matar o o per da

**Rafael Leonardo:** Exatamente. É, ele não vai matar.

**Willian Dos Reis:** pessoa.

**Renato Zannon:** Sim.

**Rafael Leonardo:** A pessoa não vai conseguir emergear.

**Renato Zannon:** Uhum. É, vi de cenários recentes, por exemplo, que estão se tornando cada vez mais frequente do GitHub actions ficar offline,

**Rafael Leonardo:** По

**Renato Zannon:** a gente não consegue fazer merge.

**Willian Dos Reis:** É,

**Renato Zannon:** É a mesma coisa.

**Willian Dos Reis:** entendi. É, isso deu muito problema na empresa anterior, onde era o forte fire, o sonar cube caía e matava tudo. Daí a gente teve que colocar condicional. Será que security, o safe-settings podia ter uma condicional tipo de up time?

**Aurelio Saraiva:** Yeah.

**Renato Zannon:** Cara,

**Willian Dos Reis:** Não, né? É,

**Renato Zannon:** e aí começa a ficar eh é é porque assim,

**Willian Dos Reis:** isso é,

**Rafael Leonardo:** Ja.

**Renato Zannon:** ele não sabe isso que eu acho ruim,

**Willian Dos Reis:** então.

**Renato Zannon:** eu acho que tinha que ter essa diferença entre o check não rodou e o check bloqueou, tá?

  
  

### **00:42:13**

  

**Willian Dos Reis:** Uhum.

**Renato Zannon:** Ele não diferencia essas duas coisas no no rot.

**Rafael Leonardo:** Eu tive um problema esses dias com isso. Eu subi um check do request analyzer que rodava de forma condicional. Ele só rodava em algumas por request. Só que como eu meti ele como record de status, ninguém mais botava PR,

**Renato Zannon:** Uhum.

**Rafael Leonardo:** cara.

**Renato Zannon:** É, então aí não não dá. Ou ou em caso que eu já passei algumas vezes,

**Aurelio Saraiva:** Você

**Renato Zannon:** por exemplo, se você dá um push um sobre um commit que vem escrito no C, o GitHs não roda, né? Se aquele for o último commit da sua branch, ele não roda o C para a última branch, então ele não deixa você fazer o merg. Honestamente, isso é um problema de design do do reset assim,

**Aurelio Saraiva:** Tem tem rolado baixar esse

**Renato Zannon:** mas enfim.

**Aurelio Saraiva:** problema e algumas pessoas, tá? É até que eu tenho ali, ó, todos os meus comitos tem skips cai, né? para não rodar o deploy de todas as aplicações,

**Renato Zannon:** É exato.

**Aurelio Saraiva:** porque senão ele roda deploy e tudo.

**Renato Zannon:** Você tem esse skips é o que é boa essa feature, né?

  
  

### **00:43:10**

  

**Renato Zannon:** Por exemplo, você vai fazendo umação de metadado, você não quer trigar um deploy na aplicação. Eh, só que aí por conta disso, essa esse comit ele nunca vai passar no reset que tem o require check. Tá no mudo,

**Willian Dos Reis:** Mas também não vai mergear.

**Renato Zannon:** Rafa.

**Willian Dos Reis:** Mas também o merge tá bloqueado.

**Rafael Leonardo:** É,

**Renato Zannon:** É exato.

**Willian Dos Reis:** No.

**Rafael Leonardo:** nesse caso aqui o Merge teria seguido porque o Aurélio tá no grupo de organization do eh organization o enfim, aquele dos bypass by bypass actors. Então ele poderia ter passado, mas se tiver outros rostinhos aqui, daí a gente deveria, enfim, eh eh ficar preocupado, tipo, entraram duas pessoas aqui, os dois teriam passado, tipo, e é o esperado mesmo, porque o o rul set rodou e o resultado do sem grap foi sucesso, então vai filhão.

**Renato Zannon:** É, e aí esse que é o problema no caso do commit sem TR, porque o sem grap ele reage a por request. Se não tem por request, ele não roda. Se ele não roda, o check nunca passa, então vai ser bloqueado.

**Willian Dos Reis:** É, a gente teve um caso um tempo atrás, eh, onde projeto do zero, a pessoa subia coisa já com vulnerabilidade e o sem grap nem era ativado.

  
  

### **00:44:36**

  

**Willian Dos Reis:** É um exemplo, não teve por request,

**Aurelio Saraiva:** Eu

**Willian Dos Reis:** tipo, foi no GUI diretão e subiu como upload.

**Rafael Leonardo:** Eh,

**Willian Dos Reis:** Tá,

**Rafael Leonardo:** gente, eu vou precisar sair aqui, mas dando update para vocês,

**Willian Dos Reis:** tá. Não, mas ficou do nosso lado aqui,

**Aurelio Saraiva:** também.

**Willian Dos Reis:** né?

**Rafael Leonardo:** amanhã eu amanhã eu sigo no split do

**Willian Dos Reis:** testar isso.

**Rafael Leonardo:** arquivo pra gente pensar Valeu,

**Willian Dos Reis:** Tá, valeu,

**Aurelio Saraiva:** Valeu,

**Roberta Samistraro Tomigian:** Boa.

**Aurelio Saraiva:** gente.

**Roberta Samistraro Tomigian:** Obrigada,

**Willian Dos Reis:** Rafa.

**Roberta Samistraro Tomigian:** Rafa.

**Reison do Vale:** Да.

**Roberta Samistraro Tomigian:** Eh,

**Aurelio Saraiva:** Yeah.

**Roberta Samistraro Tomigian:** aí,

**Willian Dos Reis:** Tá,

**Roberta Samistraro Tomigian:** como é que a gente faz aquele teste?

**Willian Dos Reis:** qual teste do custom propert?

**Roberta Samistraro Tomigian:** é pro

**Willian Dos Reis:** Ah, eu acho que vai ter que colocar uma condicional no R set com uma com o valor de uma custom property.

**Roberta Samistraro Tomigian:** repositório,

**Reison do Vale:** Так.

  
  

### **00:45:19**

  

**Willian Dos Reis:** A gente tem que atribuir uma custom property no projeto. Então, vai ter que fazer um PR novo, eu acho, naquele safe settings para daí testar.

**Roberta Samistraro Tomigian:** mas dá para tá

**Willian Dos Reis:** A gente consegue, a gente só vai ter que pedir aprovação de novo ali. Eh,

**Roberta Samistraro Tomigian:** aqui.

**Willian Dos Reis:** é tipo uma tag lá,

**Roberta Samistraro Tomigian:** Sim,

**Renato Zannon:** É,

**Willian Dos Reis:** né?

**Roberta Samistraro Tomigian:** sim.

**Renato Zannon:** é uma tag no repositório. Mas, mas eu eu concordo com o Rafa também. Às vezes você, sei lá, sentireia que esse ru sets já dá insite o suficiente, eh, a gente já segue assim, não precisa,

**Roberta Samistraro Tomigian:** Sì.

**Renato Zannon:** a custom property é legal quando a gente quer ter regras diferentes para repositórios diferentes.

**Willian Dos Reis:** Tipo os projetos públicos lá que a gente tava comentando.

**Renato Zannon:** seria um excelente caso de de custom

**Roberta Samistraro Tomigian:** Uhum.

**Willian Dos Reis:** É,

**Roberta Samistraro Tomigian:** Tá.

**Renato Zannon:** property.

**Roberta Samistraro Tomigian:** Mas então a gente

**Willian Dos Reis:** não, vamos testar o dry run primeiro ali.

  
  

### **00:46:00**

  

**Roberta Samistraro Tomigian:** aguarda

**Willian Dos Reis:** Para mim aquilo parece um draw one, tipo você testa a política antes de implementar. Para mim aquilo lá é um draw on.

**Renato Zannon:** É, é que na verdade o dry é o que a gente já fez,

**Willian Dos Reis:** Até eu a hora que eu

**Renato Zannon:** que é o que é o mod evaluate,

**Roberta Samistraro Tomigian:** noite

**Renato Zannon:** então ele tá ele tá rodando,

**Willian Dos Reis:** Uhum.

**Renato Zannon:** certo? A única coisa, ele nunca vai bloquear a por request porque ele tá no evaluate.

**Willian Dos Reis:** Uhum.

**Renato Zannon:** Como que você sabe o resultado? Pelo log lá que é o Insight.

**Willian Dos Reis:** Ah, é que no Insculpa, é concepção, né? No insightes ali, ele já tá trazendo insites do momento, não é uma assimilação do que poderia vir acontecer, ele já é em sites.

**Renato Zannon:** Já é o que aconteceu.

**Willian Dos Reis:** É que na minha cabeça as ferramenta de segurante eh dry run,

**Renato Zannon:** É,

**Willian Dos Reis:** é tipo testar uma pollice antes de distribuir

**Renato Zannon:** exato. Aqui não.

**Willian Dos Reis:** massivamente.

**Renato Zannon:** Você você pode entender que você habilita num modo não bloqueante, no você habilita no modo só detect.

  
  

### **00:46:52**

  

**Roberta Samistraro Tomigian:** Sim.

**Willian Dos Reis:** Tá?

**Renato Zannon:** É

**Willian Dos Reis:** Então a gente pega algum projeto,

**Roberta Samistraro Tomigian:** Uhum.

**Willian Dos Reis:** sobe um monte de vulnerabilidade critica alta nas triagem que a gente definiu,

**Renato Zannon:** isso.

**Willian Dos Reis:** a gente vê se vai bloquear ou não.

**Roberta Samistraro Tomigian:** Tá. Mas eu acho que a gente não tem acesso para visualizar isso, né?

**Willian Dos Reis:** Sec,

**Roberta Samistraro Tomigian:** Aí a gente a nível de

**Willian Dos Reis:** eu acho que é a nível projeto, não,

**Roberta Samistraro Tomigian:** projeto

**Renato Zannon:** Esse é o nível,

**Willian Dos Reis:** acho que é nível projeto.

**Renato Zannon:** isso é nível ord. Vê se vocês têm acesso nesse link,

**Willian Dos Reis:** Ah, nível.

**Renato Zannon:** por favor.

**Willian Dos Reis:** Aí o Zan dá acesso,

**Roberta Samistraro Tomigian:** or eu não tenho nada para você. Ah,

**Willian Dos Reis:** não se preocupa.

**Roberta Samistraro Tomigian:** é 404

**Reison do Vale:** também não tenho não.

**Roberta Samistraro Tomigian:** aqui.

**Willian Dos Reis:** Então, mas eh beleza, a gente vai testar isso aqui.

**Reison do Vale:** M.

  
  

### **00:47:24**

  

**Willian Dos Reis:** Vio screen site. Se a gente ficar com isso ali, a gente tenta customer não.

**Roberta Samistraro Tomigian:** Você tem acesso?

**Willian Dos Reis:** 403. Não, pera aí, desculpa.

**Renato Zannon:** Deixa eu ver se eu desse

**Willian Dos Reis:** Eu fui num browser nota lower aqui.

**Renato Zannon:** link aí,

**Willian Dos Reis:** 404.

**Renato Zannon:** tá? Deixa eu ver se eu consigo desbloquear isso para vocês,

**Roberta Samistraro Tomigian:** OK.

**Renato Zannon:** que eu não vejo não vejo motivo para vocês não terem esse tipo de acesso,

**Willian Dos Reis:** A,

**Renato Zannon:** tá? Só não sei quão granular é isso aqui.

**Roberta Samistraro Tomigian:** Sim, sim.

**Willian Dos Reis:** eu tô muito inculucado como que a gente fez teste de bloquear Aí, Não tava

**Roberta Samistraro Tomigian:** Pois é, eu acho que dá para

**Reison do Vale:** Eu acho que é porque eu acho que a gente confiou muito na

**Willian Dos Reis:** bloqueando.

**Roberta Samistraro Tomigian:** perguntar,

**Reison do Vale:** configuração passada que a gente recebeu, talvez que tava bloqueando e a gente não tentou apertar o botão de emergiar.

**Roberta Samistraro Tomigian:** talvez

**Reison do Vale:** A gente só a gente só validou que o Sengreb tava falhando o cheque

  
  

### **00:48:24**

  

**Willian Dos Reis:** Pode ser. A gente não fez os testes, a bateria de teste efetiva,

**Reison do Vale:** dele.

**Willian Dos Reis:** né?

**Roberta Samistraro Tomigian:** Sim, mas de todo mundo eu vou perguntar pro Sapt,

**Willian Dos Reis:** Так.

**Roberta Samistraro Tomigian:** tipo se eh houve alguma mudança, né, com relação a ao modo como como eles bloqueiam, né?

**Reison do Vale:** Mas eu dei uma olhada aqui em algumas documentações e parece ser isso, tipo, eles fazem a parte dele, mas a gente tem que fazer a nossa.

**Roberta Samistraro Tomigian:** Entendi. Uhum. É,

**Reison do Vale:** E aí eu não tenho certeza se o pessoal que implementou o SREP aqui,

**Roberta Samistraro Tomigian:** então

**Reison do Vale:** né, tinha tinha feito alguma alguma coisa do lado deles.

**Roberta Samistraro Tomigian:** é tipo no passado,

**Willian Dos Reis:** Então,

**Roberta Samistraro Tomigian:** né? Tipo ano passado,

**Willian Dos Reis:** mas

**Roberta Samistraro Tomigian:** há dois anos atrás, não sei quando que veio sem grap.

**Willian Dos Reis:** não faz sentido com a proposta dos manager scans. A proposta do Segrep com scan é tipo não mexer em action, não mexer em não mexer em estrutura no CSD.

  
  

### **00:49:22**

  

**Willian Dos Reis:** Tipo, vou entrar no runner e vou mexer nas coisas. A proposta da SREP é na console da SREP ativar o bloqueio. Tanto que as permissionamentos, as permissões do SRAP no GitHub são altas.

**Roberta Samistraro Tomigian:** Sim,

**Willian Dos Reis:** Eu eu eu falaria com eles.

**Reison do Vale:** M.

**Willian Dos Reis:** Acho que a gente já abriu um chamado hoje lá.

**Roberta Samistraro Tomigian:** Uhum. É,

**Willian Dos Reis:** Eh,

**Roberta Samistraro Tomigian:** vamos abrir dois chamados daí.

**Willian Dos Reis:** abri assim, cara, tá sendo pago chamado, deixa o dinheiro deles trabalhar, tipo, e a gente já pergunta como que é a garantia de que não

**Roberta Samistraro Tomigian:** Uhum.

**Willian Dos Reis:** dá para fazer merge se a gente usar o men descans para bloquear algumas severidades.

**Renato Zannon:** Eu

**Willian Dos Reis:** Daí você pode até colocar uns print lá de como a gente fez as condições lá, né, dentro da console,

**Roberta Samistraro Tomigian:** Mhm.

**Willian Dos Reis:** tá?

**Renato Zannon:** tô olhando aqui, eu não sei que nível de acesso que tem que dar, porque não parece ter uma permissão específica para isso. Talvez seja, tenha que ser um role bem abrangente para dar acesso nesse roll de setting

  
  

### **00:50:24**

  

**Roberta Samistraro Tomigian:** Entendi.

**Willian Dos Reis:** É,

**Renato Zannon:** sites.

**Willian Dos Reis:** eu cheguei no settings da ORG,

**Reison do Vale:** Ja.

**Willian Dos Reis:** mas não lista nenhum nenhum submódulo.

**Renato Zannon:** É um negócio tão bobo,

**Willian Dos Reis:** Не.

**Renato Zannon:** cara. Enfim,

**Roberta Samistraro Tomigian:** Sim. É bom. Qualquer coisa a gente, se não, não é possível, daí a gente marca um papo talvez amanhã

**Renato Zannon:** pode ser assim.

**Roberta Samistraro Tomigian:** para

**Renato Zannon:** Eh, o mais simples possível. faz os testes, me avisa, a gente pula no bacal dess e a gente vê o resultado.

**Roberta Samistraro Tomigian:** É, a gente já tem o teste, para ser sincero, tipo, é na nesse repositório do Atlas. What? Aí que não uma nova,

**Renato Zannon:** Mas você subiu a PR nova agora?

**Roberta Samistraro Tomigian:** mas ele não pega da das antigas já. Ele não olha

**Renato Zannon:** Hum. É porque o o reset assim ele vai rodar conforme os eventos que vão

**Roberta Samistraro Tomigian:** ativo.

**Renato Zannon:** acontecendo. Então eu não sei se talvez a gente reabrir uma PR, alguma coisa assim, ele vai rodar.

  
  

### **00:51:21**

  

**Roberta Samistraro Tomigian:** Uhum. É, ele já tava aberto. Era uma PR que já tava aberta que a gente abriu, reabriu ontem para fazer esse agora.

**Renato Zannon:** Teria que ser agora, tipo, depois de aplicar o safe

**Roberta Samistraro Tomigian:** Aham.

**Renato Zannon:** settings.

**Roberta Samistraro Tomigian:** É, eu posso fechar e abrir de volta, por exemplo,

**Renato Zannon:** Pode ser.

**Roberta Samistraro Tomigian:** para se

**Renato Zannon:** Aí a gente já vê agora.

**Willian Dos Reis:** Será que é por isso que não veio nenhum chamado?

**Roberta Samistraro Tomigian:** funciona.

**Willian Dos Reis:** pra nossa fila

**Reison do Vale:** Não,

**Willian Dos Reis:** pedindo

**Reison do Vale:** mas não teve bypass. Eu verifiquei se teve bypass esses tempos, desde o desde quando a gente ativou o bloqueio e não teve não. Só teve aquele

**Willian Dos Reis:** a então as pessoas de fato não quiseram seguir porque viram

**Roberta Samistraro Tomigian:** Угу.

**Reison do Vale:** caso.

**Willian Dos Reis:** flag.

**Renato Zannon:** É, e teve relativamente poucos criticals, né? Teve um critical, só que teve o BPS.

**Willian Dos Reis:** É, acho que pelo que eu lembro que eu analisei, tinha tido uns 35 que entrava nessas condições nos últimos 60 dias.

  
  

### **00:52:02**

  

**Reison do Vale:** Só

**Willian Dos Reis:** Só um bypass críticos nas triages que a gente tinha ativado lá, né? mesmo que o bloqueio foi, sei lá, uns um mês atrás, eu acho.

**Roberta Samistraro Tomigian:** Sim. Bom, mas tá, é tudo serve de aprendizado, né? Temos que ser mais criteriosos, né? cuidados tem um maior controle

**Renato Zannon:** Não, eu eu acho assim,

**Willian Dos Reis:** que é em detos.

**Renato Zannon:** R eh esse é eu acho assim a questão de simular,

**Willian Dos Reis:** Diabo mora nos detalhes.

**Renato Zannon:** tentar simular e assim vocês fizeram 95% da simulação, tá? Não entendam isso como uma crítica de que vocês não testaram. Eh, mas é é essa última pontinha do garantir que de fato o botão não tá habilitado. Eh, mas acho que até mais do que isso é que vocês testaram bastante, tá? Não quero passar a impressão que vocês fizeram meu trabalho. Eh, eu acho que é entender essa dinâmica do do GitHub Actions, aliás, do GitHub, de modo geral, essa questão do sets, workflow do GitHub actions, isso aqui, como é a plataforma em que a gente roda, é importante saber essas nuanzezinhas, sabe?

  
  

### **00:53:28**

  

**Renato Zannon:** Porque isso aí vai ser útil, não só pro sem grap, para qualquer tipo de tooling que a gente quiser colocar na pipeline, a gente vai ter que, no limite, criar um reset, a gente vai ter que pensar quem pode fazer bypass e como. Isso tudo passa por esse mecanismo aí. E eu acho que o safe settings é uma boa, eh, é uma boa notícia nesse sentido, porque ele dá visibilidade do que tá configurado,

**Reison do Vale:** Sì.

**Renato Zannon:** permite vocês fazerem isso sem ter que ter a permissão lá de lá e editar direto.

**Roberta Samistraro Tomigian:** É.

**Renato Zannon:** Então acho que é mais é mais entender essa essa mecânica, porque é cartinha também, tá? Que o GitHub ele não facilita algumas

**Roberta Samistraro Tomigian:** Não, com certeza. É porque realmente,

**Renato Zannon:** coisas.

**Roberta Samistraro Tomigian:** né, pra gente ficava muito nebuloso porque a gente não tem acesso nenhum a essas configurações do GitHub, não sabe como funciona, né? Então, realmente, esse safe settings vai ser muito muito bom pra gente. E tava até pensando em criar umas automações para, tipo, ficar revisando e e notificar a gente caso tenha alguma alteração, né, nessas nesses arquivos de configuração para não voltar a acontecer coisa assim.

  
  

### **00:54:31**

  

**Roberta Samistraro Tomigian:** Aqui tá rodando, tá? Eu fiz o reopen.

**Renato Zannon:** Boa. Qual que é o repositório?

**Roberta Samistraro Tomigian:** É Atlas. O PR é exatamente esse daqui. 35.

**Renato Zannon:** Bom, eu vou abrir aqui, a gente já vê isso.

**Willian Dos Reis:** Eu acho que o cenário mais provável que eu

**Roberta Samistraro Tomigian:** Ele já falhou.

**Willian Dos Reis:** cheguei até agora, que é a maior pulga na minha orelha,

**Renato Zannon:** Isso.

**Willian Dos Reis:** é o manager scand sem grap só ativa como bloqueio da pipeline. Daí se não tem uma brand protection para impedir, se a pipeline quebrou, não dá merge, mas isso dentro do GitHub, o merge fica liberado.

**Roberta Samistraro Tomigian:** Sim, acho que sim.

**Reison do Vale:** Sim,

**Willian Dos Reis:** É o que é o que tá chegando,

**Roberta Samistraro Tomigian:** Uhum.

**Willian Dos Reis:** o que eu tô entendendo na documentação também.

**Reison do Vale:** foi o que eu entendi quando li aqui também.

**Roberta Samistraro Tomigian:** É de acordo aqui

**Willian Dos Reis:** Daí eu acho que não sei,

**Roberta Samistraro Tomigian:** também

  
  

### **00:55:27**

  

**Willian Dos Reis:** branch, branch protection, não é orgaser, né? É branch a branch, né? É projeto a projeto, né?

**Roberta Samistraro Tomigian:** não é

**Willian Dos Reis:** Daí os o safe settings daí eu acho que é org level,

**Renato Zannon:** É, é que é que branch brand protection e rule 7,

**Willian Dos Reis:** não?

**Renato Zannon:** na verdade ru 7 é a nova versão do branch protection. é que é um pouco mais general, né? E o e o safe settings é como a gente gerencia como código essas rulets que são a nível organização.

**Willian Dos Reis:** Hum.

**Renato Zannon:** Também é possível você criar r sets direto no nível do repositório, tá? Mas aí você criando no nível organização você aplica, enfim, você pode aplicar para todos os repositórios, um subset de repositórios, enfim.

**Roberta Samistraro Tomigian:** Ja.

**Willian Dos Reis:** A gente pode ter testado o bloqueio em brands,

**Renato Zannon:** Sim.

**Willian Dos Reis:** em projetos que tinham o brand protection quando o oi bloqueava, quando quebrava seu a pipeline. Daí o merge não aparecia.

**Roberta Samistraro Tomigian:** Sim.

**Renato Zannon:** é que eu, salvo engano, o branch protection, ele sempre referencia algum check específico,

  
  

### **00:56:26**

  

**Willian Dos Reis:** Угу.

**Renato Zannon:** tá? Então, por exemplo, se você cria um repositório, não colocou regra nenhuma, eh, e você tem teste rodando na pipeline, se você não fez nada, você vai conseguir vergear mesmo seu teste f, tá? Você tem que criar algum tipo de ret falando:

**Willian Dos Reis:** Угу.

**Renato Zannon:** "Olha, esse check aqui, ele é obrigatório para o merge". M. Então eu não conheço uma funcionalidade que fala qualquer check que tenha

**Roberta Samistraro Tomigian:** M.

**Renato Zannon:** falhado bloqueio merge. Então sempre tem que ter alguma coisa falando:

**Willian Dos Reis:** Entendi.

**Renato Zannon:** "Não, isso aqui é obrigatório e o default é não

**Willian Dos Reis:** Então,

**Renato Zannon:** ser.

**Willian Dos Reis:** não tem uma R set que fala n jobs, vou falar assim, n jobs da pipe qualquer um quebrar não demge. Tem que ser um a um.

**Reison do Vale:** M.

**Renato Zannon:** É,

**Willian Dos Reis:** É um a

**Renato Zannon:** é, desconheço isso.

**Willian Dos Reis:** um.

**Renato Zannon:** Conhece

**Roberta Samistraro Tomigian:** Entendi. Antigamente isso era configurado,

**Renato Zannon:** isso?

**Roberta Samistraro Tomigian:** eu lembro há muitos anos atrás, eh, a gente configurava a nível de repositório, né?

  
  

### **00:57:37**

  

**Roberta Samistraro Tomigian:** Porque eu lembro que eu conseguia controlar, tipo, ah, se os testes falharem, se a pipeline de teste falhar, ele vai bloquear. se, enfim, tipo, em alguns repositórios a gente até permitia passar mesmo com o teste falhando, tipo, a gente conseguia configurar via settings da do repositório. Aí hoje em dia,

**Renato Zannon:** Uhum.

**Roberta Samistraro Tomigian:** então é é diferente, é ru sets, então ele evoluiu.

**Renato Zannon:** Isso é isso que você tá lembrando, Ranch Protection.

**Roberta Samistraro Tomigian:** Ah, protection, isso, tá?

**Renato Zannon:** É, e aí o assim,

**Roberta Samistraro Tomigian:** Aham.

**Renato Zannon:** branch protection ainda existe, mas o rul set é a versão nova do branch protection,

**Roberta Samistraro Tomigian:** Entendi.

**Renato Zannon:** que é inclusive as regras são mais sofisticadas ali,

**Roberta Samistraro Tomigian:** Hum.

**Renato Zannon:** você consegue fazer mais coisas, você consegue, por exemplo, criar regras para múltiplas branches diferentes, quanto que o branch protection é para uma branch específica.

**Roberta Samistraro Tomigian:** Tá.

**Renato Zannon:** Pr gente não é tão não faz tanto sentido, mas assim que que faz git, por exemplo, quer ter a proteção da branch de release, esse tipo de coisa.

  
  

### **00:58:39**

  

**Roberta Samistraro Tomigian:** Tá. E quando que a gente começou a usar o Rom set, você sabe?

**Renato Zannon:** Ah, faz tempo.

**Roberta Samistraro Tomigian:** Faz

**Renato Zannon:** Faz tempo. É, e até não é um ou outro assim, eh,

**Roberta Samistraro Tomigian:** tempo

**Renato Zannon:** os dois continuam disponíveis, mas quando você vai na interface do GitHub e vai criar um branch protection, ele fala:"Ô, tem o set que não legal, não quer

**Roberta Samistraro Tomigian:** aí ele sobrescreve,

**Renato Zannon:** fazer."

**Roberta Samistraro Tomigian:** tipo, se eu colocar uma regra no brand protection, ele vai sobrescrever o que tem no R sets ou vale o que tem no R?

**Renato Zannon:** Ele vai vári os dois.

**Roberta Samistraro Tomigian:** Vale os dois. Mas tipo, por exemplo, se eu tiver uma regra, ah, eu no meu repositório vou configurar que o Srap pode dar bypass via eh o branch protection, o que que ele vai fazer? Porque daí no r sets ele tá que não pode.

**Renato Zannon:** Eh, aí você vai conseguir fazer bypass de um, mas o outro vai bloquear.

**Roberta Samistraro Tomigian:** Hum. Ah, entendi. Então ele vai bloquear, tá?

  
  

### **00:59:35**

  

**Roberta Samistraro Tomigian:** Beleza. Ah, ele vai. Nossa, que que loucura. Tá. Que bom.

**Renato Zannon:** É do tipo, você pode,

**Reison do Vale:** Um deixa passar e outro

**Renato Zannon:** você pode entender como vários checks,

**Roberta Samistraro Tomigian:** Eu

**Renato Zannon:** sabe? Em seguida, aí você pode até passar do primeiro,

**Reison do Vale:** sempre.

**Renato Zannon:** mas o próximo não vai deixar.

**Roberta Samistraro Tomigian:** sim,

**Renato Zannon:** Eh, eu tô olhando aqui,

**Roberta Samistraro Tomigian:** entendi.

**Renato Zannon:** eu não sei por, mas o set não rodou para esta PR.

**Roberta Samistraro Tomigian:** Uai. E agora?

**Reison do Vale:** Так.

**Roberta Samistraro Tomigian:** Yeah. Hum.

**Renato Zannon:** do tipo, quando eu olho o reset de modo geral, eu vejo ele rodando em outras, tá?

**Roberta Samistraro Tomigian:** Humum.

**Renato Zannon:** Mas não nessa, não repositório do

**Roberta Samistraro Tomigian:** Tá.

**Renato Zannon:** Atlas.

**Roberta Samistraro Tomigian:** Será que tem que fazer um novo comit? Talvez eu fechei aqui,

  
  

### **01:00:16**

  

**Renato Zannon:** Você abriu uma PR nova ou você reabriu uma existente?

**Roberta Samistraro Tomigian:** já tava aberta e abri novamente. Daí rodou todos os chats de novo.

**Renato Zannon:** Ele rodou sem GREF também.

**Roberta Samistraro Tomigian:** Rodou sem grap. Aham. Rodou tudo, roubou bem, tudo.

**Willian Dos Reis:** É o 35. R. Qual que

**Renato Zannon:** Que coisa desencargo,

**Roberta Samistraro Tomigian:** É 35.

**Willian Dos Reis:** é?

**Renato Zannon:** vou fazer o seguinte,

**Roberta Samistraro Tomigian:** Aham.

**Renato Zannon:** vou subir uma nova branch e a gente abre uma nova PR, só para ver se isso muda alguma coisa. Não sei se por ser uma PR

**Willian Dos Reis:** Что?

**Renato Zannon:** antiga.

**Roberta Samistraro Tomigian:** Pode ser. É, mas pelo que a Aurelio tinha dito, tipo, iria valer para o que tudo que já existe, né?

**Renato Zannon:** Sim. Eu não sei porê, mas é só para só para testar se pode ser alguma outra coisa, tá? Nunca nunca vi isso do set não aplicar.

**Roberta Samistraro Tomigian:** Hum. Porque ele deve aplicar mesmo quando é um repositório, por exemplo, privado,

  
  

### **01:01:15**

  

**Renato Zannon:** Sim.

**Roberta Samistraro Tomigian:** ele vai aplicar para tá.

**Renato Zannon:** Sim. É se fos é público não, né?

**Roberta Samistraro Tomigian:** Não, não, ele é privado. Então, justamente por isso, que ele é privado, ele não é, eu não sei se tipo, se eu não me engano, tipo, as pessoas, tipo, é por acesso que a gente controla, né? Então, a gente coloca pessoal de APSEC, enfim,

**Renato Zannon:** Uhum.

**Roberta Samistraro Tomigian:** leadership acesso o resto da Credit.

**Renato Zannon:** Não, ele tá, eu eu olhei o filtro aqui. Filtro dele é tanto private quanto interno.

**Roberta Samistraro Tomigian:** Ah, ele tá com interno também.

**Renato Zannon:** Sim, os dois os dois vão rodar reset. Então não é por

**Roberta Samistraro Tomigian:** Não é por isso. Tá.

**Renato Zannon:** isso.

**Roberta Samistraro Tomigian:** Hum. Estranho.

**Renato Zannon:** Todo jeito eu tô tô subindo

**Roberta Samistraro Tomigian:** Tão querendoar

**Renato Zannon:** aqui.

**Roberta Samistraro Tomigian:** tá com vulnerabilidade.

**Renato Zannon:** Eu tô literalmente subindo, só copiando a sua

**Roberta Samistraro Tomigian:** Tá.

  
  

### **01:02:15**

  

**Roberta Samistraro Tomigian:** OK.

**Renato Zannon:** bridge.

**Roberta Samistraro Tomigian:** Bom, então talvez a gente perceba que vai ter um pouquinho mais de chamado. Vamos ver.

**Willian Dos Reis:** É por isso que ninguém abriu chamado pra gente. Что?

**Roberta Samistraro Tomigian:** Ai gente, eu tô com essa cara aqui, ó, de palhaço, tá?

**Renato Zannon:** comemorando já que não teve aí, ó. Que beleza. Tô voltando aqui. Vamos ver. Ah, que esquisito. Ainda não vejo ele aqui no

**Roberta Samistraro Tomigian:** Грила.

**Renato Zannon:** evaluate.

**Roberta Samistraro Tomigian:** E me preocupa ele não pegar outros repositórios além dele, né?

**Reison do Vale:** Ja.

**Renato Zannon:** É pior é que eu vejo. É, sim, eu concordo. Se se tem algum problema de filtragem, pode ser que tenha outros que não estejam passando. Eh, depois eu vou revisar novamente aqui.

**Roberta Samistraro Tomigian:** Sim.

**Renato Zannon:** Eu só vou fazer um fazer uma paradinha eh,

**Roberta Samistraro Tomigian:** Uhum.

**Renato Zannon:** que é eu vou preencher certinho a PR como se eu estivesse querendo begear para o robô bem fácil passar.

  
  

### **01:04:00**

  

**Renato Zannon:** Quer dizer,

**Roberta Samistraro Tomigian:** Ah,

**Renato Zannon:** a gente Ah,

**Roberta Samistraro Tomigian:** dá para copiar exatamente a descrição que ele chatinho,

**Renato Zannon:** boa.

**Roberta Samistraro Tomigian:** né?

**Renato Zannon:** É exato. Tem que tem que fazer a B como que você já fez esse trabalho

**Roberta Samistraro Tomigian:** Pois é.

**Renato Zannon:** para mim, R?

**Roberta Samistraro Tomigian:** É isso.

**Renato Zannon:** Eu só roubo seu trabalho e fico

**Roberta Samistraro Tomigian:** Nada quia, tudo seia.

**Renato Zannon:** com crédito.

**Roberta Samistraro Tomigian:** É isso.

**Renato Zannon:** E fico com crédito porque vai ficar R no meu

**Roberta Samistraro Tomigian:** É isso.

**Renato Zannon:** nome.

**Roberta Samistraro Tomigian:** Ai, olha só que privilégio você fazendo merge de um PR com

**Renato Zannon:** Olha só que incrível.

**Roberta Samistraro Tomigian:** vulnerabilidade.

**Renato Zannon:** Vai ser ótimo para minha reputação.

**Willian Dos Reis:** First rapo da acreditas hoje, hein? First star. Será que não tem alguma coisa de scope no safe setting do sem grap?

**Roberta Samistraro Tomigian:** Ai,

**Willian Dos Reis:** Eu tô tentando dar uma olhada nele. Acho que não, né?

  
  

### **01:04:52**

  

**Willian Dos Reis:** Pegou tudo, né?

**Roberta Samistraro Tomigian:** talvez. Boa

**Willian Dos Reis:** O que eu tô olhando aqui, ó,

**Roberta Samistraro Tomigian:** pergunta.

**Willian Dos Reis:** de exclude include é só colchete, mano. Include defult branches. Mas

**Renato Zannon:** Sab sabe O que eu percebi agora,

**Roberta Samistraro Tomigian:** Uhum.

**Willian Dos Reis:** tipo

**Renato Zannon:** ele tá rodando eh no

**Roberta Samistraro Tomigian:** Não,

**Renato Zannon:** Merd, não na TR. Então é porque quer ver, eu vou até compartilhar com vocês aqui.

**Roberta Samistraro Tomigian:** merha.

**Renato Zannon:** Aqui o o

**Willian Dos Reis:** sem grap ou safe settings ou R set. Me

**Renato Zannon:** reset. O reset. Ó, eu filtrei aqui o o reset. Aí tô olhando,

**Willian Dos Reis:** perdi.

**Renato Zannon:** ele tá, eu vejo ele executando no momento que a PR foi bergeada.

**Roberta Samistraro Tomigian:** Hum.

**Renato Zannon:** Aí aqui sem querer.

**Roberta Samistraro Tomigian:** Será que eu fiz alguma configuração errada lá? Meu Deus.

**Renato Zannon:** Não,

**Roberta Samistraro Tomigian:** Deixa eu ver.

  
  

### **01:05:49**

  

**Renato Zannon:** às vezes foi só até uma falha de interpretação minha de achar que iria aparecer no Evaluate e aqui na lista. Eh, Só de abrir a PR. Às vezes a gente vai ter que mergear a PR ele aparecer aqui. É,

**Roberta Samistraro Tomigian:** Ué, mas tipo,

**Willian Dos Reis:** para aparecer, não, para executar.

**Roberta Samistraro Tomigian:** mas

**Willian Dos Reis:** A execução é no PR, né?

**Renato Zannon:** é isso que eu tô tentando. É isso que eu tô tentando entender. Deixa,

**Willian Dos Reis:** Agora eu

**Renato Zannon:** deixa eu pegar algum outro aqui, ó. Por exemplo, essa Pur request analyzer, tá?

**Willian Dos Reis:** fiquei

**Renato Zannon:** Essa aqui eu tenho certeza que roda, que é a do PR analyzer.

**Roberta Samistraro Tomigian:** Isso.

**Renato Zannon:** Vamos pegar atlas. Vamos ver tudo que executou aqui. Eu criei uma branch.

**Roberta Samistraro Tomigian:** Uhum.

**Renato Zannon:** Isso aqui passou pass branch naming. E não tem nada do PR analyzer aqui na lista.

**Roberta Samistraro Tomigian:** Que bizarro.

**Renato Zannon:** Era, apesar dele ter rodado o per analizer, tanto que ele quebrou. E, ele quebrou e, ó,

  
  

### **01:06:48**

  

**Reison do Vale:** S.

**Renato Zannon:** ele está como required aqui, não me deixando. Então, pode ser um qu aqui do do evaluate do do do ring do ruling sites ali. É,

**Roberta Samistraro Tomigian:** Ah.

**Reison do Vale:** Ele não tá permitindo merge.

**Renato Zannon:** isso que eu vou ver agora é que tava com erro no meu título

**Reison do Vale:** Ah, tá.

**Roberta Samistraro Tomigian:** Mas ele tá permitindo sim,

**Renato Zannon:** aqui.

**Roberta Samistraro Tomigian:** Merge, viu? Reon no outro.

**Reison do Vale:** É porque tinha quebrado o por request description

**Renato Zannon:** É,

**Roberta Samistraro Tomigian:** É,

**Renato Zannon:** aqui tava quebrando por causa do do perra na live.

**Reison do Vale:** do

**Roberta Samistraro Tomigian:** é, mas ó, você esblockem. Por que que tá blocking? É só pelo sem grab.

**Renato Zannon:** Às vezes é code, é code review.

**Roberta Samistraro Tomigian:** Ah, ok. Que daí você consegue dar ali,

**Renato Zannon:** É,

**Roberta Samistraro Tomigian:** né?

**Renato Zannon:** é,

**Reison do Vale:** Eu vou dar um aqui.

**Renato Zannon:** eu posso dar boa.

  
  

### **01:07:40**

  

**Renato Zannon:** Aprova minhas vulnerabilidade. Reison,

**Roberta Samistraro Tomigian:** É,

**Renato Zannon:** vai lá.

**Roberta Samistraro Tomigian:** vai tá a cair dos dois aí do plan.

**Renato Zannon:** Ah, a sua também.

**Roberta Samistraro Tomigian:** Explica aí,

**Renato Zannon:** Aqui,

**Reison do Vale:** Qualquer coisa a gente pode provar que de onde veio.

**Renato Zannon:** ó.

**Roberta Samistraro Tomigian:** Sérgio.

**Renato Zannon:** Aqui, ó. Quem que foi autor desse comit? Ó, aqui,

**Roberta Samistraro Tomigian:** Ih,

**Renato Zannon:** ó. Hum. Eita nós.

**Roberta Samistraro Tomigian:** droga.

**Renato Zannon:** Eita nós. Tem até um AI driven aqui, ó. Que beleza. Ó,

**Roberta Samistraro Tomigian:** Lá, ó.

**Renato Zannon:** ó. Agora eu consigo mergear.

**Roberta Samistraro Tomigian:** É.

**Renato Zannon:** De fato.

**Roberta Samistraro Tomigian:** Uhum. É.

**Renato Zannon:** Eu vou merergear, tá? Depois eu tiro.

**Roberta Samistraro Tomigian:** Tá.

**Renato Zannon:** A gente faz um push force depois remov histórico, não tem problema. Eh, é só para ver a execução W7, que senão a gente vai ficar

  
  

### **01:08:20**

  

**Roberta Samistraro Tomigian:** É,

**Renato Zannon:** cego.

**Roberta Samistraro Tomigian:** mas estranho porque deveria tá

**Renato Zannon:** É muito estranho,

**Roberta Samistraro Tomigian:** aparecendo.

**Renato Zannon:** eu concordo. Vê, ó, de novo aqui. Vamos dar um refresh aqui só para para ver nada.

**Roberta Samistraro Tomigian:** Uhum.

**Renato Zannon:** Só abre a minha, só tem a criação da minha branch. Então, acho que é um negócio aqui dessa telinha,

**Roberta Samistraro Tomigian:** É,

**Renato Zannon:** sabe? desse em sites mesmo e que é só no momento do merge que ele

**Roberta Samistraro Tomigian:** entendi.

**Renato Zannon:** mostra.

**Roberta Samistraro Tomigian:** Ah, tá.

**Renato Zannon:** Vamos,

**Roberta Samistraro Tomigian:** Não tem alguma não ia falar se não tem alguma configuração lá,

**Renato Zannon:** pode falar, desculpa.

**Roberta Samistraro Tomigian:** algum filtro que você possa fazer dentro da tela do Insites.

**Willian Dos Reis:** Eu acho que como ele tá Yeah.

**Renato Zannon:** Vamos ver. M.

**Willian Dos Reis:** Evaluate, ele rodou o job, mas ele vai evaluar só no

**Roberta Samistraro Tomigian:** Então, mas o estranho é que nem o currícalizer ele

**Willian Dos Reis:** merg.

  
  

### **01:09:09**

  

**Renato Zannon:** É, eu não tô nem filtrando aqui o Secret Gate,

**Roberta Samistraro Tomigian:** mostrou.

**Renato Zannon:** apesar que a gente tem certeza que ele rodou. Então, foi por isso que eu acho que é que é uma questão da tela mesmo.

**Roberta Samistraro Tomigian:** E esse switch context,

**Renato Zannon:** É, é.

**Roberta Samistraro Tomigian:** o que que ele faz?

**Renato Zannon:** Ah, não, esse aqui é para ir para outra organization.

**Roberta Samistraro Tomigian:** Ah, ok.

**Renato Zannon:** Eh,

**Roberta Samistraro Tomigian:** Tá.

**Renato Zannon:** mas assim, se você for ver o world set, você abrir ele aqui, você cria o lol set apontando para uma branch, certo? Então, a gente tá falando aqui que a set se aplica para branch default. Então, eh, acho que é um pouco confuso,

**Roberta Samistraro Tomigian:** อ

**Renato Zannon:** mas faz sentido, que é do tipo, essa regra ela se aplica para branch default, então ela vai rodar quando tiver algo entrando na branch default, apesar dela ser avaliada antes para impedir que algo entre na branch default e não passe pela regra.

**Willian Dos Reis:** Eu entendi.

**Renato Zannon:** É meio

**Willian Dos Reis:** Ele executa na esquerda,

**Renato Zannon:** confuso.

**Willian Dos Reis:** mas a o o valor de ação dele é na direita no momento da

  
  

### **01:10:16**

  

**Renato Zannon:** É, eu acho que é isso. Eu acho que é isso. Vamos fazer as testes.

**Willian Dos Reis:** mergas.

**Renato Zannon:** Vamos near aqui, botar uma SC injection aí em produção. Bem tranquilo.

**Roberta Samistraro Tomigian:** É tranquilo.

**Reison do Vale:** em produção. Essa essa

**Roberta Samistraro Tomigian:** Só is

**Willian Dos Reis:** É isso que ia falar.

**Renato Zannon:** Tudo bem.

**Willian Dos Reis:** Ah, então mas é para merg,

**Roberta Samistraro Tomigian:** easy.

**Willian Dos Reis:** tá d question. Mas se a gente fazer o merge para stagar?

**Renato Zannon:** Aí,

**Willian Dos Reis:** Não deveria ser na main ou master?

**Renato Zannon:** ó. Não, não é que a a branch é eh aqui,

**Willian Dos Reis:** Ah, PR.

**Roberta Samistraro Tomigian:** Amen.

**Renato Zannon:** ó. Sim, a gente sempre deploia da parte da branche. Eh, aqui, ó, agora falhou.

**Roberta Samistraro Tomigian:** Ah, tá. Boa. É, daí ele vai bloquear,

**Renato Zannon:** Então é isso, então require check sem grap falhou.

**Roberta Samistraro Tomigian:** tá?

**Renato Zannon:** Inclusive ele tá reclamando da minha do nome da minha branch inclusive.

  
  

### **01:11:12**

  

**Renato Zannon:** Enfim, eh eh então tá bom. Então a gente sabe que funciona. Eh a questão toda é eh fazer esses bpasses por conta dos bots, né? E aí eu tô pensando que pode valer a pena sim a gente ter uma ou uma custom property ou então ter uma site específica para um repositório nosso pra gente poder testar esse comportamento,

**Roberta Samistraro Tomigian:** Sim, sim.

**Renato Zannon:** poder até ficar mais confortável com as coisas

**Reison do Vale:** Er

**Renato Zannon:** funcionam.

**Roberta Samistraro Tomigian:** Com certeza. Tá, vamos fazer aqui então e mandar é uma tagzinha que coloca lá, né? Eu vejo assim.

**Renato Zannon:** É, a questão property você disse,

**Roberta Samistraro Tomigian:** Isso.

**Renato Zannon:** eu vou mostrar aqui como

**Roberta Samistraro Tomigian:** Co?

**Renato Zannon:** faz.

**Willian Dos Reis:** A, só uma pergunta, a gente deixar um pouco mais tarde que o cara não vai conseguir fazer o merge, não acaba sendo meio ruim e não no momento da PR mesmo?

**Renato Zannon:** Não entendi.

**Willian Dos Reis:** Tipo,

**Reison do Vale:** Mas eu acho que isso aí foi só nível de teste Acho eu.

**Willian Dos Reis:** não, mas eu acredito que esse comportamento vai ser o mesmo executado quando o não for evaluation, quando for block, né?

  
  

### **01:12:36**

  

**Willian Dos Reis:** Ele vai passar, ele vai dar a flagzinha vermelha, mas só vai bloquear a ação de bloqueio, só vai ser no merge, tipo,

**Renato Zannon:** É, ele bloqueia,

**Willian Dos Reis:** não seria bloqueia o botão de merge.

**Renato Zannon:** ele bloqueia o botão de merge. Você não consegue em merergear. Aqui é a mesma coisa do PR analyzer. O peranalyzer ele não estava aparecendo lá na telinha de insites. Apesar disso eu não conseguia merergear se ele passado. Então eu acho que é só uma esquisitice da forma que o que o que aquele rolling sites funciona.

**Willian Dos Reis:** Ah.

**Roberta Samistraro Tomigian:** Ah, é contra fluxo o que ele faz.

**Renato Zannon:** É exato. por desencarga,

**Roberta Samistraro Tomigian:** Analisa depois,

**Renato Zannon:** né?

**Willian Dos Reis:** É,

**Roberta Samistraro Tomigian:** coloca lá no site depois.

**Willian Dos Reis:** ó, você tá me devendo, mas eu vou cobrar depois.

**Renato Zannon:** Ó, ó, por desencargo eu cancelei o deploy, pá.

**Roberta Samistraro Tomigian:** Tá

**Renato Zannon:** Eh,

**Roberta Samistraro Tomigian:** vá.

**Renato Zannon:** deixa eu só achar aqui onde era os aqui custom properties. Eu ten até algumas aqui, ó.

  
  

### **01:13:40**

  

**Roberta Samistraro Tomigian:** Ah.

**Renato Zannon:** nem sabia que tinha essas já, mas a gente consegue criar uma uma custom property e definir ela aqui ou então criar uma nova eh é um novo r set que a gente aponta direto para esse repositório. Se for só ele que a gente falou em energ, acho que é mais mais

**Roberta Samistraro Tomigian:** Tá. Uhum.

**Renato Zannon:** prático.

**Roberta Samistraro Tomigian:** Beleza. Eu vou fazer aqui, daí eu mando para vocês aprovarem.

**Renato Zannon:** Eu tô pagando a minha cambiar.

**Roberta Samistraro Tomigian:** Não quer deixar rastro, hein?

**Renato Zannon:** Ô, pior que a PR tá lá, né? Não tem o que fazer.

**Roberta Samistraro Tomigian:** Ah, mas tudo bem. Tá interno, tem problema não. Ah, deve ser aqui no repository property, provavelmente, tá?

**Willian Dos Reis:** Legal ter uma rule set pros annotations, né? Tem um monte de projeto que não tem as annotations declarada lá. Daí elas não aparecem nos nos dashboards do sem grap no develop.

**Renato Zannon:** Anotation que você fala é anotation de tier do

**Willian Dos Reis:** Tem tier,

  
  

### **01:15:27**

  

**Renato Zannon:** do

**Willian Dos Reis:** tem tribe o tem squad, tem um monte de informação lá que é como a gente relacionou o projeto com a tribo, né?

**Renato Zannon:** Uhum.

**Willian Dos Reis:** Se seria legal

**Renato Zannon:** A gente pode pensar numa estrutura de custom property, sim. Eh,

**Willian Dos Reis:** também.

**Renato Zannon:** que que faça sentido para filtrar. Eh, assim, acho que o mais útil seria a aplicação produtiva e você tinha comentado também aplicação exposta publicamente. Eh, essas duas coisas seriam úteis pra gente poder teres

**Willian Dos Reis:** É,

**Renato Zannon:** diferentes.

**Willian Dos Reis:** até a proposta dos autos são nos públicos, né?

**Renato Zannon:** Exato.

**Willian Dos Reis:** Tá.

**Renato Zannon:** Essa essa filtragem a gente tá fazendo pelo sem,

**Reison do Vale:** Sim.

**Renato Zannon:** né, do É.

**Willian Dos Reis:** da publicidade. É, não, hoje ela tá Cong Cloud Flare e aparece no Develop

**Reison do Vale:** C.

**Renato Zannon:** Ah,

**Willian Dos Reis:** Hub.

**Renato Zannon:** quis dizer que passar a bloquear autos em repositórios

**Willian Dos Reis:** Ah, sim, sim, sim.

**Renato Zannon:** públicos,

**Willian Dos Reis:** Talvez a gente só vai ver como a gente vai carregar dinamicamente esses projetos dentro das condicionais do

**Renato Zannon:** tá?

  
  

### **01:16:35**

  

**Renato Zannon:** Eh,

**Willian Dos Reis:** singré.

**Renato Zannon:** aí a gente só a gente tem duas mecânicas que a gente pode fazer, tá? Eh, parando para pensar agora. a gente pode ir por esse caminho de fazer fazer o sem grap, só falhar em casos de repositórios e de aplicações públicas ou a gente pode falar, quer saber? O sem falha sempre, independente se a aplicação é pública ou não, mas a gente só marca o check como required na aplicação que é pública.

**Willian Dos Reis:** Daí se baseia no custom property.

**Renato Zannon:** Isso pró e contras,

**Willian Dos Reis:** Hum.

**Renato Zannon:** né? Aí a gente tem que tem que ver que a gente quer fazer. Ah, não. Essa estratégia que eu falei é ruim.

**Willian Dos Reis:** Ja.

**Renato Zannon:** Me liguei agora porque se a gente fizer isso, o sem grap vai deixar de ser obrigatório para aquele repositório erol. Então, por exemplo, a gente não vai conseguir bloquear crítica e não alta, por exemplo, com essa estratégia. Eh, ou o sem grep é obrigatório ou ele não é.

**Willian Dos Reis:** É melhor as condicionais do sim ou não no sem

**Renato Zannon:** Então é,

**Reison do Vale:** M.

**Renato Zannon:** é, é,

  
  

### **01:17:43**

  

**Willian Dos Reis:** grap.

**Renato Zannon:** então esquece que eu falei. Vamos, vamos ver a sem mesmo.

**Willian Dos Reis:** Tá bom. Legal. Que dia, hein, meus amigos?

**Renato Zannon:** É isso, né? Foi bom, foi bom. a aprendemos aí eh,

**Roberta Samistraro Tomigian:** Sì.

**Renato Zannon:** aprendendo sobre GitHub. que é um saquinho às vezes. Eh,

**Willian Dos Reis:** Saudade,

**Renato Zannon:** aprendemos sobre se settings.

**Willian Dos Reis:** saudade do bit.

**Renato Zannon:** Já já achei que ele ia falar saudade daí ia

**Willian Dos Reis:** Não, aer funcionava de boa,

**Renato Zannon:** rolar

**Willian Dos Reis:** mas nem mais nem menos, nem açúcar e nem sal.

**Renato Zannon:** por eh, mas aí acho que isso vai ser vai ser bacana, vai ser bom tanto safe settings como entender melhor do safe-settings vai ajudar a gente nas próximas entregas também.

**Roberta Samistraro Tomigian:** Com

**Reison do Vale:** Sic

**Willian Dos Reis:** Tá, o próximo passo então é nosso,

**Roberta Samistraro Tomigian:** certeza.

**Willian Dos Reis:** garantir que o que a gente propor vai ser efetivo para daí depois começar a pensar nos

**Reison do Vale:** Что?

**Willian Dos Reis:** outros.

**Renato Zannon:** É, agora vocês já sabem o que testar.

  
  

### **01:18:46**

  

**Willian Dos Reis:** Feito.

**Roberta Samistraro Tomigian:** Muito bom.

**Willian Dos Reis:** Beleza.

**Roberta Samistraro Tomigian:** Tô fazendo aqui as alterações, eu mando para vocês ali. É, provavelmente talvez só dê pra gente fazer merge amanhã,

**Willian Dos Reis:** Isso.

**Roberta Samistraro Tomigian:** né? Não sei quem que quem que

**Renato Zannon:** É, a gente vai precisar de é eu eu deixaria para amanhã de todo jeito.

**Roberta Samistraro Tomigian:** pode

**Renato Zannon:** Eu não vai testar mais hoje, né? De todo Então é bom se conseguir abrir a per rápido,

**Reison do Vale:** Sì.

**Roberta Samistraro Tomigian:** sim.

**Renato Zannon:** tudo bem. É, aí a gente me amanhã e faz os testes.

**Willian Dos Reis:** Eu vou chamar uma sessão de manhã só pra gente não perder, tá? A gente compartilha as notas, daí a gente já pega ali, tá?

**Reison do Vale:** Tá

**Roberta Samistraro Tomigian:** Certo.

**Willian Dos Reis:** Reison,

**Roberta Samistraro Tomigian:** Eu só vou conseguir depois das 10:30.

**Reison do Vale:** bom.

**Roberta Samistraro Tomigian:** Tem negócio da WS.

**Willian Dos Reis:** tá? Builders League. Builders League.

**Roberta Samistraro Tomigian:** Ai o Builders não vai ser daí agora o último

**Willian Dos Reis:** Achei que tinha acabado esse negócio já, meu.

**Roberta Samistraro Tomigian:** encontro, o encerramento.

**Willian Dos Reis:** Hum. Tá,

**Roberta Samistraro Tomigian:** Falar quem ganhou,

**Willian Dos Reis:** tá.

**Roberta Samistraro Tomigian:** etc.

**Willian Dos Reis:** Nossa, eu mandei um vídeo bem porco, mas enfim.

**Roberta Samistraro Tomigian:** Ai, ai.

**Renato Zannon:** Valeu, gente.

**Willian Dos Reis:** Beleza, valeu.

**Renato Zannon:** Bom descanso.

**Willian Dos Reis:** Bom descanso. Tchau. Tchau.

**Renato Zannon:** Estamos junto. อดี

**Roberta Samistraro Tomigian:** Até. Ciao. Ciao.

  
  

### **A transcrição foi encerrada após 01:20:08**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr