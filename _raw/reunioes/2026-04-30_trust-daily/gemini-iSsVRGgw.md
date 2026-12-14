# ð Observações  

 abr. 30, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA0MzBUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?usp=drive_web&tab=t.9r3l62hmzatp) 

  
  

### Resumo

Revisão dos benchmarks de OCR e status das migrações de front-end com foco na eficiência técnica.  
  
**Análise de benchmarks OCR**  
O tempo de processamento para documentos de 2 páginas varia entre 25 e 26 segundos. A equipe debateu a instabilidade do ambiente de staging comparado à produção.  
  
**Priorização da migração**  
A migração do front-end foi definida como prioridade para os componentes core. As tarefas adicionais de criação de BFF e externalização de dependências foram descartadas por ora.  
  
**Fluxo síncrono e assíncrono**  
Foi decidido manter o fluxo de espera de 10 segundos para OCR. Essa abordagem permite identificar documentos inválidos antes de prosseguir com análises adicionais.

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Revisar Documentação: Analisar documentação da esteira de produto da CAF criada por Guilherme.
  - \[Gustavo Akira Uekita\] Finalizar Testes: Concluir testes de benchmark do OCR via Postman. Compartilhar resultados com a equipe até o fim da tarde de hoje.
  - \[Henrique Luiz Sousa\] Repassar Tarefas: Repassar tarefas pendentes para Guilherme em agenda antes do off na próxima semana.

  
  

### Detalhes

  - **Discussão sobre Testes de Desempenho OCR e Duração de Processamento**: Gustavo Akira Uekita compartilhou uma dúvida inicial sobre o uso de um arquivo PDF de duas páginas nos testes de OCR, explicando que utilizou uma conta de luz inteira para os testes de benchmark. Eles observaram que o tempo de processamento para JP e JPEC está em torno de 17 a 20 segundos, embora estejam consolidando esses tempos, pois sua automação K6 está sendo bloqueada ([00:00:00](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.a4zn7z2v02ym)). Guilherme Malinski informou que cobrou o time de risco sobre o \*back test\* em paralelo ([00:03:02](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.tb0am2ajrjmd)).
  - **\*\*Análise dos Tempos de Processamento e Ambiente de Teste \*vs.\* Produção\*\***: Gustavo Akira Uekita observou que o tempo de processamento para PDFs de duas ou mais páginas deve ficar na média de 25 a 26 segundos ([00:03:02](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.tb0am2ajrjmd)). Guilherme Malinski expressou ceticismo em relação a benchmarks em contas teste ou \*staging\*, sugerindo que os resultados em produção tendem a ser piores, o que Gustavo Akira Uekita concordou, citando experiências passadas com o Serasa. A equipe discutiu o histórico de instabilidade do ambiente \*staging\* do Serasa, onde chegou a cair, retornando erros como 400 e 502 ([00:04:12](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.nj8ezq82w0ut)).
  - **Experiências Anteriores com Fornecedores e Atrasos em Rollouts**: Guilherme Malinski descreveu desafios anteriores com seguradoras no setor de seguros, onde atualizações de API e requisitos jurídicos frequentemente causavam retrabalho e atrasos, mencionando um caso com a Bradesco que levou um ano para concluir um \*rollout\* devido a mudanças constantes de data e campos ([00:06:22](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.a1uoq3zhnyoy)). Gustavo Akira Uekita comparou a situação com a Trust, onde o atraso máximo causado por fornecedores foi de cerca de 5 a 6 meses, relacionado a novos SDKs ([00:07:36](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.6buyqqeoyn4a)).
  - **\*\*Atualização do Status das Tarefas: Erro \*Encrypted\* e \*Spike\* de Migração\*\***: Gustavo Akira Uekita relatou que ele e Thiago Lobo Da Silva estão resolvendo um erro \*encrypted\* no ambiente \*staging\* da Único, que não é um erro interno da Trust. Luiz Morais concluiu seu \*spike\* técnico e marcou o \*refining\* para a semana seguinte ([00:08:31](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.qifm0qrtfnqi)). O \*spike\* resultou em três tarefas principais: migrar o \*front end\*, criar um \*spike\* de BFF e externalizar as dependências do \*front end\* para pré-carregamento e uso de CDN ([00:09:50](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.qs8tg2dhcqds)).
  - **Priorização da Migração do Frontend para Componentes Core**: Guilherme Malinski perguntou se as três tarefas eram necessárias para o time de \*core components\* conseguir mexer no \*header\* e \*footer\* da biometria e documentoscopia ([00:09:50](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.qs8tg2dhcqds)). Gustavo Akira Uekita confirmou que apenas migrar o \*front end\* já seria suficiente e que as outras duas tarefas de \*spike\* não eram obrigatórias no momento, o que permitiria o time de \*core components\* seguir com a experiência da tela, como a adição de um \*stepper\* ([00:10:53](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.sj1eyosjiceb)).
  - **\*\*Documentação de Processos e Conclusão de Testes em \*Staging\*\*\***: Guilherme Malinski informou que finalizou a documentação da esteira de produto da CAF, focando inicialmente nas regras de residência, e compartilhou o link para revisão. Gustavo Akira Uekita concluiu os testes da CAF em \*staging\* e está trabalhando nas documentações dos testes em \*staging\* e na mudança de \*template\*, além de realizar testes de benchmark do OCR via Postman devido ao bloqueio do K6 para validação manual ([00:11:49](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.25rcyvf5k3hx)) ([00:19:32](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.2vf6j1kbdip0)).
  - **\*\*Detalhes da Resolução do Problema \*Encrypted\* em \*Staging\*\*\***: Thiago Lobo Da Silva explicou que o erro \*encrypted\* em \*staging\* foi causado por um \*hard coded\* no Trust BFF, que substituía o parâmetro \*encrypted\* do \*front end\*. Embora o erro tenha sido corrigido e o endpoint \`/analyze\` retorne 200, as biometrias ainda estão sendo rejeitadas, o que pode ser um problema em uma chamada para o Wymk devido a uma URL divergente entre produção e \*staging\* ([00:15:09](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.emv844pkmani)). Luiz Morais sugeriu que o problema pode estar relacionado a prefixos de CPF simulados para retornos esperados, e Gustavo Akira Uekita alertou que a imagem \*hard coded\* foi uma solução paliativa para evitar \*timeouts\* no Wymk, que não lida bem com a imagem gerada pelo SDK em \*staging\* ([00:16:48](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.rxs4wcy4fygz)).
  - **\*\*Discussão sobre Fluxo Síncrono \*vs.\* Assíncrono de OCR e Verify\*\***: Luiz Morais e Gustavo Akira Uekita discutiram o \*tradeoff\* entre rodar OCR e Verify (antifraude) em paralelo para reduzir o tempo e melhorar a experiência do usuário, versus rodá-los sequencialmente para evitar custos adicionais com o antifraude se o OCR falhar ([00:20:49](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.4krbr6gzhv2p)) ([00:23:51](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.4its5koargi8)). Henrique Luiz Sousa interveio, sugerindo que o processo de ingestão e a execução do Verify AI deveriam ser assíncronos, liberando a experiência do usuário para a próxima etapa ([00:24:47](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.qbz5jfi6m6m1)). Guilherme Malinski esclareceu que o \*timer\* de 10 segundos na tela é para aguardar a conclusão do OCR, permitindo antecipar erros ao usuário (por exemplo, documento incorreto) antes que um analista precise intervir ([00:26:02](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.ylzh6543gk6)).
  - **Revisão do Fluxo de Documentoscopia e Aviso de Ausência**: Henrique Luiz Sousa confirmou que o fluxo apresentado por Guilherme Malinski (aguardar o OCR e, se o tipo de documento for inválido, solicitar nova captura) anula a possibilidade de seguir a experiência e reprovar o usuário posteriormente ([00:27:14](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.ta8ejdh674qt)). Ao final, Henrique Luiz Sousa comunicou que estará fora na próxima semana e retornará no dia 11, orientando que chamem Guilherme Malinski ou Ronaldo em caso de necessidade ([00:28:09](https://docs.google.com/document/d/1wO0Vmvr6lGrYKM98tIya91ze70VeYvD7YSLiSsVRGgw/edit?ouid=108913238464406425154#heading=h.dg0h3qif1fxe)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=crBugkoDZUQwZVMggW1mDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 30 de abr. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Bom dia, Guilherme.  
**Guilherme Malinski:** Fala aí, Gu. Bom dia. Tudo bem?  
**Gustavo Akira Uekita:** Beleza.  
**Guilherme Malinski:** Ô Gu, fiquei com uma dúvida quando você falou que colocou um arquivo de duas páginas, como que que você quis dizer ali quando você tava fazendo o  
**Gustavo Akira Uekita:** Ah, tá. é que tipo assim,  
**Guilherme Malinski:** teste?  
**Gustavo Akira Uekita:** eh, existem quando você tem um PDF, você pode ter um PDF de muitas páginas ou um PDF único só com uma página, certo?  
**Guilherme Malinski:** Certo?  
**Gustavo Akira Uekita:** Eu coloquei o PDF de duas páginas, ou seja, eu coloquei minha conta de luz inteira,  
**Guilherme Malinski:** Ah, tá,  
**Gustavo Akira Uekita:** aí demora mais, né? Mas, mas eu tô vendo que é uma média mesmo que daquele tempo. Eu acho que eu peguei num tempo muito bom ou simplesmente tava voltando alguma algum  
**Guilherme Malinski:** entendi.  
**Gustavo Akira Uekita:** cachê, mas mas agora tá em tempo de 20 segundos, 17, 18 para JP, JPEC. Mas eu mas eu tô consolidando esses esses tempos, é por causa que eles estão bloqueando meu K6,  
**Guilherme Malinski:** Não,  
   
 

### 00:03:02

   
**Gustavo Akira Uekita:** minha automação K6. Não, eles não tão processando, mas aí eu tô perguntando pro Richard se isso é um bloqueio, mas por enquanto tô fazendo outra outra automação agora no Pachman só para isso não ser bloqueio pros testes do OCR, teste  
**Guilherme Malinski:** show de bola.  
**Gustavo Akira Uekita:** benchmark.  
**Guilherme Malinski:** Em paralelo, eu cobrei lá também o time de risco com o back test, tá? Que eles vão fazer lá para ver como que tá.  
**Gustavo Akira Uekita:** Hum.  
**Guilherme Malinski:** Eles vão me me passar  
**Gustavo Akira Uekita:** Boa. Mas assim, que eu vi não vai tá realmente na média dos 25,  
**Guilherme Malinski:** hoje.  
**Gustavo Akira Uekita:** 26 segundos paraa parte de de PDFs, né? Com de PDFs com duas páginas, etc. com mais páginas, eu não sei porque eu não tenho documento eh maior, eu ia ter que pegar, sei lá, um status do meu banco. Aí já tô achando que eu tô colocando muita informação pro som,  
**Guilherme Malinski:** Bom,  
**Gustavo Akira Uekita:** mas aí é detalhe. E outra parte, eh, a gente tá testando uma conta teste, né? Então,  
   
 

### 00:04:12

   
**Guilherme Malinski:** sim. Em produção vai ver que é maior,  
**Gustavo Akira Uekita:** então pode ser,  
**Guilherme Malinski:** né?  
**Gustavo Akira Uekita:** não sei. Aí eu tô tirando um bem mark da conta teste.  
**Guilherme Malinski:** Eu  
**Gustavo Akira Uekita:** Eles falam que é o mesmo, é o mesmo comportamento. Eu tenho minhas  
**Guilherme Malinski:** também tenho,  
**Gustavo Akira Uekita:** dúvidas.  
**Guilherme Malinski:** porque sempre é assim, em staging quando a gente vai ver ou em teste, alguma coisa assim, ele sempre é um pouquinho melhor do que em produção, né? Em produção sempre dá um chabozinho a  
**Gustavo Akira Uekita:** Ah,  
**Guilherme Malinski:** mais.  
**Gustavo Akira Uekita:** sempre. Ah, a única coisa que eu posso falar que esse staging era pior que produção era do Cerasa.  
**Guilherme Malinski:** do CAS era ruim.  
**Gustavo Akira Uekita:** Eh,  
**Guilherme Malinski:** Então,  
**Gustavo Akira Uekita:** Serasa Station caía mais. Eh, tipo, teve uma sexta-feira que o a gente tava não é conseguindo testando, né? a gente tava testando, etc. Já era umas 5, 6 horas da tarde. Aí a gente testando lá 6:30 cai o Instage, cai tipo assim, não funciona mais nada.  
   
 

### 00:05:13

   
**Gustavo Akira Uekita:** O o STK não abria, etc. E o pessoal perguntando, a gente tava em R um já e tipo eu falando assim, gente, não tem o que fazer. O Seras, o Seras tá retornando 400 e tá retornando 502.  
**Guilherme Malinski:** Você  
**Gustavo Akira Uekita:** Eu só tenho, a gente só mandou um e-mail e no WhatsApp perguntando, é o que podemos fazer por vocês?  
**Guilherme Malinski:** é louco. Os caras são ruim  
**Gustavo Akira Uekita:** Ah, não, eu já ouvi que eles eles falam assim: "Não, a gente desliga o stage para final de semana,  
**Guilherme Malinski:** mesmo.  
**Gustavo Akira Uekita:** a gente desliga o stage para economizar dinheiro, etc. Aí o outro cara vem assim: "Não, não, não, não vi esse cara não, ele tá errado." Eu assim, é gente, é um é beleza, mas assim, eu preciso que meu problema seja resolvido, né? Se vocês ligam, desligam, etc. Aí já não é tanto com a minha, não é tanto comigo, mas com o pessoal de contrato.  
**Guilherme Malinski:** É  
**Gustavo Akira Uekita:** Eu sei que eles eles já me deram tanta dor de cabeça que eu já falo que  
   
 

### 00:06:22

   
**Guilherme Malinski:** mesmo,  
**Gustavo Akira Uekita:** será ser mais amigo já.  
**Guilherme Malinski:** cara. Em seguros eu tinha muita dor de cabeça, ô Gu, porque lá eh meio que era eu que fazia essa ponte de tudo, né? que do que que tinha que fazer, se precisava fazer pro nosso sistema lá, porque lá a seguradora ela atualizava muito API, colocando mais cobertura para carro, sabe? p\*\*\*, agora pode cobrir batida de danos de terceiro até 200.000. E toda vez que subiu uma atualização dessa, ela não era transparente pra gente. A gente tinha que ir lá e atualizar para poder usar esse esse produto. E aí tinha muita atualização de jurídica, né, no geral, que a gente tinha que informar alguma informação para eles poderem fazer a cota do seguro lá. E nisso, cara, tinha vezes que a gente fazia antes da agenda, eles mandavam um e-mail para todo mundo, ó, em maio a gente vai desligar. a gente fazia antes, já deixava pronto, só esperando a fase de rollout. Chegava um pouquinho antes da fase de rollout, ele subiu um novo campo e falava que era pra gente se adaptar com esse novo campo e mudava a data.  
   
 

### 00:07:36

   
**Guilherme Malinski:** Aí a gente ia lá,  
**Gustavo Akira Uekita:** Was?  
**Guilherme Malinski:** se adaptava de novo e esperava. Aí quando a gente fazia isso de novo, de já antecipar, deixar pronto, eu chegava lá, eles não subiam nunca o rollout. Cara, teve uma vez na Bradesco, demorou um ano para eu conseguir fazer o rollout de uma iniciativa lá, porque eles estavam mudando a data toda hora e mudando o campo.  
**Gustavo Akira Uekita:** Caraca,  
**Guilherme Malinski:** É louco.  
**Gustavo Akira Uekita:** tá louco.  
**Guilherme Malinski:** E a Bradesca era pior, eu acho. De lá Bradesco era a pior que eu  
**Gustavo Akira Uekita:** Nossa senhora.  
**Guilherme Malinski:** tinha.  
**Gustavo Akira Uekita:** Eu acho que assim aqui a trash a gente sofre com fornecedor, né? A gente tem nossos problemas considerados, etc. Mas o máximo que eles atrasaram a gente foi 5 meses, 5 se meses eu acho, que foram a questão dos novos SDK. Mas que eles tiram de informação pra gente também. Nossa senhora. Eles falam assim: "Não, tem muita gente usando assim". Aham.  
   
 

### 00:08:31

   
**Gustavo Akira Uekita:** Com essa qualidade muita gente usando, né? Eu tenho mais medo de quem tá usando isso. Teve uma época de que a gente achava que a gente era chato. Eu até falando pro pessoal, a gente deve ser muito chato na época, né? Pessoal usando não reclamando tanto e nós aqui, cara. Eu acho que vai ser nós dois para essa dentro.  
**Guilherme Malinski:** E aí,  
**Gustavo Akira Uekita:** Eu vou compartilhar a tela  
**Guilherme Malinski:** acho que vai mesmo,  
**Gustavo Akira Uekita:** aqui  
**Guilherme Malinski:** tá?  
**Gustavo Akira Uekita:** queão também já foi metade dele.  
**Guilherme Malinski:** Oi, mesmo M.  
**Gustavo Akira Uekita:** H, beleza. Da parte do Thago, eu não faço esses dois já tinham ido. atuando um erro junto com a único para resolver essa parte do encrypited em stage.  
**Guilherme Malinski:** Tá.  
**Gustavo Akira Uekita:** Eh, não é erro nosso, é erro da único. Então, menos mal em produção tá funcionando tudo certinho.  
**Guilherme Malinski:** Top.  
**Gustavo Akira Uekita:** Do Luiz, ele terminou esse spike tecnicamente, então ele já marcou o nosso o nosso refining para semana que vem, segunda-feira.  
   
 

### 00:09:50

   
**Guilherme Malinski:** Beleza, cara. Eu fiquei com uma dúvida desse daí. Ele até me explicou, não sei se você tem contexto,  
**Gustavo Akira Uekita:** Beleza. Pode  
**Guilherme Malinski:** mas clica aí nele. Eu acho que ele já até criou as três três tarefas que a gente vai ter que fazer dess não,  
**Gustavo Akira Uekita:** perguntar.  
**Guilherme Malinski:** mas enfim. Eh, um do que saiu desse spike é pra gente migrar todo o front end, que a taref imediata aqui já dá para puxar.  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** E aí vai ter mais duas spikes, uma spike do BFF pra gente fazer.  
**Gustavo Akira Uekita:** Угуm.  
**Guilherme Malinski:** E deixa eu ler a outra aqui que ele mandou. E a outra é pra gente fazer a externalização  
**Gustavo Akira Uekita:** Sì.  
**Guilherme Malinski:** das dependências do front para pré-carregamento e uso do CDM. Beleza? Aí eu tô com dúvida por a galera aqui de core components, eles estão me pedindo um prazo pra gente conseguir migrar a experiência frontend de biometria e documentoscopia lá pro mono para eles conseguirem mexer no header e no footer lá para porque é deles, né?  
   
 

### 00:10:53

   
**Guilherme Malinski:** Isso eles podem usar as nossas telas e usar esses esses espacinhos para fazer algumas coisas lá. E aí,  
**Gustavo Akira Uekita:** Uhum.  
**Guilherme Malinski:** tipo, a gente precisa fazer as três para que isso consiga acontecer ou se a gente só migrar o front endá para mexer?  
**Gustavo Akira Uekita:** Só migra front end já dá para mexer. Ah,  
**Guilherme Malinski:** Tá,  
**Gustavo Akira Uekita:** as outras duas spikes a gente fez elas para ser depois mesmo, tá?  
**Guilherme Malinski:** tá  
**Gustavo Akira Uekita:** Então, tipo, elas não são obrigatórias para agora.  
**Guilherme Malinski:** bom.  
**Gustavo Akira Uekita:** Migrar o frontend é mais importante e já  
**Guilherme Malinski:** Ah, show de bola. Então, maravilha.  
**Gustavo Akira Uekita:** serviria.  
**Guilherme Malinski:** Então, porque daí não tem impedimento lá da galera seguir com a experiência da tela do novo autoecity, que eles vão colocar um stepper lá em cima para acompanhar as etapa, sabe?  
**Gustavo Akira Uekita:** Hum.  
**Guilherme Malinski:** E aí depende a gente migrar os nossos componentes para lá para que isso aconteça. Achei que ela vi maravilha.  
**Gustavo Akira Uekita:** Beleza.  
**Guilherme Malinski:** Ó lá, vila. Ah, isso aí eu deixei só em validation aí, tá?  
   
 

### 00:11:49

   
**Guilherme Malinski:** Eu fiz a documentação do da esteira de produto da CAF,  
**Gustavo Akira Uekita:** Com  
**Guilherme Malinski:** considerando as regras que a gente vai colocar lá no no componente de residência. Eu fiz só de residência por enquanto. Eu vou fazer uma geral da do verify mesmo do que que ele é, o que que ele faz, que ele daí ele valida mais documentos, tá? Eh, eu deixei o link aí da documentação aí, tipo, era só pra galera bater o olho lá, ver se tava faltando algum detalhe, alguma coisa, porque daí depois eu atualizava lá, tá? Porque eu pedi pro Cloud com o contexto que eu fiz no épico, com o contexto que a gente tem das telas, os comentários do Figma, o uma trad do Slack lá que eu tava falando com o pessoal, se ele conseguiria documentar de acordo com o que eu queria. Aí eu fui editando algumas coisas, mas tá pronto lá já.  
**Gustavo Akira Uekita:** Men eu eu daqui a pouquinho eu dou uma olhada  
**Guilherme Malinski:** Tá.  
**Gustavo Akira Uekita:** boa. É, da minha parte, eu já tecnicamente já terminei os testes em stationing da CAFA. Então, gente, eu tô mais fazendo agora as as documentações, tanto que eu já fiz a documentação da parte dos testes em stage em si, para deus, né, quando a gente mudar para ã, já fiz, já tô terminando também a parte de mudança de template que o Luiz tinha dado como sugestão e tô fazendo alguns testes.  
   
 

### 00:13:16

   
**Gustavo Akira Uekita:** X com fazer meio que um tempo médio para do run time, né? Graças a Deus, run time deles é bem específico que eles deixam na própria request, né? Quando a gente dá um get transaction, coloca lá quanto foi tempo que demorou para fazer aquela transaction. Eh, basicamente eu desbloquei o K6 do que eu pude observar. Então eu tô tendo fazer uma automação no via push no geral. É isso. Eh, hoje de manhã eu também eu tava com eu tirei algumas dúvidas do Gabriel em relação ao app e é isso.  
**Thiago Lobo Da Silva:** Bom dia,  
**Guilherme Malinski:** Boa.  
**Thiago Lobo Da Silva:** pessoal.  
**Guilherme Malinski:** E aí, Thago?  
**Thiago Lobo Da Silva:** Opa, desculpa aí,  
**Guilherme Malinski:** Beleza?  
**Thiago Lobo Da Silva:** eu não vi que tinha trocado aqui o horário.  
**Gustavo Akira Uekita:** Bom dia, pessoal. Tudo bem?  
**Henrique Luiz Sousa:** Bom dia,  
**Gustavo Akira Uekita:** Vamos lá.  
**Guilherme Malinski:** A boa dele,  
**Henrique Luiz Sousa:** Ja.  
**Gustavo Akira Uekita:** Bom,  
**Guilherme Malinski:** tropa. A boa dele  
**Gustavo Akira Uekita:** fica boa.  
**Guilherme Malinski:** já.  
   
 

### 00:14:17

   
**Gustavo Akira Uekita:** Eu, desculpa, professor,  
**Luiz Morais:** vi  
**Gustavo Akira Uekita:** eu tinha começado a dele porque eu tinha passado uns 10 minutos, eu falei: "Guerme, eu acho que vai ser nós duas."  
**Henrique Luiz Sousa:** É, eu fiquei preso em outra em outra tarefa aqui e acabei não vindo e eu imaginei que o que o  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** Thiago e Luiz não tinham chegado por conta do da mudança de horário também,  
**Thiago Lobo Da Silva:** Nada.  
**Henrique Luiz Sousa:** né?  
**Thiago Lobo Da Silva:** tá  
**Henrique Luiz Sousa:** A gente tá acostumado às 10, né? Aí eu dei um ping para eles chegarem aqui também.  
**Luiz Morais:** É verdade, verdade. Bom dia, pessoal.  
**Thiago Lobo Da Silva:** passando.  
**Luiz Morais:** Mas eu eu nem ia entrar porque eu tava meio que focar em outra tes que também coloquei lá no chat, mas já vou dar uma espiadinha rápida aqui. Eu já coloquei lá na tesc, né? Eu marquei perdão, no canal que eu marquei o refin. Se vocês não puderem aquele horário, aquele horário, aí vocês me dão toque, tá bom? Pra gente colocar o melhor horário aí.  
**Gustavo Akira Uekita:** M.  
   
 

### 00:15:09

   
**Luiz Morais:** Mas basicamente terminar esse spike hoje, sobrar algum restinho passou segunda pela manhã. Na verdade, se sobrar algum restinho estica até mais para não ter risco da gente passar de segunda e aí segunda a gente faz.  
**Gustavo Akira Uekita:** Oh.  
**Thiago Lobo Da Silva:** Boa. É,  
**Gustavo Akira Uekita:** Tiago.  
**Thiago Lobo Da Silva:** o problema é o problema número um desse cara aí era que em stage tinha um no Trust BFF tinha um hard coded lá que substituía o parâmetro encrypted encrypted que o front  
**Gustavo Akira Uekita:** M.  
**Thiago Lobo Da Silva:** mandava era um hard coded eh do serasa basicamente. Então, Trush recebia um outro parâmetro que era low ã  
**Gustavo Akira Uekita:** Угу.  
**Thiago Lobo Da Silva:** profile, foto, acho que algo desse tipo. E o incrubador realmente não chegava em trust. Eh, isso foi resolvido, mas eh e aí o analyze, né, o barra analyze dá volta 200, mas eu fiz umas cinco, seis biometrias ontem depois de eh corrigir esse erro em staging. E aí ainda assim, a gente recebe o eh não conseguimos validar sua biometria. Aí eu tô vendo aqui, pelo que eu entendi, é um problema numa chamada para wir parece que diverge entre a chamada ã da URL em produção e em stage pro V1 proxess, né?  
   
 

### 00:16:48

   
**Thiago Lobo Da Silva:** Então eu tô olhando esse cara aqui,  
**Gustavo Akira Uekita:** M.  
**Thiago Lobo Da Silva:** mas esse é o status. A gente passou pelo Analyise, a gente recebe uns 200 agora, não tá mais hardced. E eu tô vendo porque basicamente a gente retorna tudo 200, né? É só, pelo que eu entendi, a gente não tá batendo no final lá mesmo na Único na no no ambiente de stage, mas aí eu vou continuar investigando aqui e aí atualizo vocês qualquer coisa, mas no geral sem impedimentos.  
**Luiz Morais:** Noagão, tem umas eh uns retorno simulado conforme o prefixo do CPF. Dá uma olhada lá na toque de teste em stage,  
**Thiago Lobo Da Silva:** Hum.  
**Luiz Morais:** porque esse prefixo, esse resultado aí, esse retorno pode ser um resultado esperado, provocado e aí pode ter outro outro parâmetro,  
**Thiago Lobo Da Silva:** Pode ser,  
**Luiz Morais:** outro CPF.  
**Thiago Lobo Da Silva:** pode ser. Eu acabei não trocando de person, então eu  
**Luiz Morais:** No confluí tem guia de integração,  
**Thiago Lobo Da Silva:** vou  
**Luiz Morais:** teste stage de biometria. Lá tem as os as CPFs.  
**Thiago Lobo Da Silva:** boa M.  
**Gustavo Akira Uekita:** Só toma cuidado em relação a essa parte do encrypted, tá?  
   
 

### 00:18:02

   
**Gustavo Akira Uekita:** Que isso daí foi uma um tem meio que tipo um um puxadinho pra gente impedir que o nosso ock tivesse erros de time out. Por quê?  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** Porque quando a gente mandava a imagem em si que os STK gerava e o Wiemk meio que travava. Isso já isso acontece várias vezes em relação a stage, tá? Então, eh, quando a gente fez aquele hard coded, porque basicamente o Irm não aguenta receber a imagem em si, na maioria das vezes, né? Aí ele meio que vai dar um time out em você.  
**Luiz Morais:** Nesse caso, acho que é só incluir o campo em criptos com um valor menor, né?  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** Talvez já resolva.  
**Gustavo Akira Uekita:** É, é que o encrypted não não é importante em stagem, né?  
**Luiz Morais:** Угуm.  
**Gustavo Akira Uekita:** Então eu acho que substituir ele por um valor menor é fábrica, desde que seja também uma imagem, tá gente? Não pode ser qualquer coisa também,  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** desde que seja uma imagem já resolve. Boa. Só para dizer o pessoal, eu tô, eu já terminei os testes em stagiai eu já escrevi os testes, a documentação dos testes em stage lá no confluence.  
   
 

### 00:19:32

   
**Gustavo Akira Uekita:** Tô terminando os a documentação do como mudar o template lá na CAF, lá no portal da CAF. Coloquei, tô colocando todas as imagens, etc. E tô fazendo os testes de benchmark do do OCR. Eh, ele não aceita K6, infelizmente. Ele fica, ele fica para quando a gente vai para K6, ele vai pra mesa sempre, ele vai pra validação manual. E como em stage, como na conta teste, a validação manual tá desligada, a gente não tem, então fica processando para sempre. Eh, mas eu tô fazendo via porque no postman funciona, né? Não vai para validação manual. Eu tô fazendo automação via p, pegando os tempos médios, short time e fazendo os cálculos. Fala,  
**Henrique Luiz Sousa:** Eh,  
**Gustavo Akira Uekita:** Henrique.  
**Henrique Luiz Sousa:** pode concluir. Eu eu só tenho um um assunto para para falar aqui, mas pode ser por último.  
**Gustavo Akira Uekita:** Ah, tá certo. Eh, com isso eu tô fazendo os teste F Pachman. Tô fazendo as automações. Eh, basicamente eu espero terminar até hoje à tarde esses testes para trazer um ben pra equipe,  
   
 

### 00:20:49

   
**Thiago Lobo Da Silva:** Ja.  
**Gustavo Akira Uekita:** mas não tá saindo muito daqueles tempos de 17 segundos e 25 segundos, não. Tem alguns que vai um pouquinho mais, 26. Tem alguns que vai um pouquinho menos, 25, 24, mas tá na média dos 25 segundos e dos 17, 16 segundos.  
**Luiz Morais:** Tá bom, né? Se produção com a concorrência manter isso daí, acho que tá ótimo,  
**Gustavo Akira Uekita:** Sim, se se manter na concorrência em produção,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** tá OK? A minha única preocupação seria em relação à experiência do próprio cliente, se eles ficariam um tempo até que bem eh substancial, entre aspas, né? Se a gente esperasse todo o todas as transações terminarem, ou seja, tanto a transação de OCR quanto a transação de verify mas do que eu entendi, a nossa preocupação principal seria em relação ao OCR.  
**Luiz Morais:** Mas elas vão ser em paralelo,  
**Gustavo Akira Uekita:** por causa que a gente eh que eu entendi que  
**Luiz Morais:** né? Ou vai ser frequência?  
**Gustavo Akira Uekita:** o que eu entendi que o Guilherme tinha falado, pode até me corrigir, Guilderm, mas era que a gente ia rodar o OCR para ver depois se a gente rodar o verify AI, porque não adianta a gente rodar o verify AI e ele ser aprovado,  
   
 

### 00:22:00

   
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** mas o OCR,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** mas o o a coisa que a gente tá validando não sei o que a gente quer, né? Tipo, o verify AI fala:  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** "Ah, é, é autêntico, mas é, sei lá, não é um comprovante de residência,  
**Luiz Morais:** é,  
**Gustavo Akira Uekita:** é uma CNH que eles  
**Luiz Morais:** nesse sentido, sim. Vale a pena. Agora, se fosse possível rodar os dois em paralelo,  
**Gustavo Akira Uekita:** que  
**Luiz Morais:** mesmo aceitando o risco de rodar e perder, teria um ganho na experiência do usuário, porque o paralelo iria reduzir o o tempo,  
**Gustavo Akira Uekita:** Ah, sim.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Se fosse paralelo, na verdade, a gente podia fazer na mesma  
**Luiz Morais:** A gente pode acabar nesse se rodar paralelo,  
**Gustavo Akira Uekita:** transação.  
**Luiz Morais:** a gente vai ter um grande experiência do usuário, mas a gente pode ter um custo a mais em processar coisas que não processaria. Aí é um tradeoff que se for a experiência for muito importante,  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** pode ser vale a pena,  
**Gustavo Akira Uekita:** Pode ser válido.  
   
 

### 00:22:50

   
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** F  
**Guilherme Malinski:** O da do que você fala chama CR a validação de  
**Luiz Morais:** Juntos isso, juntos. E aí a gente vai reduzir o tempo, vai ficar mais rápido,  
**Guilherme Malinski:** fraude.  
**Luiz Morais:** porém a gente tem risco da gente tá processando uma coisa que não eh vai ser inválido ali. Então a gente vai ganhar na experiência, mas a gente perde nesse sentido aí. Aí, o que seria mais importante?  
**Guilherme Malinski:** é que tem um ponto que por mais que eu rode a validação antifraude, ele não vai ter ganho na experiência pro usuário, tá? Dá validação antifraude em específico, porque a o a consulta para esse resultado pelo crio, ela vai vir só depois da pasta completa, depois de coletar tudo. Então não é na hora. Eu tentei negociar da gente na hora tentar dar um feedback pro usuário, caso ele tenha caído num greay zone pela política, tá? A partir do resultado lá da certa, o time de risco monta um um uns corisco fic e aí se caíse não  
**Luiz Morais:** Nesse nível não teria como, Gu, eu falo Falo mais assim, na hora de processar esses dois aqui,  
   
 

### 00:23:51

   
**Guilherme Malinski:** per  
**Luiz Morais:** em vez de processar um, depois outro aqui e acho que depois é que a gente vai pra política, né? Depois de processar os dois, né?  
**Guilherme Malinski:** isso.  
**Luiz Morais:** Isso. Então,  
**Gustavo Akira Uekita:** Yes.  
**Luiz Morais:** em vez de processar um outro e depois ir pra política, a gente processava os dois juntos, pegava o resultado dos dois com tempo maior, máximo de um ou de outro, e ele ia pra política. Assim, a gente reduziria alguns segundos o o tempo que ele passa com a  
**Guilherme Malinski:** Tá. Eh, aí, só uma dúvida,  
**Luiz Morais:** gente.  
**Guilherme Malinski:** se eu rodei o OCR e o OCR tá falando que é um tipo não aceita, não é uma residência, eu vou est gastando com uma antifraude também.  
**Luiz Morais:** É isso.  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** É a parte ruim.  
**Gustavo Akira Uekita:** o antifalde é mais caro que eu vi.  
**Luiz Morais:** É caro, né? Se for caro,  
**Guilherme Malinski:** Não.  
**Luiz Morais:** então talvez seja melhor aumentar um pouquinho alguns segundos na experiência.  
**Gustavo Akira Uekita:** É, é, é até carinho. E também é que é o seguinte, né?  
   
 

### 00:24:47

   
**Gustavo Akira Uekita:** Eh, a gente tem que ver se a gente vai deixar o usuário na experiência durante o verify também. É porque, tipo assim, o que que acontece em documentos Copia Manager que eu entendi lá pelos pelo que o pessoal tá montando no fluxo, é que eles não vão esperar o verify AI, o verify AI barra o quer Manager, né? É o mesmo mecanismo.  
**Henrique Luiz Sousa:** Isso deveria ser assíncrono, né? a gente conclui a ingestão, libera a experiência pra próxima etapa e assim que a gente faz essa executa o  
**Gustavo Akira Uekita:** Isso.  
**Henrique Luiz Sousa:** verify. Aí eh, a política ela é executada pelo produto num momento posterior. Então, a gente termina, a experiência continua, a gente tem o tempo, seus segundos até algum minuto ali para que aconteça. E aí só lá no fim do processo que o produto chama política, que vai coletar todos os resultados e e fazer uma  
**Gustavo Akira Uekita:** Угу.  
**Henrique Luiz Sousa:** recomendação ali, né, uma aprovação ou não.  
**Luiz Morais:** Uhum. Mas se tiver inválido, ele eles redirecionam de novo para ingerir novo  
**Henrique Luiz Sousa:** Então aí se tiver inválido, cada produto vai ter que tratar da sua maneira.  
   
 

### 00:26:02

   
**Henrique Luiz Sousa:** Aí eles poderiam, por exemplo,  
**Luiz Morais:** documento.  
**Henrique Luiz Sousa:** eh, direcionar a experiência para uma nova captura de de comprovante ou eles podem entender que nesse momento vai ser reprovado com algo inválido, entendeu? Aí eles têm a flexibilidade de tratar da maneira que considerarem mais adequada.  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** Nesse cenário assíncrono aí já é desnecessário a gente conversar sobre o paralelismo do OC Verify  
**Henrique Luiz Sousa:** Угуm.  
**Gustavo Akira Uekita:** Sì.  
**Guilherme Malinski:** Ó, Gu, só para você entender mais ou menos, tá? Depois que eu capturei o documento desse cliente, que ele anexou aqui, ele vai tá pronto para eu enviar aqui para doc em teoria, pensando na experiência.  
**Gustavo Akira Uekita:** Mhm.  
**Guilherme Malinski:** Esse tempo que ele esperaria em tela é para aguardar para ver se o OCR foi concluído com sucesso. Hoje tá 10 segundos o timer mínimo aqui, eh, máximo, né, que ele espera, na verdade, porque a gente ia ser um pouco mais rápido, mas tudo bem, a gente pode ver. Eh, e aí se o OCR ele me devolver algum resultado aqui, tipo que é um dos tipos aceitos ou não, eu daria uma tela de erro aqui para ele, para ele já enviar um novo, entendeu?  
   
 

### 00:27:14

   
**Guilherme Malinski:** para antecipar o que um analista teria que fazer. Então, por exemplo, a gente vai enviar do nosso lado da residência, né? A gente vai falar que é uma luz, na verdade, a gente vai falar que pode enviar uma luz, uma água, um sei o quê, não sei o que, não sei o quê,  
**Gustavo Akira Uekita:** Угу.  
**Guilherme Malinski:** não sei o quê. E aí a certa vai me devolver falando se ele é um desse tipo ou não. Se eu ver que deu mat, ele passa. Se eu ver que não deu mat com esse documento que a gente estava esperando, ele cai já num cenário de erro no qual ele tem que enviar novamente, sabe? Isso aqui é mais para antecipar.  
**Luiz Morais:** Essa tela aí da nossa de documentoscopia, Gu,  
**Guilherme Malinski:** Essa é da nossa de residência.  
**Luiz Morais:** da nossa tela ainda, né?  
**Guilherme Malinski:** Isso.  
**Luiz Morais:** Aí, nesse caso aí o fluxo fica um pouco fica diferente do que o acabou de escrever. Nesse caso, ele fica simples, né? dependendo da validação.  
**Henrique Luiz Sousa:** Eh, isso entra naquela discussão que a gente teve ontem lá no no SLEC, que a gente tinha dois caminhos, um a gente forçava a experiência a esperar a validação do OCR e o outro a gente deixava seguir a experiência e ele seria reprovado lá na frente.  
   
 

### 00:28:09

   
**Henrique Luiz Sousa:** E aí, eh, o produto permitiria uma e solicitaria uma nova captura ou não. Essa, esse desenho que o Gui tá mostrando já elimina essa segunda possibilidade. É a primeira que a gente tinha discutido, que aí a gente executa, chama o OCR, aguarda a validação de tipo, se tá certinho, se o tipo bate, a gente deixa seguir. Não, a gente solicita um  
**Gustavo Akira Uekita:** Hum. É,  
**Henrique Luiz Sousa:** novo  
**Gustavo Akira Uekita:** a gente só tem que a gente pode colocar isso dentro do put do quando for fazer alguma coisa em relação a residência. É, mas não é só uma questão de a gente mudar um pouquinho a experiência, o nosso fluxo, né? Nosso, o nosso fluxo muda bastante,  
**Henrique Luiz Sousa:** ô ô gente.  
**Gustavo Akira Uekita:** na verdade.  
**Henrique Luiz Sousa:** Gente, a gente tá dando um horário aqui e a gente tem outra agenda agora às 10, aquela aquela sobre a E eu queria só aproveitar eh para para avisar para vocês, na semana que vem eu vou est off, tá? Eh, acho que eu já tinha comentado com algumas pessoas, mas eh vou estou deixando mais ou menos encaminhado os pontos.  
**Guilherme Malinski:** M.  
**Henrique Luiz Sousa:** Depois eu tenho uma agenda com o Gui para repassar o que falta. Se vocês precisarem, chama para chamar o Gui ou o Ronaldo e eu estarei de volta no dia 11, tá? Então é só semana que vem tô tô fora. Dia 11 eu tô de volta de novo. Belê?  
**Guilherme Malinski:** Exato.  
**Henrique Luiz Sousa:** Valeu, pessoal. Vamos partir para outra agenda.  
**Luiz Morais:** Valeu.  
**Henrique Luiz Sousa:** Valeu. Bom dia.  
**Luiz Morais:** Nossa.  
**Guilherme Malinski:** Valeu,  
**Luiz Morais:** Valeu, B.  
   
 

### A transcrição foi encerrada após 00:29:49

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr