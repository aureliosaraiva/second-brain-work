# **ð Observações**  

 jul. 10, 2026

## **Ambiente de testes - plano** 

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com)

Anexos [Ambiente de testes - plano ](https://calendar.google.com/calendar/event?eid=NzBzbWw5ZjlrdGtkZXZicW1rMTc3aWhhODggYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?usp=drive_web&tab=t.aml0dk1kfmpi) 

  
  

### **Resumo**

Reunião abordou padronização de fluxos, atualizações de infraestrutura e estratégia para a nova iniciativa de Recursos Humanos.  
  
**Infraestrutura e padronização técnica**  
A desativação de 23 aplicações foi concluída com sucesso. A aprovação da Arquitetura de Decisão Restrita padronizou fluxos de trabalho e simplificou as configurações de autenticação para sistemas internos.  
  
**Iniciativa estratégica de Recursos Humanos**  
O projeto focado em Recursos Humanos funcionará de forma independente para agilizar o lançamento de produtos. Exigências regulatórias urgentes relacionadas aos vales de alimentação causaram atrasos na execução das etapas iniciais.

  
  

### **Próximas etapas**

  - \[Rafael Leonardo\] Resumir reunião: Enviar o resumo da reunião realizada no dia 1 para o time.
  - \[Renato Zannon\] Instalar plugin: Instalar o plugin no Ingress após a conclusão da resolução do incidente atual.
  - \[Aurelio Saraiva\] Resolver automação: Implementar a automação necessária para o workflow centralizado na próxima semana.
  - \[Aurelio Saraiva\] Criar validações: Desenvolver validações no pull request analyzer para assegurar a aderência ao workflow padronizado.
  - \[Aurelio Saraiva\] Incentivar times: Estimular as equipes de desenvolvimento a migrar os projetos para o novo fluxo de trabalho padronizado.
  - \[Ana Lucia\] Agendar reunião: Verificar as agendas dos participantes para marcar o próximo checkpoint na sexta-feira.
  - \[Ana Lucia\] Fazer follow-up: Realizar o follow-up sobre o tema de HTEC com o grupo na próxima semana.

  
  

### **Detalhes**

  - **Limpeza de Aplicações**: Aurelio Saraiva reportou que 23 aplicações estão programadas para serem encerradas na próxima semana, tendo sido desligadas em ambiente de produção sem que houvesse reclamações até o momento. Rafael Leonardo mencionou um incidente ocorrido na quarta-feira anterior, no qual houve a exclusão acidental de um banco de dados Redis devido a um \*ticket\* com instruções imprecisas sobre exclusão de infraestrutura, destacando a necessidade de maior clareza nas solicitações ([00:00:17](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.7blwbabcm01a)).
  - **Contexto Climático e Manutenção**: Os participantes discutiram informalmente as altas temperaturas, com médias de 39°C em Valência, chegando a picos de 45°C em locais específicos, comparando a situação à de Dubai. Foi abordado o desafio de manutenção de ar-condicionado em períodos de calor extremo, e Renato Zannon relembrou um incidente ocorrido em Leipzig, Alemanha, onde o asfalto derretido interrompeu o serviço de bondinhos, ilustrando impactos físicos de eventos climáticos extremos ([00:02:17](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.w06iv4hfbs30)).
  - **Atualização do Plugin do Kong e Infraestrutura**: Renato Zannon detalhou o status do incidente recente e as melhorias aplicadas no nível do Kong, mencionando que novas restrições causaram a quebra de automações que dependiam de vulnerabilidades. O plano atual envolve o desenvolvimento de um método alternativo de autenticação para o serviço "Make" e, posteriormente, a instalação do plugin no Ingress, visando eliminar configurações complexas realizadas em tempo de execução ([00:04:03](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.xvyyu8q01u29)). Aurelio Saraiva validou que essa abordagem permitirá a simplificação de configurações para aplicações que recebem apenas requisições de clientes internos ([00:05:36](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.eqdyrbcyxadb)).
  - **Padronização de Workflows**: Rafael Leonardo confirmou que enviará um resumo da reunião anterior e abordou a necessidade de centralizar os fluxos de trabalho (\*workflows\*) para Kotlin e outras tecnologias. Foi discutida a pendência de uma decisão arquitetural (ADR) sobre a padronização, visando impedir a sobrescrita arbitrária de \*branches\*, o que auxiliará na revisão de \*tags\* ([00:07:40](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.q5hv7oh75z88)). Aurelio Saraiva informou que a ADR já foi aprovada e está sendo implementada, com foco inicial em validar o padrão em ambientes de \*staging\* antes de bloquear as sobrescritas ([00:09:11](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.jge6m3bjbnjc)).
  - **Escopo da Automação e Notificação**: Aurelio Saraiva esclareceu que a padronização do \*workflow\* abrange tanto \*backend\* quanto \*frontend\*, mas que optaram por não incluir o time de dados neste momento devido à complexidade específica da área ([00:10:49](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.wgsffwwsrto2)). O plano consiste em criar validações no \*pull request analyzer\* para notificar os times sobre repositórios que estão fora do padrão, incentivando a adoção do novo modelo de forma colaborativa ([00:09:11](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.jge6m3bjbnjc)).
  - **Adoção do Ambiente de Preview**: Ana Lucia questionou sobre estratégias para incentivar o uso do ambiente de \*preview\* pelos times. Renato Zannon argumentou que a padronização dos fluxos facilitará esse processo, tornando-o intuitivo e acessível ([00:12:40](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.jakgneckt21t)). Aurelio Saraiva sugeriu cautela em forçar o uso deste ambiente antes que o plugin do Kong esteja plenamente funcional, para evitar frustração dos desenvolvedores com falhas técnicas ([00:13:57](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.pdyc9jk8a5ql)).
  - **Feedback e Programas Piloto**: Renato Zannon enfatizou a importância de rodar programas-piloto e coletar \*feedback\* real dos usuários, evitando desenhar soluções sem aderência às necessidades dos times ([00:16:02](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.jk70b8fbu3o4)). Rafael Leonardo citou como exemplo positivo recente o gerenciamento de mudanças com \*check\* regulatório realizado com Rodrigo, onde o desenho foi feito em conjunto, garantindo maior adesão ([00:17:24](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.f3au5bh7qi1)).
  - **Projeto HRTech e Desacoplamento**: Ana Lucia introduziu o projeto HRTech, uma iniciativa focada em soluções para Recursos Humanos, que operará como uma \*startup\* desacoplada da Creditas para permitir agilidade e testes rápidos de mercado ([00:18:55](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.ts2jniei1st3)). O objetivo é recriar produtos como a antecipação salarial sem as dependências atuais da Sociedade de Crédito Direto (SCD), utilizando inteligência artificial e uma estrutura enxuta ([00:21:51](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.o2wnie5xyz74)).
  - **Conformidade Regulatória (PAT/Voucher)**: Foi discutido que o progresso na frente da HRTech foi adiado devido a uma mudança regulatória urgente no Programa de Alimentação do Trabalhador (PAT) ([00:21:51](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.o2wnie5xyz74)). A regulação exige que o Vale Refeição (VR) seja alocado em um \*bucket\* específico chamado "voucher", o que demandou a reemissão dos cartões de benefícios da Creditas para evitar multas progressivas que começam em R$ 25.000,00 a partir de julho ([00:23:38](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.6r9cdcfa92ar)).
  - **Estratégia de Infraestrutura e Riscos da SCD**: Aurelio Saraiva e Ana Lucia debateram se produtos como a antecipação salarial precisam ser bancarizados pela SCD ou se podem ser tratados de forma mais flexível ([00:25:03](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.xpdmc4pkhfzz)). Existe a preocupação de como o projeto HRTech nascerá em termos de risco regulatório, e a necessidade de alinhar com as áreas de \*foundation\* e dados para garantir que a velocidade da nova frente não comprometa a segurança ou a conformidade ([00:23:38](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.6r9cdcfa92ar)) ([00:26:08](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.1fzu2sybtwca)).
  - **Nova Infraestrutura (AWS)**: Rafael Leonardo sugeriu a criação de uma nova conta na Amazon Web Services (AWS) para o projeto HRTech, visando manter o ambiente isolado, funcionando de forma rápida e experimental, com o potencial de reaproveitamento futuro dos dados. Ana Lucia ressaltou a importância de não criar uma superfície de ataque desnecessária com essa abordagem de "piratas" e planeja retomar este tópico na próxima semana ([00:27:29](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.hb8s1sugo2yw)).
  - **Próximos Passos e Agendamento**: Os participantes concordaram com a manutenção de \*checkpoints\* semanais para alinhar o progresso das tarefas. A próxima reunião foi agendada para a sexta-feira seguinte, com ajuste de horário para acomodar a agenda do grupo ([00:28:50](https://docs.google.com/document/d/1H5JIuUoCwmMKZX7pES0lI_Id0-y1Cd0MlBBShULr1E0/edit?ouid=108913238464406425154#heading=h.qmfip61uldn4)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8BrbPvzCZxixYt6iRXzjDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 10, 2026

## **Ambiente de testes - plano  - Transcrição**

### **00:00:17**

  

**Aurelio Saraiva:** E aí, Rafa,

**Rafael Leonardo:** Opa.

**Aurelio Saraiva:** tudo bom?

**Rafael Leonardo:** Bom, é você,

**Aurelio Saraiva:** Tudo ótimo. Semanda da limpeza, cara. Nossa,

**Rafael Leonardo:** p\*\*\*\*, eu vi, hein. Você tá se esforçando,

**Aurelio Saraiva:** não, eu tenho,

**Rafael Leonardo:** cara.

**Aurelio Saraiva:** ó, vou te falar quantas eu tenho aqui, tá? Para matar semana que vem, tá? Deixa eu ver aqui. Tem. Ops. Ah, tem mais 23 aplicações para matar na semana que vem, tá?

**Rafael Leonardo:** c\*\*\*\*\*\*. inclusive

**Aurelio Saraiva:** Eu desliguei, eu desliguei elas, né?

**Rafael Leonardo:** esse,

**Aurelio Saraiva:** Eu desliguei elas em Prod e aí na expectativa de alguém reclamar. Até agora nada.

**Rafael Leonardo:** cara. Inclusive, na semana passada, semana passada não, na quarta-feira, eh, a gente tava até com um olhar viciado nessa de incluir aplicação, que chegou um ticket pedindo pra gente excluir uma DLC de uma app, só que a galera escreveu meio torto o que queria, tipo, ah, excluir infra,

**Aurelio Saraiva:** DRC.

  
  

### **00:01:26**

  

**Rafael Leonardo:** é, queriam que a gente excluísse um redis, mano, dava pra pessoa excluir, mas enfim.

**Aurelio Saraiva:** Ah, eu vi aí. Aham.

**Rafael Leonardo:** E aí, tipo, p\*\*\*\*, a galera foi lim a inteira, velho.

**Aurelio Saraiva:** apagou a

**Rafael Leonardo:** Pois é.

**Aurelio Saraiva:** inteira

**Rafael Leonardo:** E aí isso causou um b, a gente voltou e tal, deu tudo certo no final, mas estamos levando a

**Aurelio Saraiva:** que geralmente você não vê, né,

**Rafael Leonardo:** sério.

**Aurelio Saraiva:** tipo um pedido é meio que automático, né, você vai ali e pede para remover a aplicação,

**Rafael Leonardo:** Visitas DLC de elite, cara.

**Aurelio Saraiva:** né?

**Rafael Leonardo:** É.

**Aurelio Saraiva:** Oi, Nalô. E aí,

**Ana Lucia:** E aí,

**Aurelio Saraiva:** Dan?

**Ana Lucia:** tudo bom? Como é que vocês estão?

**Aurelio Saraiva:** Bem, eu tô derretendo aqui,

**Ana Lucia:** Bem,

**Aurelio Saraiva:** mas tudo bem,

**Renato Zannon:** Tá quanto

**Aurelio Saraiva:** cara. Agora,

**Renato Zannon:** aí,

**Aurelio Saraiva:** agora tá de boa, tá uns 32, 33º à noite,

**Ana Lucia:** a fala tá de boa agora.

  
  

### **00:02:17**

  

**Aurelio Saraiva:** talvez.

**Ana Lucia:** Tá uns 41.

**Aurelio Saraiva:** Não, mas assim,

**Renato Zannon:** né?

**Aurelio Saraiva:** essa semana bateu 39 na média, tá? na média de Valência e alguns pontos da cidade assim no local, no termô muito local ali deve ter batido nos 45.

**Renato Zannon:** Meu

**Aurelio Saraiva:** Não, gente,

**Renato Zannon:** Deus.

**Aurelio Saraiva:** tá tá batendo pau a pau aqui com Dubai. Assim, a única, assim, a diferença é que pelo menos Dubai tá preparado pro calor, né? Valência não, né?

**Rafael Leonardo:** Tem isso

**Aurelio Saraiva:** Não.

**Rafael Leonardo:** aí.

**Ana Lucia:** Dubai até na rua tem acontecada,

**Aurelio Saraiva:** E meu arco cidade deu problema, gente.

**Ana Lucia:** né?

**Aurelio Saraiva:** Não, meu arcoado deu problema essa semana,

**Ana Lucia:** É.

**Aurelio Saraiva:** para vocês ter uma ideia. Tô sem arcoinado aqui em casa.

**Ana Lucia:** Putz. E aí é aquela hora, né? Todo mundo tá usando o ar condicionado,

**Rafael Leonardo:** Так.

**Ana Lucia:** todo mundo sente e aí todo mundo chama o técnico. Aí o técnico demora para vir e te cobra um rim, né,

  
  

### **00:03:07**

  

**Aurelio Saraiva:** Ah,

**Ana Lucia:** para resolver.

**Aurelio Saraiva:** eu falei com o proprietário, né? Mas assim, mas foi difícil de achar alguém porque olha, eh, ele falou, é a pior época para quebrar o arcostado é agora.

**Ana Lucia:** É isso.

**Renato Zannon:** É justamente quando você mais usa, inclusive, né? Onde vai ter mais chance de quebrar.

**Aurelio Saraiva:** É, mas ele ele tá funcionando. Eu acho que ele tá faltando gás. Só tá ventilando o ar

**Renato Zannon:** É, só tava lembrando aqui,

**Aurelio Saraiva:** quente.

**Renato Zannon:** tava até consultando para confirmar qual cidade que era em Leipzig, na Alemanha, chegou a derreter asfalto e o asfalto entrou no trio do bondinho,

**Rafael Leonardo:** Так.

**Aurelio Saraiva:** Eu vi.

**Renato Zannon:** interrompeu o bondinho. M.

**Aurelio Saraiva:** Sim, eu vi

**Ana Lucia:** O mundo tá acabando, gente.

**Aurelio Saraiva:** esse

**Ana Lucia:** Nós viramos os nossos avós, né? que assim para nós o mundo tá acabando, mas é isso, o mundo tá acabando.

**Aurelio Saraiva:** só Europa, tá gente?

**Ana Lucia:** Ai boa, gente. Eh, marquei esse papo rápido.

  
  

### **00:04:03**

  

**Ana Lucia:** Eu não sei se a gente lembra da última conversa que a gente tinha um checkpoint, só pra gente ver. Estamos no caminho. Alguém tá precisando de alguma ajuda? Só pra gente não perder o timing da discussão mesmo.

**Renato Zannon:** Boa. Eh, eu posso dar um status de coisas não relacionadas, mas que acabaram me forçando a olhar para coisas relacionados, eh, que é a gente, enfim, pós incidente e tal, a gente fez uma série de melhorias lá no nível do Cong, né, colocando mais restrições eh para alguns ends. Isso tem gerado, gerou indiretamente dor de cabeça, eh, que é tem algumas automações no Mate que tavam indiretamente dependendo de algumas vulnerabilidades para funcionar e quebraram. Eh, e aí, enfim, tô recebendo bastante pressão para correr isso agora. Então, estou basicamente achando um meio alternativo de autenticação pro make, desenvolvendo isso para que a gente não precise fazer do jeito gambiarroso que a gente fez até hoje. Eh, e aí por conta disso estou tendo que mexer no plugin. E aí, por conta disso, logo em seguida que eu resolver esse incidente, vou olhar pra questão de instalar o plugin no Ingress também. Então, de certa forma, é um desvio do que a gente tinha conversado, mas já vai ajudar a voltar para esse tema logo em

  
  

### **00:05:36**

  

**Aurelio Saraiva:** Ô Zão, eh,

**Renato Zannon:** seguida.

**Aurelio Saraiva:** deixa eu perguntar aqui. A hora que a gente instalar o plugin no Ingrid lá, né? Eh, a gente pode matar as configurações no Cong para o uso de aplicações internet, tipo,

**Renato Zannon:** Desde que você altere os clientes delas.

**Aurelio Saraiva:** não,

**Renato Zannon:** Sim.

**Aurelio Saraiva:** isso não, isso sim, sim. Não, você se alterar o cliente, porque assim, hoje para poder usar autenticação eu ten que passar ter quear no cong, né?

**Renato Zannon:** Uhum.

**Aurelio Saraiva:** E aí mesmo que eu tô usando só o internal client, ou seja,

**Renato Zannon:** Sim,

**Aurelio Saraiva:** a gente poderia resolver isso aí, né?

**Renato Zannon:** sim, poderia.

**Aurelio Saraiva:** Ah, boa.

**Renato Zannon:** Eh, o asterisco é é principalmente aplicações que recebem request que não sejam só de internal client, né? Aí é mais complexo porque aí mesmo que seja for para consultant eh, por exemplo, eu não tô considerando que a gente vai jogar eh uma aquela configuração de autorização do plugin do do nível do inverse também, porque eu queria matar aquela aquele nível de configuração ali, queria jogar para um modelo mais voltado para painel, porque a gente configura em runtime, né?

  
  

### **00:06:43**

  

**Renato Zannon:** Não ficar com aqueles enormes lá.

**Aurelio Saraiva:** Aham. Não,

**Renato Zannon:** Eh, não acho que vai fazer sentido fazer aquilo,

**Aurelio Saraiva:** tranquilo,

**Renato Zannon:** então para consultant a gente acho que não vai funcionar. Mas falando de aplicação que só recebe request de internal client,

**Aurelio Saraiva:** tá? Não é porque aí a gente lembra aquela aquela ideia que a gente comentou uma vez que,

**Renato Zannon:** sim.

**Aurelio Saraiva:** cara, falta todo mundo usar o internal clients, sabe? E deixa o Cong para só o que é exposto, né? Ou seja, só consultor, affilate, coisas assim, né? Se for preciso,

**Renato Zannon:** Mhm.

**Aurelio Saraiva:** porque a gente separa o que que precisa de acesso público, acesso, digamos assim, na web e o que que é uso interno, né? A gente poderia separar esses pontos,

**Renato Zannon:** Sim, perfeito.

**Aurelio Saraiva:** né?

**Renato Zannon:** É, e indiretamente isso ajuda pro user case do ambiente de teste também.

**Aurelio Saraiva:** Sim.

**Ana Lucia:** Aí, Rafa, eu se não me falha minha memória, ela anda falhando. Embora minha memória costuma ser boa, mas idade tá batendo.

  
  

### **00:07:40**

  

**Ana Lucia:** Acho que a gente tinha combinado que você ia ficar com um ponto focal para listar as coisas que a gente tinha que passar e entender um pouco. Não sei se você tem alguma coisa, se não tiver tudo bem. Mas além do ponto do Anon, tem mais alguma coisa aqui que a gente precisa de ajuda ou discutir nesse grupo?

**Rafael Leonardo:** Ah, tem duas, na verdade tem três. Eh, a primeira delas é que eu tô com uma sessão que eu não retomei no cloud para poder mandar o resumo dessa reunião, eh, da passada, na verdade, do dia primeiro. Então, saindo daqui, eu resumo essa sessão revisado. É o segundo é, putz, a gente tem uma uma ADR em aberta pelo Aurélio sobre a padronização dos workflows para Cotlin, que a gente tinha comentado que era complementar a necessidade de ter uma DR so uma DR não, mas sobre ter um workflow centralizado fazer deploy do cliditas, usando clitas na verdade porque uma das origens pro problema é o fato da galera poder eh passar no mid branch arbitrariamente. E aí, enfim, a necessidade de ter um workflow centralizado para poder controlar isso é algo que a gente pretendia puxar na sequência e não tinha correlação com a apesar de ter relação, não era impedida pela DR que o Aurélio tava puxando. Eu não comecei a avançar com isso ainda.

  
  

### **00:09:11**

  

**Rafael Leonardo:** que aí, enfim, vale alguns puxões de orelha, mas acho que enfim, essencialmente esse é um ponto que tinha ficado do lado de foundation pra gente evoluir.

**Renato Zannon:** um pouco top comentar que esse workf centralizado ajudaria no ponto recente que a gente teve, né, de tag de revisão também. Isso teria, facilitaria para ser um lugar só para corrigir.

**Aurelio Saraiva:** Bom, eh, a 10 já tá finalizada, já foi emergeada, tá? com a definição, a gente já tem um um workflow eh centralizado, funcional, funcional já em alguns repositórios, tá? Porque que falta agora paraas próximas etapas, tá? Eh, acho que tem que eh só revisar o workflow, garantir que algumas coisas da da de premissa da ADR estão sendo atendidas, tá? Ainda no mesmo modelo que a gente ainda tá tá permitindo sobreescrever branch. Eh, usando a brin o ambiente de stage, tá, no primeiro momento, porque não conseguimos bloquear isso aí ainda, mas mantendo centralizado. Eh, e criar as validações no por request analyzer, tá? paraa gente fazer o enforcement de primeiro notificar as pessoas, né, que os repositórios estão fora do padrão e aí começar a fazer um trabalho aí de de incentivar os times a alterar os projetos para pro novo workflow, né?

  
  

### **00:10:49**

  

**Aurelio Saraiva:** Então tá pendente nessa nessas etapas aí, tá? Eu devo pegar essa parte de resolver a automação na semana que vem, tá? Eh, e aí a gente já pode começar a ver as primeiras validações já ocorrendo já no nos próximos projetos já, tá? A validação é para Cotlin e Frontend, tá? Não só para Cotlin, tá?

**Ana Lucia:** Galera da Me vai ficar chateada com a gente. A gente sempre lança os negócios para Cle,

**Renato Zannon:** Ah,

**Ana Lucia:** mas eles agora tão meio a meio lá.

**Renato Zannon:** mas aí

**Aurelio Saraiva:** É, mas é,

**Ana Lucia:** Tão usando umas coisas em

**Aurelio Saraiva:** mas mas vai funcionar, mas assim, mas a regra vai valer igual para eles, tá?

**Ana Lucia:** Cotlin.

**Aurelio Saraiva:** Vai valer igual para eles por sim, por mais que é, eu falei aí, né? Mas é um bom ponto, tá? Eh, não existe nada que impeça a gente de colocar o net aí também, tá?

**Ana Lucia:** Você quis dizer backend front end.

**Aurelio Saraiva:** É, é que tem coisas de backend que talvez não faça tão sentido a gente definir ali,

**Ana Lucia:** Угуm.

**Aurelio Saraiva:** mas é, mas faz sentido, sabe?

  
  

### **00:11:52**

  

**Aurelio Saraiva:** É backend e frontend no geral.

**Renato Zannon:** De todo jeito, a parte do Ceditas não deveria é diferente, que aí entra no ponto de da gente separar os

**Aurelio Saraiva:** Sim. É,

**Renato Zannon:** workshops.

**Aurelio Saraiva:** é que eu não queria botar backend porque entra num algumas questões de dados, tá?

**Renato Zannon:** Sim, sim,

**Ana Lucia:** Ah,

**Aurelio Saraiva:** Que dados tem um monte de ba ali e eu não tô querendo mexer no workflow de de dados.

**Ana Lucia:** tá.

**Renato Zannon:** sim.

**Aurelio Saraiva:** Dados ainda vai continuar inconsistente ali, mas eu acho que não é o nosso gargalo hoje, né?

**Ana Lucia:** Uhum.

**Renato Zannon:** Não, esperando o eventual

**Ana Lucia:** É, na hora que a gente tira uma camada,

**Renato Zannon:** incidente.

**Ana Lucia:** outro surge. Por isso que a gente sempre tem trabalho, gente.

**Aurelio Saraiva:** É,

**Ana Lucia:** É assim

**Aurelio Saraiva:** mas ali tá, mas ali pelo menos tá mais organizado.

**Ana Lucia:** mesmo.

**Aurelio Saraiva:** O time de dados tem um workflow centralizado que tá em 100% dos projetos, tá? Então é mais fácil da gente substituir e ajustar o workflow se parar

**Renato Zannon:** Sim. Uhum.

**Ana Lucia:** Então,

**Aurelio Saraiva:** depois.

  
  

### **00:12:40**

  

**Renato Zannon:** Dá para fazer uma workflow section lá.

**Ana Lucia:** o que a gente tinha de ação? Eh, a gente tinha de ação, eh, a padronização, né, do workflow que o Aurélio tá encabeçando. Aí a gente tinha uma dependência que o Zan não foi empurrado a adiantar um pouco, né, por causa do pessoal aí que é a questão da autenticação. Autenticação ou autorização?

**Renato Zannon:** Eh, ambos.

**Ana Lucia:** os dois prificação e autorização.

**Renato Zannon:** É, ambos, ambos.

**Ana Lucia:** E aí quando a gente passa pela lista, eu confesso que eu não tenho de cabeça tudo que a gente tinha. O o que a gente tava falando no final é que a gente ia fazer todos esses pontos também com o objetivo da galera usar mais o ambiente de preview, certo? Que eu imagino, pelo que eu já joguei por aí com os times, tá? que a maior parte não sabe se é de comer.

**Renato Zannon:** esse esse ponto de padronizar o workflow ajuda nisso, porque aí fazendo dessa forma, a galera não precisa nem saber como faz, dependendo da forma que a gente colocar no workflow, eh, já coloca automático ou então fala: "Gente, vocês mandam um comentário XPTO que vai pro vai pro preview, enfim, dá para deixar um negócio mais padronizado, que aí você viu em um projeto e você sabe nos outros como é que funciona.

  
  

### **00:13:57**

  

**Rafael Leonardo:** É, esse é o tipo de coisa que essencialmente,

**Renato Zannon:** M.

**Rafael Leonardo:** putz, as pessoas não precisam, mas poderiam conhecer Ander the Rood, mas se tiver documentado no Dev Experience, vira a trilha de umbing pra gente, porque eh o problema do preview é que quem tem mais de 4 anos de de creditas já usava e sabe o que é, mas quem entrou depois, tipo, p\*\*\*\*, isso não tá nobording, isso não tá em lugar nenhum, é, enfim, é de comer, é, essa relação meio que não me espanta. Oh.

**Aurelio Saraiva:** Tá? Eh, eu só não sei se eu faria algum incentivo nesse momento pra gente do ambiente de preview, tá? Enquanto a gente não tiver o plugin do cong, tá? Porque eu acho que senão a gente perde perde de força aí,

**Rafael Leonardo:** Exatamente. Right. Yeah.

**Aurelio Saraiva:** tá? Porque o pessoal vai tentar usar e não vai conseguir usar. Aí cai naquele negócio, ah, nunca funciona. Por que que eu vou me esforçar para usar?

**Ana Lucia:** É, não, não tô falando pra galera usar. Eu já tô soltando para algumas pessoas,

**Aurelio Saraiva:** Uhum.

  
  

### **00:14:53**

  

**Ana Lucia:** assim, bem especificamente, até para pegar um pouco de sentimentos e sensações.

**Aurelio Saraiva:** Uhum.

**Ana Lucia:** Ah, estamos conversando sobre a possibilidade de usar. Eu tô falando até usar mais,

**Aurelio Saraiva:** Угуm.

**Ana Lucia:** né? Usar mais ambiente de preview. Não tô nem falando que a gente não usa. E aí para coletar aí tem uma galera que eu tô vendo assim que concorda comigo para dizer que sabe do que tá falando, mas não tem a menor ideia. Tem gente que concorda porque concorda, mas não é forçando ou incentivando de alguma forma que eles façam, mas é para ir coletando mesmo, porque a minha preocupação é aquela que eu mencionei para vocês, eu acho que tem toda essa preparação de foundation e o Aurélio ajudando ali e etc, mas depois tem uma questão de chamar a galera e ensinar como é que usa, né, que a gente vai ter que passar por isso. E aí um dos meus times entra aqui de teste, né? Acho que vale a gente pegar um time de teste, entender o que que tá rodando bem, o que que galera tem dúvida para depois massificar, né? M.

**Renato Zannon:** Perfeito. Sim, concordo. Até para ajustar o workflow, né?

  
  

### **00:16:02**

  

**Renato Zannon:** Eventualmente a gente pode eh no passado a gente tentou fazer esse esse tipo de workflow dentro de foundation, só que foi completamente da cabeça da galera, assim, não teve nenhum ciclo de feedback e aí não foi adotado. Então acho que tenho isso também de tipo não só sair desenhando e falar usem, mas sim ter, sei lá, um processinho de piloto, enfim, ah, p\*\*\* me disse tava intuitivo, enfim.

**Rafael Leonardo:** Eh, ainda assim tem um Q aqui que é, Concordo contigo, Tatanão. Acho que, cara, a gente é muito bom e faz as paradas da nossa cabeça e muito ruim em fazer coisas que de fato eh a gente é muito bom em fazer coisas da nossa cabeça e muito bom em fazer coisas que não tão aderentes à necessidade do usuário. Eh, e muito bom em ignorar que aquilo não tá tendo adesão porque não resolve a dor da galera e tal. Eh, de certa forma, porque a gente tinha um incentivo para que a gente fosse eh convivesse com a galera que é a gente não enforçava o uso de certa forma. É, a gente tá falando de fazer algo diferente com request analyzer agora, então se o contrato tiver péssimo e a galera não tiver conseguindo usar, a gente vai ser forçado a mudar porque, enfim, eh, trava o bloqueio impede o fluxo de trabalho.

  
  

### **00:17:24**

  

**Rafael Leonardo:** Eh, e aí, enfim, até até ia comentar um exemplo positivo de piloto e de certa forma foi por isso que eu não consegui olhar para esse tópico nos últimos dias, é o lance de gestão de mudanças com cheque regulatório. Enfim, hoje eh paralelo a gente teve um checkpoint com Rodrigo e, putz, aparentemente funcionou bem. Eh, já nessa dinâmica, eh, do fala que eu discuto, né? Aí, enfim, a gente não desenha da nossa cabeça, mas eh define em conjunto A, e ralta.

**Renato Zannon:** É, eu concordo. Eh, em parte o problema é que o feedback não vinha porque ninguém usava, né? Agora a galera vai usar aqui ainda

**Ana Lucia:** Ah, mas vamos. Isso aí a gente resolve fácil. Esse problema é fácil de resolver, gente. Eh, boa. Aí o lance da gestão de mudança, o que eu tava falando pro Rodrigo, é que tem dia que a gente pegou um repositório, né, para fazer o teste e tal, e tem vários. E aí eu sinalizei só, acho que o Aurélio tava na reunião semanal que eu tenho com meu time que eu levantei, falei: "Mas tem um ponto que eu sempre esqueço também e eu lembrei que antecipio o cartão de benefícios rodam na SCD". Então tudo que a gente fala que tem de regulatório nessa infra ou nesse

  
  

### **00:18:55**

  

**Ana Lucia:** ambiente como um todo, a gente não pode esquecer desses produtos, né? E aí eu falei pro Zaka e se alinhando com Rodrigo primeiro, obviamente o foco é todos os repositórios que a gente tem referente à parte de banking da nossa SCD mesmo como bancarizadora ali, que tem a parte do banquinho e tudo mais. Eh, payment, como é que é? no não sei o que payments. É, eles são bem criativos com o nome das aplicações. E depois a gente vai ter que encaixar o anteco, o cartão de benefícios também nesse nessa gestão de mudança. Não que o Ben tenha perguntado, a gente fica aqui, ó. Faz de conta que a gente realmente só esqueceu. Mas se eles baterem depois em algum momento aqui, não, nesses aqui também tá lá. Apesar de que, só aproveitando o fórum, a gente vai retomar um tema que eu abri uma trades atrás com vocês, o Thiago também, a Fá, para falar de HTEC. Aí vou só aproveitar que estamos aqui para falar sobre isso, tá? Harttec, direcionamento que a gente tem do Sérgio, da Júlia. Entendam que é uma startup, tá? e que vai rodar o máximo possível desacoplado da acreditas. Por que que o máximo possível?

  
  

### **00:20:19**

  

**Ana Lucia:** De repente tem alguma coisa que usar alguma coisa da Acreditas realmente vai acelerar esta frente. Pô, faz sentido. Mas o objetivo lá é a gente construir coisas rápido, testar mercado, ver se faz sentido, não faz. Então é uma frente para soluções para RHs por Artec, tá? Eh, a ideia é ser disruptivo, aquele discurso todo, né? Ei, e ponta a ponta do negócio até o deploy e tudo mais, com interações super rápidas. A Luía, que é a pessoa de negócio, já modelou site.

**Aurelio Saraiva:** M.

**Ana Lucia:** aplicativo, protótipo navegável, eh, usando IA e etc. E tá assim, quero colocar isso no ar, preciso de ajuda para colocar isso no ar. Então, quando esse tema veio meses atrás, eu também já tinha conversado com o Ricardo sobre isso. Falei: "Ricardo, olha ali pode acontecer tanta loucura que eu segregaria até a infra, porque assim, o risco tá separado, não misturaria muitas coisas, porque no final o objetivo são essas soluções prhs. Eh, o primeiro produto grande vai ser tipo um antecipo. Por que tipo? Porque é recriar o produto de antecipação salarial, eh, tirar da dependência da scd, criar como se fosse um produto fintec, com outra roupagem, com outro nome pro mercado, etc.

  
  

### **00:21:51**

  

**Ana Lucia:** Mas também tem produtinhos menores que são integrações com alguns fornecedores que vendem alguma coisa de solução de saúde, bem-estar pr RH e etc. Então, pelo menos a gente deve ter um site B2B e tipo seu RH entra aqui nesse site da Acreditas e contrata o que precisa. A gente tá falando de aplicativo que também circula, não é que tá definido, tá? Mas circula a opção de ser um appartado, não ser o app da Creditas, tá? E etc e tal. Eh, tem uma ferramenta para RHs, porque o RH tem que controlar os produtos, configuração put. E a ideia é fazer tudo isso super com IA, super rápido, poucos head counts, disruptivo e a intenção é criar uma base de leads pro pros produtos de empréstimo, né? Até alguém fez uma analogia em alguma reunião que eu tava que é tipo na época a gente trabalhava como bem fácil, que a gente capturava lead, mas a gente mandava para alguém. Earttec é como se fosse o bem que fácil do passado, tá capturando lead e no futuro manda esse lead para alguém, para um empréstimo, creditas, alguma coisa assim. Eh, e a gente só não tinha avançado muito nesse tema porque o atual cartão de benefícios a gente teve que fazer muitos ajustes. A gente ainda tá terminando porque rolou uma nova rolou uma nova regulação, vocês entenderam do PAT que a gente precisa usar o a parte de VR tem que ser um bucket específico chamado voucher, né?

  
  

### **00:23:38**

  

**Ana Lucia:** E a gente tá tendo que reemitir todos os cartões da Creditas de benefício. E não é só reemitir, a gente tem que mudar integrações com a orbital, a gente tem coisas com a master. Ah, então isso passou na frente porque é regulatório, porque a partir agora de julho a gente paga multa por não estar compliência com isso. né? E a multa ela é uma escada. Primeiro mês 25.000, depois 50 lá e vai embora. Eh, e aí a gente agora que começou a avançar nessa frente, tá começando a ver a luz no fim do túnel, a gente vai voltar para essas discussões de ITEC, tá? E aí, que quem que é o manager ali? E aí eu já falei para ele que a gente precisa estar alinhado com foundation, com data, eh com várias áreas sobre essa frente e como a gente vai fazer essas coisas acontecerem na velocidade de uma startup e etc, early stage, né, e etc e tudo mais, sem comprometer o que a gente tem na Creditas, mas também sem perder esse vínculo, porque lá na frente, a ideia é que lá na frente isso vire que sim, alguma coisa mais estruturada em cima das plataformas do que a gente tem. Então é como é que a gente faz de uma forma que a gente também pavimenta um caminho para lá na frente essas coisas se somarem, sabe?

  
  

### **00:25:03**

  

**Ana Lucia:** M.

**Aurelio Saraiva:** Ô, Don, eh, eu não sei se eu me perdi aqui, mas eh qual que é a relação da antecipo com ASD? Porque para mim antecipo é uma é uma originação igual uma auto fim.

**Ana Lucia:** Eu

**Aurelio Saraiva:** Eu tô originando pela SCD e bancarizando ali. Depois eu eu faço uma sessão desse contrato e mando paraa frente. Para mim dá igual.

**Ana Lucia:** vou falar a verdade, não sei por que foi feito assim no passado. Certo.

**Aurelio Saraiva:** Não, não.

**Ana Lucia:** A questão

**Aurelio Saraiva:** Mas é uma DEC é a mesma coisa que pulsou para alto para alto hoje antecipou. Não tem vínculo direto com o SD,

**Ana Lucia:** é,

**Aurelio Saraiva:** não precisa ser regulado. Não é um produtor regulado da SCD.

**Ana Lucia:** eu não sei o que eu falei pro pro pessoal de negócio, eu falei aí não é comigo, é é jurídico, é sei lá, a gente tem que ter essa conversa sobre juridicamente como a gente pode operar o produto, porque aí na hora que a gente tiver fazendo o produto novo, a gente faz ele pela fintec de uma forma mais flexível. Vai, tem que entender se parte do desembolso.

  
  

### **00:26:08**

  

**Ana Lucia:** A gente bancariza aqui, bancariza com outra empresa. O Sérgio até cogitou nem bancarizar na SCD. Ele não queria nem usar esse CD para bancarizar um

**Aurelio Saraiva:** É, eu lembro da conversa.

**Ana Lucia:** tecido.

**Aurelio Saraiva:** Mas eu para mim não entendi porque que o TCIP seria regulado e o Autoet não, porque para mim é o o fluxo de de contratação, desembolso sessão é exatamente igual, não muda

**Ana Lucia:** É, também não sei,

**Aurelio Saraiva:** nada.

**Ana Lucia:** mas a gente tem que pensar em algumas coisas, né? Hoje a gente tá fazendo várias validações na fintec, começou a usar person e tem um monte de política e etc, justamente por causa do não só por causa disso, mas também por causa do risco da SCD, né? Tem muita coisa ali que a gente dava um sambar love, né, na nas auditorias do Bassen e tal. Eh, a gente tem que entender entender como é que esse produto tá disposto a nascer. Se ele for nascer com muito risco, talvez a SCD não seja uma opção mesmo, mesmo que seja só na etapa de bancarização da do desembolso ali. Mas conversas que ainda vão rolar, tá? Eu só tá dando esse spoiler, aproveitando que sobrou um tempinho nosso aqui para vocês saberem que isso tá circulando e que algum momento pode pingar em algum de vocês esse tema para vocês não serem pegos de surpresa.

  
  

### **00:27:29**

  

**Aurelio Saraiva:** Ô Zalon, já cria aí uma nova WS chamada Piratas 2

**Rafael Leonardo:** Pô, se for,

**Aurelio Saraiva:** V2.

**Rafael Leonardo:** é, se for para resolver igual bem que fácil, tá fácil,

**Ana Lucia:** Inclusive você falou o o a

**Rafael Leonardo:** cara.

**Ana Lucia:** palavra somos piratas. O que eu mais ouvi nessa frente de do Big Boss é somos piratas. Eu assim,

**Renato Zannon:** Chamo o Léo André

**Ana Lucia:** meu Deus.

**Rafael Leonardo:** É,

**Renato Zannon:** lá.

**Rafael Leonardo:** é isso, cara. De verdade, assim, para mim, tipo, ai, como é que a gente resolve infraestrutura e tal? Eh, elhas bem fácil. Eh, uma nova WS, uma conta única, né, gente? Vai pro filhão. Eh, ou enfim, dependendo do apetite e framework que a gente pretende usar, cara, Versel e Claud Flar, eh, Workers e Versel e Vai Filhão, assim, acho que eh e Deira Bricks, né, dado que, enfim, agora pode, a gente tá com esse apetite, eh, pelo menos Day Warusing já nasce algo que a gente vai conseguir reaproveitar no futuro. É infraestrutura. É mais fácil jogar no chão e subir de novo depois.

**Ana Lucia:** É só tô trazendo porque mesmo antes do incidente, porque essa conversa dia do incidente, na hora que começamos a falar somos piratas, vamos fazer umas coisas assim, ó, disruptiva, pá.

  
  

### **00:28:50**

  

**Ana Lucia:** Falei: "Meu Deus, ataque." A gente vai criar um negócio com uma superfície de ataque gigantesca porque ninguém sabe o que tá fazendo. Vai ficar beleza, infraeparada, né? Coisas separadas que conversas, pelo amor de Deus. Eh, mas é isso. Eh, tem, eu tenho, eu abri um canal sobre isso no passado. Semana que vem eu dou um ping, só para lembrar, gente, ó, estamos voltando nesse tema, tá bom? Daí desse tema aqui, como é que vocês acham que faz sentido a gente seguir? Quando que a gente pode ter um followup aí, Léo? Não sei se é Léo, é fogo, é Rafa Léo, mas eu vou chamar de Léo. Rafa Léo, quando você acha que o seu Cloud aí ele volta a processar pra gente ter a lista e e as nossas previsões de conclusão?

**Aurelio Saraiva:** O

**Rafael Leonardo:** Eh, bom, eu gosto da ideia de checkpoints semanais, porque da segunda eu programo a semana,

**Aurelio Saraiva:** sea,

**Rafael Leonardo:** água bate na bunda e falo: "Opa, deixa eu correr aqui". Então, e assim, honestamente, pro tamanho do escopo do problema que a gente pretendia resolver. Acho que dá para chegar no final da semana que vem e com uma implementação razoavelmente avançada de um workflow centralizado de creditos.

  
  

### **00:30:12**

  

**Rafael Leonardo:** Então, eh, até pra gente não perder o tracking, acho que as duas coisas mais relevantes nesse momento são refactor que estão comigo e o refactor que tá com anon por mim a gente poderia ter um checkp na semana que vem. por vocês. Não,

**Renato Zannon:** também funciona. Provavelmente não vai ter finalizado ainda,

**Rafael Leonardo:** boas.

**Renato Zannon:** mas a gente dá um status.

**Rafael Leonardo:** É, pelo menos um putz. Tá quase usável. Olha, demo aqui. A gente deve

**Renato Zannon:** Sim,

**Ana Lucia:** Aurélio, esse horário para você tá ruim,

**Renato Zannon:** sim.

**Ana Lucia:** prefere mais cedo?

**Aurelio Saraiva:** Se você puder colocar meia hora mais cedo para mim melhor.

**Ana Lucia:** Tá bom. Eu vou caçar aqui nossas agendas sexta que vem. Tentar puxar pelo menos meia horinha mais cedo para não ficar muito ruim aí pro horja

**Aurelio Saraiva:** das 6 às 8 da manhã.

**Ana Lucia:** sol aí que a gente tá vendo o sol que horas são aí

**Aurelio Saraiva:** 8:30,

**Ana Lucia:** orelho?

**Aurelio Saraiva:** mas o sol vai embora só 11 horas, tá?

**Renato Zannon:** Então tá mais só o que aqui que são 3 da tarde praticamente.

**Aurelio Saraiva:** É tipo isso,

**Rafael Leonardo:** Pois é.

**Ana Lucia:** Eu

**Rafael Leonardo:** M.

**Aurelio Saraiva:** ó. Mas é assim, mas eu tô tô livre aí do horário das 6 até às 8 da manhã, se vocês quiserem, tá?

**Renato Zannon:** Ah,

**Ana Lucia:** vou cuidar da minha vida das 6 às 8. Vou lá treinar,

**Renato Zannon:** ótimo.

**Ana Lucia:** entendeu? Fazer o pouco do treino que eu ainda faço cuidar da minha vida. quiser marcar comigo às 8, às 8 eu topo.

**Renato Zannon:** às 8 dele eu acho que não é às 8 que é 3 da manhã

**Ana Lucia:** Ah,

**Aurelio Saraiva:** As que vocês quiser, você quiser às

**Renato Zannon:** pra

**Aurelio Saraiva:** 8.

**Ana Lucia:** não é o seu 8 da manhã para mim não,

**Renato Zannon:** gente.

**Ana Lucia:** também eh preciso estar dormindo, será? Valeu, gente. Bom final de semana para vocês.

**Aurelio Saraiva:** Falou, gente.

**Ana Lucia:** Até semana que vem.

**Aurelio Saraiva:** Tá.

**Ana Lucia:** Beijo.

**Renato Zannon:** Galero.

**Ana Lucia:** Já, já.

**Renato Zannon:** Tchau. Tchau.

  
  

### **A transcrição foi encerrada após 00:31:51**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr