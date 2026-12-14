# ð Observações  

 jun. 1, 2026

## Nova arquitetura Consignado

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Maria Luíza Amado Servilhano](mailto:maria.servilhano@creditas.com)

Anexos [Nova arquitetura Consignado](https://calendar.google.com/calendar/event?eid=M2o4MGdiNHNzdDBxczk0bTBqODd1bDB1YmUgbWFyaWEuc2VydmlsaGFub0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1YTM8dtqwWd2I55sR9F1pi_haGqolxgKwZM83XLPE_b0/edit?usp=drive_web&tab=t.9tlmkfhjmpr9) 

  
  

### Resumo

Revisão da arquitetura Creditas com foco na padronização técnica e no planejamento da migração para 90%.  
  
**Adoção da nova arquitetura**  
A equipe alinhou a migração da arquitetura Creditas visando 90% de adesão. Componentes customizados no frontend serão padronizados para reduzir a complexidade técnica do produto.  
  
**Estratégia de interface técnica**  
Decidiu-se pela bifurcação da apresentação do frontend com backend padronizado na plataforma. Essa abordagem preserva jornadas específicas enquanto centraliza a lógica essencial no código-base.  
  
**Orquestração e planejamento futuro**  
O time adotará o orquestrador de fluxos para gerenciar jornadas flexíveis no quarto trimestre. A implementação tornará obsoleta grande parte das funções do BPL atual.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Carolina Gancev\] Compartilhar Planilha: Compartilhar a planilha com os roadmaps e entregas dos componentes core centralizados pela Tati Nogueira.
  - \[Maria Luíza Amado Servilhano\] Mapear Workflow: Mapear o workflow atual do produto no Miro utilizando o código como fonte da verdade e complementando com as regras de negócio.
  - \[Maria Luíza Amado Servilhano\] Reunir com PMs: Agendar conversas com os gerentes de produto de cada plataforma para alinhar os próximos passos e entender a viabilidade de integração.

  
  

### Detalhes

  - **Visão Geral da Nova Arquitetura e Adesão**: Maria Luíza Amado Servilhano solicitou um alinhamento sobre a adoção da nova arquitetura Creditas no produto consignado, visando aumentar a adesão para 90% até o final do ano. Aurelio Saraiva esclareceu que os 80% atuais são uma estimativa, mas confirmou que o produto já utiliza componentes de plataforma como fonte da verdade, apesar de ainda existirem pontos de customização.
  - **Componentes Não Aderentes na Interface**: Aurelio Saraiva identificou que, embora componentes como documentoscopia, biometria e contratos já sejam reutilizáveis, elementos como OTP, dados bancários, endereços e o cartão de proposta ainda estão codificados diretamente na interface do consignado ([00:02:19](https://docs.google.com/document/d/1YTM8dtqwWd2I55sR9F1pi_haGqolxgKwZM83XLPE_b0/edit?ouid=108913238464406425154#heading=h.b54lk0wfk1j5)).
  - **Simplificação e Benefícios da Normalização**: A estratégia de extrair esses códigos customizados para transformá-los em componentes de plataforma padronizados deve reduzir a complexidade técnica do consignado em cerca de 80%, deixando a responsabilidade de manutenção desses itens com os times específicos de plataforma ([00:04:49](https://docs.google.com/document/d/1YTM8dtqwWd2I55sR9F1pi_haGqolxgKwZM83XLPE_b0/edit?ouid=108913238464406425154#heading=h.j6tjll3u7aa5)).
  - **Documentação e Inventário de Componentes**: Carolina Gancev e Aurelio Saraiva discutiram a falta de uma lista centralizada imediata, mencionando a existência de um arquivo no Figma e de uma planilha de roadmap que Tati Nogueira está consolidando. Carolina se comprometeu a localizar esse material para auxiliar no planejamento ([00:06:01](https://docs.google.com/document/d/1YTM8dtqwWd2I55sR9F1pi_haGqolxgKwZM83XLPE_b0/edit?ouid=108913238464406425154#heading=h.iol34jmbf2db)).
  - **Diferenciação da Experiência do Usuário**: Carolina Gancev explicou que não é viável unificar totalmente a interface gráfica entre Auto, Home e Consignado, pois cada produto possui comportamentos de cliente, jornadas e regras de negócio distintas, como a dinâmica de escolha da proposta e o ticket médio ([00:07:52](https://docs.google.com/document/d/1YTM8dtqwWd2I55sR9F1pi_haGqolxgKwZM83XLPE_b0/edit?ouid=108913238464406425154#heading=h.6dtlpjgsu20p)).
  - **Padronização Técnica e Bifurcação do Frontend**: Aurelio Saraiva e Carolina Gancev concordaram em manter um backend padronizado baseado na plataforma, mas optaram por bifurcar a apresentação do frontend. Isso permitirá adaptar a interface conforme o produto, enquanto se mantém a lógica centralizada no mesmo código-base, à exceção de estruturas complexas como reestruturação ([00:11:27](https://docs.google.com/document/d/1YTM8dtqwWd2I55sR9F1pi_haGqolxgKwZM83XLPE_b0/edit?ouid=108913238464406425154#heading=h.fav0d07tzzwu)).
  - **Priorização do Roadmap**: Devido à necessidade de focar nas adaptações do produto de consignado para garantias até meados de julho, o time definiu que a migração completa para as novas plataformas deve ser priorizada para o quarto trimestre, mantendo o objetivo de finalizar o ano na nova arquitetura ([00:14:09](https://docs.google.com/document/d/1YTM8dtqwWd2I55sR9F1pi_haGqolxgKwZM83XLPE_b0/edit?ouid=108913238464406425154#heading=h.mymcvz5hvn1c)).
  - **Orquestração de Jornadas Flexíveis**: Maria Luíza Amado Servilhano questionou sobre a flexibilização da jornada, como a possibilidade de pular etapas como documentoscopia para certos públicos. Aurelio Saraiva explicou que essa inteligência de fluxo não cabe ao componente em si, mas sim ao orquestrador, que determinará os passos disponíveis com base em políticas definidas ([00:14:57](https://docs.google.com/document/d/1YTM8dtqwWd2I55sR9F1pi_haGqolxgKwZM83XLPE_b0/edit?ouid=108913238464406425154#heading=h.5nanefru74kk)).
  - **Propriedade e Integração do Orquestrador**: O time de orquestração, que já atende o produto Auto, será responsável pelo fluxo e pela governança da orquestração. Aurelio Saraiva ressaltou que o time de consignado precisará adaptar sua base para reagir aos eventos emitidos por esse orquestrador, como instruções para exibir ou ocultar etapas ([00:18:08](https://docs.google.com/document/d/1YTM8dtqwWd2I55sR9F1pi_haGqolxgKwZM83XLPE_b0/edit?ouid=108913238464406425154#heading=h.tawscfkexqbl)).
  - **Impacto no BPL**: Aurelio Saraiva observou que, com a implementação bem-sucedida da nova arquitetura e a migração para o orquestrador, a utilidade do BPL será reduzida drasticamente, com cerca de 90% das suas funções sendo absorvidas pelos componentes de plataforma ([00:21:11](https://docs.google.com/document/d/1YTM8dtqwWd2I55sR9F1pi_haGqolxgKwZM83XLPE_b0/edit?ouid=108913238464406425154#heading=h.1u9i3jfr6u8b)).
  - **Próximos Passos e Planejamento**: Para iniciar a migração, o time fará um mapeamento do workflow atual, utilizando o código como fonte da verdade e registrando-o visualmente no Miro. Esse desenho será fundamental para as discussões com os gerentes de produto (PMs) sobre o esforço técnico necessário, além da utilização da planilha de roadmap de Tati Nogueira para nortear as próximas reuniões ([00:22:02](https://docs.google.com/document/d/1YTM8dtqwWd2I55sR9F1pi_haGqolxgKwZM83XLPE_b0/edit?ouid=108913238464406425154#heading=h.6j1y6jhd1yhw)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=raT54FJNuFk6AmgZWEB7DxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 1 de jun. de 2026

## Nova arquitetura Consignado - Transcrição

### 00:00:00

   
**Maria Luíza Amado Servilhano:** essa conversa com você, porque a Nalu nos chamou ali umas duas semanas atrás falando sobre a nova arquitetura que tá sendo desenvolvida eh para auto e fazendo um comparativo com benefícios. O consignado ele já foi construído, acho que muito aderente ao que tava sendo planejado ali numa numa visão de futuro de arquitetura precreditas. E aí a gente tá 80% aderente, mas a gente tem a meta de até o final do ano elevar para 90% essa adesão à nova arquitetura. Mas eu confesso que eu não sei muito sobre o que que ela se trata, qual que é o objetivo, o que que tem de diferente. Então eu queria ver se você podia dar esse overview pra gente, até para nortear um pouco sobre como a gente pode conduzir aqui o os próximos passos no consignado. Então é mais uma ideia geral mesmo.  
**Aurelio Saraiva:** Não, legal. Eh, vamos lá, só pra gente,  
**Maria Luíza Amado Servilhano:** M.  
**Aurelio Saraiva:** né? Esses 80% é é difícil de dizer, tá? A gente basicamente chutou o número, tá?  
   
 

### 00:01:00

   
**Aurelio Saraiva:** Mas assim, eh, ela tá bem aderente, tá? Então, assim, ela tá bem aderente com muitas coisas que a gente definiu ali, né? Mas é é difícil a gente dizer, ah, chegamos a em 90%, é meio complicado, né? Eh, porque senão a gente estaria fazendo definição pela eh baseado em tipo um checklist de componentes, né? E teoricamente a gente usa todos, só não tá usando do da pelo caminho que foi definido como padrão ali, né, em tudo, né, que foi definido depois de consignado, tá? Eh, então vamos lá. Assim, no geral, tá consignado, ele usa tudo que eh todos os componentes de plataforma como fonte da verdade em si, tá? Ele usa Person, ele usa document, ele usa long, tá? Eh, então assim, ele usa todas essa essas camadas aqui, tá? E aí assim na interface do consignado de se a gente já criou algumas estruturas que são o que são o que define hoje a nova a nova componente de plataforma. Ou seja, a gente tem uma jornada, né, que ela é tecnicamente ela é uma casca, né, de componentes reutilizáveis, tá?  
   
 

### 00:02:19

   
**Aurelio Saraiva:** Então assim, ela foi foi desenhada eh praticamente dessa dessa forma desde o começo, né? Só que na época, pela pelo tempo, a gente conseguiu focar em dois em três componentes reutilizados, tá? A gente foi em documentoscopia, biometria e contrato, tá? são componentes que a gente simplesmente injeta lá dentro, passa com os parâmetros da da long, né, com da proposta e o componente automicamente se resolve tudo, ou seja, ele sabe fazer o upload, ele sabe dar erro, ele sabe fazer qualquer coisa. Então, quando o time precisa, o time de tr, né, precisa evoluir o componente, fazer qualquer coisa de alteração, eles fazem do lado deles. Isso automaticamente reflete no componente de consignado sem que consignado tenha que fazer praticamente nada, certo? Eh, então foi meio que desenhada assim. Então, a nova esteira também ela ela é baseada em vários componentes desse aí, tá? O que que não tá aderente nessa parte de interface? Eh, existem alguns componentes que a gente não fez por falta de tempo e por falta de uma visão clara se a gente deveria ou não deveria fazer um componente na época, tá? Eh, a gente tá falando de OTP, tá?  
   
 

### 00:03:31

   
**Aurelio Saraiva:** Então, o OTP hoje que tem dentro da interface, ele eh ele é customizado dentro da dentro da interface consignado, não significa que está totalmente eh eh diferente da estrutura nova, pelo contrário, né? O que a gente fez na nova arquitetura foi pegar a mesma coisa que foi feito em consignado e transformar ele no componente reutilizável, tá? Só que a gente fez replica o código, né? Ou seja, tem que voltar lá agora em consignado e deixar de utilizar o código customizado e usar o OTP, o componente, tá? A mesma coisa a gente tem para dados bancários, tá? dados bancários também é um componente que a gente recriou e e lá dentro de consignado é um código totalmente apartado também, né? Eh, eu acho que tem endereços endereço também é acho que é uma etapa e se eu não me engano essa etapa aí a gente endereço a gente não criou na nova arquitetura ainda, tá? Porque a gente não precisou, né? Mas provavelmente a gente deve transformar ele também num componente que vai ser utilizado, tá? E aí tem proposta também, que é outro cardzinho de proposta que tem lá na na interface do cliente, né? Eh, também tá codificado dentro do próprio componente de consignado, tá?  
   
 

### 00:04:49

   
**Aurelio Saraiva:** Então, quando a gente fala de tentar normalizar aí, a gente tá falando de extrair esses códigos, né, e utilizar os componentes de desse dessas estruturas Isso deve dar uma enxugada aí eh de complexidade para consignado. Eh, eu diria que pelo menos uns 80%, tá? Por quê? Tá? Porque o código vai ficar muito simples, porque quem quem responsável por esses por esse componente são times específicos. Time consignado vai ficar responsável em fazer eh em conectar ele, tá? Então esse que eu acho que tá o maior desafio hoje nesses componentes aí. Cara, tem outras coisas aqui, mas aí eu queria ouvir de vocês nessa parte antes do seguir pro próximo.  
**Maria Luíza Amado Servilhano:** Não, tá, eu acho que deu para entender. Então, vocês desenvolveram etapas que já são etapas que a estira do consignado tem, mas agora elas vão ficar desacopladas do produto e sim dentro de um contexto de plataforma. Então, a gente só precisa tirar aqui da de dentro de benefícios essas etapas uma a uma pra gente finalmente começar a fazer o papel de orquestrador, né, que isso eu sei que era, não sei se orquestrador é a melhor palavra, mas enfim, de alguma forma orquestrar o fluxo, não comandar as plataformas.  
   
 

### 00:06:01

   
**Aurelio Saraiva:** Угу.  
**Maria Luíza Amado Servilhano:** Eh, tem alguma documentação sobre o que já tá pronto desses componentes? O que não tiver a ideia é a gente fazer o Inner Sourcing para desenvolver ou vai ter algum time que tá desenvolvendo o o que falta?  
**Aurelio Saraiva:** Uhum.  
**Maria Luíza Amado Servilhano:** Como que vai funcionar isso?  
**Aurelio Saraiva:** Eh, acho que a Carol tem a lista dos componentes aí, né?  
**Maria Luíza Amado Servilhano:** Ah, tem.  
**Aurelio Saraiva:** Mas e ah tem o Figma,  
**Carolina Gancev:** Não sei se eu tenho uma lista pronta. Eh, eu tava até procurando.  
**Aurelio Saraiva:** né? Tem o Figma só,  
**Carolina Gancev:** É, a gente tem um Figma com todos os componentes que a gente tá construindo.  
**Maria Luíza Amado Servilhano:** Ah,  
**Aurelio Saraiva:** né?  
**Carolina Gancev:** Foi um, tô construindo em conjunto aqui com Aurélio para dar uma visibilidade mais tangível. Eu tô procurando aqui no Slack porque a Tati Nogueira ela, eu não sei se é a mesma coisa, tá?  
**Aurelio Saraiva:** Угуm.  
**Carolina Gancev:** Mas eu vi um post dela pedindo pro pessoal, do pessoal de core components, atualizar numa planilha única o roadmap e as entregas das dos componentes.  
   
 

### 00:06:59

   
**Carolina Gancev:** Talvez ali a gente tenha uma A Tati, pelo que eu tô entendendo, a Tati, ela tá tentando consolidar essa visão que você pediu, Malu. Tá, então, quais são os componentes? Que que tá pronto?  
**Aurelio Saraiva:** Eu  
**Carolina Gancev:** O que que a gente pode reaproveitar? Eu vou caçar porque eu perdi ele aqui no buraco negro do meu snack. Eu vou caçar e eu compartilho com você.  
**Maria Luíza Amado Servilhano:** อ  
**Aurelio Saraiva:** tenho te  
**Carolina Gancev:** Você tem? Porque eu eu acho que pode ser um bom ponto de partida. E aí, Malu,  
**Aurelio Saraiva:** Carol  
**Carolina Gancev:** eh, depois que a gente analisar essa planilha, talvez a gente tenha que fazer conversas eh separadas com os PM de cada contexto para entender como que a gente  
**Maria Luíza Amado Servilhano:** Угу.  
**Carolina Gancev:** entra e como que a gente se encaixa nesse contexto. Co?  
**Aurelio Saraiva:** Sim. É, e esse que é um ponto importante, né?  
**Maria Luíza Amado Servilhano:** Так.  
**Aurelio Saraiva:** Porque eh como o time tá todo mundo focado, né, nessas frentes aí na nova arquitetura de de Autocked, né, então muita eh das demandas e ajustes que estão sendo feito lá estão sendo focadas para para esses time, né?  
   
 

### 00:07:52

   
**Aurelio Saraiva:** Eh, e aí entra vai entrar um problema que aí a gente vai ter que tentar resolver, que é capacity, né? Ou seja, né, os componentes básicos, né, como dados bancários, OTP, eles são básicos. Ou seja, é reutilizar o que já existe, né, sem muita mudança para para consignado. Só que quando a gente chega em na tela de proposta, né, pro cliente selecionar a simulação,  
**Maria Luíza Amado Servilhano:** Угу.  
**Aurelio Saraiva:** essa sim a gente vai ter talvez ajustes, né, eh que talvez são diferentes em relação a consignado, tá? Aí não sei, Carol, eh, se talvez seja uma oportunidade de a gente tentar unificar as experiências, ver se não tá muito diferente, né? Eh, e tentar reutilizar ou entender, né? Porque, eh, se eu não me engano, eu acho que tinha algumas coisas diferentes que o pessoal aplicou na nova na nova tela de proposta que não é a mesma de consignado, que era algo que a gente inclusive já queria fazer na anterior, né?  
**Carolina Gancev:** É, então aí é um, eu acho que talvez a gente não consiga unificar a experiência e eu vou te falar o porquê, tá?  
   
 

### 00:09:04

   
**Carolina Gancev:** Eh, dos três produtos de crédito que a gente tem hoje, Auto Home e Benefício aqui consignado, os três têm experiências diferentes de oferta. E não é por causa das, não é só por causa das regras de negócio, é por causa do tipo de cliente. Eu vou tentar explicar isso, tá?  
**Aurelio Saraiva:** Mhm.  
**Carolina Gancev:** Então em alto a gente traz o valor e as opções de parcela. Em home a gente entendeu que essa era era igual home era igual de alto. Aí a gente entendeu fazendo vários testes que na verdade como o ticket médio é mais alto é mais fácil a gente só falar de valor aprovado, fazer a pessoa andar na esteira, seguir para laudo, porque é uma esteira mais complexa também, porque às vezes tem vistoria offline. E depois a gente vai falar de plano de parcelas. Então, a forma que as pessoas interagem com o produto é diferente de alta por conta do ticket médio e de comportamento de  
**Aurelio Saraiva:** Угуm.  
**Carolina Gancev:** cliente. Em consignado, a gente também tem um ticket médio menor. A gente não traz de cara as parcelas por a gente tem uma habilidade em que a pessoa escolha o a o momento em que ela faz a escolha da proposta é antes.  
   
 

### 00:10:11

   
**Carolina Gancev:** Então,  
**Aurelio Saraiva:** Угу.  
**Carolina Gancev:** que que eu quero dizer? Nos três, nos três produtos a gente tem diferença do momento em que a pessoa faz a escolha de eu quero seguir com esta proposta. Auto é ali na experiência quando ela vê o valor. Home é depois que ela faz lá ou quando vai falar ali de contrato e ben consignado é antes que é lá na experiência de CTPS na maior parte das vezes. Então acho que isso é um primeiro ponto. Segundo ponto em consignado, a gente tem várias questões de edição de proposta de seguro prestamista que nas outras a gente não tem. Então, em alta, a gente até consegue editar a proposta conforme a formalização vai andando, ainda não na interfaz, mas é diferente da edição de proposta que a gente tem em consignado. Por último, mais ou menos importante, consignado, tá chegando as garantias. Então, a pessoa vai poder escolher qual porcentagem da verba recisória aí do FGTS ela consegue usar para garantia do consignado. A gente ainda não tem essa experiência na IF, mas provavelmente a gente vai ter essa experiência na IF em algum momento. Então,  
**Aurelio Saraiva:** Угу.  
**Carolina Gancev:** tudo isso para dizer que eu acho que em termos de experiência a gente não consegue eh plataformizar o front, a usabilidade, porque quando isso quando eu tô falando de interface gráfica, né, quando a gente for para uma abordagem conversa isso muda, mas falando de interface gráfica, eu não consigo.  
   
 

### 00:11:27

   
**Carolina Gancev:** Aí, Aurélio, eu não sei como é que você vê isso do ponto de vista técnico, se é possível a gente plataformizar o componente e o front fica específico ou se a gente teria que unificar tudo.  
**Aurelio Saraiva:** Isso aqui nesse nesse ponto a gente tá falando só de componente de front end,  
**Carolina Gancev:** M.  
**Aurelio Saraiva:** tá? Todos esses componentes aqui, a parte de back end ele é toda padronizada já independente do produto, tá? Eh, só que aqui a gente tem o widget de de eh que são centrais, tá? O que o que que vale, tá? Mesmo que o widget seja proposta, tá? E a proposta seja de auto consignado, é importante ficar no mesmo code base. Ou seja, lá lá de acordo com o produto eu seleciono, ele muda as características. Por quê? Porque a ideia é que esse componente seja eh delegado para um time no caso de price ou de offers, né? Ou seja, ele vai cuidar de offer da empresa inteira, não só de de componentes baixos níveis, né? Então, talvez faça sentido a gente unificar, né, assim,  
**Carolina Gancev:** Tá.  
   
 

### 00:12:26

   
**Aurelio Saraiva:** não tentando unificar a interface, né, mas internamente a gente bifforca apresentação diferente para cada produto em si, né,  
**Carolina Gancev:** É,  
**Aurelio Saraiva:** porque pelo menos a gente centra ali,  
**Carolina Gancev:** eu eu  
**Aurelio Saraiva:** porque tem coisa muito comum entre eles ainda, assim,  
**Carolina Gancev:** concordo.  
**Aurelio Saraiva:** sabe? Eles ainda batem no mesmo serviço, ainda tem algumas regras muito parecidas de de cálculo, né?  
**Carolina Gancev:** Tá bom. Eu concordo. Eu acho que a gente eh no só no caso de oferta que eu não vejo essa padronização de interface, mas o sistema ele pode ser padronizado. Acho que não tem problema. Só que esse é um componente que a gente vai desenvolver mais para frente, né?  
**Aurelio Saraiva:** Ou qual o de oferta?  
**Carolina Gancev:** O de oferta ou já tá sendo feito.  
**Aurelio Saraiva:** O de oferta é a seleção de proposta,  
**Carolina Gancev:** É,  
**Aurelio Saraiva:** né?  
**Carolina Gancev:** é, já tá sendo feito.  
**Aurelio Saraiva:** já ele já eh eh first long em auto já é um  
**Carolina Gancev:** Já tá.  
**Aurelio Saraiva:** componente. Então seria,  
   
 

### 00:13:13

   
**Carolina Gancev:** Tá bom.  
**Aurelio Saraiva:** por exemplo, seria seria a gente tá falando de colocar o as a proposta de consignado e esse mesmo componente e aí eu eu tente detectar. Se é um consignado,  
**Carolina Gancev:** Tá,  
**Aurelio Saraiva:** ele vai rerizar de um jeito. Se ele é de autoet, ele vai de outro, tá?  
**Carolina Gancev:** tá  
**Aurelio Saraiva:** A única coisa que a gente separou, Carol,  
**Carolina Gancev:** bom.  
**Aurelio Saraiva:** e são dois componentes distintos. First law e reestruturação. Isso a gente separou porque o mundo de reestruturação é é complexo demais para colocar junto  
**Carolina Gancev:** Tá bom.  
**Aurelio Saraiva:** com  
**Carolina Gancev:** Tá bom, concordem.  
**Aurelio Saraiva:** first.  
**Carolina Gancev:** É, aí, Malu, a gente vai ter que entender como a gente se adapta a esse, como a gente traz o esse componente para cá, tá? Eh, eu acho que falando aqui de priorização, provavelmente em T3 a gente não vai conseguir fazer isso,  
**Aurelio Saraiva:** Угуm.  
**Carolina Gancev:** porque agora tá entrando o consignado com as garantias e a gente tem muita coisa para adaptar nessa parte de geração de preço e proposta para isso até meio de julho ali.  
   
 

### 00:14:09

   
**Carolina Gancev:** Depois a gente vai tá com o produto operando e tentando entender o como que tá, como vai funcionar esse novo mundo das garantias. Eu imagino aqui, Malu, aí não sei sua opinião, da gente priorizar isso para Q4. Tipo assim, a gente não pode terminar o ano sem estar nas novas plataformas. Acho que esse é o direcional. Mas eh eh trazendo um frame de priorização aqui, isso é importante, mas não é urgente para agora, tá? Eu acho que é importante a gente fazer. A gente tem que terminar, chegar em dezembro com consignado nas novas plataformas, mas não é urgente. A gente pode se programar e priorizar para Q4 ou final de Q.  
**Maria Luíza Amado Servilhano:** Tá bom, beleza. É, eu acho que no final da gente começar a falar antes disso muito difícil,  
**Aurelio Saraiva:** Угуm.  
**Maria Luíza Amado Servilhano:** não só por conta das garantias, mas por conta de tudo que tá acontecendo em portfólio. E aí do lado de portfólio já não é muito essa conversa da das plataformas. Eu acho que eu tenho só uma última dúvida, Auréli, que daí eu não sei se isso já foi pensado ou discutido,  
   
 

### 00:14:57

   
**Aurelio Saraiva:** Ela  
**Maria Luíza Amado Servilhano:** mas aqui no consignado a gente conversa bastante sobre eh flexibilização de jornada para determinados públicos. Então, qual é a dor? Hoje a gente tem uma jornada de contratação que ela é muito longa, ela é muito extensa e não é o que a gente vê outros players do mercado praticando. Acredita-se, ela tem uma  
**Aurelio Saraiva:** Era quando ela surgiu, desculpa, quando ela surgiu,  
**Maria Luíza Amado Servilhano:** real.  
**Aurelio Saraiva:** era a experiência mais curta da Creditas.  
**Maria Luíza Amado Servilhano:** Pois então, eh, pode até ser da acredit universo de consignado no mercado, a gente ainda dooa bastante. Então, a gente fala muito sobre recortes de públicos, onde a gente vai ter uma jornada um pouco mais reduzida, então que a gente não precisaria fazer o usuário passar por todos os steps que ele passa hoje. essa questão da da flexibilidade da gente poder escolher a o esse cliente, a Carol, ela vai passar pela documentoscopia ou não nessa jornada? Isso tá tá tá contemplado dentro de alguma regra de componente?  
   
 

### 00:16:07

   
**Maria Luíza Amado Servilhano:** Isso fica a cargo da BU? Tem alguma a discussão  
**Aurelio Saraiva:** Uhum. Eh,  
**Maria Luíza Amado Servilhano:** sobre?  
**Aurelio Saraiva:** isso não tá a cargo do componente, tá? Isso tá a cargo do orquestrador, tá? Eh,  
**Maria Luíza Amado Servilhano:** Aham.  
**Aurelio Saraiva:** hoje, tá? Eh,  
**Maria Luíza Amado Servilhano:** No.  
**Aurelio Saraiva:** aí seguindo o ponto que eu ia comentar antes, depois era beleza. A primeira parte de consignado tem a parte de componentes visuais, que a gente não tá usando os componentes, né? E aí a gente tem a parte mais fundacional que é consignado ter um orquestrador próprio, tá? Eh, não é um orquestrador tão hard que nem o autoet fim, né, antigo, né, e até a estrutura antiga de consignado. Eh, suportam o nível de flexibilidade, mas não é o mesmo nível de flexibilidade que a gente tem no no na nova na nova esteira, tá? Então, esse fluxo aí, ele ficaria na própria esteira, na na orquestração, tá?  
   
 

### 00:17:03

   
**Aurelio Saraiva:** A própria orquestração, ela vai executar algumas políticas e com base nas políticas, ela vai determinar quais steps vão estar disponível pro cliente ou não, tá? Eh, então a gente poderia pular uma step de documentoscopia, de biometria e outras assim, né, para conseguir eh otimizar a experiência e até criar experiências diferentes por cliente, tá? Só que isso tá num orquestrador aí a gente tá falando de um pouco mais baixo nível, né? Eh, esse deria um pouco mais de trabalho pra gente. E eu acho que talvez este eh esse a gente precisa um discover técnico para saber como é que a gente conecta bem, tá? Eh, na estrutura,  
**Maria Luíza Amado Servilhano:** Tá beleza.  
**Aurelio Saraiva:** tá?  
**Maria Luíza Amado Servilhano:** É porque a gente fez isso já esse ano, pouco tempo atrás, para pular a documentoscopia em algumas jornadas e deu uma dor de cabeça, falei assim, gente, pra gente um trabalho, a gente conseguir recuperar o documento e tudo mais e enfim, algo que pro futuro talvez vha a pena a gente pensar em um boas práticas para outras etapas. Mas beleza, mas ficou bem claro.  
**Carolina Gancev:** Eu tenho uma dúvida.  
   
 

### 00:18:08

   
**Carolina Gancev:** Você falou do orquestrador de de consignado, Aurélio. Isso tá previsto em algum time criar  
**Aurelio Saraiva:** Eh,  
**Carolina Gancev:** essequestrador?  
**Aurelio Saraiva:** e tal, a gente tem um time dedicado e o que de orquestrador, tá? tem um time dedicado a isso. eh ele cuida tanto da proposta com inteira, ou seja, toda long estado da da proposta, como também o fluxo de orquestração, tá? Eh, então esse time é que ficaria responsável pelo orquestrador e não consignado no futuro, tá?  
**Carolina Gancev:** Так.  
**Aurelio Saraiva:** Eh, consignado, entra lá, ele pode fazer uma inercurcia, né, tipo dentro do orquestrador, né, mas e a governança vai ficar vai ficar com time específico. Todo esse workflow, ou seja, demandas poderiam direto pro por time, não precisaria passar por consignado pelo time técnico, tá? Eh, o ponto aqui é só que aí a gente tá, a gente tem que pegar consignado, né, e transformar e centralizar isso num ponto ali, tá? Hoje o time tá praticamente focado em autoection. Eles conseguem fazer o o workflow de de consignado, tá?  
   
 

### 00:19:16

   
**Aurelio Saraiva:** Eh, mas o time o time de consignado vai ter que utilizar o o orquestrador,  
**Carolina Gancev:** É,  
**Aurelio Saraiva:** sabe? A gente tem que adaptar  
**Carolina Gancev:** eu acho que a gente vai ter que casar os roadmaps. É,  
**Aurelio Saraiva:** estruturas.  
**Carolina Gancev:** e a gente vai ter que casar os roadmaps, tá? Porque eu também, eu tô vendo esse time de, por isso que eu perguntei, eu tô vendo o time de orquestração muito focado em alto. Eu não sabia se eles iam continuar em alto e a gente ia criar um novo time para conseguir nada, mas você tá falando é o mesmo time. Então, talvez a gente tenha que conversar sobre roadmap. e em que momento eles começam a olhar pro consignado também, porque justamente isso que a Malu falou, a gente tem essas regrinhas na na experiência de consignado que são bem diferentes e a gente precisaria orquestrar isso ao passo que a gente vai colocando consignado na nova plataforma também,  
**Aurelio Saraiva:** Uhum.  
**Carolina Gancev:** né? Então,  
**Aurelio Saraiva:** É, então, eh, só que aí eu acho que tem uma etapa anterior até antes mesmo de a gente pensar em mudar a esteira, tá, Carol?  
   
 

### 00:20:07

   
**Aurelio Saraiva:** Eu tenho que pegar o que tem hoje e colocar dentro do orquestrador, tá? E aí é eh o time de orquestrador, ele vai criar o workflow, vai criar os fluxos ali, né? Mas eh eh o time de consignado ainda tem que adaptar a a base dele, sabe, para poder escutar o restador, né? Ele tem que reagir aos eventos, né, às alterações que o orquestrador vai dizer. O orquestrador vai dizer, ó, a etapa do cliente próxima é documentoscopia, sabe? E aí é a interface, ela vai ter que reagir. Olha, eh, agora vou mostrar doetroscopia porque o orquestrador me mandou fazer isso, né? Então, eh, essa parte aí fica com um time de consignado ainda, ou seja, tem bastante trabalho de consignado aí para para utilizar o orquestrador, tá?  
**Maria Luíza Amado Servilhano:** O BPL então não seria esse orquestrador. É uma coisa maior do que o  
**Aurelio Saraiva:** Isso. O BPL eh,  
**Maria Luíza Amado Servilhano:** BPL.  
**Aurelio Saraiva:** se a gente faz a migração correta, tá do de consignado para para nova critora, o BPL praticamente não vai ter utilidade,  
   
 

### 00:21:11

   
**Maria Luíza Amado Servilhano:** É, vai ser a Láp.  
**Aurelio Saraiva:** tipo, ele vai meio que deixar de existir, tá? Ele não diria que deixar de existir porque a gente precisa executar algumas políticas ainda e a gente usa essas aplicações para isso,  
**Maria Luíza Amado Servilhano:** Так,  
**Aurelio Saraiva:** mas eu diria que uns 90% eh deveria estar em companhando plataforma e só uns 10% de coisas muito pontuais, ou seja, eh isso reduz graticamente o escopo do time, tá?  
**Maria Luíza Amado Servilhano:** acho que os de próximos passos então, Carol, quando você se você conseguir achar esse material me dá para mandar a planilha ali centralizada da Tati, que daí eu começo a marcar já as conversas com os PMs aqui das das plataformas e entender que p que eles estão. E a gente precisa ver também essa questão do orquestrador se é por onde a gente tem que  
**Aurelio Saraiva:** Uhum. Tá.  
**Maria Luíza Amado Servilhano:** começar.  
**Aurelio Saraiva:** É, eu acho que tem que começar pelo orquestrador, tá? assim, eh,  
**Maria Luíza Amado Servilhano:** Uhum.  
   
 

### 00:22:02

   
**Aurelio Saraiva:** a interface,  
**Carolina Gancev:** também acho.  
**Aurelio Saraiva:** eu acho que se a gente conseguir, se a gente conseguir desacopular a interface, né, tipo, usando componente, perfeito, né, se ele conseguir um tempinho lá para fazer, mas a o ponto central é o orquestrador. O orquestrador é que vai reduzir complexidade de vocês no dia a dia, tá? E e trazer a flexibilidade que a gente precisa aí para para testar perfis e esteiras diferentes, tá? Que que eu sugiro, tá? Eh, Maria, eh, uma visão da gente, a gente precisava de uma visão clara dos workflow que tem hoje,  
**Carolina Gancev:** Что?  
**Aurelio Saraiva:** tá? Quais são os workflow, quais são os perfis que tem, quais são as etapas do cliente, o que que executa em cada etapa, políticas, né? Eh, tendo essa visão, né? Aí a gente consegue, por exemplo, trocar uma ideia com o time de orquestração, tá? Ali, eh, a, a Tátic que tá à frente do time de orquestração também, né? E eh e aí a gente puxa alguém técnico também consignado, né, e tenta fazer um descover técnico para entender o tamanho do buraco, né?  
   
 

### 00:23:11

   
**Aurelio Saraiva:** Vamos tentar entender o o tamanho do esforço que a gente vai precisar ter, tá? Eh, mas eu não tentaria aplicar o orquestrador e já tentar um novo fluxo em seguida, né? Eh, eu acho que a gente tem que fazer a migração do exí,  
**Maria Luíza Amado Servilhano:** Tá  
**Aurelio Saraiva:** até porque a gente precisa até analisar a conversão e garantir que não tem nada quebrando no meio do fluxo, né? É bem crítico, né? Aí se a gente mudar alguma coisa no fluxo no caminho,  
**Maria Luíza Amado Servilhano:** sim.  
**Aurelio Saraiva:** a gente não sabe nem onde que  
**Carolina Gancev:** Exato.  
**Aurelio Saraiva:** quebrou.  
**Carolina Gancev:** Ó, Malu, a gente tem esses desenhos, mas eu acho que eles estão espalhados, né? Bin tem um documento  
**Maria Luíza Amado Servilhano:** Não vai ter um pouco em cada lugar.  
**Carolina Gancev:** só.  
**Maria Luíza Amado Servilhano:** Eu acho que também tem muita coisa que é antiga da construção do produto que a gente nunca atualizou. Então precisa fazer uma versão atualizada porque de um ano para cá mudou bastante coisa  
**Carolina Gancev:** Mudou muita coisa,  
   
 

### 00:23:59

   
**Aurelio Saraiva:** Tá,  
**Maria Luíza Amado Servilhano:** na na esteira.  
**Aurelio Saraiva:** você pode pedir pro time técnico,  
**Carolina Gancev:** né?  
**Aurelio Saraiva:** tá? Dentro do BPL, tá?  
**Maria Luíza Amado Servilhano:** Uhum.  
**Aurelio Saraiva:** Tem uma estrutura lá que com workflow, tá? Eles têm isso atualizado, tá?  
**Carolina Gancev:** É,  
**Aurelio Saraiva:** Então é só ter que pegar isso e transformar no  
**Carolina Gancev:** mas acho que é importante também trazer É,  
**Maria Luíza Amado Servilhano:** B  
**Carolina Gancev:** mas é importante trazer a regra de negócio junto,  
**Aurelio Saraiva:** desenho.  
**Carolina Gancev:** né? Acho que não é só o técnico  
**Aurelio Saraiva:** É sim, mas é que ali vai dar, por exemplo,  
**Carolina Gancev:** aqui.  
**Aurelio Saraiva:** o start para Maria começar, ou seja, né, etapa eh dentro do BPM, ele vai tá ali, ó, pede biometria, pedeoscopia, rodou uma política, espera a política, roda o contrato, ele já tem os workflow ali de acordo com os perfis, né? Então eu a minha sugestão é,  
**Carolina Gancev:** Cap.  
**Aurelio Saraiva:** se a gente não tem isso atualizado, eh, pega isso que tá no código.  
   
 

### 00:24:39

   
**Aurelio Saraiva:** O código é a fonte da verdade nesse momento e tenta transformar isso num workflow no no miro para começar. E aí depois a Maria vem complementando com as regras de negócio em cima desse ponto, se for o caso.  
**Carolina Gancev:** É, acho que é um bom começo. Eu ia falar para ser no Miro mesmo para ficar mais visual. Tá bom, Malu. Então vamos por partes. Eh, só organizando aqui, Aurélio, quando você puder, por favor, compartilha a planilha com a gente da T, onde ela tá centralizando os roadmaps. Aí, com isso em mãos, em paralelo, vamos fazer puxar esse desenho. Eu acho que você tem que ir pra conversa com os PMS, com esse desenho em mãos, tá? Eu acho que é é antes de você ter esse desenho para você conseguir tangibilizar o tamanho da da coisa. Aí com desenho em mãos, com a planilha da Tati, você começa a marcar os papos e começa a entender quando,  
**Aurelio Saraiva:** Olha,  
**Carolina Gancev:** quando e como a gente começa.  
**Maria Luíza Amado Servilhano:** Boa. Beleza. Mas muito obrigada aí pela pela explicação, pessoal.  
**Carolina Gancev:** Boa.  
**Maria Luíza Amado Servilhano:** Deu ficou bem claro agora.  
**Carolina Gancev:** Tá bom. Qu coisa você chama a gente, Malu.  
**Maria Luíza Amado Servilhano:** Pode deixar, a gente vai se falando. Até mais, galera.  
**Aurelio Saraiva:** gente. Tchau.  
**Maria Luíza Amado Servilhano:** V.  
**Aurelio Saraiva:** Co?  
   
 

### A transcrição foi encerrada após 00:25:44

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr