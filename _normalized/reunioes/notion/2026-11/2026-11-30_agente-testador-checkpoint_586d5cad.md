---
title: agente testador checkpoint ‣
date: 2026-11-30
datetime_madrid: "2026-11-30 19:03"
datetime_brt: "2026-11-30 15:03"
source: notion-meeting-notes
notion_page_id: 428ed3be185b81d3822aeaf7586d5cad
notion_url: "https://app.notion.com/p/428ed3be185b81d3822aeaf7586d5cad"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 681
raw: _raw/reunioes/2026-11-30_agente-testador-checkpoint/notion-586d5cad.md
raw_id: reu-2026-11-30-agente-testador-checkpoint-3
---

# agente testador checkpoint ‣

## Resumo

### Tarefas

- [ ] Rodar um novo teste fim a fim no agente testador para verificar se esbarra em algum ponto, mesmo com todos os checks passando
- [ ] Verificar o repositório <code>autofim-c2c-customer-experience</code> e confirmar se o nome correto é <code>autofim-c2c-customer-experience</code>

### Progresso

- O agente testador está abrindo mais de <b>100 PRs por dia</b>
- Já há CPRs sendo gerados por dia — volume comparável ao de um dev em um trimestre
- Às 19h do dia da reunião, o teste fim a fim deu certo
- O agente está constantemente subindo PRTs pequenos no repositório

### Bloqueios

- Suspeita de que o <code>allow auto merge</code> estava <b>desligado</b> no repositório <code>autofim-c2c-customer-experience</code>, o que teria impedido a PR 111 de entrar automaticamente
- Durante a reunião, foi verificado que o auto merge estava <b>habilitado</b> no repositório — a suspeita levantada por Clodo pode ter sido equivocada
- Alterações constantes subindo no repositório podem interferir nos testes, causando falhas intermitentes
- O agente ainda não está com capacidade máxima pois problemas estão sendo resolvidos em paralelo

## Transcrição

<line speaker="A">
E aí, mas o quê?
</line>

<line speaker="B">
Olá.
</line>

<line speaker="B">
Tudo bem?
</line>

<line speaker="B">
Beleza, cara.
</line>

<line speaker="A">
Eu vou...
</line>

<line speaker="C">
Bora lá?
</line>

<line speaker="C">
Não, tranquilo, cara. Coisa rápida aqui. Então, a dúvida que eu fiquei ali do testador é se não tem um ajuste.
</line>

<line speaker="C">
Pra você fazer, que eu te mandei ali...
</line>

<line speaker="C">
E é...
</line>

<line speaker="C">
Onde que tá aqui? Pera aí.
</line>

<line speaker="C">
Olha, o que eu te mandei aqui do que o Clodo pegou, né? Acho que eu achei o motivo da 111 não ter entrado sozinho. Que o autofim do C2C Consumer Experience, ele está com o allow auto merge desligado em settings.
</line>

<line speaker="C">
Então o que acontece é que sempre vai ignorar...
</line>

<line speaker="C">
Mesmo que você esteja com uma Tier 3, entendeu?
</line>

<line speaker="A">
O nome do repo é autofim.
</line>

<line speaker="C">
Aí a dúvida é se você não deveria Autofim, traço C2C, traço Customer, traço Experience.
</line>

<line speaker="A">
Deixa eu dar uma boa espada aqui, para que ele dê um palhão.
</line>

<line speaker="A">
Não, ele está habilitado automédia aqui.
</line>

<line speaker="B">
Aqui, que estranho.
</line>

<line speaker="A">
Aqui diz que ele está habilitado.
</line>

<line speaker="A">
Deixa eu ver aqui se tem alguma coisa...
</line>

<line speaker="A">
Até porque, cara, eu tô fazendo o merge do congelador, né?
</line>

<line speaker="A">
Deixa eu ver aqui, ó.
</line>

<line speaker="B">
Você tem automártir com...
</line>

<line speaker="A">
Deixa eu ver quando que foi o último.
</line>

<line speaker="C">
Mas ele diz que nesse récord, Mas nesse repositório específico, AutoFin, C2C, Customer Experience, se você viu lá, AutoMerge está ligado isso.
</line>

<line speaker="A">
Há sete horas atrás...
</line>

<line speaker="A">
Chegou.
</line>

<line speaker="A">
É.
</line>

<line speaker="A">
Há sete horas atrás ele fez o merge.
</line>

<line speaker="A">
normal Sim?
</line>

<line speaker="A">
Sim, sim.
</line>

<line speaker="A">
Sim, sim.
</line>

<line speaker="C">
Não está ligado, tá bom. Ou o Clodo viajou aqui, sei lá.
</line>

<line speaker="C">
Beleza, então o que eu vou fazer, eu vou tentar rodar um teste fim a fim de novo e ver se esbarra em algum lugar, mesmo ele tendo todos os cheques da...
</line>

<line speaker="A">
E isso, Paulo...
</line>

<line speaker="C">
do teste ali perdinho.
</line>

<line speaker="A">
Faz um outro teste aí, tá?
</line>

<line speaker="A">
A princípio, às 7 horas da tarde deu certo, tá?
</line>

<line speaker="A">
Mas assim, a questão é que está subindo a alteração o tempo inteiro ali no selador.
</line>

<line speaker="B">
Sim.
</line>

<line speaker="A">
Então, às vezes, uma dessas alterações pode ter...
</line>

<line speaker="B">
Tá bom, foi, é.
</line>

<line speaker="A">
É, não vira problema, né?
</line>

<line speaker="B">
Ah, boa, pode ser, pode ser.
</line>

<line speaker="A">
É, porque ele está sempre, cara, subindo o PRT pequeno ali.
</line>

<line speaker="B">
Fechou.
</line>

<line speaker="A">
Só para você ter uma ideia, por exemplo, cara, hoje, por exemplo, A gente fez mais de quase um...
</line>

<line speaker="B">
Valeu.
</line>

<line speaker="A">
o quê? Um pouco mais de 100 pernas. Ele abriu 100 pernas de uma...
</line>

<line speaker="A">
Sim.
</line>

<line speaker="A">
Isso por dia, quem sabe ele está abrindo. E dá para aumentar mais. Só não estou aumentando porque ainda estou resolvendo problemas ainda.
</line>

<line speaker="B">
Caramba.
</line>

<line speaker="B">
Máquina. Não, calma.
</line>

<line speaker="A">
Mas assim, a gente tem CPR por dia, já.
</line>

<line speaker="B">
Nossa, animal.
</line>

<line speaker="A">
Isso é mais do que um dev em um trimestre, tá?
</line>

<line speaker="B">
Muito bom. Cara, eu tô...
</line>

<line speaker="B">
Bizarro.
</line>

<line speaker="B">
Bizarro isso.
</line>

<line speaker="C">
É bizarro, cara.
</line>

<line speaker="C">
Eu vou tentar fazer um fim a fim e entrar sem o Mano. Aí depois eu volto com você. Vamos ver.
</line>

<line speaker="A">
Beleza, então, a Banda Teixeira e a minha vida.
</line>

<line speaker="C">
Falou.
</line>

<line speaker="C">
Valeu, tchau.
</line>

<line speaker="A">
Falou.
</line>
