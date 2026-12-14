# ð Observações  

 24 de fev. de 2026

## Novo AE - crédito

Convidados [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tega](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Rafael Lima Batista](mailto:rafael.batista@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues](mailto:marcelo.rodrigues@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br)

Anexos [Novo AE - crédito](https://www.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjAyMjRUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.txlxlz92k6ua) 

  

### Resumo

O grupo discutiu o Primeiro Marco de Crédito e Perfil Ouro, que utilizará um fluxo de *rollout* (não um Teste AB) com filtros inteligentes e critérios estáticos para direcionar *leads* novos do perfil ouro para uma nova esteira de análise de crédito (10%), sem alterar a Pré-Qualificação existente. Aurelio Saraiva, Tega, Gustavo De Paschoa Nolasco De Castro e outros participantes alinharam a necessidade de flexibilidade nas políticas de crédito, o foco inicial apenas em *first loans*, a temporariedade dos filtros de perfil ouro (confirmada por Tatiana Nogueira), e a marcação das políticas para monitoramento (sugerida por Gustavo De Paschoa Nolasco De Castro e Tega). Fernando Guimaraes De Andrade Ferreira Dos Santos e Marcelo Lucio Onofre Nogueira abordaram o futuro da esteira atual e a importância de modelar regras de reprocessamento no orquestrador, enquanto Renan Santos propôs novas políticas de Elegibilidade e Análise de Crédito para a primeira entrega.

### Detalhes

  - **Discussão sobre o Primeiro Marco de Crédito e Perfil Ouro**: O grupo iniciou a discussão sobre o aprofundamento na área de crédito, focando inicialmente no perfil ouro para o primeiro marco. Este marco visa a clientes com *leads* mais simples, sem grandes intervenções antes da Pré-Qualificação (PQ). Após a PQ, será realizado um pré-filtro para segregar o público em grupo de teste e grupo de controle, direcionando o grupo de teste para uma nova análise de crédito ([00:00:00](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.jpohyyuvwlo8)).
  - **Nova Análise de Crédito e Critérios para Perfil Ouro**: A nova análise de crédito será aplicada a uma porcentagem do público, possivelmente 10%, que será direcionada para uma nova esteira. Neste primeiro marco, o foco no perfil ouro implica a rodagem de consultas de perfil ouro com as informações disponíveis do cliente para definir se seguem para a nova esteira. O objetivo é discutir como será essa nova análise de crédito ([00:00:57](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.nlxchdut2d2c)).
  - **Fluxo de Teste AB e Bifurcação da Esteira**: Foi confirmado que a PQ existente não sofrerá alterações ([00:00:57](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.nlxchdut2d2c)). O fluxo incluirá um Teste AB (posteriormente corrigido para fluxo de *rollout*) para bifurcar o tráfego de clientes com base em critérios estáticos. A esteira atual manterá a análise e aprovação de crédito inalteradas, enquanto uma nova análise e novas políticas de elegibilidade serão aplicadas à nova esteira ([00:01:50](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.sfj2wjqdnvft)) ([00:06:55](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.g2lhmnusvqrd)).
  - **Critérios Estáticos e Filtros Inteligentes**: O grupo discutiu os critérios estáticos usados para o Teste AB, que incluem um "filtro inteligente" para aumentar a probabilidade de selecionar perfis ouro, com base em informações como ser proprietário do veículo ou não ter dívidas no veículo ([00:02:54](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.y5gel81al5ek)). A intenção é usar esses critérios como filtros para reduzir ruídos e focar em *leads* com maior probabilidade de serem clientes ouro ([00:03:49](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.b8jvjzq4wpof)).
  - **Seleção Randômica e Volume Mínimo de Teste**: Após a aplicação dos filtros inteligentes, a quebra do grupo de teste será feita de forma randômica ([00:03:49](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.b8jvjzq4wpof)). O objetivo inicial não é o volume, mas testar a esteira de ponta a ponta, podendo ser apenas um ou dois casos; a porcentagem de 10% será ajustada com a ajuda do Analytics, se necessário ([00:05:57](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.78cmfya3plxk)).
  - **Natureza do Teste AB: Fluxo de Rollout e Critérios de Sobreposição**: Aurelio Saraiva esclareceu que o termo "Teste AB" se refere, na verdade, a um fluxo de *rollout* e não a uma comparação de grupos ([00:06:55](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.g2lhmnusvqrd)). Tega expressou preocupação em garantir a equivalência dos critérios de seleção para evitar sobreposição de testes internos, o que poderia distorcer a visão dos dados ([00:05:57](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.78cmfya3plxk)).
  - **Consistência do Lead no Fluxo (Retorno)**: Gustavo De Paschoa Nolasco De Castro perguntou se um cliente que entra no fluxo A (90%) continuará nele em acessos futuros, ou se poderia alternar entre os fluxos A e B ([00:07:41](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.5r60mtxipacl)). Foi esclarecido que, para a primeira versão, apenas os *leads* novos serão direcionados para a nova esteira; se o *lead* retornar (ser um *lead* de retorno), ele cairá na esteira antiga, embora a versão futura preveja o tratamento de *leads* de retorno na nova esteira ([00:08:34](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.qjgnh0gxbfac)).
  - **Flexibilidade das Regras de Perfil Ouro**: O time discutiu a flexibilidade para ajustar as regras do perfil ouro dentro do fluxo de *rollout* ([00:10:07](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.ih8e5qnjfip1)). Foi confirmado que será possível modificar esses filtros para agregar ou remover critérios, com o objetivo de futuramente inverter a proporção de 90/10 para a nova esteira ([00:10:56](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.y4z43ox8k392)).
  - **Temporalidade dos Filtros de Perfil Ouro**: Tatiana Nogueira afirmou que o filtro de perfil ouro será temporário, necessário apenas para a primeira e segunda entregas. A expansão para outros perfis na terceira entrega permitirá remover a dependência desse filtro e aumentar o percentual de *rollout*, eliminando consultas custosas ([00:12:44](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.huyu1989krel)).
  - **Nova Análise de Crédito e Flexibilidade de Retornos do Motor**: Tega levantou dúvidas sobre a nova análise de crédito, perguntando se o motor incluirá retornos flexíveis, como carência e prazo máximos, em vez de serem *hard coded* ([00:13:46](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.ve9kzzbh58lz)). Aurelio Saraiva concordou que a política deve ser flexível e não *hard coded* na primeira versão, dependendo apenas de possíveis limitações técnicas ([00:15:01](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.mrcqpzz34fei)).
  - **Escopo Inicial (First Loan) e Top-Up**: Foi confirmado que o foco inicial é apenas no *first loan* (primeiro empréstimo) ([00:16:28](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.jk25it45xhuc)). A funcionalidade de *Top-Up* será tratada separadamente pela frente de estruturação/reestruturação, devendo ser integrada ao novo processo em um momento posterior ([00:15:31](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.ylfi5ny21h4s)).
  - **Marcação de Políticas para Monitoramento**: Gustavo De Paschoa Nolasco De Castro e Tega discutiram a necessidade de marcar as políticas (1, 2, 3 ou N, X) pelas quais o *lead* passou para fins de monitoramento e controle de estratégias, o que não deve onerar o processo ([00:17:18](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.er6nhjnq1mxv)).
  - **Futuro do Teste AB e Esteira Atual**: Fernando Guimaraes De Andrade Ferreira Dos Santos perguntou sobre o fim do Teste AB e o desligamento da esteira atual, com o objetivo de que, em 2027, a esteira antiga seja desativada completamente ([00:17:18](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.er6nhjnq1mxv)) ([00:19:18](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.7kybjxm2ajk)). Foi confirmado que, após a evolução e inclusão de novos perfis, o filtro inteligente do Teste AB e a elegibilidade da nova esteira serão removidos, voltando-se a realizar a consulta de perfil ouro mais adiante no fluxo ([00:18:11](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.egwbxdqhdhed)).
  - **Gray Zone, Descarte e Evolução do Backoffice**: Foi discutida a gestão da *Gray Zone* (casos que exigem análise manual) ([00:22:21](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.51zehmnk6vrd)). Embora seja possível o motor retornar *Gray Zone*, tecnicamente, nesta primeira fase, isso será tratado como descarte (recusa), pois o envio para a esteira antiga causaria um atrito muito grande (o cliente teria que fornecer todos os documentos novamente) ([00:23:06](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.jt9jy4n38qwk)). A nova esteira, por não ter comunicação com a antiga e pela falta de um novo *backoffice* preparado, optará pelo descarte temporário para experiências complexas ([00:23:48](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.9s8imk6hgbh3)) ([00:27:01](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.y82tu2cojmtk)).
  - **Gray Zone e Estrutura Agnostica a Produtos**: Aurelio Saraiva sugeriu uma discussão futura para tratar a *Gray Zone* de forma agnóstica a produtos, visando criar funcionalidades de aprovação de crédito que sirvam a qualquer produto. Tega concordou com a proposta de ter componentes plugáveis independentemente do produto ([00:27:58](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.s0nen0h3anu6)).
  - **Fluxo de Reprocessamento e Orquestrador**: O time discutiu a necessidade de incluir um fluxo de reprocessamento na nova esteira, semelhante às propostas atuais que caem na mesa de análise ([00:29:11](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.uis2vvh66vv3)). Foi mencionado que a nova arquitetura utilizará uma ferramenta de orquestração (Temporal) que permitirá modelar as regras de retentativa e reprocessamento de forma mais simples e flexível ([00:35:12](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.5i7ctv9801hx)).
  - **Alinhamento sobre Reprocessamento e Plataformas**: Marcelo Lucio Onofre Nogueira alertou para a importância de não duplicar as funcionalidades de reprocessamento, já que as plataformas internas de *Credit Experience* já estão sendo construídas com essa capacidade e autonomia ([00:32:09](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.9oh9jxii0n53)). A regra de reprocessamento deve ser modelada no orquestrador e não na plataforma de parceiro (Crivo), para garantir a escalabilidade e o controle ([00:34:16](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.2jcv1dxswtjd)).
  - **Proposta de Novas Políticas de Crédito e Elegibilidade**: Renan Santos trouxe um ponto prático sobre as novas políticas necessárias para a primeira entrega, que incluem uma nova política de Análise de Crédito (AC) e a transformação de validações em políticas de elegibilidade (como Renditas e Flex Residência) ([00:36:04](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.9ukn2q5w36jw)). A ideia é usar a elegibilidade como *blocker* para garantir que os *leads* sigam na esteira apenas se as *features* necessárias (como comprovação de renda) estiverem disponíveis, já que elas não estarão na primeira entrega ([00:37:10](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.6g2a5x6i89ve)).
  - **Agendamento de Discussão sobre Políticas e Escalabilidade**: Fernando Guimaraes De Andrade Ferreira Dos Santos sugeriu marcar um novo encontro para discutir em detalhe como construir as políticas no Crivo e a melhor organização para a escalabilidade futura ([00:40:12](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.4rkxxbtz325y)). Tatiana Nogueira propôs que o time formule uma proposta para ser discutida no fórum na próxima semana ([00:41:04](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.izwl5rybqtd)).
  - **Revisão da Política de Rendas**: Rafael Lima Batista e Aurelio Saraiva concordaram que a política de rendas será inteiramente revista ([00:43:23](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.puh5sduuk673)). O time de *Trust* ficará responsável pelo desenvolvimento do componente de comprovação de renda, e a política de renda será reformulada de forma a ser reaproveitável entre *Auto* e *Home* ([00:44:31](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.ivkx96xt3fbw)).
  - **Experiência do Cliente na Nova Esteira**: Renan Santos apresentou a visão da experiência do cliente na primeira entrega da nova esteira, que será semelhante à atual, com tela de oferta, documentoscopia, dados adicionais e emissão de contrato ([00:46:39](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.97nl4r2rshxz)). Qualquer *lead* barrado nos critérios de fechamento de contrato no final da esteira será descartado, pois não haverá intervenção humana ([00:49:46](https://docs.google.com/document/d/10D88QioYGpa0V01B2ne-7Rfyn1Qi_RwULA-oVYAxgpo/edit?ouid=108913238464406425154#heading=h.c5seo1sd981a)).
  - **Otimização e Simplificação da Nova Esteira**: Aurelio Saraiva pediu que o time aproveite a oportunidade da nova esteira para otimizar e simplificar o processo, revisando a solicitação de dados e eliminando campos desnecessários da esteira antiga . A meta é "fazer como deveria ser corretamente" .

### Próximas etapas sugeridas

  - Fernando Guimaraes De Andrade Ferreira Dos Santos e a equipe do Tega irão desenhar uma proposta sobre as políticas de crédito para discussão na agenda da próxima terça-feira.
  - Renan Santos irá garantir que o link do Miro seja compartilhado com Gustavo De Paschoa Nolasco De Castro ou Rafael Lima Batista.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=2LEadwLTc1m10urAEkm_DxIUOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 24 de fev. de 2026

## Novo AE - crédito - Transcrição

### 00:00:00

   
**Tatiana Nogueira:** E eu vou pegar o do Peton que eu prefiro. Mas aí, então, só para fazer a abertura de novo, eh acho que esse é o primeiro papo que a gente vai começar a se aprofundar nessa parte de crédito. Eh, então eu queria, acho que é um papo bem aberto esse inicial, Aurélio. Não sei se tem alguma coisa do fluxo ali do Miro que vale a pena mostrar,  
**Tega:** M.  
**Tatiana Nogueira:** mas eh quer mostrar alguma coisa?  
**Aurelio Saraiva:** Não pode seguir aí. Tô abrindo aqui enquanto isso.  
**Tatiana Nogueira:** Tá bom, vai abrir aí. Acho que vale a pena, mas daí só relembrando, né, que daí a o primeiro milestone ali a gente tá focando no perfil ouro. Eh, então ali lades mais simples. Acho que não interfere muito aqui. Acho a única coisa que interfere é a gente vai ter a segregação do público teste eh logo depois da PQ. Então, antes da PQ a gente não precisa mexer nada. Da PQ para trás não mexe em nada. E aí, passando da PQ, se parou no grupo teste, grupo controle, que daí a gente já vai fazer um pré-filtro e aí isso somos nós, né?  
   
 

### 00:00:57

   
**Tatiana Nogueira:** Aí ele cai para uma nova análise de crédito. E aí acho que é isso que a gente tem que descobrir,  
**Tega:** M.  
**Tatiana Nogueira:** é essa essa imagem mesmo. Então vai lá para baixo naqueles 10% que a gente ainda nem sabe se vai ser 10%, se vai ser mais menos. Daí enfim, aí ele cai nessa caixinha de análise de crédito, né, nova. E aí depois, como a gente tá nesse primeiro milestone focando em perfil ouro, aí a gente faz aquelas consultas do do que a gente já consegui, né? Porque vai ter coisa que a gente ainda não vai ter dado do cliente. Então tudo que já der para rodar a de perfil ouro, a gente roda para definir se ele vai paraa esteira nova ou não. Eh, e aí acho que é começar a discutir isso. Então, como é que vai ser essa nova análise de crédito? Pode  
**Tega:** Uhum. Perfeito.  
**Aurelio Saraiva:** Tá,  
**Tega:** Ah,  
**Aurelio Saraiva:** vou perar aqui um ponto complementando na tática assim. Então assim, PQ, tá? Eh, essa é a PQ que já tem hoje, tá? Dentro do fluxo a gente não muda ela, tá?  
   
 

### 00:01:50

   
**Aurelio Saraiva:** Ela continua igual. Então, a gente tem aqui a o teste AB, né, que em si ele vai forcar o tráfego de cliente com base em alguns critérios estáticos, tá? Eh, esteira atual, tá? esteira atual, tem análise de crédito, tem aprovação de crédito, tudo igual como o que tem hoje, tá? E aí a gente vai deve rodar aqui eh uma análise de crédito nova, uma elegibilidade nova, né? Outras políticas para esteira nova, tá? Então é só para a gente vai bifforcar aqui, né? Uma com política diferente, né? Para para rodar o processo. Segue aí.  
**Tega:** Vamos lá. H, primeira pergunta ali. Quando você tá colocando que você vai fazer 90, qual o critério ali que você falou? São algumas regras estáticas. Vocês vão utilizar pro random dis, vocês vão utilizar, por exemplo, quero pegar o sexto e o sétimo dígito do CPF, que isso garante aleatoriedade pra gente. Como que vocês visualizaram ou qual seria assim, ó, vou pegar os eh um a cada 10. Passa um, deixa rodar outros nove.  
   
 

### 00:02:54

   
**Aurelio Saraiva:** Tá.  
**Tega:** no 11º você roda qual qual seria esse critério?  
**Aurelio Saraiva:** Eh,  
**Tega:** E aí depois eu falo o porquê da minha pergunta, tá? Eu não sei se você quer saber primeiro porque eu tô perguntando isso ou não.  
**Aurelio Saraiva:** tá. Quer comentar? Se quiser comentar.  
**Tatiana Nogueira:** Eu vou falar desse meu complemento, então, tá bom?  
**Tega:** aqui.  
**Tatiana Nogueira:** Eh, então são dois filtros ali,  
**Aurelio Saraiva:** Uhum.  
**Tatiana Nogueira:** né? Então, tem aquele primeiro filtro inteligente que que eu nomeei assim de da gente fazer alguns filtros para ter mais chance de ser perfil ouro.  
**Tega:** Tá  
**Tatiana Nogueira:** E aí esses critérios na minha cabeça aí,  
**Tega:** bom.  
**Tatiana Nogueira:** não sei Auréli se na sua também é isso, são os básicos ali. Então, tipo, ah, ele é dono do veículo, não tem eh, e que eu não sei se já vai dar para saber, né? Mas eh se não tem dívida no no veículo, eh acho que aqueles filtros básicos do perfil ouro, sabe? Na minha cabeça, é isso. E aí entra a questão randômica, que daí eu acho que é aleatório mesmo. Não sei, por na minha cabeça não tem nenhum filtro de CPF, não, tá?  
   
 

### 00:03:49

   
**Tatiana Nogueira:** É tipo, peguei esse grupo que tem mais chances de ser perfil ouro, né, com os filtros que eu fiz, com base ali nas informações do Lead Forner. Eh,  
**Tega:** M.  
**Tatiana Nogueira:** aí eu quebro o randômico aleatório mesmo.  
**Aurelio Saraiva:** É, vamos lá. Só vou só complementar a Tática novamente aí, tá?  
**Tega:** Tá.  
**Aurelio Saraiva:** Eh, então assim, no leador, tá? A gente pede algumas informações que são, digamos assim, que eu eu digo que são estáticas porque tá no formulário, tá? Então, a gente meio que a pessoa fala pra gente: "Olha, eu sou CLT", tá? E a pessoa também fala pra gente:  
**Tega:** Mhm.  
**Aurelio Saraiva:** "Ah, eu sou o dono do veículo." É uma verdade? Não, não é uma verdade, nem sempre, tá? Mas ela tá informando isso aí. Só que como esse é dois critérios pra gente passar paraa nova esteira para pra versão um, né?  
**Tega:** Угуm.  
**Aurelio Saraiva:** Então a gente vai usar isso já como critério, tá? para que quando a gente tiver que executar análise de crédito e elegibilidade, né, a gente não eh por que que eu vou rodar elegibilidade de uma pessoa eh para validar se ela é dona do veículo quando ela já disse para mim que não é dona do veículo, sabe?  
   
 

### 00:04:50

   
**Aurelio Saraiva:** É mais nesse sentido, né? Por que que eu vou analisar se ela eh se eu posso avançar com ela como  
**Tega:** Так.  
**Aurelio Saraiva:** sem comprovação de renda se ela já falou para mim que não é CLT? Então é, mas que é só um filtro assim para pra gente só reduzir os ruídos aqui nessa nessas etapas aqui, tá?  
**Tega:** Tá  
**Aurelio Saraiva:** Porque para chegar aqui a gente tá só trabalhando com probabilidade,  
**Tega:** bom.  
**Aurelio Saraiva:** ou seja, eu tô jogando lead com maior probabilidade de ser cliente ouro. Tem gente que eu só vou descobrir que é um cliente ouro lá no final da esteira e tá tudo bem.  
**Tega:** Uhum. Ah, por que que eu tô perguntando isso? que hoje na esteira atual a gente já tem algumas estratégias desafiantes, a gente já tá fazendo algumas seleções de público e que a gente garante pelo menos volumetria mínima. Então vocês estão criando uma variável random dist ou alguma outra coisa baseada em algum critério pelo que eu entendi, certo? Tati Auréli corrija. E esse random list é que vai gerar depois de todos esses cálculos, desses critérios de eh qual a tendência, ou seja, tem alta probabilidade de ser um cliente ouro?  
   
 

### 00:05:57

   
**Tega:** Tem. E aí você vai pegar 10% deles e jogar ali pra esteira nova. Para mim tá  
**Tatiana Nogueira:** da ideia pode ser que seja mais ou menos,  
**Tega:** entendido,  
**Tatiana Nogueira:** porque aqui o nosso objetivo inicial do primeiro milestone é testar a esteira ponto a ponta. Pode ser um caso, dois casos, né?  
**Tega:** tá?  
**Tatiana Nogueira:** A gente não tá preocupado com o volume. E aí eu não sei se esse 10% vai ser suficiente para um caso passar ou se vai ser muito,  
**Tega:** Uhum.  
**Tatiana Nogueira:** tá? Então isso eu tô vendo com Analytics para ajudar a gente.  
**Tega:** Tá legal? Porque como a gente já tem alguns testes AB e que a gente tá rodando políticas ali já dentro dos motores com teste AB, então meu receio é só depois a gente olhar exatamente esses critérios para ver se eu vou garantir essa eh essa equivalência ali do que eu já tô fazendo para não derivar só um determinado público e de repente a gente ter uma visão distorcida a respeito dos dados ou a a influência que a gente teria, tá? Então eu acho que esse é um primeiro ponto de  
**Aurelio Saraiva:** Tá, eu acho, ô ô Teger, só só acho queando, tá?  
**Tega:** atenção.  
**Aurelio Saraiva:** É que assim, a gente acabou chamando teste A B aí, tá?  
   
 

### 00:06:55

   
**Aurelio Saraiva:** Mas não é um teste A B, tá? A gente não quer avaliar se um público A é melhor que o público B, tá?  
**Tega:** Não, não,  
**Aurelio Saraiva:** Aqui,  
**Tega:** não,  
**Aurelio Saraiva:** na verdade,  
**Tega:** não,  
**Aurelio Saraiva:** é só é fluxo de rollout, tá?  
**Tega:** não, não.  
**Aurelio Saraiva:** Esse aqui é um fluxo de rollout,  
**Tega:** Perfeito.  
**Aurelio Saraiva:** não é comparação de grupo, grupo de controle, coisas assim,  
**Tega:** Não,  
**Aurelio Saraiva:** tá?  
**Tega:** não. Perfeito. É percentual de rollout e tá tudo certo. É só para ver se nesses critérios que vocês comentaram antes, de repente assim, olha, eu tô pegando o sexto e o sétimo distito, que é exatamente o sexto, sétimo que eu tô ali no que eu estou fazendo um teste de melhor perfil e assim por diante,  
**Aurelio Saraiva:** Uhum. Ah, tá. Não entendi. Beleza.  
**Tega:** entendeu? Só pra gente não criar um uma situação, tá? Então é só pra gente bater exatamente ali se é randômica que a gente tenha ou se ele tá utilizando isso. A minha pergunta foi muito mais tática mesmo ali para evitar com que eu tenha overlap ali de decisões, entendeu?  
   
 

### 00:07:41

   
**Tega:** De repente assim, olha, tá passando pela novaesteira só os caras que são, na minha política teste de, sei lá, veículos de 152 anos, só placa preta, entendeu? Coisas assim, só para evitar. E depois na hora que eu for mensurar também as políticas ali, eu vou deixar o Gas falar que senão eu vou vou tomar muito tempo. Você pode falar lá, que depois eu tenho uma outra pergunta ali.  
**Gustavo De Paschoa Nolasco De Castro:** Não, não. Beleza. É a minha primeira dúvida aqui, eu tô, eu acho que vale a gente batendo tipo do começo pro pro final da da esteira. Aí minha dúvida é o seguinte, esse cara do teste AB, a ideia é que ele seja controlado? Vou dar um exemplo. O cara que ele entrou sempre pelo fluxo A, a ideia é que a gente chamar de fluxo Aos 90% aqui. A ideia é que se ele entrar uma outra vez na esteira, ele também siga por este fluxo A ou ele pode ficar trabalhando entre A e B? Essa é a primeira dúvida.  
   
 

### 00:08:34

   
**Tatiana Nogueira:** E ele pode cair, tipo, a gente não vai filtrar, né? Por exemplo, você tá falando assim, eh,  
**Gustavo De Paschoa Nolasco De Castro:** É porque é mais um fluxo de teste controlado.  
**Tatiana Nogueira:** ele Aham.  
**Gustavo De Paschoa Nolasco De Castro:** Fala assim.  
**Tatiana Nogueira:** Não, acho que, tipo, se ele entrar x vezes, n vezes, ele vai cair em qualquer um dos dois. Aí pode ser que tem um lead no na esteira nova e um lead na esteira antiga.  
**Gustavo De Paschoa Nolasco De Castro:** Tá, entendi.  
**Renan Santos:** é que não tem não tem n vezes porque para cair na nova ele tem que obrigatoriamente ser  
**Gustavo De Paschoa Nolasco De Castro:** M.  
**Renan Santos:** o primeiro lead que ele tá criando, tá? A gente vai pegar sós novos.  
**Tega:** So  
**Renan Santos:** Ele pode entrar uma segunda vez e obrigatoriamente ele caia cairia na esteira antiga. Então ele pode ter esse cenário de 2 L, mas não em andamento. Acho que enquanto ele tiver com lead em andamento na esteira nova,  
**Gustavo De Paschoa Nolasco De Castro:** Mas,  
**Renan Santos:** ele não tem a antiga.  
**Aurelio Saraiva:** Isso, isso pro primeiro,  
**Gustavo De Paschoa Nolasco De Castro:** mas por exemplo  
   
 

### 00:09:17

   
**Aurelio Saraiva:** pro primeira versão, tá? Assim, na segunda versão, né, a gente já vai bifurcar esse cliente para esteira nova, tá? Por quê? Porque para aí nessa situação que você citou, né, a gente tá falando que é um lead return,  
**Tega:** เฮ  
**Aurelio Saraiva:** ou seja, ele voltou depois talvez de duas semanas, né, eh, e quer quer voltar, né? Então, a gente tem que preparar a esteira nova, né, para receber o leit de return. Então aí automaticamente esse lead ele vai cair na esteira, eh, não vai ser tão randômico, né? Ou seja, ele não vai para para antiga, ele vai direto paraa nova já. Eh, dependendo da situação, mas é algo que não tá mapeado ainda nessa primeira versão,  
**Gustavo De Paschoa Nolasco De Castro:** Tá beleza?  
**Aurelio Saraiva:** tá?  
**Gustavo De Paschoa Nolasco De Castro:** Aí a minha segunda dúvida é a seguinte: o perfil ouro, hoje a gente tem um conglomerado de regras para definir se o cara ele é perfil ouro ou não. E aí concordo, acho que é uma ideia que a gente já falou desde o começo de tentar prever esse cara no o quanto antes e lógico custo retorno, né?  
   
 

### 00:10:07

   
**Gustavo De Paschoa Nolasco De Castro:** O que que a gente teria aí e aí tentar plugar nesta nessa segunda etapa, nessa primeira nessa primeira etapa aqui que é o do teste AB. a gente, como vai ser essa flexibilidade? Vamos supor que daqui paraa frente a gente viu que precisa de um, a gente flexibilizou um público, tem uma regrinha mais que a gente olha ali, fal p\*\*\*, agora esse cara aqui ele pode ir para teste, a gente também vai contemplar nisso ou não?  
**Aurelio Saraiva:** Eh,  
**Gustavo De Paschoa Nolasco De Castro:** Não sei se ficou clara a dúvida.  
**Aurelio Saraiva:** não sei se eu não sei se entendi.  
**Gustavo De Paschoa Nolasco De Castro:** Ah, a dúvida é a seguinte, imagina que hoje eu falo pro cara que para ele ser perfil ouro, ele tem que ter isenção de vistoria, renda e eh vistoria e renda. Só os dois. Tem tem outros também. Eh, é que na verdade isso aqui é o ganho dele. Vamos supor que eu flexibilizei uma regra que agora o cara perfil ouro, ele só vai valer pro cara de São Paulo.  
   
 

### 00:10:56

   
**Gustavo De Paschoa Nolasco De Castro:** Tô chutando aqui. Eh, e aí é uma regra gratuita, né? Assim, não é algo que a gente teria um aumento de custo para para ver se o cara é perforo. E aí a gente consegue agregar mais. Eh, isso a gente também teria a flexibilidade de me trocar essas regras dentro desse teste AB para derivar mais ou menos para as esteras novas  
**Aurelio Saraiva:** Ah, eu acredito que sim, tá?  
**Gustavo De Paschoa Nolasco De Castro:** antigas.  
**Aurelio Saraiva:** questão da gente organizar aí e ver como é que a gente vai fazer se distribuição e que filtro a gente vai colocar, tá? Eu não não vejo esse problema,  
**Gustavo De Paschoa Nolasco De Castro:** Tá  
**Aurelio Saraiva:** não sei, Tati,  
**Renato Filippelli:** Acho que é só complementando,  
**Aurelio Saraiva:** se mas eu acho que isso é  
**Gustavo De Paschoa Nolasco De Castro:** bom.  
**Renato Filippelli:** acho que o que o Gus comentou, é,  
**Aurelio Saraiva:** negociável.  
**Renato Filippelli:** na verdade vai ficar no back end o Gust vai não vai ficar em É mais a gente vai ter acesso  
   
 

### 00:11:37

   
**Gustavo De Paschoa Nolasco De Castro:** Uhum.  
**Renato Filippelli:** para mexer ali, sabe, de incluir ou ou remover alguma algum filtro. Não, não é um unificado na política. Pelo menos eu entendi que era mais ou menos essa a sua pergunta. Não sei se eu viajei não.  
**Gustavo De Paschoa Nolasco De Castro:** Não, não era, era mais assim, se a gente vai ter vai ter a se futuramente, vamos supor como isso, a ideia é que a gente vai aumentando isso e até final do ano a gente tem um perfil e inverta esses 90 10, né, sendo 90 para nova esteira. Eh, pode ser que nesse período o público, que hoje a gente chama de perfil ouro, pode ser um outro perfil lá paraa frente, né? E a gente tem regras que sejam um pouco mais fácis da gente eh prever esse cara que ele vai ser um pr ouro e aí talvez discriminar melhor. Aí é só se a gente vai ter essa flexibilidade durante a jornada.  
**Tatiana Nogueira:** Sim, sim. Porque assim, na verdade, esse filtro de perfil ouro é só pro pra primeira primeira entrega e a segunda, porque na a segunda é aquela do fallor na esteira atual, eh, que a gente já deve paralelizar com a terceira entrega, que daí é para expandir o público, que dá inclui quem tem, vai precisar de vistoria, eh, comprovar endereço, renda.  
   
 

### 00:12:44

   
**Tatiana Nogueira:** E aí tem eu incluindo esses perfis, eu não preciso mais filtrar se ele é perfil ouro ou não. Então isso vai ser temporário. Eh, aí eu incluindo outros perfis aí me possibilita aumentar esses 10%. Enquanto eu tiver com esse filtro de perfil ouro, a gente vai ter que manter um um percentual mais baixo até para não ter o custo aqui na esteira dessas consultas. Aí, incluindo outros perfis, a gente tira essa consulta aí que é custosa pra gente e aí deixa a consulta do perfil ouro ser mais para frente mesmo, como é hoje. S.  
**Gustavo De Paschoa Nolasco De Castro:** Tá bom. Beleza. Tem mais uma previsão, então, né? Esse cara aqui com essas regras, elas, esse cara ele tem 80% de chance de ser perfil ouro. Nessa etapa que a gente coloca isso se não tiver um custo, logicamente, fica mais fácil de segregar. Beleza? M.  
**Tega:** Maravilha. Aí o outro ponto que eu ia colocar é hoje ali a gente tá falando a respeito de uma análise de crédito, uma nova análise de crédito, certo?  
   
 

### 00:13:46

   
**Tega:** Então, nesse momento a ideia é chamar o motor para que seja processado a política que a gente queira aplicar ali, correto?  
**Aurelio Saraiva:** Correto.  
**Tega:** Nesse momento a gente tá ali, a Miriam tá aqui junto com a gente. Oi, Mirian, tudo bem? Ah, a gente tem alguns retornos que são previstos e outros retornos que a gente entende que eles são fundamentais ali até paraa evolução, não só do produto, até mesmo paraas discussões e em relação a estratégias de risco, tá? Nesse desenho, a gente já inclui o retorno do motor, por exemplo, qual é a carência máxima que esse cliente pode ter, qual que é o prazo máximo que esse cara pode ter, quais seriam as condições ali em relação ao crédito que esse cliente pode ter? Essa é uma pergunta que hoje tá ali em hardod novo fluxo, eu entendo que talvez exista essa oportunidade pra gente já deliberar ou até mesmo da gente repassar e facilitar a vida daqui paraa frente e não ter que fazer um novo fluxo e depois ter que fazer uma mexida. E a segunda é nesse momento, pelo que eu tô entendendo, é só first loan. Não tá incluído top, não tá incluído outras ações. São duas perguntas distintas,  
**Aurelio Saraiva:** Tá,  
**Tega:** tá?  
**Aurelio Saraiva:** tá beleza.  
   
 

### 00:15:01

   
**Aurelio Saraiva:** Pra primeira, tá? Eh,  
**Tega:** Então,  
**Aurelio Saraiva:** eu acho que a mira pode complementar, tá? Mas eu entendo que deveria, tá, ser essa opção já flexível, tá? Não, hard code, tá? A gente não quer nascer com nada com a hard code nessa primeira versão.  
**Tega:** Uhum.  
**Aurelio Saraiva:** Então, se a versão é para ser dinâmico,  
**Tega:** Tá bom.  
**Aurelio Saraiva:** é, é dinâmica, tem que ser, tá?  
**Tega:** Maravilha.  
**Aurelio Saraiva:** Aí, a não ser que eu tenha,  
**Tega:** Boas notícias.  
**Aurelio Saraiva:** a não ser que eu tenha alguma limitação técnica ali junto com o time de Price e tudo mais, né? Eh, aí a gente tem que analisar,  
**Tega:** Uhum.  
**Aurelio Saraiva:** tá? Segundo ponto, eh,  
**Tega:** Pera aí,  
**Aurelio Saraiva:** que que era o segundo  
**Tega:** pera aí, pera aí. Deixa eu só reagir. Deixa eu só reagir, por favor.  
**Aurelio Saraiva:** ponto?  
**Tega:** Vai, por favor, por favor,  
**Gustavo De Paschoa Nolasco De Castro:** Deixa,  
   
 

### 00:15:31

   
**Tega:** por  
**Gustavo De Paschoa Nolasco De Castro:** deixa só, acho que esse ponto é só,  
**Tega:** favor.  
**Gustavo De Paschoa Nolasco De Castro:** só para fazer uma, a gente tava falando um pouco sobre isso com o Renan lá no presencial. Eh, aí a gente precisaria pegar tudo o que tem um escopo para trazer eh pro motor, né? Porque não carência é um exemplo, né? Mas tem outras coisas também.  
**Tega:** Isso. Exatamente. E aí a segunda pergunta, Aurélio, e aí para quem para quem foi também?  
**Aurelio Saraiva:** Que que era mesmo? Até até  
**Tega:** Não, não, não, não.  
**Aurelio Saraiva:** esqueci.  
**Tega:** questão da marcação, porque assim aqui a gente tá falando de que essa primeira versão, ou seja, esse primeiro, vamos dizer assim, essa esse primeiro filtro que a gente tá fazendo é só first loan ou a gente já tá incluindo top, a gente já tá incluindo outras ações.  
**Aurelio Saraiva:** Ah, tá. Deixa eu explicar esse esse ponto aqui, tá? Do top. O topup ele ele vai ser tratado na frente de estruturação, reestruturação, tá?  
   
 

### 00:16:28

   
**Aurelio Saraiva:** Então, tá sendo desenhado lá na nessa outra frente componente, né? Uma forma centralizada, né? E top é apenas um elemento dentro da estruturação, reesturação, tá? Então tá sendo desenhado ali. Então quando resolver ali, é o mesmo processo aqui. Basicamente é eu tenho eu tenho um motor que é para first low, né? E o motor que é para atuar em reestruturação, talvez de algum contrato que ele tá internamente, tá? Que aí eu posso ter alteração de vencimento, topup, outras coisas do gênero, tá? A, eh, mas tá sendo tratado ali,  
**Tega:** Uhum.  
**Aurelio Saraiva:** tá? Não, não seramente aqui, tá? Aqui nesse caso, tá? A gente tá olhando só por first flow inicialmente, tá?  
**Tega:** Uhum.  
**Aurelio Saraiva:** Mas aí tem outra frente paralelo ali de reestruturação que a gente encaixa aqui depois,  
**Tega:** Tá beleza. Tá bom.  
**Aurelio Saraiva:** tá?  
**Tega:** E aí, pergunta pro Gus. Gus, quando a gente tiver essa marcação, daí a gente vai fazer marcação.  
   
 

### 00:17:18

   
**Tega:** Passou pela política 1, 2, 3 ou N, ou na política X ali que a gente já vai conseguir monitorar também ali pra gente, correto?  
**Gustavo De Paschoa Nolasco De Castro:** Podemos fazer sim,  
**Tega:** Beleza? Tá,  
**Gustavo De Paschoa Nolasco De Castro:** sem problema nenhum.  
**Tega:** porque daí não honera também a questão ali do processo e a gente deixa os controles aqui de estratégias aqui com  
**Gustavo De Paschoa Nolasco De Castro:** Вот.  
**Tega:** a gente ali que são os retornos e as passagens das políticas, tá? Vou deixar anotado ali para nãoerar. Beleza? Vai lá, Fer.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Eh, a minha dúvida é mais pensando quando nós tivermos apenas a estira atual, se esse teste AB ele ainda vai existir e se o cara que não se encaixar ali na probabilidade de vocês, se ele seguiria ou por onde que ele seguiria na esteira.  
**Renato Filippelli:** No caso é estea nova, você disse, né?  
**Tatiana Nogueira:** Yes.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Isso, supondo que a gente trocou 100% para estea nova. Na minha visão, não sei se faz sentido ter o teste, o filtro ali,  
   
 

### 00:18:11

   
**Tatiana Nogueira:** Isso aí não vai ter. Daí foi o ponto que eu coloquei. Então assim,  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** né?  
**Tatiana Nogueira:** no primeiro milestone vão ter esses dois filtros eh de teste AB com filtro inteligente e elegibilidade na nova esteira para aí confirmar se ele é perfil ouro ou não. E aí um perfil ouro entre aspas porque tem consultas que não vão dar para fazer ainda porque a gente não tem informação. Evoluímos, trouxermos novos perfis de leitos, daí dá para fazer vistoria com eh validar com problema de residência eh renda, etc. Aí eu não preciso ter o filtro inteligente no teste AB e eu também não, mas eu preciso do teste AB para saber o randômico, se ele vai pro atual ou pro novo. E aí na elegibilidade da nova esteira eu não preciso rodar as consultas do perfil ouro. Morre aquela caixinha e eu volto a fazer a consulta do perfil ouro mais paraa frente na esteira quando eu tiver todas as informações, tá? Eu posso fazer um desenhinho que eu acho que fica melhor, mas assim, na prática é continua esse desenho que você tá vendo aqui, sem a caixinha de elegibilidade nova esteira e a adaptação do da caixinha teste AB para não ter filtro inteligente.  
   
 

### 00:19:18

   
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Entendi. Mas se um dia quando chegar na vesteira, se a gente quiser ter um perfil, um perfil, um filtro inteligente antes de chegar no crio para evitar consulta, poderia  
**Tatiana Nogueira:** É, é interessante. Não tinha pensado nisso, Fernando, mas acho que é interessante, né? Acho sei.  
**Aurelio Saraiva:** Vira.  
**Tatiana Nogueira:** A não,  
**Aurelio Saraiva:** É,  
**Tatiana Nogueira:** não, não para filtrar para qual esteira vai,  
**Aurelio Saraiva:** mas  
**Tatiana Nogueira:** mas para filtrar consulta, né? Não sei.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Ah.  
**Aurelio Saraiva:** é, eu acho que vale citar que a esteira, a o nosso objetivo é desligar a esteira atual, tá? Então assim, não, assim, esse teste a B, esse negócio de me mandar para esteira a esteira B aqui, né? Eh, isso é esse ano,  
**Tatiana Nogueira:** Colocar vai morrer.  
**Aurelio Saraiva:** tá? Assim,  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Sim.  
**Aurelio Saraiva:** se tudo se a gente fizer o trabalho bem feito aqui em janeiro de 2027, a gente deveria desligar o a esteira atual, tá?  
   
 

### 00:20:02

   
**Aurelio Saraiva:** Então não deveria rodar nada desligar política, desligar tudo que tiver rodando em cima dela.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Ah, perfeito. Acho que a ideia que eu pensei que era mais se a gente poderia ter um filtro no meio do fluxo para se caso tivesse alguma informação, algo nesse sentido, que precisaria voltar para ele de forma, algo nesse sentido, a gente evitar que ele passasse no criato, por exemplo, que é uma política custosa. Mas essa é a ideia.  
**Renan Santos:** Boa.  
**Aurelio Saraiva:** Так.  
**Renan Santos:** Eh, eu até acho que eu vou até complementar aqui essa questão do dos filtros que a gente faz, tá? Não é necessariamente para perfil. a gente tá filtrando por conta de feature. Então, a primeira entrega vai ter algumas features e eu vou tentar direcionar leads que faça sentido para essas features, sem as outras, né? Então, não tenho outras para atender aquele lei. Conforme eu vou fortendo features novas que atendam perfis novos, a gente vai tirando esses bloqueios. Eh, então, até pegando exemplo, o que que é o teste, aquele que tá no teste AB, tá, que a gente comentou, é o saber se o L é titular, se ele informou no Ling que ele é titular e se ele acho que tem um outro campo lá, mas pegando o titular de exemplo, uma vez que eu tenha como tratar isso na no meu na minha na minha nova esteira, seja de forma via autoserviço, o que que é como é que eu trataria uma pessoa que não é titular do veículo,  
   
 

### 00:21:13

   
**Renan Santos:** eu preciso pedir dados do garantidor, preciso validar esse garantidor, preciso e gerar um contrato com esse garantidor assinar também quando eu tiver tudo isso na besteira, eu não preciso mais desse filtro, né? Esse leite pode passar. Então, eventualmente esses filtros vão saindo ou eh eu vou deixando de fazer ou eles vão passar a ser paralelizados, que é o cenário da que tá dentro da elegibilidade, tá? que é o que a gente conversou de políticas, política de titularidade, política de débito que enfim, eu passo a tirar ali daquele momento em que eu tô travando ali de seguir na esteira pro momento em que eu continuo rodando alguma dessas políticas, mas fica em paralelo. Só vai direcionar qual experiência eu vou mostrar para esse cliente. Então, se ele for titular, eu mostro uma experiência. Se ele não for titular, eu mostro outra, mas não travo ele mais, não deixa de ser no filtro.  
**Gustavo De Paschoa Nolasco De Castro:** Deixa eu tirar uma dúvida aqui, cara, só para confirmar. Eu lembro que a gente falou em certo momento que a esteira nova ela não deveria nascer como uma greyzone. Isso se mantém?  
**Marcelo Rodrigues (Marcelinho):** Eu acho que não tem problema retornar Grayzone, tá?  
   
 

### 00:22:21

   
**Gustavo De Paschoa Nolasco De Castro:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** O ponto é que tecnicamente aqui a gente vai considerar Greyzone a princípio como descarte, né? Porque a gente não vai ter tratamento manual,  
**Renan Santos:** lugar.  
**Marcelo Rodrigues (Marcelinho):** por exemplo, é mais por questão de habilitar. Eu acho que até se vocês puderem retornar GRON, acho que seria melhor, porque aí a gente ficaria com a decisão aqui do nosso lado. Olha, agora temos feature para mandar pra mesa, então já tá pronto, não precisa alterar de novo a política.  
**Gustavo De Paschoa Nolasco De Castro:** Ah, tá bom. Por que por que que eu tô perguntando?  
**Marcelo Rodrigues (Marcelinho):** Ah.  
**Gustavo De Paschoa Nolasco De Castro:** Porque eu lembro quando a gente falou uma vez sobre arquitetura, a gente é reduzido de nove, vou falar fricções, tá gente? Mas nove fricções para três, quatro fricções. Aí uma dessas fricções seria pro cenário de mesa.  
**Renan Santos:** Угу.  
**Gustavo De Paschoa Nolasco De Castro:** Era mais por conta disso. Então a gente pode construir talvez nessa linha, mesmo que a gente direcione para um outro fluxo, né?  
   
 

### 00:23:06

   
**Gustavo De Paschoa Nolasco De Castro:** pro fluxo, pra esteira antiga. E aí conforme a gente vai evoluindo na esteira nova com esses percentuais, a gente vai ganhando essas features também de mesa. Tá entendendo que é isso? Então,  
**Marcelo Rodrigues (Marcelinho):** Isso, exatamente. É, acho que esse  
**Gustavo De Paschoa Nolasco De Castro:** mas essa esse descarte, só para entender,  
**Marcelo Rodrigues (Marcelinho):** é  
**Gustavo De Paschoa Nolasco De Castro:** esse descarte é como se fosse uma recusa ou esse descarte ele faz uma derivação pro fluxo para este atual?  
**Marcelo Rodrigues (Marcelinho):** então tem esse ponto de discussão. Tecnicamente acho que vai ser uma recusa, tá? Pelo menos nesse primeiro momento vai ser uma recusa, porque vai ficar muito ruim a experiência pro cliente, porque as esteiras não se comunicam. A partir de hora que eu tô na nova, eu tenho uma infraestrutura nova,  
**Gustavo De Paschoa Nolasco De Castro:** อ  
**Marcelo Rodrigues (Marcelinho):** um um centralizador de dados novo. A antiga não tem acesso a isso, né?  
   
 

### 00:23:48

   
**Marcelo Rodrigues (Marcelinho):** E a e vice-versa. Então, se eu mandar esse lead para trás, ele vai ter que subir todos os documentos de novo, informar tudo de novo, vou dar a política de novo. Então, vai ser um atrito enorme. Imagina, né, pedir todos os documentos pro cliente se ele tá numa etapa mais avançada. Então, acho que compensaria mais se descartar. Falou: "Ó, não conseguiremos atender, infelizmente", né? Mas aí conforme a gente vai evoluindo essas features, essas funcionalidades, a gente vai conseguindo atender e aumentar esse público. Porque o ponto principal é a gente não consegue fazer uma funcionalidade, ah, só esse pedacinho, né? Tipo, por etapa de esteira, como o pessoal pensa, né? Pô, ah, vamos fazer primeiro essa etapa, depois essa. Não dá. Eu tenho que fazer ponta a ponta da esteira. Então, por isso que a gente escolhe um perfil mais limpo. Eu faço ponto a ponto para conseguir fazer esse fluxo, já que ele não tem comunicação com o antigo.  
   
 

### 00:24:31

   
**Marcelo Rodrigues (Marcelinho):** E aos poucos a gente vai incrementando a funcionalidade e atendendo novos. públicos, né? E aí quanto quanto mais efetivo a gente for,  
**Gustavo De Paschoa Nolasco De Castro:** É,  
**Marcelo Rodrigues (Marcelinho):** quanto mais efetivo a gente for nessa derivação no início da esteira para falar: "Não, olha, já vai paraa antiga, melhor, porque ele já tá no início da esteira e ele não tem atrito nenhum".  
**Gustavo De Paschoa Nolasco De Castro:** é, é, é, é justamente nisso que eu tava pensando, eh, porque eu acho que nessas etapas Olhando pro do fluxograma que a gente já tem hoje, todas as informações aí, o Fer pode me corrigir, eu acho que o Renan, enfim, quem conhece mais da esteira, mas eh as informações que a gente tem hoje dentro do nosso processo, que a gente usa como insumo para fazer uma derivação pra mesa, elas já estão desde o início da da etapa, desde da PQ, vou falar assim, e a gente em certo momento a gente decidiu criar ali um outro um outro processo Eh, porque justamente é o que você aí, p\*\*\*, entra exatamente no que você falou, né, cara? Eu preciso prever também porque não só o perfil ouro eu derive pr pra esteira nova, mas também o cara que provavelmente ele derivaria pra mesa, eu preciso prever ele aqui no teste AB, por exemplo, para derivar para esteira atual,  
   
 

### 00:25:46

   
**Gustavo De Paschoa Nolasco De Castro:** entendeu? É, é, é nesse, nesse ponto também a gente também tem que prever isso aí.  
**Tega:** Depois eu acho que a gente pode até falar um pouco mais em detalhe essa questão da CR zone, tá Marcelinho? Para mim ficou assim só pra gente entender, mas o ponto do gás é bem importante, tá? Daí a gente testaria inclusive essa questão da Grayzone e ali por se tiver dentro do motor a gente consegue regular muito bem isso, que se a mesa levantar a mão, falou: "Socorro, me ajuda", a gente fecha ali pelo motor e isso é é super fácil, né? Gas e fera ali, ou seja, ficaria muito prático, né? Não não demandaria uma ação outra. A gente conseguiria fechar e abrir ali dentro dos motores facilmente. E até mesmo esses controles. Ah, não quero só ouro, eu quero testar um outro público, não deixar ali mais utilizar o motor. Mas eu acho que é uma é uma boa sugestão, sim, tá, Gas? que eu acho que daria pra gente pensar nesse sentido. Eu entendo que a zero de jogo para garantir o fluxo, vamos fazer o mais lento,  
**Marcelo Rodrigues (Marcelinho):** Yes.  
**Tega:** bonito, perfeito, mas já pensando na na segunda etapa do joguinho ali, porque eu acho que isso vai facilitar e muito eh até mesmo a os aprendizagens, né?  
   
 

### 00:27:01

   
**Tega:** Vai acelerar para caramba ali, tá? Só para deixar ali no radar também pra gente.  
**Marcelo Rodrigues (Marcelinho):** Isso é que eu acho que assim, o ponto da gente não poder derivar hoje, a gente vai ter que descartar, é porque a gente não tem preparado o backoffice, que inclusive hoje quem a operação faz aonde essa aprovação? No MDO. MDO vai morrer, a a estrutura antiga. Então a gente precisa construir esse backofice. A partir da hora que a gente construir esse backofice, agora a gente consegue ativar. Então o que eu comentei de deixar do nosso lado isso, vocês continuarem mandando Gzone e a gente descartar é mais por causa disso. Ter o backoffice, pô, agora vai cair para para esse backofice novo e vocês têm já pleno controle disso que vocês não precisam nem alterar porque o que já tá caindo grezone, a gente vai passar a ativar nessa funcionalidade de atendimento na mesa. Acho que é mais só esse detalhe aqui, tá? Mas é mais por questões de entrega, né? Yeah.  
**Aurelio Saraiva:** É, e talvez a gente tenha que a gente pode puxar uma outra conversa aí, tá?  
   
 

### 00:27:58

   
**Aurelio Saraiva:** Eh, como é que a gente lida com esse gray zone de que vocês estão citando aí, tá? Eh, de uma forma que a gente faça essa estrutura de grayone de forma agnóstica produto, inclusive funcionalidade de fron de backoffice e tudo, tá? E não negócio exclusivamente para autoecity, tá? Esse é um ponto importante. A gente não quer construir uma tela de eh formalização, de aprovação de crédito exclusivamente para Autoex. Não, eu quero excluir uma tela que uma funcionalidade que eu a pessoa possa fazer avaliação de crédito de qualquer produto se ela tiver as capacidades necessárias para fazer essa avaliação, tá? Então aí a gente pode puxar um outro papo depois aí, né? Só pra gente evoluir esse ponto e não deixar muito para no momento que a gente precisar, né?  
**Tega:** Acho ótima ideia, tá? Eu acho que é exatamente essa essa linha de raciocínio que a gente quer ter, né? Ou seja, que esses componentes eles possam ser plugados independente do produto que a gente tenha. Fantástico.  
**Rafael Lima Batista:** Uma dúvida, aproveitando esse assunto de Greyzone, eh, hoje quando as proprio de consulta lá no crivo, hoje as propostas acabam caindo na misa, né?  
   
 

### 00:29:11

   
**Rafael Lima Batista:** E aí se até que o time de motores estava puxando uma conversa aí para eh gerar uma fila de reprocessamento para reprocessar as propostas na sequência. A ideia é que essa nova esteira já inclua uma uma possibilidade de reprocessamento, certo?  
**Marcelo Rodrigues (Marcelinho):** É assim, falando desse momento zero, ele vai ficar eternamente tentando até vir a resposta. Se demorar 5 dias para responder, ele vai ficar tentando 5 dias. Acho que essa parametrização que a gente vai nascer, que é uma esteira totalmente automática. Agora, pensando nessa questão ali, realmente a gente precisa ver quando for o atendimento pra gente ajustar isso, tá? Na verdade, já essa funcionalidade já poderia existir, que nunca foi priorizada lá. Tecnicamente a gente teria como construir, né? Mas é é uma regra que a gente pode ver aqui. Sim. É que eu é que assim, né, olhando pelo lado simples, isso aí fica retentando eternamente. Mas esse empurrador que a gente fala que vai paraa mesa, é um pedido da própria mesa lá atrás que teve que fala: "Putz, eu não quero que fique no limbo também, né? Eu quero aprovar alguns manualmente." Então a gente pode dosar sim nessa estrutura nova.  
   
 

### 00:30:17

   
**Rafael Lima Batista:** É,  
**Marcelo Rodrigues (Marcelinho):** A gente pode fazer esse desenho.  
**Rafael Lima Batista:** mas eu acho que é até bom esse negócio de reprocessar. É mais a questão de que talvez o fornecedor demora um certo tempo a se restabelecer. Então vai ficar um tempo retentando, dando erro até o momento que vai restabelecer e aí consegue consultar.  
**Marcelo Rodrigues (Marcelinho):** Isso é que a gente não pode também muito tempo deixar o lead muito tempo. Então de alguma forma a gente tem que dar uma pequena pelo menos uma pequena vazão pra mesa para ir atendendo os leades na medida do possível, né? Mas isso é isso dá para modelar, tá? Acho que aí quando a gente entrar no detalhe lá, a gente modela o fluxo de negócio, porque a ideia é que a gente tem um orquestrador mais fácil de ser modelado esse fluxo de negócio.  
**Gustavo De Paschoa Nolasco De Castro:** Cara, é legal. Esse ponto do Rafa é muito bom, cara. Eh, uma vez que a gente tá mudando toda arquitetura, acho que vale a gente já pensar em tudo isso que a gente tá tá tá batendo aqui, né? Então, putz, Roney, acho que legal esse fluxo de reprocessamento, a gente, pô, sabe que funciona?  
   
 

### 00:31:11

   
**Gustavo De Paschoa Nolasco De Castro:** Funciona. Será que tem uma questão de consumo do crio? Tô falando porque agora tava no outro papo de infraestrutura e a gente tava entrando nesse detalhe. Acho que o Marcelo tá até nisso também. Eh, e aí, p\*\*\*, como que a gente pode eh tentar reduzir também essa essa esse processamento? Será que isso tá gerando muito processamento? E também pensar no fluxo que ele vai possa valer para acreditas daqui a 5, 10 anos, né? Porque uma vez que a gente tem retentativas, né? Hoje com 100, amanhã com 200, depois amanhã com 500, depois com 1000. Eh, a gente pensar numa estrutura que ela seja mais eh e seja seja melhor, sem olhar muito pro período, né? Considerando, acreditas aqui, esse período que eu comentei, acho que tem um ganho muito relevante também. Acho que é bom só pra gente deixar eh não não perder isso do radar e aí a gente aproveitar essa frente da estrutura também acho que é um bom é um bom momento, lógico, de formas paralelas, né?  
   
 

### 00:32:09

   
**Gustavo De Paschoa Nolasco De Castro:** Começa por uma coisa, depois entrega, depois a gente vai colocando roadmap, mas isso é importante também. M.  
**Marcelo Lucio Onofre Nogueira:** Eu vou só pegar um gancho assim da parte do reprocessamento pra gente não tá construindo coisas diferentes, né? Hoje a gente tem um reprocessamento, inclusive implementado uma uma capacidade nova em decision que são as plataformas que se comunica com crio, que são as filas inteligentes. El tem prioridade de fila que é por política, tem a BU tem capacidade de reprocessar a hora que ela quiser, ela vai ter uma autonomia, vai ter eventos de erro. Então assim, a gente passou meio que a autonomia toda paraa BO para saber como é que vai processar e como reprocessar. Então, para tá construindo dentro do crio, algo também de reprocessamento, às vezes o crio nem sabe que deu erro na política foi por conta de algum contrato que ah, sei lá, a gente não conseguiu desceralizar, deu erro na comunicação, deu um timeout interno nosso. Então, eh, até também outro outro problema que eu vejo é a questão de acreditar agnóstica, a plataforma, né? a gente tá cheio de problemas com crio hoje, eh, de infraestrutura e se amanhã a gente quiser mudar as regras de aprocessamento ficar dentro de uma plataforma dessa de parceiro, né, a gente tem que colocar toda a regra lá dentro.  
   
 

### 00:33:29

   
**Marcelo Lucio Onofre Nogueira:** Então, hoje a gente tá construindo plataformas aqui que são de crédit experience que faz isso. Só pra gente não tá construindo eh duplicados, tá gente? É, acho que sai um pouco do for aqui que é mais técnico,  
**Gustavo De Paschoa Nolasco De Castro:** Tá,  
**Marcelo Lucio Onofre Nogueira:** mas mas é isso.  
**Gustavo De Paschoa Nolasco De Castro:** deixa deixa eu só comentar a ideia, eh, não sei se eu falei errado ou alguma coisa assim, mas assim, a ideia não é que as regras de reprocessamento estejam dentro do cripo, tá? Ah, ah, não sei se deu esse o tom, mas não é isso. A ideia é que a gente olhe pro fluxo no geral, nos cenários de erros, cenários de de reprocessamento, o que que hoje, como que é o processo? Então o o Téo Marcelinho comentou, ah, ele fica retentando ali diversas vezes. Eh, aí, mas a ideia nunca nunca foi nunca vai ser você o primeiro a bater o pé e falar assim, não. Regra de reprocessamento para entender porque que tá dando erro.  
   
 

### 00:34:16

   
**Gustavo De Paschoa Nolasco De Castro:** Eu e o motor mesmo usa fazer isso. Acho que o motor nem nasceu para isso, tá? Então, só para deixar claro. É, acho que é esse ponto do tega, né? deixar um pouco mais flexível eh como que deve ser esse processo, pensar eh de forma geral também e que atenda todas as Bus, que acho que tem algumas particularidades por BU, ah, de uma certa forma que a gente não tenha muito consumo de recurso, ou seja, eu fico retentando, mas sempre tá com erro, então ele sempre vai vir gerar uma bola de neve. E aí isso a gente posteri pensando no futuro também. Mas a ideia principal é essa, tá? M.  
**Renan Santos:** Eh, eu queria mudar de assunto, tá? Não vou responder. Se o Fernando e Marcelinho quiserem marcar aí, eu eu queria trazer pessoa para uma coisa mais prática, aproveitando esses minutos finais, tá? Só que podem finalizar.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** O meu é sobre também.  
   
 

### 00:35:12

   
**Marcelo Rodrigues (Marcelinho):** B comentar rapidinho só desse ponto, tá? Eh, por que que foi levantado isso daí, Marcelo? É o que acontece hoje na esteira lá que a gente tem de auto equity, existe uma regra que não adianta vocês reprocessarem no lado de vocês. Se passou um determinado tempo, 15 minutos, vai cair para aprovação manual na mesa e o sistema simplesmente ignora seu sinal de reprocessamento, entendeu? Acho que essa é a preocupação do Gustavo. Eu concordo. Isso tem que tá modelado no orquestrador aqui, porque assim, a gente não pode simplesmente aceitar qualquer reprocessamento, porque se esse contrato tiver lá na frente já em geração de contrato, eu não posso encostar nele, eu não posso recalcular um rating, por exemplo, para ele ou fazer coisas assim. Então é perigoso o reprocessamento. A acho que tem que ter regras de acordo com o renegócio. E aí falando sobre isso aí eh a gente tem uma já uma estrutura, o Aurélio trouxe aqui uma ferramenta de mercado que a gente tá adotando para fazer essa orquestação de uma forma mais simples, tá?  
   
 

### 00:36:04

   
**Marcelo Rodrigues (Marcelinho):** Então essas regras de retentativa, espero 5 minutos, a gente consegue colocar na fila de crédito. Se demorar 5 minutos, eu volto para retentar, por exemplo. Dá varia para você customizar isso dessa forma, tá? Essa ferramenta vai permitir isso de uma forma muito melhor do que a hoje, tá? É temporal. Temporal no mandar.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Vai lá, Renas. Estava primeiro aqui, ó.  
**Renan Santos:** Eh, mas eu ia mudar totalmente assunto, tá? Não sei que que você quer comentar.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Não pode, depois eu conheço.  
**Renan Santos:** Beleza. Eh, eu queria levar um uma parte um pouquinho mais prática, tá? Aí, Aurélio, se quiser, acho que eu posso compartilhar os se quiser me seguir lá no tanto faz.  
**Aurelio Saraiva:** Não, compartilha mais  
**Renan Santos:** Beleza?  
**Aurelio Saraiva:** fácil.  
**Renan Santos:** que é para falar da da expectativa que a gente estava comentando, tá, de políticas novas. Eh, porque a gente tem a gente tem um prazo para primeira entrega, tá?  
   
 

### 00:37:10

   
**Renan Santos:** A gente não definiu ele, não bateu martelo ainda. Assim que a gente bater a gente compartilha com vocês, mas isso aqui seria uma dependência pra gente, uma nova política de AC. E aquela ideia que o Chicagos comentou ali de algumas coisas que a gente tem de validações aqui hoje não são políticas e teria essa ideia de transformar em políticas. Eu não sei o esforço para que isso vire política, se é algo que a gente consegue fazer em poucas semanas ou se levaria muito mais tempo, tá? Eh, aqui eu tô dando um zoom nessa etapa aqui do tá aqui o que tá vendo nessa etapa de elegibilidade, tá? Análise de crédito nova, elegibilidade. Só para ficar claro onde a gente tá aqui. Eh, a gente teria aqui um processinho de análise de crédito, eu vou rodar uma nova C. A gente já trouxe aqui, ó, uma nova política de AC com pouco nenhuma dependência direta da BU, eh, que a gente também não sabe se é viável ou não. Uma vez que o LD aprovado, eu vou ter um processo de elegibilidade, que a gente tinha trazido lá em cima, que na prática são políticas que a gente já roda hoje, eh, ou, ou validações, né, que a gente tem, como renditas e o residência aqui, por exemplo, que hoje não são blockers paraa esteira do cliente.  
   
 

### 00:38:23

   
**Renan Santos:** Hoje o cliente assim que ele é aprovado em crédito, ele vai pra tela de oferta e a gente roda tudo isso aqui em paralelo com exceção de K débitos que hoje é pro final deste tempo. Para ajudar na segmentação, a gente rodaria isso aqui antes como um blocker para decidir se o lead segue na esteira ou não por conta de features, tá? Que é o que eu comentei. Então para para eu rodar para alguém que não é isento de rendas, eu preciso pedir comprovante de renda. Eu não vou pedir comprovante de renda na primeira entrega. Não adianta eu seguir com esse cliente paraa esteira nova. É, é mais ou menos essa aqui é a dinâmica, tá? O o Gustavo tinha trazido para mim a ideia de que isso aqui, uma ideia já do passado, de que tudo isso aqui fossem políticas, tá? Aí eu não sei se isso é viável hoje ou não. Hoje eu sei que titularidade é uma política e quem deve ter política. Exenção de vistoria, não tenho certeza se a gente já roda via política ou não. O Gustavo mostrou que existe uma política lá de vistoria, mas eu não sei se auto usa ela. Não tenho certeza. Imagino que sim.  
   
 

### 00:39:16

   
**Renan Santos:** Sim.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Carb de isenção  
**Renan Santos:** Boa. O carbig data, que é a política que define Ah,  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** de vistoria  
**Renan Santos:** então auto já usa como como política mesmo.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Так.  
**Renan Santos:** Nome aqui, tá? E esses dois acho que não são, né? Renditas e flex residência são itens aqui que eu  
**Tega:** É, é o carbig data é o fornecedor, tá, Renan? Então assim, eu é o,  
**Renan Santos:** adapo  
**Tega:** vamos dizer assim, é a fonte de dados que a gente tá utilizando e a gente usa uma política que acessa o carbig data de acordo com o retorno que ele nos dá, tá? Só para só para ali, em vez de substituir o nome ali, né?  
**Renan Santos:** não quis tirar  
**Tega:** Porque ali é é um fornecedor, né? Ah, renditas, sim, eu acho que é importante. Sim, dá pra gente colocar, certo? E aí, Rafa Lima, pra gente pensar aqui junto, né? para trazer para dentro ali que hoje a gente consome informação, mas eh concordo contigo. E a parte de flex residência também, só para gente ver quais seriam os outros parâmetros que estão ali de todos eles.  
   
 

### 00:40:12

   
**Tega:** Ah, eu não sei, Rafa, depois você me ajuda aqui também a questão ali de débitos, tá?  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** O único que roda fora do criitas, que é a isenção de renda. E ke débitos.  
**Tega:** Sim.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** O débitos hoje a gente roda pelas API, né, de contrato e foi recente inclusive e o I que nós recebemos como um  
**Tega:** Uhum. Pronto.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** parâmetro lá na de contrato de TEC.  
**Tega:** Exato.  
**Renan Santos:** e que débito.  
**Tega:** Por  
**Renan Santos:** Então são duas políticas separadas.  
**Tega:** isso  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Tudo fica dentro da mesma política que é de contrato. A diferença é que dentro dela a gente olha um critério por vez.  
**Renan Santos:** Ah,  
**Tega:** aí tá sequencial.  
**Renan Santos:** tá boa.  
**Tega:** É, é que assim, ele não é processado, né? Calculado dentro, a gente recebe por fora. Esse é o ponto, tá, Renan? Mas eu acho que é é legal sim deixar esse detalhamento. Eu tô idas e vindas. A a a minha briga com Miro continua, tá, Renan?  
   
 

### 00:41:04

   
**Tega:** Ainda me concedem acesso, me tiram no final do dia, mas se puder deixar o acesso ali com o Gaz ou com a Valima, a gente consegue dar uma olhadinha com bastante detalhe nesse sentido, tá?  
**Renan Santos:** Boa.  
**Tega:** Por favor.  
**Renan Santos:** Vou deixar o link aqui para ficar registrado no  
**Tega:** Maravilha.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** E E aí eu tenho até uma sugestão da gente puxar um outro papo,  
**Renan Santos:** Ah.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** porque acho que não vai dar tempo nesses 15 minutos de falar, porque essa parte de no crio dá pra gente construir basicamente tudo que a gente quiser, da maneira que a gente quiser, uma política, 10, etc. Mas acho que vai muito no quesito de o que faz mais sentido em questão de escalabilidade no futuro e também organização entre crio e comunicação com as outras plataformas. Então, acho que seria legal ter um papo com eh pode ser até as mesmas pessoas, as mesmas pessoas aqui ou até um pouco mais enxuto para ver se a gente precisa de alguma informação no começo, sei lá, rodar bass em alguma, é política e não em outra. Acho que é um papo um pouco mais complexo também.  
   
 

### 00:42:05

   
**Tatiana Nogueira:** Ô Fernando, ainda recorrente, não sei se uma semana é muito tempo, se vale a pena a gente marcar outras ainda essa semana, mas talvez não sei se faz sentido vocês desenharem aí uma proposta e a gente discutir em cima dela na próxima agenda. Pode ser?  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Posso ver aí?  
**Tatiana Nogueira:** Você consegue puxar?  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Acho que até seria legal marcar aqui com o time do Tega também.  
**Tatiana Nogueira:** Tá bom?  
**Renan Santos:** Boa.  
**Tega:** Beleza.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Ho.  
**Tega:** Так.  
**Renan Santos:** Até compartilhando aqui que dúvidas a gente tem, tá? Eh, nova C que inputs é necessário que o back end informe pra política que o que que a política consegue buscar por conta própria, considerando que a gente vai usar a Lapta como padronização aqui. Então, e segundo fazer isso dentro da política vai ser muito mais lento do que o backend informar ou vai ser mais ou menos parecido? Então, acho que a questão de tempo e quais dados são necessários pra gente entender aqui, principalmente para dia tá paraas outras aí acho que eu vou trazer só um ponto do porque que elas estão separadas, tá? A gente falou sobre juntar políticas, eu acho que não é a melhor ideia, mas deixa vocês entendem depois lá do lado de vocês, porque cada item aqui responde uma coisa diferente que vai desencadear numa alteração, uma visualização de tela, alguma coisa diferente, tá?  
   
 

### 00:43:23

   
**Renan Santos:** Então hoje elas estão agrupadas por necessidade, porque a gente não tem as features. Uma vez que eu tiver a feature de eh vistoria, por exemplo, isso aqui ele deixa de ser um bloque e eu posso rodar aqui junto com a minha tela de oferta. O que que vai mudar aqui? Se a pessoa for isenta, eu não vou pedir um fotos do veículo. Se ela não for isenta, eu vou pedir fotos do veículo. Só que para paralisar, eu dependo de ter essa feature de fotos do veículo, que a gente não vai ter na primeira entrega. Aos poucos a gente vai fazendo isso. Ah, quando tiver documento de residência, tiver a feature para solicitar documento de residência e aprovar, isso deixa de ser bloque e eu passo a rodar paralelo aqui junto com oferta. Então, ser separado aqui nesse sentido tem esses dois motivos, tá? O fato de eu querer talvez rodar elas em separado em algum momento e o segundo porque hoje já é separado mesmo, tá? Hoje elas já são análises que rodam separadas e hoje já rodam em sequência, se eu não me engano, se eu não me engano, todas aqui com exceção de débito, tá? que vocês comentaram ali, mas todas elas rodam a partir da da aprovação de crédito, então elas já rodam todas em paralelo, tá?  
   
 

### 00:44:31

   
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Rafa, se tu quiser reagir, eu ia falar minha outra dúvida anterior que vai mandar um pouco de assunto.  
**Rafael Lima Batista:** É, o meu ponto é especificamente sobre o renditas, que eu tenho dúvidas de se a melhor posição, dado que a gente pensa paraa renda é ele ser executado pós aprovação de crédito. Não sei se a gente pode discutir mais detalhadamente isso em algum outro momento. Não sei se vai dar tempo aqui, mas é muito porque a gente relaciona muito renditas aqui com a isenção, mas tem vários outros usos, aplicações da renda que a gente gostaria de poder fazer e que se relacionam com a C. por exemplo, eh, para para ser a gente necessita da renda para determinar a aprovação lá por compit de renda, por exemplo. Eh, hoje a gente faz com a renda declarada do cliente. A gente para alguns casos gostaria de usar alguma renda que fosse diferente dessa renda declarada ou enfim, garantir que a renda utilizada para cálculo da oferta do cliente não seja a renda declarada. Eh, então, talvez eu enxergue, não sei se o TEG concorda comigo, mas enxergue ali a posição da do cálculo da renda presumida em algum lugar, talvez diferente de hoje.  
**Tega:** Sim, até depois pra gente deixar esse processo flexível, né, tanto para a E quanto para F, Ric, enfim, todos eles ali.  
   
 

### 00:45:48

   
**Aurelio Saraiva:** Eh, para ser contexto, tá?  
**Tega:** Sim.  
**Aurelio Saraiva:** Essa parte de rendas aqui a gente deve rever inteira, tá? Então assim, por mais que tenha rendido aí, a gente vai reformular isso, tá? Porque assim, tem um componente que a gente vai desenvolver pra nova esteira, que é a comprovação de renda, tá? que vai ficar com responsável com o time de user e e assets, não, desculpa, time de trust, tá? O time de trust vai ficar responsável por esse documento de comprovação de renda, tá? Então a gente deve rever isso aí, como é que faz a política, né? E até analisar essa questão de renda de uma forma que seja da mesma forma, tanto para alto quanto para para home, tá? Para poder realmente ter reaproveitamento dos dados também ali. Então, então assim, por enquanto talvez a gente usa rinditas aqui, tá? Mas a medida que a gente for avançando, a gente deve evoluir e puxar esses assuntos aqui para refazer essa essa frente, tá?  
**Rafael Lima Batista:** Ah, perfeito.  
**Aurelio Saraiva:** E vai ser vai ser refeito esse ano ainda,  
**Tega:** О.  
   
 

### 00:46:39

   
**Aurelio Saraiva:** tá? Só tem que saber o time  
**Tega:** Ага.  
**Aurelio Saraiva:** aí.  
**Marcelo Rodrigues (Marcelinho):** É só um comentário rápido sobre esse assunto renditas. Hoje, na verdade, ela roda tanto o renditas quanto flex residência em vários momentos da esteira. Depois que aprovou em crédito, ele pode reexecutar se você tiver alguma alteração de algum dado, tá? Ela é um pouco uma política um pouquinho diferente, tá? Política, sim,  
**Renan Santos:** Yeah.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Eh,  
**Marcelo Rodrigues (Marcelinho):** é fixo no código aí.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** a minha dúvida era mais se a experiência do cliente no aplicativo vai mudar de alguma maneira ou não. E aí eu pergunto, por quê? na política de contrato, até tava olhando aqui, tem tem alguns critérios que são validações meio que iniciais ali de filtro duro. Então, por exemplo, situação do CPF, valida idade, UEF, coisas que no começo do do da esteira a gente já poderia validar, mas eu sei que tem alguns cenários que durante a esteira a informação pode ser alterada ou não.  
   
 

### 00:47:40

   
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** É, eu só queria saber se a gente tá levando em consideração a experiência e fora o crio e fora o backend para saber se de fato faz sentido essa nova arquitetura junto que com que a gente vai ter, se a gente pode flexibilizar algo, tornar algo mais eficiente, sabe?  
**Renan Santos:** Boa. Posso mostrar a visão que a gente tem paraa primeira entrega aqui que já tá mais à mão, tá? Ela vai ser muito parecida com a atual e em relação a informações que a gente pede, o que que o cliente vê em tela, o que que é necessário, tá? Então, a gente vai ter uma tela de oferta, como tem hoje. Eh, vou vou ignorar o que é dados aqui, tá? a gente vai ter a questão de documentoscopia, que acho que é importante lá também pra política de contrato, né? Reconhecimento facial, dados adicionais, que a gente tá um pouco na dúvida ainda de quais dados vão ser realmente necessários. Depende de onde a gente usa esses dados, a gente vai avaliar ainda, tá? Chave Pix, que é necessário, eh, e emissão de contrato, que daí tá relacionada com a, acho que aqui é o é o único que é pós pós política de contrato, né?  
   
 

### 00:48:40

   
**Renan Santos:** A política de contrato roda hoje depois da pasta completa. Não sei se hoje é logo após a pasta completa ou se depende de formalização, tá? Mas ele roda só depois que quase  
**Marcelo Rodrigues (Marcelinho):** É quase fechando. Quase fechando. É quando a última ação,  
**Renan Santos:** fechando.  
**Marcelo Rodrigues (Marcelinho):** a política de contrato roda quando tudo quando tá para fechar a pasta completa. É a última ação da pasta completa.  
**Renan Santos:** Ficar  
**Marcelo Rodrigues (Marcelinho):** que a completude dela que completa a pasta que envia paraa formalização.  
**Renan Santos:** aqui boa. Então a experiência vai ser essa, tá? Hoje, se pra política de contrato a gente depende de algum desses dados aqui, a gente não vai ter como adiantar. A gente não tá prevendo perguntar nada pro cliente antes ou rodar alguma análise antes dessa que tem aqui que favoreceria, tá? Uma coisa que a gente tava em discussão também era se nessa elegibilidade a gente olharia só para IQ débitos ou se a gente já pegaria outros critérios que tem na política de contrato e adiantaria também. Aí teria que fazer esse mapping de quais critérios da política contrato eu conseguiria rodar aqui, considerando que eu não tenho essas informações, não tenho biometria, não tenho documento validado, não tenho esses dados e tal.  
   
 

### 00:49:46

   
**Renan Santos:** O que for possível fazer, a gente poderia adiantar. Aí vai ser mais uma questão de custo, tá? O qu o qu o quanto o custo aumenta para eu trazer mais informações para cá. Então, seria o eh uma assertividade versus custos. Quanto mais informação adianto, mais assertível eu sou de que o lead que vai passar nessa esteira vai conseguir chegar até o final dela sem nenhum problema. Quanto menos informação, quanto menos validação eu fizer, né, do que a política contrato faz, menos eu vou conseguir eh finalizar, tá? Então, boa parte do que tem aqui é para features, né? Mas o IK débitos, ele já é um item que é para fechamento de contrato automático, que a gente daí entra na política de contrato que a gente não vai ter ação humana nessa primeira entrega. Então qualquer qualquer lead que seja barrado em algum desses critérios lá no final da esteira, quando antes do contrato ser gerado, vai ser descartado  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Eh, uma dúvida.  
**Renan Santos:** aqui.  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Nessa nova esteira que a gente vai ter a primeira entrega, nós já estamos pensando em nascer junto com aquela oferta de  
**Renan Santos:** Não,  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** cartão?  
   
 

### 00:50:49

   
**Renan Santos:** oferta de cartão acho que vai ser primeiro na esteira antiga. em algum momento a gente vai proentar para cá quando eles esverem pronto, tá? Mas não vai nascer junto. Inclusive tenho aqui, ó, eu coloquei, eu coloquei não, né? Tá no layout aqui nacionalidade e se a pessoa é PEP, isso aqui tá aqui especificamente por causa de cartão, tá? Então, provavelmente na primeira entrega não vai ter essas informações. Não sei se precisa na política de contrato hoje e de onde ela pega essa informação, mas hoje a gente não pede isso aqui, tá? Na estirat tem uma coisa, acho que é top, né, Aurélio, mas daí não faz, não sei se faz diferença aqui paraas análises que a gente faz, porque a gente falou sobre Topap, assim que Topap tiver pronto, a gente trazer e também, se eu não me engano, a política de TopAP, não sei se a política AC é separada da política C de first flow, tá? Mas eu fico em dúvida só sobre esses outros itens aqui. Só que topapo é um papo à parte, porque a gente tem várias outras coisas para para adequar aqui quando vier o lead topup, tá? Então não é não vai ser tão distante da primeira entrega,  
   
 

### 00:51:46

   
**Aurelio Saraiva:** Isso, isso, mas o, isso, mas o top tá na frente de reestruturação, estruturação lá,  
**Renan Santos:** mas  
**Aurelio Saraiva:** né? Então, eh, ele deve sua própria geração de oferta, né? Em uma vez que eu tenho a geração de oferta, aí eu sim eu entro na nova esteira que a gente tem aqui, tá?  
**Renan Santos:** boa.  
**Aurelio Saraiva:** Aí eles devem ter o seu própria,  
**Renan Santos:** Então isso aqui  
**Aurelio Saraiva:** sua própria PQ, sua própria de crédito lá,  
**Renan Santos:** beleza.  
**Aurelio Saraiva:** né? Tudo separado também,  
**Renan Santos:** Meu receio não tem receio,  
**Aurelio Saraiva:** tá?  
**Renan Santos:** na verdade, né? Porque top não precisa de praticamente nada disso aqui, né? Tipo,  
**Aurelio Saraiva:** É,  
**Renan Santos:** eu não rodo essas  
**Aurelio Saraiva:** não não deveria, né? Porque assim,  
**Renan Santos:** críticas,  
**Aurelio Saraiva:** se a gente tiver que tá pedindo alguma coisa aí, a gente tária, a gente vai tá acabando perdendo Lí, tá? Então assim, eh,  
**Renan Santos:** tá?  
**Marcelo Rodrigues (Marcelinho):** Não é,  
**Aurelio Saraiva:** teoricamente o L top deveria entrar na esteira,  
   
 

### 00:52:21

   
**Marcelo Rodrigues (Marcelinho):** ele pula isso,  
**Aurelio Saraiva:** na esteira ouro, tá?  
**Marcelo Rodrigues (Marcelinho):** ele pula. É, a gente fala topo, mas temos outras complicações, tá?  
**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Ja.  
**Marcelo Rodrigues (Marcelinho):** Durante um tempo a gente descobriu na esteira que existe o garantidor da operação anterior pode pedir empréstimo como no nome dele e transferir a dívida para ele. Tipo, é um top meio de transformação de empréstimo. Então, cara, vai ser outra briga que a gente vai ter que ver, acho que em estruturação também.  
**Aurelio Saraiva:** Ah, mas eu acho que transferência de outra dívida aí é como se é é IQ, né?  
**Marcelo Rodrigues (Marcelinho):** Então, mais ou menos, porque eh pelo que o pessoal falou, tem que olhar o histórico, porque ele é meio que um leíd de repetição, entendeu? Porque tem que olhar, enfim,  
**Aurelio Saraiva:** Não,  
**Marcelo Rodrigues (Marcelinho):** tem uma diferençazinha,  
**Aurelio Saraiva:** mas mas que que eu digo que elite é IQ porque assim eu tenho que dar baixa no contrato anterior,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** No.  
**Aurelio Saraiva:** dar baixa no Gravame, criar um novo contrato.  
   
 

### 00:53:07

   
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** Eu tenho um processo ali, né? Aí, beleza. Aí eu tenho outras particularidades na esteira que para esse cliente, né?  
**Renan Santos:** Pô,  
**Aurelio Saraiva:** Mas  
**Marcelo Rodrigues (Marcelinho):** Exato. E ele tem que gerar como ftil o contrato no final.  
**Renan Santos:** eu eu para mim esse aí entra naquele cenário dos  
**Aurelio Saraiva:** sim.  
**Renan Santos:** 10% de 2027, tá? Que a gente vai decidir se a gente só ignora e corta ou se a gente trata de fato,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Renan Santos:** sabe?  
**Marcelo Rodrigues (Marcelinho):** exato.  
**Renan Santos:** Deve ser muito específico quando  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** Sì.  
**Renan Santos:** sei.  
**Marcelo Rodrigues (Marcelinho):** é sim, olhando na volumetria geral, é, mas acontece.  
**Renan Santos:** Sim, sim.  
**Marcelo Rodrigues (Marcelinho):** E isso vira ticket hoje na esteira para para tirar o a tag de top lá forçadamente  
**Renan Santos:** É  
**Marcelo Rodrigues (Marcelinho):** viac. Yeah.  
**Renan Santos:** boa. Temos um minutinho aí. Se vocês querem tirar alguma outra dúvida, algum ponto?  
   
 

### 00:53:45

   
**Renan Santos:** Acho que OK o que a Tusery, né? A gente se se reencontrar aqui na próxima semana, tá? Semal, aí vocês conseguem, vocês conseguirem, né, trazer uma visão proposta, tá, de AC, outras políticas para esse para essa etapa aqui. Eu mandei o link, mas se alguém quiser, não conseguir me pode me procurar no Slack ali que eu mando lá também. E qualquer outra informação que vocês precisarem, que tiverem tirar dúvida, pode mandar SNC ou marcar uma tipo específica, tá? Que daí eu consigo ajudar.  
**Tega:** Beleza, muito obrigado aí, pessoal. Obrigado aí por compartilhar e contem com a gente aí também.  
**Aurelio Saraiva:** Tá, o único último ponto aí, tá? Eh, assim, ter que fazer essas novas políticas, tudo mais assim, né? Eh, meu meu pedido é que assim, não faça uma nova política por fazer uma nova política, uma nova esteira, tá? Aproveite esse momento para também fazer otimizações, né? Analisar aquilo que vocês estão pedindo de dado, se faz sentido, não faz. aquele campo que tá lá na esteira de auto antiga, que a gente não pode tirar porque quebra alguma coisa, porque a gente não sabe por que onde que vai ser o side effect, tá? Então assim, eu meu pedido é pra gente rever, tá? E tentar simplificar, eh, fazer como deveria ser corretamente, tá? Acho que é uma oportunidade para assim, tá começando do zero, então a gente tem oportunidades aqui, tá?  
   
 

### A transcrição foi encerrada após 00:56:05

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr