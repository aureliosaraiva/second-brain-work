# **ð Observações**  

 set. 29, 2026

## **Reunião em 29 de set. de 2026 às 14:42 CEST**

Registros da reunião [Transcrição](https://docs.google.com/document/d/19h_9awafRx8C4LxkMRHBz95S9URM85xxRXnWwFOOX38/edit?usp=drive_web&tab=t.vh4kgcs7dnpr) 

  
  

### **Resumo**

Alinhamento de projetos no Flagmit e unificação de contas com testes de configuração  
  
**Divergência de Projetos**  
Constatação de projetos diferentes no Flagmit e proposta de teste com nome correto da flag.  
  
**Unificação de Contas**  
Decisão tomada para manter uma única conta collection no Flagmit para evitar confusão operacional.  
  
**Arquivamento de Projetos**  
Projetos antigos menores arquivados e planejamento para unificar o BFF do Green Care.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção de conta única collection** A equipe alinhou a utilização de uma única conta chamada collection para o gerenciamento das flags.
  - **Centralização de requisições via BFF** Ficou acordado que todas as rotas e requisições do projeto Fund serão encaminhadas pelo BFF para centralizar o controle.

  
  

### **Próximas etapas**

  - \[Guilherme Moreira\] Solicitar acesso: Solicitar permissão ao projeto Collections junto ao time de gerenciamento de identidades e acessos.
  - \[Guilherme Moreira\] Pesquisar uso das flags: Realizar uma busca completa no repositório GitHub para verificar se existem dependências de backend utilizando os sinalizadores. Confirmar se outros componentes dependem dessas configurações.
  - \[Guilherme Moreira\] Notificar a equipe: Informar aos colaboradores sobre a conclusão da migração dos sinalizadores. Orientar os usuários a limpar o cache ou recarregar a página caso ocorram erros de interface.
  - \[Aurelio Saraiva\] Aprovar acesso: Efetuar a aprovação da solicitação de entrada de Guilherme Moreira no projeto Collections assim que for submetida.

  
  

### **Detalhes**

  - **Divergência de Projetos no Flagmit**: Aurelio Saraiva e Guilherme Moreira constataram que utilizavam projetos diferentes no Flagmit, sendo FOPS e Green Care/Collections. Guilherme Moreira relatou possuir acesso apenas ao projeto FOPS, enquanto Aurelio Saraiva indicou que a migração para produção já havia ocorrido. Após debaterem sobre prefixos de flags, como \`Green Care Block Claim Task\`, Aurelio Saraiva propôs testar o funcionamento com o nome correto da flag ([00:00:18](https://docs.google.com/document/d/19h_9awafRx8C4LxkMRHBz95S9URM85xxRXnWwFOOX38/edit?ouid=108913238464406425154#heading=h.5qu1d8uf8t7q)).
  - **Configuração e Teste de Flags**: Guilherme Moreira enviou os valores das flags por chat, e Aurelio Saraiva tentou carregá-los no ambiente de produção. Inicialmente ocorreram falhas de carregamento devido à seleção incorreta de ambiente e filtros ([00:03:44](https://docs.google.com/document/d/19h_9awafRx8C4LxkMRHBz95S9URM85xxRXnWwFOOX38/edit?ouid=108913238464406425154#heading=h.f31hb14g217k)). Guilherme Moreira esclareceu que a sessão deve ser configurada para \`pro bank\` com os papéis de originador e cessionário (\`CD\` / \`cessionário\`). Com os ajustes realizados, a flag foi carregada com sucesso ([00:05:50](https://docs.google.com/document/d/19h_9awafRx8C4LxkMRHBz95S9URM85xxRXnWwFOOX38/edit?ouid=108913238464406425154#heading=h.6xzoad20ibs3)).
  - **Unificação de Contas no Flagmit**: Aurelio Saraiva e Guilherme Moreira debateram sobre a manutenção de uma única conta chamada \`collection\` no Flagmit para evitar confusão operacional e facilitar a manutenção ([00:08:26](https://docs.google.com/document/d/19h_9awafRx8C4LxkMRHBz95S9URM85xxRXnWwFOOX38/edit?ouid=108913238464406425154#heading=h.t9ls6vnat2fi)). Guilherme Moreira planejou realizar uma busca em todo o repositório do GitHub para verificar se a flag de frontend específica era utilizada em outros pontos do back-end ([00:09:26](https://docs.google.com/document/d/19h_9awafRx8C4LxkMRHBz95S9URM85xxRXnWwFOOX38/edit?ouid=108913238464406425154#heading=h.9nn0pokc65r)). Ficou acordado manter a conta única \`collection\` ([00:08:26](https://docs.google.com/document/d/19h_9awafRx8C4LxkMRHBz95S9URM85xxRXnWwFOOX38/edit?ouid=108913238464406425154#heading=h.t9ls6vnat2fi)).
  - **Exportação e Migração de Flags**: Guilherme Moreira localizou as opções de exportação e importação nas configurações do projeto (\`project settings\` -\> \`import\`) ([00:10:39](https://docs.google.com/document/d/19h_9awafRx8C4LxkMRHBz95S9URM85xxRXnWwFOOX38/edit?ouid=108913238464406425154#heading=h.9gc348fbdhh1)). A pedido de Aurelio Saraiva, Guilherme Moreira exportou os arquivos JSON dos ambientes de development e production, filtrando pelas tags pertinentes (\`fund\` e \`front\`), e os enviou via Slack ([00:12:04](https://docs.google.com/document/d/19h_9awafRx8C4LxkMRHBz95S9URM85xxRXnWwFOOX38/edit?ouid=108913238464406425154#heading=h.rn7gyxdfli5j)).
  - **Importação de Dados e Limpeza de Cache**: Aurelio Saraiva realizou a importação dos arquivos JSON para a conta \`collection\`, utilizando a opção de ignorar colisões para evitar quebras ([00:13:13](https://docs.google.com/document/d/19h_9awafRx8C4LxkMRHBz95S9URM85xxRXnWwFOOX38/edit?ouid=108913238464406425154#heading=h.9byf1jcsb34q)). Aurelio Saraiva alertou que, devido à unificação de arquivos JavaScript, participantes da equipe que encontrassem erros no frontend precisariam limpar o cache do navegador e recarregar o pacote completo. Guilherme Moreira encarregou-se de avisar a equipe sobre a verificação e a necessidade de limpeza de cache ([00:18:46](https://docs.google.com/document/d/19h_9awafRx8C4LxkMRHBz95S9URM85xxRXnWwFOOX38/edit?ouid=108913238464406425154#heading=h.h0p9ky4ahyhs)).
  - **Arquivamento de Projetos Antigos e Próximos Passos na Arquitetura**: Aurelio Saraiva confirmou que os projetos antigos menores foram arquivados com avisos explicativos. Como próximos passos, Aurelio Saraiva planeja unificar o BFF (Backend For Frontend) do Green Care para centralizar as requisições diretas ao Flagmit, formando um monorepo completo e padronizado com o backoffice para melhor controle de acesso e manutenção ([00:19:43](https://docs.google.com/document/d/19h_9awafRx8C4LxkMRHBz95S9URM85xxRXnWwFOOX38/edit?ouid=108913238464406425154#heading=h.m4b6tbs062bq)). Por fim, Guilherme Moreira combinou solicitar acesso ao projeto \`collections\` por meio da equipe de AM, com aprovação posterior de Aurelio Saraiva ([00:20:40](https://docs.google.com/document/d/19h_9awafRx8C4LxkMRHBz95S9URM85xxRXnWwFOOX38/edit?ouid=108913238464406425154#heading=h.aq4v0jn206ca)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=o22SoRMO9KiPkeRfiCYgDxIROBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 29, 2026

## **Reunião em 29 de set. de 2026 às 14:42 CEST - Transcrição**

### **00:00:18**

  

**Aurelio Saraiva:** E aí, Moreira?

**Guilherme Moreira:** Aurel, cara,

**Aurelio Saraiva:** Beleza.

**Guilherme Moreira:** eu acho. Beleza. Eu acho que são projetos diferentes, sim. Na verdade, eu só tenho acesso ao projeto de FOPS, né? Aí eu não consigo olhar aqui do meu lado qual seria o projeto do Green Care, por exemplo,

**Aurelio Saraiva:** Tá beleza. Eh, é por essa eu não contava que usava projeto do do Flagmit diferente.

**Guilherme Moreira:** né? Nem eu.

**Aurelio Saraiva:** Ele e olha que eu já migrei tudo, tá? Não tem mais nada, tá? É, tá tudo em propção já.

**Guilherme Moreira:** Eu acho que se for isso a gente migra as flags.

**Aurelio Saraiva:** Eh, é, então queria, eu só tô fazendo uma busca aqui só para ter certeza qual que é o projeto do Flagmit aqui. Deixa eu ver. Deixa eu ver se eu tô com acesso a mim a minha conta. Ah, pior que eu só tenho acesso uma conta chamada collection. Deixa eu ver se é essa conta aqui que é do sendo usada atualmente.

  
  

### **00:01:35**

  

**Aurelio Saraiva:** Se for, você me passa o nome da Flex certinho aí, os valores, eu coloco aqui para testar para ver se funciona,

**Guilherme Moreira:** Tá aí tem outras. Tá

**Aurelio Saraiva:** tá? Porque ele deve tá carregando o vazio, né? Tipo, né? Não deve ter a flag lá, né?

**Guilherme Moreira:** isso aí. Eu vou ter que pedir acesso a esse cara depois também. É um project esse Collections aí.

**Aurelio Saraiva:** É, é um project. E aí tem um monte de flag aqui com préfixada com green car também.

**Guilherme Moreira:** Vamos ver aqui. Cadê o código do Green Care? M. Green Care Block Clan, Tesque D. Tá os limites. Esse foi um exemplo que eu achei aqui no code base,

**Aurelio Saraiva:** Da onde?

**Guilherme Moreira:** né? Green Care underline block claim task time

**Aurelio Saraiva:** Ah, tá. Ah, eu vi esse aqui. Tem tem vários desse aqui no projeto que eu tô aqui, né? Tem dois, né? Claim test button e tesque doi.

  
  

### **00:03:44**

  

**Aurelio Saraiva:** Ã, só preciso ter certeza. Pera aí, o Cláudio já terminou aqui com a análise. Pera aí. А Okay.

**Guilherme Moreira:** quer tentar criar flag passo os dados.

**Aurelio Saraiva:** Eh, pode ser. Parece que só tem uma aqui mesmo. Aqui eu só tem uma conta. Tá, querendo saber se durante a migração, né, o Cláudi tinha movido várias contas ao mesmo tempo, né, ou se ele tinha usado uma só,

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** né? Tá, me passa aí o os valores para mim. E o nome certinho só dessa dessa primeira aí, só pra gente ver se carrega ali.

**Guilherme Moreira:** Tá, esse é o nome. Mandei no me aqui mesmo. Tá.

**Aurelio Saraiva:** Ah, tá. Pera aí. Cadê você?

**Guilherme Moreira:** O vale. Essejzão aqui. Olha, não, pera aí. Acho que eu tô no environment errado. É, eu tô no environment errado. Production. Aí vamos começar de novo.

**Aurelio Saraiva:** Tá, mas o nome tá certo, né?

  
  

### **00:05:50**

  

**Guilherme Moreira:** É, o nome tá certo. O val production é esse aqui. um pouquinho mais. Aí como Jason e não precisa daquelas coisas de server side only nem nada, né? Até porque ela é do front end mesmo. Então é só criar e deixar assim.

**Aurelio Saraiva:** Não carregou. Deixa eu ver. Ah, acho que tem que habilitar ela. Pera aí.

**Guilherme Moreira:** Ah, tá.

**Aurelio Saraiva:** Eu tenho que selecionar alguma para poder aparecer ali.

**Guilherme Moreira:** Les.

**Aurelio Saraiva:** É.

**Guilherme Moreira:** Sim. Você tem que colocar a sessão, coloca prend bank, por exemplo. Mas aí os primeiros é de originador scdedente pode ser CD também. O outro bank apareceu. Fiz aqui apareceu.

**Aurelio Saraiva:** Deu certo.

**Guilherme Moreira:** Uhum. Quer quer que eu te mostre aqui?

**Aurelio Saraiva:** Ah, ah, sim. Porque eu tentei aqui, vai, não peguei o que você foi falando aí.

**Guilherme Moreira:** É que eu fiz pelo pela memória, né? Bem que é um dos fundos dos fundos que suportam ágil de 10% ali.

  
  

### **00:08:26**

  

**Aurelio Saraiva:** Ah, tá. Você Ah, tá. Você usou o CSD primeiro lá. Eu tinha seleccionado de bank.

**Guilherme Moreira:** É, não é que a sessão tem que ser pro bank. Aí ele tem que ser o sessionário. Coloca bank deessionário, ele aparece,

**Aurelio Saraiva:** Ah,

**Guilherme Moreira:** coloca alta 10, né? aqui ele já não tem, por exemplo.

**Aurelio Saraiva:** tá beleza.

**Guilherme Moreira:** Então,

**Aurelio Saraiva:** Então parece que é essa conta aqui. Então tá uma conta chamada collection. Aí, eh,

**Guilherme Moreira:** eu gostaria de manter a conta atual para não precisar pedir acesso de novo e tal,

**Aurelio Saraiva:** é, o ideal é manter uma conta só, cara, porque assim, como foi tudo no projeto só, né, eh, colocar duas ali, vai bagunçar a cabeça de, inclusive, de quem vai dar manutenção no projeto, né?

**Guilherme Moreira:** Não é, é, é um argumento sólido. É só que a gente foi pego de surpresa nessa aí.

**Aurelio Saraiva:** Uhum. Eu vou.

**Guilherme Moreira:** Tá bom.

**Aurelio Saraiva:** Mas e assim? Uma conta e uma conta chamada collection.

  
  

### **00:09:26**

  

**Aurelio Saraiva:** Mas assim, a flag é usada para mais alguma coisa além do da interface aqui?

**Guilherme Moreira:** Ah, essa em especial. Nossa, aí tem que olhar nos back ends também, né? Dá uma busca no git geral o nome dela. Vou fazer isso aqui, pesquisar o git hub inteiro se tem algum outro lugar usando ela. Mas pelo prefixo ali de fronte, eu acho que o pessoal teve eh saber daí de separar ali. No nome dela tá escrito front, né?

**Aurelio Saraiva:** É sim. Deixa eu ver aqui. Olha, tem algumas flex aqui, cara. Tem outras fle aqui que ele fala que ele usa também, tipo o FDG, né? Um monte de chamado FDG, né?

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** Eli, ah, tem várias, tem uma outra F começando com FN. Deixa eu compartilhar contigo que é mais fácil.

**Guilherme Moreira:** Tô aqui ainda, né? Deixa eu parar aqui. Onde acho esse negocinho,

**Aurelio Saraiva:** Eh,

**Guilherme Moreira:** esse balãozinho.

**Aurelio Saraiva:** eu vou mandar no chat porque como eu tô no Temux, não vou conseguir compartilhar contigo ali,

  
  

### **00:10:39**

  

**Guilherme Moreira:** Não, tudo bem, tudo bem.

**Aurelio Saraiva:** ó.

**Guilherme Moreira:** Eu tô vendo aqui que tem umas seis flags com esse front aqui na conta de Finops, né?

**Aurelio Saraiva:** Isso, ó. Essas daí, tá vendo?

**Guilherme Moreira:** No Slack.

**Aurelio Saraiva:** Mandei no Slack,

**Guilherme Moreira:** Pera aí.

**Aurelio Saraiva:** né? É. E os únicos lugares que tem flag são esses pacotes aí, né, que é o fund eligib restrut.

**Guilherme Moreira:** 1 2 3 Isso aí.

**Aurelio Saraiva:** Tá, deixa eu ver. Existe, será que existe a opção para exportar as flechas? Não.

**Guilherme Moreira:** Hum. É, é uma boa pergunta.

**Aurelio Saraiva:** Deixa eu ver. É, procurando aqui ver se tem alguma, mas parece que não

**Guilherme Moreira:** Ah, tem um export sim.

**Aurelio Saraiva:** tem. Você achou?

**Guilherme Moreira:** Eu tem a opção de export de importsmif.

**Aurelio Saraiva:** Onde você viu isso?

**Guilherme Moreira:** Eh, aqui, ó, eu vou ter que tá aberto, tá com flex aberto aí.

**Aurelio Saraiva:** Tô assim

**Guilherme Moreira:** Então, eh, você vai na na no projeto, aí ele já vem na primeira aba ali, né, environments, logo abaixo do nome creditas lá no topo.

  
  

### **00:12:04**

  

**Aurelio Saraiva:** aqui.

**Guilherme Moreira:** Aí lá no final tem a project settings. Lá tem a opção de import.

**Aurelio Saraiva:** Ah, tá aqui,

**Guilherme Moreira:** as últimas ali,

**Aurelio Saraiva:** né?

**Guilherme Moreira:** ó. Aí se vai atender a gente, eu não sei, mas que existe, existe.

**Aurelio Saraiva:** Ah, tá. Porque assim, o que que eu quero preciso que você faça então para mim, tá? Eh, exporta tudo que tem aí, então, tanto do develop, tá?

**Guilherme Moreira:** Hum.

**Aurelio Saraiva:** Você manda para mim e aí o que acontece? Eu vou pesquisar no arquivo o que que o que que tá sendo usado no green e vou replicar paraa collection isso, tá?

**Guilherme Moreira:** Tá, eu vou espertar o development que aí a gente começa num seguro primeiro, né? Ah, ele tem ele tem filtro de tag, então a gente não precisa exportar tudo também. É bom que já dá uma filtrada boa. A gente migrou só os projetos de frang só.

**Aurelio Saraiva:** É porque a é só só o defend mesmo, porque na verdade são poucas flagas ali, ó.

  
  

### **00:13:13**

  

**Aurelio Saraiva:** Tem 1 2 3 4 eh tem cinco de f elegílib e cinco, seis aqui com restruct, então só tem seis para serem migradas, né? Teoricamente um

**Guilherme Moreira:** Beleza. É, ele exporta como arquivo Jason, tá?

**Aurelio Saraiva:** arquivo jeito, tá?

**Guilherme Moreira:** Eu vou te mandar no SL mesmo. Motência.

**Aurelio Saraiva:** Esse é o de develop, né?

**Guilherme Moreira:** Isso, isso. Agora vai exportar de production, só com tag fung, tá bom?

**Aurelio Saraiva:** Ok.

**Guilherme Moreira:** Isso aí não é a totalidade do do project não.

**Aurelio Saraiva:** O restruct ele não não veio, né? Restruct, né?

**Guilherme Moreira:** Tá ali, ó. Acho que é a última. Funding restructor front end automatic.

**Aurelio Saraiva:** Rest file submission fund, né?

**Guilherme Moreira:** Isso.

**Aurelio Saraiva:** Beleza. Não, beleza. Eu vou eu vou importar aqui manualmente cada uma delas porque ou sei lá o que que eu vou fazer. Ah, é, eu posso importar, né? Verdade. Deixa eu ver se Deixa eu ver se a opção permite. Ah, tem uma opção aqui que é de ignorar flag se colidom porque não vou quebrar nada.

  
  

### **00:15:25**

  

**Aurelio Saraiva:** Hum.

**Guilherme Moreira:** Deixa eu voltar aqui que eu não tô te vendo mesmo. Conseguiu apertar?

**Aurelio Saraiva:** É, tá processando,

**Guilherme Moreira:** Não, ele demora sim.

**Aurelio Saraiva:** sei lá. Deveria ser rápido, né?

**Guilherme Moreira:** Não acho pequenininho ainda.

**Aurelio Saraiva:** É um arquivo Jason. Deixa eu ab Jason. Cadê o outro?

**Guilherme Moreira:** Pensar aqui aí importa só as confront, né? Será que dá?

**Aurelio Saraiva:** Não, acho que ele, sei lá, ele tdo aqui.

**Guilherme Moreira:** Ah, essas são todas já.

**Aurelio Saraiva:** Parece que sim. Portal. Deixa eu ver se aparece aqui.

**Guilherme Moreira:** Ah,

**Aurelio Saraiva:** Ah,

**Guilherme Moreira:** tá ali,

**Aurelio Saraiva:** agora ó,

**Guilherme Moreira:** ó.

**Aurelio Saraiva:** já estão aqui já.

**Guilherme Moreira:** É,

**Aurelio Saraiva:** É.

**Guilherme Moreira:** aí veio as de back end

**Aurelio Saraiva:** Ah, é, veio, veio tudo aqui. Importou.

**Guilherme Moreira:** flag de back end.

**Aurelio Saraiva:** Ah, tranquilo.

**Guilherme Moreira:** Então,

**Aurelio Saraiva:** Veio um monte de lixo para cá, mas esse lixo não ocupa, não ocupa espaço se não for requisitado. Eh, vai virar uma bagunça aqui, mas depois e conforme o pessoal vai usando aqui também.

  
  

### **00:17:20**

  

**Aurelio Saraiva:** Na verdade, a galera usa bem pouco isso aqui, né? Até então tava esquecido. Beleza. Eu acho que com isso, cara, deixa eu ver se agora o frontend aqui carrega.

**Guilherme Moreira:** esse é o de development, né? de production ainda.

**Aurelio Saraiva:** Não, eu production já já importei já, já já.

**Guilherme Moreira:** Já e ele tá

**Aurelio Saraiva:** Desculpa não tá aqui já.

**Guilherme Moreira:** com os velhos certinho aí, então

**Aurelio Saraiva:** Ã, tá com o J velho certinho, não faço nem ideia. Vamos ver esse aqui. Ver se tem esse percentual aqui. São dois, né? Deixa eu ver. Uma, duas, 3. Três é de em naquele de percentual, né?

**Guilherme Moreira:** três diz em production.

**Aurelio Saraiva:** Isso.

**Guilherme Moreira:** Vamos comparar com o que eu mandei no chat ali. Ah, não, parece que tá certo,

**Aurelio Saraiva:** Ah, ah,

**Guilherme Moreira:** né?

**Aurelio Saraiva:** é isso mesmo. Fechou.

**Guilherme Moreira:** Tá.

**Aurelio Saraiva:** Eh, bom, se vê com o pessoal aí só para dar um F5 deve resolver se ele tiver algum problema aí.

  
  

### **00:18:46**

  

**Aurelio Saraiva:** Eu acho que com isso aqui já foi. Já

**Guilherme Moreira:** Tá. Sem sem querer ofender. Não importou o arquivo de development como production, não, né? Eu mandei os dois ali.

**Aurelio Saraiva:** não, não, não. Eu importei o Dervel primeiro.

**Guilherme Moreira:** Não. Ah, tá. Tá. Não, então de boa.

**Aurelio Saraiva:** Devela primeiro antes de de

**Guilherme Moreira:** Tá, cara. Então tá de boa. Eu vou avisar ali pro pessoal verificar se resolveu e se eles falarem qualquer coisa eu te chamo de novo.

**Aurelio Saraiva:** então. Beleza. Qualquer coisa me chama aí, tá? E aí se eles tiverem algum problema ali, eh, por exemplo, aqueles umas mensagens de erro de frontend, o ideal é eles removerem o cash, tá? Porque como eu unifiquei um monte de front end ali,

**Guilherme Moreira:** Mhm.

**Aurelio Saraiva:** mudou todos os arquivos JavaScripts, né? E aí precisa às vezes recarregar o o bundle inteiro ali, tá?

**Guilherme Moreira:** Sim, sim.

**Aurelio Saraiva:** Tá bom.

**Guilherme Moreira:** Seria legal ter um jeito de fazer isso seride,

  
  

### **00:19:43**

  

**Aurelio Saraiva:** E

**Guilherme Moreira:** cara. Povo toda vez a gente tem que ensinar eles a fazer isso.

**Aurelio Saraiva:** sim, eu queria ter que fazer isso também. O servide também. Olha, tá complicado. Toda vez que dá um problema de cash aí,

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** o pessoal reclama, dá uma chorada.

**Guilherme Moreira:** Uhum. Mas beleza, enquanto isso eu vou evangelizando ali.

**Aurelio Saraiva:** Fechou? Beleza.

**Guilherme Moreira:** Fechou a hora.

**Aurelio Saraiva:** E aí, eh, o a manutenção disso aqui ficou tudo dentro do que quer agora, tá? Então, todos aqueles projetos pequenos lá que existiam, todos eles eh deixaram de existir, tá?

**Guilherme Moreira:** Eu vi que eu acessei o antigo ali para dar uma olhada em como ele tava feito,

**Aurelio Saraiva:** Uhum.

**Guilherme Moreira:** para ver se não foi código que mudou entre a versão e outra, mas eu vi que ele tava arquivado já.

**Aurelio Saraiva:** Isso.

**Guilherme Moreira:** Tam.

**Aurelio Saraiva:** Eu arvei, deixei a mensagem lá avisando que depois foi migrado, né, para ninguém ficar achando que só foi arquivado, né?

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** E o a próxima agora eu vou pegar o BFF do G e também unificar também, né?

  
  

### **00:20:40**

  

**Aurelio Saraiva:** Aí vai virar um monorf completo, né?

**Guilherme Moreira:** Entendi. Eu acho que BFF a gente não tem nada específico lá não. Então pra gente isso é mais tranquilo.

**Aurelio Saraiva:** É, mas provavelmente o tudo que tá em Fand vai passar pelo BFF também, né, durante a migração, né, tudo que tiver fazendo rota,

**Guilherme Moreira:** Ah,

**Aurelio Saraiva:** requisição direta direta pro Cong,

**Guilherme Moreira:** entendi.

**Aurelio Saraiva:** né? A gente vai encaminhar pro BFF também, né? Aí vai centralizar tudo,

**Guilherme Moreira:** Entendi.

**Aurelio Saraiva:** né?

**Guilherme Moreira:** Entendi. Igual backoffice ali.

**Aurelio Saraiva:** Isso.

**Guilherme Moreira:** Tá aqui.

**Aurelio Saraiva:** Isso que aí a gente tem melhor melhor controle, né? Acesso e do de tudo, né?

**Guilherme Moreira:** Não. Legal. Legal. Acho que é bom que fica até mais fácil de manter isso também. A gente não consegue acompanhar ali liburança que tá libão de react.

**Aurelio Saraiva:** Sim, sim. Não.

**Guilherme Moreira:** Что?

**Aurelio Saraiva:** E e aí uma vez que a gente normaliza isso aqui, né, a gente normaliza o projeto, eh, devo rodar manda algumas baterias do tipo normalizar ele pro para meio que o padrão do backoffice, né? E aí, quem sabe ali na frente a gente consegue migrar o inteiro pro pro backofice também, né?

**Guilherme Moreira:** Угу.

**Aurelio Saraiva:** Inclusive o layout e tudo, né? Aí vai facilitar bastante. Fechou?

**Guilherme Moreira:** Fechou. Aí depois também eu falo contigo sobre acesso a esse projeto de collections aí.

**Aurelio Saraiva:** Tá bom. É, eu acho que você vou ter que pedir só acesso pro time de de AM só.

**Guilherme Moreira:** Eu dizer,

**Aurelio Saraiva:** Mas aí se qualquer coisa me coloca lá para aprovar que eu já aprovo já.

**Guilherme Moreira:** beleza, beleza.

**Aurelio Saraiva:** Fechou? Valeu, Moreira.

**Guilherme Moreira:** Obrigadão, falou. Bom dia. Noite, não sei que horas aí.

  
  

### **A transcrição foi encerrada após 00:22:30**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr