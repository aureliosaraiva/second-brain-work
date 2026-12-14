---
title: <AF-SD> Planning
date: 2026-07-27
datetime_madrid: "2026-07-27 15:39"
datetime_brt: "2026-07-27 10:39"
source: gemini-meet-notes
drive_id: 1Xn1P_wN1RbGhSTJPEl5SaWTbhQoQxHM2JeikozwyZAo
drive_url: null
owner: daniel.goncalves@creditas.com
language: null
guests: [Aleff Alves Porto, Daniel Gonçalves]
absent: [Aurelio Saraiva, Evandro Chimatti de Camargo]
speakers: [Aleff Alves Porto, Daniel Gonçalves]
has_summary: true
has_transcript: true
transcript_words: 433
transcript_duration: null
raw: _raw/reunioes/2026-07-27_af-sd-planning/gemini-kozwyZAo.md
raw_id: reu-2026-07-27-af-sd-planning
---

# <AF-SD> Planning

## Resumo

Reunião remarcada para 14:00, abordando desenvolvimento de ferramenta interna versus adoção de soluções externas existentes.

**Reagendamento da reunião**
A reunião foi transferida para as 14:00 devido à indisponibilidade dos participantes. Esta foi a única decisão tomada para garantir a presença dos envolvidos.

**Desenvolvimento de ferramenta própria**
Foi iniciada a criação de uma ferramenta interna de revisão de código baseada em um motor externo. A meta é estabelecer um bot sob responsabilidade da equipe.

**Avaliação de estratégia técnica**
Analisou-se a viabilidade de criar produtos internos contra a adoção de ferramentas já existentes. O esforço de manutenção foi identificado como um ponto crítico de reflexão.

## Detalhes

- **Reagendamento de Reunião**: Daniel Gonçalves e Aleff Alves Porto discutem a impossibilidade de participação de Evandro e decidem reagendar a reunião para o período da tarde, estabelecendo o horário de 14h para o encontro ([00:01:52](https://docs.google.com/document/d/1Xn1P_wN1RbGhSTJPEl5SaWTbhQoQxHM2JeikozwyZAo/edit?ouid=108913238464406425154#heading=h.374koir2p2wo)).
  - **Desenvolvimento de Solução Interna de Code Review**: Aleff Alves Porto explica que, na sexta-feira, a equipe trabalhou na criação de uma ferramenta interna similar ao "Code Rabbit", utilizando o motor do "Open Code Review" da Alibaba ([00:01:52](https://docs.google.com/document/d/1Xn1P_wN1RbGhSTJPEl5SaWTbhQoQxHM2JeikozwyZAo/edit?ouid=108913238464406425154#heading=h.374koir2p2wo)). O objetivo é desenvolver um bot próprio que fique sob a responsabilidade da equipe ([00:03:26](https://docs.google.com/document/d/1Xn1P_wN1RbGhSTJPEl5SaWTbhQoQxHM2JeikozwyZAo/edit?ouid=108913238464406425154#heading=h.yhi7g3hqdqwr)).
  - **Avaliação de Ferramentas e Estratégia de Desenvolvimento**: Aleff Alves Porto menciona que Evandro sugeriu o uso de uma ferramenta de terminal para visualizar agentes, e que, em pesquisas próprias sobre IDEs agênticas, identificou uma ferramenta chamada "Orca" que parece ser eficiente. Surge uma reflexão sobre a necessidade e o esforço de manutenção envolvidos na criação de um produto próprio em comparação com a adoção de ferramentas existentes ([00:03:26](https://docs.google.com/document/d/1Xn1P_wN1RbGhSTJPEl5SaWTbhQoQxHM2JeikozwyZAo/edit?ouid=108913238464406425154#heading=h.yhi7g3hqdqwr)).
  - **Definição de Próximos Passos**: Daniel Gonçalves sugere que a equipe discuta o caminho a seguir e o ganho real do desenvolvimento da ferramenta durante a reunião de planejamento, a fim de evitar gastos de tempo desnecessários. Aleff Alves Porto concorda que é importante realizar esse alinhamento durante o encontro da tarde ([00:01:52](https://docs.google.com/document/d/1Xn1P_wN1RbGhSTJPEl5SaWTbhQoQxHM2JeikozwyZAo/edit?ouid=108913238464406425154#heading=h.374koir2p2wo)).

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=QN0scUn80CG4Xr5y95tSDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****
***

## Transcrição

*

 jul. 27, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:01:52**
**Daniel Gonçalves:** Opa, e aí?

**Aleff Alves Porto:** Opa,

**Daniel Gonçalves:** Tudo certo?

**Aleff Alves Porto:** tudo certo. Certo por

**Daniel Gonçalves:** Tudo certo? Eu vi aqui no canal que o Evandro não vai

**Aleff Alves Porto:** aí.

**Daniel Gonçalves:** poder. Eh, só que eu queria passar para de tarde pra gente conseguir fazer hoje

**Aleff Alves Porto:** Ah, boa. Vi aqui.

**Daniel Gonçalves:** ainda.

**Aleff Alves Porto:** Ou acho válido, hein?

**Daniel Gonçalves:** Ver o horário aqui.

**Aleff Alves Porto:** Ah, o Evandro respondeu aqui. Não, beleza, vamos marcar a tarde, então.

**Daniel Gonçalves:** Respondeu.

**Aleff Alves Porto:** Ele não me respondeu aqui que eu tava mandei uma pergunta para ele.

**Daniel Gonçalves:** Ah, é beleza. Eu vou passar para de tarde, acho que 2 horas, tá? OK. Ja. Eh, só pegar uma visão, tipo, o que que eh que que vocês alinharam lá no PR de sexta-feira? Parece que vocês discutiram outras ferramentas aí. Hoje você falou da orca ali.

**Aleff Alves Porto:** Tá boa. Ah,

**Daniel Gonçalves:** M.

**Aleff Alves Porto:** sexta-feira a gente tava construindo o o repo, né, o o produto, o serviço que a gente vai usar para revisar.

### **00:03:26**
**Aleff Alves Porto:** Ah, então a gente tá tentando criar meio que um code rabbit ali nosso,

**Daniel Gonçalves:** Угу.

**Aleff Alves Porto:** que aí a gente vai usar o motor lá do daquele open code review, que é do Alibabá, e por algumas configurações que a gente possa usar aqui. Aí, tipo, vai ser meio que o um bote mesmo, sabe? E aí vai ser meio que responsabilidade nossa. Aí meio que a gente ficou nesse pé. Aí eu tava conversando com o Evandro também, ele viu uma ferramenta lá que é um terminal que ele gostou que tipo dá para ver os agentes rodando ali, tem uma separação melhor. E aí a gente tinha pensado em usar a ferramenta que eu tinha a gente tinha visto e integrar ela no Arden. Só que aí eu eu fui procurar, sabe, sobre ideas agênticas aqui. Que que que tem? Bacana. Eu achei essa orca, cara, e ela é muito boa, sabe? Tipo, aí meio que bateu a consciência aqui de se a se a gente precisa mesmo puxar um produto assim para dar manutenção, coisas desse tipo, sabe?

**Daniel Gonçalves:** Uhum. Não, beleza. A gente pode conversar disso mais sobre na na planin

**Aleff Alves Porto:** Угу.

**Daniel Gonçalves:** ali para ver que caminho que a gente toma, né? Porque se a gente começa a ter dúvida de qual que é o ganho real ali, então eu acho que a gente precisa olhar bem mesmo, né? Se pra gente não gastar tempo à toa também, né?

**Aleff Alves Porto:** Sim, né? Acho que vai ser bom a gente alinhar isso aí à tarde.

**Daniel Gonçalves:** Uhum. Beleza, então.

**Aleff Alves Porto:** Show de bola.

**Daniel Gonçalves:** Valeu,

**Aleff Alves Porto:** Valeu,

### **A transcrição foi encerrada após 00:05:24**
