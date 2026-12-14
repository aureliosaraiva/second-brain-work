Here is the result of "fetch" for the Page with URL https://app.notion.com/p/384ed3be185b81dfb1e3ce41f8740e0a as of 2026-06-19T12:52:35.833Z:
<page url="https://app.notion.com/p/384ed3be185b81dfb1e3ce41f8740e0a">
<ancestor-path>
<parent-page url="https://app.notion.com/p/384ed3be185b818ca658c179f66b5f0d" title="Alinhamento sobre backoffice dos motivos ‣"/>
</ancestor-path>
<properties>
{"title":"Alinhamento sobre backoffice dos motivos"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Comentar com Gustavo para mudar o esquema de comentários internos e públicos [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b80459d66ed2a5325ad4a]
	- [ ] Ajustar labels para diferenciar comentário interno e comentário público nos modais [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b8059ad30e6b8e3ee00c5]
	- [ ] Implementar campo de comentário interno para motivos de recusa [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b806d8e38dd2ca941839a]
	### Progresso
	- Mapeamento de comentários que aparecem ao selecionar motivos foi concluído [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b804aae30cfd662f7ca93]
	- Conversas com Renan sobre notas e aba de análise - definido que não será mostrado para comercial [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b807c98a4d650328241ac]
	- Análise de como funcionavam as notas no sistema de auto fim concluída [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b801abb9ec81da046a399]
	- Mapeamento de motivos de recusa com time de risco finalizado [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b80159acec34c6dcf6dd9]
	- Decisão tomada sobre estrutura de comentários: campo para mensagem de operação ficará público no histórico de notas [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b80fab5c5f1c6d7b0a7ec]
	- Confirmado que motivos de descarte da LAP podem usar a mesma listagem e base de dados dos motivos de recusa [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b80658279f46ccecd91fc]
	### Bloqueios
	- **Necessidade de coletar informações detalhadas sobre análises:** Atualmente as decisões de recusa (especialmente fraude) acontecem sem registro detalhado do raciocínio, o que dificulta automação futura via IA [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b808d93f0c3ee32f2400a] [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b805ba8cfc16fbdb77c98]
	- **Falta de parecer claro nos processos:** Analistas de formalização precisam descrever por que consideraram algo como fraude ou outro motivo de recusa, não apenas selecionar um motivo genérico [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b8062be62ec2a97b470a3] [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b80cf9db1fb2d5e0fdfec]
	- **Informações sensíveis vs transparência:** Motivos de recusa podem conter informações que não devem ser compartilhadas com comercial (ex: biometria não bate com CPF), mas são necessárias para outras áreas [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b80089d24ecddfd118e4e] [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b80d6ba61e6cc1b36a25a]
	- **Diferenciação entre pendências e recusas:** Pendências podem ter comentários públicos, mas recusas precisam de tratamento diferente com comentários internos obrigatórios [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b80cb9322d8ecc98a0905] [^https://www.notion.so/384ed3be185b818ca658c179f66b5f0d#384ed3be185b80d888deda0989c6427a]
<empty-block/>
	<empty-block/>
<empty-block/>
	։
	Thank you.
	Oi, bom dia, tudo bom? Acho que vai ser rápido, tá? Sim, que às vezes as coisas é mais fácil explicar.
	A gente conversou com o Renan ontem para falar sobre aquela questão das notas e aquela aba de análise. para não mostrar para comercial, né?
	Quando a gente mapeou esses comentários aqui.
	Quando a gente mapeou aqui esses comentários que apareceria quando selecionasse motivo, todos esses comentários na verdade não tinha nenhuma... O Renan ainda acha que talvez não faça sentido ter nenhum comentário ali porque sempre vai ser um copy e cola de uma mensagem.
	Só que hoje já é o comportamento que eles realizam. Aí no final a gente acabou vendo até como que era em auto fim, como que funcionava as notas lá. E a gente tinha decidido naquela época deixar um campo que era apenas para mensagem para operação.
	E essa mensagem ficava pública nas notas. Eu acho que é mais ou menos essa estrutura que vocês viram lá no back. Aí a gente queria entender se tinha alguma preocupação do seu lado de fazer esse comportamento aqui também. E aí esse não mostra para comercial, para ninguém além de formalização e crédito.
	E aqui essa mensagem para operação ficaria disponível no histórico aqui das notas.
	Minha visão é que ainda a gente... Hoje isso acontece na surdina, entre planilhas, entre operações. A gente precisa armazenar em algum local comentários privados. Foi feito, o que me levou a considerar que isso talvez seja uma fraude. Eu acho muito ruim uma pessoa, um time de formalização simplesmente dar um motivo de fraude, arbitrariamente por fraude.
	Ele deveria descrever por que ele está considerando isso como fraude. Então eu acho que a gente não tem essas informações claras hoje que geraram essa motiva. E isso é extremamente importante se a gente quiser automatizar o fluxo. Se eu quiser olhar o histórico de como os analistas de formalização fizeram uma avaliação, eu preciso analisar o que eles consideraram.
	Isso só tem um motivo? Porque ele tem vários itens. A gente pode começar depois com o time de formalização.
	Eu acho que a gente começa a perder informação. Boa. Quando a gente mapeou como pessoal de risco altos motivos de, por exemplo, de recusa, eles falaram pra gente que tem alguns. Você acha que esse é o tipo de nível de parecer que a gente precisa ou precisaria ser mais detalhado ainda?
	Esse é o motivo que eles selecionam, tipo, comprovante de pagamento fora do padrão, e aí essa mensagem de baixo é o que eles sugeriram de deixar como histórico público, né? Isso, quando a gente tá falando de motivo de dependência. Para mim, os motivos de recusa poderiam gerar informações que eu não deveria estar fornecendo para o comercial.
	Porque ele colocou ali a biometria não bate com o CPF. Está muito nessa recusa. Fora da política e cliente descartado por motivos internos. Para eles faz sentido incluir essa informação. Para que uma outra pessoa de formalização ou alguma área de risco precise saber disso que tá ali descrito?
	Aparentemente entre eles não tem essa necessidade. Ok, eles podem estar se resolvendo entre eles. Como que ela fez a análise e por que ela rejeitou com fraude. Mas aqui a gente quer reduzir cada vez mais a ação humana nessas tarefas. E se eu não começo coletar essas informações de como é que o consultor realmente fez a análise, de como é que ele fez a recusa, né?
	Eu não consigo treinar uma IA depois para poder tomar essa decisão. O que eu talvez sugeriria, é que a gente tenha um comentário no modal. Se a gente não tem claro exatamente como vão funcionar esses comentários aqui, para mim talvez faça mais sentido a gente omitir esse comentário, deixar só a seleção do motivo e deixar o consultor colocar diretamente notas.
	É, a pendência é ok, né? Qual o motivo interno de formalização? Não pode ser uma decisão arbitrária. Pelo que eu estou entendendo, documentação divergente 3, eles devem ter uma planilha onde vai estar lá escrito documentação divergente 3 e o motivo dessa documentação divergente 3. Usam códigos?
	É que esse código, na verdade, pelo que eu entendi, é para comercial. Mas o motivo em si é porque o comprovante de pagamento está fora dos padrões. O problema é o recurso. O problema pra mim é quando eu rejeito. Considerando que a gente tem um modal para cada um e tem essa divisão, a gente poderia fazer uma experiência diferente para cada um.
	E quando for de recusa, não vai para notas. Sempre que for, se bem que não é cliente descartado ainda né? Tem uma outra sugestão aí. Talvez fique mais claro. Esse é o comentário interno, esse é o comentário público. Isso acontece, por exemplo, no ano gira.
	comentário público para o cliente. Não tem onde botar essa informação? O que eles vão fazer? Eles vão criar uma planilha.
	Aí eu criei um sistema apartado porque não deu recurso para eles fazerem isso.
	Esse comentário de recurso interno seria um campo aberto, para preencher com o detalhe que ele for encontrando? Se for um motivo interno de recusa ali, aí ele detalha pra gente. Porque talvez fique mais claro, né? Aí até a gente aprende como funciona.
	Na hora de mudar o processo, na minha opinião, eles têm que botar um parecer claro, não só o motivo. A gente precisa começar a alimentar esse processo. Eu concordo com a solução. A gente até tinha falado um termo. Eu só ia perguntar uma coisa, Aurélio. A gente lá atrás tinha falado da questão do motivo de recusa. Na Lapa atual, não sei se é assim, mas na application atual...
	A gente seleciona o motivo para o descarte. Poderia replicar como motivo para o descarte? Inclusive quando ele conversou sobre isso ali... Eu esqueci, mas é que eu acho que a gente tem que ter um motivo de descarte também da LAP. Pode ser a mesma lista, na minha opinião.
	Pode ter alguns motivos adicionais ali.Parte do processo vai ser descartado via orquestrador. Então o processo de descarte do orquestrador poderia pegar a última tarefa que rejeitou e replicar isso como motivo de descarte? Mas usaria a mesma listagem, a mesma base de dados.
	Hoje tem uma regra lá sobre esse descarte da LAP mesmo. Isso, aí para cada motivo é alguma coisa. Mas esse é um ponto que a gente ainda não precisa teóricamente se preocupar com o embargo. Quando tiver returning, aí é importante o embargo. Hoje não acontece porque a gente tem que ler nenhum account lá, mas acho que se a gente tirar... Bom, talvez a Keyzition também dê uma segurada nisso, mas dando um exemplo, a pessoa pode pegar um lead de vários parceiros juntos. Acho que a Keyzition não segura nesse caso, sabe?
	Pelo lead form ele não consegue repetir, mas pelo parceiro sim. اس کو ڈال سکتے.
	A gente não tem esse ponto de embargo no nosso radar.
	Então tudo faz sentido deixar o nome do motivo. Aí a gente deixa um outro label de comentário interno. Ajustaria o texto ali para que comentário público. Para mim o comentário não vai influenciar muito nesse caso aqui. Aí, nessa primeira versão pode ser sem esse modal, ele tem que ir para lá.
	Isso aí. Não muda nada do que a gente tinha pensado. seria alguma coisa.
	Não, ele vai colocar só em notas. Depois criei um novo campo que é o do interno. Ele é só de comentários internos, né? Eu vou comentar com o Gustavo para mudar esse esquema. Fechou, galera. Valeu!
</content>
</page>