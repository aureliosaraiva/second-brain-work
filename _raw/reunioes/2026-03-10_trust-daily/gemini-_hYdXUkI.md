# ð Observações  

 10 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=Y3VnaDJzYTRnMnZ0OG8wZDBlNDVyYzluZTFfMjAyNjAzMTBUMTQwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.1094s1g7y1qa) 

  

### Resumo

O status do projeto Orquestrador foi revisado com bloqueio de atualização do provedor, gerando discussões sobre tarefas futuras e definição de métricas cruciais.  
  
**Orquestrador Quase Completo, Bloqueado**  
O projeto Orquestrador está quase finalizado, mas um bloqueio foi identificado devido a uma pendência de código que exige um update de provider para resolver um erro de snapshot. Devido ao avanço, a equipe já está buscando a próxima tarefa, identificando a necessidade de suporte para o projeto Auto equity.  
  
**Discussão de Drivers e Score**  
Foi estabelecida a distinção entre drivers, que buscam o insumo de Trust e Decision, e políticas, que gerenciam o fluxo, com a sugestão de criar um score interno para mitigar problemas de padronização. A mudança do driver de biometria para a única, essencial para a produção, foi decidida, com foco em modificações no driver existente.  
  
**Definição de Métricas Essenciais**  
As métricas mais importantes para o orquestrador foram definidas como as específicas de fallback por vendor, como frequência e momento do fallback. Também foi considerada crucial a inclusão da latência, para garantir que o orquestrador não adicione overhead significativo ao processo.

### Detalhes

  - **Status do Projeto Orquestrador**: O projeto do orquestrador está quase finalizado, o que indica um rápido progresso, conforme mencionado por Luiz Morais. No entanto, há um bloqueio, pois há uma tarefa de código pendente que depende de um "provider update" para o erro de \*snapshot\* ([00:00:00](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.mfm3v0v9b3y1)) ([00:01:53](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.je29v1t76lqz)).
  - **Questão do Clima na Localidade dos Participantes**: Rudolfo Borges Oliveira mencionou que o calor estava insuportável onde eles estavam, enquanto Luiz Morais afirmou que em sua localização o clima estava agradável e agradável ([00:00:00](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.mfm3v0v9b3y1)). Luiz Morais sugeriu que o clima estava mais suportável porque estava nublado, embora não estivesse frio ([00:01:15](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.3ymt6xg0kho)).
  - **Projetos e Necessidade de Tarefas Futuras**: Com o orquestrador quase concluído, a equipe já está procurando a próxima tarefa. Foi mencionado que o projeto "Auto equity" precisa de ajuda, e está sendo procurado um orquestrador para outro orquestrador ([00:00:00](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.mfm3v0v9b3y1)) ([00:02:48](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.qoyrxy9se5vy)).
  - **Próximos Passos e Mudança de Driver de Biometria**: Um próximo passo após o orquestrador é a mudança do driver de biometria para a única, essencial para a produção. Inicialmente, entenderam que seria um novo driver, mas depois de conversarem, ficou definido que serão apenas modificações no driver de biometria já existente. Gustavo Akira Uekita informou que o time antigo de \*Decisioning\* é responsável pela comunicação com a \*Transunion\*, apesar de o nome da \*squad\* ter mudado, e que será criado um card para testes em produção ([00:03:44](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.em50xhmi69bn)) ([00:05:36](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.9qh0a5bal0nj)).
  - **Diferença entre Drivers e Políticas**: Foi estabelecida uma distinção entre \*drivers\* e \*políticas\*: \*drivers\* são aqueles que buscam o insumo (conectam-se a \*Trust\* e \*Decision\*), enquanto \*políticas\* são a gestão do fluxo ([00:05:36](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.9qh0a5bal0nj)) ([00:07:31](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.o3pl1bti16ec)). Luiz Morais comentou que mantém um glossário para documentar tais termos ([00:06:40](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.nlfl5ec544x9)).
  - **Discussão sobre a Criação de um Score Interno**: Rudolfo Borges Oliveira sugeriu a criação de um \*score\* interno, que poderia mitigar problemas de padronização e diminuir a carga cognitiva ao adicionar novos provedores ([00:07:31](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.o3pl1bti16ec)). Gustavo Akira Uekita concordou, explicando que atualmente o processo envolve decisões em dois lugares (biometria e \*Crivo\*), sendo a aprovação da biometria apenas uma pré-aprovação ([00:08:40](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.odsfbspsmzcn)).
  - **Atualizações de Status e Tarefas Concluídas (Gustavo Akira Uekita)**: Gustavo Akira Uekita enviou um e-mail para o Serasa para analisar os números de conversão sobre erros de \*token\* ([00:11:01](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.40kc3229mwb4)). Ele concluiu as métricas e novos \*dashboards\* para a única e finalizou o \*publisher\* de eventos de \*providers\*, mas a implementação do \*listening\* do evento está bloqueada pelo \*provider update\* ([00:12:05](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.wynasir53d0v)).
  - **Atualizações de Status e Tarefas Concluídas (Luiz Morais)**: Luiz Morais moveu várias tarefas para a coluna \*Done\* (Concluído), incluindo a finalização do \*Pull Request\* (PR) de \*endpoints\* de escrita de \*review\*, a implementação da lógica do \*snapshot\* e a implementação do repositório do \*snapshot\* ([00:12:05](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.wynasir53d0v)). Ele também está refatorando a implementação do método de \*fallback\* ([00:13:31](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.su1yaxlmshw9)).
  - **Discussão sobre Métricas e Dashboards**: O time discutiu a necessidade de métricas, levantada por Henrique, que estava sentindo falta de um card de métricas. A equipe concordou que é importante ter visibilidade, sugerindo a criação de um painel ou \*dashboard\* ([00:14:55](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.q2bxmedlh30p)). Eles consideraram se as métricas deveriam ser unificadas ou separadas, concluindo que uma visão unificada não seria interessante devido às diferenças entre os produtos (biometria, documentoscopia), mas concordando que métricas específicas de \*fallback\* e latência do orquestrador são cruciais ([00:17:00](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.h3ldpv98mjb4)) ([00:24:06](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.pyxgocfypc04)).
  - **Definição de Métricas Focadas no Orquestrador**: Chegou-se a um consenso de que as métricas mais importantes para o orquestrador são as específicas de \*fallback\* por fornecedor (vendor), como a frequência e o momento do \*fallback\* ([00:21:13](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.d3gkuplb1vu6)). Também foi considerado importante incluir a latência, para garantir que o orquestrador não adicione \*overhead\* ou custos computacionais significativos ao processo, que é um ponto crítico ([00:25:04](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.uktalpnrwafc)).
  - **Próximos Cartões de Tarefas**: Luiz Morais se comprometeu a criar dois novos cartões de tarefas: um para subir o PR da métrica e outro para criar um painel ou \*dashboard\* para as métricas de \*fallback\* e latência ([00:23:06](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.ha0r1er676mb)) ([00:26:02](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.r2ts55h1wvp7)).
  - **Contexto do Projeto Orquestrador (Para Erika Miwa Takahama)**: Luiz Morais forneceu um resumo rápido sobre a finalidade do orquestrador: lidar com a coexistência da Serasa e da única como provedores. O orquestrador tem a função de priorizar provedores com base em regras (influenciadas por fatores financeiros, como franquias e contratos) e de fazer a troca de provedor quando um deles se mostra degradado ou fora do ar ([00:26:50](https://docs.google.com/document/d/1KlBIshY2FS2ovRaj_S5abpsqe_XamdWfcXh_hYdXUkI/edit?ouid=108913238464406425154#heading=h.xmbw8fh0gltd)).

### Próximas etapas sugeridas

  - Gustavo Akira Uekita vai criar um card para fazer testes de biometria em produção, a fim de gerar insumos para o time.
  - Luiz Morais vai abrir dois cards: um para subir o PR da métrica de fallback por vendor do orquestrador e outro para criar um dashboard separado para monitorar latência, erros e fallbacks por vendor.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=yLUdmLUIhfon4g23pB9iDxIPOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 10 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Essa aqui  
**Luiz Morais:** Bom dia. Bom dia, Kira.  
**Gustavo Akira Uekita:** Bom dia, Luiz.  
**Luiz Morais:** Beleza,  
**Gustavo Akira Uekita:** Tranquilo?  
**Luiz Morais:** tranquilo. Tá em  
**Gustavo Akira Uekita:** Tô, tô aqui.  
**Luiz Morais:** Perso.  
**Gustavo Akira Uekita:** Entendi. Cara, estamos acabando já esse negócio de festador aí,  
**Luiz Morais:** Foi rápido, né? Falei que era rápido. Já tá voando.  
**Gustavo Akira Uekita:** cacetado.  
**Luiz Morais:** Tem que arrumar a tarefa já.  
**Gustavo Akira Uekita:** Não, eu tô, eu tô travado aí já.  
**Luiz Morais:** Eh, só tem só tem uma de código e tá dependendo,  
**Gustavo Akira Uekita:** Eu  
**Luiz Morais:** né? tá  
**Gustavo Akira Uekita:** também tô blocket por causa do que eu preciso do provide do  
**Luiz Morais:** bloqueado.  
**Gustavo Akira Uekita:** update do snapshot erro da tranquilo.  
**Rudolfo Borges Oliveira:** Opa, bom dia, pessoal.  
**Luiz Morais:** Bom dia,  
**Rudolfo Borges Oliveira:** E aí, Luiz? Muito calor aí, cara?  
**Luiz Morais:** rapaz. Hoje até que não,  
**Rudolfo Borges Oliveira:** p\*\*\*\*, como não,  
**Luiz Morais:** mas hoje tá até que tá agradável  
   
 

### 00:01:15

   
**Rudolfo Borges Oliveira:** cara? Hoje tem suportável, cara. Para mim tem suportável aqui.  
**Luiz Morais:** aqui.  
**Rudolfo Borges Oliveira:** Que a gente tem o qu 10 acho que nem 5 km de distância. Tá para mim tá insuportável, velho. Vou para aí então.  
**Luiz Morais:** Tá muito calor aí. É,  
**Rudolfo Borges Oliveira:** p\*\*\*\*,  
**Luiz Morais:** aqui tá legal,  
**Rudolfo Borges Oliveira:** aqui tá tá horrível.  
**Luiz Morais:** cara.  
**Rudolfo Borges Oliveira:** Vamos vou vou paraa tua casa aí,  
**Luiz Morais:** Eu não sei,  
**Rudolfo Borges Oliveira:** cara, porque aqui tá insuportável.  
**Luiz Morais:** mas uns dias desses dias atrás tá fazendo calozão.  
**Rudolfo Borges Oliveira:** Nossa, tá horrível hoje,  
**Luiz Morais:** Acho que é porque tava um pouco nublado aqui.  
**Rudolfo Borges Oliveira:** velho.  
**Luiz Morais:** Um pouco, não muito, né? Tem aberto. Vai deve ter alguma nuvem bem em cima aqui.  
**Rudolfo Borges Oliveira:** Deve ser.  
**Luiz Morais:** Mas deu muito frio não tá também não.  
**Rudolfo Borges Oliveira:** Estacionou em cima da tua casa aí. Porque não é possível, cara.  
**Luiz Morais:** Tá assim quase calor aqui já.  
**Rudolfo Borges Oliveira:** Ah, frio é impossível.  
**Luiz Morais:** Talvez mais  
   
 

### 00:01:53

   
**Rudolfo Borges Oliveira:** Frio é impossível. Frio não tem como mesmo.  
**Luiz Morais:** tarde.  
**Gustavo Akira Uekita:** Ai ai.  
**Rudolfo Borges Oliveira:** Ai,  
**Gustavo Akira Uekita:** Já, já, já estamos acabando o orquestrador, hein,  
**Luiz Morais:** É rapidão, rapaz. rápido.  
**Gustavo Akira Uekita:** gente.  
**Luiz Morais:** agachador, não falei que era rápido, mas era uma coisa pareceu meio demoradão,  
**Rudolfo Borges Oliveira:** demais.  
**Luiz Morais:** mas b cinco coisas que a gente ia  
**Rudolfo Borges Oliveira:** Bom demais, cara.  
**Gustavo Akira Uekita:** Na verdade,  
**Luiz Morais:** fazer tá bloc só que falta uma tesque na verdade  
**Gustavo Akira Uekita:** a gente já tá block.  
**Luiz Morais:** essa tesque tá block senão não faltava nenhuma em progress ou  
**Rudolfo Borges Oliveira:** Caramba,  
**Gustavo Akira Uekita:** É, não,  
**Luiz Morais:** do  
**Gustavo Akira Uekita:** não faltaria nenhuma. Estaria tudo em  
**Rudolfo Borges Oliveira:** não pode faltar a dele aqui não, né? Você falta uma dele e já é uma outra.  
**Gustavo Akira Uekita:** progreste.  
**Luiz Morais:** amanhã já tem que amanhã já tem Amanhã já.  
**Rudolfo Borges Oliveira:** Já tá, já tá em produção o negócio já.  
**Luiz Morais:** Trust é trusted. Trust é  
   
 

### 00:02:48

   
**Rudolfo Borges Oliveira:** Exatamente.  
**Luiz Morais:** trusted.  
**Gustavo Akira Uekita:** Isso daí já.  
**Rudolfo Borges Oliveira:** Pois é, né? Já tá, já tá em produção, já fez rollout e tudo mais.  
**Luiz Morais:** Já tem que arrumar a tarefa para amanhã  
**Rudolfo Borges Oliveira:** Caraca,  
**Luiz Morais:** já.  
**Gustavo Akira Uekita:** ia colocar em semana que vem já no máximo semana que vem já  
**Rudolfo Borges Oliveira:** até  
**Gustavo Akira Uekita:** teste já deixar tudo  
**Rudolfo Borges Oliveira:** eu não sei se vocês vocês estão sabendo aí,  
**Gustavo Akira Uekita:** certinho.  
**Rudolfo Borges Oliveira:** mas tá rolando um projeto chamado Auto equity aí. tá precisando de ajuda.  
**Gustavo Akira Uekita:** pessoal de orquestradora estrutura.  
**Rudolfo Borges Oliveira:** É exato. Tem um orquestrador lá também queerem de orquestrador para orquestrador,  
**Luiz Morais:** Ador também  
**Rudolfo Borges Oliveira:** né?  
**Gustavo Akira Uekita:** Que isso?  
**Rudolfo Borges Oliveira:** Ah, meu Deus.  
**Gustavo Akira Uekita:** É um pouquinho diferente.  
**Luiz Morais:** é bem diferente.  
**Rudolfo Borges Oliveira:** É, né?  
**Gustavo Akira Uekita:** Eu acho que o nosso é um pouquinho  
**Rudolfo Borges Oliveira:** É.  
**Luiz Morais:** Aqui esse orquestrador não é nenhum componente do orquestrador  
**Gustavo Akira Uekita:** mais  
**Luiz Morais:** lá.  
   
 

### 00:03:44

   
**Rudolfo Borges Oliveira:** Tá aqui.  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** depois depois ainda a gente tem que fazer ainda a gente tem que fazer a questão lá  
**Rudolfo Borges Oliveira:** Finou.  
**Gustavo Akira Uekita:** do da mudança do driver, né? Por causa que senão a gente não sobe para a único paraa produção.  
**Luiz Morais:** Driver de driver.  
**Gustavo Akira Uekita:** Driver de biometria do  
**Rudolfo Borges Oliveira:** Ah,  
**Gustavo Akira Uekita:** crio.  
**Rudolfo Borges Oliveira:** sim.  
**Luiz Morais:** Ah,  
**Rudolfo Borges Oliveira:** Tem que adicionar único lá,  
**Gustavo Akira Uekita:** Exato.  
**Rudolfo Borges Oliveira:** né?  
**Luiz Morais:** eu nunca nem mexi,  
**Gustavo Akira Uekita:** Senão a gente não sabe o a único.  
**Luiz Morais:** eu nunca nem lá é que é a gente que mexe. Stef é Henrique de  
**Gustavo Akira Uekita:** Não é o time de é o próprio transúion que mexe.  
**Luiz Morais:** a  
**Gustavo Akira Uekita:** O time de decisioning.  
**Rudolfo Borges Oliveira:** Decide on faz interface,  
**Gustavo Akira Uekita:** O time de Decision é responsável. É,  
**Luiz Morais:** pessoa.  
**Rudolfo Borges Oliveira:** né?  
**Gustavo Akira Uekita:** Decision é responsável por fazer toda a comunicação com Eu não posso chamar de Decision mais não é mais Decisioning. Eu eu não lembro qual é o nome da nova, mas ela antiga squad decision faz a parte de comunicação com a transúnia.  
   
 

### 00:04:38

   
**Rudolfo Borges Oliveira:** Eu  
**Gustavo Akira Uekita:** A transúion faz a parte do eu  
**Luiz Morais:** Antiga devia ter um de para aí de verão um de para aí.  
**Rudolfo Borges Oliveira:** nem sabia que tinha  
**Gustavo Akira Uekita:** eu não vou saber falar o nome novo,  
**Rudolfo Borges Oliveira:** mudado.  
**Gustavo Akira Uekita:** tá gente?  
**Luiz Morais:** Tem que fazer um um ACL ACL de  
**Gustavo Akira Uekita:** Eu vou precisar porque certeza que eu vou  
**Luiz Morais:** SC.  
**Gustavo Akira Uekita:** continuar chamando de decision, de prima.  
**Rudolfo Borges Oliveira:** Eu nem sabia que tinha mudado,  
**Gustavo Akira Uekita:** Ah,  
**Rudolfo Borges Oliveira:** cara.  
**Gustavo Akira Uekita:** é que hoje em dia tudo virou um só, né,  
**Rudolfo Borges Oliveira:** Ah,  
**Gustavo Akira Uekita:** que vai aí eh unificaram tudo,  
**Rudolfo Borges Oliveira:** sim. Tudo, né?  
**Gustavo Akira Uekita:** tanto Pricing, Decision e BSP, eu acho também. Então ficou bem, então na minha cabeça deve tá muito confuso, porque para mim eram três coisas totalmente diferentes  
**Rudolfo Borges Oliveira:** Sim. E aí continua sendo para  
**Gustavo Akira Uekita:** também.  
**Rudolfo Borges Oliveira:** mim.  
**Gustavo Akira Uekita:** Mas assim, eles estão, eles já abriram chamado para transunion e a gente precisa fazer mais biometrias para eles da único, para eles poderem ter insumos.  
   
 

### 00:05:36

   
**Gustavo Akira Uekita:** Eu vou criar esse card pra gente para fazer esses testes em produção. Aí quem tiver livre pede aí, porque senão a gente também atrasa as questões da UNI e a e também porque a Transunion tem 10 dias úteis para fazer essas  
**Rudolfo Borges Oliveira:** Uhum.  
**Gustavo Akira Uekita:** mudanças e é um tempo até que grande,  
**Rudolfo Borges Oliveira:** Mas eles estavam indo peles estavam indo no caminho errado, né? Eles tinham entendido que era um novo drive.  
**Gustavo Akira Uekita:** né?  
**Rudolfo Borges Oliveira:** Não era isso?  
**Gustavo Akira Uekita:** Isso. Eles tinham entendido que era um novo driver, mas hoje depois da gente conversar um pouco, eh, ficou como um ficou como só modificações driver já existente de biometria, que é bem melhor, né?  
**Rudolfo Borges Oliveira:** É só para calibrar o o range, né, de  
**Gustavo Akira Uekita:** Isso. E as novas metadados para o time de risco ter mais ter os insumos corretos para fazer a  
**Rudolfo Borges Oliveira:** def  
**Gustavo Akira Uekita:** decisão de aprova reprova sem ter muitos problemas.  
**Luiz Morais:** Isso é que chama de políticas.  
**Gustavo Akira Uekita:** Bandica.  
**Rudolfo Borges Oliveira:** Так.  
**Luiz Morais:** Políticas, né?  
**Gustavo Akira Uekita:** Aham. Eh, é que assim são duas coisas diferentes.  
   
 

### 00:06:40

   
**Gustavo Akira Uekita:** Existem políticas e existem drivers. Drivers são quem pega em  
**Luiz Morais:** Deixa eu anotar nas no meu glossário que já tá dando quase 30  
**Gustavo Akira Uekita:** chumos.  
**Luiz Morais:** páginas.  
**Gustavo Akira Uekita:** O glossório do Luiz é vai ser um documento oficial de trch uma  
**Luiz Morais:** É políticas e drive.  
**Gustavo Akira Uekita:** hora.  
**Luiz Morais:** Depois eu  
**Gustavo Akira Uekita:** Um dia virou um documento oficial de trch glossado do Luiz.  
**Erika Miwa Takahama:** Compartilha com nós aí.  
**Gustavo Akira Uekita:** do jeito que ele é.  
**Luiz Morais:** tá bem na mais eu tô brincando já não tem 30 não, mas tem. Deixa eu ver aqui o número exato. Não,  
**Gustavo Akira Uekita:** Ô,  
**Luiz Morais:** não é que 50.  
**Gustavo Akira Uekita:** já umas belas páginas que eu lembro que  
**Luiz Morais:** Não, não, não, não, não, não. Ó, na minha defesa tá 50 páginas, mas é porque eu anoto,  
**Gustavo Akira Uekita:** ele  
**Luiz Morais:** tipo, por exemplo, o o grad do o resumo dos projetos da tecnologia do grad, mas mas não vamos focar nisso não,  
**Gustavo Akira Uekita:** mais técnico.  
**Luiz Morais:** senão vai parecer que é bagunça já.  
   
 

### 00:07:31

   
**Luiz Morais:** Parece ou revelar minha baguncinha.  
**Gustavo Akira Uekita:** Mas assim, driver é aquilo que pede o insumo, né? Tipo assim, é quem o driver bate em trusth, o driver bate em decision e assim por diante. O política já é o a gestão do fluxo. Então sempre sempre lembra que a gente só a comunicação é via drive, tá? Eh, tanto que temos coisas assim batendo em trust, tá pessoal? Temos questões de facem match, mas para pegar os insumos de biometria você pode ter intígo, tá? Tanto biometria quanto dooscopia ou CR também. Então tudo vai por decis, que na verdade é o correto, né? Tipo, se for pensar, a gente emite o evento, decide salva e vai para decision. Eu vou perguntar pro Thiago se ele vem para da, senão o Henrique não vai conseguir entrar, tá, pessoal? Ele  
**Luiz Morais:** Já.  
**Rudolfo Borges Oliveira:** Tava pensando,  
**Gustavo Akira Uekita:** tá  
**Rudolfo Borges Oliveira:** tava até questionando com o Henrique na semana passada. Seria interessante ter um score nosso, né, acreditas, né,  
**Gustavo Akira Uekita:** sim,  
**Rudolfo Borges Oliveira:** que aí a gente faria ou depara, né?  
   
 

### 00:08:40

   
**Gustavo Akira Uekita:** não é fácil com o  
**Rudolfo Borges Oliveira:** meio que resolveria esse problema lá com a comização de de drive,  
**Gustavo Akira Uekita:** crivo,  
**Rudolfo Borges Oliveira:** essas coisas.  
**Gustavo Akira Uekita:** diminuir a carga cognitiva também pra gente quando a gente adicionar o novo provedor, né?  
**Rudolfo Borges Oliveira:** Sim,  
**Gustavo Akira Uekita:** Porque só ficaria aqui dentro de casa,  
**Rudolfo Borges Oliveira:** exatamente. Aí a gente faria o depara, né?  
**Gustavo Akira Uekita:** porque Sim,  
**Rudolfo Borges Oliveira:** faria a tradução lá para pro  
**Gustavo Akira Uekita:** porque hoje em dia, se for pensar, a gente tem dois lugares que a gente toma decisão,  
**Rudolfo Borges Oliveira:** criale,  
**Gustavo Akira Uekita:** entre aspas, né? A gente toma decisão de tr de aprovar ou reprovar a biometria e a gente também tem a decisão do crio se aprova ou reprova. É que vale,  
**Rudolfo Borges Oliveira:** né?  
**Gustavo Akira Uekita:** porque aqui a gente só recomenda na teoria,  
**Rudolfo Borges Oliveira:** Sim,  
**Gustavo Akira Uekita:** né?  
**Rudolfo Borges Oliveira:** sim.  
**Gustavo Akira Uekita:** O nosso a prova e reprova é só um tipo de, como se fala, é um pré-aprovação que vale mesmo é lá no final, no crio com outros insumos,  
   
 

### 00:09:28

   
**Rudolfo Borges Oliveira:** É tipo,  
**Gustavo Akira Uekita:** etc.  
**Rudolfo Borges Oliveira:** tipo o marido na no relacionamento, né? Fala, mas vale nada,  
**Gustavo Akira Uekita:** Exato.  
**Rudolfo Borges Oliveira:** né?  
**Gustavo Akira Uekita:** Ah,  
**Rudolfo Borges Oliveira:** Que vale a voz da mulher no final.  
**Gustavo Akira Uekita:** exato. A gente falou no final, mas é um Sim.  
**Rudolfo Borges Oliveira:** É exato. Exatamente. Eu concordo.  
**Gustavo Akira Uekita:** Vamos,  
**Rudolfo Borges Oliveira:** Eu concordo com a sua decisão.  
**Gustavo Akira Uekita:** vamos fazer só para parecer que a gente tem alguma decisão em  
**Rudolfo Borges Oliveira:** Exato.  
**Gustavo Akira Uekita:** cima.  
**Rudolfo Borges Oliveira:** Tipo treste, né? Tipo treste. É isso aí.  
**Gustavo Akira Uekita:** Exatamente. H. É,  
**Luiz Morais:** Para que vocês não achem que eu sou maluco?  
**Gustavo Akira Uekita:** carac.  
**Luiz Morais:** O grossário, na verdade, é só quatro páginas aqui, não é? Porque o arquivo todo é que tem 50, mas eu não estudo um monte de coisa. Bo, departamentos, squads, tribos, comandos mais  
**Rudolfo Borges Oliveira:** Você  
**Luiz Morais:** usados.  
   
 

### 00:10:15

   
**Gustavo Akira Uekita:** Caraca, cara. Aí tá quente aqui, tá frio  
**Erika Miwa Takahama:** Não aguento mais.  
**Luiz Morais:** É aqui.  
**Gustavo Akira Uekita:** que tá frio.  
**Luiz Morais:** Tá aquele solzinho gostoso assim. Deve tá uns 20 e poucos graus.  
**Gustavo Akira Uekita:** Tava chovendo agora a  
**Luiz Morais:** 20, mas tá, tá esquentando aqui já. Começou a esquentar.  
**Gustavo Akira Uekita:** pouco.  
**Luiz Morais:** Parece que o calor do Rodolfo tá chegando aqui já.  
**Erika Miwa Takahama:** Que inveja de vocês. O céu tá branco assim, não dá para ver nada aqui. Tá nublado.  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** E daí que tá horrível.  
**Erika Miwa Takahama:** Tristeza. Ok.  
**Gustavo Akira Uekita:** Aqui é aqui realmente é o clima de São Paulo. É triste. Você olha pra janela, pensa que é clima  
**Rudolfo Borges Oliveira:** tá no inersonal ou quê?  
**Luiz Morais:** Primeiro dia que eu cheguei em São Paulo, mano,  
**Gustavo Akira Uekita:** morto.  
**Luiz Morais:** eu vi um chiado minha, eu só queria ficar deitado assim,  
**Rudolfo Borges Oliveira:** Aquele  
   
 

### 00:11:01

   
**Luiz Morais:** meu com a preguiça da Não, preguiça não, assim, sem energia. Parece que o frio tava consumindo toda a minha energia.  
**Gustavo Akira Uekita:** Hoje eu tô no imperson. Sim. Tô.  
**Rudolfo Borges Oliveira:** tá abri aí  
**Gustavo Akira Uekita:** Eu É.  
**Rudolfo Borges Oliveira:** também.  
**Gustavo Akira Uekita:** É. Bem, é, eu acho que eu eu acho que vai pegar justo nas minhas férias, mas Aham.  
**Rudolfo Borges Oliveira:** Sério?  
**Gustavo Akira Uekita:** Talvez esteja se peguem justo nas minhas férias, que eu não eu não sei que dia é o imperso.  
**Rudolfo Borges Oliveira:** Em junho eu vou também.  
**Luiz Morais:** Não foi pro in.  
**Rudolfo Borges Oliveira:** Não, não, eu vou a cada três meses.  
**Gustavo Akira Uekita:** Pessoal,  
**Luiz Morais:** Ah.  
**Gustavo Akira Uekita:** como o Thiago não me respondeu, ã, vamos começar da eh, começando da esquerda pra direita. Eh, da minha parte eu mandei um e-mail pro Seraz para vocês estão conseguindo me ouvir certinho? Boa. Ã, eu enviei o e-mail pro Seraza. O Serasa ficou de fazer análise poros números de conversão sobre os erros de token, mas já sabemos como Serasa vai demorar bastante.  
   
 

### 00:12:05

   
**Gustavo Akira Uekita:** Esse daqui tá em Doni já que são as métricas, os novos dashboards em relação a único, mesmo que não tenham dados em produção ainda para você para verificar, mas os dashboards já estão prontos, os monitores já estão preparados e então quando tiver já em produção a gente não vai ter nenhuma surpresa. Ã, outra coisa que eu coloquei em doni foi a questão do publisher de providers, do eventos de provider, já está pronto já, worker, etc. E agora eu tô implementando a a parte de listening do evento. Ã, isso tá meio que em block, entre aspas, tá? Por causa que ainda precisa do provider update, do update provider lá da parte do orquestrador, mas eu tô em paralelo já fazendo a questão de emitir os eventos do dentro do analyze biomet analy capture e do capture finish. E da minha parte é isso. Além disso, eu conversei com o time de sobre a questão da Único e eu vou criar uma tarefa  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** sobre fazer alguns testes em produção para eles, para eles terem. Beleza, boa, Luiz.  
**Luiz Morais:** vi pra don essa que tava em code review lá de criar os points. Tava em code review ontem no mais de cinco aqui, ó.  
   
 

### 00:13:31

   
**Luiz Morais:** Essa daí de point de escrita de review, finalizei o PR, subi para doni essa de implementar a lógica do do snapshot. Aí consegui mover para don finalizar também. Depois eu puxei essa outra de implementar o repositório do snapshot no RS, consegui finalizar o PR também. Depois eu puxei essa outra de implementar os métodos do fullback no Work Street. Na verdade vai ser um método que não vai ter mais pullback de análise de captura. Já implementei ela praticamente, então só fazendo a refaturação aqui para ficar limpinha e puxar. Na verdade só tem uma de código, né, outra de documentação e tem um pósdate só. A minha parte foi isso. Além disso, são aquelas coisas normais, PR as coisas.  
**Gustavo Akira Uekita:** Bom, eh, do Thaago. Eh, ele não tá na hoje.  
**Luiz Morais:** Ele tá com aquela que tá te bloqueando,  
**Gustavo Akira Uekita:** Exato. Ele tá com aquela que tá me bloqueando,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** que é do processo de atualização do snapshot. Ele também terminou a parte do gets, do get do do provider for backs com heads. E da parte dele que eu saiba é isso.  
   
 

### 00:14:55

   
**Gustavo Akira Uekita:** Ã, é daily. É isso, pessoal. Pos deles  
**Luiz Morais:** Pois dele. Henrique me perguntou sobre métricas. El Ele sentiu falta de algum cardio para métricas. Aí vamos discutir qual, como seria, quais e como seria as métricas relevantes. Nesse caso, já temos algumas métricas com micrometer. Por exemplo, no fall, toda vez que tiver um fallback, já vai ter lá contabilidade métrica dizendo que teve o fall, quantas vezes teve o fall,  
**Gustavo Akira Uekita:** Eu  
**Luiz Morais:** qual hora teve o fall, eh, esse tipo de coisa.  
**Gustavo Akira Uekita:** eu acho que o o Henrique falou mais em questão de dashboard, cara. É que, por exemplo,  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** eh não tem nenhum lugar pra gente visualizar as métricas por por exemplo pelas pelas atividades que a gente fez. Seria bom dashboard, se não dashboard próprio, ou pelo menos um dashboard novo lá em biometria ou alguma coisa nesse sentido.  
**Luiz Morais:** painelzinho no dashboard, né,  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** e mostro  
**Gustavo Akira Uekita:** porque senão a gente não tem visibilidade. A gente tem as métricas,  
**Luiz Morais:** Qual?  
   
 

### 00:16:01

   
**Gustavo Akira Uekita:** beleza? Mas a visibilidade é importante também, que métrica por métrica é  
**Luiz Morais:** Aí o que você Isso no caso é tanto médica quanto o dashboard,  
**Gustavo Akira Uekita:** meio  
**Luiz Morais:** né? Quando ele citou médica, ó,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** ele ele tá já tá implícita aí que ele é um dashboard ou um painel no dashboard. E aí, o que vocês acham? Por exemplo, a gente já tem eh na hora que vai fazer o cálculo de snapshot o erro rate dos a quantidade de processamento, a quantidade de erro pro vendors, ser asa único, quanto ser usa, quanto de de percentual de erro ser eh serasa no geral, tá? Todos os providers. Aí vocês acham interessante a gente jogar isso em uma métrica para colocar isso no dashboard, a gente poder acompanhar em tempo real? Serasa tá com 1% de erros. Serasa tá com 5% de erro. Eh, somando os erros gerais deles, eh o uso também, né, quantidade de hits que tá tendo no Cerasa,  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** hits, erros, todas essas coisas que a gente usa.  
**Gustavo Akira Uekita:** é que é é que a gente já tem isso na  
   
 

### 00:17:00

   
**Luiz Morais:** Vocês acham interessante a gente acompanhar no  
**Gustavo Akira Uekita:** teoria, né,  
**Luiz Morais:** dashboard?  
**Gustavo Akira Uekita:** que é os recursos do Seras que aquele aquela taberta de recursos serados, a gente já tem todos os sites, todos os erros de error hate, se for pensar, né? H,  
**Luiz Morais:** Ele só tá separado,  
**Gustavo Akira Uekita:** e também tem o da UNIC.  
**Luiz Morais:** no caso, esse que a gente tá unificando, né? Você acha interessante de não tá?  
**Gustavo Akira Uekita:** É que uma visão unificada não é tão interessante por causa  
**Luiz Morais:** Tá modificando ou não? Faz muita diferença, né?  
**Gustavo Akira Uekita:** que são produtos muito diferentes. Se eu for pensar, né, biometria e documentoscopia. Eh, na verdade os três os as três produtos que a gente tem hoje, né, considerados, que é biometria, documentoscopia e documentoscopia men, eles funcionam de três formas muito diferentes. Não sei se valeria a pena a gente tá verificando por por uma visão muito geral, mas aí também a gente pode discutir se vale ou não. Fala, Rodolfo.  
**Rudolfo Borges Oliveira:** Não, só sobre as métricas, acho que acho que faz sentido realmente ter ali por etapa, como você comentou, mas eu acho que vale a gente ter uma métrica de entrega de provider no orquestrador.  
   
 

### 00:18:11

   
**Guilherme Malinski:** M.  
**Rudolfo Borges Oliveira:** Eu acho que seria interessante a gente entender ali qual, porque por mais que a gente tenha métricas distribuídas por por etapa, etc, pro fluxo, mas pode ter algum bug no orquestrador que entregue um provider que não deveria. Então a gente teria que ter alguma um acompanhamento, né? Não sei, talvez nem métrica, mas alguma alguma forma de identificar. que seja log, mas a gente tem que ter uma forma de identificar ali.  
**Luiz Morais:** Não, log a gente tem e tá bem claro lá, inclusive Qual se usa priorizar cada etapa daquela regrinha lá,  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** se ele porque ele pode executar várias regras, por exemplo, ele pode não achar o provedor saudável e continuar com primário, tudo isso tá logando eh de fácil consulta.  
**Rudolfo Borges Oliveira:** Boa.  
**Luiz Morais:** Agora, eh, não,  
**Gustavo Akira Uekita:** Hoje  
**Luiz Morais:** não tem nada para que a gente possa fazer uma query em dashboard. O que tem não tá tão específico. Por exemplo, toda vez que bater no falle do fall. Você vai dizer quantos fullbacks fez no dia. E aí, Guilherme? Mas não vai dizer quantos fullback foi de único para Serasa e de Serasa para único.  
   
 

### 00:19:07

   
**Rudolfo Borges Oliveira:** Aha.  
**Luiz Morais:** Eu acho que talvez o Henrique queira saber algo mais específico assim, né? Tipo, quantas vezes acontece Fback de Serasa para únic de Único para Serasa, né? Acho que talvez seja nesse sentido,  
**Rudolfo Borges Oliveira:** Então eu acho que eu iria eu iria nessa linha,  
**Luiz Morais:** né?  
**Rudolfo Borges Oliveira:** cara. Eu concordo com o que o Aer comentou, assim, é o que é métrica do orquestrador é o que diz respeito ao orquestrador e a função do orquestrador é definir qual vai ser o provider que ele vai entregar. Então acho que isso aí faz sentido ter, sabe? Agora métricas dos eventos sendo quem vai chegando ali, eu acho que já faz sentido ali mais para pros fluxos, né? Cada fluxo coleta tua métrica correspondente ao fluxo ali. Mas acho que essa esse ponto de ter métrica sobre o provider que tá sendo disponibilizado,  
**Luiz Morais:** КС.  
**Rudolfo Borges Oliveira:** acho que a gente deveria ter  
**Luiz Morais:** Você falou sobre fluxo,  
**Rudolfo Borges Oliveira:** sim.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** a gente também poderia ter no painel lá quantas vezes acontece o, não sei se vai ser, já tem uma informação na outra, o fluxo também, né? Quantas vezes acontece o fallagera, trocando pelo ônib, qual é o fluxo que acontece?  
   
 

### 00:20:14

   
**Luiz Morais:** Qual o fluxo que mais acontece? Acham relevante especificar isso por fluxo também?  
**Gustavo Akira Uekita:** Não,  
**Luiz Morais:** Não,  
**Gustavo Akira Uekita:** por causa que o orquestrador na teoria é agnóstico,  
**Luiz Morais:** porque já meio que, né?  
**Gustavo Akira Uekita:** né? Se for pensar, ele não ele não verifica muito a parte de fluxo porque tecnicamente ele não a captura,  
**Luiz Morais:** também.  
**Gustavo Akira Uekita:** né, que é o que a gente tá mais interessado no momento, que é o que realmente troca, ele não verifica fluxo, né? Se a gente tivesse falando de análise, por exemplo, aí a gente até poderia pensar nesse sentido, por causa que aí você teria análise sé para análise análise do próprio provedor. Mas em relação à captura em si, que é o ponto focal dessa entrega, não não vejo muito valor, sabe? Tipo, ele ele não faz tanta  
**Rudolfo Borges Oliveira:** É,  
**Gustavo Akira Uekita:** diferenciação.  
**Rudolfo Borges Oliveira:** acho que independente, acho Acho que não. O orquestr não deveria conhecer nada além do provider.  
**Luiz Morais:** específico, a regra específica,  
**Gustavo Akira Uekita:** Sim,  
**Rudolfo Borges Oliveira:** É,  
**Luiz Morais:** né?  
**Rudolfo Borges Oliveira:** exatamente.  
**Gustavo Akira Uekita:** só o  
   
 

### 00:21:13

   
**Rudolfo Borges Oliveira:** É só vendo  
**Luiz Morais:** Boa. Então, basicamente o que a gente tá quase fechando aqui é que o tem a  
**Rudolfo Borges Oliveira:** aqui.  
**Gustavo Akira Uekita:** vender.  
**Luiz Morais:** métricas específicas de FBEC por vendedor, do orquestrador,  
**Rudolfo Borges Oliveira:** Isso.  
**Luiz Morais:** né? O que ele faz de mais importante é o fall e a gente saber quantas empresas ele fazback, que hora ele faz fallam.  
**Gustavo Akira Uekita:** E por ah,  
**Luiz Morais:** Mas ele faz fullback,  
**Rudolfo Borges Oliveira:** Sim.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** talvez até uma uma tabela como a gente fez no Biometrics, é,  
**Luiz Morais:** Eh, gráficozinho também com a curva temporal,  
**Gustavo Akira Uekita:** Biometric errors ou é sim pra gente ter uma noção  
**Luiz Morais:** né? Ver que horas ele, que hora o pico, né?  
**Gustavo Akira Uekita:** do pior teve pico de mudança ou por exemplo a gente saber  
**Luiz Morais:** Foback  
**Gustavo Akira Uekita:** os os maiores motivos de mudança também seria interessante.  
**Rudolfo Borges Oliveira:** Motivo.  
**Luiz Morais:** com hit de fall.  
**Rudolfo Borges Oliveira:** Como assim?  
**Gustavo Akira Uekita:** É tipo, é que tem vezes que tem alguns outros erros que podem ir acontecendo dentro do orquestrador que pode mudar o provedor.  
   
 

### 00:22:08

   
**Gustavo Akira Uekita:** Eh, mas aí é pra gente mais um diagnóstico rápido nosso do que realmente um dashboard,  
**Rudolfo Borges Oliveira:** เฮ  
**Gustavo Akira Uekita:** tá gente? Isso daí é mais para um monitor, tipo, ah, sei lá, não encontrou o provedor que a escrito. Aí, beleza, aí a gente teria o monitor para isso, por causa que aí é um fluxo totalmente anormal.  
**Luiz Morais:** É, isso também não deve acontecer muito se, por exemplo, o flagsmith tiver bem configurado, se os providers, as regras forem bem configuradas. lá. E a coisa que normalmente acontece no início de uma mudança até que alguém percebe que tem uma coisa diferente ali e corrige. Mas no caso não é um erro. A causa raiz não é no próprio orquestrador e sim nos parâmetros que passam para ele,  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** né?  
**Rudolfo Borges Oliveira:** Sim, faz sentido.  
**Gustavo Akira Uekita:** eu acho que isso não vai acontecer, acredito eu. Mas se porventura acontecer, a gente pega o erro.  
**Luiz Morais:** Boa. Então, mas nesse sentido aí de de de falls e de vendors, focar em falls e vendors, né? Outras coisas não seriam relevantes. Beleza,  
   
 

### 00:23:06

   
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** vou acrescentar essa tesca aí também já incluindo a inclusão da métrica e o, acho que é melhor duas tescas, né? uma para subir o PR da métrica e outra para criar o um painel no dashboard ou um dashboard no painel.  
**Gustavo Akira Uekita:** fazer revisão.  
**Luiz Morais:** Fazer essa análise aí, fazer essa análise aí para para ver se vale um dashboard à parte. Eu acho que não. Ou então um painel no dashboard eh de  
**Gustavo Akira Uekita:** de biometria, outro em documentoscopia. Eh,  
**Luiz Morais:** geometria.  
**Gustavo Akira Uekita:** aí vai da pessoa, aí vai mais de uma análise da pessoa junto com uma análise do  
**Luiz Morais:** É, é falar nisso seria até bom, porque o o orquestrador ele tá agnóstico.  
**Gustavo Akira Uekita:** time.  
**Luiz Morais:** Até no método que tô fazendo aqui do orchestre, até no ele obviamente já chegou a biometria já chegou, mas ele tá recebendo de uma forma agnóstica que ele converte o lida com fluxo continuando com string, não com aquelas enôes para que ele não conheça biometria ou  
**Gustavo Akira Uekita:** É que não fluxo  
**Luiz Morais:** documentoscopia. Ele não importa diretamente, por exemplo, provider de biometria, ele recebe só parâmetro lá e ele faz o cálculo.  
   
 

### 00:24:06

   
**Gustavo Akira Uekita:** ele não sabe.  
**Luiz Morais:** Ele basicamente calcula, ele faz ele faz contas lá.  
**Gustavo Akira Uekita:** Hum. A única coisa que ele sabe  
**Luiz Morais:** Mas o dashboard precisa, né? Mas o dashboard precisa de biometria,  
**Rudolfo Borges Oliveira:** Sì.  
**Luiz Morais:** de documentoscopia.  
**Gustavo Akira Uekita:** que  
**Luiz Morais:** Ele não pode misturar, aparecer um um hit de biometria no futuro de documentoscopia. Se a gente tá fazendo ela escalada. É a mé que  
**Rudolfo Borges Oliveira:** Mas vocês acham que é necessário isso?  
**Luiz Morais:** precisa,  
**Gustavo Akira Uekita:** é tipo,  
**Rudolfo Borges Oliveira:** separar  
**Gustavo Akira Uekita:** eh, cara,  
**Luiz Morais:** a gente quer saber  
**Gustavo Akira Uekita:** sendo bem sincero, só para orquestrador, não, tipo, tipo, ã, o no dash de orquestração, eu acho que não precisa,  
**Luiz Morais:** Ou talvez se ou  
**Gustavo Akira Uekita:** por  
**Luiz Morais:** talvez seja melhor um de separado de orquestrador,  
**Gustavo Akira Uekita:** exemplo,  
**Luiz Morais:** né?  
**Rudolfo Borges Oliveira:** É  
**Luiz Morais:** Só para ver lá quantas vezes tá batendo, tá fazendo fullback,  
**Rudolfo Borges Oliveira:** sim.  
**Luiz Morais:** eh, quantas vezes tá dando erro, quantas vezes tá a questão do fback que mais acontece serasa se é único, a curva e até um pouco de latência para ver se ele tá  
   
 

### 00:25:04

   
**Rudolfo Borges Oliveira:** Uhum.  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** adicionando eh custo computacional na na nossa ele tá adicionando overhead ou não, né? voltar mais nessa questão. Boa. Fica legal assim, né? Maravilha.  
**Gustavo Akira Uekita:** Hum.  
**Rudolfo Borges Oliveira:** É isso.  
**Luiz Morais:** Então, pelo menos tem mais dois tesques  
**Rudolfo Borges Oliveira:** Esse foi o ótimo ponto que você colocou. Acho que a latência é do Pult,  
**Luiz Morais:** aí  
**Rudolfo Borges Oliveira:** né? Até put também você identificado quanto tempo demora que a entrar requisição e sair uma resposta. Quanto tempo demorando? Ótimo  
**Luiz Morais:** porque ele vai ficar no meio da biometria,  
**Rudolfo Borges Oliveira:** ponto.  
**Luiz Morais:** que é o ponto mais hot point mais crítico que a gente tem.  
**Rudolfo Borges Oliveira:** Sim,  
**Luiz Morais:** E ainda que ele esteja síncrono,  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** mas a questão de delay,  
**Rudolfo Borges Oliveira:** sim.  
**Luiz Morais:** de atualização, a questão mesmo de consumo de infra, ele pode aumentar o consumo de infra, ele ainda vai processar no mesmo pód, então ele pode concorrer a nível de sistema operacional,  
**Rudolfo Borges Oliveira:** Sì.  
**Luiz Morais:** nível de pode ali.  
   
 

### 00:26:02

   
**Luiz Morais:** E é importante a gente monitorar essa saúde para ver se ele tá performando bem,  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** que se ele ficar pesadão a gente pode, ser necessário, alguma algum ajustezinho, né? Mas nada muito profundo também. Acho que agora não quase não.  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** Fechou, né? Sim. Vou abrir ess card aí. Maravilha. Pelo menos tem card até amanhã. Amanhã a gente vai ter que ver outro, hein?  
**Rudolfo Borges Oliveira:** E amanhã vou entrar aqui porque desse jeito aí você tá  
**Luiz Morais:** Já tá zerando. Foi rapidão, hein?  
**Rudolfo Borges Oliveira:** sa se passar uma semana  
**Gustavo Akira Uekita:** Desse jeito a gente vai ter que começar a implementar a  
**Luiz Morais:** Foi rápido.  
**Gustavo Akira Uekita:** CAF.  
**Rudolfo Borges Oliveira:** você entrar na da aqui você perde totalmente o o contexto do time. Não dá  
**Luiz Morais:** Já tá em outro  
**Rudolfo Borges Oliveira:** não.  
**Erika Miwa Takahama:** Não entrei ontem. Acho que na sexta também não.  
**Luiz Morais:** projeto.  
**Erika Miwa Takahama:** Já não sei nem tá acontecendo mais.  
**Rudolfo Borges Oliveira:** Então também não entrei. Quase fiquei perdido. Só não tô tão perdido porque eu participei dos refinamentos ano passado,  
   
 

### 00:26:50

   
**Erika Miwa Takahama:** Eu  
**Rudolfo Borges Oliveira:** mas senão estaria.  
**Luiz Morais:** Eu acho que Érica não participou do refinamento do orquestrador,  
**Rudolfo Borges Oliveira:** Eu acho que não.  
**Luiz Morais:** né, Éca? Tu já tem contexto do orquestrador ou não?  
**Erika Miwa Takahama:** não, não sei se eu participei. Eu participei de um que você tocou na semana  
**Luiz Morais:** Foi,  
**Erika Miwa Takahama:** passada.  
**Luiz Morais:** mas só que a gente fez três refinamentos porque a gente tava fazendo uma versão mais completa e depois a gente enxugou mais  
**Erika Miwa Takahama:** É.  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** para algo mais rápido. Aí foi ficou bem rápido que até tá acabando rápido,  
**Gustavo Akira Uekita:** graças a  
**Luiz Morais:** mas bem rápido, mas para dar um contexto bem rápido.  
**Gustavo Akira Uekita:** Deus.  
**Luiz Morais:** Eh, o Serasa dá muito problema. a gente tá colocando a única para fazer a não só como uma opção de pode vir de substituir, mas também pode ficar os dois ali como contingência, quando um falhar o outro entrar ou até mesmo quando tiver acabando franquia de um, o outro entrar por uma questão financeira mesmo, que tem a questão de franquia, se eles fazem duas assinaturas, el vai ter que consumir a franquia mínima do CER, senão vai estar desperdiçando dinheiro.  
   
 

### 00:27:53

   
**Luiz Morais:** E para isso,  
**Gustavo Akira Uekita:** Mhm.  
**Luiz Morais:** para esses dois coexistirem, precisa de uma orquestração ali. E a gente tá fazendo essa orquestração. Valeu, Rodolfo. A gente tá fazendo essa essa orquestração, eh, considerando tanto esse uma regra do fluxo que pode ser parametrizável, né? Pode ser priorizável, ou seja, eu quero que priorize, provada serada no fluxo tal. E aí já tem a ver com essa essa questão de de valores,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** de de dinheiro, de de franquia, de de contrato,  
**Gustavo Akira Uekita:** Ah.  
**Luiz Morais:** como também a gente tá escutando os erros que acontecem nos providers, nos pontos de falha deles e também quando um provider se mostra degradado ou se mostra eh fora do ar, a gente troca por outro, acaba sendo essa forma de eh essa orquestração orquestra tanto a parte aí financeira, digamos assim, quanto não orquestra a parte financeira, mas ela tipo tenta contribuir com essa com essa melhor uso da do do contrato, quanto também eh resolver essa questão de problemas que ele dá, né? Substituir um pelo outro na hora que não tiver degradado fora do et.  
**Gustavo Akira Uekita:** É, peço o time é rápido, graças.  
   
 

### A transcrição foi encerrada após 00:29:40

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr