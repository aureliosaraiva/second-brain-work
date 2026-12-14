# **ð Observações**  

 jul. 21, 2026

## **Iniciativa Kanastra**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Guilherme Moreira](mailto:guilherme.moreira@creditas.com.br) <andre.paz@creditas.com> [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Iniciativa Kanastra](https://calendar.google.com/calendar/event?eid=MjJoMmJ2MDJodjI0ZDF2bWdoOGRocTg2NjcgZWxpc2EudmllaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?usp=drive_web&tab=t.vfxaqbe5ydj8) 

  
  

### **Resumo**

A reunião revisou a sincronização de sistemas e definiu a estratégia gradual de migração para Canastra.  
  
**Melhorias e Contexto Canastra**  
Melhorias recentes reduziram contratos inconsistentes para zero. A migração para a API Canastra visa substituir o envio de arquivos CNAB e aumentar a estabilidade operacional.  
  
**Desafios de Integração Técnica**  
Discussões técnicas abordaram a implementação de dupla validação com CERC e a orquestração via Temporal IO ou tarefas agendadas para evitar conflitos de processamento em renegociações.  
  
**Estratégia de Migração Gradual**  
Ficou decidido que a migração deve iniciar por fundos de baixo risco para validar ganhos operacionais antes da escala para operações críticas.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Compartilhar documentação: Compartilhar a documentação técnica da plataforma Canastra com os membros da equipe para viabilizar o desenvolvimento.
  - \[O grupo\] Definir orquestração: Avaliar e definir o padrão de comunicação entre serviços, comparando o uso do Temporal IO com o padrão de transação Saga para garantir a sincronização.
  - \[Manoel Jose De Freitas Neto, Elisa Basbaum De Souza Vieira\] Analisar cancelamento CERC: Investigar a possibilidade técnica de realizar cancelamentos de contratos individuais na CERC em vez de apenas lotes fechados.
  - \[Aurelio Saraiva\] Estruturar renegociação: Mapear a lógica de fila necessária para o processo de reestruturação de contratos, prevenindo conflitos com sincronizações pendentes.
  - \[Aurelio Saraiva\] Compartilhar documentação: Compartilhar os desenhos da solução e as especificações da API da Canastra com o grupo.
  - \[Elisa Basbaum De Souza Vieira\] Investigar prestação de contas: Reunir com Carla Moreira e o time de prestação de contas para entender as divergências nos arquivos.

  
  

### **Detalhes**

  - **Sincronização entre Fachada e Service**: Manoel Jose De Freitas Neto informou que houve uma melhoria significativa nos problemas de sincronismo entre a fachada e o serviço, reduzindo o número de contratos inconsistentes de mais de 2.000 para praticamente zero ([00:01:26](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.mca1co6dncvo)).
  - **Discussão informal sobre férias**: Os participantes discutiram brevemente a possibilidade de transferência ou negociação de dias de férias entre os membros da equipe como forma de lidar com o cansaço acumulado, sem que isso tenha se tornado uma decisão formal ([00:03:14](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.qua5rlf5gp9)).
  - **Contexto da migração para Canastra**: Elisa Basbaum De Souza Vieira apresentou o contexto da nova plataforma da Canastra, que substituirá o envio de arquivos CNAB por comunicação via API, visando mitigar problemas operacionais recorrentes e melhorar a estabilidade da operação ([00:04:02](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.msdgowm9mhyo)).
  - **Necessidade de estrutura de dupla confirmação**: Aurélio Saraiva explicou que a migração exige a construção de uma estrutura de "dupla confirmação" (ou dupla camada de verificação), onde o sistema deve aguardar a validação da CERC, via Canastra, antes de processar movimentações de contratos ou baixas de parcelas ([00:07:18](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.k6gpyh14378w)).
  - **Fluxo de retorno da Canastra**: Elisa Basbaum De Souza Vieira e Aurélio Saraiva esclareceram que o fluxo de resposta da Canastra não é imediato, pois a Canastra precisa realizar suas próprias validações na CERC antes de enviar o retorno de sucesso para a Creditas ([00:09:47](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.vg6tizfsf688)).
  - **Orquestração e fila de processamento**: Foi discutido que as operações precisam respeitar uma fila de envio (FIFO) para evitar conflitos, bloqueando operações subsequentes como renegociações ou baixas até que a confirmação da operação anterior seja efetivamente recebida ([00:11:31](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.wsy95ya419vq)) ([00:13:30](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.9k7zd98vbkpj)).
  - **Responsabilidade da Canastra**: Aurélio Saraiva esclareceu que a responsabilidade pela comunicação direta com a CERC é da Canastra, cabendo à Creditas apenas consumir as alterações enviadas pela Canastra e manter o sincronismo interno ([00:14:25](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.p34g7p4utkws)).
  - **Uso de Temporal IO para orquestração**: Manoel Jose De Freitas Neto sugeriu o uso do Temporal IO para orquestrar essa comunicação orientada a eventos, embora tenha sido debatido o impacto no custo e na volumetria de transações, dada a necessidade de um controle rigoroso ([00:15:32](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.p2i7xwbx3qds)).
  - **Definição da fonte da verdade e orquestração**: O grupo debateu se o serviço "File Engine" ou "Fund Eligibility" deveria atuar como a fonte da verdade. Manoel Jose De Freitas Neto avaliou que o "File Engine" estaria melhor posicionado para orquestrar essas comunicações, integrando-se aos processos de assinatura existentes ([00:19:19](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.e42500738c9t)).
  - **Estratégia de sincronização por lotes**: Aurélio Saraiva propôs uma estratégia de sincronização de estoques via tarefas agendadas (Cron) a cada 30 minutos, minimizando a necessidade de orquestração complexa em tempo real, exceto para processos críticos como reestruturação ([00:23:07](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.rj3k86sarzdf)).
  - **Desafios da renegociação em consignados**: Elisa Basbaum De Souza Vieira expressou preocupação sobre como garantir que a fila de processamento não bloqueie a operação de renegociação de consignados, que demanda alta agilidade e volume ([00:25:17](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.ygn88ge4bj8g)).
  - **Fluxo de cancelamento de contratos**: Rodrigo Silva De Carvalho e o time discutiram como tratar o cancelamento de contratos, ressaltando que a recompra é um fluxo interno e que é necessário garantir que os serviços reajam adequadamente a esses cancelamentos ([00:28:41](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.ojpsm1u4l1p1)).
  - **Conflitos entre pagamentos e renegociações**: Guilherme Moreira e os participantes abordaram o problema crítico em que um cliente paga uma parcela enquanto uma renegociação está em curso, gerando invalidação de propostas e inconsistências que precisam ser tratadas no novo modelo ([00:31:34](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.u18qe5xblvea)).
  - **Dependência da CERC e limitações de lote**: Elisa Basbaum De Souza Vieira questionou se a migração para a API da Canastra permitirá o cancelamento individual de contratos, superando a limitação atual da CERC que, segundo a equipe, exige o cancelamento de lotes inteiros ([00:33:40](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.yl1y6usvirdx)) ([00:36:13](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.4ok9ilqrnnmi)).
  - **Compartilhamento de documentação técnica**: Aurélio Saraiva comprometeu-se a compartilhar a documentação técnica da API da Canastra e os desenhos da solução proposta para que a equipe possa avaliar os próximos passos ([00:40:21](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.ekj7o4j06t8y)).
  - **Considerações sobre IPCA e divergências**: Guilherme Moreira e Aurélio Saraiva pontuaram a necessidade de realizar ajustes no cálculo do IPCA e de registrar os motivos de divergência em baixas de parcelas para evitar erros operacionais e retrabalho ([00:41:31](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.rnktt8cnc6tu)).
  - **Definição dos ganhos operacionais**: Rodrigo Silva De Carvalho e Elisa Basbaum De Souza Vieira concordaram que é fundamental materializar os ganhos da migração para justificar a mudança. Foi reforçado que a migração deve começar por fundos de baixo risco para validar o processo antes de escalar para fundos mais críticos ([00:44:47](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.cswobo51ecu4)) ([00:47:14](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.mv2t1llaw8rf)).
  - **Validação com o time de prestação de contas**: Elisa Basbaum De Souza Vieira planeja conversar com o time de prestação de contas (Carla) para entender as causas raiz dos problemas atuais de processamento e confirmar se a migração para a API resolverá essas divergências específicas antes de prosseguir com a implementação ([00:43:51](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.opwu5ljvzl1g)) ([00:50:19](https://docs.google.com/document/d/1_8a7u_pr02VZ7cIsAbVA365caf8JcliNFTnBS8tlV3Q/edit?ouid=108913238464406425154#heading=h.gyb0u6rfi72u)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=mjisWjY9XEWhpcMoxa6QDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 21, 2026

## **Iniciativa Kanastra - Transcrição**

### **00:01:26**

  

**Manoel Jose De Freitas Neto:** Hello.

**Elisa Basbaum De Souza Vieira:** Alô, tudo bem?

**Manoel Jose De Freitas Neto:** ou quer uma notícia boa?

**Elisa Basbaum De Souza Vieira:** É.

**Manoel Jose De Freitas Neto:** Nós tínhamos muitos problemas de sincronismo entre a fachada e service, né?

**Elisa Basbaum De Souza Vieira:** Uhum.

**Manoel Jose De Freitas Neto:** Pois é, eu fiz uns esquemas com o Bajo e com o nosso amigo Cláudio,

**Elisa Basbaum De Souza Vieira:** Olha

**Manoel Jose De Freitas Neto:** que matou tantas coisas legais disso. É pique, é pique assim, a gente não tem, é pique vai acabar. A ontem tinha sete,

**Elisa Basbaum De Souza Vieira:** só.

**Manoel Jose De Freitas Neto:** até ontem tinha 1000, até até eu entrar de férias tinha mais de 2.000 contratos inconsistentes. Aí ontem tinha 745. Aí hoje tem sabe quantos?

**Elisa Basbaum De Souza Vieira:** Hum. Zero dois

**Manoel Jose De Freitas Neto:** Não tem um, mas é por conta do Tem um,

**Elisa Basbaum De Souza Vieira:** um.

**Manoel Jose De Freitas Neto:** mas é por conta que da quer do Rest é D-1. Aí amanhã ela vai

**Elisa Basbaum De Souza Vieira:** Ah,

**Manoel Jose De Freitas Neto:** zerar.

  
  

### **00:02:34**

  

**Elisa Basbaum De Souza Vieira:** olha só. Muito bom.

**Manoel Jose De Freitas Neto:** Já perguntei até pro bajo.

**Elisa Basbaum De Souza Vieira:** Parabéns.

**Manoel Jose De Freitas Neto:** Ah, menina, nós aqui é é f\*\*\*, velho. Você tá doido.

**Elisa Basbaum De Souza Vieira:** São muito bons.

**Manoel Jose De Freitas Neto:** Oxe, velho.

**Elisa Basbaum De Souza Vieira:** Gostam assim quando eu descubro as coisas que foram

**Manoel Jose De Freitas Neto:** Quê?

**Elisa Basbaum De Souza Vieira:** resolvidas.

**Guilherme Moreira:** Bom dia, galera.

**Manoel Jose De Freitas Neto:** Bom dia, amor.

**Guilherme Moreira:** Aí cansado.

**Elisa Basbaum De Souza Vieira:** Bom dia.

**Manoel Jose De Freitas Neto:** Como você tá?

**Guilherme Moreira:** Ah,

**Elisa Basbaum De Souza Vieira:** Terça-feira.

**Guilherme Moreira:** tá bem.

**Elisa Basbaum De Souza Vieira:** Yeah.

**Guilherme Moreira:** É. semana já deu que tinha que dar já.

**Elisa Basbaum De Souza Vieira:** Aou ontem falei gente ainda segunda.

**Guilherme Moreira:** Louco.

**Elisa Basbaum De Souza Vieira:** Perfeito.

**Manoel Jose De Freitas Neto:** Moreira, quer umas férias?

**Guilherme Moreira:** Hum.

**Manoel Jose De Freitas Neto:** Tira férias,

**Guilherme Moreira:** Tá, você tá me oferecendo,

**Manoel Jose De Freitas Neto:** Moreira.

**Guilherme Moreira:** Féisc.

  
  

### **00:03:14**

  

**Manoel Jose De Freitas Neto:** Eu vendo umas férias para você. Você quer?

**Guilherme Moreira:** É.

**Manoel Jose De Freitas Neto:** Tem mais cinco dias.

**Elisa Basbaum De Souza Vieira:** Pô, ia ser bom, né, se pudesse esse negócio do tipo,

**Guilherme Moreira:** Hum.

**Elisa Basbaum De Souza Vieira:** a olha eu não quero. Você quer comprar?

**Guilherme Moreira:** É, o problema é que não tem como mano trabalhar por dois,

**Manoel Jose De Freitas Neto:** É,

**Guilherme Moreira:** né?

**Manoel Jose De Freitas Neto:** eu eu não quero, eu não quero vender paraa empresa, eu quero vender para você,

**Elisa Basbaum De Souza Vieira:** Exato.

**Manoel Jose De Freitas Neto:** mulher.

**Elisa Basbaum De Souza Vieira:** Tipo, você tira mos dias e aí eu eu mando acho um equilíbrio.

**Guilherme Moreira:** Isso e aí

**Rodrigo Silva De Carvalho:** E aí, bom

**Elisa Basbaum De Souza Vieira:** Mudar essa ideia lá para pico. Não acha,

**Guilherme Moreira:** M.

**Rodrigo Silva De Carvalho:** dia,

**Elisa Basbaum De Souza Vieira:** Rodrigo que devia ter essa ideia da gente, ah, eu não quero tirar minhas férias 30 dias, mas você quer? Aí eu te vendo uns 10 dias, aí você fica com 40.

**Rodrigo Silva De Carvalho:** pera aí que eu fiquei confuso agora.

**Manoel Jose De Freitas Neto:** é que o Moreira tá cansado.

  
  

### **00:04:02**

  

**Elisa Basbaum De Souza Vieira:** Eu

**Manoel Jose De Freitas Neto:** Aí eu ainda tenho uns cinco dias de férias aí da do outro do último ano. Aí eu quero dar esses cinco dias pro Moreira, sabe?

**Rodrigo Silva De Carvalho:** Ah, entendi.

**Elisa Basbaum De Souza Vieira:** podia poder vender pro seu amiguinho,

**Guilherme Moreira:** Tá

**Rodrigo Silva De Carvalho:** Ah,

**Elisa Basbaum De Souza Vieira:** mas ele precisa mais que

**Rodrigo Silva De Carvalho:** ia virar um ia virar um mercado paralelo

**Elisa Basbaum De Souza Vieira:** você.

**Guilherme Moreira:** valendo.

**Rodrigo Silva De Carvalho:** absurdo.

**Elisa Basbaum De Souza Vieira:** Férias.

**Rodrigo Silva De Carvalho:** Com certeza.

**Aurelio Saraiva:** E aí, gente, tudo bom?

**Rodrigo Silva De Carvalho:** E aí?

**Guilherme Moreira:** Oje.

**Aurelio Saraiva:** Bom dia, gente.

**Elisa Basbaum De Souza Vieira:** Já bo tá gravando já, ó. Eh, eu não sei, acho que todo mundo aqui já tem um pouco do contexto sobre o que que é essa história da Canastra, mas aí só trazendo um pouquinho aqui para todo mundo da mesma página no geral, a Canast ela tem uma nova plataforma que eles desenvolveram ali que diz que vai resolver n problemas que temos hoje com eles. E aí, só que para essa nova plataforma não existe mais que NABABS, exó comunicação por API.

  
  

### **00:05:03**

  

**Elisa Basbaum De Souza Vieira:** Aí a iniciativa aqui não é só fazer essa mudança aqui na PRI, é a gente consertar todos os problemas que a gente tem envolvendo a canastra hoje para conseguir ir para essa migração de API e a operação conseguir continuar e até melhorar. Então a gente mitigar todos os problemas que a gente tem hoje com a canastro. E aí o Aurélio fez ali um discovery com eles e tal. E aí a ideia desse papo é o Aurélio trazer para vocês tudo que ele descobriu, o que que ele pensou e tal na parte mais técnica, que aí depois a gente vai pegar aqui o bastão também e começar a e vendo como a gente vai encaixar isso aqui em funding. Aí aqui a gente tá falando de prestação de contas, reestruturação e sessão, tá? Toda a comunicação que a gente faz com a canasta. Acho que é esse o contexto. E aí, Aurélio? Posso?

**Aurelio Saraiva:** Beleza. É assim, eu não tenho um desver tão detalhado assim. Não tá, eu analisei viabilidade de alguns pontos aqui, tá?

  
  

### **00:06:02**

  

**Aurelio Saraiva:** Eh, dentro do do ecossistema, tá? Eh, tô tentando encontrar aqui a meus documentos aqui, tá? Eu não tô perdendo aqui, perdendo pacote aqui no quantidade de de a gente gerenciar as coisas aqui. Já, já acho, já. Tá, mas assim, eh, eu vou passar para vocês, tá? a documentação, não sei se vocês já tem a documentação do da canastra, tá? Eh, eu vou eu vou passar para vocês. Eu tenho uma IP aqui já de ambiente de TG para fazer teste, tá? Eh, e eu cheguei a fazer alguns testes ali, tá? De mas é com coisa simples de sessão e baixa de parcela de processo, tá? Eh, no que eu tinha verificado, tá? Assim, eu acho que eu vou acho que eu chamei o Manuel e o Ribeiro para o o Moreira para falar, né? Inclusive, né? E assim, tecnicamente o serviço que a gente já tem é o suficiente para fazer isso aí, tá? Eh, o ponto é que assim, eu tenho elegibility, né, que vai fazer a parte de selecionar os contratos.

  
  

### **00:07:18**

  

**Aurelio Saraiva:** Isso segue igual como qualquer outro, né? Eh, o ponto é que em vez de gerar uma saída de arquivo, né, a gente vai mandar isso aí automaticamente VIPI, tá? Um ponto na nessa estrutura que eu que eu tinha visto é que a gente vai precisar construir uma essa sim, talvez seja uma parte mais complexa, né? Eh, construir uma maneira de sincronização de dos contratos, tá? Eh, a gente vai ter que eh tem que ter tem que ter algum tipo de dentro da estrutura, tá? De de dupla confirmação, tá? O que que é dupla confirmação, né? Eh, eu preciso ter uma mudança de um estado, de um contrato, por exemplo, eu fiz uma chamada de IPI fazendo a sessão, tá? OK. Tá ali, diz que a sessão era do fundo A, foi pro fundo B. Tá, tá concretizado? Não, não está concretizado. Sabe por quê? Eu só vou ter essa concretização quando a CC me devolver a informação que tá OK. Enquanto a CC não devolver, eu não posso mais manipular aquele contrato. Aquele contrato não pode me mais, eu não posso mais abaixo na parcela.

  
  

### **00:08:37**

  

**Aurelio Saraiva:** Eu não posso mais movimentar ele no contrato de sessão enquanto a CC não devolver a informação, tá? A mesma coisa é é quando eu dou baixa numa parcela, tá? Se eu tô dando baixa de uma parcela, né, fazendo a a reconciliação de estoque, né, aquele contrato inteiro, ele ficou num estado de instável, né? Yeah. Ou seja, eu não posso mais movimentar ele de de sessão e eu também não posso fazer mais comunicação de parcelas enquanto a última a última movimentação não foi confirmada pela CERC. Por quê? Porque se eu tentar fazer uma nova conciliação do estoque, vai dar divergência. Se eu tentar fazer movimentação profundo, vai dar divergência, tá? Então assim, a a chamar IPI da canastra é a parte mais fácil que tem aí do do rolê, tá? Assim, o o o ponto maior é é como é que a gente garante essa sincronização de dupla camada aí, né? Essa dupla verificação que uma coisa eu movimentei e outra coisa agora e agora eu descrevei porque eu confirmi aquela operação foi concluída, né? Eh, esse tá o maior maior dor hoje é do processo.

  
  

### **00:09:47**

  

**Aurelio Saraiva:** E isso sim a gente vai ter que construir uma aplicação nova, tá? Para tratar isso. E como é que a gente vai sincronizar isso com o nosso ecossistema aí, tá? Fala aí,

**Elisa Basbaum De Souza Vieira:** É uma dúvida nesse fluxo.

**Aurelio Saraiva:** Elisa.

**Elisa Basbaum De Souza Vieira:** Aí então a canasta não vai responder pra gente que a cer deu certo ou a gente eles vão responder aí é que a gente vai ter o OK. Só que isso pode demorar, não é automático. ele refletiu, a gente já tem esse retorno.

**Aurelio Saraiva:** Eh, não é automático, tá? A canasta, ela vai dar um OK quando eu fizer a sessão, tá? Dizendo que OK, né? Eu recebi ali, né? ele vai fazer algumas análises, algumas algumas validações ali, eh, e vai devolver uma resposta na IPI, tá? Eh, automaticamente ali, tá? Só que o registro na CERC ele leva um tempo, não é tão imediato, não é tão automático assim. Então, eh, não é porque a IPA da Canastra me deu OK, significa que,

  
  

### **00:10:40**

  

**Elisa Basbaum De Souza Vieira:** Угу.

**Aurelio Saraiva:** OK, agora esse contrato pertence ao outro fundo, não necessariamente, tá? Eh, não, não é a gente que vai se conectar a CERC, tá? Quem é que essa responsabilidade é da canasta, então a canasta que vai se conectar a CERC, a gente vai escutar as alterações da canasta, a canasta que vai devolver pra gente. Olha, eh, tá tudo certo na CERC, então pode dar baixa nesse nessa operação do lado de vocês aqui, tá?

**Elisa Basbaum De Souza Vieira:** Então é o vi de novo. Vai recebeu o primeiro. OK. Ó,

**Aurelio Saraiva:** Eh,

**Elisa Basbaum De Souza Vieira:** recebi. Vou tentar aqui acerc. Aí ele tenta cerc dá certo eles de volta. Mais um OK. Basicamente é isso,

**Aurelio Saraiva:** é isso

**Elisa Basbaum De Souza Vieira:** tá? É,

**Aurelio Saraiva:** aí.

**Elisa Basbaum De Souza Vieira:** aí eu tava falando com Margulhos ontem história desse fluxo. Aí eu acho que a gente vai ter que fazer funding, controlar tudo isso.

  
  

### **00:11:31**

  

**Elisa Basbaum De Souza Vieira:** Então mandou um, escutou de volta, daí pode mandar. Então tipo prestação de contas, reestruturação e sessão,

**Aurelio Saraiva:** Угу.

**Elisa Basbaum De Souza Vieira:** porque hoje acontece, né, aleatório. Cada área tá mandando seus arquivos em qualquer momento do dia e a canastra se embanana. Nó eles até reclamam que a gente manda uma renegociação de uma parcela que a gente nem pagou lá e aqui a gente já tá com ela paga. Então eu acho que paraa PI funcionar, porque senão a gente vai começar a ter problema e aí eles não vão conseguir ener. energar o resultado das coisas e aquilo que você falou também tem mexer na mão.

**Aurelio Saraiva:** Não. Eh, isso vai ter que isso em todas essas áreas eh vai ter que partir de um único ponto, tá? Vai ter que respeitar, digamos assim, a fila de de envio, né? Porque eh se eu fiz a comunicação de baixa de uma parcela e eu não recebi retorno ainda da completo, né? Eh, eu não posso fazer renegociação, não posso fazer reituração, tá bloqueado assim, não adianta eu seguir ele no processo, né?

  
  

### **00:12:31**

  

**Aurelio Saraiva:** Enquanto tem que entrar numa fila, né? Eh, só para só para depois fazer, né? E aí é aí vai depender de alguns processos internos nossos, né? O quanto que aquela renegociação é válida, se não debaixa completa entre negócio, né? Eh, se não debaixo completo,

**Elisa Basbaum De Souza Vieira:** É hoje.

**Aurelio Saraiva:** porque eu posso ter divergência, por exemplo, a CERC pode me rejeitar dizendo que tá com divergência, aí eu tenho que fazer alguma alteração interna, né? Talvez, não sei, tá? Eu tô chutando, tá? Imagina. E que eu tenho que refazer aquela negociação porque os valores mudaram,

**Elisa Basbaum De Souza Vieira:** É,

**Aurelio Saraiva:** né?

**Elisa Basbaum De Souza Vieira:** hoje nesse fluxo o que funciona é aí no caso de auto, por exemplo, se tem um boleto pago, a gente cancela a Reneg. Então, qualquer novo pagamento a gente cancela a reestruturação que tava em em curso antes.

**Aurelio Saraiva:** Угуm.

**Elisa Basbaum De Souza Vieira:** Eh, aí isso aqui do nosso lado, né? Aí no caso do de Banguelas, por exemplo, ali do Endbank, o que acontece é a gente tá mandando errado, aí o endank tá aí, eu tô falando bank, mas a canastra vai dar o mesmo problema.

  
  

### **00:13:30**

  

**Elisa Basbaum De Souza Vieira:** Eles rejeitam esse arquivo porque a gente tá falando que aquela parcela tá paga, mas eles falaram: "Mas eu não recebi esse pagamento ainda, essa informação de pagamento, né? Eu não processei isso aqui ainda. Aí eles rejeitam, a gente tem que reenviar depois de fazer essa baixa. Por isso que eu acho que aí se a gente organizar o funding, por eu tô falando funding, que eu acho que é onde ficaria, tiver organizando esse fluxo, aí o próprio sistema vai falar: "Beleza, agora eu já baixei essa parcela, a canasta já baixou, agora eu posso enviar essa Rennect". Eu acho que a essa fila que a gente vai ter que ver como

**Aurelio Saraiva:** Uhum.

**Elisa Basbaum De Souza Vieira:** fazer.

**Aurelio Saraiva:** Sim. Pode. E assim e e as três coisas meio que uma vai bloqueando a outra, né? Por exemplo, se eu fiz movimentação de fundo, né? Eu não posso fazer eh comunicar renegociação e nem baixa de estoque daquele contrato até que eu tenha confirmação e assim a gente vai ficar é meio que é é um waterfall, tem que seguir uma fila ali, porque senão um atropela o outro e gera que gera o problema atual,

  
  

### **00:14:25**

  

**Elisa Basbaum De Souza Vieira:** Isso.

**Aurelio Saraiva:** né?

**Guilherme Moreira:** Bom, eh, esse retorno da SEC das estações, ele acontece, só para entender melhor o cenário, né? Ele acontece quando a quando a canastra é o cedente, então é quando a canastra se ela conseguiu registrar na séda do contrato ou ele vai acontecer nas sessões para um fundo que que é administrado pela canastra quando ele confirmou o recebimento. Em qual das pontas tá esse?

**Aurelio Saraiva:** Eh, Yeah. Não sei te dizer, tá, Moreira? Eu eu entendo bem pouco dessa desse fluxo aí,

**Guilherme Moreira:** О.

**Aurelio Saraiva:** tá? Mas eh nas conversas que eu tive com o pessoal da Canastra, tá? Eh a existe uma responsabilidade da Canastra em manter a base de dados eles internas sincronizada com com a SEC, tá? Isso é uma responsabilidade da canastra, não é de acreditas. A comunicação, o contrato, quem tem o contrato com a CQ,

**Guilherme Moreira:** M.

**Aurelio Saraiva:** né, é a é a é a canasta, tá? Não é, acredito, acredito, não tenho encontrado com com a SEC nesse cenário, tá?

  
  

### **00:15:32**

  

**Aurelio Saraiva:** E e essa comunicação é entre Cerc e Canastra. E a canasta só vai repassar pra gente e garantir que tava tá OK do lado deles em eh a as duplas a dupla verificação de tudo, tá? Então eu não sei te responder esse ponto diretamente, tá? Eu sei, nem sei, não sei se responder de alguma forma.

**Manoel Jose De Freitas Neto:** É, no fim a canastra vai lidar tudo com com toda questão de segurança e questão de disponibilidade dos contratos e de APIs lá pra gente a canest vai ser uma camada que vai abstrair a a gente da CTA. Mas tô pensando aqui como é que a gente faz essa comunicação entre serviços, velho. Eh, eu tô pensando hoje a gente não tem forte uma definição de padrão de padrão design pattern aqui de saga ou qualquer coisa do tipo. como a gente como como E aí eu pensei exatamente no que você falou, Aurélio, da gente fazer um um uma pipeline, talvez aqui eu fico me perguntando duas coisas, tá? Uma, será já se se o aquilo lá que a gente já tá usando, o temporal IO não caberia aqui ou se ele ou se a gente se a gente o uso dele aqui ainda não tá tão tão tão definido aqui na Creditos.

  
  

### **00:17:05**

  

**Manoel Jose De Freitas Neto:** E dois, se vale, se caso a gente não possa usar isso, não valeria a pena a gente ter que revisitar os serviços aqui para de de sessões, né, pra gente ter um uma comunicação entre uma comunicação orientada a eventos mesmo, tipo ah, isso daqui e ter uma transação compensatória também, sabe? Só chega seguir o padrãozinho do saga mesmo, sabe?

**Aurelio Saraiva:** Uhum. É o temporal IO, né? Respondendo ponto. Eh, dá para usar sim, tá? Assim, não é que é um padrão não estabelecido, a gente já adotou ele, né? Eh, dá pra gente usar ele para para orquestação, tá? Eh, tem que ver o quanto que vale a pena, porque pode se tornar uma volumetria muito alta. a gente tem que ver como que a gente vai estruturar, tá? Uma coisa é o movimentar lote, tá? Eh, lote de contrato, lote de parcelas que eu quero sincronizar. Outra coisa eh é se eu quiser fazer parcela a parcela, parcela a parcela e contrato a contrato, tá?

  
  

### **00:18:15**

  

**Aurelio Saraiva:** Isso a IPA suporta hoje, né? Não é um cenário que talvez a gente queira, pelo menos não, no início, no curto prazo. Por quê? Porque alguém vai ter que assinar o contrato da CLstein na movimentação do do fundo, né? E ninguém quer fazer eh 1000 vezes isso no único dia, tem que assinar várias vezes, né? A não ser que a gente automatize esse processo de assinatura, que existe projeto para isso, né? De autoassinatura. Eh, mas enquanto eu não tiver isso aí, eh, o contrato de um a um não é muito piável, tá? Mas a IPI é suporta, tá? Mas aí se eu fizer o contrato um a um e orquestrado no temporal IO, tá? Eh, o número de transações é altíssimo e aí o custo da plataforma também fica muito caro e aí tem que ver o quanto que vale a pena a gente seguir, tá? É assim, eh, assim, não tem nenhum impeditivo, tá? Mas é, eu acho que é é analisar, né, os impactos, né, e ver o quanto isso cresceria em termos de de volume de de de valores, tá?

  
  

### **00:19:19**

  

**Aurelio Saraiva:** Eh, o acho que padrão saga acho que a gente pode trabalhar aí, tá? Mas o o que mais me preocupa nessa solução é onde que a gente vai armazenar eh a fonte da verdade da sincronização, sabe? Tipo, a gente vai manter low application service como fonte da verdade, sabe? Ele eh algum local tem que ter essa dupla verificação ali, né? Só que aí é quando eu tô fazendo lá o funding, fund elegilibit, né, que faz a seleção dos contratos, né, ele tem uma cópia das informações. Então, se tiver dessincronizados, né, eu posso colocar um contrato dentro do dentro do lote que não deveria fazer parte do lote porque eu não dei baixa ainda. Então, tem uma tem umas perninhas aí que precisa ser resolvida.

**Manoel Jose De Freitas Neto:** É, eu ia com o que você falou do temporal, eu era exato, eu vou só reagir ao que o que o Aurélio tava falando, que era exatamente essa minha questão. Eu acho que além disso de eu acho que esse mesmo cara que tem que ser da verdade tem que fazer a orquestração dessa pipeline, saca? Cadê L flow? Por isso que eu tava pensando de usar, de usar mesmo essa comunicação.

  
  

### **00:20:37**

  

**Manoel Jose De Freitas Neto:** Agora você tá certo, a gente não consegue. Eu, e eu na minha cabeça, o serviço se dá para fazer isso seria o file engending, na verdade, nem o f eligibility, porque a gente não tem muitos problemas ali com de de sincronismo com o pilandin. Ele ele é bem sincronizado com service. Ele já tem um um ele já funciona muito bem com e eu sei que eu entendo que o nome dele é horrível, né?

**Aurelio Saraiva:** Угуm.

**Manoel Jose De Freitas Neto:** Mas assim, daqui a pouco o Rodrigo volta lá. Mas o o Fendin, ele já é ele já escuta vários eventos de servicing, ele já é bem sincronizado com servicing, eh já tá, ele já orquestra algumas coisas já e o a gente já vai e ele já tem esse essa comunicação com esse projeto da assinatura automática.

**Aurelio Saraiva:** Угуm.

**Manoel Jose De Freitas Neto:** Então ele seria um tanto muito bom pra gente olhar de ele orquestrar as coisas, eh, e a gente mudar até essa fato de tipo, ah, tudo é feito via manual, sabe? Ah, o o a operação sobe um CSV, a operação manda um CSV para outro lugar e assim por diante, ó.

  
  

### **00:21:54**

  

**Aurelio Saraiva:** Eh, o file engineer era o que eu tinha imaginado pra gente fazer essa comunicação, tá? Eh, realmente com com IP, tudo mais, tá? Mas a eh ainda a a nesse processo, tá? A gente ainda vai ter o fund elegit, tá? Porque a operação, né, tipo de de fund precisa ainda selecionar os contratos, né? Eh, e eu acho que por mim continuaria igual, tá? O processo de gerar o arquivo Kinab, tá? independente da, se eu tô mandando VIPi, tá? Eh, eu mandaria pro pros dois, né? A única diferença é que eu colocaria uma opção na, por exemplo, na tela, né? Tipo enviar VIPI, tipo, ou sei lá, sincronizar, sei lá, enviar qualquer coisa do gênero. Por quê? Tá, isso permite com que pelo menos o time de fund, inicialmente, enquanto esse processo muda completamente, eh, baixar o arquivo, visualizar, querer fazer uma auditoria, querer fazer uma verificação, alguma coisa do gênero, né? E e eu não mexeria no processo que tem hoje atualmente, porque no final do dia, né, a sincronização do IPI é eu pegar aquele filein que acabou de ser criado, o file engine não, desculpa, aquele kinab, tá, que acabou de ser criado e kinab não,

  
  

### **00:23:07**

  

**Aurelio Saraiva:** o Excel, né, eh, nesse momento, né, e sincronizar ele VPI.

**Manoel Jose De Freitas Neto:** V.

**Aurelio Saraiva:** No final do dia eu tô sincronizando só o que tá o que tá nesse arquivo. Eu não tô nem me conectando com outro outro mecanismo, tá? E sobre eh orquestração, tá? Eh, eu entendo que a orquestração ela não precisa ser tão complexa, tá? O o que que eu eu por exemplo, se eu tô se eu tô lá no file no file elegib, tá selecionando, ah, me retorna aqui 1000 contratos para fazer para fazer sessão, eu só vou selecionar 1000 contratos que tão aptos, certo? Se eu tiver 1000 contratos lá que estão pendente de sincronização de estoque, eu nem vou incluir no arquivo. Que que ele vai acontecer? Não preciso de orquestração aqui no próximo lote que a pessoa que o time de fand fizer, né? Ele vai ser selecionado automaticamente assim que sincronizar, sabe? Então eu não preciso dessa desse ponto. A mesma coisa é o o a sincronização de estoque, tá?

  
  

### **00:24:11**

  

**Aurelio Saraiva:** A sincronização de estoque, né? Eu posso ter uma Macron ali, tá? Que a cada 30 minuto pega tudo que tá pendente, que não esteja em processo de movimentação de fundo e sincroniza, sabe? Se tiver bloqueado, beleza, ele vai deixar ali, mas no próximo acron daqui a 30 minutos, ele vai pegar. Então, assim, no final do dia, eu não preciso tantração aqui, tá? Eh, talvez o o ponto de atenção aqui pra gente pensar é a eh reestruturação apenas. Esse sim é um pouco mais complexo, porque eu preciso fazer referação e eu preciso dar, olha, ó, um sinal vermelho ali para ela. Ela só espera. Eh, eu não posso concluir a a operação ainda porque tem uma sincronização pendente, né? E se tiver sincronização pendente, né? Eh, a única coisa que eu posso fazer é esperar, sabe? É esperar, sei lá, entrar em contato se de algum problema, coisas assim, sabe? E aí sim, aí nesse cenário aí eu posso est o produto, quando eu receber essa sincronização, eu posso iniciar ele automaticamente novamente, né?

  
  

### **00:25:17**

  

**Aurelio Saraiva:** Mas eu acho que o único ponto de orquestração eu acho que tem só em nessa parte de reestruturação, tá?

**Elisa Basbaum De Souza Vieira:** Você tá mutada?

**Aurelio Saraiva:** Faz sentido.

**Elisa Basbaum De Souza Vieira:** Eu ia comentar disso, não levantar a mão. Vou furar aqui. Posso? É o ponto só de que a gente tem que ver como a gente controla isso aqui do nosso lado, sem impactar a operação da renegociação. Porque aí eu penso aqui, por exemplo, esse negócio de consignado, que eu acho que é o principal problema aqui, eh, banguelas consignado, que aí vem do nada um volume alto, em que a gente não pode ter um problema do tipo falar que a gente não vai reestruturar um contrato porque tem uma baixa pendente de estoque, apesar de que vai ser algo mais rápido, né? Então, pode ser que a gente não tenha esse problema operacional. Mas eu penso mais a gente tentar controlar do lado de plataforma e não na geração dessa reestruturação. Aí eu não sei se é possível, a gente vai ter que dançar porque senão a gente pacta muito a operação ali de a cobrança e etc, sabe?

  
  

### **00:26:19**

  

**Aurelio Saraiva:** É que eu aí que tem que analisar porque eu não sei eh eh se eu não me engano, eu acho que o processo de reestruturação ocorre depois que a pessoa assinou o contrato, né, em concessão. Não é uma pendência, acontece background, não é, Emanuel

**Manoel Jose De Freitas Neto:** acontece background,

**Aurelio Saraiva:** Moreira

**Elisa Basbaum De Souza Vieira:** Depende.

**Manoel Jose De Freitas Neto:** acontece depois que ela iniciou,

**Guilherme Moreira:** M.

**Manoel Jose De Freitas Neto:** assinou, mas ela é efetivada depois que ela fez o pagamento da primeira passada, parcela zero, né?

**Aurelio Saraiva:** da parcela zero, né?

**Manoel Jose De Freitas Neto:** ou

**Aurelio Saraiva:** E aí isso eh só depois disso aí a gente comunica o fundo, né?

**Manoel Jose De Freitas Neto:** isso

**Elisa Basbaum De Souza Vieira:** Não,

**Aurelio Saraiva:** É,

**Elisa Basbaum De Souza Vieira:** mas é só da reneg avançada.

**Aurelio Saraiva:** então então

**Elisa Basbaum De Souza Vieira:** Mas a gente tem outras remeges aí, por exemplo.

**Manoel Jose De Freitas Neto:** Eh,

**Elisa Basbaum De Souza Vieira:** Mas de banguela o cliente gente não assena nada. a gente renegocia e já aplica no dia seguinte,

**Manoel Jose De Freitas Neto:** é verdade, é verdade, verdade.

  
  

### **00:27:02**

  

**Aurelio Saraiva:** Não, mas aí, mas esse é,

**Elisa Basbaum De Souza Vieira:** eh,

**Aurelio Saraiva:** mas esse é automática e o cliente,

**Elisa Basbaum De Souza Vieira:** a gente que manda. Sim,

**Aurelio Saraiva:** o cliente,

**Elisa Basbaum De Souza Vieira:** mas é que

**Aurelio Saraiva:** o cliente não tá na fila esperando. Então,

**Guilherme Moreira:** Sim.

**Aurelio Saraiva:** mas aí nesse caso aí eu só vou startar o processo a hora que tá tudo sincronizado.

**Elisa Basbaum De Souza Vieira:** não

**Aurelio Saraiva:** Se eu não eh se não tiver sincorizado, eu rodo o processo para daqui uma hora ele vai concluir o processo normalmente.

**Elisa Basbaum De Souza Vieira:** é porque a conciliação vai ser rápida, né? Não vai, não é para demorar a conciliação dessa forma.

**Aurelio Saraiva:** Não

**Elisa Basbaum De Souza Vieira:** É, tá.

**Aurelio Saraiva:** deveria.

**Elisa Basbaum De Souza Vieira:** É que acho que eu tô pensando muito no meu sofrimento do kinab, que aí eles demoram para processar. Então, mas não, vamos pensar no processo certo. Realmente a gente manda o sistema na ordem certa,

**Aurelio Saraiva:** É assim, e as parcel e as parcelas as parcelas a gente pode eh sincronizar a cada 30 minutos,

  
  

### **00:27:39**

  

**Elisa Basbaum De Souza Vieira:** tá?

**Aurelio Saraiva:** mandar para lá. Posso mandar parcela a parcela. Eu posso, assim que eu recebo o boleto do Cobana, né, eu posso sincronizar automaticamente só aquele contrato pontualmente, né? Dá para ver várias estratégias, não precisa de Chrom também, tá? Pode ser em real time, inclusive, tá? Tipo, recebi baixa da parcela aqui no no Coban, já poderia

**Elisa Basbaum De Souza Vieira:** É, é que eu acho que eu ainda tô com muito sofrimento aqui das outras que a gente vive hoje,

**Aurelio Saraiva:** sincronizar.

**Elisa Basbaum De Souza Vieira:** que aí realmente vai ser muito mais mágico, aí vai funcionar melhor. Tá bom. O cérebro tem que aprender o novo fluxo.

**Rodrigo Silva De Carvalho:** Vocês estão conseguindo me ouvir aí?

**Elisa Basbaum De Souza Vieira:** Fala aí, Rodrigo.

**Rodrigo Silva De Carvalho:** Eu tô no 5G, não sei se tá bom, se tá ruim, enfim.

**Elisa Basbaum De Souza Vieira:** Dá para ver?

**Manoel Jose De Freitas Neto:** Vindo Yeah.

**Rodrigo Silva De Carvalho:** Eh, como fica o fluxo de cancelamento com esse processo todo? Porque aí eu tô entendendo que a gente começa a de fato cercar ali, não ter alterações enquanto a gente não tiver uma confirmação.

  
  

### **00:28:41**

  

**Rodrigo Silva De Carvalho:** Aí tu falando entidade cerc, né? Mas existe um fluxo de cancelamento que é inerente a isso. Eu entendo, a originação pode ter acontecido, pode ter acontecido uma primeira sessão pro fundo intermediário, depois pro fundo final, enfim, isso não existe necessariamente um padrão e nem um em dias, né, corretamente pode acontecer em um dia ou mais. E o cancelamento, o cliente tem 7 dias para que ele consiga solicitar. E isso já tá previsto lá com a canasta, inclusive tende, põe pro cancelamento, uma vez que o contrato já estiver lá. Isso é uma dor latente da operação hoje. Como que fica

**Aurelio Saraiva:** É que é que depende,

**Rodrigo Silva De Carvalho:** isso?

**Aurelio Saraiva:** né? Eh, cancelamento, eh, se o contrato foi cedido, tá? Se eu não me engano, tá, me corrigo, mas eh a gente deveria recomprar esse contrato porque ele já foi pago, já foi assim, a gente tem que recomprar, pertence a SCD novamente, né, ou alguma estrutura nossa e aí a gente dá baixa nele em outro momento, né? Mas se o contrário for cancelar ele.

**Rodrigo Silva De Carvalho:** Eh, pois é, inclusive esse fluxo de recompra ele tá sendo concluído agora, né, que era um processo completamente manual.

  
  

### **00:29:57**

  

**Rodrigo Silva De Carvalho:** Como a gente tá colocando a IDt para dentro, A gente já tá fechando isso aí como feature também paraa operação ter autonomia, mas uma vez que trouxe para dentro de casa, aí segue o fluxo normal do cancelamento, não há nenhuma intersecção com o fundo,

**Aurelio Saraiva:** Não.

**Rodrigo Silva De Carvalho:** certo?

**Manoel Jose De Freitas Neto:** Então, mas isso, mas isso é é uma das coisas importantes que ah, não, não tô depois que chega depois que chega aqui dentro de casa, teria cancelar aqui em service, sim, né? Só que a gente precisa fazer o cancelamento do estoque aqui dentro precisa fazer com que o serviço daqui que a gente for criar ou que seja fendin fato reaja ao cancelamento. Hoje já acontece isso para que a gente possa garantir que os estoques estejam sincronizados, sabe?

**Aurelio Saraiva:** Sim, mas é, mas é o ponto, né? Eh, eu acho que o o cancelamento ele não ocorre na canasta, né? A canasta a gente só recompraente, né? A gente recompra e depois a gente cancelar dentro de casa faz o que a gente tem que fazer.

**Guilherme Moreira:** Só dois comentários rápidos sobre reestruturação. Eu acho que desde que a gente tenha a gente tem o enfileramento ali das operações, né, essa história que a gente tá falando aí de ter essa fila de controle de sei lá, se tem que informar uma baixa, informar uma reneg, informar a sessão primeiro.

  
  

### **00:31:34**

  

**Guilherme Moreira:** O único cenário que eu acho que quebra a gente mesmo e que put na esteira da própria proposta de Reneg ali com o cliente já é travada, né? é se ele pagar uma parcela enquanto ela tá envolvida na RENG, então sei lá, ele mudou o contrato de 30 para 60 parcelas e no meio disso ele pagou a parcela um, mas a Reneg ela foi da reestruturação do plano com a parcela um, sabe? Porque se a gente baixar essa parcela, a gente invalida a proposta de Reneg aceitou. E se a gente fizer a Reneg, o pagamento que ele fez na parcela um, ele é inválido porque ele tá descasado com o valor e com o vencimento, etc. Do plano novo. Mas isso é um caso bem limite

**Manoel Jose De Freitas Neto:** Pô,

**Guilherme Moreira:** assim.

**Manoel Jose De Freitas Neto:** vou dar minha

**Aurelio Saraiva:** Mas esse problema que já existe hoje já, né?

**Guilherme Moreira:** Existe, existe porque receber a conciliação de um boleto, ele cancela a proposta de Reneg.

**Manoel Jose De Freitas Neto:** Pô, eu ia eu ia falar isso daí,

**Aurelio Saraiva:** Tá.

**Manoel Jose De Freitas Neto:** cara, que isso daí é um problema de conciliação. Quando se o se existe uma RENG ali em andamento e o cliente pagou o boleto, na real que a gente via era tornar esse boleto pro cliente, né?

  
  

### **00:32:48**

  

**Manoel Jose De Freitas Neto:** Não, não tem culpa de que ele pagou um boleto dele ordinário ali que seja por e enquanto a René tá ali.

**Elisa Basbaum De Souza Vieira:** A gente cancela Reneg.

**Guilherme Moreira:** M.

**Elisa Basbaum De Souza Vieira:** Ela não vai paraa frente. Aí a gente tem que pedir para ele fazer outra reneg hoje. Esse é o fluxo normal.

**Guilherme Moreira:** É,

**Elisa Basbaum De Souza Vieira:** hoje

**Guilherme Moreira:** se ela não foi

**Manoel Jose De Freitas Neto:** Eu acho,

**Guilherme Moreira:** aprovada

**Manoel Jose De Freitas Neto:** mas se ela foi aprovado,

**Elisa Basbaum De Souza Vieira:** é

**Manoel Jose De Freitas Neto:** o que que nós faz?

**Guilherme Moreira:** aí, put, eu tenho que confirmar no código, mas acho que o boleto ele fica stil e ele vai pra tela de conciliação lá. Aí vai lá pro time da Carla ver o que faz.

**Elisa Basbaum De Souza Vieira:** a gente devolve provavelmente.

**Guilherme Moreira:** Boa.

**Elisa Basbaum De Souza Vieira:** É,

**Guilherme Moreira:** Acho que

**Elisa Basbaum De Souza Vieira:** esse é um fluxo que hoje já dá bastante problema,

**Guilherme Moreira:** tem.

**Elisa Basbaum De Souza Vieira:** tá? Inclusive, gente, já tem vários problemas disso de boleto que, enfim, é pago depois, René cancelado, tem que aprovar, enfim, isso acontece.

  
  

### **00:33:40**

  

**Guilherme Moreira:** Tá, tem isso. E o segundo é uma pergunta, pensando principalmente na primeira sessão, né, naquela da BSP, se eu me lembro bem, existe ali, acho que na SCD, algum processo pra gente fazer o registro das parcelas na CERC, eh, no dia da sessão só, né, tem o curso de manutenção lá na CERC e tal, isso vai ser absorvido pela canastra, como que vai ficar?

**Elisa Basbaum De Souza Vieira:** Não, esse fluxo segue sendo nosso. Até falei com a Bia disso ontem que aí por mais que a Canastra fale que eles podem cancelar uma sessão, tipo, porque hoje a gente manda um lote, só cancela lote, né? Eles não cancelam tipo uma contrato desse lote. Aí agora com essa P a Canastra diz que vai poder fazer isso também. Só que aí o problema, a dor vira a CERC, porque na BSP, é BSP, banquinhas, sei lá qual que é o nome do sistema que faz isso, ele só sobe lote ou cancela lote da CERC, porque enfim, essa parte a gente manda pra CERC um lote inteiro com uma oferta inteira fechada inteira.

**Guilherme Moreira:** Ja.

**Elisa Basbaum De Souza Vieira:** Aí eu não sei, ou a gente vai ter como se mexer nesse serviço também para poder permitir que eles mandem contrato a contrato ou cancelar um contrato ou esse fluxo vai manter exatamente igual.

  
  

### **00:34:55**

  

**Elisa Basbaum De Souza Vieira:** A única diferença é que veio gerar um kinab vai gerar uma chamada de API desse conjunto todo.

**Guilherme Moreira:** Ah, porque imagino que esse registro é uma dependência pra gente poder fazer a chamada para PI da Canastra, né? Não

**Elisa Basbaum De Souza Vieira:** Não sei, talvez assim,

**Guilherme Moreira:** sei.

**Elisa Basbaum De Souza Vieira:** não sei se é uma dependência da própria PI ou se é uma parte dependo, que realmente para acender, vender lá tem que ter dado certo. Não acerto aí. É uma boa pergunta, Mar.

**Guilherme Moreira:** Quem sai mais aqui.

**Elisa Basbaum De Souza Vieira:** Ô Manu, você que sabe desse fluxo da CC, da coisa ali, tem algum motivo de ser esse lote de ser de uma vez e só poder cancelar de uma vez? É isso a história mesmo da oferta, mas ou tem mais algumas coisas técnicas envolvidas nisso? Por que que foi feito assim?

**Manoel Jose De Freitas Neto:** que lá usa a PI, a a PI V1 é V0 da na verdade não Tem V1 e V0. São end points diferentes ali. São end points que eu tô caindo para vocês ou tão me ouvindo? Não. Eh, por tecnicamente porque foi feito assim.

  
  

### **00:36:13**

  

**Manoel Jose De Freitas Neto:** Eh, eu acho que lá atrás teve essa discussão de de lotes e enfins de de tudo uma vez, mas a SER que ela possibilita eh você ter só você mandar um

**Elisa Basbaum De Souza Vieira:** Eu

**Manoel Jose De Freitas Neto:** lote de de parcelas e você cancelar parcela a parcela. AP C possibilitar isso.

**Elisa Basbaum De Souza Vieira:** acho que é uma coisa a gente pensar, porque se a PI da Canastra permite que a gente faça isso, qualquer erro que a gente tiver de contrato, a gente não impede a sessão inteira, a gente impede, tipo, lá, só tem que cancelar

**Aurelio Saraiva:** É isso, pelo que eu entendi,

**Elisa Basbaum De Souza Vieira:** M.

**Aurelio Saraiva:** tá? Isso não precisa se preocupar, tá Elisa? a nova no processo de canasta ali, por mais que eu tenha um lote, por exemplo, 1000 contratos no lote de sessão, tá? Eh, se dois contratos tiver problema, eh, não invalida o restante, o restante vai ser cedido, tá? Ele vai retornar erro dos dois inválidos que bloquearam, tá? Então, o problema que ocorre hoje do Kinab, tá, que eu mando lote e aí eu tenho uma divergência, eh, e aí eu cancelo o lote inteiro, né?

  
  

### **00:37:21**

  

**Aurelio Saraiva:** Eh, a promessa da canasta, tá? é que isso não deveria mais ocorrer,

**Elisa Basbaum De Souza Vieira:** É que na canastra sim, só que aí tem o ponto aqui na Certo?

**Aurelio Saraiva:** tá?

**Elisa Basbaum De Souza Vieira:** Que que a BSP que cadastra? A gente cadastra em lote. Então se a gente quiser cancelar algum lá na Canastra, aí eu estou falando da Canastra comprando, tá? Não da Canastra vendendo.

**Aurelio Saraiva:** Uhum.

**Elisa Basbaum De Souza Vieira:** Aí na Canastra comprando da gente. Se a gente quiser cancelar algum que a gente enviou para eles comprarem, aí a gente vai ter problema na BSP, porque aí a gente só vai conseguir cancelar o lote inteiro da CC.

**Aurelio Saraiva:** Ah, tá beleza.

**Elisa Basbaum De Souza Vieira:** É. Aí isso que talvez a gente tenha que fazer para para melhorar esse fluxo aí na venda probank, por exemplo.

**Aurelio Saraiva:** Entendi.

**Elisa Basbaum De Souza Vieira:** Aí eu já acho que fica bom assim, porque aí como é é deles mesmos que vão cadastrar, entendo que eles também vão cadastrar, cancelar um só, né? Que aí eles que vão estar na cer.

  
  

### **00:38:08**

  

**Elisa Basbaum De Souza Vieira:** Espero que eles tenham pensado nesse fluxo assim. Mas acho que a gente pode incluir isso também, Manu. Dá pra gente dar uma olhada.

**Manoel Jose De Freitas Neto:** Acho bom mesmo. Acho bom mesmo, porque até a sessão, tá? Até a sessão você consegue aceitar todo ou editar editar o ID da sessão. Editar a sessão. Você consegue, pô, você consegue fazer tudo ali na sessão. Você pode só liberar um contrato, cancelar um contrato, enfim, que o fluxo lá, primeiro você registra os contratos, depois você registra as cria as parcelas lá, né, de com o registro e depois você faz a sessão baseada nas parcelas. Aí você tem uma ID da sessão, só que até o fim até o fim do dia ali você pode fazer o que você quiser. Você pode cancelar, registrar e tudo e tudo

**Elisa Basbaum De Souza Vieira:** Então tem que só entender porque que a gente só cancela que a Bia me falou que era a questão da a oferta na

**Manoel Jose De Freitas Neto:** unitário.

**Elisa Basbaum De Souza Vieira:** CERC, ela era um valor fechado e aí se a gente cancelava um, esse valor muda.

  
  

### **00:39:21**

  

**Elisa Basbaum De Souza Vieira:** Mas eu não sei se é coisa antiga que eles já evoluíram e a gente tá lá no tempo dos do passado. Pode ser.

**Aurelio Saraiva:** Ah,

**Manoel Jose De Freitas Neto:** Pode ser também.

**Aurelio Saraiva:** posso possibilidade. Tem tanta tem tanta coisa que a gente continua fazendo,

**Elisa Basbaum De Souza Vieira:** Exato,

**Aurelio Saraiva:** achando que é assim, na verdade já

**Elisa Basbaum De Souza Vieira:** exato. Aí estamos fazendo um monte de trabalho dobrado,

**Aurelio Saraiva:** mudou.

**Elisa Basbaum De Souza Vieira:** ruim, porque a gente não evoluiu, sei lá, um API, pode ser uma possibilidade. Eh, e o contrato não pode dormir na CERC, porque senão a gente paga. Por isso que é muito importante, por isso que ela fica desesperada quando tem que cancelar uma sessão, porque tem que cancelar todo mundo.

**Manoel Jose De Freitas Neto:** que a gente usa PI de cédulas lá. Dá certo.

**Elisa Basbaum De Souza Vieira:** Mais dúvida, gente. As linhas acho que estão esgotando já também.

**Manoel Jose De Freitas Neto:** Você tem uma última dúvida? Você tem um desenho dessa solução, de da conversa com a canastra e tal, só pra gente dar uma olhada depois?

  
  

### **00:40:21**

  

**Aurelio Saraiva:** Cara, eu tenho tá na perdida num monte de mensagem do clube.

**Manoel Jose De Freitas Neto:** Não, manda para mim depois que eu passo para Aurélio, passo para Elí.

**Aurelio Saraiva:** Eu sei, eu vou passar, eu vou passar para você depois dos desenhos aí, tá? Eu vou passar também a IPI também da canasta também ali para vocês olharem.

**Manoel Jose De Freitas Neto:** Tranquilo.

**Aurelio Saraiva:** Ah, deixa eu ver acho que é isso, gente. Não sei se tem mais alguma coisa, mas assim, o ponto maior preocupação tá essa sincronização, tá? Essa camada, essa eh essa estrutura dupla verificação aí, tá? Eh, um ponto para isso funcionar, tá? é que a Canastra tá em conversa com a CERC para resolver um problema entre eles de sincronização, tá? Eh, e pra gente ter essa sincronização completa, digamos assim, confiável, né? A canasta tem que resolver esse ponto com a Serquant. Então assim, a gente pode escutar alguns eventos da canasta ali assim para sincronizar, mas eles não são fiéis ainda. Existe um problema da canasta com a CERC, tá?

  
  

### **00:41:31**

  

**Aurelio Saraiva:** que a CC tá querendo cobrar algumas coisas para resolver um problema que é deles. E o valor não é barato, é bem caro. Ja.

**Manoel Jose De Freitas Neto:** Tranquilo.

**Elisa Basbaum De Souza Vieira:** Tá. Então é para tudo ser resolvido. Vai,

**Guilherme Moreira:** A última,

**Elisa Basbaum De Souza Vieira:** fal,

**Guilherme Moreira:** a última. Pronto. Eh, a gente tá falando dessa dependência técnica aí de putz modelar a ordem das comunicações também, etc. Mas pra gente conseguir fazer esse s com a canastra, essa conciliação de estoques também, isso passa por a gente fazer, por exemplo, o ajuste do IPCA lá.

**Aurelio Saraiva:** Ah, verdade. Bom, bom ponto. Isso aí também tem a calculadora pra gente regularizar do IPCA, tá? Tá.

**Guilherme Moreira:** Entendeu?

**Aurelio Saraiva:** Tem assim, tem esse aí e tem uma outra mudança que eh ela é um pouco menor, tá, dentro do ecossistema, que é eh não deveria ser um impacto tão grande, né? Que é registrar o motivo de que a baixa de uma parcela ela foi divergente do valor acordado, tá?

  
  

### **00:42:47**

  

**Aurelio Saraiva:** Esse é outro ponto que precisa ocorrer. Mas eu, pelo que eu entendi, isso já tava no backlog de vocês, né, que era ter uma algum tipo de motivo ali, né? Esse essa parcela foi paga um volume menor porque foi uma renegociação com desconto. Essa parcela não pode ser ter sido eh sei lá, por qualquer motivo, né? E tava dando divergência nos valores ali que eles precisavam saber o motivo, tá?

**Guilherme Moreira:** Entendi.

**Aurelio Saraiva:** Então, se eu não me engano, acho que esse era outro item que era essencial também, tá? Pelo que a Éca

**Elisa Basbaum De Souza Vieira:** Eh,

**Aurelio Saraiva:** comentou.

**Elisa Basbaum De Souza Vieira:** ontem eu conversei com a Bia, ainda não conversei com a Carla, que é de conciliação de parcela e depois com a Jéssica de reestruturações para entender todos os arranjos que eles fazem para Canastra entender as coisas.

**Aurelio Saraiva:** Угуm.

**Elisa Basbaum De Souza Vieira:** Eu acho que a dor maior é nisso que você falou que é a parte do que na há de prestação de contas, que eu acho que eles mexem bastante no que o sistema próprio faz, que aí eu acho que é esses pontos mesmo, porque na sessão a gente manda certinho, eles não reclamam, a gente não tem nenhum problema.

  
  

### **00:43:51**

  

**Elisa Basbaum De Souza Vieira:** Na Reneg a gente tem que validar, mas acho que prestação de contas é o grande buraco, que aí eu acho que é tudo isso. Eu vou puxar a Carla Moreira e aí eu entendo melhor quais são esses pontos, mas eu acho que é aquilo que a gente já que o Margulho já falou várias vezes dos problemas que a gente tem com eles de mandar que faltando coisas, sabe? Mas PCA eu não sabia não. PCA é novo para mim que dava problema nesse

**Guilherme Moreira:** É a mesma história do Bank,

**Aurelio Saraiva:** É, tem um cálculo,

**Elisa Basbaum De Souza Vieira:** ponto.

**Aurelio Saraiva:** tem um cálculo diferente.

**Guilherme Moreira:** né?

**Elisa Basbaum De Souza Vieira:** É, mas eu não sabia que é problema para eles.

**Aurelio Saraiva:** Eu

**Elisa Basbaum De Souza Vieira:** Isso é novidade.

**Manoel Jose De Freitas Neto:** também não.

**Elisa Basbaum De Souza Vieira:** Mas aí hoje a gente tá arrumando. Será?

**Guilherme Moreira:** M.

**Elisa Basbaum De Souza Vieira:** Tem algum time arrumando isso?

**Aurelio Saraiva:** não sei como é que é feito hoje. Eh, não sei se ocorre em todos os fundos, tá? Eu sei alguns, não sei, mas parece que tem uma divergência.

  
  

### **00:44:47**

  

**Elisa Basbaum De Souza Vieira:** É que tá, é que aquela história, né, que a gente calcula diferente do mercado e aí a gente tem um dia mais, um dia menos, alguma coisa assim, não é? Yeah. É isso.

**Manoel Jose De Freitas Neto:** Mercado calcula 30, a gente calcula 31.

**Elisa Basbaum De Souza Vieira:** Tá,

**Manoel Jose De Freitas Neto:** Depois faz o traz para

**Guilherme Moreira:** He.

**Manoel Jose De Freitas Neto:** cá.

**Elisa Basbaum De Souza Vieira:** tá. Tá bom.

**Rodrigo Silva De Carvalho:** E hoje é claro, Elisa, os problemas que a gente vai resolver indo paraa API, a gente depende da canastra fornecer essa informação ou a gente consegue levantar? Porque existe aquela discussão,

**Elisa Basbaum De Souza Vieira:** Oh.

**Rodrigo Silva De Carvalho:** né,

**Elisa Basbaum De Souza Vieira:** Yeah.

**Rodrigo Silva De Carvalho:** que a gente levantou na última conversa, seria a última etapa seria ir paraa API, resolvendo os problemas dentro de casa primeiro. Porém, a gente minimamente identificou ganhos já migrando paraa API, já escalando algumas coisas e resolvendo algumas inconsistências que existiam. Mas indo paraa API, o que que a gente resolve paraa operação Creditas?

**Elisa Basbaum De Souza Vieira:** tudo assim, se funcionar da forma que a gente tá falando aqui, desse jeito redondo, de que as coisas vão ser coordenadas em ordem, vão processar, porque o sistema vai est controlando a ordem e a gente vai mandar uma informação condizente com o canasta aceitando, a gente resolve todos os problemas das pessoas que existem nesses times para lidar com canastra, tá?

  
  

### **00:46:20**

  

**Elisa Basbaum De Souza Vieira:** Tipo, porque grande parte do trabalho deles é consertar erro que um outro arquivo gerou, por isso que t coisa não foi. Então, de baixa que gerou um problema que não deu uma reestruturação e aí, enfim, eh, ia ser o cenário melhor de todos os mundos se funcionar dessa forma. É o

**Rodrigo Silva De Carvalho:** Entendi. É, seria importante a gente materializar, né, o que vai ser resolvido,

**Elisa Basbaum De Souza Vieira:** sonho.

**Rodrigo Silva De Carvalho:** até para justificar a gente começar por essa etapa. Acho que ajudaria. E teria algum trabalho de do passivo ser tratado aqui?

**Elisa Basbaum De Souza Vieira:** Passivo. Você diz o quê?

**Rodrigo Silva De Carvalho:** do que já foi cedido para

**Elisa Basbaum De Souza Vieira:** Que sentido? Ah, essa parte não sei. Mas sobre a primeira resposta,

**Rodrigo Silva De Carvalho:** canastro.

**Elisa Basbaum De Souza Vieira:** eh, eu acho que eu vou ter muitas respostas quando eu puxar. o time ele de prestação de contas, que eu acho que é onde tá o maior problema de canastro atualmente desse lado de processamento.

**Rodrigo Silva De Carvalho:** Uhum.

  
  

### **00:47:14**

  

**Elisa Basbaum De Souza Vieira:** Aí eu vou puxar a Carla, daí eu entendo melhor e a gente já consegue ver bastante ganho também ali consertando esses pontos que eu acho que são os primeiros que a gente vai ter que consertar para conseguir migrar para uma PI. E o segundo ponto,

**Aurelio Saraiva:** Tá,

**Elisa Basbaum De Souza Vieira:** eu não sei.

**Aurelio Saraiva:** tá. É assim, sobre o passivo, tá? Eh, passivo entre quinab e pia não existe, tá? A canasta vai fazer a migração do tombamento ali,

**Elisa Basbaum De Souza Vieira:** Что?

**Aurelio Saraiva:** tá? Um ponto importante é que o tombamento do fundo, uma vez feito, ele é permanente, tá? Não existe meio termo. A metade eu vou fazer via kinab e metade eu vou fazer via PIB, tá? Eu tombo fundo, eu tombo o fundo inteiro para no VPI e o tudo a partir dali é VIPI, tá? Eh, então O isso tava na estratégia de a gente migrar um fundo de baixo risco inicialmente para validar tudo, né? Eh, antes de migrar outros fundos mais críticos, tá?

  
  

### **00:48:10**

  

**Aurelio Saraiva:** Eh, eu ia comentar outra coisa, acabei esquecendo. Eh, esqueci que que a gente falou mesmo aí agora tava

**Elisa Basbaum De Souza Vieira:** de ganhos.

**Aurelio Saraiva:** falando do

**Manoel Jose De Freitas Neto:** EPC.

**Elisa Basbaum De Souza Vieira:** Ah, PCA.

**Aurelio Saraiva:** hã Ah,

**Elisa Basbaum De Souza Vieira:** Depois ganhos.

**Rodrigo Silva De Carvalho:** É PCA ganhos com a migração para feia e o passivo.

**Aurelio Saraiva:** tá. Dos gan Ah, os ganhos de migração IPI, tá? Eh, eu assim, eu não esperaria a gente resolver um monte de problema para migrar para IPI, tá? Eh, nem que seja pegar pegar um fundo de baixo risco, migrar para IPA e eu aprender sobre o processo, tá? A gente tem muita coisa para fazer aí nesse nesse ponto. E assim, já é o caminho já, tá? Agora, o não vale a pena às vezes a gente focar em tentar resolver um monte de problema agora para depois migrar PPI para depois descobrir que aquilo que eu resolvi eh só funcionava por causa que tava no modelo offline, tá? Às vezes no processo resolvia no processo de IPA.

  
  

### **00:49:16**

  

**Aurelio Saraiva:** Então vale a gente analisar o que que a gente quer resolver antes de IPI, né? Eh, e se for extremamente crítico pro negócio, OK, mas não megraria para IPI o quanto antes,

**Elisa Basbaum De Souza Vieira:** É,

**Aurelio Saraiva:** tá?

**Elisa Basbaum De Souza Vieira:** na minha visão é só a gente, desculpa,

**Rodrigo Silva De Carvalho:** Inclusive esse handshake todo que a gente falou, né?

**Elisa Basbaum De Souza Vieira:** Род.

**Rodrigo Silva De Carvalho:** Ele não precisa ser a primeira entrega necessariamente. É claro que é seria extremamente importante a gente conseguir fazer todas essas garantias, mas o fato de migrar o fluxo de sessão paraa API já começa a resolver os problemas que a gente tem com Kinab hoje, certo?

**Elisa Basbaum De Souza Vieira:** É que o problema é que não é só o fluxo de sessão. A gente vai ter que migrar sessão, reestruturação e processão de contas. toda a comunicação para esses contratos do fundo vai ter que trocar aí que eu acho que a gente tem que tomar cuidado porque sessão eu validei com a Bia ontem,

**Rodrigo Silva De Carvalho:** Sim.

**Elisa Basbaum De Souza Vieira:** eles não mexem nada, então tipo a gente manda o Knab, eles não alteram esse Knab de forma nenhuma. Então o que a gente manda já recebe lá se a API for exatamente um reflexo do KNAB funcionaria.

  
  

### **00:50:19**

  

**Elisa Basbaum De Souza Vieira:** Aí eu tenho que validar com as outros dois times.

**Rodrigo Silva De Carvalho:** Uhum.

**Elisa Basbaum De Souza Vieira:** Aí o da Carla que eu acho que é o problema que é da prção de contas que meu feeling é eles mexem bastante nesse kinab. Se eles mexem nesse nicknab, a gente precisa descobrir o que que eles estão fazendo e se é uma coisa que é uma coisa que vai ser resolvida com a PI ou se a gente vai ter que mudar a forma que a gente manda para ser aceita, porque senão a gente vai aí a gente não vai conseguir comunicar com o fundo, sabe? que eles não vão conseguir arrumar na API na mão. Aí eu acho que validando isso a gente consegue porque na minha cabeça é isso, tem que ficar pela PI, a gente migra lá, vê que que a canasta se assurda sozinha também, depois a gente organiza esse fluxo.

**Rodrigo Silva De Carvalho:** É bom validar, mas muito provavelmente esses ajustes do Kinabem ser por limitações do lado da canastra, né? Divergência de cálculo, que foi o que a gente vem falando aqui já. Enfim, aí é é inferir, né? Mas é, não sei,

**Elisa Basbaum De Souza Vieira:** É,

  
  

### **00:51:18**

  

**Rodrigo Silva De Carvalho:** precisa entender o que que ela ajusta.

**Elisa Basbaum De Souza Vieira:** é que eu vou dar um exemplo que é dopank que para mim acontece. A gente agora tá arrumando o kinab de baixa parcial que a gente tava mandando até hoje errado e

**Rodrigo Silva De Carvalho:** Угу.

**Elisa Basbaum De Souza Vieira:** a operação rodava um script em cima desse knab para o endank aceitar. Aí eu não sei o quanto eles não fazem isso para coisa canadastra. É isso que eu vou tentar descobrir porque às vezes são detalhes, tá? É tipo, é coisinha ali, uma vírgula, um negocinho que eles mandam pr certos que não específicos que a gente vai ter que consertar aqui.

**Rodrigo Silva De Carvalho:** Eh,

**Elisa Basbaum De Souza Vieira:** É por isso que o buraco tá ali na prestação de contas. é meu feeling. Mas aí eu vou chamar a Carla, eu vou entender com ela, com o time dela, e aí eu tenho essa resposta para pra gente organizar

**Rodrigo Silva De Carvalho:** Boa.

**Elisa Basbaum De Souza Vieira:** melhor.

**Rodrigo Silva De Carvalho:** No.

**Elisa Basbaum De Souza Vieira:** Aí então, Aurélio, não sei se já mandou, mas você vai mandar as documentações, né?

  
  

### **00:52:17**

  

**Elisa Basbaum De Souza Vieira:** Aí a gente começa,

**Aurelio Saraiva:** Não mandei ainda não.

**Elisa Basbaum De Souza Vieira:** tá? Aí a gente começa aqui do nosso lado a adentrar cada vez

**Aurelio Saraiva:** Tá,

**Elisa Basbaum De Souza Vieira:** mais, começa identificar por onde a gente pode começar. A gente pode ir também trocando,

**Aurelio Saraiva:** tá bom. Não, a gente vai fazendo uma recorrente aí se for preciso aí também.

**Elisa Basbaum De Souza Vieira:** tá? Acho que a Lu marcou uma sexta, se eu não me engano. Não sei se você tá nela. Ah, você tá. Então na sexta a gente pode passar também já se a gente avançar.

**Aurelio Saraiva:** Ah, tá sim. Eh, tô

**Elisa Basbaum De Souza Vieira:** Boa.

**Aurelio Saraiva:** lá.

**Elisa Basbaum De Souza Vieira:** Mais alguma coisa, gente, nos últimos 8 minutos que temos? Acho que abriu bastante a cabeça aqui. Que faremos? Então, fechado. 8 minutos mais cedo.

**Aurelio Saraiva:** Á.

**Elisa Basbaum De Souza Vieira:** Então,

**Aurelio Saraiva:** Valeu, gente.

**Rodrigo Silva De Carvalho:** Beleza.

**Elisa Basbaum De Souza Vieira:** muito obrigada,

**Rodrigo Silva De Carvalho:** Valeu pessoal,

**Elisa Basbaum De Souza Vieira:** gente.

**Rodrigo Silva De Carvalho:** até mais. M.

**Guilherme Moreira:** Valeu,

  
  

### **A transcrição foi encerrada após 00:53:16**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr