# **ð Observações**  

 set. 22, 2026

## **Aurelio / Igor**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Igor Oliveira](mailto:igor.oliveira@creditas.com)

Anexos [Aurelio / Igor](https://calendar.google.com/calendar/event?eid=MnRub3V2ZjlrbjZ2MDIyZTFibTRnZmUwM2YgaWdvci5vbGl2ZWlyYUBjcmVkaXRhcy5jb20) [Anotações do Gemini](https://docs.google.com/document/d/1cK3E2gmjgyvwfn-jIGVyZRZHTvVp_EDbQXb-UKPfges/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?usp=drive_web&tab=t.uqmbapdxznli) 

  
  

### **Resumo**

Alinhamento sobre expansão do Zelador e monitoramento de sistemas legados  
  
**Expansão estratégica do Zelador**  
Adotar o Zelador por squads e medir a expansão por equipes para evitar sobrecarga de revisões. Definir teto de custo por Pull Request e simular cenário financeiro de 50 repositórios.  
  
**Catalogação de sistemas legados**  
Mapear 145 aplicações depreciadas prontas para descontinuação. Obter dados históricos de exclusão com a equipe de Foundation para estruturar apresentação executiva.

  
  

### **Decisões**

## **Alinhada**

  - **Métricas de adoção estruturada do zelador** Definição de uma estratégia de expansão estruturada do zelador baseada primariamente na quantidade de squads que o adotam como membro, substituindo o crescimento puramente orgânico.
  - **Projeções de custo e equivalência de engenheiros** Inclusão de simulações de custos de tokens para três meses e análises comparativas de eficiência com desenvolvedores na apresentação de expansão do zelador.
  - **Rastreamento de depreciação de sistemas legados** Apresentação do ecossistema de arquitetura com 145 aplicações marcadas para depreciação vinculada à modernização, complementadas por dados históricos de exclusão da Foundation.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Extrair Métricas Zelador: Extrair dados de uso, custo e métricas de adoção por squad e repositório do Zelador via Datadog e PR Analyzer. Enviar as informações coletadas e os links de acesso das ferramentas para o Igor.
  - \[Igor Oliveira\] Criar Slides Zelador: Desenvolver os slides de estratégia de expansão do Zelador utilizando as métricas processadas. Estruturar o storytelling sobre o estado atual e a projeção de custo versus benefício.
  - \[Aurelio Saraiva\] Ajustar Documentação Arquitetura: Corrigir a nomenclatura das categorias (produção versus depreciado) no desenho de arquitetura. Garantir que a legenda reflita corretamente o status das aplicações.
  - \[Igor Oliveira\] Solicitar Histórico Descontinuação: Contatar o Jeff da equipe Faldish para obter o histórico de aplicações descontinuadas e removidas nos últimos 12 meses. Cruzar esses dados para compor o gráfico de evolução da depreciação de sistemas.

  
  

### **Detalhes**

  - **Alinhamento Inicial e Pauta da Reunião**: Igor Oliveira iniciou a reunião solicitando o alinhamento de dois assuntos principais com Aurelio Saraiva: a expansão do uso da ferramenta Zelador na Creditas e o monitoramento de sistemas legados ([00:01:12](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.pffxx6f5sxvd)). Igor Oliveira mencionou um pedido feito anteriormente por Ricardo para incluir esses tópicos em rituais de acompanhamento da empresa. Aurelio Saraiva concordou com a pauta e ponderou que a expansão do Zelador requer uma estratégia estruturada em vez de um crescimento puramente orgânico ([00:02:25](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.twdlu95ixqw3)).
  - **Estratégia de Adoção e Expansão do Zelador por Squads**: Aurelio Saraiva levantou o problema de que a inserção indiscriminada do Zelador em todos os repositórios geraria uma sobrecarga de cerca de 100 Pull Requests diários sem revisores suficientes ([00:02:25](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.twdlu95ixqw3)). Para resolver isso, Aurelio Saraiva sugeriu que a expansão seja medida pela quantidade de squads que adotam o Zelador como membro do time, independentemente do número de repositórios, com o suporte do time do Catelioca ([00:03:34](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.lceajptlo74a)). Igor Oliveira concordou com a abordagem e propôs apresentar o plano em um fórum geral com todas as equipes em duas semanas para obter validação coletiva ([00:05:44](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.hn8cp88mg273)).
  - **Projeção de Custos e Análise de Riscos Financeiros do Zelador**: Aurelio Saraiva apresentou métricas de custo do Zelador extraídas do Datadog, indicando que a execução por Pull Request varia de 2 a 14 dólares, com um teto estabelecido de 10 dólares por Pull Request ([00:06:48](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.ysgxexxrcb7)). Aurelio Saraiva apontou o risco de o uso autônomo gerar custos elevados sem controle prévio, citando testes anteriores que totalizaram 9.000 dólares em um mês devido a falhas operacionais ([00:10:38](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.yd6npi91etk7)) ([00:14:40](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.f18ewnaxt8lu)). Para mitigar surpresas financeiras, Aurelio Saraiva e Igor Oliveira decidiram elaborar uma projeção de custo simulando um período de 3 a 4 meses com expansão para 50 repositórios e um Pull Request diário por repositório ([00:07:39](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.9nckjks5guph)) ([00:10:38](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.yd6npi91etk7)).
  - **Comparativo de Produtividade e Preparação da Apresentação do Zelador**: Para justificar o investimento perante lideranças como Sérgio, Aurelio Saraiva e Igor Oliveira planejaram confrontar a projeção de custos do Zelador (estimada em cerca de 10.000 dólares) com o custo equivalente de dois a três engenheiros humanos, destacando que o Zelador tem o potencial de entregar até 20 vezes mais do que um desenvolvedor na mediana, operando 24 horas por dia, 7 dias por semana ([00:11:50](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.l1xxmambyrxi)) ([00:14:40](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.f18ewnaxt8lu)). Igor Oliveira se encarregou de estruturar o \*storytelling\* e processar os dados utilizando a ferramenta Claude, com base nas informações que Aurelio Saraiva enviaria do Datadog e do Request Analyzer ([00:13:42](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.2ok6n7ahp1kv)) ([00:15:27](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.8s9ga4air7oj)).
  - **Catalogação e Classificação de Sistemas Legados e Aplicações**: Aurelio Saraiva detalhou o trabalho realizado desde o início do ano na catalogação das aplicações da Creditas em um painel de arquitetura dividido por domínios (diferencial competitivo, suporte e commodity) ([00:15:27](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.8s9ga4air7oj)). O problema central é a manutenção de um ecossistema extenso, sendo identificadas 145 aplicações marcadas como depreciadas que poderão ser descontinuadas assim que as modernizações de Auto Insurance e Home Insurance forem concluídas ([00:17:47](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.oq8szmfcwi56)) ([00:25:09](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.yohog0v7b35p)). Igor Oliveira e Aurelio Saraiva discutiram ajustes na nomenclatura das legendas do painel para esclarecer que os sistemas depreciados fazem parte do total de aplicações em produção ([00:18:54](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.my9bti1xk3o0)).
  - **Histórico de Eliminação de Sistemas e Integração de Dados com o Time de Foundation**: Aurelio Saraiva informou que 45 aplicações já foram removidas recentemente e que 200 aplicações foram eliminadas por iniciativa própria ao longo dos últimos três anos ([00:22:50](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.8ftav59p6wyx)) ([00:26:21](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.rdugix92o1sr)). Para consolidar os dados históricos de exclusão e obter os custos correspondentes, Igor Oliveira e Aurelio Saraiva alinharam a necessidade de solicitar informações à equipe de Foundation, responsável por centralizar os tickets de remoção de infraestrutura ([00:22:50](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.8ftav59p6wyx)) ([00:27:08](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.hn0b9pprc3u)). Igor Oliveira solicitou auxílio para contatar Jeff e abrir uma linha de acompanhamento, visando estruturar slides com o gráfico temporal de redução de sistemas para a apresentação agendada para sexta-feira ([00:24:07](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.fmop9ikhgujz)) ([00:26:21](https://docs.google.com/document/d/1El0wEH-dMJbXdacRtEXc1LFbL7s9dtovGYV6p6cmBEM/edit?ouid=108913238464406425154#heading=h.rdugix92o1sr)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Q38MQfFGS9XAAzYKrUZfDxIUOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 22, 2026

## **Aurelio / Igor - Transcrição**

### **00:01:12**

  

**Aurelio Saraiva:** E aí? Beleza. Deixa eu ver. Cadê?

**Igor Oliveira:** Bom,

**Aurelio Saraiva:** Só pera aí só. Só me dá um segundinho.

**Igor Oliveira:** que passa Eu

**Aurelio Saraiva:** É, não abri meu per. Beleza, vamos lá. Tava eu aqui trabalhando fando script.

**Igor Oliveira:** tava, eu tava colando um script aqui também,

**Aurelio Saraiva:** Não, não. Tô eu aqui eh dando instruções pro meu funcionário. Seguia seguir a vida com autonomia.

**Igor Oliveira:** pô. Eu queria conseguir fazer um pipeline para, eu tenho que causar no Google Appsript, né? p\*\*\*, aí tem que ser no contrtrol V, contrtrol contrtrol Z, conttrol V mesmo. O Mas cara, o que que eu esses minutinhos aqui primeiro, obrigado aí por separar. Queria bater e combinar, Aurélio, o que que a gente leva, que acho que são dois assuntos que a gente tem aqui em sinergia para Monfle, o zelador, que eu acho que valeria um follow-up assim nosso, que tá acontecendo,

**Aurelio Saraiva:** Mhm.

**Igor Oliveira:** refrescados ali e os próximos passos que acho que é,

**Aurelio Saraiva:** Угуm.

  
  

### **00:02:25**

  

**Igor Oliveira:** se eu se eu não entendi bem, é a entrada em todos os repositórios, né, a expansão do uso e o novo assunto de sistemas legados, não sei se tem um nome mais legal para isso, tá? Tô chamando assim, que aí é que a gente falou rapidinho no corredor ali, mas o Ricardo fez esse pedido pra gente colocar no ritual e eu acho que pode ser um tracking assim do que já foi, o que o que já fizemos e o que a gente vai fazer. Não sei o que que você que que você pensa sobre os dois pontos aí.

**Aurelio Saraiva:** Não. Beleza.

**Igor Oliveira:** Eu não.

**Aurelio Saraiva:** Eu acho que assim, do Cara, zelador não tem muito o o que falar dele, né? Eu acho que a gente tem que mais é ir na na parte de que a gente começa a expandir o uso dele, tá?

**Igor Oliveira:** Ja.

**Aurelio Saraiva:** E aí é eh talvez a gente tenha que trazer uma estratégia, né? E de como é que a gente vai expandir, né? Eh, colocar em todos os repositórios. Eh, eu tava querendo fazer isso, mas eu acho que não é bom, porque se as pessoas não tiverem lá para revisar o PR, vai ficar acumulando PR, né?

  
  

### **00:03:34**

  

**Aurelio Saraiva:** E para revisar e isso vai sobrar no final do dia, vai sobrar 100 PR por dia para mim,

**Igor Oliveira:** Entendi.

**Aurelio Saraiva:** né? Então seria legal, né, que talvez o time do Catelioca fosse responsável pra gente fazer essa expansão aí do do processo,

**Igor Oliveira:** Não, ótimo.

**Aurelio Saraiva:** mas talvez talvez por uma ótica não de repositório, tá? Eh, mas por uma ótica de eh quantos squads, né, adotaram o zelador como um membro do time, tá?

**Igor Oliveira:** Legal.

**Aurelio Saraiva:** E aí é e beleza. Aí essa eu tenho uma métrica, né,

**Igor Oliveira:** Угу.

**Aurelio Saraiva:** que aí é quanto independente se tá usando em cinco repositório ou se tá usando em um repositório só. Então quantos squares estão adotando o zelador aí como membro do do dia a dia do do time, né? Eh, e aí uma segunda métrica, né, a gente pode olhar é o quanto que tá em adoção e número de repositórios que a gente tem na Creditas, tá? Porque não adianta eu ir pro repositório e não tiver ninguém olhando, né? Eu vou gerar custo que vai ficar parado, tá?

  
  

### **00:04:33**

  

**Aurelio Saraiva:** Então, é legal que eh primeiro a gente tenta fazer com que ele entre na linha de trabalho junto com os times, né? Eh, e uma vez que eles estão adaptados com a linha de trabalho junto com com o zelador aí, né? Aí a gente começa a e a gente incentiva o pessoal a expandir o número de repositórios, não só o número de repositório, mas o número de us case que ele vai resolvendo. Por exemplo, cara, nesse momento eu tô fazendo só cobertura de teste, agora eu posso aumentar para fix de segurança, agora como posso fazer refector, melhoria no código, né? ou eu posso eh monitorar eh o código em produção e identificar problemas em real time com os cliente. Então, dá para já para ir escalando aí, né, como que a gente vai eh expandindo esse processo aí, tá? Mas eh eu acho que a gente precisa traçar uma estratégia para isso, para ele não ficar tão na no orgânico.

**Igor Oliveira:** Sì.

**Aurelio Saraiva:** Se ficar no orgânico tende a não sair muito bem do do papel, tá? Eu tentei fazer via orgânico a expansão dele e eu tenho que ficar o tempo inteiro cobrando, fazendo as pessoas no followup no dia a dia aí para me ajudar revisar os PRS dos projetos, né?

  
  

### **00:05:44**

  

**Igor Oliveira:** Vamos, eu acho, eu concordo super, tá? Eh, em duas semanas a gente tá lá de novo. Eh,

**Aurelio Saraiva:** Угу.

**Igor Oliveira:** e eu tenho aquele fórum com todo mundo. A gente poderia aproveitar. essa janela para mostrar esse plano. Eh, que que a gente gostaria traçar? Um, tô pensando aqui, tá? A gente poderia listar as squads ou e você ou quem mais quiser tiver que participar, identificar a estratégia de de ataque, tipo qual que a gente acharia que deveria ser primeiro, segundo, terceiro, quarto. E a gente mostra essa estratégia ali pra turma ou lotes, né? Ah, essas três coedes vão agora, daqui a pouco essas a gente mostra e pega o bainho da turma.

**Aurelio Saraiva:** Sì.

**Igor Oliveira:** Só eu tenho instigado muito no no orgânico também, no dia a dia ali, porque eu acredito que pode ser até uma boa conexão com o seu filho, mas é aquilo, o orgânico ele vai contar um

**Aurelio Saraiva:** Não é, é que tá não. A gente incentiva enquanto o negócio tá tá andando, a gente tá colendo feedback, né?

  
  

### **00:06:48**

  

**Aurelio Saraiva:** Mas uma vez que a gente quer quer estruturar, a gente precisa sair do orgânico, né?

**Igor Oliveira:** Sim, concordo. O,

**Aurelio Saraiva:** E aí, ó,

**Igor Oliveira:** vamos ver.

**Aurelio Saraiva:** você tem acesso ao datad ou não liberado para você?

**Igor Oliveira:** É, mas eu acho que a minha minha vista não é super não tem muitas coisas, sabe?

**Aurelio Saraiva:** Tá,

**Igor Oliveira:** Faz muito tempo que eu não entro nisso.

**Aurelio Saraiva:** eu vou te mandar depois esse link aqui, aí você vê se você tem acesso, tá?

**Igor Oliveira:** Tá,

**Aurelio Saraiva:** Isso aqui é é o custo do do zelador, tá?

**Igor Oliveira:** tá bom.

**Aurelio Saraiva:** Eu tenho toda a métrica de custo dele, tá? Por repositório que tá rodando, né? Então tá em todo esse repositório aqui. Aí aqui tem por fase, né? Quanto que a gente tá gastando por por fase, por descover, refinamento, né? Desenvolvimento. Isso aqui foi um erro, né? que eu tava não catalorizando os modelos que eu tô utilizando, né? E aí ele traz alguma algumas métricas aqui, tá?

  
  

### **00:07:39**

  

**Aurelio Saraiva:** Que que eu acho que esse aqui é legal, tá? Eu acho que seria bom a gente trazer uma visibilidade, né? Eh, ó, custo médio de de execução, tá? Em torno de dois a eh custo médio a execução mais cara foi 14, tá? Uma per,

**Igor Oliveira:** Isso é uma P e

**Aurelio Saraiva:** tá?

**Igor Oliveira:** travou.

**Aurelio Saraiva:** Oi, voltou.

**Igor Oliveira:** Voltou.

**Aurelio Saraiva:** Voltou. Então isso é uma uma PR, tá? Isso aqui às vezes tem PR mais barata, tem PR mais cara, né? Hoje o hoje eu tenho um limite lá, né, estabelecido que é no máximo $ por por pé, tá? Então,

**Igor Oliveira:** uma

**Aurelio Saraiva:** eu acho que dá fazer eh eu acho que seria interessante a gente levar uma uma projeção. Olha, se a gente expandir para 50 repositórios por dia, um PR por dia para sendo revisado de de fix, né, qual seria a projeção em em mais ou menos três a três ou 4 meses em termos de custo, tá? Eu acho que essa é uma informação que a gente precisa levar, o porque o zelador não é de graça, né?

  
  

### **00:08:44**

  

**Aurelio Saraiva:** Não é um processinho que tá rodando ali, né? E isso é de graça. Então é importante a gente talvez trazer a projeção de custo. Por quê? Porque não vale a pena colocar em todos os repositórios. Se o se algum repositório tá marcado para ser eh depreciado, né? M. Eh, por que eu vou gastar dinheiro eh nesse repositório, né? Então, eh, a gente precisa ter essa isso bem ajeitado, tá?

**Igor Oliveira:** Legal. Achou interessante como é que tô tentando formular aqui na cabeça o storytelling. Eh, tem uma história, então,

**Aurelio Saraiva:** Угуm.

**Igor Oliveira:** que é o foco na expansão do uso, que eu concordo com você, que é o tema da vez. E aí não faz muito sentido levar a métrica feita das squads congelador, poszelador porque é estático. Agora se pôs nos lá e não tem um movimento, né, de expansão ainda vai acontecer. Então, talvez a gente cite, né? Olha, para acompanhar evolução, nós vamos olhar isso e isso, squad conzelador, repositório do congelador, mas talvez a gente precise levar algum quadro, algum diagnóstico do do estado atual para saber o ponto de partida.

  
  

### **00:09:54**

  

**Igor Oliveira:** Ali

**Aurelio Saraiva:** Então é que é que nos squad a gente consegue, né? Tipo, a gente tem o número de squads, tá? Que a gente tem acreditas, tá? Em em Proditec e para a gente consegue usar ele como com base. Olha só quantos por c do do dos squad já estão adotando pelo menos em um repositório, né?

**Igor Oliveira:** não, perfeito. Mas é uma foto.

**Aurelio Saraiva:** uma foto, uma foto da atual praticamente é diria que é quase nada hoje no dia.

**Igor Oliveira:** É. Não, mas legal. Então é isso, acho que a gente tem que levar a foto. Eu não levaria ainda o gráfico temporal da evolução disso,

**Aurelio Saraiva:** Ah, não, mas o que eu digo,

**Igor Oliveira:** porque não teve

**Aurelio Saraiva:** o gráfico temporal que eu tinha comentado é uma projeção de custo, tá? Eh, que eu acho que é importante a gente levar qual que seria uma projeção de custo. Se a gente tá falando que a gente quer expandir, né?

**Igor Oliveira:** travou,

**Aurelio Saraiva:** Eh,

**Igor Oliveira:** Aurélio.

  
  

### **00:10:38**

  

**Aurelio Saraiva:** fazendo cenário simulado. Oi, travou?

**Igor Oliveira:** Agora voltou.

**Aurelio Saraiva:** Ah, tá. Eh, eh, seria uma projeção de custo, né, dentro num cenário simulado, né, dentro de três mês. Se eu tiver uma expansão de tantos repositórios aqui, um PR por dia, né, qual quanto que eu vou gastar de token nesse período,

**Igor Oliveira:** Não,

**Aurelio Saraiva:** tá?

**Igor Oliveira:** perfeito.

**Aurelio Saraiva:** Porque porque isso isso isso sai da quando? Por exemplo, cara, eu tava fazendo os testes ali, né? Deu 9.000, tá?

**Igor Oliveira:** por mês.

**Aurelio Saraiva:** É, deu em um mês, em vários repositórios. Claro, ali eu eu tinha eh eh eu tava testando, eu tinha uma série de falha no processo, ele tava estourando alguma algumas alguns processos ali. Eu tive que mandar refazer várias vezes, né, dentro do processo para ele conseguir até tá ajeitado, tá? Então assim, existe custo no no processo autônomo, né?

**Igor Oliveira:** Não acho legal.

**Aurelio Saraiva:** E isso a gente precisa trazer essa essa projeção, né? Porque meu medo é o seguinte, tá, Igor? a gente começar a falar: "Ah, vamos expandir o zelador aqui 2 meses, 3 meses, 4 meses, partiu para 100. Aí depois de repente vem uma conta aqui assim, cara, tá $.000 por mês." Acho,

  
  

### **00:11:50**

  

**Igor Oliveira:** É, não tá certo.

**Aurelio Saraiva:** eh,

**Igor Oliveira:** M.

**Aurelio Saraiva:** eu não acho que o que o Sérgio vai reclamar do 30.000 mandou aula por mês, mas eu acho que é importante dar essa visibilidade porque eh no final do dia é eh é esse valor V eh versus o valor de um funcionário de um dev.

**Igor Oliveira:** É isso, é isso. É, eu concordo. Então, o que eu falei da da foto é só das métricas da squad e do squad porcelador e repositório.

**Aurelio Saraiva:** Uhum.

**Igor Oliveira:** O custo com certeza acho que tem que ser uma projeção. Eh, e eu traria até porque a discussão vai ser boa, que assim, vamos dizer que chegue nesses 10.000 aí na projeção que você fez, que deve ser uma projeção de curto prazo, eh, 10.000 seria o equivalente a dois, três engenheiros. Eh, e aí é legal você fazer essa conta,

**Aurelio Saraiva:** Uhum.

**Igor Oliveira:** p\*\*\*. É, isso faz sentido. Dois, três engenheiros entregariam eh um trabalho similar, não entregariam. Eh, e aí a discussão começa, mas

  
  

### **00:12:44**

  

**Aurelio Saraiva:** É porque aí porque aí a gente pega a médica, cara, olha só. E eh custa isso por mês, tá? eh, seria equivalente a dois engenheiros. Eh, dois, aí a gente pega, por exemplo, via por request analiz, a gente consegue saber, cara, eh, me dá me dá o a mediana aqui do nossos devreditas, quanto que dois devs tá na na mediana entrego de por request comparado ao zelador, tá? Na última análise que eu tinha feito, tá? O zelador conseguia entregar 20 vezes mais do que um no de um deve na mediana, tá? Mas isso eu posso est ter ter superestimado numa uma uma janela específica, tá? Mas assim, com toda certeza ele vai ter muito mais potencial e ele trabalha 24x7, tá? Teoricamente. Então eu acho que é importante a gente trazer essas numerações aqui, né? Porque isso dá visibilidade de potencial também, tá?

**Igor Oliveira:** Não, perfeito. Estamos super alinhados, cara. Então, sobre o zelador, acho que a gente tem uma história boa, eh, para trazer.

**Aurelio Saraiva:** Agora,

  
  

### **00:13:42**

  

**Igor Oliveira:** É,

**Aurelio Saraiva:** como contar? Угуm.

**Igor Oliveira:** é, então, me vamos fazer um truque do Claudião aqui. Me dá esses dados. Eh, tipo, Igor, eh, sei lá, squet com zelador, tantas de tantas, repositório conelador, tantos de tantos. A tua projeção, eu mando no meu triturador de informação aqui e ele enc uma foto. Porque eu acho que tem isso, cara. contar o isso que a gente acabou de falar aqui, conta o estágio atual do zelador. Então ele fala, ó, ele tá em tantas squads de tantas, em tantos repositórios, de tantos. O nosso plano é expandir o uso, porém espera só um pouquinho, expandir o uso não sai de graça, vai custar tantos R$ 1.000 e a gente faz a comparação com engenharia. A gente julga que vale a pena, porque para eu fazer assim uma coisa parecida com essa na projeção, eu teria que gastar 10 engenheiros, oito engenheiros e eu tô gastando dois.

**Aurelio Saraiva:** Uhum.

**Igor Oliveira:** É, eu acho que aí fecha o stor legal, cara,

**Aurelio Saraiva:** Não fechou.

**Igor Oliveira:** do do

  
  

### **00:14:40**

  

**Aurelio Saraiva:** Eu acho legal isso, já dá um boom discurso eh eh uma boa discussão também lá, né?

**Igor Oliveira:** É,

**Aurelio Saraiva:** Porque eh é importante a gente trazer isso também, essa esses pontos, porque parece que assim, não, a Iá vai resolver tudo e meio que magicamente de graça, cara. Não,

**Igor Oliveira:** não.

**Aurelio Saraiva:** se a gente quer chegar no ponto lá de ter 100 funcionários, né? Yeah. sempre que a gente falou lá, cara, quer ter 100, 200 funcionários, não acredita que h a 2 anos, cara, esse o custo vai para algum lugar, não é de graça.

**Igor Oliveira:** Exatamente. Pode ser menor,

**Aurelio Saraiva:** Então é é importante,

**Igor Oliveira:** mas vale

**Aurelio Saraiva:** é importante saber onde para onde que vai o corte e qual que seria a projeção, né, a ideia.

**Igor Oliveira:** sim, cara. Fechadíssimo.

**Aurelio Saraiva:** Mas beleza,

**Igor Oliveira:** Faz assim, quando você consegue me entregar esses dados? Assim que você me entregar, eu trituro no no Claudinho. A gente vai, igual a gente fez outra vez,

**Aurelio Saraiva:** tá?

**Igor Oliveira:** a gente vai trocando slides ali para ver como é que fica.

  
  

### **00:15:27**

  

**Aurelio Saraiva:** Tá bom. Não, eu vou eu vou saindo dessa reunião aqui, eu pego também a transcrição, coloco no cloud aqui, peço para ele conectar nos MCP que eu tenho aqui do datadog e do por request analyzer e tento triturar o máximo de informação de dados para você já e eu já te mando, né? Aí depois você constrói a apresentação em cima.

**Igor Oliveira:** Fechado. É na sexta, então a gente tem. Oi, bonitinho. Falou aí pro tio Aurélio. Oi,

**Aurelio Saraiva:** O,

**Igor Oliveira:** tio acabou de chegar a princesinha aqui. Aurélio, agora tema dois. Então, Claudinho mudando de assunto aqui.

**Aurelio Saraiva:** tá tema dois,

**Igor Oliveira:** Eh,

**Aurelio Saraiva:** tá?

**Igor Oliveira:** vamos lá.

**Aurelio Saraiva:** Eh, arquiteturas, tá?

**Igor Oliveira:** Desculpa. falar. Tô indo.

**Aurelio Saraiva:** Não, boa. Eh, cara, há uns eh faz umas semanas, um mês pouco atrás, eu tava, na verdade, eu venho trabalhando já desde o começo do ano já numa forma de organizar e catalogar todas as nossas aplicações de acredita, tá? Então, isso, essa página que você tá vendo aqui, eu acho que você tem acesso, tá?

  
  

### **00:16:40**

  

**Aurelio Saraiva:** Eu vou te mandar também o link, tá? Eh, é o desenho de arquitetura, tá? A gente tem as camadas aqui que são domínios, né? Sistemas e componentes, domínios, eh, onde que estão agrupados, né? E aí esses domínios eles são eh divididos em três tipos, né? O que que é um diferencial competitivo, o que que é um domínio de suporte, né? É necessário, mas não diferencia a gente nem acreditas, né? E o que que é um um domínio de commodity, fundação que poderia ser substituído por qualquer coisa que resolveria dar na mesma, tá? Aí dentro dele, né, eu tenho eu tenho sistemas, tá, em si. E esses sistemas aqui, né, eu tenho a eu tenho, na verdade, eu tenho domínios, né, eu tenho domínio de crédito eh e risque aqui, né, e dentro dele eu tenho sistema com várias aplicações de acreditas, tá? E dentro de cada uma delas, né, eu tenho eh o que que tá marcado pra gente deix continuar versus o que que a gente deveria manter pelo menos no médio prazo.

  
  

### **00:17:47**

  

**Igor Oliveira:** É tudo isso de vermelho aí?

**Aurelio Saraiva:** Tudo isso de vermelho, tá? Teoricamente a gente tem 145 aplicações, né, ou serviços que poderiam ser descontinuado aqui. Eh, uma vez que a gente finalize a as três, eh, uma vez que a gente finaliza as três modernizações de alto home e seguros, tá? A gente deveria conseguir reduzir umas 140 aplicações mais ou menos aí, tá? E isso aí, cara, é uma redução tremenda em termos de catelió aí, em termos de de projeção, tá? E e não não só isso,

**Igor Oliveira:** Sì.

**Aurelio Saraiva:** né? Mas é eh trazer essa visibilidade aqui, né? e ajuda a direcionar o time de Catelió também, onde que ele coloca esforço, sabe? Cara, não faz sentido colocar esforço em cima de coisas que estão marcadas como de precate, exc et cara. Ah, tá, gerou incidente de produção, p\*\*\*, tem que corrigir. Tem uma falha de segurança gravíssima, tem que corrigir, mas eu não deveria ir muito mais além de manter a aplicação rodando, né, e esperando que ela fosse descontinuada, tá?

  
  

### **00:18:54**

  

**Aurelio Saraiva:** Então eu acho que o que um ponto é desse aí,

**Igor Oliveira:** Ô,

**Aurelio Saraiva:** tá?

**Igor Oliveira:** tá, dúvida rápida. Eu vi eleito legenda produção experimental e depreciado. O depreciado está dentro de produção ou é 252 em produção mais 145 depreciados em produção?

**Aurelio Saraiva:** Isso tá tá ruim essa nomenclatura. Eu vou ajustar aqui, tá? teoricamente, eh, tanto depreciado quanto esse de produção, tá tudo em produção.

**Igor Oliveira:** Ah, tá bom, Dr.

**Aurelio Saraiva:** O ponto é que ponto é que eu tenho 145 eh

**Igor Oliveira:** É legal.

**Aurelio Saraiva:** 145 eh marcado como depreciado, tá? Então, se eu quiser saber hoje o que que tá em produção, teoricamente eu somo produção mais deprecate de que isso dá 300, 400 aplicações,

**Igor Oliveira:** Tá,

**Aurelio Saraiva:** tá?

**Igor Oliveira:** vamos pensar no n,

**Aurelio Saraiva:** Eu vou eu vou eu vouar essa legenda aqui porque não foi você não foi a primeira pessoa que teve essa dúvida aí,

**Igor Oliveira:** tá? Não,

**Aurelio Saraiva:** né?

**Igor Oliveira:** fechou. A gente escolhe um outro nome para esse produção aí.

  
  

### **00:19:51**

  

**Igor Oliveira:** Tá tudo certo. Esse é o gráfico que eu acho que a gente tem que mostrar. Eh, você consegue colocar isso no tempo? Tipo,

**Aurelio Saraiva:** Como que

**Igor Oliveira:** quando você começou o trabalho eram 300 produção, 20 depreciar, sei lá.

**Aurelio Saraiva:** é,

**Igor Oliveira:** Fala.

**Aurelio Saraiva:** não é que esse isso aqui é uma projeção de depreciado, né? Ou seja, eh, baseado no trabalho de modernização, né? O que que eu enxergo que são aplicações que a gente não deveria continuar na Creditas, dado que uma vez que eu finalize a migração de de Autocket,

**Igor Oliveira:** Ah, tá bom.

**Aurelio Saraiva:** eu deveria desligar essas aplicações aqui pra frente,

**Igor Oliveira:** Tá? Eh,

**Aurelio Saraiva:** tá?

**Igor Oliveira:** tá. E o que dá, deixa eu fazer uma pergunta. Então, beleza.

**Aurelio Saraiva:** É,

**Igor Oliveira:** Que é entendido.

**Aurelio Saraiva:** fala

**Igor Oliveira:** Isso aqui é a oportunidade do programa, isso aqui é o que o programa de bandernização eh entrega como otimização de sistemas. Então, o que ele consegue entregar pra gente é a depreciação de 1/3 dos sistemas que a gente tá no ar hoje por cima.

  
  

### **00:20:51**

  

**Aurelio Saraiva:** correto. Ja.

**Igor Oliveira:** Eh, beleza. A dúvida sequente é, a gente consegue conectar isso diretamente com custo? Ou seja, você consegue falar para mim assim, ó, esses 145 custam eh.000 por mês lá na WS ou custam. Sei lá, existe esse depara fácil ou é uma coisa mais complexa da gente fazer? M.

**Aurelio Saraiva:** Eh, cara, não tenho certeza, tá? Eu posso tentar aqui cruzar, é que eu eu não sei se a gente tem detalhamento de custo de todas essas aplicações aqui, tá? E eu vou fazer um teste, tá? Eu vou fazer um teste e eu tento te mandar os dados aí ainda hoje,

**Igor Oliveira:** Tá bom.

**Aurelio Saraiva:** tá?

**Igor Oliveira:** Se a gente conseguir vai ser legal. Dá pra gente levar também um cheiro,

**Aurelio Saraiva:** Tá.

**Igor Oliveira:** senão a gente só fala: "Olha, é 1/3 do custo de aplicações que a gente tem hoje,

**Aurelio Saraiva:** Sim, sim. Mas eu acho que aqui talvez o foco não é nem o custo da aplicação, tá? Mas que eu eu acho que mesmo o custo da aplicação ele vai ser pequeno, tá?

  
  

### **00:21:47**

  

**Igor Oliveira:** né? Pode ser.

**Aurelio Saraiva:** eh versus, né, a quantidade de dev que eu preciso para manter tudo isso rodando,

**Igor Oliveira:** No,

**Aurelio Saraiva:** tá?

**Igor Oliveira:** no brain.

**Aurelio Saraiva:** Então isso isso serve isso serve para corroborar talvez, né, a estratégia de redução de pessoas, ou seja, que a estratégia quanto eh quanto mais eu reduzo nosso ecossistema, cara, menos desenvolvedor eu preciso para fazer aqui. Teoricamente eu preciso de menos pessoa no catelhal também.

**Igor Oliveira:** Não, tá, tá perfeito, perfeito. Amarrado.

**Aurelio Saraiva:** Угу.

**Igor Oliveira:** Se a gente ver o custo eh físico, beleza. Se não tiver, a gente vai no discurso do personal que eu acho que tá super coerente também. Legal. Agora, outra dúvida, eh, existe já um trabalho em curso de depreciação/ra eliminação de sistemas, por mais que tímido que seja, ou solitário, que acho que você tava nessa bravata aí sozinho, mas eh existe um trabalho acontecendo. A gente tem como dar visibilidade do que tá sendo feito. Tô pensando numa curvinha mesmo, assim, ó. Eu tinha em 2025 X sistemas.

  
  

### **00:22:50**

  

**Igor Oliveira:** Hoje, em setembro de 26 eu tenho já eh conta aqui é 300 400 sistêmicos, né?

**Aurelio Saraiva:** tá? Eh, eu tenho uma parte do custo, tá, da das que foram eliminadas, tá? Eu diria que eu tenho umas 45 aplicações que eu que eu fiz que eu deletei nas últimas duas três meses, tá? Só que eu não lembro diretamente, mas eu acho que eu deletei várias aplicações também no começo do ano, mas eu não lembro exatamente, tá? Eh, quais são. Eh, só que eu acho que quem pode trazer esse número aí com mais afinco, tá, Igor?

**Igor Oliveira:** Ah.

**Aurelio Saraiva:** Seria o time da FA em Faldeixo, tá? Então o FDO deveria ter, por exemplo, eles recebe ticket, tá? Para cada aplicação que eles deletam do ecossistema, tá? Então assim, por e eu não deleto, eu não deleto a aplicação, eu abro o ticket para faldes. Então, tudo que eu fiz, tá, de de remoção de infraestrutura, eu abri um ticket de parafaldeation e teoricamente eh eles deveriam ter essa visibilidade lá, tá? Então, talvez a a F tem essa informação aí e talvez ela consiga inclusive amarrar qual que era o custo dessas aplicações aí, quanto que foi redução, né?

  
  

### **00:24:07**

  

**Aurelio Saraiva:** Enfim,

**Igor Oliveira:** Você consegue me ajudar a pedir isso em português pro pro Jeff? Eu eu abro uma trad aqui com ele, a gente fala com ele. Com certeza ele vai ter. tem eh isso aí deve estar registrado.

**Aurelio Saraiva:** tá registrado porque tem um item do gira só para isso, né? Do gira não, do do dash lá.

**Igor Oliveira:** E aí eu acho que a história pode ser a seguinte, pensa comigo aqui, ó. Vamos ver um slide. Acho que resolve. A gente fala: "Olha, 2020, dezembro de 2025 a gente tinha, vou chutar um número aqui, 500 sistemas. Eh, e o esforço de edução era orgânico, na boa vontade no neste ano teve um trabalho também mais tímido, mais importante que você fez em alguns lotes. Ah, matei aqui em janeiro, sei lá, fevereiro, não sei quê,

**Aurelio Saraiva:** Угуm.

**Igor Oliveira:** agora matei mais tanto. Então, tem uma curvinha, dois degrauzinhos acontecendo ali. Beleza? E a foto atual é essa. O que a gente vê pra frente aí a gente conta o que você me contou primeiro.

  
  

### **00:25:09**

  

**Igor Oliveira:** Ah, tô 400 sistemas atuais. Eu já marquei de sentença de morte 145 que dependem da evolução da arquitetura. Isso eu entendi bem, de alto e de home, provavelmente para que a gente elimine todos e aí a gente chegue num futuro próximo de de eh sei lá quantos sistemas.

**Aurelio Saraiva:** Uhum. Tá. Eh, sim. Tá. Eh, a correção aí é só que essas 45 já foram removidas já. A gente não depende de mais ninguém, tá?

**Igor Oliveira:** Ah, tá bom.

**Aurelio Saraiva:** Tá. Eh, essas 45 que estão na tela é que depende da modernização concluir, tá?

**Igor Oliveira:** a 145,

**Aurelio Saraiva:** Isso.

**Igor Oliveira:** né?

**Aurelio Saraiva:** A 145 é o que depende das tanto moderação de auto insur e home act para concluir a mata isso aí, tá?

**Igor Oliveira:** Ah, insur,

**Aurelio Saraiva:** Isso. Eh, provavelmente não remove tudo, tá? Deve ficar alguma coisa aí pendente porque eu sempre o o matrool eu removi tudo. Eh, mas assim, daria para ter isso aí, tá? Mas eu queria só uma correção que não é tão tímido não as emoção que eu faço não, tá?

  
  

### **00:26:21**

  

**Aurelio Saraiva:** Nos ó,

**Igor Oliveira:** tá bom.

**Aurelio Saraiva:** nos últimos os últimos três anos, cara, eu sozinho matei 200 aplicações.

**Igor Oliveira:** Então, vamos apresentar isso. Mas acho que dois anos é muito,

**Aurelio Saraiva:** Eu sozinho os ú é é que eu não tenho esse

**Igor Oliveira:** mas acho que pelo menos um histórico aí de 12 meses a gente pode trazer, cara.

**Aurelio Saraiva:** histórico ali assim, né? Mas tem que gastar todos os tickets que eu abro pro Paul deixa. Mas cara, eh, de vez em de vez em quando eu começo eu eh dá uma loucura em mim aqui assim e eu começo, cara,

**Igor Oliveira:** Da faina.

**Aurelio Saraiva:** não vou deletar esse negócio todo aqui. Vamos ver se causa de Vamos derrubar. causa state não. Beleza. Tem alguém usando?

**Igor Oliveira:** Ai, boa. Não, tá bom. Então, a que mostra esse número. Acho que não é pouco, né? 45 agora e sei lá quantas mões do ano já com certeza é um pedação aqui.

**Aurelio Saraiva:** Sim.

**Igor Oliveira:** Bem mais de%.

  
  

### **00:27:08**

  

**Aurelio Saraiva:** É, eu acho, eu acho que tem mais, tá? Porque assim, tem mais pessoas que pedem remoção de de de aplicações,

**Igor Oliveira:** Tem do dia a dia,

**Aurelio Saraiva:** tá?

**Igor Oliveira:** né?

**Aurelio Saraiva:** Meio pontualmente aí assim, tá? Deve surgir algumas também aí, tá? Eh, até porque como eu comecei a iniciativa, eu, cara, eu comecei disparar trad para um monte de gente questionando aplicações. Então, muita gente começou a abrir eh abrir remoção, que eu acompanho, né? Eh, também eu precisar abrir, tá? Então, por isso que é o o melhor local para pegar essa métrica é lá com Faldish, porque lá eles centralizam tudo, né? Só eles conseguem deletar a aplicação,

**Igor Oliveira:** Ecco. Vamos, vamos abrir um Atlético Jeff, me ajuda aí a falar com ele. Eu não sei o que pedir para ele.

**Aurelio Saraiva:** tá?

**Igor Oliveira:** Eh,

**Aurelio Saraiva:** Eu quer que eu abra,

**Igor Oliveira:** ah,

**Aurelio Saraiva:** eu abro.

**Igor Oliveira:** você ajuda se abrir eu, você e ele. Eu já tenho uma com ele já rolando para pr mf. Ele já me aproveita e toca aí também, cara. E aí, tá feito o slide. Para mim é um gráfico temporal de evolução e embaixo uma breed de desses dados aí, 145, 10 experimental e 252 produção. Me manda também aqueles dois eh tanto o esse esse portal aí e o e o outro que você tava mostrando no data d lá. Eu vou tentar também dar uma mergulhada.

**Aurelio Saraiva:** Não. Beleza, eu já te mando aí, então vejo se você tem acesso.

**Igor Oliveira:** Fechado, cara. Muito bom. Bom, acho que tem dois slides legais aqui pr gente fala dois ou três, sei lá, enquanto que a gente vai pôr no zelador. Mas e aí mesmo esquema, Aurélio, a gente vai trocando no Sim, no dia vamos junto. Eu vou te puxando ali, você traz a gente se complementa.

**Aurelio Saraiva:** Não, fechou. Então aí a gente fala tchau,

**Igor Oliveira:** Valeu, até mais.

**Aurelio Saraiva:** tchau, Igor.

**Igor Oliveira:** Boa noite,

**Aurelio Saraiva's Presentation:** Yeah.

  
  

### **A transcrição foi encerrada após 00:28:56**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr