# ð Observações  

 abr. 27, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MjdUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?usp=drive_web&tab=t.rqypsdq4ngfh) 

  
  

### Resumo

Reunião de acompanhamento detalhou testes de Auto Equity em produção, abordando desafios técnicos de política legada via Alexandria e planejando a liberação antes do feriado de Páscoa, com diversas correções de bugs e atualizações de desenvolvimento em andamento.  
  
**Testes de Auto Equity em Produção**  
Testes controlados em produção (family and friends) demonstraram que o fluxo de contrato pode ser concluído, mas a assinatura falhou devido a um problema no 'New York Customer'. O time de motor está ajustando a política legada do Alexandria para compatibilidade com o Decision, evitando quebras em outras BEs.  
  
**Correções e Liberação de Ajustes**  
A equipe planeja liberar o sistema por algumas horas na quarta-feira ou quinta-feira antes do feriado, esperando que o ajuste de compatibilidade de políticas esteja pronto amanhã para um novo teste. Maicon Fiuza finalizou ajustes em um bug de adequação do MFA e no fluxo de cancelamento de contrato na esteira anterior.  
  
**Desenvolvimento e Questões Técnicas**  
Natan Rodrigues agendou uma reunião para fechar o spike de adequação da nova esteira e Renata Batista está avançando na implementação da Frame, incluindo a documentação e os signatários. Foi identificado que o CNPJ alfanumérico estava sendo tratado como long no adapter em 'BSB Contracts', e o time verificará com o pessoal de benefício para alinhar a conversão para string.

  
  

### Próximas etapas

  - \[Maicon Barbosa Fiuza\] Submeter Ajuste: Enviar requisição para correção de bug do MFA.
  - \[Maicon Barbosa Fiuza\] Enviar MR: Enviar requisição de merge para ajuste de cancelamento de contrato CXSign.
  - \[Natan Rodrigues De Oliveira\] Fechar Card: Finalizar cartão da RFC após inputs da reunião de amanhã.
  - \[Renata Dias Batista\] Finalizar Entregas: Concluir e fechar 3 tarefas pendentes de documentação e signatários.
  - \[Samuel\] Alinhar CNPJ: Contatar o time de Contracts à tarde para entender a estrutura e funcionamento do Longev Adapter.
  - \[O grupo\] Mapear Mudanças: Mapear alterações de CNPJ alfanumérico e alinhar estratégias com o time de Catálogo de Benefícios.

  
  

### Detalhes

  - **Introdução e Participação de Ronaldo Dias**: Ronaldo Dias entrou em algumas reuniões diárias (dailies) para ter mais contato com o time e contribuir com o que for possível, buscando também absorver contexto da área, especialmente da parte de contrato ([00:00:00](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.foxm6o3i4gqu)). Ele solicitou que o puxassem de volta ao assunto caso ele se desviasse muito ou contasse piadas ruins, e tranquilizou a todos sobre sua presença nas reuniões ([00:01:14](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.eem4fmm578te)).
  - **Atualização sobre Auto Equity e Testes em Produção**: A equipe está realizando testes controlados com o que chamam de "family and friends" ([00:01:14](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.eem4fmm578te)). Um usuário conseguiu ir de ponta a ponta no fluxo de contrato, mas a assinatura não foi efetuada. Os testes de usuários reais estão sendo realizados após ajustes de um problema no "New York Customer" em produção, onde o time de \*motor\* está traduzindo o retorno de uma política legada do Alexandria para torná-lo compatível com o Decision ([00:02:20](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.558x1sjf0keg)).
  - **Desafios Técnicos com Política e Retrocompatibilidade**: O problema com o retorno da política está no sistema legado (Alexandria), que não é compatível com o Decision ([00:02:20](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.558x1sjf0keg)). Para evitar quebrar outras \*BEs\*, está sendo feita uma cópia da política com retornos compatíveis para o Decision, em vez de modificar a política existente ([00:04:35](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.rmc1ge7u72ye)). Existe um interesse em fazer uma transição transparente do Alexandria para o Decision, mas isso não é de curto prazo ([00:05:37](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.9b9yymicrf11)).
  - **Plano de Teste e Liberação Antes do Feriado**: A expectativa é que o ajuste de compatibilidade de políticas esteja pronto até amanhã, permitindo que rodem um novo teste ([00:02:20](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.558x1sjf0keg)). Se tudo correr bem, a intenção é liberar o sistema por algumas horas na quarta-feira no final do dia ou na quinta-feira, e desligá-lo depois, pois a equipe não quer preocupações com a nova esteira rodando no feriado ([00:03:25](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.4ukjihd1czar)). Há a expectativa de testar com o público real antes do feriado e de informar o time sobre a ativação para que possam ajudar no acompanhamento, especialmente da parte pós-assinatura, que não foi testada em produção ([00:06:56](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.jdzs0g9o57i8)).
  - **Ausência de Gui e Conflito de Agenda**: Henrique Luiz Sousa informou que Gui estava em outra agenda conflitante (uma reunião semanal com o pessoal de \*business platform\*) e, portanto, não compareceria. Eles se comprometeram a ajustar o horário da agenda conflitante para evitar futuros bloqueios ([00:08:01](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.gkuq4udlzs52)).
  - **Adequação do MFA para Nova Esteira (Bug Fix)**: Maicon Barbosa Fiuza abordou um \*bug\* na esteira anterior relacionado à adequação do MFA, onde as mensagens de SMS mudavam para o padrão quando havia um \*refresh\* na página. Esse ajuste já foi validado em \*stage\*, e Maicon só precisa subir a \*pull request\* ([00:08:01](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.gkuq4udlzs52)).
  - **Ajuste no Cancelamento de Contrato**: Maicon Barbosa Fiuza também finalizou um ajuste no fluxo de cancelamento de contrato. Anteriormente, quando ocorria um erro na confecção do contrato, o cancelamento era feito internamente (no mapa), mas não era atualizado na CXSign para cancelar o documento. Esse ajuste foi realizado e a \*pull request\* já foi subida, mas Natan Rodrigues De Oliveira deve arrastar o \*card\* para "Done" ([00:10:29](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.i4o5lge0enwf)).
  - **Spike sobre Adequação da Nova Esteira**: Natan Rodrigues De Oliveira agendou uma reunião para amanhã para repassar a RFC, discutir o redesenho dos contratos e tratar da segregação das experiências de revisão e assinatura em tela ([00:09:29](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.kt5dp8x3rvig)). Ele planeja fechar o \*card\* relacionado após obter os \*inputs\* dessa reunião ([00:10:29](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.i4o5lge0enwf)).
  - **\*\*Desenvolvimento da \*Frame\*\*\***: Renata Dias Batista corrigiu um teste que não estava passando no \*card\* do envelope ([00:10:29](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.i4o5lge0enwf)). Ela implementou a parte de documentação e está atualmente implementando a parte dos signatários, esperando fechar esses três \*cards\* juntos. O trabalho no banco de dados está sendo feito em paralelo, com a criação de novas tabelas ([00:11:40](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.8cf5b3c4147e)).
  - **Resolução de Problema de Contratos na Esteira Antiga**: Natan Rodrigues De Oliveira comentou sobre um problema encontrado na esteira antiga de \*auto equity\*, onde os contratos eram ativados, mas não estavam sendo enviados para Finops. Ele subiu um \*fix\* para que os novos contratos passem a ser direcionados corretamente e orientou a equipe a ajustar os contratos represados ([00:12:36](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.9dzixospwu08)).
  - **Análise de CNPJ Alfanumérico em Componentes**: Henrique Luiz Sousa levantou a questão de que, na frente de CNPJ alfanumérico em "BSB Contracts," o time de componentes identificou que o CNPJ está sendo tratado como \*long\* no \*adapter\*. Samuel fará contato com a equipe à tarde para entender a estrutura do código e planejar a conversão para \*string\* ([00:13:34](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.g8l3zq6lsah1)). Natan Rodrigues De Oliveira sugeriu que verificassem com o pessoal de \*benefício\*, que é o responsável pelo \*adapter\*, para evitar a replicação de trabalho, e alinhar o esforço entre os times ([00:14:54](https://docs.google.com/document/d/1tfgo2AN9UmAptEKmOWDQ_LGAGlxUPWSl9z-TuhDNzkA/edit?ouid=108913238464406425154#heading=h.3mmqzx9e46yb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=LEx00PTZVO9cf4O2e-DwDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 27 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E vind Nathan, bom dia.  
**Natan Rodrigues De Oliveira:** Alô, bom dia, mano.  
**Maicon Barbosa Fiuza:** Diana certo,  
**Natan Rodrigues De Oliveira:** Tudo bem? Bom demais. E Ronaldo,  
**Maicon Barbosa Fiuza:** mano.  
**Ronaldo Dias:** Opa, senhores.  
**Natan Rodrigues De Oliveira:** bom dia.  
**Ronaldo Dias:** Bom dia.  
**Renata Dias Batista:** Bom dia,  
**Natan Rodrigues De Oliveira:** Bom  
**Ronaldo Dias:** Bom dia,  
**Natan Rodrigues De Oliveira:** dia,  
**Ronaldo Dias:** galerinha. Só para vocês estranharem, eu tô no invite da dele faz um tempão, tá? Eu só não consegui entrar antes, mas eu eu não queria ser só o que chama pro pra desgraça ali. Pô, galera, deu pau e tal coisa. ve ajudar a gente aqui. Eu queria,  
**Maicon Barbosa Fiuza:** Tranquilo.  
**Ronaldo Dias:** aproveitando que passou um pouco mais o perrengue lá no implantação orquestração, a gente já tá caminhando para para colocar as coisas no ar. Eu queria ter um pouco mais de troca com vocês, então eu pensei em entrar em algumas deles, tá? Mas fiquem à vontade.  
**Natan Rodrigues De Oliveira:** Legal  
**Ronaldo Dias:** Eh, mas para eu poder também ter um ponto de contato putz, alguns de vocês eu nunca tinha trocado figurinha.  
   
 

### 00:01:14

   
**Ronaldo Dias:** Acho que a Renata não tinha trocado figurinha ainda. O o Marco Naté que eu já falei uma vez ou outra já tinha falado, né? Então já é um smelde que eu tô muito longe, tá? Eu não tenho conversado com alguns de vocês. Então a ideia mais eu tá um pouco mais perto e eventualmente no que eu puder ajudar também eh contribuir com alguma coisa, tá? E eu vou pegando com texto, né? Querendo ou não, eu vou aprendendo um pouco com vocês aí da da parte cont principalmente, tá? Eventualmente devo colar em alguma dele aí, mas fiquem à vontade e já dou disclaimers,  
**Natan Rodrigues De Oliveira:** Fechou.  
**Ronaldo Dias:** tá? Eu falo besteira, contto piada ruim. Então, se eu desvirtuar muito os assuntos aí vocês me puxam de volta, tá?  
**Natan Rodrigues De Oliveira:** Bom demais. Fechou.  
**Ronaldo Dias:** Belê.  
**Natan Rodrigues De Oliveira:** Eh, como estamos com autoequity? Ô, Ronaldo, já tá em produção, já tá rodando testes?  
**Ronaldo Dias:** A gente tá rodando o teste com o pessoal chamando de family friends, né, que é só o testes controlados ali. Por enquanto tá testando.  
**Natan Rodrigues De Oliveira:** M.  
**Ronaldo Dias:** O meu usuário conseguiu ir ponta a ponta até o contrato, né?  
   
 

### 00:02:20

   
**Ronaldo Dias:** Eu só não assinei, não tava a fim de pegar R$ 50.000 de de crédito. Assim, só se fosse com juros zeros. Aí eu topo, né? Mas como acho que não era o caso, eu parei antes de assinar. Mas agora tá testando também a Rafa, eh, coordenadora de design, ela também tá fazendo um teste e a gente tá só,  
**Natan Rodrigues De Oliveira:** Ah,  
**Ronaldo Dias:** eu fui ponta a ponta, mas eu tive que esquipar eh o New York Customer, New York Customer em produção, a gente pegou um probleminha, o time de motor está ajustando, né, o formato que a política retorna,  
**Natan Rodrigues De Oliveira:** M.  
**Ronaldo Dias:** essa política na esteira antiga, ela é chamada via Alexandria, é a plataforma legada do legado ali de PR Experience, né? né? Financial risk. Eh, e o retorno dela não é compatível com 10. Então,  
**Natan Rodrigues De Oliveira:** Entendi.  
**Ronaldo Dias:** o Botor está traduzindo o retorno dela para ficar compatível ali com 10. A expectativa é que fique pronto até amanhã. Então, amanhã a gente deve rodar um outro teste e aí a gente vai liberar pro Thiago Gonçalves, o R de data, fazer um teste ponto a ponta, que o usuário dele é mais limpo, né?  
   
 

### 00:03:25

   
**Ronaldo Dias:** O meu, tanto o meu quanto da Rafa, acabou esbarrando em algumas coisas ali no caminho. Acabou que o nosso usuário foi um pouco mexido ali pro teste acontecer, né? A gente quer fazer o teste mais limpo, dando tudo certo. Essa é a torcida, pelo menos, que dê tudo, p\*\*\*\* tudo bem ali. A gente libere durante algumas horas ali, sei lá, na quarta fim do dia ou na quinta durante um período e desligue depois. Eh, porque como sexto é feriado, a gente não quer ficar tendo preocupação da Miste esteira nova aí.  
**Natan Rodrigues De Oliveira:** Sim,  
**Ronaldo Dias:** rodando no ar, né?  
**Natan Rodrigues De Oliveira:** faz sentido.  
**Ronaldo Dias:** Mas tá rodando, a gente chegou até o final, só não deu para assinar e testar ali mais a parte de contrato, mas eh eu vi o preview de contratos, recebi o o a opção de assinatura, eh todos os lembretes de assinatura. Tô recebendo até agora aquele lembrete de assinatura, só não assinei para ver como que fica depois, tá?  
**Henrique Luiz Sousa:** Eh, bom dia, pessoal.  
**Natan Rodrigues De Oliveira:** Bom dia,  
**Henrique Luiz Sousa:** Ô, Ronaldo, rapidão, eh, falando nesse tema aí da alteração que eles estão fazendo lá na no retorno da política, né? Eh, aliás, eles vão vão alterar o retorno da política para ficar compatível com Decision, que isso vai quebrar em  
   
 

### 00:04:35

   
**Ronaldo Dias:** Isso não,  
**Henrique Luiz Sousa:** trust.  
**Ronaldo Dias:** mas eu acho que eles estão fazendo uma nova, tá?  
**Henrique Luiz Sousa:** Hã? Ah, tá fazendo uma nova,  
**Ronaldo Dias:** É uma nova,  
**Henrique Luiz Sousa:** então.  
**Ronaldo Dias:** é uma nova política de cust porque senão quebraria todas as outras beas,  
**Henrique Luiz Sousa:** Ah, tá, tá.  
**Ronaldo Dias:** tá?  
**Henrique Luiz Sousa:** eh me preocupou porque aí eh a gente tá desativando a chamada que Trust faz, né, para para essa política. Mas o legado de alto ainda usa isso, né? Então isso só vai morrer depois que o legado virar também para estira.  
**Ronaldo Dias:** Sim,  
**Henrique Luiz Sousa:** Mas beleza, então.  
**Ronaldo Dias:** não é a home também chama. Todas as be acabam chamando no customer e vão pel aquele fluxo da Alexandria,  
**Henrique Luiz Sousa:** Uhum.  
**Ronaldo Dias:** né?  
**Henrique Luiz Sousa:** Sim.  
**Ronaldo Dias:** Eh, ou eu não sei se experience funciona porque tem a cronologia,  
**Henrique Luiz Sousa:** Uhum.  
**Ronaldo Dias:** né? Não sei quanto vocês estão familiarizados, né? Mas o Alexandria é a plataforma mais velha de todos. Depois a gente evoluiu paraa CRAT Experience, que é uma outra plataforma já um pouco mais robusta, né? Eh, e aí agora a gente tem o 10. Eu não sei se em Crat Experience funciona, no Alexandria funciona, no 10 não.  
   
 

### 00:05:37

   
**Ronaldo Dias:** Aí o que foi feito, que tá sendo feito agora é uma cópia dessa política com retornos compatíveis com com 10, porque se modificar todo mundo que tá no antigo vai ter um problema ali, tá?  
**Henrique Luiz Sousa:** Mas o Time F Risk no ano passado,  
**Ronaldo Dias:** Tranquilo.  
**Henrique Luiz Sousa:** acho que já fez vários esforços ali para descontinuar também Credit Experience, né? Então a gente tem dois legados aí, Alexandria e CR  
**Ronaldo Dias:** Exato. Exato.  
**Henrique Luiz Sousa:** Experience.  
**Ronaldo Dias:** Tanto que eles eles a gente até cogitou a possibilidade, né, junto com o Edu, o Edu é o principal, né, Dard do Costa, eh,  
**Henrique Luiz Sousa:** Uhum.  
**Ronaldo Dias:** de adaptar o DES para ser transparente essa política num formato diferente de retorno.  
**Henrique Luiz Sousa:** Угу.  
**Ronaldo Dias:** É, eles até têm interesse de fazer isso, tá, no roadmap deles, que eles querem fazer uma transição eh transparente e do Alexandria pro 10, mas não é tão curto prazo quanto a gente precisava. Então, o caminho mais rápido foi de fato ajustar na política,  
**Henrique Luiz Sousa:** M.  
**Ronaldo Dias:** mas deve ser algo que role em algum momento transição de formato, né, para suportar ali uma retrocompatibilidade e tudo que a gente chama hoje via Alexandria que não foi migrado, né, a gente tem de forma transparente sendo feita via 10, tá?  
   
 

### 00:06:56

   
**Ronaldo Dias:** Mas é o desafio que a galera de fin Risk aí eles criam muitas plataformas, eles têm que evoluir, manter a retrocompatibilidade porque senão é muito difícil as boss adaptarem, né? Tem coisas gente rodando no até no Alexandria. Hoje em dia muita coisa ainda roda no Alexandria, né? Um pouco do desafio que eles vão ter pro ano aí também, tá? E é isso, turma. Então a expectativa boa aí da gente conseguir testar com público real antes do feriado, tá certo?  
**Natan Rodrigues De Oliveira:** Legal. Que bom.  
**Ronaldo Dias:** Aí aí muito provavelmente assim que ligar a gente dá um toque para vocês também,  
**Natan Rodrigues De Oliveira:** Bom  
**Ronaldo Dias:** para vocês ajudarem a gente a acompanhar, principalmente a parte que a gente não conseguiu testar em Prod, que é pós assinatura, tá?  
**Natan Rodrigues De Oliveira:** alienação ali, né?  
**Ronaldo Dias:** Exato. Então eu acho que tem menos, imagino eu,  
**Natan Rodrigues De Oliveira:** Да.  
**Ronaldo Dias:** que é menos coisas mocadas nessa etapa, né? Então, talvez o nosso testing stagem até refrita um pouco melhor a realidade, né? As os motores, as políticas, o que a gente pegou de problema, eram coisas que a gente só consegue testar mocado, né? Então, por isso que quando vai pra produção estoura mais coisas, né?  
   
 

### 00:08:01

   
**Ronaldo Dias:** Mas é sempre bom acompanhar, tá?  
**Henrique Luiz Sousa:** p\*\*\*\*, gente,  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** vamos para o Gui tá em uma outra agenda que tá conflitando aqui, que é de uma uma semanal lá com o pessoal de business platform e acho que ele não vem hoje. pedir para ajustar depois o horário dessa dessa agenda que tá conflitando para não nos  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** bloquear.  
**Natan Rodrigues De Oliveira:** Posso posso compartilhar aqui? Beleza, vamos lá, gente. Eh, que pequenas evoluções, não tem nada. Vou pular. Eh, adequação do MFA para nova esteira. Maron, tem um card aqui contigo validation.  
**Maicon Barbosa Fiuza:** Boa. Esse cara era um bug ali que tava rolando quando a gente estava no fluxo de autoec e dá um app 5 ali na página quando tava as mensagens de SMS acabavam mudando ali para de néa padrão. Aí na sexto na me deu um help ali também e testou esse stage ali já tá validado. Só vou subir aqui a câa dele. Aí manda  
**Natan Rodrigues De Oliveira:** Boa.  
   
 

### 00:09:29

   
**Natan Rodrigues De Oliveira:** Fechou,  
**Ronaldo Dias:** Só dúvida rapidinho,  
**Maicon Barbosa Fiuza:** para  
**Ronaldo Dias:** gente, só para eu pegar contexto aqui também. Eh, esse ajuste,  
**Natan Rodrigues De Oliveira:** mano.  
**Ronaldo Dias:** quando a gente tá falando de MFE aqui, a gente já tá falando da nova estrutura ou é a estrutura anterior ainda de de anterior?  
**Maicon Barbosa Fiuza:** anterior  
**Ronaldo Dias:** Tá,  
**Maicon Barbosa Fiuza:** ainda.  
**Ronaldo Dias:** não é porque é a que a gente vai usar, então em teoria, tipo, com esse ajuste já sobe com ela corvida.  
**Natan Rodrigues De Oliveira:** Boa. Eh,  
**Ronaldo Dias:** Perfecto.  
**Natan Rodrigues De Oliveira:** aqui tá em validation. Vou deixar, tá, Michael? Aí quando você finalizar, acho que dá para fechar. Não sei se a gente vai ter muito mais alterações aqui.  
**Maicon Barbosa Fiuza:** Beleza. S.  
**Natan Rodrigues De Oliveira:** Eh, adequação nova esteira contra outros produtos. Tem um aqui comigo. Ah, tá. Esse aqui é o Spike. Esse aqui é o da RFC. Eu marquei uma reunião para amanhã, pra gente repassar pela RFC, eh, entender esse redesenho de contracts e também falar sobre a segregação das experiências de revisão e assinatura em tela.  
   
 

### 00:10:29

   
**Natan Rodrigues De Oliveira:** Beleza? Amanhã eu já fecho esse card de acordo com os inputs ali que o pessoal me der. Maon, tem um contigo ajuste no cancelamento de  
**Maicon Barbosa Fiuza:** Boa. Esse daí ele é basicamente quando pulava algum erro ali na confecção contrato,  
**Natan Rodrigues De Oliveira:** contrato.  
**Maicon Barbosa Fiuza:** né? A gente cancelava ele aqui, cancelava na mapa, mas a gente não tava atualizando lá na CXSign para cancelar o contrato, né, esses documentos. Aí a gente fez esse ajuste nesse fluxo também. Esse cara já subiu uma ideja que eu esqueci de mandar para don,  
**Natan Rodrigues De Oliveira:** Posso arrastar?  
**Maicon Barbosa Fiuza:** por favor. Valeu demais.  
**Natan Rodrigues De Oliveira:** Fechou. Eh, quando eu fechar esse card, eu também vou colocar esse épico aqui em Dani, tá? Porque ele era adequação para auto equity. Beleza, vamos para frame. O re qu comentar  
**Renata Dias Batista:** Você pode abrir ela para mim, fica bem mais fácil.  
**Natan Rodrigues De Oliveira:** sim.  
**Renata Dias Batista:** Eh, hoje, eh, eu finalizei, eu tava ali, bom, calma aí, a primeira ali do envelope tinha um teste que não tava passando, então eu corrigi e deixei ali pro Nathan dar uma uma última revisão.  
   
 

### 00:11:40

   
**Renata Dias Batista:** Eh, na sexta eu acabei de implementar a parte de documentação. Eh, e aí depois eu queria conversar com todo mundo para poder ver a questão da da ordenação e tudo mais. Eh, mas já tá no banco, salvando certinho. E aí, hoje eu tô aqui implementando a parte dos signatários. Eh, aí eu pretendo fechar essas três, eh, juntas, né? Porque aí eu pego o que já tá lá na primeira e acredito que dá para fechar as três aí. E a do a do banco de dados ele tá tá andando meio junto, que aí eu já tô olhando a tabela, eu já tinha olhado antes, eh preferia ali meio que criar ali um banco novo e tabelas novas, na verdade. Então eh, já tá meio que andando junto, né? E aí é só mesmo conferir depois.  
**Natan Rodrigues De Oliveira:** Beleza. Ô re, qual que é o do banco de dados?  
**Renata Dias Batista:** Não tem uma do banco de dados.  
**Natan Rodrigues De Oliveira:** Ah, tá,  
**Renata Dias Batista:** Acho que tem uma só.  
**Natan Rodrigues De Oliveira:** tá. Não sei.  
**Renata Dias Batista:** É,  
**Natan Rodrigues De Oliveira:** A gente esse daqui você quer que eu coloque em do  
   
 

### 00:12:36

   
**Renata Dias Batista:** eu acho que é não é pode,  
**Natan Rodrigues De Oliveira:** então?  
**Renata Dias Batista:** pode, por favor. Aí,  
**Natan Rodrigues De Oliveira:** Tá.  
**Renata Dias Batista:** tá que eu tô fazendo ela aos pouquinhos conforme eu mexo no nas  
**Natan Rodrigues De Oliveira:** Fechou,  
**Renata Dias Batista:** entidades ali. M.  
**Natan Rodrigues De Oliveira:** fechou, fechou. Beleza? É isso. Eh, então a frame tá seguindo que a senatura em tela ainda não, né? Esse aqui é o front. E temos dois aqui que já tão Dani, não vou passar por eles não, gente, de bord. É isso, tá? Eh, só um comentário aí à parte. eh hoje entraram em contato comigo sobre um problema que a gente tá tendo ali em auto equity esteira antiga, tá? Eh, os contratos estão sendo ativados com sucesso, tal, mas eles não estavam indo para Finops. Então eu subi um fix ali rapidinho, os novos contratos que passarem vão começar a voltar aí para Finops. Eu também orientei o pessoal ali para fazer um ajuste disso aí, tá?  
   
 

### 00:13:34

   
**Natan Rodrigues De Oliveira:** dos contratos que estão represados aqui dentro, que não foram para Finops, eles colocarem lá em FINOPS a partir desse desse fix que eu subi. Beleza? da minha parte. É isso.  
**Henrique Luiz Sousa:** Boa. Eh, eu tenho um tema rapidão. Eh, lá em componentes, a gente tá puxando uma frente de CNPJ alfa numérico. E aí no aqui em BSP Contracts, o Samuel puxou essa tesque lá e ele encontrou algumas partes que a gente tem ali o CNPJ, acho que como longev Adapter. Aí, eh, eu pedi para ele puxar vocês depois, eh, agora no período da tarde para entender um pouquinho melhor eh a estrutura ali, como que como que tá o código e, eh, se não sei se vocês têm contexto do desse dat adapter também, mas como que funciona do outro lado. Aí acho que a gente vai conduzir a as alterações para virar para transformar em string e mapear do do data prev adapter paraa frente também. O que que precisa ser ajustado?  
**Natan Rodrigues De Oliveira:** Beleza. Eh, a a eh podemos ver ali com o pessoal de benefício também,  
**Henrique Luiz Sousa:** Belê.  
   
 

### 00:14:54

   
**Natan Rodrigues De Oliveira:** porque esse esse adapter é deles lá. Aí a gente só só precisa analisar se eles já estão, né, fazendo também essas alterações pra gente não ter que replicar trabalho. Mas aí a gente vê com Samuel à  
**Henrique Luiz Sousa:** Aham.  
**Natan Rodrigues De Oliveira:** tarde.  
**Henrique Luiz Sousa:** A é a ideia é a gente mapear mesmo isso e alinhar com o time de cateló de benefícios.  
**Natan Rodrigues De Oliveira:** Uhum.  
**Henrique Luiz Sousa:** Então,  
**Natan Rodrigues De Oliveira:** Tá  
**Henrique Luiz Sousa:** cada time cada time de Cateló tem ali as suas frentes que estão olhando para isso e é mais a gente  
**Natan Rodrigues De Oliveira:** beleza.  
**Henrique Luiz Sousa:** combinar o jogo.  
**Natan Rodrigues De Oliveira:** Tá.  
**Henrique Luiz Sousa:** Mas beleza,  
**Natan Rodrigues De Oliveira:** Fechou. Fechou.  
**Henrique Luiz Sousa:** boa. Fechamos. Beleza,  
**Natan Rodrigues De Oliveira:** Fechamos.  
**Henrique Luiz Sousa:** então galera, valeu.  
**Ronaldo Dias:** Valeu,  
**Henrique Luiz Sousa:** Bom almoço para todos e boa semana.  
**Ronaldo Dias:** pessoal. Co?  
**Renata Dias Batista:** Valeu,  
**Henrique Luiz Sousa:** Чачку.  
**Maicon Barbosa Fiuza:** Valeu,  
**Renata Dias Batista:** Yes.  
**Maicon Barbosa Fiuza:** gente.  
   
 

### A transcrição foi encerrada após 00:15:45

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr