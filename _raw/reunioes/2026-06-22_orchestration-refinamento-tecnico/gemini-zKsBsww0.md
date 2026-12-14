# ð Observações  

 jun. 22, 2026

## \[Orchestration\] Refinamento Técnico

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjA2MjJUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?usp=drive_web&tab=t.97zcl5t0asop) 

  
  

### Resumo

Atualização do sistema de design com refinamentos na jornada de usuário, redirecionamento, arquitetura técnica do fluxo.  
  
**Design e lógica inicial**  
O time finalizou a transição para o novo sistema de design com ajustes dinâmicos nos perfis. Decidiu-se centralizar o redirecionamento dos usuários conforme o estágio de abandono da jornada.  
  
**Fluxo pós processamento PIX**  
A experiência pós pagamento com PIX foi padronizada com mensagens genéricas. Animações de carregamento foram introduzidas para reduzir taxas de abandono durante análises.  
  
**Estrutura técnica e orquestração**  
A configuração dos passos do fluxo foi delegada ao Backend for Frontend para evitar acoplamento. Componentes foram decompostos para permitir maior reusabilidade em futuros produtos.

  
  

### Próximas etapas

  - \[Mateus Alcova\] Migrar Design System: Remover o Citui da aplicação widget da Hub. Integrar o novo sistema de design.
  - \[Mateus Alcova\] Criar Regra Redirecionamento: Criar o item no épico da Hub referente à sugestão de redirecionamento baseada nas etapas do usuário.
  - \[Mateus Alcova\] Documentar Solução CRM: Registrar na thread a solução técnica para o problema de links dinâmicos em campanhas de CRM.
  - \[Raul Sobota\] Documentar Redirecionamentos: Registrar os cenários de redirecionamento de usuários em um documento de apoio.
  - \[Raul Sobota\] Unificar telas de loading: Ajustar o fluxo para uma tela única de carregamento na hub para todos os cenários de tarefas pendentes e manter a comunicação genérica.
  - \[Mateus Alcova\] Implementar redirecionamento: Implementar a nova tela de carregamento que redireciona para a hub após o tempo definido de um minuto.
  - \[The group\] Centralizar configuracao de jornada: Configurar o comportamento do componente de carregamento de forma parametrizada no arquivo de configuração da jornada.
  - \[The group\] Refatorar processamento de dados: Refatorar o componente de processamento de dados para separar as funcionalidades em partes menores e reutilizáveis, centralizando a configuração do workflow.
  - \[Mateus Alcova\] Criar contrato base: Desenvolver uma classe ou contrato base para que os novos produtos possam herdar a lógica de serviço dos passos, facilitando a reutilização de código entre diferentes fluxos.

  
  

### Detalhes

  - **Transição para o novo Design System**: Raul Sobota apresentou a atualização dos componentes do Hub para o novo Design System, incluindo novos perfis como residência, renda e vistoria (análise de garantia). Renan Santos questionou a extensão das alterações visuais, e foi confirmado que praticamente todos os elementos, incluindo botões, fontes (fonte Mason, apenas em negrito) e títulos, foram alterados para se adequarem ao novo padrão ([00:01:34](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.amz46zp2zeay)).
  - **Performance e estratégia de lançamento**: Mateus Alcova sugeriu remover completamente o Design System antigo do widget do Hub para melhorar a performance e obter métricas de build mais precisas. Houve uma discussão sobre a conveniência de mudar o layout agora, dado que o Hub ainda não foi acessado por usuários, mas Renan Santos defendeu a implementação atual para evitar retrabalho, focando em testes A/B futuros para melhorias ([00:03:00](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.r8gyetjo6i)).
  - **Visibilidade de componentes por perfil**: Foi discutido se todas as etapas (renda, residência, vistoria) aparecem para todos os usuários ou dependem do perfil ([00:04:16](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.rjt79mgipj65)). Tatiana Nogueira e Renan Santos esclareceram que os itens aparecem de forma dinâmica: se o usuário for isento, o componente não é exibido; se o processo estiver em análise, o item permanece oculto até que a documentação seja necessária ([00:05:18](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.3akaqqz9ui5z)).
  - **Funcionalidades do Header**: Houve uma dúvida sobre a inclusão de um modo escuro/claro (representado por um ícone de sol) e menus de sair/ajuda no cabeçalho ([00:06:18](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.d312sumdttwd)). O grupo decidiu não implementar essas funcionalidades neste momento, pois exigiria a migração completa de todas as telas para o novo Design System, o que ainda não é o caso ([00:07:25](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.i5vas6chh5uq)).
  - **Lógica de redirecionamento do Hub**: Tatiana Nogueira trouxe a preocupação sobre usuários que abandonam a jornada e retornam diretamente ao Hub sem contexto ([00:07:55](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.samow05asmbx)). Foi definido que o redirecionamento deve variar conforme o estágio de abandono: se o usuário não escolheu oferta ou não fez a validação por One Time Password (OTP), ele retorna para esses estágios; caso contrário, é enviado ao Hub ([00:09:00](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.tbt4a8yju5zz)).
  - **Implementação da regra de redirecionamento**: Mateus Alcova propôs centralizar a regra de redirecionamento na tela de redirecionamento atual, validando o estágio do usuário (se acima de OTP, vai para o Hub) ([00:11:13](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.80n5umx7316q)). Ronaldo Dias pontuou que isso resolve um problema de configuração do time de CRM, pois a solução contorna a limitação de links dinâmicos na URL ([00:12:18](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.xoc9mphmtfr2)).
  - **Autenticação e Sessão**: O time discutiu o comportamento do usuário não autenticado ou com o token expirado. Mateus Alcova explicou que, ao abandonar e retornar, o sistema utiliza a URL de referência para enviar o usuário à tela de autenticação e, após o login, o redireciona de volta para onde a jornada foi interrompida ([00:14:15](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.wyskrrpucsj8)).
  - **Integração de OTP e Login**: Renato Filippelli questionou a possibilidade de usar o componente de OTP para reautenticação em vez do componente de login atual. Renan Santos esclareceu que, atualmente, isso não é viável, pois o OTP depende de um e-mail prévio ou um token válido, o que não estaria disponível em um cenário de sessão totalmente deslogada ([00:16:16](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.gpa2yi2oe3sy)).
  - **Dispositivo de vistoria (Desktop vs. Mobile)**: Thiago Kido levantou o problema do componente de vistoria, que exige celular para fotos ([00:18:21](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.1gh8lio89j8l)). Ficou decidido que, se o usuário começar pelo desktop, ele será direcionado ao celular via QR Code, onde precisará realizar o login novamente para continuar a jornada ([00:19:38](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.9vt234o12kn0)).
  - **Comportamento pós-PIX**: Raul Sobota apresentou o comportamento do fluxo após a tela de PIX, que varia conforme a existência de tarefas pendentes no backoffice. Caso haja tarefa pendente, a mensagem será informativa ("estamos analisando"); se não houver, o foco será direcionado para a assinatura do contrato ([00:21:36](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.5i4lx9qid07n)).
  - **Diferenciação de cenários de análise**: O time debateu se deveriam existir telas diferentes para "análise política" (automática) versus "análise de backoffice" (manual) ([00:23:01](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.9soe6pqrcw7y)). Renan Santos explicou que a análise manual pode demorar mais, especialmente fora do horário comercial ([00:24:24](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.jaxk0dpeo1a4)).
  - **Gestão de tempo de espera (UX)**: Houve preocupação com o risco de abandono do usuário caso ele fique muito tempo em telas de carregamento sem retorno. Renan Santos mencionou um limite de dois minutos para execuções automáticas, após o qual a proposta pode ser descartada ou o fluxo segue, mas houve consenso de que incentivar o usuário a aguardar na tela sem prazo claro é arriscado ([00:25:31](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.w1lj1xgly95v)).
  - **Padronização da mensagem de espera**: Para simplificar a experiência, o grupo concordou em unificar o texto das telas de espera, tornando-o genérico para ambos os casos (com ou sem tarefa de backoffice) ([00:28:25](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.ydhtgelm6v0k)) ([00:44:42](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.xsx56eskolnw)). O objetivo é evitar criar cenários complexos onde o front-end fica "pendurado" aguardando tarefas que ainda não foram liberadas pelo orquestrador ([00:30:12](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.be20o94r0q0d)).
  - **Uso de animações para reduzir abandono**: Mateus Alcova e Raul Sobota sugeriram incluir elementos visuais, como animações (loading), na tela do Hub para indicar ao usuário que o processamento está ocorrendo, diminuindo a chance de o cliente sair da página ([00:34:44](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.gfduvq5n48c6)).
  - **Fluxo final pós-PIX**: Ficou definido que, após o PIX, o usuário passará por uma tela de carregamento (com animação) por até dois minutos ([00:37:30](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.cpqds6pygqbw)) ([00:40:25](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.hjefyt73oose)). Se a análise for concluída, ele segue para a próxima tarefa; caso contrário, será redirecionado para o Hub com uma mensagem genérica de "estamos analisando" ([00:41:17](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.fjsiocodotcd)) ([00:46:19](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.rae16mph6vfa)).
  - **Implementação técnica e orquestração**: O time concluiu que a tela de processamento/carregamento centralizará a lógica de transição ([00:52:40](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.7mudjxglgjly)). Marcelo Rodrigues pontuou que, para futuras evoluções, o orquestrador (através do Journey) poderá configurar comportamentos distintos (A ou B) para diferentes produtos, mantendo o componente de carregamento como uma peça reutilizável ([00:54:45](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.to70diosxkxj)) ([00:56:42](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.4jsnnvj7uveo)).
  - **Configuração do BFF e a Tela de Processamento**: Mateus Alcova explica que o BFF (Backend-for-Frontend) gerencia a lógica de exibição da tela de processamento de dados, sendo utilizado em momentos como a geração de contratos onde o sistema aguarda uma resposta ([00:58:48](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.vdmmie3xxa86)). Marcelo Rodrigues (Marcelinho) questiona se essa lógica poderia ser centralizada em uma configuração de jornada, levando Gustavo Bertolino a buscar esclarecimentos sobre como o CJ Web e o BFF se orientam por essa configuração, resultando na identificação de arquivos específicos de jornada ([00:59:52](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.e5yn3bgfwwj)).
  - **Definição da Ordem dos Steps**: Os participantes discutem onde a lógica de ordenação e carregamento dos passos (steps) do fluxo deve residir. Após esclarecerem a dúvida sobre se a configuração pertenceria ao frontend ou ao backend, é confirmado que a ordem dos passos é definida no BFF, especificamente no arquivo \`AutoEquityStepService\` ([01:00:31](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.kevohho28gnu)). Mateus Alcova aponta que, embora o arquivo atual defina a ordem, existe um plano futuro para migrar essa estrutura para um serviço de "feature flag" ([01:01:09](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.a8wvlvh7mjy0)).
  - **Dinamismo na Restruturação de Fluxo**: Mateus Alcova detalha que Marcelo Rodrigues (Marcelinho) realizou alterações no \`AutoEquityStepService\` para tornar o fluxo de "Auto Equity" mais dinâmico. A atualização visa ajustar o comportamento do fluxo de acordo com a operação retornada pela LAP, em vez de manter um processo estático ([01:02:52](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.erboxncixbn6)).
  - **Centralização da Configuração de Jornada**: Marcelo Rodrigues (Marcelinho) defende a centralização da configuração de jornada para evitar o acoplamento de regras de negócio dentro das telas. A proposta é que a tela não contenha a regra de exibição, permitindo que ela seja mutável e reaproveitável, sendo configurada externamente para alterar a experiência de acordo com o produto ([01:03:42](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.ogv3tbr01t1o)).
  - **Reutilização e Flexibilidade de Componentes**: Gustavo Bertolino e Vinicius Rodrigues concordam com a necessidade de decompor a tela de processamento em componentes menores e reutilizáveis para garantir flexibilidade ([01:05:29](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.29qerra4up74)). Marcelo Rodrigues (Marcelinho) enfatiza que esse esforço de componentização é essencial para evitar o retrabalho em futuros produtos mais complexos, como o produto "Home", onde a customização será mais intensa e a reutilização do que foi construído em "Auto Equity" será fundamental ([01:06:30](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.v1jnjonkf3ad)).
  - **Orquestração do Fluxo de Steps**: Mateus Alcova apresenta a criação de um módulo no frontend chamado "Journey Steps", que atua como um controlador de fluxo orquestrando as chamadas de steps com a LAP e gerenciando a camada de gateway ([01:08:09](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.ioqpwaw0nrl)). Ele reconhece que, embora o \`AutoEquityStepService\` seja específico para um produto, a arquitetura pode ser melhorada fornecendo uma classe base ou um contrato que outros produtos possam herdar, facilitando a reutilização e a manutenção do código ([01:09:18](https://docs.google.com/document/d/1OZP9oCEe_aX1j3iV5tDnEV9UEbw8NuNwE9nzKsBsww0/edit?ouid=108913238464406425154#heading=h.zgdeub3asmw7)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=69LtLE29q-FrXz7FUuN9DxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 22, 2026

## \[Orchestration\] Refinamento Técnico - Transcrição

### 00:00:07

  

**Raul Sobota:** Boa, Renan. Então, beleza. Esse aqui eu deixo por último, né, que é o que a gente tava falando na na traduc. Deixa eu só passar aqui, tá? Vamos lá. Então, hub, eh, status para demais perfis mais atualização dos componentes para o novo, para o novo DS. Então, aqui, né, comparando com o primeiro, né, a gente tinha essa visualização e esses itens, né? Então, eh, biometria, documentoscopia, dados adicionais e piqs. Daí aqui já a gente preparado para receber os novos componentes e assim os novos perfis. Então, residência, renda, eh vistoria, né, que é o análise da garantia. Então, acho que muda isso daqui, né, o acréscimo das outras etapas de acordo com cada perfil. e essa mudança do design system. Então, tem algumas coisas aqui que mudam, eh, principalmente esse componente aqui. Então, ele é um único componente de item que daí tem vários vários tipos aqui. Então, ele sai daquela visão aqui com os steppers e com esse tipo um card para esse componente de item aqui.

**Renan Santos:** uma dúvida sobre alteração do design system.

  
  

### 00:01:34

  

**Renan Santos:** Eh, a gente no layout aí que foi alterado em relação a design só esses componentes aí de

**Raul Sobota:** Vai

**Renan Santos:** a gente tá usando os cardzinhos para em formato de timeline ou o botão em cima ali, o título lá em cima também é tudo design system novo, tipo tem uma fonte diferente, mudou alguma coisa também.

**Raul Sobota:** boa. É, é que eu acho que esse aqui é o que mais muda visualmente, mas tudo tudo mudou. Tipo, o componente ele também, o botão também é um componente novo, então o tamanho dele é um pouco diferente e o título também. Então, realmente tudo tudo mudou.

**Mateus Alcova:** Ja.

**Raul Sobota:** Acho que é mais eu foquei nesse daqui porque era o é o que o que mais muda, né? Mas tudo aqui, o título é um tamanho diferente. Ele é não tem mais aquelas variações entre bold light. Ele é só bold. É com aquela fonte Mason lá, que é uma uma fonte do design system. E o botão ficou um pouco menor também.

**Mateus Alcova:** Eh, aproveitando, Tati, rapidinho, tá? É só um comentário. Eh, a gente, o ideal, galera, quando for utilizar o novo DS é a gente realmente, como os widgets são aplicações isoladas, eh, seria ideal a gente remover mesmo o Citui dessa aplicação que é a da Hub, né, que é o Widgit da Hub, remover o design system por inteiro e trazer o novo, né?

  
  

### 00:03:00

  

**Mateus Alcova:** E aí a gente consegue até ter métricas, né, de performance, qual for e no build final ali, o quanto eh economizou ali também, né? Isso vai aplicar na na performance também, tá? Mas só uma provocação, galera, tipo, a gente a gente lançou a hubo e poxa, nenhum usuário acessou ainda, sabe? E a gente já vai mudar o layout em seguida, tipo, eh, logo em seguida, né? Tipo, não sei se faz sentido assim, eh, só uma provocação mesmo, se a gente poderia prorrogar um pouco a a mudança de layout para depois ou vocês já querem realmente porque, tipo, o Zuário nem viu ainda, sabe? M.

**Renan Santos:** Eh, dando minha resposta sobre isso aí, tá? Antes de Não sei se o Raul quiser cumprimentar o AT, eh, na prática, cara, a gente só manteve o a entrega atual porque já tava definido pra gente não ter que refazer nada no meio do caminho ali, tá? Acho que não tem muito ganho em relação, por exemplo, isso aqui não seria um teste assim que eu vou vou ver a performance da primeira tela, depois colocar essa e essa aqui talvez eu não siga com ela, sabe? Acho que por conta design sist a gente seguiria com essa de qualquer forma, sabe?

  
  

### 00:04:16

  

**Mateus Alcova:** Entendi. Faz

**Renan Santos:** Então não não vai ter um problema grande assim de, sei lá, a outra tela ser mais performática do que essa,

**Mateus Alcova:** sentido.

**Renan Santos:** a gente revisar. Talvez, talvez o contrário, né? A gente entregar essa aqui e daqui pra frente fazer algum teste AB, alguma coisa para tentar melhorar. Aleluja.

**Mateus Alcova:** Perfeito.

**Tatiana Nogueira:** O que eu ia falar que daí era um assunto que eu falei com é outra coisa. Vocês querem terminar esse bloco? Eh, tem relação com isso, mas é outra coisa.

**Renato Filippelli:** Eh, não sei se bom, é o que eu ia comentar que faz sentido a gente eh essas etapas elas vão ser diferentes de acordo com a proposta, né? Pode ser que a gente passe por eh Não tinha de renda aí ou eu eu sonhei agora? Fique na dúvida.

**Mateus Alcova:** Tem renda compro monte de renda boa.

**Renan Santos:** Temenda ali no meio. Yeah.

**Renato Filippelli:** Ah, tá beleza. Foi mal. Eh, esses esses cenários a gente sempre vai mostrar para todas as propostas ou é de acordo com a proposta se caiu num fall de usuário ou incluir documento?

  
  

### 00:05:18

  

**Tatiana Nogueira:** deveria ser para cada perfil, tipo, se ele é isento não aparece. M.

**Ronaldo Dias:** é que a gente só tem um desafio,

**Raul Sobota:** Esse aqui.

**Ronaldo Dias:** tá? A isenção de algumas coisas demora para rodar. Então, o usuário pode, a gente pode não saber que ele é isento dependendo do ponto que ele vai cair aí,

**Renato Filippelli:** é meio que dinâmico, né? Pode aparecer depois de um tempo,

**Ronaldo Dias:** né?

**Renato Filippelli:** se não rodou todos os processos. Acho que é mais esse esse contra.

**Renan Santos:** A gente chegou a discutir sobre isso. Acho que só não tá no, talvez não tem um exemplo no Figma, né, Raul? Mas tá no, em alguma trad no épico ainda, tá? Eh, mas a princípio, enquanto tá rodando análise, se o usuário cair nessa tela, ele não vai ver o item relacionado a essa análise de isenção, tá? Então, digamos que eu tô usuário caiu nessa tela e tá rodando as três isenções lá que a gente tem, que é residência, renda e garantia. Garantia, no caso da vistoria, né? Vistoria, renda e residência. Esses itens não aparecem na tela e no segundo acesso da pessoa à tela, caso não seja isento, que é o cenário em que ele tem que subir um documento,

  
  

### 00:06:18

  

**Renato Filippelli:** Вот.

**Renan Santos:** aí aparece aqui. Se ele cair como isento, aí só não aparece nunca mesmo, tá? A princípio é isso pros três ali, pro renda, garantia e residência, que são os únicos três que a gente tem hoje, que são, não é opcional a palavra que eu quero, mas vou falar opcionais para não lembrar a palavra que eu quero. Aí a minha dúvida ainda sobre DS, tá ali no topo do na header, a gente tem ali um solzinho que eu tô deduzindo que pode ser um um modo escuro, modo claro, aí alguma coisa assim.

**Renato Filippelli:** Tá de dia. Muito

**Renan Santos:** É, a princípio tá de dia ainda vai ter opção. Isso aí faz parte dessa entrega já,

**Renato Filippelli:** obrigado.

**Renan Santos:** porque isso aí muda um pouquinho mais coisas, tá? Tem que mudar header e

**Tatiana Nogueira:** Ah, precisa disso. Yeah.

**Renan Santos:** tal.

**Raul Sobota:** Eh, eu vou, deixa eu validar com com o pessoal do do DS agora que a Carol tá tá específica lá, mas eu acho que não, gente. Acho que isso aqui é só um componente global que eles deixaram aqui, mas não sei se precisa tá na na primeira,

**Tatiana Nogueira:** É, a gente fingiu que não viu, gente.

  
  

### 00:07:25

  

**Renan Santos:** Ah, não é, é,

**Tatiana Nogueira:** tá gravando.

**Raul Sobota:** mas eu

**Renan Santos:** não é nem não é nem questão de precisar ou não precisar assim não dá pra gente fazer agora porque não dá fazero uma tela

**Raul Sobota:** Ah,

**Renan Santos:** só.

**Raul Sobota:** sim,

**Renan Santos:** Esse tipo de coisa tem que estar em todas, né?

**Raul Sobota:** sim.

**Renan Santos:** Então eu preciso que todas as telas estejam no DS novo para poder colocar um recurso de modo escuro,

**Raul Sobota:** Uhum.

**Renan Santos:** porque o antigo não vai ter.

**Raul Sobota:** Que é o head, né? Não, não. Então esquece.

**Renan Santos:** Boa. Era só, era só dúvida mesmo que eu vi que tem um menuzinho nosso e não tem esse menu também,

**Raul Sobota:** Beleza.

**Renan Santos:** né? Eu nem sei o que que tem no no acho que o nosso R não tem nenhum botão sair, né, né, Mat?

**Mateus Alcova:** Não tem nada, cara.

**Renan Santos:** Tem nada,

**Mateus Alcova:** É só o logo.

**Renan Santos:** né?

**Mateus Alcova:** É só o logo para ele.

**Renan Santos:** Só para pelo menos saber que tá. Não acredito.

**Mateus Alcova:** É exatamente,

**Raul Sobota:** Não era clicava aqui,

**Mateus Alcova:** cara.

  
  

### 00:07:55

  

**Renan Santos:** Boa.

**Raul Sobota:** ele tinha uma ajuda, né? Ou ele é um interrogaçãozinha.

**Renan Santos:** No antigo tem o sair e o ajuda, eu acho, cara.

**Mateus Alcova:** Eh,

**Renan Santos:** Conhecim atual.

**Raul Sobota:** Ah, boa. Tá beleza,

**Renan Santos:** B. Era isso.

**Raul Sobota:** fechou.

**Tatiana Nogueira:** Bora. A minha dúvida, Raul, eh, o primeiro, eh, e aí acho que o que eu falei um pouco hoje com o Renan, que eu queria trazer paraa discussão também, não tem o primeiro step lá de oferta, né? Já é direto lá, são os o as etapas de componentes. Eh, por que que eu tô perguntando isso? a gente desenvolveu a hubi, para eh pro cliente cair nessa tela só através da régua de comunicação. E aí acho que talvez foi uma falha minha aqui que ficou o gap de o cliente poder cair nessa tela quando ele abandona a experiência, então independente da comunicação. Então hoje quando ele abandona a experiência ele volta e cai e cai na tela do componente que ele parou. O certo é ele cair nessa hub e a rub devolver ele pro componente onde ele parou, porque daí aqui ele vai ter todo o contexto do que que tá acontecendo quando ele cai de volta no componente.

  
  

### 00:09:00

  

**Tatiana Nogueira:** Nem o steppers a gente implantou ainda, que é um backlog que a gente não pode esquecer, né? Então o cliente chega lá meio perdido, aqui vai ter esse contexto e aí tem mais chances dele seguir. Por isso é a importância disso, que daí eu até coloquei na planing como um dos itens para essa semana. Aí, voltando paraa minha dúvida inicial, Raul, eh, no caso do cliente ter abandonado bem no comecinho ali, não escolheu a oferta, só esse cenário, então, que a gente continua retornando ele direto paraa tela de oferta, sem ser para hub.

**Raul Sobota:** É isso. Eu acho que a gente até discutiu esses dias, né, Renan? Tinha três cenários,

**Tatiana Nogueira:** Tá.

**Raul Sobota:** tipo, a pessoa que não escolheu a oferta, retorna pra oferta, que escolheu e não fez o OTP, vai pro OTP e todas as outras já seria paraa hub.

**Tatiana Nogueira:** Ah, tá bom.

**Raul Sobota:** Mas eu eu só não tá exemplificado aqui,

**Tatiana Nogueira:** Tá bom. Perfeito.

**Raul Sobota:** depois eu posso deixar qualquer coisa.

**Renan Santos:** Mas só um ponto, tá? Isso falando de comunicação.

**Raul Sobota:** Isso.

**Renan Santos:** Então a gente vai mandar uma comunicação pro cliente onde o link que ele vai clicar.

  
  

### 00:09:56

  

**Renan Santos:** Se ele não não escolheu oferta, cai para oferta. Se ele não fez o TP ainda, também cai para oferta. É e para ele ser redirecionado para TP. E se ele já fez os dois, eh, daria para mandar o link da Hub. Só que aquela outra opção de login, tá? Tipo, ah, foi lá pelo lead form, foi redirecionado pro login, foi pro das deu alguma sorte, conseguiu chegar aqui, ele vem no processo normal que é redirecionando e tal, ele não cai na hub nesse processo, né? Tá só nas comunicações.

**Tatiana Nogueira:** Não, tudo bem. Eu só queria validar com o Raul se era esse comportamento sugerido mesmo e já deixar aqui

**Renan Santos:** Вот

**Tatiana Nogueira:** pro time como um parêntese aqui do refinamento para essa eh para essa nem iniciativa, né, para esse esse essa entrega da hub que ficou faltando ali pra gente também refinar depois tecnicamente e já saber aqui então que é só para esse redirecionamento paraa hub é quando ele abandonar a partir dos componentes.

**Mateus Alcova:** Aproveitando esse tópico, galera, que a Tati trouxe aí, eh, de abandonar a nossa jornada e depois voltar aí direto paraa hub. Hoje a tela redirecionamento, ela é um, ela tem um papel, né, de resgatar a lap do usuário a logado e quando ela resgata, ela manda diretamente para pro processando dados.

  
  

### 00:11:13

  

**Mateus Alcova:** Talvez daria para o que que vocês acham de colocar essa regra nessa tela? Eh, onde a gente validaria se o usuário eh no no step dele tá acima de de oferta, cai na hub. Caso contrário vai paraa oferta. Que que vocês acham?

**Tatiana Nogueira:** É que tem o cenário,

**Renato Filippelli:** Ja.

**Tatiana Nogueira:** os outros também, né, de TP, não é só a oferta.

**Ronaldo Dias:** Eu

**Mateus Alcova:** É,

**Gustavo Bertolino:** Você

**Mateus Alcova:** tem OTP também. Então, acima de OTP. É bom,

**Tatiana Nogueira:** Tá bom.

**Mateus Alcova:** bom ponto, Tati. Perfeito. Acima de OTP cai na hub. Caso contrário,

**Ronaldo Dias:** v,

**Mateus Alcova:** continua o fluxo. A gente pode validar pr contas também, né? Questão do lead e mais espaço para ele prosseguir, né? Nice.

**Ronaldo Dias:** mas eu acho que isso é bom porque resolve outro problema também.

**Gustavo Bertolino:** fala assim,

**Ronaldo Dias:** Eh, a gente tá com uma dificuldade ali que o time de CRM não consegue configurar uma campanha eh jogando direto paraa hub conta do Laped na

**Tatiana Nogueira:** Acho que eu falei só com a Mari

  
  

### 00:12:18

  

**Mateus Alcova:** Cara,

**Tatiana Nogueira:** disso.

**Ronaldo Dias:** URL. Eh,

**Mateus Alcova:** sério?

**Ronaldo Dias:** o a beta não aceita link dinâmico no

**Tatiana Nogueira:** Eu abri uma trad lá com a Yasmin,

**Ronaldo Dias:** CTA.

**Tatiana Nogueira:** tá? Pra gente ver como contornar isso. Não sei se tem dependência de communication. Por isso que eu coloquei isso como uma prioridade da semana também, pessoal. Ainda bem que você falou aqui, Ronaldo, porque senão a gente entregou a hubir nela, entendeu?

**Renan Santos:** Acho que já contornando,

**Ronaldo Dias:** É,

**Renan Santos:** Tati,

**Ronaldo Dias:** eu acho que a solução do do mate aí contorna o problema.

**Tatiana Nogueira:** Oi. Ah, é? Já resolve.

**Ronaldo Dias:** É,

**Tatiana Nogueira:** Maravilhoso.

**Renan Santos:** já resolve.

**Ronaldo Dias:** mata dois coelhos. A solução acho que é mais simples de implementar porque acho que precisa ver se ele tá vindo do login ou não. Acho que isso é mais complexo e resolve também essa questão.

**Mateus Alcova:** Ага.

**Ronaldo Dias:** Na verdade não precisa nem mexer na comunicação porque vai cair no redirecionando e o redirecionando vai mandar para pra hub.

**Tatiana Nogueira:** Não tinha caído a ficha.

**Mateus Alcova:** Sim,

  
  

### 00:13:06

  

**Tatiana Nogueira:** Top. Tá bom. Você manda lá na trad, por favor,

**Mateus Alcova:** mas eh aí,

**Tatiana Nogueira:** depois. Yeah.

**Mateus Alcova:** galera, tem um ponto também que é sobre isso aí, eh, que é o que eu tinha, acho que a Mari tinha perguntado para mim, né, essa questão se a gente precisa realmente eh, de ter a LAAP na URL para hub. Eu falei: "Olha, eu consigo saber os step, o as lápis do do cliente, só que a gente teria que ter uma tela antes pro usuário selecionar qual proposta ele quer. Então, talvez eh também tenha solução, né, da gente listar para ele. Por exemplo, a gente filtra por auto equity, a tela, né? Filta por auto equity e informa as propostas que ele tem aberto. Aí ele clica e carrega hub. Mas nossa, é muito fácil. Eh, entendeu, Raul? Eh, tipo uma listagem anterior a hub que lista de acordo com produtos.

**Renato Filippelli:** Na prática a gente não vai ter mais de uma lap, né?

**Mateus Alcova:** É

**Renato Filippelli:** Ela se resolve ali dentro,

**Mateus Alcova:** exato.

**Renato Filippelli:** mas acho que quando a gente incorporar outros produtos pode fazer sentido.

  
  

### 00:14:15

  

**Mateus Alcova:** Boa. Mas fecharam. Então,

**Tatiana Nogueira:** Vai fara

**Mateus Alcova:** a gente vai para essa talvez para sua solução aí inicial do redirecionamento aí. Eh, que quer dizer que o usuário já avançou, né? Se ele passou de OTP eh e voltou no redirecionamento, quer dizer que de alguma forma

**Tatiana Nogueira:** Bom, M.

**Renato Filippelli:** Só fiquei com uma dúvida nesse não sei se eu posso continuar,

**Mateus Alcova:** ele

**Renato Filippelli:** Pat. Eh, se o usuário não tá autenticado, ele vai, a gente chama o componente de widget de

**Tatiana Nogueira:** Isso. Ele cai da onde ele parou.

**Renato Filippelli:** OTP.

**Renan Santos:** É login hoje.

**Tatiana Nogueira:** Não.

**Mateus Alcova:** não, não.

**Tatiana Nogueira:** Hum. Yeah.

**Mateus Alcova:** Ô, Renato, ele vai ele vai paraa Alf. com refer da URL que ele tava. Então ele loga lá em Alf, depois ele volta graças a esse refer na URL, eh, para onde ele parou, entendeu?

**Gustavo Bertolino:** Quando você fala alto e é a tela. tela de login ou é o refresh token que vai rodar ali por

**Renan Santos:** É, loginhos.

**Mateus Alcova:** login.

  
  

### 00:15:17

  

**Mateus Alcova:** Só que aí é um outro ponto também muito importante que a gente não pode esquecer,

**Gustavo Bertolino:** trás.

**Mateus Alcova:** foi implementado o refresh token. Eh, mas de alguma forma esse refresh token também tem uma validade ali, né? Eh,

**Gustavo Bertolino:** Uhum.

**Mateus Alcova:** então eu tô falando nesse último caso, né, que o nem o refresh token é mais válido, né? Aí a URL que ele tá,

**Gustavo Bertolino:** Sim.

**Mateus Alcova:** ele vai paraa ALF com referir, aí ele loga lá em Alf e volta para onde ele parou.

**Ronaldo Dias:** É, o mais provável é que esteja o fluxo que o Renan mandou ali, né? Sei lá, comunicação, reengajo ele, aí ele vai pro redirecionando.

**Mateus Alcova:** Isso.

**Ronaldo Dias:** Redirecionando vai tomar um 401 ali que o token inspirou, vai jogar pro barra alf e aí mandando o

**Mateus Alcova:** Aham.

**Ronaldo Dias:** referando.

**Renato Filippelli:** Eu

**Mateus Alcova:** Isso mesmo.

**Ronaldo Dias:** Aí quando ele logar, ele volta pro redirecionando e o redirecionando vai nesse caso muito provavelmente jogar ele para hub, né? Dependendo do step que ele tá, né?

**Renato Filippelli:** quero causar mais uma porfa de novo.

  
  

### 00:16:16

  

**Renato Filippelli:** Eh, Kido, nessa parte JTP ALF, eu eu tô vendo a gente fazer mais uma coisa, duas em dois componentes diferentes, né? ou a minha visão tá errada, porque a gente tem um componente de OTP que a gente pode utilizar para validação de de clans e reautenticar o cliente. E a gente tem o o Alfre, que hoje é usado para login créditas como um todo, né? Eh, eu não sei se tá faz sentido realmente a gente continuar usando dois ou se isso deveria estar no edit, sabe?

**Renan Santos:** Complementando a dúvida aí pro pro KO responder, eh, a o ATP hoje eu consigo usar para autenticar? Se eu se eu cair na tela dele com usuário sem token não autenticado, ele faz autenticação, ele manda o porque assim, qual que é o ponto, né? O ATP hoje para validação de dados, ele já tem o e-mail, ele já envia automático. Quando eu caio na tela o token, a pessoa só coloca o token, não, desculpa, o código, a pessoa só coloca o código. Nesse cenário, a pessoa cairia na tela do ATP sem ter e-mail, não teria de onde pegar o e-mail. O ATP tem essa opção hoje da pessoa preencher o e-mail dela, eh, receber a o código, imputar o

  
  

### 00:17:29

  

**Thiago Kido:** Cara, não tenho certeza,

**Renan Santos:** código.

**Thiago Kido:** mas eu acho que não.

**Renato Filippelli:** Acho que base na lápia, né? Ou no token, não sei dizer, mas ele parte de algum

**Renan Santos:** Se passar a láp,

**Renato Filippelli:** lugar.

**Renan Santos:** ele vai pegar o e-mail da lapar o código para aquele e-mail da

**Ronaldo Dias:** É,

**Renan Santos:** lap.

**Ronaldo Dias:** a gente joga primeiro no redirecionando para montar o pelos widget, né,

**Renan Santos:** Aham.

**Ronaldo Dias:** para montar o RL do widget com a lap. Aí eu acho que é com base nessa lap deve fazer as coisas. Então, se você só cai lá deslogado,

**Renan Santos:** É porque um usuário não isso,

**Ronaldo Dias:** você não sabe qual que é a lap, né?

**Renan Santos:** um usuário não autenticado, zero autenticação, eh, eu não consigo pegar nem o a lápis. Eh, um usuário que o token inspirou,

**Renato Filippelli:** Mhm.

**Renan Santos:** talvez até dê, você consegue usar o token antigo dele e tal, talvez até funcione, não sei se se deveria funcionar, mas aí não teria como usar o TP nesse caso. O TP teria que ser eh independente nesse sentido, né, pra pessoa poder logar, né? E aí a gente ainda cai no problema de que é o mesmo problema do login, inclusive, tá?

  
  

### 00:18:21

  

**Renan Santos:** Eh, a pessoa imputa o e-mail dela, ela pode colocar um e-mail que não é da conta da comunicação que ela recebeu. Isso pode acontecer, tá? Porque a pessoa, a gente tem um problema hoje de cadastro na Creditas que a pessoa não sabe que ela tá se cadastrando. Então, óbvio que o ATP ajuda, né? Mas muita gente não sabe que ela ela ela passou pelo L for,

**Thiago Kido:** Eu

**Renan Santos:** a gente gerou um cadastro, ela não sabe que ela tem um login porque ela não tem uma senha, não tem nada. Então quando pede o e-mail lá no início, a pessoa nem sabe, sabe? É um problema,

**Renato Filippelli:** Bom,

**Renan Santos:** um problema relacionado a isso, né?

**Renato Filippelli:** não, mas acho que de fato por hora a gente não consegue absorver em OTP, mas vale a gente deixar isso na na mente aí.

**Thiago Kido:** posso posso Posso tirar uma uma dúvida rapidinho? Eh, tem um ponto do componente de vistoria que eu acho que a gente até tinha aberto uma traduida. do componente de vistoria, o cara só consegue fazer tirar as fotos, eh, porque o iframe só funciona se ele tiver no celular dele. Então, se ele começar a jornada ali pelo de vistoria, pelo desktop, o que o pessoal tinha pensado inicialmente era ter uma tele, um Qcode que direcionasse ele pro pro celular, né?

  
  

### 00:19:38

  

**Thiago Kido:** Eh, eu lembro que no final não tinha ficado definido para onde que seria direcionado esse Q code,

**Renan Santos:** M.

**Thiago Kido:** mas pensando que de repente seria o melhor direcionar para essa hub. Eh, mas acho que ele acaba caindo nesse mesmo problema que a gente estava discutindo agora, né, que ele precisaria tá tá logado

**Renan Santos:** Ele vai ter que logar de novo. Se ele começou pelo desktop, ele vai cair no celular e não vai ter login. Ele vai cair no link ali, vai ser redirecionado pro login e tem que logar. O login é password. O Marcelinho até mandou ali, né? Então ele é colocar o e-mail, ele recebe o código, imputa o código, acabou o processo de login, ele vai redirecionado pra tela do redirecionando lá, tá? Eu teria teria isso mesmo na fresuária.

**Tatiana Nogueira:** É,

**Renato Filippelli:** Aí mandei ação errada.

**Tatiana Nogueira:** é, não, eu só ia falar. Ah, era, era para baixo,

**Renato Filippelli:** Não.

**Tatiana Nogueira:** né? Eh, não, eu só queria ter avisado antes, mas não deu tempo. Não sei se deixaram falar. Eu tenho que sair para uma outra reunião agora.

  
  

### 00:20:37

  

**Tatiana Nogueira:** Tem algum ponto que vocês que é importante eu tá aqui para alinhar ou ou não? Qualquer coisa, Renan, depois você me repassa, tá? E aí, Mateus, sei que já tá todo aí. com essa frente de ah, depois você faz a gentileza de criar dentro do époco aí da hubo do dessa sugestão que você deu. Acho que com essa gravação aqui já ele já cria

**Mateus Alcova:** Aham. Pode deixar.

**Renan Santos:** A Mari tá,

**Tatiana Nogueira:** fechado.

**Mateus Alcova:** Beleza.

**Renan Santos:** a Mari tá puxando já o spike desse épico que vai anotar já para concluir também esse ponto,

**Tatiana Nogueira:** Ah, pode ser também.

**Renan Santos:** tá?

**Mateus Alcova:** Verdade.

**Renan Santos:** Da sugestão do Mus.

**Tatiana Nogueira:** Tá bom, tá bom. Vou lá. Valeu, gente.

**Renan Santos:** Boa. Eu mandei uma mensagem aqui, mas é uma treal quiser continuar aí. Pode ficar à

**Raul Sobota:** Boa.

**Renan Santos:** vontade.

**Raul Sobota:** Fechou. Posso passar então para aquele ponto do cenário quatro lá, Renan, que é aquele da trad.

**Renan Santos:** Ah, pode

**Raul Sobota:** Vamos lá,

**Renan Santos:** ser.

  
  

### 00:21:36

  

**Raul Sobota:** então. Por favor, me complemente aí se eu não se eu não passar por todos os pontos. Mas a princípio é é o seguinte. Quando o lead chega no final do fluxo, então passou passou pela tela de Pix, eh, redirecionado para hubagem aqui e o comportamento vai variar dependendo da existência ou não de tarefas no backoffice. Então, como que como que seria isso? Eh, com uma tarefa de backoffice pendente, a mensagem é essa daqui, que as informações estão em análise e vamos avisar sobre as próximas ações. Quer falar, Renato?

**Renato Filippelli:** Eu não sei se eu fui antecipado ou não, mas tem contrato já aí, né? Assina contrato, né? Depois de Pix.

**Renan Santos:** Depende.

**Mateus Alcova:** Tem as políticas ainda, Renato, né?

**Renan Santos:** Depois de Pix, a gente tem no customer,

**Mateus Alcova:** M.

**Renato Filippelli:** Ah, tá.

**Renan Santos:** política de contrato.

**Renato Filippelli:** Perdão. Beleza. Beleza.

**Renan Santos:** Se elas passarem, aí tem contrato.

**Renato Filippelli:** desculpa.

**Raul Sobota:** É boa. Então, eh, mas acho que tem tem a ver com isso daqui. Então, com alguma tarefa que ainda tá rolando, a gente deixa um pouco mais aberto falando que vamos avisar sobre as próximas ações e se não tem nenhuma tarefa de backoffice, já é uma abordagem sobre a sobre o contrato em si.

  
  

### 00:23:01

  

**Raul Sobota:** Então, suas informações estão em análise. Aguarde em tela e vamos avisar quando o contrato estiver pronto. Aí aqui tem acho que um ponto que o Renan tinha colocado que em ambos os casos há esse pulling e que quando detecta alguma atualização ou a gente libera a tarefa na timeline. Então, por exemplo, aqui a gente identificou que tem alguma coisa que precisa ser ajustado ou uma nova tarefa. Então, a gente eh atualiza ou a gente atualiza o texto do header paraa próxima ação. Então, deu o pulling aqui, a gente viu que agora o contrato, a gente tava falando aqui que a gente vai avisar quando o contrato estiver pronto. Então, quando ele tiver pronto, atualizou, ele já vai para aquela mensagem de eh assine o contrato e receba seu crédito. Então essa que é a as mudanças aqui quando atualiza

**Renato Filippelli:** Eu acho que a gente não tem como diferenciar essas duas telas, cara. Que que seria na prática, se suas informações estão em análise, seria a política rodando, né? E da direita, qual que é a diferença para mim?

**Renan Santos:** Não, não, não só a política rodando, né? O backofice ele conta como uma análise que também tá em andamento, né? O ponto é que a análise do Beovs ela tem um tende a ter um prazo maior, porque ela depende de um ano, depende de de disponibilidade, não é qualquer horário.

  
  

### 00:24:24

  

**Renan Santos:** Enquanto uma análise política, uma análise que tá rodando de forma automática, ela em teoria mais instantânea, né? Ela vai levar, sei lá, com uns minutos ali só.

**Renato Filippelli:** M.

**Renan Santos:** Acho que acho que a diferença da esquerda seria uma tarefa que uma um momento em que eu dependo de bef,

**Renato Filippelli:** Tem um análisis standing,

**Renan Santos:** tem uma análise pendente. Então eu nem rodei,

**Renato Filippelli:** né?

**Renan Santos:** eu nem cheguei no Norc nesse cenário. Nesse cenário eu ainda tô com uma análise pendente manual. Eh, de novo, pode ser que em algum momento backoffice seja IA e seja automático, não dependa de um ano, desde que a IA consiga concluir a análise. Pode ser, tende a ser mais rápido, mas hoje a gente depende unicamente de uma ação humana. Então, fora do horário comercial, no final de semana, por exemplo, pode demorar mais. Eh, e durante o horário normal vai demorar o tempo de, sei lá, de chegar essa tarefa para alguém, alguém atender a tarefa. Então, ele não é tão instantâneo quanto o da direita, onde eu não tenho tarefas de costo pendente. Acho que isso que é o que muda, tá? Aí no da no da direita faz sentido eu incentivar o usuário a ficar em tela, porque eu sei que em minutos, em alguns minutos, provavelmente ele vai ter um retorno.

  
  

### 00:25:31

  

**Renan Santos:** No da esquerda a gente não tem muito prazo, né? A gente não tem muita noção de tempo que levaria para para levar.

**Renato Filippelli:** Hum. Cara, eu entendi com tarefa backoffice, mas como que o sistema vai saber que não vai ter pendência na política? Eh, esse é só meu minha dúvida. Não sei se vale a pena estressar isso, mas com com tarefa, beleza. Eh, mas a o tarefa de backofice, ela só criada quando a política executa,

**Ronaldo Dias:** Eu

**Renato Filippelli:** um final de uma execução de política é um resultado, né? Eu não tô achando que a gente vai conseguir ter a tempo essa informação.

**Ronaldo Dias:** eu tenho um ponto parecido aqui também com com do Renato, que é as políticas tendem a se resolver de forma rápida, mas num mundo em que a gente não tem fallback, eh, eu não descartaria um lead porque ficou dando erro numa política, sabe? Acho que a plataforma ali tem casos que a gente segura uma execução de política por até umas 2 horas. Aí não tem como a gente saber se vai levar 10 segundos ou 2 horas para um caso de retentativa mais esprudo mesmo. E aí a gente vender pro cliente que vai esperar em tela, pode ser arriscado, pode gerar uma experiência ruim dele ficou, pô, foi meia hora que eu tô aqui na tela e não não muda, sabe?

  
  

### 00:26:55

  

**Renan Santos:** É, no cenário atual, eh, a gente não passa de 2 minutos, né? Porque a execução da política, se ela não tiver retorno em 2 minutos, a gente cancela. O le vai ser descartado. No cenário futuro, eu concordo que não faz descartar, não vai descartar, né? Mas eu tenho uma resposta. Depois de 2 minutos, eu tenho uma resposta que daí é a mesma questão daquele timer que a gente tem lá, né? Eu posso rodar um timer aqui por 2 minutos, por exemplo. Aí o Raul tem que ver se vale se tem uma forma de adaptar, né? Um timer aqui na tela. Talvez não, tá? Eh, e esse timer teria um retorno no final das contas.

**Renato Filippelli:** Mas a gente não não é 2 minutos não, Renan. Eh,

**Renan Santos:** até 2 minutos,

**Renato Filippelli:** o primeira execução,

**Renan Santos:** né?

**Renato Filippelli:** a gente tem vários fallbacks em toda a camada de

**Ronaldo Dias:** Não.

**Renan Santos:** Ah,

**Renato Filippelli:** arquitetura.

**Renan Santos:** eu tinha entendido que era dois no total que a gente esperava, porque o 2 minutos,

**Marcelo Rodrigues (Marcelinho):** é dois por

  
  

### 00:27:42

  

**Renan Santos:** na verdade, é 1 minuto e meio do 10 que a gente fala, né? E dentro do 10 que tem as execuções.

**Marcelo Rodrigues (Marcelinho):** execução.

**Renan Santos:** Se ele levar um minuto, se o se levar 1 minuto e meio, o 10 já retorna, né?

**Ronaldo Dias:** Mas, por exemplo, documentoscopia, a gente acho que pode levar até uns 15 minutos. Isso a gente não tá.

**Renato Filippelli:** Bom ponto.

**Marcelo Rodrigues (Marcelinho):** É isso. A gente não controla mesmo.

**Renato Filippelli:** Так.

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** Assim assim,

**Renan Santos:** boa.

**Marcelo Rodrigues (Marcelinho):** a gente pode colocar no workflow, tá? Mas é questão de parametrização. Você pode falar:

**Renan Santos:** Aqui.

**Marcelo Rodrigues (Marcelinho):** "Não, olha, não voltou a política, deixa quieto. No próprio orquestrador você pode dar bypass nisso. Mesmo que voltar, eu simplesmente ignoro e já tô lá na frente.

**Renan Santos:** Boa. É, acho que tô entendendo que talvez o aguardar em tela seja um problema ali, né, que vocês estão comentando. Valeria um mesmo texto,

**Renato Filippelli:** É sim.

  
  

### 00:28:25

  

**Renan Santos:** valeria pros dois

**Ronaldo Dias:** Eh Yeah.

**Renan Santos:** cenários.

**Marcelo Rodrigues (Marcelinho):** É que assim, tem que tomar

**Renato Filippelli:** E talvez uma notificação pro cliente voltar quando de fato executar o processo,

**Marcelo Rodrigues (Marcelinho):** cuidado,

**Renato Filippelli:** né? Perdão,

**Marcelo Rodrigues (Marcelinho):** não, só tem que tomar tomar cuidado com aquele caso que, tipo, teve um atrasinho ali,

**Renato Filippelli:** Marcelinho.

**Marcelo Rodrigues (Marcelinho):** eh, cara, tá só pendente no orquestrador passando, sabe? E aí eu não tenho step ainda de usuário. O que que eu vou mostrar na tela? Eu tenho algum outro carregamento rápido assim, uma telinha de loading ou vou acabar mostrando essa tela sempre? Aí vai ser ruim a gente mostrar essa tela aí,

**Ronaldo Dias:** Ah, mas acho que quando tem carregamento rápido é melhor manter os loadings,

**Marcelo Rodrigues (Marcelinho):** ó.

**Ronaldo Dias:** né? Porque aqui, tipo, não fica claro pro usuário, ele vai ter menos paciência de esperar aqui do que ele teria no load, eu acho.

**Marcelo Rodrigues (Marcelinho):** Não,

**Renato Filippelli:** M.

**Marcelo Rodrigues (Marcelinho):** mas o mesmo problema. Como é que eu sei se é rápido devagar,

  
  

### 00:29:15

  

**Ronaldo Dias:** É.

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** É. É porque vai, por exemplo, o validação de dados bancários. Depois que você preenche o dado bancário, ele roda um loading rápido interno do componente. Acho que eu não lembro quantos segundos estão lá,

**Marcelo Rodrigues (Marcelinho):** Mhm.

**Ronaldo Dias:** sei lá, 30 segundos, né? E ali se deu tudo certo, ele dá um retorno ali. Esse eu acho que é um tipo de caso que vale um loading. É melhor do que jogar para cá, porque eu acho que lá é mais claro pro usuário de que, ah, vai levar até uns 30 segundos aqui, tá acabando o tempo, daqui a pouco eu tenho uma resposta. Aqui fica muito em aberto, não sei se é 1 minuto, 2 minutos, 5 minutos,

**Renan Santos:** é que são coisas diferentes,

**Ronaldo Dias:** meia hora.

**Renan Santos:** né? O loading dentro do componente é o load do componente. Eh, ali ele tem que controlar mesmo,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** porque ele se tá com load dentro do componente, ele não concluiu a tarefa ainda. O que o Marcelinho trouxe é eu concluí a tarefa de, sei lá, vistoria e ainda não existe a tarefa de Pix pronta para eu fazer.

  
  

### 00:30:12

  

**Renan Santos:** Se bem que esse cenário é difícil acontecer, né, mas o contrário, por exemplo, eu terminei a tarefa de Pix, mas ainda tá, sei lá, rodando ainda uma uma análise que vai talvez liberar a tarefa de vistoria. E ela não existe ainda, não existe a tarefa. Então o front não tem tarefas de usuário para completar, mas também não tá numa fase em que eu tô aguardando já tipo alguma coisa, sabe? Eh, mas eu para mim a gente deveria evitar esse cenário mais até do que tratar, sabe? Quando eu não eu não deveria ter o front aguardando tarefas de de usuário, tá? Eh, ele deveria já saber quais são as tarefas de usuário. Ã,

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** é melhor do que colocar o assim.

**Marcelo Rodrigues (Marcelinho):** mas não, mas aí tem que tomar cuidado, R, porque assim, do ponto de vista do workflow, quando você fala, ah, pode fazer isso aqui tudo, ele abre um monte, ele abre um monte de teste que você faz em paralelo. Aí quem segura é o front.

**Renan Santos:** Certo.

**Marcelo Rodrigues (Marcelinho):** Agora tem casos que eu não posso rodar isso aqui, que preciso rodar uma política antes, ela é intercalada. Aí rodei essa política, ela terminou e voltou ou esperou um resultado.

  
  

### 00:31:14

  

**Renan Santos:** É que para mim só se fosse um cenário que, tipo, workflow dá um por um, sabe? Tipo, tô com oferta, workflow ainda não me falou qual que é a próxima etapa. Aí eu termino a oferta e eu espero workflow para m falar agora você vai para TP. Se o controle ficasse 100% no workflow, que a gente conversou ano passado até, né, se workflow deveria ter o controle total individual ou se ele deveria ter várias opções. Eh, hoje a gente sempre tem várias opções, sempre não, né? A gente vai pode ter um cenário, né? Mas a gente nunca depende do orquestrador a princípio para saber qual que é a próxima tarefa, porque ele já liberou todas lá no início, sabe? Se eu tiver um cenário em que a próxima tarefa depende do orquestrador processar algo para me passar, aí eu concordo. A gente precisa de uma tela temporária para eu colocar ali, sabe? Porque não é nenhum componente carregando na já concluiu. Eh, e eu nem tenho o próximo componente ainda para acionar. Aí sim precisaria. A gente só não tem esse cenário hoje ainda. Eh, tô tô tentando pensar se vistoria aconteceria, cara. Mas a porque a vistoria tem aquele esquema de a tarefa não existe ainda enquanto tá rodando a política de

  
  

### 00:32:05

  

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Renan Santos:** isenção. Eh, só que aí eu preciso dar aquele azar de chegar até o final da esteira depois do Pix e ainda não ter concluído a análise, sabe? dividir

**Marcelo Rodrigues (Marcelinho):** Então não precisa dar tanto azar assim.

**Renan Santos:** isenção.

**Marcelo Rodrigues (Marcelinho):** É a política que mais demora hoje e a gente vai tirar lá da linha de frente ali do proposal, né?

**Renan Santos:** Isso. Mas daí a gente, é o que a gente falou, o qual que é o tempo máximo? Eh, 1 minuto e meio ou 2 minutos, que é o que a gente mudou lá da última vez, né? O usuário teria que refazer todo o processo em 2 minutos. Hoje é um pouco provável que em 2 minutos ele consiga fazer dooscopia, biometria, dados acionais e Pix,

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Renan Santos:** apesar de dados acionais ser só uma passagem ali, sabe? Mas não dá para descartar que pode acontecer se a gente aumentar o tempo, se tirar uma etapa.

**Marcelo Rodrigues (Marcelinho):** Что?

**Renan Santos:** Então pode acontecer. Aí a gente tem que decidir ali que que eu faço. Se chegar lá no final e ainda não concluiu, eu fico esperando.

  
  

### 00:33:03

  

**Renan Santos:** E acho que a gente conversou, né, Raul? E a ideia era ficar se esperando, pelo que eu lembro lá do espera a análise terminar de rodar, mas seria essa mesma tela ou enfim, seria seria hub, mas talvez com uma informação diferente, sabe?

**Marcelo Rodrigues (Marcelinho):** Exato. Porque aí o que acontece, se a gente joga na tela de espera até a pessoa perceber que ela tem que fazer vistoria para depois rodar a tarefa de backofice, ainda que ela não vai ser liberada enquanto terminar a vistoria. Aí vai lá pra frente,

**Renan Santos:** É, e el e ela não vai saber,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** né? Porque ela cairia nesse cenário que a gente trouxe aqui de tipo vistoria, o layout ainda não ainda tá ali, né? Mas não teria ali o análise de garantia que é o da mistoria, ele não estaria ali e estaria aquele texto em cima,

**Marcelo Rodrigues (Marcelinho):** Iso.

**Renan Santos:** vamos avisar sobre as próximas ações. Aí é o loading que o Raul falou, se a tela continua em loading, enquanto o usuário tá nessa tela,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** eu sei que concluiu ali a isenção de vistoria e deu não isento, então ele tem que fazer a análise.

  
  

### 00:33:51

  

**Renan Santos:** Aí eu mudo o texto do header para tipo, ó, sei lá, sua próxima etapa, acho que aqueles outros textos que a gente tinha em cima ali, que é continuar seu processo enviando as fotos do seu carro, por exemplo, apareceria isso, certo? Mas ainda seria hub, não precisa de uma tela de loading adicional. O único ponto é se a gente, se a loading, se a load, se a tela de hubje ela tá clara de que ela tá rodando um polin por trás, sabe? Pro usuário. Mas de qualquer forma, se ele abandonar, a gente tem que se preocupar com a questão da comunicação, né? O usuário pode ser dessa tela sempre. Então, se surgir a etapa de vistoria depois de uma de uma isenção lá, enfim, e o usuário saiu da tela, eu tenho que comunicar ele, tipo, ó, sua próxima etapa aqui é vistoria, uma coisa do tipo, sabe?

**Marcelo Rodrigues (Marcelinho):** É, mas eu acho que não vai ter zica não. Dá para pensar aqui o transitório em paralelo mesmo, como você falou, né? Então acho que pode seguir assim, cara. Depois a gente resolve com aquele socket io lá e vamos

**Renato Filippelli:** É,

  
  

### 00:34:44

  

**Marcelo Rodrigues (Marcelinho):** embora.

**Renato Filippelli:** eu ia sugerir de fazer menos é mais, ou seja, tentar reduzir os corpo aqui pra gente medir evoluindo. Aí para mim vai trazer mais complexidade diferenciar esses dois. Aí e eu iria para um caminho mais simples,

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Renato Filippelli:** de unificar, né? E aí a gente medir de fato e se entender se faz sentido separar com casos reais a gente volta e faz uma uma adaptação.

**Mateus Alcova:** Boa. Eh, um adendo só sobre eh que o Renato falou aí também. Eh, eu acho que na hub ali, ó, sem a tarefa de backoffice pendente, talvez eh se o usuário cair nessa tela, cara, seria bom ter uma animação ali, né, no no azul, né, tipo um negócio piscando, indicando que é tem algum pulling, tá fazendo, né? Porque meu medo é o usuário dropar quando quando cair nessa tela, sabe? que eu não vê nada de loading nem nada, chance de drop é alta, sabe? Ou Ah,

**Raul Sobota:** ia falar que,

**Mateus Alcova:** falei

**Raul Sobota:** pô, meu sonho aqui, se a gente conseguir uma uma interação,

**Ronaldo Dias:** Uma bolinha piscando aí,

  
  

### 00:35:56

  

**Raul Sobota:** alguma coisa que a gente consiga representar isso,

**Renan Santos:** 2

**Mateus Alcova:** não consegue,

**Raul Sobota:** tipo aquela,

**Mateus Alcova:** cara.

**Ronaldo Dias:** ó. Pega a bolinha azul ali,

**Raul Sobota:** é,

**Mateus Alcova:** Consegue.

**Ronaldo Dias:** ó.

**Raul Sobota:** sabe uma do tipo a do do iFood,

**Renan Santos:** Bota Czinho.

**Raul Sobota:** né, enquanto tá rolando as tuas solicitação,

**Renan Santos:** M.

**Mateus Alcova:** É fedoutal.

**Raul Sobota:** ele fica tipo É,

**Mateus Alcova:** É, não,

**Raul Sobota:** exato.

**Mateus Alcova:** com certeza,

**Marcelo Rodrigues (Marcelinho):** Faz um minigame aí,

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** ó. Aproveita o Cloud C.

**Raul Sobota:** É.

**Marcelo Rodrigues (Marcelinho):** Só o minigame aí que

**Mateus Alcova:** Pô, velho, CSS anime tá aí desde 1995.

**Marcelo Rodrigues (Marcelinho):** parrinha

**Raul Sobota:** Ah,

**Mateus Alcova:** Zero,

**Raul Sobota:** então boa.

**Mateus Alcova:** brincadeira. Eh,

**Marcelo Rodrigues (Marcelinho):** para ele aí,

**Ronaldo Dias:** Так. Yeah.

**Raul Sobota:** Vai He.

**Mateus Alcova:** mas ó,

**Marcelo Rodrigues (Marcelinho):** ó.

  
  

### 00:36:23

  

**Mateus Alcova:** um ponto também, eh, não faria sentido ele ter a cair na tela de loading e passou um minuto aí ele ir para hub. Vocês acham que a chance de dropar, de ir direto paraa hub nesse cenário não é alta? Só uma provocação mesmo.

**Ronaldo Dias:** Eu tenho essa sensação também, viu? Porque é mais, ah, talvez com a animaçãozinha eu mude opinião, mas aqui me parece algo mais estático mesmo,

**Mateus Alcova:** Tá.

**Ronaldo Dias:** né? Não

**Renan Santos:** É, antes até do Raul comentar,

**Ronaldo Dias:** sei.

**Renan Santos:** né, quando quando a gente falou disso, a ideia era justamente mesclar de alguma forma, né, a hubad no momento em que tem esse load ali, sabe?

**Mateus Alcova:** Faz sentido.

**Renan Santos:** Só que o problema é espaço, né? A gente tem teoricamente só esse header ali para colocar esses elementos. Ele pode ser que ele cubra o outros itens e tal.

**Mateus Alcova:** Ja.

**Renan Santos:** Acho que essa que é a dificuldade aí.

**Raul Sobota:** Deixa só ver se eu entendi. Seria então depois que a pessoa completa a última tarefa, não tem mais nada para ela fazer, a gente rodaria o loading até um determinado tempo e só depois disso a gente levaria paraa hubão, tipo, depois do Pixai na HUP.

  
  

### 00:37:30

  

**Raul Sobota:** Essa é a ideia.

**Mateus Alcova:** Isso, isso. H. É. principalmente ali, ó, sem tarefa de backofice pendente, né? Com certeza.

**Raul Sobota:** Aham.

**Mateus Alcova:** Ele roda um minuto,

**Raul Sobota:** Daí aqui lá.

**Mateus Alcova:** é aquele slider lá em um minuto ali. Eh, chegou num minuto, aí a gente informa essa tela aí.

**Raul Sobota:** Aham.

**Mateus Alcova:** Eh, ah, não sei se faria sentido também, né, informar isso aí, né, agora ou

**Raul Sobota:** Tá.

**Mateus Alcova:** faria

**Raul Sobota:** E se rodasse nesse tempo aí a pessoa ela ela do loading, ela iria pr pra próxima ação?

**Mateus Alcova:** isso. Sem cair na hub. Exatamente.

**Raul Sobota:** Seja o contrato nesse caso aqui ou num sei lá numa surgiu a ação

**Mateus Alcova:** É,

**Raul Sobota:** de vistoria, a pessoa iria para essa já de teria essa inteligência ou cairia na hub de qualquer

**Mateus Alcova:** não,

**Raul Sobota:** jeito,

**Mateus Alcova:** ela já iria pra tarefa pendente dela, automático já.

**Raul Sobota:** tá?

**Mateus Alcova:** O próximo passo dela, a ideia, né? A hub é mais um fallback de um minuto, né?

  
  

### 00:38:26

  

**Mateus Alcova:** Pô, usuário aguardou um minuto em tela e não teve nenhum nenhum retorno. Aí a hub vem.

**Renan Santos:** Mas fazendo,

**Mateus Alcova:** Mas

**Renan Santos:** fazendo um ao vivo aqui, Raul, você consegue pegar rapidinho a tela de loading ali e colocar do lado?

**Mateus Alcova:** nossa, seria legal mesmo, velho, pra gente visualizar,

**Renan Santos:** Eu não lembro onde ela tá

**Mateus Alcova:** né, se faria sentido mesmo.

**Raul Sobota:** aqui eu vou pegar num outro arquivo aqui de que ela não tá no

**Mateus Alcova:** M.

**Renan Santos:** só porque porque assim, ó, o o estamos analisando.

**Raul Sobota:** Ah.

**Renan Santos:** Eu não não entendi da onde você pegou só o contexto. Não sei quem quem foi falado aí, mas

**Renato Filippelli:** Perdi o time.

**Raul Sobota:** É processando ou analisando? Caraca, agora eu

**Renan Santos:** pode ser isso aí, ó. Esse aí é o primeiro, porque é isso aí,

**Raul Sobota:** fiquei

**Renan Santos:** estamos analisando seus dados. Esse é o primeiro. Depois a gente vai para uma segunda telinha, que é aquela que a gente printou lá, conversou nas threads, tá? Inclusive a a Mari já implementou lá no no início da esteira,

  
  

### 00:39:14

  

**Raul Sobota:** Aham.

**Renan Santos:** tá? Mas cara, é esse texto aí, ó. Isso aí não pode ficar no header da da hub, tipo título e esse loading e isso pode levar um minuto e ficar rodando na própria hub ali, sabe?

**Raul Sobota:** É, tô pensando aqui porque eu acho que ainda tem o eu entendo o o conceito dos dois assim, eu acho que ainda tem valor aquelas outras. Estamos analisando. Deixa eu pensar.

**Renan Santos:** Mas, por exemplo, eu copiei esse textinho aqui, ó.

**Raul Sobota:** É,

**Renan Santos:** É que ele é outro formato ali,

**Raul Sobota:** vamos, vamos

**Renan Santos:** né?

**Raul Sobota:** pensar, deixa eu duplicar esse

**Renan Santos:** Aí faz uma cópia agora do da esquerda. Isso,

**Raul Sobota:** daí.

**Renan Santos:** ó. Por exemplo, se você pegar esse bloco ali, ó, no lugar desse título ali, você colocar o estamos analisando seus dados, né, que é o texto lá que tá os três pontinhos e o timer fica aí, ó. O timer não é um timer, deixa de ser, ele ficar na no próprio no próprio header aí do Ele não vai ocupar tão tanto espaço, né? Aí não precisa do Vamos avisar porque esse esse é o estado em que ele tá em andamento.

  
  

### 00:40:25

  

**Renan Santos:** Então literalmente estamos analisando seus dados. que é o primeiro. Aí depois que fechar o timer, aí a gente esconde timer, esconde tudo e volta pro texto que tava, que é o texto de pós minuto, sabe? Que na prática vai ser a mesma coisa que eu ter a tela de load e no final redirecionar para cá. A diferença que o loading tá nela, sabe? E aí o que muda só na prática é esse texto aqui, né? Da esse header.

**Mateus Alcova:** Sì.

**Raul Sobota:** E o negócio dos minutos, né?

**Renan Santos:** É, vai deixar mantém esses 2 minutos. Depois que acabar os 2 minutos, daí a gente pode mostrar até aquela outra. Bom, a mensagem que tava ali antes, né? que é te avisaremos nas próximas ações, alguma coisa assim. É que o outro lá, eu não lembro do print, se você tiver fácil,

**Raul Sobota:** Mhm.

**Renan Santos:** Mari, também o link daquela telinha lá, o link da traduma coisa que a gente entregou. Eh, eu lembro que ele tinha um título e um texto falando que receber pro WhatsApp, alguma coisa,

**Raul Sobota:** Ah,

**Renan Santos:** mas na prática é mesma coisa.

**Raul Sobota:** tá.

**Renan Santos:** É o o pós um minuto dela lá,

  
  

### 00:41:17

  

**Raul Sobota:** Deixa eu ver se eu tenho aqui.

**Renan Santos:** sabe? Seria a mesma coisa.

**Raul Sobota:** Deixa eu

**Gustavo Bertolino:** Mas isso é para esperar nesse intervalo de 2 minutos para ver se tem uma coisa de backoffice ali que vai rodar nesse

**Raul Sobota:** ver.

**Gustavo Bertolino:** nesse meio tempo.

**Mateus Alcova:** Não, não, Gu. Eh, tipo assim, eh,

**Gustavo Bertolino:** Угу.

**Mateus Alcova:** ele tá no final da esteira, eh, pós pix ali, ele já iria ir direto paraa hub. Essa é o que o Raul tá trazendo pra gente, entendeu? De nova fitter,

**Raul Sobota:** M.

**Mateus Alcova:** né? Ao invés de processando dados, hoje a gente tem um loading, né? Ela iria direto pra hubo ali aguardando,

**Gustavo Bertolino:** Угуm.

**Mateus Alcova:** né? Aí que veio a provocação de tipo, pô, será que o cara vê a hubi de imediato? Será que eh será que a chance de drop aumenta? Porque ele vai entender que tipo, ah, preenchi tudo e depois eles vão me avisar aqui, então vou dropar, entendeu? Aí que vem a provocação da gente colocar algum load em tela.

  
  

### 00:42:12

  

**Mateus Alcova:** Aí o Renan trouxe essa questão aí também. Ah.

**Raul Sobota:** Mas só para eu confirmar aqui uma coisa, entre as etapas a gente mantém esses loadings. A gente só criaria esse daqui para esse caso quando já completou tudo e a gente quer tá rodando uma análise e tem alguma coisa para acontecer,

**Gustavo Bertolino:** É,

**Raul Sobota:** certo?

**Gustavo Bertolino:** eu entend eu entendi também essa essa mesma esse tive esse mesmo entendimento. Vai rodar alguma coisa ali enquanto essa esses dois minutos tá tá percorrendo ali.

**Raul Sobota:** S sabe por que que eu pergunto isso? Porque entre as etapas você trazer para cá, se a pessoa tá seguindo no sequencial, eu acho que mostrar a hub traria mais confusão se ela não se ela não saiu, sabe? Se ela não dropou e tudo mais.

**Gustavo Bertolino:** Oke,

**Raul Sobota:** Nesse caso aqui, acho que faz muito sentido. Finalizou tudo, a gente quer dar essa visão e e traz meio que o como se fosse um componente do loading para esse header aqui. Mas se em todos os casos fosse loading, tipo se todos os casos, quer dizer, tivesse uma uma visualização de hub assim, acho que ia ficar estranho, tipo, entre cada componente, sabe? Eu acho que manter assim faz mais sentido.

  
  

### 00:43:28

  

**Vinicius Rodrigues:** E se a gente mantém a tela de load ali, essa tela da direita, e quando o load acabar, a gente a gente manda para hubo mais fixo ali.

**Renan Santos:** funciona para mim também, tá?

**Vinicius Rodrigues:** Porque o usuário entendeu, pô, eles não conseguiram analisar tempo, aí leva para uma visão mais detalhada do que tá acontecendo com a mensagem genérica de que tá sendo, que tá em análise.

**Renan Santos:** É o meu ponto de experiência ali, cara, é que sempre que tem pulling, é legal que a gente indique pro usuário que tem alguma coisa carregando, porque se esse, se a gente vai tomar uma ação a partir desse pulling, por exemplo, eu vou trocar o título e botar um botão a hora que eu tiver a opção do botão. Se não tiver um loading explicando que isso vai acontecer, que tem alguma coisa para acontecer, pode só estranha pro usuário, sabe? É mais por isso assim que por isso que eu falei mesmo mesmo a tela estática da hub carregamento de alguma coisa, é importante que ela tenha um loadinzinho, alguma coisa ali. A dificuldade aqui acho que é associar texto, né? Como que o que que eu vou falar para usuário sobre próximas ações, se é imediato, se não é imediato e um pulling. Eh, a gente pode talvez desistir do pulling, cara, se basear só na comunicação, sabe?

  
  

### 00:44:42

  

**Renan Santos:** Mas não, enfim, eu acho que funciona. Resumindo até aqui, né, o que o que a gente conversou, né, acho que da questão das duas telas ali que o Renato falou, acho que fica melhor pegar uma só. Então, não precisa ter diferenciação de texto ali para aqueles casos de precoce, a gente mantém uma. E pro caso do load aqui, acho que funciona também, tá? O load ficar numa tela e depois direcionar para hubad ficar na própria hub. Mas daí ralun só não entendi se o teu se o teu ponto é que o nem depois que terminar o load a gente deveria redirecionar para hubies, deveria continuar naquela tela de aguarde da própria tela de load lá, nesse cenário em que eu vou paraa tela de load. É

**Raul Sobota:** Não,

**Renan Santos:** isso?

**Raul Sobota:** eu digo que na minha visão não faria sentido, por exemplo, entre os componentes que a quando você termina um, ele tem um loading e vai pro pro próximo. Tem alguns loads entre eles, certo?

**Mateus Alcova:** Isso, mas é um load muito besta assim,

**Renan Santos:** Ой.

**Raul Sobota:** Errar.

**Mateus Alcova:** só um load circular no centro,

**Raul Sobota:** Ah, tá. É. Ah, não.

  
  

### 00:45:34

  

**Raul Sobota:** Então

**Mateus Alcova:** só que não, mas ó, eh, sobre esse ponto que você trouxe, tem o processando dados no começo da esteira,

**Raul Sobota:** esquece.

**Mateus Alcova:** que é o quê? Ele cai em redirecionamento, que é onde a gente pega a lap do usuário logado e depois manda direto para processando dados, que é a processando dados que vai entender ali, vai aguardar as políticas até iniciais executarem para ele ter uma oferta.

**Raul Sobota:** Ah.

**Mateus Alcova:** Aí aí entra esse ponto que você de processando dados também, tá?

**Raul Sobota:** Uhum. Não,

**Renan Santos:** Mas entre componentes não tem aquela telinha de load ali com timer.

**Mateus Alcova:** É um ponto que a tela carrega.

**Raul Sobota:** boa.

**Renan Santos:** Verd é só o loading básico

**Mateus Alcova:** Hum.

**Raul Sobota:** Ah, tá.

**Mateus Alcova:** É só um circular,

**Raul Sobota:** Não,

**Renan Santos:** lá.

**Raul Sobota:** era esse o ponto.

**Mateus Alcova:** um load circular. É meio besta

**Raul Sobota:** Era esse o ponto que que entre esses, entre esses,

**Mateus Alcova:** mesmo.

**Raul Sobota:** se tipo a gente não mostrasse um load, fosse paraa hub, eu acho que ia ficar meio estranho,

**Mateus Alcova:** Ah,

  
  

### 00:46:19

  

**Raul Sobota:** porque a pessoa tá seguindo ali.

**Mateus Alcova:** não é. Putz,

**Renan Santos:** É, tá certo.

**Raul Sobota:** Mas nesse caso aqui,

**Mateus Alcova:** total.

**Raul Sobota:** eu acho que acho que beleza, só a gente fechar como que ficaria essa essa abordagem e o comportamento, né? Então vocês falaram ali, tipo, ah, entra no cai no load, depois de um minuto ele vai para pra hubo aqui a cadê, mudando a comunicação ou já cairia direto? Acho que é só decidir isso, né?

**Mateus Alcova:** Aha.

**Renan Santos:** Isto.

**Raul Sobota:** Tá.

**Renan Santos:** Что?

**Raul Sobota:** E deixa aqui, desse aqui, deixa eu só, deixa eu só ver se eu entendi. Então isso aqui a gente nem precisaria mais dessa diferenciação aqui de com ou sem tarefa de backups pendente. Em ambas a gente vai mostrar isso daqui que ele fica mais genérico e engloba os dois, né? Avisar sobre as próximas ações, independente se é o contrato ou se é uma etapa que a gente tava avaliando se precisa ainda. É isso.

**Renan Santos:** É

**Raul Sobota:** Boa. Então já vou tirar essa daqui,

**Renan Santos:** isso.

**Raul Sobota:** tá?

**Vinicius Rodrigues:** Qual que era o argumento para não para não manter as duas telas?

  
  

### 00:47:20

  

**Vinicius Rodrigues:** A diferenciação ali?

**Raul Sobota:** Deixa eu voltar aqui.

**Renan Santos:** Ah, teve alguns, cara.

**Vinicius Rodrigues:** Não,

**Mateus Alcova:** a dificuldade,

**Vinicius Rodrigues:** mas não saber a gente sabe,

**Mateus Alcova:** eu acho, de saber,

**Renan Santos:** Eh,

**Mateus Alcova:** né,

**Vinicius Rodrigues:** né? Porque dá para saber se é tesque ou tesque de backofice, que é o que é o critério,

**Renan Santos:** acho que o principal foi simplificação,

**Vinicius Rodrigues:** né?

**Renan Santos:** tá? A gente simplificar agora, deixar só genérico e aprender com genérico primeiro antes de eh decidir especificar para outros cenários assim, sabe?

**Vinicius Rodrigues:** Não, perfeito.

**Renan Santos:** Eh, porque na prática a gente não tem certeza nem de que no caso da direita o contrato vai ser gerado, tá? Até tava falando com a R sobre isso, né, que a gente tá falando ali tipo: "Ah, vamos avisar quando o contrato estiver pronto, mas no fim das contas a gente não sabe, cara, pode cair na política de de formalization análisis lá,

**Gustavo Bertolino:** M.

**Renan Santos:** não vai ser instantâneo, não vai gerar o contrato, ele vai ter que cair num refluxo ou no caso atual não vai ser cancelada a vai ser descartada a proposta, então não dá para ter certeza.

  
  

### 00:48:13

  

**Renan Santos:** Acho que vale a ideia mais seria simplificar com o texto da esquerda, um dia genérico. E aí é o risco, vamos dizer assim, da gente ter um drop na tela um pouco maior, porque a gente não tá pedindo para pessoas ficar em tela nem nada do tipo, sabe? Eh, e aí a gente resolveria esse problema do drop com comunicação. Se a pessoa chegar até ali cair, a gente comunica ela sobre quando tiver pronto o processo. Então, se o contrato estver pronto, ela vai receber uma notificação, uma notificação, não, né? recebeu uma mensagem de WhatsApp, e-mail, sei lá, comunicação dizendo que o contrato tá disponível para assinatura ou se der algum problema, for refluxo ou algo do tipo, daí receberia comunicação relacionado refluxo.

**Raul Sobota:** Só tirar aqui. Tem uma dúvida aqui nessa.

**Renan Santos:** Ela

**Raul Sobota:** Acho que nesse ponto que o Renan falou que às vezes pode acabar demorando ou pode ser que nem aconteça, eu fico pensativo quanto a esse a essa essa barra de de progresso aqui, porque beleza, deu os minutos ali, ela some ou ela ela começa a rodar de novo.

**Mateus Alcova:** É,

**Renan Santos:** por padrão sobe, né?

**Mateus Alcova:** hoje ela só me mostra hoje o que a Maria acabou de implementar, eh, a nova mensagem, né, R, que é basicamente uma bundança de layout ali mesmo e com um textinho

  
  

### 00:49:22

  

**Raul Sobota:** Ah.

**Mateus Alcova:** falando que por trás a gente tá fazendo o pém, mas eu não lembro a mensagem exata,

**Raul Sobota:** Aham. É que é que nesse caso eu ficaria estranho daí eu acho que na na

**Mateus Alcova:** mas é

**Raul Sobota:** hubí melhor é que ele tá é aqui

**Mateus Alcova:** total. Aíou de novo pra outra tela, né? Meu

**Raul Sobota:** faz mais sentido esse ó estamos continuando avaliando,

**Mateus Alcova:** Deus.

**Raul Sobota:** em breve vamos eh como que é vamos te avisar sobre as próximas ações, mesmo que fique piscando ali, mas a barra eu acho que ela dá essa impressão que, tipo, cara, vai isso aqui vai concluir e e vai ficar estranho.

**Mateus Alcova:** É, talvez ele cair na tela essa processando aí esgotou o minuto, vai pra hubo também, né? tipo com texto, né? Só piscando

**Vinicius Rodrigues:** Perfeito. Até porque o ponto que eu falei ali, né? O que que acontece se o recarregar?

**Mateus Alcova:** mesmo.

**Vinicius Rodrigues:** Cara, se ele recarregar e o reset ali do tempo começar, é muito chato ver isso. Eh, parece que o tempo é arbitrário, sabe?

  
  

### 00:50:19

  

**Vinicius Rodrigues:** Não tá realmente, então não é uma previsão de quando a análise vai ser concluída. Então que não precisa

**Renan Santos:** Mas é é, mas a realidade é essa mesmo, cara. É o que eu até falei ali,

**Mateus Alcova:** Ja.

**Renan Santos:** tipo, é fake o tempo que tá ali, a gente só tá colocando para enganar o usuário para ele não sair da tela. É tipo o instalador do Windows antigo, sabe? Que tinha o timer, não tinha o valor que tá sendo carregado, ficava parado no meio eternamente. É tipo isso, cara.

**Gustavo Bertolino:** É, você quer evitar,

**Renan Santos:** Você só tá te enganando.

**Marcelo Rodrigues (Marcelinho):** D

**Gustavo Bertolino:** você quer evitar o drop, né? né? Esse é o principal ponto seu.

**Renan Santos:** A ideia é só para evitar o drop, cara. Dá essa sensação pro usuário de que algo vai acontecer depois. O timer ali, cara, até teoricamente exagerado, tá? Era para ser muito mais rápido que esses dois minutos, porque essa ideia do timer veio lá da do começo da esteira, da esteira antiga ali, que era análise de crédito, basicamente, sabe? Eh, lá funcionou. Então, colocar o timer lá ajudou teoricamente a aumentar um pouquinho, reduzir o drop.

  
  

### 00:51:05

  

**Raul Sobota:** Ja.

**Renan Santos:** Mas de novo, cara, você até fez estudo lá, né, Vini, no time de vocês lá aquela época de se a gente tava perdendo mesmo esses usuários do drop e na prática a gente sabe que a gente não perde 100% deles, porque depois ele recebe uma comunicação e volta pra esteira.

**Gustavo Bertolino:** Eu

**Renan Santos:** Aqui seria o mesmo cenário, sabe? Você só vai ganhar uma coisa mais instantânea, uma experiência melhor pro cliente, mas não significa que o fato dele sair daqui a gente perde 100% os olhos. Pode perder.

**Gustavo Bertolino:** queria só entender,

**Renan Santos:** Gustav

**Gustavo Bertolino:** não, queria só entender eh de onde parte o usuário ou o fluxo dele para ele chegar nesse primeiro nessa tela de longe para então chegar na tela aí da Rob de novo.

**Mateus Alcova:** Assim que ele preenche o Pix,

**Gustavo Bertolino:** o Pix. Beleza.

**Mateus Alcova:** ele vai eh isso.

**Gustavo Bertolino:** Aí o Raul tava mostrando lá outra tela aí,

**Mateus Alcova:** Boa.

**Gustavo Bertolino:** ó.

**Mateus Alcova:** Isso aí ele confirma. Beleza. E finalizou o step de Pix ali entre as políticas.

**Gustavo Bertolino:** Então aquela Mas então o que tá na esquerda ali tá defasado já.

  
  

### 00:52:03

  

**Mateus Alcova:** Eh.

**Gustavo Bertolino:** Não vai ser daquela forma, vai ser desse jeito. Aí é isso.

**Raul Sobota:** É que aqui a gente foi fazendo meio que ao vivo.

**Mateus Alcova:** Ah,

**Raul Sobota:** Ele ia direto aqui do Pix para essa daqui.

**Gustavo Bertolino:** Ah, tá. É isso que eu queria entender.

**Raul Sobota:** Agora

**Gustavo Bertolino:** Isso não vai ter mais.

**Mateus Alcova:** não,

**Gustavo Bertolino:** Esse da esquerda vai vai ter da direita só.

**Mateus Alcova:** calma, calma. Eh, não, acho que vai ter ainda porque ali é tarefa backofice pendente,

**Raul Sobota:** Exato.

**Gustavo Bertolino:** Certo.

**Mateus Alcova:** né? Mas acho que ele nunca vai ter direto, né?

**Renan Santos:** Acho que genérico, genérico para tudo,

**Mateus Alcova:** Mano,

**Renan Santos:** Mateus. Todos os cenários a gente faz o mesmo processo lá, cara. timer. Pois, eh,

**Mateus Alcova:** tá depois.

**Renan Santos:** professor

**Raul Sobota:** É,

**Gustavo Bertolino:** É,

**Raul Sobota:** vou até ajustar aqui já que a gente foi falando,

**Gustavo Bertolino:** é, acho que é isso que não tava claro para

**Raul Sobota:** foi fazendo.

**Mateus Alcova:** Ah, tá.

  
  

### 00:52:40

  

**Mateus Alcova:** Foi mal,

**Gustavo Bertolino:** mim.

**Mateus Alcova:** galera. Eu achava que ia ter lá.

**Raul Sobota:** Confina.

**Mateus Alcova:** Beleza,

**Gustavo Bertolino:** você puder passar o link aí ou alguém que tiver umma fácil aí para eu salvar

**Mateus Alcova:** valeu.

**Raul Sobota:** Claro.

**Gustavo Bertolino:** aqui. Então, em termos de escopa aqui de engenharia, seria basicamente implementar esse fluxo dessas três telas aí.

**Mateus Alcova:** Eu acho que eu a mais afetada GU é a hubessando dados ali. Esgotou o timeout da processando dados pós eh dados bancários ali, né? Tem que ir para paraa hub. Questão é o desafio é como saber isso também, né? Se a gente foca em algo puramente no front end com a passou de Pix, mas aí a gente perde a a forma dinâmica, né, de de orquestrar as pecinhas, os widgets.

**Renan Santos:** Acho que dá para fazer o mesmo esquema que tá hoje lá, cara, que ainda tá fixo, né?

**Mateus Alcova:** Угуm.

**Renan Santos:** A gente ainda deixou mapeado por step lá quando vai quando vai mostrar processando dados, né? O problema é que daí eu entendi que a processando dados vai ter um comportamento diferente no início da esteira, no final, né?

  
  

### 00:54:00

  

**Renan Santos:** Mas não tem problema.

**Gustavo Bertolino:** É,

**Renan Santos:** Acho que daí ela mesmo pode verificar o status atual, né? Então,

**Gustavo Bertolino:** se encarregar de centralizar essa lógica,

**Renan Santos:** se for está isso,

**Gustavo Bertolino:** né?

**Renan Santos:** se for status pré-oferta, ela vai ter aquela lógica da do escopo lá de pré-oferta. Se for um qualquer outro status que tem ali, que seja possivelmente variável, que não seja de customer, que a gente tem acesso, aí ele pode colocar esse comportamento no final.

**Marcelo Rodrigues (Marcelinho):** Mas ela tem layout exclusivo de auto ou será que ela poderia ser reaproveitada depois?

**Renan Santos:** Ela

**Marcelo Rodrigues (Marcelinho):** De repente viraria um componente só de alto,

**Renan Santos:** é,

**Marcelo Rodrigues (Marcelinho):** né, que ela

**Renan Santos:** ela já é genérica para qualquer um, né?

**Marcelo Rodrigues (Marcelinho):** põe.

**Gustavo Bertolino:** É, já Aquilo que tá dentro do web do orquestrador do fronte,

**Renan Santos:** Se for home,

**Gustavo Bertolino:** né?

**Renan Santos:** ele não é um componente do widget lá, né?

**Gustavo Bertolino:** É,

**Renan Santos:** de

**Gustavo Bertolino:** não é isso

**Marcelo Rodrigues (Marcelinho):** É, então porque se fosse o caso poderia configurar. É que assim,

  
  

### 00:54:45

  

**Gustavo Bertolino:** aí.

**Marcelo Rodrigues (Marcelinho):** o orquestrador ele ainda tem detalhes de produtos ainda,

**Renan Santos:** loading.

**Marcelo Rodrigues (Marcelinho):** né? Por exemplo, a gente tem a questão de qual é a ordem que vai exibir as telas. B a gente tem configuração de experiência de produto ainda, mas a gente tem também os componentes que são cross. De repente a gente pode assumir esse componente cross configurável e lá dentro na no Journey Steps, por exemplo, a gente colocou alguma configuração para falar: "Olha, entre essas duas aqui, eu quero que você carregue dessa forma a tela de loading." Não sei, algo nesse sentido assim. Vocês acham que aí fica separado? Claro, journey é a jornada do que a gente quer de experiência do produto e os componentes soltos aqui que você vai se autoconfigurando e cada vez mais você vai incrementando conforme os outros produtos vão precisando usar. Aí você tem mais carinhas diferentes, mas ela ainda segue um padrão, né? Você só configura aqui, você fala para ele, eu quero esse padrão aqui, olha, X, o outro Y, o outro pode ser X também. Então fica meio

  
  

### 00:55:49

  

**Mateus Alcova:** Boa. Mas talvez a gente já fez,

**Marcelo Rodrigues (Marcelinho):** uniforme.

**Mateus Alcova:** já fez isso hoje, né, Marcelinho? para pensar aqui ou não, ou você considera que não,

**Gustavo Bertolino:** É porque assim,

**Mateus Alcova:** porque o BF Ah, falei

**Gustavo Bertolino:** o CJ web ele vai pegar as os steps lá que estão em arquivo e vai ver qual que é a sequência, né? Para um produto hoje a gente tá fazendo dessa forma,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Gustavo Bertolino:** mas se for para outro produto, esse a gente poderia ter uma evolução desse desse dessa lógica, né? Ah, pegar outro arquivo aqui e ver qual que é o fluxo desse desse outro arquivo, né?

**Marcelo Rodrigues (Marcelinho):** Não, mas é que eu falo da tela, a gente tava falando da tela de loading também, não é?

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** a tela de loading

**Gustavo Bertolino:** O o a tela de redirecionamento aí do processando dados, ele tem essa ele que resolve ali o que vai fazer,

**Marcelo Rodrigues (Marcelinho):** hoje.

**Gustavo Bertolino:** né, para o início e pro fim da

**Mateus Alcova:** Isso é ela, é,

**Gustavo Bertolino:** esteira.

**Mateus Alcova:** entenda essa tela como uma tela bem importante pro nosso controle de fluxo, eu diria também, porque ela resolve os gargalos ali de tudo como o orquestrador funciona por trás, né?

  
  

### 00:56:42

  

**Mateus Alcova:** Todas asas pendências ali de comunicações, essa tela tá aguardando, velho.

**Marcelo Rodrigues (Marcelinho):** Isso, mas ela servi de uma forma, bom, a gente pode nascer ela ali, vamos experimentar no produto, mas pensando nela como evolução futura,

**Mateus Alcova:** Hã?

**Marcelo Rodrigues (Marcelinho):** de repente aproveitar esse mesmo componente pro próximo produto. E aí a gente deixa de ter, né, só configura ele por fora,

**Mateus Alcova:** Ah.

**Marcelo Rodrigues (Marcelinho):** tipo a lógica de quando ele entra, qual step que ele deve se comportar da maneira a é porque até então a gente não tinha comportamento A e B. Eu entendo que a gente só tem um, né,

**Gustavo Bertolino:** Угу.

**Marcelo Rodrigues (Marcelinho):** hoje é a tela e pronto. Agora a gente tá falando em terre comportamento A e B, por exemplo. Saber quando vai ter o comportamento A e B, eu colocaria separado, não nessa tela, porque a gente conseguiria só falar para ela, olha, use o comportamento A, use o comportamento B, mas quem decide isso daqui fica lá em journey, por exemplo, aquele aquela configuração, algo assim, sabe?

**Mateus Alcova:** Entendi. É perfeito, Marcelinho. Dá, dá certo, tá?

  
  

### 00:57:42

  

**Mateus Alcova:** Funciona tipo

**Gustavo Bertolino:** Quando você fica, quando você fala fica em journey, que que você tá querendo dizer, Marcelinho?

**Mateus Alcova:** assim. Ah, falei, Marcel.

**Marcelo Rodrigues (Marcelinho):** Não, pera aí, fala aí. É aquele,

**Mateus Alcova:** Não, ó, assim,

**Marcelo Rodrigues (Marcelinho):** é que não lembro o nome exato.

**Mateus Alcova:** ó. E é que existe essa tela, ela existe um step que é um step que foi criado a nível de só o app que entende esse step, que é um processo deira. Eh, e aí, eh, mediante alguns, eh, steps, eu retorno ou não, sabe? Eh, esse fluxo, por exemplo, o o orquestrador ele não retorna todo o workflow assim que o usuário eh faz a request ali, né? Eh, ele tem as as políticas iniciais,

**Gustavo Bertolino:** Угу.

**Mateus Alcova:** lembra ali o bassin autorization, tudo aquilo ali. Aí teve tudo eh retornando tudo aquilo ali, ele retorna já o workflow fixo, né? Eh, então para evitar esses gargalos, foi criada essa tela para ela se encaixar nesses nesses tempos, tipo, poxa, o cliente requisitou algo, só que eu não, o workflow não retornou nada de customer ainda.

  
  

### 00:58:48

  

**Mateus Alcova:** Então, retorna essa tela. eh, ela foi mais encaixada nesses momentos e e também paraas políticas assin também, né? Depois o Pix é um belo exemplo, né? Tipo, ele tem que aguardar ali toda a geração do contrato e tal e ele não tem o que fazer. Então ela se encaixa nisso aí também. Então eh o BFF ele sabe quando deve mandar o não para essa tela, entendeu? E aí é isso que o Marcelinho tá falando. Tipo, eu ao invés de retornar processo deira, só eu saber retornar, tipo, processo deira inicial step, sei lá, alguma coisa assim que é eh a processira do do step inicial. Eh, e outra pro final do fluxo que a gente sabe que que tem que ter outro comportamento, né? É isso, né, Marcelinho? Eu entendi errado. Uma variação assim,

**Marcelo Rodrigues (Marcelinho):** Isso é, é que eu pensei se não poderia ficar naquela também,

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** sabe aquela configuração que a gente tem lá, o Journey, sabe aquela configuração de step que fala qual com política

**Gustavo Bertolino:** É isso que eu quero. Esse é o ponto que eu quero entender.

  
  

### 00:59:52

  

**Gustavo Bertolino:** Eu entendi que tem o processo em data lá e o BFF coordena isso,

**Marcelo Rodrigues (Marcelinho):** carregar

**Gustavo Bertolino:** Mati. Mas eu queria entender o que que o Marcelinho tá querendo dizer por journey.

**Mateus Alcova:** Aham.

**Gustavo Bertolino:** É o é

**Mateus Alcova:** Ah, é,

**Gustavo Bertolino:** o

**Mateus Alcova:** é o BFF, eu acho, alguma coisa ali, né?

**Marcelo Rodrigues (Marcelinho):** no Não, no front, sabe aquele aquela terna aquela tela do front que você configura a jornada?

**Gustavo Bertolino:** Não,

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** Você fala qual componente em

**Mateus Alcova:** o Journey config.

**Gustavo Bertolino:** é,

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** eu acho que ele tá querendo dizer algum arquivo específico pelo qual o CJ Web e o FF se

**Marcelo Rodrigues (Marcelinho):** config.

**Mateus Alcova:** tá.

**Gustavo Bertolino:** orientam.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** E a Ah,

**Marcelo Rodrigues (Marcelinho):** Peguei aqui, ó. Tipo,

**Mateus Alcova:** entendi.

**Marcelo Rodrigues (Marcelinho):** porque aqui a gente tá configurando a jornada, né?

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** Eu acho que até essa tela de load é um pouco da dessa configuração da jornada, né?

  
  

### 01:00:31

  

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** Porque aqui a gente configura a ordem,

**Mateus Alcova:** ela tem ali,

**Marcelo Rodrigues (Marcelinho):** qual que é a carga dela, né? Qual o step que ela vai mostrar?

**Mateus Alcova:** tem

**Marcelo Rodrigues (Marcelinho):** Essa ordem também conta, né? a gente bota mais para baixo mais para cima.

**Mateus Alcova:** a

**Marcelo Rodrigues (Marcelinho):** Então, se tiver tudo em paralelo, ele primeiro mostra esse. Não é

**Vinicius Rodrigues:** Se a não importa,

**Marcelo Rodrigues (Marcelinho):** assim?

**Mateus Alcova:** Não,

**Vinicius Rodrigues:** né?

**Mateus Alcova:** aí é só do lado do frontend, é só um mapeamento dos widigats, não tem ordem ainda. É, o que tem ordem é lá no BFF mesmo.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** É, é o journey steps.

**Marcelo Rodrigues (Marcelinho):** é no BFF que tava lá.

**Mateus Alcova:** Deixa eu ver. Isso é nome do FF daí.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** Journey steps,

**Marcelo Rodrigues (Marcelinho):** achei que tava no pronto.

**Gustavo Bertolino:** não é esse Journey Step steps

**Mateus Alcova:** Deixa eu ver o nome.

**Gustavo Bertolino:** esquema?

  
  

### 01:01:09

  

**Mateus Alcova:** Eh, deixa eu ver. Não lembro onde tá exatamente. Tô tentando achar aqui o esquema. É só o map, né, do da onde ele tá. Ah, não é o Gator também. Deixa eu pegar aqui. Pera aí. Eh,

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Alcova:** deixa eu ir no look que a request faz. É mais fácil. Eh, já aps G step. Ah, isso mesmo. É no AutoC step service o nome do arquivo. Eu nunca decoro step. É, eu até coloquei um to ali. Eh, deixa eu streamar aqui também para mostrar. Tem esse to aqui, né? Eh, vocês conseguem ver a tela? Eh,

**Gustavo Bertolino:** Ага.

**Mateus Alcova:** até coloquei um tod aqui pra gente migrar para um serviço de pit flag futura, né, que é aqui que você define a ordem, tá? Você vê que eu coloquei tudo como not started aqui, né? Eh, e aí o pessoal de Restructing lá, né, o Marcelo até alterou aqui para transformar esse auto

  
  

### 01:02:52

  

**Vinicius Rodrigues:** Ah.

**Mateus Alcova:** equity mais dinâmico, né, de acordo com quando a ressuturação entrar, de acordo com a operação, né, retornado pela LAAP, né? Eh, então esse é o fluxo, tá, Marcelinho?

**Marcelo Rodrigues (Marcelinho):** Boa. É, eu confundi back com front

**Mateus Alcova:** Não, tranquilo, sem problema.

**Marcelo Rodrigues (Marcelinho):** mesmo.

**Mateus Alcova:** Mas aí você fala de colocar eh é que aqui não tem o processo deina, né? Eh, esse aqui é workflow feliz mesmo, né? Tipo, sem nada de load, né?

**Marcelo Rodrigues (Marcelinho):** É, é mais assim, é não necessariamente aí,

**Mateus Alcova:** Aqui.

**Marcelo Rodrigues (Marcelinho):** tá? Aí acho que assim não precisa est exatamente aí em workflows, mas é só para est mais centralizado.

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** Por exemplo, quando a gente fala: "Ah, eu quero mexer na experiência". A gente vai só em uma tela. A gente não vai ter que em A, B, C,

**Mateus Alcova:** Faz

**Gustavo Bertolino:** Mas eu acho que o processo data já tem uma cara disso,

**Marcelo Rodrigues (Marcelinho):** D.

  
  

### 01:03:42

  

**Mateus Alcova:** sentido.

**Gustavo Bertolino:** né? Tipo, o processo em data a gente consegue deixar ele flexível para lidar com o início ou com o fim ali, sempre que tem um reload, um processo de pulling ali,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** mas não fazer. Mas só que qual que é o ponto lá?

**Mateus Alcova:** Tem

**Marcelo Rodrigues (Marcelinho):** Uma coisa é você exibir, tudo bem, tranquilo. Só que agora a gente tá falando em comportamento A,

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** comportamento B.

**Mateus Alcova:** sim.

**Marcelo Rodrigues (Marcelinho):** Imagina que essa tela ela vai ser mutável, ela vai ora tá com a cara A, ora com cara B. Se a gente coloca isso dentro da tela, essa tela não dá nem para ser reaproveitada. Ela fica com duas coisas, né? Ela fica tanto o a regra de como construir quanto a regra de quando exibir. Ah, não, pro step e tal, isso aqui tem que exibir. Então, a ideia a gente a gente parametrizar a questão de jornada aqui, porque isso aqui totalmente produto.

**Mateus Alcova:** Sim.

  
  

### 01:04:31

  

**Marcelo Rodrigues (Marcelinho):** Cada produto vai ter sua área igualzinha a essa daqui. E aí aqui, como a gente já tá falando de configuração de coisa, ah, eu quero customizar a tela, eu quero inverter a ordem, eu quero mudar a experiência do load, você vem tudo aqui no mesmo arquivo, fica mais fácil, acho que até manutenção, sabe?

**Mateus Alcova:** Não,

**Marcelo Rodrigues (Marcelinho):** Mas assim, pra gente pensar no futuro,

**Mateus Alcova:** total aí o não.

**Marcelo Rodrigues (Marcelinho):** estrutura, tal,

**Mateus Alcova:** Perfeito, cara. Ficou bem

**Marcelo Rodrigues (Marcelinho):** porque senão se a gente deixar espalhado,

**Mateus Alcova:** claro.

**Marcelo Rodrigues (Marcelinho):** aí vai tá cada um arquivo, vai ter que lembrar qual arquivo faz o quê. É mais fácil falar assim, ó, experiência é esse arquivo aqui, ó, tudo centralizado lá. Então lá você vira de ponta cabeça a experiência, né? E esse também produto ele fica reutilizável para outros produtos, né? Então se layout você não precisa se preocupar. Aí B já tem a um outro produtor vai precisar, ele faz o C.

**Mateus Alcova:** Sì.

**Marcelo Rodrigues (Marcelinho):** Aí ele vai lá, chama esse mesmo componente, só fala: "Eu quero configuração C, coloca lá, né? que aí se tiver algum outro produto ele,

  
  

### 01:05:29

  

**Gustavo Bertolino:** É o que me veio,

**Marcelo Rodrigues (Marcelinho):** olha, já tem um monte

**Gustavo Bertolino:** que o que me veio na cabeça é o a tela. a de processando dados, a gente quebrar tudo que puder ser utilizável ali para ela conseguir se virar dinamicamente, igual você falou: "Ah, eu quero nesse processando dados, eu quero do início de esteiro eu quero mostrar uma coisa, mas no final eu quero mostrar outra".

**Marcelo Rodrigues (Marcelinho):** А

**Gustavo Bertolino:** Então, tirar tudo que tá acoplado ali de processando dados de maneira que ele fique tudo tudo tudo que tá dentro ali colocar em coisas separadas para serem reutilizadas mesmo. E aí a configuração de de workflow, ela ficar num num componente único, né? Se é se é um arquivo, se vai buscar do backend, não importa, mas tem que tá centralizado pra gente poder mudar essas caixinhas num lugar só. Acho que é tentando pegar a ideia que você tá colocando. Eu entendi que é isso,

**Mateus Alcova:** Boa.

**Gustavo Bertolino:** Marcelinho.

**Vinicius Rodrigues:** Tudo isso para conseguir reaproveitar as telas.

**Marcelo Rodrigues (Marcelinho):** É, a gente tentar porque assim, na verdade,

**Gustavo Bertolino:** Ter flexibilidade.

**Marcelo Rodrigues (Marcelinho):** não é nem questão deve Isso,

  
  

### 01:06:30

  

**Gustavo Bertolino:** Não, não processando, não processando dados.

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** Eu entendi que é isso.

**Vinicius Rodrigues:** boh

**Marcelo Rodrigues (Marcelinho):** terça flexibilidade. Mas imagina que a gente vai pro segundo produto agora. Segundo produto, a gente vai fazer tudo zero de novo,

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** duplicando o cl e tudo mais. Se a gente já tiver o componente, ela a gente só pega e usa.

**Mateus Alcova:** Sì.

**Marcelo Rodrigues (Marcelinho):** Então, ó,

**Gustavo Bertolino:** É.

**Marcelo Rodrigues (Marcelinho):** vocês estão achando difícil alto? Quando chegar home vocês vão ver o que que é customização. Customização braba. É muito complexo de home. Muito alta. É bem mais simples. Então a gente não vai gastar tempo. A gente gastou tempo com alto em construir a coisa. Agora em homens a gente vai ter que aproveitar muito disso, porque a gente vai ter que gastar o tempo em customizações.

**Mateus Alcova:** com customizações, né?

  
  

### 01:07:10

  

**Mateus Alcova:** Faz sentido, Marcel.

**Marcelo Rodrigues (Marcelinho):** Então a gente não

**Mateus Alcova:** Por isso que talvez steps customizados que referenciam eh o

**Gustavo Bertolino:** Oh.

**Marcelo Rodrigues (Marcelinho):** vai

**Mateus Alcova:** que a prestação de dados vai fazer, sabe? Tipo, né?

**Marcelo Rodrigues (Marcelinho):** tipo é muito é muito pesado,

**Gustavo Bertolino:** О.

**Marcelo Rodrigues (Marcelinho):** né? E a gente gastou muito tempo fazendo esse todo esse negócio do zero que a gente tá construindo, né?

**Mateus Alcova:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** Só que agora a segunda parte lá, quando entrar outro produto mais complexo, aí a gente vai ter como vai ter que focar na complexidade dele.

**Gustavo Bertolino:** Ó. É,

**Marcelo Rodrigues (Marcelinho):** Pode falar, por

**Gustavo Bertolino:** não, não, desculpa cortar aí, Marcelinho,

**Marcelo Rodrigues (Marcelinho):** favor.

**Gustavo Bertolino:** pegando o gancho. Ô, Mate, acho que é aquela mesma ideia de pensar a componentização, igual o a gente viu o probleminha lá de inspection, de inspection, de autofim hoje. Tipo, autofim foi fez toda a parte de análise de tarefa dentro do próprio componente deles.

**Mateus Alcova:** Ага.

**Gustavo Bertolino:** A ideia é que isso fica fique quebrado, que isso seja quebrado num componente que pode ser reutilizável, reutilizado, né, por por outras Bus ali, por outros fluxos, né?

  
  

### 01:08:09

  

**Gustavo Bertolino:** Acho que é uma ideia parecida,

**Mateus Alcova:** Aham. Não, total.

**Gustavo Bertolino:** sabe?

**Mateus Alcova:** É, eh, eu acho que foi por isso também, galera, eu criei também o, eu chamei ele, o controlador de fluxo, né, no lado do frontend de Journey Steps. Eh, eu criei um módulo para isso, que ele orquestra ali a chamada dos steps ali com a LAP, né? Ela tem, vou mostrar para vocês, ó. Eh, o que vocês viram, ela é muito focada auto equity, porque é o workflow de auto equity, né? Aí não tem muito o que fazer, né? Mas a gente tem aqui, ó, a camada de gateway, né, que se comunica ali com as cares e mutations para completar o step, ó. E eu tenho o get a ten o get proposo aqui para porque é a parte do dos steps, né? Eh, e aí no na camada de serviço tem toda a regra aqui também, né? A regra de tipo saber andar naquele arreio que vocês viram lá,

**Gustavo Bertolino:** M.

**Mateus Alcova:** saber andar nele e e retornar o body que eu quero. Então, só isso que tá reutilizável para todo o produto.

  
  

### 01:09:18

  

**Mateus Alcova:** Agora, aí tem a regra que vocês viram, né, do auto equity eh, step service, né, que aqui eu acho que cada produto vai ter que ter o seu,

**Gustavo Bertolino:** M.

**Mateus Alcova:** mas a gente pode realmente fornecer isso aqui, um contrato, alguma coisa. uma classe que dê para os putos herdar, né? Agora que agora que eu pensei nisso, né? Tipo, alguma coisa que fique fácil para herdar também, né? Dá para melhorar ainda, eu acho. Boa.

**Marcelo Rodrigues (Marcelinho):** É, aos poucos, né? A gente vai vai mesmo,

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** mas é só para a gente sempre tentando lembrar disso,

**Mateus Alcova:** sim.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** É total.

**Marcelo Rodrigues (Marcelinho):** Mas para ser rápido, cara, às vezes bota na dúvida para não ser rápido para entregar,

**Mateus Alcova:** Vai lá e faz.

**Marcelo Rodrigues (Marcelinho):** porque às vezes a gente vai ver que, putz, não era nem isso que a gente queria.

**Mateus Alcova:** É, cara, vai ser legal quando vier, então,

**Marcelo Rodrigues (Marcelinho):** C.

**Mateus Alcova:** porque talvez a gente tenha mais claro assim o que que é reutilizável, né? Vai ser legal.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Uhum. Isso aí.

**Mateus Alcova:** Mas é isso aí, então, galera. Acho que fechou, então.

**Marcelo Rodrigues (Marcelinho):** Fechou. Valeu,

**Gustavo Bertolino:** Beleza,

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Gustavo Bertolino:** valeu,

**Mateus Alcova:** Valeu pelo papo, hein?

**Gustavo Bertolino:** po.

**Mateus Alcova:** Top. Valeu,

**Marcelo Rodrigues (Marcelinho):** Valeu.

**Gustavo Bertolino:** Bom trabalho.

**Marcelo Rodrigues (Marcelinho):** Se eu reagender aí, viu?

**Gustavo Bertolino:** Ah, beleza,

**Marcelo Rodrigues (Marcelinho):** G ficou atropelando aí.

**Gustavo Bertolino:** Marcelinho.

**Marcelo Rodrigues (Marcelinho):** faz.

**Gustavo Bertolino:** Fechou. Obrigado, cara.

**Marcelo Rodrigues (Marcelinho):** Vale você, até mais.

  
  

### A transcrição foi encerrada após 01:10:42

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr