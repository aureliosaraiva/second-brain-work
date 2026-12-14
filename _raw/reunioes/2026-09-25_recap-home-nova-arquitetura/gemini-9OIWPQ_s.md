# **ð Observações**  

 set. 25, 2026

## **Recap - Home nova arquitetura**

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com)

Anexos [Recap - Home nova arquitetura](https://calendar.google.com/calendar/event?eid=NDZycW4xcWpncG5kcTJjaTBia2txY3N1YzAgZ3VpbGhlcm1lLm1hbGluc2tpQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?usp=drive_web&tab=t.9kxn6eb2jdhj) 

  
  

### **Resumo**

Revisão do material e modernização arquitetural e integração sistêmica.  
  
**Arquitetura e Contratos**  
Modernização da home focou em perfil premium e ajustes em templates.  
  
**Normalização de Dados**  
Estrutura básica em Asset V1 definida como pré-requisito.  
  
**Integração Bancarizadora**  
Equipe de Contracts assumirá a integração completa com a Oxi.

  
  

### **Decisões**

## **Alinhada**

  - **Uso em paralelo do minutador na nova arquitetura** A equipe decidiu manter o uso do minutador em paralelo na nova arquitetura para evitar bloqueios no lançamento do Home.
  - **Normalização de dados em asset como pré-requisito** A equipe definiu que os dados necessários para o contrato devem estar 100% normalizados em asset como pré-requisito.
  - **Escopo completo de contracts incluindo integração com a Ox** Ficou estabelecido que o escopo de contracts abrangerá a solução completa, incluindo a integração e comunicação com a Ox.
  - **Elaboração de fluxograma visual da jornada** Ficou alinhado que o Guilherme criará um fluxograma visual da jornada atual do cliente utilizando como base os exemplos do produto auto enviados por Renato.

  
  

### **Próximas etapas**

  - \[Guilherme Malinski\] Ajustar template devedor: Refinar com a Jéssica o modelo de ajuste para o template ANU X devedor. Implementar a correção no padrão para evitar problemas futuros com cartórios.
  - \[Guilherme Malinski\] Revisar assinatura digital: Analisar o fluxo de assinatura via certificado digital com a equipe responsável. Verificar se a integração com a ClickSign atende aos requisitos necessários para o modelo atual.
  - \[O grupo\] Normalizar estrutura Asset: Estruturar os dados básicos em Asset para a nova arquitetura de home. Garantir que a base seja extensível conforme o avanço na esteira.
  - \[Ronaldo Dias\] Investigar arquitetura Home: Avaliar os requisitos de sistema e a orquestração de dados para a nova esteira de home. Identificar pontos de atenção na comunicação entre os componentes.
  - \[Guilherme Malinski\] Validar ClickSign Ox: Verificar junto à Ox se o uso da ClickSign como fornecedor de assinatura é permitido para o volume de transações. Confirmar se existem restrições jurídicas ou operacionais para este modelo de assinatura móvel.
  - \[Renato Filippelli\] Enviar Exemplo Fluxograma: Disponibilizar para Guilherme Malinski exemplos de fluxogramas de processos utilizados na área de Auto. Utilizar este modelo como referência para a estruturação da jornada atual da esteira de Home.
  - \[Guilherme Malinski\] Mapear Processo Home: Elaborar um fluxograma linear detalhando a jornada atual do cliente na área de Home. Refinar o mapeamento das etapas de emissão de contrato e assinaturas com base no modelo de referência recebido.

  
  

### **Detalhes**

  - **Revisão do Material Monfile Review**: Guilherme Malinski e Ronaldo Dias discutiram o andamento do material de "Monfile Review" agendado para as 11 horas ([00:00:00](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.u4sn87oddwb5)), relatando que a versão passou por diversas revisões e ajustes finais antes da apresentação estratégica ([00:02:46](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.lmw0hi4khws1)).
  - **Modernização da Arquitetura de Home e Perfis de Clientes**: Guilherme Malinski apresentou a iniciativa para iniciar a modernização da arquitetura de home, focando inicialmente em um novo "perfil premium" voltado para clientes solteiros sem necessidade de ajustes contratuais específicos. O problema abordado envolve a complexidade e a desatualização da esteira atual, mapeando componentes como MDO, Contratitas, Minutador e Analisador ([00:11:38](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.r2dbngype2b1)). A decisão coletiva é mapear os esforços necessários para a nova arquitetura, enquanto o Minutador continuará sendo usado em paralelo devido ao tempo curto e à complexidade da migração total ([00:17:50](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.mhvdch2xuu2e)).
  - **Ajustes em Templates de Contrato**: Guilherme Malinski levantou melhorias a serem implementadas durante a modernização, incluindo o ajuste no template para o devedor e a inclusão padronizada da data da CCI solicitada por cartórios ([00:13:36](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.m54x3f7wfhh0)). Ronaldo Dias e Guilherme Malinski concordaram que a data da CCI deve ser aplicada em todos os templates de contratos para resolver o problema de rejeição em cartórios sem criar variáveis específicas ([00:14:50](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.vv6mpappc752)).
  - **Normalização de Dados na Entidade Asset**: Renato Filippelli, Aurelio Saraiva e Ronaldo Dias discutiram a necessidade de normalizar os dados de home nas plataformas, especialmente na entidade Asset (que armazena dados de garantia como metragem e ano de construção vindos de vistorias e IPTU) ([00:21:26](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.qzm4x5b8rfza)) ([00:25:05](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.49t1lgtb977w)). Aurelio Saraiva determinou que ter os dados 100% normalizados em Asset é um pré-requisito para a esteira, com a decisão de criar uma estrutura básica extensível em Asset V1 em vez de migrar toda a base desorganizada V0 de uma só vez ([00:21:26](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.qzm4x5b8rfza)) ([00:27:12](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.ravkssuoik6m)).
  - **Desafios na Assinatura Digital e Uso de Certificados**: Henrique Luiz Sousa e Guilherme Malinski analisaram as restrições da ferramenta ClickSign para suportar assinaturas via certificado digital (emitido por SafeWeb ou Valide), apontando que a solução atual exige a instalação da extensão Web PKI em computadores desktop, enquanto a maioria do público de home utiliza dispositivos móveis ([00:32:10](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.v36037bsxsls)) ([00:35:18](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.xzfj7t5266zf)). Aurelio Saraiva pontuou que o fluxo de assinatura digital precisa de estudos aprofundados e validação com a Oxi (bancarizadora), pois assinaturas presenciais em cartório representam 80% da originação, apesar de corresponderem a apenas 5% do volume geral de contratos ([00:39:32](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.n2zq5jaanhg3)) ([00:41:16](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.1nag3cyajo3a)).
  - **Integração com a Bancarizadora Oxi e Escopo de Contracts**: Renato Filippelli, Aurelio Saraiva, Ronaldo Dias e Guilherme Malinski debateram a responsabilidade pela integração sistêmica com a Oxi (responsável pela emissão de minuta revisão, aprovação e desembolso) ([00:42:56](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.qusn69kezjye)). Aurelio Saraiva e Ronaldo Dias argumentaram que a equipe de Contracts deve assumir a solução completa de ponta a ponta, desde a assinatura do contrato até o onboarding e a comunicação com a Oxi ([00:46:05](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.w3fuekdhxdxf)). Guilherme Malinski detalhou que o fluxo exige enviar uma minuta rascunho com observações para a Oxi antes de gerar o contrato final, ficando decidido que a equipe de Contracts abrangerá essa integração na nova solução arquitetural ([00:48:51](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.nk1263dmd1a5)) ([00:52:19](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.2bqnswolf3jy)).
  - **Próximos Passos e Mapeamento do Fluxo Atual**: Guilherme Malinski alinhou com Renato Filippelli que o próximo passo envolve detalhar um fluxograma linear da jornada atual do cliente em home para esclarecer como ocorrem as etapas de assinatura e a interação com os fornecedores, permitindo que a equipe refine o desenho da nova solução técnica ([00:54:47](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.un9gflb0usy2)) ([00:56:33](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.9e47u6vb4ber)).
  - **Mapeamento da Jornada do Cliente e Criação de Fluxograma**: Guilherme Malinski relata que já mapeou toda a esteira do cliente, desde o recebimento do lead e proposta até o momento do desembolso, mas expressa dúvida sobre como estruturar a visualização desse processo. Renato Filippelli sugere solicitar ao Cloud a geração de um fluxograma linear utilizando as informações já mapeadas e oferece-se para enviar exemplos anteriores de fluxos de auto e home para servir de base ([00:58:16](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.7xp7t373cio7)). Ficou estabelecido que Guilherme Malinski utilizará os exemplos fornecidos por Renato Filippelli para modelar o fluxo da jornada ([00:59:59](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.8vw56913g7cb)).
  - **Objetivos do Fluxo Atual para a Nova Arquitetura**: Henrique Luiz Sousa aponta a necessidade de documentar visualmente o processo atual de ponta a ponta — englobando a aceitação da oferta pelo cliente, o contato da formalização, a solicitação de informações, o preenchimento do Contratitas ou minutador e as respostas subsequentes —, contemplando possíveis decisões e desvios na jornada. Henrique Luiz Sousa argumenta que ter essa visão detalhada do funcionamento atual é essencial para facilitar a projeção da nova arquitetura e a definição de pontos passíveis de automação. Guilherme Malinski concorda com a diretriz e confirma que adotará o modelo de exemplo sugerido por Renato Filippelli ([00:59:59](https://docs.google.com/document/d/183xDPe4JIneoVPHydxMTORgqzs7CvxOo3709OIWPQ_s/edit?ouid=108913238464406425154#heading=h.8vw56913g7cb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=z9QpvJn6vATY9-p_YiiADxIQOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 25, 2026

## **Recap - Home nova arquitetura - Transcrição**

### **00:00:00**

  

**Renato Filippelli:** Yeah.

**Guilherme Malinski:** E aí, Renato? Bom dia.

**Renato Filippelli:** E aí, beleza, mano?

**Guilherme Malinski:** Bom,

**Renato Filippelli:** Bom,

**Guilherme Malinski:** então tá bom. mandar uma mensagem pra galera aqui, ver se eles vem.

**Renato Filippelli:** tem umas reuniões Mir aí, acho que não sei né

**Guilherme Malinski:** Mr.

**Renato Filippelli:** MR master

**Guilherme Malinski:** Sei o que é isso.

**Renato Filippelli:** relation tô zoando também não sei.

**Guilherme Malinski:** O que que é esse? Tá tendo essa agenda. Ah, mas vai ter é 11 horas, pô, esse MR aí, né?

**Renato Filippelli:** Não sei, mas acho que eles estão correndo a semana inteira.

**Guilherme Malinski:** Modernization MR Programs. Acho que é isso aí. E aí, Ronaldo?

**Ronaldo Dias:** Bom dia, galerinha.

**Guilherme Malinski:** Belê?

**Ronaldo Dias:** Bom,

**Renato Filippelli:** Bom dia.

**Guilherme Malinski:** Bem-vindo de volta aí, mano. Deu para dar uma descansada?

**Ronaldo Dias:** valeu. Deu para tomar chuva, mas descansei.

**Renato Filippelli:** Deu, mas já deu.

**Ronaldo Dias:** Deu, mas eu já cansei de novo já essa semana. Meu Deus do céu, que semana do cão, mano.

  
  

### **00:02:46**

  

**Guilherme Malinski:** Muita coisa também para se atualizar, né?

**Ronaldo Dias:** Cara, não, eu cheguei no material do Monfil aí que é o inferno na terra,

**Renato Filippelli:** Oi, Mr.

**Ronaldo Dias:** ó.

**Guilherme Malinski:** Monfle review.

**Ronaldo Dias:** Monfle review.

**Guilherme Malinski:** Caraca, é 11 horas esse material, essa apresentação aí, né?

**Ronaldo Dias:** É,

**Guilherme Malinski:** Tô vendo aqui.

**Ronaldo Dias:** tá nela também.

**Guilherme Malinski:** Não, eu só tô espiando a agenda da Tati aqui. Não tô não.

**Ronaldo Dias:** Não, pior que eu não caía. Nessa vez eu vou também. Nossa, cara,

**Renato Filippelli:** Deixa ver seu final,

**Ronaldo Dias:** eu eu acho que eu fechei esse material umas cinco vezes.

**Renato Filippelli:** final da final.

**Ronaldo Dias:** A final, final da final.

**Renato Filippelli:** Nossa,

**Ronaldo Dias:** E aí, cara,

**Renato Filippelli:** eu lembro,

**Ronaldo Dias:** cada hora brotava alguém querendo mudar alguma coisa.

**Renato Filippelli:** eu tava fazendo alguma coisa no cloud, cara, ele começou a pegar isso aí, sabe? Agora é a versão final mesmo. Aí eu mandava: "Ah, agora final ajustado, final". Até ele entra no nessa nossa jogada, já sabe como que é.

  
  

### **00:03:40**

  

**Ronaldo Dias:** É tipo TCC, né? Não sei se o de vocês tinha isso. Pô, agora eu fechei essa bodega aqui. Aí levava o professor, o professor falou: "Não, tem que mudar tal coisa. Final, final dois, final três, final agora vai". que a galera de design também trabalha bastante com esses com essas nomenclaturas.

**Renato Filippelli:** Acho que nada mais eh pra vida um problema maior pra gente lidar, né? Eh, eu eu tenho uma maré, não sei se vocês sabem.

**Ronaldo Dias:** Tá? Então é,

**Renato Filippelli:** Fundi o quinto cilindro,

**Ronaldo Dias:** cada um gosta de

**Renato Filippelli:** tá na retífica, vira brequem, não tem medida.

**Ronaldo Dias:** Aí chegam as partes mecânicas que eu nem sei o que que é. Então tá bom. Deve ser feia a coisa.

**Guilherme Malinski:** Cara,

**Ronaldo Dias:** É.

**Guilherme Malinski:** eu não manjo nada também não.

**Renato Filippelli:** É o que aconteceu, né? Tem uma peça embaixo que é um anel, mais ou menos um filamento que fica óleo no meio para não dar para não ficar fricção, né?

**Ronaldo Dias:** Uh.

  
  

### **00:04:38**

  

**Renato Filippelli:** Rodou uma parte disso aí, aí começou a dar fricção, aí começa a comer as peças metálicas.

**Henrique Luiz Sousa:** Yes.

**Renato Filippelli:** Aí começou a fazer uma barulheira no carro. Já desliguei,

**Ronaldo Dias:** Nossa\!

**Renato Filippelli:** né, porque acendeu luz de óleo, enfim. Aí para abrir o motor, ele foi paraa retífica, identificaram que eh tem até umas fotos que realmente parece ouro assim, sabe, no filtro de óleo, mas não é menos ouro, né? Não é mais ouro, é menos que vai sair dinheiro de algum lugar, mas é a vida de

**Ronaldo Dias:** Dono de maré e a Pejot. A vida é essa aí. Os Peugeot antigo, pelo menos falam que os novos melhoraram, né?

**Renato Filippelli:** Sim.

**Henrique Luiz Sousa:** O que parece ouro é ouro para quem tá mexendo no motor, né?

**Ronaldo Dias:** É, não, pior que eu aparece para mim de vez em quando no YouTube um um tiozinho que faz retífica de motor. Não sei se vocês já viram, provavelmente é um um influencer de retífica de motor famoso. Eu não sei como é que é isso, mas é é satisfatório você ver a retífica passando no cabeçote, né?

  
  

### **00:05:40**

  

**Renato Filippelli:** Sim.

**Ronaldo Dias:** Tirando o pelinho do bigode ali do gato ali.

**Renato Filippelli:** É, é isso aí,

**Ronaldo Dias:** É satisfatório para quem tá vendo sem ter que pagar a conta porque é caro, né? Então, quem vê,

**Renato Filippelli:** cara. É, na verdade é cara ao material, a máquina, né? Aí fal o Henrique falou, briga o olho do mecânico também. Ele não consegue eh colocar um preço justo para ele porque o serviço já é caro, sabe?

**Ronaldo Dias:** pô, e o pior que eu tava, eu ia reclamar aqui, mas acho que dependendo não vou nem reclamar porque talvez eu tô reclamando de barriga cheia, mas eu até tava comentando numa conversa com o Henrique e acho que com o Renan, que eu tenho HB20zinho e, pô, tava querendo trocar de carro. que já tá ficando velho, mas, pô, não dá dor de cabeça nenhuma. Dessa vez fui levar no mecânico, gastei mais. A segunda vez que esse carro faz eu gastar um pouquinho mais com ele. Uma vez foi amortecedor, até então ele tava putz tranquilaço, não tinha gastado nada com ele, era só, sei lá, R$ 400, R$ 500 ali para trocar um óleo ali para pôr um filtro de alguma coisa.

  
  

### **00:06:38**

  

**Ronaldo Dias:** Dessa vez morreu dois contos.

**Henrique Luiz Sousa:** Yeah.

**Ronaldo Dias:** Troquei uns trem aí que eu não sei direito o que que é, uns bieleites de não sei o quê. O freio tava com alguma gar. Aí somou um rolê todo ali, deu uns dois contos, meu carro pass noitou no mecânico aí. Aí a minha mulher falou:

**Renato Filippelli:** Boa.

**Ronaldo Dias:** "Era para ter trocado de carro".

**Renato Filippelli:** Eu tô, eu tô na imersão da mareia, né? Então tô, acho que de todas as partes eu já passei um pouquinho de suspensão, não sei o quê.

**Ronaldo Dias:** Ai ai. O pior que cara você vai. O meu bateu 100 km. 100.000 Agora bateu nas férias. Aí já no pré-férias, eu antes de eu viajar eu fui dar uma geral nele aí me ver essa, mas eu já tava achando isso. Ele tava consumindo um pouquinho a mais já. Aí dei uma geral nele. Agora ele tá com consumo bacana. Mas eu tô arrumando o que tá zoadinho nele e vamos ver se eu vendo nas férias.

  
  

### **00:07:40**

  

**Guilherme Malinski:** vai vender,

**Ronaldo Dias:** Arrumei a trava da porta, da porta de trás que não tá funcionando. Já tá no jeito agora.

**Guilherme Malinski:** mano. O meu avô, ele ganhou um gol quadrado Copa, um gol copa quadrado numa rifa, mano. Pagou 34 conto na rifa. Veio um cara lá de Santa Catarina para cá buscar esse carro, mano. Aí deu 30.000 acho nesse gol aí. Tava todo mexido, cheio de coisa, mano. Mas o cara veio de longe, hein?

**Ronaldo Dias:** Mas era moleca. Geralmente é molecada que gosta.

**Guilherme Malinski:** Não, era um velhão, cara.

**Ronaldo Dias:** Velhão.

**Guilherme Malinski:** Era um velhão mesmo.

**Ronaldo Dias:** Caramba.

**Guilherme Malinski:** É. Cabeça toda branca dele, é um barbão branco assim também. Ele mexia muito com o carro mexido assim, não sei. Aí depois que ele comprou, ele pediu o mapa lá da ingestão eletrônica, não sei o que. A gente nem sabia onde buscar essas coisas lá. O carro era da rifa, né? Não podia falar, né? Como que eu vou falar pro cara,

  
  

### **00:08:27**

  

**Ronaldo Dias:** O carro é rifado.

**Guilherme Malinski:** mano? Mas tava lindo assim, eu andei nele algumas vezes lá quando meu voo tava me ensinando a dirigir nele assim, né? Você é louco. Era da hora,

**Ronaldo Dias:** Meu pai teve um gol quadrado também. Eu fui,

**Guilherme Malinski:** mano. Da primeira pra segunda ele fazia assim, ó. Fazia um barulhinho assim, ó. Muito louco, mano. Era bizarro assim de ver mesmo. Era muito doido.

**Ronaldo Dias:** cara, não,

**Henrique Luiz Sousa:** Угуm.

**Ronaldo Dias:** a minha experiência no gol quadrado era tudo duro, mano.

**Guilherme Malinski:** Não era top aquele, hein,

**Ronaldo Dias:** Até a embreagem era dura de pisar,

**Guilherme Malinski:** mano?

**Ronaldo Dias:** mano.

**Guilherme Malinski:** Vidro elétrico.

**Ronaldo Dias:** Vocês

**Guilherme Malinski:** Os cara é tudo mexido. Vidro elétrico.

**Henrique Luiz Sousa:** Eu

**Guilherme Malinski:** Um monte de coisa assim tinha. Yeah. Muito louco assim.

**Ronaldo Dias:** já dirigiram o carro antigo? Já o que dirigiu aí, né?

**Henrique Luiz Sousa:** já.

**Ronaldo Dias:** O mexido, mas dirigiu,

**Guilherme Malinski:** Não, esse aí eu dirigi um pala do meu pai,

  
  

### **00:09:06**

  

**Ronaldo Dias:** mano.

**Guilherme Malinski:** cara. Mas nunca mais eu peguei, cara. Que medo do caramba de bater aquele carro, cara. Nunca mais eu peguei.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** É muito grande, cara. Nossa senhora, cara.

**Ronaldo Dias:** É uma nave.

**Guilherme Malinski:** Cara, eu tava subindo um morro assim, ele morreu. Eu fiquei num desespero do caramba,

**Henrique Luiz Sousa:** Eu

**Guilherme Malinski:** mano. Cidade cheia, mano. Meu Deus do céu, é muito grande.

**Henrique Luiz Sousa:** já dirigi Chevete, Fiat Premium. Que mais dos antigos? Gol.

**Ronaldo Dias:** Bolinha ou quadrado?

**Henrique Luiz Sousa:** Bolinha. Bolinha.

**Ronaldo Dias:** É o bolinha. O bolinha já é melhor já.

**Henrique Luiz Sousa:** É. Eh,

**Ronaldo Dias:** Pô, o Fuscão que eu nunca dirigi nem combi são os famosos.

**Henrique Luiz Sousa:** é o Fusca também.

**Ronaldo Dias:** vezes. Eu nunca tive experiência de dirigir,

**Henrique Luiz Sousa:** É.

**Ronaldo Dias:** não.

**Henrique Luiz Sousa:** É, esse também não é quando

**Ronaldo Dias:** Eu acho bonito, mas não é para mim não, gente.

  
  

### **00:09:56**

  

**Henrique Luiz Sousa:** eu tirei a minha carta, o meu pai tinha um Chevete, um Chevetinho 90, 89, alguma coisa assim, né? E aí eu comecei a usar ele para sair, né? Eu ia pro cursinho e tudo mais, aí meu pai não gostava muito não, né? Ele emprestava. Aí um dia eu fui pro cursinho, eu parei o carro na na frente do do cursinho assim, quando terminou a aula que eu tô indo embora, eu vejo na rua o Chevete virando a esquina lá na frente assim, indo embora,

**Ronaldo Dias:** Nossa.

**Henrique Luiz Sousa:** indo embora sem nunca mais voltou também.

**Ronaldo Dias:** Nossa. É, então o meu pai não confiava em mim andando,

**Guilherme Malinski:** Ô louco.

**Ronaldo Dias:** andando no golzinho dele, não. Ele andava segurando o freio de mão. Quando ele só deixava eu ir com ele junto e ele segurava o freio de mão comigo e com a minha irmã. Então não era algo específico meu. Mas roubaram também.

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** Meu pai um dia foi na feira, quando voltou, não tava mais lá.

  
  

### **00:10:49**

  

**Henrique Luiz Sousa:** Eh, pô, o triste foi que foi na minha mão, né?

**Ronaldo Dias:** Putz,

**Henrique Luiz Sousa:** Aí,

**Ronaldo Dias:** imagina explicar,

**Henrique Luiz Sousa:** o pai ficou super feliz comigo.

**Ronaldo Dias:** né? Ai Ai

**Guilherme Malinski:** Ah, eu tenho medo esses bagulho você é louco. Ainda bem que aqui não tem muito, mas já uns tempão atrás, faz uns três anos, arrombaram o portão do cara aqui da do lado da minha casa aqui. Quase os cara veio de longe, né? Pegamos na câmera lá a placa certinho do pessoal depois. Eu não, né? O pessoal ali, cara, eles arrombaram o portão do cara, quebraram o vidro do cara, não sei como ligaram o cara e roubaram, cara. O cara tinha saído um dia para,

**Henrique Luiz Sousa:** Era

**Guilherme Malinski:** não sei o que que ele foi fazer, ele não tava um dia só na casa dele. No dia seguinte ele já tava, já tinha roubado já o carro dentro da garagem, cara. Aconteceu uma vez aqui. Isso é loucura, né?

**Henrique Luiz Sousa:** era algum carro especial aí?

  
  

### **00:11:38**

  

**Guilherme Malinski:** Nem não. Pior que não, cara. Acho acho que os caras tava marcando esse mano aí, né? Não sei se ele tinha feito alguma coisa,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** né? Porque foi muito estranho assim, né? Os cara numa raiva, né? Abriu arrombar o portão do cara, tipo, era um carrinho normal assim, nada demais,

**Henrique Luiz Sousa:** Mhm.

**Guilherme Malinski:** sabe? Roubaram a moto dele também um tempão depois também mesmo jeito roubaram o portão, levaram a moto mesmo jeito.

**Ronaldo Dias:** M.

**Guilherme Malinski:** Vai, boa. Bora então, galera. Galera, rapidamente aqui, só para dar um recap aqui. Então, eh, a Tati comentou ali que a gente vai começar a olhar já pra home, né, pro modernização de arquitetura. E vai ser um primeiro perfil lá que vai ter é um tal de perfil premium lá, só que ele não existe ainda. Parece que é o novo perfil lá que a Rebeca tá querendo mapear para passar de home, né? Que é um perfil que tem menos coisas para serem feitas, que é um perfil de cliente solteiro, não tem que, não precisa ajustar nenhuma cláusula específica dentro do contrato, que daí é a partir de alguns estados.

  
  

### **00:12:36**

  

**Guilherme Malinski:** Mas a partir disso, a gente queria só só vou passar rapidamente aqui como que funciona ali hoje, pra gente ver aqui como que a gente consegue mapear os esforços que a gente vai ter que ter aqui em conta, que você tá pensando nesses novos perfis que vão passar, tá? Mas lá também tem o MDO, igual tem ali em alto, que é onde a galera preenche algumas informações ali do cliente. Do MDO, ele vai lá pro contratitas. No contratitas, ele faz a comunicação ali com a Oxi e também preenche algumas informações ele que também vão ser enviadas ali pra API da Ox para ver se vai poder aprovar aquela minuta que foi criada ou se vai ter que ter algum ajuste feito. E isso quem devolve normalmente é a Ox, né, que é a bancarizadora lá do de home. Beleza? Tem também o minutador que é onde todas as informações vão ficar lá. Então eu entendo que esse aqui é o sistema principal lá hoje de de home, que é onde todas as informações vão se juntar, tanto do MDO quanto do Contratitas, elas vão passar lá pro minutador também.

  
  

### **00:13:36**

  

**Guilherme Malinski:** Então, minutador ele tem todas as informações que tem no MDO e mais algumas lá que vão ser preenchidas e é aonde hoje gera o documento, né, o PDF documento da do contrato ali daquele cliente, né, da minuta mesmo que aquele cliente depois vai assinar junto com a ficha que é gerada também do MDO ali para ele poder assinar. Beleza? Aí o minutador tem todas essas informações lá hoje. E aí a gente tem também o analisador que ele disponibiliza outros documentos pra gente. Um deles vai ser análise de o relatório de crédito ali, né, que rodou daquele cliente e essa tabela de amortização, que é um dos documentos que aquele cliente vai ter que assinar. Beleza? Aí, passando um pouco por isso aqui, a gente tem alguns problemas aqui que já dá para serem resolvidos também, aproveitando essa modernização de arquitetura, que um é esse anu X devedor aqui. Isso daqui é um ajuste no template que dá para fazer, que hoje não existe esse ajuste no template lá, que a gente já manda um padrão lá que a Jéssica me mandou, mas eu não entendi muito bem, eu preciso refinar com ela, mas que a gente já ajusta esse modelo dentro do template, ele já consegue ser corrigido pros próximos casos lá e esse problema ele não existe mais.

  
  

### **00:14:50**

  

**Guilherme Malinski:** O outro é esse aqui da data do contrato na CCI. Algumas alguns cartórios eles pedem especificamente que a gente assine na frente com a data da CCI na frente da assinatura daquele cliente. Eu não sei muito bem o requisito que isso acontece, mas ela falou que se não tem isso daqui acaba voltando lá. Então é muito esquisito de ver esses casos aqui.

**Ronaldo Dias:** Mas acho que esse poderia estar em todos, na verdade.

**Guilherme Malinski:** Isso. Esse daí esse podia estar em todas as os templates de contrato que já resolveria o problema para todos os cartórios. Não precisaria criar uma variável para, ó, se for esse cartório tem que ser na frente. Então, ela já comunicou comigo que se fosse um padrão aqui na no template já poderia servir para todos. Beleza? E aí o IK que a gente ia olhar, mas como paraa nova arquitetura o primeiro perfil não vai ter o IKE, a gente não trataria esse cara aqui. Aí a gente tava tentando ver aqui como que a gente consegue avançar aqui nesse tema pra gente poder investigar, porque a gente tinha feito uma proposta, mas era pra antiga arquitetura de home.

  
  

### **00:15:50**

  

**Guilherme Malinski:** E dado que a gente já vai começar com Nova Arquitetura, acho que era legal a gente olhar só pra nova arquitetura mesmo para rodar esse primeiro perfil, que é o que a gente tem como aposta ali que a Tati vai montar, né, de de estratégico para home, que eu acho que é um ou de 1 a 5% que ela tava vapeando lá no imperson. Mas a gente queria ver aqui como que a gente consegue ver aqui, aonde que a gente vai precisar se preocupar aqui pensando em contracts, né? Hoje a comunicação que é feita lá com o bancarizador é o contratitas que faz ali, né, com a Ox. A gente quer ver se orquestração que vai cuidar desse dessa comunicação aqui, né, a partir do produto ou se vai ser alguma coisa feita aqui por contrax, o que que a gente vai precisar olhar. E se todas essas informações do minutador elas vão ir pra lapis, né, a gente vai ter que ter outro outro formato para receber essas informações, né, lá em Contrax. a gente olha paraa LAAP hoje pra gente poder preencher os templates do contrato ali, né?

  
  

### **00:16:48**

  

**Guilherme Malinski:** E o analisador também é um outro sistema que eles tem lá, né? Que esse analisador é um é um sistema requisito ali para poder também depois gerar o documento e gerar os links paraa assinatura ali, né? Então não sei se vocês já chegaram a olhar lá, Ronaldo, um pouco mais no detalhe, você que tem mais contexto de home, não sei até quando, atéonde a gente consegue já começar algum estudo aqui do lado de cá, tá?

**Ronaldo Dias:** Ainda não vi.

**Guilherme Malinski:** Tá? Porque aqui a gente tinha até feito aquela primeira proposta pra antiga esteira de home, né? Pra gente tentar passar um primeiro perfil lá,

**Ronaldo Dias:** Uhum.

**Guilherme Malinski:** só que daí a gente se meio que ia se virar lá para tentar buscar as informações, né, de onde elas estão vindo para poder preencher os templates, né? Só que daí agora com a nova arquitetura a gente queria ver como que elas estariam, se a gente já tem alguma ideia disso, né? Mas já que a gente

**Ronaldo Dias:** Tanto que pro caminho crítico de agora eu tô considerando seriamente que a gente não vai conseguir ponta a ponta aqui diz em autoecity na nova esteira de home.

  
  

### **00:17:50**

  

**Ronaldo Dias:** Então, muito provavelmente a gente vai até um certo ponto de esteira e deriva paraa antiga, porque tem muita coisa para resolver e um tempo curto, né? Mas eu acho que nada não impede que a gente tenha que avançar aqui para estar apto para poder virar isso pro para este nova, tá?

**Aurelio Saraiva:** É, eu eu tinha conversado esse ponto também com com o Ronaldo, acho que eu já tinha conversado com outras pessoas também. Eh, essa parte do minutador, ela é é complex complexa para caramba, assim, é um trabalho provavelmente aí de no mínimo um quarto aí, né, para começar a ter alguma coisa, sabe? Eh, então assim, na nova arquitetura, muito provavelmente a gente deve tentar ao máximo, a partir do momento da contrato, seguir com seguir com minutador, né? E mesmo que tenha um processo manual ali de fazer algumas coisas, né? Eh, claro, tem que dar uma olhada aí com relação a às dependências com core, né, e tudo mais. Isso talvez deveria ter sido eliminadas, né? Mas só eu acho que para trazer aqui, né, que eh a gente não precisa correr tanto com a solução de contract, tá?

  
  

### **00:19:04**

  

**Aurelio Saraiva:** Eh, porque muito provavelmente a gente vai seguir comoador aqui na nova arquitetura eh em paralelo, tá? Em paralelo, enquanto vocês estão trabalhando aqui da com as novas soluções aqui, tá? que eu acho que tem muita coisa para fechar aqui e eu acho que a gente não vai conseguir fechar isso para ter um contrato em produção em em no mínimo um quarter, se a gente quisesse, tá?

**Guilherme Malinski:** E pensando que vocês usariam minutotador aqui num primeiro momento para ir avançando em outras etapas ali, né, que home tem uma estra é bem bagunçada mesmo. Eh, a gente seguiria depois em algum momento a mesma estrutura ali que auto segue também de das informações estarem toda na Lapia, a gente receber da Lápia para preencher esses templates ou a gente tem outra abordagem para home também.

**Aurelio Saraiva:** Não, a mesma a mesma abordagem, tá? Ou seja, ah, os dados vão estar 100% na LAP, 100% em person, 100% em asset, né? Eh, a gente tem que ver se a gente vai ter alguma exceção de algum dado que a gente não saiba ainda fora desses componentes, né?

  
  

### **00:20:11**

  

**Aurelio Saraiva:** A princípio talvez não, tá? Eh, mas a princípio é exatamente igual a Auto tá tá aqui. Eh, o ponto é só da enviar LAAP para BSP Contract. Em vez de enviar para BSP contract, eu vou eu vou enviar pro homem lutador seguir ali um contrato manual, tá? Eh, a gente tem que ver a estrutura de eventos deveria eh modificar essa estrutura aqui para para ter alguns eventos muito parecido com BSP contract, né? A gente tem que simplificar aqui o processo de adoção depois, tá? Mas só para, eu acho que também para para clarificar que dá para você seguir em paralelo com a solução de ler os dados da BSP Contract da da de long, né, para seguir com a solução, né?

**Renato Filippelli:** Eu tenho uma dúvida. Eh, hoje não tá em plataforma, né? Será que a gente deveria então atacar a normalização desses dados na em asset primeiro ou a gente que é uma dependência, né, para contracts? Eh, eu não sei. Acho que na minha sensação, acho que o esforço deveria a gente focar em normalizar os dados de home nas plataformas e depois avançar para conter.

  
  

### **00:21:26**

  

**Renato Filippelli:** Se não se faz sentido.

**Ronaldo Dias:** Tá. Acho que das entidades é a que tá mais mais atualizada em home, na verdade.

**Renato Filippelli:** É mentira, é menos um ô Ronaldo, porque é V0, né? A ideia é a gente usar V1.

**Ronaldo Dias:** Ah, sim. Tá perfeito.

**Aurelio Saraiva:** Não,

**Renato Filippelli:** Pesarou ele.

**Aurelio Saraiva:** vez é, mas mas eu acho que a a estrutura de dados de asset é, por mais que ela tá na VER, tá? Como ela tá sendo usada para um único produto e ela tá sendo usada h um bom tempo, né? Eh, muito provavelmente talvez a estrutura de dados que toma V0 a gente porte para V1 se ela fizer sentido, tá? E por de qualquer forma eu concordo com você, tá Renato? A gente vai ter que até o momento da do contrato, eu tenho que dar com os dado 100% normalizado em em asset também, tá? Isso é para requisito, tá? Nem que nem que a gente pegue a estrutura de dados da V0 e replique ela para V1 se ela tiver fazendo sentido, tá?

  
  

### **00:22:16**

  

**Aurelio Saraiva:** Se ela for uma uma bagunça de de coisas que sem sentido, a gente não vai portar do jeito que tá,

**Renato Filippelli:** É,

**Aurelio Saraiva:** tá?

**Renato Filippelli:** a gente já sabe que é uma bagunça, tá?

**Aurelio Saraiva:** É isso. Então a gente precisa organizar e tentar ver isso, porque isso é pré-requisito pro começo da esteira, tá? Não só pro final, tá? Porque sem isso aí a gente não vai conseguir rodar política, rodar outras coisas aí,

**Ronaldo Dias:** Vai ser,

**Aurelio Saraiva:** porque a gente vai precisar consumir isso do dos serviços.

**Ronaldo Dias:** vai ser tudo em cima do de person asset do application.

**Renato Filippelli:** Só dando recap,

**Aurelio Saraiva:** Sim.

**Renato Filippelli:** desculpa, Ronaldo, acho que você, a gente teve uma agenda, o Edu Costa trouxe na visão de asset, a gente até compartilhou ali,

**Ronaldo Dias:** Aham.

**Renato Filippelli:** e já tem até um estudo de como é o V0 de home e lá tem metragem de apartamento

**Ronaldo Dias:** Hum.

**Renato Filippelli:** assim para você ver.

**Ronaldo Dias:** Mas precisa,

**Renato Filippelli:** Não, beleza? A gente precisa entender se precisa e como a gente evolui eh essa desnormalização

  
  

### **00:23:01**

  

**Ronaldo Dias:** precisa.

**Renato Filippelli:** numa estrutura mais eh organizada.

**Ronaldo Dias:** Угу.

**Renato Filippelli:** Por exemplo, isso também tinha em em automóvel qualquer quantas portas tinha o carro, né? V0, sabe? Pelo que o Edu trouxe. Então, a gente precisa entender minimamente os dados que a gente vai precisar da de AC X da garantia pro fluxo, né? E qual que é a ideia? O ATV VV1 ele é um ele não é um um balde de dados, ele é mais estruturado. Então a gente precisa normalizar isso, entender eh como a gente coleta essas informações, se vai ter fornecedor ou se vai ser via consultor, que é um uma opção também.

**Ronaldo Dias:** É, eu acho que para home boa parte vai ser via operação, formalização, vai o equivalente à formalização de home,

**Renato Filippelli:** Всё.

**Ronaldo Dias:** porque não existe um birô eh para obter dados.

**Guilherme Malinski:** lá não tem nem crivo, né?

**Ronaldo Dias:** Não, crio como ferramenta tem.

**Guilherme Malinski:** Mas com política igual a gente tem, não tem, né? Tipo biometria.

**Ronaldo Dias:** Yeah.

**Aurelio Saraiva:** Eh, Okay.

**Guilherme Malinski:** Documentoscopia não tem, acho lá.

  
  

### **00:24:01**

  

**Ronaldo Dias:** Não, não, isso não tem para análise de crédito,

**Guilherme Malinski:** Ah, tá.

**Ronaldo Dias:** tem para para outros cenários,

**Aurelio Saraiva:** Sì.

**Ronaldo Dias:** mas provavelmente vai ser um preenchimento, porque os dados que estão ali no do asset, eles são dados que alguém capturou da matrícula, alguém capturou de uma capa de PTU, eh veio de um laudo de vistoria, mas é tudo imputado de de forma humana, tá? Não tem um, hoje, pelo menos hoje, não existe um fornecedor que a gente bate, tipo, um uma molara, uma FIP, alguma coisa, e pega algumas informações, né, para para home.

**Renato Filippelli:** Aí, por exemplo, e essa questão que precisa ter a metragem em que em que em que parte do processo, né? Acho que vale a gente também entender.

**Ronaldo Dias:** É,

**Renato Filippelli:** Às vezes é só lá na frente com a Ox, não sei. M.

**Ronaldo Dias:** não, não é antes. Eh, isso é usado principalmente já mais do topo para precificação automática do imóvel. Se a gente for fazer vistoria, eh, o a física, a pessoa vai lá e garante a medida do imóvel.

  
  

### **00:25:05**

  

**Ronaldo Dias:** Mas se a gente for fazer remota, essa é uma das variáveis que entra no momento do cálculo da precificação automática, tá?

**Guilherme Malinski:** Mas pro contrato ela Não vai,

**Ronaldo Dias:** Tipo um rin presumido,

**Guilherme Malinski:** né? Eu não lembro dela aparecendo.

**Ronaldo Dias:** não sei dizer no contrato.

**Guilherme Malinski:** Eu acho que eles tiram uma print lá da matrícula e ela gera junto no documento lá do contrato daquele cliente. Aí aparece lá, se eu não me engano, a matrícula, né, que daí tem lá o a medição do terreno, uns negócios assim informando lá. Eu acho que é a única informação, mas ela passa como imagem lá pro contrato.

**Ronaldo Dias:** Aí que para essa parte de o pessoal chama de AVM, que é essa parte do laudo, eu não vou lembrar de cabeça todas as variáveis, tá? Mas você precisa do metragem. eh número de dormitórios, eh ano de construção. Então são alguns dados que são mais especí específicos porque isso interfere diretamente no no modelo de cálculo, tá? Então mas obviamente vale uma uma revisão ali. Que ele tá mais atualizado é porque as outras entidades de home elas são muito magras.

  
  

### **00:26:04**

  

**Ronaldo Dias:** Person talvez tenha algum dado a mais, mas não vai ter tudo. LAP vai ter muito pouca informação. o asset de teoria era o que estava mais preenchido, principalmente porque a tarefa que faz a vistoria e o laudo, que é o que enriquece mais eh a estrutura de em home, ela escreve já por padrão então querendo ou não, tem um tem um pouco mais de informação M.

**Renato Filippelli:** É, eh, assim, eu vejo que se a gente o pensando em paralelizar assim o todo a a nova arquitetura de home,

**Guilherme Malinski:** M.

**Renato Filippelli:** né, eu tentaria gerar maior esforço agora nessa parte de asset pra gente fechar essa casinha que aí fica mais claro até os próximos passos, sabe? A minha sugestão é a gente tentar fazer isso aí, juntar forças, não sei, times. Não tô colocando barreiras de times, mas acho que falando do da nova arquitetura de home, esse seria nosso foco.

**Ronaldo Dias:** Tá,

**Aurelio Saraiva:** É,

**Ronaldo Dias:** Vamos.

**Aurelio Saraiva:** eu se eu eu colocaria um esforço aí, tá, Renato, nesse ponto que você comentou, tá? Mas eu não me aprofundaria tanto em analisar todos os dados, tá?

  
  

### **00:27:12**

  

**Aurelio Saraiva:** Eu analisaria só a estrutura básica em termos de asset, né? Eh, que de forma que ela pudesse ser extensível, né? E a gente for cadastrando as criando as informações em asset à medida que a gente for precisando na esteira, assim como a gente fez com auto, tá? Porque se a gente fizer um esforço agora, vamos mapear tudo que tem lá dentro lá e perguntar pra operação, a operação vai dizer: "Tudo é importante e tudo é preciso, sabe?

**Ronaldo Dias:** E às vezes não.

**Aurelio Saraiva:** Só que só que não é o que a gente quer. Então a gente sabe o básico que a gente precisa. Então eu vou começar pelo básico. Preparamos a estrutura para suportar o crescimento de dados, né? E a gente evolui conforme a gente avança na esteira em si, tá? Eu só separaria um pouco aí essa essa estratégia, tá? Всё.

**Renato Filippelli:** Да.

**Henrique Luiz Sousa:** Bom, eh, pensando um pouco do lado de contracts, vocês acham que faz sentido a gente partir ali da do ponto de assinatura do contrato?

  
  

### **00:28:09**

  

**Henrique Luiz Sousa:** De repente a gente olhar para para dentro desse perfil que o Gui comentou, olhar pro pro modelo já fechado desse do contrato, né? E vamos a primeira versão, a gente de repente até pensar em receber essas as informações necessárias via API e gerenciar primeiro o ciclo de vida ali de assinatura dele e aí depois a gente pensa ir pensando em expandir e mover esses dados para pra Lap como como fonte. Eu eu sei que a gente ia voltar um pouquinho pro que era contracts antes, né? Mas eh só pensando assim se não seria interessante a gente ter essa estratégia de eh garantir já a assinatura, pelo menos para esse perfil. Eu

**Guilherme Malinski:** Depois que a minuta final foi gerada ou ainda antes de gerar essa minuta final, você fala, Henrique, da gente gerar o documento final.

**Henrique Luiz Sousa:** diria pra gente partir mesmo documento final, começar só com a assinatura, né? Pô, o documento final já na estrutura que ele ele tá hoje já tá todo preenchido, tá tá no ponto de assinar.

  
  

### **00:29:27**

  

**Henrique Luiz Sousa:** Então, ao invés deles fazerem aquele fluxo eh antigo, né, eles passam por contracts. Contracts eh garante ali a o preenchimento desse do template já nesse nesse momento, chama o serviço de assinatura e completa, né?

**Guilherme Malinski:** É esse daí eu acho de da minuta final da gente é muita informação, hein? É bastante coisa para preencher esse esse template final.

**Henrique Luiz Sousa:** Mas você já teria tudo disponível. né?

**Guilherme Malinski:** Aonde?

**Henrique Luiz Sousa:** Em em home, né?

**Guilherme Malinski:** Mas dá uma plataformizada, né? É o que o pessoal falou. Aí a gente puxaria manual lá do Quando não salva em plataforma, salva no core. É isso que a gente fala? É, né? Aí salva lá no core home as informações. É isso?

**Aurelio Saraiva:** Isso não vai salvar nada no C home mais. Tá,

**Guilherme Malinski:** Não. Sim,

**Aurelio Saraiva:** então vai.

**Guilherme Malinski:** mas hoje tá lá, certo?

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** O que não tá em plata.

**Aurelio Saraiva:** E isso hoje hoje tá lá.

  
  

### **00:30:21**

  

**Guilherme Malinski:** Tá. Então,

**Henrique Luiz Sousa:** ja.

**Guilherme Malinski:** pelo que eu entendi, só asset mesmo tá mais atualizado lá com com os dados lá, que daí vai ter a revisão, mas o restante é desatualizado, né? Person, sei lá, as outras informações lá não tem nada na lap,

**Henrique Luiz Sousa:** Mhm.

**Aurelio Saraiva:** Sim,

**Guilherme Malinski:** né?

**Aurelio Saraiva:** sim.

**Guilherme Malinski:** Nada.

**Aurelio Saraiva:** Mas, mas quando a gente tá falando da solução nova, a gente vai pegar tudo aí de plataforma, né? Aí, né? Não, a gente vai pegar a data do cor,

**Ronaldo Dias:** Так.

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** né?

**Henrique Luiz Sousa:** É, aí já teria que tá já teria que tá tudo na lap então para para fazer, né?

**Aurelio Saraiva:** Uhum. Isso não, mas eu acho que tá tudo na lap é o mesmo processo. Assim, se chegou até o final eh até o final, tá? teoricamente deveria ser o suficiente tudo que chegou na Lap até o momento da assinatura do contrato, né, deveria ser ser o suficiente para gerar o contrato, tá? Eu acho que a maior dúvida aqui é exatamente a é os roteadores dentro de minutador ali para diferentes tipos de contrato, diferentes tipos de situação, tipo o contrato muda de um estado pro outro, né?

  
  

### **00:31:15**

  

**Aurelio Saraiva:** Eh, e várias condições ali que vai mudando com com tempo. Aí a gente tem cenários aqui que eu preciso eh de certificado digital, que é é outro cenário, ou seja, click por si só não resolve daquele jeito, daquele formato.

**Guilherme Malinski:** Ah,

**Aurelio Saraiva:** Eh,

**Guilherme Malinski:** ela tem,

**Aurelio Saraiva:** e não não,

**Guilherme Malinski:** ela aceita.

**Aurelio Saraiva:** ela ela ela tem, mas a gente vai precisar ajustar o workflow. Nosso workflow hoje não tá preparado para ter o certificado digital do cliente,

**Guilherme Malinski:** Ah, tá,

**Aurelio Saraiva:** sabe?

**Guilherme Malinski:** entendi.

**Aurelio Saraiva:** Ou seja,

**Guilherme Malinski:** Aham.

**Aurelio Saraiva:** eh, o buraco um pouco mais embaixo, né, em termos de processo de assinatura. né? Então, por isso que assim, eu seguiria com a estratégia, eh, segue,

**Guilherme Malinski:** Eu

**Aurelio Saraiva:** né, com B contra modelo, mas eu acho que a gente também vai ver uma forma de como é que eu uso o menutador de jeito que tá hoje, né, né, que eu acho eu acho que tem muita coisa em ali e poderia poderia bloquear, né, a gente lançar home, tá?

  
  

### **00:32:10**

  

**Guilherme Malinski:** fiquei com dúvida. Esse daí do certificado digital que você falou que hoje a gente não consegue receber. Eh, eu sei que lá em home, só para explicar esse esteiro ali, para quem não não sabe, aí o consultor mesmo, ele pergunta pro cliente lá se ele já tem o certificado digital dele. Se ele não tem, a gente dá um para ele de cortesia lá de alguma das nossas certificadoras lá, que daí é a safe web e tem a valide, se eu não me engano. São as duas que a gente tem lá para home. Cliente aceita lá, beleza? Quando chega na etapa do contrato lá que ele vai assinar, ele assina com esse certificador, com esse certificado digital dele, que daí já é instalado no próprio celular ou no próprio computador dele, né? Ele meio que já sobe automático lá. A gente precisa receber esse certificado digital. Não entendi o que você falou lá,

**Aurelio Saraiva:** Não,

**Guilherme Malinski:** que a gente não tem como.

**Aurelio Saraiva:** não, não. Eu não, eu não sei.

**Guilherme Malinski:** Você falou que a Clixai não tá preparada.

  
  

### **00:32:56**

  

**Aurelio Saraiva:** A questão é que o que O que eu tô eu tô dizendo que assim,

**Guilherme Malinski:** É só tô tentando enxergar aqui.

**Aurelio Saraiva:** o nosso fluxo talvez não esteja preparado para isso, tá? A gente começa ter que pegar e colocar eh assinatura eh digital ali no fluxo que a gente tem atualmente BSP. Talvez ele não esteja preparado, talvez a gente tem que escutar end point novo, tenha que mudar a configuração específica na CRN, talvez BSP contract deveria ter informação de que a assinatura é via certificado e não via e-mail. Então assim, tem uma eh existe uma questão aqui que a gente eh isso não tá desenhado ainda em BSP contract,

**Henrique Luiz Sousa:** Eu

**Aurelio Saraiva:** tá? É isso que eu tô dizendo.

**Guilherme Malinski:** quer falar alguma coisa, Henrique?

**Henrique Luiz Sousa:** ia só comentar que naquele documento que que fez que tem a análise lá dos dos fornecedores de assinatura, diz que tem uma ressalva, né, com relação a click, que é eles permitem a assinatura via extensão web PKI que top, né? E aí só não sei se você chegou a a se aprofundar se se isso atenderia, né, para como forma de assinatura ou se precisaria de outros métodos também para assinar.

  
  

### **00:34:08**

  

**Guilherme Malinski:** O que que é esse formato aí?

**Henrique Luiz Sousa:** Quem então ainda não conheço bem também, mas eu acho que pode ser um ponto que de atenção pra gente ao pensar em em usar click signs. Só coler o link do documento aqui também.

**Aurelio Saraiva:** Ja. E outra coisa, a mas a click é é outra, né? Inclusive, né? Não é a mesma clic nossa, né?

**Guilherme Malinski:** Oi.

**Aurelio Saraiva:** É outra click de home, né?

**Guilherme Malinski:** lá é registradores que chama deles, registradores ou r que eles usam lá para gerar as assinaturas dos documentos e receber essa assinatura por certificado digital do cliente.

**Aurelio Saraiva:** Não, mas o Mas a gente Mas aí home hoje usa click. Não,

**Guilherme Malinski:** Não, não usa lá não.

**Aurelio Saraiva:** não uso.

**Guilherme Malinski:** Lá é esse registradores mesmo, ele é grátis, ele é do governo lá parece. É gratuito mesmo, uma bosta de verdade. Só cai toda a agenda que eu puxei, ele só tava off. Inacreditável.

**Aurelio Saraiva:** E

**Guilherme Malinski:** E aí é assim que eles geram lá as assinaturas por ordem também tem sistema de ordem de assinatura lá também.

  
  

### **00:35:18**

  

**Guilherme Malinski:** E lá que ele ele assina certificado com certificado digital, né,

**Aurelio Saraiva:** não precisa. É, e a gente pode migrar para aquele que sa nenhum problema.

**Guilherme Malinski:** cara? Então, o Henrique trouxe esse ponto, eu não sabia disso daí, mas eu já vi lá sim com a com o pessoal da Click Science sobre assinar com certificado digital. Eles permitem sim a gente assinar, só que eu não sei o método agora, cara. Pelo que eu vi aqui, é o que o Henrique falou mesmo, é necessário ter instalado esse web PKI no desktop do cliente, no computador dele, para que seja para que suporte a assinatura com certificado digital no computador. Se não tem, o cliente precisa instalar e seguir as instruções ali para poder finalizar. Aí eu não sei se hoje lá esse ONR ele permite o cliente assinar pelo celular. Não faço nem ideia como que é isso. Eu vou precisar revisar esse fluxo aí. Foi até bom vocês ter levantado esse ponto porque daí eu já falo lá com a galera de

**Aurelio Saraiva:** Uhum.

  
  

### **00:36:13**

  

**Guilherme Malinski:** novo. Mas aparentemente só dá para assinar com certificado digital na Click quando é desktop. Tem esse bagulho instalado aqui, esse webpir aqui.

**Aurelio Saraiva:** Beleza. É, eu acho que aqui isso só corrobora um pouco o ponto que eu trouxe ali, né?

**Guilherme Malinski:** Sim.

**Aurelio Saraiva:** Eu acho que a gente precisa seguir em paralelo e eu acho que a gente precisa fazer mais estudos em cima de de contract, né, para entender todos os cenários realmente que para suportar até mesmo até mesmo o modelo mais básico de de cliente da de homem.

**Guilherme Malinski:** Ah, uma coisa que é boa que eles aceitam as nossas certificadoras lá. Então acho que a gente não teria nem problema com elas, que é a valide a safe web lá também, né? Então é as mesmas que o registrador aceita, só que esse modelo aqui do desktop ele me preocupa bastante, né? Porque acho que se tiver a biometria, a documentoscopia, o cliente não vai tá fazendo via desktop, eu acho, né? A esteira dele lá. Então não sei. Hoje até um problema.

  
  

### **00:37:10**

  

**Guilherme Malinski:** Hoje um problema não, né? Hoje até o menor volume é o cliente que tá pelo desktop, né? Acho que a maioria sempre pelo celular, né? e segue na esteira ali.

**Aurelio Saraiva:** também

**Guilherme Malinski:** E Romeu, eu não sei. Você sabe, Ronaldo?

**Ronaldo Dias:** Eu acho que também o tráfego acho que é maior no celular. Não muda tanto não.

**Henrique Luiz Sousa:** Eu

**Aurelio Saraiva:** que a pessoa eh assina o contrato da casa dela pelo celular.

**Ronaldo Dias:** Não. Se ela assina pelo celular, eu não sei. Mas o tráfego geral do site é pelo pelo celular. É que é que na verdade nós somos nós somos uma bolha. Muita gente não tem mais computador em casa.

**Henrique Luiz Sousa:** sou da geração antiga, não consigo fazer nada pelo celular.

**Ronaldo Dias:** Coisa mais importante,

**Henrique Luiz Sousa:** Tem preciso do meu computador.

**Ronaldo Dias:** eu também preciso do meu computador, mas as pessoas não não necessariamente tem computador em casa, principalmente público um pouco mais velho, que é o público de homect, né? Quem tem quem tem imóvel já é uns 40, 50, se não trabalha com tecnologia, às vezes só tem um celular, um tablet mesmo.

  
  

### **00:38:11**

  

**Ronaldo Dias:** Mas eu não sei como é que é o fluxo de assinatura, tá? Aqui eu só sei o topo de funil e a experiência de navegação mesmo. Aí a major literou.

**Renato Filippelli:** É, eu acho que a gente a gente precisa dar um zoom nessa parte, né, para entender como é hoje. E aí avaliar até com a Click Signo de como a gente encaixa esse processo. Acho que o que o Henrique trouxe e o Aurélio confirmou nessa parte é super válido.

**Guilherme Malinski:** Então, boa. Tava só dando uma olhada aqui na doc de novo, mas depois eu vejo com mais atenção aqui para ver qual que vai ser o ponto de atenção aqui na Clicksin. Aí a gente já tava até olhando os fornecedores também.

**Aurelio Saraiva:** Ja.

**Guilherme Malinski:** Qualquer coisa a gente pode tentar começar a estudar algum outro mais focado para home também. A gente já tem algumas coisas para cá pra gente fazer, né, para permitir outro fornecedor que a gente precisa puxar. E aí a gente já consegue até olhar para outro também, caso a Click Science seja um blocker aqui dado perfil de esteira, né, que é mais mobile ali do que o desktop mesmo.

  
  

### **00:39:32**

  

**Renato Filippelli:** É, eu tentaria entender qual que ela tá mais perto de ambos os modelos,

**Guilherme Malinski:** Uhum.

**Renato Filippelli:** né? Talvez mais perto até de fato da gente conseguir usar e ser um fornecedor que a gente usa.

**Guilherme Malinski:** Uhum.

**Renato Filippelli:** E acho que em paralelo a gente splitar também para várias volta dos fornecedores.

**Guilherme Malinski:** Boa. Perfeito.

**Renato Filippelli:** Mas aí que o Orlio comentou, BSP contrax gerenciando certificado, então acho que é mais entender qual sa como que a gente faz esse processo. Acho que ela nos ajuda pra gente entender como desenha na na solução também.

**Guilherme Malinski:** Tá

**Aurelio Saraiva:** É, e dá uma validada com a Ox também, tá? Eh, ox, o nome é isso,

**Guilherme Malinski:** ox.

**Aurelio Saraiva:** né?

**Guilherme Malinski:** Isso. A bancarizadora.

**Aurelio Saraiva:** É, só dá uma olhada com a Ox ali, ver se eles não tem problema com a Clix, tá? Não, às vezes, às vezes, cara, às vezes ele só aceita,

**Renato Filippelli:** A gente tá fazendo,

**Aurelio Saraiva:** por exemplo,

**Renato Filippelli:** né? Perfeito.

**Aurelio Saraiva:** é, às vezes tá fazendo, por exemplo, às vezes ele não aceite, por exemplo, uma movimentação desse volume de dinheiro com contrário ver aquilo que sa, sabe?

  
  

### **00:40:31**

  

**Aurelio Saraiva:** Só aceita o que é do governo por questões assim de eh jurídic às vezes, tá?

**Renato Filippelli:** Bom ponto.

**Aurelio Saraiva:** Eu só aparece o double check, tá?

**Guilherme Malinski:** Nossa,

**Ronaldo Dias:** Ah,

**Guilherme Malinski:** inacreditável.

**Ronaldo Dias:** vai ficar aqui.

**Guilherme Malinski:** Imagina os cara barra nós, pô. Porque é da click que sai, né? Imagina. Isso pode acontecer mesmo.

**Ronaldo Dias:** Ele pode acontecer.

**Aurelio Saraiva:** Não é é possível.

**Guilherme Malinski:** Então,

**Ronaldo Dias:** O dinheiro sai da conta deles.

**Guilherme Malinski:** caraca.

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** Tá.

**Ronaldo Dias:** tu tem que tem que combinar o jogo com eles, realmente, tá?

**Renato Filippelli:** E até ver com ele se ele tem alguma solução para isso,

**Aurelio Saraiva:** É,

**Renato Filippelli:** né? Quem sabe?

**Aurelio Saraiva:** é até porque eu,

**Ronaldo Dias:** Talvez eles já usam alguma coisa diferente.

**Aurelio Saraiva:** né, vamos como, né, o modelo de assinatura Clixide com com os toquezinhos ali, né, ela é totalmente questionável no mundo, né?

**Guilherme Malinski:** Beleza. Lá em home eles assinam eh manualmente lá também.

**Renato Filippelli:** Nej.

**Guilherme Malinski:** Você viu, ô Aurelio?

  
  

### **00:41:16**

  

**Guilherme Malinski:** Essa esteira lá. Essa daí vai ser legal.

**Ronaldo Dias:** Tem assinatura física.

**Guilherme Malinski:** p\*\*\*\*, é 5% só. Levantei o volume hoje da de esteira assim, né? Tipo 5% de, acho que é 200 e poucos contratinhos por mês, assim, numa média, nos últimos 3 meses que eu puxei, é 5% desse volume que acaba sendo presencial, né? Contrata correspondente, vai lá na frente do cartório junto com o cliente, assina, manda por correio, depois lá, não sei,

**Aurelio Saraiva:** Ah,

**Guilherme Malinski:** é um esquema muito louco.

**Aurelio Saraiva:** era assim, o alto também no começo e mandava contrato físico,

**Guilherme Malinski:** Era também assim?

**Ronaldo Dias:** passado era desse jeito.

**Guilherme Malinski:** Ah,

**Aurelio Saraiva:** a gente tinha um estoque lá de arquivos gigantesco de contratos, né?

**Guilherme Malinski:** caraca.

**Aurelio Saraiva:** Eh,

**Henrique Luiz Sousa:** Meu Deus.

**Aurelio Saraiva:** mas aí você vai descobrir que esse 5% que passa via assinatura manual representa 80%

**Henrique Luiz Sousa:** Eu

**Aurelio Saraiva:** do da originação.

**Guilherme Malinski:** Que doideira, cara.

**Ronaldo Dias:** É porque às vezes é um ticket muito alto,

**Henrique Luiz Sousa:** ia perguntar,

**Ronaldo Dias:** né?

  
  

### **00:42:04**

  

**Henrique Luiz Sousa:** né? Eu ia perguntar se tinha um motivo,

**Ronaldo Dias:** Home tem uns tickets muito concentrados.

**Henrique Luiz Sousa:** né? É o ticket mais alto que é o motivador para ir assinar fisicamente.

**Ronaldo Dias:** Não sei,

**Henrique Luiz Sousa:** Não.

**Aurelio Saraiva:** Não sei.

**Ronaldo Dias:** não sei dizer.

**Aurelio Saraiva:** Vai vale vale identificar também, tá? Ver se ele não tem regra.

**Ronaldo Dias:** É porque o ticket médio de Roma é uns 200 e poucos mil, 250.000, mas tem operação de, sei lá, milhões.

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** Aí não sei qual que é o modelo de de cada um.

**Guilherme Malinski:** Boa. Ô Renato, aí só me ajuda aqui para para mim entender aqui os próximos passos. Então aqui é mais a gente voltar aqui, mapear certinho primeiro em referente a click sign aqui para ver se como que a gente aceitaria a certificadora digital, entender esse fluxo aqui e a gente não consegue avançar muito pelo que eu entendi em mapear variável o que que a gente estaria recebendo de home ou não, porque a gente vai demorar a chegar nesse fluxo com nova arquitetura, né?

  
  

### **00:42:56**

  

**Aurelio Saraiva:** Ja.

**Guilherme Malinski:** Então é organizar contracts mesmo num primeiro momento, né? Acho que entender aqui o que que a gente teria que ter como responsabilidade, tent dado que home vai passar para cá em algum momento, né? Uma delas vai ser a clicks, se a Click não for aceita, outra. Enfim, essa comunicação com a Ox aqui também lá é bem esquisito assim, né? Tipo, eles fazem primeiro o envio da minuta revisão paraa Ox, se a Ox aceitar, aí eles geram uma minuta final, que é o contrato final, que é esse que vai ir pra assinatura, que também é enviada pra Ox depois, né, para ver se tem algum outro ajuste que eles pedem, né? Aí eu não sei se essa comunicação também a gente teria que se atentar do lado de cá, se seria orquestrador, mas é outro ponto que a gente teria que ver também,

**Henrique Luiz Sousa:** Ja.

**Renato Filippelli:** É, acho que bom, o do click sign é ver se com o auxx de fato eles aceitam ou qual eh

**Guilherme Malinski:** tá?

**Renato Filippelli:** quais fornecedores a gente poderia usar do lado de conta, se a gente viabilizar no fluxo, eh, acho que pode ser uma avaliação em paralelo com a Click, como a gente usa o certificado.

  
  

### **00:43:58**

  

**Renato Filippelli:** E agora você falou num ponto que a gente não conversou até agora, né? Oxi, quem que vai integrar com ox? Eu entendo isso no escopo da implementação de home, não de contracts. Apesar que contracts entra no meio, porque talvez ele gerencie o contrato assinado, mas é uma integração com da BU, né? Não, não tá relacionado, no meu ponto de vista com contra. Você vai querer ver a opinião de vocês, Aurélio e Ronaldo.

**Aurelio Saraiva:** Eh, é, eu discordo já, tá? É desse ponto, porque se for assim, eh, por exemplo, Auto,

**Ronaldo Dias:** A integração

**Aurelio Saraiva:** Auto tem ali a a integração de Gravame, tem integração de eh de pagamento e no final a responsabilidade é da não seramente cont, né, no caso da parte de bank, né, como solução, como solução para pro produto, né,

**Renato Filippelli:** É, tá lá em Bing,

**Aurelio Saraiva:** independente do isso é isso é que a gente tem bank e tudo mais ali,

**Renato Filippelli:** né? tá lá em banquinho.

**Aurelio Saraiva:** né? Então, eh, estaria ali, Pode ser que não seja com contract, mas não é de não necessaramente é de home, né?

  
  

### **00:45:04**

  

**Ronaldo Dias:** Acho que aqui talvez o paralelo em alto o bancarizador é BSP e aí contract faz a ponte em home o bancalizador é a Ox. Se a gente fosse seguir o mesmo conceito, poderia estar em contes, porque no fim é só um provedor, é só um bancarizador diferente.

**Renato Filippelli:** Mas quem desenvolve a integração com Ax? O banquinho.

**Ronaldo Dias:** Não,

**Aurelio Saraiva:** Não. Não,

**Ronaldo Dias:** hoje contrax passa a bola para para pra bank, que é BSP,

**Renato Filippelli:** Aham.

**Ronaldo Dias:** certo? Seguindo esse mesmo racional, poderia estar aqui com a gente.

**Renato Filippelli:** Mas a gente não cuida desse de pagamento. Gravam tá meio confuso assim esse com as contas.

**Ronaldo Dias:** Ah, não, não. Ah, você tá falando parte liberação,

**Aurelio Saraiva:** aqui

**Ronaldo Dias:** né? Eu tô falando essa integração inicial

**Renato Filippelli:** É, a gente chama um produto de plataforma do Acreditas. A gente não mexe lá, né?

**Ronaldo Dias:** isso aqui é que é que hoje a integração sistêmica com a Oxi, ela é basicamente para passar os dados do contrato dessa minascunha.

**Renato Filippelli:** Então, já existe um serviço

  
  

### **00:46:05**

  

**Ronaldo Dias:** Eh, e é basicamente é uma API deles lá que a gente aciona, né? Uma API, um conjunto de APIs no mesmo paralelo. Para mim é algo muito semelhante com o que a gente faz com com BSP. A parte de desembolso, aí eu concordo com você que acho que aí já é outro ponto, porque aí já não é mais contracts que aí hoje é feito pelo

**Renato Filippelli:** Eh, para mim tá,

**Ronaldo Dias:** banquinho, né?

**Renato Filippelli:** eu acho que não é nem bu nem contra, que talvez teja um terceiro elemento perdido aí no meio que alguém

**Aurelio Saraiva:** É, pode ser que se pode ser que seja Banking ali responsável por isso, tá? mesmo. Que bem que hoje tá podendo SCD, mas talvez eh provavelmente ele deveria gerenciar toda a parte de da XX também, tá? Eh, mas assim, eu acho que independente aí, tá? Eh, vai ser bem difícil a gente fazer a separação do time e delegar isso pro para um time de bem que não existe, tá? Eh, que teoricamente não existe. Então, eu diria que talvez a gente tenha que partir daqui a uma solução, tá?

  
  

### **00:47:02**

  

**Aurelio Saraiva:** Eh, completa em contract, tá? Olha no eh inclusive as integrações que tá faltando aí a gente, beleza, tem as caixinhas ali que precisam ser desenhadas, né, ou criadas. Aí depois a gente vê como é que a gente faz a execução, se a gente consegue um time para fazer isso ou se eh contra acaba assumindo isso

**Ronaldo Dias:** Oh.

**Aurelio Saraiva:** aí ou o time de modernização faz esse ponto aí inicial,

**Guilherme Malinski:** Tá?

**Aurelio Saraiva:** tá?

**Guilherme Malinski:** Então, a partir da desse funil aqui do do contrato que a gente vai precisar cuidar já em contia uma solução estendida ali do que que precisaria fazer, né? Pensando em homem, que daí tem tanto desembolso, Gravame, tem onboarding servicing também que eles fazem lá também. E aí essa essas etapas ali que hoje a gente não não teria um dono, a gente discute mais paraa frente. É isso,

**Aurelio Saraiva:** Isso, isso.

**Guilherme Malinski:** tá?

**Aurelio Saraiva:** Eu pensaria todo o processo aqui, do momento que eu tenho que fazer a assinatura do contrato até o momento que eu faço o onboarding, tá? K. solução completa, tá?

  
  

### **00:48:00**

  

**Aurelio Saraiva:** Eh, se eu tenho que passar pelo banquinho ou não, se eu tenho que criar um serviço adicional, se eu tenho que levar a integração para X serviços aqui, né? Eu acho que tem que pensar numa solução completa. Se a gente se segregar, não, eu só vou essa parte, depois dessa outra parte alguém vai olhar, a gente vai fazer uma solução fragmentada aqui e não tem ninguém olhando para para esse ponto aí agora, tá? Então eu olharia a solução completa aqui, inclusive, tá? A parte de extrato, eu acho que também tem que ver dentro desse fluxo também, tá?

**Guilherme Malinski:** Так.

**Aurelio Saraiva:** Não precisa se aprofundar, eu acho, né? Mas eu acho que tem que tá englobado no nessa nesse nesse workflow também, tá? E aí depois a gente discute como é que a gente vai executar, né?

**Guilherme Malinski:** О.

**Aurelio Saraiva:** Desculpa jogar a bola para vocês, mas a gente precisa dar um eh dar um er para esse aqui, né? Senão a gente vai ficar jogando bola de um lado pro outro,

**Guilherme Malinski:** Вот.

**Aurelio Saraiva:** né?

  
  

### **00:48:51**

  

**Henrique Luiz Sousa:** com relação à à comunicação ali com a Oxe, talvez faça sentido nascer separado, né, de do projeto contracts até para facilitar direcionar depois para quem vai ser o dono do contexto, né?

**Guilherme Malinski:** É porque, cara, é isso que é exatamente isso que eu ia perguntar, porque lá eh antes deles mandarem os contratos paraa assinatura, né, pros clientes assinarem depois pro gerente da Ox lá assinar pra gente também para aprovar, é gerada essa minuta rascunho, é enviado paraa Oxy com uma observação lá, que é um texto que ele eles mandam aí. Eu, cara, isso daí é outro outro ponto que eu preciso ver lá se é realmente importante. Eles já me falaram que é, mas eu queria entender do nosso lado assim depois, né, se é muito importante, porque eles mandam lá essa minascinha paraa Ox junto com uma observação. Ah, não tem nenhum ponto de atenção. Ah, esse cliente ele não sei o quê. Ah, a matrícula já foi revisada. Eles escrevem um textinho assim motivacional para o que você não ficar cobrando muita coisa. Tem vários documentos que são enviados só posteriormente o desembolso.

  
  

### **00:49:56**

  

**Guilherme Malinski:** Então eles falam: "Ah, tal coisa vai ser enviada posteriormente." Eles mandam assim na observação, só paraa Ox não ficar barrando um processo de desembolso depois para um processo que eles ainda não tm os documentos lá pro pro cliente não demorar muito na esteira, né? Porque o lead time lá é, cara, pelo que eu vi lá, tipo, é zero até 30 dias lá, dependendo até mais lá pro cliente conseguir esse desembolso. Então, demora de de 30 dias assim para mais, sabe? Tem casos que demoram menos, mas é bem alto assim, né? Não é coisa de um dia não. E a gente que ficaria responsável então por essa etapa de enviar essa minuta rascunho pra PI da Ox, acompanhar lá o resultado que eles devolveriam pra gente se foi aprovado ou não para seguir numa minuta final e fazer essa gestão de eventos. Então também, né, a gente que ficaria dono disso em cont, porque eu entendo que esse essa esse essa minuta revisão a gente que faria a emissão desse desse documento, entendeu? Se fosse passar aqui por cont, porque é um PDF, ele tem que tá num outro formato lá que a gente já tá estudando, que é o PDFA, que é um documento que dura mais tempo lá, não sei, não lembro muito bem, mas a gente que ficaria então também, né, nessa nesse processo aqui.

  
  

### **00:51:12**

  

**Guilherme Malinski:** Acho que não sei nem se precisaria estar fora aí, Henrique. Eu não sei qual que é a sua visão, entendeu? Porque se a gente faria a emissão desse documento em contract, ele não precisaria estar fora do do domínio de contract, né? Essa minuta revisão aí.

**Henrique Luiz Sousa:** É, é que para mim parece fazer sentido a gente separar, né, a gestão do contrato, a concepção dele da comunicação com o bancarizador, né?

**Guilherme Malinski:** Então,

**Henrique Luiz Sousa:** Então,

**Guilherme Malinski:** a confecção a gente faz normal por aqui,

**Henrique Luiz Sousa:** eh, sim,

**Guilherme Malinski:** S.

**Henrique Luiz Sousa:** aí contra gerencia todo o ciclo de vida desse contrato, mas eh a gente pode começar com contracts fazendo a eh esse envio ali paraa Oxi, mas é importante a gente ter a flexibilidade para de repente eh um orquestrador depois chamar Ox ou ou alguma outra aplicação.

**Aurelio Saraiva:** Ah, mas isso acho que tá tudo dentro de de cont, tá? Esse processo, porque garantir que o documento que eu tô gerando,

**Henrique Luiz Sousa:** M.

**Aurelio Saraiva:** uma esse documento de revisão, né, é o mesmo que vai ser assinado depois, né, responsabilidade de contract, né?

  
  

### **00:52:19**

  

**Aurelio Saraiva:** Então, quem tem que gerar algum documento é contract e enviar para ox.

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** Quem tem que receber um OK e gerar assinatura é contract, né? E ter que confiar que o documento não foi alterado. Ou seja,

**Henrique Luiz Sousa:** Hum.

**Aurelio Saraiva:** quem consegue fazer isso,

**Henrique Luiz Sousa:** Tá boa,

**Aurelio Saraiva:** contract, né?

**Henrique Luiz Sousa:** boa. Uhum.

**Aurelio Saraiva:** Então o contract eh desde o momento da da geração da revisão até o momento do ciclo de vida completo, né? Eh isso é eh teria que tá dentro de de BSP contct, tá?

**Henrique Luiz Sousa:** Tá.

**Aurelio Saraiva:** Pode ter um serviço à parte ali de integração,

**Henrique Luiz Sousa:** seria uma um.

**Aurelio Saraiva:** pode ter um serviço a parte de integração, mas no final a a porta de entrada no final do dia é BSP Contrast, né? E e como vocês vão gerenciar por baixo, pode ter um serviço adicional, não é um problema.

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** É, eu acho que o que a gente tem que pensar aqui,

**Henrique Luiz Sousa:** Boa.

  
  

### **00:53:00**

  

**Renato Filippelli:** Gui, não é tipo a MSP Contracts que vai puxar isso, mas não necessariamente é uma aplicação de contracts. Acho que a gente tá assumindo uma, você ganhou um chapéu novo, tá? você ganha um chapéu Oxy Banking Home. Então é contracts mais Oxy Banking Home. A gente vai desenhar essa solução e ela vai ser num escopo de contrasponsável dele e a gente vai criar um processo, um uma arquitetura para integração com ox, não necessariamente tecnicamente dentro de BSP contro, sabe?

**Guilherme Malinski:** Tá bom, entendi.

**Renato Filippelli:** Mas parabéns aí, ganhou mais um escopo para nós,

**Guilherme Malinski:** Não,

**Aurelio Saraiva:** Так,

**Guilherme Malinski:** de boa.

**Renato Filippelli:** né?

**Guilherme Malinski:** Para desenhar aqui o de negócio assim, a gente mapear aqui o que precisa fazer, tá tranquilo. Agora para executar aqui lá com o time que vai ser bastante coisa, cara. Isso aqui é um meu Deus do céu.

**Renato Filippelli:** Então aí aí com o time a gente vai discutindo. Pode ser que seja o time aqui,

**Guilherme Malinski:** Certo.

**Renato Filippelli:** pode ser que seja de implementação, pode ser que a gente peça ajuda para não sei quem, sabe?

  
  

### **00:53:53**

  

**Renato Filippelli:** A gente tem que ser a parte isso. Acho que a definição

**Guilherme Malinski:** Tá bom. Não, fechada. Bom, galera, acho que daqui já tem aqui uns passos que a gente pode seguir. Então, eu não sei se vocês têm algum outro ponto, mas só para refinar aqui, vai ficar na notação. A gente vai seguir a partir do momento final aqui de assinatura, né, dado que a gente não consegue ainda receber os dados porque não estão todos em plataforma, então a gente nãoia faria esse estudo por agora, né? A gente sabe que tem asset lá para revisar, a gente tem que mandar os dados paraa plataforma. a gente pegaria toda a etapa aqui que é de contrato, emissão de contrato, gestão de assinatura, o bancarizador aqui também as comunicações lá com desembolso, Gravame e também lá com Onboarding Service. A gente mapearia aqui do nosso lado também a esteira. Eu já mapeei aqui até a etapa final, na verdade, né? Já tá tudo aqui quase. Acho que só a etapa de pagamento que eu não coloquei aqui, ó.

  
  

### **00:54:47**

  

**Guilherme Malinski:** Tem a de liberação, mas essa daqui é uma outra etapa, não é a de pagamento ainda, então falta só essa etapa para mapear. Dado que eu tenho tudo desenhado aqui, a gente faz um desenho um pouco mais refinado aqui do que que a gente quer focar para atacar nesse momento aqui, que daí seria a partir da dos documentos aqui de cont mesmo, né? Sem pensar em informação recebida por sem pensar nas informações que home mandaria pra plataforma, né? e olhar para certificado digital também, que a gente vai ter que dar uma atenção lá para ver se a Clix é aceita também lá com a Ox, se ela vai conseguir fazer esse modelo de assinatura pro mobile também que eu já anotei aqui. E toda essa comunicação que a gente vai ter que cuidar, né, tanto com a Ox e os e os outros eventos da esteira ali também. Aí a gente faz isso daqui, esse desenho. Eu peço ajuda pro Renato Henrique aqui para desenhar. A gente faz uns estudos aqui para depois a gente começar a derivar alguma coisa ali para pro time, pra gente ver se a gente já consegue construir alguma coisa para ir antecipando enquanto vocês estão usando o minutador ali por enquanto, né?

  
  

### **00:55:49**

  

**Guilherme Malinski:** Fala aí, Renato.

**Renato Filippelli:** Cara, ainda sinto que a gente precisa o Iis, entendeu? O processo como é hoje para evoluir ele, sabe?

**Guilherme Malinski:** Tá, eu posso puxar uma só com vocês dois para mostrar como que é hoje aqui.

**Renato Filippelli:** Mas eu acho que vale um diagrama,

**Guilherme Malinski:** Acho que

**Renato Filippelli:** um fluxo, Gui, um entregava de fato disso, sabe? ter claro como que é o processo hoje na esteira atual paraa gente entender com os fornecedores e e o fluxo com óculos e como a gente encaixa. Falando mais macro, tá?

**Guilherme Malinski:** então ele é todo esse fluxo aqui. Você acha que esse aqui tá ruim?

**Renato Filippelli:** É isso. Não, para mim não é fluxo. Desculpa, pelo menos eu não entendi como fluxo.

**Guilherme Malinski:** Não, isso aqui é um event storming. Aí tem todas as etapas aqui de cada segmento da esteira. Tem a etapa de emissão de contrato, que é o time de formalização que cuida. Na verdade, tem antes aqui, né? Ó, eu já falo tudo antes aqui.

  
  

### **00:56:33**

  

**Guilherme Malinski:** Eu posso marcar uma agenda só com você ali para explicar ali. Se você tiver dúvida, eu posso ir tirando as dúvidas ali na hora. Mas aqui é exatamente o que eu sentei lá com os analistas nas agendas, entendendo o fluxo de trabalho de cada um lá. E aí eu fui desenhando o fluxo entreapo aqui dentro, sabe? Eu só mapei como esse event storm aqui, que é para ter um pouco de de noção aqui de qual sistema que tá rolando, o que que eles usam. Tem esses pipes aqui que é tipo um camban que eles Eles usam no dia a dia também. Então tem bem detalhado aqui, cara. Eu posso te passar depois certinho. Se você tiver mais dúvidas ainda do que eu desenhei aqui, algum outro coisa, eu posso refinar para você.

**Ronaldo Dias:** Talvez é mais uma ideia de fluxograma,

**Renato Filippelli:** Como que o cliente assina hoje?

**Ronaldo Dias:** né? Talvez o que o Filipe uma ideia mais de fluxograma.

**Guilherme Malinski:** Como é que é? Linha, ó. Linear.

  
  

### **00:57:15**

  

**Guilherme Malinski:** Sim, entendi.

**Ronaldo Dias:** É.

**Guilherme Malinski:** Tá bom.

**Renato Filippelli:** Aonde aonde encaixa o cliente assinando o contrato aí?

**Guilherme Malinski:** Cliente assinando o contrato é nessa etapa.

**Renato Filippelli:** Mas a gente pode ver depois,

**Guilherme Malinski:** Tá bom,

**Renato Filippelli:** não tem problema.

**Guilherme Malinski:** eu te mostro, tá bom?

**Renato Filippelli:** Mas acho que o que o Ronaldo pegou assim, é mais entender de fato, né? Tem as caixinhas dizendo as etapas. Eu, o cliente que vou assinar o contrato onde eu entro e como que eu assino hoje.

**Guilherme Malinski:** Tá bom, beleza. Posso fazer isso então?

**Renato Filippelli:** E eu tinha levantado a mão para falar alguma outra coisa. Eu esqueci. Esqueci aqui.

**Aurelio Saraiva:** Gente, preciso ir pra próxima,

**Guilherme Malinski:** Tá,

**Aurelio Saraiva:** tá?

**Guilherme Malinski:** valeu, Aurelio.Obrigado, manos. Acho que é isso.

**Ronaldo Dias:** Valeu,

**Guilherme Malinski:** Então,

**Ronaldo Dias:** M.

**Guilherme Malinski:** eu vou fazer esse fluxo aqui então mais linear ali pro para apresentar pro pessoal ali como que é hoje lá, pensando na jornada do cliente mesmo. M.

**Renato Filippelli:** Mas apresentar, ô Gui, acho que a gente precisa entender como é hoje o processo e mapear como que a gente tá imaginando ser, sabe?

  
  

### **00:58:16**

  

**Renato Filippelli:** É um pouco mais de detalhe assim. Desculpa, não sei se eu tô falando a mesma coisa de novo, mas a gente pode ver. AC tem alguns fluxos, tipo, eu cliente acesso a jornada, eu vou, algum consultor vai entrar em contato comigo, tem uma etapa linear, fluxograma, sabe? Como o Ronaldo comentou,

**Guilherme Malinski:** É isso. Eu sei tudo. Eu só não sei se tá desenhado do jeito que você acha melhor aqui, sabe? Mas eu já mapei tudo isso, já sentei com cada um lá, entendeu? para entender como que funciona a etapa pro cliente.

**Renato Filippelli:** beleza?

**Guilherme Malinski:** Mas aí eu eu preciso de ajuda para entender como que você quer que eu que eu faça isso, tá? Que tô um pouco confuso, mas daí eu te chamo ali para ficar mais claro, beleza?

**Renato Filippelli:** Eu eu te passo alguns exemplos de home que a gente fez,

**Guilherme Malinski:** Porque daí a gente tá que o esis eu tenho tudo já.

**Renato Filippelli:** eh, de auto, desculpa.

**Guilherme Malinski:** Como que funciona se a esteira toda lá, como que o cliente se comporta na jornada, como que ele segue na esteira, os contrapontos lá que ele pode cair em outra etapa, dependendo de qual perf.

  
  

### **00:59:11**

  

**Renato Filippelli:** Hoje sabe como que ele assina?

**Guilherme Malinski:** Sim, como ele assina assim. Quer que eu falo agora ou depois fala assim?

**Renato Filippelli:** Não, não sei. Que para mim eu não sei como ele assina. Uma dúvida.

**Guilherme Malinski:** Então é que eu eu é tá tudo nesse fluxo aqui, mas eu vou desenhar o melhor lá, mas eu explico tudo aqui, sim. Mas daí eu posso falar com você depois ali, só para mostrar melhor, tá? Mas eu tenho noção de toda a esteira aqui de qual que é o processo que o cliente segue na jornada, desde o momento que ele recebe uma aquisição lá de um lead, né, que ele recebe uma proposta, ele olha no e-mail, alguma comunicação da Creditas, até o momento que ele tem o desembolso dele lá, tá? Eu já mapei tudo,

**Renato Filippelli:** Talvez uma sugestão é pedir pro Cloud gerar um fluxograma mesmo,

**Guilherme Malinski:** tá?

**Renato Filippelli:** Gui com as informações que que já estão mapeadas para uma visão mais linear.

**Guilherme Malinski:** Tá bom.

**Renato Filippelli:** Ah.

**Guilherme Malinski:** Beleza, eu vou falar aqui.

  
  

### **00:59:59**

  

**Henrique Luiz Sousa:** Acho que é legal. Ô, ô, Renato, você passa algum exemplo de auto para ele, mais ou menos do que você tá tá imaginando aí. E e ele se basear nisso, né? Mas eu entendi o ponto também, Gui, eh, a gente ter algo visual para entender. Tipo assim, o cliente chegou na jornada e aceitou a oferta. Agora, o que que acontece, né, de pensando em fluxograma mesmo, ah, primeiro passo, alguém de formalização entra em contato com o cliente, solicita a, B e C de informações, beleza? Aí essa o a formalização vai e preenche o contratitas, né, ou preenche o minutador. Aí do minutador vai uma resposta pro cliente que espera que ele informe tal coisa, entendeu? é um um fluxo mesmo do que vai acontecendo no processo pra gente ter isso documentado e e orientando, né, do que é hoje. Valeu, Ronaldo.

**Guilherme Malinski:** Valeu, Ronaldo.

**Henrique Luiz Sousa:** Aí, eh, aí depois que a gente tem essa visão completa ali de fluxo, né, mesmo de tudo que acontece, pode ter decisões ali do cliente, pode, ah, se o cliente é isso, vem para cá, se o cliente é aquilo, vai para lá. Mas depois que a gente constrói essa visão, a gente consegue mais fácil pensar em como vai ser o fluxo, né, para pensando na nova arquitetura, pro que a gente quer propor, onde a gente quer automatizar e tudo mais.

**Guilherme Malinski:** Não. Beleza, tranquilo. Eu vou pegar esse exemplo lá que o Renato vai me mandar de como eles fizerem em alta, eu tento fazer o mesmo modelinho para cá, tá bom?

**Henrique Luiz Sousa:** Boa,

**Renato Filippelli:** também preciso para outra pessoa.

**Guilherme Malinski:** Fechou?

**Henrique Luiz Sousa:** boa.

**Guilherme Malinski:** Valeu,

**Henrique Luiz Sousa:** Valeu,

**Guilherme Malinski:** galera.

**Henrique Luiz Sousa:** gente.

**Erika Miwa Takahama:** Valeu, pessoal.

**Guilherme Malinski:** No.

**Guilherme Malinski's Presentation:** M.

  
  

### **A transcrição foi encerrada após 01:01:47**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr