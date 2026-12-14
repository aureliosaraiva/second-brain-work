# ð Observações  

 7 de abr. de 2026

## Checkpoint - Programa Estruturação/Reestruturação

Convidados [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Marcos Masuchi](mailto:marcos.masuchi@creditas.com)

Anexos [Checkpoint - Programa Estruturação/Reestruturação](https://www.google.com/calendar/event?eid=NXMycjRyZGNnMzVrb3JkZGlyN3BsaTdqNWdfMjAyNjA0MDdUMTkwMDAwWiBhbmEubHVjaWFAY3JlZGl0YXMuY29t) [Notas - Checkpoint - Programa Estruturação/Reestruturação](https://docs.google.com/document/d/1xkRxzRCucKM-zld6N5S2t0gS-FRBgc3AE3KWzAaUUIk/edit) 

Registros da reunião [Transcrição](?tab=t.mllb1ha0yefm) 

  

### Resumo

Reunião de alinhamento sobre a arquitetura fundacional e a jornada de autosserviço de top-up focada na transição para o modelo de refinanciamento com CCB mãe e filhote.  
  
**Ajustes e Arquitetura Fundacional**  
A necessidade de um componente que suporte múltiplos fluxos levou a um esforço conjunto para a evolução da arquitetura fundacional. Foi solicitada clareza e um cronograma explícito para as entregas e previsões da evolução da arquitetura fundacional.  
  
**Refinanciamento e CCB Mãe**  
Foi decidido que todo caso de uso de top-up/upsell auto equity sairá com uma CCB mãe, eliminando o aditivo em favor do refinanciamento com CCB. Clientes legados terão uma CCB mãe criada no momento do top-up, facilitando a migração para a nova versão.  
  
**Iniciativas Q2 e Autosserviço**  
O roadmap do Q2 focará na evolução da arquitetura fundacional e no caso de uso de top-up em autosserviço, que deverá ser a nova jornada principal. A jornada de reestruturação futura será escalável, mostrando funcionalidades baseadas na elegibilidade e políticas de crédito do cliente.

### Detalhes

  - **Ajustes no Componente e Arquitetura Fundacional**: Eduardo Costa informou que a necessidade de um fluxo muito parecido para \*top-up\*, com pequenas customizações, requer ajustes no componente para que ele suporte fluxos diferentes e os conceitos de plataforma. O trabalho está sendo realizado em conjunto com o time da nova esteira de alta para melhorar o fundacional e torná-lo extensível a múltiplos casos de uso. Ana Lucia destacou a necessidade de ter mais detalhes sobre a arquitetura atual, o avanço em direção ao desenho da solução final e um cronograma explícito para a evolução da arquitetura fundacional, especificando as entregas e suas previsões ([00:00:00](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.m36xoqhdtfcz)).
  - **Definição de Entrega e Uso de CCB Mãe**: Ana Lucia solicitou clareza sobre o entregável do fundacional, observando que a decisão de que todo caso de uso de \*top-up/upsell auto equity\* sairá com uma CCB mãe é uma decisão dentro da entrega de \*top-up\* e não uma entrega em si. Gabriela Marques levantou a questão de como lidar com clientes do legado, perguntando se a CCB mãe seria criada apenas para novos clientes ou se haveria uma migração. Amanda Martins Castanheira esclareceu que, se o cliente for legado, eles criariam a CCB mãe para migrar para a nova versão, e quem já tiver a CCB mãe, teria uma CCB filhote criada ([00:01:41](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.xyar5jczkyyb)).
  - **Modelo de Refinanciamento e Migração de Clientes Legado**: Amanda Martins Castanheira explicou que o aditivo é uma grande dificuldade na jornada atual, com aproximadamente 90% dos casos já sendo feitos via refinanciamento, o que justificou a eliminação da opção de aditivo em favor do refinanciamento com CCB. Gabriela Marques concordou que o melhor cenário para dar uma CCB mãe a um cliente legado é quando eles pedem um \*top-up\*, pois isso oferece a oportunidade de trocar toda a documentação, incentivando-os a assinar novos documentos. Elas também observaram que em 90% dos casos de refinanciamento, o trabalho de alienar a garantia já acontece ([00:03:11](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.10giq3usbejo)).
  - **Estratégia de Rollout e Dependências**: Gabriela Marques ressaltou a importância de alinhar a estratégia de \*rollout\* com o time de negócio e definir os perfis de clientes que serão atendidos. Elas notaram que isso tem dependência com a entrega de \*contracts\* em andamento para o cartão e impacta a forma como o limite do cliente é visto, que está ligado ao que está sendo entregue no cartão de crédito ([00:04:34](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.flaxxupc76e7)). Adicionalmente, Gabriela Marques levantou uma provocação sobre como fornecer a CCB mãe para clientes que não solicitarem \*top-up\* ([00:05:58](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.h73nl4h5qy8g)).
  - **Roadmap e Abandono do Modelo Aditivo Legado**: Ana Lucia confirmou que o roadmap foca em \*top-up\* no Q2 e em negociação no Q3. Eduardo Costa explicou que, dos 10% que usam aditivo hoje, o processo é manual e não está em motores ou políticas, sendo um processo manual da operação. Foi alinhado que o modelo de aditivo seria abandonado para aqueles que ainda não estivessem no modelo de CCB mãe e filhote ([00:05:58](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.h73nl4h5qy8g)).
  - **Estratégia de Transição para a Nova Esteira e Faseamento**: Eduardo Costa afirmou que os \*leads\* direcionados para a nova esteira de reestruturação terão como única opção a reestruturação (\*quitativo\*) quando estiverem no modelo antigo. Ele sugeriu que a transição seja faseada, com parte dos \*leads\* continuando no fluxo antigo e outra parte passando pelo novo, utilizando uma estratégia de pré-aprovação para gerenciar a evolução. O fluxo de \*top-up\* entrará na nova esteira de alta e dependerá da criação da CCB mãe e do sistema de contrato, exigindo mapeamento e acompanhamento das alterações necessárias nos componentes ([00:07:17](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.gm1j9luo99h)).
  - **Alinhamento do Roadmap com Stakeholders Sênior**: Marcos Masuchi questionou o cronograma de conversas com o Svabel e Lucas sobre o roadmap de estruturação e reestruturação. Amanda Martins Castanheira confirmou que há uma reunião semanal específica sobre o tema ([00:08:45](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.5hcceg1eh2tz)). Marcos Masuchi enfatizou a importância do alinhamento com o Sve e o Lucas, garantindo que participem das discussões semanais ([00:10:51](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.un646ubt1vih)).
  - **Definindo Entregáveis e Iniciativas do Q2**: Ana Lucia e Marcos Masuchi concordaram que definir a "evolução da arquitetura fundacional" de forma abstrata não ajuda, e é crucial explicitar o que será entregue dentro do Q2, incluindo entregáveis e estimativas ([00:11:53](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.fcl7fa2i9lvw)). Ana Lucia resumiu que o Q2 terá duas iniciativas: a evolução da arquitetura fundacional detalhada e o caso de uso de \*top-up/upsell auto equity\* na jornada de autosserviço, que irá considerar o refinanciamento apenas no formato de criação de CCB mãe ([00:12:54](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.6cf6ybz4tk22)).
  - **Jornada de Autosserviço e Experiência do Usuário (UX)**: Amanda Martins Castanheira confirmou que a jornada de autosserviço deve ser a nova jornada e começar pelo aplicativo, podendo ser uma versão não nativa inicialmente ([00:12:54](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.6cf6ybz4tk22)). Carolina Gancev explicou que a proposta é atacar oportunidades de experiência do usuário na jornada de gestão do empréstimo, integrando a renegociação de forma mais nativa, em vez de uma central separada. Gabriela Marques solicitou uma comparação rápida entre a jornada atual e a nova proposta para \*top-up\* em autosserviço ([00:14:19](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.gr5erzpbj22w)).
  - **Mudança na Jornada do Top-Up**: Carolina Gancev explicou que atualmente o \*Top-up\* é visto como originação e fica em uma jornada separada na \*dashboard\* inicial do aplicativo. A melhoria proposta visa apresentar o \*top-up\* na jornada de gestão do empréstimo e de renegociação para dar contexto, facilitando a conexão, por exemplo, quando um cliente inadimplente vê a opção de \*top-up\* como alavanca para sair da inadimplência ([00:15:44](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.3u7hgov7ftgo)). Eduardo Costa descreveu que a experiência atual de \*top-up\* é parcial, exigindo o contato posterior de um consultor, mas a ideia é que a nova experiência seja totalmente via autosserviço, não dependendo de consultores ([00:16:55](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.vbqsrai5ycr2)) ([00:19:03](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.sdbonitfpa1l)).
  - **Disponibilização para Operações via Backoffice**: Ana Lucia questionou se o fluxo de \*top-up\* precisaria estar disponível no \*backoffice\* ou se o objetivo seria direcionar todos os \*top-ups\* para o fluxo de autosserviço ([00:19:03](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.sdbonitfpa1l)). Amanda Martins Castanheira concordou que, em teoria, ele deveria estar disponível e que as políticas decidiriam a elegibilidade, mas que minimamente o sistema deveria ter visualização, seguindo o pedido de que todos os canais tenham a mesma visão ([00:20:16](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.2k5kx77cd02z)). Gabriela Marques afirmou que o principal objetivo é o autosserviço, capaz de lidar com o refluxo, e que o transbordo para o \*backoffice\* deve ser minimizado ([00:21:44](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.y29m9nq0lp8v)).
  - **Priorização do Autosserviço e Controle de Impacto**: Eduardo Costa concordou com a priorização do autosserviço e sugeriu uma estratégia onde, inicialmente, se algo der errado, a operação seria abortada, desde que o número de clientes impactados possa ser controlado. Ele propôs rodar dois fluxos paralelamente (o novo e o antigo) e usar critérios específicos na inteligência de pré-aprovação para selecionar clientes com maior potencial de autosserviço ponta a ponta ([00:23:13](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.vwc3e6c0nbpu)).
  - **Visão de Omnicanalidade e Iniciativas no Gira**: Ana Lucia destacou a importância de desenvolver a arquitetura de forma que seja possível "plugar" em outros canais (WhatsApp, IA), garantindo a omnicanalidade no desenho da solução, mesmo que não seja a primeira entrega. Ela reiterou que as duas iniciativas do Q2 (evolução da arquitetura fundacional e \*top-up/upsell auto equity\* em autosserviço) devem ser detalhadas no Gira com escopo e status semanais ([00:24:33](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.y0vy7qlfy9bs)).
  - **Dependências e Alinhamento com Auto Equity**: Ana Lucia destacou que o acompanhamento da modernização será feito avaliando os contratos reestruturados pela nova arquitetura, e o \*top-up\* é uma "bola dividida" de entrega combinada com \*auto equity\*, o que exige alinhamento de cronograma devido às dependências. Elas também têm dependências com o time de motores de \*credit strategy\* e precisam garantir que a nova jornada de autosserviço esteja comprada pelo Svabel e Lucas, pois é um produto deles ([00:27:19](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.9ro8einkzx8w)).
  - **Validação e Testes da Jornada de Renegociação**: Carolina Gancev confirmou que a jornada de renegociação geral (incluindo antecipação, quitação) foi validada com os stakeholders. Jovana Caetano já está olhando a jornada de \*top-up\*, mas ela ainda não foi validada com o pessoal de \*auto equity\* ([00:28:40](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.cd6nofpi4m2w)). Carolina Gancev informou que foram realizados dois testes de usabilidade para a jornada de renegociação geral e que um novo teste será feito após um redesenho ([00:29:38](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.e2leeuk9ujpg)).
  - **Definição de Fluxo e Responsabilidades da BU**: Ana Lucia detalhou que a jornada de \*top-up\* passa pelos componentes de proposta e que a orquestração após a oferta é da Unidade de Negócios (BU), que define o que aparecerá para o cliente de acordo com o fluxo. Eduardo Costa complementou que o objetivo deste time é garantir a experiência completa de reestruturação do \*top-up\*, e se houver esforço de desenvolvimento para configurar o \*workflow\*, será feito pelo time de reestruturação, embora espere que sejam pequenos ajustes ([00:30:44](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.sf1gmc7ugqvn)).
  - **Definição de Fluxo de Negócio e Documentação**: Ana Lucia enfatizou a necessidade de definir o fluxo de negócio, o que inclui validar a experiência com a BU e determinar quais informações serão exibidas, como a atualização do Documento Único de Transferência (DUT) ([00:32:12](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.p60gp5875aqn)). Ela concordou que o time executará para criar menos gargalos, mas destacou a importância de criar as iniciativas no Gira com escopo completo para garantir que a documentação seja a fonte da verdade ([00:33:22](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.d1qn2jtlzyjq)).
  - **Canais Adicionais e Estratégia de Rollout no Q3**: Ana Lucia confirmou que no Q3 o foco será nas negociações. Gabriela Marques sugeriu que se o Q2 foca no aplicativo, o Q3 deve considerar novos canais para \*top-up\* em paralelo à disponibilização de reestruturações no aplicativo ([00:33:22](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.d1qn2jtlzyjq)). Elas concordaram que, embora a solução possa estar tecnicamente pronta para múltiplas reestruturações, ligar tudo de uma vez pode ser arriscado ([00:35:06](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.q45r92c0m83t)).
  - **Visão de Negócio dos Produtos de Reestruturação**: Marcos Masuchi apresentou um slide do Lucas mostrando a visão de negócio da reestruturação, que inclui vários produtos (extensão de prazo, mudança de taxa, desconto quitativo, etc.) ([00:36:29](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.m89ub9aqricw)). Ele expressou preocupação com a entrega de "tudo" de uma vez no Q3, questionando se a visão de que tudo estará em um "menu" no aplicativo é o desenho final desejado, e se as regras de negócio por trás da exibição desses produtos estão claras ([00:37:41](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.x89g36kgufem)).
  - **Desenho de Experiência e Escalabilidade**: Carolina Gancev explicou que o design é feito pensando na escalabilidade futura, contemplando todas as funcionalidades possíveis (por isso a experiência mostrada inclui tudo), mas que uma inteligência por trás mostrará apenas o que o cliente está elegível a fazer ([00:38:50](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.o3zazmz3j2op)). Ana Lucia confirmou que essa inteligência virá das políticas e elegibilidade, consumindo \*scores\* para oferecer as melhores ofertas de reestruturação e prevenir a inadimplência ([00:39:48](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.635p0u6wnrz0)).
  - **Mecanismos de Reestruturação e Fundo**: Ana Lucia pontuou que a alteração de data de vencimento não é uma reestruturação de contrato ([00:39:48](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.635p0u6wnrz0)). Ela enfatizou que a reestruturação deve funcionar de maneira uniforme, pegando a dívida a valor presente e reestruturando o contrato para eliminar complexidades, mas alertou para os desafios relacionados ao que o fundo permite ou não ([00:41:09](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.6eq20xuru835)). Marcos Masuchi concordou que a construção das reestruturações deve ser a mesma e sair do mesmo componente, mas que as regras para mostrar os produtos ao cliente precisam ser melhor trabalhadas com o negócio ([00:42:16](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.l87zf6treqpk)).
  - **Estratégia de Faseamento da Execução**: Amanda Martins Castanheira sugeriu que, embora a solução para reestruturações possa ser a mesma, a estratégia de \*rollout\* deve ser faseada (um produto por vez) para testes e validação da arquitetura, o que Marcos Masuchi classificou como o processo de execução para se chegar ao desenho final ([00:42:16](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.l87zf6treqpk)). Ana Lucia destacou que a primeira entrega precisa, no mínimo, garantir o que o cliente já tem hoje (o mínimo em \*self-service\* sendo alteração de data de vencimento) ([00:44:30](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.66sifidsgg4n)).
  - **Alinhamento da Visão de Produto, Funcionalidade e Use Case**: Marcos Masuchi sugeriu levar a discussão sobre o desenho da experiência e a inteligência de elegibilidade para a reunião da próxima semana com Lucas e Svabel. Carolina Gancev propôs uma harmonização dos termos: o que o negócio chama de "produto" (extensão de prazo) deveria ser tratado como "funcionalidade" ([00:45:53](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.cey1kofi8lgc)). O "produto" seria a reestruturação do empréstimo, e o "\*use case\*" seriam os perfis de usuário (adimplente, inadimplente 1-30 dias), que terão acesso às funcionalidades ([00:47:10](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.7ldepq1x67h)).
  - **Próximos Passos e Agenda de Alinhamento**: Ana Lucia sugeriu um \*follow-up\* na sexta-feira com um material refinado, antes da agenda de terça-feira com o Svabel e Lucas, para levar uma visão mais objetiva das iniciativas do Q2 e do Q3 ([00:48:18](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.gwdxrvrncyu)). Amanda Martins Castanheira e Carolina Gancev concordaram em usar a agenda de terça-feira para levar o plano e a experiência. Marcos Masuchi sugeriu que a Amanda Martins Castanheira tenha um espaço semanal no GT de \*Auto Equity\* para atualizar sobre a estruturação e reestruturação, e que um PM de \*Auto Equity\* também ouça as discussões ([00:49:39](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.doiz6mfv2x1c)).
  - **Dependências de Collections e Relevância do Programa**: Ana Lucia e Marcos Masuchi concordaram que há uma dependência importante com \*Collections\*. Ana Lucia concluiu que este programa, focado na arquitetura central de empréstimos, é o mais relevante em termos de visibilidade e comunicação, pois impacta o \*core\* da empresa, incluindo a emissão de propostas de empréstimo e reestruturações ([00:50:35](https://docs.google.com/document/d/1zbKTYvmZNA_XMDZRpBDyWiVD9YcHSSAOf6heGAhrT5E/edit?ouid=108913238464406425154#heading=h.72l6swaglr0j)).

### Próximas etapas sugeridas

  - \[Gabriela Marques\] Alinhar Estratégia: Alinhar rollout, estratégia com time de negócio.
  - \[Amanda Martins Castanheira\] Conversar CJ Tools: Realizar papo com time CJ Tools sobre construção do portal de operações.
  - \[Ana Lucia\] Criar Iniciativas JIRA: Criar 2 iniciativas no JIRA com escopo detalhado. Incluir evolução arquitetura fundacional, top-up autosserviço.
  - \[Amanda Martins Castanheira\] Validar Jornada Top: Agendar reunião para validar jornada Top-up com Raul e Sony.
  - \[Jovana Caetano, Amanda Martins Castanheira\] Revisar Jornada: Puxar Carolina, Gabriela, Ana Lucia para revisar jornada após validação Auto Equity.
  - \[O grupo\] Definir Fluxo Top-up: Definir fluxo de negócio completo do novo Top-up, incluindo regras CCB mãe, atualização DUT. Obter aprovação da BU.
  - \[Ana Lucia, Carolina Gancev, Gabriela Marques, Amanda Martins Castanheira\] Refinar Material Q2: Retornar na sexta-feira com material refinado sobre roadmap Q2, objetivos, harmonização de termos. Preparar para agenda de terça com Lucas e Svabel.
  - \[Amanda Martins Castanheira\] Alinhamento GT Auto: Conseguir espaço de 1 minuto no GT Auto Equity toda sexta-feira. Apresentar resumo discussões estruturação e reestruturação.
  - \[Ana Lucia\] Convidar Pessoas: Trazer Aurélio e um PM para agenda de alinhamento.
  - \[Carolina Gancev\] Convidar Rafa: Trazer Rafa para a agenda de alinhamento.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=qfuYCyRiZmJtiJCDKvvtDxIOOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 7 de abr. de 2026

## Checkpoint - Programa Estruturação/Reestruturação - Transcrição

### 00:00:00

   
**Eduardo Costa:** E aí, uma vez que a gente vai precisar ter um fluxo muito parecido, com algumas pequenas customizações para top, a gente vai precisar fazer alguns ajustes nesse componente para que ele suporte fluxos diferentes, né? Para que tenha lá os conceitos de plataforma de eu conseguir escolher, dependendo do cenário da minha application, ele vai rodar essas etapas, outras etapas. Então, a gente tá trabalhando em conjunto com o time da nova esteira de alta. Eles eles construíram boa parte do fundacional e a gente tá trabalhando junto com eles para melhorar esse fundacional, que é tornar esse sistemas extensíveis pra gente rodar vários casos de uso. Então, tô sendo um trabalho meu aqui em conjunto.  
**Ana Lucia:** É, acho que uma visão que a gente precisa ter ao longo dessa iniciativa eh um pouco mais de detalhe sobre a arquitetura como tá hoje e o quanto a gente vai avançando, o quanto mais perto a gente vai indo para aquele desenho de solução final ali. E as previsões aqui, tá bom? A gente tá fazendo isso, mas a gente espera atuar em evolução de da arquitetura fundacional até quando? Então, de fato, a gente tem uma ação de cronograma. Cada entrega a gente tá esperando fazer quando? E aí tem algumas coisas que eu acho que são detalhes de entrega. Então, tem uma evolução da arquitetura que é um fundacional que a gente precisa deixar o escopo um pouco mais redondo aqui na minha visão, explícito.  
   
 

### 00:01:41

   
**Ana Lucia:** O que que é o entregável desse fundacional aí? Beleza, a gente entra no use case de top upel. O refinanciamento com criação de CCB mãe é entendi que é uma definição que todo use case de top upscell auto equity vai sair com uma CCB mãe. Então ela isso em si não é uma entrega, é uma decisão dentro da entrega de topel aute certo? Então assim, quais são as entregas dentro do Q2 e dentro do cronograma quando a gente espera começar e terminar cada coisa, entendeu?  
**Gabriela Marques:** Aqui só pegando essa frase da ANA Lu, todo top upscell de autoe equity vai vir com uma CCB mãe. Eh, mas aqui como é que a gente tá lidando com o que é legado e o que é cliente? E porque cliente First lowan que vai fazer um topup, se ele já tiver pegado um first low na estrutura de CCB mãe, beleza, o topup dele já vai sair com uma CCB filhote. Agora, se for um cliente do legado, a gente tá prevendo alguma coisa aqui ou não? Estamos falando só de clientes novos que entrarem na estrutura já de CCB mãe.  
**Amanda Martins Castanheira:** Se for legado, aí a gente criaria CCB mãe. Então é realmente migrar quem for legado para essa nova versão e quem já tiver CCB mãe cria uma filhote.  
   
 

### 00:03:11

   
**Amanda Martins Castanheira:** Por quê? A gente viu que aditivo hoje é um grande assim uma grande dificuldade na jornada que tem atual. Eh, 90% mais ou menos já faz via refinanciamento e aí a gente não viu muito sentido de ter a opção ainda de aditivo e não ser tudo refinanciamento já com a CCB.  
**Gabriela Marques:** A gente falou disso essa semana, né, Anal? Essa semana não, hoje é terça. Não sei se foi semana passada.  
**Ana Lucia:** Essa semana parece que a semana já é quinta,  
**Gabriela Marques:** É.  
**Ana Lucia:** mas  
**Gabriela Marques:** Ah, tá bom. Porque assim, acho que eu eu e eu acho que todo mundo aqui, inclusive na reunião que a gente tava também, eu acho que o melhor caso para você fazer dar pro cliente uma CCB mãe do legado é quando ele pede um top, porque é a oportunidade que você tem de trocar toda a documentação dele. Então, ele tem e ele vai receber um troco, então ele tem um incentivo, um incentivo para poder assinar novos documentos e correr atrás de alienar de novo a garantia. P. Eu acho que é o melhor cenário. Acho que a única coisa aqui,  
**Amanda Martins Castanheira:** Угу.  
**Gabriela Marques:** ô, ô, Amanda, e essa informação que você trouxe de que 90% já faz refinanciamento, que é que tá um contrato e emitio, então imagino que todo esse esse trabalho de alienar de novo a garantia, ele já aconteça em 90% dos casos.  
   
 

### 00:04:34

   
**Gabriela Marques:** Eu acho que aqui vale só alinhar bem como que vai ser o rollout desse desse negócio, estratégia com o time de negócio, quais são os perfis que a gente vai eh atacar, até porque eu acho que isso aqui tem dependência com entrega de contracts que a gente tá fazendo agora pro cartão. Então essas coisas precisam estar casadinhas. E aqui muda também a forma como a gente vê o limite do cliente, que também tá casado com o que a gente tá entregando lá em cartão de crédito. Agora é um limite global que tá numa CCB, tem novas regras de prazo da CCB, CCB filhote, registro, isso, aquilo, pã. Então assim, eu acho que aqui é o melhor cenário para poder dar pro cliente uma CCB mãe, né? Porque você ligar pro cara e falar: "Oi, troca toda a sua documentação". Para quê? Não, para ficar numa estrutura mais mais bonita aqui. Aqui você vai dar dinheiro para ele. Eh, então eu acho que é o melhor caminho só alinhar bem, rollout, estratégia com negócio, as entregas do time de cartão, as entregas do time de política. Eu acho que garantir que tá tudo amarradinho e adicionalmente a isso é não é todo mundo que vai pedir o top e a gente vai conseguir fazer o refinanciamento com uma CCB mãe e o restante do público e quem não pediu um top.  
   
 

### 00:05:58

   
**Gabriela Marques:** Como é que a gente vai fazer aí? Não sei nem se é aquilo, mais uma provocação. Como é que a gente vai fazer para poder dar CCB mãe para essa para essa galera? Campanha de top para todo mundo, sabe? Tipo, acho que é pensar em alguma coisa.  
**Eduardo Costa:** É, mas assim pode falar  
**Ana Lucia:** É porque vejam se Então, só para ver se eu entendi nossa estratégia de roadmap. Q2 o foco é top e aí Q3 a gente foca em negociação, certo? Tá.  
**Eduardo Costa:** Porque assim, hoje na esteira atual, quando o cliente vai fazer top, né, como a gente falou, 90% faz o quitativo, né, eh, quito contrato e gero novo. Os outros 10% tem dois modelos de aditivo. Existe um problema que esses 10% de dos modelos de aditivo hoje é um processo manual. Então, isso não tá em motores, em políticas, tá em sistemas, tem processo manual da operação também. E a gente alinhou em algumas conversas, até o Lucas Esperanzini participou, de a gente abrir mão desse modelo de aditivo para quem não tiver já no modelo novo de mãe e filhote. Então é como se para os leadings que a gente for direcionar para a nova esteira, né?  
   
 

### 00:07:17

   
**Eduardo Costa:** Porque esse fluxo de reestruturação vai ser a nova esteira, assim como o que tá sendo construído em first low lá eh para autequit. Os leads que forem paraa nova esteira, eles vão ter como única opção o a reestruturação que tá ativo quando eles estiverem no modelo antigo, né, que aí já é a grande parte da operação que a gente tem hoje. A gente quando for fazer isso, a gente consegue fazer isso faseado, porque assim, quando a gente exibir um card pro cliente no app, eh, a gente a gente pode pensar numa estratégia de uma parte dos leads vai continuar no fluxo antigo e uma parte dos leads vai passar pelo fluxo novo, né? Então, a gente pode meio que fazer isso, eh, para ir fazendo essa evolução. E aí sobre, e aí eu concordo, a gente tem várias dependências, desde a questão de exibir o card, que a gente tá aguardando uma estrutura ali de pré-aprovação nova, aí tem a necessidade de ter uma nova esteira de auto para porque Topap vai entrar na nova esteira de auto. tem a questão de ter a CCB mã criada, a questão do do sistema de contrato. Então a gente tá acompanhando e mapeando também as alterações que vão ser necessárias nesses componentes para que a gente consiga colocar o fluxo de top, porque vai ter outros componentes que por mais que eles vão ser entregues para cartão de crédito e para fchilon alto, eles não vão estar 100% pronto para um para usar top, né?  
   
 

### 00:08:45

   
**Eduardo Costa:** Então, pequenas alterações vão ser necessárias, como por exemplo, componente de contrato, dado que a gente tem templates de contratos diferentes, tem algumas customizações ali, configurações, então que a gente vai precisar fazer algum algumas partes para conseguir ter essa nova jornada de auto, né?  
**Marcos Masuchi:** quer finalizar esse tema porque eu Vai lá, Né Lu, porque eu tenho eu tenho eu vou eu vou só abrir um parênteses aqui. O tem tem uma só, só aproveitar que a gente tá falando de roadmap, eu vou eu vou explicar da onde vem a pergunta, tá? Como que tá? Eu tava conversando com hoje, bati um papo também com a Gabi do Sle. É, como que tá a nossa nossa nosso cronograma de conversas com o Sve e com o Lucas sobre esse roadmap aqui de estruturação e reestruturação? Como é que tá acontecendo isso no dia a dia?  
**Amanda Martins Castanheira:** a gente fez uma semanal, então semana passada a gente conversou na terça-feira e também  
**Marcos Masuchi:** Sistema  
**Amanda Martins Castanheira:** participamos do GT estratégico de auto, que foi um pedido da última reunião da gente participar, mas tem uma semanal específica desse.  
**Marcos Masuchi:** semanal com o Lucas.  
**Gabriela Marques:** M.  
**Marcos Masuchi:** É isso.  
**Amanda Martins Castanheira:** Lucas Vabbel, Margules e o Jean. Acho que o Jean também tá.  
   
 

### 00:09:59

   
**Ana Lucia:** que era que tinha hoje de manhã, mas que foi desmarcada, né?  
**Amanda Martins Castanheira:** É, hoje como a gente ia ter, enfim, eu não ia conseguir falar, não tinha muita atualização, a gente acabou, acabei desmarcando,  
**Marcos Masuchi:** Mas ela é semanal ou é  
**Amanda Martins Castanheira:** mas é,  
**Marcos Masuchi:** quinzenal?  
**Amanda Martins Castanheira:** eu coloquei semanal, então teve na semana passada  
**Marcos Masuchi:** Ah, tem uma semana só aqui que não tem. Tá certo. Eu tô vendo aqui. Boa. Tá bom.  
**Amanda Martins Castanheira:** era uma que tinha antes, aí ficou um tempo sem eu voltei.  
**Gabriela Marques:** Porque tem um feriado.  
**Marcos Masuchi:** Não, tá ótimo. Beleza. Eu eu boa. Vamos fazer semanal mesmo, porque eu eu tava comentando com a com a na manhã com a Gabi eu não consegui falar, mas p\*\*\*, eu eu participei de uma de uma MFL de autoequity que ficou meio que nas entrelinhas ali que o que existem lacunas de alinhamento, enfim, mas pode ser que seja interpretação minha, tá? Então nós estamos num fórum snior aqui. Eu não acho que a gente tem que sair daqui achando que tá tudo desalinhado e tudo mais, tá?  
   
 

### 00:10:51

   
**Marcos Masuchi:** Mas se tem essa semanal, ótimo, eu fico muito mais tranquilo com isso, porque e o Sve e o Lucas, eles estão participando, certo?  
**Amanda Martins Castanheira:** Sim.  
**Marcos Masuchi:** Beleza.  
**Amanda Martins Castanheira:** E o mar também.  
**Marcos Masuchi:** Eu acho que isso uma organiza é importante tá alinhado ali. Tem uma pessoa chave também aqui que é importante, que é a Érica, porque tem muita discussão de regra dos fundos das coisas. Inclusive na Mantley foi discutido muito isso, né, que tem coisas que a gente tá fazendo hoje em escala pequena que a gente não deveria nem estar fazendo, mas não é, não gostaria que esse fórum aqui ficasse preocupado com isso, mas tem a Érica também pra gente debater. E e eu ia dar uma sugestão, Gabi, embora a reunião de arquitetura da semana que vem não seja focada nisso, o Ricardo pediu foco em autoe equity e em em seguros, talvez a gente, o jeito que a gente vai formatar aquela reunião, que é mostrar experiência com os componentes, como que eles vão sair, o cronograma, isso, isso é um formato legal pra gente acompanhar também, que é um pouco do que a Nalu acho que falou no início aqui, tipo o que que vai ser entregue especificamente, né? E eu tô falando do ponto de vista de experiência, mas legal assim, a minha preocupação era esse alinhamento.  
   
 

### 00:11:53

   
**Marcos Masuchi:** E esse alinhamento ele pode ser mais fácil ou mais difícil, mas o importante é que tenha uma reunião que a gente fala com frequência sobre esse tema, tá? M.  
**Ana Lucia:** É, e eu acho que para agendar com eles, esse formato aqui que eu tô falando da gente ter exatamente os entregáveis dentro de um cronograma, etc, pode facilitar. Eh,  
**Marcos Masuchi:** Sim.  
**Ana Lucia:** comunicação de tecnologia e área de negócio. Pode ficar complicado se a gente não tiver visualizando a mesma coisa.  
**Marcos Masuchi:** Sim,  
**Ana Lucia:** Eh,  
**Marcos Masuchi:** desculpa só,  
**Ana Lucia:** o ponto que pode falar  
**Marcos Masuchi:** desculpa, só um comentário rápido. E quando a gente coloca uma caixinha evolução da arquitetura fundacional, isso não ajuda, porque isso é muito etéreo e é muito abstrato. Então a gente precisa e pra gente, p\*\*\*, o Edu sabe o que é isso, né? Tá.  
**Ana Lucia:** Não, eu não sei. Acho que não é só negócio. Eu não sei. Então, por mais que a gente converse e tal, acho que tem que tá explícito, né? O que tá implícito precisa ficar explícito. Acho que esse é o ponto. Então, Q2, a gente vai evoluir a arquitetura fundacional.  
   
 

### 00:12:54

   
**Ana Lucia:** A gente precisa explicitar o que que é essa evolução que a gente vai fazer dentro do Q2. E essa evolução vai até quando? Qual, quais são os entregáveis e estimativas? Eu sei que é alto nível, tá gente? Ali. Aí depois disso a gente vai focar no use case de top upscell auto equity, onde vamos considerar fazer refinamento só no formato de criação de CCB mãe, certo? Então, se o cliente já tem CCB mãe, a gente cria uma filhote. Se ele veio da outra estrutura, aí pelo que o Edu falou, o Lucas abriu mão do formato aditivo pra gente fazer reestruturação para todo mundo. Aí na reestruturação a gente já cria o novo set documentos com a CCD. Mãe, boa. Aí eu tô na dúvida desses outros dois itens, jornada de autoserviço app e disponibilizar para operações via backoffice. Não entendi no escopo de top. Que que isso aqui quer dizer? M.  
**Amanda Martins Castanheira:** A jornada é ter essa jornada nova, que é o que a gente tá desenhando de autosserviço. Eh, a gente falou também com eles de começar pelo app, ser o canal principal, pode ser uma versão não nativa, tá? Então a gente entendeu, eles também entendem que pode ser um são entregas incrementais, não necessariamente ser tudo nativo uma primeira versão, mas via app.  
   
 

### 00:14:19

   
**Amanda Martins Castanheira:** E acho que é isso da jornada. Fala.  
**Carolina Gancev:** Aqui na Lua, a nossa proposta é a gente aproveitar esse momento para atacar algumas oportunidades de experiência de UEX na jornada de gestão do empréstimo, tá? Então, a Jô vem trabalhando há um tempo, explorando uma uma visualização dessas renegociações. A gente tinha criado no começo uma central de renegociação e aí a Jô fez teste de usabilidade, a gente entendeu que faz mais sentido trazer a renegociação de maneira nativa na forma como a pessoa enxerga o contrato dela, tá? Então, a gente tá trabalhando nessa visualização para que a gente traga as opções de renegociação de uma maneira mais eh intuitiva e com menos fricção do que existe hoje. Então, a nossa proposta é também, assim que, como a gente vai redeshar a arquitetura, a gente fazer uma experiência que reflita essa nova arquitetura e traga menos fricção para as pessoas fazerem as renegociações e reestruturações.  
**Gabriela Marques:** Mas eu não entendi ainda direito qual que é a mudança que a gente tem em relação à top quando a gente fala em alto serviço no aplicativo. Assim, se vocês puderem só dar uma pincelada rápida como é hoje e o que que a gente quer com isso aqui,  
   
 

### 00:15:44

   
**Carolina Gancev:** Uhum.  
**Gabriela Marques:** eu acho que dá para tangibilizar melhor. No.  
**Carolina Gancev:** Eu vou trazer meu ponto aí, Jô. Amanda, fique em vontade para me complementar. Hoje o Top ele tá, ele é visto, a gente já discutiu isso antes, né? Ele é visto como uma atribuição de originação, né? é um upscel ali de originação. Então ele fica numa jornada apartada no app, no sentido de que as pessoas elas enxergam a a possibilidade de top na dashboard inicial e não jornada de gestão do empréstimo. A melhoria que a gente quer trazer aqui é a apresentar a oportunidade de top numa jornada de gestão de empréstimo e de renegociação. Então, a gente aproveita o momento em que a pessoa, a gente tá falando, aí a gente melhora o storytelling, porque hoje na dashboard esses componentes eles ficam soltos, eh, sem contexto. Então, a pessoa vê ali várias outras coisas na dashboard junto com um componente de de top. A ideia é a gente levar isso também paraa jornada de gestão de empréstimo para trazer uma melhor convergência no contexto. Significa que aonde eu tô falando de dinheiro, onde eu tô falando de pagamento, é onde eu tô falando da pessoa pegar mais dinheiro.  
   
 

### 00:16:55

   
**Carolina Gancev:** E aí isso casa também que se a pessoa tá em nadimplente, a gente oferece o top como uma maneira dela sair da inadimplência, fica mais fácil essa conexão. Hoje, se a pessoa tá em nad implente, se ela tá em atraso, por exemplo, ela vê num lugar as parcelas em atraso e num outro completamente distinto a opção de top. E essas duas coisas não se conversam. Então tem uma oportunidade da gente convergir aqui, tá? M. Em  
**Eduardo Costa:** É, tem esse ponto. E assim, uma vez que hoje ele é impactado com o banner, ele começa a fazer experiência, ele tem opção de já fazer a biometria naquele momento e ele também pode atualizar alguns  
**Carolina Gancev:** em  
**Eduardo Costa:** dados cadastrais, só que depois disso acabou, não tem nada de experiência. Ele não tem acompanhamento de como que tá, ele não assina o contrato, ele não faz nenhuma outra atividade, ele consegue começar a fazer um autoserviço no app e aí depois ele segue um fluxo normal que um consultor vai entrar em contato, vai só confirmar algumas coisas, vai mandar o contrato e tudo mais. Eh, eu acredito que seja isso. Faz um tempo que eu não vejo a experiência, mas pelo menos era assim. E já a ideia mudou.  
   
 

### 00:18:03

   
**Carolina Gancev:** Edu, desculpa. Em alto a gente tem é um pouco melhor o autosserviço. Hoje a pessoa não entra em contato com o time de consultoria, ela consegue ver o status do andamento do pedido de top dela ali no próprio app. A gente trouxe esses status ali, mas ainda tem essa questão que se que a pessoa precisa assinar um um aditivo ou um novo contrato, né? Então, a fricção que tem na no fluxo de top é que hoje a pessoa pede o top ali em autoecit, mas a gente precisa mandar um novo contrato para ela. E aí a gente implementou esses status no app em que se a pessoa faz o login novamente, ela vê em que pack tá o contrato, ela pode ver se ela já assinou ou não. Isso para auto equity, tá? Eu não sei se em determinado momento desse fluxo tem um acionamento do time de consultoria, no caso de, por exemplo, a pessoa pediu, recebeu o contrato, mas não assinou. Eu não sei se a gente usa alguma régua aqui para falar: "Olha, você não assinou o seu contrato, você precisa entrar lá e assinar". Isso eu não sei te dizer, tá? Se existe essa régua que cai pro operacional, mas eu sei que a gente implementou os estatus para tentar facilitar um pouco esse alto serviço.  
   
 

### 00:19:03

   
**Carolina Gancev:** Em home equity não existe experiência. A pessoa, se ela vê o banner do top, se ela pede o top, ela fala: "O nosso time recebe uma mensagem que o nosso time vai entrar em contato". E aí é 100% pelo time de consultoria. Yeah.  
**Eduardo Costa:** Legal.  
**Carolina Gancev:** Isso,  
**Ana Lucia:** É que hoje o cliente tem a visão de que é automatizado,  
**Eduardo Costa:** E  
**Ana Lucia:** mas ele só faz a biometria no top, aí cai pro pra consultoria.  
**Carolina Gancev:** isso para autoeco  
**Eduardo Costa:** é porque tem tem em alta tem etapas ainda que alguém de formalização vai ter que fazer uma coisa em outra. e da nova experiência que vai ser entregue, a ideia é que seja de fato toda viaiço, que não dependa de ação de um consultor,  
**Carolina Gancev:** Eu  
**Eduardo Costa:** que ele consiga fazer etapa a etapa como é a experiência do consignado e que tudo dando certo ali em poucos minutos tudo vai funcionar, ele já vai ter acesso ao ao opcelã, né? No caso, o valor desembolsado  
**Ana Lucia:** Tá? E aí o a gente precisa, é dúvida, não sei mesmo, a gente precisa ter o fluxo de top no backoffice também ou a ideia é tentar direcionar todos os topups pro fluxo de alto serviço? É uma demanda isso aqui real.  
   
 

### 00:20:16

   
**Ana Lucia:** A gente precisa.  
**Carolina Gancev:** eu não sei dizer, na Lu, eu consigo pensar só nos casos de negociação de nadimplentes, tá? Talvez faça sentido ter o a disponibilização para backoffice do  
**Ana Lucia:** Não,  
**Carolina Gancev:** top.  
**Ana Lucia:** Mas tô inquente.  
**Carolina Gancev:** É, mas é isso. É usar o top começar alavanca, entendeu? Paraa pessoa pagar.  
**Amanda Martins Castanheira:** poderia ter plenente em teoria, a gente deixaria disponível e aí a política que decidiria se sim ou não, né, para de implente, de implente e disponibilizar pelo menos com pelo menos ter a visão visualização. Eu diria que aí se o cliente entrar em contato para reclamar de algum algum um problema que deu no processo, enfim, sobre o top, pelo menos teria que ter a parte de visualização. Conversando com Vabb, o Lucas, eles sempre pedem para pelo menos ser a mesma visão e o mesmo formato que tiver em múltiplos canais. Então, se tiver no app, depois vai ter também WhatsApp, vai ter um dia de office ser de uma forma mesma visão para todos os canais.  
**Gabriela Marques:** Eu acho que aqui o objetivo é autosserviço.  
**Amanda Martins Castanheira:** Ah.  
**Gabriela Marques:** É o nosso principal objetivo, inclusive a gente ter um autoserviço que ele consiga lidar com refluxo.  
   
 

### 00:21:44

   
**Gabriela Marques:** É refluxo que o cliente consegue se autosservir dentro da jornada que a gente entregou aqui para ele. Esse transbordo para o backoffice. Eh, eu acho que aqui talvez Amanda valha um papo com o time de CJ Tools para poder ver o que que eles estão construindo lá de portal de operações que vai servir para autoe equity, para seguros, porque a o core do negócio é o mesmo para todo mundo. E aqui, se a gente tiver algum transbordo, eh, eu acho que as regras precisam estar muito claras pra gente não dar um contrtrol C, conttrol V do que existe hoje, que é uma operação de formalização que ela empurra o cliente, né? Nós temos features hoje de formalização que resolvem problemas do cliente por a gente não ter uma jornada que saiba lidar com refluxo. Acho que isso não pode acontecer. a gente não pode sair da onde a gente tá hoje e ir pro mesmo lugar, só que numa ferramenta diferente. Tem que ter uma mudança de de mindset. Então aqui se a gente tiver esse transbordo e eu não sei se precisa ter ele no Q2, eu acho que também é uma é uma conversa pra gente puxar que seja o mínimo possível assim, o que que o que que o time precisa minimamente pra gente não perder esse esse lead, pra gente conseguir fazer essa essa conversão.  
   
 

### 00:23:13

   
**Gabriela Marques:** E aí regras muito claras do que que vem pro backoffice, porque esse cliente ele deveria conseguir se servir dentro do alerviço.  
**Eduardo Costa:** É, eu acho que a gente precisa realmente deixar bem claro, né, o que seriam as primeiras entregas, mas eu concordo de a gente priorizar o alto serviço, que é uma estratégia parecida com o que vai ser feito em first lowan, aonde inicialmente eles vão oferecer isso pros clientes que tm o maior potencial de conseguir fazer aosserviço de ponta a ponta, inclusive nas primeiras entregas e pros primeiros clientes, se algo der errado, não tem transbordo, a gente simplesmente aborta a operação. Isso é válido desde que a gente consiga controlar o número de clientes impactados, né? Então, por exemplo, aqui em TopAP, eu imagino que a gente consiga fazer isso, uma vez que, se a gente permitir, ter os dois fluxos rodando, ou seja, uma parte do dos clientes vai ser direcionado paraa nova, uma parte paraos para pro fluxo antigo. E aí, nessa inteligência de pré-aprovação pro fluxo novo, a gente poderia deixar alguns critérios específicos de quais vão ser os clientes que t o maior potencial de realmente conseguir fazer eh autoserviços ponto a ponto. Não sei se alguma questão de fum pode impactar ou algum detalhe eh da operação pra gente ter uma primeira entrega de fato fazendo aos serviço.  
   
 

### 00:24:33

   
**Eduardo Costa:** E aí eu acho que depois que a gente tem essa primeira entrega aí acho que começar essa preocupação de aonde entra a operação para fazer alguma atividade que vai ser necessária, como que vai ser um fluxo de transbordo. Eh, eu eu concordo que a gente não tem ainda essa estratégia. Acho que e também isso precisa ficar mais clara essa divisão, mas eu imagino que esse seria o melhor caminho, sabe? a gente primeiro focar em um em uma entrega onde não tem essa dependência de operação em transbordo.  
**Ana Lucia:** Eh, sim. E eu acho que com o cuidado de tudo que a gente tá desenvolvendo, pessoal, depois ser possível de plugar no WhatsApp por bote, por qualquer coisa, pela IA, né? Quando a gente fala de omnicanalidade, pra gente não ficar só preso em ecofice, não precisa ser a primeira entrega, mas no desenho de solução a gente ir deixando isso preparado. Então, de tudo que vocês estão falando, vejam se eu não entendi, tá? A gente tem duas iniciativas no Q2 dentro desse programa, evolução da arquitetura desse fundacional que a gente precisa discriminar. E aí quando eu falo iniciativa ela não gira mesmo. Uma iniciativa no gira com escopo detalhado. Toda semana a gente fazer atualização de status de te andou da semana anterior para essa quantos por c iniciativa avançou.  
   
 

### 00:25:48

   
**Ana Lucia:** Vá, né? E tem uma outra iniciativa e uma depende da outra aqui, entendo que não são paralelas que é top upside auto equity em jornada de autoserviço no app.  
**Carolina Gancev:** Lu, aí uma pergunta. Quando a gente fala de TopAP Opscel autoecity em jornada autoserviço no app, é na mentalidade do de como é hoje? Então a gente refazer a jornada como ela é hoje ou a gente trazer essa jornada ali na gestão do empréstimo a jornada nova,  
**Ana Lucia:** trazer a jornada nova.  
**Carolina Gancev:** certo? Tá?  
**Ana Lucia:** Uhum.  
**Carolina Gancev:** E a que é hoje, a que existe hoje, ela vai continuar existindo.  
**Ana Lucia:** Ela ela vai continuar existindo conforme o time de qual coisa me corrige aí, tá, Edu? Se eu confundi alguma coisa. Mas conforme o time de alto equity for migrando o top para cá,  
**Carolina Gancev:** Ela sai de  
**Ana Lucia:** para esse fluxo nosso, certo? A gente vai migrando.  
**Carolina Gancev:** lá.  
**Ana Lucia:** Até um ponto importante para compartilhar com vocês na alavanca de modernização de arquitetura. A gente tava fechando esses números até aí com com o Ricardo. Eh, o que a gente vai acompanhar nos nossos oas ali na parte de modernização, a nossa alavanca de modernização, a gente vai ter um composto de de várias coisas que a gente vai avaliar das da das modernizações associado a esse programa aqui.  
   
 

### 00:27:19

   
**Ana Lucia:** dentro do que a gente vai compor num índice ali de modernização, vai ser contratos que foram reestruturados pela nova arquitetura, tá? Então é importante que a gente vá acompanhando os contratos que estão sendo reestruturados na arquitetura antiga versus o que tá caindo no novo. Considera top, tá bom? E é uma bola dividida a gente e autoequit, porque se autoe equity não faz do lado deles a parte de top, a gente também não tem como fazer aqui. Então a gente tem que fazer uma entrega combinada, tá? Então tem uma parte de dependências dentro da iniciativa que é muito importante estar declarada e a gente dentro do cronograma imaginar quando é que essas coisas vão se encontrar e tá alinhado com com essas dependências. Então, a gente tem dependência de autoequity, a gente tem independência do time de motores de crédit strategy, tem algumas coisas aqui. E eu não sei se vocês já fizeram isso aí, dúvida mesmo, Carol, Giovana, se essa jornada nova que a gente tá falando de autoserviço, se a gente já bateu com SVEB e com o Lucas, se eles estão comprados com essa jornada, que é do produto deles no final do dia, né?  
**Carolina Gancev:** Eh,  
**Ana Lucia:** M.  
**Carolina Gancev:** batemos com eles. A gente é a jornada de de renegociação geral, não só topup, tá?  
   
 

### 00:28:40

   
**Carolina Gancev:** Renegociação, antecipação, quitação, como é que a pessoa faz o combo de o tal do combo de renego que a gente discutia. A gente traduziu isso para uma interface. Isso a gente tem desenhado. A gente não começou a desenhar a jornada de top, certo, Jô? Não olhamos para isso ainda. Ou você já tá olhando,  
**Jovana Caetano:** Eu já tô olhando sim.  
**Carolina Gancev:** tá?  
**Jovana Caetano:** Tem tanto a de Topap quanto a de Reneg. E aí de top a gente ia passar amanhã com o pessoal de alto, mas eu acho que ele ainda não,  
**Carolina Gancev:** Ah, tá bom.  
**Jovana Caetano:** ele não tá ele não tá no papo ainda.  
**Carolina Gancev:** Tá  
**Amanda Martins Castanheira:** A gente a gente colocou o pessoal ainda o auto Raul e  
**Carolina Gancev:** bom.  
**Amanda Martins Castanheira:** o Sony. E aí,  
**Carolina Gancev:** Tá.  
**Amanda Martins Castanheira:** a gente pode marcar  
**Carolina Gancev:** Depois que vocês validarem com eles, puxa comigo, eh, e talvez a Gabi na Lu também pra gente ver entre nós aqui. Uma vez que a gente validou entre nós, a gente leva ali pro Lucas e pro Svabel uma definição, tá?  
   
 

### 00:29:38

   
**Carolina Gancev:** O que,  
**Amanda Martins Castanheira:** Eu  
**Carolina Gancev:** só para vocês saberem o que a gente já fez do nosso lado, então a Jô tem tem trabalhado nesses desenhos, a gente já fez dois testes de usabilidade, moderado e não moderado. Eh, e agora a gente com os insightes do teste, algumas coisas a gente teve que redesenhar mesmo, porque a gente viu que não foi pra frente. A Jô trabalhou nesse redesenho, a gente vai testar novamente essa nova jornada e eu tô falando não da de top, a jornada ao serviço de renegociação geral. E aí, uma vez validado com os stakeholders da jornada de top, a gente vai testar também, tá? Yeah.  
**Amanda Martins Castanheira:** ia de jornada, beleza? Não, eu ia perguntar, Lu, você falou, tem uma dependência do time de auto, mas o time de auto actit não vai fazer a versão de top, né? Eles fizeram first low. E aí  
**Ana Lucia:** Mas a gente tem uma dependência,  
**Amanda Martins Castanheira:** agora?  
**Ana Lucia:** porque a jornada que a Juô desenhou, que entra por essa frente, passa pelos nossos componentes de proposta pra gente dar proposta de top. A gente cria a LAP, eu acho, já não lembro mais quem cria a LAP, se a gente ou a BU.  
   
 

### 00:30:44

   
**Ana Lucia:** E a gente joga paraa BU, porque a orquestração da jornada depois da oferta é da BU. Então vai aparecer, não vai aparecer, o que que vai aparecer? Não é a gente aqui que vai definir, é a BU, porque é uma jornada da BU que vai se adaptando ao fluxo do cliente. A BU vai definindo se o meu cliente é forchilon, ele ve tudo. Se o meu cliente é um cliente de top, eh, a jornada mínima para ele é isso. E dependendo da validade do que eu já tenho aqui armazenado, eu não exibo. Então, tem um mix aqui, né, do que a gente faz. A gente faz uma parte e a gente joga para bu, pelo que eu lembro. Não sei se mudou alguma coisa disso.  
**Eduardo Costa:** assim, eh, sim, é dessa forma, mas do que a gente tem conversado é que a o objetivo desse time é de fato garantir a experiência completa de reestruturação top. Então eu concordo que é auto que vai definir o que o que tem que acontecer em Topap, mas se precisar de fato ter algum esforço de desenvolvimento de engenharia, nem que seja para configurar esse workflow para Top, seria esse time aqui que faria, né?  
**Ana Lucia:** Tá bom.  
**Eduardo Costa:** Eu entendo que deve ser pequeno, porque os principais componentes da jornada, eles já vão ser entregues na jornada de primeira originação, que é fazer biometria, documentos, dados adicionais, dados de pagamento.  
   
 

### 00:32:12

   
**Eduardo Costa:** Depois eles vão colocar outros de outros tipos de comprovante, pistoria. Então, talvez a gente vai ter que de fato construir um workflow, onde vai ter etapas diferentes, fazer alguns ajustes. Então, a gente tá considerando que esses ajustes mesmo vão ser feitos pelos pelo time aqui de reestruturação.  
**Ana Lucia:** Mas tem essa parte importante que é definir esse fluxo,  
**Eduardo Costa:** Isso.  
**Ana Lucia:** que eu acho que é tanto a parte da experiência tem que tá aprovada pela BU, quanto a questão de negócio. A BU também tem que avaliar sobre o que que a gente vai exibir nessa jornada pro cliente. É só biometria, se eh tem a sempre aulas da atualização do DUT, né? Como é que a gente vai fazer a atualização do Dut? Precisa fazer do formato de CCB mãe? Não precisa? Eu não, né? Eu acho que se o cliente já vem na CCB mãe, não vai precisar fazer a atualização do DUT, mas se ele tava no formato antigo e a gente for reestruturar para CCB mãe, vai ter que fazer atualização. Eh, então tem algumas coisas sobre o fluxo de negócio que a gente vai ter que definir e tudo bem, eu concordo. A gente executa para criar menos gargalo, menos dependência. Por isso que eu acho que é importante assim, a gente criar essas duas iniciativas no Gira com o escopo completo dela.  
   
 

### 00:33:22

   
**Ana Lucia:** Essa iniciativa se propõe ao quê? e a gente detalhar e a gente toda toda a agenda dessa aqui a gente passar por uma visão que seja no Gira ou puxando do Gira pra gente também garantir que a gente não tá criando vários materiais diferentes e que a fonte da verdade do cronograma, do que tá detalhado, é o que o time também depois vai ver, né? Boa. Aí que três, a gente entraria nas renegociações, certo?  
**Amanda Martins Castanheira:** Certo.  
**Ana Lucia:** que eu chamo de renegociação, mas nem tudo é renegociação. Tem coisa que negociação, tem coisa que é renegociação. Vou vou mudar, né, nas negociações. Aí aqui a gente trataria das negociações e a gente traria alguma coisa de outros canais também para para TopAP ou não? Não sei se vocês chegaram a pensar sobre isso.  
**Amanda Martins Castanheira:** Não, a gente não chegou a pensar entrar nesse detalhe.  
**Gabriela Marques:** Iss é uma, acho que é uma boa provocação, Amanda. Eu acho que vale a gente pensar, porque como no Q2 a gente tá falando de app, eh, eu acho que vale pensar em novos canais para Top no Q3, em paralelo a disponibilização dessas reestruturações dentro do do aplicativo. E aí quando a gente fala dessas reestruturações, eu acho que vale também eh eh são vários tipos de reestruturação.  
   
 

### 00:35:06

   
**Amanda Martins Castanheira:** По.  
**Gabriela Marques:** Eu sei que em termos de solução vai tá tudo pronto, né? a gente conseguiria, por exemplo, ligar e deixar o cliente brincar ali com o contrato dele ou até mesmo o time de negociação brincar também, porque a gente já estaria preparado e habilitado para meio que fazer qualquer conta com esse contrato. Eh, e aí eu sei também que o Sérgio ele deu um pushback sobre aquele cronograma de reestruturação, de casos de uso de reestruturação que a gente mostrou. Eh, porque a cabeça dele é é isso, exatamente isso que eu falei, estaríamos pronto para fazer tudo ao mesmo tempo. Eu acho que só vale alinhar aqui estratégia nossa de produto, engenharia, design e negócio. Talvez seja arriscado a gente ligar tudo ao mesmo tempo. Eu sei que é contra o que o Sérgio trouxe ali na reunião.  
**Marcos Masuchi:** Bom,  
**Gabriela Marques:** Fala, Mazuk.  
**Marcos Masuchi:** ô, posso roubar a tela um minuto só para nesse tema que você tá falando que é um slide que foi mostrado na mantit que eu  
**Gabriela Marques:** Pode.  
**Marcos Masuchi:** acho que tem tem relação com isso aqui. Deixa eu ver se eu consigo. Vocês estão vendo aí?  
**Gabriela Marques:** Agora sim.  
**Marcos Masuchi:** Tá dando para ver ou não?  
**Gabriela Marques:** Uhum.  
   
 

### 00:36:29

   
**Marcos Masuchi:** Eh, não. Então, esse é um slide que o que o Lucas mostrou na Manthly ali junto com o Svabel, né? Então, a forma como eles estão olhando reestruturação é assim, ó. Existem produtos de reestruturação. Então, você tem data de vencimento, extensão de prazo, mudança de taxa, prização de parcela, postergação, isenção de cargos, desconto quitativo e renegociação avançada. Imagina que quando a gente fala produtos de reestruturação, é tudo isso aqui, certo? Parece que é muita coisa na minha visão, tá? Mas é o que a Gabi falou, de repente a gente tá a gente tá entregando os componentes de forma eh conjunta ali, todo mundo junto. Só que a forma como eles estão olhando de negócio é que em algum momento, acho que isso aqui vai ser priorizado, porque eh vou dar um exemplo aqui, tem uma linha que foi discutida que é elegibilidade sobre portfólio. Ó, as elegibilidades elas são pequenas. Você existem produtos aqui que a gente tem muito que evoluir ainda em políticas. Então o que eu quero dizer é que é que obviamente que é o que você tava falando aí, Gabi, vai existir uma visão de negócio associada a collection, associada a a prevenir cliente adimplente, a ficarem adimplente, proativo, reativo, que vai dar graus de importância distintos para esses produtos aqui.  
   
 

### 00:37:41

   
**Marcos Masuchi:** E eu acho que a forma como a gente tá olhando para isso, eu acho que a gente precise mudar, que a gente tá falando sobre central de renegociação, aonde é como se tudo fosse tá dentro do aplicativo. Eu lembro das das telas que a gente mostrou do app nas últimas reuniões, onde tá tudo ali, como se fosse uma listona, um menu que você entra no restaurante e tá tudo ali, que você vai escolher o que você quer. Eu não sei se a visão vai ser essa, de fato, tá? Eu tô provocando aqui, eu não, eu de fato não sei. Então, por isso que eu acho que a gente precisa pensar sobre, sobre o que negócio entende que é importante, o que que a gente entende que é importante do ponto de vista de Prodtech, design e whatever e combinar como que a gente vai fazer as coisas. Porque quando a gente vê uma caixinha no Q3 reestruturação, pô, me dá medo assim, p\*\*\*, nós vamos entregar tudo. É meio, não sei, tá? pra gente pensar aqui em conjunto.  
**Carolina Gancev:** Ô, Mazuk, é muito bom esse esse ponto. E aí, só para trazer do ponto de vista de design, a gente desenha considerando tudo, por cenário futuro, a gente vai ter tudo isso disponível no app e a gente precisa já desenhar pensando na escalabilidade.  
   
 

### 00:38:50

   
**Carolina Gancev:** Então, se eu desenho pensando no micro do que a gente vai ter no começo, eu não consigo, é muito mais difícil escalar. Então, o que que a gente tá fazendo? a gente tá desenhando, contemplando tudo e a gente entende que vai ter uma inteligência por trás que vai mostrar só o que a pessoa tá elegível a fazer ou qual é o next back offer pra pessoa a partir da inteligência que a gente tá construindo aqui, tá? Então, só para você entender porque que a experiência que você viu contempla tudo, porque a gente precisa pensar no todo e depois a gente vai tirando para que a experiência não fique cagada conforme a gente vá adicionando funcionalidades ou produtos ali, tá? Yeah.  
**Marcos Masuchi:** Não tá entendido, mas vamos supor que a hipótese seja essa.  
**Carolina Gancev:** Eu  
**Marcos Masuchi:** Mas quem tá construindo essa inteligência que vai mostrar next best offer e quem tá conectando isso de  
**Carolina Gancev:** eu tava entendendo que a nossa arquitetura ia fazer isso,  
**Marcos Masuchi:** negócio?  
**Carolina Gancev:** mas eu posso estar com entendimento errado.  
**Ana Lucia:** Vamos lá por partes.  
**Eduardo Costa:** A ideia é que quando isso  
**Ana Lucia:** Acho que tem a ver com a elegibilidade que vai vir das políticas, sobre o que que a gente vai exibir para aquele cliente.  
   
 

### 00:39:48

   
**Ana Lucia:** Então, não é simplesmente um menuzão que nem a Carol falou, é para esse cliente quais são as melhores ofertas que eu preciso exibir para esse cliente agora. Então, a gente tá considerando, por exemplo, consumir os scores lá de de date de de MLE com o pessoal do Caio Queen ali, que a gente hoje já tem um um score que fala a probabilidade do cliente ficar em Nadimplente em 30 dias, né? E a gente subutiliza super esse score. Então a ideia é numa política a gente usar esse score e conhecendo o perfil do cliente aqui dentro falando para ele não ficar em nada de implente daqui 30 dias, que que eu ofereço para ele de opção de reestruturação, né? Agora tem coisas que tão ali, por exemplo, eh, alteração de data de vencimento é uma alteração, mas não é uma reestruturação, tá? Aí acho que é só um cuidado. O outro ponto que aí o Sérgio bate muito nessa tecla, Érica, só pra gente, o grupo não perder isso em vista de mente, é em termos de como a gente deveria fazer reestruturação, deveria ser a mesma forma para tudo, exceto por exemplo data de vencimento, porque eu não preciso reestruturar o contrato para fazer uma alteração de data de vencimento, né?  
   
 

### 00:41:09

   
**Ana Lucia:** A gente pode até colocar na mesma área, mas o mecanismo por baixo é só uma alteração, não é uma reestruturação de contrato. Eh, a reestruturação deveria funcionar igual para todo mundo. Eu pego a dívida do cliente, trago a valor presente e reestruturo esse contrato para eliminar várias das complexidades sobre a forma como a gente reestrutura o contrato hoje, né? E aí vai ter outros desafios sobre o que o fundo permite, não permite, que aí o Sérgio não quer que a gente se limite ao fundo, que a gente troque o cliente de fundo e afins. Então, a gente acho que ainda tem bastante coisa do ponto de vista de negócio também pra gente detalhar quando a gente fala das reestruturações, pra gente garantir o que que a gente tá pensando de plataforma de de engenharia vai conectar nisso que a gente tá falando, né? Yeah.  
**Marcos Masuchi:** Sim. Ó, Amanda, deixa eu só fazer um comentário rapidinho aí, já abro para você falar rapidinho. Eu e e eu tô totalmente de acordo com essa estratégia, Anal a a a construção da reestruturação ou das alterações que a gente quer fazer, ela tem que ser a mesma e vai sair do mesmo componente. Isso tá estressado já. A próprio Sérgio também já falou 200 vezes isso pra gente e eu tô de acordo.  
   
 

### 00:42:16

   
**Marcos Masuchi:** O que eu acho que a gente precisa trabalhar mais é a sua última frase, é como que vai vão ser essas regras então junto com o negócio, de forma que a gente vá mostrar cada uma daqueles menuzinhos ali pro cliente, que é o que a Carol falou, a gente tá construindo o todo e vai ter que ter uma inteligência que mostra o que que o cliente vai receber, em qual momento. essa inteligência pode vir de elegibilidade, ela pode vir de algum score, ela pode vir de algum modelo de propensão. Então essa parte que para mim não tá muito clara, mas talvez você fala você vai falar sobre esse ponto aí, Amanda.  
**Amanda Martins Castanheira:** Eu ia até voltar do que a Gabi tava falando de, acho que é isso, a solução seria talvez a mesma, quase a mesma para todas as reestruturações, mas talvez ter a estratégia do rollout por ees. Acho que era nesse caminho. Então o plano é, vamos pegar um, depois amplia para outro, depois para outro para não virar tudo de uma vez. Acho que era nesse sentido, né?  
**Marcos Masuchi:** Não. Sim, mas mas é que aí você tá pensando na execução. Eh, eu acho que a gente tá fazendo uma provocação assim eh também sobre qual o desenho final que a gente quer, tipo, o que que a gente quer como desenho final e entrega final.  
   
 

### 00:43:28

   
**Marcos Masuchi:** Nós queremos, eu vou, eu vou falar aqui, não sei se é isso, tá? Mas nós queremos que todos os componentes sejam produzidos do da mesma todos os produtos e soluções saiam do mesmo componente. Vão ser reestruturações distintas, cada uma vai ter seu jeito. Isso vai ser mostrado pro cliente final numa experiência única, eh, numa uma forma única ali num menu, não sei como é que a gente vai chamar, só que o o a cada cliente vai ver um produto a depender de uma regra que nós vamos criar. E essa regra, ela vai ser um score, ela vai ser uma uma elegibilidade e e orquestrador ali, entre aspas, que eu não sei de onde vai vir, que vai mostrar isso pro cliente.  
**Amanda Martins Castanheira:** S  
**Marcos Masuchi:** Esse é o desenho final. Aí o que você tá falando é no processo de execução, talvez a gente queira faziar isso ou talvez não, certo? Então a gente pode querer fazerar isso ou pode não ou pode ter que fazer ou não, mas é o caminho para chegar no desenho final. M.  
**Amanda Martins Castanheira:** Isso. E aí a solução? Sim. E aí, como que a gente faz essas entregas? Se faz sentido realmente em fase ou não?  
   
 

### 00:44:30

   
**Amanda Martins Castanheira:** Eu entendo que sim, até para ir testando e ver solução e arquitetura.  
**Ana Lucia:** É, eu acho que a gente não pode entregar menos do que o cliente já tem hoje. Então, e hoje é pouca coisa, né? É alteração de data de vencimento e mais uma coisa.  
**Carolina Gancev:** Self service 100% alteração de data de vencimento e é só alteração de data de vencimento.  
**Gabriela Marques:** Não tem isso.  
**Carolina Gancev:** Nem a antecipação de parcela é 100% self service.  
**Ana Lucia:** Ah, coitada.  
**Carolina Gancev:** Aitação vai pro chat.  
**Ana Lucia:** É, mas eu acho que assim, a primeira entrega tem que ser a gente garantir que o mínimo, que é o que ele tem hoje, que é o mínimo, a gente entrega. E aí depois cada user case aqui a gente tem que ver como a gente vai, a provocação do faz sentido, que é como é que a gente vai fazendo isso aqui. A gente vai colocando por opção, por perfil, por perfil de cliente, tipo, vamos trabalhar um perfil X de cliente e aí esse perfil vai ver tais opções. Eu acho que isso a gente ainda precisa dar uma aprofundada, né?  
**Marcos Masuchi:** É,  
**Ana Lucia:** M.  
**Marcos Masuchi:** e aí sendo prático aqui, o que a gente pode fazer na reunião da semana que vem com Lucas e com Sveel, vamos levar esta discussão com uma proposta, ó, nós estamos produzindo tudo, vai sair do mesmo componente, tem todos esses produtos aqui que, by the way, a gente tem aqui a visão que foi mostrada no na MFL de auto equity, como que o negócio está enxergando.  
   
 

### 00:45:53

   
**Marcos Masuchi:** E a gente vai, a nossa experiência vai ficar dessa forma. A gente tá construindo uma estratégia com uma inteligência que vai mostrar a solução. Queremos alinhar isso com vocês aqui para ver se tem alguma visão diferente disso. Como é que a gente concatena essa visão que a gente tem com a necessidade de negócio em si, porque eu vou pegar um ponto que a Giovana colocou no chat aqui que é importante. Em algum em algum momento a gente definiu, se eu não me engano, que seria redução de parcela. Então a discussão ela, eu eu lembro disso, acho que teve algum documento nosso que a gente colocou isso. Então a discussão ela vai, ela vai e volta. é natural, né?  
**Carolina Gancev:** Por isso eu queria ehos finais pra gente eh convergir alguns termos aqui. Masuk, você pode mostrar aquela tela de novo, por favor, do slide? Eh,  
**Marcos Masuchi:** Posso?  
**Carolina Gancev:** porque o que o que o negócio tá trazendo e chamando de produto, na nossa visão de produto, deveriam ser as funcionalidades, porque cada produto desse é uma tarefa que a pessoa vai realizar na jornada a partir de uma funcionalidade que a gente vai disponibilizar. E o que a gente tá chamando de use case, como a Jo colocou aqui, que é a redução da parcela, na verdade os use case são as linhas.  
   
 

### 00:47:10

   
**Carolina Gancev:** Então eu tenho o use case ad implant, o use case 1 a 30, o use case 3060. Então, só pra gente harmonizar os termos aqui, use case é o perfil de usuário que vai ter acesso às funcionalidades ou não. O produto é reestruturação do empréstimo. As funcionalidades dentro desse produto é data de vencimento, alterar a data de vencimento, fazer a extensão do prazo. E aí a gente vai entender quais a a o faseamento dessas funcionalidades, por qual a gente vai começar e para quais casos de uso a gente vai atacar. E aí precisa est com certeza plugado eh e e sincronizado com o que negócio também tá enxergando para mudanças de políticas,  
**Marcos Masuchi:** Sim.  
**Carolina Gancev:** tá? Então acho que vale a gente também ter essa essa harmonização dos dos termos aqui, porque a gente já viu que nesse contexto de reestruturação os termos eles são muito importantes, porque cada um fala uma coisa e no fim a gente não se entende, tá? M.  
**Marcos Masuchi:** Perfeito. Linguagem ubíqua, segundo o domain driven design.  
**Carolina Gancev:** É isso.  
**Marcos Masuchi:** Alô.  
**Ana Lucia:** Eh, não, mas esse ponto ele é importante, né? Os termos eles são importantes.  
   
 

### 00:48:18

   
**Ana Lucia:** O que eu também ia aproveitar aqui um minutinho que a gente tem, eu acho que vale a gente voltar na sexta-feira com um material refinado antes da agenda de terça com o Vabbel, Lucas e Afins pra gente levar essa visão um pouco mais objetiva e clara, pessoal. Q2 são duas iniciativas. Qual que é o objetivo de cada iniciativa e como é que a gente tá nesses temas agora? E a gente já dá um spoiler, Carol, eu, você e Gabi. Olha,  
**Marcos Masuchi:** M.  
**Ana Lucia:** então a parte dessa jornada aqui, calma, respirem, passará por vocês, vamos validar em breve com vocês, né? Pá, pá, que três a gente vai falar das reestruturações, né? O, e aí eu acho que a gente tem que ter claro esses pontos aí, né? o que que é o use case, o que que é feature, funcionalidade, etc. Pra gente trazendo uma visão que seja fácil da área de negócio compreender, né? A comunicação aqui ela é bem importante porque esse tema ele é denso, né? Então, cada terminho que a gente usa nesse tema aqui se torna mais relevante ainda. Eu ia sugerir a gente fazer um flop na sexta antes da agenda de terça-feira.  
**Carolina Gancev:** Eu não tô na agenda de terça, então não sei quem quem mandou.  
   
 

### 00:49:39

   
**Carolina Gancev:** Se puder colocar eu e a J,  
**Ana Lucia:** Mas eu também não sei, Amanda,  
**Carolina Gancev:** por favor.  
**Ana Lucia:** se tem alguma coisa combinada, tá ali com SV e com o Lucas da gente voltar com eles.  
**Amanda Martins Castanheira:** Não, acho que vale levar tanto esse plano quanto experiência. Talvez já usa mesmo essa agenda, já faz um um refinamento de dos  
**Marcos Masuchi:** Ô, Amanda, e cava e cava você um espaço toda sexta-feira de manhã no GT de Auto  
**Amanda Martins Castanheira:** temas.  
**Marcos Masuchi:** equity para você você deveria ter um espaço lá de um minutinho para você fazer um resumão sobre o que tá sendo discutido em estruturação e reestruturação, tipo um minutinho, você fala: "Gente, eu preciso de dois minutinhos".  
**Amanda Martins Castanheira:** Так.  
**Marcos Masuchi:** E aí você fala, você faz um, dá um tweet dessa discussão que é bem importante que o time de lá fique. Aí, não sei, na Lu, você concorda, Edua, e a galera de tecnologia?  
**Ana Lucia:** Sim, mas eu acho que também,  
**Marcos Masuchi:** M.  
**Ana Lucia:** eu não sei se é o Edu ou o Rodrigo, mas tem um dos dois que estão entrando também nesse GT, né? Yeah.  
**Marcos Masuchi:** É, mas eu acho que tem que entrar com é,  
**Amanda Martins Castanheira:** para falar.  
   
 

### 00:50:35

   
**Marcos Masuchi:** tem que entrar com talvez alguma com alguma atualização.  
**Ana Lucia:** como atualização.  
**Marcos Masuchi:** E do outro lado, alguém de auto equity, eu não sei se esse é o melhor modelo,  
**Ana Lucia:** Eu  
**Marcos Masuchi:** tá? Tô falando alto aqui, não sei, pode ser uma grande besteira. Alguém de autoecity também deveria estar ouvindo aqui alguém que tá lá. Eh,  
**Ana Lucia:** acho que sim.  
**Marcos Masuchi:** no  
**Ana Lucia:** Eu acho que a gente pode trazer o minimamente uma ação Aurélio e  
**Marcos Masuchi:** fundo  
**Ana Lucia:** algum PM para essa agenda que o pessoal trabalha.  
**Carolina Gancev:** Eu posso trazer a Rafa também.  
**Marcos Masuchi:** é no fundo a gente nos falta do de uma da cola do do Aí,  
**Ana Lucia:** Yeah.  
**Carolina Gancev:** Eu trazer a Rafa também. É,  
**Marcos Masuchi:** Gabi, pensar nisso assim,  
**Carolina Gancev:** no momento eu sou a única pessoa que tô nos  
**Marcos Masuchi:** nessa cola de estruturação  
**Carolina Gancev:** dois, mas eu não consigo fazer a cola sozinha. Acho que eu precisamos de mais pessoas.  
**Marcos Masuchi:** e Eu acho que a cola são esses dois programas mesmo, porque porque os outros eles andam eles, né, seguros não tem nada a ver com aqui e e os outros de de os outros são satélites também. Acho que são os dois principais. M.  
**Ana Lucia:** Tem outra cola aqui que vai ser importante que é collections.  
**Marcos Masuchi:** Ah,  
**Ana Lucia:** Collections depende também de estruturação,  
**Marcos Masuchi:** boa.  
**Ana Lucia:** reestruturação, tá? Eh, a gente, eu não sei se todo mundo tem essa visão, a gente tá atrasado, mas é importante. A gente tá falando do cor da empresa. Tudo depende disso aqui que a gente tá fazendo, porque é daqui que a gente cospe eh proposta de empréstimo, reestruture e etc.  
   
 

### A transcrição foi encerrada após 00:52:34

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr