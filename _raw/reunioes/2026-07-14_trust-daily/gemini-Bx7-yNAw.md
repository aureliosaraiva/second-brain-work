# **ð Observações**  

 jul. 14, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MTRUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?usp=drive_web&tab=t.dssjvu6mghwe) 

  
  

### **Resumo**

Reunião de alinhamento técnico cobriu instrumentação de dashboards, aprovação de deploy, e priorização estratégica do planejamento.  
  
**Instrumentação e Dashboards**  
A equipe definiu a necessidade de instrumentar códigos para geração de logs em dashboards. Decidiu-se priorizar métricas de backend em detrimento de dados de frontend devido à maior confiabilidade.  
  
**Deploy e Arquitetura**  
Aprovou-se o deploy dos widgets de biometria e documentoscopia para produção. O grupo concordou em centralizar e atualizar a documentação de diagramas arquiteturais em repositório dedicado.  
  
**Prioridades e Bugs**  
Ficou definida a realização da planning para alinhar o desenvolvimento de backoffice e OCR. Implementação de fix para condições de corrida em biometria foi priorizada.

  
  

### **Próximas etapas**

  - \[Thiago Lobo Da Silva\] Desestubar códigos: Permitir a geração de logs seguindo os registros de referência.
  - \[Thiago Lobo Da Silva\] Criar PRs de instrumentalização: Realizar os dois envios de modificações nos módulos customer de ordem e customer de web.
  - \[Thiago Lobo Da Silva\] Criar réplica de dashboard: Finalizar a cópia visual para o monitoramento da nova esteira.
  - \[Luiz Morais\] Buscar diagramas arquiteturais: Localizar desenhos de visão para atualizar a documentação técnica.
  - \[Luiz Morais\] Aprovar dashboard em produção: Solicitar permissão da equipe técnica para realizar o deploy em ambiente de produção via canal Tech.
  - \[Luiz Morais\] Solicitar acesso Mixpanel: Requisitar entrada na ferramenta conforme solicitado pelo Felipe.
  - \[Guilherme Malinski\] Marcar planejamento: Agendar a reunião com o time entre as 14 e 15 horas.
  - \[Guilherme Malinski\] Alinhar design: Conversar com a Rafa para organizar as demandas de interface.
  - \[Gustavo Akira Uekita\] Corrigir bug Trust: Abrir uma solicitação para ajustar a race condition na emissão de eventos pendentes no sistema.
  - \[O grupo\] Atualizar documentação: Criar um esforço coletivo para centralizar os diagramas de visão arquitetural no repositório.

  
  

### **Detalhes**

  - **Discussão sobre a Copa do Mundo**: Luiz Morais, Gustavo Akira Uekita e Thiago Lobo Da Silva conversam sobre os jogos das semifinais da Copa do Mundo, focando na partida entre Espanha e França, prevista para as 16h ([00:01:28](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.9gils7g034p2)). Gustavo e Thiago analisam o favoritismo da França, mas expressam preferência por uma possível final envolvendo a Inglaterra, comentando sobre a imprevisibilidade do campeonato ([00:02:54](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.uxc4pguh8bq2)). O grupo também relembra momentos históricos, como a cabeçada de Zinedine Zidane na final da Copa de 2006 contra a Itália ([00:04:00](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.urltremyju0e)).
  - **Instrumentalização e Dashboard de Validação**: Guilherme Malinski inicia a reunião e Thiago Lobo Da Silva solicita apoio sobre a tarefa de dashboard em "stage validation", mencionando a falta de dados e dúvidas sobre a necessidade de novas métricas ou códigos ORL específicos. Luiz Morais esclarece que a tarefa exige instrumentalização, especificamente "desestubar" códigos para geração de logs, seguindo o padrão de dois PRs anteriores em "customer\_order" e "customer\_web", além da criação de uma réplica do dashboard ([00:04:57](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.5ovey2j4cyb9)).
  - **Documentação e Diagramas Arquiteturais**: Luiz Morais elogia o progresso da documentação e sugere a inclusão de diagramas de visão arquitetural. Gustavo Akira Uekita explica que existe um repositório específico para esses diagramas, embora esteja desatualizado, e o grupo concorda em centralizar e atualizar esses recursos nesse local para manter a visibilidade ([00:07:16](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.a17exq4s45iz)).
  - **Status das Tarefas e Dashboards**: Luiz Morais relata a criação do dashboard que já alimenta alguns painéis, embora tenha sido bloqueado para uma discussão sobre trade-off ([00:08:34](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.s3gc9hjni18j)). Thiago Lobo Da Silva informa a conclusão da documentação de sua tarefa e a submissão de um PR para revisão, estando disponível para novos itens ([00:05:59](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.4vxh60uv97bl)). Gustavo Akira Uekita detalha a conclusão de testes para o "Structured Document" e a adição de eventos do Segment nas telas de sucesso e erro de biometria ([00:08:34](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.s3gc9hjni18j)).
  - **Correções no Trust e Orquestrador**: Gustavo Akira Uekita descreve correções realizadas no "Trust", incluindo um fix para testes intermitentes que falhavam após um certo horário e um ajuste no "provider fallback" para lidar com vendors que não possuíam eventos nos últimos 5 minutos ([00:10:25](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.km8y3ispnqy1)). Luiz Morais confirma que o dashboard reflete as novas informações, e Gustavo destaca a substituição de monitores baseados em logs por métricas de captura para eliminar falsos positivos e alarmes incorretos ([00:11:46](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.78huyed7bhk6)).
  - **Acesso ao Mixpanel e Proposta de Deploy**: Luiz Morais solicita acesso ao Mixpanel para Felipe e propõe o deploy imediato dos novos widgets de biometria e documentoscopia para produção. Luiz argumenta que a baixa volumetria e o fato de estarem apenas na "nova esteira" tornam o teste em produção mais eficiente ([00:12:59](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.fdcpihc4ex3s)). Gustavo Akira Uekita e Thiago Lobo Da Silva concordam que não há impactos negativos ou impedimentos para esse deploy ([00:14:21](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.g86h5pcvnlmn)).
  - **Limitações de Métricas Client-Side**: Gustavo Akira Uekita enfatiza que a equipe deve priorizar métricas do dashboard de backend, divididas por provedor, em vez de métricas de frontend. Gustavo explica que eventos de frontend podem ser imprecisos devido a fatores como ad blockers, falhas na internet do cliente ou perda de requisições, tornando os dados de backend a fonte mais segura ([00:16:40](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.l4rru4rtqa4l)).
  - **Agendamento da Planning**: Guilherme Malinski propõe o agendamento de uma reunião de planejamento, e o grupo (Luiz, Gustavo e Thiago) concorda em realizar a planning hoje, no horário das 14h às 15h ([00:17:52](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.es5x3a2hpo2)).
  - **Tarefas Futuras e Backoffice**: Guilherme Malinski alinha as próximas prioridades, incluindo o backoffice e a solução adicional de documentoscopia, observando que os testes de OCR foram aprovados pela equipe de fraude ([00:17:52](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.es5x3a2hpo2)). Luiz Morais comenta que a demanda de backoffice é pequena, focada na renda confirmada, e não competirá com outras prioridades, permitindo a paralelização com a tarefa de OCR. Guilherme planeja alinhar detalhes com a equipe de Design às 14h ([00:19:38](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.6tfjw6xoov9x)).
  - **Investigação de Bug em Eventos Pendentes**: Gustavo Akira Uekita identifica um bug que gera eventos de biometria como "pendentes" dentro do Trust, causando condições de corrida (race conditions) em capturas concorrentes ([00:20:36](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.j2tzgvohdyw0)) ([00:22:28](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.3rwwctiic5u5)). Gustavo explica que, devido a tempos de espera e timeout, o sistema gera múltiplos eventos quando o processo demora, resultando em erros. Para apoiar a equipe de Components, que está com pessoal reduzido devido às férias de Gabriel, Gustavo decide implementar o fix pessoalmente para tratar corretamente os estados de pendência ([00:21:37](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.nvv5v6n0rmho)) ([00:23:32](https://docs.google.com/document/d/1Qlekahe3uRFiAO93GcXr5KZvmON9EmJ9pOWBx7-yNAw/edit?ouid=108913238464406425154#heading=h.9jp2c61yyqdc)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8MvrMJcKMR1yAiSTIh2iDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 14, 2026

## **\[Trust\] Daily - Transcrição**

### **00:01:28**

  

**Luiz Morais:** Bom dia. Bom dia, Kira. Opa, tudo bom? E aí, Thagão?

**Thiago Lobo Da Silva:** Bom dia,

**Gustavo Akira Uekita:** B

**Luiz Morais:** Ó,

**Thiago Lobo Da Silva:** pessoal.

**Luiz Morais:** alguém sabe qual vai ser os jogos da semifinal hoje?

**Gustavo Akira Uekita:** sem se da Argentina e da Inglaterra. Hoje é Espanha e França.

**Luiz Morais:** Quem ganhar já vai pra final, né?

**Gustavo Akira Uekita:** É, quem ganhar vai pra final.

**Thiago Lobo Da Silva:** F.

**Gustavo Akira Uekita:** Hoje é o melhor jogo. Das duas semifinais.

**Luiz Morais:** Que horas?

**Gustavo Akira Uekita:** Hoje é o melhor jogo.

**Luiz Morais:** Que horas vai ser? Sabe?

**Gustavo Akira Uekita:** Aí é uma boa pergunta.

**Thiago Lobo Da Silva:** 4

**Gustavo Akira Uekita:** 4 da tarde.

**Thiago Lobo Da Silva:** horas.

**Luiz Morais:** ser mais tarde.

**Gustavo Akira Uekita:** Muito bom. Nossa. Aí o nossa, mas eu sei que esse jogo de hoje é power. As últimas vezes que eles se encontraram foi jogo de 5 a qu dois a três a do jogo meio

**Thiago Lobo Da Silva:** É,

**Gustavo Akira Uekita:** que lá cá.

  
  

### **00:02:54**

  

**Thiago Lobo Da Silva:** cara, eu estou sentindo, tô com sentimento que vai dar, que vai da Espanha, hein?

**Gustavo Akira Uekita:** Ô, não é, não é um sentimento infundado não. Eu acho que dá para, eu acho que dá jogo.

**Thiago Lobo Da Silva:** É, acho que futebol surpreende às vezes,

**Gustavo Akira Uekita:** Vai ser um jogo bem pegado.

**Thiago Lobo Da Silva:** né? tá muito favorita, muito favorita aí a França.

**Gustavo Akira Uekita:** Sim,

**Thiago Lobo Da Silva:** De

**Gustavo Akira Uekita:** sim.

**Thiago Lobo Da Silva:** repente,

**Gustavo Akira Uekita:** A França normalmente é a França é favorita, mas vamos ver o que dá, né? Que famoso todo pode acontecer. Já vi, a gente já viu tanta zebra nessa copa, né?

**Thiago Lobo Da Silva:** exatamente. E eu e eu acho da Inglaterra também.

**Gustavo Akira Uekita:** Ah, não. Eu também acho que vai dar Inglaterra.

**Thiago Lobo Da Silva:** E eu acho, e eu tô, se fosse para,

**Gustavo Akira Uekita:** Eu

**Thiago Lobo Da Silva:** para eu apostar um pouco de torcida também seria Espanha e Inglaterra e Inglaterra campeã.

**Gustavo Akira Uekita:** ah, para mim, para mim assim, na final vai ser muito um jogo de nervoso, né?

  
  

### **00:04:00**

  

**Gustavo Akira Uekita:** Tipo, as duas seleções são bem jovens,

**Thiago Lobo Da Silva:** É,

**Gustavo Akira Uekita:** pensou pensar, né?

**Thiago Lobo Da Silva:** sim.

**Gustavo Akira Uekita:** Tipo, ninguém tem experiência em Copa, ninguém ganhou copa. São duas seleções que não t copas assim. Então, ia ser bem bem complicado. É diferente se fosse, sei lá, uma França, porque a França tá nas últimas três finais quase. Você pegar essa,

**Luiz Morais:** Vocês lembram de

**Gustavo Akira Uekita:** né, no caso.

**Luiz Morais:** Zidani?

**Gustavo Akira Uekita:** Nossa, jogava demais.

**Luiz Morais:** Demais, cara. Teve uma vez que ele irritou cabeçada no peito do outro, cara.

**Gustavo Akira Uekita:** Eterna cabeçada de Dani.

**Luiz Morais:** Derrubou o cara na

**Thiago Lobo Da Silva:** uma final, né?

**Luiz Morais:** hora.

**Gustavo Akira Uekita:** Sim, afinal contra Itália,

**Thiago Lobo Da Silva:** Doideira.

**Gustavo Akira Uekita:** se eu não me engano, em seis, é

**Luiz Morais:** Ali,

**Gustavo Akira Uekita:** 2006.

**Luiz Morais:** acaque naquela época.

**Guilherme Malinski:** E aí, galera?

**Gustavo Akira Uekita:** Muito bem.

  
  

### **00:04:57**

  

**Guilherme Malinski:** Bom dia.

**Luiz Morais:** Bom dia, Gu.

**Gustavo Akira Uekita:** Beleza.

**Guilherme Malinski:** Beleza.

**Gustavo Akira Uekita:** Eu acho que vai ser a gente. O Henrique recusou o conv a daily de hoje. Vou eu vou compartilhar a tela aqui. Beleza. Começar da direita paraa esquerda.

**Thiago Lobo Da Silva:** Boa. Esse do dashboard que tá em stage validation. É, eu falei com o Luiz ontem, acho que eu consegui entender mais ou menos, mas não tem dados aparentemente, né? Ou eh precisa de uma ORL com código específico ali ou ã precisa criar novos novas métricas. Eu não entendi, Luiz. Se puder me apoiar aí.

**Luiz Morais:** Isso. Pronto. Depois a gente troca mais uma ideia. Aí tem até uma informação nova que pode impactar na tua.

**Thiago Lobo Da Silva:** Угуm.

**Luiz Morais:** Mas já deixando um uma contribuição nessa parte aí, o que você vai conseguir fazer agora é mais instrumentalizar mesmo. Yeah.

**Thiago Lobo Da Silva:** Yeah.

**Luiz Morais:** É, vai precisar desestubar umas uns códigos para poder ele gerar logs,

  
  

### **00:05:59**

  

**Thiago Lobo Da Silva:** M.

**Luiz Morais:** que até tem, mas não tava conectado a Lips, se engano, do data do Dog Run e do server log. tem uns PR eh, eh, tem dois PRs, você pode usar como referência, vai ser bem parecido. Aí você basicamente fazer esses dois PRs e depois criar o que eu fiz,

**Thiago Lobo Da Silva:** Mhm.

**Luiz Morais:** eu criar a réplica do dashboard e daqui a pouco eu explico um, entre aspas, bloqueio pra gente fazer um tradeoff aí, mas vai ser bem parecido o caminho. Resumindo, é um PR de instrumentalização no customer de orden outro no custum de web e a criação do dash mais essa outra estratégia pra gente testar que a gente fala mais um po dele

**Thiago Lobo Da Silva:** Beleza,

**Luiz Morais:** para não entrar muito aqui se não

**Thiago Lobo Da Silva:** não fechou. Eu qualquer coisa mais explicação, abre esse PR também aí para seguir no mesmo padrão que os outros e tentar desentubar esses logs. Sobre o tá em progresso, basicamente terminei a documentação, tô subindo PR aqui, só tô dando review no que foi feito. Aí tô pronto para se preciso criar esses essa tarefa para abrir esse novo PR ou senão para pegar outra ali, né? No geral tudo indo bem aqui, sem impedimentos.

  
  

### **00:07:16**

  

**Gustavo Akira Uekita:** Bom, eh, boa pessoal.

**Luiz Morais:** Boa. Essas docs, eh, tá ficando bem bacana. Eh,

**Gustavo Akira Uekita:** Luis.

**Luiz Morais:** depois eu tava reparando que a gente poderia criar um pouco mais de diagramas de visão arquitetural na nossa box. Vou procurar algumas para puxar alguns desses aí, depois de repente a gente fazer um esforço coletivo aí de tornar um pouco mais

**Gustavo Akira Uekita:** É,

**Luiz Morais:** visual

**Gustavo Akira Uekita:** é que tem uma eh que tem um lugar específico que a gente coloca essas essas esses diagramas,

**Luiz Morais:** lá naquele repositório,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** né?

**Gustavo Akira Uekita:** É, tem um repositório específico pra gente,

**Luiz Morais:** Bem desatualizado lá.

**Gustavo Akira Uekita:** tá bem desatalizado, mas assim, é lá que a gente coloca normalmente os diagramas. A gente tem queizar lá, mas deixar lá centralizado fica melhor pra gente também ter exibilidade tanto dos outros projetos quanto a gente não ter que procurar nenhum outros lugares, né?

**Luiz Morais:** Inclusive é o padrão, os outros projetos estão seguindo, né?

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** manter. Pronto. Falando da tesquec, essa do dashboard, como eu falei, crieios o, na verdade, eu tinha criado ontem e TG8 dele fez umas sugestões que o o Alcova passou nesses PR de instrumentalização.

  
  

### **00:08:34**

  

**Luiz Morais:** Eh, criei o dashboard, já está alimentando alguns painéis. Ã, mas eu coloquei em blocked para eh fazer um tradeof com vocês. Na verdade, eu vou propor a gente subir logo para produção, porque vai ser mais tranquilo a gente testar esses outros painéis já com ele em produção. Mas a gente fala em pós- peguei essa outra de adicionar nas telas de sucesso os eventos lá do segment. Já coloquei aqui pra revisão e o épico acabou. Não tem mais nada em tudo. Eu vou precisar até ver qual a próxima prioridade.

**Thiago Lobo Da Silva:** M.

**Luiz Morais:** Minha parte é isso.

**Gustavo Akira Uekita:** Boa. Ô, Luiz, eh, da minha parte, opa, da minha parte, eu ontem coloquei para Don a questão tanto das de alguns testes que faltavam em Structured Document para atingir o coverage mínimo. Adicionei também nas telas de sucesso erro as introdução de eventos do segment, né? Então, a gente agora tem os elementos do segmento de biometria. Em relação a teve alguns fixs que eu tive que fazer em trust, um de um teste intermitente que a gente estava tendo lá quando bati o clock a partir de um certo horário, eu fiz esse esse fix tanto quanto outro de alguns algumas partes da orquestração tava com o provider fallback, sem considerar vendors que não tinha tinham eventos no heads.

  
  

### **00:10:25**

  

**Gustavo Akira Uekita:** Então o que que acontecia? Se um um provider não tivesse um evento no RS, ou seja, ele nunca tivesse sido usado nos últimos 5 minutos, ele meio que era descartado como fall. A gente resolveu isso, já tá funcionando tudo certinho, o orquestrador tá pronto, já tem evidências lá no canal que eu mandei tanto pro Luiz quanto pro Thago. E da minha parte agora eu tô fazendo a adicionando data do gram alguns cliqus e alguns e alguns page views mais específicos para structur document para eu poder instentalizar de forma melhor os dashboards.

**Luiz Morais:** aqui. Eh, eu vi que o eu vi que o FBC gerou é sobre a testa. Eu vi que o FB registrou lá no dashboard. Estão acompanhando você aquela questão do erro rate, eh, os outros painéis estão batendo com a nova informação.

**Gustavo Akira Uekita:** Sim. Eh, os painéis estão batendo. A única questão é que quando você simula em stage, né,

**Luiz Morais:** Bom,

**Gustavo Akira Uekita:** aqueles 50 erros, o error rate vai pro espaço, né, porque vai ter 50€ tecnicamente de um request que não existe. Então não vai ter nenhuma entrada em específico, mas vai teror, mas vai ter erros.

  
  

### **00:11:46**

  

**Gustavo Akira Uekita:** Então é, vai ficar meio estranho.

**Luiz Morais:** não precisa atualizar o o dashboard não, né? as mudanças não fez a regressão.

**Gustavo Akira Uekita:** Não, não teve nenhuma regressão em relação aos dashboards de orquestração eh e nem de provoider. Yeah. Ah, das únicas questões que eu fiz em relação a mudar monitores do dashboard foi em questão de monitores que estavam baseado em logs, né? A gente tinha um monitor que baseava em log para conversão. Eu troquei ele pra gente se basear nas métricas de captura. Aí vocês podem perceber que a gente não tá tendo muit tantos monitores aptando com erros falsos, né? Falsos positivos. Tanto que desde ontem a gente tá sem nenhum monitor aptitando, graças a Deus. Hum. Sem falsos positivos agora em trash radar e tanto em trash warnings também.

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** Agora a gente pode pind

**Luiz Morais:** Zerou aí voz dele. Pronto. Antes disso, um assunto relacionado.

**Gustavo Akira Uekita:** Угуm.

**Luiz Morais:** Eh, coloquei um link no chat. O Felipe, ele passou para solicitar acesso ao mix panel, viu?

  
  

### **00:12:59**

  

**Luiz Morais:** Já vou abrir o meu aqui na empresa dele também. Eh, pronto. Sou pro dashboard. Eh, a minha proposta é colocar logo paraa produção, verificando contínuo de apestação, ele já tem um dashboard que já puxa dados de produção, sendo que entre aspas que muito mais do BFF, do back, mas se a gente virar logo, a gente vai poder aproveitar mais códigos deles, poder compartilhar mais coisas com ele, ele vai ser mais tranquilo de testar, porque lá inclusive tem mais massa de dados natural. A volumetria tá baixa, não tem problema a gente subir de vez. Qualquer regressão,

**Gustavo Akira Uekita:** Eu

**Luiz Morais:** qualquer bug que ainda existir em algum fluxo, não óbvio, não vai impactar porque a volumeta tá muito pequeno. Então eu não vejo nenhum impedimento a gente subir pra produção. Vocês enxergam o que que vocês acham? A gente já pode subir logo, Gui também.

**Gustavo Akira Uekita:** não vejo nenhum impacto em produção, porque o que a gente tá fazendo é instrumentalização agora, então a gente não tá meio que fazendo nenhum tipo de modificação de pack. Além do mais, mesmo que a gente for fazer a própria virada, né, para novo edit, senão já fez, eh, não tem também por causa que o a volometria é baixíssima.

  
  

### **00:14:21**

  

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Lembrando que é só no autoe não é benéf benéfes,

**Gustavo Akira Uekita:** sim, é só no na nova esteira.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Isso é só na nova esteira. Então, a gente estaria na menor velometria que a gente tem numa porcentagem baixíssima. que tá passando dois, três lit às vezes vai agora tá passando cinco,

**Luiz Morais:** Bom dia,

**Gustavo Akira Uekita:** mas é poucos litão. Às vezes eu não tinha nem dado para verificar em instructor document, sendo bem sincero, demorava bastante para eu poder checar se estava funcionando alguma Bonificação. ou alguma questão de instrumentalização, então não vejo problemas.

**Luiz Morais:** Thagão de enxerga alguma objeção pra gente subir logo pra produção. São os novos widget de biometria e documentoscopia.

**Thiago Lobo Da Silva:** Não, também não. Tranquilo. Concordo que eu

**Luiz Morais:** Gu, se tiver falando, tá mutado. Gu,

**Guilherme Malinski:** Não, não falei nada não. Acho que do meu lado eu não,

**Thiago Lobo Da Silva:** tirei.

**Guilherme Malinski:** eu não sei, né?

**Luiz Morais:** boa,

  
  

### **00:15:29**

  

**Guilherme Malinski:** Acho que o Gu respondeu ali se vai ter impacto ou não, mas eu concordo que vocês decidirem.

**Luiz Morais:** boa. Como Henrique não tá na dele, eu vou só deixar uma trad lá no no canal também, Tec. Inclusive que o pessoal tá tec geral pra gente subir vai facilitar bastante esses testes dos novos das. Tô fechado minha parte era só isso.

**Gustavo Akira Uekita:** É em questão dos dos monitores do rapidinho aqui. É rapidinho mesmo aqui.

**Guilherme Malinski:** Não, pode ficar à vontade.

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** Pod.

**Gustavo Akira Uekita:** é, não, rapidinho. Eh, em relação aos dashes, né, pessoal, eh, eu não vejo tanto problema. A gente tá instentalizando, etc., Mas a gente, só para deixar bem claro, a gente já tem as coisas no mixpanel, então quando cheg subir as coisas no BTS, provavelmente já vai entrar no dash do mix que já existe. Então a gente tá já instrumentalizado em relação a isso. E em questões de frontend, tá? Eu prefiro me basear no para baixas volumetrias, que nem essas, por causa que nem todos os eventos de frontend vão chegar até a gente, tá pessoal?

  
  

### **00:16:40**

  

**Gustavo Akira Uekita:** A gente tem várias questões em relação ao frontend e métricas, porque pode ter ADBlock, internet do cliente, vai dar alguma requisição do datado dooc, temos n questões em relação ao cliente, o client, né? Então eu tô me baseando muito por questões do dashboard de backend que dividido por provedor, então isso já deixa a gente bem seguro em relação às coisas, tá bom? Então não tem pressa em relação à instrumentalização. A gente pode ir fazendo de acordo com que o time de orquestração também concordar e a gente vai indo nesse sentido.

**Thiago Lobo Da Silva:** Beleza.

**Luiz Morais:** Isso aí.

**Gustavo Akira Uekita:** Pode falar aqui.

**Guilherme Malinski:** Vocês têm mais algum ponto? Vocês boa? É que pelo que eu tô vendo aqui no board, a gente tá perto de finalizar as tarefas que a gente já tinha aqui também e eu já tenho algumas para poder

**Luiz Morais:** Não.

**Gustavo Akira Uekita:** Não.

**Guilherme Malinski:** passar aí. Eu não sei se vocês querem que eu marque uma planing para hoje ou para amanhã à tarde. Não sei como que vocês estão aí até finalizar tudo. M.

**Luiz Morais:** Para hoje, para mim seria ótimo, porque eu acabei de mandar a última aqui para review.

  
  

### **00:17:52**

  

**Luiz Morais:** Não tem nenhum intiu. E aí não tenho, entre aspas, eh, nada priorizado para fazer agora.

**Guilherme Malinski:** Boa. Como que vocês estão hoje?

**Gustavo Akira Uekita:** Eu eu tô

**Guilherme Malinski:** Das 3 às 4 ali vocês estão Tá tranquilo para vocês?

**Thiago Lobo Da Silva:** Das trê à quatro tenho dois manos

**Gustavo Akira Uekita:** livre.

**Luiz Morais:** também é um ano ou

**Thiago Lobo Da Silva:** aqui.

**Guilherme Malinski:** Opa, perdão. Das das duas às três,

**Luiz Morais:** três.

**Guilherme Malinski:** desculpa, das duas à três.

**Luiz Morais:** Tô livre.

**Thiago Lobo Da Silva:** As duas três também.

**Gustavo Akira Uekita:** Eu tô

**Guilherme Malinski:** E você, Thiago?

**Gustavo Akira Uekita:** livre,

**Guilherme Malinski:** Tranquilo também? Não ouvi.

**Thiago Lobo Da Silva:** também. Duas, as três de boa.

**Guilherme Malinski:** Boa. Vou marcar aqui.

**Gustavo Akira Uekita:** p\*\*\*\*.

**Guilherme Malinski:** Aí eh, só para alinhar aqui rapidinho. Eu vou passar aquela do backoffice e a solução adicional de documentoscopia pra gente já começar a puxar e fazendo ela, tá? O OCR também a gente já finalizou lá o teste com a certa e o time de fraude

  
  

### **00:18:37**

  

**Gustavo Akira Uekita:** Ja.

**Guilherme Malinski:** aprovou também. Eu só vou criar lá o card, mas daí a gente faz a após finalizar de documentoscopia ali sem muita pressa. Aí a gente vai vendo conforme o tanto de tarefa que a gente for gerar pra gente não ficar com muita coisa em paralelo ali e sei lá, se surgir uma repriorização muito rápido ali do time de nova arquitetura, a gente não fica aqui fazendo que nem a gente fez lá com biometria e documentoscopia, né? Faz tudo até o fim para perto de entregar para poder repriorizar. Então eu vou tentar deixar duas ao mesmo tempo ali pra gente ir fazendo todo mundo junto as tarefas. Se vocês sentirem que o ritmo tá muito bom, daí eu passo sempre três ali ao mesmo tempo. Aí a gente vai se alinhando, tá? Mas daí a gente vai vendo junto. Eh, aí o do backofice,

**Luiz Morais:** Так.

**Guilherme Malinski:** acho que só para só para finalizar, eh, uma vez que eles ajustam lá os motivos para um, funciona para todos. Acho que o Luiz já viu lá na TR, isso daí vai ser muito bom pra gente. A gente só vai se preocupar mesmo ali no front num adicional que é a renda confirmada.

  
  

### **00:19:38**

  

**Guilherme Malinski:** E aí eu vou falar com a Rafa de design hoje das umas duas ali. Aí até a plen eu já consigo finalizar esse alinhamento ali com ela também,

**Luiz Morais:** Tá,

**Guilherme Malinski:** tá?

**Luiz Morais:** Gui, eu sei que vai discutir lá na plan, mas a essa pendência do backoffice vai ser bem pequena, viu? Porque o que já tem parte do que ele falou ontem,

**Guilherme Malinski:** Sim.

**Luiz Morais:** a gente vai precisar alinhar. Já tinha até dois PRs e mas parece que ele fez em gráfico bloqueado, mas parece que ele fez uma mudança e ele mesmo já criou o PR, então vai até se tornar desnecessário, mas vai sobrar só aquela questão da renda lá e aquilo também é uma ou duas tesques no máximo. Então o backoffice vai ser algo que não vai concorrer muito com as outras demandas. Eu falo isso porque você falou que ia colocar duas, no máximo três. Então o backoffice vai quase 0.25. Aí não vai ser uma demanda que vai concorrer com as outras, ela vai ser muito rápido,

**Guilherme Malinski:** mesmo a gente salvando na lap,

**Luiz Morais:** viu?

**Guilherme Malinski:** tendo que salvar lá em person também informação da renda confirmada.

**Luiz Morais:** Muito rápido, Claudinho.

  
  

### **00:20:36**

  

**Luiz Morais:** Foi muito rápido, até porque já tem muitas referências, já tem uma estrutura de crush lá no backoffice que a gente já puxa queries,

**Guilherme Malinski:** Então,

**Luiz Morais:** não precisa fazer autenticação, essas coisas, é muito rápido de fazer algo assim. uma ou duas tescas. Isso daí,

**Guilherme Malinski:** aí, então,

**Luiz Morais:** viu?

**Guilherme Malinski:** show de bola. Então, dá para dá para paralelizar com a do CR, então, que daí ela já tá liberada pra gente puxar também.

**Luiz Morais:** Ja.

**Guilherme Malinski:** Então,

**Gustavo Akira Uekita:** S Pessoal,

**Guilherme Malinski:** beleza. Show de bola,

**Gustavo Akira Uekita:** só a última coisa que eu lembrei agora, eu tô investigando um bug que é em relação à emissão

**Guilherme Malinski:** então.

**Gustavo Akira Uekita:** de eventos pending dentro de Trust. A gente tá tem alguns cenários aonde a gente tá emitindo eventos de biometria como a independentes. Eu vou dar uma, eu vou eu tô investigando isso, provavelmente eu vou abrir um PR hoje à tarde em relação a isso, tá? Mas é um fix até aqui básico que a gente teve um caso em que é te race congition de duas capturas, uma como pending a outra como rejected.

  
  

### **00:21:37**

  

**Gustavo Akira Uekita:** A pending ela não não fique tranquilo,

**Luiz Morais:** Foi aquela do orquestrador do da nova esteira.

**Gustavo Akira Uekita:** eu não tenho nem nenhuma relação com o orquestrador.

**Luiz Morais:** É porque teve um da Nova Esteeira também que foi no mesmo segundo,

**Gustavo Akira Uekita:** O orquestrador tá bem.

**Luiz Morais:** centésimos

**Gustavo Akira Uekita:** Ah, não. Esse daí é uma essa aí é uma race congestion de criação,

**Luiz Morais:** depois.

**Gustavo Akira Uekita:** né? Race com criação. O pessoal de auto equity auto equity é lá com o pessoal do malvar. Eles estão resolvendo essa parte pra gente.

**Luiz Morais:** Eles quem fazem a chamada, eles que têm queelar.

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** Mas a gente talvez tenha que ver aí da impotência nossa,

**Gustavo Akira Uekita:** Eles estão resolvendo.

**Luiz Morais:** viu?

**Gustavo Akira Uekita:** Ah, não, eles estão fazendo exatamente isso.

**Luiz Morais:** Uma checada.

**Gustavo Akira Uekita:** Na verdade, eles estão fazendo, eles estão fazendo um inersor de indepotência. Então, a gente tá conversando com eles sobre algumas questões lá de ah, quais campos, quais campos considerar, etc. pessoal de Compon está liderando essa frente, mas provavelmente eles vão resolver isso pra gente, tá?

  
  

### **00:22:28**

  

**Gustavo Akira Uekita:** Então a gente pode ficar mais tranquilo em relação a isso. Eh, em relação a esse problema é mais sobre risk conditions e análise em biometria, que tem duas análises correndo ao mesmo tempo e aí uma delas vai primeiro, mesmo elas sendo pending, por exemplo, eh por causa de um erro que dá na único intermitente, por exemplo, a gente vai lá, chama único, a único dá um erro e a gente retorna um erro para trush, né? dá um erro na análise aí serve com pend, né, como pendente

**Luiz Morais:** Já chegou se não é concorrência entre o Calback e o Poli.

**Gustavo Akira Uekita:** ainda. Eh, não, na verdade é por causa que tem duas coisas no backend rodando.

**Luiz Morais:** M.

**Gustavo Akira Uekita:** Pensa assim, eu tenho três, eh, o cliente fez duas capturas, enquanto essa daqui não finalizou, ele já fez a outra e já foi para para Único de novo.

**Luiz Morais:** Ah, são capturas concorrentes, né?

**Gustavo Akira Uekita:** É, são capturas concorrentes.

**Luiz Morais:** Ó, tem uma certa, pode ter uma certa concorrência entre o início do poli e o callback.

**Gustavo Akira Uekita:** Então,

**Luiz Morais:** A gente pode ficar esperando o callback, se ele demorar, a gente faz um pol também.

  
  

### **00:23:32**

  

**Gustavo Akira Uekita:** ah, não, mas isso daí a gente já tá, eu acho que até tá implementado. O problema é que mesmo com o polling,

**Luiz Morais:** Tak.

**Gustavo Akira Uekita:** há o único que tá demorando para para processar. Então, então meio que tipo assim, como a gente tem um um timeout definido, ele bloqueia, né? ele vai dar um erro e ele vai tentar fazer uma nova captura. Então mesmo a gente fazendo pól na único,

**Thiago Lobo Da Silva:** Amen.

**Gustavo Akira Uekita:** a gente teria esse problema por causa que o processo demorou mais do que o cliente recebeu o erro do pollen, né, que tem o tempo limite e ele refazer a captura. Aí ele fez refez a captura, foi lá paraa análise e e deu esse problema. O que que eu vou fazer? Eu vou primeiro considerar que pending não finaliza, finaliza a biometria porque não faz sentido finalizar uma biometria pend. Segundo, eu vou eu vou só isso já resolver nosso problema, tá? Sendo bem sincero,

**Luiz Morais:** É porque ele aceita a próxima,

**Gustavo Akira Uekita:** porque todas as outras Exato.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** A próxima vai tá rejected e aí, por exemplo, como mesmo dando race congition, a próxima vai ser considerada e o resultado vai tá correto, né? que teve um caso em Altecity que a pessoa fez eu acho que umas cinco, seis biometrias que tá retornou como pente, que o pessoal foi para reprocessamento e e ela tentou de novo, de novo, de novo, de novo. Então, é bom a gente resolver esse caso rápido. Eu não sei se isso seria uma demanda pra gente ou para components, mas eu considerando que só tem uma pessoa em components,

**Luiz Morais:** Gabriel tá de férias.

**Gustavo Akira Uekita:** eu vou fazer.

**Luiz Morais:** Acho que é melhor fazer

**Gustavo Akira Uekita:** Exato. Eu eu pensei exatamente nisso, que como só tem eles,

**Luiz Morais:** logo.

**Gustavo Akira Uekita:** né? Só só tá com Gabriel é bom a gente só tá com Samuel é bom a gente fazer para dar um apoio pro pessoal. Beleza pessoal?

**Luiz Morais:** Beleza.

**Gustavo Akira Uekita:** Foi isso a nossa D. Um bom dia e um bom trabalho pessoal. Até até plan.

**Thiago Lobo Da Silva:** Так.

**Luiz Morais:** Valeu, pessoal. M.

  
  

### **A transcrição foi encerrada após 00:25:39**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr