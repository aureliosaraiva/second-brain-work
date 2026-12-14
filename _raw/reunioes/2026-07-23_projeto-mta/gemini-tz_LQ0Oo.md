# **ð Observações**  

 jul. 23, 2026

## **Projeto MTA**

convidado [Ana Peres](mailto:ana.peres@creditas.com.br) [Victor Valar](mailto:victor.valar@creditas.com) [Marina Prevot](mailto:marina.prevot@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Chinnon Santos](mailto:chinnon.santos@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Fabricio D'Morison Da Silva Marinho](mailto:fabricio.marinho@creditas.com) [Caio Grecco](mailto:caio.grecco@dp6.com.br) [Matheus Andrade](mailto:matheus.andrade@creditas.com) [Denis Fujito](mailto:denis.fujito@dp6.com.br) <renan.trindade@dp6.com.br> <marcos.avelino@dp6.com.br> <jaime.costa@dp6.com.br> [Marcos Ferreira](mailto:marcos.ferreira1@creditas.com) [~~Thiago Goncalves~~](mailto:thiago.goncalves@creditas.com) [~~Carlos Gabriel Sluzala~~](mailto:carlos.sluzala@creditas.com) [~~Cleonice Dos Santos Cavalcante~~](mailto:cleonice.cavalcante@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com)

Anexos [Projeto MTA](https://calendar.google.com/calendar/event?eid=MXE2dmt1ajhrb3ViYWtzOTBpbTdhaWhiMjggYW5hLnBlcmVzQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?usp=drive_web&tab=t.4knsbz70fwdg) [Gravação](https://drive.google.com/file/d/1WLmFPYMpvGdNzzXiYVe93w1jja3lLrFF/view?usp=drive_web) 

  
  

### **Resumo**

A reunião definiu a transição para Marketing Attribution e priorizou um diagnóstico técnico inicial sobre a infraestrutura.  
  
**Limitações do modelo atual**  
O modelo de Last Click mostrou-se insuficiente por subestimar pontos de contato iniciais na jornada do cliente. A adoção de Marketing Attribution visa corrigir falhas de atribuição e melhorar decisões estratégicas de investimento.  
  
**Desafios de integração técnica**  
A unificação de dados de investimento e conversão gerou debates sobre governança e custos arquiteturais. A necessidade de escalabilidade orientou as preocupações sobre evitar soluções provisórias não sustentáveis.  
  
**Definição da estratégia inicial**  
Decidiu-se iniciar o projeto com um diagnóstico estruturado para mapear requisitos e lacunas de dados. Esta abordagem evita replicação desnecessária de bases e fundamenta a escolha final de infraestrutura.

  
  

### **Próximas etapas**

  - \[O grupo\] Projecao de Custos: Realizar projecao de custos e benchmarking comparando as opcoes de arquitetura para o modelo de atribuicao incluindo custos de infraestrutura e processamento no Google Cloud e BigQuery.
  - \[O grupo\] Listar Custos: Mapear e listar todos os custos operacionais e de licenciamento associados as diferentes ferramentas e solucoes tecnicas discutidas para o projeto.
  - \[O grupo\] Analisar Viabilidade Tecnica: Avaliar a viabilidade tecnica de cruzar dados de Google Analytics e Segment no BigQuery para compor o produto minimo viavel do modelo de atribuicao.
  - \[Jaime Costa, Marcos Avelino\] Criar diagnóstico MTA: Elaborar um diagnóstico detalhado dos requisitos de dados e infraestrutura para o projeto de Modelagem de Atribuição de Marketing (MTA), focando em necessidades de curto e longo prazo antes de definir a solução técnica.
  - \[Jaime Costa\] Solicitar inputs: Enviar um e-mail listando todas as informações e inputs necessários da Acreditas para viabilizar a etapa de diagnóstico do projeto de modelagem.
  - \[Ana Peres\] Coordenar levantamento: Coletar internamente na Acreditas os dados e informações solicitados pela consultoria e coordenar a organização da agenda para a reunião de diagnóstico.

  
  

### **Detalhes**

  - **Apresentação e Contexto do Projeto MTA**: Marina Prevot iniciou a reunião apresentando o projeto de Marketing Attribution (MTA), uma nova proposta de modelo de atribuição para melhorar as decisões de investimento em canais de mídia, contando com o apoio da consultoria DP6 ([00:03:25](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.wh7gw47gac0q)). Marina Prevot explicou que, como estaria em sua última semana na empresa, o objetivo era documentar e alinhar o projeto para garantir sua continuidade na ausência d'elh ([00:04:34](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.78og47jvtse)).
  - **Apresentações das Equipes**: Os membros da equipe interna da Creditas, incluindo Leonardo Cruz (PM de Acquisition), Matheus Andrade (Time de Analytics), Daniely Luz Santos (Time de Dados), Victor Valar (Time de Platform) e Aurélio Saraiva (Engenharia), apresentaram suas respectivas áreas de atuação e responsabilidades ([00:05:49](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.mem3m2c4ilr)). A equipe da DP6, composta por Marcos Avelino, Denis Fujito, Caio Grecco, Renan Trindade e Jaime Costa, também se apresentou, destacando sua expertise em Martec e Digital Analytics ([00:08:32](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.jlfw1ytf20ra)).
  - **Limitações do Modelo de Atribuição Atual**: Marina Prevot pontuou que o modelo atual de "Last Click" é insuficiente, pois subestima o valor de canais que geram impacto em etapas iniciais da jornada do usuário, correndo o risco de subinvestimento em áreas essenciais para a aquisição de clientes ([00:09:35](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.6k3biy7afo1d)). Foi destacado que o modelo de funil, onde o investimento é focado apenas na conversão final, tende a saturar, e o MTA visa mitigar essa dor ao considerar múltiplos pontos de contato ao longo da jornada ([00:11:06](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.7nn15zo0gbkq)).
  - **Diferenciação entre MTA e Modelos de MMM**: O grupo discutiu que o modelo MTA e o modelo de Marketing Mix Modeling (MMM) são complementares, não excludentes ([00:13:33](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.9ygvoqks3jo8)). Enquanto o modelo de "Last Click" e o MTA possuem um viés mais operacional, focado em granularidade e detalhes de criativos, o MMM oferece uma visão mais estatística e estratégica, voltada para o volume, não sendo ideal para análises diárias detalhadas ([00:14:45](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.s068ftqeh2q2)).
  - **Requisitos Técnicos para Implementação do MTA**: Para viabilizar o modelo MTA, Marina Prevot indicou a necessidade de coletar dados de UTMs a nível de sessão e unificar as informações de investimento (pré-clique) com dados de aprovação e originação (pós-clique) em uma única fonte. Atualmente, a empresa depende da ferramenta Supermetrics para reportar investimentos, o que é considerado uma solução paliativa e instável, além de não haver uma base consolidada no Redshift ou em outra fonte oficial da Creditas ([00:15:58](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.rd71bjuuvjgh)) ([00:26:58](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.qsi2mjd7vie)).
  - **Debate sobre Arquitetura e Governança de Dados**: Victor Valar questionou se os dados já coletados pela ferramenta Segment, que estão no BigQuery, não seriam suficientes para atender aos requisitos ([00:19:39](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.e81phptu0i0q)). A discussão girou em torno de consolidar os dados no Google Cloud (BigQuery) ou no ambiente Redshift, com preocupações levantadas por Daniely Luz Santos sobre custos, governança de dados e o risco de duplicar ambientes e criar complexidades arquiteturais desnecessárias ([00:22:23](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.a9wp3x9mcyhl)) ([00:28:09](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.78xxy9xvsyh9)).
  - **Abordagem da Consultoria DP6 sobre Integrações**: Denis Fujito e Jaime Costa da DP6 argumentaram que, independentemente da escolha entre BigQuery ou outras soluções de nuvem, o foco inicial deve ser uma fase de diagnóstico ([00:49:48](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.jmnmbvn3isgc)). Eles enfatizaram que a primeira etapa do projeto deve ser mapear quais dados são realmente necessários para a análise de atribuição, entender onde residem e desenhar um plano de integração sem a necessidade imediata de replicar bases de dados inteiras ([00:51:28](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.x1iytp9kkj7a)).
  - **Escalabilidade e Sustentabilidade da Solução**: Daniely Luz Santos levantou preocupações sobre a necessidade de uma solução que seja escalável para o médio e longo prazo, mencionando a possível migração para tecnologias como DataBricks e a importância de não criar dependências de "soluções provisórias" que acabam se tornando definitivas ([00:46:05](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.z2rox4llbey2)) ([00:56:54](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.tbmjo8a49kyq)). Foi reforçado que a solução final precisa estar integrada ao ambiente governado pela área de dados para permitir que outras equipes, como o time de Analytics de Matheus Andrade, possam consumir os indicadores gerados ([00:47:19](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.e860oqy1nahk)) ([00:55:40](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.kd1mylq1wt8p)).
  - **Próximos Passos e Diagnóstico**: A reunião concluiu com o consenso de que a equipe da DP6 apresentará uma plataforma ou estrutura de diagnóstico para mapear os requisitos técnicos e as lacunas de dados. Ana Peres se responsabilizou por coordenar, internamente, o levantamento das informações necessárias com base nos questionamentos que a consultoria enviará, permitindo que, na próxima reunião, as partes tomem uma decisão fundamentada sobre o caminho técnico a seguir ([00:52:57](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.hnswmkp16dfv)) ([00:58:18](https://docs.google.com/document/d/1owNtvCevy_-HZ7htKJWH0RWUURLlarXcFBxtz_LQ0Oo/edit?ouid=108913238464406425154#heading=h.o3x2tnfi0x14)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=rGi1MGSkWlVcgWShE9HHDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 23, 2026

## **Projeto MTA - Transcrição**

### **00:00:26**

  

**Ana Peres:** Oi, mar.

**Marina Prevot:** E aí, tudo bom?

**Ana Peres:** Tudo e

**Marina Prevot:** Tudo bem.

**Ana Peres:** você

**Marina Prevot:** Acho que foi uma boa adiantar aquele papo, viu? Acho que vai ser bom esse projeto.

**Ana Peres:** é importante, né?

**Marina Prevot:** Eh, eu acho que esses problemas eh eles mudam para boas práticas e aí se não performar bem, a responsabilidade é dele. Tem muito isso também, sabe?

**Ana Peres:** É, eu acho que também com aquela questão do que a gente vai colocar, né, daquele aviso de ces e tal, acho que vai ajudar,

**Marina Prevot:** Isso vai fazer muita diferença.

**Ana Peres:** né?

**Marina Prevot:** Eh, até pro GA,

**Ana Peres:** É,

**Marina Prevot:** senão já vai começar a ter muito notando eles subirem.

**Ana Peres:** é. Nossa,

**Marina Prevot:** Acho que vai ser bom.

**Ana Peres:** depois você me dá uma atualização desse. Eu não lembro se tava na sua planilha,

**Marina Prevot:** Eu coloquei no material,

**Ana Peres:** esse dos cokes. Ah, tá bom.

**Marina Prevot:** eu lembrei aqui esses esses momentos que

**Ana Peres:** tá dormindo aí,

**Marina Prevot:** coloquei como

**Ana Peres:** lembra, né?

**Marina Prevot:** que é tipo isso.

**Daniely Luz Santos:** Olá,

**Ana Peres:** Oi,

**Marina Prevot:** E aí?

  
  

### **00:01:31**

  

**Ana Peres:** Dani.

**Aurelio Saraiva:** Gente,

**Ana Peres:** Oi, Auréliia.

**Daniely Luz Santos:** joia.

**Ana Peres:** Você não tá de férias, Auréliia?

**Aurelio Saraiva:** não, semana que vem só.

**Ana Peres:** Ah,

**Aurelio Saraiva:** É,

**Ana Peres:** eu achei que você tava de férias.

**Aurelio Saraiva:** mas é que mas eu tava de férias há uns dias atrás, então de

**Ana Peres:** Ah,

**Marina Prevot:** ficou

**Ana Peres:** que eu acho que você talvez a princípio tinha colocado que não ia conseguir vir,

**Marina Prevot:** sério.

**Aurelio Saraiva:** novo

**Ana Peres:** aí aparece apareceu férias. Eu até falei pra Maria, falei: "Meu, tem umas cinco pessoas de férias".

**Marina Prevot:** Foi. Tem muita gente de férias.

**Aurelio Saraiva:** lá. É que normalmente esse horário eu acabo não trabalhando daí porque já é mais tarde e aí mas só que como eu comecei mais tarde hoje aí hoje eu

**Ana Peres:** Ai,

**Aurelio Saraiva:** tô trabalhando aqui 5 horas.

**Ana Peres:** entendi.

**Leonardo Cruz:** São 5 horas.

**Ana Peres:** Ai, que bom,

**Aurelio Saraiva:** Sim,

**Marina Prevot:** Cara

**Ana Peres:** que bom pra gente que você começou mais tarde hoje.

**Marina Prevot:** madrugando.

**Aurelio Saraiva:** sim,

**Ana Peres:** Então,

**Aurelio Saraiva:** mas eu vou precisar sair daqui a meia hora porque tem um outro conflito de agenda também que vou precisar de

  
  

### **00:02:30**

  

**Ana Peres:** tá bom.

**Marina Prevot:** Tudo bem?

**Ana Peres:** Não, já já

**Aurelio Saraiva:** item.

**Marina Prevot:** Vai gravar também.

**Ana Peres:** ajudo.

**Marina Prevot:** É,

**Marcos Avelino:** Oi, pessoal.

**Marina Prevot:** boa

**Marcos Avelino:** Boa tarde.

**Jaime Costa:** Boa tarde,

**Ana Peres:** Boa tarde.

**Marina Prevot:** tarde.

**Marcos Avelino:** Tudo

**Jaime Costa:** M.

**Marcos Avelino:** bem?

**Ana Peres:** Tudo certo? Eu acho que seria bom gravar mesmo, né? Mal colocar só o

**Marina Prevot:** É melhor,

**Ana Peres:** gemini.

**Marina Prevot:** como tem muita gente que não vai poder vir, eu acho que é bom gravar, mas deixa o pessoal entrar aí.

**Ana Peres:** Tá colocar, tá? Cко. começar. Então, aí eu

**Marina Prevot:** Eh, só para explicar, gente, tem pessoas diferentes aqui, tá? Porque a gente chamou a consultoria de Martec,

**Ana Peres:** coloco

**Marina Prevot:** que tá ajudando a gente aqui com alguns projetos, tá? A gente chamou a DP6.

**Victor Valar:** Olá, pessoal.

**Marina Prevot:** Eh, oi, Val. Então, por sem carinhas diferentes aqui, a gente já vai apresentar todo mundo, tá? M.

**Ana Peres:** falta muita gente. Boa tarde,

**Denis Fujito:** Boa tarde,

**Ana Peres:** Caio.

  
  

### **00:03:25**

  

**Denis Fujito:** pessoal. E aí, Leozinha,

**Leonardo Cruz:** Caramba, Vitor,

**Denis Fujito:** tudo bem?

**Leonardo Cruz:** quantos anos?

**Denis Fujito:** Pois é, está bem.

**Ana Peres:** Léo,

**Leonardo Cruz:** Eu tô bem.

**Denis Fujito:** Que bom. Oi, pessoal. Tudo bom? Tudo bom.

**Jaime Costa:** E aí,

**Marina Prevot:** Tudo bem?

**Jaime Costa:** F?

**Denis Fujito:** um reencontro de muito tempo atrás aqui.

**Jaime Costa:** Boa

**Leonardo Cruz:** Nossa, bota temps.

**Marina Prevot:** É que hora vai se reencontrando, né? Mercado é

**Jaime Costa:** tarde

**Marina Prevot:** um

**Ana Peres:** gente, do nosso lado. Acho que tá todo mundo já dos que confirmaram, né?

**Marina Prevot:** sim.

**Ana Peres:** Bom,

**Marina Prevot:** Podemos começar.

**Ana Peres:** vou colocar para gravar, mas aí você pode ir fazendo a introdução,

**Marina Prevot:** Tá

**Ana Peres:** por favor.

**Marina Prevot:** bom. Então, boa. Eh, bom, boa tarde, pessoal. A gente marcou essa reunião para falar de um projeto que a gente tem aqui em marketing, que é o projeto de MTA. Eu já vou explicar o que é um M para todo mundo que não sabe ainda do que significa essa sigla, tá? Mas é um um outro modelo de atribuição que a gente tem aqui para melhorar as decisões que a gente toma em relação ao investimento de canal.

  
  

### **00:04:34**

  

**Marina Prevot:** Eh, é um projeto que envolve muitas decisões técnicas, tá? Por isso que tem várias pessoas de vários times diferentes aqui, eh, para ajudarem a gente a encontrar o melhor caminho aqui pra gente dar continuidade com esse projeto. A gente tá contando muito com ADP6, que é uma empresa incrível, uma consultoria especializada em digital analytics e Martec. Então, a gente conta muito com a expertise deles aqui também para nos ajudar a encontrar o melhor caminho. Não sei se todo mundo está ciente, tá? Mas eu estou, essa é minha última semana na Creditas, então eles também tão entrando muito para ser um ponto de apoio na minha ausência aqui também. Eh, eu queria deixar gravado e adiantar esse papo pra gente conseguir deixar tudo bem explicadinho do que que é o projeto, eh, pra gente vocês conseguirem tocar depois esse projeto. Então, eu vou eu tenho uma apresentação aqui para explicar um pouco do que se trata, dos caminhos que a gente tem e das decisões que a gente tem que tomar. e temos todos os especialistas aqui paraa gente debater um pouquinho sobre o assunto. Então eu vou compartilhar a minha tela aqui com vocês. Qualquer dúvida vocês podem me interromper. Se a dúvida for muito técnica, provavelmente tem alguma coisa explicando mais para baixo, tá?

  
  

### **00:05:49**

  

**Marina Prevot:** E aí qualquer coisa eu aviso se tá mais para baixo a dúvida. Então vamos lá. Qual que é o nosso contexto? quer falar alguma coisa

**Ana Peres:** Eu ia só sugerir se não seria legal fazer uma rodada rápida só de apresentação e explicar a área de cada um,

**Marina Prevot:** Ah,

**Ana Peres:** que eu acho que é legal pro time DPC também conhecer.

**Marina Prevot:** pode,

**Ana Peres:** Pode ser?

**Marina Prevot:** pode sim. Yeah.

**Ana Peres:** Quer começar, Léo?

**Leonardo Cruz:** começa.

**Ana Peres:** Yeah.

**Leonardo Cruz:** É boa, gente. Eu sou PM aqui em Acquisition, então eu sou responsável pelo site, pelo aplicativo, pelosforms.

**Jaime Costa:** Obrigado.

**Leonardo Cruz:** todo o fluxo de de receber uma visita até ele se transformar num lead e a gente repassar ele paraa BU fica sobre minha responsabilidade tanto na web quanto no aplicativo em outros canais como WhatsApp, por exemplo.

**Marcos Avelino:** Quem vem?

**Matheus Andrade:** Pô,

**Marcos Avelino:** Yeah.

**Matheus Andrade:** vou puxar aqui também que acho que já conheço alguns aqui da DP6, eh, mas para quem não conhece, prazer, sou o Mateus. Eu cuido aqui do time de analytics, mais voltado aqui paraa GRF. Então, toda a parte de suporte de números aqui em contexto de negócio também acaba passando por nós aqui, que a gente acaba fazendo aqui uma ponte entre as áreas de negócio dos produtos e os times aqui mais voltados para para groove e e marketing.

  
  

### **00:07:09**

  

**Matheus Andrade:** Então aqui a gente olha para autoecity, como seguros e colocando um pezinho aqui na no produto de benefícios. Então, o que a gente precisar de dados também desses desses produtos, podem podem t à disposição aqui.

**Daniely Luz Santos:** Vou usar a brecha do Mateus. Eu forne os dados pro Mateus aqui. Eh, sou da Sani, sou da área de dados aqui dentro da Creditas. a gente fornece os dados pros times, mas também tem essa perninha da CDP da Segment, junto com o Valar que a gente gerencia ali, que é onde a gente faz as coletas usadas e em alguns casos a gente disponibiliza também pro ambiente analítico. No.

**Victor Valar:** Bom, como comentou, sou aqui do time de Platform e dentre outras coisas responsável pela segment,

**Jaime Costa:** Ja.

**Victor Valar:** que é a nossa PDP. ไป

**Aurelio Saraiva:** Bom, eh, Aurélio, eh, atualmente tô parte de engenharia, tô atuando como de forma cross aí em toda a área de acredit

**Marcos Avelino:** Boa, prazer conhecê-los. Puxando aqui rapidamente do lado da DP6. Para quem não me conhece, sou o Marcos, atua aqui no time de Grove. Então, meu principal papel é tanto cuidar dos clientes que já estão conosco, como também trazer novos.

  
  

### **00:08:32**

  

**Marcos Avelino:** E aí, Creditas é um dos clientes aqui que fica dentro da minha carteira. E junto dessa agenda também temos tênis Fugito, Renan Trindade, Caio e o Jaime. Então peço aí pro Fugito se apresentar e os demais seguirem também, por favor. Yeah.

**Denis Fujito:** Bom, pessoal, rapidinho, eu sou diretora de consultoria aqui na DP6, cuido dos nossos clientes como um todo, conheço algumas pessoas aí de mercado e do passado, né? Prazer em conhecer. pessoal.

**Caio Grecco:** Oi, boa tarde pessoal.

**Renan Trindade:** Tak.

**Caio Grecco:** Prazer, sou o Caio. Eh, faço do faço parte do time de Martec aqui liderando o time da DPS diretamente. Então, tô mais em contato com vocês com prato de suporte licenciamento, com suporte de de apoio na coleta também. E seguindo, Renan, comentar um pouquinho se apresentar. Oh.

**Renan Trindade:** Bora. Eh, sou Renan, eh, sou especialista na área de ciências de dados aqui da DP6. Eu toco a parte do hubo de menoração aqui dentro. Eh, tô inclusive junto com Creditos aí no projeto de mmm que a gente tá construindo.

  
  

### **00:09:35**

  

**Renan Trindade:** Eh, enfim. E agora vamos começar a fazer o mit.

**Jaime Costa:** Eh, bom, boa tarde, pessoal. Eu sou, como o pessoal citou aí, eu sou o Jaime, sou colega do Renan ali no nosso hub de mensuração. E não que exista uma, a gente tem interações, tem sobreposições assim nas atuações, mas eu tenho ficado mais à frente dos projetos de de MTA, enquanto Renan tem dado uma atenção maior aos projetos de Mediamix Model e tal. Eh, e é isso, vamos falar sobre MTA.

**Marina Prevot:** Boa, todos apresentados. Podemos seguir aqui voltando, então, explicando um pouco da dor que a gente tem e porque surgiram todos esses projetos com a DP6, inclusive, né? Hoje a gente toma uma decisão de investimento de canal baseado num modelo de atribuição que ele olha só para uma parte da jornada. Então, hoje a gente tem um modelo Lest Click. Eh, a consequência que a gente tem é que a gente corre o risco de subinvestir numa série de canais que geram valor real. Então, a gente acaba ficando com um olhar viciado pros canais que a gente coloca em investimento e a gente deixa de ver o impacto de alguns canais que estão em outras etapas ali da nossa jornada. A gente tem vários projetos para tentar mitigar essa dor.

  
  

### **00:11:06**

  

**Marina Prevot:** Uma delas é o projeto do modelo Multitouch, que ele passa a olhar para mais pontos da jornada ali do usuário pra gente considerar o impacto que os canais estão tendo. Eh, só para vocês entenderem, né? Por que só investir em canais de performance pode ser um problema? E aí sim, esse famoso funil de marketing, né, não funciona muito bem assim, a gente sabe, mas a gente trabalha com essa noção de que a gente precisa trazer públicos novos. A gente vai trabalhando essas pessoas até que, de fato, elas convertam. Se a gente só coloca dinheiro aqui embaixo, uma hora vai faltar a gente, uma hora a gente vai estar trabalhando sempre com as mesmas pessoas e a gente não tá renovando esse funil e conseguindo trazer ali mais perfis e mais originação. A tendência das campanhas que ficam mais aqui para baixo é de saturar. Chega um ponto que a gente pode até colocar mais dinheiro, mas não necessariamente isso vai trazer retorno porque eles estão falando ali sempre com as mesmas pessoas. Então, só para vocês entenderem o que é uma atribuição, né? Pensando numa jornada de uma pessoa que viu eh um vídeo no YouTube de um influencer falando sobre um sapato. E aí depois ela vê um outro vídeo influencer falando sobre uma marca específica desse sapato no TikTok.

  
  

### **00:12:20**

  

**Marina Prevot:** E aí outro dia ela entra no Instagram dela, ela vê uma loja específica que vende essa marca desse tipo de sapato. E ela não quer fazer nenhuma compra. Ela até entra no site, vê como é que é, mas não faz nada. E só num outro dia lá pra frente, que aí de fato ela precisa desse sapato, ela procura no Google e ela realiza a compra dela. Então, pensando nesse cenário, né, existe um problema se a gente só olhar para esse cara aqui, né? Porque se você pensar quem foi responsável por essa compra, não foi só esse cara, né? Todo mundo participou dessa compra. Se ela não, se pessoa não tivesse visto aqui aquele primeiro vídeo, talvez ela nem soubesse, nem tivesse despertado o interesse que esse modelo específico, né, de sapato existia. Então, é muito importante olhar para todos os canais aqui dentro dessa jornada. Nossa atribuição hoje a gente faz o quê? A gente até coleta diversos comportamentos aqui no meio, mas a gente não atribui eles pro canal. Hoje em dia a gente pega de fato a última UTM ali que gerou o lead e a gente salva ela no nosso backend, né, para quem é da galera de dataí, a gente salva ela na RAW mediator DB essa informação e a gente usa apenas ela.

  
  

### **00:13:33**

  

**Marina Prevot:** Então o modelo L T vai dizer que o Google foi responsável por essa compra. Um modelo multistouch, ele já olharia para todos os canais que geraram uma sessão aqui, então que geraram de fato uma visita no site e a gente conseguiria distribuir um peso, opa, entre esses caras aqui. A gente já ter uma visão um pouquinho eh melhor, um pouquinho mais completa ali de todo mundo que tá contribuindo nessa nessa conversão. E um modelo mmm, a gente poderia olhar para todas essas variáveis, mas a gente trabalharia com uma relação estatística. A gente não coletaria nada ali de UTM nem nada do tipo. A gente só colocaria várias variáveis e tentaria encontrar uma relação estatística entre eh enfim todos esses canais e os resultados. Então, a ideia é que esses modelos se complementem. Um não é melhor do que o outro, né? Mas eles servem para coisas diferentes. Quando a gente olha para um click, a gente vai olhar só para esse pedacinho. O MTA, a gente vai olhar um pouquinho mais coisas, mas aquele canal que não gera sessão ainda vai ficar de fora. E um mmm ele já vai olhar para todas as variáveis, ele já vai olhar para tudo eh que a gente quiser entender que tem a ver com a conversão.

  
  

### **00:14:45**

  

**Marina Prevot:** E aí a gente tem argumentos de como esses modelos se complementam, mas enfim, vocês podem ler isso com calma, isso depois, mas o principal ponto é aqui o L Click e o Mich, eles são mais operacionais, eles são mais pro dia a dia, é por você olhar na granularidade, olhar o What?

**Jaime Costa:** Ja.

**Marina Prevot:** a questão ali mais no detalhe do criativo, uma coisa mais específica. O mmm ele é mais estratégico, embora ele olhe para tudo, ele considera tudo, é estatística, trabalha com volume, a gente não consegue trabalhar ali num nível de detalhe muito específico. Então é uma análise que a gente inclusive tá fazendo com ADP6 e a gente consegue tirar insites, mas não é aquele modelo pra gente olhar no dia a dia. Então qual que é a ideia? seria a gente trazer o imit aqui para evoluir um pouco mais esse lash click e a gente ter uma visão um pouquinho mais completa para usar no dia a dia. Então, a partir desse modelo, a gente conseguiria evoluir um modelo operacional para que ele seja menos excludente. A gente complementa ele com o mmm e testes que a gente já faz aqui. É, e a gente consegue melhorar, principalmente as decisões que a gente toma sobre as iniciativas de awarness, que hoje em dia elas a gente tem um pouco de dificuldade de dizer de fato quanto aquilo impactou no nosso resultado.

  
  

### **00:15:58**

  

**Marina Prevot:** Para um modelo desse funcionar, a gente precisa principalmente ter a relação de todos os canais que geram uma sessão. Então, a gente precisaria armazenar a informação de canais que estão gerando sessões, né? Então, a gente precisaria passar a coletar o Temes a nível de sessão, que é uma coisa que a gente não faz hoje nas nossos modelos proprietários. A gente só salva no nosso banco de dados mesmo a UTM que gerou o lead ali na, né, na sessão que gerou o lead, basicamente. Eh, ah, aqui só um exemplo, beleza? Então, o que que a gente precisaria para fazer esse modelo? A gente precisaria salvar a relação de sessão TM. a gente precisaria consolidar nossos dados pré-clique, né, de investimento, de impressões que vem os anúncios, com os dados de aprovação, de originação numa mesma fonte. Hoje a gente não tem isso num mesmo lugar. Eh, a gente precisaria criar a lógica do modelo e construir ali um produto de formato pra gente consumir isso. E aí, quais são as dores principais? Hoje a gente depende muito do Super Matrix, mesmo nos reports do MAT, a gente ainda usa Supermatrix para puxar investimento. Isso não tá no nosso headshift, isso não tá no nosso cloud, isso não tá em lugar nenhum.

  
  

### **00:17:10**

  

**Marina Prevot:** Então a gente precisaria de uma base unificada de marketing mais robusta. O Google Cloud que atende muitas dessas soluções, como a gente vai falar mais para frente, ele não faz parte hoje do stack oficial da Acreditas. A gente tem a ferramenta, mas não tá homologado, não tem IAM controlando a governança, coisas assim. E a última dor é que a nossa solução proprietária que a gente tem hoje, ela não coleta os dados que a gente precisa para poder fazer esse projeto. Então, para que ele acontecesse, a gente precisaria tomar algumas decisões e eu vou quebrar elas no passo a passo. Primeiro ponto, né? Quando a gente pensa em coletar o TMIS a nível de sessão, a gente tem alguns caminhos aqui, eu coloquei dois, tá? Um deles é a gente pode aproveitar a tecnologia do G4. Por que que isso é importante? É por isso que isso é bom. Isso é padrão de mercado, tá? DPCs poderia até me complementar aqui nesse sentido. Eh, o Google Cloud ele já armazena esses dados pra gente a nível de todos os eventos. Tem uma OTM, um refur, tem um canal atribuído, né? Todos os eh as sessões também tem isso.

  
  

### **00:18:17**

  

**Marina Prevot:** Então fica muito mais fácil da gente montar o modelo. O armazenamento desses dados hoje a gente não paga porque faz parte da nossa licença do GA4. Eh, eles têm uma série de facilidades ali para integrar dados de investimento. Eh, isso poderia ser usado, mas para isso a gente precisaria usar o ambiente do cloud, né? Então, para requisitos, a gente precisaria ter a cloud homologada, o Google Cloud homologado pra gente poder usar isso, ou custear um envio dessas informações pro Radshift. Também tem algumas questões aqui de A4 que a gente precisaria refinar que o projeto com que a gente tá fazendo com o Caio já tá olhando para essas questões. Outro ponto seria a gente tentar evoluir a nossa solução proprietária, né? Então hoje a gente salva essas informações diretas no headshift, a gente teria que fazer uma solução diferente proprietária, de repente coletar ali todas as sessões e tudo mais, mas isso já geraria, enfim, envolvimento dos times de tecnologia, envolvimento dos times, eh, de dados, envolveria mexer nas aplicações que a gente tem hoje. Pode falar, Valé.

**Victor Valar:** Bom, eh, eu queria entender se o dado que a gente tem na segment já não atendem, né? Porque a gente faz a coleta de todos os curmaters que eh que tem quando a pessoa chega em todas as sessões, todas as cidades estão salvos no bigering, né?

  
  

### **00:19:39**

  

**Victor Valar:** a gente faz a sincronização de hora em hora da de todas as fontes. Eh, o que acontece é que nas aplicações, né, então do Credita Site pro Leadform, a gente tem repasse de Camiters com UTMs e aí você tem páginas de navegação interna com UTM. E aí isso pode ferrar qualquer potencial análise, mas a princípio a estrutura pra coleta do dado da sessão, eh, a gente tem que seria via segment mesmo.

**Marina Prevot:** A gente tem na segment e a gente tem no G4, mas os dois têm a mesma questão, estão no cloud, então a gente teria que homologar o cloud pra gente poder usar essas informações. o legal da segment e enfim, a gente já teria isso no no Big Query também, a gente já tem eh a segment, os dados históricos da segment armazenados no Big Query. Então a gente até fez uns testes essa semana para tentar cruzar dados de GA e segment no site. Isso é um caminho que a gente pode seguir para criar o MTA. Então a gente pode avaliar as duas coisas, tá? você poderia entender se se ele tá coletando corretamente ali as UTEMs na segment e trabalhar com tudo da segment dentro do BQU ou poderia também juntar dados de segment e G4 e também trabalhar com isso dentro do BQU, tá? Mas os dois envolvem essa decisão técnica de OK.

  
  

### **00:20:58**

  

**Marina Prevot:** Yeah. vai existir um ecossistema de marketing que está fora do Rift. Então isso é uma decisão que precisa ser tomada. Tudo bem desse ponto?

**Jaime Costa:** Essa receita que eu vou agora conseguir

**Marina Prevot:** Boa. O passo dois é consolidar então os dados para clique pós clique numa fonte só. Então, a gente poderia, de novo, ou integrar tudo aqui eh no no Google Cloud com a facilidade de que já tem a os dados segment, os dados segment hoje eles não vão até a originação, mas a ideia na migração das esteiras de autoecity é que isso aconteça. Então, quando a longar 100%, a gente vai chegar no dado de contrato da segment. Então, a gente poderia eh ter, enfim, esse modelo até mais completo usando os dados da segment aqui dentro do BigQuery e o BQU já integraria com mais facilidade os dados ali de investimento das mídias e tudo mais. Agora, se a gente for pro headshift, a gente precisaria, a gente já tem dado de parceiro, a gente já tem nossos dados de originação, de eh aprovação, mas a gente teria que construir todo o resto, né? a gente teria que mandar a mídia, a gente teria que mandar essa questão das UTMs, seja mandar a segment pro headshift ou G4 pro headshift ou criar uma solução proprietária que coletasse as UTMs eh em todas as sessões ali.

  
  

### **00:22:23**

  

**Marina Prevot:** Então, teria essa questão. Pode falar,

**Daniely Luz Santos:** eh vocês irem pro headshift, o rateio, o o custo vai ser vai ficar com vocês e vai entrar no CA de marketing.

**Marina Prevot:** Dani.

**Daniely Luz Santos:** O custo do do Shift, não, desculpa, do GCP. Eh, o custo ele entra como CAC. Eh, vocês vão atrelar esse custo porque é bem tem um custo mais pesado ali. E outra dúvida que eu tenho é quem que vai fazer a gestão desses dados para

**Marina Prevot:** Eu acho que

**Daniely Luz Santos:** vocês? A manutenção suporte.

**Marina Prevot:** essas são as coisas que a gente precisaria debater e decidir juntos. Exatamente. Eu não tenho os custos exatos. O que eu sei é a gente não pagaria o armazenamento, tá? Eh, mas sim, todo o processamento ali teria o custo e a gente precisa definir onde ficaria esse centro de custo.

**Ana Peres:** É, eu acho que aqui a gente só precisa depois entender exatamente quais são os valores, mas acho que a gente pode colocar dentro do nosso centro de custo, Dani, da mesma forma que entra já, outras coisas de Martec, assim. E aí um ponto que a gente só precisa entender como time credita é essa questão da governança, né, que aí talvez a gente precisa eh considerar o OK de outras pessoas.

  
  

### **00:23:42**

  

**Ana Peres:** Acredito que talvez a Fabrícia, não sei aí, time, se vocês souberem de alguém que deveria estar, que cuida dessa parte de governança, eh, eu acho que é super importante também contextualizar. Eu não coloquei que eu não não sei quem seria a melhor pessoa. Ла.

**Daniely Luz Santos:** Eh, eu acho Yeah. que vale vocês fazerem uma projeção também para trazer aqui nas comparações, porque quando a gente compara os dois, acho que é importante. Um é a gente não, a gente tá matando o head shift, então não seria uma comparação com o headshift em si, a gente tá num processo de de poque contra soluções, então aqui do nosso lado não seria isso, mas eu acho que é importante tentar fazer algumas projeções de custo. tem como montar um benemark, eh, onde você consegue comparar o custo, eh, do G4, do Big Query, porque assim, o Big Query ele é uma felicidade dos dois momentos, que é você, ele é uma máquina, ele vai rodar tudo que você quiser, ele vai fazer o que você quiser, mas Mate não me deixa mentir, que eu acho que Matva acompanhou um caso que a gente teve uma query no Big Query que ficou caríssima. Não vou falar o número exato, mas foi muito muito caro.

  
  

### **00:24:55**

  

**Daniely Luz Santos:** Assim, a gente não tem nada de precedente de custo, tá? Acho que tem tentar levantar todos esses custos ajudam também a gente a entender as opções como forma mais clara. Qual é o custo versus o ganho versus a fazer uma coisa interna, pensar numa outra solução. Então, acho que vale a gente entender todos esses pontos.

**Marina Prevot:** super importante. E acho que entrou também nesse ponto de não ter governança, né? Porque aí se tivesse os guard rails necessários, talvez essa query nunca tivesse acontecido, né? Então a gente também tem que ser só entender o que que é o custo da ferramenta e o que que é o custo de putz, é assim porque a gente não homologou. Se homologar e a gente tomar todas as medidas necessárias, esse tipo de coisa não vai mais acontecer, né? Mas sim, a gente precisaria listar os custos aqui do de quanto custaria. como o Renan comentou aqui no chat, a gente trazer do Google os dados do GA para o RSI ou para qualquer lugar que a gente for migrar também tem um custo. Então no fim a gente teria que bater esses números para ter um, enfim, uma informação importante. Mas pode falar,

**Victor Valar:** Eh, aquele item ali, dados de plataformas de mídia,

  
  

### **00:25:57**

  

**Marina Prevot:** Valard.

**Victor Valar:** investimento, cliquos e impressões. Eu lembro que tinha uma iniciativa com o pessoal de products. Eh, ela não foi pra frente, que aconteceu?

**Marina Prevot:** Não rolou.

**Victor Valar:** Não

**Marina Prevot:** Não temos dados no Não sei qual que foi o contexto,

**Victor Valar:** rolou.

**Daniely Luz Santos:** Temos. Ô louco, gente, a gente tem uma gigante de dados. Mexe no mais, por favor.

**Victor Valar:** Eu lembro que a a Inva fazendo,

**Matheus Andrade:** Não é,

**Victor Valar:** não é?

**Matheus Andrade:** a gente tem uma solução, só que é aquela solução que a gente ainda foi num caminho mais temporário, né, que a gente faz ali a importação do supermétrix para um sheets e do Sheets fazem gestão ali pro banco. Então, eh, hoje ela funciona, então assim, acho que é um problema, mas acho que a gente depois tem que pensar em evoluções disso, porque é uma coisa mais paliativa, mas hoje a gente tá tendo os dados ali de custo, cliques, impressões estão indo por esse caminho.

**Marina Prevot:** Bom,

**Matheus Andrade:** He.

**Marina Prevot:** é aquilo que eu comentei no início, né, do da dependência do Supermrix, tá nesse sentido, eu quero dizer, não tem uma conexão e direta entre Google Ads e Metaads, enfim.

  
  

### **00:26:58**

  

**Marina Prevot:** Yeah. as plataformas e o nosso banco. Isso é ruim, tá? Porque esses esse superm às vezes quebra, às vezes dá problema, então assim, precisaria ser uma coisa um pouco mais robusta. Pode falar, M.

**Matheus Andrade:** Então eu só comprimentar nessa parte ali da acho que dessa questão quando forem fazer esse levantamento de custos e estimativas, eu acho que nos dois caminhos, como vocês comentaram, né, tem o custo ali, por exemplo, se a gente fosse querer colocar as coisas no headshift ou na nas novas soluções que acadêmic que a gente tá testando, qual que seria o custo dessa importação dos dados de GA, de CP para lá. Mas no outro caminho também a gente estimar então se a gente for para um caminho de querer ter as coisas em BQ ou em qualquer outra fonte entender quanto que gastaria pra gente levar os dados do retif nossos dados transacionais para lá porque não não adianta a gente nascer com os dados de media no lugar e os transacionais no outro de forma que a gente não consiga cruzar as duas coisas e ver a jornada completa. Então, só pra gente não deixar também fora esse ponto.

**Daniely Luz Santos:** Aí hoje eu vou falar gente declaradamente aí a gente barra aqui em deita, tá? Porque a gente vai ter dois ambientes barra nível sério, barra cidada, porque a gente teria uma réplica dos dois ambientes em dois lugares diferentes.

  
  

### **00:28:09**

  

**Daniely Luz Santos:** Eh, se vocês precisam, porque assim, imagina, eh, o originação eh é o maior volume de dados que a gente tem hoje dentro da Creditas. Se fosse ainda após originação, é o menor volume que eu tenho dentro de dados. Se eu pegar, quiser replicar todo o ambiente e aí eu vou ter que ter ferramentas, vamos pensar para vocês poderem analisar esses dados dentro do big query, vou ter que disponibilizar todas as ferramentas e ter toda essa duplicação de cenário, além da parte de governança de dados, onde a gente não vai ter uma noção de para onde tá indo esses dados depois. É uma complexidade muito grande. Uma coisa é eu ter o big querid para resolver um problema. Se for para ter ou eu ter que replicar os dados da segment para dentro do head. Vou vou colocar o headshift só para ser mais simples aqui. Eu ter que ter o dado headshift aqui na segment e ter o dado de do big query aqui replicando. Já é um custo. Agora eu ten que ter o dado transacional. Vamos pegar funil inteira, low application inteira aqui ou todos os outros dados eh que podem ser também pós originação, né? Falei sobre originação, mas vocês também trabalham com pós-originação.

  
  

### **00:29:27**

  

**Daniely Luz Santos:** a gente traz uma complexidade muito grande, além do que uma complexidade de arquitetura aqui que não sei, não faz sentido pra gente aqui no cenário do DEA.

**Marina Prevot:** Boa.

**Daniely Luz Santos:** Okay.

**Marina Prevot:** Fica tranquila.

**Aurelio Saraiva:** Eh, så só

**Marina Prevot:** Só não é a ideia, tá? Não, não é a ideia. Não é a ideia mandar tudo. A ideia é mandar só o que precisa ali para fazer a análise de atribuição, mas não precisa nem mandar, tá? Se a gente usar os dados da segment, já resolve o problema, especialmente no cenário de long, onde a gente tem um evento que já mostra todos os steps que a gente tem ali. Então os dados da segment já estão no big query, a gente poderia cruzar com esses dados e já resolveria o nosso problema, mas se quiser uma coisa 100% precisa, sei lá, n se a gente entender que tem uma perda ali nos dados da segment, alguma coisa assim, ou uma perda de conceito, aí teria que mandar alguma coisa, mas seria uma coisa tratada para isso. Não precisa ter um, não seria uma réplica do outro banco. Eu acho que também não faria sentido se fosse algo nesse desse tipo, tá? Yeah.

**Matheus Andrade:** Desculpa só por aqui, Valer.

  
  

### **00:30:28**

  

**Matheus Andrade:** Basicamente assim, vou falar tipo que tem algumas informações adicionais, talvez não precisariam, mas é basicamente a gente precisaria o que tem hoje na leitur ter nesse mesmo ambiente onde vai ter esses dados ali de de eu sei que é um volume grande de dados,

**Victor Valar:** É o que o que eu queria entender é o que eu queria entender é

**Matheus Andrade:** tá? Então, cara, já fez a cara ali, mas é basicamente o que a gente faria.

**Victor Valar:** justamente onde que tá essa dor, o que que a gente não consegue fazer com eh cada dado na sua warehouse, porque, por exemplo, eu fiz algumas avaliações de dados na semana passada, semana retrasada, eh eu consigo fazer pegar os IDs de do que que que vem na realning e eu comparo ele com os ids eh que tão na segment, é questão de usar algumas bibliotecas e tal e você consegue cruzar o dado. Imagino que no quicksite também você consiga ver dados de várias fontes. Então, eh, onde onde onde onde que tem onde que tem o o atrito assim, onde que a gente não consegue eh eh utilizar os dados nessas duas fontes?

**Caio Grecco:** Eu acho aqui o

**Victor Valar:** M.

**Caio Grecco:** principal ponto, só um minutinho, pessoal, é que eu tô um pouco ruim da garganta, então tive, às vezes tem que parar.

  
  

### **00:31:32**

  

**Caio Grecco:** Só desculpa, pessoal. Acho que o principal ponto aqui é etío que vocês podem me complementar é eh com os dados de 4 seria a construção da jornada de cada de cada usuário. Assim, a gente teria cada ponto de contato até a conversão. Só que também a gente não quer finalizar no já. A gente precisa dos dados pós a conversão do em contratação. Acho que era esse que a gente tinha até comentado na durante a semana,

**Marina Prevot:** Isso.

**Caio Grecco:** né?

**Marina Prevot:** O GA vai até o PQ. A gente precisa pelo menos do AC da nossa aprovação de crédito. E a ideia é que vá até a contratação e a gente tem noção de originação também. M.

**Caio Grecco:** Isso. E aí com esse cruzamento, putz, fica perfeito pra gente rodar as modelagens. E aí eu acho que até a a discussão que a gente tem acho são duas. A primeira, a gente pode rodar no BQ até pra gente como se fosse um MVP, pra gente trazer os ganhos que modelo, até mostrar os resultados iniciais, a gente entender um pouquinho de eh periodicidade que a gente vai gostar de atualizar esse modelo, até pela fórmula como ele atualiza.

  
  

### **00:32:36**

  

**Caio Grecco:** E aí a uma segunda discussão seria, tá? Então onde que a gente produtiza esse modelo? já produtizar na WS, no GCP. Acho que é uma um segundo ponto, porque as bases tratadas já com a jornada construída do G4

**Aurelio Saraiva:** e

**Caio Grecco:** não são bases pesadas também. Então, fazer o envio dessa base construída tratada já estruturada para outro local.

**Victor Valar:** Então assim, sobre esse ponto, desculpa eh passar na frente dos outros, só para dar continuidade aqui ao ponto, eh que veja, a gente tem, vamos, vocês falam aí de dados de GA, né? Mas vamos assumir dados de GA barra segment, porque no final das contas e a gente pode acabar consumindo das dessas duas fones para poder pegar os pontos de contato, né, e compará-los inclusive. Então, beleza. Quando a pessoa chega no site, a gente tem Anonimus ID gerado para ela e tem o ID do GA. Eh, são dois IDs do G, né? O S ID e o client ID. Eh, até esse momento a pessoa não é identificada, então ela continua com os usuários IDs anônimos. A partir do momento que ela preenche o lador e ela dá um identificador dela, seja CPF, telefone, por aí vai, nós geramos um user ID para ela e quando ela finaliza o lead, ela tem um o ID de lead, que é uma position ID, que a gente chama aqui.

  
  

### **00:33:51**

  

**Victor Valar:** Com esse dado, esse dado é mais na segment, ele pode ser enviado pro GA, não sei se ele é enviado hoje pro JA, mas ele pode vir a ser enviado pro GA, mas considerando, por exemplo, o caminho de segment, com esse dado a gente tem no lead, a gente tem o anônimo ID e, ou seja, eu consigo saber quais são todas as page views que a pessoa fez enquanto ela tava em anônimo. a gente tem é o Acquisition ID, que é o lead ID, que que a gente vai precisar para poder pegar os dados pós eh originação, enfim, porque esse ID tá relacionado com eh tudo que a pessoa fizer ali da relação daquela proposta. Eh, e eu consigo e eu vou ter também ali o client do GA, que é o ID que eu que eu preciso para poder ver quais são os pontos de contato no JA. Então eu entendo que essa análise que você comentou, essa jornada que você comentou, ela pode ser construída cruzando os dados das duas fontes.

**Marina Prevot:** O ponto é só onde a gente vai fazer isso,

**Caio Grecco:** Sim.

**Marina Prevot:** entendeu, Val? Eu preciso ou mandar tudo pret fazer lá ou homologar o cloud,

**Jaime Costa:** Eh,

**Marina Prevot:** entendeu?

**Jaime Costa:** desculpa, desculpa atravessar a fila. Perdão,

  
  

### **00:34:55**

  

**Aurelio Saraiva:** É,

**Jaime Costa:** mas acho que

**Aurelio Saraiva:** eu só vou precisar sair com eu vou precisar sair, gente. Só só para vocês, eu vou deixar comentar rapidinho,

**Marina Prevot:** Manda aí, manda aí.

**Aurelio Saraiva:** tá? Eh, só queria corroborar o ponto que a a Dani comentou ali,

**Jaime Costa:** Eh

**Aurelio Saraiva:** tá? De ter plataforma duplicada, replicação de dados, tá? Eh, eu entendo, Marina, que eh vamos começar com seg, por exemplo, funcionaria, tá? O problema é a gente construir uma arquitetura inteira, tá? só com segment. E aí depois de uma semana depois, olha, ah, não, traz mais essa tabela, traz mais esse esquema, traz mais isso também, porque começou a ficar eh inviável vocês eh teritorica, tá? Ou seja, em seis meses, né, a gente tem uma réplica da do head shift, tá? Eh, e aí é o que que a gente tem que fazer aqui para garantir que a gente não faça isso, sabe? O que que a gente garante aqui que a gente tem uma solução que a gente não fique fazendo puxadinho a cada a cada semana, eh, trazendo um esquima extra porque a gente tá com falta de informação, tá?

  
  

### **00:35:57**

  

**Aurelio Saraiva:** Então, eu só queria trazer esse ponto aqui, Mas aí eu eu depois eu eu me atualizo mais com vocês e vejo a descrição aqui, tá bom, gente?

**Marina Prevot:** Combinado e valeu. Eu acho que aí que entra muita consultoria, tá gente? Exatamente. Para eles ajudarem a gente a pensar na melhor solução possível e a gente não fazer nada que, enfim, seja a pior solução, nem seja padrão de mercado e etc. Pode falar, Dani ou o Jaime, não sei quem que ia falar agora.

**Jaime Costa:** Eh, eu eu eu eu tinha acabado, eu tinha furado a fila assim, mas acho que tem acho que quem Tem é importante a gente fazer uma distinção de conceitos que podem ficar meio dúbios, assim, por exemplo, o ponto de contato, assim, ponto de contato, o termo ponto de contato pode significar diferentes coisas em diferentes contextos, assim, eh, porque a gente tá chamando aí, não sei se a se está vendo essa confusão, mas pro que a gente o o que a gente tá chamando de ponto de contato aqui para uma análise de contribuição é cada interação que o cliente teve com uma mídia, clique mesmo assim, né, que o cliente a gente teve com uma eventual mídia. E aí eu não sei se esse dado hoje em dia para vocês aonde esse dado mora, mas esse dado é o crucial, é o essencial e tradicionalmente esse dado vem do GA.

  
  

### **00:37:14**

  

**Jaime Costa:** Eh, e aí a gente precisa entender, né, do os dados que a gente precisa e onde cada um mora. Não necessariamente a gente precisa construir réplicas de ambientes nos eh eh replicar o que tem de headshift no BQ ou replicar o que tem de BQ nohift, assim, eh é um trabalho muito mais de entendeu o que quais são os dados que a gente precisa que para uma análise de atribuição, eh, apesar de haver sim uma uma um certo nível de complexidade, mas não são eh não é tudo de dado de todos os lugares que a gente precisa. a gente precisa de dados específicos, eh, entender onde cada um desses dados mora e tomar uma decisão de arquitetura que aproveite ao máximo o que já tenha construído, né? E não e e não a gente entrar num num caminho de construção e replicação de tabelas, porque não é não é necessário essa eh esse eh eh seguir seguir nesse caminho,

**Marina Prevot:** É,

**Jaime Costa:** entendeu?

**Marina Prevot:** eu acho que um primeiro, a primeira versão consumindo em formato de eventos, se a gente entender que os eventos já t a qualidade que a gente precisa, já resolveria pra gente entender valor, entender se faz sentido, porque assim, por que que a gente não fez isso hoje? Porque que não nunca surgiu essa ideia? Porque até então a gente não tinha todas as informações em eventos, entendeu?

  
  

### **00:38:36**

  

**Marina Prevot:** A gente é só até um pedaço da jornada com eventos, mas a gente tá passando por uma série de migrações aqui que a ideia não é essa. A ideia é a gente ter tudo em eventos também dentro da segment. Então eu acho que daria, tá, pra gente fazer um MVP sem dados que vem, por exemplo, do que o Marco comentou ali da tabela dele da lei returning. Talvez o básico do que a gente precisa ali para rodar um primeiro modelo, a gente tem, então teria que analisar o que que fica faltando, entender o custo do que de fato fica faltando. Eu não acho que precisaria,

**Daniely Luz Santos:** Eu

**Marina Prevot:** eu entendo total preocupação. Acho que não faria sentido a gente ter duas duas duas bases que tem a mesma coisa e a gente tá replicando o custo ali. Seria escopar muito bem, entender de fato o que precisa, atender tudo que a gente consegue com eventos e mandar só o que fica faltando. Mas enfim, pode falar aí, Dani.

**Daniely Luz Santos:** tô sentindo, gente. Eh, eu tava na última reunião e aí essa já veio bem diferente. Acho que o o Pit,

**Jaime Costa:** Угу.

**Daniely Luz Santos:** provavelmente porque a Mariana tá saindo.

  
  

### **00:39:38**

  

**Daniely Luz Santos:** E a minha preocupação aqui é que a gente tá muito junto ao fórum riquíssimo aqui, onde a gente tem Aquisition, tem o time do, tem o time, tem um time que é o Valar, eh, tem todo esse time aqui de consultores. Em vez da gente pensar em qual é a melhor solução e como a gente quebra ela em etapas na melhor solução, a gente tá discutindo os caminhos mais fáceis, que eu tô pegando o que você trouxe, Marina, que a melhor solução seria do time de engenharia, mas isso envolve priorização dentro do time de engenharia. Eu sinto que a gente devia dar um passo atrás e pegar o problema e discutir a solu a o problema e quais são as melhores soluções aqui. Porque ah aqui a gente pode tentar casar com a hoje vai pro big query, mas será que se vocês avançarem a gente não poderia levar esses dados para um S3 que vai tá minimamente já estruturando esses dados a gente processar. Eu sinto que a gente tá indo muito na focando na as duas possibilidades de big query head shift e não discutindo eh a solução ideal e quebrando a solução ideal em etapas, porque acreditas qualquer empresa, não é novidade para nenhum dos consultores aqui, que soluções provisórias viram definitivas.

  
  

### **00:40:59**

  

**Daniely Luz Santos:** Eh, acho que isso é um padrão de mercado. Então, talvez se a gente pegasse, conseguisse fazer um caminho ideal de como que deveria ser e como que a gente quebra em etapas, se é possível quebrar, eu sinto que a gente tá meio que pulando já. Vamos, vamos seguir por esse aqui.

**Marina Prevot:** Ne.

**Daniely Luz Santos:** E eu, pelo menos para mim, da última reunião que a gente teve, que foi o motivo que o Thiago pediu para incluir o Léo e o Chinon aqui,

**Marina Prevot:** Вот.

**Daniely Luz Santos:** eh, eu sinto que a gente pulou e eu não tô conseguindo enxergar, pode ser só um feelinho meu, mas eu sinto que a gente pode quebrar melhor as coisas, pensar em soluções que sejam mais definitivas, principalmente no momento que a gente quer cada vez mais trazer inteligência. eu ter todo esse ambiente separado, não sei se faz sentido. Eh, antes de pensar no solução final, o que que é o problema que a gente tá resolvendo? Como que a gente poderia resolver de uma forma mais eficiente, sabe?

**Marina Prevot:** Boa.

**Daniely Luz Santos:** M.

**Marina Prevot:** O material é o mesmo, tá? trouxe só sugestões de caminho, mas o passo a passo Esse aqui, esse é o passo a passo.

  
  

### **00:42:00**

  

**Marina Prevot:** A gente precisa salvar o TMIS a nível de sessão em algum lugar. A gente precisa ter dados pré-clique, pós clique numa mesma fonte, ter uma lógica de modelo dentro de uma tabela e isso ser isso sair num formato de consumo, seja um dashboard, seja uma planilha, seja uma tabela, enfim, seja o que for. Esse é o caminho. É só uma questão de definir qual que é o ambiente e aí dependendo desse ambiente o que que tá faltando nesse ambiente e definir o time responsável por fazer isso, tá? Eu acho que esse é o passo a passo e a gente po, acho que é para discutir mesmo isso aqui nessa reunião. Não precisa seguir por algum dos caminhos que eu coloquei ali embaixo, mas eu acho que vai acabar voltando para essa mesma discussão mais para frente, mas eu concordo. Podemos dar dois passos aqui e focar nisso daqui. Eh, vou passar a palavra aqui pro Valar que quer falar alguma coisa. Yeah.

**Victor Valar:** Boa. É, eu eu eu concordo com a Dani assim que acho que talvez a gente precisa entender melhor justamente eh o caminho que vai ser feito. Esse ponto dois, por exemplo, não tá muito claro para mim. Eh, o pré-clique seria um dado que de campanha, de performance de campanha.

  
  

### **00:43:08**

  

**Marina Prevot:** Isso.

**Victor Valar:** É isso.

**Marina Prevot:** Dados de plataforma de campanha investimento, clique impressões de Google,

**Victor Valar:** Tá perfeito.

**Marina Prevot:** Meta,

**Victor Valar:** Posso com o stat point do site.

**Marina Prevot:** TikTok. E eu quero uma solução que não dependa de Supermatrix,

**Victor Valar:** Certo.

**Marina Prevot:** porque se é é planilha, entendeu? É um negócio que dá pau, é um negócio que fica instável, precisa ser uma coisa mais sustentável que superrix.

**Victor Valar:** Tá. Isso é. Tá. Isso seria aí seria uma outra iniciativa. Eh, bom, talvez não outra, mas enfim. É, é um outro é um outro assunto, né? Eh, eh, porque veja, a parte da do MTA em si, da modelagem, da construção de um modelo de atribuição, e aí seja qual modelo de atribuição MTA vocês queiram aplicar, eu entendo que não há necessidade de tá na mesma fonte, né? Porque falando tecnicamente como que aí não sei se a pessoa PC vai fazer isso, mas vamos supor que sejam eles ali vão fazer isso como vão usar Python, vão usar a flow, vão usar Spark para construir isso. Eh, se essa reposta for sim,

**Renan Trindade:** No.

  
  

### **00:44:03**

  

**Victor Valar:** vocês podem muito bem consumir dados do BQY e consumir os dados do Ripet. Vocês vão ter os IDs, vocês eh cruzam os dados lá com pandas e é isso. E aí depois vocês produzem para onde quer que seja. Ah, vamos produzir pro BQ porque é onde a gente já, o pessoal de marketing já usa ali os dados eh de segment, enfim, NG4, tudo mais. Beleza? Ou não, a gente quer mandar lá pro Lake porque sei lá qual o motivo, beleza. Mas aí isso é uma decisão que aí vocês podem ter depois, né? Eh, eu realmente não, eu não consegui enxergar a necessidade de ter esses dados no eh num lugar só, né? Eu consigo, eu entendo que a gente consegue fazer esse cruzamento

**Marina Prevot:** Se você vai rodar um modelo, você vai pôr num lugar só. Não importa se é na sua máquina, se é no BQ, se é no RShift mesmo,

**Victor Valar:** output,

**Marina Prevot:** se você vai rodar uma modelo,

**Victor Valar:** né?

**Jaime Costa:** Так.

**Victor Valar:** Vai logo no você pode

**Marina Prevot:** seu modelo tem que ter uma tabela, você tem que ter uma tabela única com dados de com todos os dados nessa tabela.

**Victor Valar:** F.

**Marina Prevot:** Não importa onde vai ser, tudo bem.

  
  

### **00:44:57**

  

**Marina Prevot:** a gente pode decidir onde vai ser, mas não muda o fato de que você precisa ter tudo numa tabela única, como é a tabela do Mateus hoje, tá? Agora, a tabela do Mateus hoje a gente tá puxando dado de Supermatrix. Eh, a gente só tem a UTM a nível do lead porque o headshift hoje só consome o TM, o Motem, o TM Click. Então é isso, a gente tem uma solução hoje que ela funciona, ela funciona, ela tá funcionando, ela é boa, mas a gente quer evoluir essa função, essa esse produto. E quando a gente para para pensar em evolução de produto, a gente tem uma série de questões estruturais que a gente tá repensando e e avaliando qual que é a melhor arquitetura aqui para seguir. É basicamente isso. Mas enfim, podem continuar aí. Yeah.

**Daniely Luz Santos:** Mas eu acho que aqui o ponto, um dos pontos que o Valer trou para mim, que são super crítico, é talvez a gente separar os problemas que tem um problema aqui de dados de analítico do Mateus. A gente resolveu com supermétric, a gente tem que matar o supermric. Eh, ele pode ser por consequência resolvido pelo problema anterior, mas eu não, eu acho que a gente precisa separar e focar no principal problema.

  
  

### **00:46:05**

  

**Daniely Luz Santos:** Qual é a principal dor que vocês têm hoje pra gente conseguir quebrar dessa principal dor, qual é a melhor solução dela? E aí a gente vai para tá beleza? Se eu fizer isso, já resolve isso. A gente pode ficar com esse problema na mente, mas eu acho que separar a gente consegue resolver as coisas melhor e a gente também consegue amarrando eh depois talvez a melhor solução.

**Caio Grecco:** Ah.

**Daniely Luz Santos:** uma um ponto porque assim eh uma das coisas que me preocupa a solução que eu vou entregar pro Mateus, ela tem que ser escalável a ponto do Mateus usar o data bricks porque a gente tá em toque, mas há uma chance razoável da gente migrar pro data bricks. Eh, os dados da forma que o segment gera ou eu não posso conectar o Big Query lá dentro do Data Briaks pro Mateus usar. Ao mesmo tempo que o MCP que o Mateus hoje usa, que é o nosso grande que sucesso aqui na Acreditas. Eh, ele vai migrar para deita brix, então eu preciso obrigatoriamente entregar pro Mateus uma ferramenta que esteja ali. Então assim, eu acho que ali tem vai ter outras janelas quando a gente pensa no ambiente ali que vai se abrir, que eu não gostaria de abrir para esse contexto na experiência analítica.

  
  

### **00:47:19**

  

**Daniely Luz Santos:** eu entregar esse dado paraa experiência analítica, eu acho que vai ser obrigatoriamente, minimamente tem que ter uma solução diferente aqui. Obrigatoriamente tem que estar no meu ambiente, eh, vamos chamar assim, meu ambiente que eu governo os dados que a gente tá falando aqui do supermétrix, que senão o Mateus não vai conseguir usar todo o que a gente tá gerando aqui dentro do nosso ambiente e aí não faz

**Marina Prevot:** Boa. Lembrando que não são só os dados do Supermrix,

**Daniely Luz Santos:** sentido,

**Marina Prevot:** tá? Eh, o superm e os dados de o tema a nível de sessão.

**Daniely Luz Santos:** não é?

**Marina Prevot:** Isso que a gente precisa integrar em algum lugar, tá?

**Daniely Luz Santos:** É,

**Marina Prevot:** para

**Daniely Luz Santos:** mas aí eu acho que eu queria separar qual é quando a gente fala do projeto MTE,

**Marina Prevot:** poder

**Daniely Luz Santos:** qual é a principal dor, o que tá gerando impacto, a maior latência? Yeah. Acho que a gente precisava focar na principal dor,

**Marina Prevot:** isso.

**Daniely Luz Santos:** porque eu acho que acabou virando uma caixinha de dores e aí isso tá confundindo mais a gente.

**Marina Prevot:** Beleza. A principal dor é a gente não tem, a gente tem dados de UTMs por ambiente, eh, por UTMS por sessão, mas isso está num outro ambiente.

  
  

### **00:48:18**

  

**Marina Prevot:** ador. Então, a gente não sabe se a gente constrói algo no outro ambiente ou se a gente traz essas informações para o nosso ambiente. Esse é o principal problema. Mas eu vou passar a palavra paraa consultoria agora para eles falarem um pouco também. Yeah.

**Jaime Costa:** Oito tá com a mão levantada

**Marcos Avelino:** que deve

**Denis Fujito:** Posso rapidinho?

**Jaime Costa:** aí.

**Denis Fujito:** Vocês estão me ouvindo, pessoal?

**Marina Prevot:** É.

**Denis Fujito:** Minha internet tá tá bem estável.

**Marina Prevot:** Yeah.

**Denis Fujito:** Peço perdão aqui e eu concordo com Daniele Valar, que acho que o o passo atrás aqui talvez seja importante ponto de vista de um olhar mais macro na dor, porque talvez eu não tenha tanto contexto do dia a dia de vocês ali de acreditos na parte de dados, mas olhando para mercado, a gente tem uma uma questão muito eh latente que é uma área governa os dados, todos os dados da empresa, o que é normal e é o correto a ser feito. e outras áreas demandando uma certa agilidade barra novas integrações, barra novas soluções para garantir que as coisas sejam feitas de maneira mais ágil, né? E MTA, como mmm, como qualquer outra método de marketing, eh passa por isso, né? que é, a gente precisa construir uma estrutura de dados eh mais ágil, mais eh até muito menor, mais ágil, mas que responda às dores que a gente precisa responder com o projeto em si, né?

  
  

### **00:49:48**

  

**Denis Fujito:** Acho que é, acho que até puxa nesse ponto da Daniele que ah, o que que Miti precisa, a gente precisa criar a jornada do usuário. E essa jornada do usuário passa por diferentes fontes de dados, Google Analytics, ferramentas de mídia, dados internos e assim por diante. Isso pode ser construído, estruturado tranquilamente em qualquer estrutura cloud que vocês já estão acostumados a trabalhar. Hoje em AWS, em Big Query, que eu entendi que hoje não tá governado, amanhã em DataBabics, que vocês podem migrar ou não. Acho que tudo isso pode ser desenvolvido em qualquer lugar. Acho que o ponto que talvez vale a gente discutir pra gente também eh evoluir na discussão aqui é: vocês teriam essa eh capacidade interna de capacity mesmo, né? Eu não digo de conhecimento de para fazer, para desenvolver essa frente, porque dentro do projeto de MTA que a gente tá tocando aqui com qualquer cliente nosso, a gente separa o primeiro mês justamente para fazer essa integração de dados e essa engenharia de dados que a gente pode fazer no BQ, que já é algo que vocês estão usando. E a gente pode fazer as os trabalhos de estimativa de preço e tudo mais para ver como que isso vai ficar. Eh, não acredito que vai ser nada exorbitante, porque é isso, é uma jornada com eh os touch points dos usuários e no máximo a gente vai saber se ele converteu ou não, que tá numa base interna de vocês, quanto que ele tá gerando de de receita mais pro eh para pra empresa, enfim, informações que a gente vai precisar, colunas a mais que a gente vai precisar enriquecer essa jornada, né?

  
  

### **00:51:28**

  

**Denis Fujito:** Mas a gente aqui eh o projeto de MTA, a primeira etapa passa justamente pela revisão de dados, integração dessas diferentes fontes para daí a gente aplicar o modelo em cima e sair com insite do outro lado, né? Depois de tudo isso feito. Essa primeira etapa de engenharia integração de dados, que eu acho que é o que a gente tá discutindo aqui, né? E se não tiver problema para vocês, ou quais quais seriam esses problemas de a gente fazendo BQ ou não, tem que ser no sistema interno de vocês, a gente pode ter acesso normal ao ao aos diferentes sistemas de ferramentas que vocês possuem para fazer essa integração ou não, vocês que têm que fazer, entendeu? Acho que talvez seja esse meio de campo que a gente possa discutir nos minutos que restam aqui da reunião.

**Jaime Costa:** Eh, eu quero aproveitar 2 minutos porque eu vou ter um, eu eu vou ter que migar paraa outra só para complementar o que que o Fugito fez nos nossos projetos de MTA. tem essa essa etapa de integração e construção de de das bases que precisam para alimentar o modelo. Mas antes disso ainda tem uma etapa de diagnóstico. a gente tem uma ferramenta que a gente desenvolveu justamente para para esse cenário, que o que eu tô chamando de diagnóstico aqui é basicamente entender eh esse contexto da estrutura de dados que os nossos diferentes clientes usam, assim, porque acreditas tem o seu universo tem as suas soluções, os nossos outros clientes têm os seus universos, suas outras soluções.

  
  

### **00:52:57**

  

**Jaime Costa:** E tem esse essa etapa de diagnóstico pra gente entender do que o modelo de MTA precisa. o que já tem, o que não tem, o eh onde eh esses os dados que precisam eh estão, quais são as integrações que são necessárias fazer e no final a gente eh constrói um plano de ação eh etapa por etapa paraa construção dessa etapa, levando em consideração qual é o cenário do cliente aqui no caso específico de de creditas. Então, eh, teria uma etapa prévia da gente sentar e entender, eh, exatamente o dado que a gente precisa, onde que ele tá, qual é o melhor caminho pra gente integrar, levando em consideração o ambiente do do cliente, no caso aqui o ambiente de de creditas. E passaria por todos esses pontos. a gente precisa do dado da de origem da sessão, onde que esse dado tá, se ele tá organizado, se ele não tá, ah, esse dado é de Gado, enfim, todo esse esse diagnóstico Yeah. a gente tem eh ter uma etapa que prevê fazer esse mapeamento e uma construção de plano dessa dessa integração toda.

**Daniely Luz Santos:** Eu acho ótimo. Acho que a gente precisa do diagnóstico, mais de tudo do que tudo, até para diagnóstico e uma projeção para paraa Ana também conseguir ter uma visão aqui de o que que ficaria, qual seria o custo de desse ponto.

  
  

### **00:54:24**

  

**Daniely Luz Santos:** Mas eh o que eu sinto que a gente poderia ir para um caminho até mesmo de entender os requisitos do que vocês precisam de de um serviço de cloud, sabe? Tipo, agora eu tava pensando, put, gente, se a gente usasse um algumas das etapas, isso fosse num S3, pô, custa muito menor do que eu falar de um head shift de um big query. Ah,

**Jaime Costa:** M.

**Daniely Luz Santos:** eu preciso fazer algumas análises, po, pô, será que o Atina não é a melhor solução? Será que se eu coloco no S3 e eu consigo consolidar ele melhor, eu consigo depois no final resolver o problema do Mateus lá na frente? que daí eu já amarro com o ponto que a Mari falou, eu consigo consolidar esse produto e aí será que vocês não poderiam entrar consolidando os produtos, fazendo as migrações e consolidando os produtos dentro do nosso ambiente? Então assim, eu acho que a gente menos sobre discutir para onde ir, se a gente conseguir entender onde, tipo, qual seria o que que a gente precisa fazer, menos sobre big query e headshift, é porque a WS ela tem n soluções aqui dentro, então a gente pode pensar na solução mais custo efetivo, porque o meu medo maior é em algum momento eh todo mundo precisa daquele dado que vocês estão gerando e aí o Mateus me pede esses dados.

  
  

### **00:55:40**

  

**Daniely Luz Santos:** para migrar pro ambiente analítico ou vocês começam a pedir muitas informações do ambiente analítico. Então, talvez a gente botar todos esses pontos para tomar a melhor decisão. Eu não tenho, na verdade eu tenho zero problema com Big Query, até porque ele nem entra na minha governança, é tipo metabas, não tenho, só sei que eles existem e tá tudo bem. Só que eu tenho um pouco de receio de virar uma bola de neve e a gente ter o que a gente tem hoje. O Metabase, por exemplo, que é uma ferramenta não governada por datita, parou num bope e ficou, agora ele está morrendo porque não tem alguém para corrigir, sabe? Então é importante também a gente pensar nessa governança da sustentação desse ambiente depois que vocês saírem. Eh, então se a gente pudesse, se vocês pudessem, talvez, não sei se os próximos passos, trazer pra gente um diagnóstico com requisitos, menos com solução, mas quais são os requisitos, a gente consegue trazer junto com Valar mais os especialistas da plataforma de de dados aqui para poder olhar para essa visão, entender qual é a melhor solução e propor com vocês. Eh, eu acho que o curto prazo, com certeza Big Cery é a melhor solução.

  
  

### **00:56:54**

  

**Daniely Luz Santos:** Os dados já estão lá. A gente tem um custo hoje de R$ 17.000 dentro do Big Ciry que já tá rodando lá de dados. Poderia ser uma solução. O problema é qual é a solução que a gente faz olhando pro curto prazo, que vai funcionar pro pro médio prazo e que vai expandindo e evoluindo pro longo prazo. Num cenário onde a gente quer cada vez mais inteligência, onde que vocês querem, sei lá, Mateus, construir uma inteligência, um novo indicador que a lei return é um é um resultado de vários indicadores que Mateus constrói lá. E vocês querem usar isso na inteligência de vocês. Se for amarrar no migrar de uma plataforma para outra, não vai funcionar. Então, talvez a gente entender quais são os requisitos principais e a gente consegue chegar do outro lado. Assim, eu acho que pra gente aqui, só para deixar claro, quero super ajudar. Não tenho, eu não sou a pessoa que pede backlog para mim. Eu adoro quando o backlog não fica aqui dentro, mas também não posso deixar de pensar no longo prazo assim. Eu acho que talvez no longo prazo a gente tenha que ter uma solução que atenda eh de uma forma mais estruturada e talvez pensar num usar o S3 para algumas etapas, usar um storage mais barato para fazer os processar esses dados, só disponibilizar depois de finalizado, até porque assim, esses dados eles são super duplicados, tem que ter tratamento.

  
  

### **00:58:18**

  

**Daniely Luz Santos:** Eh, então a gente poderia pensar num num caminho melhor. Acho que vocês trouxer, se vocês trouxerem pra gente esse diagnóstico, a gente consegue dar o próximo passo com uma tranquilidade até.

**Marina Prevot:** Vamos deixar de próximos passos. Então, DPC, vocês estão OK, então, com isso, com construir um diagnóstico para dar sequência com esse assunto.

**Jaime Costa:** Sim, sim. Eh, eu acho que vale até um, talvez um papo anterior, eh, de como a gente DPCs aborda projetos de de MIT aí, quais etapas a gente por quais etapas a gente passa, o que é requisito, o que é entrega de cada um, cada uma delas. E esse diagnóstico ele é construído a quatro mãos. A gente precisa de inputs que vem vêm de vocês, né? Porque vocês, melhor do que ninguém conhecem o ambiente de vocês. Seria o caminho que eu

**Ana Peres:** Boa.

**Marina Prevot:** Да.

**Ana Peres:** Aí,

**Marina Prevot:** M.

**Ana Peres:** Ja.

**Jaime Costa:** sugeriria.

**Ana Peres:** Você passa pra gente então tudo que você precisa de informação, se puder mandar um e-mail com tudo que precisa, aí eu posso ficar aqui responsável por coletar isso com Dani, enfim, com quem mais for necessário, compartilha aqui com eles internamente e aí a gente marca essa próxima conversa com esse

**Jaime Costa:** Так.

**Ana Peres:** pré-requisito, eh, e com esse diagnóstico,

**Jaime Costa:** O diagnóstico a gente a gente usa uma plataforma interativa, então a gente senta,

**Ana Peres:** tá?

**Jaime Costa:** senta, prepara uma agenda, senta e e vai respondendo.

**Ana Peres:** Tá bom,

**Marcos Avelino:** Boa.

**Ana Peres:** combinado? Então eu troco com vocês os próximos

**Marcos Avelino:** Eu vou eu fechou.

**Ana Peres:** passos.

**Marcos Avelino:** Eu vou organizando isso daqui junto com eles e vou te passando,

**Jaime Costa:** Beleza.

**Marcos Avelino:** tá?

**Ana Peres:** Ah, maravilha. Tá bom, gente.

**Marcos Avelino:** Ok.

**Ana Peres:** Muito obrigada, viu, pela disponibilidade.

**Caio Grecco:** Ah.

**Ana Peres:** tempo de todos. Até a próxima.

**Marina Prevot:** pelo tempo,

**Marcos Avelino:** A gente que agradece.

**Marina Prevot:** gente.

**Jaime Costa:** Imagina.

**Caio Grecco:** pessoal.

**Denis Fujito:** Obrigado pessoal

**Renan Trindade:** Valeu,

  
  

### **A transcrição foi encerrada após 01:00:11**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr