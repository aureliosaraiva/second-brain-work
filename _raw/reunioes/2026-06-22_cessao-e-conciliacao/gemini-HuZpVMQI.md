# ð Observações  

 jun. 22, 2026

## Cessão e Conciliação 

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Guilherme Moreira](mailto:guilherme.moreira@creditas.com.br) [Laecio Sousa Barboza](mailto:laecio.barboza@creditas.com)

Anexos [Cessão e Conciliação ](https://calendar.google.com/calendar/event?eid=NmVrY2Q0M2EwamtuM2ZiNzIwbjdxc2d2NW4gYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?usp=drive_web&tab=t.5sirhhi8shfe) 

  
  

### Resumo

A reunião tratou da automatização de cessão de fundos via Interface de Programação de Aplicações e escopo.  
  
**Transição para automação via API**  
A migração da Comissão Nacional de Automação Bancária para Interface de Programação de Aplicações visa otimizar processos de cessão. A arquitetura atual utiliza diversos serviços para gerenciar elegibilidade e reestruturações contratuais.  
  
**Desafios operacionais e padronização**  
Falhas na identificação de renda e métodos de pagamento limitados impedem a automação plena. A decisão tomada foi restringir a automação inicial exclusivamente aos fundos administrados pela Canastra.  
  
**Melhorias nos processos de conciliação**  
A futura implementação de webhooks e a obrigatoriedade de justificativas para baixas eliminarão o processamento manual. Esse fluxo permitirá a sincronização dinâmica com entidades externas e maior precisão nos dados.

  
  

### Próximas etapas

  - \[Aurelio Saraiva\] Desenhar Fluxo: Desenhar o fluxo da nova arquitetura de sessao e conciliacao, integrando a comunicacao via API com a Canastra e o webhook da CERC. Garantir que o desenho contemple a sincronizacao de eventos para evitar divergencias de dados.
  - \[Guilherme Moreira\] Atualizar Fluxos: Atualizar os diagramas de fluxo de sessao existentes e envia-los para o Aurelio. Confirmar se o desenho atual reflete os processos de funding.
  - \[Aurelio Saraiva\] Apresentar Integracao: Apresentar o desenho de alto nivel da integracao para a Canastra e para o Sergio na reuniao de sexta-feira. Buscar capacity e priorizacao para os itens mapeados.

  
  

### Detalhes

  - **Introdução e objetivo da automatização**: Aurelio Saraiva iniciou a reunião com Manoel Jose De Freitas Neto e Guilherme Moreira para discutir a automatização dos processos de cessão e conciliação de fundos com a administradora Canastra ([00:02:57](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.l954t2aavwxr)). O objetivo central é substituir o uso atual de arquivos da Comissão Nacional de Automação Bancária (CNAB) por integrações via Interface de Programação de Aplicações (API), permitindo, por exemplo, a sincronização de dados a cada meia hora ([00:03:53](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.pii5447t6ea3)).
  - **Arquitetura dos serviços envolvidos**: Manoel Jose De Freitas Neto esclareceu que a comunicação com a Canastra reside no serviço File Engine, enquanto o Fund Eligibility é responsável pelas regras de elegibilidade dos contratos ([00:06:27](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.4si2qmrlhwe3)). Outros componentes, como o Loan Service e o Loan Restructuring, atuam como suporte para garantir que todas as etapas, desde a geração de parcelas até as reestruturações, estejam devidamente registradas para o processo de cessão ([00:07:38](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.dm29vnk3s1xm)).
  - **Integrações atuais e orquestração**: Guilherme Moreira e Manoel Jose De Freitas Neto explicaram que o File Engine atua como o orquestrador dos fundos, embora o nome do serviço possa gerar confusão. Atualmente, a maioria das integrações depende do processamento de arquivos CNAB via armazenamento S3, com exceção da integração via API com a Sicoval para renegociações ([00:09:10](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.hefnsikasptd)).
  - **Complexidades e dependências externas**: Aurelio Saraiva e Guilherme Moreira discutiram que a automação total da cessão é dificultada por dependências externas, como a IDT e a CERC, além da gestão manual de Certificados de Cédula de Crédito Bancário (CCB) endossados. Guilherme Moreira destacou que apenas uma fração do processo está automatizada no momento ([00:10:50](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.udnhycwnnx4b)).
  - **Parceria com a CERC e webhooks**: Aurelio Saraiva mencionou uma parceria em desenvolvimento entre a Canastra e a CERC que permitirá o recebimento de webhooks para confirmar registros e baixas de cessões e conciliações. Essa funcionalidade servirá como uma segunda camada de filtragem, impedindo que lotes de cessão sejam gerados com contratos que possuam divergências ou que não tenham sido processados corretamente ([00:12:30](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.p6q0vzlfnn1l)).
  - **Limitações nos métodos de pagamento**: Manoel Jose De Freitas Neto pontuou que os fundos aceitam apenas Transferência Eletrônica Disponível (TED), o que limita a janela de operação e impede a automação flexível, como o uso de pagamentos via PIX. Além disso, a falta de identificação automática da assinatura de endosso pelo fundo na CERC causa atrasos operacionais constantes ([00:14:55](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.u9vpbye7fg8d)).
  - **Problemas na verificação de dados de renda**: Guilherme Moreira explicou que existe uma lacuna de informações entre a esteira de originação e o pós-originação, pois o sistema não identifica qual critério de renda (confirmada, informada ou presumida) foi utilizado na formalização do contrato. Essa falta de padronização impede que o sistema calcule com precisão o comprometimento de renda (CR) para os fundos, gerando divergências e possíveis rejeições de contratos ([00:17:13](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.79zrtllgqgv0)).
  - **Uso da identificação da LAP como padrão**: Aurelio Saraiva sugeriu que o ID da Solicitação de Empréstimo (LAP) seja adotado como identificador único no processo de onboarding. A proposta visa evitar a manipulação de dados durante a estruturação, garantindo que o sistema utilize as informações exatas que foram aprovadas e assinadas pelo cliente ([00:19:34](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.38k3cgb1cbm8)).
  - **Escopo da integração com a Canastra**: Aurelio Saraiva esclareceu que a automatização via API focará, inicialmente, apenas nos fundos administrados pela Canastra ([00:20:27](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.j9dxczt9mahp)). Mesmo com o processo automatizado, os participantes concordaram que o fluxo deve respeitar as janelas financeiras vigentes para as operações de TED ([00:21:23](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.4kohrnonjs13)).
  - **Alinhamento da calculadora e justificativas de baixa**: Aurelio Saraiva destacou a necessidade de revisar a calculadora interna para alinhar os resultados com as exigências dos fundos e evitar divergências de valores. Além disso, foi proposta a obrigatoriedade de inserir justificativas no sistema para qualquer baixa parcial ou divergência em parcelas, evitando que o fundo rejeite lotes inteiros de cessão por falta de clareza nos motivos das alterações ([00:22:21](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.vake0z71iih0)).
  - **Tratamento de cancelamentos e casos de borda**: Manoel Jose De Freitas Neto ressaltou problemas com contratos cancelados que não são rastreados adequadamente na esteira, impactando o processo de cessão ([00:23:32](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.3gvxtuov2k6q)). Embora sejam casos isolados, essas inconsistências precisam ser endereçadas para evitar erros no fluxo ([00:24:34](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.4ivh2my1kzvz)).
  - **Estimativa de esforço para implementação**: Aurelio Saraiva, Guilherme Moreira e Manoel Jose De Freitas Neto estimaram que o desenvolvimento necessário para integrar a API da Canastra e implementar a sincronização via webhooks levaria entre um mês e meio a dois meses de trabalho ([00:25:25](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.p5djd1tba20s)).
  - **Automação do processo de conciliação**: O grupo discutiu que, atualmente, a conciliação é um processo manual baseado em e-mails e planilhas ([00:28:29](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.36fut6nl1zu6)). A meta é automatizar esse fluxo, permitindo que a baixa das parcelas ocorra dinamicamente conforme a confirmação de recebimento ou a sincronização com a CERC, eliminando o trabalho manual dos analistas ([00:27:28](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.jw6bpu4esyfn)).
  - **Próximos passos e preparação para reunião**: Manoel Jose De Freitas Neto sugeriu consultar Natália Simões ou Renata Freitas sobre o processo atual de automação ([00:30:26](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.uhfxocs2l35f)). Guilherme Moreira se comprometeu a revisar e atualizar os desenhos dos fluxos atuais para que Aurelio Saraiva possa apresentar o plano na reunião com a Canastra e o responsável Sérgio na sexta-feira, com o objetivo de obter priorização e suporte para a implementação ([00:32:31](https://docs.google.com/document/d/1VaQWdguPj9GE9lHjElOmYY7HB2GJuWz3KcnHuZpVMQI/edit?ouid=108913238464406425154#heading=h.o2ho6wcylx6y)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=SC0PkIuBQrPBDu6AMwPBDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 22, 2026

## Cessão e Conciliação  - Transcrição

### 00:02:57

  

**Manoel Jose De Freitas Neto:** E aí, velho?

**Aurelio Saraiva:** E aí, Manuel? Bom

**Manoel Jose De Freitas Neto:** Bom dia,

**Aurelio Saraiva:** dia.

**Manoel Jose De Freitas Neto:** pô. Você quer esperar um pouquinho? Perfect.

**Guilherme Moreira:** Opa.

**Aurelio Saraiva:** E aí,

**Guilherme Moreira:** E aí,

**Aurelio Saraiva:** Moreira?

**Guilherme Moreira:** bom

**Aurelio Saraiva:** Bom, Manuel tava aqui,

**Guilherme Moreira:** dia,

**Aurelio Saraiva:** aí de repente morreu. E aí, Manuel?

**Manoel Jose De Freitas Neto:** Agora botei.

**Aurelio Saraiva:** apertou botar

**Manoel Jose De Freitas Neto:** Foi mal. Mexi aqui no

**Aurelio Saraiva:** errado.

**Manoel Jose De Freitas Neto:** cabo.

**Guilherme Moreira:** pior que eu abri algum cabo aqui também, velho. M não funciona, mas tá com o barco aí. Acho que falta ainda, né? Ola que tá no

**Aurelio Saraiva:** Deixa eu ver.

**Manoel Jose De Freitas Neto:** É, mas é,

**Aurelio Saraiva:** Acho que é sim.

**Guilherme Moreira:** também.

**Manoel Jose De Freitas Neto:** a gente pode começar, velho. Eu é, eu trouxe você.

  
  

### 00:03:53

  

**Aurelio Saraiva:** Não pode ser.

**Manoel Jose De Freitas Neto:** É que é mais, pelo que eu entendi, você quer ver como é que funciona a sessão. Eu porque assim,

**Aurelio Saraiva:** É,

**Manoel Jose De Freitas Neto:** eu

**Aurelio Saraiva:** na verdade eu eu sei como funciona ali, né? Eh,

**Manoel Jose De Freitas Neto:** vou

**Aurelio Saraiva:** sei como funciona, mas a minha dúvida é que deixa eu dar um passo atrás, tá? Eh, eu tô fazendo algumas reuniões com a Canastra,

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** tá? Eh, que é uma das nossas administradoras de vários fundos aí. E, e a gente tem conversado muito sobre o processo de automatizar o a sessão e a conciliação, tá? Ou seja, para não precisar dos arquivos quinabis, tá? Tudo via API. Eh, pelo que eu olhei na nas IPI deles, assim, cara, tá tudo certo. A gente poderia estar utilizando, tá? Eh, poderia estar fazendo, por exemplo, sessão automática a cada meia hora, se eu quiser, sabe? E conciliação também automática também, cara.

  
  

### 00:04:47

  

**Aurelio Saraiva:** A cada meia hora eu pego tudo que conciliou na última meia hora e sincronizo isso com com a com a canasta também, né? Que aí fazer reportes pros fundos e tudo mais,

**Manoel Jose De Freitas Neto:** M.

**Aurelio Saraiva:** né? Eh, aí, tipo, o que eu tenho dúvida é se eh por onde que isso aí realmente funcionaria, né? Porque assim, eu vi que a gente tem du a gente tem a aplicação ali, a gente tem long, né? A gente tem que tem informação de sessão, né? De qual credor, né? Tem a o fand elegilb e tem o o o fali,

**Manoel Jose De Freitas Neto:** Finho.

**Aurelio Saraiva:** tá? Mas pelo que eu entendi, talvez o faliente não entre nesse caso aqui, né? Mas a a minha principal dúvida é ser assim, cara, onde que realmente habita, né, as informações de exceção de fator, né? Eh, iso realmente fique long eh tem que passar pro fund elegibility e falhind. Cara, como é que poderia funcionar um processo desse aí, né, para eu entendo que talvez o LG Libit tenha que ter, porque tem que selecionar ainda os contratos, né, os lotes, né, para gerar e simplesmente nem que seja clicar um botão, né, inicialmente e sincronizar VIPI, né, mas eh queria entender mais essa essa parte assim, né?

  
  

### 00:06:27

  

**Manoel Jose De Freitas Neto:** É, bom que eu trouxe o Moreira, então, porque ele vai ser muito certeiro nisso, que ele vai saber muito mais do que eu.

**Aurelio Saraiva:** Угуm.

**Manoel Jose De Freitas Neto:** O Laess vai, eu acho que vai hoje. Eu acho que o La sabe mais do que o Moreira, inclusive, mas eu acho que dá certo. O, na minha eh, é aquele negócio, o E aí, Moreira, você me corrige, se eu tiver enganado, tá? Toda a comunicação com canastra tá dentro do file engine. Toda, aliás, toda a comunicação de sessão tá dentro do file engin. E é como você falou mesmo, o fone de eligibility ele serve exatamente para pegar os contratos. Tanto que os dois eles acabam fazendo eh na minha visão eles acabam tendo uma responsabilidade meio que compartilhada ali, que na minha visão acho que nem precisava. Eh, porque o Fendin ele fica o registro de todas as sessões, mas e o f eligibility fica o registro de todas as regras dos fundos.

**Aurelio Saraiva:** Угуm.

**Manoel Jose De Freitas Neto:** Tanto que o de eligibility ele ele ele tinha várias regras ali codificadas que causava diversos problemas pra gente que a gente tá exportando isso para um para para umb.

  
  

### 00:07:38

  

**Manoel Jose De Freitas Neto:** Eh, os dois serviços, eles escutam basicamente os mesmos eventos que a gente que que são emitidos. E aí você tem Len Luan Service,

**Aurelio Saraiva:** Угу.

**Manoel Jose De Freitas Neto:** na verdade o que que acontece ali? O Lowan, ele é a porta de entrada para Finops. Tudo bem? Só que low ainda tem aquele problema de não gerar parcelas, de não de não gerenciar as parcelas do contrato. Então a gente precisa que o que low exista para para justamente fazer a verificação de que entrou um contrato aqui dentro,

**Aurelio Saraiva:** Угуm.

**Manoel Jose De Freitas Neto:** mas a gente também precisa de um de servicing para identificar que um contrato foi gerado, foi gerado as parcelas. E a gente também precisa do Larestructuring. Aí vai ser o programa lá de ANR, porque a gente precisa identificar quais são as as reestruturações que a gente tem. E aí, nesse sentido, tudo fica registrado dentro do Fengine. Tudo que aconteceu de sessão fica registrado lá. Eh, eu esqueci aqui. E aí, Moreira, por favor, me me complementa se é dentro se é no file end ou se é no fund eligibility, que é a comunicação com a a o que o Jack F securities ou que agora vai ser a a idt?

  
  

### 00:09:10

  

**Manoel Jose De Freitas Neto:** É no file engin, né?

**Guilherme Moreira:** Isso tudo no Fire Engine. A interface com os fundos no geral é o Fire Engine,

**Aurelio Saraiva:** Mas é o Fer tem eh tem chamada de não,

**Guilherme Moreira:** né?

**Manoel Jose De Freitas Neto:** Isso não,

**Aurelio Saraiva:** hoje tá só gerando kinab.

**Manoel Jose De Freitas Neto:** não. O eh isso é isso causa uma confusão também o pelo nome hoje a gente tem outro serviço que é o Kinab. Ele é ele é explicitamente para gerarinada. Todo mundo pode chamar ele. O file ending. Ele não sei porque que ele tem esse nome hoje, mas ele hoje é o serviço orquestrador dos fundos mesmo. De fato. Ele chama o Knab Engine para gerar KNAB, para fazer a

**Aurelio Saraiva:** Tá,

**Manoel Jose De Freitas Neto:** geração.

**Aurelio Saraiva:** mas o o que que a gente tem de integração então com a canasta dentro do falte?

**Manoel Jose De Freitas Neto:** Aí eu vou te pedir, Moreira para para falar para mim.

**Guilherme Moreira:** H, com a canasta em específica, eu acho que só uma integração, sei lá, vias, se eu não me engano, a gente faz o upload e download dos arquivos kinab e aí a sincronização acontece

  
  

### 00:10:06

  

**Manoel Jose De Freitas Neto:** Ah, tá do F3

**Guilherme Moreira:** VS3, mas VP

**Aurelio Saraiva:** Ah, tá. Então,

**Manoel Jose De Freitas Neto:** ali.

**Aurelio Saraiva:** na verdade, tá para a integração é é assim,

**Guilherme Moreira:** não.

**Aurelio Saraiva:** eh, eu só automatizei o trabalho do do arquivo,

**Guilherme Moreira:** Sim.

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** né?

**Guilherme Moreira:** único caso que a gente tem a PI é da Icoval,

**Manoel Jose De Freitas Neto:** Pera aí.

**Guilherme Moreira:** né,

**Manoel Jose De Freitas Neto:** É

**Guilherme Moreira:** que a gente fez esse

**Aurelio Saraiva:** Tá,

**Guilherme Moreira:** ano.

**Aurelio Saraiva:** Dicoval tem,

**Manoel Jose De Freitas Neto:** dacovão.

**Aurelio Saraiva:** mas o Dovall a gente tá fazendo sessão tr VIP

**Guilherme Moreira:** Hum.

**Aurelio Saraiva:** já

**Guilherme Moreira:** Não, nessa sessão acho que não. Só, só Reneg.

**Manoel Jose De Freitas Neto:** Sério? Ah, na

**Aurelio Saraiva:** renegociação,

**Guilherme Moreira:** Isso.

**Aurelio Saraiva:** tá? Então assim,

**Manoel Jose De Freitas Neto:** verdade.

**Aurelio Saraiva:** se a gente quiser então fazer o processo de sessão automático, eh seria faliend, o fali teria ah, digamos assim, o lote, né?

  
  

### 00:10:50

  

**Aurelio Saraiva:** E e ele chamaria as IP da canasta para fazer a sessão de de todos os contratos,

**Manoel Jose De Freitas Neto:** Mas isso,

**Aurelio Saraiva:** né?

**Manoel Jose De Freitas Neto:** isso aí tem alguns por, tá? Eh, a sessão em si, ela pode até acontecer de forma automática, mas ela, poxa, vou espirrar, pera aí.

**Guilherme Moreira:** Eu

**Manoel Jose De Freitas Neto:** Mas ela depende de alguns fatores que não são da gente. Desculpa, gente. Continua aí, Moreira, por favor.

**Guilherme Moreira:** vou saber o que que tu ia falar,

**Aurelio Saraiva:** Eh,

**Manoel Jose De Freitas Neto:** Desculpa, velho. Não, deixa, deixa eu só, deixa eu só terminar. Oi,

**Guilherme Moreira:** mano.

**Manoel Jose De Freitas Neto:** que m\*\*\*\*. Mas assim, tem alguns fatores que estão dependendo da gente.

**Aurelio Saraiva:** Eh

**Manoel Jose De Freitas Neto:** Por exemplo, a IDT. Uma das coisas que a gente precisa da IDT, p\*\*\* m\*\*\*\*, velho.

**Guilherme Moreira:** Ah, eu acho que eu já peguei.

**Manoel Jose De Freitas Neto:** Pega aí, fala

**Guilherme Moreira:** a gente a gente só tem uma fração muito pequena do processo que é o a

  
  

### 00:11:39

  

**Manoel Jose De Freitas Neto:** aí.

**Guilherme Moreira:** o vai e vem dos arquivos, né? No file engine processo inções é mais amplo,

**Aurelio Saraiva:** por causa de por causa de divergência, né? Por causa de divergência na certinha.

**Guilherme Moreira:** não?

**Aurelio Saraiva:** Tá

**Guilherme Moreira:** Porque o processo não tá todo automatizado mesmo. Tem toda a parte de registradora,

**Aurelio Saraiva:** certinho.

**Guilherme Moreira:** a parte de gestão da CCB endossada que que fica fora do sistema. Hoje, por exemplo, acho que é a BSP quem coloca na CC as parcelas paraa gente vender.

**Aurelio Saraiva:** Então, não.

**Manoel Jose De Freitas Neto:** É,

**Aurelio Saraiva:** Sim.

**Manoel Jose De Freitas Neto:** eu ia falar isso.

**Aurelio Saraiva:** Eh, eu acho que é beleza. Aí eu acho que aí entra outro ponto aí que a gente ia eu ia comentar também, né? Eh, a Gasta deve liberar, deve tá fazendo uma parceria lá, uma integração com a com a CERC, tá? e que vai permitir com que a gente receba um web hook eh de quando cada sessão ou cada conciliação foi registrada e confirmada, né?

**Manoel Jose De Freitas Neto:** Hum. Hum. Isso muda muita coisa aqui.

  
  

### 00:12:30

  

**Aurelio Saraiva:** Então a gente então a gente deve a gente teria um talvez um serviço novo aí em algum ponto que seria escutando todos os eventos da canasta que confirma que uma sessão foi feita, que uma eh um endo foi feito, que uma baixa foi feita, né? eh para ter tudo isso sincronizado aqui internamente, né? Então, eh aí nesse ponto aí, eu acho que isso resolveria esse ponto aí do que eh, por exemplo, essa parte do processo, porque a ideia, pelo que eu conversei com pessoa canastro, se a gente tem uma a gente tem alguma alguma forma de sincronizar essas informações, tá certo? Tá. E quando e quando a gente for gerar os lotes de sessão, tá? Eu só vou gerar o lote de sessão daquilo que tá sincronizado, né? Eu não geraria um lote de sessão daquilo que tá com divergência, por exemplo, né? Eh, divergência da parcela, porque eu acabei de dar baixa e ela não reconhece ela ainda, né? Ou a sessão já movimentou de algum fundo ou não rolou algum endosso ou simplesmente voltou o lote inteiro, né? Por causa que eh tem algum contrato ali mal estruturado, né?

  
  

### 00:13:46

  

**Aurelio Saraiva:** Então, eh, a gente teria uma segunda camada aí, né, de de filtro, né, que era seria essa sincronização do com a com a CC, né, claro. Aí tem a IDt do jogo também, né? Mas é a parceria deles ali para garantir que a cerca se a cerca tiver atualizada a gente reduz mais da metade dos problemas aí, né?

**Manoel Jose De Freitas Neto:** É uma isso.

**Aurelio Saraiva:** Então por isso que eu imaginei essa da sessão ali, né? E aí é o processo de conciliação tá a mesma coisa, né?

**Manoel Jose De Freitas Neto:** Oh.

**Aurelio Saraiva:** Então a gente vai lá, faz a conciliação, né? Eh, de forma dinâmica, à medida que a gente recebe da baixo nas parcelas automaticamente, né? poderia em em períodos curtos de tempo eh garantir a sincronização ali, né?

**Manoel Jose De Freitas Neto:** Isso resolve muita coisa. E e poxa, isso é coisa para caramba mesmo. Só que a gente tem um a gente vai ter um segundo problema que é muita conciliação, o horário de funcionamento e o e o método de pagamento desse do dos bancos, das sessões. Hoje a gente tem um forte problema que a gente usa basicamente TED.

  
  

### 00:14:55

  

**Manoel Jose De Freitas Neto:** A gente usa o os nossos fundos não aceitam PIC, não pagam por PIC.

**Aurelio Saraiva:** M.

**Manoel Jose De Freitas Neto:** já tá mapeado. A gente precisa conversar com os fundos para que a gente para que troque esse método de pagamento, porque primeiro é TED,

**Aurelio Saraiva:** Угуm.

**Manoel Jose De Freitas Neto:** então a gente é muito limitado. E uma outra coisa é a janela de pagamento do TED. Então a gente aqui às vezes a gente não consegue fazer sessão porque passou da 5 da tarde, não passou da 5 da tarde, a gente não faz sessão. Eh, isso isso daqui é um segundo ponto. E um, e eu acho que isso que você falou do da CERT resolveria um terceiro ponto que é

**Aurelio Saraiva:** Угу.

**Manoel Jose De Freitas Neto:** hoje a gente não consegue receber, identificar que um cliente, que um fundo fez uma uma fez a assinatura do da do certificado de endosso. Porque eu porque o quando a gente hoje a gente também tem esse tipo de problema, a gente às vezes a gente às vezes até consegue entrar na janela, tá tudo pronto do nosso lado, mas o fundo esqueceu ou demorou demais para fazer a assinatura do endosso na na

  
  

### 00:15:53

  

**Aurelio Saraiva:** Угу.

**Manoel Jose De Freitas Neto:** da CERC. Então, não só assinatura, mas eh não só na CERC, né? Fez a assinatura, esqueceu de fazer e não fez o registro na CERC. Então eu acredito que isso daí resolveria esse terceiro ponto que é a assinatura do a gente saber que o fundo assinou o indús, sabe?

**Aurelio Saraiva:** Угу.

**Manoel Jose De Freitas Neto:** Temos ainda esse ponto do do do temos ainda esse ponto do do dos fundos usarem TED, mas é uma conversa que eu acho que a gente precisa ter com eles de fato. E uma um quarto ponto que a gente tem que mais aqui dentro de casa, é alguns problemas que a gente tem de de tanto de cálculo de cálculo para as políticas de dos fundos. E aí uma uma coisa que tu pode ajudar muito a gente é algo que a gente já tá fazendo aqui hoje, que é saber qual renda, qual renda foi utilizada paraa geração do contrato no Explica um pouco mais, Moreira, que você tá um pouco mais que você tá muito mais à frente desse assunto.

**Guilherme Moreira:** sobre o problema de renda, tá? A gente tem hoje um grande gap em toda a conversa aí entre esteira de originação e pós originação,

  
  

### 00:17:13

  

**Manoel Jose De Freitas Neto:** Isso.

**Guilherme Moreira:** que é saber qual renda foi usada na formalização do contrato, né?

**Aurelio Saraiva:** Угуm.

**Guilherme Moreira:** Porque hoje chega em pós originação, aí a gente olha lá no serviço de person, ele tem aquelas três categorias de renda, renda confirmada, informada ou presumida. Só que tendo só essa informação, o que a gente consegue fazer é priorizar por qual pode estar mais correta, né? Qual pode, qual tem mais chances de ser a renda da pessoa,

**Aurelio Saraiva:** Угу.

**Guilherme Moreira:** que é aquela hierarquia de confirmada, presumida e informada. O problema é que o processo de originação ele não é esse. Eh, eles tem situações em que eles usam mesmo a renda informada, tem situações que eles vão usar a renda presumida e tem situações que eles precisam da etapa de confirmação de renda e isso varia por BU. Então a gente não tem como montar uma regra só que seja confiável para alto,

**Aurelio Saraiva:** Mas eh por que que por que que isso importa paraa

**Guilherme Moreira:** para home,

**Aurelio Saraiva:** sessão?

**Guilherme Moreira:** pra gente conseguir definir o comprometimento de renda dele, tá? Dando exemplo do Bank,

**Aurelio Saraiva:** Угуm.

**Guilherme Moreira:** o que a gente envia para ele é o valor da prestação do cliente e qual a renda.

  
  

### 00:18:36

  

**Guilherme Moreira:** E aí com essas duas informações, o próprio bank é que calcula qual que é o CR daquele cliente e aceita o rejeito do contrato. Só que sem ter o mesmo o valor exato de qual foi a renda,

**Aurelio Saraiva:** Угу.

**Guilherme Moreira:** nem qual foi a regra definida para obter aquela renda ali, a gente não consegue ter 100% de certeza se o o fundo vai rejeitar,

**Aurelio Saraiva:** Ah, legal.

**Guilherme Moreira:** sabe?

**Aurelio Saraiva:** Eu acho que vamos vamos puxar um outro passal sobre esse ponto aí. Eu acho que isso aí a gente deveria resolver na nova arquitetura ali, tá?

**Manoel Jose De Freitas Neto:** É só para tu

**Aurelio Saraiva:** Garantir que essa informação tá tá consistente ali,

**Manoel Jose De Freitas Neto:** saber,

**Aurelio Saraiva:** por exemplo, na na nova estrutura, né? Para garantir que isso tá OK.

**Manoel Jose De Freitas Neto:** uma só para fechar esse assunto, Aurélio, uma das coisas que a gente precisa aqui é começar a receber a LAP que foi gerado o contrato. A gente já tá começando a, já tá modificando a nossa a esteira pra gente começar a receber. Só que a, só que a LAP ainda não tá sendo, não tem essa informação explicitamente lá para todas as BU, mas isso é uma coisa que eu concordo que a gente pode falar depois.

  
  

### 00:19:34

  

**Aurelio Saraiva:** Não, mas esse tá dentro tá tá de perto, né?

**Manoel Jose De Freitas Neto:** Tá dentro de person. A gente tá recebendo, é que a gente precisa, a gente recebe, vai tá recebendo, vai, eu tô pensando de receber a lap aqui que tem uma conjunto de informações lá que a gente pode utilizar que hoje a gente não não

**Aurelio Saraiva:** Isso é o melor melhor seria vocês utilizarem e receberem a LAP mesmo,

**Manoel Jose De Freitas Neto:** utiliza.

**Aurelio Saraiva:** né? Assim como o contract, sabe quando a gente fez ali, cara? Eh, o geral contrata a partir da do ID da Lap,

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** né? E a mesma coisa é eu vou fazer o onboarding a partir do ID da Lap também, né? porque eu evito que eu manipule informação durante o processo de onboard, né? E assim, essa manipulação eu posso ter um sistema intermediário que transforma alguma valor que não deveria transformar, né? Ou seja, né?

**Manoel Jose De Freitas Neto:** Hum.

**Aurelio Saraiva:** Eu mando para lá e vocês pegam exatamente o que a informação que foi aprovada e que foi assinada, né?

  
  

### 00:20:27

  

**Manoel Jose De Freitas Neto:** Mas isso aí eu acho que é é outro papo mesmo, velho.

**Aurelio Saraiva:** Legal.

**Manoel Jose De Freitas Neto:** Acho que a gente depois a gente pode puxar um assunto para te mostrar os problemas que a gente tem de sessão,

**Aurelio Saraiva:** Угуm.

**Manoel Jose De Freitas Neto:** que a gente já tá pensando aqui em como é que vai endereçar. Mas é isso. Ol,

**Guilherme Moreira:** Hum. Eu ia perguntar sobre essa ideia aí de usar a canastra,

**Manoel Jose De Freitas Neto:** mor.

**Guilherme Moreira:** né, para operar esse C aí entre os fundos. Isso vai suportar todos os fundos, vai suportar só os fundos que a Canastra administra.

**Aurelio Saraiva:** Eh, só os fundos que ela cadastra administra, tá? Pelo menos, tá? Eh, aí depois a gente tem que ver lá com com os outros,

**Guilherme Moreira:** Вот.

**Aurelio Saraiva:** né, para ver como é que a gente resolve, né, se a gente se dá certo com a canasta, né, cara, aí o a gente vê com o Sérgio de pressionar os outros administradores também, né? Tá, mas a ideia é a gente tirar o processo manual de arquivo, confere, vai e volta aí do do processo, né?

  
  

### 00:21:23

  

**Aurelio Saraiva:** Então, deixar um pouco mais automatizado possível, né? Por isso que tem essa aí, né?

**Manoel Jose De Freitas Neto:** Угу.

**Aurelio Saraiva:** E aí você comentou ali, né, Manuel, do TED, né? Eu acho que o TED não seria um problema, tá? Eh, a gente ainda tá falando de trabalhar dentro da janela de da janela comum, tá? Então, mesmo que eu tenho o processo automatizado ali, tá? Que tá a cada meia hora mandando, mas eh ele ainda tá mandando a cada meia hora dentro da janela, né? Então, tudo que foi conciliado, por exemplo, fora do horário, né? Vai, eh, seria conciliado de uma vez só, né? Eh, na primeira janela de oportunidade também, né? eh, assim como sessão e tudo mais, então a gente reduziria só esse aí porque,

**Manoel Jose De Freitas Neto:** Ah.

**Aurelio Saraiva:** eh, aí a gente ajustaria, né? Não acho que não vejo um problema nesse ponto. Eh, deixa eu ver. É, e aí tem o ponto da calculadora. Esse é outro ponto que a gente precisa resolver, principalmente que a calculadora ainda é diferente ainda.

  
  

### 00:22:21

  

**Aurelio Saraiva:** E parece,

**Manoel Jose De Freitas Neto:** Ja.

**Aurelio Saraiva:** pelo que eu entendi, eh da Érica,

**Guilherme Moreira:** M.

**Aurelio Saraiva:** eh a nossa calculadora não calcula algumas alguns componentes específicos que os fundos precisam e daí causa divergência, tá?

**Manoel Jose De Freitas Neto:** É, os fundos eles recalculam muitas coisas,

**Aurelio Saraiva:** Eu não entendi muito bem exatamente.

**Manoel Jose De Freitas Neto:** inclusive.

**Aurelio Saraiva:** É, eu não entendi muito bem exatamente, mas é é eu acho que é um ponto que a gente precisa ver como é que a gente garante que a nossa calculadora tá OK, né, com os fundos. E e um outro ponto ali, cara, que a gente vem falando bastante, que é definir como obrigatório uma justificativa de alteração de de baixa de uma parcela, tá? Eh, por exemplo, por que que essa parcela tá diferente, né? Ela tá diferente porque a gente deu um desconto, tá diferente porque foi uma ação judicial, tá diferente porque a pessoa perdeu emprego, sei lá, sei lá, não sei, qualquer coisa do gênero, porque eh segundo eles dá muito problema, porque a gente dá baixa parcial de uma parcela, baixa parcial, não, né? A gente dá baixa total com valor diferente do valor total.

  
  

### 00:23:32

  

**Manoel Jose De Freitas Neto:** É, mas a gente baixa espacialmente também.

**Aurelio Saraiva:** Isso. E aí, eh eh isso acaba voltando a sessão inteira por

**Guilherme Moreira:** M.

**Aurelio Saraiva:** divergência, né? Porque não tem uma justificativa. Aí eles têm que ficar correndo atrás de justificativa. Ah, beleza. Olha, essas 10 parcelas aqui que estão divergente, foi uma negociação que foi feito ali, a gente deu um desconto, blá blá blá blá blá blá, né? Aí esse parece mais simples, né? a gente pode colocar a informação direta em service mesmo para para ter o motivo,

**Manoel Jose De Freitas Neto:** É, tem a gente tem um problema também de cancelamento de contratos.

**Aurelio Saraiva:** né?

**Manoel Jose De Freitas Neto:** Eh, tem alguns contratos que às vezes eles são cancelados que acabam impactando no início do no início da esteira que é ali na BSP, que a gente também não também não tem esse tracking,

**Aurelio Saraiva:** Mas como assim?

**Manoel Jose De Freitas Neto:** sabe?

**Aurelio Saraiva:** Porque o que que o cancelamento impacta a sessão?

**Manoel Jose De Freitas Neto:** Porque o não impacta a sessão explicitamente, mas às vezes o impacta.

  
  

### 00:24:34

  

**Manoel Jose De Freitas Neto:** A gente já achou, eu já achei problemas aqui de que o contrato foi, teve contratos que não foram, não foram, por exemplo, teve um cliente que ele fez um fez um contrato, depois ele renegociou esse contrato duas vezes e um esses dois, um desses contratos não foi quitado e o outro foi cancelado. Ou seja, ele devia ter um contrato só. Esse contrato ele não tá sendo,

**Aurelio Saraiva:** Uhum.

**Manoel Jose De Freitas Neto:** ele não ele não pode ser cedido. Não, não, desculpa, desculpa, desculpa. Isso é só ali na ali.

**Aurelio Saraiva:** Ah,

**Manoel Jose De Freitas Neto:** Isso não é sessão. Isso não é sessão.

**Aurelio Saraiva:** é, mas mas isso é um corn case também de qualquer jeito,

**Manoel Jose De Freitas Neto:** Isso é bem são.

**Aurelio Saraiva:** né?

**Manoel Jose De Freitas Neto:** S são

**Aurelio Saraiva:** É, ainda é o corn case, né?

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** Tá beleza. Eh, OK. Eu acho que tá mais fácil. Parece factivo, então, fazer a integração com a canasta.

  
  

### 00:25:25

  

**Aurelio Saraiva:** eles disponibilizarem esse essa camada aí de sincronização. Eh, na visão de vocês aí, quanto tempo será que precisaria para e quant qual seria o esforço pra gente implementar? Assim, sem saber nada de detalhes de IPI, né? Assim, tem uma IPI que faz a sessão, uma IPI que faz a sincronização e um monte de web hook para escutar escutar a sincronização das coisas.

**Manoel Jose De Freitas Neto:** Que que você acha, Moreiro? Você conhece mais o serviço.

**Guilherme Moreira:** Cara, falando falando pensando só nesses três cenários aí,

**Aurelio Saraiva:** Угуm.

**Guilherme Moreira:** putz, que é fazer o envio do arquivo, que é um negócio que hoje a gente já tem alguns exemplos fazendo ali, né? H, e receber um web hook de resposta. Não me parece tão grande assim não, né? Acho que pode aparecer um monte de coisa, pode aparecer um um monte de setup para se fazer aí para funcionar,

**Aurelio Saraiva:** Угу.

**Guilherme Moreira:** mas em escopo não parece gigantesco não.

**Manoel Jose De Freitas Neto:** É,

**Guilherme Moreira:** Você quer um estimatividade de tempo,

**Manoel Jose De Freitas Neto:** não me parece muito

**Guilherme Moreira:** de gente, sei lá, aí já fica,

  
  

### 00:26:31

  

**Manoel Jose De Freitas Neto:** não.

**Guilherme Moreira:** já tenho que ser mais criativo assim.

**Aurelio Saraiva:** Ah, mais uma ideia assim mesmo. Mas eu acho que que talvez em daria daria fazer isso em menos de dois

**Guilherme Moreira:** Putz.

**Aurelio Saraiva:** meses. Eu acho que sim, né?

**Guilherme Moreira:** Acho que sim.

**Aurelio Saraiva:** tranquilamente,

**Manoel Jose De Freitas Neto:** também acho que em um mês e meio,

**Aurelio Saraiva:** né?

**Guilherme Moreira:** Dois.

**Manoel Jose De Freitas Neto:** estourando um mês e meio.

**Aurelio Saraiva:** Tá legal.

**Manoel Jose De Freitas Neto:** M.

**Guilherme Moreira:** É.

**Aurelio Saraiva:** É que aí seria uma ideia, né? Porque aí o o lá naquele no funding elegibit, né? Ele seleciona a sessão, né? E ali é tem a opção de fazer download do KNAB,

**Manoel Jose De Freitas Neto:** Угу.

**Aurelio Saraiva:** né? Eh, mas poderia ter uma opção ali de enviar via IPI, né? tipo, não é um processo automático ainda, né? Seria, a gente poderia só disponibilizar um botão que starta o processo de sincronização, né?

  
  

### 00:27:28

  

**Aurelio Saraiva:** Eh, até pra gente validar tudo, se é tudo OK, né? E depois a gente valida e manda isso de forma automática, né? Aí tem a sincron a conciliação das parcelas. Aí sim precisa ser mais automatizado. Mas também poderia hoje o processo de conciliação é manual também, né? O pessoal faz esse manual. É, então, mas também f faz isso via por onde? Via F eligilibility também.

**Manoel Jose De Freitas Neto:** Não falei,

**Guilherme Moreira:** Quando eu ia perguntar o que que o que que a gente tá chamando de conciliação aqui,

**Manoel Jose De Freitas Neto:** Morel.

**Aurelio Saraiva:** as baixa baixa de cada parcela lá no fundo dinamicamente, né? A medida que a gente for eh recebendo os valores aqui,

**Guilherme Moreira:** Hum.

**Aurelio Saraiva:** né? Eh, ou fazer a sincronização de conciliação aqui, né? Baixa na parcela fundo, baixa na parcela o nosso lado, né?

**Guilherme Moreira:** Ah, tá. A gente, hoje é um processo só de ida.

**Aurelio Saraiva:** Uhum.

**Guilherme Moreira:** a gente gera um kinab no ecossistema Creditas em service ainda, né, para ser mais específico.

  
  

### 00:28:29

  

**Guilherme Moreira:** O analista baixa esse arquivo e faz o upload em algum sistema do fundo, mas tem zero retorno de fundo para service,

**Aurelio Saraiva:** Mhm.

**Guilherme Moreira:** o fundo para file engine.

**Manoel Jose De Freitas Neto:** É, o que a gente tem é é bem manual mesmo.

**Guilherme Moreira:** M.

**Manoel Jose De Freitas Neto:** Eles recebem uns eles recebem um e-mail. A gente chama isso de essa conciliação de fundos. Eh, a gente chama isso de estoque, gerência de estoque de fundo. Basicamente o que eles recebem, eles recebem um e-mail para e eles recebem um e-mail com estoque do fundo que tudo que aconteceu ali.

**Aurelio Saraiva:** Mhm.

**Manoel Jose De Freitas Neto:** E aí eles criam uma planilha hoje em dia. Hoje que eles até fizeram uma uma make para isso, uma automação que eles postam no canal. Cara, eu só não me esqueci qual é o canal, mas isso é bem manual mesmo, tá? Isso não é,

**Aurelio Saraiva:** Tá legal.

**Manoel Jose De Freitas Neto:** não existe nada

**Aurelio Saraiva:** Tá legal. Então, nesse caso também dá para fazer automático,

**Manoel Jose De Freitas Neto:** não.

  
  

### 00:29:26

  

**Aurelio Saraiva:** né, alguns pontos, né? E aí a gente recebe também via CERC também, né? Eh, via sincronização da CERC,

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** se aquela aquele contrato foi dado baixa também. se tá sincronizada,

**Manoel Jose De Freitas Neto:** Sim.

**Aurelio Saraiva:** ou seja,

**Manoel Jose De Freitas Neto:** Ah,

**Aurelio Saraiva:** se o fundo confirmou a a aquela baixa,

**Manoel Jose De Freitas Neto:** isso é muito bom.

**Aurelio Saraiva:** né? Porque a isso isso é importante porque se eu tenho um processo em

**Manoel Jose De Freitas Neto:** Угу.

**Aurelio Saraiva:** andamento e eu não recebi retorno ainda e aquele contrato não deveria entrar em nenhum lote novo de de sessão, né? Por quê? Porque a chance de dar divergência com a CERC é altíssima e ter que refazer o lote, né? Porque é o que a a Érica também comentou, que às vezes, por exemplo, eles fazem uma sessão, né? Eh, eles vão fazer uma sessão, mas tá rolando uma conciliação ao mesmo tempo. Aí, aí, por exemplo, a gente eh faz a sessão informando que aquela parcela já foi paga, mas a conciliação ainda não tá registrada.

  
  

### 00:30:26

  

**Aurelio Saraiva:** a gente já mandou o arquivo de conciliação, né, também porque deu baixa. Eh, só que isso não foi sincronizado ainda com a CERC, então quando chega lá na hora de de dar de fazer o endosso, né, eh eles não conseguem porque tá tá divergente os valores, né?

**Manoel Jose De Freitas Neto:** É, p\*\*\*, entendi. É verdade. Eu te eu te postei no eu te pôs no canal onde eles fazem isso aí.

**Aurelio Saraiva:** Угуm.

**Manoel Jose De Freitas Neto:** Uma pessoa boa pra gente conversar como é que como é que é esse processo é a Natália Simões ou a Renata Freitas, que a Renata Freitas também é interessante, o Luiz. Aí a gente pode ver como é que é até feita essa tomação deles mesmo, porque é uma é até uma dor que eu sinto aqui de que é uma dor que eu sinto em funding, que os próprios operadores eles não usam muito o sistema, sabe? Então eles usam muitas coisas por fora até para receber e enviar e-mail.

**Aurelio Saraiva:** Uhum. Não, a quer,

**Manoel Jose De Freitas Neto:** Então assim,

**Aurelio Saraiva:** a gente quer cortar os e-mails, né?

  
  

### 00:31:31

  

**Manoel Jose De Freitas Neto:** exato,

**Aurelio Saraiva:** A gente quer cortar o processo,

**Manoel Jose De Freitas Neto:** exato,

**Aurelio Saraiva:** a gente quer que inicialmente a pessoa só aperta um botão, né, e faça o processo e em um segundo momento a gente faz automático,

**Manoel Jose De Freitas Neto:** isso. Exato. Exato.

**Aurelio Saraiva:** né?

**Manoel Jose De Freitas Neto:** Eh, mas até pra gente, para se a gente quisesse matar alguma coisa rápida hoje, a gente poderia muito bem escanear e-mail, receber esses esses CSV e assim por diante, sabe? que hoje é feita automação para isso, porque eles não têm funcionalidade no sistema. Mas isso, mas eu assim,

**Aurelio Saraiva:** Uhum.

**Manoel Jose De Freitas Neto:** no dia em que a gente tiver essas coisas aí que você tá falando, a gente e a gente puder realmente ter uma um estoque com os fundos ali mais prioritário, acho que vai ser muito bom,

**Aurelio Saraiva:** Ah, legal.

**Manoel Jose De Freitas Neto:** cara.

**Aurelio Saraiva:** O a essa baixa de conciliação é feita diretamente surf. Aí ele gera, ele não passa pelo pelo fã de f elegí elegib passa direto pelo sal pelo fend.

  
  

### 00:32:31

  

**Manoel Jose De Freitas Neto:** Isso. Isso

**Aurelio Saraiva:** Tá, entendi. Bom, tá, eu vou, eu faz o seguinte, eu vou fazer um desenho de de algumas ideias aqui assim,

**Manoel Jose De Freitas Neto:** mesmo.

**Aurelio Saraiva:** só colocando esse outro serviço como uma, uma camada extra de sincronização, muito alto nível ainda, que eu vou ter uma reunião com a canastra e com o Sérgio na sexta-feira. E aí para tentar conseguir já eh capacity e priorização para esse para esses itens aí, né?

**Manoel Jose De Freitas Neto:** Gor

**Guilherme Moreira:** Só um parênteses rápido aí, que eu acho que a gente tá rolando interseção entre dois dois processos aí, né? Eh, uma coisa é a prestação de contas ali, que é creditas, faz um,

**Aurelio Saraiva:** Угуm.

**Guilherme Moreira:** manda um kinab que serve como uma espécie de relatório do que que chegou de dinheiro no fundo, que é que aí ele usa isso para baixar as parcelas. E outra coisa é o estoque, que é colher o retrato do fundo de como tá os contratos, né? Então, a prestação de contas, ela baixa parcelas e com isso elas somem do retrato do fundo. Mas são dois processos distintos. Aí quem faz a prestação de contas é o time, acho que da Carla Moreira.

  
  

### 00:33:45

  

**Guilherme Moreira:** De qualquer forma, o Rafa Macedo, ele vai saber mais específico quem quem cuida disso hoje, mas não não acho que é o mesmo pessoal que cuida dessa parte de gestão de estoque, não.

**Aurelio Saraiva:** Não, perfeito. O Rafa Mir, já tive umas conversas com ele no passado também.

**Manoel Jose De Freitas Neto:** Mas seria uma boa a gente começar a desenhar esses fluxos, sabe? Desenhar realmente desenhar, desenhar o fluxo mesmo, não desenhar só alto nível. Sabe o que que acontece, o que que tá acontecendo? Eu eu vou eu posso te chamar, Murelo, pra gente conversar. Se a gente se aquele se aqueles fluxos que eu já desenho em dias são estão atualizados, aí posso mandar para horário 5, velho.

**Aurelio Saraiva:** Tá legal?

**Guilherme Moreira:** Угуm.

**Aurelio Saraiva:** Se você conseguir sincronizar isso,

**Manoel Jose De Freitas Neto:** Facilitou.

**Aurelio Saraiva:** então, aí conseguir me enviar, eu preparo alguma coisa para mandar lá para Canast e pro Sérgio na na sexta-feira

**Manoel Jose De Freitas Neto:** Что?

**Aurelio Saraiva:** já. E assim eh e lá eu vou bem um pouco mais mais alto nível mesmo, tá? Não vou entrar muito no detalhe, é, mas é para ver eh esse ponto pra gente tentar conseguir priorização ali. Eh, que o Sérgio tinha pedido para para eu ajudar a mapear isso aí para ver como é que o que que ele precisa para priorizar, né? Tipo, é algo que ele já quer priorizar, só que ele não tá sabendo exatamente o que que precisa ser feito.

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** Fechou.

**Manoel Jose De Freitas Neto:** Tranquilo.

**Aurelio Saraiva:** É, e essa parte da CERC ainda não tem, né? O pessoal ainda tá falando com a CERC.

**Manoel Jose De Freitas Neto:** Fechou.

**Aurelio Saraiva:** Fechou. Então, valeu, gente. Obrigado pelas explicações aí.

**Manoel Jose De Freitas Neto:** Valeu,

**Guilherme Moreira:** B

**Manoel Jose De Freitas Neto:** até mais.

**Aurelio Saraiva:** Оке.

  
  

### A transcrição foi encerrada após 00:35:35

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr