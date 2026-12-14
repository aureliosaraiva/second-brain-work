Here is the result of "fetch" for the Page with URL https://app.notion.com/p/406ed3be185b81789488eaed69a7a601 as of 2026-10-27T16:39:49.825Z:
<page url="https://app.notion.com/p/406ed3be185b81789488eaed69a7a601">
<ancestor-path></ancestor-path>
<properties>
{"title":"Aurelio / Rafael"}
</properties>
<content>
<p>
### Tarefas

- [ ] Rodar o script com base na Praline (segunda-feira) [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b809eb624f789684590d3]
- [ ] Fazer merge do Request Analyzer para verificação por Squad (não mais por Drive) [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b809eb624f789684590d3]
- [ ] Alterar o spec-out das aplicações [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80b0b14ce7eced5764e3]
- [ ] Gerar GitHub Teams [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80b0b14ce7eced5764e3]
- [ ] Alterar o code owner de todas as aplicações [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80b0b14ce7eced5764e3]
- [ ] Rodar script no GitHub para pegar todos os repositórios ativos e suas rulesets, e replicar para o safe settings (gerenciar como código) [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b8091b185db156e8a618c][^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80e8b80ff0a2bcc23820]
- [ ] Testar replicação de rulesets em 2 ou 3 repositórios antes de escalar [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80e8b80ff0a2bcc23820]
- [ ] Definir processo via DUP com autocommit para publicação automática do OpenAPI/schema no Backstage [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b809b82aeed65ca816a35]
- [ ] Evoluir para comentários por coluna no schema (etapa futura) [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80e19e9eed2c279df254][^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b809b82aeed65ca816a35]

### Progresso

- <b>OpenAPI / Schema no Backstage:</b>
  - O OpenAPI já gera automaticamente no momento do merge, a partir de marcações no projeto, publicando sem intervenção manual [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b803bab26d06c085f80a2]
  - Discussão sobre gerar o schema via DUP com autocommit para persistir no Backstage com o mínimo de fricção [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b809b82aeed65ca816a35]
  - Ter dados no Backstage viabiliza consultas via MCP — ex.: listar todas as aplicações que salvam CPF no banco, sem precisar de acesso direto à AWS [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80109082d72d44f05a5e]
  - Estruturas do tipo JSON B ainda ficam "cegas" (limitação conhecida) [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80aaa33aface7c9a89e8]
- <b>Migração para verificação por Squad (Request Analyzer):</b>
  - Squad passa a ser obrigatório; Drive não será mais o critério de verificação [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b809eb624f789684590d3]
  - Após o merge, o fluxo será: alterar spec-out → gerar GitHub Teams → alterar code owners [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80b0b14ce7eced5764e3]
  - Pessoas que não atualizaram os vínculos perderão acesso para abrir PRs — impacto esperado e aceito [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80b0b14ce7eced5764e3]
- <b>Safe Settings / Rulesets como código:</b>
  - Ideia de pegar todas as rulesets ativas (hold settings e environments) e replicá-las para o safe settings, gerenciando tudo via código [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b8091b185db156e8a618c][^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80e8b80ff0a2bcc23820]
  - Benefício: rastreabilidade via commit e remoção da necessidade de acesso admin nos repositórios [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80e8b80ff0a2bcc23820][^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80769b62c1a9fd16583d]
  - Problema atual: regras conflitantes e duplicadas (ex.: validação já coberta pela ruleset global sendo replicada em repos individuais) [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80769b62c1a9fd16583d]
- <b>Ambiente de Stage:</b>
  - Várias aplicações sem uso rodando no ambiente de stage foram identificadas e derrubadas [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b808b81c2c2d2eb5ae7b8]
  - Uma única aplicação consumia \~\$350/mês; o total identificado era \~\$1.000/mês [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b808b81c2c2d2eb5ae7b8]
  - Foi aberto um card envolvendo Jefferson sobre o tema [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b808b81c2c2d2eb5ae7b8]

### Bloqueios

- Script de arquivamento de repositórios é executado manualmente e não é bem estruturado; depende de extração do namespace com pod do núcleo em produção para evitar arquivar projetos ativos [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80bf8ffbe234b81826b5]
- Estruturas JSON B no schema ainda ficam sem visibilidade no Backstage (limitação a evoluir) [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b80aaa33aface7c9a89e8]
- Não há processo automatizado para manter comentários de descrição das colunas atualizados pelos times [^https://app.notion.com/p/406ed3be185b817099a1dda65ae6bc6f#406ed3be185b809b82aeed65ca816a35]
</p>

<p>
<p />

<p />
</p>

<p>
<p />

Então, é isso. Até a próxima.

Que devo essa honra aí de tempo precioso aí também.

Falei? Não, você que mandou o invite.

Então, mas é isso, foi, peraí, tô confuso agora.

Isso, isso era, isso era, você tinha mandado um reward e soltei. Na verdade fui eu que mandei.

Nossa cara, olha que louco isso, na verdade não fui eu que mandei, na verdade foi o Manu que mandou o invite, só que ele não se incluiu no invite.

Aham.

O próprio OpenAPI já faz isso, só que ele gera no momento do merge, ele pega o que tem de marcações no projeto, gera o OpenAPI e publica automaticamente, ou seja, ninguém vai esquecer de gerar esse negócio.

Ele gera a partir de um Dump do esquema.

Esse é o detalhe assim, o destrutor é o detalhe desse vídeo.

Não, não, não, mas se a rede gera isso automaticamente, aí o galera não tem nem como se preocupar com isso, né? Tá. Eu acho que o único detalhe, mas eu acho que é uma etapa depois, né, que é o que que a gente faz com uma... documentação, comentário acho que em cada coluna, comentário em cada coluna para a gente fazer, mas eu acho que, cara, tem isso aí, é uma mona roda para o time de dados, time do EBR e tudo mais aí também, porque pra tudo lá a gente meio que consegue

de certa forma, sei lá, escutar a atualização desse processo e notificar, sei lá, processos que estão rolando aí, sabe?

Ah, cara, faz sentido, né? A gente não tem esse controle há algum tempo já, e faz sentido a gente ter essa visibilidade, tá? Alguns pontos aí. Uma série de bagulhos, acho que tem estrutura de Jason B. Essa estrutura de Jason B ainda fica cega, tá? Então, só pra saber. Mas beleza, eu acho que pode ser uma evolução na sequência do que a gente faz com isso, né?

ter os dados também no Backstage também permite a gente fazer consulta via MCP. Olha que maravilha. Dá pra gente instrumentalizar isso de uma forma mais eficiente também, né? E fora que é muito mais fácil, cara, eu pesquisar a... fazer uma análise aqui com o Cloud, olha, me lista todas as aplicações que tem salvo o CPF no banco de dados. É muito mais barato consultar isso no Backstage, no catálogo, do que dar acesso a AWS para pegar o parâmetro Store do banco de dados, conectar, gerar o DUP.

Olha o custo disso aí, fora o risco, fora porque a credencial que tem lá é de rute, não tá nem pra fazer isso. Então assim, é muito mais fácil pra eu gerar scripts de automatização pra analisar como é que tá o uso dos schemas. Cara, pra mim isso é sensacional.

Eu acho que dá pra botar isso num processo sim, tá? Deu uma forma de gerar isso via DUP e fazer autocommit além do processo, eu acho. Isso geraria o mínimo de fricção hoje para a operação. A gente coloca o processo lá, ele gera automaticamente, persiste isso. E depois a gente vê os outros use cases, como é que a gente mantém o pessoal atualizando os comentários.

de amelioration das colunas, e ver, sei lá, ver retroativo, e sei lá, qualquer coisa de gênero.

Não, tranquilo. É, esse negócio de falar em Rollers aí, segunda-feira eu devo rodar o script lá com base na Praline, né? Aí eu devo fazer um merge aqui pro Request Analyzer, tá? Porque ele vai mudar lá o... o SPEC ALU da verificação, ou seja, ele passa a verificar pelo SQUAD, ou seja, não mais pelo DRIVE, e SQUAD é obrigatório, então não importa, se a DRIVE tem um SQUAD, cara, tem que ter um SQUAD vinculado e associado.

E aí, nesse momento, eu só vou alterar o spec-out das aplicações, aí num segundo momento eu vou gerar os github... Teams, né? E depois disso aí é que eu vou alterar o code owner de todas as aplicações, tá? Sim, esse dia vai dar bastante problema porque as pessoas vão perder o acesso para fazer pull request se elas não atualizaram lá, né? Seja a aplicação ou seja os vínculos de SQLite, né? Mas assim, não tem muito o que fazer, não dá para ficar cutucando todo mundo o tempo inteiro aí, né?

Sim, depois vai esquecer, depois a galera vai abrir PR lá pra editar os CodeAwner lá e ele vai replicando isso no GitHub e a gente tira a permissão disso aí, tá? Eu acho que uma próxima etapa aí, o Rafa... Pensando em rodar um script no GitHub, pegar todos os repositórios que estão rodando, que estão ativos, pegar todas as rulesets que estão definidas.

tá, hold settings e environment, e replicar isso pro safe settings lá, sabe? mandar reporter, oi?

para começar a gerenciar isso só como código, né? Ou o que acontece, a gente pode pegar tudo que existe hoje, tá? Sem dar o site nas pessoas e reaplicar isso para o... para lá. Sabe? E aí a partir do momento, olha, qualquer mudança faz ali, sabe? A gente faz os testes com os dois ou três repositórios, né, replicando as regras que existem lá e depois a gente leva pra lá esse processo aí, tá? Fechando isso aí, cara, a gente não precisa mais de liberar acesso a admin nos repositórios.

Então isso remove a capacidade de pessoa de renomear, mudar, qualquer coisa do gênero aí, sabe? Espero que tenham gostado.

As pessoas só vão perceber a hora que precisa mexer.

Eu acho que é bom porque a gente tem rastabilidade via commit e não é uma mudança que a galera faz por tanta frequência. O ponto é que hoje a gente também não tem visibilidade das regras, tem um monte de regras conflitantes, tem coisas duplicadas, tem gente verificando ali, valida ou coldial, só que a própria rule set global já é valida ou coldial.

Então tem várias coisas que são repetitivas.

Fechou então, só uma única coisa, eu abri uma crédio de você e o Jefferson ali sobre o ambiente de stage, tá? Um monte de coisa rodando lá que já não tem mais uso, tá? Eu matei algumas coisas lá, tá? Eu derrubei uns pós. Isso, só acho que eu derrubei ali, que eu tinha certeza, era mil dólares por mês. Só uma única aplicação tinha 350 dólares rodando, que era um modelo.

Ah, ali eu tenho um monte de processos, tem coisas esquedaladas, como por exemplo, cara, securização do GitHub, securização no Apple, algumas coisas relacionadas, por exemplo, o tier da aplicação que eu mando para o custom property, né, e outras informações, mas essa de arquivar.

Especificamente ela não... Existe um script ali que faz isso, mas eu rodo manualmente de vez em quando, né? Mas assim, tem uma regra lá que é... Acho que é seis meses sem commit, só que eu acabo colocando algumas aplicações numa... numa block list ali, que é tipo, eu extraio o namespace com o pod do núcleo, né, em produção e no arquivo, né. Porque senão eu vou arquivar projetos que estão rodando em produção, né. Então assim, é um negócio bem manual ali, não é um negócio bem estruturado não, tá?

Fechou então, valeu hein.
</p>
</content>
</page>