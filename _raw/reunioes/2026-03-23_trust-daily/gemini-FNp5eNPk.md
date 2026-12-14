# ð Observações  

 23 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjAzMjNUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.dbd64a9elzrt) 

  

### Resumo

O desenvolvimento da documentação para o serviço Documents avançou com a finalização de 2 páginas e o início da 3ª, enquanto os testes de geração de biometrias foram concluídos com sucesso e a implementação do fornecedor CAF está em fase de code review e quase finalizada.  
  
**Documentação e Revisão de Componentes**  
Gustavo Akira Uekita está escrevendo documentações essenciais para o serviço Documents, finalizando 2 páginas e trabalhando na 3ª, detalhando tipos de documentos e workflow. A documentação precisa de revisão e é vista como crucial devido à migração de componentes e à falta de material existente.  
  
**Avanço e Padrões de Deploy**  
Thiago Lobo Da Silva acoplou o dashboard e completou os testes de geração de biometrias, movendo a tarefa para Done e iniciando o code review. Foi identificada a necessidade de ajustar o padrão de deploy para evitar a sobrescrita de collections e endpoints de teste em ambientes NP.  
  
**Implementação CAF e Experiência do Usuário**  
A implementação do fornecedor CAF está em code review, com previsão de conclusão antes das férias, restando apenas telas e orquestração. A equipe discutiu a alta prioridade da implementação de Custom Tabs no aplicativo para melhorar a experiência do cliente com biometria, mitigando problemas de câmera causados pelas webviews atuais.

### Detalhes

  - **Discussão Casual sobre Clima e Segurança**: Thiago Lobo Da Silva e Gustavo Akira Uekita trocaram saudações e conversaram sobre o calor intenso, mencionando uma viagem de fim de semana para Sorocaba. Gustavo Akira Uekita relatou que o fim de semana foi tranquilo em relação à Sera, com apenas um alarme breve ([00:00:00](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.ppv7415s7ud4)).
  - **Previsão de Reunião de Grande Porte e Mapeamento de Dependências**: Gustavo Akira Uekita notou uma grande reunião agendada para quinta-feira, das 14h às 18h, que cobrirá a dependência entre as tribos para ajustes no backlog. Eles comentaram sobre a extensão e o tema da reunião, que envolve planejamento e mapeamento de dependências, indicando ser um evento significativo, embora pareçam sentir que a participação será para "cumprir tabela" ([00:01:33](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.bztmkg42h1xz)).
  - **Desenvolvimento de Documentação para o Serviço de Documents**: Gustavo Akira Uekita informou que está escrevendo documentações no Confluence para o serviço de Documents, pois não havia nenhuma, e o pessoal de Autofin estava perguntando sobre o assunto ([00:02:48](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.8qxt51qittsh)). Ele mencionou ter finalizado duas páginas e estar trabalhando na terceira, detalhando os tipos de documentos aceitos e os fluxos de processo (workflow) ([00:03:54](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.f602njm77dy5)).
  - **Revisão da Documentação e Discussão sobre Componentes e Integração**: Gustavo Akira Uekita pediu a Guilherme Malinski que revisse a documentação de Documents, pois ela é focada no produto antes do técnico, e ele planeja escrever uma documentação mais técnica relacionada à integração posteriormente. A criação da documentação é vista como necessária devido à falta de documentação do serviço desde que ele foi introduzido e a migração de componentes ([00:03:54](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.f602njm77dy5)).
  - **Esclarecimento sobre a Relação com o LAP e Confusão na Comunicação**: Houve confusão entre os participantes sobre uma comunicação de Aurélio a respeito do LAP e sua relação com Documents. Luiz Morais sugeriu que isso poderia se referir ao uso atual do LAP como "external ID", feito pelo Arquital ([00:05:04](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.fafvmefiq25s)). Thiago Lobo Da Silva informou que Henrique não poderia comparecer à reunião ([00:06:01](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.c0nk6c51ad5o)).
  - **Atualizações de Progresso de Thiago Lobo Da Silva**: Thiago Lobo Da Silva reportou que acoplou o \*dashboard\* fornecido por Luiz Morais e realizou testes de geração de biometrias, que correram bem, e a tarefa pode ser movida para 'Done'. Além disso, ele completou a maior parte dos testes necessários para outra tarefa, usando a \*collection\* de testes fornecida, e planeja abrir um \*draft\* ou \*branch\* para \*code review\* ([00:07:03](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.cyewvwegoyc3)).
  - **\*\*Discussão sobre o Padrão de \*Deploy\* e Sobrescrita de Testes\*\***: Luiz Morais alertou que as \*collections\* de testes e os \*end points\* de não produção (NP) podem ser apagados ou sobrescritos durante o \*deploy\*, pois o sistema sobrescreve com o que está em \*master\* ([00:07:03](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.cyewvwegoyc3)). Gustavo Akira Uekita e Luiz Morais concordaram que este é um padrão que precisa ser ajustado, possivelmente conversando com Rodolfo, mas isso é uma questão de infraestrutura que não é crítica no momento ([00:08:12](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.yph1xk9vkkon)).
  - **Atualizações de Progresso de Luiz Morais (Code Review e End Point de Teste)**: Luiz Morais moveu uma tarefa para \*Code Review\* após encontrar uma lógica que tratava \*snapshots\* expirados como insalubres durante testes em produção ([00:08:50](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.nh9xtss30ge)). Ele também criou um \*end point\* para teste em produção que enviará eventos de erro para aumentar a taxa de erro (\*error rate\*) e, assim, simular o \*fallback\* ([00:09:48](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.247kk0kh4tzf)).
  - **Preocupações com Teste em Produção e Próximos Passos de Gustavo Akira Uekita**: Gustavo Akira Uekita expressou que adicionar \*end points\* de teste em produção não é a melhor opção e que eles devem pensar em uma solução melhor no futuro. Ele confirmou que a validação da assinatura de \*callback\* da CAF já está feita e que fará o \*helper\* dentro da atividade que está em \*code review\* ([00:11:09](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.czwxklotn5yk)).
  - **Atividades de Gustavo Akira Uekita e o Prazo para Conclusão da CAF**: Gustavo Akira Uekita informou que a tarefa de adicionar o \*mock\* e o \*end point\* \`get transaction\` da CAF está em \*code review\*. Ele começou a implementar o \*end point\* de \*callback\* da NAD e continua trabalhando na documentação do serviço de Documents. Ele acredita que as atividades restantes da CAF podem ser concluídas antes de suas férias, após o que só restará focar em métricas, monitoramento, testes e documentação ([00:12:40](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.9y8m6noqxn1d)).
  - **Escopo da Implementação da CAF e Orquestração Futura**: Guilherme Malinski perguntou se as atividades atuais da CAF são para implementar o fornecedor, e Gustavo Akira Uekita confirmou que sim, e o que restaria seriam apenas as telas e a orquestração. Gustavo Akira Uekita explicou que a parte de \*backend\* está sendo implementada para análise e que os pontos futuros (telas, ingestão, documentoscopia) virão depois ([00:14:12](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.5f89oz35xq91)).
  - **Capacidade de Ingestão Externa e Suporte para Outros Tipos de Documentos**: Gustavo Akira Uekita esclareceu que a solução está preparada para que a BU realize a ingestão, e o Documents Copia Manager fará a análise e devolverá o resultado ([00:14:12](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.5f89oz35xq91)). Ele confirmou que a inclusão do fornecedor para documentoscopia, focada em comprovante de residência (Verify AI da CAF), servirá para renda e residência, pois a estrutura é a mesma, com a diferença no tipo de documento ([00:15:39](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.rtep1ryg653y)).
  - **Priorização da Documentoscopia e Melhoria da Experiência no Aplicativo (Custom Tabs)**: Guilherme Malinski notou que a ideia de trabalhar em documentoscopia mais abrangente (como renda e residência) deve ocorrer no Q2 (após abril), pois a prioridade atual é o fornecedor ([00:15:39](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.rtep1ryg653y)). Eles discutiram o uso de \*Custom Tabs\* no aplicativo para melhorar a experiência da biometria e documentoscopia, pois as \*webviews\* atuais causam muitos problemas de câmera e permissões ([00:16:44](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.pbzywoak2n74)).
  - **\*\*Esforço e Benefícios da Implementação de \*Custom Tabs\*\*\***: Gustavo Akira Uekita estimou que a implementação dos \*Custom Tabs\* levaria cerca de duas semanas a duas semanas e meia, o que inclui a dependência do time de aplicativos ([00:18:55](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.wfmb1dqier3r)). A mudança é considerada importante para a experiência do cliente, pois tornaria o processo mais rápido e reduziria os problemas que aumentam em 50% nas experiências de \*webview\* ([00:17:41](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.b47clci5g180)).
  - **Discussão sobre a Criação de um Canal Público para a Tribe**: Gustavo Akira Uekita levantou a necessidade de um canal público da tribe para direcionar as pessoas, já que o antigo canal "Financial Risk Tribe" foi desativado ou mudou de nome. Guilherme Malinski verificou que o canal atual é "Risk Solutions", que é o pessoal de \*Lending\* (L), e não o canal da \*tribe\* Trust ([00:20:13](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.55oeihmkkvs6)).
  - **Necessidade de um Canal Público para a Trust Tribe**: Gustavo Akira Uekita defendeu a criação de um canal público para facilitar a comunicação, evitando que as informações se espalhem por vários canais e sobrecarreguem a equipe com notificações desnecessárias. Guilherme Malinski concordou com a necessidade e se comprometeu a verificar com Henrique e outros \*stakeholders\* para criar o canal durante a semana ([00:21:20](https://docs.google.com/document/d/1ziTtSguxpZdOEabsG8fDxMP1OxgQHYZ2y42FNp5eNPk/edit?ouid=108913238464406425154#heading=h.8mcp85opah70)).

### Próximas etapas sugeridas

  - Guilherme Malinski dará uma olhada na documentação do serviço de documents que Gustavo Akira Uekita está escrevendo, pois é mais produto do que técnico.
  - Guilherme Malinski verificará com o pessoal a prioridade de implementar o custom tabs para melhorar a experiência da biometria no app.
  - Guilherme Malinski conversará com Henrique e as pessoas chave para criar um canal público de comunicação para a Trust nesta semana.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=J17HEn3LygBE9_aDlt54DxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 23 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Thiago Lobo Da Silva:** Bom dia.  
**Gustavo Akira Uekita:** Bom, Thaago, tudo bem?  
**Thiago Lobo Da Silva:** Tudo bom?  
**Gustavo Akira Uekita:** E como foi Samara?  
**Thiago Lobo Da Silva:** Tudo certo, mano. Por  
**Gustavo Akira Uekita:** Tranquilo,  
**Thiago Lobo Da Silva:** aí?  
**Gustavo Akira Uekita:** graças a Deus só tá um calor bem forte, né?  
**Thiago Lobo Da Silva:** Nossa, demais, mano. Eu fui para Sorocaba no sábado,  
**Gustavo Akira Uekita:** Nossa,  
**Thiago Lobo Da Silva:** voltei no domingo, né? Passei uma noite lá só. O cara tá muito quente.  
**Gustavo Akira Uekita:** imagina se aqui em São Paulo tá quente, imagina Sorocaba.  
**Thiago Lobo Da Silva:** Nossa,  
**Gustavo Akira Uekita:** Tem um sol para cada peça,  
**Thiago Lobo Da Silva:** o que arde assim?  
**Gustavo Akira Uekita:** para cada cabeça, tá ligado?  
**Thiago Lobo Da Silva:** Doideira demais, velho.  
**Gustavo Akira Uekita:** Nossa, segundou.  
**Thiago Lobo Da Silva:** Segundou.  
**Gustavo Akira Uekita:** Pelo menos esse final de semana não aconteceu nada com Sera, só teve um alarme.  
**Thiago Lobo Da Silva:** Ah, tá  
**Gustavo Akira Uekita:** Tá ótimo.  
**Thiago Lobo Da Silva:** bom.  
**Gustavo Akira Uekita:** Um alarme, um alarme só, um alarme rápido ainda.  
   
 

### 00:01:33

   
**Gustavo Akira Uekita:** Te falou nada pr criticamente. Essa semana a gente ainda tem umas reunião bem grande na quinta. Você viu?  
**Thiago Lobo Da Silva:** Verdade. Tava vendo aqui agora,  
**Gustavo Akira Uekita:** Nossa senhora. Das duas às seis eu olhei e eu  
**Thiago Lobo Da Silva:** cara. Que doideira.  
**Gustavo Akira Uekita:** olhei assim, caraca, que que vai aí? Tá assim uma pear dependência entre as tripos realizar de ajustes necessários do back log. Eu falei: "Nossa senhora, que  
**Thiago Lobo Da Silva:** Tem um tem um tem um slide sobre isso. Você  
**Gustavo Akira Uekita:** ver nossa fela Jesus  
**Thiago Lobo Da Silva:** viu?  
**Gustavo Akira Uekita:** Cristo Pai Planning mapeamento das dependência justo no planejamento planejamento final." Eu tô assim uma agenda de produto, beleza galera? uma agenda de produtos. Estamos aqui para cumprir tabela. Mas assim, bom que a gente participa, a gente já sabe o que tá acontecendo.  
**Thiago Lobo Da Silva:** Да.  
**Gustavo Akira Uekita:** Parece ser bem grandinho.  
**Guilherme Malinski:** E aí,  
**Gustavo Akira Uekita:** Opa,  
   
 

### 00:02:48

   
**Guilherme Malinski:** galera? Bom dia.  
**Gustavo Akira Uekita:** bom dia, Guilherme.  
**Guilherme Malinski:** Você tá bom ou não?  
**Gustavo Akira Uekita:** Mas vamos ficar quietinho.  
**Guilherme Malinski:** Bom,  
**Gustavo Akira Uekita:** Se a gente fala muito alto,  
**Thiago Lobo Da Silva:** อ  
**Gustavo Akira Uekita:** Ser escuta, gente. V ficar bem quietinho. Será você tá tão de boa nos últimos meses?  
**Guilherme Malinski:** pior que é sempre quando dá mais quieto que alguma coisa acontece, né?  
**Gustavo Akira Uekita:** Pior que é verdade. Bom dia,  
**Luiz Morais:** Bom, bom dia. Bom dia,  
**Gustavo Akira Uekita:** Luiz.  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** Ô, professor, aproveitando, eu tô escrevendo algumas documentações em relação a document. Eu percebi que a gente não tinha nenhuma. Pessoal de auto, pessoal de Altofim veio perguntar, cara, tem documentação de documento? Eu eu pensando assim, hum, ó, tem esse open API aqui, é o que temos.  
**Luiz Morais:** Ah, bom,  
**Gustavo Akira Uekita:** Aí eu tô escrevendo lá,  
**Luiz Morais:** bom saber, bom saber. Fiquei interessado  
**Gustavo Akira Uekita:** eu eu tô escrev eu tô escrevendo documentação lá no confluence.  
   
 

### 00:03:54

   
**Luiz Morais:** também.  
**Gustavo Akira Uekita:** Já deixei umas duas páginas prontas lá. Tô escrevendo a terceira, explicando quais são os pontos, quais tipos de documentos são aceitos, quais tipos de workflow a gente faz, né? Que processo flow. tá deixando lá escrito. Aí eu vou pedir o Guilherme se você puder dar uma olhada depois também porque é mais produto do que técnico primeiro.  
**Guilherme Malinski:** E essa documentação que você tá fazendo,  
**Gustavo Akira Uekita:** É,  
**Guilherme Malinski:** tá bom? Depois você me manda  
**Gustavo Akira Uekita:** é mais depois mando.  
**Guilherme Malinski:** ela,  
**Gustavo Akira Uekita:** Eh, mais produto do que técnico primeiro, né? Depois vai ser mais uma, Depois eu vou escrever uma documentação mais técnica,  
**Guilherme Malinski:** tá bom?  
**Gustavo Akira Uekita:** rela mais relacionada à integração, mas é só por causa que a gente não tem mesmo.  
**Guilherme Malinski:** Fechado.  
**Gustavo Akira Uekita:** Eu não queria deixar uma lacuna tipo de um serviço inteiro que não tá sendo documentado praticamente. Que legal não, a gente nunca parou para ficar olhando para document. Exatamente. Desde que ele chegou em trush.  
**Guilherme Malinski:** É, vai ser mais agora, eu acho, né, por conta dessa migração aí de componente,  
   
 

### 00:05:04

   
**Gustavo Akira Uekita:** Sim.  
**Guilherme Malinski:** toda essa estrutura nova aí a gente vai ter que ficar bem bem conectado lá com documents person isso daí com todos os componentes também, né? Então, lap  
**Gustavo Akira Uekita:** É lá.  
**Guilherme Malinski:** também.  
**Gustavo Akira Uekita:** Eu tô pensando que que que eh que mudanças a gente vai ter, né? Eh, tô tentando analisar o que que o Auré falou lá. Eu eu fiquei confuso, mas aí  
**Guilherme Malinski:** Eu também não entendi muito bem não,  
**Luiz Morais:** Não entendi.  
**Guilherme Malinski:** tá? Eu também não entendi muito não,  
**Gustavo Akira Uekita:** esperava  
**Luiz Morais:** Talvez seja,  
**Guilherme Malinski:** mas eu  
**Luiz Morais:** talvez seja o que já acontece, não seja nada, né? Mas seria bom a gente entender.  
**Guilherme Malinski:** é realmente  
**Gustavo Akira Uekita:** sei, mas eu fiquei confuso, pessoal, vou ser sincero, eu não entendi.  
**Luiz Morais:** É porque o Láp é o external ID pra gente. Então talvez esteja falando disso.  
**Gustavo Akira Uekita:** Sim, não faz diferença.  
**Luiz Morais:** Talvez ter falando isso,  
**Gustavo Akira Uekita:** Ou pode ser que eles estejam falando de,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** sei lá, document falar com, mas aí também eu tô achando que a gente já tá acoplando muita coisa em  
   
 

### 00:06:01

   
**Guilherme Malinski:** Ó, o Henrique mandou umas dúvidas lá,  
**Gustavo Akira Uekita:** document.  
**Guilherme Malinski:** daí o Aurélio tá respondendo lá. Qualquer coisa pode mandar lá também que o Aurélio dá um alô lá se  
**Gustavo Akira Uekita:** Uhum.  
**Guilherme Malinski:** precisar.  
**Gustavo Akira Uekita:** Realmente que eu pensava, mas beleza. Esperar o Henrique, esperar mais um pouquinho o Henrique entrar ou perguntar pro Henrique se ele vai entrar.  
**Guilherme Malinski:** Beleza. Pera aí, o cara veio tirar a luz aqui. Só vou abrir o portão para ele. Pera aí. M.  
**Luiz Morais:** Ele tá falando da relação com o lap mesmo que a gente faz hoje pelo arquital, mas pelo que ele tá digitando aqui, possa ser que eles queira algo explícito,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** né?  
**Thiago Lobo Da Silva:** O Rick falou que o Henrique não vai conseguir entrar na dele não.  
**Gustavo Akira Uekita:** então, beleza. Então, bora lá, pessoal. Vou compartilhar a tela aqui. Bora lá, pessoal. É só esperar o Guilherme voltar.  
**Thiago Lobo Da Silva:** Boa.  
   
 

### 00:07:03

   
**Gustavo Akira Uekita:** Belez Guilherme voltou. Bora começar dentro, pessoal. Começar da direita paraa esquerda.  
**Thiago Lobo Da Silva:** Boa.  
**Gustavo Akira Uekita:** Ча.  
**Thiago Lobo Da Silva:** Isso daí o ah,  
**Luiz Morais:** M.  
**Thiago Lobo Da Silva:** basicamente isso daí eu acopiei o dash lá que o Luiz passou na sexta. Aí fiz mais alguns testes aí gerando biometrias e tudo correu bem. Então a gente já vou passar, pode passar para don até. E essa do in progress, o Luiz também passou lá a collection de testes,  
**Gustavo Akira Uekita:** Yeah.  
**Thiago Lobo Da Silva:** né, que vocês usam para fazer teste nesses cara. Consegui realizar a maioria do que eu queria. Acho que tá em draft ou algo a brinch eu vou abrir agora e aí já consigo passar para vocês. Ia fazer isso no finzinho da sexta ali, mas preferi ficar mais uns testes e com mais calma hoje. E aí já mando para code review sem impedimentos.  
**Gustavo Akira Uekita:** Boa.  
**Luiz Morais:** Se essa collection e os NP sumirem, Thagão, é porque como não está em master ainda, toda vez que faz um deploy, a gente tem um comportamento que depois a gente precisa ajustar que ele sobrescreve com o que tem em  
   
 

### 00:08:12

   
**Thiago Lobo Da Silva:** Ah, é sim.  
**Luiz Morais:** master,  
**Thiago Lobo Da Silva:** Aham.  
**Luiz Morais:** ele apaga que lá ele apaga.  
**Thiago Lobo Da Silva:** Ela fim era Aham.  
**Luiz Morais:** Aí se apagar é só fazer me de novo com a brand.  
**Thiago Lobo Da Silva:** Boa.  
**Luiz Morais:** M.  
**Thiago Lobo Da Silva:** É aqui lá em Alfim era assim também. Todo toda master já era um stage. Não, show de bola. Obrigado,  
**Luiz Morais:** É, depois a gente tem que até que arrumar isso,  
**Thiago Lobo Da Silva:** Luiz.  
**Luiz Morais:** que isso às vezes dá atrapalha bastante. Tem que ficar implantando várias  
**Gustavo Akira Uekita:** É,  
**Thiago Lobo Da Silva:** É.  
**Gustavo Akira Uekita:** a gente a gente teria que conversar com o Rodolfo para verificar o padrão,  
**Luiz Morais:** vezes.  
**Gustavo Akira Uekita:** porque assim, eu tô vendo que é um padrão Creditas. Todo Pipe que eu vi é assim.  
**Thiago Lobo Da Silva:** Eh,  
**Gustavo Akira Uekita:** Então a gente pode verificar de mudar esse padrão depois.  
**Thiago Lobo Da Silva:** às vezes não precisa nem mudar o padrão,  
**Luiz Morais:** É alterar um pouquinho.  
**Gustavo Akira Uekita:** Mas  
**Thiago Lobo Da Silva:** é só deixar quando eu mando para confirmar,  
   
 

### 00:08:50

   
**Luiz Morais:** É.  
**Thiago Lobo Da Silva:** sabe?  
**Gustavo Akira Uekita:** sim,  
**Thiago Lobo Da Silva:** Que nem para prod.  
**Luiz Morais:** Isso ou até ajustar,  
**Gustavo Akira Uekita:** também pode ser.  
**Luiz Morais:** porque o que ele faz? Ele pega o que tá em produção e sobrescreve stagem. Ele poderia simplesmente fazer um rebase do que tem em produção ao invés do ao invés  
**Thiago Lobo Da Silva:** Ah, é verdade. Чи  
**Luiz Morais:** de subescrever. Parece que ele faz um, ele não faz nem reverte,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** ele faz é pega o jar, né?  
**Gustavo Akira Uekita:** é,  
**Luiz Morais:** Pois deix  
**Gustavo Akira Uekita:** mas mas aí pessoal é é mais pós dele também, tipo assim, atrapalha um pouco, mas não é o fim do um.  
**Thiago Lobo Da Silva:** Sim, sim,  
**Luiz Morais:** Não, não,  
**Thiago Lobo Da Silva:** sim.  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** não.  
**Gustavo Akira Uekita:** bora lá, Luiz.  
**Luiz Morais:** Ah, esse que tá em COD review aí, eu, na verdade, era uma algo que eu achei nessa tarefa de testar em prod. Enquanto isso, eu achei uma uma lógicazinha que tava considerando o snapshot inspirado, eh, como o vendedor não vale, não, não saudável.  
   
 

### 00:09:48

   
**Luiz Morais:** Aí só rapidinho. Poderia até ser mesmo um PR dentro da própria tesca, só que aproveitei para fazer mais um teste no MCP do Gira. É, pedi para ele criar essa tes que ele criou sozinho. Abre aí para ver, ó. Criou aí sozinho. E aí pedi, criei também um skill de abrir PR. Ele abriu um PR bonitinho, ó. Ficou. Ele abriu o PR bonitinho também para essa daí. A gente português aí depois a gente vai refinando aqui. É pedir para ele abrir o PR. Já abriu o PR, tá lá aberto. Eu achei até legal o PR. Criar skill para ele abrir o PR já com template, já com as flag, já tudo jeitinho. E aí tá lá esse PR. Eh, também abri outro PR criar end point para fazer teste em prod. Send point, ele vai emitir evento só do único, porque a gente não tá usando único. E aí ele ah, na verdade pode até habilitar para fazer os processamentos, mas não teria como simular erro. Então esse esse end point ele vai enviar evento de erro para aumentar o erro rate e assim ele poder fazer o back.  
   
 

### 00:11:09

   
**Gustavo Akira Uekita:** Teste em produção. Beleza. Eh, depois a gente tem que pensar num jeito melhor de fazer isso, que o teste, colocar point de teste não é sempre a melhor opção.  
**Luiz Morais:** É, não é não. Depois que a gente fizer isso aí, eu vou tirar ele de novo.  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** Mandar  
**Gustavo Akira Uekita:** é que você não fica sujeiro que nem fica o mock de auto fim, eu acho que tem um mock de autofim ainda em trust autoe equity, não lembro um dos dos autos que ficou e a gente vai ter que tirar depois, mas isso aí é to boa. A minha parte foi pra don carregar o filtro. É, pessoal, eu acho que o filtro não quer me ajudar muito hoje, não. A valer daura do callback, ou seja, a CAF, ela manda o callback feito a parte de criptografia, a gente vai fazer a validação dessa assinatura de callback que eles mandam no se eu não me engano, tem um header que eles mandam essa parte pra gente verificar de acordo com o secret. Isso já tá feito. Helper. Eu vou fazer essa atividade, terminar essa atividade também dentro da que eu tô fazendo atualmente de no code review, tá?  
   
 

### 00:12:40

   
**Gustavo Akira Uekita:** Adicionar o nock o endp get transaction da parte da CAF. Já tá em code review, já tá lá para vocês verem o implementar end point de callback da NAD. Eu peguei hoje de manhã para fazer depois que essa foi para do e eu também tô fazendo documentação para o serviço de documents dentro do complí tô fazendo mais tempo livre, é só para contabilizar quando quando eu não tava fazendo nada, entre aspas, né, que eu já tinha aberto dois code reviews e tava e essa daqui essa daqui tava sendo impedida pela outra. Mas eu tô fazendo essas duas atividades sem impedimentos.  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** Eh, da CAF, pessoal, só falta poucas atividades. As outras atividades da CAP já estão no backlock, ou seja, já estão no TD aqui. Então, basicamente é terminar essas duas atividades. Essas três atividades aqui, a gente já começaria só pensar em métricas, monitores e e testes. Ah, documentação também. Então, provavelmente a gente termina a caf antes de eu sair de férias.  
**Guilherme Malinski:** Aí uma dúvida, é todas essas atividades aí da CAF são para implementar o fornecedor aqui e aí depois provavelmente só faltaria a criação das telas ali e a orquestração dentro desse do que a gente já implementou do  
   
 

### 00:14:12

   
**Gustavo Akira Uekita:** Exatamente,  
**Guilherme Malinski:** fornecedor.  
**Gustavo Akira Uekita:** exatamente.  
**Guilherme Malinski:** Beleza?  
**Gustavo Akira Uekita:** A gente tá fazendo aqui toda a parte de implementação backend para mandar pr pra análise, fazer essa parte. H, os outros pontos seriam mais pra gente saber, por exemplo, ah, quais para implementar as telas, para implementar a ingestão, chamar documentoscopia e assim por diante.  
**Guilherme Malinski:** Não, beleza. Show de bola. Aí nesse nessas tarefas,  
**Gustavo Akira Uekita:** Чо?  
**Guilherme Malinski:** tá tá contabilizado pra gente disponibilizar um end point paraa BU fazer uma ingestão caso ela queira, ao invés de passar pela experiência ou não  
**Gustavo Akira Uekita:** Ah,  
**Guilherme Malinski:** também?  
**Gustavo Akira Uekita:** aqui como é uma documentos Pia Manager, já tá preparado para isso. Então, basicamente o que que aconteceia?  
**Guilherme Malinski:** M.  
**Gustavo Akira Uekita:** A deu já fez, já tem o documento lá em document, seja ela, seja ela criou em qualquer momento que ela quiser, ela mandaria para Trust para ela sa para para fazer a análise, né, com o documento copi manager, fez a análise e devolve resultado, igual a gente faz atualmente. A única questão seria que teria que ter o tipo de documento lá, que é o tipo de documento de documentos que seria aceito por nós para fazer a parte de verify AI, que seria, por exemplo, um documento de comprovante de residência,  
   
 

### 00:15:39

   
**Gustavo Akira Uekita:** comprovante de renda pra gente poder fazer essa parte de análise, o que seria feito pela ingestão automaticamente. Beleza?  
**Guilherme Malinski:** Não entendi. Perfeito. E aí, independente se eu tô fazendo aqui paraa documentoscopia, a inclusão do fornecedor, vai servir para renda e residência também, que é o mesmo mesma estrutura ali. É isso,  
**Gustavo Akira Uekita:** Isso.  
**Guilherme Malinski:** né?  
**Gustavo Akira Uekita:** O que que acontece aqui? A gente tá focado em comprovante, né? Comprovante de residência por causa que esse daqui é o verify AI da CAF. Eh, mas as integrações já serviriam pra gente fazer também a parte de documentoscopia digital.  
**Guilherme Malinski:** Так.  
**Gustavo Akira Uekita:** são os mesmos end points, só mudam o tipo de documento. A gente teria que fazer algumas modificações na parte aonde o principalmente onde o Thiago tá fazendo agora, que é a parte de escolha de provedor, porque atualmente a nossa escolha de provedor tá atrelada ao tipo de documento, mas a gente pode fazer isso posteriormente a funcionar de qualquer  
**Guilherme Malinski:** Perfeito.  
**Gustavo Akira Uekita:** forma.  
**Guilherme Malinski:** Não, beleza. Porque a ideia de mexer em documentoscopia seria mais ali em Q2 mesmo, depois do do mês de abril que vai vir agora.  
   
 

### 00:16:44

   
**Guilherme Malinski:** Não sei, a gente tentar fazer renda e residência total primeiro para depois a gente fazer a documentoscopia jornadinha com calma e aí a gente vai organizando, né? Se der para puxar antes, a gente puxa. Se não der a gente vai organizando para puxar depois, porque não é tão prioritário, porque a gente já tem uma experiência hoje que funciona, né? Isso aqui seria uma contingência lá, caso, enfim, alguma dê problema, mas aqui é só um extra, né? Um ganho extra ali, não o prioritário mesmo. Mas show de bola. E aí, outra dúvida, eu vi que vocês estavam comentando da biometria e da solução adicional.  
**Gustavo Akira Uekita:** Угуm.  
**Guilherme Malinski:** Eu li uma documentação, ô Gustavo, que você montou do custom tabs lá em app. O Henrique tinha comentado comigo também sobre isso e é como se fosse para deixar uma experiência melhor para realizar a biometria lá no app e por consequinte já ia ajudar em documentoscopia também. É isso. Tá beleza.  
**Gustavo Akira Uekita:** Yes.  
**Guilherme Malinski:** Eu vou tentar ver lá com o pessoal qual que é a prioridade disso, porque eu achei muito legal, sabe?  
   
 

### 00:17:41

   
**Guilherme Malinski:** Eu acho que com certeza vai trazer um ganho, visto que provavelmente é melhor realmente de realizar as experiências lá no Mas tentar entender lá com o pessoal se faz sentido puxar agora ou em outro momento, bem depois,  
**Gustavo Akira Uekita:** Hum.  
**Guilherme Malinski:** sabe?  
**Gustavo Akira Uekita:** É que o que que acontece? Atualmente a gente tem os fluxos webviews no appá pra gente implementar nativo por questões de custo, não vale a pena. Eh, aí o que que aconteceu? Eles implementaram o Webv, só que o web viiew ela tem muitos problemas em relação à câmera, permissões de câmera, eles têm estabilidade com os nossos SDC. H, a Unic fez uma uma recomendação pra gente que a gente mudar para customs. Eu deixei lá todas as as como se fala lá, eu deixei lá no spike todas as coisas positivas que a gente ia ganhar, quais são os quais são os impecíos também, porque nem tudo são flores. E também eu já deixei bem claro porque mudar é bom. Porque mudaria seria bom por causa da experiência do cliente em si, por causa que provavelmente vai ficar mais rápido, vai ficar igual as nossas experiências web. Diminuição dos problemas por causa que nossos problemas aumentam em 50% das nossas experiências webview.  
   
 

### 00:18:55

   
**Gustavo Akira Uekita:** Então é bem ruim, o que já é ruim na verdade a nossa experiência web às vezes. Então juntou a web viw piorou. Então, e esses pontos são que fortalecem o argumento. Eh, outras coisas responder alegar que já tá assim já faz um tempo, então também, né?  
**Guilherme Malinski:** Você  
**Gustavo Akira Uekita:** Mas eu gostaria de realmente fazer essa parte só para melhorar a experiência em benefícios para alto e para para alto e para as outras beia muita muito ganho por causa que não tem experiência web viw em alto e nem home, mas para benefícios em si seria um grande ganho.  
**Guilherme Malinski:** sabe o esforço que teria disso chutando baixo  
**Gustavo Akira Uekita:** Ah, cara,  
**Guilherme Malinski:** aí.  
**Gustavo Akira Uekita:** eu pra gente experimentar toda toda a solução, mas ajustar para benefício, que eu duvido que benefício tenha tempo para fazer essa parte. Eh, eu acho que umas duas semanas, duas semanas por aí, duas semanas e meia, por causa que além do que a gente precisaria do nosso, né, do nosso esforço,  
**Guilherme Malinski:** Okay.  
**Gustavo Akira Uekita:** a gente também dependeria de app para fazer as partes de BR, etc. O time deep também tá bem enrolado com com as coisas de cartões.  
   
 

### 00:20:13

   
**Gustavo Akira Uekita:** Eh, eu tava conversando com eles esses dias por causa que eu tô tô dando um help para eles, tanto pro time de cartões como time quanto time de quanto Autofim que tá tentando fazer um iner search aqui. Pessoal, vocês sabem se a gente tem um um canal público hoje em dia que tá o Financial Risk Tribe era o nosso canal público, mas aí morreu.  
**Guilherme Malinski:** de trust. Não sei, mano.  
**Gustavo Akira Uekita:** Aí  
**Guilherme Malinski:** Preciso dar uma olhada aqui. Eu acho que mudou o nome só do financial risk lá. Deixa eu ver  
**Gustavo Akira Uekita:** é por causa que senão eu não tenho para onde eu direcionar o pessoal para fazer uma tela de pública.  
**Luiz Morais:** maior que vejo aqui é  
**Gustavo Akira Uekita:** Aí é que lá é  
**Guilherme Malinski:** agora é Risk Solutions  
**Gustavo Akira Uekita:** para o pessoal de L,  
**Guilherme Malinski:** canal  
**Gustavo Akira Uekita:** né, que é o pessoal de Risk Solutions, é o pessoal de L que é outra tribo. Eu queria um da nossa tripo ou se a gente ou o nosso,  
**Guilherme Malinski:** é mesmo M.  
**Gustavo Akira Uekita:** se a gente se a gente verificar que a gente pode ter um canal público com o pessoal, mas é que senão eu não tenho para onde direcionar o pessoal.  
   
 

### 00:21:20

   
**Gustavo Akira Uekita:** Tipo, eh, semana passada eu até direcionaria o pessoal de Altofim para uma trada, mas eu não tinha nem eu não sabia nem se existia um lugar para eu colocar. Aí eu falei assim: "Ó, pessoal, por favor, uma trade pública lá no canal de vocês. Marquei um time de trust. Eh, mas tipo, seria legal a gente ter um para pelo menos eu direcionar pra gente, né, que ficaria mais fácil, porque senão a gente vai ficar se espalhando por um monte de monte de canal  
**Guilherme Malinski:** Так.  
**Gustavo Akira Uekita:** público e a gente vai receber notificação de coisas que nem precisaria.  
**Guilherme Malinski:** Tá aí, é negócio e técnico, né, esse canal aí,  
**Gustavo Akira Uekita:** Isso por causa que aí, por exemplo, a Bel Reis poderia falar lá ou o pessoal lá de alto  
**Guilherme Malinski:** tá?  
**Gustavo Akira Uekita:** também poderia falar lá. eh dar suas opiniões, falar sobre as as necessidades também que ficaria mais  
**Guilherme Malinski:** Beleza,  
**Gustavo Akira Uekita:** fácil.  
**Guilherme Malinski:** show. Eu anotei aqui, depois eu vejo com o Henrique lá o o pessoal chave pra gente começar a criar. Então, acho legal  
**Gustavo Akira Uekita:** Boa.  
**Guilherme Malinski:** sim.  
**Gustavo Akira Uekita:** É só uma necessidade por causa que, tipo, como a gente quer que tudo esteja mais público e tudo seja, todo mundo tem uma opinião, todo mundo esteja ciente, é bom pro time por causa que senão tá eu tenho que vir aqui na ded e falar o que que o time de alto falou para mim e aí eu teria que e mesmo assim eu teria que direcionar. A, aí o Rodolfo, por exemplo, ele não saberia porque ele nunca ele não tem tempo normalmente para vir para David Trust. E aí ficaria  
**Guilherme Malinski:** Não. Sim, sim. Já é uma carga já para tu fazer. Sim, com certeza. Tem que direcionar a galera,  
**Gustavo Akira Uekita:** com  
**Guilherme Malinski:** trazer para dele aqui pra gente entender o que você tava falando. E aí se fica tudo no canal, é mais fácil até pr para mim mesmo, sabe?  
**Gustavo Akira Uekita:** valeu. Importante. Mais algum p dele, pessoal?  
   
 

### A transcrição foi encerrada após 00:23:34

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr