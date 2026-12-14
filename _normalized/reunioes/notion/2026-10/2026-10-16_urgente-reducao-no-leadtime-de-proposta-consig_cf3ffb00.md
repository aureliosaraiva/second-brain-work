---
title: "[URGENTE] - redução no leadtime de proposta Consig"
date: 2026-10-16
datetime_madrid: "2026-10-16 14:00"
datetime_brt: "2026-10-16 09:00"
source: notion-meeting-notes
notion_page_id: 3fbed3be185b8122b5aedc94cf3ffb00
notion_url: "https://app.notion.com/p/3fbed3be185b8122b5aedc94cf3ffb00"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 579
raw: _raw/reunioes/2026-10-16_urgente-reducao-no-leadtime-de-proposta-consig/notion-cf3ffb00.md
raw_id: reu-2026-10-16-urgente-reducao-no-leadtime-de-proposta-
---

# [URGENTE] - redução no leadtime de proposta Consig

## Resumo

### Tarefas
- [ ] Publicar métrica de tempo exato de envio de proposta no Datadog via serviço Dataprev
- [ ] Analisar tempo com nova janela de métricas para verificar possíveis melhorias
### Progresso
- Análise de otimização concluída mostrando limite de 7 segundos dentro das otimizações disponíveis
- Identificado que melhorias além desse limite exigirão mudança na arquitetura devido às múltiplas camadas assíncronas
- Trabalho em andamento para melhorar estrutura de aprovação no Power Request Analyzer baseado em classificação de PRs
### Bloqueios
- **Gargalo principal:** A estrutura de decisão e política é o maior gargalo em termos de tempo, não a camada de modelo
- **Code owner:** Bloqueio de PRs pelo code owner impede merge automático
- **Fator humano:** Confiança no processo manual pesa mais que a confiança em merge automático
- **Limitação de rastreabilidade:** O controle termina no POST à API da Dataprev (resposta 200). O tempo de processamento interno da Dataprev até chegar ao aplicativo do cliente está fora do controle de rastreabilidade
- **Métricas inferidas:** Atualmente, o tempo de chegada da proposta à Dataprev é inferido com base em múltiplas requisições, não medido exatamente

## Transcrição

Obrigado.
Pode vir.
Então, bom dia.
Sim, eu estava trabalhando uma forma aí de como a gente melhora o Power Request Analyzer. pra gente ter alguma estrutura de aprovação ali assim, baseado em algum tipo de classificação de PR, sabe? Os PRs não precisam de aprovação humana. Porque o maior problema ali é o code owner, né? Que impede o bloqueio do PR.
Então tem que entender essa dinâmica de como é que a gente faz pra liberar o merge automático. Isso é o que eu compro bastante de um agente.
Eu acho que esse ponto aí de a confiança na pessoa, tipo, manter o processo dela, que é o que ela conhece. Pesa mais do que... Será que realmente repoderia energia automática? Eu acho que pesa é um fator humano, muito mais do que outro.
Eu acho que isso vai facilitar, eu acho que não vai facilitar, ele vai remover o... uma desculpa da falha, da conversa. Daí vai sobrar outra, né, que é só o fator humano. Mas, falamos depois, né?
É, mas um ponto aqui é que assim, o nosso maior gargalo em termos de tempo ele ainda está na estrutura de decisão e política. Então assim, qualquer otimização que a gente faz ali na camada de modelo ali, né, pra, sei lá... retornar mais rápido. O ganho ali é quase irrelevante.
Eu posso também rodar o mesmo processo que eu fiz aqui, para analisar o tempo com essa janela e tentar ver se a gente tem alguma melhora também.
consegue ver esse impacto, né?
Qual é o...
A minha análise falou que é 7 segundos ali dentro da estrutura, dentro das otimizações que a gente tem disponível. E se a gente quiser chegar nesse nível aí, provavelmente a gente vai ter que mudar a arquitetura de como essa informação trafega, porque hoje tem várias camadas assíncronas que existe um limite de otimização que a gente pode fazer.
Eu ia comentar que eu posso puxar uma melhoria hoje no serviço Dataprev, que é publicar no Datadog o tempo exato de que uma proposta foi enviada. É que hoje a gente não consegue ter essa informação, meio que ela é inferida, tá? Ela é inferida com base em um monte de requisições ao longo do caminho, tá? Mas tem uma forma de a gente pegar essa informação exata de quanto tempo a proposta chega a uma data breve, tá?
Independente de quantos componentes ainda estão no caminho, tá? Esse aí a gente vai ter que... vai ficar sempre nessa dúvida de inferir, né, o tempo, né? mas o tempo de saída, de chegada e de saída, a gente consegue medir, tá? Eu vou ajustar isso e já publicar lá. E aí a gente pode usar essa médica aí, inclusive no Datadog, para gerar os alertas de anomalias que a gente possa ver no tempo. Porque qualquer oscilação no meio do caminho, né, vai afetar essa médica.
É que esse aí a gente não controla, né? É que esse eu não controlo, tá, Edu? Esse a gente não tem controle, né? O nosso controle vai até o momento que a gente dá um post na API da Dataprev e recebe 200. Agora, o tempo que essa mensagem dentro da Dataprev chegou pra mostrar no aplicativo, o cliente recebeu um push, sei lá, alguma coisa assim, aparecendo no layout dele, isso aí tá fora do nosso controle de rastreadibilidade.
A gente não consegue ter nada em relação a isso.
