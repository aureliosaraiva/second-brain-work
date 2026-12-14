# **ð Observações**  

 jul. 2, 2026

## **\[Contracts\] - Refinamento (Discovery, Pre-refin, PRD, refin)** 

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] - Refinamento (Discovery, Pre-refin, PRD, refin) ](https://calendar.google.com/calendar/event?eid=NjZnMzAwZ2M0cmFvYzg4MTd1b2VwYmxnYmRfMjAyNjA3MDJUMTcwMDAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?usp=drive_web&tab=t.nlk5dln39e4v) 

  
  

### **Resumo**

Revisão da integração ClickSign e resolução de falhas na documentação CCB Mãe via ajustes técnicos estratégicos.  
  
**Migração ClickSign V3**  
O grupo definiu a estratégia para migração da versão V3 do ClickSign utilizando feature flags e testes em ambiente de staging. A integração será validada entre as áreas de negócio para mitigar impactos operacionais.  
  
**Correção CCB Mãe**  
Identificou-se falha no envio de documentos acessórios, resultando em retrabalho. Decidiu-se desabilitar temporariamente o fluxo de CCB Mãe enquanto a equipe desenvolve a correção definitiva para envio de todos os documentos.  
  
**Integridade e Gravame**  
A equipe suspendeu novas liberações de CCB Mãe para evitar inconsistências no Gravame e problemas de visibilidade no sistema Service. Priorizou-se o alinhamento técnico para prevenir baixas automáticas indevidas em reestruturação de contratos.

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Validar migracao V3: Realizar testes e validacoes em staging para garantir a migracao da versao V3. Identificar possiveis impactos nos fluxos atuais antes da aplicacao em producao.
  - \[Renato Filippelli\] Solicitar acesso Sandbox: Requisitar acesso aos ambientes de sandbox da Click Sign utilizando o ticket anterior como base. Seguir os passos necessarios para replicar as permissoes de administrador.
  - \[Renata Dias Batista\] Unificar Webhooks: Desativar a versao V1 e ativar a versao V3 para unificar o recebimento de eventos. Garantir a consistencia dos dados durante a transicao entre as versoes.
  - \[Guilherme Malinski\] Alinhar migracao stakeholders: Reunir os principais stakeholders e criar um canal de comunicacao no Slack. Alinhar a mudanca de APIs com todas as unidades de negocio envolvidas.
  - \[Natan Rodrigues De Oliveira\] Validar notificacao webhooks: Verificar a existencia de um webhook na Click Sign para monitoramento de notificacao de assinantes. Analisar a viabilidade de implementar essa funcionalidade.
  - \[Guilherme Malinski\] Mapear times: Mapear times que utilizam contracts e definir pessoas responsáveis pelo canal de alinhamento.
  - \[Guilherme Malinski\] Validar lista: Enviar a lista de times mapeados para Renato validar se houve esquecimento de algum integrante.
  - \[Natan Rodrigues De Oliveira\] Desenvolver envio documentos: Desenvolver funcionalidade para envio de todos os documentos do envelope ao sistema do banquinho.
  - \[Natan Rodrigues De Oliveira\] Alinhar com banquinho: Conversar com o time de banking para definir o processo de identificação dos documentos recebidos.
  - \[Renato Filippelli\] Corrigir CCBs: Corrigir as CCBs retroativas no Detran utilizando a lista de contratos fornecida.
  - \[Guilherme Malinski\] Verificar gravame: Validar se ocorre a quitação indevida do gravame durante processos de top up ou reestruturação e realizar ajustes caso necessário.
  - \[Guilherme Malinski\] Atualizar regra gravame: Incluir a estrutura de linha de crédito na regra de manutenção de gravame.
  - \[Guilherme Malinski\] Alinhar service: Alinhar com o time de service a inserção de contratos para evitar divergências e a necessidade de chamados manuais.

  
  

### **Detalhes**

  - **Integração com SGM e ClickSign**: Renato Filippelli iniciou a discussão sobre a integração atual com o SGM (Sistema Gerenciador de Mensagens) e o uso do ClickSign, observando que o processo depende do BSP Contracts para o gerenciamento de versões e assinaturas, operando de forma agnóstica ao fornecedor de assinatura ([00:00:00](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.z5v8ai4gdn68)).
  - **Migração para a Versão 3 (V3) do ClickSign**: O grupo discutiu a necessidade de migrar para a versão V3 do ClickSign devido a casos de negócio pendentes. Natan Rodrigues De Oliveira esclareceu que o controle de versões (V1 ou V3) é gerenciado dentro do Contracts, que decide quais endpoints específicos acionar conforme a configuração ([00:01:41](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.7jr0gt86ng3s)).
  - **Diferenças Estruturais e Webhooks**: Sobre a estrutura das versões, Natan Rodrigues De Oliveira e Renato Filippelli discutiram que, embora os eventos de webhook (como "Document Status Updated") sejam consistentes e independentes da versão, é necessária a validação de cenários específicos para garantir que o fluxo funcione corretamente ([00:04:10](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.2b8wjnffy3h)).
  - **Evolução do Conceito de Envelope**: Renata Dias Batista e Natan Rodrigues De Oliveira explicaram que a V3 introduziu o conceito de "envelope" de forma mais explícita. O SGM gerencia o envio de eventos, e o Contracts atua como o orquestrador que processa os documentos após a finalização do envelope completo por todos os signatários ([00:08:51](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.ybaibwk1k1gn)).
  - **Lógica de Direcionamento de Versão**: A aplicação atual utiliza uma flag para determinar se a requisição de assinatura segue pela V1 ou V3, verificada no momento da criação da assinatura no Contracts ([00:14:24](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.m5zntufx3ha7)) ([00:17:14](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.xghyqe67x6t8)).
  - **Planejamento da Migração para V3**: Renato Filippelli propôs uma estratégia de migração que inclui a validação em ambiente de staging, ajuste das flags de funcionalidade (feature flags) e, posteriormente, a ativação em produção, desativando os webhooks da V1 em favor da V3 ([00:18:32](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.e3ke00os2epo)) ([00:23:55](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.jaa2n5h5om8i)).
  - **Notificações de Signatários**: Natan Rodrigues De Oliveira e Renata Dias Batista abordaram dificuldades históricas no monitoramento de notificações de signatários. Discutiram a necessidade de garantir que o sistema tenha dados coesos sobre quem de fato recebeu a notificação, algo que não é totalmente garantido pelos retornos atuais dos webhooks ([00:20:02](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.3n39ja486d0t)).
  - **Impacto em Processos de Empréstimo (Loan)**: Henrique Luiz Sousa e Renato Filippelli levantaram a questão de como a mudança pode afetar o processo de renegociações (Loan/LAN), que também utiliza o SGM. O grupo concordou que, embora o evento de webhook seja o mesmo, é necessário investigar se essas áreas precisam atualizar suas implementações para a V3 ([00:30:02](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.hfqp3vsiep6y)).
  - **Comunicação e Alinhamento de Stakeholders**: Guilherme Malinski e Renato Filippelli decidiram criar um canal de comunicação temporário para alinhar as diversas áreas de negócio (Business Units) que utilizam o SGM e o Contracts, visando garantir que não haja impactos negativos durante a migração ([00:38:30](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.lr11zql92ck0)) ([00:46:39](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.55tka6h6offn)).
  - **Acesso Técnico e Sandbox**: O grupo discutiu o processo de obtenção de acesso administrativo aos ambientes de staging e sandbox do ClickSign, necessário para realizar os testes da nova versão, baseando-se em permissões previamente obtidas com o auxílio de Henrique Luiz Sousa ([00:41:26](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.s0uod2a1oem0)).
  - **Problema da "CCB Mãe" e Documentação**: Guilherme Malinski e Natan Rodrigues De Oliveira relataram um problema crítico onde o sistema envia apenas o documento principal (CCB Mãe) para a instituição, deixando de enviar documentos acessórios necessários (como CCBs filhas e seguro prestamista), o que tem gerado retrabalho manual ([00:48:36](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.sfyqgjimbgym)) ([00:56:03](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.v6c3f0lz35v3)).
  - **Resolução Temporária da "CCB Mãe"**: Como solução imediata, o grupo decidiu desabilitar temporariamente o fluxo de "CCB Mãe" para evitar inconsistências no vínculo de Gravame, enquanto planejam o desenvolvimento necessário para enviar todos os documentos do envelope, o que é um entregável prioritário ([00:49:44](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.k9zx59ripboa)) ([00:54:03](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.aku4kzl27ra3)).
  - **Contexto Histórico do Problema de Documentação**: Natan Rodrigues De Oliveira esclareceu que a falha no envio de documentos múltiplos é uma limitação histórica do Contracts, que apenas recentemente se tornou um impedimento evidente devido aos requisitos de novos fluxos de negócio ([00:51:19](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.t5qc9pg2rutz)) ([00:53:08](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.z4nofs7n24vu)).
  - **Problemas na Integração da Cédula de Crédito Bancário (CCB) Mãe**: Guilherme Malinski relata que o sistema estava enviando a Cédula de Crédito Bancário (CCB) filhote em vez da Cédula de Crédito Bancário (CCB) mãe para o Departamento Estadual de Trânsito (Detran), o que impedia o vínculo correto do Gravame ([00:58:04](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.1c9o6dv5am21)). Essa inconsistência afeta todos os contratos que passaram pela estrutura de CCB mãe desde o lançamento do produto de cartão, gerando a necessidade de retrabalho para a equipe ([01:00:28](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.c2bdfbwckxb3)).
  - **Requisitos de Documentação e Volume de Casos**: Guilherme Malinski esclarece que o ajuste necessário envolve o envio de todos os documentos, incluindo a CCB mãe e a CCB filhote, para o banco, embora o escopo completo ainda precise ser mapeado para outros produtos. Como o volume de casos identificados é baixo, totalizando 17 registros, a equipe optou por manter a funcionalidade desligada temporariamente enquanto priorizam os ajustes no fluxo, o que inclui a validação com o time de banking sobre a aprovação de \*pull requests\* ([01:03:12](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.yrr8mm9g2xmb)).
  - **Riscos no Processo de Reestruturação e Top-up**: Durante a discussão, é levantada a preocupação sobre como o sistema deve reagir caso um cliente com CCB mãe solicite um \*top-up\* ou reestruturação. O consenso é desenhar o fluxo de forma a quitar o contrato filhote e gerar um novo sob a mesma estrutura de CCB mãe, evitando que o Gravame seja baixado automaticamente, garantindo assim a manutenção da garantia original ([01:04:19](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.c0jt5jbbfa40)).
  - **Monitoramento e Regras do Gravame**: A equipe discute a necessidade de estender as regras de segurança utilizadas para contratos por aditivo à estrutura de CCB mãe, garantindo que o sistema não permita a baixa incorreta do Gravame enquanto o contrato estiver ativo. Guilherme Malinski reforça o alinhamento com o time para garantir a monitoria eficaz desses casos e prevenir erros, de forma similar ao que já é realizado com outros tipos de contrato ([01:07:16](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.oqv6umi8nasp)).
  - **Pausa na Expansão e Ajustes de Acesso**: Devido aos riscos técnicos identificados e à necessidade de correções nos dados, a equipe decide manter a funcionalidade de CCB mãe desligada e pausar a liberação para novos perfis, evitando assim o aumento do volume de tickets e a persistência de inconsistências nos documentos ([01:09:39](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.4ylje173ab8w)).
  - **Problemas de Integração com o Service**: Anderson aponta uma falha adicional onde contratos que sobem o Gravame não são registrados corretamente na plataforma \*Service\*, exigindo intervenção manual e dificultando a visibilidade para a gestão de portfólio e acompanhamento de inadimplência. A equipe identifica que Samuel Chaves e Rafael Macedo estiveram envolvidos na resolução manual desses casos, destacando a importância de solucionar essa divergência para que as ações de acompanhamento possam ocorrer de forma automática e integrada ([01:09:39](https://docs.google.com/document/d/1kt3q3RTM6jiwLu0pTShPWW5LTdYpKWX2k6xfDgQzcVQ/edit?ouid=108913238464406425154#heading=h.4ylje173ab8w)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=a8jQAicmKEjaGBE4yTs7DxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 2, 2026

## **\[Contracts\] - Refinamento (Discovery, Pre-refin, PRD, refin)  - Transcrição**

### **00:00:00**

  

**Renato Filippelli:** Bom, pessoal, cli do três. Eu não peguei nenhum nenhum documento. Até pedi pro Claudinho gerar um diagrama de sequência, só que acho que acho que vale a gente trocar uma ideia sobre como que tá sendo hoje a integração com o SGM, que é uma ACL. E o que que a gente tem de dar click sign para ir começar descendo os níveis, tá? Eh, faz sentido para vocês?

**Maicon Barbosa Fiuza:** Faz.

**Renato Filippelli:** Boa eh hoje o SGM ele só é ele só utilizado por BSP contract, certo? E aqui a gente é agnóstico a fornecedora, ou seja, a gente fala de de contrats com assinatura de contrato, né? Não com click sign em específico. Vou me corrigindo se eu tiver falando, vou ver aqui,

**Maicon Barbosa Fiuza:** Boa.

**Renato Filippelli:** tá?

**Maicon Barbosa Fiuza:** Tem um detalhezinho ali que Lowan também utiliza ali o SGM na parte das renegs lá,

**Henrique Luiz Sousa:** Era

**Maicon Barbosa Fiuza:** os contratos eles usam também.

**Renato Filippelli:** Ah.

**Henrique Luiz Sousa:** uma dúvida que eu tinha. Outras aplicações poderiam utilizar o SGM e qual seria a complexidade para eles começarem a utilizar?

**Renato Filippelli:** Por que eles precisariam utilizar?

  
  

### **00:01:41**

  

**Henrique Luiz Sousa:** Ah, vai ter uma agenda hoje às 5:30 sobre isso.

**Natan Rodrigues De Oliveira:** Meu

**Henrique Luiz Sousa:** Vamos lá.

**Natan Rodrigues De Oliveira:** Deus.

**Henrique Luiz Sousa:** Eu vou dar um resumo para vocês. Eh, a gente tá analisando

**Renato Filippelli:** Mas perdão, Henrique.

**Henrique Luiz Sousa:** um

**Renato Filippelli:** Vamos, vamos lá. Acho que a intenção aqui, se todos tiverem de acordo, a gente falar do tema de migrar para V3 de Clickin.

**Henrique Luiz Sousa:** boa, boa. Depois eu puxo outro outro assim.

**Renato Filippelli:** Aí a gente vai usando esse mesmo desenho e pode evoluindo ele.

**Henrique Luiz Sousa:** Tranquilo.

**Renato Filippelli:** Acho que não tem problema não.

**Henrique Luiz Sousa:** Boa. Segue aí. Beleza.

**Renato Filippelli:** Aí, eh, bom, qual, por que que eu tô trazendo esse tema? Hoje a gente tem de fato du dois fluxos aqui rodando dentro da da SGM, né, V1 e V3. Eh, a gente precisa, tem os e cases de negócio que a gente precisa, que depende da V3. E o que não tá claro para mim é como que a gente vai ligar a V3.

  
  

### **00:02:36**

  

**Renato Filippelli:** Se a gente faz 100% agora, ou a gente precisa ter algum hollout específico, um rollout, na verdade na originação, por exemplo, BSP Contract vai ter que saber disso ou de fato a gente consegue fazer o gerenciamento desse chaveamento para pra versão da Click Sim diretamente no SGM. Vocês saberiam me responder?

**Maicon Barbosa Fiuza:** Sei se tô falando besteira, mas hoje em dia tá direto no SGM. Se o Natan pode complementar ali. Questão de direcionar para V1,

**Natan Rodrigues De Oliveira:** Gente, mi não,

**Maicon Barbosa Fiuza:** para V3 a

**Natan Rodrigues De Oliveira:** isso tá no eh isso tá no contracts,

**Maicon Barbosa Fiuza:** Hum.

**Natan Rodrigues De Oliveira:** o contracts que chama ali os end points específicos da V3 ou da V1. Yeah.

**Renato Filippelli:** Então a gente expôs aqui o entry point V3, entry point V1 no SGM, ele não ele não ele ele compartilhou essa necessidade de diversões, né? Em resumo, seria isso,

**Natan Rodrigues De Oliveira:** Isso a gente achou que ficaria mais fácil controlar pelo contract.

**Renato Filippelli:** tá? Beleza? Isso aqui é as perguntas que eu vou deixar aqui pra gente tentar responder.

  
  

### **00:04:10**

  

**Renato Filippelli:** Boa eh, então deixa eu voltar algumas casinhas aqui, né? Então aqui é a BU pelo lap. Boa. Hoje estruturalmente para BSP Contrax tem diferença V1 e V3? Estruturalmente foi muito forte, mas assim um fluxo que nasce nasce V1 em BSP contract, ele funciona na V3 também. Se ele receber um EB Hook via V3,

**Natan Rodrigues De Oliveira:** Eh, re, eu arrisco a dizer que funciona não por conta das informações, mas sim por conta que os eventos são trafegados independente do webhook. Então, se um documento V1 chega no web hook da V3, eu entendo que ele vai ter as informações necessárias pra gente achar ele aqui dentro de casa. Então, eu diria que sim. Ficou claro? Não sei se

**Renato Filippelli:** ficou. A gente só precisa validar, né?

**Natan Rodrigues De Oliveira:** não,

**Renato Filippelli:** Beleza,

**Natan Rodrigues De Oliveira:** eu sim, sim. Acho que não.

**Renato Filippelli:** pode falar.

**Natan Rodrigues De Oliveira:** Não, eu acho que precisa validar sim.

**Renato Filippelli:** É um um teste.

**Natan Rodrigues De Oliveira:** É bom fazer um teste específico.

  
  

### **00:05:48**

  

**Renato Filippelli:** É, na verdade é um teste, né?

**Natan Rodrigues De Oliveira:** Uhum.

**Renato Filippelli:** OK. Bom, como o BSP Contra tá com essa essa capacidade de versões também de da Click Sign, eh hoje uso Web Hooks aqui, na verdade, deixa eu deixa eu ver se eu tô com o entendimento certo. Para originar um contracto na click Sign,

**Natan Rodrigues De Oliveira:** Isso.

**Renato Filippelli:** mas aí ele a DSP contract que também faz o aversionamento da TI. Então tá tá amarrado, né, de ponta a ponta. Nasce V1 aqui, ele vai V1 para lá, certo?

**Natan Rodrigues De Oliveira:** Isso.

**Renato Filippelli:** OK. E como que os eventos de web hook chegam hoje em BSP Contracts? Ou na verdade essa camada tá de fato abstraída aqui e só alguns eventos de assinado ou cancelado ou é trafegado para BP Cont?

**Maicon Barbosa Fiuza:** Tem um evento chamado document status updated. Aí o a parte ali do da do SGM, né? Ele pega o web hook e ele manda nesse documento stado update ali para contrato. Então a gente tem ali quando o documento é é assinado, quando é cancelado também. E eu acho que é quando expira também.

  
  

### **00:07:22**

  

**Maicon Barbosa Fiuza:** Acho que são esses três casos que a gente tem.

**Renato Filippelli:** Boa. Aí você tá me dizendo que o SGM publica isso e cont consome e isso aqui é

**Maicon Barbosa Fiuza:** Isso.

**Renato Filippelli:** transparente

**Maicon Barbosa Fiuza:** Uhum. Isso.

**Renato Filippelli:** diversão,

**Maicon Barbosa Fiuza:** Uhum. É o mesmo evento dependente da versão. M.

**Renato Filippelli:** cara. Independente e depotente, o Henrique já me corrigiu em algum gira lá. independente de

**Henrique Luiz Sousa:** Pô, desculpa o,

**Renato Filippelli:** conversão.

**Henrique Luiz Sousa:** mas só ajustei lá. Mas para facilitar é que eu não trava a língua, né? Para facilitar, pensa idem e depois o potente.

**Renato Filippelli:** Beleza, cara. Se o evento de retorno do Web Hook é o mesmo, então eu eu ouso dizer que se tá validado na V3, qualquer qualquer evento de fato a gente consegue trafegar pelo web hook da V3. A não ser que a gente não testou todos os cenários, porque aqui não vai mudar a informação, né? Estou certo ou estou errado no meu?

  
  

### **00:08:51**

  

**Natan Rodrigues De Oliveira:** Tá, tá certo sim. Muda não. Independente se é V1 ou V3, a gente consegue manter essa interface via Cafica aí do evento que o Maron comentou.

**Renato Filippelli:** Boa. Tem alguma coisa eh em nível de não de experiência, mas de assinatura de documento ou de preparação de documento que mudou da V1 para V3? Sei lá, mudou algum relacionamento de de envelope. O envelope para mim é bem abstrato, tá? Mas eu tô trazendo palavras aqui.

**Maicon Barbosa Fiuza:** Acho que a R pode até me complementar aqui, mas a questão de envelope na V1 ali nem existia tanto, né? A gente mais que abrir estrei aqui do nosso lado, mas na V3 em si que tem a parte de envelope. Então a gente cria um envelope, aí depois cria o signers, aí coloca o signers naquele envelope e na V1 era meio vou assinar o documento, manda aí e vai.

**Renata Dias Batista:** Isso.

**Natan Rodrigues De Oliveira:** Não, assim só manda lá.

**Renata Dias Batista:** O pode falar na V1

**Natan Rodrigues De Oliveira:** Não pode ir, por

**Renata Dias Batista:** não existia o envelope.

**Natan Rodrigues De Oliveira:** favor.

**Renata Dias Batista:** Aí na V2 eles começaram a criar, então a gente fez uma adaptação eh pra gente eh criar ali esse envelope, fazer uma um certo relacionamento, mas na V3 eles eh melhoraram esse fluxo.

  
  

### **00:10:15**

  

**Renata Dias Batista:** Então na V3 ele realmente tem esse envelope e o envelope contém os documentos e contém os os assinantes. E aí antes não, antes era só documentação e e assinantes.

**Natan Rodrigues De Oliveira:** Bom, o só assim, gente, só para deixar claro, eh, de fato, a Clix não tinha essa abstração, mas aqui dentro de casa tinha. Tá, a gente sempre a gente sempre teve essa abstração de colocar todos os documentos dentro de um envelope, mas aí como a Click só entendia documento, né, a gente também ficava aqui falando de documento que era o domínio principal, tá? Mas agora mesmo a Clicks falando de envelope, ou seja, a gente tava um pouco à frente deles, né, vamos se dizer assim, ainda assim eles trafegam eventos de documentos, tá? Então eles não, aí a re pode me corrigir, mas pelo que eu lembro não tem um evento falando: "Ah, envelope foi fechado". Eh, pelo que eu entendo, são só documentos ainda, tá?

**Renata Dias Batista:** Isso.

**Natan Rodrigues De Oliveira:** E aí a boa,

**Renata Dias Batista:** principal.

**Natan Rodrigues De Oliveira:** boa. E aí a abstração que eu eu até propus ali num PR, eu ainda não mergei, foi no cont se a gente também olhar paraa envelope.

  
  

### **00:11:28**

  

**Natan Rodrigues De Oliveira:** Então apesar do evento Cafca trafegar documentos, que é o o retorno do web Hook, o web Hook sempre fala de documentos, a gente lá no contract esperar todos os documentos chegarem, quando o envelope tiver totalmente assinado, aí sim que a gente processa a assinatura, né? processo que tiver que processar, manda pra LAAP, manda o evento CAFCA, solicita pagamento, né? Não sei se pagamento ficaria aqui ou fora, mas processa, né? Tudo que vem depois ali do envelope realmente completo.

**Renato Filippelli:** Boa. Então o envelope tá na camada de BSP contract, não tá no SGM,

**Natan Rodrigues De Oliveira:** Não, ele também tá no SGM,

**Renato Filippelli:** né?

**Natan Rodrigues De Oliveira:** tá? Tanto para V1 quanto para V1 quanto V3. Ele tá nos dois.

**Renato Filippelli:** É ele que gerencia se todos os assinantes fizeram para emitir o evento. Eh, deixa eu complementar. Tem um documento, tem um contrato com três assinantes. Vai vir três web hooks aqui, né? de um de cada assinante para o mesmo documento. É, fica o SGM segura isso para mandar uma um evento final ou ele dispara três eventos e contras que gerencia se todos os assinantes foram assinaram o documento.

  
  

### **00:13:03**

  

**Maicon Barbosa Fiuza:** Vou dar uma olhadinha aqui, mas eu tava na cabeça que tinha um evento de quando fechava tudo que era o Auto Crowed,

**Natan Rodrigues De Oliveira:** Eu eu posso

**Maicon Barbosa Fiuza:** se eu não me engano, que vinha lá So

**Natan Rodrigues De Oliveira:** eu eu posso responder aqui. Eh, assim, a gente tem a Click manda dois eventos, tá? O Renato eh, manda o evento de uma pessoa assinou e manda o evento de documento assinado. Então, se, por exemplo, nós estamos dentro de um mesmo documento, você e eu precisamos assinar, eu assino, a ClickSign manda pra gente falando que o Nathan assinou, você assina, a Click manda falando que o Renato assinou e depois manda um outro evento falando que o documento finalizou, né? O documento foi fechado, o documento foi assinado por completo. Aí é só nesse documento assinado por completo que a gente manda pro contracts, mas a gente manda todos os documentos do envelope, tá? Um por vez, claro. Так.

**Renato Filippelli:** ficou mais claro. Show. Eh, beleza. Aqui em BSP Contracts hoje ele tá com com essa responsabilidade, né, de direcionar para V1, para V3.

  
  

### **00:14:24**

  

**Renato Filippelli:** Hoje tem alguma segregação, algum parâmetro, algo? O que que faz ir para um lugar e para outro? Ou ele vai tudo, ele não vai nada, ou é nível de transação, a nível de contrato mesmo?

**Renata Dias Batista:** tem a flag e aí ou vai tudo ou não vai tudo. Então a gente, se a flag tiver ligada, a gente passa pelo P3 ali. Se não tiver ligada, a gente passa, continua passando por V1. Ok.

**Renato Filippelli:** E é na originação do contrato que é na hora de dar um post, o primeiro post de criação do eh, qual que é a palavra?

**Maicon Barbosa Fiuza:** É no posto.

**Renato Filippelli:** Do CCN lá. CCN é muito genérico, né? Mas na hora de criar o contrato que ele que ele vê essa flag.

**Renata Dias Batista:** Ela tá dentro da chamada próxima. S.

**Renato Filippelli:** Então não é quando gera o contrato, é só quando o cliente pede para assinar mesmo. Trazendo o exemplo ali que a gente tem a experiência de autoecity de benefícios. Eh, eu tenho fluxo disso. Deixa eu ver se eu tenho fluxo disso. Ah, mas eu tenho mapeamento aqui também.

  
  

### **00:16:00**

  

**Renato Filippelli:** Não, pera aí que eu tenho outro mapeamento. Acho que aqui, ô, aqui. Eh, hoje, put, esses não fica legal, né? Vocês não estão vendo, né? Pera aí, perdão. Eu abri uma nova aba. Vocês estão enxergando a nova aba?

**Maicon Barbosa Fiuza:** Eh,

**Natan Rodrigues De Oliveira:** É um s\*\*\*.

**Maicon Barbosa Fiuza:** se for tendo.

**Renato Filippelli:** É.

**Natan Rodrigues De Oliveira:** É, tô vendo.

**Maicon Barbosa Fiuza:** Uhum. Ok.

**Renato Filippelli:** Ah, bom. Ah, que que acontece? o no novo fluxo e benefícios faz de uma forma parecida, só que sem utilizar o orquestrador. A gente aguarda todas as essas etapas que são coletas de formação, políticas serem concluídas pra gente fazer uma originação em BSP contracts. Então aqui eh a gente chama API de contracts, que eu não lembro o nome, mas é paraa geração do do número do contrato. Se alguém lembra o nome da da API, me ajuda,

**Maicon Barbosa Fiuza:** Acho que é o post contrats mesmo.

**Renato Filippelli:** tá?

  
  

### **00:17:14**

  

**Maicon Barbosa Fiuza:** Eu acredito que a parte da signatura isso é chamada quando é chamado o front lá que ele manda um post no barra signatures. Aí cria-se o na lap também ali o signature como pend e vai pro SGM, né? Todo

**Renato Filippelli:** Boa.

**Maicon Barbosa Fiuza:** processo

**Renato Filippelli:** Então, a criação de contrato em contracts ainda não fez integração com SGM de fatas, só quando solicita assinatura, né?

**Maicon Barbosa Fiuza:** isso.

**Renato Filippelli:** Boa. E hoje e a etapa de identificar se vai para V3 ou V1 ou V3 é aqui, como a Red

**Maicon Barbosa Fiuza:** Угуm. Yeah.

**Renato Filippelli:** disice. Tem alguma validação nessa com essa flag ainda nos no andamento do fluxo, por exemplo? Aqui a gente tá saindo de BSP contraindo para SGM. Aqui chamou V3, né, no caso. Beleza, futuro V3. Mas alguma volta é validada essa flag de novo para mudar o caminho do fluxo quando volta para BCP Contracts ou é só na criação do da assinatura? para

**Maicon Barbosa Fiuza:** Acredito que seja só na criação,

  
  

### **00:18:32**

  

**Renato Filippelli:** nós.

**Maicon Barbosa Fiuza:** porque o retorno vai ser o mesmo ali. Não tem.

**Renato Filippelli:** Beleza. Ã, vamos ligar V3 em Prod 100%. Eh, não, beleza, deu para

**Guilherme Malinski:** Vamos,

**Renato Filippelli:** entender,

**Guilherme Malinski:** vamos ligar.

**Renato Filippelli:** mas eu tô entendendo que eu acho que a gente pode fazer uma validação do nosso lado em stagem, eh, simulando os cenários ali que a gente tem hoje das BUUS, né? Eh, talvez a gente precise de ajuda da BU, talvez não. Mas qual que é a minha intenção aqui? De alguma forma a gente já direcionar para V3. Para fazer isso, a gente vai descobrir em stage o que precisa fazer, né? Cadastrar o web hook com da V3 e descadastrar da V1. tem algum alguns passos, mas eu tô entendendo que tá mais fácil do que eu achava assim em a questão do de ter essas duas versões ou tem mais alguma coisa que eu não comentei aqui técnica ou de negócio ou de contrato com a click que a gente precisa alinhar.

**Natan Rodrigues De Oliveira:** Eu tenho um ponto que é,

**Renato Filippelli:** Ah.

  
  

### **00:20:02**

  

**Natan Rodrigues De Oliveira:** eu queria ver ali com a Renata, a questão de mais de um signer, porque hoje em produção a gente tem o garantidor passando, né? Tem mais de um signer e eu tinha pegado um probleminha com isso usando a V3. Eh, vocês já conseguiram resolver isso aí?

**Renata Dias Batista:** Sim. Eh, a única coisa que eu queria olhar mesmo é a questão da notificação, porque hoje a gente marca todo mundo como já notificado. E aí, do jeito que o Michael fez ali, a gente vai eh notificar grupo A, grupo um, grupo dois, conforme eles forem assinando. E aí a gente não tem, claro, um histórico de quem já recebeu ou não por enquanto. Uhum. Ok. Então ficaria só essa essa parte pra gente melhorar, não é? dizer que tá tá errado, né? A gente teoricamente assim que todo mundo assim, Cxine vai enviar, mas e se não enviar e a gente tentar enviar de novo vai dar que já enviou. Então a gente fica com os dados ali eh independentes, independentes, sem essa essa, como é que fala? o dado coeso, conciso, enfim, essa questão assim de tá igual aqui e tá lá F.

  
  

### **00:21:21**

  

**Natan Rodrigues De Oliveira:** Boa. Aí uma pergunta sobre isso. Eh, quando eu tava testando com o Neri, eu acho que tanto na V1 quanto na V3 e tem uma coluna lá na tabela de signer que tem o notified. Eh, então a gente coloca, a gente anota, né, que o que o signer foi notificado e quando que ele foi notificado. Você sabe se isso vem de algum webhook específico pra gente anotar isso? Porque em teoria a gente já teria, então

**Renata Dias Batista:** Então, é aí mesmo que a gente anota.

**Natan Rodrigues De Oliveira:** Ja.

**Renata Dias Batista:** Então, a gente recebe eh faz a notificação, a primeira notificação. Então, a gente marca que todo mundo recebeu, certo? Fica fica subentendido que todo mundo recebeu, só que na verdade só o grupo um é que vai receber. Quando todo mundo do grupo um assinar, aí a própria Click Sign enviar pro grupo dois assinar, grupo três e se tiver mais até os 32 lá, que é o limite dela. Então a gente falou que notificou aí, por exemplo, né, sei lá, você vem aqui e fala: "Renato, não recebi, eu olho lá em notificate et tá notificado, só que não tá porque você tá no grupo dois.

  
  

### **00:22:29**

  

**Natan Rodrigues De Oliveira:** Ah, então a gente anota dentro de casa, a gente não anota por um retorno de web hook.

**Renata Dias Batista:** Isso. Isso.

**Natan Rodrigues De Oliveira:** Entendi. Aí você sabe, ô Renato, se a gente tem esse esse evento via web hook da Click Signs, qual signer de fato recebeu a notificação.

**Renata Dias Batista:** É aquele que você estava usando do Signer Signer signet, eu acho que ele tem, mas não não conferi certinho isso.

**Natan Rodrigues De Oliveira:** Legal, porque esse esse é um ponto que a gente poderia implementar rapidinho, talvez,

**Renata Dias Batista:** Uhum.

**Natan Rodrigues De Oliveira:** e ter uma garantia maior de dos a as pessoas de fato receberem a notificação. Inclusive, é um ponto aqui meio histórico, tá, de se a pessoa recebeu ou não, como é que a gente reenvia. Então, pode ser uma coisa interessante pra gente ter aqui do nosso lado.

**Renata Dias Batista:** É, eu não achei nada específico de enviar, sabe? Lá seria só assassinou. Vou conferir aqui.

**Natan Rodrigues De Oliveira:** Ah, tá. Vou conferir aqui também. Deixa eu ver.

**Renato Filippelli:** a gente não conseguiria quebrar por produto, já que BSP contra que gerencia isso.

  
  

### **00:23:55**

  

**Renato Filippelli:** Acho que daria para fazer uma fit plag que nem a gente fez da CCB mãe aqui, né?

**Natan Rodrigues De Oliveira:** de usar V3 que dá dá que dá dá

**Renato Filippelli:** É, mas faz sentido porque a assim a gente falou de garantidor, talvez esse ainda não esteja pronto pra gente ligar, mas no autoecut em teoria estaria pronto, certo?

**Natan Rodrigues De Oliveira:** Nova ester estaria pronto.

**Renato Filippelli:** Então, a gente já conseguiria ter algumas coisas na V3. Isso até meio que destrava, não é o único pendente, mas meio que destrava a utilização de assinatura em tela, né? ou isso é um outro assunto que não tem nada a ver do que a gente tá falando.

**Maicon Barbosa Fiuza:** Vamos que tem que assinatura em tela é só, né? Aí,

**Renato Filippelli:** Boa. Tá ã mudando um pouco, mas vindo aqui pros web hooks, o que que impede hoje de a gente só ouvir o webhook da V3? Tem alguma coisa que a gente já mapeou ou a gente precisa avaliar de fato? Podemos testar,

**Renata Dias Batista:** É do meu lado aqui eu diria, eu diria que é só o seguro que morreu de velho mesmo. Por isso que eu coloquei a flag,

  
  

### **00:25:29**

  

**Renato Filippelli:** hein?

**Renata Dias Batista:** a fit flag também que você comentou lá, é que seria mais rápido do que fazer o deploy, mas é só em casa, se explodiu, volta. Mas eh a chance de explodir realmente é pequena.

**Renato Filippelli:** Mas assim, os contratos dessas duas versões de API, eles são os mesmos. A gente chegou a avaliar

**Renata Dias Batista:** Sim. Eh,

**Renato Filippelli:** isso.

**Renata Dias Batista:** um tem mais dados que o outro, mas, eh, a gente tá recebendo que tem mais dados, então ele encaixa nos dois casos. Ã,

**Renato Filippelli:** A gente tá recebendo que tem mais dados.

**Renata Dias Batista:** asso,

**Renato Filippelli:** Não entendi.

**Renata Dias Batista:** por exemplo,

**Renato Filippelli:** Desculpa.

**Renata Dias Batista:** a assinatura ela é mais simples na na V1, a V2 a o evento de assinatura é mais complexo,

**Renato Filippelli:** Aham.

**Renata Dias Batista:** mas eles têm os mesmos campos ali e tudo mais.

**Maicon Barbosa Fiuza:** Eu acho que pro que a gente trafega pro contrats ali, independente da V1, da V2, a gente vai ter, né, os dados oriundos do Web Hook,

**Renata Dias Batista:** Isso.

**Maicon Barbosa Fiuza:** né? Yeah.

**Renato Filippelli:** em stage, a gente conseguiria eh assumindo um risco de talvez vocês quebrar algum teste de alguma área que tá fazendo agora em stage, mas a gente poderia deixar habilitado a V3 de web

  
  

### **00:26:57**

  

**Renata Dias Batista:** Uhum.

**Renato Filippelli:** hook.

**Renata Dias Batista:** Sim,

**Renato Filippelli:** Vocês acham teste válido?

**Renata Dias Batista:** que a gente tá com as duas,

**Renato Filippelli:** a gente

**Renata Dias Batista:** né?

**Renato Filippelli:** se

**Renata Dias Batista:** Seria só desligar a a V1 e inativar. M.

**Renato Filippelli:** isso porque aí a gente meio que bola um plano aqui. Tentamos fazer todos os cenários das BU em stage, entendemos que não tivemos problemas no fluxo das BUUS. Então a gente aplica isso em produção. Tá fazendo sentido, gente.

**Maicon Barbosa Fiuza:** Sim, sim.

**Renato Filippelli:** Então são três coisas que eu tô mapeando aqui. Eh, ajustar é uma feature flag mesmo de V1 para B3. Tá no aí, tô nome de plataforma. Não é mais split IO, é flag smip. Tá no flag smith. Aí a segunda seria desativar web web hook V1 e habilitar V3. liberar aos poucos por produto. N 3 3.1 auto já poderia nova esteira, né? Vale dar demais. Cara, eu ia para esse cenário de stage a gente desabilitar o V1, comunicar ali no canal para para as beus que a gente fez essa mudança não é para ter impacto, mas qualquer coisa se eles identificarem procurar a gente a gente puxar

  
  

### **00:30:02**

  

**Renato Filippelli:** essa feature flag para ser por produto, para nascer na V3. Eh, e a gente fazer um plano de validar os fluxos das BUUS na em homologação e garantir que não tem nenhum ajuste para ser feito.

**Henrique Luiz Sousa:** Eh, eu só fiquei na dúvida. Essa essa mudança a gente vai fazer só para BSP contracts, né? O que vem de LAN a gente vai manter como

**Renato Filippelli:** É que Lan,

**Henrique Luiz Sousa:** tá?

**Renato Filippelli:** pelo que entendi, ele faz de alguma forma que não é V1 nem V3, né? Ele não sabe disso aí.

**Henrique Luiz Sousa:** Tá, não é?

**Renato Filippelli:** Eu não sei como que tá a LAN. É um bom ponto que o talvez não ter não esteja chegando alguma coisa aqui, né? É

**Henrique Luiz Sousa:** É só só pra gente tentar mapear o impacto ali,

**Renato Filippelli:** isso.

**Henrique Luiz Sousa:** né, da mudança também para eles, né, se eles vão ser afetados, se eles se eles vão ter a mudança ou não e se pode ter algum problema.

**Renato Filippelli:** É um bom ponto. Quem que qual que é o processo que faz aqui em L?

**Maicon Barbosa Fiuza:** Eu sei que é quando tem renegociação, coisas mudam, mudar a data de vencimento, algo do tipo, aí tem que gerar um novo contrato, né?

  
  

### **00:31:35**

  

**Maicon Barbosa Fiuza:** Aí a assinatura rola lá no SGM.

**Renato Filippelli:** Sabe dizer qual o produto ou

**Maicon Barbosa Fiuza:** Eu acho que é

**Renato Filippelli:** independente?

**Maicon Barbosa Fiuza:** independente, Renato.

**Guilherme Malinski:** Eu acho que o produto que faz isso hoje é para top, eh, é depois que você contrata um first loan e você quer trocar lá alguma data,

**Maicon Barbosa Fiuza:** M.

**Guilherme Malinski:** alguma coisa, né? E aí pode ser um contrato que ele não necessariamente faz um desembolso, né? Você só assina ali para trocar as condições gerais do contrato e não precisa fazer desembolso. Eu não sei se consignado usa isso daí. Eu acho que não. Não sei se tem troca de de dados do contrato assinado,

**Renato Filippelli:** Você

**Guilherme Malinski:** né? Mas eu sei que para top eh topup assim, né? Depois que você contrata o first lan, a galera quer trocar lá a data de vencimento do para pagar a parcela, né? E aí entra nesse cenário aí, pelo que o M falou.

**Renato Filippelli:** sabe dizer se é a mesma, então são os mesmos entry points que BSP contract usa ou é um terceiro?

  
  

### **00:32:54**

  

**Guilherme Malinski:** Faça ideia, mano. M.

**Maicon Barbosa Fiuza:** Dar uma cureada aqui. Pera aí. Yeah.

**Renato Filippelli:** Mas o que o Henrique trouxe é um ponto importante. Na prática, como o evento é o mesmo e não mudou, não teria problema, mas o ideal seria eles utilizarem a versão nova também, né? que aí a gente não consegue matar a versão antiga aqui.

**Henrique Luiz Sousa:** É, é, é, é meio que o que você falou, né? Eh, por conta do evento e por tudo mais, eu acho que não vai ter problema também, né? Eu fiquei com essa sensação, mas é bom a gente garantir e faz todo sentido que eles virem também pra gente desligar essa essa V1, né?

**Renata Dias Batista:** Tem alguns campos novos que a gente preenche ali em BSP que não tinha antes, mas são poucos, mas tem que conferir sim.

**Henrique Luiz Sousa:** О.

**Renato Filippelli:** Qual o fluxo?

**Renata Dias Batista:** na hora de pedir assinatura, na hora da gente criar o contr a assinatura lá na trix

**Renato Filippelli:** Esses campos eles podem dar erro se chegar um evento inversão diferente? Não,

**Renata Dias Batista:** vai faltar mais informação. Eu vou conferir aqui, mas tá tá bem lento aqui para abrir,

  
  

### **00:34:31**

  

**Renato Filippelli:** não.

**Renata Dias Batista:** mas eu vou conferir aqui que eu não lembro de cabeça não.

**Renato Filippelli:** Boa. Liberar aos poucos por produto. Jçar flagbando. Tá aqui. Possível impacto em LAN. Quem que de lan? Quem que é o Luan? Pode ser várias áreas que estão utilizando, né? Mas vocês sabem dizer se a aplicação mesmo é a Loan que chama ou tem alguma outra?

**Maicon Barbosa Fiuza:** Se eu não me engano é a low restruct que eles fizeram uma aplicação separada para ser

**Renato Filippelli:** Eu

**Maicon Barbosa Fiuza:** essas renegs aí.

**Renato Filippelli:** dou umaade nesse

**Maicon Barbosa Fiuza:** E quando eu tô caçando aqui também que quando eu entrei aqui na Creditos,

**Renato Filippelli:** repositório.

**Maicon Barbosa Fiuza:** eu fiquei uns dois meses lá em Low. Aí depois que eu fui para SP.

**Renato Filippelli:** Fechou. Aí, se fizer sentido, eu posso puxar essa aqui, ó. já terá feiture flagger por produto. Aí a gente consegue ir habilitando os testes em stage. Aí essa da de desativar o web hook em stage também eu posso pegar.

  
  

### **00:36:35**

  

**Renato Filippelli:** Aí eu já mapei o PR Prod com as dependências ali. Preciso estudar um pouquinho como faz isso na ferramenta. Talvez na documentação tenha o passo a passo, né?

**Renata Dias Batista:** É, se eu consigo fazer, é só um cur, você pode fazer lá, você muda para ativo ou inativo. Na plataforma mesmo, eu não tenho acesso a esse board, então consigo fazer só pelo postm mesmo. Mas eu posso passar aqui as coisas certinho para você dar uma olhada.

**Renato Filippelli:** Ah, por favor,

**Natan Rodrigues De Oliveira:** Boa. Se se precisar,

**Renato Filippelli:** por favor.

**Natan Rodrigues De Oliveira:** a gente a gente desabilitou a V3 só colocando um evento que a gente não processa. A gente tirou todos os eventos que a gente processa, botou um que a gente não processa e deixou lá ativado, né? Porque a gente não conseguiu desativar.

**Renato Filippelli:** Isso em stage ou pr

**Natan Rodrigues De Oliveira:** Prod,

**Renato Filippelli:** desculpa.

**Natan Rodrigues De Oliveira:** pride.

**Maicon Barbosa Fiuza:** Acho que em PR agora que a gente é admin. Não sei se daria

**Natan Rodrigues De Oliveira:** É, foi por esse,

  
  

### **00:37:38**

  

**Maicon Barbosa Fiuza:** para

**Natan Rodrigues De Oliveira:** foi por esse painel mesmo. É que lá no painel não tem como

**Renato Filippelli:** Vocês

**Natan Rodrigues De Oliveira:** desabilitar.

**Maicon Barbosa Fiuza:** Ah, só dá para apagar,

**Renata Dias Batista:** É só editar, né?

**Maicon Barbosa Fiuza:** né?

**Natan Rodrigues De Oliveira:** É.

**Renata Dias Batista:** Iso.

**Natan Rodrigues De Oliveira:** E aí o que que a gente fez? A gente removeu todos os eventos, colocou um aleatório que a gente sabe que a gente não processa e deixou a V3 só com aquele evento lá. Aí meio que desabilita.

**Renato Filippelli:** tem o link fácil da Click Sign aí?

**Natan Rodrigues De Oliveira:** Tengo vou vou te passar.

**Renato Filippelli:** Acho que alguém,

**Natan Rodrigues De Oliveira:** Não.

**Renato Filippelli:** o Gui tá com a mão levantada. Não tinha visto. O Gui quer falar alguma coisa? Tô com uma tela só.

**Guilherme Malinski:** É, não. Boa. Não, imagina. Eu tava esperando vocês até terminarem para mim poder falar.

**Renato Filippelli:** Desculpa.

**Guilherme Malinski:** Aí, ô Renato, dado que a gente você vai puxar para poder eh desabilitar outra versão em stage, a gente tem que ter a comunicação lá com os produtos que usam as APIs antigas, né?

  
  

### **00:38:30**

  

**Guilherme Malinski:** Aí, você acha que eu que faz sentido eu puxar ali um canal no Slack para ir alinhando essa mudança que a gente vai fazer? Você acha que também precisa do apoio das BUUS ali para testar stageos, as chamadas para AP1.9 No aqui de contacts para 3.0, né? É que vai ser independente, né? Mas você acha que faz sentido alinhar com eles ali também? A galera que usa o contrax aqui?

**Renato Filippelli:** Galera que usa S gemme. Sim.

**Guilherme Malinski:** Como assim? Sm que usa SGM é o cont. É isso,

**Renato Filippelli:** É, mas o buraco é mais embaixo. Tem, pelo que eu entendi,

**Guilherme Malinski:** tá?

**Renato Filippelli:** tem tem BUUS que usam SGM direto sem passar por contracts.

**Guilherme Malinski:** Tá.

**Renato Filippelli:** É isso, né,

**Guilherme Malinski:** E aí as B que só que uma dúvida,

**Renato Filippelli:** pessoal?

**Maicon Barbosa Fiuza:** Isso. Só, só loum.

**Guilherme Malinski:** a BU que de Loan que fala direto com SGM,

**Renato Filippelli:** Ela

**Guilherme Malinski:** ela usa algum algum?

  
  

### **00:39:24**

  

**Renato Filippelli:** usou um,

**Guilherme Malinski:** Entendi. A gente só não sabe. Tá,

**Renato Filippelli:** mas o caminho de resposta dela é o mesmo que BSP contra.

**Guilherme Malinski:** entendi.

**Renato Filippelli:** A gente só precisa de fato garantir que não vai quebrar nada deles fazendo isso,

**Guilherme Malinski:** Entendi.

**Renato Filippelli:** né?

**Guilherme Malinski:** Como que a gente consegue investigar isso daí? Quem que é o time que mexe nesse que faz esse contato de LAN com SGN certinho? Quem que é o o a galera do time, o Deb que conhece esse caminho aí? Só pra gente poder investigar.

**Renato Filippelli:** Cara,

**Renata Dias Batista:** Что?

**Renato Filippelli:** acho que pelo repositório dá para ter uma

**Maicon Barbosa Fiuza:** Eu acho que é o

**Renata Dias Batista:** Yeah.

**Renato Filippelli:** ideia.

**Guilherme Malinski:** Tá boa.

**Maicon Barbosa Fiuza:** Bajo.

**Guilherme Malinski:** Baix uma pessoa,

**Maicon Barbosa Fiuza:** É,

**Guilherme Malinski:** tá?

**Maicon Barbosa Fiuza:** é o Víor Baja.

**Guilherme Malinski:** Deixa eu ver aqui quem que é.

**Maicon Barbosa Fiuza:** Eu não sei se é o Mand que tá como lá.

**Guilherme Malinski:** Boa. Ah, tô vendo aqui.

  
  

### **00:40:15**

  

**Maicon Barbosa Fiuza:** Yeah.

**Guilherme Malinski:** Boa.

**Renato Filippelli:** Mas,

**Guilherme Malinski:** Tá.

**Renato Filippelli:** mas, mas, Gui, eh,

**Guilherme Malinski:** Pode falar.

**Renato Filippelli:** se a sua intenção é tentar pegar ali mais ou menos impacto de quem usa, eu iria na alguém de produto.

**Guilherme Malinski:** É, não, a gente não vai ligar em staging primeiro. É isso. Esse é o ponto,

**Renato Filippelli:** Tipo,

**Guilherme Malinski:** entendeu?

**Renato Filippelli:** eh, eu acho que a gente precisa alinhar também a nível de de produto, tá? Clica

**Guilherme Malinski:** Tá,

**Natan Rodrigues De Oliveira:** Elisa já voltou de férias,

**Renato Filippelli:** G.

**Guilherme Malinski:** tá bom.

**Natan Rodrigues De Oliveira:** tá?

**Guilherme Malinski:** Tá, tô pensando aqui em como que dá para fazer isso.

**Renato Filippelli:** Cara, eu tenho usuária nessa é outro usuário,

**Guilherme Malinski:** Seu, o seu mick acho que trocou,

**Renato Filippelli:** não é?

**Guilherme Malinski:** tá, Renato? Não sei se você sabe, mas acho que ele trocou aí pro notebook, seu microfone.

**Maicon Barbosa Fiuza:** aqui eu logo com o Gmail quando quer entrar na na conta de admin.

**Renato Filippelli:** É que eu mostrei uma senha, mas acho que era no de documentação.

  
  

### **00:41:26**

  

**Renato Filippelli:** aqui.

**Maicon Barbosa Fiuza:** Ah, e essa LRT que é a mesma aqui, inclusive é porque é low restructuring, o pessoal que criou a conta lá de low, a gente que usa, mas que criar

**Natan Rodrigues De Oliveira:** M.

**Renato Filippelli:** Ja.

**Maicon Barbosa Fiuza:** aí configurações lá. บ

**Natan Rodrigues De Oliveira:** Aí, eh, eu não consegui desabilitar, mas eu fui naquele último web hook ali, né, V3. Ô, ô, Renato, eu cliquei em editar e eu coloquei só os eventos, só esse evento aí, acceptance, tal, tal. É aquele evento a gente não processa, né?

**Renata Dias Batista:** Mas se não me engano em editar tem o habilitar ou não habilitar não tem não.

**Natan Rodrigues De Oliveira:** Eu não tinha visto no sábado lá, eu só vi os eventos.

**Renato Filippelli:** Aqui é a nível de pontos de edifícios de diferenci aqui, né?

**Maicon Barbosa Fiuza:** Sim, mas eu acho que para ser sald Stagia que ter um acesso de de adminta de stag também, que eu acho que ele meio que cria um ambiente aí só de Sand

**Renata Dias Batista:** É,

**Maicon Barbosa Fiuza:** B.

**Renata Dias Batista:** são duas contas diferentes.

**Natan Rodrigues De Oliveira:** Si.

**Renato Filippelli:** E a gente só recebeu conta de tradução, né?

  
  

### **00:43:11**

  

**Maicon Barbosa Fiuza:** Isso. Mas quando eu tenho que fazer alguma coisa em staging, normalmente eu peço pro baixo que ele tem ADM de

**Renata Dias Batista:** Eu

**Renato Filippelli:** Como que a gente pediu acesso para clique

**Maicon Barbosa Fiuza:** staging.

**Renata Dias Batista:** eu pedi direto pro e ele me deu o acesso.

**Renato Filippelli:** sign?

**Maicon Barbosa Fiuza:** O Henrique ajudou bastante aí.

**Henrique Luiz Sousa:** O dia admin foi um rolezão, hein? Teve que pegar aprovação até com legal para para conseguir.

**Renato Filippelli:** É, acho que faltou.

**Natan Rodrigues De Oliveira:** Так.

**Renato Filippelli:** A gente precisa acreditando de box também,

**Henrique Luiz Sousa:** É boa.

**Renato Filippelli:** na verdade. Aí talvez não precisa desse rolê todo,

**Henrique Luiz Sousa:** Acho que a gente é acho que para stage sandbox não,

**Renato Filippelli:** né?

**Henrique Luiz Sousa:** só pro, né?

**Renata Dias Batista:** Só Yeah.

**Henrique Luiz Sousa:** Eh, solicita via. Mas o pelo que eu vi no IAM, não tem opção admin lá, né? Aí tem que descrever na mensagem e repassar para quem for atender ali.

**Natan Rodrigues De Oliveira:** Проду

**Henrique Luiz Sousa:** Aí quem quem deu a permissão pra gente foi a Kate, né?

  
  

### **00:44:26**

  

**Maicon Barbosa Fiuza:** Isso.

**Henrique Luiz Sousa:** É,

**Maicon Barbosa Fiuza:** Ah.

**Henrique Luiz Sousa:** de repente vale até marcar a Kate no no chamado já e falar,

**Renato Filippelli:** Vocês

**Henrique Luiz Sousa:** ó, continuação do da permissão que a gente recebeu em produção aqui, Kate

**Renato Filippelli:** conseguem me compartilhar esse ticket?

**Henrique Luiz Sousa:** Belize.

**Renato Filippelli:** Aí eu crio um como base e já replico para todos os sandbox. Vou ver se eu

**Henrique Luiz Sousa:** Deixa eu ver se eu tenho ele fácil aqui. Você tem fácil ele aí ou Ah,

**Renato Filippelli:** consigo.

**Maicon Barbosa Fiuza:** Eu acho que Sim.

**Henrique Luiz Sousa:** eu tenho aqui.

**Maicon Barbosa Fiuza:** Bem,

**Henrique Luiz Sousa:** Eu tenho aqui.

**Maicon Barbosa Fiuza:** boa.

**Henrique Luiz Sousa:** Tenho. Eh, tô mandando para você, ô Renato.

**Renato Filippelli:** E que que seria esse envios aqui? Vocês sabem? É um log do que eles enviaram.

**Natan Rodrigues De Oliveira:** Isso.

**Renato Filippelli:** Posso clicar sem me arrepender?

**Natan Rodrigues De Oliveira:** Sim, pode ir, pode ir.

**Renato Filippelli:** Ah,

**Henrique Luiz Sousa:** Ele não.

**Renato Filippelli:** pessoal, acho que para mim tá mais claro.

  
  

### **00:45:38**

  

**Renato Filippelli:** Eh, né? Eu tô pensando em em puxar esses temas e pedindo ajuda de vocês para não atrapalhar o que vocês têm em andamento. Faz sentido? Aí a R tava fazendo. Que que você o que você tava fazendo? Mexe alguma coisa aqui

**Henrique Luiz Sousa:** Vamos lá.

**Renato Filippelli:** conversou.

**Renata Dias Batista:** Eh, eu pego o web Hook V3s e e recebo tudo

**Guilherme Malinski:** Так.

**Renata Dias Batista:** nele. Então, seria essa unificação do Weberook mesmo. Então, a gente pode desligar o o Weberlook da V1 e receber tudo na V2, na V3. Isso.

**Guilherme Malinski:** M.

**Renato Filippelli:** você consegue puxar essa

**Natan Rodrigues De Oliveira:** Что?

**Renato Filippelli:** então.

**Renata Dias Batista:** Uhum. Consegue sim. Ja.

**Henrique Luiz Sousa:** essinho aqui, ó.

**Renato Filippelli:** E aí eu monto a comunicação para aí,

**Henrique Luiz Sousa:** Eu acho que eu sei

**Renato Filippelli:** ô Gui, se alguma coisa mais eu monto aqui, a gente vê onde coloca aí a

**Guilherme Malinski:** Tá, eu ia eu ia juntar os stakehooders principais ali para já até defini um canal

  
  

### **00:46:39**

  

**Renato Filippelli:** ideia.

**Guilherme Malinski:** temporário ali para isso. Aí ia pegar o pessoal de produto, o É que de autoecity para mim é é mais claro, né? Tem lá o o Mateus Malvar, que é o Stef de produto era o Sony, eu não sei quem vai ser, né? Mas eu acho que a gente consegue ir alinhando assim, sabe? Conforme eu for mapeando aqui as galeras, o os times que usam contracts aqui, eu consigo definir quem são as principais pessoas ali para criar esse canal, sabe? Pra gente ir se alinhando lá.

**Renato Filippelli:** Cara, eu acho que deveria ser o core component contracts ou no core

**Guilherme Malinski:** Isso. E a esteira

**Renato Filippelli:** componenttech.

**Guilherme Malinski:** antiga

**Renato Filippelli:** Mas como é contrato, acho que a gente pode adicionar no

**Guilherme Malinski:** é que tem a esteira antiga também, né? Tem consignado. Consignado não usa

**Renato Filippelli:** Aí se não tiver gente, a gente inclui nesse canal, porque esse canal é da nossa

**Guilherme Malinski:** o core components ali, tá? É,

**Renato Filippelli:** Ah.

**Guilherme Malinski:** acho que pode ser também. Pode ser, tá?

  
  

### **00:47:44**

  

**Guilherme Malinski:** É, acho que ele é bom aqui também. Beleza, eu incluo então as pessoas ali que vão participar ali do participar assim, né?

**Henrique Luiz Sousa:** Ah.

**Guilherme Malinski:** Vão precisar apoiar a gente aqui para para ver se vai ter impacto na esteira e eu vou mapear depois eu mando ali no seu privado para ver se eu esqueci alguém também, mas a gente faz junto então. Beleza? Conforme que você for puxando, você vai me dando um alô ali, a gente vai vendo como que comunica a galera ali, tá? Aí, só para entender, esse entregável que a gente tá fazendo é para não utilizar a 1.9 e passar a utilizar a 3.0. Aí a gente vai começar fazendo os ajustes de web hook aí que você comentou, algumas algumas coisas que a gente tem que mexer para conseguir deixar só a 3.0 em produção ali, ver se não vai ter impacto,

**Renato Filippelli:** Что?

**Guilherme Malinski:** principalmente em stage, né? Começando em staging, depois a gente vai ligando pra Prod e acompanhando. É isso. Boa. Beleza, fechou. Tá bom. Belê.

  
  

### **00:48:36**

  

**Guilherme Malinski:** Fechou. Então, galera, ô, ô, Renato. Aí, acho que só um ponto, eu tô falando com o Natã no privado aqui. Eu acho que a gente vai ter que desligar a CCB mãe pros dois perfis. Cara, aparentemente a gente encontrou um problema aqui com CCB mãe, que a gente só tava mandando as filhas lá pro banquinho e a gente precisa enviar, na verdade, são todos os documentos ali que tem a relação dessas CCBs, né? Então, a mãe, a filha, se tem contrato de cartão, tem que passar também. Então parece que isso daqui tá tendo um retrabalho manual ali pra galera ajustar esses contratos, tá?

**Renato Filippelli:** Beleza. Acho que vale comunicar naquela nossa trad

**Guilherme Malinski:** Do credit car BSP team, né?

**Renato Filippelli:** lá.

**Guilherme Malinski:** Tá baleu

**Renato Filippelli:** Fechou.

**Guilherme Malinski:** galera.

**Renato Filippelli:** Vocês querem trazer algum ponto ou ainda temos 6 minutos?

**Guilherme Malinski:** Como se fala?

**Renato Filippelli:** E fica à vontade. Se for sair.

**Guilherme Malinski:** Não, do meu lado não. Tranquilo aqui. Só vou alinhando aqui no no A5 essas coisas do da CCB mãe.

  
  

### **00:49:44**

  

**Guilherme Malinski:** Mas pode desligar, tá, Nat? Acho que quanto mais passar acho que é pior,

**Natan Rodrigues De Oliveira:** Só um ponto.

**Guilherme Malinski:** cara.

**Natan Rodrigues De Oliveira:** Não,

**Guilherme Malinski:** Vamos.

**Natan Rodrigues De Oliveira:** já foi. É, beleza. Já foi. Não. Ô, Gui, só um ponto aqui, aproveitando todo mundo, eh, para para ligar, a gente vai ter que enviar todos os documentos pro banquinho para não ter erro,

**Guilherme Malinski:** B

**Natan Rodrigues De Oliveira:** tá? E aí isso implica em um desenvolvimento aqui dentro de casa. A gente vai ter que desenvolver isso daí, tá? Eu acho que o banquinho tem point para receber documentos já. Eh, e aí a gente pode fazer um processo aqui de que quando a gente for solicitar a assinatura, mandar a assinatura para lá, pro banquinho, a gente para um pouco ali para mandar todos os documentos do envelope, porque hoje a gente só manda o documento principal que é CCB. E aí a própria Nalu, vocês não estavam no sábado, né, só acho que era só eu e o Henrique, a própria Nalu comentou que a gente tem que enviar todos os documentos do envelope, tá?

  
  

### **00:50:37**

  

**Natan Rodrigues De Oliveira:** E aí, como,

**Guilherme Malinski:** Ah.

**Natan Rodrigues De Oliveira:** pô, a gente precisa é um é um entregável para esse para para Q2, né? Já passou. É o entregável para Q2 ali talvez priorizar, não sei. Aí eu deixo ir contigo,

**Guilherme Malinski:** Sim, sim. Não, beleza.

**Natan Rodrigues De Oliveira:** tá?

**Guilherme Malinski:** Eu tô só alinhando aqui com a galera que a gente vai precisar fazer esse novo desenvolvimento aqui, mas é totalmente prioritário, tá, Natã?

**Natan Rodrigues De Oliveira:** Tá.

**Guilherme Malinski:** Aí eu vou eu vou te falando ali com você alionde que a gente encaixa essa tesque ali, em qual

**Natan Rodrigues De Oliveira:** Fechou,

**Renato Filippelli:** Cara,

**Guilherme Malinski:** épico.

**Renato Filippelli:** eu acho que envolveu o time de cartões também,

**Natan Rodrigues De Oliveira:** mano.

**Renato Filippelli:** né? Eles que eles que criaram esse esse fluxo, né?

**Guilherme Malinski:** É

**Renato Filippelli:** Ou não,

**Natan Rodrigues De Oliveira:** Pode,

**Guilherme Malinski:** sim.

**Natan Rodrigues De Oliveira:** pode ser. Mas eh esse esse ponto é um ah assim eh pode ser,

**Renato Filippelli:** mais para ajudar assim, certo?

  
  

### **00:51:19**

  

**Natan Rodrigues De Oliveira:** mas esse é um caso meio histórico aqui de contracts, eh até mesmo para consignado, por exemplo, que não tem nada a ver, a gente só tava mandando a CCB e a e a própria Nalu comentou que a gente tem que mandar o débito em conta, que a gente tem que mandar o seguro prestamista e por aí vai.

**Henrique Luiz Sousa:** Eu

**Natan Rodrigues De Oliveira:** Então é uma coisa muito mais histórica do que exatamente de CCB mãe, sabe?

**Renato Filippelli:** Tá, mas isso inviabiliza a operação de CCB, tá clara para todo mundo? A gente vai deixar de fato de originar em CCBões só por por conta disso. Eh, não tenho certeza. Para mim acho que é um é uma evolução,

**Henrique Luiz Sousa:** entendi que não não inviabiliza não,

**Renato Filippelli:** tá?

**Henrique Luiz Sousa:** mas é do opção documentos que faltam do lado de lá, que eles precisam receber em algum momento, né? Mas pelo que eu entendi,

**Renato Filippelli:** É.

**Henrique Luiz Sousa:** já era assim desde sempre,

**Renato Filippelli:** É.

**Henrique Luiz Sousa:** né?

**Renato Filippelli:** Então, por isso que eu fiquei com a sensação que talvez desligasse bem, acho que na verdade a gente tentar corrigir,

**Henrique Luiz Sousa:** Uhum.

  
  

### **00:52:10**

  

**Natan Rodrigues De Oliveira:** Eu

**Renato Filippelli:** né? E não, aí eu não sei onde tá essa conversa,

**Guilherme Malinski:** Eh,

**Renato Filippelli:** tá gente?

**Guilherme Malinski:** boa. Ela tá no na trada,

**Natan Rodrigues De Oliveira:** vou marcar aqui vocês.

**Guilherme Malinski:** ela tá no tempo e acompanhamento rollout de cartão. É uma trador lá que a galera criou. E pelo que eu entendi, eh, é a CCB mãe ali que ela tem o Gravame pra gente poder vincular lá no Detran e a CCB Filhote não tem. Então eles estão tendo que se virar manualmente lá para ir podendo buscar essa CCB mãe para fazer o vínculo de Gravame,

**Natan Rodrigues De Oliveira:** Eu

**Guilherme Malinski:** né, e ter esse relacionamento com as filhas. Então quanto mais perfis passam em CCB mãe nessa estrutura que tá hoje, mais vai ter impacto lá pro time que vai vincular o Gravame, né? Então,

**Renato Filippelli:** Tá,

**Guilherme Malinski:** eles

**Renato Filippelli:** mas é um problema, a gente eh é menos pior a

**Guilherme Malinski:** são

**Renato Filippelli:** gente fazer esse retrabalho normalmente por enquanto ou a gente desligar cc mãe para para uma besteira, sabe?

**Guilherme Malinski:** que é poucos leads, sabe?

  
  

### **00:53:08**

  

**Renato Filippelli:** para

**Guilherme Malinski:** Eu desligaria por enquanto, cara, porque não vai ser muita gente passando, né?

**Henrique Luiz Sousa:** Eh,

**Renato Filippelli:** eu acho que precisa de um de um alinhamento um pouco mais mais forte disso aí. E CCCB é muito maior de que só uma CCB mãe.

**Henrique Luiz Sousa:** А

**Guilherme Malinski:** São

**Renato Filippelli:** Ela traz muito mais benefícios médio longo prazo por conta do contrato com Mastercard. Tem todo um trâmite político aí por trás, sabe? Eu só me resguardaria disso aí.

**Henrique Luiz Sousa:** só voltando um pouquinho, gente, sobre o problema, ele tá relacionado então com o rollback que a gente fez lá das alterações do pessoal de cartões.

**Natan Rodrigues De Oliveira:** Não, ele tá relacionado com histórico de contracts que a gente nunca mandou mais de um documento

**Henrique Luiz Sousa:** É,

**Natan Rodrigues De Oliveira:** assinado.

**Henrique Luiz Sousa:** mas aí o pessoal de cartões fez esse essa implementação que a gente deu rollback na sexta na sexta ou sábado.

**Natan Rodrigues De Oliveira:** Não, isso isso não tem impacto não,

**Henrique Luiz Sousa:** Não é essa implementação.

**Natan Rodrigues De Oliveira:** Henrique.

**Henrique Luiz Sousa:** Não tem nada a ver com isso.

**Natan Rodrigues De Oliveira:** Não, não, não,

**Henrique Luiz Sousa:** Tá bom,

**Natan Rodrigues De Oliveira:** não tem, não tem não.

  
  

### **00:54:03**

  

**Henrique Luiz Sousa:** tá bom, tá bom, boa. Então fiquei preocupado de de ter alguma relação com a parte que eles mexeram, que aí faria sentido a gente trazer eles também para para conversa até para pra gente achar um caminho ali de resolver esse problema. Mas

**Guilherme Malinski:** Tá.

**Henrique Luiz Sousa:** boa.

**Guilherme Malinski:** Eh, aí eu não sei, cara, porque eu acabei de falar pro Natã desligar, ele já desligou, né? Mas não sei. Muito difícil. Eu não

**Renato Filippelli:** É,

**Guilherme Malinski:** sei.

**Renato Filippelli:** pessoal, acha se a gente fez alguma coisa. Bom oficializar ali para ver se essa estratégia correta mesmo,

**Guilherme Malinski:** Ah, não. Sim, eu tô,

**Henrique Luiz Sousa:** He.

**Renato Filippelli:** pessoal.

**Guilherme Malinski:** já tô mandando a mensagem lá, tá? Tanto no credit card BSP Team, quanto nesse daí de temporário, avisando que a gente vai fazer para ver se a galera tem algum contraponto. Se quiserem ligar, a gente liga, mas a acho que do meu lado era melhor desligar para não ter retrabalho manual lá, sabe? Tá tendo inconsistência do que tá vinculando o Gravame lá.

  
  

### **00:55:03**

  

**Henrique Luiz Sousa:** E quem tá sem quem tá sem CCB mãe hoje vai precisar ser tombada para esse modelo depois, né? Então algum script,

**Guilherme Malinski:** É isso.

**Henrique Luiz Sousa:** alguma coisa vai ter que acontecer em um momento para levar ela para lá, né?

**Natan Rodrigues De Oliveira:** No.

**Henrique Luiz Sousa:** É cenas do futuro. Aí, ó, cenas dos próximos capítulos.

**Guilherme Malinski:** Tá, eu já já desligamos.

**Henrique Luiz Sousa:** Угу.

**Guilherme Malinski:** Eu só vou avisar aqui a galera e ô Natã, eh eu vou criar ali uma tarefa ali depois pra gente já prever esse ajuste,

**Natan Rodrigues De Oliveira:** Hum.

**Guilherme Malinski:** já te mando ali, tá? pra gente olhar com o prioridade de cima dela aqui, tá bom? Eu não faço ideia, cara, do que que é. Se você quiser até puxar um papo para você me explicar ali mais ou menos o que que que precisa fazer,

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** que daí eu consigo alinhar lá com os times também, tá? É só do lado de contrax. Precisa de mais algum time para alguma coisa?

**Natan Rodrigues De Oliveira:** Eh, talvez conversar com o banquinho para ver como é que assim, se a gente manda os documentos, como é que eles vão identificar lá do lado deles, tá?

  
  

### **00:56:03**

  

**Guilherme Malinski:** Tá bom.

**Natan Rodrigues De Oliveira:** Mas

**Guilherme Malinski:** Beleza.

**Natan Rodrigues De Oliveira:** só

**Renato Filippelli:** Isso aí, gente.

**Guilherme Malinski:** Boa. Uma dúvida só para morrer de certeza. Então, todos os perfis que passou até hoje de cartão com CCB mãe tava errado,

**Natan Rodrigues De Oliveira:** tudo, tudo, tudo, porque a gente só manda um contrato consignado também tá errado,

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** porque não tem débito em conta e nem seguro prestamista assinado lá no banquinho. Тут туту.

**Henrique Luiz Sousa:** Cara,

**Guilherme Malinski:** Tá.

**Henrique Luiz Sousa:** é aí que eu acho que que o pessoal de cartões tem que entrar também, cara.

**Guilherme Malinski:** É, eu acho que é bem o que

**Henrique Luiz Sousa:** Eles têm que entrar na discussão também, porque eh acaba que é uma consequência, gera gera impacto para eles e tem relação, né?

**Natan Rodrigues De Oliveira:** Bom, eh, podemos chamar, mas assim, a a minha visão é que é um problema de contracts. Aí eles adicionaram a CCB mãe e tal.

**Henrique Luiz Sousa:** Угуm.

**Natan Rodrigues De Oliveira:** E como era um problema histórico de contracts, a gente também só mandou um

**Henrique Luiz Sousa:** Tá.

  
  

### **00:57:09**

  

**Henrique Luiz Sousa:** Mas antes da CCB mãe,

**Natan Rodrigues De Oliveira:** documento.

**Henrique Luiz Sousa:** o que que o eh antes da CCB mãe, por que não tava tão evidente? Porque que esse cenário não acontecia tanto ou,

**Natan Rodrigues De Oliveira:** É.

**Henrique Luiz Sousa:** né,

**Natan Rodrigues De Oliveira:** Ahã. Manda aí,

**Henrique Luiz Sousa:** ou acontecia F.

**Natan Rodrigues De Oliveira:** mandaí.

**Henrique Luiz Sousa:** Não, pera

**Natan Rodrigues De Oliveira:** Não, assim acontecia,

**Henrique Luiz Sousa:** aí.

**Natan Rodrigues De Oliveira:** só que talvez não seja tão importante assim o pessoal ter esses documentos de consignado lá do lado do banquinho. Por isso que talvez nunca retornaram com a gente,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** mas realmente é um problema histórico.

**Henrique Luiz Sousa:** Aí quando o auto entrou,

**Natan Rodrigues De Oliveira:** É.

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** E aí sábado a gente ficou sabendo da Nalu que precisava.

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** Tá,

**Henrique Luiz Sousa:** Tá bom.

**Natan Rodrigues De Oliveira:** talvez só ficou um pouco mais evidente porque o Gravame tá na CCB mãe e aí como eles precisam dessa dessa formalização ali, né, eles não conseguem achar e levantaram a mão.

  
  

### **00:58:04**

  

**Natan Rodrigues De Oliveira:** Mas novamente para mim é um problema histórico de contracts.

**Henrique Luiz Sousa:** Tá bom. Beleza. Acho que de qualquer forma a gente chama eles para acompanhar também,

**Natan Rodrigues De Oliveira:** Beleza,

**Henrique Luiz Sousa:** até porque eles estão bastante envolvidos com o assunto, né?

**Natan Rodrigues De Oliveira:** fechou. Fechou.

**Henrique Luiz Sousa:** Boa.

**Renato Filippelli:** Deixa, gente.

**Henrique Luiz Sousa:** Fechou. Valeu,

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** pessoal.

**Natan Rodrigues De Oliveira:** Olha,

**Renata Dias Batista:** Valeu,

**Natan Rodrigues De Oliveira:** gente.

**Renata Dias Batista:** gente.

**Guilherme Malinski:** Valeu,

**Renata Dias Batista:** Até mais.

**Natan Rodrigues De Oliveira:** Abraços.

**Maicon Barbosa Fiuza:** Fale,

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** galera.

**Maicon Barbosa Fiuza:** gente.

**Guilherme Malinski:** อ E aí, galera? Desculpa demora aí. Bom, mano, que bo, hein? Hã? também de noite, de vez em quando. Bom, manos, eh acho que a primeira coisa, só para alinhar aqui, eu mandei um aviso aí no nos canais, a gente acabou de desligar a CCB mãe ali para todos os perfis que estavam ligadas, porque parece que quando a gente tava chegando uma CCB mãe em Contrax, a gente tava mandando a filhote e não a mãe lá pro Detran vincular o Gravame, tá?

  
  

### **01:00:28**

  

**Guilherme Malinski:** Então isso tá gerando um retrabalho lá pro time poder fazer o vínculo e tá ficando inconsistente lá também qualquer CCB que a gente tá fazendo esse vínculo, tá? E isso tá desde que foi lançado o o produto de cartão também, tá? Então teoricamente são todos os todos os contratos que passaram na estrutura de CCB mãe hoje, eles estão com inconsistência, eles estão incorretos, tá? Fala aí, o G. Boa. Boa. Ô, Gui, aí um ponto para me ajudar. É, o volume desses casos aí, Tital também é muito grande o volume desses casos aí porque a gente desligou aí, eu recebi uma provocação se fazia sentido desligar ou se de correr para resolver o problema que tá e não precisava desligar, sabe? Tá. Tá. Certo. Graves, os registros estão sendo feitos corretamente no contrato de operação mãe. É isso mesmo, né? O que eu tô com pendência aqui é a imagem que seria a CCB. A imagem ela acaba vindo anexado ali a da CCB filha. Eh, vocês têm acesso aí, meninos, a essas CCBs?

  
  

### **01:03:12**

  

**Guilherme Malinski:** Mãe, aqui do lado de Contrax a gente tem a gestão de todas essas CCBs, só que hoje isso é um problema até com consignado, pelo que a gente tava vendo lá, a gente não envia todos os documentos pro banquinho, a gente envia só a filhote e para conseguir nada a gente não envia outras coisas lá também, alguma coisa de débito, pelo que eu vi, tem outro fluxo lá também que a gente não envia todos os documentos. Eh, aí o ajuste é exatamente esse que o que o time mapeou, que a gente precisaria enviar todos os documentos para o banquinho. Então, a CCB mãe, a CCB filhote, eu não sei o contrato de cartão se ele entra como um dos documentos que precisarem enviar também, mas só para deixar claro ali que tem esse ajuste para fazer, tá? Eh, aí dado que o volume é baixo, eh, e o ganho da CCB, ela é muito positivo pro para acreditas como um todo, eu acho que eu manteria ligado, tá? Já desliguei, né? Já comuniquei que desligamos, mas agora entendendo o volume que já não é tão grande, eu deixaria ligado. A gente vai puxar o ajuste com prioridade aqui na esteira do time. Já é, já tá na mão a tarefa ali para resolver, mas a gente vai ter que mapear tudo que precisa fazer, né?

  
  

### **01:04:19**

  

**Guilherme Malinski:** Onde que o documento vai ser recebido no banquinho? se precisa de algum de algum apoio lá do time de banking para aprovar algum PR dado se a gente precisar fazer algum erce também, mas eu eu tô entendendo o problema ainda, tá? É, mas aí eu vou te passar então a lista. Você consegue me mandar essas CCBs? As que faltaram, as as retroativas, acho que eu preciso corrigir no Detran, eu eu vou precisar de alguma forma, mesmo que você desligou, que as próximas venham essas que passaram, eu preciso da CCB, tá? Me manda. Você tem o número dessa CCB filhote que chegou? Se você manda a listinha delas para mim que eu vou ver com o Natã se ele consegue puxar aqui. Aí eu mando para você. Você quer a mãe, né? É. Tá bom. São 17. Só vou te mandar aqui. Calma aí. Passou 20 de de quando para quando? Só para é 17 do mês se Ah, do meu beleza. OK. É isso um outro problema que tem que a gente precisa entender se é um problema mesmo ou não para poder ligar é que eh se um desses clientes que já tá com a CCB mãe chegar hoje e pedi um top na BSP, até onde me parece ainda não tá alinhado que a gente não vai seguir pela linha de reestrut estruturação que é quitar primeira CCB, baixar o gravando e colocar o novo gravando.

  
  

### **01:05:57**

  

**Guilherme Malinski:** A gente tem que ter o desenho da forma de fazer esse top sem acontecer abaixo do gravame da CCB mãe, porque ela eh é o gravame dessa CCB que vai permanecer para sempre, mesmo que a pessoa vá pedindo novo os contratos, né? Vai fazendo como que tá isso? Boa. Eh, no cenário que um cliente entrou fchilou, ele entrou na estrutura de CCB mãe, ele tem uma filhote que é a do forchilan dele lá. Se ele vem pedir um top de reestruturação, eu vou quitar esse contrato filhote e vou gerar uma nova filhote sobre a mesma mãe, sem precisar fazer o vínculo de um novo gravame, reaproveitando a garantia da mãe. Só que aí se falou um ponto, eu não sei como que está no banquinho, tá? Eu sei que em contr lá pro banquinho, preciso ver com o Natã, cara. É um bom ponto aí a gente garantir que esse gravame não vai não vai baixar, porque hoje isso acontece acontece automaticamente. Boa. Eu tô anotando aqui quitação de Gravame Intopap reestruturação CCB. Mãe, eu coloquei só os principais pontos aqui. Depois eu eu arrumo isso daqui para poder explicar lá.

  
  

### **01:07:16**

  

**Guilherme Malinski:** Mas eu entendi, tá, que você falou. Tem que ver lá no banquinho como que isso tá, tá? É. E aí, ti? A gente vai ter que ver o apóitorar esses casos que já eu já tenho cliente para CCB mãe. Se chegar algum caso deles de popup, a gente acompanhar para ver o que que vai acontecer. E se por acaso de a baixa do gravame da CCB mãe, a gente vai ter que ir lá e fazer esse gravame manualmente na CCB. Mas nem sei se a gente vai conseguir fazer isso. Eh, que no meu processo a gente já não baixa o da CCB mãe até porque assim tudo tudo que entra depois o gravam ele não muda, né? Que é como se fosse aquele top por aditivo, aí se chama de reestruturação, não sei como é que é. Eh, então a gente já tem uma conferência no momento de baixar os gravames, de não permitir que o gravam baixe se for uma CCB. eh originada de um contrato mãe. Aí o que eu preciso fazer é ter certeza que eu consigo monitorar esses aqui igual monitora os outros. Eu não vejo aqui nenhuma diferença, tá?

  
  

### **01:08:31**

  

**Guilherme Malinski:** Para mim é a mesma coisa. Quanto tiver um contrato ativo, eu não posso baixar o gravando daquela CCB muito. Mas eu vou alinhar com o time pra gente ficar atento aí e se garantir que não baixe nada incorretamente, tá? Tá. Eh, a sua comparação é quando são os casos de aditivo, né? diz contrato por aditivo. É a mesma coisa. Ele tem uma CCB mãe, pode ser que o aditivo seja dictado antes ou que o contrato mãe seja dictado antes. Mas se tiver até o aditivo ou severa, a gente não cancela o gravando porque ele tá lado veículo, entendeu? Tá. É. Aí então é incluir essa estrutura da linha de crédito nessa regra também. Então pro time nessa regra. Tá bom? O complicado que aqui para mim eu tenho que entender como que eu acho que vou ter que ficar usando essa base porque como que eu identifico, sabe? na tela da tem lá mostra contatiro das vou tentar extrair isso de de algum ponto e em relação ao ao arranjo de sentez e poucos volumes e tudo mais, eh é porque aqui estavam descontrolando por flag, né?

  
  

### **01:09:39**

  

**Guilherme Malinski:** E a gente tá liberando mais outros perfis. A tendência é que esses volumes aumentam enquanto não houver o ajuste. Eu acho que os tickets para DSB contra eles pode aumentar para querer CBM e tudo mais os documentos. Tá legal. Obrigado pela visão. V vamos manter desligado então e aí e não liberar para outros perfis de manterado tudo, né? Tanto tanto par de conta e cartão. Isso. Isso é isso que eu ia comentar. até os outros perfis eles vão vão precisar segurar um pouco pra gente ligar lá a expansão por conta disso, tá? Pelo que o Natan comentou, eles descobriram no sábado ali junto com a Nalu que precisava enviar todos esses esses documentos, né? E aí que foi levantado ali na tradicional e ô fala aí, Anderson. Eh, outro ponto que vai falar para não ter desligado, mas que eu acho legal validar antes de desligar novamente a questão relacionado à inserção dessa do contrato em service. Então, é importante chamar o pessoal de person entender porque eles corrigiram alguns contratos na mão. Eh, mas também tá dando divergência de pagar o cliente, subiu gravando, só que o registro em service não tá subindo. E aí eu tô abrindo o chamado manualmente pra galera assumir esse contrato por lá e aí fica sem visão tanto para portfólio, para ações ali de acompanhamento de de inadinlência e de pagamento desses casos. Boa. Anotei aqui, tá? F aqui mais um ponto de atenção aqui para para ligar de novo aí quem tava ajudando a gente e eu até coloquei lá eh, deixa eu te passar o nome, quem colocou manualmente esses contratos de servi o Samuel Chaves. Ah, acho que eu sei quem é. Tá aí o Rafael Macedo, que é o gerente de Vandin, acompanhou os casos, mas quem colocou, a gente abriu com eles lá, foram eles que tocaram. Tá bom. Acho que legal amarrar essa ponta

  
  

### **A transcrição foi encerrada após 01:11:48**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr