# **ð Observações**  

 nov. 24, 2026

## **Reunião em 24 de nov. de 2026 às 18:48 CET**

Registros da reunião [Transcrição](https://docs.google.com/document/d/1EHobUA9wYNfDFKjQcCzkUbRs4G8qzdUE2cJsbZmOKCI/edit?usp=drive_web&tab=t.6rcdyh325nzw) 

  
  

### **Resumo**

Revisão de testes AB em repositórios definiu estratégia gradual e priorizou o sistema CTOC.  
  
**Estratégia de Testes AB**  
A ausência de gerenciamento de flags dificulta validações seguras em aplicações internas. A equipe sugeriu rebaixar o risco para o nível 3 no sistema CTOC.  
  
**Escalonamento em Aplicações Críticas**  
A remoção de validação humana em sistemas Tier 1 apresenta riscos financeiros severos. O escalonamento deve ocorrer de forma gradual priorizando aplicações menores.  
  
**Travamento de Ferramenta TypeSafe**  
A liberação de testes parciais é inviável exigindo a adoção do sistema TypeSafe. A ferramenta está travada por pendências jurídicas aguardando aprovação.

  
  

### **Decisões**

## **Alinhada**

  - **Diretriz para testes iniciais no repositório CTOC** Os participantes alinharam realizar a validação inicial de testes de harness no repositório CTOC, rebaixando sua classificação de tier para permitir maior autonomia com menor risco operacional.
  - **Escopo de liberação restrito ao repositório inteiro** Ficou acordado que a liberação de automação e rebaixamento de tier deve ser feita por repositório inteiro, uma vez que não é tecnicamente viável aplicá-la apenas a frações isoladas.

  
  

### **Próximas etapas**

  - \[Marcos Masuchi\] Reclassificar CTOC: Solicitar a reclassificação do repositório CTOC para tier 3 com André e Vinícius Fragali para permitir o teste de autonomia.
  - \[Marcos Masuchi\] Validar plano: Conversar com Ricardo para validar a estratégia de testes no repositório CTOC.
  - \[Marcos Masuchi\] Liberar ferramenta: Entrar em contato com Camila ou o time responsável para destravar a contratação do modelo Type Safe junto ao jurídico.

  
  

### **Detalhes**

**Classificação de Tiers e Estratégia para Testes AB em Repositórios**: Aurelio Saraiva e Marcos Masuchi discutiram a ausência de gerenciamento de flags e de interfaces com clientes em aplicações internas e portais críticos, o que dificulta a validação por testadores ([00:00:12](https://docs.google.com/document/d/1EHobUA9wYNfDFKjQcCzkUbRs4G8qzdUE2cJsbZmOKCI/edit?ouid=108913238464406425154#heading=h.xxt0ruwvwv03)). Para viabilizar testes autônomos com menor risco, Aurelio Saraiva sugeriu rebaixar a classificação de risco da aplicação, aumentando o número do tier para o nível 3, patamar que permite merges automáticos ([00:01:14](https://docs.google.com/document/d/1EHobUA9wYNfDFKjQcCzkUbRs4G8qzdUE2cJsbZmOKCI/edit?ouid=108913238464406425154#heading=h.17xp324s55e9)). Embora tenham considerado inicialmente o portal logístico, Marcos Masuchi propôs direcionar a iniciativa para o CTOC por apresentar menor relevância de negócios ([00:01:58](https://docs.google.com/document/d/1EHobUA9wYNfDFKjQcCzkUbRs4G8qzdUE2cJsbZmOKCI/edit?ouid=108913238464406425154#heading=h.kq5pk14dn6xy)). Diante disso, Marcos Masuchi validará a ideia com Ricardo e abrirá uma discussão no Slack com André e Vinícius Fragali para avançar com a implementação no CTOC ([00:02:59](https://docs.google.com/document/d/1EHobUA9wYNfDFKjQcCzkUbRs4G8qzdUE2cJsbZmOKCI/edit?ouid=108913238464406425154#heading=h.2m5jyoarrwxj)) ([00:05:48](https://docs.google.com/document/d/1EHobUA9wYNfDFKjQcCzkUbRs4G8qzdUE2cJsbZmOKCI/edit?ouid=108913238464406425154#heading=h.s87vbwcf4m1p)).

-----

**Escalonamento Gradual e Riscos em Aplicações Tier 1**: Marcos Masuchi e Aurelio Saraiva abordaram os desafios de remover a validação humana em testes AB em repositórios de alto risco e aplicações Tier 1 ([00:03:44](https://docs.google.com/document/d/1EHobUA9wYNfDFKjQcCzkUbRs4G8qzdUE2cJsbZmOKCI/edit?ouid=108913238464406425154#heading=h.d25e4vnevbk0)). Aurelio Saraiva pontuou que aplicações altamente críticas, a exemplo do LDF form de auto acquisition, apresentam riscos severos de prejuízos financeiros em conversões de marketing caso falhas ocorram durante a madrugada e só sejam detectadas no dia seguinte. Diante disso, Aurelio Saraiva e Marcos Masuchi concordaram que o escalonamento deve ocorrer de forma gradual, priorizando aplicações menores, a área logada, o B2B e etapas específicas de lead antes de avançar para sistemas mais críticos ([00:04:48](https://docs.google.com/document/d/1EHobUA9wYNfDFKjQcCzkUbRs4G8qzdUE2cJsbZmOKCI/edit?ouid=108913238464406425154#heading=h.6wb5nmz3iyoe)).

-----

**Restrições em Repositórios e Travamento de Ferramenta de Classificação de Risco**: Aurelio Saraiva explicou que a liberação de testes parciais em repositórios como o portal logístico é inviável no momento, sendo necessário liberar o repositório inteiro. Para contornar essa limitação estrutural, Aurelio Saraiva informou que está desenvolvendo o sistema de classificação de risco de PR chamado TypeSafe, que operará em shadow mode em duas a três semanas ([00:06:40](https://docs.google.com/document/d/1EHobUA9wYNfDFKjQcCzkUbRs4G8qzdUE2cJsbZmOKCI/edit?ouid=108913238464406425154#heading=h.gygtmmmdldg2)). No entanto, a adoção do TypeSafe está travada há cerca de duas semanas em decorrência de pendências contratuais e jurídicas sob a responsabilidade de Juliana Campos e Thiago ([00:07:35](https://docs.google.com/document/d/1EHobUA9wYNfDFKjQcCzkUbRs4G8qzdUE2cJsbZmOKCI/edit?ouid=108913238464406425154#heading=h.y882q87gwnf5)). Para destravar o processo, Marcos Masuchi se comprometiu a falar com Camila para acelerar a aprovação junto ao time de compras e jurídico, visto que a ferramenta é essencial para destravar a engenharia ([00:08:39](https://docs.google.com/document/d/1EHobUA9wYNfDFKjQcCzkUbRs4G8qzdUE2cJsbZmOKCI/edit?ouid=108913238464406425154#heading=h.tds5xzw2n0vl)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=-xebMC5RFVdQ7zz6-FzQDxIOOAIIigIgABgDCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 24, 2026

## **Reunião em 24 de nov. de 2026 às 18:48 CET - Transcrição**

### **00:00:12**

  

**Marcos Masuchi:** Fala.

**Aurelio Saraiva:** E aí, mas resolve isso,

**Marcos Masuchi:** Bora. Já mata agora.

**Aurelio Saraiva:** então. Eh, pera aí, cadê você que eu perdi a sua janela? Ach eh então o ponto, cara, é que assim o o o testador ali, né, ele trabalha muito com, né, a minha visão, com eh interface com cliente. Se não tiver interface com cliente,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** não tem o que testar, sabe? Não tem como gerar testa B, né? As aplicações elas não usam flexit e outras coisas assim, sabe?

**Marcos Masuchi:** mesmo mesmo aplicação interna, tipo portal, operações, esse tipo de coisa.

**Aurelio Saraiva:** Nenhuma delas usa flagmit. E elas não são tier 3, né? Elas são tier e pelo contrário, né? Elas são mais críticas do que algumas interfaces do cliente, né?

**Marcos Masuchi:** Sim, sim, sim.

**Aurelio Saraiva:** Porque,

**Marcos Masuchi:** Perfeito. É.

**Aurelio Saraiva:** entendeu? Então, esse que é o ponto que isso que eu tô na dúvida, cara, que assim, basicamente a gente não tem eh eh aplicações, né, nesse nível, sabe?

  
  

### **00:01:14**

  

**Aurelio Saraiva:** Eh, assim, o que dá o que dá para fazer, sabe? Eh, se se o time de B2B ou o time de Autof quis é rebaixar o nível da aplicação que tá com cliente, né? Só fazendo isso aí,

**Marcos Masuchi:** Um repole só.

**Aurelio Saraiva:** eles assim eles podem eles podem pegar isso,

**Marcos Masuchi:** Tipo fazer um rep. Rebaixa o nível de um rapo só.

**Aurelio Saraiva:** eles podem pegar aquele rep ali app, né, que você tava testando, acho que é isso,

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** que é no portal logístico.

**Aurelio Saraiva:** É, eles podem rebaixar isso para um tier 3, tá? Eh, e aí beleza, né? Aí o time assume o risco, né?

**Marcos Masuchi:** É,

**Aurelio Saraiva:** Se se surgiu ou se,

**Marcos Masuchi:** mas aí o que seria melhor fazer em sítio? Sim, então,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** eh,

**Aurelio Saraiva:** Aí eu aí só tem que ver um cenário que que tem menos impacto aí,

**Marcos Masuchi:** pega o negócio. É,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** porque ao fim, não, né,

  
  

### **00:01:58**

  

**Aurelio Saraiva:** É.

**Marcos Masuchi:** cara, um negócio grande. Mas é, então seria assim a ideia. a gente pegaria um repositório, ao invés de fazerem em portal logista, faria em CTOC, que é um business com pouca relevância pra gente e e podemos tomar um pouco mais de risco. Aí teria que rebaixar o rebaixar a a o tier ele e ele iria para tier um, certo?

**Aurelio Saraiva:** Não. E eh é que o rebaixar,

**Marcos Masuchi:** É aumentar aumentar é o

**Aurelio Saraiva:** na verdade, é escala é escala BCG.

**Marcos Masuchi:** contrário. É o contrário.

**Aurelio Saraiva:** É escala BCG.

**Marcos Masuchi:** Não, tá bom.

**Aurelio Saraiva:** Você rebaixa aumentando o número,

**Marcos Masuchi:** Fechou.

**Aurelio Saraiva:** tá? Porque assim, eh eh porque assim, tudo hoje que toca toca o cliente, né, nenhum nada disso aí é considerado tier 3, né, eh, então tudo acaba sendo tier e o que a gente tem liberando, liberando merge automático, né, é o só o tier o tier 3, né? Então assim, o o cenário mais rápido para você conseguir testar e validar o negócio mais autônomo aí com menos risco, né?

  
  

### **00:02:59**

  

**Marcos Masuchi:** Vai rebaixar.

**Aurelio Saraiva:** é o time é o time e rebaixando a classificação, né, eh, de uma aplicação de baixo risco para você conseguir testar essa autonomia, tá?

**Marcos Masuchi:** Vamos. Com quem eu falo? Coloco você na conversa.

**Aurelio Saraiva:** Ah, cara, se quiser abrir uma trad ali assim, mas eu acho que tá com Vanesson, né?

**Marcos Masuchi:** Verson tá de férias aí. É, é o André e o Vinícius Fragali.

**Aurelio Saraiva:** E se quiser abrir ali e uma tradhos,

**Marcos Masuchi:** Tá bom.

**Aurelio Saraiva:** comigo também.

**Marcos Masuchi:** Mais mais fácil assim que, né?

**Aurelio Saraiva:** Isso, isso. Acho que não precisa ser. Ah, tá.

**Marcos Masuchi:** Tá.

**Aurelio Saraiva:** Quer assim que é isso?

**Marcos Masuchi:** É,

**Aurelio Saraiva:** Melhor.

**Marcos Masuchi:** a gente faz por a gente faz por Slack. É.

**Aurelio Saraiva:** Sim, sim.

**Marcos Masuchi:** Aí depois e e depois vai ter a questão de resolver para escalar no futuro,

**Aurelio Saraiva:** Rápido.

**Marcos Masuchi:** né? que aí sim que é o que você tá que você tá estudando, como que liberaria isso. Aí tem a discussão quando vai tá maduro, beleza?

  
  

### **00:03:44**

  

**Aurelio Saraiva:** Aham.

**Marcos Masuchi:** Imagina travou,

**Aurelio Saraiva:** Ah, deu uma travada e eu não escutei você.

**Marcos Masuchi:** car. Não, eu só ia te falar assim, o tem tem um tem um ponto que é eh estar maduro, que é o que você colocou, acabou de começar, concordo com você, não tô acabou de nascer o negócio. Aí imagina quando ele tiver maduro e o harness funcionar, a gente decidir escalar. Aí precisa ter uma solução para mesmo nos repositórios que tem mais risco você tirar essa essa validação humana pelo menos no nesses harness de teste AB que a o um da um dos do potências desse assunto é isso, né? Você conseguir testar uma série de de testes no mesmo dia, na mesma semana. Tem uma solução para isso, Orá? Você tá buscando isso?

**Aurelio Saraiva:** Eh, sim, tô buscando uma solução para isso, pra liberar isso para projeto Tier 2 em si, né? Eh, só que ainda a a gente ainda tem riscos aí ainda, tá? Tem outros tiers, como por exemplo TI1, tá? Aplicações TI um são altamente críticas pro pro negócio, né?

  
  

### **00:04:48**

  

**Aurelio Saraiva:** Então, por exemplo, eh eh LDF form de auto de acquisition, tá? É uma aplicação TI1, cara. Se o se o agente fizer alguma coisa de madrugada e o negócio quebrar ali, né, a gente só vai ver no dia seguinte, muitas vezes, dependendo do monteamento. Por quê?

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Então, eh, dá pra gente liberar para alguns cenários ainda, mas ainda existe aplicações mais críticas que ainda vão precisar de mais maturação do processo, né, pra gente conseguir liberar mais coisas, né, mas assim, mas eu acho que dá para escalar em outras aplicações menores, sabe? E tem relevância também bastante,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** né,

**Marcos Masuchi:** Uhum.

**Aurelio Saraiva:** gente aprender.

**Marcos Masuchi:** Beleza,

**Aurelio Saraiva:** É muito mais é é muito mais pelo risco.

**Marcos Masuchi:** eu vou mandar mensagem para eles.

**Aurelio Saraiva:** Então, a gente tem que escalando eh conforme aos poucos, né? Tipo, cara,

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** tem projetos que são são realmente eh pode gerar um

**Marcos Masuchi:** sim,

**Aurelio Saraiva:** prejuízo grande, principalmente no que toca no principalmente no que toca marketing de o time de marketing,

  
  

### **00:05:48**

  

**Marcos Masuchi:** não, com certeza.

**Aurelio Saraiva:** né? Conversão, né, cara? Imagina só em GTA lá 2 milhões no num dia lá e assim o LF quebrou no dia seguinte,

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** né? Eu perdi 2 milhões,

**Marcos Masuchi:** não com certeza não.

**Aurelio Saraiva:** né?

**Marcos Masuchi:** Beleza, eu vou trocar uma ideia com o Ricardo aqui também, ver se ele concorda, mas eu gostei da ideia, cara. A gente faz em sítio si e aí eu abro aqui com o André e com o Vinícius.

**Aurelio Saraiva:** Isso, isso. A gente abre CC, cara. a gente pode aumentar a área logada, a gente aumenta, por exemplo, área de B2B, eh, a gente, sei lá, faz uma etapa específica do lead, né, em si, né? Então,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** dá dá pra gente trabalhar assim, pra gente ir aumentando as escalas, mas eu acho que eh vamos testando dessa forma primeiro aí, liberando, baixando o tier, né, e depois a gente amadurece ali para ir aumentando. Mas acho que assim, a alternativa tem, tá,

**Marcos Masuchi:** Não, não.

  
  

### **00:06:40**

  

**Marcos Masuchi:** Tranquilo, cara. Beleza. Eu vou falar com ele aqui. Ele topando. Eu já abro a tradinha para fazer em sítio assim. Então,

**Aurelio Saraiva:** fechou?

**Marcos Masuchi:** mas mas uma dúvida da eu eu acho que esse é o caminho, então, mas só uma dúvida. Daria para pegar um pedaço, por exemplo, do portologista, falar: "Ó, eu só quero fazer no pedaço tal aqui no começo do portologista".

**Aurelio Saraiva:** Eh,

**Marcos Masuchi:** É mais complexo. Eu acho que Michera é mais complexo, né? que você tem um repositório único.

**Aurelio Saraiva:** eh, sim. Dá, é um, é que assim, ou eu libero o repositório inteiro ou eu não consigo liberar só uma parte, né?

**Marcos Masuchi:** Ah, então melhor não.

**Aurelio Saraiva:** É isso.

**Marcos Masuchi:** Então vamos pelo sítio C.

**Aurelio Saraiva:** A a gente a gente vai conseguir fazer isso aí, né? Eh, eu tô trabalhando num sistema de classificação de risco de perrs, né? Eh, que eu vou conseguir fazer esse processo aí, tá? Vai ter,

**Marcos Masuchi:** Tá.

**Aurelio Saraiva:** mas eh provavelmente a gente só deve só vai deve estar disponível umas duas, três semanas mais ou menos aí, né?

  
  

### **00:07:35**

  

**Marcos Masuchi:** Boa.

**Aurelio Saraiva:** Que eu vou estar rodando shadow mode eh durante um tempo para ver o quão assertivo ele vai tá, né? E eu tô dependendo de uma aprovação de legal ali, né, um time de compras, de uma ferramenta, de um modelo paraa gente conseguir fazer essas validações, né?

**Marcos Masuchi:** Como que chama?

**Aurelio Saraiva:** E a gente tá travado lá.

**Marcos Masuchi:** Como que chama esse modelo?

**Aurelio Saraiva:** Eh, time safe do Javis,

**Marcos Masuchi:** Não,

**Aurelio Saraiva:** não? Eh, é o modelo de classificação aí de Deixa abrir aqui para mandar o link. Eu

**Marcos Masuchi:** você foi para onde nas férias, Aurélio? Vejou,

**Aurelio Saraiva:** viajei, tava no Cruzeiro, no Mediterraneiro.

**Marcos Masuchi:** p\*\*\*\*. Caramba, legal, cara.

**Aurelio Saraiva:** É, não, eu primeira vez que eu fiz um Cruzeiro,

**Marcos Masuchi:** Eu nunca fiz no Cruzeiro também,

**Aurelio Saraiva:** agora eu tô pensando só viajar.

**Marcos Masuchi:** cara. Nunca fiz no Cruzeiro.

**Aurelio Saraiva:** Hã,

**Marcos Masuchi:** Nunca fiz um Cruzeiro.

**Aurelio Saraiva:** cara, é muito bom porque olha só, você não precisa mudar de hotel. Você fica lá sete dias, cada dia numa cidade diferente.

  
  

### **00:08:39**

  

**Aurelio Saraiva:** Você desce na cidade, conhece a cidade e depois volta pro seu conforto dentro do hotel com um monte de atividades,

**Marcos Masuchi:** A sua filha.

**Aurelio Saraiva:** trabalçagem.

**Marcos Masuchi:** Tranquilo.

**Aurelio Saraiva:** Ah, muito fácil com criança, né? E sensacional.

**Marcos Masuchi:** É legal mesmo. Boa.

**Aurelio Saraiva:** Ó,

**Marcos Masuchi:** Type safe,

**Aurelio Saraiva:** eu te mandei aí o link.

**Marcos Masuchi:** eu tinha visto já. Já tá que você ficou em cima,

**Aurelio Saraiva:** Isso, isso. A gente tá contratando eles, tá?

**Marcos Masuchi:** tá bom?

**Aurelio Saraiva:** E a gente tá com problema lá em legal lá e sobre contrato, sei lá, cláusulas, sei lá, coisas assim. Então, a gente tá duas semanas bloqueada por causa disso aí e a gente vai precisar disso aí para poder acelerar a questão de de classificação de risco de PR, né?

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Só para você saber, se quiser dar uma pingada lá, às vezes dá,

**Marcos Masuchi:** Sim. Não, beleza, porque vou, nós vamos precisar disso para tá com quem? Com a Camila, Marília,

**Aurelio Saraiva:** cara,

**Marcos Masuchi:** Núbia.

  
  

### **00:09:32**

  

**Aurelio Saraiva:** eh,

**Marcos Masuchi:** Deve ser compra essa.

**Aurelio Saraiva:** deixa eu ver, deixa eu ver quem que tá aqui, cara. Eu acho que tá com a a Juliana Campos, né? Olagem. Isso, esse processo aí que

**Marcos Masuchi:** Fechou. Eu vou dar um toque lá, cara. Quando deixa eu terminar esse fazer fim a fim aqui. Aí eu dou um toque neles, falo que a gente chegou numa etapa aqui do harness que a gente precisa evoluir nessa ferramenta aí.

**Aurelio Saraiva:** não fechou. É, isso aqui vai ser essencial pra gente. Eh, cara, não é só essa questão ali,

**Marcos Masuchi:** Não,

**Aurelio Saraiva:** isso vai destravar engenharia inteira,

**Marcos Masuchi:** várias coisas com certeza. Mas quanto tempo tá na mão deles isso aí, Orélio? Faz tempo,

**Aurelio Saraiva:** cara. Tá umas duas semanas e pouco aí. Eu

**Marcos Masuchi:** p\*\*\*\*. Eu vou trocar uma ideia com a Camila esses dias. Eu vou dar um toque. É um time, o time reporta para ela, né?

**Aurelio Saraiva:** acredito que sim.

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** Não tenho certeza.

**Marcos Masuchi:** né?

**Aurelio Saraiva:** eh o Thiago,

**Marcos Masuchi:** Tá bom,

**Aurelio Saraiva:** o Thigo que tá à frente dessa dessa liberação.

**Marcos Masuchi:** tá.

**Aurelio Saraiva:** Então,

**Marcos Masuchi:** Eu vou dar um toque nela. Valeu, obrigado, cara.

**Aurelio Saraiva:** valeu,

**Marcos Masuchi:** Abraço. Falou.

**Aurelio Saraiva:** Mar.

**Marcos Masuchi:** Co?

  
  

### **A transcrição foi encerrada após 00:10:38**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr