# **ð Observações**  

 ago. 19, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA4MTlUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?usp=drive_web&tab=t.dy1m6tt30o6h) 

  
  

### **Resumo**

Reunião de alinhamento técnico cobriu entregas, estabilização de ambientes e estratégias para otimização de conversão.  
  
**Atualizações técnicas e fluxo**  
A equipe finalizou a integração de quitação e a estrutura de orquestração de testes. O foco atual reside na conclusão das telas de edição e estabilização do ambiente de staging.  
  
**Performance e funil comercial**  
A análise de métricas apontou conversão de 5,7% para o perfil ouro, evidenciando necessidade de melhorias para perfis específicos. Decidiu-se manter o investimento contínuo na nova esteira para atingir metas.

  
  

### **Próximas etapas**

  - \[Vinicius Rodrigues\] Publicar release: Publicar a mensagem de release no canal do projeto.
  - \[Vinicius Rodrigues\] Ajustar CNPJ: Implementar a validação de formato e a máscara no campo CNPJ dentro do cadastro.
  - \[Vinicius Rodrigues\] Comunicar fluxo: Compartilhar o vídeo explicativo do fluxo completo no canal de comunicações.
  - \[Renan Santos, Tatiana Nogueira\] Alinhar prioridades: Realizar reunião para organizar as próximas prioridades do time.
  - \[Marcelo Rodrigues (Marcelinho), Ronaldo Dias\] Revisar relatório: Analisar os dados do relatório para identificar e corrigir os itens não testados.
  - \[Ronaldo Dias\] Enviar apresentação: Submeter a apresentação da Monthly Review até o meio-dia.
  - \[Marcelo Rodrigues (Marcelinho)\] Revisar monitoramento de alertas: Revisar as configurações de monitoramento para alertas de prioridade 5 e garantir o envio adequado de notificações.
  - \[Ronaldo Dias\] Investigar falhas no Data Dog: Investigar discrepâncias entre os logs do Data Dog e os registros internos de contratos assinados.
  - \[Marcelo Rodrigues (Marcelinho)\] Ajustar nível de alerta: Alterar o status de notificações do sistema de erro para aviso para reduzir a poluição nas métricas.
  - \[Ronaldo Dias\] Gerar lista de leads: Criar e enviar para o time comercial uma listagem de leads com potencial de assinatura para incentivar o fechamento de contratos.
  - \[O grupo\] Analisar conversão de perfis: Realizar análise de conversão para novos perfis de clientes e identificar gargalos na esteira comercial.

  
  

### **Detalhes**

  - **Entrega de Quitação e Débitos**: Vinicius Rodrigues finalizou as tarefas relacionadas à entrega de "Q" (quitação), focando na adesão aos padrões do projeto ([00:00:11](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.55uvcgu6wq47)). Tatiana Nogueira e Vinicius Rodrigues alinharam que o foco principal desta entrega é o processo de quitação, sendo a visualização de débitos veiculares, como multas e IPVA, uma funcionalidade extra apresentada nessa aba ([00:08:57](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.15qeks5uf6mu)). A integração com a formalização foi otimizada, reaproveitando a decisão assistida existente, e novos motivos de encerramento específicos para quitação foram implementados para apoiar o fluxo ([00:10:00](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.xdue08fb0dtn)).
  - **Orquestração de Steps e Testes**: Gustavo Bertolino finalizou o "Pull Request" (PR) dos novos steps sem ativação e comunicou as áreas de reestruturação e contratos ([00:00:11](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.55uvcgu6wq47)). Ficou definido que o time orquestrará a parte dos steps e a lógica, embora Gustavo esteja focado na semana de "sniper" ([00:01:40](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.2travdpy4mbi)). Os testes serão realizados em ambiente de staging e, uma vez que a interface de revisão esteja pronta, o time conduzirá o teste de ponta a ponta do orquestrador ([00:02:32](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.x2m609i9rk4z)) ([00:28:52](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.hbbw0bsr7he0)).
  - **Edição de Proposta e Interface**: Mariana Munari atualizará os componentes do design system para finalizar a tela de edição, enquanto Mateus Alcova preparará o cenário no "Backend for Frontend" (BFF) ([00:04:31](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.7hzmj8wouuup)). A primeira fase da iniciativa foca no fluxo direto para a revisão de contratos, visando evitar o acoplamento de sistemas, e a segunda fase incluirá o loop de reexecução de política ([00:03:27](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.dahqbksh1zng)). Adicionalmente, Mateus Alcova ajustará a validação e a máscara de CNPJ no frontend para mitigar erros de cadastro ([00:17:38](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.shzmzskc3hr8)).
  - **Relatório e Estrutura de Refluxo**: Marcelo Rodrigues (Marcelinho) concluiu a parte do relatório, mas ressaltou a necessidade de ajustes antes de uma apresentação formal, visto que o documento ainda aponta itens não testados ([00:05:44](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.el9c1e6o0ntj)). Paralelamente, Marcelo Rodrigues (Marcelinho) está desenvolvendo a funcionalidade mínima para a estrutura de refluxo focada em ativos, buscando uma solução genérica e expansível que será documentada para análise do restante da equipe ([00:06:49](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.clbgr7vujn5l)).
  - **Estabilização do Ambiente de Staging**: Foram realizados ajustes no ambiente de staging para estabilizar alertas que estavam sobrecarregando o sistema, com colaboração direta de Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) ([00:07:52](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.ttn5nh1xdp8k)). Renato Filippelli observou que houve falta de logs recentes em momentos específicos, o que pode impactar a precisão dos alertas monitorados no DataDog ([00:32:38](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.lxw4pduvgn1c)).
  - **Validação de Contratos e Templates**: Ronaldo Dias reforçou a importância de verificar possíveis mudanças nos templates de contrato da Unidade de Negócio, assegurando que eles sigam os padrões da esteira antiga ([00:11:55](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.m6hnx9nva5i1)). A equipe validará em staging se ajustes são necessários e se as variáveis de "Banking Service Provider" (BSP) estão pré-configuradas, garantindo que o contrato final reflita corretamente as informações de quitação ([00:14:26](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.248jdvtn79ut)).
  - **Comunicação do Fluxo**: Erika Miwa Takahama sugeriu que, antes da liberação oficial para todos, o time documente e socialize o novo fluxo de trabalho (formalização, comercial e retorno) através de um vídeo no canal da equipe, garantindo que todos estejam alinhados sobre o funcionamento do processo ([00:18:41](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.gi0mf328cprt)).
  - **Priorização e Refinamento**: Renan Santos cancelou as reuniões de refinamento por falta de pautas prontas, visto que a implementação das telas depende de definições de layout e que a terceira fase de quitação exige mais discussões de negócio ([00:20:30](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.6wwuzp2c62ap)). O foco imediato permanece na conclusão das telas e na execução dos testes de revisão ([00:23:03](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.k6wfc1c072s4)) ([00:28:52](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.hbbw0bsr7he0)).
  - **Monitoramento de Leads e Conversão**: Ronaldo Dias está estruturando uma lista para que o time comercial atue sobre leads prestes a expirar, buscando aumentar a conversão de contratos ([00:29:46](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.7y5cz7jl7iv2)). Foi discutida a cadência de mensagens enviadas aos clientes e a falta de métricas precisas sobre a entrega real dessas comunicações, que podem sofrer interferência de fatores externos, como filtros de spam ([00:33:40](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.aylzr8mu1x0g)).
  - **Performance do Funil**: Ronaldo Dias apresentou métricas do dashboard, observando uma conversão de 5,7% para o perfil "ouro", valor próximo ao da esteira antiga, mas destacou uma queda significativa no estágio de formalização para perfis não "ouro" ([00:35:41](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.h63yjuo3ra0k)) ([00:42:40](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.8v5r92wn3y0o)). O objetivo do time é atingir uma conversão entre 4% e 6% até o final do ano para viabilizar as metas de volume de contratos ([00:41:14](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.1pv2obt0f32b)).
  - **Desafio dos Perfis (IK e Não Dono)**: Ronaldo Dias alertou que o público de "IK" (quitação) e "não dono" representa cerca de 43% do volume no topo do funil. A estratégia para atingir as metas de negócio exige aumentar a conversão desses perfis, que atualmente possuem conversão baixa e apresentam desafios de atrito, sendo uma área prioritária para futuras análises e atuações ([00:45:47](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.e3i0it3cl28w)) ([00:52:26](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.j6f4og6lmlje)).
  - **Perspectiva de Longo Prazo**: Vinicius Rodrigues questionou sobre a possibilidade de desabilitar a esteira antiga caso os números não alcancem as metas estabelecidas. Ronaldo Dias esclareceu que não existe um caminho de volta e que o investimento realizado no projeto justifica a continuidade, com o time mantendo o foco em melhorar a conversão da nova esteira para atingir o patamar de performance desejado ([00:49:09](https://docs.google.com/document/d/17nEBlycLcwqXeYMcb6NPxyT7_GgmnVMBOFfrqlownCc/edit?ouid=108913238464406425154#heading=h.b8x1n5r6ilbn)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=8_aMyAxH7XiOPjtFWYrwDxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 19, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:11**

  

**Vinicius Rodrigues:** Eita, então, começando aqui por mim, finalizei as tes ali relacionadas à entrega de Q. Eh, o que tem agora, tenho alguns débitos aqui que eu que eu anotei, que eu fui coletando ali durante os reviews. Eh, mas é mais coisa eh para seguir os padrões ali do projeto, tá? Eh, hora ou outra um Hul assumia mais trabalho do que devia, coisas similares, mas eh de entrega tá feito. Eh, isso aqui já tô postando no canal e aí mais tarde eu publico a mensagem de release ali, tá? Beleza, passando aqui pro G.

**Tatiana Nogueira:** Vou dar uma olhada.

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** Bom, eh, coloquei lá em mergei os o PR do dos steps novos lá sem sem ativação, comuniquei lá o pessoal de restructing e contracts também. Aí tem os próximos passos, deixei lá comunicado também. Eh, sobre essa incode review, é a investigação que eu fiz ali, análise de uma Pode

**Renato Filippelli:** Gu,

**Gustavo Bertolino:** falar.

**Renato Filippelli:** desculpa, não entendi a parte ali do dos steps. Quem que vai pegar?

**Gustavo Bertolino:** Então, aí ficou o PR de ativar em stagar em staging, né? Aí eu não sei quem vai pegar porque eu tô no na semana de sniper, mas eu deixei os próximos passos lá certinho.

  
  

### **00:01:40**

  

**Marcelo Rodrigues (Marcelinho):** Mas é pro nosso time,

**Gustavo Bertolino:** Aí você pode dar uma olhada lá.

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** é nosso time que vai tocar essa parte do dos do dos steps e da lógica ali no orquestrador.

**Marcelo Rodrigues (Marcelinho):** É, eu concordo que não faz sentido você puxar mesmo. Acho que tem ficar realmente ali focado em sniper. Mas aí qualquer coisa a gente pode combinar o jogo. A gente precisa ver só essa ponte aqui, quem que vai puxar,

**Renato Filippelli:** Eh

**Marcelo Rodrigues (Marcelinho):** Renato, eh, quem que vai orquestrar a parada toda ali. Tipo, ó, liga. A gente pode ligar aqui, mas precisar de algum sinal lá, acho que da galera testando ou testar em conjunto, a gente precisa combinar isso, né?

**Renato Filippelli:** acho que precisa de um er nosso.

**Renan Santos:** Só me dúvida.

**Renato Filippelli:** Sou nesse nessa atividade.

**Marcelo Rodrigues (Marcelinho):** Вот.

**Renan Santos:** A gente tá para testar agora a mudança do orquestrador para aqueles steps novos, mas a tela a gente não fez ainda,

**Gustavo Bertolino:** É, aí eu deixei isso claro lá na na trad também.

**Renan Santos:** certo?

  
  

### **00:02:32**

  

**Vinicius Rodrigues:** Ne.

**Gustavo Bertolino:** A gente pode testar em stage, é só dar um toque ali no step de propos review para ele seguir adiante pros steps de contracts. Mas a gente não pode colocar isso em pródig. Tem que esperar a iniciativa de edição de propósito ficar pronta, a fase um, para então esses steps de de contracts irem paraa produção. Então tem uma coisa, a uma coisa tá amarrada com a outra,

**Renan Santos:** Tá beleza.

**Gustavo Bertolino:** tá?

**Mateus Alcova:** E,

**Renato Filippelli:** E essa a gente tá puxando de edição de proposta.

**Mateus Alcova:** e também Isso.

**Renato Filippelli:** Yeah.

**Mateus Alcova:** E também a Renato de Contracts,

**Gustavo Bertolino:** Isso.

**Mateus Alcova:** ela jáou aquela questão dos steps de de contracts, ela já fez a PR no CJ web também, sabe?

**Gustavo Bertolino:** Ah,

**Mateus Alcova:** Tem tem esse ponto também.

**Gustavo Bertolino:** de saber quando tem que ir direto para pra tela de

**Mateus Alcova:** Isso.

**Gustavo Bertolino:** assinatura.

**Mateus Alcova:** Aham. Eu fiz vários reviews lá também no nessa nessa tarefa.

**Gustavo Bertolino:** Ah,

**Mateus Alcova:** Acho que tá tá em con de review ainda.

**Gustavo Bertolino:** legal.

**Mateus Alcova:** Eh, mas tem essa pontinha aí também que ela já puxou por lá, sabe?

  
  

### **00:03:27**

  

**Gustavo Bertolino:** Boa.

**Vinicius Rodrigues:** Fechou.

**Renato Filippelli:** Aí só tô na dúvida quando que qual que é a estimativa que a gente tem de adição de propósito.

**Gustavo Bertolino:** Eu acho que até semana que vem a gente já tem algo pronto já, porque tem a fase um e fase dois, né? A gente tem a fase um que é de ir direto para de proposal review para os steps de contracts e depois a gente vai ter o lope para reexecutar a política. Então, a gente fasiou eh para justamente não ter essa esse acoplamento, né? a gente pode ter uma fase, um uma entrega, uma um primeiro rollout com esse fluxo direto e depois com o lope ali de reexecutar a política de de contrato.

**Renan Santos:** Vamos voltar nesse assunto no pós dele. A gente passa pelo M, pela Mara ali, a gente pega um status das telas lá também, tá? Tá, dependendo se tiver bem avançado, a entrega agora é revisão só sem o lucro. Então, se a gente já tá com o crestador funcionando para revisão e a tela tá quase pronta, já entrega, tipo, essa semana ou já no início da próxima, sabe? E depois a gente foca na parte de edição, que é o tanto pro FR quanto pro

**Gustavo Bertolino:** É,

  
  

### **00:04:31**

  

**Renan Santos:** back.

**Gustavo Bertolino:** tipo, pro início da semana, da próxima semana, acho que já a o fluxo direto já estaria meio que já pronto. Pronto para para subir agora o fase dois até o final da semana que vem. Eu acredito que já estaria estaria pronto.

**Vinicius Rodrigues:** Pô, aproveitar que tá no mesmo assunto, então já vou pular direto paraa mar aqui. M.

**Mariana Munari:** Bom dia. Eu ainda não puxei o os componentes, tá? Então a tela ainda não tá quase pronta. Eu vou puxar ela agora. Eu preciso atualizar a biblioteca ainda do design system e aí eu já começo os componentes, mas acredito que vai ser mais rápido agora pelas mudanças que o pessoal de Zen fez, né, com as melhorias lá no no Figma. E essa que tá em desenvolvimento é a parte da estrutura. Acho que só tem uma tarefa do Mateus agora, que eu acabei de cancelar a de rotas. E aí acho que dá para fechar quando ele finalizar a parte dele. Yes.

**Mateus Alcova:** Bom, galera, eh, bom, eu puxei essa aí que é basicamente eh preparar o cenário ali paraa Mari,

**Vinicius Rodrigues:** Boa.

**Mateus Alcova:** o no lado do BFF, né?

  
  

### **00:05:44**

  

**Mateus Alcova:** Ter todos os os dados ali para ela para renderizar em tela. Eh, e é isso aí. Vou precisar gerar os pacotes de esquima gateway, que é o nosso padrão dos widigats. E é rapidinho.

**Vinicius Rodrigues:** Beleza.

**Marcelo Rodrigues (Marcelinho):** Bom, eu terminei a parte lá do do relatório, então já tá funcionando aí. Depois eu vou ver com você aí, Ronaldo, essa parte ali pra gente já até levar lá para um pro para pro Maçã, né? Isso daí. Só que assim, a gente acho que não seria bom a gente reportar agora. Precisaria fazer um ajuste porque não vai gerar questionamento porque ele, o relatório pegou coisas que a gente não tá testando.

**Ronaldo Dias:** Não tá cobrindo.

**Marcelo Rodrigues (Marcelinho):** Então tem lá itens não testados, tem lá seis amarela apontando.

**Ronaldo Dias:** Ah,

**Marcelo Rodrigues (Marcelinho):** Então a gente precisa melhorar a cozinha aqui antes de

**Ronaldo Dias:** boa, cara.

**Marcelo Rodrigues (Marcelinho):** visitar.

**Ronaldo Dias:** Eu nem consegui parar para ver o relatório que você mandou. Essa semana estamos no caos, mas eu acho que até o meio-dia não tem escolha para parar o caos porque tem que mandar a apresentação da Monfley

  
  

### **00:06:49**

  

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Ronaldo Dias:** Review. Estamos a s dias aqui já no no caos das lideranças. Ontem era eu, eu Marcelo, quase 10 horas da noite editando apresentação. Calma. Acho que hoje até o meio-dia tem que mandar de qualquer jeito. Então à tarde eu já volto no ritmo de cruzeiro, tá? Aí eu vejo com calma também.

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Não, beleza. É, aí eu tô tocando a parte aí do desse estudo de refluxo, né, essa estrutura de refluxo, porque aí inevitavelmente pra gente habilitar o o ponto lá do segundo ponto do pressure test do orquestrator lá, que é validar o refluxo de alteração dado de garantia,

**Vinicius Rodrigues:** Ja.

**Marcelo Rodrigues (Marcelinho):** a gente precisa ter funcionalidade. Então eu tô fazendo a funcionalidade mínima focada lá naquilo que a gente conversou em asset.

**Ronaldo Dias:** Ага.

**Marcelo Rodrigues (Marcelinho):** Então é a entrega mínima pra gente colocar asset mais uma eh configuração expansível, né, para ser genérico, até para coisas que não são da lápis, são estímulos externos. Já já fiz aqui, tô só revisando mesmo. Aí eu vou mandar documento para vocês, tá?

  
  

### **00:07:52**

  

**Marcelo Rodrigues (Marcelinho):** Para vocês verem a solução ali, o que que vocês acham. E é isso. E aí teve algumas alguns perr que eu mandei também pra gente melhorar lá aquela questão que tá o ambiente de stagem agora que a gente tem a gente acertou lá os as coisas, né, Gas, os alertas ali, agora ele começou a metralhar lá e a gente precisa só estabilizar essas paradas aí. Então,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** deixa eu ver alguns per que a gente mandou lá sobre

**Gustavo Bertolino:** é, eu subi um.

**Marcelo Rodrigues (Marcelinho):** isso.

**Gustavo Bertolino:** Marcelinho subiu acho que um ou dois no Marcelinho? Boa.

**Marcelo Rodrigues (Marcelinho):** Isso é a LAP tava com pó de só de SQS, aí fica difícil. Tudo

**Gustavo Bertolino:** Sim.

**Vinicius Rodrigues:** Boa. Muito bom. Então, para finalizar, Renato, tem que perguntar. Renato quer falar.

**Renato Filippelli:** Não, agora se eu tenho coisa para falar também não.

**Gustavo Bertolino:** Так.

**Vinicius Rodrigues:** Boa. Então é isso. Acho que do board fechamos.

**Renan Santos:** Boa. A gente a Tati tinha comentado do dúvidas ali, Tati de débitos e K débitos, na verdade é mais que

  
  

### **00:08:57**

  

**Tatiana Nogueira:** já passou tudo. É, então é isso que eu fiquei confusa. Falei: "Caramba, tem um monte de coisa nessa entrega daí.

**Renan Santos:** débito.

**Tatiana Nogueira:** Eh, e que é uma coisa, débitos veiculares é outra". Aí eu queria ter mais claro aqui do que que foi eh entregue.

**Vinicius Rodrigues:** É boa. Eh, eu acho que e eh são as duas coisas, né? Eh, então a gente acrescentou no ali no backoffice, nas decisões assistidas, a nova aba de débitos e através dessa aba que a gente consegue fazer o processo de quê? Que é a coleta ali do do das informações do do boleto e do e do e do

**Tatiana Nogueira:** do boleto,

**Vinicius Rodrigues:** financiamento. Então,

**Tatiana Nogueira:** tá?

**Vinicius Rodrigues:** acho que na hora da gente, talvez na hora de da gente anunciar, talvez vale mais focar no processo de que e não em débito, né? Porque débito é

**Tatiana Nogueira:** é, e colocar o débito como um extra, tipo,

**Vinicius Rodrigues:** uma

**Tatiana Nogueira:** além disso, caso o cliente tenha algum débito veicular, como por exemplo, multa, IPVA, né, eh, eles também são serão apresentados nessa nessa aba.

**Vinicius Rodrigues:** certo

  
  

### **00:10:00**

  

**Tatiana Nogueira:** Foi isso que eu entendi, né? Então,

**Vinicius Rodrigues:** isso.

**Tatiana Nogueira:** essa aba ela vai servir tanto pro eh comercial poder anexar lá os o boleto, eh contrato, né, os documentos necessários e preencher os campos necessários quanto visualizar ali os débitos

**Vinicius Rodrigues:** Então, perfeito. Eh, é,

**Tatiana Nogueira:** veiculares.

**Vinicius Rodrigues:** acho que a gente pode realmente vender como processo de Q e com esse extra aí de poder ver os débitos associados na proposta, né?

**Tatiana Nogueira:** Tá aí só uma dúvida. atrelado aí, você tem que ter uma tarefa ali pro pro comercial, né, pegar eh entrar em contato com o cliente, pegar esses dados e também isso derivar paraa formalização, para ele analisar e depois isso cair lá para BSP. Essa essa parte já não tá construída,

**Vinicius Rodrigues:** Uhum.

**Tatiana Nogueira:** né? A gente tá

**Vinicius Rodrigues:** Não,

**Tatiana Nogueira:** desenvolvendo.

**Vinicius Rodrigues:** essa a gente reaproveitou o a a decisão assistida que já que já que já

**Tatiana Nogueira:** Uhum.

**Vinicius Rodrigues:** existia.

**Tatiana Nogueira:** Tá bom. Essa parte tá pronta. Agora a parte chegar paraa formalização também tá construída.

**Vinicius Rodrigues:** também porque eh novamente, né, hoje quando o consultor comercial já finaliza alguma tarefa,

  
  

### **00:11:04**

  

**Tatiana Nogueira:** Uhum.

**Vinicius Rodrigues:** volta paraa formalização.

**Tatiana Nogueira:** Tá.

**Vinicius Rodrigues:** O que a gente acrescentou agora foi do lado de formalização novos motivos deenciamento,

**Tatiana Nogueira:** E aí?

**Vinicius Rodrigues:** que são motivos específicos para

**Tatiana Nogueira:** Uhum. Boa. E aí, eh,

**Vinicius Rodrigues:** IQ.

**Tatiana Nogueira:** tem algum ajuste em motores?

**Renan Santos:** Não,

**Tatiana Nogueira:** A gente bateu isso com eles,

**Renan Santos:** agora não.

**Tatiana Nogueira:** tá? Então, eh, tá. Então tá tudo pronto de que externo da

**Vinicius Rodrigues:** Aí, aí você comentou sobre BSP, né? Eh, que são os próximos passos aqui.

**Tatiana Nogueira:** Aham.

**Vinicius Rodrigues:** Eh, tem algum ponto também para alinhar?

**Tatiana Nogueira:** É só para garantir que tá chegando lá para eles conseguirem

**Vinicius Rodrigues:** É porque agora a gente isso é,

**Renan Santos:** BSP.

**Vinicius Rodrigues:** a gente coletou o IQ.

**Tatiana Nogueira:** quitar.

**Vinicius Rodrigues:** Agora quem é que vai agora quem é o que vai usar essa informação para para poder quitar a

**Tatiana Nogueira:** Vai ser

**Vinicius Rodrigues:** dívida?

**Renan Santos:** A BSP vai usar essa informação para confirmar um teste, cara. fazer um teste em stagem,

**Tatiana Nogueira:** a palavra.

**Renan Santos:** fazer o upload de documento e chegar até alguém deles lá.

  
  

### **00:11:55**

  

**Tatiana Nogueira:** Vamos fazer um teste.

**Renan Santos:** Aí o time de conta te pode ajudar com essa validação,

**Ronaldo Dias:** É, acho que o Mat levantou um ponto importante que também.

**Renan Santos:** tá?

**Tatiana Nogueira:** Isso.

**Ronaldo Dias:** É legal a gente só confirmar com se tem alguma mudança de template ali do contrato,

**Vinicius Rodrigues:** Mudança de

**Renato Filippelli:** Template é da BU,

**Ronaldo Dias:** que é um contrato diferente.

**Renato Filippelli:** tá gente?

**Ronaldo Dias:** É um contrato

**Vinicius Rodrigues:** template.

**Renato Filippelli:** Template é da BU,

**Ronaldo Dias:** diferente.

**Renato Filippelli:** eles vão falar isso, mas a princípio tem mudança.

**Tatiana Nogueira:** Eh,

**Renato Filippelli:** Aí é a gente que tem que

**Vinicius Rodrigues:** É bom.

**Ronaldo Dias:** Tá, então precisamos

**Renato Filippelli:** ver.

**Mateus Alcova:** Ô, da hora isso, hein,

**Ronaldo Dias:** ver.

**Mateus Alcova:** Renato? Mas qual, qual então é o layout da nossa template? A gente não sabe. É W,

**Vinicius Rodrigues:** É

**Gustavo Bertolino:** А A gente,

**Renato Filippelli:** É nosso.

**Mateus Alcova:** mas

**Gustavo Bertolino:** a gente sabe sim,

**Vinicius Rodrigues:** da

**Renato Filippelli:** É.

**Gustavo Bertolino:** tá lá em tá em tá em AutoC.

**Mateus Alcova:** sabe,

**Gustavo Bertolino:** O ID do template é a gente que

  
  

### **00:12:35**

  

**Mateus Alcova:** ó.

**Ronaldo Dias:** Eh

**Mateus Alcova:** Que legal, cara. Será bom dar uma visão.

**Tatiana Nogueira:** mama Não.

**Gustavo Bertolino:** passa.

**Vinicius Rodrigues:** é porque inverteu quando na primeira integração com contract a gente a gente que precisou criar o template. A gente cadastrava e fornecia para eles o ID na hora de na hora da assinatura. Aí eles passaram a absorver isso. Não precisa me enviar o ID. Eu já voltei o ID por conta própria. Agora voltou de novo. Agora a gente pessa ID, mas a criação do template já era feita por nós anteriormente.

**Renan Santos:** Mas uma uma dúvida aí, Renato, tipo, é da BU, eh, você precisa ter que explícito lá quem que decide quando você fala BU,

**Renato Filippelli:** Bu

**Renan Santos:** mas quem que é B?

**Renato Filippelli:** nosso é bu,

**Renan Santos:** Nossa, nosso time aqui,

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** É, somos da BU,

**Renato Filippelli:** A

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** Eu acho que dá pra gente dá pra gente ver como os a esteira

**Renato Filippelli:** equ

**Renan Santos:** tá?

**Ronaldo Dias:** antiga até onde eu sei está passando por contracts todos os perfis.

**Vinicius Rodrigues:** Sim.

  
  

### **00:13:25**

  

**Renato Filippelli:** é o contrato o mesmo da antiga,

**Gustavo Bertolino:** Ой.

**Renato Filippelli:** tá?

**Ronaldo Dias:** E aí seria o mesmo contrato da estira antiga. A gente só precisa confirmar qual é o contrato da estera antiga para os casos de quê?

**Renato Filippelli:** layout.

**Ronaldo Dias:** se é o mesmo pro caso que não tem Q é tudo igual ou se tem um contrato

**Vinicius Rodrigues:** Mas é um ponto,

**Ronaldo Dias:** diferente.

**Vinicius Rodrigues:** eh, na esteira antiga também passa por contraxos contratos, os leades com IK ou ainda usa versão

**Ronaldo Dias:** Acredito,

**Vinicius Rodrigues:** legada?

**Ronaldo Dias:** acredito que agora sim tá, tá passando até por conta de cartões, o pessoal de cartões expandiu os públicos para todos passando por

**Vinicius Rodrigues:** Ah, pô. É porque o template inicial quem criou fui eu.

**Ronaldo Dias:** controes.

**Vinicius Rodrigues:** Aí eu lembro que não tinha parte de débitas, mas então eles eles devem ter atualizado aí ao longo desses últimos meses, né?

**Ronaldo Dias:** Oi, e Vini,

**Vinicius Rodrigues:** Beleza.

**Ronaldo Dias:** menção honrosa, porque você nos ajudou sem saber num bop, tá?

**Vinicius Rodrigues:** Olha só.

**Ronaldo Dias:** Um bope lá de benefícios, tá? Você documentou bem quando você subiu o seu o template lá da história antiga e a gente usou como base usei como base ali para ter tem o insite do que deveria acontecer ali no para editar um

  
  

### **00:14:26**

  

**Vinicius Rodrigues:** Ó,

**Ronaldo Dias:** novo.

**Vinicius Rodrigues:** que maravilha que eu não sou de documentar e quando eu documentei serviu de alguma

**Renato Filippelli:** Ah,

**Mateus Alcova:** Ah,

**Renato Filippelli:** não fala essas coisas.

**Vinicius Rodrigues:** coisa.

**Ronaldo Dias:** Ah,

**Mateus Alcova:** não.

**Renato Filippelli:** Devia falar.

**Mateus Alcova:** Não precisava ter falado isso.

**Renato Filippelli:** Não, é isso aí,

**Ronaldo Dias:** olha,

**Renato Filippelli:** ó.

**Mateus Alcova:** M. Yeah.

**Ronaldo Dias:** você salvou,

**Renan Santos:** pensando nisso

**Ronaldo Dias:** você salvou umas horas de trabalho minha e do Renato ali,

**Tatiana Nogueira:** Você poderia ter salvado mais,

**Ronaldo Dias:** do Henrique.

**Renan Santos:** já.

**Vinicius Rodrigues:** É,

**Tatiana Nogueira:** então

**Vinicius Rodrigues:** então tá vendo?

**Renato Filippelli:** Mas pessoal, acho que a no resumo é assim, a gente valida em stage e bate o martelo se o contrato precisa de algum ajuste ou não.

**Ronaldo Dias:** Você

**Renan Santos:** Pô,

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** mas eu quero estender a dúvida do contrato ainda,

**Tatiana Nogueira:** isso fala aí,

**Renan Santos:** tá? Não sei se dis que você vai falar, né?

**Tatiana Nogueira:** fala aí.

**Renan Santos:** Eh,

**Tatiana Nogueira:** Yeah.

**Renan Santos:** nem passa por conta de titârana.

  
  

### **00:14:57**

  

**Renan Santos:** Se eu quiser colocar um uma informação mais no template, a gente aqui vai lá, edita o template, a gente passa esse input a mais pro template.

**Renato Filippelli:** Isso.

**Vinicius Rodrigues:** É, mas é,

**Ronaldo Dias:** tem um você tem uns de configuração do do template do contrato,

**Vinicius Rodrigues:** mas isso é isso.

**Ronaldo Dias:** né? dentro de contats.

**Vinicius Rodrigues:** Mas é que tem um detalhe também, não sei se é assim, hoje o a gente configura o template e do lado de BSP já tem variáveis pré-configuradas. Então a gente pode usar essas variáveis para imputar em determinados campos do template. Então a gente só precisa alinhar se já existe lá pré-configurad as variáveis sobre Q. Se já tiver,

**Renato Filippelli:** Mas gente, que qual que é o motivo dessa conversa?

**Vinicius Rodrigues:** a gente só referencia

**Renato Filippelli:** Desculpa, acho que o detalhe técnico a gente pode ver em decorrer do PDF gerado,

**Vinicius Rodrigues:** aparecer.

**Renato Filippelli:** né? Se ele precisa incluir ou não. Aí a gente vê os próximos passos.

**Renan Santos:** É, o meu ponto é quem inclui se a gente mesmo depende

**Renato Filippelli:** Aí a gente faz eh seria a gente a gente faz inersce para pegar essas informações

**Renan Santos:** de

**Renato Filippelli:** e alterar os o processo para incluir a

  
  

### **00:15:52**

  

**Renan Santos:** tá? Então tem que validar stage primeiro,

**Renato Filippelli:** informação.

**Renan Santos:** a questão de ir até BSP, a parte do sistema, se BSP tá recebendo débito e que tá chegando lá com boleto, eles têm acesso e validar essa questão do contrato separado ali. Vindo é

**Vinicius Rodrigues:** Ah,

**Renato Filippelli:** Não é separado,

**Vinicius Rodrigues:** beleza.

**Renato Filippelli:** né? Mas tudo bem.

**Vinicius Rodrigues:** Não, beleza.

**Renato Filippelli:** É o mesmo

**Renan Santos:** separado.

**Vinicius Rodrigues:** Eu vou Uhum.

**Renan Santos:** É,

**Renato Filippelli:** processo.

**Renan Santos:** mas separado porque lá é BSP, aqui é contrato. Mas entendi. Dá fazendo o mesmo teste, testando todas as coisas.

**Renato Filippelli:** É, tem que ir até lá no formalização, né, lá em na SCD mesmo para ver como que o processo tá rolando por lá também. A gente tem que garantir o

**Vinicius Rodrigues:** Boa. Até porque quem quem quem tá, eu eu ia falar que quem vai coletar,

**Renato Filippelli:** testei,

**Vinicius Rodrigues:** quem vai usar essa informação para pagar o débito, vai se basear nas informações que eles receberam, né? Não, no backoffice, correto? Porque hoje o backoffice tá limitado, a visualização dos débitos tá limitado a consultores e analistas.

  
  

### **00:16:48**

  

**Vinicius Rodrigues:** Aí eu não sei por onde que eles olhariam esses débitos.

**Renato Filippelli:** mas é com base na lap, Vini.

**Vinicius Rodrigues:** Só na lap,

**Renato Filippelli:** o que tiver na L,

**Vinicius Rodrigues:** né? Ah,

**Renato Filippelli:** eh, a gente faz onboard em longs,

**Vinicius Rodrigues:** perfeito.

**Renato Filippelli:** né, lá no no sistema com base nas informações da Lap Bsp que faz esse mapeamento.

**Vinicius Rodrigues:** Não, boa. Fechou.

**Tatiana Nogueira:** Ó, porque é assim, pessoal. Entendi então que a V0 do de K externo tá pronta.

**Renato Filippelli:** Так.

**Tatiana Nogueira:** É isso, né? Tá bom.

**Renan Santos:** Так.

**Tatiana Nogueira:** Então é isso. Estamos tem que testar ponta a ponta para ver que tá dando certo. E aí, Renan, vamos se alinhar para falar das próximas prioridades aqui do time, tá? Eu fui pegar de surpresa positivamente,

**Renato Filippelli:** Isso é bom.

**Tatiana Nogueira:** não sabia que já tava muito bom.

**Renato Filippelli:** Positivamente é bom.

**Mateus Alcova:** Da hora.

**Tatiana Nogueira:** M.

**Mateus Alcova:** Ô Vini,

**Renan Santos:** M.

**Mateus Alcova:** eu ia comentar só do campo eh CNPJ na hora do cadastro. Eh, precisa de alguma validação?

  
  

### **00:17:38**

  

**Mateus Alcova:** Porque existe uma validação de CNPJ válido, tá? Eh, não sei se pode cadast, visto que o input é no front end, eh, se pode ter algum erro ali e aí isso gera um problemaço, sabe?

**Vinicius Rodrigues:** tá bom ponto eh no fronte dá para pelo menos eh obrigar ele a imputar um CNPJ. No. Так. válida,

**Mateus Alcova:** Isso é,

**Vinicius Rodrigues:** né?

**Mateus Alcova:** tem uma validação no fronte.

**Vinicius Rodrigues:** Tá. Não, beleza. Acho que eu vou, eu posso puxar isso.

**Mateus Alcova:** Eh,

**Vinicius Rodrigues:** Inclusive, eu percebi também que faltou a máscara no

**Mateus Alcova:** é verdade.

**Vinicius Rodrigues:** input.

**Mateus Alcova:** Eh, a, mas é isso aí. Eu acho que eu fiquei mais tranquilo assim. Acho que a validação é um caracter errado ali, pode gerar muito problema pra gente, né? A gente não sabe quem é a a empresa, né? Oi,

**Vinicius Rodrigues:** Boa. Não fechou. Posso fazer isso sim. Mas de toda forma acho que o tá, na verdade tá tal. É preciso assim. Eu ia falar que a informação crucial é o do boleto, mas quando chega lá para pro pessoal que vai pagar, talvez eles se baseiam apenas no que já tá na nas informações do débito, né?

  
  

### **00:18:41**

  

**Vinicius Rodrigues:** E aí eles olham um boleto só para dar um double check.

**Renan Santos:** Mas é a melhoria, tá? Não é obrigatório pra gente seguir. Teve isso aí.

**Mateus Alcova:** Exato.

**Renan Santos:** Dá para deixar.

**Vinicius Rodrigues:** Tá beleza.

**Renan Santos:** Acho que é foco no teste primeiro, depois a gente puxa isso como

**Erika Miwa Takahama:** Eh,

**Renan Santos:** deve.

**Erika Miwa Takahama:** eu ia sugerir antes da gente lançar para todo mundo e socializar tudo, eh, pra gente mandar lá no naquele canal de tempout, novos perfis aí, alguma coisa assim, eh, explicando novamente. Eu já tinha passado com eles o fluxo, tá? Mas acho que é legal falar de novo como que vai funcionar para ver se não tá faltando alguma coisa mesmo, só para ver se tá tudo certo mesmo. Aí depois com, acho que tudo certo a gente pode subir já.

**Vinicius Rodrigues:** Eu fiz um vídeo e postei lá no canal do nosso canal. Aí se você achar que ele já é suficiente, eu posso usá-lo para postar lá no canal de tempo,

**Erika Miwa Takahama:** Bom, acho que o vídeo ajuda bastante.

**Vinicius Rodrigues:** tá?

**Erika Miwa Takahama:** Eu só talvez incluiria um rapidinho qual que é o fluxo, tipo, formalização vai receber, eh,

  
  

### **00:19:38**

  

**Vinicius Rodrigues:** Tá,

**Erika Miwa Takahama:** comercial vai ter depois e depois vai voltar paraa formalização.

**Vinicius Rodrigues:** tá. Recapitular o o cenário, o fluxo completo ali, né?

**Erika Miwa Takahama:** Exato. Isso.

**Vinicius Rodrigues:** Tá beleza.

**Renan Santos:** Mas eu vou fazer o teste primeiro,

**Erika Miwa Takahama:** Yeah.

**Renan Santos:** tá?

**Vinicius Rodrigues:** Não fechou não.

**Renan Santos:** Confirmar o antes de avisar eles porque já tá em produção,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** né?

**Vinicius Rodrigues:** Tá em produção, eles conseguem ver, mas como eles não receberam instruções para para usar, talvez eles não vão fazer nada por enquanto,

**Renan Santos:** É,

**Vinicius Rodrigues:** né?

**Renan Santos:** meu receio eles verem lá que a IK eh pendenciar por causa de Q e por acaso surgiu uma tarefa aí para comercial e ele não sabia que já tá já tá aqui disponível, certo? Mas por isso, mas enfim, vamos monitorando ali. Se se isso se acontecer, alguém vai

**Tatiana Nogueira:** É, precisar de se precisar de ajuda você me fala, tá? Ou qualquer coisa só a gente só dá um ping lá que a gente já colocou em produção,

**Renan Santos:** perguntar

**Tatiana Nogueira:** mas que a gente tá testando só revisitando aqui e que em breve a gente traz notícias se aparecer algum caso para eles já saberem, eu posso mandar lá.

  
  

### **00:20:30**

  

**Renan Santos:** pros testes de débito.

**Tatiana Nogueira:** Eh,

**Renan Santos:** Michael ajudou a gente lá, o Michael de Cont. Eh, e o processo é bem parecido, tá? o de débito que o Edu, aliás, exatamente igual, porque tá na mesma estrutura o de Q.

**Vinicius Rodrigues:** Ah,

**Renan Santos:** Então o débito a gente testou e foi eh testou na BSP e tal,

**Vinicius Rodrigues:** boa.

**Renan Santos:** testou contrato. Então acho que tem tem contexto lá se precisa de alguma ajuda com

**Vinicius Rodrigues:** Ah, perfeito.

**Renan Santos:** isso.

**Vinicius Rodrigues:** Valeu,

**Renan Santos:** Boa. Eh, aí a gente conversa, Tati, eu não sei. Hoje tem refim, mas a gente não tem nada pronto para trazer ainda de próximo.

**Gustavo Bertolino:** M.

**Renan Santos:** passo de que a gente teria tela,

**Tatiana Nogueira:** Então,

**Renan Santos:** só que tela depende de layout, a gente não tem ainda, então não é algo pronto. E a terceira fase do IQ eu nunca lembro, tá? Tipo, mas seria o pessoal pagar automático, não sei se passa por nós, como é que como é que a gente influencia esse esse seria o focado em IQ,

**Tatiana Nogueira:** Ja.

**Renan Santos:** mas a gente tem umas melhorias de débitos também que a gente vai trazer para cá, né, que que iniciou com reestruturação, a gente vai trazer para cá.

  
  

### **00:21:18**

  

**Renan Santos:** A gente até conversou ontem sobre isso lá,

**Tatiana Nogueira:** Mhm.

**Renan Santos:** tipo que é levar a lista de débitos lá para pra tela principal da LAP ali para ficar disponível pro time da BSP acessar a LAP e visualizar para não precisar bater de novo lá nas API para pegar as promoções. Eh, tem mais um tem mais uma outro item que a gente tá fazendo que não passa por nós aqui agora porque o Edu vai codar e depende de motores a gente já solicitou, tá? Que é para expandir um pouco o público de débitos. E uma terceira fase, que é algo que a gente poderia trazer para cá, é aquela na edição, é subir débitos manualmente lá, tá? Que o pessoal tinha perguntado,

**Tatiana Nogueira:** Ah.

**Renan Santos:** que vai ser necessário para dois estados que a gente não tem automático e para caso de falhas.

**Tatiana Nogueira:** Uhum.

**Renan Santos:** Essa é uma coisa que a gente poderia trazer já,

**Tatiana Nogueira:** Acho que isso é legal,

**Renan Santos:** tá? Só que daí tem que entender o fluxo certinho ali,

**Tatiana Nogueira:** mas aí eu não sei se você consegue falar agora

**Renan Santos:** tá? Quem pode editar? O que pode ser editado?

**Tatiana Nogueira:** no póst dele. Então a gente se organiza e leva pro pessoal depois,

  
  

### **00:22:11**

  

**Renan Santos:** Hum. Não

**Tatiana Nogueira:** tá? fala que hora você pode,

**Renan Santos:** consigo.

**Tatiana Nogueira:** daí a gente já se organiza. Eu faço uma prévia, te mando a sink e aí assim que tiver redondo, a gente manda pro pessoal aqui.

**Renan Santos:** Vamos, vamos falar agora. Eu remarco. Tem,

**Tatiana Nogueira:** É, eu também vou remarcar.

**Renan Santos:** a gente remarca aqui então, já avisando, né? Eh, porque mais tarde vai ser mais difícil,

**Tatiana Nogueira:** É,

**Renan Santos:** mais fácil remarejar que arranjar espaço na tua gente.

**Tatiana Nogueira:** tá bom. Eu só vou precisar falar com Zé um minuto, aí eu já pulo, mando o invite, a gente já pula na

**Renan Santos:** Beleza. A gente tinha um outro pós aqui de edição que a gente tava discutindo ali.

**Tatiana Nogueira:** outra.

**Renan Santos:** Entendi então que não tá tão pronto pra gente subir. Então acho que é testar com mais tranquilo ali. Em relação a prazo, não tem, o Renato perguntou, né? a gente não tem um prazo fechado para essa entrega da edição, tá? Bom, tem que entregar até tal data a princípio, mas quanto antes a gente conseguir testar e validar,

  
  

### **00:23:03**

  

**Tatiana Nogueira:** No.

**Renan Santos:** a única coisa que tem é a divisão. Primeiro a gente vai entregar revisão, depois vai entregar a edição. Então se a primeira entrega é só revisão, só a tela principal, sem opção de editar, sem opção de voltar no fluxo para para eh para passar por política de novo. Eh, mas nada impede que o backend, depois que a gente teste confirma ali que tá certo, ele já começa a puxar essa segunda operação, mesmo que a gente não tem edição ainda, tá? a gente deixa meio engatilhado. O único receio de fazer isso muito antes de ter o fronte, é como é que a gente controla esses eh, porque eu eu vi lá no que ovo falou, o código tá em produção, mas a gente não ligou na no esqueci o nome do não ligou lá no flow lá, né? Ah,

**Gustavo Bertolino:** É, a gente não habilitou os os change ids,

**Renan Santos:** pronto. Isso.

**Gustavo Bertolino:** vamos dizer assim.

**Renan Santos:** Se eu tiver tipo esse habilitado, não, não foi pra produção ainda, eu já tiver criado outro,

**Gustavo Bertolino:** Eu posso ter dois teams.

**Renan Santos:** é, é um problema ter mais de uma elí

**Gustavo Bertolino:** de ids para controlar cada um desses eh cada uma dessas lógicas.

  
  

### **00:24:02**

  

**Gustavo Bertolino:** Então,

**Renan Santos:** Tá.

**Gustavo Bertolino:** posso subir ambos sem ativá-los ainda.

**Renan Santos:** e um influência o outro, tipo, não tem problema

**Gustavo Bertolino:** Hum. Eu acho que dá para dá para descasar, ou seja,

**Renan Santos:** de

**Gustavo Bertolino:** eu sigo só com uma só com a revisão primeiro, depois eu tenho o a lógica aqui do dos steps pro para pra edição. Uma coisa não precisa estar amarrada necessariamente com a outra.

**Renan Santos:** Tá beleza. Eh, eu falo isso porque o que tá mais pronto pra gente puxar agora é isso, tá? back t mais voltado para back endangend al eu eu citei aqui a questão dos débitos, mas a gente tem um estudo para fazer ainda e precisa de visão de negócio ainda. Eh, o que que é essa alteração de débitos de algo que a gente poderia puxar, tá? Quando o fornecedor, o que que acontece hoje? Política de política de contrato, esqueço o nome, né? de formalização, pro de contrato, ela retorna se o lead tem débit ou não. Aí o nosso sistema loans ali com essa resposta busca nas APAI os débitos e preenche lá na estrutura de débito da Luk em ACT e LAUP. Ele faz isso nessa fase.

  
  

### **00:25:04**

  

**Renan Santos:** Daí ele toma uma decisão se ele vai aprovar mesmo que tem débit ou se vai cair para pra mesa. Quando cai pra mesa, vai ficar listado ali na telinha de débit que a gente tem. Eh, só que não é possível editar, não é preciso fazer nada ainda. Se tiver disponível isso,

**Gustavo Bertolino:** M.

**Renan Santos:** a gente precisa de uma ação, de uma feature para que exista ação manual de cadastrar débitos. Seria a pessoa de formalização, acessar Z manualmente,

**Gustavo Bertolino:** M.

**Renan Santos:** olhar os débitos, tomar a decisão do que tem que cadastrar e poder cadastrar na mão. Então esse é um um detalhe. Eh, o segundo o segundo ponto é não em caso de disponibilidade, mas tem alguns estados, hoje são dois só, que a gente não consegue automatizar,

**Gustavo Bertolino:** Угуm.

**Renan Santos:** Zapem não traz os os débitos desses estados. Então para esses obrigatoriamente tem que ser manual. A pessoa tem que acessar o detrã do estado lá, procurar os débitos e trazer o enfim, é n é que ser detrã aqui nesse caso. É, então são é para esse motivo a gente precisa ter acessal, só que acção manual envolve subir débitos, talvez em asset, não sei se seria necessário, tá?

  
  

### **00:26:01**

  

**Renan Santos:** Ou só na lap. Eh, hoje o processo é vai para assista completa e filtra o que que vai para lá pessoal que precisa ser pago. Para cadastro manual a gente tem que decidir se a gente colocaria em asset também na LAP, se poderia colocar na LAP, se vai permitir deletar débito. A hora que eu cadastrar um débito, eu posso deletar ele. Eh, se eu puder deletar, tenho que controlar, por exemplo, se eu tiver débitos já cadastrados, se eu vou poder modificar esses débitos que já vieram do fornecedor. Toda toda essa questão precisa ainda de definição de negócio,

**Gustavo Bertolino:** Угуm.

**Renan Santos:** tá? antes da gente conseguir puxar. Então não tá tão pronto para trazer. Por isso que eu falei que pro refim de hoje ele não daria para trazer nenhum dos dois, nem IKE, nem esse. Então a gente seguiria aqui com a com essa questão de edição de proposta e outros temas. Daí eu vou discutir com a Tati ali se ela tem alguma alguma outra coisa em mente ali já pra gente puxar.

**Gustavo Bertolino:** Beleza. É, da edição de proposta. É bem importante a gente na fase um, fase dois, é testar bastante esse fluxo ali em stage, porque envolve toda a nova estrutura de contracts, né, que tá implementada lá no no AL e o próprio o próprio workflow ali com as steps novos e também envolve o workflow de restructing, né?

  
  

### **00:27:13**

  

**Gustavo Bertolino:** Então tem que eh é interessante ter eles também envolvidos ali nesse test. Então acho que isso é o mais importante pra gente ter no radar em ambas as fases, estressar bem esse end to end ali em stage para e casar com a entrega aqui de de edição de de revisão e edição de

**Renan Santos:** Boa, fechou. E aí,

**Gustavo Bertolino:** proposta.

**Renan Santos:** só o último ponto, considerando que o Gustavo não vai puxar esse teste ali por tá focado em sniper. Quem que consegue puxar? O Vin que tá focado ali e a Mari também,

**Vinicius Rodrigues:** Yeah.

**Renan Santos:** né, na na no IK. O Mat acho que também tá com o IK agora ali, né, Mat?

**Mateus Alcova:** É, não. E que não, eu tô edição de proposta mesmo,

**Renan Santos:** Ah,

**Mateus Alcova:** mais um lado do BFF ali. É edição.

**Renan Santos:** então boa.

**Mateus Alcova:** E de

**Gustavo Bertolino:** Ой.

**Mateus Alcova:** proposta.

**Renan Santos:** Aí seria Mate, Marcelinho ou Renato aí quem tiver disponibilidade

**Renato Filippelli:** Eu não consigo focar só nesse tema. Não sei quão vai ser bom essa semana.

**Marcelo Rodrigues (Marcelinho):** Então vocês precisam do que exatamente?

  
  

### **00:28:12**

  

**Marcelo Rodrigues (Marcelinho):** Desculpa, perdi.

**Gustavo Bertolino:** É,

**Renan Santos:** testar o fluxos dele ali.

**Gustavo Bertolino:** não é mais para liberar o pessoal de de contracts ali para eles testarem a partir do do

**Marcelo Rodrigues (Marcelinho):** Escrevendo.

**Gustavo Bertolino:** orquestrador novos steps, Marcelinho.

**Renan Santos:** M.

**Gustavo Bertolino:** Então é basicamente ativar o change ID do desses novas que controla esses novos steps. A única coisa é que teria que dar um peteleco naquele step de proposal, porque a gente não tem a tela de revisão ainda.

**Marcelo Rodrigues (Marcelinho):** Ah, sim. Mas eles conseguem, né? através do lap editor lá, mas

**Renan Santos:** Dúvida aí.

**Gustavo Bertolino:** Sim,

**Marcelo Rodrigues (Marcelinho):** entendi.

**Renan Santos:** Eles é o interesse deles lá,

**Gustavo Bertolino:** consegue,

**Renan Santos:** Renato. Testar isso agora,

**Renato Filippelli:** Não é isso que eu ia falar.

**Renan Santos:** tipo se tá travando.

**Renato Filippelli:** Eu acho que vale esperar a entrega da

**Gustavo Bertolino:** não é?

**Renan Santos:** Boa.

**Renato Filippelli:** tela.

**Renan Santos:** Eu ia falar isso. Então não precisamos testar agora, Gustavo.

**Marcelo Rodrigues (Marcelinho):** Ja.

  
  

### **00:28:52**

  

**Renan Santos:** Acho que dá para seguir essa semana focado na tela.

**Gustavo Bertolino:** Tá boa.

**Renan Santos:** Com a tela pronta, a gente faz o teste completo

**Gustavo Bertolino:** É que o Renato tinha comentado lá no início da tradut pronta ali,

**Renan Santos:** dele.

**Gustavo Bertolino:** que eles queriam testar a partir do orquestrador, né?

**Renato Filippelli:** É, isso a gente consegue fazer na mão.

**Gustavo Bertolino:** Então,

**Renato Filippelli:** Isso a gente tá fazendo manual ali. Eu tô matando o processo no temporal e e criando steps na mão.

**Gustavo Bertolino:** boa. É, então a gente a gente aguarda o a tela de de revisão e já parte dela

**Renan Santos:** Boa. Então só formaliza lá que aí a gente vai,

**Gustavo Bertolino:** mesmo.

**Renan Santos:** a gente finalizou essa parte, mas tá dependente da tela ainda. Quando a tela for concluída a gente faz o teste completo comquestrador.

**Gustavo Bertolino:** Beleza, fechou.

**Renan Santos:** Boa. A gente resolve. Eu vou pular aqui pro papo com a Tati. Qualquer coisa atuação.

**Ronaldo Dias:** Galera, aproveitar tirar uma dúvida rápida aqui. Vocês lembram o nome do campo da lap a

**Gustavo Bertolino:** B

  
  

### **00:29:46**

  

**Ronaldo Dias:** lapira?

**Marcelo Rodrigues (Marcelinho):** SP Spet é uma coisa assim.

**Vinicius Rodrigues:** Eh, algo assim.

**Ronaldo Dias:** Mas fica na raiz ou fica dentro de alguma tipo um conditions,

**Renato Filippelli:** Estatus de scared.

**Marcelo Rodrigues (Marcelinho):** Что?

**Ronaldo Dias:** fica dentro de alguma outra coisa. M.

**Renato Filippelli:** N sp. Desculpa, você quer saber o status da lap quando ela tá

**Marcelo Rodrigues (Marcelinho):** Aham.

**Ronaldo Dias:** Não,

**Renato Filippelli:** inspirada?

**Ronaldo Dias:** não. Eu quero saber a data que ela vai

**Renato Filippelli:** Ah,

**Ronaldo Dias:** inspirar.

**Renato Filippelli:** é o expire. Eu consigo me Ah, boa,

**Marcelo Rodrigues (Marcelinho):** Acho que é na raiz mesmo,

**Renato Filippelli:** né?

**Ronaldo Dias:** Boa.

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** Não tô vendo isso porque tava montando uma query aqui para ver leaders que poderiam assinar o contrato. A gente teve um volume bom de leads chegando na assinatura de contratos ontem. Eh, só que não necessariamente a galera assinando. Aí a ideia era tentar gerar uma listinha pro comercial ir lá e cutucar. Só que eu não queria mandar um também que tá, sei lá, na cara do gol pro negócio espirar e o cliente ficou um pouco frustrado.

  
  

### **00:30:41**

  

**Renan Santos:** Só comentar uma parada antes aí. Vou cancelar a a reunião de refinamento, tá? Das duas. Eh, a gente não a princípio não tem pautas, mas se quiserem se reunir para tirar alguma dúvida, aproveita o horário. Duas pular.

**Gustavo Bertolino:** Beleza.

**Renato Filippelli:** Boom,

**Renan Santos:** Yeah.

**Renato Filippelli:** que eu ia comentar, ô Ronaldo, a gente, eu lembro de no, nesse ref de steps aí de contracts, tem uma regra de de limite de assinatura lá em contracts que tá fixa desde o começo do do da nossa esteira que a gente criou, eu não lembro se é 7 dias ou se é 30.

**Ronaldo Dias:** Aham. Eu acho que é sete,

**Renato Filippelli:** Então, se for sete,

**Ronaldo Dias:** porque aí o contrato cai.

**Renato Filippelli:** tá tá fora com esse pired, então

**Ronaldo Dias:** Não, não, mas por enquanto não é um problema, tá?

**Renato Filippelli:** tá.

**Ronaldo Dias:** Porque é sete, é sete nos dois, até onde eu sei. Eh, e o e o de contracts é ele conta a partir do momento que o contrato foi gerado,

**Renato Filippelli:** Beleza.

**Ronaldo Dias:** né? Então, em teoria margem maior do que o da Lap nesse momento, né? Aí eu tô tentando nisso.

  
  

### **00:31:45**

  

**Ronaldo Dias:** Tivemos um dia bacana ontem, tá, dividindo por vocês aí. Eh, assinou na média e numa média boa, foram, acho que três contratos, quatro contratos assinaram,

**Renato Filippelli:** Mas estranho,

**Ronaldo Dias:** acho que quatro.

**Renato Filippelli:** a gente não teve notificação disso, né?

**Marcelo Rodrigues (Marcelinho):** Ixe, será que o monitor doou

**Renato Filippelli:** É, eu acho que eu até ia comentar isso,

**Marcelo Rodrigues (Marcelinho):** então?

**Renato Filippelli:** Marcelinho, aquele priority 5, não sei se teve algum

**Marcelo Rodrigues (Marcelinho):** Pois é estranho porque ele tem um arroba lá, ele deveria mandar, né? Só se tem um filtro lá.

**Renato Filippelli:** impacto.

**Marcelo Rodrigues (Marcelinho):** Então eu vou rever aqui então. É porque ele fica poluindo as métricas quando tá com cheio de erro. Aí oculta os erros de verdade que a gente tem no

**Ronaldo Dias:** Eh,

**Renato Filippelli:** Aham.

**Ronaldo Dias:** eu preciso dar uma olhada porque eu acho que pode ter rolado alguma treta no Data Dog também.

**Marcelo Rodrigues (Marcelinho):** sistema.

**Ronaldo Dias:** Eh, o alerta que você gera lá, Renato, é com base no datadog com base em quê que você usa aquele alerta?

**Renato Filippelli:** É logs.

  
  

### **00:32:38**

  

**Renato Filippelli:** E a gente teve falta de log recente.

**Ronaldo Dias:** É log.

**Renato Filippelli:** Pode ser um furo

**Ronaldo Dias:** É porque, ó, eu eu preciso bater porque o meu sempre bateu na risca com data dog,

**Renato Filippelli:** aí.

**Ronaldo Dias:** mas ontem falou que a gente assinou três contratos, só que no meu tá falando que assinou quatro.

**Renato Filippelli:** Eh, hoje teve falta de log, pelo menos às 7: da manhã, tá? Ou ontem.

**Ronaldo Dias:** Ah.

**Renato Filippelli:** Acho que foi ontem. Yeah.

**Ronaldo Dias:** E aí,

**Marcelo Rodrigues (Marcelinho):** He.

**Ronaldo Dias:** o meu não bateu, mas de qualquer forma, o meu tá falando que a gente teve eh, cadê pá, deixa eu voltar aqui que eu troquei aqui, eu me perdi. A gente teve 10 contratos gerados e quatro assinaturas. Então, tem um p legal aqui de cliente na possibilidade de assinar. Se essa galera tivesse assinado, a gente teria fe teria quebrado o nosso recorde. A gente nunca passou de quatro contratos em um

**Marcelo Rodrigues (Marcelinho):** Eu

**Renato Filippelli:** Beleza. Ah,

**Ronaldo Dias:** dia.

**Marcelo Rodrigues (Marcelinho):** vou tentar trocar para warning ao invés de de

**Renato Filippelli:** bom.

**Marcelo Rodrigues (Marcelinho):** erro.

  
  

### **00:33:40**

  

**Renato Filippelli:** Eu acho que não dá porque ele Ah, tá, tá.

**Marcelo Rodrigues (Marcelinho):** Mas será que ele notifica?

**Renato Filippelli:** Acho que dá sim.

**Marcelo Rodrigues (Marcelinho):** Não, ordem ele notifica. Eu já vi ele notificando no canal,

**Renato Filippelli:** Boa.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Eh, Ronaldo,

**Ronaldo Dias:** Opa,

**Mateus Alcova:** comunicação, cara, que a gente fica disparando pros clientes, né, que nem, pô,

**Ronaldo Dias:** falar

**Mateus Alcova:** tem vários clientes que a gente sabe que tá quase ali para assinar, tipo, a gente tem um depar assim de, tipo, métricas voltad a isso, o quanto que a gente conseguiu enviar de WhatsApp, de e-mail para eles, esse tipo de coisa.

**Ronaldo Dias:** tem eh tem uma cadência dessas mensagens,

**Mateus Alcova:** Aham.

**Ronaldo Dias:** só que é pobre de métrica, tá, cara? Porque assim, ele vai falar que a gente disparou,

**Mateus Alcova:** Ah,

**Ronaldo Dias:** o que não significa que o cliente recebeu.

**Mateus Alcova:** entendi. Pode cir no spa n fatores

**Ronaldo Dias:** Tem problema de entregabilidade da plataforma,

**Mateus Alcova:** ali.

**Ronaldo Dias:** tem uma série de coisas ali que rolam, sabe? Então, não necessariamente eh o cliente de fato recebeu a mensagem.

  
  

### **00:34:33**

  

**Mateus Alcova:** Aham.

**Ronaldo Dias:** Eh, e mesmo na esteira antiga, o Dalton de formalização, ele comentou que também tem régua de comunicação e tudo mais, mas que teve um resultado positivo quando eles começaram a gerar as listinhas pro comercial ligar pro cliente, mas o cliente só queria falar com alguém e seguir, sabe? Só faltava aquele empurrãozinho.

**Mateus Alcova:** Aham. Pô,

**Ronaldo Dias:** Então tô tentando nessa premissa aí para ver com essa solução MVP aqui.

**Mateus Alcova:** legal isso.

**Ronaldo Dias:** Gera uma lista.

**Mateus Alcova:** Aham.

**Ronaldo Dias:** Manda pro comercial e ver se dá jogo. O time de CJUS talvez tente fazer uma automação eh aos moldes do da automação que o que o Renato fez ali para para avisar no Slack. Mas eu só queria fazer um teste antes, um teste barato. Faz a querer manda uma lista e seja feliz.

**Mateus Alcova:** Não, legal.

**Ronaldo Dias:** Se funciona,

**Mateus Alcova:** Espero que dê certo para É,

**Ronaldo Dias:** ver se tem potencial mesmo ou não. Tá

**Mateus Alcova:** espero que dê certo para virar uma fit no backs ali. Se massa mesmo.

**Ronaldo Dias:** exato. Então, e ó, números legais. Se a gente olha perfil ouro,

**Mateus Alcova:** Beleza.

  
  

### **00:35:41**

  

**Ronaldo Dias:** a gente chegou numa conversão ontem, eh, quase igual a da esteira antiga. A gente bateu 5.7% de conversão versus seis da esteira antiga. Quem derrubou a gente, mas é o que derruba também na esteira antiga, tá? É o perfil não ouro.

**Gustavo Bertolino:** Yeah.

**Ronaldo Dias:** que aí fechou em 1.3,

**Mateus Alcova:** Гака

**Ronaldo Dias:** tá?

**Gustavo Bertolino:** Você

**Ronaldo Dias:** Mas se a gente tivesse fechado, putz, dois contratos a mais aqui, eu acho que a gente já bateu baseline,

**Mateus Alcova:** Ja.

**Ronaldo Dias:** tá?

**Gustavo Bertolino:** tem,

**Ronaldo Dias:** Então é isso.

**Gustavo Bertolino:** você atualizou esse, é o o os números que você tá falando é do dash que você criou, certo?

**Ronaldo Dias:** É,

**Gustavo Bertolino:** Você tem o o link aí e aí ele é dinâmico,

**Ronaldo Dias:** tenho

**Gustavo Bertolino:** ele é vivo ou você tem que fazer uma nova eh um uma nova reexecução para ele alimentar do dos novos dias.

**Ronaldo Dias:** eh, eu tenho que rodar uma query no Rash e aí ele aí ele se

**Gustavo Bertolino:** Ah, tá. Então não,

**Mateus Alcova:** M.

**Gustavo Bertolino:** eu não posso ir lá e apertar um refresh para ele trazer os dados,

**Ronaldo Dias:** atualiza.

  
  

### **00:36:37**

  

**Gustavo Bertolino:** né?

**Ronaldo Dias:** É,

**Gustavo Bertolino:** Eu não,

**Ronaldo Dias:** se você apertar o que acontece?

**Gustavo Bertolino:** eu não

**Ronaldo Dias:** O RESH é Ridesh é problemático para pegar lado dele via sistema.

**Gustavo Bertolino:** tenho.

**Ronaldo Dias:** Ele dá erro de cloud flare, tem uma série de travas que não deveria ter, mas tem e acontece e é intermitente. Então o que eu fiz? Eu coloquei um cash de 30 minutos local, eh,

**Gustavo Bertolino:** Boa.

**Ronaldo Dias:** atualiza a querer e ele fica trabalhando no cash. Quando esse cash expira ou você aperta no forçar atualização,

**Gustavo Bertolino:** Sim.

**Ronaldo Dias:** ele vai tentar buscar da fonte, o que muito provavelmente vai acontecer, você vai ficar tomando erro. Aí você tem que ficar dando F5, F5, F5. Uma hora ele tem sucesso lá e consegue. Eu coloquei retry ele três vezes. Não,

**Mateus Alcova:** Caraca.

**Ronaldo Dias:** mesmo assim ele não consegue. É insistência. Uma hora ele ele vai.

**Gustavo Bertolino:** Aham.

**Ronaldo Dias:** Esse é o lado ruim

**Gustavo Bertolino:** É que eu tava com eu tava com uma versão de dash que ele tava com com range de data fixo

**Ronaldo Dias:** dele.

**Gustavo Bertolino:** assim, sabe?

**Ronaldo Dias:** Ah, você pegou a primeira primeira versão.

  
  

### **00:37:28**

  

**Gustavo Bertolino:** Ah,

**Ronaldo Dias:** É porque aqui é um limitação minha,

**Gustavo Bertolino:** você

**Ronaldo Dias:** tá? Eu não manjo como atualizar um deployment do appscript mantendo a mesma

**Gustavo Bertolino:** pode

**Ronaldo Dias:** URL. Eu sei que tem como, eu só não sei fazer. Aí toda vez que eu faço um new deployment, ele gera uma ORL nova. E aí como eu fui lançando 1 versões desse negócio aqui, e a URL foi ficando defasada, tá? Então preciso aprender a fazer direito esse negócio do Appscript ou trocar de solução e não fazer um apps,

**Gustavo Bertolino:** Entendi.

**Ronaldo Dias:** tá?

**Gustavo Bertolino:** Hum.

**Ronaldo Dias:** Mas se você pegar por essa nova aqui, você já vai ter filtro de data, vai ter conversão, ele tem umas coisas novas, tá? Que é essa visão aqui, ó.

**Gustavo Bertolino:** Aí ele tá, ele tá com permissão para todos aqui do time. Ah, tá.

**Ronaldo Dias:** Eh, todo mundo que tem uma conta Google Creditas consegue, tá? Eh, então você tem, pode filtrar por um dia específico.

**Gustavo Bertolino:** Ко

**Ronaldo Dias:** A última atualização que eu peguei dele foi às 9:38, tá? Eh, então se você pegar de hoje aqui, a, o dado de hoje é até às 9:38, mas você pega de ontem, eh, vocês vão ver que a gente já teve um dia de esteira bem verdinha aqui, tirando escolha da proposta, que foi um pouco mais baixo.

  
  

### **00:38:44**

  

**Ronaldo Dias:** E e aí o que eu falei, né, ó,

**Gustavo Bertolino:** Угу.

**Ronaldo Dias:** teve 10 contratos gerados e quatro assinados. Por que ficou um a menos aqui? Não sei dizer, gente. Para mim, sempre que gera o contrato, deveria estar gerando agora o contrato de Senatour. Não sei porque não gerou. E aí aqui eu coloquei tipo as conversões, né? Eh, contando do início até o fim, como ficou e de escolha da proposta até o fim, tá?

**Gustavo Bertolino:** E por que tá vermelho? Porque tá o baseline é Ah,

**Ronaldo Dias:** Tá abaixo do baseline, tá? Ah,

**Gustavo Bertolino:** tá o baseline.

**Ronaldo Dias:** o baseline é fixo, tá? É 4% e 6%,

**Gustavo Bertolino:** Ah, tá,

**Ronaldo Dias:** tá? Eh,

**Mateus Alcova:** Bra.

**Ronaldo Dias:** aí aqui tem diferença de safra e visão de safra e visão produção,

**Gustavo Bertolino:** tá.

**Ronaldo Dias:** tá? Então, muda um pouco aqui os números, tá? Acho que aqui embaixo ele tá olhando eh visão safra e eu acho que aqui em cima ele tá na visão produção, tá?

**Gustavo Bertolino:** Que que seria a visão safra? de

**Ronaldo Dias:** Então,

  
  

### **00:39:52**

  

**Gustavo Bertolino:** produção.

**Ronaldo Dias:** imagina que aqui eu tô filtrando quem entrou no dia no dia 18 e fechou no dia 18. Então é essa essa é a safra,

**Gustavo Bertolino:** Угуm.

**Ronaldo Dias:** tá? Produção, eu posso ter um lead do dia anterior que só assinou hoje.

**Gustavo Bertolino:** M.

**Ronaldo Dias:** Aí eu provavelmente o número pode ser maior, tá? Então tem essas diferenciações também de quando você olha essa fre produção.

**Mateus Alcova:** Caraca, que interessante.

**Ronaldo Dias:** E aqui no cantinho eu coloquei tipo dessa etapa até o final como tá sendo a conversão. Também é legal pra gente ter um uma ideia. Dá uma bagunçada nesses cantos aqui de eh backoffice e tudo mais, porque ele não fica tão exato, mas de alguns pontos que é mais linear fica mais interessante saber quantos fecham, tá? Então, por exemplo, dá para saber que de quem chega na política de contrato, 30% fecha praticamente, né? 27.3%, dá para ter alguns insightes assim,

**Gustavo Bertolino:** Mm.

**Ronaldo Dias:** tá? E são esses números que a gente tem que perseguir, tá, galera? Principalmente esses 6% aqui. Esse 6% é o é a nossa bola da vez e até o que a gente tá reportando como na Monfle, tá?

  
  

### **00:41:14**

  

**Ronaldo Dias:** mostrar para vocês aqui. Eh, aqui a gente trouxe a média do mês, né? Então, no mês a gente fez 2% de conversão até o dia 18 parcial ali, né? Eh, quando a gente compara a autoserviço da esteira antiga, a este antiga faz 0.62, 62. Então a gente é bem melhor em alto serviço, mas quando a gente compara o a performance da esteira geral, a gente perde de lavada, que é 6%. Então pra gente aumentar o tráfego, eh, e chegar no resultado, que é o que tá escrito nesse próximo slide aqui, eh a gente tem que crescer a conversão, né? Então, a a gente precisa ter uma conversão de 4% para poder subir o o share que a gente tem ali dos 18 para 50%, né? 49.6, isso daria uns 9% da PQ pra gente chegar em 394

**Gustavo Bertolino:** 49

**Ronaldo Dias:** pagos, tá? Então a gente, eu na média do mês, a gente tá na metade dessa conversão para chegar nesse resultado, pra gente bater a meta, né? Seria alguma coisa um pouco acima disso ali que dá para bater os 550. Eh, a gente teria que ter uma conversão de 5% para poder aumentar para 66% e chegar em 662 contratos, que aí dá dá mais dos do que os 550 contratos.

  
  

### **00:42:40**

  

**Ronaldo Dias:** Mas pra gente chegar nos 10%, a gente tem que chegar aqui no nos 6% de conversão, que é o referencial da esta antiga, botar para 100%. E a gente ainda assim não chega, a gente ainda tem que abrir um pouco de público que aí eu entro o IK, o não dono, esse tipo de coisa, tá? Então esse é o desenho que a gente tá de desafio aqui.

**Mateus Alcova:** É, e fica claro também que o nosso drop é na escolha de proposta, né, Ronaldo? É muito grande ali, né?

**Ronaldo Dias:** Cara, pior que me surpreendeu, viu? Eh,

**Mateus Alcova:** É,

**Ronaldo Dias:** a nossa escolha de proposta em si, ela tá melhor que o que o texteira antiga.

**Mateus Alcova:** olha

**Ronaldo Dias:** A gente tá tomando de lavada, na verdade, em formalização, tá? Formalização entende que é as etapas de análise, só que ela não é por ser só vilã, tá? Porque a gente tem aqui um envio de pasta alto superior ao da estera antiga com comercial, só que o cliente me mandando qualquer coisa. Então o cliente manda qualquer coisa que na esteira antiga não acontece porque o comercial filtra, né?

**Mateus Alcova:** Ah,

**Ronaldo Dias:** E aí no nosso ele dropa.

**Mateus Alcova:** tá.

**Ronaldo Dias:** Mas o refluxo que a gente colocou já melhorou esse número, tá galera?

  
  

### **00:43:48**

  

**Ronaldo Dias:** A gente tava perdendo pro alto serviço da da esteira antiga aqui. A gente já melhorou,

**Mateus Alcova:** É isso que seria legal ver também,

**Ronaldo Dias:** tá?

**Mateus Alcova:** né, com refluxo no ar, tipo, qual foi o saldo positivo, né?

**Ronaldo Dias:** A gente já deu uma mudança legal aqui, tá?

**Mateus Alcova:** Legal,

**Ronaldo Dias:** Tem muito daquelas idas e vindas que a gente vê o cliente fazendo a mesma coisa várias vezes,

**Mateus Alcova:** cara.

**Ronaldo Dias:** né? Mas já melhorou aqui pra gente esse cenário. Tá longe da conversão do da esteira antiga ainda aqui. Mas se a gente for ver, né, vai é que não seria só isso, né? Mas se a gente mover isso aqui pro pro 7.6,

**Gustavo Bertolino:** M.

**Ronaldo Dias:** que é o da esteira antiga, a gente chega no resultado que a gente deveria, porque o restante a gente ganha, né? Mas na prática é meio diferente, tá? Esse envio aqui ele tá alto porque ele tá com um monte de coisa errada. Tem cliente que comercial travaria antes no atendimento, tá?

**Vinicius Rodrigues:** Bom,

**Ronaldo Dias:** Então ele não é uma comparação justa.

**Vinicius Rodrigues:** uma dúvida. É, você comentou ali que para chegar naquele número a gente, querendo ou não, vai ter que comentar o público, né?

  
  

### **00:44:50**

  

**Vinicius Rodrigues:** E aí os dois próximos públicos que a gente vai passar atender é IK e e

**Ronaldo Dias:** Exato.

**Vinicius Rodrigues:** garantidor. Você você tem os números de quantos leads desses perfis convergem na na esteira

**Ronaldo Dias:** Isso eh conversão,

**Vinicius Rodrigues:** antiga?

**Ronaldo Dias:** eu não sei exatamente isolado, tá? Porque esse aqui é o número do todo. Eh,

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** esse é um risco que a gente tem, tá, desse público ter uma conversão baixa. Não sei como é que é, tá? Eh, e é o é a próxima análise que a gente tem que fazer, tá? Esse número eu não sei de share, eles são super representativos,

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** tá? Eles representam eh uns 40 e poucos por de volume.

**Vinicius Rodrigues:** Ah, é. Nossa, muita

**Ronaldo Dias:** É,

**Gustavo Bertolino:** Ô

**Vinicius Rodrigues:** gente.

**Ronaldo Dias:** 22% é não dono e uns 20% é

**Gustavo Bertolino:** louco,

**Ronaldo Dias:** quickqu.

**Vinicius Rodrigues:** Olha só.

**Ronaldo Dias:** Isso no topo do funil, tá? Shar de entrada começo da esteira.

**Gustavo Bertolino:** isso no começo da esteira, caramba, é um número,

**Mateus Alcova:** Caraca.

**Ronaldo Dias:** Eh,

  
  

### **00:45:47**

  

**Gustavo Bertolino:** é um percentual relevante,

**Vinicius Rodrigues:** Perfeito.

**Ronaldo Dias:** ó,

**Gustavo Bertolino:** né?

**Ronaldo Dias:** eu tenho, é número antigo, tá? É uma foto de 1 a 1 do7, tá? Eu não tenho atualizado isso aqui que esse aqui é o do Zé, mas tá cortadinho aqui. É, até corrigindo o meu número, tá? 23. 23% tem Q, eh, 20% e não dono e aí o restante são os outros perfis,

**Gustavo Bertolino:** Да.

**Ronaldo Dias:** tá?

**Vinicius Rodrigues:** Caramba, é 40, então 43% ali, né, de de leades que a gente hoje não tem suporte para atender,

**Ronaldo Dias:** Exato.

**Mateus Alcova:** Caraca, é uma massa grande.

**Vinicius Rodrigues:** né?

**Ronaldo Dias:** É uma massa grande.

**Mateus Alcova:** Nossa.

**Ronaldo Dias:** Como converte aí? É um é um ponto que eu também tô preocupado. Espero que se converta converta parecido. Eh, mas principalmente pensando no no dono, eu sei que é um perfil que deve ser atritado para para seguir. Tem mais, né? Imagino eu que deve ter um drop por si só. E o IK tem um ponto de convencimento com o cliente que eu não sei se ele sabe que ele vai ter que quitar a dívida dele para pegar uma uma grana aqui com a gente.

  
  

### **00:46:44**

  

**Gustavo Bertolino:** pegar um troco,

**Ronaldo Dias:** É, então tem tem seus riscos de conversão aqui,

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Seria legal ter esses números,

**Ronaldo Dias:** tá?

**Vinicius Rodrigues:** né? Porque com isso a gente passa a atender boa parte do público e se e aí se eles tiver uma conversão baixa, significa que o foco tem que ser atender melhor os clientes que a gente já atende hoje, né,

**Ronaldo Dias:** Exato.

**Vinicius Rodrigues:** para conseguir chegar naquele no patamar da esteira antiga. Aí são testes e testes ali para tentar alcançar esse número.

**Ronaldo Dias:** Exato. Mas até um ponto legal, ó, eu não tenho nesse material ali. Eh, pera aí, pera aí. Tá, tá, tá, tá, tá. E aqui, eh, o Zé girou uma foto pra gente. Eh, não, o número da nossa esteira não é exato, tá? Porque ele tava considerando quem completou o step de análise de crédito com sucesso como público da Esteira Nova. Mas aí eu falei que não, porque depois desse a gente tem a checagem do não dono. Aí não é uma comparação justa, né? Então, os nossos números são melhores quando você compara o nosso aqui, tá? Aí ele não atualizou nesse print aqui, mas no na apresentação a gente levou esse conceito, tá?

  
  

### **00:48:00**

  

**Ronaldo Dias:** Mas mesmo nesse conceito que em teoria a gente tá melhor que isso, tá? Eh, ele mostra a conversão perfil ouro nova esteira, né? Que aqui no no racional dele tava em 3.21% de conversão na época e 047 o os que não os que não tem os que não tem isenção, né? alguma isenção e aí você fala: "Pô, super baixo, né, o o dos demais perfis". Mas ele é até melhor quando a gente compara com o alosserviço da da esteira antiga nesse mesmo perfil.

**Gustavo Bertolino:** antiga.

**Ronaldo Dias:** E aonde a gente tá ganhando de lavada autoserviço, né? É justamente o perfil ouro. O perfil ouro ele a gente tá convertendo ele quase três vezes melhor eh dessa foto aqui, né? Tá, tá, talvez tá até melhor que isso comparado a esteira antiga, tá? Então aí o que eu não tenho é esses outros números como é o baseline extra antiga, tá? Mas a gente já explora isso paraas próximas análises porque é o ponto de preocupação.

**Vinicius Rodrigues:** Aí, Ronaldo, tem até uma, tem até um ponto, né? Eh, vamos supor que a gente não consiga, tá? É que agora tá tá uma disputa aqui, né?

  
  

### **00:49:09**

  

**Vinicius Rodrigues:** Esteira nova com esteira antiga, questão de números.

**Ronaldo Dias:** Aham.

**Vinicius Rodrigues:** Eh, se a gente não conseguir alcançar os números que a gente pretende alcançar, será que eles vão querer desabilitar a esteira antiga? Porque falar, pô, se lá tá, se aqui tá convertendo, se aqui tá funcionando melhor, vou querer ficar aqui. Existe esse risco ou não?

**Ronaldo Dias:** Cara, não levantei essa lebre com ninguém, tá? Porque que teria cutucado um vespero grande,

**Vinicius Rodrigues:** Угу.

**Ronaldo Dias:** tá? Eh, mas eu imagino que dado o investimento que a gente fez, eh, é um caminho sem volta. Talvez ele custe mais caro para acreditas, né? Porque querendo ou não tem uma conta da nossa locação aqui por um ano e esse foi o orçamento que a gente calculou, tá?

**Vinicius Rodrigues:** M.

**Ronaldo Dias:** Eh, se a gente não conseguir aí, eu não sei qual que eu provavelmente vamos tomar umas bela carcada aqui, mas eh minha opinião faria mais sentido você continuar por, sei lá, um quarter a mais, se for o caso, até você conseguir chegar nesse resultado, eh, do que largar todo o trabalho que foi feito. E putz, acho que a gente tá caminhando para se aproximar, tá?

**Vinicius Rodrigues:** Uhum.

  
  

### **00:50:23**

  

**Vinicius Rodrigues:** É, e nem faz muito sentido, né? Porque se se a gente a gente tá falando algum ponto,

**Ronaldo Dias:** Eh,

**Vinicius Rodrigues:** a gente tem que corrigir, né? É, não são esteiras tão distintas, não são produtos diferentes. Eh, então a gente só tem que encontrar o cutof ali, né, que é tipo onde a gente tá, onde a gente mais peca para corrigir e chegar no patamar da outra esteira.

**Ronaldo Dias:** exato. Então,

**Vinicius Rodrigues:** Então,

**Ronaldo Dias:** assim, pode ser que leve mais tempo e aí eu não gostaria, obviamente, mas eh muito menos o ser, porque custa caro, né? Querendo não, uma nossa locação aqui é a custheiro, galera. Não sei se vocês t noção do total comp aí, mas é caro. Eh, e a galera queria já pro ano que vem ter uma esteira com flexibilidade para poder inovar em produto, pisar no acelerador de novo, né? Então, bagunça um pouco o plano que o pessoal desenhou, mas eu não vejo, na minha opinião, voltando atrás, tá? Acho que é meio que um caminho só tem só tem ida. A gente tá com a armadura só na frente. Se a flechada vi de trás,

**Mateus Alcova:** Frontline.

  
  

### **00:51:22**

  

**Ronaldo Dias:** não dá para virar de costa. Qu não.

**Mateus Alcova:** É, o shield tá na frontline.

**Ronaldo Dias:** Exato. Tá, mas é uma preocupação grande, tá? Por isso que a gente tá muito, muito, muito, muito apreensivo e tá até num ritmo bem intenso aqui para garantir que a gente termine o ano no alvo que a gente tá perseguindo, tá? Para não ter não ter que ter essas conversas difíceis aí de, pô, vamos precisar de mais um quarto, sabe? alguma coisa do tipo. Ou put, o pior cenário desiste do projeto, larga tudo. Isso eu não vejo acontecer, tá? Eu acho que investimento muito grande para

**Mateus Alcova:** Mas legal você trazer essa visão, Ronaldo, porque é bem importante, tipo,

**Ronaldo Dias:** desistir.

**Mateus Alcova:** aí fica ainda mais importante as as atuações, né? Nossa, sniper também. A gente tentar ver problemas na esteira e tentar converter o máximo possível, né? Oportunidades também, pensar fora da caixinha, né?

**Ronaldo Dias:** Exato.

**Mateus Alcova:** Yeah.

**Ronaldo Dias:** E assim, galera, acho que a gente talvez não chegou no número ali eh que a gente mirava, né? A gente tá uns dois meses atrás do número que a gente mirava.

  
  

### **00:52:26**

  

**Ronaldo Dias:** Mas, pô, a gente conseguiu fazer um auto serviço muito melhor do que o da esteira antiga. Eu acho que isso é um ponto de orgulho pra gente ter ali também. Agora acho que a gente tem que fazer uma atuação da da esteira comercial, principalmente tão boa quanto talvez até melhor, eh, que o da esteira antiga. Eu acho que essa é a nossa missão agora daqui pro fim do ano, que é esse é o ponto que destrava a gente muito provavelmente no comparativo com a esteira antiga, tá? Pelo menos os números que a gente tem agora, tá? dos perfis que a gente tá lidando, que já são bem representativos, né? Representam mais da metade ali. Belê, galera, eu preciso fugir, mas legal dividir um pouquinho de números aqui com vocês, tá? E que a situação tá difícil, a gente tá projetando fechar 1,5%, tá?

**Vinicius Rodrigues:** M.

**Ronaldo Dias:** Se se a gente subir a nossa conversão para 4%, dobrar o que a gente fez nessa quinzena, tá bom? Então vai dar bom.

**Vinicius Rodrigues:** Vai dar

**Mateus Alcova:** 10 10 lí aqui.

**Ronaldo Dias:** Conto com a ajuda de vocês aí.

**Vinicius Rodrigues:** bom.

**Ronaldo Dias:** É, pô, não precisa ser 10.

**Mateus Alcova:** 10 contrato assinado.

**Ronaldo Dias:** Se a gente fizer com constância, problema é que final de semana cai, esse tipo de coisa. Se a gente fizer com constância uns quatro LD por dia,

**Mateus Alcova:** É legal,

**Ronaldo Dias:** aí a gente a gente chega lá,

**Mateus Alcova:** legal.

**Ronaldo Dias:** tá?

**Gustavo Bertolino:** Fechar contrato por dia.

**Mateus Alcova:** Boa.

**Gustavo Bertolino:** É

**Ronaldo Dias:** É uns quatro contatos todos os dias. Aí pro dia que não fechar quatro,

**Gustavo Bertolino:** isso.

**Mateus Alcova:** É,

**Ronaldo Dias:** a gente tem que compensar no outro. Teria que ser mais ou menos esse volume, tá?

**Mateus Alcova:** legal.

**Ronaldo Dias:** Belê.

**Mateus Alcova:** Beleza.

**Ronaldo Dias:** Valeu, gente. Deixa eu lá.

**Vinicius Rodrigues:** Valeu, gente. Yeah.

**Ronaldo Dias:** Ho.

**Vinicius Rodrigues:** He.

**Gustavo Bertolino:** Fou.

**Marcelo Rodrigues (Marcelinho):** Jo.

  
  

### **A transcrição foi encerrada após 00:54:10**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr