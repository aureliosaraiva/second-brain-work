# ð Observações  

 jun. 2, 2026

## Fabio / Aurelio

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Fabio Margulies](mailto:fabio.margulies@creditas.com.br)

Anexos [Fabio / Aurelio](https://calendar.google.com/calendar/event?eid=MTltNnExbnM0OWltbjdvYWRhdGsxb205bXQgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/15D7b7YFbQ8Zh1mkc0Cr3BKgFg5vTj5-Ci3zKwELrBPo/edit?usp=drive_web&tab=t.qw6bpfxydkh6) 

  
  

### Resumo

A reunião abordou a integração de serviços via APIs e a otimização urgente do fluxo pós-originação.  
  
**Integração de serviços financeiros**  
A proposta central consiste em integrar ferramentas de gestão com parceiros via APIs para eliminar conciliações manuais. O sistema atual de pós-originação necessita de parametrização urgente para permitir flexibilidade operacional.  
  
**Desafios técnicos operacionais**  
Falhas na calculadora de juros impedem a correta amortização de parcelas antecipadas. A ausência de motivos para divergências em pagamentos causa recusas automáticas de arquivos nos sistemas parceiros.  
  
**Automação e securitização**  
Processos manuais de cessão de contratos limitam a agilidade operacional necessária para securitização. A automatização em nível de contrato individual viabilizará operações mais rápidas, substituindo fluxos baseados em arquivos.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Fabio Margulies\] Organizar Material: Organizar e compilar todo o material de mapeamento de fluxos e processos atuais e enviar para Aurelio Saraiva.
  - \[Fabio Margulies\] Gerar Arquivo Contexto: Gerar um arquivo de contexto em formato Markdown utilizando o histórico de trabalho no cloud e enviar para Aurelio Saraiva.
  - \[Aurelio Saraiva\] Sintetizar Fluxos: Sintetizar as informações recebidas do Fabio Margulies no cloud para compreender o fluxo do negócio e a esteira de pós originação.

  
  

### Detalhes

  - **Integração de serviços e gestão de carteira com EndBank**: Fabio Margulies discute a falta de priorização das operações de pós-originação e propõe uma mudança na abordagem com o EndBank. Em vez de criar registros de estoque separados que frequentemente geram conflitos, a sugestão é que o EndBank utilize as ferramentas de servicing da Creditas, atuando como se fosse um administrador de fundo. Isso permitiria que o EndBank consumisse informações diretamente via APIs para realizar suas rotinas contábeis e reportes, eliminando a necessidade de conciliações manuais constantes ([00:00:00](https://docs.google.com/document/d/15D7b7YFbQ8Zh1mkc0Cr3BKgFg5vTj5-Ci3zKwELrBPo/edit?ouid=108913238464406425154#heading=h.pp9rp8gykf70)).
  - **Importância estratégica do pós-originação**: Aurelio Saraiva e Fabio Margulies concordam que a área de pós-originação foi historicamente negligenciada e frequentemente vista como algo externo ao produto ou à responsabilidade das áreas de originação. Ambos reconhecem que o processo atual precisa mudar para uma responsabilidade compartilhada e que a necessidade de parametrização é urgente, visto que muitos fluxos atuais possuem regras fixas codificadas que impedem a flexibilidade necessária ([00:02:36](https://docs.google.com/document/d/15D7b7YFbQ8Zh1mkc0Cr3BKgFg5vTj5-Ci3zKwELrBPo/edit?ouid=108913238464406425154#heading=h.l513i5b6p89i)).
  - **Mapeamento de processos técnicos**: Para avançar com as integrações e resolver as ineficiências, é necessário realizar um mapeamento completo dos fluxos atuais. Fabio Margulies se compromete a organizar os materiais existentes sobre os processos, incluindo informações sobre os desafios enfrentados com parceiros como EndBank, Hangar e outros. Aurelio Saraiva utilizará ferramentas de nuvem para sintetizar esse conteúdo e compreender a fundo a esteira de pós-originação ([00:03:35](https://docs.google.com/document/d/15D7b7YFbQ8Zh1mkc0Cr3BKgFg5vTj5-Ci3zKwELrBPo/edit?ouid=108913238464406425154#heading=h.jsi2nfbz7wf8)).
  - **Desafios na conciliação de recebíveis**: Fabio Margulies ilustra as fricções operacionais com um exemplo prático: o EndBank espera um valor de R$ 100 para a baixa de uma parcela, mas a Creditas envia R$ 90 devido a descontos de negociações ou decisões judiciais. Como o sistema não informa o motivo da diferença, o arquivo é recusado. A proposta é simplificar a integração enviando arquivos que incluam o motivo da baixa, permitindo que o sistema parceiro valide a operação automaticamente em vez de retornar erros ([00:06:29](https://docs.google.com/document/d/15D7b7YFbQ8Zh1mkc0Cr3BKgFg5vTj5-Ci3zKwELrBPo/edit?ouid=108913238464406425154#heading=h.gje1zqmd67im)).
  - **Limitações da calculadora de juros**: Fabio Margulies destaca um problema técnico crítico na calculadora atual, que não separa corretamente a amortização dos juros ao antecipar parcelas a valor presente. O modelo atual de cálculo, que vem da originação, não ajusta a recomposição das parcelas restantes, o que causa divergências interpretativas com o EndBank e outros parceiros. Essa correção é essencial antes que qualquer integração seja concluída ([00:07:23](https://docs.google.com/document/d/15D7b7YFbQ8Zh1mkc0Cr3BKgFg5vTj5-Ci3zKwELrBPo/edit?ouid=108913238464406425154#heading=h.9p82j5htvqf8)).
  - **Gestão contábil e despesas**: Fabio Margulies menciona que, embora existam questões contábeis simples, como pagamentos de despesas que são de fácil resolução técnica, o cenário atual de integração prejudica a eficiência. O objetivo é que, ao melhorar as integrações com os fundos, esses problemas contábeis sejam resolvidos de forma natural ([00:09:12](https://docs.google.com/document/d/15D7b7YFbQ8Zh1mkc0Cr3BKgFg5vTj5-Ci3zKwELrBPo/edit?ouid=108913238464406425154#heading=h.4jnodlpzany5)).
  - **Estrutura de fundos e papel da Canastra**: Aurelio Saraiva busca esclarecimentos sobre o papel da Canastra no fluxo. Fabio Margulies explica que a Canastra atua como administradora para diversos fundos (como os fundos Auto 10, 11, 2 e 4), sendo responsável pela parte operacional de troca de arquivos, conciliação e execução de cessão. O gestor define as regras e o regulamento, enquanto o time de ALM (Asset and Liability Management), liderado por Lucas JPED, decide para qual fundo cada contrato será enviado, baseando-se na disponibilidade de caixa. O EndBank, por ser um banco, não exige essas figuras de gestor ou administrador, permitindo uma integração direta ([00:09:12](https://docs.google.com/document/d/15D7b7YFbQ8Zh1mkc0Cr3BKgFg5vTj5-Ci3zKwELrBPo/edit?ouid=108913238464406425154#heading=h.4jnodlpzany5)).
  - **Segurança de ativos e registro de CCBs**: Para a securitização e transferência de CCBs, Fabio Margulies detalha o uso de plataformas como CERC, ClickSign e a implementação da IDT. O processo envolve a transferência da CCB originada na SCD para o comprador (por exemplo, o fundo Auto 12), com essas plataformas garantindo a assinatura do termo de cessão e a transferência legal do lastro ([00:13:17](https://docs.google.com/document/d/15D7b7YFbQ8Zh1mkc0Cr3BKgFg5vTj5-Ci3zKwELrBPo/edit?ouid=108913238464406425154#heading=h.3e7jwst86ahg)).
  - **Evolução do processo e inversão de caixa**: Fabio Margulies descreve que o processo atual de cessão, que envolve seleção manual, geração de arquivos e envio por e-mail ou FTP, mudou pouco ao longo do tempo. Esta morosidade impede a implementação da "inversão de caixa". A automatização da cessão em nível de contrato individual permitiria processar lotes pequenos rapidamente, o que, na prática, eliminaria a necessidade de inversão manual de caixa e tornaria a operação muito mais ágil ([00:15:12](https://docs.google.com/document/d/15D7b7YFbQ8Zh1mkc0Cr3BKgFg5vTj5-Ci3zKwELrBPo/edit?ouid=108913238464406425154#heading=h.rwjbwfivqgzf)).
  - **Próximos passos e compartilhamento de contexto**: Fabio Margulies se compromete a organizar toda a documentação, incluindo a criação de um arquivo de contexto em Markdown para facilitar a leitura por ferramentas de nuvem, e enviar tudo a Aurelio Saraiva no dia seguinte. Esta ação visa acelerar o entendimento mútuo do fluxo completo e evitar semanas de trabalho manual para alinhar as definições do projeto ([00:17:02](https://docs.google.com/document/d/15D7b7YFbQ8Zh1mkc0Cr3BKgFg5vTj5-Ci3zKwELrBPo/edit?ouid=108913238464406425154#heading=h.g6c973wzinds)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=drH4I_oPkFHgN1R89BKNDxITOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 2 de jun. de 2026

## Fabio / Aurelio - Transcrição

### 00:00:00

   
**Fabio Margulies:** Bom dia. Desculpa o atraso.  
**Aurelio Saraiva:** E aí, Fábio, tudo bom? Tranquilo.  
**Fabio Margulies:** Tudo bem?  
**Aurelio Saraiva:** Atrasa 3  
**Fabio Margulies:** Tudo bem. Fico,  
**Aurelio Saraiva:** minutos.  
**Fabio Margulies:** fico feliz de ter essa conversa aqui, porque a gente tem muita dor aqui que confesso que ela não era nunca priorizada. Eu tenho até um papo com o Ricardo a semana que vem que eu tava falando assim: "Ricardo, eu não sei o que que a gente vai fazer daqui pra frente.  
**Aurelio Saraiva:** Угуm.  
**Fabio Margulies:** A gente não tido essas conversas de integração, mas olha a lista de dor que eu tenho para resolver comand, com canastra, com angá e e que eu não tenho o braço assim do jeito que que os squares são montados hoje, eu não sei como que eu resolvo." E eu queria deixar isso claro para ele, mas eu acho que a gente precisaria resolver tudo isso se a gente quiser integrar. Tem muita coisa que a gente precisa. E e uma ideia que que eu tive aqui com EndBank é por que o Endbank vai ter função sinc, por que que eles não usam servicing?  
   
 

### 00:01:33

   
**Fabio Margulies:** As nossas ferramentas daqui pra gente fazer toda a gestão da carteira deles lá.  
**Aurelio Saraiva:** Mm.  
**Fabio Margulies:** Eh, eu tô vendo juridicamente parece que é possível isso. A gente atuaria mais ou menos como um administrador deles, como de um fundo, né? Eh, então o que eles teriam que fazer é mais a governança disso.  
**Aurelio Saraiva:** Aha.  
**Fabio Margulies:** Então a gente faz as APIs para eles checarem, acompanhar a sessão, ver os estoques, ver as baixas, ver negociações, eh levar todos os dados que estão aqui pro Matera para eles poderem fazer eh eh fazer a rotina de eh contábil deles, fazer os reportes para Passen, ele já tem todo tudo isso construído, mas passa a consumir informação direto daqui. Mas não tem um meu estoque aqui vendo para lá, eles fazem todo o cálculo por trás e e e vem como que deveria ser o contrato e vão lá e criam um estoque que a gente tem que ficar o tempo inteiro combatendo para ver se tá  
**Aurelio Saraiva:** Sì. Eh,  
**Fabio Margulies:** certo.  
**Aurelio Saraiva:** essa essa parte toda aí de pós eh pós originação, né? É uma área que sempre foi ficada de lado, não acredita, né?  
   
 

### 00:02:36

   
**Fabio Margulies:** Uhum.  
**Aurelio Saraiva:** A gente nunca tratou ela da devida adesão, né?  
**Fabio Margulies:** Exatamente.  
**Aurelio Saraiva:** Eh, porque assim, sempre foi uma área que não é produto, sabe? Ou seja, é uma área que teoricamente foi vista como não é problema meu,  
**Fabio Margulies:** Uhum.  
**Aurelio Saraiva:** assim, como aconteceu, sabe, várias vezes, né? Tipo, auto não se importa. Buu como alto, né? Não se importava com com FOPS, né? Porque eu só queria saber de originar, mas depois que originou não era problema meu. E home é a mesma coisa, sabe? E assim vai, né? Só que o processo tem meio mudado ultimamente, né? Ou seja, é responsabilidade, responsabilidade de auto, né? Só o processo, inclusive pós também, né? Ou seja, meio que compartilhado, né? E aí eu acho que nesse ponto acho que a gente tá ganhando mais força nesse ponto aí, porque a gente não tem domínio, claro, de cara de fundinho ali, a gente tem coisa que tão regra hard no código, né, chumbada lá, né, não é parametrizável maioria, maioria das coisas.  
   
 

### 00:03:35

   
**Aurelio Saraiva:** A integração com com os fondos é precária, nem inexistente praticamente, né?  
**Fabio Margulies:** já.  
**Aurelio Saraiva:** Eh, parte contábil mais manual ainda, né? Então,  
**Fabio Margulies:** Uhum.  
**Aurelio Saraiva:** acho que a gente precisa agora eh organizar, né? Eh, eh, cara, mapear, mapear tudo que que realmente precisa, né? E aí é nesse ponto aí que aí eu queria ver ver contigo,  
**Fabio Margulies:** Ja.  
**Aurelio Saraiva:** né? Como é que a gente faz para mapear tudo que a gente tem, né? O que que a gente precisa, né? E do ponto de vista técnico, eu consigo ali, né? Mas eh eu acho que tem muita coisa em processo complicado,  
**Fabio Margulies:** Eu  
**Aurelio Saraiva:** né? E aí eu tenho essas outras empresas que você comentou, né? Cara, eu tenho NBank, eu tenho Hangar, tenho outras aí, né, envolvida,  
**Fabio Margulies:** tenho, eu ten assim,  
**Aurelio Saraiva:** né?  
**Fabio Margulies:** entendendo que isso vira uma prioridade creditas e de que de fato vai paraa frente, eu posso pegar um recurso aqui do do meu time de BP para falar assim: "Pessoal, isso aqui assim no médio prazo vai de fato transformar como a gente trabalha aqui nessa parte aqui de sessão, conciliação, integração com fundos, vai ter impactos enormes em controladoria.  
   
 

### 00:04:46

   
**Fabio Margulies:** Então eu dedico um um recurso só pra gente olhar para isso. A gente já tem muita coisa mapeada em nível de atividade. Eh, eu tenho que ver se a gente tem algum material que fique mais claro o fluxo. É porque a gente fez, eu eu não sei se o modelo que a gente fez no mapeamento é o melhor pra gente conseguir enxergar isso que talvez a gente precisa enxergar agora,  
**Aurelio Saraiva:** Угуm.  
**Fabio Margulies:** tá? Mas eu eu preciso sentar agora aqui com o time e aí eu posso de repente marcar um papo com você eh amanhã na a quinta-feira não, né? A gente não trabalha. Eh, ou de repente na segunda-feira assim, só falo, putz, só vou me organizar, se quiser eu compartilho. Ó, eu tenho o que eu tenho agora é isso aqui.  
**Aurelio Saraiva:** Uhum.  
**Fabio Margulies:** Se você quiser dar uma olhada,  
**Aurelio Saraiva:** Não, cara. Se quiser, manda tudo que você tiver aí.  
**Fabio Margulies:** porque você joga no cloud e vê o que que ele te  
**Aurelio Saraiva:** Eh, eu vou colocar no cloud e tentar sintetizar alguma coisa para eu compreender.  
**Fabio Margulies:** trai.  
   
 

### 00:05:33

   
**Aurelio Saraiva:** Enquanto isso, aí você vai fazendo os outros mapeamento que você achar necessário, né? Mas por enquanto para mandar tudo que você tem que eu tento sintetizar aqui, né?  
**Fabio Margulies:** Mas, mas por  
**Aurelio Saraiva:** Porque por agora eu preciso entender um pouco mais de fluxo do negócio, né? Porque não tá claro para mim, né? O que que o o que que essa esteira contínua pós originação,  
**Fabio Margulies:** exemplo,  
**Aurelio Saraiva:** né? OK, né? Eu sei que tem ali o onboarding, eu sei que tem ali o processo de eh de sessão, né? Tem o processo de a aquela parcela a gente paga ali assim, notifica o fundo, né? Eh, mas ou seja, mas isso aí eh na minha pela conversa, né? Isso é uma um fragmento do do problema,  
**Fabio Margulies:** É, não,  
**Aurelio Saraiva:** né?  
**Fabio Margulies:** porque o que onde que vai tá o problema? Você tentar, vou dar um exemplo simples aqui. A gente eh eh a gente tá esperando o o Endbank tá esperando que ele vai receber R$ 100 para baixar uma parcela. E aí a gente vai lá e faz o quê?  
   
 

### 00:06:29

   
**Fabio Margulies:** Manda um kinab para baixar por R$ 90 aquela parcela. Que que ele faz? Recusa. Ué, é para 100. Ah, por que que foi 90? Porque pode ter acontecido uma decisão judicial. ou no grosso das vezes é uma negociação porque tava em atraso, né? Então você abateu multa, juro, não sei o quê. Então você foi por 90. Que que acontece? Manda o arquivo, o arquivo ele retorna como erro e volta e tipo, volta por e-mail isso. E que que vai acontecendo? Vai acumulando. Você não tem tempo de conseguir olhar tudo que vai acontecendo. Como que a gente resolver isso de um jeito simples? manda um arquivo com o motivo da baixa. Questão falando assim, eh, essa baixa vai acontecer em 90 de R$ 90 por R$ 90 e não por 100, porque foi um desconto que a gente deu. A gente peg fala assim: "Beleza, eu sei que foi um desconto, não foi um erro ou foi uma decisão judicial,  
**Aurelio Saraiva:** Угуm.  
   
 

### 00:07:23

   
**Fabio Margulies:** eu só vou acatar". Então, assim, você você começa a ter todos os problemas de exceção, né? Porque as regras elas não tão claras. As regras, elas até podem existir. A gente tem as marcações, mas elas não são de fato, elas de fato não acontecem na prática. Eh, eh, eh, outros pontos, a gente, ah, a gente vai se integrar combank, tudo bem, eh, eles vão usar servicin aqui, tudo bem, mas a nossa calculadora, ela não atende as necessidade de um banco, por a gente precisa ter a quebra de principal e juros. Hoje a nossa a a principal juros da que a gente segue, ele é chumbado que vem de originação. A gente não faz, depois se quiser eu posso te mostrar exemplo e te explicar mais no detalhe,  
**Aurelio Saraiva:** tá falando da eh separar a motorização do do da composição do juro,  
**Fabio Margulies:** mas que que acontece é né? Porque quando a gente antecipa uma parcela,  
**Aurelio Saraiva:** né?  
**Fabio Margulies:** que que você faz? Tem uma contrato de home é mais claro, você tem uma parcela de 50.000 e aí você vai ter eh 49.000 de amortização e 1000 de juros.  
   
 

### 00:08:22

   
**Fabio Margulies:** A última parcela. Quando você traz valor presente, traz para hoje, ela vai virar uma parcel de R$ 1.000, dos quais são R$ 900 de amortização e 100 de juro. Daí o Bank lê lá e fala assim: "Ué, então significa que nessa parcela aqui você tá dando desconto de principal". Falo: "Não, não tô dando desconto de principal. É que a forma como eu calculo aqui é diferente. Eu trago a traga a valor presente,  
**Aurelio Saraiva:** Mhm.  
**Fabio Margulies:** depois eu eh eh eh eu eu trago eu trago parcela, eu vou calculando parcela parcela. Presidente, quando eu faço isso, eu deveria ajustar a recomposição das outras parcelas quando tem de amortização e quando tem de juros. A gente não faz isso. Isso não é um negócio vivo. É um problema que a gente sabe que tem, mas que a gente ainda não atacou. Então, pô, pra gente fazer essa integração, eles usarem a nossa calculadora, a gente tem que corrigir isso, tá? Então são são vários probleminhas,  
**Aurelio Saraiva:** Mhm.  
**Fabio Margulies:** mas eu eu vou tentar te dar um desenho de tudo como acontece nessa integração.  
   
 

### 00:09:12

   
**Fabio Margulies:** E se a gente tem integrações muito boas nos fundos e e para, eu acho que a questão contábil lá do time da Karina, da Maria acaba se resolvendo naturalmente. Óbvio, tem uma outra coisa aquele negócio, pagamento de despesa, sabe? aqueles pagamentos fal,  
**Aurelio Saraiva:** M.  
**Fabio Margulies:** pô, ontem eu tava discutindo com a cana pelo amor de Deus, cara, isso aqui é ridículo. É a coisa mais simples do mundo resolver é um problema, né? Tem tem algumas coisas, obviamente, mas mas eu vou tentar te trazer um desenho melhor aqui.  
**Aurelio Saraiva:** Tá legal. Mas, ô, Fábio, deixa eu pegar um outro, uma outra compreensão, tá? Eh, para mim não tá um pouco claro onde que entra a canastra no nosso fluxo, né? Porque assim, eh, eu tenho ali a eu tenho os fundos ali, ou seja, eu tenho vários fundos lá para que quando chega um monte de contrato lá de consignado e de de alta, tá? Aí, eh, dentro do processo que que a gente tava olhando no passado ali, né, o time fica fazendo assim: "Nar, esses contratos vão pro fundo XPTO, esses contratos vão pro fundo eh Y, esse contrato vai por outro fundo, né?  
   
 

### 00:10:10

   
**Fabio Margulies:** Угуm.  
**Aurelio Saraiva:** E meio que seleciona esses contratos e vão fazendo eh a venda desse desses contratos aqui." E aí pegava, gerava os arquivos de KNAB, né? E mandavam por e-mail ou mandava via eh por FTP, para algum local, né? Para isso aí, tá? Ou seja, até hora, pelo que eu entendi, a gente mandava essas informações diretamente pros fundos, né? Aí, eh, o ponto é onde que entra a canasta aqui. A canasta deveria intermediar essas comunicações com fundo.  
**Fabio Margulies:** É, na verdade assim,  
**Aurelio Saraiva:** Oh.  
**Fabio Margulies:** o fundo em si ele ele não faz nada sozinho. Então, todo fundo ele tem duas figuras por trás, um gestor e um administrador. toda a parte operacional de troca de arquivo, eh, de conciliação, de execução de uma sessão, ela acontece sempre com o administrador. Então, a gente falou lá, eu tenho o 10 e auto 11, tempos dois e tempos 4. Para todos esses casos, o administrador desses fundos é a Canastra. Então, toda essa integração que a gente faz é com a Canastra, tá?  
   
 

### 00:11:22

   
**Fabio Margulies:** Então, ah, e que que o gestor faz? do gestor é responsável eh pelas regras do que vai acontecer, por negociações que podem ter que acontecer, eh por definir o regulamento, né? Então, eh e ele precisa de fato ir acompanhando e fazendo a gestão de que tudo que vocês estão fazendo aí tá certo ou não tá. Então eles têm que ter essa visibilidade. Então, eh, eh, é, é aí que entra a canastra, como pode entrar a Angá, como pode entrar um da Coval, né? E tem alguns outros. Eu posso até te mandar o o desenho eh de quais são todos os fundos que a gente tem,  
**Aurelio Saraiva:** Угуm.  
**Fabio Margulies:** qual que é o administrador, qual que é o gestor de cada um deles. Eu tenho isso acho que já desenhado no Miro, inclusive para você ver a quantidade de coisa que acontece, né? Então, e aí você tem hoje originações de auto que a gente faz,  
**Aurelio Saraiva:** Угу.  
**Fabio Margulies:** a gente normalmente manda direto pro fundo final, que são os auto 10, 11 e 12. Então, origina no ECD, registra na CERC, manda pros autos. Tudo que é consignado a gente passa pelo tempos para depois mandar para o endank,  
   
 

### 00:12:13

   
**Aurelio Saraiva:** Угу.  
**Fabio Margulies:** porque hoje consignado a gente só manda para bank. Mas que pode acontecer? Ah, estamos sem caixa no fundo, nos autos. Putz, então temos que mandar pro endank. Então a gente vai mandar pro tentos e mandar pro end. Por quê? Endbank a gente cobra ágil, né? Então aí você já vê o arquivo de sessão que a gente manda pros autos já é diferente do que a gente manda probank, porque tem que ter coluna de de ág. Inclusive a gente tem dezenas de arquivos diferentes, tá? Porque os cada fundo é de um jeito diferente, né? Que é uma loucura. Então o caminho que o contrato vai fazer, ele é definido pelo pelo time do Lucas JPED lá de ALM, porque a gente vai fazendo, eles vão fazendo a gestão do caixa e ver onde que você tem que mandar. Inclusive, assim, a gente fala assim: "Pô, no futuro a gente deveria fazer isso com o agente". Ele entende qual que é a regra de prioridade, vê como que tá o caixa de cada um. Ou você parametriz assim: "Putz, essa semana tem que ser assim".  
   
 

### 00:13:17

   
**Fabio Margulies:** Você parametriza, tipo, vai originando e vai mandando,  
**Aurelio Saraiva:** Uhum.  
**Fabio Margulies:** sabe? Eu, a verdade é,  
**Aurelio Saraiva:** Eu também não.  
**Fabio Margulies:** eu não deveria existir aqui, tá? Mas, mas vai demorar anos pra gente sair daqui. Esse esse que é o ponto. Então,  
**Aurelio Saraiva:** Угуm.  
**Fabio Margulies:** a gente tem que conseguir executar isso aqui para conseguir sair. Eh, mas mas então então é isso. O administrador ele entra dessa forma. O endbank não tem administrador nem gestor porque é um banco, não precisa dessa figura, tá? Eh, então a gente faz tudo direto com o Andbank, tá? Mas aí entra, por exemplo, CERC, né? Aqui a gente tem que registrar as operações da CERC. Eh, a gente precisa, hoje a gente tem a Click Sign que faz isso,  
**Aurelio Saraiva:** Угу.  
**Fabio Margulies:** mas que é a plataforma de security, né? Mas a gente precisa precisa ter essa figura que é quem? É uma plataforma terceira que vai pegar a CCB que foi originada na SCD e vai transferir ela pro pro novo criador que é o Auto 12, por exemplo.  
   
 

### 00:14:15

   
**Fabio Margulies:** Então essa via negociável, ela vai de uma plataforma para outra, ela vai fazer a secretização desse eh eh eh a gestão desse lastro, né, e fazer a assinatura do termo.  
**Aurelio Saraiva:** Sì.  
**Fabio Margulies:** Então tem esse componente aí também que entra nessa brincadeira toda. Como que funciona o fundo comprador? Manda paraa idt ou para ClickSign. A gente ainda tá tá implementação a IDT. Fal assim: "Quero comprar essas CCBS". Ela vai pegar a CCB 1 2 e 3 e vai falar assim: "Essas CCBs eu tô comprando dá SCD". Aí vai checar na SD. CCB1 2 e3 existe. Existe. Ah, tá bom. Então eu vou fazer a transferência. No que vai fazer a transferência? gera um termo de sessão com todas as informações que precisa, as partes assinam e ela transfere isso para lá. Então, tem tem tudo isso. Eh, tô pensando aqui como que a gente consegue te dar um desenho macro assim pra gente começar e quais as plataformas que a gente usa. Já temos bastante coisa disso, só preciso me organizar um pouquinho aqui, tá?  
   
 

### 00:15:12

   
**Aurelio Saraiva:** Tá legal. Não, legal. É assim, eh, assim,  
**Fabio Margulies:** Да.  
**Aurelio Saraiva:** eh, em em tese eu sei, eu sei mais ou menos como é que funciona, tá? Eu tô querendo dar uma repassada realmente, né, para ver se realmente o meu entendimento de todo esse fluxo realmente tá certo, né, ou se não se perdeu ao longo do tempo ali, né, tipo com novas novos processos em si, tá? Mas eu acho que é legal aí a gente dar uma uma repassada aí, né?  
**Fabio Margulies:** O processo ele é bem parecido com o que era no passado,  
**Aurelio Saraiva:** Eh,  
**Fabio Margulies:** assim, ele teve pouca evolução, essa que é a verdade. Teve um ajuste ou outra, alguma evolução ou outra, mas o conceito permanece permanece o mesmo,  
**Aurelio Saraiva:** Uhum.  
**Fabio Margulies:** tá? Eh, definição manual de para onde a gente manda, gera um arquivo, aí o arquivo vai por e-mail ouf SSTP,  
**Aurelio Saraiva:** Mhm.  
**Fabio Margulies:** né? Então você coloca lá, eh, o fundo vai pegar e aí o administrador vai processar. Se processar bonito, aí vai chegar uma, vai assinar o termo de sessão e aí depois tem a transferência do recurso para fazer a liquidação.  
   
 

### 00:16:11

   
**Fabio Margulies:** Isso acontece,  
**Aurelio Saraiva:** Uhum.  
**Fabio Margulies:** tá? E,  
**Aurelio Saraiva:** Não, legal.  
**Fabio Margulies:** e, e, e é  
**Aurelio Saraiva:** Porque eh porque esse tema são eh eu acho que é importante para aquele assunto que aquele programa que a gente a  
**Fabio Margulies:** isso.  
**Aurelio Saraiva:** gente no final a gente não conseguiu priorizar, né,  
**Fabio Margulies:** Automatização de sessão.  
**Aurelio Saraiva:** que é a inversão de caixa, né, tipo porque assim,  
**Fabio Margulies:** a gente esse esse  
**Aurelio Saraiva:** se se eu não tenho se eu não tenho todos esses processos aí automatizado,  
**Fabio Margulies:** aí  
**Aurelio Saraiva:** validado, né, eh com vários guardi de forma automatizada ou o máximo automatizado possível, né, eu não vou conseguir nunca fazer o processo de inversão de caixa.  
**Fabio Margulies:** é a inversão de caixa no fim, se a gente automatiza muito e e consegue fazer operação muito rápida, porque o ponto é se eu consigo fazer a sessão no nível individual, contrato a contrato com liquidações, eh, não precisa ser uma a uma, mas ser A cada meia hora eu não preciso nem inverter isso.  
**Aurelio Saraiva:** Aham. Sim. É aí que tá, porque eu consigo fazer de eh em lote pequeno,  
   
 

### 00:17:02

   
**Fabio Margulies:** Girar muito rápido.  
**Aurelio Saraiva:** né? Eu vou pegando lote pequeno e vou mandando automatizado, né?  
**Fabio Margulies:** Isso. Isso. Então, então você nem precisa fazer essa inversão maluca que era putz, que talvez a gente que fazer. Então, mas a gente vai demorar muito para chegar lá se a gente não parar e fizer essas integrações. Eu sei que a gente poderia fazer um processo maravilhoso sem integração. Ele poderia funcionar muito melhor, mas se você vai evoluir e fazer o negócio ficar melhor, eh, já integra, né,  
**Aurelio Saraiva:** Com  
**Fabio Margulies:** para para ser mais simples, né?  
**Aurelio Saraiva:** certeza.  
**Fabio Margulies:** Mas, mas é isso. Acho acho que tem bastante discussão. Eu vou pegar aqui tudo que eu tenho.  
**Aurelio Saraiva:** Tá bom.  
**Fabio Margulies:** Eh, eu acho que amanhã de manhã, porque hoje eu tô com a agenda bem ferrado, tenho ainda o comitê amanhã que eu tenho que acabar de preparar aqui e e aí eu compartilho com você tudo.  
**Aurelio Saraiva:** Tá bom, fechou. e tal. Tudo que você puder apanhar aí me manda que eu eu tento vou sintetizar  
   
 

### 00:17:52

   
**Fabio Margulies:** Pode ser isso. Isso. Am, amanhã com certeza eu já te mando bastante coisa.  
**Aurelio Saraiva:** aqui.  
**Fabio Margulies:** Eu só vou tentar deixar mais organizadinho para você poder jogar isso no no cloud lá e e conseguir pegar mais contexto e ter de uma forma mais visual. Mas eu já tenho bastante coisa mesmo no cloud aqui. Já tenho feito várias coisas com esse contexto que ele tem aqui  
**Aurelio Saraiva:** Uhum. Legal. Dá para você,  
**Fabio Margulies:** já.  
**Aurelio Saraiva:** eu acho que consegue pedir para ele gerar um arquivo de contexto completo para ser utilizado em outro por outra pessoa. Então você pode pedir para ele gerar um arquivo também se você quiser,  
**Fabio Margulies:** Não,  
**Aurelio Saraiva:** sabe? Você manda tudo que você tem, né?  
**Fabio Margulies:** sim.  
**Aurelio Saraiva:** E se você tem uma sessão com o cloud rodando já com tudo isso, pede para ele gerar um um arquivo de contexto em MarkD, né, ou em qualquer coisa. Eh, e aí você me passa também, porque aí eu pego todo que você trabalhou de contexto  
**Fabio Margulies:** Ah, tá bom. Boa. Vou vou vou vou vou parar para fazer isso,  
**Aurelio Saraiva:** também.  
**Fabio Margulies:** então. E aí eu pego e te mando e te mando todo o contexto que eu puder aqui para para facilitar. Nossa, imagina isso aqui. A gente ia ficar semanas e semanas trabalhando em cima disso.  
**Aurelio Saraiva:** Passa baixado,  
**Fabio Margulies:** Meu Deus do céu.  
**Aurelio Saraiva:** né?  
**Fabio Margulies:** Hoje vai ser muito mais simples. Mas beleza, Aurélio, eu te mando tudo, tá? Mas a gente já tem um bom caminho de partida.  
**Aurelio Saraiva:** Tá bom.  
**Fabio Margulies:** Isso eu posso te garantir, tá? Que eu acho que vai acelerar bastante aqui, tá?  
**Aurelio Saraiva:** Fechou, então.  
**Fabio Margulies:** Valeu, cara. Obrigado. Tchau. Tchau.  
   
 

### A transcrição foi encerrada após 00:19:20

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr