# ð Observações  

 mai. 26, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MjZUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?usp=drive_web&tab=t.uyrodcrhd94s) 

  
  

### Resumo

Reunião abordou instabilidades no GitHub e integração Único com monitoramento técnico e ajustes estratégicos no orquestrador.  
  
**Instabilidade e Integração Único**  
Instabilidades no GitHub paralisaram fluxos, forçando discussão sobre alternativas. A integração com a Único está ativa, processando biometrias com sucesso.  
  
**Métricas e Ajustes Técnicos**  
Taxa de aprovação de biometrias atingiu 100%. Decidiu-se ajustar o orquestrador para capturar corretamente transações de endpoint e garantir contingência.  
  
**Atualizações e Engenharia Prompt**  
Versão 2.1 está em produção e testes de carga foram priorizados. A equipe planeja padronizar práticas de engenharia de prompt internamente.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Henrique Luiz Sousa\] Revisar apresentação: Analisar a apresentação enviada pelo Luiz para o Raão.
  - \[Henrique Luiz Sousa\] Escalar Único: Aumentar a utilização da Único para 50 por cento em produção caso tudo esteja correto.
  - \[Luiz Morais, Henrique Luiz Sousa\] Ajustar orquestrador: Corrigir a lógica de escuta do ponto de transação no orquestrador para garantir a contingência correta.
  - \[Thiago Lobo Da Silva\] Testar cotas: Realizar testes para verificar os limites de cotas da solução.
  - \[Luiz Morais\] Compartilhar aprendizados: Disponibilizar os aprendizados sobre engenharia de prompt para o time.
  - \[A equipe\] Padronizar IA: Agendar uma reunião para definir padrões de uso e implementação de IA entre os membros do time.

  
  

### Detalhes

  - **Instabilidade do GitHub e Actions**: Gustavo Akira Uekita e Thiago Lobo Da Silva iniciaram a reunião relatando problemas de instabilidade no GitHub Actions, o que interrompeu o fluxo de trabalho da equipe ([00:00:00](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.42kqveiouyvx)). Foi observado que a indisponibilidade de ferramentas como o GitHub impede que o código desenvolvido localmente seja enviado para produção, essencialmente paralisando as atividades ([00:01:21](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.dalkruk4jgf5)).
  - **Discussão sobre Alternativas ao GitHub**: A equipe comentou sobre a frequência de instabilidades no GitHub nos últimos meses e discutiu a viabilidade de repositórios alternativos ([00:02:28](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.72bbpktccjhs)). Foi mencionado o uso histórico do GitLab, inclusive em modalidades \*self-hosted\* (hospedado na própria infraestrutura), com Luiz Morais citando que, em experiências anteriores no governo, utilizavam \*data centers\* próprios para hospedar instâncias do GitLab ([00:04:36](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.ana7tn933k92)). Embora o GitHub seja um padrão de mercado, foi pontuado que a manutenção de infraestrutura própria pode ser custosa, mas uma alternativa a considerar se a instabilidade persistir ([00:05:26](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.o5fi52dea0pz)).
  - **Status do GitHub e Atualização da Integração Único**: Quanto ao incidente atual, Gustavo Akira Uekita informou que a equipe do GitHub mitigou os problemas, embora ainda sigam monitorando a estabilidade ([00:05:26](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.o5fi52dea0pz)). A equipe confirmou que a integração com a Único já está ativa em produção, tendo começado a processar biometrias ontem às 16:25 ([00:06:44](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.cpt86x97rfwl)).
  - **Monitoramento de Métricas e Dashboards da Único**: Gustavo Akira Uekita e Erika Miwa Takahama discutiram o monitoramento dos dados da Único no Datadog, incluindo métricas de erros por provedor, por \*browser\*, e utilização por dispositivo ([00:06:44](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.cpt86x97rfwl)). Foi relatado que, desde o início da integração, houve 232 biometrias da Único aprovadas. Henrique Luiz Sousa adicionou que a taxa de finalização de captura está em 89%, com 100% de aprovação nas capturas completadas ([00:08:05](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.cfnch4rr11p3)). Após uma breve dúvida sobre a visibilidade dos dados, Erika Miwa Takahama confirmou que conseguiu localizar as informações na tabela do \*dashboard\* ([00:08:58](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.jpvrq3evbwhs)).
  - **Planos para Cota de Biometrias**: Henrique Luiz Sousa comunicou a intenção de aumentar a cota de tráfego para a Único para 50% ainda hoje, visando cumprir a meta de 7.000 biometrias processadas até o final do mês, desde que o sistema apresente estabilidade ([00:10:35](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.hwdb7tjp01fm)).
  - **Ajustes no Orquestrador**: Luiz Morais identificou uma necessidade de ajuste no orquestrador, pois o sistema não está capturando corretamente as transações de \*endpoint\* ([00:10:35](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.hwdb7tjp01fm)). Atualmente, o orquestrador escuta apenas a análise do provedor ao finalizar a captura, e Henrique Luiz Sousa concordou com a necessidade dessa revisão para garantir a contingência do processo em caso de falhas ([00:11:31](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.2i58twoykii4)).
  - **Atualizações de Luiz Morais**: Luiz Morais informou que está configurando o roteamento de biometria no \*front-end\* e despachando os últimos três \*pull requests\*, incluindo a resolução de débitos técnicos discutidos com Aurélio e Mateus ([00:11:31](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.2i58twoykii4)). Luiz Morais também mencionou a finalização de uma apresentação de 20 minutos para o evento Rens ([00:13:06](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.cmqm9o3w22tg)).
  - **Remoção de Botão e Experiência do Usuário (UX)**: Gustavo Akira Uekita explicou que o botão de experiência foi removido e o comportamento de fechamento agora é tratado como um aviso (\*warning\*), sem encerrar a captura indevidamente ([00:14:26](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.xtkx366wflul)). Foi discutido que muitos erros registrados decorrem de ações do usuário, como clicar fora da tela, alternar para segundo plano ou interagir com notificações. A equipe decidiu manter a coleta desses dados como métrica de erro, para avaliar a usabilidade e, se necessário, contestar a experiência junto à Único ([00:15:22](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.sb90ql8u1nog)).
  - **Atualizações de Componentes e Políticas**: Gustavo Akira Uekita comentou que está finalizando a parte de \*endpoint\* para chamar a política de fluxo e solicitou que a equipe revise o componente de residência no repositório ([00:17:40](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.614hu8xjuqgp)).
  - **Atualizações de Thiago Lobo Da Silva**: Thiago Lobo Da Silva relatou a subida da versão 2.1 para produção, o andamento da versão 2.2 que aguarda \*review\*, e o início das atividades na "onda 3". O foco para o dia de hoje inclui a realização de testes de carga em relação aos limites de cota, além dos testes unitários ([00:19:02](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.whktrs28vv3e)).
  - **Workshops de Inteligência Artificial e Compartilhamento de Conhecimento**: A equipe discutiu a participação em \*workshops\* de inteligência artificial, optando por avaliar a relevância do conteúdo de cada sessão antes de se comprometer integralmente, visto que alguns encontros têm sido considerados muito teóricos ou básicos ([00:20:32](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.887n3qhrkidk)). Foi acordada a intenção de padronizar as práticas de engenharia de \*prompt\* internamente, com planos de reservar um momento futuro na agenda para realizar esse alinhamento técnico entre todos os participantes ([00:23:21](https://docs.google.com/document/d/1aObeokx_gDQL8zqpVwCxjXOWfmlJZC7Hmg3-9hq61CQ/edit?ouid=108913238464406425154#heading=h.6hxzb9vr39km)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=QMpwhkEklk4s2P0D2wI5DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 26 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Thiago Lobo Da Silva:** Opa, bom dia.  
**Gustavo Akira Uekita:** Ó,  
**Thiago Lobo Da Silva:** Opa, bom dia.  
**Gustavo Akira Uekita:** bom dia.  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** Beleza,  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** cara. Hoje amanhecemos bem, né? Hit hub não funcionando.  
**Thiago Lobo Da Silva:** Ah, é aqui.  
**Gustavo Akira Uekita:** Você viu?  
**Thiago Lobo Da Silva:** Tá. Não sei se é esteira. Os action tá falando.  
**Gustavo Akira Uekita:** É, é as  
**Thiago Lobo Da Silva:** Putz,  
**Gustavo Akira Uekita:** actions  
**Thiago Lobo Da Silva:** acontece. É raro, mas acontece.  
**Gustavo Akira Uekita:** é raro, mas acontece  
**Thiago Lobo Da Silva:** Ah, vi aqui agora.  
**Gustavo Akira Uekita:** bastante.  
**Thiago Lobo Da Silva:** action page subscribe.  
**Gustavo Akira Uekita:** Eu condi fiz meu café. Aí depois eu falei assim: "Nossa, vamos ver,  
**Erika Miwa Takahama:** Bom dia,  
**Gustavo Akira Uekita:** vamos, opa, bom dia. Vamos ver o SL, né?" Eu falei, nossa, dava lá mensagem, então gente, que tira actions com problema.  
   
 

### 00:01:21

   
**Gustavo Akira Uekita:** Ai, que bom.  
**Thiago Lobo Da Silva:** No. Tem umit hub, né?  
**Gustavo Akira Uekita:** Eh,  
**Erika Miwa Takahama:** Se o Git Hub cai, ninguém trabalha, né?  
**Gustavo Akira Uekita:** sim.  
**Erika Miwa Takahama:** Ah,  
**Thiago Lobo Da Silva:** Угу.  
**Erika Miwa Takahama:** muito bom.  
**Gustavo Akira Uekita:** É, na verdade não tem nem por trabalhar tudo, porque assim, mesmo que você desenvolva, né, na sua máquina, você não vai conseguir subir e não vai pra produção.  
**Erika Miwa Takahama:** É quando a WS  
**Gustavo Akira Uekita:** P não  
**Erika Miwa Takahama:** caiub cai.  
**Gustavo Akira Uekita:** não são ligados,  
**Erika Miwa Takahama:** É que eu adoro quando a WS cai,  
**Gustavo Akira Uekita:** mas eu sei se a  
**Erika Miwa Takahama:** que aí todo mundo fica em desespero.  
**Gustavo Akira Uekita:** CD eu já eu não fico nem desespero,  
**Erika Miwa Takahama:** É,  
**Gustavo Akira Uekita:** mas eu só  
**Erika Miwa Takahama:** eu só eu só rio da situação porque não vai ser a gente, vai ser todo mundo.  
**Gustavo Akira Uekita:** não tem nem o que nem tem nem o que fazer. Mesmo se a gente os nossos fornecedores não funcionam.  
**Erika Miwa Takahama:** Ai ai. É, ninguém vai funcionar nada. É legal  
   
 

### 00:02:28

   
**Gustavo Akira Uekita:** da última vez que caiu, tipo, quando a gente voltou,  
**Erika Miwa Takahama:** colocar  
**Gustavo Akira Uekita:** o Serasa ainda demorou mais um pouquinho para voltar. E tá engraçado. A gente, a gente voltou, aí a gente começou a tomar erro do Seras, eu falei: "Ah, deve ser feito ainda do negócio da  
**Erika Miwa Takahama:** deve ser,  
**Gustavo Akira Uekita:** Dav,  
**Erika Miwa Takahama:** né? Negócio ruim também.  
**Gustavo Akira Uekita:** né? A gente espera. Eles colocaram na conta da WS, então falei: "Tá bom, dessa vez não tem nem como eu falar que não existia um problema  
**Erika Miwa Takahama:** Tá certo, né? A WS mesmo.  
**Gustavo Akira Uekita:** externo.  
**Erika Miwa Takahama:** Uhum. Fazer o quê?  
**Gustavo Akira Uekita:** Fazer o quê? Nossa, mas o GitHub tá dando muito problema esses esses últimos meses. Nossa senhora\!  
**Erika Miwa Takahama:** Tem algum outro lugar de repositório para além  
**Gustavo Akira Uekita:** É,  
**Erika Miwa Takahama:** do GitHub?  
**Gustavo Akira Uekita:** tem bastante, na verdade. Eh, na antigas empresas que eu trabalhava, a gente usava o Bitbucket,  
   
 

### 00:03:25

   
**Erika Miwa Takahama:** Ah,  
**Gustavo Akira Uekita:** que era que era da própria Atlas.  
**Erika Miwa Takahama:** sei  
**Gustavo Akira Uekita:** A gente usava gira, Bit Bucket e  
**Erika Miwa Takahama:** is Git Hub é tão clássico,  
**Gustavo Akira Uekita:** Sim.  
**Erika Miwa Takahama:** mas também se cai o Git Hub aí é f\*\*\*. Eu nunca vi cair get rub, eu acho.  
**Gustavo Akira Uekita:** Thaago, nesses últimos meses, o que que você tá achando do  
**Thiago Lobo Da Silva:** Ah, tem tido bem mais estabilidade, né? Eu usei bastante tempo o Git Lab,  
**Gustavo Akira Uekita:** Sim?  
**Erika Miwa Takahama:** Ja.  
**Thiago Lobo Da Silva:** mas mais bem mais prise mesmo, né?  
**Gustavo Akira Uekita:** Sei  
**Thiago Lobo Da Silva:** Faz tempo que eu não que eu não sei como que tá a cara dele,  
**Gustavo Akira Uekita:** que também faz bastante tempo que eu não te lembra.  
**Thiago Lobo Da Silva:** inclusive.  
**Gustavo Akira Uekita:** A última é que de é padrão, né?  
**Thiago Lobo Da Silva:** Cab uma bela marca, né?  
**Gustavo Akira Uekita:** Sim. E mas as út esses últimos meses parece que tá tendo estabilidade quase a cada mizinho assim, ó. Ou pula me tem estabilidade. O pa de  
**Luiz Morais:** Bom dia.  
   
 

### 00:04:36

   
**Luiz Morais:** Bom dia,  
**Erika Miwa Takahama:** Bom dia.  
**Gustavo Akira Uekita:** luz  
**Thiago Lobo Da Silva:** Cara,  
**Luiz Morais:** pessoal.  
**Thiago Lobo Da Silva:** dá pra gente fazer um um repositório para editas via lá em rede  
**Erika Miwa Takahama:** Talvez  
**Thiago Lobo Da Silva:** interna, tá ligado?  
**Gustavo Akira Uekita:** dá. A gente sobe, rep, sobe internamente, dá e faz.  
**Erika Miwa Takahama:** talvez o GitHub tá fazendo isso para ninguém subir feature nova, entendeu? para eles serem os os  
**Luiz Morais:** lá no governo,  
**Thiago Lobo Da Silva:** É verdade.  
**Luiz Morais:** a gente usava Lá no governo a gente usava Gitlab  
**Erika Miwa Takahama:** inovadores.  
**Luiz Morais:** Selfoster, que era na na nossa própria infra,  
**Gustavo Akira Uekita:** Justo,  
**Luiz Morais:** quer dizer, na infra do governo, né?  
**Gustavo Akira Uekita:** tá? Esses últimos tempos  
**Luiz Morais:** Governo tinha, o governo tinha um data center.  
**Gustavo Akira Uekita:** aqui aí é  
**Luiz Morais:** O governo aqui da Bahia tem um data center próprio.  
**Gustavo Akira Uekita:** nós aí.  
**Luiz Morais:** É mole.  
**Gustavo Akira Uekita:** Aí dá para fazer um Gitlab bonitinho lá, subir. Ah, não,  
**Luiz Morais:** Eh,  
   
 

### 00:05:26

   
**Gustavo Akira Uekita:** que a gente tava comentando que o Git Cup tá tá dando muito problema nesses últimos meses, né?  
**Luiz Morais:** mas também é cara, a história é grande um portal lá, um sitezinho a R$ 100.000 por mês.  
**Gustavo Akira Uekita:** Nossa,  
**Luiz Morais:** Eh, desperdiça, cara. desperdiçando muito  
**Gustavo Akira Uekita:** sempre,  
**Luiz Morais:** dinheiro.  
**Gustavo Akira Uekita:** mas parece que parece que resolveu o negócio das actions que tem tá tendo incidente,  
**Thiago Lobo Da Silva:** Bom, M.  
**Gustavo Akira Uekita:** né, aparentemente. ente mitigaram.  
**Luiz Morais:** Ainda tá vermelho  
**Gustavo Akira Uekita:** Ah, não, é que eles estão monitorando,  
**Luiz Morais:** aqui.  
**Gustavo Akira Uekita:** né? Tipo, eles falaram que mitigou, mas eles estão seguem monitorando para ver se estabilizou mesmo.  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** Mas eu recomendo não subir nada agora, né? Vamos esperar. Tá verdinho ali e pedir um  
**Thiago Lobo Da Silva:** Ne.  
**Luiz Morais:** Eh  
**Gustavo Akira Uekita:** uma action de ficar gastando action também. Ontem a gente subiu a único, pessoal, estamos em 10% de novo.  
   
 

### 00:06:44

   
**Gustavo Akira Uekita:** Pessoal lá de pessoal de contracts fez contract pessoal de sal de components fez a mudança que tinha que fazer lá e agora já subiu contratos com a Único já. Então, já tem contrato que fez a biometria com a único e já tá ativo.  
**Erika Miwa Takahama:** Começou quando de novo? Ontem  
**Gustavo Akira Uekita:** Ontem mesmo,  
**Erika Miwa Takahama:** mesmo.  
**Gustavo Akira Uekita:** ontem as eh pego aqui o momento exato para você. Só um segundo.  
**Erika Miwa Takahama:** Na o dash do data do Dog tá com as divisões certinhas já.  
**Gustavo Akira Uekita:** Já eh começou ontem às 4:25.  
**Erika Miwa Takahama:** Deixa eu anotar aqui. Eh, a as métricas de fronte a gente tem divisão também pela único 425,  
**Gustavo Akira Uekita:** Sim, a gente tem eh 425 de ontem  
**Erika Miwa Takahama:** né?  
**Gustavo Akira Uekita:** nos for ver lá em erros de biometric zap, você vai ter lá biometrias com erro por provider, biometrias biometrias coras por browser, utilização por device, biometrias que iniciaram por um processo por provedor, porcentagens de erros R.  
**Erika Miwa Takahama:** Tô tentando achar oita dog agora.  
   
 

### 00:08:05

   
**Erika Miwa Takahama:** Ai, era outra coisa.  
**Gustavo Akira Uekita:** E também pra gente saber quantas pessoas foram aprovadas, tem no do backend também tem no backend, que é biometrias aprovadas por provider até de ontem até hoje,  
**Erika Miwa Takahama:** Ah, vai.  
**Gustavo Akira Uekita:** ou seja, das 425 de ontem até agora, foram 232 biometrias da UNInco aprovadas.  
**Erika Miwa Takahama:** Hum.  
**Henrique Luiz Sousa:** E aí, gente, bom  
**Gustavo Akira Uekita:** Bandit.  
**Luiz Morais:** Bom  
**Henrique Luiz Sousa:** dia.  
**Gustavo Akira Uekita:** Tava falando da novidade boa. O único que tá em produção,  
**Luiz Morais:** dia.  
**Gustavo Akira Uekita:** tá indo bem,  
**Henrique Luiz Sousa:** Agora  
**Gustavo Akira Uekita:** tá com 89% de finalização de capturas e 100% de aprovação naquelas que possam.  
**Henrique Luiz Sousa:** hi.  
**Luiz Morais:** Melhor do que será.  
**Henrique Luiz Sousa:** Ué, eu acho que na finalização não, hein? Será? Se eu não me engano tava com 92,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** Era  
**Gustavo Akira Uekita:** é,  
**Henrique Luiz Sousa:** 93.  
**Gustavo Akira Uekita:** mas pode ser distorção por causa que a pessoa pode voltar depois, né?  
   
 

### 00:08:58

   
**Gustavo Akira Uekita:** Tem que verificar isso.  
**Henrique Luiz Sousa:** Boa. Precisa de um tempo maior, né, de espera ali da  
**Gustavo Akira Uekita:** Isso que a que ainda não deu nenhum  
**Luiz Morais:** 84.  
**Henrique Luiz Sousa:** amostra.  
**Gustavo Akira Uekita:** dia.  
**Luiz Morais:** Ah, 84 era documento. Desculpa,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** comp.  
**Gustavo Akira Uekita:** documento biometria tem uma finalização maior, normalmente é 92.  
**Henrique Luiz Sousa:** Ninguém. Eu acho que é até mais, né? Não, não.  
**Gustavo Akira Uekita:** É, é que roda entre esses números,  
**Henrique Luiz Sousa:** Ver aqui.  
**Gustavo Akira Uekita:** né? Depende do dia, tá? 92,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** 95.  
**Erika Miwa Takahama:** Não, no dash não tá aparecendo a único. Tá como único  
**Gustavo Akira Uekita:** Sim.  
**Erika Miwa Takahama:** mesmo,  
**Gustavo Akira Uekita:** No de tá como único aqui. Deixa eu ver aqui. É,  
**Erika Miwa Takahama:** que tá bugado?  
**Gustavo Akira Uekita:** tá como único. lá de de erros em biometric apps tá como único.  
   
 

### 00:09:49

   
**Gustavo Akira Uekita:** E no dashboard de biometria facial está como único  
**Erika Miwa Takahama:** Nossa, deixa eu só comparar rapidinho,  
**Gustavo Akira Uekita:** cére.  
**Erika Miwa Takahama:** porque o meu não tá aparecendo. Eu não sei se eu tô louca. Só aparece aqui nesse duas piradas  
**Gustavo Akira Uekita:** Ah, vai.  
**Erika Miwa Takahama:** no nenhum outro.  
**Gustavo Akira Uekita:** é que é um número tão é tão incisório se você pegar pelo  
**Erika Miwa Takahama:** Ah, tá que não  
**Gustavo Akira Uekita:** próximo pelo último mês que é capaz de ele não aparecer  
**Erika Miwa Takahama:** tá  
**Henrique Luiz Sousa:** Mas tem a tabela.  
**Gustavo Akira Uekita:** mesmo.  
**Henrique Luiz Sousa:** Rola um pouquinho para cima, ô Érica.  
**Gustavo Akira Uekita:** É, tem a tabela aqui.  
**Henrique Luiz Sousa:** Mais um pouquinho. Mais um pouquinho.  
**Gustavo Akira Uekita:** Aqui, ó,  
**Henrique Luiz Sousa:** Essa tabela que tá bem no topo aí,  
**Gustavo Akira Uekita:** o único aí,  
**Henrique Luiz Sousa:** ó.  
**Erika Miwa Takahama:** Ah,  
**Henrique Luiz Sousa:** Aí.  
**Erika Miwa Takahama:** tá.  
**Gustavo Akira Uekita:** ó.  
**Erika Miwa Takahama:** Verdade. Verdade. Esqueci que eu tô em um mês.  
   
 

### 00:10:35

   
**Erika Miwa Takahama:** É verdade.  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** E e e nem é bom pegar do último mês por causa que vai ter biometriz em produção da Único que era um pés, então capaz de a gente não ter nem finalizado  
**Erika Miwa Takahama:** Verdade.  
**Thiago Lobo Da Silva:** Не вид  
**Henrique Luiz Sousa:** É,  
**Erika Miwa Takahama:** Entendi.  
**Gustavo Akira Uekita:** elas.  
**Erika Miwa Takahama:** Deixa euar aqui.  
**Henrique Luiz Sousa:** mas ali na tabela, aquela tabela do meio mostra certinho por por fornecedor,  
**Erika Miwa Takahama:** Legal.  
**Henrique Luiz Sousa:** né?  
**Gustavo Akira Uekita:** Sim.  
**Henrique Luiz Sousa:** Legal. Maravilha. Provavelmente hoje eu vou subir para 50% a único, eh, se tiver tudo certo,  
**Gustavo Akira Uekita:** О.  
**Henrique Luiz Sousa:** pra gente usar a cota deles, né? Então, tem 7.000 biometrias que precisam passar até o final do  
**Gustavo Akira Uekita:** Угу.  
**Henrique Luiz Sousa:** mês.  
**Luiz Morais:** Henrique tá pensando em liberar o orquestrador. A gente precisa rever aquela aquele ponto de escuta.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** Ele não tá escutando a point transaction.  
**Henrique Luiz Sousa:** Acho que é bom.  
   
 

### 00:11:31

   
**Gustavo Akira Uekita:** A gente eu tenho que criar  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** Ele tá escutando só a análise quando chama o provider para finalizar a captura e para fazer a análise,  
**Gustavo Akira Uekita:** C.  
**Luiz Morais:** né? E aquele transaction tá acontecendo num momento  
**Henrique Luiz Sousa:** Uhum. Boa. Acho que vale vale ajustar isso sim. Ô Luiz,  
**Luiz Morais:** diferente.  
**Henrique Luiz Sousa:** pra gente ter efetivamente a contingência, né? quando falhar.  
**Gustavo Akira Uekita:** Bora. Bora.  
**Henrique Luiz Sousa:** Bora.  
**Luiz Morais:** Pronto. Acho que ontem começou pro Thaago, né? Essa da ordem essa aqui.  
**Thiago Lobo Da Silva:** О.  
**Luiz Morais:** Ah, eu tô nessa tesque de configurar o roteamento do edit. de biometria já na parte do fronte já. Eh, enquanto isso tô eh despachando esses últimos três PRs aqui. Esse aqui deu uma entalada porque passaram as fizeram 16 sugestões. Essas sugestões ah, como tem muitos arquivos, só aqueles débitos técnicos que a gente já tinha aceitado, só teve uma sugestão que era relevante mesmo. É, mesmo assim era de padrão, não era quebrante.  
   
 

### 00:13:06

   
**Luiz Morais:** E aí tinha duas outras coisas que era rápidas. Eu acabei fazendo porque era rápido, o resto eu só respondi. Aí até falou, comentei lá pro Aurélio que era a questão de débitos técnicos que a gente tinha aceitado, que aí expliquei e aí se deu uma segurada maior porque Mateus comentou, Aurélio comentou, colocou exchange e tudo aí teve essas respostas tudo e agora de manhã foi que eu vi que já deixou a aprovação, vou despachar, eu vou provar ele e subir. Eh, e tirei um tempo também para ver a apresentação. Eu vou fazer no Raão. Passei para, não sei se Henrique já conseguiu ver. Eu te passei o link, Henrique, para dar uma olhada lá como ficou. Eh, teve pouca diferença da da última versão que você tinha visto. Basicamente, ajustar mais o tom para o Rens e dar uma enxugada, porque lá vai ser 20 minutos.  
**Henrique Luiz Sousa:** Boa. Vou dar uma olhada nela agora,  
**Luiz Morais:** Eh,  
**Henrique Luiz Sousa:** tá? M.  
**Luiz Morais:** eh, sem impedimentos até a próxima de derrubar essa card aí de fronte de biometria, puxar outra outras. Isso aí.  
   
 

### 00:14:26

   
**Luiz Morais:** Próximo aqui,  
**Gustavo Akira Uekita:** É boa.  
**Luiz Morais:** ó.  
**Gustavo Akira Uekita:** Em relação aqui de remover o botão de experiência, a gente combinou que ia ser a parte de ignorar só a parte o Ah, não, que tá indônimo. É a última que tá indônico, não tem como a gente remover ele programaticamente, eu coloquei lá o comentário lá embaixo, eu acho. Ali, como na maneira definitiva de retirar o botão e comportamento de considerar um ano já está implementado, estarei fechando card. Eu fechei o card porque já tá implementado o comportamento, então não tem problema. A gente não tá recusando ninguém por causa desse que ele clicando em fechar o botão. A gente considera um ear.  
**Luiz Morais:** Chegou a ver se Ah, considerando um warning, né? Ele tá só reportando,  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** ele tá cancelando, não tá encerrando captura não,  
**Gustavo Akira Uekita:** Ah, não, só reportando.  
**Luiz Morais:** né? Boa. Então aí não tem problema não.  
**Gustavo Akira Uekita:** Só reporto.  
**Luiz Morais:** É bom até que monitore isso  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** aí.  
   
 

### 00:15:22

   
**Gustavo Akira Uekita:** tanto que na verdade a maioria dos erros erros que existem são esses, tipo que é o ou o usuário cancelou, ou o usuário colocou em segundo plano, ou o usuário clicou fora da tela.  
**Luiz Morais:** Acho que vale depois quando a gente tiver tempo fazer com que não seja sejado um erro, né?  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** Mas aí também exigente,  
**Gustavo Akira Uekita:** eu gosto e eh eu gosto de considerar um erro só pra gente  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** ter métrica sobre isso também.  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** Se tá difícil pro usuário saber o que que ele tem que fazer, se tá muito fácil de de sair da tela. A gente pode reclamar até com a único em relação a isso sobre usabilidade, né? Porque se tá muito fácil do usuário tomar um erro do SDK por causa que ficou em segundo plano, apareceu uma notificação ou qualquer coisa nesse sentido, eh, quer dizer que a experiência tá meio ruim pro próprio usuário, né?  
**Luiz Morais:** É,  
**Erika Miwa Takahama:** Quais são os três que você falou?  
**Luiz Morais:** vale avaliar.  
**Gustavo Akira Uekita:** Eh, clica fora do hotel, ou seja, por exemplo, o usuário clicou em qualquer eh qualquer componente fora do da experiência.  
**Erika Miwa Takahama:** Клика.  
**Gustavo Akira Uekita:** H, o usuário deixou em segundo plano, ou seja, ele foi fazer outra coisa no celular, ele foi pentear o cabelo,  
   
 

### 00:16:36

   
**Luiz Morais:** Ar o cabelo.  
**Gustavo Akira Uekita:** foi fazer qualquer coisa e ele tomou esse erro, né, porque tecnicamente ele saiu.  
**Erika Miwa Takahama:** Угу.  
**Gustavo Akira Uekita:** E quando ele clica em uma notificação ou alguma coisa nesse sentido e fica e o SDK dá um erro.  
**Erika Miwa Takahama:** O clicar fora da tela é porque ele é um modal. É isso?  
**Gustavo Akira Uekita:** Não, exatamente. Pensa assim, eh, você tem vários componentes que aparecem na frente da tela do seu celular quando você tá dentro deles, certo? Por exemplo, temos as notificações, temos outras coisas.  
**Erika Miwa Takahama:** Ah, tá, entendi.  
**Gustavo Akira Uekita:** Então o usuário provavelmente ou clicou em uma notificação ou só tirou ela da frente. Pode ser  
**Erika Miwa Takahama:** Aquele negócio do iPhone de abaixar os menus assim.  
**Luiz Morais:** saiu da tela para algum outro lugar.  
**Gustavo Akira Uekita:** isso.  
**Erika Miwa Takahama:** Entendi, entendi. Tá.  
**Gustavo Akira Uekita:** Aí ele toma esse erro. Eu tô revendo se isso realmente é todos os pontos que a que é possível de tomar desse erro, mas aparentemente é assim.  
**Luiz Morais:** A gente poderia considerar isso dropof também.  
   
 

### 00:17:40

   
**Luiz Morais:** Acho que tem. Acho que vale vale.  
**Gustavo Akira Uekita:** Uhum. Ah, mas o cliente normalmente volta e termina a experiência, tá gente? Então, maioria dos casos que teve de ontem até hoje, pelo menos eles terminaram a experiência e foram aprovados. Eh, tanto que tá me dando uma certa estranheza, 100% de aprovação, mas isso daí é outras coisas, né? com eh em relação ao componente residência no repositório desse spike, eu mandei pros meninos ontem darem uma olhada enquanto eu tô enquanto eu tô só finalizando a parte de da da Ken Point para chamar política que a gente tava falando ontem, né, que é o Gu falou para fazer no mesmo spike, se eu não me engano, pelo menos foi isso que eu entendi. Então eu já tô, já mandei pros meninos darem uma revisada enquanto eu tô enquanto eu tô já pensando nessa última parte do componente. Então peço para que eles vejam. Eu vou colocar aí depois, mas por enquanto eu tô pensando já no para chamar política, PR point para chamar política dentro dos nossos dentro do nosso fluxo. sem entendimentos.  
**Thiago Lobo Da Silva:** Boa.  
   
 

### 00:19:02

   
**Thiago Lobo Da Silva:** Ah, ontem passei a 2.1 ali, né, para pra Doni, paraa produção. Houve aprovação. Ah, 2.2 ali tava aguardando o review. Atualizei ontem porque tava stacked, né, com a 2.1. Teve um trabalhinho ali mais tranquilo e tô atuando ali na onda 3 já. A 3.1 tinha ido, mas ela também tava stacked. Daí tive que atualizar bastante coisa porque a 2.2 foi e voltou. Ã, hoje eu quero fazer uns testes também o máximo possível em relação a as limite das cotas ali, né? Além dos dos unitários. Acho que eu conversar com o pessoal aí para ver o que a gente pode fazer, mas sem impedimentos. Eh, tá indo bem. Só ter um pouco mais de de review hoje. Acho que só 3.2 vai também. Tem impedimentos, pessoal.  
**Gustavo Akira Uekita:** Algum pos dele, pessoal?  
**Thiago Lobo Da Silva:** Não, a gente tem agenda hoje de plan, né?  
**Gustavo Akira Uekita:** É isso.  
   
 

### 00:20:32

   
**Thiago Lobo Da Silva:** Boa.  
**Gustavo Akira Uekita:** Ã,  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** amanhã a gente tem o Aend Projecttecch, vai ser no mesmo horário da nossa da, então vai ser assim.  
**Thiago Lobo Da Silva:** Fazer a C, né?  
**Henrique Luiz Sousa:** A gente faz assim que isso  
**Gustavo Akira Uekita:** Вот.  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** Tá tendo uns workshops de a gente deveria entrar em todos ou não fica a critério?  
**Henrique Luiz Sousa:** vai hoje. Você se refere ao que vai ter  
**Thiago Lobo Da Silva:** É,  
**Luiz Morais:** Ah,  
**Thiago Lobo Da Silva:** hoje temão,  
**Henrique Luiz Sousa:** hoje?  
**Luiz Morais:** teve um ontem e é,  
**Thiago Lobo Da Silva:** né?  
**Luiz Morais:** teve um ontem,  
**Gustavo Akira Uekita:** Угу.  
**Luiz Morais:** vai ter um hoje agora aqui online, estação de ar aparecendo para vocês.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** E amanhã vai ter outro também, workshop 3. Eu entrei no de ontem só para ver se não tinha nada. Vai sobrepor o que eu vou falar amanhã para mim.  
**Henrique Luiz Sousa:** É, é, eu vou tirar aquela agenda de que e até que ia até  
**Luiz Morais:** Carregamos.  
**Henrique Luiz Sousa:** amanhã. Eh, e tá tá com muito muitas agendas sobre isso, né?  
   
 

### 00:21:36

   
**Luiz Morais:** É verdade.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Quem sabe na próxima aí é uma agenda mais profunda,  
**Henrique Luiz Sousa:** A já.  
**Luiz Morais:** pegar mais um ponto e aprofundar que o pessoal que eu tenho percebido,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** tá mais teórico. Teve até alguns exemplos de uso, mas assim mais técnicas de promp dinheiro, aquelas mais iniciais,  
**Henrique Luiz Sousa:** É.  
**Luiz Morais:** o resto mais  
**Thiago Lobo Da Silva:** Uhum.  
**Luiz Morais:** teórico.  
**Thiago Lobo Da Silva:** Eu eu assisti um pouco ontem também, mas é muito técnical ainda, né?  
**Luiz Morais:** É, não aprofundou muitos pontos,  
**Henrique Luiz Sousa:** Eh,  
**Luiz Morais:** não muito avançada, mas técnicas de conversar com o chat ainda nessa linha.  
**Henrique Luiz Sousa:** Mhm.  
**Thiago Lobo Da Silva:** Bem básico.  
**Luiz Morais:** O Evandro vai trazer amanhã mais de R, mais alguma coisa mais profunda, mas também é tanto conteúdo de a cara que ele vai trazer por uma linha. Não que eu traço vou trazer se fosse aprofundar também é parecido os temas, mas também já é outra linha, é muito  
**Henrique Luiz Sousa:** Tá.  
**Luiz Morais:** conteúdo.  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** É, acho acho que vale a gente ir avaliando, né? Às vezes a gente entra ver como é que eh qual que vai ser a linha e sai,  
   
 

### 00:22:32

   
**Luiz Morais:** Uhum.  
**Henrique Luiz Sousa:** né? Não sei. Eh, não precisamos ir em todos, mas é importante que a gente evolua no tema. Acho que acho que essa é a a mensagem aí.  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Eu deixo um background aqui,  
**Henrique Luiz Sousa:** Eh,  
**Luiz Morais:** fico só escutando. Quando tem um assunto mais interessante, eu vou paraa tela  
**Henrique Luiz Sousa:** é, eu tenho feito isso também. Eh,  
**Luiz Morais:** e  
**Henrique Luiz Sousa:** aqui fala que a Maria Moreira lá de AI Factory vai compartilhar uns casos de experiências reais deles, né?  
**Luiz Morais:** foi ela que apresentou ontem também. Ontem ela apresentou na prática técnica de promp  
**Henrique Luiz Sousa:** É  
**Luiz Morais:** de  
**Thiago Lobo Da Silva:** Eu  
**Gustavo Akira Uekita:** Ai factory,  
**Henrique Luiz Sousa:** boa.  
**Gustavo Akira Uekita:** né?  
**Henrique Luiz Sousa:** É a de ontem eu não fui convidado,  
**Gustavo Akira Uekita:** também não.  
**Henrique Luiz Sousa:** né?  
**Luiz Morais:** teve umas umas mensagens no Sle para se inscrever. Eu me escrevi, não sei se conheço.  
**Henrique Luiz Sousa:** Ah,  
**Thiago Lobo Da Silva:** acho que Mas eu tô aqui é workshop 2 e3 amanhã,  
**Henrique Luiz Sousa:** entendi.  
   
 

### 00:23:21

   
**Luiz Morais:** Só  
**Thiago Lobo Da Silva:** né?  
**Henrique Luiz Sousa:** Boa. Mas beleza. Acho que a gente vai analisando aí.  
**Gustavo Akira Uekita:** อ  
**Henrique Luiz Sousa:** Qualquer coisa sai também. E  
**Thiago Lobo Da Silva:** É,  
**Henrique Luiz Sousa:** vamos.  
**Thiago Lobo Da Silva:** parece que é é com turmas eh separadas mesmo.  
**Henrique Luiz Sousa:** Ah, tá.  
**Thiago Lobo Da Silva:** Tipo aqui, ó, o programa é destinado para toda a nave,  
**Henrique Luiz Sousa:** sentido.  
**Thiago Lobo Da Silva:** mas com turmas mensais e menores para garantir a qualidade e troca.  
**Henrique Luiz Sousa:** Uhum.  
**Thiago Lobo Da Silva:** O objetivo é ter turmas até chegar em 100% da  
**Henrique Luiz Sousa:** Boa.  
**Thiago Lobo Da Silva:** tripulação.  
**Gustavo Akira Uekita:** O que a gente tem que fazer também é aquela ideia que o o Thiago tinha comentado lá no grupo de a gente padronizar entre a gente também paraas pra gente  
**Luiz Morais:** Isso.  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** meio que quizar tudo que a gente tá fazendo, como a gente tá fazendo. Mas isso a gente pode criar uma agenda pra gente conversar um pouco ou a gente pode ir conversando assim também.  
**Thiago Lobo Da Silva:** É. Compartilhando assim com essa semana e a gente vai trazendo um pouco na dele e aí semana que vem mais tranquilo a gente pode marcar com todos.  
**Gustavo Akira Uekita:** Sim.  
**Thiago Lobo Da Silva:** Pois é, né?  
**Henrique Luiz Sousa:** Beleza. S.  
**Thiago Lobo Da Silva:** Se adaptando ao engineering,  
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** né?  
**Gustavo Akira Uekita:** Ei, I first também, né?  
**Thiago Lobo Da Silva:** Pois é. Pois é, pois é.  
**Luiz Morais:** Depois eu compartilho com vocês uns aprendizados aqui com harness engineer de paper clip mais open specular há uns dias já no meu luislab.com.  
**Gustavo Akira Uekita:** É isso, pessoal. Mais algum ponto?  
**Luiz Morais:** Valeu.  
**Thiago Lobo Da Silva:** No mais é isso, né?  
**Gustavo Akira Uekita:** Beleza, pessoal. Eh, bom almoço,  
**Thiago Lobo Da Silva:** É nós.  
**Gustavo Akira Uekita:** bom trabalho. E aí, pessoal? Até mais tarde.  
**Erika Miwa Takahama:** Valeu,  
**Thiago Lobo Da Silva:** É nós,  
**Erika Miwa Takahama:** pessoal.  
**Thiago Lobo Da Silva:** rapaziada. Valeu,  
**Luiz Morais:** Valeu, pessoal. M.  
   
 

### A transcrição foi encerrada após 00:25:17

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr